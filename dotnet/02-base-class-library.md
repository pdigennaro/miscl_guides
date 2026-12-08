# The .NET Base Class Library: Collections, LINQ, Text, Time, JSON, Files and More

The *base class library* (BCL) is the set of types that ships with every .NET installation: collections, LINQ, strings and text, numbers, dates and times, JSON, files and streams, compression, regular expressions, reflection, cryptography and much more. You do not install any package to use them. Knowing the BCL well is what separates C# code that is short and correct from code that reinvents (and gets wrong) things the platform already does.

This guide is a working reference for the parts of the BCL you use every day, with many runnable examples. It assumes you know the C# language from [guide 01](01-csharp-language.md). Asynchronous APIs (`Task`, channels, concurrent collections) are in [guide 03](03-async-and-concurrency.md); `HttpClient` is in [guide 07](07-aspnet-core.md); `Span<T>`, memory pooling, SIMD and the garbage collector in depth are in [guide 10](10-performance-and-low-level.md).

The baseline is **.NET 11** (SDK 11.0.100). APIs that are new in .NET 10 (the current LTS) or .NET 11 are marked, so you know what you can use on .NET 10.

> **Every example was run.** Each example file starts with a `// file:` comment, and the `console` block after it shows the real command and its real output, produced with the .NET 11.0.100 SDK on Linux. Most examples are single-file apps that you run with `dotnet run file.cs`. Outputs that depend on the current time, random values or the machine are avoided or masked.

---

## Table of Contents

1. [The BCL at a glance](#1-the-bcl-at-a-glance)
2. [Collections](#2-collections)
3. [Immutable, frozen and read-only collections](#3-immutable-frozen-and-read-only-collections)
4. [Equality, comparison and choosing a collection](#4-equality-comparison-and-choosing-a-collection)
5. [LINQ fundamentals and deferred execution](#5-linq-fundamentals-and-deferred-execution)
6. [LINQ operators by category](#6-linq-operators-by-category)
7. [LINQ query syntax, custom operators and performance](#7-linq-query-syntax-custom-operators-and-performance)
8. [Strings and text](#8-strings-and-text)
9. [Formatting and parsing](#9-formatting-and-parsing)
10. [Globalization and cultures](#10-globalization-and-cultures)
11. [Dates and times](#11-dates-and-times)
12. [Numbers and math](#12-numbers-and-math)
13. [Random numbers and GUIDs](#13-random-numbers-and-guids)
14. [System.Text.Json](#14-systemtextjson)
15. [Files, directories and paths](#15-files-directories-and-paths)
16. [Streams, readers and writers](#16-streams-readers-and-writers)
17. [Compression and archives](#17-compression-and-archives)
18. [Regular expressions](#18-regular-expressions)
19. [Span&lt;T&gt; and Memory&lt;T&gt; basics](#19-spant-and-memoryt-basics)
20. [Reflection and attributes](#20-reflection-and-attributes)
21. [Environment and processes](#21-environment-and-processes)
22. [Cryptography basics](#22-cryptography-basics)
23. [Uri and HTTP](#23-uri-and-http)
24. [Lazy&lt;T&gt;, weak references and disposal patterns](#24-lazyt-weak-references-and-disposal-patterns)
25. [The garbage collector in brief](#25-the-garbage-collector-in-brief)
26. [What is new in .NET 10 and .NET 11](#26-what-is-new-in-net-10-and-net-11)
27. [Legacy you will still see](#27-legacy-you-will-still-see)
28. [Common pitfalls](#28-common-pitfalls)
29. [Cheat sheet](#29-cheat-sheet)
30. [Official references](#30-official-references)

---

## 1. The BCL at a glance

| Namespace | What is in it | Section |
|---|---|---|
| `System` | Primitive types, `String`, `Math`, `DateTime`, `Guid`, `Random`, `Span<T>`, `Lazy<T>`, `Environment`, `Uri` | many |
| `System.Collections.Generic` | `List<T>`, `Dictionary<TKey,TValue>`, `HashSet<T>`, `Queue<T>`, `PriorityQueue`, ... | [2](#2-collections) |
| `System.Collections.Immutable`, `System.Collections.Frozen` | Immutable and frozen collections | [3](#3-immutable-frozen-and-read-only-collections) |
| `System.Collections.Concurrent` | Thread-safe collections | [guide 03](03-async-and-concurrency.md) |
| `System.Linq` | LINQ to objects | [5](#5-linq-fundamentals-and-deferred-execution)–[7](#7-linq-query-syntax-custom-operators-and-performance) |
| `System.Text` | `StringBuilder`, `Encoding`, `Rune`, `CompositeFormat` | [8](#8-strings-and-text) |
| `System.Globalization` | `CultureInfo`, `NumberStyles`, `CompareInfo`, `ISOWeek` | [10](#10-globalization-and-cultures) |
| `System.Numerics` | `BigInteger`, `Complex`, generic math interfaces, `Vector<T>` | [12](#12-numbers-and-math) |
| `System.Text.Json` | JSON serializer, DOM (`JsonNode`, `JsonDocument`), reader/writer | [14](#14-systemtextjson) |
| `System.IO` | Files, directories, paths, streams, readers/writers | [15](#15-files-directories-and-paths), [16](#16-streams-readers-and-writers) |
| `System.IO.Compression` | GZip, Brotli, ZLib, Zstandard, ZIP | [17](#17-compression-and-archives) |
| `System.Text.RegularExpressions` | `Regex`, source-generated regex | [18](#18-regular-expressions) |
| `System.Reflection` | Types, members and attributes at run time | [20](#20-reflection-and-attributes) |
| `System.Diagnostics` | `Process`, `Stopwatch`, `Debug`, `Activity` | [21](#21-environment-and-processes) |
| `System.Security.Cryptography` | Hashing, HMAC, AES, RSA, random numbers | [22](#22-cryptography-basics) |
| `System.Net.Http` | `HttpClient` | [guide 07](07-aspnet-core.md) |
| `System.Threading`, `System.Threading.Tasks` | Tasks, locks, timers, channels | [guide 03](03-async-and-concurrency.md) |

The API browser at https://learn.microsoft.com/dotnet/api/ shows every type with an "Applies to" table listing the .NET versions where it exists. Check it before using a brand-new API in code that must also run on .NET 10.

---

## 2. Collections

All general-purpose collections live in `System.Collections.Generic` and are generic, so they store values without boxing. None of them is thread-safe for writes; use the concurrent collections ([guide 03](03-async-and-concurrency.md)) or a lock when several threads modify a collection.

### The interface hierarchy

Knowing the interfaces helps you choose parameter and return types:

| Interface | Adds | Implemented by |
|---|---|---|
| `IEnumerable<T>` | `GetEnumerator()`: can be iterated with `foreach` and LINQ | Everything |
| `IReadOnlyCollection<T>` | `Count` | Most collections |
| `IReadOnlyList<T>` | Indexer `[int]` (read) | `List<T>`, arrays, `ImmutableArray<T>` |
| `IReadOnlyDictionary<TKey,TValue>` | Key lookup (read) | `Dictionary`, `FrozenDictionary`, ... |
| `IReadOnlySet<T>` | Set queries (`Contains`, `IsSubsetOf`) | `HashSet<T>`, `SortedSet<T>`, `FrozenSet<T>` |
| `ICollection<T>` | `Add`, `Remove`, `Clear`, `Contains`, `Count` | Mutable collections |
| `IList<T>` | Indexer, `Insert`, `RemoveAt`, `IndexOf` | `List<T>`, arrays (but they throw on `Add`) |
| `IDictionary<TKey,TValue>` | Key-based add, remove, lookup | `Dictionary`, `SortedDictionary`, ... |
| `ISet<T>` | Set operations (`UnionWith`, ...) | `HashSet<T>`, `SortedSet<T>` |

Guideline: **accept** the most general interface you need (`IEnumerable<T>` if you only iterate, `IReadOnlyList<T>` if you index), and **return** a specific read-only type or interface (`IReadOnlyList<T>`) so callers cannot modify your internal state.

### List&lt;T&gt;

`List<T>` is a resizable array: O(1) access by index, amortized O(1) `Add` at the end, O(n) `Insert`/`Remove` in the middle. It is the default collection.

```csharp
// file: lists.cs
List<string> names = ["Cid", "Ann", "Bob"];
names.Add("Dee");
names.Insert(0, "Eve");                       // O(n): shifts everything
names.AddRange(["Fay", "Gus"]);
Console.WriteLine($"{string.Join(",", names)} (Count {names.Count}, Capacity {names.Capacity})");

names.Remove("Bob");                          // first occurrence, O(n)
names.RemoveAt(0);
names.RemoveAll(n => n.StartsWith('G'));
Console.WriteLine(string.Join(",", names));

Console.WriteLine($"IndexOf Dee: {names.IndexOf("Dee")}, Contains Ann: {names.Contains("Ann")}");
Console.WriteLine($"Find: {names.Find(n => n.Length == 3 && n[0] > 'C')}, Exists: {names.Exists(n => n == "Zed")}");

names.Sort();                                 // in place, uses Comparer<string>.Default
Console.WriteLine($"sorted: {string.Join(",", names)}, BinarySearch Dee: {names.BinarySearch("Dee")}");
names.Sort((a, b) => a[^1].CompareTo(b[^1]));   // custom order: by last letter
Console.WriteLine($"by last letter: {string.Join(",", names)}");
names.Reverse();
Console.WriteLine($"reversed: {string.Join(",", names)}");

var slice = names.GetRange(1, 2);             // copy of a range
var lastTwo = names[^2..];                    // ranges also work on List<T> (C# 12 / .NET 8)
Console.WriteLine($"{string.Join(",", slice)} | {string.Join(",", lastTwo)}");

var big = new List<int>(capacity: 10_000);    // pre-size when you know the count
Console.WriteLine($"capacity {big.Capacity}, count {big.Count}");
```

```console
$ dotnet run lists.cs
Eve,Cid,Ann,Bob,Dee,Fay,Gus (Count 7, Capacity 12)
Cid,Ann,Dee,Fay
IndexOf Dee: 2, Contains Ann: True
Find: Dee, Exists: False
sorted: Ann,Cid,Dee,Fay, BinarySearch Dee: 2
by last letter: Cid,Dee,Ann,Fay
reversed: Fay,Ann,Dee,Cid
Ann,Dee | Dee,Cid
capacity 10000, count 0
```

When the list grows past its capacity, it allocates an array twice as large and copies. Pre-sizing with a capacity avoids repeated copies when you know the size. `TrimExcess()` shrinks it again.

### Dictionary&lt;TKey, TValue&gt;

A hash table: average O(1) lookup, insert and remove by key. Keys must be unique and must have a stable `GetHashCode`.

```csharp
// file: dictionaries.cs
var stock = new Dictionary<string, int>
{
    ["apple"] = 10,
    ["pear"] = 0,
};
stock["banana"] = 5;                          // add or overwrite
stock.Add("kiwi", 3);                         // add; throws if the key exists
Console.WriteLine($"TryAdd kiwi again: {stock.TryAdd("kiwi", 99)}");

try { stock.Add("apple", 1); }
catch (ArgumentException e) { Console.WriteLine(e.Message); }

try { Console.WriteLine(stock["mango"]); }
catch (KeyNotFoundException e) { Console.WriteLine(e.Message); }

// The right way to read a key that may be missing
if (stock.TryGetValue("banana", out var bananas)) Console.WriteLine($"bananas: {bananas}");
Console.WriteLine($"mango or 0: {stock.GetValueOrDefault("mango")}, or -1: {stock.GetValueOrDefault("mango", -1)}");

// Update based on the current value
stock["apple"] = stock.GetValueOrDefault("apple") + 1;
Console.WriteLine($"ContainsKey pear: {stock.ContainsKey("pear")}, Remove pear: {stock.Remove("pear", out var removed)} (was {removed})");

foreach (var (fruit, count) in stock)          // KeyValuePair deconstruction
    Console.Write($"{fruit}={count} ");
Console.WriteLine();
Console.WriteLine($"Keys: {string.Join(",", stock.Keys)} | Values sum: {stock.Values.Sum()}");

// Case-insensitive keys: pass a comparer
var headers = new Dictionary<string, string>(StringComparer.OrdinalIgnoreCase) { ["Content-Type"] = "text/plain" };
Console.WriteLine(headers["content-type"]);
```

```console
$ dotnet run dictionaries.cs
TryAdd kiwi again: False
An item with the same key has already been added. Key: apple
The given key 'mango' was not present in the dictionary.
bananas: 5
mango or 0: 0, or -1: -1
ContainsKey pear: True, Remove pear: True (was 0)
apple=11 banana=5 kiwi=3
Keys: apple,banana,kiwi | Values sum: 19
text/plain
```

The enumeration order of a `Dictionary` is **not defined**. In practice it is insertion order until you remove items, which tempts people to rely on it; don't. Use `SortedDictionary` for key order or `OrderedDictionary<TKey,TValue>` (.NET 9) for insertion order.

Counting and grouping into a dictionary is so common that there is a fast path: `CollectionsMarshal.GetValueRefOrAddDefault` returns a reference to the value slot, so you look up the key once instead of twice.

```csharp
// file: wordcount.cs
using System.Runtime.InteropServices;

var text = "the cat and the dog and the bird";
var counts = new Dictionary<string, int>();
foreach (var word in text.Split(' '))
{
    ref int count = ref CollectionsMarshal.GetValueRefOrAddDefault(counts, word, out _);
    count++;                                  // updates the value inside the dictionary
}
foreach (var (word, n) in counts.OrderByDescending(p => p.Value).ThenBy(p => p.Key))
    Console.WriteLine($"{word}: {n}");

// The same with LINQ (.NET 9): CountBy
Console.WriteLine(string.Join(", ", text.Split(' ').CountBy(w => w).Where(p => p.Value > 1).Select(p => $"{p.Key}={p.Value}")));
```

```console
$ dotnet run wordcount.cs
the: 3
and: 2
bird: 1
cat: 1
dog: 1
the=3, and=2
```

### HashSet&lt;T&gt; and set operations

A `HashSet<T>` stores unique elements with O(1) `Add`, `Remove` and `Contains`. `Add` returns `false` if the element was already there.

```csharp
// file: sets.cs
var a = new HashSet<int> { 1, 2, 3, 4 };
var b = new HashSet<int> { 3, 4, 5 };
Console.WriteLine($"Add 2 again: {a.Add(2)}, Contains 3: {a.Contains(3)}");

var all = new HashSet<int>(a); all.UnionWith(b);
var intersection = new HashSet<int>(a); intersection.IntersectWith(b);
var difference = new HashSet<int>(a); difference.ExceptWith(b);
var symmetric = new HashSet<int>(a); symmetric.SymmetricExceptWith(b);
Console.WriteLine($"union {Show(all)} | intersect {Show(intersection)} | except {Show(difference)} | symmetric {Show(symmetric)}");
HashSet<int> small = [3, 4];
Console.WriteLine($"small subset of a: {small.IsSubsetOf(a)}, overlaps: {a.Overlaps(b)}, set-equal: {a.SetEquals([4, 3, 2, 1])}");

// Deduplicate case-insensitively
var tags = new HashSet<string>(["C#", "c#", "dotnet", "DotNet"], StringComparer.OrdinalIgnoreCase);
Console.WriteLine($"{tags.Count} unique tags");

static string Show(IEnumerable<int> s) => "{" + string.Join(",", s.Order()) + "}";
```

```console
$ dotnet run sets.cs
Add 2 again: False, Contains 3: True
union {1,2,3,4,5} | intersect {3,4} | except {1,2} | symmetric {1,2,5}
small subset of a: True, overlaps: True, set-equal: True
2 unique tags
```

The union is stored in a variable called `all`, not `union`. In C# 15 `union` is a contextual keyword, and a statement that *starts* with it (`union.UnionWith(b);`) is parsed as a union type declaration, which produces a confusing syntax error. Rename the variable or write `@union`.

### Sorted collections

| Type | Structure | Notes |
|---|---|---|
| `SortedDictionary<TKey,TValue>` | Red-black tree | O(log n) insert/remove/lookup; good for frequent changes |
| `SortedList<TKey,TValue>` | Two sorted arrays | Less memory, index access (`Keys[i]`), O(n) inserts; good when built once |
| `SortedSet<T>` | Red-black tree | Unique sorted elements, `Min`, `Max`, `GetViewBetween` |

```csharp
// file: sorted.cs
var prices = new SortedDictionary<string, decimal> { ["pear"] = 2.5m, ["apple"] = 1.2m, ["fig"] = 4m };
prices["banana"] = 0.9m;
Console.WriteLine(string.Join(", ", prices.Select(p => $"{p.Key}:{p.Value}")));   // always key order

var list = new SortedList<int, string> { [30] = "thirty", [10] = "ten", [20] = "twenty" };
Console.WriteLine($"first key {list.Keys[0]}, value at index 2: {list.Values[2]}, IndexOfKey(20) = {list.IndexOfKey(20)}");

var scores = new SortedSet<int> { 50, 90, 70, 70, 10, 85 };
Console.WriteLine($"{string.Join(",", scores)} min {scores.Min} max {scores.Max}");
Console.WriteLine($"between 60 and 90: {string.Join(",", scores.GetViewBetween(60, 90))}");
Console.WriteLine($"descending: {string.Join(",", scores.Reverse())}");
```

```console
$ dotnet run sorted.cs
apple:1.2, banana:0.9, fig:4, pear:2.5
first key 10, value at index 2: thirty, IndexOfKey(20) = 1
10,50,70,85,90 min 10 max 90
between 60 and 90: 70,85,90
descending: 90,85,70,50,10
```

### Queue, Stack, PriorityQueue and LinkedList

```csharp
// file: queues.cs
var queue = new Queue<string>();              // FIFO
queue.Enqueue("first"); queue.Enqueue("second"); queue.Enqueue("third");
Console.WriteLine($"Peek {queue.Peek()}, Dequeue {queue.Dequeue()}, left {queue.Count}");
while (queue.TryDequeue(out var item)) Console.Write($"{item} ");
Console.WriteLine();

var stack = new Stack<int>();                 // LIFO
stack.Push(1); stack.Push(2); stack.Push(3);
Console.WriteLine($"Pop {stack.Pop()}, Peek {stack.Peek()}, as list {string.Join(",", stack)}");

// PriorityQueue<TElement, TPriority> (.NET 6): lowest priority value comes out first
var tasks = new PriorityQueue<string, int>();
tasks.Enqueue("write docs", 3);
tasks.Enqueue("fix outage", 1);
tasks.Enqueue("review PR", 2);
tasks.Enqueue("fix typo", 3);
while (tasks.TryDequeue(out var task, out var priority))
    Console.Write($"[{priority}] {task}; ");
Console.WriteLine();

// Max-heap: invert the comparer
var maxHeap = new PriorityQueue<string, int>(Comparer<int>.Create((x, y) => y.CompareTo(x)));
foreach (var (name, score) in new[] { ("Ann", 70), ("Bob", 95), ("Cid", 80) }) maxHeap.Enqueue(name, score);
Console.WriteLine($"highest score: {maxHeap.Peek()}");

// LinkedList<T>: O(1) insert/remove given a node; no index access
var linked = new LinkedList<string>(["b", "d"]);
var nodeB = linked.First!;
linked.AddFirst("a");
linked.AddAfter(nodeB, "c");
linked.AddLast("e");
linked.Remove("d");
Console.WriteLine(string.Join("->", linked));
```

```console
$ dotnet run queues.cs
Peek first, Dequeue first, left 2
second third
Pop 3, Peek 2, as list 2,1
[1] fix outage; [2] review PR; [3] fix typo; [3] write docs;
highest score: Bob
a->b->c->e
```

`PriorityQueue` is a binary heap: O(log n) enqueue and dequeue. It does **not** keep elements with equal priority in insertion order (above, which of the two priority-3 items comes first is not guaranteed in general). Add a sequence number to the priority, for example a tuple `(priority, seq)`, if you need stable ordering. `LinkedList<T>` is rarely the right choice: its nodes are separate heap objects, which is slow to traverse; use it only when you keep node references and need O(1) removal (an LRU cache, for example).

### OrderedDictionary, BitArray and friends

```csharp
// file: misccollections.cs
using System.Collections;

// OrderedDictionary<TKey,TValue> (.NET 9): keeps insertion order AND allows index access
var steps = new OrderedDictionary<string, TimeSpan>
{
    ["build"] = TimeSpan.FromSeconds(40),
    ["test"] = TimeSpan.FromSeconds(95),
};
steps.Insert(0, "restore", TimeSpan.FromSeconds(12));
Console.WriteLine(string.Join(" -> ", steps.Keys));
Console.WriteLine($"second step: {steps.GetAt(1).Key}, index of test: {steps.IndexOf("test")}");

// BitArray: compact array of bools
var flags = new BitArray(10);
flags[3] = flags[7] = true;
Console.WriteLine($"bits set: {flags.PopCount()}");     // PopCount: .NET 11

// Dictionary with a tuple key and a list value: a simple multimap
var byCity = new Dictionary<(string Country, string City), List<string>>();
void AddPerson(string country, string city, string name)
{
    if (!byCity.TryGetValue((country, city), out var people))
        byCity[(country, city)] = people = [];
    people.Add(name);
}
AddPerson("IT", "Turin", "Ann"); AddPerson("IT", "Turin", "Bob"); AddPerson("FR", "Lyon", "Cid");
foreach (var ((country, city), people) in byCity)
    Console.WriteLine($"{city} ({country}): {string.Join(", ", people)}");
```

```console
$ dotnet run misccollections.cs
restore -> build -> test
second step: build, index of test: 2
bits set: 2
Turin (IT): Ann, Bob
Lyon (FR): Cid
```

For multimaps that never change after creation, `ToLookup` (LINQ) is simpler: it returns an `ILookup<TKey, TElement>` that gives an empty sequence for unknown keys instead of throwing.

---

## 3. Immutable, frozen and read-only collections

There are three different ideas that are often confused:

| Kind | Example | Can the owner change it? | Can the receiver change it? |
|---|---|---|---|
| **Read-only view** | `list.AsReadOnly()`, `IReadOnlyList<T>` | Yes, and the view shows the changes | No (through the view) |
| **Immutable** | `ImmutableList<T>`, `ImmutableArray<T>` | No: "changes" return a new collection, sharing structure | No |
| **Frozen** (.NET 8) | `FrozenDictionary<K,V>`, `FrozenSet<T>` | No, ever | No; optimized for the fastest possible reads |

```csharp
// file: readonly.cs
using System.Collections.Immutable;
using System.Collections.ObjectModel;

var inner = new List<string> { "a", "b" };
ReadOnlyCollection<string> view = inner.AsReadOnly();
IReadOnlyList<string> asInterface = inner;     // the same list, typed as read-only
inner.Add("c");                                // the owner changes the list...
Console.WriteLine($"view sees: {string.Join(",", view)}");   // ...and the view shows it
Console.WriteLine($"cast back: {((List<string>)asInterface).Count}");  // an interface is not protection

// Immutable: every change returns a new instance
ImmutableList<string> v1 = ["a", "b"];
ImmutableList<string> v2 = v1.Add("c");
ImmutableList<string> v3 = v2.SetItem(0, "A").Remove("b");
Console.WriteLine($"v1={string.Join(",", v1)} v2={string.Join(",", v2)} v3={string.Join(",", v3)}");

// Builders: efficient batch construction
var builder = ImmutableDictionary.CreateBuilder<string, int>();
for (int i = 0; i < 3; i++) builder.Add($"k{i}", i);
ImmutableDictionary<string, int> dict = builder.ToImmutable();
Console.WriteLine($"{dict.Count} entries, k2={dict["k2"]}");

// ImmutableArray<T>: a struct wrapping an array; fastest reads, but every change copies everything
ImmutableArray<int> arr = [3, 1, 2];
ImmutableArray<int> sorted = arr.Sort();
Console.WriteLine($"{string.Join(",", arr)} -> {string.Join(",", sorted)}");
Console.WriteLine($"default ImmutableArray IsDefault: {default(ImmutableArray<int>).IsDefault}");
```

```console
$ dotnet run readonly.cs
view sees: a,b,c
cast back: 3
v1=a,b v2=a,b,c v3=A,c
3 entries, k2=2
3,1,2 -> 1,2,3
default ImmutableArray IsDefault: True
```

Use immutable collections for state that is shared between threads or kept as history (each version is a snapshot). `ImmutableList<T>` is a balanced tree, so indexing is O(log n), not O(1); prefer `ImmutableArray<T>` when you read a lot and change rarely. A `default(ImmutableArray<T>)` wraps a null array and throws on most operations; check `IsDefault` or initialize it with `[]`.

### Frozen collections (.NET 8)

`FrozenDictionary` and `FrozenSet` spend extra time at creation analyzing the keys (for strings: length, distinct character positions, case-sensitivity) to build the fastest lookup structure for exactly that data. They are ideal for lookup tables built once at startup and read millions of times.

```csharp
// file: frozen.cs
using System.Collections.Frozen;

FrozenDictionary<string, decimal> vatRates = new Dictionary<string, decimal>
{
    ["IT"] = 0.22m, ["DE"] = 0.19m, ["FR"] = 0.20m, ["ES"] = 0.21m,
}.ToFrozenDictionary(StringComparer.OrdinalIgnoreCase);

Console.WriteLine($"it: {vatRates["it"]}, contains PL: {vatRates.ContainsKey("PL")}");
Console.WriteLine(vatRates.GetType().Name);   // the implementation chosen for this data (may change between versions)

FrozenSet<string> reserved = FrozenSet.Create(StringComparer.Ordinal, "class", "struct", "record");
Console.WriteLine($"is 'record' reserved: {reserved.Contains("record")}");
```

```console
$ dotnet run frozen.cs
it: 0.22, contains PL: False
LengthBucketsFrozenDictionary`1
is 'record' reserved: True
```

---

## 4. Equality, comparison and choosing a collection

### Equality comparers

Hash-based collections (`Dictionary`, `HashSet`, `Distinct`, `GroupBy`) use an `IEqualityComparer<T>`: `Equals` plus `GetHashCode`. Sorted collections and sorting use an `IComparer<T>`: `Compare` returning negative, zero or positive. By default they use `EqualityComparer<T>.Default` and `Comparer<T>.Default`, which call `IEquatable<T>`/`IComparable<T>` on the type. Pass your own comparer to change the meaning of "equal" or "ordered" without touching the type.

```csharp
// file: comparers.cs
var people = new[] { new Person("Ann", "Smith", 30), new Person("ann", "SMITH", 31), new Person("Bob", "Jones", 25) };

// 1. Built-in string comparers
var names = new HashSet<string>(people.Select(p => p.First), StringComparer.OrdinalIgnoreCase);
Console.WriteLine($"distinct first names ignoring case: {names.Count}");

// 2. A custom IEqualityComparer: same person if the full name matches, ignoring case
var unique = people.Distinct(new FullNameComparer()).ToList();
Console.WriteLine($"distinct people: {unique.Count}");

// 3. Comparers from lambdas
var byKey = EqualityComparer<Person>.Create(p => p?.Last.ToUpperInvariant());  // .NET 11: key selector
Console.WriteLine($"distinct last names: {people.Distinct(byKey).Count()}");

var byAgeDesc = Comparer<Person>.Create((x, y) => y.Age.CompareTo(x.Age));
Console.WriteLine(string.Join(", ", people.Order(byAgeDesc).Select(p => $"{p.First} {p.Age}")));

// 4. Many LINQ operators have *By variants that take a key instead of a comparer
Console.WriteLine(string.Join(", ", people.DistinctBy(p => p.Last.ToLowerInvariant()).Select(p => p.First)));

record Person(string First, string Last, int Age);

sealed class FullNameComparer : IEqualityComparer<Person>
{
    public bool Equals(Person? x, Person? y) =>
        ReferenceEquals(x, y) ||
        (x is not null && y is not null &&
         string.Equals(x.First, y.First, StringComparison.OrdinalIgnoreCase) &&
         string.Equals(x.Last, y.Last, StringComparison.OrdinalIgnoreCase));

    public int GetHashCode(Person p) => HashCode.Combine(
        StringComparer.OrdinalIgnoreCase.GetHashCode(p.First),
        StringComparer.OrdinalIgnoreCase.GetHashCode(p.Last));
}
```

```console
$ dotnet run comparers.cs
distinct first names ignoring case: 2
distinct people: 2
distinct last names: 2
ann 31, Ann 30, Bob 25
Ann, Bob
```

The golden rule: if two objects are `Equals`, their hash codes **must** be equal. A comparer that ignores case in `Equals` but not in `GetHashCode` silently breaks dictionaries.

Never use a mutable object as a dictionary key and then change the fields that feed `GetHashCode`: the entry becomes unreachable.

### Choosing a collection

| Need | Use | Lookup | Add | Remove | Notes |
|---|---|---|---|---|---|
| Ordered list, index access, append | `List<T>` | O(1) by index, O(n) search | O(1) amortized at end | O(n) | The default |
| Fixed size, fastest access | `T[]` | O(1) | — | — | Can't grow |
| Lookup by key | `Dictionary<K,V>` | O(1) | O(1) | O(1) | Order undefined |
| Unique items, membership tests | `HashSet<T>` | O(1) | O(1) | O(1) | |
| Keys kept sorted, frequent changes | `SortedDictionary<K,V>` | O(log n) | O(log n) | O(log n) | |
| Keys sorted, built once, index access | `SortedList<K,V>` | O(log n) | O(n) | O(n) | Less memory |
| Unique sorted items, range queries | `SortedSet<T>` | O(log n) | O(log n) | O(log n) | `GetViewBetween` |
| Insertion order + key lookup | `OrderedDictionary<K,V>` | O(1) | O(1) at end | O(n) | .NET 9 |
| FIFO | `Queue<T>` | Peek O(1) | O(1) | O(1) | |
| LIFO | `Stack<T>` | Peek O(1) | O(1) | O(1) | |
| Smallest/largest first | `PriorityQueue<T,P>` | Peek O(1) | O(log n) | O(log n) | Not stable |
| Insert/remove in the middle by node | `LinkedList<T>` | O(n) | O(1) | O(1) | Rarely best |
| Built once, read very often | `FrozenDictionary`, `FrozenSet` | O(1), fastest | — | — | Slow to create |
| Shared snapshots, history | `ImmutableList/Dictionary/HashSet` | O(log n) | O(log n) | O(log n) | Structural sharing |
| Read-mostly immutable array | `ImmutableArray<T>` | O(1) | O(n) | O(n) | Struct |
| Many threads writing | `ConcurrentDictionary`, `ConcurrentQueue`, `Channel<T>` | | | | [Guide 03](03-async-and-concurrency.md) |

---

## 5. LINQ fundamentals and deferred execution

**LINQ** (Language-Integrated Query) is a set of extension methods on `IEnumerable<T>` (in `System.Linq.Enumerable`) for filtering, projecting, sorting, grouping, joining and aggregating sequences. It is the C# counterpart of Java streams, but works on any `IEnumerable<T>` directly, and every collection is one.

The same operators exist on `IQueryable<T>`, where they build an expression tree that a provider (EF Core) translates to SQL instead of running in memory ([guide 08](08-data-access-and-ef-core.md)). For `IAsyncEnumerable<T>`, .NET 10 ships `System.Linq.AsyncEnumerable` in the box ([guide 03](03-async-and-concurrency.md)).

The examples in the LINQ sections use this small data set from the orders domain:

```csharp
// file: linq/Data.cs
public enum OrderStatus { New, Paid, Shipped, Cancelled }
public record Customer(int Id, string Name, string Country);
public record OrderLine(string Sku, int Quantity, decimal UnitPrice)
{
    public decimal Total => Quantity * UnitPrice;
}
public record Order(int Id, int CustomerId, OrderStatus Status, DateOnly Date, List<OrderLine> Lines)
{
    public decimal Total => Lines.Sum(l => l.Total);
}

public static class Data
{
    public static readonly List<Customer> Customers =
    [
        new(1, "Ann", "IT"), new(2, "Bob", "DE"), new(3, "Cid", "IT"), new(4, "Dee", "FR"),
    ];

    public static readonly List<Order> Orders =
    [
        new(101, 1, OrderStatus.Paid,      new(2026, 11, 2),  [new("BOOK", 2, 12.5m), new("PEN", 10, 1.2m)]),
        new(102, 2, OrderStatus.Shipped,   new(2026, 11, 5),  [new("LAMP", 1, 45m)]),
        new(103, 1, OrderStatus.New,       new(2026, 11, 20), [new("BOOK", 1, 12.5m)]),
        new(104, 3, OrderStatus.Cancelled, new(2026, 12, 1),  [new("DESK", 1, 220m)]),
        new(105, 2, OrderStatus.Paid,      new(2026, 12, 3),  [new("PEN", 5, 1.2m), new("LAMP", 2, 45m)]),
        new(106, 1, OrderStatus.Shipped,   new(2026, 12, 4),  [new("DESK", 1, 220m), new("BOOK", 3, 12.5m)]),
    ];
}
```

Each LINQ example is a file-based app in the same `linq/` folder that pulls in `Data.cs` with the `#:include` directive (new in .NET 11 and SDK 10.0.300). A multi-file file-based app should start its entry file with a shebang line (`#!/usr/bin/env dotnet`) so tools can tell it apart from the included files; analyzer CA2266 warns otherwise. In this guide the first line of every file is the `// file:` marker, so the examples suppress CA2266 instead.

### Query operators, deferred execution and streaming

```csharp
// file: linq/basics.cs
#:include Data.cs
#:property NoWarn=$(NoWarn);CA2266

// Method syntax: chain extension methods with lambdas
var bigPaid = Data.Orders
    .Where(o => o.Status == OrderStatus.Paid)
    .Where(o => o.Total > 20)
    .OrderByDescending(o => o.Total)
    .Select(o => new { o.Id, o.Total });

foreach (var o in bigPaid)
    Console.WriteLine($"order {o.Id}: {o.Total}");

// Deferred execution: the query is a recipe, not a result
var numbers = new List<int> { 1, 2, 3 };
var doubled = numbers.Select(n =>
{
    Console.Write($"[select {n}] ");
    return n * 2;
});
Console.WriteLine("query defined, nothing ran");
numbers.Add(4);                                    // the query sees later changes
Console.WriteLine($"sum = {doubled.Sum()}");
Console.WriteLine($"count = {doubled.Count()}");   // runs AGAIN: the lambda prints again

// Materialize once with ToList/ToArray when you need the results more than once
var snapshot = doubled.ToList();
Console.WriteLine();
Console.WriteLine($"snapshot: {string.Join(",", snapshot)}");
```

```console
$ cd linq
$ dotnet run basics.cs
order 105: 96.0
order 101: 37.0
query defined, nothing ran
[select 1] [select 2] [select 3] [select 4] sum = 20
[select 1] [select 2] [select 3] [select 4] count = 4
[select 1] [select 2] [select 3] [select 4]
snapshot: 2,4,6,8
```

Most operators are **deferred** and **streaming**: they do nothing when called, and when enumerated they pull one element at a time from the source. Some operators must see the whole input before producing the first result (`OrderBy`, `GroupBy`, `Reverse`, `Distinct` partially); they are deferred but *buffering*. Operators that return a single value or a collection (`Count`, `Sum`, `First`, `ToList`, `ToDictionary`, `Any`) execute **immediately**.

| Execution | Operators |
|---|---|
| Deferred, streaming | `Where`, `Select`, `SelectMany`, `Take`, `Skip`, `TakeWhile`, `Concat`, `Zip`, `Chunk`, `Index`, `Cast`, `OfType`, `Append`, `Distinct` (yields as it goes) |
| Deferred, buffering | `OrderBy`, `ThenBy`, `Order`, `Reverse`, `GroupBy`, `Join` (inner side), `Except`, `Intersect`, `Shuffle`, `CountBy`, `AggregateBy` |
| Immediate | `ToList`, `ToArray`, `ToDictionary`, `ToHashSet`, `ToLookup`, `Count`, `Sum`, `Min`, `Max`, `Average`, `Aggregate`, `First`, `Single`, `Last`, `ElementAt`, `Any`, `All`, `Contains`, `SequenceEqual` |

Two consequences: a query over a collection reflects the collection at **enumeration** time, and enumerating a query twice runs it twice (expensive or even wrong if the source is a database or a network stream). Exceptions also happen at enumeration time, not where the query is written.

---

## 6. LINQ operators by category

### Filtering and projection

```csharp
// file: linq/projection.cs
#:include Data.cs
#:property NoWarn=$(NoWarn);CA2266

// Where with the element index
var everyOther = Data.Customers.Where((c, i) => i % 2 == 0).Select(c => c.Name);
Console.WriteLine($"Where with index: {string.Join(",", everyOther)}");

// Select into a tuple, an anonymous type or a record
var summaries = Data.Orders.Select(o => (o.Id, Lines: o.Lines.Count, o.Total));
Console.WriteLine($"Select tuple: {string.Join(" ", summaries)}");

// SelectMany flattens: one order -> many lines
var allSkus = Data.Orders.SelectMany(o => o.Lines).Select(l => l.Sku).Distinct();
Console.WriteLine($"SelectMany: {string.Join(",", allSkus)}");

// SelectMany with a result selector keeps the parent
var lineInfo = Data.Orders.SelectMany(o => o.Lines, (o, l) => $"{o.Id}:{l.Sku}").Take(4);
Console.WriteLine($"SelectMany + parent: {string.Join(" ", lineInfo)}");

// OfType filters by type; Cast converts (and throws on mismatch)
object[] mixed = [1, "two", 3, null!, 4.5, 5];
Console.WriteLine($"OfType<int>: {string.Join(",", mixed.OfType<int>())}");

// Index (.NET 9): pairs each element with its position
foreach (var (index, customer) in Data.Customers.Index().Take(2))
    Console.WriteLine($"Index: #{index} {customer.Name}");

// Zip pairs two (or three) sequences element by element
string[] labels = ["gold", "silver", "bronze"];
var podium = labels.Zip(Data.Customers.Select(c => c.Name));
Console.WriteLine($"Zip: {string.Join(" ", podium)}");
```

```console
$ cd linq
$ dotnet run projection.cs
Where with index: Ann,Cid
Select tuple: (101, 2, 37.0) (102, 1, 45) (103, 1, 12.5) (104, 1, 220) (105, 2, 96.0) (106, 2, 257.5)
SelectMany: BOOK,PEN,LAMP,DESK
SelectMany + parent: 101:BOOK 101:PEN 102:LAMP 103:BOOK
OfType<int>: 1,3,5
Index: #0 Ann
Index: #1 Bob
Zip: (gold, Ann) (silver, Bob) (bronze, Cid)
```

### Ordering

```csharp
// file: linq/ordering.cs
#:include Data.cs
#:property NoWarn=$(NoWarn);CA2266

var byCountryThenName = Data.Customers.OrderBy(c => c.Country).ThenByDescending(c => c.Name);
Console.WriteLine(string.Join(" ", byCountryThenName.Select(c => $"{c.Country}/{c.Name}")));

// Order / OrderDescending (.NET 7): sort by the element itself
int[] numbers = [5, 3, 9, 1];
Console.WriteLine($"{string.Join(",", numbers.Order())} | {string.Join(",", numbers.OrderDescending())}");

// Sorting strings: pass a comparer to control case and culture
string[] words = ["banana", "Apple", "cherry", "apple", "Banana"];
Console.WriteLine($"ordinal:          {string.Join(",", words.Order(StringComparer.Ordinal))}");
Console.WriteLine($"ordinal, no case: {string.Join(",", words.Order(StringComparer.OrdinalIgnoreCase))}");

// OrderBy is a STABLE sort: equal keys keep their original order
var stable = Data.Orders.OrderBy(o => o.Status).Select(o => $"{o.Status}:{o.Id}");
Console.WriteLine(string.Join(" ", stable));

// Reverse and Shuffle (.NET 10). Shuffle is random, so only the count is printed here.
Console.WriteLine($"{string.Join(",", numbers.Reverse())} | shuffled count {numbers.Shuffle().Count()}");
```

Note the ordinal order: every uppercase letter sorts before every lowercase letter, because ordinal comparison compares UTF-16 code values. With `OrdinalIgnoreCase`, "Apple"/"apple" and "banana"/"Banana" compare equal and keep their original relative order (the sort is stable). For text shown to people, use a culture-aware comparer ([section 10](#10-globalization-and-cultures)).

```console
$ cd linq
$ dotnet run ordering.cs
DE/Bob FR/Dee IT/Cid IT/Ann
1,3,5,9 | 9,5,3,1
ordinal:          Apple,Banana,apple,banana,cherry
ordinal, no case: Apple,apple,banana,Banana,cherry
New:103 Paid:101 Paid:105 Shipped:102 Shipped:106 Cancelled:104
1,9,3,5 | shuffled count 4
```

`OrderBy` returns an `IOrderedEnumerable<T>`; only that type has `ThenBy`, so a second `OrderBy` would *replace* the first sort instead of refining it (a common bug). `List<T>.Sort` sorts in place and is **not** stable; LINQ's `OrderBy` creates a new sequence and **is** stable.

### Element operators, quantifiers and partitioning

```csharp
// file: linq/elements.cs
#:include Data.cs
#:property NoWarn=$(NoWarn);CA2266

var orders = Data.Orders;
Console.WriteLine($"First: {orders.First().Id}, First paid: {orders.First(o => o.Status == OrderStatus.Paid).Id}");
Console.WriteLine($"Last: {orders.Last().Id}, ElementAt(2): {orders.ElementAt(2).Id}, ElementAt(^1): {orders.ElementAt(^1).Id}");
Console.WriteLine($"FirstOrDefault no match: {orders.FirstOrDefault(o => o.Total > 1000)?.Id.ToString() ?? "null"}");
Console.WriteLine($"FirstOrDefault with default: {new int[0].FirstOrDefault(-1)}");     // .NET 6 overload
Console.WriteLine($"Single customer 3: {Data.Customers.Single(c => c.Id == 3).Name}");

try { Data.Customers.Single(c => c.Country == "IT"); }
catch (InvalidOperationException e) { Console.WriteLine($"Single: {e.Message}"); }
try { orders.First(o => o.Total > 1000); }
catch (InvalidOperationException e) { Console.WriteLine($"First: {e.Message}"); }

Console.WriteLine($"Any cancelled: {orders.Any(o => o.Status == OrderStatus.Cancelled)}, All have lines: {orders.All(o => o.Lines.Count > 0)}");
Console.WriteLine($"Contains 3: {new[] { 1, 2, 3 }.Contains(3)}");

int[] n = [1, 2, 3, 4, 5, 6, 7, 8];
Console.WriteLine($"Take(3): {string.Join(",", n.Take(3))}  Skip(6): {string.Join(",", n.Skip(6))}  TakeLast(2): {string.Join(",", n.TakeLast(2))}");
Console.WriteLine($"Take(2..5): {string.Join(",", n.Take(2..5))}  Take(^3..): {string.Join(",", n.Take(^3..))}");
Console.WriteLine($"TakeWhile(<4): {string.Join(",", n.TakeWhile(x => x < 4))}  SkipWhile(<4): {string.Join(",", n.SkipWhile(x => x < 4))}");

// Chunk (.NET 6): split into batches
foreach (var batch in n.Chunk(3))
    Console.Write($"[{string.Join(",", batch)}] ");
Console.WriteLine();

// Paging
int page = 2, pageSize = 3;
Console.WriteLine($"page {page}: {string.Join(",", n.Skip((page - 1) * pageSize).Take(pageSize))}");
```

```console
$ cd linq
$ dotnet run elements.cs
First: 101, First paid: 101
Last: 106, ElementAt(2): 103, ElementAt(^1): 106
FirstOrDefault no match: null
FirstOrDefault with default: -1
Single customer 3: Cid
Single: Sequence contains more than one matching element
First: Sequence contains no matching element
Any cancelled: True, All have lines: True
Contains 3: True
Take(3): 1,2,3  Skip(6): 7,8  TakeLast(2): 7,8
Take(2..5): 3,4,5  Take(^3..): 6,7,8
TakeWhile(<4): 1,2,3  SkipWhile(<4): 4,5,6,7,8
[1,2,3] [4,5,6] [7,8]
page 2: 4,5,6
```

| Operator | Empty sequence | More than one match |
|---|---|---|
| `First` | throws | returns the first |
| `FirstOrDefault` | `default` (or your default) | returns the first |
| `Single` | throws | throws |
| `SingleOrDefault` | `default` | throws |
| `Last` / `LastOrDefault` | throws / `default` | returns the last |

Use `Single` when "exactly one" is an invariant (lookup by primary key) so that violations surface, and `First` when you want any one.

### Aggregation

```csharp
// file: linq/aggregation.cs
#:include Data.cs
#:property NoWarn=$(NoWarn);CA2266

var orders = Data.Orders;
Console.WriteLine($"Count {orders.Count}, paid {orders.Count(o => o.Status == OrderStatus.Paid)}");
Console.WriteLine($"Sum {orders.Sum(o => o.Total)}, Average {orders.Average(o => o.Total):F2}");
Console.WriteLine($"Min {orders.Min(o => o.Total)}, Max {orders.Max(o => o.Total)}");

// MinBy / MaxBy (.NET 6) return the ELEMENT, not the key
var biggest = orders.MaxBy(o => o.Total)!;
var earliest = orders.MinBy(o => o.Date)!;
Console.WriteLine($"MaxBy: order {biggest.Id} ({biggest.Total}), MinBy date: order {earliest.Id} ({earliest.Date})");

// Aggregate: a general fold
var csv = Data.Customers.Select(c => c.Name).Aggregate((acc, name) => acc + ";" + name);
var product = Enumerable.Range(1, 5).Aggregate(1L, (acc, x) => acc * x);
var stats = orders.Aggregate(
    seed: (Count: 0, Sum: 0m),
    func: (acc, o) => (acc.Count + 1, acc.Sum + o.Total),
    resultSelector: acc => $"{acc.Count} orders, avg {acc.Sum / acc.Count:F2}");
Console.WriteLine($"Aggregate: {csv} | 5! = {product} | {stats}");

// Empty sequences
int[] none = [];
Console.WriteLine($"Sum of empty: {none.Sum()}, Max of empty nullable: {none.Select(x => (int?)x).Max()?.ToString() ?? "null"}");
try { none.Max(); } catch (InvalidOperationException e) { Console.WriteLine($"Max of empty: {e.Message}"); }

// Sum of int overflows in a checked way
try { new[] { int.MaxValue, 1 }.Sum(); }
catch (OverflowException) { Console.WriteLine("Sum overflow is detected"); }
```

```console
$ cd linq
$ dotnet run aggregation.cs
Count 6, paid 2
Sum 668.0, Average 111.33
Min 12.5, Max 257.5
MaxBy: order 106 (257.5), MinBy date: order 101 (11/02/2026)
Aggregate: Ann;Bob;Cid;Dee | 5! = 120 | 6 orders, avg 111.33
Sum of empty: 0, Max of empty nullable: null
Max of empty: Sequence contains no elements.
Sum overflow is detected
```

### Grouping: GroupBy, ToLookup, CountBy, AggregateBy

```csharp
// file: linq/grouping.cs
#:include Data.cs
#:property NoWarn=$(NoWarn);CA2266

// GroupBy: IEnumerable<IGrouping<TKey, TElement>>; each group has a Key and is a sequence
foreach (var group in Data.Orders.GroupBy(o => o.Status).OrderBy(g => g.Key))
    Console.WriteLine($"{group.Key,-9} {group.Count()} order(s): {string.Join(",", group.Select(o => o.Id))}  total {group.Sum(o => o.Total)}");

// GroupBy with element and result selectors
var revenueByMonth = Data.Orders
    .Where(o => o.Status != OrderStatus.Cancelled)
    .GroupBy(o => (o.Date.Year, o.Date.Month), o => o.Total, (key, totals) => new { key.Year, key.Month, Revenue = totals.Sum() });
foreach (var m in revenueByMonth)
    Console.WriteLine($"{m.Year}-{m.Month:00}: {m.Revenue}");

// Composite keys with tuples; nested grouping
var byCountry = Data.Orders
    .Join(Data.Customers, o => o.CustomerId, c => c.Id, (o, c) => (c.Country, c.Name, o.Total))
    .GroupBy(x => x.Country)
    .ToDictionary(g => g.Key, g => g.GroupBy(x => x.Name).ToDictionary(n => n.Key, n => n.Sum(x => x.Total)));
foreach (var (country, customers) in byCountry)
    Console.WriteLine($"{country}: {string.Join(", ", customers.Select(c => $"{c.Key}={c.Value}"))}");

// CountBy and AggregateBy (.NET 9): grouping + counting/folding in one pass, no IGrouping allocations
var skuCounts = Data.Orders.SelectMany(o => o.Lines).CountBy(l => l.Sku);
Console.WriteLine("CountBy: " + string.Join(", ", skuCounts.Select(p => $"{p.Key}={p.Value}")));

var quantityBySku = Data.Orders.SelectMany(o => o.Lines)
    .AggregateBy(l => l.Sku, seed: 0, (sum, l) => sum + l.Quantity);
Console.WriteLine("AggregateBy: " + string.Join(", ", quantityBySku.Select(p => $"{p.Key}={p.Value}")));

// ToLookup: immediate, reusable, returns an empty group for missing keys
var ordersByCustomer = Data.Orders.ToLookup(o => o.CustomerId);
Console.WriteLine($"customer 1: {ordersByCustomer[1].Count()} orders, customer 4: {ordersByCustomer[4].Count()} orders");
```

```console
$ cd linq
$ dotnet run grouping.cs
New       1 order(s): 103  total 12.5
Paid      2 order(s): 101,105  total 133.0
Shipped   2 order(s): 102,106  total 302.5
Cancelled 1 order(s): 104  total 220
2026-11: 94.5
2026-12: 353.5
IT: Ann=307.0, Cid=220
DE: Bob=141.0
CountBy: BOOK=3, PEN=2, LAMP=2, DESK=2
AggregateBy: BOOK=6, PEN=15, LAMP=3, DESK=2
customer 1: 3 orders, customer 4: 0 orders
```

`GroupBy` keeps groups in the order of their first appearance, and elements inside a group in source order.

### Joins

| Operator | SQL equivalent | Unmatched elements |
|---|---|---|
| `Join` | `INNER JOIN` | dropped |
| `GroupJoin` | `LEFT JOIN` + grouping | outer element with an empty group |
| `LeftJoin` (.NET 10) | `LEFT OUTER JOIN` | outer element with `default` inner |
| `RightJoin` (.NET 10) | `RIGHT OUTER JOIN` | inner element with `default` outer |
| `FullJoin` (.NET 11) | `FULL OUTER JOIN` | both sides |
| `Zip` | join by position | extra elements dropped |

```csharp
// file: linq/joins.cs
#:include Data.cs
#:property NoWarn=$(NoWarn);CA2266

var customers = Data.Customers;
var orders = Data.Orders;

// Inner join
var inner = customers.Join(orders, c => c.Id, o => o.CustomerId, (c, o) => $"{c.Name}:{o.Id}");
Console.WriteLine($"Join:      {string.Join(" ", inner)}");

// GroupJoin: each customer with ALL their orders (possibly none)
var grouped = customers.GroupJoin(orders, c => c.Id, o => o.CustomerId, (c, os) => $"{c.Name}({os.Count()})");
Console.WriteLine($"GroupJoin: {string.Join(" ", grouped)}");

// LeftJoin (.NET 10): customers without orders get o = null
var left = customers.LeftJoin(orders, c => c.Id, o => o.CustomerId, (c, o) => $"{c.Name}:{o?.Id.ToString() ?? "-"}");
Console.WriteLine($"LeftJoin:  {string.Join(" ", left)}");

// RightJoin (.NET 10): every order, with its customer if any
Order[] withGhost = [.. orders.Take(2), new Order(999, 42, OrderStatus.New, new(2026, 12, 8), [])];
var right = customers.RightJoin(withGhost, c => c.Id, o => o.CustomerId, (c, o) => $"{o.Id}:{c?.Name ?? "?"}");
Console.WriteLine($"RightJoin: {string.Join(" ", right)}");

// .NET 11: FullJoin, and tuple-returning overloads without a result selector
var full = customers.Where(c => c.Id >= 2).FullJoin(withGhost, c => c.Id, o => o.CustomerId);
Console.WriteLine($"FullJoin:  {string.Join(" ", full.Select(p => $"({p.Item1?.Name ?? "-"},{p.Item2?.Id.ToString() ?? "-"})"))}");

// Joining on a composite key: use a tuple or anonymous type on both sides
var pairs = new[] { ("IT", "Ann") }.Join(customers, x => (x.Item1, x.Item2), c => (c.Country, c.Name), (x, c) => c.Id);
Console.WriteLine($"composite key join -> customer id {pairs.Single()}");
```

```console
$ cd linq
$ dotnet run joins.cs
Join:      Ann:101 Ann:103 Ann:106 Bob:102 Bob:105 Cid:104
GroupJoin: Ann(3) Bob(2) Cid(1) Dee(0)
LeftJoin:  Ann:101 Ann:103 Ann:106 Bob:102 Bob:105 Cid:104 Dee:-
RightJoin: 101:Ann 102:Bob 999:?
FullJoin:  (Bob,102) (Cid,-) (Dee,-) (-,101) (-,999)
composite key join -> customer id 1
```

The old way to write a left join (`GroupJoin` + `SelectMany` + `DefaultIfEmpty`) still appears in a lot of code and in EF Core queries written before .NET 10:

```csharp
var leftOld = customers
    .GroupJoin(orders, c => c.Id, o => o.CustomerId, (c, os) => new { c, os })
    .SelectMany(x => x.os.DefaultIfEmpty(), (x, o) => new { x.c.Name, OrderId = o?.Id });
```

### Set operations and sequence utilities

```csharp
// file: linq/setops.cs
#:include Data.cs
#:property NoWarn=$(NoWarn);CA2266

int[] a = [1, 2, 2, 3, 4];
int[] b = [3, 4, 5];
Console.WriteLine($"Distinct {Show(a.Distinct())}  Union {Show(a.Union(b))}  Intersect {Show(a.Intersect(b))}  Except {Show(a.Except(b))}");
Console.WriteLine($"Concat {Show(a.Concat(b))}  Append/Prepend {Show(a.Prepend(0).Append(9))}");

// *By variants (.NET 6) compare by a key
var oneOrderPerCustomer = Data.Orders.DistinctBy(o => o.CustomerId).Select(o => o.Id);
Console.WriteLine($"DistinctBy: {Show(oneOrderPerCustomer)}");
var customersWithoutOrders = Data.Customers.ExceptBy(Data.Orders.Select(o => o.CustomerId), c => c.Id);
Console.WriteLine($"ExceptBy: {string.Join(",", customersWithoutOrders.Select(c => c.Name))}");

Console.WriteLine($"SequenceEqual: {a.SequenceEqual([1, 2, 2, 3, 4])}, DefaultIfEmpty: {Show(Array.Empty<int>().DefaultIfEmpty(-1))}");

// Generators
Console.WriteLine($"Range {Show(Enumerable.Range(1, 5))}  Repeat {Show(Enumerable.Repeat(7, 3))}  Empty {Show(Enumerable.Empty<int>())}");
Console.WriteLine($"Sequence (.NET 10) {Show(Enumerable.Sequence(0, 20, 5))}  InfiniteSequence {Show(Enumerable.InfiniteSequence(1, 2).Take(4))}");

// Conversions
var dict = Data.Customers.ToDictionary(c => c.Id, c => c.Name);
var set = Data.Orders.Select(o => o.Status).ToHashSet();
Console.WriteLine($"ToDictionary[2] = {dict[2]}, ToHashSet count = {set.Count}");
try { Data.Customers.ToDictionary(c => c.Country); }
catch (ArgumentException e) { Console.WriteLine($"duplicate key: {e.Message}"); }

static string Show<T>(IEnumerable<T> xs) => "[" + string.Join(",", xs) + "]";
```

```console
$ cd linq
$ dotnet run setops.cs
Distinct [1,2,3,4]  Union [1,2,3,4,5]  Intersect [3,4]  Except [1,2]
Concat [1,2,2,3,4,3,4,5]  Append/Prepend [0,1,2,2,3,4,9]
DistinctBy: [101,102,104]
ExceptBy: Dee
SequenceEqual: True, DefaultIfEmpty: [-1]
Range [1,2,3,4,5]  Repeat [7,7,7]  Empty []
Sequence (.NET 10) [0,5,10,15,20]  InfiniteSequence [1,3,5,7]
ToDictionary[2] = Bob, ToHashSet count = 4
duplicate key: An item with the same key has already been added. Key: IT
```

---

## 7. LINQ query syntax, custom operators and performance

### Query syntax

C# also has a SQL-like *query syntax*. The compiler translates it into the same method calls, so it is purely a matter of readability. It shines for joins and `let` (intermediate variables); method syntax is more common for everything else, and some operators (`Count`, `Distinct`, `Take`, ...) exist only as methods.

```csharp
// file: linq/querysyntax.cs
#:include Data.cs
#:property NoWarn=$(NoWarn);CA2266

var report =
    from o in Data.Orders
    join c in Data.Customers on o.CustomerId equals c.Id
    where o.Status != OrderStatus.Cancelled
    let lineCount = o.Lines.Count                  // an intermediate variable
    orderby c.Name, o.Total descending
    select new { c.Name, o.Id, o.Total, lineCount };

foreach (var r in report)
    Console.WriteLine($"{r.Name} order {r.Id}: {r.Total} ({r.lineCount} lines)");

// group ... by ... into
var byStatus =
    from o in Data.Orders
    group o by o.Status into g
    orderby g.Key
    select $"{g.Key}: {g.Count()}";
Console.WriteLine(string.Join(", ", byStatus));

// Multiple from = SelectMany
var skus =
    from o in Data.Orders
    from l in o.Lines
    where l.Quantity > 1
    select $"{o.Id}/{l.Sku}x{l.Quantity}";
Console.WriteLine(string.Join(" ", skus));

// join ... into = GroupJoin
var counts =
    from c in Data.Customers
    join o in Data.Orders on c.Id equals o.CustomerId into customerOrders
    select $"{c.Name}={customerOrders.Count()}";
Console.WriteLine(string.Join(" ", counts));
```

```console
$ cd linq
$ dotnet run querysyntax.cs
Ann order 106: 257.5 (2 lines)
Ann order 101: 37.0 (2 lines)
Ann order 103: 12.5 (1 lines)
Bob order 105: 96.0 (2 lines)
Bob order 102: 45 (1 lines)
New: 1, Paid: 2, Shipped: 2, Cancelled: 1
101/BOOKx2 101/PENx10 105/PENx5 105/LAMPx2 106/BOOKx3
Ann=3 Bob=2 Cid=1 Dee=0
```

### Writing your own operators

A LINQ operator is just an extension method on `IEnumerable<T>`, usually written as an iterator so it stays lazy and streaming. Validate arguments eagerly ([guide 01](01-csharp-language.md) explains why).

```csharp
// file: linq/customops.cs
#:include Data.cs
#:property NoWarn=$(NoWarn);CA2266

var totals = Data.Orders.Select(o => o.Total);
Console.WriteLine($"running total: {string.Join(" ", totals.Scan(0m, (acc, x) => acc + x))}");
Console.WriteLine($"pairs: {string.Join(" ", new[] { 1, 2, 3, 4 }.Pairwise((a, b) => b - a))}");
Console.WriteLine($"WhereNotNull: {string.Join(",", new string?[] { "a", null, "b" }.WhereNotNull())}");
Console.WriteLine($"Paid orders: {string.Join(",", Data.Orders.Paid().Select(o => o.Id))}");

static class MyLinq
{
    // Like Aggregate, but yields every intermediate result
    public static IEnumerable<TAcc> Scan<T, TAcc>(this IEnumerable<T> source, TAcc seed, Func<TAcc, T, TAcc> func)
    {
        ArgumentNullException.ThrowIfNull(source);
        ArgumentNullException.ThrowIfNull(func);
        return Iterator();

        IEnumerable<TAcc> Iterator()
        {
            var acc = seed;
            foreach (var item in source)
                yield return acc = func(acc, item);
        }
    }

    public static IEnumerable<TResult> Pairwise<T, TResult>(this IEnumerable<T> source, Func<T, T, TResult> selector)
    {
        using var e = source.GetEnumerator();
        if (!e.MoveNext()) yield break;
        var previous = e.Current;
        while (e.MoveNext())
        {
            yield return selector(previous, e.Current);
            previous = e.Current;
        }
    }

    // Removes nulls AND tells the nullable analysis that the results are not null
    public static IEnumerable<T> WhereNotNull<T>(this IEnumerable<T?> source) where T : class
        => source.Where(x => x is not null)!;

    // Domain-specific operators read well in business code
    public static IEnumerable<Order> Paid(this IEnumerable<Order> orders) => orders.Where(o => o.Status == OrderStatus.Paid);
}
```

```console
$ cd linq
$ dotnet run customops.cs
running total: 37.0 82.0 94.5 314.5 410.5 668.0
pairs: 1 1 1
WhereNotNull: a,b
Paid orders: 101,105
```

### Performance traps

```csharp
// file: linq/traps.cs
#:include Data.cs
#:property NoWarn=$(NoWarn);CA2266

int evaluations = 0;
IEnumerable<int> Expensive() { foreach (var x in new[] { 1, 2, 3 }) { evaluations++; yield return x; } }

// Trap 1: multiple enumeration
var query = Expensive().Where(x => x > 1);
if (query.Any()) Console.WriteLine($"count {query.Count()}, first {query.First()}");
Console.WriteLine($"evaluations with 3 enumerations: {evaluations}");

evaluations = 0;
var list = Expensive().Where(x => x > 1).ToList();      // enumerate once
if (list.Count > 0) Console.WriteLine($"count {list.Count}, first {list[0]}");
Console.WriteLine($"evaluations after ToList: {evaluations}");

// Trap 2: Count() > 0 instead of Any(); Count() may walk the whole sequence
Console.WriteLine($"Any is enough: {Expensive().Any()}");

// Trap 3: O(n*m) lookups inside a loop. Build a dictionary or lookup first.
var customersById = Data.Customers.ToDictionary(c => c.Id);
var names = Data.Orders.Select(o => customersById[o.CustomerId].Name);     // O(1) per order
Console.WriteLine(string.Join(",", names));

// Trap 4: OrderBy(...).First() sorts everything; MinBy/MaxBy is O(n)
Console.WriteLine(Data.Orders.MaxBy(o => o.Total)!.Id);

// Trap 5: side effects inside lambdas run once per enumeration, at enumeration time
var counter = 0;
var tagged = Data.Customers.Select(c => $"{++counter}:{c.Name}");
Console.WriteLine($"{string.Join(" ", tagged)} | again: {string.Join(" ", tagged)}");
```

```console
$ cd linq
$ dotnet run traps.cs
count 2, first 2
evaluations with 3 enumerations: 7
count 2, first 2
evaluations after ToList: 3
Any is enough: True
Ann,Bob,Ann,Cid,Bob,Ann
106
1:Ann 2:Bob 3:Cid 4:Dee | again: 5:Ann 6:Bob 7:Cid 8:Dee
```

More rules of thumb:

- LINQ to objects allocates (enumerators, delegates, closures). In most code that is fine and the readability wins; in a hot loop measured by a profiler, a plain `for` loop over an array or span can be several times faster ([guide 10](10-performance-and-low-level.md)). The runtime team optimizes LINQ in each release (for example, `Select` on a `List<T>` followed by `ToArray` knows the size in advance).
- `Where(...).First()` and `First(...)` are equivalent; pick what reads better.
- `Contains` on a `List<T>` inside `Where` is O(n) per element; convert the list to a `HashSet<T>` first.
- For `IQueryable<T>` (EF Core), everything before `ToList()`/`AsEnumerable()` runs in the database; calling a C# method that cannot be translated throws at run time ([guide 08](08-data-access-and-ef-core.md)).
- PLINQ (`AsParallel()`) parallelizes CPU-bound queries over large data ([guide 03](03-async-and-concurrency.md)).

---

## 8. Strings and text

[Guide 01](01-csharp-language.md) covers string literals, interpolation, `char` and `Rune`. This section covers the APIs for building, comparing, searching and encoding text.

### StringBuilder

Strings are immutable, so `s += x` in a loop creates a new string each time: O(n²) work for n appends. `StringBuilder` keeps a growable buffer.

```csharp
// file: stringbuilder.cs
using System.Text;

var sb = new StringBuilder(capacity: 64);
sb.Append("Order ").Append(42).Append(':').AppendLine();
sb.AppendLine("  line 1");
sb.AppendFormat("  total {0:0.00}", 99.5m).AppendLine();
sb.Append($"  interpolated {DateOnly.MinValue:yyyy}");   // uses an interpolation handler: no temporary string
sb.Insert(0, ">> ");
sb.Replace("line", "LINE");
Console.WriteLine(sb.ToString());
Console.WriteLine($"Length {sb.Length}");

// AppendJoin and removing the trailing separator
var csv = new StringBuilder();
csv.AppendJoin(',', ["a", "b", "c"]);
Console.WriteLine(csv);
var list = new StringBuilder();
foreach (var x in new[] { 1, 2, 3 }) list.Append(x).Append(", ");
list.Length -= 2;                                        // trim the last ", "
Console.WriteLine(list);
```

```console
$ dotnet run stringbuilder.cs
>> Order 42:
  LINE 1
  total 99.50
  interpolated 0001
Length 55
a,b,c
1, 2, 3
```

For a handful of concatenations, `+` or interpolation is just as fast (the compiler turns them into one `string.Concat`). Use `StringBuilder` in loops or when building large text. `string.Join` and `string.Concat` over a collection are also efficient.

### Comparing strings: ordinal versus culture

There are two families of comparison:

- **Ordinal**: compares UTF-16 code units numerically. Fast, predictable, culture-independent. Right for identifiers, keys, file paths, HTTP headers, JSON property names, protocol tokens.
- **Culture-sensitive**: follows the linguistic rules of a culture (accents, case rules, ignorable characters). Right for sorting and searching text that humans read.

```csharp
// file: compare.cs
using System.Globalization;

string a = "file", b = "FILE";
Console.WriteLine($"==: {a == b}, Ordinal: {string.Equals(a, b, StringComparison.Ordinal)}, OrdinalIgnoreCase: {string.Equals(a, b, StringComparison.OrdinalIgnoreCase)}");

// Culture-aware comparison treats a precomposed é and e + combining accent as equal
string composed = "caf\u00e9", decomposed = "cafe\u0301";
Console.WriteLine($"ordinal equal: {composed == decomposed}, culture equal: {string.Compare(composed, decomposed, CultureInfo.InvariantCulture, CompareOptions.None) == 0}");

// The Turkish-I problem: ToUpper depends on the culture
var turkish = CultureInfo.GetCultureInfo("tr-TR");
Console.WriteLine($"\"title\".ToUpper(tr-TR) = {"title".ToUpper(turkish)}, ToUpperInvariant = {"title".ToUpperInvariant()}");
Console.WriteLine($"culture-insensitive check: {"TITLE".Equals("title", StringComparison.OrdinalIgnoreCase)}");

// Sorting for people: culture order differs from ordinal order
string[] names = ["zebra", "Äpfel", "apple", "Zoo"];
Console.WriteLine($"ordinal: {string.Join(",", names.Order(StringComparer.Ordinal))}");
Console.WriteLine($"de-DE:   {string.Join(",", names.Order(StringComparer.Create(CultureInfo.GetCultureInfo("de-DE"), ignoreCase: false)))}");

// Numeric ordering (.NET 10): "file10" after "file2"
string[] files = ["file10.txt", "file2.txt", "file1.txt"];
var natural = StringComparer.Create(CultureInfo.InvariantCulture, CompareOptions.NumericOrdering);
Console.WriteLine($"ordinal: {string.Join(",", files.Order(StringComparer.Ordinal))} | numeric: {string.Join(",", files.Order(natural))}");

// StartsWith/EndsWith/IndexOf with a string argument are CULTURE-sensitive by default!
Console.WriteLine($"IndexOf(\"\\0\") culture: {"abc".IndexOf("\0")}, ordinal: {"abc".IndexOf("\0", StringComparison.Ordinal)}");
```

```console
$ dotnet run compare.cs
==: False, Ordinal: False, OrdinalIgnoreCase: True
ordinal equal: False, culture equal: True
"title".ToUpper(tr-TR) = TİTLE, ToUpperInvariant = TITLE
culture-insensitive check: True
ordinal: Zoo,apple,zebra,Äpfel
de-DE:   Äpfel,apple,zebra,Zoo
ordinal: file1.txt,file10.txt,file2.txt | numeric: file1.txt,file2.txt,file10.txt
IndexOf("\0") culture: 0, ordinal: -1
```

| API | Default comparison |
|---|---|
| `==`, `string.Equals(a, b)`, `a.Equals(b)` | Ordinal |
| `Contains(string)`, `Replace(string, string)`, `Split` | Ordinal |
| `StartsWith(string)`, `EndsWith(string)`, `IndexOf(string)`, `string.Compare`, `CompareTo` | **Current culture** |
| `Order()`, `OrderBy(s => s)`, `List<string>.Sort()`, `SortedDictionary<string,...>` | **Current culture** (via `Comparer<string>.Default`) |
| `Dictionary<string,...>`, `HashSet<string>` | Ordinal |

The analyzers CA1307, CA1309 and CA1310 flag calls that do not specify a comparison. Turn them on and always pass `StringComparison.Ordinal`, `OrdinalIgnoreCase` or an explicit culture.

The `IndexOf("\0")` line shows a real surprise: with a culture-sensitive comparison, the null character is *ignorable*, so it is "found" at position 0 of any string. Ordinal search correctly returns -1.

### Unicode normalization

The same visible text can be encoded in different ways: "é" is either U+00E9 (precomposed) or "e" followed by U+0301 (combining acute accent). Ordinal comparison sees different strings. *Normalization* converts text to a canonical form: NFC (composed, the usual choice for storage) or NFD (decomposed). Normalize user input before ordinal comparisons, hashing or storing as keys.

```csharp
// file: normalize.cs
using System.Globalization;
using System.Text;

string composed = "caf\u00e9", decomposed = "cafe\u0301";
Console.WriteLine($"lengths {composed.Length} vs {decomposed.Length}, ordinal equal: {composed == decomposed}");
Console.WriteLine($"after NFC: {composed.Normalize() == decomposed.Normalize()}, IsNormalized(NFC): {decomposed.IsNormalized()}");

// Removing accents: decompose, then drop the combining marks
static string RemoveDiacritics(string text)
{
    var sb = new StringBuilder();
    foreach (var c in text.Normalize(NormalizationForm.FormD))
        if (CharUnicodeInfo.GetUnicodeCategory(c) != UnicodeCategory.NonSpacingMark)
            sb.Append(c);
    return sb.ToString().Normalize(NormalizationForm.FormC);
}
Console.WriteLine(RemoveDiacritics("Crème brûlée à Zürich"));

// Graphemes: what a user perceives as one character
string family = "👨‍👩‍👧";
Console.WriteLine($"chars {family.Length}, runes {family.EnumerateRunes().Count()}, graphemes {new StringInfo(family).LengthInTextElements}");
```

```console
$ dotnet run normalize.cs
lengths 4 vs 5, ordinal equal: False
after NFC: True, IsNormalized(NFC): False
Creme brulee a Zurich
chars 8, runes 5, graphemes 1
```

### Encodings

An `Encoding` converts between `string` (UTF-16) and bytes. **Use UTF-8 everywhere** unless a protocol says otherwise. .NET writes files as UTF-8 *without* a byte order mark (BOM) by default.

```csharp
// file: encodings.cs
using System.Text;

string text = "Zürich €";
byte[] utf8 = Encoding.UTF8.GetBytes(text);
byte[] utf16 = Encoding.Unicode.GetBytes(text);        // "Unicode" means UTF-16 little-endian
byte[] latin1 = Encoding.Latin1.GetBytes(text);        // € does not exist in Latin-1
Console.WriteLine($"UTF-8 {utf8.Length} bytes: {Convert.ToHexString(utf8)}");
Console.WriteLine($"UTF-16 {utf16.Length} bytes, Latin-1 {latin1.Length} bytes -> '{Encoding.Latin1.GetString(latin1)}'");
Console.WriteLine($"UTF-8 byte count without allocating: {Encoding.UTF8.GetByteCount(text)}");

// Decoding with the wrong encoding produces mojibake
Console.WriteLine($"UTF-8 bytes read as Latin-1: {Encoding.Latin1.GetString(utf8)}");

// Invalid bytes become U+FFFD by default; a strict encoding throws instead
byte[] broken = [0x41, 0xC3];                         // 'A' + truncated multi-byte sequence
Console.WriteLine($"lenient: {Encoding.UTF8.GetString(broken)} (U+{(int)Encoding.UTF8.GetString(broken)[1]:X4})");
var strict = new UTF8Encoding(encoderShouldEmitUTF8Identifier: false, throwOnInvalidBytes: true);
try { strict.GetString(broken); } catch (DecoderFallbackException) { Console.WriteLine("strict: DecoderFallbackException"); }

// The BOM: Encoding.UTF8.GetPreamble() is EF BB BF; File.WriteAllText does not write it by default
Console.WriteLine($"preamble: {Convert.ToHexString(Encoding.UTF8.GetPreamble())}");

// Base64 and hex
Console.WriteLine($"{Convert.ToBase64String(utf8)} | {Convert.ToHexStringLower(utf8)}");
```

```console
$ dotnet run encodings.cs
UTF-8 11 bytes: 5AC3BC7269636820E282AC
UTF-16 16 bytes, Latin-1 8 bytes -> 'Zürich ?'
UTF-8 byte count without allocating: 11
UTF-8 bytes read as Latin-1: ZÃ¼rich â¬
lenient: A� (U+FFFD)
strict: DecoderFallbackException
preamble: EFBBBF
WsO8cmljaCDigqw= | 5ac3bc7269636820e282ac
```

Legacy code pages (Windows-1252, Shift-JIS, ...) are not built in on .NET Core; register them with `Encoding.RegisterProvider(CodePagesEncodingProvider.Instance)`.

### High-performance string APIs

```csharp
// file: fasttext.cs
using System.Buffers;
using System.Globalization;
using System.Text;

// string.Create: build a string of known length directly in its final memory
string masked = MaskCard("4111111111111111");
Console.WriteLine(masked);

static string MaskCard(string number) =>
    string.Create(number.Length, number, static (span, n) =>
    {
        span.Fill('*');
        n.AsSpan(n.Length - 4).CopyTo(span[^4..]);
    });

// SearchValues (.NET 8): precomputed sets for fast IndexOfAny/ContainsAny
SearchValues<char> separators = SearchValues.Create(",;|\t");
string line = "a,b;c|d";
Console.WriteLine($"first separator at {line.AsSpan().IndexOfAny(separators)}");

// .NET 9: SearchValues for whole strings (multi-substring search)
SearchValues<string> badWords = SearchValues.Create(["drop table", "--", "xp_"], StringComparison.OrdinalIgnoreCase);
Console.WriteLine($"suspicious: {"SELECT 1; DROP TABLE users".AsSpan().ContainsAny(badWords)}");

// CompositeFormat (.NET 8): parse a format string once, reuse many times
CompositeFormat template = CompositeFormat.Parse("Order {0} for {1}: {2:0.00} EUR");
for (int i = 1; i <= 2; i++)
    Console.WriteLine(string.Format(CultureInfo.InvariantCulture, template, i, "Ann", i * 10.5m));

// Splitting without allocating substrings (.NET 9 MemoryExtensions.Split over spans)
ReadOnlySpan<char> data = "10,20,30,40";
int sum = 0;
foreach (Range r in data.Split(','))
    sum += int.Parse(data[r]);
Console.WriteLine($"sum {sum}");
```

```console
$ dotnet run fasttext.cs
************1111
first separator at 1
suspicious: True
Order 1 for Ann: 10.50 EUR
Order 2 for Ann: 21.00 EUR
sum 100
```

Common string methods you will reach for:

| Task | API |
|---|---|
| Null/empty/blank check | `string.IsNullOrEmpty(s)`, `string.IsNullOrWhiteSpace(s)` |
| Trim | `Trim()`, `TrimStart()`, `TrimEnd()`, `Trim('*', ' ')` |
| Pad | `PadLeft(5, '0')`, `PadRight(10)` |
| Split | `Split(',', StringSplitOptions.RemoveEmptyEntries \| StringSplitOptions.TrimEntries)` |
| Join | `string.Join(", ", items)` |
| Repeat | `new string('-', 20)`, `string.Concat(Enumerable.Repeat("ab", 3))` |
| Case | `ToUpperInvariant()`, `ToLowerInvariant()`, `TextInfo.ToTitleCase` |
| Replace | `Replace("a", "b")`, `Replace("a", "b", StringComparison.OrdinalIgnoreCase)`, `ReplaceLineEndings()` |
| Search | `Contains`, `StartsWith`, `EndsWith`, `IndexOf`, `LastIndexOf` (pass a `StringComparison`) |
| Lines | `s.Split('\n')`, `s.EnumerateLines()` (span-based), `StringReader.ReadLine()` |
| Reverse | `string.Create(s.Length, s, (span, x) => { x.CopyTo(span); span.Reverse(); })` (breaks surrogate pairs; use `StringInfo` for user text) |

---

## 9. Formatting and parsing

### Standard numeric format strings

The format specifier after the colon in `{value:N2}` (or the argument to `ToString("N2")`) controls the output. Results depend on the culture; the examples use the invariant culture.

```csharp
// file: numformat.cs
using System.Globalization;
CultureInfo.CurrentCulture = CultureInfo.InvariantCulture;

double d = 1234567.891;
int i = 255;
Console.WriteLine($"N    {d:N}      N0 {d:N0}     N3 {d:N3}");
Console.WriteLine($"F2   {d:F2}      F0 {d:F0}");
Console.WriteLine($"E3   {d:E3}      e2 {d:e2}");
Console.WriteLine($"G    {d:G}     G4 {d:G4}");
Console.WriteLine($"P1   {0.4567:P1}     P0 {0.4567:P0}");
Console.WriteLine($"C    {d:C}     (invariant currency sign)");
Console.WriteLine($"D6   {i:D6}     X {i:X}     x4 {i:x4}     B8 {i:B8}");
Console.WriteLine($"R    {0.1 + 0.2:R}   (round-trip; the default for double since .NET Core 3.0)");

// Custom formats
Console.WriteLine($"0000.00  {3.14159:0000.00}");
Console.WriteLine($"#,##0.## {1234.5:#,##0.##}");
Console.WriteLine($"sections {5:+0;-0;zero} {-5:+0;-0;zero} {0:+0;-0;zero}");
Console.WriteLine($"percent  {0.25:0.0%}   permille {0.025:0.0‰}");
Console.WriteLine($"literal  {42:'#'000}");

// Other cultures
foreach (var name in new[] { "en-US", "de-DE", "fr-FR", "it-IT", "ja-JP" })
{
    var c = CultureInfo.GetCultureInfo(name);
    Console.WriteLine($"{name}: {d.ToString("N2", c),16} {1234.5m.ToString("C", c)}");
}
```

```console
$ dotnet run numformat.cs
N    1,234,567.89      N0 1,234,568     N3 1,234,567.891
F2   1234567.89      F0 1234568
E3   1.235E+006      e2 1.23e+006
G    1234567.891     G4 1.235E+06
P1   45.7 %     P0 46 %
C    ¤1,234,567.89     (invariant currency sign)
D6   000255     X FF     x4 00ff     B8 11111111
R    0.30000000000000004   (round-trip; the default for double since .NET Core 3.0)
0000.00  0003.14
#,##0.## 1,234.5
sections +5 -5 zero
percent  25.0%   permille 25.0‰
literal  #042
en-US:     1,234,567.89 $1,234.50
de-DE:     1.234.567,89 1.234,50 €
fr-FR:     1 234 567,89 1 234,50 €
it-IT:     1.234.567,89 1.234,50 €
ja-JP:     1,234,567.89 ￥1,235
```

| Specifier | Name | Example (invariant) |
|---|---|---|
| `C` / `C2` | Currency | `¤1,234.57` |
| `D` / `D6` | Decimal (integers only), zero-padded | `000255` |
| `E` / `E3` | Scientific | `1.235E+006` |
| `F` / `F2` | Fixed-point | `1234567.89` |
| `G` | General (shortest) | `1234567.891` |
| `N` / `N2` | Number with group separators | `1,234,567.89` |
| `P` / `P1` | Percent (multiplies by 100) | `45.7 %` |
| `R` | Round-trip | `0.30000000000000004` |
| `X` / `x4` | Hexadecimal (integers) | `FF`, `00ff` |
| `B` / `B8` | Binary (integers, .NET 8) | `11111111` |

### Date and time format strings

```csharp
// file: dateformat.cs
using System.Globalization;
CultureInfo.CurrentCulture = CultureInfo.InvariantCulture;

var dt = new DateTime(2026, 3, 7, 14, 5, 9, 123);
var dto = new DateTimeOffset(dt, TimeSpan.FromHours(1));

Console.WriteLine($"d {dt:d} | D {dt:D}");
Console.WriteLine($"t {dt:t} | T {dt:T}");
Console.WriteLine($"g {dt:g} | G {dt:G}");
Console.WriteLine($"o {dto:o}");                         // ISO 8601 round-trip: use for storage
Console.WriteLine($"s {dt:s} | u {dto:u}");              // sortable / universal sortable
Console.WriteLine($"R {dto:R}");                         // RFC 1123 (HTTP headers)
Console.WriteLine($"custom {dt:yyyy-MM-dd HH:mm:ss.fff} | {dt:dddd, d MMMM yyyy} | {dt:hh:mm tt}");
Console.WriteLine($"MM vs mm: {dt:MM} is month, {dt:mm} is minutes; HH is 24h {dt:HH}, hh is 12h {dt:hh}");
Console.WriteLine($"zzz {dto:zzz}, %K {dto:%K}");      // a single-letter custom specifier needs %

foreach (var name in new[] { "en-US", "en-GB", "de-DE", "ja-JP" })
    Console.WriteLine($"{name,-6} d={dt.ToString("d", CultureInfo.GetCultureInfo(name)),-12} D={dt.ToString("D", CultureInfo.GetCultureInfo(name))}");
```

```console
$ dotnet run dateformat.cs
d 03/07/2026 | D Saturday, 07 March 2026
t 14:05 | T 14:05:09
g 03/07/2026 14:05 | G 03/07/2026 14:05:09
o 2026-03-07T14:05:09.1230000+01:00
s 2026-03-07T14:05:09 | u 2026-03-07 13:05:09Z
R Sat, 07 Mar 2026 13:05:09 GMT
custom 2026-03-07 14:05:09.123 | Saturday, 7 March 2026 | 02:05 PM
MM vs mm: 03 is month, 05 is minutes; HH is 24h 14, hh is 12h 02
zzz +01:00, %K +01:00
en-US  d=3/7/2026     D=Saturday, March 7, 2026
en-GB  d=07/03/2026   D=Saturday, 7 March 2026
de-DE  d=07.03.2026   D=Samstag, 7. März 2026
ja-JP  d=2026/03/07   D=2026年3月7日土曜日
```

A one-letter format string is always read as a *standard* format, so `{dto:K}` throws `FormatException`; prefix it with `%` to use the custom `K` specifier alone.

The `en-US` versus `en-GB` lines show why you must never parse a date like "03/07/2026" without knowing the culture: it is March 7 in the US and 3 July in the UK. Exchange dates as ISO 8601 (`"o"` format), and parse with `ParseExact` when the format is fixed.

### Parsing

```csharp
// file: parsing.cs
using System.Globalization;

var inv = CultureInfo.InvariantCulture;

// Numbers: NumberStyles controls what is allowed
Console.WriteLine(int.Parse("  42  "));                                   // whitespace allowed by default
Console.WriteLine(int.Parse("1,234", NumberStyles.AllowThousands, inv));
Console.WriteLine(int.Parse("FF", NumberStyles.HexNumber));
Console.WriteLine(decimal.Parse("(12.50)", NumberStyles.Currency | NumberStyles.AllowParentheses, inv));
Console.WriteLine(double.Parse("1.5e3", inv));
Console.WriteLine(decimal.Parse("1.234,56", CultureInfo.GetCultureInfo("de-DE")));

// TryParse never throws
foreach (var s in new[] { "12", "12.5", "abc", "99999999999" })
    Console.WriteLine($"'{s}': {(int.TryParse(s, inv, out var n) ? n.ToString() : "invalid")}");

// Dates: exact formats are the safest
var date = DateTime.ParseExact("2026-12-08 14:30", "yyyy-MM-dd HH:mm", inv);
Console.WriteLine(date.ToString("o", inv));
var ok = DateOnly.TryParseExact("08/12/2026", "dd/MM/yyyy", inv, DateTimeStyles.None, out var d);
Console.WriteLine($"{ok} {d:yyyy-MM-dd}");
var parsed = DateTimeOffset.Parse("2026-12-08T14:30:00+01:00", inv);
Console.WriteLine($"{parsed.UtcDateTime:o} (offset was {parsed.Offset})");

// Enums, Guids, TimeSpans, booleans
Console.WriteLine($"{Enum.Parse<DayOfWeek>("friday", ignoreCase: true)} {TimeSpan.Parse("01:30:00", inv).TotalMinutes} {bool.Parse("TRUE")}");

// Generic parsing through IParsable<T> (.NET 7)
Console.WriteLine(ParseAll<int>(["1", "2"]).Sum() + ParseAll<double>(["0.5"]).Sum());
static List<T> ParseAll<T>(IEnumerable<string> items) where T : IParsable<T>
    => items.Select(s => T.Parse(s, CultureInfo.InvariantCulture)).ToList();
```

```console
$ dotnet run parsing.cs
42
1234
255
-12.50
1500
1234.56
'12': 12
'12.5': invalid
'abc': invalid
'99999999999': invalid
2026-12-08T14:30:00.0000000
True 2026-12-08
2026-12-08T13:30:00.0000000Z (offset was 01:00:00)
Friday 90 True
3.5
```

### Making your own types formattable

Implement `IFormattable` (and `ISpanFormattable` for allocation-free formatting) so that your type works with format strings in interpolation, `string.Format` and logging.

```csharp
// file: formattable.cs
using System.Globalization;

var t = new Temperature(21.456);
Console.WriteLine($"{t} | {t:F} | {t:K} | {t:C1}");
Console.WriteLine(t.ToString("F", CultureInfo.GetCultureInfo("de-DE")));

readonly record struct Temperature(double Celsius) : IFormattable
{
    public override string ToString() => ToString("C", CultureInfo.CurrentCulture);

    public string ToString(string? format, IFormatProvider? provider)
    {
        provider ??= CultureInfo.CurrentCulture;
        return (format ?? "C").ToUpperInvariant() switch
        {
            "C" => Celsius.ToString("0.0", provider) + " °C",
            "C1" => Celsius.ToString("0.0", provider) + " °C",
            "F" => (Celsius * 9 / 5 + 32).ToString("0.0", provider) + " °F",
            "K" => (Celsius + 273.15).ToString("0.00", provider) + " K",
            _ => throw new FormatException($"Unknown format '{format}'"),
        };
    }
}
```

```console
$ dotnet run formattable.cs
21.5 °C | 70.6 °F | 294.61 K | 21.5 °C
70,6 °F
```

---

## 10. Globalization and cultures

A `CultureInfo` describes the conventions of a language and region: number and date formats, calendar, sort order, casing rules. Each thread has two cultures:

| Property | Controls |
|---|---|
| `CultureInfo.CurrentCulture` | Formatting and parsing of numbers and dates, string comparison |
| `CultureInfo.CurrentUICulture` | Which translated resources (`.resx`) are loaded |
| `CultureInfo.InvariantCulture` | A fixed, culture-independent culture based on English; use it for machine-readable data |

```csharp
// file: cultures.cs
using System.Globalization;

var it = CultureInfo.GetCultureInfo("it-IT");
Console.WriteLine($"{it.Name} {it.EnglishName} / {it.NativeName}");
Console.WriteLine($"decimal separator '{it.NumberFormat.NumberDecimalSeparator}', group '{it.NumberFormat.NumberGroupSeparator}', currency '{it.NumberFormat.CurrencySymbol}'");
Console.WriteLine($"first day of week: {it.DateTimeFormat.FirstDayOfWeek}, short date pattern: {it.DateTimeFormat.ShortDatePattern}");
Console.WriteLine($"month names: {string.Join(" ", it.DateTimeFormat.MonthNames.Take(3))}");

// Change the culture for a block of code (async flows inherit it)
var previous = CultureInfo.CurrentCulture;
CultureInfo.CurrentCulture = CultureInfo.GetCultureInfo("de-DE");
Console.WriteLine($"de-DE: {1234.5:N2} {new DateTime(2026, 12, 8):D}");
CultureInfo.CurrentCulture = previous;

// RegionInfo and TextInfo
var region = new RegionInfo("JP");
Console.WriteLine($"{region.EnglishName}: currency {region.ISOCurrencySymbol}, metric {region.IsMetric}");
Console.WriteLine(CultureInfo.GetCultureInfo("en-US").TextInfo.ToTitleCase("the lord of the rings"));

// Parent cultures: fr-CA falls back to fr, then invariant
var frCa = CultureInfo.GetCultureInfo("fr-CA");
Console.WriteLine($"{frCa.Name} -> {frCa.Parent.Name} -> '{frCa.Parent.Parent.Name}'");
```

```console
$ dotnet run cultures.cs
it-IT Italian (Italy) / italiano (Italia)
decimal separator ',', group '.', currency '€'
first day of week: Monday, short date pattern: dd/MM/yyyy
month names: gennaio febbraio marzo
de-DE: 1.234,50 Dienstag, 8. Dezember 2026
Japan: currency JPY, metric True
The Lord Of The Rings
fr-CA -> fr -> ''
```

Practical rules for servers:

- Do not depend on the machine's culture. Set `CultureInfo.DefaultThreadCurrentCulture` at startup, or better, pass a culture explicitly where it matters.
- Use `InvariantCulture` for logs meant for machines, files, protocols, JSON, CSV and database strings.
- ASP.NET Core can pick the culture per request from headers or query strings (request localization middleware, [guide 07](07-aspnet-core.md)).
- On Linux, .NET uses the ICU library for culture data. Container images without ICU (for example `alpine` without `icu-libs`) fail at startup unless you install ICU or enable *invariant mode* (`<InvariantGlobalization>true</InvariantGlobalization>`), in which every culture behaves like the invariant culture. The `-extra` and Ubuntu chiseled `-extra` images include ICU ([guide 04](04-tooling-build-and-deploy.md)).

---

## 11. Dates and times

### Which type?

| Type | Represents | Use for |
|---|---|---|
| `DateTimeOffset` | An instant plus the offset from UTC at which it was observed | **Timestamps**: created-at, events, logs, anything that happened at a moment |
| `DateTime` | A date and time with a `Kind` (`Utc`, `Local`, `Unspecified`) | Legacy APIs; UTC timestamps if you are disciplined |
| `DateOnly` (.NET 6) | A calendar date | Birthdays, due dates, holidays |
| `TimeOnly` (.NET 6) | A time of day | Opening hours, alarms |
| `TimeSpan` | A duration | Timeouts, elapsed time |
| `TimeZoneInfo` | A time zone with its rules (DST history) | Converting instants to local wall-clock time |
| `TimeProvider` (.NET 8) | An abstract clock | Getting "now" and creating timers in testable code |

```csharp
// file: datetypes.cs
using System.Globalization;
CultureInfo.CurrentCulture = CultureInfo.InvariantCulture;

var utc = new DateTime(2026, 7, 1, 12, 0, 0, DateTimeKind.Utc);
var unspecified = new DateTime(2026, 7, 1, 12, 0, 0);     // Kind = Unspecified: ambiguous!
Console.WriteLine($"{utc:o} Kind={utc.Kind}");
Console.WriteLine($"{unspecified:o} Kind={unspecified.Kind}");
Console.WriteLine($"Equal although they may be different instants: {utc == unspecified}");   // compares ticks only

var instant = new DateTimeOffset(2026, 7, 1, 14, 0, 0, TimeSpan.FromHours(2));   // 14:00 in Rome summer time
Console.WriteLine($"{instant:o} -> UTC {instant.UtcDateTime:o}");
Console.WriteLine($"same instant as utc: {instant == new DateTimeOffset(utc)}, EqualsExact: {instant.EqualsExact(new DateTimeOffset(utc))}");

var due = new DateOnly(2026, 12, 24);
var opens = new TimeOnly(9, 30);
Console.WriteLine($"{due} {due.DayOfWeek} +7 days {due.AddDays(7)} | opens {opens} +90 min {opens.AddMinutes(90)}");
Console.WriteLine($"combine: {due.ToDateTime(opens):o}");

var span = TimeSpan.FromMinutes(135);
Console.WriteLine($"{span} = {span.TotalHours} h = {span:hh\\:mm}; parts {span.Hours}h {span.Minutes}m");
Console.WriteLine($"{TimeSpan.FromDays(1.5)}, {TimeSpan.FromMilliseconds(1500)}, {TimeSpan.FromHours(1, 30)}");
```

```console
$ dotnet run datetypes.cs
2026-07-01T12:00:00.0000000Z Kind=Utc
2026-07-01T12:00:00.0000000 Kind=Unspecified
Equal although they may be different instants: True
2026-07-01T14:00:00.0000000+02:00 -> UTC 2026-07-01T12:00:00.0000000Z
same instant as utc: True, EqualsExact: False
12/24/2026 Thursday +7 days 12/31/2026 | opens 09:30 +90 min 11:00
combine: 2026-12-24T09:30:00.0000000
02:15:00 = 2.25 h = 02:15; parts 2h 15m
1.12:00:00, 00:00:01.5000000, 01:30:00
```

`DateTime` comparison ignores `Kind`, so a UTC and a local `DateTime` with the same numbers compare equal even though they are hours apart. That is the main reason to prefer `DateTimeOffset` for instants. `DateTimeOffset ==` compares the instant; `EqualsExact` also compares the offset.

`TimeSpan.FromHours(1, 30)` uses the integer overloads added in .NET 9, which avoid the floating-point rounding of `FromHours(1.5)`.

### Arithmetic and calendars

```csharp
// file: datemath.cs
using System.Globalization;
CultureInfo.CurrentCulture = CultureInfo.InvariantCulture;

var jan31 = new DateOnly(2026, 1, 31);
Console.WriteLine($"Jan 31 + 1 month = {jan31.AddMonths(1)} (clamped to the month end)");
Console.WriteLine($"2028 is leap: {DateTime.IsLeapYear(2028)}, days in Feb 2028: {DateTime.DaysInMonth(2028, 2)}");

var start = new DateOnly(2026, 12, 8);
var end = new DateOnly(2027, 3, 1);
Console.WriteLine($"days between: {end.DayNumber - start.DayNumber}");

// Age in whole years
var birth = new DateOnly(1990, 12, 9);
int age = start.Year - birth.Year - (start < birth.AddYears(start.Year - birth.Year) ? 1 : 0);
Console.WriteLine($"age on {start}: {age}");

// ISO week numbers (Monday-based, week 1 contains the first Thursday)
Console.WriteLine($"ISO week of {start}: {ISOWeek.GetWeekOfYear(start.ToDateTime(TimeOnly.MinValue))}, year {ISOWeek.GetYear(start)}");
Console.WriteLine($"Monday of ISO week 1, 2027: {ISOWeek.ToDateOnly(2027, 1, DayOfWeek.Monday)}");

// Next business day
static DateOnly NextBusinessDay(DateOnly d)
{
    do d = d.AddDays(1); while (d.DayOfWeek is DayOfWeek.Saturday or DayOfWeek.Sunday);
    return d;
}
Console.WriteLine($"business day after Fri 2026-12-11: {NextBusinessDay(new DateOnly(2026, 12, 11))}");

// Start of month, end of month, quarter
var today = new DateOnly(2026, 11, 17);
var firstOfMonth = new DateOnly(today.Year, today.Month, 1);
Console.WriteLine($"month: {firstOfMonth} .. {firstOfMonth.AddMonths(1).AddDays(-1)}, quarter Q{(today.Month - 1) / 3 + 1}");
```

```console
$ dotnet run datemath.cs
Jan 31 + 1 month = 02/28/2026 (clamped to the month end)
2028 is leap: True, days in Feb 2028: 29
days between: 83
age on 12/08/2026: 35
ISO week of 12/08/2026: 50, year 2026
Monday of ISO week 1, 2027: 01/04/2027
business day after Fri 2026-12-11: 12/14/2026
month: 11/01/2026 .. 11/30/2026, quarter Q4
```

`ISOWeek.GetYear(DateOnly)` and `ISOWeek.ToDateOnly` are the `DateOnly` overloads added in .NET 10.

### Time zones and daylight saving time

`TimeZoneInfo` converts instants between zones using the historical and future rules of each zone. Since .NET 6, IANA IDs (`Europe/Rome`) work on every OS, and Windows IDs (`W. Europe Standard Time`) are converted where possible.

```csharp
// file: timezones.cs
using System.Globalization;
CultureInfo.CurrentCulture = CultureInfo.InvariantCulture;

var rome = TimeZoneInfo.FindSystemTimeZoneById("Europe/Rome");
var ny = TimeZoneInfo.FindSystemTimeZoneById("America/New_York");
Console.WriteLine($"{rome.Id}: base offset {rome.BaseUtcOffset}, supports DST {rome.SupportsDaylightSavingTime}");

var meeting = new DateTimeOffset(2026, 7, 1, 13, 0, 0, TimeSpan.Zero);       // an instant
Console.WriteLine($"UTC {meeting:HH:mm} = Rome {TimeZoneInfo.ConvertTime(meeting, rome):HH:mm zzz} = New York {TimeZoneInfo.ConvertTime(meeting, ny):HH:mm zzz}");

// DST gap: 2026-03-29 02:30 does not exist in Rome (clocks jump from 02:00 to 03:00)
var gap = new DateTime(2026, 3, 29, 2, 30, 0);
Console.WriteLine($"02:30 on 2026-03-29 invalid in Rome: {rome.IsInvalidTime(gap)}");

// DST overlap: 2026-10-25 02:30 happens twice in Rome
var overlap = new DateTime(2026, 10, 25, 2, 30, 0);
Console.WriteLine($"02:30 on 2026-10-25 ambiguous: {rome.IsAmbiguousTime(overlap)}, offsets: {string.Join(" / ", rome.GetAmbiguousTimeOffsets(overlap))}");

// "Add one day" depends on whether you mean 24 hours or the same wall-clock time tomorrow
var beforeChange = new DateTimeOffset(2026, 10, 24, 12, 0, 0, rome.GetUtcOffset(new DateTime(2026, 10, 24, 12, 0, 0)));
var plus24h = TimeZoneInfo.ConvertTime(beforeChange.AddHours(24), rome);
Console.WriteLine($"{beforeChange:MM-dd HH:mm zzz} + 24h = {plus24h:MM-dd HH:mm zzz}");

// Store UTC, convert to local only for display
var storedUtc = DateTimeOffset.Parse("2026-12-08T09:00:00Z", CultureInfo.InvariantCulture);
Console.WriteLine($"display in Tokyo: {TimeZoneInfo.ConvertTimeBySystemTimeZoneId(storedUtc, "Asia/Tokyo"):yyyy-MM-dd HH:mm}");
```

```console
$ dotnet run timezones.cs
Europe/Rome: base offset 01:00:00, supports DST True
UTC 13:00 = Rome 15:00 +02:00 = New York 09:00 -04:00
02:30 on 2026-03-29 invalid in Rome: True
02:30 on 2026-10-25 ambiguous: True, offsets: 01:00:00 / 02:00:00
10-24 12:00 +02:00 + 24h = 10-25 11:00 +01:00
display in Tokyo: 2026-12-08 18:00
```

Rules: store and transmit instants in UTC (or as `DateTimeOffset`); convert to a time zone only at the edges (display, user input). Store a user's time zone as an IANA ID string. For future local events ("every day at 09:00 Rome time"), store the local time **and** the zone ID, not a UTC instant, because DST rules can change.

### TimeProvider: testable time

Calling `DateTime.UtcNow` directly makes code impossible to test ("what happens at midnight on New Year's Eve?"). `TimeProvider` (.NET 8) is an abstract clock: `GetUtcNow()`, `GetLocalNow()`, `GetTimestamp()`, `CreateTimer()`, and it works with `Task.Delay` and `CancellationTokenSource`. Production code uses `TimeProvider.System`; tests use `FakeTimeProvider` from the `Microsoft.Extensions.TimeProvider.Testing` package ([guide 05](05-testing.md)).

```csharp
// file: timeprovider.cs
using System.Globalization;
CultureInfo.CurrentCulture = CultureInfo.InvariantCulture;

var fixedClock = new FixedTimeProvider(new DateTimeOffset(2026, 12, 31, 23, 59, 30, TimeSpan.Zero));
var invoices = new InvoiceService(fixedClock);
Console.WriteLine(invoices.NextInvoiceNumber());
fixedClock.Advance(TimeSpan.FromMinutes(1));          // jump past midnight
Console.WriteLine(invoices.NextInvoiceNumber());

// Production: the system clock
var real = new InvoiceService(TimeProvider.System);
Console.WriteLine(real.NextInvoiceNumber().StartsWith("INV-20"));

// Measuring elapsed time with timestamps (high resolution, unaffected by clock changes)
long t0 = TimeProvider.System.GetTimestamp();
Thread.Sleep(20);
Console.WriteLine(TimeProvider.System.GetElapsedTime(t0) >= TimeSpan.FromMilliseconds(20));

public sealed class InvoiceService(TimeProvider clock)
{
    private int _sequence;
    public string NextInvoiceNumber() => $"INV-{clock.GetUtcNow():yyyy}-{++_sequence:0000}";
}

// A minimal hand-written fake; in tests prefer FakeTimeProvider
public sealed class FixedTimeProvider(DateTimeOffset start) : TimeProvider
{
    private DateTimeOffset _now = start;
    public override DateTimeOffset GetUtcNow() => _now;
    public void Advance(TimeSpan by) => _now += by;
}
```

```console
$ dotnet run timeprovider.cs
INV-2026-0001
INV-2027-0002
True
True
```

Register `TimeProvider.System` as a singleton in dependency injection ([guide 06](06-hosting-di-config-logging.md)) and inject `TimeProvider` everywhere you need "now". For quick measurements, `Stopwatch.StartNew()` and `Stopwatch.GetElapsedTime(startTimestamp)` do the same thing as timestamps above.

---

## 12. Numbers and math

### decimal versus double

| | `double` | `decimal` |
|---|---|---|
| Base | 2 (binary floating point, IEEE 754) | 10 (decimal floating point) |
| Precision | ~15–17 significant digits | 28–29 significant digits |
| Range | ±1.7 × 10^308 | ±7.9 × 10^28 |
| Speed | Hardware, very fast | Software, roughly 10–100× slower |
| Exact for 0.1? | No | Yes |
| Special values | `NaN`, `±Infinity`, `-0.0` | None (division by zero throws) |
| Use for | Science, measurements, graphics, statistics | **Money**, quantities with decimal fractions that must add up exactly |

```csharp
// file: decimaldouble.cs
using System.Globalization;
CultureInfo.CurrentCulture = CultureInfo.InvariantCulture;

double dsum = 0; decimal msum = 0;
for (int i = 0; i < 10; i++) { dsum += 0.1; msum += 0.1m; }
Console.WriteLine($"double sum of ten 0.1: {dsum:R}, == 1.0: {dsum == 1.0}");
Console.WriteLine($"decimal sum of ten 0.1: {msum}, == 1.0m: {msum == 1.0m}");

// Compare doubles with a tolerance
Console.WriteLine($"close enough: {Math.Abs(dsum - 1.0) < 1e-9}");

// decimal keeps trailing zeros (scale) but compares by value
Console.WriteLine($"{1.0m} vs {1.00m}: equal {1.0m == 1.00m}; scale {1.00m.Scale}");

// Splitting money: rounding errors must go somewhere
decimal total = 100m;
decimal share = Math.Round(total / 3, 2);
decimal last = total - share * 2;
Console.WriteLine($"100 split in 3: {share} + {share} + {last}");

// NaN is not equal to itself
double nan = double.NaN, otherNan = 0.0 / 0.0;
Console.WriteLine($"NaN == NaN: {nan == otherNan}, double.IsNaN: {double.IsNaN(nan)}, NaN.Equals(NaN): {nan.Equals(otherNan)}");
Console.WriteLine($"-0.0 == 0.0: {-0.0 == 0.0}, but prints as {-0.0}");

// Math functions and rounding modes
Console.WriteLine($"Round(2.345, 2) {Math.Round(2.345, 2)} | Round(2.345m, 2) {Math.Round(2.345m, 2)} | AwayFromZero {Math.Round(2.345m, 2, MidpointRounding.AwayFromZero)}");
Console.WriteLine($"Floor {Math.Floor(-2.5)} Ceiling {Math.Ceiling(-2.5)} Truncate {Math.Truncate(-2.5)} ToZero {Math.Round(-2.5, MidpointRounding.ToZero)}");
Console.WriteLine($"Pow {Math.Pow(2, 10)} Sqrt {Math.Sqrt(2):F4} Clamp {Math.Clamp(15, 0, 10)} DivRem {Math.DivRem(17, 5)}");
```

```console
$ dotnet run decimaldouble.cs
double sum of ten 0.1: 0.9999999999999999, == 1.0: False
decimal sum of ten 0.1: 1.0, == 1.0m: True
close enough: True
1.0 vs 1.00: equal True; scale 2
100 split in 3: 33.33 + 33.33 + 33.34
NaN == NaN: False, double.IsNaN: True, NaN.Equals(NaN): True
-0.0 == 0.0: True, but prints as -0
Round(2.345, 2) 2.35 | Round(2.345m, 2) 2.34 | AwayFromZero 2.35
Floor -3 Ceiling -2 Truncate -2 ToZero -2
Pow 1024 Sqrt 1.4142 Clamp 10 DivRem (3, 2)
```

`Math.Round(2.345, 2)` on a `double` gives 2.35 or 2.34 depending on how 2.345 is stored in binary; on a `decimal` the value is exact and banker's rounding gives 2.34. That is one more reason to keep money in `decimal`.

### Integer types, BigInteger, Int128 and Half

```csharp
// file: bigints.cs
using System.Numerics;

// BigInteger: arbitrary precision integers
BigInteger factorial = 1;
for (int i = 2; i <= 30; i++) factorial *= i;
Console.WriteLine($"30! = {factorial}");
Console.WriteLine($"2^200 has {BigInteger.Pow(2, 200).ToString().Length} digits; 2^200 mod 97 = {BigInteger.ModPow(2, 200, 97)}");
Console.WriteLine(BigInteger.Parse("123456789012345678901234567890") * 3);

// Int128/UInt128 (.NET 7): fixed 128-bit integers, much faster than BigInteger
Int128 big = Int128.MaxValue;
Console.WriteLine($"Int128.MaxValue = {big}");
UInt128 product = (UInt128)ulong.MaxValue * ulong.MaxValue;
Console.WriteLine($"ulong.MaxValue squared = {product}");

// Half: 16-bit float, mainly for storage and ML data
Half h = (Half)3.14159;
Console.WriteLine($"Half: {h} (precision is about 3 digits), max {Half.MaxValue}");

// Bit manipulation helpers
uint flags = 0b1011_0000;
Console.WriteLine($"PopCount {BitOperations.PopCount(flags)}, TrailingZeroCount {BitOperations.TrailingZeroCount(flags)}, Log2 {BitOperations.Log2(flags)}, IsPow2(64) {BitOperations.IsPow2(64)}, RoundUpToPowerOf2(100) {BitOperations.RoundUpToPowerOf2(100)}");
Console.WriteLine($"int.RotateLeft {int.RotateLeft(1, 31)}, uint.LeadingZeroCount {uint.LeadingZeroCount(1)}");
```

```console
$ dotnet run bigints.cs
30! = 265252859812191058636308480000000
2^200 has 61 digits; 2^200 mod 97 = 62
370370367037037036703703703670
Int128.MaxValue = 170141183460469231731687303715884105727
ulong.MaxValue squared = 340282366920938463426481119284349108225
Half: 3.14 (precision is about 3 digits), max 65500
PopCount 3, TrailingZeroCount 4, Log2 7, IsPow2(64) True, RoundUpToPowerOf2(100) 128
int.RotateLeft -2147483648, uint.LeadingZeroCount 31
```

### Checked arithmetic

Integer arithmetic wraps silently unless you use `checked` ([guide 01](01-csharp-language.md)). The numeric types also have helpers that make the intent explicit:

```csharp
// file: checkedmath.cs
int big = int.MaxValue;
Console.WriteLine($"wrapping: {big + 1}");
try { Console.WriteLine(checked(big + 1)); }
catch (OverflowException) { Console.WriteLine("checked: OverflowException"); }

// Generic math helpers on every integer type (.NET 7)
Console.WriteLine($"CreateSaturating: {int.CreateSaturating(1e20)}, {byte.CreateSaturating(-5)}");
Console.WriteLine($"CreateTruncating: {byte.CreateTruncating(300)}");
try { byte.CreateChecked(300); } catch (OverflowException) { Console.WriteLine("CreateChecked(300) as byte: OverflowException"); }

// Math.*Exact-style checks via checked blocks around multiplication
static long SafeMultiply(long a, long b) => checked(a * b);
try { SafeMultiply(long.MaxValue, 2); } catch (OverflowException) { Console.WriteLine("SafeMultiply overflowed"); }

// Integer division and remainder with negative numbers
Console.WriteLine($"-7 / 2 = {-7 / 2}, -7 % 2 = {-7 % 2}, floor div = {(int)Math.Floor(-7 / 2.0)}");
```

```console
$ dotnet run checkedmath.cs
wrapping: -2147483648
checked: OverflowException
CreateSaturating: 2147483647, 0
CreateTruncating: 44
CreateChecked(300) as byte: OverflowException
SafeMultiply overflowed
-7 / 2 = -3, -7 % 2 = -1, floor div = -4
```

### Generic math

Since .NET 7, numeric types implement a family of interfaces with static abstract members ([guide 01](01-csharp-language.md)), so you can write one algorithm for every numeric type.

| Interface | Provides |
|---|---|
| `INumberBase<T>` | `Zero`, `One`, `Abs`, `IsNaN`, `CreateChecked/Saturating/Truncating`, parsing |
| `INumber<T>` | Comparison, `Min`, `Max`, `Clamp`, `Sign` |
| `IBinaryInteger<T>` | Bit operations, `DivRem`, `PopCount`, `RotateLeft` |
| `IFloatingPoint<T>` | `Round`, `Floor`, `Ceiling`, `Truncate` |
| `IFloatingPointIeee754<T>` | `NaN`, `Infinity`, `Epsilon`, `Sqrt`, `Sin`, ... |
| `IAdditionOperators<T,T,T>` etc. | Individual operators |
| `IMinMaxValue<T>` | `MinValue`, `MaxValue` |

```csharp
// file: genericmath.cs
using System.Numerics;

Console.WriteLine(Average<int, double>([1, 2, 3, 4]));
Console.WriteLine(Average<decimal, decimal>([0.1m, 0.2m]));
Console.WriteLine(StandardDeviation([2.0, 4, 4, 4, 5, 5, 7, 9]));
Console.WriteLine($"{CountBits(255)} {CountBits(255L)} {CountBits((byte)7)}");
Console.WriteLine(Midpoint(int.MaxValue - 1, int.MaxValue));   // no overflow

static TResult Average<T, TResult>(IReadOnlyCollection<T> values)
    where T : INumber<T>
    where TResult : INumber<TResult>
{
    T sum = T.Zero;
    foreach (var v in values) sum += v;
    return TResult.CreateChecked(sum) / TResult.CreateChecked(values.Count);
}

static T StandardDeviation<T>(T[] values) where T : IFloatingPointIeee754<T>
{
    T mean = values.Aggregate(T.Zero, (a, b) => a + b) / T.CreateChecked(values.Length);
    T variance = values.Aggregate(T.Zero, (a, v) => a + (v - mean) * (v - mean)) / T.CreateChecked(values.Length);
    return T.Sqrt(variance);
}

static int CountBits<T>(T value) where T : IBinaryInteger<T> => int.CreateChecked(T.PopCount(value));

static T Midpoint<T>(T a, T b) where T : IBinaryInteger<T> => a + (b - a) / T.CreateChecked(2);
```

```console
$ dotnet run genericmath.cs
2.5
0.15
2
8 8 3
2147483646
```

.NET 11 adds the IEEE 754 decimal floating-point types `Decimal32`, `Decimal64` and `Decimal128` and a generic `Complex<T>`. They are niche (interop with databases and hardware that use IEEE decimals); `decimal` remains the everyday money type. SIMD types (`Vector128<T>`, `Vector<T>`) are in [guide 10](10-performance-and-low-level.md).

---

## 13. Random numbers and GUIDs

### Random

`System.Random` is a fast, **non-cryptographic** pseudo-random generator. Use `Random.Shared` (thread-safe) for everyday randomness, and `new Random(seed)` when you need a reproducible sequence (tests, simulations). Never use `Random` for passwords, tokens or keys; use `RandomNumberGenerator`.

```csharp
// file: random.cs
var seeded = new Random(42);                        // same seed -> same sequence on the same .NET version
Console.WriteLine($"Next(1, 7): {seeded.Next(1, 7)}, {seeded.Next(1, 7)}, {seeded.Next(1, 7)}");
Console.WriteLine($"NextDouble: {seeded.NextDouble():F4}, NextInt64: {seeded.NextInt64(1_000_000_000_000)}");

string[] colors = ["red", "green", "blue", "yellow"];
Console.WriteLine($"GetItems: {string.Join(",", seeded.GetItems(colors, 5))}");   // with repetition (.NET 8)
int[] deck = [1, 2, 3, 4, 5, 6];
seeded.Shuffle(deck);                               // in place, Fisher-Yates (.NET 8)
Console.WriteLine($"Shuffle: {string.Join(",", deck)}");

var bytes = new byte[4];
seeded.NextBytes(bytes);
Console.WriteLine($"NextBytes: {Convert.ToHexString(bytes)}");

// .NET 11: generic helpers
Console.WriteLine($"NextInteger<byte>: {seeded.NextInteger<byte>()}, NextInteger<long>: {seeded.NextInteger<long>()}");

// Random.Shared for non-reproducible values (output not shown: it changes every run)
int dice = Random.Shared.Next(1, 7);
Console.WriteLine($"dice in range: {dice is >= 1 and <= 6}");
```

```console
$ dotnet run random.cs
Next(1, 7): 5, 1, 1
NextDouble: 0.5228, NextInt64: 796495459220
GetItems: blue,red,yellow,red,green
Shuffle: 4,3,1,2,6,5
NextBytes: B74D2555
NextInteger<byte>: 23, NextInteger<long>: 1898007799186508893
dice in range: True
```

The sequence for a given seed is stable for a given .NET version, but Microsoft does not promise it across versions. If reproducibility across upgrades matters (saved simulations, test fixtures), store the generated data, not just the seed.

### RandomNumberGenerator

```csharp
// file: securerandom.cs
using System.Security.Cryptography;

int code = RandomNumberGenerator.GetInt32(100_000, 1_000_000);            // unbiased range
Console.WriteLine($"6-digit code length: {code.ToString().Length}");

byte[] key = RandomNumberGenerator.GetBytes(32);                          // 256-bit key
Console.WriteLine($"key bytes: {key.Length}");

string token = RandomNumberGenerator.GetHexString(32, lowercase: true);   // .NET 8
Console.WriteLine($"token length {token.Length}, all hex: {token.All(Uri.IsHexDigit)}");

string password = RandomNumberGenerator.GetString("ABCDEFGHJKLMNPQRSTUVWXYZabcdefghijkmnopqrstuvwxyz23456789", 16);
Console.WriteLine($"password length {password.Length}");

string urlSafe = Convert.ToBase64String(RandomNumberGenerator.GetBytes(24)).Replace('+', '-').Replace('/', '_');
Console.WriteLine($"url-safe token length {urlSafe.Length}");
```

```console
$ dotnet run securerandom.cs
6-digit code length: 6
key bytes: 32
token length 32, all hex: True
password length 16
url-safe token length 32
```

### Guid

A `Guid` (UUID) is a 128-bit identifier. `Guid.NewGuid()` creates a random **version 4** UUID. `Guid.CreateVersion7()` (.NET 9) creates a **version 7** UUID: the first 48 bits are a Unix timestamp in milliseconds, so values created later sort later. That makes them much better primary keys for databases with clustered indexes (fewer page splits) while staying globally unique.

```csharp
// file: guids.cs
var v4 = Guid.NewGuid();
var v7 = Guid.CreateVersion7();
Console.WriteLine($"versions: {v4.Version} and {v7.Version}");

// Version 7 with an explicit timestamp: the time is readable from the first 12 hex digits
var at = new DateTimeOffset(2026, 12, 8, 10, 0, 0, TimeSpan.Zero);
var a = Guid.CreateVersion7(at);
var b = Guid.CreateVersion7(at.AddMilliseconds(1));
Console.WriteLine($"{a.ToString()[..13]}... < {b.ToString()[..13]}...: {a.CompareTo(b) < 0}");
Console.WriteLine($"timestamp hex {a.ToString("N")[..12]} = {Convert.ToInt64(a.ToString("N")[..12], 16)} ms = {DateTimeOffset.FromUnixTimeMilliseconds(Convert.ToInt64(a.ToString("N")[..12], 16)):o}");

// Formats and parsing
var g = Guid.Parse("6f9619ff-8b86-d011-b42d-00cf4fc964ff");
Console.WriteLine($"D {g:D}");
Console.WriteLine($"N {g:N}");
Console.WriteLine($"B {g:B}");
Console.WriteLine($"Empty {Guid.Empty}, TryParse bad: {Guid.TryParse("nope", out _)}");

// Deterministic GUIDs for tests
Console.WriteLine(new Guid(1, 2, 3, [0, 0, 0, 0, 0, 0, 0, 4]));
```

```console
$ dotnet run guids.cs
versions: 4 and 7
01a25518-8500... < 01a25518-8501...: True
timestamp hex 01a255188500 = 1796724000000 ms = 2026-12-08T10:00:00.0000000+00:00
D 6f9619ff-8b86-d011-b42d-00cf4fc964ff
N 6f9619ff8b86d011b42d00cf4fc964ff
B {6f9619ff-8b86-d011-b42d-00cf4fc964ff}
Empty 00000000-0000-0000-0000-000000000000, TryParse bad: False
00000001-0002-0003-0000-000000000004
```

Notes: a version 7 GUID reveals its creation time, so do not use it where that is sensitive. SQL Server sorts `uniqueidentifier` values by a different byte order than the string form, so v7 GUIDs are not sequential there without care; PostgreSQL `uuid` sorts them correctly ([guide 08](08-data-access-and-ef-core.md)).

---

## 14. System.Text.Json

`System.Text.Json` (STJ) is the built-in JSON library: fast, UTF-8 based, low-allocation, and the default in ASP.NET Core. It has four layers:

| Layer | Types | Use for |
|---|---|---|
| Serializer | `JsonSerializer`, `JsonSerializerOptions`, attributes | Converting objects to and from JSON |
| Mutable DOM | `JsonNode`, `JsonObject`, `JsonArray` | Building or editing JSON without classes |
| Read-only DOM | `JsonDocument`, `JsonElement` | Fast reading of parts of a document |
| Streaming | `Utf8JsonReader`, `Utf8JsonWriter` | Maximum performance, huge documents, custom converters |

**A note about file-based apps.** By default the serializer discovers your types' properties with *reflection* at run time. Native AOT cannot do that, so in a project with `PublishAot=true` (the default for file-based apps) reflection-based serialization is **disabled**: calling `JsonSerializer.Serialize(order)` compiles with warnings IL2026/IL3050 and throws `InvalidOperationException: Reflection-based serialization has been disabled` at run time. There are two fixes:

1. Turn AOT off for the app: `#:property PublishAot=false` (or remove `PublishAot` from the project). Fine for apps you do not publish with Native AOT. Most examples below do this so they can focus on one feature at a time.
2. Use **source generation** (a `JsonSerializerContext`), which works with and without AOT and is faster. See [Source generation](#source-generation-and-native-aot) below; it is the recommended approach for new code.

### Serializing and deserializing

```csharp
// file: json/basics.cs
#:property PublishAot=false
using System.Text.Json;

var order = new OrderResponse(Guid.Parse("01938d2a-0000-7000-8000-000000000001"), "Ann",
    OrderStatus.Paid, 59.90m, new DateTimeOffset(2026, 12, 8, 10, 30, 0, TimeSpan.Zero),
    [new("BOOK", 2), new("PEN", 1)]);

string json = JsonSerializer.Serialize(order);
Console.WriteLine(json);

string pretty = JsonSerializer.Serialize(order, new JsonSerializerOptions { WriteIndented = true });
Console.WriteLine(pretty);

var back = JsonSerializer.Deserialize<OrderResponse>(json)!;
Console.WriteLine($"round trip: {back.Customer} {back.Total} {back.Lines.Count} lines, equal ignoring list: {back with { Lines = order.Lines } == order}");

// UTF-8 bytes directly (faster: JSON on the wire is UTF-8)
byte[] utf8 = JsonSerializer.SerializeToUtf8Bytes(order);
Console.WriteLine($"{utf8.Length} UTF-8 bytes");

public enum OrderStatus { New, Paid, Shipped, Cancelled }
public record OrderLine(string Sku, int Quantity);
public record OrderResponse(Guid Id, string Customer, OrderStatus Status, decimal Total, DateTimeOffset CreatedAt, List<OrderLine> Lines);
```

```console
$ dotnet run json/basics.cs
{"Id":"01938d2a-0000-7000-8000-000000000001","Customer":"Ann","Status":1,"Total":59.90,"CreatedAt":"2026-12-08T10:30:00+00:00","Lines":[{"Sku":"BOOK","Quantity":2},{"Sku":"PEN","Quantity":1}]}
{
  "Id": "01938d2a-0000-7000-8000-000000000001",
  "Customer": "Ann",
  "Status": 1,
  "Total": 59.90,
  "CreatedAt": "2026-12-08T10:30:00+00:00",
  "Lines": [
    {
      "Sku": "BOOK",
      "Quantity": 2
    },
    {
      "Sku": "PEN",
      "Quantity": 1
    }
  ]
}
round trip: Ann 59.90 2 lines, equal ignoring list: True
192 UTF-8 bytes
```

Defaults to know:

- Property names are written as declared (PascalCase) and matched **case-sensitively** when reading.
- Enums are written as numbers.
- Only public properties (with public getters) are serialized; fields are ignored unless `IncludeFields = true`.
- Non-ASCII and HTML-sensitive characters (`<`, `>`, `&`, `'`) are escaped (`&`) for safety in HTML contexts.
- Records and classes with constructors are deserialized through the constructor whose parameters match the property names.

### Options and naming policies

`JsonSerializerOptions` configures everything. Create it **once** and reuse it: each options instance caches metadata for every type it has seen, so a new instance per call is a well-known performance bug.

```csharp
// file: json/options.cs
#:property PublishAot=false
using System.Text.Encodings.Web;
using System.Text.Json;
using System.Text.Json.Serialization;

var item = new Product("Lamp \"Deluxe\" <b>", 45.5m, ProductKind.HomeOffice, null, ["home", "office"]);

// Web defaults: camelCase names, case-insensitive reading, numbers allowed as strings
Console.WriteLine(JsonSerializer.Serialize(item, JsonSerializerOptions.Web));

var options = new JsonSerializerOptions(JsonSerializerDefaults.Web)
{
    PropertyNamingPolicy = JsonNamingPolicy.SnakeCaseLower,          // also KebabCaseLower, PascalCase (.NET 11) ...
    DefaultIgnoreCondition = JsonIgnoreCondition.WhenWritingNull,     // skip nulls
    Converters = { new JsonStringEnumConverter(JsonNamingPolicy.KebabCaseLower) },  // enums as strings
    Encoder = JavaScriptEncoder.UnsafeRelaxedJsonEscaping,            // do not escape <, >, " as \u... (not for HTML!)
};
Console.WriteLine(JsonSerializer.Serialize(item, options));

// Reading is case-insensitive with Web defaults, and enum names are accepted
var parsed = JsonSerializer.Deserialize<Product>("""{"NAME":"Desk","price":"220.00","kind":"home-office","tags":[]}""", options)!;
Console.WriteLine(parsed);

options.MakeReadOnly();                                              // freeze the options (they freeze on first use anyway)
Console.WriteLine($"read-only: {options.IsReadOnly}");

public enum ProductKind { Basic, HomeOffice }
public record Product(string Name, decimal Price, ProductKind Kind, string? Note, string[] Tags);
```

```console
$ dotnet run json/options.cs
{"name":"Lamp \u0022Deluxe\u0022 \u003Cb\u003E","price":45.5,"kind":1,"note":null,"tags":["home","office"]}
{"name":"Lamp \"Deluxe\" <b>","price":45.5,"kind":"home-office","tags":["home","office"]}
Product { Name = Desk, Price = 220.00, Kind = HomeOffice, Note = , Tags = System.String[] }
read-only: True
```

| Option | Default | Notes |
|---|---|---|
| `PropertyNamingPolicy` | `null` (as declared) | `CamelCase`, `SnakeCaseLower/Upper`, `KebabCaseLower/Upper` (.NET 8), `PascalCase` (.NET 11) |
| `PropertyNameCaseInsensitive` | `false` | `true` in Web defaults |
| `DefaultIgnoreCondition` | `Never` | `WhenWritingNull`, `WhenWritingDefault` |
| `NumberHandling` | `Strict` | `AllowReadingFromString` in Web defaults; `AllowNamedFloatingPointLiterals` for NaN |
| `WriteIndented`, `IndentCharacter`, `IndentSize`, `NewLine` | compact | Indentation settings (.NET 9) |
| `IncludeFields` | `false` | Serialize public fields too |
| `ReferenceHandler` | `null` | `Preserve` (`$id`/`$ref`) or `IgnoreCycles` for object graphs with cycles |
| `UnmappedMemberHandling` | `Skip` | `Disallow` throws on unknown JSON properties (.NET 8) |
| `RespectNullableAnnotations` | `false` | Enforce non-nullable reference types when reading and writing (.NET 9) |
| `RespectRequiredConstructorParameters` | `false` | Missing constructor parameters throw (.NET 9) |
| `AllowDuplicateProperties` | `true` | `false` rejects `{"a":1,"a":2}` (.NET 10) |
| `AllowTrailingCommas`, `ReadCommentHandling` | strict | Lenient parsing of hand-written JSON |
| `MaxDepth` | 64 | Protects against deeply nested input |
| `TypeInfoResolver` | reflection | A source-generated context, or a modified resolver |

Predefined instances: `JsonSerializerOptions.Default`, `JsonSerializerOptions.Web` (.NET 9), and `JsonSerializerOptions.Strict` (.NET 10), which disallows unmapped members and duplicate properties and respects nullable annotations and required constructor parameters. `Strict` is a good default for APIs that should reject sloppy input.

### Attributes

```csharp
// file: json/attributes.cs
#:property PublishAot=false
using System.Text.Json;
using System.Text.Json.Serialization;

var account = new Account { Id = 7, Email = "ann@example.com", PasswordHash = "secret", Balance = 0, Internal = "x" };
Console.WriteLine(JsonSerializer.Serialize(account));

var fromJson = JsonSerializer.Deserialize<Account>("""{"account_id":8,"Email":"bob@example.com","Status":"Active","extra1":1,"extra2":"two"}""")!;
Console.WriteLine($"{fromJson.Id} {fromJson.Email} {fromJson.Status} extras: {string.Join(",", fromJson.Extra!.Keys)}");

[JsonUnmappedMemberHandling(JsonUnmappedMemberHandling.Skip)]
public class Account
{
    [JsonPropertyName("account_id")]             // custom name
    [JsonPropertyOrder(-1)]                       // write first
    public int Id { get; set; }

    [JsonRequired]                                // must be present when reading
    public required string Email { get; set; }

    [JsonIgnore]                                  // never serialized
    public string? PasswordHash { get; set; }

    [JsonIgnore(Condition = JsonIgnoreCondition.WhenWritingDefault)]
    public decimal Balance { get; set; }

    [JsonConverter(typeof(JsonStringEnumConverter<AccountStatus>))]   // generic converter: AOT-friendly
    public AccountStatus Status { get; set; }

    [JsonInclude]                                 // include a non-public property
    internal string? Internal { get; set; }

    [JsonExtensionData]                           // collects unknown properties
    public Dictionary<string, JsonElement>? Extra { get; set; }
}

public enum AccountStatus { Pending, Active, Closed }
```

```console
$ dotnet run json/attributes.cs
{"account_id":7,"Email":"ann@example.com","Status":"Pending","Internal":"x"}
8 bob@example.com Active extras: extra1,extra2
```

### Required properties, nullability and unmapped members

By default the deserializer is lenient: missing properties keep their default values (so a non-nullable `string` can end up `null`), and unknown properties are skipped. For input from outside your system, make it strict.

```csharp
// file: json/strict.cs
#:property PublishAot=false
using System.Text.Json;

string[] inputs =
[
    """{"sku":"BOOK","quantity":2}""",
    """{"sku":"BOOK"}""",                              // missing quantity
    """{"sku":null,"quantity":1}""",                   // null for a non-nullable string
    """{"sku":"BOOK","quantity":1,"qty":5}""",         // unknown property (typo?)
    """{"sku":"BOOK","quantity":1,"quantity":9}""",    // duplicate property
];

foreach (var json in inputs)
{
    Console.WriteLine(json);
    Console.WriteLine($"  lenient: {Try(json, JsonSerializerOptions.Web)}");
    Console.WriteLine($"  strict:  {Try(json, StrictWeb)}");
}

static string Try(string json, JsonSerializerOptions options)
{
    try { return JsonSerializer.Deserialize<LineRequest>(json, options)!.ToString(); }
    catch (JsonException e) { return "JsonException: " + e.Message.Split(". ")[0]; }
}

partial class Program
{
    // Strict rules plus Web naming
    static readonly JsonSerializerOptions StrictWeb = new(JsonSerializerOptions.Strict)
    {
        PropertyNamingPolicy = JsonNamingPolicy.CamelCase,
    };
}

public record LineRequest(string Sku, int Quantity);
```

```console
$ dotnet run json/strict.cs
{"sku":"BOOK","quantity":2}
  lenient: LineRequest { Sku = BOOK, Quantity = 2 }
  strict:  LineRequest { Sku = BOOK, Quantity = 2 }
{"sku":"BOOK"}
  lenient: LineRequest { Sku = BOOK, Quantity = 0 }
  strict:  JsonException: JSON deserialization for type 'LineRequest' was missing required properties including: 'quantity'.
{"sku":null,"quantity":1}
  lenient: LineRequest { Sku = , Quantity = 1 }
  strict:  JsonException: The constructor parameter 'Sku' on type 'LineRequest' doesn't allow null values
{"sku":"BOOK","quantity":1,"qty":5}
  lenient: LineRequest { Sku = BOOK, Quantity = 1 }
  strict:  JsonException: The JSON property 'qty' could not be mapped to any .NET member contained in type 'LineRequest'.
{"sku":"BOOK","quantity":1,"quantity":9}
  lenient: LineRequest { Sku = BOOK, Quantity = 9 }
  strict:  JsonException: Duplicate property 'quantity' encountered during deserialization of type 'LineRequest'.
```

Without strict settings, `{"sku":"BOOK"}` silently becomes a line with quantity 0, and `null` slips into a non-nullable `string`. In ASP.NET Core you combine this with validation ([guide 07](07-aspnet-core.md)).

### Custom converters

Write a `JsonConverter<T>` when a type needs a JSON shape that attributes cannot express: a value object as a plain string, a non-standard date format, a legacy wire format.

```csharp
// file: json/converters.cs
#:property PublishAot=false
using System.Globalization;
using System.Text.Json;
using System.Text.Json.Serialization;

var options = new JsonSerializerOptions { Converters = { new UnixDateConverter() } };
var evt = new Shipment(new Sku("BOOK-01"), new Money(12.5m, "EUR"), new DateTimeOffset(2026, 12, 8, 0, 0, 0, TimeSpan.Zero));
string json = JsonSerializer.Serialize(evt, options);
Console.WriteLine(json);
Console.WriteLine(JsonSerializer.Deserialize<Shipment>(json, options));

try { JsonSerializer.Deserialize<Shipment>("""{"Sku":"bad sku","Price":"1 EUR","ShippedAt":0}""", options); }
catch (JsonException e) { Console.WriteLine($"JsonException: {e.Message}"); }

public record Shipment(Sku Sku, Money Price, DateTimeOffset ShippedAt);

// A value object serialized as a plain string; the converter is attached to the type
[JsonConverter(typeof(SkuConverter))]
public readonly record struct Sku(string Value);

public sealed class SkuConverter : JsonConverter<Sku>
{
    public override Sku Read(ref Utf8JsonReader reader, Type typeToConvert, JsonSerializerOptions options)
    {
        var s = reader.GetString();
        if (string.IsNullOrEmpty(s) || s.Contains(' ')) throw new JsonException($"Invalid SKU '{s}'.");
        return new Sku(s);
    }
    public override void Write(Utf8JsonWriter writer, Sku value, JsonSerializerOptions options) => writer.WriteStringValue(value.Value);
}

// Money as "12.50 EUR"
[JsonConverter(typeof(MoneyConverter))]
public readonly record struct Money(decimal Amount, string Currency);

public sealed class MoneyConverter : JsonConverter<Money>
{
    public override Money Read(ref Utf8JsonReader reader, Type typeToConvert, JsonSerializerOptions options)
    {
        var parts = reader.GetString()!.Split(' ');
        return new Money(decimal.Parse(parts[0], CultureInfo.InvariantCulture), parts[1]);
    }
    public override void Write(Utf8JsonWriter writer, Money value, JsonSerializerOptions options)
        => writer.WriteStringValue(string.Create(CultureInfo.InvariantCulture, $"{value.Amount:0.00} {value.Currency}"));
}

// A converter registered in options: DateTimeOffset as Unix seconds
public sealed class UnixDateConverter : JsonConverter<DateTimeOffset>
{
    public override DateTimeOffset Read(ref Utf8JsonReader reader, Type typeToConvert, JsonSerializerOptions options)
        => DateTimeOffset.FromUnixTimeSeconds(reader.GetInt64());
    public override void Write(Utf8JsonWriter writer, DateTimeOffset value, JsonSerializerOptions options)
        => writer.WriteNumberValue(value.ToUnixTimeSeconds());
}
```

```console
$ dotnet run json/converters.cs
{"Sku":"BOOK-01","Price":"12.50 EUR","ShippedAt":1796688000}
Shipment { Sku = Sku { Value = BOOK-01 }, Price = Money { Amount = 12.50, Currency = EUR }, ShippedAt = 12/08/2026 00:00:00 +00:00 }
JsonException: Invalid SKU 'bad sku'.
```

A converter that throws `JsonException` gets the JSON path and position appended to the message automatically. Converter precedence: a `[JsonConverter]` on a property wins over one in `options.Converters`, which wins over a `[JsonConverter]` on the type.

### Polymorphism

Serializing a value through a base type writes only the base type's properties, and the deserializer cannot know which derived type to create. Polymorphic serialization adds a *type discriminator* property (`$type` by default).

```csharp
// file: json/polymorphism.cs
#:property PublishAot=false
using System.Text.Json;
using System.Text.Json.Serialization;

var options = new JsonSerializerOptions(JsonSerializerDefaults.Web);

List<PaymentMethod> methods = [new Card("4111", 12, 2028), new BankTransfer("IT60X0542811101000000123456")];
string json = JsonSerializer.Serialize(methods, options);
Console.WriteLine(json);
foreach (var m in JsonSerializer.Deserialize<List<PaymentMethod>>(json, options)!)
    Console.WriteLine($"  {m.GetType().Name}: {m}");

// C# 15 closed hierarchy: derived types are inferred (.NET 11), the discriminator is the type name
OrderEvent evt = new OrderShipped(42, "DHL");
string evtJson = JsonSerializer.Serialize(evt, options);
Console.WriteLine(evtJson);
Console.WriteLine(JsonSerializer.Deserialize<OrderEvent>(evtJson, options));

try { JsonSerializer.Deserialize<PaymentMethod>("""{"kind":"crypto"}""", options); }
catch (JsonException e) { Console.WriteLine(e.Message.Split(". ")[0]); }
try { JsonSerializer.Deserialize<PaymentMethod>("""{"iban":"IT60"}""", options); }       // no discriminator at all
catch (NotSupportedException e) { Console.WriteLine(e.Message.Split(". ")[0]); }

[JsonPolymorphic(TypeDiscriminatorPropertyName = "kind")]
[JsonDerivedType(typeof(Card), "card")]
[JsonDerivedType(typeof(BankTransfer), "bank")]
public abstract record PaymentMethod;
public record Card(string Last4, int ExpMonth, int ExpYear) : PaymentMethod;
public record BankTransfer(string Iban) : PaymentMethod;

[JsonPolymorphic(InferClosedTypePolymorphism = true)]
public closed record OrderEvent(int OrderId);
public record OrderPlaced(int OrderId, decimal Total) : OrderEvent(OrderId);
public record OrderShipped(int OrderId, string Carrier) : OrderEvent(OrderId);
```

```console
$ dotnet run json/polymorphism.cs
[{"kind":"card","last4":"4111","expMonth":12,"expYear":2028},{"kind":"bank","iban":"IT60X0542811101000000123456"}]
  Card: Card { Last4 = 4111, ExpMonth = 12, ExpYear = 2028 }
  BankTransfer: BankTransfer { Iban = IT60X0542811101000000123456 }
{"$type":"OrderShipped","carrier":"DHL","orderId":42}
OrderShipped { OrderId = 42, Carrier = DHL }
Read unrecognized type discriminator id 'crypto'
The JSON payload for polymorphic interface or abstract type 'PaymentMethod' must specify a type discriminator
```

The discriminator must be the **first** property in the JSON object unless you set `AllowOutOfOrderMetadataProperties = true` (.NET 9), because the reader decides which type to create before reading the rest. Polymorphism is opt-in by design: deserializing arbitrary type names from input (as the old `BinaryFormatter` and some Newtonsoft settings did) is a remote-code-execution risk.

### Union types (C# 15)

In .NET 11, STJ serializes a C# union as its active case, without a wrapper. For deserialization, primitive cases are recognized by JSON token type; object cases need a *type classifier*, such as the built-in structural classifier that picks the case whose properties match.

```csharp
// file: json/unions.cs
#:property PublishAot=false
using System.Text.Json;
using System.Text.Json.Serialization;

IdOrName a = 42, b = "ann";
Console.WriteLine($"{JsonSerializer.Serialize(a)} {JsonSerializer.Serialize(b)}");
Console.WriteLine(JsonSerializer.Deserialize<IdOrName>("\"bob\"").Value);
Console.WriteLine(JsonSerializer.Deserialize<IdOrName>("7").Value);

Contact c = new Email("ann@example.com");
Console.WriteLine(JsonSerializer.Serialize(c));
Console.WriteLine(JsonSerializer.Deserialize<Contact>("""{"Number":"+39 011 123"}""").Value);

public union IdOrName(int, string);

public record Email(string Address);
public record Phone(string Number);
[JsonUnion(TypeClassifier = typeof(JsonUnionTypeStructuralClassifier))]
public union Contact(Email, Phone);
```

```console
$ dotnet run json/unions.cs
42 "ann"
bob
7
{"Address":"ann@example.com"}
Phone { Number = +39 011 123 }
```

With `JsonSerializerDefaults.Web`, numbers may be read from strings, so a JSON string is ambiguous for `IdOrName(int, string)` and deserialization throws. Use default number handling for such unions, or a custom classifier.

### Source generation and Native AOT

The source generator creates serialization code at compile time from a `partial` class deriving from `JsonSerializerContext`. Benefits: works with Native AOT and trimming, faster startup (no reflection), and the fastest serialization (with `GenerationMode = Serialization`, it writes straight to `Utf8JsonWriter`). This example runs with the file-based app default `PublishAot=true`:

```csharp
// file: json/sourcegen.cs
using System.Text.Json;
using System.Text.Json.Serialization;

var order = new OrderResponse(1, "Ann", OrderStatus.Paid, 59.90m, [new("BOOK", 2)]);

// Pass the generated JsonTypeInfo<T>: no reflection at all
string json = JsonSerializer.Serialize(order, OrdersJsonContext.Default.OrderResponse);
Console.WriteLine(json);
var back = JsonSerializer.Deserialize(json, OrdersJsonContext.Default.OrderResponse)!;
Console.WriteLine(back.Lines[0]);

// The context also exposes options that match its settings (Web defaults, string enums).
// GetTypeInfo<T>() (.NET 11) returns typed metadata from any options instance.
JsonSerializerOptions options = OrdersJsonContext.Default.Options;
Console.WriteLine(JsonSerializer.Serialize(new List<OrderLine> { new("PEN", 5) }, options.GetTypeInfo<List<OrderLine>>()));

public enum OrderStatus { New, Paid, Shipped, Cancelled }
public record OrderLine(string Sku, int Quantity);
public record OrderResponse(int Id, string Customer, OrderStatus Status, decimal Total, List<OrderLine> Lines);

[JsonSourceGenerationOptions(JsonSerializerDefaults.Web, UseStringEnumConverter = true, WriteIndented = false)]
[JsonSerializable(typeof(OrderResponse))]
[JsonSerializable(typeof(List<OrderLine>))]
internal partial class OrdersJsonContext : JsonSerializerContext;
```

```console
$ dotnet run json/sourcegen.cs
{"id":1,"customer":"Ann","status":"Paid","total":59.90,"lines":[{"sku":"BOOK","quantity":2}]}
OrderLine { Sku = BOOK, Quantity = 2 }
[{"sku":"PEN","quantity":5}]
```

Passing source-generated options to an overload that takes plain `JsonSerializerOptions` (for example `JsonSerializer.Serialize(list, options)`) works at run time, but the compiler still warns (IL2026/IL3050) because that overload *could* fall back to reflection. Passing a `JsonTypeInfo<T>` keeps the code provably AOT-safe.

Every root type you serialize must be listed with `[JsonSerializable]` (types reachable from it are included automatically). In ASP.NET Core you register the context with `builder.Services.ConfigureHttpJsonOptions(o => o.SerializerOptions.TypeInfoResolverChain.Insert(0, OrdersJsonContext.Default))` ([guide 07](07-aspnet-core.md)). [Guide 10](10-performance-and-low-level.md) explains trimming and AOT in depth.

### JsonNode: a mutable DOM

Use `JsonNode` when there is no class for the data: reading a few values from a large payload, editing JSON, building JSON dynamically.

```csharp
// file: json/jsonnode.cs
#:property PublishAot=false
using System.Text.Json;
using System.Text.Json.Nodes;

JsonNode root = JsonNode.Parse("""
    {
      "order": { "id": 42, "customer": { "name": "Ann", "tags": ["vip"] } },
      "lines": [ { "sku": "BOOK", "qty": 2 }, { "sku": "PEN", "qty": 10 } ]
    }
    """)!;

int id = root["order"]!["id"]!.GetValue<int>();
string name = (string)root["order"]!["customer"]!["name"]!;          // explicit conversion operators
Console.WriteLine($"order {id} for {name}, {root["lines"]!.AsArray().Count} lines");
Console.WriteLine($"missing path is null: {root["order"]?["shipping"]?["city"] is null}");

// Modify
root["order"]!["status"] = "Paid";
root["order"]!["customer"]!["tags"]!.AsArray().Add("returning");
root["lines"]!.AsArray().RemoveAt(1);
root["meta"] = new JsonObject { ["source"] = "api", ["version"] = 2 };

Console.WriteLine(root.ToJsonString(new JsonSerializerOptions { WriteIndented = true }));

// Sum quantities by walking the array
var qty = root["lines"]!.AsArray().Sum(l => l!["qty"]!.GetValue<int>());
Console.WriteLine($"total qty {qty}");

// Compare two JSON documents structurally (.NET 9)
Console.WriteLine(JsonNode.DeepEquals(JsonNode.Parse("""{"a":1,"b":[1,2]}"""), JsonNode.Parse("""{ "b":[1,2], "a":1 }""")));
```

```console
$ dotnet run json/jsonnode.cs
order 42 for Ann, 2 lines
missing path is null: True
{
  "order": {
    "id": 42,
    "customer": {
      "name": "Ann",
      "tags": [
        "vip",
        "returning"
      ]
    },
    "status": "Paid"
  },
  "lines": [
    {
      "sku": "BOOK",
      "qty": 2
    }
  ],
  "meta": {
    "source": "api",
    "version": 2
  }
}
total qty 2
True
```

Creating a `JsonNode` from a .NET value (`root["x"] = "Paid"`, `array.Add("returning")`) goes through the serializer, so it needs reflection or a `JsonSerializerContext` too; with the file-based app default `PublishAot=true` it throws `NotSupportedException`. That is why this example sets `PublishAot=false`. Parsing and reading do not have this limitation.

### JsonDocument: a fast read-only DOM

`JsonDocument` parses into a pooled buffer and exposes `JsonElement` structs. It is faster and allocates less than `JsonNode`, but it is read-only and **must be disposed** (it rents memory from a pool).

```csharp
// file: json/jsondocument.cs
using System.Text.Json;

string json = """{"orders":[{"id":1,"total":37.0,"status":"Paid"},{"id":2,"total":45,"status":"Shipped"},{"id":3,"total":12.5,"status":"Paid"}]}""";

using JsonDocument doc = JsonDocument.Parse(json);
JsonElement orders = doc.RootElement.GetProperty("orders");
Console.WriteLine($"kind {orders.ValueKind}, length {orders.GetArrayLength()}");

decimal paid = 0;
foreach (JsonElement o in orders.EnumerateArray())
{
    if (o.GetProperty("status").ValueEquals("Paid"))      // compares UTF-8 without allocating a string
        paid += o.GetProperty("total").GetDecimal();
}
Console.WriteLine($"paid total {paid}");

if (!doc.RootElement.TryGetProperty("customer", out _)) Console.WriteLine("no customer property");
foreach (JsonProperty p in orders[0].EnumerateObject())
    Console.Write($"{p.Name}:{p.Value.ValueKind} ");
Console.WriteLine();
```

```console
$ dotnet run json/jsondocument.cs
kind Array, length 3
paid total 49.5
no customer property
id:Number total:Number status:String
```

### Streaming: Utf8JsonWriter, Utf8JsonReader and async streams

For huge documents or the last bit of performance, write and read tokens directly. Both are ref structs that work on UTF-8 bytes.

```csharp
// file: json/streaming.cs
using System.Buffers;
using System.Text;
using System.Text.Json;

// Writer: into a pooled buffer
var buffer = new ArrayBufferWriter<byte>();
using (var writer = new Utf8JsonWriter(buffer, new JsonWriterOptions { Indented = false }))
{
    writer.WriteStartObject();
    writer.WriteString("event"u8, "order.placed"u8);     // UTF-8 literals avoid transcoding
    writer.WriteNumber("orderId", 42);
    writer.WriteStartArray("skus");
    foreach (var sku in new[] { "BOOK", "PEN" }) writer.WriteStringValue(sku);
    writer.WriteEndArray();
    writer.WriteEndObject();
}
string json = Encoding.UTF8.GetString(buffer.WrittenSpan);
Console.WriteLine(json);

// Reader: token by token, forward only
var reader = new Utf8JsonReader(buffer.WrittenSpan);
while (reader.Read())
{
    string value = reader.TokenType switch
    {
        JsonTokenType.PropertyName or JsonTokenType.String => reader.GetString()!,
        JsonTokenType.Number => reader.GetInt32().ToString(),
        _ => "",
    };
    Console.Write($"{reader.TokenType}{(value.Length > 0 ? "=" + value : "")} ");
}
Console.WriteLine();

// Async streaming over a Stream: elements are deserialized as they arrive
var stream = new MemoryStream("""[{"Id":1},{"Id":2},{"Id":3}]"""u8.ToArray());
await foreach (var item in JsonSerializer.DeserializeAsyncEnumerable(stream, ItemContext.Default.Item))
    Console.Write($"item {item!.Id}; ");
Console.WriteLine();

// JSON Lines (.NET 11): one JSON value per line
var output = new MemoryStream();
await JsonSerializer.SerializeAsyncEnumerable(output, Items(), ItemContext.Default.Item, topLevelValues: true);
Console.Write(Encoding.UTF8.GetString(output.ToArray()));

static async IAsyncEnumerable<Item> Items()
{
    for (int i = 1; i <= 3; i++) { await Task.Yield(); yield return new Item(i); }
}

public record Item(int Id);

[System.Text.Json.Serialization.JsonSerializable(typeof(Item))]
internal partial class ItemContext : System.Text.Json.Serialization.JsonSerializerContext;
```

```console
$ dotnet run json/streaming.cs
{"event":"order.placed","orderId":42,"skus":["BOOK","PEN"]}
StartObject PropertyName=event String=order.placed PropertyName=orderId Number=42 PropertyName=skus StartArray String=BOOK String=PEN EndArray EndObject
item 1; item 2; item 3;
{"Id":1}
{"Id":2}
{"Id":3}
```

Reading files and HTTP bodies: use `JsonSerializer.DeserializeAsync(stream, ...)` and `SerializeAsync(stream, ...)` instead of reading everything into a string first. `HttpClient` has helpers (`GetFromJsonAsync`, `PostAsJsonAsync`) in `System.Net.Http.Json` ([guide 07](07-aspnet-core.md)).

### Cycles and reference handling

```csharp
// file: json/cycles.cs
#:property PublishAot=false
using System.Text.Json;
using System.Text.Json.Serialization;

var team = new Team { Name = "Core" };
var ann = new Member { Name = "Ann", Team = team };
team.Members.Add(ann);

try { JsonSerializer.Serialize(team); }
catch (JsonException e) { Console.WriteLine(e.Message.Split('.')[0]); }

Console.WriteLine(JsonSerializer.Serialize(team, new JsonSerializerOptions { ReferenceHandler = ReferenceHandler.IgnoreCycles }));
Console.WriteLine(JsonSerializer.Serialize(team, new JsonSerializerOptions { ReferenceHandler = ReferenceHandler.Preserve }));

class Team { public string Name { get; set; } = ""; public List<Member> Members { get; } = []; }
class Member { public string Name { get; set; } = ""; public Team? Team { get; set; } }
```

```console
$ dotnet run json/cycles.cs
A possible object cycle was detected
{"Name":"Core","Members":[{"Name":"Ann","Team":null}]}
{"$id":"1","Name":"Core","Members":{"$id":"2","$values":[{"$id":"3","Name":"Ann","Team":{"$ref":"1"}}]}}
```

Cycles usually mean you are serializing domain or EF Core entities directly. Map them to DTO records instead ([guide 07](07-aspnet-core.md), [guide 08](08-data-access-and-ef-core.md)).

### Newtonsoft.Json differences

Many codebases still use Newtonsoft.Json (Json.NET). Moving to STJ, watch for: case-sensitive property matching by default; no automatic conversion of numbers in strings (outside Web defaults); stricter JSON (no comments, trailing commas, single quotes unless enabled); no `$type` handling unless configured with `[JsonDerivedType]`; `JObject` maps to `JsonNode`; `[JsonProperty("x")]` becomes `[JsonPropertyName("x")]`; and private setters need `[JsonInclude]`.

---

## 15. Files, directories and paths

`System.IO` has three levels of file APIs: one-call helpers on `File` (read or write a whole file), streams for large or binary data ([section 16](#16-streams-readers-and-writers)), and `FileInfo`/`DirectoryInfo` objects for metadata. All have async versions (`ReadAllTextAsync`, ...) for servers ([guide 03](03-async-and-concurrency.md)).

### Reading and writing whole files

```csharp
// file: files.cs
Directory.CreateDirectory("data");
string path = Path.Combine("data", "orders.csv");

File.WriteAllText(path, "id,total\n1,37.0\n");             // UTF-8 without BOM, overwrites
File.AppendAllLines(path, ["2,45.0", "3,12.5"]);
Console.WriteLine(File.ReadAllText(path).ReplaceLineEndings(" | "));

string[] lines = File.ReadAllLines(path);
Console.WriteLine($"{lines.Length} lines, header '{lines[0]}'");

// ReadLines is lazy: it streams one line at a time (good for big files)
decimal sum = File.ReadLines(path).Skip(1).Sum(l => decimal.Parse(l.Split(',')[1], System.Globalization.CultureInfo.InvariantCulture));
Console.WriteLine($"sum {sum}");

File.WriteAllBytes(Path.Combine("data", "blob.bin"), [1, 2, 3, 255]);
Console.WriteLine($"bytes: {Convert.ToHexString(File.ReadAllBytes(Path.Combine("data", "blob.bin")))}");

// Copy, move, delete, exists, metadata
File.Copy(path, Path.Combine("data", "copy.csv"), overwrite: true);
File.Move(Path.Combine("data", "copy.csv"), Path.Combine("data", "moved.csv"), overwrite: true);
Console.WriteLine($"exists copy: {File.Exists(Path.Combine("data", "copy.csv"))}, moved: {File.Exists(Path.Combine("data", "moved.csv"))}");
var info = new FileInfo(path);
Console.WriteLine($"{info.Name}: {info.Length} bytes, extension {info.Extension}, read-only {info.IsReadOnly}");
File.Delete(Path.Combine("data", "moved.csv"));                 // no error if missing

// Missing files throw
try { File.ReadAllText(Path.Combine("data", "nope.txt")); }
catch (FileNotFoundException e) { Console.WriteLine($"{e.GetType().Name}: {Path.GetFileName(e.FileName)}"); }
```

```console
$ dotnet run files.cs
id,total | 1,37.0 | 2,45.0 | 3,12.5 |
4 lines, header 'id,total'
sum 94.5
bytes: 010203FF
exists copy: False, moved: True
orders.csv: 30 bytes, extension .csv, read-only False
FileNotFoundException: nope.txt
```

`File.Exists` followed by `File.ReadAllText` is a race: the file can disappear in between. Just try the operation and catch `FileNotFoundException`/`IOException`.

### Paths

Never concatenate paths with `"/"` or `"\\"`. `Path` handles separators and edge cases for the current OS.

```csharp
// file: paths.cs
string p = Path.Combine("data", "reports", "2026", "summary.final.pdf");
Console.WriteLine(p);
Console.WriteLine($"file {Path.GetFileName(p)} | name {Path.GetFileNameWithoutExtension(p)} | ext {Path.GetExtension(p)} | dir {Path.GetDirectoryName(p)}");
Console.WriteLine($"ChangeExtension: {Path.ChangeExtension(p, ".txt")}");
Console.WriteLine($"Combine with rooted second part: {Path.Combine("data", "/etc/passwd")}");   // the second path wins!
Console.WriteLine($"Join does not do that: {Path.Join("data", "/etc/passwd")}");
Console.WriteLine($"IsPathRooted: {Path.IsPathRooted("/tmp")}, separator '{Path.DirectorySeparatorChar}'");
Console.WriteLine($"GetRelativePath: {Path.GetRelativePath("/srv/app", "/srv/app/data/x.json")}");
Console.WriteLine($"Normalize: {Path.GetFullPath("/srv/app/../data/./x.json")}");
Console.WriteLine($"Invalid file name chars include '/': {Path.GetInvalidFileNameChars().Contains('/')}");

// Guard against path traversal when combining user input
static string SafeCombine(string root, string userPath)
{
    var full = Path.GetFullPath(Path.Join(root, userPath));
    if (!full.StartsWith(Path.GetFullPath(root) + Path.DirectorySeparatorChar, StringComparison.Ordinal))
        throw new UnauthorizedAccessException($"'{userPath}' escapes the root");
    return full;
}
Console.WriteLine(SafeCombine("/srv/uploads", "a/b.txt"));
try { SafeCombine("/srv/uploads", "../../etc/passwd"); }
catch (UnauthorizedAccessException e) { Console.WriteLine(e.Message); }
```

```console
$ dotnet run paths.cs
data/reports/2026/summary.final.pdf
file summary.final.pdf | name summary.final | ext .pdf | dir data/reports/2026
ChangeExtension: data/reports/2026/summary.final.txt
Combine with rooted second part: /etc/passwd
Join does not do that: data/etc/passwd
IsPathRooted: True, separator '/'
GetRelativePath: data/x.json
Normalize: /srv/data/x.json
Invalid file name chars include '/': True
/srv/uploads/a/b.txt
'../../etc/passwd' escapes the root
```

`Path.Combine` silently discards everything before an absolute second argument, which turns user input like `/etc/passwd` into a path traversal bug. Use `Path.Join` plus a check like `SafeCombine` when any part comes from outside.

### Directories, enumeration and temporary files

```csharp
// file: directories.cs
var root = Directory.CreateDirectory("tree");
Directory.CreateDirectory(Path.Combine("tree", "a", "b"));
File.WriteAllText(Path.Combine("tree", "one.txt"), "1");
File.WriteAllText(Path.Combine("tree", "a", "two.txt"), "22");
File.WriteAllText(Path.Combine("tree", "a", "b", "three.log"), "333");

// Enumerate (lazy) vs Get (array); search patterns and recursion
foreach (var f in Directory.EnumerateFiles("tree", "*.txt", SearchOption.AllDirectories).Order())
    Console.WriteLine($"txt: {f}");

var options = new EnumerationOptions { RecurseSubdirectories = true, MatchCasing = MatchCasing.CaseInsensitive, IgnoreInaccessible = true };
Console.WriteLine($"all files: {Directory.GetFiles("tree", "*", options).Length}, dirs: {Directory.GetDirectories("tree", "*", SearchOption.AllDirectories).Length}");

// DirectoryInfo gives sizes and dates
long total = root.EnumerateFiles("*", SearchOption.AllDirectories).Sum(f => f.Length);
Console.WriteLine($"total size {total} bytes");

// Temporary files and folders
string tempFile = Path.GetTempFileName();                  // creates an empty unique file
string tempDir = Directory.CreateTempSubdirectory("orders-").FullName;   // .NET 7
Console.WriteLine($"temp file exists: {File.Exists(tempFile)}, temp dir name starts with orders-: {Path.GetFileName(tempDir).StartsWith("orders-")}");
File.Delete(tempFile);
Directory.Delete(tempDir);

Directory.Delete("tree", recursive: true);
Console.WriteLine($"tree deleted: {!Directory.Exists("tree")}");
```

```console
$ dotnet run directories.cs
txt: tree/a/two.txt
txt: tree/one.txt
all files: 3, dirs: 2
total size 6 bytes
temp file exists: True, temp dir name starts with orders-: True
tree deleted: True
```

Temporary files are not deleted automatically. Delete them in a `finally`, or open them with `FileOptions.DeleteOnClose`. For secrets, avoid temp files entirely.

### FileSystemWatcher

`FileSystemWatcher` raises events when files change. Events arrive on a thread-pool thread, can be duplicated (an editor may write a file several times) and can be lost if the internal buffer overflows, so treat them as hints and re-scan the directory when in doubt.

```csharp
// file: watcher.cs
Directory.CreateDirectory("inbox");
var created = new TaskCompletionSource<string>();

using var watcher = new FileSystemWatcher("inbox", "*.json")
{
    NotifyFilter = NotifyFilters.FileName | NotifyFilters.LastWrite,
    EnableRaisingEvents = true,
};
watcher.Created += (_, e) => created.TrySetResult(e.Name!);
watcher.Error += (_, e) => Console.WriteLine($"watcher error: {e.GetException().Message}");

File.WriteAllText(Path.Combine("inbox", "ignored.txt"), "x");     // filtered out
File.WriteAllText(Path.Combine("inbox", "order-1.json"), "{}");

var name = await created.Task.WaitAsync(TimeSpan.FromSeconds(5));
Console.WriteLine($"created: {name}");
Directory.Delete("inbox", recursive: true);
```

```console
$ dotnet run watcher.cs
created: order-1.json
```

---

## 16. Streams, readers and writers

A `Stream` is a sequence of bytes you read or write in chunks. Everything that moves bytes in .NET is a stream: files, network sockets, HTTP bodies, compression, encryption, memory buffers.

| Stream | Backed by |
|---|---|
| `FileStream` | A file |
| `MemoryStream` | A growable `byte[]` |
| `NetworkStream`, `SslStream` | A socket, TLS |
| `GZipStream`, `BrotliStream`, `ZLibStream`, `DeflateStream`, `ZstandardStream` | Compression wrapper around another stream |
| `CryptoStream` | Encryption/hashing wrapper |
| `BufferedStream` | Adds a buffer to an unbuffered stream |
| `PipeStream` (`NamedPipeServerStream`, `AnonymousPipeServerStream`) | Inter-process pipes |
| `UnmanagedMemoryStream` | Native memory |

Key members: `Read(Span<byte>)`, `Write(ReadOnlySpan<byte>)`, `ReadAsync`/`WriteAsync`, `CopyTo(Async)`, `Flush`, `Seek`, `Position`, `Length`, `CanRead`/`CanWrite`/`CanSeek`, `ReadExactly` (.NET 7). Text sits on top: `StreamReader` decodes bytes to characters, `StreamWriter` encodes characters to bytes. `BinaryReader`/`BinaryWriter` read and write primitive values.

```csharp
// file: streams.cs
using System.Text;

// Write text through a StreamWriter on a FileStream
using (var fs = new FileStream("log.txt", FileMode.Create, FileAccess.Write, FileShare.Read, bufferSize: 4096))
using (var writer = new StreamWriter(fs, Encoding.UTF8))   // Encoding.UTF8 writes a BOM; new UTF8Encoding(false) does not
{
    writer.WriteLine("first line");
    writer.WriteLine($"second line {42}");
}   // Dispose flushes the writer and closes the file

// Read it back line by line
using (var reader = new StreamReader("log.txt"))           // detects the BOM
{
    string? line;
    while ((line = reader.ReadLine()) is not null)
        Console.WriteLine($"read: {line}");
}
Console.WriteLine($"file starts with BOM: {File.ReadAllBytes("log.txt")[0] == 0xEF}");

// Raw bytes: Read may return FEWER bytes than requested; ReadExactly loops for you
using var ms = new MemoryStream(Enumerable.Range(0, 10).Select(i => (byte)i).ToArray());
var buffer = new byte[4];
int n = ms.Read(buffer);
Console.WriteLine($"Read returned {n}: {Convert.ToHexString(buffer, 0, n)}");
ms.ReadExactly(buffer);
Console.WriteLine($"ReadExactly: {Convert.ToHexString(buffer)}; position {ms.Position} of {ms.Length}");
ms.Seek(-1, SeekOrigin.End);
Console.WriteLine($"last byte {ms.ReadByte()}, then {ms.ReadByte()} (-1 = end of stream)");

// BinaryWriter / BinaryReader for compact binary formats
using (var bw = new BinaryWriter(File.Create("data.bin")))
{
    bw.Write(42); bw.Write(3.5); bw.Write("hello"); bw.Write(true);
}
using (var br = new BinaryReader(File.OpenRead("data.bin")))
    Console.WriteLine($"binary: {br.ReadInt32()} {br.ReadDouble()} {br.ReadString()} {br.ReadBoolean()} ({new FileInfo("data.bin").Length} bytes)");

// CopyTo between streams
using var source = new MemoryStream("copy me"u8.ToArray());
using var target = new MemoryStream();
source.CopyTo(target);
Console.WriteLine(Encoding.UTF8.GetString(target.ToArray()));
```

```console
$ dotnet run streams.cs
read: first line
read: second line 42
file starts with BOM: True
Read returned 4: 00010203
ReadExactly: 04050607; position 8 of 10
last byte 9, then -1 (-1 = end of stream)
binary: 42 3.5 hello True (19 bytes)
copy me
```

`Stream.Read` returns as soon as *some* data is available: on a network stream, asking for 4,096 bytes may return 1. Loop until you have what you need, or use `ReadExactly`/`ReadAtLeast`. This is the most common stream bug.

### Async file I/O and large files

```csharp
// file: asyncfiles.cs
using System.Text;

// Async helpers for whole files
await File.WriteAllTextAsync("big.txt", string.Join('\n', Enumerable.Range(1, 100_000).Select(i => $"line {i}")));

// Stream a large file without loading it into memory
await using var stream = new FileStream("big.txt", new FileStreamOptions
{
    Mode = FileMode.Open,
    Access = FileAccess.Read,
    Options = FileOptions.Asynchronous | FileOptions.SequentialScan,
    BufferSize = 64 * 1024,
});
using var reader = new StreamReader(stream, Encoding.UTF8);
int count = 0; long chars = 0;
while (await reader.ReadLineAsync() is { } line)
{
    count++;
    chars += line.Length;
}
Console.WriteLine($"{count} lines, {chars} characters");

// File.ReadLinesAsync (.NET 7) returns IAsyncEnumerable<string>
int matches = 0;
await foreach (var line in File.ReadLinesAsync("big.txt"))
    if (line.EndsWith("000")) matches++;
Console.WriteLine($"{matches} lines end with 000");
```

```console
$ dotnet run asyncfiles.cs
100000 lines, 988895 characters
100 lines end with 000
```

.NET 11 adds small adapters that save boilerplate: `StringStream` (a read-only stream over a string in a given encoding), `ReadOnlyMemoryStream` and `WritableMemoryStream` over memory, and `ReadOnlySequenceStream`.

### Pipes and System.IO.Pipelines (brief)

*Pipes* connect processes. Named pipes (`NamedPipeServerStream`/`NamedPipeClientStream`) work on Windows and, implemented with Unix domain sockets, on Linux and macOS; anonymous pipes connect a parent and a child process. A minimal round trip inside one process:

```csharp
// file: namedpipe.cs
using System.IO.Pipes;

var name = "orders-demo-" + Environment.ProcessId;
await using var server = new NamedPipeServerStream(name, PipeDirection.InOut);
await using var client = new NamedPipeClientStream(".", name, PipeDirection.InOut);

var accept = server.WaitForConnectionAsync();
await client.ConnectAsync();
await accept;

using var writer = new StreamWriter(client) { AutoFlush = true };
using var reader = new StreamReader(server);
await writer.WriteLineAsync("PING order 42");
Console.WriteLine($"server received: {await reader.ReadLineAsync()}");
```

```console
$ dotnet run namedpipe.cs
server received: PING order 42
```

`System.IO.Pipelines` (`PipeReader`/`PipeWriter`) is a different thing: a high-performance buffer-management API for parsing network protocols without copying. Kestrel uses it, and since .NET 10 `JsonSerializer` can read from a `PipeReader` directly. It is covered with other performance APIs in [guide 10](10-performance-and-low-level.md).

---

## 17. Compression and archives

```csharp
// file: compression.cs
using System.IO.Compression;
using System.Text;

byte[] original = Encoding.UTF8.GetBytes(string.Concat(Enumerable.Repeat("order,42,BOOK,12.50\n", 500)));
Console.WriteLine($"original: {original.Length} bytes");

foreach (var (name, compress, decompress) in new (string, Func<Stream, Stream>, Func<Stream, Stream>)[]
{
    ("GZip",   s => new GZipStream(s, CompressionLevel.Optimal, leaveOpen: true),   s => new GZipStream(s, CompressionMode.Decompress)),
    ("Brotli", s => new BrotliStream(s, CompressionLevel.Optimal, leaveOpen: true), s => new BrotliStream(s, CompressionMode.Decompress)),
    ("ZLib",   s => new ZLibStream(s, CompressionLevel.SmallestSize, leaveOpen: true), s => new ZLibStream(s, CompressionMode.Decompress)),
    ("Zstd",   s => new ZstandardStream(s, CompressionLevel.Optimal, leaveOpen: true), s => new ZstandardStream(s, CompressionMode.Decompress)),
})
{
    using var packed = new MemoryStream();
    using (var c = compress(packed)) c.Write(original);          // dispose the compressor to flush the final block
    long size = packed.Length;
    packed.Position = 0;
    using var unpacked = new MemoryStream();
    using (var d = decompress(packed)) d.CopyTo(unpacked);
    Console.WriteLine($"{name,-6} {size,5} bytes, round trip ok: {unpacked.ToArray().AsSpan().SequenceEqual(original)}");
}
```

```console
$ dotnet run compression.cs
original: 10000 bytes
GZip     125 bytes, round trip ok: True
Brotli    32 bytes, round trip ok: True
ZLib      74 bytes, round trip ok: True
Zstd      37 bytes, round trip ok: True
```

| Format | Class | Notes |
|---|---|---|
| GZip | `GZipStream` | `.gz` files, HTTP `Content-Encoding: gzip`; universal |
| Deflate / ZLib | `DeflateStream`, `ZLibStream` | Raw deflate; zlib adds a header and checksum |
| Brotli | `BrotliStream`, `BrotliEncoder` | Better ratio for text, HTTP `br`; slower at high levels |
| Zstandard | `ZstandardStream` (.NET 11) | Fast with a good ratio; dictionaries for small messages |
| ZIP | `ZipArchive`, `ZipFile` | Multi-file archives |
| Tar | `TarFile`, `TarReader`, `TarWriter` (.NET 7) | Unix archives, often combined with GZip |

The most common compression bug is reading the output before disposing the compressing stream: the last block is written only on `Dispose` (or `Flush` with `ZLibStream`/`GZipStream` in recent versions), so the data looks truncated.

### ZIP archives

```csharp
// file: zip.cs
using System.IO.Compression;

Directory.CreateDirectory("export");
File.WriteAllText(Path.Combine("export", "orders.csv"), "id,total\n1,37.0\n");
File.WriteAllText(Path.Combine("export", "readme.txt"), "Monthly export");
if (File.Exists("export.zip")) File.Delete("export.zip");

// Whole folder in one call
ZipFile.CreateFromDirectory("export", "export.zip", CompressionLevel.Optimal, includeBaseDirectory: false);

// Read and add entries with ZipArchive
using (var zip = ZipFile.Open("export.zip", ZipArchiveMode.Update))
{
    var entry = zip.CreateEntry("notes/summary.txt");
    using (var writer = new StreamWriter(entry.Open())) writer.Write("2 files exported");
}   // the archive is written when it is disposed

using (var zip = ZipFile.OpenRead("export.zip"))
{
    foreach (var e in zip.Entries.OrderBy(e => e.FullName))
        Console.WriteLine($"{e.FullName,-18} {e.Length,4} bytes -> {e.CompressedLength,4} compressed");
    using var reader = new StreamReader(zip.GetEntry("notes/summary.txt")!.Open());
    Console.WriteLine($"summary: {reader.ReadToEnd()}");
}

// Extract safely: ExtractToDirectory rejects entries that would escape the target folder
ZipFile.ExtractToDirectory("export.zip", "unzipped", overwriteFiles: true);
Console.WriteLine(string.Join(", ", Directory.GetFiles("unzipped", "*", SearchOption.AllDirectories).Select(Path.GetFileName).Order()));
```

```console
$ dotnet run zip.cs
notes/summary.txt    16 bytes ->   18 compressed
orders.csv           16 bytes ->   18 compressed
readme.txt           14 bytes ->   16 compressed
summary: 2 files exported
orders.csv, readme.txt, summary.txt
```

Tiny files can get *bigger* when compressed (each deflate stream has a few bytes of overhead), as the output shows; ZIP stores such entries with `CompressionLevel.NoCompression` if you ask for it.

When you extract entries yourself (`entry.ExtractToFile(...)`), validate each `FullName` against path traversal ("zip slip"), as in `SafeCombine` in [section 15](#15-files-directories-and-paths). .NET 10 added async ZIP APIs (`ZipFile.CreateFromDirectoryAsync`, `ZipArchive.CreateAsync`, `entry.OpenAsync`), and .NET 11 adds password-protected entries and `ZipArchiveEntry.Open(FileAccess)`.

---

## 18. Regular expressions

`System.Text.RegularExpressions.Regex` implements Perl-style regular expressions. Three implementation strategies exist:

| Engine | How | Use when |
|---|---|---|
| Interpreter (default) | Parses the pattern into opcodes at run time | One-off patterns |
| `RegexOptions.Compiled` | Generates IL at run time | Hot patterns in long-running apps (slower startup) |
| **Source generator** `[GeneratedRegex]` | Generates C# at compile time | **Default for fixed patterns**: fastest, AOT-friendly, debuggable |
| `RegexOptions.NonBacktracking` | Automaton-based, linear time | Untrusted patterns or input (no catastrophic backtracking) |

```csharp
// file: regex.cs
using System.Text.RegularExpressions;

string text = "Orders: #1042 on 2026-12-08 by ann@example.com, #1043 on 2026-12-09 by BOB@Example.org";

// Static helpers for quick checks
Console.WriteLine(Regex.IsMatch(text, @"#\d+"));

// Source-generated regex: a partial method or (C# 13) partial property
foreach (Match m in Patterns.OrderLine().Matches(text))
    Console.WriteLine($"order {m.Groups["id"].Value} date {m.Groups["date"].Value} email {m.Groups["email"].Value}");

// Replace with group references and with a callback
Console.WriteLine(Patterns.IsoDate.Replace(text, "${d}/${m}/${y}"));
Console.WriteLine(Patterns.Email.Replace(text, m => m.Value.ToLowerInvariant()));

// Split, and allocation-free enumeration over spans (.NET 7)
Console.WriteLine(string.Join("|", Regex.Split("a1b22c333d", @"\d+")));
int count = 0;
foreach (ValueMatch vm in Patterns.Email.EnumerateMatches(text)) count++;
Console.WriteLine($"{count} emails");

// Escape user input before putting it in a pattern
string userInput = "1.5 (beta)";
Console.WriteLine($"{Regex.Escape(userInput)} matches literally: {Regex.IsMatch("v1.5 (beta)", Regex.Escape(userInput))}");

static partial class Patterns
{
    [GeneratedRegex(@"#(?<id>\d+) on (?<date>\d{4}-\d{2}-\d{2}) by (?<email>[\w.+-]+@[\w-]+\.[\w.]+)", RegexOptions.IgnoreCase)]
    public static partial Regex OrderLine();

    [GeneratedRegex(@"(?<y>\d{4})-(?<m>\d{2})-(?<d>\d{2})")]
    public static partial Regex IsoDate { get; }                       // partial property (C# 13 / .NET 9)

    [GeneratedRegex(@"[\w.+-]+@[\w-]+\.[\w.]+", RegexOptions.IgnoreCase, matchTimeoutMilliseconds: 1000)]
    public static partial Regex Email { get; }
}
```

```console
$ dotnet run regex.cs
True
order 1042 date 2026-12-08 email ann@example.com
order 1043 date 2026-12-09 email BOB@Example.org
Orders: #1042 on 08/12/2026 by ann@example.com, #1043 on 09/12/2026 by BOB@Example.org
Orders: #1042 on 2026-12-08 by ann@example.com, #1043 on 2026-12-09 by bob@example.org
a|b|c|d
2 emails
1\.5\ \(beta\) matches literally: True
```

### Options, timeouts and catastrophic backtracking

```csharp
// file: regex2.cs
using System.Text.RegularExpressions;

// Options
Console.WriteLine(Regex.Matches("Line1\nline2\nLINE3", "^line\\d$", RegexOptions.IgnoreCase | RegexOptions.Multiline).Count);
Console.WriteLine(Regex.IsMatch("a\nb", "a.b"));                                     // . does not match \n...
Console.WriteLine(Regex.IsMatch("a\nb", "a.b", RegexOptions.Singleline));            // ...unless Singleline
var verbose = new Regex(@"
    (?<area>\d{3})   # area code
    [-.\s]?
    (?<num>\d{4})    # number", RegexOptions.IgnorePatternWhitespace);
Console.WriteLine(verbose.Match("call 555-1234").Groups["num"].Value);

// Catastrophic backtracking: a nested quantifier on input that almost matches
string evil = new string('a', 30) + "!";
var slow = new Regex(@"^(a+)+$", RegexOptions.None, TimeSpan.FromMilliseconds(200));
try { slow.IsMatch(evil); }
catch (RegexMatchTimeoutException) { Console.WriteLine("backtracking engine: timed out after 200 ms"); }

var safe = new Regex(@"^(a+)+$", RegexOptions.NonBacktracking);
Console.WriteLine($"non-backtracking engine: {safe.IsMatch(evil)} (linear time)");
```

```console
$ dotnet run regex2.cs
3
False
True
1234
backtracking engine: timed out after 200 ms
non-backtracking engine: False (linear time)
```

Rules for production regexes:

- Always set a **timeout** when the pattern or the input comes from users (constructor argument, `matchTimeoutMilliseconds`, or the global `REGEX_DEFAULT_MATCH_TIMEOUT` AppContext setting), or use `NonBacktracking`.
- Prefer `[GeneratedRegex]` for fixed patterns; the analyzer SYSLIB1045 suggests converting `new Regex("...")` calls.
- `\d` matches any Unicode digit (including Arabic-Indic digits) unless you use `RegexOptions.ECMAScript`; use `[0-9]` when you mean ASCII digits.
- Do not validate email addresses with complex regexes; check for one `@` and send a confirmation email. Use `MailAddress.TryCreate` for a basic syntax check.
- .NET 11 adds `RegexOptions.AnyNewLine`, which makes `^`, `$` and `.` treat `\r\n` and the Unicode line separators as line ends.

---

## 19. Span&lt;T&gt; and Memory&lt;T&gt; basics

`Span<T>` and `ReadOnlySpan<T>` are views over contiguous memory: an array, part of an array, a string, stack memory or native memory. Slicing is free (no copy), and many BCL methods accept spans, so you can parse and format text without allocating substrings. `Span<T>` is a ref struct and can only live on the stack ([guide 01](01-csharp-language.md)); `Memory<T>` is its heap-storable companion, used across `await`s and in fields.

```csharp
// file: spans.cs
using System.Globalization;

// Parse "key=value;key=value" without creating substrings
ReadOnlySpan<char> config = "timeout=30;retries=5;mode=fast";
int timeout = 0, retries = 0;
foreach (Range part in config.Split(';'))
{
    ReadOnlySpan<char> pair = config[part];
    int eq = pair.IndexOf('=');
    ReadOnlySpan<char> key = pair[..eq], value = pair[(eq + 1)..];
    if (key.SequenceEqual("timeout")) timeout = int.Parse(value);
    else if (key.Equals("RETRIES", StringComparison.OrdinalIgnoreCase)) retries = int.Parse(value);
}
Console.WriteLine($"timeout {timeout}, retries {retries}");

// Format into a stack buffer: no heap allocation
Span<char> buffer = stackalloc char[32];
if (1234.5m.TryFormat(buffer, out int written, "N2", CultureInfo.InvariantCulture))
    Console.WriteLine($"formatted '{buffer[..written]}' ({written} chars)");

// Spans over arrays write through to the array
int[] numbers = [9, 4, 7, 1, 8];
Span<int> firstThree = numbers.AsSpan(0, 3);
firstThree.Sort();
firstThree.Reverse();
Console.WriteLine(string.Join(",", numbers));
Console.WriteLine($"contains 7: {numbers.AsSpan().Contains(7)}, index of 8: {numbers.AsSpan().IndexOf(8)}");

// Memory<T> can be stored and passed to async methods; .Span gives a Span when needed
Memory<int> memory = numbers.AsMemory(1, 2);
await Task.Yield();
Console.WriteLine($"memory slice: {string.Join(",", memory.ToArray())}, first via Span: {memory.Span[0]}");

// Useful helpers: Fill, Clear, CopyTo, SequenceEqual, StartsWith, Trim, IndexOfAny, Count
Span<byte> bytes = stackalloc byte[6];
bytes.Fill(0xAB);
bytes[..2].Clear();
Console.WriteLine(Convert.ToHexString(bytes));
```

```console
$ dotnet run spans.cs
timeout 30, retries 5
formatted '1,234.50' (8 chars)
9,7,4,1,8
contains 7: True, index of 8: 4
memory slice: 7,4, first via Span: 7
0000ABABABAB
```

| Type | Where it can live | Use for |
|---|---|---|
| `Span<T>`, `ReadOnlySpan<T>` | Stack only (locals, parameters) | Synchronous processing, parsing, formatting |
| `Memory<T>`, `ReadOnlyMemory<T>` | Anywhere (fields, async methods) | Buffers passed across `await` or stored |
| `ArraySegment<T>` | Anywhere | Older API with the same idea |
| `ReadOnlySequence<T>` | Anywhere | Data spread over several buffers (pipelines) |

`ArrayPool<T>.Shared` (renting reusable buffers), `stackalloc` limits, `MemoryMarshal` and the ref-safety rules are covered in [guide 10](10-performance-and-low-level.md).

---

## 20. Reflection and attributes

*Reflection* inspects types, members and attributes at run time, and can create objects and call members dynamically. Frameworks use it for dependency injection, serialization, ORMs and test runners. In application code you need it less often, and it has costs: it is slower than direct calls, it bypasses compile-time checks, and it is not compatible with trimming and Native AOT unless the members are preserved. Prefer generics, interfaces and source generators when you can.

The examples in this section set `PublishAot=false`, because several reflection APIs (`MakeGenericType`, `Activator.CreateInstance(Type)`, `GetMethod` on arbitrary types) produce AOT warnings in a file-based app.

```csharp
// file: reflection.cs
#:property PublishAot=false
using System.ComponentModel.DataAnnotations;
using System.Reflection;

Type t = typeof(Product);                       // compile-time type
object obj = new Product { Name = "Lamp", Price = 45m };
Console.WriteLine($"{t.FullName} | runtime type equal: {obj.GetType() == t} | assembly: {t.Assembly.GetName().Name}");
Console.WriteLine($"class {t.IsClass}, sealed {t.IsSealed}, base {t.BaseType!.Name}, interfaces: {string.Join(",", t.GetInterfaces().Select(i => i.Name))}");

// Properties, with values and attributes
foreach (PropertyInfo p in t.GetProperties(BindingFlags.Public | BindingFlags.Instance))
{
    var display = p.GetCustomAttribute<DisplayAttribute>()?.Name ?? p.Name;
    var required = p.IsDefined(typeof(RequiredAttribute));
    Console.WriteLine($"  {p.PropertyType.Name,-8} {p.Name,-6} = {p.GetValue(obj),-5} display '{display}' required {required} writable {p.CanWrite}");
}

// Set a property and call a method by name
t.GetProperty(nameof(Product.Price))!.SetValue(obj, 50m);
MethodInfo method = t.GetMethod(nameof(Product.ApplyDiscount))!;
object? result = method.Invoke(obj, [0.1m]);
Console.WriteLine($"ApplyDiscount(0.1) returned {result}, parameters: {string.Join(",", method.GetParameters().Select(p => $"{p.ParameterType.Name} {p.Name}"))}");

// Create instances
var created = (Product)Activator.CreateInstance(t)!;
Console.WriteLine($"created: '{created.Name}'");
Type listOfProducts = typeof(List<>).MakeGenericType(t);           // close an open generic type
Console.WriteLine($"{listOfProducts.Name}<{listOfProducts.GetGenericArguments()[0].Name}>, open generic: {typeof(List<>).IsGenericTypeDefinition}");

// Private members are reachable too (use sparingly: it breaks encapsulation)
var secret = t.GetField("_secret", BindingFlags.NonPublic | BindingFlags.Instance)!;
Console.WriteLine($"private field: {secret.GetValue(obj)}");

// Nullability information from the compiler's metadata (.NET 6)
var ctx = new NullabilityInfoContext();
foreach (var p in t.GetProperties())
    Console.WriteLine($"  {p.Name}: {ctx.Create(p).WriteState}");

// Find all types implementing an interface in an assembly
var discountable = Assembly.GetExecutingAssembly().GetTypes().Where(x => typeof(IDiscountable).IsAssignableFrom(x) && !x.IsInterface);
Console.WriteLine($"IDiscountable implementations: {string.Join(",", discountable.Select(x => x.Name))}");

public interface IDiscountable { decimal ApplyDiscount(decimal rate); }

public class Product : IDiscountable
{
    private readonly string _secret = "s3cr3t";
    [Required, Display(Name = "Product name")] public string Name { get; set; } = "";
    public decimal Price { get; set; }
    public string? Notes { get; set; }
    public decimal ApplyDiscount(decimal rate) => Price * (1 - rate);
    public override string ToString() => $"{Name} ({_secret.Length})";
}
```

```console
$ dotnet run reflection.cs
Product | runtime type equal: True | assembly: reflection
class True, sealed False, base Object, interfaces: IDiscountable
  String   Name   = Lamp  display 'Product name' required True writable True
  Decimal  Price  = 45    display 'Price' required False writable True
  String   Notes  =       display 'Notes' required False writable True
ApplyDiscount(0.1) returned 45.0, parameters: Decimal rate
created: ''
List`1<Product>, open generic: True
private field: s3cr3t
  Name: NotNull
  Price: NotNull
  Notes: Nullable
IDiscountable implementations: Product
```

### Custom attributes, end to end

A small validator that reads custom attributes: the same approach that `System.ComponentModel.DataAnnotations` and many frameworks use.

```csharp
// file: attributes.cs
#:property PublishAot=false
using System.Reflection;

var errors = Validator.Validate(new CreateOrder { Sku = "", Quantity = 500, Email = "ann" });
foreach (var e in errors) Console.WriteLine(e);
Console.WriteLine($"valid order: {Validator.Validate(new CreateOrder { Sku = "BOOK", Quantity = 2, Email = "a@b.c" }).Count == 0}");

[AttributeUsage(AttributeTargets.Property)]
public sealed class NotBlankAttribute : Attribute;

[AttributeUsage(AttributeTargets.Property)]
public sealed class RangeAttribute(int min, int max) : Attribute
{
    public int Min { get; } = min;
    public int Max { get; } = max;
}

[AttributeUsage(AttributeTargets.Property)]
public sealed class PatternAttribute(string contains) : Attribute
{
    public string Contains { get; } = contains;
    public string? Message { get; init; }
}

public class CreateOrder
{
    [NotBlank] public string Sku { get; set; } = "";
    [Range(1, 100)] public int Quantity { get; set; }
    [Pattern("@", Message = "must be an email address")] public string Email { get; set; } = "";
}

public static class Validator
{
    public static List<string> Validate(object target)
    {
        var errors = new List<string>();
        foreach (var p in target.GetType().GetProperties())
        {
            var value = p.GetValue(target);
            if (p.GetCustomAttribute<NotBlankAttribute>() is not null && string.IsNullOrWhiteSpace(value as string))
                errors.Add($"{p.Name}: must not be blank");
            if (p.GetCustomAttribute<RangeAttribute>() is { } r && value is int i && (i < r.Min || i > r.Max))
                errors.Add($"{p.Name}: {i} is outside {r.Min}..{r.Max}");
            if (p.GetCustomAttribute<PatternAttribute>() is { } pat && value is string s && !s.Contains(pat.Contains))
                errors.Add($"{p.Name}: {pat.Message ?? "invalid"}");
        }
        return errors;
    }
}
```

```console
$ dotnet run attributes.cs
Sku: must not be blank
Quantity: 500 is outside 1..100
Email: must be an email address
valid order: True
```

Reflection results are stable, so frameworks cache them (`PropertyInfo[]` per type) or compile them into delegates or expression trees. Since .NET 8, `[UnsafeAccessor]` gives fast, AOT-safe access to a specific private member without reflection; source generators remove reflection entirely ([guide 10](10-performance-and-low-level.md)).

---

## 21. Environment and processes

```csharp
// file: environment.cs
using System.Runtime.InteropServices;

Console.WriteLine($"OS: {(OperatingSystem.IsLinux() ? "Linux" : OperatingSystem.IsWindows() ? "Windows" : "other")}, 64-bit: {Environment.Is64BitProcess}");
Console.WriteLine($"architecture: {RuntimeInformation.ProcessArchitecture}, framework: {RuntimeInformation.FrameworkDescription}");
Console.WriteLine($"processors > 0: {Environment.ProcessorCount > 0}, newline length: {Environment.NewLine.Length}");
Console.WriteLine($"current directory is absolute: {Path.IsPathRooted(Environment.CurrentDirectory)}");

// Environment variables
Environment.SetEnvironmentVariable("ORDERS_MODE", "demo");                      // this process only
Console.WriteLine($"ORDERS_MODE={Environment.GetEnvironmentVariable("ORDERS_MODE")}, missing={Environment.GetEnvironmentVariable("NOPE_NOT_SET") ?? "(null)"}");

// Well-known folders (values differ by OS and user)
var home = Environment.GetFolderPath(Environment.SpecialFolder.UserProfile);
Console.WriteLine($"home folder known: {home.Length > 0}");

// Command-line arguments: args in top-level code, or Environment.GetCommandLineArgs()
Console.WriteLine($"args: [{string.Join(",", args)}]");

// Exit code
Environment.ExitCode = 3;      // returned when Main ends (Environment.Exit(3) ends immediately)
```

```console
$ dotnet run environment.cs -- --verbose x; echo "exit $?"
OS: Linux, 64-bit: True
architecture: X64, framework: .NET 11.0.0
processors > 0: True, newline length: 1
current directory is absolute: True
ORDERS_MODE=demo, missing=(null)
home folder known: True
args: [--verbose,x]
exit 3
```

### Starting processes

```csharp
// file: processes.cs
using System.Diagnostics;

// Classic API: ProcessStartInfo with redirected output
var psi = new ProcessStartInfo("sh")
{
    ArgumentList = { "-c", "echo hello from $0; echo oops >&2; exit 2" },   // ArgumentList quotes each argument correctly
    RedirectStandardOutput = true,
    RedirectStandardError = true,
    UseShellExecute = false,
};
using (var p = Process.Start(psi)!)
{
    // Read both streams concurrently to avoid a deadlock when a pipe buffer fills up
    var stdout = p.StandardOutput.ReadToEndAsync();
    var stderr = p.StandardError.ReadToEndAsync();
    await p.WaitForExitAsync();
    Console.WriteLine($"exit {p.ExitCode}, out '{(await stdout).Trim()}', err '{(await stderr).Trim()}'");
}

// .NET 11: one call that runs a process and captures its output
var result = await Process.RunAndCaptureTextAsync("sh", ["-c", "echo captured; exit 0"]);
Console.WriteLine($"exit {result.ExitStatus.ExitCode}, out '{result.StandardOutput.Trim()}'");

// Information about the current process
var me = Process.GetCurrentProcess();
Console.WriteLine($"pid matches: {me.Id == Environment.ProcessId}, threads > 0: {me.Threads.Count > 0}, working set > 0: {me.WorkingSet64 > 0}");
```

```console
$ dotnet run processes.cs
exit 2, out 'hello from sh', err 'oops'
exit 0, out 'captured'
pid matches: True, threads > 0: True, working set > 0: True
```

Never build a command line by concatenating user input into a shell string (`sh -c "convert " + fileName`): that is command injection. Pass arguments through `ArgumentList` to the program directly. On Windows, `UseShellExecute = true` opens documents and URLs with their associated application.

---

## 22. Cryptography basics

`System.Security.Cryptography` wraps the operating system's crypto libraries (OpenSSL on Linux, CNG on Windows, Apple's libraries on macOS). The rule of cryptography applies: use high-level, well-known constructions and never invent your own. The one-shot static methods (`SHA256.HashData`, `HMACSHA256.HashData`) are the simplest and fastest way to use them.

```csharp
// file: crypto.cs
using System.Security.Cryptography;
using System.Text;

// 1. Hashing: integrity and fingerprints (NOT for passwords)
byte[] data = Encoding.UTF8.GetBytes("order 42, total 59.90");
Console.WriteLine($"SHA-256: {Convert.ToHexStringLower(SHA256.HashData(data))}");
Console.WriteLine($"SHA-512 length: {SHA512.HashData(data).Length} bytes; SHA3-256 supported: {SHA3_256.IsSupported}");
using (var stream = new MemoryStream(data))
    Console.WriteLine($"hash of a stream equals: {SHA256.HashData(stream).AsSpan().SequenceEqual(SHA256.HashData(data))}");

// 2. HMAC: a keyed hash that proves the message came from someone with the key (webhooks, signed URLs)
byte[] key = Encoding.UTF8.GetBytes("a-shared-secret-of-enough-length");
byte[] signature = HMACSHA256.HashData(key, data);
Console.WriteLine($"HMAC-SHA256: {Convert.ToBase64String(signature)}");
byte[] received = HMACSHA256.HashData(key, Encoding.UTF8.GetBytes("order 42, total 59.90"));
Console.WriteLine($"signature valid: {CryptographicOperations.FixedTimeEquals(signature, received)}");   // constant-time compare

// 3. Password hashing: slow, salted key derivation (PBKDF2)
byte[] salt = RandomNumberGenerator.GetBytes(16);
byte[] hash = Rfc2898DeriveBytes.Pbkdf2("correct horse battery staple", salt, iterations: 600_000, HashAlgorithmName.SHA256, outputLength: 32);
byte[] attempt = Rfc2898DeriveBytes.Pbkdf2("correct horse battery staple", salt, 600_000, HashAlgorithmName.SHA256, 32);
byte[] wrong = Rfc2898DeriveBytes.Pbkdf2("Tr0ub4dor&3", salt, 600_000, HashAlgorithmName.SHA256, 32);
Console.WriteLine($"password ok: {CryptographicOperations.FixedTimeEquals(hash, attempt)}, wrong password ok: {CryptographicOperations.FixedTimeEquals(hash, wrong)}");

// 4. Authenticated encryption: AES-GCM
byte[] aesKey = RandomNumberGenerator.GetBytes(32);                 // 256-bit key: store it in a key vault, not in code
byte[] plaintext = Encoding.UTF8.GetBytes("card ending 4242");
byte[] nonce = RandomNumberGenerator.GetBytes(AesGcm.NonceByteSizes.MaxSize);   // 12 bytes; NEVER reuse with the same key
byte[] ciphertext = new byte[plaintext.Length];
byte[] tag = new byte[AesGcm.TagByteSizes.MaxSize];                  // 16 bytes
byte[] associated = Encoding.UTF8.GetBytes("customer-7");            // authenticated but not encrypted

using (var aes = new AesGcm(aesKey, tag.Length))
    aes.Encrypt(nonce, plaintext, ciphertext, tag, associated);
Console.WriteLine($"ciphertext is {ciphertext.Length} bytes + {tag.Length}-byte tag + {nonce.Length}-byte nonce");

byte[] decrypted = new byte[ciphertext.Length];
using (var aes = new AesGcm(aesKey, tag.Length))
{
    aes.Decrypt(nonce, ciphertext, tag, decrypted, associated);
    Console.WriteLine($"decrypted: {Encoding.UTF8.GetString(decrypted)}");

    ciphertext[0] ^= 1;                                             // tamper with one bit
    try { aes.Decrypt(nonce, ciphertext, tag, decrypted, associated); }
    catch (AuthenticationTagMismatchException) { Console.WriteLine("tampering detected"); }
}
```

```console
$ dotnet run crypto.cs
SHA-256: c5189fb8185d08f5320b9fcc5779703a909f044c2919ac5a22fb9ac81903d5e4
SHA-512 length: 64 bytes; SHA3-256 supported: True
hash of a stream equals: True
HMAC-SHA256: vdal3T8aFPFCgFmeZ+IaYh5LLWgp8zx4XpNP6sRWXbU=
signature valid: True
password ok: True, wrong password ok: False
ciphertext is 16 bytes + 16-byte tag + 12-byte nonce
decrypted: card ending 4242
tampering detected
```

| Need | Use | Avoid |
|---|---|---|
| Fingerprint / integrity | `SHA256.HashData`, `SHA512`, `SHA3_256` | MD5, SHA-1 (broken) |
| Message authentication | `HMACSHA256.HashData` | Plain hash of key + message |
| Password storage | PBKDF2 with ≥ 600,000 iterations (OWASP guidance), or ASP.NET Core Identity's `PasswordHasher`, or Argon2 via a library | Any fast hash, unsalted hashes, encryption |
| Symmetric encryption | `AesGcm` (or `ChaCha20Poly1305`) | AES-ECB, AES-CBC without a MAC, `DES`, `RijndaelManaged` |
| Signatures / key exchange | `ECDsa`, `RSA` with PSS, `ECDiffieHellman`; ML-DSA/ML-KEM (post-quantum, .NET 10) | RSA with PKCS#1 v1.5 encryption padding for new designs |
| Comparing secrets | `CryptographicOperations.FixedTimeEquals` | `==` / `SequenceEqual` (leaks timing) |
| Random keys and tokens | `RandomNumberGenerator` | `Random` |
| Protecting data at rest in ASP.NET Core | Data Protection API (`IDataProtector`) | Hand-rolled AES with keys in config |

Key management (where keys live, how they rotate) is the hard part; use a key vault or the ASP.NET Core Data Protection system ([guide 07](07-aspnet-core.md)).

---

## 23. Uri and HTTP

`Uri` parses and builds URIs. It normalizes, resolves relative references and escapes components correctly; do not build URLs by string concatenation.

```csharp
// file: uris.cs
var uri = new Uri("https://user@shop.example.com:8443/api/orders/42?expand=lines&sort=date#top");
Console.WriteLine($"scheme {uri.Scheme}, host {uri.Host}, port {uri.Port}, path {uri.AbsolutePath}");
Console.WriteLine($"query {uri.Query}, fragment {uri.Fragment}, user {uri.UserInfo}, segments {string.Join("|", uri.Segments)}");
Console.WriteLine($"authority {uri.Authority}, default port? {uri.IsDefaultPort}");

// Resolving relative URIs (like a browser does)
var api = new Uri("https://shop.example.com/api/v1/");
Console.WriteLine(new Uri(api, "orders/42"));            // keeps v1/ because of the trailing slash
Console.WriteLine(new Uri(api, "/health"));              // leading slash: from the root
Console.WriteLine(new Uri(new Uri("https://shop.example.com/api/v1"), "orders"));   // no trailing slash: v1 is replaced!

// Escaping data for query strings and paths
string search = "café & croissants/2";
Console.WriteLine($"?q={Uri.EscapeDataString(search)}");
Console.WriteLine(Uri.UnescapeDataString("caf%C3%A9%20%26"));

// UriBuilder to modify parts
var builder = new UriBuilder(uri) { Port = -1, Query = "expand=customer", Fragment = "" };
Console.WriteLine(builder.Uri);

// Validation
Console.WriteLine($"TryCreate absolute: {Uri.TryCreate("not a url", UriKind.Absolute, out _)}, " +
                  $"is http(s): {Uri.TryCreate("ftp://x.org", UriKind.Absolute, out var u) && (u.Scheme == Uri.UriSchemeHttp || u.Scheme == Uri.UriSchemeHttps)}");
```

```console
$ dotnet run uris.cs
scheme https, host shop.example.com, port 8443, path /api/orders/42
query ?expand=lines&sort=date, fragment #top, user user, segments /|api/|orders/|42
authority shop.example.com:8443, default port? False
https://shop.example.com/api/v1/orders/42
https://shop.example.com/health
https://shop.example.com/api/orders
?q=caf%C3%A9%20%26%20croissants%2F2
café &
https://user@shop.example.com/api/orders/42?expand=customer
TryCreate absolute: False, is http(s): False
```

For HTTP calls use `HttpClient`, created through `IHttpClientFactory` in real applications to manage connection lifetimes and DNS changes, with `System.Net.Http.Json` helpers (`GetFromJsonAsync`, `PostAsJsonAsync`) and resilience handlers. All of that is in [guide 07](07-aspnet-core.md); retries and circuit breakers are in [guide 09](09-distributed-systems-and-aspire.md).

---

## 24. Lazy&lt;T&gt;, weak references and disposal patterns

### Lazy&lt;T&gt;

`Lazy<T>` defers creating an expensive value until it is first needed, and by default guarantees that the factory runs only once even when several threads ask at the same time.

```csharp
// file: lazy.cs
var catalog = new Lazy<Dictionary<string, decimal>>(() =>
{
    Console.WriteLine("loading catalog (expensive, runs once)");
    return new() { ["BOOK"] = 12.5m, ["PEN"] = 1.2m };
});

Console.WriteLine($"created yet? {catalog.IsValueCreated}");
var results = await Task.WhenAll(Enumerable.Range(0, 4).Select(_ => Task.Run(() => catalog.Value["BOOK"])));
Console.WriteLine($"prices from 4 threads: {string.Join(",", results)}; created? {catalog.IsValueCreated}");

// Modes: ExecutionAndPublication (default, thread-safe), PublicationOnly, None (single-threaded, fastest)
var fast = new Lazy<int>(() => 42, LazyThreadSafetyMode.None);
Console.WriteLine(fast.Value);

// Exceptions are cached in the default mode: every .Value rethrows the same exception
int attempts = 0;
var flaky = new Lazy<string>(() => { attempts++; throw new InvalidOperationException("db down"); });
for (int i = 0; i < 2; i++)
    try { _ = flaky.Value; } catch (InvalidOperationException e) { Console.WriteLine($"{e.Message} (factory calls: {attempts})"); }

// LazyInitializer for fields without allocating a Lazy object
List<string>? cache = null;
var list = LazyInitializer.EnsureInitialized(ref cache, () => ["a", "b"]);
Console.WriteLine(list.Count);
```

```console
$ dotnet run lazy.cs
created yet? False
loading catalog (expensive, runs once)
prices from 4 threads: 12.5,12.5,12.5,12.5; created? True
42
db down (factory calls: 1)
db down (factory calls: 1)
2
```

The cached exception is surprising: a transient failure during the first access poisons the `Lazy` forever. Use `LazyThreadSafetyMode.PublicationOnly` (which retries) or your own retry logic if the factory can fail temporarily. For async factories, use `Lazy<Task<T>>` or a library type; there is no built-in `AsyncLazy`.

### Weak references and ConditionalWeakTable

A `WeakReference<T>` refers to an object without keeping it alive: if no strong references remain, the GC may collect it, and `TryGetTarget` then returns `false`. `ConditionalWeakTable<TKey,TValue>` attaches extra data to objects you do not own, and the entries disappear when the key object is collected.

```csharp
// file: weakrefs.cs
using System.Runtime.CompilerServices;

var weak = CreateWeak();
GC.Collect();
GC.WaitForPendingFinalizers();
Console.WriteLine($"after GC, target alive: {weak.TryGetTarget(out _)}");

var strong = new byte[1024];
var weakToStrong = new WeakReference<byte[]>(strong);
GC.Collect();
Console.WriteLine($"while a strong reference exists: {weakToStrong.TryGetTarget(out var target)} ({target!.Length} bytes)");
GC.KeepAlive(strong);

// Attach metadata to objects without changing their type and without leaking them
var notes = new ConditionalWeakTable<object, string>();
var order = new object();
notes.Add(order, "imported from legacy system");
Console.WriteLine($"note: {(notes.TryGetValue(order, out var note) ? note : "none")}");

static WeakReference<object> CreateWeak() => new(new object());   // no strong reference survives this method
```

```console
$ dotnet run weakrefs.cs
after GC, target alive: False
while a strong reference exists: True (1024 bytes)
note: imported from legacy system
```

Weak references are for caches of re-creatable data and for avoiding leaks in event-like registrations. Most caching should use `MemoryCache` or `HybridCache` with explicit size limits and expiration instead ([guide 09](09-distributed-systems-and-aspire.md)).

### Disposal patterns

[Guide 01](01-csharp-language.md) shows `IDisposable`, `using` and `IAsyncDisposable`. Patterns you will meet in BCL-based code:

| Situation | Pattern |
|---|---|
| Your class owns a disposable field | Implement `IDisposable`, dispose the field; make the class `sealed` |
| Unsealed base class owning resources | `protected virtual void Dispose(bool disposing)` + `public void Dispose() { Dispose(true); GC.SuppressFinalize(this); }` |
| Direct ownership of an OS handle | Wrap it in a `SafeHandle` subclass; never write a finalizer yourself |
| Async cleanup (flush to network) | `IAsyncDisposable` + `await using`; implement both interfaces if callers may use either |
| A method returns a disposable | The caller owns it and must dispose it (`using var s = File.OpenRead(...)`) |
| Disposables passed in (DI, parameters) | Do **not** dispose what you did not create; the creator (or the DI container) does |
| Several disposables created in sequence | One `using` declaration each; they are disposed in reverse order |
| Wrapper streams (`StreamReader`, `GZipStream`) | Disposing the wrapper disposes the inner stream unless you pass `leaveOpen: true` |

```csharp
// file: disposepattern.cs
using (var derived = new AuditedConnection("db1"))
    derived.Send("hello");

public class Connection(string name) : IDisposable
{
    private bool _disposed;
    protected string Name { get; } = name;

    public void Send(string message)
    {
        ObjectDisposedException.ThrowIf(_disposed, this);
        Console.WriteLine($"{Name}: {message}");
    }

    public void Dispose()
    {
        Dispose(disposing: true);
        GC.SuppressFinalize(this);          // harmless without a finalizer; keeps derived classes correct
    }

    protected virtual void Dispose(bool disposing)
    {
        if (_disposed) return;
        if (disposing) Console.WriteLine($"{Name}: closing connection");
        _disposed = true;
    }
}

public sealed class AuditedConnection(string name) : Connection(name)
{
    protected override void Dispose(bool disposing)
    {
        if (disposing) Console.WriteLine($"{Name}: flushing audit log");
        base.Dispose(disposing);            // always call the base implementation
    }
}
```

```console
$ dotnet run disposepattern.cs
db1: hello
db1: flushing audit log
db1: closing connection
```

---

## 25. The garbage collector in brief

The .NET garbage collector (GC) frees memory of objects that are no longer reachable from *roots* (static fields, local variables on thread stacks, CPU registers, GC handles). Key ideas:

- **Generations**: new objects start in generation 0. Objects that survive a collection are promoted to gen 1, then gen 2. Most objects die young, so gen 0 collections are frequent and cheap; gen 2 (full) collections are rare and expensive.
- **Large Object Heap (LOH)**: objects of 85,000 bytes or more (big arrays, big strings) are allocated directly in a separate heap collected with gen 2. Allocating many short-lived large arrays is expensive; pool them with `ArrayPool<T>`.
- **Compaction**: the GC moves surviving objects together to avoid fragmentation, which is why pointers into managed objects must be *pinned* (`fixed`).
- **Workstation vs Server GC**: workstation GC (default for console and desktop apps) uses one heap; server GC (default for ASP.NET Core) uses one heap per core for throughput, with more memory. *Background* GC lets gen 2 collections run concurrently with your code. .NET 9+ enables *DATAS* (dynamic adaptation to application sizes) with Server GC, so heap counts grow and shrink with load.
- **Finalizers** delay collection by at least one GC cycle; avoid them ([guide 01](01-csharp-language.md)).

```csharp
// file: gcinfo.cs
using System.Runtime;

Console.WriteLine($"server GC: {GCSettings.IsServerGC}, latency mode: {GCSettings.LatencyMode}");
Console.WriteLine($"max generation: {GC.MaxGeneration}");

var small = new byte[1_000];
var large = new byte[100_000];                      // >= 85,000 bytes: Large Object Heap
Console.WriteLine($"small array generation {GC.GetGeneration(small)}, large array generation {GC.GetGeneration(large)} (LOH is reported as 2)");

var survivor = new object();
int before = GC.CollectionCount(0);
GC.Collect();                                       // only for demos and tests: never call this in production code
Console.WriteLine($"after one collection the survivor is in gen {GC.GetGeneration(survivor)}; gen0 collections increased: {GC.CollectionCount(0) > before}");

// How much has this thread allocated? Useful in tests and benchmarks
long start = GC.GetAllocatedBytesForCurrentThread();
var strings = Enumerable.Range(0, 1000).Select(i => i.ToString()).ToList();
long allocated = GC.GetAllocatedBytesForCurrentThread() - start;
Console.WriteLine($"allocated for 1000 small strings + list: more than 20 KB: {allocated > 20_000}");

var info = GC.GetGCMemoryInfo();
Console.WriteLine($"total available memory known: {info.TotalAvailableMemoryBytes > 0}");
GC.KeepAlive(small); GC.KeepAlive(large); GC.KeepAlive(strings);
```

```console
$ dotnet run gcinfo.cs
server GC: False, latency mode: Interactive
max generation: 2
small array generation 0, large array generation 2 (LOH is reported as 2)
after one collection the survivor is in gen 1; gen0 collections increased: True
allocated for 1000 small strings + list: more than 20 KB: True
total available memory known: True
```

Practical advice: do not call `GC.Collect()` in application code; reduce allocations in hot paths instead (spans, pooling, structs, avoiding LINQ in tight loops), and measure with `dotnet-counters`, `dotnet-trace` and BenchmarkDotNet's memory diagnoser. Memory leaks in .NET are references you forgot: static collections that only grow, event subscriptions, caches without limits. [Guide 10](10-performance-and-low-level.md) covers the GC modes, configuration (`<ServerGarbageCollector>`, `DOTNET_GCHeapHardLimit`), pinning and diagnostics in depth.

---

## 26. What is new in .NET 10 and .NET 11

The BCL additions used in this guide, so you know what works on the .NET 10 LTS:

| Area | .NET 10 (LTS, Nov 2025) | .NET 11 (Nov 2026) |
|---|---|---|
| LINQ | `LeftJoin`, `RightJoin`, `Shuffle`, `Sequence`, `InfiniteSequence`; `System.Linq.AsyncEnumerable` in the box | `FullJoin`; tuple-returning `Join`, `GroupJoin`, `LeftJoin`, `RightJoin` without a result selector |
| Collections | `OrderedDictionary` `TryAdd`/`TryGetValue` with index | `EqualityComparer<T>.Create(keySelector)`, `BitArray.PopCount`, span constructors for `BitArray` |
| Strings and text | `CompareOptions.NumericOrdering`, span-based normalization, UTF-8 hex conversion | `Rune` overloads on `string` (`Contains`, `IndexOf`, `Split`, `Trim`, ...), `StringBuilder.MoveChunks`, `Base64` span helpers, `Utf8`/`Utf16` validation |
| Dates and globalization | `ISOWeek` `DateOnly` overloads, `TimeSpan.FromMilliseconds(long)` | |
| JSON | `JsonSerializerOptions.Strict`, `AllowDuplicateProperties`, `PipeReader` support, `ReferenceHandler` in source-gen options | C# union serialization, `InferClosedTypePolymorphism`, JSON Lines (`SerializeAsyncEnumerable(..., topLevelValues: true)`), `JsonNamingPolicy.PascalCase`, `GetTypeInfo<T>()`, `[JsonIgnore]` on types, `IReadOnlySet<T>` |
| Numerics | Tensor and matrix additions | `Decimal32/64/128`, `Complex<T>`, `Random.NextInteger<T>()`/`NextBinaryFloat<T>()`, hex float formatting |
| I/O and compression | Async ZIP APIs, faster `ZipArchive` and `GZipStream` | `ZstandardStream`, password-protected ZIP entries, `StringStream`/`ReadOnlyMemoryStream`, span-based deflate/zlib/gzip encoders |
| Regex | | `RegexOptions.AnyNewLine` |
| Cryptography | Post-quantum ML-DSA/ML-KEM, composite ML-DSA, AES key wrap with padding | `X25519DiffieHellman`, AES key wrap APIs, HPKE (experimental) |
| Processes | Windows process groups | `Process.RunAndCaptureText(Async)`, `Process.Run(Async)`, `StartAndForget`, `ReadAllLines(Async)` |

The full lists are on the "What's new in .NET 10/11 libraries" pages linked in [Official references](#30-official-references).

---

## 27. Legacy you will still see

| Old code | Modern replacement |
|---|---|
| `ArrayList`, `Hashtable`, `Queue`, `Stack` (non-generic) | `List<T>`, `Dictionary<K,V>`, `Queue<T>`, `Stack<T>` |
| `System.Collections.Specialized.OrderedDictionary`, `NameValueCollection` | `OrderedDictionary<K,V>` (.NET 9), `Dictionary<string, string>` |
| `new ReadOnlyCollection<T>(list)` returned as `IList<T>` | Return `IReadOnlyList<T>`, an immutable or frozen collection |
| Hand-written lookup tables in static dictionaries | `FrozenDictionary` |
| `OrderBy(x => x)` | `Order()` (.NET 7) |
| `GroupBy(k).Select(g => (g.Key, g.Count()))` | `CountBy` (.NET 9) |
| `GroupJoin` + `SelectMany` + `DefaultIfEmpty` for left joins | `LeftJoin` (.NET 10) |
| `Select((x, i) => (i, x))` | `Index()` (.NET 9) |
| `OrderBy(...).First()` to find a maximum element | `MaxBy`/`MinBy` (.NET 6) |
| Batching with `Skip`/`Take` in a loop | `Chunk` (.NET 6) |
| `Newtonsoft.Json` (`JsonConvert`, `JObject`) | `System.Text.Json` (`JsonSerializer`, `JsonNode`) |
| `JavaScriptSerializer`, `DataContractJsonSerializer` | `System.Text.Json` |
| `BinaryFormatter` (removed: throws since .NET 9) | `System.Text.Json`, protobuf, MessagePack |
| `DateTime.Now` everywhere | `TimeProvider`, `DateTimeOffset.UtcNow` |
| `DateTime` for dates without time | `DateOnly` |
| `new Random()` per call | `Random.Shared` |
| `Guid.NewGuid()` for database keys | `Guid.CreateVersion7()` (.NET 9) |
| `MD5`/`SHA1`, `RNGCryptoServiceProvider`, `RijndaelManaged`, `new Rfc2898DeriveBytes(...)` with 1,000 iterations | `SHA256.HashData`, `RandomNumberGenerator`, `AesGcm`, `Rfc2898DeriveBytes.Pbkdf2` with ≥ 600,000 iterations |
| `new Regex("...")` for fixed patterns | `[GeneratedRegex]` |
| `string.Format` with the same format in a loop | `CompositeFormat` |
| `str.Substring(...)` in parsers | Spans (`AsSpan`, `Split` on spans) |
| `WebClient`, `HttpWebRequest` | `HttpClient` ([guide 07](07-aspnet-core.md)) |
| `Path.Combine` with user input | `Path.Join` + traversal check |

---

## 28. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Modifying a collection while iterating it with `foreach` | `InvalidOperationException: Collection was modified` | Iterate over a copy (`ToList()`), use `RemoveAll`, or collect changes and apply after |
| Relying on `Dictionary` or `HashSet` order | Order changes after removals or between versions | `SortedDictionary`, `OrderedDictionary`, or sort when reading |
| Mutable object used as a dictionary key | Entry becomes unreachable after the key changes | Use immutable keys (records, strings, tuples of immutables) |
| Custom `Equals` without matching `GetHashCode` | Duplicates in sets, failed lookups | Implement both, or use a record |
| Enumerating a LINQ query several times | Repeated work, repeated side effects, different results | Materialize once with `ToList()` |
| Second `OrderBy` instead of `ThenBy` | First sort key is lost | `OrderBy(...).ThenBy(...)` |
| `First()`/`Single()`/`Max()` on possibly empty data | `InvalidOperationException` | `FirstOrDefault`, `MaxBy`, nullable projection, or `Any()` first |
| `List.Contains` inside a LINQ `Where` | O(n²) time | Build a `HashSet` first |
| Culture-sensitive `StartsWith`/`IndexOf`/`Order` on identifiers | Wrong results on some locales (Turkish I, ignorable chars) | Pass `StringComparison.Ordinal`/`StringComparer.Ordinal`; enable CA1307/CA1309/CA1310 |
| Parsing/formatting machine data with the current culture | `"1.5"` read as 15, CSV with commas as decimal separators | `CultureInfo.InvariantCulture` |
| `DateTime.Now` stored in a database | Ambiguous times at DST changes, wrong times across servers | Store UTC (`DateTimeOffset.UtcNow`), convert for display |
| Treating `DateTime` with different `Kind`s as comparable | Off by hours | Use `DateTimeOffset` |
| Adding "1 day" across a DST change | 23 or 25 hours, wrong local time | Decide whether you mean elapsed time or calendar days; use `TimeZoneInfo` |
| `double` for money | Cents lost or gained | `decimal` |
| New `JsonSerializerOptions` per call | High CPU and memory: metadata rebuilt each time | One static/singleton options instance |
| Reflection-based JSON in an AOT/file-based app | `Reflection-based serialization has been disabled` | `JsonSerializerContext` source generation, or `PublishAot=false` |
| Lenient JSON deserialization of external input | Missing fields become 0/null silently | `JsonSerializerOptions.Strict`, `required`, `RespectNullableAnnotations` |
| Polymorphic JSON from untrusted type names | Remote code execution risk | Only `[JsonDerivedType]` allow-lists |
| `Stream.Read` assumed to fill the buffer | Truncated or corrupted data | Loop, or `ReadExactly`/`ReadAtLeast` |
| Reading compressed output before disposing the compressor | Truncated archive | Dispose (or flush) the compression stream first |
| `Path.Combine(root, userInput)` | Path traversal, reading arbitrary files | `Path.Join` + check the full path stays under the root |
| `File.Exists` then open | Race condition | Just open and handle the exception |
| Regex on user input without a timeout | Catastrophic backtracking, CPU at 100 % (ReDoS) | Timeout or `RegexOptions.NonBacktracking` |
| `Random` for tokens or passwords | Predictable secrets | `RandomNumberGenerator` |
| Fast hashes for passwords | Offline cracking | PBKDF2 (≥ 600,000 iterations), Argon2, or Identity's hasher |
| Reusing an AES-GCM nonce with the same key | Catastrophic loss of confidentiality | Random 12-byte nonce per message, or a counter |
| Comparing MACs with `==`/`SequenceEqual` | Timing attacks | `CryptographicOperations.FixedTimeEquals` |
| A failing `Lazy<T>` factory | Exception cached forever | `PublicationOnly` mode or retry logic |
| Calling `GC.Collect()` to "fix" memory | Worse performance | Find the leak; reduce allocations |

---

## 29. Cheat sheet

```csharp
// Collections
List<int> list = [1, 2, 3]; list.Add(4); list.RemoveAll(x => x > 2); list.Sort();
var dict = new Dictionary<string, int>(StringComparer.OrdinalIgnoreCase);
dict.TryGetValue("k", out var v); dict.GetValueOrDefault("k", -1); dict.TryAdd("k", 1);
var set = new HashSet<string> { "a" }; set.UnionWith(other); set.IntersectWith(other);
var pq = new PriorityQueue<string, int>(); pq.Enqueue("job", 1); pq.TryDequeue(out var job, out var prio);
var frozen = dict.ToFrozenDictionary(); ImmutableList<int> imm = [1, 2];

// LINQ
xs.Where(p).Select(f).OrderBy(k).ThenByDescending(k2).ToList();
xs.GroupBy(k).Select(g => (g.Key, g.Count())); xs.CountBy(k); xs.AggregateBy(k, 0, (a, x) => a + x.N);
xs.MinBy(k); xs.MaxBy(k); xs.DistinctBy(k); xs.Chunk(100); xs.Index(); xs.Order();
a.Join(b, x => x.Id, y => y.XId, (x, y) => ...); a.LeftJoin(b, ...); a.FullJoin(b, ...);   // .NET 10 / 11
xs.ToDictionary(k); xs.ToLookup(k); xs.ToHashSet(); xs.Any(); xs.FirstOrDefault(defaultValue);

// Strings
string.Equals(a, b, StringComparison.OrdinalIgnoreCase); s.StartsWith("x", StringComparison.Ordinal);
new StringBuilder().Append(x).AppendLine(); string.Join(", ", items); s.Normalize();
SearchValues.Create("abc"); CompositeFormat.Parse("{0}"); string.Create(len, state, (span, st) => ...);

// Formatting and parsing
x.ToString("N2", CultureInfo.InvariantCulture); $"{d:yyyy-MM-dd}"; dto.ToString("o");
decimal.TryParse(s, NumberStyles.Number, CultureInfo.InvariantCulture, out var m);
DateTime.ParseExact(s, "yyyy-MM-dd", CultureInfo.InvariantCulture);

// Dates
DateTimeOffset.UtcNow; DateOnly.FromDateTime(dt); TimeZoneInfo.ConvertTime(dto, tz);
TimeProvider.System.GetUtcNow(); TimeZoneInfo.FindSystemTimeZoneById("Europe/Rome");

// Numbers, random, GUIDs
decimal money = 19.99m; checked(a * b); BigInteger.Pow(2, 100); T.Zero where T : INumber<T>
Random.Shared.Next(1, 7); RandomNumberGenerator.GetInt32(1_000_000); Guid.CreateVersion7();

// JSON
JsonSerializer.Serialize(obj, JsonSerializerOptions.Web); JsonSerializer.Deserialize<T>(json, options);
JsonSerializer.Serialize(obj, MyContext.Default.MyType);       // source generated, AOT-safe
JsonNode.Parse(json)!["a"]!["b"]!.GetValue<int>(); using var doc = JsonDocument.Parse(json);

// Files and streams
File.ReadAllText(p); File.WriteAllLines(p, lines); File.ReadLines(p); Path.Join(a, b);
Directory.EnumerateFiles(dir, "*.json", SearchOption.AllDirectories);
await using var fs = File.OpenRead(p); using var reader = new StreamReader(fs); stream.ReadExactly(buffer);
using var gz = new GZipStream(output, CompressionLevel.Optimal); ZipFile.ExtractToDirectory(zip, dir);

// Regex
[GeneratedRegex(@"\d+")] private static partial Regex Digits { get; }
new Regex(pattern, RegexOptions.None, TimeSpan.FromSeconds(1));

// Crypto
SHA256.HashData(bytes); HMACSHA256.HashData(key, bytes); CryptographicOperations.FixedTimeEquals(a, b);
Rfc2898DeriveBytes.Pbkdf2(password, salt, 600_000, HashAlgorithmName.SHA256, 32);
using var aes = new AesGcm(key, 16); aes.Encrypt(nonce, plain, cipher, tag);
```

---

## 30. Official references

- .NET API browser: https://learn.microsoft.com/dotnet/api/
- What's new in .NET 11 libraries: https://learn.microsoft.com/dotnet/core/whats-new/dotnet-11/libraries
- What's new in .NET 10 libraries: https://learn.microsoft.com/dotnet/core/whats-new/dotnet-10/libraries
- Collections and data structures: https://learn.microsoft.com/dotnet/standard/collections/
- LINQ overview: https://learn.microsoft.com/dotnet/csharp/linq/
- Best practices for comparing strings: https://learn.microsoft.com/dotnet/standard/base-types/best-practices-strings
- Formatting types (standard and custom format strings): https://learn.microsoft.com/dotnet/standard/base-types/formatting-types
- Globalization and localization: https://learn.microsoft.com/dotnet/core/extensions/globalization-and-localization
- Dates, times and time zones: https://learn.microsoft.com/dotnet/standard/datetime/
- TimeProvider: https://learn.microsoft.com/dotnet/standard/datetime/timeprovider-overview
- Generic math: https://learn.microsoft.com/dotnet/standard/generics/math
- System.Text.Json overview: https://learn.microsoft.com/dotnet/standard/serialization/system-text-json/overview
- JSON source generation: https://learn.microsoft.com/dotnet/standard/serialization/system-text-json/source-generation
- File and stream I/O: https://learn.microsoft.com/dotnet/standard/io/
- Regular expression best practices: https://learn.microsoft.com/dotnet/standard/base-types/best-practices-regex
- Regex source generators: https://learn.microsoft.com/dotnet/standard/base-types/regular-expression-source-generators
- Memory and spans: https://learn.microsoft.com/dotnet/standard/memory-and-spans/
- Reflection: https://learn.microsoft.com/dotnet/fundamentals/reflection/overview
- Cryptography model: https://learn.microsoft.com/dotnet/standard/security/cryptography-model
- Garbage collection fundamentals: https://learn.microsoft.com/dotnet/standard/garbage-collection/fundamentals
- File-based apps (`#:include` and other directives): https://learn.microsoft.com/dotnet/core/sdk/file-based-apps
