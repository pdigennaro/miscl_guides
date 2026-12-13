# GDScript

This guide is the complete reference for GDScript, the scripting language built into Godot. It assumes that you already know how to program (in Python, C#, JavaScript, Java or similar) but have never written GDScript. It covers the syntax, every literal and operator, all built-in types, static typing, typed collections, functions, lambdas and `Callable`, classes and inheritance, properties, enums, `match`, every annotation, signals and `await` coroutines, errors and warnings, documentation comments, format strings, the official style guide, debugging and performance. It also lists what changed in GDScript in Godot 4.8.

The other guides of the series build on this one. How nodes, scenes and the scene tree work (the node life cycle, `_ready`, `_process`, groups, signals between nodes, autoloads) is in [guide 02](02-nodes-scenes-and-scene-tree.md). Custom `Resource` classes and saving data are in [guide 04](04-resources-data-and-saving.md). Editor plugins and the deeper side of `@tool` scripts are in [guide 13](13-csharp-gdextension-and-editor-plugins.md), RPCs in [guide 12](12-networking-multiplayer-and-threads.md), and profiling and automated testing in [guide 14](14-export-debugging-performance-and-testing.md).

> **Every example was run.** Every file whose first line is a `# file:` comment (or `; file:` for `project.godot`) was written to disk, and the `console` blocks show the real commands and their real output, produced with Godot **4.8-stable** (`4.8.stable.official.6b1d9928d`) on x86-64 Linux. Most examples are small scripts that extend `SceneTree` and run with `godot --headless --no-header --script FILE.gd`, so they print text and exit. In outputs, `<any>` marks text that changes from run to run (object IDs, timings), and a line `...` stands for lines left out. GDScript in this guide is indented with tabs, as Godot does by default.

## Table of Contents

1. [What GDScript is](#1-what-gdscript-is)
2. [How to run the examples](#2-how-to-run-the-examples)
3. [Syntax basics](#3-syntax-basics)
4. [Literals](#4-literals)
5. [Operators](#5-operators)
6. [Variables, constants and scope](#6-variables-constants-and-scope)
7. [Built-in types and `Variant`](#7-built-in-types-and-variant)
8. [Strings, `StringName` and `NodePath`](#8-strings-stringname-and-nodepath)
9. [Math types: vectors, rectangles, transforms and colors](#9-math-types-vectors-rectangles-transforms-and-colors)
10. [Arrays, dictionaries and packed arrays](#10-arrays-dictionaries-and-packed-arrays)
11. [Value and reference semantics](#11-value-and-reference-semantics)
12. [Static typing](#12-static-typing)
13. [Typed arrays and typed dictionaries](#13-typed-arrays-and-typed-dictionaries)
14. [Control flow](#14-control-flow)
15. [`match`](#15-match)
16. [Functions](#16-functions)
17. [Lambdas, closures and `Callable`](#17-lambdas-closures-and-callable)
18. [Classes and inheritance](#18-classes-and-inheritance)
19. [Static variables and static functions](#19-static-variables-and-static-functions)
20. [Abstract classes and methods](#20-abstract-classes-and-methods)
21. [Properties: setters and getters](#21-properties-setters-and-getters)
22. [Enums](#22-enums)
23. [Signals](#23-signals)
24. [Coroutines and `await`](#24-coroutines-and-await)
25. [Annotations](#25-annotations)
26. [Exports in depth](#26-exports-in-depth)
27. [Tool scripts](#27-tool-scripts)
28. [Errors, assertions and printing](#28-errors-assertions-and-printing)
29. [Warnings](#29-warnings)
30. [Documentation comments](#30-documentation-comments)
31. [Format strings](#31-format-strings)
32. [Style guide](#32-style-guide)
33. [Debugging GDScript](#33-debugging-gdscript)
34. [Performance](#34-performance)
35. [A larger example: a turn-based combat simulator](#35-a-larger-example-a-turn-based-combat-simulator)
36. [Coming from Python or C#](#36-coming-from-python-or-c)
37. [GDScript changes by version, and what is new in 4.8](#37-gdscript-changes-by-version-and-what-is-new-in-48)
38. [Common pitfalls](#38-common-pitfalls)
39. [Cheat sheet](#39-cheat-sheet)
40. [Official references](#40-official-references)

---

## 1. What GDScript is

GDScript is a high-level, dynamically typed language with **optional static typing**, made for Godot and built into it. Its syntax is close to Python: blocks are defined by indentation, there are no semicolons or braces, and `for`/`while`/`if` look familiar. But it is *not* Python. It has no Python standard library, no `import`, no generators or list comprehensions, and its object model comes from Godot, not from Python.

### Why Godot has its own language

Godot's own documentation gives the reasons, and they explain a lot of GDScript's design:

- **Tight engine integration.** Every value in GDScript is a `Variant`, the same tagged union the engine uses internally for properties, signals, method arguments and serialization. A GDScript `Vector2` *is* the engine's `Vector2`; no conversion or marshaling happens when you call an engine method.
- **No garbage collector.** Objects that extend `RefCounted` are freed the moment their last reference goes away (reference counting). Nodes and plain `Object`s are freed explicitly (`free()`, `queue_free()`). There are no garbage-collection pauses in the middle of a frame, which matters for games.
- **Hot reload and editor integration.** The editor parses scripts as you type, shows errors and warnings inline, autocompletes engine classes and node paths, and can reload a changed script into a running game.
- **Small and embeddable.** GDScript is a module of the engine, written in C++. It works on every platform Godot exports to, including the web and consoles, without an external runtime.

### How a script runs

When Godot loads a `.gd` file, it goes through four stages:

1. The **tokenizer** turns the text into tokens (it also tracks indentation and produces `INDENT`/`DEDENT` tokens, like Python).
2. The **parser** builds a syntax tree and reports *parse errors* (bad syntax).
3. The **analyzer** resolves names and types, infers types for `:=`, checks static types and produces most *errors* and *warnings*.
4. The **compiler** produces bytecode for the GDScript **virtual machine**. If the types of an operation are known at compile time, the compiler emits a specialized instruction (for example "add two `int`s"); otherwise it emits a generic instruction that checks the types at run time. This is why typed code runs faster ([section 34](#34-performance)).

All of this happens when the script is loaded, which is why a syntax error in any line makes the whole script fail to load, even if that line would never run. Exported games ship the scripts either as text or as a compact binary token format (the export preset option **Script > GDScript Export Mode**), but they are still compiled on load: there is no ahead-of-time compilation to native code.

### What a script is

Each `.gd` file is a **class**. Its first meaningful line is usually `extends SomeClass`; the variables declared at the top level are member variables, and the functions are methods. When you attach a script to a node in the editor, the node becomes an instance of that class. A script without `extends` extends `RefCounted`.

```gdscript
extends Node2D            # this file is a class that extends Node2D

var speed: float = 200.0  # a member variable (a property of every instance)

func _process(delta: float) -> void:   # a method; Godot calls it every frame
	position.x += speed * delta
```

Classes, inheritance and `class_name` are in [section 18](#18-classes-and-inheritance). How the engine calls `_ready`, `_process` and the other virtual methods is in [guide 02](02-nodes-scenes-and-scene-tree.md).

### GDScript compared with C# and GDExtension

| | GDScript | C# | GDExtension (C++, Rust, ...) |
|---|---|---|---|
| Build step | none (compiled on load) | .NET build | native compiler |
| Speed | slowest of the three; much faster when typed | fast (JIT/AOT) | fastest |
| Editor integration | complete (autocomplete of node paths, inline errors, hot reload) | good, through an external IDE | through an external IDE |
| Platforms | all | desktop and mobile (see [guide 13](13-csharp-gdextension-and-editor-plugins.md) for the details) | each platform you compile for |
| Best for | gameplay code, prototypes, tools, most games | larger code bases, .NET libraries | hot loops, existing native libraries |

You can mix them in one project. Most Godot games are written mostly or entirely in GDScript. [Guide 13](13-csharp-gdextension-and-editor-plugins.md) covers C# and GDExtension.

---

## 2. How to run the examples

You can run GDScript in three ways:

1. **In the editor**, attached to a node in a scene: press **F5** (run the main scene) or **F6** (run the current scene). Output goes to the **Output** panel at the bottom.
2. **As a standalone script** from the command line: `godot --headless --script file.gd`. The script must extend `SceneTree` or `MainLoop`, because it *replaces* the main loop. Godot calls its `_init()` (and then `_initialize()`, `_process()` and so on); the script ends the program with `quit()`.
3. **In a project**, from the command line: `godot --headless --path project_dir` runs the main scene.

Most examples in this guide use the second way, inside a tiny project folder called `lang` (a folder becomes a Godot project when it contains a `project.godot` file):

```ini
; file: lang/project.godot
config_version=5

[application]
config/name="G03 Lang"
```

```gdscript
# file: lang/hello.gd
extends SceneTree

func _init() -> void:
	print("Hello from GDScript on Godot ", Engine.get_version_info().string)
	var answer: int = 6 * 7
	print("The answer is ", answer)
	quit()
```

```console
$ cd lang
$ godot --version
4.8.stable.official.6b1d9928d
$ godot --headless --no-header --script hello.gd
Hello from GDScript on Godot 4.8-stable (official)
The answer is 42
```

The options mean:

| Option | Meaning |
|---|---|
| `--headless` | no window, dummy audio and rendering drivers; good for scripts, servers and CI |
| `--no-header` | do not print the "Godot Engine v4.8..." banner |
| `--script FILE` | run FILE as the main loop instead of the project's main scene |
| `--path DIR` | use the project in DIR (default: the current folder, if it holds a `project.godot`) |
| `--quit-after N` | quit after N frames (useful when a script might stop before reaching `quit()`) |
| `--check-only` | with `--script`: only parse and analyze the script, report errors and exit |
| `-d`, `--debug` | start the command-line debugger ([section 33](#33-debugging-gdscript)) |

Two details matter for standalone scripts:

- `quit()` does not stop the function. It asks the main loop to stop at the end of the current iteration, so the lines after `quit()` still run.
- If a **runtime error** happens inside `_init()`, the function is aborted, `quit()` is never reached, and Godot keeps running with an empty main loop forever. That is why the examples that show runtime errors add `--quit-after 1`.

A script can only extend `SceneTree` once per process. When an example needs `class_name` classes, several files or scenes, it uses its own small project and runs it with `--path`.

---

## 3. Syntax basics

### Indentation, lines and comments

GDScript uses indentation to define blocks, like Python. A line ending with `:` opens a block, and the next lines must be indented one level more. Tabs are the default and the recommended style; spaces also work, but **you must not mix tabs and spaces** in one file's indentation ("Used tab character for indentation instead of space as used before in the file."). A block cannot be empty: use `pass`.

```gdscript
# file: lang/syntax.gd
extends SceneTree

# A comment starts with # and runs to the end of the line.
## A comment that starts with ## is a documentation comment (section 30).

func _init() -> void:
	var total: int = 0
	for i in 5:            # a block starts after ":"
		total += i         # one level deeper
	print("total = ", total)

	# A statement may continue on the next line inside (), [] or {}:
	var long_sum: int = (1 + 2 + 3
			+ 4 + 5)
	# ...or after a backslash at the end of the line:
	var other: int = 10 + \
			20
	print(long_sum, " ", other)

	# Several statements on one line with ";" (allowed, but not idiomatic):
	var a: int = 1; var b: int = 2
	print(a + b)

	# A one-line block can follow the colon directly:
	if a < b: print("a is smaller")

	# An empty block needs "pass":
	if a > 100:
		pass

	quit()
```

```console
$ cd lang
$ godot --headless --no-header --script syntax.gd
total = 10
15 30
3
a is smaller
```

The style guide (section 32) asks for *two* indentation levels for continuation lines, so that they are not confused with a block, as in `long_sum` above.

GDScript has no multi-line comment syntax. A string literal on its own line *looks* like one (Python programmers write `"""docstrings"""`), but in Godot 4.8 it produces a **standalone expression** warning; see [section 29](#29-warnings).

### Keywords

These words are reserved. You cannot use them as names of variables, functions or classes:

| Keyword | Meaning |
|---|---|
| `if`, `elif`, `else` | conditionals ([section 14](#14-control-flow)) |
| `for`, `while`, `break`, `continue`, `pass` | loops and the empty statement |
| `match`, `when` | pattern matching and pattern guards ([section 15](#15-match)); both are *soft* keywords: outside a `match` they can still be used as names |
| `return` | return from a function |
| `func`, `static`, `const`, `var`, `enum`, `signal` | declarations |
| `class`, `class_name`, `extends` | class declarations ([section 18](#18-classes-and-inheritance)) |
| `is`, `as`, `in`, `not`, `and`, `or` | operators ([section 5](#5-operators)) |
| `self`, `super` | the current instance; the parent class's implementation |
| `await` | wait for a signal or a coroutine ([section 24](#24-coroutines-and-await)) |
| `breakpoint` | stop in the debugger ([section 33](#33-debugging-gdscript)) |
| `preload` | load a resource when the script is compiled |
| `assert` | debug-only check ([section 28](#28-errors-assertions-and-printing)) |
| `void` | "returns nothing" in function signatures |
| `true`, `false`, `null` | literal values |
| `PI`, `TAU`, `INF`, `NAN` | constants (π, 2π, infinity, not-a-number) |
| `yield`, `trait`, `namespace` | reserved: `yield` was Godot 3's `await`; the other two are reserved for possible future features |

Names (identifiers) may contain letters, digits and `_`, and must not start with a digit. They are case-sensitive. Unicode letters are allowed (`var größe := 3`), but the analyzer warns about identifiers that contain characters that look like Latin letters but are not (the `CONFUSABLE_IDENTIFIER` warning), because `а` (Cyrillic) and `a` (Latin) look the same.

---

## 4. Literals

A **literal** is a value written directly in the code. GDScript has literals for numbers, strings, `StringName`, `NodePath`, arrays, dictionaries, booleans and `null`. Everything else (vectors, colors, ...) is created with a constructor call such as `Vector2(1, 2)`.

```gdscript
# file: lang/literals.gd
extends SceneTree

func _init() -> void:
	# Integers: 64-bit signed.
	print(42, " ", -7, " ", 1_000_000)          # "_" separates digits, anywhere
	print(0xFF, " ", 0xdead_BEEF, " ", 0b1010_1010)  # hexadecimal, binary
	# Floats: 64-bit (double precision).
	print(3.14, " ", 1.0, " ", 1e3, " ", 2.5e-3, " ", .5, " ", 1.)
	print(58.1e-10, " ", 1_000.5)
	# Booleans and null
	print(true, " ", false, " ", null)

	# Strings: double or single quotes, the same thing.
	print("double", " ", 'single', " ", "it's", " ", 'say "hi"')
	# Escape sequences
	print("tab:\t| newline:\\n | quote:\" | unicode:\u00e9 \U01F600 | backslash:\\")
	# Triple-quoted strings can span lines.
	print("""first line
second line""")
	# Raw strings: backslashes are not escapes (handy for regular expressions).
	print(r"C:\new\table", " ", r"\d+\.\d+")
	# Adjacent literals are NOT concatenated (unlike Python): use +.
	print("con" + "cat")

	# StringName: an interned string, compared by pointer (fast).
	print(&"jump", " ", typeof(&"jump") == TYPE_STRING_NAME)
	# NodePath: a pre-parsed path to a node and/or property.
	print(^"Player/Sprite2D:modulate", " ", typeof(^"a/b") == TYPE_NODE_PATH)

	# Array and Dictionary literals
	print([1, "two", 3.0, [4]])
	print({"name": "Ada", "age": 36, 7: "seven"})
	# Lua-style dictionary syntax: keys become String keys.
	print({name = "Ada", age = 36})
	# Trailing commas are allowed.
	print([1, 2, 3,], {"a": 1,})
	quit()
```

```console
$ cd lang
$ godot --headless --no-header --script literals.gd
42 -7 1000000
255 3735928559 170
3.14 1.0 1000.0 0.0025 0.5 1.0
0.00000000581 1000.5
true false <null>
double single it's say "hi"
tab:	| newline:\n | quote:" | unicode:é 😀 | backslash:\
first line
second line
C:\new\table \d+\.\d+
concat
jump true
Player/Sprite2D:modulate true
[1, "two", 3.0, [4]]
{ "name": "Ada", "age": 36, 7: "seven" }
{ &"name": "Ada", &"age": 36 }
[1, 2, 3]{ "a": 1 }
```

Things to notice in the output:

- `1e3` is a `float` (`1000.0`), not an `int`, even though it has no decimal point.
- `print()` of a float always shows the decimal point (`1.0`) and never uses scientific notation (`58.1e-10` prints as `0.00000000581`).
- `null` prints as `<null>`.
- `\U01F600` takes exactly six hex digits (`\u` takes four). The emoji printed correctly because the terminal is UTF-8.
- The Lua-style dictionary `{name = "Ada"}` has **`StringName`** keys (`&"name"`), not `String` keys. Because `"name" == &"name"` is true and dictionary lookups convert between the two, `d["name"]` and `d.name` both work, but the keys print differently and `typeof()` tells them apart.
- `&"jump"` and `^"Player/Sprite2D:modulate"` print like strings, but they are different types. [Section 8](#8-strings-stringname-and-nodepath) explains why they exist.

### Number literal details

| Form | Example | Type |
|---|---|---|
| decimal integer | `42`, `-7`, `1_000_000` | `int` |
| hexadecimal | `0xFF`, `0x_FF_FF` | `int` |
| binary | `0b1010` | `int` |
| float with a point | `3.14`, `.5`, `1.` | `float` |
| scientific | `1e3`, `2.5e-3`, `1E6` | `float` |
| special floats | `INF`, `-INF`, `NAN` | `float` |

There are no unsigned or 32-bit integer types in GDScript. Integers are always 64-bit signed and **wrap around** on overflow without an error:

```gdscript
# file: lang/int_limits.gd
extends SceneTree

func _init() -> void:
	var big: int = 9223372036854775807   # 2^63 - 1, the largest int
	print(big + 1)                      # wraps to the smallest int
	print(0.1 + 0.2, " ", 0.1 + 0.2 == 0.3, " ", is_equal_approx(0.1 + 0.2, 0.3))
	print(1.0 / 0.0, " ", -1.0 / 0.0, " ", is_nan(NAN), " ", NAN == NAN)
	print(var_to_str(0.1 + 0.2))        # the exact value, with all digits
	quit()
```

```console
$ cd lang
$ godot --headless --no-header --script int_limits.gd
-9223372036854775808
0.3 false true
inf -inf true false
0.30000000000000004
```

`print()` rounds floats for display, so `0.1 + 0.2` *prints* as `0.3`, yet it is not equal to `0.3`. Compare floats with `is_equal_approx()` (or `is_zero_approx()`), never with `==`. `var_to_str()` shows the full value. Dividing a float by zero gives `inf`; dividing an *integer* by zero is a runtime error ("Division by zero error in operator '/'."), and if both sides are constants the script does not even load. There are no octal literals: `0o17` fails with "Invalid numeric notation".

### String literal details

| Escape | Meaning |
|---|---|
| `\n` | newline |
| `\t` | tab |
| `\r` | carriage return |
| `\a`, `\b`, `\f`, `\v` | alert, backspace, form feed, vertical tab |
| `\"`, `\'` | quote |
| `\\` | backslash |
| `\uXXXX` | Unicode code point, 4 hex digits |
| `\UXXXXXX` | Unicode code point, 6 hex digits |

A backslash at the end of a line *inside* a string continues the string on the next line without inserting a newline. Raw strings (`r"..."`, `r'...'`, `r"""..."""`) keep backslashes as they are; the only thing you cannot write in a raw string is its own closing quote right after a backslash.

---

## 5. Operators

### Precedence

From highest to lowest priority. Operators in the same row have the same priority and are evaluated left to right, except `**` (see below) and the ternary `if`/`else`.

| Operator | Description |
|---|---|
| `( )` | grouping |
| `x[index]` | subscript (arrays, dictionaries, strings, vectors) |
| `x.attribute` | attribute access |
| `foo()` | function call |
| `await x` | wait for a signal or coroutine |
| `x is Node`, `x is not Node` | type test |
| `x ** y` | power |
| `~x` | bitwise NOT |
| `+x`, `-x` | identity, negation |
| `x * y`, `x / y`, `x % y` | multiplication, division, remainder |
| `x + y`, `x - y` | addition (also string and array concatenation), subtraction |
| `x << y`, `x >> y` | bit shifts |
| `x & y` | bitwise AND |
| `x ^ y` | bitwise XOR |
| `x \| y` | bitwise OR |
| `x == y`, `x != y`, `x < y`, `x > y`, `x <= y`, `x >= y` | comparisons |
| `x in y`, `x not in y` | containment |
| `not x`, `!x` | boolean NOT |
| `x and y`, `x && y` | boolean AND (short-circuit) |
| `x or y`, `x \|\| y` | boolean OR (short-circuit) |
| `a if cond else b` | ternary conditional |
| `x as Node` | cast |
| `=`, `+=`, `-=`, `*=`, `/=`, `**=`, `%=`, `&=`, `\|=`, `^=`, `<<=`, `>>=` | assignment (a statement, not an expression) |

Surprises compared with other languages:

- **`**` is left-associative**: `2 ** 2 ** 3` is `(2 ** 2) ** 3 = 64`, not `2 ** 8 = 256` as in Python. Use parentheses.
- `**` binds tighter than unary minus, so `-a ** 2` is `-(a ** 2)`, like in mathematics. But `-2 ** 2` is `4`, because the tokenizer reads `-2` as one negative number literal *before* the operator is applied. Use parentheses whenever a minus sign meets `**`.
- Assignment is a statement: `if (x = 5):` is a parse error, and you cannot chain `a = b = 0`.
- There is no `++`/`--`, and no `?.` or `??` (null-conditional) operators.
- `as` has a very low priority: `x as Node2D.position` does not parse as you hope; write `(x as Node2D).position`.

```gdscript
# file: lang/operators.gd
extends SceneTree

func _init() -> void:
	# Arithmetic
	print(7 / 2, " ", -7 / 2, " ", 7.0 / 2, " ", 7 / 2.0)   # int / int is int (truncated)
	print(7 % 3, " ", -7 % 3, " ", fmod(7.5, 2.0))          # % keeps the sign of the left side
	print(posmod(-7, 3), " ", fposmod(-7.5, 2.0))           # always non-negative
	print(2 ** 10, " ", 2 ** 0.5, " ", 2.0 ** 3, " ", 2 ** -1)
	var a: int = 2
	print(2 ** 2 ** 3, " ", 2 ** (2 ** 3), " ", -a ** 2, " ", -2 ** 2)
	# Bitwise (on int)
	print(0b1100 & 0b1010, " ", 0b1100 | 0b1010, " ", 0b1100 ^ 0b1010, " ", ~0, " ", 1 << 4, " ", 256 >> 2)
	# Comparison of int and float works by value
	print(1 == 1.0, " ", 3 < 3.5)
	# Strings compare lexicographically (by Unicode code point)
	print("apple" < "banana", " ", "Zebra" < "apple", " ", "a" + "b" == "ab")
	# Containment
	print("ell" in "hello", " ", 2 in [1, 2, 3], " ", "key" in {"key": 0}, " ", 0 in {"key": 0})
	print(5 not in [1, 2], " ", not true, " ", !false)
	# Boolean operators return bool, and short-circuit
	print(true and false, " ", true or false, " ", true && true, " ", false || false)
	print(null or 5)     # unlike Python, NOT 5: "or" always returns a bool
	# Ternary
	var hp: int = 30
	print("alive" if hp > 0 else "dead")
	# Vector arithmetic works element-wise
	print(Vector2(1, 2) * 2, " ", Vector2(1, 2) + Vector2(3, 4), " ", Vector2i(7, 9) / 2)
	# Array and string concatenation
	print([1, 2] + [3], " ", "ab" + "cd", " ", "ab".repeat(3))
	quit()
```

```console
$ cd lang
$ godot --headless --no-header --script operators.gd
3 -3 3.5 3.5
1 -1 1.5
2 0.5
1024 1.4142135623731 8.0 0
64 256 -4 4
8 14 6 -1 16 64
true true
true true true
true true true false
true false true
false true true false
true
alive
(2.0, 4.0) (4.0, 6.0) (3, 4)
[1, 2, 3] abcd ababab
```

What the output shows:

- `int / int` truncates toward zero (`-7 / 2` is `-3`, Python gives `-4`). If either side is a `float`, the result is a `float`. The analyzer emits an `INTEGER_DIVISION` warning for `7 / 2` written with two integer literals or `int` variables, because it is often a bug.
- `%` on integers keeps the sign of the dividend (`-7 % 3` is `-1`), like C. Use `posmod()`/`fposmod()` for a result that is always positive (wrapping an index, for example). `%` does **not** work on floats: `7.5 % 2` fails to load with "Invalid operands to operator %, float and int". Use `fmod(7.5, 2.0)` (sign of the dividend) or `fposmod()`.
- Bit shifts with a negative *constant* operand (`-16 >> 2`, `1 << -1`) are rejected at load time with "Invalid operands for bit shifting. Only positive operands are supported.". With variables the check does not happen: `n >> 2` with `n = -16` gives `-4` (an arithmetic shift), and a negative shift count gives a meaningless result. Keep shift counts in `0..63`.
- `2 ** -1` is `0`: an integer power stays an integer. Use `2.0 ** -1` for `0.5`.
- `null or 5` is `true`, not `5`. In GDScript `and`/`or` always produce a `bool`. The Python idiom `name = value or default` does not work.
- There is no string repetition with `*`: `"ab" * 3` fails to load with "Invalid operands to operator *, String and int". Use `"ab".repeat(3)`.
- `Vector2i(7, 9) / 2` is `(3, 4)`: integer vectors divide like integers.

### Comparing values of different types

`==` between values of unrelated types (for example a `String` and an `int`) is a **runtime error** when the analyzer cannot see the types, and a compile-time error when it can:

```gdscript
# file: lang/compare_types.gd
extends SceneTree

func _init() -> void:
	var a: Variant = "1"
	var b: Variant = 1
	print("before")
	print(a == b)
	print("after")
	quit()
```

```console
$ cd lang
$ godot --headless --no-header --quit-after 1 --script compare_types.gd
before
SCRIPT ERROR: Invalid operands 'String' and 'int' in operator '=='.
          at: _init (res://compare_types.gd:8)
          GDScript backtrace (most recent call first):
              [0] _init (res://compare_types.gd:8)
```

The function stops at the error; "after" is never printed. Convert first (`int(a) == b` or `str(b) == a`), or check the type with `typeof()` or `is`. Comparing anything with `null` is always allowed (`x == null`), and `int` vs `float` comparisons are allowed. To compare values of any type safely, use `is_same()` (identity, or equality for value types) or the global `typeof(a) == typeof(b) and a == b`.

### `is`, `as` and `in`

- `value is Type` tests the type at run time. `Type` may be a built-in type (`int`, `Array`, `Vector2`), an engine class (`Node2D`), a `class_name`, an inner class, a preloaded script constant, or a typed collection. `is not` is the negation (`x is not Node`, Godot 4.2+).
- `value as Type` converts or casts. For objects it returns `null` if the object is not of that type; between built-in types it converts only where a conversion exists (`5.7 as int` is `5`, but `"5" as int` fails with "Cannot cast a value of type "String" as "int"": use `int("5")`). Details in [section 12](#12-static-typing).
- `x in container` works for `Array` and packed arrays (element), `Dictionary` (key), `String` (substring) and `Object` (property name: `"position" in node`).

---

## 6. Variables, constants and scope

### `var`

`var` declares a variable. You can give it a type, an initial value, both, or neither:

```gdscript
var a                      # untyped (Variant), starts as null
var b = 5                  # untyped, holds an int now but may hold anything later
var c: int                 # typed, starts as 0 (the default of the type)
var d: int = 5             # typed, explicit initial value
var e := 5                 # typed by inference: the type of the initializer (int)
```

Typed variables can only hold values of their type; the analyzer checks assignments, and the runtime checks the rest ([section 12](#12-static-typing)). An untyped variable is a `Variant` that can change type at any time.

A typed variable without an initializer starts with the **default value of its type**, not `null`: `0` for `int`, `0.0` for `float`, `false` for `bool`, `""` for `String`, `Vector2(0, 0)` for `Vector2`, an empty `Array` for `Array`, and `null` for object types.

### Member variables, local variables and scope

Variables declared at the top level of a script (outside functions) are **member variables**: every instance has its own copy, and they are visible as properties of the object (`node.speed`). Variables declared in a function are **local**: they live until the end of the block (the indented region) where they were declared.

```gdscript
# file: lang/scope.gd
extends SceneTree

var counter: int = 0             # member variable
var created_at: int = Time.get_ticks_usec() # initializers run for each new instance

func _init() -> void:
	var x: int = 1               # local to _init
	if x > 0:
		var inside: String = "only in this block"
		print(inside)
	# print(inside)              # error: Identifier "inside" not declared in the current scope.
	for i in 3:
		counter += 1             # members are accessible from any method
	print("counter = ", counter)
	print("counter is a property: ", get("counter"), " ", "counter" in self)
	print(created_at > 0)
	quit()
```

```console
$ cd lang
$ godot --headless --no-header --script scope.gd
only in this block
counter = 3
counter is a property: 3 true
true
```

Member initializers run in order of declaration, before `_init()`, every time an instance is created. They may call functions and use earlier members. GDScript has no global variables: for state shared by the whole game use an **autoload** (a node added to the tree at startup, [guide 02](02-nodes-scenes-and-scene-tree.md)) or a **static variable** ([section 19](#19-static-variables-and-static-functions)).

### Shadowing

A local variable may have the same name as a member variable or a global. The local one wins inside its scope, and the analyzer warns (`SHADOWED_VARIABLE`, `SHADOWED_GLOBAL_IDENTIFIER`, `SHADOWED_VARIABLE_BASE_CLASS`). Use `self.name` to reach the member. Inside a function, you cannot declare the same local name twice in nested blocks: unlike C, `var x` inside an `if` when an outer `x` exists is an error ("There is already a variable named "x" declared in this scope.").

### `const`

`const` declares a **constant**: a value fixed when the script is compiled. Its initializer must be a constant expression (literals, other constants, operators, some constructors like `Vector2(1, 2)`, `preload()`, and many built-in functions such as `deg_to_rad` with constant arguments).

```gdscript
# file: lang/constants.gd
extends SceneTree

const MAX_HP: int = 100
const GRAVITY := 980.0                       # inferred float
const START := Vector2(16, 32)
const NAMES: Array[String] = ["Ada", "Alan"]
const LIMITS := {"min": 0, "max": MAX_HP}    # constants can use other constants
const HALF_TURN := deg_to_rad(180.0)         # some built-in functions are allowed
const Inner := preload("res://scope.gd")     # a script used as a type

func _init() -> void:
	print(MAX_HP, " ", GRAVITY, " ", START, " ", NAMES, " ", LIMITS, " ", snappedf(HALF_TURN, 0.0001))
	print(NAMES.is_read_only(), " ", LIMITS.is_read_only())
	NAMES.append("Grace")          # constant arrays and dictionaries are read-only
	print("still running, NAMES = ", NAMES)
	quit()
```

```console
$ cd lang
$ godot --headless --no-header --quit-after 1 --script constants.gd
100 980.0 (16.0, 32.0) ["Ada", "Alan"] { "min": 0, "max": 100 } 3.1416
true true
ERROR: Array is in read-only state.
   at: push_back (core/variant/array.cpp:281)
   GDScript backtrace (most recent call first):
       [0] _init (res://constants.gd:15)
still running, NAMES = ["Ada", "Alan"]
```

Constant arrays and dictionaries are **read-only**. Note *how* the failed `append()` is reported: it is not a `SCRIPT ERROR` that stops the function, but an engine `ERROR` (printed with the C++ location `core/variant/array.cpp`); the call is ignored and the script continues. Many engine-level errors behave like this ([section 28](#28-errors-assertions-and-printing)). Constants are also accessible from outside through the class: `MyClass.MAX_HP`. Constants are also how you give a short name to a preloaded script or scene (`const Bullet := preload("res://bullet.tscn")`).

Naming: constants are `CONSTANT_CASE`, variables `snake_case` ([section 32](#32-style-guide)).

### Variables that are set later: `@onready`

In node scripts, a member initializer runs when the object is *created*, before the node is in the scene tree, so `get_node()` does not work yet. `@onready var label: Label = $Label` delays the initializer until just before `_ready()`. It is covered with the other annotations in [section 25](#25-annotations).

---

## 7. Built-in types and `Variant`

### `Variant`

Every value in GDScript is stored in a `Variant`: a small structure that holds a type tag and the value (or a pointer to it). Small values (`bool`, `int`, `float`, `Vector2`, `Vector3`, `Color`, `Rect2`, ...) live inside the `Variant` itself; bigger ones (`Transform3D`, `Basis`, `AABB`, `Projection`) are allocated separately; strings, arrays and dictionaries are reference-counted buffers.

`typeof(value)` returns the type as an `int` from the `Variant.Type` enum (`TYPE_INT`, `TYPE_STRING`, ...), and `type_string(type)` gives its name. The script below lists every built-in type with a sample value:

```gdscript
# file: lang/variant_types.gd
extends SceneTree

func _init() -> void:
	var samples: Array = [
		null, true, 42, 3.5, "text",
		Vector2(1, 2), Vector2i(1, 2), Rect2(0, 0, 4, 3), Rect2i(0, 0, 4, 3),
		Vector3(1, 2, 3), Vector3i(1, 2, 3), Transform2D.IDENTITY, Vector4(1, 2, 3, 4), Vector4i(1, 2, 3, 4),
		Plane(Vector3.UP, 0), Quaternion.IDENTITY, AABB(Vector3.ZERO, Vector3.ONE), Basis.IDENTITY,
		Transform3D.IDENTITY, Projection.IDENTITY, Color.RED, &"name", ^"Path/To:prop", RID(),
		self, Callable(self, "quit"), Signal(self, "process_frame"), {}, [],
		PackedByteArray(), PackedInt32Array(), PackedInt64Array(), PackedFloat32Array(),
		PackedFloat64Array(), PackedStringArray(), PackedVector2Array(), PackedVector3Array(),
		PackedColorArray(), PackedVector4Array(),
	]
	for value: Variant in samples:
		var t: int = typeof(value)
		print("%2d  %s" % [t, type_string(t)])
	print("TYPE_MAX = ", TYPE_MAX)
	quit()
```

```console
$ cd lang
$ godot --headless --no-header --script variant_types.gd
 0  Nil
 1  bool
 2  int
 3  float
 4  String
 5  Vector2
 6  Vector2i
 7  Rect2
 8  Rect2i
 9  Vector3
10  Vector3i
11  Transform2D
12  Vector4
13  Vector4i
14  Plane
15  Quaternion
16  AABB
17  Basis
18  Transform3D
19  Projection
20  Color
21  StringName
22  NodePath
23  RID
24  Object
25  Callable
26  Signal
27  Dictionary
28  Array
29  PackedByteArray
30  PackedInt32Array
31  PackedInt64Array
32  PackedFloat32Array
33  PackedFloat64Array
34  PackedStringArray
35  PackedVector2Array
36  PackedVector3Array
37  PackedColorArray
38  PackedVector4Array
TYPE_MAX = 39
```

All of these are **built-in types** (also called *Variant types* or *value types*, although some of them behave like references, [section 11](#11-value-and-reference-semantics)). `Object` (type 24) stands for every class instance: nodes, resources and your own classes; their actual class is told by `get_class()` or `is`.

| Group | Types | Section |
|---|---|---|
| Basic | `null`, `bool`, `int`, `float` | here |
| Text | `String`, `StringName`, `NodePath` | [8](#8-strings-stringname-and-nodepath) |
| Math | `Vector2`, `Vector2i`, `Vector3`, `Vector3i`, `Vector4`, `Vector4i`, `Rect2`, `Rect2i`, `Transform2D`, `Transform3D`, `Basis`, `Quaternion`, `Plane`, `AABB`, `Projection`, `Color` | [9](#9-math-types-vectors-rectangles-transforms-and-colors) |
| Engine | `RID` (an opaque handle to a server resource), `Object`, `Callable`, `Signal` | [17](#17-lambdas-closures-and-callable), [23](#23-signals) |
| Containers | `Array`, `Dictionary`, 10 packed array types | [10](#10-arrays-dictionaries-and-packed-arrays) |

The variants of `Vector2` with an `i` suffix (`Vector2i`, `Rect2i`, ...) hold `int` components; the others hold `float` components. **Vector and transform components are 32-bit floats** in standard builds (Godot can be compiled with `precision=double` for huge worlds), while a GDScript `float` variable is 64-bit. So `Vector2(0.1, 0).x` is not exactly `0.1`.

### `bool`, `int` and `float`

| Type | Size | Default | Notes |
|---|---|---|---|
| `bool` | | `false` | `true`/`false`; converts from `int` (`bool(0)` is `false`) |
| `int` | 64-bit signed | `0` | wraps on overflow; range `-2^63 .. 2^63-1` |
| `float` | 64-bit IEEE 754 | `0.0` | `INF`, `NAN`; stored as 32-bit inside vectors and packed float32 arrays |

Conversions are done with constructor-like calls:

```gdscript
# file: lang/conversions.gd
extends SceneTree

func _init() -> void:
	print(int(3.9), " ", int(-3.9), " ", int("42"), " ", int("12abc"), " ", int("abc"), " ", int(true))
	print(float(7), " ", float("2.5e2"), " ", "3.5".to_float(), " ", "0x1F".hex_to_int(), " ", "101".bin_to_int())
	print(roundi(2.5), " ", roundi(-2.5), " ", floori(-2.5), " ", ceili(2.1), " ", snappedf(3.14159, 0.01))
	print(str(42) + "!", " ", str(1.0), " ", str(true), " ", String.num(3.14159, 2), " ", String.num_int64(255, 16))
	print(bool(0), " ", bool(-1), " ", bool(0.0))
	print("12".is_valid_int(), " ", "1.5".is_valid_float(), " ", "abc".is_valid_int())
	# Truthiness: values used in "if" are converted to bool.
	for v: Variant in [0, 1, "", "x", [], [0], {}, null, Vector2.ZERO]:
		print(var_to_str(v), " -> ", "truthy" if v else "falsy")
	quit()
```

```console
$ cd lang
$ godot --headless --no-header --script conversions.gd
3 -3 42 12 0 1
7.0 250.0 3.5 31 5
3 -3 -3 3 3.14
42! 1.0 true 3.14 ff
false true false
true true false
0 -> falsy
1 -> truthy
"" -> falsy
"x" -> truthy
[] -> falsy
[0] -> truthy
{} -> falsy
null -> falsy
Vector2(0, 0) -> falsy
```

`int()` of a float truncates toward zero; `roundi()` rounds half away from zero; `floori()`/`ceili()` round down/up and return `int` (`floor()`/`ceil()`/`round()` return `float`). `int("12abc")` reads the leading digits and ignores the rest, and `int("abc")` is `0`; check strings with `is_valid_int()` before converting user input. `bool()` only converts numbers (`bool("")` does not load: "No constructor of "bool" matches the signature "bool(String)""), but every value has a *truthiness* when used in a condition, as the loop shows: empty strings, arrays and dictionaries, zero values and `null` are falsy.

### Utility functions

Global functions available everywhere come from two places: `@GlobalScope` (engine-wide: math, random numbers, `print`, type helpers) and `@GDScript` (language-specific: `preload`, `load`, `range`, `len`, `assert`, `char`, `ord`, `type_exists`, `is_instance_of`, `get_stack`, `print_debug`, `print_stack`, `inst_to_dict`, `dict_to_inst`, `Color8`, `convert`). The most used:

| Category | Functions |
|---|---|
| Math | `abs`, `absf`, `absi`, `sign`, `min`, `max`, `clamp`, `clampf`, `clampi`, `sqrt`, `pow`, `exp`, `log`, `sin`, `cos`, `tan`, `atan2`, `deg_to_rad`, `rad_to_deg`, `floor`, `ceil`, `round`, `snapped`, `wrap`, `wrapf`, `wrapi`, `posmod`, `fposmod`, `fmod`, `is_equal_approx`, `is_zero_approx`, `is_finite`, `is_nan`, `is_inf` |
| Interpolation | `lerp`, `lerpf`, `inverse_lerp`, `remap`, `smoothstep`, `move_toward`, `rotate_toward`, `lerp_angle`, `angle_difference`, `ease`, `cubic_interpolate`, `bezier_interpolate` |
| Random | `randi`, `randf`, `randi_range`, `randf_range`, `randfn`, `randomize`, `seed`, and the `RandomNumberGenerator` class |
| Types | `typeof`, `type_string`, `is_instance_of`, `is_instance_valid`, `is_same`, `str`, `var_to_str`, `str_to_var`, `var_to_bytes`, `bytes_to_var`, `type_convert`, `hash`, `instance_from_id` |
| Output | `print`, `prints`, `printt`, `printraw`, `print_rich`, `printerr`, `push_error`, `push_warning`, `print_verbose` |

The typed variants (`absf`, `clampi`, `lerpf`, `snappedf`, ...) take and return a specific type; the generic ones (`abs`, `clamp`, `lerp`) accept `Variant` and also work on vectors, but return `Variant`, which loses static typing. Prefer the typed ones in typed code.

---

## 8. Strings, `StringName` and `NodePath`

### `String`

A `String` is a sequence of Unicode characters (UTF-32 internally). Strings are **values**: assigning or passing a string gives an independent copy (internally they share the buffer until one of them changes, *copy-on-write*), and no method changes a string in place; every method returns a new string.

```gdscript
# file: lang/strings.gd
extends SceneTree

func _init() -> void:
	var s: String = "Hello, Godot"
	print(s.length(), " ", len(s), " ", s[0], " ", s[-1], " ", s.substr(7), " ", s.substr(0, 5))
	print(s.to_upper(), " | ", s.to_lower(), " | ", s.capitalize(), " | ", "snake_case_name".to_pascal_case())
	print(s.find("o"), " ", s.rfind("o"), " ", s.find("xyz"), " ", s.count("o"), " ", s.contains("Godot"), " ", s.begins_with("He"), " ", s.ends_with("!"))
	print(s.replace("Godot", "world"), " | ", s.split(", "), " | ", ", ".join(["a", "b", "c"]))
	print("  padded  ".strip_edges(), "|", "x".lpad(4, "."), "|", "x".rpad(4, "."), "|", "7".pad_zeros(3), "|", "ab".repeat(3), "|", "abc".reverse())
	print("a,b,,c".split(",", false), " ", "1 2 3".split_floats(" "), " ", "key=value".get_slice("=", 1))
	print("Godot" < "godot", " ", "Godot".nocasecmp_to("godot"), " ", "file10".naturalnocasecmp_to("file9"))
	print("res://data/level_01.tscn".get_file(), " ", "res://data/level_01.tscn".get_extension(), " ", "res://data/level_01.tscn".get_base_dir(), " ", "res://data".path_join("x.png"))
	print("été".to_utf8_buffer(), " ", "été".length(), " ", "%s has %d coins" % ["Ada", 30])
	print("hello world".md5_text(), " ", "café".uri_encode(), " ", "<b>".xml_escape(), " ", "Tab\there".c_escape())
	print(s.is_empty(), " ", "".is_empty(), " ", "42".is_valid_int(), " ", "user_name".is_valid_ascii_identifier())
	var t: String = s
	t += "!"                 # t is a new string; s is unchanged
	print(s, " / ", t)
	quit()
```

```console
$ cd lang
$ godot --headless --no-header --script strings.gd
12 12 H t Godot Hello
HELLO, GODOT | hello, godot | Hello, Godot | SnakeCaseName
4 10 -1 3 true true false
Hello, world | ["Hello", "Godot"] | a, b, c
padded|...x|x...|007|ababab|cba
["a", "b", "c"] [1.0, 2.0, 3.0] value
true 0 1
level_01.tscn tscn res://data res://data/x.png
[195, 169, 116, 195, 169] 3 Ada has 30 coins
5eb63bbbe01eeed093cb22bb8f5acdc3 caf%C3%A9 &lt;b&gt; Tab\there
false true true true
Hello, Godot / Hello, Godot!
```

Notes:

- Indexing (`s[0]`) returns a one-character `String`, not a "char" type; GDScript has no char type. `ord("A")` gives the code point `65`, `char(65)` the string `"A"`. Negative indexes count from the end.
- Comparisons are case-sensitive and compare code points, so `"Godot" < "godot"` (uppercase letters come first). Use `nocasecmp_to()` (returns -1, 0, 1) or `naturalnocasecmp_to()` (which puts `file9` before `file10`).
- `split(",", false)` drops empty pieces (the second argument is `allow_empty`).
- `length()` counts characters, not bytes: `"été"` has 3 characters and 5 UTF-8 bytes.
- Format strings with `%` are covered in [section 31](#31-format-strings).

### `StringName`

A `StringName` is an **interned** string: the engine keeps one copy of each distinct `StringName` in a global table, and a `StringName` value is just a pointer into that table. Comparing two `StringName`s compares two pointers, which is much faster than comparing strings character by character. The engine uses `StringName` for everything that is looked up by name: method names, property names, signal names, animation names, input action names, group names, node names.

You write a `StringName` literal as `&"name"`. In most places you do not need to: `String` and `StringName` convert to each other automatically, and `"name" == &"name"` is `true`. Use `&"..."` in hot code that passes names to engine methods every frame (`Input.is_action_pressed(&"jump")`), because it avoids creating a `StringName` from a `String` on each call, and when you store names in typed variables or dictionaries.

```gdscript
# file: lang/stringname.gd
extends SceneTree

func _init() -> void:
	var a: StringName = &"jump"
	var b: StringName = StringName("ju" + "mp")    # built at run time, same interned entry
	var s: String = "jump"
	print(a == b, " ", a == s, " ", typeof(a) == typeof(s), " ", type_string(typeof(String(a))))
	var d: Dictionary = {&"jump": 1}
	print(d.has("jump"), " ", d.has(&"jump"))
	print(a.length(), " ", a.to_upper(), " ", type_string(typeof(a.to_upper())))   # String methods return String
	quit()
```

```console
$ cd lang
$ godot --headless --no-header --script stringname.gd
true true false String
true true
4 JUMP String
```

`StringName` has (almost) all the methods of `String`, but they return `String`. Do not use `StringName` for text you build or change often (that fills the global table).

### `NodePath`

A `NodePath` is a pre-parsed path to a node, optionally followed by a property path after a colon: `^"Player/Sprite2D:modulate:a"`. The engine parses it once into a list of names, so repeated lookups are cheaper than with a plain string. `$Player/Sprite2D` and `get_node("Player/Sprite2D")` use node paths; `^"..."` is the literal syntax.

```gdscript
# file: lang/nodepath.gd
extends SceneTree

func _init() -> void:
	var p: NodePath = ^"../Player/Sprite2D:modulate:a"
	print(p.get_name_count(), " ", p.get_name(0), " ", p.get_name(2), " ", p.get_subname_count(), " ", p.get_subname(0), " ", p.get_concatenated_subnames())
	print(p.is_absolute(), " ", ^"/root/Main".is_absolute(), " ", p.get_as_property_path())
	var hud: NodePath = NodePath("UI/HUD")
	print(hud, " ", hud == ^"UI/HUD", " ", hud.is_empty())
	quit()
```

```console
$ cd lang
$ godot --headless --no-header --script nodepath.gd
3 .. Sprite2D 2 modulate modulate:a
false true :../Player/Sprite2D:modulate:a
UI/HUD true false
```

How node paths are resolved in the scene tree, `%UniqueName` and `get_node_or_null()` are in [guide 02](02-nodes-scenes-and-scene-tree.md).

---

## 9. Math types: vectors, rectangles, transforms and colors

These types are **values**: assigning them copies them. They are covered in depth in the 2D and 3D guides ([guide 05](05-2d.md), [guide 07](07-3d-and-rendering.md)); here is what you need to use them in GDScript.

```gdscript
# file: lang/math_types.gd
extends SceneTree

func _init() -> void:
	# Vector2 / Vector3: float components; Vector2i / Vector3i: int components.
	var v := Vector2(3, 4)
	print(v.x, " ", v.length(), " ", v.normalized(), " ", v.dot(Vector2(1, 0)), " ", v.angle(), " ", v * 2, " ", -v)
	print(v.distance_to(Vector2.ZERO), " ", v.lerp(Vector2(13, 4), 0.5), " ", v.rotated(PI / 2).snappedf(0.001), " ", v.abs(), " ", v.floor())
	print(Vector2.RIGHT, " ", Vector2.UP, " ", Vector3.UP, " ", Vector3.FORWARD, " ", Vector2i(Vector2(2.7, -2.7)))
	var w := Vector3(1, 0, 0).cross(Vector3(0, 1, 0))
	print(w, " ", Vector3(1, 2, 3)[1], " ", Vector3(1, 5, 3).max_axis_index())
	# Swizzling (reading several components in a new order) is not supported; use the constructor.
	print(Vector3(v.x, v.y, 0.0))

	# Rect2: position + size
	var r := Rect2(10, 10, 100, 50)
	print(r.end, " ", r.has_point(Vector2(50, 30)), " ", r.get_center(), " ", r.grow(5), " ", r.intersects(Rect2(100, 0, 20, 20)))

	# Transform2D: rotation, scale, skew, translation as a 2x3 matrix
	var t := Transform2D(PI / 2, Vector2(100, 0))   # rotate 90 degrees, then move
	print((t * Vector2(10, 0)).snappedf(0.001), " ", t.get_rotation(), " ", t.origin, " ", (t.affine_inverse() * (t * Vector2(1, 2))).snappedf(0.001))

	# Basis (3x3 rotation/scale), Quaternion (rotation), Transform3D (basis + origin)
	var q := Quaternion(Vector3.UP, PI / 2)
	print((q * Vector3.RIGHT).snappedf(0.001), " ", Basis(q).get_euler().snappedf(0.001), " ", Transform3D(Basis(q), Vector3(0, 1, 0)) * Vector3.ZERO)

	# Color: float RGBA in 0..1
	var c := Color(1, 0.5, 0)              # alpha defaults to 1
	print(c, " ", c.to_html(), " ", Color("#ff8000"), " ", Color.html("#4080ff80").a8, " ", Color.CORNFLOWER_BLUE.to_html(false), " ", c.lerp(Color.BLACK, 0.5), " ", Color8(255, 128, 0))
	quit()
```

```console
$ cd lang
$ godot --headless --no-header --script math_types.gd
3.0 5.0 (0.6, 0.8) 3.0 0.92729520797729 (6.0, 8.0) (-3.0, -4.0)
5.0 (8.0, 4.0) (-4.0, 3.0) (3.0, 4.0) (3.0, 4.0)
(1.0, 0.0) (0.0, -1.0) (0.0, 1.0, 0.0) (0.0, 0.0, -1.0) (2, -2)
(0.0, 0.0, 1.0) 2.0 1
(3.0, 4.0, 0.0)
(110.0, 60.0) true (60.0, 35.0) [P: (5.0, 5.0), S: (110.0, 60.0)] true
(100.0, 10.0) 1.57079637050629 (100.0, 0.0) (1.0, 2.0)
(0.0, 0.0, -1.0) (0.0, 1.571, 0.0) (0.0, 1.0, 0.0)
(1.0, 0.5, 0.0, 1.0) ff8000ff (1.0, 0.502, 0.0, 1.0) 128 6495ed (0.5, 0.25, 0.0, 1.0) (1.0, 0.502, 0.0, 1.0)
```

Some things that surprise newcomers:

- `Vector2.UP` is `(0, -1)`: in 2D, **y grows downward** (screen coordinates). In 3D, y grows upward and `Vector3.FORWARD` is `(0, 0, -1)`.
- Angles are in **radians** everywhere in the API. Use `deg_to_rad()`/`rad_to_deg()`, or the `rotation_degrees` properties of nodes.
- Transforms are applied with `*`: `transform * vector` transforms a point, `a * b` combines transforms (first `b`, then `a`).
- Vectors are values, so `position.x = 5` on a node works (the engine reads the property, changes the copy and writes it back), but `get_position().x = 5` changes a temporary copy and has no effect.
- `print()` of vectors and colors shows rounded values (`(3.0, 4.0)`); 32-bit components make `snappedf()` useful when you want stable output.

---

## 10. Arrays, dictionaries and packed arrays

### `Array`

An `Array` is an ordered, growable list of `Variant`s; it can mix types. Arrays are **reference types** ([section 11](#11-value-and-reference-semantics)). Indexes start at 0, negative indexes count from the end, and an index out of range is a runtime error.

```gdscript
# file: lang/arrays.gd
extends SceneTree

func _init() -> void:
	var a: Array = [3, 1, 2]
	a.append(5)                 # same as push_back
	a.push_front(0)
	a.insert(2, 9)
	print(a, " size=", a.size(), " first=", a[0], " last=", a[-1], " ", a.front(), " ", a.back())
	a.erase(9)                  # removes the first occurrence of a value
	a.remove_at(0)              # removes by index
	print(a, " ", a.pop_back(), " ", a.pop_front(), " ", a)
	var b: Array = [5, 3, 8, 1]
	b.sort()
	print(b, " ", b.has(3), " ", 3 in b, " ", b.find(8), " ", b.find(42), " ", b.count(5), " ", b.bsearch(5))
	b.reverse()
	print(b, " ", b.slice(1, 3), " ", b.min(), " ", b.max(), " ", b.pick_random() in b)
	# Functional methods take Callables (lambdas, section 17)
	var nums: Array = [1, 2, 3, 4, 5, 6]
	print(nums.filter(func(n: int) -> bool: return n % 2 == 0))
	print(nums.map(func(n: int) -> int: return n * n))
	print(nums.reduce(func(acc: int, n: int) -> int: return acc + n, 0))
	print(nums.any(func(n: int) -> bool: return n > 5), " ", nums.all(func(n: int) -> bool: return n > 0))
	print(nums.find_custom(func(n: int) -> bool: return n > 3))
	var words: Array = ["pear", "fig", "banana"]
	words.sort_custom(func(x: String, y: String) -> bool: return x.length() < y.length())
	print(words)
	var grid: Array = []
	grid.resize(3)
	grid.fill(0)
	print(grid, " ", [1, 2] + [3], " ", [0].duplicate(), " ", range(5), " ", range(2, 10, 3))
	print(a.is_empty(), " ", [].is_empty())
	quit()
```

```console
$ cd lang
$ godot --headless --no-header --script arrays.gd
[0, 3, 9, 1, 2, 5] size=6 first=0 last=5 0 5
[1, 2] 5 3 [1, 2]
[1, 3, 5, 8] true true 3 -1 1 2
[8, 5, 3, 1] [5, 3] 1 8 true
[2, 4, 6]
[1, 4, 9, 16, 25, 36]
21
true true
3
["fig", "pear", "banana"]
[0, 0, 0] [1, 2, 3] [0] [0, 1, 2, 3, 4] [2, 5, 8]
false true
```

There are no list comprehensions; use `map()`/`filter()` or a `for` loop. `sort()` sorts in place with the natural order of the values; `sort_custom(f)` uses `f(a, b)` that returns `true` when `a` must come before `b` (a "less than" function, not a -1/0/1 comparator). Neither sort is guaranteed to be stable.

### `Dictionary`

A `Dictionary` maps keys to values. Keys can be of any type (objects are compared by identity), and a dictionary **keeps insertion order** when you iterate. Dictionaries are reference types.

```gdscript
# file: lang/dictionaries.gd
extends SceneTree

func _init() -> void:
	var d: Dictionary = {"name": "Ada", "level": 3}
	d["hp"] = 30                     # add or replace
	d.level += 1                     # dot syntax works for String/StringName keys
	print(d, " ", d.size(), " ", d["name"], " ", d.name)
	print(d.get("mana"), " ", d.get("mana", 0), " ", d.has("hp"), " ", "hp" in d, " ", d.has_all(["name", "hp"]))
	print(d.keys(), " ", d.values(), " ", d.find_key(30))
	d.erase("hp")
	print(d.get_or_add("xp", 0), " ", d)
	d.merge({"level": 99, "gold": 5})              # keeps existing keys unless overwrite = true
	print(d)
	d.merge({"level": 99}, true)
	print(d, " ", d.merged({"new": 1}))           # merged() returns a new dictionary
	for key: Variant in d:                          # iterating a dictionary gives keys
		print("  ", key, " = ", d[key])
	var counts: Dictionary = {}
	for word: String in "a b a c b a".split(" "):
		counts[word] = counts.get(word, 0) + 1
	print(counts)
	print({"b": 1, "a": 2} == {"a": 2, "b": 1}, " ", {Vector2i(1, 2): "tile"}[Vector2i(1, 2)])
	var sorted_dict: Dictionary = {"b": 1, "c": 2, "a": 3}
	sorted_dict.sort()                               # sorts keys in place
	print(sorted_dict)
	print(d["missing"])                              # runtime error: use get() for optional keys
```

```console
$ cd lang
$ godot --headless --no-header --quit-after 1 --script dictionaries.gd
{ "name": "Ada", "level": 4, "hp": 30 } 3 Ada Ada
<null> 0 true true true
["name", "level", "hp"] ["Ada", 4, 30] hp
0 { "name": "Ada", "level": 4, "xp": 0 }
{ "name": "Ada", "level": 4, "xp": 0, "gold": 5 }
{ "name": "Ada", "level": 99, "xp": 0, "gold": 5 } { "name": "Ada", "level": 99, "xp": 0, "gold": 5, "new": 1 }
  name = Ada
  level = 99
  xp = 0
  gold = 5
{ "a": 3, "b": 2, "c": 1 }
true tile
{ "a": 3, "b": 1, "c": 2 }
SCRIPT ERROR: Invalid access to property or key 'missing' on a base object of type 'Dictionary'.
          at: _init (res://dictionaries.gd:27)
          GDScript backtrace (most recent call first):
              [0] _init (res://dictionaries.gd:27)
```

`d["missing"]` is a runtime error; `d.get("missing")` returns `null` (or the default you pass). `==` compares content, not order. Keys are compared by value, so `Vector2i` keys work well for grids. `int` `1` and `float` `1.0` are *different* keys.

### Packed arrays

Packed arrays store elements of one type contiguously, without a `Variant` per element: `PackedByteArray`, `PackedInt32Array`, `PackedInt64Array`, `PackedFloat32Array`, `PackedFloat64Array`, `PackedStringArray`, `PackedVector2Array`, `PackedVector3Array`, `PackedVector4Array` (4.3+), `PackedColorArray`. They use much less memory than an `Array` of the same values and are what the engine's mesh, image, file and network APIs take and return.

```gdscript
# file: lang/packed.gd
extends SceneTree

func _init() -> void:
	var bytes := PackedByteArray([72, 105])
	bytes.append(33)
	print(bytes, " ", bytes.get_string_from_utf8(), " ", bytes.hex_encode(), " ", Marshalls.raw_to_base64(bytes))
	var floats := PackedFloat32Array([0.1, 0.5])
	print(floats, " ", floats[0] == 0.1, " ", is_equal_approx(floats[0], 0.1))   # stored as 32-bit floats
	var pts := PackedVector2Array([Vector2(0, 0), Vector2(1, 0)])
	pts.push_back(Vector2(1, 1))
	print(pts.size(), " ", pts, " ", Array(pts).size())
	var names: PackedStringArray = "a,b,c".split(",")    # split() returns a PackedStringArray
	print(names, " ", type_string(typeof(names)), " ", names.has("b"))
	var buf := PackedByteArray()
	buf.resize(8)
	buf.encode_u32(0, 0xDEADBEEF)
	buf.encode_float(4, 1.5)
	print(buf.hex_encode(), " ", "%X" % buf.decode_u32(0), " ", buf.decode_float(4))
	quit()
```

```console
$ cd lang
$ godot --headless --no-header --script packed.gd
[72, 105, 33] Hi! 486921 SGkh
[0.10000000149012, 0.5] false true
3 [(0.0, 0.0), (1.0, 0.0), (1.0, 1.0)] 3
["a", "b", "c"] PackedStringArray true
efbeadde0000c03f DEADBEEF 1.5
```

Inside GDScript, packed arrays are shared like `Array`, but engine properties of a packed type return a **copy**, so `line.points.append(p)` silently changes nothing ([next section](#11-value-and-reference-semantics)).

---

## 11. Value and reference semantics

This is the single most important thing to understand about GDScript data. Assigning a value or passing it to a function does one of two things:

| Kind | Types | Assignment / argument passing |
|---|---|---|
| **Value** | `null`, `bool`, `int`, `float`, `String`, `StringName`, `NodePath`, all vector, rect, transform and color types, `RID`, `Callable`, `Signal` | a copy (cheap: big values share memory until one copy is changed) |
| **Reference** | `Array`, `Dictionary`, `Object` (and every class: nodes, resources, your classes) | both names point to the **same** data |
| **Reference in GDScript, copied by the engine** | packed arrays | shared between GDScript variables, but **copied** when stored into or read from an engine property or passed through an engine method |

```gdscript
# file: lang/semantics.gd
extends SceneTree

func add_item(list: Array) -> void:
	list.append("added inside")          # changes the caller's array

func replace_list(list: Array) -> void:
	list = ["new array"]                 # only rebinds the local name; the caller sees nothing

func bump(v: Vector2) -> void:
	v.x += 100                           # a copy: the caller's vector is unchanged

func grow(p: PackedInt32Array) -> void:
	p.append(99)                         # packed arrays are shared between GDScript variables...

func _init() -> void:
	var a: Array = [1, 2]
	var b: Array = a                     # same array
	b.append(3)
	print("a = ", a, "  same object: ", is_same(a, b))

	var items: Array = []
	add_item(items)
	replace_list(items)
	print("items = ", items)

	var pos := Vector2(1, 1)
	bump(pos)
	print("pos = ", pos)

	var packed := PackedInt32Array([1])
	grow(packed)
	print("packed = ", packed)
	var line := Line2D.new()             # ...but an engine property returns a copy
	line.points = PackedVector2Array([Vector2.ZERO])
	line.points.append(Vector2.ONE)      # appends to a temporary copy: lost
	print("line points = ", line.points.size())
	var pts: PackedVector2Array = line.points
	pts.append(Vector2.ONE)
	line.points = pts                    # read, change, write back
	print("line points = ", line.points.size())
	line.free()

	# Copies of arrays and dictionaries
	var nested: Array = [1, [2, 3], {"k": [4]}]
	var shallow: Array = nested.duplicate()        # new outer array, same inner ones
	var deep: Array = nested.duplicate(true)       # copies nested arrays/dicts too
	shallow[1].append("via shallow")
	deep[2]["k"].append("via deep")
	print("nested  = ", nested)
	print("deep    = ", deep)

	# Equality compares content; is_same() compares identity
	print([1, 2] == [1, 2], " ", is_same([1, 2], [1, 2]), " ", {"a": 1} == {"a": 1})
	quit()
```

```console
$ cd lang
$ godot --headless --no-header --script semantics.gd
a = [1, 2, 3]  same object: true
items = ["added inside"]
pos = (1.0, 1.0)
packed = [1, 99]
line points = 1
line points = 2
nested  = [1, [2, 3, "via shallow"], { "k": [4] }]
deep    = [1, [2, 3], { "k": [4, "via deep"] }]
true false true
```

What the output shows:

- `b = a` does not copy the array; `append()` through `b` is visible through `a`.
- A function can change the *contents* of an array it receives, but assigning a new array to the parameter (`list = [...]`) only changes the local name.
- `Vector2` is a value: the function changed its own copy.
- Packed arrays are **shared between GDScript variables and arguments** (the `grow()` call changed the caller's array). This surprises people, because the documentation often describes packed arrays as "values". The copy happens at the engine boundary: `Line2D.points` is stored in C++ as a plain vector, so reading the property gives a new packed array, and `line.points.append(...)` changes that temporary. Read the property into a variable, change it, and assign it back. The analyzer warns about this case when it can see the types (`CONFUSABLE_TEMPORARY_MODIFICATION`, [section 29](#29-warnings)). The same applies to `Polygon2D.polygon`, `Curve2D` points, `Image.get_data()`, mesh arrays and so on. An `Array` property (`node.get_meta(...)` holding an `Array`, or an `Array` member of your own script) does not have this problem: it returns the shared array itself.

### `duplicate()`, `duplicate(true)` and `duplicate_deep()`

- `duplicate()` (or `duplicate(false)`): a **shallow** copy; nested arrays, dictionaries and objects are shared.
- `duplicate(true)`: a **deep** copy of nested arrays and dictionaries. Objects inside are still shared, including `Resource`s.
- `duplicate_deep(deep_subresources_mode)` (new in Godot 4.5, on `Array`, `Dictionary` and `Resource`): a deep copy that can also duplicate the **resources** found inside. The argument is a `Resource.DeepDuplicateMode`: `DEEP_DUPLICATE_NONE` (0, like `duplicate(true)`), `DEEP_DUPLICATE_INTERNAL` (1, the default: duplicate resources that are embedded in a scene or another resource, not those saved in their own files), `DEEP_DUPLICATE_ALL` (2).

```gdscript
# file: lang/duplicate_deep.gd
extends SceneTree

func _init() -> void:
	var gradient := Gradient.new()                 # a Resource that is not saved to a file
	var data: Array = [[1], gradient]
	var copy1: Array = data.duplicate(true)
	var copy2: Array = data.duplicate_deep()                                 # mode INTERNAL
	var copy3: Array = data.duplicate_deep(Resource.DEEP_DUPLICATE_NONE)
	print("duplicate(true) shares the resource:    ", copy1[1] == gradient)
	print("duplicate_deep() copies it:              ", copy2[1] != gradient)
	print("duplicate_deep(NONE) shares it:          ", copy3[1] == gradient)
	print("nested arrays copied in all three:       ", not is_same(copy1[0], data[0]) and not is_same(copy2[0], data[0]))
	quit()
```

```console
$ cd lang
$ godot --headless --no-header --script duplicate_deep.gd
duplicate(true) shares the resource:    true
duplicate_deep() copies it:              true
duplicate_deep(NONE) shares it:          true
nested arrays copied in all three:       true
```

### Read-only collections

`make_read_only()` turns an `Array` or `Dictionary` into a read-only one (constants are read-only automatically). Writing to it is a runtime error; `duplicate()` gives a writable copy. Use this to return internal data from a class without letting callers change it.

### Default arguments and member initializers are evaluated each time

Unlike Python, a default argument such as `func f(list: Array = [])` creates a **new** array on every call, and `var items: Array = []` creates a new array for every instance. The classic Python "mutable default argument" bug does not exist in GDScript. But a *constant* (`const EMPTY := []`) is a single shared, read-only array.

---

## 12. Static typing

GDScript is dynamically typed by default: an untyped variable can hold any value, and every operation checks the types at run time. **Static typing** is optional: you add type hints, and the analyzer checks them when the script loads. Godot's recommendation, followed in this series, is to type everything. Typed code:

- catches mistakes when the script is loaded (or as you type in the editor) instead of when the line runs, possibly in a rare branch, weeks later;
- gives better autocompletion, because the editor knows the type of every expression;
- runs faster, because the compiler emits type-specialized instructions ([section 34](#34-performance));
- documents the code.

### Where types go

```gdscript
# file: lang/where_types.gd
extends Node

signal died(cause: String)                 # signal parameters (documentation; see section 23)

const SPEED: float = 300.0                 # constant
var health: int = 100                      # variable
var direction := Vector2.RIGHT             # inferred from the initializer
var enemies: Array[Node2D] = []            # typed array (section 13)
var scores: Dictionary[String, int] = {}   # typed dictionary (4.4+)
var on_hit: Callable = func(damage: int) -> void: health -= damage   # lambda parameters and return

func heal(amount: int, overflow := false) -> int:   # parameters (one inferred) and return type
	var result: int = health + amount
	return result if overflow else mini(result, 100)

func reset() -> void:                      # returns nothing
	for i: int in 10:                      # loop variable (4.2+)
		health = i
```

```console
$ cd lang
$ godot --headless --no-header --check-only --script where_types.gd
```

`--check-only` printed nothing: the script is valid.

A type can be:

- a built-in type: `int`, `float`, `bool`, `String`, `Vector2`, `Array`, `Dictionary`, `Callable`, ...;
- an engine class: `Node`, `Node2D`, `Sprite2D`, `Resource`, `Texture2D`, ...;
- a global class declared with `class_name` ([section 18](#18-classes-and-inheritance));
- an inner class (`class Item:` inside the script, or `OtherClass.Item`);
- a constant holding a preloaded script (`const Enemy := preload("res://enemy.gd")`);
- an enum (`var state: State`, [section 22](#22-enums));
- `Variant`, meaning "any type" (the same as no type, but explicit).

### Inference with `:=`

`var x := expr` gives `x` the type of `expr`, fixed from then on. Inference only works when the analyzer knows the type of `expr`: if `expr` is untyped (a `Variant`), `:=` is a compile error by default ("Cannot infer the type of "x" variable because the value doesn't have a set type."; the `INFERENCE_ON_VARIANT` warning is an error by default). Some cases where the type is not known:

- the result of `Dictionary`/`Array` subscripts on untyped collections (`d["key"]`);
- calls of methods that return `Variant` (`get()`, `call()`, `Callable.call()`, generic `clamp()`, `lerp()`, `max()`);
- `get_node()`/`$Path` return `Node`, which *is* known, but is rarely the type you want: write `@onready var label: Label = $Label` (or `$Label as Label`).

```gdscript
# file: lang/inference.gd
extends SceneTree

func _init() -> void:
	var a := 10                  # int
	var b := 10.0                # float
	var c := "text"              # String
	var d := [1, 2]              # Array (untyped array!)
	var e := {"k": 1}            # Dictionary (untyped)
	var f := Vector2(1, 2) * 2   # Vector2
	var g := clampi(15, 0, 10)   # int: the typed clamp
	var h: float = clamp(1.5, 0.0, 1.0)  # generic clamp returns Variant: give the type explicitly
	for v: Variant in [a, b, c, d, e, f, g, h]:
		prints(type_string(typeof(v)), v)
	a = 3.9                      # assigning a float to an int variable: converted (and a NARROWING_CONVERSION warning)
	print(a)
	quit()
```

```console
$ cd lang
$ godot --headless --no-header --script inference.gd
int 10
float 10.0
String text
Array [1, 2]
Dictionary { "k": 1 }
Vector2 (2.0, 4.0)
int 10
float 1.0
3
```

`d := [1, 2]` infers plain `Array`, not `Array[int]`: write `var d: Array[int] = [1, 2]` for a typed array.

Implicit conversions between types are rare in GDScript. The ones that happen: `int` → `float` (always), `float` → `int` (truncated, with a `NARROWING_CONVERSION` warning), `String` ↔ `StringName`, `String` → `NodePath`, and `int` → enum (with a warning). Everything else is an error:

```gdscript
# file: lang/type_errors.gd
extends SceneTree

func needs_int(n: int) -> int:
	return n * 2

func _init() -> void:
	var name: String = "Ada"
	name = 42                          # compile error
	var count: int = needs_int("5")    # compile error
	var node: Node2D = Node.new()      # compile error: Node is not a Node2D
	print(name.lenght())               # compile error: typo in a method of a known type
	quit()
```

```console
$ cd lang
$ godot --headless --no-header --check-only --script type_errors.gd
SCRIPT ERROR: Parse Error: Cannot assign a value of type "int" as "String".
          at: GDScript::reload (res://type_errors.gd:9)
SCRIPT ERROR: Parse Error: Value of type "int" cannot be assigned to a variable of type "String".
          at: GDScript::reload (res://type_errors.gd:9)
SCRIPT ERROR: Parse Error: Cannot pass a value of type "String" as "int".
          at: GDScript::reload (res://type_errors.gd:10)
SCRIPT ERROR: Parse Error: Invalid argument for "needs_int()" function: argument 1 should be "int" but is "String".
          at: GDScript::reload (res://type_errors.gd:10)
SCRIPT ERROR: Parse Error: Cannot find member "lenght" in base "String".
          at: GDScript::reload (res://type_errors.gd:12)
SCRIPT ERROR: Parse Error: Function "lenght()" not found in base String.
          at: GDScript::reload (res://type_errors.gd:12)
ERROR: Failed to load script "res://type_errors.gd" with error "Parse error".
   at: load (modules/gdscript/gdscript_resource_format.cpp:50)
```

All four mistakes are reported at once, before a single line runs (most of them twice, by two different checks of the analyzer, with slightly different wording). The untyped version of this script would load fine and fail on the first bad line at run time (and only that one).

### `Variant`, and typed vs untyped values at run time

`var x: Variant` and `var x` are the same: any value. A typed variable also checks at **run time** when the analyzer cannot prove the type, for example when the value comes from an untyped source:

```gdscript
# file: lang/runtime_check.gd
extends SceneTree

func _init() -> void:
	var anything: Variant = "not a number"
	var n: int = 0
	print("before")
	n = anything            # allowed at compile time (Variant may hold an int), checked at run time
	print("after")
```

```console
$ cd lang
$ godot --headless --no-header --quit-after 1 --script runtime_check.gd
before
SCRIPT ERROR: Trying to assign value of type 'String' to a variable of type 'int'.
          at: _init (res://runtime_check.gd:8)
          GDScript backtrace (most recent call first):
              [0] _init (res://runtime_check.gd:8)
```

### Casting with `as`, testing with `is`

`value as Type`:

- For **objects**, it is a *checked cast*: it returns the same object typed as `Type`, or `null` if the object is not a `Type`. It never fails with an error by itself; the error comes later when you use the `null`.
- For **built-in types**, it converts when a conversion exists (`int`, `float`, `bool` between each other; `String` ↔ `StringName`; `Array` → typed array). When the analyzer knows both types and no conversion exists, the script does not load (`"5" as int`). When the value is a `Variant`, the conversion happens at run time and is more permissive: a `Variant` holding `"12"` converts to `12`. A `Variant` holding something that cannot be converted at all (an array) is a **runtime error** ("Invalid cast: could not convert value to 'int'.").

`value is Type` returns `true` if the value is of that type (or a subclass). After an `is` check, GDScript does **not** narrow the type of the variable (unlike TypeScript, Kotlin or C# pattern matching): you still need `as` to get a typed reference.

```gdscript
# file: lang/casting.gd
extends SceneTree

func describe(thing: Object) -> String:
	if thing is Node2D:
		var n2d := thing as Node2D        # "is" does not narrow; cast explicitly
		return "Node2D at %s" % n2d.position
	elif thing is Node:
		return "a Node named " + (thing as Node).name
	return "an Object of class " + thing.get_class()

func _init() -> void:
	var sprite := Sprite2D.new()
	sprite.position = Vector2(5, 5)
	var plain := Node.new()
	plain.name = "Plain"
	var obj := RefCounted.new()
	for o: Object in [sprite, plain, obj]:
		print(describe(o))
	print(plain as Node2D)                     # failed object cast: null
	var unknown: Variant = sprite
	var five: Variant = 5
	print(unknown is Sprite2D, " ", unknown is Node, " ", unknown is not Control, " ", five is int, " ", five is float)
	print(is_instance_of(sprite, Node2D), " ", is_instance_of(5, TYPE_INT), " ", is_instance_of([], TYPE_ARRAY))
	var cls: Variant = Sprite2D                # a class stored in a variable
	print(is_instance_of(sprite, cls), " ", type_exists(&"Sprite2D"), " ", ClassDB.is_parent_class(&"Sprite2D", &"Node2D"))
	print(5.9 as int, " ", 1 as bool, " ", &"x" as String)
	var text: Variant = "12"
	var list: Variant = [1]
	sprite.free()
	plain.free()
	print(text as int)                         # converted at run time
	print(list as int)                         # runtime error: invalid cast
```

```console
$ cd lang
$ godot --headless --no-header --quit-after 1 --script casting.gd
Node2D at (5.0, 5.0)
a Node named Plain
an Object of class RefCounted
<null>
true true true true false
true true true
true true true
5 true x
12
SCRIPT ERROR: Invalid cast: could not convert value to 'int'.
          at: _init (res://casting.gd:33)
          GDScript backtrace (most recent call first):
              [0] _init (res://casting.gd:33)
```

The `Variant` variables `unknown` and `five` are there on purpose: when the analyzer *knows* the type, an impossible test is a compile error. `sprite is not Control` with `sprite` typed `Sprite2D` fails to load with "Expression is of type "Sprite2D" so it can't be of type "Control"", and `5 is float` with "Expression is of type "int" so it can't be of type "float"".

`is_instance_of(value, type)` is the function form of `is`. It is useful when the type is in a variable (`is` needs a literal type name), and it also accepts a `Variant.Type` constant (`TYPE_INT`) for built-in types.

### Safe and unsafe lines

In the script editor, the line numbers of **type-safe** lines are drawn in a different color (green by default) and unsafe lines in the normal color. A line is *unsafe* when the analyzer cannot verify it, typically because it accesses a member of a `Variant`, or of a value whose class it does not know. Example: `get_parent().jump()` is unsafe (the analyzer only knows `get_parent()` returns `Node`, which has no `jump()`): the call is resolved at run time. Cast to the right class to make it safe: `(get_parent() as Player).jump()`.

The colors can be changed in **Editor > Editor Settings > Text Editor > Theme > Highlighting** (*Safe Line Number Color*). The warnings `UNSAFE_PROPERTY_ACCESS`, `UNSAFE_METHOD_ACCESS`, `UNSAFE_CAST`, `UNSAFE_CALL_ARGUMENT` and `UNTYPED_DECLARATION` (all off by default) let a team enforce fully typed code ([section 29](#29-warnings)).

### `null` and typed variables

Object-typed variables (`var target: Node2D`) can be `null`; built-in typed variables cannot (`var n: int = null` is an error). There is no "nullable int": use a sentinel value (`-1`), a `Variant`, or a separate `bool`. Calling a method on a `null` object is a runtime error ("Cannot call method 'x' on a null value."), and accessing a **freed** object is another one ("Invalid access to property or key ... on a base object of type 'previously freed'"). Use `is_instance_valid(obj)` to check for both cases with objects that might have been freed ([guide 02](02-nodes-scenes-and-scene-tree.md) covers `queue_free()`).

---

## 13. Typed arrays and typed dictionaries

### Typed arrays: `Array[T]`

`Array[int]`, `Array[String]`, `Array[Node2D]`, `Array[MyClass]` are arrays that only accept elements of one type. The element type is stored in the array itself and checked on every insertion, at run time as well as at compile time. Since Godot 4.0. Element access is typed: `for e in enemies` gives `Node2D` elements without casts.

```gdscript
# file: lang/typed_arrays.gd
extends SceneTree

func total(values: Array[int]) -> int:
	var sum := 0
	for v in values:            # v is an int: no cast needed
		sum += v
	return sum

func _init() -> void:
	var scores: Array[int] = [10, 20, 30]
	print(total(scores), " ", scores.is_typed(), " ", type_string(scores.get_typed_builtin()))
	var names: Array[String] = []
	names.append("Ada")
	names.append(42)                    # runtime error: wrong element type, the call is ignored
	print(names)

	var nodes: Array[Node] = [Node.new(), Node2D.new()]       # Node2D is a Node: fine
	print(nodes.size(), " ", nodes.get_typed_class_name())
	for n in nodes:
		n.free()

	# Converting between untyped and typed arrays
	var untyped: Array = [1, 2, 3]
	var typed: Array[int] = []
	typed.assign(untyped)               # copies and converts each element (fails on wrong types)
	print(typed, " ", typed.is_typed())
	var also_typed: Array[int] = Array(untyped, TYPE_INT, &"", null)   # the explicit constructor
	print(also_typed.is_typed(), " ", untyped as Array[int])
	var mapped: Array = typed.map(func(x: int) -> int: return x * 2)   # map() returns an UNTYPED array
	print(mapped.is_typed())
	var filtered: Array[int] = typed.filter(func(x: int) -> bool: return x > 1)   # filter() keeps the type
	print(filtered, " ", filtered.is_typed())
	quit()
```

```console
$ cd lang
$ godot --headless --no-header --script typed_arrays.gd
60 true int
ERROR: Attempted to push_back a variable of type 'int' into a TypedArray of incompatible type 'String'.
   at: _internal_convert_variant (core/variant/container_type_validate.cpp:45)
   GDScript backtrace (most recent call first):
       [0] _init (res://typed_arrays.gd:15)
ERROR: Parameter "value" is null.
   at: push_back (core/variant/array.cpp:284)
   GDScript backtrace (most recent call first):
       [0] _init (res://typed_arrays.gd:15)
["Ada"]
2 Node
[1, 2, 3] true
true [1, 2, 3]
false
[2, 3] true
```

Rules that cause most typed-array errors:

- An `Array` literal is untyped, but when you assign a literal directly to a typed variable it is converted (`var a: Array[int] = [1, 2]`).
- Assigning an *existing* untyped array variable to a typed one is a runtime error, **even if all its elements have the right type**: "Trying to assign an array of type "Array" to a variable of type "Array[int]"." Use `typed.assign(untyped)` (copies and converts), `untyped as Array[int]`, or the constructor `Array(untyped, TYPE_INT, &"", null)`. (`Array[int](untyped)` is not valid syntax.)
- Adding an element of the wrong type at run time (`names.append(42)` above) is an engine `ERROR`, not a script error: the call is ignored and the function goes on.
- Typed arrays are **invariant**: an `Array[Node2D]` cannot be passed where an `Array[Node]` is expected ("Invalid argument for "f()" function: argument 1 should be "Array[Node]" but is "Array[Node2D]"."), even though every `Node2D` is a `Node`. Declare the parameter with the base type and fill it with that type, or `assign()` into a new array.
- Nested typed collections are not supported: `Array[Array[int]]` fails with "Nested typed collections are not supported.". Use `Array[Array]`, or wrap the inner data in a class.
- `map()` returns an untyped `Array`, because the lambda may return anything. `filter()`, `duplicate()` and `slice()` keep the element type.

### Typed dictionaries: `Dictionary[K, V]` (Godot 4.4+)

Typed dictionaries declare the key and value types. Either may be `Variant` (`Dictionary[String, Variant]`).

```gdscript
# file: lang/typed_dicts.gd
extends SceneTree

func _init() -> void:
	var stock: Dictionary[String, int] = {"apple": 3, "pear": 0}
	stock["fig"] = 7
	for fruit in stock:                     # fruit is typed String
		print(fruit.to_upper(), " ", stock[fruit])
	var by_cell: Dictionary[Vector2i, String] = {Vector2i(0, 0): "start"}
	by_cell[Vector2i(3, 1)] = "goal"
	print(by_cell, " ", by_cell.is_typed_key(), " ", type_string(by_cell.get_typed_value_builtin()))
	var meta: Dictionary[StringName, Variant] = {&"speed": 2.5, &"tags": ["a"]}
	print(meta)
	var bad_value: Variant = "many"
	stock["kiwi"] = bad_value               # runtime error: the value must be an int
	print("not reached")
	quit()
```

```console
$ cd lang
$ godot --headless --no-header --quit-after 1 --script typed_dicts.gd
APPLE 3
PEAR 0
FIG 7
{ (0, 0): "start", (3, 1): "goal" } true String
{ &"speed": 2.5, &"tags": ["a"] }
ERROR: Attempted to set a variable of type 'String' into a TypedDictionary.Value of incompatible type 'int'.
   at: _internal_convert_variant (core/variant/container_type_validate.cpp:45)
   GDScript backtrace (most recent call first):
       [0] _init (res://typed_dicts.gd:15)
ERROR: Parameter "value" is null.
   at: set (core/variant/dictionary.cpp:214)
   GDScript backtrace (most recent call first):
       [0] _init (res://typed_dicts.gd:15)
SCRIPT ERROR: Invalid assignment of property or key 'kiwi' with value of type 'String' on a base object of type 'Dictionary[String, int]'.
          at: _init (res://typed_dicts.gd:15)
          GDScript backtrace (most recent call first):
              [0] _init (res://typed_dicts.gd:15)
```

The wrong value type produced two engine `ERROR`s *and* a `SCRIPT ERROR` that stopped the function. (Compare with the typed array above, where a wrong `append()` was only an engine error and the function went on: assignment through `[]` is a script operation, `append()` is a method call.) With literal values the analyzer refuses bad assignments at load time ("Cannot assign a value of type "String" as "int"", "Invalid index type "int" for a base of type "Dictionary[String, int]""); with `Variant` values the check moves to run time.

Typed dictionaries also show proper key and value editors in the inspector when exported ([section 26](#26-exports-in-depth)).

---

## 14. Control flow

### `if`, `elif`, `else`

```gdscript
if hp <= 0:
	die()
elif hp < 20:
	warn()
else:
	pass
```

Conditions use truthiness ([section 7](#7-built-in-types-and-variant)). There is no `switch`: use `match` ([section 15](#15-match)). The ternary form is `a if cond else b`, an expression.

### `while`

```gdscript
var n := 10
while n > 1:
	n = n / 2 if n % 2 == 0 else 3 * n + 1
```

There is no `do ... while` and no `while ... else`.

### `for`

`for` iterates over anything iterable:

```gdscript
# file: lang/loops.gd
extends SceneTree

func _init() -> void:
	for i in 3:                         # an int: 0, 1, 2
		printraw(i, " ")
	print()
	for i in range(2, 10, 3):           # range(start, end_exclusive, step)
		printraw(i, " ")
	print()
	for i in range(3, 0, -1):           # counting down
		printraw(i, " ")
	print()
	for x in [10, "b", Vector2.ONE]:    # array elements
		printraw(x, " ")
	print()
	var d: Dictionary = {"a": 1, "b": 2}
	for key in d:                       # dictionary: keys
		printraw(key, "=", d[key], " ")
	print()
	for value in d.values():            # values; d.keys() for an explicit key array
		printraw(value, " ")
	print()
	for ch in "héllo":                  # string: one-character strings
		printraw(ch, "|")
	print()
	for v in Vector2i(1, 4):            # a Vector2i/Vector3i is a range: (start, end) or (start, end, step)
		printraw(v, " ")
	print()
	for f in 2.5:                       # float: 0.0, 1.0, 2.0 (rounded up count)
		printraw(f, " ")
	print()
	for i: int in 3:                    # typed loop variable (4.2+)
		if i == 1:
			continue                    # next iteration
		printraw(i, " ")
	print()
	var found := -1
	for i in 100:
		if i * i > 50:
			found = i
			break                       # leave the loop
	print("first square above 50: ", found)
	# Nested loops: break and continue affect the innermost loop only (no labels)
	for row in 3:
		for col in 3:
			if col > row:
				break
			printraw(row, col, " ")
	print()
	quit()
```

```console
$ cd lang
$ godot --headless --no-header --script loops.gd
0 1 2
2 5 8
3 2 1
10 b (1.0, 1.0)
a=1 b=2
1 2
h|é|l|l|o|
1 2 3
0.0 1.0 2.0
0 2
first square above 50: 8
00 10 11 20 21 22
```

Details:

- Iterating over a `Vector2i(start, end)` or `Vector3i(start, end, step)` (or their float versions) is a compact range; it does not iterate over the components.
- `for i in range(n)` and `for i in n` are the same; the compiler optimizes both (no array is created). `range()` called outside a `for` returns a real `Array`.
- Modifying an array while you iterate over it is not an error, but the loop index does not adjust: removing elements skips some. Iterate over a copy (`for x in arr.duplicate()`) or backwards by index.
- There is no `enumerate()`: use `for i in arr.size()` and `arr[i]`.
- There are no loop labels: to leave nested loops, use a flag, or put the loops in a function and `return`.

### Custom iterators

A class can make itself iterable with three methods: `_iter_init(iter: Array) -> bool`, `_iter_next(iter: Array) -> bool` and `_iter_get(iter: Variant) -> Variant`. The `iter` array holds the iteration state in its first element.

```gdscript
# file: lang/custom_iter.gd
extends SceneTree

class Countdown:
	var start: int
	func _init(from: int) -> void:
		start = from
	func _iter_init(iter: Array) -> bool:
		iter[0] = start
		return iter[0] > 0
	func _iter_next(iter: Array) -> bool:
		iter[0] -= 1
		return iter[0] > 0
	func _iter_get(iter: Variant) -> Variant:
		return iter

func _init() -> void:
	for n in Countdown.new(3):
		print(n)
	quit()
```

```console
$ cd lang
$ godot --headless --no-header --script custom_iter.gd
3
2
1
```

---

## 15. `match`

`match` compares a value against a list of **patterns** and runs the block of the first one that matches. It is GDScript's `switch`, with destructuring of arrays and dictionaries. There is no fall-through: exactly one branch runs (or none).

```gdscript
# file: lang/match_demo.gd
extends SceneTree

func classify(x: Variant) -> String:
	match x:
		0:                                   # constant pattern
			return "zero"
		1, 2, 3:                             # several patterns for one branch
			return "small"
		"hello":
			return "a greeting"
		Vector2.ZERO:                        # constant expressions work too
			return "origin"
		[]:                                  # an empty array
			return "empty array"
		[var a, var b]:                      # exactly two elements, bound to a and b
			return "pair %s, %s" % [a, b]
		[1, _, ..]:                          # starts with 1; "_" = any one element, ".." = any rest
			return "array starting with 1"
		{"type": "enemy", "hp": var hp}:     # dictionary pattern: these keys (others not allowed)
			return "enemy with %d hp" % hp
		{"type": "item", ..}:                # ".." = other keys allowed
			return "an item"
		var n when n is int and n < 0:       # binding pattern + guard
			return "negative int %d" % n
		var other when other is String:
			return "some string: " + other
		_:                                   # wildcard: anything else
			return "something else"

func _init() -> void:
	for v: Variant in [0, 2, "hello", Vector2.ZERO, [], [7, 8], [1, 2, 3], {"type": "enemy", "hp": 5},
			{"type": "enemy", "hp": 5, "boss": true}, {"type": "item", "name": "key"}, -4, "bye", 3.5]:
		print(var_to_str(v).replace("\n", ""), " -> ", classify(v))
	quit()
```

```console
$ cd lang
$ godot --headless --no-header --script match_demo.gd
0 -> zero
2 -> small
"hello" -> a greeting
Vector2(0, 0) -> origin
[] -> empty array
[7, 8] -> pair 7, 8
[1, 2, 3] -> array starting with 1
{"hp": 5,"type": "enemy"} -> enemy with 5 hp
{"boss": true,"hp": 5,"type": "enemy"} -> something else
{"name": "key","type": "item"} -> an item
-4 -> negative int -4
"bye" -> some string: bye
3.5 -> something else
```

The pattern types:

| Pattern | Example | Matches |
|---|---|---|
| constant | `42`, `"text"`, `MyEnum.VALUE`, `Vector2.ZERO`, `null` | equal values (`==`), and **the same type**: `1` does not match `1.0` |
| several | `1, 2, 3` | any of them |
| wildcard | `_` | anything (the "default" branch) |
| binding | `var name` | anything, bound to `name` inside the branch |
| array | `[1, _, var x]`, `[1, ..]` | arrays with that length (or at least that many elements with `..`) whose elements match |
| dictionary | `{"k": 1}`, `{"k": var v, ..}`, `{"k"}` | dictionaries with exactly those keys (or more with `..`); `{"k"}` checks only that the key exists |
| guard | `var n when n > 0`, `[var a, var b] when a == b` | the pattern matches **and** the guard expression is true (Godot 4.3+) |

What surprises people:

- Constant patterns check the **type** too: `match 1.0:` with a branch `1:` does not match. The `3.5` above fell through to `_`.
- A dictionary pattern without `..` requires the dictionary to have **no other keys**: the enemy with an extra `"boss"` key did not match the first dictionary branch (and since it had no `..` alternative, it fell to the bindings and then to `_`).
- A bare name in a pattern is a *constant* (it must be a known constant or enum value), not a binding. `match x: y:` compares with the constant `y`; use `var y` to bind.
- Patterns cannot call functions or use ranges (`1..5`); use a guard: `var n when n >= 1 and n <= 5`.
- `match` is a statement, not an expression; it does not return a value. Godot 3's `continue` inside `match` (to try the next pattern) was removed in Godot 4: `continue` inside `match` continues the enclosing loop.
- With an `enum` type, the analyzer does not check that all values are handled (no exhaustiveness checking).

---

## 16. Functions

### Declaring and calling

```gdscript
# file: lang/functions.gd
extends SceneTree

# Parameters with types, a default value, and a return type.
func greet(name: String, greeting: String = "Hello") -> String:
	return "%s, %s!" % [greeting, name]

# Inferred parameter type from the default value.
func repeat(text: String, times := 2) -> String:
	return text.repeat(times)

# No return value.
func log_line(text: String) -> void:
	print("[log] ", text)

# Untyped: accepts anything, returns Variant.
func twice(x):
	return x + x

# Default values are evaluated on every call and may use other parameters and members.
func make_list(size: int, fill: Variant = null, list: Array = []) -> Array:
	for i in size:
		list.append(fill)
	return list

# Variadic function (Godot 4.5+): extra arguments are collected in an Array.
func sum(first: int, ...rest: Array) -> int:
	var total := first
	for n: int in rest:
		total += n
	return total

func _init() -> void:
	print(greet("Ada"), " ", greet("Alan", "Hi"))
	print(repeat("ab"), " ", repeat("ab", 3))
	log_line("started")
	print(twice(21), " ", twice("ab"), " ", twice([1]))
	print(make_list(2), " ", make_list(2), " ", make_list(1, "x"))   # a new [] on each call
	print(sum(1), " ", sum(1, 2, 3, 4))
	var numbers: Array = [5, 6, 7]
	print(sum.callv([1] + numbers))      # spread an array into arguments with callv()
	quit()
```

```console
$ cd lang
$ godot --headless --no-header --script functions.gd
Hello, Ada! Hi, Alan!
abab ababab
[log] started
42 abab [1, 1]
[<null>, <null>] [<null>, <null>] ["x"]
1 10
19
```

Rules:

- A function that declares a return type must return a value of that type on every path; `-> void` functions must not return a value (`return` alone is fine). A missing return is a compile error ("Not all code paths return a value.").
- Parameters with default values must come after those without. Arguments are positional only: there are **no keyword arguments** (`greet(greeting = "Hi", name = "Alan")` does not exist).
- There is **no function overloading**: one name, one function per class. Use default values or variadic arguments.
- Functions can be called before they are defined in the file; order does not matter.
- Calling a function with the wrong number of arguments is a compile error when the analyzer can resolve the function, and a runtime error otherwise.

### Variadic functions: `...args`

Variadic functions arrived in **Godot 4.5**. The rest parameter is written `...name: Array` and the analyzer enforces its rules with clear messages: it must be the last parameter ("Cannot have parameters after the rest parameter."), it cannot have a default value ("The rest parameter cannot have a default value."), its type must be `Array` or omitted ("The rest parameter type must be "Array", but "PackedInt32Array" is specified."), and it cannot be a typed array ("Typed arrays are currently not supported for the rest parameter."). Inside the function it is a normal `Array`. Before 4.5 the usual workaround was a parameter `args: Array = []` and calls like `f([1, 2, 3])`; many engine functions (`print`, `Callable.call`, `emit_signal`) have always been variadic.

### Return values you ignore

Calling a function that returns a value and ignoring the result is allowed; the `RETURN_VALUE_DISCARDED` warning (off by default) can flag it. Some engine methods return an `Error` code (`OK` is `0`) instead of raising errors, and ignoring it hides failures: `var err := DirAccess.make_dir_recursive_absolute(path)`, then `if err != OK: push_error(error_string(err))`.

### Built-in virtual methods

Methods whose names start with `_` and that the engine calls for you are **virtual methods**: `_init`, `_ready`, `_process`, `_physics_process`, `_input`, `_unhandled_input`, `_notification`, `_to_string`, `_get`, `_set`, `_get_property_list`, `_validate_property`, `_iter_*` and so on. You *override* them by defining a function with the same name. Some engine classes call them only if they are defined, so overriding them has a cost only when you use them. The node-related ones are explained in [guide 02](02-nodes-scenes-and-scene-tree.md).

### Functions are values

Writing a function name without parentheses gives a `Callable` that refers to it: `var f: Callable = greet`, then `f.call("Ada")`. This is how you pass methods to `connect()`, `sort_custom()`, `map()`, `Tween.tween_method()` and `call_deferred()`. The next section covers `Callable` in detail.

---

## 17. Lambdas, closures and `Callable`

### Lambdas

A **lambda** is a function without a name (or with one, for recursion) written as an expression:

```gdscript
# file: lang/lambdas.gd
extends SceneTree

func apply_twice(f: Callable, x: int) -> int:
	return f.call(f.call(x))

func _init() -> void:
	# Single-line lambda: the body follows the colon (one statement or expression).
	var double := func(x: int) -> int: return x * 2
	print(double.call(5), " ", apply_twice(double, 5))

	# Multi-line lambda: an indented block.
	var describe := func(n: int) -> String:
		if n < 0:
			return "negative"
		return "non-negative"
	print(describe.call(-1), " ", describe.call(3))

	# Lambdas as arguments
	print([3, 1, 2].map(func(x: int) -> int: return x * 10))

	# A lambda can have a name: it appears in print() and in stack traces.
	var named := func area_of_circle(r: float) -> float: return PI * r * r
	print(named, " ", snappedf(named.call(2.0), 0.01))

	# Recursion: the lambda cannot see its own variable when it is created (captures are copies),
	# so it captures a container that will hold it.
	var fns: Dictionary = {}
	fns.fact = func(n: int) -> int: return 1 if n <= 1 else n * fns.fact.call(n - 1)
	print(fns.fact.call(10))
	fns.clear()                       # break the cycle dict -> lambda -> dict, or it leaks

	# Lambdas cannot be called with (): use .call(). Typed parameters are checked at run time.
	print(double.get_argument_count(), " ", double.is_valid(), " ", double)
	quit()
```

```console
$ cd lang
$ godot --headless --no-header --script lambdas.gd
10 20
negative non-negative
[30, 10, 20]
area_of_circle(lambda) 12.57
3628800
1 true <anonymous lambda>(lambda)
```

A lambda's name (`func area_of_circle(...)`) is not a variable: it is only used in `print()`, stack traces and the debugger, and the lambda cannot call itself through it ("Identifier "area_of_circle" not declared in the current scope."). The recursion trick above stores the lambda in a dictionary that the lambda captured; it creates a reference cycle (dictionary → lambda → dictionary), which is why the example clears the dictionary afterwards. A normal method is usually simpler.

A lambda is always a `Callable`; calling it needs `.call(...)`: `double(5)` is a parse error ("Cannot call on an expression. Use ".call()" if it's a Callable."). Inside a lambda in a method, `self` and the members of the instance are available.

### Closures and capture semantics

A lambda **captures** the local variables of the enclosing function that it uses. The rule in GDScript is simple and differs from Python and JavaScript: **the lambda receives a copy of each captured local, taken when the lambda is created**. For values (ints, strings, vectors) that means later changes outside the lambda are not seen, and assignments inside the lambda do not reach the outer variable. For references (arrays, dictionaries, objects), the copy is of the *reference*, so changes to the contents are shared.

```gdscript
# file: lang/closures.gd
extends SceneTree

var member_counter: int = 0

func make_counter() -> Callable:
	var count := 0
	return func() -> int:
		count += 1            # changes a copy that is thrown away after the call
		return count

func make_working_counter() -> Callable:
	var state := {"count": 0}  # a reference: shared by every call of the lambda
	return func() -> int:
		state.count += 1
		return state.count

func _init() -> void:
	var n := 1
	var read_n := func() -> int: return n
	n = 2
	print("captured at creation: ", read_n.call())          # 1, not 2

	var set_n := func() -> void: n = 100                     # assigns the lambda's copy only
	set_n.call()
	print("outer n after set_n: ", n)                         # still 2

	var box: Array = [0]                                      # share state through a reference
	var inc_box := func() -> void: box[0] += 1
	inc_box.call()
	inc_box.call()
	print("box: ", box)

	var inc_member := func() -> void: member_counter += 1     # members go through self: shared
	inc_member.call()
	print("member_counter: ", member_counter)

	var c1 := make_counter()
	var c2 := make_counter()
	print("value counter:     ", [c1.call(), c1.call(), c1.call()], " ", c2.call())
	var w1 := make_working_counter()
	print("reference counter: ", [w1.call(), w1.call(), w1.call()])

	# Lambdas created in a loop capture the value of the loop variable at that iteration.
	var printers: Array[Callable] = []
	for i in 3:
		printers.append(func() -> int: return i)
	print("loop captures: ", printers.map(func(f: Callable) -> int: return f.call()))
	quit()
```

```console
$ cd lang
$ godot --headless --no-header --script closures.gd
captured at creation: 1
outer n after set_n: 2
box: [2]
member_counter: 1
value counter:     [1, 1, 1] 1
reference counter: [1, 2, 3]
loop captures: [0, 1, 2]
```

What happened:

- `read_n` returned `1`: it captured `n` when it was created.
- `set_n` changed its own copy; the outer `n` stayed `2`. The analyzer warns about this case (`CONFUSABLE_CAPTURE_REASSIGNMENT`: "Reassigning lambda capture does not modify the outer local variable "n"."), because it is almost always a bug.
- To share mutable state, capture a reference (an `Array`, a `Dictionary`, an object) or use a member variable.
- Assignments to a captured value do not even survive between two calls of the same lambda: each call starts again from the value captured at creation, so the "counter" returns `1` every time. A stateful closure must keep its state in a captured reference (`state` dictionary).
- The loop example gives `[0, 1, 2]`. In JavaScript with `var`, or in Python, the equivalent code gives `[2, 2, 2]`; GDScript's copy-on-creation avoids that classic bug.

### Lambdas and object lifetime

A lambda written inside a method is bound to the object it was created in (`self`), even if it does not use `self`. When that object is freed, the lambda becomes invalid: `is_valid()` returns `false`, and calling it is a runtime error ("Attempt to call function '<anonymous lambda>(self lambda) (Callable)' on a null instance."). The good side: signal connections to such a lambda are removed automatically when its object is freed, exactly like connections to methods ([section 23](#23-signals)). A lambda captures *objects* by reference, though, so a lambda stored somewhere long-lived keeps every `RefCounted` it captured alive.

### `Callable`

A `Callable` is a value that represents "a method on an object" (a *standard* callable: object + method name) or "a lambda / custom function" (a *custom* callable). You can store it, compare it, pass it around and call it later.

```gdscript
# file: lang/callables.gd
extends SceneTree

func add(a: int, b: int) -> int:
	return a + b

func announce(what: String, who: String, extra: Variant = null) -> void:
	print("announce: ", what, " by ", who, " extra=", extra)

func _init() -> void:
	var f: Callable = add                       # method reference
	var g := Callable(self, "add")              # the same, built from object + name
	print(f.call(1, 2), " ", g.callv([3, 4]), " ", f == g, " ", f.get_method(), " ", f.is_standard())

	# bind(): fix trailing arguments. Bound arguments go AFTER the ones passed to call().
	var add_ten := add.bind(10)
	print(add_ten.call(5), " ", add_ten.get_bound_arguments(), " ", add_ten.get_argument_count())
	var by_ada := announce.bind("Ada")
	by_ada.call("launch")                        # announce("launch", "Ada")

	# unbind(n): ignore the last n arguments given by the caller (handy for signals).
	var ignore_extra := announce.bind("Bob").unbind(1)
	ignore_extra.call("landing", "this is dropped")

	# call_deferred(): call at the end of the current frame (idle time).
	announce.call_deferred("deferred", "Eve")
	print("this prints first")

	# Methods of built-in types, static methods and global functions as callables
	var upper := "hello".to_upper              # bound to this string value
	print(upper.call())
	var lambda := func(x: int) -> int: return x * x
	print(lambda.is_custom(), " ", lambda.get_object() == self)
	var empty := Callable()
	print(empty.is_null(), " ", empty.is_valid())
	await process_frame                          # let the deferred call happen
	quit()
```

```console
$ cd lang
$ godot --headless --no-header --script callables.gd
3 7 true add true
15 [10] 1
announce: launch by Ada extra=<null>
announce: landing by Bob extra=<null>
this prints first
HELLO
true false
true false
announce: deferred by Eve extra=<null>
```

Key methods: `call(...)`, `callv(array)`, `call_deferred(...)`, `bind(...)`, `bindv(array)`, `unbind(n)`, `is_valid()`, `is_null()`, `get_object()`, `get_method()`, `get_argument_count()`, `get_bound_arguments()`. Note the order of bound arguments: `f.bind(x).call(y)` calls `f(y, x)`. That fits signals: the signal provides the first arguments, and you bind extra context after them (`button.pressed.connect(_on_button.bind(button_id))`).

`Object.call("method_name", args...)` and `Object.callv()` call a method by name, `Object.has_method()` checks that it exists, and `Object.call_deferred()` defers it. These are the dynamic, untyped versions; prefer a typed reference or a `Callable` where you can.

---

## 18. Classes and inheritance

### A script is a class

Every `.gd` file defines a class. The class can:

- **extend** a base class (`extends Node2D`); without `extends` it extends `RefCounted`;
- have a **global name** (`class_name Player`), which makes it usable as a type everywhere without loading it;
- contain **inner classes** (`class Item:`), constants, enums, signals, variables and functions.

Instances are created with `ClassName.new(args)` (or by attaching the script to a node in a scene). The arguments go to `_init()`, the constructor.

The examples in this section use their own project, because `class_name` needs the project's **global class cache**. The editor builds it automatically when it scans the project; from the command line, run `godot --headless --import` once (or after adding a new `class_name`). The cache lives in `.godot/global_script_class_cache.cfg`.

```ini
; file: classes/project.godot
config_version=5

[application]
config/name="G03 Classes"
```

```gdscript
# file: classes/creature.gd
class_name Creature
extends RefCounted
## A living thing with a name and hit points.

signal died(creature: Creature)

const MAX_HP: int = 100

var name: String
var hp: int = MAX_HP

func _init(p_name: String, p_hp: int = MAX_HP) -> void:
	name = p_name
	hp = p_hp

func take_damage(amount: int) -> void:
	hp = maxi(hp - amount, 0)
	if hp == 0:
		died.emit(self)

func describe() -> String:
	return "%s (%d hp)" % [name, hp]

# _to_string() controls how print() and str() show the object.
func _to_string() -> String:
	return "<%s %s>" % [get_class_name(), name]

func get_class_name() -> String:
	return "Creature"
```

```gdscript
# file: classes/dragon.gd
class_name Dragon
extends Creature

var fire_power: int

func _init(p_name: String, p_fire: int) -> void:
	super(p_name, 300)          # call the parent constructor with arguments
	fire_power = p_fire

func describe() -> String:      # override
	return super() + " breathing fire at %d" % fire_power    # super() calls the parent's describe()

func take_damage(amount: int) -> void:
	super.take_damage(amount / 2)   # super.method() calls any parent method

func get_class_name() -> String:
	return "Dragon"
```

```gdscript
# file: classes/main.gd
extends SceneTree

func _init() -> void:
	var goblin := Creature.new("Goblin", 30)
	var smaug := Dragon.new("Smaug", 90)
	var all: Array[Creature] = [goblin, smaug]
	for c in all:
		c.died.connect(func(who: Creature) -> void: print("  ", who.name, " died"))
		c.take_damage(40)
		print(c.describe(), " | ", c, " | is Dragon: ", c is Dragon)
	print(Creature.MAX_HP, " ", smaug.get_script().get_global_name(), " ", smaug.get_script().get_base_script().get_global_name())
	print(smaug.get_class(), " ", smaug is RefCounted)
	quit()
```

```console
$ cd classes
$ (godot --headless --import; true) > /dev/null 2>&1
$ cat .godot/global_script_class_cache.cfg
list=[{
"base": &"RefCounted",
"class": &"Creature",
"icon": "",
"is_abstract": false,
"is_tool": false,
"language": &"GDScript",
"path": "res://creature.gd"
}, {
"base": &"Creature",
"class": &"Dragon",
"icon": "",
"is_abstract": false,
"is_tool": false,
"language": &"GDScript",
"path": "res://dragon.gd"
}]
$ godot --headless --no-header --script main.gd
  Goblin died
Goblin (0 hp) | <Creature Goblin> | is Dragon: false
Smaug (280 hp) breathing fire at 90 | <Dragon Smaug> | is Dragon: true
100 Dragon Creature
RefCounted true
```

What to notice:

- `super(args)` in `_init` calls the parent constructor. This is **not optional** in practice: see the next example.
- `super()` inside an overriding method calls the parent's version of *that* method; `super.other_method()` calls any parent method.
- `get_class()` returns the **engine** class (`RefCounted`), not the script class. Use `is`, `get_script()`, or `get_script().get_global_name()` for the script class.
- The class cache shows each global class, its base and its file. It is regenerated by the editor; delete `.godot/` and re-import if it gets stale.
- About the odd-looking `(godot --headless --import; true) > /dev/null 2>&1`: the import prints a lot of progress output, hence the redirection. And on this machine Godot 4.8.0 sometimes (roughly one run in ten) aborts with `ERROR: Parameter "singleton" is null. at: is_cmdline_mode (editor/editor_node.cpp:6811)` followed by a core dump *while the editor shuts down after the import*. The cache has already been written at that point, so the crash is harmless, but the shell would print an "Aborted (core dumped)" line; running the command in a subshell followed by `true` keeps the output clean. In a CI script, check that `.godot/global_script_class_cache.cfg` exists instead of trusting the exit code.

### Constructors and `super()`

The order in which things run when you call `new()` surprises almost everyone:

```gdscript
# file: classes/constructors.gd
extends SceneTree

class Base:
	var a: int = trace("Base member initializer", 1)
	func _init() -> void:
		print("  Base._init")
	func trace(text: String, value: int) -> int:
		print("  ", text)
		return value

class NoSuper extends Base:
	var b: int = trace("NoSuper member initializer", 2)
	func _init() -> void:
		print("  NoSuper._init (no super call)")

class WithSuper extends Base:
	func _init() -> void:
		print("  WithSuper._init: before super()")
		super()
		print("  WithSuper._init: after super()")

class NoInit extends Base:
	pass

func _init() -> void:
	print("NoSuper.new():")
	NoSuper.new()
	print("WithSuper.new():")
	WithSuper.new()
	print("NoInit.new():")
	NoInit.new()
	quit()
```

```console
$ cd classes
$ godot --headless --no-header --script constructors.gd
NoSuper.new():
  Base member initializer
  NoSuper member initializer
  NoSuper._init (no super call)
WithSuper.new():
  Base member initializer
  WithSuper._init: before super()
  Base._init
  WithSuper._init: after super()
NoInit.new():
  Base member initializer
  Base._init
```

1. **Member initializers of every class in the chain always run first**, base class first, before any `_init()`.
2. If a subclass defines `_init()` and does **not** call `super()`, the parent's `_init()` is **silently skipped** (Godot 4.8 gives no error or warning, even when the parent's `_init` has required parameters). Any setup done there is lost.
3. `super()` can be called anywhere in `_init()`, not only on the first line, so code before it runs before the parent's constructor.
4. A subclass without `_init()` uses the parent's.

So: whenever a subclass defines `_init()`, call `super(...)` in it.

### `class_name` details

- The name must be unique in the project and must not clash with an engine class.
- `class_name` classes are available from every script **and** appear in the editor's "Create New Node" / "New Resource" dialogs (with the icon given by `@icon`, [section 25](#25-annotations)).
- `class_name` and `extends` can be on one line: `class_name Dragon extends Creature`.
- Without `class_name`, use the script by path: `const Creature = preload("res://creature.gd")` or `extends "res://creature.gd"`.
- Global classes are loaded lazily; using one as a type does not load the whole project at startup. But **cyclic references** (`A` uses `B` as a type and `B` uses `A`) are fine in Godot 4, unlike Godot 3.

### Inner classes

A class can contain other classes. Inner classes are useful for small helper types (data records, states) that do not deserve their own file. They are accessed as `Outer.Inner` from other scripts.

```gdscript
# file: classes/inventory.gd
class_name Inventory
extends RefCounted

class Item:
	var name: String
	var weight: float
	func _init(p_name: String, p_weight: float) -> void:
		name = p_name
		weight = p_weight
	func _to_string() -> String:
		return "%s (%.1f kg)" % [name, weight]

class Weapon extends Item:          # inner classes can extend each other
	var damage: int
	func _init(p_name: String, p_weight: float, p_damage: int) -> void:
		super(p_name, p_weight)
		damage = p_damage

var items: Array[Item] = []

func add(item: Item) -> void:
	items.append(item)

func total_weight() -> float:
	var total := 0.0
	for item in items:
		total += item.weight
	return total
```

```gdscript
# file: classes/main_inner.gd
extends SceneTree

func _init() -> void:
	var bag := Inventory.new()
	bag.add(Inventory.Item.new("rope", 1.5))
	bag.add(Inventory.Weapon.new("sword", 3.0, 12))
	print(bag.items, " total=", bag.total_weight())
	var w: Inventory.Item = bag.items[1]
	print(w is Inventory.Weapon, " ", (w as Inventory.Weapon).damage)
	quit()
```

```console
$ cd classes
$ (godot --headless --import; true) > /dev/null 2>&1
$ godot --headless --no-header --script main_inner.gd
[rope (1.5 kg), sword (3.0 kg)] total=4.5
true 12
```

An inner class does **not** see the members of the outer *instance* (it is not like a Java inner class): it is a separate class that only shares the outer script's constants, enums and inner classes. Inner classes cannot have `class_name`, and they cannot be attached to nodes in the editor.

### New in 4.8: a script cannot extend its own inner class

Godot 4.8 forbids a script from inheriting from one of its own inner classes or from one of its own constants (GH-121171). This used to "work" but caused confusing bugs. The error is the generic "Could not find base class":

```gdscript
# file: classes/self_inner.gd
extends Base

class Base:
	var x := 1
```

```gdscript
# file: classes/load_self_inner.gd
extends SceneTree

func _init() -> void:
	var script: GDScript = load("res://self_inner.gd")
	print("can instantiate: ", script.can_instantiate())
	quit()
```

```console
$ cd classes
$ godot --headless --no-header --script load_self_inner.gd
SCRIPT ERROR: Parse Error: Could not find base class "Base".
          at: GDScript::reload (res://self_inner.gd:2)
          GDScript backtrace (most recent call first):
              [0] _init (res://load_self_inner.gd:5)
ERROR: Failed to load script "res://self_inner.gd" with error "Parse error".
   at: load (modules/gdscript/gdscript_resource_format.cpp:50)
   GDScript backtrace (most recent call first):
       [0] _init (res://load_self_inner.gd:5)
can instantiate: false
```

Godot 4.7 loaded the same file without complaint. The fix is to move the base class to its own file, or, if you really need it, to inherit by path: `extends "res://self_inner.gd".Base` is still allowed.

### `extends` forms

| Form | Example |
|---|---|
| engine class | `extends Node2D` |
| global class | `extends Creature` |
| script path | `extends "res://creatures/creature.gd"` |
| inner class of another script | `extends Inventory.Item` or `extends "res://inventory.gd".Item` |
| nothing | implicit `extends RefCounted` |

### `self`, members and `Object` reflection

`self` is the current instance. Inside a class you normally do not need it (`hp` means `self.hp`), except to reach a member hidden by a local variable, or to force the setter of a property from inside its own setter ([section 21](#21-properties-setters-and-getters)).

Every object supports reflection through `Object` methods: `get("prop")`, `set("prop", value)`, `has_method()`, `call()`, `get_property_list()`, `get_method_list()`, `get_signal_list()`, `set_meta()`/`get_meta()` (attach arbitrary data to any object), `get_script()`, `get_instance_id()`. They are dynamic (untyped) and slower than direct access, but useful for tools, serialization and generic code.

### Memory: `Object`, `RefCounted` and `Node`

Which base class you extend decides who frees the object:

| Base | Freed when | Notes |
|---|---|---|
| `RefCounted` (and `Resource`) | the last reference disappears | the default for scripts without `extends`. Two objects that reference each other are never freed (a *reference cycle*); break cycles with `WeakRef` (`weakref(obj)`) |
| `Node` | `free()` / `queue_free()`, or when its parent is freed | nodes in the tree are owned by the tree; [guide 02](02-nodes-scenes-and-scene-tree.md) |
| `Object` | only when you call `free()` | leaks if you forget; rarely the right choice |

```gdscript
# file: classes/memory.gd
extends SceneTree

class Tracked extends RefCounted:
	var label: String
	var other: Tracked
	func _init(p_label: String) -> void:
		label = p_label
	func _notification(what: int) -> void:
		if what == NOTIFICATION_PREDELETE:
			print("  freeing ", label)

func scope_demo() -> void:
	var a := Tracked.new("a")
	print("  a created")
	# a goes out of scope here

func _init() -> void:
	print("1. a local RefCounted is freed at the end of the function:")
	scope_demo()
	print("2. a reference cycle is not freed until you break it:")
	var x := Tracked.new("x")
	var y := Tracked.new("y")
	x.other = y
	y.other = x
	var watch_x: WeakRef = weakref(x)
	x = null
	y = null
	print("  x still alive: ", watch_x.get_ref() != null)
	var survivor: Tracked = watch_x.get_ref()
	survivor.other.other = null          # y -> x link removed
	survivor = null                      # x has no references left now
	print("3. a WeakRef does not keep the object alive:")
	var z := Tracked.new("z")
	var weak: WeakRef = weakref(z)   # weakref() returns Variant: type it explicitly
	print("  weak ref valid: ", weak.get_ref() != null)
	z = null
	print("  weak ref valid: ", weak.get_ref() != null)
	print("4. a plain Object must be freed by hand:")
	var o := Object.new()
	print("  valid: ", is_instance_valid(o))
	o.free()
	print("  valid: ", is_instance_valid(o))
	quit()
```

```console
$ cd classes
$ godot --headless --no-header --script memory.gd
1. a local RefCounted is freed at the end of the function:
  a created
  freeing a
2. a reference cycle is not freed until you break it:
  x still alive: true
  freeing x
  freeing y
3. a WeakRef does not keep the object alive:
  weak ref valid: true
  freeing z
  weak ref valid: false
4. a plain Object must be freed by hand:
  valid: true
  valid: false
```

---

## 19. Static variables and static functions

`static func` defines a function that belongs to the class, not to an instance: it is called as `ClassName.function()` and cannot use `self` or instance members. `static var` (Godot 4.1+) defines a variable shared by the whole class and all its instances, and by subclasses.

```gdscript
# file: classes/id_gen.gd
class_name IdGen
extends RefCounted

static var next_id: int = 1               # shared by every user of the class
static var created: Array[String] = []

static func _static_init() -> void:       # runs once, when the class is loaded
	print("IdGen loaded")

static func make(prefix: String) -> String:
	var id := "%s-%03d" % [prefix, next_id]
	next_id += 1
	created.append(id)
	return id

static func reset() -> void:
	next_id = 1
	created.clear()

var my_id: String = IdGen.make("obj")     # instance member initialized from a static function
```

```gdscript
# file: classes/main_static.gd
extends SceneTree

func _init() -> void:
	print("before first use")
	print(IdGen.make("enemy"), " ", IdGen.make("enemy"), " ", IdGen.make("item"))
	var a := IdGen.new()
	var b := IdGen.new()
	print(a.my_id, " ", b.my_id, " next=", IdGen.next_id)
	print(IdGen.created)
	var mk := IdGen.make                   # static functions are Callables too
	print(mk.call("x"))
	quit()
```

```console
$ cd classes
$ (godot --headless --import; true) > /dev/null 2>&1
$ godot --headless --no-header --script main_static.gd
IdGen loaded
before first use
enemy-001 enemy-002 item-003
obj-004 obj-005 next=6
["enemy-001", "enemy-002", "item-003", "obj-004", "obj-005"]
x-006
```

Facts about statics:

- `static func _static_init()` is the **static constructor**: it runs once when the class is loaded (it cannot take arguments or be called by you). Static variable initializers run at the same time, in order. Note in the output that "IdGen loaded" came *before* "before first use": a script is loaded as soon as another script that mentions it is compiled, not when the first line using it runs. Do not rely on `_static_init()` running lazily.
- Static variables live as long as the script is loaded. A `class_name` script stays loaded while anything references it; **`@static_unload`** at the top of the script allows Godot to unload the script (and reset its static variables) when no instance and no reference remain. Without it, static data stays until the game exits. The `REDUNDANT_STATIC_UNLOAD` warning appears if the script has no static variables. Note that the 4.8 class reference itself warns that, because of a known bug, scripts are currently never freed even with `@static_unload`, so do not rely on the reset.
- Static variables are not saved with scenes and are not exported. They are not thread-safe: protect them with a `Mutex` if threads use them ([guide 12](12-networking-multiplayer-and-threads.md)).
- Calling a static function on an instance works (`a.make("x")`) but gives the `STATIC_CALLED_ON_INSTANCE` warning.
- Static functions are how you write utility "namespaces": a `class_name MathUtils` file with only static functions.
- Static variables are a simple alternative to an autoload for global state that does not need to be a node (no `_process`, no signals of the tree). Autoloads are better when the state should be visible in the remote scene tree, receive callbacks, or be reset by reloading the scene.

---

## 20. Abstract classes and methods

**New in Godot 4.5.** The `@abstract` annotation marks a class that cannot be instantiated, and methods that have no body and must be implemented by subclasses. It brings GDScript in line with engine classes such as `Node` or `Texture2D` that were already abstract.

```gdscript
# file: classes/shape.gd
@abstract
class_name Shape
extends RefCounted

@abstract func area() -> float          # no body: subclasses must implement it

@abstract func shape_name() -> String

func describe() -> String:               # concrete methods can call abstract ones
	return "%s with area %.2f" % [shape_name(), area()]
```

```gdscript
# file: classes/circle.gd
class_name Circle
extends Shape

var radius: float

func _init(r: float) -> void:
	radius = r

func area() -> float:
	return PI * radius * radius

func shape_name() -> String:
	return "circle"
```

```gdscript
# file: classes/main_abstract.gd
extends SceneTree

@abstract class Animal:                  # inner classes can be abstract too (annotation on the same line)
	@abstract func speak() -> String

class Cat extends Animal:
	func speak() -> String:
		return "meow"

func _init() -> void:
	var shapes: Array[Shape] = [Circle.new(1.0), Circle.new(2.0)]   # Shape works as a type
	for s in shapes:
		print(s.describe())
	print(Cat.new().speak())
	var script: GDScript = load("res://shape.gd")
	print("Shape can_instantiate: ", script.can_instantiate(), "  is_abstract: ", script.is_abstract())
	quit()
```

```console
$ cd classes
$ (godot --headless --import; true) > /dev/null 2>&1
$ godot --headless --no-header --script main_abstract.gd
circle with area 3.14
circle with area 12.57
meow
Shape can_instantiate: false  is_abstract: true
```

Errors you get when you break the rules:

```gdscript
# file: classes/abstract_errors.gd
extends SceneTree

@abstract class Base:
	@abstract func run() -> void

class Incomplete extends Base:       # does not implement run()
	pass

class NotAbstract:
	@abstract func f() -> void       # abstract method in a non-abstract class

func _init() -> void:
	var b := Base.new()              # cannot instantiate an abstract class
	quit()
```

```console
$ cd classes
$ godot --headless --no-header --check-only --script abstract_errors.gd
SCRIPT ERROR: Parse Error: Cannot construct abstract class "Base".
          at: GDScript::reload (res://abstract_errors.gd:14)
SCRIPT ERROR: Parse Error: Class "Incomplete" must implement "Base.run()" and other inherited abstract methods or be marked as "@abstract".
          at: GDScript::reload (res://abstract_errors.gd:7)
SCRIPT ERROR: Parse Error: Class "NotAbstract" is not abstract but contains abstract methods. Mark the class as "@abstract" or remove "@abstract" from all methods in this class.
          at: GDScript::reload (res://abstract_errors.gd:10)
ERROR: Failed to load script "res://abstract_errors.gd" with error "Parse error".
   at: load (modules/gdscript/gdscript_resource_format.cpp:50)
```

An abstract class without `@abstract` methods is allowed (it just cannot be instantiated); the reverse is not: a class with at least one abstract method, its own or an unimplemented inherited one, must be marked `@abstract`. Overrides of abstract methods must have a compatible signature. The global class cache records `"is_abstract": true` for abstract `class_name` classes, so the editor knows not to instantiate them.

---

## 21. Properties: setters and getters

A member variable can have a **setter** and a **getter**: code that runs when the variable is assigned or read. Combined with the inspector, this is how you make a property react to changes (update a label when `health` changes, clamp a value, emit a signal).

```gdscript
# file: lang/properties.gd
extends SceneTree

signal health_changed(old: int, new: int)

# Inline setter and getter. Inside them, the name refers to the real storage.
var health: int = 100:
	set(value):
		var old := health
		health = clampi(value, 0, max_health)   # does NOT call the setter again
		if health != old:
			health_changed.emit(old, health)
	get:
		return health

var max_health: int = 100

# Setter/getter that call named functions.
var speed: float = 1.0: set = set_speed, get = get_speed

func set_speed(value: float) -> void:
	speed = maxf(value, 0.0)

func get_speed() -> float:
	return speed

# A computed (read-only) property: a getter with no storage use, and a setter that refuses.
var is_dead: bool:
	get:
		return health <= 0
	set(_value):
		push_error("is_dead is read-only")

func _init() -> void:
	health_changed.connect(func(old: int, new: int) -> void: print("  health ", old, " -> ", new))
	health = 150            # clamped to 100: unchanged, no signal
	health -= 30            # read with the getter, then write with the setter
	self.health = -5        # self. also uses the setter
	print("health=", health, " dead=", is_dead)
	speed = -3.0
	print("speed=", speed)
	set("speed", 2.0)
	print("after set(): ", get("speed"))
	is_dead = false
	quit()
```

```console
$ cd lang
$ godot --headless --no-header --script properties.gd
  health 100 -> 70
  health 70 -> 0
health=0 dead=true
speed=0.0
after set(): 2.0
ERROR: is_dead is read-only
   at: push_error (core/variant/variant_utility.cpp:1024)
   GDScript backtrace (most recent call first):
       [0] @is_dead_setter (res://properties.gd:32)
       [1] _init (res://properties.gd:44)
```

The rules, which differ from Godot 3 (`setget`) and from other languages:

1. **Inside a class, every assignment calls the setter**, with or without `self.`: `health = x` in another method runs the setter. (In Godot 3, `health = x` inside the class bypassed it.)
2. **Inside the setter and getter themselves**, using the property name accesses the storage directly, so `health = clampi(...)` in the setter does not recurse.
3. With **named functions** (`set = set_speed`), the same applies: inside `set_speed`, `speed = x` writes the storage directly. Calling `set_speed()` from elsewhere is a normal call that also runs the logic.
4. `set("health", x)`, `obj.health = x` from other objects, and the inspector all go through the setter.
5. The initial value (`= 100`) is assigned **without** calling the setter. If the setter has side effects you need at startup (like updating a child node), call it from `_ready()`.
6. Compound assignments (`health -= 30`) call the getter and then the setter.

### The recursion pitfall

The storage rule applies only inside the property's own accessors. If a setter calls a *helper function* that assigns the property, that assignment goes through the setter again, and you get infinite recursion:

```gdscript
# file: lang/setter_recursion.gd
extends SceneTree

var level: int = 1:
	set(value):
		level = value             # fine: direct storage access
		_normalize()              # BAD: _normalize assigns level through the setter again

func _normalize() -> void:
	level = clampi(level, 1, 99)

func _init() -> void:
	level = 5
	print("not reached")
```

```console
$ cd lang
$ godot --headless --no-header --quit-after 1 --script setter_recursion.gd 2>&1 | head -6
SCRIPT ERROR: Stack overflow. Check for infinite recursion in your script.
          at: _normalize (res://setter_recursion.gd:9)
          GDScript backtrace (most recent call first):
              [0] @level_setter (res://setter_recursion.gd:7)
              [1] _normalize (res://setter_recursion.gd:10)
              [2] @level_setter (res://setter_recursion.gd:7)
```

The fix is to do the work inside the setter, or to keep a separate private storage variable (`var _level: int` plus `var level: int: get: return _level  set(v): _level = clampi(v, 1, 99)`), and have helpers write `_level`.

### Setters on nodes and `@onready` children

In a node script, a setter that touches child nodes runs too early when the scene is loaded: exported values are assigned *before* the children exist and before `_ready()`. Guard with `if is_node_ready():` (4.2+) or `if not is_inside_tree(): await ready`, and apply the value again in `_ready()`:

```gdscript
@export var title: String = "":
	set(value):
		title = value
		if is_node_ready():
			$Label.text = value

func _ready() -> void:
	$Label.text = title
```

### Value-type properties

For a property whose type is a value type (`Vector2`, `Color`, ...), `position.x = 5` reads the property, changes the copy's `x`, and calls the setter with the whole new vector. This is why it works on engine properties and with custom setters. But with a function that *returns* a value, `get_position().x = 5` only changes a temporary.

---

## 22. Enums

An **enum** is a set of named integer constants.

```gdscript
# file: lang/enums.gd
extends SceneTree

# Unnamed enum: the constants become constants of the class.
enum { NORTH, EAST, SOUTH, WEST }

# Named enum: a type and a constant Dictionary.
enum State { IDLE, RUNNING, JUMPING = 10, FALLING }

# Values can be any constant int expressions; flags use powers of two.
enum Ability { NONE = 0, FLY = 1 << 0, SWIM = 1 << 1, CLIMB = 1 << 2 }

var state: State = State.IDLE        # typed with the enum
var abilities: int = Ability.FLY | Ability.CLIMB

func describe(s: State) -> String:
	match s:
		State.IDLE:
			return "standing still"
		State.RUNNING, State.JUMPING:
			return "moving"
		_:
			return "falling"

func _init() -> void:
	print(NORTH, " ", WEST, " ", State.JUMPING, " ", State.FALLING)
	print(State, " ", State.keys(), " ", State.values(), " ", State.size())
	print(State.find_key(10), " ", State.has("RUNNING"), " ", State["RUNNING"])
	print(describe(State.RUNNING), " ", describe(state))
	print("can fly: ", abilities & Ability.FLY != 0, " can swim: ", abilities & Ability.SWIM != 0)
	for s: String in State:            # iterating an enum gives the names
		printraw(s, "=", State[s], " ")
	print()
	state = 10 as State                # an int must be cast to the enum type
	print(State.find_key(state))
	var invalid: State = 42 as State   # no range check: any int is accepted
	print(invalid, " ", State.find_key(invalid))
	quit()
```

```console
$ cd lang
$ godot --headless --no-header --script enums.gd
0 3 10 11
{ "IDLE": 0, "RUNNING": 1, "JUMPING": 10, "FALLING": 11 } ["IDLE", "RUNNING", "JUMPING", "FALLING"] [0, 1, 10, 11] 4
JUMPING true 1
moving standing still
can fly: true can swim: false
IDLE=0 RUNNING=1 JUMPING=10 FALLING=11
JUMPING
42 <null>
```

Things to know:

- A named enum is both a **type** (`var s: State`, `func f(s: State)`) and a **constant `Dictionary`** (`State.keys()`, `State.size()`, `State["IDLE"]`). Values are plain `int`s at run time: `print(state)` prints a number, use `State.find_key(state)` for the name.
- Values start at 0 and increase by 1; an explicit value resets the counter (`FALLING` is 11 after `JUMPING = 10`).
- Assigning an `int` to an enum variable needs a cast (`10 as State`); without it you get the `INT_AS_ENUM_WITHOUT_CAST` warning, and `INT_AS_ENUM_WITHOUT_MATCH` when a constant does not match any value. Neither the cast nor the type checks that the value exists.
- `ENUM_VARIABLE_WITHOUT_DEFAULT`: an enum variable without an initializer starts at `0`, which may not be a valid value; the warning asks for an explicit default.
- Enums of another class are used as `OtherClass.State`, and engine enums too: `Node.PROCESS_MODE_ALWAYS`, `Control.SIZE_EXPAND_FILL`.
- Exported enum variables show a drop-down in the inspector ([section 26](#26-exports-in-depth)).
- Enum names are `PascalCase`, values `CONSTANT_CASE` ([section 32](#32-style-guide)).

---

## 23. Signals

A **signal** is a message an object emits when something happens; other objects **connect** functions to it and are called when it is emitted. Signals are Godot's implementation of the observer pattern, and the main way to keep classes decoupled: the emitter does not know who listens. This section covers the language side; how signals are used between nodes and scenes, and connecting them in the editor, is in [guide 02](02-nodes-scenes-and-scene-tree.md).

```gdscript
# file: lang/signals.gd
extends SceneTree

class Door extends RefCounted:
	signal opened                                  # no arguments
	signal locked_changed(is_locked: bool)        # typed arguments (documentation + editor checks)
	signal knocked(who: String, times: int)

	var is_locked := false:
		set(value):
			if value != is_locked:
				is_locked = value
				locked_changed.emit(value)

	func open() -> void:
		if is_locked:
			print("  the door is locked")
			return
		opened.emit()

class Guard extends RefCounted:
	var name: String
	func _init(p_name: String) -> void:
		name = p_name
	func on_knock(who: String, times: int) -> void:
		print("  %s hears %s knock %d times" % [name, who, times])

func _init() -> void:
	var door := Door.new()
	var guard := Guard.new("Bob")

	door.opened.connect(func() -> void: print("  door opened"))            # a lambda
	door.knocked.connect(guard.on_knock)                                     # a method
	door.locked_changed.connect(_on_locked_changed.bind("front door"))     # extra bound argument
	door.knocked.connect(func(who: String, _times: int) -> void: print("  log: ", who), CONNECT_ONE_SHOT)

	door.open()
	door.knocked.emit("Ada", 3)
	door.knocked.emit("Alan", 1)          # the one-shot connection is gone
	door.is_locked = true
	door.open()

	print("connections to knocked: ", door.knocked.get_connections().size())
	print("is connected: ", door.knocked.is_connected(guard.on_knock))
	door.knocked.disconnect(guard.on_knock)
	print("after disconnect: ", door.knocked.get_connections().size())

	# Signals are values (type Signal) and can be passed around.
	var s: Signal = door.opened
	print(s.get_name(), " ", door.has_signal("opened"), " ", s.has_connections())
	# Old string-based API, still available (no compile-time checks):
	door.connect("opened", func() -> void: print("  connected by name"))
	door.emit_signal("opened")
	quit()

func _on_locked_changed(is_locked: bool, which: String) -> void:
	print("  ", which, " locked: ", is_locked)
```

```console
$ cd lang
$ godot --headless --no-header --script signals.gd
  door opened
  Bob hears Ada knock 3 times
  log: Ada
  Bob hears Alan knock 1 times
  front door locked: true
  the door is locked
connections to knocked: 1
is connected: true
after disconnect: 0
opened true true
  door opened
  connected by name
```

Key points:

- Declare with `signal name(arg: Type, ...)`; emit with `name.emit(args)`; connect with `name.connect(callable, flags)`. Signal names are past-tense verbs by convention (`died`, `health_changed`, `opened`).
- **The argument types in the declaration are not checked on `emit()`**; they document the signal and drive autocompletion and the editor's "Connect a Signal" dialog. What *is* checked is each receiver: if a connected function has typed parameters or expects another number of arguments, that one call fails at emit time with an engine error such as "Error calling from signal 's' to callable: 'SceneTree(sg.gd)::f': Cannot convert argument 1 from String to int." or "...Method expected 2 argument(s), but called with 1.", and the other receivers still run.
- Callbacks run **synchronously** inside `emit()`, in the order they were connected (unless `CONNECT_DEFERRED`).
- Connecting the same callable twice is an error ("Signal 's' is already connected to given callable 'SceneTree(sg.gd)::f' in that object."), unless you pass `CONNECT_REFERENCE_COUNTED`. Check with `is_connected()` first if needed.
- Connection flags: `CONNECT_DEFERRED` (call at idle time), `CONNECT_PERSIST` (save the connection with the scene; used by the editor), `CONNECT_ONE_SHOT` (disconnect after the first call), `CONNECT_REFERENCE_COUNTED` (allow multiple identical connections, counted), `CONNECT_APPEND_SOURCE_OBJECT` (4.5+: add the emitter as an extra last argument).
- When the object of a connected callable is freed, the connection is removed automatically.
- The emitter does not need to be a node; any `Object` (including `RefCounted` classes) can declare and emit signals. A signal argument named in the declaration but never emitted with that name produces no error; a declared signal never emitted produces the `UNUSED_SIGNAL` warning.

---

## 24. Coroutines and `await`

`await` suspends the current function until a **signal** is emitted or another **coroutine** finishes, and then resumes it from that point, with all its local variables intact. A function that contains `await` is a **coroutine**. While it waits, the rest of the game keeps running: `await` does not block the thread.

```gdscript
# file: lang/await_basics.gd
extends SceneTree

signal answer_ready(value: int)

func compute_later() -> int:
	print("  compute_later: waiting 2 frames")
	await process_frame                     # SceneTree emits process_frame every frame
	await process_frame
	print("  compute_later: done")
	return 42

func _initialize() -> void:                 # called after _init, when the tree is ready
	print("1. awaiting a coroutine:")
	var result: int = await compute_later()
	print("   result = ", result)

	print("2. a coroutine called WITHOUT await returns at its first await:")
	compute_later()                         # no await, result not used
	print("   the caller continues immediately")
	await create_timer(0.1).timeout         # let it finish (a timer of 0.1 s)

	print("3. awaiting a signal gives its argument:")
	emit_later.call_deferred()
	var v: int = await answer_ready
	print("   got ", v)

	print("4. awaiting a signal with several arguments gives an Array:")
	var multi: Signal = Signal(self, "multi")
	add_user_signal("multi", [{"name": "a"}, {"name": "b"}])
	(func() -> void: emit_signal("multi", 1, "two")).call_deferred()
	var args: Variant = await multi
	print("   got ", args)
	quit()

func emit_later() -> void:
	answer_ready.emit(7)
```

```console
$ cd lang
$ godot --headless --no-header --script await_basics.gd
1. awaiting a coroutine:
  compute_later: waiting 2 frames
  compute_later: done
   result = 42
2. a coroutine called WITHOUT await returns at its first await:
  compute_later: waiting 2 frames
   the caller continues immediately
  compute_later: done
3. awaiting a signal gives its argument:
   got 7
4. awaiting a signal with several arguments gives an Array:
   got [1, "two"]
```

How it works:

1. `await compute_later()` calls the function. When it reaches its own `await`, it **returns to the caller** a "function state" object and suspends. The caller's `await` waits for that state's `completed` signal, which fires when the coroutine finally returns, and gives the return value.
2. Calling a coroutine *without* `await` runs it until its first `await` and then continues the caller immediately; the coroutine finishes later on its own ("fire and forget"). This is only allowed as a statement: using the result of a coroutine without `await` (`var x = compute_later()`) fails to load with "Function "compute_later()" is a coroutine, so it must be called with "await".". The analyzer flags a call of a coroutine without `await` with `MISSING_AWAIT` (off by default) and `await` of a non-coroutine with `REDUNDANT_AWAIT`.
3. `await some_signal` resumes when the signal is emitted and evaluates to its argument (`null` for no arguments, the value for one argument, an `Array` for several).
4. `await` on a function that never awaits is fine: it runs synchronously and returns its value (with the `REDUNDANT_AWAIT` warning).

Common sources of signals to await:

| Await | Resumes |
|---|---|
| `await get_tree().process_frame` | next frame, before `_process` |
| `await get_tree().physics_frame` | next physics tick |
| `await get_tree().create_timer(1.5).timeout` | after 1.5 seconds (scaled by `Engine.time_scale`; options to ignore pause and time scale) |
| `await $AnimationPlayer.animation_finished` | when an animation ends |
| `await tween.finished` | when a `Tween` ends ([guide 10](10-animation-and-audio.md)) |
| `await node.ready` | when a node finishes `_ready` |
| `await http_request.request_completed` | when an HTTP request returns ([guide 12](12-networking-multiplayer-and-threads.md)) |
| `await RenderingServer.frame_post_draw` | after the frame has been drawn |

### A sequence written as a coroutine

Coroutines turn timed sequences (cutscenes, tutorials, spawn waves) into straight-line code instead of state machines:

```gdscript
# file: lang/await_sequence.gd
extends SceneTree

var frame := 0

func _process(_delta: float) -> bool:      # SceneTree._process: called every frame; true = quit
	frame += 1
	return false

func wave(name: String, count: int, delay_frames: int) -> void:
	for i in count:
		print("frame %2d: %s spawns enemy %d" % [frame, name, i + 1])
		for f in delay_frames:
			await process_frame
	print("frame %2d: %s done" % [frame, name])

func _initialize() -> void:
	print("frame %2d: start" % frame)
	await wave("wave A", 2, 3)              # sequential: A, then B
	await wave("wave B", 2, 1)
	print("frame %2d: running two waves in parallel" % frame)
	wave("left", 2, 2)                       # no await: both run at the same time
	await wave("right", 3, 2)
	print("frame %2d: all done" % frame)
	quit()
```

```console
$ cd lang
$ godot --headless --no-header --script await_sequence.gd
frame  0: start
frame  0: wave A spawns enemy 1
frame  3: wave A spawns enemy 2
frame  6: wave A done
frame  6: wave B spawns enemy 1
frame  7: wave B spawns enemy 2
frame  8: wave B done
frame  8: running two waves in parallel
frame  8: left spawns enemy 1
frame  8: right spawns enemy 1
frame 10: left spawns enemy 2
frame 10: right spawns enemy 2
frame 12: left done
frame 12: right spawns enemy 3
frame 14: right done
frame 14: all done
```

There is no built-in "await all" or "await any". You can build them with a counter and a signal, as the larger example in [section 35](#35-a-larger-example-a-turn-based-combat-simulator) does, or by awaiting one coroutine after another when the order does not matter (the slowest one decides the total time).

### `await` pitfalls

- **The object may be freed while the function waits.** If a node awaits a timer and is freed in the meantime, the coroutine is dropped silently: no error, and the code after the `await` never runs. Anything you planned to do after the `await` does not happen, and anything you hold in local variables may be invalid: check `is_instance_valid()` after awaiting.
- **A signal that is never emitted** leaves the coroutine suspended forever. That is a memory leak and the code after it never runs. Add a timeout if the signal might not come.
- **`await` in `_ready()` delays the rest of `_ready()`**, but the node still counts as ready: the `ready` signal has already been emitted and `_process` starts running. Code that expects initialization to be complete may run first.
- **Awaiting inside a loop over a collection**: the collection may change while you wait.
- **Return values**: a coroutine declared `-> int` returns its value to `await`; the caller must use `await` to get it (the analyzer enforces it when it can see the function; through a `Callable` or an untyped object it cannot, and you get a function-state object instead of the value).
- `await` cannot be used in a **lambda passed somewhere that does not await it** (for example as a `sort_custom` comparator): the code after the `await` runs later, out of context.
- `yield` from Godot 3 no longer exists; `yield(obj, "signal")` becomes `await obj.signal`.

---

## 25. Annotations

**Annotations** are special tokens that start with `@` and modify how the script, a variable or a function is treated. They replace the keywords of Godot 3 (`export`, `onready`, `tool`, `remote`, `master`, ...). An annotation is written on the line before the declaration or on the same line.

| Annotation | Applies to | Effect |
|---|---|---|
| `@tool` | script (first line) | run the script in the editor ([section 27](#27-tool-scripts)) |
| `@icon("res://icon.svg")` | script | icon of the `class_name` class in the editor |
| `@static_unload` | script | allow the script to be unloaded with its static variables ([section 19](#19-static-variables-and-static-functions)) |
| `@abstract` | class, method | abstract class or method (4.5+, [section 20](#20-abstract-classes-and-methods)) |
| `@onready` | member variable | initialize just before `_ready()` |
| `@export` and `@export_*` | member variable | show in the inspector and save with the scene/resource ([section 26](#26-exports-in-depth)) |
| `@export_category`, `@export_group`, `@export_subgroup` | (stand alone) | organize exported properties |
| `@export_tool_button` | `Callable` member | a button in the inspector (4.4+) |
| `@export_storage` | member variable | save without showing in the inspector (4.3+) |
| `@rpc(...)` | method | allow remote calls in multiplayer |
| `@warning_ignore("name", ...)` | next statement or declaration | silence warnings for it |
| `@warning_ignore_start("name", ...)` / `@warning_ignore_restore("name", ...)` | region of lines | silence warnings for a region (4.4+) |

### `@onready`

```gdscript
extends Control

@onready var label: Label = $Panel/Label            # resolved just before _ready()
@onready var start_text: String = label.text        # can use other @onready variables above it
@onready var button: Button = %StartButton         # %UniqueName (guide 02)
```

`@onready` variables are assigned in declaration order immediately before `_ready()` runs, when the node's children exist. Rules:

- Use them only in `Node` scripts (the annotation does nothing useful elsewhere).
- Combining `@onready` with `@export` is a mistake: the exported value loaded from the scene is overwritten by the `@onready` initializer. The analyzer reports it as an error by default (`ONREADY_WITH_EXPORT`).
- A plain `var label: Label = $Label` (without `@onready`) runs when the node is *created*, before it has children: `get_node()` fails. The `GET_NODE_DEFAULT_WITHOUT_ONREADY` warning (an error by default) catches this.
- **New in 4.8:** the `ONREADY_WITH_CAST` warning. Writing `@onready var b := $Button as Button` silently gives `null` when the node is not a `Button` (or is missing), which you notice much later. The warning ("`as` will silently return `null` if the type of `$Button` is wrong. Prefer assigning the node directly to an explicitly typed variable to get an error in such cases.") suggests the typed declaration `@onready var b: Button = $Button`, which fails loudly at the line where the node is fetched. It is reported for `$Path as Type` initializers of `@onready` variables (not for `get_node("Path") as Type`).

### `@warning_ignore`, `@warning_ignore_start`, `@warning_ignore_restore`

```gdscript
@warning_ignore("integer_division")
var half: int = total / 2

@warning_ignore("unused_parameter")
func callback(event: InputEvent) -> void:      # covers the declaration (the parameter), not the body
	pass

@warning_ignore_start("unsafe_method_access", "unsafe_property_access")
func dynamic_code(thing: Variant) -> void:
	thing.do_something()
	thing.value = 3
@warning_ignore_restore("unsafe_method_access", "unsafe_property_access")
```

Warning names are the lower-case versions of the codes shown in the editor (`UNUSED_VARIABLE` → `"unused_variable"`). `@warning_ignore` affects only the next statement or declaration: on a function it covers the declaration line (parameters), **not** the statements in the body. The `_start`/`_restore` pair (Godot 4.4+) covers every line between them. [Section 29](#29-warnings) shows both in a runnable example, plus the project-wide alternatives (warning levels and per-directory rules).

### `@rpc`

`@rpc` marks a method that may be called over the network with `rpc()` / `rpc_id()`. Its arguments, in any order: who may call it (`"authority"` default, or `"any_peer"`), whether it also runs locally (`"call_remote"` default, or `"call_local"`), the transfer mode (`"reliable"` default, `"unreliable"`, `"unreliable_ordered"`) and a channel number (`0` default).

```gdscript
@rpc("any_peer", "call_local", "reliable")
func send_chat(text: String) -> void:
	print(multiplayer.get_remote_sender_id(), ": ", text)

func _on_send_pressed() -> void:
	send_chat.rpc(%Input.text)       # call it on every peer (and locally, because of call_local)
```

The high-level multiplayer API is explained in [guide 12](12-networking-multiplayer-and-threads.md).

### `@icon`

`@icon("res://icons/enemy.svg")` sets the icon shown in the scene tree and in the "Create New Node" dialog for a `class_name` class. It must be a constant string path; SVG icons at 16×16 work best because they follow the editor scale.

---

## 26. Exports in depth

`@export` makes a member variable a **property visible in the inspector** whose value is **saved** in the scene (`.tscn`) or resource (`.tres`) that uses the script. It is the bridge between code and level design: a designer can tune `speed` per enemy instance without touching code. The variable must have a type (explicit, or inferred from a constant initializer) that the inspector can edit.

What "saved" means is easiest to see in a file. The script below declares one property of each common export kind; the main script builds a scene with it, changes some values and saves the scene as text, and then prints the property list as the inspector sees it.

```ini
; file: exports/project.godot
config_version=5

[application]
config/name="G03 Exports"

[layer_names]
2d_physics/layer_1="world"
2d_physics/layer_2="player"
2d_physics/layer_3="enemies"
```

```gdscript
# file: exports/enemy_config.gd
class_name EnemyConfig
extends Node2D

enum Kind { GRUNT, ARCHER, BOSS }

@export_category("Enemy")                    # a top-level heading (like a class name) in the inspector

@export var display_name: String = "Grunt"   # basic export; the type decides the editor
@export var kind: Kind = Kind.GRUNT          # enum: drop-down
@export var target: Node2D                   # a node reference (stored as a NodePath in the scene)
@export var portrait: Texture2D              # any Resource type: resource picker
@export var loot: Array[String] = ["coin"]   # typed array: list editor with String items
@export var drops: Dictionary[String, int] = {"coin": 3}   # typed dictionary (4.4+)

@export_group("Stats")                       # a foldable group; ends at the next group
@export_range(1, 500) var max_hp: int = 100
@export_range(0.0, 10.0, 0.5, "suffix:m/s") var speed: float = 2.5
@export_range(-180, 180, 1, "radians_as_degrees") var facing: float = 0.0
@export_range(0, 100, 1, "or_greater", "hide_control") var armor: int = 0
@export_exp_easing var fall_off: float = 1.0

@export_subgroup("Flags")                    # a group inside the current group
@export_flags("Fire", "Water", "Earth", "Wind") var elements: int = 0
@export_flags("Small:1", "Big:4") var sizes: int = 0    # explicit bit values
@export_flags_2d_physics var collides_with: int = 1      # uses the layer names from project settings

@export_group("Text and files")
@export_multiline var description: String = ""
@export_placeholder("Enter a tag") var tag: String = ""
@export_enum("Easy", "Normal", "Hard") var difficulty: int = 1      # int with string labels
@export_enum("red", "green") var team: String = "red"               # String with fixed choices
@export_file("*.json") var data_file: String = ""                   # res:// path (stored as a UID if the file has one)
@export_file_path("*.json") var data_path: String = ""              # 4.5+: always stores a plain path
@export_dir var folder: String = ""
@export_global_file("*.png") var external_png: String = ""          # absolute path on disk (tools)

@export_group("")                            # ends the group: following properties are ungrouped
@export_color_no_alpha var tint: Color = Color.WHITE
@export_node_path("Sprite2D", "AnimatedSprite2D") var sprite_path: NodePath
@export_custom(PROPERTY_HINT_RANGE, "0,1,0.01") var custom_ratio: float = 0.5
@export_storage var internal_state: int = 0  # saved, but not shown in the inspector
var not_exported: int = 7                    # not saved, not shown
```

```gdscript
# file: exports/make_scene.gd
extends SceneTree

const HINTS := {
	PROPERTY_HINT_NONE: "NONE", PROPERTY_HINT_RANGE: "RANGE", PROPERTY_HINT_ENUM: "ENUM",
	PROPERTY_HINT_EXP_EASING: "EXP_EASING", PROPERTY_HINT_FLAGS: "FLAGS",
	PROPERTY_HINT_LAYERS_2D_PHYSICS: "LAYERS_2D_PHYSICS", PROPERTY_HINT_FILE: "FILE",
	PROPERTY_HINT_FILE_PATH: "FILE_PATH", PROPERTY_HINT_DIR: "DIR", PROPERTY_HINT_GLOBAL_FILE: "GLOBAL_FILE",
	PROPERTY_HINT_MULTILINE_TEXT: "MULTILINE_TEXT", PROPERTY_HINT_PLACEHOLDER_TEXT: "PLACEHOLDER_TEXT",
	PROPERTY_HINT_COLOR_NO_ALPHA: "COLOR_NO_ALPHA", PROPERTY_HINT_NODE_PATH_VALID_TYPES: "NODE_PATH_VALID_TYPES",
	PROPERTY_HINT_NODE_TYPE: "NODE_TYPE", PROPERTY_HINT_RESOURCE_TYPE: "RESOURCE_TYPE",
	PROPERTY_HINT_TYPE_STRING: "TYPE_STRING", PROPERTY_HINT_DICTIONARY_TYPE: "DICTIONARY_TYPE",
	PROPERTY_HINT_ARRAY_TYPE: "ARRAY_TYPE",
}

func _init() -> void:
	var root := Node2D.new()
	root.name = "Level"
	var target := Node2D.new()
	target.name = "Player"
	root.add_child(target)
	var enemy := EnemyConfig.new()
	enemy.name = "Enemy"
	root.add_child(enemy)
	enemy.owner = root                       # owner = saved as part of the scene
	target.owner = root
	enemy.display_name = "Archer Bob"
	enemy.kind = EnemyConfig.Kind.ARCHER
	enemy.target = target
	enemy.max_hp = 250
	enemy.elements = 0b0101                  # Fire + Earth
	enemy.loot.append("arrow")
	enemy.internal_state = 9
	enemy.not_exported = 99

	var packed := PackedScene.new()
	packed.pack(root)
	ResourceSaver.save(packed, "res://level.tscn")
	root.free()

	print("--- property list (script properties only) ---")
	var e2 := EnemyConfig.new()
	var started := false
	for p: Dictionary in e2.get_property_list():
		if p.name == "EnemyConfig" or p.name == "enemy_config.gd":
			started = true
		if not started:
			continue
		var flags: Array[String] = []
		if p.usage & PROPERTY_USAGE_CATEGORY: flags.append("CATEGORY")
		if p.usage & PROPERTY_USAGE_GROUP: flags.append("GROUP")
		if p.usage & PROPERTY_USAGE_SUBGROUP: flags.append("SUBGROUP")
		if p.usage & PROPERTY_USAGE_EDITOR: flags.append("EDITOR")
		if p.usage & PROPERTY_USAGE_STORAGE: flags.append("STORAGE")
		print("%-16s %-11s %-21s %-26s %s" % [p.name, type_string(p.type), HINTS.get(p.hint, str(p.hint)),
				'"' + p.hint_string + '"', "|".join(flags)])
	e2.free()
	quit()
```

```console
$ cd exports
$ (godot --headless --import; true) > /dev/null 2>&1
$ godot --headless --no-header --script make_scene.gd
--- property list (script properties only) ---
enemy_config.gd  Nil         NONE                  "res://enemy_config.gd"    CATEGORY
Enemy            Nil         NONE                  ""                         CATEGORY
display_name     String      NONE                  ""                         EDITOR|STORAGE
kind             int         ENUM                  "Grunt:0,Archer:1,Boss:2"  EDITOR|STORAGE
target           Object      NODE_TYPE             "Node2D"                   EDITOR|STORAGE
portrait         Object      RESOURCE_TYPE         "Texture2D"                EDITOR|STORAGE
loot             Array       TYPE_STRING           "4:"                       EDITOR|STORAGE
drops            Dictionary  TYPE_STRING           "4:;2:"                    EDITOR|STORAGE
Stats            Nil         NONE                  ""                         GROUP
max_hp           int         RANGE                 "1.0,500.0"                EDITOR|STORAGE
speed            float       RANGE                 "0.0,10.0,0.5,suffix:m/s"  EDITOR|STORAGE
facing           float       RANGE                 "-180.0,180.0,1.0,radians_as_degrees" EDITOR|STORAGE
armor            int         RANGE                 "0.0,100.0,1.0,or_greater,hide_control" EDITOR|STORAGE
fall_off         float       EXP_EASING            ""                         EDITOR|STORAGE
Flags            Nil         NONE                  ""                         SUBGROUP
elements         int         FLAGS                 "Fire,Water,Earth,Wind"    EDITOR|STORAGE
sizes            int         FLAGS                 "Small:1,Big:4"            EDITOR|STORAGE
collides_with    int         LAYERS_2D_PHYSICS     ""                         EDITOR|STORAGE
Text and files   Nil         NONE                  ""                         GROUP
description      String      MULTILINE_TEXT        ""                         EDITOR|STORAGE
tag              String      PLACEHOLDER_TEXT      "Enter a tag"              EDITOR|STORAGE
difficulty       int         ENUM                  "Easy,Normal,Hard"         EDITOR|STORAGE
team             String      ENUM                  "red,green"                EDITOR|STORAGE
data_file        String      FILE                  "*.json"                   EDITOR|STORAGE
data_path        String      FILE_PATH             "*.json"                   EDITOR|STORAGE
folder           String      DIR                   ""                         EDITOR|STORAGE
external_png     String      GLOBAL_FILE           "*.png"                    EDITOR|STORAGE
                 Nil         NONE                  ""                         GROUP
tint             Color       COLOR_NO_ALPHA        ""                         EDITOR|STORAGE
sprite_path      NodePath    NODE_PATH_VALID_TYPES "Sprite2D,AnimatedSprite2D" EDITOR|STORAGE
custom_ratio     float       RANGE                 "0,1,0.01"                 EDITOR|STORAGE
internal_state   int         NONE                  ""                         STORAGE
not_exported     int         NONE                  ""
$ cat level.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://enemy_config.gd" id="<any>"]

[node name="Level" type="Node2D" unique_id=<any>]

[node name="Player" type="Node2D" parent="." unique_id=<any>]

[node name="Enemy" type="Node2D" parent="." unique_id=<any> node_paths=PackedStringArray("target")]
script = ExtResource("<any>")
display_name = "Archer Bob"
kind = 1
target = NodePath("../Player")
loot = Array[String](["coin", "arrow"])
max_hp = 250
elements = 5
internal_state = 9
```

What the two outputs teach:

- **Only values that differ from the default are saved** in the `.tscn` (`display_name`, `kind`, `max_hp`, `elements`, `loot`, `internal_state`). A property left at its default is not written; if you later change the default in the script, every instance that never overrode it gets the new value.
- `@export_storage` (`internal_state`) is saved but has no `EDITOR` usage flag, so the inspector does not show it. `not_exported` is not saved at all.
- `target` is a `Node2D` export: the scene stores it as a **`NodePath`** (`NodePath("../Player")`) and resolves it when the scene is instantiated. Node exports only work in node scripts, inside scenes.
- Each `@export_*` annotation is just a **property hint** and **hint string** (the third and fourth columns). `@export_custom(hint, hint_string, usage)` gives direct access to them, for hints that have no dedicated annotation.
- Categories, groups and subgroups are pseudo-properties with the `CATEGORY`/`GROUP`/`SUBGROUP` usage; a group's hint string is a **prefix** if you give one: `@export_group("Stats", "stat_")` puts the following properties whose names start with `stat_` into the group, stops at the first property without the prefix, and hides the prefix in the inspector (`stat_speed` is shown as *Speed*).
- Resource types use `RESOURCE_TYPE` and nodes `NODE_TYPE`. Typed arrays and dictionaries use `TYPE_STRING` with the element types encoded as numbers (`"4:"` means elements of `Variant.Type` 4, `String`; `"4:;2:"` means `String` keys and `int` values).
- Scenes saved by Godot 4.8 give every node a random `unique_id` (used to keep track of nodes when scenes are refactored) and every external resource a generated `id`; they change from run to run, hence the `<any>` in the output above. Scene files are explained in [guide 04](04-resources-data-and-saving.md).
- The empty `drops` dictionary and the other properties left at their default values were not written.

### Export annotations reference

| Annotation | Type | Inspector |
|---|---|---|
| `@export` | any editable type | the default editor for the type |
| `@export_range(min, max, step = 1, extra...)` | `int`, `float` | slider/spin box. Extras: `"or_greater"`, `"or_less"`, `"exp"`, `"hide_control"` (4.6+; hides the slider or arrows, keeping the number field), `"prefer_slider"`, `"radians_as_degrees"`, `"degrees"`, `"suffix:px"` |
| `@export_exp_easing(hints...)` | `float` | an easing curve; hints `"attenuation"`, `"positive_only"` |
| `@export_enum("A", "B:5", ...)` | `int` or `String` | a drop-down; `int` stores the index or the explicit value |
| `@export_flags("A", "B", "C:8", ...)` | `int` | check boxes for bits |
| `@export_flags_2d_physics`, `_2d_render`, `_2d_navigation`, `_3d_physics`, `_3d_render`, `_3d_navigation`, `_avoidance` | `int` | layer grids with the names from **Project Settings > Layer Names** |
| `@export_file(filters...)` | `String` (or `Array[String]`/`PackedStringArray`) | a file picker in `res://`; stores a `uid://` path when the file has a UID |
| `@export_file_path(filters...)` | `String` | same picker, but always stores the plain `res://` path (4.5+) |
| `@export_dir` | `String` | a folder picker in `res://` |
| `@export_global_file(filters...)`, `@export_global_dir` | `String` | pickers for the whole file system (for tools; exported games cannot rely on those paths) |
| `@export_multiline(hint = "")` | `String` (also arrays and dictionaries of strings) | a multi-line text box |
| `@export_placeholder("text")` | `String` | a line edit with placeholder text |
| `@export_color_no_alpha` | `Color` | a color picker without alpha |
| `@export_node_path("Type", ...)` | `NodePath` | a node picker limited to those types |
| `@export_custom(hint, hint_string, usage = DEFAULT)` | any | raw hint (4.3+) |
| `@export_storage` | any | saved, not shown (4.3+) |
| `@export_category("Name")`, `@export_group("Name", "prefix")`, `@export_subgroup("Name", "prefix")` | - | inspector sections; `@export_group("")` ends the group |
| `@export_tool_button("Text", "Icon")` | `Callable` | a button (4.4+, needs `@tool`, see below) |

Exported **arrays** and **dictionaries** can use the hint annotations for their elements: `@export_range(0, 10) var levels: Array[int]` gives each element a 0..10 range, `@export_file("*.png") var images: Array[String]` gives each element a file picker.

Exported **custom resources** are the main way to build data assets (item databases, stats). That is covered in [guide 04](04-resources-data-and-saving.md).

---

## 27. Tool scripts

A script with `@tool` on its first line runs **in the editor** as well as in the game: its `_ready`, `_process`, `_draw`, setters and so on execute while you edit the scene. This is how you make nodes that preview themselves, validate their configuration, or draw gizmos. Editor plugins (`EditorPlugin`, inspector plugins, docks) also need `@tool` and are covered in [guide 13](13-csharp-gdextension-and-editor-plugins.md).

```gdscript
# file: exports/spinner.gd
@tool
class_name Spinner
extends Node2D

@export_range(0.0, 10.0) var turns_per_second: float = 1.0
@export var color: Color = Color.ORANGE:
	set(value):
		color = value
		queue_redraw()                       # redraw in the editor when the inspector changes it

@export_tool_button("Reset rotation", "Reload") var reset_button: Callable = reset_rotation

func _process(delta: float) -> void:
	if Engine.is_editor_hint():
		return                               # do not spin while editing
	rotation += TAU * turns_per_second * delta

func _draw() -> void:
	draw_rect(Rect2(-16, -16, 32, 32), color)

func reset_rotation() -> void:
	rotation = 0.0
	print("rotation reset")

func _get_configuration_warnings() -> PackedStringArray:
	if turns_per_second == 0.0:
		return ["The spinner does not spin. Set turns_per_second above 0."]
	return []
```

```gdscript
# file: exports/test_spinner.gd
extends SceneTree

func _init() -> void:
	var s := Spinner.new()
	s.turns_per_second = 0.0
	print("warnings: ", s._get_configuration_warnings())
	for p: Dictionary in s.get_property_list():
		if p.name == "reset_button":
			print("reset_button: hint=", p.hint == PROPERTY_HINT_TOOL_BUTTON, " hint_string=", p.hint_string)
	s.rotation = 1.0
	s.reset_button.call()                    # what the inspector button does
	print("is editor hint: ", Engine.is_editor_hint())
	s.free()
	quit()
```

```console
$ cd exports
$ (godot --headless --import; true) > /dev/null 2>&1
$ godot --headless --no-header --script test_spinner.gd
warnings: ["The spinner does not spin. Set turns_per_second above 0."]
reset_button: hint=true hint_string=Reset rotation,Reload
rotation reset
is editor hint: false
```

Rules for tool scripts:

- `Engine.is_editor_hint()` is `true` when the code runs inside the editor. Use it to separate editor-only behavior from game behavior.
- **Everything the script touches in the editor is real**: freeing nodes, changing properties or writing files modifies the edited scene or the project. A bug in a tool script can corrupt a scene; use version control.
- Other scripts a tool script calls must also be `@tool` to run in the editor (the `MISSING_TOOL` warning flags a tool script that extends a non-tool script).
- After changing a tool script, the editor reloads it; sometimes you must reopen the scene (**Scene > Reload Saved Scene**) to see the change.
- `@export_tool_button` (Godot 4.4+) needs a `@tool` script. The `Callable` may be a method or a lambda. The second argument is the name of an editor icon (from the editor theme, like `"Reload"` or `"Play"`).
- `_get_configuration_warnings()` returns the messages shown as a yellow warning triangle next to the node in the Scene dock; call `update_configuration_warnings()` when they may have changed.

---

## 28. Errors, assertions and printing

GDScript has **no exceptions**: there is no `try`/`catch`/`throw`. Problems surface in three different ways, and it helps to recognize each one by its output.

### 1. Parse errors: the script does not load

Syntax errors, type errors the analyzer can prove, unknown identifiers, and warnings configured as errors stop the **whole script** from loading. They are printed as `SCRIPT ERROR: Parse Error: ...` with the file and line, followed by `Failed to load script`. In the editor they appear in the script editor's error panel, underlined at the exact position (new in 4.8: the editor underlines the exact span of the error or warning rather than only marking the line).

```gdscript
# file: lang/parse_errors.gd
extends SceneTree

func _init() -> void:
	var count: int = 0
	count += "one"
	print(undefined_name)
	if count > 0
		print("missing colon above")
	quit()
```

```console
$ cd lang
$ godot --headless --no-header --check-only --script parse_errors.gd
SCRIPT ERROR: Parse Error: Expected ":" after "if" condition, found "Newline" instead.
          at: GDScript::reload (res://parse_errors.gd:8)
ERROR: Failed to load script "res://parse_errors.gd" with error "Parse error".
   at: load (modules/gdscript/gdscript_resource_format.cpp:50)
```

Only the first **syntax** error is reported here: after the missing colon the parser cannot continue, so the type error on line 5 and the unknown name on line 6 are reported only after you fix it. Type and name errors (found by the analyzer, which runs after a successful parse) are all reported together, as the `type_errors.gd` example in [section 12](#12-static-typing) showed.

### 2. Script errors at run time: the current function stops

A runtime error inside GDScript (calling a method on `null`, a missing dictionary key, an out-of-bounds index, a failed type check) prints `SCRIPT ERROR:` with a GDScript backtrace and **aborts the function where it happened**. The *caller* continues, receiving the default value of the return type (or `null`). In the editor, the debugger stops at the error instead ([section 33](#33-debugging-gdscript)).

```gdscript
# file: lang/runtime_errors.gd
extends SceneTree

func load_level(index: int) -> int:
	var levels: Array[int] = [10, 20, 30]
	print("loading level ", index)
	var size := levels[index]          # out of bounds for index 5
	print("level size ", size)         # not reached
	return size

func _init() -> void:
	var a := load_level(1)
	var b := load_level(5)
	print("caller continues: a = ", a, ", b = ", b)
	var node: Node = null
	node.get_name()                    # aborts _init: quit() below is never called
	quit()
```

```console
$ cd lang
$ godot --headless --no-header --quit-after 1 --script runtime_errors.gd
loading level 1
level size 20
loading level 5
SCRIPT ERROR: Out of bounds get index '5' (on base: 'Array[int]')
          at: load_level (res://runtime_errors.gd:7)
          GDScript backtrace (most recent call first):
              [0] load_level (res://runtime_errors.gd:7)
              [1] _init (res://runtime_errors.gd:13)
caller continues: a = 20, b = 0
SCRIPT ERROR: Cannot call method 'get_name' on a null value.
          at: _init (res://runtime_errors.gd:16)
          GDScript backtrace (most recent call first):
              [0] _init (res://runtime_errors.gd:16)
```

This "continue with a default value" behavior is the opposite of an exception: the program does not stop, but it now runs with wrong data (`b = 0`). Treat every `SCRIPT ERROR` as a bug to fix, not as something to handle.

### 3. Engine errors: the call fails, the script goes on

Errors detected inside engine (C++) methods are printed as `ERROR: message` with the C++ function and file (`at: push_back (core/variant/array.cpp:281)`) and, in debug builds, the GDScript backtrace. The engine method returns a default or error value and **the script continues** normally. You saw this for read-only arrays and typed arrays. Many engine methods return an `Error` code that you should check:

```gdscript
# file: lang/error_codes.gd
extends SceneTree

func save_text(path: String, text: String) -> Error:
	var file := FileAccess.open(path, FileAccess.WRITE)
	if file == null:
		return FileAccess.get_open_error()       # why open() failed
	file.store_string(text)
	return OK

func _init() -> void:
	var err := save_text("user://notes.txt", "hello")
	print("save to user://: ", error_string(err), " (", err, ")")
	err = save_text("res://no/such/dir/notes.txt", "hello")
	print("save to a missing folder: ", error_string(err), " (", err, ")")
	var json := JSON.new()
	err = json.parse("{\"a\": 1,, }")
	if err != OK:
		print("JSON error at line ", json.get_error_line(), ": ", json.get_error_message())
	quit()
```

```console
$ cd lang
$ godot --headless --no-header --script error_codes.gd
save to user://: OK (0)
save to a missing folder: File not found (7)
JSON error at line 0: Expected key
```

`Error` is a global enum (`OK = 0`, `FAILED`, `ERR_FILE_NOT_FOUND`, `ERR_CANT_OPEN`, `ERR_INVALID_DATA`, `ERR_PARSE_ERROR`, `ERR_BUSY`, `ERR_TIMEOUT`, ...); `error_string(err)` gives a readable name. Returning an `Error` from your own functions, like `save_text()` above, is the idiomatic way to report expected failures in GDScript. For richer results, return a small class or a `Dictionary` with `ok`, `value` and `error` fields.

### Reporting your own errors

| Function | Prints | Use for |
|---|---|---|
| `push_error(...)` | `ERROR: message` + backtrace to stderr; also listed in the editor's **Debugger > Errors** tab | something went wrong; the program continues |
| `push_warning(...)` | `WARNING: message` + backtrace | something suspicious |
| `printerr(...)` | the message to stderr, nothing else | plain error output for command-line tools |
| `assert(cond, "message")` | stops with `Assertion failed` if `cond` is false, **only in debug builds** | checking assumptions during development |

```gdscript
# file: lang/report.gd
extends SceneTree

func set_volume(value: float) -> void:
	if value < 0.0 or value > 1.0:
		push_warning("volume %s out of range, clamping" % value)
		value = clampf(value, 0.0, 1.0)
	print("volume = ", value)

func divide(a: int, b: int) -> int:
	assert(b != 0, "divide() called with b == 0")
	return a / b

func _init() -> void:
	set_volume(1.5)
	push_error("could not find save slot ", 3)
	printerr("plain stderr line")
	print(divide(10, 2))
	print(divide(1, 0))
	print("after the failed assert")
	quit()
```

```console
$ cd lang
$ godot --headless --no-header --quit-after 1 --script report.gd
WARNING: volume 1.5 out of range, clamping
     at: push_warning (core/variant/variant_utility.cpp:1034)
     GDScript backtrace (most recent call first):
         [0] set_volume (res://report.gd:6)
         [1] _init (res://report.gd:15)
volume = 1.0
ERROR: could not find save slot 3
   at: push_error (core/variant/variant_utility.cpp:1024)
   GDScript backtrace (most recent call first):
       [0] _init (res://report.gd:16)
plain stderr line
5
SCRIPT ERROR: Assertion failed: divide() called with b == 0
          at: divide (res://report.gd:11)
          GDScript backtrace (most recent call first):
              [0] divide (res://report.gd:11)
              [1] _init (res://report.gd:19)
0
after the failed assert
```

A failed `assert` behaves like a script error: the function stops (and in the editor, the debugger breaks). The important property of `assert` is that **in release exports it is removed completely, including the expression**: never put code with side effects inside it (`assert(inventory.remove(item))` would not remove anything in the release build). The analyzer warns about asserts that are always true or always false (`ASSERT_ALWAYS_TRUE`, `ASSERT_ALWAYS_FALSE`).

### Printing

| Function | Behavior |
|---|---|
| `print(a, b, ...)` | converts each argument with `str()` and concatenates them **without separators**, then a newline |
| `prints(a, b, ...)` | separated by spaces |
| `printt(a, b, ...)` | separated by tabs |
| `printraw(...)` | no newline at the end |
| `print_rich(...)` | interprets BBCode (`[b]`, `[color=red]`, `[url]`...): colors in the editor Output panel, ANSI colors in a terminal |
| `printerr(...)` | to standard error |
| `print_verbose(...)` | only when the engine runs with `--verbose` (or the verbose stdout project setting) |
| `print_debug(...)` | like `print`, plus the caller's file, line and function ([section 33](#33-debugging-gdscript)) |
| `print_stack()` | prints the current GDScript call stack |

```gdscript
# file: lang/printing.gd
extends SceneTree

func _init() -> void:
	print("a", 1, true, [2])
	prints("a", 1, true, [2])
	printt("a", 1, true, [2])
	printraw("no newline", "\n")
	print_verbose("only with --verbose")
	print_rich("[b]bold[/b] and [color=red]red[/color]")
	var obj := RefCounted.new()
	print(obj)                       # objects without _to_string(): class and instance ID
	print(str(1.0 / 3.0), " ", var_to_str(1.0 / 3.0), " ", JSON.stringify({"a": [1, 2]}))
	quit()
```

```console
$ cd lang
$ godot --headless --no-header --script printing.gd | cat -v
a1true[2]
a 1 true [2]
a	1	true	[2]
no newline
^[[1mbold^[[22m and ^[[91mred^[[39m^[[0m
<RefCounted#<any>>
0.33333333333333 0.3333333333333333 {"a":[1,2]}
```

`cat -v` shows the ANSI escape codes that `print_rich()` emits for the terminal (`^[[1m` for bold, `^[[31m` for red). The object ID (`<RefCounted#...>`) differs on every run. Printing has a cost: thousands of `print()` calls per frame slow a game down, especially with the editor's Output panel open. Remove debug prints or guard them with `if OS.is_debug_build():`.

### `breakpoint`

The `breakpoint` keyword stops the debugger at that line, like a breakpoint set in the editor, but written in code (useful in a rarely-reached branch). When no debugger is attached (a release build, or `godot` without `-d`), it does nothing.

---

## 29. Warnings

Warnings are problems that do not stop the script from running but are probably bugs or bad style: an unused variable, an integer division, a shadowed name, a line with no effect. The analyzer produces them while parsing. Each warning has a **code** (`UNUSED_VARIABLE`), a **level** (ignore, warn, error) set in the project settings, and can be silenced locally with `@warning_ignore`.

### Where warnings appear

- **In the editor**: in the script editor's bottom bar (the yellow warning count, click it to expand the list), underlined in the code (exact positions are new in 4.8), and in the **Debugger > Errors** tab when the game runs.
- **Through the language server (LSP)** that the editor runs, which is how external editors (VS Code and others) show them ([section 33](#33-debugging-gdscript)).
- **On the command line**, warnings are not printed when a script runs normally. They are printed only when they are configured as errors (they then make loading fail, as `SCRIPT ERROR: Parse Error: ... (Warning treated as error.)`).

To show real warnings from the command line, the next example talks to the editor's language server. It starts the editor headless with an LSP port (the editor is needed: the language server is part of it), opens files through the LSP protocol and prints the diagnostics the server publishes. It is also a handy way to lint a project in CI.

```python
# file: warn/tools/lsp_check.py
"""Print the GDScript errors and warnings of some files, using Godot's language server.
Usage: python3 lsp_check.py PORT FILE...   (with `godot --headless -e --lsp-port PORT` running)"""
import json, pathlib, socket, sys, time

port, files = int(sys.argv[1]), sys.argv[2:]
for _ in range(240):                       # wait for the editor to start (up to 2 minutes)
    try:
        sock = socket.create_connection(("127.0.0.1", port))
        break
    except OSError:
        time.sleep(0.5)
buf = b""

def send(msg: dict) -> None:
    data = json.dumps(msg).encode()
    sock.sendall(b"Content-Length: %d\r\n\r\n" % len(data) + data)

def receive(timeout: float):
    global buf
    sock.settimeout(timeout)
    while True:
        if b"\r\n\r\n" in buf:
            header, rest = buf.split(b"\r\n\r\n", 1)
            length = int(header.split(b":")[1])
            if len(rest) >= length:
                buf = rest[length:]
                return json.loads(rest[:length])
        try:
            chunk = sock.recv(65536)
        except socket.timeout:
            return None
        if not chunk:
            return None
        buf += chunk

root = pathlib.Path.cwd()
send({"jsonrpc": "2.0", "id": 1, "method": "initialize",
      "params": {"processId": None, "rootUri": root.as_uri(), "capabilities": {}}})
while (m := receive(60)) is not None and m.get("id") != 1:
    pass
send({"jsonrpc": "2.0", "method": "initialized", "params": {}})
for name in files:
    path = root / name
    send({"jsonrpc": "2.0", "method": "textDocument/didOpen", "params": {"textDocument": {
        "uri": path.as_uri(), "languageId": "gdscript", "version": 1, "text": path.read_text()}}})

results, deadline = {}, time.time() + 30
while time.time() < deadline and len(results) < len(files):
    m = receive(5)
    if m and m.get("method") == "textDocument/publishDiagnostics":
        results[m["params"]["uri"]] = m["params"]["diagnostics"]
severity = {1: "error", 2: "warning", 3: "info", 4: "hint"}
for uri, diags in sorted(results.items()):
    for d in sorted(diags, key=lambda d: (d["range"]["start"]["line"], d["range"]["start"]["character"])):
        start = d["range"]["start"]
        code = f' [{d["code"]}]' if d.get("code") else ""
        print(f'{pathlib.Path(uri).name}:{start["line"] + 1}:{start["character"] + 1}: '
              f'{severity[d["severity"]]}: {d["message"]}{code}')
```

```ini
; file: warn/project.godot
config_version=5

[application]
config/name="G03 Warnings"
```

```gdscript
# file: warn/player.gd
extends Node2D

"""Python-style docstrings are just strings: a standalone expression (4.8 warns)."""

signal never_emitted

enum Mode { WALK, RUN }

var mode: Mode
@onready var label := $Label as Label          # 4.8: ONREADY_WITH_CAST
@onready var button: Button = $Button          # the recommended form: no warning

func attack(target: Node2D, power: int) -> int:
	var half := power / 2                      # INTEGER_DIVISION
	var unused := 3                            # UNUSED_VARIABLE
	var position := Vector2.ZERO               # SHADOWED_VARIABLE_BASE_CLASS
	mode = 1                                   # INT_AS_ENUM_WITHOUT_CAST
	half if power > 0 else 0                   # STANDALONE_TERNARY
	var trail := Line2D.new()
	trail.points.append(Vector2.ONE)           # CONFUSABLE_TEMPORARY_MODIFICATION (section 11)
	trail.free()
	return half
	print("never")                             # UNREACHABLE_CODE
```

```console
$ cd warn
$ godot --headless -e --lsp-port 57030 > /dev/null 2>&1 &
$ python3 tools/lsp_check.py 57030 player.gd
player.gd:4:1: warning: Standalone expression (the line may have no effect). [STANDALONE_EXPRESSION]
player.gd:6:8: warning: The signal "never_emitted" is declared but never explicitly used in the class. [UNUSED_SIGNAL]
player.gd:11:23: warning: "as" will silently return "null" if the type of "$Label" is wrong. Prefer assigning the node directly to an explicitly typed variable to get an error in such cases. [ONREADY_WITH_CAST]
player.gd:14:13: warning: The parameter "target" is never used in the function "attack()". If this is intended, prefix it with an underscore: "_target". [UNUSED_PARAMETER]
player.gd:15:14: warning: Integer division. Decimal part will be discarded. [INTEGER_DIVISION]
player.gd:16:2: warning: The local variable "unused" is declared but never used in the block. If this is intended, prefix it with an underscore: "_unused". [UNUSED_VARIABLE]
player.gd:17:2: warning: The local variable "position" is declared but never used in the block. If this is intended, prefix it with an underscore: "_position". [UNUSED_VARIABLE]
player.gd:17:6: warning: The local variable "position" is shadowing an already-declared property in the base class "Node2D". [SHADOWED_VARIABLE_BASE_CLASS]
player.gd:18:9: warning: Integer used when an enum value is expected. If this is intended, cast the integer to the enum type using the "as" keyword. [INT_AS_ENUM_WITHOUT_CAST]
player.gd:19:2: warning: Standalone ternary operator (the return value is being discarded). [STANDALONE_TERNARY]
player.gd:21:2: warning: The built-in property "points" will not be modified as a result of calling the method "append()". Consider assigning the desired value to the property instead, or check the "Line2D" class for a specialized API. [CONFUSABLE_TEMPORARY_MODIFICATION]
player.gd:24:2: warning: Unreachable code (statement after return) in function "attack()". [UNREACHABLE_CODE]
```

(Port 57030 is arbitrary; the editor's default LSP port is 6005.) Notice that `target` is reported as unused, and the `position` local shadows `Node2D.position`. Each message is the same text the editor shows.

### New in 4.8: strings used as comments

Godot 4.7 and earlier silently accepted a string literal on its own line, and many people used `"""..."""` blocks as Python-style docstrings or multi-line comments. Godot 4.8 reports them with the existing `STANDALONE_EXPRESSION` warning, because a statement that only evaluates a value is usually a mistake. Replace them with `#` comments or `##` documentation comments ([section 30](#30-documentation-comments)). In a hurry, `@warning_ignore("standalone_expression")` silences one, or set the warning's level to *Ignore*.

### Warning levels and project settings

Each warning has a project setting `debug/gdscript/warnings/<name>` with the value `0` (ignore), `1` (warn) or `2` (error). In the editor: **Project > Project Settings**, enable **Advanced Settings**, then **Debug > GDScript**. Other settings in the same place:

| Setting | Default | Meaning |
|---|---|---|
| `debug/gdscript/warnings/enable` | `true` | turn all warnings on or off |
| `debug/gdscript/warnings/directory_rules` | `{"res://addons": 0}` | per-folder rules. `0` (*Exclude*) means scripts in that folder report no warnings at all, which is why third-party add-ons do not flood your warning list; `1` (*Include*) re-enables a subfolder of an excluded one |
| `debug/gdscript/warnings/renamed_in_godot_4_hint` | `true` | when an identifier is unknown, suggest its Godot 4 name (for code ported from Godot 3) |

A team that wants fully typed code typically turns `untyped_declaration`, `unsafe_*` and `inference_on_variant` up to warn or error. Turning a warning into an error makes the script fail to load, in the editor and in the game:

```ini
; file: warn/project.godot
config_version=5

[application]
config/name="G03 Warnings"

[debug]
gdscript/warnings/integer_division=2
gdscript/warnings/untyped_declaration=1
```

```gdscript
# file: warn/score.gd
extends RefCounted

func average(total: int, count: int) -> int:
	return total / count
```

```console
$ cd warn
$ godot --headless --no-header --check-only --script score.gd
SCRIPT ERROR: Parse Error: Integer division. Decimal part will be discarded. (Warning treated as error.)
          at: GDScript::reload (res://score.gd:5)
ERROR: Failed to load script "res://score.gd" with error "Parse error".
   at: load (modules/gdscript/gdscript_resource_format.cpp:50)
```

### All warnings

The codes, with their default level in 4.8 (W = warn, E = error, off = ignore):

| Code | Default | Reported when |
|---|---|---|
| `UNASSIGNED_VARIABLE` | W | a variable is used before it is assigned |
| `UNASSIGNED_VARIABLE_OP_ASSIGN` | W | `x += 1` on a variable never assigned |
| `UNUSED_VARIABLE` | W | a local variable is never used (prefix `_` to silence) |
| `UNUSED_LOCAL_CONSTANT` | W | a local constant is never used |
| `UNUSED_PRIVATE_CLASS_VARIABLE` | W | a member starting with `_` is never used |
| `UNUSED_PARAMETER` | W | a parameter is never used (prefix `_` to silence) |
| `UNUSED_SIGNAL` | W | a signal is declared but never used in the class |
| `SHADOWED_VARIABLE` | W | a local hides a member of the same class |
| `SHADOWED_VARIABLE_BASE_CLASS` | W | a local hides a member of a base class |
| `SHADOWED_GLOBAL_IDENTIFIER` | W | a name hides a global (a class, a function such as `print`) |
| `UNREACHABLE_CODE` | W | statements after `return`/`break`/`continue` |
| `UNREACHABLE_PATTERN` | W | a `match` pattern after a wildcard or binding |
| `STANDALONE_EXPRESSION` | W | a line that evaluates a value and does nothing with it; **4.8: includes string literals** |
| `STANDALONE_TERNARY` | W | a ternary whose result is discarded |
| `INCOMPATIBLE_TERNARY` | W | the two branches of a ternary have incompatible types |
| `UNTYPED_DECLARATION` | off | a variable, parameter or return type has no type |
| `INFERRED_DECLARATION` | off | a declaration uses `:=` (for teams that want explicit types) |
| `UNSAFE_PROPERTY_ACCESS` | off | a property is accessed on a value whose type does not declare it |
| `UNSAFE_METHOD_ACCESS` | off | the same for methods |
| `UNSAFE_CAST` | off | `as` from a `Variant` |
| `UNSAFE_CALL_ARGUMENT` | off | an argument's type is a supertype of the parameter's type |
| `UNSAFE_VOID_RETURN` | W | `return f()` in a `void` function, when `f` may return a value |
| `RETURN_VALUE_DISCARDED` | off | a function's return value is not used |
| `STATIC_CALLED_ON_INSTANCE` | W | a static function called through an instance |
| `MISSING_TOOL` | W | the base script is `@tool` but this one is not |
| `REDUNDANT_STATIC_UNLOAD` | W | `@static_unload` in a script without static variables |
| `REDUNDANT_AWAIT` | W | `await` on something that is not a coroutine or signal |
| `MISSING_AWAIT` | off | a coroutine is called without `await` |
| `ASSERT_ALWAYS_TRUE` / `ASSERT_ALWAYS_FALSE` | W | an `assert` with a constant condition |
| `INTEGER_DIVISION` | W | division of two integers |
| `NARROWING_CONVERSION` | W | a `float` is converted to `int` implicitly |
| `INT_AS_ENUM_WITHOUT_CAST` | W | an `int` is used where an enum is expected, without `as` |
| `INT_AS_ENUM_WITHOUT_MATCH` | W | an `int` constant that is not a value of the enum |
| `ENUM_VARIABLE_WITHOUT_DEFAULT` | W | an enum variable without an initializer (starts at 0) |
| `EMPTY_FILE` | W | the script is empty |
| `DEPRECATED_KEYWORD` | W | a deprecated keyword is used |
| `CONFUSABLE_IDENTIFIER` | W | an identifier contains characters that look like other characters |
| `CONFUSABLE_LOCAL_DECLARATION` | W | a local is declared in a nested block *after* a use of the same name in the parent block |
| `CONFUSABLE_LOCAL_USAGE` | W | an identifier is used before a local of the same name is declared in the block |
| `CONFUSABLE_CAPTURE_REASSIGNMENT` | W | a lambda assigns a captured variable ([section 17](#17-lambdas-closures-and-callable)) |
| `CONFUSABLE_TEMPORARY_MODIFICATION` | W | a packed-array property of an engine class is modified through a temporary copy (`line.points.append(p)`), so the property does not change |
| `INFERENCE_ON_VARIANT` | E | `:=` with a value of unknown type |
| `NATIVE_METHOD_OVERRIDE` | E | a method overrides a non-virtual engine method (the engine will not call it) |
| `GET_NODE_DEFAULT_WITHOUT_ONREADY` | E | a member initializer uses `$`/`get_node()` without `@onready` |
| `ONREADY_WITH_EXPORT` | E | `@onready` and `@export` on the same variable |
| `ONREADY_WITH_CAST` | W | **new in 4.8**: `@onready var x := $Path as Type`, which gives `null` silently if the type is wrong |

### Silencing warnings in code

`@warning_ignore("code", ...)` applies to the **next statement or declaration only**. On a `func` line it covers the function's declaration (for example `unused_parameter`), but *not* the statements in its body. For a region of statements, use `@warning_ignore_start` and `@warning_ignore_restore` (4.4+); without a matching restore, the region lasts to the end of the file.

```gdscript
# file: warn/silence.gd
extends RefCounted

@warning_ignore("unused_parameter")
func on_event(event: String, payload: int) -> void:   # unused_parameter ignored for this declaration
	print(event)

func ratios() -> void:
	@warning_ignore("integer_division")
	var a := 7 / 2                                     # ignored: the next statement
	var b := 9 / 2                                     # not ignored (an error in this project)
	@warning_ignore_start("integer_division")
	var c := 5 / 2                                     # ignored: inside the region
	var d := 3 / 2
	@warning_ignore_restore("integer_division")
	print(a, b, c, d)
```

```console
$ cd warn
$ godot --headless --no-header --check-only --script silence.gd
SCRIPT ERROR: Parse Error: Integer division. Decimal part will be discarded. (Warning treated as error.)
          at: GDScript::reload (res://silence.gd:11)
ERROR: Failed to load script "res://silence.gd" with error "Parse error".
   at: load (modules/gdscript/gdscript_resource_format.cpp:50)
```

Only line 11 (`b`) is reported. Prefer fixing the code (for example `float(a) / b`, or `@warning_ignore` with a comment explaining why the integer division is intended) over silencing warnings wholesale.

---

## 30. Documentation comments

Comments that start with `##` are **documentation comments**. The editor turns them into a help page for your class, exactly like the built-in class reference: press F1 (or **Help > Search Help**) and type the class name, or Ctrl+click the class name in code. They are also shown in autocompletion tooltips and when hovering a member.

Rules:

- `##` comments **before** a member (variable, constant, signal, enum, enum value, function) document that member. For a variable they may also be on the same line, after the code.
- `##` comments at the **top of the script**, before any member, document the class. The first paragraph (up to the first empty `##` line) is the **brief description**; the rest is the **description**.
- Inside the text, lines are joined with a space; use `[br]` for a line break, or an empty `##` line for a new paragraph.
- Tags at the start of a line add metadata: `@tutorial(Title): URL` (class only), `@deprecated` or `@deprecated: Use X instead.`, `@experimental` or `@experimental: reason`.
- The text uses the same **BBCode** as the engine docs: `[b]`, `[i]`, `[u]`, `[s]`, `[code]`, `[codeblock]`, `[kbd]`, `[color=...]`, `[url=...]`, `[br]`, `[lb]`/`[rb]` (literal brackets), and **references** that become links: `[ClassName]`, `[method name]`, `[member name]`, `[signal name]`, `[constant NAME]`, `[enum Name]`, `[param name]`, `[annotation @name]`, `[operator ClassName.operator X]`, `[constructor Class.Class]`, `[theme_item name]`. `[codeblocks]` with `[gdscript]`/`[csharp]` sections shows code for both languages.
- **New in 4.8:** admonition tags `[note]`, `[warning]`, `[tip]` and `[important]` render as highlighted boxes in the editor help, like the notes in the official class reference.

```ini
; file: docs/project.godot
config_version=5

[application]
config/name="G03 Docs"
```

```gdscript
# file: docs/src/wallet.gd
class_name Wallet
extends RefCounted
## Holds the player's money in several currencies.
##
## Add money with [method deposit] and spend it with [method spend].
## Amounts are integers in the smallest unit (cents).[br]
## Example:
## [codeblock]
## var w := Wallet.new()
## w.deposit(&"gold", 50)
## [/codeblock]
## [note]Negative amounts are rejected; see [method deposit].[/note]
## [tip]Listen to [signal balance_changed] to update the HUD.[/tip]
##
## @tutorial(Economy design): https://example.com/economy
## @experimental: The multi-currency API may change.

## Emitted after any change. [param currency] is the currency that changed.
signal balance_changed(currency: StringName, new_balance: int)

## Supported currencies.
enum Currency {
	GOLD, ## The main currency.
	GEMS, ## Premium currency. [warning]Real money![/warning]
}

## Maximum balance per currency.
const MAX_BALANCE: int = 1_000_000

var balances: Dictionary[StringName, int] = {} ## Current balance of each currency.

## Adds [param amount] of [param currency]. Returns [code]false[/code] if
## [param amount] is negative or the result would exceed [constant MAX_BALANCE].
## [important]Always check the return value.[/important]
func deposit(currency: StringName, amount: int) -> bool:
	if amount < 0 or balances.get(currency, 0) + amount > MAX_BALANCE:
		return false
	balances[currency] = balances.get(currency, 0) + amount
	balance_changed.emit(currency, balances[currency])
	return true

## Removes money if there is enough.
## @deprecated: Use [method try_spend], which reports failure.
func spend(currency: StringName, amount: int) -> void:
	try_spend(currency, amount)

## Returns [code]true[/code] and removes [param amount] if the balance is sufficient.
func try_spend(currency: StringName, amount: int) -> bool:
	if balances.get(currency, 0) < amount:
		return false
	balances[currency] -= amount
	balance_changed.emit(currency, balances[currency])
	return true
```

You can export these docs to the same XML format as the engine's class reference with `--doctool` and `--gdscript-docs`. This is useful to publish API docs of an add-on, or to check documentation in CI:

```console
$ cd docs
$ (godot --headless --import; true) > /dev/null 2>&1
$ godot --headless --no-header --doctool xml --gdscript-docs res://src > /dev/null 2>&1
$ ls xml
Wallet.xml
$ cat xml/Wallet.xml
<?xml version="1.0" encoding="UTF-8" ?>
<class name="Wallet" inherits="RefCounted" experimental="The multi-currency API may change." xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="https://raw.githubusercontent.com/godotengine/godot/master/doc/class.xsd">
	<brief_description>
		Holds the player's money in several currencies.
	</brief_description>
	<description>
		Add money with [method deposit] and spend it with [method spend]. Amounts are integers in the smallest unit (cents).[br]Example:
[codeblock]
var w := Wallet.new()
w.deposit(&amp;"gold", 50)
[/codeblock]
[note]Negative amounts are rejected; see [method deposit].[/note] [tip]Listen to [signal balance_changed] to update the HUD.[/tip]
	</description>
	<tutorials>
		<link title="Economy design">https://example.com/economy</link>
	</tutorials>
	<methods>
		<method name="deposit">
			<return type="bool" />
			<param index="0" name="currency" type="StringName" />
			<param index="1" name="amount" type="int" />
			<description>
				Adds [param amount] of [param currency]. Returns [code]false[/code] if [param amount] is negative or the result would exceed [constant MAX_BALANCE]. [important]Always check the return value.[/important]
			</description>
		</method>
		<method name="spend" deprecated="Use [method try_spend], which reports failure.">
			<return type="void" />
			<param index="0" name="currency" type="StringName" />
			<param index="1" name="amount" type="int" />
			<description>
				Removes money if there is enough.
			</description>
		</method>
		<method name="try_spend">
			<return type="bool" />
			<param index="0" name="currency" type="StringName" />
			<param index="1" name="amount" type="int" />
			<description>
				Returns [code]true[/code] and removes [param amount] if the balance is sufficient.
			</description>
		</method>
	</methods>
	<members>
		<member name="balances" type="Dictionary[StringName, int]" setter="" getter="" default="{}">
			Current balance of each currency.
		</member>
	</members>
	<signals>
		<signal name="balance_changed">
			<param index="0" name="currency" type="StringName" />
			<param index="1" name="new_balance" type="int" />
			<description>
				Emitted after any change. [param currency] is the currency that changed.
			</description>
		</signal>
	</signals>
	<constants>
		<constant name="GOLD" value="0" enum="Currency">
			The main currency.
		</constant>
		<constant name="GEMS" value="1" enum="Currency">
			Premium currency. [warning]Real money![/warning]
		</constant>
		<constant name="MAX_BALANCE" value="1000000">
			Maximum balance per currency.
		</constant>
	</constants>
</class>
```

Things to notice in the XML:

- The brief description is the first paragraph; the description is the rest, with the lines joined.
- `@experimental: ...` and `@deprecated: ...` became attributes (`experimental="..."`, `deprecated="..."`), which the editor shows as colored badges. Deprecated members are listed separately and grayed out in the inspector (another 4.8 refinement).
- The admonitions are kept as BBCode tags; the editor renders them as boxes.
- The `##` comments after the enum values and after `balances` documented them.

In the editor, the generated help page of a class is refreshed when the script is saved. If a page looks stale, reopen it or restart the editor.

---

## 31. Format strings

GDScript has two ways to build strings from values: the `%` operator with C-style placeholders, and `String.format()` with named or numbered placeholders. (There are no f-strings or `$"..."` interpolation.)

### The `%` operator

`"format" % value` or `"format" % [values]` (an `Array` for several placeholders):

```gdscript
# file: lang/format_percent.gd
extends SceneTree

func _init() -> void:
	print("%s has %d coins" % ["Ada", 30])
	print("%s" % [[1, 2]], " | ", "%s" % Vector2(1, 2))     # an Array as ONE value must be wrapped
	print("|%5d|%-5d|%05d|%+d|" % [42, 42, 42, 42])          # width, left-align, zero-pad, sign
	print("|%.2f|%8.3f|%-8.1f|%f|" % [PI, PI, PI, 2.5])      # precision; %f defaults to 6 decimals
	print("|%x|%X|%o|%c|%c|" % [255, 255, 8, 65, "Z"])       # hex, octal, character
	print("|%10s|%-10s|" % ["right", "left"])
	print("|%*d|%-*.*f|" % [6, 42, 9, 3, PI])                 # width/precision from arguments
	print("|%v|%.1v|" % [Vector3(1, 2.5, 3), Vector2(0.25, 1)])  # vectors (4.x)
	print("100%% sure")                                       # a literal percent sign
	print("%d%%" % 50)
	print("%s" % "no array needed for one value")
	print("%d" % 7.9)                                          # %d truncates floats
	var five: Variant = "five"
	print("%d items" % five)                                   # runtime error: not a number
	print("not reached")
```

```console
$ cd lang
$ godot --headless --no-header --quit-after 1 --script format_percent.gd
Ada has 30 coins
[1, 2] | (1.0, 2.0)
|   42|42   |00042|+42|
|3.14|   3.142|3.1     |2.500000|
|ff|FF|10|A|Z|
|     right|left      |
|    42|3.142    |
|(1.000000, 2.500000, 3.000000)|(0.2, 1.0)|
100%% sure
50%
no array needed for one value
7
SCRIPT ERROR: a number is required in operator '%'.
          at: _init (res://format_percent.gd:18)
          GDScript backtrace (most recent call first):
              [0] _init (res://format_percent.gd:18)
```

| Placeholder | Meaning |
|---|---|
| `%s` | any value, converted with `str()` |
| `%d` | integer (floats are truncated) |
| `%f` | float, 6 decimals by default |
| `%x`, `%X` | integer in hexadecimal, lower/upper case |
| `%o` | integer in octal |
| `%c` | character, from a code point or a one-character string |
| `%v` | vector (`Vector2/3/4` and the `i` versions), each component formatted like `%f` (so 6 decimals unless you give a precision) |
| `%%` | a literal `%`, but only when the string is used with the `%` operator: `print("100%% sure")` prints both signs, as the output shows |

Modifiers go between `%` and the letter: a width (`%5d`), `-` to left-align, `0` to pad with zeros, `+` to always show the sign, `.N` for precision (decimals for `%f` and `%v`, padding of integers for `%d`), and `*` to take the width or precision from the argument list.

A wrong format (too few or too many values, a non-number for `%d`) is an error. With constant operands the script does not even load ("a number is required in operator %."); otherwise it is a runtime error, as in the last line above. The most common surprise is formatting **one Array value**: `"%s" % [1, 2]` treats the array as the list of arguments (and fails: too many arguments); wrap it: `"%s" % [[1, 2]]`.

### `String.format()`

`format()` replaces `{name}` or `{0}` placeholders with values from a `Dictionary` or an `Array`. It does no number formatting (use `%` or `String.num()` first). It is convenient for templates and for **translations**, where the word order may change between languages.

```gdscript
# file: lang/format_method.gd
extends SceneTree

func _init() -> void:
	print("{name} is level {level}".format({"name": "Ada", "level": 3}))
	print("{0} + {1} = {2}".format([2, 3, 5]))
	print("{} and {}".format(["first", "second"], "{}"))     # custom placeholder: "{}" fills in order
	print("$who wins $amount".format({"who": "Bob", "amount": 10}, "$_"))   # "$_" means "$key"
	print("{missing} stays".format({"other": 1}))           # unknown keys are left as they are
	print("{x}".format({"x": Vector2(1, 2)}), " ", "{0}".format([[1, 2]]))
	var template := tr("{player} found {count} keys")       # tr() + format() for localized text
	print(template.format({"player": "Eve", "count": 3}))
	print("%.2f%%" % 12.3456, " ", String.num(12.3456, 1), " ", str(12).pad_zeros(4), " ", String.humanize_size(123456789))
	quit()
```

```console
$ cd lang
$ godot --headless --no-header --script format_method.gd
Ada is level 3
2 + 3 = 5
first and second
Bob wins 10
{missing} stays
WARNING: In String.format(), Arrays inside another Array are treated as key-value pairs. This behavior is deprecated. Consider using a Dictionary instead.
     at: format (core/string/ustring.cpp:3567)
     GDScript backtrace (most recent call first):
         [0] _init (res://format_method.gd:10)
(1.0, 2.0) {0}
Eve found 3 keys
12.35% 12.3 0012 117.7 MiB
```

The `WARNING` in the output comes from `"{0}".format([[1, 2]])`: when the `Array` passed to `format()` contains arrays, they are interpreted as `[key, value]` pairs, an old behavior that is now deprecated. Use a `Dictionary` (or `str()` the inner array first).

Other helpers for numbers: `String.num(value, decimals)`, `String.num_int64(value, base)`, `String.num_scientific(value)`, `String.humanize_size(bytes)`, `"7".pad_zeros(3)`, `snappedf(value, 0.01)`, and `TranslationServer.format_number()` for locale-aware formatting ([guide 09](09-ui-and-localization.md)).

---

## 32. Style guide

The official GDScript style guide is short and worth following, because most Godot code you will read (the engine's demos, add-ons, tutorials) uses it, and the editor's autocompletion assumes it.

### Formatting

- **Indent with tabs.** Continuation lines get **two** extra indentation levels (one level would look like a block).
- **Line length**: keep lines under 100 characters, preferably under 80.
- **One statement per line**; no semicolons. Exception: a one-line `if` is acceptable only inside a ternary expression.
- **Blank lines**: two blank lines around functions and class definitions, one blank line inside functions to separate logical sections.
- **Spaces**: one space around binary operators and after commas; no space before `(` in calls or after `(`; `var x: int` (space after the colon, none before); `:=` with spaces around it. Do not align assignments in columns.
- **Booleans**: use `and`, `or`, `not` rather than `&&`, `||`, `!`.
- **No parentheses around conditions**: `if is_hit and hp > 0:`, not `if (is_hit and hp > 0):`. Use parentheses only to clarify precedence.
- **Quotes**: double quotes, unless single quotes avoid escapes (`'say "hi"'`).
- **Numbers**: write the leading and trailing zero (`0.5`, `1.0`, not `.5`, `1.`); lowercase hexadecimal (`0xff`); `_` separators for long literals (`1_000_000`).
- **Trailing commas** in multi-line arrays, dictionaries and enums, so that adding an element changes one line.
- **Comments**: a space after `#` for text (`# Explain why.`), no space for commented-out code (`#print(x)`). Prefer `##` documentation comments for members.

### Naming

| Kind | Convention | Example |
|---|---|---|
| file names | `snake_case` | `yaml_parser.gd` (even for `class_name YAMLParser`) |
| class names, node names | `PascalCase` | `class_name PlayerController` |
| functions, variables, signals | `snake_case` | `func load_level()`, `var max_speed`, `signal door_opened` |
| signals | past tense | `door_opened`, `health_depleted`, `item_picked_up` |
| constants, enum members | `CONSTANT_CASE` | `const MAX_SPEED`, `enum State { IDLE, RUNNING }` |
| enum names | `PascalCase`, singular | `enum Element { FIRE, WATER }` |
| private members | leading `_` | `var _cache`, `func _recalculate()` |
| virtual methods | leading `_` (set by the engine) | `_ready`, `_process` |

GDScript has no access control: the `_` prefix is a convention (the editor hides `_` members from autocompletion of other classes, and the `UNUSED_PRIVATE_CLASS_VARIABLE` warning relies on it).

### Code order

```gdscript
# file: lang/style_order.gd
@tool
@icon("res://icon.svg")
class_name StyleExample
extends Node
## Brief description of the class.
##
## Longer description.

signal spawned(count: int)                      # 1. signals

enum Mode { CALM, ANGRY }                       # 2. enums

const MAX_ENEMIES: int = 10                     # 3. constants

static var instances: int = 0                   # 4. static variables

@export var mode: Mode = Mode.CALM              # 5. exported variables

var enemies: Array[Node] = []                   # 6. other public variables
var _spawn_timer: float = 0.0                   #    then private ones

@onready var _label: Label = $Label             # 7. @onready variables


static func _static_init() -> void:             # 8. static constructor, then static methods
	pass


static func describe() -> String:
	return "StyleExample"


func _init() -> void:                           # 9. built-in virtual methods, in life-cycle order
	instances += 1


func _ready() -> void:
	_label.text = Mode.keys()[mode]


func _process(delta: float) -> void:
	_spawn_timer += delta


func spawn(count: int) -> void:                 # 10. public methods
	for i in mini(count, MAX_ENEMIES):
		enemies.append(Node.new())
	spawned.emit(count)


func _clear() -> void:                          # 11. private methods
	enemies.clear()


class Wave:                                     # 12. inner classes
	var size: int
```

The full order: `@tool`/`@icon`/`@static_unload`, `class_name`, `extends`, the class doc comment, signals, enums, constants, static variables, `@export` variables, other variables, `@onready` variables, `_static_init()`, static methods, overridden built-in virtual methods (`_init`, `_enter_tree`, `_ready`, `_process`, `_physics_process`, the rest), overridden custom methods, other methods, inner classes. Within each group, public before private.

### Static typing in the style guide

Use `:=` when the type is obvious from the right side on the same line (`var direction := Vector2.ZERO`, `var timer := Timer.new()`), and an explicit type otherwise (`var health: int = get_health()` if `get_health` is not obvious; `@onready var label: Label = $Label`). Always give functions a return type, including `-> void`.

### Formatting and linting tools

Godot has no built-in formatter. The community tool **gdtoolkit** (version 4.8.0, December 2026; `pip install gdtoolkit==4.8.0`) provides `gdformat` (an automatic formatter that follows the style guide) and `gdlint` (a linter that checks naming, code order and complexity). It understands 4.x syntax including `@abstract` and variadic functions.

```gdscript
# file: style/messy.gd
extends Node
class_name Messy
var speed=10
var items=[1,2,
3]
func move(a,b):
	if (a&&b): return a+b
	var label:String='x'
	return label
func Total(...values: Array) -> int:
	return values.size()
```

```console
$ cd style
$ python3 -m venv .venv
$ .venv/bin/pip install -q --disable-pip-version-check gdtoolkit==4.8.0
$ .venv/bin/gdformat --diff messy.gd
would reformat messy.gd
--- messy.gd
+++ messy.gd
@@ -1,12 +1,16 @@
 # file: style/messy.gd
 extends Node
 class_name Messy
-var speed=10
-var items=[1,2,
-3]
-func move(a,b):
-	if (a&&b): return a+b
-	var label:String='x'
+var speed = 10
+var items = [1, 2, 3]
+
+
+func move(a, b):
+	if a && b:
+		return a + b
+	var label: String = "x"
 	return label
+
+
 func Total(...values: Array) -> int:
 	return values.size()
1 file would be reformatted, 0 files would be left unchanged.
$ .venv/bin/gdlint messy.gd
messy.gd:11: Error: Function name "Total" is not valid (function-name)
messy.gd:3: Error: Definition out of order in global scope (class-definitions-order)
Failure: 2 problems found
$ .venv/bin/gdformat messy.gd && cat messy.gd
reformatted messy.gd
1 file reformatted, 0 files left unchanged.
# file: style/messy.gd
extends Node
class_name Messy
var speed = 10
var items = [1, 2, 3]


func move(a, b):
	if a && b:
		return a + b
	var label: String = "x"
	return label


func Total(...values: Array) -> int:
	return values.size()
```

`gdformat` fixed spacing, blank lines, quotes, parentheses and the split array; `gdlint` found what a formatter cannot fix: `class_name` must come before `extends`, and function names must be `snake_case`. Both read a `gdlintrc`/`gdformatrc` file for options (line length, rules to disable). In CI, `gdformat --check .` fails when a file is not formatted.

---

## 33. Debugging GDScript

### The editor debugger

When you run the game from the editor (F5/F6), the editor attaches its debugger. A runtime error, a failed `assert`, a `breakpoint` statement or a breakpoint you set **stops the game** and shows the **Debugger** panel at the bottom:

- **Stack Trace** with all frames; click a frame to see its code.
- **Members**, **Locals** and **Globals** of the selected frame in the inspector-like tree; you can expand objects and change values.
- **Step Into** (F11), **Step Over** (F10), **Step Out** (4.6+, Shift+F11), **Continue** (F12), **Break** (pause a running game).
- The **Errors** tab lists every `push_error`, `push_warning`, engine error and GDScript warning that happened while running, with their backtraces.
- **Evaluator**: an expression field that evaluates GDScript expressions in the context of the stopped frame.
- The **Remote** scene tree in the Scene dock shows the running game's nodes and lets you inspect them live ([guide 14](14-export-debugging-performance-and-testing.md) covers the profiler, monitors and the remote tree).

Set a breakpoint by clicking left of a line number in the script editor (or F9). Breakpoints are stored per project in `.godot/editor/` and survive restarts. **Debug > Keep Debug Server Open**, **Debug > Deploy with Remote Debug** and **Debug > Debug with External Editor** control how the editor debugs running games.

### Print debugging helpers

```gdscript
# file: lang/stack_tools.gd
extends SceneTree

func level_three(x: int) -> int:
	print_debug("x = ", x)            # print plus the caller's location
	print_stack()                     # the whole GDScript call stack
	var frames: Array = get_stack()   # the same as data: [{source, function, line}, ...]
	for f: Dictionary in frames:
		print("  %s:%d in %s()" % [f.source, f.line, f.function])
	return x * 2

func level_two(x: int) -> int:
	return level_three(x + 1)

func _init() -> void:
	print(level_two(1))
	var traces: Array[ScriptBacktrace] = Engine.capture_script_backtraces()
	print(traces[0].get_frame_count(), " frame(s) captured, top: ", traces[0].get_frame_function(0))
	quit()
```

```console
$ cd lang
$ godot --headless --no-header --script stack_tools.gd
x = 2
   At: res://stack_tools.gd:5:level_three()
Frame 0 - res://stack_tools.gd:6 in function 'level_three'
Frame 1 - res://stack_tools.gd:13 in function 'level_two'
Frame 2 - res://stack_tools.gd:16 in function '_init'
  res://stack_tools.gd:7 in level_three()
  res://stack_tools.gd:13 in level_two()
  res://stack_tools.gd:16 in _init()
4
1 frame(s) captured, top: _init
```

`get_stack()` and `print_stack()` only work when a debugger is attached or in debug builds; in a release export they return an empty result. `Engine.capture_script_backtraces()` (Godot 4.5+) returns `ScriptBacktrace` objects for every scripting language in use and also works in release exports if **Debug > Settings > GDScript > Always Track Call Stacks** is enabled; it is what crash reporters use.

### The command-line debugger

Started with `-d` (`--debug`), Godot uses a text debugger on the terminal instead of the editor's. When execution stops (error, `breakpoint`, breakpoint), it shows a `debug>` prompt and reads commands from standard input. This is useful over SSH, on a server, or in CI, and it can be driven non-interactively by piping commands into it:

```gdscript
# file: lang/debug_me.gd
extends SceneTree

var inventory: Array[String] = ["sword", "shield"]

func price_of(item: String) -> int:
	var prices: Dictionary[String, int] = {"sword": 100, "shield": 60}
	var total := prices[item]
	breakpoint                        # stop here when a debugger is attached
	return total

func _init() -> void:
	var sum := 0
	for item in inventory:
		sum += price_of(item)
	print("sum = ", sum)
	quit()
```

```console
$ cd lang
$ godot --headless --no-header --script debug_me.gd
sum = 160
$ printf 'bt\nlv\nmv\np total * 3\nfr 1\nlv\nc\nlv\nc\n' | godot --headless --no-header -d --script debug_me.gd

Debugger Break, Reason: 'Breakpoint Statement'
*Frame 0 - res://debug_me.gd:9 in function 'price_of'
Enter "help" for assistance.
debug> *Frame 0 - res://debug_me.gd:9 in function 'price_of'
 Frame 1 - res://debug_me.gd:15 in function '_init'
debug> item: sword
prices: { "sword": 100, "shield": 60 }
total: 100
debug> inventory: ["sword", "shield"]
debug> 300
debug> *Frame 1 - res://debug_me.gd:15 in function '_init'
debug> sum: 0
item: sword
@counter_pos: 0
@container_pos: ["sword", "shield"]
debug>
Debugger Break, Reason: 'Breakpoint Statement'
*Frame 0 - res://debug_me.gd:9 in function 'price_of'
Enter "help" for assistance.
debug> item: shield
prices: { "sword": 100, "shield": 60 }
total: 60
debug> sum = 160
```

Without `-d`, `breakpoint` does nothing. With `-d`, the session above shows the backtrace (`bt`), the locals of the current frame (`lv`), the members of `self` (`mv`), an expression evaluated in that frame (`p total * 3`), a switch to the caller's frame (`fr 1`) and its locals, then `c` to continue to the next stop. The locals of `_init` include two hidden variables, `@counter_pos` and `@container_pos`: the `for` loop's internal iterator state. The prompt `debug> ` is printed without a newline, so command outputs appear right after it. Type `help` at the prompt for all commands: `s` (step), `n` (next), `fin` (finish/step out), `br source:line` (set a breakpoint), `delete`, `set`, `q` (quit). Breakpoints can also be given on the command line: `--breakpoints res://debug_me.gd:8,res://main.gd:20`.

### Debugging a game from outside the editor

- `--remote-debug tcp://127.0.0.1:6007` makes a game connect to a running editor's debugger (the editor listens on port 6007 by default, **Editor Settings > Network > Debug**). This is how **Deploy with Remote Debug** works on phones.
- `--debug-collisions`, `--debug-paths`, `--debug-navigation`, `--debug-avoidance`, `--debug-canvas-item-redraw` show debug drawing.
- `--verbose` prints much more engine logging, including `print_verbose()` output.
- `--log-file path` writes the output to a file; the project setting `debug/file_logging/enable_file_logging` writes logs to `user://logs/` (on by default on desktop).

### External editors: LSP and DAP

The Godot editor runs two servers that external code editors use while the Godot editor is open:

| Server | Default port | Editor setting | Provides |
|---|---|---|---|
| **LSP** (Language Server Protocol) | 6005 | **Editor Settings > Network > Language Server** | autocompletion, go to definition, hover docs, diagnostics (errors and warnings), symbol renaming |
| **DAP** (Debug Adapter Protocol) | 6006 | **Editor Settings > Network > Debug Adapter** | launching the game, breakpoints, stepping, variables from the external editor |

The command-line options `--lsp-port` and `--dap-port` override the ports (the warnings example in [section 29](#29-warnings) used `--lsp-port` to talk to the LSP from a Python script). In 4.8 the LSP no longer advertises the never-implemented `codeLens`, `colorPresentation` and `foldingRange` requests.

To use **VS Code**: install the *godot-tools* extension (by Geequlim, from the VS Code marketplace), open the project folder, and keep the Godot editor running; set the editor path in the extension settings so it can launch the game. In Godot, **Editor Settings > Text Editor > External** lets you choose an external editor (*Use External Editor*, *Exec Path*, *Exec Flags* such as `{project} --goto {file}:{line}:{col}` for VS Code), so that double-clicking a script opens it there. Neovim, Emacs, Helix, Zed, Sublime Text and JetBrains Rider have LSP/DAP clients that work the same way (Rider also has built-in Godot support). This setup was not run here, because it needs a desktop editor.

---

## 34. Performance

GDScript is an interpreted language: a typical operation costs tens of nanoseconds, a function call more than a hundred. For gameplay code (a few hundred objects doing a few things per frame) this is never the bottleneck; rendering and physics are. It matters for hot loops over thousands of elements: procedural generation, pathfinding, custom physics, big simulations.

### Measuring typed vs untyped code

```ini
; file: bench/project.godot
config_version=5

[application]
config/name="G03 Bench"
```

```gdscript
# file: bench/bench.gd
extends SceneTree

const N := 1_000_000

var member_total: int = 0

func untyped_math(n):
	var total = 0
	var x = 1.5
	for i in n:
		total += i % 7
		x = x * 1.0000001 + 0.5
	return total + int(x) * 0

func typed_math(n: int) -> int:
	var total: int = 0
	var x: float = 1.5
	for i: int in n:
		total += i % 7
		x = x * 1.0000001 + 0.5
	return total + int(x) * 0

func local_counter(n: int) -> int:
	var total: int = 0
	for i: int in n:
		total += i % 7
	return total

func member_counter(n: int) -> int:
	member_total = 0
	for i: int in n:
		member_total += i % 7
	return member_total

func add(a: int, b: int) -> int:
	return a + b

func inline_add(n: int) -> int:
	var t := 0
	for i in n:
		t = t + 1
	return t

func direct_call(n: int) -> int:
	var t := 0
	for i in n:
		t = add(t, 1)
	return t

func callable_call(n: int) -> int:
	var t := 0
	var f := add
	for i in n:
		t = f.call(t, 1)
	return t

func call_by_name(n: int) -> int:
	var t := 0
	for i in n:
		t = call(&"add", t, 1)
	return t

func vector_untyped(n):
	var v = Vector2.ZERO
	for i in n:
		v += Vector2(1, 1)
	return v.x

func vector_typed(n: int) -> float:
	var v := Vector2.ZERO
	for i in n:
		v += Vector2(1, 1)
	return v.x

func search_loop(n: int) -> int:
	var data: Array[int] = []
	data.resize(n)
	data[n - 1] = 42
	for i in data.size():
		if data[i] == 42:
			return i
	return -1

func search_builtin(n: int) -> int:
	var data: Array[int] = []
	data.resize(n)
	data[n - 1] = 42
	return data.find(42)

func append_array(n: int) -> int:
	var a: Array[int] = []
	for i in n:
		a.append(i)
	return a.size()

func append_packed(n: int) -> int:
	var a := PackedInt64Array()
	for i in n:
		a.append(i)
	return a.size()

func measure(label: String, f: Callable) -> void:
	var best := INF
	var result: Variant
	for run in 3:                                  # best of 3 runs reduces noise
		var t0 := Time.get_ticks_usec()
		result = f.call(N)
		best = minf(best, (Time.get_ticks_usec() - t0) / 1000.0)
	print("%-16s %7.1f ms  result=%s" % [label, best, result])

func _init() -> void:
	measure("untyped math", untyped_math)
	measure("typed math", typed_math)
	measure("local counter", local_counter)
	measure("member counter", member_counter)
	measure("inline add", inline_add)
	measure("direct call", direct_call)
	measure("Callable.call", callable_call)
	measure("call by name", call_by_name)
	measure("Vector2 untyped", vector_untyped)
	measure("Vector2 typed", vector_typed)
	measure("search loop", search_loop)
	measure("Array.find", search_builtin)
	measure("Array[int] add", append_array)
	measure("Packed add", append_packed)
	quit()
```

```console
$ cd bench
$ godot --headless --no-header --script bench.gd
untyped math     <any> ms  result=2999997
typed math       <any> ms  result=2999997
local counter    <any> ms  result=2999997
member counter   <any> ms  result=2999997
inline add       <any> ms  result=1000000
direct call      <any> ms  result=1000000
Callable.call    <any> ms  result=1000000
call by name     <any> ms  result=1000000
Vector2 untyped  <any> ms  result=1000000.0
Vector2 typed    <any> ms  result=1000000.0
search loop      <any> ms  result=999999
Array.find       <any> ms  result=999999
Array[int] add   <any> ms  result=1000000
Packed add       <any> ms  result=1000000
```

The timings (`<any>`) change from machine to machine and run to run; the results prove each pair computes the same thing. On the test machine (a desktop x86-64 CPU, under load), typical numbers for one million iterations were:

| Benchmark | Time | Relative |
|---|---|---|
| untyped math | 145 ms | 1.0 |
| typed math | 90 ms | 1.6× faster |
| Vector2 untyped / typed | 58 ms / 30 ms | 1.9× faster typed |
| inline `t + 1` / `add()` call / `Callable.call` / `call("add")` | 30 / 155 / 180 / 200 ms | a function call costs more than the addition it wraps |
| search loop / `Array.find()` | 52 ms / 12 ms | the engine method is about 4× faster |
| `Array[int].append` / `PackedInt64Array.append` | 60 ms / 32 ms | packed 1.9× faster |
| local counter / member counter | 62 ms / 62 ms | no difference |

What the numbers say:

1. **Static typing makes arithmetic-heavy code 1.5 to 2 times faster.** With known types, the compiler emits specialized instructions (`int + int`, `Vector2 + Vector2`) that skip the run-time type dispatch. Typing costs nothing and also catches bugs, so type everything.
2. **Function calls are expensive** compared with the work they do: about 125 ns per call here, four times the cost of the addition itself. In a hot loop, inlining a tiny helper helps; calling through a `Callable` or by name (`call()`) costs more than a direct call.
3. **Engine methods run in C++.** `Array.find()`, `has()`, `sort()`, `PackedFloat32Array` operations, `String` methods, `Geometry2D`, `AStarGrid2D` and the physics queries are much faster than the same algorithm written in GDScript. Look for an engine method before writing a loop.
4. **Packed arrays** are faster to fill and use far less memory than `Array` (8 bytes per `int` instead of a 24-byte `Variant`).

### Practical tips

- **Type everything** (enable the `UNTYPED_DECLARATION` warning to find gaps). Typed `for` loop variables and typed arrays help too.
- **Cache lookups**: store nodes in `@onready` variables instead of calling `get_node()`/`$` every frame; store frequently used `StringName`s in constants (`const ANIM_RUN := &"run"`).
- **Do less per frame**: use signals and timers instead of polling in `_process`; disable processing (`set_process(false)`) for idle objects; spread expensive work over several frames (a coroutine that `await`s `process_frame` every N items).
- **Avoid allocations in hot loops**: creating arrays, dictionaries, strings or objects every frame costs time; reuse them (`clear()` instead of `= []`).
- **Prefer `PackedVector2Array` & co.** for large data, and engine bulk methods (`Image`, `MultiMeshInstance`, `TileMapLayer`) for large visual data.
- **Move real hot spots out of GDScript**: to the engine's built-in nodes, to `WorkerThreadPool` threads ([guide 12](12-networking-multiplayer-and-threads.md)), to C#, or to a GDExtension ([guide 13](13-csharp-gdextension-and-editor-plugins.md)).
- **Measure** before optimizing: the editor's **Debugger > Profiler** shows time per function, and 4.6+ supports external tracing profilers. See [guide 14](14-export-debugging-performance-and-testing.md).

---

## 35. A larger example: a turn-based combat simulator

This example puts most of the guide together in a small, complete program: global classes with `class_name`, an abstract base class with concrete inner subclasses, enums, typed arrays and dictionaries, properties with setters, signals, lambdas, `match` with guards, static members, coroutines with `await`, an "await all" helper, documentation comments and format strings. It runs headless and is deterministic, because all randomness comes from a `RandomNumberGenerator` with a fixed seed.

```ini
; file: combat/project.godot
config_version=5

[application]
config/name="G03 Combat"
```

```gdscript
# file: combat/combatant.gd
class_name Combatant
extends RefCounted
## A fighter with hit points, a team and a list of actions.

signal damaged(amount: int)
signal healed(amount: int)
signal died(who: Combatant)

enum Team { HEROES, MONSTERS }

static var created: int = 0              ## How many combatants were created (all teams).

var name: String
var team: Team
var speed: int
var max_hp: int
var actions: Array[Action] = []
var hp: int:
	set(value):
		var old := hp
		hp = clampi(value, 0, max_hp)
		if hp < old:
			damaged.emit(old - hp)
		elif hp > old:
			healed.emit(hp - old)
		if old > 0 and hp == 0:
			died.emit(self)

var is_alive: bool:
	get:
		return hp > 0


func _init(p_name: String, p_team: Team, p_hp: int, p_speed: int, p_actions: Array[Action]) -> void:
	name = p_name
	team = p_team
	max_hp = p_hp
	hp = p_hp          # goes through the setter: emits healed (nobody is connected yet)
	speed = p_speed
	actions = p_actions
	created += 1


func _to_string() -> String:
	return "%s (%d/%d)" % [name, hp, max_hp]
```

```gdscript
# file: combat/action.gd
@abstract
class_name Action
extends RefCounted
## Something a combatant can do on its turn. Concrete actions are inner classes.

var label: String


## Returns true if the action makes sense now (for example, a heal needs a wounded ally).
@abstract func is_usable(user: Combatant, allies: Array[Combatant], enemies: Array[Combatant]) -> bool

## Performs the action and returns a line for the battle log.
@abstract func perform(user: Combatant, allies: Array[Combatant], enemies: Array[Combatant], rng: RandomNumberGenerator) -> String


static func weakest(group: Array[Combatant]) -> Combatant:
	var alive := group.filter(func(c: Combatant) -> bool: return c.is_alive)
	alive.sort_custom(func(a: Combatant, b: Combatant) -> bool: return a.hp < b.hp)
	return alive[0] if not alive.is_empty() else null


class Strike extends Action:
	var power: int

	func _init(p_power: int) -> void:
		label = "Strike"
		power = p_power

	func is_usable(_user: Combatant, _allies: Array[Combatant], enemies: Array[Combatant]) -> bool:
		return Action.weakest(enemies) != null

	func perform(user: Combatant, _allies: Array[Combatant], enemies: Array[Combatant], rng: RandomNumberGenerator) -> String:
		var target := Action.weakest(enemies)
		var roll := rng.randi_range(1, 20)
		var damage: int
		var note: String
		match roll:
			20:
				damage = power * 2
				note = " CRITICAL!"
			var r when r <= 3:
				damage = 0
				note = " (miss)"
			_:
				damage = power + roll / 5
				note = ""
		target.hp -= damage
		return "%s strikes %s for %d%s" % [user.name, target.name, damage, note]


class Heal extends Action:
	var amount: int

	func _init(p_amount: int) -> void:
		label = "Heal"
		amount = p_amount

	func is_usable(_user: Combatant, allies: Array[Combatant], _enemies: Array[Combatant]) -> bool:
		return allies.any(func(c: Combatant) -> bool: return c.is_alive and c.hp <= c.max_hp / 2)

	func perform(user: Combatant, allies: Array[Combatant], _enemies: Array[Combatant], _rng: RandomNumberGenerator) -> String:
		var target := Action.weakest(allies)
		var before := target.hp
		target.hp += amount
		return "%s heals %s for %d" % [user.name, target.name, target.hp - before]


class Fireball extends Action:
	var power: int

	func _init(p_power: int) -> void:
		label = "Fireball"
		power = p_power

	func is_usable(_user: Combatant, _allies: Array[Combatant], enemies: Array[Combatant]) -> bool:
		return enemies.filter(func(c: Combatant) -> bool: return c.is_alive).size() >= 2

	func perform(user: Combatant, _allies: Array[Combatant], enemies: Array[Combatant], rng: RandomNumberGenerator) -> String:
		var hit: Array[String] = []
		for enemy in enemies:
			if enemy.is_alive:
				enemy.hp -= power + rng.randi_range(0, 2)
				hit.append(enemy.name)
		return "%s casts Fireball on %s" % [user.name, ", ".join(hit)]
```

```gdscript
# file: combat/battle.gd
class_name Battle
extends RefCounted
## Runs a battle turn by turn, one turn per frame.

signal log_line(text: String)
signal finished(winner: Combatant.Team)

var fighters: Array[Combatant] = []
var rng := RandomNumberGenerator.new()
var stats: Dictionary[String, int] = {}       # action label -> times used
var turn: int = 0
var _defeated: Array[String] = []             # filled during an action, logged after it


func _init(p_fighters: Array[Combatant], seed_value: int) -> void:
	fighters = p_fighters
	rng.seed = seed_value
	for f in fighters:
		f.died.connect(_on_died)


func _on_died(who: Combatant) -> void:
	_defeated.append(who.name)


func team_of(team: Combatant.Team) -> Array[Combatant]:
	return fighters.filter(func(c: Combatant) -> bool: return c.team == team)


func alive(team: Combatant.Team) -> bool:
	return team_of(team).any(func(c: Combatant) -> bool: return c.is_alive)


## Coroutine: returns the winning team when one side is defeated.
func run(tree: SceneTree, max_rounds: int = 20) -> Combatant.Team:
	var order := fighters.duplicate()
	order.sort_custom(func(a: Combatant, b: Combatant) -> bool: return a.speed > b.speed)
	for round_number in range(1, max_rounds + 1):
		log_line.emit("Round %d" % round_number)
		for fighter: Combatant in order:
			if not fighter.is_alive:
				continue
			var other := Combatant.Team.MONSTERS if fighter.team == Combatant.Team.HEROES else Combatant.Team.HEROES
			var allies := team_of(fighter.team)
			var enemies := team_of(other)
			var usable := fighter.actions.filter(func(a: Action) -> bool: return a.is_usable(fighter, allies, enemies))
			if usable.is_empty():
				continue
			var action: Action = usable[0]          # actions are listed by priority
			stats[action.label] = stats.get(action.label, 0) + 1
			log_line.emit("  " + action.perform(fighter, allies, enemies, rng))
			for fallen in _defeated:
				log_line.emit("  %s is defeated" % fallen)
			_defeated.clear()
			turn += 1
			await tree.process_frame                # one turn per frame
			if not alive(other):
				finished.emit(fighter.team)
				return fighter.team
	finished.emit(Combatant.Team.HEROES)
	return Combatant.Team.HEROES
```

```gdscript
# file: combat/main.gd
extends SceneTree

signal all_done

var pending := 0


## Runs several coroutines at the same time and resumes when all have finished.
func await_all(jobs: Array[Callable]) -> void:
	pending = jobs.size()
	for job in jobs:
		_run_job(job)
	if pending > 0:
		await all_done


func _run_job(job: Callable) -> void:
	await job.call()
	pending -= 1
	if pending == 0:
		all_done.emit()


func intro(text: String, frames: int) -> void:
	for i in frames:
		await process_frame
	print("[intro] ", text, " (after %d frames)" % frames)


func _initialize() -> void:
	var heroes: Array[Combatant] = [
		Combatant.new("Knight", Combatant.Team.HEROES, 40, 3, [Action.Strike.new(7)] as Array[Action]),
		Combatant.new("Cleric", Combatant.Team.HEROES, 28, 2, [Action.Heal.new(10), Action.Strike.new(3)] as Array[Action]),
		Combatant.new("Mage", Combatant.Team.HEROES, 22, 4, [Action.Fireball.new(4), Action.Strike.new(2)] as Array[Action]),
	]
	var monsters: Array[Combatant] = [
		Combatant.new("Orc", Combatant.Team.MONSTERS, 45, 2, [Action.Strike.new(8)] as Array[Action]),
		Combatant.new("Goblin", Combatant.Team.MONSTERS, 20, 5, [Action.Strike.new(5)] as Array[Action]),
		Combatant.new("Shaman", Combatant.Team.MONSTERS, 25, 1, [Action.Heal.new(8), Action.Strike.new(4)] as Array[Action]),
	]
	await await_all([intro.bind("The heroes arrive", 3), intro.bind("Monsters growl", 2)])

	var battle := Battle.new(heroes + monsters, 2026)
	battle.log_line.connect(print)                 # a built-in function used as a Callable
	var start_frame := Engine.get_process_frames()
	var winner: Combatant.Team = await battle.run(self)

	print("Winner: ", Combatant.Team.find_key(winner))
	print("Survivors: ", (heroes + monsters).filter(func(c: Combatant) -> bool: return c.is_alive))
	print("Actions used: ", battle.stats)
	print("%d turns in %d frames, %d combatants created" % [battle.turn, Engine.get_process_frames() - start_frame, Combatant.created])
	quit()
```

```console
$ cd combat
$ (godot --headless --import; true) > /dev/null 2>&1
$ godot --headless --no-header --script main.gd
[intro] Monsters growl (after 2 frames)
[intro] The heroes arrive (after 3 frames)
Round 1
  Goblin strikes Mage for 10 CRITICAL!
  Mage casts Fireball on Orc, Goblin, Shaman
  Knight strikes Goblin for 10
  Cleric strikes Goblin for 4
  Orc strikes Mage for 9
  Shaman heals Goblin for 8
Round 2
  Goblin strikes Mage for 7
  Mage is defeated
  Knight strikes Goblin for 0 (miss)
  Cleric strikes Goblin for 4
  Orc strikes Cleric for 0 (miss)
  Shaman heals Goblin for 8
Round 3
  Goblin strikes Cleric for 0 (miss)
  Knight strikes Goblin for 10
  Cleric strikes Goblin for 4
  Goblin is defeated
  Orc strikes Cleric for 11
  Shaman strikes Cleric for 0 (miss)
Round 4
  Knight strikes Shaman for 9
  Cleric strikes Shaman for 5
  Orc strikes Cleric for 10
  Shaman heals Shaman for 8
Round 5
  Knight strikes Shaman for 8
  Cleric heals Cleric for 10
  Orc strikes Cleric for 0 (miss)
  Shaman heals Shaman for 8
Round 6
  Knight strikes Shaman for 10
  Cleric strikes Shaman for 6 CRITICAL!
  Shaman is defeated
  Orc strikes Cleric for 9
Round 7
  Knight strikes Orc for 10
  Cleric heals Cleric for 10
  Orc strikes Cleric for 11
Round 8
  Knight strikes Orc for 10
  Cleric heals Cleric for 10
  Orc strikes Cleric for 11
Round 9
  Knight strikes Orc for 10
  Cleric heals Cleric for 10
  Orc strikes Cleric for 16 CRITICAL!
  Cleric is defeated
Round 10
  Knight strikes Orc for 9
  Orc is defeated
Winner: HEROES
Survivors: [Knight (40/40)]
Actions used: { "Strike": 28, "Fireball": 1, "Heal": 8 }
37 turns in 37 frames, 6 combatants created
```

Points worth noticing:

- **`Action` is abstract** and its concrete actions are inner classes (`Action.Strike`), so the "catalog" lives in one file while each action is its own type. `Action.weakest()` is a static helper used by all of them.
- **The `hp` setter** is the single place where damage and healing are detected; `target.hp -= damage` anywhere in the code triggers it, and the `died` signal fires exactly once.
- **`match` with a guard** (`var r when r <= 3`) handles the miss range; the constant `20` handles a critical hit.
- **`died` carries the combatant** (`died.emit(self)`), so `Battle` connects one method to every fighter. A first version of this example connected a lambda instead, `f.died.connect(func() -> void: log_line.emit(f.name + " is defeated"))`. It worked, but each fighter then owned a connection to a lambda that captured the fighter itself: a reference cycle. At exit Godot reported `WARNING: 7 ObjectDB instances were leaked at exit`. Lambdas that capture the object whose signal they are connected to are a classic source of leaks with `RefCounted` objects. A second detail of that version: the "is defeated" line came *before* the attack that caused it, because `died` is emitted inside `perform()`. Collecting the names in `_defeated` and logging them after the action fixes the order.
- **`run()` is a coroutine**: `await tree.process_frame` spreads the battle over several frames, and `main.gd` gets the winner with `await battle.run(self)`.
- **`await_all()`** runs the two intro coroutines concurrently by calling them without `await` and counting completions: the shorter one finishes first even though it was started second.
- **`[...] as Array[Action]`** converts the untyped array literals to the typed array the constructor expects. When a literal is passed directly as an argument, the analyzer cannot infer the element type from the parameter, so the cast is needed.
- **`battle.log_line.connect(print)`**: global functions are `Callable`s too.
- `Fireball` hits all living enemies; because `match`, filters and sorts are deterministic and the random generator is seeded, every run prints the same battle.

---

## 36. Coming from Python or C#

### For Python programmers

| Looks like Python, but... | In GDScript |
|---|---|
| `x = 5` creates a variable | must be declared: `var x = 5` |
| `and`/`or` return an operand (`a or default`) | always return `bool`; use `a if a else default` |
| `//` integer division, `/` float division | `/` is integer division for two ints; there is no `//` (it is not even a comment) |
| `-7 // 2 == -4`, `-7 % 3 == 2` | `-7 / 2 == -3`, `-7 % 3 == -1`; `posmod()` for Python's behavior |
| `**` is right-associative | left-associative: `2 ** 3 ** 2 == 64` |
| `%` works on floats | it does not; use `fmod()` / `fposmod()` |
| `"""docstring"""` | `##` documentation comments; a bare string is a `STANDALONE_EXPRESSION` warning in 4.8 |
| list comprehensions, generators, `yield` | `map()`, `filter()`, `reduce()`, loops; coroutines use `await` |
| `import module` | no imports: global classes via `class_name`, other files via `preload()`/`load()` |
| exceptions, `try`/`except` | no exceptions; errors stop the current function; return `Error` codes |
| `def f(*args, **kwargs)`, keyword arguments | `func f(...args: Array)` (4.5+); no keyword arguments |
| mutable default argument shared between calls | each call gets a fresh default value |
| closures see later changes of outer variables | captures are copies taken when the lambda is created |
| `len(x)` | works (`len()`), but `x.size()` / `x.length()` is idiomatic |
| `None` | `null` (and typed `int`/`float` variables cannot be `null`) |
| `self` is an explicit parameter | `self` is implicit; members are accessible without it |
| `str + int` is a TypeError | also an error; use `str(n)` or format strings |
| multiple inheritance, mixins | single inheritance only; use composition (child nodes) or static helpers |
| `__init__`, `__str__`, `__eq__` | `_init`, `_to_string`; no operator overloading |
| dict keys: `"a"` vs `b"a"` distinct | `"a"` and `&"a"` look up the same entry; `1` and `1.0` are different keys |
| arbitrary-precision `int` | 64-bit `int` that wraps around |

### For C# programmers

| Looks like C#, but... | In GDScript |
|---|---|
| `int` is 32-bit, `float` 32-bit, `double` 64-bit | `int` is 64-bit, `float` is 64-bit (vectors store 32-bit floats) |
| `struct` value types you define | only the built-in value types (vectors, colors, ...); your classes are references |
| `Array<T>`, `List<T>`, `Dictionary<K, V>` | `Array[T]`, `Dictionary[K, V]`; no nested generics; no generic classes or methods of your own |
| `is` pattern matching narrows the type | `is` does not narrow; cast with `as` afterwards |
| `as` returns `null` for references, invalid for value types | same for objects; for built-ins it converts (or errors) |
| interfaces | none; use duck typing (`has_method()`), abstract classes (4.5+), or composition |
| `private`/`protected`/`public` | no access modifiers; a leading `_` is a convention |
| properties `{ get; set; }` | `var x: int: get: ... set(value): ...` |
| events and delegates | signals and `Callable` |
| `async`/`await` with `Task` | `await` on signals and coroutines; no `Task`, no thread pool behind it (it runs on the main thread) |
| `try`/`catch` | no exceptions |
| method overloading | not supported |
| `static` classes | a script with only static functions (optionally `@abstract`) |
| `const` and `readonly` | `const` (compile-time); no `readonly`, but `make_read_only()` for collections |
| `?.`, `??` | not available: use `if x != null:` or `x if x else y` |
| `switch` with fall-through rules | `match`, no fall-through |
| garbage collector | reference counting for `RefCounted`; manual `free()` for `Object`/`Node`; cycles leak |
| `using`, `namespace` | none; `class_name` names are global, choose unique names |

How the same Godot code looks in C# (naming conversions, signals as events, `[Export]`) is in [guide 13](13-csharp-gdextension-and-editor-plugins.md).

---

## 37. GDScript changes by version, and what is new in 4.8

GDScript 2.0 arrived with Godot 4.0 and has grown in every minor release. If you read code written for an older version, this table tells you what may be missing there.

| Version | GDScript additions |
|---|---|
| 4.0 (2023) | GDScript 2.0: `await` (replaces `yield`), lambdas, first-class `Callable` and `Signal`, typed arrays, annotations (`@export`, `@onready`, `@tool`, `@rpc`...), new property syntax (replaces `setget`), `super`, `StringName`/`NodePath` literals (`&""`, `^""`), static typing in the analyzer, `@icon` |
| 4.1 | `static var`, `_static_init()`, `@static_unload` |
| 4.2 | `is not`, typed `for` loop variables (`for i: int in ...`), `is_node_ready()` |
| 4.3 | pattern guards in `match` (`when`), `@export_storage`, `@export_custom`, `PackedVector4Array` |
| 4.4 | typed dictionaries (`Dictionary[K, V]`), `@export_tool_button`, `@warning_ignore_start`/`@warning_ignore_restore`, `.uid` files for scripts |
| 4.5 | variadic functions (`...args`), `@abstract` classes and methods, `duplicate_deep()`, `@export_file_path`, `CONNECT_APPEND_SOURCE_OBJECT`, script backtraces in release builds (`Engine.capture_script_backtraces()`), exported `Variant` variables |
| 4.6 | `"hide_control"` range hint; editor: string placeholder highlighting, signals starting with `_` hidden from autocompletion and docs, debugger Step Out, tracing profilers, better Markdown in LSP hover docs |
| 4.7 | no new syntax; editor improvements (enum names shown in the remote inspector, monospace member names) |
| **4.8** | see below |

### New in 4.8

| Change | Section |
|---|---|
| String literals used as comments now trigger the `STANDALONE_EXPRESSION` warning | [29](#29-warnings) |
| New `ONREADY_WITH_CAST` warning for `@onready var x := $Path as Type` | [25](#25-annotations), [29](#29-warnings) |
| **Breaking:** a script can no longer extend its own inner class (or a constant of its own); use `extends "res://file.gd".Inner` | [18](#18-classes-and-inheritance) |
| Documentation comments support the admonitions `[note]`, `[warning]`, `[tip]`, `[important]` | [30](#30-documentation-comments) |
| Errors and warnings are underlined at their exact position in the script editor | [28](#28-errors-assertions-and-printing) |
| The script editor's outline (member list) is now a tree; experimental symbol renaming based on Find in Files | - |
| LSP: the unimplemented `codeLens`, `colorPresentation`, `foldingRange` stubs were removed from `GDScriptTextDocument` | [33](#33-debugging-gdscript) |
| Deprecated members are grayed out in the inspector; enum values show their integer value in tooltips | [26](#26-exports-in-depth) |

The full list of 4.8 changes, with migration notes, is in [guide 15](15-whats-new-in-4.8-and-migrating.md).

### Legacy you will still see

Code written for Godot 3 does not run in Godot 4 without changes (the **Project > Tools > Upgrade Project** tool and the Project Manager's upgrade path convert most of it). When reading old tutorials, translate:

| Godot 3 | Godot 4 |
|---|---|
| `export var speed = 10`, `export(int, 0, 10) var x` | `@export var speed := 10`, `@export_range(0, 10) var x: int` |
| `onready var label = $Label` | `@onready var label: Label = $Label` |
| `tool` | `@tool` |
| `var x setget set_x, get_x` | `var x: set = set_x, get = get_x` |
| `yield(get_tree().create_timer(1), "timeout")` | `await get_tree().create_timer(1).timeout` |
| `connect("pressed", self, "_on_pressed")` | `pressed.connect(_on_pressed)` |
| `emit_signal("died", self)` | `died.emit(self)` |
| `funcref(obj, "method")` | `obj.method` (a `Callable`) or `Callable(obj, "method")` |
| `.method()` (call parent) | `super.method()` |
| `remote`, `master`, `puppet`, `remotesync` | `@rpc("any_peer")`, `@rpc("authority")`, `@rpc(..., "call_local")` |
| `PoolStringArray`, `PoolVector2Array` | `PackedStringArray`, `PackedVector2Array` |
| `instance()` | `instantiate()` |
| `KinematicBody2D`, `Spatial` | `CharacterBody2D`, `Node3D` |
| `continue` inside `match` to try the next pattern | removed |

---

## 38. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Runtime error in a standalone script's `_init()` | the process never exits | errors abort the function before `quit()`; add `--quit-after N` or fix the error |
| `7 / 2` with two ints | `3` instead of `3.5`; `INTEGER_DIVISION` warning | make one side a float: `7 / 2.0`, `float(a) / b` |
| `%` on floats | "Invalid operands to operator %, float and int" | `fmod()` / `fposmod()` |
| `-2 ** 2` vs `-a ** 2` | `4` vs `-4` | always parenthesize: `-(a ** 2)`, `(-a) ** 2` |
| `a or default` (Python habit) | gives `true`/`false` | `a if a else default` |
| Comparing `String` and `int` with `==` | "Invalid operands 'String' and 'int' in operator '=='" | convert first: `int(s) == n` |
| Floats compared with `==` | `0.1 + 0.2 == 0.3` is false | `is_equal_approx()`, `is_zero_approx()` |
| Assigning an array and expecting a copy | changes appear in both variables | `duplicate()` / `duplicate(true)` / `duplicate_deep()` |
| `node.points.append(p)` on a packed-array property | the property does not change; `CONFUSABLE_TEMPORARY_MODIFICATION` | read into a variable, modify, assign back |
| Untyped array assigned to `Array[T]` | "Trying to assign an array of type "Array" to a variable of type "Array[int]"" | `typed.assign(untyped)` or `untyped as Array[int]` |
| `Array[Child]` passed as `Array[Base]` | "argument 1 should be "Array[Base]" but is "Array[Child]"" | typed arrays are invariant: build an `Array[Base]` |
| `var x := d["key"]` | "Cannot infer the type of "x" variable" | give the type: `var x: int = d["key"]`, or use typed dictionaries |
| `match 1.0:` with branch `1:` | branch not taken | constant patterns check the type too |
| Dictionary pattern without `..` | does not match dictionaries with extra keys | add `..` |
| Subclass `_init()` without `super()` | parent constructor silently skipped | always call `super(...)` in `_init()` |
| Setter calling a helper that assigns the property | "Stack overflow" | assign inside the setter, or use a private backing variable |
| Setter touching child nodes on scene load | `null` errors when the scene opens | `if is_node_ready():` and reapply in `_ready()` |
| Lambda assigning a captured local | the outer variable does not change; even the lambda forgets it on the next call | capture an `Array`/`Dictionary`/object, or use a member |
| Named lambda calling itself by name | "Identifier ... not declared" | store it in a captured container, or use a method |
| Calling a coroutine without `await` | code after the call runs before the coroutine finishes | `await coroutine()`; enable `MISSING_AWAIT` |
| Awaiting in a node that gets freed | the rest of the function silently never runs | check `is_instance_valid()`; avoid long awaits in short-lived objects |
| `@onready var b := $Path as Button` | `b` is silently `null` if the node is not a `Button` (4.8 warns) | `@onready var b: Button = $Path` |
| `@export` + `@onready` on one variable | the inspector value is overwritten (an error by default) | choose one |
| `var label = $Label` without `@onready` | `get_node` fails: the node has no children yet | `@onready` |
| `assert()` with side effects | the side effect disappears in release builds | never put needed code inside `assert` |
| String used as a block comment | `STANDALONE_EXPRESSION` warning in 4.8 | use `#` or `##` comments |
| `extends Inner` of the script's own inner class | 4.8: "Could not find base class" | move the class to its own file, or `extends "res://x.gd".Inner` |
| New `class_name` not found from the command line | "Identifier not declared in the current scope" | run `godot --headless --import` (or open the editor) to rebuild the class cache |
| Expecting `print(obj)` to show the script class | `<RefCounted#...>` | implement `_to_string()` |
| `"%s" % some_array` | formatting error: too many arguments | `"%s" % [some_array]` |
| Reference cycle between `RefCounted` objects | memory never freed | `WeakRef` for back-references, or break the cycle |

---

## 39. Cheat sheet

```gdscript
# Script header
@tool                                   # optional: run in the editor
class_name Player extends CharacterBody2D
## Doc comment for the class.

signal health_changed(old: int, new: int)
enum State { IDLE, RUN, JUMP }
const SPEED: float = 300.0
static var count: int = 0
@export var max_health: int = 100
@export_range(0.0, 1.0, 0.05) var friction: float = 0.2
var state: State = State.IDLE
var health: int = 100:
	set(value):
		var old := health
		health = clampi(value, 0, max_health)
		health_changed.emit(old, health)
@onready var sprite: Sprite2D = $Sprite2D

# Literals
42  0xFF  0b1010  1_000_000  3.14  1e-3  "str"  'str'  """multi"""  r"raw\n"  &"name"  ^"Path:prop"
[1, "a"]  {"k": 1}  {k = 1}  Vector2(1, 2)  Color.RED  null  true  INF  NAN  PI  TAU

# Types
var a: int = 1;  var b := 2.0;  var c: Variant;  var arr: Array[String] = [];  var d: Dictionary[String, int] = {}
x is Node2D;  x is not Node2D;  x as Node2D;  is_instance_of(x, cls);  typeof(x) == TYPE_INT;  type_string(typeof(x))

# Functions, lambdas, callables
func f(a: int, b: int = 2, ...rest: Array) -> int: return a + b + rest.size()
static func helper() -> void: pass
var sq := func(n: int) -> int: return n * n;  sq.call(3)
var cb: Callable = f.bind(5);  cb.call(1)  # f(1, 5)
arr.map(func(x): return x * 2);  arr.filter(...);  arr.reduce(func(acc, x): return acc + x, 0)
arr.sort_custom(func(a, b): return a < b)

# Control flow
if a and not b: pass
elif c or d: pass
else: pass
for i in 10: pass
for i in range(2, 10, 2): pass
for key in dict: pass
while cond:
	if done: break
	continue
match v:
	1, 2: pass
	[var x, ..]: pass
	{"type": "a", ..}: pass
	var n when n > 10: pass
	_: pass

# Classes
class Inner extends RefCounted:
	func _init(p: int) -> void: super()
@abstract class Shape:
	@abstract func area() -> float
super.method();  super(args) in _init

# Signals and await
health_changed.emit(1, 2);  health_changed.connect(_on_changed);  sig.connect(cb, CONNECT_ONE_SHOT)
await get_tree().create_timer(1.0).timeout;  var r = await coroutine();  await get_tree().process_frame

# Errors and output
assert(cond, "msg");  push_error("msg");  push_warning("msg");  printerr("msg");  breakpoint
print(a, b);  prints(a, b);  print_rich("[b]x[/b]");  print_debug(x);  print_stack();  get_stack()
"%s=%d %.2f %5s %x" % [s, i, f, s, i];  "{a} {b}".format({"a": 1, "b": 2})
@warning_ignore("unused_parameter");  @warning_ignore_start("x") ... @warning_ignore_restore("x")
```

| Command | Purpose |
|---|---|
| `godot --headless --no-header --script s.gd` | run a standalone `extends SceneTree` script |
| `godot --headless --check-only --script s.gd` | parse and analyze only |
| `godot --headless --import` | rebuild the global class cache and import assets |
| `godot --headless -d --script s.gd` | command-line debugger |
| `godot --headless -e --lsp-port 6005` | editor with language server, for external tools |
| `godot --doctool DIR --gdscript-docs res://src` | export doc comments as XML |

---

## 40. Official references

- GDScript reference: https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_basics.html
- Static typing in GDScript: https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/static_typing.html
- GDScript exported properties: https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_exports.html
- GDScript warning system: https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/warning_system.html
- GDScript documentation comments: https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_documentation_comments.html
- GDScript format strings: https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_format_string.html
- GDScript style guide: https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_styleguide.html
- Running code in the editor (`@tool`): https://docs.godotengine.org/en/stable/tutorials/plugins/running_code_in_the_editor.html
- Overview of debugging tools: https://docs.godotengine.org/en/stable/tutorials/scripting/debug/overview_of_debugging_tools.html
- Command line tutorial: https://docs.godotengine.org/en/stable/tutorials/editor/command_line_tutorial.html
- External editors (LSP/DAP): https://docs.godotengine.org/en/stable/tutorials/editor/external_editor.html
- Class reference: `@GDScript` https://docs.godotengine.org/en/stable/classes/class_@gdscript.html and `@GlobalScope` https://docs.godotengine.org/en/stable/classes/class_@globalscope.html ; `Array`, `Dictionary`, `String`, `Callable`, `Signal` in the same reference
- Upgrading to Godot 4.8: https://docs.godotengine.org/en/latest/tutorials/migrating/upgrading_to_godot_4.8.html
- Godot 4.8 release page: https://godotengine.org/releases/4.8/
- gdtoolkit (gdformat, gdlint): https://github.com/Scony/godot-gdscript-toolkit
- godot-tools for VS Code: https://github.com/godotengine/godot-vscode-plugin
