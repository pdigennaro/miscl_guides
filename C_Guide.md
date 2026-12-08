# The Complete Guide to C

*From first program to modern C23 — fundamentals, advanced techniques, testing, and tooling.*

> **How to use this guide.** Parts I–II teach the language from the ground up. Part III covers the hard, advanced material. Part IV explains modern C (C99 → C23). Part V is about working like a professional: debugging, testing, systems and embedded programming. Part VI goes deeper into specialized topics (algorithms, allocators, lock-free code, networking, SIMD, linking, Windows), and Appendix A has exercises with solutions. Every complete program can be compiled as shown in [Chapter 2](#2-toolchain-and-compilation). Examples that need C23 are marked **(C23)**.

---

## Table of Contents

**Part I — Fundamentals**

1. [Introduction and History](#1-introduction-and-history)
2. [Toolchain and Compilation](#2-toolchain-and-compilation)
3. [Program Structure](#3-program-structure)
4. [Data Types](#4-data-types)
5. [Variables, Constants, and Storage](#5-variables-constants-and-storage)
6. [Operators and Expressions](#6-operators-and-expressions)
7. [Control Flow](#7-control-flow)
8. [Functions](#8-functions)

**Part II — Core Building Blocks**

9. [Arrays](#9-arrays)
10. [Strings](#10-strings)
11. [Pointers](#11-pointers)
12. [Structs, Unions, and Enums](#12-structs-unions-and-enums)
13. [Dynamic Memory](#13-dynamic-memory)
14. [Input and Output](#14-input-and-output)
15. [The Preprocessor](#15-the-preprocessor)
16. [Multi-File Projects and Build Systems](#16-multi-file-projects-and-build-systems)
17. [Standard Library Tour](#17-standard-library-tour)

**Part III — Advanced C**

18. [Undefined Behavior](#18-undefined-behavior)
19. [Memory Model and Object Representation](#19-memory-model-and-object-representation)
20. [Data Structures and Design Patterns](#20-data-structures-and-design-patterns)
21. [Type-Generic Programming](#21-type-generic-programming)
22. [Bit Manipulation](#22-bit-manipulation)
23. [Floating-Point Arithmetic](#23-floating-point-arithmetic)
24. [Error Handling Strategies](#24-error-handling-strategies)
25. [Concurrency](#25-concurrency)
26. [Performance and Optimization](#26-performance-and-optimization)
27. [Security and Defensive Programming](#27-security-and-defensive-programming)

**Part IV — Modern C**

28. [C99, C11, and C17 in Review](#28-c99-c11-and-c17-in-review)
29. [C23](#29-c23)
30. [Beyond C23](#30-beyond-c23)

**Part V — Professional Practice**

31. [Debugging and Tooling](#31-debugging-and-tooling)
32. [Testing](#32-testing)
33. [Systems Programming with POSIX](#33-systems-programming-with-posix)
34. [Embedded and Freestanding C](#34-embedded-and-freestanding-c)
35. [Interoperability](#35-interoperability)
36. [Style and Best Practices](#36-style-and-best-practices)
37. [Common Pitfalls](#37-common-pitfalls)

**Part VI — Going Further**

38. [Algorithms and Data Structures](#38-algorithms-and-data-structures)
39. [Custom Memory Allocators](#39-custom-memory-allocators)
40. [Wide Characters, Unicode, and Locales](#40-wide-characters-unicode-and-locales)
41. [Lock-Free Programming and Memory Ordering](#41-lock-free-programming-and-memory-ordering)
42. [Networking and More POSIX](#42-networking-and-more-posix)
43. [SIMD, Builtins, and Inline Assembly](#43-simd-builtins-and-inline-assembly)
44. [Linking Internals](#44-linking-internals)
45. [Compiler Extensions](#45-compiler-extensions)
46. [C on Windows](#46-c-on-windows)
47. [More Build Tooling](#47-more-build-tooling)
48. [Niche Corners of the Language](#48-niche-corners-of-the-language)

**Appendices**

- [Appendix A. Exercises](#appendix-a-exercises)
- [Appendix B. Cheat Sheets](#appendix-b-cheat-sheets)
- [Appendix C. Further Reading](#appendix-c-further-reading)

---

# Part I — Fundamentals

## 1. Introduction and History

C is a small, statically typed, compiled, procedural language created by **Dennis Ritchie** at Bell Labs in the early 1970s to write the Unix operating system. It gives you direct access to memory, compiles to fast native code, and runs on everything from 8-bit microcontrollers to supercomputers. Operating system kernels (Linux, Windows, macOS), databases (SQLite, PostgreSQL), language runtimes (CPython, Lua, Ruby), and most embedded firmware are written in C.

### Why learn C

- **It is the lingua franca of systems.** Nearly every language can call C, and most platform APIs are C APIs.
- **It teaches how computers work.** Memory, addresses, the stack, the heap and data layout are all visible.
- **It is small.** The core language can be learned completely; the difficulty lies in using it *correctly*.
- **It is fast and predictable.** There is no hidden allocation, garbage collection, or runtime.

### The trade-off

C trusts the programmer. It does not check array bounds, does not manage memory for you, and leaves many errors as *undefined behavior* ([Chapter 18](#18-undefined-behavior)). Writing good C means building habits and using tools that catch what the language does not.

### Standards timeline

| Standard | Year | `__STDC_VERSION__` | Highlights |
|---|---|---|---|
| K&R C | 1978 | — | Described in *The C Programming Language*, 1st ed. |
| C89 / C90 (ANSI C) | 1989/1990 | *(undefined)* | First standard: prototypes, `void`, `const`, standard library |
| C95 (Amendment 1) | 1995 | `199409L` | Wide characters, `<iso646.h>`, digraphs |
| C99 | 1999 | `199901L` | `//` comments, `long long`, `<stdint.h>`, `_Bool`, VLAs, designated initializers, `inline`, `restrict` |
| C11 | 2011 | `201112L` | `_Generic`, `_Static_assert`, threads, atomics, anonymous structs/unions, `_Alignas` |
| C17 / C18 | 2018 | `201710L` | Defect fixes only, no new features |
| C23 | 2024 | `202311L` | `nullptr`, `constexpr`, `typeof`, `auto`, `[[attributes]]`, `bool` as keyword, `#embed`, `_BitInt`, binary literals |

You can check which standard your compiler is using:

```c
#include <stdio.h>

int main(void)
{
#ifdef __STDC_VERSION__
    printf("__STDC_VERSION__ = %ldL\n", __STDC_VERSION__);
#else
    printf("C89/C90\n");
#endif
    return 0;
}
```

---

## 2. Toolchain and Compilation

### Compilers

| Compiler | Platforms | Notes |
|---|---|---|
| **GCC** | Linux, macOS, Windows (MinGW-w64), embedded | The reference open-source compiler |
| **Clang/LLVM** | Linux, macOS (default), Windows | Excellent diagnostics and sanitizers |
| **MSVC** | Windows | Good C11/C17 support; some features differ (no VLAs) |
| **TinyCC, cproc, chibicc** | Various | Small compilers, useful for learning |

### Your first build

```sh
gcc -std=c23 -Wall -Wextra -Wpedantic -g hello.c -o hello
./hello
```

Older compilers spell the C23 flag `-std=c2x`. For C17 use `-std=c17`.

### Flags worth knowing

| Flag | Meaning |
|---|---|
| `-std=c17`, `-std=c23` | Select the language standard (`gnu17`/`gnu23` add GNU extensions) |
| `-Wall -Wextra` | Enable the most useful warnings — **always** use these |
| `-Wpedantic` | Warn about non-standard extensions |
| `-Werror` | Treat warnings as errors (good in CI) |
| `-Wshadow -Wconversion -Wstrict-prototypes` | Extra warnings worth enabling in new code |
| `-g` | Emit debug information |
| `-O0`, `-O1`, `-O2`, `-O3`, `-Os`, `-Og` | Optimization level (`-Og` is "optimize but stay debuggable") |
| `-fsanitize=address,undefined` | Instrument the program to detect memory errors and UB at run time |
| `-c` | Compile to an object file, do not link |
| `-o name` | Output file name |
| `-I dir`, `-L dir`, `-l name` | Header search path, library search path, link library `libname` |
| `-D NAME=value` | Define a macro on the command line |
| `-pthread` | Enable thread support |
| `-lm` | Link the math library (needed on Linux for `<math.h>` functions) |

A good default while developing:

```sh
gcc -std=c23 -Wall -Wextra -Wpedantic -Wshadow -g -Og \
    -fsanitize=address,undefined prog.c -o prog
```

### The four stages of compilation

```text
 hello.c ──► [Preprocessor] ──► hello.i ──► [Compiler] ──► hello.s
                                                             │
 hello  ◄── [Linker] ◄── hello.o ◄── [Assembler] ◄───────────┘
              ▲
              └── libc, other .o files, libraries
```

| Stage | What happens | See the output with |
|---|---|---|
| Preprocessing | `#include` expansion, macro replacement, conditional compilation | `gcc -E hello.c` |
| Compilation | C is translated to assembly | `gcc -S hello.c` |
| Assembly | Assembly becomes machine code in an object file | `gcc -c hello.c` |
| Linking | Object files and libraries are combined into an executable | `gcc hello.o -o hello` |

Understanding these stages explains most error messages: a *syntax error* comes from the compiler, an *undefined reference* comes from the linker.

---

## 3. Program Structure

```c
/* hello.c — the classic first program */
#include <stdio.h>              // preprocessor directive: include a header

int main(void)                  // execution starts in main
{
    printf("Hello, World!\n");  // a statement; ends with ;
    return 0;                   // 0 means success to the operating system
}
```

Key points:

- **`#include <stdio.h>`** pastes in declarations for the standard I/O functions.
- **`main`** is the entry point. The two standard signatures are `int main(void)` and `int main(int argc, char *argv[])`.
- **Statements** end with `;`. **Blocks** are wrapped in `{ }`.
- **Return value** of `main` is the process exit status: `0` or `EXIT_SUCCESS` for success, `EXIT_FAILURE` for failure (both in `<stdlib.h>`). Falling off the end of `main` is the same as `return 0;` (since C99).

### Comments

```c
/* Block comment:
   may span several lines, but does not nest. */

// Line comment (C99 and later).
```

### Identifiers and keywords

Identifiers consist of letters, digits and underscores and must not start with a digit. They are case-sensitive. Avoid names starting with an underscore followed by a capital letter or another underscore (`_Foo`, `__foo`): they are reserved for the implementation.

Keywords (C23):

```text
alignas     alignof     auto        bool        break       case
char        const       constexpr   continue    default     do
double      else        enum        extern      false       float
for         goto        if          inline      int         long
nullptr     register    restrict    return      short       signed
sizeof      static      static_assert  struct   switch      thread_local
true        typedef     typeof      typeof_unqual  union    unsigned
void        volatile    while
_Atomic     _BitInt     _Complex    _Decimal32  _Decimal64  _Decimal128
_Generic    _Imaginary  _Noreturn
```

Before C23, `bool`, `true`, `false`, `alignas`, `alignof`, `static_assert` and `thread_local` were macros from headers (`<stdbool.h>`, `<stdalign.h>`, `<assert.h>`, `<threads.h>`) mapping to `_Bool`, `_Alignas`, `_Alignof`, `_Static_assert`, `_Thread_local`.

### A slightly larger program

```c
#include <stdio.h>

#define PI 3.14159265358979323846   /* macro constant */

static double circle_area(double r);   /* function declaration (prototype) */

int main(void)
{
    double radius = 0.0;

    printf("Radius: ");
    if (scanf("%lf", &radius) != 1) {          /* always check input */
        fprintf(stderr, "Invalid input\n");
        return 1;
    }

    printf("Area = %.3f\n", circle_area(radius));
    return 0;
}

static double circle_area(double r)             /* function definition */
{
    return PI * r * r;
}
```

---

## 4. Data Types

C has a small set of built-in types. Their exact sizes are *implementation-defined*; the standard only guarantees minimums.

### Integer types

| Type | Minimum width | Typical (64-bit Linux/macOS, LP64) | Typical (64-bit Windows, LLP64) | `printf` |
|---|---|---|---|---|
| `char` | 8 bits | 8 | 8 | `%c` / `%hhd` |
| `short` | 16 | 16 | 16 | `%hd` |
| `int` | 16 | 32 | 32 | `%d` |
| `long` | 32 | **64** | **32** | `%ld` |
| `long long` | 64 | 64 | 64 | `%lld` |
| `size_t` | 16 | 64 | 64 | `%zu` |

Each has an `unsigned` variant (`%u`, `%lu`, `%llu`, `%hhu`…).

Important details:

- `char` is a distinct type from both `signed char` and `unsigned char`, and whether plain `char` is signed is implementation-defined (signed on x86, unsigned on ARM Linux).
- `sizeof(char)` is always 1 by definition. A byte has `CHAR_BIT` bits (8 on every mainstream platform).
- Unsigned arithmetic wraps around modulo 2ⁿ. **Signed overflow is undefined behavior.**
- Since C23, signed integers are required to use two's complement representation.

### Fixed-width integers — `<stdint.h>`

When the size matters (file formats, protocols, hardware), use exact-width types:

| Type | Meaning |
|---|---|
| `int8_t`, `int16_t`, `int32_t`, `int64_t` | Exactly N bits, signed |
| `uint8_t`, `uint16_t`, `uint32_t`, `uint64_t` | Exactly N bits, unsigned |
| `int_least32_t`, `int_fast32_t` | At least N bits: smallest / fastest |
| `intmax_t`, `uintmax_t` | Widest integer type |
| `intptr_t`, `uintptr_t` | Integer able to hold a pointer |
| `size_t` (`<stddef.h>`) | Unsigned type for sizes and array indices |
| `ptrdiff_t` (`<stddef.h>`) | Signed type for pointer differences |

Print them with the macros from `<inttypes.h>`:

```c
#include <float.h>
#include <inttypes.h>
#include <limits.h>
#include <stdint.h>
#include <stdio.h>

int main(void)
{
    printf("char:      %zu byte,  %d..%d\n", sizeof(char), CHAR_MIN, CHAR_MAX);
    printf("int:       %zu bytes, %d..%d\n", sizeof(int), INT_MIN, INT_MAX);
    printf("long:      %zu bytes, %ld..%ld\n", sizeof(long), LONG_MIN, LONG_MAX);
    printf("long long: %zu bytes, %lld..%lld\n",
           sizeof(long long), LLONG_MIN, LLONG_MAX);
    printf("float:     %zu bytes, %d digits, max %e\n",
           sizeof(float), FLT_DIG, FLT_MAX);
    printf("double:    %zu bytes, %d digits, max %e\n",
           sizeof(double), DBL_DIG, DBL_MAX);

    int32_t  a = INT32_MAX;
    uint64_t b = UINT64_MAX;
    printf("int32_t max  = %" PRId32 "\n", a);
    printf("uint64_t max = %" PRIu64 "\n", b);
    printf("uint64_t hex = %" PRIx64 "\n", b);
    return 0;
}
```

### Floating-point types

| Type | Typical format | Precision | `printf` | `scanf` |
|---|---|---|---|---|
| `float` | IEEE 754 binary32 | ~7 decimal digits | `%f` | `%f` |
| `double` | IEEE 754 binary64 | ~15–16 digits | `%f` | `%lf` |
| `long double` | 80-bit (x86), 128-bit, or same as `double` (MSVC) | varies | `%Lf` | `%Lf` |

Use `double` unless you have a reason not to. See [Chapter 23](#23-floating-point-arithmetic).

### Boolean

```c
#include <stdbool.h>   /* not needed in C23, where bool/true/false are keywords */

bool done = false;
bool big  = 42;        /* any non-zero value converts to true (1) */
```

In conditions, zero is false and anything else is true. Comparison and logical operators yield `int` values `0` or `1`.

### `void`

`void` means "no value": a function returning nothing, a function taking no parameters (`int f(void)`), or a generic pointer (`void *`).

### Literals

```c
42          /* int */                 42u         /* unsigned int */
42L         /* long */                42LL        /* long long */
42ULL       /* unsigned long long */  0x2A        /* hexadecimal */
052         /* octal (leading 0!) */  0b101010    /* binary — C23 */
1'000'000   /* digit separators — C23 */

3.14        /* double */              3.14f       /* float */
3.14L       /* long double */         1.5e-3      /* 0.0015 */
0x1.8p1     /* hex float: 1.5 × 2¹ = 3.0 */

'A'         /* character constant — has type int! */
'\n' '\t' '\\' '\'' '\"' '\0' '\x41' '\101'   /* escapes */

"hello"     /* string literal: char[6] including the terminating '\0' */
"con" "cat" /* adjacent string literals are concatenated */
u8"UTF-8"   L"wide"   u"UTF-16"   U"UTF-32"   /* encoding prefixes */
```

> **Pitfall:** `010` is octal and equals 8, not 10.

### Type conversions and casts

```c
int    i = 7;
double d = i;            /* implicit conversion int → double: 7.0 */
int    t = 3.99;         /* implicit double → int truncates toward zero: 3 */
double q = (double)i / 2;/* explicit cast: 3.5 (without it: 7 / 2 == 3) */
```

Conversions that lose information (double → int, long → int, signed ↔ unsigned) compile silently unless you enable `-Wconversion`.

### `sizeof` and `typedef`

```c
size_t n = sizeof(int);          /* size of a type, in bytes */
int arr[10];
size_t len = sizeof arr / sizeof arr[0];   /* number of elements: 10 */

typedef unsigned char byte;      /* typedef creates an alias, not a new type */
typedef int (*compare_fn)(const void *, const void *);
```

`sizeof` is evaluated at compile time (except for variable-length arrays) and yields a `size_t`.

---

## 5. Variables, Constants, and Storage

### Declaration and initialization

```c
int count;               /* declared, NOT initialized: value is indeterminate */
int total = 0;           /* declared and initialized */
int x = 1, y = 2, z;     /* several at once (z uninitialized) */
double values[3] = {1.0, 2.0, 3.0};
```

> **Rule:** reading an uninitialized automatic variable is a bug. Initialize at the point of declaration and declare variables where they are first needed (allowed since C99).

### Constants

```c
const double TAX_RATE = 0.22;        /* read-only object; has an address */
#define BUFFER_SIZE 1024             /* macro: textual replacement, no type */
enum { MAX_USERS = 100 };            /* true integer constant expression */
constexpr int MAX_PATH_LEN = 4096;   /* C23: typed compile-time constant */
```

In C (unlike C++), a `const int` is **not** a constant expression: before C23 you cannot use it for a `case` label or a static array size. Use `enum`, `#define`, or C23 `constexpr` for that.

### Scope

| Scope | Where the name is visible |
|---|---|
| **Block scope** | From declaration to the closing `}` of the enclosing block |
| **File scope** | From declaration to the end of the translation unit |
| **Function prototype scope** | Parameter names inside a prototype |
| **Function scope** | Labels (for `goto`) — visible throughout the function |

Inner declarations *shadow* outer ones (`-Wshadow` warns about this):

```c
#include <stdio.h>

int value = 1;                    /* file scope */

int main(void)
{
    int value = 2;                /* shadows the global */
    {
        int value = 3;            /* shadows the outer local */
        printf("%d\n", value);    /* 3 */
    }
    printf("%d\n", value);        /* 2 */
    return 0;
}
```

### Storage duration and linkage

| Storage duration | Created / destroyed | Examples | Default initial value |
|---|---|---|---|
| **Automatic** | Block entry / block exit | Local variables | Indeterminate |
| **Static** | Program start / program end | Globals, `static` locals | Zero |
| **Thread** | Thread start / thread end | `thread_local` variables | Zero |
| **Allocated** | `malloc` / `free` | Heap objects | Indeterminate (`calloc`: zero) |

| Linkage | Meaning | How |
|---|---|---|
| **External** | Same entity across all translation units | Default for file-scope functions/variables; `extern` |
| **Internal** | Private to one translation unit | `static` at file scope |
| **None** | Unique to its scope | Local variables, parameters |

### Storage-class specifiers

```c
#include <stdio.h>

static int call_count;             /* file scope + static: internal linkage, starts at 0 */
extern int shared_from_elsewhere;  /* declaration only; defined in another file */

static int next_id(void)           /* function private to this file */
{
    static int id = 0;             /* local + static: keeps its value between calls */
    call_count++;
    return ++id;
}

int main(void)
{
    printf("%d ", next_id());      /* 1 */
    printf("%d ", next_id());      /* 2 */
    printf("%d\n", next_id());     /* 3 */
    printf("calls: %d\n", call_count);   /* calls: 3 */
    return 0;
}
```

- `auto` — the default for locals; historically never written. (C23 repurposes it for type inference.)
- `register` — a hint, mostly ignored today; you cannot take the address of a `register` variable.
- `static` — two meanings: *static storage duration* for locals, *internal linkage* at file scope.
- `extern` — declares something defined elsewhere.
- `thread_local` (C11: `_Thread_local`) — one instance per thread.

### Type qualifiers

| Qualifier | Meaning |
|---|---|
| `const` | The object may not be modified through this name |
| `volatile` | The value can change outside the program's control (hardware register, signal handler); every access must really happen |
| `restrict` | (Pointers only) promise that this pointer is the only way to access the pointed-to object in this scope — enables optimization |
| `_Atomic` | Accesses are atomic with respect to other threads |

---

## 6. Operators and Expressions

### Arithmetic

```c
int a = 17, b = 5;
a + b    /* 22 */      a - b   /* 12 */     a * b   /* 85 */
a / b    /* 3  — integer division truncates toward zero */
a % b    /* 2  — remainder; sign follows the dividend: -17 % 5 == -2 */
(double)a / b   /* 3.4 */

a++  /* post-increment: value is old a, then a becomes 18 */
++a  /* pre-increment: a is incremented first, value is the new a */
```

Division or remainder by zero is undefined behavior for integers.

### Relational and logical

```c
a == b   a != b   a < b   a <= b   a > b   a >= b    /* result: int 0 or 1 */
!x       x && y   x || y
```

`&&` and `||` **short-circuit**: the right operand is evaluated only if needed. This idiom depends on it:

```c
if (p != NULL && p->count > 0) { /* safe: p->count is not evaluated when p is NULL */ }
```

### Bitwise

```c
x & y    /* AND */        x | y    /* OR */       x ^ y   /* XOR */
~x       /* NOT */        x << n   /* shift left */   x >> n  /* shift right */
```

See [Chapter 22](#22-bit-manipulation) for techniques and pitfalls.

### Assignment, conditional, comma

```c
x = 5;             /* assignment is an expression whose value is 5 */
x += 3;  x -= 3;  x *= 2;  x /= 2;  x %= 3;  x <<= 1;  x >>= 1;  x &= m;  x |= m;  x ^= m;
a = b = c = 0;     /* right-associative */

int max = (a > b) ? a : b;        /* conditional (ternary) operator */

for (i = 0, j = n - 1; i < j; i++, j--) { }   /* comma operator */
```

### Precedence and associativity

| Level | Operators | Associativity |
|---|---|---|
| 1 (highest) | `()` call, `[]`, `.`, `->`, postfix `++` `--`, compound literal `(T){…}` | left → right |
| 2 | prefix `++` `--`, unary `+` `-`, `!`, `~`, cast `(T)`, `*` deref, `&` address-of, `sizeof`, `alignof` | right → left |
| 3 | `*` `/` `%` | left → right |
| 4 | `+` `-` | left → right |
| 5 | `<<` `>>` | left → right |
| 6 | `<` `<=` `>` `>=` | left → right |
| 7 | `==` `!=` | left → right |
| 8 | `&` | left → right |
| 9 | `^` | left → right |
| 10 | `\|` | left → right |
| 11 | `&&` | left → right |
| 12 | `\|\|` | left → right |
| 13 | `?:` | right → left |
| 14 | `=` `+=` `-=` `*=` `/=` `%=` `<<=` `>>=` `&=` `^=` `\|=` | right → left |
| 15 (lowest) | `,` | left → right |

Classic precedence traps:

```c
if (flags & MASK == 0)      /* WRONG: parsed as flags & (MASK == 0) */
if ((flags & MASK) == 0)    /* right */

*p++        /* is *(p++): dereference, then advance the pointer */
(*p)++      /* increments the pointed-to value */

a << 2 + 1  /* is a << 3 */
```

When in doubt, add parentheses.

### Order of evaluation

Precedence decides how operands are *grouped*, not the order in which they are *evaluated*. Except for `&&`, `||`, `?:` and `,`, the order of evaluation of operands and of function arguments is unspecified.

```c
printf("%d %d\n", f(), g());   /* f or g may be called first */
i = i++ + 1;                   /* UNDEFINED: i modified twice without sequencing */
a[i] = i++;                    /* UNDEFINED */
```

### Implicit conversions you must know

**Integer promotions.** In expressions, any type narrower than `int` (`char`, `short`, bit-fields, `bool`) is converted to `int` first.

**Usual arithmetic conversions.** When a binary operator has operands of different types, both are converted to a common type: if either is floating-point, the wider floating type; otherwise the integer type of higher rank, and **if signed meets unsigned of the same rank, the signed operand is converted to unsigned**.

```c
#include <stdio.h>

int main(void)
{
    unsigned char a = 200, b = 100;
    int sum = a + b;                 /* both promoted to int: 300, no wrap */
    printf("%d\n", sum);             /* 300 */

    unsigned char c = a + b;         /* 300 converted back to 8 bits: 44 */
    printf("%d\n", c);               /* 44 */

    int      neg = -1;
    unsigned one = 1;
    if (neg < one)                   /* neg converted to unsigned: 4294967295 */
        puts("-1 < 1u");
    else
        puts("-1 > 1u  (surprise!)");   /* this branch runs */

    printf("%d\n", 7 / 2);           /* 3 */
    printf("%f\n", 7 / 2.0);         /* 3.500000 */
    return 0;
}
```

---

## 7. Control Flow

### `if` / `else`

```c
if (score >= 90) {
    grade = 'A';
} else if (score >= 80) {
    grade = 'B';
} else {
    grade = 'C';
}
```

Always use braces, even for single statements; it prevents the "dangling else" and "goto fail" class of bugs.

> **Pitfall:** `if (x = 5)` assigns and is always true. You meant `==`. Compilers warn with `-Wall`.

### `switch`

```c
#include <stdio.h>

static const char *day_type(int day)   /* 1 = Monday … 7 = Sunday */
{
    switch (day) {
    case 1:
    case 2:
    case 3:
    case 4:
    case 5:                 /* several labels share one body */
        return "weekday";
    case 6:
    case 7:
        return "weekend";
    default:
        return "invalid";
    }
}

int main(void)
{
    for (int d = 0; d <= 7; d++)
        printf("%d: %s\n", d, day_type(d));
    return 0;
}
```

- The controlling expression must be an integer type; `case` labels must be integer constant expressions.
- Execution **falls through** to the next case unless you write `break` (or `return`). Mark intentional fall-through with a comment, or with the C23 attribute `[[fallthrough]];`.
- Always include a `default`.

### Loops

```c
/* while: test first */
int n = 5;
while (n > 0) {
    printf("%d ", n);
    n--;
}

/* do-while: body runs at least once */
int choice;
do {
    printf("Enter 1-3: ");
} while (scanf("%d", &choice) == 1 && (choice < 1 || choice > 3));

/* for: init; condition; step */
for (int i = 0; i < 10; i++) {
    printf("%d ", i);
}

/* infinite loops */
for (;;) { /* ... */ }
while (1) { /* ... */ }
```

### `break`, `continue`, `goto`

```c
#include <stdio.h>

int main(void)
{
    /* print odd numbers below 20, stop at the first multiple of 13 */
    for (int i = 1; i < 20; i++) {
        if (i % 2 == 0)
            continue;          /* skip to the next iteration */
        if (i % 13 == 0)
            break;             /* leave the loop */
        printf("%d ", i);
    }
    putchar('\n');             /* 1 3 5 7 9 11 */

    /* goto: leave nested loops */
    int grid[3][3] = {{1, 2, 3}, {4, -1, 6}, {7, 8, 9}};
    for (int r = 0; r < 3; r++) {
        for (int c = 0; c < 3; c++) {
            if (grid[r][c] < 0) {
                printf("negative at (%d,%d)\n", r, c);
                goto done;
            }
        }
    }
done:
    return 0;
}
```

`goto` has two respectable uses in C: breaking out of nested loops and centralized cleanup on error ([Chapter 24](#24-error-handling-strategies)). Jumping *backward* or into blocks makes code hard to follow — avoid it.

### Example: FizzBuzz and a prime sieve

```c
#include <stdbool.h>
#include <stdio.h>

int main(void)
{
    for (int i = 1; i <= 15; i++) {
        if (i % 15 == 0)      puts("FizzBuzz");
        else if (i % 3 == 0)  puts("Fizz");
        else if (i % 5 == 0)  puts("Buzz");
        else                  printf("%d\n", i);
    }

    enum { LIMIT = 50 };
    bool composite[LIMIT + 1] = {false};
    for (int p = 2; p <= LIMIT; p++) {
        if (composite[p])
            continue;
        printf("%d ", p);
        for (int m = p * p; m <= LIMIT; m += p)
            composite[m] = true;
    }
    putchar('\n');
    return 0;
}
```

---

## 8. Functions

### Declaration, definition, call

```c
#include <stdio.h>

int add(int a, int b);            /* declaration (prototype): tells the compiler the type */

int main(void)
{
    printf("%d\n", add(2, 3));    /* call */
    return 0;
}

int add(int a, int b)             /* definition: provides the body */
{
    return a + b;
}
```

A function must be declared before it is called. Prototypes normally live in header files.

> **`f()` vs `f(void)`.** Before C23, `int f();` declared a function with *unspecified* parameters, disabling argument checking. Write `int f(void)` for "no parameters". In C23 the two are equivalent.

### Arguments are passed by value

The function receives *copies*. To let a function modify the caller's variable, pass its address:

```c
#include <stdio.h>

static void swap_wrong(int a, int b)   /* modifies copies only */
{
    int t = a; a = b; b = t;
}

static void swap(int *a, int *b)       /* modifies the caller's objects */
{
    int t = *a;
    *a = *b;
    *b = t;
}

int main(void)
{
    int x = 1, y = 2;
    swap_wrong(x, y);
    printf("%d %d\n", x, y);   /* 1 2 */
    swap(&x, &y);
    printf("%d %d\n", x, y);   /* 2 1 */
    return 0;
}
```

Arrays are the apparent exception: an array argument *decays* to a pointer to its first element, so the function can modify the caller's array — and does **not** know its length:

```c
#include <stddef.h>
#include <stdio.h>

static double mean(const double *values, size_t count)   /* length passed separately */
{
    if (count == 0)
        return 0.0;
    double sum = 0.0;
    for (size_t i = 0; i < count; i++)
        sum += values[i];
    return sum / (double)count;
}

int main(void)
{
    double data[] = {2.0, 4.0, 9.0};
    printf("%.2f\n", mean(data, sizeof data / sizeof data[0]));   /* 5.00 */
    return 0;
}
```

### Returning multiple values

Use output parameters, or return a struct:

```c
#include <stdbool.h>
#include <stdio.h>

typedef struct {
    int quot;
    int rem;
} DivResult;

static bool divide(int a, int b, DivResult *out)   /* status + out-parameter */
{
    if (b == 0)
        return false;
    out->quot = a / b;
    out->rem  = a % b;
    return true;
}

static DivResult divide_unchecked(int a, int b)    /* struct returned by value */
{
    return (DivResult){ .quot = a / b, .rem = a % b };
}

int main(void)
{
    DivResult r;
    if (divide(17, 5, &r))
        printf("%d r %d\n", r.quot, r.rem);        /* 3 r 2 */

    DivResult s = divide_unchecked(20, 6);
    printf("%d r %d\n", s.quot, s.rem);            /* 3 r 2 */
    return 0;
}
```

### Recursion

```c
#include <stdio.h>

static unsigned long long factorial(unsigned n)
{
    return n <= 1 ? 1 : n * factorial(n - 1);
}

static int gcd(int a, int b)                /* Euclid */
{
    return b == 0 ? a : gcd(b, a % b);
}

static void hanoi(int n, char from, char to, char via)
{
    if (n == 0)
        return;
    hanoi(n - 1, from, via, to);
    printf("move disk %d: %c -> %c\n", n, from, to);
    hanoi(n - 1, via, to, from);
}

int main(void)
{
    printf("10! = %llu\n", factorial(10));   /* 3628800 */
    printf("gcd(48, 18) = %d\n", gcd(48, 18)); /* 6 */
    hanoi(2, 'A', 'C', 'B');
    return 0;
}
```

Each call uses stack space; deep recursion can overflow the stack. C does not guarantee tail-call optimization.

### `static` and `inline` functions

```c
static int helper(int x) { return x * 2; }   /* visible only in this file */

static inline int square(int x) { return x * x; }   /* small function, typically in a header */
```

`static inline` in a header is the simple, portable way to provide small functions without macro pitfalls.

### Functions that do not return

```c
#include <stdio.h>
#include <stdlib.h>

[[noreturn]] static void die(const char *msg)     /* C23; C11 spells it _Noreturn */
{
    fprintf(stderr, "fatal: %s\n", msg);
    exit(EXIT_FAILURE);
}

int main(int argc, char *argv[])
{
    (void)argv;
    if (argc > 5)
        die("too many arguments");
    puts("ok");
    return 0;
}
```

### Variadic functions

```c
#include <stdarg.h>
#include <stdio.h>

static double average(int count, ...)
{
    va_list ap;
    va_start(ap, count);
    double sum = 0.0;
    for (int i = 0; i < count; i++)
        sum += va_arg(ap, double);     /* you must know the type of each argument */
    va_end(ap);
    return count > 0 ? sum / count : 0.0;
}

/* A printf-like wrapper: forward the va_list to the v* family */
static void log_msg(const char *level, const char *fmt, ...)
{
    va_list ap;
    va_start(ap, fmt);
    fprintf(stderr, "[%s] ", level);
    vfprintf(stderr, fmt, ap);
    fputc('\n', stderr);
    va_end(ap);
}

int main(void)
{
    printf("%.2f\n", average(3, 1.0, 2.0, 3.0));    /* 2.00 */
    log_msg("INFO", "loaded %d items from %s", 42, "data.bin");
    return 0;
}
```

Variadic arguments undergo *default argument promotions*: `float` → `double`, `char`/`short` → `int`. There is no type checking, so a mismatch is undefined behavior. With GCC/Clang, annotate printf-like functions with `__attribute__((format(printf, 2, 3)))` to get format checking.

### Function pointers

A function's name converts to a pointer to it. Function pointers enable callbacks, dispatch tables and plug-in behavior.

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

static double add(double a, double b) { return a + b; }
static double sub(double a, double b) { return a - b; }
static double mul(double a, double b) { return a * b; }
static double dvd(double a, double b) { return a / b; }

typedef double (*binary_op)(double, double);     /* typedef makes it readable */

static const struct {
    char      symbol;
    binary_op fn;
} OPS[] = {
    {'+', add}, {'-', sub}, {'*', mul}, {'/', dvd},
};

/* qsort callback: compare two ints */
static int cmp_int(const void *pa, const void *pb)
{
    int a = *(const int *)pa;
    int b = *(const int *)pb;
    return (a > b) - (a < b);         /* avoids the overflow of a - b */
}

/* qsort callback: compare two strings held in an array of char* */
static int cmp_str(const void *pa, const void *pb)
{
    const char *const *a = pa;
    const char *const *b = pb;
    return strcmp(*a, *b);
}

int main(void)
{
    for (size_t i = 0; i < sizeof OPS / sizeof OPS[0]; i++)
        printf("8 %c 2 = %g\n", OPS[i].symbol, OPS[i].fn(8, 2));

    int nums[] = {42, 7, -3, 19, 0};
    size_t n = sizeof nums / sizeof nums[0];
    qsort(nums, n, sizeof nums[0], cmp_int);
    for (size_t i = 0; i < n; i++)
        printf("%d ", nums[i]);                /* -3 0 7 19 42 */
    putchar('\n');

    const char *names[] = {"pear", "apple", "fig"};
    qsort(names, 3, sizeof names[0], cmp_str);
    printf("%s %s %s\n", names[0], names[1], names[2]);   /* apple fig pear */
    return 0;
}
```

### Command-line arguments

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(int argc, char *argv[])
{
    /* argv[0] is the program name; argv[argc] is a null pointer */
    int verbose = 0;
    long total = 0;

    for (int i = 1; i < argc; i++) {
        if (strcmp(argv[i], "-v") == 0) {
            verbose = 1;
        } else {
            char *end;
            long v = strtol(argv[i], &end, 10);
            if (*end != '\0') {
                fprintf(stderr, "%s: not a number: %s\n", argv[0], argv[i]);
                return EXIT_FAILURE;
            }
            total += v;
        }
    }
    if (verbose)
        printf("summed %d arguments\n", argc - 1);
    printf("%ld\n", total);
    return EXIT_SUCCESS;
}
```

```sh
$ ./sum -v 10 20 12
summed 4 arguments
42
```

---

# Part II — Core Building Blocks

## 9. Arrays

An array is a fixed-size, contiguous sequence of elements of one type.

### Declaring and initializing

```c
int a[5];                         /* 5 ints, uninitialized if local */
int b[5] = {1, 2, 3};             /* remaining elements are zero: 1 2 3 0 0 */
int c[]  = {10, 20, 30};          /* size deduced: 3 */
int d[5] = {0};                   /* all zeros */
int e[5] = {};                    /* all zeros — C23 (and a common extension) */
int f[10] = {[0] = 1, [9] = 100}; /* designated initializers (C99) */
```

Indices run from `0` to `n - 1`. **C performs no bounds checking**; reading or writing out of range is undefined behavior.

```c
#include <stdio.h>

#define ARRAY_LEN(a) (sizeof(a) / sizeof((a)[0]))

int main(void)
{
    int scores[] = {72, 95, 88, 61, 79};
    size_t n = ARRAY_LEN(scores);

    int max = scores[0], sum = 0;
    for (size_t i = 0; i < n; i++) {
        if (scores[i] > max)
            max = scores[i];
        sum += scores[i];
    }
    printf("n=%zu max=%d avg=%.1f\n", n, max, (double)sum / (double)n);
    return 0;
}
```

> **Pitfall:** `ARRAY_LEN` only works on real arrays. Inside a function that received the array as a parameter, `sizeof` gives the size of a *pointer*.

### Arrays and functions

In a parameter list, `int a[]`, `int a[10]` and `int *a` all mean exactly `int *a`. Pass the length explicitly:

```c
#include <stddef.h>
#include <stdio.h>

static void reverse(int *a, size_t n)
{
    for (size_t i = 0, j = n; i + 1 < j; i++) {
        j--;
        int t = a[i];
        a[i] = a[j];
        a[j] = t;
    }
}

/* C99: 'static' promises the caller passes at least 3 elements */
static int sum3(const int v[static 3])
{
    return v[0] + v[1] + v[2];
}

int main(void)
{
    int a[] = {1, 2, 3, 4, 5};
    reverse(a, 5);
    for (size_t i = 0; i < 5; i++)
        printf("%d ", a[i]);              /* 5 4 3 2 1 */
    printf("\n%d\n", sum3(a));            /* 12 */
    return 0;
}
```

Arrays cannot be assigned (`a = b;` is an error) or returned from functions. Copy with a loop or `memcpy`, or wrap the array in a struct.

### Multidimensional arrays

A 2-D array is an array of arrays, stored row by row (row-major order):

```c
#include <stdio.h>

#define ROWS 2
#define COLS 3

static void print_matrix(int m[][COLS], int rows)   /* all dims but the first are required */
{
    for (int r = 0; r < rows; r++) {
        for (int c = 0; c < COLS; c++)
            printf("%3d", m[r][c]);
        putchar('\n');
    }
}

int main(void)
{
    int m[ROWS][COLS] = {
        {1, 2, 3},
        {4, 5, 6},
    };
    print_matrix(m, ROWS);
    printf("sizeof m = %zu bytes\n", sizeof m);   /* 2*3*sizeof(int) */
    return 0;
}
```

### Variable-length arrays (VLAs)

C99 lets the size of a local array be a run-time value:

```c
#include <stddef.h>
#include <stdio.h>

/* VLA *parameters* are the useful part: true 2-D indexing with run-time sizes */
static double trace(size_t n, double m[n][n])
{
    double t = 0.0;
    for (size_t i = 0; i < n; i++)
        t += m[i][i];
    return t;
}

int main(void)
{
    size_t n = 3;
    double m[n][n];                          /* VLA on the stack */
    for (size_t i = 0; i < n; i++)
        for (size_t j = 0; j < n; j++)
            m[i][j] = (i == j) ? 2.0 : 0.0;
    printf("%.1f\n", trace(n, m));           /* 6.0 */
    return 0;
}
```

Caveats: a VLA whose size comes from untrusted input can overflow the stack with no way to detect failure; VLAs cannot be initialized with `= {…}` (before C23's `= {}`); they are optional in C11 and later (`__STDC_NO_VLA__`) and unsupported by MSVC. Prefer `malloc` for large or unbounded sizes. *Variably-modified types* (like the parameter `double m[n][n]` above) are safe and are mandatory in C23.

---

## 10. Strings

C has no string type. A **string** is an array of `char` terminated by a null byte `'\0'`.

```c
char s1[] = "hello";          /* modifiable array of 6 chars: h e l l o \0 */
char s2[10] = "hi";           /* 'h' 'i' '\0' then zeros */
const char *s3 = "hello";     /* pointer to a string literal: do NOT modify */
char s4[] = {'h', 'i', '\0'}; /* same as "hi" */
```

- `sizeof s1` is 6 (storage), `strlen(s1)` is 5 (characters before the terminator).
- Modifying a string literal is undefined behavior; always point at literals with `const char *`.
- A buffer for a string of length *n* needs *n + 1* bytes.

### `<string.h>` essentials

| Function | Purpose | Notes |
|---|---|---|
| `strlen(s)` | Length, excluding `'\0'` | O(n) every call |
| `strcpy(dst, src)` | Copy string | No bounds check — dangerous |
| `strncpy(dst, src, n)` | Copy at most `n` bytes | **May leave `dst` unterminated**; pads with zeros |
| `strcat(dst, src)` / `strncat` | Append | `strcat` unchecked |
| `strcmp(a, b)` / `strncmp` | Compare | `<0`, `0`, `>0` — `0` means **equal** |
| `strchr(s, c)` / `strrchr` | Find first/last character | Returns pointer or `NULL` |
| `strstr(hay, needle)` | Find substring | |
| `strspn` / `strcspn` / `strpbrk` | Span / search by character set | |
| `strtok(s, delims)` | Tokenize | Modifies the string, keeps hidden state; not thread-safe |
| `strdup(s)` / `strndup` | Allocate a copy | POSIX; standard since C23 — `free` the result |
| `memcpy(dst, src, n)` | Copy bytes | Regions must not overlap |
| `memmove(dst, src, n)` | Copy bytes | Handles overlap |
| `memset(p, c, n)` | Fill bytes | |
| `memcmp(a, b, n)` | Compare bytes | |
| `memchr(p, c, n)` | Find a byte | |

### Safe string handling

The single most useful function is `snprintf`: it never overflows, always terminates (when size > 0) and returns the length it *wanted* to write, so truncation is detectable.

```c
#include <stdio.h>
#include <string.h>

int main(void)
{
    char buf[16];

    /* formatted, bounded, always terminated */
    int needed = snprintf(buf, sizeof buf, "%s-%04d", "invoice", 42);
    if (needed < 0 || (size_t)needed >= sizeof buf)
        puts("truncated!");
    printf("[%s]\n", buf);                       /* [invoice-0042] */

    /* comparing: strcmp returns 0 for equality */
    if (strcmp(buf, "invoice-0042") == 0)
        puts("equal");

    /* searching */
    const char *path = "/usr/local/lib/libfoo.so";
    const char *slash = strrchr(path, '/');
    printf("basename: %s\n", slash ? slash + 1 : path);   /* libfoo.so */
    if (strstr(path, "/lib/"))
        puts("contains /lib/");

    /* reading a line safely and stripping the newline */
    char line[64];
    if (fgets(line, sizeof line, stdin)) {
        line[strcspn(line, "\n")] = '\0';
        printf("you typed: '%s' (%zu chars)\n", line, strlen(line));
    }
    return 0;
}
```

> **Never use `gets`** (removed in C11). Avoid `strcpy`/`strcat`/`sprintf` with data whose length you have not checked. Avoid `scanf("%s", buf)` without a width.

### Writing your own string functions

```c
#include <ctype.h>
#include <stdio.h>
#include <string.h>

static void reverse_in_place(char *s)
{
    size_t n = strlen(s);
    for (size_t i = 0; i < n / 2; i++) {
        char t = s[i];
        s[i] = s[n - 1 - i];
        s[n - 1 - i] = t;
    }
}

static void to_upper(char *s)
{
    for (; *s; s++)
        *s = (char)toupper((unsigned char)*s);   /* cast is required, see below */
}

static size_t count_words(const char *s)
{
    size_t words = 0;
    int in_word = 0;
    for (; *s; s++) {
        if (isspace((unsigned char)*s)) {
            in_word = 0;
        } else if (!in_word) {
            in_word = 1;
            words++;
        }
    }
    return words;
}

/* Trim leading and trailing whitespace in place; returns s */
static char *trim(char *s)
{
    char *start = s;
    while (isspace((unsigned char)*start))
        start++;
    size_t len = strlen(start);
    while (len > 0 && isspace((unsigned char)start[len - 1]))
        len--;
    memmove(s, start, len);
    s[len] = '\0';
    return s;
}

int main(void)
{
    char a[] = "stressed";
    reverse_in_place(a);
    printf("%s\n", a);                                   /* desserts */

    char b[] = "  the quick brown fox  ";
    printf("%zu words\n", count_words(b));               /* 4 words */
    printf("[%s]\n", trim(b));                           /* [the quick brown fox] */
    to_upper(b);
    printf("%s\n", b);                                   /* THE QUICK BROWN FOX */
    return 0;
}
```

> **`<ctype.h>` pitfall:** `isalpha`, `toupper` and friends take an `int` that must be either `EOF` or representable as `unsigned char`. Passing a negative `char` (any byte ≥ 0x80 where `char` is signed) is undefined behavior. Always cast: `isalpha((unsigned char)c)`.

### Tokenizing

```c
#include <stdio.h>
#include <string.h>

int main(void)
{
    char csv[] = "alice,30,engineer";          /* must be a modifiable array */
    for (char *tok = strtok(csv, ","); tok; tok = strtok(NULL, ","))
        printf("field: %s\n", tok);
    return 0;
}
```

`strtok` overwrites delimiters with `'\0'` and merges consecutive delimiters. For re-entrant code use POSIX `strtok_r`, or parse manually with `strcspn`.

### Converting between strings and numbers

```c
#include <errno.h>
#include <limits.h>
#include <stdbool.h>
#include <stdio.h>
#include <stdlib.h>

/* Robust string → int. atoi() cannot report errors; strtol() can. */
static bool parse_int(const char *s, int *out)
{
    char *end;
    errno = 0;
    long v = strtol(s, &end, 10);
    if (end == s)                       return false;   /* no digits */
    if (*end != '\0')                   return false;   /* trailing junk */
    if (errno == ERANGE)                return false;   /* out of range for long */
    if (v < INT_MIN || v > INT_MAX)     return false;   /* out of range for int */
    *out = (int)v;
    return true;
}

int main(void)
{
    const char *tests[] = {"42", "-17", "12abc", "", "99999999999999999999"};
    for (size_t i = 0; i < sizeof tests / sizeof tests[0]; i++) {
        int v;
        if (parse_int(tests[i], &v))
            printf("'%s' -> %d\n", tests[i], v);
        else
            printf("'%s' -> invalid\n", tests[i]);
    }

    double d = strtod("3.14e2", NULL);          /* 314.0 */
    char buf[32];
    snprintf(buf, sizeof buf, "%.2f", d);       /* number → string */
    puts(buf);
    return 0;
}
```

### Characters, encodings, Unicode

- A `char` is a byte, not a "character". In UTF-8 a single user-visible character may take 1–4 bytes, so `strlen` counts bytes.
- `wchar_t` (`<wchar.h>`) is 32 bits on Linux/macOS and 16 bits on Windows; it is rarely the right tool for portable code.
- C11 adds `char16_t` and `char32_t` (`<uchar.h>`); C23 adds `char8_t` and makes `u8"…"` literals arrays of `char8_t`-compatible `unsigned char`.
- Practical advice: store text as UTF-8 in `char` arrays, treat it as opaque bytes, and use a library (ICU, utf8proc) when you need real Unicode operations.

```c
#include <stdio.h>
#include <string.h>

/* Count Unicode code points in a valid UTF-8 string:
   every byte that is not a continuation byte (10xxxxxx) starts a code point. */
static size_t utf8_length(const char *s)
{
    size_t n = 0;
    for (; *s; s++)
        if (((unsigned char)*s & 0xC0) != 0x80)
            n++;
    return n;
}

int main(void)
{
    const char *word = "na\xC3\xAFve";       /* "naïve" encoded as UTF-8 */
    printf("bytes=%zu code points=%zu\n", strlen(word), utf8_length(word));  /* 6, 5 */
    return 0;
}
```

---

## 11. Pointers

A pointer is a variable that holds the address of another object. Pointers are what make C *C*.

### Basics

```c
#include <stdio.h>

int main(void)
{
    int  x = 42;
    int *p = &x;          /* & = address-of: p points to x */

    printf("x  = %d\n", x);
    printf("p  = %p\n", (void *)p);   /* the address (print with %p and a void* cast) */
    printf("*p = %d\n", *p);          /* * = dereference: the value p points to */

    *p = 99;                          /* write through the pointer */
    printf("x  = %d\n", x);           /* 99 */

    int *q = NULL;                    /* null pointer: points nowhere */
    if (q == NULL)
        puts("q is null");
    /* *q = 1;  -- dereferencing a null pointer is undefined behavior (usually a crash) */
    return 0;
}
```

> **Declaration syntax:** `int *p, q;` declares `p` as a pointer and `q` as a plain `int`. The `*` binds to the name, not the type. Declare one pointer per line.

`NULL` is a macro for a null pointer constant. C23 adds the keyword `nullptr`, which has its own type (`nullptr_t`) and avoids the cases where `NULL` (possibly plain `0`) misbehaves in variadic calls and `_Generic`.

### Pointer arithmetic

Adding `n` to a pointer advances it by `n` *elements*, not bytes. Arithmetic is only defined within one array (plus the one-past-the-end position).

```c
#include <stddef.h>
#include <stdio.h>

int main(void)
{
    int a[5] = {10, 20, 30, 40, 50};
    int *p = a;                 /* same as &a[0] */

    printf("%d\n", *(p + 2));   /* 30 — identical to p[2] and a[2] */
    p++;                        /* now points to a[1] */
    printf("%d\n", *p);         /* 20 */

    int *end = a + 5;           /* one past the end: legal to form, illegal to dereference */
    ptrdiff_t n = end - p;      /* number of elements between: 4 */
    printf("%td\n", n);

    for (int *it = a; it != end; it++)   /* idiomatic pointer loop */
        printf("%d ", *it);
    putchar('\n');
    return 0;
}
```

### Arrays and pointers are *not* the same thing

`a[i]` is defined as `*(a + i)`, and an array *converts* ("decays") to a pointer to its first element in most expressions. But:

| | `int a[10];` | `int *p = a;` |
|---|---|---|
| `sizeof` | `10 * sizeof(int)` | size of a pointer |
| `&` | `int (*)[10]` — pointer to the whole array | `int **` |
| Assignable? | No (`a = …` is an error) | Yes |
| Storage | The 10 ints themselves | One address |

The array does **not** decay when it is the operand of `sizeof`, `&`, `typeof`/`alignof`, or a string literal used to initialize a `char` array.

### `const` and pointers

Read declarations right to left:

| Declaration | Meaning | Change pointee? | Change pointer? |
|---|---|---|---|
| `int *p` | pointer to int | yes | yes |
| `const int *p` (or `int const *p`) | pointer to const int | **no** | yes |
| `int *const p` | const pointer to int | yes | **no** |
| `const int *const p` | const pointer to const int | no | no |

Use `const` on pointer parameters whenever the function does not modify the data. It documents intent and lets the compiler catch mistakes:

```c
size_t my_strlen(const char *s);          /* promises not to modify *s */
void   fill(int *dst, size_t n, int v);   /* will modify *dst */
```

### Pointers to pointers

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

/* A function that allocates on behalf of the caller needs a pointer to the caller's pointer */
static int make_greeting(char **out, const char *name)
{
    size_t len = strlen("Hello, ") + strlen(name) + 2;
    char *s = malloc(len);
    if (s == NULL)
        return -1;
    snprintf(s, len, "Hello, %s!", name);
    *out = s;
    return 0;
}

int main(void)
{
    char *msg = NULL;
    if (make_greeting(&msg, "Ada") == 0) {
        puts(msg);
        free(msg);
    }

    /* argv-style: array of pointers to strings */
    const char *langs[] = {"C", "Rust", "Zig", NULL};
    for (const char **p = langs; *p != NULL; p++)
        printf("%s ", *p);
    putchar('\n');
    return 0;
}
```

### `void *` — the generic pointer

A `void *` can hold the address of any object. It converts to and from other object pointer types implicitly (no cast needed in C), but cannot be dereferenced or used in arithmetic without converting first.

```c
#include <stdio.h>
#include <string.h>

/* Generic swap of two objects of any type, given their size */
static void swap_any(void *a, void *b, size_t size)
{
    unsigned char tmp[64];
    if (size > sizeof tmp)
        return;
    memcpy(tmp, a, size);
    memcpy(a, b, size);
    memcpy(b, tmp, size);
}

int main(void)
{
    double x = 1.5, y = 2.5;
    swap_any(&x, &y, sizeof x);
    printf("%.1f %.1f\n", x, y);           /* 2.5 1.5 */

    const char *s = "left", *t = "right";
    swap_any(&s, &t, sizeof s);
    printf("%s %s\n", s, t);               /* right left */
    return 0;
}
```

`malloc` returns `void *`, which is why `int *p = malloc(n * sizeof *p);` needs no cast in C.

### Reading complex declarations

Start at the name, go right while you can, then left; parentheses override.

| Declaration | Reads as |
|---|---|
| `int *a[10]` | array of 10 pointers to int |
| `int (*a)[10]` | pointer to an array of 10 ints |
| `int *f(void)` | function returning pointer to int |
| `int (*f)(void)` | pointer to function returning int |
| `int (*ops[4])(int, int)` | array of 4 pointers to functions `(int, int) → int` |
| `const char *const *argv` | pointer to const pointer to const char |
| `void (*signal(int, void (*)(int)))(int)` | function taking `(int, handler)` and returning a handler |

`typedef` tames the last one:

```c
typedef void (*sighandler_t)(int);
sighandler_t signal(int signum, sighandler_t handler);
```

### `restrict`

`restrict` is a promise to the compiler that, for the lifetime of the pointer, the object it points to is accessed only through that pointer. This allows optimizations that are otherwise impossible because of possible aliasing.

```c
/* dst and src must not overlap — like memcpy, unlike memmove */
void add_arrays(size_t n, double *restrict dst, const double *restrict src)
{
    for (size_t i = 0; i < n; i++)
        dst[i] += src[i];          /* can be vectorized freely */
}
```

Breaking the promise is undefined behavior.

### Pointer hazards

```c
int *dangling(void)
{
    int local = 5;
    return &local;            /* BUG: local dies when the function returns */
}

void hazards(void)
{
    int *p;                   /* wild pointer: uninitialized */
    int *q = malloc(sizeof *q);
    free(q);
    *q = 1;                   /* BUG: use after free */
    free(q);                  /* BUG: double free */
    int a[4];
    a[4] = 0;                 /* BUG: out of bounds (valid indices are 0..3) */
}
```

Defensive habits: initialize every pointer (to a valid address or `NULL`), set pointers to `NULL` after `free`, never return the address of a local, and run tests under AddressSanitizer.

---

## 12. Structs, Unions, and Enums

### Structs

A struct groups related values of different types.

```c
#include <stdio.h>
#include <string.h>

struct Point {
    double x;
    double y;
};

typedef struct {
    char   name[32];
    int    age;
    struct Point home;          /* nested struct */
} Person;

static double dist2(struct Point a, struct Point b)    /* pass by value: copies */
{
    double dx = a.x - b.x, dy = a.y - b.y;
    return dx * dx + dy * dy;
}

static void birthday(Person *p)                         /* pass by pointer: modifies */
{
    p->age++;                    /* p->age is shorthand for (*p).age */
}

int main(void)
{
    struct Point origin = {0.0, 0.0};                   /* positional initializer */
    struct Point target = {.y = 4.0, .x = 3.0};         /* designated initializer (C99) */

    Person ada = {.name = "Ada", .age = 36, .home = {1.0, 2.0}};
    birthday(&ada);

    Person copy = ada;                                  /* assignment copies every member */
    strcpy(copy.name, "Grace");

    printf("%s %d, %s %d\n", ada.name, ada.age, copy.name, copy.age);
    printf("dist^2 = %.1f\n", dist2(origin, target));   /* 25.0 */

    /* array of structs */
    struct Point path[] = {{0, 0}, {1, 1}, {2, 4}};
    for (size_t i = 0; i < sizeof path / sizeof path[0]; i++)
        printf("(%.0f,%.0f) ", path[i].x, path[i].y);
    putchar('\n');
    return 0;
}
```

Notes:

- Members not named in an initializer are zero-initialized. `Person p = {0};` zeroes everything.
- Structs can be assigned, passed and returned by value. They **cannot** be compared with `==`; compare member by member. (`memcmp` is unreliable because of padding bytes.)
- Pass large structs by `const` pointer to avoid copying.
- The tag (`struct Point`) and a typedef name live in different namespaces. `typedef struct Node Node;` lets you write `Node` instead of `struct Node`.

### Compound literals

A compound literal (C99) creates an unnamed object in place:

```c
draw_line((struct Point){0, 0}, (struct Point){10, 5});
int *p = (int[]){1, 2, 3};                 /* unnamed array; lives until the enclosing block ends */
ada = (Person){.name = "Ada", .age = 37};  /* reset a struct in one statement */
```

### Layout, padding and alignment

The compiler inserts padding so that each member is properly aligned. Member order affects size:

```c
#include <stdalign.h>
#include <stddef.h>
#include <stdio.h>

struct Loose {       /* typical x86-64 layout */
    char   a;        /* offset 0, then 7 bytes padding */
    double b;        /* offset 8 */
    char   c;        /* offset 16, then 7 bytes padding */
};                   /* sizeof == 24 */

struct Tight {
    double b;        /* offset 0 */
    char   a;        /* offset 8 */
    char   c;        /* offset 9, then 6 bytes padding */
};                   /* sizeof == 16 */

int main(void)
{
    printf("Loose: size %zu, align %zu, offsetof(b)=%zu\n",
           sizeof(struct Loose), alignof(struct Loose), offsetof(struct Loose, b));
    printf("Tight: size %zu\n", sizeof(struct Tight));
    return 0;
}
```

Rule of thumb: order members from largest to smallest alignment. Never assume a layout when writing structs to files or the network — serialize field by field ([Chapter 19](#19-memory-model-and-object-representation)).

### Self-referential structs

```c
typedef struct Node {
    int          value;
    struct Node *next;      /* a pointer to the same type is fine; a member of the same type is not */
} Node;
```

### Flexible array members

The last member of a struct may be an array of unspecified size (C99). The struct and its data are allocated in one block:

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct {
    size_t len;
    char   data[];            /* flexible array member: contributes 0 to sizeof */
} Message;

static Message *message_new(const char *text)
{
    size_t len = strlen(text);
    Message *m = malloc(sizeof *m + len + 1);
    if (m == NULL)
        return NULL;
    m->len = len;
    memcpy(m->data, text, len + 1);
    return m;
}

int main(void)
{
    Message *m = message_new("one allocation, header + payload");
    if (m == NULL)
        return 1;
    printf("%zu: %s\n", m->len, m->data);
    free(m);
    return 0;
}
```

### Bit-fields

```c
#include <stdio.h>

struct Flags {
    unsigned ready    : 1;
    unsigned error    : 1;
    unsigned priority : 3;     /* 0..7 */
    unsigned          : 0;     /* force alignment to the next unit */
    unsigned count    : 12;
};

int main(void)
{
    struct Flags f = {.ready = 1, .priority = 5, .count = 1000};
    f.priority++;
    printf("ready=%u priority=%u count=%u size=%zu\n",
           f.ready, f.priority, f.count, sizeof f);
    return 0;
}
```

Bit-field layout (bit order, padding, straddling) is implementation-defined. They are convenient for compact in-memory flags but **not portable** for matching hardware registers or wire formats — use explicit shifts and masks for those.

### Unions

All members of a union share the same storage; its size is that of the largest member. Only one member holds a meaningful value at a time.

```c
#include <stdio.h>

typedef enum { VAL_INT, VAL_FLOAT, VAL_STRING } ValueKind;

/* Tagged union ("variant"): the tag says which member is active */
typedef struct {
    ValueKind kind;
    union {                  /* anonymous union (C11): members accessed directly */
        long        i;
        double      f;
        const char *s;
    };
} Value;

static void value_print(const Value *v)
{
    switch (v->kind) {
    case VAL_INT:    printf("int %ld\n", v->i);       break;
    case VAL_FLOAT:  printf("float %g\n", v->f);      break;
    case VAL_STRING: printf("string \"%s\"\n", v->s); break;
    }
}

int main(void)
{
    Value vals[] = {
        {.kind = VAL_INT,    .i = 42},
        {.kind = VAL_FLOAT,  .f = 2.718},
        {.kind = VAL_STRING, .s = "hi"},
    };
    for (size_t k = 0; k < sizeof vals / sizeof vals[0]; k++)
        value_print(&vals[k]);
    printf("sizeof(Value) = %zu\n", sizeof(Value));
    return 0;
}
```

### Enums

```c
#include <stdio.h>

enum Color { RED, GREEN, BLUE };              /* 0, 1, 2 */
enum Http  { OK = 200, NOT_FOUND = 404, SERVER_ERROR = 500 };

typedef enum {
    PERM_READ  = 1u << 0,
    PERM_WRITE = 1u << 1,
    PERM_EXEC  = 1u << 2,
} Permission;                                  /* bit flags */

static const char *color_name(enum Color c)
{
    switch (c) {
    case RED:   return "red";
    case GREEN: return "green";
    case BLUE:  return "blue";
    }
    return "?";
}

int main(void)
{
    enum Color c = GREEN;
    unsigned perms = PERM_READ | PERM_WRITE;

    printf("%s (%d)\n", color_name(c), c);
    if (perms & PERM_WRITE)
        puts("writable");
    perms &= ~(unsigned)PERM_WRITE;            /* clear a flag */
    printf("perms = %u\n", perms);
    return 0;
}
```

Enumeration constants have type `int` (before C23), and C does not check that a value stored in an enum variable is one of the named constants. Leaving out `default` in a `switch` over an enum lets `-Wall` warn you when a new enumerator is not handled. C23 lets you fix the underlying type: `enum Color : unsigned char { … }`.

---

## 13. Dynamic Memory

Automatic variables vanish when their block ends and their size is fixed at compile time. For data whose size or lifetime is decided at run time, allocate from the **heap** with `<stdlib.h>`:

| Function | Purpose |
|---|---|
| `void *malloc(size_t size)` | Allocate `size` bytes, **uninitialized** |
| `void *calloc(size_t n, size_t size)` | Allocate `n * size` bytes, **zeroed**, with overflow check on the multiplication |
| `void *realloc(void *p, size_t size)` | Resize a block (may move it); `realloc(NULL, n)` acts like `malloc(n)` |
| `void free(void *p)` | Release a block; `free(NULL)` is a safe no-op |
| `void *aligned_alloc(size_t align, size_t size)` | Allocate with a stricter alignment (C11) |

All allocation functions return `NULL` on failure. **Always check.**

### The idioms

```c
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    size_t n = 5;

    /* 1. sizeof *p — stays correct if the type of p changes; no cast needed */
    int *a = malloc(n * sizeof *a);
    if (a == NULL) {
        perror("malloc");
        return EXIT_FAILURE;
    }
    for (size_t i = 0; i < n; i++)
        a[i] = (int)(i * i);

    /* 2. realloc through a temporary — otherwise a failure leaks the old block */
    size_t new_n = 10;
    int *tmp = realloc(a, new_n * sizeof *a);
    if (tmp == NULL) {
        free(a);
        return EXIT_FAILURE;
    }
    a = tmp;
    for (size_t i = n; i < new_n; i++)
        a[i] = -1;

    for (size_t i = 0; i < new_n; i++)
        printf("%d ", a[i]);
    putchar('\n');

    /* 3. free exactly once, then forget the pointer */
    free(a);
    a = NULL;
    return EXIT_SUCCESS;
}
```

### The classic bugs

| Bug | Example | Consequence |
|---|---|---|
| **Memory leak** | Losing the last pointer to a block without `free` | Memory usage grows |
| **Use after free** | Reading/writing through a pointer after `free` | UB; exploitable |
| **Double free** | `free(p); free(p);` | UB; heap corruption |
| **Buffer overflow** | Writing past the end of a block | UB; heap corruption |
| **Uninitialized read** | Using `malloc`ed memory before writing it | Garbage values |
| **Invalid free** | `free` of a stack address or of `p + 1` | UB |
| **Size overflow** | `malloc(n * size)` where the product wraps | Tiny allocation, later overflow |
| **Mismatched size** | `malloc(sizeof(p))` instead of `sizeof *p` | Too-small block |

Tools that find them: AddressSanitizer (`-fsanitize=address`), LeakSanitizer, Valgrind ([Chapter 31](#31-debugging-and-tooling)).

### A growable array (vector)

```c
#include <stdbool.h>
#include <stdio.h>
#include <stdlib.h>

typedef struct {
    int    *data;
    size_t  len;
    size_t  cap;
} IntVec;

static bool vec_push(IntVec *v, int value)
{
    if (v->len == v->cap) {
        size_t new_cap = v->cap ? v->cap * 2 : 8;     /* geometric growth → amortized O(1) */
        int *p = realloc(v->data, new_cap * sizeof *p);
        if (p == NULL)
            return false;
        v->data = p;
        v->cap  = new_cap;
    }
    v->data[v->len++] = value;
    return true;
}

static void vec_free(IntVec *v)
{
    free(v->data);
    *v = (IntVec){0};
}

int main(void)
{
    IntVec v = {0};                       /* zero state is a valid empty vector */
    for (int i = 1; i <= 20; i++) {
        if (!vec_push(&v, i * i)) {
            vec_free(&v);
            return EXIT_FAILURE;
        }
    }
    printf("len=%zu cap=%zu last=%d\n", v.len, v.cap, v.data[v.len - 1]);
    vec_free(&v);
    return EXIT_SUCCESS;
}
```

### Dynamic 2-D arrays

```c
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    size_t rows = 3, cols = 4;

    /* Option A — one contiguous block, manual indexing (portable, cache-friendly) */
    double *flat = calloc(rows * cols, sizeof *flat);
    if (flat == NULL)
        return 1;
    flat[1 * cols + 2] = 7.0;                    /* element [1][2] */

    /* Option B — pointer to VLA type: one block AND m[i][j] syntax (C99) */
    double (*m)[cols] = calloc(rows, sizeof *m);
    if (m == NULL) {
        free(flat);
        return 1;
    }
    m[1][2] = 7.0;

    printf("%.1f %.1f\n", flat[1 * cols + 2], m[1][2]);
    free(m);
    free(flat);
    return 0;
}
```

Avoid the "array of row pointers" layout (`double **`) unless rows genuinely have different lengths: it needs `rows + 1` allocations and scatters data across the heap.

### Ownership

C has no destructors, so every allocation needs a clearly defined *owner* responsible for freeing it. Conventions that scale:

- Pair every constructor with a destructor: `thing_new()` / `thing_free()`.
- Document in the header who owns each pointer returned or passed ("caller frees", "borrowed").
- Make `thing_free(NULL)` a no-op, like `free`.
- Prefer one clear owner over shared ownership; if sharing is needed, use reference counting.
- When many objects die together, use an **arena** (below) and free them all at once.

### An arena (region) allocator

```c
#include <stdalign.h>
#include <stdbool.h>
#include <stddef.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct {
    unsigned char *base;
    size_t         cap;
    size_t         used;
} Arena;

static bool arena_init(Arena *a, size_t cap)
{
    a->base = malloc(cap);
    a->cap  = cap;
    a->used = 0;
    return a->base != NULL;
}

/* align must be a power of two no greater than alignof(max_align_t) */
static void *arena_alloc(Arena *a, size_t size, size_t align)
{
    size_t pad = (align - (a->used & (align - 1))) & (align - 1);
    if (pad > a->cap - a->used || size > a->cap - a->used - pad)
        return NULL;                         /* out of space (checked without overflow) */
    void *p = a->base + a->used + pad;
    a->used += pad + size;
    return p;
}

#define ARENA_NEW(arena, T) ((T *)arena_alloc((arena), sizeof(T), alignof(T)))

static void arena_reset(Arena *a)   { a->used = 0; }           /* "free" everything at once */
static void arena_destroy(Arena *a) { free(a->base); *a = (Arena){0}; }

typedef struct { double x, y, z; } Vec3;

int main(void)
{
    Arena arena;
    if (!arena_init(&arena, 1024))
        return 1;

    Vec3 *v = ARENA_NEW(&arena, Vec3);
    char *s = arena_alloc(&arena, 16, 1);
    if (v == NULL || s == NULL)
        return 1;
    *v = (Vec3){1, 2, 3};
    strcpy(s, "arena string");
    printf("%s (%.0f,%.0f,%.0f) used=%zu\n", s, v->x, v->y, v->z, arena.used);

    arena_reset(&arena);          /* no individual frees, no leaks, no fragmentation */
    arena_destroy(&arena);
    return 0;
}
```

---

## 14. Input and Output

C I/O is built on **streams** (`FILE *`). Three are open at program start: `stdin`, `stdout`, `stderr`.

### Formatted output — `printf`

A conversion specification is `%[flags][width][.precision][length]type`.

| Specifier | Type | Example | Output |
|---|---|---|---|
| `%d` / `%i` | `int` | `printf("%d", -42)` | `-42` |
| `%u` | `unsigned` | `printf("%u", 42u)` | `42` |
| `%x` / `%X` / `%o` | `unsigned`, hex / HEX / octal | `printf("%x", 255u)` | `ff` |
| `%b` | `unsigned`, binary (C23) | `printf("%b", 5u)` | `101` |
| `%ld` `%lld` `%lu` `%llu` | `long`, `long long` | | |
| `%zu` / `%td` | `size_t` / `ptrdiff_t` | | |
| `%f` | `double`, fixed | `printf("%.2f", 3.14159)` | `3.14` |
| `%e` | `double`, scientific | `printf("%e", 31415.9)` | `3.141590e+04` |
| `%g` | `double`, shortest of `%f`/`%e` | `printf("%g", 0.00001)` | `1e-05` |
| `%a` | `double`, hex float | | `0x1.8p+1` |
| `%Lf` | `long double` | | |
| `%c` | `int` as character | `printf("%c", 'A')` | `A` |
| `%s` | `char *` string | `printf("%s", "hi")` | `hi` |
| `%p` | `void *` | `printf("%p", (void *)p)` | `0x7ffd…` |
| `%%` | literal percent | | `%` |

| Flag / field | Effect | Example | Output |
|---|---|---|---|
| width | Minimum field width | `%5d` with 42 | `␣␣␣42` |
| `-` | Left-justify | `%-5d\|` with 42 | `42␣␣␣\|` |
| `0` | Pad with zeros | `%05d` with 42 | `00042` |
| `+` | Always show sign | `%+d` with 42 | `+42` |
| `#` | Alternate form | `%#x` with 255 | `0xff` |
| `.prec` | Digits after point / max chars of string | `%.3s` with "abcdef" | `abc` |
| `*` | Width/precision from an argument | `%*d` with (6, 42) | `␣␣␣␣42` |

```c
#include <stdio.h>

int main(void)
{
    const char *items[] = {"Widget", "Gadget", "Thingamajig"};
    double prices[]     = {4.5, 129.99, 0.75};
    int    qty[]        = {10, 2, 250};

    printf("%-12s %8s %5s\n", "Item", "Price", "Qty");
    for (int i = 0; i < 3; i++)
        printf("%-12s %8.2f %5d\n", items[i], prices[i], qty[i]);

    printf("hex: %#06x, padded: %05d, sci: %.3e\n", 255u, 42, 123456.789);
    return 0;
}
```

> **Security:** never pass user-controlled text as the format string. Write `printf("%s", user_input)`, not `printf(user_input)`.

### Formatted input — `scanf`

```c
int    n;
double x;
char   word[32];

if (scanf("%d %lf %31s", &n, &x, word) != 3) {   /* returns the number of items converted */
    /* handle bad input */
}
```

`scanf` rules and traps:

- Pass **addresses** (`&n`); an array name is already a pointer.
- `%lf` for `double` (unlike `printf`, where `%f` works for both).
- Always give `%s` a width one less than the buffer size.
- On a matching failure the offending characters stay in the input buffer.
- `%d`, `%s`, `%f` skip leading whitespace; `%c` does not (write `" %c"` to skip it).

For robust interactive input, read a whole line with `fgets` and parse it with `strtol`/`strtod`/`sscanf`:

```c
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    char line[128];

    printf("Enter an integer: ");
    while (fgets(line, sizeof line, stdin) != NULL) {
        char *end;
        long v = strtol(line, &end, 10);
        if (end != line && (*end == '\n' || *end == '\0')) {
            printf("You entered %ld\n", v);
            return 0;
        }
        printf("Not a number, try again: ");
    }
    puts("\nEnd of input.");
    return 1;
}
```

### Character and line I/O

| Function | Purpose |
|---|---|
| `getchar()` / `putchar(c)` | One character from `stdin` / to `stdout` |
| `fgetc(f)` / `fputc(c, f)` | One character from/to a stream |
| `fgets(buf, n, f)` | Read a line (at most `n-1` chars), keeps the `'\n'` |
| `puts(s)` / `fputs(s, f)` | Write a string (`puts` adds a newline) |
| `ungetc(c, f)` | Push one character back |

```c
#include <stdio.h>

/* Count characters, words and lines on stdin (a tiny wc) */
int main(void)
{
    long chars = 0, words = 0, lines = 0;
    int c, in_word = 0;                 /* c must be int, not char, to hold EOF */

    while ((c = getchar()) != EOF) {
        chars++;
        if (c == '\n')
            lines++;
        if (c == ' ' || c == '\n' || c == '\t') {
            in_word = 0;
        } else if (!in_word) {
            in_word = 1;
            words++;
        }
    }
    printf("%ld %ld %ld\n", lines, words, chars);
    return 0;
}
```

### Files

```c
FILE *fopen(const char *path, const char *mode);
```

| Mode | Meaning |
|---|---|
| `"r"` | Read; file must exist |
| `"w"` | Write; create or **truncate** |
| `"a"` | Append; create if missing |
| `"r+"` | Read and write; file must exist |
| `"w+"` | Read and write; create or truncate |
| `"a+"` | Read and append |
| add `b` | Binary mode (`"rb"`, `"wb"`…): no newline translation — matters on Windows |
| add `x` | Exclusive create (C11): `"wx"` fails if the file exists |

```c
#include <errno.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(void)
{
    const char *path = "notes.txt";

    /* --- write text --- */
    FILE *out = fopen(path, "w");
    if (out == NULL) {
        fprintf(stderr, "cannot open %s: %s\n", path, strerror(errno));
        return EXIT_FAILURE;
    }
    for (int i = 1; i <= 3; i++)
        fprintf(out, "line %d\n", i);
    if (fclose(out) != 0) {                 /* fclose can fail: buffered data is flushed here */
        perror("fclose");
        return EXIT_FAILURE;
    }

    /* --- read it back line by line --- */
    FILE *in = fopen(path, "r");
    if (in == NULL) {
        perror(path);
        return EXIT_FAILURE;
    }
    char line[256];
    int lineno = 0;
    while (fgets(line, sizeof line, in) != NULL) {
        line[strcspn(line, "\n")] = '\0';
        printf("%2d: %s\n", ++lineno, line);
    }
    if (ferror(in))                          /* distinguish error from end-of-file */
        perror("read error");
    fclose(in);

    remove(path);                            /* delete the file */
    return EXIT_SUCCESS;
}
```

> **Pitfall:** do not write `while (!feof(f))`. `feof` becomes true only *after* a read has failed, so the loop body runs once too often. Test the return value of the read function instead.

### Binary I/O

```c
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>

typedef struct {
    uint32_t id;
    float    score;
} Record;

int main(void)
{
    Record out[3] = {{1, 9.5f}, {2, 7.25f}, {3, 8.0f}};

    FILE *f = fopen("records.bin", "wb");
    if (f == NULL)
        return EXIT_FAILURE;
    size_t written = fwrite(out, sizeof out[0], 3, f);   /* returns number of items */
    fclose(f);
    if (written != 3)
        return EXIT_FAILURE;

    f = fopen("records.bin", "rb");
    if (f == NULL)
        return EXIT_FAILURE;

    /* random access: jump to the third record */
    if (fseek(f, 2 * (long)sizeof(Record), SEEK_SET) != 0) {
        fclose(f);
        return EXIT_FAILURE;
    }
    Record r;
    if (fread(&r, sizeof r, 1, f) == 1)
        printf("record %u: %.2f\n", (unsigned)r.id, r.score);   /* record 3: 8.00 */

    fclose(f);
    remove("records.bin");
    return EXIT_SUCCESS;
}
```

Dumping structs with `fwrite` is quick but ties the file to one compiler, architecture and struct layout. For portable formats, serialize each field with a defined size and byte order ([Chapter 19](#19-memory-model-and-object-representation)).

### Reading an entire file

```c
#include <stdio.h>
#include <stdlib.h>

/* Returns a malloc'ed, NUL-terminated buffer, or NULL on error. Caller frees. */
static char *read_file(const char *path, size_t *out_len)
{
    FILE *f = fopen(path, "rb");
    if (f == NULL)
        return NULL;

    size_t cap = 4096, len = 0;
    char *buf = malloc(cap);
    if (buf == NULL) {
        fclose(f);
        return NULL;
    }

    size_t n;
    while ((n = fread(buf + len, 1, cap - len - 1, f)) > 0) {
        len += n;
        if (len + 1 == cap) {                     /* buffer full: grow it */
            char *bigger = realloc(buf, cap * 2);
            if (bigger == NULL) {
                free(buf);
                fclose(f);
                return NULL;
            }
            buf = bigger;
            cap *= 2;
        }
    }
    if (ferror(f)) {
        free(buf);
        fclose(f);
        return NULL;
    }
    fclose(f);
    buf[len] = '\0';
    if (out_len != NULL)
        *out_len = len;
    return buf;
}

int main(int argc, char *argv[])
{
    if (argc != 2) {
        fprintf(stderr, "usage: %s FILE\n", argv[0]);
        return EXIT_FAILURE;
    }
    size_t len;
    char *text = read_file(argv[1], &len);
    if (text == NULL) {
        perror(argv[1]);
        return EXIT_FAILURE;
    }
    printf("%zu bytes\n", len);
    free(text);
    return EXIT_SUCCESS;
}
```

This grows the buffer as it reads, which also works for pipes and other non-seekable streams (unlike the `fseek`/`ftell` trick).

### Other stream facilities

| Function | Purpose |
|---|---|
| `fseek`, `ftell`, `rewind`, `fgetpos`, `fsetpos` | Positioning |
| `fflush(f)` | Force buffered output to be written |
| `setvbuf(f, buf, mode, size)` | Choose buffering: `_IOFBF` full, `_IOLBF` line, `_IONBF` none |
| `feof(f)`, `ferror(f)`, `clearerr(f)` | Stream status |
| `perror(msg)`, `strerror(errno)` | Describe the last error |
| `remove`, `rename`, `tmpfile` | File management |
| `sprintf` / `snprintf`, `sscanf` | Format to / parse from a string |

`stdout` is line-buffered on a terminal and fully buffered when redirected; `stderr` is unbuffered. If output seems to vanish before a crash, you forgot `fflush(stdout)` — or should have written to `stderr`.

---

## 15. The Preprocessor

The preprocessor runs before compilation and transforms the source *text*. It knows nothing about C types or scopes. Inspect its output with `gcc -E file.c`.

### `#include`

```c
#include <stdio.h>     /* search the system include paths */
#include "mylib.h"     /* search the current directory first, then system paths */
```

### Object-like macros

```c
#define MAX_LINE 1024
#define VERSION  "2.4.1"
#define DEBUG                 /* defined, with empty replacement */
#undef  DEBUG                 /* remove the definition */
```

### Function-like macros

```c
#define SQUARE(x)   ((x) * (x))
#define MAX(a, b)   ((a) > (b) ? (a) : (b))
#define ARRAY_LEN(a) (sizeof(a) / sizeof((a)[0]))
```

Macros are text substitution, with three classic traps:

```c
#define BAD_SQUARE(x) x * x
BAD_SQUARE(1 + 2)        /* expands to 1 + 2 * 1 + 2 == 5  → parenthesize every parameter */

#define BAD_DOUBLE(x) (x) + (x)
10 * BAD_DOUBLE(3)       /* expands to 10 * (3) + (3) == 33 → parenthesize the whole body */

MAX(i++, j)              /* expands to ((i++) > (j) ? (i++) : (j)): i incremented twice
                            → never pass expressions with side effects to a macro */
```

Prefer `static inline` functions, `enum` constants and `constexpr` where they can do the job; use macros for what only macros can do (generic code, stringification, conditional compilation, capturing `__FILE__`/`__LINE__`).

### Multi-statement macros: `do { … } while (0)`

```c
#define SWAP_INT(a, b)   \
    do {                 \
        int tmp_ = (a);  \
        (a) = (b);       \
        (b) = tmp_;      \
    } while (0)

if (x > y)
    SWAP_INT(x, y);      /* behaves as a single statement, even before an else */
else
    puts("ordered");
```

### Stringification `#`, token pasting `##`, variadic macros

```c
#include <stdio.h>

#define STR(x)        #x                 /* turn the argument into a string literal */
#define XSTR(x)       STR(x)             /* expand the argument first, then stringify */
#define CONCAT(a, b)  a##b               /* glue two tokens together */

#define SHOW(expr)    printf("%s = %d\n", #expr, (expr))

/* Variadic macro; __VA_OPT__ (C23) emits the comma only if there are extra arguments */
#define LOG(fmt, ...) \
    fprintf(stderr, "%s:%d: " fmt "\n", __FILE__, __LINE__ __VA_OPT__(,) __VA_ARGS__)

#define BUILD 7

int main(void)
{
    int CONCAT(val, 1) = 10;             /* declares val1 */
    SHOW(val1 * 2 + 1);                  /* val1 * 2 + 1 = 21 */
    puts(STR(BUILD));                    /* BUILD */
    puts(XSTR(BUILD));                   /* 7 */
    LOG("starting");
    LOG("value is %d", val1);
    return 0;
}
```

Before C23, the portable way to allow zero variadic arguments is to fold the format into `...`: `#define LOG(...) fprintf(stderr, __VA_ARGS__)`. GCC and Clang also accept `, ##__VA_ARGS__` as an extension.

### Conditional compilation

```c
#if defined(_WIN32)
    #include <windows.h>
    #define PATH_SEP '\\'
#elif defined(__linux__) || defined(__APPLE__)
    #include <unistd.h>
    #define PATH_SEP '/'
#else
    #error "Unsupported platform"
#endif

#ifdef NDEBUG
    #define TRACE(...) ((void)0)
#else
    #define TRACE(...) fprintf(stderr, __VA_ARGS__)
#endif

#if __STDC_VERSION__ >= 202311L
    /* C23 code */
#endif

#if 0
    this text is skipped entirely — a handy way to disable code containing comments
#endif
```

C23 adds `#elifdef` / `#elifndef`, `#warning`, and `__has_include`:

```c
#if __has_include(<threads.h>)
    #include <threads.h>
    #define HAVE_C11_THREADS 1
#endif
```

### Include guards

A header may be included several times in one translation unit; guards make that harmless.

```c
/* vec.h */
#ifndef VEC_H
#define VEC_H

typedef struct { double x, y; } Vec;
Vec vec_add(Vec a, Vec b);

#endif /* VEC_H */
```

`#pragma once` at the top of the file does the same in a single line. It is not in the standard but is supported by every mainstream compiler.

### Predefined names

| Name | Value |
|---|---|
| `__FILE__` | Current source file name (string) |
| `__LINE__` | Current line number (integer) |
| `__func__` | Current function name (a predefined identifier, not a macro; C99) |
| `__DATE__`, `__TIME__` | Compilation date and time (strings) |
| `__STDC_VERSION__` | Language standard, e.g. `202311L` |
| `__STDC_HOSTED__` | 1 for a hosted implementation, 0 for freestanding |
| `__COUNTER__` | Increments on every use (GCC/Clang/MSVC extension) |

### X-macros

An X-macro keeps one list and generates several pieces of code from it, so they can never drift out of sync:

```c
#include <stdio.h>

#define ERROR_LIST(X)                          \
    X(ERR_OK,        "success")                \
    X(ERR_NOMEM,     "out of memory")          \
    X(ERR_IO,        "I/O error")              \
    X(ERR_PARSE,     "parse error")

/* 1. generate the enum */
typedef enum {
#define X(name, text) name,
    ERROR_LIST(X)
#undef X
    ERR_COUNT
} Error;

/* 2. generate the matching string table */
static const char *const ERROR_TEXT[] = {
#define X(name, text) [name] = text,
    ERROR_LIST(X)
#undef X
};

/* 3. generate name strings too */
static const char *const ERROR_NAME[] = {
#define X(name, text) [name] = #name,
    ERROR_LIST(X)
#undef X
};

int main(void)
{
    for (int e = 0; e < ERR_COUNT; e++)
        printf("%d %-10s %s\n", e, ERROR_NAME[e], ERROR_TEXT[e]);
    return 0;
}
```

### `#embed` (C23)

`#embed` includes a binary file as a comma-separated list of integers — no more `xxd -i`:

```c
static const unsigned char logo_png[] = {
#embed "logo.png"
};

static const char license_text[] = {
#embed "LICENSE" suffix(, 0)        /* append a terminating NUL */
};
```

It needs a recent compiler (GCC 15, Clang 19 or later).

### Other directives

```c
#line 100 "generated.c"        /* override __LINE__ and __FILE__ (used by code generators) */
#pragma pack(push, 1)          /* implementation-defined behavior */
_Pragma("GCC diagnostic ignored \"-Wunused-parameter\"")   /* pragma usable inside macros */
```

---

## 16. Multi-File Projects and Build Systems

Real programs are split into **translation units**: each `.c` file, after preprocessing, is compiled separately into an object file; the linker joins them.

### Headers declare, sources define

| Goes in the header (`.h`) | Goes in the source (`.c`) |
|---|---|
| Function prototypes | Function definitions |
| Type definitions (`struct`, `enum`, `typedef`) | Private (`static`) helpers and data |
| Macros and `static inline` functions | Definitions of global variables |
| `extern` declarations of global variables | |

### Example: a stack module with an opaque type

```c
/* stack.h — public interface */
#ifndef STACK_H
#define STACK_H

#include <stdbool.h>
#include <stddef.h>

typedef struct Stack Stack;          /* opaque: users cannot see or touch the fields */

Stack *stack_new(void);
void   stack_free(Stack *s);         /* stack_free(NULL) is a no-op */
bool   stack_push(Stack *s, int value);
bool   stack_pop(Stack *s, int *out);
size_t stack_size(const Stack *s);

#endif /* STACK_H */
```

```c
/* stack.c — implementation */
#include "stack.h"

#include <stdlib.h>

struct Stack {                       /* the full definition is private to this file */
    int    *items;
    size_t  len;
    size_t  cap;
};

static bool grow(Stack *s)           /* static: not visible outside stack.c */
{
    size_t cap = s->cap ? s->cap * 2 : 16;
    int *p = realloc(s->items, cap * sizeof *p);
    if (p == NULL)
        return false;
    s->items = p;
    s->cap   = cap;
    return true;
}

Stack *stack_new(void)
{
    return calloc(1, sizeof(Stack));
}

void stack_free(Stack *s)
{
    if (s == NULL)
        return;
    free(s->items);
    free(s);
}

bool stack_push(Stack *s, int value)
{
    if (s->len == s->cap && !grow(s))
        return false;
    s->items[s->len++] = value;
    return true;
}

bool stack_pop(Stack *s, int *out)
{
    if (s->len == 0)
        return false;
    *out = s->items[--s->len];
    return true;
}

size_t stack_size(const Stack *s)
{
    return s->len;
}
```

```c
/* main.c — a client */
#include <stdio.h>

#include "stack.h"

int main(void)
{
    Stack *s = stack_new();
    if (s == NULL)
        return 1;
    for (int i = 1; i <= 5; i++)
        stack_push(s, i * 10);

    int v;
    while (stack_pop(s, &v))
        printf("%d ", v);            /* 50 40 30 20 10 */
    putchar('\n');

    stack_free(s);
    return 0;
}
```

```sh
gcc -std=c23 -Wall -Wextra -c stack.c      # → stack.o
gcc -std=c23 -Wall -Wextra -c main.c       # → main.o
gcc stack.o main.o -o app                  # link
```

Because `Stack` is opaque, the implementation can change its fields without recompiling any client — the foundation of stable C APIs and ABIs.

### Sharing global variables

```c
/* config.h */
extern int g_verbosity;          /* declaration: "exists somewhere" */

/* config.c */
int g_verbosity = 1;             /* the one definition */
```

Keep globals rare. Mark everything that is not part of the public interface `static`.

### Make

```make
# Makefile
CC      := gcc
CFLAGS  := -std=c23 -Wall -Wextra -Wpedantic -g -MMD -MP
LDFLAGS :=
LDLIBS  := -lm

SRC := main.c stack.c
OBJ := $(SRC:.c=.o)
DEP := $(OBJ:.o=.d)

app: $(OBJ)
	$(CC) $(LDFLAGS) $^ $(LDLIBS) -o $@

%.o: %.c
	$(CC) $(CFLAGS) -c $< -o $@

-include $(DEP)          # header dependencies generated by -MMD

.PHONY: clean test
clean:
	rm -f $(OBJ) $(DEP) app

test: app
	./app
```

Recipe lines must start with a **tab**. `make` rebuilds only what changed; `-MMD -MP` makes the compiler write `.d` files so that editing a header recompiles the sources that include it.

### CMake

```cmake
# CMakeLists.txt
cmake_minimum_required(VERSION 3.21)
project(app LANGUAGES C)

set(CMAKE_C_STANDARD 23)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS OFF)

add_library(stack stack.c)
target_include_directories(stack PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})

add_executable(app main.c)
target_link_libraries(app PRIVATE stack)
target_compile_options(app PRIVATE -Wall -Wextra -Wpedantic)

enable_testing()
add_test(NAME app_runs COMMAND app)
```

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build
ctest --test-dir build
```

### Libraries

```sh
# Static library: an archive of object files, copied into the executable at link time
ar rcs libstack.a stack.o
gcc main.o -L. -lstack -o app

# Shared library: loaded at run time
gcc -fPIC -c stack.c
gcc -shared stack.o -o libstack.so
gcc main.o -L. -lstack -o app
LD_LIBRARY_PATH=. ./app
```

Link order matters with static libraries: a library must come *after* the objects that use it.

### Typical project layout

```text
project/
├── CMakeLists.txt  (or Makefile)
├── include/project/   public headers
├── src/               .c files and private headers
├── tests/             unit and integration tests
├── examples/
└── README.md
```

---

## 17. Standard Library Tour

The C standard library is small. C23 defines these headers:

| Header | Contents |
|---|---|
| `<assert.h>` | `assert`, `static_assert` |
| `<complex.h>` | Complex numbers |
| `<ctype.h>` | Character classification: `isalpha`, `isdigit`, `toupper`… |
| `<errno.h>` | `errno` and error codes |
| `<fenv.h>` | Floating-point environment (rounding, exceptions) |
| `<float.h>` | Limits of floating types: `DBL_MAX`, `DBL_EPSILON`… |
| `<inttypes.h>` | `PRId64`-style format macros, `strtoimax` |
| `<iso646.h>` | `and`, `or`, `not` spellings |
| `<limits.h>` | Limits of integer types: `INT_MAX`, `CHAR_BIT`… |
| `<locale.h>` | Localization |
| `<math.h>` | Mathematics |
| `<setjmp.h>` | Non-local jumps |
| `<signal.h>` | Signal handling |
| `<stdalign.h>` | `alignas`, `alignof` (keywords in C23) |
| `<stdarg.h>` | Variadic arguments |
| `<stdatomic.h>` | Atomic operations (C11) |
| `<stdbit.h>` | Bit utilities: count ones, leading zeros… (C23) |
| `<stdbool.h>` | `bool`, `true`, `false` (keywords in C23) |
| `<stdckdint.h>` | Checked integer arithmetic (C23) |
| `<stddef.h>` | `size_t`, `ptrdiff_t`, `NULL`, `offsetof`, `max_align_t`, `nullptr_t`, `unreachable` |
| `<stdint.h>` | Fixed-width integer types |
| `<stdio.h>` | Input/output |
| `<stdlib.h>` | Memory, conversions, random numbers, sorting, process control |
| `<stdnoreturn.h>` | `noreturn` (obsolescent in C23) |
| `<string.h>` | Strings and memory blocks |
| `<tgmath.h>` | Type-generic math macros |
| `<threads.h>` | Threads, mutexes, condition variables (C11) |
| `<time.h>` | Date and time |
| `<uchar.h>` | UTF-16/UTF-32 (and UTF-8 in C23) character types |
| `<wchar.h>`, `<wctype.h>` | Wide characters |

### `<stdlib.h>` highlights

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

typedef struct {
    const char *name;
    int         score;
} Player;

static int by_score_desc(const void *a, const void *b)
{
    const Player *pa = a, *pb = b;
    return (pb->score > pa->score) - (pb->score < pa->score);
}

static int by_name(const void *a, const void *b)
{
    return strcmp(((const Player *)a)->name, ((const Player *)b)->name);
}

static void goodbye(void) { puts("cleanup at exit"); }

int main(void)
{
    atexit(goodbye);                         /* run a function at normal termination */

    Player team[] = {{"mia", 71}, {"zoe", 93}, {"abe", 85}, {"kai", 64}};
    size_t n = sizeof team / sizeof team[0];

    qsort(team, n, sizeof team[0], by_score_desc);
    printf("top: %s (%d)\n", team[0].name, team[0].score);     /* zoe (93) */

    qsort(team, n, sizeof team[0], by_name);                    /* bsearch needs sorted data */
    Player key = {.name = "kai"};
    Player *hit = bsearch(&key, team, n, sizeof team[0], by_name);
    if (hit != NULL)
        printf("found %s with %d\n", hit->name, hit->score);

    srand((unsigned)time(NULL));             /* seed once */
    int die = rand() % 6 + 1;                /* simple but slightly biased; fine for games */
    printf("rolled %d\n", die);

    const char *home = getenv("HOME");       /* environment variable or NULL */
    printf("HOME=%s\n", home ? home : "(unset)");

    printf("abs(-5)=%d  labs=%ld\n", abs(-5), labs(-5L));
    div_t qr = div(17, 5);
    printf("17/5 = %d r %d\n", qr.quot, qr.rem);

    return EXIT_SUCCESS;                     /* exit() and return from main run atexit handlers */
}
```

Also in `<stdlib.h>`: `strtol`/`strtoul`/`strtoll`/`strtod`, `exit`/`abort`/`quick_exit`, `system`, `malloc` and friends. `rand()` is not suitable for cryptography or serious simulation — use the OS (`getrandom`, `arc4random`, `BCryptGenRandom`) or a real PRNG library.

### `<math.h>`

```c
#include <math.h>
#include <stdio.h>

int main(void)
{
    printf("sqrt(2)      = %.6f\n", sqrt(2.0));
    printf("pow(2, 10)   = %.0f\n", pow(2.0, 10.0));
    printf("hypot(3, 4)  = %.1f\n", hypot(3.0, 4.0));
    printf("exp(1)       = %.6f\n", exp(1.0));
    printf("log(e) log10(1000) log2(8) = %.0f %.0f %.0f\n",
           log(exp(1.0)), log10(1000.0), log2(8.0));
    printf("sin(pi/2)    = %.1f\n", sin(acos(-1.0) / 2));
    printf("floor ceil round trunc of -2.5: %.0f %.0f %.0f %.0f\n",
           floor(-2.5), ceil(-2.5), round(-2.5), trunc(-2.5));
    printf("fmod(7.5, 2) = %.1f\n", fmod(7.5, 2.0));
    printf("fabs(-3.2)   = %.1f\n", fabs(-3.2));
    printf("isnan(0.0/0.0) = %d, isinf(1e308*10) = %d\n",
           isnan(NAN) != 0, isinf(HUGE_VAL) != 0);
    return 0;
}
```

Each function comes in three flavors: `sqrt` (`double`), `sqrtf` (`float`), `sqrtl` (`long double`). On Linux, link with `-lm`.

### `<time.h>`

```c
#include <stdio.h>
#include <time.h>

int main(void)
{
    /* calendar time */
    time_t now = time(NULL);
    struct tm *local = localtime(&now);
    char buf[64];
    if (local != NULL && strftime(buf, sizeof buf, "%Y-%m-%d %H:%M:%S", local) > 0)
        printf("now: %s\n", buf);

    /* CPU time used by this process */
    clock_t start = clock();
    volatile double x = 0.0;
    for (int i = 0; i < 5000000; i++)
        x += i * 0.5;
    double cpu = (double)(clock() - start) / CLOCKS_PER_SEC;
    printf("loop took %.3f s CPU\n", cpu);

    /* high-resolution wall-clock time (C11) */
    struct timespec ts;
    if (timespec_get(&ts, TIME_UTC) == TIME_UTC)
        printf("epoch: %lld.%09ld\n", (long long)ts.tv_sec, ts.tv_nsec);
    return 0;
}
```

### `<assert.h>`

```c
#include <assert.h>

double average(const double *v, size_t n)
{
    assert(v != NULL);            /* documents and checks a precondition */
    assert(n > 0 && "average of empty array");
    /* ... */
}

static_assert(sizeof(int) >= 4, "this code assumes at least 32-bit int");  /* compile time */
```

`assert` aborts the program with a file/line message when the condition is false. Defining `NDEBUG` (e.g. `-DNDEBUG`) removes all assertions, so **never put side effects inside `assert`**. Use assertions for programmer errors (broken invariants), not for run-time conditions like bad user input or failed `malloc`.

### `<signal.h>`

```c
#include <signal.h>
#include <stdio.h>

static volatile sig_atomic_t stop_requested = 0;

static void on_sigint(int sig)
{
    (void)sig;
    stop_requested = 1;        /* handlers may do very little: set a flag and return */
}

int main(void)
{
    signal(SIGINT, on_sigint);
    puts("working... press Ctrl-C to stop");
    unsigned long ticks = 0;
    while (!stop_requested && ticks < 200000000UL)
        ticks++;
    printf("stopped after %lu ticks\n", ticks);
    return 0;
}
```

Inside a signal handler you may only call async-signal-safe functions — `printf` and `malloc` are **not** among them. On POSIX systems prefer `sigaction` over `signal`.

---

# Part III — Advanced C

## 18. Undefined Behavior

The C standard classifies behavior it does not fully pin down:

| Category | Meaning | Example |
|---|---|---|
| **Implementation-defined** | The compiler chooses and must document it | `sizeof(int)`, signedness of `char`, result of `>>` on negative values |
| **Unspecified** | One of several allowed outcomes; need not be documented or consistent | Order of evaluation of function arguments |
| **Undefined (UB)** | The standard imposes **no requirements at all** | Out-of-bounds access, signed overflow, use after free |

Undefined behavior does not mean "crashes" or "gives a garbage value". It means the compiler may assume it *never happens* and optimize on that assumption. The program may appear to work, crash, corrupt data, or change behavior with a different optimization level, compiler version or unrelated code edit.

### The most common sources of UB

| Undefined behavior | Example |
|---|---|
| Out-of-bounds array access | `int a[4]; a[4] = 0;` |
| Dereferencing a null, dangling or wild pointer | `int *p = NULL; *p = 1;` |
| Use after free / double free | `free(p); *p = 1;` |
| Reading an uninitialized automatic variable | `int x; return x;` |
| Signed integer overflow | `INT_MAX + 1` |
| Division by zero; `INT_MIN / -1` | `x / 0` |
| Shifting by a negative amount or ≥ the type's width | `1 << 32` with 32-bit `int` |
| Left-shifting a negative value | `-1 << 3` |
| Modifying an object twice without sequencing | `i = i++;` |
| Modifying a string literal or a `const` object | `char *s = "hi"; s[0] = 'H';` |
| Violating strict aliasing | `*(float *)&some_int` |
| Wrong `printf`/`scanf` format for the argument | `printf("%d", 3.14)` |
| Misaligned pointer access | `*(int *)(char_buf + 1)` |
| Pointer arithmetic outside an array (beyond one-past-end) | `a + 10` for `int a[4]` |
| Comparing pointers into different objects with `<` | `&x < &y` |
| Data race between threads | Unsynchronized write and read |
| Returning from a `noreturn` function; missing `return` whose value is used | |
| Calling a function through a pointer of the wrong type | |
| Overlapping `memcpy` or `restrict` arguments | `memcpy(p, p + 1, n)` |

### How compilers exploit UB

```c
/* 1. Signed overflow "cannot happen", so this is optimized to: return 1; */
int always_true(int x)
{
    return x + 1 > x;
}

/* 2. p was dereferenced, so it "cannot be null": the check is deleted */
int first(int *p)
{
    int v = *p;
    if (p == NULL)
        return -1;
    return v;
}

/* 3. The loop "cannot overflow", so the compiler may treat it as infinite-free
      and e.g. widen i to 64 bits; with unsigned i it would have to wrap. */
void fill(float *a, int n)
{
    for (int i = 0; i <= n; i++)     /* if n == INT_MAX, i++ overflows: UB */
        a[i] = 0.0f;
}
```

### Sequencing

Between two *sequence points* an object may be modified at most once, and its old value may be read only to compute the new one.

```c
i = i++;            /* UB */
a[i] = i++;         /* UB */
f(i++, i++);        /* UB */
x = i++ + i++;      /* UB */

i = i + 1;          /* fine */
a[i] = i; i++;      /* fine */
```

Sequencing is guaranteed at `;`, at `&&`, `||`, `,`, `?:` (after the first operand), and after all arguments are evaluated just before a function call.

### Strict aliasing

The compiler assumes that pointers to *different types* do not point to the same object (with exceptions: character types may alias anything; signed/unsigned variants and qualified versions of the same type are compatible). Code that reinterprets memory through an incompatible pointer type is UB:

```c
#include <stdint.h>
#include <stdio.h>
#include <string.h>

int main(void)
{
    float f = 1.0f;

    /* uint32_t bad = *(uint32_t *)&f;      UB: strict aliasing violation */

    uint32_t bits;
    memcpy(&bits, &f, sizeof bits);          /* correct: copy the bytes */
    printf("0x%08x\n", (unsigned)bits);      /* 0x3f800000 */

    union { float f; uint32_t u; } pun = {.f = 1.0f};
    printf("0x%08x\n", (unsigned)pun.u);     /* union punning is allowed in C (not in C++) */

    unsigned char *bytes = (unsigned char *)&f;   /* char types may inspect any object */
    for (size_t i = 0; i < sizeof f; i++)
        printf("%02x ", bytes[i]);
    putchar('\n');
    return 0;
}
```

`memcpy` of a small fixed size compiles to a single move instruction — there is no performance reason to cheat.

### Living with UB

1. Compile with `-Wall -Wextra` and fix every warning.
2. Test under sanitizers: `-fsanitize=address,undefined`.
3. Use static analysis (`-fanalyzer`, `clang-tidy`, `cppcheck`).
4. Know the escape hatches when you need defined behavior: `-fwrapv` (signed overflow wraps), `-fno-strict-aliasing`, `-fno-delete-null-pointer-checks`. The Linux kernel uses all three.
5. Use unsigned types when you want wrap-around; use checked arithmetic (`ckd_add`, [Chapter 29](#29-c23)) when you want overflow detection.

---

## 19. Memory Model and Object Representation

### Process memory layout

```text
high addresses
┌──────────────────────────┐
│          stack           │  automatic variables, return addresses; grows downward
│            ↓             │
│                          │
│            ↑             │
│           heap           │  malloc/free; grows upward
├──────────────────────────┤
│   .bss  (zero-init data) │  globals/statics initialized to zero
├──────────────────────────┤
│   .data (init data)      │  globals/statics with non-zero initializers
├──────────────────────────┤
│   .rodata                │  string literals, const data
├──────────────────────────┤
│   .text (code)           │  machine instructions (read-only, executable)
└──────────────────────────┘
low addresses
```

This layout is typical of Unix-like systems, not something the C standard requires.

```c
#include <stdio.h>
#include <stdlib.h>

int         g_init = 42;            /* .data   */
int         g_zero;                 /* .bss    */
const char *g_text = "literal";     /* the pointer is in .data, the characters in .rodata */

int main(void)
{
    static int s_local = 7;         /* .data   */
    int        local = 1;           /* stack   */
    int       *heap = malloc(sizeof *heap);   /* heap */

    printf(".rodata  %p  (string literal)\n", (void *)g_text);
    printf(".data    %p  (g_init)\n", (void *)&g_init);
    printf(".data    %p  (s_local)\n", (void *)&s_local);
    printf(".bss     %p  (g_zero)\n", (void *)&g_zero);
    printf("heap     %p\n", (void *)heap);
    printf("stack    %p  (local)\n", (void *)&local);

    free(heap);
    return 0;
}
```

### The stack

Each function call pushes a *stack frame* holding its locals, saved registers and return address. Consequences:

- Allocation is free (a pointer bump) and automatic.
- The stack is small (typically 1–8 MiB per thread). Large arrays and deep recursion overflow it.
- A local's address becomes invalid when the function returns.

### Alignment

Every type has an alignment requirement: its address must be a multiple of `alignof(T)`. Misaligned access is undefined behavior (a trap on some CPUs, slow on others).

```c
#include <stdalign.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    printf("alignof: char %zu, int %zu, double %zu, max_align_t %zu\n",
           alignof(char), alignof(int), alignof(double), alignof(max_align_t));

    alignas(64) unsigned char cache_line[64];          /* over-aligned local */
    printf("cache_line %% 64 = %zu\n", (size_t)((uintptr_t)cache_line % 64));

    double *simd = aligned_alloc(32, 32 * 8);          /* size must be a multiple of alignment */
    if (simd != NULL) {
        printf("simd %% 32 = %zu\n", (size_t)((uintptr_t)simd % 32));
        free(simd);
    }
    return 0;
}
```

### Endianness

Multi-byte integers are stored least-significant byte first (**little-endian**: x86, most ARM, RISC-V) or most-significant byte first (**big-endian**: network byte order, some older and embedded CPUs).

```c
#include <stdint.h>
#include <stdio.h>

/* Portable serialization: defined byte order, independent of the host */
static void put_u32_le(unsigned char *p, uint32_t v)
{
    p[0] = (unsigned char)(v);
    p[1] = (unsigned char)(v >> 8);
    p[2] = (unsigned char)(v >> 16);
    p[3] = (unsigned char)(v >> 24);
}

static uint32_t get_u32_le(const unsigned char *p)
{
    return (uint32_t)p[0]
         | (uint32_t)p[1] << 8
         | (uint32_t)p[2] << 16
         | (uint32_t)p[3] << 24;
}

int main(void)
{
    uint32_t x = 0x11223344;
    const unsigned char *b = (const unsigned char *)&x;
    printf("in memory: %02x %02x %02x %02x -> %s-endian host\n",
           b[0], b[1], b[2], b[3], b[0] == 0x44 ? "little" : "big");

    unsigned char wire[4];
    put_u32_le(wire, x);
    printf("round trip: 0x%08x\n", (unsigned)get_u32_le(wire));
    return 0;
}
```

Shifts operate on *values*, so this code is correct on any host. This is how file formats and network protocols should be read and written — not by `fwrite`-ing structs.

### Object representation, effective type, provenance

- Every object is a sequence of `sizeof(T)` bytes that can be examined through `unsigned char *` and copied with `memcpy`.
- Padding bytes have unspecified values; two equal structs may differ under `memcmp`.
- Memory from `malloc` has no type until you store into it; that store sets its **effective type**, which is what the strict-aliasing rule checks against.
- A pointer is more than an address: it carries **provenance** — the object it was derived from. A pointer one-past-the-end of `a` may compare equal to `&b` yet may not be used to access `b`. Converting pointers to `uintptr_t` and back is implementation-defined; keep such tricks to a minimum.

---

## 20. Data Structures and Design Patterns

C has no built-in containers and no classes. This chapter shows the idioms C programmers use instead.

### Singly linked list (and the pointer-to-pointer technique)

```c
#include <stdbool.h>
#include <stdio.h>
#include <stdlib.h>

typedef struct Node {
    int          value;
    struct Node *next;
} Node;

/* Insert before *link — works for the head and for any interior position */
static bool list_insert(Node **link, int value)
{
    Node *n = malloc(sizeof *n);
    if (n == NULL)
        return false;
    n->value = value;
    n->next  = *link;
    *link    = n;
    return true;
}

static bool list_append(Node **head, int value)
{
    Node **link = head;
    while (*link != NULL)
        link = &(*link)->next;           /* walk the *links*, not the nodes */
    return list_insert(link, value);
}

/* Remove every node matching pred — no special case for the head */
static void list_remove_if(Node **head, bool (*pred)(int))
{
    Node **link = head;
    while (*link != NULL) {
        Node *n = *link;
        if (pred(n->value)) {
            *link = n->next;
            free(n);
        } else {
            link = &n->next;
        }
    }
}

static Node *list_reverse(Node *head)
{
    Node *prev = NULL;
    while (head != NULL) {
        Node *next = head->next;
        head->next = prev;
        prev = head;
        head = next;
    }
    return prev;
}

static void list_print(const Node *head)
{
    for (const Node *n = head; n != NULL; n = n->next)
        printf("%d%s", n->value, n->next ? " -> " : "\n");
}

static void list_free(Node *head)
{
    while (head != NULL) {
        Node *next = head->next;
        free(head);
        head = next;
    }
}

static bool is_even(int v) { return v % 2 == 0; }

int main(void)
{
    Node *list = NULL;
    for (int i = 1; i <= 6; i++)
        if (!list_append(&list, i))
            return 1;
    list_print(list);                    /* 1 -> 2 -> 3 -> 4 -> 5 -> 6 */

    list_remove_if(&list, is_even);
    list_print(list);                    /* 1 -> 3 -> 5 */

    list = list_reverse(list);
    list_print(list);                    /* 5 -> 3 -> 1 */

    list_free(list);
    return 0;
}
```

### Hash map (string → int, separate chaining)

```c
#include <stdbool.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct Entry {
    char         *key;
    int           value;
    struct Entry *next;
} Entry;

typedef struct {
    Entry  **buckets;
    size_t   nbuckets;
    size_t   count;
} HashMap;

static uint64_t fnv1a(const char *s)                 /* FNV-1a, 64-bit */
{
    uint64_t h = 14695981039346656037ULL;
    for (; *s != '\0'; s++) {
        h ^= (unsigned char)*s;
        h *= 1099511628211ULL;
    }
    return h;
}

static HashMap *map_new(size_t nbuckets)
{
    HashMap *m = malloc(sizeof *m);
    if (m == NULL)
        return NULL;
    m->buckets = calloc(nbuckets, sizeof *m->buckets);
    if (m->buckets == NULL) {
        free(m);
        return NULL;
    }
    m->nbuckets = nbuckets;
    m->count    = 0;
    return m;
}

static bool map_set(HashMap *m, const char *key, int value)
{
    size_t i = fnv1a(key) % m->nbuckets;
    for (Entry *e = m->buckets[i]; e != NULL; e = e->next) {
        if (strcmp(e->key, key) == 0) {
            e->value = value;                        /* update existing key */
            return true;
        }
    }
    Entry *e = malloc(sizeof *e);
    if (e == NULL)
        return false;
    size_t len = strlen(key) + 1;
    e->key = malloc(len);
    if (e->key == NULL) {
        free(e);
        return false;
    }
    memcpy(e->key, key, len);                        /* the map owns a copy of the key */
    e->value = value;
    e->next  = m->buckets[i];
    m->buckets[i] = e;
    m->count++;
    return true;
}

static bool map_get(const HashMap *m, const char *key, int *out)
{
    size_t i = fnv1a(key) % m->nbuckets;
    for (const Entry *e = m->buckets[i]; e != NULL; e = e->next) {
        if (strcmp(e->key, key) == 0) {
            *out = e->value;
            return true;
        }
    }
    return false;
}

static void map_free(HashMap *m)
{
    if (m == NULL)
        return;
    for (size_t i = 0; i < m->nbuckets; i++) {
        Entry *e = m->buckets[i];
        while (e != NULL) {
            Entry *next = e->next;
            free(e->key);
            free(e);
            e = next;
        }
    }
    free(m->buckets);
    free(m);
}

int main(void)
{
    HashMap *m = map_new(64);
    if (m == NULL)
        return 1;

    const char *text[] = {"the", "cat", "saw", "the", "other", "cat", "the"};
    for (size_t i = 0; i < sizeof text / sizeof text[0]; i++) {
        int n = 0;
        map_get(m, text[i], &n);                     /* n stays 0 if the key is absent */
        if (!map_set(m, text[i], n + 1)) {
            map_free(m);
            return 1;
        }
    }

    int n;
    if (map_get(m, "the", &n))
        printf("the: %d\n", n);                      /* the: 3 */
    printf("distinct words: %zu\n", m->count);       /* 4 */

    map_free(m);
    return 0;
}
```

A production map would also resize when `count / nbuckets` grows too large.

### Generic containers, three ways

**1. `void *` + element size** — how `qsort` and `bsearch` work. Flexible, but loses type safety and inlining.

**2. Macros that generate typed code:**

```c
#include <stdio.h>
#include <stdlib.h>

#define VEC(T) struct { T *data; size_t len, cap; }

#define vec_push(v, x)                                                     \
    do {                                                                   \
        if ((v)->len == (v)->cap) {                                        \
            size_t ncap_ = (v)->cap ? (v)->cap * 2 : 8;                    \
            void *np_ = realloc((v)->data, ncap_ * sizeof *(v)->data);     \
            if (np_ == NULL)                                               \
                abort();                                                   \
            (v)->data = np_;                                               \
            (v)->cap  = ncap_;                                             \
        }                                                                  \
        (v)->data[(v)->len++] = (x);                                       \
    } while (0)

#define vec_free(v) (free((v)->data), (v)->data = NULL, (v)->len = (v)->cap = 0)

int main(void)
{
    VEC(double) temps = {0};
    VEC(const char *) names = {0};

    for (int i = 0; i < 20; i++)
        vec_push(&temps, 20.0 + i * 0.5);
    vec_push(&names, "alpha");
    vec_push(&names, "beta");

    printf("%zu temps, last %.1f; %zu names, first %s\n",
           temps.len, temps.data[temps.len - 1], names.len, names.data[0]);

    vec_free(&temps);
    vec_free(&names);
    return 0;
}
```

**3. Intrusive containers** — the link lives *inside* the element (the Linux kernel's approach):

```c
#include <stddef.h>
#include <stdio.h>

/* Recover a pointer to the enclosing struct from a pointer to one of its members */
#define container_of(ptr, type, member) \
    ((type *)((char *)(ptr) - offsetof(type, member)))

typedef struct ListNode {
    struct ListNode *prev, *next;
} ListNode;

static void list_init(ListNode *head) { head->prev = head->next = head; }   /* circular sentinel */

static void list_add_tail(ListNode *head, ListNode *n)
{
    n->prev = head->prev;
    n->next = head;
    head->prev->next = n;
    head->prev = n;
}

static void list_del(ListNode *n)
{
    n->prev->next = n->next;
    n->next->prev = n->prev;
}

typedef struct {
    int      id;
    ListNode link;          /* the element embeds its own list node: no extra allocation */
} Task;

int main(void)
{
    ListNode queue;
    list_init(&queue);

    Task tasks[] = {{.id = 1}, {.id = 2}, {.id = 3}};
    for (size_t i = 0; i < 3; i++)
        list_add_tail(&queue, &tasks[i].link);

    list_del(&tasks[1].link);

    for (ListNode *n = queue.next; n != &queue; n = n->next) {
        Task *t = container_of(n, Task, link);
        printf("task %d\n", t->id);                   /* 1, 3 */
    }
    return 0;
}
```

### Encapsulation: opaque types

Declare `typedef struct Thing Thing;` in the header, define the struct only in the `.c` file, and expose functions that take `Thing *`. See the stack module in [Chapter 16](#16-multi-file-projects-and-build-systems). This is C's equivalent of `private`.

### Polymorphism with function-pointer tables

```c
#include <stdio.h>

typedef struct Shape Shape;

typedef struct {
    const char *name;
    double (*area)(const Shape *self);
    double (*perimeter)(const Shape *self);
} ShapeVTable;

struct Shape {
    const ShapeVTable *vt;       /* every object points to its type's table */
};

/* "Derived types" embed the base as their FIRST member */
typedef struct { Shape base; double r; }    Circle;
typedef struct { Shape base; double w, h; } Rect;

#define PI 3.14159265358979323846

static double circle_area(const Shape *s)
{
    const Circle *c = (const Circle *)s;    /* valid: base is the first member */
    return PI * c->r * c->r;
}
static double circle_perimeter(const Shape *s)
{
    return 2 * PI * ((const Circle *)s)->r;
}
static double rect_area(const Shape *s)
{
    const Rect *r = (const Rect *)s;
    return r->w * r->h;
}
static double rect_perimeter(const Shape *s)
{
    const Rect *r = (const Rect *)s;
    return 2 * (r->w + r->h);
}

static const ShapeVTable CIRCLE_VT = {"circle", circle_area, circle_perimeter};
static const ShapeVTable RECT_VT   = {"rect",   rect_area,   rect_perimeter};

static Circle circle_make(double r)         { return (Circle){{&CIRCLE_VT}, r}; }
static Rect   rect_make(double w, double h) { return (Rect){{&RECT_VT}, w, h}; }

int main(void)
{
    Circle c = circle_make(1.0);
    Rect   r = rect_make(2.0, 3.0);
    const Shape *shapes[] = {&c.base, &r.base};

    for (size_t i = 0; i < 2; i++) {
        const Shape *s = shapes[i];
        printf("%-6s area %.2f perimeter %.2f\n",
               s->vt->name, s->vt->area(s), s->vt->perimeter(s));   /* dynamic dispatch */
    }
    return 0;
}
```

This is exactly how C++ virtual functions, GObject, the Linux VFS (`struct file_operations`) and CPython's type objects work.

### Callbacks with a context pointer

A C callback has no closure, so APIs pass an extra `void *` that is handed back to the callback:

```c
#include <stdio.h>

typedef void (*visit_fn)(int value, void *ctx);

static void for_each(const int *a, size_t n, visit_fn fn, void *ctx)
{
    for (size_t i = 0; i < n; i++)
        fn(a[i], ctx);
}

typedef struct {
    long sum;
    int  max;
} Stats;

static void accumulate(int value, void *ctx)
{
    Stats *s = ctx;                 /* recover the typed state */
    s->sum += value;
    if (value > s->max)
        s->max = value;
}

static void print_item(int value, void *ctx)
{
    printf("%s%d\n", (const char *)ctx, value);
}

int main(void)
{
    int data[] = {4, 8, 15, 16, 23, 42};
    Stats st = {.sum = 0, .max = data[0]};

    for_each(data, 6, accumulate, &st);
    printf("sum=%ld max=%d\n", st.sum, st.max);     /* sum=108 max=42 */
    for_each(data, 2, print_item, "item: ");
    return 0;
}
```

Always design callback APIs with a context parameter; without it, users are forced into global variables.

### Table-driven state machines

```c
#include <stdio.h>

typedef enum { ST_IDLE, ST_RUNNING, ST_PAUSED, ST_DONE, ST_COUNT } State;
typedef enum { EV_START, EV_PAUSE, EV_RESUME, EV_FINISH, EV_COUNT } Event;

static const char *const STATE_NAME[ST_COUNT] = {"IDLE", "RUNNING", "PAUSED", "DONE"};

/* next_state[current][event]; unlisted transitions keep the current state */
static const State NEXT[ST_COUNT][EV_COUNT] = {
    [ST_IDLE]    = {[EV_START]  = ST_RUNNING, [EV_PAUSE] = ST_IDLE,
                    [EV_RESUME] = ST_IDLE,    [EV_FINISH] = ST_IDLE},
    [ST_RUNNING] = {[EV_START]  = ST_RUNNING, [EV_PAUSE] = ST_PAUSED,
                    [EV_RESUME] = ST_RUNNING, [EV_FINISH] = ST_DONE},
    [ST_PAUSED]  = {[EV_START]  = ST_PAUSED,  [EV_PAUSE] = ST_PAUSED,
                    [EV_RESUME] = ST_RUNNING, [EV_FINISH] = ST_DONE},
    [ST_DONE]    = {[EV_START]  = ST_DONE,    [EV_PAUSE] = ST_DONE,
                    [EV_RESUME] = ST_DONE,    [EV_FINISH] = ST_DONE},
};

int main(void)
{
    const Event script[] = {EV_PAUSE, EV_START, EV_PAUSE, EV_RESUME, EV_FINISH, EV_START};
    State s = ST_IDLE;

    for (size_t i = 0; i < sizeof script / sizeof script[0]; i++) {
        State next = NEXT[s][script[i]];
        printf("%-8s --ev%d--> %s\n", STATE_NAME[s], (int)script[i], STATE_NAME[next]);
        s = next;
    }
    return 0;
}
```

### Scope-based cleanup (GNU extension)

GCC and Clang support `__attribute__((cleanup(fn)))`, which calls `fn(&variable)` when the variable goes out of scope — a limited form of RAII used by systemd and GLib:

```c
static void free_charp(char **p) { free(*p); }
#define AUTO_FREE __attribute__((cleanup(free_charp)))

void example(void)
{
    AUTO_FREE char *buf = malloc(256);
    if (buf == NULL)
        return;
    /* ... every return path frees buf automatically ... */
}
```

It is not standard C; a standard `defer` feature is under development ([Chapter 30](#30-beyond-c23)).

---

## 21. Type-Generic Programming

### `_Generic` (C11)

`_Generic` selects an expression at compile time based on the *type* of its first operand. It gives C a form of overloading.

```c
#include <stdio.h>

static void print_int(int v)           { printf("int: %d\n", v); }
static void print_long(long v)         { printf("long: %ld\n", v); }
static void print_double(double v)     { printf("double: %g\n", v); }
static void print_str(const char *v)   { printf("string: %s\n", v); }

#define print(x) _Generic((x),         \
        int:          print_int,       \
        long:         print_long,      \
        double:       print_double,    \
        char *:       print_str,       \
        const char *: print_str        \
    )(x)

#define TYPE_NAME(x) _Generic((x),     \
        _Bool: "bool",   char: "char",        int: "int",       \
        unsigned: "unsigned",  long: "long",  float: "float",   \
        double: "double",      char *: "char *",                \
        default: "something else")

int main(void)
{
    print(42);
    print(42L);
    print(3.14);
    print("hello");

    float f = 0;
    printf("%s %s %s %s\n", TYPE_NAME(f), TYPE_NAME('a'), TYPE_NAME(1u), TYPE_NAME(&f));
    /* float int unsigned something else   — note: 'a' has type int in C */
    return 0;
}
```

Details: the controlling expression is not evaluated; it undergoes lvalue conversion, so arrays decay to pointers and top-level qualifiers are dropped. No two associations may name compatible types. Only the selected branch is evaluated, but **all** branches must be valid expressions.

A neat trick: `(a) + (b)` has the common type of both operands, so one `_Generic` can dispatch on two arguments:

```c
#include <stdio.h>

static inline int    min_i(int a, int b)       { return a < b ? a : b; }
static inline long   min_l(long a, long b)     { return a < b ? a : b; }
static inline double min_d(double a, double b) { return a < b ? a : b; }

#define min(a, b) _Generic((a) + (b), \
        int: min_i, long: min_l, double: min_d)((a), (b))

int main(void)
{
    printf("%d %ld %.1f\n", min(3, 7), min(3L, 7), min(2, 1.5));   /* 3 3 1.5 */
    return 0;
}
```

Unlike the `MAX` macro from [Chapter 15](#15-the-preprocessor), each argument is evaluated exactly once.

### `<tgmath.h>`

`<tgmath.h>` uses the same mechanism so that `sqrt(x)` calls `sqrtf`, `sqrt` or `sqrtl` depending on the argument type.

### `typeof` and `auto` (C23)

`typeof(expr)` names the type of an expression without evaluating it; `auto` infers a variable's type from its initializer. Together they make macros type-safe:

```c
#include <stdio.h>

#define SWAP(a, b)                  \
    do {                            \
        typeof(a) swap_tmp_ = (a);  \
        (a) = (b);                  \
        (b) = swap_tmp_;            \
    } while (0)

int main(void)
{
    double x = 1.5, y = 2.5;
    const char *s = "left", *t = "right";

    SWAP(x, y);
    SWAP(s, t);
    printf("%.1f %.1f %s %s\n", x, y, s, t);   /* 2.5 1.5 right left */

    typeof(x) z = x * 2;                       /* double */
    auto count = 10;                           /* int   (C23) */
    printf("%.1f %d\n", z, count);
    return 0;
}
```

`typeof` was a GNU extension for decades (also spelled `__typeof__`) before C23 standardized it. A single-evaluation `MAX` still needs the GNU *statement expression* extension `({ … })`:

```c
#define MAX(a, b) ({ typeof(a) a_ = (a); typeof(b) b_ = (b); a_ > b_ ? a_ : b_; })
```

### Choosing a technique

| Technique | Type-safe | Fast | Debuggable | Use for |
|---|---|---|---|---|
| `void *` + size | No | Indirect calls | Yes | Library APIs (`qsort`), heterogeneous storage |
| Macros / `typeof` | Mostly | Yes (inlined) | Harder | Small utilities, typed containers |
| `_Generic` | Yes | Yes | Yes | Overloaded front-ends over real functions |
| Code generation / "template" headers | Yes | Yes | Yes | Large generic containers |

---

## 22. Bit Manipulation

### The basic toolkit

```c
#include <stdint.h>
#include <stdio.h>

#define BIT(n)            (1u << (n))
#define SET_BIT(x, n)     ((x) |=  BIT(n))
#define CLEAR_BIT(x, n)   ((x) &= ~BIT(n))
#define TOGGLE_BIT(x, n)  ((x) ^=  BIT(n))
#define TEST_BIT(x, n)    (((x) >> (n)) & 1u)

static void print_bits(uint8_t v)
{
    for (int i = 7; i >= 0; i--)
        putchar(((v >> i) & 1u) ? '1' : '0');
    putchar('\n');
}

/* Brian Kernighan's popcount: each iteration clears the lowest set bit */
static int popcount32(uint32_t x)
{
    int n = 0;
    while (x != 0) {
        x &= x - 1;
        n++;
    }
    return n;
}

static inline uint32_t rotl32(uint32_t x, unsigned n)
{
    n &= 31;
    return (x << n) | (x >> ((32 - n) & 31));     /* no UB when n == 0 */
}

int main(void)
{
    uint8_t flags = 0;
    SET_BIT(flags, 0);
    SET_BIT(flags, 5);
    print_bits(flags);                       /* 00100001 */
    TOGGLE_BIT(flags, 0);
    print_bits(flags);                       /* 00100000 */
    printf("bit 5 set? %u\n", (unsigned)TEST_BIT(flags, 5));

    /* extract and insert a field: bits 4..7 of a register */
    uint32_t reg = 0xABCD1234;
    uint32_t field = (reg >> 4) & 0xFu;               /* 0x3 */
    reg = (reg & ~(0xFu << 4)) | (0x9u << 4);         /* write 0x9 into the field */
    printf("field=%x reg=%08x\n", (unsigned)field, (unsigned)reg);   /* 3 abcd1294 */

    printf("popcount(0xF0F0)=%d\n", popcount32(0xF0F0));             /* 8 */
    printf("rotl(0x80000001,1)=%08x\n", (unsigned)rotl32(0x80000001u, 1)); /* 00000003 */

    unsigned v = 64;
    printf("%u is %sa power of two\n", v, (v != 0 && (v & (v - 1)) == 0) ? "" : "not ");
    return 0;
}
```

### Rules that keep you out of trouble

- Do bit manipulation on **unsigned** types. Right-shifting a negative signed value is implementation-defined; left-shifting one, or shifting into the sign bit, is undefined.
- A shift count must be in `0 … width-1`. `1 << 32` on a 32-bit `int` is UB.
- `1 << 31` is UB with 32-bit `int` (overflows into the sign bit); write `1u << 31`. For 64-bit masks write `1ULL << n` or `UINT64_C(1) << n`.
- Small types promote to `int` before `~` and `<<`: for `uint8_t x = 0xF0`, `~x` is `0xFFFFFF0F`, not `0x0F`. Cast the result back: `(uint8_t)~x`.
- `&`, `|`, `^` bind more loosely than `==`: always parenthesize `(x & MASK) == 0`.

### A bitset

```c
#include <limits.h>
#include <stdbool.h>
#include <stdio.h>

enum { NBITS = 200 };
#define WORD_BITS (sizeof(unsigned long) * CHAR_BIT)
#define NWORDS    ((NBITS + WORD_BITS - 1) / WORD_BITS)

typedef struct { unsigned long words[NWORDS]; } Bitset;

static void bitset_set(Bitset *b, size_t i)   { b->words[i / WORD_BITS] |=  1UL << (i % WORD_BITS); }
static void bitset_clear(Bitset *b, size_t i) { b->words[i / WORD_BITS] &= ~(1UL << (i % WORD_BITS)); }
static bool bitset_test(const Bitset *b, size_t i)
{
    return (b->words[i / WORD_BITS] >> (i % WORD_BITS)) & 1UL;
}

int main(void)
{
    Bitset seen = {0};
    bitset_set(&seen, 3);
    bitset_set(&seen, 150);
    bitset_clear(&seen, 3);
    printf("%d %d %zu bytes\n", bitset_test(&seen, 3), bitset_test(&seen, 150), sizeof seen);
    return 0;
}
```

### `<stdbit.h>` (C23)

C23 standardizes the operations that used to need compiler builtins (`__builtin_popcount`, `__builtin_clz`…):

```c
#include <stdbit.h>
#include <stdint.h>
#include <stdio.h>

int main(void)
{
    uint32_t x = 0x00F0u;
    printf("ones=%u leading0=%u trailing0=%u width=%u\n",
           (unsigned)stdc_count_ones(x),       /* 4  */
           (unsigned)stdc_leading_zeros(x),    /* 24 */
           (unsigned)stdc_trailing_zeros(x),   /* 4  */
           (unsigned)stdc_bit_width(x));       /* 8  */
    printf("single bit? %d  floor=%u ceil=%u\n",
           (int)stdc_has_single_bit(x),        /* 0   */
           (unsigned)stdc_bit_floor(x),        /* 128 */
           (unsigned)stdc_bit_ceil(x));        /* 256 */
    return 0;
}
```

The header also provides `__STDC_ENDIAN_NATIVE__`, `__STDC_ENDIAN_LITTLE__` and `__STDC_ENDIAN_BIG__` for compile-time endianness detection.

---

## 23. Floating-Point Arithmetic

Almost every platform uses IEEE 754: a `double` is 1 sign bit, 11 exponent bits and 52 fraction bits. Floating-point numbers are *binary fractions*, so most decimal fractions (0.1, 0.2, 0.3) cannot be represented exactly.

```c
#include <float.h>
#include <math.h>
#include <stdbool.h>
#include <stdio.h>

static bool nearly_equal(double a, double b, double rel_tol, double abs_tol)
{
    double diff = fabs(a - b);
    if (diff <= abs_tol)                              /* needed near zero */
        return true;
    return diff <= rel_tol * fmax(fabs(a), fabs(b));  /* scales with magnitude */
}

/* Kahan summation: tracks the rounding error and feeds it back */
static double kahan_sum_repeat(double value, long times)
{
    double sum = 0.0, comp = 0.0;
    for (long i = 0; i < times; i++) {
        double y = value - comp;
        double t = sum + y;
        comp = (t - sum) - y;
        sum = t;
    }
    return sum;
}

int main(void)
{
    double a = 0.1 + 0.2;
    printf("0.1 + 0.2 = %.17g\n", a);                    /* 0.30000000000000004 */
    printf("== 0.3?  %d\n", a == 0.3);                   /* 0 */
    printf("nearly?  %d\n", nearly_equal(a, 0.3, 1e-9, 1e-12));   /* 1 */

    float big = 16777216.0f;                             /* 2^24: float has 24 bits of mantissa */
    float bigger = big + 1.0f;
    printf("2^24 + 1 = %.1f\n", bigger);                 /* 16777216.0 — the 1 is lost */

    double naive = 0.0;
    for (long i = 0; i < 10000000; i++)
        naive += 0.1;
    printf("naive: %.10f\n", naive);                     /* 999999.9998389754 */
    printf("kahan: %.10f\n", kahan_sum_repeat(0.1, 10000000));   /* 1000000.0000000000 */

    double inf = INFINITY, nan = NAN;
    printf("inf > DBL_MAX: %d, nan == nan: %d, isnan: %d\n",
           inf > DBL_MAX, nan == nan, isnan(nan) != 0);  /* 1 0 1 */
    printf("epsilon = %g, min normal = %g, max = %g\n", DBL_EPSILON, DBL_MIN, DBL_MAX);
    printf("round-trip: %.17g, hex: %a\n", 0.1, 0.1);
    return 0;
}
```

### Rules of thumb

- **Never compare floats with `==`** unless you know the values are exact (small integers, results of assignment). Use a tolerance appropriate for your problem.
- **NaN is not equal to anything, including itself.** Test with `isnan`. Any arithmetic involving NaN yields NaN.
- Adding numbers of very different magnitude loses the small one. Sum small values first, or use Kahan summation.
- Subtracting nearly equal numbers destroys precision (*catastrophic cancellation*). Rearrange formulas.
- Floating-point addition is **not associative**: `(a + b) + c` may differ from `a + (b + c)`. For this reason compilers do not reorder it unless you pass `-ffast-math`, which also breaks NaN/infinity handling — use it only knowingly.
- `%.17g` prints a `double` so that it round-trips exactly; `%a` prints the exact binary value.
- **Do not use binary floating point for money.** Use integer cents, or a decimal library.
- Converting a floating value to an integer type that cannot represent it is undefined behavior. Range-check first.
- `float` saves memory and can be faster with SIMD, but accumulates error quickly; default to `double`.

### The floating-point environment

`<fenv.h>` exposes rounding modes and exception flags:

```c
#include <fenv.h>
#include <math.h>
#include <stdio.h>

int main(void)
{
    feclearexcept(FE_ALL_EXCEPT);
    volatile double zero = 0.0, one = 1.0;
    volatile double r = one / zero;                  /* raises FE_DIVBYZERO, yields inf */
    if (fetestexcept(FE_DIVBYZERO))
        printf("division by zero detected, result %f\n", r);

    printf("nearbyint(2.5) = %.0f\n", nearbyint(2.5));   /* 2: round-half-to-even by default */
    fesetround(FE_UPWARD);
    printf("nearbyint(2.5) = %.0f (FE_UPWARD)\n", nearbyint(2.5));   /* 3 */
    fesetround(FE_TONEAREST);
    return 0;
}
```

---

## 24. Error Handling Strategies

C has no exceptions. Errors are ordinary values that every caller must check.

### 1. Return codes

| Convention | Used by |
|---|---|
| `0` success, non-zero (or negative) error code | POSIX, most libraries |
| `NULL` on failure | Functions returning pointers (`malloc`, `fopen`) |
| `bool` success flag + output parameter | `bool parse_int(const char *, int *out)` |
| Sentinel value (`EOF`, `-1`, `SIZE_MAX`) | `getchar`, `read` |

Be consistent within a code base. Mark functions whose result must not be ignored with `[[nodiscard]]` (C23) or `__attribute__((warn_unused_result))`.

### 2. `errno`

Many library and system functions set the thread-local `errno` on failure. Rules: check `errno` **only after** a function has reported failure (or set it to 0 beforehand for functions like `strtol` whose return value alone is ambiguous), and save it before calling anything else.

```c
#include <errno.h>
#include <stdio.h>
#include <string.h>

int main(void)
{
    FILE *f = fopen("/no/such/file", "r");
    if (f == NULL) {
        int saved = errno;                           /* later calls may overwrite errno */
        fprintf(stderr, "fopen failed: %s (errno %d)\n", strerror(saved), saved);
        return 1;
    }
    fclose(f);
    return 0;
}
```

### 3. An error enum with messages

```c
#include <stdio.h>

typedef enum {
    CFG_OK = 0,
    CFG_ERR_OPEN,
    CFG_ERR_SYNTAX,
    CFG_ERR_RANGE,
} CfgError;

static const char *cfg_strerror(CfgError e)
{
    switch (e) {
    case CFG_OK:         return "success";
    case CFG_ERR_OPEN:   return "cannot open configuration file";
    case CFG_ERR_SYNTAX: return "syntax error";
    case CFG_ERR_RANGE:  return "value out of range";
    }
    return "unknown error";
}

static CfgError parse_port(const char *text, int *port)
{
    int value;
    char trailing;
    if (sscanf(text, "%d %c", &value, &trailing) != 1)
        return CFG_ERR_SYNTAX;
    if (value < 1 || value > 65535)
        return CFG_ERR_RANGE;
    *port = value;
    return CFG_OK;
}

int main(void)
{
    const char *inputs[] = {"8080", "80x", "70000"};
    for (size_t i = 0; i < 3; i++) {
        int port = 0;
        CfgError e = parse_port(inputs[i], &port);
        if (e != CFG_OK)
            printf("%-6s -> error: %s\n", inputs[i], cfg_strerror(e));
        else
            printf("%-6s -> port %d\n", inputs[i], port);
    }
    return 0;
}
```

### 4. Centralized cleanup with `goto`

When a function acquires several resources, a single exit path releases them in reverse order. This is the standard idiom in the Linux kernel and most large C projects:

```c
#include <stdio.h>
#include <stdlib.h>

enum { CHUNK = 64 * 1024 };

static int copy_file(const char *src_path, const char *dst_path)
{
    int    rc  = -1;                 /* assume failure until everything succeeded */
    FILE  *src = NULL;
    FILE  *dst = NULL;
    char  *buf = NULL;
    size_t n;

    src = fopen(src_path, "rb");
    if (src == NULL)
        goto cleanup;

    dst = fopen(dst_path, "wb");
    if (dst == NULL)
        goto cleanup;

    buf = malloc(CHUNK);
    if (buf == NULL)
        goto cleanup;

    while ((n = fread(buf, 1, CHUNK, src)) > 0) {
        if (fwrite(buf, 1, n, dst) != n)
            goto cleanup;
    }
    if (ferror(src))
        goto cleanup;

    rc = 0;

cleanup:
    free(buf);                                   /* free(NULL) is fine */
    if (dst != NULL && fclose(dst) != 0)
        rc = -1;                                 /* a failed close means lost data */
    if (src != NULL)
        fclose(src);
    return rc;
}

int main(int argc, char *argv[])
{
    if (argc != 3) {
        fprintf(stderr, "usage: %s SRC DST\n", argv[0]);
        return EXIT_FAILURE;
    }
    if (copy_file(argv[1], argv[2]) != 0) {
        perror("copy failed");
        return EXIT_FAILURE;
    }
    return EXIT_SUCCESS;
}
```

### 5. `setjmp` / `longjmp`

`longjmp` unwinds the stack to an earlier `setjmp` — a primitive exception mechanism. Nothing is cleaned up on the way, so any resource acquired between the two leaks.

```c
#include <setjmp.h>
#include <stdio.h>

static jmp_buf on_error;

static void process(int item)
{
    if (item == 3)
        longjmp(on_error, 42);        /* jump back; setjmp will "return" 42 */
    printf("processed %d\n", item);
}

static void process_all(void)
{
    for (int i = 0; i < 5; i++)
        process(i);                   /* the jump unwinds through this frame too */
}

int main(void)
{
    int code = setjmp(on_error);      /* returns 0 when called directly */
    if (code == 0) {
        process_all();
        puts("finished normally");
    } else {
        printf("recovered from error %d\n", code);
    }
    return 0;
}
```

Restrictions: locals modified between `setjmp` and `longjmp` have indeterminate values unless declared `volatile`; never jump into a function that has already returned. Use it rarely (deeply recursive parsers, interpreters).

### 6. Assertions vs. error handling

| Situation | Tool |
|---|---|
| A condition that should be impossible if the code is correct (invariant, precondition) | `assert` |
| A property checkable at compile time | `static_assert` |
| Anything that depends on the outside world (input, files, memory, network) | Run-time check + error return |
| Unrecoverable failure | Print a message to `stderr` and `exit(EXIT_FAILURE)` or `abort()` |

---

## 25. Concurrency

C11 added threads (`<threads.h>`), atomics (`<stdatomic.h>`) and `thread_local`. On POSIX systems the older and more widely used API is pthreads (`<pthread.h>`); the concepts map one-to-one. Compile and link with `-pthread`.

> **A data race — two threads accessing the same object without synchronization, at least one writing — is undefined behavior.**

### Threads and a mutex

```c
#include <stdio.h>
#include <threads.h>

#define NTHREADS 4
#define NITERS   100000

static long  counter = 0;
static mtx_t counter_lock;

static int worker(void *arg)
{
    (void)arg;
    for (int i = 0; i < NITERS; i++) {
        mtx_lock(&counter_lock);
        counter++;                       /* critical section */
        mtx_unlock(&counter_lock);
    }
    return 0;
}

int main(void)
{
    thrd_t threads[NTHREADS];

    if (mtx_init(&counter_lock, mtx_plain) != thrd_success)
        return 1;
    for (int i = 0; i < NTHREADS; i++)
        if (thrd_create(&threads[i], worker, NULL) != thrd_success)
            return 1;
    for (int i = 0; i < NTHREADS; i++)
        thrd_join(threads[i], NULL);     /* wait for the thread to finish */
    mtx_destroy(&counter_lock);

    printf("counter = %ld (expected %d)\n", counter, NTHREADS * NITERS);
    return 0;
}
```

Without the mutex, `counter++` (load, add, store) from several threads would lose updates.

### Atomics

For simple shared counters and flags, atomic types avoid the lock entirely:

```c
#include <stdatomic.h>
#include <stdio.h>
#include <threads.h>

static atomic_long hits = 0;
static atomic_bool stop = false;

static int worker(void *arg)
{
    (void)arg;
    for (int i = 0; i < 100000; i++)
        atomic_fetch_add(&hits, 1);          /* hits++ is also atomic for atomic types */
    return 0;
}

int main(void)
{
    thrd_t t[4];
    for (int i = 0; i < 4; i++)
        thrd_create(&t[i], worker, NULL);
    for (int i = 0; i < 4; i++)
        thrd_join(t[i], NULL);
    atomic_store(&stop, true);

    printf("hits = %ld\n", atomic_load(&hits));     /* 400000 */

    /* compare-and-swap: the building block of lock-free algorithms */
    atomic_int value = 5;
    int expected = 5;
    if (atomic_compare_exchange_strong(&value, &expected, 9))
        printf("swapped: %d\n", atomic_load(&value));   /* 9 */
    return 0;
}
```

Atomic operations default to sequentially consistent ordering (`memory_order_seq_cst`), which is the easiest to reason about. The `_explicit` variants accept weaker orderings (`relaxed`, `acquire`, `release`) for performance; use them only when you can prove correctness.

### Condition variables: a bounded queue

```c
#include <stdbool.h>
#include <stdio.h>
#include <threads.h>

#define CAP 4

typedef struct {
    int   items[CAP];
    int   head, tail, count;
    bool  closed;
    mtx_t lock;
    cnd_t not_empty;
    cnd_t not_full;
} Queue;

static void queue_put(Queue *q, int v)
{
    mtx_lock(&q->lock);
    while (q->count == CAP)                      /* always wait in a loop: wake-ups can be spurious */
        cnd_wait(&q->not_full, &q->lock);        /* atomically unlocks, sleeps, relocks */
    q->items[q->tail] = v;
    q->tail = (q->tail + 1) % CAP;
    q->count++;
    cnd_signal(&q->not_empty);
    mtx_unlock(&q->lock);
}

static bool queue_get(Queue *q, int *out)
{
    mtx_lock(&q->lock);
    while (q->count == 0 && !q->closed)
        cnd_wait(&q->not_empty, &q->lock);
    if (q->count == 0) {                         /* closed and drained */
        mtx_unlock(&q->lock);
        return false;
    }
    *out = q->items[q->head];
    q->head = (q->head + 1) % CAP;
    q->count--;
    cnd_signal(&q->not_full);
    mtx_unlock(&q->lock);
    return true;
}

static void queue_close(Queue *q)
{
    mtx_lock(&q->lock);
    q->closed = true;
    cnd_broadcast(&q->not_empty);                /* wake every waiting consumer */
    mtx_unlock(&q->lock);
}

static int consumer(void *arg)
{
    Queue *q = arg;
    long sum = 0;
    int v;
    while (queue_get(q, &v))
        sum += v;
    printf("consumer done, sum = %ld\n", sum);   /* 5050 */
    return 0;
}

int main(void)
{
    Queue q = {0};
    mtx_init(&q.lock, mtx_plain);
    cnd_init(&q.not_empty);
    cnd_init(&q.not_full);

    thrd_t t;
    if (thrd_create(&t, consumer, &q) != thrd_success)
        return 1;
    for (int i = 1; i <= 100; i++)
        queue_put(&q, i);
    queue_close(&q);
    thrd_join(t, NULL);

    cnd_destroy(&q.not_full);
    cnd_destroy(&q.not_empty);
    mtx_destroy(&q.lock);
    return 0;
}
```

### Thread-local storage and one-time initialization

```c
#include <stdio.h>
#include <threads.h>

static thread_local int tls_counter = 0;     /* each thread gets its own copy (C11: _Thread_local) */
static once_flag init_flag = ONCE_FLAG_INIT;

static void init_once(void) { puts("initialized exactly once"); }

static int worker(void *arg)
{
    call_once(&init_flag, init_once);        /* safe lazy initialization */
    for (int i = 0; i < 3; i++)
        tls_counter++;
    printf("thread %d: tls_counter = %d\n", *(int *)arg, tls_counter);   /* always 3 */
    return 0;
}

int main(void)
{
    thrd_t t[2];
    int ids[2] = {1, 2};
    for (int i = 0; i < 2; i++)
        thrd_create(&t[i], worker, &ids[i]);
    for (int i = 0; i < 2; i++)
        thrd_join(t[i], NULL);
    return 0;
}
```

### pthreads equivalents

| C11 `<threads.h>` | POSIX `<pthread.h>` |
|---|---|
| `thrd_create`, `thrd_join` | `pthread_create`, `pthread_join` |
| `mtx_init`, `mtx_lock`, `mtx_unlock` | `pthread_mutex_init`, `pthread_mutex_lock`, `pthread_mutex_unlock` |
| `cnd_wait`, `cnd_signal`, `cnd_broadcast` | `pthread_cond_wait`, `pthread_cond_signal`, `pthread_cond_broadcast` |
| `call_once` | `pthread_once` |
| `tss_create` / `thread_local` | `pthread_key_create` |
| — | `pthread_rwlock_*`, `pthread_barrier_*`, thread attributes, cancellation |

`<threads.h>` is optional (`__STDC_NO_THREADS__`); it is available with glibc, musl and recent MSVC, but not on macOS.

### Concurrency guidelines

- Share as little as possible. Prefer message passing (queues) to shared mutable state.
- Protect each piece of shared data with exactly one, documented, mutex.
- **Deadlock** needs a cycle of lock acquisition: always acquire multiple locks in the same global order.
- Keep critical sections short; never call unknown code (callbacks) while holding a lock.
- Many library functions are not thread-safe (`strtok`, `rand`, `localtime`, `strerror`). Use the re-entrant versions (`strtok_r`, `localtime_r`…).
- `volatile` does **not** make access atomic or thread-safe. Use `_Atomic` or a mutex.
- Test with ThreadSanitizer: `-fsanitize=thread`.

---

## 26. Performance and Optimization

### Method

1. **Write clear, correct code first.**
2. **Measure.** Use a profiler (`perf`, `gprof`, Instruments, VTune) on an optimized build with realistic input. Intuition about hot spots is usually wrong.
3. **Fix the algorithm and data layout** before micro-optimizing. O(n log n) beats a hand-tuned O(n²).
4. **Measure again**, and keep the change only if it helped.

### Let the compiler work

| Option | Effect |
|---|---|
| `-O2` | The standard release level |
| `-O3` | More aggressive inlining and vectorization; not always faster |
| `-Os` / `-Oz` | Optimize for size |
| `-march=native` | Use every instruction the build machine supports (not portable to older CPUs) |
| `-flto` | Link-time optimization: inlining across translation units |
| `-fprofile-generate` / `-fprofile-use` | Profile-guided optimization |
| `-DNDEBUG` | Remove assertions |

Help the optimizer: mark file-local functions `static`, pass read-only data as `const`, use `restrict` where pointers cannot alias, keep hot functions small, avoid needless indirection.

### Memory is the bottleneck

A cache miss costs about as much as a hundred simple instructions. Lay out data so that what is used together is stored together, and traverse memory sequentially.

```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

enum { N = 4000 };

int main(void)
{
    int (*grid)[N] = malloc(sizeof(int[N][N]));
    if (grid == NULL)
        return 1;
    for (int i = 0; i < N; i++)
        for (int j = 0; j < N; j++)
            grid[i][j] = i ^ j;

    long sum = 0;
    clock_t t0 = clock();
    for (int i = 0; i < N; i++)             /* row-major: matches memory layout */
        for (int j = 0; j < N; j++)
            sum += grid[i][j];
    clock_t t1 = clock();
    for (int j = 0; j < N; j++)             /* column-major: jumps N*4 bytes per step */
        for (int i = 0; i < N; i++)
            sum += grid[i][j];
    clock_t t2 = clock();

    printf("rows:    %.3f s\n", (double)(t1 - t0) / CLOCKS_PER_SEC);
    printf("columns: %.3f s   (sum %ld)\n", (double)(t2 - t1) / CLOCKS_PER_SEC, sum);
    free(grid);
    return 0;
}
```

On typical hardware the column-major loop is several times slower although it performs the same work.

**Array of structs vs. struct of arrays:**

```c
/* AoS: natural, but a loop that only needs x drags y, z, mass and name through the cache */
struct Particle { float x, y, z, mass; char name[32]; };
struct Particle particles[10000];

/* SoA: each field is contiguous — cache-friendly and easy to vectorize */
struct Particles {
    float x[10000], y[10000], z[10000], mass[10000];
    char  name[10000][32];
};
```

### Practical tips

- Hoist invariant work out of loops (`strlen(s)` in a loop condition makes it O(n²)).
- Avoid `malloc`/`free` in hot paths: reuse buffers, use arenas or pools.
- Prefer arrays to linked structures; pointer chasing defeats the prefetcher.
- Shrink structs (order members by size, use narrower types) so more fit per cache line.
- Avoid unpredictable branches in tight loops; lookup tables or branch-free arithmetic can help. `__builtin_expect(cond, 0)` hints the unlikely path (GCC/Clang).
- Use `memcpy`/`memset`/`memchr`: they are heavily optimized.
- In multithreaded code, avoid **false sharing**: per-thread counters in adjacent memory share a cache line; pad with `alignas(64)`.
- Read the generated assembly (`gcc -S -O2`, or [Compiler Explorer](https://godbolt.org)) when a hot spot matters.

---

## 27. Security and Defensive Programming

Most security vulnerabilities in C programs are memory-safety bugs. Know the classes:

| Vulnerability | Cause | Defense |
|---|---|---|
| **Buffer overflow** (stack/heap) | Writing past the end of an array | Track sizes; bounded functions; check every index |
| **Off-by-one** | `<=` instead of `<`; forgetting the `'\0'` | Half-open ranges `[0, n)`; `sizeof buf` not magic numbers |
| **Format string** | `printf(user_data)` | Always a literal format: `printf("%s", s)`; `-Wformat-security` |
| **Integer overflow** | `malloc(n * size)` wraps; `len + 1` wraps | Check before computing; `calloc`; `ckd_mul` (C23) |
| **Signedness errors** | Negative `int` length converted to huge `size_t` | Use `size_t` for sizes; validate before converting |
| **Use after free / double free** | Stale pointers | Clear ownership; null after free; sanitizers |
| **Uninitialized memory** | Reading before writing; leaking padding bytes | Initialize; `calloc`; `memset` structs before sending |
| **Injection** | Building shell commands/SQL from input: `system(user_string)` | Avoid `system`; pass argument vectors (`execv`) |
| **TOCTOU race** | Check a file, then open it | Open first, then check the descriptor (`fstat`) |
| **Information leak** | Secrets left in memory | `memset_explicit` (C23), `explicit_bzero` |

### Checking arithmetic before it overflows

```c
#include <limits.h>
#include <stdbool.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>

/* Unsigned: test with division, before multiplying */
static void *alloc_array(size_t count, size_t size)
{
    if (size != 0 && count > SIZE_MAX / size)
        return NULL;                       /* count * size would wrap */
    return malloc(count * size);
}

/* Signed: test against the limits, before adding */
static bool add_checked(int a, int b, int *out)
{
    if ((b > 0 && a > INT_MAX - b) || (b < 0 && a < INT_MIN - b))
        return false;
    *out = a + b;
    return true;
}

int main(void)
{
    void *p = alloc_array(SIZE_MAX / 2, 4);
    printf("huge allocation: %s\n", p ? "succeeded?!" : "rejected");
    free(p);

    int r;
    printf("INT_MAX + 1: %s\n", add_checked(INT_MAX, 1, &r) ? "ok" : "overflow");
    if (add_checked(40, 2, &r))
        printf("40 + 2 = %d\n", r);
    return 0;
}
```

In C23, `<stdckdint.h>` makes this trivial: `if (ckd_mul(&total, count, size)) { /* overflow */ }`.

### Validating input

```c
#include <stdbool.h>
#include <stdint.h>
#include <stdio.h>
#include <string.h>

/* Parse a length-prefixed record: [1 byte length][payload]. Never trust the length. */
static bool read_record(const unsigned char *buf, size_t buf_len,
                        char *out, size_t out_size)
{
    if (buf_len < 1)
        return false;
    size_t len = buf[0];
    if (len > buf_len - 1)          /* claimed length exceeds the data we actually have */
        return false;
    if (len >= out_size)            /* would not fit, including the terminator */
        return false;
    memcpy(out, buf + 1, len);
    out[len] = '\0';
    return true;
}

int main(void)
{
    const unsigned char good[] = {5, 'h', 'e', 'l', 'l', 'o'};
    const unsigned char evil[] = {200, 'h', 'i'};       /* lies about its length */
    char name[16];

    printf("good: %s\n", read_record(good, sizeof good, name, sizeof name) ? name : "rejected");
    printf("evil: %s\n", read_record(evil, sizeof evil, name, sizeof name) ? name : "rejected");
    return 0;
}
```

The 2014 Heartbleed bug was exactly this: a length field taken from the network and trusted.

### Hardening flags

```sh
gcc -O2 -Wall -Wextra -Wformat=2 -Wformat-security -Wconversion \
    -D_FORTIFY_SOURCE=2 -fstack-protector-strong -fPIE -pie \
    -Wl,-z,relro,-z,now  prog.c -o prog
```

| Mitigation | What it does |
|---|---|
| `-D_FORTIFY_SOURCE=2` (or `3`) | Adds bounds checks to `memcpy`, `strcpy`, `sprintf`… when sizes are known |
| `-fstack-protector-strong` | Stack canaries detect overwritten return addresses |
| `-fPIE -pie` | Position-independent executable, enabling full ASLR |
| `-Wl,-z,relro,-z,now` | Makes relocation tables read-only |
| `-fsanitize=…` | For testing and fuzzing builds (sometimes hardened production builds) |

### Guidelines

- Treat every byte from outside the program (files, network, environment, arguments) as hostile.
- Validate lengths and indices **before** using them.
- Keep buffers and their sizes together (in a struct), and pass them together.
- Prefer `snprintf` to `sprintf`/`strcpy`/`strcat`; never use `gets`.
- Compile with all warnings and treat them as errors; run tests under ASan and UBSan; fuzz parsers ([Chapter 32](#32-testing)).
- Follow a coding standard for critical code: **SEI CERT C** (security) or **MISRA C** (safety-critical embedded).

---

# Part IV — Modern C

"Modern C" means using what the language has gained since 1989 to write code that is clearer and safer: declare variables where they are used, fixed-width types, designated initializers, compound literals, `static inline` instead of macros, `_Generic`, `static_assert`, atomics — and, with C23, `nullptr`, `constexpr`, `typeof`, attributes and checked arithmetic.

## 28. C99, C11, and C17 in Review

### C99

| Feature | Example | Covered in |
|---|---|---|
| `//` comments | `// like this` | Ch. 3 |
| Declarations anywhere, and in `for` | `for (int i = 0; …)` | Ch. 7 |
| `long long`, `<stdint.h>`, `<inttypes.h>` | `int64_t`, `PRId64` | Ch. 4 |
| `_Bool` / `<stdbool.h>` | `bool ok = true;` | Ch. 4 |
| Designated initializers | `{.x = 1, [3] = 7}` | Ch. 9, 12 |
| Compound literals | `(struct Point){1, 2}` | Ch. 12 |
| Variable-length arrays | `int a[n];` | Ch. 9 |
| Flexible array members | `struct { size_t n; char data[]; }` | Ch. 12 |
| `inline` functions | `static inline int sq(int x)` | Ch. 8 |
| `restrict` | `void f(int *restrict p)` | Ch. 11 |
| Variadic macros | `#define LOG(...)` | Ch. 15 |
| `__func__` | `printf("%s\n", __func__);` | Ch. 15 |
| `snprintf`, `%zu`, `%a`, hex floats | `0x1.8p1` | Ch. 4, 14 |
| `<complex.h>`, `<tgmath.h>`, `<fenv.h>` | `double complex z;` | below, Ch. 21, 23 |
| `static` and qualifiers in array parameters | `void f(int a[static 10])` | Ch. 9 |
| Removed: implicit `int`, implicit function declarations | | |

```c
#include <complex.h>
#include <stdio.h>

int main(void)
{
    double complex z = 1.0 + 2.0 * I;
    double complex w = csqrt(-1.0);

    printf("z*z = %.1f%+.1fi\n", creal(z * z), cimag(z * z));        /* -3.0+4.0i */
    printf("|z| = %.3f, sqrt(-1) = %.1f%+.1fi\n", cabs(z), creal(w), cimag(w));
    printf("in function %s\n", __func__);
    return 0;
}
```

### C11

| Feature | Example | Covered in |
|---|---|---|
| `_Generic` | `_Generic((x), int: f, double: g)(x)` | Ch. 21 |
| `_Static_assert` | `static_assert(sizeof(int) == 4, "msg");` | Ch. 17 |
| `_Alignas`, `_Alignof`, `aligned_alloc` | `alignas(64) char buf[64];` | Ch. 19 |
| `_Noreturn` | `noreturn void die(void);` | Ch. 8 |
| Anonymous structs and unions | `struct { union { int i; float f; }; };` | Ch. 12 |
| `<threads.h>`, `_Thread_local` | `thrd_create(…)` | Ch. 25 |
| `<stdatomic.h>`, `_Atomic` | `atomic_int n;` | Ch. 25 |
| Unicode: `char16_t`, `char32_t`, `u8""`, `u""`, `U""` | `u8"héllo"` | Ch. 10 |
| `fopen` exclusive mode `"x"` | `fopen(p, "wx")` | Ch. 14 |
| `quick_exit`, `at_quick_exit`, `timespec_get` | | Ch. 17 |
| `gets` **removed** | Use `fgets` | Ch. 10 |
| Optional Annex K (`strcpy_s`, `printf_s`…) | Rarely implemented outside MSVC — do not rely on it | |
| Optional features macros | `__STDC_NO_VLA__`, `__STDC_NO_THREADS__`, `__STDC_NO_ATOMICS__` | |

### C17

C17 (also called C18) contains only corrections to C11. `__STDC_VERSION__` is `201710L`. It is the safest "modern baseline" today: every current GCC, Clang and MSVC supports it fully.

---

## 29. C23

C23 (ISO/IEC 9899:2024, `__STDC_VERSION__ == 202311L`) is the largest update since C99. Compile with `-std=c23` (older compilers: `-std=c2x`). GCC 15 uses C23 (`gnu23`) by default; support for individual features started arriving in GCC 13 and Clang 15–19, so check your compiler version.

### At a glance

| Area | What changed |
|---|---|
| **Keywords** | `bool`, `true`, `false`, `static_assert`, `alignas`, `alignof`, `thread_local` are real keywords — no headers needed |
| **Null pointer** | `nullptr` constant with type `nullptr_t` |
| **Constants** | `constexpr` objects |
| **Type inference** | `auto x = expr;`, `typeof(expr)`, `typeof_unqual(expr)` |
| **Attributes** | `[[nodiscard]]`, `[[maybe_unused]]`, `[[deprecated]]`, `[[fallthrough]]`, `[[noreturn]]`, `[[unsequenced]]`, `[[reproducible]]` |
| **Literals** | Binary `0b1010`, digit separators `1'000'000`, `u8'a'` character constants |
| **Enums** | Fixed underlying type: `enum E : uint8_t { … }` |
| **Initialization** | Empty initializer `= {}` (also for VLAs) |
| **Integers** | `_BitInt(N)` bit-precise integers; two's complement required |
| **Preprocessor** | `#embed`, `#elifdef`, `#elifndef`, `#warning`, `__VA_OPT__`, `__has_include`, `__has_c_attribute` |
| **Functions** | `int f()` now means `int f(void)`; K&R-style definitions removed; unnamed parameters allowed in definitions; variadic functions need no named parameter |
| **Statements** | Labels may precede declarations and appear at the end of a block |
| **Library** | `<stdbit.h>`, `<stdckdint.h>`, `memset_explicit`, `strdup`, `strndup`, `memccpy`, `unreachable()`, `%b` in `printf`/`scanf`, `free_sized`, `timegm` |
| **Removed / changed** | Trigraphs removed; `realloc(p, 0)` is undefined; `<stdnoreturn.h>` and `_Noreturn` obsolescent |

### A tour in code **(C23)**

```c
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>

constexpr size_t MAX_ITEMS = 8;              /* a typed, scoped compile-time constant */
constexpr double GOLDEN = 1.618033988749895;

enum Color : uint8_t { RED, GREEN, BLUE };   /* fixed underlying type: sizeof == 1 */

static_assert(sizeof(enum Color) == 1);      /* keyword; the message is optional */

[[nodiscard]] static int parse_digit(char c) /* warn if the result is ignored */
{
    return (c >= '0' && c <= '9') ? c - '0' : -1;
}

[[deprecated("use parse_digit instead")]]
[[maybe_unused]] static int old_parse(char c) { return c - '0'; }

static const char *describe(enum Color c)
{
    switch (c) {
    case RED:   return "red";
    case GREEN: return "green";
    case BLUE:  return "blue";
    }
    unreachable();                           /* tells the compiler this point cannot be reached */
}

static int classify(int n, [[maybe_unused]] int unused_for_now)
{
    int score = 0;
    switch (n) {
    case 2:
        score += 10;
        [[fallthrough]];                     /* intentional: silences -Wimplicit-fallthrough */
    case 1:
        score += 1;
        break;
    default:
        break;
    }
    return score;
}

int main(void)
{
    int items[MAX_ITEMS] = {};               /* empty initializer; a real array, not a VLA */
    bool ok = true;                          /* no <stdbool.h> */
    int *p = nullptr;                        /* typed null pointer constant */

    auto total = 0;                          /* type inferred from the initializer: int */
    typeof(items[0]) mask = 0b1010'1010;     /* typeof + binary literal + digit separator */
    long big = 1'000'000;

    for (size_t i = 0; i < MAX_ITEMS; i++) {
        items[i] = (int)(i * i);
        total += items[i];
    }

    if (p == nullptr && ok)
        printf("total=%d mask=%d big=%ld golden=%.3f\n", total, mask, big, GOLDEN);

    printf("digit=%d color=%s classify=%d\n",
           parse_digit('7'), describe(GREEN), classify(2, 0));
    printf("binary: %b\n", 10u);             /* 1010 — needs a C23-aware C library */
    return 0;
}
```

### `nullptr`

`NULL` may be defined as `0` or `((void *)0)`, which causes trouble in variadic calls (`printf("%p", NULL)` may pass an `int`) and in `_Generic`. `nullptr` always has pointer-like type `nullptr_t` and converts to any pointer type.

### `constexpr`

```c
constexpr int    WIDTH  = 80;
constexpr int    HEIGHT = 25;
constexpr int    CELLS  = WIDTH * HEIGHT;     /* usable in other constant expressions */
static char      screen[CELLS];               /* array size: OK */
constexpr double PI     = 3.14159265358979;
```

Compared with the alternatives: `#define` has no type or scope; `enum` works only for `int`-range integers; `const` objects are not constant expressions. C23 `constexpr` applies to **objects only** — there are no `constexpr` functions as in C++.

### Checked integer arithmetic — `<stdckdint.h>` **(C23)**

```c
#include <limits.h>
#include <stdckdint.h>
#include <stdio.h>

int main(void)
{
    int sum;
    if (ckd_add(&sum, INT_MAX, 1))             /* returns true if the result does not fit */
        puts("overflow detected");

    size_t bytes;
    if (!ckd_mul(&bytes, (size_t)1000, sizeof(double)))
        printf("need %zu bytes\n", bytes);

    unsigned char small;
    if (ckd_sub(&small, 10, 20))               /* operand types may differ from the result type */
        puts("10 - 20 does not fit in unsigned char");
    return 0;
}
```

### Bit-precise integers — `_BitInt` **(C23)**

```c
#include <stdio.h>

int main(void)
{
    unsigned _BitInt(24) rgb = 0xFFAA00uwb;   /* exactly 24 bits; 'wb'/'uwb' literal suffix */
    _BitInt(7) tiny = 63wb;                    /* range -64..63 */

    rgb += 0xFFuwb;                            /* no integer promotion: arithmetic stays 24-bit */
    printf("%06x %d\n", (unsigned)rgb, (int)tiny);   /* ffaaff 63 */
    return 0;
}
```

Useful for hardware registers, cryptography and FPGA-style code. Unsigned `_BitInt` wraps modulo 2ᴺ like other unsigned types.

> **Compiler support.** The tour above builds with GCC 13 or later (`-std=c2x`) and Clang 19 or later (earlier Clang versions lack `constexpr`). `<stdckdint.h>` and `_BitInt` need GCC 14 or a recent Clang; `#embed` needs GCC 15 or Clang 19.

### Smaller conveniences

```c
/* Variadic function with no named parameter, va_start with one argument */
void trace(...);

/* Unnamed parameter in a definition: no more (void)arg; */
static int on_event(void *, int code) { return code; }

/* Label followed directly by a declaration or the end of a block */
void f(int n)
{
    if (n < 0)
        goto done;
    /* ... */
done:
}

/* Storage-class specifiers on compound literals */
const int *table = (static const int[]){1, 2, 3};

/* Secure erasure that the optimizer may not remove */
memset_explicit(password, 0, sizeof password);

/* Feature testing */
#if __has_c_attribute(nodiscard)
    /* [[nodiscard]] is available */
#endif
```

### Migrating to C23

- Code that defined its own `bool`, `true`, `false`, `nullptr`, `typeof`, `constexpr` or `unreachable` will stop compiling: these are now keywords or standard macros.
- Old-style declarations `int f();` followed by calls with arguments are now errors, as are K&R definitions `int f(a) int a; { … }`.
- `<stdbool.h>`, `<stdalign.h>` and `<assert.h>`'s `static_assert` macro still exist, so C11-style code keeps working.
- Write feature tests against `__STDC_VERSION__ >= 202311L` when a code base must build in several modes.

---

## 30. Beyond C23

The committee (ISO/IEC JTC1/SC22/WG14) is working on the next revision, informally **C2y**, with publication expected around the end of the decade. Nothing is final until then. Features reported as integrated into the working draft (N3886, May 2026) include:

| Feature | WG14 paper | Sketch |
|---|---|---|
| `_Countof`, with a `countof` macro in `<stdcountof.h>` | N3369, N3469 | Number of elements of an array, rejecting pointers — replaces the `sizeof a / sizeof a[0]` idiom |
| Declarations in `if` | N3356 | `if (int n = compute(); n > 0) { … }` — the variable is also visible in the `else` branches |
| Named loops | N3355 | `outer: for (…) { for (…) { break outer; } }` — multi-level `break` and `continue` |
| Case ranges | N3370 | `case 1 ... 9:` (long a GNU extension) |
| `0o` octal prefix and delimited escapes | N3353 | `0o755`, `"\x{1F600}"`; the old leading-zero octal form stays but becomes obsolescent |
| `__COUNTER__` | N3457 | Standardizes the widely implemented counter macro |
| `strnlen`, `wcsnlen` | N3326 | Bounded string length, previously POSIX only |
| `defer` | N3734 | Run cleanup code when the enclosing scope exits |

Early support is appearing behind `-std=c2y` in GCC 15 and Clang 19 and later; `defer` in particular has only recent, experimental support. Treat all of these as previews: syntax and details may still change, so check your compiler's documentation before relying on any of them.

---

# Part V — Professional Practice

## 31. Debugging and Tooling

### Start with the compiler

Warnings are the cheapest bug detector you have. A sensible set:

```sh
-Wall -Wextra -Wpedantic -Wshadow -Wconversion -Wstrict-prototypes \
-Wmissing-prototypes -Wformat=2 -Wundef -Wnull-dereference
```

Build with two compilers (GCC and Clang) when you can: each catches things the other misses.

### Sanitizers

Sanitizers instrument the program and report errors at run time with a precise stack trace. They are the single most effective tool for C.

| Sanitizer | Flag | Detects | Typical slowdown |
|---|---|---|---|
| AddressSanitizer (ASan) | `-fsanitize=address` | Buffer overflows (heap, stack, globals), use after free, double free, leaks | ~2× |
| UndefinedBehaviorSanitizer (UBSan) | `-fsanitize=undefined` | Signed overflow, bad shifts, misaligned access, null dereference, out-of-range conversions | small |
| ThreadSanitizer (TSan) | `-fsanitize=thread` | Data races, lock-order inversions | 5–15× |
| MemorySanitizer (MSan, Clang) | `-fsanitize=memory` | Reads of uninitialized memory | ~3× |

```c
/* buggy.c — three classic bugs for the tools to find */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(void)
{
    char *name = malloc(8);
    if (name == NULL)
        return 1;
    strcpy(name, "Margaret");        /* BUG 1: 9 bytes into an 8-byte block */
    printf("%s\n", name);

    int *data = malloc(4 * sizeof *data);
    if (data == NULL)
        return 1;
    free(data);
    data[0] = 1;                     /* BUG 2: use after free */

    return 0;                        /* BUG 3: name is never freed (leak) */
}
```

```sh
$ gcc -g -fsanitize=address,undefined buggy.c -o buggy && ./buggy
==1234==ERROR: AddressSanitizer: heap-buffer-overflow on address 0x602000000018 ...
WRITE of size 9 at 0x602000000018 thread T0
    #0 ... in strcpy
    #1 ... in main buggy.c:11
0x602000000018 is located 0 bytes after 8-byte region [0x602000000010,0x602000000018)
allocated by thread T0 here:
    #1 ... in main buggy.c:8
```

ASan and TSan cannot be combined in one build; ASan + UBSan can. Add `-fno-omit-frame-pointer` for better stack traces and `-fno-sanitize-recover=all` to make every UBSan finding fatal (useful in CI).

### Valgrind

Valgrind runs an unmodified binary on a synthetic CPU. It is slower than ASan (10–50×) but needs no recompilation and also finds uninitialized reads.

```sh
gcc -g -O0 buggy.c -o buggy
valgrind --leak-check=full --show-leak-kinds=all --track-origins=yes ./buggy
```

### GDB (and LLDB)

Compile with `-g` (and `-O0` or `-Og`), then:

```sh
gdb ./prog            # or: gdb --args ./prog arg1 arg2
```

| GDB command | Short | Purpose |
|---|---|---|
| `run [args]` | `r` | Start the program |
| `break file.c:42` / `break func` | `b` | Set a breakpoint |
| `break func if x > 10` | | Conditional breakpoint |
| `continue` | `c` | Resume until the next breakpoint |
| `next` / `step` | `n` / `s` | Step over / step into |
| `finish` | `fin` | Run until the current function returns |
| `print expr` / `print *p` / `print arr[0]@10` | `p` | Evaluate an expression / struct / 10 array elements |
| `display expr` | | Print the expression after every step |
| `backtrace` | `bt` | Show the call stack |
| `frame N`, `up`, `down` | `f` | Select a stack frame |
| `info locals`, `info args` | | Show local variables / arguments |
| `watch var` | | Stop when `var` changes (data breakpoint) |
| `x/16xb ptr` | | Examine 16 bytes of memory in hex |
| `set var x = 5` | | Modify a variable |
| `layout src` | | Text UI with source view |
| `quit` | `q` | Exit |

**Post-mortem debugging:** enable core dumps (`ulimit -c unlimited`), then `gdb ./prog core` and `bt` shows where the program crashed. LLDB (the default on macOS) has equivalent commands (`b`, `r`, `n`, `s`, `bt`, `frame variable`).

### Static analysis and formatting

| Tool | What it does |
|---|---|
| `gcc -fanalyzer` | Path-sensitive analysis: leaks, double free, null dereference |
| `clang --analyze`, `scan-build` | Clang Static Analyzer |
| `clang-tidy` | Linter with hundreds of checks (`bugprone-*`, `cert-*`, `readability-*`) |
| `cppcheck` | Lightweight independent analyzer |
| `clang-format` | Automatic formatting from a `.clang-format` file — ends style debates |
| `include-what-you-use` | Finds missing and superfluous `#include`s |

### Logging and debug macros

```c
#include <stdio.h>

#ifdef NDEBUG
#define DBG(...) ((void)0)
#else
#define DBG(...)                                                         \
    do {                                                                 \
        fprintf(stderr, "[%s:%d %s] ", __FILE__, __LINE__, __func__);    \
        fprintf(stderr, __VA_ARGS__);                                    \
        fputc('\n', stderr);                                             \
    } while (0)
#endif

int main(void)
{
    int retries = 3;
    DBG("starting with %d retries", retries);
    DBG("done");
    return 0;
}
```

### A debugging method

1. **Reproduce** the bug reliably; reduce the input to the smallest failing case.
2. **Rebuild** with `-g -O0 -fsanitize=address,undefined` and run again — many bugs end here.
3. **Read the first error**, not the last; later failures are often consequences.
4. **Form a hypothesis** and test it with a breakpoint, a watchpoint or a log line.
5. **Fix the cause**, not the symptom — then add a regression test so it stays fixed.
6. If behavior changes with optimization level, suspect undefined behavior or uninitialized data, not a compiler bug.

---

## 32. Testing

C gives you no safety net at run time: a bug may corrupt memory silently and surface far from its cause, or never surface on your machine at all. Testing — combined with sanitizers — is how C projects earn confidence. SQLite, written in C, has several hundred times more test code than library code.

### Levels of testing

| Level | What is tested | Speed | Example |
|---|---|---|---|
| **Unit test** | One function or module in isolation | Milliseconds | `parse_int("42")` returns 42 |
| **Integration test** | Several modules working together, real dependencies | Fast–medium | Parser + symbol table + file reader |
| **System / end-to-end test** | The whole program through its external interface | Slower | Run the CLI on an input file, compare output and exit code |
| **Regression test** | A previously fixed bug | Any | The crashing input from bug #123 |
| **Smoke test** | "Does it start and do the basics?" | Fast | `./app --version` exits 0 |
| **Acceptance test** | Behavior the user or specification requires | Slow | Scenario scripts |

The **test pyramid** recommends many fast unit tests, fewer integration tests, and a small number of end-to-end tests.

Related vocabulary:

- **Black-box testing** derives cases from the specification; **white-box testing** derives them from the code's structure (branches, loops).
- **Functional tests** check *what* the code does; **non-functional tests** check performance, memory use, robustness.
- **Verification** asks "did we build it right?"; **validation** asks "did we build the right thing?".

### Qualities of a good test

A good unit test is **F.I.R.S.T.**:

- **Fast** — so that you run the suite constantly.
- **Isolated** — independent of other tests and of execution order; no shared state.
- **Repeatable** — same result every time, on every machine: no dependence on the clock, network, random seeds or leftover files.
- **Self-validating** — passes or fails on its own; nobody reads output to decide.
- **Timely** — written with (or before) the code it tests.

Structure each test as **Arrange – Act – Assert**: set up the inputs, call the code under test, check the result. One behavior per test, and a name that says what is being checked (`test_pop_on_empty_stack_returns_false`).

### A minimal test framework

You do not need a library to start. Forty lines of macros are enough:

```c
#include <stdbool.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

/* ---------- tiny test framework ---------- */
static int checks_run = 0;
static int checks_failed = 0;

#define CHECK(cond)                                                             \
    do {                                                                        \
        checks_run++;                                                           \
        if (!(cond)) {                                                          \
            checks_failed++;                                                    \
            fprintf(stderr, "    FAIL %s:%d: %s\n", __FILE__, __LINE__, #cond); \
        }                                                                       \
    } while (0)

#define CHECK_EQ_INT(expected, actual)                                          \
    do {                                                                        \
        long e_ = (expected), a_ = (actual);                                    \
        checks_run++;                                                           \
        if (e_ != a_) {                                                         \
            checks_failed++;                                                    \
            fprintf(stderr, "    FAIL %s:%d: %s: expected %ld, got %ld\n",      \
                    __FILE__, __LINE__, #actual, e_, a_);                       \
        }                                                                       \
    } while (0)

#define RUN_TEST(fn)                                                            \
    do {                                                                        \
        int failed_before_ = checks_failed;                                     \
        fn();                                                                   \
        printf("%s %s\n", checks_failed == failed_before_ ? "ok  " : "FAIL", #fn); \
    } while (0)

/* ---------- code under test ---------- */
static int clamp(int v, int lo, int hi)
{
    return v < lo ? lo : (v > hi ? hi : v);
}

/* Parse a decimal string into 0..255. Rejects empty strings, junk and overflow. */
static bool parse_u8(const char *s, uint8_t *out)
{
    if (s == NULL || *s == '\0')
        return false;
    unsigned value = 0;
    for (; *s != '\0'; s++) {
        if (*s < '0' || *s > '9')
            return false;
        value = value * 10 + (unsigned)(*s - '0');
        if (value > 255)
            return false;
    }
    *out = (uint8_t)value;
    return true;
}

/* ---------- tests ---------- */
static void test_clamp_inside_range_is_unchanged(void)
{
    CHECK_EQ_INT(5, clamp(5, 0, 10));
}

static void test_clamp_boundaries(void)          /* boundary values: where bugs live */
{
    CHECK_EQ_INT(0,  clamp(0, 0, 10));
    CHECK_EQ_INT(10, clamp(10, 0, 10));
    CHECK_EQ_INT(0,  clamp(-1, 0, 10));
    CHECK_EQ_INT(10, clamp(11, 0, 10));
}

static void test_parse_u8_table(void)            /* table-driven test */
{
    static const struct {
        const char *input;
        bool        ok;
        int         value;
    } cases[] = {
        {"0",    true,  0},
        {"7",    true,  7},
        {"255",  true,  255},      /* upper boundary */
        {"256",  false, 0},        /* just past it */
        {"",     false, 0},        /* empty */
        {"12a",  false, 0},        /* trailing junk */
        {"-1",   false, 0},        /* sign not accepted */
        {" 1",   false, 0},        /* leading space */
        {"99999999999999999999", false, 0},   /* would overflow unsigned */
    };

    for (size_t i = 0; i < sizeof cases / sizeof cases[0]; i++) {
        uint8_t out = 0;
        bool ok = parse_u8(cases[i].input, &out);
        CHECK(ok == cases[i].ok);
        if (ok && cases[i].ok)
            CHECK_EQ_INT(cases[i].value, out);
    }
}

static void test_parse_u8_rejects_null(void)
{
    uint8_t out;
    CHECK(!parse_u8(NULL, &out));
}

int main(void)
{
    RUN_TEST(test_clamp_inside_range_is_unchanged);
    RUN_TEST(test_clamp_boundaries);
    RUN_TEST(test_parse_u8_table);
    RUN_TEST(test_parse_u8_rejects_null);

    printf("%d checks, %d failed\n", checks_run, checks_failed);
    return checks_failed == 0 ? EXIT_SUCCESS : EXIT_FAILURE;   /* the exit code is the verdict */
}
```

The process **exit status** is what `make test`, CTest and CI systems look at: 0 means pass.

### Choosing test cases

You cannot test every input, so pick inputs that are likely to expose different bugs:

| Technique | Idea | For `parse_u8` |
|---|---|---|
| **Equivalence partitioning** | Split inputs into classes the code treats alike; test one from each | Valid number, non-digit, empty, too large |
| **Boundary value analysis** | Test at and just beyond every limit | `"0"`, `"255"`, `"256"` |
| **Error guessing** | Inputs that are historically troublesome | `NULL`, empty string, very long string, negative, whitespace |
| **Branch coverage** | Make every `if` go both ways | Each `return false` reached at least once |
| **State-based** | For stateful modules, cover the transitions | Stack: push on full, pop on empty, pop after push |

For C specifically, always consider: zero length, length one, maximum length, `NULL` pointers (where allowed), integer limits (`INT_MIN`, `INT_MAX`, `SIZE_MAX`), aliasing arguments, missing terminators, and **every error path** (allocation failure, I/O failure).

### Fixtures: setup and teardown

Tests that need the same starting state share a *fixture*. Each test gets a fresh one, so tests stay isolated:

```c
#include <assert.h>
#include <stdio.h>
#include <stdlib.h>

/* ----- module under test: a fixed-capacity ring buffer ----- */
typedef struct {
    int   *slots;
    size_t cap, head, count;
} Ring;

static Ring *ring_new(size_t cap)
{
    Ring *r = malloc(sizeof *r);
    if (r == NULL)
        return NULL;
    r->slots = malloc(cap * sizeof *r->slots);
    if (r->slots == NULL) {
        free(r);
        return NULL;
    }
    r->cap = cap;
    r->head = r->count = 0;
    return r;
}
static void ring_free(Ring *r) { if (r) { free(r->slots); free(r); } }

static int ring_push(Ring *r, int v)
{
    if (r->count == r->cap)
        return -1;
    r->slots[(r->head + r->count++) % r->cap] = v;
    return 0;
}
static int ring_pop(Ring *r, int *out)
{
    if (r->count == 0)
        return -1;
    *out = r->slots[r->head];
    r->head = (r->head + 1) % r->cap;
    r->count--;
    return 0;
}

/* ----- fixture ----- */
static Ring *fx;

static void setup(void)    { fx = ring_new(3); assert(fx != NULL); }
static void teardown(void) { ring_free(fx); fx = NULL; }

/* ----- tests ----- */
static void test_pop_on_empty_fails(void)
{
    int v;
    assert(ring_pop(fx, &v) == -1);
}

static void test_push_on_full_fails(void)
{
    assert(ring_push(fx, 1) == 0);
    assert(ring_push(fx, 2) == 0);
    assert(ring_push(fx, 3) == 0);
    assert(ring_push(fx, 4) == -1);
}

static void test_fifo_order_survives_wraparound(void)
{
    int v;
    assert(ring_push(fx, 1) == 0 && ring_push(fx, 2) == 0);
    assert(ring_pop(fx, &v) == 0 && v == 1);
    assert(ring_push(fx, 3) == 0 && ring_push(fx, 4) == 0);   /* wraps around */
    assert(ring_pop(fx, &v) == 0 && v == 2);
    assert(ring_pop(fx, &v) == 0 && v == 3);
    assert(ring_pop(fx, &v) == 0 && v == 4);
}

int main(void)
{
    void (*const tests[])(void) = {
        test_pop_on_empty_fails,
        test_push_on_full_fails,
        test_fifo_order_survives_wraparound,
    };
    for (size_t i = 0; i < sizeof tests / sizeof tests[0]; i++) {
        setup();
        tests[i]();
        teardown();
    }
    puts("all ring tests passed");
    return 0;
}
```

(Plain `assert` works as a test check as long as the tests are never built with `-DNDEBUG`; it stops at the first failure, which is fine for small suites.)

### Designing code to be testable

Testability is mostly a design property. Code is hard to test when it reaches out to the world on its own.

| Hard to test | Easier to test |
|---|---|
| Logic mixed with `printf`/`scanf`/file access | Pure functions that take inputs and return results; a thin I/O layer around them |
| Hidden dependencies: globals, `time(NULL)`, `rand()`, `getenv` called deep inside | Dependencies passed in as parameters, function pointers or a context struct |
| Functions that `exit()` on error | Functions that return an error code |
| One huge function | Small functions with one job each |
| Functions that read files by name | Functions that take a `FILE *` or a buffer and length |

**Testing `static` functions.** They are invisible to other translation units. Options: test them through the public API (preferred); `#include "module.c"` directly in the test file so the test shares its translation unit; or expose them through a private header guarded by `#ifdef UNIT_TEST`.

### Test doubles

A *test double* replaces a real dependency during a test:

| Double | What it does | Example |
|---|---|---|
| **Dummy** | Passed but never used | A `NULL` context pointer |
| **Stub** | Returns canned answers | `read_sensor()` that always returns 42 |
| **Fake** | A working but simplified implementation | In-memory "file system", fake clock you can advance |
| **Spy** | Records how it was called | Counts calls and remembers arguments |
| **Mock** | Pre-programmed with expectations and fails the test if they are not met | "`send()` must be called once with these bytes" |

C has no reflection, so substitution must be arranged explicitly. The techniques:

| Technique | How | Trade-off |
|---|---|---|
| **Function pointers / interface structs** (dependency injection) | The module calls through pointers supplied by its creator | Clean and explicit; small run-time cost; needs design up front |
| **Link-time substitution** | Link the test with `fake_net.o` instead of `net.o` | No code changes; one fake per test executable |
| **Linker wrapping** | `-Wl,--wrap=read_sensor` redirects calls to `__wrap_read_sensor` | Works on existing code; GNU ld / lld only |
| **Weak symbols** | Production defines `__attribute__((weak))` functions that tests override | Compiler-specific |
| **Preprocessor** | `#define malloc test_malloc` in test builds | Quick but fragile |

**Dependency injection with a fake clock and a failing allocator (stub + spy):**

```c
#include <assert.h>
#include <stdbool.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

/* ================= production code ================= */

/* The module's dependencies, made explicit */
typedef struct {
    time_t (*now)(void);
    void  *(*alloc)(size_t size);
    void   (*release)(void *p);
} Env;

typedef struct {
    const Env *env;
    char      *token;
    time_t     issued_at;
    int        ttl_seconds;
} Session;

static Session *session_open(const Env *env, const char *token, int ttl_seconds)
{
    Session *s = env->alloc(sizeof *s);
    if (s == NULL)
        return NULL;
    size_t len = strlen(token) + 1;
    s->token = env->alloc(len);
    if (s->token == NULL) {
        env->release(s);                 /* error path: must not leak the first block */
        return NULL;
    }
    memcpy(s->token, token, len);
    s->env = env;
    s->issued_at = env->now();
    s->ttl_seconds = ttl_seconds;
    return s;
}

static bool session_is_valid(const Session *s)
{
    return s->env->now() - s->issued_at < s->ttl_seconds;
}

static void session_close(Session *s)
{
    if (s == NULL)
        return;
    const Env *env = s->env;
    env->release(s->token);
    env->release(s);
}

/* What production would pass in */
static time_t real_now(void) { return time(NULL); }
static const Env REAL_ENV = {real_now, malloc, free};

/* ================= test doubles ================= */

static time_t fake_time;                        /* fake clock: the test controls time */
static time_t fake_now(void) { return fake_time; }

static int allocs, frees;                       /* spy: counts calls */
static int fail_after = -1;                     /* stub: fail the Nth allocation (-1 = never) */

static void *test_alloc(size_t size)
{
    if (fail_after == 0)
        return NULL;
    if (fail_after > 0)
        fail_after--;
    allocs++;
    return malloc(size);
}
static void test_release(void *p)
{
    if (p != NULL)
        frees++;
    free(p);
}

static const Env TEST_ENV = {fake_now, test_alloc, test_release};

static void reset_doubles(void)
{
    fake_time = 1000;
    allocs = frees = 0;
    fail_after = -1;
}

/* ================= tests ================= */

static void test_session_expires_exactly_at_ttl(void)
{
    reset_doubles();
    Session *s = session_open(&TEST_ENV, "abc", 60);
    assert(s != NULL);

    assert(session_is_valid(s));
    fake_time += 59;                             /* no sleeping: just move the clock */
    assert(session_is_valid(s));
    fake_time += 1;
    assert(!session_is_valid(s));                /* boundary: expired at exactly 60 s */

    session_close(s);
    assert(allocs == frees);                     /* spy: nothing leaked */
}

static void test_open_fails_cleanly_when_first_alloc_fails(void)
{
    reset_doubles();
    fail_after = 0;
    assert(session_open(&TEST_ENV, "abc", 60) == NULL);
    assert(allocs == 0 && frees == 0);
}

static void test_open_does_not_leak_when_second_alloc_fails(void)
{
    reset_doubles();
    fail_after = 1;                              /* first succeeds, second fails */
    assert(session_open(&TEST_ENV, "abc", 60) == NULL);
    assert(allocs == 1 && frees == 1);           /* the first block was released */
}

int main(void)
{
    test_session_expires_exactly_at_ttl();
    test_open_fails_cleanly_when_first_alloc_fails();
    test_open_does_not_leak_when_second_alloc_fails();

    Session *real = session_open(&REAL_ENV, "prod", 3600);   /* the same code with real deps */
    assert(real != NULL && session_is_valid(real));
    session_close(real);

    puts("all session tests passed");
    return 0;
}
```

Two things this buys you: time-dependent logic is tested instantly and deterministically, and **allocation-failure paths** — almost never exercised in production, and a classic source of leaks and crashes — are tested on purpose (*fault injection*).

**Linker wrapping** replaces a function without touching the production source:

```c
/* thermostat.c (production) calls:  int read_sensor(void);  */

/* test_thermostat.c */
#include <assert.h>
#include <stdbool.h>

int  __real_read_sensor(void);            /* the original, still reachable if needed */
bool heater_should_run(void);             /* function under test */

static int fake_reading;
int __wrap_read_sensor(void)              /* every call to read_sensor() lands here */
{
    return fake_reading;
}

int main(void)
{
    fake_reading = 15;  assert(heater_should_run());
    fake_reading = 25;  assert(!heater_should_run());
    return 0;
}
```

```sh
gcc thermostat.c test_thermostat.c -Wl,--wrap=read_sensor -o test_thermostat
```

### Test frameworks

For larger projects a framework adds test discovery, rich assertions, isolation, fixtures, mocking and machine-readable reports.

| Framework | Notes |
|---|---|
| **Unity** (+ **CMock**, **Ceedling**) | Tiny, pure C, popular in embedded; CMock generates mocks from headers |
| **CMocka** | Supports mocking via `--wrap` with `will_return` / `mock()`; setup/teardown; used by Samba, libssh |
| **Check** | Runs each test in a forked process, so a crash fails only that test |
| **Criterion** | Automatic test registration, parameterized tests, modern output |
| **µnit**, **greatest**, **minunit** | Single-header frameworks |
| **GoogleTest / Catch2 / doctest** | C++ frameworks often used to test C code through `extern "C"` |

The same test in Unity and in CMocka:

```c
/* test_math_unity.c */
#include "unity.h"
#include "mymath.h"

void setUp(void)    {}                 /* run before each test */
void tearDown(void) {}                 /* run after each test */

void test_add_small_numbers(void)
{
    TEST_ASSERT_EQUAL_INT(5, add(2, 3));
}

void test_divide_by_zero_reports_error(void)
{
    int result;
    TEST_ASSERT_FALSE(divide(1, 0, &result));
}

int main(void)
{
    UNITY_BEGIN();
    RUN_TEST(test_add_small_numbers);
    RUN_TEST(test_divide_by_zero_reports_error);
    return UNITY_END();
}
```

```c
/* test_math_cmocka.c */
#include <stdarg.h>
#include <stddef.h>
#include <setjmp.h>
#include <cmocka.h>

#include "mymath.h"

static void test_add_small_numbers(void **state)
{
    (void)state;
    assert_int_equal(add(2, 3), 5);
}

/* A mock: the test queues the value the wrapped function will return */
int __wrap_read_sensor(void) { return mock_type(int); }

static void test_heater_runs_when_cold(void **state)
{
    (void)state;
    will_return(__wrap_read_sensor, 15);
    assert_true(heater_should_run());
}

int main(void)
{
    const struct CMUnitTest tests[] = {
        cmocka_unit_test(test_add_small_numbers),
        cmocka_unit_test(test_heater_runs_when_cold),
    };
    return cmocka_run_group_tests(tests, NULL, NULL);
}
```

### Test-driven development (TDD)

TDD inverts the usual order:

1. **Red** — write a small test for behavior that does not exist yet; watch it fail.
2. **Green** — write the simplest code that makes it pass.
3. **Refactor** — clean up code and tests while everything stays green.

Repeat in cycles of a few minutes. Benefits: every line of code is covered by a test that was seen to fail, APIs are designed from the caller's point of view, and refactoring is safe. Even if you do not practice strict TDD, **write a failing test before fixing any bug** — it proves you understood the bug and prevents its return.

### Code coverage

Coverage measures which parts of the code your tests executed.

| Metric | Question |
|---|---|
| **Line / statement coverage** | Was each line executed? |
| **Branch coverage** | Did each `if`/`while`/`case` go each way? |
| **Function coverage** | Was each function called? |
| **Condition coverage / MC/DC** | Did each sub-condition independently affect the outcome? (Required for avionics, DO-178C level A) |

```sh
gcc --coverage -O0 -g mylib.c test_mylib.c -o test_mylib    # instrument
./test_mylib                                                 # run: writes .gcda files
gcov -b mylib.c                                              # per-line and branch report → mylib.c.gcov

lcov --capture --directory . --output-file coverage.info     # optional: HTML report
genhtml coverage.info --output-directory coverage-html
```

With Clang: `-fprofile-instr-generate -fcoverage-mapping`, then `llvm-profdata` and `llvm-cov`.

Read coverage correctly: low coverage proves code is **untested**; high coverage does **not** prove it is correct — a test can execute a line without checking its result. Use coverage to find gaps (often error paths), not as a target to game.

### Run the tests under sanitizers

A test that passes while reading freed memory is not a passing test. Build the test suite in at least these configurations:

```sh
gcc -g -O1 -fsanitize=address,undefined -fno-sanitize-recover=all ...   # memory errors + UB
gcc -g -O1 -fsanitize=thread ...                                        # data races
gcc -O2 -DNDEBUG ...                                                    # what you actually ship
```

Sanitizers turn "silent corruption" into "test failure", which multiplies the value of every test you already have.

### Property-based and differential testing

Instead of hand-picking examples, generate many random inputs and check **properties** that must always hold: round trips (`decode(encode(x)) == x`), invariants (output is sorted; length preserved), or agreement with a slower reference implementation (*differential testing*).

```c
#include <assert.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

/* ----- code under test ----- */
static void insertion_sort(int *a, size_t n)
{
    for (size_t i = 1; i < n; i++) {
        int key = a[i];
        size_t j = i;
        while (j > 0 && a[j - 1] > key) {
            a[j] = a[j - 1];
            j--;
        }
        a[j] = key;
    }
}

/* ----- deterministic PRNG: failures are reproducible from the seed ----- */
static uint32_t rng_state;
static uint32_t rng_next(void)                 /* xorshift32 */
{
    uint32_t x = rng_state;
    x ^= x << 13;
    x ^= x >> 17;
    x ^= x << 5;
    return rng_state = x;
}

static int cmp_int(const void *a, const void *b)
{
    int x = *(const int *)a, y = *(const int *)b;
    return (x > y) - (x < y);
}

int main(void)
{
    enum { ROUNDS = 2000, MAX_LEN = 64 };

    for (uint32_t seed = 1; seed <= ROUNDS; seed++) {
        rng_state = seed;
        size_t n = rng_next() % (MAX_LEN + 1);          /* includes n == 0 and n == 1 */
        int input[MAX_LEN], actual[MAX_LEN], expected[MAX_LEN];

        for (size_t i = 0; i < n; i++)
            input[i] = (int)(rng_next() % 21) - 10;     /* small range → many duplicates */
        memcpy(actual, input, sizeof input);
        memcpy(expected, input, sizeof input);

        insertion_sort(actual, n);
        qsort(expected, n, sizeof expected[0], cmp_int); /* reference implementation */

        /* Property 1: output is ordered */
        for (size_t i = 1; i < n; i++)
            assert(actual[i - 1] <= actual[i]);

        /* Property 2: same result as the reference (also proves it is a permutation) */
        if (memcmp(actual, expected, n * sizeof actual[0]) != 0) {
            fprintf(stderr, "mismatch with seed %u (n=%zu)\n", (unsigned)seed, n);
            return EXIT_FAILURE;
        }
    }
    printf("%d random cases passed\n", ROUNDS);
    return EXIT_SUCCESS;
}
```

Always use a **fixed or logged seed** so that a failure can be replayed.

### Fuzzing

A fuzzer generates inputs automatically, guided by coverage feedback, and keeps mutating the ones that reach new code. Combined with sanitizers it is extraordinarily good at finding memory bugs in parsers, decoders and protocol handlers.

```c
/* fuzz_parse.c — libFuzzer harness */
#include <stddef.h>
#include <stdint.h>

int parse_message(const uint8_t *data, size_t size);   /* the function to fuzz */

int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)
{
    parse_message(data, size);     /* must not crash, hang, leak or trip a sanitizer */
    return 0;
}
```

```sh
clang -g -O1 -fsanitize=fuzzer,address,undefined fuzz_parse.c parser.c -o fuzz_parse
./fuzz_parse corpus/ -max_total_time=300      # corpus/ holds seed inputs and grows over time
./fuzz_parse crash-3f2a...                    # replay a crashing input
```

Good practice: seed the corpus with real sample files; keep every crashing input as a regression test; run fuzzers continuously (e.g. OSS-Fuzz, ClusterFuzzLite). **AFL++** and **Honggfuzz** are the main alternatives and can also fuzz programs that read files or stdin.

### Integration and end-to-end tests

For command-line programs, drive the real binary and compare its output with an expected ("golden") file:

```sh
#!/bin/sh
# tests/run.sh — golden-file tests for ./wordcount
fail=0
for input in tests/cases/*.in; do
    expected="${input%.in}.out"
    if ./wordcount < "$input" | diff -u "$expected" - > /dev/null; then
        echo "ok   $input"
    else
        echo "FAIL $input"
        fail=1
    fi
done

# error handling is behavior too: a missing file must give a non-zero exit code
if ./wordcount /no/such/file 2> /dev/null; then
    echo "FAIL missing file should fail"
    fail=1
fi
exit $fail
```

Check **exit codes**, **stdout** and **stderr** separately. Keep golden files small and reviewable.

### Other techniques worth knowing

- **Static analysis** complements testing: it examines paths your tests never ran ([Chapter 31](#31-debugging-and-tooling)).
- **Mutation testing** (e.g. Mull, Dextool) makes small changes to your code (`<` → `<=`, `+` → `-`) and checks that some test fails. Surviving mutants reveal weak tests.
- **Compile-time tests**: `static_assert` on sizes, offsets and enum counts catches whole classes of errors before any test runs.
- **Performance regression tests / benchmarks**: time critical paths and fail when they slow down beyond a threshold.
- **Embedded code**: put hardware access behind a thin HAL interface and run the logic's unit tests on the host PC with fakes; reserve hardware-in-the-loop (HIL) tests for what truly needs the device.

### Automating: build system and CI

```make
# Makefile fragment
TESTS := test_stack test_parser

test: $(TESTS)
	@for t in $(TESTS); do ./$$t || exit 1; done

test_%: tests/test_%.c src/%.c
	$(CC) $(CFLAGS) -fsanitize=address,undefined -Isrc $^ -o $@
```

```cmake
# CMake + CTest
enable_testing()
add_executable(test_stack tests/test_stack.c src/stack.c)
target_include_directories(test_stack PRIVATE src)
add_test(NAME stack COMMAND test_stack)
```

```yaml
# .github/workflows/ci.yml — every push builds and tests in several configurations
name: ci
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        cc: [gcc, clang]
        flags: ["-O2", "-O1 -g -fsanitize=address,undefined"]
    steps:
      - uses: actions/checkout@v4
      - run: make test CC=${{ matrix.cc }} CFLAGS="-std=c17 -Wall -Wextra -Werror ${{ matrix.flags }}"
```

### Testing checklist

- [ ] Every public function has tests for normal, boundary and error cases.
- [ ] Every fixed bug has a regression test.
- [ ] Error paths (allocation failure, I/O failure, invalid input) are exercised.
- [ ] Tests are deterministic and independent of each other.
- [ ] The suite runs with one command and finishes quickly.
- [ ] The suite runs under ASan + UBSan (and TSan for threaded code).
- [ ] Coverage is measured and the gaps are understood.
- [ ] Anything that parses untrusted input is fuzzed.
- [ ] CI runs all of the above on every change, with more than one compiler.

---

## 33. Systems Programming with POSIX

ISO C stops at streams. Operating-system services — processes, file descriptors, sockets, memory mapping — come from platform APIs: **POSIX** on Linux, macOS and the BSDs, Win32 on Windows. With strict `-std=c17`/`-std=c23`, request the POSIX declarations by defining a feature-test macro before any `#include`:

```c
#define _POSIX_C_SOURCE 200809L
```

### File descriptors

```c
#define _POSIX_C_SOURCE 200809L
#include <fcntl.h>
#include <stdio.h>
#include <string.h>
#include <unistd.h>

int main(void)
{
    const char *path = "demo.txt";

    int fd = open(path, O_WRONLY | O_CREAT | O_TRUNC, 0644);
    if (fd == -1) {
        perror("open");
        return 1;
    }
    const char *msg = "written with write(2)\n";
    if (write(fd, msg, strlen(msg)) == -1) {     /* may write fewer bytes than asked: loop in real code */
        perror("write");
        close(fd);
        return 1;
    }
    close(fd);

    fd = open(path, O_RDONLY);
    if (fd == -1) {
        perror("open");
        return 1;
    }
    char buf[64];
    ssize_t n;
    while ((n = read(fd, buf, sizeof buf)) > 0)  /* 0 = end of file, -1 = error */
        fwrite(buf, 1, (size_t)n, stdout);
    close(fd);

    unlink(path);
    return 0;
}
```

### Processes and pipes

```c
#define _POSIX_C_SOURCE 200809L
#include <stdio.h>
#include <sys/wait.h>
#include <unistd.h>

int main(void)
{
    int fd[2];                                   /* fd[0] = read end, fd[1] = write end */
    if (pipe(fd) == -1) {
        perror("pipe");
        return 1;
    }

    pid_t pid = fork();                          /* duplicate the process */
    if (pid == -1) {
        perror("fork");
        return 1;
    }

    if (pid == 0) {                              /* child */
        close(fd[0]);
        dup2(fd[1], STDOUT_FILENO);              /* redirect stdout into the pipe */
        close(fd[1]);
        execlp("echo", "echo", "hello from the child", (char *)NULL);
        perror("execlp");                        /* reached only if exec failed */
        _exit(127);
    }

    close(fd[1]);                                /* parent */
    char buf[128];
    ssize_t n;
    while ((n = read(fd[0], buf, sizeof buf)) > 0)
        fwrite(buf, 1, (size_t)n, stdout);
    close(fd[0]);

    int status;
    waitpid(pid, &status, 0);                    /* reap the child: no zombies */
    if (WIFEXITED(status))
        printf("child exited with status %d\n", WEXITSTATUS(status));
    return 0;
}
```

### The rest of the map

| Area | Key calls | Header |
|---|---|---|
| Files and directories | `open`, `read`, `write`, `lseek`, `stat`, `opendir`, `readdir`, `mkdir`, `unlink` | `<fcntl.h>`, `<unistd.h>`, `<sys/stat.h>`, `<dirent.h>` |
| Processes | `fork`, `exec*`, `waitpid`, `_exit`, `getpid`, `posix_spawn` | `<unistd.h>`, `<sys/wait.h>`, `<spawn.h>` |
| Signals | `sigaction`, `sigprocmask`, `kill` | `<signal.h>` |
| Memory mapping | `mmap`, `munmap`, `mprotect` | `<sys/mman.h>` |
| Sockets | `socket`, `bind`, `listen`, `accept`, `connect`, `send`, `recv`, `getaddrinfo` | `<sys/socket.h>`, `<netdb.h>` |
| I/O multiplexing | `poll`, `select` (Linux: `epoll`; BSD/macOS: `kqueue`) | `<poll.h>` |
| Threads | `pthread_*` | `<pthread.h>` |
| Time | `clock_gettime`, `nanosleep` | `<time.h>` |
| Options parsing | `getopt` | `<unistd.h>` |
| Dynamic loading | `dlopen`, `dlsym` | `<dlfcn.h>` |

Two rules for system calls: **check every return value**, and remember that calls can be interrupted (`errno == EINTR`) or do partial work (`read`/`write` returning fewer bytes than requested).

---

## 34. Embedded and Freestanding C

A **hosted** implementation provides the full standard library and starts at `main`. A **freestanding** implementation (microcontroller firmware, kernels, bootloaders) guarantees only a subset of headers — `<stddef.h>`, `<stdint.h>`, `<limits.h>`, `<float.h>`, `<stdarg.h>`, `<stdbool.h>`, `<stdalign.h>`, `<stdnoreturn.h>`, `<iso646.h>`, plus `<stdbit.h>` and parts of `<string.h>` in C23 — and the entry point is whatever the platform defines. Build with `-ffreestanding -nostdlib`.

### Memory-mapped registers and `volatile`

```c
#include <stdint.h>

#define GPIOA_BASE   0x40020000u
#define GPIOA_MODER  (*(volatile uint32_t *)(GPIOA_BASE + 0x00u))
#define GPIOA_ODR    (*(volatile uint32_t *)(GPIOA_BASE + 0x14u))

#define LED_PIN      5u

static inline void led_init(void)
{
    GPIOA_MODER = (GPIOA_MODER & ~(3u << (LED_PIN * 2))) | (1u << (LED_PIN * 2));  /* output */
}

static inline void led_toggle(void)
{
    GPIOA_ODR ^= (1u << LED_PIN);
}
```

`volatile` tells the compiler that each read and write has side effects and must happen exactly as written: no caching the value in a register, no removing "redundant" accesses.

### Sharing data with interrupt handlers

```c
#include <stdbool.h>
#include <stdint.h>
#include <stdio.h>

/* Single-producer / single-consumer ring buffer: the ISR writes, the main loop reads. */
#define RB_SIZE 16u                         /* power of two → cheap index masking */

typedef struct {
    volatile uint8_t  data[RB_SIZE];
    volatile uint32_t head;                 /* written only by the producer (ISR) */
    volatile uint32_t tail;                 /* written only by the consumer (main loop) */
} RingBuf;

static RingBuf rx;

static bool rb_put(RingBuf *rb, uint8_t byte)            /* called from the ISR */
{
    uint32_t next = (rb->head + 1u) & (RB_SIZE - 1u);
    if (next == rb->tail)
        return false;                                    /* full: drop the byte */
    rb->data[rb->head] = byte;
    rb->head = next;
    return true;
}

static bool rb_get(RingBuf *rb, uint8_t *out)            /* called from the main loop */
{
    if (rb->tail == rb->head)
        return false;                                    /* empty */
    *out = rb->data[rb->tail];
    rb->tail = (rb->tail + 1u) & (RB_SIZE - 1u);
    return true;
}

/* On a real target this would be the UART interrupt handler */
static void uart_rx_isr(uint8_t received) { (void)rb_put(&rx, received); }

int main(void)
{
    const char *incoming = "hello";
    for (const char *p = incoming; *p != '\0'; p++)
        uart_rx_isr((uint8_t)*p);                        /* simulate interrupts on the host */

    uint8_t b;
    while (rb_get(&rx, &b))
        putchar(b);
    putchar('\n');
    return 0;
}
```

Because the logic has no hardware dependency, it can be unit-tested on a PC ([Chapter 32](#32-testing)).

### Embedded guidelines

- Use `<stdint.h>` types everywhere; `int` may be 16 bits.
- Avoid `malloc` (fragmentation, non-deterministic timing): prefer static allocation and fixed-size pools.
- Avoid recursion and VLAs; know your stack budget.
- `const` data goes to flash, not RAM — mark tables `static const`.
- Keep ISRs short: set a flag or enqueue data, do the work in the main loop.
- Variables shared with ISRs must be `volatile`, and multi-byte updates need interrupts disabled (or atomics).
- Do not use bit-fields to model registers (layout is implementation-defined); use masks and shifts.
- Floating point may be software-emulated and slow; consider fixed-point arithmetic.
- Safety-critical projects follow **MISRA C**.

---

## 35. Interoperability

C's simple, stable **ABI** (calling convention, data layout, symbol names) makes it the common denominator between languages.

### C and C++

A header usable from both:

```c
/* mylib.h */
#ifndef MYLIB_H
#define MYLIB_H

#include <stddef.h>

#ifdef __cplusplus
extern "C" {                  /* disable C++ name mangling for these declarations */
#endif

typedef struct MyLib MyLib;   /* opaque handle */

MyLib *mylib_create(void);
int    mylib_process(MyLib *lib, const char *data, size_t len);
void   mylib_destroy(MyLib *lib);

#ifdef __cplusplus
}
#endif

#endif /* MYLIB_H */
```

C is **not** a subset of C++. Differences that bite: C++ requires a cast from `void *`; `'a'` has type `char` in C++; C++ lacks `restrict`, VLAs and (before C++20) designated initializers; union type punning is undefined in C++; `class`, `new`, `template`… are valid identifiers only in C.

### Calling C from other languages

```c
/* stats.c  — build:  gcc -shared -fPIC stats.c -o libstats.so */
#include <stddef.h>

double mean(const double *values, size_t n)
{
    double sum = 0.0;
    for (size_t i = 0; i < n; i++)
        sum += values[i];
    return n ? sum / (double)n : 0.0;
}
```

```python
# use_stats.py
import ctypes

lib = ctypes.CDLL("./libstats.so")
lib.mean.argtypes = [ctypes.POINTER(ctypes.c_double), ctypes.c_size_t]
lib.mean.restype = ctypes.c_double

data = (ctypes.c_double * 4)(1.0, 2.0, 3.0, 6.0)
print(lib.mean(data, 4))      # 3.0
```

The same library can be called from Rust (`extern "C"`), Go (cgo), Java (JNI / FFM API), C# (P/Invoke), Zig, Swift and others.

### Designing a C API that others can bind to

- Expose opaque handles plus `create`/`destroy` functions; never expose struct layouts you may change.
- Use fixed-width types and explicit lengths; avoid `long`, bit-fields and variadic functions at the boundary.
- Report errors through return codes; never `longjmp` or abort across the boundary.
- State ownership of every pointer in the documentation; provide a `free` function for anything the library allocates.
- Prefix every public name (`mylib_…`) — C has no namespaces.
- Callbacks take a `void *user_data` argument.

---

## 36. Style and Best Practices

### Code

1. **Compile with warnings enabled and fix all of them.** `-Wall -Wextra` at minimum; `-Werror` in CI.
2. **Initialize every variable** at its declaration; declare it in the smallest scope that works.
3. **Check every return value** that can signal failure: `malloc`, `fopen`, `fread`, `scanf`, `snprintf`, system calls.
4. **Track sizes.** Pass a length with every pointer to a buffer. Use `sizeof buf`, never a repeated magic number.
5. **Use `size_t`** for sizes, counts and indices; fixed-width types for external data; `bool` for truth values.
6. **Use `const`** on everything that is not modified, especially pointer parameters.
7. **Make everything `static`** unless it is part of the module's interface.
8. **Prefer functions to macros**, `enum`/`constexpr` to `#define` constants.
9. **One owner per allocation.** Pair `x_new` with `x_free`; set pointers to `NULL` after freeing.
10. **Avoid global mutable state.** Pass context explicitly.
11. **Keep functions short** and single-purpose; return early on errors instead of nesting.
12. **Avoid cleverness.** `a[i] = i++`-style tricks, nested ternaries and dense pointer arithmetic are bugs waiting to happen.
13. **Do not cast to silence warnings** you do not understand; never cast the result of `malloc` in C.
14. **Use `sizeof *p`** rather than `sizeof(Type)` in allocations.
15. **Comment the *why***; the code already says what.

### Naming and layout

There is no single official style. Common conventions:

| Element | Typical convention |
|---|---|
| Functions, variables | `snake_case` |
| Types | `PascalCase` or `snake_case_t` (note: POSIX reserves the `_t` suffix) |
| Macros, enum constants | `UPPER_SNAKE_CASE` |
| Module prefix | `stack_push`, `stack_pop`, `STACK_MAX` |
| Private/static | No prefix needed, or a trailing underscore for macro-internal names |

Pick a style (Linux kernel, LLVM, Google, K&R…), encode it in `.clang-format`, and let the tool enforce it.

### Header hygiene

- Every header has an include guard and compiles on its own (includes what it needs).
- A `.c` file includes its own header **first**, proving the header is self-contained.
- Headers contain no definitions of non-inline functions or non-`extern` variables.
- Do not put `using`-style conveniences (short macro names, typedefs of other libraries' types) in public headers.

### Project habits

- Version control, code review and CI from day one.
- Automated tests run under sanitizers ([Chapter 32](#32-testing)).
- A single command builds everything and runs the tests.
- Treat compiler upgrades and new warnings as free code review.

---

## 37. Common Pitfalls

A catalogue of the mistakes every C programmer makes at least once.

| # | Pitfall | Wrong | Right |
|---|---|---|---|
| 1 | Assignment in a condition | `if (x = 0)` | `if (x == 0)` |
| 2 | Missing `break` in `switch` | falls into the next case | `break;` or `[[fallthrough]];` |
| 3 | Off-by-one loop | `for (i = 0; i <= n; i++) a[i]` | `i < n` |
| 4 | Forgetting the `'\0'` byte | `malloc(strlen(s))` | `malloc(strlen(s) + 1)` |
| 5 | `sizeof` on a pointer | `sizeof(p)` for an array parameter | pass the length |
| 6 | Comparing strings with `==` | `if (s == "yes")` | `if (strcmp(s, "yes") == 0)` |
| 7 | `strcmp` treated as boolean | `if (strcmp(a, b))` meaning "equal" | `== 0` |
| 8 | `char` holding `getchar()` | `char c = getchar();` | `int c = getchar();` |
| 9 | `scanf` without `&` or without width | `scanf("%d", n); scanf("%s", buf);` | `scanf("%d", &n); scanf("%31s", buf);` |
| 10 | Returning the address of a local | `return &local;` / `return local_array;` | allocate, or let the caller pass a buffer |
| 11 | Integer division | `double avg = sum / count;` | `(double)sum / count` |
| 12 | Signed/unsigned comparison | `if (len - 1 < 0)` with `size_t len` | `if (len == 0)` |
| 13 | Unsigned countdown | `for (size_t i = n - 1; i >= 0; i--)` | `for (size_t i = n; i-- > 0; )` |
| 14 | Macro without parentheses | `#define SQ(x) x * x` | `#define SQ(x) ((x) * (x))` |
| 15 | Macro argument with side effects | `MAX(i++, j)` | use a function |
| 16 | Semicolon after a control header | `while (x < 10);` | remove the `;` |
| 17 | `realloc` overwriting its argument | `p = realloc(p, n);` | assign to a temporary first |
| 18 | Using memory after `free` | `free(node); node = node->next;` | save `next` before freeing |
| 19 | `while (!feof(f))` | processes the last item twice | loop on the read function's result |
| 20 | Precedence of `&` vs `==` | `if (x & MASK == 0)` | `if ((x & MASK) == 0)` |
| 21 | `*p++` confusion | meant to increment the value | `(*p)++` |
| 22 | Octal literal by accident | `int zip = 02134;` | drop the leading zero |
| 23 | Float equality | `if (x == 0.1)` | compare with a tolerance |
| 24 | `strncpy` not terminating | `strncpy(dst, src, sizeof dst);` | `snprintf(dst, sizeof dst, "%s", src);` |
| 25 | Negative `char` to `<ctype.h>` | `isalpha(c)` | `isalpha((unsigned char)c)` |
| 26 | Uninitialized pointer | `int *p; *p = 5;` | point it at valid storage first |
| 27 | Shift too far | `1 << 40` | `1ULL << 40` |
| 28 | Modifying a string literal | `char *s = "abc"; s[0] = 'x';` | `char s[] = "abc";` |
| 29 | Wrong format specifier | `printf("%d", sizeof x);` | `printf("%zu", sizeof x);` |
| 30 | Side effects in `assert` | `assert(init() == 0);` | call first, then assert on the result |
| 31 | Two pointers declared on one line | `int* a, b;` (b is an `int`) | `int *a, *b;` |
| 32 | Array assignment / comparison | `a = b;`, `a == b` for arrays | `memcpy`, `memcmp` |
| 33 | Struct comparison with `memcmp` | padding bytes differ | compare field by field |
| 34 | Mismatched `malloc`/`free` | `free(p + 1)`, `free` of a stack object | free exactly what was allocated |
| 35 | `memcpy` on overlapping ranges | shifting data within one buffer | `memmove` |

Three of these deserve a closer look because the compiler says nothing:

```c
#include <stdio.h>
#include <string.h>

int main(void)
{
    /* #12 — unsigned arithmetic never goes negative */
    size_t len = 0;
    if (len - 1 > 100)
        puts("len - 1 wrapped around to a huge number");

    /* #13 — the idiomatic unsigned countdown */
    int a[] = {1, 2, 3};
    for (size_t i = sizeof a / sizeof a[0]; i-- > 0; )
        printf("%d ", a[i]);                         /* 3 2 1 */
    putchar('\n');

    /* #24 — strncpy leaves no terminator when the source is too long */
    char dst[4];
    strncpy(dst, "abcdefgh", sizeof dst);            /* dst is NOT a string now */
    dst[sizeof dst - 1] = '\0';                      /* the manual fix */
    printf("%s\n", dst);                             /* abc */

    snprintf(dst, sizeof dst, "%s", "abcdefgh");     /* simpler: always terminated */
    printf("%s\n", dst);                             /* abc */
    return 0;
}
```

---

# Part VI — Going Further

## 38. Algorithms and Data Structures

C's standard library gives you `qsort` and `bsearch` and nothing else, so C programmers implement the classics themselves. This chapter builds on the linked list, hash map and dynamic array from [Chapter 20](#20-data-structures-and-design-patterns).

### Complexity at a glance

| Structure / algorithm | Access | Search | Insert | Delete | Notes |
|---|---|---|---|---|---|
| Array | O(1) | O(n) | O(n) | O(n) | Contiguous, cache-friendly |
| Sorted array | O(1) | O(log n) | O(n) | O(n) | Binary search |
| Dynamic array (vector) | O(1) | O(n) | O(1) amortized at end | O(1) at end | Geometric growth |
| Linked list | O(n) | O(n) | O(1) at a known position | O(1) at a known position | Pointer chasing is slow in practice |
| Hash table | — | O(1) average | O(1) average | O(1) average | O(n) worst case |
| Binary search tree | — | O(log n) average | O(log n) average | O(log n) average | O(n) if unbalanced |
| Binary heap | O(1) minimum | O(n) | O(log n) | O(log n) remove-min | Priority queue |

| Sort | Best | Average | Worst | Extra memory | Stable |
|---|---|---|---|---|---|
| Insertion sort | O(n) | O(n²) | O(n²) | O(1) | Yes |
| Merge sort | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes |
| Quicksort | O(n log n) | O(n log n) | O(n²) | O(log n) | No |
| Heapsort | O(n log n) | O(n log n) | O(n log n) | O(1) | No |

### Searching and sorting

```c
#include <stdbool.h>
#include <stddef.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

/* Binary search in a sorted array. Returns the index, or -1 if absent. */
static ptrdiff_t binary_search(const int *a, size_t n, int key)
{
    size_t lo = 0, hi = n;                   /* the answer, if any, is in [lo, hi) */
    while (lo < hi) {
        size_t mid = lo + (hi - lo) / 2;     /* not (lo + hi) / 2: that can overflow */
        if (a[mid] < key)
            lo = mid + 1;
        else if (a[mid] > key)
            hi = mid;
        else
            return (ptrdiff_t)mid;
    }
    return -1;
}

/* First index whose element is >= key (n if there is none). */
static size_t lower_bound(const int *a, size_t n, int key)
{
    size_t lo = 0, hi = n;
    while (lo < hi) {
        size_t mid = lo + (hi - lo) / 2;
        if (a[mid] < key)
            lo = mid + 1;
        else
            hi = mid;
    }
    return lo;
}

/* Merge sort on [lo, hi): split, sort halves, merge through a scratch buffer. */
static void merge_sort_range(int *a, int *tmp, size_t lo, size_t hi)
{
    if (hi - lo < 2)
        return;
    size_t mid = lo + (hi - lo) / 2;
    merge_sort_range(a, tmp, lo, mid);
    merge_sort_range(a, tmp, mid, hi);

    size_t i = lo, j = mid, k = lo;
    while (i < mid && j < hi)
        tmp[k++] = (a[j] < a[i]) ? a[j++] : a[i++];   /* ties take the left element: stable */
    while (i < mid)
        tmp[k++] = a[i++];
    while (j < hi)
        tmp[k++] = a[j++];
    memcpy(a + lo, tmp + lo, (hi - lo) * sizeof *a);
}

static bool merge_sort(int *a, size_t n)
{
    if (n < 2)
        return true;
    int *tmp = malloc(n * sizeof *tmp);
    if (tmp == NULL)
        return false;
    merge_sort_range(a, tmp, 0, n);
    free(tmp);
    return true;
}

/* Quicksort on the inclusive range [lo, hi] with Hoare partitioning. */
static void quick_sort_range(int *a, ptrdiff_t lo, ptrdiff_t hi)
{
    while (lo < hi) {
        int pivot = a[lo + (hi - lo) / 2];
        ptrdiff_t i = lo - 1, j = hi + 1;
        for (;;) {
            do { i++; } while (a[i] < pivot);
            do { j--; } while (a[j] > pivot);
            if (i >= j)
                break;
            int t = a[i];
            a[i] = a[j];
            a[j] = t;
        }
        /* Recurse into the smaller part and loop on the larger: stack depth stays O(log n) */
        if (j - lo < hi - j) {
            quick_sort_range(a, lo, j);
            lo = j + 1;
        } else {
            quick_sort_range(a, j + 1, hi);
            hi = j;
        }
    }
}

static void quick_sort(int *a, size_t n)
{
    if (n > 1)
        quick_sort_range(a, 0, (ptrdiff_t)n - 1);
}

static int cmp_int(const void *x, const void *y)
{
    int a = *(const int *)x, b = *(const int *)y;
    return (a > b) - (a < b);
}

int main(void)
{
    int sorted[] = {2, 3, 5, 5, 5, 8, 13, 21};
    size_t n = sizeof sorted / sizeof sorted[0];
    printf("index of 13: %td, of 4: %td\n",
           binary_search(sorted, n, 13), binary_search(sorted, n, 4));   /* 6, -1 */
    printf("first 5 at %zu, 5 occurs %zu times\n",
           lower_bound(sorted, n, 5),
           lower_bound(sorted, n, 6) - lower_bound(sorted, n, 5));        /* 2, 3 */

    /* Check both sorts against qsort on random data */
    enum { ROUNDS = 500, MAX_LEN = 200 };
    srand(1);
    for (int round = 0; round < ROUNDS; round++) {
        int a[MAX_LEN], b[MAX_LEN], ref[MAX_LEN];
        size_t len = (size_t)rand() % (MAX_LEN + 1);
        for (size_t i = 0; i < len; i++)
            a[i] = b[i] = ref[i] = rand() % 50;
        qsort(ref, len, sizeof ref[0], cmp_int);
        quick_sort(a, len);
        if (!merge_sort(b, len))
            return EXIT_FAILURE;
        if (memcmp(a, ref, len * sizeof a[0]) != 0 || memcmp(b, ref, len * sizeof b[0]) != 0) {
            printf("mismatch in round %d\n", round);
            return EXIT_FAILURE;
        }
    }
    puts("merge sort and quicksort agree with qsort");
    return EXIT_SUCCESS;
}
```

In practice, call `qsort` unless profiling shows it matters: its comparison callback prevents inlining, so a hand-written or macro-generated sort for a concrete type is often two to three times faster.

### Binary heap (priority queue)

A binary heap is a complete binary tree stored in an array: the children of index `i` are at `2i + 1` and `2i + 2`, the parent at `(i - 1) / 2`. In a min-heap every parent is ≤ its children, so the minimum is always at index 0.

```c
#include <stdbool.h>
#include <stdio.h>
#include <stdlib.h>

typedef struct {
    int    *data;
    size_t  len, cap;
} Heap;

static bool heap_push(Heap *h, int value)
{
    if (h->len == h->cap) {
        size_t cap = h->cap ? h->cap * 2 : 16;
        int *p = realloc(h->data, cap * sizeof *p);
        if (p == NULL)
            return false;
        h->data = p;
        h->cap  = cap;
    }
    size_t i = h->len++;
    while (i > 0) {                              /* sift up */
        size_t parent = (i - 1) / 2;
        if (h->data[parent] <= value)
            break;
        h->data[i] = h->data[parent];
        i = parent;
    }
    h->data[i] = value;
    return true;
}

static bool heap_pop(Heap *h, int *out)
{
    if (h->len == 0)
        return false;
    *out = h->data[0];
    int last = h->data[--h->len];
    size_t i = 0;
    for (;;) {                                   /* sift down */
        size_t child = 2 * i + 1;
        if (child >= h->len)
            break;
        if (child + 1 < h->len && h->data[child + 1] < h->data[child])
            child++;                             /* pick the smaller child */
        if (last <= h->data[child])
            break;
        h->data[i] = h->data[child];
        i = child;
    }
    h->data[i] = last;
    return true;
}

int main(void)
{
    Heap h = {0};
    int jobs[] = {42, 7, 19, 3, 25, 7, 1};
    for (size_t i = 0; i < sizeof jobs / sizeof jobs[0]; i++)
        if (!heap_push(&h, jobs[i]))
            return 1;

    int v;
    while (heap_pop(&h, &v))                     /* popping everything is heapsort */
        printf("%d ", v);                        /* 1 3 7 7 19 25 42 */
    putchar('\n');
    free(h.data);
    return 0;
}
```

### Binary search tree

```c
#include <stdbool.h>
#include <stdio.h>
#include <stdlib.h>

typedef struct Tree {
    int          key;
    struct Tree *left, *right;
} Tree;

static bool tree_insert(Tree **root, int key)
{
    while (*root != NULL) {                      /* walk down, remembering the link to update */
        if (key == (*root)->key)
            return true;                         /* already present */
        root = key < (*root)->key ? &(*root)->left : &(*root)->right;
    }
    Tree *n = malloc(sizeof *n);
    if (n == NULL)
        return false;
    *n = (Tree){.key = key};
    *root = n;
    return true;
}

static bool tree_contains(const Tree *t, int key)
{
    while (t != NULL) {
        if (key == t->key)
            return true;
        t = key < t->key ? t->left : t->right;
    }
    return false;
}

static bool tree_remove(Tree **root, int key)
{
    while (*root != NULL && (*root)->key != key)
        root = key < (*root)->key ? &(*root)->left : &(*root)->right;
    Tree *n = *root;
    if (n == NULL)
        return false;

    if (n->left == NULL) {
        *root = n->right;                        /* zero or one child */
    } else if (n->right == NULL) {
        *root = n->left;
    } else {
        Tree **succ = &n->right;                 /* two children: find the in-order successor */
        while ((*succ)->left != NULL)
            succ = &(*succ)->left;
        Tree *s = *succ;
        *succ = s->right;                        /* unlink it ... */
        s->left  = n->left;                      /* ... and put it in n's place */
        s->right = n->right;
        *root = s;
    }
    free(n);
    return true;
}

static void tree_print_inorder(const Tree *t)    /* left, node, right: keys in ascending order */
{
    if (t == NULL)
        return;
    tree_print_inorder(t->left);
    printf("%d ", t->key);
    tree_print_inorder(t->right);
}

static int tree_height(const Tree *t)
{
    if (t == NULL)
        return 0;
    int l = tree_height(t->left), r = tree_height(t->right);
    return 1 + (l > r ? l : r);
}

static void tree_free(Tree *t)                   /* post-order: children before the node */
{
    if (t == NULL)
        return;
    tree_free(t->left);
    tree_free(t->right);
    free(t);
}

int main(void)
{
    Tree *root = NULL;
    int keys[] = {50, 30, 70, 20, 40, 60, 80, 35, 45};
    for (size_t i = 0; i < sizeof keys / sizeof keys[0]; i++)
        if (!tree_insert(&root, keys[i]))
            return 1;

    tree_print_inorder(root);                    /* 20 30 35 40 45 50 60 70 80 */
    printf("\nheight %d, has 45: %d, has 99: %d\n",
           tree_height(root), tree_contains(root, 45), tree_contains(root, 99));   /* 4 1 0 */

    tree_remove(&root, 30);                      /* node with two children */
    tree_remove(&root, 50);                      /* the root */
    tree_print_inorder(root);                    /* 20 35 40 45 60 70 80 */
    putchar('\n');

    tree_free(root);
    return 0;
}
```

Inserting already-sorted keys degenerates this tree into a linked list. Production code uses a self-balancing variant (red-black tree, AVL tree) or a B-tree; for in-memory lookup a hash table or a sorted array is usually simpler and faster.

### Graphs: BFS, DFS, Dijkstra

```c
#include <limits.h>
#include <stdbool.h>
#include <stdio.h>

enum { NODES = 6, MAX_EDGES = 32 };

/* Adjacency lists stored in arrays: head[u] is the index of u's first edge, -1 ends a list */
typedef struct {
    int to, weight, next;
} Edge;

typedef struct {
    int  head[NODES];
    Edge edges[MAX_EDGES];
    int  nedges;
} Graph;

static void graph_init(Graph *g)
{
    g->nedges = 0;
    for (int i = 0; i < NODES; i++)
        g->head[i] = -1;
}

static void add_edge(Graph *g, int from, int to, int weight)
{
    g->edges[g->nedges] = (Edge){to, weight, g->head[from]};
    g->head[from] = g->nedges++;
}

static void add_undirected(Graph *g, int a, int b, int weight)
{
    add_edge(g, a, b, weight);
    add_edge(g, b, a, weight);
}

/* Breadth-first search: fewest edges from start to every node (-1 = unreachable) */
static void bfs(const Graph *g, int start, int hops[NODES])
{
    int queue[NODES], qhead = 0, qtail = 0;
    for (int i = 0; i < NODES; i++)
        hops[i] = -1;
    hops[start] = 0;
    queue[qtail++] = start;
    while (qhead < qtail) {
        int u = queue[qhead++];
        for (int e = g->head[u]; e != -1; e = g->edges[e].next) {
            int v = g->edges[e].to;
            if (hops[v] == -1) {
                hops[v] = hops[u] + 1;
                queue[qtail++] = v;
            }
        }
    }
}

/* Depth-first search: visit everything reachable from u */
static void dfs(const Graph *g, int u, bool visited[NODES])
{
    visited[u] = true;
    printf("%d ", u);
    for (int e = g->head[u]; e != -1; e = g->edges[e].next)
        if (!visited[g->edges[e].to])
            dfs(g, g->edges[e].to, visited);
}

/* Dijkstra: cheapest path with non-negative weights. O(V²) version, fine for small graphs;
   with the binary heap above it becomes O((V + E) log V). */
static void dijkstra(const Graph *g, int start, int dist[NODES])
{
    bool done[NODES] = {false};
    for (int i = 0; i < NODES; i++)
        dist[i] = INT_MAX;
    dist[start] = 0;

    for (int round = 0; round < NODES; round++) {
        int u = -1;
        for (int i = 0; i < NODES; i++)          /* closest node not yet finalized */
            if (!done[i] && dist[i] != INT_MAX && (u == -1 || dist[i] < dist[u]))
                u = i;
        if (u == -1)
            break;
        done[u] = true;
        for (int e = g->head[u]; e != -1; e = g->edges[e].next) {
            int v = g->edges[e].to;
            int candidate = dist[u] + g->edges[e].weight;
            if (candidate < dist[v])
                dist[v] = candidate;             /* relax the edge */
        }
    }
}

int main(void)
{
    Graph g;
    graph_init(&g);
    add_undirected(&g, 0, 1, 7);
    add_undirected(&g, 0, 2, 9);
    add_undirected(&g, 0, 5, 14);
    add_undirected(&g, 1, 2, 10);
    add_undirected(&g, 1, 3, 15);
    add_undirected(&g, 2, 3, 11);
    add_undirected(&g, 2, 5, 2);
    add_undirected(&g, 3, 4, 6);
    add_undirected(&g, 4, 5, 9);

    int hops[NODES], dist[NODES];
    bool visited[NODES] = {false};

    bfs(&g, 0, hops);
    dijkstra(&g, 0, dist);

    printf("dfs order: ");
    dfs(&g, 0, visited);                         /* 0 5 4 3 2 1 */
    printf("\nnode  hops  cost\n");
    for (int i = 0; i < NODES; i++)
        printf("%4d  %4d  %4d\n", i, hops[i], dist[i]);
    /* costs from node 0:  0 7 9 20 20 11 */
    return 0;
}
```

### Dynamic programming and backtracking

**Dynamic programming** solves a problem by combining the answers to overlapping subproblems, storing each answer once. **Backtracking** explores choices recursively and abandons a branch as soon as it cannot lead to a solution.

```c
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

/* Memoization: fib(90) takes 90 additions instead of ~10^18 recursive calls */
static unsigned long long fib(unsigned n)
{
    static unsigned long long memo[94];          /* fib(93) is the largest that fits in 64 bits */
    if (n < 2)
        return n;
    if (n >= 94)
        return 0;
    if (memo[n] == 0)
        memo[n] = fib(n - 1) + fib(n - 2);
    return memo[n];
}

/* Levenshtein distance: fewest single-character insertions, deletions and substitutions.
   Classic DP table, reduced to two rows. Returns SIZE_MAX on allocation failure. */
static size_t edit_distance(const char *a, const char *b)
{
    size_t la = strlen(a), lb = strlen(b);
    size_t *prev = malloc((lb + 1) * sizeof *prev);
    size_t *cur  = malloc((lb + 1) * sizeof *cur);
    if (prev == NULL || cur == NULL) {
        free(prev);
        free(cur);
        return SIZE_MAX;
    }
    for (size_t j = 0; j <= lb; j++)
        prev[j] = j;                             /* "" → b[0..j) needs j insertions */

    for (size_t i = 1; i <= la; i++) {
        cur[0] = i;
        for (size_t j = 1; j <= lb; j++) {
            size_t substitute = prev[j - 1] + (a[i - 1] != b[j - 1]);
            size_t delete_    = prev[j] + 1;
            size_t insert     = cur[j - 1] + 1;
            size_t best = substitute < delete_ ? substitute : delete_;
            cur[j] = best < insert ? best : insert;
        }
        size_t *swap = prev;
        prev = cur;
        cur = swap;
    }
    size_t result = prev[lb];
    free(prev);
    free(cur);
    return result;
}

/* Backtracking: count the ways to place n queens. Bit masks record attacked
   columns and diagonals, so each test is a single AND. */
static int queens(int n, int row, unsigned cols, unsigned diag1, unsigned diag2)
{
    if (row == n)
        return 1;                                /* every row has a queen: one solution */
    int count = 0;
    for (int c = 0; c < n; c++) {
        unsigned col = 1u << c;
        unsigned d1  = 1u << (row + c);
        unsigned d2  = 1u << (row - c + n - 1);
        if ((cols & col) || (diag1 & d1) || (diag2 & d2))
            continue;                            /* square is attacked: prune */
        count += queens(n, row + 1, cols | col, diag1 | d1, diag2 | d2);
    }
    return count;
}

int main(void)
{
    printf("fib(90) = %llu\n", fib(90));                               /* 2880067194370816120 */
    printf("kitten -> sitting: %zu\n", edit_distance("kitten", "sitting"));   /* 3 */
    printf("8 queens: %d solutions\n", queens(8, 0, 0, 0, 0));         /* 92 */
    return 0;
}
```

---

## 39. Custom Memory Allocators

`malloc` is a general-purpose allocator: it must handle any size, any lifetime, and calls from any thread. When you know more about your allocation pattern, a specialized allocator is simpler, faster and often safer. [Chapter 13](#13-dynamic-memory) introduced the arena; this chapter adds the other common designs.

| Allocator | Allocation pattern | Free | Typical use |
|---|---|---|---|
| **Arena / bump** | Any sizes, same lifetime | All at once | Per-request or per-frame data, parsers, compilers |
| **Stack (LIFO)** | Any sizes | In reverse order only | Scratch memory with nested lifetimes |
| **Pool (fixed block)** | One size | Individually, O(1) | Nodes, particles, connections, embedded systems |
| **Free list (general)** | Any sizes | Individually | What `malloc` does |

### How `malloc` works, in outline

A typical `malloc` obtains large regions from the operating system (`brk`/`mmap` on Unix, `VirtualAlloc` on Windows) and carves them into blocks. Each block has a small **header** recording its size; freed blocks are kept on **free lists**, usually binned by size class, and adjacent free blocks are **coalesced** to fight fragmentation. Very large requests go straight to the OS. Modern allocators (glibc's ptmalloc, jemalloc, tcmalloc, mimalloc) add per-thread caches so that most calls take no lock.

Consequences worth remembering: every allocation costs a header and rounding (16–32 bytes for a tiny request is common); `free` does not usually return memory to the OS; and writing just before or after a block corrupts the allocator's own bookkeeping, which is why heap overflows crash far from the bug.

### A pool allocator

All blocks have the same size, so a free block can store the pointer to the next free block inside itself. Allocation and release are a few instructions, and there is no fragmentation.

```c
#include <stdalign.h>
#include <stdbool.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>

typedef struct {
    unsigned char *memory;
    void          *free_list;      /* first free slot; each free slot holds a pointer to the next */
    size_t         slot_size;
    size_t         capacity;
    size_t         in_use;
} Pool;

static bool pool_init(Pool *p, size_t slot_size, size_t capacity)
{
    size_t align = alignof(max_align_t);
    if (slot_size < sizeof(void *))
        slot_size = sizeof(void *);                         /* room for the free-list link */
    slot_size = (slot_size + align - 1) / align * align;    /* keep every slot aligned */
    if (capacity == 0 || capacity > SIZE_MAX / slot_size)
        return false;

    p->memory = malloc(slot_size * capacity);
    if (p->memory == NULL)
        return false;
    p->slot_size = slot_size;
    p->capacity  = capacity;
    p->in_use    = 0;
    p->free_list = NULL;
    for (size_t i = capacity; i-- > 0; ) {                  /* thread all slots onto the list */
        void *slot = p->memory + i * slot_size;
        *(void **)slot = p->free_list;
        p->free_list = slot;
    }
    return true;
}

static void *pool_alloc(Pool *p)
{
    void *slot = p->free_list;
    if (slot == NULL)
        return NULL;                                        /* pool exhausted */
    p->free_list = *(void **)slot;                          /* pop */
    p->in_use++;
    return slot;
}

static void pool_free(Pool *p, void *slot)
{
    if (slot == NULL)
        return;
    *(void **)slot = p->free_list;                          /* push */
    p->free_list = slot;
    p->in_use--;
}

static void pool_destroy(Pool *p)
{
    free(p->memory);
    *p = (Pool){0};
}

typedef struct {
    double x, y, vx, vy;
    int    id;
} Particle;

int main(void)
{
    Pool pool;
    if (!pool_init(&pool, sizeof(Particle), 4))
        return 1;

    Particle *a = pool_alloc(&pool);
    Particle *b = pool_alloc(&pool);
    Particle *c = pool_alloc(&pool);
    Particle *d = pool_alloc(&pool);
    Particle *e = pool_alloc(&pool);                        /* fifth request: pool is full */
    printf("in use %zu, fifth allocation %s\n", pool.in_use, e ? "ok" : "refused");

    pool_free(&pool, b);
    Particle *f = pool_alloc(&pool);                        /* reuses b's slot immediately */
    printf("slot reused: %s\n", f == b ? "yes" : "no");

    *a = (Particle){.id = 1};
    *f = (Particle){.id = 2};
    printf("ids %d %d, slot size %zu\n", a->id, f->id, pool.slot_size);

    (void)c;
    (void)d;
    pool_destroy(&pool);
    return 0;
}
```

### A first-fit free-list allocator

A miniature general-purpose allocator over one region: each block has a header, allocation takes the first free block that is large enough (splitting off the remainder), and freeing merges neighboring free blocks.

```c
#include <stdalign.h>
#include <stdbool.h>
#include <stddef.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct Block {
    size_t        size;            /* payload bytes that follow the header */
    bool          free;
    struct Block *next;            /* next block in address order */
} Block;

#define ALIGNMENT    alignof(max_align_t)
#define ALIGN_UP(n)  (((n) + ALIGNMENT - 1) & ~(ALIGNMENT - 1))
#define HEADER_SIZE  ALIGN_UP(sizeof(Block))

static Block *first_block;
static size_t region_size;

static bool heap_init(size_t bytes)
{
    region_size = ALIGN_UP(bytes);
    first_block = malloc(region_size);           /* the region we will manage ourselves */
    if (first_block == NULL)
        return false;
    first_block->size = region_size - HEADER_SIZE;
    first_block->free = true;
    first_block->next = NULL;
    return true;
}

static void *heap_alloc(size_t size)
{
    if (size == 0 || size > region_size)
        return NULL;
    size = ALIGN_UP(size);
    for (Block *b = first_block; b != NULL; b = b->next) {
        if (!b->free || b->size < size)
            continue;                                        /* first fit */
        if (b->size >= size + HEADER_SIZE + ALIGNMENT) {     /* big enough to split */
            Block *rest = (Block *)((unsigned char *)b + HEADER_SIZE + size);
            rest->size = b->size - size - HEADER_SIZE;
            rest->free = true;
            rest->next = b->next;
            b->size = size;
            b->next = rest;
        }
        b->free = false;
        return (unsigned char *)b + HEADER_SIZE;
    }
    return NULL;                                             /* no block is large enough */
}

static void heap_free(void *p)
{
    if (p == NULL)
        return;
    Block *b = (Block *)((unsigned char *)p - HEADER_SIZE);  /* step back to the header */
    b->free = true;
    for (Block *cur = first_block; cur != NULL; cur = cur->next) {
        while (cur->free && cur->next != NULL && cur->next->free) {
            cur->size += HEADER_SIZE + cur->next->size;      /* coalesce with the next block */
            cur->next = cur->next->next;
        }
    }
}

static void heap_dump(const char *label)
{
    printf("%-18s", label);
    for (const Block *b = first_block; b != NULL; b = b->next)
        printf("[%s %zu] ", b->free ? "free" : "used", b->size);
    putchar('\n');
}

int main(void)
{
    if (!heap_init(1024))
        return 1;
    heap_dump("start:");

    char *a = heap_alloc(100);
    char *b = heap_alloc(200);
    char *c = heap_alloc(50);
    if (a == NULL || b == NULL || c == NULL)
        return 1;
    strcpy(a, "block a");
    heap_dump("after 3 allocs:");

    heap_free(b);
    heap_dump("after free(b):");                 /* a hole between a and c: fragmentation */

    char *d = heap_alloc(64);                    /* first fit reuses part of the hole */
    heap_dump("after alloc(64):");

    heap_free(a);
    heap_free(c);
    heap_free(d);
    heap_dump("all freed:");                     /* coalesced back into one block */

    free(first_block);
    return 0;
}
```

Real allocators improve on this with size-class bins (no linear search), boundary tags (O(1) coalescing in both directions), and per-thread caches.

### A tracking allocator for debugging

Wrapping `malloc` lets you count live blocks and bytes — a cheap leak detector that also works where sanitizers are unavailable:

```c
#include <stdalign.h>
#include <stddef.h>
#include <stdio.h>
#include <stdlib.h>

typedef union {
    size_t      size;
    max_align_t align;             /* keeps the payload that follows correctly aligned */
} TrackHeader;

static size_t live_blocks, live_bytes, peak_bytes;

static void *track_alloc(size_t size)
{
    TrackHeader *h = malloc(sizeof *h + size);
    if (h == NULL)
        return NULL;
    h->size = size;
    live_blocks++;
    live_bytes += size;
    if (live_bytes > peak_bytes)
        peak_bytes = live_bytes;
    return h + 1;                  /* the caller's memory starts after the header */
}

static void track_free(void *p)
{
    if (p == NULL)
        return;
    TrackHeader *h = (TrackHeader *)p - 1;
    live_blocks--;
    live_bytes -= h->size;
    free(h);
}

static void track_report(void)
{
    printf("live: %zu blocks, %zu bytes; peak: %zu bytes\n", live_blocks, live_bytes, peak_bytes);
}

int main(void)
{
    char *a = track_alloc(100);
    char *b = track_alloc(300);
    track_free(a);
    char *c = track_alloc(50);
    track_report();                /* live: 2 blocks, 350 bytes; peak: 400 bytes */
    track_free(b);
    track_free(c);
    track_report();                /* live: 0 blocks, 0 bytes; peak: 400 bytes */
    return 0;
}
```

### Choosing

- Many objects of one type, created and destroyed often → **pool**.
- Many objects that die together → **arena**; reset it instead of freeing.
- Unknown sizes and lifetimes → `malloc`, or swap in jemalloc/mimalloc before writing your own.
- Design modules to take an allocator interface (the `Env` struct in [Chapter 32](#32-testing)) so the choice can change — and so tests can inject failures.

---

## 40. Wide Characters, Unicode, and Locales

[Chapter 10](#10-strings) gave the practical advice: keep text as UTF-8 in `char` arrays. This chapter covers what the standard library offers beyond that, and how to handle UTF-8 yourself.

### The character types

| Type | Header | Width | Encoding in practice | Literal |
|---|---|---|---|---|
| `char` | — | 8 bits | UTF-8 (or a legacy code page) | `"text"`, `u8"text"` |
| `wchar_t` | `<wchar.h>` | 32 bits on Linux/macOS, **16 bits on Windows** | UTF-32 / UTF-16 | `L"text"` |
| `char8_t` (C23) | `<uchar.h>` | 8 bits, unsigned | UTF-8 | `u8'a'` |
| `char16_t` (C11) | `<uchar.h>` | 16 bits | UTF-16 | `u"text"` |
| `char32_t` (C11) | `<uchar.h>` | 32 bits | UTF-32 | `U"text"` |

Terminology: a **code point** is a Unicode number such as U+00E9 (é); an encoding turns code points into **code units** (bytes for UTF-8). One user-perceived character (a *grapheme*) may consist of several code points — "é" can also be `e` followed by a combining accent — so neither bytes, code units nor code points count "characters" as a reader sees them.

### Decoding and encoding UTF-8 by hand

This needs no locale and no library, and is what most portable programs do:

```c
#include <stdint.h>
#include <stdio.h>
#include <string.h>

/* Decode one code point from s (n bytes available).
   Returns the number of bytes consumed, or 0 if the input is not valid UTF-8. */
static size_t utf8_decode(const unsigned char *s, size_t n, uint32_t *cp)
{
    static const uint32_t smallest[] = {0, 0, 0x80, 0x800, 0x10000};
    if (n == 0)
        return 0;

    size_t   len;
    uint32_t c;
    if (s[0] < 0x80) {
        *cp = s[0];
        return 1;
    } else if ((s[0] & 0xE0) == 0xC0) {
        len = 2;
        c = s[0] & 0x1Fu;
    } else if ((s[0] & 0xF0) == 0xE0) {
        len = 3;
        c = s[0] & 0x0Fu;
    } else if ((s[0] & 0xF8) == 0xF0) {
        len = 4;
        c = s[0] & 0x07u;
    } else {
        return 0;                                /* stray continuation byte or invalid lead byte */
    }
    if (n < len)
        return 0;                                /* truncated sequence */
    for (size_t i = 1; i < len; i++) {
        if ((s[i] & 0xC0) != 0x80)
            return 0;                            /* continuation bytes look like 10xxxxxx */
        c = (c << 6) | (s[i] & 0x3Fu);
    }
    if (c < smallest[len])
        return 0;                                /* overlong encoding: a classic security hole */
    if (c > 0x10FFFF || (c >= 0xD800 && c <= 0xDFFF))
        return 0;                                /* out of range, or a UTF-16 surrogate */
    *cp = c;
    return len;
}

/* Encode one code point. Returns the number of bytes written (1-4), or 0 if cp is invalid. */
static size_t utf8_encode(uint32_t cp, unsigned char out[4])
{
    if (cp < 0x80) {
        out[0] = (unsigned char)cp;
        return 1;
    }
    if (cp < 0x800) {
        out[0] = (unsigned char)(0xC0 | (cp >> 6));
        out[1] = (unsigned char)(0x80 | (cp & 0x3F));
        return 2;
    }
    if (cp < 0x10000) {
        if (cp >= 0xD800 && cp <= 0xDFFF)
            return 0;
        out[0] = (unsigned char)(0xE0 | (cp >> 12));
        out[1] = (unsigned char)(0x80 | ((cp >> 6) & 0x3F));
        out[2] = (unsigned char)(0x80 | (cp & 0x3F));
        return 3;
    }
    if (cp <= 0x10FFFF) {
        out[0] = (unsigned char)(0xF0 | (cp >> 18));
        out[1] = (unsigned char)(0x80 | ((cp >> 12) & 0x3F));
        out[2] = (unsigned char)(0x80 | ((cp >> 6) & 0x3F));
        out[3] = (unsigned char)(0x80 | (cp & 0x3F));
        return 4;
    }
    return 0;
}

int main(void)
{
    /* "A", "é" (U+00E9), "€" (U+20AC) and an emoji (U+1F600): 1, 2, 3 and 4 bytes */
    const unsigned char text[] = "A\xC3\xA9\xE2\x82\xAC\xF0\x9F\x98\x80";
    size_t len = strlen((const char *)text);

    for (size_t i = 0; i < len; ) {
        uint32_t cp;
        size_t used = utf8_decode(text + i, len - i, &cp);
        if (used == 0) {
            puts("invalid UTF-8");
            return 1;
        }
        printf("U+%04X (%zu byte%s)\n", (unsigned)cp, used, used == 1 ? "" : "s");
        i += used;
    }

    const unsigned char overlong[] = {0xC0, 0xAF};            /* '/' smuggled as two bytes */
    uint32_t cp;
    printf("overlong '/': %s\n", utf8_decode(overlong, 2, &cp) ? "accepted" : "rejected");

    unsigned char buf[4];
    size_t n = utf8_encode(0x20AC, buf);
    printf("U+20AC ->");
    for (size_t i = 0; i < n; i++)
        printf(" %02X", buf[i]);                               /* E2 82 AC */
    putchar('\n');
    return 0;
}
```

### Locales

A **locale** bundles regional conventions: character encoding, decimal separator, collation order, date formats. Every program starts in the minimal `"C"` locale; `setlocale(LC_ALL, "")` switches to whatever the user's environment (`LANG`, `LC_ALL`) requests.

| Category | Affects |
|---|---|
| `LC_CTYPE` | Character classification and multibyte ↔ wide conversion (`isalpha`, `mbstowcs`) |
| `LC_NUMERIC` | Decimal point in `printf`, `scanf`, `strtod` |
| `LC_COLLATE` | `strcoll`, `strxfrm` — string ordering |
| `LC_TIME` | `strftime` day and month names |
| `LC_MONETARY` | `localeconv()` currency fields |
| `LC_ALL` | All of the above |

```c
#include <locale.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <wchar.h>
#include <wctype.h>

int main(void)
{
    /* Adopt the user's locale; fall back to a UTF-8 locale if the environment gives a single-byte one */
    if (setlocale(LC_ALL, "") == NULL || MB_CUR_MAX == 1)
        setlocale(LC_ALL, "C.UTF-8");
    printf("locale: %s\n", setlocale(LC_ALL, NULL));           /* NULL = query only */

    const char *utf8 = "caf\xC3\xA9 \xE2\x82\xAC" "5";         /* "café €5" */

    /* multibyte (char) → wide (wchar_t), using the locale's encoding */
    wchar_t wide[32];
    size_t n = mbstowcs(wide, utf8, sizeof wide / sizeof wide[0]);
    if (n == (size_t)-1) {
        fprintf(stderr, "the text is not valid in this locale's encoding\n");
        return 1;
    }
    printf("bytes: %zu, wide characters: %zu\n", strlen(utf8), n);   /* 10, 7 */

    for (size_t i = 0; i < n; i++)
        wide[i] = (wchar_t)towupper((wint_t)wide[i]);          /* case mapping per character */

    char back[64];
    if (wcstombs(back, wide, sizeof back) != (size_t)-1)
        printf("upper: %s\n", back);                           /* CAFÉ €5 */
    printf("%%ls prints wide strings: %ls (%zu)\n", wide, wcslen(wide));

    /* LC_NUMERIC changes how numbers are printed AND parsed */
    printf("decimal point here: '%s'\n", localeconv()->decimal_point);
    if (setlocale(LC_NUMERIC, "de_DE.UTF-8") != NULL) {
        printf("%.2f\n", 3.14);                                /* 3,14 */
        printf("%.2f\n", strtod("3.14", NULL));                /* 3,00 — parsing stops at '.' */
    } else {
        puts("(de_DE.UTF-8 is not installed on this system)");
    }
    return 0;
}
```

> **Pitfall:** once you call `setlocale(LC_ALL, "")`, `strtod`, `printf("%f")` and `scanf` follow the user's decimal separator. A program that reads or writes data files (JSON, CSV, config) will then break on machines with a comma decimal point. Either set only the categories you need (`LC_CTYPE`, `LC_COLLATE`) or keep `LC_NUMERIC` at `"C"`.

Do not mix `printf` and `wprintf` on the same stream: the first operation fixes the stream's *orientation* (byte or wide) and the other family then fails.

### Wide and multibyte functions

| Narrow | Wide equivalent | Purpose |
|---|---|---|
| `strlen`, `strcpy`, `strcmp`, `strchr` | `wcslen`, `wcscpy`, `wcscmp`, `wcschr` | String operations on `wchar_t` |
| `printf`, `fgets`, `fputs` | `wprintf`, `fgetws`, `fputws` | Wide stream I/O |
| `isalpha`, `toupper` | `iswalpha`, `towupper` (`<wctype.h>`) | Classification, case mapping |
| `strtol`, `strtod` | `wcstol`, `wcstod` | Number parsing |
| — | `mbstowcs`, `wcstombs` | Convert whole strings |
| — | `mbrtowc`, `wcrtomb` | Convert one character, restartable (`mbstate_t`) |
| — | `mbrtoc16`, `mbrtoc32`, `c32rtomb` (`<uchar.h>`) | Convert to and from UTF-16 / UTF-32 |
| `strcmp` | `strcoll` | Compare strings in the locale's dictionary order |

```c
#include <locale.h>
#include <stdio.h>
#include <string.h>
#include <uchar.h>

int main(void)
{
    setlocale(LC_ALL, "C.UTF-8");                    /* mbrtoc32 decodes the locale's encoding */

    const char *p = "h\xC3\xA9llo \xF0\x9F\x98\x80";  /* "héllo" plus an emoji */
    size_t remaining = strlen(p);
    mbstate_t state = {0};                            /* conversion state between calls */

    while (remaining > 0) {
        char32_t c;
        size_t used = mbrtoc32(&c, p, remaining, &state);
        if (used == (size_t)-1 || used == (size_t)-2) {
            puts("\ninvalid or truncated sequence");
            return 1;
        }
        if (used == 0)
            break;                                    /* reached a null character */
        printf("U+%04lX ", (unsigned long)c);         /* U+0068 U+00E9 U+006C ... U+1F600 */
        p += used;
        remaining -= used;
    }
    putchar('\n');
    return 0;
}
```

### What the standard library does not do

Normalization (treating `é` and `e` + accent as equal), grapheme segmentation, bidirectional text, locale-independent case folding and full collation are outside ISO C. Use **ICU** (complete, large), **utf8proc** or **libunistring** (small) when you need them. For display width in a terminal, POSIX offers `wcwidth`.

---

## 41. Lock-Free Programming and Memory Ordering

[Chapter 25](#25-concurrency) used atomics with their default behavior. This chapter looks underneath: what the memory-order arguments mean and how lock-free structures are built from compare-and-swap. This is expert territory — a mutex is correct far more often than a clever lock-free algorithm — but the vocabulary is worth knowing.

### Why ordering is an issue

Compilers reorder and combine memory accesses, and CPUs execute out of order and buffer stores, so two threads can observe each other's writes in an order that no interleaving of the source lines explains. Atomic operations let you state which orderings you rely on.

| `memory_order_…` | Guarantee | Typical use |
|---|---|---|
| `relaxed` | The operation is atomic; **no** ordering with respect to other memory | Statistics counters, flags read "eventually" |
| `release` (stores) | Everything this thread wrote before the store is visible to a thread that later *acquires* the same atomic | Publishing data: unlock, advancing a queue index |
| `acquire` (loads) | Pairs with a release store: sees everything written before it | Consuming published data: lock, reading a queue index |
| `acq_rel` | Both, for read-modify-write operations | Compare-and-swap in the middle of a structure |
| `seq_cst` (default) | All sequentially consistent operations appear in one global order | When in doubt |
| `consume` | A weaker `acquire`; in practice treated as `acquire`, and discouraged | — |

Rule of thumb: start with the default (`seq_cst`). Weaken to acquire/release only on a measured hot path, with the pairing clearly documented. On x86 the difference is small; on ARM and POWER it can be significant.

### A spinlock and a relaxed counter

```c
#include <stdatomic.h>
#include <stdio.h>
#include <threads.h>

typedef struct {
    atomic_flag locked;                  /* the only type guaranteed to be lock-free */
} SpinLock;

static void spin_lock(SpinLock *l)
{
    /* test_and_set returns the previous value: loop until we are the one who set it */
    while (atomic_flag_test_and_set_explicit(&l->locked, memory_order_acquire)) {
        /* busy-wait; real code adds a CPU pause instruction or yields */
    }
}

static void spin_unlock(SpinLock *l)
{
    atomic_flag_clear_explicit(&l->locked, memory_order_release);
}

static SpinLock    lock = {ATOMIC_FLAG_INIT};
static long        protected_total = 0;          /* plain variable, guarded by the spinlock */
static atomic_long events = 0;                   /* statistics: relaxed is enough */

static int worker(void *arg)
{
    (void)arg;
    for (int i = 0; i < 100000; i++) {
        spin_lock(&lock);
        protected_total += 2;
        spin_unlock(&lock);
        atomic_fetch_add_explicit(&events, 1, memory_order_relaxed);
    }
    return 0;
}

int main(void)
{
    thrd_t t[4];
    for (int i = 0; i < 4; i++)
        thrd_create(&t[i], worker, NULL);
    for (int i = 0; i < 4; i++)
        thrd_join(t[i], NULL);
    printf("total = %ld, events = %ld\n", protected_total, atomic_load(&events));   /* 800000, 400000 */
    return 0;
}
```

Spinlocks only make sense for very short critical sections on multi-core machines; under contention a mutex (which puts waiters to sleep) is better.

### Compare-and-swap: a lock-free stack

`atomic_compare_exchange` atomically performs "if the variable still holds `expected`, store `desired`; otherwise load the current value into `expected`". Lock-free algorithms loop: read the state, compute a new one, and try to install it — retrying if another thread got there first.

```c
#include <stdatomic.h>
#include <stdio.h>
#include <threads.h>

typedef struct Node {
    int          value;
    struct Node *next;
} Node;

static _Atomic(Node *) top = NULL;               /* Treiber stack */

static void push(Node *n)
{
    Node *old = atomic_load_explicit(&top, memory_order_relaxed);
    do {
        n->next = old;                           /* on failure, 'old' has been refreshed */
    } while (!atomic_compare_exchange_weak_explicit(
                 &top, &old, n,
                 memory_order_release,           /* success: publish the node's contents */
                 memory_order_relaxed));         /* failure: just retry */
}

static Node *pop(void)
{
    Node *old = atomic_load_explicit(&top, memory_order_acquire);
    while (old != NULL &&
           !atomic_compare_exchange_weak_explicit(
               &top, &old, old->next,
               memory_order_acquire, memory_order_acquire)) {
        /* retry with the refreshed 'old' */
    }
    return old;
}

enum { THREADS = 4, PER_THREAD = 1000 };
static Node nodes[THREADS][PER_THREAD];

static int producer(void *arg)
{
    Node *mine = arg;
    for (int i = 0; i < PER_THREAD; i++) {
        mine[i].value = 1;
        push(&mine[i]);
    }
    return 0;
}

int main(void)
{
    thrd_t t[THREADS];
    for (int i = 0; i < THREADS; i++)
        thrd_create(&t[i], producer, nodes[i]);
    for (int i = 0; i < THREADS; i++)
        thrd_join(t[i], NULL);

    int count = 0;
    while (pop() != NULL)                        /* single-threaded here: see the warning below */
        count++;
    printf("popped %d nodes (expected %d)\n", count, THREADS * PER_THREAD);
    return 0;
}
```

> **The ABA problem.** `pop` reads `old->next` and then swaps only if `top` still equals `old`. If, in between, other threads pop `old`, pop more nodes, and push `old` back, the comparison succeeds although `old->next` is stale — the stack is corrupted. And if a popped node is freed while another thread is still reading `old->next`, that is a use-after-free. Concurrent `pop` therefore needs a safe-reclamation scheme: tagged pointers with a version counter, hazard pointers, epoch-based reclamation or RCU. This is why lock-free code is hard. `compare_exchange_weak` may also fail spuriously, which is why it always sits in a loop.

### A single-producer / single-consumer queue

With exactly one writer and one reader, a ring buffer needs no locks and no CAS — only a release store paired with an acquire load on each index:

```c
#include <stdatomic.h>
#include <stdbool.h>
#include <stdio.h>
#include <threads.h>

enum { QCAP = 1024 };                            /* power of two */

typedef struct {
    int           buf[QCAP];
    atomic_size_t head;                          /* next slot to read  — written only by the consumer */
    atomic_size_t tail;                          /* next slot to write — written only by the producer */
} SpscQueue;

static bool spsc_push(SpscQueue *q, int v)       /* producer thread only */
{
    size_t tail = atomic_load_explicit(&q->tail, memory_order_relaxed);   /* our own index */
    size_t head = atomic_load_explicit(&q->head, memory_order_acquire);
    if (tail - head == QCAP)
        return false;                            /* full */
    q->buf[tail % QCAP] = v;
    atomic_store_explicit(&q->tail, tail + 1, memory_order_release);      /* publish the slot */
    return true;
}

static bool spsc_pop(SpscQueue *q, int *out)     /* consumer thread only */
{
    size_t head = atomic_load_explicit(&q->head, memory_order_relaxed);
    size_t tail = atomic_load_explicit(&q->tail, memory_order_acquire);   /* sees the slot's data */
    if (head == tail)
        return false;                            /* empty */
    *out = q->buf[head % QCAP];
    atomic_store_explicit(&q->head, head + 1, memory_order_release);
    return true;
}

enum { ITEMS = 100000 };
static SpscQueue queue;

static int producer(void *arg)
{
    (void)arg;
    for (int i = 1; i <= ITEMS; i++)
        while (!spsc_push(&queue, i))
            thrd_yield();                        /* queue full: let the consumer run */
    return 0;
}

int main(void)
{
    thrd_t t;
    thrd_create(&t, producer, NULL);

    long long sum = 0;
    int received = 0, v;
    while (received < ITEMS) {
        if (spsc_pop(&queue, &v)) {
            sum += v;
            received++;
        } else {
            thrd_yield();
        }
    }
    thrd_join(t, NULL);
    printf("received %d items, sum %lld\n", received, sum);   /* 100000, 5000050000 */
    return 0;
}
```

### Vocabulary

| Term | Meaning |
|---|---|
| **Lock-free** | Some thread always makes progress, even if others are suspended |
| **Wait-free** | Every thread makes progress in a bounded number of steps |
| **Obstruction-free** | A thread makes progress if it runs alone long enough |
| **Linearizable** | Each operation appears to take effect at one instant between its call and return |
| **False sharing** | Independent variables on one cache line slow each other down; separate them with `alignas(64)` |
| **Memory barrier / fence** | CPU instruction that enforces ordering; what the stronger memory orders compile to |

`atomic_is_lock_free(&obj)` and the `ATOMIC_INT_LOCK_FREE`-style macros tell you whether an atomic type is implemented without a hidden lock. Always validate lock-free code with ThreadSanitizer (`-fsanitize=thread`) and stress tests on a weakly ordered CPU such as ARM. (Some toolchains' ThreadSanitizer does not yet support C11 `<threads.h>` and crashes at thread start; if you see that, run the test with pthreads instead.)

---

## 42. Networking and More POSIX

[Chapter 33](#33-systems-programming-with-posix) introduced file descriptors and processes. Sockets, signals with `sigaction`, memory mapping, directories, option parsing and dynamic loading follow the same style: integer descriptors, `-1` and `errno` on failure.

### TCP sockets

| Step | Server | Client |
|---|---|---|
| 1 | `getaddrinfo` (with `AI_PASSIVE`) | `getaddrinfo` (host, port) |
| 2 | `socket` | `socket` |
| 3 | `bind`, `listen` | `connect` |
| 4 | `accept` → a new descriptor per client | |
| 5 | `read`/`write` (or `recv`/`send`) | `read`/`write` |
| 6 | `close` | `close` |

```c
/* echo_server.c — accepts one client at a time and echoes back whatever it receives */
#define _POSIX_C_SOURCE 200809L
#include <errno.h>
#include <netdb.h>
#include <signal.h>
#include <stdio.h>
#include <string.h>
#include <sys/socket.h>
#include <unistd.h>

static int listen_on(const char *port)
{
    struct addrinfo hints = {0}, *list;
    hints.ai_family   = AF_UNSPEC;               /* IPv4 or IPv6 */
    hints.ai_socktype = SOCK_STREAM;             /* TCP */
    hints.ai_flags    = AI_PASSIVE;              /* wildcard address: accept on any interface */

    int err = getaddrinfo(NULL, port, &hints, &list);
    if (err != 0) {
        fprintf(stderr, "getaddrinfo: %s\n", gai_strerror(err));
        return -1;
    }

    int fd = -1;
    for (struct addrinfo *ai = list; ai != NULL; ai = ai->ai_next) {
        fd = socket(ai->ai_family, ai->ai_socktype, ai->ai_protocol);
        if (fd == -1)
            continue;
        int yes = 1;                             /* allow quick restarts on the same port */
        setsockopt(fd, SOL_SOCKET, SO_REUSEADDR, &yes, sizeof yes);
        if (bind(fd, ai->ai_addr, ai->ai_addrlen) == 0 && listen(fd, 16) == 0)
            break;                               /* success */
        close(fd);
        fd = -1;
    }
    freeaddrinfo(list);
    return fd;
}

/* write() may accept fewer bytes than requested: loop until everything is sent */
static int write_all(int fd, const char *buf, size_t len)
{
    while (len > 0) {
        ssize_t n = write(fd, buf, len);
        if (n == -1) {
            if (errno == EINTR)
                continue;
            return -1;
        }
        buf += n;
        len -= (size_t)n;
    }
    return 0;
}

int main(int argc, char *argv[])
{
    const char *port = argc > 1 ? argv[1] : "5555";
    signal(SIGPIPE, SIG_IGN);                    /* a vanished client must not kill the server */

    int listener = listen_on(port);
    if (listener == -1) {
        fprintf(stderr, "cannot listen on port %s\n", port);
        return 1;
    }
    printf("listening on port %s\n", port);
    fflush(stdout);

    for (;;) {
        int client = accept(listener, NULL, NULL);
        if (client == -1) {
            if (errno == EINTR)
                continue;
            perror("accept");
            break;
        }
        char buf[1024];
        ssize_t n;
        while ((n = read(client, buf, sizeof buf)) > 0)      /* 0 means the peer closed */
            if (write_all(client, buf, (size_t)n) == -1)
                break;
        close(client);
    }
    close(listener);
    return 0;
}
```

```c
/* echo_client.c — usage: echo_client HOST PORT MESSAGE */
#define _POSIX_C_SOURCE 200809L
#include <netdb.h>
#include <stdio.h>
#include <string.h>
#include <sys/socket.h>
#include <unistd.h>

static int connect_to(const char *host, const char *port)
{
    struct addrinfo hints = {0}, *list;
    hints.ai_family   = AF_UNSPEC;
    hints.ai_socktype = SOCK_STREAM;

    int err = getaddrinfo(host, port, &hints, &list);
    if (err != 0) {
        fprintf(stderr, "getaddrinfo: %s\n", gai_strerror(err));
        return -1;
    }
    int fd = -1;
    for (struct addrinfo *ai = list; ai != NULL; ai = ai->ai_next) {   /* try each address in turn */
        fd = socket(ai->ai_family, ai->ai_socktype, ai->ai_protocol);
        if (fd == -1)
            continue;
        if (connect(fd, ai->ai_addr, ai->ai_addrlen) == 0)
            break;
        close(fd);
        fd = -1;
    }
    freeaddrinfo(list);
    return fd;
}

int main(int argc, char *argv[])
{
    if (argc != 4) {
        fprintf(stderr, "usage: %s HOST PORT MESSAGE\n", argv[0]);
        return 1;
    }
    int fd = connect_to(argv[1], argv[2]);
    if (fd == -1) {
        fprintf(stderr, "cannot connect to %s:%s\n", argv[1], argv[2]);
        return 1;
    }

    size_t len = strlen(argv[3]);
    if (write(fd, argv[3], len) != (ssize_t)len) {
        perror("write");
        close(fd);
        return 1;
    }
    shutdown(fd, SHUT_WR);                       /* tell the server we are done sending */

    char buf[1024];
    ssize_t n;
    while ((n = read(fd, buf, sizeof buf)) > 0)  /* TCP is a byte stream: read until end of stream */
        fwrite(buf, 1, (size_t)n, stdout);
    putchar('\n');
    close(fd);
    return 0;
}
```

```sh
$ ./echo_server 5555 &
$ ./echo_client localhost 5555 "hello over TCP"
hello over TCP
```

Things every network programmer learns the hard way:

- **TCP has no message boundaries.** One `write` of 100 bytes may arrive as two `read`s of 60 and 40, or be merged with the next write. Frame your messages yourself (length prefix or delimiter).
- **Byte order.** Multi-byte integers on the wire are big-endian by convention: convert with `htons`/`htonl` when sending and `ntohs`/`ntohl` when receiving, or serialize byte by byte ([Chapter 19](#19-memory-model-and-object-representation)).
- **Never trust lengths from the peer** ([Chapter 27](#27-security-and-defensive-programming)).
- **Partial I/O and `EINTR`** must be handled on every call.
- **UDP** (`SOCK_DGRAM`) preserves message boundaries but may lose, duplicate or reorder datagrams; use `sendto`/`recvfrom`.

| Server model | How | Trade-off |
|---|---|---|
| Iterative (above) | One client at a time | Simple; one slow client blocks everyone |
| Process per connection | `fork` after `accept` | Isolation; expensive |
| Thread per connection | `pthread_create` after `accept` | Simple code; many threads under load |
| Event loop | Non-blocking sockets + `poll` / `epoll` / `kqueue` | Scales to many connections; more complex state handling |

### Reliable signal handling with `sigaction`

```c
#define _POSIX_C_SOURCE 200809L
#include <signal.h>
#include <stdio.h>
#include <unistd.h>

static volatile sig_atomic_t last_signal = 0;

static void on_signal(int sig)
{
    last_signal = sig;                           /* async-signal-safe: only sets a flag */
}

int main(void)
{
    struct sigaction sa = {0};
    sa.sa_handler = on_signal;
    sigemptyset(&sa.sa_mask);                    /* extra signals to block while the handler runs */
    sa.sa_flags = 0;                             /* without SA_RESTART, blocking calls fail with EINTR */

    if (sigaction(SIGINT, &sa, NULL) == -1 ||
        sigaction(SIGTERM, &sa, NULL) == -1 ||
        sigaction(SIGALRM, &sa, NULL) == -1) {
        perror("sigaction");
        return 1;
    }

    alarm(1);                                    /* SIGALRM after one second, so the demo ends by itself */
    puts("waiting for Ctrl-C, SIGTERM, or the alarm...");
    while (last_signal == 0)
        pause();                                 /* sleep until any signal is delivered */

    printf("caught %s\n", last_signal == SIGINT  ? "SIGINT"
                        : last_signal == SIGTERM ? "SIGTERM" : "SIGALRM");
    return 0;
}
```

Unlike `signal`, `sigaction` has precisely defined behavior everywhere: the handler stays installed, and you control which signals are blocked during it. (The check-then-`pause` loop has a small race if a signal lands between the two; robust programs block signals and wait with `sigsuspend`, `ppoll` or a self-pipe.)

### Memory-mapped files

`mmap` makes a file appear as an array in memory; the kernel loads pages on demand.

```c
#define _POSIX_C_SOURCE 200809L
#include <fcntl.h>
#include <stdio.h>
#include <sys/mman.h>
#include <sys/stat.h>
#include <unistd.h>

int main(int argc, char *argv[])
{
    if (argc != 2) {
        fprintf(stderr, "usage: %s FILE\n", argv[0]);
        return 1;
    }
    int fd = open(argv[1], O_RDONLY);
    if (fd == -1) {
        perror(argv[1]);
        return 1;
    }
    struct stat st;
    if (fstat(fd, &st) == -1) {
        perror("fstat");
        close(fd);
        return 1;
    }
    if (st.st_size == 0) {                       /* a zero-length mapping is an error */
        puts("0 lines, 0 bytes");
        close(fd);
        return 0;
    }

    size_t size = (size_t)st.st_size;
    const char *data = mmap(NULL, size, PROT_READ, MAP_PRIVATE, fd, 0);
    if (data == MAP_FAILED) {
        perror("mmap");
        close(fd);
        return 1;
    }
    close(fd);                                   /* the mapping remains valid after close */

    size_t lines = 0;
    for (size_t i = 0; i < size; i++)            /* the file is just an array now */
        if (data[i] == '\n')
            lines++;
    printf("%zu lines, %zu bytes\n", lines, size);

    munmap((void *)data, size);
    return 0;
}
```

Also used for shared memory between processes (`MAP_SHARED`), for large allocations (`MAP_ANONYMOUS`), and by every dynamic loader.

### Directories and file metadata

```c
#define _POSIX_C_SOURCE 200809L
#include <dirent.h>
#include <stdio.h>
#include <string.h>
#include <sys/stat.h>

int main(int argc, char *argv[])
{
    const char *dir = argc > 1 ? argv[1] : ".";
    DIR *d = opendir(dir);
    if (d == NULL) {
        perror(dir);
        return 1;
    }

    struct dirent *entry;
    while ((entry = readdir(d)) != NULL) {
        if (strcmp(entry->d_name, ".") == 0 || strcmp(entry->d_name, "..") == 0)
            continue;

        char path[4096];
        int len = snprintf(path, sizeof path, "%s/%s", dir, entry->d_name);
        if (len < 0 || (size_t)len >= sizeof path)
            continue;                            /* path too long: skip */

        struct stat st;
        if (stat(path, &st) == -1)
            continue;
        printf("%c %10lld  %s\n", S_ISDIR(st.st_mode) ? 'd' : '-',
               (long long)st.st_size, entry->d_name);
    }
    closedir(d);
    return 0;
}
```

For recursive traversal POSIX provides `nftw`; for pattern matching, `glob` and `fnmatch`.

### Command-line options with `getopt`

```c
#define _POSIX_C_SOURCE 200809L
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>

int main(int argc, char *argv[])
{
    int         verbose = 0;
    long        count   = 1;
    const char *output  = "out.txt";

    int opt;
    while ((opt = getopt(argc, argv, "vn:o:")) != -1) {      /* a colon means "takes an argument" */
        switch (opt) {
        case 'v':
            verbose++;
            break;
        case 'n':
            count = strtol(optarg, NULL, 10);
            break;
        case 'o':
            output = optarg;
            break;
        default:                                             /* unknown option: getopt printed a message */
            fprintf(stderr, "usage: %s [-v] [-n count] [-o file] [args...]\n", argv[0]);
            return EXIT_FAILURE;
        }
    }

    printf("verbose=%d count=%ld output=%s\n", verbose, count, output);
    for (int i = optind; i < argc; i++)                      /* optind: first non-option argument */
        printf("argument: %s\n", argv[i]);
    return EXIT_SUCCESS;
}
```

```sh
$ ./opts -v -n 3 -o result.txt a.c b.c
verbose=1 count=3 output=result.txt
argument: a.c
argument: b.c
```

GNU `getopt_long` adds `--long-options`.

### Loading code at run time

```c
#include <dlfcn.h>
#include <stdio.h>

int main(void)
{
    void *lib = dlopen("libm.so.6", RTLD_LAZY);              /* the math library, by its soname */
    if (lib == NULL) {
        fprintf(stderr, "dlopen: %s\n", dlerror());
        return 1;
    }

    /* dlsym returns void *; converting it to a function pointer is guaranteed by POSIX
       (though not by ISO C, so -Wpedantic may warn). */
    double (*cosine)(double) = (double (*)(double))dlsym(lib, "cos");
    if (cosine == NULL) {
        fprintf(stderr, "dlsym: %s\n", dlerror());
        dlclose(lib);
        return 1;
    }

    printf("cos(0) = %.1f\n", cosine(0.0));                  /* 1.0 */
    dlclose(lib);
    return 0;
}
```

This is how plugin systems work: the host defines an interface (a struct of function pointers), and each plugin is a shared library exporting one well-known function that returns it. On older glibc versions, link with `-ldl`.

---

## 43. SIMD, Builtins, and Inline Assembly

When the algorithm and the data layout are already right ([Chapter 26](#26-performance-and-optimization)), the remaining gains come from using the hardware more directly. Everything in this chapter is **non-portable** to some degree: guard it with feature checks and keep a plain-C fallback.

### Auto-vectorization first

**SIMD** (single instruction, multiple data) instructions operate on several values at once — 4 floats with SSE, 8 with AVX, 16 with AVX-512, 4 with ARM NEON. The cheapest way to use them is to let the compiler do it:

```c
/* saxpy.c — y[i] = a * x[i] + y[i] */
#include <stddef.h>

void saxpy(size_t n, float a, const float *restrict x, float *restrict y)
{
    for (size_t i = 0; i < n; i++)
        y[i] = a * x[i] + y[i];
}
```

```sh
gcc -O3 -march=native -fopt-info-vec -c saxpy.c      # GCC reports each loop it vectorized
clang -O3 -march=native -Rpass=loop-vectorize -c saxpy.c
```

```text
saxpy.c:4:26: optimized: loop vectorized using 32 byte vectors
```

What helps the vectorizer: simple counted loops, no function calls or early exits in the body, `restrict` on pointers (otherwise the compiler must assume `x` and `y` overlap), contiguous arrays (struct-of-arrays layout), and no loop-carried dependencies. Floating-point *reductions* such as sums are only vectorized with `-ffast-math` or `#pragma omp simd reduction(+:sum)` (`-fopenmp-simd`), because reordering the additions changes rounding.

### Intrinsics

Intrinsics are functions that map one-to-one onto machine instructions. On x86 they come from `<immintrin.h>`:

```c
#include <stddef.h>
#include <stdio.h>

#if defined(__SSE2__)
#include <immintrin.h>
#endif

static float dot_scalar(const float *a, const float *b, size_t n)
{
    float sum = 0.0f;
    for (size_t i = 0; i < n; i++)
        sum += a[i] * b[i];
    return sum;
}

#if defined(__SSE2__)
static float dot_sse(const float *a, const float *b, size_t n)
{
    __m128 acc = _mm_setzero_ps();                   /* four running sums: {0, 0, 0, 0} */
    size_t i = 0;
    for (; i + 4 <= n; i += 4) {
        __m128 va = _mm_loadu_ps(a + i);             /* load 4 floats (unaligned is fine) */
        __m128 vb = _mm_loadu_ps(b + i);
        acc = _mm_add_ps(acc, _mm_mul_ps(va, vb));   /* 4 multiplies and 4 adds at once */
    }
    float lanes[4];
    _mm_storeu_ps(lanes, acc);
    float sum = lanes[0] + lanes[1] + lanes[2] + lanes[3];
    for (; i < n; i++)                               /* leftover elements */
        sum += a[i] * b[i];
    return sum;
}
#endif

#if defined(__x86_64__) && defined(__GNUC__)
/* Compiled for AVX2 even if the rest of the program is not; only call it after a CPU check */
__attribute__((target("avx2")))
static float dot_avx2(const float *a, const float *b, size_t n)
{
    __m256 acc = _mm256_setzero_ps();                /* eight lanes */
    size_t i = 0;
    for (; i + 8 <= n; i += 8)
        acc = _mm256_add_ps(acc, _mm256_mul_ps(_mm256_loadu_ps(a + i), _mm256_loadu_ps(b + i)));
    float lanes[8];
    _mm256_storeu_ps(lanes, acc);
    float sum = 0.0f;
    for (int k = 0; k < 8; k++)
        sum += lanes[k];
    for (; i < n; i++)
        sum += a[i] * b[i];
    return sum;
}
#endif

/* Run-time dispatch: pick the best version the CPU we are running on supports */
static float dot(const float *a, const float *b, size_t n)
{
#if defined(__x86_64__) && defined(__GNUC__)
    if (__builtin_cpu_supports("avx2"))
        return dot_avx2(a, b, n);
#endif
#if defined(__SSE2__)
    return dot_sse(a, b, n);
#else
    return dot_scalar(a, b, n);
#endif
}

int main(void)
{
    enum { N = 1003 };                               /* not a multiple of 4 or 8: exercises the tail */
    static float a[N], b[N];
    for (int i = 0; i < N; i++) {
        a[i] = (float)(i % 10);
        b[i] = 2.0f;
    }
    printf("scalar: %.1f\n", dot_scalar(a, b, N));   /* 9006.0 */
    printf("simd:   %.1f\n", dot(a, b, N));          /* 9006.0 */
    return 0;
}
```

Notes:

- The SIMD version adds in a different order than the scalar loop, so with general floating-point data the results can differ in the last bits. (Here all values are small integers, so both are exact.)
- `_mm_load_ps` requires 16-byte alignment and faults otherwise; `_mm_loadu_ps` accepts any address and is just as fast on modern CPUs.
- On ARM the same idea uses `<arm_neon.h>`: `float32x4_t`, `vld1q_f32`, `vmulq_f32`, `vaddq_f32`.
- Libraries such as Highway, SIMDe and xsimd hide the per-architecture differences.

### GCC/Clang vector extensions

A portable middle ground: declare a vector type and use ordinary operators. The compiler emits SSE, NEON or scalar code as appropriate.

```c
#include <stdio.h>

typedef float v4f __attribute__((vector_size(16)));   /* four floats */

int main(void)
{
    v4f a = {1, 2, 3, 4};
    v4f b = {10, 20, 30, 40};
    v4f c = a * b + a;                                 /* element-wise */
    printf("%.0f %.0f %.0f %.0f\n", c[0], c[1], c[2], c[3]);   /* 11 42 93 164 */
    return 0;
}
```

### Compiler builtins

GCC and Clang expose many operations as `__builtin_…` functions. Several now have standard equivalents in C23.

| Builtin | Purpose | Standard equivalent |
|---|---|---|
| `__builtin_popcount(x)` (`…l`, `…ll`) | Number of 1 bits | `stdc_count_ones` (C23) |
| `__builtin_clz(x)`, `__builtin_ctz(x)` | Leading / trailing zero bits — **undefined for 0** | `stdc_leading_zeros`, `stdc_trailing_zeros` |
| `__builtin_bswap16/32/64(x)` | Reverse byte order | — |
| `__builtin_add_overflow(a, b, &r)` (`sub`, `mul`) | Checked arithmetic | `ckd_add` (C23) |
| `__builtin_expect(expr, value)` | Tell the optimizer which outcome is likely | — |
| `__builtin_unreachable()` | Promise that control never gets here | `unreachable()` (C23) |
| `__builtin_prefetch(addr)` | Ask the CPU to load a cache line early | — |
| `__builtin_constant_p(x)` | Is `x` a compile-time constant? | — |
| `__builtin_cpu_supports("avx2")` | Run-time CPU feature test (x86) | — |
| `__builtin_memcpy`, `__builtin_strlen`… | Library functions the compiler can expand inline | — |

```c
#include <stdio.h>

int main(void)
{
    unsigned x = 0x00F0u;
    printf("popcount=%d clz=%d ctz=%d\n",
           __builtin_popcount(x), __builtin_clz(x), __builtin_ctz(x));       /* 4 24 4 */
    printf("bswap32(0x11223344) = %08x\n", __builtin_bswap32(0x11223344u));  /* 44332211 */

    int sum;
    if (__builtin_add_overflow(2147483647, 1, &sum))
        puts("overflow detected");

    if (__builtin_expect(x == 0, 0))                 /* "this is rarely true" */
        puts("unlikely branch");
    return 0;
}
```

MSVC has its own set in `<intrin.h>` (`__popcnt`, `_BitScanReverse`, `_byteswap_ulong`).

### Inline assembly

GCC and Clang let you embed assembly with *extended asm*. The syntax is `__asm__("template" : outputs : inputs : clobbers)`; operands are described by constraint strings.

```c
#include <stdint.h>
#include <stdio.h>

#if defined(__x86_64__) && defined(__GNUC__)

/* Read the CPU's time-stamp counter: RDTSC returns the low half in EAX, the high half in EDX */
static inline uint64_t read_tsc(void)
{
    uint32_t lo, hi;
    __asm__ volatile ("rdtsc" : "=a"(lo), "=d"(hi));
    return ((uint64_t)hi << 32) | lo;
}

/* AT&T syntax: "addq source, destination". dst is read and written ("+"), any register ("r") */
static long add_asm(long a, long b)
{
    __asm__ ("addq %[src], %[dst]"
             : [dst] "+r" (a)
             : [src] "r"  (b)
             : "cc");                                /* clobbers the condition flags */
    return a;
}

int main(void)
{
    uint64_t t0 = read_tsc();
    long sum = add_asm(40, 2);
    uint64_t t1 = read_tsc();
    printf("40 + 2 = %ld, about %llu cycles\n", sum, (unsigned long long)(t1 - t0));
    return 0;
}

#else

int main(void)
{
    puts("this example needs GCC or Clang on x86-64");
    return 0;
}

#endif
```

| Constraint | Meaning |
|---|---|
| `"r"` | Any general-purpose register |
| `"a"`, `"b"`, `"c"`, `"d"`, `"S"`, `"D"` | A specific x86 register (`rax`, `rbx`, `rcx`, `rdx`, `rsi`, `rdi`) |
| `"m"` | A memory operand |
| `"i"` | An immediate constant |
| `"="` prefix | Output only |
| `"+"` prefix | Read and written |
| Clobbers `"cc"`, `"memory"`, `"rax"`… | Things the code changes that are not listed as outputs |

Use inline assembly as a last resort: for instructions with no intrinsic (special registers, system instructions in kernels and firmware). It disables optimization around it, is architecture- and compiler-specific (MSVC supports no inline assembly at all on x64), and mistakes in the constraints produce silent miscompilation. Prefer intrinsics, or put larger routines in a separate `.s` file.

---

## 44. Linking Internals

[Chapter 16](#16-multi-file-projects-and-build-systems) showed how to build programs from several files. This chapter looks at what object files contain and what the linker does with them — the knowledge you need to decode link errors.

### Object files and symbols

An object file contains machine code and data organized in **sections**, a **symbol table** naming what it defines and what it needs, and **relocations** marking the places to patch once final addresses are known. The format is ELF on Linux and the BSDs, Mach-O on macOS and PE/COFF on Windows.

| Section | Contents |
|---|---|
| `.text` | Machine code |
| `.rodata` | Read-only data: string literals, `const` objects |
| `.data` | Initialized writable globals and statics |
| `.bss` | Zero-initialized globals and statics (takes no space in the file) |
| `.symtab`, `.strtab` | Symbol table and its names |
| `.rela.*` | Relocations |
| `.debug_*` | Debug information (with `-g`) |

```c
/* counter.c */
#include <stdio.h>

int        counter_value = 5;            /* initialized global            */
int        counter_resets;               /* zero-initialized global       */
const char counter_name[] = "main";      /* read-only data                */
static int step = 1;                     /* internal linkage              */

void log_event(const char *msg);         /* defined in another file       */

static void note(void) { puts("bump"); } /* internal function             */

void counter_bump(void)
{
    counter_value += step;
    note();
    log_event("bumped");
}
```

```sh
$ gcc -c counter.c && nm counter.o
000000000000001a T counter_bump
0000000000000000 R counter_name
0000000000000000 B counter_resets
0000000000000000 D counter_value
                 U log_event
0000000000000000 t note
                 U puts
0000000000000004 d step
```

| `nm` letter | Meaning |
|---|---|
| `T` / `t` | Defined in `.text` — global / local (`static`) |
| `D` / `d` | Defined in `.data` — global / local |
| `B` / `b` | Defined in `.bss` — global / local |
| `R` / `r` | Defined in `.rodata` — global / local |
| `U` | **Undefined**: used here, must be provided by another object or library |
| `W` / `w` | Weak symbol |

The linker's job is **symbol resolution** (match every `U` with exactly one definition) and **relocation** (assign addresses and patch the code).

### The two classic link errors

```sh
$ gcc main.o counter.o -o app
counter.c:(.text+0x46): undefined reference to `log_event'
collect2: error: ld returned 1 exit status
```

*Undefined reference*: something was declared and used but no object or library on the command line defines it. Causes: a source file missing from the build, a missing `-l` flag, a library listed *before* the object that needs it, a misspelled name, or a C++ function called from C without `extern "C"`.

```sh
$ gcc main.o counter.o dup.o -o app
ld: dup.o:(.data+0x0): multiple definition of `counter_value'; counter.o:(.data+0x0): first defined here
```

*Multiple definition*: two objects define the same external symbol. Causes: a variable or non-inline function **defined** in a header, or two files using the same global name. Fix with `extern` in the header and one definition in a `.c` file, or make the symbol `static`.

Related subtleties:

- **Tentative definitions.** `int x;` at file scope in two files used to be merged silently ("common" symbols). Since GCC 10 the default is `-fno-common` and this is a multiple-definition error — as the standard always intended.
- **`inline` functions.** In C, a plain `inline` definition in a header does not emit an external function; if the compiler decides not to inline a call, you get an undefined reference unless exactly one `.c` file contains `extern inline` declaration of it. `static inline` avoids the whole issue.
- **Static library order.** The linker scans archives once, left to right, taking only members that satisfy currently undefined symbols. Put libraries after the objects that use them; for circular dependencies use `-Wl,--start-group … -Wl,--end-group`.

### Static versus dynamic linking

| | Static (`libfoo.a`) | Dynamic (`libfoo.so`, `.dylib`, `.dll`) |
|---|---|---|
| When resolved | At link time; code is copied into the executable | At load time, by the dynamic loader |
| Executable | Larger, self-contained | Smaller, needs the library at run time |
| Updates | Relink to pick up a fix | Replace the library file |
| Memory | Each program has its own copy | Code pages shared between processes |
| Start-up and calls | Fastest | Symbol lookup at start; calls go through an indirection |

How a call into a shared library works: the code is **position-independent** (`-fPIC`) and calls go through the **PLT** (procedure linkage table), which jumps via an address stored in the **GOT** (global offset table). With *lazy binding* the loader fills in each GOT entry on the first call.

```sh
gcc -shared -fPIC -Wl,-soname,libstack.so.1 stack.c -o libstack.so.1.0.0   # soname = ABI version
ln -s libstack.so.1.0.0 libstack.so.1      # what programs load at run time
ln -s libstack.so.1     libstack.so        # what -lstack finds at link time

gcc main.c -L. -lstack -Wl,-rpath,'$ORIGIN' -o app   # rpath: search next to the executable
ldd app                                    # which shared libraries will be loaded, and from where
```

The loader searches `rpath`/`runpath` entries, `LD_LIBRARY_PATH`, the cache built by `ldconfig`, then the default directories. `LD_PRELOAD=./mylib.so ./app` loads a library first so that its symbols take precedence — the mechanism behind many malloc debuggers and a handy way to inject test doubles into unmodified binaries.

### Symbol visibility

By default every non-`static` function in a shared library is exported, which pollutes the namespace, slows loading and blocks optimization. The better practice is to hide everything and export only the API:

```c
/* lib.c — build: gcc -shared -fPIC -fvisibility=hidden lib.c -o libdemo.so */
#define API __attribute__((visibility("default")))

API int lib_public(int x);

int lib_helper(int x) { return x * 2; }               /* external linkage, but not exported */

API int lib_public(int x) { return lib_helper(x) + 1; }
```

```sh
$ nm -D --defined-only libdemo.so
000000000000110b T lib_public
```

On Windows the equivalent is `__declspec(dllexport)` / `__declspec(dllimport)` ([Chapter 46](#46-c-on-windows)).

### Weak symbols, constructors, sections

```c
#include <stdio.h>

/* Weak declaration: the program links even if nobody defines on_startup */
__attribute__((weak)) void on_startup(void);

/* Weak definition: a default that any strong definition elsewhere replaces */
__attribute__((weak)) const char *app_name(void) { return "default-app"; }

__attribute__((constructor)) static void before_main(void) { puts("constructor: runs before main"); }
__attribute__((destructor))  static void after_main(void)  { puts("destructor: runs after main"); }

int main(void)
{
    if (on_startup)                                   /* null if no definition was linked in */
        on_startup();
    else
        puts("no on_startup hook linked in");
    printf("app name: %s\n", app_name());
    return 0;
}
```

Weak symbols implement optional hooks and overridable defaults (embedded vendors use them for interrupt handlers). `__attribute__((section("name")))` places an object in a named section, which linker scripts and "registration" tricks (collecting all test cases or commands into one array) build on.

### Linker scripts

On hosted systems the default linker script is fine. Firmware needs its own, to say where flash and RAM are and which sections go where:

```ld
/* Sketch of a microcontroller linker script */
MEMORY
{
    FLASH (rx)  : ORIGIN = 0x08000000, LENGTH = 512K
    RAM   (rwx) : ORIGIN = 0x20000000, LENGTH = 128K
}

SECTIONS
{
    .text : { KEEP(*(.isr_vector)) *(.text*) *(.rodata*) } > FLASH

    .data : { _sdata = .; *(.data*) _edata = .; } > RAM AT > FLASH   /* lives in RAM, stored in flash */

    .bss  : { _sbss = .; *(.bss*) *(COMMON) _ebss = .; } > RAM
}
```

The startup code copies `.data` from flash to RAM and zeroes `.bss` (using symbols like `_sdata`, `_ebss` defined by the script) before calling `main`.

### Useful options and tools

| Option | Effect |
|---|---|
| `-Wl,-Map=app.map` | Write a map file: where every symbol and section ended up |
| `-ffunction-sections -fdata-sections -Wl,--gc-sections` | Drop unused functions and data |
| `-flto` | Link-time optimization across translation units |
| `-static` | Link everything statically |
| `-Wl,--as-needed` | Do not record shared libraries that resolve no symbol |
| `-Wl,--no-undefined` | Fail if a shared library has unresolved symbols |
| `-s` / `strip` | Remove symbol tables and debug info |

| Tool | Shows |
|---|---|
| `nm`, `nm -D` | Symbols; dynamic symbols |
| `objdump -d`, `objdump -h` | Disassembly; section headers |
| `readelf -h -S -s -d` | ELF header, sections, symbols, dynamic section |
| `ldd` | Shared-library dependencies |
| `size` | Size of text, data and bss |
| `strings` | Printable strings in a binary |
| `addr2line -e app 0x401136` | Source line for an address (with `-g`) |
| `otool -L`, `dumpbin /dependents` | The macOS and Windows counterparts of `ldd` |

---

## 45. Compiler Extensions

Every compiler accepts more than ISO C. Extensions are how new features are tried out (`typeof`, attributes, binary literals and `__VA_OPT__` all started as extensions), and system code depends on them. Use them deliberately, behind macros, with a fallback.

### GNU attributes

`__attribute__((…))` is understood by GCC, Clang and most embedded compilers. In C23 mode the same attributes can be written `[[gnu::name]]`.

| Attribute | Applies to | Effect | Standard alternative |
|---|---|---|---|
| `format(printf, m, n)` | Function | Check arguments against the format string | — |
| `warn_unused_result` | Function | Warn if the return value is ignored | `[[nodiscard]]` (C23) |
| `unused` | Anything | Suppress "unused" warnings | `[[maybe_unused]]` (C23) |
| `noreturn` | Function | Never returns | `[[noreturn]]`, `_Noreturn` |
| `deprecated("msg")` | Anything | Warn on use | `[[deprecated]]` (C23) |
| `nonnull(1, 2)` / `returns_nonnull` | Function | Pointer arguments / result are never null | — |
| `malloc`, `alloc_size(1)` | Function | Result is fresh memory of the given size | — |
| `pure` / `const` | Function | No side effects / depends only on its arguments | `[[reproducible]]` / `[[unsequenced]]` (C23) |
| `always_inline` / `noinline` | Function | Force / forbid inlining | — |
| `hot` / `cold` | Function | Optimization and placement hints | — |
| `packed` | Struct | No padding between members | — |
| `aligned(n)` | Variable, type | Minimum alignment | `alignas` |
| `cleanup(fn)` | Local variable | Call `fn(&var)` at scope exit | (`defer`, proposed) |
| `constructor` / `destructor` | Function | Run before `main` / at exit | — |
| `weak`, `visibility("…")`, `section("…")` | Symbol | Linker behavior ([Chapter 44](#44-linking-internals)) | — |
| `fallthrough` | Statement | Intentional `switch` fall-through | `[[fallthrough]]` (C23) |

### Language extensions in action

```c
#include <stdarg.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>

/* ---- portability layer: one place that knows about the compiler ---- */
#if defined(__GNUC__) || defined(__clang__)
#define PRINTF_LIKE(fmt_index, first_arg) __attribute__((format(printf, fmt_index, first_arg)))
#define PACKED                            __attribute__((packed))
#define CLEANUP(fn)                       __attribute__((cleanup(fn)))
#define LIKELY(x)                         __builtin_expect(!!(x), 1)
#define UNLIKELY(x)                       __builtin_expect(!!(x), 0)
#else
#error "this example needs GCC or Clang"
#endif

/* format attribute: the compiler now checks calls like it checks printf */
PRINTF_LIKE(1, 2)
static void log_line(const char *fmt, ...)
{
    va_list ap;
    va_start(ap, fmt);
    vprintf(fmt, ap);
    va_end(ap);
    putchar('\n');
}

/* packed: exact wire layout (but members may be misaligned: do not take their addresses) */
struct PACKED WireHeader {
    uint8_t  type;
    uint32_t length;
    uint16_t checksum;
};

/* statement expression + typeof: a MAX that evaluates each argument once */
#define MAX(a, b) ({ __typeof__(a) a_ = (a); __typeof__(b) b_ = (b); a_ > b_ ? a_ : b_; })

/* case ranges */
static const char *classify(int c)
{
    switch (c) {
    case '0' ... '9':
        return "digit";
    case 'a' ... 'z':
    case 'A' ... 'Z':
        return "letter";
    default:
        return "other";
    }
}

/* cleanup: the file is closed on every path out of the scope */
static void close_file(FILE **f)
{
    if (*f != NULL)
        fclose(*f);
}

static long count_bytes(const char *path)
{
    CLEANUP(close_file) FILE *f = fopen(path, "rb");
    if (UNLIKELY(f == NULL))
        return -1;                                   /* close_file runs here too (and sees NULL) */
    long n = 0;
    while (fgetc(f) != EOF)
        n++;
    return n;                                        /* ... and here */
}

/* labels as values ("computed goto"): the fast dispatch loop used by interpreters */
static int run(const unsigned char *code)
{
    static void *const dispatch[] = {&&op_halt, &&op_inc, &&op_dec, &&op_double};
    int acc = 0;

#define NEXT() goto *dispatch[*code++]
    NEXT();
op_inc:
    acc++;
    NEXT();
op_dec:
    acc--;
    NEXT();
op_double:
    acc *= 2;
    NEXT();
op_halt:
    return acc;
#undef NEXT
}

int main(int argc, char *argv[])
{
    (void)argc;
    log_line("sizeof(struct WireHeader) = %zu", sizeof(struct WireHeader));    /* 7, not 12 */

    int i = 3;
    log_line("MAX(i++, 2) = %d, i = %d", MAX(i++, 2), i);                      /* 3, then i is 4 */

    log_line("'7' is a %s, 'q' is a %s, '+' is %s", classify('7'), classify('q'), classify('+'));

    log_line("%s is %ld bytes", argv[0], count_bytes(argv[0]));

    const unsigned char program[] = {1, 1, 3, 2, 0};       /* inc inc double dec halt */
    log_line("interpreter result: %d", run(program));      /* 3 */

    unsigned __int128 wide = (unsigned __int128)UINT64_MAX * UINT64_MAX;       /* 128-bit integers */
    log_line("high 64 bits: %016llx", (unsigned long long)(wide >> 64));       /* fffffffffffffffe */

    int fallback = 0 ?: 42;                                /* "elvis" operator: a ?: b is a ? a : b */
    log_line("0 ?: 42 = %d", fallback);
    return 0;
}
```

More extensions you will meet in existing code:

| Extension | Example | Notes |
|---|---|---|
| `__auto_type` | `__auto_type x = f();` | Predecessor of C23 `auto` |
| Zero-length arrays | `struct S { int n; char data[0]; };` | Predecessor of flexible array members |
| Nested functions | A function defined inside another | GCC only; needs an executable stack — avoid |
| `__builtin_types_compatible_p(T1, T2)` | Compile-time type comparison | `_Generic` covers most uses |
| `#pragma pack(push, 1)` | Packing for a region | Also MSVC |
| `#include_next`, `#pragma GCC diagnostic` | Header wrapping, local warning control | |
| `asm`, `__asm__` | Inline assembly | [Chapter 43](#43-simd-builtins-and-inline-assembly) |
| `__attribute__((vector_size(n)))` | SIMD vector types | [Chapter 43](#43-simd-builtins-and-inline-assembly) |

### Detecting features

```c
#if defined(__has_attribute)                      /* GCC 5+, Clang */
#  if __has_attribute(cleanup)
#    define HAVE_CLEANUP 1
#  endif
#endif

#if defined(__has_builtin) && __has_builtin(__builtin_add_overflow)
#  define HAVE_OVERFLOW_BUILTINS 1
#endif

#if defined(__clang__)
    /* Clang (which also defines __GNUC__, so test it first) */
#elif defined(__GNUC__)
    /* GCC: __GNUC__ and __GNUC_MINOR__ give the version */
#elif defined(_MSC_VER)
    /* MSVC: _MSC_VER is e.g. 1940 */
#endif
```

### MSVC equivalents

| GCC / Clang | MSVC | C23 |
|---|---|---|
| `__attribute__((noreturn))` | `__declspec(noreturn)` | `[[noreturn]]` |
| `__attribute__((deprecated))` | `__declspec(deprecated)` | `[[deprecated]]` |
| `__attribute__((aligned(16)))` | `__declspec(align(16))` | `alignas(16)` |
| `__attribute__((always_inline))` | `__forceinline` | — |
| `__attribute__((noinline))` | `__declspec(noinline)` | — |
| `__attribute__((visibility("default")))` | `__declspec(dllexport)` | — |
| `__attribute__((packed))` | `#pragma pack(push, 1)` … `#pragma pack(pop)` | — |
| `__builtin_expect` | — | — |
| `__builtin_unreachable()` | `__assume(0)` | `unreachable()` |
| `__thread` | `__declspec(thread)` | `thread_local` |

### Policy

- Decide which compilers you support and build with all of them in CI.
- Compile with `-std=c17`/`-std=c23` plus `-Wpedantic` to learn when you are using an extension by accident; `-std=gnu17` enables them without warnings.
- Wrap each extension in a macro defined in one header, with a fallback (often an empty expansion).
- Prefer the standard spelling whenever one exists.

---

## 46. C on Windows

The C language is the same on Windows; the platform around it is not. This chapter covers the toolchains, the differences that break ported code, and the basics of the Win32 API and Windows debugging tools.

### Toolchains

| Toolchain | Command | Notes |
|---|---|---|
| **MSVC** (Visual Studio / Build Tools) | `cl /std:c17 /W4 /Zi main.c` | Microsoft's compiler; run from a "Developer Command Prompt" |
| **clang-cl** | `clang-cl /std:c17 /W4 main.c` | Clang with MSVC-compatible options and ABI |
| **MinGW-w64** (via MSYS2) | `gcc -std=c17 -Wall main.c -o app.exe` | GCC targeting Windows; familiar flags, good standard support |
| **WSL** | Linux toolchain | A real Linux environment; produces Linux binaries, not Windows ones |

| MSVC option | GCC/Clang equivalent |
|---|---|
| `/W4`, `/WX` | `-Wall -Wextra`, `-Werror` |
| `/Od`, `/O2` | `-O0`, `-O2` |
| `/Zi` | `-g` (debug info goes to a separate `.pdb` file) |
| `/std:c11`, `/std:c17`, `/std:clatest` | `-std=c11`, `-std=c17`, newest supported |
| `/D NAME`, `/I dir` | `-DNAME`, `-Idir` |
| `/Fe:app.exe` | `-o app` |
| `/MD` / `/MT` | Dynamic / static C runtime library |
| `/fsanitize=address` | `-fsanitize=address` |
| `/analyze` | `-fanalyzer` |
| `/RTC1` | Run-time checks for uninitialized locals and stack corruption (debug builds) |

MSVC's C support has historically lagged: it gained C11/C17 modes only in Visual Studio 2019, has never supported variable-length arrays, and added `<threads.h>` and atomics later still. Check the documentation for your version before relying on newer features, or use clang-cl or MinGW-w64.

### Differences that break ported code

| Topic | Linux / macOS | Windows |
|---|---|---|
| `long` | 64 bits (LP64) | **32 bits** (LLP64) — use `int64_t`, `size_t`, `intptr_t` |
| `wchar_t` | 32 bits, UTF-32 | 16 bits, UTF-16 |
| Text encoding of narrow APIs | UTF-8 | A legacy code page by default; wide (`W`) APIs are UTF-16 |
| Line endings | `\n` | `\r\n`; text-mode streams translate — open binary files with `"rb"`/`"wb"` |
| Path separator | `/` | `\` (most APIs also accept `/`); drive letters; legacy 260-character limit |
| File names | Case-sensitive | Case-insensitive |
| Process creation | `fork` + `exec` | `CreateProcess` (there is no `fork`) |
| Shared libraries | `.so`, everything exported by default | `.dll`, nothing exported unless marked |
| POSIX headers | `<unistd.h>`, `<pthread.h>`, `<dirent.h>`… | Not available with MSVC |
| POSIX names in the C runtime | `strdup`, `strcasecmp`, `fileno` | `_strdup`, `_stricmp`, `_fileno` |
| `ssize_t` | Defined | Not defined (`SSIZE_T` in `<BaseTsd.h>`) |
| Deleting an open file | Allowed | Fails by default |

MSVC also warns that standard functions such as `strcpy` and `fopen` are "unsafe" and suggests the `_s` variants; define `_CRT_SECURE_NO_WARNINGS` to silence this, and use `snprintf` and explicit length checks instead.

### Win32 API basics

The Win32 API uses **handles** (`HANDLE`) instead of file descriptors, its own type names (`DWORD` = 32-bit unsigned, `BOOL`, `LPCWSTR` = pointer to a constant wide string), and `GetLastError()` instead of `errno`. Functions come in `A` (code page) and `W` (UTF-16) versions; call the `W` versions.

```c
/* Windows only — file I/O with the Win32 API */
#include <windows.h>
#include <stdio.h>

int main(void)
{
    HANDLE h = CreateFileW(L"demo.txt", GENERIC_WRITE, 0, NULL,
                           CREATE_ALWAYS, FILE_ATTRIBUTE_NORMAL, NULL);
    if (h == INVALID_HANDLE_VALUE) {
        fprintf(stderr, "CreateFileW failed: error %lu\n", GetLastError());
        return 1;
    }

    const char msg[] = "written with WriteFile\r\n";
    DWORD written = 0;
    if (!WriteFile(h, msg, (DWORD)(sizeof msg - 1), &written, NULL)) {
        fprintf(stderr, "WriteFile failed: error %lu\n", GetLastError());
        CloseHandle(h);
        return 1;
    }
    CloseHandle(h);                              /* every handle must be closed */

    printf("wrote %lu bytes\n", written);
    DeleteFileW(L"demo.txt");
    return 0;
}
```

```c
/* Windows only — threads and a critical section (compare with Chapter 25) */
#include <windows.h>
#include <stdio.h>

static CRITICAL_SECTION lock;
static long counter;

static DWORD WINAPI worker(LPVOID arg)
{
    (void)arg;
    for (int i = 0; i < 100000; i++) {
        EnterCriticalSection(&lock);
        counter++;
        LeaveCriticalSection(&lock);
    }
    return 0;
}

int main(void)
{
    HANDLE threads[4];
    InitializeCriticalSection(&lock);
    for (int i = 0; i < 4; i++) {
        threads[i] = CreateThread(NULL, 0, worker, NULL, 0, NULL);
        if (threads[i] == NULL)
            return 1;
    }
    WaitForMultipleObjects(4, threads, TRUE, INFINITE);      /* join all */
    for (int i = 0; i < 4; i++)
        CloseHandle(threads[i]);
    DeleteCriticalSection(&lock);

    printf("counter = %ld\n", counter);                      /* 400000 */
    return 0;
}
```

```c
/* Windows only — converting UTF-8 to the UTF-16 that W functions expect */
#include <windows.h>
#include <stdio.h>

int main(void)
{
    const char *utf8 = "caf\xC3\xA9.txt";
    wchar_t wide[MAX_PATH];

    int n = MultiByteToWideChar(CP_UTF8, MB_ERR_INVALID_CHARS, utf8, -1, wide, MAX_PATH);
    if (n == 0) {
        fprintf(stderr, "conversion failed: error %lu\n", GetLastError());
        return 1;
    }
    SetConsoleOutputCP(CP_UTF8);                 /* let printf show UTF-8 in the console */
    printf("%s -> %d UTF-16 code units (including the terminator)\n", utf8, n);
    return 0;
}
```

| Task | POSIX | Win32 |
|---|---|---|
| Open / read / write / close | `open`, `read`, `write`, `close` | `CreateFileW`, `ReadFile`, `WriteFile`, `CloseHandle` |
| Error code and message | `errno`, `strerror` | `GetLastError`, `FormatMessageW` |
| Start a process | `fork`, `exec`, `waitpid` | `CreateProcessW`, `WaitForSingleObject` |
| Threads | `pthread_create`, `pthread_join` | `CreateThread` / `_beginthreadex`, `WaitForSingleObject` |
| Mutex / condition variable | `pthread_mutex_t`, `pthread_cond_t` | `CRITICAL_SECTION` / `SRWLOCK`, `CONDITION_VARIABLE` |
| Memory mapping | `mmap` | `CreateFileMappingW`, `MapViewOfFile` |
| Dynamic loading | `dlopen`, `dlsym` | `LoadLibraryW`, `GetProcAddress` |
| Sockets | BSD sockets | Winsock: `WSAStartup` first, `closesocket` instead of `close`, `SOCKET` type |
| Many connections | `epoll`, `kqueue` | I/O completion ports, `WSAPoll` |
| Directory listing | `opendir`, `readdir` | `FindFirstFileW`, `FindNextFileW` |
| Ctrl-C | `sigaction(SIGINT, …)` | `SetConsoleCtrlHandler` |
| High-resolution time | `clock_gettime` | `QueryPerformanceCounter` |
| Sleep | `nanosleep` | `Sleep(milliseconds)` |

### DLLs: exporting and importing

```c
/* mylib.h */
#ifndef MYLIB_H
#define MYLIB_H

#if defined(_WIN32)
#  if defined(MYLIB_BUILD)
#    define MYLIB_API __declspec(dllexport)      /* building the DLL */
#  else
#    define MYLIB_API __declspec(dllimport)      /* using the DLL */
#  endif
#elif defined(__GNUC__)
#  define MYLIB_API __attribute__((visibility("default")))
#else
#  define MYLIB_API
#endif

MYLIB_API int mylib_add(int a, int b);

#endif /* MYLIB_H */
```

```sh
cl /LD /DMYLIB_BUILD mylib.c          # produces mylib.dll and the import library mylib.lib
cl main.c mylib.lib                   # link against the import library
```

### Writing portable code

Keep platform-specific code in one small layer with a common interface:

```c
/* portable sleep and monotonic clock */
#if defined(_WIN32)
#include <windows.h>

static void sleep_ms(unsigned ms) { Sleep(ms); }

static double now_seconds(void)
{
    LARGE_INTEGER freq, count;
    QueryPerformanceFrequency(&freq);
    QueryPerformanceCounter(&count);
    return (double)count.QuadPart / (double)freq.QuadPart;
}

#else
#define _POSIX_C_SOURCE 200809L
#include <time.h>

static void sleep_ms(unsigned ms)
{
    struct timespec ts = {.tv_sec = ms / 1000, .tv_nsec = (long)(ms % 1000) * 1000000L};
    nanosleep(&ts, NULL);
}

static double now_seconds(void)
{
    struct timespec ts;
    clock_gettime(CLOCK_MONOTONIC, &ts);
    return (double)ts.tv_sec + (double)ts.tv_nsec / 1e9;
}
#endif

#include <stdio.h>

int main(void)
{
    double start = now_seconds();
    sleep_ms(50);
    printf("slept for about %.0f ms\n", (now_seconds() - start) * 1000.0);
    return 0;
}
```

Guidelines: use fixed-width types and `size_t` rather than `long`; open data files in binary mode; treat text as UTF-8 internally and convert at the API boundary; avoid VLAs and GNU extensions if MSVC is a target; build and test on Windows in CI rather than hoping.

### Debugging on Windows

| Tool | Use |
|---|---|
| **Visual Studio debugger** | Breakpoints, data breakpoints, watch and memory windows, edit-and-continue; build with `/Zi /Od` |
| **WinDbg** | Crash dumps, kernel debugging; `!analyze -v` explains a crash, `k` prints the stack |
| **AddressSanitizer** | `/fsanitize=address` with MSVC or clang-cl |
| **CRT debug heap** | Leak reports and heap checks in debug builds (below) |
| **`/RTC1`, `/GS`** | Run-time checks and stack cookies |
| **`/analyze`** | Static analysis; understands SAL annotations such as `_In_` and `_Out_writes_(n)` |
| **Application Verifier**, **Dr. Memory** | Heap and handle misuse detection without recompiling (Valgrind does not run on Windows) |
| **Process Explorer, Process Monitor** | What a process has open and which system calls it makes |

```c
/* Windows only (debug builds) — leak report from the C runtime */
#define _CRTDBG_MAP_ALLOC
#include <stdlib.h>
#include <crtdbg.h>

int main(void)
{
    _CrtSetDbgFlag(_CRTDBG_ALLOC_MEM_DF | _CRTDBG_LEAK_CHECK_DF);   /* dump leaks at exit */

    char *leak = malloc(64);         /* never freed: reported with file and line */
    (void)leak;
    return 0;
}
```

---

## 47. More Build Tooling

Make and CMake ([Chapter 16](#16-multi-file-projects-and-build-systems)) are the most common, but not the only, choices.

### The landscape

| Tool | Kind | Notes |
|---|---|---|
| **Make** | Build system | Universal, simple for small projects; no built-in configuration or dependency discovery |
| **Ninja** | Build executor | Very fast; not written by hand — generated by CMake or Meson |
| **CMake** | Meta build system | De facto standard; generates Makefiles, Ninja files, Visual Studio projects |
| **Meson** | Meta build system | Clean syntax, fast, good defaults; always builds out of tree with Ninja |
| **Autotools** | Meta build system | `./configure && make && make install`; common in older Unix projects |
| **Bazel, Buck2** | Build systems | Hermetic and cacheable; for very large repositories |
| **xmake, premake, SCons, Zig build** | Alternatives | Smaller communities |
| **pkg-config** | Dependency discovery | Reports the flags needed to use an installed library |
| **vcpkg, Conan** | Package managers | Download and build third-party libraries |
| **ccache, sccache** | Compiler caches | Reuse object files across rebuilds |

### Meson

```meson
# meson.build
project('app', 'c',
  version: '1.0.0',
  default_options: ['c_std=c17', 'warning_level=3'])

stack = static_library('stack', 'stack.c')

executable('app', 'main.c', link_with: stack)

test_stack = executable('test_stack', 'test_stack.c', link_with: stack)
test('stack unit tests', test_stack)
```

```sh
meson setup build                              # configure (out-of-tree, Ninja backend)
meson compile -C build                         # build
meson test -C build                            # run the tests

meson setup build-asan -Db_sanitize=address,undefined    # a sanitizer build
meson setup build-rel --buildtype=release -Db_lto=true   # an optimized build with LTO
meson setup build-cov -Db_coverage=true                  # coverage instrumentation
```

Dependencies are one line: `zlib = dependency('zlib')`, then `dependencies: zlib` on the target.

### pkg-config

Libraries install a small `.pc` file describing how to compile and link against them:

```sh
pkg-config --cflags --libs zlib                # prints e.g.  -lz
gcc main.c $(pkg-config --cflags --libs zlib) -o app
```

```cmake
# In CMake
find_package(PkgConfig REQUIRED)
pkg_check_modules(ZLIB REQUIRED IMPORTED_TARGET zlib)
target_link_libraries(app PRIVATE PkgConfig::ZLIB)
```

### Package managers

C has no official package manager. The two most used are **vcpkg** and **Conan**; both integrate with CMake through a toolchain file.

```json
{
  "name": "app",
  "version": "1.0.0",
  "dependencies": ["zlib", "cjson"]
}
```

```sh
# vcpkg, manifest mode: vcpkg.json (above) sits next to CMakeLists.txt
cmake -S . -B build -DCMAKE_TOOLCHAIN_FILE="$VCPKG_ROOT/scripts/buildsystems/vcpkg.cmake"
cmake --build build
```

```ini
# conanfile.txt (Conan 2)
[requires]
zlib/1.3.1

[generators]
CMakeDeps
CMakeToolchain
```

```sh
conan install . --output-folder=build --build=missing
cmake -S . -B build -DCMAKE_TOOLCHAIN_FILE=build/conan_toolchain.cmake -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

In both cases the `CMakeLists.txt` then uses `find_package(ZLIB REQUIRED)` and `target_link_libraries(app PRIVATE ZLIB::ZLIB)`.

Alternatives without a package manager: the system's packages (`apt`, `dnf`, `brew`); *vendoring* the dependency's source into your repository (common for single-file libraries); git submodules; or CMake's `FetchContent`:

```cmake
include(FetchContent)
FetchContent_Declare(unity
  GIT_REPOSITORY https://github.com/ThrowTheSwitch/Unity.git
  GIT_TAG        v2.6.0)
FetchContent_MakeAvailable(unity)
target_link_libraries(test_stack PRIVATE unity)
```

### Everyday accelerators

| Tool / option | What it gives you |
|---|---|
| `cmake -G Ninja` | Faster builds than Makefiles |
| `-DCMAKE_EXPORT_COMPILE_COMMANDS=ON` | `compile_commands.json`, which clangd, clang-tidy and editors use to understand your code (Meson writes it automatically; for Make use `bear -- make`) |
| `ccache` | `CC="ccache gcc"` or `-DCMAKE_C_COMPILER_LAUNCHER=ccache` |
| `make -j$(nproc)`, `cmake --build build -j` | Parallel builds |
| `CMakePresets.json` | Named, shareable configurations (debug, release, asan) |
| Out-of-tree builds | Several configurations side by side; `rm -rf build` is a clean |

### Cross-compilation

A cross compiler runs on one machine (the *host*) and produces code for another (the *target*). Toolchains are named by target triple:

```sh
aarch64-linux-gnu-gcc -O2 main.c -o app-arm64         # 64-bit ARM Linux
arm-none-eabi-gcc -mcpu=cortex-m4 -mthumb -ffreestanding -nostdlib ...   # bare-metal microcontroller
x86_64-w64-mingw32-gcc main.c -o app.exe              # Windows executable built on Linux
qemu-aarch64 -L /usr/aarch64-linux-gnu ./app-arm64    # run a foreign binary under emulation
```

```cmake
# toolchain-aarch64.cmake — use with: cmake -DCMAKE_TOOLCHAIN_FILE=toolchain-aarch64.cmake
set(CMAKE_SYSTEM_NAME Linux)
set(CMAKE_SYSTEM_PROCESSOR aarch64)
set(CMAKE_C_COMPILER aarch64-linux-gnu-gcc)
set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)
set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)
```

Cross-compiling is where sloppy assumptions surface: the size of `long`, the signedness of `char`, endianness, alignment. Code that follows [Chapter 36](#36-style-and-best-practices) ports without changes.

---

## 48. Niche Corners of the Language

Things you can go years without needing, but will eventually meet in someone else's code — or in an interview.

### Curiosities

```c
#include <stdio.h>

#define TYPE_OF(x) _Generic((x),                                  \
        int: "int", unsigned: "unsigned", long: "long",           \
        unsigned long: "unsigned long", long long: "long long",   \
        default: "other")

static int twice(int x) { return 2 * x; }

int main(void)
{
    /* 1. a[i] is defined as *(a + i), and addition commutes */
    int a[] = {10, 20, 30};
    printf("%d %d %c\n", a[1], 1[a], "hello"[1]);            /* 20 20 e */

    /* 2. Character constants have type int; sizeof does not evaluate its operand */
    int n = 5;
    size_t size = sizeof(n++);
    printf("%zu %zu %d %zu\n", sizeof 'a', sizeof(char), n, size);   /* 4 1 5 4 */

    /* 3. A string literal includes its terminator */
    printf("%zu\n", sizeof "abc");                           /* 4 */

    /* 4. The "goes to" operator is just post-decrement followed by > */
    int x = 10;
    while (x --> 7)
        printf("%d ", x);                                    /* 9 8 7 */
    putchar('\n');

    /* 5. The type of an integer constant depends on its value and base */
    printf("%s %s %s\n", TYPE_OF(2147483647), TYPE_OF(2147483648), TYPE_OF(0x80000000));
    /* int long unsigned   (with 32-bit int and 64-bit long) */

    /* 6. A function name decays to a pointer, and dereferencing gives the function back */
    printf("%d %d %d\n", twice(4), (*twice)(4), (****twice)(4));   /* 8 8 8 */

    /* 7. A plain-int bit-field of width 1 may be signed: it then holds 0 and -1, not 0 and 1 */
    struct { int flag : 1; } bits;
    int one = 1;
    bits.flag = one;
    printf("%d\n", bits.flag);                               /* -1 with GCC and Clang */

    /* 8. The comma operator evaluates left to right and yields the right operand */
    int y = (x += 3, x * 2);
    printf("%d\n", y);                                       /* x was 6 after the loop: (9) * 2 = 18 */
    return 0;
}
```

Because of point 5, `-2147483648` is the *long* expression `-(2147483648)`; that is why `<limits.h>` defines `INT_MIN` as `(-2147483647 - 1)`.

### Alternative spellings: digraphs, trigraphs, `<iso646.h>`

For keyboards and character sets that lacked `{ } [ ] # \ ^ | ~`, C acquired alternative spellings.

| Digraph | Means | `<iso646.h>` macro | Means |
|---|---|---|---|
| `<:` `:>` | `[` `]` | `and`, `or`, `not` | `&&`, `\|\|`, `!` |
| `<%` `%>` | `{` `}` | `bitand`, `bitor`, `xor`, `compl` | `&`, `\|`, `^`, `~` |
| `%:` `%:%:` | `#` `##` | `and_eq`, `or_eq`, `xor_eq`, `not_eq` | `&=`, `\|=`, `^=`, `!=` |

```c
%:include <iso646.h>
%:include <stdio.h>

int main(void)
<%
    int a<:3:> = <%1, 2, 3%>;
    if (a<:0:> == 1 and not (a<:1:> == 5))
        puts("digraphs and iso646.h still work");
    return 0;
%>
```

**Trigraphs** (`??=` for `#`, `??/` for `\`, `??(` for `[`…) were replaced even inside string literals, which made `"what??!"` print `what|`. They were removed in C23.

### Duff's device

`case` labels may appear anywhere inside the `switch` body, even in the middle of a loop. Tom Duff used this in 1983 to unroll a copy loop while handling the leftover count:

```c
#include <stdio.h>
#include <string.h>

static void duff_copy(char *to, const char *from, size_t count)
{
    if (count == 0)
        return;
    size_t rounds = (count + 7) / 8;
    switch (count % 8) {                 /* jump into the middle of the loop */
    case 0: do { *to++ = *from++;        /* fall through */
    case 7:      *to++ = *from++;        /* fall through */
    case 6:      *to++ = *from++;        /* fall through */
    case 5:      *to++ = *from++;        /* fall through */
    case 4:      *to++ = *from++;        /* fall through */
    case 3:      *to++ = *from++;        /* fall through */
    case 2:      *to++ = *from++;        /* fall through */
    case 1:      *to++ = *from++;
            } while (--rounds > 0);
    }
}

int main(void)
{
    const char src[] = "Duff's device copies in unrolled steps";
    char dst[sizeof src];
    duff_copy(dst, src, sizeof src);
    printf("%s (%s)\n", dst, strcmp(dst, src) == 0 ? "identical" : "different");
    return 0;
}
```

Today it is a curiosity: `memcpy` and the optimizer do better. But the same trick powers the next one.

### Coroutines from `switch`

A coroutine is a function that can suspend itself and later resume where it left off. C has none, but a `switch` on a saved state can jump back into the middle of a function (Simon Tatham's technique, also the basis of *protothreads*):

```c
#include <stdio.h>

#define CR_BEGIN(state)        switch (state) { case 0:
#define CR_YIELD(state, value) do { (state) = __LINE__; return (value); case __LINE__:; } while (0)
#define CR_END()               }

/* A generator: each call returns the next Fibonacci number, then -1 when exhausted */
static int next_fib(void)
{
    static int state = 0;                /* where to resume */
    static int a, b, i;                  /* locals must survive between calls */

    CR_BEGIN(state);
    a = 0;
    b = 1;
    for (i = 0; i < 10; i++) {
        CR_YIELD(state, b);              /* return b; the next call continues right here */
        int next = a + b;
        a = b;
        b = next;
    }
    CR_END();

    state = -1;                          /* finished: no case matches from now on */
    return -1;
}

int main(void)
{
    int v;
    while ((v = next_fib()) != -1)
        printf("%d ", v);                /* 1 1 2 3 5 8 13 21 34 55 */
    putchar('\n');
    return 0;
}
```

Limitations: state lives in `static` variables (or a context struct you pass in), so the simple form is not re-entrant; you cannot yield from inside a nested `switch`; at most one yield per source line. For real concurrency use threads, or write the state machine explicitly ([Chapter 20](#20-data-structures-and-design-patterns)).

### Decimal floating point

C23 specifies optional decimal types `_Decimal32`, `_Decimal64` and `_Decimal128` (literal suffixes `df`, `dd`, `dl`), which represent decimal fractions exactly — what financial code needs. Support is patchy: GCC implements them on some targets, Clang and MSVC do not, and most C libraries cannot print them.

```c
#include <stdio.h>

int main(void)
{
    printf("binary:  0.1 + 0.2 == 0.3 is %s\n", 0.1 + 0.2 == 0.3 ? "true" : "false");
#if defined(__DEC64_MAX__)               /* GCC defines this where decimal floating point exists */
    _Decimal64 a = 0.1DD, b = 0.2DD;
    printf("decimal: 0.1 + 0.2 == 0.3 is %s\n", a + b == 0.3DD ? "true" : "false");
#else
    puts("decimal floating point is not available with this compiler");
#endif
    return 0;
}
```

### Annex K: the "bounds-checking interfaces"

C11 added an optional annex with functions such as `strcpy_s`, `strcat_s`, `sprintf_s` and `memcpy_s`, which take destination sizes and call a *constraint handler* on violations. In practice only Microsoft's runtime ships a (slightly different) version; glibc, musl and the BSD and Apple libraries do not. Portable code tests for it and falls back:

```c
#define __STDC_WANT_LIB_EXT1__ 1         /* ask for Annex K, if the library has it */
#include <stdio.h>
#include <string.h>

int main(void)
{
    char dst[8];
#if defined(__STDC_LIB_EXT1__)
    if (strcpy_s(dst, sizeof dst, "hello") != 0)
        return 1;
    puts("used strcpy_s");
#else
    snprintf(dst, sizeof dst, "%s", "hello");
    puts("Annex K is not available; used snprintf");
#endif
    puts(dst);
    return 0;
}
```

The practical advice is unchanged: `snprintf`, explicit lengths, and sanitizers.

### Fossils you may dig up

```c
/* K&R C (1978): no prototypes, implicit int. Invalid since C99 / C23. */
main(argc, argv)
int argc;
char **argv;
{
    printf("hello, world\n");
}
```

| Fossil | Status |
|---|---|
| K&R-style function definitions | Obsolescent since C89, removed in C23 |
| Implicit `int` (`static x;`, `main() { }`) and implicit function declarations | Removed in C99 |
| `gets` | Removed in C11 |
| `register` | Still valid; ignored by modern compilers except that you cannot take the address |
| `auto` as a storage class | Still valid for locals; C23 also uses it for type inference |
| The "struct hack" (`char data[1];` as the last member, over-allocated) | Replaced by flexible array members in C99 |
| `void main()` | Never standard for hosted programs; use `int main(void)` |
| `int main(int argc, char **argv, char **envp)` | A common Unix extension; `getenv` is the portable way |
| Multi-character constants (`'ab'`) | Valid, with an implementation-defined value |
| `_Imaginary` types | Optional since C99; essentially unimplemented |
| `<stdnoreturn.h>`, `_Noreturn` | Obsolescent in C23; use `[[noreturn]]` |
| `ATOMIC_VAR_INIT`, `DECIMAL_DIG` | Obsolescent or removed in C23 |

---

# Appendices

## Appendix A. Exercises

Reading about C is not enough; the language is learned by writing it. Exercises are grouped by chapter and graded ★ (warm-up), ★★ (takes some thought) and ★★★ (a small project). Those marked **[S]** have a worked solution at the end of this appendix. Compile everything with `-Wall -Wextra -fsanitize=address,undefined`.

### Part I — Fundamentals

**Chapters 2–3: Toolchain and program structure**

1. ★ Compile "Hello, World!" four times, stopping after each stage (`-E`, `-S`, `-c`, full link). Look at each output file.
2. ★ Write a program that prints its own source file name and line number using predefined macros, and the C standard version it was compiled with.
3. ★ Introduce three different mistakes into a working program (a missing semicolon, an undeclared variable, a missing function definition). Which stage reports each one?

**Chapter 4: Data types**

4. ★ Print the size, minimum and maximum of every integer type on your machine using `<limits.h>`.
5. ★ Read a temperature in Fahrenheit and print it in Celsius with one decimal place. What happens if you write `5 / 9` instead of `5.0 / 9`?
6. ★★ Without running it, predict the output of `printf("%d %u\n", -1, -1);` and of `unsigned char c = 300;`. Then check.

**Chapter 5: Variables and storage**

7. ★ Write a function that returns how many times it has been called, using a `static` local variable.
8. ★★ Create two source files that share one global counter through an `extern` declaration, and a `static` helper in each with the same name. Explain why the helpers do not clash.

**Chapter 6: Operators**

9. ★ Write an expression that tests whether a year is a leap year. Then write `is_leap_year` as a function.
10. ★★ Explain the result of each: `7 / 2`, `-7 / 2`, `-7 % 2`, `7 / 2.0`, `1 / 2 * 2.0`, `sizeof(char) + sizeof 'a'`.
11. ★★ Swap two integers without a temporary variable using XOR. What goes wrong if both arguments refer to the same object?

**Chapter 7: Control flow**

12. ★ Print a multiplication table from 1×1 to 10×10 with aligned columns.
13. ★★ **[S]** Find the starting number below 10 000 that produces the longest Collatz sequence (n → n/2 if even, 3n+1 if odd, until 1).
14. ★★ Write a number-guessing game: the program picks a number from 1 to 100 and answers "higher" or "lower" until the user finds it.
15. ★★ Print all prime numbers below 1000 using the sieve of Eratosthenes.

**Chapter 8: Functions**

16. ★ Write `int power(int base, unsigned exp)` iteratively, then recursively, then in O(log n) multiplications.
17. ★★ Write a function `bool solve_quadratic(double a, double b, double c, double *x1, double *x2)` that reports through its return value whether real roots exist.
18. ★★ Write a `sum` program that adds all its command-line arguments, rejecting any argument that is not a number.
19. ★★★ Write `my_printf` supporting `%d`, `%s`, `%c` and `%%` using `<stdarg.h>` and `putchar` only.

### Part II — Core building blocks

**Chapter 9: Arrays**

20. ★ Write functions that return the minimum, maximum and average of an `int` array.
21. ★★ **[S]** Rotate an array left by `k` positions in place, using O(1) extra memory.
22. ★★ Remove duplicates from a sorted array in place and return the new length.
23. ★★ Multiply two matrices whose dimensions are known only at run time, using VLA parameters.

**Chapter 10: Strings**

24. ★ Implement `my_strlen`, `my_strcpy`, `my_strcmp` and `my_strchr` without `<string.h>`.
25. ★★ **[S]** Write `is_palindrome`, ignoring case and anything that is not a letter or digit ("A man, a plan, a canal: Panama").
26. ★★ **[S]** Write `char *replace_all(const char *s, const char *from, const char *to)` that returns a newly allocated string.
27. ★★ Count the frequency of each word in a text read from standard input.
28. ★★★ Write `split`, which breaks a string at a delimiter and returns a `NULL`-terminated, dynamically allocated array of dynamically allocated strings — and `split_free`.

**Chapter 11: Pointers**

29. ★ Write `void min_max(const int *a, size_t n, int *min, int *max)`.
30. ★★ **[S]** Implement `my_memmove`, handling overlapping regions correctly.
31. ★★ Explain in words, then confirm with code: `int *a[3]`, `int (*b)[3]`, `int (*c)(void)`, `int *(*d[2])(int)`.
32. ★★ Write a generic `void reverse(void *base, size_t count, size_t size)` that reverses an array of any element type.

**Chapter 12: Structs, unions, enums**

33. ★ Define a `Date` struct and write `date_compare` and `date_add_days`.
34. ★★ Reorder the members of `struct { char a; double b; char c; int d; short e; }` to minimize its size; verify with `sizeof` and `offsetof`.
35. ★★ Build a tagged union `Shape` (circle, rectangle, triangle) with `area` and `perimeter` functions that `switch` on the tag.
36. ★★★ Write a tiny JSON-like value type (null, bool, number, string, array) as a tagged union, with `print` and `free` functions.

**Chapter 13: Dynamic memory**

37. ★ Read integers from standard input until end of file into a growing array, then print them in reverse.
38. ★★ **[S]** Check whether brackets `()[]{}` in a string are balanced, using a dynamically growing stack.
39. ★★ Implement a string builder: `sb_append(sb, text)`, `sb_appendf(sb, fmt, …)`, `sb_finish`.
40. ★★★ Run one of your earlier programs under Valgrind or AddressSanitizer and fix every report. Then deliberately add a leak, an overflow and a use-after-free and study the three reports.

**Chapter 14: Input and output**

41. ★ Copy one file to another, byte by byte, with full error checking.
42. ★★ **[S]** Write `hexdump`: print a file as offsets, hex bytes and printable characters, 16 bytes per line.
43. ★★ Write `tail -n N`: print the last N lines of a file of any size.
44. ★★★ Define a binary file format for an array of records (header with magic number, version and count; fixed little-endian field encoding). Write `save` and `load` that work regardless of the host's endianness and struct padding.

**Chapter 15: The preprocessor**

45. ★ Write a `SWAP(type, a, b)` macro that is safe to use in an `if` without braces.
46. ★★ Write an `ASSERT_MSG(cond, fmt, …)` macro that prints file, line, the failed expression and a formatted message, then aborts — and that compiles to nothing when `NDEBUG` is defined.
47. ★★ Use an X-macro to define an enum of colors together with a `color_name` function and a `color_from_name` function.

**Chapter 16: Multi-file projects**

48. ★★ Turn your growing array into a module with an opaque type (`intvec.h`, `intvec.c`), a client program and a Makefile with automatic header dependencies.
49. ★★ Build the module as a static library and as a shared library and link the client against each.

**Chapter 17: Standard library**

50. ★ Sort an array of strings alphabetically, then by length, with `qsort`.
51. ★★ Print the current date as "Monday, 7 December 2026" and compute the number of days until the next 1 January.
52. ★★ Write a function that measures how long another function takes, using `timespec_get`.

### Part III — Advanced C

**Chapter 18: Undefined behavior**

53. ★★ For each snippet, say whether the behavior is defined, unspecified, implementation-defined or undefined: `i = i++ + 1;` — `x << 32` for 32-bit `x` — `(char)200` — `f(a(), b())` — `INT_MAX + 1` — `UINT_MAX + 1` — `-1 >> 1`.
54. ★★ Write a function that checks for signed overflow *after* adding. Compile with `-O2` and inspect the assembly: did the check survive? Rewrite it correctly.

**Chapter 19: Memory model**

55. ★ Print the bytes of an `int`, a `float` and a struct to see endianness and padding.
56. ★★ Write `uint32_t read_be32(const unsigned char *)` and `write_be32`, and use them to byte-swap a value portably.

**Chapter 20: Data structures and patterns**

57. ★★ **[S]** Detect whether a singly linked list contains a cycle, in O(1) memory.
58. ★★ Add `map_remove` and automatic resizing (when the load factor exceeds 0.75) to the hash map.
59. ★★★ Implement a doubly linked list as an intrusive container and use it to build an LRU cache together with the hash map.
60. ★★★ Write a small plug-in "shape" system with a vtable: add a `Triangle` without changing any existing function.

**Chapter 21: Type-generic programming**

61. ★★ Write a `_Generic`-based `abs_of(x)` that picks `abs`, `labs`, `llabs`, `fabsf`, `fabs` or `fabsl`.
62. ★★ Write a type-safe `ARRAY_LEN` that fails to compile when given a pointer instead of an array.

**Chapter 22: Bit manipulation**

63. ★★ **[S]** Reverse the bits of a `uint32_t`, and compute its parity, without a loop over all bits for the parity.
64. ★★ Pack a date (day 1–31, month 1–12, year 0–4095) into a `uint32_t` with shifts and masks, and unpack it again.
65. ★★ Implement a Bloom filter over a bitset using two hash functions.

**Chapter 23: Floating point**

66. ★ Sum `0.1` one million times in a `float` and in a `double`; explain the two errors.
67. ★★ Solve a quadratic whose roots differ enormously in magnitude (`x² − 10⁸x + 1`) with the textbook formula, then with a numerically stable one.

**Chapter 24: Error handling**

68. ★★ Rewrite a function that opens two files and allocates a buffer so that every failure path releases exactly what was acquired — once with nested `if`s, once with `goto cleanup`. Compare.

**Chapter 25: Concurrency**

69. ★★ **[S]** Sum a large array with four threads, each handling a quarter, and combine the results.
70. ★★ Remove the mutex from the counter example, run it under ThreadSanitizer, and read the report.
71. ★★★ Write a thread pool: a fixed set of worker threads taking function-pointer jobs from the bounded queue.

**Chapters 26–27: Performance and security**

72. ★★ Benchmark summing an `N×N` matrix by rows and by columns for several `N`; plot time per element against matrix size and relate the jumps to your cache sizes.
73. ★★ Find and fix every vulnerability: `void greet(void) { char name[16]; gets(name); printf(name); }`
74. ★★★ Write a parser for a length-prefixed binary message format and fuzz it with libFuzzer under ASan.

### Parts IV–VI

**Chapter 29: C23**

75. ★ Rewrite an older program of yours using `nullptr`, `constexpr`, `bool` without the header, `[[nodiscard]]` and digit separators.
76. ★★ Write a function that multiplies and adds sizes for an allocation using `<stdckdint.h>`, returning `false` on overflow.

**Chapter 32: Testing**

77. ★★ Write a table-driven test suite for your `replace_all` (exercise 26) covering: no match, match at the start, at the end, adjacent matches, empty replacement, replacement longer than the original.
78. ★★ Make a function that depends on `time(NULL)` testable by injecting a clock, and test a timeout without sleeping.
79. ★★ Measure the line and branch coverage of your hash-map tests with `gcov`; add tests until every branch is taken.
80. ★★★ Write a property-based test for exercise 30: for thousands of random offsets and lengths in one buffer, `my_memmove` must give the same result as `memmove`.

**Chapter 38: Algorithms**

81. ★★ **[S]** Find the k-th smallest element of an unsorted array in expected linear time (quickselect).
82. ★★ Merge two sorted linked lists into one sorted list without allocating.
83. ★★ Replace the O(V²) Dijkstra with a version that uses the binary heap.
84. ★★★ Implement an LRU cache, an AVL or red-black tree, or a trie with prefix search.

**Chapters 39–42: Allocators, text, lock-free, networking**

85. ★★ Extend the pool allocator so that it grows by allocating a new chunk when exhausted.
86. ★★ Write `utf8_strlen` (code points) and `utf8_valid` on top of `utf8_decode`.
87. ★★★ Turn the echo server into a chat server for several clients using `poll`.
88. ★★★ Write a multi-threaded stress test for the SPSC queue and run it under ThreadSanitizer.

### Solutions

**Exercise 13 — longest Collatz sequence**

```c
#include <stdio.h>

int main(void)
{
    unsigned best_start = 1, best_len = 1;

    for (unsigned start = 1; start < 10000; start++) {
        unsigned long long n = start;        /* intermediate values exceed the starting range */
        unsigned len = 1;
        while (n != 1) {
            n = (n % 2 == 0) ? n / 2 : 3 * n + 1;
            len++;
        }
        if (len > best_len) {
            best_len = len;
            best_start = start;
        }
    }
    printf("%u produces the longest sequence: %u terms\n", best_start, best_len);   /* 6171, 262 */
    return 0;
}
```

**Exercise 21 — rotate an array in place**

Reversing the first `k` elements, then the rest, then the whole array rotates it left by `k`.

```c
#include <assert.h>
#include <stdio.h>
#include <string.h>

static void reverse(int *a, size_t lo, size_t hi)        /* reverses a[lo .. hi-1] */
{
    for (; lo + 1 < hi; lo++) {
        hi--;
        int t = a[lo];
        a[lo] = a[hi];
        a[hi] = t;
    }
}

static void rotate_left(int *a, size_t n, size_t k)
{
    if (n == 0)
        return;
    k %= n;
    reverse(a, 0, k);
    reverse(a, k, n);
    reverse(a, 0, n);
}

int main(void)
{
    int a[] = {1, 2, 3, 4, 5, 6, 7};
    rotate_left(a, 7, 3);
    for (size_t i = 0; i < 7; i++)
        printf("%d ", a[i]);                             /* 4 5 6 7 1 2 3 */
    putchar('\n');

    /* property: rotating by k and then by n - k restores the original */
    int b[] = {9, 8, 7, 6, 5}, original[5];
    memcpy(original, b, sizeof b);
    for (size_t k = 0; k <= 5; k++) {
        rotate_left(b, 5, k);
        rotate_left(b, 5, 5 - k);
        assert(memcmp(b, original, sizeof b) == 0);
    }
    rotate_left(b, 0, 3);                                /* empty array: must not divide by zero */
    puts("rotation properties hold");
    return 0;
}
```

**Exercises 25 and 26 — palindromes and `replace_all`**

```c
#include <ctype.h>
#include <stdbool.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

static bool is_palindrome(const char *s)
{
    size_t i = 0, j = strlen(s);
    while (i < j) {
        if (!isalnum((unsigned char)s[i])) {
            i++;                                         /* skip punctuation from the left */
        } else if (!isalnum((unsigned char)s[j - 1])) {
            j--;                                         /* ... and from the right */
        } else {
            if (tolower((unsigned char)s[i]) != tolower((unsigned char)s[j - 1]))
                return false;
            i++;
            j--;
        }
    }
    return true;
}

/* Returns a new string with every occurrence of 'from' replaced by 'to'.
   Returns NULL if 'from' is empty or memory runs out. The caller frees the result. */
static char *replace_all(const char *s, const char *from, const char *to)
{
    size_t from_len = strlen(from), to_len = strlen(to);
    if (from_len == 0)
        return NULL;

    size_t count = 0;                                    /* pass 1: count matches to size the result */
    for (const char *p = s; (p = strstr(p, from)) != NULL; p += from_len)
        count++;

    size_t len = strlen(s) - count * from_len + count * to_len;
    char *out = malloc(len + 1);
    if (out == NULL)
        return NULL;

    char *w = out;                                       /* pass 2: copy pieces */
    const char *p = s, *hit;
    while ((hit = strstr(p, from)) != NULL) {
        size_t chunk = (size_t)(hit - p);
        memcpy(w, p, chunk);
        w += chunk;
        memcpy(w, to, to_len);
        w += to_len;
        p = hit + from_len;
    }
    strcpy(w, p);                                        /* the tail, including the terminator */
    return out;
}

int main(void)
{
    printf("%d %d %d\n", is_palindrome("A man, a plan, a canal: Panama"),
           is_palindrome("hello"), is_palindrome(""));   /* 1 0 1 */

    const char *tests[][3] = {
        {"the cat sat on the mat", "the", "a"},
        {"aaaa", "aa", "b"},                             /* adjacent matches */
        {"no match here", "xyz", "!"},
        {"trim--these--dashes", "--", ""},               /* empty replacement */
    };
    for (size_t i = 0; i < sizeof tests / sizeof tests[0]; i++) {
        char *r = replace_all(tests[i][0], tests[i][1], tests[i][2]);
        if (r == NULL)
            return 1;
        printf("[%s]\n", r);
        free(r);
    }
    return 0;
}
```

**Exercise 30 — `memmove`**

If the destination starts inside the source, copying forward would overwrite bytes before they are read; copy backward in that case.

```c
#include <assert.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

static void *my_memmove(void *dst, const void *src, size_t n)
{
    unsigned char       *d = dst;
    const unsigned char *s = src;

    /* Compare as integers: relational operators on pointers into different objects are undefined */
    if ((uintptr_t)d < (uintptr_t)s) {
        for (size_t i = 0; i < n; i++)                   /* forward */
            d[i] = s[i];
    } else if ((uintptr_t)d > (uintptr_t)s) {
        for (size_t i = n; i-- > 0; )                    /* backward */
            d[i] = s[i];
    }
    return dst;
}

int main(void)
{
    char text[] = "abcdefgh";
    my_memmove(text + 2, text, 5);                       /* overlapping, destination after source */
    printf("%s\n", text);                                /* ababcdeh */

    /* differential test against the library on random overlapping moves (exercise 80) */
    enum { SIZE = 64, ROUNDS = 5000 };
    srand(7);
    for (int round = 0; round < ROUNDS; round++) {
        unsigned char mine[SIZE], ref[SIZE];
        for (int i = 0; i < SIZE; i++)
            mine[i] = ref[i] = (unsigned char)rand();
        size_t from = (size_t)rand() % SIZE;
        size_t to   = (size_t)rand() % SIZE;
        size_t max  = SIZE - (from > to ? from : to);
        size_t len  = (size_t)rand() % (max + 1);

        my_memmove(mine + to, mine + from, len);
        memmove(ref + to, ref + from, len);
        assert(memcmp(mine, ref, SIZE) == 0);
    }
    puts("my_memmove matches memmove");
    return 0;
}
```

**Exercise 38 — balanced brackets**

```c
#include <stdbool.h>
#include <stdio.h>
#include <stdlib.h>

static bool balanced(const char *s)
{
    size_t cap = 16, len = 0;
    char *stack = malloc(cap);
    if (stack == NULL)
        return false;

    bool ok = true;
    for (; *s != '\0' && ok; s++) {
        char c = *s;
        if (c == '(' || c == '[' || c == '{') {
            if (len == cap) {                            /* grow the stack */
                char *bigger = realloc(stack, cap * 2);
                if (bigger == NULL) {
                    ok = false;
                    break;
                }
                stack = bigger;
                cap *= 2;
            }
            stack[len++] = c;
        } else if (c == ')' || c == ']' || c == '}') {
            char expected = (c == ')') ? '(' : (c == ']') ? '[' : '{';
            if (len == 0 || stack[--len] != expected)
                ok = false;                              /* closer without a matching opener */
        }
    }
    if (len != 0)
        ok = false;                                      /* openers left unclosed */
    free(stack);
    return ok;
}

int main(void)
{
    const char *tests[] = {"{[()]}", "a[i] = f(x) + (y * {2})", "(]", "((", ")(", ""};
    for (size_t i = 0; i < sizeof tests / sizeof tests[0]; i++)
        printf("%-26s %s\n", tests[i], balanced(tests[i]) ? "balanced" : "NOT balanced");
    return 0;
}
```

**Exercise 42 — hexdump**

```c
#include <ctype.h>
#include <stdio.h>

int main(int argc, char *argv[])
{
    FILE *f = (argc > 1) ? fopen(argv[1], "rb") : stdin;
    if (f == NULL) {
        perror(argv[1]);
        return 1;
    }

    unsigned char row[16];
    unsigned long offset = 0;
    size_t n;
    while ((n = fread(row, 1, sizeof row, f)) > 0) {
        printf("%08lx  ", offset);
        for (size_t i = 0; i < sizeof row; i++) {
            if (i < n)
                printf("%02x ", row[i]);
            else
                printf("   ");                           /* pad a short final row */
            if (i == 7)
                putchar(' ');
        }
        printf(" |");
        for (size_t i = 0; i < n; i++)
            putchar(isprint(row[i]) ? row[i] : '.');
        printf("|\n");
        offset += n;
    }

    if (f != stdin)
        fclose(f);
    return 0;
}
```

**Exercise 57 — cycle detection (Floyd's tortoise and hare)**

```c
#include <stdbool.h>
#include <stdio.h>

typedef struct Node {
    int          value;
    struct Node *next;
} Node;

static bool has_cycle(const Node *head)
{
    const Node *slow = head, *fast = head;
    while (fast != NULL && fast->next != NULL) {
        slow = slow->next;                               /* one step */
        fast = fast->next->next;                         /* two steps */
        if (slow == fast)
            return true;                                 /* the fast pointer lapped the slow one */
    }
    return false;                                        /* the fast pointer reached the end */
}

int main(void)
{
    Node nodes[5];
    for (int i = 0; i < 5; i++) {
        nodes[i].value = i;
        nodes[i].next = (i < 4) ? &nodes[i + 1] : NULL;
    }
    printf("straight list: %d\n", has_cycle(nodes));     /* 0 */

    nodes[4].next = &nodes[2];                           /* 4 points back to 2 */
    printf("with a loop:   %d\n", has_cycle(nodes));     /* 1 */
    printf("empty list:    %d\n", has_cycle(NULL));      /* 0 */
    return 0;
}
```

**Exercise 63 — bit reversal and parity**

```c
#include <stdint.h>
#include <stdio.h>

static uint32_t reverse_bits(uint32_t x)
{
    uint32_t r = 0;
    for (int i = 0; i < 32; i++) {
        r = (r << 1) | (x & 1u);                         /* move the lowest bit of x onto r */
        x >>= 1;
    }
    return r;
}

/* XOR-fold: after these steps bit 0 holds the XOR of all 32 bits */
static unsigned parity(uint32_t x)
{
    x ^= x >> 16;
    x ^= x >> 8;
    x ^= x >> 4;
    x ^= x >> 2;
    x ^= x >> 1;
    return x & 1u;
}

int main(void)
{
    printf("%08x %08x\n", (unsigned)reverse_bits(1u), (unsigned)reverse_bits(0x0000FFFFu));
    /* 80000000 ffff0000 */
    printf("%u %u %u\n", parity(7u), parity(3u), parity(0x80000001u));   /* 1 0 0 */
    return 0;
}
```

**Exercise 69 — parallel sum**

Each thread works on its own slice and writes only its own result, so no lock is needed.

```c
#include <stdio.h>
#include <threads.h>

enum { N = 1000000, THREADS = 4 };

typedef struct {
    const int *data;
    size_t     count;
    long long  sum;                                      /* written only by the owning thread */
} Slice;

static int data[N];

static int sum_slice(void *arg)
{
    Slice *s = arg;
    long long total = 0;                                 /* accumulate locally: avoids false sharing */
    for (size_t i = 0; i < s->count; i++)
        total += s->data[i];
    s->sum = total;
    return 0;
}

int main(void)
{
    long long expected = 0;
    for (int i = 0; i < N; i++) {
        data[i] = i % 100;
        expected += data[i];
    }

    thrd_t threads[THREADS];
    Slice  slices[THREADS];
    size_t chunk = N / THREADS;

    for (int t = 0; t < THREADS; t++) {
        slices[t].data  = data + (size_t)t * chunk;
        slices[t].count = (t == THREADS - 1) ? N - (size_t)t * chunk : chunk;   /* last takes the rest */
        slices[t].sum   = 0;
        if (thrd_create(&threads[t], sum_slice, &slices[t]) != thrd_success)
            return 1;
    }

    long long total = 0;
    for (int t = 0; t < THREADS; t++) {
        thrd_join(threads[t], NULL);                     /* join before reading the result */
        total += slices[t].sum;
    }
    printf("parallel %lld, serial %lld\n", total, expected);   /* 49500000 both */
    return 0;
}
```

**Exercise 81 — quickselect**

```c
#include <assert.h>
#include <stddef.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

/* Returns the k-th smallest element (k counts from 0). Rearranges the array. */
static int quickselect(int *a, ptrdiff_t n, ptrdiff_t k)
{
    ptrdiff_t lo = 0, hi = n - 1;
    while (lo < hi) {
        int pivot = a[lo + (hi - lo) / 2];
        ptrdiff_t i = lo, j = hi;
        while (i <= j) {                                 /* partition around the pivot */
            while (a[i] < pivot)
                i++;
            while (a[j] > pivot)
                j--;
            if (i <= j) {
                int t = a[i];
                a[i] = a[j];
                a[j] = t;
                i++;
                j--;
            }
        }
        if (k <= j)
            hi = j;                                      /* the answer is in the left part */
        else if (k >= i)
            lo = i;                                      /* ... or in the right part */
        else
            break;                                       /* k landed between them: a[k] is the pivot */
    }
    return a[k];
}

static int cmp_int(const void *x, const void *y)
{
    int a = *(const int *)x, b = *(const int *)y;
    return (a > b) - (a < b);
}

int main(void)
{
    int a[] = {7, 2, 9, 4, 1, 8, 3};
    printf("median: %d\n", quickselect(a, 7, 3));        /* 4 */

    enum { LEN = 101, ROUNDS = 300 };
    srand(3);
    for (int round = 0; round < ROUNDS; round++) {       /* check against a full sort */
        int work[LEN], sorted[LEN];
        for (int i = 0; i < LEN; i++)
            work[i] = sorted[i] = rand() % 40;
        qsort(sorted, LEN, sizeof sorted[0], cmp_int);
        ptrdiff_t k = rand() % LEN;
        assert(quickselect(work, LEN, k) == sorted[k]);
    }
    puts("quickselect agrees with sorting");
    return 0;
}
```

---

## Appendix B. Cheat Sheets

### Compile commands

```sh
# Development build
gcc -std=c23 -Wall -Wextra -Wpedantic -g -Og -fsanitize=address,undefined main.c -o app

# Release build
gcc -std=c23 -Wall -Wextra -O2 -DNDEBUG main.c -o app

# Several files, math library, threads
gcc -std=c23 -Wall -Wextra -O2 main.c util.c -o app -lm -pthread

# Inspect
gcc -E main.c          # preprocessed source
gcc -S -O2 main.c      # assembly
nm app; objdump -d app # symbols; disassembly
```

### Types and format specifiers

| Type | `printf` | `scanf` | Limits |
|---|---|---|---|
| `char` | `%c` | `" %c"` | `CHAR_MIN` … `CHAR_MAX` |
| `signed char` / `unsigned char` | `%hhd` / `%hhu` | `%hhd` / `%hhu` | `SCHAR_MIN/MAX`, `UCHAR_MAX` |
| `short` / `unsigned short` | `%hd` / `%hu` | `%hd` / `%hu` | `SHRT_MIN/MAX`, `USHRT_MAX` |
| `int` / `unsigned` | `%d` / `%u` | `%d` / `%u` | `INT_MIN/MAX`, `UINT_MAX` |
| `long` / `unsigned long` | `%ld` / `%lu` | `%ld` / `%lu` | `LONG_MIN/MAX`, `ULONG_MAX` |
| `long long` / `unsigned long long` | `%lld` / `%llu` | `%lld` / `%llu` | `LLONG_MIN/MAX`, `ULLONG_MAX` |
| `size_t` / `ptrdiff_t` | `%zu` / `%td` | `%zu` / `%td` | `SIZE_MAX`, `PTRDIFF_MIN/MAX` |
| `intmax_t` / `uintmax_t` | `%jd` / `%ju` | `%jd` / `%ju` | `INTMAX_MIN/MAX`, `UINTMAX_MAX` |
| `int32_t`, `uint64_t`… | `"%" PRId32`, `"%" PRIu64` | `"%" SCNd32`… | `INT32_MAX`, `UINT64_MAX` |
| `float` | `%f` `%e` `%g` | `%f` | `FLT_MIN/MAX`, `FLT_EPSILON` |
| `double` | `%f` `%e` `%g` `%a` | `%lf` | `DBL_MIN/MAX`, `DBL_EPSILON` |
| `long double` | `%Lf` | `%Lf` | `LDBL_MIN/MAX` |
| `char *` (string) | `%s` | `%31s` (with width) | |
| `void *` | `%p` | `%p` | |

### Escape sequences

| Escape | Meaning | Escape | Meaning |
|---|---|---|---|
| `\n` | newline | `\\` | backslash |
| `\t` | tab | `\'` | single quote |
| `\r` | carriage return | `\"` | double quote |
| `\0` | null character | `\a` | bell |
| `\xHH` | byte with hex value | `\ooo` | byte with octal value |
| `\uXXXX` | Unicode code point | `\UXXXXXXXX` | Unicode code point |

### Declarations

```c
int   x;                     /* int */
int  *p;                     /* pointer to int */
int   a[10];                 /* array of 10 int */
int  *ap[10];                /* array of 10 pointers to int */
int (*pa)[10];               /* pointer to array of 10 int */
int   f(void);               /* function returning int */
int  *fp(void);              /* function returning pointer to int */
int (*pf)(void);             /* pointer to function returning int */
int (*apf[4])(int);          /* array of 4 pointers to functions(int) returning int */
const int *pc;               /* pointer to const int */
int *const cp = &x;          /* const pointer to int */
```

### Idioms

```c
/* Number of elements in an array (not a pointer!) */
#define ARRAY_LEN(a) (sizeof(a) / sizeof((a)[0]))

/* Allocate n objects */
T *p = malloc(n * sizeof *p);
if (p == NULL) { /* handle */ }

/* Grow a buffer */
T *tmp = realloc(p, new_n * sizeof *p);
if (tmp == NULL) { /* p is still valid */ } else { p = tmp; }

/* Zero a struct */
struct S s = {0};            /* C23: struct S s = {}; */

/* Read lines */
char line[256];
while (fgets(line, sizeof line, fp) != NULL) {
    line[strcspn(line, "\n")] = '\0';
}

/* Read characters */
int c;
while ((c = fgetc(fp)) != EOF) { }

/* Bounded formatting */
snprintf(buf, sizeof buf, "%s/%s", dir, name);

/* Iterate backward with an unsigned index */
for (size_t i = n; i-- > 0; ) { }

/* Three-way comparison without overflow */
return (a > b) - (a < b);

/* Mark a parameter as intentionally unused */
(void)param;                 /* C23: [[maybe_unused]] or leave it unnamed */

/* Compile-time check */
static_assert(sizeof(struct Header) == 16, "wire format changed");

/* Single exit with cleanup */
    if (step1() != 0) goto fail;
    if (step2() != 0) goto fail;
    rc = 0;
fail:
    cleanup();
    return rc;
```

### Which standard header?

| I need… | Header |
|---|---|
| `printf`, `fopen`, `fgets`, `FILE` | `<stdio.h>` |
| `malloc`, `free`, `exit`, `qsort`, `strtol`, `rand` | `<stdlib.h>` |
| `strlen`, `strcmp`, `memcpy`, `memset` | `<string.h>` |
| `size_t`, `NULL`, `offsetof`, `ptrdiff_t` | `<stddef.h>` |
| `int32_t`, `uint8_t`, `SIZE_MAX` | `<stdint.h>` |
| `PRId64`, `PRIu32` | `<inttypes.h>` |
| `bool`, `true`, `false` (before C23) | `<stdbool.h>` |
| `INT_MAX`, `CHAR_BIT` | `<limits.h>` |
| `sqrt`, `pow`, `sin`, `fabs`, `NAN` | `<math.h>` (link `-lm`) |
| `isdigit`, `isspace`, `toupper` | `<ctype.h>` |
| `assert` | `<assert.h>` |
| `errno`, `ERANGE` | `<errno.h>` |
| `time`, `clock`, `strftime` | `<time.h>` |
| `va_list`, `va_start` | `<stdarg.h>` |
| `thrd_create`, `mtx_lock` | `<threads.h>` |
| `atomic_int`, `atomic_fetch_add` | `<stdatomic.h>` |

---

## Appendix C. Further Reading

### Books

| Title | Author | Good for |
|---|---|---|
| *The C Programming Language*, 2nd ed. ("K&R") | Kernighan & Ritchie | The classic; concise, but describes C89 |
| *C Programming: A Modern Approach*, 2nd ed. | K. N. King | The most thorough beginner-to-intermediate textbook (C99) |
| *Modern C* | Jens Gustedt | Up-to-date, rigorous, covers C23; free online |
| *Effective C*, 2nd ed. | Robert C. Seacord | Professional, security-minded C, updated for C23 |
| *Expert C Programming: Deep C Secrets* | Peter van der Linden | Declarations, linking, arrays vs. pointers — with humor |
| *C Interfaces and Implementations* | David R. Hanson | Designing reusable modules |
| *21st Century C* | Ben Klemens | Tooling and modern idioms |
| *Computer Systems: A Programmer's Perspective* | Bryant & O'Hallaron | What happens beneath your C code |
| *The Linux Programming Interface* | Michael Kerrisk | Definitive guide to POSIX/Linux system programming |
| *Test-Driven Development for Embedded C* | James W. Grenning | TDD, test doubles and Unity/CppUTest in C |
| *Beej's Guide to Network Programming* | Brian "Beej" Hall | Sockets in C, step by step; free online |
| *Linkers and Loaders* | John R. Levine | Object files, symbol resolution, dynamic linking |
| *The Art of Multiprocessor Programming* | Herlihy & Shavit | Lock-free algorithms and their correctness |
| *Algorithms in C* | Robert Sedgewick | Classic algorithms and data structures, implemented in C |

### References and standards

- **cppreference.com** (C section) — the best free language and library reference.
- **ISO C working drafts** — freely available drafts close to each standard: N1570 (C11), N2310 (C17), N3220 (C23).
- **SEI CERT C Coding Standard** — rules for secure C, with examples.
- **MISRA C** — guidelines for safety-critical systems.
- **comp.lang.c FAQ** (c-faq.com) — answers to the eternal questions.
- **Compiler Explorer** (godbolt.org) — see what your code compiles to.
- Man pages: `man 3 printf`, `man 2 open`, `man 7 signal`.

### Where to go next

1. Solve small problems until the syntax is automatic (string utilities, a calculator, a word counter).
2. Build something with dynamic memory and files: a text-based database, a JSON parser, a tiny shell.
3. Read good C: SQLite, Redis, Lua, musl libc, the Git source.
4. Learn your tools deeply: debugger, sanitizers, profiler, build system.
5. Write tests for everything above — and run them under sanitizers.

---

*C rewards discipline. The language is small, the pitfalls are well mapped, and the tools for avoiding them have never been better. Compile with warnings, test under sanitizers, keep ownership and sizes explicit — and enjoy working this close to the machine.*

