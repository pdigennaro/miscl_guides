# The Complete C++ Guide

**From your first program to modern C++ (C++11 through C++26), including testing**

> **How to read this guide**
>
> - Every code block that contains a `main` function is a **complete program** you can paste into a file and build. All of them were compiled without warnings using GCC 14 (`-std=c++23 -Wall -Wextra -Wpedantic`) and run.
> - A few examples use C++23 library features (`<print>`, `<generator>`, `<expected>`, deducing `this`) and need GCC 14, Clang 18 or a recent MSVC, or newer.
> - Blocks without `main` are **fragments** that illustrate one idea.
> - Tags such as *(C++17)* or *(C++23)* mark the standard that introduced a feature. Untagged material works in C++11 or later.
> - Recommended build line for the examples: `g++ -std=c++23 -Wall -Wextra -pthread file.cpp -o app`

---

## Table of Contents

**Part I — Foundations**

1. [Introduction and Standards Timeline](#1-introduction-and-standards-timeline)
2. [Toolchain and Build Process](#2-toolchain-and-build-process)
3. [Program Structure](#3-program-structure)
4. [Types, Variables and Initialization](#4-types-variables-and-initialization)
5. [Operators and Expressions](#5-operators-and-expressions)
6. [Control Flow](#6-control-flow)
7. [Functions](#7-functions)
8. [Pointers, References and Arrays](#8-pointers-references-and-arrays)
9. [Strings](#9-strings)
10. [Enums, Structs and Unions](#10-enums-structs-and-unions)
11. [Namespaces, Headers and Linkage](#11-namespaces-headers-and-linkage)

**Part II — Object-Oriented Programming**

12. [Classes](#12-classes)
13. [Special Member Functions and the Rules of Zero, Three and Five](#13-special-member-functions-and-the-rules-of-zero-three-and-five)
14. [Operator Overloading](#14-operator-overloading)
15. [Inheritance and Polymorphism](#15-inheritance-and-polymorphism)

**Part III — Resource Management**

16. [Storage Duration and Object Lifetime](#16-storage-duration-and-object-lifetime)
17. [RAII](#17-raii)
18. [Smart Pointers](#18-smart-pointers)
19. [Move Semantics and Value Categories](#19-move-semantics-and-value-categories)

**Part IV — Generic and Compile-Time Programming**

20. [Templates](#20-templates)
21. [Concepts and Constraints](#21-concepts-and-constraints)
22. [Compile-Time Programming](#22-compile-time-programming)
23. [Lambdas and Callables](#23-lambdas-and-callables)

**Part V — The Standard Library**

24. [Containers](#24-containers)
25. [Iterators and Algorithms](#25-iterators-and-algorithms)
26. [Ranges and Views](#26-ranges-and-views)
27. [Vocabulary Types](#27-vocabulary-types)
28. [Input, Output and Formatting](#28-input-output-and-formatting)
29. [Files and the Filesystem](#29-files-and-the-filesystem)
30. [Time with chrono](#30-time-with-chrono)
31. [Random Numbers](#31-random-numbers)

**Part VI — Error Handling**

32. [Exceptions and Error Handling Strategies](#32-exceptions-and-error-handling-strategies)

**Part VII — Concurrency**

33. [Threads, Locks and Atomics](#33-threads-locks-and-atomics)
34. [Tasks, Futures and Parallel Algorithms](#34-tasks-futures-and-parallel-algorithms)
35. [Coroutines](#35-coroutines)

**Part VIII — Advanced Topics**

36. [Modules](#36-modules)
37. [Advanced Template Techniques](#37-advanced-template-techniques)
38. [Memory Deep Dive](#38-memory-deep-dive)
39. [Undefined Behavior](#39-undefined-behavior)
40. [Idioms and Design Patterns](#40-idioms-and-design-patterns)
41. [C++23 and C++26 Highlights](#41-c23-and-c26-highlights)

**Part IX — Engineering Practice**

42. [Performance](#42-performance)
43. [Build Systems and Tooling](#43-build-systems-and-tooling)
44. [Testing](#44-testing)
45. [Best Practices and Common Pitfalls](#45-best-practices-and-common-pitfalls)
46. [Learning Resources](#46-learning-resources)

**Part X — Further Topics**

47. [Overload Resolution and Argument-Dependent Lookup](#47-overload-resolution-and-argument-dependent-lookup)
48. [Writing Custom Iterators and Ranges](#48-writing-custom-iterators-and-ranges)
49. [Regular Expressions](#49-regular-expressions)

**Appendices**

- [Appendix A: Quick Reference Tables](#appendix-a-quick-reference-tables)
- [Appendix B: Glossary](#appendix-b-glossary)

---

# Part I — Foundations

## 1. Introduction and Standards Timeline

C++ is a compiled, statically typed, multi-paradigm language. It supports procedural, object-oriented, generic and functional styles, and it is designed around two principles:

- **Zero-overhead abstraction**: you don't pay for what you don't use, and what you do use is as efficient as hand-written low-level code.
- **Direct mapping to hardware**: you control memory layout, lifetime and performance.

It is used for operating systems, browsers, game engines, databases, compilers, embedded firmware, high-frequency trading and scientific computing.

### Standards timeline

| Standard | Year | Headline features |
|----------|------|-------------------|
| C++98 / C++03 | 1998 / 2003 | Classes, templates, the STL (containers, iterators, algorithms), exceptions, namespaces |
| **C++11** | 2011 | `auto`, lambdas, move semantics, smart pointers, `constexpr`, range-based `for`, `nullptr`, variadic templates, `std::thread`, uniform initialization |
| C++14 | 2014 | Generic lambdas, return type deduction, `std::make_unique`, relaxed `constexpr`, digit separators |
| **C++17** | 2017 | Structured bindings, `if constexpr`, `std::optional` / `variant` / `any`, `std::string_view`, `<filesystem>`, parallel algorithms, CTAD, fold expressions, inline variables |
| **C++20** | 2020 | Concepts, ranges, coroutines, modules, `<=>`, `std::format`, `std::span`, `std::jthread`, `consteval`, `constinit`, designated initializers |
| C++23 | 2023 | `std::print`, `std::expected`, deducing `this`, `std::generator`, `std::flat_map`, `std::mdspan`, `import std`, `ranges::to`, many new views |
| **C++26** | 2026 | Static reflection, contracts, `std::execution` (senders/receivers), hardened standard library, pack indexing, `std::inplace_vector`, `#embed`, `<linalg>`, `<simd>` |

"Modern C++" means C++11 and later. Code written in the modern style looks and behaves very differently from C++98: ownership is expressed with types, raw `new`/`delete` is rare, and far more is checked at compile time.

> **Status of C++26.** The committee completed technical work on C++26 in March 2026 and re-approved the text in November 2026 after addressing comments from the international approval ballot; formal ISO publication follows that process. Compiler support is still rolling out (GCC 16 implements most of the language features), so check your toolchain before relying on any C++26 feature.

---

## 2. Toolchain and Build Process

### Compilers

| Compiler | Platforms | Command |
|----------|-----------|---------|
| GCC | Linux, Windows (MinGW), macOS | `g++` |
| Clang | Linux, macOS, Windows | `clang++` |
| MSVC | Windows | `cl` |

```bash
# GCC / Clang
g++     -std=c++23 -Wall -Wextra -Wpedantic -O2 main.cpp -o app
clang++ -std=c++23 -Wall -Wextra -Wpedantic -O2 main.cpp -o app

# MSVC (Developer Command Prompt)
cl /std:c++latest /W4 /EHsc /O2 main.cpp

./app
```

### What happens when you build

```text
main.cpp ──► Preprocessor ──► Compiler ──► Assembler ──► Linker ──► executable
             (#include,       (parse,      (object       (resolve
              #define)         optimize)    file .o)      symbols, libs)
```

1. **Preprocessing** expands `#include` and macros, producing a *translation unit*.
2. **Compilation** turns each translation unit into an object file (`.o` / `.obj`).
3. **Linking** combines object files and libraries into an executable.

```bash
g++ -std=c++23 -c math.cpp -o math.o     # compile only
g++ -std=c++23 -c main.cpp -o main.o
g++ math.o main.o -o app                 # link
```

Errors come in matching flavours: *compile errors* (syntax, types), *linker errors* (`undefined reference`, `multiple definition`) and *runtime errors*.

### Flags worth knowing

| Flag (GCC/Clang) | Purpose |
|------------------|---------|
| `-std=c++20`, `-std=c++23`, `-std=c++26` | Select the language standard |
| `-Wall -Wextra -Wpedantic` | Enable the important warnings |
| `-Werror` | Treat warnings as errors |
| `-Wshadow -Wconversion -Wsign-conversion` | Stricter, very useful warnings |
| `-O0` / `-O2` / `-O3` | No / standard / aggressive optimization |
| `-g` | Debug information |
| `-fsanitize=address,undefined` | Catch memory errors and undefined behavior at run time |
| `-fsanitize=thread` | Catch data races |
| `-pthread` | Enable threading support |
| `-DNAME=value` | Define a preprocessor macro |
| `-I dir` / `-L dir` / `-l name` | Header path / library path / link a library |

A good development default: `-std=c++23 -Wall -Wextra -Wpedantic -g -fsanitize=address,undefined`.

---

## 3. Program Structure

```cpp
#include <iostream>   // bring in declarations for std::cout

// Execution starts at main. Returning 0 means success.
int main() {
    std::cout << "Hello, World!\n";
    return 0;         // optional in main; 0 is implied
}
```

A slightly larger program that reads input:

```cpp
#include <iostream>
#include <string>

int main() {
    std::cout << "What is your name? ";
    std::string name;
    std::getline(std::cin, name);            // read a whole line

    std::cout << "How old are you? ";
    int age = 0;
    if (!(std::cin >> age)) {                // extraction fails on non-numeric input
        std::cout << "\nThat was not a number.\n";
        return 1;
    }
    std::cout << "Hello, " << name << ". Next year you will be " << age + 1 << ".\n";
}
```

Key points:

- `#include <header>` makes a library's declarations visible.
- `std::` is the namespace of the standard library. Avoid `using namespace std;` at file scope, especially in headers.
- Statements end with `;`. Blocks are delimited by `{ }`.
- Comments: `// single line` and `/* multi-line */`.
- `'\n'` is a newline. `std::endl` also flushes the stream, which is slower and rarely needed.

---

## 4. Types, Variables and Initialization

### Fundamental types

| Type | Typical size | Notes |
|------|--------------|-------|
| `bool` | 1 byte | `true` / `false` |
| `char` | 1 byte | Signedness is implementation-defined |
| `short` | 2 bytes | At least 16 bits |
| `int` | 4 bytes | At least 16 bits |
| `long` | 4 or 8 bytes | 8 on 64-bit Linux/macOS, 4 on Windows |
| `long long` | 8 bytes | At least 64 bits |
| `float` | 4 bytes | About 7 significant digits |
| `double` | 8 bytes | About 15–16 significant digits; the default floating type |
| `std::size_t` | 8 bytes (64-bit) | Unsigned; the type of `sizeof` and container sizes |
| `std::int8_t` … `std::int64_t`, `std::uint8_t` … `std::uint64_t` | exact | From `<cstdint>`; use when the width matters |
| `char8_t`, `char16_t`, `char32_t`, `wchar_t` | varies | Unicode / wide characters |
| `void` | — | "No value" |
| `std::nullptr_t` | pointer-sized | The type of `nullptr` |

### Declaring and initializing

```cpp
#include <cstdint>
#include <iostream>
#include <limits>
#include <string>

int main() {
    int a = 42;            // copy initialization
    int b(42);             // direct initialization
    int c{42};             // brace initialization (preferred: rejects narrowing)
    int d{};               // value initialization -> 0
    // int e{3.7};         // error: narrowing conversion from double to int
    // int f;              // uninitialized: reading it is a bug

    double pi = 3.14159;
    char grade = 'A';
    bool ready = true;
    std::int64_t big = 9'000'000'000;      // digit separators (C++14)
    std::string name = "Ada";

    auto count = 10;       // int
    auto ratio = 2.5f;     // float
    auto huge  = 10ULL;    // unsigned long long
    auto text  = name;     // std::string (a copy)

    const int max_users = 100;             // cannot be modified after initialization
    constexpr double tau = 2 * 3.14159;    // must be computable at compile time

    std::cout << a + b + c + d << ' ' << pi << ' ' << grade << ' ' << ready << ' ' << big << '\n';
    std::cout << count << ' ' << ratio << ' ' << huge << ' ' << text << ' ' << max_users << ' ' << tau << '\n';
    std::cout << "int range: " << std::numeric_limits<int>::min() << " .. "
              << std::numeric_limits<int>::max() << '\n';
    std::cout << "sizeof(int)=" << sizeof(int) << " sizeof(double)=" << sizeof(double) << '\n';
}
```

**Rules of thumb**

- Always initialize variables. Prefer `{}`.
- Use `auto` when the type is obvious from the right-hand side or awkward to spell (iterators, lambdas).
- Make everything `const` that does not need to change; use `constexpr` for compile-time constants.

### Literals

```cpp
42          // int                 42u      // unsigned          42LL    // long long
0x2A        // hexadecimal         0b101010 // binary (C++14)    052     // octal
3.14        // double              3.14f    // float             1e-9    // double, scientific
'a'         // char                "text"   // const char[5]     R"(raw \n text)"   // raw string
true false  // bool                nullptr  // null pointer
1'000'000   // digit separators (C++14)
```

### Type aliases, `decltype`

```cpp
using Id = std::uint64_t;                     // modern alias (preferred over typedef)
using Callback = void (*)(int);
typedef unsigned long ulong;                  // old style, still valid

int x = 5;
decltype(x) y = 10;                           // y has the declared type of x: int
decltype(auto) z = (x);                       // int& : keeps reference-ness of the expression
```

### Conversions and casts

Implicit conversions happen automatically and can lose information. Prefer explicit, named casts:

| Cast | Use for |
|------|---------|
| `static_cast<T>(x)` | Ordinary, well-defined conversions (numeric, up/down a class hierarchy without a check) |
| `dynamic_cast<T>(x)` | Runtime-checked downcast in a polymorphic hierarchy |
| `const_cast<T>(x)` | Adding/removing `const` (rarely justified) |
| `reinterpret_cast<T>(x)` | Low-level reinterpretation of a pointer or integer (dangerous) |
| `std::bit_cast<T>(x)` *(C++20)* | Reinterpreting the bytes of an object as another type, safely |
| `(T)x` | C-style cast. Avoid: it silently picks any of the above |

```cpp
double d = 3.99;
int i = static_cast<int>(d);                        // 3: truncates toward zero
auto bits = std::bit_cast<std::uint64_t>(d);        // the IEEE-754 bit pattern (C++20, <bit>)
```

### Integer pitfalls

```cpp
#include <iostream>
#include <utility>
#include <vector>

int main() {
    std::vector<int> v{1, 2, 3};
    int i = -1;

    // if (i < v.size()) ...   // false! -1 is converted to a huge unsigned value
    if (std::cmp_less(i, v.size()))                     // safe mixed-sign comparison (C++20)
        std::cout << "-1 is less than 3\n";

    unsigned u = 0;
    --u;                                                // unsigned wrap-around is well-defined
    std::cout << u << '\n';                             // 4294967295

    std::cout << 7 / 2 << ' ' << 7 % 2 << ' ' << 7 / 2.0 << '\n';   // 3 1 3.5
    std::cout << std::in_range<unsigned char>(300) << '\n';         // 0: 300 does not fit
    // Signed overflow (INT_MAX + 1) is undefined behavior: never rely on it.
}
```

---

## 5. Operators and Expressions

| Category | Operators |
|----------|-----------|
| Arithmetic | `+  -  *  /  %`, unary `+ -`, `++ --` |
| Comparison | `==  !=  <  >  <=  >=  <=>` *(C++20)* |
| Logical | `&&  \|\|  !` (short-circuit) |
| Bitwise | `&  \|  ^  ~  <<  >>` |
| Assignment | `=  +=  -=  *=  /=  %=  &=  \|=  ^=  <<=  >>=` |
| Member access | `.  ->  .*  ->*  []  ()` |
| Other | `?:` (conditional), `,` (comma), `sizeof`, `alignof`, `typeid`, `new`, `delete`, `::` |

```cpp
#include <bitset>
#include <compare>
#include <iostream>

int main() {
    int a = 7, b = 2;
    std::cout << a / b << ' ' << a % b << ' ' << static_cast<double>(a) / b << '\n';   // 3 1 3.5

    int i = 5;
    int pre = ++i;        // i becomes 6, pre == 6
    int post = i++;       // post == 6, then i becomes 7
    std::cout << pre << ' ' << post << ' ' << i << '\n';

    // Short-circuit evaluation: the right side runs only if needed
    int* p = nullptr;
    if (p != nullptr && *p > 0) std::cout << "positive\n";

    // Conditional operator
    const char* parity = (a % 2 == 0) ? "even" : "odd";
    std::cout << parity << '\n';

    // Bit manipulation
    unsigned flags = 0b0000;
    flags |= 1u << 2;                 // set bit 2
    flags ^= 1u << 0;                 // toggle bit 0
    bool bit2 = (flags >> 2) & 1u;    // test bit 2
    flags &= ~(1u << 0);              // clear bit 0
    std::cout << std::bitset<4>{flags} << ' ' << bit2 << '\n';   // 0100 1

    // Three-way comparison (C++20)
    auto order = a <=> b;
    if (order > 0) std::cout << "a is greater\n";
}
```

**Pitfalls**

- `=` assigns, `==` compares.
- Integer division truncates: `1 / 2 == 0`.
- Never compare floating-point values with `==` after arithmetic; compare with a tolerance.
- Operator precedence surprises: `a & b == c` parses as `a & (b == c)`. Use parentheses.
- Do not modify a variable twice in one expression (`i = i++ + 1`).

---

## 6. Control Flow

```cpp
#include <iostream>
#include <map>
#include <string>
#include <vector>

enum class Color { red, green, blue };

std::string to_string(Color c) {
    switch (c) {
        case Color::red:   return "red";
        case Color::green: return "green";
        case Color::blue:  return "blue";
    }
    return "unknown";
}

int main() {
    // if / else if / else
    for (int n = 1; n <= 15; ++n) {
        if (n % 15 == 0)      std::cout << "FizzBuzz ";
        else if (n % 3 == 0)  std::cout << "Fizz ";
        else if (n % 5 == 0)  std::cout << "Buzz ";
        else                  std::cout << n << ' ';
    }
    std::cout << '\n';

    // if with an initializer (C++17): `it` is scoped to the if statement
    std::map<std::string, int> ages{{"Ada", 36}, {"Linus", 28}};
    if (auto it = ages.find("Ada"); it != ages.end())
        std::cout << it->first << " is " << it->second << '\n';

    // switch: cases fall through unless you break
    int level = 2;
    switch (level) {
        case 3:  std::cout << "three "; [[fallthrough]];
        case 2:  std::cout << "two ";   [[fallthrough]];
        case 1:  std::cout << "one\n";  break;
        default: std::cout << "none\n";
    }

    // while and do-while
    int countdown = 3;
    while (countdown > 0) std::cout << countdown-- << ' ';
    do { std::cout << "liftoff\n"; } while (false);     // body runs at least once

    // break and continue
    for (int i = 0; i < 10; ++i) {
        if (i % 2 == 0) continue;     // skip even numbers
        if (i > 7) break;             // stop the loop
        std::cout << i << ' ';        // 1 3 5 7
    }
    std::cout << '\n';

    // range-based for
    std::vector<std::string> words{"alpha", "beta", "gamma"};
    for (const auto& w : words) std::cout << w << ' ';      // read without copying
    for (auto& w : words) w += "!";                         // modify in place
    for (std::size_t i = 0; const auto& w : words)          // init-statement (C++20)
        std::cout << i++ << ':' << w << ' ';
    std::cout << '\n' << to_string(Color::green) << '\n';
}
```

Use `const auto&` in range-for loops unless you need a copy (`auto`) or need to modify the element (`auto&`).

---

## 7. Functions

```cpp
#include <iostream>
#include <string>
#include <string_view>
#include <vector>

// Declaration (prototype) can be separate from the definition
int add(int a, int b);

int add(int a, int b) { return a + b; }
double add(double a, double b) { return a + b; }              // overload: same name, different parameters

// Default arguments (must be trailing)
void greet(std::string_view name, std::string_view greeting = "Hello") {
    std::cout << greeting << ", " << name << "!\n";
}

void increment(int& x) { ++x; }                               // reference: modifies the caller's variable

int sum(const std::vector<int>& v) {                          // const reference: read-only, no copy
    int total = 0;
    for (int x : v) total += x;
    return total;
}

auto divide(double a, double b) -> double { return a / b; }   // trailing return type
auto triple(int x) { return 3 * x; }                          // deduced return type (C++14)

constexpr int square(int x) { return x * x; }                 // usable at compile time
[[nodiscard]] bool is_even(int x) { return x % 2 == 0; }      // warn if the result is ignored

int factorial(int n) { return n <= 1 ? 1 : n * factorial(n - 1); }   // recursion

int apply(int (*f)(int), int x) { return f(x); }              // function pointer parameter

struct MinMax { int min; int max; };                          // return several values in a struct
MinMax min_max(const std::vector<int>& v) {
    MinMax r{v.front(), v.front()};
    for (int x : v) {
        if (x < r.min) r.min = x;
        if (x > r.max) r.max = x;
    }
    return r;
}

int main() {
    std::cout << add(1, 2) << ' ' << add(1.5, 2.5) << '\n';
    greet("Ada");
    greet("Linus", "Hi");

    int n = 5;
    increment(n);
    std::cout << n << ' ' << sum({1, 2, 3}) << ' ' << divide(1, 4) << ' ' << triple(4) << '\n';

    static_assert(square(5) == 25);                           // evaluated by the compiler
    std::cout << is_even(4) << ' ' << factorial(5) << ' ' << apply(factorial, 4) << '\n';

    auto [lo, hi] = min_max({3, 9, -2, 7});                   // structured bindings (C++17)
    std::cout << lo << ".." << hi << '\n';
}
```

### How to pass parameters

| You want to… | Use | Example |
|--------------|-----|---------|
| Read a cheap type (`int`, `double`, pointers, `string_view`, `span`) | By value | `void f(int x)` |
| Read an expensive type | `const T&` | `void f(const std::vector<int>& v)` |
| Modify the caller's object | `T&` | `void f(std::string& s)` |
| Take ownership / store a copy | By value, then `std::move` | `void set(std::string s) { s_ = std::move(s); }` |
| Read any string | `std::string_view` | `void f(std::string_view s)` |
| Read any contiguous sequence | `std::span<const T>` | `void f(std::span<const int> s)` |
| Optional argument | `const T*` or `std::optional<T>` | `void f(const Config* cfg = nullptr)` |

### More function features

```cpp
inline int twice(int x) { return 2 * x; }      // `inline`: may be defined in several translation units

void log(const char* msg) noexcept;            // promises not to throw

[[noreturn]] void fatal(const char* msg);      // never returns

template <typename T>                          // function template (see chapter 20)
T largest(T a, T b) { return a < b ? b : a; }

void old_api() = delete;                       // calling it is a compile error

int main(int argc, char* argv[]);              // command-line arguments: argv[0] is the program name
```

Never return a reference or pointer to a local variable: the object is destroyed when the function returns.

How the compiler chooses between overloads, and how it finds functions in other namespaces, is covered in chapter 47.

---

## 8. Pointers, References and Arrays

A **pointer** stores an address and can be null or reseated. A **reference** is an alias for an existing object: it must be initialized, cannot be null and cannot be rebound.

```cpp
#include <array>
#include <iostream>

void set_to_zero(int* p) { if (p) *p = 0; }                 // pointer: "may be absent"
void swap_values(int& a, int& b) { int t = a; a = b; b = t; }   // reference: "must exist"

int main() {
    int x = 10;
    int* p = &x;         // p holds the address of x
    int& r = x;          // r is another name for x

    *p = 20;             // dereference: write through the pointer
    r = 30;              // write through the reference
    std::cout << x << ' ' << *p << ' ' << r << '\n';       // 30 30 30

    int* nothing = nullptr;                                 // always use nullptr, never 0 or NULL
    set_to_zero(nothing);                                   // safely ignored
    set_to_zero(&x);
    std::cout << x << '\n';                                 // 0

    // const and pointers: read right to left
    const int* p1 = &x;         // pointer to const int: cannot modify *p1
    int* const p2 = &x;         // const pointer to int: cannot reseat p2
    const int* const p3 = &x;   // neither
    std::cout << *p1 + *p2 + *p3 << '\n';

    // C-style arrays decay to a pointer to their first element
    int raw[5] = {1, 2, 3, 4, 5};
    int* first = raw;
    std::cout << *(first + 2) << ' ' << raw[2] << ' '
              << sizeof(raw) / sizeof(raw[0]) << '\n';     // 3 3 5

    // std::array: a fixed-size array that knows its size and does not decay
    std::array<int, 5> arr{1, 2, 3, 4, 5};
    std::cout << arr.size() << ' ' << arr.at(4) << '\n';   // at() checks bounds

    int a = 1, b = 2;
    swap_values(a, b);
    std::cout << a << ' ' << b << '\n';                     // 2 1

    // Manual dynamic allocation (shown for completeness; prefer containers and smart pointers)
    int* heap = new int{42};
    delete heap;
    int* many = new int[3]{1, 2, 3};
    delete[] many;                                          // new[] must be matched by delete[]
}
```

| | Pointer `T*` | Reference `T&` |
|---|---|---|
| Can be null | Yes | No |
| Can be reseated | Yes | No |
| Must be initialized | No (but should be) | Yes |
| Access syntax | `*p`, `p->member` | `r`, `r.member` |
| Arithmetic | Yes | No |

**Guidelines**

- Prefer references for parameters that must exist; use pointers when "no object" is a valid state.
- A raw pointer in modern C++ means *non-owning*. Ownership is expressed with smart pointers (chapter 18).
- Prefer `std::array` and `std::vector` to C arrays; prefer `std::span` to pointer-plus-length pairs.

---

## 9. Strings

`std::string` owns a resizable sequence of characters. `std::string_view` *(C++17)* is a cheap, non-owning view of characters owned by someone else.

```cpp
#include <charconv>
#include <iostream>
#include <string>
#include <string_view>

bool is_directive(std::string_view line) { return line.starts_with('#'); }   // C++20

int main() {
    using namespace std::string_literals;

    std::string s = "Hello";
    s += ", World";
    s.append("!");
    std::cout << s << " (" << s.size() << " chars)\n";                 // Hello, World! (13 chars)
    std::cout << s.substr(7, 5) << ' ' << s.find("World") << ' ' << s[0] << s.back() << '\n';
    if (s.find("xyz") == std::string::npos) std::cout << "not found\n";

    s.replace(0, 5, "Goodbye");
    s.insert(0, ">> ");
    s.erase(s.size() - 1);                                             // drop the last character
    std::cout << s << '\n';                                            // >> Goodbye, World

    std::cout << std::boolalpha << (s == ">> Goodbye, World") << ' '
              << ("apple"s < "banana"s) << '\n';                       // lexicographic comparison

    // Conversions
    int n = std::stoi("42");
    double d = std::stod("3.5");
    std::string t = std::to_string(n) + "/" + std::to_string(d);
    std::cout << t << '\n';

    // from_chars: fast, locale-independent, no exceptions (C++17)
    std::string_view text = "1234abc";
    int value = 0;
    auto [ptr, ec] = std::from_chars(text.data(), text.data() + text.size(), value);
    if (ec == std::errc{})
        std::cout << value << " rest=" << std::string_view{ptr, text.data() + text.size()} << '\n';

    // string_view: no allocation, no copy
    std::string_view sv = s;
    sv.remove_prefix(3);
    std::cout << sv.substr(0, 7) << ' ' << is_directive("#include") << '\n';

    // Raw string literal: no escaping needed
    std::string path = R"(C:\Users\ada\file.txt)";
    std::cout << path << '\n';
}
```

**Notes**

- `std::string_view` does not own its data. Never return a view of a local `std::string`, and never store a view that outlives the string it refers to.
- C strings (`const char*`, null-terminated) still appear at API boundaries. Use `s.c_str()` to pass a `std::string` to a C API.
- C++20 added `starts_with` / `ends_with`; C++23 added `contains`.
- `std::string` stores bytes, not Unicode code points. For UTF-8 text processing use a library such as ICU.

---

## 10. Enums, Structs and Unions

```cpp
#include <cstdint>
#include <iostream>
#include <string>
#include <utility>

enum class Status : std::uint8_t { ok, warning, error };   // scoped enum: no implicit conversions
enum Legacy { A, B, C };                                   // unscoped enum: names leak, converts to int

struct Point {
    double x{};                                            // default member initializers
    double y{};
    bool operator==(const Point&) const = default;         // C++20
};

struct Employee {
    std::string name;
    int age{};
    Point desk{};
    bool operator==(const Employee&) const = default;
};

struct Flags {                                             // bit-fields pack small values
    unsigned readable : 1;
    unsigned writable : 1;
    unsigned level    : 4;
};

union IntOrFloat {                                         // members share the same storage
    std::int32_t i;
    float f;
};

int main() {
    Status s = Status::warning;
    if (s == Status::warning)
        std::cout << "warning = " << static_cast<int>(s) << ' '
                  << +std::to_underlying(s) << '\n';       // to_underlying: C++23

    int legacy = B;                                        // implicit conversion (a reason to avoid it)
    std::cout << legacy << '\n';

    Point p{1.5, 2.5};                                     // aggregate initialization
    Point q{.x = 3.0, .y = 4.0};                           // designated initializers (C++20)
    Employee e{"Ada", 36, {.x = 1, .y = 2}};
    Employee copy = e;
    std::cout << std::boolalpha << (e == copy) << ' ' << (p == q) << '\n';

    auto [x, y] = q;                                       // structured bindings
    std::cout << x << ' ' << y << ' ' << e.name << ' ' << e.desk.x << '\n';

    Flags f{1, 0, 9};
    std::cout << sizeof(Flags) << ' ' << f.level << '\n';

    IntOrFloat u;
    u.i = 42;                                              // read only the member you last wrote
    std::cout << u.i << '\n';
}
```

- Prefer `enum class` to plain `enum`.
- `struct` and `class` are the same thing except for default access (`public` vs `private`). By convention, use `struct` for simple data aggregates.
- Prefer `std::variant` (chapter 27) to raw unions: it remembers which alternative is active.

---

## 11. Namespaces, Headers and Linkage

### Namespaces

```cpp
#include <iostream>

namespace geometry {
    constexpr double pi = 3.141592653589793;
    double circle_area(double r) { return pi * r * r; }

    namespace detail { int helper() { return 1; } }        // nested
}

namespace geometry::shapes {                               // nested namespace definition (C++17)
    struct Square { double side; };
}

namespace {                                                // unnamed namespace: visible in this file only
    int file_local = 7;
}

namespace geo = geometry;                                  // alias

int main() {
    using geometry::circle_area;                           // bring one name into scope
    std::cout << circle_area(1.0) << ' ' << geo::detail::helper() << ' ' << file_local << '\n';
    geometry::shapes::Square sq{2.0};
    std::cout << sq.side << '\n';
}
```

### Splitting code into files

```cpp
// ---------- math_utils.h ----------
#pragma once                       // or classic include guards: #ifndef MATH_UTILS_H ... #endif
#include <vector>

namespace math {
    double mean(const std::vector<double>& v);     // declaration
    inline constexpr int version = 2;              // inline variable (C++17): one definition program-wide

    template <typename T>                          // templates are defined in headers
    T clamp_to(T v, T lo, T hi) { return v < lo ? lo : (hi < v ? hi : v); }
}

// ---------- math_utils.cpp ----------
#include "math_utils.h"
#include <numeric>

namespace math {
    double mean(const std::vector<double>& v) {    // definition
        return v.empty() ? 0.0 : std::accumulate(v.begin(), v.end(), 0.0) / v.size();
    }
}

// ---------- main.cpp ----------
#include "math_utils.h"
#include <iostream>

int main() { std::cout << math::mean({1.0, 2.0, 3.0}) << '\n'; }
```

```bash
g++ -std=c++23 main.cpp math_utils.cpp -o app
```

### The One Definition Rule (ODR)

- Every function and variable must have **exactly one definition** in the whole program (declarations may repeat).
- Classes, templates and `inline` functions/variables may be defined in several translation units, provided every definition is identical. This is why they live in headers.
- Violating the ODR is undefined behavior and is often not diagnosed.

### Linkage

| Declaration | Linkage | Meaning |
|-------------|---------|---------|
| `int g = 1;` at namespace scope | External | Visible to other translation units |
| `static int g = 1;` or inside `namespace { }` | Internal | Private to this translation unit |
| `extern int g;` | — | Declaration of a variable defined elsewhere |
| `const int g = 1;` at namespace scope | Internal | `const` implies internal linkage |
| `inline int g = 1;` *(C++17)* | External | May appear in many translation units |
| `extern "C" void f();` | C linkage | No name mangling; callable from C |

### The preprocessor

```cpp
#define BUFFER_SIZE 1024                 // prefer: constexpr int buffer_size = 1024;
#define SQUARE(x) ((x) * (x))            // prefer: a constexpr function or template

#ifdef _WIN32
    // Windows-only code
#elif defined(__linux__)
    // Linux-only code
#endif

#if __cplusplus >= 202302L               // language version check
#endif
#ifdef __cpp_lib_expected                // feature-test macro (C++20, <version>)
#endif
```

Modern C++ replaces most macro uses: `constexpr` for constants, templates and `inline` functions for function-like macros, `std::source_location` *(C++20)* for `__FILE__` / `__LINE__`, and modules (chapter 36) for `#include`.

---

# Part II — Object-Oriented Programming

## 12. Classes

A class bundles data (member variables) with the functions that operate on it (member functions) and controls access to them. A well-designed class maintains an **invariant**: a condition that is always true for a valid object.

```cpp
#include <iostream>
#include <stdexcept>
#include <string>
#include <utility>

class BankAccount {
public:
    // Constructor with a member initializer list (members are initialized in declaration order)
    BankAccount(std::string owner, double balance)
        : owner_{std::move(owner)}, balance_{balance} {
        if (balance_ < 0) throw std::invalid_argument{"initial balance must not be negative"};
        ++open_accounts_;
    }

    // Delegating constructor; `explicit` forbids implicit conversion from std::string
    explicit BankAccount(std::string owner) : BankAccount{std::move(owner), 0.0} {}

    // This type is not copyable
    BankAccount(const BankAccount&) = delete;
    BankAccount& operator=(const BankAccount&) = delete;

    // Destructor: runs automatically when the object's lifetime ends
    ~BankAccount() { --open_accounts_; }

    void deposit(double amount) {
        if (amount <= 0) throw std::invalid_argument{"deposit must be positive"};
        balance_ += amount;
    }

    bool withdraw(double amount) {
        if (amount <= 0 || amount > balance_) return false;
        balance_ -= amount;
        return true;
    }

    // const member functions promise not to modify the object
    [[nodiscard]] double balance() const { ++reads_; return balance_; }
    [[nodiscard]] const std::string& owner() const { return owner_; }

    // static member function: belongs to the class, not to an object
    static int open_accounts() { return open_accounts_; }

    // friend: a non-member function with access to private members
    friend std::ostream& operator<<(std::ostream& os, const BankAccount& a) {
        return os << a.owner_ << ": " << a.balance_;
    }

private:
    std::string owner_;
    double balance_{0.0};                    // default member initializer
    mutable int reads_{0};                   // mutable: may change even in const functions
    inline static int open_accounts_{0};     // one shared variable for the whole class (C++17 inline)
};

int main() {
    BankAccount a{"Ada", 100.0};
    {
        BankAccount b{"Linus"};
        b.deposit(50);
        std::cout << b << " | open: " << BankAccount::open_accounts() << '\n';   // 2
    }   // b is destroyed here
    a.withdraw(30);
    std::cout << a << " | open: " << BankAccount::open_accounts() << '\n';       // 1
    std::cout << a.owner() << " has " << a.balance() << '\n';

    try {
        a.deposit(-5);
    } catch (const std::invalid_argument& e) {
        std::cout << "error: " << e.what() << '\n';
    }
}
```

### Essentials

| Concept | Summary |
|---------|---------|
| Access specifiers | `public` (interface), `private` (implementation), `protected` (visible to derived classes) |
| Constructor | Establishes the invariant. Use the member initializer list, not assignment in the body |
| `explicit` | Put it on single-argument constructors and conversion operators to prevent surprising implicit conversions |
| Destructor | Releases resources. Never let it throw |
| `const` member function | Callable on `const` objects; cannot modify non-`mutable` members |
| `this` | Pointer to the current object |
| `static` members | Shared by all objects of the class |
| `friend` | Grants a function or class access to private members; use sparingly |
| `= default` / `= delete` | Ask the compiler to generate, or forbid, a special member function |

### Const correctness

```cpp
class Temperature {
public:
    double celsius() const { return c_; }          // getter: const
    void set_celsius(double c) { c_ = c; }         // setter: non-const
private:
    double c_{};
};

void report(const Temperature& t) {
    t.celsius();          // OK
    // t.set_celsius(1);  // error: t is const
}
```

Mark every member function that does not modify the object as `const`. It documents intent and lets the function be used through `const` references.

---

## 13. Special Member Functions and the Rules of Zero, Three and Five

Every class has up to six special member functions that the compiler can generate:

| Function | Signature | Called when |
|----------|-----------|-------------|
| Default constructor | `T()` | `T x;` |
| Destructor | `~T()` | The object's lifetime ends |
| Copy constructor | `T(const T&)` | `T b = a;` |
| Copy assignment | `T& operator=(const T&)` | `b = a;` |
| Move constructor | `T(T&&) noexcept` | `T b = std::move(a);` |
| Move assignment | `T& operator=(T&&) noexcept` | `b = std::move(a);` |

- **Rule of Zero**: if your members manage themselves (`std::string`, `std::vector`, `std::unique_ptr`…), declare none of these. This is the goal for almost every class.
- **Rule of Three** (C++98): if you need a custom destructor, copy constructor or copy assignment, you need all three.
- **Rule of Five** (C++11): …and usually the two move operations as well.

### Rule of Five: a class that owns a raw resource

```cpp
#include <algorithm>
#include <cstddef>
#include <iostream>
#include <utility>

class Buffer {
public:
    explicit Buffer(std::size_t n) : size_{n}, data_{new int[n]{}} {}

    ~Buffer() { delete[] data_; }

    Buffer(const Buffer& other) : size_{other.size_}, data_{new int[other.size_]} {
        std::copy(other.data_, other.data_ + size_, data_);            // deep copy
    }

    Buffer& operator=(const Buffer& other) {
        if (this != &other) {
            Buffer tmp{other};          // copy-and-swap: strong exception guarantee
            swap(tmp);
        }
        return *this;
    }

    Buffer(Buffer&& other) noexcept
        : size_{std::exchange(other.size_, 0)},
          data_{std::exchange(other.data_, nullptr)} {}                // steal, leave other empty

    Buffer& operator=(Buffer&& other) noexcept {
        if (this != &other) {
            delete[] data_;
            size_ = std::exchange(other.size_, 0);
            data_ = std::exchange(other.data_, nullptr);
        }
        return *this;
    }

    void swap(Buffer& other) noexcept {
        std::swap(size_, other.size_);
        std::swap(data_, other.data_);
    }

    int& operator[](std::size_t i) { return data_[i]; }
    const int& operator[](std::size_t i) const { return data_[i]; }
    std::size_t size() const { return size_; }

private:
    std::size_t size_;
    int* data_;
};

int main() {
    Buffer a{3};
    a[0] = 7;
    Buffer b = a;               // copy constructor
    b[0] = 99;
    Buffer c = std::move(a);    // move constructor: a is now empty
    Buffer d{1};
    d = b;                      // copy assignment
    d = std::move(c);           // move assignment
    std::cout << b[0] << ' ' << d[0] << ' ' << a.size() << '\n';   // 99 7 0
}
```

### Rule of Zero: the same class, done properly

```cpp
#include <cstddef>
#include <vector>

class Buffer {
public:
    explicit Buffer(std::size_t n) : data_(n) {}
    int& operator[](std::size_t i) { return data_[i]; }
    std::size_t size() const { return data_.size(); }
private:
    std::vector<int> data_;     // copy, move and destruction are all correct automatically
};
```

### What the compiler generates

| You declare | Copy operations | Move operations |
|-------------|-----------------|-----------------|
| Nothing | Generated | Generated |
| A destructor or a copy operation | Generated (deprecated behavior) | **Not** generated: moves fall back to copies |
| A move operation | Deleted | Only the one you declared |

Declaring a destructor silently disables moves. If you must declare one (for example a virtual destructor in a base class), `= default` the others explicitly if you want them.

---

## 14. Operator Overloading

Operators are functions with special names. Overload them only when the meaning is unsurprising.

```cpp
#include <compare>
#include <iostream>
#include <numeric>

class Fraction {
public:
    constexpr Fraction(int n = 0, int d = 1) : num_{n}, den_{d} { normalize(); }

    // Compound assignment as a member; binary operator as a non-member built on top of it
    constexpr Fraction& operator+=(const Fraction& r) {
        num_ = num_ * r.den_ + r.num_ * den_;
        den_ *= r.den_;
        normalize();
        return *this;
    }
    friend constexpr Fraction operator+(Fraction l, const Fraction& r) { return l += r; }
    friend constexpr Fraction operator*(const Fraction& l, const Fraction& r) {
        return {l.num_ * r.num_, l.den_ * r.den_};
    }
    constexpr Fraction operator-() const { return {-num_, den_}; }     // unary minus

    // C++20: == and <=> give you all six comparison operators
    friend constexpr bool operator==(const Fraction&, const Fraction&) = default;
    friend constexpr auto operator<=>(const Fraction& l, const Fraction& r) {
        return l.num_ * r.den_ <=> r.num_ * l.den_;
    }

    explicit constexpr operator double() const { return static_cast<double>(num_) / den_; }

    friend std::ostream& operator<<(std::ostream& os, const Fraction& f) {
        return os << f.num_ << '/' << f.den_;
    }

private:
    constexpr void normalize() {
        if (den_ < 0) { num_ = -num_; den_ = -den_; }
        if (int g = std::gcd(num_, den_); g != 0) { num_ /= g; den_ /= g; }
    }
    int num_, den_;
};

int main() {
    constexpr Fraction half{1, 2}, third{1, 3};
    static_assert(half + third == Fraction{5, 6});
    static_assert(third < half);

    Fraction f = half * third + 1;        // int converts implicitly to Fraction
    std::cout << f << ' ' << -f << ' ' << static_cast<double>(f) << '\n';   // 7/6 -7/6 1.16667
    std::cout << std::boolalpha << (half >= third) << ' ' << (half != third) << '\n';
}
```

### Other commonly overloaded operators

```cpp
#include <iostream>
#include <vector>

class Counter {
public:
    Counter& operator++() { ++value_; return *this; }                   // prefix  ++c
    Counter operator++(int) { Counter old = *this; ++value_; return old; }   // postfix c++
    int value() const { return value_; }
private:
    int value_{};
};

class Polynomial {
public:
    explicit Polynomial(std::vector<double> c) : coeffs_{std::move(c)} {}
    double& operator[](std::size_t i) { return coeffs_[i]; }             // subscript
    const double& operator[](std::size_t i) const { return coeffs_[i]; }
    double operator()(double x) const {                                  // function call: a "functor"
        double result = 0;
        for (auto it = coeffs_.rbegin(); it != coeffs_.rend(); ++it) result = result * x + *it;
        return result;
    }
private:
    std::vector<double> coeffs_;
};

int main() {
    Counter c;
    ++c;
    c++;
    Polynomial p{{1, 2, 3}};                 // 1 + 2x + 3x^2
    p[0] = 5;
    std::cout << c.value() << ' ' << p(2) << '\n';   // 2 21
}
```

**Guidelines**

- Implement `a + b` in terms of `a += b`.
- Prefer non-member (often `friend`) functions for symmetric binary operators so conversions apply to both operands.
- In C++20, define `operator==` and `operator<=>`; write `= default` when member-wise comparison is right.
- Stream output is `std::ostream& operator<<(std::ostream&, const T&)`.
- Cannot be overloaded: `::`, `.`, `.*`, `?:`, `sizeof`. Should not be overloaded: `&&`, `||`, `,`.

---

## 15. Inheritance and Polymorphism

Inheritance models an *is-a* relationship. **Dynamic polymorphism** lets code written against a base class call the right derived-class function at run time through `virtual` functions.

```cpp
#include <iostream>
#include <memory>
#include <numbers>
#include <string>
#include <utility>
#include <vector>

class Shape {
public:
    explicit Shape(std::string name) : name_{std::move(name)} {}
    virtual ~Shape() = default;                      // virtual destructor: required for polymorphic bases

    virtual double area() const = 0;                 // pure virtual: Shape is abstract
    virtual void describe() const {                  // virtual with a default implementation
        std::cout << name_ << " with area " << area() << '\n';
    }
    const std::string& name() const { return name_; }

private:
    std::string name_;
};

class Circle final : public Shape {                  // final: nothing may derive from Circle
public:
    explicit Circle(double r) : Shape{"circle"}, r_{r} {}
    double area() const override { return std::numbers::pi * r_ * r_; }   // override: checked by compiler
private:
    double r_;
};

class Rectangle : public Shape {
public:
    Rectangle(double w, double h) : Shape{"rectangle"}, w_{w}, h_{h} {}
    double area() const override { return w_ * h_; }
    void describe() const override {
        Shape::describe();                           // call the base implementation
        std::cout << "  (" << w_ << " x " << h_ << ")\n";
    }
protected:
    double w_, h_;                                   // accessible to derived classes
};

int main() {
    std::vector<std::unique_ptr<Shape>> shapes;
    shapes.push_back(std::make_unique<Circle>(1.0));
    shapes.push_back(std::make_unique<Rectangle>(2.0, 3.0));

    for (const auto& s : shapes) s->describe();      // dispatched at run time

    // Runtime-checked downcast
    if (auto* rect = dynamic_cast<Rectangle*>(shapes[1].get()))
        std::cout << "shape 1 is a rectangle: " << rect->area() << '\n';
    if (dynamic_cast<Rectangle*>(shapes[0].get()) == nullptr)
        std::cout << "shape 0 is not a rectangle\n";
}
```

### Rules that prevent the classic bugs

- **Always write `override`** on overriding functions. A typo then becomes a compile error instead of a silent new function.
- **Give polymorphic base classes a virtual destructor**; otherwise `delete base_ptr` is undefined behavior.
- **Avoid slicing**: copying a derived object into a base *object* throws away the derived part. Use polymorphic objects through references or pointers.

```cpp
void by_value(Shape s);            // slices (and will not compile here because Shape is abstract)
void by_reference(const Shape& s); // correct
```

- **Do not call virtual functions from constructors or destructors**: the derived part does not exist yet (or any more), so the base version runs.
- Prefer **composition** ("has-a") over inheritance unless you need substitutability.

### Access and inheritance kind

| Inheritance | Base `public` members become | Base `protected` members become |
|-------------|------------------------------|---------------------------------|
| `class D : public B` | `public` | `protected` |
| `class D : protected B` | `protected` | `protected` |
| `class D : private B` (default for `class`) | `private` | `private` |

Use `public` inheritance for is-a. Private inheritance is an implementation detail and is usually better expressed as a member.

### Interfaces, multiple inheritance and the diamond

An *interface* in C++ is a class with only pure virtual functions and a virtual destructor. A class may inherit from several bases. If two bases share a common base, use **virtual inheritance** so there is only one copy of it:

```cpp
#include <iostream>

struct Device {
    int id = 0;
    virtual ~Device() = default;
};
struct Scanner : virtual Device {
    void scan() const { std::cout << "scan on device " << id << '\n'; }
};
struct Printer : virtual Device {
    void print() const { std::cout << "print on device " << id << '\n'; }
};
struct Copier : Scanner, Printer {};       // one shared Device sub-object

int main() {
    Copier c;
    c.id = 7;          // unambiguous thanks to virtual inheritance
    c.scan();
    c.print();
}
```

### How virtual dispatch works, and what it costs

Each polymorphic class has a table of function pointers (the *vtable*); each object stores a hidden pointer to its class's table. A virtual call loads that pointer, loads the function address and makes an indirect call. The costs are one pointer per object, an indirection per call and, more importantly, lost inlining. This is negligible in most code but matters in very hot loops, where static polymorphism (templates, CRTP, `std::variant`) is an alternative.

### Runtime type information

```cpp
#include <typeinfo>

const std::type_info& info = typeid(*shape_ptr);     // dynamic type of a polymorphic object
if (typeid(*shape_ptr) == typeid(Circle)) { /* ... */ }
```

Frequent use of `dynamic_cast` or `typeid` usually indicates a missing virtual function.

---

# Part III — Resource Management

## 16. Storage Duration and Object Lifetime

| Storage duration | Declared as | Lifetime | Where |
|------------------|-------------|----------|-------|
| Automatic | Local variables | Until the end of the enclosing block | Stack |
| Static | Globals, `static` locals, `static` members | Whole program | Data segment |
| Thread | `thread_local` | Lifetime of the thread | Per-thread storage |
| Dynamic | `new`, `make_unique`, containers | Until explicitly released | Heap (free store) |

```cpp
#include <iostream>
#include <string>
#include <utility>

struct Noisy {
    std::string name;
    explicit Noisy(std::string n) : name{std::move(n)} { std::cout << "  ctor " << name << '\n'; }
    ~Noisy() { std::cout << "  dtor " << name << '\n'; }
};

Noisy global{"global"};                      // static storage: constructed before main

int next_id() {
    static int counter = 0;                  // initialized once, keeps its value between calls
    return ++counter;
}

int main() {
    std::cout << "main begins\n";
    Noisy a{"a"};                            // automatic storage
    {
        Noisy b{"b"};
    }                                        // b destroyed here
    Noisy* heap = new Noisy{"heap"};         // dynamic storage
    delete heap;                             // destroyed only when you say so
    std::cout << next_id() << next_id() << next_id() << '\n';   // 123
    std::cout << "main ends\n";
}                                            // a destroyed, then (after main) global
```

**Key facts**

- Local objects are destroyed in **reverse order of construction** when their scope ends, even when an exception is thrown. This determinism is the foundation of RAII.
- The stack is fast but limited (typically 1–8 MB). Large or long-lived data belongs on the heap, normally through a container.
- A **dangling** pointer or reference refers to an object whose lifetime has ended. Using it is undefined behavior.
- The initialization order of globals in *different* translation units is unspecified (the "static initialization order fiasco"). Prefer function-local statics, which are initialized on first use, thread-safely.

### Temporaries and lifetime extension

```cpp
const std::string& ok = std::string{"temp"};      // lifetime of the temporary is extended to `ok`
std::string_view bad = std::string{"temp"};       // dangling: the temporary dies at the semicolon

const std::string& first_word();                  // if this returns a reference to a local: dangling
```

---

## 17. RAII

**Resource Acquisition Is Initialization** is the central idiom of C++: acquire a resource in a constructor and release it in the destructor. Because destructors run automatically, the resource cannot leak, whichever way the scope is left (normal exit, early `return`, exception).

Resources include memory, files, sockets, locks, database transactions and GPU handles.

```cpp
#include <cstdio>
#include <iostream>
#include <stdexcept>
#include <string>
#include <utility>

class File {
public:
    File(const std::string& path, const char* mode) : handle_{std::fopen(path.c_str(), mode)} {
        if (!handle_) throw std::runtime_error{"cannot open " + path};
    }
    ~File() { if (handle_) std::fclose(handle_); }

    File(const File&) = delete;                              // exactly one owner
    File& operator=(const File&) = delete;
    File(File&& other) noexcept : handle_{std::exchange(other.handle_, nullptr)} {}
    File& operator=(File&& other) noexcept {
        if (this != &other) {
            if (handle_) std::fclose(handle_);
            handle_ = std::exchange(other.handle_, nullptr);
        }
        return *this;
    }

    void write(const std::string& text) {
        if (std::fputs(text.c_str(), handle_) == EOF) throw std::runtime_error{"write failed"};
    }

private:
    std::FILE* handle_;
};

// A generic scope guard: run any cleanup at scope exit
template <typename F>
class ScopeGuard {
public:
    explicit ScopeGuard(F f) : f_{std::move(f)} {}
    ~ScopeGuard() { f_(); }
    ScopeGuard(const ScopeGuard&) = delete;
    ScopeGuard& operator=(const ScopeGuard&) = delete;
private:
    F f_;
};

int main() {
    try {
        File log{"raii_demo.txt", "w"};
        ScopeGuard cleanup{[] { std::remove("raii_demo.txt"); std::cout << "temp file removed\n"; }};
        log.write("first line\n");
        throw std::runtime_error{"something went wrong"};    // the file is still closed and removed
    } catch (const std::exception& e) {
        std::cout << "caught: " << e.what() << '\n';
    }
}
```

The standard library is built on RAII: `std::vector` and `std::string` (memory), `std::unique_ptr` / `std::shared_ptr` (ownership), `std::fstream` (files), `std::lock_guard` / `std::scoped_lock` (mutexes), `std::jthread` (threads).

> If you write `new`, `delete`, `fopen`, `lock()` or `malloc` directly in application code, ask which RAII type should own that resource instead.

---

## 18. Smart Pointers

Smart pointers (in `<memory>`) are RAII wrappers that express **ownership**.

| Type | Ownership | Cost | Use when |
|------|-----------|------|----------|
| `std::unique_ptr<T>` | Exclusive; movable, not copyable | Same as a raw pointer | The default for heap objects |
| `std::shared_ptr<T>` | Shared; reference-counted | Control block + atomic counter | Lifetime really is shared |
| `std::weak_ptr<T>` | None; observes a `shared_ptr` | — | Breaking cycles, caches, observers |
| `T*` / `T&` | None | — | Non-owning access to an object that outlives the use |

```cpp
#include <cstdio>
#include <iostream>
#include <memory>
#include <string>
#include <utility>

struct Widget {
    std::string name;
    explicit Widget(std::string n) : name{std::move(n)} { std::cout << "  + " << name << '\n'; }
    ~Widget() { std::cout << "  - " << name << '\n'; }
};

std::unique_ptr<Widget> make_widget(std::string name) {      // factory: returns ownership
    return std::make_unique<Widget>(std::move(name));
}
void consume(std::unique_ptr<Widget> w) {                    // sink: takes ownership
    std::cout << "  consumed " << w->name << '\n';
}
void inspect(const Widget& w) {                              // just uses the object: no smart pointer
    std::cout << "  inspecting " << w.name << '\n';
}

struct Node {
    std::string name;
    std::shared_ptr<Node> next;          // owning link
    std::weak_ptr<Node> prev;            // non-owning back link: breaks the reference cycle
    ~Node() { std::cout << "  node " << name << " destroyed\n"; }
};

int main() {
    std::cout << "unique_ptr\n";
    auto u = make_widget("unique");
    inspect(*u);
    consume(std::move(u));                                   // ownership transferred
    std::cout << "  u is now " << (u ? "valid" : "null") << '\n';

    std::cout << "shared_ptr\n";
    auto s1 = std::make_shared<Widget>("shared");
    {
        auto s2 = s1;                                        // second owner
        std::cout << "  use_count = " << s1.use_count() << '\n';   // 2
    }
    std::cout << "  use_count = " << s1.use_count() << '\n';       // 1

    std::cout << "weak_ptr\n";
    std::weak_ptr<Widget> weak = s1;
    if (auto locked = weak.lock()) std::cout << "  still alive: " << locked->name << '\n';
    s1.reset();                                              // last owner gone: Widget destroyed
    std::cout << "  expired: " << std::boolalpha << weak.expired() << '\n';

    std::cout << "cycle broken by weak_ptr\n";
    auto a = std::make_shared<Node>();
    auto b = std::make_shared<Node>();
    a->name = "a";
    b->name = "b";
    a->next = b;
    b->prev = a;                                             // with shared_ptr here, neither would be freed

    std::cout << "custom deleter\n";
    std::unique_ptr<std::FILE, int (*)(std::FILE*)> file{std::tmpfile(), &std::fclose};
    if (file) std::fputs("hello\n", file.get());
}   // file closed, nodes destroyed
```

**Guidelines**

- Create with `std::make_unique` / `std::make_shared`; avoid naked `new`.
- Default to `unique_ptr`. It converts to `shared_ptr` if you later need sharing.
- Pass smart pointers only when ownership is involved: `unique_ptr<T>` by value to transfer, `shared_ptr<T>` by value to share. Otherwise pass `T&` or `T*`.
- `shared_ptr` makes the *count* thread-safe, not the object it points to.
- To obtain a `shared_ptr` to `this`, derive from `std::enable_shared_from_this<T>` and call `shared_from_this()`.

---

## 19. Move Semantics and Value Categories

Copying a `std::vector` of a million elements allocates and copies a million elements. **Moving** it just transfers three pointers and leaves the source empty. Move semantics *(C++11)* let you transfer resources from objects that are about to disappear.

### Value categories in brief

| Category | Intuition | Examples |
|----------|-----------|----------|
| **lvalue** | Has a name / identity; you can take its address | `x`, `v[0]`, `*p`, a string literal |
| **prvalue** | A pure temporary value | `42`, `x + y`, `std::string{"a"}`, `f()` returning by value |
| **xvalue** | An "expiring" object whose resources may be reused | `std::move(x)`, `f()` returning `T&&` |

*rvalue* = prvalue or xvalue. An **rvalue reference** `T&&` binds to rvalues, so overloading on `const T&` versus `T&&` lets a function distinguish "must copy" from "may steal".

`std::move(x)` does not move anything. It is a cast to an rvalue reference that *permits* a move.

```cpp
#include <iostream>
#include <string>
#include <utility>
#include <vector>

struct Tracer {
    std::string tag;
    explicit Tracer(std::string t) : tag{std::move(t)} { std::cout << "  construct " << tag << '\n'; }
    Tracer(const Tracer& o) : tag{o.tag} { std::cout << "  COPY " << tag << '\n'; }
    Tracer(Tracer&& o) noexcept : tag{std::move(o.tag)} { std::cout << "  move " << tag << '\n'; }
    Tracer& operator=(const Tracer& o) { tag = o.tag; std::cout << "  COPY-assign\n"; return *this; }
    Tracer& operator=(Tracer&& o) noexcept { tag = std::move(o.tag); std::cout << "  move-assign\n"; return *this; }
};

Tracer make(std::string tag) { return Tracer{std::move(tag)}; }   // guaranteed copy elision (C++17)

void sink(Tracer t) { std::cout << "  sink got " << t.tag << '\n'; }

// Perfect forwarding: T&& on a deduced T is a *forwarding reference*
template <typename T>
void relay(T&& x) { sink(std::forward<T>(x)); }

int main() {
    std::cout << "1. return by value: no copy, no move\n";
    Tracer a = make("a");

    std::cout << "2. copy\n";
    Tracer b = a;

    std::cout << "3. move\n";
    Tracer c = std::move(a);          // a is now in a valid but unspecified state

    std::cout << "4. forwarding an lvalue copies\n";
    relay(b);

    std::cout << "5. forwarding an rvalue moves\n";
    relay(std::move(c));

    std::cout << "6. vector reallocation uses the noexcept move constructor\n";
    std::vector<Tracer> v;
    v.push_back(make("v1"));
    v.push_back(make("v2"));
}
```

### Rules

- After `std::move(x)`, treat `x` as *valid but unspecified*: you may assign to it or destroy it, nothing else.
- Mark move constructors and move assignment **`noexcept`**. `std::vector` only moves elements during reallocation if the move cannot throw; otherwise it copies.
- **Do not write `return std::move(local);`**. Returning a local by name already moves (or elides entirely); the explicit move prevents elision.
- Use `std::move` on rvalue-reference parameters and `std::forward<T>` on forwarding references — in both cases on the *last* use.
- `const` objects cannot be moved from: `std::move` on a `const T` silently copies.

### Sink parameters

```cpp
class Person {
public:
    explicit Person(std::string name) : name_{std::move(name)} {}   // by value + move: optimal for both
private:                                                            // lvalue and rvalue arguments
    std::string name_;
};
```

### Ref-qualified member functions

```cpp
class Builder {
public:
    std::string& result() & { return s_; }                 // called on lvalues: return a reference
    std::string result() && { return std::move(s_); }      // called on temporaries: move the data out
private:
    std::string s_;
};
```

### Copy elision

Since C++17, initializing an object from a prvalue of the same type constructs it directly in place (`T x = make();` performs no copy and no move). Named return value optimization (returning a named local) is not guaranteed but is performed by every mainstream compiler.

---

# Part IV — Generic and Compile-Time Programming

## 20. Templates

Templates let you write code once for many types. The compiler generates (*instantiates*) a concrete version for each set of template arguments actually used, so there is no runtime cost.

```cpp
#include <array>
#include <iostream>
#include <stdexcept>
#include <string>
#include <utility>
#include <vector>

// Function template
template <typename T>
T max_of(T a, T b) { return a < b ? b : a; }

// Abbreviated function template (C++20): `auto` parameters
auto twice(auto x) { return x + x; }

// Class template
template <typename T>
class Stack {
public:
    void push(T value) { data_.push_back(std::move(value)); }
    T pop() {
        if (data_.empty()) throw std::out_of_range{"pop from empty stack"};
        T value = std::move(data_.back());
        data_.pop_back();
        return value;
    }
    bool empty() const { return data_.empty(); }
    std::size_t size() const { return data_.size(); }
private:
    std::vector<T> data_;
};

// Non-type template parameter: N is a compile-time value
template <typename T, std::size_t N>
T sum(const std::array<T, N>& a) {
    T total{};
    for (const auto& x : a) total += x;
    return total;
}

// Primary template, full specialization and partial specializations
template <typename T> struct TypeName             { static constexpr const char* value = "unknown"; };
template <>           struct TypeName<int>        { static constexpr const char* value = "int"; };
template <typename T> struct TypeName<T*>         { static constexpr const char* value = "pointer"; };
template <typename T> struct TypeName<std::vector<T>> { static constexpr const char* value = "vector"; };

// Alias template and variable template
template <typename T> using Grid = std::vector<std::vector<T>>;
template <typename T> constexpr T pi_v = T(3.1415926535897932385L);

// Variadic templates and fold expressions (C++17)
template <typename... Args>
auto sum_all(Args... args) { return (args + ... + 0); }

template <typename... Args>
void print_all(const Args&... args) {
    ((std::cout << args << ' '), ...);
    std::cout << "(" << sizeof...(Args) << " values)\n";
}

// Class template argument deduction (CTAD, C++17)
template <typename T>
struct Box { T value; };

int main() {
    std::cout << max_of(3, 7) << ' ' << max_of(std::string{"apple"}, std::string{"pear"}) << '\n';
    // max_of(1, 2.5);                      // error: T deduced as both int and double
    std::cout << max_of<double>(1, 2.5) << ' ' << twice(21) << ' ' << twice(std::string{"ab"}) << '\n';

    Stack<std::string> stack;
    stack.push("first");
    stack.push("second");
    std::cout << stack.pop() << ' ' << stack.size() << '\n';

    std::cout << sum(std::array{1.5, 2.5, 3.0}) << '\n';                       // T = double, N = 3

    std::cout << TypeName<int>::value << ' ' << TypeName<double*>::value << ' '
              << TypeName<std::vector<char>>::value << ' ' << TypeName<float>::value << '\n';

    Grid<int> grid(2, std::vector<int>(3, 0));
    std::cout << grid.size() << 'x' << grid[0].size() << ' ' << pi_v<float> << '\n';

    std::cout << sum_all(1, 2, 3, 4) << '\n';
    print_all("mixed", 42, 3.14, 'c');

    std::pair p{1, 2.5};                    // std::pair<int, double>
    std::vector v{1, 2, 3};                 // std::vector<int>
    Box b{std::string{"deduced"}};          // Box<std::string> (aggregate CTAD, C++20)
    std::cout << p.second << ' ' << v.size() << ' ' << b.value << '\n';
}
```

### Things to know

- **Templates live in headers.** The compiler needs the full definition at the point of instantiation.
- **Only what you use is instantiated.** A member function of a class template that is never called is never compiled, so errors in it can stay hidden.
- **Two-phase lookup.** Names that depend on a template parameter are resolved at instantiation. Inside a template you sometimes need to tell the compiler what a dependent name is:

```cpp
template <typename Container>
void first(const Container& c) {
    typename Container::const_iterator it = c.begin();    // `typename`: this dependent name is a type
    auto n = c.template get<0>();                          // `template`: this dependent name is a template
}
```

- **Template template parameters** take a template as an argument:

```cpp
template <template <typename...> class Container, typename T>
Container<T> make_container(std::initializer_list<T> init) { return Container<T>(init); }

auto v = make_container<std::vector>({1, 2, 3});
```

- **Deduction guides** teach CTAD how to deduce:

```cpp
template <typename T>
struct Wrapper {
    T value;
    template <typename U> Wrapper(U&& u) : value(std::forward<U>(u)) {}
};
template <typename U> Wrapper(U&&) -> Wrapper<std::decay_t<U>>;     // deduction guide
Wrapper w{"text"};                                                  // Wrapper<const char*>
```

---

## 21. Concepts and Constraints

Concepts *(C++20)* are named, compile-time predicates on template arguments. They state what a template requires, select overloads and turn pages of template error messages into one line such as "constraint `std::integral<T>` not satisfied".

```cpp
#include <concepts>
#include <iostream>
#include <iterator>
#include <list>
#include <string>
#include <vector>

// 1. Define a concept from other concepts
template <typename T>
concept Numeric = std::integral<T> || std::floating_point<T>;

// 2. Define a concept with a requires-expression
template <typename T>
concept Printable = requires(std::ostream& os, const T& value) {
    { os << value } -> std::same_as<std::ostream&>;      // expression must compile and have this type
};

template <typename C>
concept Container = requires(C c) {
    typename C::value_type;                               // nested type must exist
    { c.begin() } -> std::input_or_output_iterator;
    { c.end() };
    { c.size() } -> std::convertible_to<std::size_t>;
};

// 3. Four equivalent ways to constrain a template
template <Numeric T>                       T square(T x) { return x * x; }
template <typename T> requires Numeric<T>  T cube(T x) { return x * x * x; }
template <typename T> T half(T x) requires Numeric<T> { return x / 2; }
auto negate(Numeric auto x) { return -x; }

template <Container C>
    requires Printable<typename C::value_type>
void print_all(const C& c) {
    for (const auto& element : c) std::cout << element << ' ';
    std::cout << '\n';
}

// 4. Overloading on concepts: the most constrained viable overload wins
void describe(std::integral auto x)       { std::cout << x << " is an integer\n"; }
void describe(std::floating_point auto x) { std::cout << x << " is floating-point\n"; }
void describe(auto)                       { std::cout << "something else\n"; }

template <std::input_iterator It>
void advance_by(It& it, int n) { while (n-- > 0) ++it; }             // O(n) for any iterator

template <std::random_access_iterator It>
void advance_by(It& it, int n) { it += n; }                          // O(1) when possible

int main() {
    std::cout << square(4) << ' ' << cube(1.5) << ' ' << half(9) << ' ' << negate(2.5) << '\n';
    // square(std::string{"x"});          // error: constraint 'Numeric<std::string>' not satisfied

    print_all(std::vector{1, 2, 3});
    print_all(std::list<std::string>{"a", "b"});

    describe(42);
    describe(3.14);
    describe("text");

    std::vector<int> v{10, 20, 30, 40};
    std::list<int> l{10, 20, 30, 40};
    auto vi = v.begin();
    auto li = l.begin();
    advance_by(vi, 2);                     // picks the random-access overload
    advance_by(li, 2);                     // picks the generic overload
    std::cout << *vi << ' ' << *li << '\n';

    static_assert(Numeric<int> && !Numeric<std::string>);
    static_assert(Container<std::vector<int>> && !Container<int>);
}
```

### Standard concepts you will use most

| Header | Concepts |
|--------|----------|
| `<concepts>` | `same_as`, `derived_from`, `convertible_to`, `integral`, `signed_integral`, `unsigned_integral`, `floating_point`, `default_initializable`, `copyable`, `movable`, `regular`, `equality_comparable`, `totally_ordered`, `invocable`, `predicate` |
| `<iterator>` | `input_iterator`, `forward_iterator`, `bidirectional_iterator`, `random_access_iterator`, `contiguous_iterator` |
| `<ranges>` | `range`, `sized_range`, `view`, `input_range`, `forward_range`, `random_access_range`, `contiguous_range` |

Before C++20 the same effect required SFINAE and `std::enable_if` (chapter 37). Prefer concepts in new code.

---

## 22. Compile-Time Programming

Work done at compile time costs nothing at run time and turns bugs into compile errors.

| Keyword | Meaning |
|---------|---------|
| `constexpr` variable | Value is a compile-time constant |
| `constexpr` function | *May* run at compile time if given constant arguments; otherwise runs normally |
| `consteval` function *(C++20)* | *Must* run at compile time ("immediate function") |
| `constinit` variable *(C++20)* | Must be initialized at compile time, but is not `const` afterwards |
| `static_assert(cond, msg)` | Compile-time assertion |
| `if constexpr (cond)` *(C++17)* | Compile-time branch; the discarded branch is not instantiated |
| `if consteval` *(C++23)* | Branch on whether evaluation is happening at compile time |

```cpp
#include <array>
#include <iostream>
#include <string>
#include <type_traits>
#include <vector>

constexpr unsigned long long factorial(unsigned n) {
    return n <= 1 ? 1 : n * factorial(n - 1);
}

consteval int must_be_compile_time(int x) { return x * x; }

// Build a lookup table at compile time
template <std::size_t N>
constexpr std::array<int, N> make_squares() {
    std::array<int, N> table{};
    for (std::size_t i = 0; i < N; ++i) table[i] = static_cast<int>(i * i);
    return table;
}

// constexpr functions can use std::vector and std::string internally (C++20)
constexpr int count_primes_below(int n) {
    std::vector<bool> is_prime(static_cast<std::size_t>(n), true);
    int count = 0;
    for (int i = 2; i < n; ++i) {
        if (!is_prime[static_cast<std::size_t>(i)]) continue;
        ++count;
        for (int j = 2 * i; j < n; j += i) is_prime[static_cast<std::size_t>(j)] = false;
    }
    return count;
}

constinit int global_counter = must_be_compile_time(4);    // no static-initialization-order problems

// if constexpr: one function template, different code per type
template <typename T>
std::string describe(const T& value) {
    if constexpr (std::is_integral_v<T>)             return "integer " + std::to_string(value);
    else if constexpr (std::is_floating_point_v<T>)  return "floating " + std::to_string(value);
    else if constexpr (std::is_convertible_v<T, std::string>) return "string " + std::string{value};
    else                                             return "unknown";
}

int main() {
    static_assert(factorial(10) == 3'628'800);
    static_assert(count_primes_below(100) == 25);

    constexpr auto squares = make_squares<8>();
    static_assert(squares[7] == 49);

    int runtime_value = 5;
    std::cout << factorial(static_cast<unsigned>(runtime_value)) << '\n';   // also usable at run time
    // must_be_compile_time(runtime_value);                                 // error: not a constant

    std::cout << squares[5] << ' ' << ++global_counter << '\n';
    std::cout << describe(42) << " | " << describe(2.5) << " | " << describe("hi") << '\n';
}
```

### Type traits

`<type_traits>` provides compile-time queries and transformations on types:

```cpp
static_assert(std::is_integral_v<int>);
static_assert(std::is_same_v<std::remove_const_t<const int>, int>);
static_assert(std::is_base_of_v<Shape, Circle>);
static_assert(std::is_trivially_copyable_v<Point>);
static_assert(std::is_nothrow_move_constructible_v<std::string>);

std::make_unsigned_t<int> u = 5;                         // unsigned int
std::common_type_t<int, double> c = 1.5;                 // double
std::invoke_result_t<decltype(&factorial), unsigned> r;  // unsigned long long
```

Since C++20, most uses of traits for *constraining* templates are better expressed with concepts.

---

## 23. Lambdas and Callables

A lambda expression creates an unnamed function object in place: `[captures](parameters) -> return_type { body }`.

| Capture | Meaning |
|---------|---------|
| `[]` | Capture nothing |
| `[x]` | Copy `x` |
| `[&x]` | Reference to `x` |
| `[=]` / `[&]` | Copy / reference everything used (prefer explicit captures) |
| `[this]` / `[*this]` | Capture the current object by pointer / by copy |
| `[y = expr]` | Init-capture *(C++14)*: create a new member, e.g. to move something in |

```cpp
#include <algorithm>
#include <functional>
#include <iostream>
#include <memory>
#include <string>
#include <utility>
#include <vector>

std::function<int(int)> make_adder(int n) {
    return [n](int x) { return x + n; };            // captures by value: safe to return
}

int main() {
    auto square = [](int x) { return x * x; };
    std::cout << square(7) << '\n';

    int factor = 3, total = 0;
    auto scale = [factor](int x) { return x * factor; };        // by value (a snapshot)
    auto accumulate = [&total](int x) { total += x; };          // by reference
    accumulate(scale(5));
    accumulate(scale(1));
    std::cout << total << '\n';                                 // 18

    auto counter = [n = 0]() mutable { return ++n; };           // init-capture + mutable state
    counter();
    counter();
    std::cout << counter() << '\n';                             // 3

    auto ptr = std::make_unique<std::string>("moved into the lambda");
    auto owner = [p = std::move(ptr)] { return p->size(); };    // move-only capture
    std::cout << owner() << '\n';

    auto add = [](auto a, auto b) { return a + b; };            // generic lambda (C++14)
    std::cout << add(1, 2) << ' ' << add(std::string{"ab"}, "cd") << '\n';

    std::vector<int> v{5, 2, 8, 1, 9};
    std::sort(v.begin(), v.end(), [](int a, int b) { return a > b; });      // descending
    auto big = std::count_if(v.begin(), v.end(), [](int x) { return x > 4; });
    std::cout << v.front() << ' ' << big << '\n';               // 9 3

    auto add10 = make_adder(10);
    std::cout << add10(5) << '\n';

    // Recursion before C++23: pass the lambda to itself
    auto fact = [](auto&& self, int n) -> int { return n <= 1 ? 1 : n * self(self, n - 1); };
    std::cout << fact(fact, 5) << '\n';

    constexpr auto cube = [](int x) { return x * x * x; };      // lambdas are constexpr-capable (C++17)
    static_assert(cube(3) == 27);

    std::cout << std::invoke(square, 4) << '\n';                // uniform call syntax for any callable
}
```

### Callables and how to store them

| Type | What it holds | Cost |
|------|---------------|------|
| `auto f = [] {...};` | Exactly that lambda | Zero overhead; inlinable |
| Template parameter `F&& f` | Any callable | Zero overhead |
| Function pointer `R (*)(Args)` | Free functions, capture-less lambdas | One indirect call |
| `std::function<R(Args)>` | Any copyable callable (type-erased) | Indirect call, possible heap allocation |
| `std::move_only_function<R(Args)>` *(C++23)* | Any movable callable | Like `std::function` without requiring copyability |
| `std::function_ref<R(Args)>` *(C++26)* | Non-owning reference to a callable | Two pointers; ideal for parameters |

```cpp
template <typename F>
void repeat(int n, F&& f) { for (int i = 0; i < n; ++i) f(i); }       // fastest: fully inlined

void on_click(std::function<void(int, int)> handler);                // flexible: stores any callable

auto bound = std::bind_front(&Widget::resize, &widget, 800);         // partial application (C++20)
bound(600);                                                          // widget.resize(800, 600)
```

**Danger:** a lambda that captures by reference must not outlive what it refers to. Returning `[&]` lambdas from functions, or handing them to another thread or an event loop, produces dangling references.

---

# Part V — The Standard Library

## 24. Containers

### Choosing a container

| Container | Structure | Access | Insert / erase | Use it when |
|-----------|-----------|--------|----------------|-------------|
| `std::vector<T>` | Dynamic array | O(1) index | O(1) amortized at end, O(n) elsewhere | **Default choice** |
| `std::array<T, N>` | Fixed array | O(1) | — | Size known at compile time |
| `std::deque<T>` | Blocks of arrays | O(1) index | O(1) at both ends | Queue with indexing |
| `std::list<T>` / `std::forward_list<T>` | Linked list | O(n) | O(1) given an iterator | Stable iterators, frequent splicing |
| `std::map<K, V>` / `std::set<K>` | Balanced tree | O(log n) | O(log n) | Sorted order, range queries |
| `std::unordered_map<K, V>` / `std::unordered_set<K>` | Hash table | O(1) average | O(1) average | Fast lookup, order irrelevant |
| `std::multimap` / `std::multiset` (and unordered versions) | As above | As above | As above | Duplicate keys |
| `std::stack`, `std::queue`, `std::priority_queue` | Adaptors | Top / front only | O(1) or O(log n) | LIFO, FIFO, heap |
| `std::flat_map` / `std::flat_set` *(C++23)* | Sorted vectors | O(log n), cache-friendly | O(n) | Read-heavy sorted maps |
| `std::inplace_vector<T, N>` *(C++26)* | Fixed-capacity vector, no heap | O(1) | O(1) at end | Embedded, real-time |
| `std::span<T>` *(C++20)* | Non-owning view | O(1) | — | Function parameters |
| `std::mdspan` *(C++23)* | Non-owning multi-dimensional view | O(1) | — | Matrices, tensors |

When in doubt, use `std::vector`. Its contiguous memory is so cache-friendly that it beats node-based containers in most real workloads, even with O(n) insertions.

### Sequence containers

```cpp
#include <array>
#include <deque>
#include <iostream>
#include <list>
#include <span>
#include <string>
#include <vector>

void print(std::span<const int> values) {          // accepts vector, array, C array, sub-ranges
    for (int x : values) std::cout << x << ' ';
    std::cout << '\n';
}

int main() {
    std::vector<int> v{3, 1, 4};
    v.push_back(1);
    v.emplace_back(5);                              // construct in place
    v.insert(v.begin() + 1, 9);                     // 3 9 1 4 1 5
    v.erase(v.begin());                             // 9 1 4 1 5
    v.reserve(100);                                 // pre-allocate: avoids repeated reallocation
    std::cout << v.size() << '/' << v.capacity() << " front=" << v.front()
              << " back=" << v.back() << " v[2]=" << v[2] << " at(2)=" << v.at(2) << '\n';
    print(v);

    std::erase_if(v, [](int x) { return x % 2 == 0; });      // C++20: replaces erase-remove
    print(v);                                                // 9 1 1 5

    std::array<int, 4> a{1, 2, 3, 4};
    int raw[] = {7, 8, 9};
    print(a);
    print(raw);
    print(std::span{v}.first(2));                   // a view of the first two elements

    std::deque<int> d{2, 3};
    d.push_front(1);
    d.push_back(4);
    std::cout << d.front() << ' ' << d[1] << ' ' << d.back() << '\n';

    std::list<std::string> names{"carol", "bob"};
    names.push_front("alice");
    names.sort();
    names.remove("bob");
    for (const auto& n : names) std::cout << n << ' ';
    std::cout << '\n';

    std::vector<std::vector<int>> grid(3, std::vector<int>(4, 0));   // 3 rows x 4 columns
    grid[1][2] = 7;
    std::cout << grid.size() << 'x' << grid[0].size() << ' ' << grid[1][2] << '\n';
}
```

### Associative containers and adaptors

```cpp
#include <functional>
#include <iostream>
#include <map>
#include <queue>
#include <set>
#include <stack>
#include <string>
#include <unordered_map>
#include <unordered_set>
#include <vector>

struct Point {
    int x, y;
    bool operator==(const Point&) const = default;
};

struct PointHash {                                  // custom hash for a user-defined key
    std::size_t operator()(const Point& p) const noexcept {
        return std::hash<int>{}(p.x) ^ (std::hash<int>{}(p.y) << 1);
    }
};

int main() {
    // map: sorted by key
    std::map<std::string, int> stock{{"apple", 3}, {"pear", 5}};
    stock["kiwi"] = 7;                              // inserts or overwrites
    stock.insert_or_assign("apple", 10);
    stock.try_emplace("fig", 1);                    // inserts only if the key is absent
    for (const auto& [name, quantity] : stock) std::cout << name << '=' << quantity << ' ';
    std::cout << '\n';

    if (stock.contains("pear")) std::cout << "pear: " << stock.at("pear") << '\n';   // C++20
    if (auto it = stock.find("grape"); it == stock.end()) std::cout << "no grapes\n";
    // Note: stock["grape"] would INSERT a default value. Use find/contains/at to look up.

    // unordered_map: hash table
    std::unordered_map<std::string, int> frequency;
    for (std::string word : {"a", "b", "a", "c", "a"}) ++frequency[word];
    std::cout << "'a' appears " << frequency["a"] << " times\n";

    std::unordered_set<Point, PointHash> visited{{0, 0}, {1, 2}};
    std::cout << visited.contains({1, 2}) << visited.contains({5, 5}) << '\n';       // 10

    // set: sorted, unique
    std::set<int> unique{5, 1, 5, 3, 1};
    for (int x : unique) std::cout << x << ' ';     // 1 3 5
    auto [pos, inserted] = unique.insert(3);
    std::cout << "| inserted 3 again? " << inserted << '\n';

    // adaptors
    std::stack<int> st;
    st.push(1); st.push(2);
    std::queue<int> q;
    q.push(1); q.push(2);
    std::priority_queue<int> max_heap;
    std::priority_queue<int, std::vector<int>, std::greater<>> min_heap;
    for (int x : {3, 9, 4}) { max_heap.push(x); min_heap.push(x); }
    std::cout << st.top() << ' ' << q.front() << ' ' << max_heap.top() << ' ' << min_heap.top() << '\n';
}
```

### Iterator invalidation

Modifying a container can invalidate iterators, pointers and references into it. Using an invalidated one is undefined behavior.

| Container | Insertion | Erasure |
|-----------|-----------|---------|
| `vector`, `string` | All invalidated if reallocation happens; otherwise those at or after the insertion point | Those at or after the erased element |
| `deque` | All iterators (references survive insertion at the ends) | All, unless erasing at an end |
| `list`, `map`, `set` | None | Only the erased element |
| `unordered_*` | All iterators if a rehash happens (references survive) | Only the erased element |

```cpp
// Wrong: push_back may reallocate while the loop holds iterators
for (int x : v) if (x < 0) v.push_back(-x);

// Erasing while iterating: use the iterator returned by erase
for (auto it = m.begin(); it != m.end(); ) {
    if (it->second == 0) it = m.erase(it);
    else ++it;
}
// ...or simply: std::erase_if(m, [](const auto& kv) { return kv.second == 0; });
```

### Newer containers

```cpp
// C++23: flat_map stores keys and values in sorted vectors
std::flat_map<std::string, int> scores{{"ada", 3}, {"bob", 1}};
scores["cy"] = 2;

// C++23: mdspan views a flat buffer as a multi-dimensional array
std::vector<double> storage(3 * 4);
std::mdspan matrix{storage.data(), 3, 4};
matrix[1, 2] = 5.0;                             // multi-dimensional subscript (C++23)

// C++26: fixed capacity, elements stored inside the object, never allocates
std::inplace_vector<int, 8> small{1, 2, 3};
```

---

## 25. Iterators and Algorithms

An **iterator** is a generalized pointer into a sequence. Algorithms operate on iterator pairs `[first, last)` (or, since C++20, directly on ranges), which decouples them from containers.

| Category | Capabilities | Examples |
|----------|--------------|----------|
| Input / Output | Single pass, read / write | Stream iterators |
| Forward | Multi-pass, `++` | `forward_list`, `unordered_map` |
| Bidirectional | `++`, `--` | `list`, `map`, `set` |
| Random access | `+ n`, `- n`, `[]`, `<` | `deque` |
| Contiguous *(C++20)* | Elements adjacent in memory | `vector`, `array`, `string`, `span` |

```cpp
#include <algorithm>
#include <iostream>
#include <iterator>
#include <numeric>
#include <string>
#include <vector>

struct Person {
    std::string name;
    int age;
};

int main() {
    std::vector<int> v{5, 3, 8, 1, 9, 2, 8};

    std::sort(v.begin(), v.end());                                    // 1 2 3 5 8 8 9
    v.erase(std::unique(v.begin(), v.end()), v.end());                // 1 2 3 5 8 9
    std::cout << std::binary_search(v.begin(), v.end(), 5) << '\n';   // 1 (requires sorted input)

    auto lower = std::lower_bound(v.begin(), v.end(), 4);             // first element >= 4
    std::cout << *lower << " at index " << std::distance(v.begin(), lower) << '\n';

    auto found = std::find_if(v.begin(), v.end(), [](int x) { return x > 4; });
    if (found != v.end()) std::cout << "first > 4: " << *found << '\n';

    std::cout << std::accumulate(v.begin(), v.end(), 0) << ' '        // 28
              << std::all_of(v.begin(), v.end(), [](int x) { return x > 0; }) << ' '
              << std::count(v.begin(), v.end(), 8) << '\n';

    std::vector<int> squares;
    std::transform(v.begin(), v.end(), std::back_inserter(squares), [](int x) { return x * x; });
    std::cout << squares.back() << '\n';                              // 81

    std::vector<int> ids(5);
    std::iota(ids.begin(), ids.end(), 10);                            // 10 11 12 13 14
    std::reverse(ids.begin(), ids.end());                             // 14 13 12 11 10
    std::rotate(ids.begin(), ids.begin() + 1, ids.end());             // 13 12 11 10 14
    std::copy(ids.begin(), ids.end(), std::ostream_iterator<int>{std::cout, " "});
    std::cout << '\n';

    auto [smallest, largest] = std::minmax_element(v.begin(), v.end());
    std::cout << *smallest << ' ' << *largest << '\n';

    auto middle = std::partition(v.begin(), v.end(), [](int x) { return x % 2 == 0; });
    std::cout << "evens: " << std::distance(v.begin(), middle) << '\n';

    // C++20 range algorithms: pass the container itself; projections pick the field to compare
    std::vector<Person> people{{"Ada", 36}, {"Linus", 28}, {"Grace", 45}};
    std::ranges::sort(people, {}, &Person::age);                      // sort by age
    for (const auto& p : people) std::cout << p.name << ' ';
    auto oldest = std::ranges::max_element(people, {}, &Person::age);
    std::cout << "| oldest: " << oldest->name << " | over 30: "
              << std::ranges::count_if(people, [](int age) { return age > 30; }, &Person::age) << '\n';
}
```

### Algorithm map

| Goal | Algorithms (`<algorithm>`, `<numeric>`) |
|------|------------------------------------------|
| Search | `find`, `find_if`, `count`, `count_if`, `search`, `adjacent_find`, `mismatch`, `equal` |
| Test | `all_of`, `any_of`, `none_of`, `contains` *(C++23)* |
| Sorted ranges | `sort`, `stable_sort`, `partial_sort`, `nth_element`, `binary_search`, `lower_bound`, `upper_bound`, `equal_range`, `merge`, `is_sorted` |
| Transform | `transform`, `for_each`, `copy`, `copy_if`, `move`, `fill`, `generate`, `replace`, `replace_if`, `swap_ranges` |
| Reorder | `reverse`, `rotate`, `shuffle`, `partition`, `stable_partition`, `next_permutation` |
| Remove | `remove`, `remove_if`, `unique` (then `erase`), or `std::erase` / `std::erase_if` *(C++20)* |
| Min / max | `min`, `max`, `minmax`, `min_element`, `max_element`, `clamp` |
| Numeric | `accumulate`, `reduce`, `inner_product`, `transform_reduce`, `partial_sum`, `iota`, `gcd`, `lcm`, `midpoint` |
| Sets (sorted input) | `set_union`, `set_intersection`, `set_difference`, `includes` |
| Heap | `make_heap`, `push_heap`, `pop_heap` |
| Fold *(C++23)* | `ranges::fold_left`, `ranges::fold_right` |

Reach for a named algorithm before writing a raw loop: it states intent, is already tested, and can often be parallelized (chapter 34). To make your own types work with these algorithms and with range-based `for`, see chapter 48.

---

## 26. Ranges and Views

Ranges *(C++20)* let algorithms take whole containers, and **views** let you compose lazy pipelines with `|`. A view does no work and allocates nothing until you iterate it.

```cpp
#include <iostream>
#include <map>
#include <ranges>
#include <string>
#include <string_view>
#include <vector>

int main() {
    namespace rv = std::views;
    std::vector<int> nums{1, 2, 3, 4, 5, 6, 7, 8, 9, 10};

    // Lazy pipeline: nothing happens until the loop pulls values through it
    auto pipeline = nums | rv::filter([](int n) { return n % 2 == 0; })
                         | rv::transform([](int n) { return n * n; })
                         | rv::take(3);
    for (int x : pipeline) std::cout << x << ' ';                     // 4 16 36
    std::cout << '\n';

    // Infinite ranges are fine because evaluation is lazy
    for (int x : rv::iota(1) | rv::transform([](int n) { return n * n; }) | rv::take(5))
        std::cout << x << ' ';                                        // 1 4 9 16 25
    std::cout << '\n';

    for (int x : nums | rv::reverse | rv::drop(7)) std::cout << x << ' ';   // 3 2 1
    std::cout << '\n';

    // Splitting a string
    std::string csv = "red,green,blue";
    for (auto part : csv | rv::split(','))
        std::cout << '[' << std::string_view{part.begin(), part.end()} << "] ";
    std::cout << '\n';

    // Keys and values of a map
    std::map<std::string, int> ages{{"Ada", 36}, {"Linus", 28}};
    for (const auto& name : ages | rv::keys) std::cout << name << ' ';
    for (int age : ages | rv::values) std::cout << age << ' ';
    std::cout << '\n';

    // C++23 views
    std::vector<std::string> names{"Ada", "Linus", "Grace"};
    for (auto [index, name] : rv::enumerate(names)) std::cout << index << '=' << name << ' ';
    std::cout << '\n';
    for (auto [name, n] : rv::zip(names, nums)) std::cout << name << ':' << n << ' ';
    std::cout << '\n';
    for (auto chunk : nums | rv::chunk(4)) {
        for (int x : chunk) std::cout << x << ' ';
        std::cout << "| ";
    }
    std::cout << '\n';
    for (auto window : nums | rv::slide(2) | rv::take(3))
        std::cout << '(' << window[0] << ',' << window[1] << ") ";
    std::cout << '\n';

    // C++23: materialize a pipeline into a container
    auto evens = nums | rv::filter([](int n) { return n % 2 == 0; }) | std::ranges::to<std::vector>();
    std::cout << evens.size() << " even numbers\n";
}
```

### Common views

| View | Effect |
|------|--------|
| `filter(pred)` | Keep elements satisfying `pred` |
| `transform(f)` | Apply `f` to each element |
| `take(n)`, `drop(n)`, `take_while(p)`, `drop_while(p)` | Slice the range |
| `reverse` | Reverse order |
| `iota(a)`, `iota(a, b)` | Generate `a, a+1, …` |
| `keys`, `values`, `elements<N>` | Project tuple-like elements |
| `split(delim)`, `join` | Split into sub-ranges / flatten |
| `common`, `all`, `counted` | Adaptation helpers |
| `zip`, `enumerate`, `chunk`, `slide`, `stride`, `adjacent<N>`, `join_with`, `cartesian_product`, `chunk_by`, `as_rvalue`, `repeat` | *(C++23)* |
| `concat` | *(C++26)* |

### Pitfalls

- A view refers to its underlying range. Do not let it outlive the container.
- Range algorithms on a temporary container return `std::ranges::dangling` instead of an iterator, turning a lifetime bug into a compile error.
- `filter` caches `begin()`, so a filter view cannot be iterated through a `const` reference. Take views by value or by forwarding reference.
- Do not modify elements through a `filter` view in a way that changes whether they satisfy the predicate.

---

## 27. Vocabulary Types

These types express common ideas directly in function signatures.

| Type | Header | Models |
|------|--------|--------|
| `std::pair<A, B>`, `std::tuple<Ts...>` | `<utility>`, `<tuple>` | A fixed group of values |
| `std::optional<T>` *(C++17)* | `<optional>` | A value that may be absent |
| `std::variant<Ts...>` *(C++17)* | `<variant>` | Exactly one of several types (a type-safe union) |
| `std::any` *(C++17)* | `<any>` | A value of any copyable type |
| `std::expected<T, E>` *(C++23)* | `<expected>` | A value or an error |
| `std::string_view`, `std::span<T>` | `<string_view>`, `<span>` | Non-owning views |
| `std::function<Sig>` | `<functional>` | Any callable with a given signature |
| `std::reference_wrapper<T>` | `<functional>` | A rebindable, copyable reference (`std::ref`) |

```cpp
#include <any>
#include <expected>
#include <iostream>
#include <optional>
#include <string>
#include <tuple>
#include <utility>
#include <variant>
#include <vector>

std::tuple<std::string, int, double> record() { return {"Ada", 36, 1.68}; }

std::optional<int> parse_int(const std::string& s) {
    try { return std::stoi(s); }
    catch (...) { return std::nullopt; }
}

enum class MathError { divide_by_zero };

std::expected<double, MathError> safe_div(double a, double b) {
    if (b == 0) return std::unexpected{MathError::divide_by_zero};
    return a / b;
}

// The "overloaded" helper: build one visitor from several lambdas
template <typename... Ts>
struct overloaded : Ts... { using Ts::operator()...; };

int main() {
    // tuple, pair and structured bindings
    auto [name, age, height] = record();
    std::pair<int, std::string> p{1, "one"};
    std::cout << name << ' ' << age << ' ' << height << ' ' << p.second << ' '
              << std::get<1>(record()) << '\n';

    // optional
    if (auto n = parse_int("42")) std::cout << *n << '\n';
    std::cout << parse_int("oops").value_or(-1) << '\n';
    auto doubled = parse_int("21").transform([](int x) { return x * 2; });   // monadic (C++23)
    std::cout << doubled.value() << '\n';

    // variant + visit
    using Value = std::variant<int, double, std::string>;
    std::vector<Value> values{42, 3.14, std::string{"text"}};
    for (const auto& v : values) {
        std::visit(overloaded{
            [](int i)                { std::cout << "int " << i << '\n'; },
            [](double d)             { std::cout << "double " << d << '\n'; },
            [](const std::string& s) { std::cout << "string " << s << '\n'; },
        }, v);
    }
    std::cout << std::holds_alternative<int>(values[0]) << ' ' << std::get<double>(values[1]) << '\n';
    if (const auto* s = std::get_if<std::string>(&values[2])) std::cout << *s << '\n';

    // expected
    if (auto r = safe_div(10, 4)) std::cout << *r << '\n';
    auto bad = safe_div(1, 0);
    if (!bad && bad.error() == MathError::divide_by_zero) std::cout << "division by zero\n";
    auto chained = safe_div(100, 5)
                       .and_then([](double x) { return safe_div(x, 2); })
                       .transform([](double x) { return x + 1; });
    std::cout << chained.value_or(0.0) << '\n';                              // 11

    // any
    std::any a = 42;
    a = std::string{"now a string"};
    std::cout << std::any_cast<std::string>(a) << '\n';
}
```

**When to use which**

- "Might not have a result, and the reason is obvious" → `optional`.
- "Might fail, and the caller needs to know why" → `expected` (or an exception, chapter 32).
- "One of a closed set of types" → `variant`. "One of an open set of types sharing an interface" → virtual functions or type erasure.
- `any` is rarely the right tool; prefer `variant` when the set of types is known.

---

## 28. Input, Output and Formatting

### Streams

```cpp
#include <format>
#include <iomanip>
#include <iostream>
#include <sstream>
#include <string>

struct Point { double x, y; };

// Stream output for a user-defined type
std::ostream& operator<<(std::ostream& os, const Point& p) { return os << '(' << p.x << ", " << p.y << ')'; }

// std::format support for a user-defined type (C++20)
template <>
struct std::formatter<Point> : std::formatter<std::string> {
    auto format(const Point& p, std::format_context& ctx) const {
        return std::formatter<std::string>::format(std::format("({:.1f}, {:.1f})", p.x, p.y), ctx);
    }
};

int main() {
    // Manipulators
    std::cout << std::fixed << std::setprecision(2) << 3.14159 << '\n';         // 3.14
    std::cout << std::setw(8) << std::setfill('.') << 42 << '\n';               // ......42
    std::cout << std::hex << std::showbase << 255 << std::dec << '\n';          // 0xff
    std::cout << std::boolalpha << true << ' ' << Point{1, 2} << '\n';
    std::cerr << "errors and diagnostics go to std::cerr\n";

    // Parsing from a string stream
    std::istringstream in{"42 3.5 hello\nsecond line"};
    int i{};
    double d{};
    std::string word, line;
    in >> i >> d >> word;               // whitespace-separated extraction
    in.ignore();                        // skip the newline left behind by >>
    std::getline(in, line);
    std::cout << i << '|' << d << '|' << word << '|' << line << '\n';

    // Building a string with a stream
    std::ostringstream out;
    out << "x=" << 10 << ", y=" << 20;
    std::cout << out.str() << '\n';

    // std::format (C++20): type-safe, Python-like format strings checked at compile time
    std::cout << std::format("{} is {} years old\n", "Ada", 36);
    std::cout << std::format("{:>8}|{:<8}|{:^8}|\n", "right", "left", "mid");   // alignment and width
    std::cout << std::format("{:08.3f} {:#x} {:b} {:+d}\n", 3.14159, 255, 5, 7);
    std::cout << std::format("{1} before {0}\n", "a", "b");                     // positional arguments
    std::cout << std::format("point: {}\n", Point{1.0, 2.5});
}
```

### `std::print` *(C++23)*

```cpp
#include <print>

int main() {
    std::println("Hello, {}!", "world");                 // formats and writes, adds a newline
    std::print("{:>6.2f}|{:<5}|\n", 3.14159, 42);
    std::println("{:>10}|{:<10}|", "right", "left");
    std::println(stderr, "error code {}", 404);
}
```

C++23 also makes ranges and tuples formattable — `std::println("{}", std::vector{1, 2, 3})` prints `[1, 2, 3]` — but this needs a recent standard library (GCC 14's does not have it yet).

### Format specification cheat sheet

`{[index]:[[fill]align][sign][#][0][width][.precision][type]}`

| Spec | Meaning | Example | Output |
|------|---------|---------|--------|
| `<` `>` `^` | Left, right, centre | `{:*^9}` with `"hi"` | `***hi****` |
| `+` | Always show sign | `{:+}` with `5` | `+5` |
| `#` | Alternate form | `{:#x}` with `255` | `0xff` |
| `0` + width | Zero padding | `{:05}` with `42` | `00042` |
| `.N` | Precision | `{:.2f}` with `3.14159` | `3.14` |
| `d x X o b` | Integer bases | `{:b}` with `5` | `101` |
| `f e g` | Floating formats | `{:e}` with `1234.5` | `1.234500e+03` |

### Reading input robustly

```cpp
int value;
while (!(std::cin >> value)) {            // extraction failed
    std::cin.clear();                     // clear the error state
    std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');   // discard the bad line
    std::cout << "Please enter a number: ";
}
```

Mixing `>>` and `std::getline` is a classic trap: `>>` leaves the newline in the buffer, so the next `getline` returns an empty line. Call `std::cin.ignore(...)` in between, or read everything with `getline` and parse each line.

---

## 29. Files and the Filesystem

```cpp
#include <filesystem>
#include <fstream>
#include <iostream>
#include <string>
#include <vector>

namespace fs = std::filesystem;

int main() {
    fs::path dir = fs::temp_directory_path() / "cpp_guide_demo";
    fs::create_directories(dir);
    fs::path file = dir / "notes.txt";

    // Writing text (the file is closed when `out` goes out of scope)
    {
        std::ofstream out{file};
        if (!out) {
            std::cerr << "cannot open " << file << '\n';
            return 1;
        }
        out << "first line\nsecond line\n";
    }
    {
        std::ofstream append{file, std::ios::app};
        append << "third line\n";
    }

    // Reading line by line
    std::ifstream in{file};
    std::string line;
    for (int n = 1; std::getline(in, line); ++n) std::cout << n << ": " << line << '\n';

    // Binary I/O
    std::vector<int> data{1, 2, 3, 4};
    fs::path bin = dir / "data.bin";
    {
        std::ofstream out{bin, std::ios::binary};
        out.write(reinterpret_cast<const char*>(data.data()),
                  static_cast<std::streamsize>(data.size() * sizeof(int)));
    }
    std::vector<int> loaded(data.size());
    std::ifstream{bin, std::ios::binary}.read(reinterpret_cast<char*>(loaded.data()),
                                              static_cast<std::streamsize>(loaded.size() * sizeof(int)));
    std::cout << "loaded " << loaded[3] << ", file size " << fs::file_size(bin) << " bytes\n";

    // Filesystem queries (C++17)
    for (const auto& entry : fs::directory_iterator{dir})
        std::cout << entry.path().filename().string()
                  << (entry.is_regular_file() ? " [file]" : " [dir]") << '\n';
    std::cout << file.extension().string() << ' ' << file.stem().string() << ' '
              << std::boolalpha << fs::exists(file) << '\n';

    fs::remove_all(dir);                    // clean up
}
```

| Task | Tool |
|------|------|
| Read / write text | `std::ifstream`, `std::ofstream`, `std::fstream` |
| Read a whole file into a string | `std::string s{std::istreambuf_iterator<char>{in}, {}};` |
| Open modes | `std::ios::in`, `out`, `app`, `trunc`, `binary`, `ate` |
| Paths | `fs::path` with `/`, `.parent_path()`, `.filename()`, `.stem()`, `.extension()` |
| Queries | `fs::exists`, `is_regular_file`, `is_directory`, `file_size`, `last_write_time` |
| Operations | `fs::create_directories`, `copy`, `rename`, `remove`, `remove_all` |
| Traversal | `fs::directory_iterator`, `fs::recursive_directory_iterator` |

Filesystem functions throw `fs::filesystem_error` on failure; each also has an overload taking a `std::error_code&` that does not throw.

---

## 30. Time with chrono

`<chrono>` is a type-safe time library: durations carry their units, so mixing seconds and milliseconds cannot silently go wrong.

```cpp
#include <chrono>
#include <iostream>
#include <thread>

int main() {
    using namespace std::chrono;
    using namespace std::chrono_literals;

    // Measuring elapsed time: always use steady_clock
    auto start = steady_clock::now();
    std::this_thread::sleep_for(20ms);
    auto elapsed = steady_clock::now() - start;
    std::cout << "slept about " << duration_cast<milliseconds>(elapsed).count() << " ms\n";

    // Duration arithmetic with implicit, lossless unit conversion
    seconds total = 2h + 30min;
    std::cout << total.count() << " s\n";                          // 9000
    // milliseconds -> seconds would lose precision, so it needs an explicit duration_cast
    std::cout << duration_cast<seconds>(2500ms).count() << " s, "
              << duration<double>{2500ms}.count() << " s\n";       // 2 s, 2.5 s

    // Calendar types (C++20)
    year_month_day date = 2026y / December / 8;
    std::cout << date << " is a " << weekday{sys_days{date}} << '\n';
    year_month_day later{sys_days{date} + days{30}};
    std::cout << "30 days later: " << later << '\n';
    std::cout << "valid date? " << std::boolalpha << (2026y / February / 30).ok() << '\n';

    // Wall-clock time
    auto now = system_clock::now();
    std::cout << "seconds since epoch: "
              << duration_cast<seconds>(now.time_since_epoch()).count() << '\n';
}
```

| Clock | Use for |
|-------|---------|
| `steady_clock` | Measuring intervals; never jumps backwards |
| `system_clock` | Wall-clock time; convertible to calendar dates |
| `high_resolution_clock` | An alias for one of the above; avoid |

C++20 also added time zones (`std::chrono::zoned_time{"Europe/Rome", now}`) and `std::format` support for all chrono types (`std::format("{:%Y-%m-%d %H:%M}", now)`).

---

## 31. Random Numbers

Do not use `rand()`. `<random>` separates **engines** (sources of random bits) from **distributions** (shapes).

```cpp
#include <algorithm>
#include <iostream>
#include <iterator>
#include <random>
#include <vector>

int main() {
    std::random_device device;                  // non-deterministic seed source
    std::mt19937 engine{device()};              // Mersenne Twister; use a fixed seed for reproducibility

    std::uniform_int_distribution<int> die{1, 6};                 // inclusive on both ends
    std::uniform_real_distribution<double> unit{0.0, 1.0};        // [0, 1)
    std::normal_distribution<double> height{170.0, 10.0};         // mean, standard deviation
    std::bernoulli_distribution coin{0.5};

    std::cout << "die rolls: ";
    for (int i = 0; i < 5; ++i) std::cout << die(engine) << ' ';
    std::cout << "\nunit: " << unit(engine) << "  height: " << height(engine)
              << "  coin: " << coin(engine) << '\n';

    std::vector<int> deck{1, 2, 3, 4, 5, 6, 7, 8};
    std::shuffle(deck.begin(), deck.end(), engine);
    std::vector<int> hand;
    std::sample(deck.begin(), deck.end(), std::back_inserter(hand), 3, engine);   // 3 without replacement
    std::cout << "hand size: " << hand.size() << '\n';

    std::mt19937 reproducible{42};              // same seed -> same sequence, on every run
    std::cout << "seeded: " << die(reproducible) << '\n';
}
```

Notes: never use `%` to reduce a random number into a range (it introduces bias) — use a distribution. Create one engine and reuse it; engines are not thread-safe, so give each thread its own. `<random>` is not suitable for cryptography.

---

# Part VI — Error Handling

## 32. Exceptions and Error Handling Strategies

### Exceptions

`throw` raises an exception; the runtime **unwinds the stack**, destroying every local object on the way, until it finds a matching `catch`. Because destructors run during unwinding, RAII code is automatically leak-free.

```cpp
#include <exception>
#include <iostream>
#include <stdexcept>
#include <string>
#include <vector>

// A custom exception: derive from a standard exception type
class ConfigError : public std::runtime_error {
public:
    ConfigError(const std::string& key, int line)
        : std::runtime_error{"bad config key '" + key + "' at line " + std::to_string(line)},
          line_{line} {}
    int line() const noexcept { return line_; }
private:
    int line_;
};

struct Resource {
    Resource()  { std::cout << "  acquire\n"; }
    ~Resource() { std::cout << "  release\n"; }
};

void load(bool fail) {
    Resource r;                                      // released even if we throw below
    if (fail) throw ConfigError{"timeout", 12};
    std::cout << "  loaded\n";
}

int main() {
    try {
        load(false);
        load(true);
        std::cout << "never printed\n";
    } catch (const ConfigError& e) {                 // most specific handler first; catch by const reference
        std::cout << "config error: " << e.what() << " (line " << e.line() << ")\n";
    } catch (const std::exception& e) {              // any standard exception
        std::cout << "other error: " << e.what() << '\n';
    } catch (...) {                                  // anything else
        std::cout << "unknown error\n";
    }

    try {
        std::vector<int> v(3);
        v.at(10) = 1;                                // at() checks bounds and throws
    } catch (const std::out_of_range& e) {
        std::cout << "out_of_range: " << e.what() << '\n';
    }

    // Adding context while propagating: nested exceptions
    try {
        try {
            throw std::runtime_error{"disk read failed"};
        } catch (...) {
            std::throw_with_nested(std::logic_error{"could not load user profile"});
        }
    } catch (const std::exception& e) {
        std::cout << e.what() << '\n';
        try {
            std::rethrow_if_nested(e);
        } catch (const std::exception& inner) {
            std::cout << "  caused by: " << inner.what() << '\n';
        }
    }
}
```

### Standard exception hierarchy

```text
std::exception
├── std::logic_error            (bugs: violated preconditions)
│   ├── std::invalid_argument
│   ├── std::out_of_range
│   ├── std::length_error
│   └── std::domain_error
├── std::runtime_error          (failures outside the program's control)
│   ├── std::range_error, std::overflow_error, std::underflow_error
│   └── std::system_error       (carries a std::error_code)
│       └── std::filesystem::filesystem_error
├── std::bad_alloc              (out of memory)
├── std::bad_cast, std::bad_typeid
├── std::bad_optional_access, std::bad_variant_access, std::bad_expected_access<E>
└── std::bad_function_call
```

### Exception safety guarantees

| Guarantee | Promise | Typical technique |
|-----------|---------|-------------------|
| **No-throw** | Never throws | Destructors, `swap`, move operations; mark `noexcept` |
| **Strong** | If it throws, state is unchanged (commit or rollback) | Do the work on a copy, then `swap` |
| **Basic** | If it throws, invariants hold and nothing leaks, but state may have changed | RAII everywhere |
| None | Anything may happen | Never acceptable |

### `noexcept`

```cpp
void swap(Buffer& a, Buffer& b) noexcept;          // promise: never throws
template <typename T>
void relocate(T& a, T& b) noexcept(std::is_nothrow_move_constructible_v<T>);   // conditional
static_assert(noexcept(swap(x, y)));               // noexcept operator: query at compile time
```

If a `noexcept` function does throw, `std::terminate` is called. Destructors are implicitly `noexcept`. Mark move operations and `swap` `noexcept` so containers can use them.

### Choosing a strategy

| Mechanism | Best for | Notes |
|-----------|----------|-------|
| Exceptions | Errors that are rare and cannot be handled locally; constructor failures | Zero cost on the success path, expensive when thrown |
| `std::expected<T, E>` *(C++23)* | Expected, recoverable failures (parsing, I/O, validation) | Error is part of the signature; cannot be ignored silently |
| `std::optional<T>` | "No result" where the reason is obvious | No error information |
| `std::error_code` | System and library boundaries, no-exception builds | Used by `<filesystem>`, `<system_error>` |
| `assert` / contracts *(C++26)* | Programming bugs (violated preconditions) | Not for runtime conditions such as bad user input |
| `std::terminate` / `std::abort` | Unrecoverable corruption | Last resort |

**Guidelines**

- Throw by value, catch by `const` reference.
- Never throw from destructors.
- Throw exceptions derived from `std::exception`.
- Use exceptions for *exceptional* conditions, not for normal control flow.
- A constructor that cannot establish its invariant should throw; then no half-built object exists.
- Use `throw;` (no operand) to re-throw the current exception without slicing it.
- Distinguish **bugs** (assert, contract) from **runtime errors** (exception, `expected`).

```cpp
#include <cassert>

double sqrt_positive(double x) {
    assert(x >= 0 && "sqrt_positive requires a non-negative argument");   // removed when NDEBUG is defined
    return std::sqrt(x);
}
```

---

# Part VII — Concurrency

## 33. Threads, Locks and Atomics

A **data race** — two threads accessing the same memory without synchronization, at least one of them writing — is undefined behavior. Everything in this chapter exists to prevent it.

### Threads, mutexes and atomics

```cpp
#include <atomic>
#include <iostream>
#include <mutex>
#include <thread>
#include <vector>

int main() {
    long long guarded = 0;
    std::mutex mutex;
    std::atomic<long long> atomic_counter{0};

    {
        std::vector<std::jthread> workers;                 // jthread (C++20) joins in its destructor
        for (int t = 0; t < 4; ++t) {
            workers.emplace_back([&] {
                for (int i = 0; i < 100'000; ++i) {
                    {
                        std::lock_guard lock{mutex};       // RAII lock: unlocked at the end of the block
                        ++guarded;
                    }
                    atomic_counter.fetch_add(1, std::memory_order_relaxed);   // lock-free increment
                }
            });
        }
    }   // all threads are joined here

    std::cout << guarded << ' ' << atomic_counter << '\n';                    // 400000 400000
    std::cout << "hardware threads: " << std::thread::hardware_concurrency() << '\n';
}
```

With `std::thread` (C++11) you must call `join()` or `detach()` before the object is destroyed, otherwise the program terminates. Prefer `std::jthread`.

### Lock types

| Type | Purpose |
|------|---------|
| `std::lock_guard<M>` | Simplest scoped lock |
| `std::scoped_lock<Ms...>` *(C++17)* | Locks several mutexes at once without deadlock |
| `std::unique_lock<M>` | Movable; can unlock and relock; required by condition variables |
| `std::shared_lock<M>` | Shared (reader) lock on a `std::shared_mutex` |

```cpp
// Deadlock: thread 1 locks a then b, thread 2 locks b then a.
// Fix: lock both atomically, or always lock in the same order.
void transfer(Account& from, Account& to, double amount) {
    std::scoped_lock lock{from.mutex, to.mutex};
    from.balance -= amount;
    to.balance += amount;
}

// Readers-writer lock
class Cache {
public:
    std::optional<std::string> find(const std::string& key) const {
        std::shared_lock lock{mutex_};               // many readers at once
        auto it = map_.find(key);
        return it == map_.end() ? std::nullopt : std::optional{it->second};
    }
    void insert(const std::string& key, std::string value) {
        std::unique_lock lock{mutex_};               // one writer, exclusively
        map_[key] = std::move(value);
    }
private:
    mutable std::shared_mutex mutex_;
    std::unordered_map<std::string, std::string> map_;
};
```

### Condition variables: a thread-safe queue

```cpp
#include <condition_variable>
#include <iostream>
#include <mutex>
#include <optional>
#include <queue>
#include <thread>
#include <utility>

template <typename T>
class ConcurrentQueue {
public:
    void push(T value) {
        {
            std::lock_guard lock{mutex_};
            queue_.push(std::move(value));
        }
        ready_.notify_one();                         // notify after releasing the lock
    }

    // Blocks until an item is available. Returns nullopt once the queue is closed and drained.
    std::optional<T> pop() {
        std::unique_lock lock{mutex_};
        ready_.wait(lock, [this] { return !queue_.empty() || closed_; });   // the predicate handles spurious wake-ups
        if (queue_.empty()) return std::nullopt;
        T value = std::move(queue_.front());
        queue_.pop();
        return value;
    }

    void close() {
        {
            std::lock_guard lock{mutex_};
            closed_ = true;
        }
        ready_.notify_all();
    }

private:
    std::mutex mutex_;
    std::condition_variable ready_;
    std::queue<T> queue_;
    bool closed_ = false;
};

int main() {
    ConcurrentQueue<int> queue;
    long long sum = 0;

    std::jthread consumer{[&] {
        while (auto item = queue.pop()) sum += *item;
    }};
    std::jthread producer{[&] {
        for (int i = 1; i <= 1000; ++i) queue.push(i);
        queue.close();
    }};

    producer.join();
    consumer.join();
    std::cout << "sum = " << sum << '\n';            // 500500
}
```

### Cooperative cancellation with `std::stop_token` *(C++20)*

```cpp
#include <chrono>
#include <iostream>
#include <stop_token>
#include <thread>

int main() {
    using namespace std::chrono_literals;

    std::jthread worker{[](std::stop_token stop) {
        int ticks = 0;
        while (!stop.stop_requested()) {
            ++ticks;
            std::this_thread::sleep_for(1ms);
        }
        std::cout << "worker stopped after " << (ticks > 0 ? "some" : "no") << " ticks\n";
    }};

    std::this_thread::sleep_for(20ms);
    worker.request_stop();           // also done automatically by the jthread destructor
}
```

### Other building blocks

| Tool | Purpose |
|------|---------|
| `std::atomic<T>` | Lock-free reads/writes of small trivially copyable values; `load`, `store`, `fetch_add`, `compare_exchange_weak/strong` |
| `std::atomic_flag`, `atomic::wait` / `notify_one` *(C++20)* | Low-level signalling |
| `std::call_once` + `std::once_flag` | One-time initialization (function-local `static` is simpler) |
| `thread_local` | One instance of a variable per thread |
| `std::latch`, `std::barrier` *(C++20)* | Wait until N events have happened / synchronize phases |
| `std::counting_semaphore`, `std::binary_semaphore` *(C++20)* | Limit concurrent access to N |
| `std::shared_mutex` | Many readers or one writer |
| `<hazard_pointer>`, `<rcu>` *(C++26)* | Safe memory reclamation for lock-free structures |

### Memory ordering in one paragraph

Atomic operations take a `std::memory_order`. The default, `seq_cst`, gives a single global order of all atomic operations and is always correct. `relaxed` guarantees only atomicity (fine for statistics counters). `acquire`/`release` synchronize a specific writer with a specific reader. Use the default unless profiling proves it matters *and* you can demonstrate correctness.

### Rules for staying sane

- Share as little mutable state as possible. Prefer passing messages or returning values.
- Protect every access to shared mutable data, reads included.
- Keep critical sections short; never call unknown code (callbacks) while holding a lock.
- Acquire multiple locks with `std::scoped_lock`.
- Always wait on condition variables with a predicate.
- Test with ThreadSanitizer (`-fsanitize=thread`).

---

## 34. Tasks, Futures and Parallel Algorithms

Higher-level tools let you think in terms of *tasks and results* instead of threads and locks.

```cpp
#include <functional>
#include <future>
#include <iostream>
#include <numeric>
#include <stdexcept>
#include <string>
#include <thread>
#include <vector>

long long sum_range(const std::vector<int>& v, std::size_t begin, std::size_t end) {
    return std::accumulate(v.begin() + static_cast<std::ptrdiff_t>(begin),
                           v.begin() + static_cast<std::ptrdiff_t>(end), 0LL);
}

int main() {
    std::vector<int> data(1'000'000, 1);
    std::size_t middle = data.size() / 2;

    // std::async runs a task and returns a future for its result
    std::future<long long> left =
        std::async(std::launch::async, sum_range, std::cref(data), std::size_t{0}, middle);
    long long right = sum_range(data, middle, data.size());
    std::cout << left.get() + right << '\n';                     // get() blocks until the result is ready

    // promise / future: a one-shot channel between threads
    std::promise<std::string> promise;
    std::future<std::string> future = promise.get_future();
    std::jthread producer{[&promise] { promise.set_value("value from another thread"); }};
    std::cout << future.get() << '\n';

    // Exceptions thrown in a task are re-thrown by get()
    auto failing = std::async(std::launch::async, []() -> int { throw std::runtime_error{"task failed"}; });
    try {
        (void)failing.get();
    } catch (const std::exception& e) {
        std::cout << "caught: " << e.what() << '\n';
    }

    // packaged_task: wrap a callable so its result is delivered through a future
    std::packaged_task<int(int, int)> task{[](int a, int b) { return a + b; }};
    std::future<int> result = task.get_future();
    task(2, 3);                                                  // could be run on any thread
    std::cout << result.get() << '\n';
}
```

Always pass `std::launch::async` explicitly; the default policy may defer execution until `get()`.

### A small thread pool

```cpp
#include <condition_variable>
#include <functional>
#include <future>
#include <iostream>
#include <memory>
#include <mutex>
#include <queue>
#include <stop_token>
#include <thread>
#include <type_traits>
#include <vector>

class ThreadPool {
public:
    explicit ThreadPool(std::size_t thread_count) {
        for (std::size_t i = 0; i < thread_count; ++i)
            workers_.emplace_back([this](std::stop_token stop) { run(stop); });
    }

    // Submit any callable; get a future for its result
    template <typename F>
    auto submit(F&& f) -> std::future<std::invoke_result_t<F>> {
        using Result = std::invoke_result_t<F>;
        auto task = std::make_shared<std::packaged_task<Result()>>(std::forward<F>(f));
        std::future<Result> result = task->get_future();
        {
            std::lock_guard lock{mutex_};
            jobs_.emplace([task] { (*task)(); });
        }
        ready_.notify_one();
        return result;
    }

private:
    void run(std::stop_token stop) {
        while (true) {
            std::function<void()> job;
            {
                std::unique_lock lock{mutex_};
                ready_.wait(lock, stop, [this] { return !jobs_.empty(); });   // wakes on work or stop request
                if (jobs_.empty()) return;                                    // stopped and drained
                job = std::move(jobs_.front());
                jobs_.pop();
            }
            job();
        }
    }

    std::mutex mutex_;
    std::condition_variable_any ready_;
    std::queue<std::function<void()>> jobs_;
    std::vector<std::jthread> workers_;      // declared last: destroyed first, which stops and joins the threads
};

int main() {
    ThreadPool pool{4};
    std::vector<std::future<int>> results;
    for (int i = 1; i <= 8; ++i)
        results.push_back(pool.submit([i] { return i * i; }));

    int total = 0;
    for (auto& r : results) total += r.get();
    std::cout << "sum of squares = " << total << '\n';      // 204
}
```

### Parallel algorithms *(C++17)*

Most standard algorithms accept an execution policy as their first argument:

```cpp
#include <algorithm>
#include <execution>
#include <numeric>
#include <vector>

std::vector<double> v(10'000'000, 1.0);

std::sort(std::execution::par, v.begin(), v.end());                           // parallel
double total = std::reduce(std::execution::par_unseq, v.begin(), v.end());    // parallel + vectorized
std::for_each(std::execution::par, v.begin(), v.end(), [](double& x) { x *= 2; });
double dot = std::transform_reduce(std::execution::par, v.begin(), v.end(), v.begin(), 0.0);
```

| Policy | Meaning |
|--------|---------|
| `seq` | Sequential |
| `par` | May run on multiple threads |
| `par_unseq` | Multiple threads and SIMD; the callable must not lock or allocate |
| `unseq` *(C++20)* | SIMD on one thread |

The callable must be free of data races. With GCC and Clang's libstdc++, parallel policies require linking Intel TBB (`-ltbb`). Parallelism only pays off for large inputs or expensive per-element work — measure.

---

## 35. Coroutines

A coroutine *(C++20)* is a function that can **suspend** and later **resume**, keeping its local variables alive in between. A function is a coroutine if its body uses `co_yield`, `co_await` or `co_return`.

| Keyword | Meaning |
|---------|---------|
| `co_yield value` | Produce a value and suspend (generators) |
| `co_await expr` | Suspend until `expr` is ready (asynchronous code) |
| `co_return value` | Finish the coroutine |

### Generators with `std::generator` *(C++23)*

```cpp
#include <generator>
#include <iostream>
#include <ranges>
#include <string>
#include <utility>

std::generator<int> fibonacci() {
    int a = 0, b = 1;
    while (true) {                           // infinite, but lazy: runs only when a value is requested
        co_yield a;
        a = std::exchange(b, a + b);
    }
}

std::generator<std::string> words() {
    co_yield "lazy";
    co_yield "sequences";
    co_yield "are easy";
}

int main() {
    for (int x : fibonacci() | std::views::take(10)) std::cout << x << ' ';
    std::cout << '\n';
    for (const auto& w : words()) std::cout << w << ' ';
    std::cout << '\n';
}
```

### How it works: writing a generator by hand

The compiler transforms a coroutine into a state machine stored in a heap-allocated *coroutine frame*. The return type must provide a nested `promise_type` that tells the compiler what to do at each step.

```cpp
#include <coroutine>
#include <exception>
#include <iostream>
#include <utility>

template <typename T>
class Generator {
public:
    struct promise_type {
        T current{};

        Generator get_return_object() {
            return Generator{std::coroutine_handle<promise_type>::from_promise(*this)};
        }
        std::suspend_always initial_suspend() noexcept { return {}; }   // start suspended (lazy)
        std::suspend_always final_suspend() noexcept { return {}; }     // stay alive so done() can be queried
        std::suspend_always yield_value(T value) {                      // called by co_yield
            current = std::move(value);
            return {};
        }
        void return_void() {}
        void unhandled_exception() { std::terminate(); }
    };

    explicit Generator(std::coroutine_handle<promise_type> handle) : handle_{handle} {}
    Generator(Generator&& other) noexcept : handle_{std::exchange(other.handle_, {})} {}
    Generator(const Generator&) = delete;
    ~Generator() { if (handle_) handle_.destroy(); }                    // RAII for the coroutine frame

    bool next() {                                                       // resume until the next co_yield
        handle_.resume();
        return !handle_.done();
    }
    const T& value() const { return handle_.promise().current; }

private:
    std::coroutine_handle<promise_type> handle_;
};

Generator<int> countdown(int from) {
    for (int i = from; i > 0; --i) co_yield i;
}

int main() {
    auto gen = countdown(3);
    while (gen.next()) std::cout << gen.value() << ' ';                 // 3 2 1
    std::cout << '\n';
}
```

### Awaitables: a minimal task type

`co_await x` calls three functions on the *awaiter*: `await_ready()` (skip suspension?), `await_suspend(handle)` (what to do once suspended) and `await_resume()` (the value of the `co_await` expression).

```cpp
#include <coroutine>
#include <exception>
#include <iostream>
#include <utility>

class Task {
public:
    struct promise_type {
        int value{};
        std::coroutine_handle<> continuation;        // who is waiting for us

        Task get_return_object() { return Task{std::coroutine_handle<promise_type>::from_promise(*this)}; }
        std::suspend_always initial_suspend() noexcept { return {}; }

        struct FinalAwaiter {
            bool await_ready() noexcept { return false; }
            std::coroutine_handle<> await_suspend(std::coroutine_handle<promise_type> self) noexcept {
                if (auto next = self.promise().continuation) return next;    // resume whoever awaited us
                return std::noop_coroutine();
            }
            void await_resume() noexcept {}
        };
        FinalAwaiter final_suspend() noexcept { return {}; }

        void return_value(int v) { value = v; }
        void unhandled_exception() { std::terminate(); }
    };

    // Awaiter interface: what `co_await some_task` does
    bool await_ready() const noexcept { return false; }
    std::coroutine_handle<> await_suspend(std::coroutine_handle<> awaiting) noexcept {
        handle_.promise().continuation = awaiting;
        return handle_;                              // symmetric transfer: start the awaited task
    }
    int await_resume() { return handle_.promise().value; }

    int run() {                                      // drive the task from ordinary code
        handle_.resume();
        return handle_.promise().value;
    }

    explicit Task(std::coroutine_handle<promise_type> handle) : handle_{handle} {}
    Task(Task&& other) noexcept : handle_{std::exchange(other.handle_, {})} {}
    Task(const Task&) = delete;
    ~Task() { if (handle_) handle_.destroy(); }

private:
    std::coroutine_handle<promise_type> handle_;
};

Task add(int a, int b) { co_return a + b; }

Task compute() {
    int x = co_await add(1, 2);          // suspends compute, runs add, resumes with 3
    int y = co_await add(x, 10);         // 13
    co_return y * 2;
}

int main() {
    std::cout << compute().run() << '\n';   // 26
}
```

In practice you rarely write these types yourself. Use `std::generator` for lazy sequences, and for asynchronous I/O a library (Asio, cppcoro-style libraries) or the C++26 `std::execution` framework, whose senders are awaitable.

**Pitfalls**

- Coroutine parameters taken by reference can dangle if the coroutine outlives the argument. Take parameters by value.
- Do not capture by reference in a lambda coroutine that outlives its scope.
- Holding a mutex across a `co_await` is almost always a bug.

---

# Part VIII — Advanced Topics

## 36. Modules

Modules *(C++20)* replace textual `#include` with compiled interfaces. They give faster builds, no macro leakage, no include-order problems and real encapsulation: only `export`ed names are visible.

```cpp
// ---------- geometry.cppm : module interface unit ----------
export module geometry;

import std;                                    // the whole standard library as a module (C++23)

export namespace geometry {
    struct Point { double x, y; };
    double distance(Point a, Point b);
}

double square(double v) { return v * v; }      // not exported: invisible to importers

// ---------- geometry.cpp : module implementation unit ----------
module geometry;

namespace geometry {
    double distance(Point a, Point b) {
        return std::sqrt(square(a.x - b.x) + square(a.y - b.y));
    }
}

// ---------- main.cpp ----------
import geometry;
import std;

int main() {
    std::println("{}", geometry::distance({0, 0}, {3, 4}));    // 5
}
```

Building modules by hand is toolchain-specific, so let a build system do it. With CMake 3.28 or later:

```cmake
cmake_minimum_required(VERSION 3.28)
project(app CXX)
set(CMAKE_CXX_STANDARD 23)

add_library(geometry)
target_sources(geometry
    PUBLIC FILE_SET CXX_MODULES FILES geometry.cppm
    PRIVATE geometry.cpp)

add_executable(app main.cpp)
target_link_libraries(app PRIVATE geometry)
```

| Term | Meaning |
|------|---------|
| `export module name;` | Starts a module interface unit |
| `module name;` | Starts an implementation unit |
| `export` | Makes a declaration visible to importers |
| `import name;` | Uses a module |
| `export module name:part;` | A module partition (split a large module across files) |
| `import <vector>;` | A header unit: an importable standard header |
| `module;` … `#include` … | Global module fragment: the place for legacy includes |

Compiler and build-system support has matured but still varies; many code bases remain header-based or mix both styles.

---

## 37. Advanced Template Techniques

```cpp
#include <algorithm>
#include <functional>
#include <iostream>
#include <string>
#include <string_view>
#include <tuple>
#include <type_traits>
#include <utility>
#include <vector>

// ---- 1. Detecting capabilities: SFINAE (pre-C++20) versus concepts ----
template <typename T, typename = void>
struct has_size : std::false_type {};
template <typename T>
struct has_size<T, std::void_t<decltype(std::declval<const T&>().size())>> : std::true_type {};

template <typename T>
concept Sized = requires(const T& t) { t.size(); };          // the same test, readable

// enable_if: remove an overload from consideration when a condition is false
template <typename T, std::enable_if_t<std::is_integral_v<T>, int> = 0>
std::string kind(T) { return "integral"; }
template <typename T, std::enable_if_t<std::is_floating_point_v<T>, int> = 0>
std::string kind(T) { return "floating"; }

// ---- 2. CRTP: the Curiously Recurring Template Pattern ----
// (a) Inject behavior per derived class: each class gets its own counter
template <typename Derived>
class InstanceCounter {
public:
    static int alive() { return count_; }
protected:
    InstanceCounter() { ++count_; }
    InstanceCounter(const InstanceCounter&) { ++count_; }
    ~InstanceCounter() { --count_; }
private:
    inline static int count_ = 0;
};
struct Enemy : InstanceCounter<Enemy> {};
struct Bullet : InstanceCounter<Bullet> {};

// (b) Static polymorphism: no vtable, calls resolved at compile time
template <typename Derived>
struct ShapeBase {
    double area() const { return static_cast<const Derived&>(*this).area_impl(); }
};
struct Square : ShapeBase<Square> {
    double side;
    explicit Square(double s) : side{s} {}
    double area_impl() const { return side * side; }
};
template <typename S>
double doubled_area(const ShapeBase<S>& shape) { return 2 * shape.area(); }

// ---- 3. Variadic templates ----
template <typename T, typename... Rest>
constexpr bool all_same = (std::is_same_v<T, Rest> && ...);

template <typename... Ts>
void print_tuple(const std::tuple<Ts...>& t) {
    std::apply([](const auto&... xs) {
        std::size_t i = 0;
        ((std::cout << (i++ ? ", " : "") << xs), ...);
    }, t);
    std::cout << '\n';
}

template <typename F, typename... Args>
decltype(auto) logged_call(F&& f, Args&&... args) {           // perfect forwarding of a whole pack
    std::cout << "calling with " << sizeof...(Args) << " argument(s)\n";
    return std::invoke(std::forward<F>(f), std::forward<Args>(args)...);
}

// ---- 4. Class types as template parameters (C++20): compile-time strings ----
template <std::size_t N>
struct FixedString {
    char data[N]{};
    constexpr FixedString(const char (&text)[N]) { std::copy_n(text, N, data); }
};
template <FixedString Name>
struct Named {
    static constexpr std::string_view name{Name.data};
};

// ---- 5. Policy-based design: behavior chosen by template argument ----
struct ConsoleLog { static void write(std::string_view m) { std::cout << "[log] " << m << '\n'; } };
struct NoLog      { static void write(std::string_view) {} };

template <typename LogPolicy = NoLog>
class Service {
public:
    void run() { LogPolicy::write("service running"); }
};

int main() {
    std::cout << has_size<std::vector<int>>::value << has_size<int>::value << Sized<std::string> << '\n';   // 101
    std::cout << kind(1) << ' ' << kind(1.0) << '\n';

    Enemy e1, e2;
    Bullet b;
    std::cout << Enemy::alive() << ' ' << Bullet::alive() << '\n';       // 2 1
    std::cout << doubled_area(Square{3}) << '\n';                        // 18

    static_assert(all_same<int, int, int> && !all_same<int, long>);
    print_tuple(std::tuple{1, "two", 3.5});
    std::cout << logged_call([](int x, int y) { return x * y; }, 6, 7) << '\n';

    std::cout << Named<"widget">::name << '\n';

    Service<ConsoleLog>{}.run();
    Service<>{}.run();                                                   // logging compiled out entirely
}
```

### Type erasure

Type erasure gives runtime polymorphism **without inheritance in user code**: any type with the right operations works, and objects keep value semantics. `std::function`, `std::any` and `std::shared_ptr`'s deleter all use it.

```cpp
#include <iostream>
#include <memory>
#include <string>
#include <utility>
#include <vector>

class Drawable {
public:
    template <typename T>
    Drawable(T object) : self_{std::make_unique<Model<T>>(std::move(object))} {}

    Drawable(const Drawable& other) : self_{other.self_->clone()} {}
    Drawable(Drawable&&) noexcept = default;
    Drawable& operator=(Drawable other) noexcept {
        self_ = std::move(other.self_);
        return *this;
    }

    void draw() const { self_->draw(); }

private:
    struct Concept {                                  // internal interface
        virtual ~Concept() = default;
        virtual void draw() const = 0;
        virtual std::unique_ptr<Concept> clone() const = 0;
    };
    template <typename T>
    struct Model final : Concept {                    // adapts any T that has draw()
        explicit Model(T v) : value{std::move(v)} {}
        void draw() const override { value.draw(); }
        std::unique_ptr<Concept> clone() const override { return std::make_unique<Model>(*this); }
        T value;
    };

    std::unique_ptr<Concept> self_;
};

// Unrelated types: no common base class required
struct Circle { double r; void draw() const { std::cout << "circle r=" << r << '\n'; } };
struct Label  { std::string text; void draw() const { std::cout << "label '" << text << "'\n"; } };

int main() {
    std::vector<Drawable> scene;
    scene.emplace_back(Circle{1.5});
    scene.emplace_back(Label{"hello"});
    auto copy = scene;                                // deep copy: value semantics
    for (const auto& item : copy) item.draw();
}
```

### Choosing a polymorphism technique

| Technique | Dispatch | Set of types | Notes |
|-----------|----------|--------------|-------|
| Virtual functions | Run time | Open | Classic OOP; requires a common base and pointers/references |
| Templates / concepts | Compile time | Open | Fastest; types must be known at compile time; code bloat possible |
| CRTP / deducing `this` | Compile time | Open | Static interfaces and mixins |
| `std::variant` + `std::visit` | Run time | Closed | Value semantics, no heap, exhaustive handling |
| Type erasure | Run time | Open | Value semantics, non-intrusive |

### Other techniques worth recognizing

- **Tag dispatch**: select an overload with an empty tag type (`std::in_place`, iterator category tags). Largely superseded by `if constexpr` and concepts.
- **Expression templates**: operators return lightweight proxy objects that represent a whole expression, which is evaluated only on assignment. Linear-algebra libraries such as Eigen use this to avoid temporaries.
- **Mixins**: `template <typename Base> struct Logging : Base { ... };` stacks features by inheritance from a template parameter.
- **Compile-time `for`** over a pack: fold expressions, `std::apply`, `std::index_sequence`, and in C++26 expansion statements (`template for`).

---

## 38. Memory Deep Dive

```cpp
#include <array>
#include <cstddef>
#include <iostream>
#include <memory>
#include <memory_resource>
#include <new>
#include <string>
#include <vector>

// ---- Layout, alignment and padding ----
struct Padded { char a; double b; char c; };          // 1 + 7 pad + 8 + 1 + 7 pad = 24 bytes
struct Packed { double b; char a; char c; };          // 8 + 1 + 1 + 6 pad = 16 bytes
struct Empty {};
struct WithEmpty {
    [[no_unique_address]] Empty tag;                  // C++20: an empty member takes no space
    int value;
};
struct alignas(64) CacheLine { int counter; };        // over-aligned: one per cache line

struct Widget {
    int id;
    std::string name;
};

// ---- A minimal allocator ----
template <typename T>
struct LoggingAllocator {
    using value_type = T;
    LoggingAllocator() = default;
    template <typename U> LoggingAllocator(const LoggingAllocator<U>&) noexcept {}

    T* allocate(std::size_t n) {
        std::cout << "  allocate " << n * sizeof(T) << " bytes\n";
        return static_cast<T*>(::operator new(n * sizeof(T)));
    }
    void deallocate(T* p, std::size_t) noexcept { ::operator delete(p); }
    bool operator==(const LoggingAllocator&) const = default;
};

int main() {
    std::cout << sizeof(Padded) << ' ' << sizeof(Packed) << ' ' << alignof(double) << ' '
              << sizeof(WithEmpty) << ' ' << alignof(CacheLine) << '\n';      // 24 16 8 4 64

    // ---- Placement new: construct an object in storage you already own ----
    alignas(Widget) std::byte storage[sizeof(Widget)];
    Widget* w = new (storage) Widget{1, "constructed in place"};
    std::cout << w->name << '\n';
    std::destroy_at(w);                               // call the destructor explicitly; no delete

    // ---- Custom allocator: watch a vector grow ----
    std::vector<int, LoggingAllocator<int>> v;
    for (int i = 0; i < 5; ++i) v.push_back(i);

    // ---- Polymorphic memory resources (C++17): allocate from a stack buffer ----
    std::array<std::byte, 4096> buffer;
    std::pmr::monotonic_buffer_resource arena{buffer.data(), buffer.size()};
    std::pmr::vector<std::pmr::string> words{&arena};
    words.emplace_back("allocated from the buffer on the stack, not from the heap");
    std::cout << words.front() << '\n';
}   // the arena releases everything at once
```

### Concepts

| Topic | Summary |
|-------|---------|
| **Alignment** | Every type has an alignment (`alignof`). The compiler inserts padding so members are aligned. Order members from largest to smallest to minimize padding |
| **`new` expression** | Allocates (`operator new`) and then constructs. `delete` destroys and then deallocates (`operator delete`) |
| **Placement new** | Constructs without allocating. Used by containers, `std::optional`, `std::variant`, arenas |
| `std::construct_at` / `std::destroy_at` | `constexpr`-friendly equivalents *(C++20 / C++17)* |
| **Allocators** | Containers obtain memory through an allocator template parameter |
| **PMR** | `std::pmr` containers take a `memory_resource*` at run time: `monotonic_buffer_resource` (bump allocator), `unsynchronized_pool_resource`, `synchronized_pool_resource` |
| **Small buffer optimization** | `std::string` and `std::function` store small payloads inline to avoid allocation |
| **Empty base optimization** | An empty base class occupies no space; `[[no_unique_address]]` extends this to members |
| **Trivially copyable types** | Can be copied with `std::memcpy`; check with `std::is_trivially_copyable_v` |
| **False sharing** | Two threads writing variables on the same cache line slow each other down; separate them with `alignas(std::hardware_destructive_interference_size)` |

### Strict aliasing and type punning

Accessing an object through a pointer to an unrelated type is undefined behavior (exceptions: `char`, `unsigned char`, `std::byte`).

```cpp
float f = 1.0f;
// std::uint32_t bad = *reinterpret_cast<std::uint32_t*>(&f);   // undefined behavior
std::uint32_t good = std::bit_cast<std::uint32_t>(f);           // C++20: well-defined
std::uint32_t also_good;
std::memcpy(&also_good, &f, sizeof f);                          // the pre-C++20 way
```

### Bit utilities *(C++20, `<bit>`)*

```cpp
std::popcount(0b1011u);        // 3   number of set bits
std::countl_zero(1u);          // 31  leading zeros
std::has_single_bit(64u);      // true: a power of two
std::bit_ceil(100u);           // 128 next power of two
std::rotl(x, 3);               // rotate left
std::byteswap(x);              // C++23
std::endian::native == std::endian::little;
```

---

## 39. Undefined Behavior

**Undefined behavior (UB)** means the standard places no requirements on what the program does. It may crash, appear to work, produce wrong results only in optimized builds, or corrupt data silently. Compilers optimize on the assumption that UB never happens, so the consequences can appear far from the cause.

| Undefined behavior | Example | Prevention |
|--------------------|---------|------------|
| Out-of-bounds access | `v[v.size()]`, `arr[-1]` | `.at()`, range-for, `std::span`, hardened standard library, ASan |
| Null pointer dereference | `*p` when `p == nullptr` | References, checks, `gsl::not_null` |
| Use after free / dangling | Using a pointer after `delete`; returning `&local` | RAII, smart pointers, ASan |
| Dangling views | `std::string_view sv = std::string{"x"};` | Do not store views of temporaries |
| Iterator invalidation | `push_back` while iterating a vector | Know the invalidation rules (chapter 24) |
| Uninitialized read | `int x; use(x);` | Always initialize. C++26 makes this *erroneous behavior* rather than UB |
| Signed integer overflow | `INT_MAX + 1` | Wider types, checks, `std::add_sat` *(C++26)*, UBSan |
| Invalid shift | `1 << 40` on a 32-bit `int`; shifting by a negative amount | Check the shift count |
| Division by zero | `x / 0`, `x % 0` (integers) | Check the divisor |
| Data race | Unsynchronized concurrent write | Mutexes, atomics, TSan |
| Strict aliasing violation | Reading a `float` through an `int*` | `std::bit_cast`, `memcpy` |
| Modifying a `const` object | Writing through `const_cast` to a truly const object | Do not cast away `const` |
| Missing `return` | Falling off the end of a non-`void` function | `-Wall` (`-Wreturn-type`) |
| Mismatched deallocation | `new[]` with `delete`; `malloc` with `delete` | Containers and smart pointers |
| Double delete | `delete p; delete p;` | Smart pointers |
| ODR violation | Two different definitions of the same inline function | Consistent headers and build flags |
| Calling a virtual function of a destroyed object | Use after destructor | Lifetime discipline |
| Infinite loop without side effects | `while (true) {}` (relaxed for trivial loops in C++26) | — |

```cpp
// Three classic dangling bugs
const std::string& longest(const std::string& a, const std::string& b) { return a.size() > b.size() ? a : b; }
const std::string& r = longest("temporary one", "temporary two");   // both temporaries die here: r dangles

std::string_view first_word(const std::string& s) { return std::string_view{s}.substr(0, s.find(' ')); }
auto w = first_word(std::string{"hello world"});                    // view into a destroyed string

std::vector<int> v{1, 2, 3};
int& first = v[0];
v.push_back(4);                                                     // may reallocate: `first` dangles
```

### Related terms

| Term | Meaning |
|------|---------|
| Undefined behavior | No requirements at all |
| Unspecified behavior | One of several allowed outcomes; need not be documented (e.g. evaluation order of function arguments) |
| Implementation-defined behavior | The implementation chooses and documents (e.g. `sizeof(int)`, signedness of `char`) |
| Erroneous behavior *(C++26)* | Well-defined but incorrect; implementations are encouraged to diagnose it (e.g. reading an uninitialized local variable) |
| Ill-formed, no diagnostic required | The program is invalid but the compiler need not tell you (e.g. many ODR violations) |

### Finding UB

```bash
g++ -std=c++23 -g -O1 -fsanitize=address,undefined -fno-omit-frame-pointer app.cpp -o app   # memory + UB
g++ -std=c++23 -g -O1 -fsanitize=thread app.cpp -o app                                       # data races
g++ -std=c++23 -D_GLIBCXX_ASSERTIONS app.cpp -o app        # libstdc++ bounds and precondition checks
clang++ -std=c++23 -D_LIBCPP_HARDENING_MODE=_LIBCPP_HARDENING_MODE_FAST app.cpp   # libc++ hardening
```

Also: compile with `-Wall -Wextra`, evaluate code in `constexpr` contexts where possible (the compiler must reject UB during constant evaluation), and run static analyzers (chapter 43).

---

## 40. Idioms and Design Patterns

### PIMPL (pointer to implementation)

Hides private members behind a pointer so that changing them does not recompile users of the header, and keeps the ABI stable.

```cpp
// ---------- widget.h ----------
#include <memory>
#include <string>

class Widget {
public:
    explicit Widget(std::string name);
    ~Widget();                                   // must be defined where Impl is complete
    Widget(Widget&&) noexcept;
    Widget& operator=(Widget&&) noexcept;
    void draw() const;
private:
    struct Impl;                                 // forward declaration only
    std::unique_ptr<Impl> impl_;
};

// ---------- widget.cpp ----------
#include "widget.h"
#include <iostream>

struct Widget::Impl {
    std::string name;
    int draw_count = 0;
};

Widget::Widget(std::string name) : impl_{std::make_unique<Impl>(std::move(name))} {}
Widget::~Widget() = default;
Widget::Widget(Widget&&) noexcept = default;
Widget& Widget::operator=(Widget&&) noexcept = default;
void Widget::draw() const { std::cout << impl_->name << " drawn " << ++impl_->draw_count << " time(s)\n"; }
```

### Strong types, user-defined literals, a state machine and a singleton

```cpp
#include <iostream>
#include <string>
#include <variant>

// ---- Strong types: make mixing up arguments a compile error ----
struct Meters  { double value; };
struct Seconds { double value; };
struct MetersPerSecond { double value; };

constexpr MetersPerSecond operator/(Meters d, Seconds t) { return {d.value / t.value}; }

// ---- User-defined literals ----
constexpr Meters  operator""_m(long double v) { return {static_cast<double>(v)}; }
constexpr Seconds operator""_s(long double v) { return {static_cast<double>(v)}; }

// ---- A state machine with std::variant: illegal states are unrepresentable ----
struct Idle {};
struct Connecting { int attempt; };
struct Connected  { std::string session; };
using State = std::variant<Idle, Connecting, Connected>;

struct Connect {};
struct Success { std::string session; };
struct Failure {};
using Event = std::variant<Connect, Success, Failure>;

template <typename... Ts>
struct overloaded : Ts... { using Ts::operator()...; };

State next(const State& state, const Event& event) {
    return std::visit(overloaded{
        [](const Idle&, const Connect&) -> State { return Connecting{1}; },
        [](const Connecting&, const Success& e) -> State { return Connected{e.session}; },
        [](const Connecting& c, const Failure&) -> State {
            if (c.attempt < 3) return Connecting{c.attempt + 1};
            return Idle{};
        },
        [](const auto& unchanged, const auto&) -> State { return unchanged; },   // every other combination
    }, state, event);
}

std::string name_of(const State& s) {
    return std::visit(overloaded{
        [](const Idle&) { return std::string{"idle"}; },
        [](const Connecting& c) { return "connecting (attempt " + std::to_string(c.attempt) + ")"; },
        [](const Connected& c) { return "connected to " + c.session; },
    }, s);
}

// ---- Meyers singleton: lazily initialized, thread-safe since C++11 ----
class Registry {
public:
    static Registry& instance() {
        static Registry registry;
        return registry;
    }
    Registry(const Registry&) = delete;
    Registry& operator=(const Registry&) = delete;
    int next_id() { return ++last_id_; }
private:
    Registry() = default;
    int last_id_ = 0;
};

int main() {
    MetersPerSecond speed = 100.0_m / 9.58_s;
    // auto wrong = 9.58_s / 100.0_m;            // error: no such operator
    std::cout << speed.value << " m/s\n";

    State s = Idle{};
    for (const Event& e : {Event{Connect{}}, Event{Failure{}}, Event{Success{"alpha"}}, Event{Connect{}}}) {
        s = next(s, e);
        std::cout << name_of(s) << '\n';
    }

    std::cout << Registry::instance().next_id() << Registry::instance().next_id() << '\n';   // 12
}
```

### Idiom catalogue

| Idiom | Purpose |
|-------|---------|
| RAII | Tie resource lifetime to object lifetime (chapter 17) |
| Rule of Zero | Let members manage resources (chapter 13) |
| Copy-and-swap | Strongly exception-safe assignment (chapter 13) |
| PIMPL | Compilation firewall, stable ABI |
| CRTP | Static polymorphism, mixins (chapter 37) |
| Type erasure | Value-semantic runtime polymorphism (chapter 37) |
| NVI (non-virtual interface) | Public non-virtual function calls a private virtual one, so the base controls pre/post conditions |
| Scope guard | Run cleanup at scope exit (chapter 17) |
| Strong typedef | Distinct types for distinct meanings |
| Erase–remove | `v.erase(std::remove(...), v.end())`; replaced by `std::erase` in C++20 |
| Overloaded visitor | `overloaded{lambdas...}` with `std::visit` |
| Passkey | A private-constructible key type that restricts who may call a public function |
| Factory function | `static std::unique_ptr<T> create(...)` or a free `make_x()` returning by value |

Singletons are global state in disguise: they complicate testing and hide dependencies. Prefer passing dependencies explicitly.

### Attributes

| Attribute | Meaning |
|-----------|---------|
| `[[nodiscard]]`, `[[nodiscard("reason")]]` | Warn if the return value is ignored |
| `[[maybe_unused]]` | Suppress unused warnings |
| `[[deprecated("use X")]]` | Warn on use |
| `[[fallthrough]]` | Intentional fall-through in a `switch` |
| `[[noreturn]]` | The function never returns |
| `[[likely]]`, `[[unlikely]]` *(C++20)* | Branch prediction hints |
| `[[no_unique_address]]` *(C++20)* | An empty member need not occupy storage |
| `[[assume(expr)]]` *(C++23)* | Optimizer may assume `expr` is true (UB if it is not) |
| `[[indeterminate]]` *(C++26)* | Opt a variable out of erroneous-behavior initialization |

---

## 41. C++23 and C++26 Highlights

### C++23 in one program

```cpp
#include <expected>
#include <print>
#include <ranges>
#include <string>
#include <string_view>
#include <utility>
#include <vector>

// Deducing this: one member function template covers const / non-const / rvalue
class Document {
public:
    template <typename Self>
    auto&& text(this Self&& self) { return std::forward<Self>(self).text_; }
private:
    std::string text_ = "draft";
};

enum class ParseError { empty, not_a_number };

std::expected<int, ParseError> parse(std::string_view s) {
    if (s.empty()) return std::unexpected{ParseError::empty};
    int value = 0;
    for (char c : s) {
        if (c < '0' || c > '9') return std::unexpected{ParseError::not_a_number};
        value = value * 10 + (c - '0');
    }
    return value;
}

int main() {
    Document doc;
    doc.text() = "final";                                    // Self = Document&: returns std::string&
    const Document& read_only = doc;
    std::println("{} {}", doc.text(), read_only.text());     // const access through the same function

    // Recursive lambda without tricks
    auto fib = [](this auto self, int n) -> int { return n < 2 ? n : self(n - 1) + self(n - 2); };
    std::println("fib(10) = {}", fib(10));

    std::println("{}", parse("123").value_or(-1));
    if (auto r = parse("12x"); !r) std::println("parse error {}", std::to_underlying(r.error()));

    auto squares = std::views::iota(1, 6)
                 | std::views::transform([](int n) { return n * n; })
                 | std::ranges::to<std::vector>();           // pipeline -> container
    std::println("{} squares, last = {}", squares.size(), squares.back());

    std::println("{}", std::string{"hello"}.contains("ell"));   // string::contains
    auto index = 0uz;                                            // std::size_t literal suffix
    std::println("{}", squares[index]);
}
```

More C++23:

```cpp
if consteval { /* compile-time path */ } else { /* runtime path */ }

matrix[i, j] = 1.0;                              // multi-dimensional operator[]
auto copy = auto(x);                             // decay-copy as a prvalue
[[assume(n > 0)]];
std::unreachable();                              // marks a point that can never be reached
std::byteswap(value);
std::move_only_function<void()> job = [p = std::make_unique<int>(1)] {};
std::optional<int> r = opt.and_then(f).transform(g).or_else(h);        // monadic optional
std::flat_map<int, std::string> fm;              // <flat_map>
std::mdspan grid{data, rows, cols};              // <mdspan>
std::stacktrace::current();                      // <stacktrace>
import std;                                      // the standard library as a module
for (auto [i, x] : std::views::enumerate(v)) {}  // plus zip, chunk, slide, stride, cartesian_product, ...
std::ranges::fold_left(v, 0, std::plus{});
static_cast<void>(std::ranges::contains(v, 42));
```

### C++26

Support for C++26 is still arriving in compilers; treat these as previews and check your toolchain.

**Static reflection** — inspect and generate code at compile time. `^^X` produces a `std::meta::info` describing `X`; `[: r :]` splices a reflection back into code.

```cpp
#include <meta>

template <typename E> requires std::is_enum_v<E>
constexpr std::string_view enum_to_string(E value) {
    template for (constexpr auto e : std::define_static_array(std::meta::enumerators_of(^^E))) {
        if (value == [:e:]) return std::meta::identifier_of(e);
    }
    return "<unnamed>";
}

enum class Color { red, green, blue };
static_assert(enum_to_string(Color::green) == "green");
```

Reflection replaces a great deal of macro and template metaprogramming: enum-to-string, serialization, command-line parsers, struct-of-arrays generation.

**Contracts** — state preconditions, postconditions and assertions in the language:

```cpp
int percentage(int part, int whole)
    pre(whole > 0)                       // precondition: checked on entry
    pre(part >= 0 && part <= whole)
    post(result: result >= 0 && result <= 100)   // postcondition: names the return value
{
    int scaled = part * 100;
    contract_assert(scaled >= part);     // assertion inside the body
    return scaled / whole;
}
```

The build chooses how contract checks are evaluated: ignored, observed (report and continue), enforced (report and terminate) or quick-enforced.

**`std::execution`** — a standard model for asynchronous and parallel work built from *schedulers*, *senders* and *receivers*:

```cpp
#include <execution>
namespace ex = std::execution;

ex::sender auto work = ex::just(21) | ex::then([](int x) { return x * 2; });
auto [answer] = std::this_thread::sync_wait(std::move(work)).value();      // 42

ex::sender auto both = ex::when_all(load_user(id), load_orders(id));       // structured concurrency
```

**Safety**

- Reading an uninitialized local variable is no longer undefined behavior; it is *erroneous behavior* with a defined (if arbitrary) value.
- The **hardened standard library** turns common precondition violations (out-of-range `operator[]`, `front()` on an empty container, dereferencing an empty `optional`) into contract violations instead of UB.

**Smaller language features**

```cpp
template <typename... Ts>
using First = Ts...[0];                          // pack indexing

auto [x, _] = get_pair();                        // `_` is a placeholder: may be declared repeatedly
std::lock_guard _{mutex};

void old_api() = delete("use new_api() instead");            // reason shown in the diagnostic
static_assert(sizeof(T) == 8, size_message<T>());            // message computed by a constexpr function

const unsigned char icon[] = {
    #embed "icon.png"                            // embed a binary file at compile time
};

auto [head, ...tail] = some_tuple;               // structured bindings can introduce a pack
if (auto [ptr, ec] = std::to_chars(first, last, value)) { /* ... */ }     // binding as a condition
// constexpr now covers placement new, casts from void*, and throwing/catching exceptions
```

**Library additions**

| Feature | Header | Purpose |
|---------|--------|---------|
| `std::inplace_vector<T, N>` | `<inplace_vector>` | Vector with fixed capacity and no heap allocation |
| `std::hive<T>` | `<hive>` | Stable-address container with fast insert/erase |
| `std::function_ref`, `std::copyable_function` | `<functional>` | Non-owning and const-correct callable wrappers |
| `std::optional<T&>` | `<optional>` | Optional references |
| `std::indirect<T>`, `std::polymorphic<T>` | `<memory>` | Value-semantic heap-allocated members |
| `<linalg>` | — | BLAS-style linear algebra over `mdspan` |
| `<simd>` | — | Portable data-parallel (SIMD) types |
| `<hazard_pointer>`, `<rcu>` | — | Safe reclamation for lock-free data structures |
| `<debugging>` | — | `std::breakpoint()`, `std::is_debugger_present()` |
| `std::add_sat`, `sub_sat`, `mul_sat` | `<numeric>` | Saturating arithmetic |
| `std::views::concat` | `<ranges>` | Concatenate ranges |
| `<text_encoding>` | — | Identify character encodings |

---

# Part IX — Engineering Practice

## 42. Performance

**Rule zero: measure.** Intuition about performance is frequently wrong. Profile an optimized build with realistic data, fix the biggest cost, and measure again.

### What usually matters, in order

1. **Algorithm and data structure** — O(n log n) versus O(n²) dwarfs everything else.
2. **Memory access patterns** — a cache miss costs roughly a hundred times more than a cache hit. Contiguous data (`vector`, `array`) beats pointer chasing (`list`, `map`).
3. **Allocations** — each `new` is expensive and scatters data. Reserve, reuse and keep things on the stack.
4. **Copies** — pass by reference, move, use views.
5. **Micro-optimizations** — branch hints, intrinsics, hand-tuned loops. Last, and only with evidence.

```cpp
#include <chrono>
#include <iostream>
#include <list>
#include <numeric>
#include <vector>

template <typename F>
double time_ms(F&& f) {
    auto start = std::chrono::steady_clock::now();
    f();
    return std::chrono::duration<double, std::milli>(std::chrono::steady_clock::now() - start).count();
}

int main() {
    constexpr int n = 1'000'000;

    // Same algorithm, same complexity, very different speed: memory layout
    std::vector<int> vec(n, 1);
    std::list<int> lst(n, 1);
    long long sum_vec = 0, sum_list = 0;
    double t_vec  = time_ms([&] { sum_vec  = std::accumulate(vec.begin(), vec.end(), 0LL); });
    double t_list = time_ms([&] { sum_list = std::accumulate(lst.begin(), lst.end(), 0LL); });
    std::cout << "vector: " << t_vec << " ms, list: " << t_list << " ms (sums "
              << sum_vec << ", " << sum_list << ")\n";

    // reserve() removes repeated reallocation
    std::vector<int> growing, reserved;
    reserved.reserve(n);
    double t_grow    = time_ms([&] { for (int i = 0; i < n; ++i) growing.push_back(i); });
    double t_reserve = time_ms([&] { for (int i = 0; i < n; ++i) reserved.push_back(i); });
    std::cout << "push_back: " << t_grow << " ms, with reserve: " << t_reserve << " ms\n";
}
```

Hand-rolled timing like this is only a rough guide; use a benchmarking library (chapter 44) for decisions.

### Checklist

| Area | Advice |
|------|--------|
| Build | Benchmark with `-O2` or `-O3`, never `-O0`. Consider `-march=native`, link-time optimization (`-flto`) and profile-guided optimization |
| Containers | Default to `std::vector`; call `reserve` when the size is known; prefer `unordered_map` or `flat_map` to `map` when ordering is not needed |
| Parameters | `const T&` for large objects, `std::string_view` and `std::span` for read-only sequences, by value for small types |
| Loops | `for (const auto& x : c)` to avoid copies; hoist invariant work out of loops |
| Construction | `emplace_back` to construct in place; return by value and rely on copy elision |
| Moves | Make move operations `noexcept`; `std::move` on last use |
| Strings | Avoid repeated concatenation in loops; `reserve`; use `std::format` or append |
| Virtual calls | Fine in general; avoid in the innermost hot loop, where they prevent inlining |
| Branches | Sort or partition data to make branches predictable; `[[likely]]` / `[[unlikely]]` as a last resort |
| Data layout | Keep hot fields together; consider struct-of-arrays for bulk numeric processing |
| Concurrency | Avoid false sharing; avoid contention before adding threads |
| Compile time | Move work to `constexpr` where it pays off |

### Tools

| Tool | Purpose |
|------|---------|
| `perf` (Linux), Instruments (macOS), VTune, Visual Studio Profiler | Sampling profilers: where is time spent? |
| Valgrind Callgrind / Cachegrind | Call graphs and cache simulation |
| Heaptrack, Massif | Allocation profiling |
| Google Benchmark, nanobench | Micro-benchmarks |
| Compiler Explorer (godbolt.org) | Inspect generated assembly |
| Tracy, Perfetto | Instrumentation-based frame and trace profiling |

---

## 43. Build Systems and Tooling

### CMake

CMake is the de facto standard build-system generator. Modern CMake is organized around **targets** and their properties.

```text
my_project/
├── CMakeLists.txt
├── include/mylib/stats.h
├── src/stats.cpp
├── app/main.cpp
└── tests/stats_test.cpp
```

```cmake
cmake_minimum_required(VERSION 3.25)
project(my_project VERSION 1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)        # compile_commands.json for clang-tidy and editors

add_library(mylib src/stats.cpp)
target_include_directories(mylib PUBLIC include)
target_compile_options(mylib PRIVATE
    $<$<CXX_COMPILER_ID:GNU,Clang>:-Wall -Wextra -Wpedantic>
    $<$<CXX_COMPILER_ID:MSVC>:/W4>)

add_executable(app app/main.cpp)
target_link_libraries(app PRIVATE mylib)

option(MY_PROJECT_BUILD_TESTS "Build unit tests" ON)
if(MY_PROJECT_BUILD_TESTS)
    enable_testing()
    add_subdirectory(tests)
endif()
```

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release      # configure
cmake --build build -j                              # build
ctest --test-dir build --output-on-failure          # run tests
```

| Build type | Flags | Use |
|------------|-------|-----|
| `Debug` | `-O0 -g` | Development, debugging |
| `Release` | `-O3 -DNDEBUG` | Shipping, benchmarking |
| `RelWithDebInfo` | `-O2 -g -DNDEBUG` | Profiling |

`PUBLIC` / `PRIVATE` / `INTERFACE` on `target_*` commands control whether a setting applies to the target itself, to its users, or to both.

### Dependencies

| Tool | Approach |
|------|----------|
| `FetchContent` (CMake) | Download and build a dependency as part of your build |
| `find_package` | Use a library already installed on the system |
| vcpkg | Package manager with a manifest file (`vcpkg.json`) |
| Conan | Package manager with recipes and binary caching |

### Sanitizers

| Sanitizer | Flag | Detects |
|-----------|------|---------|
| AddressSanitizer (ASan) | `-fsanitize=address` | Out-of-bounds, use-after-free, double free, leaks |
| UndefinedBehaviorSanitizer (UBSan) | `-fsanitize=undefined` | Signed overflow, bad shifts, null dereference, misaligned access |
| ThreadSanitizer (TSan) | `-fsanitize=thread` | Data races, lock-order inversions |
| MemorySanitizer (MSan, Clang) | `-fsanitize=memory` | Reads of uninitialized memory |

ASan and UBSan combine; TSan must be run separately. Run your test suite under them in CI.

### Static analysis, formatting, debugging

| Tool | Purpose |
|------|---------|
| Compiler warnings (`-Wall -Wextra -Wpedantic -Wshadow -Wconversion`) | The cheapest static analysis there is |
| clang-tidy | Lint and modernization checks, Core Guidelines checks, automatic fixes |
| cppcheck, PVS-Studio, SonarQube, Coverity | Additional analyzers |
| clang-format | Automatic formatting from a `.clang-format` file |
| gdb, lldb, Visual Studio debugger | Breakpoints, watchpoints, stack inspection |
| Valgrind Memcheck | Memory error detection without recompiling |
| include-what-you-use | Keep includes minimal and correct |
| ccache / sccache | Compiler caching for faster rebuilds |
| Compiler Explorer, C++ Insights | See assembly; see what the compiler generates from your code |

```bash
# A few gdb commands
gdb ./app
(gdb) break main.cpp:42       # set a breakpoint
(gdb) run
(gdb) next / step / finish    # step over / into / out
(gdb) print variable
(gdb) backtrace               # call stack
(gdb) watch counter           # stop when a variable changes
```

---

## 44. Testing

Testing in C++ matters more than in most languages: the compiler accepts programs with undefined behavior, and such bugs often stay invisible until production. A good test suite, run under sanitizers, is the most effective defence.

### 44.1 Kinds of tests

| Kind | Scope | Speed | Purpose |
|------|-------|-------|---------|
| **Unit test** | One function or class in isolation | Milliseconds | Verify logic; pinpoint failures |
| **Integration test** | Several components together (database, filesystem, network) | Seconds | Verify that the pieces fit |
| **End-to-end / system test** | The whole program through its real interface | Seconds to minutes | Verify user-visible behavior |
| **Regression test** | A specific, previously fixed bug | Any | Keep the bug from returning |
| **Property-based test** | Invariants over many generated inputs | Fast | Find edge cases you did not think of |
| **Fuzz test** | Random or mutated inputs, coverage-guided | Continuous | Find crashes and UB in parsers and decoders |
| **Performance test / benchmark** | Timing of critical paths | Varies | Detect slowdowns |
| **Static test** | `static_assert`, concepts | Compile time | Fail the build instead of the test run |

The **test pyramid**: many fast unit tests at the base, fewer integration tests in the middle, a small number of end-to-end tests at the top.

### 44.2 Anatomy of a good unit test

- **Arrange – Act – Assert**: set up the inputs, call the code, check the outcome. One behavior per test.
- **Name the behavior**, not the function: `rejects_values_outside_range`, not `test2`.
- Good tests are **FIRST**: **F**ast, **I**solated (no shared state, any order), **R**epeatable (same result every run), **S**elf-validating (pass or fail without a human reading output), **T**imely (written with the code).
- Test **behavior through the public interface**, not private implementation details, so refactoring does not break tests.

**What to test** — a checklist:

| Category | Examples |
|----------|----------|
| Typical cases | A normal, representative input |
| Boundaries | 0, 1, the maximum, one below and one above each limit |
| Empty and degenerate inputs | Empty string, empty container, single element |
| Invalid inputs | Wrong format, out of range, null |
| Error paths | The function throws or returns the documented error |
| Special values | Negative numbers, `INT_MAX`, NaN, infinity, duplicates, already-sorted input |
| State transitions | The same call before and after another operation |

### 44.3 A test framework in 40 lines

Frameworks are not magic. This complete program shows the essential mechanisms: automatic test registration, assertion macros that record the source location, and a runner that reports results and returns a failing exit code.

```cpp
#include <functional>
#include <iostream>
#include <source_location>
#include <stdexcept>
#include <string>
#include <string_view>
#include <utility>
#include <vector>

namespace mini {

struct TestCase {
    std::string name;
    std::function<void()> body;
};

inline std::vector<TestCase>& registry() {
    static std::vector<TestCase> tests;              // function-local static: safe initialization order
    return tests;
}

struct Registrar {                                   // a global Registrar object registers one test
    Registrar(std::string name, std::function<void()> body) {
        registry().push_back({std::move(name), std::move(body)});
    }
};

struct Failure {
    std::string message;
};

inline void check(bool condition, std::string_view expression,
                  std::source_location where = std::source_location::current()) {
    if (!condition)
        throw Failure{std::string{where.file_name()} + ":" + std::to_string(where.line()) +
                      ": CHECK(" + std::string{expression} + ") failed"};
}

inline int run_all() {
    std::size_t failed = 0;
    for (const auto& test : registry()) {
        try {
            test.body();
            std::cout << "[ PASS ] " << test.name << '\n';
        } catch (const Failure& f) {
            ++failed;
            std::cout << "[ FAIL ] " << test.name << "\n         " << f.message << '\n';
        } catch (const std::exception& e) {
            ++failed;
            std::cout << "[ FAIL ] " << test.name << " (unexpected exception: " << e.what() << ")\n";
        }
    }
    std::cout << registry().size() - failed << '/' << registry().size() << " tests passed\n";
    return failed == 0 ? 0 : 1;                      // non-zero exit code fails the CI job
}

}   // namespace mini

#define TEST(name)                                           \
    static void name();                                      \
    static mini::Registrar registrar_##name{#name, name};    \
    static void name()

#define CHECK(expr) mini::check((expr), #expr)

#define CHECK_THROWS(expr, exception_type)                                   \
    do {                                                                     \
        bool caught = false;                                                 \
        try { (void)(expr); } catch (const exception_type&) { caught = true; } \
        mini::check(caught, #expr " throws " #exception_type);               \
    } while (false)

// ------------------------- code under test -------------------------
int parse_percentage(const std::string& text) {
    std::size_t used = 0;
    int value = std::stoi(text, &used);                      // throws std::invalid_argument on garbage
    if (used != text.size()) throw std::invalid_argument{"trailing characters"};
    if (value < 0 || value > 100) throw std::out_of_range{"percentage must be 0..100"};
    return value;
}

// ------------------------------ tests ------------------------------
TEST(parses_typical_and_boundary_values) {
    CHECK(parse_percentage("42") == 42);
    CHECK(parse_percentage("0") == 0);                       // lower boundary
    CHECK(parse_percentage("100") == 100);                   // upper boundary
}

TEST(rejects_values_outside_range) {
    CHECK_THROWS(parse_percentage("101"), std::out_of_range);    // just above the boundary
    CHECK_THROWS(parse_percentage("-1"), std::out_of_range);     // just below the boundary
}

TEST(rejects_malformed_input) {
    CHECK_THROWS(parse_percentage("abc"), std::invalid_argument);
    CHECK_THROWS(parse_percentage("12abc"), std::invalid_argument);
    CHECK_THROWS(parse_percentage(""), std::invalid_argument);
}

int main() { return mini::run_all(); }
```

Use a real framework in real projects; they add rich failure messages, fixtures, filtering, parameterization and IDE/CI integration.

### 44.4 Frameworks

| Framework | Style | Notes |
|-----------|-------|-------|
| **GoogleTest** (with GoogleMock) | xUnit: `TEST`, `TEST_F`, `EXPECT_*` | Most widely used; includes a mocking library |
| **Catch2** | `TEST_CASE` with nested `SECTION`s, natural `REQUIRE(a == b)` expressions | Very readable; BDD macros; built-in benchmarks |
| **doctest** | Catch2-like, single header | Extremely fast to compile; tests can live next to the code |
| **Boost.Test** | xUnit | Common in Boost-based code bases |
| **boost-ext/ut** | Macro-free, C++20 | Minimal and modern |

#### GoogleTest

```cpp
#include <gtest/gtest.h>
#include "stack.h"
#include "math_utils.h"

// A plain test: TEST(SuiteName, TestName)
TEST(ParsePercentage, AcceptsBoundaryValues) {
    EXPECT_EQ(parse_percentage("0"), 0);
    EXPECT_EQ(parse_percentage("100"), 100);
}

TEST(ParsePercentage, RejectsOutOfRange) {
    EXPECT_THROW(parse_percentage("101"), std::out_of_range);
    EXPECT_NO_THROW(parse_percentage("50"));
}

TEST(Math, FloatingPointComparison) {
    EXPECT_DOUBLE_EQ(0.1 + 0.2, 0.3);            // equal within 4 ULPs
    EXPECT_NEAR(std::sqrt(2.0), 1.41421, 1e-5);  // equal within an absolute tolerance
}

// A fixture: shared setup for several tests. Each test gets a fresh instance.
class StackTest : public ::testing::Test {
protected:
    void SetUp() override {
        stack.push(1);
        stack.push(2);
    }
    Stack<int> stack;
};

TEST_F(StackTest, PopReturnsMostRecentlyPushed) {
    EXPECT_EQ(stack.pop(), 2);
    EXPECT_EQ(stack.size(), 1u);
}

TEST_F(StackTest, PopOnEmptyStackThrows) {
    stack.pop();
    stack.pop();
    ASSERT_TRUE(stack.empty());                  // ASSERT_* aborts the test; EXPECT_* continues
    EXPECT_THROW(stack.pop(), std::out_of_range);
}

// A parameterized test: one test body, many inputs
class IsPrimeTest : public ::testing::TestWithParam<std::pair<int, bool>> {};

TEST_P(IsPrimeTest, ClassifiesCorrectly) {
    auto [n, expected] = GetParam();
    EXPECT_EQ(is_prime(n), expected) << "n = " << n;     // custom message on failure
}

INSTANTIATE_TEST_SUITE_P(SmallNumbers, IsPrimeTest,
    ::testing::Values(std::pair{0, false}, std::pair{1, false}, std::pair{2, true},
                      std::pair{9, false}, std::pair{97, true}));

// A death test: the code is expected to terminate the process
TEST(ContractsDeathTest, NullArgumentAborts) {
    EXPECT_DEATH(process(nullptr), "must not be null");
}
```

- `EXPECT_*` records a failure and continues; `ASSERT_*` stops the current test. Use `ASSERT_*` when continuing makes no sense (for example before dereferencing a pointer you just checked).
- Link against `GTest::gtest_main` to get a ready-made `main`.
- Useful flags: `--gtest_filter=StackTest.*`, `--gtest_repeat=100`, `--gtest_shuffle`, `--gtest_break_on_failure`.

#### Catch2 (v3)

```cpp
#include <catch2/catch_test_macros.hpp>
#include <catch2/generators/catch_generators.hpp>
#include <catch2/matchers/catch_matchers_floating_point.hpp>
#include <vector>

TEST_CASE("vector grows and shrinks", "[vector]") {
    std::vector<int> v(5);                       // setup: re-run from the top for every SECTION
    REQUIRE(v.size() == 5);

    SECTION("push_back increases the size") {
        v.push_back(1);
        CHECK(v.size() == 6);
    }
    SECTION("clear empties it") {
        v.clear();
        CHECK(v.empty());
    }
}

TEST_CASE("is_prime classifies small numbers", "[math]") {
    auto [n, expected] = GENERATE(table<int, bool>({{2, true}, {9, false}, {97, true}}));
    CAPTURE(n);                                  // printed if the check fails
    CHECK(is_prime(n) == expected);
}

TEST_CASE("errors and floating point") {
    REQUIRE_THROWS_AS(parse_percentage("x"), std::invalid_argument);
    REQUIRE_THAT(0.1 + 0.2, Catch::Matchers::WithinAbs(0.3, 1e-12));
}

SCENARIO("withdrawing money", "[account]") {     // BDD style
    GIVEN("an account with a balance of 100") {
        BankAccount account{"Ada", 100.0};
        WHEN("30 is withdrawn") {
            bool ok = account.withdraw(30);
            THEN("the balance is 70") {
                REQUIRE(ok);
                REQUIRE(account.balance() == 70.0);
            }
        }
    }
}
```

`REQUIRE` aborts the test case on failure; `CHECK` continues. Catch2 decomposes the expression, so a failure prints both sides (`6 == 7`).

### 44.5 Test doubles and dependency injection

Unit tests need to isolate the code under test from slow, non-deterministic or hard-to-control collaborators: clocks, networks, databases, file systems, random numbers. Replace them with **test doubles**.

| Double | What it does |
|--------|--------------|
| **Dummy** | Passed but never used; satisfies a parameter list |
| **Stub** | Returns canned answers |
| **Fake** | A working but simplified implementation (in-memory database, fake clock) |
| **Spy** | A stub that also records how it was called |
| **Mock** | Pre-programmed with expectations and verifies them |

To substitute a double you need a **seam**: the code must receive its dependencies instead of creating them. This is *dependency injection*.

| Injection technique | Mechanism | Trade-off |
|---------------------|-----------|-----------|
| Abstract interface | Constructor takes `Clock&`; virtual calls | Flexible at run time; one indirection |
| Template parameter | `template <typename Clock> class Cache` | Zero overhead; code in headers |
| Callable | Constructor takes `std::function<Time()>` | Light-weight for single functions |
| Link-time substitution | Link a different implementation into the test binary | No code changes; coarse-grained |

A complete example with a hand-written fake:

```cpp
#include <cassert>
#include <chrono>
#include <iostream>
#include <optional>
#include <string>
#include <unordered_map>
#include <utility>

// The seam: production code depends on an abstract clock, not on the system clock
class Clock {
public:
    virtual ~Clock() = default;
    virtual std::chrono::seconds now() const = 0;
};

class SystemClock final : public Clock {            // used in production
public:
    std::chrono::seconds now() const override {
        return std::chrono::duration_cast<std::chrono::seconds>(
            std::chrono::steady_clock::now().time_since_epoch());
    }
};

class FakeClock final : public Clock {              // used in tests: time moves only when told to
public:
    std::chrono::seconds now() const override { return current_; }
    void advance(std::chrono::seconds amount) { current_ += amount; }
private:
    std::chrono::seconds current_{0};
};

// Code under test: a cache whose entries expire
class Cache {
public:
    Cache(const Clock& clock, std::chrono::seconds time_to_live) : clock_{clock}, ttl_{time_to_live} {}

    void put(const std::string& key, std::string value) {
        entries_[key] = Entry{std::move(value), clock_.now() + ttl_};
    }
    std::optional<std::string> get(const std::string& key) const {
        auto it = entries_.find(key);
        if (it == entries_.end() || clock_.now() >= it->second.expires) return std::nullopt;
        return it->second.value;
    }

private:
    struct Entry {
        std::string value;
        std::chrono::seconds expires{};
    };
    const Clock& clock_;
    std::chrono::seconds ttl_;
    std::unordered_map<std::string, Entry> entries_;
};

int main() {
    using namespace std::chrono_literals;

    // Arrange
    FakeClock clock;
    Cache cache{clock, 60s};
    cache.put("user", "ada");

    // Act + Assert: no sleeping, fully deterministic, runs in microseconds
    assert(cache.get("user") == "ada");             // fresh entry
    clock.advance(59s);
    assert(cache.get("user").has_value());          // one second before expiry
    clock.advance(1s);
    assert(!cache.get("user"));                     // exactly at the boundary: expired
    assert(!cache.get("missing"));                  // unknown key

    std::cout << "all cache tests passed\n";
}
```

Without the injected clock this test would need to sleep for a minute and would still be flaky.

#### Mocks with GoogleMock

```cpp
#include <gmock/gmock.h>
#include <gtest/gtest.h>

class Mailer {                                      // the interface the production code depends on
public:
    virtual ~Mailer() = default;
    virtual bool send(const std::string& to, const std::string& body) = 0;
};

class MockMailer : public Mailer {
public:
    MOCK_METHOD(bool, send, (const std::string& to, const std::string& body), (override));
};

using ::testing::_;
using ::testing::HasSubstr;
using ::testing::Return;

TEST(SignupService, SendsWelcomeMailToNewUser) {
    MockMailer mailer;
    EXPECT_CALL(mailer, send("ada@example.com", HasSubstr("Welcome")))
        .Times(1)
        .WillOnce(Return(true));

    SignupService service{mailer};
    EXPECT_TRUE(service.register_user("ada@example.com"));
}   // expectations are verified when the mock is destroyed

TEST(SignupService, ReportsFailureWhenMailCannotBeSent) {
    MockMailer mailer;
    EXPECT_CALL(mailer, send(_, _)).WillOnce(Return(false));

    SignupService service{mailer};
    EXPECT_FALSE(service.register_user("ada@example.com"));
}
```

Prefer fakes and state-based assertions ("the result is X") where you can; reserve mocks for verifying *interactions* that are themselves the requirement ("exactly one e-mail is sent"). Over-mocked tests break on every refactoring.

### 44.6 Designing code to be testable

- **Separate logic from I/O.** Put decisions in pure functions that take values and return values; keep reading files, sockets and clocks in a thin outer layer.
- **Inject dependencies** through constructors; do not reach for globals or singletons inside functions.
- **Keep classes small** with one responsibility; large classes need large setups.
- **Prefer value types** and return values over output parameters and hidden state.
- **Make illegal states unrepresentable** with types (`enum class`, `std::variant`, strong types): what cannot be constructed needs no test.
- **Avoid `static` mutable state**: it leaks between tests and makes order matter.

### 44.7 Property-based testing

Example-based tests check specific inputs. **Property-based tests** state a rule that must hold for *all* inputs and check it against many generated ones. Useful properties:

| Property | Example |
|----------|---------|
| Round trip | `decode(encode(x)) == x`; `parse(to_string(x)) == x` |
| Invariant | A sorted result is ordered and is a permutation of the input |
| Idempotence | `sort(sort(x)) == sort(x)`; `normalize(normalize(p)) == normalize(p)` |
| Oracle | The optimized implementation agrees with a slow, obviously correct one |
| Algebraic law | `a + b == b + a`; `reverse(reverse(v)) == v` |

```cpp
#include <cassert>
#include <iostream>
#include <random>
#include <string>
#include <utility>
#include <vector>

using Runs = std::vector<std::pair<char, int>>;

Runs rle_encode(const std::string& text) {               // "aaab" -> {('a',3), ('b',1)}
    Runs runs;
    for (char c : text) {
        if (!runs.empty() && runs.back().first == c) ++runs.back().second;
        else runs.emplace_back(c, 1);
    }
    return runs;
}

std::string rle_decode(const Runs& runs) {
    std::string text;
    for (auto [c, count] : runs) text.append(static_cast<std::size_t>(count), c);
    return text;
}

int main() {
    // Example-based tests
    assert(rle_encode("").empty());
    assert((rle_encode("aaab") == Runs{{'a', 3}, {'b', 1}}));

    // Property-based tests over 1000 generated inputs
    std::mt19937 rng{12345};                             // fixed seed: any failure is reproducible
    std::uniform_int_distribution<int> length{0, 40};
    std::uniform_int_distribution<int> letter{0, 2};     // tiny alphabet, so runs actually occur

    for (int trial = 0; trial < 1000; ++trial) {
        std::string input;
        for (int i = length(rng); i > 0; --i) input += static_cast<char>('a' + letter(rng));

        Runs encoded = rle_encode(input);
        assert(rle_decode(encoded) == input);                        // round-trip property
        for (std::size_t i = 1; i < encoded.size(); ++i)
            assert(encoded[i - 1].first != encoded[i].first);        // invariant: adjacent runs differ
    }
    std::cout << "all properties hold\n";
}
```

Libraries such as **RapidCheck** add input generators for arbitrary types and *shrinking*, which reduces a failing input to a minimal counter-example:

```cpp
#include <rapidcheck.h>

int main() {
    rc::check("reversing twice gives the original", [](const std::vector<int>& v) {
        auto copy = v;
        std::reverse(copy.begin(), copy.end());
        std::reverse(copy.begin(), copy.end());
        RC_ASSERT(copy == v);
    });
}
```

### 44.8 Fuzz testing

A fuzzer feeds a function millions of mutated inputs, guided by code coverage, looking for crashes, hangs and sanitizer reports. It is the most effective technique for code that parses untrusted data.

```cpp
// fuzz_parse.cpp — libFuzzer entry point
#include <cstddef>
#include <cstdint>
#include <exception>
#include <string>

int parse_percentage(const std::string& text);

extern "C" int LLVMFuzzerTestOneInput(const std::uint8_t* data, std::size_t size) {
    std::string input{reinterpret_cast<const char*>(data), size};
    try {
        (void)parse_percentage(input);
    } catch (const std::exception&) {
        // Documented exceptions are acceptable. Crashes, UB and uncaught exceptions are findings.
    }
    return 0;
}
```

```bash
clang++ -std=c++23 -g -O1 -fsanitize=fuzzer,address,undefined fuzz_parse.cpp parse.cpp -o fuzz_parse
./fuzz_parse corpus/ -max_total_time=60       # crashing inputs are saved as crash-<hash> files
```

Keep the corpus and every crashing input in the repository: they become regression tests. Other fuzzers: AFL++, honggfuzz; Google's FuzzTest combines fuzzing with a property-test style API.

### 44.9 Compile-time tests

Anything `constexpr` can be tested by the compiler. Such tests cannot be skipped, cost nothing at run time, and the compiler must reject undefined behavior during constant evaluation.

```cpp
constexpr int gcd(int a, int b) { return b == 0 ? a : gcd(b, a % b); }

static_assert(gcd(12, 18) == 6);
static_assert(gcd(7, 0) == 7);

// Test type-level properties and concepts
static_assert(std::is_nothrow_move_constructible_v<Buffer>);
static_assert(!std::is_copy_constructible_v<File>);
static_assert(std::regular<Fraction>);
static_assert(!std::invocable<decltype(square), std::string>);     // "this must NOT compile"
static_assert(sizeof(PacketHeader) == 16, "wire format must not change");
```

### 44.10 Code coverage

Coverage shows which code your tests **executed**. It reveals untested code; it does not prove the tested code is correct.

```bash
# GCC + gcov/lcov
g++ -std=c++23 -O0 -g --coverage src/stats.cpp tests/stats_test.cpp -o tests && ./tests
lcov --capture --directory . --output-file coverage.info
genhtml coverage.info --output-directory coverage_html

# Clang + llvm-cov
clang++ -std=c++23 -O0 -g -fprofile-instr-generate -fcoverage-mapping src/stats.cpp tests/stats_test.cpp -o tests
LLVM_PROFILE_FILE=tests.profraw ./tests
llvm-profdata merge -sparse tests.profraw -o tests.profdata
llvm-cov report ./tests -instr-profile=tests.profdata
```

| Metric | Measures |
|--------|----------|
| Line coverage | Lines executed |
| Function coverage | Functions called |
| Branch coverage | Both outcomes of each decision taken |
| MC/DC | Each condition independently affects the decision (safety-critical standards) |

Aim for high branch coverage of logic-heavy code rather than a single global percentage. **Mutation testing** (for example with Mull) goes further: it introduces small bugs into the code and checks that some test fails; a surviving mutant marks a gap in your assertions.

### 44.11 Test-driven development

TDD is a workflow, not a tool:

1. **Red** — write a small test for the next piece of behavior; watch it fail.
2. **Green** — write the simplest code that makes it pass.
3. **Refactor** — clean up code and tests while everything stays green.

The benefits come from the short loop: the tests exist, the code is testable by construction, and the interface is designed from the caller's side. Even without strict TDD, write a failing test *first* whenever you fix a bug, so the fix is proven and the bug stays fixed.

### 44.12 Testing concurrent code

- Run the suite under **ThreadSanitizer**; it finds races even when the test passes.
- Make timing explicit: inject clocks and executors; use `std::latch` / `std::barrier` to line threads up instead of `sleep`.
- Stress: run the same test many times (`--gtest_repeat=1000`, `ctest --repeat until-fail:100`) with more threads than cores.
- Test the single-threaded logic separately from the synchronization.

### 44.13 Benchmarks

```cpp
#include <benchmark/benchmark.h>
#include <vector>

static void BM_PushBack(benchmark::State& state) {
    for (auto _ : state) {                                   // the library decides the iteration count
        std::vector<int> v;
        for (int i = 0; i < state.range(0); ++i) v.push_back(i);
        benchmark::DoNotOptimize(v.data());                  // keep the optimizer from deleting the work
    }
    state.SetComplexityN(state.range(0));
}
BENCHMARK(BM_PushBack)->RangeMultiplier(8)->Range(8, 8 << 12)->Complexity();

BENCHMARK_MAIN();
```

Benchmark optimized builds, on a quiet machine, and compare distributions rather than single runs.

### 44.14 Wiring tests into the build and CI

```cmake
# tests/CMakeLists.txt
include(FetchContent)
FetchContent_Declare(googletest
    GIT_REPOSITORY https://github.com/google/googletest.git
    GIT_TAG v1.17.0)                             # pin a release tag
FetchContent_MakeAvailable(googletest)

add_executable(unit_tests stats_test.cpp)
target_link_libraries(unit_tests PRIVATE mylib GTest::gtest_main GTest::gmock)

include(GoogleTest)
gtest_discover_tests(unit_tests)                 # registers every TEST with CTest
```

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug -DCMAKE_CXX_FLAGS="-fsanitize=address,undefined"
cmake --build build -j
ctest --test-dir build --output-on-failure -j 8
```

A minimal continuous-integration job (GitHub Actions) that builds and tests with two compilers under sanitizers:

```yaml
name: ci
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        compiler: [g++, clang++]
    steps:
      - uses: actions/checkout@v4
      - run: cmake -S . -B build -DCMAKE_CXX_COMPILER=${{ matrix.compiler }} -DCMAKE_BUILD_TYPE=Debug -DCMAKE_CXX_FLAGS="-fsanitize=address,undefined"
      - run: cmake --build build -j
      - run: ctest --test-dir build --output-on-failure
```

### 44.15 Testing guidelines

- Run tests on every commit; a red build is fixed before anything else.
- Keep unit tests fast enough to run constantly (the whole suite in seconds).
- One reason to fail per test; a failure message should tell you what broke without a debugger.
- No test may depend on another test, on execution order, on the current time, on the network or on random seeds it does not control.
- Treat **flaky tests** as bugs: find the non-determinism and remove it.
- Test code is real code: keep it readable, remove duplication with fixtures and helpers, review it.
- Run the suite under ASan/UBSan and TSan in CI, with at least two compilers.
- Every fixed bug gets a regression test.

---

## 45. Best Practices and Common Pitfalls

### Do

- **Follow the Rule of Zero.** Compose classes from members that manage themselves.
- **Use RAII for every resource.** No naked `new` / `delete`.
- **Prefer `std::unique_ptr`**; use `std::shared_ptr` only for real shared ownership.
- **Initialize everything**, preferably with `{}`.
- **Be `const`-correct**; use `constexpr` where possible.
- **Prefer standard containers and algorithms** to hand-written loops and data structures.
- **Pass cheap types by value, expensive ones by `const&`**, sequences as `std::span` / `std::string_view`.
- **Use `enum class`, `nullptr`, `override`, `explicit`, `[[nodiscard]]`.**
- **Express intent in types**: `optional` for "maybe", `expected` for "value or error", `variant` for "one of".
- **Constrain templates with concepts.**
- **Compile with warnings as errors** and run sanitizers and tests in CI.
- **Keep functions short** and interfaces small.
- **Measure before optimizing.**

### Do not

- Write `using namespace std;` in headers.
- Use C-style casts, C arrays, `malloc`/`free`, `printf`-style varargs, or macros where language features exist.
- Return references, pointers or views to local variables or temporaries.
- Call virtual functions from constructors or destructors.
- Throw from destructors.
- Write `return std::move(local);`.
- Compare signed with unsigned values, or floating-point values with `==`.
- Ignore compiler warnings.
- Hold a lock while calling unknown code.
- Rely on the order of evaluation of function arguments.

### Frequent bugs and their fixes

| Bug | Symptom | Fix |
|-----|---------|-----|
| Missing virtual destructor | Leak or crash when deleting through a base pointer | `virtual ~Base() = default;` |
| Object slicing | Derived behavior disappears | Pass polymorphic objects by reference or pointer |
| Dangling reference or view | Garbage values, crashes | Return by value; do not store views of temporaries |
| Iterator invalidation | Crash after `push_back` / `erase` in a loop | Use indices, `erase` return value, `std::erase_if` |
| `map[key]` in a lookup | Unintended insertions | `find`, `contains`, `at` |
| Signed/unsigned mix | Loop never ends, wrong comparison | `std::ssize`, `std::cmp_less`, consistent types |
| `for (auto x : big_container)` | Silent copies | `const auto&` |
| Uninitialized member | Random behavior | Default member initializers |
| Self-assignment in `operator=` | Use after free | Copy-and-swap, or check `this != &other` |
| Forgetting `noexcept` on move | `vector` copies instead of moving | `noexcept` move operations |
| Static initialization order | Crash before `main` | Function-local statics, `constinit` |
| Data race | Rare, unreproducible failures | Mutex or atomic; TSan |
| Deadlock | Program hangs | `std::scoped_lock`; consistent lock order |
| Most vexing parse | `Widget w();` declares a function | `Widget w;` or `Widget w{};` |
| Narrowing conversion | Silent truncation | Brace initialization; `-Wconversion` |
| Integer division | `1 / 2 == 0` | Cast one operand to `double` |

---

## 46. Learning Resources

**References**

- cppreference.com — the standard reference for the language and library.
- C++ Core Guidelines (isocpp.github.io/CppCoreGuidelines) — rules and rationale maintained by Bjarne Stroustrup and Herb Sutter.
- isocpp.org — news, the FAQ and standardization status.
- Compiler support tables on cppreference for C++20, C++23 and C++26.

**Books**

| Level | Title | Author |
|-------|-------|--------|
| Beginner | *Programming: Principles and Practice Using C++* | Bjarne Stroustrup |
| Beginner | *C++ Primer* | Lippman, Lajoie, Moo |
| Overview | *A Tour of C++* | Bjarne Stroustrup |
| Intermediate | *Effective Modern C++* | Scott Meyers |
| Intermediate | *Professional C++* | Marc Gregoire |
| Intermediate | *C++ Software Design* | Klaus Iglberger |
| Advanced | *C++ Templates: The Complete Guide* | Vandevoorde, Josuttis, Gregor |
| Advanced | *C++ Concurrency in Action* | Anthony Williams |
| Advanced | *C++20 – The Complete Guide* | Nicolai Josuttis |
| Testing | *Modern C++ Programming with Test-Driven Development* | Jeff Langr |

**Tools to keep open**

- Compiler Explorer (godbolt.org) — try any compiler and see the generated assembly.
- C++ Insights (cppinsights.io) — see what the compiler makes of lambdas, range-for, coroutines and templates.
- Quick Bench (quick-bench.com) — online micro-benchmarks.

**Talks and community**

- CppCon, C++Now, Meeting C++ and ACCU conference recordings.
- learncpp.com for a structured beginner tutorial.

---

# Part X — Further Topics

## 47. Overload Resolution and Argument-Dependent Lookup

When you write `f(x)`, the compiler has to decide *which* `f` you mean. Knowing the rules explains many surprising compile errors — and some surprising programs that compile.

### The process

1. **Name lookup** collects every declaration of `f` that is visible, plus those found by argument-dependent lookup (below).
2. **Template argument deduction** turns each function template into a candidate, or drops it if deduction fails or its constraints are not satisfied.
3. **Viability**: a candidate stays only if the argument count fits and every argument can be converted to its parameter type.
4. **Ranking**: for each argument, the candidates' conversions are compared. The winner must be at least as good as every other candidate on every argument and strictly better on at least one.
5. If no single candidate wins, the call is **ambiguous** and does not compile. Access control and `= delete` are checked only *after* the winner is chosen.

### How conversions are ranked

| Rank (best first) | Conversions | Examples |
|-------------------|-------------|----------|
| 1. Exact match | Identity, array-to-pointer, function-to-pointer, adding `const` | `int` → `int`, `char[3]` → `const char*`, `int` → `const int&` |
| 2. Promotion | Small integer types to `int`; `float` to `double` | `char` → `int`, `bool` → `int`, `float` → `double` |
| 3. Conversion | Other built-in conversions | `int` → `double`, `double` → `int`, `long` → `int`, pointer → `bool`, derived → base |
| 4. User-defined conversion | A converting constructor or conversion operator (at most one) | `const char*` → `std::string` |
| 5. Ellipsis | Matching a C-style `...` parameter | `printf`-style functions |

### Tie-breakers when the conversions are equally good

| Rule | Effect |
|------|--------|
| Ordinary function beats a template specialization | `void f(int)` wins over `template <class T> void f(T)` for `f(1)` |
| More specialized template wins | `f(T*)` beats `f(T)` for a pointer argument |
| More constrained template wins | `f(std::integral auto)` beats `f(auto)` for an `int` |
| Reference binding | An rvalue prefers `T&&` to `const T&`; a non-const lvalue prefers `T&` to `const T&` |

Return types and default arguments play no part in choosing an overload.

```cpp
#include <concepts>
#include <iostream>
#include <string>
#include <type_traits>
#include <utility>

// ---- 1. Ranking of conversions ----
void show(int)         { std::cout << "show(int)\n"; }
void show(double)      { std::cout << "show(double)\n"; }
void show(const char*) { std::cout << "show(const char*)\n"; }
void show(std::string) { std::cout << "show(std::string)\n"; }

// ---- 2. A classic trap ----
void report(bool)               { std::cout << "report(bool)\n"; }
void report(const std::string&) { std::cout << "report(std::string)\n"; }

// ---- 3. Reference binding ----
void receive(int&)       { std::cout << "receive(int&): modifiable lvalue\n"; }
void receive(const int&) { std::cout << "receive(const int&): const lvalue\n"; }
void receive(int&&)      { std::cout << "receive(int&&): rvalue\n"; }

// ---- 4. Templates versus ordinary functions ----
void pick(int)                     { std::cout << "pick(int): ordinary function\n"; }
template <typename T> void pick(T) { std::cout << "pick(T): template\n"; }

// ---- 5. Forwarding constructors are greedy ----
struct Greedy {
    Greedy() = default;
    Greedy(const Greedy&) { std::cout << "Greedy: copy constructor\n"; }
    template <typename T> Greedy(T&&) { std::cout << "Greedy: forwarding constructor\n"; }
};

struct Polite {
    Polite() = default;
    Polite(const Polite&) { std::cout << "Polite: copy constructor\n"; }
    template <typename T>
        requires (!std::same_as<std::remove_cvref_t<T>, Polite>)     // step aside for copies
    Polite(T&&) { std::cout << "Polite: forwarding constructor\n"; }
};

// ---- 6. Deleted overloads and name hiding ----
void set_ratio(double) { std::cout << "set_ratio(double)\n"; }
void set_ratio(int) = delete;                  // forbid accidental integers

struct Base { void run(int) { std::cout << "Base::run(int)\n"; } };
struct Hiding : Base {
    void run(const std::string&) { std::cout << "Hiding::run(string)\n"; }     // hides Base::run
};
struct Exposing : Base {
    using Base::run;                           // bring the base overloads back into scope
    void run(const std::string&) { std::cout << "Exposing::run(string)\n"; }
};

int main() {
    show(42);                  // exact match
    show(3.14);                // exact match
    show('a');                 // promotion char -> int beats conversion char -> double
    show(3.14f);               // promotion float -> double beats conversion float -> int
    show("hi");                // array-to-pointer (exact) beats the user-defined conversion to std::string
    show(std::string{"hi"});
    // show(10L);              // error: ambiguous. long -> int and long -> double are both "conversions"

    report("text");            // surprise: const char* -> bool is a built-in conversion, so it wins
    report(std::string{"text"});

    int x = 1;
    const int cx = 2;
    receive(x);
    receive(cx);
    receive(3);
    receive(std::move(x));

    pick(1);                   // equal conversions: the ordinary function wins
    pick(1.5);                 // the template is an exact match (T = double); pick(int) needs a conversion
    pick('c');                 // the template is exact (T = char); pick(int) needs a promotion
    pick<>(1);                 // empty <> restricts the call to templates

    Greedy g1;
    Greedy g2{g1};             // forwarding constructor: T = Greedy& is a better match than const Greedy&
    const Greedy g3{};
    Greedy g4{g3};             // copy constructor
    Polite p1;
    Polite p2{p1};             // copy constructor
    Polite p3{42};             // forwarding constructor

    set_ratio(0.5);
    // set_ratio(1);           // error: use of deleted function 'void set_ratio(int)'

    Exposing e;
    e.run(1);                  // Base::run(int)
    e.run("job");              // Exposing::run(string)
    // Hiding{}.run(1);        // error: lookup stops in Hiding, so Base::run(int) is never considered
}
```

**Lessons**

- Avoid overloading on `bool` together with string or pointer types; a string literal will pick `bool`.
- Avoid overload sets that mix integer and floating-point parameters unless every combination is intended.
- A constructor or function taking a forwarding reference `T&&` matches almost anything, often better than the overload you expected. Constrain it.
- A function declared in a derived class **hides** all base-class functions of the same name. Use `using Base::name;`.
- `= delete` an overload to turn an unwanted implicit conversion into a compile error.

### Argument-dependent lookup (ADL)

For an **unqualified** call such as `f(x)`, the compiler also searches the namespaces associated with the argument types: the namespace of each argument's class, of its base classes and of its template arguments. This is why `std::cout << value` and `a + b` work for types in namespaces without any `using`.

```cpp
#include <cmath>
#include <concepts>
#include <iostream>
#include <utility>

namespace geo {
    struct Point { double x, y; };

    double norm(const Point& p) { return std::sqrt(p.x * p.x + p.y * p.y); }

    std::ostream& operator<<(std::ostream& os, const Point& p) {
        return os << '(' << p.x << ", " << p.y << ')';
    }

    void swap(Point& a, Point& b) noexcept {            // this type's own swap
        std::cout << "[geo::swap] ";
        std::swap(a.x, b.x);
        std::swap(a.y, b.y);
    }
}

namespace money {
    class Amount {
    public:
        explicit Amount(long cents) : cents_{cents} {}

        // Hidden friends: defined inside the class, so they are found ONLY through ADL
        friend Amount operator+(Amount a, Amount b) { return Amount{a.cents_ + b.cents_}; }
        friend bool operator==(Amount, Amount) = default;
        friend std::ostream& operator<<(std::ostream& os, Amount a) {
            return os << a.cents_ / 100 << '.' << (a.cents_ % 100 < 10 ? "0" : "") << a.cents_ % 100;
        }

    private:
        long cents_;
    };
}

// Generic code: the "swap two-step" lets a type's own swap be found
template <typename T>
void exchange_values(T& a, T& b) {
    using std::swap;           // make std::swap a candidate...
    swap(a, b);                // ...and let ADL add candidates from T's namespace
}

int main() {
    geo::Point p{3, 4}, q{0, 0};

    std::cout << norm(p) << '\n';          // no geo:: needed: found because p is a geo::Point
    std::cout << p << '\n';                // operator<< is found the same way
    // std::cout << (norm)(p);             // parentheses switch ADL off: 'norm' was not declared

    exchange_values(p, q);                 // geo::swap
    std::cout << p << ' ' << q << '\n';
    int a = 1, b = 2;
    exchange_values(a, b);                 // std::swap
    std::cout << a << ' ' << b << '\n';

    std::ranges::swap(p, q);               // C++20: does the two-step for you
    std::cout << p << '\n';

    money::Amount price{1999}, shipping{501};
    std::cout << price + shipping << ' ' << std::boolalpha
              << (price + shipping == money::Amount{2500}) << '\n';
}
```

**Working with ADL**

- Put a type's free functions and operators **in the same namespace as the type**. That is what makes them part of its interface.
- Prefer **hidden friends** for operators: they keep overload sets small, speed up compilation and are immune to unwanted implicit conversions on unrelated types.
- For customization points, either write the two-step (`using std::swap; swap(a, b);`) or call the `std::ranges` version (`std::ranges::swap`, `std::ranges::begin`, …), which does it for you.
- ADL can pick up functions you did not intend: an unqualified `distance(a, b)` on standard iterators finds `std::distance`. **Qualify calls** (`mylib::distance(a, b)`) when you want exactly one function.
- ADL is skipped when the name is qualified, parenthesized, or refers to a variable or function object. The algorithms in `std::ranges` are function objects for exactly this reason.
- Inside templates, unqualified calls with dependent arguments are resolved at instantiation and can find overloads through ADL that were declared after the template.

---

## 48. Writing Custom Iterators and Ranges

A type is a **range** if `begin()` and `end()` work on it (as members, or as free functions found by ADL). That is all a range-based `for` loop needs:

```cpp
for (auto&& element : range) body;

// is translated by the compiler into roughly:
{
    auto&& r = range;
    auto first = r.begin();            // or begin(r)
    auto last  = r.end();              // may be a different type from `first` (C++17)
    for (; first != last; ++first) {
        auto&& element = *first;
        body;
    }
}
```

There are four ways to make your own type iterable, from least to most work.

### Option 1 to 3: delegate, yield, or write an adaptor

```cpp
#include <generator>
#include <iostream>
#include <memory>
#include <ranges>
#include <string>
#include <utility>
#include <vector>

// ---- 1. Delegate: expose the iterators of a member container ----
class Playlist {
public:
    void add(std::string title) { titles_.push_back(std::move(title)); }
    auto begin() const { return titles_.begin(); }
    auto end() const { return titles_.end(); }
private:
    std::vector<std::string> titles_;
};

// ---- 2. Coroutine (C++23): traverse a tree without writing an iterator class ----
struct TreeNode {
    int value;
    std::unique_ptr<TreeNode> left, right;
};

std::unique_ptr<TreeNode> node(int value, std::unique_ptr<TreeNode> left = nullptr,
                               std::unique_ptr<TreeNode> right = nullptr) {
    return std::make_unique<TreeNode>(value, std::move(left), std::move(right));
}

std::generator<int> in_order(const TreeNode* n) {
    if (!n) co_return;
    co_yield std::ranges::elements_of(in_order(n->left.get()));     // yield a whole sub-sequence
    co_yield n->value;
    co_yield std::ranges::elements_of(in_order(n->right.get()));
}

// ---- 3. A custom pipeable adaptor (C++23): usable as `range | sum` ----
struct SumFn : std::ranges::range_adaptor_closure<SumFn> {
    template <std::ranges::input_range R>
    constexpr auto operator()(R&& range) const {
        std::ranges::range_value_t<R> total{};
        for (auto&& x : range) total += x;
        return total;
    }
};
inline constexpr SumFn sum;

int main() {
    Playlist playlist;
    playlist.add("Blue in Green");
    playlist.add("So What");
    for (const auto& title : playlist) std::cout << title << " | ";
    std::cout << std::ranges::size(playlist) << " titles\n";

    auto root = node(4, node(2, node(1), node(3)), node(6, node(5), node(7)));
    for (int v : in_order(root.get())) std::cout << v << ' ';                     // 1 2 3 4 5 6 7
    std::cout << '\n';

    std::cout << (in_order(root.get()) | sum) << ' '                              // 28
              << (std::views::iota(1, 5) | std::views::transform([](int n) { return n * n; }) | sum)
              << '\n';                                                            // 30
}
```

Delegation is right whenever your class wraps a standard container. A coroutine is right when the traversal has state that is awkward to store in an iterator (trees, graphs, parsers).

### Option 4: write the iterator

An iterator class declares a few member types and provides the operations for its category. Since C++20 the standard checks these with concepts, so you can verify your work with `static_assert`.

| Concept | What the iterator must provide (in addition to the row above) |
|---------|----------------------------------------------------------------|
| `std::input_iterator` | `difference_type`, `value_type`, `*it`, `++it`, `it++`. Single pass |
| `std::forward_iterator` | Default constructor, copyable, `==`, multi-pass guarantee, `it++` returns the old iterator |
| `std::bidirectional_iterator` | `--it`, `it--` |
| `std::random_access_iterator` | `+=`, `-=`, `it + n`, `n + it`, `it - n`, `it - it`, `it[n]`, `<`, `>`, `<=`, `>=` |
| `std::contiguous_iterator` | Elements are adjacent in memory; `iterator_concept` is `std::contiguous_iterator_tag` |

#### A forward iterator for a linked list, with `iterator` and `const_iterator`

One class template with a `bool` parameter produces both iterator types and avoids duplicating the code.

```cpp
#include <algorithm>
#include <cctype>
#include <cstddef>
#include <iostream>
#include <iterator>
#include <memory>
#include <ranges>
#include <string>
#include <type_traits>
#include <utility>

template <typename T>
class ForwardList {
    struct Node {
        T value;
        std::unique_ptr<Node> next;
    };

    template <bool IsConst>
    class Iterator {
    public:
        using iterator_concept  = std::forward_iterator_tag;
        using iterator_category = std::forward_iterator_tag;      // for pre-C++20 algorithms
        using difference_type   = std::ptrdiff_t;
        using value_type        = T;
        using reference         = std::conditional_t<IsConst, const T&, T&>;
        using pointer           = std::conditional_t<IsConst, const T*, T*>;

        Iterator() = default;                                     // the end iterator
        explicit Iterator(Node* node) : node_{node} {}

        template <bool OtherConst>
            requires (IsConst && !OtherConst)                     // iterator -> const_iterator only
        Iterator(const Iterator<OtherConst>& other) : node_{other.node_} {}

        reference operator*() const { return node_->value; }
        pointer operator->() const { return &node_->value; }

        Iterator& operator++() {                                  // prefix
            node_ = node_->next.get();
            return *this;
        }
        Iterator operator++(int) {                                // postfix
            Iterator old = *this;
            ++*this;
            return old;
        }

        bool operator==(const Iterator&) const = default;         // != is generated from ==

    private:
        template <bool> friend class Iterator;
        Node* node_ = nullptr;
    };

public:
    using iterator       = Iterator<false>;
    using const_iterator = Iterator<true>;

    void push_front(T value) {
        head_ = std::make_unique<Node>(std::move(value), std::move(head_));
        ++size_;
    }

    iterator begin() { return iterator{head_.get()}; }
    iterator end() { return iterator{}; }
    const_iterator begin() const { return const_iterator{head_.get()}; }
    const_iterator end() const { return const_iterator{}; }
    std::size_t size() const { return size_; }

private:
    std::unique_ptr<Node> head_;
    std::size_t size_ = 0;
};

// Let the compiler check the iterator against the standard's requirements
static_assert(std::forward_iterator<ForwardList<int>::iterator>);
static_assert(std::forward_iterator<ForwardList<int>::const_iterator>);
static_assert(std::ranges::forward_range<ForwardList<int>>);
static_assert(std::ranges::sized_range<ForwardList<int>>);
static_assert(std::convertible_to<ForwardList<int>::iterator, ForwardList<int>::const_iterator>);
static_assert(!std::convertible_to<ForwardList<int>::const_iterator, ForwardList<int>::iterator>);

int main() {
    ForwardList<std::string> names;
    names.push_front("carol");
    names.push_front("bob");
    names.push_front("alice");

    for (const auto& name : names) std::cout << name << ' ';                 // range-based for
    std::cout << '\n';

    for (auto& name : names)                                                 // mutation through iterator
        name[0] = static_cast<char>(std::toupper(static_cast<unsigned char>(name[0])));

    auto it = std::ranges::find(names, "Bob");                               // standard algorithms
    std::cout << (it != names.end() ? *it : "not found") << " has " << it->size() << " letters\n";

    std::cout << std::ranges::distance(names) << ' '
              << std::ranges::count_if(names, [](const std::string& s) { return s.size() > 3; }) << '\n';

    for (auto length : names | std::views::transform([](const std::string& s) { return s.size(); })
                             | std::views::take(2))                          // and views
        std::cout << length << ' ';
    std::cout << '\n';

    const auto& read_only = names;
    ForwardList<std::string>::const_iterator first = read_only.begin();
    // *first = "x";                       // error: a const_iterator yields const std::string&
    std::cout << *first << '\n';
}
```

#### A random-access iterator, a view, and a borrowed range

This range computes its elements instead of storing them, so `operator*` returns by value. Deriving the range from `std::ranges::view_interface` supplies `size()`, `empty()`, `front()`, `back()` and `operator[]` for free.

```cpp
#include <algorithm>
#include <compare>
#include <cstddef>
#include <iostream>
#include <iterator>
#include <ranges>

// The arithmetic progression start, start + step, start + 2*step, ... (count elements)
class Progression : public std::ranges::view_interface<Progression> {
public:
    class Iterator {
    public:
        using iterator_concept  = std::random_access_iterator_tag;   // what C++20 algorithms see
        using iterator_category = std::input_iterator_tag;           // legacy: operator* returns a value
        using difference_type   = std::ptrdiff_t;
        using value_type        = int;

        Iterator() = default;
        Iterator(int start, int step, difference_type index) : start_{start}, step_{step}, index_{index} {}

        int operator*() const { return start_ + step_ * static_cast<int>(index_); }
        int operator[](difference_type n) const { return *(*this + n); }

        Iterator& operator++() { ++index_; return *this; }
        Iterator operator++(int) { auto old = *this; ++index_; return old; }
        Iterator& operator--() { --index_; return *this; }
        Iterator operator--(int) { auto old = *this; --index_; return old; }
        Iterator& operator+=(difference_type n) { index_ += n; return *this; }
        Iterator& operator-=(difference_type n) { index_ -= n; return *this; }

        friend Iterator operator+(Iterator it, difference_type n) { return it += n; }
        friend Iterator operator+(difference_type n, Iterator it) { return it += n; }
        friend Iterator operator-(Iterator it, difference_type n) { return it -= n; }
        friend difference_type operator-(const Iterator& a, const Iterator& b) { return a.index_ - b.index_; }

        friend bool operator==(const Iterator& a, const Iterator& b) { return a.index_ == b.index_; }
        friend auto operator<=>(const Iterator& a, const Iterator& b) { return a.index_ <=> b.index_; }

    private:
        int start_ = 0;
        int step_ = 1;
        difference_type index_ = 0;
    };

    Progression(int start, int step, std::size_t count) : start_{start}, step_{step}, count_{count} {}

    Iterator begin() const { return {start_, step_, 0}; }
    Iterator end() const { return {start_, step_, static_cast<std::ptrdiff_t>(count_)}; }

private:
    int start_, step_;
    std::size_t count_;
};

// The iterators do not point into the Progression object, so they stay valid after it is destroyed
template <>
inline constexpr bool std::ranges::enable_borrowed_range<Progression> = true;

static_assert(std::random_access_iterator<Progression::Iterator>);
static_assert(std::ranges::random_access_range<Progression>);
static_assert(std::ranges::view<Progression>);

int main() {
    Progression evens{0, 2, 10};                                     // 0 2 4 ... 18
    for (int x : evens) std::cout << x << ' ';
    std::cout << '\n';

    // Provided by view_interface
    std::cout << evens.size() << ' ' << evens.front() << ' ' << evens.back() << ' '
              << evens[3] << ' ' << std::boolalpha << evens.empty() << '\n';     // 10 0 18 6 false

    // Random access lets algorithms take their fast paths
    auto it = std::ranges::lower_bound(evens, 7);                    // binary search
    std::cout << *it << " at index " << it - evens.begin() << '\n';  // 8 at index 4

    for (int x : evens | std::views::reverse | std::views::take(3)) std::cout << x << ' ';   // 18 16 14
    std::cout << '\n';

    // Because it is a borrowed range, searching a temporary returns a usable iterator
    auto found = std::ranges::find(Progression{1, 3, 5}, 10);        // 1 4 7 10 13
    std::cout << *found << '\n';
}
```

#### Sentinels: when the end is a condition, not a position

`end()` may return a different type from `begin()`. A **sentinel** only needs to be comparable with the iterator, which suits sequences whose length is not known in advance.

```cpp
#include <algorithm>
#include <cstddef>
#include <iostream>
#include <iterator>
#include <ranges>

// The Collatz sequence: n -> n/2 if even, 3n+1 if odd, until it reaches 1
class Collatz {
public:
    class Iterator {
    public:
        using iterator_concept  = std::forward_iterator_tag;
        using iterator_category = std::input_iterator_tag;
        using difference_type   = std::ptrdiff_t;
        using value_type        = unsigned long;

        Iterator() = default;
        explicit Iterator(unsigned long n) : n_{n} {}

        unsigned long operator*() const { return n_; }
        Iterator& operator++() {
            if (n_ == 1) done_ = true;
            else n_ = (n_ % 2 == 0) ? n_ / 2 : 3 * n_ + 1;
            return *this;
        }
        Iterator operator++(int) { auto old = *this; ++*this; return old; }

        bool operator==(const Iterator&) const = default;
        bool operator==(std::default_sentinel_t) const { return done_; }    // "have we finished?"

    private:
        unsigned long n_ = 1;
        bool done_ = false;
    };

    explicit Collatz(unsigned long start) : start_{start} {}
    Iterator begin() const { return Iterator{start_}; }
    std::default_sentinel_t end() const { return std::default_sentinel; }

private:
    unsigned long start_;
};

static_assert(std::ranges::forward_range<Collatz>);
static_assert(!std::ranges::common_range<Collatz>);        // begin() and end() have different types

int main() {
    for (auto n : Collatz{6}) std::cout << n << ' ';                          // 6 3 10 5 16 8 4 2 1
    std::cout << '\n';

    std::cout << std::ranges::distance(Collatz{27}) << " values, peak "
              << std::ranges::max(Collatz{27}) << '\n';                       // 112 values, peak 9232

    for (auto n : Collatz{7} | std::views::take(5)) std::cout << n << ' ';    // 7 22 11 34 17
    std::cout << '\n';
}
```

### Guidelines and pitfalls

- Try delegation or `std::generator` first; write an iterator class only when you need its category (random access) or its performance.
- **`static_assert` the concept** you intend to model. The error message tells you which operation is missing.
- Provide both `iterator` and `const_iterator`, with a conversion from the former to the latter and never the reverse.
- If `operator*` returns a value instead of a reference, set `iterator_category` to `std::input_iterator_tag` and state the real strength in `iterator_concept`. This is what `std::views::iota` does.
- An iterator must not outlive its range, unless you have marked the range as borrowed and that is really true.
- Classic algorithms (`std::sort(first, last)`) require `begin()` and `end()` to have the same type. Use the `std::ranges` algorithms with sentinels, or adapt with `std::views::common`.
- Do not derive from `std::iterator`; it was deprecated in C++17. Declare the member types directly.
- A `std::unique_ptr`-linked list destroys its nodes recursively; for very long lists, write a destructor that unlinks nodes in a loop.

---

## 49. Regular Expressions

`<regex>` *(C++11)* provides pattern matching on text. The default grammar is ECMAScript (the JavaScript dialect). Write patterns as raw string literals so backslashes need no escaping: `R"(\d+)"`.

| Component | Purpose |
|-----------|---------|
| `std::regex` | A compiled pattern |
| `std::smatch` / `std::cmatch` | Match results for `std::string` / C strings; `m[0]` is the whole match, `m[1]`… are capture groups |
| `std::regex_match` | Does the **entire** string match? |
| `std::regex_search` | Is there a match **anywhere**? Finds the first one |
| `std::regex_replace` | Replace matches; `$1`, `$2` refer to groups, `$&` to the whole match |
| `std::sregex_iterator` | Iterate over all matches |
| `std::sregex_token_iterator` | Iterate over selected groups, or over the text *between* matches (index `-1`) |

```cpp
#include <iostream>
#include <regex>
#include <string>
#include <vector>

int main() {
    // regex_match: the whole string must match; parentheses create capture groups
    const std::regex date_pattern{R"((\d{4})-(\d{2})-(\d{2}))"};
    std::string date = "2026-12-08";
    std::smatch m;
    if (std::regex_match(date, m, date_pattern))
        std::cout << "year=" << m[1] << " month=" << m[2] << " day=" << m[3]
                  << " (" << m.size() - 1 << " groups)\n";
    std::cout << std::boolalpha << std::regex_match("2026-12-08 extra", date_pattern) << '\n';   // false

    // regex_search: the first match anywhere in the string
    std::string log = "error 404 at /index.html, error 500 at /api";
    const std::regex error_pattern{R"(error (\d+) at ([\w/.]+))"};
    if (std::regex_search(log, m, error_pattern))
        std::cout << "first: code " << m[1] << " path " << m[2]
                  << " at position " << m.position(0) << ", rest: '" << m.suffix() << "'\n";

    // Every match: sregex_iterator
    for (std::sregex_iterator it{log.begin(), log.end(), error_pattern}, end; it != end; ++it)
        std::cout << "  code " << (*it)[1] << " path " << (*it)[2] << '\n';

    // regex_replace with group references
    std::cout << std::regex_replace(date, date_pattern, "$3/$2/$1") << '\n';                     // 08/12/2026
    std::cout << std::regex_replace(std::string{"a   b \t c"}, std::regex{R"(\s+)"}, " ") << '\n';   // a b c

    // Splitting: token iterator with index -1 yields the pieces between separators
    std::string csv = "red, green ,blue";
    const std::regex separator{R"(\s*,\s*)"};
    std::vector<std::string> parts{std::sregex_token_iterator{csv.begin(), csv.end(), separator, -1},
                                   std::sregex_token_iterator{}};
    for (const auto& part : parts) std::cout << '[' << part << "] ";
    std::cout << '\n';

    // Flags: case-insensitive matching
    const std::regex greeting{"hello", std::regex::icase};
    std::cout << std::regex_search("Say HELLO", greeting) << '\n';                               // true

    // An invalid pattern throws when the regex is constructed
    try {
        std::regex broken{"(unclosed"};
    } catch (const std::regex_error& e) {
        std::cout << "regex_error: " << e.what() << '\n';
    }
}
```

### ECMAScript syntax in brief

| Pattern | Matches |
|---------|---------|
| `.` | Any character except a newline |
| `\d` `\w` `\s` (and `\D` `\W` `\S`) | Digit, word character, whitespace (and their negations) |
| `[abc]` `[^abc]` `[a-z]` | Character set, negated set, range |
| `*` `+` `?` `{n}` `{n,m}` | Zero or more, one or more, optional, exact and bounded repetition |
| `*?` `+?` | Lazy (shortest) repetition |
| `^` `$` `\b` | Start, end, word boundary |
| `(...)` `(?:...)` | Capturing and non-capturing group |
| `a\|b` | Alternation |
| `(?=...)` `(?!...)` | Positive and negative lookahead |
| `\1` | Back-reference to group 1 |

Flags are passed as the second constructor argument: `std::regex::icase`, `std::regex::optimize`, `std::regex::multiline` *(C++17)*, and alternative grammars such as `std::regex::extended` or `std::regex::awk`.

### Caveats

- **`std::regex` is slow** compared with other engines, and compiling a pattern is expensive. Construct each `std::regex` once (for example as a `static const` object), never inside a loop.
- Match results hold **iterators into the searched string**. Searching a temporary string is rejected at compile time (`std::regex_match(std::string{"x"}, m, re)` is a deleted overload); keep the subject string alive while you use the results.
- Patterns with nested repetition such as `(a+)+b` can take exponential time on some inputs (*catastrophic backtracking*). Never run untrusted patterns, and be careful with untrusted input.
- Very long inputs can exhaust the stack in some implementations, because matching is recursive.
- There is no Unicode awareness: `.` and character classes work on `char` units, not code points. Lookbehind and named groups are not supported.
- For simple tasks, `std::string_view` operations, `std::from_chars` and `std::views::split` are faster and clearer than a regex.

### Alternatives

| Library | Notes |
|---------|-------|
| CTRE (compile-time regular expressions) | The pattern is a template argument and is compiled into code; very fast, errors at compile time |
| RE2 | Guaranteed linear-time matching; safe for untrusted patterns |
| Boost.Regex | The model for `std::regex`, with more features (Perl syntax, Unicode through ICU) |
| PCRE2 | Full Perl-compatible syntax, JIT compilation |

```cpp
// CTRE: the pattern is checked and compiled by the C++ compiler (third-party library)
#include <ctre.hpp>

constexpr bool is_date(std::string_view text) {
    return ctre::match<R"(\d{4}-\d{2}-\d{2})">(text);
}
static_assert(is_date("2026-12-08"));
```

---

# Appendices

## Appendix A: Quick Reference Tables

### Which standard do I need?

| Feature | Standard |
|---------|----------|
| `auto`, lambdas, `nullptr`, range-for, move semantics, smart pointers, `constexpr`, `enum class`, `std::thread` | C++11 |
| Generic lambdas, `make_unique`, digit separators | C++14 |
| Structured bindings, `if constexpr`, `optional`, `variant`, `string_view`, `filesystem`, CTAD, fold expressions | C++17 |
| Concepts, ranges, coroutines, modules, `<=>`, `format`, `span`, `jthread`, `consteval`, designated initializers | C++20 |
| `print`, `expected`, deducing `this`, `generator`, `flat_map`, `mdspan`, `import std`, `ranges::to` | C++23 |
| Reflection, contracts, `std::execution`, pack indexing, `inplace_vector`, `#embed`, hardened library | C++26 |

### Initialization forms

| Syntax | Name | Notes |
|--------|------|-------|
| `T x;` | Default | Built-in types are left uninitialized |
| `T x{};` | Value | Zero for built-ins |
| `T x{a, b};` | Direct list | No narrowing; prefers `initializer_list` constructors |
| `T x(a, b);` | Direct | Allows narrowing |
| `T x = a;` | Copy | Not allowed with `explicit` constructors |
| `T x = {a, b};` | Copy list | |
| `T x{.a = 1, .b = 2};` | Designated *(C++20)* | Aggregates only, in declaration order |

Watch out: `std::vector<int> v{10, 2};` has two elements (10 and 2); `std::vector<int> v(10, 2);` has ten elements equal to 2.

### `const` cheat sheet

| Declaration | Meaning |
|-------------|---------|
| `const int x = 1;` | `x` cannot change |
| `const int* p` | Cannot modify the pointee through `p` |
| `int* const p` | Cannot reseat `p` |
| `const T& r` | Read-only alias; binds to temporaries |
| `void f() const` | Member function does not modify the object |
| `constexpr int x = 1;` | Compile-time constant |
| `consteval int f()` | Must be evaluated at compile time |
| `constinit int x = f();` | Compile-time initialization, mutable afterwards |
| `mutable int m;` | Member modifiable even in `const` functions |

### Smart pointer choice

| Situation | Use |
|-----------|-----|
| One owner | `std::unique_ptr<T>` |
| Several owners, lifetime ends with the last | `std::shared_ptr<T>` |
| Observe a shared object without keeping it alive | `std::weak_ptr<T>` |
| Access without ownership | `T&` or `T*` |
| An owned array | `std::vector<T>` (or `std::unique_ptr<T[]>`) |

### Operator overloading signatures

| Operator | Typical signature |
|----------|-------------------|
| `a == b` | `bool operator==(const T&) const = default;` |
| `a <=> b` | `auto operator<=>(const T&) const = default;` |
| `a += b` | `T& operator+=(const T& rhs);` |
| `a + b` | `friend T operator+(T lhs, const T& rhs) { return lhs += rhs; }` |
| `++a` / `a++` | `T& operator++();` / `T operator++(int);` |
| `a[i]` | `E& operator[](std::size_t);` and a `const` overload |
| `a(args)` | `R operator()(Args...) const;` |
| `os << a` | `friend std::ostream& operator<<(std::ostream&, const T&);` |
| `*a`, `a->m` | `E& operator*() const;`, `E* operator->() const;` |
| Conversion | `explicit operator bool() const;` |

### Common headers

| Header | Contents |
|--------|----------|
| `<iostream>`, `<fstream>`, `<sstream>`, `<print>`, `<format>` | I/O and formatting |
| `<string>`, `<string_view>`, `<charconv>` | Text |
| `<vector>`, `<array>`, `<deque>`, `<list>`, `<map>`, `<set>`, `<unordered_map>`, `<unordered_set>`, `<span>` | Containers and views |
| `<algorithm>`, `<numeric>`, `<ranges>`, `<iterator>` | Algorithms |
| `<memory>`, `<memory_resource>`, `<new>` | Memory |
| `<utility>`, `<tuple>`, `<optional>`, `<variant>`, `<any>`, `<expected>`, `<functional>` | Vocabulary types |
| `<type_traits>`, `<concepts>`, `<limits>`, `<bit>`, `<cstdint>` | Types and metaprogramming |
| `<thread>`, `<mutex>`, `<shared_mutex>`, `<condition_variable>`, `<atomic>`, `<future>`, `<stop_token>`, `<latch>`, `<semaphore>` | Concurrency |
| `<chrono>`, `<random>`, `<filesystem>`, `<cmath>`, `<numbers>` | Time, randomness, files, math |
| `<stdexcept>`, `<exception>`, `<system_error>`, `<cassert>`, `<source_location>`, `<stacktrace>` | Errors and diagnostics |
| `<coroutine>`, `<generator>` | Coroutines |

### Compiler flag cheat sheet (GCC / Clang)

| Goal | Flags |
|------|-------|
| Development | `-std=c++23 -Wall -Wextra -Wpedantic -g -O0` |
| Find memory bugs and UB | `-fsanitize=address,undefined -fno-omit-frame-pointer -g -O1` |
| Find data races | `-fsanitize=thread -g -O1` |
| Checked standard library | `-D_GLIBCXX_ASSERTIONS` (libstdc++), libc++ hardening modes |
| Release | `-O2 -DNDEBUG` (optionally `-flto -march=native`) |
| Coverage | `--coverage -O0 -g` |
| Strict | `-Werror -Wshadow -Wconversion -Wsign-conversion -Wold-style-cast -Wnon-virtual-dtor` |

---

## Appendix B: Glossary

| Term | Meaning |
|------|---------|
| **ABI** | Application Binary Interface: the binary-level contract (layout, calling convention, name mangling) between compiled units |
| **ADL** | Argument-Dependent Lookup: unqualified function names are also looked up in the namespaces of their arguments |
| **Aggregate** | A class or array with no user-declared constructors, private members or virtual functions; can be brace-initialized member by member |
| **Copy elision / RVO / NRVO** | Constructing a returned object directly in the caller's storage, with no copy or move |
| **CRTP** | Curiously Recurring Template Pattern: `class D : Base<D>` |
| **CTAD** | Class Template Argument Deduction: `std::pair p{1, 2.0};` |
| **Dangling** | A pointer, reference or view to an object whose lifetime has ended |
| **EBO** | Empty Base Optimization |
| **Forwarding reference** | `T&&` where `T` is deduced; binds to lvalues and rvalues |
| **Functor** | An object with `operator()` |
| **Instantiation** | Generating concrete code from a template |
| **Invariant** | A condition that always holds for a valid object |
| **Linkage** | Whether a name refers to the same entity across translation units |
| **lvalue / rvalue** | An expression with identity / an expression whose resources may be taken |
| **ODR** | One Definition Rule |
| **PIMPL** | Pointer to implementation |
| **POD / trivial / standard-layout** | Categories of simple types that are compatible with C and safe to `memcpy` |
| **RAII** | Resource Acquisition Is Initialization |
| **RTTI** | Run-Time Type Information: `dynamic_cast`, `typeid` |
| **SBO / SSO** | Small Buffer / Small String Optimization |
| **SFINAE** | Substitution Failure Is Not An Error: an invalid template substitution removes the overload instead of failing compilation |
| **Slicing** | Losing the derived part when copying into a base object |
| **STL** | Standard Template Library: containers, iterators, algorithms |
| **Translation unit** | A source file after preprocessing |
| **Type erasure** | Hiding a concrete type behind a uniform interface (`std::function`, `std::any`) |
| **UB** | Undefined Behavior |
| **Vtable** | Table of virtual function pointers used for dynamic dispatch |

---

*End of guide.*
