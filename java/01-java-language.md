# The Java Language: Modern Java from Types to Streams

Java is a statically typed, class-based language that compiles to bytecode and runs on the Java Virtual Machine (JVM). Since Java 9 the platform ships a new feature release every six months and a Long-Term Support (LTS) release every two years, so the language you write today (records, sealed types, pattern matching, text blocks, `var`, streams) looks very different from the Java 8 code that still fills many codebases.
This guide is a working reference for the language and its core libraries: types, object-oriented design, records, enums, sealed types, pattern matching, strings, generics, collections, lambdas, streams, `Optional`, exceptions, file I/O with NIO.2 and `java.time`. It ends with a table of what changed from Java 8 to Java 25 so you can read old and new code side by side.

Versions are a snapshot as of December 2026: the baseline is **Java 25 LTS** (September 2025). Features that are still *preview* in Java 25, or that arrived in later non-LTS releases, are marked as such. Threads, virtual threads and the JVM itself are covered in [Concurrency and the JVM](02-concurrency-and-jvm.md); building and dependency management in [Build tools](03-build-tools-maven-gradle.md); testing and common libraries (Jackson, Lombok, MapStruct) in [Testing, logging and libraries](04-testing-logging-libraries.md).

## Table of Contents

1. [Java releases, the JDK and running code](#1-java-releases-the-jdk-and-running-code)
2. [Types: primitives, wrappers and numbers](#2-types-primitives-wrappers-and-numbers)
3. [Local variable type inference with var](#3-local-variable-type-inference-with-var)
4. [Strings and text blocks](#4-strings-and-text-blocks)
5. [Classes and objects](#5-classes-and-objects)
6. [Inheritance, abstract classes and interfaces](#6-inheritance-abstract-classes-and-interfaces)
7. [Records](#7-records)
8. [Enums](#8-enums)
9. [Sealed types](#9-sealed-types)
10. [Pattern matching: instanceof, switch and record patterns](#10-pattern-matching-instanceof-switch-and-record-patterns)
11. [Generics and wildcards](#11-generics-and-wildcards)
12. [Collections](#12-collections)
13. [Lambdas, functional interfaces and method references](#13-lambdas-functional-interfaces-and-method-references)
14. [Streams and collectors](#14-streams-and-collectors)
15. [Optional](#15-optional)
16. [Exceptions and try-with-resources](#16-exceptions-and-try-with-resources)
17. [I/O and NIO.2: Path and Files](#17-io-and-nio2-path-and-files)
18. [Dates and times with java.time](#18-dates-and-times-with-javatime)
19. [Packages, modules and source-file programs](#19-packages-modules-and-source-file-programs)
20. [What changed from Java 8 to 25](#20-what-changed-from-java-8-to-25)
21. [Legacy you will still see](#21-legacy-you-will-still-see)
22. [Best practices](#22-best-practices)
23. [Common pitfalls](#23-common-pitfalls)
24. [Cheat sheet](#24-cheat-sheet)
25. [Official references](#25-official-references)

---

## 1. Java releases, the JDK and running code

### Release model

| Term | Meaning |
|---|---|
| Feature release | A new Java version every March and September (Java 22, 23, 24, 25, 26 ...) |
| LTS (Long-Term Support) | One release every two years since 17 (every fourth feature release: 17, 21, **25**; earlier LTS: 8, 11) gets years of updates from vendors; production systems usually stay on an LTS |
| Preview feature | Fully specified but not final; must be enabled with `--enable-preview` at compile *and* run time, may change or be removed |
| Incubator module | An API in a `jdk.incubator.*` module (e.g. the Vector API); experimental, opt-in with `--add-modules` |
| JEP | JDK Enhancement Proposal; every feature has a number (e.g. JEP 444 = virtual threads) on openjdk.org |

Practical rule: target the latest LTS (Java 25) for new projects, keep libraries compatible with the LTS your users run (often 17 or 21), and do not ship preview features to production.

### JDK, JRE and distributions

- The **JDK** contains the compiler (`javac`), the launcher (`java`), and tools (`jshell`, `jar`, `jlink`, `jcmd`, `jfr`, `javadoc` ...). There is no separate JRE download any more; you build a trimmed runtime with `jlink` if you need one.
- **OpenJDK** is the source. Builds are distributed by several vendors (Eclipse Temurin, Oracle JDK / Oracle OpenJDK, Amazon Corretto, Azul Zulu, Microsoft Build of OpenJDK, Red Hat, BellSoft Liberica). They are functionally equivalent; pick one with the support terms you need.
- Manage multiple JDKs with your OS package manager, SDKMAN! (`sdk install java 25-tem`) or your build tool's toolchains feature ([Build tools](03-build-tools-maven-gradle.md)).

### Compiling and running

```bash
# Classic: compile, then run
javac -d out src/com/example/Hello.java
java -cp out com.example.Hello

# Since Java 11: run a single source file directly (compiled in memory)
java Hello.java

# Since Java 22: the launcher also compiles other source files it references in the same tree
java src/com/example/Main.java

# Choose the language level and API you compile against (prefer --release over -source/-target)
javac --release 21 -d out $(find src -name '*.java')

# Interactive REPL
jshell
```

`--release N` checks that you only use language features *and* APIs that exist in Java N; `-source`/`-target` only check the language and happily let you call methods that do not exist on the older runtime.

### The smallest program

Since Java 25 (JEP 512, final) a source file can contain just a `main` method. The implicit class automatically imports the whole `java.base` module, and the new `java.lang.IO` class gives simple console I/O:

```java
// Hello.java - run with: java Hello.java
void main() {
    String name = IO.readln("Your name: ");
    IO.println("Hello, " + name);
}
```

The traditional form is still what you use in real applications:

```java
package com.example;

public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello, " + (args.length > 0 ? args[0] : "world"));
    }
}
```

Instance `main` methods (non-static, no `String[]` parameter) are also allowed in ordinary classes since Java 25; the launcher instantiates the class with its no-argument constructor.

---

## 2. Types: primitives, wrappers and numbers

### Primitive types

| Type | Size | Range / notes | Default (fields) | Wrapper |
|---|---|---|---|---|
| `byte` | 8 bit | -128 to 127 | `0` | `Byte` |
| `short` | 16 bit | -32,768 to 32,767 | `0` | `Short` |
| `int` | 32 bit | about +/- 2.1 billion | `0` | `Integer` |
| `long` | 64 bit | about +/- 9.2 * 10^18; literal suffix `L` | `0L` | `Long` |
| `float` | 32 bit | IEEE 754, ~7 decimal digits; suffix `f` | `0.0f` | `Float` |
| `double` | 64 bit | IEEE 754, ~15-16 decimal digits | `0.0` | `Double` |
| `char` | 16 bit | one UTF-16 code unit (not a full Unicode code point) | `'\u0000'` | `Character` |
| `boolean` | JVM-defined | `true` / `false` | `false` | `Boolean` |

Everything else is a **reference type** (classes, interfaces, arrays, records, enums), whose default field value is `null`. Local variables have no default: the compiler rejects reading one before assignment.

```java
int million = 1_000_000;          // underscores for readability
long big = 9_000_000_000L;
int hex = 0xFF, bin = 0b1010, oct = 017;
double sci = 1.5e-3;
char c = 'A';
float f = 1.5f;                   // without f it is a double literal and will not compile
```

### Arithmetic you need to know

```java
int a = 7 / 2;                    // 3: integer division truncates toward zero
int r = -7 % 3;                   // -1: remainder takes the sign of the dividend
int m = Math.floorMod(-7, 3);     // 2: mathematical modulo
double d = 7 / 2;                 // 3.0: division happened in int, then widened
double e = 7 / 2.0;               // 3.5

int overflow = Integer.MAX_VALUE + 1;          // silently wraps to Integer.MIN_VALUE
int safe = Math.addExact(Integer.MAX_VALUE, 1); // throws ArithmeticException
int clamped = Math.clamp(150, 0, 100);          // 100 (Java 21)

System.out.println(0.1 + 0.2);    // 0.30000000000000004: binary floating point
System.out.println(1.0 / 0);      // Infinity (no exception for floating point)
System.out.println(Double.isNaN(0.0 / 0));  // true
```

Widening conversions (`int` to `long`, `long` to `double`) are implicit; narrowing (`long` to `int`, `double` to `int`) needs a cast and may lose data. Note that `long` to `double` can lose precision silently above 2^53.

### Wrappers, autoboxing and caching

Generics and collections only hold references, so primitives are **boxed** into wrapper objects automatically:

```java
List<Integer> numbers = new ArrayList<>();
numbers.add(42);                  // autoboxing: Integer.valueOf(42)
int first = numbers.get(0);       // unboxing: intValue()

Integer x = null;
int y = x;                        // NullPointerException on unboxing

Integer i1 = 127, i2 = 127;
Integer i3 = 128, i4 = 128;
System.out.println(i1 == i2);     // true  - values -128..127 are cached
System.out.println(i3 == i4);     // false - different objects; compare with equals()
System.out.println(i3.equals(i4));// true
```

Rules: compare wrappers with `equals()` (or unbox first), avoid wrappers in hot loops, and use primitive specializations (`IntStream`, `int[]`) when performance matters. The wrapper constructors (`new Integer(5)`) are deprecated for removal; use `Integer.valueOf` or autoboxing.

Parsing and formatting:

```java
int n = Integer.parseInt("42");             // NumberFormatException on bad input
long l = Long.parseLong("ff", 16);          // 255
String s = Integer.toString(42);            // or String.valueOf(42)
String bits = Integer.toBinaryString(10);   // "1010"
int cmp = Integer.compare(a, b);            // never subtract to compare (overflow)
```

### Money and exact decimals: BigDecimal

Never use `double` for money. `BigDecimal` stores an unscaled integer plus a scale and does exact decimal arithmetic:

```java
import java.math.BigDecimal;
import java.math.RoundingMode;

BigDecimal price = new BigDecimal("19.99");          // always construct from String
BigDecimal wrong = new BigDecimal(19.99);            // 19.989999999999998436805981327779591083526611328125
BigDecimal qty = BigDecimal.valueOf(3);              // valueOf(double) is fine too: uses Double.toString

BigDecimal total = price.multiply(qty);              // 59.97
BigDecimal perPerson = total.divide(BigDecimal.valueOf(7), 2, RoundingMode.HALF_EVEN);
// total.divide(BigDecimal.valueOf(7)) without a scale throws ArithmeticException (non-terminating)

new BigDecimal("2.0").equals(new BigDecimal("2.00"));       // false: scale differs
new BigDecimal("2.0").compareTo(new BigDecimal("2.00")) == 0; // true: use compareTo for value equality
```

`BigInteger` is the arbitrary-precision integer counterpart (`BigInteger.ONE.shiftLeft(200)`).

### Arrays

Arrays are fixed-size, covariant reference objects with a `length` field:

```java
int[] scores = new int[5];                  // zero-filled
String[] names = {"Ada", "Linus", "Grace"};
int[][] grid = new int[3][4];

Arrays.sort(names);
int idx = Arrays.binarySearch(names, "Grace");
int[] copy = Arrays.copyOf(scores, 10);
String text = Arrays.toString(names);       // "[Ada, Grace, Linus]" (array.toString() prints a hash)
boolean same = Arrays.equals(scores, copy); // arrays do not override equals()
List<String> view = Arrays.asList(names);   // fixed-size view backed by the array
```

Prefer collections over arrays in APIs; arrays remain useful for primitives and performance-critical code.

---

## 3. Local variable type inference with var

`var` (Java 10) lets the compiler infer the static type of a local variable from its initializer. The variable is still statically typed; `var` is not dynamic typing.

```java
var orders = new ArrayList<Order>();          // ArrayList<Order>
var byCustomer = new HashMap<String, List<Order>>();
var path = Path.of("data", "orders.csv");

for (var entry : byCustomer.entrySet()) {     // Map.Entry<String, List<Order>>
    System.out.println(entry.getKey());
}

try (var reader = Files.newBufferedReader(path)) {  // BufferedReader
    // ...
}

// Lambda parameters (Java 11), useful to attach annotations
BiFunction<Integer, Integer, Integer> add = (@NonNull var x, @NonNull var y) -> x + y;
```

Where `var` is **not** allowed: fields, method parameters, return types, without an initializer, with `null` alone, with array initializers (`var a = {1, 2}`), or with a lambda alone (`var f = () -> 1` has no target type).

### When to use it

| Use `var` when | Avoid `var` when |
|---|---|
| The type is obvious from the right side (`new`, factory method with a telling name) | The type is not visible and matters to the reader (`var result = service.process(x)`) |
| The type name is long and noisy (nested generics) | You rely on a specific interface type: `var list = new ArrayList<>()` infers `ArrayList<Object>` |
| Loop variables and try-with-resources | Numeric literals where the type matters (`var x = 1` is `int`, not `long`) |

`var` is a reserved type name, not a keyword: you can still have a variable or method called `var`, but not a class.

---

## 4. Strings and text blocks

`String` is immutable and final. Every "modifying" method returns a new string, which makes strings safe to share between threads and to use as map keys.

### Equality and comparison

```java
String a = "order";
String b = new String("order");
a == b;                          // false: different objects (== compares references)
a.equals(b);                     // true
a.equalsIgnoreCase("ORDER");     // true
"apple".compareTo("banana") < 0; // lexicographic (UTF-16 code unit) order
Objects.equals(a, null);         // null-safe equals
```

For human-facing sorting in a specific language, use `java.text.Collator`, not `compareTo`.

### The methods you use daily

```java
String s = "  Hello, World  ";

s.length();                      // 16
s.isEmpty();                     // false (length == 0)
s.isBlank();                     // false (only whitespace?)  Java 11
s.strip();                       // "Hello, World" - Unicode-aware; prefer over trim()
s.stripLeading(); s.stripTrailing();
s.toUpperCase(Locale.ROOT);      // pass a Locale for case conversion of identifiers
s.contains("World");             // true
s.startsWith("  He"); s.endsWith("  ");
s.indexOf(','); s.lastIndexOf('o');
s.substring(2, 7);               // "Hello" (begin inclusive, end exclusive)
s.replace("World", "Java");      // literal replacement, all occurrences
s.replaceAll("\\s+", " ");       // regex replacement
s.charAt(2);                     // 'H'
"a,b,,c".split(",");             // ["a", "b", "", "c"] - regex; trailing empty strings dropped
"ab".repeat(3);                  // "ababab"  Java 11
"line1\nline2".lines().count();  // 2  Java 11 (Stream<String>)
String.join(", ", List.of("a", "b", "c"));   // "a, b, c"
"%s has %d items".formatted("cart", 3);      // Java 15, same as String.format
String.valueOf(42);              // "42"; String.valueOf(null object) gives "null"
"text".chars();                  // IntStream of UTF-16 code units
"text".codePoints();             // IntStream of Unicode code points (handles emoji correctly)
```

### Building strings

The `+` operator is fine for a few concatenations (the compiler turns it into efficient code via `invokedynamic` since Java 9). In loops, use `StringBuilder`:

```java
var sb = new StringBuilder();
for (Order o : orders) {
    sb.append(o.id()).append(';').append(o.total()).append('\n');
}
String csv = sb.toString();

// Or let a collector do it
String ids = orders.stream().map(Order::id).collect(Collectors.joining(", ", "[", "]"));
```

`StringBuffer` is the old synchronized version; you do not need it.

### Text blocks (Java 15)

Text blocks are multi-line string literals delimited by `"""`. The opening delimiter must be followed by a line break. Incidental indentation (the common leading whitespace, measured including the closing delimiter's position) is removed.

```java
String json = """
        {
          "id": "%s",
          "status": "NEW"
        }
        """.formatted(orderId);

String sql = """
        SELECT o.id, o.total
        FROM orders o
        WHERE o.customer_id = ?
          AND o.status = 'PAID'
        ORDER BY o.created_at DESC
        """;

String oneLongLine = """
        This is a single line \
        split in source for readability.""";   // \ suppresses the line break

String keepTrailing = """
        trailing space here:\s
        """;                                    // \s is a single space that is not stripped
```

Rules worth remembering:

- The closing `"""` on its own line adds a final `\n`; putting it right after the text does not.
- Moving the closing delimiter left of the content *increases* the kept indentation.
- Escapes like `\n` and `\"` still work, but you rarely need them; `"""` inside the block must be written `\"""`.
- Text blocks are plain `String`s: there is no interpolation. Use `formatted(...)`. (String templates were previewed in Java 21-22 and then withdrawn; they are not in Java 25.)

### Formatting

```java
String.format("%-10s|%8.2f|%05d", "Widget", 3.14159, 42);   // "Widget    |    3.14|00042"
String.format(Locale.ROOT, "%,d", 1234567);                 // "1,234,567"
NumberFormat.getCurrencyInstance(Locale.ITALY).format(19.99); // "19,99 €"
NumberFormat.getCompactNumberInstance(Locale.US, NumberFormat.Style.SHORT).format(1_200_000); // "1M"
```

### Regular expressions

```java
import java.util.regex.Pattern;

private static final Pattern ORDER_ID = Pattern.compile("ORD-(\\d{4})-(?<seq>\\d+)");

var m = ORDER_ID.matcher("ref ORD-2026-0042 shipped");
if (m.find()) {
    String year = m.group(1);          // "2026"
    String seq = m.group("seq");       // "0042"
}
boolean valid = ORDER_ID.matcher(input).matches();   // whole string must match
List<String> all = ORDER_ID.matcher(text).results().map(r -> r.group()).toList();  // Java 9
```

Compile patterns once into a `static final` field; `String.matches`, `split` and `replaceAll` recompile on every call (except for some single-character fast paths in `split`).

### Charsets

Since Java 18 (JEP 400) the default charset is **UTF-8** on all platforms, for `Files`, `FileReader`, `PrintStream` and friends. Still, pass `StandardCharsets.UTF_8` explicitly when converting bytes, both to document intent and to stay correct on older runtimes:

```java
byte[] bytes = text.getBytes(StandardCharsets.UTF_8);
String back = new String(bytes, StandardCharsets.UTF_8);
```

---

## 5. Classes and objects

### Anatomy of a class

```java
package com.example.inventory;

import java.util.Objects;

public class Product {                                   // public: visible everywhere

    private static int created;                          // one per class
    public static final String DEFAULT_CURRENCY = "EUR"; // constant

    private final String sku;                            // final: assigned once, in the constructor
    private String name;
    private long priceCents;

    public Product(String sku, String name, long priceCents) {
        this.sku = Objects.requireNonNull(sku, "sku");
        this.name = name;
        setPriceCents(priceCents);                       // reuse validation
        created++;
    }

    public Product(String sku, String name) {            // overloaded constructor
        this(sku, name, 0);                              // delegate to the main constructor
    }

    public String sku() { return sku; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    public void setPriceCents(long priceCents) {
        if (priceCents < 0) throw new IllegalArgumentException("negative price: " + priceCents);
        this.priceCents = priceCents;
    }

    public static int createdCount() { return created; }

    @Override
    public boolean equals(Object o) {
        return o instanceof Product p && sku.equals(p.sku);   // identity = SKU
    }

    @Override
    public int hashCode() { return sku.hashCode(); }

    @Override
    public String toString() { return "Product[" + sku + ", " + name + "]"; }
}
```

### Access modifiers

| Modifier | Same class | Same package | Subclass (other package) | Everywhere |
|---|---|---|---|---|
| `private` | yes | no | no | no |
| (none, "package-private") | yes | yes | no | no |
| `protected` | yes | yes | yes | no |
| `public` | yes | yes | yes | yes |

With modules (section 19), `public` only means "public to modules that read this module *and* to which the package is exported".

Default to the narrowest access that works: `private` fields, package-private helpers, `public` only for the API you intend to support.

### static, final and initialization order

- `static` members belong to the class, not to instances. Static methods cannot use `this`.
- `final` on a variable: assigned exactly once. On a method: cannot be overridden. On a class: cannot be extended (`String`, records, enums are implicitly final).
- Initialization order for `new Product(...)`: static initializers (once, when the class is first initialized), then superclass constructor, then instance field initializers and instance initializer blocks in source order, then the rest of the constructor body.

```java
public class Config {
    private static final Map<String, String> DEFAULTS;
    static {                                    // static initializer: runs once per class
        DEFAULTS = Map.of("timeout", "30s");
    }
}
```

### Flexible constructor bodies (Java 25)

Before Java 25 the call to `super(...)` or `this(...)` had to be the very first statement. JEP 513 (final in Java 25) allows statements *before* it, as long as they do not use the object under construction (no reading of fields, no calling instance methods). Typical use: validate or compute arguments before delegating.

```java
public class PositiveAmount extends Amount {
    public PositiveAmount(long cents) {
        if (cents <= 0) throw new IllegalArgumentException("must be positive");  // allowed since 25
        super(cents);
    }
}
```

On older versions the workaround was a static helper: `super(requirePositive(cents))`.

### equals, hashCode and toString

Every class inherits these from `Object`. The default `equals` is identity (`==`) and the default `hashCode` is identity-based. Override them when instances represent *values*:

- `equals` must be reflexive, symmetric, transitive, consistent, and `x.equals(null)` must be `false`.
- If `a.equals(b)` then `a.hashCode() == b.hashCode()`. Breaking this makes `HashMap`/`HashSet` lose your objects.
- Use the same fields in both; avoid mutable fields in objects used as hash keys.
- `Objects.hash(a, b, c)` and `Objects.equals(x, y)` help; IDEs generate both. For pure data classes, use a **record** (section 7) and get all three for free.

### Nested classes

| Kind | Declared | Has access to outer instance | Typical use |
|---|---|---|---|
| Static nested class | `static class Builder` inside a class | No | Builders, helper types tightly bound to the outer class |
| Inner class | `class Node` (non-static) inside a class | Yes (holds an implicit reference to `Outer.this`) | Iterators over the outer object's state |
| Local class | Inside a method body | Captures effectively final locals | Rare; one-off helpers |
| Anonymous class | `new Interface() { ... }` expression | Captures effectively final locals | Implementing a multi-method interface inline; mostly replaced by lambdas |

Prefer **static** nested classes: inner classes keep the outer instance alive and are a classic source of memory leaks. Records, enums and interfaces declared inside a class are implicitly static.

### Immutability

Immutable objects are simpler to reason about, thread-safe without locks, and safe as map keys. To make a class immutable:

1. Make all fields `private final`.
2. Do not provide setters; return new instances for "changes" (`withName(...)`).
3. Make the class `final` (or use a record) so subclasses cannot add mutable state.
4. Defensively copy mutable inputs and outputs (`List.copyOf(items)`).

```java
public final class Money {
    private final long cents;
    private final String currency;

    public Money(long cents, String currency) {
        this.cents = cents;
        this.currency = Objects.requireNonNull(currency);
    }

    public Money plus(Money other) {
        if (!currency.equals(other.currency)) throw new IllegalArgumentException("currency mismatch");
        return new Money(cents + other.cents, currency);   // new object, this one unchanged
    }
    // equals/hashCode/toString omitted: in practice this would be a record
}
```

### Builders

When a constructor would take many optional parameters, a builder keeps call sites readable:

```java
public final class HttpSettings {
    private final Duration timeout;
    private final int retries;
    private final boolean followRedirects;

    private HttpSettings(Builder b) {
        this.timeout = b.timeout;
        this.retries = b.retries;
        this.followRedirects = b.followRedirects;
    }

    public static Builder builder() { return new Builder(); }

    public static final class Builder {
        private Duration timeout = Duration.ofSeconds(10);
        private int retries = 3;
        private boolean followRedirects = true;

        public Builder timeout(Duration t) { this.timeout = t; return this; }
        public Builder retries(int r) { this.retries = r; return this; }
        public Builder followRedirects(boolean f) { this.followRedirects = f; return this; }
        public HttpSettings build() { return new HttpSettings(this); }
    }
}

var settings = HttpSettings.builder().timeout(Duration.ofSeconds(2)).retries(0).build();
```

Lombok's `@Builder` generates this; see [Testing, logging and libraries](04-testing-logging-libraries.md) for when Lombok is still worth it.

---

## 6. Inheritance, abstract classes and interfaces

### Inheritance and overriding

A class `extends` exactly one superclass (implicitly `Object`). Subclasses inherit non-private members and can override instance methods.

```java
public abstract class Shape {
    private final String label;

    protected Shape(String label) { this.label = label; }

    public abstract double area();                 // subclasses must implement

    public String describe() {                     // template method using the abstract one
        return "%s with area %.2f".formatted(label, area());
    }
}

public class Circle extends Shape {
    private final double radius;

    public Circle(double radius) {
        super("circle");                           // call the superclass constructor
        this.radius = radius;
    }

    @Override                                      // always annotate: the compiler checks the signature
    public double area() { return Math.PI * radius * radius; }
}
```

Overriding rules: same name and parameter types; return type may be a subtype (covariant return); access cannot be narrower; cannot throw broader checked exceptions. `static` methods are *hidden*, not overridden. Calling an overridable method from a constructor is dangerous: it runs before the subclass's fields are initialized.

### Interfaces

An interface defines a contract. A class can implement many interfaces. Since Java 8 interfaces can contain `default` and `static` methods, and since Java 9 `private` methods for sharing code between defaults.

```java
public interface PriceRule {
    long apply(long cents);                              // abstract

    default PriceRule andThen(PriceRule next) {          // default: inherited implementation
        return cents -> next.apply(apply(cents));
    }

    static PriceRule percentOff(int pct) {               // static factory
        return cents -> cents - cents * pct / 100;
    }

    private static void check(int pct) { /* shared helper for defaults/statics */ }
}

PriceRule blackFriday = PriceRule.percentOff(20).andThen(c -> c - 500);
```

Interfaces cannot hold instance state: fields are implicitly `public static final` constants.

If a class inherits the same default method from two interfaces, it must override it and can pick one with `InterfaceName.super.method()`.

### Abstract class or interface?

| Question | Interface | Abstract class |
|---|---|---|
| Need multiple inheritance of type? | Yes, a class can implement many | No, single superclass |
| Need instance fields / constructor logic? | No | Yes |
| Evolving an API by adding methods | `default` methods | Concrete methods |
| Represents a capability ("can be compared", "is a rule") | Yes | Rarely |
| Shares a partial implementation among closely related classes | Possible via defaults, but limited | Natural fit |
| Restrict implementations to a known set | `sealed interface` (section 9) | `sealed abstract class` |

Default answer: an interface. Add an abstract base class only when implementations really share state or protected helpers.

### Composition over inheritance

Inheritance couples the subclass to the superclass's implementation details (the "fragile base class" problem). If you only want to reuse behavior, hold a reference and delegate:

```java
// Fragile: overriding add/addAll of HashSet depends on how HashSet calls them internally
public class CountingSet<E> extends HashSet<E> { /* ... */ }

// Robust: wrap and delegate
public final class CountingSet<E> {
    private final Set<E> delegate = new HashSet<>();
    private int attempts;

    public boolean add(E e) { attempts++; return delegate.add(e); }
    public int attempts() { return attempts; }
}
```

Use inheritance for genuine "is-a" relationships designed for extension (and document how to extend), otherwise make classes `final`.

### Polymorphism and dynamic dispatch

The method that runs is chosen by the *runtime* class of the object, the overload chosen by the *compile-time* types of the arguments:

```java
Shape s = new Circle(2);
s.area();            // Circle.area(): dynamic dispatch

void print(Object o) { IO.println("object"); }
void print(String s) { IO.println("string"); }
Object o = "hi";
print(o);            // "object": overloads are resolved at compile time
```

---

## 7. Records

A **record** (Java 16) is a transparent, shallowly immutable carrier for data. From the header the compiler generates: `private final` fields, a canonical constructor, accessor methods named after the components (`id()`, not `getId()`), and `equals`, `hashCode` and `toString` based on all components.

```java
public record OrderItem(String sku, int quantity, BigDecimal unitPrice) {}

var item = new OrderItem("SKU-1", 2, new BigDecimal("9.99"));
item.sku();                     // "SKU-1"
item.equals(new OrderItem("SKU-1", 2, new BigDecimal("9.99")));   // true
item.toString();                // OrderItem[sku=SKU-1, quantity=2, unitPrice=9.99]
```

### Validation with a compact constructor

The compact canonical constructor has no parameter list; it runs before the fields are assigned, so you can validate and normalize the parameters:

```java
public record OrderItem(String sku, int quantity, BigDecimal unitPrice) {
    public OrderItem {
        Objects.requireNonNull(sku, "sku");
        if (quantity <= 0) throw new IllegalArgumentException("quantity must be positive");
        unitPrice = unitPrice.setScale(2, RoundingMode.HALF_EVEN);   // reassign the parameter
    }

    public BigDecimal lineTotal() {                                  // ordinary methods are fine
        return unitPrice.multiply(BigDecimal.valueOf(quantity));
    }

    public OrderItem withQuantity(int q) {                           // "wither" for changes
        return new OrderItem(sku, q, unitPrice);
    }

    public static OrderItem of(String sku, String price) {           // static factories too
        return new OrderItem(sku, 1, new BigDecimal(price));
    }
}
```

### Defensive copies for collection components

Records are only *shallowly* immutable. A `List` component can still be mutated by whoever holds the original list. Copy in the constructor:

```java
public record Order(UUID id, String customerId, List<OrderItem> items, Instant createdAt) {
    public Order {
        items = List.copyOf(items);   // unmodifiable copy; also rejects null elements
    }
}
```

Arrays as components are a trap: `equals` compares array references, not contents. Use a `List` instead.

### What records can and cannot do

| Can | Cannot |
|---|---|
| Implement interfaces | Extend a class (they implicitly extend `java.lang.Record`) |
| Declare static fields, static and instance methods | Declare instance fields outside the header |
| Declare nested types, including nested records | Be extended (implicitly `final`) |
| Have extra constructors that delegate to the canonical one | Make component fields non-final |
| Override accessors, `equals`, `hashCode`, `toString` (keep the contract) | Use `abstract` |
| Be generic: `record Pair<A, B>(A first, B second) {}` | |
| Be declared locally inside a method | |

### Where records shine

- DTOs and API request/response bodies (Jackson supports records natively; see [Testing, logging and libraries](04-testing-logging-libraries.md)).
- Value objects: `Money`, `EmailAddress`, `OrderId`.
- Compound map keys: `Map<CustomerMonth, BigDecimal>` with `record CustomerMonth(String customerId, YearMonth month) {}`.
- Multiple return values from a method; local records inside a stream pipeline.
- Algebraic data types together with sealed interfaces and pattern matching (sections 9 and 10).

Records are **not** a good fit for JPA entities (entities need mutability, a no-arg constructor and proxying); see [Spring Data and messaging](07-spring-data-and-messaging.md).

---

## 8. Enums

An enum is a class with a fixed set of instances. Enums are type-safe, can be used in `switch`, and can carry fields, constructors and methods.

```java
public enum OrderStatus {
    NEW, PAID, SHIPPED, CANCELLED;

    public boolean isFinal() {
        return this == SHIPPED || this == CANCELLED;
    }
}

OrderStatus s = OrderStatus.valueOf("PAID");     // IllegalArgumentException for unknown names
OrderStatus[] all = OrderStatus.values();         // new array each call
s.name();                                         // "PAID"
s.ordinal();                                      // 1 - do not persist ordinals
```

### Fields, constructors and per-constant behavior

```java
public enum Currency {
    EUR("€", 2), USD("$", 2), JPY("¥", 0);

    private final String symbol;
    private final int fractionDigits;

    Currency(String symbol, int fractionDigits) {   // constructor is implicitly private
        this.symbol = symbol;
        this.fractionDigits = fractionDigits;
    }

    public String symbol() { return symbol; }
    public int fractionDigits() { return fractionDigits; }
}

public enum Operation {
    PLUS  { public int apply(int a, int b) { return a + b; } },
    TIMES { public int apply(int a, int b) { return a * b; } };

    public abstract int apply(int a, int b);        // each constant provides its own body
}
```

### State machines with enums

```java
public enum OrderStatus {
    NEW, PAID, SHIPPED, CANCELLED;

    public boolean canTransitionTo(OrderStatus next) {
        return switch (this) {
            case NEW -> next == PAID || next == CANCELLED;
            case PAID -> next == SHIPPED || next == CANCELLED;
            case SHIPPED, CANCELLED -> false;
        };   // exhaustive: adding a constant breaks compilation here, which is what you want
    }
}
```

### EnumSet and EnumMap

Use the specialized collections: they are backed by bit vectors / arrays and much faster than `HashSet`/`HashMap` with enum keys.

```java
Set<OrderStatus> open = EnumSet.of(OrderStatus.NEW, OrderStatus.PAID);
Set<OrderStatus> closed = EnumSet.complementOf(EnumSet.copyOf(open));
Map<OrderStatus, Long> counts = new EnumMap<>(OrderStatus.class);
```

### Enums as singletons and interfaces

An enum with one constant is the simplest correct singleton (serialization-safe, reflection-safe). Enums can implement interfaces, which is a common way to make an "extensible enum": the API takes the interface, built-in options are an enum.

Persist enums by `name()` (and never rename constants that are stored), not by `ordinal()`, which changes when you reorder.

---

## 9. Sealed types

A **sealed** class or interface (Java 17) restricts which classes may directly extend or implement it. That gives you a closed hierarchy the compiler knows about, which enables exhaustive `switch` without a `default` branch.

```java
public sealed interface PaymentMethod permits Card, BankTransfer, Wallet {}

public record Card(String number, YearMonth expiry) implements PaymentMethod {}
public record BankTransfer(String iban) implements PaymentMethod {}
public record Wallet(String provider, String accountId) implements PaymentMethod {}
```

Each permitted subtype must declare how it continues the hierarchy:

| Modifier on subtype | Meaning |
|---|---|
| `final` (records and enums are implicitly final) | No further subtypes |
| `sealed ... permits ...` | Its own closed set of subtypes |
| `non-sealed` | Open again: anyone can extend it |

Rules: permitted subclasses must be in the same module (or, in the unnamed module, the same package). If all subtypes are in the same source file, you can omit `permits` and the compiler infers it.

```java
// Everything in one file: permits clause inferred
public sealed interface Shape {
    record Circle(double radius) implements Shape {}
    record Rectangle(double width, double height) implements Shape {}
    record Square(double side) implements Shape {}
}
```

### Why seal?

- **Modeling**: "a payment method is exactly one of these" is a domain fact; sealing makes it enforceable.
- **Exhaustiveness**: a `switch` over a sealed type with every case covered needs no `default`. When you add a new subtype, every switch that forgot it fails to compile, instead of silently going to `default` at runtime.
- **API control**: library authors can expose an interface without allowing arbitrary implementations.

Sealed interfaces + records = algebraic data types (sum of product types), the idiomatic way to model results, events and commands in modern Java:

```java
public sealed interface OrderEvent permits OrderPlaced, OrderPaid, OrderCancelled {
    UUID orderId();
}
public record OrderPlaced(UUID orderId, String customerId, BigDecimal total) implements OrderEvent {}
public record OrderPaid(UUID orderId, String paymentRef) implements OrderEvent {}
public record OrderCancelled(UUID orderId, String reason) implements OrderEvent {}
```

---

## 10. Pattern matching: instanceof, switch and record patterns

Pattern matching lets you test the shape of a value and extract parts of it in one step. It arrived in stages:

| Feature | Final in | JEP |
|---|---|---|
| Switch expressions (`->`, `yield`) | 14 | 361 |
| Pattern matching for `instanceof` | 16 | 394 |
| Pattern matching for `switch` (type patterns, guards, `case null`) | 21 | 441 |
| Record patterns (deconstruction, nesting) | 21 | 440 |
| Unnamed variables and patterns (`_`) | 22 | 456 |
| Primitive types in patterns, `instanceof` and `switch` | **preview** in 23, 24, 25 (JEP 507 in 25) | 507 |

### instanceof patterns

```java
// Before Java 16
if (obj instanceof String) {
    String s = (String) obj;
    use(s.length());
}

// Java 16+
if (obj instanceof String s && !s.isBlank()) {   // s is in scope where the match is definitely true
    use(s.length());
}

if (!(obj instanceof Order order)) {
    throw new IllegalArgumentException("not an order");
}
process(order);                                   // in scope here: the negative branch exited
```

### Switch expressions

The arrow form does not fall through, can list several labels, and can be used as an expression that yields a value:

```java
int workingDays = switch (month) {
    case FEBRUARY -> 20;
    case APRIL, JUNE, SEPTEMBER, NOVEMBER -> 21;
    default -> {
        int base = 22;
        yield base + holidayAdjustment(month);   // yield returns a value from a block
    }
};
```

A switch *expression* must be exhaustive. For enums and sealed types, covering all constants/subtypes is enough; otherwise you need `default`. The old colon form (`case X:` with `break`) still exists and still falls through; avoid it in new code.

### Type patterns, guards and null

```java
static String describe(Object o) {
    return switch (o) {
        case null -> "null";                                  // without this, switch throws NPE on null
        case Integer i when i > 100 -> "big int " + i;        // guard with 'when'
        case Integer i -> "int " + i;
        case String s when s.isBlank() -> "blank string";
        case String s -> "string of length " + s.length();
        case int[] arr -> "int array of " + arr.length;
        case List<?> list -> "list of " + list.size();
        default -> "something else: " + o.getClass().getSimpleName();
    };
}
```

Order matters: the compiler rejects a case that is *dominated* by an earlier one (for example `case Integer i` before `case Integer i when i > 100`). `case null, default ->` combines both.

### Exhaustive switch over a sealed hierarchy

```java
static double area(Shape shape) {
    return switch (shape) {
        case Circle c -> Math.PI * c.radius() * c.radius();
        case Rectangle r -> r.width() * r.height();
        case Square s -> s.side() * s.side();
        // no default: the compiler knows these are all the Shapes
    };
}
```

If a new `Triangle` is added to the sealed interface, this method stops compiling. That is the main benefit over the classic visitor pattern or `instanceof` chains.

### Record patterns

Record patterns deconstruct a record into its components, and they nest:

```java
record Point(int x, int y) {}
record Line(Point from, Point to) {}

static String classify(Object o) {
    return switch (o) {
        case Point(int x, int y) when x == 0 && y == 0 -> "origin";
        case Point(var x, var y) -> "point at " + x + "," + y;        // var infers component types
        case Line(Point(var x1, var y1), Point(var x2, var y2))
                when x1 == x2 -> "vertical line";
        case Line(Point from, Point to) -> "line from " + from + " to " + to;
        default -> "unknown";
    };
}

if (o instanceof Line(Point(var x, var y), _)) {   // also works with instanceof; _ ignores a component
    IO.println("starts at " + x + "," + y);
}
```

### Unnamed variables and patterns (Java 22)

`_` marks something you must declare but do not use:

```java
case OrderCancelled(_, String reason) -> log(reason);         // ignore the order id
case Card _, Wallet _ -> "instant";                           // several type patterns, no bindings

for (var _ : items) count++;
try { parse(s); } catch (NumberFormatException _) { return defaultValue; }
map.forEach((_, value) -> total += value);
```

### Putting it together: event handling

```java
String handle(OrderEvent event) {
    return switch (event) {
        case OrderPlaced(var id, var customer, var total) when total.signum() == 0 ->
                "free order " + id + " for " + customer;
        case OrderPlaced(var id, _, var total) -> "placed " + id + " total " + total;
        case OrderPaid(var id, var ref) -> "paid " + id + " ref " + ref;
        case OrderCancelled(var id, var reason) -> "cancelled " + id + ": " + reason;
    };
}
```

### Primitive patterns (preview in Java 25)

JEP 507 (third preview in Java 25) extends patterns to primitive types, e.g. `case int i when i > 0` on an `int` selector, or `if (longValue instanceof int i)` to test for a lossless conversion. It is still preview in Java 26 (JEP 530, fourth preview). It requires `--enable-preview`; do not rely on it in production code.

---

## 11. Generics and wildcards

Generics let you write type-safe code that works with many types, with checks at compile time instead of casts at run time.

### Generic types and methods

```java
public final class Box<T> {
    private final T value;
    public Box(T value) { this.value = value; }
    public T get() { return value; }
    public <R> Box<R> map(Function<? super T, ? extends R> f) {   // generic method with its own R
        return new Box<>(f.apply(value));
    }
}

Box<String> name = new Box<>("Ada");            // diamond: type argument inferred
Box<Integer> length = name.map(String::length);

public static <T extends Comparable<? super T>> T max(List<? extends T> list) {
    T best = list.getFirst();
    for (T t : list) if (t.compareTo(best) > 0) best = t;
    return best;
}

var empty = Collections.<String>emptyList();    // explicit type witness, rarely needed
```

Naming conventions: `T` type, `E` element, `K`/`V` key/value, `R` result, `U`/`S` additional types.

### Bounded types

```java
<T extends Number> double sum(List<T> xs)                 // upper bound: T is Number or a subtype
<T extends Comparable<T> & Serializable> void sortAndSave(List<T> xs)   // multiple bounds: class first, then interfaces
```

### Invariance and wildcards

Generic types are **invariant**: `List<Integer>` is *not* a `List<Number>`, even though `Integer` is a `Number`. Otherwise you could add a `Double` to a list of integers. Wildcards restore flexibility:

| Wildcard | Read as | You can | You cannot |
|---|---|---|---|
| `List<? extends Number>` | "a list of some subtype of Number" | read elements as `Number` | add anything (except `null`) |
| `List<? super Integer>` | "a list of some supertype of Integer" | add `Integer`s | read anything more specific than `Object` |
| `List<?>` | "a list of something" | read as `Object`, call `size()`, `clear()` | add anything (except `null`) |

The **PECS** rule: *Producer Extends, Consumer Super*. If a parameter produces values for you, use `extends`; if it consumes values you give it, use `super`.

```java
// Copy from a producer into a consumer
static <T> void copy(List<? extends T> source, List<? super T> target) {
    for (T t : source) target.add(t);
}

List<Integer> ints = List.of(1, 2, 3);
List<Number> numbers = new ArrayList<>();
copy(ints, numbers);                       // T = Integer: source extends Integer, target super Integer

static double total(Collection<? extends Number> values) {   // accepts List<Integer>, Set<Double> ...
    return values.stream().mapToDouble(Number::doubleValue).sum();
}

static void fillWithZeros(List<? super Integer> target, int n) {  // accepts List<Integer>, List<Number>, List<Object>
    for (int i = 0; i < n; i++) target.add(0);
}
```

That is why JDK signatures look like `Collections.sort(List<T> list, Comparator<? super T> c)` and `Stream.map(Function<? super T, ? extends R> mapper)`. Use wildcards in parameters of public APIs; avoid them in return types (they push the complexity to callers).

### Type erasure and its consequences

Generic type arguments exist only at compile time; at run time a `List<String>` is just a `List`. Consequences:

```java
// Not allowed:
// new T();                         no class information for T
// new T[10];                       generic array creation
// if (list instanceof List<String>) unchecked; only List<?> is allowed
// static T field;                  static members cannot use the class's T
// List<int>                        primitives are not type arguments (use Integer)

// Workarounds: pass a Class<T> token or a factory
static <T> T create(Class<T> type) throws ReflectiveOperationException {
    return type.getDeclaredConstructor().newInstance();
}
static <T> List<T> fill(Supplier<T> factory, int n) {
    return Stream.generate(factory).limit(n).toList();
}
```

Libraries that need full generic types at run time (Jackson, Spring) use a "super type token": an anonymous subclass like `new TypeReference<List<Order>>() {}` keeps the type argument in the class's generic superclass signature.

### Raw types

`List list = new ArrayList();` is a *raw* type, left over from pre-Java 5 code. The compiler skips generic checks and warns "unchecked". Never write raw types in new code; `List<?>` is the safe "list of unknown" type.

---

## 12. Collections

The collections framework lives in `java.util`. Program to interfaces (`List`, `Set`, `Map`), choose implementations at construction.

### The interfaces

```
Iterable
  └── Collection
        ├── SequencedCollection (21)
        │     ├── List            ordered, indexed, duplicates allowed
        │     └── Deque           double-ended queue / stack
        ├── Set                   no duplicates
        │     └── SequencedSet (21)
        │           └── SortedSet → NavigableSet
        └── Queue                 FIFO / priority

Map (not a Collection)
  └── SequencedMap (21)
        └── SortedMap → NavigableMap
```

### Choosing an implementation

| Need | Use | Notes |
|---|---|---|
| General-purpose list | `ArrayList` | Fast random access; amortized O(1) append; O(n) insert/remove in the middle |
| Queue, stack, deque | `ArrayDeque` | Faster than `LinkedList` and `Stack`; no `null`s |
| Linked list | `LinkedList` | Rarely the right choice; poor cache locality |
| General-purpose set | `HashSet` | O(1) average; no order |
| Set that keeps insertion order | `LinkedHashSet` | Sequenced |
| Sorted set, range queries | `TreeSet` | O(log n); elements `Comparable` or a `Comparator` |
| General-purpose map | `HashMap` | O(1) average; one `null` key allowed |
| Map that keeps insertion (or access) order | `LinkedHashMap` | Access order + `removeEldestEntry` = simple LRU cache |
| Sorted map, floor/ceiling lookups | `TreeMap` | O(log n) |
| Enum keys | `EnumSet` / `EnumMap` | Very fast, compact |
| Priority / scheduling | `PriorityQueue` | Binary heap; iteration order is *not* sorted |
| Concurrent access | `ConcurrentHashMap`, `CopyOnWriteArrayList`, ... | See [Concurrency and the JVM](02-concurrency-and-jvm.md#8-concurrent-collections) |
| Identity semantics (rare) | `IdentityHashMap` | Compares keys with `==` |
| Cache that lets keys be collected | `WeakHashMap` | Keys held weakly |

### Immutable and unmodifiable collections

| Factory | Mutable? | Nulls? | Notes |
|---|---|---|---|
| `List.of(...)`, `Set.of(...)`, `Map.of(...)`, `Map.ofEntries(...)` (Java 9) | No (throws `UnsupportedOperationException`) | No (NPE) | `Set.of`/`Map.of` reject duplicates; iteration order is unspecified and varies between runs |
| `List.copyOf(c)`, `Set.copyOf`, `Map.copyOf` (Java 10) | No | No | Returns the argument itself if it is already an immutable copy |
| `stream.toList()` (Java 16) | No | Yes | |
| `Collectors.toList()` | Yes in practice (unspecified) | Yes | Returns an `ArrayList` today, but do not rely on it |
| `Collectors.toUnmodifiableList()` (Java 10) | No | No | |
| `Collections.unmodifiableList(list)` | No through the view, **but** changes to the backing list show through | Yes | A read-only *view*, not a copy |
| `Arrays.asList(array)` | `set` yes, `add`/`remove` no | Yes | Fixed-size view backed by the array |

Default for fields, return values and constants: immutable (`List.of`, `List.copyOf`, `toList()`). Create a mutable `new ArrayList<>(...)` only where you actually mutate.

```java
private static final Set<String> ADMIN_ROLES = Set.of("ADMIN", "OWNER");
private static final Map<OrderStatus, String> LABELS = Map.of(
        OrderStatus.NEW, "New",
        OrderStatus.PAID, "Paid");                         // Map.of supports up to 10 pairs
private static final Map<String, Integer> BIG = Map.ofEntries(
        Map.entry("a", 1), Map.entry("b", 2) /* ... any number */);
```

### Lists

```java
List<String> names = new ArrayList<>(List.of("Grace", "Ada", "Linus"));
names.add("Barbara");
names.add(0, "Alan");
names.remove("Ada");                    // by value (equals)
names.remove(0);                        // by index - careful with List<Integer>!
names.set(1, "Dennis");
names.contains("Linus");
names.indexOf("Linus");
names.sort(Comparator.naturalOrder());
names.removeIf(n -> n.startsWith("B")); // safe removal during "iteration"
names.replaceAll(String::toUpperCase);
List<String> firstTwo = names.subList(0, 2);   // view, not a copy
```

`list.remove(1)` on a `List<Integer>` removes the element at index 1; use `list.remove(Integer.valueOf(1))` to remove the value.

### Maps

```java
Map<String, Integer> stock = new HashMap<>();
stock.put("SKU-1", 10);
stock.putIfAbsent("SKU-2", 0);
int qty = stock.getOrDefault("SKU-3", 0);
stock.merge("SKU-1", 5, Integer::sum);                  // add 5, or insert 5 if absent
stock.compute("SKU-1", (k, v) -> v == null ? 1 : v - 1);
stock.computeIfPresent("SKU-2", (k, v) -> v == 0 ? null : v);   // returning null removes the entry

Map<String, List<Order>> byCustomer = new HashMap<>();
byCustomer.computeIfAbsent(order.customerId(), k -> new ArrayList<>()).add(order);  // multimap idiom

for (Map.Entry<String, Integer> e : stock.entrySet()) {
    IO.println(e.getKey() + " = " + e.getValue());
}
stock.forEach((sku, n) -> IO.println(sku + " = " + n));
stock.entrySet().removeIf(e -> e.getValue() == 0);
```

`HashMap` iteration order is unspecified. If output order matters, use `LinkedHashMap` or `TreeMap`.

### Sequenced collections (Java 21)

Before Java 21, "get the last element" was different for every type (`list.get(list.size() - 1)`, `deque.getLast()`, `sortedSet.last()`, iterate a `LinkedHashSet` to the end). JEP 431 added uniform interfaces:

```java
// SequencedCollection: List, Deque, LinkedHashSet, SortedSet ...
List<String> list = new ArrayList<>(List.of("a", "b", "c"));
list.getFirst();            // "a"   (NoSuchElementException if empty)
list.getLast();             // "c"
list.addFirst("z");
list.removeLast();
List<String> rev = list.reversed();     // a reversed *view*

// SequencedMap: LinkedHashMap, TreeMap ...
SequencedMap<String, Integer> m = new LinkedHashMap<>();
m.put("x", 1); m.put("y", 2);
m.firstEntry();             // x=1
m.lastEntry();              // y=2
m.pollFirstEntry();         // removes and returns x=1
m.putFirst("w", 0);         // insert at the front
m.sequencedKeySet().reversed();
```

`addFirst`/`addLast` throw `UnsupportedOperationException` on collections that define their own order (`TreeSet`) and on immutable ones.

### Sorting and Comparator

```java
record Customer(String name, String city, int age) {}

customers.sort(Comparator.comparing(Customer::city)
        .thenComparing(Customer::name, String.CASE_INSENSITIVE_ORDER)
        .thenComparingInt(Customer::age).reversed());

Comparator<Customer> nullsLast = Comparator.comparing(Customer::city,
        Comparator.nullsLast(Comparator.naturalOrder()));

Collections.max(customers, Comparator.comparingInt(Customer::age));
```

`Comparable` defines a class's *natural* order (`String`, numbers, `LocalDate`); a `Comparator` defines any other order. Keep `compareTo` consistent with `equals`, or sorted sets and maps will behave surprisingly.

### Iteration and ConcurrentModificationException

Modifying a collection while iterating it with a for-each loop throws `ConcurrentModificationException` (it is about structural modification, not threads):

```java
for (String n : names) if (n.isBlank()) names.remove(n);     // CME

names.removeIf(String::isBlank);                             // correct
for (Iterator<String> it = names.iterator(); it.hasNext(); ) {
    if (it.next().isBlank()) it.remove();                    // also correct
}
```

### Utility classes

`Collections` (sort, shuffle, frequency, nCopies, emptyList, singletonList, unmodifiable*, synchronized*), `Arrays` (sort, fill, stream, asList, equals, hashCode, mismatch), and `Objects` (requireNonNull, requireNonNullElse, equals, hash, toString, checkIndex).

---

## 13. Lambdas, functional interfaces and method references

### Lambdas

A lambda is a concise implementation of a **functional interface**: an interface with exactly one abstract method.

```java
Runnable task = () -> IO.println("run");
Comparator<String> byLength = (a, b) -> Integer.compare(a.length(), b.length());
Function<String, Integer> length = s -> s.length();
BiFunction<Integer, Integer, Integer> add = (a, b) -> {
    int sum = a + b;           // block body needs an explicit return
    return sum;
};
```

Lambdas can capture local variables only if they are **effectively final** (never reassigned). They can freely use fields and `this`. Inside a lambda, `this` refers to the enclosing instance, unlike in an anonymous class.

```java
int threshold = 10;
list.removeIf(x -> x < threshold);     // fine
// threshold++;                         // would make the lambda above a compile error

int[] counter = {0};                    // the "array hack" works but is a smell
list.forEach(x -> counter[0]++);        // prefer list.size() or a stream count()
```

### The standard functional interfaces (java.util.function)

| Interface | Method | Shape | Example |
|---|---|---|---|
| `Supplier<T>` | `T get()` | () -> T | `() -> new ArrayList<>()` |
| `Consumer<T>` | `void accept(T)` | T -> void | `s -> log.info(s)` |
| `BiConsumer<T,U>` | `void accept(T, U)` | (T, U) -> void | `map.forEach((k, v) -> ...)` |
| `Function<T,R>` | `R apply(T)` | T -> R | `String::length` |
| `BiFunction<T,U,R>` | `R apply(T, U)` | (T, U) -> R | `(a, b) -> a + b` |
| `UnaryOperator<T>` | `T apply(T)` | T -> T | `String::trim` |
| `BinaryOperator<T>` | `T apply(T, T)` | (T, T) -> T | `Integer::sum` |
| `Predicate<T>` | `boolean test(T)` | T -> boolean | `String::isBlank` |
| `BiPredicate<T,U>` | `boolean test(T, U)` | (T, U) -> boolean | `String::startsWith` |

Primitive specializations avoid boxing: `IntFunction`, `ToIntFunction`, `IntPredicate`, `IntUnaryOperator`, `IntBinaryOperator`, `IntSupplier`, `ObjIntConsumer`, plus `Long*`/`Double*` variants and `BooleanSupplier`. Other JDK functional interfaces: `Runnable`, `Callable<V>` (returns a value, may throw), `Comparator<T>`.

Composition helpers:

```java
Predicate<String> notBlank = Predicate.not(String::isBlank);        // Java 11
Predicate<String> valid = notBlank.and(s -> s.length() < 50).or(s -> s.equals("*"));
Function<String, String> normalize = ((Function<String, String>) String::strip).andThen(String::toLowerCase);
Comparator<Order> newestFirst = Comparator.comparing(Order::createdAt).reversed();
```

### Method references

| Kind | Syntax | Equivalent lambda |
|---|---|---|
| Static method | `Integer::parseInt` | `s -> Integer.parseInt(s)` |
| Instance method of a particular object | `System.out::println`, `this::validate` | `x -> System.out.println(x)` |
| Instance method of an arbitrary object of a type | `String::toUpperCase` | `s -> s.toUpperCase()` |
| Constructor | `ArrayList::new`, `Order[]::new` | `() -> new ArrayList<>()`, `n -> new Order[n]` |

Prefer a method reference when it is at least as clear as the lambda; prefer a lambda when the reference would be cryptic.

### Your own functional interfaces

```java
@FunctionalInterface                    // optional, but the compiler then enforces "exactly one abstract method"
public interface Validator<T> {
    List<String> validate(T value);

    default Validator<T> and(Validator<T> other) {
        return v -> {
            var errors = new ArrayList<>(validate(v));
            errors.addAll(other.validate(v));
            return errors;
        };
    }
}
```

Define your own when a JDK interface would be unclear, or when you need checked exceptions:

```java
@FunctionalInterface
public interface ThrowingFunction<T, R> {
    R apply(T t) throws Exception;

    static <T, R> Function<T, R> unchecked(ThrowingFunction<T, R> f) {
        return t -> {
            try { return f.apply(t); }
            catch (RuntimeException e) { throw e; }
            catch (Exception e) { throw new RuntimeException(e); }
        };
    }
}

paths.stream().map(ThrowingFunction.unchecked(Files::readString)).toList();
```

The standard functional interfaces cannot throw checked exceptions, which is why I/O inside streams is awkward; see section 16.

---

## 14. Streams and collectors

A **stream** is a lazy pipeline of operations over a sequence of elements: a source, zero or more *intermediate* operations, and one *terminal* operation that triggers the work. Streams do not store data and do not modify their source.

```java
List<String> topCustomers = orders.stream()                       // source
        .filter(o -> o.status() == OrderStatus.PAID)              // intermediate (lazy)
        .collect(Collectors.groupingBy(Order::customerId,
                Collectors.reducing(BigDecimal.ZERO, Order::total, BigDecimal::add)))
        .entrySet().stream()
        .sorted(Map.Entry.<String, BigDecimal>comparingByValue().reversed())
        .limit(10)
        .map(Map.Entry::getKey)
        .toList();                                                // terminal (Java 16)
```

### Why (and when not) to use streams

Streams make data transformations declarative: *what* rather than *how*. They are a good fit for filter/map/group/aggregate pipelines. A plain loop is better when you need early exit with complex state, checked exceptions, mutation of several local variables, or indexed access to neighbors. Neither is "more modern"; pick the clearer one.

### Sources

```java
list.stream();  set.stream();  map.entrySet().stream();
Stream.of("a", "b", "c");
Arrays.stream(array);                         // IntStream for int[]
Stream.iterate(1, n -> n * 2).limit(10);      // infinite, so limit it
Stream.iterate(1, n -> n < 1000, n -> n * 2); // Java 9: with a hasNext predicate
Stream.generate(UUID::randomUUID).limit(5);
IntStream.range(0, 10); IntStream.rangeClosed(1, 10);
"text".chars();  "a\nb".lines();
Files.lines(path);                            // must be closed: use try-with-resources
Pattern.compile(",").splitAsStream(csv);
random.ints(5, 0, 100);
Stream.ofNullable(maybeNull);                 // Java 9: empty stream for null
```

### Intermediate operations

| Operation | What it does |
|---|---|
| `filter(Predicate)` | Keep matching elements |
| `map(Function)` | Transform each element |
| `mapToInt/Long/Double`, `mapToObj`, `boxed()` | Switch between object and primitive streams |
| `flatMap(Function<T, Stream<R>>)` | Replace each element with zero or more elements |
| `mapMulti((t, sink) -> ...)` (16) | Like flatMap, but push elements to a consumer; avoids creating small streams |
| `distinct()` | Remove duplicates (uses `equals`) |
| `sorted()`, `sorted(Comparator)` | Sort (stateful: buffers everything) |
| `peek(Consumer)` | Look at elements in passing; for debugging only |
| `limit(n)`, `skip(n)` | Truncate / skip |
| `takeWhile(p)`, `dropWhile(p)` (9) | Take or drop a prefix while the predicate holds |
| `gather(Gatherer)` (24) | Custom intermediate operation (see below) |

### Terminal operations

| Operation | Returns |
|---|---|
| `toList()` (16) | Unmodifiable `List` |
| `collect(Collector)` | Whatever the collector builds |
| `forEach(Consumer)` | Nothing; order not guaranteed on parallel streams (`forEachOrdered` keeps it) |
| `count()`, `sum()`, `average()`, `min()`, `max()` | Numbers / `Optional`s |
| `reduce(identity, op)` | Combined value |
| `anyMatch`, `allMatch`, `noneMatch` | `boolean`, short-circuiting |
| `findFirst()`, `findAny()` | `Optional<T>` |
| `toArray(String[]::new)` | Array |
| `iterator()` | Escape hatch to external iteration |

A stream can be consumed **once**. Calling a second terminal operation throws `IllegalStateException`. Keep the source (or a `Supplier<Stream<T>>`) if you need to iterate again.

### Laziness and short-circuiting

Nothing runs until the terminal operation, and elements flow through the pipeline one at a time:

```java
Stream.of("a", "bb", "ccc", "dddd")
      .peek(s -> IO.println("filter " + s))
      .filter(s -> s.length() > 1)
      .peek(s -> IO.println("map " + s))
      .map(String::toUpperCase)
      .findFirst();
// prints: filter a, filter bb, map bb  -- "ccc" and "dddd" are never touched
```

### Collectors

```java
import static java.util.stream.Collectors.*;

// Grouping
Map<OrderStatus, List<Order>> byStatus = orders.stream().collect(groupingBy(Order::status));
Map<OrderStatus, Long> countByStatus = orders.stream().collect(groupingBy(Order::status, counting()));
Map<String, Set<String>> skusByCustomer = orders.stream().collect(groupingBy(Order::customerId,
        flatMapping(o -> o.items().stream().map(OrderItem::sku), toSet())));
Map<OrderStatus, List<UUID>> idsByStatus = orders.stream().collect(groupingBy(Order::status,
        () -> new EnumMap<>(OrderStatus.class), mapping(Order::id, toList())));

// Partitioning: always two keys, true and false
Map<Boolean, List<Order>> bigAndSmall = orders.stream()
        .collect(partitioningBy(o -> o.total().compareTo(new BigDecimal("100")) >= 0));

// To a map: throws IllegalStateException on duplicate keys unless you pass a merge function
Map<UUID, Order> byId = orders.stream().collect(toMap(Order::id, Function.identity()));
Map<String, BigDecimal> totalByCustomer = orders.stream()
        .collect(toMap(Order::customerId, Order::total, BigDecimal::add, TreeMap::new));

// Strings
String csv = names.stream().collect(joining(",", "[", "]"));

// Statistics
IntSummaryStatistics stats = items.stream().collect(summarizingInt(OrderItem::quantity));
stats.getMin(); stats.getMax(); stats.getAverage(); stats.getSum(); stats.getCount();

// Two collectors at once, then combine (Java 12)
record MinMax(Optional<Order> min, Optional<Order> max) {}
var mm = orders.stream().collect(teeing(
        minBy(Comparator.comparing(Order::total)),
        maxBy(Comparator.comparing(Order::total)),
        MinMax::new));

// Post-process a collector's result
List<String> frozen = names.stream().collect(collectingAndThen(toList(), Collections::unmodifiableList));

// Filtering inside a group keeps empty groups (unlike filter() before groupingBy)
Map<String, List<Order>> paidByCustomer = orders.stream().collect(groupingBy(Order::customerId,
        filtering(o -> o.status() == OrderStatus.PAID, toList())));
```

Two `toMap` traps: duplicate keys throw `IllegalStateException`, and `null` *values* throw `NullPointerException` (because it uses `Map.merge`).

### Primitive streams

`IntStream`, `LongStream` and `DoubleStream` avoid boxing and add numeric terminal operations:

```java
int totalQuantity = items.stream().mapToInt(OrderItem::quantity).sum();
OptionalDouble avg = items.stream().mapToInt(OrderItem::quantity).average();
List<Integer> squares = IntStream.rangeClosed(1, 5).map(i -> i * i).boxed().toList();
```

`BigDecimal` has no primitive stream; sum with `reduce(BigDecimal.ZERO, BigDecimal::add)`.

### flatMap and mapMulti

```java
List<OrderItem> allItems = orders.stream().flatMap(o -> o.items().stream()).toList();

// mapMulti: emit zero or more elements per input without building streams
List<String> skus = orders.stream()
        .<String>mapMulti((order, sink) -> {
            for (OrderItem i : order.items()) if (i.quantity() > 0) sink.accept(i.sku());
        })
        .toList();
```

### Gatherers (Java 24)

`Stream::gather` (JEP 485, final in Java 24) adds *custom intermediate operations*, the counterpart of collectors for the middle of a pipeline. `java.util.stream.Gatherers` provides useful built-ins:

```java
import java.util.stream.Gatherers;

Stream.of(1, 2, 3, 4, 5, 6, 7).gather(Gatherers.windowFixed(3)).toList();
// [[1, 2, 3], [4, 5, 6], [7]]

Stream.of(1, 2, 3, 4).gather(Gatherers.windowSliding(2)).toList();
// [[1, 2], [2, 3], [3, 4]]

Stream.of(1, 2, 3, 4).gather(Gatherers.scan(() -> 0, Integer::sum)).toList();
// running totals: [1, 3, 6, 10]

Stream.of(1, 2, 3).gather(Gatherers.fold(() -> "", (acc, n) -> acc + n)).findFirst();
// Optional["123"]

// Run a blocking call for each element with bounded concurrency (uses virtual threads), keeps order
List<Response> responses = urls.stream()
        .gather(Gatherers.mapConcurrent(16, url -> httpGet(url)))
        .toList();
```

You can write your own with `Gatherer.of(...)` / `Gatherer.ofSequential(...)` (an initializer, an integrator, a combiner and a finisher), for example "distinct by key" or "take until a total is exceeded".

### Parallel streams

`parallelStream()` / `.parallel()` splits work across the common `ForkJoinPool`. It helps only for CPU-bound work over large, easily splittable sources (arrays, `ArrayList`, ranges) with no shared mutable state. It hurts for small inputs, I/O, `LinkedList`/iterator sources, and order-sensitive operations. Measure before using it. Details in [Concurrency and the JVM](02-concurrency-and-jvm.md#13-fork-join-pool-and-parallel-streams).

### Stream rules

1. No side effects in `map`/`filter` (no adding to external lists): use a collector.
2. Do not modify the source while streaming.
3. Close streams backed by I/O (`Files.lines`, `Files.list`, `Files.walk`) with try-with-resources.
4. Prefer `toList()` for read-only results, `collect(toCollection(ArrayList::new))` when you need to mutate.
5. Keep pipelines short; extract named methods or records instead of five-level nested lambdas.

---

## 15. Optional

`Optional<T>` (Java 8) is a container that holds a value or is empty. It is designed as a **return type** for methods that might legitimately have no result, forcing callers to decide what to do in the empty case.

```java
Optional<Customer> findByEmail(String email) { ... }

// Consume
findByEmail(e).ifPresent(c -> send(c));
findByEmail(e).ifPresentOrElse(this::send, () -> log.warn("unknown {}", e));   // Java 9

// Transform and default
String name = findByEmail(e).map(Customer::name).orElse("guest");
String lazy = findByEmail(e).map(Customer::name).orElseGet(this::computeDefault);  // supplier: only on empty
Customer c = findByEmail(e).orElseThrow(() -> new NotFoundException(e));
Customer c2 = findByEmail(e).orElseThrow();                       // NoSuchElementException, Java 10

// Chain
Optional<Address> addr = findByEmail(e).flatMap(Customer::billingAddress);   // when the mapper returns Optional
Optional<Customer> active = findByEmail(e).filter(Customer::active);
Optional<Customer> any = findByEmail(e).or(() -> findByPhone(p));            // Java 9: fallback Optional

// Bridge to streams
List<Customer> found = emails.stream().map(this::findByEmail).flatMap(Optional::stream).toList();  // Java 9

// Create
Optional.of(value);          // NPE if value is null
Optional.ofNullable(value);  // empty if null
Optional.empty();
```

`orElse(x)` always evaluates `x`, even when the Optional has a value; use `orElseGet` when the default is expensive or has side effects.

### Guidelines

| Do | Do not |
|---|---|
| Return `Optional<T>` from lookups that may find nothing | Return `null` from a method declared to return `Optional` |
| Chain `map`/`flatMap`/`filter`/`orElse*` | Call `get()` (or `orElseThrow()`) without knowing it is present; `isPresent()` + `get()` is just a null check with extra steps |
| Return an empty collection instead of `Optional<List<T>>` | Use `Optional` for fields, method parameters, or collection elements |
| Use `OptionalInt`/`OptionalLong`/`OptionalDouble` for primitives | Serialize `Optional` (it is not `Serializable`) |
| | Use `Optional` just to replace `if (x != null)` locally |

---

## 16. Exceptions and try-with-resources

### The hierarchy

```
Throwable
├── Error                          serious JVM problems; do not catch (OutOfMemoryError, StackOverflowError)
└── Exception                      checked: must be caught or declared (IOException, SQLException)
    └── RuntimeException           unchecked (IllegalArgumentException, IllegalStateException,
                                   NullPointerException, IndexOutOfBoundsException, ...)
```

**Checked** exceptions must be declared with `throws` or caught; the compiler enforces it. **Unchecked** exceptions (subclasses of `RuntimeException`) need not be.

### Checked or unchecked?

| Use | When | Examples |
|---|---|---|
| Unchecked | Programming errors and violated preconditions; nothing sensible the immediate caller can do | `IllegalArgumentException`, `IllegalStateException`, `NullPointerException`, `UnsupportedOperationException` |
| Unchecked | Domain/application errors handled at a boundary (web layer, message listener) | `OrderNotFoundException extends RuntimeException` |
| Checked | Recoverable conditions the direct caller is expected to handle | `IOException` from a file the user chose |

Modern frameworks (Spring, Jakarta) favor unchecked exceptions and translate checked ones (`SQLException` to `DataAccessException`). Most new application exceptions are unchecked.

### Throwing, catching and chaining

```java
public Order load(UUID id) {
    try {
        return repository.read(id);
    } catch (FileNotFoundException e) {                 // most specific first
        throw new OrderNotFoundException(id, e);        // always keep the cause
    } catch (IOException | UncheckedIOException e) {   // multi-catch (types must be unrelated)
        throw new StorageException("cannot read order " + id, e);
    } finally {
        metrics.increment("order.load");                // runs on success and failure
    }
}

public class OrderNotFoundException extends RuntimeException {
    private final UUID orderId;

    public OrderNotFoundException(UUID orderId, Throwable cause) {
        super("Order not found: " + orderId, cause);
        this.orderId = orderId;
    }

    public UUID orderId() { return orderId; }
}
```

Standard exceptions to reuse before inventing your own: `IllegalArgumentException` (bad argument), `IllegalStateException` (object in wrong state), `NullPointerException` (via `Objects.requireNonNull`), `UnsupportedOperationException`, `IndexOutOfBoundsException`, `NoSuchElementException`, `ArithmeticException`, `UncheckedIOException` (wrap an `IOException` where checked exceptions are not allowed).

### try-with-resources

Any object implementing `AutoCloseable` can be declared in a `try (...)` header. It is closed automatically, in reverse order of declaration, whether the block completes normally or throws:

```java
try (var in = Files.newInputStream(source);
     var out = Files.newOutputStream(target)) {
    in.transferTo(out);                               // Java 9
}                                                     // out closed, then in

// Java 9: effectively final variables can be listed directly
BufferedReader reader = Files.newBufferedReader(path);
try (reader) {
    return reader.readLine();
}
```

If the body throws and `close()` also throws, the body's exception propagates and the close failure is attached as a **suppressed** exception (`e.getSuppressed()`), instead of replacing it as a naive `finally { close(); }` would.

Write your own resources by implementing `AutoCloseable` (or `Closeable` for I/O; its `close()` should be idempotent):

```java
public final class Timer implements AutoCloseable {
    private final String name;
    private final long start = System.nanoTime();
    public Timer(String name) { this.name = name; }
    @Override public void close() {                       // no 'throws Exception' needed if it cannot fail
        IO.println(name + " took " + (System.nanoTime() - start) / 1_000_000 + " ms");
    }
}

try (var _ = new Timer("import")) {                      // unnamed variable, Java 22
    importOrders();
}
```

### Helpful NullPointerExceptions

Since Java 14 (on by default since 15) NPE messages name the null expression:

```
Cannot invoke "String.length()" because the return value of "Customer.email()" is null
```

### Exceptions and lambdas

The standard functional interfaces do not declare checked exceptions, so this does not compile:

```java
paths.stream().map(Files::readString).toList();   // error: unhandled IOException
```

Options, in order of preference:

1. Use a loop when the checked exception matters.
2. Wrap at the call site: `p -> { try { return Files.readString(p); } catch (IOException e) { throw new UncheckedIOException(e); } }`.
3. Use a small helper like `ThrowingFunction.unchecked` (section 13).

### Exception guidelines

- Throw early (validate inputs), catch late (at a boundary that can actually handle it).
- Never swallow: an empty `catch` block hides bugs. At minimum log with the exception object, not just `e.getMessage()`.
- Do not use exceptions for normal control flow.
- Do not catch `Exception`/`Throwable` broadly except at top-level boundaries (request handler, thread entry point).
- Restore the interrupt flag when you catch `InterruptedException` and cannot rethrow it: `Thread.currentThread().interrupt();` (see [Concurrency and the JVM](02-concurrency-and-jvm.md#2-threads)).
- Include context in messages (ids, values), not secrets.
- `finally` should not `return` or throw: it overrides the original outcome.

---

## 17. I/O and NIO.2: Path and Files

Java has two file APIs. The old `java.io.File` (Java 1.0) has vague error handling (methods return `false` instead of saying why) and weak support for links, attributes and file systems. **NIO.2** (`java.nio.file`, Java 7) replaced it with `Path` (a location) and `Files` (static operations that throw meaningful `IOException`s). Use NIO.2 for all new code.

### Paths

```java
Path base = Path.of("/var/app");                    // Java 11; Paths.get(...) is the older equivalent
Path config = base.resolve("config/app.yaml");      // /var/app/config/app.yaml
Path sibling = config.resolveSibling("db.yaml");    // /var/app/config/db.yaml
Path rel = base.relativize(config);                 // config/app.yaml
Path norm = Path.of("a/./b/../c").normalize();      // a/c
Path abs = Path.of("data.csv").toAbsolutePath();
config.getFileName();                               // app.yaml
config.getParent();                                 // /var/app/config
config.toString().endsWith(".yaml");                // or config.getFileName().toString()
File legacy = config.toFile();  Path back = legacy.toPath();   // interop
```

A `Path` is just a name; it does not check that anything exists.

### Reading and writing small files

```java
String text = Files.readString(path);                          // Java 11, UTF-8
List<String> lines = Files.readAllLines(path);                 // UTF-8
byte[] bytes = Files.readAllBytes(path);

Files.writeString(path, "hello\n");                            // create or truncate
Files.writeString(path, "more\n", StandardOpenOption.APPEND, StandardOpenOption.CREATE);
Files.write(path, lines);                                      // one line per element
Files.write(path, bytes);
```

These load the whole file into memory: fine for config files and small data, not for multi-gigabyte logs.

### Streaming large files

```java
// Line by line, lazily; the stream MUST be closed (it holds an open file handle)
try (Stream<String> lines = Files.lines(path)) {
    long errors = lines.filter(l -> l.contains("ERROR")).count();
}

// Buffered reader/writer
try (BufferedReader reader = Files.newBufferedReader(in);
     BufferedWriter writer = Files.newBufferedWriter(out)) {
    String line;
    while ((line = reader.readLine()) != null) {
        writer.write(line.toUpperCase());
        writer.newLine();
    }
}

// Binary
try (InputStream is = Files.newInputStream(src);
     OutputStream os = Files.newOutputStream(dst)) {
    is.transferTo(os);
}
```

### File and directory operations

```java
Files.exists(p); Files.notExists(p);
Files.isRegularFile(p); Files.isDirectory(p); Files.isReadable(p);
Files.size(p);                                      // bytes
Files.getLastModifiedTime(p);

Files.createDirectories(Path.of("out/reports/2026"));  // like mkdir -p; no error if it exists
Files.createFile(p);                                // FileAlreadyExistsException if it exists
Path tmp = Files.createTempFile("orders-", ".csv");
Path tmpDir = Files.createTempDirectory("import");

Files.copy(src, dst, StandardCopyOption.REPLACE_EXISTING);
Files.move(src, dst, StandardCopyOption.ATOMIC_MOVE);   // atomic rename where the FS supports it
Files.delete(p);                                    // NoSuchFileException if missing
Files.deleteIfExists(p);                            // DirectoryNotEmptyException for non-empty dirs

long mismatch = Files.mismatch(a, b);               // Java 12: -1 if contents are identical
```

Safe-write pattern: write to a temp file in the same directory, then `Files.move(tmp, target, ATOMIC_MOVE, REPLACE_EXISTING)`. Readers never see a half-written file.

### Listing and walking directories

```java
try (Stream<Path> entries = Files.list(dir)) {                  // one level, must be closed
    entries.filter(Files::isRegularFile).forEach(IO::println);
}

try (Stream<Path> all = Files.walk(root)) {                     // recursive, depth-first
    List<Path> javaFiles = all.filter(p -> p.toString().endsWith(".java")).toList();
}

try (Stream<Path> found = Files.find(root, 5,
        (p, attrs) -> attrs.isRegularFile() && attrs.size() > 10_000_000)) {
    found.forEach(IO::println);
}

// Glob pattern on one directory
try (DirectoryStream<Path> csvs = Files.newDirectoryStream(dir, "*.csv")) {
    for (Path csv : csvs) process(csv);
}

// Delete a directory tree (children before parents)
try (Stream<Path> walk = Files.walk(root)) {
    walk.sorted(Comparator.reverseOrder()).forEach(p -> {
        try { Files.delete(p); } catch (IOException e) { throw new UncheckedIOException(e); }
    });
}
```

### Classpath resources

Files packaged inside your JAR are not `Path`s on the default file system. Read them as streams:

```java
try (InputStream in = getClass().getResourceAsStream("/templates/invoice.html")) {
    if (in == null) throw new IllegalStateException("resource missing");
    String template = new String(in.readAllBytes(), StandardCharsets.UTF_8);
}
```

### Other I/O APIs worth knowing

| API | Use |
|---|---|
| `java.net.http.HttpClient` (Java 11) | HTTP/1.1 and HTTP/2 client, sync and async; in Spring apps prefer `RestClient` ([Spring web](06-spring-web-and-security.md)) |
| `WatchService` | Get notified when files in a directory change |
| `FileChannel`, `ByteBuffer`, memory-mapped files | Low-level, high-throughput I/O |
| `java.util.zip` / `FileSystems.newFileSystem(zipPath)` | Read and write ZIP/JAR files, including as a `Path` file system |
| `Scanner` | Simple tokenized console/file input; slow for large files |
| `Properties` | Legacy `key=value` config files |
| `ObjectOutputStream` (Java serialization) | Avoid: security risks and brittle format; use JSON (Jackson) or Protobuf |
| Foreign Function and Memory API (`java.lang.foreign`, final in 22) | Call native libraries and manage off-heap memory without JNI |

Quick HTTP example with the JDK client:

```java
HttpClient client = HttpClient.newBuilder().connectTimeout(Duration.ofSeconds(5)).build();
HttpRequest request = HttpRequest.newBuilder(URI.create("https://api.example.com/orders/42"))
        .header("Accept", "application/json")
        .timeout(Duration.ofSeconds(10))
        .GET()
        .build();
HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
if (response.statusCode() == 200) parse(response.body());
```

---

## 18. Dates and times with java.time

`java.time` (Java 8, JSR 310) replaced `Date`, `Calendar` and `SimpleDateFormat`. Its types are immutable, thread-safe, and each one models a distinct concept. Picking the right type is most of the work.

### Which type to use

| Type | Represents | Example | Use for |
|---|---|---|---|
| `Instant` | A point on the UTC timeline (nanosecond precision) | `2026-12-08T09:15:30Z` | Timestamps: `createdAt`, event times, logs, database `timestamptz` |
| `LocalDate` | A date without time or zone | `2026-12-08` | Birthdays, due dates, business dates |
| `LocalTime` | A time of day without date or zone | `09:15` | Opening hours |
| `LocalDateTime` | Date + time, **no zone** | `2026-12-08T09:15` | Rarely: "wall clock" values whose zone is implied elsewhere (e.g. a meeting scheduled in a known zone) |
| `ZonedDateTime` | Date + time + region zone (`Europe/Rome`), DST-aware | `2026-12-08T10:15+01:00[Europe/Rome]` | Displaying to users, calendar arithmetic across DST |
| `OffsetDateTime` | Date + time + fixed offset | `2026-12-08T10:15+01:00` | Wire formats, databases (JDBC maps `TIMESTAMP WITH TIME ZONE` here) |
| `Duration` | Time-based amount (seconds + nanos) | `PT1H30M` | Timeouts, elapsed time |
| `Period` | Date-based amount (years, months, days) | `P1Y2M3D` | "Due in 30 days", ages |
| `YearMonth`, `Year`, `MonthDay`, `DayOfWeek`, `Month` | Partial dates | `2026-12` | Billing periods, recurring dates |
| `ZoneId`, `ZoneOffset` | Time zone rules / fixed offset | `Europe/Rome`, `+01:00` | |

Rule of thumb: **store and transmit `Instant` (or `OffsetDateTime` in UTC); convert to `ZonedDateTime` only at the edges for display.** `LocalDateTime` is not a timestamp: it cannot be placed on the timeline without a zone.

### Creating and manipulating

```java
Instant now = Instant.now();
LocalDate today = LocalDate.now(ZoneId.of("Europe/Rome"));     // "today" depends on the zone
LocalDate date = LocalDate.of(2026, Month.DECEMBER, 8);
LocalDate parsed = LocalDate.parse("2026-12-08");               // ISO-8601 by default
LocalDateTime ldt = date.atTime(9, 30);
ZonedDateTime rome = ldt.atZone(ZoneId.of("Europe/Rome"));
Instant instant = rome.toInstant();
ZonedDateTime tokyo = rome.withZoneSameInstant(ZoneId.of("Asia/Tokyo"));

LocalDate nextWeek = today.plusWeeks(1);                        // returns a new object
LocalDate endOfMonth = today.with(TemporalAdjusters.lastDayOfMonth());
LocalDate nextMonday = today.with(TemporalAdjusters.next(DayOfWeek.MONDAY));
Instant inOneHour = now.plus(Duration.ofHours(1));
Instant truncated = now.truncatedTo(ChronoUnit.SECONDS);

boolean overdue = dueDate.isBefore(today);
long days = ChronoUnit.DAYS.between(startDate, endDate);
Period age = Period.between(birthDate, today);                  // age.getYears()
Duration elapsed = Duration.between(start, Instant.now());      // elapsed.toMillis()
Stream<LocalDate> december = date.withDayOfMonth(1).datesUntil(date.plusMonths(1).withDayOfMonth(1)); // Java 9
```

`Instant` does not support month/year arithmetic (months have no fixed length on the UTC timeline); convert to `ZonedDateTime` first.

### Formatting and parsing

```java
DateTimeFormatter iso = DateTimeFormatter.ISO_OFFSET_DATE_TIME;
String wire = OffsetDateTime.now(ZoneOffset.UTC).format(iso);   // 2026-12-08T09:15:30.123Z

DateTimeFormatter it = DateTimeFormatter.ofPattern("dd/MM/uuuu HH:mm", Locale.ITALY);
String shown = rome.format(it);                                 // 08/12/2026 10:15
LocalDateTime back = LocalDateTime.parse("08/12/2026 10:15", it);

DateTimeFormatter friendly = DateTimeFormatter.ofLocalizedDate(FormatStyle.LONG).withLocale(Locale.UK);
```

Pattern letters to watch: `yyyy` is year-of-era, `uuuu` is proleptic year, and **`YYYY` is week-based year** (wrong around New Year). `MM` is month, `mm` is minute; `HH` is 0-23, `hh` is 1-12. `DateTimeFormatter` is immutable and thread-safe; store it in a `static final` field (unlike `SimpleDateFormat`).

### Testable time with Clock

Calling `Instant.now()` directly makes code hard to test. Inject a `Clock`:

```java
public class InvoiceService {
    private final Clock clock;
    public InvoiceService(Clock clock) { this.clock = clock; }

    public boolean isOverdue(Invoice inv) {
        return inv.dueDate().isBefore(LocalDate.now(clock));
    }
}

// production
new InvoiceService(Clock.systemUTC());
// test
new InvoiceService(Clock.fixed(Instant.parse("2026-12-08T00:00:00Z"), ZoneOffset.UTC));
```

### Converting from legacy types

```java
Instant i = legacyDate.toInstant();                 Date d = Date.from(instant);
ZonedDateTime z = gregorianCalendar.toZonedDateTime();
LocalDateTime l = sqlTimestamp.toLocalDateTime();   Timestamp t = Timestamp.from(instant);
LocalDate ld = sqlDate.toLocalDate();
```

JDBC 4.2 drivers and JPA/Hibernate map `LocalDate`, `LocalDateTime`, `OffsetDateTime` and `Instant` directly; you do not need `java.sql.Timestamp` in entities.

---

## 19. Packages, modules and source-file programs

### Packages and imports

Packages group related types and form a namespace; the directory layout mirrors the package name (`com/example/orders/Order.java`). Imports are only a compile-time shorthand:

```java
import java.util.List;                     // single-type import (preferred)
import java.util.*;                        // on-demand import (wildcard)
import static java.util.stream.Collectors.groupingBy;   // static import
import module java.sql;                    // Java 25: every exported package of java.sql (see below)
```

`java.lang` is always imported. Name packages by reverse domain (`com.example.orders`), lower case, and organize by feature (`orders`, `customers`, `payments`) rather than by layer (`controllers`, `services`) once a codebase grows.

### Module import declarations (Java 25)

JEP 511 (final in Java 25) adds `import module M;`, which imports all public top-level types of all packages exported by module `M` (and modules it requires transitively). It is mainly a convenience for scripts, teaching and prototypes. If two imported modules export a type with the same simple name (e.g. `java.util.List` and `java.awt.List` via `java.desktop`), add a single-type import to disambiguate. It does not require your own code to be a module.

### The module system (JPMS)

Java 9 introduced modules: a named set of packages with an explicit descriptor, `module-info.java`, at the source root:

```java
module com.example.orders {
    requires java.net.http;                       // dependency on another module
    requires transitive com.example.money;        // consumers of this module also read money
    requires static com.github.spotbugs.annotations;  // compile-time only

    exports com.example.orders.api;               // only exported packages are accessible
    exports com.example.orders.spi to com.example.plugins;   // qualified export
    opens com.example.orders.dto to com.fasterxml.jackson.databind;  // deep reflection at run time

    uses com.example.orders.spi.PricingStrategy;  // ServiceLoader consumer
    provides com.example.orders.spi.PricingStrategy with com.example.orders.internal.DefaultPricing;
}
```

What you get: reliable configuration (missing modules fail at startup), strong encapsulation (non-exported packages are truly private, even to reflection unless `opens`), and the ability to build minimal runtimes with `jlink`.

In practice:

| Situation | What happens |
|---|---|
| Your code has no `module-info.java` (most applications, including typical Spring Boot apps) | Everything runs on the **class path** in the *unnamed module*; you can use all exported JDK APIs |
| A plain JAR on the **module path** | Becomes an *automatic module* named from its `Automatic-Module-Name` manifest entry or file name |
| Library authors | Should at least set `Automatic-Module-Name`; many publish full module descriptors |
| Reflection into JDK internals (`sun.*`, private fields of `java.*` classes) | Blocked by default since Java 16/17 (strong encapsulation); needs `--add-opens java.base/java.lang=ALL-UNNAMED` as a last resort |

The JDK itself is fully modular (`java --list-modules`), which is why `sun.misc.Unsafe`-style hacks from old libraries print warnings or fail on new JDKs. Upgrade those libraries rather than adding `--add-opens` flags.

### Source-file and compact programs

| Feature | Since | Example |
|---|---|---|
| Launch a single `.java` file | 11 | `java Script.java args` |
| Shebang scripts | 11 | first line `#!/usr/bin/java --source 25`, file without `.java` extension |
| Multi-file source programs | 22 | `java Main.java` also compiles other sources it uses |
| Compact source files and instance `main` | 25 (final) | `void main() { IO.println("hi"); }` |
| `java.lang.IO` console helpers | 25 | `IO.println`, `IO.print`, `IO.readln` |

Compact source files implicitly `import module java.base;`, so `List`, `Map`, `Path`, `Files` and friends are available without imports.

---

## 20. What changed from Java 8 to 25

Recognizing *when* something arrived helps you read older code and know what is available on the runtime you target. "Final" means no longer preview.

### Language

| Feature | Final in | Replaces / improves |
|---|---|---|
| Private interface methods | 9 | Duplicated code in default methods |
| try-with-resources on effectively final variables | 9 | Redundant re-declaration |
| Diamond with anonymous classes | 9 | Repeating type arguments |
| `var` for local variables | 10 | Verbose declarations |
| `var` in lambda parameters | 11 | (allows annotations on inferred params) |
| Switch expressions (`->`, `yield`) | 14 | Fall-through `case:` with `break` |
| Helpful NullPointerException messages | 14 (default on in 15) | Guessing which reference was null |
| Text blocks (`"""`) | 15 | Concatenated multi-line strings |
| Records | 16 | Boilerplate data classes, many Lombok `@Value`/`@Data` uses |
| Pattern matching for `instanceof` | 16 | Test-then-cast |
| Sealed classes and interfaces | 17 | Package-private constructors, documentation-only hierarchies |
| Pattern matching for `switch` | 21 | `instanceof` chains, visitor pattern |
| Record patterns | 21 | Manual accessor calls after a type test |
| Unnamed variables and patterns (`_`) | 22 | `ignored`, `unused` variable names |
| Markdown documentation comments (`///`) | 23 | HTML in Javadoc |
| Module import declarations (`import module`) | 25 | Long import lists in scripts |
| Compact source files and instance `main` methods | 25 | `public static void main(String[] args)` boilerplate for small programs |
| Flexible constructor bodies (statements before `super(...)`) | 25 | Static helper methods to validate constructor arguments |
| Primitive types in patterns | preview (25) | |

### Core libraries

| Feature | Since | Notes |
|---|---|---|
| Collection factories `List.of`, `Set.of`, `Map.of` | 9 | Immutable |
| `Optional.ifPresentOrElse`, `or`, `stream` | 9 | |
| `Stream.takeWhile`, `dropWhile`, `ofNullable`, 3-arg `iterate` | 9 | |
| `InputStream.transferTo`, `readAllBytes` | 9 | |
| `List.copyOf`, `Collectors.toUnmodifiableList`, `Optional.orElseThrow()` | 10 | |
| `String.isBlank`, `strip`, `lines`, `repeat` | 11 | |
| `Files.readString`, `writeString`, `Path.of` | 11 | |
| `HttpClient` (`java.net.http`) | 11 | Replaces `HttpURLConnection` |
| `Predicate.not` | 11 | |
| `Collectors.teeing`, `String.indent`, `transform`, `Files.mismatch`, compact number format | 12 | |
| `String.formatted`, `stripIndent` | 15 | |
| `Stream.toList`, `mapMulti` | 16 | |
| `HexFormat`, new `RandomGenerator` API | 17 | |
| UTF-8 by default; `jwebserver` simple web server | 18 | |
| Virtual threads | 21 | See [Concurrency and the JVM](02-concurrency-and-jvm.md#10-virtual-threads) |
| Sequenced collections | 21 | `getFirst`, `getLast`, `reversed` |
| `Math.clamp`, `StringBuilder.repeat`, `Character.isEmoji` | 21 | |
| Foreign Function and Memory API | 22 | Replaces most JNI use |
| Stream gatherers, Class-File API | 24 | |
| Scoped values | 25 | See [Concurrency and the JVM](02-concurrency-and-jvm.md#12-scoped-values) |
| Key Derivation Function API | 25 | `javax.crypto.KDF` |
| Structured concurrency | preview (25) | |
| Stable values | preview (25) | Lazily initialized constants; renamed `LazyConstant` in 26 (still preview) |
| Vector API | incubator (25) | SIMD computations |

### Platform and tooling

| Change | Since |
|---|---|
| Module system, `jshell`, `jlink`, six-month release cadence | 9 |
| Single-file source launch; Java EE and CORBA modules removed from the JDK (`javax.xml.bind` etc. now come from Jakarta, see [Jakarta EE](10-jakarta-ee-and-quarkus.md)); Nashorn deprecated (removed in 15) | 11 |
| Strong encapsulation of JDK internals by default | 16 (17 removed the escape hatch `--illegal-access`) |
| `finalize()` deprecated for removal | 18 |
| Security Manager deprecated (17), permanently disabled | 24 |
| 32-bit x86 port removed | 25 |

JVM-level changes (G1 default, ZGC, Shenandoah, CDS/AOT cache, JFR, compact object headers) are listed in [Concurrency and the JVM](02-concurrency-and-jvm.md).

---

## 21. Legacy you will still see

Short recognition notes for code written before Java 17. Each row names the modern replacement.

| You see | What it is | Use instead |
|---|---|---|
| `Date`, `Calendar`, `GregorianCalendar`, `SimpleDateFormat`, `TimeZone` | Pre-Java 8 date API; mutable, `SimpleDateFormat` not thread-safe, months 0-based | `java.time` (section 18) |
| `java.sql.Date`, `java.sql.Timestamp` in domain code | JDBC types leaking into the model | `LocalDate`, `Instant`, `OffsetDateTime` |
| `Vector`, `Hashtable`, `Stack`, `Enumeration` | Java 1.0 synchronized collections | `ArrayList`, `HashMap`, `ArrayDeque`, `Iterator`; concurrent collections if shared |
| `Collections.unmodifiableList(new ArrayList<>(Arrays.asList(a, b)))` | Pre-Java 9 immutable list | `List.of(a, b)` |
| `new Integer(5)`, `new Boolean(true)`, `new Double(x)` | Deprecated-for-removal wrapper constructors | `Integer.valueOf(5)`, autoboxing |
| Raw types: `List list = new ArrayList();` | Pre-generics code | `List<String> list = new ArrayList<>();` |
| Anonymous inner classes for `Runnable`, `Comparator`, listeners | Pre-lambda style | Lambdas and method references |
| `for (int i = 0; i < list.size(); i++)` + manual accumulation | Imperative loops | For-each, `removeIf`, streams where clearer |
| Long `if (o instanceof A) { A a = (A) o; ... } else if ...` chains, visitor pattern | Type dispatch | Sealed types + pattern matching `switch` |
| JavaBeans with getters/setters/equals/hashCode for plain data; Lombok `@Value` / `@Data` | Hand-written or generated data carriers | Records |
| Constant interfaces / `public static final int STATUS_NEW = 0;` | "int enum" pattern | `enum` |
| `switch` with `case X:` and `break` | Statement form with fall-through | Arrow-form switch expressions |
| `java.io.File`, `FileInputStream`, `FileReader` (platform charset) | Java 1.0 file I/O | `Path`, `Files`, `Files.newBufferedReader` |
| `try { ... } finally { if (in != null) in.close(); }` | Manual resource handling | try-with-resources |
| `StringBuffer` | Synchronized builder | `StringBuilder` |
| `HttpURLConnection` | Old HTTP client | `HttpClient` (11), or the framework's client |
| Guava `Optional`, `Preconditions`, `ImmutableList`; Apache Commons `StringUtils.isBlank` | Libraries that filled JDK gaps | `java.util.Optional`, `Objects.requireNonNull`, `List.of`, `String.isBlank` (Guava is still useful for other things) |
| `finalize()` overrides | Cleanup hook, deprecated for removal | try-with-resources; `java.lang.ref.Cleaner` as a safety net |
| `javax.xml.bind` (JAXB), `javax.annotation`, `javax.activation` imports | Java EE modules removed from the JDK in 11 | `jakarta.*` dependencies ([Jakarta EE](10-jakarta-ee-and-quarkus.md)) |
| `Object.clone()` / `Cloneable` | Broken-by-design copying protocol | Copy constructors or static factories |
| `java.io.Serializable` on everything, `ObjectInputStream` | Java serialization | JSON/Protobuf; records if you must serialize (safer deserialization via the canonical constructor) |

---

## 22. Best practices

1. **Target the latest LTS** for applications; compile with `--release` matching your minimum runtime for libraries.
2. **Make data immutable by default**: records for data, `final` fields, `List.of`/`copyOf` for collections.
3. **Model closed sets explicitly**: enums for constant sets, sealed interfaces + records for variants, exhaustive `switch` without `default` so the compiler catches new cases.
4. **Program to interfaces** in declarations (`List`, `Map`), choose implementations at construction.
5. **Prefer composition** over inheritance; make classes `final` unless designed for extension.
6. **Validate at construction** (compact constructors, `Objects.requireNonNull`) so invalid objects never exist.
7. **Never return `null` collections**; return empty ones. Use `Optional` only as a return type for "may be absent".
8. **Use `BigDecimal` from strings for money**, `compareTo` for equality, explicit `RoundingMode`.
9. **Use `Instant` for timestamps**, `LocalDate` for dates, inject a `Clock`.
10. **Keep streams readable**: short pipelines, named helper methods, no side effects. Fall back to a loop when it is clearer.
11. **Close every resource** with try-with-resources, including `Files.lines`/`list`/`walk` streams.
12. **Use unchecked exceptions for application errors**, always chain causes, never swallow.
13. **Use `var` where the type is obvious**, explicit types where they inform the reader.
14. **Avoid preview features in production**; they can change between releases.
15. **Let the compiler help**: `@Override`, `-Xlint:all -Werror` in CI, static analysis (Error Prone, SpotBugs) and a formatter.

---

## 23. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Comparing strings or wrappers with `==` | Works in tests (interned literals, cached `Integer`s up to 127), fails in production | `equals()`, `Objects.equals()`, or unbox |
| Overriding `equals` without `hashCode` | Objects "disappear" from `HashSet`/`HashMap` | Override both, or use a record |
| Mutating a field used in `hashCode` while the object is in a `HashSet` | `contains` returns false, duplicates appear | Immutable keys |
| `double` for money | `0.1 + 0.2 != 0.3`, cents lost in totals | `BigDecimal` (from `String`) or `long` cents |
| `new BigDecimal(0.1)` | Value is `0.1000000000000000055511151231257827...` | `new BigDecimal("0.1")` or `BigDecimal.valueOf(0.1)` |
| `BigDecimal.equals` on values with different scale | `2.0` not equal to `2.00` | `compareTo(...) == 0`; normalize scale |
| `BigDecimal.divide` without scale | `ArithmeticException: Non-terminating decimal expansion` | `divide(x, scale, RoundingMode.HALF_EVEN)` |
| Integer overflow | Negative totals, wrong comparisons (`a - b` in comparators) | `long`, `Math.addExact`, `Integer.compare` |
| Unboxing a `null` wrapper | `NullPointerException` on an innocent-looking line | Primitives where null is impossible, explicit null handling otherwise |
| `List.of(...)` / `Map.of(...)` with `null` | `NullPointerException` at creation or on `contains(null)` | Filter nulls, or use `ArrayList`/`HashMap` |
| Mutating `List.of`, `toList()`, `Arrays.asList` results | `UnsupportedOperationException` | Copy into `new ArrayList<>(...)` |
| Removing from a list inside a for-each loop | `ConcurrentModificationException` | `removeIf` or `Iterator.remove()` |
| `list.remove(1)` on `List<Integer>` | Removes the element at index 1, not the value 1 | `list.remove(Integer.valueOf(1))` |
| `Collectors.toMap` with duplicate keys or null values | `IllegalStateException: Duplicate key` / NPE | Pass a merge function; filter nulls; or `groupingBy` |
| Reusing a stream | `IllegalStateException: stream has already been operated upon or closed` | Create a new stream from the source |
| Not closing `Files.lines`/`list`/`walk` | "Too many open files", locked files on Windows | try-with-resources |
| Side effects inside `map`/`filter`/`peek` | Missing or duplicated effects (laziness, short-circuiting, parallelism) | Collect results; do effects in `forEach` at the end |
| `Optional.get()` without a check | `NoSuchElementException` | `orElse*`, `map`, `ifPresent` |
| `orElse(expensiveCall())` | Expensive call runs even when a value is present | `orElseGet(() -> expensiveCall())` |
| Record with a mutable `List` or array component | "Immutable" record changes; array equality by reference | `List.copyOf` in compact constructor; no arrays |
| `switch` on a non-sealed type with `default` hiding new cases | New subtype silently handled by `default` | Seal the hierarchy, remove `default` |
| Switch without `case null` | `NullPointerException` from the switch | Add `case null ->` or check before |
| Catching `Exception` and ignoring it | Failures silently lost, hours of debugging | Handle, log with the exception, or rethrow wrapped |
| Catching `InterruptedException` and continuing | Thread ignores shutdown/cancellation | Rethrow, or `Thread.currentThread().interrupt()` |
| `LocalDateTime` for timestamps | Times shift by hours across servers/DST | `Instant` / `OffsetDateTime` |
| `YYYY` in date patterns | Wrong year in the last days of December | `yyyy` or `uuuu` |
| `SimpleDateFormat` in a static field | Garbled dates under concurrency | `DateTimeFormatter` (thread-safe) |
| Calling an overridable method from a constructor | Subclass sees uninitialized (null/0) fields | Make it `private`/`final` or restructure |
| Non-static inner class holding a big outer object | Memory leak (inner object keeps outer alive) | `static` nested class |
| `String.split` with a regex metacharacter (`"."`, `"|"`) | Empty array or wrong pieces | `split("\\.")` or `Pattern.quote(".")` |
| Platform-dependent charset on old JDKs | Mojibake when moving between Windows and Linux | Pass `StandardCharsets.UTF_8` explicitly |
| `instanceof` / casts with generics (`List<String>`) | Compile error or unchecked warning, `ClassCastException` later | `List<?>`, type tokens, or redesign |

---

## 24. Cheat sheet

```java
// --- Data types ---------------------------------------------------------------
public record OrderItem(String sku, int quantity, BigDecimal unitPrice) {
    public OrderItem { if (quantity <= 0) throw new IllegalArgumentException("quantity"); }
    public BigDecimal lineTotal() { return unitPrice.multiply(BigDecimal.valueOf(quantity)); }
}
public enum OrderStatus { NEW, PAID, SHIPPED, CANCELLED }
public sealed interface Result<T> permits Ok, Err {}
public record Ok<T>(T value) implements Result<T> {}
public record Err<T>(String message) implements Result<T> {}

// --- Pattern matching ---------------------------------------------------------
String msg = switch (result) {
    case Ok<String>(var v) when v.isEmpty() -> "empty";
    case Ok<String>(var v) -> "ok " + v;
    case Err<String>(var m) -> "error " + m;
};
if (obj instanceof Order o && o.status() == OrderStatus.PAID) ship(o);

// --- Strings ------------------------------------------------------------------
var sql = """
        SELECT * FROM orders WHERE id = ?
        """;
"%s x %d".formatted(sku, qty);  s.isBlank();  s.strip();  String.join(",", list);

// --- Collections --------------------------------------------------------------
List<String> l = List.of("a", "b");          var mutable = new ArrayList<>(l);
Map<String, Integer> m = new HashMap<>();    m.merge(key, 1, Integer::sum);
map.computeIfAbsent(k, x -> new ArrayList<>()).add(v);
list.getFirst(); list.getLast(); list.reversed();          // Java 21
list.removeIf(String::isBlank);
list.sort(Comparator.comparing(Order::createdAt).reversed());

// --- Streams ------------------------------------------------------------------
var paidTotals = orders.stream()
        .filter(o -> o.status() == OrderStatus.PAID)
        .collect(Collectors.groupingBy(Order::customerId,
                Collectors.reducing(BigDecimal.ZERO, Order::total, BigDecimal::add)));
var skus = orders.stream().flatMap(o -> o.items().stream()).map(OrderItem::sku).distinct().toList();
var batches = ids.stream().gather(Gatherers.windowFixed(100)).toList();   // Java 24

// --- Optional -----------------------------------------------------------------
String name = repo.findById(id).map(Customer::name).orElse("unknown");
Customer c = repo.findById(id).orElseThrow(() -> new NotFoundException(id));

// --- Exceptions and resources -------------------------------------------------
try (var lines = Files.lines(path)) {
    return lines.filter(l -> !l.isBlank()).count();
} catch (IOException e) {
    throw new UncheckedIOException("cannot read " + path, e);
}

// --- Files --------------------------------------------------------------------
String text = Files.readString(Path.of("in.txt"));
Files.writeString(Path.of("out.txt"), text, StandardOpenOption.CREATE, StandardOpenOption.TRUNCATE_EXISTING);
Files.createDirectories(Path.of("out/dir"));

// --- Time ---------------------------------------------------------------------
Instant now = Instant.now(clock);
LocalDate due = LocalDate.now(clock).plusDays(30);
String shown = now.atZone(ZoneId.of("Europe/Rome")).format(DateTimeFormatter.ofPattern("dd/MM/uuuu HH:mm"));
long days = ChronoUnit.DAYS.between(start, end);
```

| Task | Tool |
|---|---|
| Plain data carrier / DTO / value object | `record` with compact constructor |
| Fixed set of constants | `enum` (+ `EnumSet`, `EnumMap`) |
| Closed set of variants | `sealed interface` + records + exhaustive `switch` |
| Type test and extract | `instanceof` pattern, record pattern, `switch` pattern |
| Multi-line string | Text block `"""` + `formatted()` |
| Immutable collection | `List.of`, `Set.of`, `Map.of`, `List.copyOf`, `stream.toList()` |
| Ordered map / LRU cache | `LinkedHashMap` |
| Sorted map with range queries | `TreeMap` |
| First/last element | `getFirst()` / `getLast()` (Java 21) |
| Count/group/sum | `Collectors.groupingBy` + `counting()` / `summingInt` / `reducing` |
| Split into two groups | `Collectors.partitioningBy` |
| Batches / sliding windows | `Gatherers.windowFixed` / `windowSliding` (Java 24) |
| Bounded concurrent mapping in a stream | `Gatherers.mapConcurrent(n, fn)` (Java 24) |
| "Maybe" return value | `Optional<T>` |
| Money | `BigDecimal` from `String`, `RoundingMode.HALF_EVEN` |
| Timestamp / date / display time | `Instant` / `LocalDate` / `ZonedDateTime` |
| Elapsed time / calendar amount | `Duration` / `Period` |
| Read small file / big file | `Files.readString` / `Files.lines` in try-with-resources |
| Recursive directory scan | `Files.walk` / `Files.find` |
| Atomic file replace | Write temp file + `Files.move(..., ATOMIC_MOVE)` |
| Quick script | `java Script.java` with compact source file (Java 25) |
| HTTP call without a framework | `java.net.http.HttpClient` |

---

## 25. Official references

- [Java SE 25 documentation (Oracle)](https://docs.oracle.com/en/java/javase/25/)
- [Java SE 25 API specification (Javadoc)](https://docs.oracle.com/en/java/javase/25/docs/api/index.html)
- [Java Language and VM specifications (JLS, JVMS)](https://docs.oracle.com/javase/specs/)
- [Learn Java (dev.java)](https://dev.java/learn/)
- [JDK 25 project page: features and schedule (OpenJDK)](https://openjdk.org/projects/jdk/25/)
- [JEP index (OpenJDK)](https://openjdk.org/jeps/0)
- [JEP 395: Records](https://openjdk.org/jeps/395)
- [JEP 409: Sealed Classes](https://openjdk.org/jeps/409)
- [JEP 441: Pattern Matching for switch](https://openjdk.org/jeps/441)
- [JEP 440: Record Patterns](https://openjdk.org/jeps/440)
- [JEP 456: Unnamed Variables & Patterns](https://openjdk.org/jeps/456)
- [JEP 378: Text Blocks](https://openjdk.org/jeps/378)
- [JEP 431: Sequenced Collections](https://openjdk.org/jeps/431)
- [JEP 485: Stream Gatherers](https://openjdk.org/jeps/485)
- [JEP 511: Module Import Declarations](https://openjdk.org/jeps/511)
- [JEP 512: Compact Source Files and Instance Main Methods](https://openjdk.org/jeps/512)
- [JEP 513: Flexible Constructor Bodies](https://openjdk.org/jeps/513)
- [JEP 507: Primitive Types in Patterns, instanceof, and switch (Third Preview)](https://openjdk.org/jeps/507)
- [JEP 400: UTF-8 by Default](https://openjdk.org/jeps/400)
