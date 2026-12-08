# CLI and systems programming

Rust is an excellent language for command-line tools and systems utilities: a single static binary with no runtime to install, start-up in a millisecond, C-level speed, and a type system that makes error handling explicit. Many of the tools developers now prefer were written in Rust: `ripgrep`, `fd`, `bat`, `eza`, `dust`, `hyperfine`, `zoxide`, `uv`, `starship`. This guide covers what such tools are made of: argument parsing with **Clap** in depth, configuration and exit-code conventions, fast standard input and output, colors and progress bars, **file-system** work (walking trees, globbing, atomic writes, temporary files, memory-mapped files), two complete tools (a **grep** and a **du**), **processes and signals**, a terminal user interface with **Ratatui**, **networking** with `std::net` and Tokio (a line-based key-value server and a chat server), **serialization formats**, logging, **cross-platform** concerns, and **packaging** a CLI for distribution.

Related guides: files, paths and `std::process` basics are in [guide 03](03-std-collections-errors-io.md); integration-testing a binary and cross-compilation are in [guide 04](04-cargo-tooling-testing.md); threads, async and Tokio in depth are in [guide 05](05-concurrency-and-async.md); Serde's derive attributes, `tracing` and configuration for services are in [guide 08](08-web-and-services.md); binary size and speed are in [guide 07](07-performance-and-low-level.md).

> **Every example was run.** Each file starts with a `// file:` or `# file:` comment. The `console` blocks show the real commands and their real output, produced with **Rust 1.100.1** (edition 2024) on Linux x86-64. Output is not a terminal in these runs (it is captured), and `NO_COLOR=1` and `TERM=dumb` are set, so programs that adapt to the terminal print plain text; the guide points out where that matters. A line `...` stands for lines that were left out, and `<any>` marks text that changes from run to run (times, process ids, temporary paths). Servers are started in the background with `&` and stopped at the end of their block.

Versions used (December 2026): clap 4.6.10, clap_complete 4.6.12, anyhow 1.0.105, thiserror 2.0.21, serde 1.0.229, serde_json 1.0.157, toml 1.2.3, serde-saphyr 3.0.0, csv 1.4.0, postcard 1.2.0, bincode 2.0.1, directories 6.0.0, owo-colors 4.4.2, indicatif 0.18.6, walkdir 3.0.0, ignore 0.4.35, globset 0.4.22, tempfile 3.27.0, memmap2 0.9.12, regex 1.13.2, ctrlc 3.5.4, signal-hook 0.4.6, ratatui 0.30.2, crossterm 0.29.0, tokio 1.54.1, env_logger 0.11.12, log 0.4.35, tracing 0.1.44, tracing-subscriber 0.3.23.

## Table of Contents

1. [A command-line program in one page](#1-a-command-line-program-in-one-page)
2. [Clap: the derive API](#2-clap-the-derive-api)
3. [Clap: validation, groups and custom types](#3-clap-validation-groups-and-custom-types)
4. [Clap: subcommands, global options, environment variables](#4-clap-subcommands-global-options-environment-variables)
5. [Shell completions and man pages](#5-shell-completions-and-man-pages)
6. [Configuration files and precedence](#6-configuration-files-and-precedence)
7. [Exit codes and error reporting](#7-exit-codes-and-error-reporting)
8. [Standard input and output, efficiently](#8-standard-input-and-output-efficiently)
9. [Colors and progress bars](#9-colors-and-progress-bars)
10. [File-system tools](#10-file-system-tools)
11. [Complete example: a grep-like tool](#11-complete-example-a-grep-like-tool)
12. [Complete example: a du-like tool](#12-complete-example-a-du-like-tool)
13. [Processes and pipes](#13-processes-and-pipes)
14. [Signals](#14-signals)
15. [Terminal user interfaces with Ratatui](#15-terminal-user-interfaces-with-ratatui)
16. [Networking with `std::net`](#16-networking-with-stdnet)
17. [Networking with Tokio: a key-value server and a chat server](#17-networking-with-tokio-a-key-value-server-and-a-chat-server)
18. [Serialization formats](#18-serialization-formats)
19. [Logging for command-line tools](#19-logging-for-command-line-tools)
20. [Cross-platform concerns](#20-cross-platform-concerns)
21. [Packaging and distributing](#21-packaging-and-distributing)
22. [Common pitfalls](#22-common-pitfalls)
23. [Cheat sheet](#23-cheat-sheet)
24. [Official references](#24-official-references)

---

## 1. A command-line program in one page

A command-line program talks to the world through five channels: **arguments**, **environment variables**, **standard input**, **standard output and standard error**, and the **exit code**. Good tools respect the conventions for each:

| Channel | Convention |
|---|---|
| Arguments | `--long` and `-s` options, `--` ends options, `--help` and `--version` work, errors print a short usage and exit with code 2 |
| Environment | `NO_COLOR` disables colors, `RUST_LOG` (or `TOOL_LOG`) controls logging, `HOME`/`XDG_CONFIG_HOME` locate config files, per-tool variables (`TOOL_*`) override config |
| Standard input | read it when no file is given or the file is `-` |
| Standard output | the **result**, machine-readable when piped; nothing else |
| Standard error | diagnostics, progress, logs, prompts |
| Exit code | `0` success, `1` failure, `2` usage error; documented special codes (`grep`: 1 = no match) |

The standard library alone is enough for a small tool:

```rust
// file: hello-cli/src/main.rs
use std::env;
use std::io::{self, BufRead, Write};
use std::process::ExitCode;

/// Count lines that contain a word, reading standard input.
/// Usage: hello-cli WORD
fn main() -> ExitCode {
    let args: Vec<String> = env::args().collect();
    let [_, word] = args.as_slice() else {
        eprintln!("usage: {} WORD", args.first().map(String::as_str).unwrap_or("hello-cli"));
        return ExitCode::from(2); // usage error
    };

    let stdin = io::stdin();
    let mut count = 0;
    for line in stdin.lock().lines() {
        match line {
            Ok(line) if line.contains(word.as_str()) => count += 1,
            Ok(_) => {}
            Err(e) => {
                eprintln!("error: reading stdin: {e}");
                return ExitCode::FAILURE; // 1
            }
        }
    }
    let _ = writeln!(io::stdout(), "{count}");
    if count > 0 { ExitCode::SUCCESS } else { ExitCode::from(1) }
}
```

```toml
# file: hello-cli/Cargo.toml
[package]
name = "hello-cli"
version = "0.1.0"
edition = "2024"
```

```console
$ cd hello-cli
$ printf 'apple pie\nbanana\napple juice\n' | cargo run -q -- apple; echo "exit $?"
2
exit 0
$ printf 'banana\n' | cargo run -q -- apple; echo "exit $?"
0
exit 1
$ cargo run -q; echo "exit $?"
usage: <any>hello-cli WORD
exit 2
```

This works, but hand-written argument parsing does not scale: options with values, `--help`, error messages, typo suggestions. That is what Clap is for.

> `std::env::args()` **panics** if an argument is not valid Unicode (possible on Unix, where arguments are arbitrary bytes). Tools that take file names should use `std::env::args_os()` (yielding `OsString`) or let Clap parse into `PathBuf`, which handles any bytes. See [section 20](#20-cross-platform-concerns).

---

## 2. Clap: the derive API

[Clap](https://docs.rs/clap) is the standard argument parser. With the **derive API** you describe the command line as a struct; Clap generates the parser, `--help`, `--version`, error messages and suggestions from it. Doc comments become help text.

```toml
# file: clapdemo/Cargo.toml
[package]
name = "clapdemo"
version = "1.4.0"
edition = "2024"
description = "Demonstrations of the Clap derive API"

[dependencies]
anyhow = "1.0.105"
clap = { version = "4.6.10", features = ["derive", "env", "wrap_help"] }
clap_complete = "4.6.12"
```

### Positional arguments, options and flags

```rust
// file: clapdemo/src/bin/basics.rs
use std::path::PathBuf;

use clap::{ArgAction, Parser, ValueEnum};

/// Resize images (a demo: nothing is resized).
///
/// Everything after the first paragraph of this doc comment is the long
/// description, shown by --help but not by -h.
#[derive(Debug, Parser)]
#[command(version)]
struct Cli {
    /// Input files (one or more)
    #[arg(required = true)]
    inputs: Vec<PathBuf>,

    /// Output directory
    #[arg(short, long, value_name = "DIR", default_value = "out")]
    output: PathBuf,

    /// Target width in pixels
    #[arg(short = 'W', long, default_value_t = 800)]
    width: u32,

    /// Target height in pixels (default: keep the aspect ratio)
    #[arg(short = 'H', long)]
    height: Option<u32>,

    /// Output format
    #[arg(short, long, value_enum, default_value_t = Format::Png)]
    format: Format,

    /// Overwrite existing files
    #[arg(long)]
    force: bool,

    /// More output (-v, -vv, -vvv)
    #[arg(short, long, action = ArgAction::Count)]
    verbose: u8,

    /// Tags to add (repeat the option or separate with commas)
    #[arg(short, long = "tag", value_delimiter = ',')]
    tags: Vec<String>,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq, ValueEnum)]
enum Format {
    Png,
    /// JPEG with quality 85
    Jpeg,
    #[value(name = "webp", alias = "wp")]
    WebP,
}

fn main() {
    let cli = Cli::parse();
    println!("{cli:#?}");
}
```

```console
$ cd clapdemo
$ cargo run -q --bin basics -- a.png b.png -W 640 -f jpeg -vv --tag x,y -t z
Cli {
    inputs: [
        "a.png",
        "b.png",
    ],
    output: "out",
    width: 640,
    height: None,
    format: Jpeg,
    force: false,
    verbose: 2,
    tags: [
        "x",
        "y",
        "z",
    ],
}
$ cargo run -q --bin basics -- -h
Resize images (a demo: nothing is resized)

Usage: basics [OPTIONS] <INPUTS>...

Arguments:
  <INPUTS>...  Input files (one or more)

Options:
  -o, --output <DIR>     Output directory [default: out]
  -W, --width <WIDTH>    Target width in pixels [default: 800]
  -H, --height <HEIGHT>  Target height in pixels (default: keep the aspect ratio)
  -f, --format <FORMAT>  Output format [default: png] [possible values: png, jpeg, webp]
      --force            Overwrite existing files
  -v, --verbose...       More output (-v, -vv, -vvv)
  -t, --tag <TAGS>       Tags to add (repeat the option or separate with commas)
  -h, --help             Print help (see more with '--help')
  -V, --version          Print version
$ cargo run -q --bin basics -- --version
clapdemo 1.4.0
```

Two details in this output: `--version` prints the **package** name and version from `Cargo.toml` (`clapdemo 1.4.0`), while the usage line uses the **binary** name (`basics`); set `#[command(name = "...")]` to choose one. And the help text comes from the doc comment; writing `#[command(about)]` *without* a value would replace it with the `description` from `Cargo.toml`.

How Clap derives the meaning of each field from its **type**:

| Field type | Meaning |
|---|---|
| `T` (no attribute `short`/`long`) | required positional argument |
| `Option<T>` | optional |
| `bool` with `short`/`long` | flag: present = `true` (`ArgAction::SetTrue`) |
| `Vec<T>` | zero or more values (positional) or repeatable option; add `required = true` or `num_args = 1..` for "one or more" |
| `u8` + `action = ArgAction::Count` | counts occurrences: `-vvv` = 3 |
| `Option<Option<T>>` | option that may appear with or without a value |
| any `T: FromStr` or `ValueEnum` | parsed and validated; errors are reported nicely |

And the most used `#[arg(...)]` settings: `short`, `long` (with or without an explicit name), `value_name`, `default_value` (a string, parsed like user input) or `default_value_t` (a typed value), `value_enum`, `value_delimiter`, `env`, `required`, `hide`, `alias`/`visible_alias`, `help`/`long_help` (instead of doc comments), `num_args`, `last = true` (for arguments after `--`), `trailing_var_arg`.

The long help (`--help`) adds the long description and the doc comments of `ValueEnum` variants:

```console
$ cd clapdemo
$ cargo run -q --bin basics -- --help
Resize images (a demo: nothing is resized).

Everything after the first paragraph of this doc comment is the long description, shown by --help
but not by -h.

Usage: basics [OPTIONS] <INPUTS>...

Arguments:
  <INPUTS>...
          Input files (one or more)

Options:
  -o, --output <DIR>
          Output directory

          [default: out]

  -W, --width <WIDTH>
          Target width in pixels

          [default: 800]

  -H, --height <HEIGHT>
          Target height in pixels (default: keep the aspect ratio)

  -f, --format <FORMAT>
          Output format

          Possible values:
          - png
          - jpeg: JPEG with quality 85
          - webp

          [default: png]

      --force
          Overwrite existing files

  -v, --verbose...
          More output (-v, -vv, -vvv)

  -t, --tag <TAGS>
          Tags to add (repeat the option or separate with commas)

  -h, --help
          Print help (see a summary with '-h')

  -V, --version
          Print version
```

### Errors come for free

```console
$ cd clapdemo
$ cargo run -q --bin basics -- a.png --widht 10; echo "exit $?"
error: unexpected argument '--widht' found

  tip: a similar argument exists: '--width'

Usage: basics --width <WIDTH> <INPUTS>...

For more information, try '--help'.
exit 2
$ cargo run -q --bin basics -- a.png -W ten; echo "exit $?"
error: invalid value 'ten' for '--width <WIDTH>': invalid digit found in string

For more information, try '--help'.
exit 2
$ cargo run -q --bin basics -- a.png -f gif; echo "exit $?"
error: invalid value 'gif' for '--format <FORMAT>'
  [possible values: png, jpeg, webp]

For more information, try '--help'.
exit 2
$ cargo run -q --bin basics; echo "exit $?"
error: the following required arguments were not provided:
  <INPUTS>...

Usage: basics <INPUTS>...

For more information, try '--help'.
exit 2
```

Every usage error goes to **standard error** and exits with code **2**; `--help` and `--version` go to standard output and exit with **0**. When the output is a terminal, the messages are colored. Clap suggests the closest valid option (`--width` for the typo `--widht`).

### Parsing without exiting

`Cli::parse()` exits the process on error. In tests, in REPLs, or when you want to handle errors yourself, use `try_parse` / `try_parse_from`. Clap also has a self-check for the definition: put `Cli::command().debug_assert()` in a unit test and inconsistent definitions (two arguments with the same short flag, a default that is not a valid value…) are reported at `cargo test` time instead of at run time.

```rust
// file: clapdemo/src/bin/tryparse.rs
use clap::{Parser, error::ErrorKind};

#[derive(Debug, Parser)]
#[command(name = "calc")]
struct Cli {
    a: i64,
    b: i64,
    #[arg(long)]
    negate: bool,
}

fn main() {
    for line in ["3 4", "3 --negate 4", "3", "x 4", "--help"] {
        let args = std::iter::once("calc").chain(line.split_whitespace());
        match Cli::try_parse_from(args) {
            Ok(cli) => {
                let sum = cli.a + cli.b;
                println!("{line:<14} => {}", if cli.negate { -sum } else { sum });
            }
            Err(e) if e.kind() == ErrorKind::DisplayHelp => {
                println!("{line:<14} => help requested ({} lines of help)", e.to_string().lines().count());
            }
            Err(e) => println!("{line:<14} => {:?}: {}", e.kind(), e.to_string().lines().next().unwrap()),
        }
    }
}

#[cfg(test)]
mod tests {
    use super::Cli;
    use clap::CommandFactory; // provides Cli::command()

    #[test]
    fn verify_cli() {
        Cli::command().debug_assert();
    }
}
```

```console
$ cd clapdemo
$ cargo run -q --bin tryparse
3 4            => 7
3 --negate 4   => -7
3              => MissingRequiredArgument: error: the following required arguments were not provided:
x 4            => ValueValidation: error: invalid value 'x' for '<A>': invalid digit found in string
--help         => help requested (9 lines of help)
$ cargo test -q --bin tryparse

running 1 test
.
test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in <any>
```

### The builder API

The derive API generates calls to the **builder API**, which you can also use directly, for example when arguments are only known at run time (plugins, generated options). Both can be mixed: `Cli::command()` returns the builder (`clap::Command`) for a derived parser.

```rust
// file: clapdemo/src/bin/builder.rs
use clap::{Arg, ArgAction, Command, value_parser};

fn main() {
    let matches = Command::new("greet")
        .version("1.0")
        .about("Builder-API version of a small CLI")
        .arg(Arg::new("name").required(true).help("Who to greet"))
        .arg(
            Arg::new("times")
                .short('n')
                .long("times")
                .value_parser(value_parser!(u8).range(1..=5))
                .default_value("1"),
        )
        .arg(Arg::new("shout").long("shout").action(ArgAction::SetTrue))
        .get_matches_from(["greet", "Ada", "-n", "2", "--shout"]);

    let name = matches.get_one::<String>("name").unwrap();
    let times = *matches.get_one::<u8>("times").unwrap();
    let shout = matches.get_flag("shout");
    for _ in 0..times {
        let msg = format!("hello, {name}");
        println!("{}", if shout { msg.to_uppercase() } else { msg });
    }
}
```

```console
$ cd clapdemo
$ cargo run -q --bin builder
HELLO, ADA
HELLO, ADA
```

The derive API is shorter and type-checked: a field is always present with the right type, instead of `get_one::<T>("name")` lookups that fail at run time if the name or the type is wrong. Prefer it unless you need dynamic arguments.

---

## 3. Clap: validation, groups and custom types

Validate as much as possible **while parsing**, so the user gets a precise message before any work starts, and the rest of the program can trust its inputs.

```rust
// file: clapdemo/src/bin/validate.rs
use std::net::IpAddr;
use std::path::PathBuf;
use std::time::Duration;

use clap::{ArgGroup, Parser, builder::PossibleValuesParser};

/// Validation features of Clap.
#[derive(Debug, Parser)]
#[command(name = "deploy")]
#[command(group(
    ArgGroup::new("source")
        .required(true)
        .args(["file", "url"]),     // exactly one of --file / --url
))]
struct Cli {
    /// Read the release from a file
    #[arg(long)]
    file: Option<PathBuf>,

    /// Download the release from a URL
    #[arg(long)]
    url: Option<String>,

    /// Number of replicas (1-10)
    #[arg(long, default_value_t = 1, value_parser = clap::value_parser!(u8).range(1..=10))]
    replicas: u8,

    /// Server address (any type implementing FromStr works)
    #[arg(long, default_value = "127.0.0.1")]
    bind: IpAddr,

    /// Timeout, like 500ms, 30s, 2m
    #[arg(long, default_value = "30s", value_parser = parse_duration)]
    timeout: Duration,

    /// Environment (a fixed list of strings without an enum)
    #[arg(long, value_parser = PossibleValuesParser::new(["dev", "staging", "prod"]))]
    env: String,

    /// Skip the confirmation (requires the hidden --yes-i-am-sure)
    #[arg(long, requires = "yes_i_am_sure")]
    force: bool,

    #[arg(long, hide = true)]
    yes_i_am_sure: bool,

    /// Dry run: conflicts with --force
    #[arg(long, conflicts_with = "force")]
    dry_run: bool,

    /// Extra KEY=VALUE labels
    #[arg(short = 'l', long = "label", value_parser = parse_key_val)]
    labels: Vec<(String, String)>,
}

/// A custom value parser: any fn(&str) -> Result<T, E> where E: Display.
fn parse_duration(s: &str) -> Result<Duration, String> {
    let (num, unit) = s.split_at(s.find(|c: char| !c.is_ascii_digit()).unwrap_or(s.len()));
    let n: u64 = num.parse().map_err(|_| format!("`{s}` does not start with a number"))?;
    match unit {
        "ms" => Ok(Duration::from_millis(n)),
        "s" | "" => Ok(Duration::from_secs(n)),
        "m" => Ok(Duration::from_secs(n * 60)),
        _ => Err(format!("unknown unit `{unit}` (use ms, s or m)")),
    }
}

fn parse_key_val(s: &str) -> Result<(String, String), String> {
    let (k, v) = s.split_once('=').ok_or_else(|| format!("expected KEY=VALUE, got `{s}`"))?;
    Ok((k.to_string(), v.to_string()))
}

fn main() {
    let cli = Cli::parse();
    println!("{cli:?}");
}
```

```console
$ cd clapdemo
$ cargo run -q --bin validate -- --file r.tar --env prod --timeout 500ms -l team=core -l tier=1
Cli { file: Some("r.tar"), url: None, replicas: 1, bind: 127.0.0.1, timeout: 500ms, env: "prod", force: false, yes_i_am_sure: false, dry_run: false, labels: [("team", "core"), ("tier", "1")] }
$ cargo run -q --bin validate -- --env prod
error: the following required arguments were not provided:
  <--file <FILE>|--url <URL>>

Usage: validate --env <ENV> <--file <FILE>|--url <URL>>

For more information, try '--help'.
$ cargo run -q --bin validate -- --file a --url b --env dev
error: the argument '--file <FILE>' cannot be used with '--url <URL>'

Usage: validate --env <ENV> <--file <FILE>|--url <URL>>

For more information, try '--help'.
$ cargo run -q --bin validate -- --file a --env dev --replicas 11
error: invalid value '11' for '--replicas <REPLICAS>': 11 is not in 1..=10

For more information, try '--help'.
$ cargo run -q --bin validate -- --file a --env dev --timeout 3h
error: invalid value '3h' for '--timeout <TIMEOUT>': unknown unit `h` (use ms, s or m)

For more information, try '--help'.
$ cargo run -q --bin validate -- --file a --env qa
error: invalid value 'qa' for '--env <ENV>'
  [possible values: dev, staging, prod]

For more information, try '--help'.
$ cargo run -q --bin validate -- --file a --env dev --force
error: the following required arguments were not provided:
  --yes-i-am-sure

Usage: validate --env <ENV> --yes-i-am-sure --force <--file <FILE>|--url <URL>>

For more information, try '--help'.
$ cargo run -q --bin validate -- --file a --env dev --force --yes-i-am-sure --dry-run
error: the argument '--force' cannot be used with '--dry-run'

Usage: validate --env <ENV> --yes-i-am-sure --force <--file <FILE>|--url <URL>>

For more information, try '--help'.
$ cargo run -q --bin validate -- --file a --env dev -l nolabel
error: invalid value 'nolabel' for '--label <LABELS>': expected KEY=VALUE, got `nolabel`

For more information, try '--help'.
```

The tools for validation:

| Need | Clap feature |
|---|---|
| A number in a range | `value_parser = value_parser!(u8).range(1..=10)` |
| A fixed set of strings | a `ValueEnum` enum (preferred), or `PossibleValuesParser` |
| Any type with `FromStr` (`IpAddr`, `SocketAddr`, `Url`, your own) | just use the type |
| Your own parsing | `value_parser = my_fn` with `fn(&str) -> Result<T, E: Display>` |
| One of several options required | `ArgGroup::new(..).required(true).args([..])` (with `.multiple(true)` for "at least one") |
| Option A needs option B | `requires = "b"` (field names, in snake_case) |
| Options are mutually exclusive | `conflicts_with = "b"` / `conflicts_with_all = [..]` |
| Required unless another is given | `required_unless_present = "b"` |
| Default that depends on another value | `default_value_if("mode", "fast", "1")` |
| Existence of a file | **not** in the parser: check when you open it (it may disappear in between anyway) |

---

## 4. Clap: subcommands, global options, environment variables

Tools like `git`, `cargo` and `kubectl` have **subcommands**, each with its own options, plus **global** options shared by all of them. In the derive API a subcommand is an `enum` deriving `Subcommand`; shared groups of options are a struct deriving `Args` that you `#[command(flatten)]` into others.

```rust
// file: clapdemo/src/bin/todo.rs
use std::path::PathBuf;

use clap::{Args, Parser, Subcommand, ValueEnum};

/// A to-do list manager (demo).
#[derive(Debug, Parser)]
#[command(name = "todo", version, propagate_version = true)]
struct Cli {
    #[command(flatten)]
    global: GlobalOpts,

    #[command(subcommand)]
    command: Command,
}

/// Options accepted before or after any subcommand.
#[derive(Debug, Args)]
struct GlobalOpts {
    /// Path of the to-do database
    #[arg(long, global = true, env = "TODO_DB", default_value = "todo.json")]
    db: PathBuf,

    /// Output format
    #[arg(long, global = true, value_enum, default_value_t = Output::Text)]
    output: Output,
}

#[derive(Debug, Clone, Copy, ValueEnum)]
enum Output {
    Text,
    Json,
}

#[derive(Debug, Subcommand)]
enum Command {
    /// Add a task
    Add {
        /// The task text (several words are joined)
        #[arg(required = true, num_args = 1..)]
        text: Vec<String>,
        /// Priority 1 (high) to 3 (low)
        #[arg(short, long, default_value_t = 2)]
        priority: u8,
    },
    /// List tasks
    #[command(visible_alias = "ls")]
    List(ListArgs),
    /// Mark a task as done
    Done { id: u32 },
    /// Manage tags (nested subcommands)
    #[command(subcommand)]
    Tag(TagCommand),
}

#[derive(Debug, Args)]
struct ListArgs {
    /// Include finished tasks
    #[arg(short, long)]
    all: bool,
    /// Only tasks with this tag
    #[arg(long)]
    tag: Option<String>,
}

#[derive(Debug, Subcommand)]
enum TagCommand {
    /// Add a tag to a task
    Add { id: u32, tag: String },
    /// Remove a tag from a task
    Rm { id: u32, tag: String },
}

fn main() {
    let cli = Cli::parse();
    let db = cli.global.db.display();
    match cli.command {
        Command::Add { text, priority } => println!("[{db}] add {:?} (p{priority})", text.join(" ")),
        Command::List(ListArgs { all, tag }) => println!("[{db}] list all={all} tag={tag:?} as {:?}", cli.global.output),
        Command::Done { id } => println!("[{db}] done #{id}"),
        Command::Tag(TagCommand::Add { id, tag }) => println!("[{db}] tag #{id} +{tag}"),
        Command::Tag(TagCommand::Rm { id, tag }) => println!("[{db}] tag #{id} -{tag}"),
    }
}
```

```console
$ cd clapdemo
$ cargo run -q --bin todo -- add buy milk -p 1
[todo.json] add "buy milk" (p1)
$ cargo run -q --bin todo -- ls --all --output json
[todo.json] list all=true tag=None as Json
$ cargo run -q --bin todo -- --db work.json tag add 3 urgent
[work.json] tag #3 +urgent
$ TODO_DB=env.json cargo run -q --bin todo -- done 7
[env.json] done #7
$ TODO_DB=env.json cargo run -q --bin todo -- --db flag.json done 7
[flag.json] done #7
$ cargo run -q --bin todo -- --help
A to-do list manager (demo)

Usage: todo [OPTIONS] <COMMAND>

Commands:
  add   Add a task
  list  List tasks [alias: ls]
  done  Mark a task as done
  tag   Manage tags (nested subcommands)
  help  Print this message or the help of the given subcommand(s)

Options:
      --db <DB>          Path of the to-do database [env: TODO_DB=] [default: todo.json]
      --output <OUTPUT>  Output format [default: text] [possible values: text, json]
  -h, --help             Print help
  -V, --version          Print version
$ cargo run -q --bin todo -- tag --help
Manage tags (nested subcommands)

Usage: todo tag [OPTIONS] <COMMAND>

Commands:
  add   Add a tag to a task
  rm    Remove a tag from a task
  help  Print this message or the help of the given subcommand(s)

Options:
      --db <DB>          Path of the to-do database [env: TODO_DB=] [default: todo.json]
      --output <OUTPUT>  Output format [default: text] [possible values: text, json]
  -h, --help             Print help
  -V, --version          Print version
$ cargo run -q --bin todo -- lst
error: unrecognized subcommand 'lst'

  tip: some similar subcommands exist: 'ls', 'list'

Usage: todo [OPTIONS] <COMMAND>

For more information, try '--help'.
```

Notes:

- `global = true` lets `--db` appear before or after the subcommand (`todo --db x ls` and `todo ls --db x`).
- `env = "TODO_DB"` (feature `env`) reads the environment variable when the option is not given; the **command line wins** over the environment, which wins over the default. `--help` shows `[env: TODO_DB=]`.
- A tuple variant (`List(ListArgs)`) reuses an `Args` struct; a struct variant (`Add { .. }`) defines options inline. `#[command(subcommand)]` on a variant nests another level (`todo tag add`).
- `propagate_version = true` makes `todo add --version` work too.
- `visible_alias = "ls"` adds an alias shown in help; `alias` adds a hidden one.
- `Option<Command>` for the subcommand field makes it optional (then `todo` alone can do something useful, such as listing).
- For `cargo`-style **external subcommands** (`todo-foo` binaries found on `PATH`), add a variant `#[command(external_subcommand)] External(Vec<OsString>)`.

---

## 5. Shell completions and man pages

Users expect `Tab` to complete subcommands and options. `clap_complete` generates completion scripts for Bash, Zsh, Fish, PowerShell and Elvish from the same `Command` definition, so they never go out of date. The two common ways to ship them:

1. A hidden `completions` subcommand that prints the script (`mytool completions bash > ~/.local/share/bash-completion/completions/mytool`).
2. Generating the files at build or packaging time (a `build.rs`, an `xtask`, or a release script) and installing them with the package.

```rust
// file: clapdemo/src/bin/comp.rs
use std::io;

use clap::{CommandFactory, Parser, Subcommand};
use clap_complete::{Shell, generate};

/// A tool with shell completions.
#[derive(Debug, Parser)]
#[command(name = "comp")]
struct Cli {
    /// Verbose output
    #[arg(short, long)]
    verbose: bool,
    #[command(subcommand)]
    command: Cmd,
}

#[derive(Debug, Subcommand)]
enum Cmd {
    /// Start the server
    Serve {
        #[arg(long, default_value_t = 8080)]
        port: u16,
    },
    /// Print a completion script for your shell
    Completions {
        #[arg(value_enum)]
        shell: Shell,
    },
}

fn main() {
    let cli = Cli::parse();
    match cli.command {
        Cmd::Serve { port } => println!("serving on {port}"),
        Cmd::Completions { shell } => {
            let mut cmd = Cli::command();
            let name = cmd.get_name().to_string();
            generate(shell, &mut cmd, name, &mut io::stdout());
        }
    }
}
```

```console
$ cd clapdemo
$ cargo run -q --bin comp -- completions bash | head -5
_comp() {
    local i cur prev opts cmd
    COMPREPLY=()
    if [[ "${BASH_VERSINFO[0]}" -ge 4 ]]; then
        cur="$2"
$ cargo run -q --bin comp -- completions bash | grep -c 'serve'
8
$ cargo run -q --bin comp -- completions fish
# Print an optspec for argparse to handle cmd's options that are independent of any subcommand.
function __fish_comp_global_optspecs
    string join \n v/verbose h/help
end

function __fish_comp_needs_command
    # Figure out if the current invocation already has a command.
    set -l cmd (commandline -opc)
    set -e cmd[1]
    argparse -s (__fish_comp_global_optspecs) -- $cmd 2>/dev/null
    or return
    if set -q argv[1]
        # Also print the command, so this can be used to figure out what it is.
        echo $argv[1]
        return 1
    end
    return 0
end

function __fish_comp_using_subcommand
    set -l cmd (__fish_comp_needs_command)
    test -z "$cmd"
    and return 1
    contains -- $cmd[1] $argv
end

complete -c comp -n "__fish_comp_needs_command" -s v -l verbose -d 'Verbose output'
complete -c comp -n "__fish_comp_needs_command" -s h -l help -d 'Print help'
complete -c comp -n "__fish_comp_needs_command" -f -a "serve" -d 'Start the server'
complete -c comp -n "__fish_comp_needs_command" -f -a "completions" -d 'Print a completion script for your shell'
complete -c comp -n "__fish_comp_needs_command" -f -a "help" -d 'Print this message or the help of the given subcommand(s)'
complete -c comp -n "__fish_comp_using_subcommand serve" -l port -r
complete -c comp -n "__fish_comp_using_subcommand serve" -s h -l help -d 'Print help'
complete -c comp -n "__fish_comp_using_subcommand completions" -s h -l help -d 'Print help'
complete -c comp -n "__fish_comp_using_subcommand help; and not __fish_seen_subcommand_from serve completions help" -f -a "serve" -d 'Start the server'
complete -c comp -n "__fish_comp_using_subcommand help; and not __fish_seen_subcommand_from serve completions help" -f -a "completions" -d 'Print a completion script for your shell'
complete -c comp -n "__fish_comp_using_subcommand help; and not __fish_seen_subcommand_from serve completions help" -f -a "help" -d 'Print this message or the help of the given subcommand(s)'
$ cargo run -q --bin comp -- completions tcsh
error: invalid value 'tcsh' for '<SHELL>'
  [possible values: bash, elvish, fish, powershell, zsh]

  tip: a similar value exists: 'zsh'

For more information, try '--help'.
```

The Fish script shows most clearly what is generated: one `complete` line per subcommand and option, with the help text as description. To try the Bash version: `source <(comp completions bash)`, then type `comp s<Tab>`.

Clap also has **dynamic completions** (`clap_complete::CompleteEnv`, behind the `unstable-dynamic` feature at the time of writing): the shell calls your program back to compute candidates, which allows completing values such as branch names. And **man pages** come from the same definition with `clap_mangen` (0.3.4): `clap_mangen::Man::new(Cli::command()).render(&mut file)?` writes a ROFF page for `man`; packagers install it to `share/man/man1/`.

---

## 6. Configuration files and precedence

Tools with many options let users put their preferences in a **configuration file**. The convention for precedence, from lowest to highest:

1. built-in **defaults**,
2. the **system** config file (`/etc/tool/config.toml`), if you support one,
3. the **user** config file (`~/.config/tool/config.toml` on Linux),
4. a **project** config file found by walking up from the current directory (`.tool.toml`), if it makes sense,
5. **environment variables** (`TOOL_JOBS=4`),
6. **command-line** options.

Each layer only overrides what it sets. The simplest robust implementation: every layer produces a struct of `Option`s, and you merge them field by field. Where config files live depends on the platform: the `directories` crate knows the conventions (XDG on Linux, `~/Library/Application Support` on macOS, `%APPDATA%` on Windows).

```toml
# file: config-demo/Cargo.toml
[package]
name = "config-demo"
version = "0.1.0"
edition = "2024"

[dependencies]
anyhow = "1.0.105"
clap = { version = "4.6.10", features = ["derive", "env"] }
directories = "6.0.0"
serde = { version = "1.0.229", features = ["derive"] }
toml = "1.2.3"
```

```rust
// file: config-demo/src/main.rs
use std::path::{Path, PathBuf};

use anyhow::{Context, Result};
use clap::Parser;
use directories::ProjectDirs;
use serde::Deserialize;

/// One layer of settings: everything optional.
#[derive(Debug, Default, Deserialize)]
#[serde(deny_unknown_fields)] // a typo in the file is an error, not silently ignored
struct Layer {
    jobs: Option<usize>,
    color: Option<bool>,
    greeting: Option<String>,
}

impl Layer {
    /// Values set in `other` win.
    fn merge(self, other: Layer) -> Layer {
        Layer {
            jobs: other.jobs.or(self.jobs),
            color: other.color.or(self.color),
            greeting: other.greeting.or(self.greeting),
        }
    }
}

/// The final, complete settings the program uses.
struct Settings {
    jobs: usize,
    color: bool,
    greeting: String,
}

#[derive(Debug, Parser)]
#[command(name = "config-demo")]
struct Cli {
    /// Config file (default: the platform's user config directory)
    #[arg(long, env = "DEMO_CONFIG")]
    config: Option<PathBuf>,
    /// Parallel jobs
    #[arg(short, long, env = "DEMO_JOBS")]
    jobs: Option<usize>,
    /// Colored output
    #[arg(long, env = "DEMO_COLOR")]
    color: Option<bool>,
    /// Show where each setting came from
    #[arg(long)]
    explain: bool,
}

fn default_config_path() -> Option<PathBuf> {
    // qualifier, organization, application
    ProjectDirs::from("com", "Example", "config-demo").map(|d| d.config_dir().join("config.toml"))
}

fn load_file(path: &Path) -> Result<Layer> {
    match std::fs::read_to_string(path) {
        Ok(text) => toml::from_str(&text).with_context(|| format!("invalid config file {}", path.display())),
        // A missing default config file is fine; other errors are not.
        Err(e) if e.kind() == std::io::ErrorKind::NotFound => Ok(Layer::default()),
        Err(e) => Err(e).with_context(|| format!("cannot read {}", path.display())),
    }
}

fn main() -> Result<()> {
    let cli = Cli::parse();

    let defaults = Layer { jobs: Some(1), color: Some(true), greeting: Some("hello".into()) };
    let path = cli.config.clone().or_else(default_config_path);
    let file = match &path {
        Some(p) => load_file(p)?,
        None => Layer::default(),
    };
    // Clap already merged environment variables and flags (flag wins over env).
    let cli_layer = Layer { jobs: cli.jobs, color: cli.color, greeting: None };

    if cli.explain {
        println!("config file: {}", path.as_deref().map(|p| p.display().to_string()).unwrap_or("-".into()));
        println!("  file layer: {file:?}");
        println!("  cli/env layer: {cli_layer:?}");
    }
    let merged = defaults.merge(file).merge(cli_layer);
    let settings = Settings {
        jobs: merged.jobs.unwrap(),
        color: merged.color.unwrap(),
        greeting: merged.greeting.unwrap(),
    };
    // A real program would now use the settings; we just show them.
    println!(
        "Settings {{ jobs: {}, color: {}, greeting: {:?} }}",
        settings.jobs, settings.color, settings.greeting
    );
    Ok(())
}
```

```console
$ cd config-demo
$ XDG_CONFIG_HOME=$PWD/xdg cargo run -q -- --explain
config file: <any>/config-demo/xdg/config-demo/config.toml
  file layer: Layer { jobs: None, color: None, greeting: None }
  cli/env layer: Layer { jobs: None, color: None, greeting: None }
Settings { jobs: 1, color: true, greeting: "hello" }
$ mkdir -p xdg/config-demo && printf 'jobs = 4\ngreeting = "hi"\n' > xdg/config-demo/config.toml
$ XDG_CONFIG_HOME=$PWD/xdg cargo run -q
Settings { jobs: 4, color: true, greeting: "hi" }
$ XDG_CONFIG_HOME=$PWD/xdg DEMO_JOBS=8 DEMO_COLOR=false cargo run -q
Settings { jobs: 8, color: false, greeting: "hi" }
$ XDG_CONFIG_HOME=$PWD/xdg DEMO_JOBS=8 cargo run -q -- --jobs 2
Settings { jobs: 2, color: true, greeting: "hi" }
$ printf 'jobs = 4\ngreting = "typo"\n' > bad.toml && cargo run -q -- --config bad.toml 2>&1 | head -8
Error: invalid config file bad.toml

Caused by:
    TOML parse error at line 2, column 1
      |
    2 | greting = "typo"
      | ^^^^^^^
    unknown field `greting`, expected one of `jobs`, `color`, `greeting`
```

Notes:

- `ProjectDirs::from("com", "Example", "config-demo")` returned `$XDG_CONFIG_HOME/config-demo` on Linux. On macOS it would be `~/Library/Application Support/com.Example.config-demo`, on Windows `%APPDATA%\Example\config-demo\config`. Many command-line users on macOS prefer `~/.config` too; some tools (like `gh` and `starship`) use `~/.config` on every Unix.
- **`deny_unknown_fields`** turned a typo into an error with a precise location (line, column, a caret under the bad key), thanks to the `toml` crate's error messages. Without it, the misspelled key would be ignored silently.
- A missing default config file is normal; a missing file given explicitly with `--config` is an error in most tools. (This demo treats both as empty for brevity.)
- For bigger applications, the `figment` and `config` crates implement layered configuration generically, and `confique`/`twelf` generate the layering from one struct. For services, [guide 08](08-web-and-services.md) covers configuration in depth.
- **Secrets** (tokens, passwords) should come from the environment, a file with restricted permissions, or the OS keyring (crate `keyring`), never from a command-line argument: arguments are visible to every user in `ps`.

---

## 7. Exit codes and error reporting

The exit code is the only thing a shell script, a `Makefile` or a CI system looks at. Rust gives you several ways to set it:

| Way | Code | Runs destructors and flushes buffers? |
|---|---|---|
| `main` returns normally / `()` | 0 | yes |
| `main` returns `ExitCode::SUCCESS` / `FAILURE` / `ExitCode::from(n)` | 0 / 1 / n | yes |
| `main` returns `Err(e)` from `-> Result<(), E>` | 1, and prints `Error: {e:?}` to stderr | yes |
| a panic in the main thread | 101 | yes (unwinding), unless `panic = "abort"` |
| `std::process::exit(n)` | n | **no**: exits immediately |
| `std::process::abort()` | killed by `SIGABRT` (shell shows 134) | no |
| killed by signal N | the shell shows 128 + N | no |

```rust
// file: exitcodes/src/main.rs
use std::io::{BufWriter, Write};
use std::process::ExitCode;

#[derive(Debug, thiserror::Error)]
enum AppError {
    #[error("no input files given")]
    Usage,
    #[error("cannot read {path}")]
    Io {
        path: String,
        #[source]
        source: std::io::Error,
    },
    #[error("found {0} problems")]
    Problems(usize),
}

impl AppError {
    /// Documented exit codes, in the spirit of sysexits.h.
    fn exit_code(&self) -> ExitCode {
        match self {
            AppError::Usage => ExitCode::from(64),       // EX_USAGE
            AppError::Io { .. } => ExitCode::from(66),   // EX_NOINPUT
            AppError::Problems(_) => ExitCode::from(1),
        }
    }
}

fn run(args: &[String]) -> Result<usize, AppError> {
    if args.is_empty() {
        return Err(AppError::Usage);
    }
    let mut lines = 0;
    for path in args {
        let text = std::fs::read_to_string(path).map_err(|source| AppError::Io { path: path.clone(), source })?;
        lines += text.lines().count();
    }
    if lines > 3 { Err(AppError::Problems(lines)) } else { Ok(lines) }
}

fn main() -> ExitCode {
    let args: Vec<String> = std::env::args().skip(1).collect();
    match args.first().map(String::as_str) {
        // Demonstrations of the other ways to exit:
        Some("--exit-early") => {
            let mut out = BufWriter::new(std::io::stdout());
            writeln!(out, "this line is lost").unwrap();
            std::process::exit(3); // BufWriter is never flushed!
        }
        Some("--panic") => panic!("something impossible happened"),
        _ => {}
    }
    match run(&args) {
        Ok(n) => {
            println!("{n} lines");
            ExitCode::SUCCESS
        }
        Err(e) => {
            // Print the error and its chain of causes, like anyhow does.
            eprintln!("error: {e}");
            let mut source = std::error::Error::source(&e);
            while let Some(cause) = source {
                eprintln!("  caused by: {cause}");
                source = cause.source();
            }
            e.exit_code()
        }
    }
}
```

```toml
# file: exitcodes/Cargo.toml
[package]
name = "exitcodes"
version = "0.1.0"
edition = "2024"

[dependencies]
thiserror = "2.0.21"
```

```console
$ cd exitcodes
$ printf 'a\nb\n' > two.txt
$ cargo run -q -- two.txt; echo "exit $?"
2 lines
exit 0
$ cargo run -q; echo "exit $?"
error: no input files given
exit 64
$ cargo run -q -- missing.txt; echo "exit $?"
error: cannot read missing.txt
  caused by: No such file or directory (os error 2)
exit 66
$ cargo run -q -- two.txt two.txt; echo "exit $?"
error: found 4 problems
exit 1
$ cargo run -q -- --exit-early; echo "exit $?"
exit 3
$ cargo run -q -- --panic; echo "exit $?"

thread 'main' (<any>) panicked at src/main.rs:51:28:
something impossible happened
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
exit 101
```

`--exit-early` printed **nothing**: `process::exit` ends the process at once, so the `BufWriter` was never flushed (and no other destructor ran). Call `exit` only after flushing everything, or better, return an `ExitCode` from `main`.

### `anyhow` for applications

In application code, `anyhow::Result` with `.context(...)` is the usual choice ([guide 03](03-std-collections-errors-io.md) covers it in depth). Returning it from `main` prints the error with its causes, using the `Debug` format of `anyhow::Error`:

```rust
// file: anyhow-main/src/main.rs
use anyhow::{Context, Result, bail};

fn load(path: &str) -> Result<u32> {
    let text = std::fs::read_to_string(path).with_context(|| format!("failed to read config {path}"))?;
    let n: u32 = text.trim().parse().context("config must contain a number")?;
    if n == 0 {
        bail!("the number must not be zero");
    }
    Ok(n)
}

fn main() -> Result<()> {
    let path = std::env::args().nth(1).unwrap_or_else(|| "config.txt".into());
    let n = load(&path)?;
    println!("loaded {n}");
    Ok(())
}
```

```toml
# file: anyhow-main/Cargo.toml
[package]
name = "anyhow-main"
version = "0.1.0"
edition = "2024"

[dependencies]
anyhow = "1.0.105"
```

```console
$ cd anyhow-main
$ echo 42 > ok.txt && cargo run -q -- ok.txt; echo "exit $?"
loaded 42
exit 0
$ echo forty-two > bad.txt && cargo run -q -- bad.txt; echo "exit $?"
Error: config must contain a number

Caused by:
    invalid digit found in string
exit 1
$ cargo run -q -- nope.txt; echo "exit $?"
Error: failed to read config nope.txt

Caused by:
    No such file or directory (os error 2)
exit 1
```

Good error messages for command-line users: say **what** failed, **which** file or value, and **why** (the cause chain); do not print a backtrace unless asked (`RUST_BACKTRACE=1`); keep the first line short. For panics in released tools, the `human-panic` crate replaces the panic message with a friendly "please report this bug" text and writes a crash report.

---

## 8. Standard input and output, efficiently

### Locking and buffering

`println!` locks `stdout` for every call, and `stdout` is **line-buffered**: every newline becomes a `write` system call, **even when the output is a pipe or a file**. For a tool that prints a lot, take the lock once and wrap it in a `BufWriter`:

```rust
// file: fastio/src/bin/write_many.rs
use std::io::{self, BufWriter, Write};

fn main() -> io::Result<()> {
    let mode = std::env::args().nth(1).unwrap_or_default();
    let n = 10_000;
    match mode.as_str() {
        "println" => {
            for i in 0..n {
                println!("line {i}");
            }
        }
        "locked" => {
            let mut out = io::stdout().lock(); // one lock, still line-buffered
            for i in 0..n {
                writeln!(out, "line {i}")?;
            }
        }
        _ => {
            let mut out = BufWriter::new(io::stdout().lock()); // 8 KiB buffer
            for i in 0..n {
                writeln!(out, "line {i}")?;
            }
            out.flush()?; // report errors instead of losing them in Drop
        }
    }
    Ok(())
}
```

```toml
# file: fastio/Cargo.toml
[package]
name = "fastio"
version = "0.1.0"
edition = "2024"
```

Count the `write` system calls with `strace`:

```console
$ cd fastio
$ cargo build -q --release
$ for m in println locked bufwriter; do strace -f -e trace=write -o trace.txt cargo run -q --release --bin write_many -- $m > /dev/null; printf '%-10s %s write calls\n' $m $(grep -c 'write(1,' trace.txt); done
println    10000 write calls
locked     10000 write calls
bufwriter  13 write calls
```

`println!` and the locked `stdout` both made one system call per line; only the `BufWriter` reduced them, to 13 calls of up to 8 KiB each (the 98 KB of output divided by the buffer size). Locking alone saves the lock operations but not the system calls. Other tips:

- `BufWriter` flushes on drop, but **ignores errors** there. Call `flush()` explicitly at the end to report a full disk or a closed pipe.
- For interactive output (a prompt, a progress line), flush when the user must see it.
- `eprintln!` writes to `stderr`, which is **unbuffered**: fine for diagnostics, slow for bulk output.
- Use `write!`/`writeln!` with `?` instead of `println!`, which **panics** if writing fails (see the next part).

### Broken pipes

When the reader of a pipe exits early (`tool | head -1`), the next write fails with `EPIPE` ("broken pipe"). C programs are usually killed silently by the `SIGPIPE` signal. **Rust ignores `SIGPIPE`**, so the write returns an error, and `println!` turns that error into a panic:

```rust
// file: fastio/src/bin/naive_yes.rs
fn main() {
    loop {
        println!("y"); // panics when stdout is closed
    }
}
```

```console
$ cd fastio
$ cargo run -q --bin naive_yes | head -2
y
y

thread 'main' (<any>) panicked at /rustc/20ddd01716a87c0fcf06ae4752d85a4abc15bcdf/library/std/src/io/stdio.rs:1209:9:
failed printing to stdout: Broken pipe (os error 32)
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
```

The fix in Rust: write with `?`, and treat `BrokenPipe` as a normal end:

```rust
// file: fastio/src/bin/good_yes.rs
use std::io::{self, BufWriter, ErrorKind, Write};
use std::process::ExitCode;

fn run() -> io::Result<()> {
    let mut out = BufWriter::new(io::stdout().lock());
    loop {
        out.write_all(b"y\n")?;
    }
}

fn main() -> ExitCode {
    match run() {
        Ok(()) => ExitCode::SUCCESS,
        // The reader went away: that is how pipelines end. Exit quietly.
        Err(e) if e.kind() == ErrorKind::BrokenPipe => ExitCode::SUCCESS,
        Err(e) => {
            eprintln!("error: {e}");
            ExitCode::FAILURE
        }
    }
}
```

```console
$ cd fastio
$ cargo run -q --bin good_yes | head -2
y
y
```

(Another option on Unix is to restore the default `SIGPIPE` behavior at the start of `main` with `libc::signal(libc::SIGPIPE, libc::SIG_DFL)`; then the process dies silently like a C program. A stable compiler flag for this, `-Zon-broken-pipe`, is still nightly-only.)

### Reading input: lines, bytes and `-`

```rust
// file: fastio/src/bin/readers.rs
use std::fs::File;
use std::io::{self, BufRead, BufReader, IsTerminal, Read};

/// "-" or no argument means standard input: the universal convention.
fn open(path: Option<&str>) -> io::Result<Box<dyn BufRead>> {
    match path {
        None | Some("-") => Ok(Box::new(io::stdin().lock())),
        Some(p) => Ok(Box::new(BufReader::new(File::open(p)?))),
    }
}

fn main() -> io::Result<()> {
    let args: Vec<String> = std::env::args().skip(1).collect();
    let mode = args.first().map(String::as_str).unwrap_or("");
    let path = args.get(1).map(String::as_str);
    let mut input = open(path)?;

    match mode {
        // lines(): one String per line, and an error on invalid UTF-8.
        "lines" => {
            for (i, line) in input.lines().enumerate() {
                match line {
                    Ok(l) => println!("{}: {l}", i + 1),
                    Err(e) => {
                        println!("{}: error: {e}", i + 1);
                        break;
                    }
                }
            }
        }
        // read_until(): raw bytes, any encoding, one reused buffer.
        "bytes" => {
            let mut buf = Vec::new();
            let mut n = 0;
            while input.read_until(b'\n', &mut buf)? > 0 {
                n += 1;
                // from_utf8_lossy replaces invalid sequences with U+FFFD.
                print!("{n}: {}", String::from_utf8_lossy(&buf));
                buf.clear();
            }
        }
        // Everything at once (fine for files that fit in memory).
        "all" => {
            let mut s = String::new();
            input.read_to_string(&mut s)?;
            println!("{} bytes, {} lines, {} words", s.len(), s.lines().count(), s.split_whitespace().count());
        }
        _ => {
            println!("stdin is a terminal:  {}", io::stdin().is_terminal());
            println!("stdout is a terminal: {}", io::stdout().is_terminal());
        }
    }
    Ok(())
}
```

```console
$ cd fastio
$ printf 'caf\xc3\xa9\nna\xefve\nend\n' > mixed.txt
$ cargo run -q --bin readers -- lines mixed.txt
1: café
2: error: stream did not contain valid UTF-8
$ cargo run -q --bin readers -- bytes mixed.txt
1: café
2: na�ve
3: end
$ printf 'one two\nthree\n' | cargo run -q --bin readers -- all -
14 bytes, 2 lines, 3 words
$ cargo run -q --bin readers -- check < /dev/null
stdin is a terminal:  false
stdout is a terminal: false
```

The file contains a Latin-1 byte (`\xef`) in an otherwise UTF-8 file, a common real-world situation. `lines()` stopped with an error; `read_until` + `from_utf8_lossy` processed everything. Tools like `grep` work on **bytes**; decide early whether your tool needs text (`String`) or can work on bytes (`Vec<u8>`, the `bstr` crate). `IsTerminal` (stable since 1.70) tells you whether a stream is an interactive terminal: use it to decide about colors, progress bars and prompts.

---

## 9. Colors and progress bars

### Colors

Rules for colored output:

1. Color only when writing to a **terminal** (`IsTerminal`), never into a pipe or file unless asked.
2. Respect **`NO_COLOR`** (any non-empty value disables color, see no-color.org) and `CLICOLOR_FORCE`/`FORCE_COLOR` to force it.
3. Offer `--color auto|always|never`.
4. Never use color as the only carrier of meaning (accessibility, logs).

The `anstream` crate implements rules 1 and 2: its `stdout()` wrapper strips the ANSI escape codes when they should not be shown. Styles come from any styling crate; here `owo-colors`. (Clap uses the same `anstream`/`anstyle` stack for its own help colors.)

```toml
# file: pretty/Cargo.toml
[package]
name = "pretty"
version = "0.1.0"
edition = "2024"

[dependencies]
anstream = "1.0.1"
clap = { version = "4.6.10", features = ["derive"] }
indicatif = { version = "0.18.6", features = ["in_memory"] }
owo-colors = "4.4.2"
```

```rust
// file: pretty/src/bin/colors.rs
use std::io::Write;

use clap::{Parser, ValueEnum};
use owo_colors::OwoColorize;

#[derive(Clone, Copy, ValueEnum)]
enum When {
    Auto,
    Always,
    Never,
}

#[derive(Parser)]
struct Cli {
    #[arg(long, value_enum, default_value_t = When::Auto)]
    color: When,
}

fn main() {
    let cli = Cli::parse();
    // Global choice for anstream: Auto looks at the terminal and NO_COLOR.
    match cli.color {
        When::Auto => anstream::ColorChoice::Auto.write_global(),
        When::Always => anstream::ColorChoice::Always.write_global(),
        When::Never => anstream::ColorChoice::Never.write_global(),
    }
    let mut out = anstream::stdout();
    writeln!(out, "{} 3 files checked", "ok:".green().bold()).unwrap();
    writeln!(out, "{} unused variable `x`", "warning:".yellow().bold()).unwrap();
    writeln!(out, "{} {}", "error:".red().bold(), "cannot open file".underline()).unwrap();
}
```

`cat -v` makes the escape codes visible (`^[` is the ESC character):

```console
$ cd pretty
$ cargo run -q --bin colors | cat -v
ok: 3 files checked
warning: unused variable `x`
error: cannot open file
$ cargo run -q --bin colors -- --color always | cat -v
^[[1m^[[32mok:^[[39m^[[0m 3 files checked
^[[1m^[[33mwarning:^[[39m^[[0m unused variable `x`
^[[1m^[[31merror:^[[39m^[[0m ^[[4mcannot open file^[[0m
$ env -u NO_COLOR CLICOLOR_FORCE=1 cargo run -q --bin colors | cat -v
^[[1m^[[32mok:^[[39m^[[0m 3 files checked
^[[1m^[[33mwarning:^[[39m^[[0m unused variable `x`
^[[1m^[[31merror:^[[39m^[[0m ^[[4mcannot open file^[[0m
$ NO_COLOR=1 CLICOLOR_FORCE=1 cargo run -q --bin colors | cat -v
ok: 3 files checked
warning: unused variable `x`
error: cannot open file
```

In the first run, the output was a pipe, so `Auto` stripped the colors. `--color always` and `CLICOLOR_FORCE=1` forced them (the latter only after removing the `NO_COLOR` variable that this guide's test environment sets). With both variables set, `NO_COLOR` won. `\x1b[32m` is "green", `\x1b[1m` "bold", `\x1b[0m` "reset all", `\x1b[4m` "underline".

### Progress bars with `indicatif`

```rust
// file: pretty/src/bin/progress.rs
use std::time::Duration;

use indicatif::{InMemoryTerm, MultiProgress, ProgressBar, ProgressDrawTarget, ProgressStyle, TermLike};

fn work(pb: &ProgressBar, n: u64) {
    for i in 0..n {
        pb.set_message(format!("file-{i}.dat"));
        std::thread::sleep(Duration::from_millis(1));
        pb.inc(1);
    }
    pb.finish_with_message("done");
}

fn main() {
    let style = ProgressStyle::with_template("{prefix:>8} [{bar:20}] {pos:>3}/{len} {msg}")
        .unwrap()
        .progress_chars("=> ");

    // 1. The normal way: draws on stderr, but only if stderr is a terminal.
    let pb = ProgressBar::new(50).with_style(style.clone()).with_prefix("normal");
    work(&pb, 50);
    // println on the bar prints a line without breaking the drawing...
    // ...but only when the bar is visible: here it prints nothing.
    pb.println("this line is not printed when the bar is hidden");
    println!("is_hidden = {}", pb.is_hidden());

    // 2. Draw into an in-memory terminal to see what users would see.
    let term = InMemoryTerm::new(4, 60);
    let pb = ProgressBar::with_draw_target(Some(40), ProgressDrawTarget::term_like(Box::new(term.clone())))
        .with_style(style.clone())
        .with_prefix("copy");
    pb.inc(15);
    pb.set_message("big.iso");
    pb.tick();
    println!("{}", term.contents());

    // 3. Several bars at once.
    let term = InMemoryTerm::new(4, 60);
    let multi = MultiProgress::with_draw_target(ProgressDrawTarget::term_like(Box::new(term.clone())));
    let a = multi.add(ProgressBar::new(10).with_style(style.clone()).with_prefix("fetch"));
    let b = multi.add(ProgressBar::new(10).with_style(style).with_prefix("build"));
    a.set_position(10);
    a.finish_with_message("ok");
    b.set_position(3);
    b.set_message("compiling");
    println!("{}", term.contents());
    let _ = term.height(); // TermLike: the trait behind custom draw targets
}
```

```console
$ cd pretty
$ cargo run -q --bin progress
is_hidden = true
    copy [=======>            ]  15/40 big.iso
   fetch [====================]  10/10 ok
   build [======>             ]   3/10 compiling
```

What to know about `indicatif`:

- A bar draws on **stderr** by default and **only when it is a terminal**, so piping or redirecting your tool produces clean output automatically. `ProgressBar::hidden()` disables it explicitly (for a `--quiet` flag).
- Updates are rate-limited (20 per second by default), so calling `inc` millions of times is cheap.
- `pb.println()` and `pb.suspend(|| ...)` print a normal line above the bar without corrupting it; use them instead of `println!` while a bar is active. Note in the output above that `pb.println` printed **nothing**: on a hidden bar it is a no-op, so do not use it for messages that must always appear.
- The in-memory terminal (feature `in_memory`) is the way to test what a bar looks like; the `{bar}` shows `=` for done, `>` for the head and spaces for the rest, as set by `progress_chars("=> ")`. Logging crates need the same care (`indicatif-log-bridge`, `tracing-indicatif`).
- Template keys: `{bar}`, `{wide_bar}`, `{pos}`, `{len}`, `{percent}`, `{bytes}`, `{total_bytes}`, `{bytes_per_sec}`, `{elapsed}`, `{eta}`, `{msg}`, `{prefix}`, `{spinner}`; style with `{bar:40.cyan/blue}`.
- `ProgressBar::new_spinner()` with `enable_steady_tick(Duration::from_millis(100))` for work of unknown length; `iter.progress()` (trait `ProgressIterator`) wraps an iterator.
- For interactive prompts (confirmations, selections, passwords), use `dialoguer` (0.12.1) or `inquire`; only prompt when stdin is a terminal, and offer a flag (`--yes`) for scripts.

---

## 10. File-system tools

The standard library covers single files and directories (`std::fs`, `std::path`; see [guide 03](03-std-collections-errors-io.md)). For tools you usually also need: walking a tree efficiently, honoring `.gitignore`, matching globs, writing files safely, temporary files, and fast access to large files. The crates below are the ones `ripgrep`, `fd` and Cargo itself use.

```toml
# file: fstools/Cargo.toml
[package]
name = "fstools"
version = "0.1.0"
edition = "2024"

[dependencies]
anyhow = "1.0.105"
globset = "0.4.22"
ignore = "0.4.35"
memmap2 = "0.9.12"
tempfile = "3.27.0"
walkdir = "3.0.0"
```

A small tree to work on (the `.gitignore` excludes `target/` and `*.log`):

```console
$ mkdir -p fstools/tree/src/net fstools/tree/target/debug fstools/tree/.git fstools/tree/.cache
$ cd fstools/tree
$ printf 'fn main() {}\n' > src/main.rs
$ printf 'pub mod net;\n' > src/lib.rs
$ printf '// tcp\n' > src/net/tcp.rs
$ printf 'notes\n' > README.md
$ printf 'debug log\n' > app.log
$ printf 'binary\n' > target/debug/app
$ printf 'cached\n' > .cache/data
$ printf 'target/\n*.log\n' > .gitignore
$ ln -s src/main.rs link-to-main.rs
```

### Walking a tree with `walkdir`

```rust
// file: fstools/src/bin/walk.rs
use walkdir::WalkDir;

fn main() -> anyhow::Result<()> {
    let root = std::env::args().nth(1).unwrap_or_else(|| ".".into());

    println!("== everything, sorted, with depth and type");
    for entry in WalkDir::new(&root).sort_by_file_name() {
        let entry = entry?;
        let kind = if entry.file_type().is_dir() {
            "dir "
        } else if entry.path_is_symlink() {
            "link"
        } else {
            "file"
        };
        println!("{} {kind} {}", entry.depth(), entry.path().display());
    }

    println!("== files only, skipping hidden directories and target/ (pruned, not filtered)");
    let walker = WalkDir::new(&root).sort_by_file_name().into_iter().filter_entry(|e| {
        let name = e.file_name().to_string_lossy();
        // Returning false for a directory skips its whole subtree.
        e.depth() == 0 || !(name.starts_with('.') || name == "target")
    });
    for entry in walker {
        let entry = entry?;
        if entry.file_type().is_file() {
            println!("{}", entry.path().display());
        }
    }

    println!("== at most depth 1");
    for entry in WalkDir::new(&root).min_depth(1).max_depth(1).sort_by_file_name() {
        println!("{}", entry?.file_name().to_string_lossy());
    }
    Ok(())
}
```

```console
$ cd fstools
$ cargo run -q --bin walk -- tree
== everything, sorted, with depth and type
0 dir  tree
1 dir  tree/.cache
2 file tree/.cache/data
1 dir  tree/.git
1 file tree/.gitignore
1 file tree/README.md
1 file tree/app.log
1 link tree/link-to-main.rs
1 dir  tree/src
2 file tree/src/lib.rs
2 file tree/src/main.rs
2 dir  tree/src/net
3 file tree/src/net/tcp.rs
1 dir  tree/target
2 dir  tree/target/debug
3 file tree/target/debug/app
== files only, skipping hidden directories and target/ (pruned, not filtered)
tree/README.md
tree/app.log
tree/src/lib.rs
tree/src/main.rs
tree/src/net/tcp.rs
== at most depth 1
.cache
.git
.gitignore
README.md
app.log
link-to-main.rs
src
target
```

Key points:

- `filter_entry` **prunes**: returning `false` for a directory means walkdir never even opens it, which matters for huge `node_modules` or `target` trees. Filtering the iterator afterwards with `.filter()` would still descend into them.
- Symbolic links are **not followed** by default (the link is reported as an entry; `follow_links(true)` follows them and detects loops).
- Each entry is a `Result`: permission errors and files that disappear during the walk are normal on real systems. Decide whether to stop (`?`) or report and continue.
- Without `sort_by_file_name()`, the order is whatever the operating system returns, which differs between file systems.
- **walkdir 3.0** (released in December 2026) is a rewrite that opens directories relative to their parent's file descriptor (`openat`), which makes walks robust against directories being renamed or replaced by symlinks during the walk, and slightly faster. Its `Metadata` and `FileType` are now walkdir's own types (mirrors of `std::fs`), and the `walkdir::Result` alias is gone; most 2.x code compiles unchanged.

### Honoring `.gitignore` with `ignore`

The `ignore` crate (from ripgrep) walks a tree while applying `.gitignore`, `.ignore`, global git excludes and hidden-file rules, exactly like `rg` and `fd` do. It also has a parallel walker.

```rust
// file: fstools/src/bin/ignorewalk.rs
use std::sync::atomic::{AtomicUsize, Ordering};

use ignore::{WalkBuilder, WalkState};

fn main() -> anyhow::Result<()> {
    let root = std::env::args().nth(1).unwrap_or_else(|| ".".into());

    println!("== default rules: .gitignore, hidden files skipped");
    for entry in WalkBuilder::new(&root).sort_by_file_name(|a, b| a.cmp(b)).build() {
        let entry = entry?;
        if entry.file_type().is_some_and(|t| t.is_file()) {
            println!("{}", entry.path().display());
        }
    }

    println!("== include hidden files, still honoring .gitignore");
    let walker = WalkBuilder::new(&root).hidden(false).sort_by_file_name(|a, b| a.cmp(b)).build();
    for entry in walker {
        let entry = entry?;
        // .git itself is not in .gitignore; tools skip it explicitly.
        if entry.path().components().any(|c| c.as_os_str() == ".git") {
            continue;
        }
        if entry.file_type().is_some_and(|t| t.is_file()) {
            println!("{}", entry.path().display());
        }
    }

    println!("== parallel walk, counting .rs files");
    let count = AtomicUsize::new(0);
    WalkBuilder::new(&root).threads(4).build_parallel().run(|| {
        // This closure runs once per thread and returns the per-entry visitor.
        Box::new(|entry| {
            if let Ok(e) = entry {
                if e.path().extension().is_some_and(|x| x == "rs") {
                    count.fetch_add(1, Ordering::Relaxed);
                }
            }
            WalkState::Continue
        })
    });
    println!("{} Rust files", count.load(Ordering::Relaxed));
    Ok(())
}
```

```console
$ cd fstools
$ cargo run -q --bin ignorewalk -- tree
== default rules: .gitignore, hidden files skipped
tree/README.md
tree/src/lib.rs
tree/src/main.rs
tree/src/net/tcp.rs
== include hidden files, still honoring .gitignore
tree/.cache/data
tree/.gitignore
tree/README.md
tree/src/lib.rs
tree/src/main.rs
tree/src/net/tcp.rs
== parallel walk, counting .rs files
4 Rust files
```

`app.log` and `target/` disappeared because of `.gitignore`, and `.cache/` and `.gitignore` because they are hidden. The `ignore` crate applies `.gitignore` files only inside a git repository by default (it looks for a `.git` directory, which is why the tree has one); `require_git(false)` applies them everywhere. Other useful settings: `.git_ignore(false)`, `.add_custom_ignore_filename(".myignore")`, `.max_depth(Some(2))`, `.follow_links(true)`, and `.types(...)` with `ignore::types::TypesBuilder` for ripgrep-style file types (`rust`, `py`, …).

### Globs with `globset`

```rust
// file: fstools/src/bin/globs.rs
use globset::{Glob, GlobSetBuilder};

fn main() -> anyhow::Result<()> {
    // One glob.
    let rs = Glob::new("**/*.rs")?.compile_matcher();
    for p in ["src/main.rs", "src/net/tcp.rs", "main.rs", "README.md"] {
        println!("{p:<16} matches **/*.rs: {}", rs.is_match(p));
    }

    // Many globs at once: a GlobSet tells you which ones matched, in one pass.
    let mut b = GlobSetBuilder::new();
    b.add(Glob::new("*.{md,txt}")?); // 0: braces = alternatives
    b.add(Glob::new("src/**")?); // 1
    b.add(Glob::new("**/test_*.rs")?); // 2
    b.add(Glob::new("[!.]*.log")?); // 3: character class with negation
    let set = b.build()?;
    for p in ["README.md", "src/net/tcp.rs", "src/test_io.rs", "app.log", ".hidden.log"] {
        println!("{p:<16} matched globs {:?}", set.matches(p));
    }

    // In globset, * does not cross / only if literal_separator is set.
    let star = Glob::new("src/*.rs")?.compile_matcher();
    let strict = globset::GlobBuilder::new("src/*.rs").literal_separator(true).build()?.compile_matcher();
    println!("src/*.rs vs src/net/tcp.rs: default {}, literal_separator {}", star.is_match("src/net/tcp.rs"), strict.is_match("src/net/tcp.rs"));
    Ok(())
}
```

```console
$ cd fstools
$ cargo run -q --bin globs
src/main.rs      matches **/*.rs: true
src/net/tcp.rs   matches **/*.rs: true
main.rs          matches **/*.rs: true
README.md        matches **/*.rs: false
README.md        matched globs [0]
src/net/tcp.rs   matched globs [1]
src/test_io.rs   matched globs [1, 2]
app.log          matched globs [3]
.hidden.log      matched globs []
src/*.rs vs src/net/tcp.rs: default true, literal_separator false
```

Two surprises in this output. `**/*.rs` matches `main.rs` too: `**/` may match zero directories. And by default, **`*` in `globset` also matches `/`**, so `src/*.rs` matched `src/net/tcp.rs`. That differs from shells and `.gitignore`, where `*` stops at a separator. Use `GlobBuilder::literal_separator(true)` when you want shell semantics. A `GlobSet` matches a path against hundreds of globs in one pass, which is how ripgrep implements `--glob` and file types efficiently.

The simpler `glob` crate (0.3.4) expands a pattern against the file system directly (`glob::glob("src/**/*.rs")?` yields paths). Remember that on Unix the **shell** expands unquoted globs before your program runs (`tool *.rs` receives a list of files), while on Windows `cmd.exe` and PowerShell do not: a portable tool that accepts patterns should expand them itself.

### Atomic writes and temporary files

Writing a file in place (`File::create` + `write_all`) has a window during which the file is empty or half-written. If the program crashes, the machine loses power, or another process reads at that moment, they see a broken file. The safe pattern:

1. Write to a **temporary file in the same directory** (same file system, so the rename is atomic).
2. `sync_all()` it (data and metadata reach the disk).
3. **Rename** it over the target: readers see either the old or the new file, never a mix.
4. Optionally `fsync` the directory, so the rename itself is durable.

`tempfile::NamedTempFile::new_in(dir)` + `persist(target)` does steps 1 and 3, and deletes the temporary file automatically if anything fails before `persist`.

```rust
// file: fstools/src/bin/atomic.rs
use std::fs;
use std::io::Write;
use std::path::Path;

use anyhow::{Context, Result};
use tempfile::{NamedTempFile, tempdir};

/// Replace `path` atomically with `contents`.
fn write_atomic(path: &Path, contents: &[u8]) -> Result<()> {
    let dir = path.parent().filter(|p| !p.as_os_str().is_empty()).unwrap_or(Path::new("."));
    let mut tmp = NamedTempFile::new_in(dir).context("create temp file")?;
    tmp.write_all(contents)?;
    tmp.as_file().sync_all()?; // flush to disk before the rename
    tmp.persist(path).with_context(|| format!("rename into {}", path.display()))?;
    #[cfg(unix)]
    fs::File::open(dir)?.sync_all()?; // make the rename durable
    Ok(())
}

fn main() -> Result<()> {
    // A temporary directory, deleted (with its contents) when `dir` is dropped.
    let dir = tempdir()?;
    let target = dir.path().join("settings.json");

    write_atomic(&target, br#"{"version": 1}"#)?;
    write_atomic(&target, br#"{"version": 2}"#)?;
    println!("content: {}", fs::read_to_string(&target)?);
    let names: Vec<_> = fs::read_dir(dir.path())?.map(|e| e.unwrap().file_name()).collect();
    println!("files in dir: {names:?} (no temporary files left)");

    // A temporary file that is never given a name in the directory listing
    // on Linux (O_TMPFILE when available): ideal for scratch data.
    let mut scratch = tempfile::tempfile()?;
    writeln!(scratch, "scratch data")?;
    println!("scratch file size: {}", scratch.metadata()?.len());

    let path = dir.path().to_path_buf();
    drop(dir); // explicit: delete now and report errors with dir.close()?
    println!("temp dir still exists after drop: {}", path.exists());
    Ok(())
}
```

```console
$ cd fstools
$ cargo run -q --bin atomic
content: {"version": 2}
files in dir: ["settings.json"] (no temporary files left)
scratch file size: 13
temp dir still exists after drop: false
```

Notes: `tempfile` creates files with random names and exclusive creation (`O_EXCL`), so it is safe against attackers who pre-create predictable names in `/tmp`. On Windows, `persist` can fail if another process has the target open; retry or report. Atomic replacement also loses the original file's permissions and owner unless you copy them to the temporary file first. The `atomic-write-file` crate packages all of this.

### Memory-mapped files with `memmap2`

A **memory map** makes a file's contents appear as a byte slice; the operating system loads pages on demand. For large files read randomly, or read once by a fast scanner, it avoids copying into a buffer.

```rust
// file: fstools/src/bin/mmap.rs
use std::fs::File;
use std::io::{BufRead, BufReader};

use memmap2::Mmap;

fn main() -> anyhow::Result<()> {
    let path = std::env::args().nth(1).expect("usage: mmap FILE");
    let file = File::open(&path)?;

    // SAFETY: the file must not be modified (or truncated) by anyone while
    // it is mapped; otherwise reading the slice is undefined behavior or SIGBUS.
    let map = unsafe { Mmap::map(&file)? };
    let data: &[u8] = &map; // Mmap derefs to [u8]

    let lines = data.iter().filter(|&&b| b == b'\n').count();
    let errors = data.split(|&b| b == b'\n').filter(|l| l.starts_with(b"ERROR")).count();
    println!("mmap:      {} bytes, {lines} lines, {errors} ERROR lines", data.len());

    // The same with buffered reading, for comparison.
    let mut reader = BufReader::new(File::open(&path)?);
    let (mut n, mut e, mut buf) = (0, 0, Vec::new());
    while reader.read_until(b'\n', &mut buf)? > 0 {
        n += 1;
        if buf.starts_with(b"ERROR") {
            e += 1;
        }
        buf.clear();
    }
    println!("BufReader: {n} lines, {e} ERROR lines");
    Ok(())
}
```

```console
$ cd fstools
$ for i in $(seq 1 100000); do if [ $((i % 1000)) -eq 0 ]; then echo "ERROR something $i"; else echo "INFO all good $i"; fi; done > big.log
$ cargo run -q --release --bin mmap -- big.log
mmap:      1989095 bytes, 100000 lines, 100 ERROR lines
BufReader: 100000 lines, 100 ERROR lines
```

Memory maps are `unsafe` for a real reason: Rust assumes a `&[u8]` never changes while you hold it, but another process can modify or **truncate** the file underneath, and touching a page beyond the new end raises `SIGBUS`. Use them for files you control (databases, indexes, build artifacts), and prefer buffered reads for arbitrary user files; ripgrep, for instance, uses mmap only in specific cases. For **sequential** reading, a large `BufReader` is usually just as fast.

---

## 11. Complete example: a grep-like tool

`rgrep` combines most of the above: Clap with validation, `regex`, recursive search honoring `.gitignore` (the `ignore` crate), reading standard input with `-`, binary-file detection, line numbers, counts, file lists, colors only on terminals, a buffered locked output, `BrokenPipe` handling, and **grep's exit codes**: 0 when something matched, 1 when nothing matched, 2 on errors.

```toml
# file: rgrep/Cargo.toml
[package]
name = "rgrep"
version = "0.1.0"
edition = "2024"

[dependencies]
anstream = "1.0.1"
anyhow = "1.0.105"
clap = { version = "4.6.10", features = ["derive"] }
ignore = "0.4.35"
owo-colors = "4.4.2"
regex = "1.13.2"
```

```rust
// file: rgrep/src/main.rs
use std::fs::File;
use std::io::{self, BufRead, BufReader, ErrorKind, Write};
use std::path::{Path, PathBuf};
use std::process::ExitCode;

use clap::{ArgAction, Parser};
use ignore::WalkBuilder;
use owo_colors::OwoColorize;
use regex::bytes::{Regex, RegexBuilder};

/// Search for a regular expression in files (a small grep).
#[derive(Debug, Parser)]
#[command(name = "rgrep", version)]
struct Cli {
    /// The regular expression
    pattern: String,

    /// Files or directories to search ("-" = standard input; default: ".")
    paths: Vec<PathBuf>,

    /// Case-insensitive search
    #[arg(short = 'i', long)]
    ignore_case: bool,

    /// Match whole words only
    #[arg(short = 'w', long)]
    word: bool,

    /// Select non-matching lines
    #[arg(short = 'v', long)]
    invert: bool,

    /// Print only a count of matching lines per file
    #[arg(short = 'c', long, conflicts_with = "files_with_matches")]
    count: bool,

    /// Print only the names of files with matches
    #[arg(short = 'l', long)]
    files_with_matches: bool,

    /// Do not print line numbers
    #[arg(short = 'N', long = "no-line-number", action = ArgAction::SetFalse)]
    line_number: bool,

    /// Stop after NUM matching lines per file
    #[arg(short = 'm', long, value_name = "NUM")]
    max_count: Option<u64>,

    /// Also search hidden and ignored files
    #[arg(short = 'u', long)]
    unrestricted: bool,
}

struct Searcher {
    re: Regex,
    cli: Cli,
    multiple: bool, // print file names?
}

#[derive(Default)]
struct Outcome {
    matched: bool,
    errors: bool,
}

impl Searcher {
    fn search_reader<R: BufRead>(&self, name: &str, mut reader: R, out: &mut impl Write) -> io::Result<bool> {
        let mut line = Vec::new();
        let (mut lineno, mut hits) = (0u64, 0u64);
        while reader.read_until(b'\n', &mut line)? > 0 {
            lineno += 1;
            if lineno == 1 && line.contains(&0) {
                // A NUL byte in the first line: treat as binary, like grep.
                if self.re.is_match(&line) || self.has_match(&mut reader)? {
                    writeln!(out, "{name}: binary file matches")?;
                    return Ok(true);
                }
                return Ok(false);
            }
            let is_match = self.re.is_match(&line) != self.cli.invert;
            if is_match {
                hits += 1;
                if self.cli.files_with_matches {
                    writeln!(out, "{}", name.magenta())?;
                    return Ok(true);
                }
                if !self.cli.count {
                    self.print_line(name, lineno, &line, out)?;
                }
                if self.cli.max_count == Some(hits) {
                    break;
                }
            }
            line.clear();
        }
        if self.cli.count {
            if self.multiple {
                write!(out, "{}:", name.magenta())?;
            }
            writeln!(out, "{hits}")?;
        }
        Ok(hits > 0)
    }

    fn has_match<R: BufRead>(&self, reader: &mut R) -> io::Result<bool> {
        let mut rest = Vec::new();
        reader.read_to_end(&mut rest)?;
        Ok(self.re.is_match(&rest))
    }

    fn print_line(&self, name: &str, lineno: u64, line: &[u8], out: &mut impl Write) -> io::Result<()> {
        if self.multiple {
            write!(out, "{}:", name.magenta())?;
        }
        if self.cli.line_number {
            write!(out, "{}:", lineno.green())?;
        }
        let line = line.strip_suffix(b"\n").unwrap_or(line);
        let line = line.strip_suffix(b"\r").unwrap_or(line);
        // Highlight each match (styles are stripped by anstream when not a terminal).
        let mut last = 0;
        if !self.cli.invert {
            for m in self.re.find_iter(line) {
                out.write_all(&line[last..m.start()])?;
                write!(out, "{}", String::from_utf8_lossy(m.as_bytes()).red().bold())?;
                last = m.end();
            }
        }
        out.write_all(&line[last..])?;
        out.write_all(b"\n")
    }

    fn search_path(&self, path: &Path, out: &mut impl Write, outcome: &mut Outcome) -> io::Result<()> {
        if path == Path::new("-") {
            outcome.matched |= self.search_reader("(standard input)", io::stdin().lock(), out)?;
            return Ok(());
        }
        let walker = WalkBuilder::new(path)
            .standard_filters(!self.cli.unrestricted)
            .sort_by_file_name(|a, b| a.cmp(b))
            .build();
        for entry in walker {
            let entry = match entry {
                Ok(e) => e,
                Err(e) => {
                    eprintln!("rgrep: {e}");
                    outcome.errors = true;
                    continue;
                }
            };
            if !entry.file_type().is_some_and(|t| t.is_file()) {
                continue;
            }
            let name = entry.path().display().to_string();
            match File::open(entry.path()) {
                Ok(f) => outcome.matched |= self.search_reader(&name, BufReader::new(f), out)?,
                Err(e) => {
                    eprintln!("rgrep: {name}: {e}");
                    outcome.errors = true;
                }
            }
        }
        Ok(())
    }
}

fn run(cli: Cli) -> anyhow::Result<Outcome> {
    let mut pattern = cli.pattern.clone();
    if cli.word {
        pattern = format!(r"\b(?:{pattern})\b");
    }
    let re = RegexBuilder::new(&pattern).case_insensitive(cli.ignore_case).build()?;
    let mut paths = cli.paths.clone();
    if paths.is_empty() {
        paths.push(PathBuf::from("."));
    }
    let multiple = paths.len() > 1 || paths[0].is_dir();
    let searcher = Searcher { re, cli, multiple };

    let mut out = io::BufWriter::new(anstream::stdout().lock());
    let mut outcome = Outcome::default();
    for p in &paths {
        searcher.search_path(p, &mut out, &mut outcome)?;
    }
    out.flush()?;
    Ok(outcome)
}

fn main() -> ExitCode {
    let cli = Cli::parse();
    match run(cli) {
        Ok(o) if o.errors => ExitCode::from(2),
        Ok(o) if o.matched => ExitCode::SUCCESS,
        Ok(_) => ExitCode::from(1),
        Err(e) => {
            if let Some(io) = e.downcast_ref::<io::Error>() {
                if io.kind() == ErrorKind::BrokenPipe {
                    return ExitCode::SUCCESS;
                }
            }
            eprintln!("rgrep: {e}");
            ExitCode::from(2)
        }
    }
}
```

Some files to search:

```console
$ mkdir -p rgrep/demo/src rgrep/demo/.git rgrep/demo/target
$ cd rgrep/demo
$ printf 'use std::net::TcpListener;\nfn main() {\n    // TODO: handle errors\n    let todo = 1;\n}\n' > src/main.rs
$ printf 'pub fn parse() {}\n// todo: tests\n' > src/lib.rs
$ printf 'TODO list\n- write docs\r\n- todo app\n' > NOTES.md
$ printf 'TODO in build output\n' > target/out.txt
$ printf 'target/\n' > .gitignore
$ printf 'TODO\0binary\n' > data.bin
```

```console
$ cd rgrep/demo
$ cargo run -q -- TODO
./NOTES.md:1:TODO list
./data.bin: binary file matches
./src/main.rs:3:    // TODO: handle errors
$ cargo run -q -- -i todo src; echo "exit $?"
src/lib.rs:2:// todo: tests
src/main.rs:3:    // TODO: handle errors
src/main.rs:4:    let todo = 1;
exit 0
$ cargo run -q -- -iw todo -c .
./NOTES.md:2
./data.bin: binary file matches
./src/lib.rs:1
./src/main.rs:2
$ cargo run -q -- -l -u TODO
./NOTES.md
./data.bin: binary file matches
./src/main.rs
./target/out.txt
$ cargo run -q -- nothing-matches-this; echo "exit $?"
exit 1
$ cargo run -q -- 'unclosed(' ; echo "exit $?"
rgrep: regex parse error:
    unclosed(
            ^
error: unclosed group
exit 2
$ printf 'alpha\nbeta\ngamma\n' | cargo run -q -- -v -N e -; echo "exit $?"
alpha
gamma
exit 0
$ cargo run -q -- TODO missing-dir; echo "exit $?"
rgrep: missing-dir: IO error for operation on missing-dir: No such file or directory (os error 2)
exit 2
```

Walking through the results:

- Searching `.` by default honored `.gitignore` (no `target/out.txt`) and skipped hidden files; `-u` (unrestricted) searched them too. With several files, each line is prefixed with the file name, like `grep -r`.
- `data.bin` contains a NUL byte, so it is reported as "binary file matches" instead of printing binary garbage to the terminal. Real tools use a smarter heuristic (ripgrep looks for NUL bytes in the first buffer and also handles encodings with BOMs).
- `NOTES.md` has a Windows line ending (`\r\n`) on one line; `print_line` strips the `\r` so it does not end up in the output, where it would move the cursor to the start of the line in a terminal.
- `-w` wraps the pattern in `\b(?:...)\b`, `-i` uses `RegexBuilder::case_insensitive`. The regex is compiled **once**; the `regex` crate guarantees linear-time matching (no catastrophic backtracking), which is why it does not support look-around and backreferences. `regex::bytes::Regex` searches `&[u8]` directly, so invalid UTF-8 in files is no problem.
- The exit codes follow grep: 0 = at least one match, 1 = no match (not an error, which is why scripts can write `if rgrep -q ...`), 2 = an error (an invalid regex, a missing path). With `set -e` in a shell script, remember that "no match" is a non-zero exit code.
- Output goes through `anstream::stdout()`, so the highlighting codes are stripped automatically when the output is not a terminal, as in this test run. In a terminal, file names are magenta, line numbers green and matches bold red.

What a production version would add: parallel search (the `ignore` crate's `build_parallel`, with output per file collected in a buffer to avoid interleaving), memory maps for large files, context lines (`-A`/`-B`/`-C`), `--glob`/`--type` filters, and the `grep-searcher` crate, which is ripgrep's engine as a library.

---

## 12. Complete example: a du-like tool

`rdu` reports disk usage per directory, like `du -h --max-depth`. It shows: a walk that aggregates sizes up the tree, the difference between **apparent size** (file length) and **disk usage** (allocated blocks), counting **hard links** only once, human-readable sizes and sorting.

```toml
# file: rdu/Cargo.toml
[package]
name = "rdu"
version = "0.1.0"
edition = "2024"

[dependencies]
anyhow = "1.0.105"
clap = { version = "4.6.10", features = ["derive"] }
walkdir = "3.0.0"
```

```rust
// file: rdu/src/main.rs
use std::collections::{BTreeMap, HashSet};
use std::path::{Path, PathBuf};

use anyhow::Result;
use clap::Parser;
use walkdir::WalkDir;
// walkdir 3 has its own Metadata type, with its own Unix extension trait
// (std::os::unix::fs::MetadataExt does not apply to it).
#[cfg(unix)]
use walkdir::os::unix::MetadataExt;

/// Summarize disk usage of directories (a small du).
#[derive(Debug, Parser)]
#[command(name = "rdu")]
struct Cli {
    /// Directories to measure
    #[arg(default_value = ".")]
    paths: Vec<PathBuf>,

    /// Show directories up to this depth below each path
    #[arg(short = 'd', long, default_value_t = 1)]
    max_depth: usize,

    /// Use apparent sizes (file lengths) instead of disk usage
    #[arg(long)]
    apparent_size: bool,

    /// Print sizes in human-readable units (K, M, G)
    #[arg(short = 'H', long)]
    human: bool,

    /// Sort by size, largest first (default: by name)
    #[arg(short, long)]
    sort: bool,

    /// Include files in the listing, not only directories
    #[arg(short, long)]
    all: bool,
}

fn human(bytes: u64) -> String {
    const UNITS: [&str; 5] = ["B", "K", "M", "G", "T"];
    let mut size = bytes as f64;
    let mut unit = 0;
    while size >= 1024.0 && unit < UNITS.len() - 1 {
        size /= 1024.0;
        unit += 1;
    }
    if unit == 0 { format!("{bytes}B") } else { format!("{size:.1}{}", UNITS[unit]) }
}

/// Size of one file according to the chosen mode.
fn file_size(meta: &walkdir::Metadata, apparent: bool) -> u64 {
    #[cfg(unix)]
    if !apparent {
        return meta.blocks() * 512; // st_blocks is always in 512-byte units
    }
    let _ = apparent;
    meta.len()
}

fn measure(root: &Path, cli: &Cli, seen: &mut HashSet<(u64, u64)>) -> Result<Vec<(PathBuf, u64, bool)>> {
    // Total per directory, keyed by path (BTreeMap: sorted by name).
    let mut totals: BTreeMap<PathBuf, (u64, bool)> = BTreeMap::new();
    for entry in WalkDir::new(root) {
        let entry = match entry {
            Ok(e) => e,
            Err(e) => {
                eprintln!("rdu: {e}");
                continue;
            }
        };
        let meta = entry.metadata()?;
        let is_dir = meta.is_dir();
        let mut size = if is_dir { 0 } else { file_size(&meta, cli.apparent_size) };

        #[cfg(unix)]
        if !is_dir && meta.nlink() > 1 && !seen.insert((meta.dev(), meta.ino())) {
            size = 0; // another hard link to a file we already counted
        }
        let _ = &seen;

        if is_dir || cli.all {
            totals.entry(entry.path().to_path_buf()).or_insert((0, is_dir)).0 += size;
        }
        // Add the size to every ancestor directory up to the root.
        let mut dir = entry.path().parent();
        while let Some(d) = dir {
            if !d.starts_with(root) {
                break;
            }
            totals.entry(d.to_path_buf()).or_insert((0, true)).0 += size;
            if d == root {
                break;
            }
            dir = d.parent();
        }
    }
    let root_depth = root.components().count();
    Ok(totals
        .into_iter()
        .filter(|(p, _)| p.components().count() - root_depth <= cli.max_depth)
        .map(|(p, (s, d))| (p, s, d))
        .collect())
}

fn main() -> Result<()> {
    let cli = Cli::parse();
    let mut seen = HashSet::new();
    for root in &cli.paths {
        let mut rows = measure(root, &cli, &mut seen)?;
        if cli.sort {
            rows.sort_by(|a, b| b.1.cmp(&a.1).then_with(|| a.0.cmp(&b.0)));
        }
        for (path, size, _) in rows {
            let shown = if cli.human { human(size) } else { size.to_string() };
            println!("{shown:>8}  {}", path.display());
        }
    }
    Ok(())
}
```

```console
$ mkdir -p rdu/data/photos/2025 rdu/data/docs rdu/data/empty
$ cd rdu/data
$ head -c 300000 /dev/zero > photos/2025/a.jpg
$ head -c 120000 /dev/zero > photos/2025/b.jpg
$ head -c 5000 /dev/zero > photos/cover.png
$ head -c 1234 /dev/zero > docs/readme.txt
$ ln photos/2025/a.jpg docs/hardlink-to-a.jpg
$ truncate -s 50M docs/sparse.img
```

```console
$ cd rdu
$ cargo run -q -- --apparent-size data
52855034  data
52430034  data/docs
       0  data/empty
  425000  data/photos
$ cargo run -q -- --apparent-size -H -d 2 --sort data
   50.4M  data
   50.0M  data/docs
  415.0K  data/photos
  410.2K  data/photos/2025
      0B  data/empty
$ cargo run -q -- -H data
  428.0K  data
    4.0K  data/docs
      0B  data/empty
  424.0K  data/photos
$ du -h --max-depth=1 data | sort -k2
428K	data
4.0K	data/docs
0	data/empty
424K	data/photos
$ cargo run -q -- --apparent-size -a -d 3 data/docs
52730034  data/docs
  300000  data/docs/hardlink-to-a.jpg
    1234  data/docs/readme.txt
52428800  data/docs/sparse.img
```

What the numbers mean:

- **Apparent size** sums file lengths: `data/docs` is 50 MB because of `sparse.img`, created with `truncate -s 50M`. It is a **sparse file**: its length is 50 MiB, but no blocks are allocated for the holes. **Disk usage** (`st_blocks × 512`, the default here as in `du`) shows that `docs` really uses 4 KiB of disk, and `rdu -H` agrees exactly with `du -h`.
- The hard link `docs/hardlink-to-a.jpg` points to the same inode as `photos/2025/a.jpg`. In the whole-tree run it is counted once (the `(device, inode)` pair is remembered for files with `nlink > 1`), so `data/docs` is 52 430 034 bytes apparent; when `data/docs` is measured alone, the link is the first occurrence and is counted (52 730 034).
- Every file's size is added to **each ancestor** directory, then the listing is cut at `--max-depth`. Sizes of directories themselves (the directory entries' blocks) are ignored here for simplicity; `du` includes them, which is why small differences appear on some file systems.
- **walkdir 3** returns its own `walkdir::Metadata` type, so Unix details (`blocks`, `nlink`, `dev`, `ino`) come from `walkdir::os::unix::MetadataExt`, not from `std::os::unix::fs::MetadataExt`. The first version of this program imported nothing and got four "no method named `blocks`/`nlink`/`dev`/`ino`" errors, with a compiler hint pointing at the right trait.
- On Windows there are no blocks or inode numbers in this sense; the code falls back to the apparent size (`#[cfg(unix)]`). Real tools such as `dust` and `dua` use the Windows APIs for compressed sizes and file ids.

---

## 13. Processes and pipes

`std::process::Command` starts other programs. [Guide 03](03-std-collections-errors-io.md) covers the basics (`status`, `output`, arguments, environment); this section covers what systems tools need: connecting children with **pipes**, feeding input while reading output without deadlocks, **timeouts**, and reporting failures well.

```toml
# file: procs/Cargo.toml
[package]
name = "procs"
version = "0.1.0"
edition = "2024"

[dependencies]
anyhow = "1.0.105"
ctrlc = { version = "3.5.4", features = ["termination"] }
signal-hook = "0.4.6"
```

```rust
// file: procs/src/bin/pipeline.rs
use std::io::{BufRead, BufReader, ErrorKind, Read, Write};
use std::process::{Command, Stdio};
use std::thread;
use std::time::{Duration, Instant};

use anyhow::{Context, Result, bail};

fn main() -> Result<()> {
    // 1. output(): run to completion, capture stdout and stderr.
    let out = Command::new("sh").args(["-c", "echo out; echo err >&2; exit 3"]).output()?;
    println!(
        "1. status {:?}, code {:?}, stdout {:?}, stderr {:?}",
        out.status.success(),
        out.status.code(),
        String::from_utf8_lossy(&out.stdout),
        String::from_utf8_lossy(&out.stderr)
    );

    // 2. A pipeline like `printf ... | sort | uniq -c`: connect stdout -> stdin.
    let mut printf = Command::new("printf")
        .arg("pear\\napple\\npear\\nfig\\napple\\npear\\n")
        .stdout(Stdio::piped())
        .spawn()?;
    let mut sort = Command::new("sort")
        .stdin(Stdio::from(printf.stdout.take().unwrap())) // hand the pipe over
        .stdout(Stdio::piped())
        .spawn()?;
    let uniq = Command::new("uniq")
        .arg("-c")
        .stdin(Stdio::from(sort.stdout.take().unwrap()))
        .output()?; // waits for uniq; capture its output
    printf.wait()?;
    sort.wait()?;
    print!("2. pipeline:\n{}", String::from_utf8_lossy(&uniq.stdout));

    // 3. Write to a child's stdin AND read its stdout: do it from two threads.
    //    Writing everything first can deadlock: the child blocks writing its
    //    output (the pipe buffer is full, ~64 KiB) while we block writing input.
    let mut child = Command::new("tr").arg("a-z").arg("A-Z").stdin(Stdio::piped()).stdout(Stdio::piped()).spawn()?;
    let mut stdin = child.stdin.take().unwrap();
    let writer = thread::spawn(move || -> std::io::Result<()> {
        for i in 0..20_000 {
            writeln!(stdin, "line number {i}")?;
        }
        Ok(()) // dropping stdin closes the pipe: the child sees end-of-file
    });
    let mut upper = String::new();
    child.stdout.take().unwrap().read_to_string(&mut upper)?;
    writer.join().unwrap()?;
    child.wait()?;
    println!("3. {} bytes back, last line {:?}", upper.len(), upper.lines().last().unwrap());

    // 4. Stream a child's output line by line while it runs.
    let mut child = Command::new("sh")
        .args(["-c", "for i in 1 2 3; do echo tick $i; sleep 0.05; done"])
        .stdout(Stdio::piped())
        .spawn()?;
    for line in BufReader::new(child.stdout.take().unwrap()).lines() {
        println!("4. got {:?}", line?);
    }
    child.wait()?;

    // 5. A timeout: poll try_wait, kill when too late.
    let mut child = Command::new("sleep").arg("10").spawn()?;
    let start = Instant::now();
    let status = loop {
        if let Some(status) = child.try_wait()? {
            break status;
        }
        if start.elapsed() > Duration::from_millis(200) {
            child.kill()?; // SIGKILL on Unix
            break child.wait()?; // always wait: otherwise the child stays a zombie
        }
        thread::sleep(Duration::from_millis(20));
    };
    #[cfg(unix)]
    {
        use std::os::unix::process::ExitStatusExt;
        println!("5. timed out: code {:?}, signal {:?}", status.code(), status.signal());
    }

    // 6. A program that does not exist: a clear, specific error.
    match Command::new("no-such-tool").arg("--version").output() {
        Err(e) if e.kind() == ErrorKind::NotFound => println!("6. no-such-tool is not installed (not found in PATH)"),
        Err(e) => bail!(e),
        Ok(_) => println!("6. unexpected"),
    }

    // 7. Environment and working directory for the child only.
    let out = Command::new("sh")
        .args(["-c", "echo $GREETING from $(basename $PWD)"])
        .env("GREETING", "hello")
        .current_dir("/tmp")
        .output()
        .context("running sh")?;
    print!("7. {}", String::from_utf8_lossy(&out.stdout));
    Ok(())
}
```

```console
$ cd procs
$ cargo run -q --bin pipeline
1. status false, code Some(3), stdout "out\n", stderr "err\n"
2. pipeline:
      2 apple
      1 fig
      3 pear
3. 348890 bytes back, last line "LINE NUMBER 19999"
4. got "tick 1"
4. got "tick 2"
4. got "tick 3"
5. timed out: code None, signal Some(9)
6. no-such-tool is not installed (not found in PATH)
7. hello from tmp
```

Rules worth remembering:

- **Always `wait()`** for a spawned child (or use `output()`/`status()`, which wait for you). An exited child that was never waited for stays in the process table as a **zombie** until the parent exits. Dropping a `Child` does *not* wait or kill.
- `Stdio::piped()` creates a pipe, `Stdio::inherit()` (the default for `spawn`/`status`) shares the parent's stream, `Stdio::null()` discards, and `Stdio::from(file_or_child_stdout)` connects anything with a file descriptor.
- A child killed by a signal has **no exit code** (`code()` is `None`); on Unix `ExitStatusExt::signal()` gives the signal number (9 = `SIGKILL` above).
- `Command` does **not** use a shell: arguments are passed as-is, without word splitting, globbing or variable expansion. That is safer: never build a shell command line from user input (`sh -c` + `format!` is how command-injection bugs happen). Use `sh -c` only with fixed scripts, as in these demos.
- The program is looked up in `PATH`; `which`-style checks are rarely needed, because `spawn` reports `NotFound`. On Windows, `Command` also tries `.exe`, and running `.bat`/`.cmd` files has special, carefully escaped rules.
- Unix extensions in `std::os::unix::process::CommandExt`: `exec()` (replace the current process, like `execvp`), `process_group(0)` (start the child in its own process group, so a terminal Ctrl-C does not reach it), `uid`/`gid`, `pre_exec` (`unsafe`, runs in the child before `exec`). For async code, `tokio::process::Command` has the same API with `.await` ([guide 05](05-concurrency-and-async.md)).

---

## 14. Signals

A **signal** is an asynchronous notification from the kernel or another process: `SIGINT` (Ctrl-C in a terminal), `SIGTERM` (polite request to stop, sent by `kill`, systemd, Docker and Kubernetes), `SIGHUP` (terminal closed; by convention "reload configuration" for daemons), `SIGUSR1`/`SIGUSR2` (application-defined), `SIGKILL` and `SIGSTOP` (cannot be caught). By default `SIGINT` and `SIGTERM` kill the process immediately: no destructors, no flushing, half-written files.

Signal handlers run in a very restricted context (they interrupt the program at an arbitrary instruction; almost nothing is safe to do in them, not even allocating or locking). The crates below do the one safe thing (set a flag or write to a pipe) and let your normal code react.

### Ctrl-C and `SIGTERM` with `ctrlc`

```rust
// file: procs/src/bin/worker.rs
use std::sync::Arc;
use std::sync::atomic::{AtomicBool, Ordering};
use std::thread;
use std::time::Duration;

fn main() -> anyhow::Result<()> {
    std::fs::write("worker.pid", std::process::id().to_string())?;

    let running = Arc::new(AtomicBool::new(true));
    let r = running.clone();
    // With the "termination" feature, the handler also runs on SIGTERM and SIGHUP.
    ctrlc::set_handler(move || {
        r.store(false, Ordering::SeqCst);
    })?;

    println!("worker: started, waiting for a signal");
    let mut batches = 0;
    while running.load(Ordering::SeqCst) {
        batches += 1; // ... one unit of work: keep it short, then check the flag
        thread::sleep(Duration::from_millis(50));
    }
    // Graceful shutdown: finish the current item, flush, remove temporary files.
    println!("worker: stop requested after {} batches, cleaning up", if batches > 0 { "some" } else { "no" });
    std::fs::remove_file("worker.pid")?;
    println!("worker: bye");
    Ok(())
}
```

```console
$ cd procs
$ cargo build -q --bin worker
$ cargo run -q --bin worker & sleep 1; kill -TERM $(cat worker.pid); wait; ls worker.pid 2>&1
worker: started, waiting for a signal
worker: stop requested after some batches, cleaning up
worker: bye
ls: cannot access 'worker.pid': No such file or directory
```

### Several signals with `signal-hook`

`signal-hook` gives fine-grained control: an iterator of incoming signals on a dedicated thread, flags registered per signal, and integration with `mio`/Tokio/`async-std`. A daemon typically reloads on `SIGHUP`, reports status on `SIGUSR1`, and shuts down on `SIGTERM`/`SIGINT`:

```rust
// file: procs/src/bin/daemon.rs
use std::sync::mpsc;
use std::thread;
use std::time::Duration;

use signal_hook::consts::{SIGHUP, SIGINT, SIGTERM, SIGUSR1};
use signal_hook::iterator::Signals;

enum Event {
    Reload,
    Status,
    Shutdown(&'static str),
}

fn main() -> anyhow::Result<()> {
    std::fs::write("daemon.pid", std::process::id().to_string())?;
    let mut signals = Signals::new([SIGHUP, SIGINT, SIGTERM, SIGUSR1])?;
    let (tx, rx) = mpsc::channel();

    // The signal thread turns signals into ordinary messages.
    thread::spawn(move || {
        for sig in signals.forever() {
            let event = match sig {
                SIGHUP => Event::Reload,
                SIGUSR1 => Event::Status,
                SIGINT => Event::Shutdown("SIGINT"),
                _ => Event::Shutdown("SIGTERM"),
            };
            if tx.send(event).is_err() {
                break;
            }
        }
    });

    let mut config_version = 1;
    let mut handled = 0;
    println!("daemon: running with config v{config_version}");
    loop {
        // Main loop: do work, and react to events between work items.
        match rx.recv_timeout(Duration::from_millis(100)) {
            Ok(Event::Reload) => {
                config_version += 1;
                println!("daemon: SIGHUP, reloaded config v{config_version}");
            }
            Ok(Event::Status) => println!("daemon: SIGUSR1, status: ok, {handled} requests handled"),
            Ok(Event::Shutdown(name)) => {
                println!("daemon: {name}, shutting down gracefully");
                break;
            }
            Err(mpsc::RecvTimeoutError::Timeout) => handled += 1, // pretend work
            Err(e) => return Err(e.into()),
        }
    }
    std::fs::remove_file("daemon.pid")?;
    Ok(())
}
```

```console
$ cd procs
$ cargo build -q --bin daemon
$ cargo run -q --bin daemon & sleep 1; P=$(cat daemon.pid); kill -HUP $P; sleep 0.3; kill -USR1 $P; sleep 0.3; kill -HUP $P; sleep 0.3; kill -TERM $P; wait
daemon: running with config v1
daemon: SIGHUP, reloaded config v2
daemon: SIGUSR1, status: ok, <any> requests handled
daemon: SIGHUP, reloaded config v3
daemon: SIGTERM, shutting down gracefully
```

The pattern: signals become **messages** on a channel, and the main loop handles them at a safe point between work items, with full access to its state. Nothing happens inside the actual signal handler except a write to a self-pipe, which `signal-hook` does for you. The same structure works with Tokio: `signal_hook_tokio::Signals` is a `Stream` of signals, or use `tokio::signal::unix::signal` directly.

Two practical details in the console line: `cargo run ... &` runs the program in the background while the shell sends signals to the PID that the program wrote into `daemon.pid` (sending them to `$!` would signal `cargo`, not the program); and `wait` waits until the daemon has exited.

Other signal facts for tool authors:

- Exit with the conventional status after an interrupt: shells expect **130** (128 + 2) after Ctrl-C. If you catch `SIGINT` only to clean up, exit with `ExitCode::from(130)`.
- A **second** Ctrl-C should usually force the exit (users press it again when cleanup hangs).
- Child processes in the same terminal receive Ctrl-C too (the terminal sends `SIGINT` to the whole foreground process group). Start children with `process_group(0)` if you want to manage their shutdown yourself.
- In async programs, use `tokio::signal::ctrl_c()` and `tokio::signal::unix::signal(SignalKind::terminate())` in a `select!` (shown in [section 17](#17-networking-with-tokio-a-key-value-server-and-a-chat-server)).
- **`SIGPIPE`** is ignored by Rust programs, so writing to a closed pipe returns an error instead ([section 8](#8-standard-input-and-output-efficiently)).
- Windows has no signals: `ctrlc` maps Ctrl-C and Ctrl-Break (and with `termination`, console close events); `signal-hook` is Unix-only except for a few basics.

---

## 15. Terminal user interfaces with Ratatui

A **TUI** draws a full-screen interface with text: lists, tables, gauges, charts, scrolling panes (think `htop`, `lazygit`, `gitui`, `bottom`). The Rust stack:

- **Ratatui** (0.30.2): widgets, layout and an **immediate-mode** rendering model: on every frame you describe the whole screen from your application state; Ratatui compares it with the previous frame and sends only the differences to the terminal.
- **Crossterm** (0.29.0): the backend that controls the terminal (raw mode, the alternate screen, cursor, colors) and reads **events** (keys, mouse, resize), on Linux, macOS and Windows.

The architecture that keeps a TUI testable: **state** (a plain struct), **update** (a function from an event to a new state), **view** (a function that renders the state into a `Frame`). Only a thin `run` loop touches the real terminal. Ratatui's `TestBackend` renders into an in-memory buffer, so the view and the update logic can be tested and demonstrated without a terminal, which is how this guide runs it.

```toml
# file: tui/Cargo.toml
[package]
name = "tui"
version = "0.1.0"
edition = "2024"

[dependencies]
crossterm = "0.29.0"
ratatui = "0.30.2"
```

```rust
// file: tui/src/main.rs
use std::io;

use crossterm::event::{self, Event, KeyCode, KeyEvent, KeyEventKind, KeyModifiers};
use ratatui::backend::TestBackend;
use ratatui::layout::{Constraint, Layout};
use ratatui::style::{Color, Modifier, Style, Stylize};
use ratatui::text::{Line, Span};
use ratatui::widgets::{Block, Gauge, List, ListItem, ListState, Paragraph};
use ratatui::{DefaultTerminal, Frame, Terminal};

// ---------- State ----------

struct Task {
    title: String,
    done: bool,
}

struct App {
    tasks: Vec<Task>,
    list: ListState,
    filter_done: bool,
    quit: bool,
}

impl App {
    fn new() -> Self {
        let tasks = ["Learn ownership", "Write a CLI", "Build a TUI", "Ship it"]
            .into_iter()
            .map(|t| Task { title: t.to_string(), done: false })
            .collect();
        let mut list = ListState::default();
        list.select(Some(0));
        App { tasks, list, filter_done: false, quit: false }
    }

    fn visible(&self) -> Vec<usize> {
        (0..self.tasks.len()).filter(|&i| !(self.filter_done && self.tasks[i].done)).collect()
    }

    // ---------- Update: one event in, state changed ----------
    fn on_key(&mut self, key: KeyEvent) {
        if key.kind != KeyEventKind::Press {
            return; // ignore key releases (reported on Windows)
        }
        let visible = self.visible();
        match key.code {
            KeyCode::Char('q') | KeyCode::Esc => self.quit = true,
            KeyCode::Char('c') if key.modifiers.contains(KeyModifiers::CONTROL) => self.quit = true,
            KeyCode::Down | KeyCode::Char('j') => self.list.select_next(),
            KeyCode::Up | KeyCode::Char('k') => self.list.select_previous(),
            KeyCode::Char(' ') | KeyCode::Enter => {
                if let Some(&i) = self.list.selected().and_then(|s| visible.get(s)) {
                    self.tasks[i].done = !self.tasks[i].done;
                }
            }
            KeyCode::Char('f') => {
                self.filter_done = !self.filter_done;
                self.list.select(Some(0));
            }
            _ => {}
        }
    }

    // ---------- View: state in, screen out ----------
    fn render(&mut self, frame: &mut Frame) {
        let [header, body, gauge, footer] = Layout::vertical([
            Constraint::Length(1),
            Constraint::Min(4),
            Constraint::Length(3),
            Constraint::Length(1),
        ])
        .areas(frame.area());

        frame.render_widget(Line::from("Tasks").bold().centered(), header);

        let items: Vec<ListItem> = self
            .visible()
            .into_iter()
            .map(|i| {
                let t = &self.tasks[i];
                let mark = if t.done { "[x] " } else { "[ ] " };
                let style = if t.done { Style::new().fg(Color::DarkGray).add_modifier(Modifier::CROSSED_OUT) } else { Style::new() };
                ListItem::new(Line::from(vec![Span::raw(mark), Span::styled(t.title.clone(), style)]))
            })
            .collect();
        let title = if self.filter_done { " open tasks " } else { " all tasks " };
        let list = List::new(items)
            .block(Block::bordered().title(title))
            .highlight_symbol("> ")
            .highlight_style(Style::new().fg(Color::Yellow));
        // Stateful widget: the ListState remembers selection and scroll offset.
        frame.render_stateful_widget(list, body, &mut self.list);

        let done = self.tasks.iter().filter(|t| t.done).count();
        let ratio = done as f64 / self.tasks.len() as f64;
        frame.render_widget(
            Gauge::default()
                .block(Block::bordered().title(" progress "))
                .gauge_style(Style::new().fg(Color::Green))
                .ratio(ratio)
                .label(format!("{done}/{}", self.tasks.len())),
            gauge,
        );
        frame.render_widget(Paragraph::new("j/k move  space toggle  f filter  q quit").dim(), footer);
    }

    // ---------- The real loop (interactive) ----------
    fn run(&mut self, terminal: &mut DefaultTerminal) -> io::Result<()> {
        while !self.quit {
            terminal.draw(|frame| self.render(frame))?;
            if let Event::Key(key) = event::read()? {
                self.on_key(key);
            }
        }
        Ok(())
    }
}

fn key(c: KeyCode) -> KeyEvent {
    KeyEvent::new(c, KeyModifiers::NONE)
}

/// Non-interactive demo: replay keys and print the screen after each step.
fn demo() {
    let mut app = App::new();
    // TestBackend cannot fail: its error type is Infallible, so `let Ok(..)`
    // is an irrefutable pattern (and `?` into io::Error would not compile).
    let Ok(mut terminal) = Terminal::new(TestBackend::new(44, 12));
    let steps: [(&str, Vec<KeyCode>); 3] = [
        ("start", vec![]),
        ("j, space, j, space", vec![KeyCode::Char('j'), KeyCode::Char(' '), KeyCode::Char('j'), KeyCode::Char(' ')]),
        ("f (hide done)", vec![KeyCode::Char('f')]),
    ];
    for (label, keys) in steps {
        for k in keys {
            app.on_key(key(k));
        }
        let Ok(_) = terminal.draw(|frame| app.render(frame));
        println!("after {label}:");
        println!("{}", terminal.backend());
    }
}

fn main() -> io::Result<()> {
    if std::env::args().any(|a| a == "--demo") {
        demo();
        return Ok(());
    }
    // ratatui::run enters raw mode and the alternate screen, installs a panic
    // hook that restores the terminal, runs the closure, then restores.
    ratatui::run(|terminal| App::new().run(terminal))
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn toggling_updates_gauge() {
        let mut app = App::new();
        app.on_key(key(KeyCode::Char(' ')));
        let mut terminal = Terminal::new(TestBackend::new(44, 12)).unwrap();
        terminal.draw(|f| app.render(f)).unwrap();
        let screen = format!("{}", terminal.backend());
        assert!(screen.contains("[x] Learn ownership"));
        assert!(screen.contains("1/4"));
    }

    #[test]
    fn q_quits() {
        let mut app = App::new();
        app.on_key(key(KeyCode::Char('q')));
        assert!(app.quit);
    }
}
```

```console
$ cd tui
$ cargo run -q -- --demo
after start:
"                   Tasks                    "
"┌ all tasks ───────────────────────────────┐"
"│> [ ] Learn ownership                     │"
"│  [ ] Write a CLI                         │"
"│  [ ] Build a TUI                         │"
"│  [ ] Ship it                             │"
"│                                          │"
"└──────────────────────────────────────────┘"
"┌ progress ────────────────────────────────┐"
"│                   0/4                    │"
"└──────────────────────────────────────────┘"
"j/k move  space toggle  f filter  q quit    "

after j, space, j, space:
"                   Tasks                    "
"┌ all tasks ───────────────────────────────┐"
"│  [ ] Learn ownership                     │"
"│  [x] Write a CLI                         │"
"│> [x] Build a TUI                         │"
"│  [ ] Ship it                             │"
"│                                          │"
"└──────────────────────────────────────────┘"
"┌ progress ────────────────────────────────┐"
"│███████████████████2/4                    │"
"└──────────────────────────────────────────┘"
"j/k move  space toggle  f filter  q quit    "

after f (hide done):
"                   Tasks                    "
"┌ open tasks ──────────────────────────────┐"
"│> [ ] Learn ownership                     │"
"│  [ ] Ship it                             │"
"│                                          │"
"│                                          │"
"│                                          │"
"└──────────────────────────────────────────┘"
"┌ progress ────────────────────────────────┐"
"│███████████████████2/4                    │"
"└──────────────────────────────────────────┘"
"j/k move  space toggle  f filter  q quit    "
$ cargo test -q

running 2 tests
..
test result: ok. 2 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in <any>
```

The `TestBackend` prints each row of its buffer in quotes; colors and styles are stored in the buffer too (the gauge is green, the selection yellow, the done tasks crossed out) but not shown by this plain-text `Display`. What the demo shows:

- **Layout**: `Layout::vertical([...]).areas(frame.area())` splits the screen into a 1-line header, a list that takes the remaining space (`Min(4)`), a 3-line gauge and a 1-line footer. Destructuring into `[header, body, gauge, footer]` checks the count at compile time.
- **Stateful widgets**: `List` is rebuilt on every frame, but the selection lives in `ListState`, which is part of the app state (`render_stateful_widget`).
- **Immediate mode**: the "filter" did not change any widget object; the next frame was simply rendered from the new state.
- The gauge label is drawn over the bar: at 2/4 the left half is filled.

Running it for real (`cargo run` in a terminal) uses `ratatui::run`, which switches the terminal into **raw mode** (keys arrive one by one, no echo, Ctrl-C is a key event rather than a signal) and to the **alternate screen** (your shell's content comes back when the app exits), and installs a panic hook that restores the terminal: without it, a panic would leave the terminal in raw mode. That interactive mode was not run here, because the tests have no terminal.

Further steps for real TUIs: handle `Event::Resize` (Ratatui re-lays out automatically on the next draw), use `event::poll(timeout)` to redraw periodically (clocks, progress), move slow work to a thread or async task and send results to the loop through a channel, and look at `Table`, `Tabs`, `Chart`, `Sparkline`, `Scrollbar`, and community crates such as `tui-textarea` and `tui-input` for text editing.

---

## 16. Networking with `std::net`

The standard library has **blocking** TCP and UDP sockets: `TcpListener`, `TcpStream`, `UdpSocket`, plus address types (`SocketAddr`, `IpAddr`, `ToSocketAddrs` for name resolution). Blocking sockets with one thread per connection are perfectly fine for clients, tools, and servers with tens or hundreds of connections. For thousands of concurrent connections, use async I/O ([section 17](#17-networking-with-tokio-a-key-value-server-and-a-chat-server)).

```toml
# file: net/Cargo.toml
[package]
name = "net"
version = "0.1.0"
edition = "2024"

[dependencies]
tokio = { version = "1.54.1", features = ["full"] }
```

```rust
// file: net/src/bin/std_net.rs
use std::io::{self, BufRead, BufReader, ErrorKind, Read, Write};
use std::net::{Shutdown, TcpListener, TcpStream, ToSocketAddrs, UdpSocket};
use std::thread;
use std::time::Duration;

/// Handle one client: answer every line in upper case, until the client closes.
fn handle(stream: TcpStream) -> io::Result<()> {
    stream.set_read_timeout(Some(Duration::from_secs(5)))?; // never hang forever
    let mut writer = stream.try_clone()?; // a second handle to the same socket
    let reader = BufReader::new(stream);
    for line in reader.lines() {
        let line = line?;
        writeln!(writer, "{}", line.to_uppercase())?;
    }
    Ok(()) // the client closed its side: end of this connection
}

fn main() -> io::Result<()> {
    // Port 0: the OS picks a free port. Bind to 127.0.0.1 = local only.
    let listener = TcpListener::bind("127.0.0.1:0")?;
    let addr = listener.local_addr()?;
    println!("server: listening on 127.0.0.1:<port>");

    // Accept loop in a thread; each client gets its own thread.
    thread::spawn(move || {
        for stream in listener.incoming() {
            match stream {
                Ok(s) => {
                    thread::spawn(move || {
                        if let Err(e) = handle(s) {
                            eprintln!("server: client error: {e}");
                        }
                    });
                }
                Err(e) => eprintln!("server: accept failed: {e}"),
            }
        }
    });

    // Two clients at the same time.
    let clients: Vec<_> = ["hello", "world"]
        .into_iter()
        .map(|word| {
            thread::spawn(move || -> io::Result<String> {
                let mut s = TcpStream::connect_timeout(&addr, Duration::from_secs(2))?;
                s.set_nodelay(true)?; // send small writes immediately (no Nagle delay)
                writeln!(s, "{word} from a client")?;
                s.shutdown(Shutdown::Write)?; // "I am done sending": the server sees EOF
                let mut reply = String::new();
                s.read_to_string(&mut reply)?;
                Ok(reply)
            })
        })
        .collect();
    for c in clients {
        print!("client got: {}", c.join().unwrap()?);
    }

    // A read timeout surfaces as WouldBlock / TimedOut.
    let silent = TcpListener::bind("127.0.0.1:0")?;
    let mut s = TcpStream::connect(silent.local_addr()?)?;
    s.set_read_timeout(Some(Duration::from_millis(100)))?;
    let mut buf = [0u8; 16];
    match s.read(&mut buf) {
        Err(e) if matches!(e.kind(), ErrorKind::WouldBlock | ErrorKind::TimedOut) => {
            println!("timeout: read gave up after 100 ms ({:?})", e.kind())
        }
        other => println!("unexpected: {other:?}"),
    }

    // Connecting to a port nobody listens on.
    match TcpStream::connect(("127.0.0.1", 52909)) {
        Err(e) => println!("connect to a closed port: {:?}", e.kind()),
        Ok(_) => println!("unexpected: something listens on 52909"),
    }

    // UDP: connectionless datagrams; each send is one message.
    let a = UdpSocket::bind("127.0.0.1:0")?;
    let b = UdpSocket::bind("127.0.0.1:0")?;
    a.send_to(b"ping", b.local_addr()?)?;
    let mut buf = [0u8; 1500];
    let (n, from) = b.recv_from(&mut buf)?;
    println!("udp: {:?} from a = {}", std::str::from_utf8(&buf[..n]).unwrap(), from == a.local_addr()?);
    b.send_to(b"pong", from)?;
    let n = a.recv(&mut buf)?;
    println!("udp: reply {:?}", std::str::from_utf8(&buf[..n]).unwrap());

    // Name resolution (uses the system resolver; "localhost" may give IPv6 and IPv4).
    let mut addrs: Vec<_> = ("localhost", 80).to_socket_addrs()?.map(|a| a.ip().is_loopback()).collect();
    addrs.dedup();
    println!("localhost resolves to loopback addresses: {addrs:?}");
    Ok(())
}
```

```console
$ cd net
$ cargo run -q --bin std_net
server: listening on 127.0.0.1:<port>
client got: HELLO FROM A CLIENT
client got: WORLD FROM A CLIENT
timeout: read gave up after 100 ms (WouldBlock)
connect to a closed port: ConnectionRefused
udp: "ping" from a = true
udp: reply "pong"
localhost resolves to loopback addresses: [true]
```

The server answered both clients concurrently, each in its own thread. Notes on the details: the read timeout surfaced as `WouldBlock` on Linux (`TimedOut` on Windows: check for both); connecting to a closed port fails immediately with `ConnectionRefused`; UDP needs no connection, and each `recv_from` returns exactly one datagram and its sender.

Things to know about `std::net`:

- **`TCP_NODELAY`** (`set_nodelay(true)`): without it, Nagle's algorithm may delay small writes for up to 40 ms waiting for more data. Request/response protocols with small messages almost always want it.
- **Framing**: TCP is a byte stream, not a message stream. One `write` of 100 bytes may arrive as two reads of 60 and 40 bytes, and two writes may arrive as one read. Always frame messages: by lines (`BufRead::lines`), by length prefix, or by a protocol such as HTTP.
- **Wrap sockets in `BufReader`/`BufWriter`**: unbuffered `write!` on a `TcpStream` sends one packet per call.
- `shutdown(Write)` sends FIN: the peer's reads return end-of-file, but you can still read its answer. Dropping the stream closes both directions.
- Binding to `0.0.0.0` (or `[::]`) accepts connections from other machines; `127.0.0.1` only from this machine. Choose deliberately; prefer `127.0.0.1` for development tools.
- `set_read_timeout`/`set_write_timeout`, `connect_timeout`, `set_nonblocking`, `peek`, `take_error` and `set_ttl` exist; socket options beyond these (`SO_REUSEPORT`, keepalive intervals, buffer sizes) need the `socket2` crate.
- For HTTP, do not write it by hand: `ureq` (blocking) and `reqwest` (async, also with a blocking API) are covered in [guide 08](08-web-and-services.md).

---

## 17. Networking with Tokio: a key-value server and a chat server

With thousands of mostly idle connections, one thread per connection wastes memory (each thread has its own stack) and scheduling time. **Async I/O** multiplexes many connections over a few threads. Tokio is the standard runtime; [guide 05](05-concurrency-and-async.md) explains `async`/`await`, tasks, `select!` and cancellation in depth. Here we build two complete servers.

### A key-value server

The protocol is line-based text, so it can be used with `nc`:

```text
SET key value...   -> OK
GET key            -> VALUE value | NOT_FOUND
DEL key            -> DELETED | NOT_FOUND
KEYS               -> KEYS k1 k2 ... (sorted)
QUIT               -> BYE (and the server closes the connection)
anything else      -> ERR <message>
```

```rust
// file: net/src/bin/kv_server.rs
use std::collections::HashMap;
use std::sync::{Arc, Mutex};

use tokio::io::{AsyncBufReadExt, AsyncWriteExt, BufReader};
use tokio::net::{TcpListener, TcpStream};
use tokio::signal;

type Db = Arc<Mutex<HashMap<String, String>>>;

/// Executes one command. Pure logic: easy to unit-test without sockets.
fn execute(db: &Db, line: &str) -> (String, bool) {
    let mut parts = line.trim().splitn(3, ' ');
    let cmd = parts.next().unwrap_or("").to_ascii_uppercase();
    let key = parts.next();
    let rest = parts.next();
    // A std Mutex is fine here: it is never held across an .await.
    let mut map = db.lock().unwrap();
    let reply = match (cmd.as_str(), key, rest) {
        ("SET", Some(k), Some(v)) => {
            map.insert(k.to_string(), v.to_string());
            "OK".to_string()
        }
        ("GET", Some(k), None) => map.get(k).map_or("NOT_FOUND".into(), |v| format!("VALUE {v}")),
        ("DEL", Some(k), None) => if map.remove(k).is_some() { "DELETED" } else { "NOT_FOUND" }.into(),
        ("KEYS", None, None) => {
            let mut keys: Vec<_> = map.keys().cloned().collect();
            keys.sort();
            format!("KEYS {}", keys.join(" ")).trim_end().to_string()
        }
        ("QUIT", None, None) => return ("BYE".into(), true),
        ("", _, _) => "ERR empty command".into(),
        _ => format!("ERR unknown or malformed command: {}", line.trim()),
    };
    (reply, false)
}

async fn handle(stream: TcpStream, db: Db) -> std::io::Result<()> {
    let peer = stream.peer_addr()?;
    let (reader, mut writer) = stream.into_split();
    let mut lines = BufReader::new(reader).lines();
    while let Some(line) = lines.next_line().await? {
        let (reply, quit) = execute(&db, &line);
        writer.write_all(reply.as_bytes()).await?;
        writer.write_all(b"\n").await?;
        if quit {
            break;
        }
    }
    println!("kv: {} left", peer.ip());
    Ok(())
}

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let addr = std::env::args().nth(1).unwrap_or_else(|| "127.0.0.1:52901".into());
    let listener = TcpListener::bind(&addr).await?;
    println!("kv: listening on {addr}");
    let db: Db = Arc::new(Mutex::new(HashMap::new()));

    loop {
        tokio::select! {
            accepted = listener.accept() => {
                let (stream, _) = accepted?;
                let db = db.clone();
                // One lightweight task per connection.
                tokio::spawn(async move {
                    if let Err(e) = handle(stream, db).await {
                        eprintln!("kv: connection error: {e}");
                    }
                });
            }
            _ = signal::ctrl_c() => {
                println!("kv: Ctrl-C received, {} keys in memory, shutting down", db.lock().unwrap().len());
                break;
            }
        }
    }
    Ok(())
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn set_get_del() {
        let db: Db = Default::default();
        assert_eq!(execute(&db, "SET a 1 2 3").0, "OK");
        assert_eq!(execute(&db, "get a").0, "VALUE 1 2 3");
        assert_eq!(execute(&db, "DEL a").0, "DELETED");
        assert_eq!(execute(&db, "GET a").0, "NOT_FOUND");
        assert_eq!(execute(&db, "QUIT"), ("BYE".to_string(), true));
    }
}
```

Run it in the background, wait until the port accepts connections (`nc -z` only tests the connection), and talk to it with `nc` (netcat): `-q 1` makes `nc` exit one second after its input ends.

```console
$ cd net
$ cargo build -q --bin kv_server
$ cargo run -q --bin kv_server &
$ until nc -z 127.0.0.1 52901 2>/dev/null; do sleep 0.2; done
$ printf 'SET city Lisbon\nSET lang Rust is great\nGET lang\nKEYS\n' | nc -q 1 127.0.0.1 52901
OK
OK
VALUE Rust is great
KEYS city lang
$ printf 'GET city\nDEL city\nGET city\nFROB x\nKEYS\nQUIT\nGET lang\n' | nc -q 1 127.0.0.1 52901
VALUE Lisbon
DELETED
NOT_FOUND
ERR unknown or malformed command: FROB x
KEYS lang
BYE
```

The second connection saw the data stored by the first, because all connections share the `Db`. After `QUIT` the server closed the connection, so the last `GET` was never answered.

Graceful shutdown on Ctrl-C (`SIGINT`), in one shell line:

```console
$ cd net
$ cargo run -q --bin kv_server 127.0.0.1:52902 & sleep 1; printf 'SET k v\n' | nc -q 1 127.0.0.1 52902 > reply.txt; kill -INT $(pgrep -n kv_server); wait; cat reply.txt
kv: listening on 127.0.0.1:52902
kv: 127.0.0.1 left
kv: Ctrl-C received, 1 keys in memory, shutting down
OK
$ cargo test -q --bin kv_server

running 1 test
.
test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in <any>
```

Design notes:

- **`into_split()`** gives an owned read half and write half, so reading and writing can happen in different tasks if needed (the chat server below does this).
- **`std::sync::Mutex` in async code** is correct as long as the lock is never held across an `.await` (here it is taken and released inside the synchronous `execute`). Use `tokio::sync::Mutex` only when you must hold a lock while awaiting.
- **`select!` with `signal::ctrl_c()`** stops accepting new connections; a production server would also tell the running tasks to finish (a `CancellationToken` or a `watch` channel) and wait for them with a `JoinSet` or `TaskTracker`. In containers, also handle `SIGTERM`: `tokio::signal::unix::signal(SignalKind::terminate())`.
- Keeping the command logic in a plain function (`execute`) made it unit-testable without any networking.
- For a real protocol, use **`tokio_util::codec`** (`LinesCodec` with a maximum line length, `LengthDelimitedCodec`) with `Framed`: it handles framing, limits and buffering, and turns a socket into a `Stream` + `Sink` of messages. An unbounded `lines()` lets a client send a 10 GB "line" and exhaust memory.

### A chat server: broadcasting between connections

Every message from one client must go to all others. A `tokio::sync::broadcast` channel does exactly that: each connection task holds a sender and its own receiver, and uses `select!` to wait for **either** a line from its client **or** a message from the channel.

```rust
// file: net/src/bin/chat_server.rs
use tokio::io::{AsyncBufReadExt, AsyncWriteExt, BufReader};
use tokio::net::{TcpListener, TcpStream};
use tokio::sync::broadcast;

#[derive(Clone, Debug)]
struct Msg {
    from: String,
    text: String,
}

async fn client(stream: TcpStream, tx: broadcast::Sender<Msg>) -> std::io::Result<()> {
    let (reader, mut writer) = stream.into_split();
    let mut lines = BufReader::new(reader).lines();

    writer.write_all(b"name?\n").await?;
    let Some(name) = lines.next_line().await? else { return Ok(()) };
    let name = name.trim().to_string();
    let _ = tx.send(Msg { from: "server".into(), text: format!("{name} joined") });
    // Subscribe after announcing: a receiver only gets messages sent after it
    // was created, so we do not see our own "joined" message.
    let mut rx = tx.subscribe();

    loop {
        tokio::select! {
            line = lines.next_line() => match line? {
                Some(text) if text == "/quit" => break,
                Some(text) => { let _ = tx.send(Msg { from: name.clone(), text }); }
                None => break, // client closed the connection
            },
            msg = rx.recv() => match msg {
                Ok(m) if m.from != name => {
                    writer.write_all(format!("[{}] {}\n", m.from, m.text).as_bytes()).await?;
                }
                Ok(_) => {} // our own message: do not echo it
                Err(broadcast::error::RecvError::Lagged(n)) => {
                    // This client was too slow and the channel overwrote n messages.
                    writer.write_all(format!("(missed {n} messages)\n").as_bytes()).await?;
                }
                Err(broadcast::error::RecvError::Closed) => break,
            },
        }
    }
    let _ = tx.send(Msg { from: "server".into(), text: format!("{name} left") });
    Ok(())
}

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let listener = TcpListener::bind("127.0.0.1:52903").await?;
    let (tx, _) = broadcast::channel::<Msg>(100); // capacity: messages kept for slow readers
    println!("chat: listening on 127.0.0.1:52903");
    loop {
        let (stream, _) = listener.accept().await?;
        let tx = tx.clone();
        tokio::spawn(async move {
            if let Err(e) = client(stream, tx).await {
                eprintln!("chat: {e}");
            }
        });
    }
}
```

A scripted client drives two users in a fixed order, so the output is deterministic:

```rust
// file: net/src/bin/chat_bot.rs
use std::time::Duration;

use tokio::io::{AsyncBufReadExt, AsyncWriteExt, BufReader, Lines};
use tokio::net::TcpStream;
use tokio::net::tcp::{OwnedReadHalf, OwnedWriteHalf};
use tokio::time::timeout;

struct User {
    name: &'static str,
    lines: Lines<BufReader<OwnedReadHalf>>,
    writer: OwnedWriteHalf,
}

impl User {
    async fn connect(name: &'static str) -> std::io::Result<User> {
        let (r, w) = TcpStream::connect("127.0.0.1:52903").await?.into_split();
        let mut u = User { name, lines: BufReader::new(r).lines(), writer: w };
        u.expect_line().await; // "name?"
        u.say(name).await?;
        Ok(u)
    }
    async fn say(&mut self, text: &str) -> std::io::Result<()> {
        self.writer.write_all(format!("{text}\n").as_bytes()).await
    }
    /// Read one line, or report that nothing arrived within 500 ms.
    async fn expect_line(&mut self) -> String {
        match timeout(Duration::from_millis(500), self.lines.next_line()).await {
            Ok(Ok(Some(l))) => l,
            Ok(_) => "(connection closed)".into(),
            Err(_) => "(nothing)".into(),
        }
    }
    async fn show(&mut self) {
        let line = self.expect_line().await;
        println!("{:>5} sees: {line}", self.name);
    }
}

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let mut ann = User::connect("ann").await?;
    let mut bob = User::connect("bob").await?;
    ann.show().await; // bob joined
    ann.say("hi bob").await?;
    bob.show().await;
    bob.say("hello ann!").await?;
    ann.show().await;
    bob.show().await; // nothing: own messages are not echoed
    bob.say("/quit").await?;
    ann.show().await; // bob left
    Ok(())
}
```

```console
$ cd net
$ cargo build -q --bin chat_server --bin chat_bot
$ cargo run -q --bin chat_server &
$ sleep 1; cargo run -q --bin chat_bot
  ann sees: [server] bob joined
  bob sees: [ann] hi bob
  ann sees: [bob] hello ann!
  bob sees: (nothing)
  ann sees: [server] bob left
```

The same structure scales to many thousands of connections on a few threads. The `broadcast` channel's capacity is the policy for **slow consumers**: a client that does not read fast enough loses old messages (`Lagged`) instead of making the server's memory grow without bound. Alternatives are disconnecting slow clients, or a per-client bounded `mpsc` queue.

---

## 18. Serialization formats

Serde separates the **data model** (your types, with `#[derive(Serialize, Deserialize)]`) from the **format** (a separate crate per format). The same struct can be written as JSON for an API, TOML for a config file, YAML for Kubernetes-style manifests, CSV for spreadsheets, and a compact binary format for caches or messages between programs. Serde's attributes (`rename`, `default`, `skip`, `flatten`, enum representations, custom `with` functions) are covered in [guide 08](08-web-and-services.md); here the focus is on the formats and their differences.

| Format | Crate | Human-readable | Typical use | Notes |
|---|---|---|---|---|
| JSON | `serde_json` 1.0.157 | yes | APIs, interchange, logs | no comments; `serde_json::Value` for untyped data |
| TOML | `toml` 1.2.3 | yes | config files (`Cargo.toml`) | tables and arrays of tables; no `null` |
| YAML | `serde-saphyr` 3.0.0 | yes | manifests, CI files | `serde_yaml` is **deprecated** (archived in 2024); `serde-saphyr` is a maintained, panic-free choice |
| CSV | `csv` 1.4.0 | yes | tables, spreadsheets | flat records only; header from field names |
| postcard | `postcard` 1.2.0 | no | embedded, compact messages, caches | varint encoding, `no_std` |
| bincode | `bincode` 2.0.1 | no | caches, IPC between Rust programs | see the warning below |
| MessagePack, CBOR | `rmp-serde`, `ciborium` | no | interchange with other languages | self-describing binary |

```toml
# file: formats/Cargo.toml
[package]
name = "formats"
version = "0.1.0"
edition = "2024"

[dependencies]
anyhow = "1.0.105"
bincode = { version = "2.0.1", features = ["serde"] }
csv = "1.4.0"
postcard = { version = "1.2.0", features = ["use-std"] }
serde = { version = "1.0.229", features = ["derive"] }
serde-saphyr = "3.0.0"
serde_json = "1.0.157"
toml = "1.2.3"
```

```rust
// file: formats/src/main.rs
use serde::{Deserialize, Serialize};

#[derive(Debug, Clone, Copy, PartialEq, Serialize, Deserialize)]
#[serde(rename_all = "SCREAMING_SNAKE_CASE")]
enum OrderStatus {
    New,
    Paid,
    Shipped,
    Cancelled,
}

#[derive(Debug, Clone, PartialEq, Serialize, Deserialize)]
struct OrderItem {
    sku: String,
    quantity: u32,
    unit_price_cents: u64,
}

#[derive(Debug, Clone, PartialEq, Serialize, Deserialize)]
struct Order {
    id: u64,
    customer: String,
    status: OrderStatus,
    note: Option<String>,
    items: Vec<OrderItem>,
}

/// A struct that omits None fields: fine for JSON, broken for postcard/bincode.
#[derive(Debug, PartialEq, Serialize, Deserialize)]
struct Sparse {
    #[serde(default, skip_serializing_if = "Option::is_none")]
    note: Option<String>,
    count: u8,
}

/// CSV is flat: one row per item, with the order id repeated.
#[derive(Debug, Serialize, Deserialize)]
struct ItemRow {
    order_id: u64,
    sku: String,
    quantity: u32,
    unit_price_cents: u64,
}

fn main() -> anyhow::Result<()> {
    let order = Order {
        id: 1042,
        customer: "Ada".into(),
        status: OrderStatus::Paid,
        note: None,
        items: vec![
            OrderItem { sku: "BOOK-1".into(), quantity: 2, unit_price_cents: 1999 },
            OrderItem { sku: "PEN-7".into(), quantity: 10, unit_price_cents: 150 },
        ],
    };

    // ---------- JSON ----------
    let json = serde_json::to_string_pretty(&order)?;
    println!("== JSON ({} bytes compact)\n{json}", serde_json::to_string(&order)?.len());
    assert_eq!(serde_json::from_str::<Order>(&json)?, order);

    // ---------- TOML ----------
    let toml_text = toml::to_string(&order)?;
    println!("== TOML\n{toml_text}");
    assert_eq!(toml::from_str::<Order>(&toml_text)?, order);

    // ---------- YAML ----------
    let yaml = serde_saphyr::to_string(&order)?;
    println!("== YAML\n{yaml}");
    assert_eq!(serde_saphyr::from_str::<Order>(&yaml)?, order);

    // ---------- CSV ----------
    let mut w = csv::Writer::from_writer(Vec::new());
    for it in &order.items {
        w.serialize(ItemRow { order_id: order.id, sku: it.sku.clone(), quantity: it.quantity, unit_price_cents: it.unit_price_cents })?;
    }
    let csv_text = String::from_utf8(w.into_inner()?)?;
    println!("== CSV\n{csv_text}");
    let mut r = csv::Reader::from_reader(csv_text.as_bytes());
    let total: u64 = r
        .deserialize::<ItemRow>()
        .map(|row| row.map(|row| row.quantity as u64 * row.unit_price_cents))
        .sum::<Result<u64, _>>()?;
    println!("total from CSV: {total} cents\n");

    // ---------- Binary formats ----------
    let pc = postcard::to_allocvec(&order)?;
    assert_eq!(postcard::from_bytes::<Order>(&pc)?, order);
    let config = bincode::config::standard();
    let bc = bincode::serde::encode_to_vec(&order, config)?;
    let (back, _len): (Order, usize) = bincode::serde::decode_from_slice(&bc, config)?;
    assert_eq!(back, order);
    println!("== binary sizes: postcard {} bytes, bincode {} bytes", pc.len(), bc.len());
    println!("postcard bytes: {:02x?}", &pc[..16]);

    // skip_serializing_if + a non-self-describing format = broken data.
    let sparse = Sparse { note: None, count: 7 };
    let j = serde_json::to_string(&sparse)?;
    println!("Sparse via JSON: {j} -> {:?}", serde_json::from_str::<Sparse>(&j)?);
    let bytes = postcard::to_allocvec(&sparse)?;
    println!("Sparse via postcard: {bytes:02x?} -> {:?}", postcard::from_bytes::<Sparse>(&bytes));

    // ---------- Untyped JSON ----------
    let v: serde_json::Value = serde_json::from_str(r#"{"id": 7, "tags": ["a", "b"], "extra": {"x": 1.5}}"#)?;
    println!("\n== serde_json::Value: id={} second tag={} x={}", v["id"], v["tags"][1], v["extra"]["x"]);
    println!("missing key gives Null: {}", v["nope"]["deeper"]);

    // ---------- Errors point at the problem ----------
    let bad = r#"{"id": 1, "customer": "Bo", "status": "LOST", "items": []}"#;
    println!("JSON error: {}", serde_json::from_str::<Order>(bad).unwrap_err());
    let bad_toml = "id = 1\ncustomer = \"Bo\"\nstatus = \"PAID\"\nitems = 3\n";
    println!("TOML error:\n{}", toml::from_str::<Order>(bad_toml).unwrap_err());
    Ok(())
}
```

```console
$ cd formats
$ cargo run -q
== JSON (173 bytes compact)
{
  "id": 1042,
  "customer": "Ada",
  "status": "PAID",
  "note": null,
  "items": [
    {
      "sku": "BOOK-1",
      "quantity": 2,
      "unit_price_cents": 1999
    },
    {
      "sku": "PEN-7",
      "quantity": 10,
      "unit_price_cents": 150
    }
  ]
}
== TOML
id = 1042
customer = "Ada"
status = "PAID"

[[items]]
sku = "BOOK-1"
quantity = 2
unit_price_cents = 1999

[[items]]
sku = "PEN-7"
quantity = 10
unit_price_cents = 150

== YAML
id: 1042
customer: Ada
status: PAID
note: null
items:
- sku: BOOK-1
  quantity: 2
  unit_price_cents: 1999
- sku: PEN-7
  quantity: 10
  unit_price_cents: 150

== CSV
order_id,sku,quantity,unit_price_cents
1042,BOOK-1,2,1999
1042,PEN-7,10,150

total from CSV: 5498 cents

== binary sizes: postcard 28 bytes, bincode 29 bytes
postcard bytes: [92, 08, 03, 41, 64, 61, 01, 00, 02, 06, 42, 4f, 4f, 4b, 2d, 31]
Sparse via JSON: {"count":7} -> Sparse { note: None, count: 7 }
Sparse via postcard: [07] -> Err(DeserializeBadOption)

== serde_json::Value: id=7 second tag="b" x=1.5
missing key gives Null: null
JSON error: unknown variant `LOST`, expected one of `NEW`, `PAID`, `SHIPPED`, `CANCELLED` at line 1 column 44
TOML error:
TOML parse error at line 4, column 9
  |
4 | items = 3
  |         ^
invalid type: integer `3`, expected a sequence
```

Observations:

- **`None` is represented differently in each format**: JSON writes `"note": null`, YAML `note: null`, and **TOML simply omits the key**, because TOML has no null value. Reading the TOML back works because a missing `Option` field deserializes as `None`.
- TOML puts nested lists of structs in `[[items]]` sections ("arrays of tables"), and it requires plain values to come before tables: serializing a struct whose simple fields come *after* a nested struct may fail with "values must be emitted before tables".
- **CSV is flat**: a nested `Vec` cannot be a column, so the example writes one row per item with the order id repeated (the classic denormalization). The header row comes from the field names of the row struct.
- **Binary formats are compact**: 28 bytes (postcard) and 29 (bincode with its `standard` config, which also uses variable-length integers) versus 173 bytes of compact JSON. The postcard bytes show how: `92 08` is the id 1042 as a varint, `03 41 64 61` is the length 3 followed by "Ada", `01` is the variant index of `PAID`, `00` is `None`, `02` is the number of items.
- **Field names are not stored** in postcard or bincode; the reader must know the exact type, in the same field order. Adding, removing or reordering fields breaks old data. That is also why **`skip_serializing_if` breaks them**: `Sparse { note: None, count: 7 }` was written as the single byte `07` (the note skipped), and reading it back interpreted `07` as the `Option` tag of `note`: `DeserializeBadOption`. Use `skip_serializing_if` only with self-describing formats (JSON, YAML, TOML, MessagePack, CBOR).
- `serde_json::Value` handles JSON whose shape you do not know; indexing a missing key returns `Value::Null` instead of panicking.
- Error messages include the location (line and column) and, for TOML, a caret under the problem. For user-facing config files, forward them as they are.

### The bincode 3.0.0 surprise

The latest version of `bincode` on crates.io is **3.0.0** (December 2025), but it is not a new version of the library. It contains a single line:

```console
$ mkdir -p bincode3/src && cd bincode3 && printf '[package]\nname = "bincode3"\nversion = "0.1.0"\nedition = "2024"\n\n[dependencies]\nbincode = "3.0.0"\n' > Cargo.toml && printf 'fn main() {}\n' > src/main.rs
$ cd bincode3
$ cargo build -q 2>&1 | grep -A3 '^error'
error: https://xkcd.com/2347/
 --> /home/pietro/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/bincode-3.0.0/src/lib.rs:1:1
  |
1 | compile_error!("https://xkcd.com/2347/");
--
error: could not compile `bincode` (lib) due to 1 previous error
```

The maintainers ended the project and published 3.0.0 as a `compile_error!` (the link is to the "dependency" xkcd comic about one unpaid maintainer holding up the internet). Version 2.0.1 still works, which is why it is pinned here, but it will not receive fixes. For new code, prefer **postcard** (stable wire format, `no_std`, actively maintained), or a self-describing format such as MessagePack or CBOR if other languages must read the data. A general lesson as well: "latest version" is not always "the version to use"; read the changelog before upgrading.

---

## 19. Logging for command-line tools

A CLI's **output** goes to stdout; its **diagnostics** go to stderr, and their amount should be controllable: `-q` for quiet, `-v`/`-vv` for more detail, and an environment variable (`RUST_LOG`) for fine-grained control. Two ecosystems:

- **`log`** (facade, 0.4.35) + **`env_logger`** (0.11.12): simple, synchronous, text output to stderr. Good for most CLIs.
- **`tracing`** (0.1.44) + **`tracing-subscriber`** (0.3.23): structured events, **spans** (timed, nested contexts), async-aware; the standard for services ([guide 08](08-web-and-services.md)) and fine for CLIs too. `tracing` also captures `log` records from libraries.

```toml
# file: logging/Cargo.toml
[package]
name = "logging"
version = "0.1.0"
edition = "2024"

[dependencies]
clap = { version = "4.6.10", features = ["derive"] }
env_logger = "0.11.12"
log = "0.4.35"
tracing = "0.1.44"
tracing-subscriber = { version = "0.3.23", features = ["env-filter"] }
```

```rust
// file: logging/src/bin/with_log.rs
use clap::{ArgAction, Parser};
use log::{debug, error, info, trace, warn};

#[derive(Parser)]
struct Cli {
    /// More output (-v: debug, -vv: trace)
    #[arg(short, long, action = ArgAction::Count)]
    verbose: u8,
    /// Only errors
    #[arg(short, long, conflicts_with = "verbose")]
    quiet: bool,
}

fn main() {
    let cli = Cli::parse();
    let level = match (cli.quiet, cli.verbose) {
        (true, _) => log::LevelFilter::Error,
        (false, 0) => log::LevelFilter::Info,
        (false, 1) => log::LevelFilter::Debug,
        (false, _) => log::LevelFilter::Trace,
    };
    env_logger::Builder::new()
        .filter_level(level) // from the flags...
        .parse_default_env() // ...but RUST_LOG, if set, refines or overrides it
        .format_timestamp(None) // CLIs rarely need timestamps; deterministic output here
        .init();

    info!("processing 3 files");
    debug!("cache directory: /tmp/cache");
    trace!("raw bytes: [0x01, 0x02]");
    warn!("file b.txt is empty");
    error!("file c.txt: permission denied");
    println!("result: 2 of 3 files processed"); // the actual output, on stdout
}
```

```console
$ cd logging
$ cargo run -q --bin with_log
[INFO  with_log] processing 3 files
[WARN  with_log] file b.txt is empty
[ERROR with_log] file c.txt: permission denied
result: 2 of 3 files processed
$ cargo run -q --bin with_log -- -vv 2>&1 >/dev/null
[INFO  with_log] processing 3 files
[DEBUG with_log] cache directory: /tmp/cache
[TRACE with_log] raw bytes: [0x01, 0x02]
[WARN  with_log] file b.txt is empty
[ERROR with_log] file c.txt: permission denied
$ cargo run -q --bin with_log -- -q 2>/dev/null
result: 2 of 3 files processed
$ RUST_LOG=warn cargo run -q --bin with_log -- -vv
[WARN  with_log] file b.txt is empty
[ERROR with_log] file c.txt: permission denied
result: 2 of 3 files processed
```

`2>&1 >/dev/null` shows only stderr (the logs), `2>/dev/null` only stdout (the result): logs and results are separated, so `tool -vv > result.txt` still produces a clean file. `RUST_LOG` uses `env_logger`'s filter syntax: a level (`warn`), per-module levels (`my_crate=debug,hyper=warn`), or `my_crate::parser=trace`.

The same with `tracing`, which adds spans and structured fields:

```rust
// file: logging/src/bin/with_tracing.rs
use tracing::{debug, info, info_span, warn};
use tracing_subscriber::EnvFilter;

fn process(file: &str, size: u64) {
    // A span: every event inside carries file=...
    let _guard = info_span!("process", file).entered();
    debug!(size, "read file");
    if size == 0 {
        warn!("empty file, skipping");
        return;
    }
    info!(lines = size / 40, "done");
}

fn main() {
    tracing_subscriber::fmt()
        .with_env_filter(EnvFilter::try_from_default_env().unwrap_or_else(|_| EnvFilter::new("info")))
        .with_writer(std::io::stderr) // logs to stderr, like env_logger
        .without_time()
        .with_target(false)
        .init();

    for (file, size) in [("a.txt", 1200), ("b.txt", 0)] {
        process(file, size);
    }
    println!("finished");
}
```

```console
$ cd logging
$ cargo run -q --bin with_tracing
 INFO process{file="a.txt"}: done lines=30
 WARN process{file="b.txt"}: empty file, skipping
finished
$ RUST_LOG=debug cargo run -q --bin with_tracing 2>&1 >/dev/null
DEBUG process{file="a.txt"}: read file size=1200
 INFO process{file="a.txt"}: done lines=30
DEBUG process{file="b.txt"}: read file size=0
 WARN process{file="b.txt"}: empty file, skipping
```

Guidelines: libraries emit log events but **never initialize** a logger (that is the application's decision); applications initialize exactly one, early in `main`. Do not log with `println!`. For a `-v` flag with standard semantics, the `clap-verbosity-flag` crate (3.0.4) provides a ready-made `Verbosity` struct to `#[command(flatten)]`. And if a progress bar is active, route log output through it (`indicatif-log-bridge`, `tracing-indicatif`), or the bar and the log lines garble each other.

---

## 20. Cross-platform concerns

Rust's standard library hides most platform differences, but a CLI meets the rest: paths, file names that are not valid UTF-8, line endings, executable names, config locations, terminals and permissions.

```rust
// file: crossplat/src/main.rs
use std::ffi::OsString;
use std::path::{Path, PathBuf};

fn main() {
    // ---------- Paths: build them, do not concatenate strings ----------
    let p: PathBuf = ["data", "2026", "report.csv"].iter().collect();
    println!("joined path:  {}", p.display()); // data/2026/report.csv on Unix, data\2026\report.csv on Windows
    println!("separator:    {:?}", std::path::MAIN_SEPARATOR);
    println!("file_stem {:?}, extension {:?}, parent {:?}", p.file_stem(), p.extension(), p.parent());
    println!("with_extension: {}", p.with_extension("json").display());
    // An absolute path in join() replaces everything before it:
    println!("join absolute: {}", Path::new("/home/u").join("/etc/passwd").display());

    // ---------- OS strings: file names are not always UTF-8 ----------
    #[cfg(unix)]
    {
        use std::os::unix::ffi::OsStringExt;
        let name = OsString::from_vec(vec![b'r', b'e', b'p', 0xff, b'.', b't', b'x', b't']);
        println!("to_str:            {:?}", name.to_str()); // None: not UTF-8
        println!("to_string_lossy:   {}", name.to_string_lossy());
        println!("Path::display:     {}", Path::new(&name).display());
        println!("Debug:             {name:?}");
    }

    // ---------- Line endings ----------
    let windows_text = "first\r\nsecond\r\nthird";
    let lines: Vec<&str> = windows_text.lines().collect();
    println!("lines() strips \\r\\n: {lines:?}");
    let split: Vec<&str> = windows_text.split('\n').collect();
    println!("split('\\n') keeps \\r: {split:?}");

    // ---------- Platform facts, at compile time ----------
    println!("OS {}, family {}, arch {}", std::env::consts::OS, std::env::consts::FAMILY, std::env::consts::ARCH);
    println!("executable suffix {:?}, dylib {}{}", std::env::consts::EXE_SUFFIX, std::env::consts::DLL_PREFIX, std::env::consts::DLL_SUFFIX);
    if cfg!(windows) {
        println!("running on Windows");
    } else if cfg!(target_os = "macos") {
        println!("running on macOS");
    } else {
        println!("running on a Unix other than macOS");
    }

    // ---------- Home and config directories ----------
    println!("home dir via std: {}", std::env::home_dir().is_some()); // fixed and un-deprecated in Rust 1.86
}
```

```toml
# file: crossplat/Cargo.toml
[package]
name = "crossplat"
version = "0.1.0"
edition = "2024"
```

```console
$ cd crossplat
$ cargo run -q
joined path:  data/2026/report.csv
separator:    '/'
file_stem Some("report"), extension Some("csv"), parent Some("data/2026")
with_extension: data/2026/report.json
join absolute: /etc/passwd
to_str:            None
to_string_lossy:   rep�.txt
Path::display:     rep�.txt
Debug:             "rep\xFF.txt"
lines() strips \r\n: ["first", "second", "third"]
split('\n') keeps \r: ["first\r", "second\r", "third"]
OS linux, family unix, arch x86_64
executable suffix "", dylib lib.so
running on a Unix other than macOS
home dir via std: true
```

Points to notice:

- `Path::join` with an absolute path **replaces** the base (`/home/u` joined with `/etc/passwd` is `/etc/passwd`). Joining user-supplied paths onto a base directory without checking is a classic path-traversal bug; reject absolute paths and `..` components (`Path::components()`) when that matters.
- A Unix file name can be any bytes except `/` and NUL. `to_str()` returns `None` for the name `rep\xFF.txt`; `to_string_lossy()` and `display()` replace the bad byte with `�` (U+FFFD) for **display only**; the `Debug` format shows the exact bytes. Keep paths as `Path`/`OsStr` while working with them, so you can still open such files. Windows file names are UTF-16 and may contain unpaired surrogates, the same problem in another form.
- `str::lines()` handles both `\n` and `\r\n` endings; `split('\n')` leaves `\r` at the end of each line, which later breaks comparisons and shows up as `^M`.
- `std::env::home_dir()` was deprecated for years because of wrong behavior on Windows; Rust 1.86 fixed it and removed the deprecation, so it is fine to use again. For config/cache/data directories, still use `directories`/`dirs`, which know each platform's conventions ([section 6](#6-configuration-files-and-precedence)).

A checklist for portable CLIs:

| Topic | Do | Avoid |
|---|---|---|
| Paths | `Path::join`, `PathBuf::push`, `components()`, `Path::display()` for output | `format!("{dir}/{file}")`, splitting on `'/'` |
| File names | `OsStr`/`OsString`/`PathBuf` end to end; `to_string_lossy` only for display | `to_str().unwrap()` on paths from the user or the disk |
| Arguments | `args_os()` or Clap's `PathBuf`/`OsString` | `env::args()` for file names (panics on non-UTF-8) |
| Line endings | `str::lines()`/`BufRead::lines()` (strip `\r\n`), write `\n`; open files in binary mode as Rust always does | `split('\n')` on text that may come from Windows |
| Case | remember that Windows and (by default) macOS file systems are case-insensitive | assuming `a.txt` and `A.TXT` are different files |
| Executables | `Command::new("git")` finds `git.exe` on Windows; `env::consts::EXE_SUFFIX` when building names | hard-coding `.exe` or `/usr/bin/...` |
| Config and data dirs | the `directories`/`dirs` crates | hard-coding `~/.config` or `%APPDATA%` |
| Temporary files | `tempfile` crate, `env::temp_dir()` | `/tmp/fixed-name` |
| Permissions | `#[cfg(unix)]` + `std::os::unix::fs::PermissionsExt` for modes; `set_readonly` is the portable subset | assuming `chmod` semantics on Windows |
| Signals | `ctrlc` (Ctrl-C on both); `signal-hook` only on Unix | `SIGHUP`/`SIGUSR1` logic without `#[cfg(unix)]` |
| Terminals | `crossterm`, `anstream` (enable ANSI on old Windows consoles automatically), `IsTerminal` | raw escape codes, `termios` directly |
| Symlinks | `symlink_metadata`; Windows distinguishes file and directory symlinks and creating them needs a privilege or Developer Mode | assuming symlinks always exist |
| Path length | `\\?\` prefixed paths or the long-path manifest setting on Windows for paths over 260 characters | deep generated directory trees |

Test on all target platforms in CI (GitHub Actions has Linux, macOS and Windows runners; see [guide 04](04-cargo-tooling-testing.md)). Building for another platform from Linux is possible with `rustup target add x86_64-pc-windows-gnu` plus a MinGW linker, or with `cargo-zigbuild`/`cross`; that is also in guide 04. Windows builds were not run for this guide.

---

## 21. Packaging and distributing

### `cargo install`

The simplest distribution: users with a Rust toolchain run `cargo install your-tool` (from crates.io), `cargo install --git URL`, or `cargo install --path .`. It compiles in release mode and puts the binary in `~/.cargo/bin`. Always recommend `--locked`, so the versions from your `Cargo.lock` are used instead of the newest semver-compatible ones (which might break the build). `cargo-binstall` downloads prebuilt binaries instead of compiling, if you publish them.

```console
$ cd rgrep
$ cargo install -q --locked --path . --root ../install-root 2>&1 | grep -v '^warning: be sure to add'
$ ls ../install-root/bin
rgrep
$ ../install-root/bin/rgrep --version
rgrep 0.1.0
```

(`--root` installs somewhere else than `~/.cargo`: here into a folder of the work directory. Cargo warns that this `bin` folder is not on `PATH`; the `grep -v` hides that warning.)

### A release profile for CLIs

```toml
# In Cargo.toml of a CLI you distribute:
[profile.release]
lto = true            # smaller and a bit faster
codegen-units = 1
strip = true          # no symbols: much smaller
panic = "abort"       # only if you do not rely on unwinding (catch_unwind, cleanup on panic)

# Or keep release as is and add a dedicated profile for published builds:
[profile.dist]
inherits = "release"
lto = "thin"
```

Size and speed trade-offs of each setting are measured in [guide 07](07-performance-and-low-level.md).

### Static binaries with musl

On Linux, a normal Rust binary links dynamically against glibc, and a binary built on a new distribution may refuse to run on an older one (`GLIBC_2.39 not found`). Building for the **musl** target produces a fully static binary that runs on any Linux kernel of the same architecture, including minimal containers (`FROM scratch`):

```console
$ cd rgrep
$ rustup target list --installed | grep musl
x86_64-unknown-linux-musl
$ cargo build -q --release --target x86_64-unknown-linux-musl --target-dir ../musl-target
$ file ../musl-target/x86_64-unknown-linux-musl/release/rgrep | cut -d, -f1-2,4
../musl-target/x86_64-unknown-linux-musl/release/rgrep: ELF 64-bit LSB pie executable, x86-64, static-pie linked
$ ldd ../musl-target/x86_64-unknown-linux-musl/release/rgrep 2>&1
	statically linked
$ printf 'static and portable\n' | ../musl-target/x86_64-unknown-linux-musl/release/rgrep portable -
1:static and portable
```

(The musl target was installed with `rustup target add x86_64-unknown-linux-musl`. Pure-Rust programs build out of the box; crates that compile C code need a musl C compiler, `musl-gcc`, or `cargo-zigbuild`. musl's memory allocator is slower than glibc's for multi-threaded, allocation-heavy programs; tools often switch to `mimalloc` for musl builds.)

### What users expect from a released CLI

- **Prebuilt binaries** for Linux (x86-64 and ARM64, preferably musl), macOS (Apple Silicon and Intel) and Windows, attached to a GitHub release, with checksums.
- **Installers**: a shell one-liner (`curl ... | sh`), a PowerShell one-liner, Homebrew, and ideally distribution packages (`.deb`, `.rpm`, AUR, Scoop, winget, Nix).
- **Shell completions and a man page** inside the archives ([section 5](#5-shell-completions-and-man-pages)).
- `--version` that matches the release tag, a `CHANGELOG`, and a license file.

### cargo-dist

**`cargo-dist`** (crate `cargo-dist` 0.34.0, command `dist`) automates all of that: `dist init` asks which platforms and installers you want and generates a GitHub Actions workflow; pushing a tag like `v1.2.0` then builds every target on native runners, creates the archives, checksums, shell and PowerShell installers, an optional Homebrew formula and MSI, and publishes a GitHub release. Its configuration lives in `dist-workspace.toml` (or `[workspace.metadata.dist]`). It was not run for this guide (it needs a GitHub repository and CI); the typical session is:

```console
$ # skip-test
$ cargo install cargo-dist --locked
$ dist init                  # interactive: targets, installers, CI
$ dist plan                  # show what a release would build
$ git tag v0.1.0 && git push --tags   # CI builds and publishes the release
```

Alternatives: `cargo-release` (version bumps, tags, `cargo publish`), `cross` and `cargo-zigbuild` (cross-compiling), `cargo-deb`/`cargo-generate-rpm` (Linux packages), `cargo-wix` (Windows MSI), and plain GitHub Actions matrices ([guide 04](04-cargo-tooling-testing.md)).

---

## 22. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| `println!` for bulk output | slow: one `write` system call per line even into files | `BufWriter::new(stdout().lock())`, `writeln!`, `flush()` at the end |
| `println!` into a closed pipe | `failed printing to stdout: Broken pipe` panic with `tool \| head` | write with `?` and treat `ErrorKind::BrokenPipe` as success |
| `process::exit` after buffered writes | output missing | return `ExitCode` from `main`, or flush before exiting |
| Logs or progress on stdout | `tool > out.txt` produces a polluted file | diagnostics to stderr |
| Colors when piped | escape codes in files and in `grep` input | `anstream`, `IsTerminal`, honor `NO_COLOR`, offer `--color` |
| `env::args()` with arbitrary file names | panic on non-UTF-8 arguments | `args_os()` or Clap with `PathBuf` |
| `#[command(about)]` without a value | your doc comment is replaced by the `Cargo.toml` description | use the doc comment, or give `about = "..."` explicitly |
| Clap definition mistakes | panic at run time on first use | `Cli::command().debug_assert()` in a unit test |
| globset `*` matches `/` | `src/*.rs` matches files in subdirectories | `GlobBuilder::literal_separator(true)` |
| Filtering a walk after the fact | slow walks through `node_modules`/`target` | `filter_entry` (walkdir) or the `ignore` crate's rules |
| walkdir 3 `Metadata` with `std::os::unix::fs::MetadataExt` | "no method named `ino`/`blocks`/`nlink`" | `use walkdir::os::unix::MetadataExt` |
| Writing a config/data file in place | truncated file after a crash | temp file in the same directory + `sync_all` + rename (`tempfile::persist`) |
| Memory-mapping files others may modify | `SIGBUS`, undefined behavior | map only files you control; otherwise read |
| Writing all input to a child before reading its output | deadlock with large data | a writer thread (or async) for stdin |
| Dropping a `Child` without `wait` | zombie processes | `wait()`, `output()` or `status()` |
| Building shell commands from user input | command injection | `Command::new(prog).arg(user_value)`, never `sh -c` + `format!` |
| Heavy work inside a signal handler | deadlocks, crashes | set a flag or send a message (`ctrlc`, `signal-hook`) |
| `kill $!` after `cargo run ... &` | signal goes to `cargo`, not your program | signal the program's own PID (PID file, `pgrep`) |
| TCP treated as message-based | merged or split messages under load | framing: lines, length prefixes, `tokio_util::codec` |
| Small writes on a socket | 40 ms delays | `set_nodelay(true)`, buffered writers |
| Unbounded line reads from the network | memory exhaustion from one client | `LinesCodec::new_with_max_length` or explicit limits |
| Holding a `std::sync::Mutex` across `.await` | deadlocks or "future is not Send" errors | release before awaiting, or `tokio::sync::Mutex` |
| TUI panics leaving the terminal in raw mode | broken terminal after a crash | `ratatui::run`/`ratatui::init` (installs a restoring panic hook) |
| `serde_yaml` in new code | deprecated, unmaintained | `serde-saphyr` (or another maintained YAML crate) |
| Upgrading to `bincode = "3"` | `compile_error!` with an xkcd link | stay on 2.0.1 or move to `postcard` |
| `cargo install` without `--locked` | build breaks when a dependency releases a bad version | `cargo install --locked` |
| glibc-linked binary on an older distribution | `GLIBC_2.xx not found` | build with the musl target, or on an old base image |

---

## 23. Cheat sheet

```rust
// ---------- Clap (derive) ----------
#[derive(Parser)] #[command(name = "tool", version, about)]
struct Cli {
    input: PathBuf,                                         // positional, required
    #[arg(short, long, default_value_t = 4)] jobs: usize,   // -j 8 / --jobs 8
    #[arg(short, long, action = ArgAction::Count)] verbose: u8,
    #[arg(long, value_enum, default_value_t = Fmt::Text)] format: Fmt,
    #[arg(long, env = "TOOL_TOKEN", hide_env_values = true)] token: Option<String>,
    #[arg(long, value_parser = clap::value_parser!(u16).range(1..))] port: u16,
    #[arg(long, conflicts_with = "quiet")] debug: bool,
    #[command(flatten)] common: CommonArgs,
    #[command(subcommand)] cmd: Option<Cmd>,
}
let cli = Cli::parse();      // or Cli::try_parse_from([...])
clap_complete::generate(Shell::Bash, &mut Cli::command(), "tool", &mut io::stdout());

// ---------- Exit codes ----------
fn main() -> ExitCode { ...; ExitCode::from(2) }   // or -> anyhow::Result<()>

// ---------- stdin / stdout ----------
let mut out = BufWriter::new(io::stdout().lock()); writeln!(out, "...")?; out.flush()?;
let input: Box<dyn BufRead> = if path == "-" { Box::new(io::stdin().lock()) } else { Box::new(BufReader::new(File::open(path)?)) };
reader.read_until(b'\n', &mut buf)?;                // bytes, any encoding
io::stdout().is_terminal()                          // std::io::IsTerminal
Err(e) if e.kind() == ErrorKind::BrokenPipe => ExitCode::SUCCESS

// ---------- Files ----------
WalkDir::new(root).sort_by_file_name().into_iter().filter_entry(|e| !is_hidden(e))
ignore::WalkBuilder::new(root).hidden(false).build()        // honors .gitignore
globset::Glob::new("**/*.rs")?.compile_matcher().is_match(path)
let mut tmp = NamedTempFile::new_in(dir)?; tmp.write_all(data)?; tmp.as_file().sync_all()?; tmp.persist(path)?;
let map = unsafe { memmap2::Mmap::map(&file)? };

// ---------- Processes and signals ----------
Command::new("sort").stdin(Stdio::from(child.stdout.take().unwrap())).output()?;
child.try_wait()?; child.kill()?; child.wait()?;
ctrlc::set_handler(move || flag.store(false, SeqCst))?;
for sig in Signals::new([SIGHUP, SIGTERM])?.forever() { ... }

// ---------- Networking ----------
let l = TcpListener::bind("127.0.0.1:0")?; for s in l.incoming() { thread::spawn(...) }
let l = tokio::net::TcpListener::bind(addr).await?; let (s, _) = l.accept().await?; tokio::spawn(handle(s));
tokio::select! { r = lines.next_line() => ..., m = rx.recv() => ..., _ = tokio::signal::ctrl_c() => break }

// ---------- Ratatui ----------
ratatui::run(|terminal| app.run(terminal))          // raw mode + alternate screen + panic hook
let Ok(mut t) = Terminal::new(TestBackend::new(40, 10)); t.draw(|f| app.render(f)); println!("{}", t.backend());

// ---------- Formats ----------
serde_json::to_string_pretty(&v)?; toml::from_str::<T>(s)?; serde_saphyr::to_string(&v)?;
csv::Writer::from_writer(w).serialize(row)?; postcard::to_allocvec(&v)?;

// ---------- Logging ----------
env_logger::Builder::new().filter_level(level).parse_default_env().init();
tracing_subscriber::fmt().with_env_filter(EnvFilter::from_default_env()).with_writer(io::stderr).init();
```

```sh
cargo install --locked --path .
cargo build --release --target x86_64-unknown-linux-musl     # static Linux binary
dist init && dist plan                                        # cargo-dist releases
```

---

## 24. Official references

- Command Line Applications in Rust (book): https://rust-cli.github.io/book/
- Clap documentation and derive tutorial: https://docs.rs/clap/latest/clap/_derive/_tutorial/index.html ; derive reference: https://docs.rs/clap/latest/clap/_derive/index.html
- clap_complete: https://docs.rs/clap_complete ; clap_mangen: https://docs.rs/clap_mangen
- `std::process`: https://doc.rust-lang.org/std/process/index.html ; `std::io::IsTerminal`: https://doc.rust-lang.org/std/io/trait.IsTerminal.html
- `std::net`: https://doc.rust-lang.org/std/net/index.html
- NO_COLOR convention: https://no-color.org/ ; CLICOLOR: https://bixense.com/clicolors/
- anstream: https://docs.rs/anstream ; owo-colors: https://docs.rs/owo-colors ; indicatif: https://docs.rs/indicatif
- walkdir: https://docs.rs/walkdir ; ignore: https://docs.rs/ignore ; globset: https://docs.rs/globset
- tempfile: https://docs.rs/tempfile ; memmap2: https://docs.rs/memmap2
- regex: https://docs.rs/regex ; ripgrep's design notes: https://blog.burntsushi.net/ripgrep/
- ctrlc: https://docs.rs/ctrlc ; signal-hook: https://docs.rs/signal-hook
- Ratatui: https://ratatui.rs/ ; Crossterm: https://docs.rs/crossterm
- Tokio tutorial: https://tokio.rs/tokio/tutorial ; tokio-util codecs: https://docs.rs/tokio-util/latest/tokio_util/codec/
- Serde: https://serde.rs/ ; serde_json: https://docs.rs/serde_json ; toml: https://docs.rs/toml ; serde-saphyr: https://docs.rs/serde-saphyr ; csv: https://docs.rs/csv ; postcard: https://docs.rs/postcard
- env_logger: https://docs.rs/env_logger ; tracing-subscriber: https://docs.rs/tracing-subscriber
- directories: https://docs.rs/directories
- cargo install: https://doc.rust-lang.org/cargo/commands/cargo-install.html
- cargo-dist: https://opensource.axo.dev/cargo-dist/
