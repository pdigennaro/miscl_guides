# The Complete Flutter and Dart Guide

A two-part reference that takes you from your first line of Dart to shipping and tuning production Flutter apps.

- **Part I — Dart**: the language, from variables to isolates, patterns, and native interop.
- **Part II — Flutter**: the framework, from widgets and layout to architecture, platform integration, performance, and release.
- **Part III — Specialized topics**: deeper framework tools, popular packages, backend services, device features, security, other platforms, server-side Dart and the remaining corners of the language.

> **Versions.** Written against **Flutter 3.50** and **Dart 3.14** (stable, November 2026). Features that need a minimum version are labelled, for example *(Dart 3.13+)*.
>
> **Imports.** Since Flutter 3.50, Material and Cupertino widgets live in the standalone `material_ui` and `cupertino_ui` packages, and new projects import them by default. The examples here use `package:material_ui/material_ui.dart`. On an older SDK, replace that line with `package:flutter/material.dart`; the widget names are the same.
>
> **Style.** Examples spell out enum names (`MainAxisAlignment.center`) so they are easy to read and search. With Dart 3.10+ you can shorten most of them to `.center` (see [D17](#d17-recent-language-features)).

---

## Contents

**Part I — Dart**

- [D1. Setup and tooling](#d1-setup-and-tooling)
- [D2. Variables and built-in types](#d2-variables-and-built-in-types)
- [D3. Null safety](#d3-null-safety)
- [D4. Operators](#d4-operators)
- [D5. Collections](#d5-collections)
- [D6. Control flow](#d6-control-flow)
- [D7. Functions](#d7-functions)
- [D8. Classes and objects](#d8-classes-and-objects)
- [D9. Inheritance, mixins and class modifiers](#d9-inheritance-mixins-and-class-modifiers)
- [D10. Enums, extensions and extension types](#d10-enums-extensions-and-extension-types)
- [D11. Generics](#d11-generics)
- [D12. Records and patterns](#d12-records-and-patterns)
- [D13. Error handling](#d13-error-handling)
- [D14. Asynchronous programming](#d14-asynchronous-programming)
- [D15. Isolates and concurrency](#d15-isolates-and-concurrency)
- [D16. Libraries, packages and pub](#d16-libraries-packages-and-pub)
- [D17. Recent language features](#d17-recent-language-features)
- [D18. Core libraries tour](#d18-core-libraries-tour)
- [D19. Advanced Dart](#d19-advanced-dart)
- [D20. Testing and code quality](#d20-testing-and-code-quality)

**Part II — Flutter**

- [F1. How Flutter works](#f1-how-flutter-works)
- [F2. Setup and first app](#f2-setup-and-first-app)
- [F3. Widgets, state and lifecycle](#f3-widgets-state-and-lifecycle)
- [F4. Layout](#f4-layout)
- [F5. Essential widgets](#f5-essential-widgets)
- [F6. Theming and styling](#f6-theming-and-styling)
- [F7. Input, forms and gestures](#f7-input-forms-and-gestures)
- [F8. Navigation and routing](#f8-navigation-and-routing)
- [F9. State management](#f9-state-management)
- [F10. Async UI](#f10-async-ui)
- [F11. Networking and JSON](#f11-networking-and-json)
- [F12. Local persistence](#f12-local-persistence)
- [F13. Assets, images and fonts](#f13-assets-images-and-fonts)
- [F14. Animations](#f14-animations)
- [F15. Custom painting, render objects and shaders](#f15-custom-painting-render-objects-and-shaders)
- [F16. Slivers and advanced scrolling](#f16-slivers-and-advanced-scrolling)
- [F17. Responsive and adaptive design](#f17-responsive-and-adaptive-design)
- [F18. App architecture](#f18-app-architecture)
- [F19. Platform integration](#f19-platform-integration)
- [F20. Testing](#f20-testing)
- [F21. Performance](#f21-performance)
- [F22. Internationalization and accessibility](#f22-internationalization-and-accessibility)
- [F23. Errors, logging and app lifecycle](#f23-errors-logging-and-app-lifecycle)
- [F24. Web and desktop](#f24-web-and-desktop)
- [F25. Configuration, flavors and release](#f25-configuration-flavors-and-release)
- [F26. Tooling and ecosystem](#f26-tooling-and-ecosystem)
- [F27. Common pitfalls](#f27-common-pitfalls)
- [F28. Learning roadmap and resources](#f28-learning-roadmap-and-resources)

**Part III — Specialized topics**

- [S1. More form inputs](#s1-more-form-inputs)
- [S2. Drag and drop, reordering and zoom](#s2-drag-and-drop-reordering-and-zoom)
- [S3. Focus, text selection and clipboard](#s3-focus-text-selection-and-clipboard)
- [S4. Overlays, InheritedModel and notifications](#s4-overlays-inheritedmodel-and-notifications)
- [S5. Custom scroll physics and custom slivers](#s5-custom-scroll-physics-and-custom-slivers)
- [S6. State restoration](#s6-state-restoration)
- [S7. The Router API](#s7-the-router-api)
- [S8. Cupertino widgets](#s8-cupertino-widgets)
- [S9. More state management libraries](#s9-more-state-management-libraries)
- [S10. Data tooling with freezed, dio and drift](#s10-data-tooling-with-freezed-dio-and-drift)
- [S11. Firebase in depth](#s11-firebase-in-depth)
- [S12. Notifications and background work](#s12-notifications-and-background-work)
- [S13. Deep link setup](#s13-deep-link-setup)
- [S14. Authentication flows](#s14-authentication-flows)
- [S15. Media and device features](#s15-media-and-device-features)
- [S16. In-app purchases and ads](#s16-in-app-purchases-and-ads)
- [S17. Security hardening](#s17-security-hardening)
- [S18. Platform views and add-to-app](#s18-platform-views-and-add-to-app)
- [S19. iOS flavors and store submission](#s19-ios-flavors-and-store-submission)
- [S20. Games, Flutter GPU and 3D](#s20-games-flutter-gpu-and-3d)
- [S21. Home-screen widgets, wearables, TV and embedded](#s21-home-screen-widgets-wearables-tv-and-embedded)
- [S22. Server-side Dart and command-line apps](#s22-server-side-dart-and-command-line-apps)
- [S23. FFI memory management and build hooks](#s23-ffi-memory-management-and-build-hooks)
- [S24. Remaining Dart corners](#s24-remaining-dart-corners)

---

# Part I — Dart

Dart is a statically typed, null-safe, garbage-collected language with a sound type system. It compiles to native machine code (AOT) for release builds, runs on a JIT VM during development (which is what makes hot reload possible), and compiles to JavaScript or WebAssembly for the web.

## D1. Setup and tooling

The Flutter SDK bundles the Dart SDK, so installing Flutter gives you `dart` too. To try snippets without installing anything, use [DartPad](https://dartpad.dev).

```bash
dart --version                 # check the installed SDK
dart create -t console hello   # scaffold a command-line app
cd hello
dart run                       # run bin/hello.dart
dart test                      # run tests in test/
dart format .                  # format the code
dart analyze                   # static analysis
dart fix --apply               # apply automated fixes
dart pub add http              # add a dependency
dart compile exe bin/hello.dart -o hello   # native executable
```

A minimal program:

```dart
void main(List<String> args) {
  final name = args.isEmpty ? 'world' : args.first;
  print('Hello, $name!');
}
```

Every Dart program starts at a top-level `main` function. The `args` parameter is optional.

## D2. Variables and built-in types

### Declaring variables

```dart
var count = 0;               // type inferred as int, can be reassigned
int total = 10;              // explicit type
final now = DateTime.now();  // assigned once, value computed at runtime
const tau = 6.28318;         // compile-time constant
late final String config;    // non-nullable, assigned later, exactly once
```

| Keyword | Reassignable | When the value is known | Typical use |
|---|---|---|---|
| `var` / a type | Yes | Runtime | Local state that changes |
| `final` | No | Runtime | Most variables and fields |
| `const` | No | Compile time | Fixed values, widget constructors |
| `late` | Depends | Before first read | Deferred or lazy initialization |

Prefer `final` by default and reach for `var` only when you reassign.

### Built-in types

| Type | Example | Notes |
|---|---|---|
| `int` | `42`, `0xFF`, `1_000_000` | 64-bit natively; a JS number when compiled to JavaScript |
| `double` | `3.14`, `1e-3` | 64-bit IEEE 754 |
| `num` | | Supertype of `int` and `double` |
| `String` | `'hi'`, `"hi"` | UTF-16, immutable |
| `bool` | `true`, `false` | Only `bool` works in conditions; there is no truthiness |
| `List<T>`, `Set<T>`, `Map<K, V>` | `[1, 2]`, `{1, 2}`, `{'a': 1}` | See [D5](#d5-collections) |
| Records | `(1, 'a')`, `(x: 1, y: 2)` | See [D12](#d12-records-and-patterns) |
| `Object` | | Supertype of every non-null value |
| `Object?` | | Top type: anything, including `null` |
| `dynamic` | | Turns off static checking; avoid when possible |
| `Never` | | Bottom type: an expression that never completes (`throw`) |
| `void` | | A value that must not be used |
| `Null` | `null` | The type of `null` |

### Strings

```dart
final name = 'Ada';
final greeting = 'Hello, $name! Your name has ${name.length} letters.';
final multi = '''
Line one
Line two''';
final raw = r'C:\new\table';        // raw string: no escapes or interpolation
final joined = 'adjacent ' 'literals ' 'concatenate';

print('abc'.toUpperCase());          // ABC
print('a,b,c'.split(','));           // [a, b, c]
print('  padded '.trim());           // padded
print('dart'.contains('ar'));        // true
print('7'.padLeft(3, '0'));          // 007
print('hello'.substring(1, 3));      // el
print('a-b'.replaceAll('-', '+'));   // a+b
```

Build long strings with `StringBuffer` rather than repeated `+`:

```dart
final buffer = StringBuffer();
for (var i = 0; i < 3; i++) {
  buffer.write('item $i; ');
}
print(buffer.toString());
```

### Numbers

```dart
print(7 / 2);                        // 3.5  (division always yields a double)
print(7 ~/ 2);                       // 3    (truncating integer division)
print(7 % 2);                        // 1
print(int.parse('42'));              // 42
print(double.tryParse('oops'));      // null instead of throwing
print(3.14159.toStringAsFixed(2));   // 3.14
print(2.7.round());                  // 3
print(5.clamp(0, 3));                // 3
print(1_000_000);                    // digit separators (Dart 3.6+)
```

## D3. Null safety

Types are non-nullable by default. Add `?` to allow `null`. The compiler then forces you to handle the null case before using the value.

```dart
String name = 'Ada';     // can never be null
String? nickname;        // may be null, defaults to null

print(nickname?.length);          // null-aware access: null if nickname is null
print(nickname ?? 'no nickname'); // fallback value
nickname ??= 'ace';               // assign only if currently null
```

### Type promotion

After a null check, the compiler treats a local variable as non-nullable:

```dart
int lengthOf(String? text) {
  if (text == null) return 0;
  return text.length; // text is promoted to String here
}
```

Promotion works on local variables and parameters, and on private `final` fields. For other fields, copy to a local or bind with a pattern:

```dart
class Profile {
  String? bio;

  int bioLength() {
    final bio = this.bio;           // local copy can be promoted
    return bio == null ? 0 : bio.length;
  }

  void printBio() {
    if (bio case final text?) {     // null-check pattern binds a non-null value
      print(text.toUpperCase());
    }
  }
}
```

### The null assertion and `late`

```dart
String? maybe = fetchFromCache();
final sure = maybe!;      // throws if null. Use only when you can prove it is not.

late final Database db;   // promise to assign before first read
late final heavy = expensiveComputation(); // lazy: runs on first access
```

`!` and `late` move a check from compile time to runtime. Each one is a place your app can crash, so keep them rare.

## D4. Operators

| Group | Operators |
|---|---|
| Arithmetic | `+` `-` `*` `/` `~/` `%` `-x` `++` `--` |
| Comparison | `==` `!=` `<` `>` `<=` `>=` |
| Type tests | `is` `is!` `as` |
| Logical | `&&` `\|\|` `!` |
| Bitwise | `&` `\|` `^` `~` `<<` `>>` `>>>` |
| Assignment | `=` `+=` `-=` `*=` `/=` `~/=` `??=` and others |
| Conditional | `cond ? a : b`, `a ?? b` |
| Null-aware | `?.` `?[]` `??` `??=` `!` `...?` |
| Cascade | `..` `?..` |
| Spread | `...` `...?` |

The **cascade** operator performs several operations on the same object and returns that object:

```dart
final paint = Paint()
  ..color = const Color(0xFF2196F3)
  ..strokeWidth = 4
  ..style = PaintingStyle.stroke;

final list = <int>[]
  ..add(1)
  ..addAll([2, 3])
  ..sort();
```

`==` compares by value only if the class overrides it (see [D8](#d8-classes-and-objects)). Use `identical(a, b)` to test whether two references point to the same object.

## D5. Collections

### List

```dart
final nums = [3, 1, 2];                 // List<int>
nums.add(4);
nums.sort();                            // [1, 2, 3, 4]

final doubled = nums.map((n) => n * 2).toList();    // [2, 4, 6, 8]
final evens = nums.where((n) => n.isEven);          // lazy Iterable: (2, 4)
final sum = nums.fold(0, (acc, n) => acc + n);      // 10
final product = nums.reduce((a, b) => a * b);       // 24

print(nums.first);                      // 1
print(nums.firstOrNull);                // 1, or null if the list is empty
print(nums.any((n) => n > 3));          // true
print(nums.every((n) => n > 0));        // true
print(nums.sublist(1, 3));              // [2, 3]
print(nums.reversed.toList());          // [4, 3, 2, 1]
print(nums.indexOf(3));                 // 2
print(nums.join(' | '));                // 1 | 2 | 3 | 4
```

`map`, `where`, `skip`, `take` and friends return lazy iterables. Call `.toList()` or `.toSet()` when you need a concrete collection or want the work done once.

### Set and Map

```dart
final tags = <String>{'dart', 'flutter'};
tags.add('dart');                              // ignored: already present
print(tags.union({'web'}));                    // {dart, flutter, web}
print(tags.intersection({'flutter', 'ios'}));  // {flutter}

final ages = <String, int>{'Ada': 36, 'Alan': 41};
ages['Grace'] = 85;
print(ages['Bob']);                            // null: missing keys return null
print(ages.containsKey('Ada'));                // true
ages.update('Ada', (v) => v + 1, ifAbsent: () => 0);
ages.putIfAbsent('Linus', () => 55);
ages.remove('Alan');

for (final MapEntry(:key, :value) in ages.entries) {
  print('$key is $value');
}
```

### Collection literals with logic

```dart
final isAdmin = true;
String? promo;                     // maybe null

final menu = [
  'Home',
  if (isAdmin) 'Admin',            // collection if
  for (final i in [1, 2]) 'Page $i', // collection for
  ...['Help', 'About'],            // spread
  ?promo,                          // null-aware element (Dart 3.8+): skipped when null
];

final lengths = {for (final word in menu) word: word.length}; // map comprehension
```

These forms matter a great deal in Flutter, where you build `children: [...]` lists the same way.

### Immutability and sorting

```dart
const fixed = [1, 2, 3];                        // deeply immutable, compile-time
final readOnly = List<int>.unmodifiable(nums);  // runtime read-only copy

final people = [('Ada', 36), ('Alan', 41), ('Bob', 29)];
people.sort((a, b) => a.$2.compareTo(b.$2));    // sort by age, ascending
```

For helpers such as `groupBy`, `sortedBy`, `firstWhereOrNull` and deep equality, add `package:collection`.

## D6. Control flow

```dart
if (score >= 90) {
  print('A');
} else if (score >= 80) {
  print('B');
} else {
  print('C');
}

for (var i = 0; i < 3; i++) {
  print(i);
}

for (final item in items) {
  if (item.isHidden) continue;
  if (item.isLast) break;
  print(item);
}

for (final (index, item) in items.indexed) {
  print('$index: $item');
}

while (queue.isNotEmpty) {
  process(queue.removeFirst());
}

do {
  attempts++;
} while (!connected && attempts < 3);
```

### switch

A `switch` **statement** runs code. Cases do not fall through, so `break` is unnecessary.

```dart
switch (command) {
  case 'start':
    start();
  case 'stop' || 'halt':
    stop();
  default:
    print('Unknown command');
}
```

A `switch` **expression** produces a value and must be exhaustive:

```dart
final label = switch (statusCode) {
  200 => 'OK',
  404 => 'Not found',
  >= 500 && < 600 => 'Server error',
  _ => 'Unexpected',
};
```

`if-case` matches a single pattern:

```dart
if (response case {'data': {'id': int id}}) {
  print('Got id $id');
}
```

`assert(condition, 'message')` checks invariants in debug builds and is removed in release builds.

## D7. Functions

```dart
int add(int a, int b) => a + b;                 // arrow syntax for one expression

String greet(String name, [String greeting = 'Hello']) {  // optional positional
  return '$greeting, $name';
}

void connect({                                   // named parameters
  required String host,
  int port = 443,
  Duration? timeout,
}) {
  // ...
}

void main() {
  print(add(2, 3));                              // 5
  print(greet('Ada'));                           // Hello, Ada
  print(greet('Ada', 'Ciao'));                   // Ciao, Ada
  connect(host: 'example.com', port: 8080);
}
```

Named parameters are optional unless marked `required`. Flutter widget constructors use them almost exclusively.

### Functions are values

```dart
typedef Predicate<T> = bool Function(T value);

List<T> filter<T>(List<T> items, Predicate<T> test) =>
    [for (final item in items) if (test(item)) item];

int Function(int) makeAdder(int by) => (int x) => x + by;  // closure captures `by`

void main() {
  final big = filter([1, 5, 10], (n) => n > 3);   // anonymous function
  final add10 = makeAdder(10);
  print(add10(5));                                // 15

  ['a', 'b'].forEach(print);                      // tear-off: pass a function by name
  final builders = [StringBuffer.new];            // constructor tear-off
}
```

### Generators

```dart
Iterable<int> countTo(int n) sync* {     // lazy synchronous sequence
  for (var i = 1; i <= n; i++) {
    yield i;
  }
}

Stream<int> ticks(int n) async* {        // asynchronous sequence
  for (var i = 0; i < n; i++) {
    await Future<void>.delayed(const Duration(seconds: 1));
    yield i;
  }
}
```

## D8. Classes and objects

```dart
import 'dart:math' as math;

class Point {
  final double x;
  final double y;

  const Point(this.x, this.y);                    // initializing formals
  const Point.origin() : this(0, 0);              // named, redirecting constructor
  Point.fromJson(Map<String, dynamic> json)       // initializer list
      : x = (json['x'] as num).toDouble(),
        y = (json['y'] as num).toDouble();

  double get magnitude => math.sqrt(x * x + y * y);   // getter

  Point operator +(Point other) => Point(x + other.x, y + other.y);

  Point copyWith({double? x, double? y}) => Point(x ?? this.x, y ?? this.y);

  @override
  bool operator ==(Object other) =>
      other is Point && other.x == x && other.y == y;

  @override
  int get hashCode => Object.hash(x, y);

  @override
  String toString() => 'Point($x, $y)';
}

void main() {
  const a = Point(1, 2);
  final b = a + const Point.origin();
  print(a == b);                    // true, because == is overridden
  print(a.copyWith(y: 10));         // Point(1.0, 10.0)
}
```

Key points:

- You create objects by calling the constructor directly (`Point(1, 2)`); `new` is never written at call sites. There are no `public`/`private` keywords either: a name starting with `_` is private **to its library** (file).
- Always override `hashCode` when you override `==`.
- A `const` constructor requires all fields to be `final`. Identical `const` objects are canonicalized, so they share one instance.

### Getters, setters and static members

```dart
class Temperature {
  Temperature(this._celsius);
  double _celsius;

  static const double absoluteZero = -273.15;
  static Temperature freezing() => Temperature(0);

  double get fahrenheit => _celsius * 9 / 5 + 32;
  set fahrenheit(double value) => _celsius = (value - 32) * 5 / 9;
}
```

### Factory constructors

A `factory` constructor can return a cached instance or a subtype:

```dart
class Logger {
  Logger._(this.name);
  final String name;

  static final Map<String, Logger> _cache = {};

  factory Logger(String name) =>
      _cache.putIfAbsent(name, () => Logger._(name));
}
```

### Primary constructors *(Dart 3.13+)*

A primary constructor declares the constructor and its fields in the class header. Parameters marked `var` or `final` become fields.

```dart
class Point(var int x, var int y);                 // two mutable fields

class const Size(final double width, final double height);  // const constructor

class User({required var String _name});           // private field, public parameter name
// call site: User(name: 'Ada')

class Employee(super.name, super.age, final String role) extends Person;

class Fraction(final int numerator, final int denominator) {
  this : assert(denominator != 0);                 // initializer list for the primary constructor

  double get value => numerator / denominator;
}
```

A parameter without `var` or `final` is an ordinary constructor parameter and does not create a field. You can use it to initialize one:

```dart
class DeltaPoint(final int x, int delta) {
  final int y = x + delta;
}
```

The same release added a shorter in-body form: write `new` or `factory` instead of repeating the class name.

```dart
class Vector {
  double x, y;
  new(this.x, this.y);                    // same as Vector(this.x, this.y);
  new zero() : x = 0, y = 0;              // same as Vector.zero()
  factory clone(Vector other) => Vector(other.x, other.y);
}
```

Classic constructors remain fully supported, and most existing code uses them. This guide uses the classic form in longer examples.

### Private named parameters *(Dart 3.12+)*

```dart
class Account {
  Account({required this._balance});   // callers write Account(balance: 100)
  final double _balance;
}
```

## D9. Inheritance, mixins and class modifiers

```dart
import 'dart:math' as math;

abstract class Shape {
  const Shape();
  double get area;                                  // abstract member
  String describe() => '$runtimeType, area ${area.toStringAsFixed(2)}';
}

class Circle extends Shape {
  const Circle(this.radius);
  final double radius;

  @override
  double get area => math.pi * radius * radius;
}

class Rectangle extends Shape {
  const Rectangle(this.width, this.height);
  final double width, height;

  @override
  double get area => width * height;
}

class Square extends Rectangle {
  const Square(double side) : super(side, side);    // call the super constructor
}
```

Super parameters forward arguments without repeating them:

```dart
class Entity {
  const Entity({required this.id});
  final String id;
}

class Customer extends Entity {
  const Customer({required super.id, required this.email});
  final String email;
}
```

### Interfaces

Every class implicitly defines an interface. `implements` takes the API but none of the implementation:

```dart
abstract interface class Cache {
  String? read(String key);
  void write(String key, String value);
}

class MemoryCache implements Cache {
  final _data = <String, String>{};

  @override
  String? read(String key) => _data[key];

  @override
  void write(String key, String value) => _data[key] = value;
}
```

### Mixins

A mixin adds reusable members to a class without inheritance.

```dart
abstract class Animal {
  void breathe() => print('breathing');
}

mixin Walker {
  void walk() => print('walking');
}

mixin Swimmer on Animal {          // can only be applied to Animal subclasses
  void swim() {
    breathe();
    print('swimming');
  }
}

class Duck extends Animal with Walker, Swimmer {}
```

Flutter uses mixins often, for example `SingleTickerProviderStateMixin` and `ChangeNotifier`.

### Class modifiers

| Declaration | Construct | Extend | Implement | Notes |
|---|---|---|---|---|
| `class` | Yes | Yes | Yes | No restrictions |
| `abstract class` | No | Yes | Yes | May have abstract members |
| `base class` | Yes | Yes | No | Subclasses inherit the implementation |
| `interface class` | Yes | No | Yes | Other libraries can implement but not extend |
| `final class` | Yes | No | No | Closed outside its own library |
| `sealed class` | No | Same library only | Same library only | Enables exhaustive `switch` |
| `mixin class` | Yes | Yes | Yes | Usable as both a class and a mixin |
| `abstract interface class` | No | No | Yes | A pure interface |

"Extend" and "Implement" refer to code **outside** the declaring library. Inside the same library there are no restrictions.

`sealed` is the one you will use most. The compiler knows every subtype, so a `switch` over a sealed type is checked for exhaustiveness:

```dart
sealed class LoadState<T> {
  const LoadState();
}

final class Loading<T> extends LoadState<T> {
  const Loading();
}

final class Loaded<T> extends LoadState<T> {
  const Loaded(this.data);
  final T data;
}

final class Failed<T> extends LoadState<T> {
  const Failed(this.message);
  final String message;
}

String render(LoadState<List<String>> state) => switch (state) {
  Loading() => 'Loading...',
  Loaded(:final data) => 'Got ${data.length} items',
  Failed(:final message) => 'Error: $message',
}; // adding a new subtype makes this a compile error until handled
```

## D10. Enums, extensions and extension types

### Enums

```dart
enum Status { idle, loading, done }

void main() {
  print(Status.values);              // [Status.idle, Status.loading, Status.done]
  print(Status.loading.name);        // loading
  print(Status.loading.index);       // 1
  print(Status.values.byName('done'));
}
```

Enhanced enums carry fields, methods and interfaces:

```dart
enum Planet implements Comparable<Planet> {
  mercury(mass: 3.303e+23, radius: 2.4397e6),
  earth(mass: 5.976e+24, radius: 6.37814e6);

  const Planet({required this.mass, required this.radius});

  final double mass;
  final double radius;

  double get surfaceGravity => 6.67430e-11 * mass / (radius * radius);

  @override
  int compareTo(Planet other) => mass.compareTo(other.mass);
}
```

### Extension methods

Add members to types you do not own:

```dart
extension StringX on String {
  String get capitalized =>
      isEmpty ? this : '${this[0].toUpperCase()}${substring(1)}';

  bool get isEmail => RegExp(r'^[^@\s]+@[^@\s]+\.[^@\s]+$').hasMatch(this);
}

extension NumIterableX on Iterable<num> {
  double get average =>
      isEmpty ? 0 : fold<double>(0, (sum, n) => sum + n) / length;
}

extension NullableStringX on String? {
  bool get isNullOrEmpty => this == null || this!.isEmpty;
}

void main() {
  print('dart'.capitalized);        // Dart
  print([1, 2, 3].average);         // 2.0
}
```

Extensions are resolved statically from the declared type, so they do not work on `dynamic`.

### Extension types

An extension type wraps an existing type with a new static interface at **zero runtime cost**. Use it for type-safe IDs and units:

```dart
extension type UserId(int value) {
  bool get isValid => value > 0;
}

extension type OrderId(int value) {}

void loadUser(UserId id) {}

void main() {
  loadUser(UserId(42));      // OK
  // loadUser(42);           // compile error: int is not a UserId
  // loadUser(OrderId(42));  // compile error: wrong kind of id
}
```

At runtime a `UserId` *is* the `int`, so there is no wrapper allocation. Add `implements int` to expose the underlying type's members.

## D11. Generics

```dart
class Cache<K, V> {
  final _store = <K, V>{};

  V? get(K key) => _store[key];
  void set(K key, V value) => _store[key] = value;
}

T clampTo<T extends num>(T value, T min, T max) =>   // bounded type parameter
    value < min ? min : (value > max ? max : value);

void main() {
  final cache = Cache<String, int>()..set('answer', 42);
  print(cache.get('answer'));          // 42
  print(clampTo(15, 0, 10));           // 10
}
```

Generics are **reified**: type arguments exist at runtime, so `value is List<int>` works as written.

A generic `Result` type is a common use of generics together with sealed classes:

```dart
sealed class Result<T> {
  const Result();
}

final class Ok<T> extends Result<T> {
  const Ok(this.value);
  final T value;
}

final class Err<T> extends Result<T> {
  const Err(this.error);
  final Object error;
}

Result<int> parseAge(String input) {
  final age = int.tryParse(input);
  return age == null ? Err(FormatException('Not a number: $input')) : Ok(age);
}
```

## D12. Records and patterns

### Records

A record is an anonymous, immutable, fixed-size bundle of values with structural equality.

```dart
(int, String) pair = (1, 'one');                 // positional fields
print(pair.$1);                                  // 1
print(pair.$2);                                  // one

({int x, int y}) point = (x: 1, y: 2);           // named fields
print(point.x);

(String, {int age}) person = ('Ada', age: 36);   // mixed

print((1, 2) == (1, 2));                         // true: compared by value
```

Records are the idiomatic way to return several values:

```dart
(double lat, double lng) locate() => (45.46, 9.19);

void main() {
  final (lat, lng) = locate();                   // destructure
  print('$lat, $lng');

  var a = 1, b = 2;
  (a, b) = (b, a);                               // swap
}
```

Give a record shape a name with a `typedef`:

```dart
typedef Coordinates = ({double lat, double lng});

Coordinates milan() => (lat: 45.46, lng: 9.19);
```

### Patterns

Patterns test a value's shape and pull data out of it at the same time. They appear in `switch`, `if-case`, variable declarations and `for-in` loops.

```dart
String classify(Object? value) => switch (value) {
  null => 'nothing',
  int n when n < 0 => 'negative int',            // guard clause
  int() => 'int',                                // type test
  String(isEmpty: true) => 'empty string',       // object pattern on a getter
  String(length: final len) => 'string of $len chars',
  [] => 'empty list',
  [final first, ...] => 'list starting with $first',   // list pattern with rest
  {'type': 'user', 'name': String name} => 'user $name', // map pattern
  (int x, int y) => 'point $x,$y',               // record pattern
  _ => 'something else',                         // wildcard
};
```

| Pattern | Example | Matches when |
|---|---|---|
| Constant | `42`, `'ok'`, `Status.done` | The value equals the constant |
| Relational | `>= 18`, `!= 0` | The comparison is true |
| Logical | `a \|\| b`, `a && b` | Either or both subpatterns match |
| Variable | `final x`, `int n`, `var y` | Always (or on a type match), binding the value |
| Wildcard | `_`, `int _` | Always, binding nothing |
| Null-check | `final x?` | The value is not null |
| Null-assert | `x!` | Always; throws if null |
| Cast | `x as String` | Always; throws on a type mismatch |
| List | `[a, b, ...rest]` | The list has that shape |
| Map | `{'k': final v}` | The key exists and its value matches |
| Record | `(x, y: final y)` | The record has that shape |
| Object | `Point(x: 0, y: final y)` | The type matches and its getters match |

Order the cases from most specific to most general. The first match wins:

```dart
String grade(int score) => switch (score) {
  < 0 || > 100 => throw ArgumentError.value(score, 'score'),
  >= 90 => 'A',
  >= 80 => 'B',
  >= 70 => 'C',
  _ => 'F',
};
```

Destructuring nested JSON without a chain of casts:

```dart
final json = {
  'user': {'name': 'Lily', 'age': 13},
  'tags': ['a', 'b'],
};

if (json case {'user': {'name': String name, 'age': int age}}) {
  print('$name is $age');
}
```

Object patterns in declarations and loops:

```dart
final Point(:x, :y) = Point(3, 4);               // binds x and y from getters

for (final MapEntry(:key, :value) in scores.entries) {
  print('$key -> $value');
}
```

## D13. Error handling

Dart separates **exceptions**, which are conditions you expect and handle (network failures, bad input), from **errors**, which are bugs (`StateError`, `RangeError`, `TypeError`). Catch exceptions; fix errors.

```dart
class InsufficientFunds implements Exception {
  const InsufficientFunds(this.shortBy);
  final double shortBy;

  @override
  String toString() => 'InsufficientFunds: short by $shortBy';
}

double withdraw(double balance, double amount) {
  if (amount <= 0) throw ArgumentError.value(amount, 'amount', 'must be positive');
  if (amount > balance) throw InsufficientFunds(amount - balance);
  return balance - amount;
}

void main() {
  try {
    withdraw(50, 80);
  } on InsufficientFunds catch (e) {               // a specific type
    print('Declined: ${e.shortBy}');
  } on FormatException {                           // a type, without the object
    print('Bad format');
  } catch (e, stackTrace) {                        // anything else
    print('Unexpected: $e\n$stackTrace');
    rethrow;                                       // keep the original stack trace
  } finally {
    print('Always runs');
  }
}
```

Guidelines:

- Catch the narrowest type you can. A bare `catch (e)` that swallows everything hides bugs.
- Use `rethrow` rather than `throw e` so the stack trace is preserved.
- For failures that are part of normal control flow, consider returning a `Result` type ([D11](#d11-generics)) so callers must handle both outcomes.

## D14. Asynchronous programming

Dart runs your code on a single thread per isolate, driven by an event loop. Slow operations (I/O, timers, network) return immediately with a `Future` or `Stream` and complete later, so the thread never blocks.

### Futures and async/await

```dart
Future<String> fetchUser(int id) async {
  await Future<void>.delayed(const Duration(milliseconds: 300));  // simulate I/O
  if (id < 0) throw ArgumentError('id must be non-negative');
  return 'user-$id';
}

Future<void> main() async {
  try {
    final user = await fetchUser(1);
    print(user);
  } on ArgumentError catch (e) {
    print('Invalid request: $e');
  }
}
```

An `async` function always returns a `Future`. `await` pauses that function, not the thread, until the future completes.

### Running work concurrently

```dart
// Sequential: about 600 ms
final a = await fetchUser(1);
final b = await fetchUser(2);

// Concurrent, same result type: about 300 ms
final users = await Future.wait([fetchUser(1), fetchUser(2)]);

// Concurrent, different result types, fully typed
final (user, count) = await (fetchUser(1), fetchCount()).wait;

// First to finish
final fastest = await Future.any([fromCache(), fromNetwork()]);

// Give up after a deadline
final value = await fetchUser(1).timeout(const Duration(seconds: 5));
```

If you start a future and deliberately do not wait for it, say so with `unawaited(logEvent())` from `dart:async`. The `unawaited_futures` lint then flags the accidental cases.

A `Completer` adapts callback-based APIs to futures:

```dart
Future<int> waitForCallback() {
  final completer = Completer<int>();
  legacyApi(onDone: completer.complete, onError: completer.completeError);
  return completer.future;
}
```

### Streams

A `Stream` delivers a sequence of asynchronous events.

```dart
Stream<int> countdown(int from) async* {
  for (var i = from; i >= 0; i--) {
    await Future<void>.delayed(const Duration(seconds: 1));
    yield i;
  }
}

Future<void> main() async {
  await for (final n in countdown(3)) {          // consume with await for
    print(n);
  }

  final subscription = countdown(10)             // or with listen
      .where((n) => n.isEven)
      .map((n) => 'T-$n')
      .listen(
        print,
        onError: (Object e) => print('error: $e'),
        onDone: () => print('liftoff'),
      );

  await Future<void>.delayed(const Duration(seconds: 4));
  await subscription.cancel();                   // always cancel what you listen to
}
```

Use a `StreamController` to create a stream you push events into:

```dart
final controller = StreamController<String>.broadcast();

controller.stream.listen((event) => print('A got $event'));
controller.stream.listen((event) => print('B got $event'));

controller.add('hello');
await controller.close();
```

| Kind | Listeners | Buffers before a listener | Typical source |
|---|---|---|---|
| Single-subscription | One | Yes | File reads, HTTP responses |
| Broadcast | Many | No | UI events, app-wide notifications |

### The event loop

Each isolate has two queues. The loop drains the **microtask queue** completely before taking the next item from the **event queue** (I/O, timers, user input).

```dart
import 'dart:async';

void main() {
  print('1 sync');
  Future(() => print('4 event queue'));
  scheduleMicrotask(() => print('3 microtask'));
  print('2 sync');
}
// Prints 1, 2, 3, 4
```

The practical consequence: a long synchronous computation blocks everything, including rendering in Flutter. Move heavy CPU work to another isolate.

## D15. Isolates and concurrency

An isolate is an independent worker with its own memory and event loop. Isolates do not share mutable state; they communicate by passing messages. This removes data races by design.

The simplest tool is `Isolate.run`, which runs a function on a new isolate and returns its result:

```dart
import 'dart:isolate';

int fib(int n) => n < 2 ? n : fib(n - 1) + fib(n - 2);

Future<void> main() async {
  final result = await Isolate.run(() => fib(40));   // the main isolate stays responsive
  print(result);
}
```

For a long-lived worker that handles many requests, use ports:

```dart
import 'dart:isolate';

void worker(SendPort toMain) {
  final inbox = ReceivePort();
  toMain.send(inbox.sendPort);                 // tell main how to reach us

  inbox.listen((message) {
    if (message == 'stop') {
      inbox.close();
    } else if (message is int) {
      toMain.send(message * 2);
    }
  });
}

Future<void> main() async {
  final fromWorker = ReceivePort();
  await Isolate.spawn(worker, fromWorker.sendPort);

  late final SendPort toWorker;
  await for (final message in fromWorker) {
    if (message is SendPort) {
      toWorker = message;
      toWorker.send(21);
    } else {
      print('Result: $message');               // Result: 42
      toWorker.send('stop');
      fromWorker.close();                      // ends the await for loop
    }
  }
}
```

Notes:

- Messages are copied, except for some immutable objects and `TransferableTypedData`. Send plain data, not live objects such as sockets.
- Isolates are not available on the web. In Flutter, `compute()` falls back to running on the main thread there.
- Use an isolate for work that takes more than a few milliseconds of CPU: parsing large JSON, image processing, encryption, heavy sorting.

## D16. Libraries, packages and pub

### Imports

```dart
import 'dart:math';                                  // SDK library
import 'package:http/http.dart' as http;             // package, with a prefix
import 'package:collection/collection.dart' show groupBy;  // only these names
import 'src/utils.dart' hide internalHelper;         // relative, hiding names
import 'heavy_feature.dart' deferred as heavy;       // lazy-loaded (web)

export 'src/public_api.dart';                        // re-export from a library
```

Every `.dart` file is a library. Names beginning with `_` are visible only inside that file. By convention, a package keeps its implementation in `lib/src/` and exposes a public API from `lib/<package>.dart`.

Conditional imports choose an implementation per platform:

```dart
import 'storage_stub.dart'
    if (dart.library.io) 'storage_io.dart'
    if (dart.library.js_interop) 'storage_web.dart';
```

### pubspec.yaml

```yaml
name: inventory
description: Inventory tracking tools.
version: 1.2.0
publish_to: none            # remove to publish on pub.dev

environment:
  sdk: ^3.14.0              # also sets the language version

dependencies:
  http: ^1.2.0              # >=1.2.0 <2.0.0
  collection: ^1.19.0

dev_dependencies:
  test: ^1.25.0
  lints: ^6.0.0
```

Version numbers here are illustrative. `dart pub add <package>` writes the current one for you.

```bash
dart pub get          # resolve and download dependencies
dart pub upgrade      # move to the newest versions the constraints allow
dart pub outdated     # show what is behind
dart pub deps         # print the dependency tree
dart pub publish      # publish to pub.dev
```

Commit `pubspec.lock` for applications so every build uses identical versions. For published packages, it is conventional not to commit it.

### Workspaces (monorepos)

One resolution and one lockfile for several packages:

```yaml
# root pubspec.yaml
name: my_workspace
environment:
  sdk: ^3.14.0
workspace:
  - packages/core
  - packages/app
```

```yaml
# packages/core/pubspec.yaml
name: core
environment:
  sdk: ^3.14.0
resolution: workspace
```

## D17. Recent language features

The language version you get is set by the lower bound of the `sdk` constraint in `pubspec.yaml`. Raise it to use newer syntax.

| Version | Released | Feature |
|---|---|---|
| 3.0 | May 2023 | Records, patterns, sealed classes and class modifiers; sound null safety is mandatory |
| 3.3 | Feb 2024 | Extension types |
| 3.6 | Dec 2024 | Digit separators (`1_000_000`), pub workspaces |
| 3.7 | Feb 2025 | Wildcard variables, new formatter style |
| 3.8 | May 2025 | Null-aware collection elements |
| 3.10 | Nov 2025 | Dot shorthands |
| 3.12 | May 2026 | Private named parameters |
| 3.13 | Aug 2026 | Primary constructors, concise `new`/`factory` constructor syntax |
| 3.14 | Nov 2026 | No new syntax; adds the `dart migrate` command for automated upgrades |

### Dot shorthands *(3.10+)*

When the expected type is known from context, you can omit the type name before a static member, enum value or constructor:

```dart
enum Level { low, medium, high }

class Config {
  const Config({this.level = .medium, this.timeout = .zero});
  final Level level;
  final Duration timeout;
}

void main() {
  Level level = .high;                  // Level.high
  int port = .parse('8080');            // int.parse('8080')
  Duration wait = .zero;                // Duration.zero
  const config = Config(level: .low);

  if (level == .high) print('careful'); // works on the right of ==
}
```

In Flutter this shortens a lot of layout code:

```dart
Column(
  mainAxisAlignment: .center,
  crossAxisAlignment: .start,
  children: [...],
)
```

### Wildcards *(3.7+)*

`_` is a placeholder that binds nothing, so you can use it more than once:

```dart
list.forEach((_) => counter++);
final callback = (_, _) => print('two ignored parameters');
```

### Null-aware elements *(3.8+)*

```dart
String? subtitle;
String? key;

final rows = ['Title', ?subtitle];                 // subtitle added only if non-null
final headers = {'Accept': 'json', ?key: 'value'}; // entry skipped when key is null
final params = {'q': 'dart', 'lang': ?subtitle};   // entry skipped when value is null
```

### What happened to macros

The planned macro system was cancelled in early 2025. Code generation with `build_runner` remains the way to generate `fromJson`, `copyWith` and similar boilerplate (see [D19](#d19-advanced-dart)), and primary constructors remove much of the boilerplate that macros were meant to address.

## D18. Core libraries tour

```dart
import 'dart:convert';
import 'dart:io';
import 'dart:math';

Future<void> main() async {
  // Dates and durations
  final now = DateTime.now();
  final due = now.add(const Duration(days: 7));
  print(due.difference(now).inHours);                     // 168
  print(DateTime.parse('2026-12-07T12:45:00Z').toLocal());
  print(now.toUtc().toIso8601String());
  print(due.isAfter(now));                                // true

  // Regular expressions
  final email = RegExp(r'(\w+)@(\w+)\.com');
  final match = email.firstMatch('write to ada@example.com');
  print(match?.group(1));                                 // ada
  print('a1b22c'.replaceAll(RegExp(r'\d+'), '#'));        // a#b#c

  // URIs
  final uri = Uri.https('api.example.com', '/v1/users', {'page': '2'});
  print(uri);                    // https://api.example.com/v1/users?page=2
  print(Uri.parse('https://x.dev/a?b=c').queryParameters['b']);  // c

  // JSON and encodings
  final text = jsonEncode({'id': 1, 'tags': ['a', 'b']});
  final map = jsonDecode(text) as Map<String, dynamic>;
  print(map['tags']);                                     // [a, b]
  print(base64Encode(utf8.encode('hello')));              // aGVsbG8=

  // Math
  final rng = Random();
  print(rng.nextInt(6) + 1);                              // 1 to 6
  print(max(3, 7));                                       // 7
  print(sqrt(16));                                        // 4.0

  // Files (not available on the web)
  final file = File('notes.txt');
  await file.writeAsString('first line\n', mode: FileMode.append);
  print(await file.readAsLines());

  // Timing
  final watch = Stopwatch()..start();
  await Future<void>.delayed(const Duration(milliseconds: 50));
  print('${watch.elapsedMilliseconds} ms');
}
```

| Library | Contents |
|---|---|
| `dart:core` | Numbers, strings, collections, `DateTime`, `Duration`, `RegExp`, `Uri` (imported automatically) |
| `dart:async` | `Future`, `Stream`, `Timer`, `Completer`, `Zone` |
| `dart:collection` | `Queue`, `LinkedHashMap`, `SplayTreeMap`, `UnmodifiableListView` |
| `dart:convert` | JSON, UTF-8, Base64 |
| `dart:math` | `Random`, `Point`, `min`, `max`, trigonometry |
| `dart:io` | Files, sockets, HTTP server and client, processes (native only) |
| `dart:isolate` | Isolates and ports (native only) |
| `dart:typed_data` | `Uint8List`, `Float64List`, `ByteData` |
| `dart:ffi` | Calling C and other native code (native only) |
| `dart:js_interop` | Calling JavaScript and browser APIs (web only) |
| `dart:developer` | `log`, `debugger`, timeline events |

`dart:mirrors` (reflection) is deprecated. `dart:html` and the older JS libraries are legacy; use `dart:js_interop` with `package:web`.

## D19. Advanced Dart

### The type system in depth

- **Sound**: an expression of static type `T` always evaluates to a `T`. The compiler relies on this to optimize.
- **`Object?` vs `dynamic`**: both accept anything. With `Object?` you must test the type before using it. With `dynamic` any member access compiles and is checked at runtime. Prefer `Object?`.
- **`Never`**: the type of expressions that never finish. It lets `throw` appear anywhere a value is expected.
- **`FutureOr<T>`**: either a `T` or a `Future<T>`. Useful for callbacks that may be sync or async.
- **Covariant generics**: a `List<int>` is a `List<num>`. Reading is safe; writing a `double` through the `List<num>` reference throws at runtime.
- **`covariant`**: lets an override narrow a parameter type, for example `bool shouldRepaint(covariant MyPainter old)`.

```dart
Never fail(String message) => throw StateError(message);

int parsePort(String? raw) {
  final value = raw ?? fail('port is required');   // Never fits where String is expected
  return int.parse(value);
}
```

### const and canonicalization

```dart
const a = Duration(seconds: 1);
const b = Duration(seconds: 1);
print(identical(a, b));          // true: one shared instance

final c = Duration(seconds: 1);  // not const: a new object at runtime
print(identical(a, c));          // false
```

In Flutter, a `const` widget is built once and skipped during rebuilds, which is why `const` constructors matter for performance.

### Callable objects and operators

```dart
class Multiplier {
  const Multiplier(this.factor);
  final int factor;

  int call(int value) => value * factor;     // makes instances callable
}

void main() {
  const triple = Multiplier(3);
  print(triple(5));                          // 15
  print([1, 2].map(triple).toList());        // [3, 6]
}
```

### Annotations

```dart
class Todo {
  const Todo(this.what);
  final String what;
}

@Deprecated('Use fetchAll instead')
List<String> getAll() => fetchAll();

@Todo('cache this')
List<String> fetchAll() => [];
```

Common built-in annotations are `@override`, `@Deprecated`, `@pragma` and, from `package:meta`, `@immutable`, `@protected`, `@visibleForTesting`, `@mustCallSuper` and `@useResult`.

### Code generation

Dart has no runtime reflection in AOT builds, so libraries generate code at build time.

```yaml
dependencies:
  json_annotation: ^4.9.0
dev_dependencies:
  build_runner: ^2.4.0
  json_serializable: ^6.9.0
```

```dart
import 'package:json_annotation/json_annotation.dart';

part 'user.g.dart';                       // generated file

@JsonSerializable()
class User {
  const User({required this.id, required this.name, this.email});

  final int id;
  final String name;
  @JsonKey(name: 'email_address')
  final String? email;

  factory User.fromJson(Map<String, dynamic> json) => _$UserFromJson(json);
  Map<String, dynamic> toJson() => _$UserToJson(this);
}
```

```bash
dart run build_runner build --delete-conflicting-outputs   # generate once
dart run build_runner watch                                # regenerate on save
```

Popular generators: `json_serializable` (JSON), `freezed` (immutable data classes and unions), `drift` (SQL), `riverpod_generator`, `go_router_builder`.

### Zones

A zone is an execution context that survives across async gaps. Its main use is catching errors that no `try` block sees:

```dart
import 'dart:async';

void main() {
  runZonedGuarded(
    () {
      Future<void>.delayed(Duration.zero, () => throw StateError('lost error'));
    },
    (error, stack) => print('Caught by zone: $error'),
  );
}
```

### Native interop (FFI)

`dart:ffi` calls C APIs directly, without message passing:

```dart
import 'dart:ffi';

typedef _AddNative = Int32 Function(Int32 a, Int32 b);
typedef _AddDart = int Function(int a, int b);

void main() {
  final library = DynamicLibrary.open('libnative_add.so');
  final add = library.lookupFunction<_AddNative, _AddDart>('native_add');
  print(add(2, 3));   // 5
}
```

In practice you rarely write bindings by hand:

- **FFIgen** generates Dart bindings from C headers, and from Objective-C APIs on Apple platforms.
- **JNIgen** generates bindings for Java and Kotlin APIs on Android.
- **Build hooks** (`hook/build.dart`) compile and bundle native code as part of `dart build` / `flutter build`, and `@Native` external functions bind to it without manual library loading.

### JavaScript interop and WebAssembly

```dart
import 'dart:js_interop';

@JS('console.log')
external void consoleLog(JSAny? value);

void main() {
  consoleLog('Hello from Dart'.toJS);
}
```

`dart:js_interop` works for both JavaScript and WebAssembly output. Use `package:web` for typed browser APIs.

### Compilation targets

| Command | Output | Use |
|---|---|---|
| `dart run` | JIT in the Dart VM | Development |
| `dart compile exe` | Self-contained native executable | CLI tools, servers |
| `dart compile aot-snapshot` | AOT module run with `dartaotruntime` | Smaller deployments |
| `dart compile js` | JavaScript | Web |
| `dart compile wasm` | WebAssembly (WasmGC) | Web, faster in supporting browsers |

### Performance habits

- Type everything; avoid `dynamic` in hot paths.
- Prefer `final` and `const`.
- Use `StringBuffer` for building strings in loops.
- Remember that `map` and `where` are lazy. Iterating the result twice runs the work twice, so call `.toList()` if you reuse it.
- Use `Uint8List` and other typed lists for binary data.
- Move CPU-heavy work to an isolate.

## D20. Testing and code quality

### Unit tests with package:test

```dart
// test/cart_test.dart
import 'package:test/test.dart';
import 'package:shop/cart.dart';

void main() {
  group('Cart', () {
    late Cart cart;

    setUp(() => cart = Cart());

    test('starts empty', () {
      expect(cart.items, isEmpty);
      expect(cart.total, 0);
    });

    test('adds up prices', () {
      cart
        ..add(const Item('Pen', 1.5))
        ..add(const Item('Book', 12));
      expect(cart.total, closeTo(13.5, 0.001));
      expect(cart.items, hasLength(2));
    });

    test('rejects negative quantities', () {
      expect(() => cart.setQuantity('Pen', -1), throwsArgumentError);
    });

    test('loads saved items', () async {
      await cart.restore();
      expect(cart.items, contains(isA<Item>().having((i) => i.name, 'name', 'Pen')));
    });
  });
}
```

```bash
dart test                          # everything
dart test test/cart_test.dart      # one file
dart test --name "adds up"         # by name
dart test --coverage=coverage      # collect coverage
```

### Static analysis

```yaml
# analysis_options.yaml
include: package:lints/recommended.yaml   # Flutter apps: package:flutter_lints/flutter.yaml

analyzer:
  language:
    strict-casts: true
    strict-inference: true
    strict-raw-types: true
  errors:
    unawaited_futures: warning

linter:
  rules:
    - prefer_final_locals
    - require_trailing_commas
    - avoid_print
    - unawaited_futures
```

### Effective Dart in brief

| Kind | Style | Example |
|---|---|---|
| Types, extensions, enums | `UpperCamelCase` | `HttpClient`, `StringX` |
| Variables, functions, parameters, enum values | `lowerCamelCase` | `itemCount`, `fetchUser` |
| Files, directories, packages, import prefixes | `lowercase_with_underscores` | `user_repository.dart` |
| Constants | `lowerCamelCase` | `defaultTimeout` |

- Run `dart format` on save and do not argue about layout.
- Write `///` doc comments for public APIs; start with a one-sentence summary.
- Prefer composition and small functions. Keep classes focused.
- Make fields `final` and classes immutable unless they have a reason to change.

---

# Part II — Flutter

Flutter is Google's open-source UI toolkit for building apps for Android, iOS, web, Windows, macOS and Linux from one Dart codebase. It does not wrap native widgets. It draws every pixel itself, which is why an app looks and behaves the same on every platform.

## F1. How Flutter works

### The layers

```text
┌──────────────────────────────────────────────────────────┐
│ Your app                                                 │
├──────────────────────────────────────────────────────────┤
│ Design libraries   material_ui, cupertino_ui (packages)  │
├──────────────────────────────────────────────────────────┤
│ Framework (Dart)   widgets → rendering → painting,       │
│                    animation, gestures → foundation      │
├──────────────────────────────────────────────────────────┤
│ Engine (C++)       Impeller renderer, text layout,       │
│                    Dart runtime, platform channels       │
├──────────────────────────────────────────────────────────┤
│ Embedder           Android, iOS, Windows, macOS, Linux,  │
│                    web: surfaces, input, event loop      │
└──────────────────────────────────────────────────────────┘
```

### Three trees

| Tree | What it is | Lifetime |
|---|---|---|
| **Widget** | An immutable description of part of the UI. Cheap to create. | Rebuilt often |
| **Element** | The live instance of a widget at a position in the tree. Holds `State` and manages updates. | Long-lived |
| **RenderObject** | Does layout, painting and hit testing. | Long-lived, updated in place |

When you call `setState`, Flutter rebuilds the affected widgets, compares each new widget with the old one at the same position (same runtime type and key), and updates the existing elements and render objects instead of recreating them. That diff is what makes rebuilding cheap.

### The frame pipeline

1. **Build**: run `build` methods for widgets marked dirty.
2. **Layout**: constraints go down the tree, sizes come back up.
3. **Paint**: render objects record drawing commands into layers.
4. **Composite and raster**: the engine turns layers into pixels on the GPU.

You have about 16 ms per frame at 60 Hz, and 8 ms at 120 Hz.

### Rendering and build modes

**Impeller** is Flutter's renderer on iOS and Android. It compiles its shaders ahead of time, which removes the first-run shader stutter the older Skia backend suffered from. On the web, Flutter renders with CanvasKit or, for WebAssembly builds, Skwasm.

| Mode | Compilation | Command | Use |
|---|---|---|---|
| Debug | JIT, assertions on, hot reload | `flutter run` | Development |
| Profile | AOT, with profiling hooks | `flutter run --profile` | Measuring performance on a real device |
| Release | AOT, optimized | `flutter run --release` | Shipping |

Never judge performance in debug mode.

## F2. Setup and first app

1. Install the Flutter SDK by following the guide for your OS at [docs.flutter.dev/get-started](https://docs.flutter.dev/get-started).
2. Install an editor: VS Code with the Flutter extension, or Android Studio / IntelliJ with the Flutter plugin.
3. For Android, install Android Studio (SDK and emulator). For iOS and macOS, install Xcode. For Windows desktop, install Visual Studio with the C++ workload.
4. Run `flutter doctor` and fix what it reports.

```bash
flutter doctor                         # verify the toolchain
flutter create my_app                  # new app
flutter create --org com.example --platforms android,ios,web my_app
flutter create -t package my_package   # templates: app, package, plugin, plugin_ffi, module
cd my_app
flutter devices                        # list connected devices and emulators
flutter run                            # run in debug mode
flutter run -d chrome                  # choose a device
flutter pub add go_router              # add a dependency
flutter analyze                        # static analysis
flutter test                           # run tests
flutter clean                          # delete build outputs
flutter upgrade                        # update the SDK
```

While `flutter run` is active, press `r` for **hot reload** (inject code, keep state), `R` for **hot restart** (restart the app, lose state), and `q` to quit. Hot reload does not re-run `main()` or `initState()`, so changes there need a hot restart.

### Project structure

```text
my_app/
├── lib/                    # your Dart code
│   └── main.dart           # entry point
├── test/                   # unit and widget tests
├── integration_test/       # end-to-end tests (you create this)
├── assets/                 # images, fonts, data (you create this)
├── android/ ios/ web/      # platform runners and configuration
├── linux/ macos/ windows/
├── pubspec.yaml            # dependencies, assets, metadata
└── analysis_options.yaml   # lints
```

### pubspec.yaml

```yaml
name: my_app
description: A new Flutter project.
publish_to: none
version: 1.0.0+1            # 1.0.0 is the version name, 1 is the build number

environment:
  sdk: ^3.14.0

dependencies:
  flutter:
    sdk: flutter
  material_ui: ^1.0.0       # Material widgets and themes
  cupertino_ui: ^1.0.0      # optional: iOS-style widgets

dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^6.0.0

flutter:
  uses-material-design: true
  assets:
    - assets/images/
```

Version numbers are illustrative; `flutter pub add` writes current ones.

### Your first app

```dart
import 'package:material_ui/material_ui.dart';

void main() => runApp(const MyApp());

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Counter',
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.indigo),
      ),
      home: const CounterPage(),
    );
  }
}

class CounterPage extends StatefulWidget {
  const CounterPage({super.key});

  @override
  State<CounterPage> createState() => _CounterPageState();
}

class _CounterPageState extends State<CounterPage> {
  int _count = 0;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Counter')),
      body: Center(
        child: Text(
          '$_count',
          style: Theme.of(context).textTheme.displayMedium,
        ),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () => setState(() => _count++),
        tooltip: 'Increment',
        child: const Icon(Icons.add),
      ),
    );
  }
}
```

### Migrating an older project to material_ui

Projects created before Flutter 3.50 import `package:flutter/material.dart`, which is now deprecated.

```bash
dart fix --apply --code=migrate_design_widgets   # rewrites the imports
flutter pub add material_ui                      # if the fix did not add it
flutter pub add cupertino_ui                     # only if you use Cupertino widgets
```

If a dependency has not migrated yet and reads the theme from context, wrap your app with the compatibility bridge until it does:

```dart
MaterialApp(
  builder: (context, child) {
    // ignore: deprecated_member_use
    return MaterialUiCompatibilityBridge(child: child!);
  },
  home: const HomeScreen(),
)
```

The bridge passes theme and localization data to widgets from the old library. It cannot help when a dependency's public API takes old-library types such as `ColorScheme`; that dependency has to be updated first.

## F3. Widgets, state and lifecycle

Everything you see is a widget, and so are things you do not see, such as padding, alignment and gesture detection. You build UIs by **composing** small widgets, not by subclassing big ones.

### StatelessWidget

A stateless widget depends only on its constructor arguments and on inherited data such as the theme.

```dart
class Greeting extends StatelessWidget {
  const Greeting({super.key, required this.name});

  final String name;

  @override
  Widget build(BuildContext context) {
    return Text('Hello, $name', style: Theme.of(context).textTheme.titleLarge);
  }
}
```

With Dart 3.13+ you may also see widgets declared with a primary constructor:

```dart
class const Greeting({super.key, required final String name}) extends StatelessWidget {
  @override
  Widget build(BuildContext context) => Text('Hello, $name');
}
```

### StatefulWidget

A stateful widget pairs an immutable widget with a long-lived `State` object.

```dart
import 'dart:async';

import 'package:material_ui/material_ui.dart';

class TickCounter extends StatefulWidget {
  const TickCounter({super.key, this.interval = const Duration(seconds: 1)});

  final Duration interval;

  @override
  State<TickCounter> createState() => _TickCounterState();
}

class _TickCounterState extends State<TickCounter> {
  Timer? _timer;
  int _ticks = 0;

  @override
  void initState() {
    super.initState();                 // one-time setup. No BuildContext lookups here.
    _start();
  }

  @override
  void didChangeDependencies() {
    super.didChangeDependencies();     // safe place for Theme.of / MediaQuery.of
  }

  @override
  void didUpdateWidget(covariant TickCounter oldWidget) {
    super.didUpdateWidget(oldWidget);  // the parent rebuilt with new arguments
    if (oldWidget.interval != widget.interval) _start();
  }

  void _start() {
    _timer?.cancel();
    _timer = Timer.periodic(widget.interval, (_) => setState(() => _ticks++));
  }

  @override
  void dispose() {
    _timer?.cancel();                  // release timers, controllers, subscriptions
    super.dispose();
  }

  @override
  Widget build(BuildContext context) => Text('$_ticks');
}
```

### The State lifecycle

| Method | Called | Use for |
|---|---|---|
| `createState` | Once, when the widget is inserted | Creating the `State` |
| `initState` | Once | Creating controllers, starting subscriptions |
| `didChangeDependencies` | After `initState` and when an inherited widget changes | Work that depends on `Theme`, `MediaQuery`, etc. |
| `build` | Whenever the widget is dirty | Returning the widget tree. Keep it pure and fast. |
| `didUpdateWidget` | When the parent passes a new widget of the same type | Reacting to changed arguments |
| `setState` | By you | Marking the widget dirty after changing state |
| `deactivate` | When removed from the tree, possibly temporarily | Rarely needed |
| `dispose` | Once, when removed permanently | Cleaning up |

Rules of `setState`:

- Change the state inside (or just before) the callback, then let `build` read it.
- Never call it from `build`.
- After an `await`, check `mounted` first. The widget may be gone.

### BuildContext

A `BuildContext` is a widget's handle to its location in the tree. You use it to look up ancestors: `Theme.of(context)`, `MediaQuery.sizeOf(context)`, `Navigator.of(context)`, `ScaffoldMessenger.of(context)`.

Two rules prevent most context bugs:

1. A lookup finds ancestors of *that* context. If the `Scaffold` is created in the same `build` method, its context is not above yours; use a `Builder` or extract a widget.
2. Do not use a context after an `await` without checking it is still mounted:

```dart
FilledButton(
  onPressed: () async {
    final saved = await repository.save(draft);
    if (!context.mounted) return;
    ScaffoldMessenger.of(context).showSnackBar(
      SnackBar(content: Text(saved ? 'Saved' : 'Could not save')),
    );
  },
  child: const Text('Save'),
)
```

### Keys

Flutter matches old and new widgets by type and position. A key adds identity so state follows the right item when a list is reordered, filtered or has items removed.

```dart
ListView(
  children: [
    for (final todo in todos)
      TodoTile(key: ValueKey(todo.id), todo: todo),   // state stays with its todo
  ],
)
```

| Key | Use |
|---|---|
| `ValueKey(id)` | Items with a stable unique value |
| `ObjectKey(object)` | Identity is the object itself |
| `UniqueKey()` | Force a fresh state every time it is created |
| `GlobalKey<T>()` | Access a widget's state from elsewhere (`Form`), or move it across the tree. Expensive; use sparingly. |
| `PageStorageKey(name)` | Preserve scroll position across tab switches |

### const widgets

```dart
const SizedBox(height: 16)        // built once, reused, skipped on rebuild
const Padding(
  padding: EdgeInsets.all(8),
  child: Icon(Icons.star),
)
```

Add `const` wherever the analyzer allows it. The `prefer_const_constructors` lint finds the places.

## F4. Layout

One rule explains all Flutter layout:

> **Constraints go down. Sizes go up. The parent sets the position.**

A parent gives each child a minimum and maximum width and height. The child picks a size within those limits. The parent then places the child. A widget cannot choose its own position, and it cannot be bigger or smaller than its constraints allow.

### Core layout widgets

| Widget | Purpose |
|---|---|
| `Row`, `Column` | Lay out children horizontally or vertically |
| `Expanded`, `Flexible`, `Spacer` | Share the free space inside a `Row` or `Column` |
| `Stack`, `Positioned` | Overlap children |
| `Container` | Padding, margin, decoration, size and alignment in one |
| `SizedBox` | A fixed size, or a gap |
| `Padding` | Space around a child |
| `Align`, `Center` | Position a child within the available space |
| `ConstrainedBox`, `AspectRatio`, `FractionallySizedBox` | Control size |
| `Wrap` | Flow children onto multiple lines |
| `FittedBox` | Scale a child to fit |
| `LayoutBuilder` | Build based on the parent's constraints |
| `SafeArea` | Avoid notches and system bars |

### Row and Column

```dart
class ProfileCard extends StatelessWidget {
  const ProfileCard({super.key, required this.name, required this.role});

  final String name;
  final String role;

  @override
  Widget build(BuildContext context) {
    final theme = Theme.of(context);
    return Card(
      child: Padding(
        padding: const EdgeInsets.all(16),
        child: Row(
          children: [
            CircleAvatar(radius: 28, child: Text(name[0])),
            const SizedBox(width: 16),
            Expanded(                                   // takes the remaining width
              child: Column(
                crossAxisAlignment: CrossAxisAlignment.start,
                mainAxisSize: MainAxisSize.min,
                children: [
                  Text(
                    name,
                    style: theme.textTheme.titleMedium,
                    overflow: TextOverflow.ellipsis,
                  ),
                  Text(role, style: theme.textTheme.bodySmall),
                ],
              ),
            ),
            IconButton(onPressed: () {}, icon: const Icon(Icons.more_vert)),
          ],
        ),
      ),
    );
  }
}
```

- `mainAxisAlignment` distributes children along the direction of the row or column (`start`, `center`, `end`, `spaceBetween`, `spaceAround`, `spaceEvenly`).
- `crossAxisAlignment` aligns them on the other axis (`start`, `center`, `end`, `stretch`).
- `spacing: 8` on a `Row` or `Column` puts a fixed gap between children, replacing manual `SizedBox` gaps.

```dart
Row(
  children: [
    Expanded(flex: 2, child: Container(color: Colors.red, height: 40)),    // 2/3
    Expanded(child: Container(color: Colors.blue, height: 40)),            // 1/3
  ],
)
```

`Expanded` forces the child to fill its share. `Flexible` lets the child be smaller than its share. `Spacer` is an empty `Expanded`.

### Stack

```dart
Stack(
  alignment: Alignment.center,
  children: [
    Image.asset('assets/images/cover.jpg', fit: BoxFit.cover),
    Positioned(
      right: 8,
      bottom: 8,
      child: Container(
        padding: const EdgeInsets.symmetric(horizontal: 8, vertical: 4),
        decoration: BoxDecoration(
          color: Colors.black.withValues(alpha: 0.6),
          borderRadius: BorderRadius.circular(8),
        ),
        child: const Text('NEW', style: TextStyle(color: Colors.white)),
      ),
    ),
  ],
)
```

### Container and decoration

```dart
Container(
  width: 200,
  padding: const EdgeInsets.all(16),
  margin: const EdgeInsets.symmetric(vertical: 8),
  decoration: BoxDecoration(
    gradient: const LinearGradient(colors: [Colors.indigo, Colors.purple]),
    borderRadius: BorderRadius.circular(16),
    boxShadow: const [
      BoxShadow(color: Colors.black26, blurRadius: 8, offset: Offset(0, 4)),
    ],
  ),
  child: const Text('Decorated', style: TextStyle(color: Colors.white)),
)
```

If you only need one of its features, use the specific widget (`Padding`, `SizedBox`, `DecoratedBox`, `ColoredBox`). They are lighter and can be `const`.

### Common layout errors

| Error | Cause | Fix |
|---|---|---|
| "A RenderFlex overflowed by N pixels" | Children are wider or taller than the `Row` or `Column` | Wrap the flexible child in `Expanded`/`Flexible`, or make the content scrollable |
| "Vertical viewport was given unbounded height" | A `ListView` inside a `Column` has no height limit | Wrap the `ListView` in `Expanded` |
| "RenderBox was not laid out" | Usually a consequence of the two above | Fix the first error in the log |
| "BoxConstraints forces an infinite width" | A widget that wants to be as big as possible sits inside an unbounded parent, such as a `TextField` in a `Row` | Wrap it in `Expanded` or give it a width |
| "Incorrect use of ParentDataWidget" | `Expanded` outside a flex, or `Positioned` outside a `Stack` | Move it to be a direct child of the right parent |

Turn on **Show guidelines** in the Flutter inspector (or set `debugPaintSizeEnabled = true`) to see every box.

## F5. Essential widgets

### Text, icons and images

```dart
Text(
  'Headline',
  style: Theme.of(context).textTheme.headlineSmall,
  maxLines: 2,
  overflow: TextOverflow.ellipsis,
  textAlign: TextAlign.center,
)

Text.rich(
  TextSpan(
    text: 'Agree to the ',
    children: [
      TextSpan(
        text: 'terms',
        style: TextStyle(
          color: Theme.of(context).colorScheme.primary,
          fontWeight: FontWeight.bold,
        ),
      ),
    ],
  ),
)

const Icon(Icons.favorite, color: Colors.pink, size: 32, semanticLabel: 'Favorite')

Image.asset('assets/images/logo.png', width: 120)
Image.network(
  'https://example.com/photo.jpg',
  fit: BoxFit.cover,
  loadingBuilder: (context, child, progress) =>
      progress == null ? child : const Center(child: CircularProgressIndicator()),
  errorBuilder: (context, error, stack) => const Icon(Icons.broken_image),
)
```

### Buttons

```dart
FilledButton(onPressed: save, child: const Text('Save'))            // primary action
FilledButton.tonal(onPressed: share, child: const Text('Share'))    // secondary
OutlinedButton(onPressed: cancel, child: const Text('Cancel'))      // medium emphasis
TextButton(onPressed: skip, child: const Text('Skip'))              // low emphasis
ElevatedButton.icon(
  onPressed: upload,
  icon: const Icon(Icons.upload),
  label: const Text('Upload'),
)
IconButton(onPressed: close, icon: const Icon(Icons.close), tooltip: 'Close')
```

Pass `onPressed: null` to disable a button.

### Scaffold and navigation bar

```dart
class HomeShell extends StatefulWidget {
  const HomeShell({super.key});

  @override
  State<HomeShell> createState() => _HomeShellState();
}

class _HomeShellState extends State<HomeShell> {
  int _index = 0;

  static const _pages = [
    Center(child: Text('Feed')),
    Center(child: Text('Search')),
    Center(child: Text('Profile')),
  ];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('My app'),
        actions: [
          IconButton(onPressed: () {}, icon: const Icon(Icons.settings)),
        ],
      ),
      body: IndexedStack(index: _index, children: _pages),   // keeps each tab's state
      bottomNavigationBar: NavigationBar(
        selectedIndex: _index,
        onDestinationSelected: (i) => setState(() => _index = i),
        destinations: const [
          NavigationDestination(
            icon: Icon(Icons.home_outlined),
            selectedIcon: Icon(Icons.home),
            label: 'Feed',
          ),
          NavigationDestination(icon: Icon(Icons.search), label: 'Search'),
          NavigationDestination(icon: Icon(Icons.person_outline), label: 'Profile'),
        ],
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () {},
        child: const Icon(Icons.add),
      ),
    );
  }
}
```

### Lists and grids

Use the `.builder` constructors for anything longer than a screen. They create items lazily as they scroll into view.

```dart
ListView.builder(
  itemCount: articles.length,
  itemBuilder: (context, index) {
    final article = articles[index];
    return ListTile(
      leading: const Icon(Icons.article_outlined),
      title: Text(article.title),
      subtitle: Text(article.author),
      trailing: const Icon(Icons.chevron_right),
      onTap: () => onOpen(article),
    );
  },
)

ListView.separated(
  itemCount: contacts.length,
  separatorBuilder: (context, index) => const Divider(height: 1),
  itemBuilder: (context, index) => ListTile(title: Text(contacts[index].name)),
)

GridView.builder(
  padding: const EdgeInsets.all(12),
  gridDelegate: const SliverGridDelegateWithMaxCrossAxisExtent(
    maxCrossAxisExtent: 200,        // as many columns as fit, each up to 200 wide
    mainAxisSpacing: 12,
    crossAxisSpacing: 12,
    childAspectRatio: 3 / 4,
  ),
  itemCount: products.length,
  itemBuilder: (context, index) => ProductTile(product: products[index]),
)
```

Pull to refresh:

```dart
RefreshIndicator(
  onRefresh: viewModel.reload,      // must return a Future
  child: ListView.builder(...),
)
```

### Dialogs, snack bars and bottom sheets

```dart
Future<bool> confirmDelete(BuildContext context) async {
  final confirmed = await showDialog<bool>(
    context: context,
    builder: (context) => AlertDialog(
      title: const Text('Delete item?'),
      content: const Text('This cannot be undone.'),
      actions: [
        TextButton(
          onPressed: () => Navigator.pop(context, false),
          child: const Text('Cancel'),
        ),
        FilledButton(
          onPressed: () => Navigator.pop(context, true),
          child: const Text('Delete'),
        ),
      ],
    ),
  );
  return confirmed ?? false;         // null when dismissed by tapping outside
}

void showUndo(BuildContext context, VoidCallback onUndo) {
  ScaffoldMessenger.of(context).showSnackBar(
    SnackBar(
      content: const Text('Item deleted'),
      action: SnackBarAction(label: 'Undo', onPressed: onUndo),
    ),
  );
}

void showFilters(BuildContext context) {
  showModalBottomSheet<void>(
    context: context,
    showDragHandle: true,
    isScrollControlled: true,        // lets the sheet grow past half the screen
    builder: (context) => const Padding(
      padding: EdgeInsets.all(24),
      child: FilterForm(),
    ),
  );
}
```

### Tabs

```dart
DefaultTabController(
  length: 2,
  child: Scaffold(
    appBar: AppBar(
      title: const Text('Orders'),
      bottom: const TabBar(tabs: [Tab(text: 'Open'), Tab(text: 'Closed')]),
    ),
    body: const TabBarView(children: [OpenOrders(), ClosedOrders()]),
  ),
)
```

### More widgets worth knowing

| Need | Widget |
|---|---|
| Selection | `Checkbox`, `Switch`, `Slider`, `SegmentedButton`, `Chip` variants, `DropdownMenu` |
| Progress | `CircularProgressIndicator`, `LinearProgressIndicator` |
| Structure | `Card`, `ListTile`, `ExpansionTile`, `Divider`, `Drawer`, `NavigationRail`, `NavigationDrawer` |
| Pickers | `showDatePicker`, `showTimePicker`, `showDateRangePicker` |
| Search | `SearchAnchor`, `SearchBar` |
| Menus | `MenuAnchor`, `PopupMenuButton` |
| Paging | `PageView`, `CarouselView`, `TabBarView` |
| iOS style (`cupertino_ui`) | `CupertinoApp`, `CupertinoNavigationBar`, `CupertinoButton`, `CupertinoPicker`, `CupertinoSwitch` |

## F6. Theming and styling

Define colors, typography and component styles once in `ThemeData`, then read them from context. Avoid hard-coding colors in widgets.

```dart
const _seed = Color(0xFF3F51B5);

ThemeData _theme(Brightness brightness) {
  final scheme = ColorScheme.fromSeed(seedColor: _seed, brightness: brightness);
  return ThemeData(
    colorScheme: scheme,
    textTheme: const TextTheme(
      titleLarge: TextStyle(fontWeight: FontWeight.w700),
    ),
    filledButtonTheme: FilledButtonThemeData(
      style: FilledButton.styleFrom(
        minimumSize: const Size(64, 48),
        shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(12)),
      ),
    ),
    cardTheme: const CardThemeData(
      elevation: 0,
      margin: EdgeInsets.symmetric(vertical: 6),
    ),
  );
}

MaterialApp(
  theme: _theme(Brightness.light),
  darkTheme: _theme(Brightness.dark),
  themeMode: ThemeMode.system,      // follow the OS setting
  home: const HomeShell(),
)
```

Reading the theme:

```dart
final scheme = Theme.of(context).colorScheme;
final text = Theme.of(context).textTheme;

Container(
  color: scheme.primaryContainer,
  child: Text(
    'Hello',
    style: text.titleMedium?.copyWith(color: scheme.onPrimaryContainer),
  ),
)
```

`ColorScheme` pairs each surface color with an "on" color that is readable on top of it: `primary`/`onPrimary`, `surface`/`onSurface`, `error`/`onError`, and so on. Using the pairs keeps contrast correct in both light and dark themes.

### Letting the user choose the theme

```dart
final themeMode = ValueNotifier<ThemeMode>(ThemeMode.system);

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return ValueListenableBuilder<ThemeMode>(
      valueListenable: themeMode,
      builder: (context, mode, _) => MaterialApp(
        theme: _theme(Brightness.light),
        darkTheme: _theme(Brightness.dark),
        themeMode: mode,
        home: const HomeShell(),
      ),
    );
  }
}

// Anywhere: themeMode.value = ThemeMode.dark;
```

### Custom design tokens with ThemeExtension

```dart
import 'dart:ui' show lerpDouble;

import 'package:material_ui/material_ui.dart';

@immutable
class AppSpacing extends ThemeExtension<AppSpacing> {
  const AppSpacing({required this.small, required this.large});

  final double small;
  final double large;

  @override
  AppSpacing copyWith({double? small, double? large}) =>
      AppSpacing(small: small ?? this.small, large: large ?? this.large);

  @override
  AppSpacing lerp(ThemeExtension<AppSpacing>? other, double t) {
    if (other is! AppSpacing) return this;
    return AppSpacing(
      small: lerpDouble(small, other.small, t)!,
      large: lerpDouble(large, other.large, t)!,
    );
  }
}

// Register: ThemeData(extensions: const [AppSpacing(small: 8, large: 24)])
// Read:     final spacing = Theme.of(context).extension<AppSpacing>()!;
```

### State-dependent styles

```dart
FilledButton(
  onPressed: submit,
  style: ButtonStyle(
    backgroundColor: WidgetStateProperty.resolveWith((states) {
      if (states.contains(WidgetState.disabled)) return Colors.grey.shade400;
      if (states.contains(WidgetState.pressed)) return Colors.indigo.shade800;
      return Colors.indigo;
    }),
  ),
  child: const Text('Submit'),
)
```

### Custom fonts

```yaml
flutter:
  fonts:
    - family: Inter
      fonts:
        - asset: assets/fonts/Inter-Regular.ttf
        - asset: assets/fonts/Inter-Bold.ttf
          weight: 700
```

```dart
ThemeData(fontFamily: 'Inter', colorScheme: scheme)
```

The `google_fonts` package loads fonts by name; bundle the files for production so the app works offline.

## F7. Input, forms and gestures

### Text fields

```dart
class SearchBox extends StatefulWidget {
  const SearchBox({super.key, required this.onSearch});

  final ValueChanged<String> onSearch;

  @override
  State<SearchBox> createState() => _SearchBoxState();
}

class _SearchBoxState extends State<SearchBox> {
  final _controller = TextEditingController();
  final _focusNode = FocusNode();

  @override
  void dispose() {
    _controller.dispose();     // controllers and focus nodes must be disposed
    _focusNode.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return TextField(
      controller: _controller,
      focusNode: _focusNode,
      textInputAction: TextInputAction.search,
      onSubmitted: widget.onSearch,
      decoration: InputDecoration(
        hintText: 'Search',
        prefixIcon: const Icon(Icons.search),
        border: const OutlineInputBorder(),
        suffixIcon: IconButton(
          icon: const Icon(Icons.clear),
          tooltip: 'Clear',
          onPressed: () {
            _controller.clear();
            _focusNode.requestFocus();
          },
        ),
      ),
    );
  }
}
```

### Forms with validation

```dart
class LoginForm extends StatefulWidget {
  const LoginForm({super.key, required this.onSubmit});

  final Future<void> Function(String email, String password) onSubmit;

  @override
  State<LoginForm> createState() => _LoginFormState();
}

class _LoginFormState extends State<LoginForm> {
  final _formKey = GlobalKey<FormState>();
  final _email = TextEditingController();
  final _password = TextEditingController();
  bool _busy = false;

  @override
  void dispose() {
    _email.dispose();
    _password.dispose();
    super.dispose();
  }

  Future<void> _submit() async {
    if (!_formKey.currentState!.validate()) return;
    setState(() => _busy = true);
    try {
      await widget.onSubmit(_email.text.trim(), _password.text);
    } finally {
      if (mounted) setState(() => _busy = false);
    }
  }

  @override
  Widget build(BuildContext context) {
    return Form(
      key: _formKey,
      autovalidateMode: AutovalidateMode.onUserInteraction,
      child: Column(
        children: [
          TextFormField(
            controller: _email,
            keyboardType: TextInputType.emailAddress,
            textInputAction: TextInputAction.next,
            autofillHints: const [AutofillHints.email],
            decoration: const InputDecoration(labelText: 'Email'),
            validator: (value) => (value == null || !value.contains('@'))
                ? 'Enter a valid email'
                : null,
          ),
          const SizedBox(height: 12),
          TextFormField(
            controller: _password,
            obscureText: true,
            autofillHints: const [AutofillHints.password],
            onFieldSubmitted: (_) => _submit(),
            decoration: const InputDecoration(labelText: 'Password'),
            validator: (value) => (value == null || value.length < 8)
                ? 'Use at least 8 characters'
                : null,
          ),
          const SizedBox(height: 24),
          FilledButton(
            onPressed: _busy ? null : _submit,
            child: _busy
                ? const SizedBox.square(
                    dimension: 18,
                    child: CircularProgressIndicator(strokeWidth: 2),
                  )
                : const Text('Sign in'),
          ),
        ],
      ),
    );
  }
}
```

To keep fields visible above the keyboard, put the form in a `SingleChildScrollView` or `ListView`. `Scaffold` resizes its body for the keyboard by default.

### Gestures

```dart
class DraggableBox extends StatefulWidget {
  const DraggableBox({super.key});

  @override
  State<DraggableBox> createState() => _DraggableBoxState();
}

class _DraggableBoxState extends State<DraggableBox> {
  Offset _offset = Offset.zero;

  @override
  Widget build(BuildContext context) {
    return Transform.translate(
      offset: _offset,
      child: GestureDetector(
        onPanUpdate: (details) => setState(() => _offset += details.delta),
        onDoubleTap: () => setState(() => _offset = Offset.zero),
        child: Container(width: 96, height: 96, color: Colors.indigo),
      ),
    );
  }
}
```

- `GestureDetector` recognizes taps, double taps, long presses, drags and scales, with no visual feedback.
- `InkWell` adds the Material ripple; it needs a `Material` ancestor.
- `Dismissible` gives swipe-to-delete:

```dart
Dismissible(
  key: ValueKey(item.id),
  direction: DismissDirection.endToStart,
  background: Container(
    color: Theme.of(context).colorScheme.error,
    alignment: Alignment.centerRight,
    padding: const EdgeInsets.only(right: 16),
    child: const Icon(Icons.delete, color: Colors.white),
  ),
  onDismissed: (_) => onRemove(item),
  child: ListTile(title: Text(item.title)),
)
```

- `InteractiveViewer` adds pan and pinch-zoom to any child.
- `Draggable` and `DragTarget` implement drag and drop.

## F8. Navigation and routing

### Navigator basics

```dart
// Push a screen
Navigator.of(context).push(
  MaterialPageRoute<void>(builder: (context) => DetailScreen(id: item.id)),
);

// Go back
Navigator.of(context).pop();

// Push and wait for a result
final picked = await Navigator.of(context).push<Color>(
  MaterialPageRoute(builder: (context) => const ColorPickerScreen()),
);
// In ColorPickerScreen: Navigator.of(context).pop(Colors.teal);

// Replace the current screen, or clear the stack
Navigator.of(context).pushReplacement(
  MaterialPageRoute<void>(builder: (context) => const HomeScreen()),
);
Navigator.of(context).pushAndRemoveUntil(
  MaterialPageRoute<void>(builder: (context) => const LoginScreen()),
  (route) => false,
);
```

This imperative API is fine for small apps. For deep links, web URLs, authentication redirects or nested navigation, use a declarative router. The Flutter team maintains `go_router`.

### go_router

```bash
flutter pub add go_router
```

```dart
import 'package:go_router/go_router.dart';
import 'package:material_ui/material_ui.dart';

class AuthController extends ChangeNotifier {
  bool _loggedIn = false;
  bool get isLoggedIn => _loggedIn;

  void setLoggedIn(bool value) {
    _loggedIn = value;
    notifyListeners();
  }
}

final auth = AuthController();

final router = GoRouter(
  initialLocation: '/',
  refreshListenable: auth,                       // re-run redirect when auth changes
  redirect: (context, state) {
    final loggingIn = state.matchedLocation == '/login';
    if (!auth.isLoggedIn && !loggingIn) return '/login';
    if (auth.isLoggedIn && loggingIn) return '/';
    return null;                                 // no redirect
  },
  routes: [
    GoRoute(
      path: '/',
      builder: (context, state) => const HomeScreen(),
      routes: [
        GoRoute(
          path: 'product/:id',                   // matches /product/42
          builder: (context, state) => ProductScreen(
            id: state.pathParameters['id']!,
            tab: state.uri.queryParameters['tab'],   // /product/42?tab=reviews
          ),
        ),
      ],
    ),
    GoRoute(path: '/login', builder: (context, state) => const LoginScreen()),
  ],
  errorBuilder: (context, state) => NotFoundScreen(uri: state.uri),
);

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) => MaterialApp.router(routerConfig: router);
}
```

```dart
context.go('/product/42');            // replace the stack to match this location
context.push('/product/42');          // push on top of the current stack
context.pop();                        // go back
final result = await context.push<bool>('/confirm');
```

`go` is for moving between destinations (and is what a deep link does). `push` is for a temporary screen you expect to come back from.

### Persistent bottom navigation with nested stacks

```dart
StatefulShellRoute.indexedStack(
  builder: (context, state, navigationShell) =>
      ScaffoldWithNavBar(navigationShell: navigationShell),
  branches: [
    StatefulShellBranch(
      routes: [
        GoRoute(
          path: '/feed',
          builder: (context, state) => const FeedScreen(),
          routes: [
            GoRoute(
              path: 'post/:id',
              builder: (context, state) =>
                  PostScreen(id: state.pathParameters['id']!),
            ),
          ],
        ),
      ],
    ),
    StatefulShellBranch(
      routes: [
        GoRoute(path: '/settings', builder: (context, state) => const SettingsScreen()),
      ],
    ),
  ],
)

class ScaffoldWithNavBar extends StatelessWidget {
  const ScaffoldWithNavBar({super.key, required this.navigationShell});

  final StatefulNavigationShell navigationShell;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: navigationShell,
      bottomNavigationBar: NavigationBar(
        selectedIndex: navigationShell.currentIndex,
        onDestinationSelected: (index) => navigationShell.goBranch(
          index,
          initialLocation: index == navigationShell.currentIndex,  // re-tap resets the tab
        ),
        destinations: const [
          NavigationDestination(icon: Icon(Icons.home), label: 'Feed'),
          NavigationDestination(icon: Icon(Icons.settings), label: 'Settings'),
        ],
      ),
    );
  }
}
```

Each branch keeps its own navigation stack and scroll position.

### Intercepting the back button

```dart
PopScope(
  canPop: !hasUnsavedChanges,
  onPopInvokedWithResult: (didPop, result) async {
    if (didPop) return;
    final discard = await confirmDiscard(context);
    if (discard && context.mounted) Navigator.of(context).pop();
  },
  child: const EditorBody(),
)
```

### Deep links

go_router handles incoming URLs automatically once the platform is configured: Android App Links need an intent filter in `AndroidManifest.xml` and a hosted `assetlinks.json`; iOS Universal Links need the Associated Domains capability and a hosted `apple-app-site-association` file. DevTools includes a deep link validator.

## F9. State management

**Ephemeral state** belongs to one widget: the selected tab, whether a panel is expanded, the text in a field. Keep it in a `State` object with `setState`.

**App state** is shared across screens or outlives them: the signed-in user, a shopping cart, cached data. It needs to live above the widgets that use it, with a way to notify them of changes.

### Lifting state up

When two widgets need the same state, move it to their closest common ancestor and pass data down and callbacks up:

```dart
class Counter extends StatefulWidget {
  const Counter({super.key});

  @override
  State<Counter> createState() => _CounterState();
}

class _CounterState extends State<Counter> {
  int _count = 0;

  @override
  Widget build(BuildContext context) {
    return Row(
      children: [
        CountLabel(count: _count),                               // data down
        IncrementButton(onPressed: () => setState(() => _count++)),  // events up
      ],
    );
  }
}
```

### ValueNotifier and ChangeNotifier

These ship with Flutter and need no package.

```dart
final counter = ValueNotifier<int>(0);

ValueListenableBuilder<int>(
  valueListenable: counter,
  builder: (context, value, child) => Text('$value'),
)

// counter.value++ rebuilds only the builder above
```

```dart
import 'dart:collection';

class CartModel extends ChangeNotifier {
  final List<Item> _items = [];

  UnmodifiableListView<Item> get items => UnmodifiableListView(_items);
  double get total => _items.fold(0.0, (sum, item) => sum + item.price);

  void add(Item item) {
    _items.add(item);
    notifyListeners();
  }

  void remove(Item item) {
    _items.remove(item);
    notifyListeners();
  }
}

ListenableBuilder(
  listenable: cart,
  builder: (context, child) => Text('Total: ${cart.total.toStringAsFixed(2)}'),
)
```

### InheritedWidget

`InheritedWidget` is the mechanism behind `Theme.of(context)` and behind most state management packages. It makes a value available to every descendant and rebuilds the ones that depend on it.

```dart
class CartScope extends InheritedNotifier<CartModel> {
  const CartScope({
    super.key,
    required CartModel super.notifier,
    required super.child,
  });

  static CartModel of(BuildContext context) =>
      context.dependOnInheritedWidgetOfExactType<CartScope>()!.notifier!;
}

// Provide: CartScope(notifier: CartModel(), child: const MyApp())
// Consume: final cart = CartScope.of(context);   // rebuilds when the cart notifies
```

### provider

A thin, widely used wrapper around `InheritedWidget`.

```dart
import 'package:provider/provider.dart';

void main() {
  runApp(
    ChangeNotifierProvider(
      create: (_) => CartModel(),
      child: const MyApp(),
    ),
  );
}

// In build: rebuild when the cart changes
final cart = context.watch<CartModel>();

// In callbacks: read once, without subscribing
context.read<CartModel>().add(item);

// Rebuild only when one derived value changes
final count = context.select<CartModel, int>((cart) => cart.items.length);
```

### Riverpod

Riverpod keeps state outside the widget tree in providers. It is compile-safe, needs no `BuildContext` to read state, and has first-class async support.

```dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:material_ui/material_ui.dart';

class Counter extends Notifier<int> {
  @override
  int build() => 0;                       // initial state

  void increment() => state++;
}

final counterProvider = NotifierProvider<Counter, int>(Counter.new);

final todosProvider = FutureProvider<List<Todo>>((ref) async {
  final api = ref.watch(todoApiProvider);  // providers can depend on providers
  return api.fetchTodos();
});

void main() => runApp(const ProviderScope(child: MyApp()));

class CounterButton extends ConsumerWidget {
  const CounterButton({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final count = ref.watch(counterProvider);
    return FilledButton(
      onPressed: () => ref.read(counterProvider.notifier).increment(),
      child: Text('Count: $count'),
    );
  }
}

class TodosView extends ConsumerWidget {
  const TodosView({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final todos = ref.watch(todosProvider);
    return switch (todos) {
      AsyncData(:final value) => TodoList(todos: value),
      AsyncError(:final error) => ErrorView(message: '$error'),
      _ => const Center(child: CircularProgressIndicator()),
    };
  }
}
```

### Bloc and Cubit

Bloc enforces a strict flow: the UI sends events, the bloc emits states. A `Cubit` is the simpler form, with methods instead of events.

```dart
import 'package:flutter_bloc/flutter_bloc.dart';

class CounterCubit extends Cubit<int> {
  CounterCubit() : super(0);

  void increment() => emit(state + 1);
}

// Provide
BlocProvider(create: (_) => CounterCubit(), child: const CounterView())

// Consume
BlocBuilder<CounterCubit, int>(
  builder: (context, count) => Text('$count'),
)

// Dispatch
context.read<CounterCubit>().increment();
```

A full bloc with sealed events and states:

```dart
sealed class AuthEvent {}

final class LoginRequested extends AuthEvent {
  LoginRequested(this.email, this.password);
  final String email;
  final String password;
}

final class LogoutRequested extends AuthEvent {}

sealed class AuthState {}

final class AuthInitial extends AuthState {}

final class AuthLoading extends AuthState {}

final class Authenticated extends AuthState {
  Authenticated(this.user);
  final User user;
}

final class AuthFailure extends AuthState {
  AuthFailure(this.message);
  final String message;
}

class AuthBloc extends Bloc<AuthEvent, AuthState> {
  AuthBloc(this._repository) : super(AuthInitial()) {
    on<LoginRequested>(_onLogin);
    on<LogoutRequested>((event, emit) => emit(AuthInitial()));
  }

  final AuthRepository _repository;

  Future<void> _onLogin(LoginRequested event, Emitter<AuthState> emit) async {
    emit(AuthLoading());
    try {
      final user = await _repository.login(event.email, event.password);
      emit(Authenticated(user));
    } on Exception catch (e) {
      emit(AuthFailure('$e'));
    }
  }
}
```

### Choosing an approach

| Approach | Strengths | Trade-offs | Good for |
|---|---|---|---|
| `setState` | Built in, zero ceremony | Does not scale beyond one widget | Local UI state |
| `ChangeNotifier` + `ListenableBuilder` | Built in, simple, what the official architecture guide uses | Manual wiring and disposal | Small to medium apps, MVVM |
| provider | Simple dependency injection and scoping | Runtime errors if a provider is missing | Small to medium apps |
| Riverpod | Compile-safe, testable, strong async and caching | More concepts to learn | Medium to large apps |
| Bloc | Predictable, traceable, strict separation | More boilerplate | Large teams, complex flows |

All of them work. Pick one, apply it consistently, and keep business logic out of widgets whichever you choose.

## F10. Async UI

### FutureBuilder

Create the future once, in `initState` or in a state holder. If you create it inside `build`, every rebuild starts the request again.

```dart
class UserScreen extends StatefulWidget {
  const UserScreen({super.key, required this.repository, required this.id});

  final UserRepository repository;
  final int id;

  @override
  State<UserScreen> createState() => _UserScreenState();
}

class _UserScreenState extends State<UserScreen> {
  late Future<User> _user;

  @override
  void initState() {
    super.initState();
    _user = widget.repository.fetchUser(widget.id);
  }

  void _retry() {
    setState(() {
      _user = widget.repository.fetchUser(widget.id);
    });
  }

  @override
  Widget build(BuildContext context) {
    return FutureBuilder<User>(
      future: _user,
      builder: (context, snapshot) {
        if (snapshot.connectionState != ConnectionState.done) {
          return const Center(child: CircularProgressIndicator());
        }
        if (snapshot.hasError) {
          return Center(
            child: Column(
              mainAxisSize: MainAxisSize.min,
              children: [
                Text('Something went wrong: ${snapshot.error}'),
                TextButton(onPressed: _retry, child: const Text('Retry')),
              ],
            ),
          );
        }
        final user = snapshot.requireData;
        return ListTile(title: Text(user.name), subtitle: Text(user.email));
      },
    );
  }
}
```

### StreamBuilder

```dart
class Clock extends StatefulWidget {
  const Clock({super.key});

  @override
  State<Clock> createState() => _ClockState();
}

class _ClockState extends State<Clock> {
  late final Stream<DateTime> _ticks = Stream.periodic(
    const Duration(seconds: 1),
    (_) => DateTime.now(),
  );

  @override
  Widget build(BuildContext context) {
    return StreamBuilder<DateTime>(
      stream: _ticks,
      initialData: DateTime.now(),
      builder: (context, snapshot) {
        final now = snapshot.requireData;
        return Text('${now.hour}:${now.minute.toString().padLeft(2, '0')}');
      },
    );
  }
}
```

`StreamBuilder` subscribes and unsubscribes for you. If you call `stream.listen` yourself, keep the `StreamSubscription` and cancel it in `dispose`.

### Model every state

Every async screen has at least four states: loading, data, empty and error. Represent them explicitly (a sealed class such as `LoadState` in [D9](#d9-inheritance-mixins-and-class-modifiers) works well) and render each one, so users are never left staring at a blank screen.

## F11. Networking and JSON

```bash
flutter pub add http
```

```dart
import 'dart:convert';

import 'package:http/http.dart' as http;

class Album {
  const Album({required this.id, required this.title});

  final int id;
  final String title;

  factory Album.fromJson(Map<String, dynamic> json) => switch (json) {
    {'id': int id, 'title': String title} => Album(id: id, title: title),
    _ => throw const FormatException('Invalid album JSON'),
  };

  Map<String, dynamic> toJson() => {'id': id, 'title': title};
}

class ApiException implements Exception {
  const ApiException(this.statusCode, this.body);

  final int statusCode;
  final String body;

  @override
  String toString() => 'ApiException($statusCode)';
}

class AlbumApi {
  AlbumApi({http.Client? client}) : _client = client ?? http.Client();

  final http.Client _client;                 // injectable, so tests can fake it
  static const _host = 'jsonplaceholder.typicode.com';

  Future<List<Album>> fetchAlbums() async {
    final response = await _client
        .get(Uri.https(_host, '/albums'))
        .timeout(const Duration(seconds: 10));
    if (response.statusCode != 200) {
      throw ApiException(response.statusCode, response.body);
    }
    final list = jsonDecode(response.body) as List<dynamic>;
    return [for (final item in list) Album.fromJson(item as Map<String, dynamic>)];
  }

  Future<Album> createAlbum(String title) async {
    final response = await _client.post(
      Uri.https(_host, '/albums'),
      headers: {'Content-Type': 'application/json; charset=UTF-8'},
      body: jsonEncode({'title': title}),
    );
    if (response.statusCode != 201) {
      throw ApiException(response.statusCode, response.body);
    }
    return Album.fromJson(jsonDecode(response.body) as Map<String, dynamic>);
  }

  void close() => _client.close();
}
```

Things to get right:

- **Permissions.** Android release builds need `<uses-permission android:name="android.permission.INTERNET" />` in `android/app/src/main/AndroidManifest.xml`. macOS needs the `com.apple.security.network.client` entitlement.
- **Errors.** Handle timeouts, `SocketException` (no connection), non-2xx status codes and malformed JSON. Map them to a small set of domain failures in the repository layer.
- **Large payloads.** Decode big JSON off the main isolate: `await Isolate.run(() => parseAlbums(body))`.
- **Web.** Browsers enforce CORS. The server must send the right headers; there is no client-side workaround.
- **Secrets.** Anything in the app binary can be extracted. Keep API secrets on a server you control.

### Generated JSON code

For more than a handful of models, generate the mapping with `json_serializable` (shown in [D19](#d19-advanced-dart)). In a Flutter project the command is the same: `dart run build_runner build --delete-conflicting-outputs`.

### Other networking tools

| Need | Package |
|---|---|
| Interceptors, cancellation, upload progress | `dio` |
| WebSockets | `web_socket_channel` |
| GraphQL | `graphql_flutter`, `ferry` |
| gRPC | `grpc` |
| Typed REST clients (generated) | `retrofit`, `chopper` |
| Image caching | `cached_network_image` |
| Connectivity status | `connectivity_plus` |

## F12. Local persistence

| Data | Tool |
|---|---|
| Small settings and flags | `shared_preferences` |
| Tokens and other secrets | `flutter_secure_storage` (Keychain / Keystore) |
| Files, exports, downloads | `dart:io` with `path_provider` |
| Structured, queryable data | SQLite via `sqflite` or `drift` |
| Object or key-value stores | `hive_ce`, `objectbox`, `isar` |
| Synced cloud data | Cloud Firestore, Supabase |

### Key-value settings

```dart
import 'package:shared_preferences/shared_preferences.dart';

class SettingsStore {
  final _prefs = SharedPreferencesAsync();

  Future<bool> isDarkMode() async => await _prefs.getBool('dark_mode') ?? false;

  Future<void> setDarkMode(bool value) => _prefs.setBool('dark_mode', value);
}
```

### Files

```dart
import 'dart:convert';
import 'dart:io';

import 'package:path/path.dart' as p;
import 'package:path_provider/path_provider.dart';

class DraftStorage {
  Future<File> get _file async {
    final dir = await getApplicationDocumentsDirectory();
    return File(p.join(dir.path, 'draft.json'));
  }

  Future<void> save(Map<String, dynamic> draft) async {
    final file = await _file;
    await file.writeAsString(jsonEncode(draft));
  }

  Future<Map<String, dynamic>?> load() async {
    final file = await _file;
    if (!await file.exists()) return null;
    return jsonDecode(await file.readAsString()) as Map<String, dynamic>;
  }
}
```

`dart:io` files are not available on the web; use a database package with web support, or browser storage, there.

### SQLite

```dart
import 'package:path/path.dart' as p;
import 'package:sqflite/sqflite.dart';

class Note {
  const Note({this.id, required this.title, required this.body});

  final int? id;
  final String title;
  final String body;

  Map<String, Object?> toMap() => {'id': id, 'title': title, 'body': body};

  factory Note.fromMap(Map<String, Object?> map) => Note(
    id: map['id'] as int?,
    title: map['title'] as String,
    body: map['body'] as String,
  );
}

class NotesDatabase {
  NotesDatabase._(this._db);

  final Database _db;

  static Future<NotesDatabase> open() async {
    final db = await openDatabase(
      p.join(await getDatabasesPath(), 'notes.db'),
      version: 2,
      onCreate: (db, version) => db.execute('''
        CREATE TABLE notes(
          id INTEGER PRIMARY KEY AUTOINCREMENT,
          title TEXT NOT NULL,
          body TEXT NOT NULL,
          pinned INTEGER NOT NULL DEFAULT 0
        )'''),
      onUpgrade: (db, oldVersion, newVersion) async {
        if (oldVersion < 2) {
          await db.execute('ALTER TABLE notes ADD COLUMN pinned INTEGER NOT NULL DEFAULT 0');
        }
      },
    );
    return NotesDatabase._(db);
  }

  Future<int> insert(Note note) => _db.insert('notes', note.toMap());

  Future<List<Note>> all() async {
    final rows = await _db.query('notes', orderBy: 'id DESC');
    return rows.map(Note.fromMap).toList();
  }

  Future<int> delete(int id) =>
      _db.delete('notes', where: 'id = ?', whereArgs: [id]);   // always bind arguments
}
```

`drift` builds on SQLite with compile-time checked queries, migrations and reactive streams, and is worth the setup for larger schemas.

## F13. Assets, images and fonts

```yaml
flutter:
  assets:
    - assets/images/            # every file directly in this folder
    - assets/data/countries.json
```

```dart
Image.asset('assets/images/logo.png');

final text = await rootBundle.loadString('assets/data/countries.json');   // package:flutter/services.dart
```

**Resolution variants.** Put higher-density versions in `2.0x/` and `3.0x/` subfolders with the same file name. Flutter picks the best one for the device:

```text
assets/images/logo.png
assets/images/2.0x/logo.png
assets/images/3.0x/logo.png
```

**Network images.** Limit decode size for large images shown small. It saves a lot of memory:

```dart
Image.network(url, cacheWidth: 400)     // decode at 400 px wide instead of full size
```

**Vector graphics.** Use `flutter_svg` for SVG files, or compile them ahead of time with `vector_graphics`.

**App icon and splash screen.** `flutter_launcher_icons` and `flutter_native_splash` generate the platform files from one source image.

Fonts are covered in [F6](#f6-theming-and-styling).

## F14. Animations

Choose the simplest tool that does the job:

| Situation | Tool |
|---|---|
| A property changes and should animate to its new value | Implicit: `AnimatedContainer`, `AnimatedOpacity`, `AnimatedAlign`, `AnimatedPadding`, `AnimatedScale`, `AnimatedSlide` |
| Swap one widget for another | `AnimatedSwitcher`, `AnimatedCrossFade` |
| Animate any value without a controller | `TweenAnimationBuilder` |
| Repeat, reverse, sequence or drive from a gesture | Explicit: `AnimationController` with transitions or `AnimatedBuilder` |
| A shared element between two screens | `Hero` |
| Designer-made vector animation | `lottie`, `rive` |

### Implicit animations

```dart
class ExpandableTile extends StatefulWidget {
  const ExpandableTile({super.key});

  @override
  State<ExpandableTile> createState() => _ExpandableTileState();
}

class _ExpandableTileState extends State<ExpandableTile> {
  bool _expanded = false;

  @override
  Widget build(BuildContext context) {
    return GestureDetector(
      onTap: () => setState(() => _expanded = !_expanded),
      child: AnimatedContainer(
        duration: const Duration(milliseconds: 300),
        curve: Curves.easeOutCubic,
        width: _expanded ? 240 : 120,
        height: _expanded ? 160 : 80,
        decoration: BoxDecoration(
          color: _expanded ? Colors.indigo : Colors.teal,
          borderRadius: BorderRadius.circular(_expanded ? 24 : 8),
        ),
      ),
    );
  }
}
```

```dart
AnimatedSwitcher(
  duration: const Duration(milliseconds: 200),
  child: Text('$count', key: ValueKey(count)),   // a new key triggers the transition
)

TweenAnimationBuilder<double>(
  tween: Tween(begin: 0, end: progress),
  duration: const Duration(milliseconds: 500),
  builder: (context, value, child) => LinearProgressIndicator(value: value),
)
```

### Explicit animations

```dart
class Pulse extends StatefulWidget {
  const Pulse({super.key, required this.child});

  final Widget child;

  @override
  State<Pulse> createState() => _PulseState();
}

class _PulseState extends State<Pulse> with SingleTickerProviderStateMixin {
  late final AnimationController _controller = AnimationController(
    vsync: this,                                   // ticks only while visible
    duration: const Duration(milliseconds: 900),
  )..repeat(reverse: true);

  late final Animation<double> _scale = Tween(begin: 0.92, end: 1.08).animate(
    CurvedAnimation(parent: _controller, curve: Curves.easeInOut),
  );

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return ScaleTransition(scale: _scale, child: widget.child);
  }
}
```

Ready-made transitions: `FadeTransition`, `ScaleTransition`, `SlideTransition`, `RotationTransition`, `SizeTransition`. For anything else, use `AnimatedBuilder`:

```dart
AnimatedBuilder(
  animation: _controller,
  child: const FlutterLogo(size: 80),              // built once, not on every tick
  builder: (context, child) => Transform.rotate(
    angle: _controller.value * 2 * math.pi,
    child: child,
  ),
)
```

Controlling a controller: `forward()`, `reverse()`, `repeat()`, `stop()`, `reset()`, `animateTo(0.5)`, and `addStatusListener` to react when it completes.

### Staggered animations

Drive several animations from one controller, each in its own `Interval`:

```dart
late final Animation<double> _fade = CurvedAnimation(
  parent: _controller,
  curve: const Interval(0.0, 0.5, curve: Curves.easeOut),
);

late final Animation<Offset> _slide = Tween(
  begin: const Offset(0, 0.2),
  end: Offset.zero,
).animate(
  CurvedAnimation(
    parent: _controller,
    curve: const Interval(0.3, 1.0, curve: Curves.easeOutCubic),
  ),
);

// build:
FadeTransition(
  opacity: _fade,
  child: SlideTransition(position: _slide, child: const WelcomeCard()),
)
```

### Hero and page transitions

```dart
// On the list screen and on the detail screen, with the same tag:
Hero(
  tag: 'avatar-${user.id}',
  child: CircleAvatar(backgroundImage: NetworkImage(user.avatarUrl)),
)
```

```dart
Route<T> fadeRoute<T>(Widget page) {
  return PageRouteBuilder<T>(
    transitionDuration: const Duration(milliseconds: 250),
    pageBuilder: (context, animation, secondaryAnimation) => page,
    transitionsBuilder: (context, animation, secondaryAnimation, child) {
      return FadeTransition(
        opacity: CurvedAnimation(parent: animation, curve: Curves.easeOut),
        child: child,
      );
    },
  );
}
```

### Physics-based motion

```dart
import 'package:flutter/physics.dart';

void _runSpring(double velocity) {
  const spring = SpringDescription(mass: 1, stiffness: 200, damping: 15);
  _controller.animateWith(SpringSimulation(spring, _controller.value, 1, velocity));
}
```

Respect the user's reduced-motion setting: check `MediaQuery.disableAnimationsOf(context)` and shorten or skip decorative animations when it is true.

## F15. Custom painting, render objects and shaders

### CustomPainter

```dart
import 'dart:math' as math;

import 'package:material_ui/material_ui.dart';

class RingPainter extends CustomPainter {
  const RingPainter({required this.progress, required this.color});

  final double progress;      // 0.0 to 1.0
  final Color color;

  @override
  void paint(Canvas canvas, Size size) {
    const stroke = 8.0;
    final center = size.center(Offset.zero);
    final radius = (size.shortestSide - stroke) / 2;

    final track = Paint()
      ..style = PaintingStyle.stroke
      ..strokeWidth = stroke
      ..color = color.withValues(alpha: 0.2);

    final arc = Paint()
      ..style = PaintingStyle.stroke
      ..strokeWidth = stroke
      ..strokeCap = StrokeCap.round
      ..color = color;

    canvas.drawCircle(center, radius, track);
    canvas.drawArc(
      Rect.fromCircle(center: center, radius: radius),
      -math.pi / 2,                    // start at 12 o'clock
      2 * math.pi * progress,          // sweep angle
      false,
      arc,
    );
  }

  @override
  bool shouldRepaint(RingPainter oldDelegate) =>
      oldDelegate.progress != progress || oldDelegate.color != color;
}

// Usage
CustomPaint(
  size: const Size.square(120),
  painter: RingPainter(progress: 0.7, color: Colors.indigo),
)
```

To animate a painter efficiently, pass the animation as `super(repaint: animation)` in the painter's constructor. The canvas repaints on each tick without rebuilding any widgets.

### Custom clipping

```dart
class WaveClipper extends CustomClipper<Path> {
  @override
  Path getClip(Size size) {
    return Path()
      ..lineTo(0, size.height - 40)
      ..quadraticBezierTo(size.width / 2, size.height, size.width, size.height - 40)
      ..lineTo(size.width, 0)
      ..close();
  }

  @override
  bool shouldReclip(WaveClipper oldClipper) => false;
}

// ClipPath(clipper: WaveClipper(), child: header)
```

### A custom RenderObject

When composition and `CustomPaint` are not enough, usually because you need custom layout rules, write a render object. A leaf example:

```dart
import 'package:flutter/rendering.dart';
import 'package:flutter/widgets.dart';

class Dot extends LeafRenderObjectWidget {
  const Dot({super.key, required this.color, this.diameter = 12});

  final Color color;
  final double diameter;

  @override
  RenderDot createRenderObject(BuildContext context) =>
      RenderDot(color: color, diameter: diameter);

  @override
  void updateRenderObject(BuildContext context, RenderDot renderObject) {
    renderObject
      ..color = color
      ..diameter = diameter;
  }
}

class RenderDot extends RenderBox {
  RenderDot({required Color color, required double diameter})
      : _color = color,
        _diameter = diameter;

  Color _color;
  Color get color => _color;
  set color(Color value) {
    if (value == _color) return;
    _color = value;
    markNeedsPaint();                  // appearance changed, size did not
  }

  double _diameter;
  double get diameter => _diameter;
  set diameter(double value) {
    if (value == _diameter) return;
    _diameter = value;
    markNeedsLayout();                 // size changed
  }

  @override
  Size computeDryLayout(BoxConstraints constraints) =>
      constraints.constrain(Size.square(_diameter));

  @override
  void performLayout() {
    size = computeDryLayout(constraints);
  }

  @override
  void paint(PaintingContext context, Offset offset) {
    context.canvas.drawCircle(
      offset + size.center(Offset.zero),
      size.shortestSide / 2,
      Paint()..color = _color,
    );
  }
}
```

For custom multi-child layout without a full render object, look at `CustomMultiChildLayout`, `Flow` and `SliverLayoutBuilder`.

### Fragment shaders

Declare the GLSL file in `pubspec.yaml`:

```yaml
flutter:
  shaders:
    - shaders/gradient.frag
```

```glsl
#version 460 core
#include <flutter/runtime_effect.glsl>

uniform vec2 uSize;
uniform float uTime;

out vec4 fragColor;

void main() {
  vec2 uv = FlutterFragCoord().xy / uSize;
  fragColor = vec4(uv.x, uv.y, 0.5 + 0.5 * sin(uTime), 1.0);
}
```

```dart
import 'dart:ui' as ui;

class ShaderPainter extends CustomPainter {
  ShaderPainter(this.shader, this.time);

  final ui.FragmentShader shader;
  final double time;

  @override
  void paint(Canvas canvas, Size size) {
    shader
      ..setFloat(0, size.width)      // uSize.x
      ..setFloat(1, size.height)     // uSize.y
      ..setFloat(2, time);           // uTime
    canvas.drawRect(Offset.zero & size, Paint()..shader = shader);
  }

  @override
  bool shouldRepaint(ShaderPainter oldDelegate) => oldDelegate.time != time;
}

// Load once:
// final program = await ui.FragmentProgram.fromAsset('shaders/gradient.frag');
// final shader = program.fragmentShader();
```

## F16. Slivers and advanced scrolling

A sliver is a piece of a scrollable area that lays itself out lazily based on the scroll position. `ListView` and `GridView` are convenience wrappers around a single sliver. When you need several scrolling sections that behave as one, such as a collapsing header above a grid above a list, combine slivers in a `CustomScrollView`.

```dart
CustomScrollView(
  slivers: [
    SliverAppBar(
      pinned: true,                    // the toolbar stays visible when collapsed
      expandedHeight: 200,
      flexibleSpace: FlexibleSpaceBar(
        title: const Text('Library'),
        background: Image.asset('assets/images/header.jpg', fit: BoxFit.cover),
      ),
    ),
    SliverPadding(
      padding: const EdgeInsets.all(16),
      sliver: SliverGrid.builder(
        gridDelegate: const SliverGridDelegateWithFixedCrossAxisCount(
          crossAxisCount: 2,
          mainAxisSpacing: 12,
          crossAxisSpacing: 12,
        ),
        itemCount: featured.length,
        itemBuilder: (context, index) => FeaturedCard(item: featured[index]),
      ),
    ),
    const SliverToBoxAdapter(           // any ordinary widget inside a sliver list
      child: Padding(
        padding: EdgeInsets.fromLTRB(16, 8, 16, 8),
        child: Text('All items'),
      ),
    ),
    SliverList.builder(
      itemCount: items.length,
      itemBuilder: (context, index) => ListTile(title: Text(items[index].title)),
    ),
  ],
)
```

| Sliver | Purpose |
|---|---|
| `SliverAppBar` | Collapsing, floating or pinned app bar |
| `SliverList`, `SliverGrid` | Lazy lists and grids |
| `SliverFixedExtentList`, `SliverPrototypeExtentList` | Lists whose items share one height (faster) |
| `SliverToBoxAdapter` | One box widget |
| `SliverPadding`, `SliverSafeArea`, `SliverOpacity` | Wrap another sliver |
| `SliverFillRemaining` | Fill the rest of the viewport (empty states, footers) |
| `SliverPersistentHeader`, `PinnedHeaderSliver`, `SliverResizingHeader` | Sticky and resizing headers |
| `SliverMainAxisGroup`, `SliverCrossAxisGroup` | Group slivers, for example sticky section headers |

### Infinite scrolling

```dart
class Feed extends StatefulWidget {
  const Feed({super.key, required this.repository});

  final PostRepository repository;

  @override
  State<Feed> createState() => _FeedState();
}

class _FeedState extends State<Feed> {
  static const _pageSize = 20;

  final _controller = ScrollController();
  final _posts = <Post>[];
  bool _loading = false;
  bool _hasMore = true;

  @override
  void initState() {
    super.initState();
    _controller.addListener(_onScroll);
    _loadMore();
  }

  void _onScroll() {
    if (_controller.position.extentAfter < 400) _loadMore();   // near the end
  }

  Future<void> _loadMore() async {
    if (_loading || !_hasMore) return;
    setState(() => _loading = true);
    try {
      final page = await widget.repository.fetchPosts(
        offset: _posts.length,
        limit: _pageSize,
      );
      if (!mounted) return;
      setState(() {
        _posts.addAll(page);
        _hasMore = page.length == _pageSize;
      });
    } finally {
      if (mounted) setState(() => _loading = false);
    }
  }

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return ListView.builder(
      controller: _controller,
      itemCount: _posts.length + (_hasMore ? 1 : 0),
      itemBuilder: (context, index) {
        if (index >= _posts.length) {
          return const Padding(
            padding: EdgeInsets.all(16),
            child: Center(child: CircularProgressIndicator()),
          );
        }
        return PostTile(post: _posts[index]);
      },
    );
  }
}
```

### More scrolling tools

- `NestedScrollView`: a collapsing header above a `TabBarView` whose tabs each scroll.
- `NotificationListener<ScrollNotification>`: observe scrolling without a controller.
- `Scrollbar`, and `ScrollConfiguration` for app-wide scroll behavior.
- `two_dimensional_scrollables` (`TableView`, `TreeView`): large tables and trees that scroll on both axes.
- `keyboardDismissBehavior: ScrollViewKeyboardDismissBehavior.onDrag`: hide the keyboard when the user scrolls.
- `shrinkWrap: true` makes a list measure all of its children. It defeats laziness, so use slivers instead for nested lists.

## F17. Responsive and adaptive design

**Responsive** means the layout fits the available space. **Adaptive** means the app suits the device: input method, platform conventions, navigation patterns.

### Building from the available space

```dart
class ResponsiveGrid extends StatelessWidget {
  const ResponsiveGrid({super.key, required this.children});

  final List<Widget> children;

  @override
  Widget build(BuildContext context) {
    return LayoutBuilder(
      builder: (context, constraints) {
        final columns = switch (constraints.maxWidth) {
          < 600 => 1,
          < 1000 => 2,
          _ => 4,
        };
        return GridView.count(crossAxisCount: columns, children: children);
      },
    );
  }
}
```

- `LayoutBuilder` gives the space **this widget** has, which is what you want for reusable components.
- `MediaQuery.sizeOf(context)` gives the **window** size, which suits top-level decisions such as which navigation to show. Prefer the specific accessors (`sizeOf`, `paddingOf`, `orientationOf`, `textScalerOf`) over `MediaQuery.of`, because they rebuild only when that one property changes.

Material's width breakpoints are a sensible default: compact below 600, medium from 600 to 839, expanded from 840.

### Adaptive navigation

```dart
class AdaptiveScaffold extends StatelessWidget {
  const AdaptiveScaffold({
    super.key,
    required this.selectedIndex,
    required this.onSelect,
    required this.body,
  });

  final int selectedIndex;
  final ValueChanged<int> onSelect;
  final Widget body;

  static const _destinations = [
    (icon: Icons.home_outlined, label: 'Home'),
    (icon: Icons.search, label: 'Search'),
    (icon: Icons.person_outline, label: 'Profile'),
  ];

  @override
  Widget build(BuildContext context) {
    final wide = MediaQuery.sizeOf(context).width >= 600;

    if (wide) {
      return Scaffold(
        body: Row(
          children: [
            NavigationRail(
              selectedIndex: selectedIndex,
              onDestinationSelected: onSelect,
              labelType: NavigationRailLabelType.all,
              destinations: [
                for (final d in _destinations)
                  NavigationRailDestination(icon: Icon(d.icon), label: Text(d.label)),
              ],
            ),
            const VerticalDivider(width: 1),
            Expanded(child: body),
          ],
        ),
      );
    }

    return Scaffold(
      body: body,
      bottomNavigationBar: NavigationBar(
        selectedIndex: selectedIndex,
        onDestinationSelected: onSelect,
        destinations: [
          for (final d in _destinations)
            NavigationDestination(icon: Icon(d.icon), label: d.label),
        ],
      ),
    );
  }
}
```

### Adaptive checklist

- Wrap content in `SafeArea` so it clears notches, the status bar and the home indicator.
- Do not lock orientation unless the app requires it. Large-screen and foldable devices expect both.
- Cap line length on wide screens: `Center(child: ConstrainedBox(constraints: const BoxConstraints(maxWidth: 720), child: content))`.
- Support text scaling. Avoid fixed heights around text and test with large font sizes.
- Support mouse and keyboard: hover states, focus traversal, shortcuts, scroll wheels, right-click menus.
- Check the platform with `Theme.of(context).platform` or `defaultTargetPlatform` (both are web-safe). `Platform.isAndroid` from `dart:io` throws on the web; guard it with `kIsWeb`.
- Use `.adaptive` constructors (`Switch.adaptive`, `CircularProgressIndicator.adaptive`) where a native look matters.

## F18. App architecture

Small apps can keep logic in widgets. As an app grows, separate it into layers with one-way dependencies. The Flutter team's architecture guide recommends MVVM with a repository-based data layer.

```text
UI layer            View  ⇄  ViewModel
                               │
(optional domain)           Use cases
                               │
Data layer                Repositories     ← single source of truth
                               │
                           Services        ← HTTP, database, platform APIs
```

| Component | Responsibility | Knows about |
|---|---|---|
| **View** | Widgets. Renders state and forwards user events. No business logic. | Its view model |
| **ViewModel** | Holds UI state, exposes commands, turns repository data into what the view shows. | Repositories |
| **Repository** | Source of truth for one kind of data. Caching, retries, mapping raw data to domain models. | Services |
| **Service** | A thin wrapper around one external system. Stateless. | Nothing above it |

Principles:

- **Unidirectional data flow.** State flows down to the view; events flow up to the view model.
- **Single source of truth.** Exactly one class owns and mutates each piece of data.
- **Immutable models.** Replace state objects instead of mutating them.
- **Dependency injection.** Pass dependencies through constructors so tests can substitute fakes.

### A feature, end to end

```dart
// data/services/todo_api.dart
class TodoApi {
  TodoApi(this._client);
  final http.Client _client;

  Future<List<Todo>> getTodos() async {
    final response = await _client.get(Uri.https('example.com', '/todos'));
    if (response.statusCode != 200) throw ApiException(response.statusCode, response.body);
    final list = jsonDecode(response.body) as List<dynamic>;
    return [for (final item in list) Todo.fromJson(item as Map<String, dynamic>)];
  }
}

// data/repositories/todo_repository.dart
class TodoRepository {
  TodoRepository({required TodoApi api, required TodoCache cache})
      : _api = api,
        _cache = cache;

  final TodoApi _api;
  final TodoCache _cache;

  Future<Result<List<Todo>>> fetchTodos() async {
    try {
      final todos = await _api.getTodos();
      await _cache.save(todos);
      return Ok(todos);
    } on Exception catch (error) {
      final cached = await _cache.read();           // fall back to offline data
      return cached.isNotEmpty ? Ok(cached) : Err(error);
    }
  }
}

// ui/todos/todos_view_model.dart
class TodosViewModel extends ChangeNotifier {
  TodosViewModel({required TodoRepository repository}) : _repository = repository;

  final TodoRepository _repository;

  List<Todo> _todos = const [];
  List<Todo> get todos => _todos;

  bool _loading = false;
  bool get loading => _loading;

  String? _error;
  String? get error => _error;

  Future<void> load() async {
    _loading = true;
    _error = null;
    notifyListeners();

    switch (await _repository.fetchTodos()) {
      case Ok(:final value):
        _todos = value;
      case Err(:final error):
        _error = 'Could not load todos: $error';
    }

    _loading = false;
    notifyListeners();
  }
}

// ui/todos/todos_screen.dart
class TodosScreen extends StatefulWidget {
  const TodosScreen({super.key, required this.viewModel});

  final TodosViewModel viewModel;

  @override
  State<TodosScreen> createState() => _TodosScreenState();
}

class _TodosScreenState extends State<TodosScreen> {
  @override
  void initState() {
    super.initState();
    widget.viewModel.load();
  }

  @override
  Widget build(BuildContext context) {
    final vm = widget.viewModel;
    return Scaffold(
      appBar: AppBar(title: const Text('Todos')),
      body: ListenableBuilder(
        listenable: vm,
        builder: (context, _) {
          if (vm.loading) return const Center(child: CircularProgressIndicator());
          if (vm.error case final message?) {
            return Center(
              child: Column(
                mainAxisSize: MainAxisSize.min,
                children: [
                  Text(message),
                  TextButton(onPressed: vm.load, child: const Text('Retry')),
                ],
              ),
            );
          }
          if (vm.todos.isEmpty) return const Center(child: Text('Nothing to do'));
          return ListView.builder(
            itemCount: vm.todos.length,
            itemBuilder: (context, index) => ListTile(title: Text(vm.todos[index].title)),
          );
        },
      ),
    );
  }
}
```

`Result`, `Ok` and `Err` are the sealed types from [D11](#d11-generics).

### Folder structure

```text
lib/
├── main.dart                 # composition root: build dependencies, runApp
├── app.dart                  # MaterialApp, theme, router
├── core/                     # result.dart, theme/, routing/, utilities
├── data/
│   ├── models/               # API and database models
│   ├── services/             # todo_api.dart, todo_cache.dart
│   └── repositories/         # todo_repository.dart
├── domain/                   # entities and (optional) use cases
└── ui/
    ├── core/                 # shared widgets
    └── todos/
        ├── todos_view_model.dart
        ├── todos_screen.dart
        └── widgets/
```

Large apps often group by feature first (`features/todos/{data,domain,ui}`) so each feature can be moved into its own package later.

### Dependency injection

Constructor injection is enough for many apps. Create dependencies in `main()` and pass them down, or expose them with `provider`:

```dart
void main() {
  final client = http.Client();
  runApp(
    MultiProvider(
      providers: [
        Provider(create: (_) => TodoApi(client)),
        Provider(create: (_) => TodoCache()),
        Provider(
          create: (context) => TodoRepository(
            api: context.read<TodoApi>(),
            cache: context.read<TodoCache>(),
          ),
        ),
      ],
      child: const MyApp(),
    ),
  );
}
```

Alternatives are Riverpod providers and the `get_it` service locator.

## F19. Platform integration

Before writing native code, search [pub.dev](https://pub.dev) for a plugin. Camera, location, sensors, biometrics, in-app purchases, notifications, file pickers, sharing and most other device features already have maintained plugins.

| Option | What it is | When to use it |
|---|---|---|
| **Plugin from pub.dev** | A package with Dart and native code | Always check first |
| **Direct native interop** (FFIgen, JNIgen) | Generated Dart bindings that call C, Objective-C, Java or Kotlin APIs directly. Calls can be synchronous. | New integrations with native APIs. Stable since Flutter 3.50. |
| **Pigeon** | Generates type-safe messaging code for Dart, Kotlin, Swift and C++ from a Dart interface | Structured APIs between Dart and code you write natively |
| **Platform channels** | Hand-written asynchronous message passing | Small one-off calls, or older codebases |
| **Platform views** | Embeds a native view (`AndroidView`, `UiKitView`) in the widget tree | Maps, web views, ad SDKs |
| **Add-to-app** | Embeds Flutter screens in an existing native app | Gradual adoption |

### Method channels

Dart side:

```dart
import 'package:flutter/services.dart';

class BatteryService {
  static const _channel = MethodChannel('com.example.app/battery');

  Future<int?> batteryLevel() async {
    try {
      return await _channel.invokeMethod<int>('getBatteryLevel');
    } on PlatformException catch (e) {
      debugPrint('Battery level unavailable: ${e.message}');
      return null;
    } on MissingPluginException {
      return null;                  // not implemented on this platform
    }
  }
}
```

`debugPrint` comes from `package:flutter/foundation.dart`.

Android side (`android/app/src/main/kotlin/.../MainActivity.kt`):

```kotlin
import android.content.Context
import android.os.BatteryManager
import io.flutter.embedding.android.FlutterActivity
import io.flutter.embedding.engine.FlutterEngine
import io.flutter.plugin.common.MethodChannel

class MainActivity : FlutterActivity() {
    private val channelName = "com.example.app/battery"

    override fun configureFlutterEngine(flutterEngine: FlutterEngine) {
        super.configureFlutterEngine(flutterEngine)
        MethodChannel(flutterEngine.dartExecutor.binaryMessenger, channelName)
            .setMethodCallHandler { call, result ->
                when (call.method) {
                    "getBatteryLevel" -> {
                        val manager = getSystemService(Context.BATTERY_SERVICE) as BatteryManager
                        result.success(manager.getIntProperty(BatteryManager.BATTERY_PROPERTY_CAPACITY))
                    }
                    else -> result.notImplemented()
                }
            }
    }
}
```

iOS side (`ios/Runner/AppDelegate.swift`, current project template):

```swift
import Flutter
import UIKit

@main
@objc class AppDelegate: FlutterAppDelegate, FlutterImplicitEngineDelegate {
  func didInitializeImplicitFlutterEngine(_ engineBridge: FlutterImplicitEngineBridge) {
    GeneratedPluginRegistrant.register(with: engineBridge.pluginRegistry)

    let channel = FlutterMethodChannel(
      name: "com.example.app/battery",
      binaryMessenger: engineBridge.applicationRegistrar.messenger())

    channel.setMethodCallHandler { call, result in
      guard call.method == "getBatteryLevel" else {
        result(FlutterMethodNotImplemented)
        return
      }
      UIDevice.current.isBatteryMonitoringEnabled = true
      result(Int(UIDevice.current.batteryLevel * 100))
    }
  }
}
```

In projects created before the UIScene migration, the channel is registered inside `application(_:didFinishLaunchingWithOptions:)` using the root `FlutterViewController`'s `binaryMessenger` instead. Keep whichever structure your `AppDelegate.swift` already has.

For continuous data from native to Dart, use an `EventChannel`:

```dart
const _events = EventChannel('com.example.app/charging');

Stream<bool> chargingChanges() =>
    _events.receiveBroadcastStream().map((event) => event as bool);
```

### Pigeon

Describe the API once in Dart and generate both sides:

```dart
// pigeons/battery.dart
import 'package:pigeon/pigeon.dart';

@ConfigurePigeon(
  PigeonOptions(
    dartOut: 'lib/src/battery.g.dart',
    kotlinOut: 'android/app/src/main/kotlin/com/example/app/Battery.g.kt',
    swiftOut: 'ios/Runner/Battery.g.swift',
  ),
)
class BatteryInfo {
  BatteryInfo({required this.level, required this.charging});
  int level;
  bool charging;
}

@HostApi()
abstract class BatteryApi {
  BatteryInfo getBatteryInfo();
}
```

```bash
dart run pigeon --input pigeons/battery.dart
```

You implement the generated `BatteryApi` interface in Kotlin and Swift, and call the generated `BatteryApi` class from Dart. No string method names, no manual casting.

### Permissions

Declare what you use, or the OS will deny it (and iOS will crash the app without a usage description):

- **Android**: `<uses-permission>` entries in `AndroidManifest.xml`.
- **iOS**: usage strings in `Info.plist`, for example `NSCameraUsageDescription`.
- **macOS**: entitlements in `DebugProfile.entitlements` and `Release.entitlements`.

Request at runtime with the plugin you are using, or `permission_handler`. Ask at the moment the feature is used, and handle denial gracefully.

## F20. Testing

| Type | Tests | Speed | Runs on | Tool |
|---|---|---|---|---|
| **Unit** | A function or class | Milliseconds | Dart VM | `test` / `flutter_test` |
| **Widget** | One widget or screen, with interaction | Fast | Dart VM, simulated UI | `flutter_test` |
| **Golden** | Pixels against a reference image | Fast | Dart VM | `flutter_test` |
| **Integration** | The whole app | Slow | Real device, emulator or browser | `integration_test` |

Aim for many unit and widget tests and a small number of integration tests for critical flows.

### Unit tests with a mock

```bash
flutter pub add dev:mocktail
```

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:mocktail/mocktail.dart';

class MockTodoRepository extends Mock implements TodoRepository {}

void main() {
  late MockTodoRepository repository;
  late TodosViewModel viewModel;

  setUp(() {
    repository = MockTodoRepository();
    viewModel = TodosViewModel(repository: repository);
  });

  test('load exposes todos on success', () async {
    when(() => repository.fetchTodos()).thenAnswer(
      (_) async => const Ok<List<Todo>>([Todo(id: 1, title: 'Write tests')]),
    );

    await viewModel.load();

    expect(viewModel.todos, hasLength(1));
    expect(viewModel.error, isNull);
    expect(viewModel.loading, isFalse);
    verify(() => repository.fetchTodos()).called(1);
  });

  test('load exposes an error on failure', () async {
    when(() => repository.fetchTodos()).thenAnswer(
      (_) async => Err<List<Todo>>(Exception('offline')),
    );

    await viewModel.load();

    expect(viewModel.todos, isEmpty);
    expect(viewModel.error, contains('offline'));
  });
}
```

Fake HTTP without a mocking library:

```dart
import 'package:http/http.dart' as http;
import 'package:http/testing.dart';

test('fetchAlbums parses the response', () async {
  final client = MockClient(
    (request) async => http.Response('[{"id": 1, "title": "First"}]', 200),
  );
  final api = AlbumApi(client: client);

  final albums = await api.fetchAlbums();

  expect(albums.single.title, 'First');
});
```

### Widget tests

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:material_ui/material_ui.dart';

void main() {
  Widget wrap(Widget child) => MaterialApp(home: Scaffold(body: child));

  testWidgets('shows validation errors for empty input', (tester) async {
    await tester.pumpWidget(wrap(LoginForm(onSubmit: (_, _) async {})));

    await tester.tap(find.text('Sign in'));
    await tester.pump();                             // rebuild after the tap

    expect(find.text('Enter a valid email'), findsOneWidget);
    expect(find.text('Use at least 8 characters'), findsOneWidget);
  });

  testWidgets('submits valid credentials', (tester) async {
    String? submittedEmail;
    await tester.pumpWidget(
      wrap(
        LoginForm(
          onSubmit: (email, _) async {
            submittedEmail = email;
          },
        ),
      ),
    );

    await tester.enterText(find.byType(TextFormField).first, 'ada@example.com');
    await tester.enterText(find.byType(TextFormField).last, 'correct horse');
    await tester.tap(find.text('Sign in'));
    await tester.pumpAndSettle();                    // wait for animations and futures

    expect(submittedEmail, 'ada@example.com');
  });
}
```

| API | Purpose |
|---|---|
| `tester.pumpWidget(widget)` | Build the widget under test |
| `tester.pump([duration])` | Advance one frame, optionally by a duration |
| `tester.pumpAndSettle()` | Pump until nothing is animating. Never finishes with an infinite animation. |
| `tester.tap`, `enterText`, `drag`, `longPress`, `scrollUntilVisible` | Interact |
| `find.text`, `find.byType`, `find.byKey`, `find.byIcon`, `find.descendant` | Locate widgets |
| `findsOneWidget`, `findsNothing`, `findsNWidgets(n)`, `findsAtLeast(n)` | Matchers |

### Golden tests

```dart
testWidgets('ProfileCard matches golden', (tester) async {
  await tester.pumpWidget(
    const MaterialApp(
      home: Scaffold(body: ProfileCard(name: 'Ada Lovelace', role: 'Engineer')),
    ),
  );

  await expectLater(
    find.byType(ProfileCard),
    matchesGoldenFile('goldens/profile_card.png'),
  );
});
```

```bash
flutter test --update-goldens     # create or refresh reference images
```

Goldens differ slightly across operating systems because of font rendering, so generate and compare them on one platform (usually CI).

### Integration tests

```yaml
dev_dependencies:
  integration_test:
    sdk: flutter
```

```dart
// integration_test/login_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:integration_test/integration_test.dart';
import 'package:material_ui/material_ui.dart';
import 'package:my_app/main.dart' as app;

void main() {
  IntegrationTestWidgetsFlutterBinding.ensureInitialized();

  testWidgets('user can sign in and see the home screen', (tester) async {
    app.main();
    await tester.pumpAndSettle();

    await tester.enterText(find.byKey(const Key('email')), 'ada@example.com');
    await tester.enterText(find.byKey(const Key('password')), 'correct horse');
    await tester.tap(find.text('Sign in'));
    await tester.pumpAndSettle();

    expect(find.text('Welcome back'), findsOneWidget);
  });
}
```

```bash
flutter test                              # unit, widget and golden tests
flutter test --coverage                   # writes coverage/lcov.info
flutter test integration_test             # on a connected device or emulator
```

## F21. Performance

Measure first, in **profile mode on a real device**: `flutter run --profile`, then open DevTools. Debug mode is many times slower and tells you nothing about release performance.

### Build less

```dart
// 1. const widgets are never rebuilt
const Padding(padding: EdgeInsets.all(16), child: Text('Static title'));

// 2. Push state down: only the widget that owns the state rebuilds
class LikeButton extends StatefulWidget {
  const LikeButton({super.key});

  @override
  State<LikeButton> createState() => _LikeButtonState();
}

class _LikeButtonState extends State<LikeButton> {
  bool _liked = false;

  @override
  Widget build(BuildContext context) {
    return IconButton(
      icon: Icon(_liked ? Icons.favorite : Icons.favorite_border),
      onPressed: () => setState(() => _liked = !_liked),   // rebuilds the icon only
    );
  }
}

// 3. Pass unchanging subtrees through the `child` parameter of builders
ValueListenableBuilder<double>(
  valueListenable: progress,
  child: const ExpensiveBackground(),             // built once
  builder: (context, value, child) => Stack(
    children: [child!, ProgressBar(value: value)],
  ),
)
```

- Extract widgets into classes rather than helper methods that return widgets. A class gets its own element, can be `const`, and rebuilds independently.
- Watch narrowly: `context.select` (provider), `ref.watch(provider.select(...))` (Riverpod), `BlocSelector` (Bloc).
- Do no work in `build`: no sorting, parsing or I/O. Compute when the data changes and store the result.

### Lay out and paint less

```dart
ListView.builder(
  itemCount: rows.length,
  itemExtent: 72,                                 // fixed height: skips measuring every child
  itemBuilder: (context, index) => RowTile(row: rows[index]),
)

RepaintBoundary(                                  // isolate a frequently repainting area
  child: CustomPaint(painter: ChartPainter(data)),
)
```

- Always use `.builder` constructors for long or unbounded lists.
- Avoid `shrinkWrap: true` and `IntrinsicHeight`/`IntrinsicWidth` on large content. Both force extra layout passes.
- Animate opacity with `FadeTransition` or `AnimatedOpacity`, not by rebuilding an `Opacity` widget.
- Clipping and `saveLayer` are costly. Prefer `borderRadius` on a decoration over `ClipRRect` where the result is the same.
- Size images for their display: `cacheWidth` / `cacheHeight`, or resize on the server.

### Keep the UI thread free

```dart
import 'dart:convert';
import 'dart:isolate';

List<Album> _parseAlbums(String body) {
  final list = jsonDecode(body) as List<dynamic>;
  return [for (final item in list) Album.fromJson(item as Map<String, dynamic>)];
}

Future<List<Album>> parseInBackground(String body) =>
    Isolate.run(() => _parseAlbums(body));
```

### DevTools

| Tool | Use it to |
|---|---|
| **Flutter inspector** | Explore the widget tree, debug layout, see why a widget rebuilt |
| **Performance** | Find janky frames; see whether build, layout, paint or raster took the time |
| **CPU profiler** | Find the slow Dart functions |
| **Memory** | Track allocations, take heap snapshots, find leaks |
| **Network** | Inspect HTTP requests |
| **App size** | See what makes the binary big |
| **Deep links** | Validate link configuration |

`MaterialApp(showPerformanceOverlay: true)` draws frame timing graphs on the device.

### Startup time and app size

```bash
flutter build apk --analyze-size --target-platform android-arm64
flutter build appbundle        # Play delivers only the ABI and resources each device needs
flutter build apk --split-per-abi
```

- Remove unused packages and assets; compress images (WebP).
- Initialize only what the first screen needs before `runApp`; start the rest afterwards.
- On the web, split rarely used features with `deferred as` imports.
- Icon fonts are tree-shaken automatically in release builds.

### Memory

Dispose everything you create: `AnimationController`, `TextEditingController`, `ScrollController`, `FocusNode`, `StreamSubscription`, `Timer`, and listeners you add to a `ChangeNotifier`. Undisposed objects are the most common leak in Flutter apps.

## F22. Internationalization and accessibility

### Localization with gen-l10n

```yaml
# pubspec.yaml
dependencies:
  flutter_localizations:
    sdk: flutter
  intl: any

flutter:
  generate: true
```

```yaml
# l10n.yaml
arb-dir: lib/l10n
template-arb-file: app_en.arb
output-localization-file: app_localizations.dart
```

```json
{
  "@@locale": "en",
  "appTitle": "Inventory",
  "helloUser": "Hello, {name}!",
  "@helloUser": {
    "placeholders": {"name": {"type": "String"}}
  },
  "itemCount": "{count, plural, =0{No items} =1{1 item} other{{count} items}}",
  "@itemCount": {
    "placeholders": {"count": {"type": "int"}}
  }
}
```

Add one file per language (`app_it.arb`, `app_es.arb`, and so on) with the same keys, then run `flutter gen-l10n` (it also runs automatically on build).

```dart
import 'package:material_ui/material_ui.dart';

import 'l10n/app_localizations.dart';

MaterialApp(
  localizationsDelegates: const [
    AppLocalizations.delegate,
    ...GlobalMaterialLocalizations.delegates,   // Material, Cupertino and Widgets strings
  ],
  supportedLocales: AppLocalizations.supportedLocales,
  home: const HomeScreen(),
)

// In a widget:
final l10n = AppLocalizations.of(context)!;
Text(l10n.helloUser('Ada'));
Text(l10n.itemCount(3));
```

In Flutter 3.50 the generated file still references the deprecated delegates from `flutter_localizations`. Until the generator is updated, add `header: '// ignore_for_file: deprecated_member_use'` to `l10n.yaml` to silence the warnings.

Also consider:

- **Formatting.** Use `intl` for dates, numbers and currency: `DateFormat.yMMMd(locale).format(date)`, `NumberFormat.currency(locale: locale, symbol: '€')`.
- **Right-to-left.** Use directional APIs (`EdgeInsetsDirectional`, `AlignmentDirectional`, `start`/`end` instead of `left`/`right`) so layouts mirror correctly.
- **Text length.** German and Finnish strings can be far longer than English. Let text wrap.

### Accessibility

Flutter builds a semantics tree that screen readers (TalkBack, VoiceOver) read. Standard widgets populate it for you. Your job is to fill the gaps.

```dart
// Describe meaningful images and icons
Image.asset('assets/images/chart.png', semanticLabel: 'Sales rose 12% in March')
IconButton(icon: const Icon(Icons.delete), tooltip: 'Delete', onPressed: onDelete)

// Give custom controls a role and a label
Semantics(
  button: true,
  label: 'Play episode 12',
  onTap: play,
  child: GestureDetector(onTap: play, child: const PlayArtwork()),
)

// Read a group as one unit
MergeSemantics(
  child: Row(children: [const Icon(Icons.star), Text('$rating out of 5')]),
)

// Hide decoration from screen readers
const ExcludeSemantics(child: DecorativeDivider())
```

Checklist:

- Tap targets of at least 48 by 48 logical pixels.
- Text contrast of at least 4.5:1 (3:1 for large text).
- Layouts that survive 200% text scaling.
- Every action reachable by keyboard, with a visible focus indicator.
- Information never conveyed by color alone.
- Reduced motion respected ([F14](#f14-animations)).

Automate the basics in widget tests:

```dart
testWidgets('home screen meets accessibility guidelines', (tester) async {
  final handle = tester.ensureSemantics();
  await tester.pumpWidget(const MyApp());

  await expectLater(tester, meetsGuideline(androidTapTargetGuideline));
  await expectLater(tester, meetsGuideline(labeledTapTargetGuideline));
  await expectLater(tester, meetsGuideline(textContrastGuideline));

  handle.dispose();
});
```

## F23. Errors, logging and app lifecycle

### Catching everything

```dart
import 'dart:ui';

import 'package:flutter/foundation.dart';
import 'package:material_ui/material_ui.dart';

void main() {
  WidgetsFlutterBinding.ensureInitialized();

  // Errors thrown during build, layout and paint
  FlutterError.onError = (details) {
    FlutterError.presentError(details);            // keep the console output
    reportError(details.exception, details.stack);
  };

  // Uncaught asynchronous errors
  PlatformDispatcher.instance.onError = (error, stack) {
    reportError(error, stack);
    return true;                                   // handled
  };

  // What users see in release builds instead of a grey box
  if (kReleaseMode) {
    ErrorWidget.builder = (details) => const Center(
      child: Text('Something went wrong'),
    );
  }

  runApp(const MyApp());
}

void reportError(Object error, StackTrace? stack) {
  // Send to Crashlytics, Sentry or your own backend
}
```

### Logging

```dart
import 'dart:developer' as developer;

developer.log('Loaded 20 todos', name: 'todos.repository');
developer.log('Sync failed', name: 'sync', error: error, stackTrace: stack, level: 1000);
```

Use `debugPrint` for quick output, since `print` can drop lines on Android and is flagged by the `avoid_print` lint. For leveled, structured logs use `package:logging`. Never log tokens or personal data.

### App lifecycle

```dart
class _SessionState extends State<Session> {
  late final AppLifecycleListener _lifecycle;

  @override
  void initState() {
    super.initState();
    _lifecycle = AppLifecycleListener(
      onResume: _refreshSession,          // back in the foreground
      onPause: _saveDraft,                // going to the background
      onExitRequested: () async {
        await _saveDraft();
        return AppExitResponse.exit;      // desktop: allow the window to close
      },
    );
  }

  @override
  void dispose() {
    _lifecycle.dispose();
    super.dispose();
  }

  // ...
}
```

`AppExitResponse` comes from `dart:ui`. States move between `resumed`, `inactive`, `hidden`, `paused` and `detached`. The OS may kill a paused app at any time, so save important state when you are paused, not when you are destroyed.

### Background work and notifications

Dart code does not run freely in the background on mobile. Use the platform's scheduling through plugins: `workmanager` for deferred background tasks, `firebase_messaging` for push notifications, `flutter_local_notifications` for local ones. Each needs platform setup (capabilities on iOS, permissions and channels on Android), so follow the plugin's instructions closely.

## F24. Web and desktop

### Web

```bash
flutter run -d chrome                 # develop, with hot reload
flutter build web                     # JavaScript build with the CanvasKit renderer
flutter build web --wasm              # WebAssembly build that falls back to JavaScript
                                      # in browsers that cannot run it
```

- **Renderers.** CanvasKit is used for JavaScript builds and Skwasm for WebAssembly builds. The old HTML renderer has been removed.
- **URLs.** Use path URLs instead of `#` fragments by calling `usePathUrlStrategy()` (from `package:flutter_web_plugins/url_strategy.dart`) before `runApp`, and configure the server to serve `index.html` for unknown paths.
- **Interop.** Use `dart:js_interop` and `package:web`. The legacy `dart:html`, `dart:js` and `package:js` libraries do not compile to WebAssembly.
- **Not available.** `dart:io` and isolates. Use conditional imports for platform-specific code ([D16](#d16-libraries-packages-and-pub)).
- **Best fit.** Flutter web suits app-like experiences: dashboards, tools, authenticated products. It renders to a canvas, so it is a poor choice for content sites that depend on search indexing and instant first paint.

### Desktop

```bash
flutter build windows
flutter build macos
flutter build linux
```

Keyboard shortcuts with `Shortcuts` and `Actions`:

```dart
import 'package:flutter/services.dart';
import 'package:material_ui/material_ui.dart';

class SaveIntent extends Intent {
  const SaveIntent();
}

class EditorShortcuts extends StatelessWidget {
  const EditorShortcuts({super.key, required this.onSave, required this.child});

  final VoidCallback onSave;
  final Widget child;

  @override
  Widget build(BuildContext context) {
    return Shortcuts(
      shortcuts: <ShortcutActivator, Intent>{
        const SingleActivator(LogicalKeyboardKey.keyS, control: true): const SaveIntent(),
        const SingleActivator(LogicalKeyboardKey.keyS, meta: true): const SaveIntent(),
      },
      child: Actions(
        actions: <Type, Action<Intent>>{
          SaveIntent: CallbackAction<SaveIntent>(
            onInvoke: (intent) {
              onSave();
              return null;
            },
          ),
        },
        child: Focus(autofocus: true, child: child),
      ),
    );
  }
}
```

Hover feedback:

```dart
MouseRegion(
  cursor: SystemMouseCursors.click,
  onEnter: (_) => setState(() => _hovered = true),
  onExit: (_) => setState(() => _hovered = false),
  child: AnimatedScale(
    scale: _hovered ? 1.03 : 1.0,
    duration: const Duration(milliseconds: 120),
    child: card,
  ),
)
```

Desktop expectations:

- Resizable windows, so responsive layout is required ([F17](#f17-responsive-and-adaptive-design)).
- Native menus with `PlatformMenuBar` (macOS) and `MenuBar`.
- Right-click context menus, tooltips, visible focus and full keyboard navigation.
- File access through `file_selector`; window control (size, title, position) through `window_manager`.
- macOS apps are sandboxed: enable network, file and device entitlements explicitly.
- Multi-window support is experimental.
- Distribution: MSIX or an installer on Windows, a signed and notarized `.app` / DMG on macOS, Snap, Flatpak or AppImage on Linux.

## F25. Configuration, flavors and release

### Compile-time configuration

```bash
flutter run --dart-define=API_URL=https://staging.example.com
flutter build apk --dart-define-from-file=config/prod.json
```

```dart
abstract final class Env {
  static const apiUrl = String.fromEnvironment(
    'API_URL',
    defaultValue: 'https://api.example.com',
  );
  static const enableLogging = bool.fromEnvironment('ENABLE_LOGGING');
}
```

These values are compiled into the binary and can be extracted from it. They are configuration, not secrets.

### Flavors

Flavors produce separate apps (dev, staging, prod) with different IDs, names and icons from one codebase.

Android (`android/app/build.gradle.kts`):

```kotlin
android {
    flavorDimensions += "env"
    productFlavors {
        create("dev") {
            dimension = "env"
            applicationIdSuffix = ".dev"
            resValue("string", "app_name", "MyApp Dev")
        }
        create("prod") {
            dimension = "env"
            resValue("string", "app_name", "MyApp")
        }
    }
}
```

On iOS, create a scheme and build configurations per flavor in Xcode. Then:

```bash
flutter run --flavor dev -t lib/main_dev.dart
flutter build appbundle --flavor prod -t lib/main_prod.dart
```

```dart
// lib/main_dev.dart
void main() => bootstrap(const AppConfig(name: 'dev', apiUrl: 'https://dev.example.com'));
```

### Versioning

`version: 1.4.2+37` in `pubspec.yaml` means version name `1.4.2` and build number `37`. Stores require the build number to increase with every upload. Override from CI with `--build-name` and `--build-number`.

### Android release

```bash
keytool -genkey -v -keystore ~/upload-keystore.jks -keyalg RSA \
  -keysize 2048 -validity 10000 -alias upload
```

`android/key.properties` (never commit this file):

```properties
storePassword=<password>
keyPassword=<password>
keyAlias=upload
storeFile=/Users/you/upload-keystore.jks
```

`android/app/build.gradle.kts`:

```kotlin
import java.io.FileInputStream
import java.util.Properties

val keystoreProperties = Properties()
val keystorePropertiesFile = rootProject.file("key.properties")
if (keystorePropertiesFile.exists()) {
    keystoreProperties.load(FileInputStream(keystorePropertiesFile))
}

android {
    signingConfigs {
        create("release") {
            keyAlias = keystoreProperties["keyAlias"] as String
            keyPassword = keystoreProperties["keyPassword"] as String
            storeFile = keystoreProperties["storeFile"]?.let { file(it) }
            storePassword = keystoreProperties["storePassword"] as String
        }
    }
    buildTypes {
        release {
            signingConfig = signingConfigs.getByName("release")
        }
    }
}
```

```bash
flutter build appbundle --release      # upload build/app/outputs/bundle/release/app-release.aab
```

### iOS release

1. Enroll in the Apple Developer Program and register a bundle identifier.
2. Open `ios/Runner.xcworkspace` in Xcode. Set the team, bundle identifier, signing and deployment target.
3. Set the app icon, display name and the usage descriptions for every permission.
4. Build and upload:

```bash
flutter build ipa --release            # produces build/ios/ipa/*.ipa
```

Upload the `.ipa` with Xcode or Apple's Transporter app, test through TestFlight, then submit for review in App Store Connect.

iOS and macOS dependencies now resolve through Swift Package Manager, and CocoaPods is being phased out. If a plugin still requires CocoaPods, check for an update.

### Web and desktop release

```bash
flutter build web --release --wasm --base-href /app/   # deploy build/web to any static host
flutter build windows --release
flutter build macos --release
flutter build linux --release
```

### Obfuscation and symbols

```bash
flutter build appbundle --obfuscate --split-debug-info=build/symbols
flutter symbolize -i crash.txt -d build/symbols/app.android-arm64.symbols   # decode a stack trace
```

Archive the symbols directory for every release. Without it, production stack traces are unreadable.

### Continuous integration

```yaml
# .github/workflows/ci.yml
name: CI

on:
  pull_request:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: subosito/flutter-action@v2
        with:
          channel: stable
          cache: true
      - run: flutter pub get
      - run: dart format --output=none --set-exit-if-changed .
      - run: flutter analyze
      - run: flutter test --coverage
      - run: flutter build apk --debug
```

For store delivery, add Fastlane or a hosted service such as Codemagic. Shorebird adds over-the-air Dart code updates.

### Pre-release checklist

- [ ] Tested in release mode on real low-end and high-end devices
- [ ] App ID, name, icon and splash screen set for each platform
- [ ] Version and build number bumped
- [ ] Permissions declared with clear explanations; unused ones removed
- [ ] Crash reporting and analytics verified in a release build
- [ ] No debug logging, test endpoints or secrets in the binary
- [ ] Dark mode, large text, screen reader and offline behavior checked
- [ ] Privacy policy, store listing and screenshots ready
- [ ] Debug symbols archived

## F26. Tooling and ecosystem

### Everyday tools

| Tool | What it does |
|---|---|
| **Hot reload / hot restart** | Apply code changes in under a second, on every platform including web |
| **Flutter DevTools** | Inspector, performance, memory, network and more ([F21](#f21-performance)) |
| **Widget Previews** | Render widgets in isolation without running the app (stable since Flutter 3.47) |
| **`dart fix --apply`** | Applies automated migrations and lint fixes |
| **`dart migrate`** | Automates upgrades to newer language versions (Dart 3.14+) |
| **`flutter_lints`** | The recommended lint set for Flutter projects |
| **Dart and Flutter MCP server** | Lets AI coding assistants analyze code, run tests, read runtime errors and trigger hot reload |
| **FVM** | Pins a Flutter SDK version per project |
| **Melos** | Scripts and versioning across packages in a monorepo |

### Widget previews

```dart
import 'package:flutter/widget_previews.dart';
import 'package:material_ui/material_ui.dart';

@Preview(name: 'Profile card')
Widget profileCardPreview() =>
    const ProfileCard(name: 'Ada Lovelace', role: 'Engineer');
```

```bash
flutter widget-preview start
```

### Packages worth knowing

| Area | Packages |
|---|---|
| Routing | `go_router`, `auto_route` |
| State | `provider`, `flutter_riverpod`, `flutter_bloc`, `signals` |
| Networking | `http`, `dio`, `retrofit`, `web_socket_channel` |
| Data classes and JSON | `json_serializable`, `freezed`, `equatable` |
| Storage | `shared_preferences`, `flutter_secure_storage`, `sqflite`, `drift`, `path_provider` |
| Dependency injection | `get_it`, `injectable` |
| UI | `flutter_svg`, `cached_network_image`, `google_fonts`, `flutter_animate`, `lottie`, `rive`, `fl_chart` |
| Device | `image_picker`, `camera`, `geolocator`, `permission_handler`, `url_launcher`, `share_plus`, `local_auth`, `device_info_plus`, `package_info_plus` |
| Backend | `firebase_core`, `firebase_auth`, `cloud_firestore`, `firebase_messaging`, `supabase_flutter` |
| Testing | `mocktail`, `bloc_test`, `patrol`, `alchemist` |
| Internationalization | `intl`, `slang` |
| Quality | `flutter_lints`, `very_good_analysis`, `custom_lint` |

Judge a package by its pub.dev scores, publisher verification, recent releases, open issues and platform support, and check whether it has migrated to `material_ui`.

### Firebase in three commands

```bash
dart pub global activate flutterfire_cli
flutterfire configure                 # creates lib/firebase_options.dart
flutter pub add firebase_core
```

```dart
import 'package:firebase_core/firebase_core.dart';

import 'firebase_options.dart';

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp(options: DefaultFirebaseOptions.currentPlatform);
  runApp(const MyApp());
}
```

### Writing your own package or plugin

```bash
flutter create -t package my_widgets                              # pure Dart and Flutter code
flutter create -t plugin --platforms android,ios my_plugin        # with native code
flutter pub publish --dry-run                                     # validate before publishing
```

Export a small public API from `lib/my_widgets.dart`, keep the implementation in `lib/src/`, add an `example/` app, document every public member, and follow semantic versioning.

## F27. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| `setState` after `dispose` | "setState() called after dispose()" | Check `mounted` after every `await`; cancel timers and subscriptions in `dispose` |
| Using `context` across an async gap | Crash or wrong navigator | `if (!context.mounted) return;` |
| Creating a future in `build` | The request fires on every rebuild; the UI flickers | Create it in `initState` or a state holder |
| Not disposing controllers | Memory grows over time | Dispose every controller, focus node and subscription |
| `ListView` inside `Column` | "Vertical viewport was given unbounded height" | Wrap it in `Expanded` |
| One huge `build` method | Slow rebuilds, unreadable code | Extract small `const` widget classes |
| Missing keys in dynamic lists | State appears on the wrong row after reorder or delete | Add `ValueKey(item.id)` |
| Mutating state in place | The UI does not update | Create new objects or lists, or call `notifyListeners`/`setState` |
| Heavy work on the UI thread | Dropped frames | `Isolate.run` |
| Hard-coded sizes and colors | Breaks on other screens and in dark mode | Use constraints, `Theme` and `ColorScheme` |
| Testing only in debug mode | Performance surprises, missing permissions in release | Test release builds on real devices |
| Business logic in widgets | Hard to test and reuse | Move it to view models, blocs or notifiers |
| Overusing `GlobalKey` | Slow, tangled code | Pass callbacks and state explicitly |
| Ignoring the analyzer | Avoidable bugs | Treat warnings as errors in CI |
| Importing `dart:io` in shared code | The web build fails | Conditional imports, or `kIsWeb` checks |
| Still importing `package:flutter/material.dart` | Deprecation warnings on Flutter 3.50+ | Migrate to `material_ui` ([F2](#f2-setup-and-first-app)) |

## F28. Learning roadmap and resources

1. **Dart basics** (D1 to D8): variables, null safety, collections, functions, classes.
2. **First Flutter apps** (F1 to F5): widgets, layout, lists, basic navigation. Build a to-do list and a multi-screen catalog.
3. **Real data** (D14, F8, F10 to F12): async code, routing, HTTP, JSON, local storage. Build an app against a public API with offline caching.
4. **Structure** (D9 to D13, F9, F18, F20): sealed classes and patterns, one state management approach, MVVM, tests. Refactor an earlier app.
5. **Polish** (F6, F14, F17, F22): theming, animation, responsive layout, localization, accessibility.
6. **Advanced** (D15, D19, F15, F16, F19, F21): isolates, custom painting and render objects, slivers, native interop, performance profiling.
7. **Ship** (F23 to F25): error reporting, flavors, signing, CI, store release.
8. **Specialize** (Part III): pick the chapters your app needs, such as Firebase, notifications, payments, media, security or another platform.

Build something at every stage. Reading about widgets teaches far less than fighting one layout bug.

### Official resources

- Flutter documentation: [docs.flutter.dev](https://docs.flutter.dev)
- Flutter API reference: [api.flutter.dev](https://api.flutter.dev)
- Flutter cookbook: [docs.flutter.dev/cookbook](https://docs.flutter.dev/cookbook)
- Flutter architecture guide: [docs.flutter.dev/app-architecture](https://docs.flutter.dev/app-architecture)
- Breaking changes and migration guides: [docs.flutter.dev/release/breaking-changes](https://docs.flutter.dev/release/breaking-changes)
- Dart language documentation: [dart.dev/language](https://dart.dev/language)
- Effective Dart: [dart.dev/effective-dart](https://dart.dev/effective-dart)
- Packages: [pub.dev](https://pub.dev)
- Online playground: [dartpad.dev](https://dartpad.dev)

---

# Part III — Specialized topics

These chapters go deeper into framework tools that Part II only named, and into the packages and platform work most production apps eventually need. Third-party package APIs change faster than the framework, so check each package's README for the version you install.

## S1. More form inputs

```dart
import 'package:material_ui/material_ui.dart';

enum Plan { free, pro, team }

class SignupOptions extends StatefulWidget {
  const SignupOptions({super.key});

  @override
  State<SignupOptions> createState() => _SignupOptionsState();
}

class _SignupOptionsState extends State<SignupOptions> {
  String _country = 'IT';
  Plan _plan = Plan.free;
  double _seats = 1;
  bool _newsletter = false;
  bool _acceptedTerms = false;
  DateTime? _startDate;

  Future<void> _pickDate() async {
    final now = DateTime.now();
    final picked = await showDatePicker(
      context: context,
      initialDate: _startDate ?? now,
      firstDate: now,
      lastDate: now.add(const Duration(days: 365)),
    );
    if (picked != null && mounted) setState(() => _startDate = picked);
  }

  @override
  Widget build(BuildContext context) {
    final start = _startDate;
    return ListView(
      padding: const EdgeInsets.all(16),
      children: [
        DropdownMenu<String>(
          initialSelection: _country,
          label: const Text('Country'),
          onSelected: (value) => setState(() => _country = value ?? _country),
          dropdownMenuEntries: const [
            DropdownMenuEntry(value: 'IT', label: 'Italy'),
            DropdownMenuEntry(value: 'FR', label: 'France'),
            DropdownMenuEntry(value: 'DE', label: 'Germany'),
          ],
        ),
        RadioGroup<Plan>(                          // Flutter 3.35+
          groupValue: _plan,
          onChanged: (value) => setState(() => _plan = value ?? _plan),
          child: Column(
            children: [
              for (final plan in Plan.values)
                RadioListTile<Plan>(value: plan, title: Text(plan.name)),
            ],
          ),
        ),
        Slider(
          value: _seats,
          min: 1,
          max: 20,
          divisions: 19,
          label: '${_seats.round()} seats',
          onChanged: (value) => setState(() => _seats = value),
        ),
        SwitchListTile(
          title: const Text('Send me the newsletter'),
          value: _newsletter,
          onChanged: (value) => setState(() => _newsletter = value),
        ),
        CheckboxListTile(
          title: const Text('I accept the terms'),
          value: _acceptedTerms,
          onChanged: (value) => setState(() => _acceptedTerms = value ?? false),
        ),
        ListTile(
          title: const Text('Start date'),
          subtitle: Text(
            start == null ? 'Not set' : '${start.day}/${start.month}/${start.year}',
          ),
          trailing: const Icon(Icons.calendar_today),
          onTap: _pickDate,
        ),
      ],
    );
  }
}
```

A compact alternative to radio buttons:

```dart
SegmentedButton<Plan>(
  segments: const [
    ButtonSegment(value: Plan.free, label: Text('Free')),
    ButtonSegment(value: Plan.pro, label: Text('Pro')),
    ButtonSegment(value: Plan.team, label: Text('Team')),
  ],
  selected: {_plan},
  onSelectionChanged: (selection) => setState(() => _plan = selection.first),
)
```

Restricting what can be typed:

```dart
import 'package:flutter/services.dart';

TextField(
  keyboardType: TextInputType.number,
  inputFormatters: [
    FilteringTextInputFormatter.digitsOnly,
    LengthLimitingTextInputFormatter(6),
  ],
  decoration: const InputDecoration(labelText: 'Verification code'),
)
```

### A custom FormField

Wrap any control in `FormField<T>` so it validates, saves and resets with the rest of a `Form`:

```dart
class RatingFormField extends FormField<int> {
  RatingFormField({
    super.key,
    super.initialValue = 0,
    super.validator,
    super.onSaved,
  }) : super(
          builder: (field) {
            final rating = field.value ?? 0;
            return Column(
              crossAxisAlignment: CrossAxisAlignment.start,
              children: [
                Row(
                  children: [
                    for (var star = 1; star <= 5; star++)
                      IconButton(
                        icon: Icon(star <= rating ? Icons.star : Icons.star_border),
                        tooltip: '$star stars',
                        onPressed: () => field.didChange(star),
                      ),
                  ],
                ),
                if (field.errorText case final error?)
                  Text(
                    error,
                    style: TextStyle(color: Theme.of(field.context).colorScheme.error),
                  ),
              ],
            );
          },
        );
}

// RatingFormField(validator: (value) => (value ?? 0) == 0 ? 'Pick a rating' : null)
```

## S2. Drag and drop, reordering and zoom

### Draggable and DragTarget

```dart
class Board extends StatefulWidget {
  const Board({super.key});

  @override
  State<Board> createState() => _BoardState();
}

class _BoardState extends State<Board> {
  final _todo = ['Design', 'Build'];
  final _done = <String>[];

  void _move(String task, {required List<String> from, required List<String> to}) {
    setState(() {
      from.remove(task);
      to.add(task);
    });
  }

  @override
  Widget build(BuildContext context) {
    return Row(
      crossAxisAlignment: CrossAxisAlignment.start,
      children: [
        Expanded(
          child: TaskColumn(
            title: 'To do',
            tasks: _todo,
            onDrop: (task) => _move(task, from: _done, to: _todo),
          ),
        ),
        Expanded(
          child: TaskColumn(
            title: 'Done',
            tasks: _done,
            onDrop: (task) => _move(task, from: _todo, to: _done),
          ),
        ),
      ],
    );
  }
}

class TaskColumn extends StatelessWidget {
  const TaskColumn({
    super.key,
    required this.title,
    required this.tasks,
    required this.onDrop,
  });

  final String title;
  final List<String> tasks;
  final ValueChanged<String> onDrop;

  @override
  Widget build(BuildContext context) {
    return DragTarget<String>(
      onWillAcceptWithDetails: (details) => !tasks.contains(details.data),
      onAcceptWithDetails: (details) => onDrop(details.data),
      builder: (context, candidates, rejected) => Card(
        color: candidates.isEmpty
            ? null
            : Theme.of(context).colorScheme.primaryContainer,   // highlight on hover
        child: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            Padding(padding: const EdgeInsets.all(8), child: Text(title)),
            for (final task in tasks)
              Draggable<String>(
                data: task,
                feedback: Material(
                  elevation: 6,
                  child: Padding(padding: const EdgeInsets.all(12), child: Text(task)),
                ),
                childWhenDragging: Opacity(
                  opacity: 0.3,
                  child: ListTile(title: Text(task)),
                ),
                child: ListTile(title: Text(task)),
              ),
          ],
        ),
      ),
    );
  }
}
```

Use `LongPressDraggable` inside scrolling lists so a drag does not fight the scroll gesture. For dropping files from other apps on desktop and web, use a plugin such as `desktop_drop` or `super_drag_and_drop`.

### Reorderable lists

```dart
ReorderableListView.builder(
  itemCount: _tasks.length,
  onReorderItem: (oldIndex, newIndex) => setState(() {     // Flutter 3.44+
    final task = _tasks.removeAt(oldIndex);
    _tasks.insert(newIndex, task);
  }),
  itemBuilder: (context, index) => ListTile(
    key: ValueKey(_tasks[index].id),                        // every item needs a key
    title: Text(_tasks[index].title),
  ),
)
```

Older code uses `onReorder`, which is deprecated. It reports a `newIndex` that you must correct yourself with `if (newIndex > oldIndex) newIndex -= 1;`. `onReorderItem` does that for you.

### Pan and zoom

```dart
class ZoomableImage extends StatefulWidget {
  const ZoomableImage({super.key, required this.asset});

  final String asset;

  @override
  State<ZoomableImage> createState() => _ZoomableImageState();
}

class _ZoomableImageState extends State<ZoomableImage> {
  final _transform = TransformationController();

  @override
  void dispose() {
    _transform.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return GestureDetector(
      onDoubleTap: () => _transform.value = Matrix4.identity(),   // reset
      child: InteractiveViewer(
        transformationController: _transform,
        minScale: 1,
        maxScale: 5,
        child: Image.asset(widget.asset),
      ),
    );
  }
}
```

## S3. Focus, text selection and clipboard

### The focus system

Focus decides which widget receives keyboard input. Each focusable widget has a `FocusNode`; nodes form a tree grouped by `FocusScope`s (each route is one).

```dart
// Move focus
FocusScope.of(context).nextFocus();
FocusScope.of(context).previousFocus();
myFocusNode.requestFocus();

// Dismiss the keyboard
FocusManager.instance.primaryFocus?.unfocus();
```

Reacting to focus and handling keys:

```dart
import 'package:flutter/services.dart';

class EscapeToClose extends StatelessWidget {
  const EscapeToClose({super.key, required this.onClose, required this.child});

  final VoidCallback onClose;
  final Widget child;

  @override
  Widget build(BuildContext context) {
    return Focus(
      autofocus: true,
      onFocusChange: (hasFocus) => debugPrint('focused: $hasFocus'),
      onKeyEvent: (node, event) {
        if (event is KeyDownEvent && event.logicalKey == LogicalKeyboardKey.escape) {
          onClose();
          return KeyEventResult.handled;     // stop the event here
        }
        return KeyEventResult.ignored;       // let ancestors see it
      },
      child: child,
    );
  }
}
```

Controlling Tab order:

```dart
FocusTraversalGroup(
  policy: OrderedTraversalPolicy(),
  child: Row(
    children: [
      FocusTraversalOrder(
        order: const NumericFocusOrder(2),
        child: TextButton(onPressed: cancel, child: const Text('Cancel')),
      ),
      FocusTraversalOrder(
        order: const NumericFocusOrder(1),
        child: FilledButton(onPressed: save, child: const Text('Save')),
      ),
    ],
  ),
)
```

By default, traversal follows reading order (`ReadingOrderTraversalPolicy`). `FocusableActionDetector` combines focus, hover, shortcuts and actions for building custom controls.

### Selectable text

```dart
SelectionArea(                         // everything inside becomes selectable
  child: Column(
    children: const [
      Text('Order #48213'),
      Text('Shipped on 7 December'),
    ],
  ),
)

const SelectableText('ABC-123-XYZ')    // a single selectable text
```

Adding an item to the text selection menu:

```dart
TextField(
  contextMenuBuilder: (context, editableTextState) {
    return AdaptiveTextSelectionToolbar.buttonItems(
      anchors: editableTextState.contextMenuAnchors,
      buttonItems: [
        ...editableTextState.contextMenuButtonItems,
        ContextMenuButtonItem(
          label: 'Look up',
          onPressed: () {
            ContextMenuController.removeAny();
            lookUp(editableTextState.textEditingValue.selection
                .textInside(editableTextState.textEditingValue.text));
          },
        ),
      ],
    );
  },
)
```

### Clipboard

```dart
import 'package:flutter/services.dart';

Future<void> copyCode(BuildContext context, String code) async {
  await Clipboard.setData(ClipboardData(text: code));
  if (!context.mounted) return;
  ScaffoldMessenger.of(context).showSnackBar(
    const SnackBar(content: Text('Copied')),
  );
}

Future<String?> paste() async {
  final data = await Clipboard.getData(Clipboard.kTextPlain);
  return data?.text;
}
```

## S4. Overlays, InheritedModel and notifications

### OverlayPortal

An overlay draws above everything else in the app. Tooltips, dropdowns and drag feedback all use it. `OverlayPortal` is the simplest way in: the overlay child is declared where it is used and keeps access to inherited widgets such as the theme.

```dart
class HelpButton extends StatefulWidget {
  const HelpButton({super.key, required this.message});

  final String message;

  @override
  State<HelpButton> createState() => _HelpButtonState();
}

class _HelpButtonState extends State<HelpButton> {
  final _controller = OverlayPortalController();
  final _link = LayerLink();                       // ties the popup to the button

  @override
  Widget build(BuildContext context) {
    return CompositedTransformTarget(
      link: _link,
      child: OverlayPortal(
        controller: _controller,
        overlayChildBuilder: (context) => CompositedTransformFollower(
          link: _link,
          targetAnchor: Alignment.bottomLeft,
          offset: const Offset(0, 8),
          child: Align(
            alignment: Alignment.topLeft,
            child: Material(
              elevation: 4,
              borderRadius: BorderRadius.circular(8),
              child: Padding(
                padding: const EdgeInsets.all(12),
                child: Text(widget.message),
              ),
            ),
          ),
        ),
        child: IconButton(
          icon: const Icon(Icons.help_outline),
          tooltip: 'Help',
          onPressed: _controller.toggle,
        ),
      ),
    );
  }
}
```

For the lower-level API, create an `OverlayEntry` and insert it with `Overlay.of(context).insert(entry)`; you must call `entry.remove()` and `entry.dispose()` yourself.

### InheritedModel

`InheritedWidget` rebuilds every dependent when anything changes. `InheritedModel` lets a dependent subscribe to one **aspect**:

```dart
enum UserAspect { name, avatar }

class UserModel extends InheritedModel<UserAspect> {
  const UserModel({
    super.key,
    required this.name,
    required this.avatarUrl,
    required super.child,
  });

  final String name;
  final String avatarUrl;

  static String nameOf(BuildContext context) =>
      InheritedModel.inheritFrom<UserModel>(context, aspect: UserAspect.name)!.name;

  static String avatarOf(BuildContext context) =>
      InheritedModel.inheritFrom<UserModel>(context, aspect: UserAspect.avatar)!.avatarUrl;

  @override
  bool updateShouldNotify(UserModel oldWidget) =>
      name != oldWidget.name || avatarUrl != oldWidget.avatarUrl;

  @override
  bool updateShouldNotifyDependent(UserModel oldWidget, Set<UserAspect> dependencies) =>
      (dependencies.contains(UserAspect.name) && name != oldWidget.name) ||
      (dependencies.contains(UserAspect.avatar) && avatarUrl != oldWidget.avatarUrl);
}
```

A widget that calls `UserModel.nameOf(context)` does not rebuild when only the avatar changes. `MediaQuery.sizeOf` works this way.

### Notifications

Data flows down through constructors and inherited widgets. A `Notification` flows **up**, from a descendant to any ancestor that listens, without passing callbacks through every level:

```dart
class ItemSelected extends Notification {
  const ItemSelected(this.id);
  final int id;
}

// Deep in the tree:
const ItemSelected(42).dispatch(context);

// Any ancestor:
NotificationListener<ItemSelected>(
  onNotification: (notification) {
    openDetails(notification.id);
    return true;                 // true stops the notification from bubbling further
  },
  child: const Catalog(),
)
```

Scrolling uses the same mechanism (`ScrollNotification`, `OverscrollNotification`).

## S5. Custom scroll physics and custom slivers

### Scroll physics

```dart
import 'package:flutter/widgets.dart';

class GentlePhysics extends ScrollPhysics {
  const GentlePhysics({super.parent});

  @override
  GentlePhysics applyTo(ScrollPhysics? ancestor) =>
      GentlePhysics(parent: buildParent(ancestor));

  @override
  double applyPhysicsToUserOffset(ScrollMetrics position, double offset) =>
      offset * 0.7;                                       // drag feels heavier

  @override
  SpringDescription get spring =>
      const SpringDescription(mass: 0.5, stiffness: 300, damping: 30);
}

// ListView(physics: const GentlePhysics(parent: BouncingScrollPhysics()))
```

Built-in physics you can combine: `BouncingScrollPhysics` (iOS), `ClampingScrollPhysics` (Android), `NeverScrollableScrollPhysics`, `AlwaysScrollableScrollPhysics` (needed for `RefreshIndicator` on short lists) and `PageScrollPhysics` (snapping).

### A custom sliver

A sliver's layout takes `SliverConstraints` (scroll offset, remaining space) and produces a `SliverGeometry` (how much it scrolls, how much it paints).

```dart
import 'package:flutter/rendering.dart';
import 'package:flutter/widgets.dart';

/// An empty sliver that takes up [extent] pixels along the scroll axis.
class SliverGap extends LeafRenderObjectWidget {
  const SliverGap(this.extent, {super.key});

  final double extent;

  @override
  RenderSliverGap createRenderObject(BuildContext context) => RenderSliverGap(extent);

  @override
  void updateRenderObject(BuildContext context, RenderSliverGap renderObject) {
    renderObject.extent = extent;
  }
}

class RenderSliverGap extends RenderSliver {
  RenderSliverGap(this._extent);

  double _extent;
  double get extent => _extent;
  set extent(double value) {
    if (value == _extent) return;
    _extent = value;
    markNeedsLayout();
  }

  @override
  void performLayout() {
    final paintExtent = calculatePaintOffset(constraints, from: 0, to: _extent);
    final cacheExtent = calculateCacheOffset(constraints, from: 0, to: _extent);
    geometry = SliverGeometry(
      scrollExtent: _extent,          // total length along the scroll axis
      paintExtent: paintExtent,       // the part currently visible
      cacheExtent: cacheExtent,
      maxPaintExtent: _extent,
    );
  }
}
```

For a sliver with one box child, extend `RenderSliverSingleBoxAdapter` and wrap it with a `SingleChildRenderObjectWidget`. For multi-child lazy slivers, start from `RenderSliverMultiBoxAdaptor`. In most cases, composing `SliverPersistentHeader`, `SliverLayoutBuilder` and `SliverMainAxisGroup` avoids writing one at all.

## S6. State restoration

Mobile operating systems kill background apps to free memory. State restoration lets the app come back where the user left it: the same route, scroll position and half-typed text.

```dart
MaterialApp(
  restorationScopeId: 'app',          // turns restoration on
  home: const NotePage(),
)

class NotePage extends StatefulWidget {
  const NotePage({super.key});

  @override
  State<NotePage> createState() => _NotePageState();
}

class _NotePageState extends State<NotePage> with RestorationMixin {
  final RestorableInt _likes = RestorableInt(0);
  final RestorableTextEditingController _note = RestorableTextEditingController();

  @override
  String? get restorationId => 'note_page';

  @override
  void restoreState(RestorationBucket? oldBucket, bool initialRestore) {
    registerForRestoration(_likes, 'likes');
    registerForRestoration(_note, 'note');
  }

  @override
  void dispose() {
    _likes.dispose();
    _note.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: ListView(
        restorationId: 'note_list',                 // restores the scroll offset
        padding: const EdgeInsets.all(16),
        children: [
          TextField(controller: _note.value),
          TextButton(
            onPressed: () => setState(() => _likes.value++),
            child: Text('Likes: ${_likes.value}'),
          ),
        ],
      ),
    );
  }
}
```

Restoring navigation needs routes that can be rebuilt from serializable arguments:

```dart
class NotesList extends StatelessWidget {
  const NotesList({super.key});

  @pragma('vm:entry-point')
  static Route<void> _noteRoute(BuildContext context, Object? arguments) {
    return MaterialPageRoute<void>(
      builder: (context) => NoteDetail(id: arguments! as int),
    );
  }

  @override
  Widget build(BuildContext context) {
    return ListTile(
      title: const Text('Open note 7'),
      onTap: () => Navigator.restorablePush(context, _noteRoute, arguments: 7),
    );
  }
}
```

Notes:

- Restorable types include `RestorableInt`, `RestorableDouble`, `RestorableBool`, `RestorableString`, `RestorableDateTime`, `RestorableEnum` and their nullable variants. Extend `RestorableValue<T>` for your own.
- With go_router, pass `restorationScopeId` to `GoRouter`.
- Restore only UI state. Reload real data from your repository.
- To test on Android, enable **Don't keep activities** in developer options, background the app and return. In widget tests, call `tester.restartAndRestore()`.

## S7. The Router API

`go_router` is built on Flutter's `Router` widget. You can use that API directly when you need full control over how URLs map to a stack of pages. There are three parts:

| Part | Job |
|---|---|
| `RouteInformationParser` | Converts a URL to your own route type, and back |
| `RouterDelegate` | Holds navigation state and builds a `Navigator` from it |
| `Navigator(pages: [...])` | Declares the page stack; Flutter diffs it and animates the changes |

```dart
import 'package:material_ui/material_ui.dart';

class BookPath {
  const BookPath.home() : id = null;
  const BookPath.details(int this.id);

  final int? id;
}

class BookParser extends RouteInformationParser<BookPath> {
  @override
  Future<BookPath> parseRouteInformation(RouteInformation routeInformation) async {
    final segments = routeInformation.uri.pathSegments;
    if (segments.length == 2 && segments.first == 'book') {
      final id = int.tryParse(segments[1]);
      if (id != null) return BookPath.details(id);
    }
    return const BookPath.home();
  }

  @override
  RouteInformation restoreRouteInformation(BookPath configuration) {
    final id = configuration.id;
    return RouteInformation(uri: Uri.parse(id == null ? '/' : '/book/$id'));
  }
}

class BookDelegate extends RouterDelegate<BookPath>
    with ChangeNotifier, PopNavigatorRouterDelegateMixin<BookPath> {
  @override
  final GlobalKey<NavigatorState> navigatorKey = GlobalKey<NavigatorState>();

  int? _selectedId;

  @override
  BookPath get currentConfiguration {
    final id = _selectedId;
    return id == null ? const BookPath.home() : BookPath.details(id);
  }

  @override
  Future<void> setNewRoutePath(BookPath configuration) async {
    _selectedId = configuration.id;            // the OS or browser gave us a URL
  }

  void select(int? id) {
    _selectedId = id;
    notifyListeners();                         // rebuilds the Navigator, updates the URL
  }

  @override
  Widget build(BuildContext context) {
    final id = _selectedId;
    return Navigator(
      key: navigatorKey,
      pages: [
        MaterialPage<void>(
          key: const ValueKey('home'),
          child: BookListScreen(onSelect: select),
        ),
        if (id != null)
          MaterialPage<void>(
            key: ValueKey('book-$id'),
            child: BookScreen(id: id),
          ),
      ],
      onDidRemovePage: (page) {
        if (page.key != const ValueKey('home')) select(null);   // back was pressed
      },
    );
  }
}

class BooksApp extends StatefulWidget {
  const BooksApp({super.key});

  @override
  State<BooksApp> createState() => _BooksAppState();
}

class _BooksAppState extends State<BooksApp> {
  final _delegate = BookDelegate();
  final _parser = BookParser();

  @override
  Widget build(BuildContext context) {
    return MaterialApp.router(
      routerDelegate: _delegate,
      routeInformationParser: _parser,
    );
  }
}
```

That is a lot of code for two screens, which is why most apps use a routing package. Knowing the pieces helps when you debug one.

## S8. Cupertino widgets

`cupertino_ui` provides widgets that follow Apple's Human Interface Guidelines. Use them for an iOS-only look, or mix individual widgets into a Material app.

```dart
import 'package:cupertino_ui/cupertino_ui.dart';

void main() => runApp(const NotesApp());

class NotesApp extends StatelessWidget {
  const NotesApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const CupertinoApp(
      theme: CupertinoThemeData(primaryColor: CupertinoColors.activeBlue),
      home: HomeTabs(),
    );
  }
}

class HomeTabs extends StatelessWidget {
  const HomeTabs({super.key});

  @override
  Widget build(BuildContext context) {
    return CupertinoTabScaffold(
      tabBar: CupertinoTabBar(
        items: const [
          BottomNavigationBarItem(icon: Icon(CupertinoIcons.house), label: 'Home'),
          BottomNavigationBarItem(icon: Icon(CupertinoIcons.settings), label: 'Settings'),
        ],
      ),
      tabBuilder: (context, index) => CupertinoTabView(      // one navigation stack per tab
        builder: (context) => index == 0 ? const NotesPage() : const SettingsPage(),
      ),
    );
  }
}

class SettingsPage extends StatefulWidget {
  const SettingsPage({super.key});

  @override
  State<SettingsPage> createState() => _SettingsPageState();
}

class _SettingsPageState extends State<SettingsPage> {
  bool _notifications = true;

  @override
  Widget build(BuildContext context) {
    return CupertinoPageScaffold(
      navigationBar: const CupertinoNavigationBar(middle: Text('Settings')),
      child: SafeArea(
        child: CupertinoListSection.insetGrouped(
          header: const Text('General'),
          children: [
            CupertinoListTile(
              title: const Text('Notifications'),
              trailing: CupertinoSwitch(
                value: _notifications,
                onChanged: (value) => setState(() => _notifications = value),
              ),
            ),
            CupertinoListTile(
              title: const Text('About'),
              trailing: const CupertinoListTileChevron(),
              onTap: () => Navigator.of(context).push(
                CupertinoPageRoute<void>(builder: (context) => const AboutPage()),
              ),
            ),
          ],
        ),
      ),
    );
  }
}
```

`CupertinoIcons` needs the `cupertino_icons` package in `pubspec.yaml`.

Alerts and action sheets:

```dart
Future<void> confirmDelete(BuildContext context, VoidCallback onDelete) {
  return showCupertinoDialog<void>(
    context: context,
    builder: (context) => CupertinoAlertDialog(
      title: const Text('Delete note?'),
      content: const Text('This cannot be undone.'),
      actions: [
        CupertinoDialogAction(
          isDefaultAction: true,
          onPressed: () => Navigator.pop(context),
          child: const Text('Cancel'),
        ),
        CupertinoDialogAction(
          isDestructiveAction: true,
          onPressed: () {
            Navigator.pop(context);
            onDelete();
          },
          child: const Text('Delete'),
        ),
      ],
    ),
  );
}

Future<void> showShareSheet(BuildContext context) {
  return showCupertinoModalPopup<void>(
    context: context,
    builder: (context) => CupertinoActionSheet(
      title: const Text('Share note'),
      actions: [
        CupertinoActionSheetAction(
          onPressed: () => Navigator.pop(context),
          child: const Text('Copy link'),
        ),
        CupertinoActionSheetAction(
          onPressed: () => Navigator.pop(context),
          child: const Text('Export as PDF'),
        ),
      ],
      cancelButton: CupertinoActionSheetAction(
        onPressed: () => Navigator.pop(context),
        child: const Text('Cancel'),
      ),
    ),
  );
}
```

| Material | Cupertino |
|---|---|
| `MaterialApp` | `CupertinoApp` |
| `Scaffold` + `AppBar` | `CupertinoPageScaffold` + `CupertinoNavigationBar` |
| `SliverAppBar.large` | `CupertinoSliverNavigationBar` |
| `NavigationBar` | `CupertinoTabScaffold` + `CupertinoTabBar` |
| `FilledButton`, `TextButton` | `CupertinoButton.filled`, `CupertinoButton` |
| `Switch`, `Slider`, `Checkbox` | `CupertinoSwitch`, `CupertinoSlider`, `CupertinoCheckbox` |
| `TextField` | `CupertinoTextField`, `CupertinoSearchTextField` |
| `showDatePicker` | `CupertinoDatePicker` in a modal popup |
| `SegmentedButton` | `CupertinoSlidingSegmentedControl` |
| `CircularProgressIndicator` | `CupertinoActivityIndicator` |
| `ListTile` | `CupertinoListTile` in a `CupertinoListSection` |
| `RefreshIndicator` | `CupertinoSliverRefreshControl` |

For one codebase that feels native on both platforms, keep `MaterialApp` and use the adaptive constructors (`Switch.adaptive`, `Slider.adaptive`, `AlertDialog.adaptive`, `showAdaptiveDialog`), which render Cupertino controls on iOS and macOS.

## S9. More state management libraries

[F9](#f9-state-management) covered the built-in tools, provider, Riverpod and Bloc. These are the other libraries you will meet.

### flutter_hooks

Hooks move the setup and teardown of controllers out of `State` classes and into reusable functions called from `build`.

```dart
import 'package:flutter_hooks/flutter_hooks.dart';
import 'package:material_ui/material_ui.dart';

class SearchField extends HookWidget {
  const SearchField({super.key, required this.onChanged});

  final ValueChanged<String> onChanged;

  @override
  Widget build(BuildContext context) {
    final controller = useTextEditingController();     // created once, disposed for you
    final length = useState(0);                        // local state

    useEffect(() {
      void listener() {
        length.value = controller.text.length;
        onChanged(controller.text);
      }

      controller.addListener(listener);
      return () => controller.removeListener(listener);   // cleanup
    }, [controller]);                                     // re-run only if this changes

    return TextField(
      controller: controller,
      decoration: InputDecoration(labelText: 'Search', counterText: '${length.value}'),
    );
  }
}
```

Common hooks: `useState`, `useEffect`, `useMemoized`, `useRef`, `useAnimationController`, `useFocusNode`, `useFuture`, `useStream`. Hooks must be called unconditionally and in the same order on every build. `hooks_riverpod` combines hooks with Riverpod.

### signals

Fine-grained reactivity: a signal holds a value, a computed derives from signals, and only the widgets that read them rebuild.

```dart
import 'package:signals/signals_flutter.dart';

final counter = signal(0);
final doubled = computed(() => counter.value * 2);

// In the tree:
Watch((context) => Text('${counter.value} doubled is ${doubled.value}'))

// Anywhere:
counter.value++;
```

### MobX

Observables, computed values and actions, with code generation:

```dart
import 'package:mobx/mobx.dart';

part 'counter_store.g.dart';

class CounterStore = _CounterStore with _$CounterStore;

abstract class _CounterStore with Store {
  @observable
  int value = 0;

  @computed
  bool get isEven => value.isEven;

  @action
  void increment() => value++;
}

// With flutter_mobx:
// Observer(builder: (_) => Text('${store.value}'))
```

### GetX

GetX bundles state management, routing and dependency injection behind global accessors:

```dart
import 'package:get/get.dart';

class CounterController extends GetxController {
  final count = 0.obs;

  void increment() => count.value++;
}

final controller = Get.put(CounterController());

// Obx(() => Text('${controller.count}'))
```

It is quick to start with. The trade-off is hidden global state, which makes large apps harder to test and reason about, so many teams avoid it for long-lived projects.

### Redux

One immutable store, changed only by dispatching actions through pure reducer functions:

```dart
import 'package:flutter_redux/flutter_redux.dart';
import 'package:redux/redux.dart';

enum CounterAction { increment, reset }

int counterReducer(int state, dynamic action) => switch (action) {
  CounterAction.increment => state + 1,
  CounterAction.reset => 0,
  _ => state,
};

final store = Store<int>(counterReducer, initialState: 0);

// StoreProvider<int>(store: store, child: const MyApp())
//
// StoreConnector<int, String>(
//   converter: (store) => '${store.state}',
//   builder: (context, count) => Text(count),
// )
//
// store.dispatch(CounterAction.increment);
```

Bloc gives the same unidirectional flow with stronger typing and less ceremony, which is why Redux is now uncommon in new Flutter code.

## S10. Data tooling with freezed, dio and drift

### freezed

Generates immutable data classes with `copyWith`, `==`, `hashCode`, `toString`, JSON support and sealed unions.

```bash
flutter pub add freezed_annotation json_annotation
flutter pub add dev:build_runner dev:freezed dev:json_serializable
```

```dart
import 'package:freezed_annotation/freezed_annotation.dart';

part 'models.freezed.dart';
part 'models.g.dart';

@freezed
abstract class User with _$User {
  const factory User({
    required int id,
    required String name,
    @Default(false) bool verified,
  }) = _User;

  factory User.fromJson(Map<String, dynamic> json) => _$UserFromJson(json);
}

@freezed
sealed class PaymentState with _$PaymentState {
  const factory PaymentState.idle() = PaymentIdle;
  const factory PaymentState.processing() = PaymentProcessing;
  const factory PaymentState.success(String receiptId) = PaymentSuccess;
  const factory PaymentState.failure(String message) = PaymentFailure;
}
```

```dart
const user = User(id: 1, name: 'Ada');
final verified = user.copyWith(verified: true);
print(user == const User(id: 1, name: 'Ada'));     // true

String describe(PaymentState state) => switch (state) {
  PaymentIdle() => 'Ready',
  PaymentProcessing() => 'Processing...',
  PaymentSuccess(:final receiptId) => 'Paid, receipt $receiptId',
  PaymentFailure(:final message) => 'Failed: $message',
};
```

Run `dart run build_runner build --delete-conflicting-outputs` after changing a model. If you only need value equality, `equatable` does that without code generation.

### dio

An HTTP client with interceptors, cancellation, timeouts per phase and upload progress.

```dart
import 'package:dio/dio.dart';

Dio createDio({required TokenStore tokens, required Future<bool> Function() refreshSession}) {
  final dio = Dio(
    BaseOptions(
      baseUrl: 'https://api.example.com',
      connectTimeout: const Duration(seconds: 10),
      receiveTimeout: const Duration(seconds: 20),
    ),
  );

  dio.interceptors.add(
    InterceptorsWrapper(
      onRequest: (options, handler) async {
        final token = await tokens.readAccess();
        if (token != null) options.headers['Authorization'] = 'Bearer $token';
        handler.next(options);
      },
      onError: (error, handler) async {
        final request = error.requestOptions;
        final retried = request.extra['retried'] == true;
        if (error.response?.statusCode == 401 && !retried && await refreshSession()) {
          request.extra['retried'] = true;                    // retry once, never loop
          return handler.resolve(await dio.fetch<dynamic>(request));
        }
        handler.next(error);
      },
    ),
  );

  return dio;
}

Future<List<Todo>> fetchTodos(Dio dio, {CancelToken? cancelToken}) async {
  try {
    final response = await dio.get<List<dynamic>>(
      '/todos',
      queryParameters: {'page': 1},
      cancelToken: cancelToken,                               // cancelToken.cancel() aborts
    );
    return [
      for (final item in response.data ?? const [])
        Todo.fromJson(item as Map<String, dynamic>),
    ];
  } on DioException catch (e) {
    throw switch (e.type) {
      DioExceptionType.connectionTimeout ||
      DioExceptionType.receiveTimeout => const NetworkFailure('The server took too long'),
      DioExceptionType.connectionError => const NetworkFailure('No connection'),
      _ => NetworkFailure('Request failed (${e.response?.statusCode})'),
    };
  }
}

Future<void> uploadAvatar(Dio dio, String path, void Function(double) onProgress) async {
  final form = FormData.fromMap({'avatar': await MultipartFile.fromFile(path)});
  await dio.post<void>(
    '/me/avatar',
    data: form,
    onSendProgress: (sent, total) => onProgress(sent / total),
  );
}
```

`NetworkFailure` is your own exception class; `TokenStore` is defined in [S14](#s14-authentication-flows).

### drift

Type-safe SQLite with generated row classes, compile-time checked queries, migrations and streams that re-emit when data changes.

```bash
flutter pub add drift drift_flutter
flutter pub add dev:drift_dev dev:build_runner
```

```dart
import 'package:drift/drift.dart';
import 'package:drift_flutter/drift_flutter.dart';

part 'database.g.dart';

class Todos extends Table {
  IntColumn get id => integer().autoIncrement()();
  TextColumn get title => text().withLength(min: 1, max: 200)();
  BoolColumn get done => boolean().withDefault(const Constant(false))();
  DateTimeColumn get createdAt => dateTime().withDefault(currentDateAndTime)();
}

@DriftDatabase(tables: [Todos])
class AppDatabase extends _$AppDatabase {
  AppDatabase() : super(driftDatabase(name: 'app'));

  @override
  int get schemaVersion => 1;

  Stream<List<Todo>> watchOpenTodos() {          // `Todo` is the generated row class
    final query = select(todos)
      ..where((t) => t.done.equals(false))
      ..orderBy([(t) => OrderingTerm.desc(t.createdAt)]);
    return query.watch();
  }

  Future<int> addTodo(String title) =>
      into(todos).insert(TodosCompanion.insert(title: title));

  Future<void> setDone(int id, {required bool done}) =>
      (update(todos)..where((t) => t.id.equals(id)))
          .write(TodosCompanion(done: Value(done)));

  Future<int> deleteTodo(int id) =>
      (delete(todos)..where((t) => t.id.equals(id))).go();
}
```

Connect `watchOpenTodos()` to a `StreamBuilder` and the list updates on every insert, update or delete. For schema changes, raise `schemaVersion` and override `migration` with a `MigrationStrategy` whose `onUpgrade` calls helpers such as `m.addColumn(todos, todos.dueDate)`.

## S11. Firebase in depth

Setup is in [F26](#f26-tooling-and-ecosystem). Each product is a separate package: `flutter pub add firebase_auth cloud_firestore firebase_messaging firebase_crashlytics`.

### Authentication

```dart
import 'package:firebase_auth/firebase_auth.dart';

class AuthService {
  final _auth = FirebaseAuth.instance;

  Stream<User?> get userChanges => _auth.authStateChanges();
  User? get currentUser => _auth.currentUser;

  Future<String?> signIn(String email, String password) async {
    try {
      await _auth.signInWithEmailAndPassword(email: email, password: password);
      return null;                                        // success
    } on FirebaseAuthException catch (e) {
      return switch (e.code) {
        'invalid-credential' || 'wrong-password' || 'user-not-found' =>
          'Email or password is incorrect',
        'too-many-requests' => 'Too many attempts. Try again later.',
        _ => 'Sign-in failed (${e.code})',
      };
    }
  }

  Future<void> register(String email, String password) =>
      _auth.createUserWithEmailAndPassword(email: email, password: password);

  Future<void> sendPasswordReset(String email) =>
      _auth.sendPasswordResetEmail(email: email);

  Future<void> signOut() => _auth.signOut();
}
```

An auth gate that swaps the whole app between signed-out and signed-in:

```dart
class AuthGate extends StatelessWidget {
  const AuthGate({super.key, required this.auth});

  final AuthService auth;

  @override
  Widget build(BuildContext context) {
    return StreamBuilder<User?>(
      stream: auth.userChanges,
      builder: (context, snapshot) {
        if (snapshot.connectionState == ConnectionState.waiting) {
          return const Scaffold(body: Center(child: CircularProgressIndicator()));
        }
        return snapshot.data == null ? const SignInScreen() : const HomeScreen();
      },
    );
  }
}
```

### Cloud Firestore

```dart
import 'package:cloud_firestore/cloud_firestore.dart';

class TodoStore {
  final _todos = FirebaseFirestore.instance.collection('todos').withConverter<Todo>(
    fromFirestore: (snapshot, _) => Todo.fromJson({...snapshot.data()!, 'id': snapshot.id}),
    toFirestore: (todo, _) => todo.toJson(),
  );

  Stream<List<Todo>> watch(String ownerId) => _todos
      .where('ownerId', isEqualTo: ownerId)
      .orderBy('createdAt', descending: true)
      .snapshots()                                         // live updates
      .map((snapshot) => [for (final doc in snapshot.docs) doc.data()]);

  Future<void> add(Todo todo) => _todos.add(todo);

  Future<void> setDone(String id, {required bool done}) =>
      _todos.doc(id).update({'done': done});

  Future<void> delete(String id) => _todos.doc(id).delete();
}
```

The client is untrusted. **Security rules** are what actually protect the data:

```text
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /todos/{todoId} {
      allow read, update, delete:
        if request.auth != null && request.auth.uid == resource.data.ownerId;
      allow create:
        if request.auth != null && request.auth.uid == request.resource.data.ownerId;
    }
  }
}
```

Firestore caches data and queues writes while offline. Queries that combine a filter and an ordering on different fields need a composite index; the error message in the console contains a link that creates it.

### Cloud Messaging (push notifications)

```dart
import 'package:firebase_core/firebase_core.dart';
import 'package:firebase_messaging/firebase_messaging.dart';

import 'firebase_options.dart';

@pragma('vm:entry-point')                                  // runs in its own isolate
Future<void> onBackgroundMessage(RemoteMessage message) async {
  await Firebase.initializeApp(options: DefaultFirebaseOptions.currentPlatform);
  // Handle the data payload. No UI is available here.
}

Future<void> setUpMessaging({
  required Future<void> Function(String token) saveToken,
  required void Function(RemoteMessage message) onOpen,
}) async {
  final messaging = FirebaseMessaging.instance;

  final settings = await messaging.requestPermission();
  if (settings.authorizationStatus == AuthorizationStatus.denied) return;

  final token = await messaging.getToken();                // identifies this install
  if (token != null) await saveToken(token);
  messaging.onTokenRefresh.listen(saveToken);

  FirebaseMessaging.onMessage.listen((message) {
    // App in the foreground: show an in-app banner or a local notification
  });
  FirebaseMessaging.onMessageOpenedApp.listen(onOpen);     // tapped while in the background

  final initial = await messaging.getInitialMessage();     // tapped while terminated
  if (initial != null) onOpen(initial);
}

// In main(), before runApp:
// FirebaseMessaging.onBackgroundMessage(onBackgroundMessage);
```

iOS also needs the Push Notifications capability, Background Modes (remote notifications) and an APNs key uploaded to the Firebase console.

### Crashlytics

```dart
import 'dart:ui';

import 'package:firebase_crashlytics/firebase_crashlytics.dart';
import 'package:flutter/foundation.dart';

void installCrashReporting() {
  FlutterError.onError = FirebaseCrashlytics.instance.recordFlutterFatalError;
  PlatformDispatcher.instance.onError = (error, stack) {
    FirebaseCrashlytics.instance.recordError(error, stack, fatal: true);
    return true;
  };
}
```

### Other Firebase products

| Package | Use |
|---|---|
| `firebase_analytics` | Usage events and funnels |
| `firebase_remote_config` | Feature flags and remote settings |
| `firebase_storage` | User file uploads |
| `cloud_functions` | Calling server-side functions |
| `firebase_app_check` | Verifying that requests come from your genuine app |
| `firebase_performance` | Network and startup traces |

Supabase (`supabase_flutter`) is the common open-source alternative, built on Postgres.

## S12. Notifications and background work

### Local notifications

```dart
import 'package:flutter_local_notifications/flutter_local_notifications.dart';

final notifications = FlutterLocalNotificationsPlugin();

Future<void> initNotifications(void Function(String? payload) onTap) async {
  await notifications.initialize(
    settings: const InitializationSettings(
      android: AndroidInitializationSettings('@mipmap/ic_launcher'),
      iOS: DarwinInitializationSettings(),
    ),
    onDidReceiveNotificationResponse: (response) => onTap(response.payload),
  );

  // Android 13+ asks at runtime
  await notifications
      .resolvePlatformSpecificImplementation<AndroidFlutterLocalNotificationsPlugin>()
      ?.requestNotificationsPermission();
}

Future<void> showReminder({required String title, required String body}) {
  return notifications.show(
    id: 1,
    title: title,
    body: body,
    notificationDetails: const NotificationDetails(
      android: AndroidNotificationDetails(
        'reminders',                       // channel id
        'Reminders',                       // channel name shown in system settings
        importance: Importance.high,
        priority: Priority.high,
      ),
      iOS: DarwinNotificationDetails(),
    ),
    payload: '/todos/42',                  // read it in onTap to navigate
  );
}
```

The named arguments on `initialize` and `show` are the version 21+ API. Earlier versions take the same values positionally. For notifications at a future time, use `zonedSchedule` together with the `timezone` package.

### Deferred background tasks

```dart
import 'package:flutter/widgets.dart';
import 'package:workmanager/workmanager.dart';

@pragma('vm:entry-point')
void callbackDispatcher() {
  Workmanager().executeTask((task, inputData) async {
    if (task == 'sync') {
      await syncPendingChanges();
    }
    return true;                           // false asks the OS to retry later
  });
}

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Workmanager().initialize(callbackDispatcher);
  await Workmanager().registerPeriodicTask(
    'sync-task',                           // unique name
    'sync',                                // task passed to the dispatcher
    frequency: const Duration(hours: 1),   // Android's minimum is 15 minutes
    constraints: Constraints(networkType: NetworkType.connected),
  );
  runApp(const MyApp());
}
```

What to expect:

- The task runs in a separate isolate with no UI and no access to your app's in-memory state. Re-create what you need.
- The OS decides when it runs. On iOS in particular, timing is a hint and tasks get only a short window. Register the task identifiers in `Info.plist`.
- For work the user is actively aware of (navigation, music, an upload), Android needs a foreground service with a visible notification, and iOS needs the matching Background Mode.

### Using plugins from your own isolates

```dart
import 'dart:io';
import 'dart:isolate';

import 'package:flutter/services.dart';
import 'package:path_provider/path_provider.dart';

Future<String> exportReport(String contents) async {
  final token = RootIsolateToken.instance!;                // capture on the main isolate
  return Isolate.run(() async {
    BackgroundIsolateBinaryMessenger.ensureInitialized(token);   // enables plugin calls
    final dir = await getApplicationDocumentsDirectory();
    final file = File('${dir.path}/report.csv');
    await file.writeAsString(contents);
    return file.path;
  });
}
```

## S13. Deep link setup

[F8](#f8-navigation-and-routing) showed the Dart side. This is the platform configuration that makes `https://example.com/product/42` open your app.

### Android App Links

`android/app/src/main/AndroidManifest.xml`, inside the main `<activity>`:

```xml
<intent-filter android:autoVerify="true">
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.DEFAULT" />
    <category android:name="android.intent.category.BROWSABLE" />
    <data android:scheme="https" android:host="example.com" />
</intent-filter>
```

Host this file at `https://example.com/.well-known/assetlinks.json`:

```json
[
  {
    "relation": ["delegate_permission/common.handle_all_urls"],
    "target": {
      "namespace": "android_app",
      "package_name": "com.example.app",
      "sha256_cert_fingerprints": ["AA:BB:CC:..."]
    }
  }
]
```

Use the fingerprint of the key that signs what users install. With Play App Signing, that is the app signing key shown in the Play Console, not your upload key.

### iOS Universal Links

1. In Xcode, add the **Associated Domains** capability with `applinks:example.com`.
2. Host this file, with no extension and served as JSON, at `https://example.com/.well-known/apple-app-site-association`:

```json
{
  "applinks": {
    "details": [
      {
        "appIDs": ["TEAMID.com.example.app"],
        "components": [{ "/": "/product/*" }]
      }
    ]
  }
}
```

### Testing

```bash
adb shell am start -a android.intent.action.VIEW \
  -c android.intent.category.BROWSABLE \
  -d "https://example.com/product/42" com.example.app

xcrun simctl openurl booted "https://example.com/product/42"
```

Notes:

- Custom schemes (`myapp://product/42`) are simpler to set up but any app can claim the same scheme, and they do not fall back to a website. Prefer verified HTTPS links.
- Flutter handles incoming links itself and passes them to your router. If you use a plugin such as `app_links` to process links manually, turn off Flutter's default handler as that plugin's README describes, or links are handled twice.
- Treat link parameters as untrusted input. Validate IDs and never perform a destructive action directly from a link.

## S14. Authentication flows

The same structure works with any backend.

```dart
import 'package:flutter/foundation.dart';
import 'package:flutter_secure_storage/flutter_secure_storage.dart';

class TokenStore {
  static const _storage = FlutterSecureStorage();        // Keychain / Keystore

  Future<String?> readAccess() => _storage.read(key: 'access_token');
  Future<String?> readRefresh() => _storage.read(key: 'refresh_token');

  Future<void> save({required String access, required String refresh}) async {
    await _storage.write(key: 'access_token', value: access);
    await _storage.write(key: 'refresh_token', value: refresh);
  }

  Future<void> clear() => _storage.deleteAll();
}

enum AuthStatus { unknown, signedOut, signedIn }

class AuthController extends ChangeNotifier {
  AuthController({required AuthApi api, required TokenStore tokens})
      : _api = api,
        _tokens = tokens;

  final AuthApi _api;
  final TokenStore _tokens;

  AuthStatus _status = AuthStatus.unknown;
  AuthStatus get status => _status;

  /// Call once at startup, while the splash screen is showing.
  Future<void> restore() async {
    final refresh = await _tokens.readRefresh();
    _set(refresh == null ? AuthStatus.signedOut : AuthStatus.signedIn);
  }

  Future<void> signIn(String email, String password) async {
    final session = await _api.login(email, password);
    await _tokens.save(access: session.accessToken, refresh: session.refreshToken);
    _set(AuthStatus.signedIn);
  }

  /// Returns false, and signs the user out, if the session cannot be renewed.
  Future<bool> refresh() async {
    final refresh = await _tokens.readRefresh();
    if (refresh == null) return false;
    try {
      final session = await _api.refresh(refresh);
      await _tokens.save(access: session.accessToken, refresh: session.refreshToken);
      return true;
    } on Exception {
      await signOut();
      return false;
    }
  }

  Future<void> signOut() async {
    await _tokens.clear();
    _set(AuthStatus.signedOut);
  }

  void _set(AuthStatus value) {
    _status = value;
    notifyListeners();
  }
}
```

Wire it together:

- **Routing.** Pass the controller as `refreshListenable` to `GoRouter` and redirect on `status` ([F8](#f8-navigation-and-routing)). While it is `unknown`, show a splash route.
- **Requests.** Attach the access token and retry once after `refresh()` in an interceptor ([S10](#s10-data-tooling-with-freezed-dio-and-drift)).
- **Storage.** Tokens go in secure storage, never in `shared_preferences` or a plain file.
- **Sign-out.** Clear tokens, caches and any user data held in memory.

### OAuth and social sign-in

- Use the Authorization Code flow with PKCE in the **system browser**, not an embedded web view. `flutter_appauth` implements it for any OpenID Connect provider.
- Provider packages such as `google_sign_in` and `sign_in_with_apple` handle their own flows. Their setup steps differ per platform and change between major versions, so follow each README.
- Apple's review guidelines have requirements for apps that offer third-party sign-in. Read the current guideline 4.8 before submitting.

### Biometric unlock

```dart
import 'package:local_auth/local_auth.dart';

final _localAuth = LocalAuthentication();

Future<bool> unlockWithBiometrics() async {
  if (!await _localAuth.isDeviceSupported()) return false;
  try {
    return await _localAuth.authenticate(localizedReason: 'Unlock your vault');
  } on Exception {
    return false;
  }
}
```

iOS needs `NSFaceIDUsageDescription` in `Info.plist`. On Android, `MainActivity` must extend `FlutterFragmentActivity`. Biometrics confirm that the device owner is present; they do not replace server-side authentication.

## S15. Media and device features

### Picking images

```dart
import 'package:image_picker/image_picker.dart';

Future<String?> pickAvatar() async {
  final image = await ImagePicker().pickImage(
    source: ImageSource.gallery,          // or ImageSource.camera
    maxWidth: 1024,
    imageQuality: 85,
  );
  return image?.path;                     // null when the user cancels
}
```

### Camera preview and capture

```dart
import 'package:camera/camera.dart';
import 'package:material_ui/material_ui.dart';

class CameraScreen extends StatefulWidget {
  const CameraScreen({super.key, required this.onCapture});

  final ValueChanged<String> onCapture;

  @override
  State<CameraScreen> createState() => _CameraScreenState();
}

class _CameraScreenState extends State<CameraScreen> {
  CameraController? _controller;

  @override
  void initState() {
    super.initState();
    _init();
  }

  Future<void> _init() async {
    final cameras = await availableCameras();
    if (cameras.isEmpty) return;
    final controller = CameraController(
      cameras.first,
      ResolutionPreset.high,
      enableAudio: false,
    );
    await controller.initialize();
    if (!mounted) {
      await controller.dispose();
      return;
    }
    setState(() => _controller = controller);
  }

  @override
  void dispose() {
    _controller?.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    final controller = _controller;
    if (controller == null) {
      return const Center(child: CircularProgressIndicator());
    }
    return Stack(
      alignment: Alignment.bottomCenter,
      children: [
        CameraPreview(controller),
        Padding(
          padding: const EdgeInsets.all(24),
          child: IconButton.filled(
            icon: const Icon(Icons.camera_alt),
            tooltip: 'Take photo',
            onPressed: () async {
              final photo = await controller.takePicture();
              widget.onCapture(photo.path);
            },
          ),
        ),
      ],
    );
  }
}
```

For barcode and QR scanning, `mobile_scanner` wraps the camera and the platform's detection APIs.

### Video

```dart
import 'package:material_ui/material_ui.dart';
import 'package:video_player/video_player.dart';

class VideoCard extends StatefulWidget {
  const VideoCard({super.key, required this.url});

  final String url;

  @override
  State<VideoCard> createState() => _VideoCardState();
}

class _VideoCardState extends State<VideoCard> {
  late final VideoPlayerController _controller =
      VideoPlayerController.networkUrl(Uri.parse(widget.url));
  late final Future<void> _ready = _controller.initialize();

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return FutureBuilder<void>(
      future: _ready,
      builder: (context, snapshot) {
        if (snapshot.connectionState != ConnectionState.done) {
          return const AspectRatio(
            aspectRatio: 16 / 9,
            child: Center(child: CircularProgressIndicator()),
          );
        }
        return Stack(
          alignment: Alignment.center,
          children: [
            AspectRatio(
              aspectRatio: _controller.value.aspectRatio,
              child: VideoPlayer(_controller),
            ),
            ValueListenableBuilder<VideoPlayerValue>(
              valueListenable: _controller,
              builder: (context, value, _) => IconButton.filledTonal(
                icon: Icon(value.isPlaying ? Icons.pause : Icons.play_arrow),
                onPressed: () =>
                    value.isPlaying ? _controller.pause() : _controller.play(),
              ),
            ),
          ],
        );
      },
    );
  }
}
```

`chewie` adds standard playback controls on top of `video_player`. `media_kit` is an alternative with broader codec and desktop support.

### Audio

```dart
import 'package:just_audio/just_audio.dart';

final player = AudioPlayer();

Future<void> startEpisode(String url) async {
  await player.setUrl(url);
  player.play();                                   // completes when playback ends, so no await
}

// player.pause();
// await player.seek(const Duration(seconds: 30));
// player.positionStream.listen(updateProgressBar);
// await player.dispose();
```

For playback that continues in the background with lock-screen controls, add `audio_service`.

### Location

```dart
import 'package:geolocator/geolocator.dart';

Future<Position?> currentPosition() async {
  if (!await Geolocator.isLocationServiceEnabled()) return null;

  var permission = await Geolocator.checkPermission();
  if (permission == LocationPermission.denied) {
    permission = await Geolocator.requestPermission();
  }
  if (permission == LocationPermission.denied ||
      permission == LocationPermission.deniedForever) {
    return null;                                   // explain and link to settings
  }
  return Geolocator.getCurrentPosition();
}
```

### Maps

```dart
import 'package:google_maps_flutter/google_maps_flutter.dart';

GoogleMap(
  initialCameraPosition: const CameraPosition(
    target: LatLng(45.4642, 9.1900),
    zoom: 13,
  ),
  markers: {
    const Marker(
      markerId: MarkerId('duomo'),
      position: LatLng(45.4641, 9.1919),
      infoWindow: InfoWindow(title: 'Duomo di Milano'),
    ),
  },
  onMapCreated: (controller) => _mapController = controller,
)
```

Google Maps needs an API key in `AndroidManifest.xml` and in the iOS app delegate. `flutter_map` is a pure-Flutter alternative that renders OpenStreetMap and other tile sources without a key.

### Web content

```dart
import 'package:material_ui/material_ui.dart';
import 'package:webview_flutter/webview_flutter.dart';

class HelpCenter extends StatefulWidget {
  const HelpCenter({super.key});

  @override
  State<HelpCenter> createState() => _HelpCenterState();
}

class _HelpCenterState extends State<HelpCenter> {
  late final WebViewController _controller = WebViewController()
    ..setJavaScriptMode(JavaScriptMode.unrestricted)
    ..setNavigationDelegate(
      NavigationDelegate(
        onNavigationRequest: (request) =>
            request.url.startsWith('https://example.com/')
                ? NavigationDecision.navigate
                : NavigationDecision.prevent,      // keep users on your domain
      ),
    )
    ..loadRequest(Uri.parse('https://example.com/help'));

  @override
  Widget build(BuildContext context) => WebViewWidget(controller: _controller);
}
```

To open a link in the user's browser instead: `launchUrl(Uri.parse(url), mode: LaunchMode.externalApplication)` from `url_launcher`.

### More device plugins

| Feature | Package |
|---|---|
| Share sheet | `share_plus` |
| File picker | `file_picker`, `file_selector` |
| Sensors (accelerometer, gyroscope) | `sensors_plus` |
| Bluetooth LE | `flutter_blue_plus` |
| NFC | `nfc_manager` |
| Contacts, calendar | `flutter_contacts`, `device_calendar` |
| Haptics | `HapticFeedback` in `package:flutter/services.dart` |
| Speech | `speech_to_text`, `flutter_tts` |
| Battery, connectivity, device info | `battery_plus`, `connectivity_plus`, `device_info_plus` |
| On-device machine learning | `google_mlkit_*` packages, `tflite_flutter` |

## S16. In-app purchases and ads

### In-app purchases

```dart
import 'dart:async';

import 'package:in_app_purchase/in_app_purchase.dart';

class PurchaseService {
  PurchaseService({required this.verifyOnServer, required this.unlock});

  /// Sends the receipt to your backend, which validates it with the store.
  final Future<bool> Function(String receipt) verifyOnServer;
  final Future<void> Function(String productId) unlock;

  final _iap = InAppPurchase.instance;
  StreamSubscription<List<PurchaseDetails>>? _subscription;

  Future<List<ProductDetails>> start(Set<String> productIds) async {
    _subscription = _iap.purchaseStream.listen(_onPurchases);   // listen before anything else
    if (!await _iap.isAvailable()) return const [];
    final response = await _iap.queryProductDetails(productIds);
    return response.productDetails;                             // titles and localized prices
  }

  Future<void> buy(ProductDetails product) =>
      _iap.buyNonConsumable(purchaseParam: PurchaseParam(productDetails: product));

  Future<void> restore() => _iap.restorePurchases();

  Future<void> _onPurchases(List<PurchaseDetails> purchases) async {
    for (final purchase in purchases) {
      if (purchase.status == PurchaseStatus.purchased ||
          purchase.status == PurchaseStatus.restored) {
        final receipt = purchase.verificationData.serverVerificationData;
        if (await verifyOnServer(receipt)) {
          await unlock(purchase.productID);
        }
      }
      if (purchase.pendingCompletePurchase) {
        await _iap.completePurchase(purchase);     // or the store refunds it
      }
    }
  }

  void dispose() => _subscription?.cancel();
}
```

Rules that matter:

- Create the products in App Store Connect and the Play Console first. Product IDs must match exactly.
- Verify every purchase on your server. A purchase validated only on the device can be faked.
- Provide a **Restore purchases** button. Apple requires it.
- Use `buyConsumable` for things bought repeatedly (coins) and `buyNonConsumable` for permanent unlocks and subscriptions.
- Both stores require their own billing for digital goods in most regions, with fees. Check the current policies for your markets.
- Subscription logic (renewals, grace periods, upgrades, cross-platform entitlements) is intricate. Services such as RevenueCat (`purchases_flutter`) handle it for you.

### Ads

```dart
import 'package:google_mobile_ads/google_mobile_ads.dart';
import 'package:material_ui/material_ui.dart';

// Once at startup: await MobileAds.instance.initialize();

class BannerSlot extends StatefulWidget {
  const BannerSlot({super.key, required this.adUnitId});

  final String adUnitId;

  @override
  State<BannerSlot> createState() => _BannerSlotState();
}

class _BannerSlotState extends State<BannerSlot> {
  BannerAd? _ad;

  @override
  void initState() {
    super.initState();
    BannerAd(
      adUnitId: widget.adUnitId,
      size: AdSize.banner,
      request: const AdRequest(),
      listener: BannerAdListener(
        onAdLoaded: (ad) {
          if (mounted) setState(() => _ad = ad as BannerAd);
        },
        onAdFailedToLoad: (ad, error) => ad.dispose(),
      ),
    ).load();
  }

  @override
  void dispose() {
    _ad?.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    final ad = _ad;
    if (ad == null) return const SizedBox.shrink();
    return SizedBox(
      width: ad.size.width.toDouble(),
      height: ad.size.height.toDouble(),
      child: AdWidget(ad: ad),
    );
  }
}
```

Use Google's published test ad unit IDs during development; clicking your own live ads can get the account suspended. Collect consent where the law requires it (the package includes the User Messaging Platform SDK), and on iOS request App Tracking Transparency permission before personalized ads.

## S17. Security hardening

Start from one assumption: **the device and the app binary are in the attacker's hands.** Anything shipped in the app can be read, and anything the app does can be imitated. Real protection lives on your server.

### Protecting data

| Data | Do | Avoid |
|---|---|---|
| Tokens, keys issued to the user | `flutter_secure_storage` | `shared_preferences`, plain files |
| API secrets, signing keys | Keep on your server | Hard-coding or `--dart-define` |
| Sensitive local database | Encrypt it (`sqlcipher_flutter_libs` with drift, or an encrypted store) | Plaintext SQLite for health or financial data |
| Logs | Strip tokens and personal data | Logging request bodies in release |
| Backups | Set `android:allowBackup="false"` or exclude sensitive files | Letting tokens ride along in cloud backups |

### Protecting traffic

- Use HTTPS everywhere. Keep cleartext traffic disabled (the default on modern Android and iOS).
- Validate everything on the server. Client-side validation is for user experience only.
- Consider **certificate pinning** for high-risk apps, so a compromised or user-installed certificate authority cannot intercept traffic:

```dart
import 'dart:io';

import 'package:flutter/services.dart';
import 'package:http/http.dart' as http;
import 'package:http/io_client.dart';

Future<http.Client> createPinnedClient() async {
  final certificate = await rootBundle.load('assets/certs/api_ca.pem');
  final context = SecurityContext(withTrustedRoots: false)     // trust nothing by default
    ..setTrustedCertificatesBytes(certificate.buffer.asUint8List());
  return IOClient(HttpClient(context: context));
}
```

Pin the issuing CA or an intermediate rather than the leaf certificate, ship a backup pin, and plan the rotation before the certificate expires. A bad pin locks every user out until they update. Pinning does not apply on the web.

### Protecting the app

```bash
flutter build appbundle --obfuscate --split-debug-info=build/symbols
```

- **Obfuscation** renames symbols. It slows reverse engineering; it does not hide strings or logic.
- **Attestation.** `firebase_app_check` (Play Integrity on Android, App Attest on iOS) lets your backend reject requests that do not come from a genuine build of your app.
- **Root and jailbreak detection** packages give a signal you can report to your server. A determined attacker can bypass them, so do not treat the result as proof.
- **Screen capture.** For screens showing sensitive data on Android, set `FLAG_SECURE` in `MainActivity`:

```kotlin
import android.os.Bundle
import android.view.WindowManager
import io.flutter.embedding.android.FlutterActivity

class MainActivity : FlutterActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        window.addFlags(WindowManager.LayoutParams.FLAG_SECURE)
    }
}
```

- **Web views.** Enable JavaScript only when needed, restrict navigation to your own domains, and never expose a JavaScript channel to untrusted pages.
- **Deep links and platform channels.** Treat their inputs as untrusted.
- **Dependencies.** Every plugin runs with your app's permissions. Prefer verified publishers, keep `pubspec.lock` committed, and update regularly.
- **Permissions.** Request the minimum, at the moment of use.

The OWASP Mobile Application Security Verification Standard (MASVS) is a good checklist for a formal review.

## S18. Platform views and add-to-app

### Platform views

A platform view embeds a native UI component inside the Flutter widget tree. Use it for things Flutter cannot draw itself, such as a native map or ad view.

Dart:

```dart
import 'package:flutter/foundation.dart';
import 'package:flutter/services.dart';
import 'package:flutter/widgets.dart';

class NativeLabel extends StatelessWidget {
  const NativeLabel({super.key, required this.text});

  final String text;

  @override
  Widget build(BuildContext context) {
    const viewType = 'native-label';
    final params = <String, dynamic>{'text': text};

    return switch (defaultTargetPlatform) {
      TargetPlatform.android => AndroidView(
          viewType: viewType,
          creationParams: params,
          creationParamsCodec: const StandardMessageCodec(),
        ),
      TargetPlatform.iOS => UiKitView(
          viewType: viewType,
          creationParams: params,
          creationParamsCodec: const StandardMessageCodec(),
        ),
      _ => Text(text),                      // fallback elsewhere
    };
  }
}
```

Android:

```kotlin
import android.content.Context
import android.view.View
import android.widget.TextView
import io.flutter.plugin.common.StandardMessageCodec
import io.flutter.plugin.platform.PlatformView
import io.flutter.plugin.platform.PlatformViewFactory

class NativeLabel(context: Context, params: Map<String, Any?>?) : PlatformView {
    private val textView = TextView(context).apply {
        text = params?.get("text") as? String ?: ""
    }

    override fun getView(): View = textView
    override fun dispose() {}
}

class NativeLabelFactory : PlatformViewFactory(StandardMessageCodec.INSTANCE) {
    @Suppress("UNCHECKED_CAST")
    override fun create(context: Context, viewId: Int, args: Any?): PlatformView =
        NativeLabel(context, args as Map<String, Any?>?)
}

// In MainActivity.configureFlutterEngine:
// flutterEngine.platformViewsController.registry
//     .registerViewFactory("native-label", NativeLabelFactory())
```

iOS:

```swift
import Flutter
import UIKit

class NativeLabel: NSObject, FlutterPlatformView {
  private let label = UILabel()

  init(frame: CGRect, args: Any?) {
    super.init()
    label.frame = frame
    label.text = (args as? [String: Any])?["text"] as? String
  }

  func view() -> UIView { label }
}

class NativeLabelFactory: NSObject, FlutterPlatformViewFactory {
  func create(withFrame frame: CGRect, viewIdentifier viewId: Int64,
              arguments args: Any?) -> FlutterPlatformView {
    NativeLabel(frame: frame, args: args)
  }

  func createArgsCodec() -> FlutterMessageCodec & NSObjectProtocol {
    FlutterStandardMessageCodec.sharedInstance()
  }
}

// Register with a plugin registrar:
// registrar.register(NativeLabelFactory(), withId: "native-label")
```

Platform views cost more than ordinary widgets: they add composition work, and effects such as clipping and opacity over them are expensive. Use as few as possible and avoid animating them. On the web, `HtmlElementView` embeds a DOM element the same way; macOS has `AppKitView`.

### Add-to-app

You can add Flutter screens to an existing native app instead of rewriting it.

```bash
flutter create -t module --org com.example flutter_module
```

Android: include the module in the host project's Gradle settings, then warm up an engine once and launch screens with it:

```kotlin
import android.app.Application
import io.flutter.embedding.android.FlutterActivity
import io.flutter.embedding.engine.FlutterEngine
import io.flutter.embedding.engine.FlutterEngineCache
import io.flutter.embedding.engine.dart.DartExecutor

class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        val engine = FlutterEngine(this)
        engine.dartExecutor.executeDartEntrypoint(
            DartExecutor.DartEntrypoint.createDefault()
        )
        FlutterEngineCache.getInstance().put("main_engine", engine)
    }
}

// From any Activity:
// startActivity(FlutterActivity.withCachedEngine("main_engine").build(this))
```

iOS: embed the module's frameworks (Swift Package Manager is the current path), then:

```swift
import Flutter
import FlutterPluginRegistrant

let engine = FlutterEngine(name: "main_engine")
engine.run()
GeneratedPluginRegistrant.register(with: engine)

// From a view controller:
let flutterScreen = FlutterViewController(engine: engine, nibName: nil, bundle: nil)
present(flutterScreen, animated: true)
```

Guidance:

- Pre-warm the engine. Creating one on demand causes a visible delay on the first Flutter screen.
- Define the native-to-Flutter boundary with Pigeon ([F19](#f19-platform-integration)) so both sides stay in sync.
- `FlutterEngineGroup` runs several Flutter instances that share memory, for apps that show multiple Flutter views.
- On the web, Flutter can render into a specific host element of an existing page instead of taking over the whole document.

## S19. iOS flavors and store submission

### iOS flavors

Android flavors are in [F25](#f25-configuration-flavors-and-release). The iOS equivalent is done in Xcode:

1. **Schemes.** Create one scheme per flavor, named exactly like the flavor (`dev`, `prod`), and mark each as shared.
2. **Build configurations.** Duplicate the three defaults for each flavor: `Debug-dev`, `Profile-dev`, `Release-dev`, `Debug-prod`, and so on. Assign them in each scheme's Run, Profile and Archive actions.
3. **Per-configuration settings.** In Build Settings, set a different **Product Bundle Identifier** per configuration (`com.example.app.dev`), and add a user-defined setting such as `APP_DISPLAY_NAME`. Reference it in `Info.plist` as `$(APP_DISPLAY_NAME)`.
4. **Icons.** Add an asset catalog icon set per flavor and select it with the **Primary App Icon Set Name** setting.
5. **Service files.** Keep one `GoogleService-Info.plist` per flavor and copy the right one in a build phase script.

```bash
flutter run --flavor dev
flutter build ipa --flavor prod
```

Dart code can read the active flavor:

```dart
import 'package:flutter/services.dart' show appFlavor;

final isDev = appFlavor == 'dev';
```

Flutter also documents flavors for macOS, Windows and Linux.

### Google Play

1. Create the app in the Play Console and complete **App content**: privacy policy, data safety form, content rating, target audience, ads declaration.
2. Enroll in Play App Signing and upload the `.aab`.
3. Release to **internal testing**, then closed or open testing. New personal developer accounts must run a closed test with a minimum number of testers before production access; check the current requirement.
4. Prepare the store listing: title, short and full descriptions, icon, feature graphic, phone and tablet screenshots.
5. Promote to production with a **staged rollout** (for example 10%, then 50%, then 100%) and watch crash and ANR rates in Android vitals.

Play requires new apps and updates to target a recent API level, and raises it every year. The value comes from your Flutter SDK's defaults, so keeping Flutter updated usually covers it.

### App Store

1. Register the bundle ID, create the app in App Store Connect, and fill in **App Privacy** (the nutrition labels).
2. Upload a build ([F25](#f25-configuration-flavors-and-release)) and answer the export compliance question.
3. Test with **TestFlight**: internal testers immediately, external testers after a short beta review.
4. Prepare the listing: name, subtitle, keywords, description, screenshots for the required device sizes, support URL, privacy policy URL.
5. Provide review notes and a demo account if the app needs sign-in, then submit. Choose manual release or phased release.

Frequent reasons for rejection:

- Crashes or broken flows during review, often because the reviewer could not sign in.
- Missing or vague permission purpose strings.
- Digital goods sold without in-app purchase, or no way to restore purchases.
- No account deletion inside the app when the app supports account creation.
- Placeholder content, or an app that is only a wrapped website.
- A privacy label that does not match what the app and its SDKs collect. Third-party SDKs must ship a privacy manifest.

### After release

- `in_app_review` shows the native rating prompt. Ask after a positive moment, rarely.
- `in_app_update` (Android) and `upgrader` prompt users on old versions.
- Keep a server-controlled minimum supported version so you can retire broken builds.

## S20. Games, Flutter GPU and 3D

### 2D games with Flame

Flame adds a game loop, a component system, sprites, collision detection, input and audio on top of Flutter.

```dart
import 'package:flame/components.dart';
import 'package:flame/events.dart';
import 'package:flame/game.dart';
import 'package:flutter/widgets.dart';

void main() => runApp(GameWidget(game: BounceGame()));

class BounceGame extends FlameGame with TapCallbacks {
  late final Ball ball;

  @override
  Future<void> onLoad() async {
    ball = Ball()..position = size / 2;
    add(ball);
  }

  @override
  void onTapDown(TapDownEvent event) => ball.kick();
}

class Ball extends CircleComponent with HasGameReference<BounceGame> {
  Ball() : super(radius: 20, anchor: Anchor.center);

  static const gravity = 900.0;                // pixels per second squared
  final Vector2 velocity = Vector2(160, 0);

  void kick() => velocity.y = -520;

  @override
  void update(double dt) {                     // dt: seconds since the last frame
    super.update(dt);
    velocity.y += gravity * dt;
    position += velocity * dt;

    final bounds = game.size;
    if (position.x < radius) {
      position.x = radius;
      velocity.x = -velocity.x;
    } else if (position.x > bounds.x - radius) {
      position.x = bounds.x - radius;
      velocity.x = -velocity.x;
    }
    if (position.y > bounds.y - radius) {
      position.y = bounds.y - radius;
      velocity.y = -velocity.y * 0.7;          // lose energy on each bounce
    }
  }
}
```

| Need | Flame feature |
|---|---|
| Images and animation | `SpriteComponent`, `SpriteAnimationComponent` |
| Collisions | `HasCollisionDetection` on the game, `CollisionCallbacks` and hitboxes on components |
| Camera and world | `CameraComponent`, `World` |
| Flutter UI over the game (menus, HUD) | `GameWidget(overlayBuilderMap: ...)` |
| Effects and particles | `MoveEffect`, `ScaleEffect`, `ParticleSystemComponent` |
| Physics | `flame_forge2d` |
| Tile maps | `flame_tiled` |
| Sound | `flame_audio` |

For simple animated toys you do not need an engine: a `Ticker` or an `AnimationController` driving a `CustomPainter` is enough. The Flutter Casual Games Toolkit has templates with ads, purchases, leaderboards and audio already wired.

### Flutter GPU and 3D

- **Fragment shaders** ([F15](#f15-custom-painting-render-objects-and-shaders)) are the stable way to run custom GPU code for 2D effects.
- **Flutter GPU** (`flutter_gpu`) is a low-level API on top of Impeller for building custom renderers in Dart: your own render passes, vertex buffers and shaders. It is experimental and its API is still changing.
- **flutter_scene** is an experimental 3D scene package built on Flutter GPU, for importing and rendering 3D models.
- For production 3D today, the usual choices are embedding a native engine in a platform view (for example Unity through a community plugin) or showing a model in a web-based viewer.

Treat Flutter as a strong 2D UI and casual-game toolkit. Demanding 3D games still belong in a game engine.

## S21. Home-screen widgets, wearables, TV and embedded

### Home-screen widgets

A home-screen widget is drawn by the operating system, outside your app's process, so its UI is written natively (SwiftUI with WidgetKit on iOS, Jetpack Glance or XML layouts on Android). The `home_widget` package shares data with it and triggers refreshes:

```dart
import 'package:home_widget/home_widget.dart';

Future<void> updateTasksWidget(int dueToday) async {
  await HomeWidget.setAppGroupId('group.com.example.app');        // iOS App Group
  await HomeWidget.saveWidgetData<String>('headline', '$dueToday tasks due today');
  await HomeWidget.updateWidget(
    androidName: 'TasksWidgetProvider',
    iOSName: 'TasksWidget',
  );
}
```

The native widget reads `headline` from shared storage (`UserDefaults(suiteName:)` on iOS, `SharedPreferences` on Android). The package can also render a Flutter widget to an image for the native side to display. iOS Live Activities and Android lock-screen content follow the same split: native UI, data pushed from Dart.

### Wearables

- **Wear OS** runs Flutter because it is Android. Design for a small round screen, keep interactions to a few seconds, support ambient mode, and expect tighter memory and battery limits.
- **watchOS** has no Flutter runtime. Build the watch app natively in SwiftUI and exchange data with the Flutter iPhone app through WatchConnectivity (the `watch_connectivity` package wraps it).

### TV

- **Android TV and Google TV** run Flutter apps. Declare the leanback launcher category and banner in the manifest, and make every screen usable with a D-pad: visible focus, logical traversal order ([S3](#s3-focus-text-selection-and-clipboard)), no touch-only gestures.
- **tvOS** is not an official Flutter target. Community-maintained engine forks exist.

### Embedded and automotive

Flutter's engine exposes an embedder API in C, so it can be hosted on custom hardware. Community and vendor embedders run it on embedded Linux (Wayland, DRM/KMS) for kiosks, appliances and in-vehicle displays, and Android Automotive OS runs Flutter as an Android app. These targets sit outside the official support matrix: you take responsibility for the embedder, input handling and updates.

## S22. Server-side Dart and command-line apps

### A command-line tool

```bash
dart create -t console line_counter
dart pub add args
```

```dart
// bin/line_counter.dart
import 'dart:io';

import 'package:args/args.dart';

void main(List<String> arguments) {
  final parser = ArgParser()
    ..addOption('ext', abbr: 'e', defaultsTo: 'dart', help: 'File extension to count.')
    ..addFlag('verbose', abbr: 'v', negatable: false, help: 'Print each file.')
    ..addFlag('help', abbr: 'h', negatable: false, help: 'Show usage.');

  final ArgResults args;
  try {
    args = parser.parse(arguments);
  } on FormatException catch (e) {
    stderr.writeln('${e.message}\n\n${parser.usage}');
    exitCode = 64;                                   // conventional "usage error"
    return;
  }

  if (args.flag('help')) {
    print('Usage: line_counter [options] [directory]\n\n${parser.usage}');
    return;
  }

  final root = Directory(args.rest.isEmpty ? '.' : args.rest.first);
  final extension = '.${args.option('ext')}';
  var total = 0;

  for (final entity in root.listSync(recursive: true)) {
    if (entity is File && entity.path.endsWith(extension)) {
      final lines = entity.readAsLinesSync().length;
      total += lines;
      if (args.flag('verbose')) print('$lines\t${entity.path}');
    }
  }

  print('$total lines in $extension files');
}
```

```bash
dart run bin/line_counter.dart -v lib
dart compile exe bin/line_counter.dart -o line_counter     # ship one binary
```

Useful pieces of `dart:io` for tools:

```dart
final name = stdin.readLineSync();                          // read input
final home = Platform.environment['HOME'];                  // environment variables
final result = await Process.run('git', ['status', '--short']);
print(result.stdout);
exit(result.exitCode);                                      // end immediately with a code
```

For tools with subcommands, use `CommandRunner` from `package:args`. To publish a tool, list it under `executables:` in `pubspec.yaml`; users install it with `dart pub global activate` or `dart install`.

### An HTTP server with shelf

```bash
dart create -t server-shelf todo_server      # or add shelf and shelf_router by hand
```

```dart
// bin/server.dart
import 'dart:convert';
import 'dart:io';

import 'package:shelf/shelf.dart';
import 'package:shelf/shelf_io.dart' as io;
import 'package:shelf_router/shelf_router.dart';

final _todos = <Map<String, Object?>>[];

Response _json(Object? body, {int status = 200}) => Response(
      status,
      body: jsonEncode(body),
      headers: {'content-type': 'application/json'},
    );

Middleware requireApiKey(String key) => (Handler inner) => (Request request) {
      if (request.headers['x-api-key'] != key) {
        return _json({'error': 'unauthorized'}, status: 401);
      }
      return inner(request);
    };

Future<void> main() async {
  final router = Router()
    ..get('/health', (Request request) => Response.ok('ok'))
    ..get('/todos', (Request request) => _json(_todos))
    ..get('/todos/<id|[0-9]+>', (Request request, String id) {
      final index = int.parse(id);
      return index < _todos.length
          ? _json(_todos[index])
          : _json({'error': 'not found'}, status: 404);
    })
    ..post('/todos', (Request request) async {
      final body = jsonDecode(await request.readAsString());
      if (body case {'title': final String title} when title.isNotEmpty) {
        final todo = {'id': _todos.length, 'title': title, 'done': false};
        _todos.add(todo);
        return _json(todo, status: 201);
      }
      return _json({'error': 'title is required'}, status: 400);
    });

  final handler = const Pipeline()
      .addMiddleware(logRequests())
      .addMiddleware(requireApiKey(Platform.environment['API_KEY'] ?? 'dev-key'))
      .addHandler(router.call);

  final port = int.parse(Platform.environment['PORT'] ?? '8080');
  final server = await io.serve(handler, InternetAddress.anyIPv4, port);
  print('Listening on http://${server.address.host}:${server.port}');
}
```

Without any package, `dart:io` is enough for a minimal server:

```dart
import 'dart:io';

Future<void> main() async {
  final server = await HttpServer.bind(InternetAddress.loopbackIPv4, 8080);
  await for (final request in server) {
    request.response
      ..headers.contentType = ContentType.text
      ..write('Hello from ${request.uri.path}');
    await request.response.close();
  }
}
```

### Deploying

```dockerfile
FROM dart:stable AS build
WORKDIR /app
COPY pubspec.* ./
RUN dart pub get
COPY . .
RUN dart compile exe bin/server.dart -o bin/server

FROM scratch
COPY --from=build /runtime/ /
COPY --from=build /app/bin/server /app/bin/
EXPOSE 8080
CMD ["/app/bin/server"]
```

The result is a small image that starts in milliseconds, which suits container platforms and serverless hosts.

Going further:

- **Frameworks.** `dart_frog` (file-based routing, minimal), `serverpod` (full stack with ORM, auth and generated client code).
- **Databases.** `postgres`, `mysql_client`, `mongo_dart`, `redis`; `drift` also runs on the server.
- **Shared code.** Put models and validation in a package inside a pub workspace ([D16](#d16-libraries-packages-and-pub)) and depend on it from both the app and the server. One language end to end is the main reason to choose Dart on the backend.
- **Concurrency.** A Dart server handles many connections on one isolate. To use several cores, start one isolate per core, each calling `HttpServer.bind(..., shared: true)`.

## S23. FFI memory management and build hooks

[D19](#d19-advanced-dart) introduced `dart:ffi`. This chapter builds a small native library with a build hook and handles memory correctly.

### The native code

```c
// src/native_text.c
#include <stdint.h>
#include <stdlib.h>
#include <string.h>

int32_t add(int32_t a, int32_t b) { return a + b; }

// Returns a newly allocated string. The caller must release it with free_string.
char* greet(const char* name) {
  const char* prefix = "Hello, ";
  char* out = malloc(strlen(prefix) + strlen(name) + 1);
  strcpy(out, prefix);
  strcat(out, name);
  return out;
}

void free_string(char* text) { free(text); }
```

### The build hook

```bash
dart pub add hooks code_assets native_toolchain_c ffi
```

```dart
// hook/build.dart
import 'package:hooks/hooks.dart';
import 'package:native_toolchain_c/native_toolchain_c.dart';

void main(List<String> args) async {
  await build(args, (input, output) async {
    final packageName = input.packageName;            // here: native_text
    final builder = CBuilder.library(
      name: packageName,
      assetName: '$packageName.dart',                 // binds to lib/native_text.dart
      sources: ['src/$packageName.c'],
    );
    await builder.run(input: input, output: output);
  });
}
```

`dart run`, `dart test`, `dart build` and `flutter build` run the hook automatically, compile the C code for the target platform and bundle the library. There is no CMake, Gradle or Xcode configuration to maintain.

### The bindings

```dart
// lib/native_text.dart
import 'dart:ffi';

import 'package:ffi/ffi.dart';

@Native<Int32 Function(Int32, Int32)>()
external int add(int a, int b);

@Native<Pointer<Utf8> Function(Pointer<Utf8>)>(symbol: 'greet')
external Pointer<Utf8> _greet(Pointer<Utf8> name);

@Native<Void Function(Pointer<Utf8>)>(symbol: 'free_string')
external void _freeString(Pointer<Utf8> text);

String greet(String name) => using((arena) {
      final nativeName = name.toNativeUtf8(allocator: arena);   // freed when the arena closes
      final result = _greet(nativeName);
      try {
        return result.toDartString();                           // copy into a Dart String
      } finally {
        _freeString(result);                                    // native code allocated it
      }
    });
```

### Memory rules

Dart's garbage collector does not manage native memory. Every allocation needs exactly one matching free.

| Situation | Tool |
|---|---|
| Temporary allocations inside one call | `using((arena) { ... })` frees everything when the block ends |
| One allocation you free yourself | `calloc<T>()` / `malloc<T>()`, then `calloc.free(pointer)` |
| Memory the native library allocated | Call the library's own free function, never Dart's allocator |
| Native resource owned by a Dart object | `NativeFinalizer` runs a native free function when the object is collected |
| Dart strings | `toNativeUtf8()` to pass in, `toDartString()` to copy out |

Structs map to Dart classes:

```dart
import 'dart:ffi';

import 'package:ffi/ffi.dart';

final class Vec2 extends Struct {
  @Double()
  external double x;

  @Double()
  external double y;
}

void example() {
  final point = calloc<Vec2>();          // zero-initialized native memory
  point.ref
    ..x = 3
    ..y = 4;
  // pass `point` to a native function taking Vec2*
  calloc.free(point);                    // using `point` after this line is a bug
}
```

More to know:

- **Callbacks.** `NativeCallable.listener` wraps a Dart function so native code can call it from any thread; `NativeCallable.isolateLocal` is for synchronous callbacks on the same thread. Call `close()` when finished.
- **Blocking.** A native call blocks its isolate. Run long calls on a helper isolate ([D15](#d15-isolates-and-concurrency)).
- **Leaf calls.** Mark short, non-blocking functions `isLeaf: true` in `@Native` for less call overhead.
- **Generated bindings.** For real libraries, generate bindings from headers with `ffigen` instead of writing them by hand, and from Java or Kotlin APIs with `jnigen`.
- **Tree shaking.** A link hook (`hook/link.dart`) can drop native symbols your app never calls.

## S24. Remaining Dart corners

### Characters and grapheme clusters

A `String` is a sequence of UTF-16 code units. What a user sees as one character can be several of them:

```dart
import 'package:characters/characters.dart';

void main() {
  const family = '👨‍👩‍👧';

  print(family.length);               // 8: UTF-16 code units
  print(family.runes.length);         // 5: Unicode code points
  print(family.characters.length);    // 1: what the user sees

  const name = 'Zoë 👋🏽 Müller';
  print(name.characters.take(5));     // Zoë 👋🏽  (never splits an emoji)
  print(name.characters.last);        // r
}
```

Use `characters` whenever you truncate, reverse or count text typed by users. Flutter re-exports it, so `.characters` is available without an extra import in widget code.

### Weak references, finalizers and Expando

```dart
import 'dart:typed_data';

class ThumbnailCache {
  final _entries = <String, WeakReference<Uint8List>>{};

  void put(String key, Uint8List bytes) => _entries[key] = WeakReference(bytes);

  Uint8List? get(String key) => _entries[key]?.target;   // null once collected
}

class Connection {
  Connection(this.handle) {
    _finalizer.attach(this, handle, detach: this);
  }

  final int handle;

  static final _finalizer = Finalizer<int>((handle) {
    releaseHandle(handle);                 // safety net if close() was never called
  });

  void close() {
    _finalizer.detach(this);
    releaseHandle(handle);
  }
}

final _notes = Expando<String>('notes');   // attach data to objects you do not own

void tag(Object target, String note) => _notes[target] = note;
String? noteFor(Object target) => _notes[target];
```

A finalizer may run late or, if the program exits first, not at all. Always provide an explicit `close()` or `dispose()` and treat the finalizer as a backup.

### noSuchMethod

A class can intercept calls to members it does not define. Mocking libraries are built on this:

```dart
class CallRecorder {
  final calls = <Symbol>[];

  @override
  dynamic noSuchMethod(Invocation invocation) {
    calls.add(invocation.memberName);
    return null;
  }
}

void main() {
  final dynamic recorder = CallRecorder();
  recorder.save('report.txt');             // no such method: recorded instead of failing
  recorder.close();
  print((recorder as CallRecorder).calls); // [Symbol("save"), Symbol("close")]
}
```

It only triggers through `dynamic`, or when a class `implements` an interface without defining all of its members, as in `class MockApi extends Mock implements Api {}`.

### Documentation comments

```dart
/// A shopping cart that holds [Item]s and computes a [total].
///
/// Prices use the currency passed to the constructor.
///
/// ```dart
/// final cart = Cart(currency: 'EUR')..add(const Item('Pen', 1.5));
/// print(cart.total); // 1.5
/// ```
///
/// Throws an [ArgumentError] if [currency] is empty.
class Cart {
  // ...
}
```

- Use `///`, start with a one-sentence summary, then a blank line and details.
- Put identifiers in square brackets to link them.
- `dart doc` generates an HTML site in `doc/api`. pub.dev runs it for every published package.

### Labels

```dart
bool contains(List<List<int>> grid, int target) {
  var found = false;
  search:
  for (final row in grid) {
    for (final cell in row) {
      if (cell == target) {
        found = true;
        break search;            // leaves both loops
      }
    }
  }
  return found;
}
```

`continue label;` jumps to the next iteration of an outer loop. Labels are rare; extracting a function with an early `return` is usually clearer.

### Binary data

```dart
import 'dart:typed_data';

void main() {
  final bytes = Uint8List.fromList([0x01, 0x02, 0x03, 0x04]);
  final view = ByteData.sublistView(bytes);

  print(view.getUint16(0, Endian.big));       // 258       (0x0102)
  print(view.getUint32(0, Endian.little));    // 67305985  (0x04030201)

  final builder = BytesBuilder()
    ..addByte(0xFF)
    ..add(bytes);
  print(builder.toBytes().length);            // 5
}
```

Typed lists (`Uint8List`, `Int32List`, `Float64List`) store numbers compactly and are what files, sockets, images and FFI use.

### Deferred loading

```dart
import 'reports.dart' deferred as reports;

Future<void> openReports() async {
  await reports.loadLibrary();       // downloads the code on first use (web)
  reports.showDashboard();
}
```

On the web this splits the compiled output so rarely used features are fetched on demand.

### Smaller items

- **`external`** declares a member whose body is provided elsewhere: by FFI (`@Native`), JS interop (`@JS`) or the SDK itself.
- **`Symbol`** (`#name`) is an opaque identifier used by `noSuchMethod` and zones. Application code rarely needs it.
- **`covariant`** on a parameter lets a subclass narrow its type, moving the check to runtime.
- **`@pragma('vm:entry-point')`** keeps a function in the binary when it is called only from native code, as with background isolate callbacks.
- **`@pragma('vm:prefer-inline')`** and **`@pragma('vm:never-inline')`** are optimization hints for hot code; measure before using them.
- **Operator precedence** follows the C family, with cascades (`..`) and assignment binding loosest. When in doubt, add parentheses.
- **Benchmarking.** Use `package:benchmark_harness`, compiled ahead of time (`dart compile exe`). JIT timings from `dart run` are misleading.
- **`dart:mirrors`** is deprecated and unavailable in Flutter and AOT builds. Use code generation instead.
