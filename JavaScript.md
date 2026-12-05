# The Complete JavaScript Guide

> The language from first principles to the modern platform — how it actually evaluates, and why.

---

## Table of Contents

1. [What JavaScript Is](#1-what-javascript-is)
2. [Setting Up Your Environment](#2-setting-up-your-environment)
3. [Syntax Fundamentals](#3-syntax-fundamentals)
4. [Values & Types](#4-values--types)
5. [Variables & Scope](#5-variables--scope)
6. [Type Coercion & Equality](#6-type-coercion--equality)
7. [Control Flow](#7-control-flow)
8. [Functions](#8-functions)
9. [Closures](#9-closures)
10. [`this` & Binding](#10-this--binding)
11. [Objects](#11-objects)
12. [Arrays](#12-arrays)
13. [Destructuring](#13-destructuring)
14. [Spread, Rest & Copying](#14-spread-rest--copying)
15. [Template Literals & Tagged Templates](#15-template-literals--tagged-templates)
16. [Iterators & Generators](#16-iterators--generators)
17. [Symbols](#17-symbols)
18. [Modules](#18-modules)
19. [The Event Loop](#19-the-event-loop)
20. [Promises](#20-promises)
21. [async / await](#21-async--await)
22. [Error Handling](#22-error-handling)
23. [Classes](#23-classes)
24. [Prototypes & Inheritance](#24-prototypes--inheritance)
25. [Regular Expressions](#25-regular-expressions)
26. [Working with Data](#26-working-with-data)
27. [The DOM](#27-the-dom)
28. [Events](#28-events)
29. [Networking with fetch](#29-networking-with-fetch)
30. [Browser APIs](#30-browser-apis)
31. [Performance](#31-performance)
32. [Security](#32-security)
33. [Testing & Tooling](#33-testing--tooling)
34. [Common Mistakes & Anti-Patterns](#34-common-mistakes--anti-patterns)
35. [Cheat Sheet](#35-cheat-sheet)
36. [Further Reading](#36-further-reading)

---

## 1. What JavaScript Is

JavaScript is a **dynamically typed, prototype-based, multi-paradigm** programming language. It started as a scripting language for web pages and grew into one of the most widely deployed languages in the world.

### 1.1 The three things JavaScript *is*

```
1. A high-level, garbage-collected language
2. A dynamically typed language  → values have types, variables don't
3. A prototype-based language    → behaviour comes from objects delegating to objects
```

Almost every JavaScript "weirdness" comes from one of those three facts.

### 1.2 The mental model that makes JavaScript click

JavaScript evaluates **expressions** and moves **values** around. There are no expressions without values, and (mostly) no values without a type.

```
source text  →  parse  →  AST  →  execute  →  values
```

The **execution context** is the environment a piece of code runs in: it holds the variable environment (scope) and the `this` binding. Contexts live on the **call stack**; the task and microtask queues belong to the event loop (§19), not to any one context.

### 1.3 What JavaScript is *not*

| Not this | Why it matters |
|---|---|
| Not a compiled language | Engines use **JIT compilation** — they compile hot functions to machine code at runtime. |
| Not statically typed | `let x = 1; x = "s";` is legal. Types are checked at runtime. |
| Not class-based | Classes are **syntax over prototypes**. `class` is not a different object model. |
| Not multi-threaded (by default) | Your code runs on **one thread** with an event loop. Parallelism is opt-in, through Web Workers / worker threads; I/O is asynchronous rather than parallel. |
| Not "everything is an object" | Functions and arrays are objects, but there are seven **primitive** types (§4) that are not — they only *behave* like objects when you call a method on them. |

### 1.4 The spec

ECMA-262 defines the language. The living spec is [tc39.es/ecma262](https://tc39.es/ecma262/), maintained by TC39.

- **ES5 (2009)** — `JSON`, `strict mode`, `Array` methods. The compatibility baseline.
- **ES2015 / ES6 (2015)** — `let`/`const`, arrow functions, classes, modules, promises, generators, destructuring, template literals. The big one.
- **ES2017–ES2025** — `async`/`await`, `Object.entries`, `flat()`, optional chaining, `??`, `BigInt`, `replaceAll`, class fields, private fields, `at()`, `structuredClone`, `Object.groupBy`, `Set` methods, `Promise.withResolvers`.

"ES6 features" is still the common shorthand for the modern baseline.

- **ES2025** — iterator helpers, `Set` methods, `Promise.try`, `RegExp.escape`, JSON modules and import attributes.
- **ES2026** — `Array.fromAsync`, `Error.isError`, `Math.sumPrecise`, `Uint8Array` base64/hex methods, `Iterator.concat`, `Map.prototype.getOrInsert`.

**Still landing:** `Temporal` (a much better date API) and explicit resource management (`using` / `await using`) are finished proposals scheduled for ES2027. Both already ship in several engines — `using` in Chromium, Firefox and Node 24+, `Temporal` in Firefox, Chromium and Node 26 — but not yet everywhere, so check support before relying on them without a polyfill.

---

## 2. Setting Up Your Environment

### 2.1 The runtime setup

```bash
# A modern project scaffold
npm create vite@latest my-app -- --template vanilla
cd my-app
npm run dev
```

Or a zero-dependency static server:

```bash
npx serve .
```

### 2.2 Editor setup

**VS Code** with:
- **ESLint** — linting (flat config)
- **Prettier** — formatting
- **JavaScript (ES6) code snippets** — built in
- **Path Intellisense** — auto-imports

### 2.3 A modern `eslint.config.js`

```js
import js from '@eslint/js';
import globals from 'globals';

export default [
  js.configs.recommended,
  {
    files: ['**/*.js'],
    languageOptions: {
      ecmaVersion: 2024,
      sourceType: 'module',
      globals: { ...globals.browser, ...globals.node },
    },
    rules: {
      'no-unused-vars': ['error', { argsIgnorePattern: '^_' }],
      'no-console': ['warn', { allow: ['warn', 'error'] }],
      eqeqeq: ['error', 'always', { null: 'ignore' }],
      'prefer-const': 'error',
      'no-var': 'error',
    },
  },
];
```

### 2.4 The Node REPL

```bash
node              # REPL
node script.js    # run a file
node --watch a.js # auto-restart on change
```

```js
// In the REPL
> const x = 10
> x * 2
20
> typeof x
'number'
```

### 2.5 Browser DevTools

The **Console** is a full REPL with async support:

```js
> await fetch('/api/users').then(r => r.json())
// Works at the top level of the console
```

> The console is a **REPL**, not a script. Top-level `await` works there but not in a `.js` file unless it's a module.

---

## 3. Syntax Fundamentals

### 3.1 Case sensitivity

JavaScript is **case-sensitive** everywhere: `myVar` ≠ `myvar`, `Array` ≠ `array`.

```js
const userName = 'Jane';   // camelCase
const UserName = 'Jane';   // a DIFFERENT variable
```

### 3.2 Statements and semicolons

```js
const a = 1;
const b = 2;
```

Semicolons are optional in most cases thanks to **automatic semicolon insertion (ASI)**, but relying on it is a bug farm:

```js
// ❌ ASI hazard — this is `return` then `undefined[0]`
function getValue() {
  return
  [1, 2, 3];
}

// ✅ Always terminate statements
function getValue() {
  return [1, 2, 3];
}
```

> **Use semicolons.** The risk-free choice, and what every linter and formatter enforces.

### 3.3 Comments

```js
// Single line

/*
  Multi-line
*/

/** JSDoc — picked up by editors and type tooling */
function add(a, b) {
  return a + b;
}
```

### 3.4 Identifiers

```js
const valid = 1;          // ✅
const $ = 1;              // ✅
const _ = 1;              // ✅
const _private = 1;       // ✅
const café = 1;           // ✅ (Unicode letters are valid)
const 1st = 1;            // ❌ can't start with a digit
const class = 1;          // ❌ reserved word
```

### 3.5 Reserved words

```text
Always reserved — cannot be used as identifiers
break case catch class const continue debugger default delete do else
enum export extends false finally for function if import in instanceof
new null return super switch this throw true try typeof var void while with

Additionally reserved in strict mode (and therefore in modules and classes)
implements interface let package private protected public static yield

Contextual
await   — reserved in modules and inside async functions
```

`arguments` and `eval` are not reserved words, but strict mode forbids using them as binding names or assigning to them.

### 3.6 Strict mode

```js
'use strict';           // at the top of a script or function body
```

ES modules are **always strict**. Class bodies are always strict.

```js
// What strict mode changes:
(function () {
  'use strict';
  undeclared = 1;    // ❌ ReferenceError (silent failure in sloppy mode)
})();

(function () {
  undeclared = 1;    // ✅ creates a global in sloppy mode
})();
```

| Change | Sloppy | Strict |
|---|---|---|
| Undeclared assignment | Creates a global | `ReferenceError` |
| `this` in a plain function | The global object | `undefined` |
| `delete` on a variable | Returns `false` | `SyntaxError` |
| Duplicate parameter names | Allowed | `SyntaxError` |
| `arguments` and parameters | Aliased | Separate bindings |
| Octal literals `010` | Legacy octal | `SyntaxError` |

> **Always use strict mode.** Modules give it to you for free; for classic scripts, put `'use strict';` at the top.

### 3.7 The `in` operator, `instanceof`, and `typeof`

```js
'key' in obj;                 // property existence
obj instanceof Constructor;   // prototype chain check
typeof value;                 // the type as a string
```

---

## 4. Values & Types

### 4.1 The seven primitive types

| Type | `typeof` | Example | Notes |
|---|---|---|---|
| `undefined` | `"undefined"` | `let x;` | Assigned by the engine when a variable has no value |
| `null` | `"object"` | `let x = null;` | **The classic trap** — see below |
| `boolean` | `"boolean"` | `true` | |
| `number` | `"number"` | `42`, `3.14`, `NaN`, `Infinity` | All numbers are IEEE-754 doubles |
| `bigint` | `"bigint"` | `10n` | Arbitrary-precision integers |
| `string` | `"string"` | `'hi'` | Immutable UTF-16 sequences |
| `symbol` | `"symbol"` | `Symbol('id')` | Unique, immutable |

### 4.2 `typeof null === "object"` — the historical bug

```js
typeof null;        // "object"  ← a 1995 implementation bug, kept for compat
typeof undefined;   // "undefined"
```

The reason is that the original implementation tagged values with a type flag, and `null` shared the object flag (`0`) while `undefined` used a sentinel value. Changing it would break the web.

**The correct check:**

```js
value === null;        // ✅
value == null;         // ✅ (only null and undefined are loosely equal to null)
typeof value === 'object' && value !== null;   // ✅ if you must use typeof
```

### 4.3 `object` — everything that is not a primitive

```js
typeof {};            // "object"
typeof [];            // "object"  ← arrays are objects
typeof function(){};  // "function" ← functions are objects with a special call signature
typeof new Date();    // "object"
typeof /re/;          // "object"
typeof null;          // "object"  ← the bug above
```

### 4.4 Objects

```js
const user = {
  name: 'Jane',
  age: 30,
  greet() {
    return `Hi, ${this.name}`;
  },
};

user.name;        // "Jane"
user.greet();     // "Hi, Jane"
typeof user;      // "object"
```

Objects are **keyed collections** — a mapping from strings (or symbols) to values.

```js
const obj = {
  1: 'one',
  'two': 2,
  [Symbol('three')]: 3,
};
```

### 4.5 Arrays

```js
const numbers = [1, 2, 3];
typeof numbers;        // "object"
Array.isArray(numbers); // ✅ true
numbers.length;         // 3
```

### 4.6 Functions

```js
function greet(name) {
  return `Hi, ${name}`;
}

const greet2 = (name) => `Hi, ${name}`;

typeof greet;   // "function"
```

### 4.7 Primitives vs objects

```js
const str = 'hello';
str.toUpperCase();      // "HELLO" — but the primitive itself is unchanged
typeof str;             // "string"

const boxed = new String('hello');
typeof boxed;           // "object"
boxed === str;          // false
```

Primitives are **immutable** and compared **by value**; objects are compared **by reference**.

```js
'5' === 5;              // false (different types)
5 === 5;                // true  (by value)

const a = { x: 1 };
const b = { x: 1 };
a === b;                // false (by reference)
a === a;                // true
```

### 4.8 Numbers

All numbers are **IEEE-754 double-precision floats** (64-bit):

```js
0.1 + 0.2;          // 0.30000000000000004
(0.1 + 0.2).toFixed(2);  // "0.30"

Number.MAX_SAFE_INTEGER;   // 9007199254740991
Number.EPSILON;            // 2.220446049250313e-16
Number.isInteger(1.0);     // true
Number.isFinite('1');      // false (no coercion)
```

**`NaN` is not equal to itself:**

```js
NaN === NaN;        // false
Number.isNaN(NaN);  // ✅ true
```

### 4.9 BigInt

```js
const huge = 9007199254740993n;   // beyond Number.MAX_SAFE_INTEGER
typeof huge;                      // "bigint"
huge + 1n;                        // ✅ BigInt + BigInt
huge + 1;                         // ❌ TypeError — you can't mix BigInt and Number
```

### 4.10 The `typeof` trap

```js
typeof undeclaredVariable;   // "undefined" (no error!)
typeof null;                 // "object"
```

### 4.11 `Number()` vs `parseInt()` vs `parseFloat()`

```js
Number('42');        // 42
Number('42abc');     // NaN  ← strict
Number('');          // 0
Number('  42  ');    // 42  (trims whitespace)
Number(null);        // 0
Number(undefined);   // NaN
Number([]);          // 0
Number([42]);        // 42
Number([1, 2]);      // NaN

parseInt('42abc');   // 42  ← lenient
parseInt('08', 10);  // 8   (always pass the radix!)
parseFloat('3.14xyz'); // 3.14
```

> **Prefer `Number()`** for whole-string conversion. Use `parseInt(str, 10)` only when you want lenient parsing, and **always pass the radix**.

### 4.12 Checking types properly

```js
const isString = (v) => typeof v === 'string';
const isObject = (v) => v !== null && typeof v === 'object';
const isPlainObject = (v) => {
  if (v === null || typeof v !== 'object') return false;   // getPrototypeOf(null) throws
  const proto = Object.getPrototypeOf(v);
  return proto === Object.prototype || proto === null;     // {} or Object.create(null)
};
```

```js
// Modern
Object.hasOwn(obj, 'key');    // ✅ replaces Object.prototype.hasOwnProperty.call
```

### 4.13 `structuredClone()`

```js
const original = { a: 1, b: { c: [2, 3] } };
const copy = structuredClone(original);

copy.b.c.push(4);
original.b.c;      // [2, 3] — unchanged
```

**What it can't clone:** functions, DOM nodes, symbols, `WeakMap`/`WeakSet` keys, and anything with a non-cloneable host object. It throws a `DataCloneError` for those.

```js
structuredClone(() => {});   // ❌ DataCloneError
```

---

## 5. Variables & Scope

### 5.1 `var`, `let`, `const`

```js
var old = 1;      // function-scoped, hoisted, redeclarable
let modern = 2;   // block-scoped, hoisted (TDZ), not redeclarable
const fixed = 3;  // block-scoped, must be initialised, cannot be reassigned
```

**Use `const` by default, `let` when you must reassign.** Never `var`.

### 5.2 `const` prevents reassignment, not mutation

```js
const obj = { count: 0 };
obj.count++;        // ✅ fine — you're mutating the object
obj = { count: 1 }; // ❌ TypeError — reassigning the binding

const arr = [1, 2];
arr.push(3);       // ✅ fine
arr = [4];         // ❌ TypeError
```

### 5.3 Block scoping

```js
if (true) {
  var a = 1;   // function-scoped → leaks out
  let b = 2;   // block-scoped → stays in the block
}
console.log(a);  // 1
console.log(b);  // ReferenceError
```

### 5.4 The temporal dead zone (TDZ)

```js
console.log(x);   // ❌ ReferenceError
let x = 1;
```

`let`/`const` are **hoisted but not initialised**. Accessing them before the declaration runs throws a `ReferenceError` — unlike `var`, which would be `undefined`.

```js
console.log(y);   // undefined (no error!)
var y = 1;
```

### 5.5 The classic `var` loop bug

```js
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i));   // 3, 3, 3
}
```

`var` is function-scoped, so all three closures share one `i`.

```js
// ✅ Fix 1: let
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i));   // 0, 1, 2
}

// ✅ Fix 2: an IIFE
for (var i = 0; i < 3; i++) {
  (function (j) {
    setTimeout(() => console.log(j));
  })(i);
}
```

`let` in a `for` loop creates a **new binding per iteration**, and the per-iteration binding is copied into the next iteration's initialisation.

### 5.6 Scope chain

```js
const global = 'g';

function outer() {
  const local = 'l';

  function inner() {
    console.log(local);   // ✅ found in `outer`
    console.log(global);  // ✅ found in the global scope
    console.log(missing); // ❌ ReferenceError
  }

  inner();
}
```

### 5.7 `globalThis`

```js
globalThis === window;    // ✅ true in the browser
globalThis === global;    // ✅ true in Node
```

Use `globalThis` for code that runs in both environments.

### 5.8 The global object and accidental globals

```js
// Sloppy mode
function sloppy() {
  leaked = 1;          // creates window.leaked
}
sloppy();
window.leaked;         // 1

// Strict mode
function strict() {
  'use strict';
  leaked = 1;          // ❌ ReferenceError
}
```

---

## 6. Type Coercion & Equality

### 6.1 The two equality operators

```text
==   loose  — coerces the types, then compares
===  strict — no coercion
```

**Always use `===`** (and `!==`).

### 6.2 The `==` coercion table

```js
null == undefined;      // true  (special case)
null == 0;              // false
undefined == 0;         // false

'' == 0;                // true   ('' → 0)
'0' == 0;               // true
'0' == false;           // true   (false → 0, then '0' → 0)
'' == false;            // true
'  ' == 0;              // true   (whitespace → 0)

'1' == 1;               // true
'1' == '1';             // true   (both strings → string comparison)

[1] == 1;               // true   (array → '1' → 1)
[] == 0;                // true
[] == '';               // true
[0] == false;           // true
undefined == false;     // false
NaN == NaN;             // false
```

The algorithm, in order:

1. If both operands have the **same type** → compare as `===` would.
2. `null` and `undefined` are equal to each other — and to nothing else. They are **never** converted to numbers here.
3. Number vs string → convert the string to a number.
4. BigInt vs string → convert the string to a BigInt; if it is not a valid integer the result is `false` (it does not throw).
5. If either operand is a boolean → convert it to a number (`true` → 1, `false` → 0) and start again.
6. Object vs primitive → convert the object with `ToPrimitive` (`valueOf` / `toString`) and start again.
7. BigInt vs number → compare the mathematical values.
8. Anything else → `false`.

### 6.3 `===` comparison

```js
1 === 1;          // true
'1' === 1;        // false
null === undefined; // false
NaN === NaN;      // false
0 === -0;         // true (!)
Object.is(0, -0); // false
Object.is(NaN, NaN); // true
```

Use `Object.is()` when you need `NaN` equality or want to distinguish `0` from `-0`.

### 6.4 Falsy values

Exactly **eight** values are falsy:

```js
false
0
-0
0n
''
null
undefined
NaN
```

Everything else is truthy — including `'0'`, `'false'`, `[]`, and `{}`:

```js
Boolean('0');      // true
Boolean([]);       // true
Boolean({});       // true
Boolean('false');  // true
```

### 6.5 Common coercion traps

```js
// The classic
if (userInput) { }        // '0' or 'false' as a string is truthy!

// ✅ Explicit
if (userInput !== '') { }
if (Number(userInput) > 0) { }

// NaN checks
if (value) { }             // ❌ NaN is falsy, so this works by accident for 0 too
if (!Number.isNaN(value)) { }   // ✅ explicit

// Array truthiness
if (items.length) { }     // ✅
if (items) { }            // ❌ [] is truthy
```

### 6.6 `null` vs `undefined`

```js
undefined  // "no value assigned" — the default for parameters and missing properties
null       // "intentionally no value"
```

```js
function greet(name = 'Guest') { }   // undefined triggers the default
function greet(name) { }             // null does NOT
```

### 6.7 `??` vs `||`

```js
const value = 0;
value || 10;    // 10  ← 0 is falsy, so it falls through
value ?? 10;    // 0   ← only null/undefined fall through
```

**Use `??`** when `0`, `''`, or `false` are legitimate values.

```js
options.timeout || 5000;    // ❌ can't set a 0 timeout
options.timeout ?? 5000;    // ✅
```

### 6.8 Logical assignment

```js
a ||= b;    // a = a || b
a &&= b;    // a = a && b
a ??= b;    // a = a ?? b
```

```js
// Only assign when the value is actually missing
config.cache ??= new Map();
```

### 6.9 `Number()` coercion in arithmetic

```js
'5' - 1;    // 4    (the `-` operator coerces to a number)
'5' + 1;    // '51' (the `+` operator prefers string concatenation)
```

The `+` operator is **overloaded**: if either operand is a string, it concatenates.

```js
1 + 1;       // 2
'1' + 1;     // '11'
1 + '1';     // '11'
'3' * '4';   // 12  (other arithmetic operators always coerce to numbers)
```

### 6.10 `Object.is` vs `===` vs `==`

```js
Object.is(NaN, NaN);    // true   ← === says false
Object.is(0, -0);       // false  ← === says true
0 == '0';               // true
0 === '0';              // false
```

---

## 7. Control Flow

### 7.1 `if` / `else`

```js
if (score > 90) {
  grade = 'A';
} else if (score > 80) {
  grade = 'B';
} else {
  grade = 'C';
}
```

### 7.2 `switch`

```js
switch (action.type) {
  case 'ADD':
    return [...state, action.payload];
  case 'REMOVE':
    return state.filter((item) => item.id !== action.id);
  case 'RESET':
    return [];
  default:
    return state;
}
```

`switch` uses **strict equality** (`===`) for the comparison, and cases **fall through** unless you `break` (or use `return`).

```js
// Intentional fall-through
switch (code) {
  case 1:
  case 2:
  case 3:
    return 'low';
  case 4:
  case 5:
    return 'high';
}
```

### 7.3 `break` in loops

```js
for (let i = 0; i < 10; i++) {
  if (i === 5) break;    // exit the loop
}

outer:
for (let i = 0; i < 3; i++) {
  for (let j = 0; j < 3; j++) {
    if (j === 1) continue outer;   // continue the OUTER loop
    console.log(i, j);
  }
}
```

### 7.4 Loops

```js
// for
for (let i = 0; i < 5; i++) { }

// for...of — iterates values
for (const item of items) { }

// for...in — iterates KEYS (use with care)
for (const key in object) { }

// while
let n = 0;
while (n < 5) { n++; }

// do...while — runs at least once
do { n++; } while (n < 5);
```

### 7.5 `for...of` vs `for...in`

```js
const users = { alice: 1, bob: 2 };

for (const key in users) {
  console.log(key);      // 'alice', 'bob' — string keys, including inherited ones
}

for (const value of Object.values(users)) {
  console.log(value);    // 1, 2
}
```

> **Never use `for...in` on arrays** — the index comes back as a string, and inherited enumerable properties show up too. Use `for...of`, `entries()`, `keys()`, or `values()`.

```js
// ✅ Iterating an array safely
for (const [index, value] of items.entries()) { }
for (const [key, value] of Object.entries(object)) { }
```

### 7.6 `for...of` with `await`

```js
// Sequential — slow but order-dependent
for (const url of urls) {
  const res = await fetch(url);
  data.push(await res.json());
}

// Concurrent — fast. The requests may FINISH in any order, but Promise.all
// returns the results in the same order as the input array.
const responses = await Promise.all(urls.map((url) => fetch(url)));
const data = await Promise.all(responses.map((r) => r.json()));
```

```js
// The same thing in one pass — still in input order
const data = await Promise.all(
  urls.map(async (url) => {
    const res = await fetch(url);
    return res.json();
  })
);
```

### 7.7 Optional chaining

```js
user?.address?.city;            // undefined if user or address is nullish
user?.address?.city ?? 'Unknown';
user?.[dynamicKey];             // optional computed access
user?.method?.();               // optional call
```

```js
// ❌ Without optional chaining
const city = user && user.address && user.address.city;

// ✅
const city = user?.address?.city;
```

> **Optional chaining short-circuits the whole chain.** If `user` is nullish, `user?.address?.city` returns `undefined` — it doesn't evaluate `.address` at all.

### 7.8 Nullish coalescing

```js
const name = user.displayName ?? user.name ?? 'Anonymous';
```

`??` cannot be mixed with `||` or `&&` without parentheses — that's a `SyntaxError`:

```js
a || b ?? c;    // ❌ SyntaxError
(a || b) ?? c;  // ✅
a ?? (b || c);  // ✅
```

### 7.9 `try` / `catch` / `finally`

```js
try {
  riskyOperation();
} catch (error) {
  console.error('Something failed:', error);
} finally {
  cleanup();   // always runs
}
```

### 7.10 The `for...await...of` pattern

```js
async function process(items) {
  for await (const chunk of stream) {
    await handle(chunk);
  }
}
```

---

## 8. Functions

### 8.1 Function declarations vs expressions

```js
// Declaration — hoisted, can be called before its definition
function add(a, b) {
  return a + b;
}

// Expression — assigned to a variable, not hoisted as a value
const add = function (a, b) {
  return a + b;
};

// Arrow — no `this`, no `arguments`, can't be `new`'d
const add = (a, b) => a + b;
```

**Hoisting:**

```js
console.log(declared());   // ✅ "hi"
function declared() { return 'hi'; }

console.log(expressed());  // ❌ ReferenceError: Cannot access 'expressed' before initialization (TDZ)
const expressed = () => 'hi';
```

(With `var expressed = …` the variable is hoisted as `undefined`, and the call fails with `TypeError: expressed is not a function` instead.)

### 8.2 Arrow functions

```js
const add = (a, b) => a + b;
const noArgs = () => 'hello';
const oneArg = (a) => a * 2;      // the parens are optional
const implicit = (a) => a * 2;    // ✅
const block = (a) => {
  return a * 2;                   // multiple statements need braces + explicit return
};
const nested = (a) => (b) => (c) => a + b + c;
```

**The single biggest arrow-function difference:** `this` is **lexical**, not dynamic.

```js
const obj = {
  name: 'Jane',
  regular: function () { return this.name; },    // 'Jane'
  arrow: () => this.name,                         // ❌ `this` is NOT the object
};
```

Arrow functions also have **no `arguments`** (they use the enclosing function's), **no `prototype`**, and **can't be called with `new`**.

### 8.3 Function parameters and defaults

```js
function greet(name = 'Guest', greeting = `Hello, ${name}`) {
  return `${greeting}!`;
}

greet();                 // "Hello, Guest!"
greet('Sam', 'Hi');      // "Hi, Sam!"
```

A default only applies when the argument is `undefined` — not `null`:

```js
greet(null);   // "Hello, null!"
```

### 8.4 Rest parameters

```js
function sum(...numbers) {
  return numbers.reduce((acc, n) => acc + n, 0);
}

sum(1, 2, 3);   // 6
sum();           // 0
```

Rest must be **last**.

### 8.5 The `arguments` object

```js
function legacy() {
  console.log(arguments.length);   // number of args
  console.log(arguments[0]);       // first arg
}
```

`arguments` is array-like, not an array. It's unavailable in arrow functions, and in strict mode it doesn't alias the parameters.

**Prefer rest parameters** — modern, real arrays, works everywhere.

### 8.6 IIFE — Immediately Invoked Function Expression

```js
(function () {
  console.log('runs now');
})();

(() => {
  console.log('runs now');
})();

(async function () {
  const data = await fetch('/api');
})();
```

### 8.7 Named function expressions

```js
const factorial = function fact(n) {
  return n <= 1 ? 1 : n * fact(n - 1);   // `fact` is in scope inside itself
};

factorial.name;    // "fact" — an explicit function name wins; only anonymous functions take the variable name
```

### 8.8 Higher-order functions

```js
const twice = (fn) => (x) => fn(fn(x));
const double = (n) => n * 2;
twice(double)(5);   // 20
```

### 8.9 `Function.prototype.bind`

```js
function greet(greeting) {
  return `${greeting}, ${this.name}`;
}

const user = { name: 'Jane' };
const sayHi = greet.bind(user, 'Hi');
sayHi();   // "Hi, Jane"
```

```js
// Partial application
const greetAlice = greet.bind(null, 'Hello');
```

### 8.10 `call`, `apply`, `bind`

```js
fn.call(thisArg, arg1, arg2);
fn.apply(thisArg, [arg1, arg2]);
const bound = fn.bind(thisArg, arg1);
```

| Method | `this` | Arguments |
|---|---|---|
| `call` | set immediately | passed individually |
| `apply` | set immediately | passed as an array |
| `bind` | set on call | partially applied |

### 8.11 Recursion

```js
function factorial(n) {
  if (n <= 1) return 1;   // base case — required
  return n * factorial(n - 1);
}
```

### 8.12 Pure functions

```js
// Pure — same input, same output, no side effects
function add(a, b) {
  return a + b;
}

// Impure — mutates external state
let total = 0;
function addToTotal(n) {
  total += n;
  return total;
}
```

### 8.13 Memoization

```js
function memoize(fn) {
  const cache = new Map();

  return function (...args) {
    const key = JSON.stringify(args);
    if (cache.has(key)) return cache.get(key);

    const result = fn.apply(this, args);
    cache.set(key, result);
    return result;
  };
}

const slowFib = memoize(function fib(n) {
  return n < 2 ? n : slowFib(n - 1) + slowFib(n - 2);
});
```

---

## 9. Closures

### 9.1 What a closure is

A closure is a **function bundled with its lexical environment** — the variables that were in scope where it was created.

```js
function createCounter() {
  let count = 0;          // captured by the closure

  return {
    increment: () => ++count,
    get value() { return count; },
  };
}

const counter = createCounter();
counter.increment();
counter.increment();
counter.value;   // 2
```

`count` is **private** — nothing outside the function can reach it. This is the foundation of privacy in JavaScript.

### 9.2 Closures in loops

```js
const handlers = [];
for (let i = 0; i < 3; i++) {
  handlers.push(() => i);   // 0, 1, 2  ✅ (let = per-iteration binding)
}

const handlers2 = [];
for (var i = 0; i < 3; i++) {
  handlers2.push(() => i);  // 3, 3, 3  ❌ (var = one shared binding)
}
```

### 9.3 The module pattern

```js
const Counter = (function () {
  let count = 0;

  return {
    inc: () => ++count,
    dec: () => --count,
    get value() { return count; },
  };
})();
```

### 9.4 Closures and memory

A closure keeps its captured variables **alive** for as long as the closure itself is reachable. That is only a leak when the closure outlives its usefulness:

```js
// ❌ Each call adds a listener to a long-lived target; the listener keeps
//    `bigData` alive until someone removes it — which never happens
function track(bigData) {
  window.addEventListener('resize', () => {
    console.log(bigData.length);
  });
}

// ✅ Give the listener a lifetime
function track(bigData, signal) {
  window.addEventListener('resize', () => console.log(bigData.length), { signal });
}
```

A listener on a DOM node that is itself removed and unreferenced is **not** a leak — the node and its listeners are collected together.

### 9.5 The classic loop-with-`var` async bug

```js
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100);
}
// 3, 3, 3
```

Fixes:

```js
// ✅ let
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100);
}

// ✅ capture into a const
for (var i = 0; i < 3; i++) {
  const j = i;
  setTimeout(() => console.log(j), 100);
}
```

### 9.6 Closures and private state

```js
class BankAccount {
  #balance = 0;

  deposit(amount) { this.#balance += amount; }
  get balance() { return this.#balance; }
}

const account = new BankAccount();
account.deposit(100);
account.balance;       // 100
account.#balance;      // ❌ SyntaxError — truly private
```

### 9.7 Memoization with a closure

```js
function createMemoized(fn) {
  const cache = new Map();

  return (...args) => {
    const key = args.map(a => typeof a === 'object' ? JSON.stringify(a) : a).join('|');
    if (!cache.has(key)) cache.set(key, fn(...args));
    return cache.get(key);
  };
}
```

---

## 10. `this` & Binding

### 10.1 Where `this` comes from

`this` is determined by **how the function is called**, not where it's defined.

| Call style | `this` |
|---|---|
| `fn()` | `undefined` (strict) / `globalThis` (sloppy) |
| `obj.fn()` | `obj` |
| `fn.call(x)` / `fn.apply(x)` | `x` |
| `fn.bind(x)()` | `x` |
| `new Fn()` | the new object |
| Arrow function | **lexical** — from where it was defined |

### 10.2 Method calls

```js
const user = {
  name: 'Jane',
  greet() { return `Hi, ${this.name}`; },
};

user.greet();    // "Hi, Jane"  — `this` is `user`
```

**Losing the binding:**

```js
const greet = user.greet;   // extracted
greet();                    // ❌ `this` is undefined (strict mode)

const greet2 = user.greet.bind(user);   // ✅
greet2();                   // "Hi, Jane"
```

This is why callbacks fail:

```js
setTimeout(user.greet, 100);   // ❌ `this` is undefined
setTimeout(user.greet.bind(user), 100);   // ✅
setTimeout(() => user.greet(), 100);       // ✅
```

### 10.3 Arrow functions capture `this` lexically

```js
const user = {
  name: 'Jane',
  greet() {
    return () => `Hi, ${this.name}`;   // `this` is the user
  },
};

const g = user.greet();
g();   // "Hi, Jane"
```

### 10.4 `this` in classes

```js
class User {
  constructor(name) {
    this.name = name;
  }
  greet() {
    return `Hi, ${this.name}`;
  }
}

const u = new User('Jane');
u.greet();          // "Hi, Jane"
const g = u.greet;
g();                // ❌ TypeError: this is undefined
```

> **Class methods are strict mode.** They are *not* auto-bound — you must call them as `obj.method()` or bind them.

### 10.5 Arrow functions as class fields

```js
class User {
  name = 'Jane';

  greet = () => `Hi, ${this.name}`;   // an instance property, bound to the instance
}

const u = new User();
const g = u.greet;
g();   // ✅ "Hi, Jane"
```

> **Trade-off:** arrow-function class fields are bound per instance (extra memory per object), but they're the pragmatic fix for passing methods as callbacks.

### 10.6 `this` in plain functions

```js
'use strict';
function showThis() {
  return this;   // undefined
}
showThis();
```

```js
// Sloppy mode
function showThis() {
  return this;   // globalThis
}
showThis();
```

### 10.7 Explicit binding

```js
fn.call(obj, a, b);
fn.apply(obj, [a, b]);
const bound = fn.bind(obj, a);
```

### 10.8 `globalThis`

```js
globalThis === window;   // browser
globalThis === global;   // Node
```

### 10.9 The four rules, in order

When `this` is resolved, the rules are applied in this order and the **first match wins**:

1. **`new` binding** → `this` is the newly created object.
2. **Explicit binding** → `call`, `apply`, `bind`.
3. **Implicit binding** → `obj.fn()` → `this` is `obj`.
4. **Default binding** → plain call → `undefined` in strict mode, `globalThis` in sloppy mode.

> **Arrow functions are exempt.** They have no `this` binding of their own — they use the enclosing scope's.

### 10.10 `globalThis` vs `window` vs `self`

```js
globalThis;   // ✅ universal
window;       // browser only
self;         // workers only
```

---

## 11. Objects

### 11.1 Creating objects

```js
const obj = { a: 1, b: 2 };                      // literal
const obj2 = new Object({ a: 1 });                // rarely used
const obj3 = Object.create(null);                 // no prototype
```

### 11.2 Accessing properties

```js
obj.a;              // dot notation
obj['a'];           // bracket notation (dynamic keys)
obj?.a;             // optional
obj.a?.b;           // optional chaining

const key = 'a';
obj[key];           // ✅ dynamic
```

### 11.3 Deleting and checking

```js
delete obj.a;              // true
'a' in obj;                // ✅ includes inherited
Object.hasOwn(obj, 'a');   // ✅ own properties only
Object.keys(obj);          // ['b']
Object.values(obj);
Object.entries(obj);       // [['b', 2]]
```

### 11.4 Object shorthand and computed keys

```js
const name = 'Jane';
const age = 30;

const user = { name, age };                 // shorthand
const key = 'role';
const admin = { [key]: 'admin' };           // computed key
const { [key]: role } = admin;              // computed destructuring
```

### 11.5 Methods and `this`

```js
const user = {
  name: 'Jane',
  greet() { return `Hi, ${this.name}`; },   // method shorthand → `this` is the object
};
```

### 11.6 Getters and setters

```js
const user = {
  first: 'Jane',
  last: 'Doe',
  get fullName() {
    return `${this.first} ${this.last}`;
  },
  set fullName(value) {
    [this.first, this.last] = value.split(' ');
  },
};

user.fullName;        // "Jane Doe"
user.fullName = 'John Smith';
user.first;           // "John"
```

### 11.7 Object spread and rest

```js
const defaults = { theme: 'light', fontSize: 16 };
const userPrefs = { theme: 'dark' };

const settings = { ...defaults, ...userPrefs };
// { theme: 'dark', fontSize: 16 }
```

Spread is **shallow** — nested objects are shared by reference:

```js
const a = { nested: { x: 1 } };
const b = { ...a };
b.nested.x = 2;
a.nested.x;   // 2 — same object!
```

### 11.8 `Object.assign`

```js
const target = { a: 1 };
Object.assign(target, { b: 2 }, { c: 3 });
// { a: 1, b: 2, c: 3 }
```

> `Object.assign` **triggers setters** on the target; object spread **does not**. Spread also only copies **own enumerable** properties.

### 11.9 Optional chaining with methods

```js
user.getName?.();     // calls only if the method exists
config.onClick?.(event);
```

### 11.10 Object immutability

```js
const user = { name: 'Jane', age: 30 };

const updated = { ...user, age: 31 };   // new object
user.age;         // 30 — unchanged
```

```js
// Nested update without mutation
const updated = {
  ...user,
  address: { ...user.address, city: 'Paris' },
};
```

### 11.11 `Object.freeze`

```js
const config = Object.freeze({ apiUrl: 'https://api.example.com' });
config.apiUrl = 'https://evil.example.com';   // silently fails (or throws in strict mode)
```

> `Object.freeze` is **shallow** — nested objects are still mutable. Use `structuredClone` for a deep copy.

### 11.12 `Object.entries` and iteration

```js
for (const [key, value] of Object.entries(settings)) {
  console.log(key, value);
}
```

### 11.13 `Object.fromEntries`

```js
const entries = [['a', 1], ['b', 2]];
Object.fromEntries(entries);   // { a: 1, b: 2 }
```

```js
// Build an object from an array
const byId = Object.fromEntries(users.map((u) => [u.id, u]));
```

### 11.14 `Object.groupBy` and `Map.groupBy`

```js
const users = [
  { name: 'Alice', dept: 'Eng' },
  { name: 'Bob', dept: 'Sales' },
  { name: 'Cara', dept: 'Eng' },
];

const byDept = Object.groupBy(users, (u) => u.dept);
// { Eng: [...], Sales: [...] }

// Map.groupBy keeps the keys as any value type
const byId = Map.groupBy(users, (u) => u.id);
```

### 11.15 Symbols as keys

```js
const id = Symbol('id');
const user = { [id]: 1, name: 'Jane' };

user[id];                       // 1
Object.keys(user);              // ['name'] — symbols aren't included
Object.getOwnPropertySymbols(user);  // [Symbol(id)]
```

### 11.16 Property order

JavaScript objects have a **defined** property order:

1. Integer-like keys (array indices), in ascending numeric order
2. String keys, in insertion order
3. Symbol keys, in insertion order

```js
const obj = { b: 1, 2: 2, a: 3, 1: 4 };
Object.keys(obj);   // ['1', '2', 'b', 'a']
```

### 11.17 Deleting properties and the `delete` operator

```js
delete obj.a;     // removes the property, returns true
delete obj.missing;  // true (no error)
```

`delete` on a **non-configurable** property fails silently (or throws in strict mode).

### 11.18 `Object.defineProperty`

```js
const user = {};
Object.defineProperty(user, 'role', {
  value: 'admin',
  writable: false,
  enumerable: true,
  configurable: false,
});
```

```js
// A read-only computed property
const config = {};
Object.defineProperty(config, 'version', {
  get: () => '1.0.0',
  enumerable: true,
});
```

---

## 12. Arrays

### 12.1 Creating arrays

```js
const arr = [1, 2, 3];
const arr2 = new Array(3);       // ⚠️ [3, 3, 3]? No — [empty × 3]
const arr3 = Array.from({ length: 3 }, (_, i) => i);   // [0, 1, 2]
const arr4 = Array.of(1, 2, 3);   // [1, 2, 3]
```

> `new Array(3)` creates `[<3 empty items>]`, **not** `[3, 3, 3]`. But `new Array(1, 2, 3)` creates `[1, 2, 3]`.

### 12.2 The essential mutating methods

```js
const items = [1, 2, 3];

items.push(4);        // [1,2,3,4]  — append, returns the new length
items.pop();          // 4           — remove from the end
items.unshift(0);     // [0,1,2,3]  — prepend
items.shift();        // 0           — remove from the start
items.splice(1, 1);  // removes element at index 1, returns the removed items
items.splice(1, 0, 'x');  // inserts without removing
```

### 12.3 The non-mutating methods

These return **new** arrays and leave the original alone:

```js
const nums = [1, 2, 3, 4, 5];

nums.map((n) => n * 2);       // [2,4,6,8,10]
nums.filter((n) => n % 2);    // [1,3,5]
nums.reduce((sum, n) => sum + n, 0);   // 15
nums.find((n) => n > 3);      // 4
nums.findIndex((n) => n > 3); // 3
nums.some((n) => n > 4);      // true
nums.every((n) => n > 0);     // true
nums.includes(3);             // true
nums.indexOf(3);              // 2 (the index, not the value)
nums.flatMap((n) => [n, n]);  // [1,1,2,2,3,3,4,4,5,5]
```

### 12.4 `map` vs `forEach` vs `for...of`

| Method | Returns | Use for |
|---|---|---|
| `map` | A new array | Transforming |
| `forEach` | `undefined` | Side effects only |
| `filter` | A new array | Selecting |
| `reduce` | Anything | Aggregating |

```js
// ❌ forEach can't break early
items.forEach((item) => { if (item.done) return; render(item); });   // doesn't stop!

// ✅ Use find/findIndex or for...of
for (const item of items) {
  if (item.done) break;
  console.log(item);
}
```

### 12.5 `reduce`

```js
const orders = [
  { item: 'book', price: 10, qty: 2 },
  { item: 'pen', price: 1, qty: 5 },
];

const total = orders.reduce((sum, order) => sum + order.price * order.qty, 0);
// 25
```

```js
// Group by
const grouped = orders.reduce((acc, order) => {
  (acc[order.item] ??= []).push(order);
  return acc;
}, {});
```

> **Always pass an initial value to `reduce`.** Without one, the accumulator starts as the first element, and `reduce` throws on an empty array.

```js
[].reduce((a, b) => a + b);   // ❌ TypeError: Reduce of empty array with no initial value
```

### 12.6 `sort` — the mutation gotcha

```js
const nums = [10, 9, 1, 2];
nums.sort();                 // [1, 10, 2, 9]  ← lexicographic!
nums.sort((a, b) => a - b);  // [1, 2, 9, 10]  ✅ numeric
```

> **Always pass a comparator to `sort`.** The default sorts by string representation.

```js
const users = [{ name: 'Bob' }, { name: 'Alice' }];
users.sort((a, b) => a.name.localeCompare(b.name));
```

`sort` **mutates** the original array. Use `toSorted` for a copy:

```js
const sorted = [...nums].sort((a, b) => a - b);   // or
const sorted = nums.toSorted((a, b) => a - b);    // ES2023
```

### 12.7 The new non-mutating array methods (ES2023)

```js
const nums = [3, 1, 2];

nums.toSorted((a, b) => a - b);   // [1, 2, 3]  — new array
nums.toReversed();                // [2, 1, 3]
nums.toSpliced(1, 1);             // like splice, but returns a new array
nums.with(0, 99);                 // like index assignment, but returns a new array
```

### 12.8 Flattening

```js
[1, [2, [3, [4]]]].flat();      // [1, 2, 3, [4]]
[1, [2, [3, [4]]]].flat(Infinity); // [1, 2, 3, 4]
```

### 12.9 `at()` — negative indices

```js
const items = ['a', 'b', 'c'];
items[items.length - 1];   // 'c' — old way
items.at(-1);              // 'c' ✅
items.at(-2);              // 'b'
```

Works on strings too:

```js
'hello'.at(-1);   // 'o'
```

### 12.10 Destructuring arrays

```js
const [first, second, ...rest] = [1, 2, 3, 4, 5];
// first = 1, second = 2, rest = [3, 4, 5]
```

```js
// Swap
let a = 1, b = 2;
[a, b] = [b, a];
```

### 12.11 Array holes vs `undefined`

```js
[1, , 3];          // [1, <empty>, 3] — a hole
[1, undefined, 3]; // [1, undefined, 3]

[1, , 3].map(x => x * 2);   // [2, <empty>, 6] — holes are skipped!
[1, undefined, 3].map(x => x * 2);  // [2, NaN, 6]
```

> **Avoid sparse arrays.** Use `undefined` explicitly if you need a placeholder.

### 12.12 Copying arrays

```js
const copy = [...original];              // ✅ shallow
const copy2 = original.slice();          // ✅ shallow
const copy3 = structuredClone(original); // ✅ deep
```

### 12.13 Removing elements

```js
// ❌ splice mutates
const removed = arr.splice(index, 1);

// ✅ filter
const result = arr.filter((_, i) => i !== index);

// ✅ toSpliced (non-mutating)
const result2 = arr.toSpliced(index, 1);
```

### 12.14 `Array` vs `TypedArray`

```js
const typed = new Uint8Array(4);      // 4 bytes, 0–255
const buffer = new ArrayBuffer(8);    // raw bytes
const view = new DataView(buffer);    // read/write at any offset
```

---

## 13. Destructuring

### 13.1 Object destructuring

```js
const { name, age } = user;
const { name: userName } = user;    // rename
const { address: { city } } = user; // nested
```

### 13.2 Default values

```js
const { name = 'Anonymous', role = 'user' } = user;
```

### 13.3 Rest and property renaming

```js
const { name, ...rest } = user;   // everything except `name`
```

### 13.4 Destructuring in function parameters

```js
function greet({ name, greeting = 'Hello' } = {}) {
  return `${greeting}, ${name}`;
}

greet({ name: 'Jane' });   // "Hello, Jane"
greet();                    // "Hello, undefined" — no error
```

> **Always add a default `= {}`** for a destructured parameter, or you'll throw on a missing argument.

### 13.5 Swapping

```js
let a = 1, b = 2;
({ a, b } = { a: b, b: a });   // note the parentheses!
```

### 13.6 Array destructuring

```js
const [x, y = 10] = [1];        // x = 1, y = 10
const [first, , third] = [1, 2, 3];   // skip the second
```

### 13.7 Destructuring in loops

```js
for (const [key, value] of Object.entries(settings)) { }
for (const [index, item] of items.entries()) { }
```

### 13.8 Destructuring function return values

```js
const { data, error, status } = await response.json();
```

```js
// Array destructuring for positional returns
const [first, second] = splitName('Jane Doe');
```

### 13.9 Nested destructuring with defaults

```js
const {
  user: { name = 'Anonymous' } = {},
  meta: { tags = [] } = {},
} = payload;
```

### 13.10 Destructuring vs optional chaining

```js
// Destructuring requires the object to exist
const { name } = user;            // ❌ if user is undefined

const { name } = user ?? {};      // ✅ safe

// Or use optional chaining
const name = user?.name;
```

---

## 14. Spread, Rest & Copying

### 14.1 Spread

```js
const nums = [1, 2, 3];
const merged = [...nums, 4, 5];        // [1,2,3,4,5]
const copy = [...nums];                // shallow copy

const options = { timeout: 5000 };
const config = { ...options, retries: 3 };
```

### 14.2 Spread with iterables

```js
[...'hello'];              // ['h','e','l','l','o']
[...new Set([1, 1, 2])];    // [1, 2]
[...new Map([['a', 1]])];   // [['a', 1]]
```

```js
// Remove duplicates
const unique = [...new Set(items)];
```

### 14.3 Rest in destructuring

```js
const [first, ...others] = [1, 2, 3];
const { id, ...userFields } = user;
```

### 14.4 Object vs array spread differences

| | Array spread | Object spread |
|---|---|---|
| Copies | Elements | Own enumerable properties |
| Triggers setters | No | No |
| Copies symbols | No | Yes |
| Copies getters | As values | As values (evaluated) |

### 14.5 Shallow vs deep copy

```js
const original = { a: 1, nested: { b: 2 } };

const shallow = { ...original };
const deep = structuredClone(original);
```

| | Shallow | Deep |
|---|---|---|
| Nested objects shared | ✅ | ❌ |
| Limits | Copies only the top level | `structuredClone` throws on functions and DOM nodes, and drops prototypes (class instances become plain objects) |

### 14.6 `structuredClone` vs `JSON.parse(JSON.stringify(...))`

```js
const json = JSON.parse(JSON.stringify(obj));
```

| | `structuredClone` | JSON round-trip |
|---|---|---|
| `Date` | ✅ preserved | ❌ becomes a string |
| `Map` / `Set` | ✅ preserved | ❌ becomes `{}` |
| `RegExp` | ✅ preserved | ❌ becomes `{}` |
| `BigInt` | ✅ preserved | ❌ throws |
| `undefined` | ✅ preserved | ❌ key dropped |
| Functions | ❌ throws | ❌ key dropped |
| Cycles | ✅ handled | ❌ throws |

**Use `structuredClone`.** The JSON round-trip is a legacy hack.

### 14.7 Copying with a shallow spread vs `Object.assign`

```js
const target = { set value(v) { this._v = v; } };

Object.assign(target, { value: 1 });   // calls the setter
const copy = { ...target, value: 1 }; // replaces the property
```

---

## 15. Template Literals & Tagged Templates

### 15.1 Basics

```js
const name = 'Jane';
const greeting = `Hello, ${name}!`;   // "Hello, Jane!"
```

### 15.2 Multi-line strings

```js
const html = `
  <div>
    <h1>${title}</h1>
  </div>
`;
```

### 15.3 Expressions and nesting

```js
const a = 1, b = 2;
`${a + b}`;              // "3"
`${`nested ${a}`}`;      // "nested 1"
`${obj.method()}`;
```

### 15.4 Escaping

```js
`\n`     // newline
`\``     // backtick
`\${`    // literal ${ — escape the dollar sign
`\\`     // backslash
```

### 15.5 The `String.raw` tag

```js
String.raw`C:\Users\name`;   // "C:\Users\name" — no escape processing
```

### 15.6 Tagged templates

A tag function receives the string parts and the interpolated values separately:

```js
function html(strings, ...values) {
  return strings.reduce((out, str, i) => {
    const value = values[i] ?? '';
    return out + str + (Array.isArray(value) ? value.join('') : value);
  }, '');
}

const name = 'Jane';
const markup = html`<p>Hello, ${name}!</p>`;
// strings = ['<p>Hello, ', '!</p>']
// values  = ['Jane']
```

### 15.7 Tag functions for sanitisation

```js
function safeHtml(strings, ...values) {
  return strings.reduce((out, str, i) => {
    const value = String(values[i] ?? '');
    return out + str + value.replace(/[&<>"']/g, (c) => ({
      '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;',
    }[c]));
  }, '');
}
```

### 15.8 `raw` in tag functions

```js
function inspect(strings, ...values) {
  console.log(strings.raw);   // the unprocessed source strings
}
```

### 15.9 Intl-style tags

```js
const usd = new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD' });

// format every interpolated number as currency, keep the literal text
function money(strings, ...values) {
  return strings.reduce((out, str, i) => {
    const value = i < values.length ? values[i] : '';
    return out + str + (typeof value === 'number' ? usd.format(value) : value);
  }, '');
}

money`Total: ${1299}`;   // "Total: $1,299.00"
```

### 15.10 `String.raw` — and why it is not for SQL

```js
const query = String.raw`
  SELECT id, name
  FROM users
  WHERE id = ${userId}
`;
```

> **⚠️ Never interpolate untrusted values into a template that ends up in SQL.** `String.raw` prevents *JavaScript* escape processing, not SQL injection. Use parameterised queries.

---

## 16. Iterators & Generators

### 16.1 The iterator protocol

An **iterable** has a `[Symbol.iterator]()` method that returns an **iterator**, which has a `next()` method returning `{ value, done }`.

```js
const iterable = {
  [Symbol.iterator]() {
    let i = 0;
    return {
      next: () => (i < 3 ? { value: i++, done: false } : { value: undefined, done: true }),
    };
  },
};

for (const value of iterable) console.log(value);   // 0, 1, 2
```

### 16.2 Generators

A generator function returns a generator — an iterator that can be **paused and resumed**.

```js
function* counter() {
  yield 1;
  yield 2;
  yield 3;
}

const gen = counter();
gen.next();   // { value: 1, done: false }
gen.next();   // { value: 2, done: false }
gen.next();   // { value: 3, done: false }
gen.next();   // { value: undefined, done: true }
```

### 16.3 Generator delegation with `yield*`

```js
function* inner() {
  yield 'a';
  yield 'b';
}

function* outer() {
  yield 'start';
  yield* inner();     // delegates to inner
  yield 'end';
}

[...outer()];   // ['start', 'a', 'b', 'end']
```

### 16.4 Generators as a control-flow tool

Generators let you express sequences without building an array:

```js
function* take(iterable, n) {
  let count = 0;
  for (const item of iterable) {
    if (count++ >= n) return;
    yield item;
  }
}

[...take([1, 2, 3, 4, 5], 3)];   // [1, 2, 3]
```

### 16.5 Two-way communication with generators

```js
function* conversation() {
  const name = yield 'What is your name?';
  const age = yield `Hello ${name}, how old are you?`;
  return `${name} is ${age}`;
}

const gen = conversation();
gen.next();                          // { value: 'What is your name?', done: false }
gen.next('Jane');                   // { value: 'Hello Jane, how old are you?', done: false }
gen.next(30);                       // { value: 'Jane is 30', done: true }
```

### 16.6 Generator `.throw()` and `.return()`

```js
gen.throw(new Error('boom'));   // throws inside the generator at the current yield
gen.return('done');              // finishes it early
```

### 16.7 Infinite generators

```js
function* naturals() {
  let n = 1;
  while (true) yield n++;
}
```

### 16.8 Async generators

```js
async function* asyncCounter() {
  yield await Promise.resolve(1);
  yield 2;
}

for await (const value of asyncCounter()) {
  console.log(value);
}
```

### 16.9 Generators are iterable

```js
function* gen() { yield 1; }

[...gen()];          // [1]
Array.from(gen());   // [1]
```

### 16.10 Custom iterables

```js
const range = {
  from: 1,
  to: 5,
  *[Symbol.iterator]() {
    for (let i = this.from; i <= this.to; i++) yield i;
  },
};

[...range];   // [1, 2, 3, 4, 5]
```

---

## 17. Symbols

### 17.1 What symbols are for

Symbols give you **unique, collision-proof** property keys.

```js
const id = Symbol('id');
const obj = { [id]: 1, name: 'Jane' };

obj[id];              // 1
obj.id;               // undefined
Object.keys(obj);     // ['name'] — symbols aren't in keys()
```

### 17.2 Well-known symbols

| Symbol | Purpose |
|---|---|
| `Symbol.iterator` | Makes an object iterable with `for...of` |
| `Symbol.asyncIterator` | Makes it async-iterable with `for await` |
| `Symbol.toPrimitive` | Custom conversion to a primitive |
| `Symbol.toStringTag` | Changes `Object.prototype.toString` output |
| `Symbol.hasInstance` | Customises `instanceof` |
| `Symbol.species` | Controls what `map`/`filter`/`slice` construct |
| `Symbol.unscopables` | Controls `with` binding (rarely used) |
| `Symbol.dispose` | Explicit resource disposal (`using`) |
| `Symbol.asyncDispose` | Async resource disposal (`await using`) |

### 17.3 `Symbol.iterator` in practice

```js
class Range {
  constructor(from, to) { this.from = from; this.to = to; }

  *[Symbol.iterator]() {
    for (let i = this.from; i <= this.to; i++) yield i;
  }
}

[...new Range(1, 5)];   // [1, 2, 3, 4, 5]
```

### 17.4 `Symbol.toPrimitive`

```js
const temp = {
  value: 20,
  [Symbol.toPrimitive](hint) {
    if (hint === 'number') return this.value;
    if (hint === 'string') return '20 degrees';
    return '20deg';
  },
};

+temp;            // 20
`${temp}`;         // "20 degrees" — template literals use the "string" hint
String(temp);     // "20 degrees"
temp + '';        // "20deg" — `+` uses the "default" hint
```

### 17.5 `Symbol.toStringTag`

```js
class MyCollection {
  get [Symbol.toStringTag]() { return 'MyCollection'; }
}

Object.prototype.toString.call(new MyCollection());   // "[object MyCollection]"
```

### 17.6 `Symbol.for` — the global registry

```js
Symbol.for('app.theme');   // the same symbol every time
Symbol('app.theme') !== Symbol('app.theme');   // true — these are different
```

`Symbol.for` searches a global registry, so the same key returns the same symbol across realms and modules.

### 17.7 `Symbol.keyFor`

```js
const s = Symbol.for('app.theme');
Symbol.keyFor(s);   // "app.theme"
Symbol.keyFor(Symbol('x'));   // undefined
```

---

## 18. Modules

### 18.1 ES modules vs CommonJS

| | ESM (`import`/`export`) | CommonJS (`require`) |
|---|---|---|
| Syntax | `import` / `export` | `require()` / `module.exports` |
| Loading | **Static** — resolved before execution | Dynamic, at runtime |
| Hoisting | Imports are hoisted | `require` runs where it appears |
| Live bindings | ✅ | ❌ (a snapshot) |
| Top-level `await` | ✅ | ❌ |
| `this` at top level | `undefined` | `module.exports` |
| Async loading | ✅ `import()` | ✅ |
| Node support | ✅ | ✅ |
| Browser support | ✅ | ❌ |

**Use ES modules.** CommonJS is still common in Node for older packages.

### 18.2 Named exports

```js
// math.js
export const PI = 3.14159;
export function area(r) { return PI * r * r; }
export default class Circle {}
```

```js
// main.js
import Circle, { PI, area } from './math.js';
import * as math from './math.js';

console.log(area(2), math.PI);
```

### 18.3 Renaming and re-exporting

```js
import { area as circleArea } from './math.js';
export { area as circleArea } from './math.js';
export * from './math.js';
export { default as Circle } from './shapes.js';
```

### 18.4 Live bindings

ES module bindings are **live** — they reflect the current value at the moment of access.

```js
// counter.js
export let count = 0;
export const increment = () => { count++; };
```

```js
// main.js
import { count, increment } from './counter.js';
console.log(count);   // 0
increment();
console.log(count);   // 1 ✅ — live binding
```

### 18.5 Dynamic `import()`

```js
const module = await import('./heavy-feature.js');
module.init();
```

```js
// Conditional loading
async function loadEditor() {
  if (userNeedsEditor) {
    const { Editor } = await import('./editor.js');
    return new Editor();
  }
  return null;
}
```

> **Dynamic `import()` is the single best code-splitting tool.** It defers the module (and its whole dependency graph) until it's actually needed.

### 18.6 `import.meta`

```js
import.meta.url;       // the module's full URL
import.meta.dirname;   // Node 20.11+, Deno
import.meta.filename;  // Node 20.11+, Deno
import.meta.resolve('./x.js');   // Node 20.6+, Bun
```

### 18.7 Import attributes

```js
// JSON modules
import data from './data.json' with { type: 'json' };

// Or dynamically
const data = await import('./data.json', { with: { type: 'json' } });
```

> **Always use `with { type: 'json' }`** for JSON modules — it's the standard syntax and required in newer engines.

### 18.8 Top-level `await`

```js
// ✅ in a module
const response = await fetch('/api/config');
const config = await response.json();

export default config;
```

This works because ES modules support top-level await — the module simply waits.

### 18.9 The module resolution order

Resolution depends on *who* is resolving:

- **Browsers and Node ESM (`import`)** — a relative specifier is a URL and must be exact, **including the extension**: `import './x.js'`. There is no extension guessing and no `index.js` lookup. Bare specifiers (`'lodash'`) need an import map in the browser, or `node_modules` in Node (using the package's `exports`).
- **CommonJS (`require`) in Node** — tries the exact path, then `.js`, `.json`, `.node`, then the path as a directory (`package.json` `main`, then `index.js`), then walks up through `node_modules`.
- **Bundlers and TypeScript's `bundler` resolution** — allow extensionless imports and directory indexes, on top of the Node rules.

### 18.10 Node's `package.json` fields

```json
{
  "name": "my-package",
  "version": "1.0.0",
  "type": "module",
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "exports": {
    ".": "./dist/index.js",
    "./utils": "./dist/utils.js"
  },
  "engines": { "node": ">=20" }
}
```

| Field | Purpose |
|---|---|
| `type` | `"module"` or `"commonjs"` — decides how `.js` files are parsed |
| `main` | The entry point (legacy) |
| `exports` | The modern entry-point map; **encapsulates** internals |
| `type: "module"` | `.js` = ESM, `.cjs` = CommonJS |
| `imports` | `#`-prefixed internal aliases |

### 18.11 Dual packages

```json
{
  "exports": {
    ".": {
      "import": "./esm/index.js",
      "require": "./cjs/index.cjs"
    }
  }
}
```

### 18.12 The browser `type="module"` behaviour

```html
<script type="module" src="app.js"></script>
```

Module scripts are:
- **Deferred** by default (like `defer`).
- Always in **strict mode**.
- Fetched with **CORS** — they must be same-origin or CORS-enabled.
- Executed in document order.
- Subject to CORS, so `file://` doesn't work.

### 18.13 Import maps in the browser

```html
<script type="importmap">
{
  "imports": {
    "lodash": "https://esm.sh/lodash@4.17.21",
    "@app/": "/src/"
  }
}
</script>
```

### 18.14 Circular dependencies

ES modules handle cycles via **live bindings**, but the initialisation order can surprise you:

```js
// a.js
import { b } from './b.js';
console.log(b);        // ⚠️ if b.js is the entry point, a.js runs first and this throws
                       //    ReferenceError: Cannot access 'b' before initialization
export const a = 'A';
```

```js
// b.js
import { a } from './a.js';
export const b = 'B';
```

**Keep dependency graphs acyclic.** If you must have a cycle, use dynamic `import()` inside a function to break it.

### 18.15 `await import()` breaks cycles

```js
async function getA() {
  const { a } = await import('./a.js');   // resolved at call time, not module-eval time
  return a;
}
```

---

## 19. The Event Loop

### 19.1 The single-threaded model

JavaScript runs your code on **one thread**. Everything else — rendering, user input, timers — is coordinated by the browser.

```
┌──────────────────────────────────────────────────┐
│  Call Stack                                      │  ← runs your synchronous code
└──────────────────────────────────────────────────┘
        ▲                    ▲
        │                    │
┌───────┴────────┐  ┌────────┴─────────────────┐
│  Microtask     │  │  Task (Macro-task) Queue │  ← setTimeout, events, I/O
│  Queue         │  │                          │
│  (Promises,    │  └──────────────────────────┘
│   queueMicro-  │
│   task, Muta-  │
│   tionObserver)│
└────────────────┘
```

### 19.2 The order of execution

1. **Synchronous code** runs to completion on the call stack.
2. When the stack is empty, the engine drains the **microtask queue** completely.
3. Then the engine takes **one** task from the task queue.
4. Repeat.

> **A microtask always runs before the next task.** This is why a promise callback beats a `setTimeout(0)`.

```js
console.log('1: sync');

setTimeout(() => console.log('2: timeout'), 0);

Promise.resolve().then(() => console.log('3: promise'));

queueMicrotask(() => console.log('4: microtask'));

console.log('5: sync');
// Output: 1, 5, 3, 4, 2
```

### 19.3 What goes in the microtask queue

| Microtasks | Tasks (macrotasks) |
|---|---|
| `Promise.then` / `catch` / `finally` callbacks | `setTimeout` / `setInterval` |
| `await` continuations | `setImmediate` (Node) |
| `queueMicrotask()` | I/O completion |
| `MutationObserver` callbacks | UI events (click, keydown, …) |
| | `MessageChannel` / `postMessage` |

Three things sit outside this table:

- `process.nextTick` (Node) has its **own queue**, drained before the promise microtasks.
- `requestAnimationFrame` callbacks run as part of the browser's **rendering step**, just before paint — not from the task queue.
- `requestIdleCallback` callbacks run in **idle periods** between frames, when the loop has nothing else to do.

### 19.4 `await` desugars to a microtask

```js
async function f() {
  console.log('a');
  await null;
  console.log('b');
}

f();
console.log('c');
// Output: a, c, b
```

```js
// Equivalent desugaring
async function f() {
  console.log('a');
  await null;
  console.log('b');
}
// ≈
function f() {
  console.log('a');
  return Promise.resolve(null).then(() => { console.log('b'); });
}
```

### 19.5 The starvation problem

Because the microtask queue is drained **completely** before the next task, a microtask that schedules another microtask **starves** the event loop — the page freezes.

```js
// ❌ Infinite loop — the page hangs
function spin() {
  queueMicrotask(spin);
}
spin();
```

### 19.6 `setTimeout` ordering

```js
setTimeout(() => console.log('A'), 0);
setTimeout(() => console.log('B'), 1);
setTimeout(() => console.log('C'), 2);
```

Timers are queued by **minimum delay**, but execution order is only guaranteed for equal delays. Browsers clamp nested timers to ≥4ms after 5 levels of nesting.

### 19.7 `requestAnimationFrame` vs `setTimeout`

```js
requestAnimationFrame((timestamp) => {
  // timestamp is the high-resolution time of the frame start
});
```

`rAF` callbacks run **just before the next paint** — the right place for visual updates. `setTimeout(fn, 16)` is *not* equivalent: it's throttled, drifts, and doesn't align to the frame.

### 19.8 The rendering pipeline

```
JavaScript → Style → Layout → Paint → Composite
   (script)  (recalc) (reflow)  (raster) (layers)
```

- **Style/Layout** are triggered by changing geometry-affecting properties.
- **Paint** is triggered by changing colours, shadows, borders.
- **Composite** is triggered by `transform`/`opacity` — the cheapest.

### 19.9 `requestIdleCallback`

```js
requestIdleCallback((deadline) => {
  while (deadline.timeRemaining() > 0 && tasks.length) {
    doWork();
  }
});
```

For low-priority work when the browser is idle. Always guard with a timeout.

### 19.10 Node's event loop phases (for contrast)

```
timers → pending callbacks → idle/prepare → poll → check (setImmediate) → close callbacks
```

`process.nextTick` runs **after** the current operation and **before** promise microtasks.

---

## 20. Promises

### 20.1 What a promise is

A promise is an object representing the **eventual result** of an asynchronous operation.

```js
const promise = new Promise((resolve, reject) => {
  setTimeout(() => resolve('done'), 1000);
});

promise.then((value) => console.log(value));   // "done"
```

### 20.2 The three states

| State | Meaning |
|---|---|
| **pending** | The operation hasn't finished |
| **fulfilled** | The operation succeeded (has a value) |
| **rejected** | The operation failed (has a reason) |

A promise is **settled** once it's fulfilled or rejected — and it can never change state again.

### 20.3 `Promise.all`

```js
const results = await Promise.all([fetchA(), fetchB(), fetchC()]);
```

- Resolves with an **array** of results, in input order.
- **Rejects immediately** if any promise rejects.
- Empty array → resolves with `[]`.

### 20.4 `Promise.allSettled`

```js
const results = await Promise.allSettled([fetchA(), fetchB()]);
// [{ status: 'fulfilled', value: … }, { status: 'rejected', reason: … }]
```

Never rejects. Use it when you want **all** results regardless of failures.

### 20.5 `Promise.race`

```js
const fastest = await Promise.race([fetchA(), fetchB()]);
```

The first promise to **settle** (fulfilled *or* rejected) wins.

### 20.6 `Promise.any`

```js
const first = await Promise.any([fetchA(), fetchB()]);
```

The first promise to **fulfill** wins. Rejects with an `AggregateError` only if *all* reject.

| Method | Resolves when | Rejects when |
|---|---|---|
| `all` | All fulfil | Any rejects |
| `allSettled` | All settle | Never |
| `race` | First settles | First rejects |
| `any` | First fulfils | All reject |

### 20.7 `Promise.any` with a fallback

```js
async function fetchWithFallback(urls) {
  return Promise.any(urls.map((url) => fetch(url)));
}
```

### 20.8 Chaining

```js
fetchUser(id)
  .then((user) => fetchPosts(user.id))
  .then((posts) => posts.filter((p) => p.published))
  .then((posts) => render(posts))
  .catch((error) => showError(error));
```

### 20.9 `.catch()` and `.finally()`

```js
promise
  .then(onFulfilled)
  .catch(onRejected)     // catches errors from the whole chain above it
  .finally(() => { /* always runs */ });
```

```js
// The ordering matters
promise
  .finally(() => cleanup())   // cleanup runs FIRST
  .catch(handleError);        // then the error handler
```

### 20.10 `Promise.withResolvers()`

```js
const { promise, resolve, reject } = Promise.withResolvers();

resolve('value');
await promise;   // "value"
```

### 20.11 `Promise.try()`

```js
// Runs a function and captures synchronous throws as rejections
const result = await Promise.try(() => JSON.parse(input));
```

> `Promise.try` is newer than the rest of the Promise API — check `caniuse.com` before shipping it, or wrap in an async IIFE:

```js
const result = await (async () => JSON.parse(input))();
```

### 20.12 The executor runs synchronously

```js
new Promise((resolve) => {
  console.log('executor');   // runs synchronously, immediately
  resolve();
});
console.log('after');
// executor, after
```

### 20.13 `new Promise` anti-pattern

```js
// ❌ Anti-pattern — there's already an async API
const user = new Promise((resolve, reject) => {
  fetch('/api/user').then(resolve, reject);
});
```

```js
// ✅
const response = await fetch('/api/user');
const user = await response.json();
```

### 20.14 Unhandled rejections

```js
window.addEventListener('unhandledrejection', (event) => {
  console.error('Unhandled rejection:', event.reason);
  event.preventDefault();
});
```

In Node:

```js
process.on('unhandledRejection', (reason) => {
  console.error('Unhandled rejection:', reason);
});
```

### 20.15 Timeouts and cancellation

```js
function withTimeout(promise, ms) {
  let timer;
  const timeout = new Promise((_, reject) => {
    timer = setTimeout(() => reject(new Error(`Timed out after ${ms}ms`)), ms);
  });

  return Promise.race([promise, timeout]).finally(() => clearTimeout(timer));
}
```

> This stops *waiting* — it does not stop the underlying work. `AbortController` (with `AbortSignal.timeout(ms)`) is the proper cancellation mechanism.

### 20.16 `AbortController`

```js
const controller = new AbortController();
const { signal } = controller;

fetch('/api/data', { signal });

controller.abort();          // cancels the fetch
signal.aborted;              // true
signal.reason;               // an AbortError (or your custom reason)
```

```js
// Combine multiple signals
const timeoutSignal = AbortSignal.timeout(5000);
const combined = AbortSignal.any([timeoutSignal, userCancelSignal]);

fetch('/api/data', { signal: combined });
```

### 20.17 Promise anti-patterns

```js
// ❌ Nested then
fetchUser().then((user) => {
  fetchPosts(user.id).then((posts) => {
    render(posts);
  });
});

// ❌ forEach with promises
urls.forEach(async (url) => {
  const res = await fetch(url);   // fires in parallel, but you can't await them
});

// ✅
const results = await Promise.all(
  urls.map(async (url) => (await fetch(url)).json())
);
```

---

## 21. async / await

### 21.1 The basics

```js
async function getUser(id) {
  const response = await fetch(`/api/users/${id}`);
  if (!response.ok) {
    throw new Error(`HTTP ${response.status}`);
  }
  return response.json();   // the resolved value is awaited for you
}
```

### 21.2 `async` always returns a promise

```js
async function f() { return 1; }
f() instanceof Promise;   // true

async function g() { throw new Error('boom'); }
g();                      // returns a rejected promise, doesn't throw synchronously
```

### 21.3 `await` unwraps promises recursively

```js
const value = await Promise.resolve(Promise.resolve(Promise.resolve(42)));
// 42
```

### 21.4 Sequential vs parallel

```js
// ❌ Sequential — total time = sum
const a = await slow(1000);
const b = await slow(1000);   // 2 seconds total

// ✅ Parallel — total time = the slowest
const [a, b] = await Promise.all([slow(1000), slow(1000)]);   // 1 second
```

### 21.5 `for await...of`

```js
for await (const chunk of stream) {
  await process(chunk);
}
```

### 21.6 `try`/`catch` with `await`

```js
async function load() {
  try {
    const res = await fetch('/api/data');
    return await res.json();
  } catch (error) {
    console.error(error);
    return null;
  } finally {
    spinner.hide();
  }
}
```

### 21.7 The `return` vs `return await` trap

```js
// ❌ Without `await`, the promise leaves the function before it settles —
//    a later rejection is NOT caught here
async function f() {
  try {
    return mightReject();
  } catch (error) {
    return 'fallback';     // never runs for an async failure
  } finally {
    cleanup();             // runs BEFORE mightReject() has finished
  }
}
```

Inside `try`, use `return await` so the `catch` and `finally` blocks apply to the awaited result. (Also: a `return` or `throw` inside `finally` overrides whatever the `try`/`catch` produced — avoid it.)

```js
// ✅ Rethrow if you want the error to propagate
async function f() {
  try {
    return await mightThrow();
  } catch (error) {
    handle(error);
    throw error;      // rethrow
  } finally {
    cleanup();
  }
}
```

### 21.8 Top-level await

```js
// ✅ in a module
const config = await fetch('/api/config').then((r) => r.json());
```

### 21.9 Async iteration protocols

```js
const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

async function* ticker() {
  let i = 0;
  while (true) {
    await sleep(1000);
    yield i++;
  }
}

for await (const tick of ticker()) {
  console.log(tick);
}
```

### 21.10 The `await` in a loop antipattern

```js
// ❌ Sequential — slow
for (const id of ids) {
  const user = await fetchUser(id);
  process(user);
}

// ✅ Parallel
const users = await Promise.all(ids.map(fetchUser));
users.forEach(process);
```

```js
// ✅ But when the tasks depend on each other, sequential is correct
let previous;
for (const id of ids) {
  previous = await fetchUser(previous?.id ?? id);
}
```

### 21.11 `async` arrow functions

```js
const getUser = async (id) => {
  const res = await fetch(`/api/users/${id}`);
  return res.json();
};
```

### 21.12 Async functions and `this`

```js
const obj = {
  name: 'Jane',
  greet: async function () {
    await sleep(100);
    return `Hi, ${this.name}`;   // ✅ `this` is still the object
  },
};
```

> Async functions reset the call stack, but `this` is captured when the function is **called**, not when the continuation runs. `this` behaves normally.

### 21.13 Don't `await` in a loop for independent work

```js
// ❌ Awaiting inside a loop serialises everything
for (const url of urls) {
  results.push(await fetch(url));
}

// ✅ Start them all, then await together
const promises = urls.map((url) => fetch(url));
const responses = await Promise.all(promises);
```

### 21.14 `Promise.all` vs `allSettled` in production

```js
// If one failure should fail everything
const [config, user] = await Promise.all([getConfig(), getUser()]);

// If you want partial results
const results = await Promise.allSettled([getConfig(), getUser()]);
const config = results[0].status === 'fulfilled' ? results[0].value : defaultConfig;
```

---

## 22. Error Handling

### 22.1 `throw`

```js
throw new Error('Something went wrong');
throw 'a string';            // ❌ don't — you lose the stack
throw { code: 404 };          // ❌ don't
```

**Always throw `Error` objects** — they carry a stack trace.

### 22.2 The `Error` constructor

```js
const error = new Error('Failed to load user');
error.message;   // "Failed to load user"
error.name;      // "Error"
error.stack;     // the stack trace
```

### 22.3 `Error.cause`

```js
try {
  await loadUser();
} catch (error) {
  throw new Error('Failed to load the dashboard', { cause: error });
}
```

The original error is preserved in `error.cause` — essential for good error chains.

### 22.4 Custom error classes

```js
class HttpError extends Error {
  constructor(status, url, options) {
    super(`HTTP ${status} for ${url}`, options);
    this.name = 'HttpError';
    this.status = status;
    this.url = url;
  }
}

class ValidationError extends Error {
  constructor(errors) {
    super('Validation failed');
    this.name = 'ValidationError';
    this.errors = errors;
  }
}
```

### 22.5 `instanceof` and `error.name`

```js
try {
  await fetchData();
} catch (error) {
  if (error instanceof HttpError && error.status === 404) {
    showNotFound();
  } else if (error instanceof ValidationError) {
    showFieldErrors(error.errors);
  } else {
    throw error;   // rethrow unknown errors
  }
}
```

> **Always rethrow unknown errors.** Swallowing them hides bugs.

### 22.6 `try`/`catch`/`finally`

```js
function process() {
  try {
    risky();
  } catch (error) {
    console.error(error);
  } finally {
    cleanup();   // always runs, even after a throw
  }
}
```

### 22.7 `finally` and control flow

```js
function f() {
  try {
    return 'from try';
  } finally {
    return 'from finally';   // ⚠️ overrides the try's return!
  }
}
f();   // "from finally"
```

> **Never `return` or `throw` inside `finally`** — it silently discards the original result or error.

### 22.8 Errors in callbacks aren't caught by `try`

```js
try {
  setTimeout(() => { throw new Error('boom'); }, 0);   // ❌ not caught
} catch (error) {
  // never runs
}
```

```js
// ✅ Wrap the callback body
setTimeout(() => {
  try { risky(); } catch (error) { handle(error); }
}, 0);
```

### 22.9 `Promise.all` vs `allSettled` for error handling

```js
// One rejection cancels the whole thing
await Promise.all([a(), b(), c()]);   // ❌ rejects if any fail

// Collect all results and their errors
const results = await Promise.allSettled([a(), b(), c()]);
const errors = results.filter((r) => r.status === 'rejected').map((r) => r.reason);
```

### 22.10 Global error handlers

```js
// Browser
window.addEventListener('error', (event) => {
  console.error(event.error ?? event.message);
});

window.addEventListener('unhandledrejection', (event) => {
  console.error('Unhandled rejection:', event.reason);
});
```

```js
// Node
process.on('uncaughtException', (error) => {
  console.error(error);
  process.exit(1);   // the process is in an undefined state — exit
});

process.on('unhandledRejection', (reason) => {
  console.error(reason);
});
```

> **`uncaughtException` is a last resort.** The process state is undefined after one — log it and exit so a supervisor restarts you.

### 22.11 `AggregateError`

```js
try {
  await Promise.any([rejectA(), rejectB()]);
} catch (error) {
  error instanceof AggregateError;   // true
  error.errors;                      // [reasonA, reasonB]
}
```

### 22.12 `cause` chains in practice

```js
class AppError extends Error {
  constructor(message, options) {
    super(message, options);
    this.name = 'AppError';
  }
}

async function loadDashboard() {
  try {
    const res = await fetch('/api/dashboard');
    if (!res.ok) throw new HttpError(res.status, '/api/dashboard');
    return await res.json();
  } catch (error) {
    throw new AppError('Dashboard failed to load', { cause: error });
  }
}
```

### 22.13 Optional catch binding

```js
try {
  risky();
} catch {
  // no binding needed
}
```

### 22.14 Assertion-style helpers

```js
function assert(condition, message = 'Assertion failed') {
  if (!condition) throw new Error(message);
}

assert(user.isAdmin, 'Only admins can do this');
```

---

## 23. Classes

### 23.1 Class syntax

```js
class User {
  constructor(name, email) {
    this.name = name;
    this.email = email;
  }

  greet() {
    return `Hi, ${this.name}`;
  }

  static create(name) {
    return new User(name, `${name.toLowerCase()}@example.com`);
  }
}

const jane = new User('Jane', 'jane@example.com');
jane.greet();                     // "Hi, Jane"
User.create('Bob');               // a new User
```

### 23.2 Class fields

```js
class User {
  name = 'Anonymous';        // an instance field
  #id = crypto.randomUUID(); // a private field
  static version = '1.0';    // a static field

  get id() { return this.#id; }
}

const u = new User();
u.name;            // "Anonymous"
User.version;      // "1.0"
```

Class fields are installed on the instance **before the constructor body runs** (after `super()`).

### 23.3 Private fields — `#`

```js
class Account {
  #balance = 0;

  deposit(amount) {
    if (amount <= 0) throw new Error('Amount must be positive');
    this.#balance += amount;
  }

  get balance() { return this.#balance; }
}

const account = new Account();
account.deposit(100);
account.balance;      // 100
account.#balance;     // ❌ SyntaxError — genuinely private, not just convention
```

> **`#` fields are enforced by the engine**, not by convention. They cannot be accessed from outside the class body — not via `account['_balance']`, not via `Object.keys()`, not via `JSON.stringify()`.

```js
Object.keys(account);            // []
JSON.stringify(account);          // "{}"
```

### 23.4 Private static members and static blocks

```js
class Registry {
  static #instances = new Map();

  static {
    // runs once when the class is defined
    Registry.#instances.set('default', new Registry());
  }

  static get(key) {
    return Registry.#instances.get(key);
  }
}
```

### 23.5 Getters and setters

```js
class Temperature {
  #celsius = 0;

  get fahrenheit() {
    return this.#celsius * 1.8 + 32;
  }

  set fahrenheit(value) {
    this.#celsius = (value - 32) / 1.8;
  }
}

const temp = new Temperature();
temp.fahrenheit = 212;
temp.celsius;   // undefined — use the getter
```

### 23.6 Inheritance

```js
class Animal {
  constructor(name) {
    this.name = name;
  }

  speak() {
    return `${this.name} makes a sound.`;
  }
}

class Dog extends Animal {
  constructor(name, breed) {
    super(name);              // MUST call super() before using `this`
    this.breed = breed;
  }

  speak() {
    return `${this.name} barks.`;
  }
}

const rex = new Dog('Rex', 'Beagle');
rex.speak();     // "Rex barks."
rex instanceof Dog;     // true
rex instanceof Animal;  // true
```

### 23.7 `super`

```js
class Dog extends Animal {
  speak() {
    return super.speak() + ' (and wags its tail)';
  }
}
```

`super.method()` calls the parent's method with the **current `this`**.

### 23.8 Extending built-ins

```js
class MyArray extends Array {
  get average() {
    return this.reduce((a, b) => a + b, 0) / this.length;
  }
}

const nums = MyArray.from([1, 2, 3]);
nums.average;   // 2
```

```js
class ValidationError extends Error {
  constructor(errors) {
    super('Validation failed');
    this.name = 'ValidationError';
    this.errors = errors;
  }
}
```

### 23.9 `instanceof` and `Symbol.hasInstance`

```js
class Even {
  static [Symbol.hasInstance](n) {
    return n % 2 === 0;
  }
}

2 instanceof Even;   // true
3 instanceof Even;   // false
```

### 23.10 Class expressions and mixins

```js
const Named = (Base) => class extends Base {
  constructor(...args) {
    super(...args);
    this.name = args[0];
  }
};

class Person extends Named(Animal) {}
```

### 23.11 The `this` problem in class methods

```js
class Button {
  constructor() {
    this.handleClick = this.handleClick.bind(this);   // old way
  }
  handleClick() { return this; }
}
```

```js
class Button {
  handleClick = () => { return this; };   // ✅ modern way — bound per instance
}
```

### 23.12 `Object.freeze` on instances

```js
class Config {
  constructor(values) {
    Object.assign(this, values);
    Object.freeze(this);
  }
}
```

### 23.13 Brand checks with `in`

```js
class Queue {
  #items = [];

  enqueue(item) { this.#items.push(item); }

  static isQueue(value) {
    return #items in value;   // true only for objects constructed by this class
  }
}

Queue.isQueue(new Queue());                     // true
Queue.isQueue(Object.create(Queue.prototype));  // false — no private field
```

`#field in obj` (ES2022) is more reliable than `instanceof`, which only inspects the prototype chain and can be fooled by `Object.create` or `Symbol.hasInstance`.

### 23.14 Static inheritance

```js
class Base {
  static create() { return new this(); }   // `this` is the subclass
}

class Sub extends Base {}
Sub.create() instanceof Sub;   // true
```

---

## 24. Prototypes & Inheritance

### 24.1 Every object has a prototype

```js
const user = { name: 'Jane' };

Object.getPrototypeOf(user);        // Object.prototype
user.toString();                    // inherited from Object.prototype
'toString' in user;                 // true
user.hasOwnProperty('toString');    // false
```

### 24.2 The prototype chain

```
user → Object.prototype → null                      (object literal)
jane → User.prototype → Object.prototype → null     (class or constructor instance)
```

```js
const user = { name: 'Jane' };
const proto = Object.getPrototypeOf(user);   // Object.prototype
Object.getPrototypeOf(proto);                // null — the end of the chain
```

### 24.3 `__proto__` vs `getPrototypeOf`

```js
obj.__proto__;                  // legacy accessor, discouraged
Object.getPrototypeOf(obj);     // ✅ the standard way
Object.setPrototypeOf(obj, p);  // ✅ (slow — it deoptimises the object)
```

> **Don't use `__proto__`.** Use `Object.getPrototypeOf` / `Object.setPrototypeOf`, or `Object.create(proto)`.

### 24.4 `Object.create`

```js
const proto = { greet() { return `Hi, ${this.name}`; } };
const user = Object.create(proto);
user.name = 'Jane';
user.greet();     // "Hi, Jane"
```

### 24.5 The prototype chain and property lookup

```js
const animal = { speak() { return 'sound'; } };
const dog = Object.create(animal);
dog.speak();          // "sound" — found on the prototype
dog.hasOwnProperty('speak');   // false
```

### 24.6 `hasOwn` vs `in`

```js
'toString' in obj;                 // true  (inherited)
Object.hasOwn(obj, 'toString');    // false (own only)
```

### 24.7 Methods are just properties

```js
const user = {
  name: 'Jane',
  greet() { return `Hi, ${this.name}`; },
};

user.greet;                      // the function
Object.hasOwn(user, 'greet');    // true — in an object literal, the method is an OWN property

class User { greet() { } }
const u = new User();
Object.hasOwn(u, 'greet');                     // false
u.greet === User.prototype.greet;              // true — class methods live on the prototype
```

### 24.8 Shadowing

An own property **shadows** the prototype's:

```js
function User(name) { this.name = name; }
User.prototype.greet = function () { return `Hi, ${this.name}`; };

const u = new User('Jane');
u.greet();            // "Hi, Jane" — 'this' is u
```

### 24.9 `call`, `apply`, `bind` with prototypes

```js
function User(name) { this.name = name; }
User.prototype.greet = function () { return `Hi, ${this.name}`; };

const greet = User.prototype.greet;
greet.call({ name: 'Bob' });      // "Hi, Bob"
greet.apply({ name: 'Bob' });     // "Hi, Bob"
greet.bind({ name: 'Bob' })();    // "Hi, Bob"
```

### 24.10 `new` — what it actually does

```js
function User(name) {
  this.name = name;
}

const u = new User('Jane');
```

`new User('Jane')` does roughly:

1. Create an empty object with `User.prototype` as its prototype.
2. Call `User` with `this` bound to that object.
3. Return the object (unless the constructor returns another object).

```js
function myNew(target, ...args) {
  const instance = Object.create(target.prototype);    // step 1
  const result = target.apply(instance, args);         // step 2
  return (typeof result === 'object' && result !== null) || typeof result === 'function'
    ? result                                           // step 3
    : instance;
}
```

(This sketch works for constructor **functions**; a `class` cannot be called without `new`, which is what `Reflect.construct` is for.)

### 24.11 `Reflect.construct`

```js
class Animal {
  constructor(name) { this.name = name; }
}

class Dog extends Animal {
  constructor(name, breed) {
    super(name);
    this.breed = breed;
  }
}

// Construct Dog with Animal's constructor
const weird = Reflect.construct(Animal, ['Rex'], Dog);
weird instanceof Dog;      // true
```

### 24.12 `instanceof` and `Symbol.hasInstance`

```js
[] instanceof Array;          // true
[] instanceof Object;         // true
```

`a instanceof B` walks the **prototype chain of the left-hand side** (`a`), looking for `B.prototype`. A class can customise the check with a static `[Symbol.hasInstance]` method.

### 24.13 `Object.setPrototypeOf` — a performance warning

```js
Object.setPrototypeOf(obj, newProto);   // deoptimises obj
```

Changing a prototype after creation forces the engine to discard its hidden-class optimisations. Use `Object.create()` instead.

### 24.14 Delegation vs inheritance

```js
// Inheritance — the object IS-A Animal
class Dog extends Animal {}

// Delegation — the object HAS-A behaviour
const dog = {
  name: 'Rex',
  speak: Animal.prototype.speak,
};
```

Delegation (composition) is usually more flexible than inheritance.

### 24.15 `Object.getOwnPropertyNames` vs `keys`

```js
Object.getOwnPropertyNames(obj);   // own string keys, including non-enumerable
Object.keys(obj);                   // own ENUMERABLE string keys only
Object.getOwnPropertyDescriptors(obj);
```

### 24.16 Property descriptors

```js
const obj = {};
Object.defineProperty(obj, 'ro', { value: 42, writable: false, enumerable: true, configurable: false });

Object.getOwnPropertyDescriptor(obj, 'ro');
// { value: 42, writable: false, enumerable: true, configurable: false }
```

### 24.17 Getters on the prototype

```js
class Temperature {
  #c = 0;
  get fahrenheit() { return this.#c * 1.8 + 32; }
}
```

---

## 25. Regular Expressions

### 25.1 Creating a regex

```js
const re = /pattern/flags;
const re2 = new RegExp('pattern', 'flags');   // needed when the pattern is dynamic
```

### 25.2 Flags

| Flag | Meaning |
|---|---|
| `g` | Global — find all matches |
| `i` | Case-insensitive |
| `m` | `^` and `$` match line boundaries |
| `s` | `.` matches newlines (`dotAll`) |
| `u` | Unicode mode — proper handling of code points and `\p{…}` |
| `v` | Unicode sets mode — the successor to `u`, with set operations |
| `y` | Sticky — match only at `lastIndex` |

> **Use the `u` flag** (or `v`) for user-supplied text. Without it, the regex operates on UTF-16 code units, which splits emoji and astral characters.

```js
/\p{Script=Latin}/u.test('café');      // true
/\p{Emoji_Presentation}/u.test('👍');   // true
```

### 25.3 `test()`

```js
/\d+/.test('abc123');   // true
```

### 25.4 `exec()` and `match()`

```js
const re = /(\d{4})-(\d{2})-(\d{2})/;
const match = re.exec('2026-11-13');

match[0];      // "2026-11-13" — the whole match
match[1];      // "2026"      — capture group 1
match.index;   // 0
match.input;   // "2026-11-13"
match.groups;  // undefined (no named groups)
```

### 25.5 `matchAll` for global matching

```js
const re = /(\w+)@(\w+)/g;
const text = 'a@b and c@d';

for (const match of text.matchAll(re)) {
  console.log(match[1], match[2]);
}
```

> `String.match()` with a `g` flag returns an array of full matches only — no capture groups. Use `matchAll()` when you need the groups.

### 25.6 Named capture groups

```js
const re = /(?<year>\d{4})-(?<month>\d{2})-(?<day>\d{2})/;
const match = re.exec('2026-11-13');

match.groups.year;    // "2026"
match.groups.month;   // "11"
match.groups.day;     // "13"
```

### 25.7 Common patterns

```js
// Email (a reasonable approximation, not a full RFC 5322 parser)
const email = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

// URL
const url = /^https?:\/\/[^\s]+$/;

// Phone (international-ish)
const phone = /^\+?[\d\s()-]{7,}$/;

// IPv4
const ipv4 = /^(\d{1,3}\.){3}\d{1,3}$/;

// Hex colour
const hex = /^#([0-9a-f]{3}|[0-9a-f]{6})$/i;

// ISO date
const isoDate = /^\d{4}-\d{2}-\d{2}$/;
```

> **Don't build a validator with one mega-regex.** Use HTML's `type="email"` and `pattern` attribute for form validation, or a library like Zod.

### 25.8 `replace` and `replaceAll`

```js
'2026-11-13'.replace(/(\d{4})-(\d{2})-(\d{2})/, '$3/$2/$1');   // "13/11/2026"
'2026-11-13'.replace(/(\d{4})-(\d{2})-(\d{2})/, '$3/$2/$1');   // only the first match

'banana'.replaceAll('a', 'o');       // "bonono"
'banana'.replaceAll(/a/g, 'o');     // "bonono" — needs the g flag
```

### 25.9 The `$` substitution patterns

| Pattern | Meaning |
|---|---|
| `$$` | A literal `$` |
| `$&` | The matched substring |
| `` $` `` | The portion before the match |
| `$'` | The portion after the match |
| `$1`…`$9` | Capture groups |
| `$<name>` | A named capture group |

### 25.10 Lookahead and lookbehind

```js
/\d+(?=px)/.test('50px');     // true  — followed by 'px'
/(?<=\$)\d+/.exec('$50');    // ['50'] — preceded by '$'
/(?!foo)/.test('bar');       // true  — not followed by 'foo'
```

### 25.11 Lazy vs greedy quantifiers

```js
/<.+>/.exec('<a><b>')[0];     // "<a><b>"  ← greedy
/<.+?>/.exec('<a><b>')[0];    // "<a>"     ← lazy
```

### 25.12 Useful methods

```js
'  trim  '.trim();                    // "trim"
'hello world'.split(' ');             // ['hello', 'world']
'hello'.includes('ell');              // true
'hello'.startsWith('he');             // true
'hello'.at(-1);                       // 'o'
'Hello'.toLowerCase();
'a-b-c'.replaceAll('-', '_');
```

```js
// Escaping for regex
const escapeRegExp = (str) => str.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
```

### 25.13 The `RegExp` `exec` loop gotcha

With the `g` flag, `exec` is **stateful** — it remembers `lastIndex`:

```js
const re = /a/g;
re.exec('aaa');   // { value: 'a', index: 0 }
re.exec('aaa');   // { value: 'a', index: 1 }
re.exec('aaa');   // { value: 'a', index: 2 }
re.exec('aaa');   // null
re.exec('aaa');   // { value: 'a', index: 0 }  ← it resets!
```

**Never reuse a `g` regex across calls** — create a new one, or reset `re.lastIndex = 0`.

### 25.14 Regex denial of service (ReDoS)

A regex with nested quantifiers can backtrack exponentially:

```js
// ❌ Vulnerable — catastrophic backtracking
/^(a+)+$/.test('a'.repeat(30) + 'b');

// ✅ Safer
/^(a+)$/.test('a'.repeat(30) + 'b');
```

**Never build a regex from untrusted input.** Escape it, or use a length-limited check.

---

## 26. Working with Data

### 26.1 `JSON.parse` and `JSON.stringify`

```js
const obj = { name: 'Jane', tags: ['a', 'b'] };
const json = JSON.stringify(obj);       // '{"name":"Jane","tags":["a","b"]}'
const back = JSON.parse(json);           // { name: 'Jane', tags: ['a', 'b'] }
```

```js
// Formatting
JSON.stringify(obj, null, 2);            // pretty-printed

// Filtering
JSON.stringify(obj, ['name']);           // '{"name":"Jane"}'

// A replacer function
JSON.stringify(obj, (key, value) =>
  typeof value === 'function' ? undefined : value
);
```

### 26.2 What JSON can't represent

| Type | Result |
|---|---|
| `undefined` | Key omitted in objects, `null` in arrays |
| `Function` | Omitted |
| `Symbol` | Omitted |
| `BigInt` | ❌ **Throws `TypeError`** |
| `Date` | Converted to an ISO string |
| `Map` / `Set` | `{}` |
| `RegExp` | `{}` |
| `NaN` / `Infinity` | `null` |
| Circular references | ❌ **Throws `TypeError`** |

```js
JSON.stringify({ a: 1n });   // ❌ TypeError: Do not know how to serialize a BigInt
JSON.stringify({ a: 1, b: undefined, c: () => {} });   // '{"a":1}'
```

### 26.3 `toJSON`

```js
class Money {
  constructor(amount) { this.amount = amount; }
  toJSON() { return { amount: this.amount, currency: 'EUR' }; }
}

JSON.stringify(new Money(10));   // '{"amount":10,"currency":"EUR"}'
```

### 26.4 `JSON.parse` edge cases

```js
JSON.parse('');            // ❌ SyntaxError
JSON.parse('undefined');   // ❌ SyntaxError
JSON.parse('{"a":1,}');    // ❌ SyntaxError (trailing comma)
JSON.parse('{"a":1} extra');   // ❌ SyntaxError
```

```js
// Safe parsing
function safeParse(json, fallback = null) {
  try {
    return JSON.parse(json);
  } catch {
    return fallback;
  }
}
```

### 26.5 `Date`

```js
const now = new Date();
const date = new Date('2026-11-13');
const date2 = new Date(2026, 10, 13);   // ⚠️ month is 0-indexed!
const date3 = new Date('2026-11-13T10:30:00Z');   // ISO — unambiguous
```

> **Prefer ISO 8601 strings** (`'2026-11-13'` or `'2026-11-13T10:30:00Z'`). They're unambiguous across engines; `'2026-11-13'` is parsed as **UTC**, while `'2026/11/13'` is parsed as **local time**.

```js
date.getFullYear();      // 2026  (local)
date.getUTCFullYear();   // 2026  (UTC)
date.toISOString();      // "2026-11-13T00:00:00.000Z"
date.getTime();          // milliseconds since the epoch
Date.now();              // current timestamp
```

### 26.6 Date arithmetic

```js
const tomorrow = new Date();
tomorrow.setDate(tomorrow.getDate() + 1);

const inTwoHours = Date.now() + 2 * 60 * 60 * 1000;

const diffDays = Math.floor((date2 - date1) / 86_400_000);
```

### 26.7 `Intl.DateTimeFormat`

```js
new Intl.DateTimeFormat('fr-FR', { dateStyle: 'long' })
  .format(new Date('2026-11-13'));
// "13 novembre 2026"

new Intl.DateTimeFormat('en-GB', {
  dateStyle: 'medium',
  timeStyle: 'short',
}).format(new Date('2026-11-13T10:30:00Z'));
// "13 Nov 2026, 10:30"
```

### 26.8 `Intl.NumberFormat`

```js
new Intl.NumberFormat('de-DE', { style: 'currency', currency: 'EUR' }).format(1234.5);
// "1.234,50 €"

new Intl.NumberFormat('en', { notation: 'compact' }).format(1_500_000);
// "1.5M"

new Intl.NumberFormat('en', { minimumFractionDigits: 2 }).format(3);
// "3.00"
```

### 26.9 `Intl.RelativeTimeFormat`

```js
new Intl.RelativeTimeFormat('en', { numeric: 'auto' }).format(-3, 'day');
// "3 days ago"
```

### 26.10 `Intl.ListFormat` and `Intl.PluralRules`

```js
new Intl.ListFormat('en', { style: 'long', type: 'conjunction' })
  .format(['HTML', 'CSS', 'JavaScript']);
// "HTML, CSS, and JavaScript"

new Intl.PluralRules('en').select(1);   // "one"
new Intl.PluralRules('en').select(2);   // "other"
```

### 26.11 `Intl.Segmenter` — word and grapheme boundaries

```js
const segmenter = new Intl.Segmenter('en', { granularity: 'word' });
[...segmenter.segment('Hello, world!')].map((s) => s.segment);
// ['Hello', ',', ' ', 'world', '!']

const graphemes = new Intl.Segmenter('en', { granularity: 'grapheme' });
[...graphemes.segment('👍🏽')];   // ['👍🏽'] — one grapheme, not two code points
```

### 26.12 `Intl.DurationFormat`

```js
new Intl.DurationFormat('en', { style: 'long' }).format({ hours: 2, minutes: 30 });
// "2 hours, 30 minutes"
```

### 26.13 `Intl.Collator` — proper sorting

```js
const collator = new Intl.Collator('de');
['Zoë', 'Adam', 'Émile', 'Bär'].sort(collator.compare);
// ['Adam', 'Bär', 'Émile', 'Zoë']

const numCollator = new Intl.Collator('en', { numeric: true });
['item10', 'item2'].sort(numCollator.compare);
// ['item2', 'item10']  ← numeric-aware
```

### 26.14 `Intl.getCanonicalLocales`

```js
Intl.getCanonicalLocales('EN-us');   // ['en-US']
```

### 26.15 `Temporal` — the future date API

The `Temporal` API is a much better replacement for `Date`, with no mutation surprises and explicit time zones.

```js
// Temporal.PlainDate
const today = Temporal.PlainDate.from('2026-11-13');
today.add({ days: 7 }).toString();   // "2026-11-20"

// Temporal.Instant — an exact point in time
const instant = Temporal.Instant.fromEpochMilliseconds(Date.now());

// Temporal.ZonedDateTime
const zoned = Temporal.ZonedDateTime.from('2026-11-13T10:30:00[Europe/Paris]');
zoned.add({ hours: 2 }).toString();
```

> `Temporal` is a finished (Stage 4) proposal and ships in Firefox 139+, Chrome 144+ and Node 26, but not yet in every browser your users may have. Check `caniuse.com` before relying on it, load a polyfill such as `temporal-polyfill`, or keep using `Date` with `Intl` for formatting.

### 26.16 `Math`

```js
Math.max(1, 2, 3);        // 3
Math.min();               // Infinity
Math.round(2.5);          // 3
Math.round(-2.5);         // -2  (rounds toward +Infinity)
Math.trunc(-2.7);         // -2
Math.floor(-2.7);         // -3
Math.ceil(-2.7);          // -2
Math.abs(-5);             // 5
Math.sign(-5);            // -1
Math.pow(2, 10);          // 1024  (or 2 ** 10)
Math.sqrt(16);            // 4
Math.cbrt(27);            // 3
Math.hypot(3, 4);         // 5
Math.random();            // 0..1
```

> **`Math.clamp` is a proposal, not shipped.** Use `Math.min(Math.max(value, min), max)` for now.

```js
const clamp = (value, min, max) => Math.min(Math.max(value, min), max);
```

### 26.17 `Math.random()` is not crypto-secure

```js
// ❌ Not cryptographically secure
const token = Math.random().toString(36);

// ✅ Use the Web Crypto API
const bytes = crypto.getRandomValues(new Uint8Array(32));
const token = Array.from(bytes, (b) => b.toString(16).padStart(2, '0')).join('');
```

### 26.18 Number precision

```js
0.1 + 0.2 === 0.3;                 // false
Math.abs(0.1 + 0.2 - 0.3) < 1e-10; // true
(0.1 + 0.2).toFixed(2);            // "0.30"
```

```js
// For money, work in integer cents
const priceInCents = 1999;
const total = items.reduce((sum, i) => sum + i.priceInCents, 0);
```

### 26.19 `Number.parseFloat` vs `parseFloat`

```js
Number.parseFloat('3.14');   // ✅ the Number namespace version
Number.parseInt('42', 10);
Number.isInteger(1.0);       // true
Number.isSafeInteger(2 ** 53);  // false
```

### 26.20 `parseInt` and the radix

```js
parseInt('08');        // 8 in modern engines — but always be explicit
parseInt('08', 10);    // ✅ always pass the radix
parseInt('0x1F', 16);  // 31
```

---

## 27. The DOM

### 27.1 Selecting elements

```js
document.querySelector('.card');          // the first match
document.querySelectorAll('.card');       // a static NodeList
document.getElementById('app');
document.getElementsByClassName('card');  // a LIVE HTMLCollection
document.getElementsByTagName('div');     // LIVE
```

`querySelectorAll` returns a **static** `NodeList`; `getElementsBy*` return **live** collections that update as the DOM changes.

### 27.2 Traversing

```js
element.parentElement;
element.children;               // element children only
element.childNodes;             // includes text nodes
element.firstElementChild;
element.nextElementSibling;
element.closest('.card');       // nearest ancestor (or self) matching
element.matches('.active');
```

### 27.3 Creating elements

```js
const li = document.createElement('li');
li.className = 'item';
li.textContent = 'Hello';

const fragment = document.createDocumentFragment();
fragment.append(li);
list.append(fragment);   // one insertion
```

### 27.4 Attributes and properties

```js
element.getAttribute('href');
element.setAttribute('href', '/new');
element.removeAttribute('disabled');
element.hasAttribute('disabled');

element.classList.add('active');
element.classList.remove('active');
element.classList.toggle('active', force);
element.classList.replace('old', 'new');
element.classList.contains('active');

element.dataset.userId = '42';    // → data-user-id="42"
```

> **Attribute vs property:** attributes are the markup, properties are the live state. `input.getAttribute('checked')` returns the *initial* value; `input.checked` returns the current one.

### 27.5 Styles

```js
element.style.color = 'red';
element.style.setProperty('--custom', 'blue');
element.classList.add('active');    // ✅ prefer classes over inline styles
```

### 27.6 Text content vs `innerHTML`

```js
element.textContent = 'Hello';      // ✅ safe — never parses HTML
element.innerHTML = '<b>Hi</b>';    // ⚠️ parses HTML — XSS risk
```

### 27.7 `innerHTML` sanitisation

```js
import DOMPurify from 'dompurify';
element.innerHTML = DOMPurify.sanitize(untrustedHtml);
```

### 27.8 The `<template>` element

```html
<template id="row-template">
  <tr><td class="name"></td><td class="email"></td></tr>
</template>
```

```js
const template = document.querySelector('#row-template');
const row = template.content.cloneNode(true);
row.querySelector('.name').textContent = user.name;   // safe
```

### 27.9 Reading layout

```js
const rect = element.getBoundingClientRect();
// { x, y, width, height, top, right, bottom, left }

element.offsetWidth;    // border-box width (integer)
element.clientWidth;    // padding-box width (excludes the scrollbar)
element.scrollHeight;   // full content height
element.scrollTop;      // current scroll offset
```

### 27.10 MutationObserver

```js
const observer = new MutationObserver((mutations) => {
  for (const mutation of mutations) {
    console.log(mutation.type, mutation.target, mutation.addedNodes);
  }
});

observer.observe(container, {
  childList: true,
  subtree: true,
  attributes: true,
  characterData: true,
});
```

### 27.11 `IntersectionObserver`

```js
const observer = new IntersectionObserver(
  (entries) => {
    for (const entry of entries) {
      entry.target.classList.toggle('is-visible', entry.isIntersecting);
    }
  },
  { threshold: 0.1 }
);

document.querySelectorAll('.reveal').forEach((el) => observer.observe(el));
```

### 27.12 `ResizeObserver`

```js
const observer = new ResizeObserver((entries) => {
  for (const entry of entries) {
    const { width, height } = entry.contentRect;
    console.log(entry.target.id, width, height);
  }
});
```

### 27.13 `customElements`

```js
class HelloWorld extends HTMLElement {
  constructor() {
    super();
    this.attachShadow({ mode: 'open' });   // once — attaching twice throws
  }

  connectedCallback() {                    // runs every time the element is inserted
    this.shadowRoot.textContent = `Hello, ${this.textContent}!`;
  }
}
customElements.define('hello-world', HelloWorld);
```

### 27.14 `documentFragment`

```js
const fragment = document.createDocumentFragment();
for (const item of items) {
  const li = document.createElement('li');
  li.textContent = item;
  fragment.append(li);
}
list.append(fragment);   // one reflow instead of N
```

### 27.15 Cloning nodes

```js
const copy = node.cloneNode(true);   // deep clone (with children)
const shallow = node.cloneNode(false); // just the node
```

---

## 28. Events

### 28.1 Adding and removing listeners

```js
element.addEventListener('click', handler);
element.removeEventListener('click', handler);
element.addEventListener('click', handler, { once: true });
element.addEventListener('click', handler, { signal: controller.signal });
```

### 28.2 The event object

```js
element.addEventListener('click', (event) => {
  event.type;              // "click"
  event.target;            // the element the event fired on
  event.currentTarget;     // the element the listener is attached to
  event.preventDefault();  // cancel the default action
  event.stopPropagation(); // stop bubbling
  event.defaultPrevented;  // was it prevented?
});
```

### 28.3 `target` vs `currentTarget`

```js
list.addEventListener('click', (event) => {
  event.target;        // the <li> that was clicked
  event.currentTarget; // the <ul> the listener is on
});
```

### 28.4 Event delegation

One listener on a container handles all descendants:

```js
list.addEventListener('click', (event) => {
  const button = event.target.closest('[data-action]');
  if (!button || !list.contains(button)) return;

  switch (button.dataset.action) {
    case 'delete':
      deleteItem(button.closest('li'));
      break;
  }
});
```

### 28.5 The capture phase

```js
document.addEventListener('click', handler, true);   // capture
document.addEventListener('click', handler);        // bubble (default)
```

The event flows: **capture** (document → target) → **target** → **bubble** (target → document).

### 28.6 `stopPropagation` vs `stopImmediatePropagation`

```js
event.stopPropagation();          // stops the event travelling further
event.stopImmediatePropagation(); // also stops other listeners on the SAME element
```

### 28.7 Common event types

| Category | Events |
|---|---|
| Mouse | `click`, `dblclick`, `mousedown`, `mouseup`, `mouseenter`, `mouseleave`, `mouseover`, `mouseout`, `contextmenu` |
| Keyboard | `keydown`, `keyup`, `keypress` (deprecated) |
| Form | `submit`, `change`, `input`, `focus`, `blur`, `focusin`, `focusout`, `invalid` |
| Mouse/touch | `pointerdown`, `pointerup`, `pointermove`, `touchstart`, `touchend` |
| Drag | `dragstart`, `dragover`, `drop`, `dragend` |
| Window | `scroll`, `resize`, `load`, `beforeunload`, `online`, `offline` |
| Media | `play`, `pause`, `timeupdate`, `ended` |
| Animation | `transitionend`, `animationend` |

### 28.8 Keyboard events

```js
input.addEventListener('keydown', (event) => {
  if (event.key === 'Enter') submit();
  if (event.key === 'Escape') close();
  if (event.ctrlKey && event.key === 'k') openPalette();
});
```

| Property | Meaning |
|---|---|
| `event.key` | The key's value: `'Enter'`, `'a'`, `'ArrowUp'` |
| `event.code` | The physical key: `'KeyA'`, `'Enter'` — the same on every keyboard layout |
| `event.ctrlKey` / `shiftKey` / `altKey` / `metaKey` | Modifier keys |

> **Use `event.key`** for input, **`event.code`** for physical-key shortcuts (game keys, WASD).

### 28.9 `input` vs `change`

```js
// input — fires on every keystroke
search.addEventListener('input', (e) => filter(e.target.value));

// change — fires when the value is committed (blur or Enter)
fileInput.addEventListener('change', (e) => upload(e.target.files));
```

### 28.10 Pointer events

```js
element.addEventListener('pointerdown', (event) => {
  element.setPointerCapture(event.pointerId);
});

element.addEventListener('pointermove', (event) => {
  const rect = element.getBoundingClientRect();
  const x = event.clientX - rect.left;
  const y = event.clientY - rect.top;
});
```

Pointer events unify mouse, touch, and pen.

### 28.11 Passive listeners

```js
window.addEventListener('scroll', onScroll, { passive: true });
```

A passive listener promises not to call `preventDefault()`, letting the browser scroll without waiting.

### 28.12 Aborting listeners

```js
const controller = new AbortController();

element.addEventListener('pointermove', onMove, { signal: controller.signal });

// Later — removes every listener using this signal
controller.abort();
```

### 28.13 Custom events

```js
// Dispatch
const event = new CustomEvent('user:login', {
  detail: { userId: 42 },
  bubbles: true,
});
document.dispatchEvent(event);
```

```js
// Listen
document.addEventListener('user:login', (event) => {
  console.log(event.detail.userId);
});
```

### 28.14 `CustomEvent` detail and structured cloning

```js
const payload = { a: 1 };
const event = new CustomEvent('x', { detail: payload, bubbles: true });

element.addEventListener('x', (e) => {
  e.detail === payload;   // true — `detail` is passed by reference, NOT cloned
});
element.dispatchEvent(event);
```

Structured cloning only happens when data crosses a boundary (`postMessage`, `structuredClone`, IndexedDB). Within a document, listeners receive the very same object, so treat `detail` as read-only.

### 28.15 Event listener options

```js
element.addEventListener('click', handler, {
  capture: false,
  once: false,
  passive: false,
  signal: undefined,
});
```

### 28.16 `requestAnimationFrame` for visual updates

```js
let ticking = false;

window.addEventListener('scroll', () => {
  if (ticking) return;
  ticking = true;

  requestAnimationFrame(() => {
    updatePosition();
    ticking = false;
  });
});
```

---

## 29. Networking with fetch

### 29.1 The basics

```js
const response = await fetch('/api/users');

response.status;      // 200
response.ok;         // true (status 200–299)
response.headers;     // a Headers object
response.statusText;  // "OK"

const data = await response.json();
```

> **`fetch` does not reject on 4xx/5xx.** It only rejects on network errors. Check `response.ok` yourself.

### 29.2 Methods, headers and body

```js
const response = await fetch('/api/users', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    Authorization: `Bearer ${token}`,
  },
  body: JSON.stringify({ name: 'Jane' }),
});
```

### 29.3 Query parameters

```js
const params = new URLSearchParams({ page: '2', search: 'hello world' });
const response = await fetch(`/api/users?${params}`);
```

```js
const url = new URL('/api/users', location.origin);
url.searchParams.set('page', '2');
fetch(url);
```

### 29.4 `FormData`

```js
const form = new FormData();
form.append('name', 'Jane');
form.append('avatar', fileInput.files[0]);

const response = await fetch('/api/upload', { method: 'POST', body: form });
```

> **Don't set `Content-Type` manually with `FormData`** — the browser must set it (including the multipart boundary).

### 29.5 Handling errors properly

```js
async function getUser(id) {
  const response = await fetch(`/api/users/${id}`);

  if (!response.ok) {
    const body = await response.json().catch(() => ({}));
    throw new HttpError(response.status, body.message ?? response.statusText);
  }

  return response.json();
}
```

```js
async function getUserSafe(id) {
  try {
    return { data: await getUser(id), error: null };
  } catch (error) {
    return { data: null, error };
  }
}
```

### 29.6 Timeouts with `AbortSignal.timeout`

```js
const response = await fetch('/api/slow', {
  signal: AbortSignal.timeout(5000),   // rejects with a TimeoutError
});
```

### 29.7 Cancellation with `AbortController`

```js
let controller;

async function search(query) {
  controller?.abort();                    // cancel the previous request, if any
  controller = new AbortController();     // a controller can only abort once — make a new one per request

  const response = await fetch(`/api/search?q=${encodeURIComponent(query)}`, {
    signal: controller.signal,
  });
  return response.json();
}

search('a');    // aborted by the next call → rejects with AbortError
search('ab');
```

> **Always abort superseded requests** in search-as-you-type — otherwise a slow earlier response can overwrite a fast later one.

### 29.8 Streaming a response

```js
const response = await fetch('/api/logs');

const reader = response.body.getReader();
const decoder = new TextDecoder();

while (true) {
  const { done, value } = await reader.read();
  if (done) break;
  output.textContent += decoder.decode(value, { stream: true });
}
```

### 29.9 `ReadableStream` and `Response`

```js
const stream = new ReadableStream({
  start(controller) {
    controller.enqueue(new TextEncoder().encode('chunk'));
    controller.close();
  },
});

const response = new Response(stream);
const text = await response.text();
```

### 29.10 `response.clone()`

```js
const response = await fetch('/api/data');
const clone = response.clone();       // tee the stream

const json = await response.json();
const text = await clone.text();
```

### 29.11 The `keepalive` option

```js
fetch('/api/logout', { method: 'POST', keepalive: true });
```

Sends the request even if the page is unloading — useful for analytics beacons. Capped at 64 KB.

### 29.12 `credentials`

```js
fetch('/api/me', { credentials: 'include' });   // send cookies cross-origin
```

Same-origin requests send cookies by default (`credentials: 'same-origin'`).

### 29.13 CORS

```js
fetch('https://api.example.com/data', {
  mode: 'cors',
  headers: { 'X-Requested-With': 'XMLHttpRequest' },
});
```

The **server** must send `Access-Control-Allow-Origin`. A "preflight" `OPTIONS` request happens for non-simple requests.

### 29.14 `cache` options

```js
fetch('/api/data', { cache: 'no-store' });   // never use the cache
fetch('/api/data', { cache: 'force-cache' }); // always use the cache
```

### 29.15 A reusable request helper

```js
async function api(path, options = {}) {
  const response = await fetch(`/api${path}`, {
    ...options,
    // spread options FIRST, so this merged headers object is not overwritten
    headers: { 'Content-Type': 'application/json', ...options.headers },
  });

  if (!response.ok) {
    const body = await response.json().catch(() => ({}));
    throw new ApiError(response.status, body);
  }

  return response.status === 204 ? null : response.json();
}
```

### 29.16 Retry with backoff

```js
async function fetchWithRetry(url, options = {}, retries = 3) {
  for (let attempt = 0; attempt <= retries; attempt++) {
    try {
      const response = await fetch(url, options);
      if (response.ok || response.status < 500) return response;
      throw new Error(`HTTP ${response.status}`);
    } catch (error) {
      if (attempt === retries) throw error;
      const delay = 2 ** attempt * 100 + Math.random() * 100;
      await new Promise((resolve) => setTimeout(resolve, delay));
    }
  }
}
```

> Only retry **idempotent** requests. Retrying a non-idempotent POST can duplicate the side effect.

### 29.17 The Fetch API vs `XMLHttpRequest`

`fetch` is the modern API: promises, streaming, `AbortController`, and a cleaner interface. `XMLHttpRequest` survives mainly for legacy uploads and progress events.

---

## 30. Browser APIs

### 30.1 `localStorage` and `sessionStorage`

```js
localStorage.setItem('key', JSON.stringify({ a: 1 }));
const value = JSON.parse(localStorage.getItem('key'));

localStorage.removeItem('key');
localStorage.clear();
```

| | `localStorage` | `sessionStorage` |
|---|---|---|
| Lifetime | Until cleared | Per tab |
| Scope | Same origin | Same origin + tab |
| Size | ~5–10 MB | ~5–10 MB |
| Sync API | ✅ (blocks the main thread) | ✅ |

```js
// Storage events fire in OTHER tabs
window.addEventListener('storage', (event) => {
  if (event.key === 'theme') applyTheme(event.newValue);
});
```

### 30.2 `IndexedDB`

An async, transactional key-value store for large structured data.

```js
const request = indexedDB.open('my-db', 1);

request.onupgradeneeded = (event) => {
  const db = request.result;
  if (!db.objectStoreNames.contains('users')) {
    db.createObjectStore('users', { keyPath: 'id' });
  }
};

request.onsuccess = () => {
  const db = request.result;
  const tx = db.transaction('users', 'readwrite');
  const store = tx.objectStore('users');
  store.put({ id: 1, name: 'Jane' });
};

request.onerror = () => console.error(request.error);
```

### 30.3 The Cache API

```js
const cache = await caches.open('v1');
await cache.put('/api/data', response);
const cached = await cache.match('/api/data');
```

### 30.4 `navigator.clipboard`

```js
await navigator.clipboard.writeText('copied');

// Requires a secure context and (usually) a user gesture
const text = await navigator.clipboard.readText();
```

### 30.5 The Web Crypto API

```js
// Random
const bytes = crypto.getRandomValues(new Uint8Array(16));

// Digest
const hash = await crypto.subtle.digest('SHA-256', new TextEncoder().encode('hello'));
const hex = Array.from(new Uint8Array(hash), (b) => b.toString(16).padStart(2, '0')).join('');

// HMAC
const key = await crypto.subtle.importKey('raw', keyBytes, { name: 'HMAC', hash: 'SHA-256' }, false, ['sign']);
const signature = await crypto.subtle.sign('HMAC', key, data);
```

### 30.6 Web Workers

```js
// worker.js
self.onmessage = (event) => {
  const result = heavyComputation(event.data);
  self.postMessage(result);
};
```

```js
// main.js
const worker = new Worker('/worker.js', { type: 'module' });
worker.postMessage({ data: [1, 2, 3] });
worker.onmessage = (event) => console.log(event.data);
```

### 30.7 Service Workers

```js
// sw.js
self.addEventListener('install', (event) => {
  event.waitUntil(caches.open('v1').then((cache) => cache.addAll(['/', '/app.js'])));
  self.skipWaiting();
});

self.addEventListener('activate', (event) => {
  event.waitUntil(self.clients.claim());
});

self.addEventListener('fetch', (event) => {
  event.respondWith(
    caches.match(event.request).then((cached) => cached ?? fetch(event.request))
  );
});
```

```js
// Register
if ('serviceWorker' in navigator) {
  navigator.serviceWorker.register('/sw.js');
}
```

### 30.8 `WebSocket`

```js
const socket = new WebSocket('wss://example.com/socket');

socket.addEventListener('open', () => {
  socket.send(JSON.stringify({ type: 'subscribe', channel: 'news' }));
});

socket.addEventListener('message', (event) => {
  const data = JSON.parse(event.data);
  console.log(data);
});

socket.addEventListener('close', () => {
  // reconnect with backoff
});
```

### 30.9 `BroadcastChannel`

```js
// tab-a.js
const channel = new BroadcastChannel('app');
channel.postMessage({ type: 'refresh' });

// tab-b.js
const channel = new BroadcastChannel('app');
channel.addEventListener('message', (event) => {
  if (event.data.type === 'refresh') reload();
});
```

### 30.10 `Web Share` and `Web Notifications`

```js
await navigator.share({ title: 'Check this out', url: location.href });
```

```js
if ('Notification' in window) {
  const permission = await Notification.requestPermission();
  if (permission === 'granted') {
    new Notification('Hello', { body: 'World', icon: '/icon.png' });
  }
}
```

### 30.11 `matchMedia`

```js
const query = matchMedia('(prefers-reduced-motion: reduce)');

if (query.matches) { /* … */ }

query.addEventListener('change', (event) => {
  console.log('preference changed:', event.matches);
});
```

### 30.12 `URL` and `URLSearchParams`

```js
const url = new URL('https://example.com/path?a=1&b=2#hash');
url.pathname;             // "/path"
url.searchParams.get('a'); // "1"
url.searchParams.set('c', '3');
url.hash;                 // "#hash"
url.origin;               // "https://example.com"
```

### 30.13 `fetch` with `AbortSignal.any`

```js
const timeout = AbortSignal.timeout(5000);
const userCancel = new AbortController().signal;
const combined = AbortSignal.any([timeout, userCancel]);
```

### 30.14 `structuredClone` for postMessage

```js
worker.postMessage(data);                 // postMessage already structured-clones `data`
worker.postMessage(buffer, [buffer]);     // or TRANSFER an ArrayBuffer: zero-copy, the sender loses access
```

There is no need to call `structuredClone` yourself before `postMessage` — that would copy the data twice.

### 30.15 The `Intl` APIs as a family

```js
Intl.NumberFormat
Intl.DateTimeFormat
Intl.RelativeTimeFormat
Intl.ListFormat
Intl.PluralRules
Intl.Collator
Intl.Segmenter
Intl.DurationFormat
Intl.getCanonicalLocales
```

---

## 31. Performance

### 31.1 Where time actually goes

A slow page is usually **not** slow because of JavaScript. The usual causes, in order:

1. Network: too many bytes, too many requests, no caching
2. Layout and paint: forced synchronous reflows
3. Long tasks blocking the main thread
4. JavaScript: parsing, executing, and memory pressure
5. DOM size: too many nodes

### 31.2 Avoid layout thrashing

Reading a layout property after writing a style forces the browser to recalculate layout **synchronously**.

```js
// ❌ Thrashing — read, write, read, write… in a loop
for (const item of items) {
  const height = item.offsetHeight;        // read → forces layout
  item.style.height = `${height * 2}px`;   // write → invalidates layout
}

// ✅ Batch reads, then batch writes
const heights = items.map((item) => item.offsetHeight);
items.forEach((item, i) => {
  item.style.height = `${heights[i] * 2}px`;
});
```

**Layout-triggering reads:** `offsetTop/Left/Width/Height`, `clientTop/Left/Width/Height`, `scrollTop/Left/Width/Height`, `getComputedStyle()`, `getBoundingClientRect()`, `getClientRects()`.

### 31.3 Batch DOM writes

```js
// ❌ N reflows
for (const item of items) {
  list.append(createItem(item));
}

// ✅ One reflow
const fragment = document.createDocumentFragment();
for (const item of items) {
  fragment.append(createItem(item));
}
list.append(fragment);
```

### 31.4 `requestAnimationFrame` for animation

```js
// ❌ setTimeout drifts and is throttled
function loop() {
  update();
  setTimeout(loop, 16);
}

// ✅ Synced to the paint cycle
function loop(time) {
  update(time);
  requestAnimationFrame(loop);
}
requestAnimationFrame(loop);
```

### 31.5 Long tasks

```js
// Yield to the browser between chunks
async function processAll(items) {
  for (let i = 0; i < items.length; i++) {
    process(items[i]);

    if (i % 100 === 0) {
      await new Promise((resolve) => setTimeout(resolve, 0));
    }
  }
}
```

For better control, use `scheduler.yield()` where available, or the **Web Worker** approach for genuinely heavy CPU work.

### 31.6 Move heavy work to a Web Worker

```js
const worker = new Worker(new URL('./parser.js', import.meta.url), { type: 'module' });
worker.postMessage(data);
```

Workers can't touch the DOM — they're for parsing, sorting, crypto, image processing, and similar.

### 31.7 Debounce and throttle

```js
function debounce(fn, wait = 300) {
  let timer;
  return (...args) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), wait);
  };
}

function throttle(fn, wait = 100) {
  let last = 0;
  return (...args) => {
    const now = Date.now();
    if (now - last >= wait) {
      last = now;
      fn(...args);
    }
  };
}

const search = debounce((q) => fetchResults(q));
input.addEventListener('input', (e) => search(e.target.value));
```

### 31.8 `requestIdleCallback`

```js
const idle = window.requestIdleCallback ?? ((cb) => setTimeout(() => cb({ timeRemaining: () => 50 }), 1));

idle((deadline) => {
  while (deadline.timeRemaining() > 0 && queue.length) {
    process(queue.shift());
  }
});
```

### 31.9 Code splitting with dynamic `import()`

```js
// ✅ The heavy module is only fetched when needed
async function openEditor() {
  const { Editor } = await import('./editor.js');
  return new Editor();
}
```

### 31.10 Lazy loading images and routes

```js
const observer = new IntersectionObserver((entries) => {
  for (const entry of entries) {
    if (!entry.isIntersecting) continue;
    const img = entry.target;
    img.src = img.dataset.src;
    observer.unobserve(img);
  }
});

document.querySelectorAll('img[data-src]').forEach((img) => observer.observe(img));
```

### 31.11 Cache expensive computations

```js
const cache = new Map();

function expensive(key, compute) {
  if (cache.has(key)) return cache.get(key);
  const result = compute();
  cache.set(key, result);
  return result;
}
```

### 31.12 Optimize hot loops

```js
// ❌ Property lookup in every iteration
for (let i = 0; i < arr.length; i++) {
  total += arr[i].price * arr[i].qty;
}

// ✅ Hoist the length, cache the reference
const len = arr.length;
for (let i = 0; i < len; i++) {
  const { price, qty } = arr[i];
  total += price * qty;
}
```

Modern JIT engines optimise much of this away — measure before micro-optimising.

### 31.13 `Map` and `Set` for large collections

```js
// ❌ Objects with many dynamic keys are slow
const cache = {};
cache[`user-${id}`] = value;

// ✅ Map is designed for this
const cache = new Map();
cache.set(`user-${id}`, value);
```

### 31.14 Memory management

JavaScript engines use **tracing garbage collection** (mark-and-sweep, usually generational): an object is kept alive while it is *reachable* from a root — a global, the call stack, a live closure. Reference cycles are not a problem. Leaks come from references you forgot about: listeners, timers, caches and module-level collections.

```js
// Detach a listener when the component unmounts
controller.abort();
element.removeEventListener('click', handler);
```

```js
// WeakMap for private per-object data — doesn't prevent GC
const metadata = new WeakMap();
metadata.set(element, { id: 1 });
```

> **Use `WeakMap`/`WeakSet` for anything keyed by an object** — the entry is collected when the key is.

### 31.15 The Performance panel

The DevTools **Performance** panel shows:
- **Long tasks** (red flags in the top strip)
- **Script evaluation** time
- **Layout / Recalculate Style** events
- **Paint / Composite**

Record → interact → look for the long yellow/red bars in the main thread track.

### 31.16 Measure, don't guess

```js
performance.mark('start');
doWork();
performance.measure('work', 'start');

const entries = performance.getEntriesByName('work');
console.log(entries[0].duration);
```

```js
// The User Timing API
performance.mark('app-start');
performance.mark('app-ready');
performance.measure('boot', 'app-start', 'app-ready');
```

### 31.17 The `PerformanceObserver`

```js
const observer = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    console.log(entry.name, entry.duration);
  }
});

observer.observe({ entryTypes: ['measure', 'longtask', 'resource'] });
```

---

## 32. Security

### 32.1 XSS — the main risk

```js
// ❌ XSS
element.innerHTML = userInput;
element.innerHTML = `<img src="x" onerror="alert(1)">`;

// ✅ Safe
element.textContent = userInput;
```

```js
// ✅ Safe — build nodes explicitly
const li = document.createElement('li');
li.textContent = userInput;
list.append(li);
```

```js
// ✅ When you need markup, use <template> + textContent
const template = document.querySelector('#row-template');
const node = template.content.cloneNode(true);
node.querySelector('.name').textContent = userInput;
```

### 32.2 Sanitising HTML

```js
import DOMPurify from 'dompurify';
element.innerHTML = DOMPurify.sanitize(userInput, {
  ALLOWED_TAGS: ['b', 'i', 'a'],
  ALLOWED_ATTR: ['href'],
});
```

### 32.3 URL sanitisation

```js
function safeUrl(url) {
  try {
    const parsed = new URL(url, location.origin);
    if (!['http:', 'https:', 'mailto:'].includes(parsed.protocol)) return null;
    return parsed.href;
  } catch {
    return null;
  }
}
```

> **`javascript:` URLs are an XSS vector.** Never put a user-supplied URL in an `href` without validating the protocol.

### 32.4 Prototype pollution

```js
// ❌ Vulnerable recursive merge
function merge(target, source) {
  for (const key in source) {
    if (typeof source[key] === 'object' && source[key] !== null) {
      target[key] ??= {};
      merge(target[key], source[key]);   // target['__proto__'] is Object.prototype!
    } else {
      target[key] = source[key];
    }
  }
  return target;
}

merge({}, JSON.parse('{"__proto__": {"isAdmin": true}}'));
({}).isAdmin;   // true — every object in the program is now "admin"
```

```js
// ✅ Guard against __proto__ / constructor / prototype
const FORBIDDEN = new Set(['__proto__', 'constructor', 'prototype']);

function merge(target, source) {
  for (const [key, value] of Object.entries(source)) {
    if (FORBIDDEN.has(key)) continue;
    if (typeof value === 'object' && value !== null && !Array.isArray(value)) {
      target[key] = merge(Object.hasOwn(target, key) ? target[key] : {}, value);
    } else {
      target[key] = value;
    }
  }
  return target;
}
```

> Object spread (`{ ...a, ...b }`) is **safe**: it defines own properties and never invokes the `__proto__` setter. `Object.assign` *does* invoke setters, so `Object.assign({}, JSON.parse('{"__proto__": {...}}'))` changes the prototype of that one target object — but it cannot pollute `Object.prototype`. The real risk is hand-rolled (or outdated library) recursive merges and "set value by path" helpers. For untrusted keys, use a `Map` or `Object.create(null)`.

### 32.5 Never use `eval` or `new Function`

```js
// ❌ Code injection
eval(userInput);
new Function(userInput)();
setTimeout('alert(1)', 0);        // ⚠️ string form of setTimeout is eval-like
```

### 32.6 `setTimeout` with a string

```js
setTimeout('alert(1)', 0);     // ❌ behaves like eval
setTimeout(() => alert(1), 0);  // ✅
```

### 32.7 `isFinite` vs `Number.isFinite`

```js
isFinite('42');        // true  — coerces!
Number.isFinite('42'); // false — strict
```

### 32.8 `Object.create(null)` for dictionaries

```js
// ✅ No prototype — no `toString`, no `__proto__` surprises
const dict = Object.create(null);
dict['__proto__'] = 'safe';
```

### 32.9 `hasOwnProperty` and untrusted keys

```js
const obj = { hasOwnProperty: 'not a function' };
obj.hasOwnProperty('x');   // ❌ TypeError

// ✅ Use Object.hasOwn
Object.hasOwn(obj, 'x');
```

### 32.10 `JSON.parse` and prototype pollution

```js
JSON.parse('{"__proto__": {"polluted": true}}');   // creates an own property — safe
```

`JSON.parse` creates own properties, so it doesn't pollute the prototype. The danger is in the **merge** that follows.

### 32.11 ReDoS

```js
// ❌ Catastrophic backtracking
const re = /^(a+)+$/;
re.test('a'.repeat(30) + 'b');   // hangs

// ✅ Avoid nested quantifiers
const safe = /^a+$/;
```

**Never compile a regex from untrusted input.**

```js
const escapeRegExp = (str) => str.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
const safe = new RegExp(escapeRegExp(userInput));
```

### 32.12 `postMessage` and `origin` checks

```js
// Receiving
window.addEventListener('message', (event) => {
  if (event.origin !== 'https://trusted.example.com') return;   // ✅ always check
  handle(event.data);
});

// Sending — always specify the target origin
iframe.contentWindow.postMessage({ type: 'ping' }, 'https://trusted.example.com');
```

### 32.13 `window.opener`

```html
<!-- ✅ Always set rel="noopener" on target="_blank" links -->
<a href="https://external.example" target="_blank" rel="noopener noreferrer">Link</a>
```

### 32.14 Credential handling

```js
// ❌ Never hardcode
const API_KEY = 'sk-live-abc123';

// ✅ Read from the environment (server-side only!)
const API_KEY = process.env.API_KEY;
```

> **Anything in client-side JavaScript is public.** Bundlers, source maps, and devtools all expose it. API keys belong on the server.

### 32.15 Content Security Policy

```
Content-Security-Policy:
  default-src 'self';
  script-src 'self' 'nonce-{random}';
  object-src 'none';
  base-uri 'none';
```

### 32.16 Subresource Integrity

```html
<script
  src="https://cdn.example.com/lib.js"
  integrity="sha384-..."
  crossorigin="anonymous"
></script>
```

### 32.17 `structuredClone` and `postMessage` — what crosses the boundary

`postMessage` uses the structured clone algorithm. Functions and DOM nodes **cannot** be cloned — sending them throws.

### 32.18 Dependency security

```bash
npm audit
npm ls --depth=0
```

Lock your dependencies (`package-lock.json`, `pnpm-lock.yaml`) and use `npm ci` in CI so installs are reproducible.

### 32.19 A security checklist

- [ ] No `innerHTML` with untrusted data
- [ ] No `eval`, `new Function`, or string `setTimeout`
- [ ] URLs validated before being used in `href`/`src`
- [ ] `target="_blank"` links have `rel="noopener"`
- [ ] `postMessage` handlers check `event.origin`
- [ ] Cookies are `HttpOnly` + `Secure` + `SameSite`
- [ ] A CSP is set
- [ ] No secrets in client-side code
- [ ] Dependencies are locked and audited
- [ ] User input is validated server-side too

---

## 33. Testing & Tooling

### 33.1 The testing pyramid

```
        /\        E2E          — few, slow, brittle
       /  \       (Playwright)
      /----\
     /      \     Integration  — components with real dependencies
    /        \    (Vitest + Testing Library)
   /----------\
  /            \  Unit        — fast, pure functions
 /______________\ (Vitest)
```

### 33.2 Unit tests with Vitest

```js
import { describe, it, expect } from 'vitest';
import { formatPrice } from './price.js';

describe('formatPrice', () => {
  it('formats a number as currency', () => {
    expect(formatPrice(1299)).toBe('$1,299.00');
  });

  it('handles zero', () => {
    expect(formatPrice(0)).toBe('$0.00');
  });

  it('throws for non-numbers', () => {
    expect(() => formatPrice('abc')).toThrow(TypeError);
  });
});
```

### 33.3 DOM tests with Testing Library

```js
import { screen } from '@testing-library/dom';
import userEvent from '@testing-library/user-event';
import { it, expect, vi } from 'vitest';

it('submits the form', async () => {
  document.body.innerHTML = `
    <form>
      <label>Email <input name="email" type="email" /></label>
      <button>Send</button>
    </form>`;

  const onSubmit = vi.fn((event) => event.preventDefault());
  document.querySelector('form').addEventListener('submit', onSubmit);

  const user = userEvent.setup();
  await user.type(screen.getByRole('textbox', { name: /email/i }), 'a@b.com');
  await user.click(screen.getByRole('button', { name: /send/i }));

  expect(onSubmit).toHaveBeenCalledOnce();
});
```

> **Query by role, not by test id.** It tests accessibility at the same time.

### 33.4 E2E tests with Playwright

```js
import { test, expect } from '@playwright/test';

test('user can sign up', async ({ page }) => {
  await page.goto('/signup');
  await page.getByLabel('Email').fill('jane@example.com');
  await page.getByRole('button', { name: 'Sign up' }).click();
  await expect(page.getByText('Welcome')).toBeVisible();
});
```

### 33.5 Mocking

```js
// Mock a module
vi.mock('./api.js', () => ({
  fetchUser: vi.fn().mockResolvedValue({ id: 1, name: 'Jane' }),
}));

// Mock fetch
global.fetch = vi.fn().mockResolvedValue({
  ok: true,
  json: async () => ({ id: 1 }),
});

// Fake timers
vi.useFakeTimers();
vi.advanceTimersByTime(1000);
vi.useRealTimers();
```

### 33.6 Property-based testing

```js
import { fc, test } from 'fast-check';

test('sort never loses elements', () => {
  fc.assert(
    fc.property(fc.array(fc.integer()), (arr) => {
      const sorted = sortNumbers(arr);
      expect(sorted.length).toBe(arr.length);
      expect([...sorted].sort((a, b) => a - b)).toEqual([...arr].sort((a, b) => a - b));
    })
  );
});
```

### 33.7 Linting

```js
// eslint.config.js
import js from '@eslint/js';
import globals from 'globals';

export default [
  js.configs.recommended,
  {
    languageOptions: {
      ecmaVersion: 2024,
      sourceType: 'module',
      globals: globals.browser,
    },
    rules: {
      'no-unused-vars': 'error',
      'no-console': 'warn',
      eqeqeq: ['error', 'always', { null: 'ignore' }],
      'prefer-const': 'error',
      'no-var': 'error',
      'object-shorthand': 'error',
    },
  },
];
```

### 33.8 Formatting

```bash
npx prettier --write "src/**/*.js"
```

### 33.9 Type checking

TypeScript's compiler is the most widely used JavaScript type checker — see the TypeScript guide.

```bash
npx tsc --noEmit
```

### 33.10 Bundling and dev servers

| Tool | Notes |
|---|---|
| **Vite** | The default for modern front-ends. Instant dev server; since Vite 8 both dev and production builds run on **Rolldown** |
| **Rolldown** | Rust bundler with a Rollup-compatible plugin API; the engine inside Vite 8 |
| **esbuild** | Very fast Go bundler/transpiler; used by Vite up to version 7 |
| **Rollup** | Library bundler |
| **webpack** | Older, still common in large enterprise setups |
| **Parcel** | Zero-config bundler |
| **Rspack** | Rust-based, webpack-compatible |
| **Turbopack** | Next.js's Rust-based bundler |

```js
// vite.config.js
import { defineConfig } from 'vite';

export default defineConfig({
  build: {
    target: 'es2022',
    sourcemap: true,
    // Bundler-specific options live under `rolldownOptions` in Vite 8
    // (it was `rollupOptions` in Vite 7 and earlier).
    rolldownOptions: {
      output: {
        entryFileNames: 'assets/[name]-[hash].js',
      },
    },
  },
});
```

### 33.11 Transpilation vs polyfilling

- **Transpile** — convert new syntax to older syntax (e.g. optional chaining → a conditional).
- **Polyfill** — implement missing *APIs* (e.g. `Promise`, `Array.prototype.flat`).

```bash
# Babel
npx babel src --out-dir dist --presets @babel/preset-env
```

```js
// core-js polyfills
import 'core-js/stable';
```

> **Don't polyfill what you don't use.** Modern browsers need very little. Check your actual support matrix.

### 33.12 Dependency management

```bash
npm install package        # add a dependency
npm install -D package     # add a dev dependency
npm ci                    # reproducible install from the lockfile
npx package               # run a package's binary without installing it globally
```

### 33.13 A `package.json` to start from

```json
{
  "name": "my-project",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview",
    "test": "vitest",
    "test:watch": "vitest --watch",
    "lint": "eslint .",
    "format": "prettier --write ."
  },
  "devDependencies": {
    "eslint": "^10.0.0",
    "prettier": "^3.0.0",
    "vite": "^8.0.0",
    "vitest": "^5.0.0"
  }
}
```

---

## 34. Common Mistakes & Anti-Patterns

### 34.1 Equality and coercion

```js
// ❌
if (value == 0) { }

// ✅
if (value === 0) { }

// ❌
if (value) { }              // '0' and 'false' are truthy strings

// ✅
if (value !== '') { }
```

### 34.2 `var` and scope

```js
// ❌
for (var i = 0; i < 3; i++) { setTimeout(() => console.log(i)); }   // 3,3,3

// ✅
for (let i = 0; i < 3; i++) { setTimeout(() => console.log(i)); }   // 0,1,2
```

### 34.3 `this` in callbacks

```js
// ❌ `this` is undefined
el.addEventListener('click', obj.handler);

// ✅
el.addEventListener('click', obj.handler.bind(obj));
el.addEventListener('click', () => obj.handler());
```

### 34.4 Mutating while iterating

```js
// ❌ Skips elements
for (const item of items) {
  if (item.done) items.splice(items.indexOf(item), 1);
}

// ✅
const remaining = items.filter((item) => !item.done);
```

### 34.5 `sort` without a comparator

```js
// ❌ Lexicographic
[10, 9, 1].sort();          // [1, 10, 9]

// ✅
[10, 9, 1].sort((a, b) => a - b);
```

### 34.6 `reduce` without an initial value

```js
// ❌ Throws on an empty array
[].reduce((a, b) => a + b);

// ✅
[].reduce((a, b) => a + b, 0);
```

### 34.7 `==` and `null`

```js
// ❌ Truthiness also rejects 0, '', NaN and false
if (!value) { }

// ✅ `== null` is the one idiomatic use of loose equality:
//    it is true for exactly null and undefined (§6.2)
if (value == null) { }

// ✅ Or spell it out if your lint rules forbid `==` entirely
if (value === null || value === undefined) { }
```

### 34.8 `||` for defaults

```js
// ❌ 0 and '' are replaced
const timeout = options.timeout || 5000;

// ✅
const timeout = options.timeout ?? 5000;
```

### 34.9 Awaiting in a loop

```js
// ❌ Sequential
for (const id of ids) {
  await save(id);
}

// ✅ Parallel (when independent)
await Promise.all(ids.map(save));
```

### 34.10 Not handling errors

```js
// ❌ Unhandled rejection
fetch('/api/data').then(render);

// ✅
fetch('/api/data')
  .then((r) => {
    if (!r.ok) throw new Error(`HTTP ${r.status}`);
    return r.json();
  })
  .catch(showError);
```

### 34.11 `try`/`catch` that swallows errors

```js
// ❌ Hides bugs
try { risky(); } catch (e) { /* ignore */ }

// ✅ Log or rethrow
try { risky(); } catch (e) { logger.error(e); throw e; }
```

### 34.12 Returning inside `finally`

```js
// ❌ Overrides the original result or error
try { return a; } finally { return b; }

// ✅
try { return a; } finally { cleanup(); }
```

### 34.13 Mutating a function parameter

```js
function addItem(items, item) {
  items.push(item);      // ❌ mutates the caller's array
  return items;
}

// ✅
function addItem(items, item) {
  return [...items, item];
}
```

### 34.14 Truthiness checks on numbers

```js
// ❌ Treats a legitimate 0 as "missing"
if (!count) { showPlaceholder(); }
const size = options.size || 10;      // size: 0 becomes 10

// ✅ Test for null/undefined specifically
if (count == null) { showPlaceholder(); }
const size = options.size ?? 10;
```

### 34.15 `parseInt` without a radix

```js
// ❌
parseInt('08');

// ✅
parseInt('08', 10);
```

### 34.16 The `forEach` + `async` trap

```js
// ❌ Fires them all in parallel; you can't await them
items.forEach(async (item) => {
  await process(item);
});

// ✅
await Promise.all(items.map((item) => process(item)));
```

### 34.17 `JSON.parse(JSON.stringify(...))` for deep copies

```js
// ❌ Loses Dates, Maps, Sets; throws on BigInt and cycles
const copy = JSON.parse(JSON.stringify(obj));

// ✅
const copy = structuredClone(obj);
```

### 34.18 Using `innerHTML` for text

```js
// ❌ XSS risk
element.innerHTML = name;

// ✅
element.textContent = name;
```

### 34.19 String comparison with `==` for numbers

```js
// ❌ '10' == 10 is true
if (input == 10) { }

// ✅
if (Number(input) === 10) { }
```

### 34.20 Assuming `filter` returns a boolean

```js
// ❌ Every truthy value passes
items.filter((item) => item.id);       // keeps items with a truthy id

// ✅
items.filter((item) => item.id !== undefined);
```

### 34.21 Reusing a `g`-flagged regex

```js
const re = /\d+/g;
re.test('a1');   // true
re.test('a1');   // false — lastIndex advanced!

// ✅
const re = /\d+/g;   // create a new one each time, or:
re.lastIndex = 0;
```

### 34.22 Modifying a collection while iterating it with `for...in`

```js
// ❌
for (const key in obj) {
  delete obj.otherKey;   // undefined behaviour
}
```

### 34.23 Floating-point money

```js
// ❌ 0.1 + 0.2 !== 0.3
const total = 0.1 + 0.2;

// ✅ Work in integer cents
const totalCents = 10 + 20;
```

### 34.24 Assuming `this` is bound in class methods

```js
// ❌
const { greet } = obj;
greet();   // TypeError

// ✅
const { greet } = obj;
greet.call(obj);
// or
greet = obj.greet.bind(obj);
```

### 34.25 Blocking the main thread

```js
// ❌ Freezes the UI
while (items.length) { heavyWork(items.pop()); }

// ✅ Chunk it
async function processAll(items) {
  for (let i = 0; i < items.length; i++) {
    heavyWork(items[i]);
    if (i % 50 === 0) await new Promise((r) => setTimeout(r, 0));
  }
}
```

---

## 35. Cheat Sheet

### 35.1 Variables

```js
const x = 1;          // block-scoped, can't reassign
let y = 2;            // block-scoped, can reassign
var z = 3;            // ❌ function-scoped, hoisted
```

### 35.2 Types

```js
typeof v;             // "string" | "number" | "boolean" | "object" | "function" | "undefined" | "symbol" | "bigint"
v === null;           // ✅ the only reliable null check
Number.isNaN(v);
Array.isArray(v);
Object.hasOwn(obj, 'key');
```

### 35.3 Operators

```js
a ?? b;          // null/undefined only
a || b;          // any falsy
a?.b;            // optional chain
a?.[k];  a?.(); // optional access / call
a ||= b;  a &&= b;  a ??= b;
x ** 2;          // exponentiation
```

### 35.4 Equality

```js
a === b;          // ✅ always
a == b;           // ❌ coercion
Object.is(a, b);  // NaN-aware
```

### 35.5 Strings

```js
`s${value}`;            // template literal
str.at(-1);             // last char
str.replaceAll(a, b);
str.padStart(10, '0');
str.trim();
str.split(',');
str.includes('x');
```

### 35.6 Arrays

```js
arr.at(-1);
arr.toSorted(fn);  arr.toReversed();  arr.toSpliced(i, n);  arr.with(i, v);
arr.flat(depth);
arr.findLast(fn);
arr.includes(x);
Object.groupBy(arr, fn);   // a static method — there is no arr.groupBy()
[...new Set(arr)];         // dedupe
```

### 35.7 Objects

```js
Object.keys(o);  Object.values(o);  Object.entries(o);
Object.fromEntries(entries);
Object.assign(target, source);
Object.freeze(o);
Object.hasOwn(o, 'k');
structuredClone(o);
```

### 35.8 Functions

```js
function f(a, b = 1) { return a + b; }   // declaration — hoisted
const g = (a) => a;                       // arrow — lexical this
const h = function (a) { return a; };    // expression
f(...args);                               // spread
function rest(...args) {}                 // rest
```

### 35.9 Destructuring

```js
const { a, b = 2, ...rest } = obj;
const [x, y, ...others] = arr;
const { a: renamed } = obj;
function f({ a, b } = {}) {}
```

### 35.10 Classes

```js
class A extends B {
  static field = 1;
  #private = 2;
  field = 3;

  constructor() { super(); }
  get value() { return this.#private; }
  set value(v) { this.#private = v; }
  method() {}
  static method() {}
}
```

### 35.11 Async

```js
await promise;

const p1 = fetch('/a');
const p2 = fetch('/b');

await Promise.all([p1, p2]);
await Promise.allSettled([p1, p2]);
await Promise.race([p1, p2]);
await Promise.any([p1, p2]);

const { promise, resolve } = Promise.withResolvers();
await Promise.try(() => JSON.parse(input));
```

### 35.12 Control flow

```js
if (x) {} else {}
switch (x) { case 1: break; default: }
for (const x of list) {}
for (const [k, v] of Object.entries(o)) {}
for (let i = 0; i < n; i++) {}
while (cond) {}
do {} while (cond);
label: for (;;) { break label; }
try {} catch (e) {} finally {}
```

### 35.13 DOM

```js
document.querySelector(sel);
document.querySelectorAll(sel);
element.closest(sel);
element.matches(sel);
element.dataset.key = 'v';
element.classList.add('x');
element.textContent = 'text';
element.setAttribute('aria-expanded', 'true');
```

### 35.14 Events

```js
el.addEventListener('click', handler);
el.addEventListener('click', handler, { once: true, signal });
el.removeEventListener('click', handler);
event.target;  event.currentTarget;  event.preventDefault();  event.stopPropagation();
```

### 35.15 Fetch

```js
const res = await fetch(url, { method, headers, body, signal });
if (!res.ok) throw new Error(`HTTP ${res.status}`);
const data = await res.json();
```

### 35.16 Common gotchas

```js
[] == false;            // true
[1,2,3] == '1,2,3';     // true
typeof null;            // 'object'
NaN === NaN;            // false
0.1 + 0.2;              // 0.30000000000000004
new Array(3);           // [<3 empty items>]
```

---

## 36. Further Reading

### Specifications

- [ECMA-262 (ECMAScript Language Specification)](https://tc39.es/ecma262/) — *the* authority
- [MDN JavaScript Reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference) — the best practical reference
- [MDN JavaScript Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)

### Learn

- [javascript.info](https://javascript.info/) — the best structured JS course, free
- [MDN Learning Area — JavaScript](https://developer.mozilla.org/en-US/docs/Learn/JavaScript)
- [You Don't Know JS Yet](https://github.com/getify/You-Dont-Know-JS) — the deep dive
- [MDN Web Docs — Promises guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises)

### Tooling

- [Vite](https://vite.dev/)
- [Vitest](https://vitest.dev/)
- [Playwright](https://playwright.dev/)
- [ESLint](https://eslint.org/)
- [Prettier](https://prettier.io/)
- [Can I Use](https://caniuse.com/) — browser support

### Deep dives

- [WhatWG — Web standards](https://whatwg.org/)
- [Node.js docs](https://nodejs.org/docs/latest/api/)
- [web.dev — Learn Performance](https://web.dev/learn/performance)

---

## Appendix A: A complete utility module

```js
/**
 * Small, dependency-free utilities.
 */

/** Clamp a number between a minimum and a maximum. */
export function clamp(value, min, max) {
  return Math.min(Math.max(value, min), max);
}

/** Debounce — delay the call until `wait` ms have passed without a new call. */
export function debounce(fn, wait = 300) {
  let timer;
  const debounced = (...args) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), wait);
  };
  debounced.cancel = () => clearTimeout(timer);
  return debounced;
}

/** Throttle — allow at most one call per `wait` ms. */
export function throttle(fn, wait = 100) {
  let last = 0;
  let timer;
  return (...args) => {
    const now = Date.now();
    const remaining = wait - (now - last);

    if (remaining <= 0) {
      clearTimeout(timer);
      last = now;
      fn(...args);
    } else {
      clearTimeout(timer);
      timer = setTimeout(() => {
        last = Date.now();
        fn(...args);
      }, remaining);
    }
  };
}

/** Sleep for a number of milliseconds. */
export function sleep(ms) {
  return new Promise((resolve) => setTimeout(resolve, ms));
}

/** Escape a string for safe use inside a RegExp. */
export function escapeRegExp(str) {
  return str.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
}

/** Format a number as currency. */
export function formatPrice(amount, currency = 'USD', locale = 'en-US') {
  return new Intl.NumberFormat(locale, { style: 'currency', currency }).format(amount);
}

/** Format a date. */
export function formatDate(date, options = { dateStyle: 'medium' }, locale = 'en-US') {
  return new Intl.DateTimeFormat(locale, options).format(date);
}

/** Relative time, e.g. "3 days ago". */
export function formatRelative(date, locale = 'en-US') {
  const seconds = Math.round((date.getTime() - Date.now()) / 1000);
  const units = [
    ['year', 31536000], ['month', 2592000], ['week', 604800],
    ['day', 86400], ['hour', 3600], ['minute', 60], ['second', 1],
  ];

  const formatter = new Intl.RelativeTimeFormat(locale, { numeric: 'auto' });

  for (const [unit, secondsInUnit] of units) {
    if (Math.abs(seconds) >= secondsInUnit || unit === 'second') {
      return formatter.format(Math.round(seconds / secondsInUnit), unit);
    }
  }
}

/** A cryptographically random hex string. */
export function randomToken(byteLength = 32) {
  const bytes = crypto.getRandomValues(new Uint8Array(byteLength));
  return Array.from(bytes, (b) => b.toString(16).padStart(2, '0')).join('');
}

/** Safe JSON parse. */
export function safeParse(json, fallback = null) {
  try {
    return JSON.parse(json);
  } catch {
    return fallback;
  }
}

/** Deep clone. */
export function deepClone(value) {
  return structuredClone(value);
}

/** Group an array into an object. */
export function groupBy(items, keyFn) {
  return Object.groupBy(items, keyFn);
}

/**
 * Debounced, abortable fetch-as-you-type.
 * `fetcher(query, signal)` returns a promise; `onResult` receives the value of
 * the most recent query only — stale requests are aborted.
 */
export function createSearch(fetcher, onResult, delay = 300) {
  let controller;

  return debounce(async (query) => {
    controller?.abort();                    // cancel the previous request
    controller = new AbortController();     // one controller per request
    const { signal } = controller;

    try {
      const result = await fetcher(query, signal);
      if (!signal.aborted) onResult(result);
    } catch (error) {
      if (error.name !== 'AbortError') throw error;
    }
  }, delay);
}
```

## Appendix B: Feature detection

```js
// Syntax can only be detected by parsing it. `new Function` (like `eval`) is
// blocked by a strict Content-Security-Policy — in that case this reports false.
function parses(source) {
  try {
    new Function(source);
    return true;
  } catch {
    return false;
  }
}

const features = {
  // syntax
  optionalChaining: parses('({})?.a'),
  nullishCoalescing: parses('null ?? 1'),
  privateFields: parses('(class { #x; })'),
  usingSyntax: parses('{ using x = null; }'),

  // APIs — plain property checks, no parsing needed
  structuredClone: typeof structuredClone === 'function',
  at: 'at' in Array.prototype,
  hasOwn: typeof Object.hasOwn === 'function',
  replaceAll: 'replaceAll' in String.prototype,
  flat: 'flat' in Array.prototype,
  objectGroupBy: typeof Object.groupBy === 'function',
  promiseAny: typeof Promise.any === 'function',
  promiseWithResolvers: typeof Promise.withResolvers === 'function',
  promiseTry: typeof Promise.try === 'function',
  arrayFromAsync: typeof Array.fromAsync === 'function',
  iteratorHelpers: typeof globalThis.Iterator?.prototype?.map === 'function',
  temporal: typeof globalThis.Temporal !== 'undefined',
};

console.table(features);
```

Top-level `await` cannot be detected this way (it is only valid in a module), but every runtime that supports ES modules and was released after 2021 has it.

```css
/* CSS feature detection */
@supports (container-type: inline-size) { }
@supports selector(:has(a)) { }
```

## Appendix C: A practical Node/browser isomorphic utility

```js
// utils/env.js
export const isBrowser = typeof window !== 'undefined' && typeof document !== 'undefined';
export const isNode = typeof process !== 'undefined' && process.versions?.node;
export const isWorker = typeof self !== 'undefined' && typeof importScripts === 'function';
export const isDeno = typeof Deno !== 'undefined';
export const isBun = typeof Bun !== 'undefined';
```

```js
// utils/fetch.js — one implementation, both runtimes
export async function request(url, options = {}) {
  const response = await fetch(url, options);
  if (!response.ok) {
    throw new Error(`HTTP ${response.status} ${response.statusText}`);
  }
  return response.status === 204 ? null : response.json();
}
```

---

*End of the JavaScript guide. Next: `guides/TypeScript.md`.*
