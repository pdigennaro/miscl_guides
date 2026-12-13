# The Complete Go Guide

Learn Go by writing small programs, then combine the pieces into a tested HTTP service. Start with chapters 1–8 if this is your first compiled language. If you already write Go, try predicting the output in chapters 5, 9 and 12 before you run the code.

**Edition — 13 December 2026.** Targets [Go 1.27.5](https://go.dev/dl/), the latest stable toolchain at the time of writing. Examples use the standard library. The [Go 1.27 release notes](https://go.dev/doc/go1.27) explain generic methods and other changes. Older compilers may reject some examples.

**How to read the code.** Unless a filename is specified, a block beginning with `package main` replaces your entire `main.go`. Other Go blocks are independent excerpts. Put statements inside `main` and declarations such as methods at package level. Import the packages you use. Your editor's Go extension can usually do this. Shell commands use Bash. The final project gives complete files.

**Verification.** The standalone programs ran with Go 1.27.5 on Linux. Short excerpts were compiled with surrounding declarations and imports where needed. The task API passed its race-enabled tests and a local HTTP smoke test. SQL statements require a PostgreSQL environment and were not executed.

## Contents

1. [Setup and first program](#1-setup-and-first-program)
2. [Variables and types](#2-variables-and-types)
3. [Decisions and loops](#3-decisions-and-loops)
4. [Functions and cleanup](#4-functions-and-cleanup)
5. [Arrays, slices and maps](#5-arrays-slices-and-maps)
6. [Strings, bytes and Unicode](#6-strings-bytes-and-unicode)
7. [Pointers, structs and methods](#7-pointers-structs-and-methods)
8. [Interfaces and API design](#8-interfaces-and-api-design)
9. [Errors and recovery](#9-errors-and-recovery)
10. [Generics and iterators](#10-generics-and-iterators)
11. [Packages, modules and tools](#11-packages-modules-and-tools)
12. [Goroutines and synchronization](#12-goroutines-and-synchronization)
13. [Channels, select and context](#13-channels-select-and-context)
14. [Files, streams and command lines](#14-files-streams-and-command-lines)
15. [JSON, CSV and templates](#15-json-csv-and-templates)
16. [Time, logging and configuration](#16-time-logging-and-configuration)
17. [HTTP and networking](#17-http-and-networking)
18. [SQL and transactions](#18-sql-and-transactions)
19. [Testing, fuzzing and benchmarks](#19-testing-fuzzing-and-benchmarks)
20. [Performance and runtime](#20-performance-and-runtime)
21. [Reflection, embedding and interoperability](#21-reflection-embedding-and-interoperability)
22. [Build a tested task API](#22-build-a-tested-task-api)
23. [Building and releasing](#23-building-and-releasing)
24. [Troubleshooting](#24-troubleshooting)
25. [Quick reference and practice](#25-quick-reference-and-practice)

## 1. Setup and first program

Go compiles packages into executables. Its runtime manages memory, schedules lightweight tasks called goroutines and handles much of the work of waiting for network I/O. You can ship a small command or a long-running server with the same tools.

Follow the [installation instructions](https://go.dev/doc/install) for your operating system and CPU. Open a new terminal. Install the Go extension in VS Code or configure your editor to use `gopls`, the Go language server.

```bash
go version
go env GOOS GOARCH GOROOT GOPATH GOMOD GOTOOLCHAIN
mkdir learn-go
cd learn-go
go mod init example.com/learn
```

`GOROOT` points to the toolchain. `GOPATH` holds downloaded modules and installed commands by default. Keep your own project wherever you like. `go mod init` creates `go.mod` and gives your packages an import prefix. Use a repository path you control for published code.

Save this as `main.go`.

```go
package main

import (
	"fmt"
	"os"
	"strings"
)

func main() {
	name := strings.Join(os.Args[1:], " ")
	if name == "" {
		name = "world"
	}
	fmt.Printf("Hello, %s!\n", name)
}
```

```bash
go fmt ./...
go run . Ada Lovelace
# Hello, Ada Lovelace!
go build -o hello .
./hello
# Hello, world!
go vet ./...
go doc strings.Join
```

- A command starts at `func main()` in package `main`. Returning ends the process, even if other goroutines are running.
- `os.Args[0]` holds the program name. The slice `[1:]` gives all remaining arguments.
- `:=` declares a variable and infers its type. `=` changes its value.
- `go run .` builds the current package and runs it. `go run main.go` only includes the named file, which can hide sibling functions.
- `./...` selects packages recursively. `gofmt -w main.go` formats one file. `go vet` checks suspicious constructs such as mismatched format verbs.

Go inserts most semicolons automatically. Keep the opening brace on the same line as the condition and write `} else {` together. End the last item in a multiline argument list or literal with a comma when the closing delimiter is on its own line.

**Try it.** Replace `strings.Join` with `strings.ToUpper(strings.Join(os.Args[1:], " "))`. Why does the default greeting stay lowercase? The fallback assignment runs later.

## 2. Variables and types

Every variable has a static type and a usable initial value called its zero value. Whether that value makes sense for your application is a separate question.

| Type | Zero | Typical use |
|---|---|---|
| `bool` | `false` | conditions |
| `string` | `""` | immutable bytes, often UTF-8 |
| `int`, `uint` | `0` | counts, indexes, unsigned arithmetic |
| `int8` through `int64` and unsigned equivalents | `0` | fixed-width formats |
| `byte`, `rune` | `0` | aliases for `uint8` and `int32` |
| `float32`, `float64` | `0` | approximate real numbers |
| `complex64`, `complex128` | `0` | real and imaginary parts |
| arrays, structs | each element or field zeroed | fixed collections, records |
| pointers, slices, maps, channels, functions, interfaces | `nil` | absence or uninitialized state |

```go
var visits int
var city = "Rome"
active := true
x, y := 10, 20
x, y = y, x
x, z := 30, 40                             // reuses x in this block and declares z
fmt.Println(visits, city, active, x, y, z) // 0 Rome true 30 10 40
```

Use `var` at package level or for an explicit zero value. Inside a function, `:=` needs at least one new non-blank name in the current block. The blank identifier `_` discards a result. Unused local variables and ordinary unused imports are compilation errors.

### Scope and shadowing

```go
total := 10
if discount := 3; discount > 0 {
	total := total - discount
	fmt.Println(total) // 7
}
fmt.Println(total) // 10
```

The inner declaration creates another variable. Use `total = total - discount` to change the outer one. A common bug is declaring a new `err` inside an `if` and checking the old one afterward.

### Constants and numbers

```go
const (
	KiB = 1 << (10 * (iota + 1))
	MiB
	GiB
)
const mask = 0b1010
const mode = 0o640
const color = 0xFF_AA_00
fmt.Println(KiB, MiB, GiB)                   // 1024 1048576 1073741824
fmt.Println(7/2, 7%2, float64(7)/2)          // 3 1 3.5
fmt.Println(mask&2, mask|1, mask^2, mask&^2) // 2 11 8 8
```

`iota` starts at zero in each constant group and advances per constant specification. A missing expression repeats the previous expression with the new index. Untyped numeric constants keep high precision until a type is required. `const n uint8 = 256` fails at compile time. Converting a runtime integer to a narrower type keeps the low bits.

```go
n := 300
fmt.Println(uint8(n))                // 44
fmt.Println(int(7.9 + float64(n)))   // 307
fmt.Println(min(4, 7), max(1, 3, 2)) // 4 3
c := complex(2.0, -3.0)
fmt.Println(real(c), imag(c)) // 2 -3
```

`int` is 32 or 64 bits depending on the target. Check ranges before narrowing. Integer division truncates toward zero. Runtime integer overflow does not raise an exception. Use `math/big` for arbitrary precision. Store money in integer minor units with an explicit currency and rounding policy.

Operator precedence, highest first, is `* / % << >> & &^`, then `+ - | ^`, comparisons, `&&`, then `||`. Logical operators short-circuit. `p != nil && p.Active` checks the pointer before reading the field. `i++` and `i--` are statements.

### Defined types and aliases

```go
type UserID int64
type OrderID int64
type LegacyID = UserID

var user UserID = 42
var old LegacyID = user
order := OrderID(user)
fmt.Println(old, order)
```

A defined type creates a distinction the compiler can enforce. An alias gives the same type another spelling, useful during migrations. An explicit conversion may be legal yet meaningless for the domain.

## 3. Decisions and loops

```go
package main

import (
	"fmt"
	"strconv"
)

func classify(raw string) string {
	n, err := strconv.Atoi(raw)
	if err != nil {
		return "invalid"
	}
	switch {
	case n < 0:
		return "negative"
	case n == 0:
		return "zero"
	case n%2 == 0:
		return "positive even"
	default:
		return "positive odd"
	}
}

func main() {
	for _, raw := range []string{"-2", "0", "6", "7", "?"} {
		fmt.Println(raw, classify(raw))
	}
}
```

An expressionless `switch` selects the first true case. An expression switch compares against a value. Cases end automatically. `fallthrough` runs the next case body unconditionally and is rarely useful.

```go
switch day := time.Now().Weekday(); day {
case time.Saturday, time.Sunday:
	fmt.Println("weekend")
default:
	fmt.Println("weekday")
}
```

Go uses `for` for every loop shape.

```go
for i := 3; i > 0; i-- {
	fmt.Println(i)
}
n := 8
for n > 1 {
	n /= 2
}
for i := range 3 {
	fmt.Println(i)
} // 0 1 2
for {
	if n == 1 {
		break
	}
	n--
}
```

`continue` skips the rest of the iteration. A label can exit an outer loop without a flag.

```go
rows := [][]int{{1, 2}, {3, 4}}
search:
for i, row := range rows {
	for j, v := range row {
		if v == 3 {
			fmt.Println(i, j) // 1 0
			break search
		}
	}
}
```

| `range` source | First value | Second value |
|---|---|---|
| array or slice | index | element copy |
| string | byte offset | decoded rune |
| map | key | value copy |
| channel | received value | none |
| integer `n` | zero through `n-1` | none |
| iterator function | yielded arguments | up to two total |

With modern language versions, loop variables declared by the loop using `:=` are distinct per iteration. Variables assigned with `=` are reused. Copies can still refer to shared data.

## 4. Functions and cleanup

Parameters are passed by value. A function can return several results, take another function as input or return one that remembers local state.

```go
package main

import "fmt"

func sum(nums ...int) int {
	total := 0
	for _, n := range nums {
		total += n
	}
	return total
}

func counter(start int) func() int {
	return func() int {
		start++
		return start
	}
}

func split(n int) (left, right int) {
	left = n / 2
	right = n - left
	return left, right
}

func main() {
	values := []int{2, 3, 5}
	fmt.Println(sum(), sum(1, 2), sum(values...)) // 0 3 10
	next := counter(10)
	fmt.Println(next(), next()) // 11 12
	fmt.Println(split(9))       // 4 5
}
```

- A variadic parameter must come last. Passing `values...` shares the slice backing array.
- A closure captures variables. Two calls to `counter` create independent state. Concurrent calls to the same counter need synchronization.
- Named results can clarify what two values mean. Explicit returns help readers follow longer functions.
- Functions can be `nil`. Calling a nil function panics. Functions can only be compared to `nil`.

### Defer

```go
func example() {
	n := 1
	defer fmt.Println("argument", n)
	defer func() { fmt.Println("closure", n) }()
	n = 2
	fmt.Println("body")
}
```

Calling `example` prints `body`, `closure 2`, then `argument 1`. Deferred calls run in reverse order when the surrounding function returns. Go evaluates the arguments immediately when it encounters the defer statement. The closure reads `n` later.

Acquire a resource, check the error, then immediately schedule cleanup. A defer inside a loop waits until the function returns. Use a helper per iteration when processing many files.

```go
func writeFile(path string, data []byte) (err error) {
	f, err := os.Create(path)
	if err != nil {
		return err
	}
	defer func() { err = errors.Join(err, f.Close()) }()
	_, err = f.Write(data)
	return err
}
```

The named result lets cleanup report a delayed write failure. `os.Create` truncates an existing file. For important data, consider writing a temporary file and replacing the target after a successful close.

## 5. Arrays, slices and maps

### Arrays have value semantics

```go
a := [...]int{10, 20, 30}
b := a
b[0] = 99
fmt.Println(a, b) // [10 20 30] [99 20 30]
var digest [32]byte
fmt.Println(len(digest)) // 32
```

Length is part of an array's type. Arrays with comparable elements can be map keys. A slice describes a window onto an array using a pointer, length and capacity.

### Predict the append

```go
package main

import (
	"fmt"
	"slices"
)

func main() {
	a := []int{10, 20, 30, 40}
	left := a[:2]
	fmt.Println(len(left), cap(left)) // 2 4
	left = append(left, 99)
	fmt.Println(a) // [10 20 99 40]

	limited := a[:2:2]
	grown := append(limited, 77)
	fmt.Println(a, grown) // [10 20 99 40] [10 20 77]

	own := slices.Clone(a)
	own[0] = -1
	fmt.Println(a[0], own[0]) // 10 -1
}
```

`a[low:high:max]` has length `high-low` and capacity `max-low`. Limiting capacity forces a new array when a nonempty append exceeds it. Existing elements still alias until then. Always keep the slice returned by `append`. The capacity growth factor is an implementation detail.

```go
queue := make([]string, 0, 3)
queue = append(queue, "red", "blue", "green")
queue = slices.Delete(queue, 1, 2)
fmt.Println(queue) // [red green]
dst := make([]string, len(queue))
copied := copy(dst, queue)
clear(queue)
fmt.Println(copied, dst, len(queue)) // 2 [red green] 2
```

`make([]T, n)` already has `n` elements. If you intend to append `n` items, start at length zero. `copy` handles overlap and returns the smaller length. `clear` zeroes visible elements. `s[:0]` resets length and retains storage. Clone a small subslice to release a large backing array once all other references are gone. Clones are shallow for elements containing pointers, maps or slices.

### Maps and deterministic output

```go
package main

import (
	"fmt"
	"maps"
	"slices"
	"strings"
)

func main() {
	counts := make(map[string]int)
	for word := range strings.FieldsSeq("go build go test") {
		counts[word]++
	}
	n, found := counts["run"]
	fmt.Println(n, found) // 0 false
	for _, word := range slices.Sorted(maps.Keys(counts)) {
		fmt.Println(word, counts[word])
	}
	delete(counts, "test")
	clear(counts)
	fmt.Println(len(counts)) // 0
}
```

A missing key reads as the value type's zero. Use the second result to distinguish missing from present with zero. Map iteration order is unspecified. A nil map permits reads and deletion but a write panics. A nil slice accepts append. Both have length zero.

Map elements are not addressable. To change one field, take a copy and put it back.

```go
type Stats struct{ Hits int }
byPage := map[string]Stats{}
s := byPage["/"]
s.Hits++
byPage["/"] = s
```

A struct key can replace a nested map, for example `map[struct{ City, Day string }]int`. Keys must support equality. An interface key holding a slice panics during hashing. Concurrent reads are fine when nobody writes. Protect shared updates, including iteration concurrent with a write.

## 6. Strings, bytes and Unicode

A Go string can contain any bytes. Source literals normally contain UTF-8. Indexing yields a byte. A rune represents a code point. A displayed symbol may consist of several code points.

```go
package main

import (
	"fmt"
	"unicode/utf8"
)

func main() {
	s := "Aé🐹"
	fmt.Println(len(s), utf8.RuneCountInString(s)) // 7 3
	for offset, r := range s {
		fmt.Printf("%d %U %c\n", offset, r, r)
	}
	fmt.Println(string([]rune(s)[1:]))    // é🐹
	fmt.Println(utf8.ValidString("\xff")) // false
}
```

Offsets are 0, 1 and 3. Slicing at byte 2 would split `é`. Iteration over invalid UTF-8 yields the replacement character and advances one byte per invalid encoding. Unicode normalization and grapheme segmentation require additional care.

```go
raw := "  host=localhost  "
key, value, ok := strings.Cut(strings.TrimSpace(raw), "=")
fmt.Println(key, value, ok)
base, ext, _ := strings.CutLast("memo.old.md", ".") // Go 1.27
fmt.Println(base, ext)                              // memo.old md
fmt.Println(strings.EqualFold("Go", "GO"))          // true
fmt.Println(strconv.Itoa(65), string(rune(65)))     // 65 A
```

Use double quotes for escapes, single quotes for a rune and backticks for raw literals such as regular expressions. `strings.Fields` splits on runs of whitespace. `strings.Split` preserves empty fields between adjacent separators. For repeated concatenation, use `strings.Join` or a builder.

```go
var b strings.Builder
for i := range 3 {
	fmt.Fprintf(&b, "item-%d\n", i)
}
fmt.Print(b.String())
```

Avoid copying a nonzero builder. Use `bytes.Buffer` when you also need a reader. Use `strconv.ParseInt(s, 10, 64)` to require decimal input and check the returned error.

| Format | Meaning |
|---|---|
| `%v`, `%+v`, `%#v` | default, field names for structs, Go representation |
| `%T`, `%p` | type, pointer |
| `%d`, `%08b`, `%x` | decimal, padded binary, hex |
| `%.2f`, `%t` | two decimals, boolean |
| `%s`, `%q`, `%c`, `%U` | text, quoted, character, Unicode |
| `%%` | literal percent |

## 7. Pointers, structs and methods

A pointer contains an address or `nil`. `&x` takes the address of an addressable value. `*p` accesses the value it points to. Passing a pointer copies the address, so caller and callee can change the same object.

```go
n := 4
p := &n
*p *= 3
fmt.Println(n) // 12
zero := new(int)
enabled := new(true)         // pointer initialized from an expression
fmt.Println(*zero, *enabled) // 0 true
```

`new(T)` gives a pointer to a zero value. `make` initializes a slice, map or channel and returns the value directly. Returning the address of a local is safe. The compiler decides where to store it.

```go
package main

import (
	"errors"
	"fmt"
)

type Stock struct {
	SKU       string
	available int
}

func NewStock(sku string, n int) (*Stock, error) {
	if sku == "" || n < 0 {
		return nil, errors.New("invalid stock")
	}
	return &Stock{SKU: sku, available: n}, nil
}

func (s *Stock) Take(n int) error {
	if n <= 0 || n > s.available {
		return errors.New("invalid quantity")
	}
	s.available -= n
	return nil
}

func (s *Stock) String() string {
	return fmt.Sprintf("%s (%d left)", s.SKU, s.available)
}

func main() {
	s, err := NewStock("tea", 5)
	if err != nil {
		fmt.Println(err)
		return
	}
	if err := s.Take(2); err != nil {
		fmt.Println(err)
		return
	}
	fmt.Println(s) // tea (3 left)
}
```

Uppercase initial letters export names to other packages. Lowercase fields remain accessible throughout their package. Keyed literals make field names visible and survive field reordering. A constructor is an ordinary function. Prefer a useful zero value where possible.

### Choosing receivers

- `func (s Stock) ...` receives a copy. Suitable for small independent values such as coordinates.
- `func (s *Stock) ...` can mutate the original. Prefer it for large objects and types containing locks. Keep receiver choices consistent.
- For an addressable variable `v`, the compiler can translate `v.Take(1)` into `(&v).Take(1)`. This convenience does not change interface satisfaction.
- `take := s.Take` captures the receiver. `take(1)` calls it later. The method expression `(*Stock).Take` takes a receiver as its first argument.
- A nil pointer receiver can run code that checks for nil. Dereferencing it panics.

### Composition and embedding

```go
type Point struct{ X, Y int }

func (p Point) Area() int { return p.X * p.Y }

type Tile struct {
	Point
	Label string
}
```

With `t := Tile{Point: Point{X: 3, Y: 4}, Label: "wall"}` you can call `t.Area()` or `t.Point.Area()`. Embedding promotes accessible fields and methods. The embedded method still receives a `Point`. When two paths at the same depth expose the same name, qualify the selector. Use named fields when you want explicit boundaries.

Structs are comparable when all fields are comparable. Copying a struct with a slice copies the slice descriptor. Mutating the underlying elements can affect both copies.

## 8. Interfaces and API design

An interface describes behavior. A type satisfies it by having the required methods with exactly matching signatures. There is no registration step.

```go
package main

import (
	"bytes"
	"fmt"
	"io"
	"os"
)

func greet(w io.Writer, name string) error {
	_, err := fmt.Fprintf(w, "Hello, %s!\n", name)
	return err
}

func main() {
	var buf bytes.Buffer
	if err := greet(&buf, "Ada"); err != nil {
		panic(err)
	}
	fmt.Print(buf.String())
	if err := greet(os.Stdout, "Lin"); err != nil {
		panic(err)
	}
}
```

The caller chooses the destination. A test can inspect an in-memory buffer. The same function can write to a file or HTTP response. Define small interfaces near their consumers, especially when only one method of a larger client is needed.

```go
type ReadCloser interface {
	io.Reader
	io.Closer
}

var _ ReadCloser = (*os.File)(nil)
```

The assignment checks compatibility at compile time. The method set of `T` includes its value receiver methods. That of `*T` includes both pointer and value receiver methods, with additional rules for embedding.

### Dynamic types and nil

```go
var p *bytes.Buffer
var w io.Writer = p
fmt.Println(p == nil, w == nil) // true false
buf, ok := w.(*bytes.Buffer)
fmt.Println(buf == nil, ok) // true true
```

An interface is nil when it holds neither a dynamic type nor a value. Here it holds the type `*bytes.Buffer` and a nil pointer. Return an explicit `nil` when an `error` result means success. Comparing two interface values can panic if both hold the same uncomparable dynamic type.

```go
func describe(v any) string {
	switch x := v.(type) {
	case nil:
		return "missing"
	case string:
		return strings.ToUpper(x)
	case fmt.Stringer:
		return x.String()
	default:
		return fmt.Sprintf("type %T", x)
	}
}
```

`any` aliases `interface{}`. A type assertion `v.(string)` panics on mismatch. The two-result form `s, ok := v.(string)` lets you handle it. Use a type switch for a small number of alternatives. For behavior shared by many types, prefer a method.

### Designing a package

Start with the call you want to write. A reporting package might export `Write(w io.Writer, rows []Row) error`. The caller owns the writer and decides when to close it. Document whether the function retains rows, mutates them, starts background work or supports concurrent calls. These details matter as much as the signature.

## 9. Errors and recovery

Errors are ordinary values implementing `Error() string`. Check them near their source. Add the operation and relevant identifiers as an error crosses a boundary. Log once where you decide what to do.

```go
package main

import (
	"errors"
	"fmt"
	"strconv"
)

var ErrRange = errors.New("port outside 1..65535")

func port(raw string) (int, error) {
	n, err := strconv.Atoi(raw)
	if err != nil {
		return 0, fmt.Errorf("parse port %q: %w", raw, err)
	}
	if n < 1 || n > 65535 {
		return 0, ErrRange
	}
	return n, nil
}

func main() {
	for _, raw := range []string{"8080", "0", "abc"} {
		n, err := port(raw)
		if err == nil {
			fmt.Println("listen", n)
			continue
		}
		if errors.Is(err, ErrRange) {
			fmt.Println("out of range")
			continue
		}
		if e, ok := errors.AsType[*strconv.NumError](err); ok {
			fmt.Println("bad number", e.Num)
			continue
		}
		fmt.Println(err)
	}
}
```

| Need | Use |
|---|---|
| a new message | `errors.New("empty name")` |
| contextual message with a cause | `fmt.Errorf("read %s: %w", name, err)` |
| match a known error through wrappers | `errors.Is(err, fs.ErrNotExist)` |
| extract a concrete error | `errors.AsType[*os.PathError](err)` |
| older code using an output pointer | `var pe *os.PathError` then `errors.As(err, &pe)` |
| preserve several failures | `errors.Join(writeErr, closeErr)` |

Wrapping makes a cause observable to callers. Decide whether callers should depend on it. Two separately created errors with identical messages usually have distinct identities. Avoid matching message strings.

### Custom error types

```go
type FieldError struct {
	Field string
	Err   error
}

func (e *FieldError) Error() string { return e.Field + ": " + e.Err.Error() }
func (e *FieldError) Unwrap() error { return e.Err }
```

Return `&FieldError{Field: "port", Err: ErrRange}`. Callers can extract the field or match the underlying range error. Keep confidential values out of messages.

### Panic and recover

`panic` unwinds the current goroutine and runs deferred functions. An unrecovered panic terminates the process. Reserve it for violated invariants or initialization failures where continuing is impossible. Expected input failures belong in error returns.

```go
func runPlugin(f func()) (err error) {
	defer func() {
		if v := recover(); v != nil {
			err = fmt.Errorf("plugin panicked: %v", v)
		}
	}()
	f()
	return nil
}
```

`recover` must be called directly inside a deferred function in the panicking goroutine. Execution returns from `runPlugin` after recovery. In a real isolation boundary, record a stack with `runtime/debug.Stack` and consider whether shared state is still valid. `os.Exit` and `log.Fatal` skip pending defers. Keep exit decisions in `main` after cleanup has completed.

## 10. Generics and iterators

Use a type parameter when one algorithm works for a family of types and the relationship between input and output types matters.

```go
package main

import "fmt"

type Set[T comparable] map[T]struct{}

func (s Set[T]) Add(v T)      { s[v] = struct{}{} }
func (s Set[T]) Has(v T) bool { _, ok := s[v]; return ok }

type Number interface{ ~int | ~int64 | ~float64 }

func Sum[T Number](xs []T) T {
	var total T
	for _, x := range xs {
		total += x
	}
	return total
}

type Cents int64

func main() {
	names := make(Set[string])
	names.Add("Ada")
	fmt.Println(names.Has("Ada"))      // true
	fmt.Println(Sum([]Cents{100, 25})) // 125
	fmt.Println(Sum[int](nil))         // 0
}
```

- `T any` permits every type. Operations must be valid for every type admitted by the constraint.
- `comparable` lets you use equality and map keys. Interface arguments can still encounter uncomparable dynamic values.
- `~int64` admits types whose underlying type is `int64`. A bare `int64` term excludes a defined type like `Cents`.
- `|` forms a union. Interfaces with type terms such as `Number` serve as constraints only.
- `func Clone[S ~[]E, E any](s S) S` preserves a named slice type. The standard library already offers `slices.Clone`.
- `cmp.Ordered` covers ordered built-in families. `cmp.Compare` handles floating-point NaNs consistently. Supply a comparator for domain-specific order.

### Generic methods in Go 1.27

The receiver can already supply type parameters. A method can now introduce additional ones. Here the queue stores strings and the caller chooses what a successful conversion returns.

```go
package main

import (
	"fmt"
	"strconv"
)

type Queue[T any] []T

func (q *Queue[T]) PopAs[R any](parse func(T) (R, error)) (R, error) {
	var zero R
	if len(*q) == 0 {
		return zero, fmt.Errorf("empty queue")
	}
	v, err := parse((*q)[0])
	if err != nil {
		return zero, err
	}
	var empty T
	(*q)[0] = empty
	*q = (*q)[1:]
	return v, nil
}

func main() {
	q := Queue[string]{"42", "true"}
	n, err := q.PopAs(strconv.Atoi)
	fmt.Println(n, err) // 42 <nil>
	b, err := q.PopAs[bool](strconv.ParseBool)
	fmt.Println(b, err) // true <nil>
}
```

The method leaves the first item in place if parsing fails. Clearing the slot avoids retaining references. The compiler infers `R` from the callback in the first call. Generic methods cannot be declared as interface requirements. For an interface, put type parameters on the interface itself, for example `type Source[T any] interface { Next() (T, bool) }`.

### Lazy iteration and early termination

An `iter.Seq[T]` is a function that accepts `yield func(T) bool`. The caller's loop supplies that callback. Return as soon as it says to stop.

```go
package main

import (
	"fmt"
	"iter"
	"slices"
)

func Evens(limit int) iter.Seq[int] {
	return func(yield func(int) bool) {
		for i := range limit {
			if i%2 == 0 && !yield(i) {
				return
			}
		}
	}
}

func main() {
	for n := range Evens(100) {
		fmt.Println(n)
		if n == 4 {
			break
		}
	}
	fmt.Println(slices.Collect(Evens(8))) // [0 2 4 6]
}
```

`iter.Seq2[K,V]` yields pairs. `maps.All` and `slices.All` produce pairs. `slices.Values` produces elements. `slices.Sorted` materializes and sorts an iterator. To manually advance, use `next, stop := iter.Pull(seq)` and `defer stop()`, then call `v, ok := next()`. Document single-use sequences such as streams. Avoid hiding read errors when designing an iterator over a file.

## 11. Packages, modules and tools

A **file** imports its own dependencies. A **package** combines files from a directory for one build. A **module** versions one or more packages together. A **workspace** lets the Go command use local copies of several modules.

```text
learn-go/
├── go.mod
├── cmd/
│   └── report/
│       └── main.go
└── internal/
    └── stats/
        ├── stats.go
        └── stats_test.go
```

For module `example.com/learn`, file `internal/stats/stats.go` can contain the following.

```go
// Package stats summarizes measurements.
package stats

// Mean returns the arithmetic mean and whether xs contained a value.
func Mean(xs []float64) (float64, bool) {
	if len(xs) == 0 {
		return 0, false
	}
	var sum float64
	for _, x := range xs {
		sum += x
	}
	return sum / float64(len(xs)), true
}
```

Use `import "example.com/learn/internal/stats"` and call `stats.Mean` from the command. Run `go run ./cmd/report` after adding its main function. Packages under `internal` can only be imported from within the subtree rooted at the parent of `internal`. The `cmd` directory is a convention.

Imports form a directed acyclic graph. Break a cycle by moving shared concepts down a level or accepting an interface in the consumer. Imports initialize before their importers, then package variables initialize according to dependencies, then `init` functions run. Prefer explicit setup with error returns for configuration and connections. A blank import such as `import _ "time/tzdata"` requests initialization side effects.

### Dependency workflow

```bash
go env GOMOD GOWORK GOPROXY
go list ./...
go list -m all
go list -m -u all
go mod graph
go mod tidy
go mod verify
go test ./...
```

- `go.mod` declares module path, minimum Go version and dependency requirements. The `go` directive also controls language features. A newer compiler alone may leave a module in an older language mode.
- `go.sum` records checksums. Commit it when generated. Minimal version selection normally chooses the highest required minimum per module path in the graph. The checksum file is not a version lock.
- For an existing module, `go get go@1.27.5` updates its Go requirement. Review the diff, run `go mod tidy` and test. `GOTOOLCHAIN=local` disables automatic selection of a newer toolchain for that command.
- `go get example.org/lib@latest` is a template for changing a dependency. Replace the path with a real module. Review and commit the resolved version. `go get example.org/lib@none` removes a requirement and can change dependent versions.
- `go install example.org/tool@latest` installs a command independently. `go get -tool example.org/tool@latest` tracks a project tool, then `go tool tool` runs it. Pin versions for reproducible CI.
- `go mod vendor` copies dependencies for builds using `-mod=vendor`. Regenerate after dependency changes.
- A breaking v2 release generally needs a module path ending in `/v2` and corresponding import updates. Use semantic version tags such as `v2.1.0`.
- `replace` can redirect a module to a local checkout. Local replacements do not follow your library into downstream builds. Use a workspace for routine multi-module development.

```bash
# From the common parent of two existing modules
go work init ./app ./lib
go work use ./other-module
go work sync
# From inside app, check what a standalone consumer sees
GOWORK=off go test ./...
```

Set `GOPRIVATE` for private module path prefixes according to your organization's configuration. Use `go mod why -m MODULE` to trace a dependency. Read the [module reference](https://go.dev/ref/mod) for proxies, checksum verification and version resolution.

## 12. Goroutines and synchronization

Concurrency lets tasks make progress independently. Parallelism means work executes simultaneously. Starting a goroutine guarantees neither a start order nor a speedup. Begin with sequential code and identify which operations can overlap.

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	input := []int{2, 4, 6}
	result := make([]int, len(input))
	var wg sync.WaitGroup
	for i, n := range input {
		wg.Go(func() { result[i] = n * n })
	}
	wg.Wait()
	fmt.Println(result) // [4 16 36]
}
```

Each task owns a distinct slot. The slice header stays unchanged. `Wait` ensures writes are visible before printing. `WaitGroup.Go` starts and accounts for a task. Its function must not panic. Older code uses `wg.Add(1)` before launching and `defer wg.Done()` inside the goroutine. Adding inside the goroutine can let `Wait` return early.

### Protect the invariant

```go
type Inventory struct {
	mu    sync.Mutex
	items map[string]int
}

func (s *Inventory) Add(key string, n int) {
	s.mu.Lock()
	defer s.mu.Unlock()
	if s.items == nil {
		s.items = make(map[string]int)
	}
	s.items[key] += n
}

func (s *Inventory) Snapshot() map[string]int {
	s.mu.Lock()
	defer s.mu.Unlock()
	return maps.Clone(s.items)
}
```

Protect the whole read-modify-write operation. Returning the original map would let callers evade the lock. A shallow clone works here because values are integers. Avoid copying synchronization primitives after use. Keep slow callbacks and network I/O outside locks when possible.

| Primitive | Good fit | Common mistake |
|---|---|---|
| `sync.Mutex` | related fields change together | forgetting a read also needs protection |
| `sync.RWMutex` | measured read contention | attempting to upgrade a read lock |
| `sync.OnceValues` | initialize once and cache two return values | caching a transient error forever |
| `sync.Cond` | wait for a predicate under a lock | omitting the loop around `Wait` |
| `sync.Map` | mostly write-once keys or disjoint writers | assuming iteration is a snapshot |
| `atomic.Int64` | independent counter | expecting two atomic fields to update together |
| `atomic.Pointer[T]` | publish an immutable snapshot | mutating it after publication |
| `sync.Pool` | optional temporary buffer reuse | relying on a pooled object being retained |

```go
var hits atomic.Int64
hits.Add(1)
fmt.Println(hits.Load()) // 1

load := sync.OnceValues(func() ([]byte, error) {
	return os.ReadFile("config.json")
})
data, err := load()
fmt.Println(len(data), err)
```

This uses `sync/atomic`. Treat the cached bytes as immutable. For a compare-and-swap operation, read the old value, compute a candidate and retry if another writer won. Prefer a lock when retries or multiple invariants complicate the code.

### Memory visibility

A data race occurs when concurrent accesses to the same memory include a write, lack required ordering and are not all atomic. A mutex unlock followed by a later lock, a send and its corresponding receive, or a completed task and its unblocked wait establish ordering. Sleeping for a millisecond does not. See the [Go memory model](https://go.dev/ref/mem).

Run `go test -race ./...` on supported platforms. The detector finds races on exercised paths. You still need tests for deadlocks, missed work and ordering bugs.

## 13. Channels, select and context

A channel carries typed values. An unbuffered send waits for a receiver. A buffered send can proceed while there is space. A buffer bounds queued values and absorbs bursts. It does not fix a missing consumer.

```go
ch := make(chan string, 1)
ch <- "done"
close(ch)
v, ok := <-ch
fmt.Println(v, ok) // done true
v, ok = <-ch
fmt.Println(v, ok) // "" false
```

| Channel state | Send | Receive | Close |
|---|---|---|---|
| nil | blocks forever | blocks forever | panic |
| open | waits for space or a receiver | waits for a value | succeeds |
| closed | panic | drains then returns zero and false | panic |

The sender responsible for knowing that all sends are finished normally closes the channel. A channel carrying one result often needs no close. `for v := range ch` needs closure to terminate. A send copies a value, so sending a slice still shares its backing array.

### Select and cancellation

```go
func forward(ctx context.Context, in <-chan int, out chan<- int) error {
	for {
		select {
		case <-ctx.Done():
			return ctx.Err()
		case n, ok := <-in:
			if !ok {
				return nil
			}
			select {
			case out <- n:
			case <-ctx.Done():
				return ctx.Err()
			}
		}
	}
}
```

`<-chan T` is receive-only and `chan<- T` is send-only. Either blocking point can be interrupted. If several cases are ready, selection is pseudo-random. Cancellation has no automatic priority. Assign a channel variable to nil to disable its case, useful after one of several inputs closes. A `default` case makes selection nonblocking and can cause a busy loop.

```go
ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
defer cancel()
req, err := http.NewRequestWithContext(ctx, http.MethodGet, url, nil)
if err != nil {
	return err
}
```

Pass a context as the first parameter through the call chain. Use `r.Context()` for HTTP request work. `context.Background()` is a root and `context.TODO()` marks unfinished propagation. Call the cancel function to release resources early. A deadline signals cancellation. It cannot stop code that ignores it.

Use `context.WithCancelCause` and `context.Cause` for a specific failure. Store only request-scoped metadata in context values, using a private key type. Pass dependencies and ordinary options explicitly.

### A bounded worker pool

This version keeps input order, limits active calls and propagates the first cancellation cause. The producer runs in the caller, so it cannot outlive the function.

```go
package main

import (
	"context"
	"errors"
	"fmt"
	"sync"
)

func Parallel[T, R any](parent context.Context, limit int, xs []T,
	work func(context.Context, T) (R, error)) ([]R, error) {
	if limit < 1 {
		return nil, errors.New("limit must be positive")
	}
	ctx, cancel := context.WithCancelCause(parent)
	defer cancel(nil)
	out := make([]R, len(xs))
	jobs := make(chan int)
	var wg sync.WaitGroup
	for range min(limit, len(xs)) {
		wg.Go(func() {
			for i := range jobs {
				if ctx.Err() != nil {
					return
				}
				v, err := work(ctx, xs[i])
				if err != nil {
					cancel(fmt.Errorf("item %d: %w", i, err))
					return
				}
				out[i] = v
			}
		})
	}
send:
	for i := range xs {
		select {
		case jobs <- i:
		case <-ctx.Done():
			break send
		}
	}
	close(jobs)
	wg.Wait()
	if err := context.Cause(ctx); err != nil {
		return nil, err
	}
	return out, nil
}

func main() {
	square := func(ctx context.Context, x int) (int, error) {
		if x < 0 {
			return 0, errors.New("negative input")
		}
		return x * x, nil
	}
	for _, xs := range [][]int{{2, 3, 4}, {1, -2}} {
		values, err := Parallel(context.Background(), 2, xs, square)
		fmt.Println(values, err)
	}
}
```

The first line prints `[4 9 16] <nil>`. The second reports `item 1: negative input`. A worker waiting for another index exits when the producer closes `jobs`. A worker already inside `work` needs that function to respect the context. The callback must be safe to run concurrently and must not panic.

For streaming input, replace the output slice with a results channel. Let a coordinator wait for all workers and then close results. Drain results concurrently with production, or arrange cancellation when the consumer stops. Waiting for all workers before reading an unbuffered results channel deadlocks.

## 14. Files, streams and command lines

`io.Reader` fills a caller-provided byte slice and returns a count and error. `io.Writer` consumes bytes. This common vocabulary lets you compose files, memory, compression and network connections.

```go
func consume(r io.Reader) error {
	buf := make([]byte, 4096)
	for {
		n, err := r.Read(buf)
		if n > 0 {
			fmt.Printf("%q\n", buf[:n])
		}
		if err == io.EOF {
			return nil
		}
		if err != nil {
			return err
		}
	}
}
```

Process bytes before checking the error because the final read may return both. Copy bytes you retain beyond the next read. Use `io.ReadFull` when an exact record size matters. `io.ReadAll` is convenient for bounded data. `io.LimitReader(r, n+1)` lets you detect oversized data by checking whether the length exceeds `n`.

```go
func copyText(dst io.Writer, src io.Reader) error {
	w := bufio.NewWriter(dst)
	if _, err := io.Copy(w, src); err != nil {
		return err
	}
	return w.Flush()
}
```

`io.MultiWriter` sends a stream to several destinations. `io.TeeReader` copies bytes as they are read. `io.Pipe` connects a writer to a reader with backpressure. Close both ends appropriately, using `CloseWithError` to propagate failure. A gzip writer needs `Close` to finish its trailer before closing the underlying file.

### A complete line filter

```go
package main

import (
	"bufio"
	"flag"
	"fmt"
	"io"
	"os"
	"strings"
)

func filter(r io.Reader, w io.Writer, prefix string) error {
	s := bufio.NewScanner(r)
	s.Buffer(make([]byte, 4096), 1024*1024)
	for s.Scan() {
		line := s.Text()
		if strings.HasPrefix(line, prefix) {
			if _, err := fmt.Fprintln(w, line); err != nil {
				return err
			}
		}
	}
	return s.Err()
}

func main() {
	prefix := flag.String("prefix", "", "keep lines beginning with this text")
	flag.Parse()
	if err := filter(os.Stdin, os.Stdout, *prefix); err != nil {
		fmt.Fprintln(os.Stderr, err)
		os.Exit(1)
	}
}
```

```bash
printf 'info ready\nerror missing\n' | go run . -prefix error
# error missing
```

`Scanner` removes line terminators by default. It has a token size limit. Here the buffer can grow to 1 MiB. Use `bufio.Reader` for longer or more specialized protocols. `Scanner.Bytes` may be overwritten by the next scan. `Scanner.Text` gives a stable string.

### Paths and file systems

```go
func readNote(dir, name string) ([]byte, error) {
	root, err := os.OpenRoot(dir)
	if err != nil {
		return nil, err
	}
	defer root.Close()
	return root.ReadFile(name)
}
```

Use `path/filepath` for native paths and `path` for slash-separated paths. `filepath.Join` cleans components. Use `os.Root` to constrain operations to a directory tree, bearing in mind its [platform and filesystem limits](https://pkg.go.dev/os#Root). Apply size limits separately.

- `os.ReadFile` and `os.WriteFile` work well for small files. A creation mode such as `0o600` is subject to the process umask and does not change existing file permissions.
- `os.MkdirAll(dir, 0o755)` creates missing parents. `os.CreateTemp` gives an open temporary file. Close it and remove it when finished.
- `os.ReadDir` lists entries. `filepath.WalkDir` walks a tree. Handle the callback error before inspecting the entry.
- `io/fs.FS` abstracts read-only trees. Use `os.DirFS` for trusted directories, `embed.FS` for packaged assets and `testing/fstest.MapFS` for tests.
- `os.LookupEnv` distinguishes an empty environment variable from an absent one. Validate configuration once at startup.
- `exec.CommandContext(ctx, "go", "version").Output()` runs a program with separate arguments through `os/exec`. Inspect `*exec.ExitError` for nonzero exits. Shell expansion requires an explicit shell.

## 15. JSON, CSV and templates

Go 1.27 provides [encoding/json/v2](https://pkg.go.dev/encoding/json/v2). Use the explicit import path to see which semantics apply. The original `encoding/json` package remains important when maintaining existing code.

```go
package main

import (
	"encoding/json/v2"
	"fmt"
	"strings"
)

type Article struct {
	ID        int    `json:"id"`
	Title     string `json:"title"`
	Published *bool  `json:"published,omitzero"`
	Secret    string `json:"-"`
}

func main() {
	input := strings.NewReader(`{"id":7,"title":"Go","published":false}`)
	var a Article
	if err := json.UnmarshalRead(input, &a, json.RejectUnknownMembers(true)); err != nil {
		panic(err)
	}
	if a.Published != nil {
		fmt.Println(*a.Published)
	} // false
	data, err := json.Marshal(a)
	if err != nil {
		panic(err)
	}
	fmt.Println(string(data))
}
```

Only exported fields participate by default. The struct tag controls the external spelling. A pointer distinguishes explicit false from an omitted field when decoding into a fresh struct. JSON null also gives a nil pointer. Use a custom representation when all three states matter.

| Default behavior | `encoding/json` | `encoding/json/v2` |
|---|---|---|
| field matching | allows case-insensitive matches | case-sensitive |
| duplicate object names | accepted | rejected |
| nil slice or map | `null` | `[]` or `{}` |
| `omitempty` | based on Go's empty values | based on empty JSON representations |
| map order when encoding | sorted keys | unspecified |

Use `omitzero` to omit Go zero values. Validate required fields and ranges after decoding. `UnmarshalRead` consumes a single value through EOF. Limit network bodies before decoding. In v1, `Decoder.Decode` reads one value and can leave more behind. For a single-document endpoint check that a second decode returns `io.EOF`. Use `Decoder.UseNumber` in v1 when decoding arbitrary numbers through `any`.

### CSV and binary records

```go
func records(r io.Reader) error {
	reader := csv.NewReader(r)
	reader.FieldsPerRecord = 2
	for {
		row, err := reader.Read()
		if err == io.EOF {
			return nil
		}
		if err != nil {
			return err
		}
		fmt.Println(row[0], row[1])
	}
}
```

Use `encoding/csv` for quoted delimiters and embedded newlines. After writing with `csv.Writer`, call `Flush` and check `Error()`. For binary records, specify byte order and fixed widths explicitly.

```go
var header [4]byte
binary.BigEndian.PutUint32(header[:], 1024)
fmt.Printf("% x\n", header) // 00 00 04 00
size := binary.BigEndian.Uint32(header[:])
fmt.Println(size)
```

Validate a length before allocating a buffer. Use `encoding/hex` for hex, `encoding/base64` for binary in text, `encoding/xml` for XML and `encoding/gob` for trusted Go-to-Go streams.

### Templates and embedded assets

```go
package main

import (
	"html/template"
	"os"
)

func main() {
	page := template.Must(template.New("page").Parse(`<h1>{{.}}</h1>`))
	if err := page.Execute(os.Stdout, "A & B"); err != nil {
		panic(err)
	}
}
```

This prints `<h1>A &amp; B</h1>`. Use `html/template` for HTML with trusted templates and untrusted data. `text/template` produces plain text with no HTML escaping. Parse static templates once. Render into a buffer first if the caller needs an all-or-nothing response.

```go
//go:embed views/*.html
var views embed.FS

var pages = template.Must(template.ParseFS(views, "views/*.html"))
```

Import `embed` and provide matching files relative to the source directory. Build-time embedding keeps deployed assets in the binary. Changing those files requires rebuilding.

## 16. Time, logging and configuration

A `time.Time` represents an instant with location information. A `time.Duration` represents elapsed nanoseconds. Use a calendar operation for “tomorrow at noon” and a duration for “24 hours from now”.

```go
package main

import (
	"fmt"
	"time"
)

func main() {
	loc, err := time.LoadLocation("Europe/Rome")
	if err != nil {
		panic(err)
	}
	start := time.Date(2026, time.March, 28, 12, 0, 0, 0, loc)
	tomorrow := start.AddDate(0, 0, 1)
	fmt.Println(tomorrow.Sub(start))              // 23h0m0s
	fmt.Println(start.Add(24 * time.Hour).Hour()) // 13
	fmt.Println(start.UTC().Format(time.RFC3339)) // 2026-03-28T11:00:00Z
}
```

Go layouts use a reference date. `"2006-01-02 15:04:05"` means four-digit year, month, day and 24-hour time. `time.Parse` uses UTC if there is no zone information. `time.ParseInLocation` interprets a zone-free timestamp in the supplied location. Compare instants with `t.Equal(u)`. The `==` operator also compares representation details.

```go
func poll(ctx context.Context, interval time.Duration, refresh func(context.Context) error) error {
	if interval <= 0 {
		return errors.New("invalid interval")
	}
	ticker := time.NewTicker(interval)
	defer ticker.Stop()
	for {
		select {
		case <-ctx.Done():
			return ctx.Err()
		case <-ticker.C:
			if err := refresh(ctx); err != nil {
				return err
			}
		}
	}
}
```

A ticker can drop ticks for slow consumers. `Stop` does not close its channel. Use a resettable timer for a delay measured from the end of each operation. Use `time.Since(start)` for latency so the monotonic clock can be used when available.

### Startup configuration

```go
func timeoutFromEnv() (time.Duration, error) {
	raw, ok := os.LookupEnv("APP_TIMEOUT")
	if !ok {
		return 5 * time.Second, nil
	}
	d, err := time.ParseDuration(raw)
	if err != nil {
		return 0, fmt.Errorf("APP_TIMEOUT: %w", err)
	}
	if d <= 0 {
		return 0, errors.New("APP_TIMEOUT must be positive")
	}
	return d, nil
}
```

Define precedence explicitly, for example flags override environment, which overrides defaults. Validate once and pass a typed configuration to constructors. Accepting `"5s"` avoids confusion between seconds and milliseconds.

```go
logger := slog.New(slog.NewJSONHandler(os.Stderr, nil))
requestLog := logger.With("request_id", "abc", "method", "GET")
requestLog.Info("request complete", "status", 200, "duration", 12*time.Millisecond)
```

Use `log/slog` for structured events. Choose stable field names. Keep credentials, authorization headers and raw personal data out of logs. Separate command output on stdout from diagnostics on stderr.

## 17. HTTP and networking

### A reusable client

A request can fail at several stages. Transport errors return an error. A server responding with HTTP 404 still gives a valid response. A success status can carry invalid data.

```go
func getJSON[T any](ctx context.Context, c *http.Client, endpoint string) (T, error) {
	var zero T
	req, err := http.NewRequestWithContext(ctx, http.MethodGet, endpoint, nil)
	if err != nil {
		return zero, err
	}
	req.Header.Set("Accept", "application/json")
	resp, err := c.Do(req)
	if err != nil {
		return zero, fmt.Errorf("request: %w", err)
	}
	defer resp.Body.Close()
	if resp.StatusCode != http.StatusOK {
		return zero, fmt.Errorf("unexpected status %s", resp.Status)
	}
	const limit = 1 << 20
	data, err := io.ReadAll(io.LimitReader(resp.Body, limit+1))
	if err != nil {
		return zero, err
	}
	if len(data) > limit {
		return zero, errors.New("response too large")
	}
	var result T
	if err := json.Unmarshal(data, &result); err != nil {
		return zero, err
	}
	return result, nil
}
```

With `encoding/json/v2` and a type `Article`, call `getJSON[Article](ctx, client, endpoint)`. Here the type argument appears only in the result, so supply it explicitly. Reuse a client such as `&http.Client{Timeout: 10*time.Second}`. Closing the body releases resources. Reading to EOF first helps connection reuse. Avoid downloading an unlimited error body simply to reuse a connection.

Build query parameters with `net/url` so reserved characters are encoded correctly.

```go
q := url.Values{}
q.Set("q", "Go & SQL")
q.Add("tag", "book")
q.Add("tag", "example")
fmt.Println(q.Encode()) // q=Go+%26+SQL&tag=book&tag=example
```

Retry only operations that are safe to repeat, with a bounded attempt count, backoff, jitter and a total deadline. A timed-out write may already have succeeded. If an API supports idempotency keys, reuse the same key across attempts.

### Routing and middleware

```go
func routes() http.Handler {
	mux := http.NewServeMux()
	mux.HandleFunc("GET /hello/{name}", func(w http.ResponseWriter, r *http.Request) {
		w.Header().Set("Content-Type", "text/plain; charset=utf-8")
		fmt.Fprintf(w, "Hello, %s!", r.PathValue("name"))
	})
	return timed(mux)
}

func timed(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		start := time.Now()
		defer func() {
			slog.Info("served", "method", r.Method, "pattern", r.Pattern, "elapsed", time.Since(start))
		}()
		next.ServeHTTP(w, r)
	})
}
```

- A `GET` pattern also matches `HEAD`. `/assets/{rest...}` captures a remaining path. `/{$}` matches just the root.
- Set response headers before `WriteHeader` or the first `Write`. The first body write implies status 200 if no status has been sent.
- `http.Error` writes a response. Return immediately afterward to stop the handler.
- A server can call handlers concurrently. Share immutable state or synchronize mutable data. Pass `r.Context()` into downstream calls.
- Use `http.MaxBytesReader` for request size limits. Set server timeouts appropriate to the workload. Long-lived streams need different write policies from short JSON responses.

### TCP below HTTP

TCP is a byte stream. One write may arrive in pieces, and several writes can be read together. Define framing, such as a newline or a four-byte length prefix.

```go
func readFrame(c net.Conn) ([]byte, error) {
	if err := c.SetReadDeadline(time.Now().Add(5 * time.Second)); err != nil {
		return nil, err
	}
	var header [4]byte
	if _, err := io.ReadFull(c, header[:]); err != nil {
		return nil, err
	}
	n := binary.BigEndian.Uint32(header[:])
	if n > 1<<20 {
		return nil, errors.New("frame too large")
	}
	data := make([]byte, int(n))
	_, err := io.ReadFull(c, data)
	return data, err
}
```

Use `net.JoinHostPort` to handle IPv6 literals, `net.Dialer.DialContext` for connecting and `net.Listen` with `Accept` for serving. Set deadlines for subsequent operations separately. Deadlines persist until replaced or cleared. UDP preserves datagram boundaries but does not guarantee delivery or order. Use `net.Pipe` for in-process stream tests.

## 18. SQL and transactions

`database/sql` supplies a connection pool and common operations. A database-specific driver must be registered separately. These excerpts use PostgreSQL-style placeholders and assume an initialized `*sql.DB`. The examples require a database to execute.

```sql
CREATE TABLE books (
    id BIGINT PRIMARY KEY,
    title TEXT NOT NULL,
    available INTEGER NOT NULL CHECK (available >= 0)
);

CREATE TABLE loans (
    book_id BIGINT NOT NULL REFERENCES books(id),
    reader_id BIGINT NOT NULL,
    PRIMARY KEY (book_id, reader_id)
);
```

`sql.Open(driverName, dsn)` can succeed before a connection is established. Use `db.PingContext(ctx)` to check connectivity. Share the pool for the process lifetime. Size it against database capacity and the number of application replicas. Inspect `db.Stats()` for wait time and saturation.

```go
type Book struct {
	ID    int64
	Title string
}

func listBooks(ctx context.Context, db *sql.DB, limit int) ([]Book, error) {
	if limit < 1 || limit > 100 {
		return nil, errors.New("invalid limit")
	}
	rows, err := db.QueryContext(ctx,
		"SELECT id, title FROM books WHERE available > 0 ORDER BY id LIMIT $1", limit)
	if err != nil {
		return nil, err
	}
	defer rows.Close()
	var books []Book
	for rows.Next() {
		var b Book
		if err := rows.Scan(&b.ID, &b.Title); err != nil {
			return nil, err
		}
		books = append(books, b)
	}
	if err := rows.Err(); err != nil {
		return nil, err
	}
	return books, nil
}
```

For one row use `db.QueryRowContext(ctx, query, id).Scan(&title)`. Check `errors.Is(err, sql.ErrNoRows)`. For nullable text use `sql.Null[string]` and inspect `Valid` before `V`. Pass values as parameters. Select dynamic column names from an explicit list of known identifiers.

### Make two changes together

```go
var ErrUnavailable = errors.New("book unavailable")

func borrow(ctx context.Context, db *sql.DB, bookID, readerID int64) error {
	tx, err := db.BeginTx(ctx, nil)
	if err != nil {
		return err
	}
	defer tx.Rollback()

	result, err := tx.ExecContext(ctx, `
  UPDATE books SET available = available - 1
  WHERE id = $1 AND available > 0`, bookID)
	if err != nil {
		return err
	}
	n, err := result.RowsAffected()
	if err != nil {
		return err
	}
	if n != 1 {
		return ErrUnavailable
	}

	_, err = tx.ExecContext(ctx,
		"INSERT INTO loans (book_id, reader_id) VALUES ($1, $2)", bookID, readerID)
	if err != nil {
		return fmt.Errorf("create loan: %w", err)
	}
	return tx.Commit()
}
```

The conditional update removes the gap between checking availability and decrementing it. A duplicate loan fails the insert and rolls back the decrement. A rollback after a successful commit is harmless. Use the transaction for every operation in the unit of work. Calling `db` in the middle may use another connection and can block forever when the only connection is held by the transaction.

Test with the actual driver and database. Verify rollback, cancellation and simultaneous borrowers. Isolation guarantees, placeholder syntax, generated IDs and retryable failures depend on the driver and database.

## 19. Testing, fuzzing and benchmarks

Put tests in files ending in `_test.go`. Tests in the same package can access private names. An external test package such as `stats_test` imports the package and exercises its public API. The following file is self-contained. Save it as `normalize_test.go` alongside a `package main` program.

```go
package main

import (
	"context"
	"fmt"
	"strings"
	"testing"
	"testing/synctest"
	"time"
)

func normalize(s string) string {
	return strings.Join(strings.Fields(s), " ")
}

func TestNormalize(t *testing.T) {
	cases := []struct{ name, input, want string }{
		{"empty", "", ""},
		{"tabs", " a\t b ", "a b"},
		{"unicode", "à\u00a0β", "à β"},
	}
	for _, tc := range cases {
		t.Run(tc.name, func(t *testing.T) {
			t.Parallel()
			if got := normalize(tc.input); got != tc.want {
				t.Errorf("normalize(%q) = %q, want %q", tc.input, got, tc.want)
			}
		})
	}
}

func Example_normalize() {
	fmt.Println(normalize(" Go   is fun "))
	// Output: Go is fun
}

func FuzzNormalize(f *testing.F) {
	f.Add(" a  b ")
	f.Add("")
	f.Fuzz(func(t *testing.T, s string) {
		once := normalize(s)
		if twice := normalize(once); twice != once {
			t.Fatalf("unstable: %q -> %q -> %q", s, once, twice)
		}
	})
}

func BenchmarkNormalize(b *testing.B) {
	input := strings.Repeat(" Go    guide ", 100)
	b.ReportAllocs()
	for b.Loop() {
		normalize(input)
	}
}

func TestDeadline(t *testing.T) {
	synctest.Test(t, func(t *testing.T) {
		ctx, cancel := context.WithTimeout(t.Context(), time.Hour)
		defer cancel()
		time.Sleep(time.Hour - time.Nanosecond)
		synctest.Wait()
		if ctx.Err() != nil {
			t.Fatal("deadline fired early")
		}
		time.Sleep(time.Nanosecond)
		synctest.Wait()
		if ctx.Err() != context.DeadlineExceeded {
			t.Fatalf("got %v", ctx.Err())
		}
	})
}
```

```bash
go test ./...
go test -v -run '^TestNormalize$/tabs' .
go test -shuffle=on -count=10 .
go test -race ./...
go test -coverprofile=cover.out ./...
go tool cover -func=cover.out
go test -fuzz='^FuzzNormalize$' -fuzztime=10s .
go test -run='^$' -bench=Normalize -benchmem -count=5 .
```

### What each technique catches

- **Table tests** make boundary cases easy to add. Name each case after the behavior. `t.Error` records a failure and continues. `t.Fatal` stops the current test goroutine. Send errors from worker goroutines back to the test.
- **Examples** with an output comment verify exact printed text. Exported examples named `ExampleMean` can appear beside `Mean` in package documentation.
- **Fuzzing** generates new inputs from seeds. Test properties such as idempotence, round trips or agreement with a simple reference implementation. A constant function also passes idempotence, so keep ordinary expected-value tests. Preserve minimized failures as regression inputs.
- **Benchmarks** measure time, bytes and allocations per operation. `b.Loop` excludes setup outside the loop. Compare repeated runs under similar conditions. A microbenchmark can miss costs elsewhere in the program.
- **Concurrent tests** using `testing/synctest` give goroutines an isolated fake clock. Time advances when all goroutines in the bubble are durably blocked. `synctest.Wait` synchronizes with blocked work. Use real integration tests for external networking and processes.
- **Coverage** identifies unexecuted statements. It cannot say whether your assertions were meaningful.

### Test isolation

Use `t.Helper()` in assertion helpers so failures point at the caller. `t.TempDir()` creates automatically cleaned directories. `t.Cleanup(f)` runs after a test and its subtests finish. `t.Setenv` restores environment changes, but cannot be used with parallel tests or parallel ancestors. `t.Context()` is canceled before cleanup functions execute.

For HTTP handlers use `httptest.NewRequest` and `httptest.NewRecorder`. For client behavior use `httptest.NewServer`, register `t.Cleanup(server.Close)` and pass `server.Client()` and `server.URL` to your client. For files inject `fs.FS`. For time-sensitive business rules a function parameter `now func() time.Time` often suffices.

## 20. Performance and runtime

Start with a symptom a user would notice. For a slow endpoint, measure latency under representative load. Determine whether time is spent executing code, waiting on a database, blocked on a lock or allocating memory.

```bash
go test -run='^$' -bench=Normalize -benchtime=3s -cpuprofile=cpu.out -memprofile=mem.out .
go tool pprof -top cpu.out
go tool pprof -sample_index=alloc_space -top mem.out
go tool pprof -sample_index=inuse_space -top mem.out
go test -trace=trace.out .
go tool trace trace.out
go build -gcflags='-m=2' .
```

| Observation | Investigate | Possible change |
|---|---|---|
| CPU profile dominated by sorting | repeated sorts of unchanged data | sort once or maintain an index |
| high allocation volume | temporary conversions and formatting | reuse a builder or preallocate |
| high retained memory | caches, subslices, blocked goroutines | bound caches, clone small results, cancel work |
| high latency with idle CPUs | I/O waits and lock contention | trace tasks and inspect pool stats |
| many blocked sends | missing readers or slow consumers | review channel ownership and cancellation |

In pprof, **flat** time belongs to the function itself. **Cumulative** includes callees. `alloc_space` estimates allocated bytes over time. `inuse_space` estimates retained bytes at sampling time. Use `-blockprofile=block.out` and `-mutexprofile=mutex.out` in targeted test runs for synchronization bottlenecks.

### Allocation and garbage collection

Go uses escape analysis to decide which values need storage beyond a stack frame. Taking an address does not automatically imply a heap allocation. Compiler diagnostics change between versions. Confirm important differences with `-benchmem`.

```go
func labels(ids []int) []string {
	out := make([]string, 0, len(ids))
	for _, id := range ids {
		out = append(out, strconv.Itoa(id))
	}
	return out
}
```

Preallocation helps when the final size is known. Excess capacity can retain memory for the lifetime of the result. Long-lived slices of pointers may keep removed objects alive. Clear obsolete slots when managing storage manually.

- Goroutines have growable stacks. The scheduler multiplexes them across OS threads. `GOMAXPROCS` limits simultaneous execution of Go code and does not limit the number of goroutines or open sockets.
- `GOGC` adjusts the garbage collector's growth target. A higher value usually trades more memory for less frequent collection.
- `GOMEMLIMIT` is a soft runtime memory limit. Leave headroom for memory outside the Go runtime. An unrealistically low limit can increase collection work dramatically.
- A blocked goroutine can keep its stack and referenced objects alive. Every background task needs a termination path.
- File descriptors and database rows require explicit cleanup. Garbage collection is not a resource lifecycle policy.

For profile-guided optimization, collect a representative CPU profile and try `go build -pgo=cpu.pprof .`. Compare the resulting binary against the baseline. A profile from an unrelated microbenchmark can bias optimization toward the wrong work. See the [GC guide](https://go.dev/doc/gc-guide) and [PGO guide](https://go.dev/doc/pgo).

## 21. Reflection, embedding and interoperability

### Inspecting types at runtime

Use reflection when types are discovered at runtime, for example in a serializer. For a known set of types, start with a type switch. For one algorithm applied to many types, consider generics.

```go
package main

import (
	"fmt"
	"reflect"
)

type Config struct {
	Port   int `env:"PORT"`
	hidden string
}

func main() {
	c := Config{Port: 8080}
	t := reflect.TypeFor[Config]()
	v := reflect.ValueOf(&c).Elem()
	for i := range t.NumField() {
		field := t.Field(i)
		if !field.IsExported() {
			continue
		}
		fmt.Println(field.Name, field.Tag.Get("env"), v.Field(i).Interface())
	}
	port := v.FieldByName("Port")
	if port.IsValid() && port.CanSet() && port.Kind() == reflect.Int {
		port.SetInt(9090)
	}
	fmt.Println(c.Port) // 9090
}
```

`reflect.Type` describes a type. `reflect.Value` represents a runtime value. `Kind` identifies a category such as struct or pointer. Two distinct defined types may have the same kind. `ValueOf(c)` contains a copy here. Taking the pointer then calling `Elem` makes the original struct addressable. Check validity and capability before accessing fields. Calling `IsNil` on an integer panics.

Prefer `slices.Equal` or `maps.Equal` for comparable elements. `reflect.DeepEqual` distinguishes a nil slice from an empty slice while `slices.Equal` treats them as equal. Define equality according to your domain.

### Build constraints and generated code

```go
//go:build linux && amd64

package platform

const Target = "linux/amd64"
```

Build constraints go before the package clause with a blank line after them. A filename such as `target_linux_amd64.go` also constrains selection. Provide another implementation for other platforms if callers need the same symbol. Inspect selected files with `go list -json .`.

A directive like `//go:generate go run ./internal/generate` tells `go generate ./...` what to execute. The generator must exist in the project. Build and test commands do not run it automatically. Review generators before executing them. Keep generated files clearly marked and check for stale output in CI.

### Calling C

With a working C compiler and cgo enabled, this complete example calls a small C helper. The preamble must be immediately above `import "C"`.

```go
package main

/*
static int twice(int n) { return n * 2; }
*/
import "C"

import "fmt"

func main() {
	n := C.int(21)
	fmt.Println(int(C.twice(n))) // 42
}
```

C types and Go types need explicit conversions. Document who allocates and frees each buffer. C allocations are outside the Go garbage collector. Observe the [cgo pointer rules](https://pkg.go.dev/cmd/cgo) and use `runtime/cgo.Handle` when a callback needs an opaque Go value. Cross-compiling cgo generally requires a matching C toolchain.

`unsafe.Sizeof` reports the size of the immediate representation, excluding referenced storage. `unsafe.Pointer` bypasses important type checks. A `uintptr` is an integer and does not keep an object alive. Prefer `encoding/binary` for wire formats. Struct padding, alignment and byte order make raw memory a poor portable format.

### Standard library field guide

| Task | Start with | Example |
|---|---|---|
| sort records | `slices`, `cmp` | `slices.SortFunc(rows, func(a,b Row) int { return cmp.Compare(a.ID,b.ID) })` |
| binary search | `slices` | `i, found := slices.BinarySearch(sorted, key)` |
| priority queue | `container/heap` | implement `heap.Interface`, call `heap.Init` |
| regular expression | `regexp` | `regexp.MustCompile("^[a-z]+$")` for a fixed pattern |
| classify characters | `unicode` | `strings.IndexFunc(s, unicode.IsDigit)` |
| exact fractions | `math/big` | `big.NewRat(1, 3).RatString()` |
| repeatable simulation | `math/rand/v2` | `rand.New(rand.NewPCG(1, 2)).N(100)` |
| random token | `crypto/rand` | `rand.Text()` |
| digest | `crypto/sha256` | `sha256.Sum256(data)` |
| compression | `compress/gzip` | `gzip.NewWriter(dst)` |
| archives | `archive/zip`, `archive/tar` | inspect names and sizes before extraction |
| IP addresses | `net/netip` | `netip.ParseAddr("::1")` |
| parse Go code | `go/parser`, `go/ast` | walk syntax with `ast.Inspect` |
| debug stack | `runtime/debug` | `debug.Stack()` |

Use import aliases when package names overlap, for example `crand "crypto/rand"` and `mrand "math/rand/v2"`. A deterministic generator is useful for simulations and repeatable tests. Use the cryptographic package for unpredictable values.

## 22. Build a tested task API

Build a small service with no external dependencies. It stores tasks in memory, lists them in creation order and lets clients mark them complete. The service binds to loopback. Restarting clears the data. There is no user authentication or persistent storage.

| Request | Successful response | Common errors |
|---|---|---|
| `GET /tasks` | 200 and a JSON array | 405 for unsupported methods |
| `POST /tasks` | 201 and the created task | 400 invalid input, 413 too large, 415 wrong media type |
| `PATCH /tasks/{id}` | 200 and the completed task | 400 malformed ID, 404 unknown ID |

Create a fresh module so the previous programs cannot conflict.

```bash
mkdir task-api
cd task-api
go mod init example.com/task-api
```

### Application file

Save as `main.go`. The store uses a slice because IDs are consecutive, tasks stay in insertion order and this API never deletes an entry.

```go
package main

import (
	"context"
	"encoding/json/v2"
	"errors"
	"fmt"
	"log/slog"
	"mime"
	"net/http"
	"os"
	"os/signal"
	"slices"
	"strconv"
	"strings"
	"sync"
	"syscall"
	"time"
	"unicode/utf8"
)

type Task struct {
	ID    int    `json:"id"`
	Title string `json:"title"`
	Done  bool   `json:"done"`
}

type Store struct {
	mu    sync.Mutex
	tasks []Task
}

func (s *Store) List() []Task {
	s.mu.Lock()
	defer s.mu.Unlock()
	return slices.Clone(s.tasks)
}

func (s *Store) Add(title string) Task {
	s.mu.Lock()
	defer s.mu.Unlock()
	t := Task{ID: len(s.tasks) + 1, Title: title}
	s.tasks = append(s.tasks, t)
	return t
}

func (s *Store) Complete(id int) (Task, bool) {
	s.mu.Lock()
	defer s.mu.Unlock()
	if id < 1 || id > len(s.tasks) {
		return Task{}, false
	}
	s.tasks[id-1].Done = true
	return s.tasks[id-1], true
}

func respond(w http.ResponseWriter, status int, v any) {
	data, err := json.Marshal(v)
	if err != nil {
		slog.Error("encode response", "err", err)
		http.Error(w, "internal error", http.StatusInternalServerError)
		return
	}
	w.Header().Set("Content-Type", "application/json")
	w.WriteHeader(status)
	if _, err := w.Write(data); err != nil {
		slog.Warn("write response", "err", err)
	}
}

func handler(store *Store) http.Handler {
	mux := http.NewServeMux()
	mux.HandleFunc("GET /tasks", func(w http.ResponseWriter, r *http.Request) {
		respond(w, http.StatusOK, store.List())
	})

	mux.HandleFunc("POST /tasks", func(w http.ResponseWriter, r *http.Request) {
		media, _, err := mime.ParseMediaType(r.Header.Get("Content-Type"))
		if err != nil || media != "application/json" {
			http.Error(w, "expected application/json", http.StatusUnsupportedMediaType)
			return
		}
		r.Body = http.MaxBytesReader(w, r.Body, 4096)
		var input struct {
			Title string `json:"title"`
		}
		if err := json.UnmarshalRead(r.Body, &input, json.RejectUnknownMembers(true)); err != nil {
			if _, ok := errors.AsType[*http.MaxBytesError](err); ok {
				http.Error(w, "body too large", http.StatusRequestEntityTooLarge)
				return
			}
			http.Error(w, "invalid JSON", http.StatusBadRequest)
			return
		}
		title := strings.TrimSpace(input.Title)
		if title == "" || utf8.RuneCountInString(title) > 120 {
			http.Error(w, "title must contain 1 to 120 code points", http.StatusBadRequest)
			return
		}
		respond(w, http.StatusCreated, store.Add(title))
	})

	mux.HandleFunc("PATCH /tasks/{id}", func(w http.ResponseWriter, r *http.Request) {
		id, err := strconv.Atoi(r.PathValue("id"))
		if err != nil || id < 1 {
			http.Error(w, "invalid id", http.StatusBadRequest)
			return
		}
		task, ok := store.Complete(id)
		if !ok {
			http.Error(w, "task not found", http.StatusNotFound)
			return
		}
		respond(w, http.StatusOK, task)
	})
	return mux
}

func run(ctx context.Context) error {
	srv := &http.Server{
		Addr:              "127.0.0.1:8080",
		Handler:           handler(&Store{}),
		ReadHeaderTimeout: 3 * time.Second,
		ReadTimeout:       10 * time.Second,
		WriteTimeout:      10 * time.Second,
		IdleTimeout:       60 * time.Second,
	}
	stopped := make(chan error, 1)
	go func() { stopped <- srv.ListenAndServe() }()
	select {
	case err := <-stopped:
		return fmt.Errorf("serve: %w", err)
	case <-ctx.Done():
		shutdown, cancel := context.WithTimeout(context.Background(), 5*time.Second)
		defer cancel()
		if err := srv.Shutdown(shutdown); err != nil {
			return errors.Join(err, srv.Close())
		}
		if err := <-stopped; !errors.Is(err, http.ErrServerClosed) {
			return err
		}
		return nil
	}
}

func main() {
	ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
	err := run(ctx)
	stop()
	if err != nil {
		slog.Error("task service stopped", "err", err)
		os.Exit(1)
	}
}
```

### Test file

Save as `main_test.go`. These tests run handlers in memory. Each test owns a fresh store.

```go
package main

import (
	"encoding/json/v2"
	"net/http"
	"net/http/httptest"
	"strings"
	"sync"
	"testing"
)

func request(h http.Handler, method, path, body string) *httptest.ResponseRecorder {
	r := httptest.NewRequest(method, path, strings.NewReader(body))
	r.Header.Set("Content-Type", "application/json")
	w := httptest.NewRecorder()
	h.ServeHTTP(w, r)
	return w
}

func TestWorkflow(t *testing.T) {
	h := handler(&Store{})
	if w := request(h, "GET", "/tasks", ""); w.Code != 200 || w.Body.String() != "[]" {
		t.Fatalf("empty list: %d %s", w.Code, w.Body)
	}
	w := request(h, "POST", "/tasks", `{"title":"  Read Go  "}`)
	if w.Code != 201 {
		t.Fatalf("create: %d %s", w.Code, w.Body)
	}
	for range 2 {
		w = request(h, "PATCH", "/tasks/1", "")
		if w.Code != 200 {
			t.Fatalf("complete: %d", w.Code)
		}
	}
	w = request(h, "GET", "/tasks", "")
	var got []Task
	if err := json.Unmarshal(w.Body.Bytes(), &got); err != nil {
		t.Fatal(err)
	}
	want := Task{ID: 1, Title: "Read Go", Done: true}
	if len(got) != 1 || got[0] != want {
		t.Fatalf("got %+v, want %+v", got, want)
	}
}

func TestBadRequests(t *testing.T) {
	h := handler(&Store{})
	for _, tc := range []struct {
		method, path, body string
		status             int
	}{
		{"POST", "/tasks", `{"title":" "}`, 400},
		{"POST", "/tasks", `{"title":"a","done":true}`, 400},
		{"POST", "/tasks", `{"title":"a"}{}`, 400},
		{"POST", "/tasks", `{"title":"` + strings.Repeat("x", 5000) + `"}`, 413},
		{"PATCH", "/tasks/xyz", "", 400},
		{"PATCH", "/tasks/1", "", 404},
		{"DELETE", "/tasks", "", 405},
	} {
		w := request(h, tc.method, tc.path, tc.body)
		if w.Code != tc.status {
			t.Errorf("%s %s: got %d, want %d", tc.method, tc.path, w.Code, tc.status)
		}
	}
}

func TestConcurrentStore(t *testing.T) {
	var s Store
	var wg sync.WaitGroup
	for range 100 {
		wg.Go(func() {
			task := s.Add("read")
			s.Complete(task.ID)
			s.List()
		})
	}
	wg.Wait()
	tasks := s.List()
	if len(tasks) != 100 {
		t.Fatalf("got %d tasks", len(tasks))
	}
	for i, task := range tasks {
		if task.ID != i+1 || !task.Done {
			t.Fatalf("bad task: %+v", task)
		}
	}
}
```

### Run and inspect

```bash
go fmt ./...
go vet ./...
go test -race ./...
go build -o task-api .
./task-api
```

In a second terminal run these commands against a newly started service.

```bash
curl -i http://127.0.0.1:8080/tasks
curl -i -H 'Content-Type: application/json' \
  -d '{"title":"Read Go"}' http://127.0.0.1:8080/tasks
curl -i -X PATCH http://127.0.0.1:8080/tasks/1
curl -i http://127.0.0.1:8080/tasks
```

The final body should be `[{"id":1,"title":"Read Go","done":true}]`. Stop the service with Ctrl+C.

### Why these details matter

1. **Ownership.** The store returns copies. Encoding a response holds no lock. A new field containing a mutable slice would require a deeper copy.
2. **Input contract.** The POST body has its own type. Clients cannot assign IDs or completion status. Errors use plain text and successes use JSON.
3. **Repeatability.** Calling PATCH twice leaves the task complete. A toggle would undo the first request on retry.
4. **Shutdown.** A fresh deadline gives active handlers time to finish after the signal context is canceled. The process waits for shutdown to return.
5. **Limits.** The 4 KiB cap applies per creation request. The store and list response can still grow indefinitely. Add pagination and a storage quota before using this for long-running workloads.

**Extension exercise.** Add deletion. First write a test that creates IDs 1 and 2, deletes 1, creates a third task and expects ID 3. The current `len(tasks)+1` rule fails. Use a separate increasing counter and a map, then sort by ID when listing. Keep the ordering test and rerun the race detector.

## 23. Building and releasing

Run these commands from the task API module. A CI job should start with the same Go version developers use. Update the pinned patch release when adopting a newer toolchain.

```bash
go version
go mod tidy -diff
go mod verify
go vet ./...
go test -count=1 ./...
go test -race ./...
go build -trimpath -o task-api .
go version -m ./task-api
```

`go mod tidy -diff` reports required module changes without editing files. `-count=1` avoids reusing cached test results. `-trimpath` removes local filesystem paths from the binary. `go version -m` inspects recorded module and build metadata. Check formatting with `gofmt -l .` and fail CI if it prints filenames.

### Cross-compilation

```bash
go tool dist list
CGO_ENABLED=0 GOOS=linux GOARCH=arm64 go build -o task-api-linux-arm64 .
CGO_ENABLED=0 GOOS=windows GOARCH=amd64 go build -o task-api.exe .
```

`GOOS` selects the operating system and `GOARCH` the CPU architecture. Pure Go programs are often straightforward to cross-compile. Disabling cgo changes which files and implementations are selected. Run tests on the target platform as well. A cross-built test executable usually cannot run directly on the build host.

### Identify a release

Add `var version = "dev"` at package level and use it in a startup log or a version flag. Then build with a linker assignment.

```bash
go build -trimpath -ldflags="-X main.version=1.2.3" -o task-api .
```

The target must be a string variable initialized appropriately for the linker. You can also read build information at runtime with `debug.ReadBuildInfo`. Do not put secrets in build flags. Build metadata can be inspected later.

### A release checklist

1. Run formatting, tests, static checks and dependency verification from a clean checkout.
2. Review updates in `go.mod` and `go.sum`. Use [govulncheck](https://go.dev/doc/security/vuln/) for known vulnerabilities affecting the program. It is an optional tool installed separately.
3. Build once per target. Record the Go version, revision and artifact checksum.
4. Check runtime needs such as certificates, timezone data, configuration and writable directories. A small container image may lack them.
5. Exercise startup, a real request and shutdown in the deployment environment. Check behavior under a canceled request and an unavailable dependency.
6. Monitor error rate, latency, memory and goroutine count after release. Keep a rollback path compatible with stored data.

### Upgrading older Go code

Open an upgrade branch, record passing tests, change the Go requirement and toolchain, then run tests again before refactoring. Check the [release history](https://go.dev/doc/devel/release) for each skipped version.

| Older pattern | Modern option | Review before changing |
|---|---|---|
| `interface{}` | `any` | equivalent alias |
| `ioutil.ReadAll`, `ioutil.ReadFile` | `io.ReadAll`, `os.ReadFile` | limits on input size |
| copying loop variables into closures | per-iteration `:=` bindings | module language version and shared referents |
| manual slice cloning | `slices.Clone` | shallow copy |
| collect keys then sort | `slices.Sorted(maps.Keys(m))` | materializes all keys |
| `wg.Add` and `go` with `Done` | `wg.Go` | worker must not panic |
| `errors.As(err, &target)` | `errors.AsType[T](err)` | choose the actual error type |
| generic standalone helpers | Go 1.27 generic methods | public API compatibility |
| `encoding/json` | `encoding/json/v2` | test wire compatibility before switching |

The command `go fix ./...` can modernize eligible source patterns. Run it on a clean working tree and review the diff. See `go help fix` for the installed toolchain's options.

## 24. Troubleshooting

| Symptom | Likely explanation | First check |
|---|---|---|
| `go: command not found` | Go missing from the shell path | reopen the shell and check `command -v go` |
| `go.mod file not found` | wrong directory or new project | `pwd`, `go env GOMOD` |
| feature requires a newer Go version | compiler or module language setting is old | `go version` and the `go` line |
| `found packages X and Y` | files use different package names | check all files in that directory |
| `main redeclared` | several complete examples in one package | keep one main function per command |
| `undefined` with a sibling file | running a single file | `go run .` |
| `import cycle not allowed` | packages depend on one another | follow the import chain in the error |
| `no new variables on left side of :=` | all names already exist in scope | replace `:=` with `=` |
| `declared and not used` | local binding has no reader | remove it or use the result |
| `cannot use ... as ...` | distinct types or missing methods | compare definitions and pointer receivers |
| `invalid memory address` | dereference through nil | inspect the first application frame in the stack |
| `assignment to entry in nil map` | missing map initialization | create the map before writing |
| `index out of range` | index outside current length | print index, length and capacity |
| unexpected slice changes | shared backing array | inspect append capacity and clone at ownership boundaries |
| `concurrent map writes` | unsynchronized mutation | run with `-race` and review every access |
| `send on closed channel` | sender outlived channel owner | close after all senders finish |
| goroutines never exit | blocked channel or ignored cancellation | inspect goroutine stacks and exit conditions |
| HTTP response is empty | body previously consumed or fields private | inspect status, read path and exported field names |
| `context deadline exceeded` | time budget exhausted | measure queueing, connection and execution separately |
| tests pass only in isolation | shared state or timing dependency | `go test -shuffle=on -count=20 ./...` |
| module unexpectedly resolves locally | workspace or replacement active | `go env GOWORK` and `go list -m -json all` |
| error obtaining VCS status | source-control data unavailable | check `git status` and use `-buildvcs=false` for source snapshots without revision metadata |

### Reading a panic

Start at the panic message. Locate the first stack frame in your code and open that file and line. Work backward to find where the invalid value originated. Reduce the input until you can express the failure as a small test. Make the test fail first, then fix the cause. Run the package tests and the whole module afterward.

### When a program hangs

Draw one row per goroutine. Write down what it waits for and who can satisfy that wait. A worker sending to a channel while the only reader is waiting for the worker to finish is a cycle. Buffering may postpone the failure. Change the order of operations or provide a cancellation path.

For a reproducible test hang, run `go test -v -timeout=10s .` to obtain stacks on timeout. A blocked goroutine is often a symptom. The cause may be a missing close, forgotten unlock, unconsumed result or network call without a deadline.

## 25. Quick reference and practice

### Choose the simplest fitting tool

| You need | Start with | Move on when |
|---|---|---|
| ordered values | `[]T` | a fixed length belongs in the type, then use `[N]T` |
| lookup by unique key | `map[K]V` | sorted traversal dominates, then consider a sorted slice |
| membership | `map[K]struct{}` | callers need behavior, then wrap it in a type |
| optional value | `(T, bool)` | absence has multiple causes, then return an error |
| caller-defined operation | `func(T) R` | several operations belong together, then use an interface |
| shared state | `sync.Mutex` | ownership naturally transfers with a work item, then consider a channel |
| sequential transformation | `for range` | callers need lazy composition, then use `iter.Seq` |
| deadline | `context.WithTimeout` | upstream already provides a shorter deadline, then propagate it |
| configuration | typed struct | construction has complex defaults, then add a constructor |
| dependency injection | explicit parameters | a long-lived group of dependencies belongs on a struct |

### Built-ins by purpose

| Purpose | Built-ins |
|---|---|
| size and capacity | `len`, `cap` |
| allocation and initialization | `new`, `make` |
| collection operations | `append`, `copy`, `delete`, `clear` |
| numeric operations | `min`, `max`, `complex`, `real`, `imag` |
| channel completion | `close` |
| exceptional control flow | `panic`, `recover` |
| implementation-specific diagnostic output | `print`, `println` |

Use `fmt` or `log/slog` for ordinary output. The predeclared names live in the universe block and can be shadowed. Avoid naming a variable `len`, `error` or `new`.

### Practice projects with acceptance checks

1. **Word counter.** Read stdin and print words in descending count order. Break ties alphabetically. For `go go test build` expect `go 2`, `build 1` and `test 1`. Use `strings.FieldsSeq`, a map and `slices.SortFunc`.
2. **CSV report.** Read a product name and integer quantity per row. Reject missing columns and negative quantities with a row number. Include a quoted product name containing a comma in the tests.
3. **Generic cache.** Implement `Get(K) (V, bool)` and `Put(K,V)` with expiration. Inject the clock. Test one instant before expiration, the exact expiration instant and simultaneous access. Define a maximum size.
4. **Concurrent fetcher.** Fetch a list of URLs in input order with at most four active requests. Use a test server and an atomic counter to verify the limit. Test a stalled request, cancellation and an oversized body.
5. **Persistent tasks.** Replace the sample store with a database implementation. Keep the HTTP tests, add transaction tests and make task creation survive a restart. Verify that a failed insert leaves no partial data.
6. **Performance investigation.** Benchmark the word counter before and after preallocation. Compare allocations and time with repeated runs. Keep the simpler version if the measured change is insignificant.

### Official references

- The [Go specification](https://go.dev/ref/spec) defines types, expressions, statements and scope.
- [A Tour of Go](https://go.dev/tour/) provides interactive exercises.
- The [standard library index](https://pkg.go.dev/std) documents packages, examples and version history.
- The [Go command reference](https://pkg.go.dev/cmd/go) explains build, test and module flags.
- [Go 1.25](https://go.dev/doc/go1.25), [Go 1.26](https://go.dev/doc/go1.26) and [Go 1.27](https://go.dev/doc/go1.27) release notes explain recent changes.
- The [race detector guide](https://go.dev/doc/articles/race_detector) explains reports and supported platforms.
- The [fuzzing guide](https://go.dev/doc/security/fuzz/) explains seeds and failure reproduction.
- The [database guide](https://go.dev/doc/database/) covers queries, transactions and connection management.
- The [Go code review guide](https://go.dev/wiki/CodeReviewComments) gives conventions for names, error handling and package design.

When working offline, start with `go doc`. For example, `go doc -all slices` lists the installed API and `go doc -src strings.CutLast` shows the implementation that ships with your toolchain.
