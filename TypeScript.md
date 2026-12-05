# The Complete TypeScript Guide

> The type system as a language for describing values — and how to use it without fighting it.

---

## Table of Contents

1. [What TypeScript Is](#1-what-typescript-is)
2. [Setting Up Your Environment](#2-setting-up-your-environment)
3. [The Mental Model](#3-the-mental-model)
4. [Primitive Types](#4-primitive-types)
5. [`any`, `unknown`, `never`, `void`](#5-any-unknown-never-void)
6. [Type Annotations & Inference](#6-type-annotations--inference)
7. [Union Types](#7-union-types)
8. [Narrowing & Type Guards](#8-narrowing--type-guards)
9. [Intersection Types](#9-intersection-types)
10. [Literal Types & `as const`](#10-literal-types--as-const)
11. [Arrays & Tuples](#11-arrays--tuples)
12. [Objects](#12-objects)
13. [Functions](#13-functions)
14. [Generics](#14-generics)
15. [Classes](#15-classes)
16. [Interfaces vs Type Aliases](#16-interfaces-vs-type-aliases)
17. [Conditional Types](#17-conditional-types)
18. [Mapped Types](#18-mapped-types)
19. [Template Literal Types](#19-template-literal-types)
20. [Utility Types](#20-utility-types)
21. [The `satisfies` Operator](#21-the-satisfies-operator)
22. [Enums](#22-enums)
23. [Namespaces](#23-namespaces)
24. [Modules & Type-Only Imports](#24-modules--type-only-imports)
25. [Declaration Files](#25-declaration-files)
26. [The `tsconfig.json`](#26-the-tsconfigjson)
27. [Strict Mode](#27-strict-mode)
28. [Defensive Programming](#28-defensive-programming)
29. [Type-Only APIs](#29-type-only-apis)
30. [Async & Iterators](#30-async--iterators)
31. [TypeScript with React](#31-typescript-with-react)
32. [TypeScript with Node](#32-typescript-with-node)
33. [Migrating JavaScript to TypeScript](#33-migrating-javascript-to-typescript)
34. [Common Errors & Fixes](#34-common-errors--fixes)
35. [Testing & Tooling](#35-testing--tooling)
36. [Cheat Sheet](#36-cheat-sheet)
37. [Further Reading](#37-further-reading)

**Appendices**

- [Appendix A: A typed project skeleton](#appendix-a-a-typed-project-skeleton)
- [Appendix B: A typed API client](#appendix-b-a-typed-api-client)
- [Appendix C: Type-level cheat sheet](#appendix-c-type-level-cheat-sheet)

---

## 1. What TypeScript Is

TypeScript is a **superset of JavaScript** that adds a static type system. It compiles to plain JavaScript and runs anywhere JavaScript runs.

```ts
function greet(name: string): string {
  return `Hello, ${name}!`;
}
```

The type annotations are **erased** at compile time. The output is identical to what you'd write by hand.

### 1.1 What TypeScript does

- **Type checking** — catches errors before the code runs.
- **Inference** — you rarely need to annotate; the compiler works it out.
- **Editor support** — autocomplete, inline types, safe refactors, go-to-definition.
- **Documentation** — types are self-documenting and machine-readable.
- **Erasable syntax** — types vanish at runtime; there's no runtime cost.

### 1.2 What TypeScript does *not* do

| Not | Why it matters |
|---|---|
| Not a runtime validator | Types are gone at runtime. Validate untrusted input with a schema library (Zod, Valibot). |
| Not a different language | Every valid JavaScript program is valid TypeScript (mostly — see `enum`/`namespace` erasability). |
| Not a substitute for tests | The compiler proves *shape*, not *behaviour*. |
| Not automatic | A type system you don't engage with is just a slower editor. |

### 1.3 The trade-off, honestly

**Upside:** most bugs move from runtime to compile time; refactors become safe; the editor becomes dramatically better; APIs become self-describing.

**Cost:** a learning curve; compile times; some legitimate patterns (especially dynamic code) need `any` or casts; the type system has escape hatches, and using them wrong is worse than not having types.

> The rule of thumb: **use types to describe the shape of your data, and let inference do the rest.** Every explicit annotation you write is a claim you have to keep true.

### 1.4 The spec and the compiler

TypeScript is maintained by Microsoft. It has **no formal standard**: the JavaScript it builds on is specified by ECMA-262, but the type system is defined by the compiler itself and documented in the [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html).

The compiler (`tsc`) has two jobs:
1. **Type check** your code and report errors.
2. **Emit** JavaScript (and optionally `.d.ts` declarations, source maps).

**TypeScript 7.0** (July 2026) replaced the JavaScript-based compiler with a native port written in Go. It ships in the same `typescript` package and is still run as `tsc`, but type-checks roughly an order of magnitude faster. The language and type system are the same; what changed is speed, a few stricter defaults (§26.1), and the removal of long-deprecated options. **TypeScript 6.0** (March 2026) was the last JavaScript-based release — it remains available as `@typescript/typescript6` for tools that still need the old programmatic compiler API (§35.4).

---

## 2. Setting Up Your Environment

### 2.1 Install

```bash
npm install --save-dev typescript
npx tsc --init
```

### 2.2 The `tsc` workflow

```bash
npx tsc              # compile the project per tsconfig.json
npx tsc --watch      # recompile on save
npx tsc --noEmit     # type check only — no output files
npx tsc file.ts      # check a single file
```

> **`--noEmit` in CI.** You want the *build* tool (Vite, webpack, esbuild, tsx) to emit, and `tsc --noEmit` to check. Running both emits is wasteful.

### 2.3 Editor setup

**VS Code** ships TypeScript support built in (it bundles its own compiler — use *TypeScript: Select TypeScript Version → Use Workspace Version* to match your project). Useful extensions:

- **ESLint** with `@typescript-eslint`
- **Prettier**
- **Error Lens** — inline error messages

### 2.4 A starting `tsconfig.json`

```jsonc
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "lib": ["ES2022", "DOM", "DOM.Iterable"],
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noImplicitOverride": true,
    "noFallthroughCasesInSwitch": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "verbatimModuleSyntax": true,
    "isolatedModules": true,
    "esModuleInterop": true,
    "forceConsistentCasingInFileNames": true,
    "skipLibCheck": true,
    "noEmit": true
  },
  "include": ["src"]
}
```

### 2.5 A sensible `tsconfig.json` for a modern app

```jsonc
{
  "compilerOptions": {
    /* Language and environment */
    "target": "ES2022",
    "lib": ["ES2022", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "moduleResolution": "bundler",
    "jsx": "react-jsx",

    /* Strictness — the important part */
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noImplicitOverride": true,
    "noFallthroughCasesInSwitch": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "useUnknownInCatchVariables": true,

    /* Interop */
    "esModuleInterop": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "verbatimModuleSyntax": true,
    "skipLibCheck": true,

    /* Output */
    "noEmit": true,
    "sourceMap": true
  },
  "include": ["src", "types"]
}
```

### 2.6 Path aliases

```jsonc
{
  "compilerOptions": {
    // No `baseUrl` — it was deprecated in 6.0 and removed in 7.0.
    // `paths` entries are resolved relative to this tsconfig file.
    "paths": {
      "@/*": ["./src/*"],
      "@app/*": ["./src/app/*"]
    }
  }
}
```

```ts
import { Button } from '@/components/Button';
```

> **Aliases only work if your bundler knows about them too.** Vite needs `resolve.alias`, webpack needs `resolve.alias`, Jest needs `moduleNameMapper`, and `tsc` needs `paths`. Configure all of them, or use `tsconfig-paths`.

### 2.7 Project references

```jsonc
{
  "files": [],
  "references": [
    { "path": "./packages/core" },
    { "path": "./packages/app" }
  ]
}
```

```jsonc
// packages/core/tsconfig.json
{
  "compilerOptions": {
    "composite": true,
    "rootDir": "./src",
    "outDir": "./dist",
    "declaration": true,
    "declarationMap": true
  },
  "include": ["src"]
}
```

### 2.8 `tsc --init` in a monorepo

Use **project references** rather than one giant config — it gives you incremental builds and per-package `tsconfig`s.

---

## 3. The Mental Model

### 3.1 A type is a set of values

This is the single most useful idea in TypeScript.

```ts
type Status = 'idle' | 'loading' | 'success' | 'error';
```

`Status` isn't a description of a value — it's **the set** `{'idle', 'loading', 'success', 'error'}`. A value of type `Status` is one of those four, and nothing else.

This framing makes the rest of the system obvious:
- `A | B` = the **union** of two sets
- `A & B` = the **intersection**
- `A extends B` = "A is a subset of B"
- Generics = a **parameterised set**
- `unknown` = the set of all values
- `never` = the empty set

### 3.2 Structural typing

TypeScript compares types by **structure**, not by name.

```ts
// Two different types with the same shape are compatible
interface Point { x: number; y: number; }
type Coord = { x: number; y: number; };

const p: Point = { x: 1, y: 2 };
const c: Coord = p;      // ✅ — structurally identical
```

> **This is why TypeScript isn't a nominal type system.** It won't stop you passing a `User` where a `UserAccount` is expected if they have the same fields.

**Branded types** are the escape hatch — an intersection with a phantom property that makes two otherwise identical types incompatible:

```ts
type UserId = string & { __brand: 'UserId' };

function loadUser(id: UserId) { }

const id = 'abc' as UserId;
loadUser(id);            // ✅
loadUser('abc');         // ❌ string is not assignable to string & {...}
```

### 3.3 TypeScript is *gradual*

JavaScript is valid TypeScript, and `any` is contagious — one `any` in a chain makes everything downstream `any`. That's the main reason to prefer `unknown`.

```ts
function parse(value: unknown): string {
  // `value` is unknown — you must check before using it
  if (typeof value === 'string') return value;
  throw new TypeError('Expected a string');
}
```

### 3.4 Assignment compatibility (variance)

```ts
let animal: Animal;
let dog: Dog = new Dog();

animal = dog;      // ✅ Dog is assignable to Animal (Dog has all of Animal's members)
dog = animal;      // ❌ Animal doesn't have Dog's extra members
```

**Arrays are covariant** in TypeScript (unsound, but convenient):

```ts
const dogs: Dog[] = [];
const animals: Animal[] = dogs;
animals.push(new Cat());   // 💥 allowed by the compiler, breaks at runtime
```

Use `readonly Animal[]` when you want to prevent that.

### 3.5 "Assignable to" is a directional question

Always ask: **is the source assignable to the target?**

```ts
type Target = { name: string };
type Source = { name: string; extra: number };

const source: Source = { name: 'a', extra: 1 };
const target: Target = source;   // ✅ extra properties are fine
```

```ts
// But object *literals* get excess property checking
const target: Target = { name: 'a', extra: 1 };   // ❌ excess property 'extra'
```

Excess property checking only applies to **fresh object literals** — it's a typo-catcher, not a general rule.

### 3.6 The type system's job

Types describe:
- The **shape** of data
- The **contract** of a function
- The **possible values** of a variable

Types should *not* describe:
- Business rules that change at runtime
- Anything you can't check at compile time

---

## 4. Primitive Types

### 4.1 The seven primitives

```ts
let str: string = 'hello';
let num: number = 42;
let big: bigint = 42n;
let bool: boolean = true;
let sym: symbol = Symbol('id');
let undef: undefined = undefined;
let nil: null = null;
```

### 4.2 `string` and `number` gotchas

```ts
let n: number = 42;
let bad: number = '42';   // ❌ — unlike JavaScript, no implicit coercion
```

```ts
// number includes NaN and Infinity
let x: number = NaN;
let y: number = Infinity;
```

### 4.3 The `Number` wrapper

```ts
let n: number = new Number(42);   // ❌ Number is the wrapper type
let n2: number = 42;              // ✅ always use the primitive
```

### 4.4 `bigint`

```ts
let big: bigint = 9007199254740993n;
big + 1n;      // ✅
big + 1;       // ❌ — can't mix bigint and number
```

### 4.5 `symbol`

```ts
const id: symbol = Symbol('id');
const key: unique symbol = Symbol('key');   // ✅ unique symbols are literal types
```

### 4.6 `void`

`void` is the return type of a function that returns nothing.

```ts
function log(message: string): void {
  console.log(message);
}

let x: void = undefined;
let y: void = null;   // ✅ (without strictNullChecks)
```

`void` is also an operator that discards a value:

```ts
void fetch('/api');   // fire and forget — the promise is intentionally ignored
```

### 4.7 `object` — the catch-all

```ts
let o: object = { a: 1 };      // ✅ any non-primitive
let o2: object = 'hello';      // ❌ string is not assignable to object
let o3: object = [1, 2];       // ✅ arrays are objects
```

> `object` is nearly useless for narrowing — it tells you almost nothing. Prefer a specific shape, `unknown`, or `Record<string, unknown>`.

### 4.8 The literal types of primitives

```ts
let s: 'hello' = 'hello';    // only 'hello' is allowed
s = 'world';                 // ❌
```

```ts
let n: 1 | 2 | 3 = 1;
let b: true = true;
```

### 4.9 `undefined` and `null` under `strictNullChecks`

With `strictNullChecks` (part of `strict`), `undefined` and `null` are **not** assignable to every type:

```ts
let s: string = undefined;   // ❌ under strictNullChecks
let s2: string | undefined = undefined;   // ✅
```

```ts
// Without strictNullChecks (legacy), this is allowed
let s: string = undefined;
```

**Always enable `strictNullChecks`.** It's the single most valuable strictness flag — it's what catches the "I checked for null but the compiler didn't" class of bugs.

### 4.10 `undefined` vs optional properties

```ts
interface Config {
  name: string;
  nickname?: string;         // string | undefined
}

const c: Config = { name: 'a' };        // ✅
const c2: Config = { name: 'a', nickname: undefined };   // ✅ (without exactOptionalPropertyTypes)
```

With `exactOptionalPropertyTypes: true`:

```ts
const c3: Config = { name: 'a', nickname: undefined };   // ❌ — must omit it entirely
```

---

## 5. `any`, `unknown`, `never`, `void`

### 5.1 `any` — opt out of type checking

```ts
let x: any = 'anything';
x.foo();          // ✅ no error — x could be anything
```

`any` is **contagious**: it silences every downstream check.

```ts
function returnsAny(): any { return 1; }

const n = returnsAny();
n.toFixed();      // ✅ no error — but n might not be a number!
```

> **`any` is a hole in the type system.** Every `any` disables checking for everything downstream. Use `unknown` instead wherever you can.

### 5.2 `unknown` — safe opt-out

```ts
function parse(input: unknown): string {
  if (typeof input === 'string') return input;
  throw new TypeError('Expected a string');
}
```

`unknown` is the **top type**: every value is assignable to it, but you must narrow it before use.

```ts
let u: unknown = 42;
u.toFixed();      // ❌ — you must narrow first
```

### 5.3 `any` vs `unknown`

| | `any` | `unknown` |
|---|---|---|
| Assignable from anything | ✅ | ✅ |
| Usable without narrowing | ✅ | ❌ |
| Propagates to downstream types | ✅ | ❌ (stays `unknown`) |
| Safe | ❌ | ✅ |

**Rule: use `unknown` for values from outside your control; use `any` only as a last resort with a comment explaining why.**

### 5.4 `never` — the empty set

`never` is the bottom type: **no value** inhabits it.

```ts
function throwError(message: string): never {
  throw new Error(message);
}
```

Because `never` is assignable to every type, a `never`-returning function **ends control-flow analysis**:

```ts
function process(value: string | number): string {
  if (typeof value === 'string') return value;
  if (typeof value === 'number') return value.toFixed();
  throw new Error('unreachable');   // ✅ TS knows this is never
}
```

### 5.5 Exhaustive checks with `never`

```ts
type Status = 'idle' | 'loading' | 'success' | 'error';

function assertNever(value: never): never {
  throw new Error(`Unhandled value: ${value}`);
}

function handle(status: Status): string {
  switch (status) {
    case 'idle': return 'Waiting';
    case 'loading': return 'Loading…';
    case 'success': return 'Done';
    case 'error': return 'Failed';
    default:
      return assertNever(status);   // ✅ errors if a case is missing
  }
}
```

### 5.6 `never` in discriminated unions

```ts
type State =
  | { status: 'loading' }
  | { status: 'success'; data: string }
  | { status: 'error'; error: Error };
```

### 5.7 `void` vs `undefined` vs `never`

| Type | Meaning |
|---|---|
| `void` | The function returns nothing meaningful |
| `undefined` | The value is specifically `undefined` |
| `never` | No value is possible |

### 5.8 `void` with `Promise<void>`

```ts
async function save(): Promise<void> {
  await fetch('/api', { method: 'POST' });
}
```

`Promise<void>` means "a promise that resolves to nothing" — the idiomatic way to type a void async function.

---

## 6. Type Annotations & Inference

### 6.1 Let inference do the work

```ts
let name = 'Jane';        // inferred as string
name = 'Bob';             // ✅
name = 42;                // ❌ — Type 'number' is not assignable to type 'string'
```

```ts
// `let` widens a literal to its base type; `const` keeps it
let status = 'idle';      // inferred as string
const status2 = 'idle';   // inferred as 'idle' (const narrows)
```

### 6.2 The `const` vs `let` inference difference

```ts
const a = 'hello';        // type: "hello"
let b = 'hello';          // type: string
let c = 'hello' as const; // type: "hello"
```

### 6.3 When to annotate

Annotate when:
- The inferred type is **wider than intended** (`const` handles this).
- You're **declaring without initialising** (`let x: number;`).
- The type comes from an **API boundary** and you want it explicit.
- The inferred type is **unreadable** and would confuse readers.

```ts
let user: User;                  // declaration without initialiser
let cache = new Map<string, User>();   // inference is fine here
```

### 6.4 The `const` declaration trick

```ts
const config = {
  retries: 3,
  timeout: 1000,
};
// type: { retries: number; timeout: number }
```

```ts
const config = {
  retries: 3,
  timeout: 1000,
} as const;
// type: { readonly retries: 3; readonly timeout: 1000 }
```

### 6.5 Explicit annotation vs inference

```ts
function double(n: number) { return n * 2; }
//             ^^^^^^^^^^^^ annotation

const result = double(21);   // inferred as number
```

### 6.6 `noImplicitAny`

Without it, an un-annotated parameter is implicitly `any`:

```ts
function add(a, b) { return a + b; }   // a and b are any
```

With `strict` (which enables `noImplicitAny`), this is an error. Annotate the parameters.

### 6.7 Contextual typing

The expected type flows *into* the expression:

```ts
const numbers: number[] = [1, 2, 3];
//               ^ number[] flows into the callback

const handler: (e: Event) => void = (event) => {
  console.log(event.type);   // ✅ event is inferred as Event
};
```

```ts
document.querySelector('#app')?.addEventListener('click', (event) => {
  console.log(event.target);   // ✅ inferred as EventTarget | null
});
```

### 6.8 Inference from usage

```ts
const names = ['Ada', 'Grace'];   // string[]

const ids = [1, 2, 3];            // number[]
const mixed = [1, 'two'];         // (string | number)[]
```

---

## 7. Union Types

### 7.1 A union is "one of these"

```ts
type Id = string | number;

function printId(id: Id) {
  console.log(id.toUpperCase());   // ❌ — string | number has no toUpperCase
}
```

### 7.2 Narrowing with `typeof`

```ts
function printId(id: string | number) {
  if (typeof id === 'string') {
    console.log(id.toUpperCase());   // ✅ id is string here
  } else {
    console.log(id.toFixed());       // ✅ id is number here
  }
}
```

### 7.3 Narrowing with the `in` operator

```ts
type Cat = { meow(): void };
type Dog = { bark(): void };
type Animal = Cat | Dog;

function speak(animal: Animal) {
  if ('meow' in animal) {
    animal.meow();   // ✅ narrowed to Cat
  } else {
    animal.bark();   // ✅ narrowed to Dog
  }
}
```

### 7.4 Discriminated unions

The most useful union pattern — a literal field that tells you which variant you have.

```ts
type Result =
  | { ok: true; value: string }
  | { ok: false; error: Error };

function handle(result: Result) {
  if (result.ok) {
    console.log(result.value);    // ✅
  } else {
    console.log(result.error);    // ✅
  }
}
```

### 7.5 Narrowing by truthiness

```ts
function printName(name?: string) {
  if (!name) return;
  console.log(name.toUpperCase());   // ✅ name is string
}
```

### 7.6 Narrowing with `typeof null`

```ts
function handle(value: string | null) {
  if (typeof value === 'string') { /* … */ }
  else if (value === null) { /* … */ }
}
```

### 7.7 Optional chaining and nullish coalescing narrow

```ts
const name: string | undefined = getName();

console.log(name?.length);        // number | undefined
console.log(name?.length ?? 0);   // number
```

### 7.8 The `undefined` and `null` union

```ts
type Maybe<T> = T | null | undefined;
```

### 7.9 Union with `never` for exhaustiveness

```ts
type Outcome = 'success' | 'failure';

function describe(outcome: Outcome): string {
  switch (outcome) {
    case 'success': return 'It worked';
    case 'failure': return 'It failed';
    default: {
      const exhaustive: never = outcome;   // ✅ errors if a case is added
      return exhaustive;
    }
  }
}
```

---

## 8. Narrowing & Type Guards

### 8.1 The narrowing algorithm

TypeScript narrows a union by **removing** members that can't be the value, based on checks it understands:

| Check | Narrows |
|---|---|
| `typeof x === 'string'` | To the string member |
| `x === null` / `x === undefined` | To `null` / `undefined` (the `!==` forms remove them) |
| `x instanceof Class` | To instances of the class |
| `'key' in x` | To members with that key |
| `x === literal` | To the matching literal member |
| `Array.isArray(x)` | To the array member(s) |
| Truthiness (`if (x)`) | Removes `null`, `undefined` and other always-falsy members |
| `x is T` (user-defined) | To `T` |

In the `else` branch each check narrows the other way.

### 8.2 User-defined type guards

```ts
function isString(value: unknown): value is string {
  return typeof value === 'string';
}

function parse(value: unknown): string {
  if (!isString(value)) throw new TypeError('Expected a string');
  return value.toUpperCase();
}
```

### 8.3 Assertion functions

An assertion function narrows the argument if it returns.

```ts
function assertIsUser(value: unknown): asserts value is User {
  if (!value || typeof value !== 'object' || !('id' in value)) {
    throw new Error('Not a user');
  }
}

function handle(value: unknown) {
  assertIsUser(value);
  console.log(value.id);   // ✅ value is User
}
```

> **Assertion functions must be declared with an explicit type.** A `function` declaration is fine; an arrow function assigned to a `const` needs the annotation on the variable (`const assertIsUser: (value: unknown) => asserts value is User = ...`), otherwise you get *“Assertions require every name in the call target to be declared with an explicit type annotation.”*

### 8.4 The `asserts` requirement

```ts
function assert(condition: unknown, message = 'Assertion failed'): asserts condition {
  if (!condition) throw new Error(message);
}
```

### 8.5 `this` parameters

```ts
interface User {
  name: string;
  greet(this: User): string;
}

const greet = (function (this: User) {
  return `Hi, ${this.name}`;
}) as (this: User) => string;
```

### 8.6 Exhaustiveness with `assertNever`

```ts
function assertNever(value: never): never {
  throw new Error(`Unexpected: ${value}`);
}
```

### 8.7 Control-flow analysis

TypeScript tracks narrowing through straight-line code. For **local variables and parameters**, a function call does not reset it — the compiler knows a callee cannot reassign your locals. Narrowing of **object properties** also survives calls (TypeScript is deliberately optimistic here, even though the callee could mutate the object).

```ts
function test(x: string | number, box: { value: string | null }) {
  if (typeof x === 'string' && box.value !== null) {
    someFunction(box);              // could set box.value = null…
    console.log(x.toUpperCase());   // ✅ still string
    console.log(box.value.length);  // ✅ still string — TS does not invalidate (unsound, but practical)
  }
}
```

Where narrowing **is** lost is inside callbacks, because the callback may run after the variable has been reassigned:

```ts
function getUrls(url: string | URL, names: string[]) {
  if (typeof url === 'string') {
    url = new URL(url);
  }
  // url: URL — and this is the last assignment
  return names.map((name) => {
    url.searchParams.set('name', name);   // ✅ TS 5.4+; an error before 5.4
    return url.toString();
  });
}
```

TypeScript 5.4 preserves narrowing in closures created **after the last assignment** to a `let` variable or parameter. If the variable is reassigned later, the closure sees the declared (wide) type again — copy it into a `const` first.

### 8.8 Narrowing `unknown` step by step

```ts
function handle(value: unknown) {
  if (typeof value === 'string') {
    // value: string
  } else if (typeof value === 'number') {
    // value: number
  } else if (value instanceof Date) {
    // value: Date
  } else if (Array.isArray(value)) {
    // value: any[]  ⚠️ Array.isArray narrows to any[], not unknown[]
  } else if (value !== null && typeof value === 'object') {
    // value: object
  } else {
    // value: unknown — `unknown` is not a union, so it never runs out of cases
  }
}
```

> **`Array.isArray` narrows `unknown` to `any[]`.** That's a known wart — use a custom guard if you need element types.

### 8.9 Narrowing generics

```ts
function first<T>(items: T[]): T | undefined {
  return items[0];
}
```

### 8.10 The `filter` narrowing problem

`Array.prototype.filter` only narrows when its callback is a **type predicate**.

```ts
const values: (string | undefined)[] = ['a', undefined, 'b'];

const a = values.filter(Boolean);        // (string | undefined)[] — Boolean is not a type guard
const b = values.filter((v) => !!v);     // (string | undefined)[] — truthiness is not inferred as a guard
```

```ts
// ✅ Write a type guard
function isDefined<T>(value: T | undefined): value is T {
  return value !== undefined;
}

const c = values.filter(isDefined);      // string[]
```

Since TypeScript 5.5 the compiler **infers** the predicate for simple callbacks, so this works with no helper:

```ts
const d = values.filter((v) => v !== undefined);   // string[] (TS 5.5+)
```

### 8.11 Inferred type predicates (TS 5.5)

TypeScript 5.5 infers a type predicate when a function has no explicit return type, a single `return` expression, does not mutate its parameter, and that expression narrows the parameter:

```ts
function isString(value: unknown) {
  return typeof value === 'string';
}   // inferred as (value: unknown) => value is string
```

Inference requires the check to be exact in **both** directions. `(v) => !!v` on `string | undefined` is not inferred, because `false` does not prove the value was `undefined` (it could be `''`).

---

## 9. Intersection Types

### 9.1 An intersection is "all of these"

```ts
type User = { id: string; name: string };
type Timestamped = { createdAt: Date };

type UserWithTimestamp = User & Timestamped;

const u: UserWithTimestamp = {
  id: '1',
  name: 'Jane',
  createdAt: new Date(),
};
```

### 9.2 Intersection of unions

```ts
type A = 'a' | 'b';
type B = 'b' | 'c';

type AB = A & B;    // 'b'
```

### 9.3 Narrowing an intersection

```ts
function process(value: User & Timestamped) {
  if ('id' in value) {
    console.log(value.id);      // ✅
    console.log(value.createdAt); // ✅
  }
}
```

### 9.4 Branded types

A common pattern to make nominally-distinct primitives:

```ts
type Brand<T, B extends string> = T & { readonly __brand: B };

type UserId = Brand<string, 'UserId'>;
type OrderId = Brand<string, 'OrderId'>;

function loadUser(id: UserId) { }

const id = 'abc' as UserId;
loadUser(id);          // ✅
loadUser('abc' as OrderId);   // ❌ — different brands
```

### 9.5 Intersections with `unknown` and `never`

```ts
type A = string & unknown;   // string
type B = string & never;     // never
```

---

## 10. Literal Types & `as const`

### 10.1 Literal types

```ts
type Direction = 'left' | 'right' | 'up' | 'down';

function move(direction: Direction) { }
move('left');    // ✅
move('diagonal'); // ❌
```

### 10.2 Literal widening

```ts
let a = 'hello';      // type: string    (widened)
const b = 'hello';    // type: 'hello'  (const keeps it literal)

let c: 'hello' = 'hello';   // ✅
c = 'world';                 // ❌
```

### 10.3 `as const`

```ts
const config = {
  mode: 'dark',
  retries: 3,
  features: ['a', 'b'],
} as const;

// type: {
//   readonly mode: "dark";
//   readonly retries: 3;
//   readonly features: readonly ["a", "b"];
// }
```

### 10.4 What `as const` does

- Makes every property `readonly`.
- Keeps literal types instead of widening.
- Turns arrays into **readonly tuples**.

### 10.5 `as const` on arrays

```ts
const routes = ['/', '/about', '/contact'] as const;
type Route = (typeof routes)[number];   // '/' | '/about' | '/contact'

function navigate(route: Route) { }
navigate('/about');    // ✅
navigate('/nope');     // ❌
```

### 10.6 `as const` vs `satisfies`

```ts
// as const — narrow the type maximally
const palette = { primary: '#3b82f6' } as const;
// type: { readonly primary: "#3b82f6" }

// satisfies — validate the shape, keep the inferred type
const palette = { primary: '#3b82f6' } satisfies Record<string, string>;
// type: { primary: string }
```

See [§21](#21-the-satisfies-operator).

### 10.7 The `as const` gotcha with mutable objects

```ts
const config = { items: [] } as const;
// config.items is readonly [] — you can never push to it
```

---

## 11. Arrays & Tuples

### 11.1 Array types

```ts
const numbers: number[] = [1, 2, 3];
const strings: Array<string> = ['a'];    // equivalent
```

### 11.2 Readonly arrays

```ts
const items: readonly string[] = ['a', 'b'];
items.push('c');    // ❌
```

```ts
function sum(values: readonly number[]): number {
  return values.reduce((a, b) => a + b, 0);
}
```

> **Accept `readonly T[]` in your APIs.** It means callers can pass a mutable array *and* you promise not to mutate it. Widening the parameter type is free; narrowing it later is a breaking change.

### 11.3 Tuples

```ts
type Point = [number, number];

const point: Point = [3, 4];
const [x, y] = point;    // x: number, y: number
```

### 11.4 Named tuple members

```ts
type Entry = [key: string, value: number];

const entry: Entry = ['a', 1];
entry[0];   // string
entry[1];   // number
```

### 11.5 Optional tuple elements

```ts
type NumberRange = [start: number, end?: number];

const r1: NumberRange = [0];
const r2: NumberRange = [0, 10];
```

> **Avoid names that collide with DOM globals.** `Range`, `Event`, `Response`, `Location`, `Node`, `Element` and `History` are all global interfaces in the browser lib. Naming a type `Range` in a **script** file (one with no imports or exports) collides with the global and produces confusing errors. In a **module** your local type shadows the global — but renaming is clearer anyway.

### 11.6 Rest tuple elements

```ts
type Args = [first: string, ...rest: number[]];

const args: Args = ['a', 1, 2, 3];
```

### 11.7 `readonly` tuples

```ts
const pair = [1, 2] as const;
// type: readonly [1, 2]
```

### 11.8 Tuples in function signatures

```ts
function swap([a, b]: [string, number]): [number, string] {
  return [b, a];
}
```

### 11.9 Array methods and `noUncheckedIndexedAccess`

With `noUncheckedIndexedAccess: true`, indexing an array gives `T | undefined`:

```ts
const items = ['a', 'b'];
const first = items[0];         // string | undefined
const second = items[1];        // string | undefined — even though it exists!
```

```ts
const first = items.at(0);      // string | undefined
```

This is **correct** — out-of-bounds access returns `undefined` at runtime. Without the flag, `items[5]` is typed `string`, which is a lie.

```ts
// ❌ Without the flag, this looks fine but crashes
const value = items[10].toUpperCase();

// ✅ With the flag, the compiler catches it
```

### 11.10 Destructuring with `noUncheckedIndexedAccess`

```ts
const [first = 'default', second = 'default'] = items;
```

### 11.11 `Array.isArray` and `any[]`

```ts
function isStringArray(value: unknown): value is string[] {
  return Array.isArray(value) && value.every((v) => typeof v === 'string');
}
```

### 11.12 Sparse arrays

```ts
// A hole in the literal widens the element type to `number | undefined`
const sparse: (number | undefined)[] = [1, , 3];   // ✅
const strict: number[] = [1, , 3];                  // ❌ — 'number | undefined' is
                                                    //     not assignable to 'number'

// Reading the hole gives you `undefined`
console.log(sparse[1]);   // undefined
```

Under `strictNullChecks` a sparse array is **not** the same as `number[]`. If you want
`number[]`, fill the holes instead of eliding them.

---

## 12. Objects

### 12.1 Object types

```ts
interface User {
  id: string;
  name: string;
  email?: string;
  createdAt: Date;
}
```

### 12.2 Optional properties

```ts
interface User {
  id: string;
  name: string;
  email?: string;      // string | undefined
}

const u: User = { id: '1', name: 'Jane' };
u.email = undefined;  // ✅ — unless `exactOptionalPropertyTypes` is on, see §12.9
```

### 12.3 `readonly` properties

```ts
interface Config {
  readonly apiUrl: string;
}

config.apiUrl = 'other';   // ❌
```

### 12.4 Index signatures

```ts
interface Dictionary {
  [key: string]: number;
}

const scores: Dictionary = { math: 100, art: 90 };
scores.science = 95;      // ✅
scores.history = 'B+';    // ❌ — the value must be a number
scores.typo;              // number — every key "exists" (turn on noUncheckedIndexedAccess to get number | undefined)
```

### 12.5 Index signature constraints

```ts
interface Named {
  [key: string]: string | number;
  name: string;         // ✅ — string is assignable to string | number
}

interface Bad {
  [key: string]: string;
  count: number;        // ❌ — number isn't assignable to string
}
```

### 12.6 `Record` is usually better than an index signature

```ts
type Dictionary<T> = Record<string, T>;

const scores: Record<string, number> = { math: 100 };
```

### 12.7 `noPropertyAccessFromIndexSignature`

```ts
interface Config {
  [key: string]: string;
}

config.apiUrl;         // ❌ under this flag — must use config['apiUrl']
config['apiUrl'];      // ✅
```

### 12.8 Nested objects

```ts
interface Address {
  street: string;
  city: string;
}

interface User {
  id: string;
  address: Address;
}
```

### 12.9 Exact optional property types

```ts
interface Options {
  retries?: number;
}

// With exactOptionalPropertyTypes: true
const a: Options = { retries: 3 };        // ✅
const b: Options = { retries: undefined }; // ❌ — omit it instead
```

```ts
// The workaround when you genuinely need to distinguish
interface Options {
  retries?: number | undefined;
}
```

### 12.10 Methods in object types

```ts
interface Repository {
  find(id: string): Promise<User | null>;
  save(user: User): Promise<void>;
}
```

### 12.11 Call signatures and index signatures in an interface

```ts
interface Dictionary<T> {
  [key: string]: T;
}

interface Api {
  (endpoint: string): Promise<Response>;    // a call signature
  baseUrl: string;                            // a property
}
```

### 12.12 Object type inference gotchas

```ts
const users = [
  { name: 'Ada', admin: true },
  { name: 'Bob', admin: false },
];
// type: { name: string; admin: boolean }[] — the array widens the literals
```

```ts
const users = [
  { name: 'Ada', admin: true },
  { name: 'Bob', admin: false },
] as const;
// type: readonly [{ readonly name: "Ada"; readonly admin: true }, …]
```

---

## 13. Functions

### 13.1 Function annotations

```ts
function add(a: number, b: number): number {
  return a + b;
}

const add2 = (a: number, b: number): number => a + b;
```

### 13.2 Return type inference

```ts
function add(a: number, b: number) {
  return a + b;      // inferred as number
}
```

Annotate return types when:
- The function is **exported** (part of a public API).
- The inferred type is **verbose** or **not what you want**.
- The function returns **multiple branches** with different types.

```ts
// ✅ Explicit union return type
function parse(input: string): User | null {
  // …
}
```

### 13.3 Optional parameters

```ts
function greet(name: string, greeting?: string): string {
  return `${greeting ?? 'Hello'}, ${name}`;
}
```

```ts
function greet(name: string, greeting = 'Hello'): string {
  return `${greeting}, ${name}!`;
}
```

> **Optional parameters must come last** (unless followed by another optional/rest parameter).

### 13.4 Rest parameters

```ts
function sum(...values: number[]): number {
  return values.reduce((a, b) => a + b, 0);
}

function log(level: string, ...messages: string[]): void { }
```

### 13.5 Destructured parameters

```ts
function greet({ name, greeting = 'Hello' }: { name: string; greeting?: string }) {
  return `${greeting}, ${name}`;
}
```

```ts
// With a named interface — much more readable
interface GreetOptions {
  name: string;
  greeting?: string;
}

function greet({ name, greeting = 'Hello' }: GreetOptions) { }
```

### 13.6 Destructuring with defaults

```ts
function greet({ name = 'Guest' }: { name?: string } = {}) { }
```

### 13.7 Function overloads

```ts
function format(value: string): string;
function format(value: number, decimals: number): string;
function format(value: string | number, decimals?: number): string {
  if (typeof value === 'number') {
    return value.toFixed(decimals);
  }
  return value;
}

format('hello');       // ✅
format(1.5, 2);        // ✅
format(1.5);           // ❌ — no matching overload
```

> **Overloads are declarations only** — the implementation signature isn't callable. Put the implementation signature last and mark it non-public by not exporting it separately.

### 13.8 Generic overloads

```ts
function map<T, U>(items: T[], fn: (item: T, index: number) => U): U[];
function map<T, U>(items: T[], fn: (item: T, index: number) => U): U[] {
  return items.map(fn);
}
```

> An overload signature is a **declaration only** — it must be followed by an implementation. The implementation signature is not part of the public overload list, so its parameter types must be compatible with every overload above it.

### 13.9 `never` return for exhaustive functions

```ts
function assertNever(value: never): never {
  throw new Error(`Unexpected: ${value}`);
}
```

### 13.10 `void` vs `undefined` return

```ts
function log(): void { }
function get(): undefined { return undefined; }
```

A function returning `void` **can be assigned to** a function returning `undefined`? No — the reverse: `() => void` accepts any return type.

```ts
const fn: () => void = () => 42;   // ✅ allowed
```

### 13.11 `Promise` return types

```ts
async function loadUser(id: string): Promise<User> {
  const response = await fetch(`/api/users/${id}`);
  return response.json();
}
```

### 13.12 Callback types

```ts
function forEachItem(items: string[], fn: (item: string, index: number) => void): void {
  items.forEach(fn);
}
```

### 13.13 `this` parameters

```ts
interface Button {
  label: string;
  onClick(this: Button, event: MouseEvent): void;
}
```

### 13.14 `unknown` for callback params

```ts
// ❌ Too loose — the callback accepts anything
function forEach(fn: (item: unknown) => void) { }

// ✅ The generic version preserves the type
function forEach<T>(items: T[], fn: (item: T) => void) { }
```

### 13.15 Async arrow functions

```ts
const loadUser = async (id: string): Promise<User> => {
  const response = await fetch(`/api/users/${id}`);
  return response.json();
};
```

---

## 14. Generics

### 14.1 Why generics

```ts
// ❌ Returns any
function first(items: any[]): any { return items[0]; }

// ✅ Preserves the element type
function first<T>(items: T[]): T | undefined {
  return items[0];
}

const n = first([1, 2, 3]);      // number | undefined
const s = first(['a', 'b']);     // string | undefined
```

### 14.2 Generic constraints

```ts
function longest<T extends { length: number }>(a: T, b: T): T {
  return a.length >= b.length ? a : b;
}

longest('hello', 'world');   // ✅
longest(1, 2);               // ❌ — number has no length
```

### 14.3 The `keyof` constraint

```ts
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const user = { name: 'Jane', age: 30 };
getProperty(user, 'name');    // ✅ string
getProperty(user, 'email');   // ❌ — 'email' isn't a key of T
```

### 14.4 `typeof` in type position

```ts
const config = { retries: 3, timeout: 1000 };

function getConfig<K extends keyof typeof config>(key: K): (typeof config)[K] {
  return config[key];
}

getConfig('retries');   // ✅ number
getConfig('nope');      // ❌
```

### 14.5 Multiple constraints

```ts
function merge<T extends object, U extends object>(a: T, b: U): T & U {
  return { ...a, ...b };
}
```

### 14.6 Generic defaults

```ts
type ApiResponse<T = unknown> = {
  data: T;
  status: number;
};
```

```ts
function createStore<T = string>() {
  // …
}
```

### 14.7 `const` type parameters (TS 5.0)

```ts
function all<T extends readonly unknown[]>(values: T): T {
  return values;
}

const a = all([1, 2, 3]);
// type: number[]  ← literals widened

function allConst<const T extends readonly unknown[]>(values: T): T {
  return values;
}

const b = allConst([1, 2, 3]);
// type: readonly [1, 2, 3]  ← as if the caller had written `as const`
```

The `const` modifier only affects literals written **at the call site**; a variable that was already widened stays widened.

### 14.8 Generic inference from arguments

```ts
function pair<A, B>(a: A, b: B): [A, B] { return [a, b]; }

const result = pair('hello', 42);   // [string, number]
```

### 14.9 When inference fails

```ts
function zip<A, B>(a: A[], b: B[]): [A, B][] {
  throw new Error('Not implemented');
}

const z = zip(['a'], [1]);
// ✅ inferred as [string, number][]

const empty = zip([], []);
// ⚠️ no error — but nothing to infer from, so the result is [never, never][]
```

Fix with an explicit type argument:

```ts
const empty = zip<string, number>([], []);
```

### 14.10 Generic defaults

A default is used when a type parameter has **no inference candidates at all** — typically because it does not appear in the parameters:

```ts
function createState<T = string>(): { value: T | undefined } {
  return { value: undefined };
}

const s1 = createState();           // { value: string | undefined }
const s2 = createState<number>();   // { value: number | undefined }
```

Defaults do not help the `zip([], [])` case above: the empty arrays still provide a (useless) candidate, so the default is never consulted.

### 14.11 The `NoInfer` utility (TS 5.4)

`NoInfer<T>` marks a position that should be **checked against** `T` but must not **contribute** to inferring it.

```ts
function createStreetLight<C extends string>(colors: C[], defaultColor?: C) { }

createStreetLight(['red', 'yellow', 'green'], 'blue');
// ✅ compiles — 'blue' was used as an inference candidate, so C includes it
```

```ts
function createStreetLight<C extends string>(colors: C[], defaultColor?: NoInfer<C>) { }

createStreetLight(['red', 'yellow', 'green'], 'blue');
// ❌ Argument of type '"blue"' is not assignable to parameter of type '"red" | "yellow" | "green"'
```

### 14.12 Generic classes

```ts
class Stack<T> {
  private items: T[] = [];

  push(item: T): void { this.items.push(item); }
  pop(): T | undefined { return this.items.pop(); }
  peek(): T | undefined { return this.items[this.items.length - 1]; }
  get size(): number { return this.items.length; }
}

const stack = new Stack<string>();
stack.push('hello');
```

### 14.13 Indexed access on a type parameter

```ts
function firstElement<T extends readonly unknown[]>(arr: T): T[0] {
  throw new Error('Not implemented');
}
```

### 14.14 The `extends` clause with `infer`

```ts
type Unwrap<T> = T extends Promise<infer U> ? U : T;

type A = Unwrap<Promise<string>>;   // string
type B = Unwrap<number>;             // number
```

### 14.15 Generic arrow functions in `.tsx`

```tsx
// In .tsx, <T> is parsed as JSX — use a trailing comma or extends
const identity = <T,>(value: T): T => value;
const identity2 = <T extends unknown>(value: T): T => value;
```

### 14.16 When to use generics

| Use generics for | Don't |
|---|---|
| Functions that operate on many types | Functions that only ever handle one type |
| Collections (list, map, wrapper) | Over-generalising a simple function |
| APIs that preserve the caller's type | Adding a generic where `unknown` suffices |

---

## 15. Classes

### 15.1 Property declarations

```ts
class User {
  id: string;
  name: string;
  email?: string;
  private createdAt: Date = new Date();
  readonly id2 = 'readonly';

  constructor(id: string, name: string) {
    this.id = id;
    this.name = name;
  }
}
```

### 15.2 `strictPropertyInitialization`

With `strict` (which enables it), a property must be initialised or assigned in the constructor:

```ts
class User {
  id: string;          // ❌ Property 'id' has no initializer
  name: string = 'Jane';

  constructor(id: string) {
    this.id = id;      // ✅
  }
}
```

```ts
// The definite assignment assertion
class User {
  id!: string;         // ✅ "trust me, it's set somewhere"
}
```

> **Use `!` sparingly.** It silences the check without any verification. Prefer a default value or a constructor assignment.

### 15.3 `useDefineForClassFields`

```ts
class Base {
  name = 'base';
}

class Derived extends Base {
  name: string;           // ❌ TS2612: Property 'name' will overwrite the base property
  // declare name: string; // ✅ type-only redeclaration, emits nothing
}

// At runtime the plain redeclaration DEFINES a fresh, empty field:
// new Derived().name === undefined   (with the old assignment semantics it stayed 'base')
```

With `useDefineForClassFields: true` (the default for `target: ES2022` and later, and what the JavaScript standard does), class fields are created with `Object.defineProperty` semantics rather than plain assignment. Two consequences: a field redeclared in a subclass shadows the base value (use `declare name: string` when you only want to refine the type), and a field never triggers a setter inherited from the base class. See also [§15.9](#159-overriding-and-field-initialisation-order).

### 15.4 Parameter properties

```ts
class User {
  constructor(
    public readonly id: string,
    public name: string,
    private email?: string,
  ) {}
}
```

This declares and assigns the properties in one step.

### 15.5 Access modifiers

| Modifier | Accessible in | Notes |
|---|---|---|
| `public` | Everywhere | The default |
| `private` | The declaring class only | Compile-time only — still visible at runtime |
| `protected` | The class and subclasses | |
| `#` (ES private) | **Only inside the class body** | Enforced by the engine |

```ts
class Account {
  #balance = 0;                   // truly private
  protected owner = 'Jane';       // ⚠️ under strictPropertyInitialization, uninitialised
  private secret = 's3cret';      //    properties are an error — give them a value or `!`
}
```

> **`private` is not enforced at runtime.** `account['secret']` still works. Use `#` when you need real privacy.

### 15.6 Readonly

```ts
class Config {
  readonly apiUrl: string = 'https://api.example.com';
}
```

### 15.7 Method parameter properties and `readonly`

```ts
class Point {
  constructor(
    public readonly x: number,
    public readonly y: number,
  ) {}

  distanceTo(other: Point): number {
    return Math.hypot(this.x - other.x, this.y - other.y);
  }
}
```

### 15.8 Getters and setters

```ts
class Temperature {
  #celsius = 0;

  get fahrenheit(): number {
    return this.#celsius * 1.8 + 32;
  }

  set fahrenheit(value: number) {
    this.#celsius = (value - 32) / 1.8;
  }
}
```

> **Getter and setter types may differ.** Since TypeScript 4.3 a setter can accept a wider type than the getter returns (`set size(value: string | number)` with `get size(): number`), and since **5.1** the two types can be completely unrelated, as long as both are annotated explicitly.

### 15.9 Overriding and field initialisation order

```ts
class Base {
  name = 'base';
  describe() { return `Base:${this.name}`; }
}

class Derived extends Base {
  name = 'derived';    // ⚠️ runs AFTER super()
  describe() { return `Derived:${this.name}`; }
}
```

```ts
class Derived extends Base {
  name = 'derived';
  constructor() {
    super();
    // this.name is 'derived' here — subclass field initialisers run
    // immediately after super() returns, before the rest of the constructor
  }
}
```

The trap is the other direction: while the **base constructor** is running, the subclass fields do not exist yet.

```ts
class Base {
  constructor() { this.init(); }   // ⚠️ calls the overridden method…
  init() { }
}

class Derived extends Base {
  items: string[] = [];
  init() { this.items.push('x'); }   // 💥 this.items is still undefined
}
```

Avoid calling overridable methods from a constructor.

> **Never reference a field in a constructor before `super()` completes.** With `useDefineForClassFields`, a derived field assignment *overwrites* a base field set in the base constructor.

```ts
// ❌ Base sets a default; derived's field wipes it
class Base { items: string[] = []; }
class Derived extends Base {
  items = ['x'];   // replaces the base's array
}
```

### 15.10 `override`

```ts
class Derived extends Base {
  override describe() {
    return super.describe() + '!';
  }
}
```

With `noImplicitOverride: true`, forgetting `override` is an error — a useful guard when a base method is renamed.

### 15.11 Abstract classes

```ts
abstract class Shape {
  abstract area(): number;

  describe(): string {
    return `A shape with area ${this.area()}`;
  }
}

class Circle extends Shape {
  constructor(private radius: number) { super(); }
  area(): number { return Math.PI * this.radius ** 2; }
}
```

```ts
new Shape();   // ❌ — abstract classes can't be instantiated
```

### 15.12 `implements`

```ts
interface Serializable {
  serialize(): string;
}

class User implements Serializable {
  serialize(): string { return JSON.stringify(this); }
}
```

> `implements` is a **compile-time check only** — it's erased at runtime. It doesn't change the class's type.

### 15.13 Abstract methods and `implements`

A class can `implements` an interface with methods but must still declare them:

```ts
interface Logger {
  log(message: string): void;
}

class ConsoleLogger implements Logger {
  log(message: string): void {
    console.log(message);
  }
}
```

### 15.14 Static members

```ts
class HttpError extends Error {
  static readonly STATUS = 500;

  constructor(readonly status: number, message: string) {
    super(message);
    this.name = 'HttpError';
  }

  static isHttpError(error: unknown): error is HttpError {
    return error instanceof HttpError;
  }
}
```

### 15.15 Inheritance and generics

```ts
class Repository<T extends { id: string }> {
  constructor(protected items: T[] = []) {}

  find(id: string): T | undefined {
    return this.items.find((item) => item.id === id);
  }
}

class UserRepository extends Repository<User> {}
```

### 15.16 `this` types — polymorphic `this`

```ts
class Builder {
  private parts: string[] = [];

  add(part: string): this {
    this.parts.push(part);
    return this;
  }
}

class FancyBuilder extends Builder {
  fancy(): this {
    return this;
  }
}

new FancyBuilder().add('a').fancy();   // ✅ `this` is FancyBuilder
```

### 15.17 Class expression types

```ts
const Point = class {
  constructor(public x: number, public y: number) {}
};

type Point = InstanceType<typeof Point>;
```

### 15.18 Declaration merging

```ts
interface User {
  id: string;
}

interface User {
  name: string;
}
// User now has id and name
```

This works for `interface` and `class` (with `namespace`), but **not** for `type` aliases.

### 15.19 `declare` in a class

```ts
class MyLib {
  declare version: string;   // no runtime field emitted — the library provides it
}
```

### 15.20 `satisfies` with classes

```ts
class Config {
  constructor(public apiUrl: string, public retries: number) {}
}

const config = {
  apiUrl: 'https://api.example.com',
  retries: 3,
} satisfies Config;
```

---

## 16. Interfaces vs Type Aliases

### 16.1 The differences

| | `interface` | `type` |
|---|---|---|
| Extends | ✅ `extends` (conflicts are errors) | Use `&` (conflicts silently become `never`) |
| `implements` in a class | ✅ | ✅ (any object type; not a union) |
| Declaration merging | ✅ | ❌ |
| Union types | ❌ | ✅ |
| Intersection types | ❌ | ✅ |
| Tuple types | ❌ | ✅ |
| Conditional types | ❌ | ✅ |
| Mapped types | ❌ | ✅ |
| Error messages | Usually better | Sometimes worse |
| Assignable to `Record<string, unknown>` | ❌ (no implicit index signature) | ✅ |

### 16.2 Use `interface` for object shapes

```ts
interface User {
  id: string;
  name: string;
}
```

**Why:**
- Better error messages.
- Declaration merging.
- Extends other interfaces naturally.
- Consistent with most codebases.

### 16.3 Use `type` for everything else

```ts
type Id = string | number;
type Result<T> = { ok: true; value: T } | { ok: false; error: Error };
type Keys<T> = { [K in keyof T]: T[K] };
```

### 16.4 The practical rule

> **`interface` for object types, `type` for everything else.** This is the convention most widely used in the ecosystem.

### 16.5 Extending vs intersecting

```ts
interface Base { id: string; }
interface Extended extends Base { name: string; }

type Base = { id: string };
type Extended = Base & { name: string };
```

### 16.6 The implicit index signature difference

An object **type alias** is implicitly assignable to an index-signature type; an **interface** is not, because declaration merging could add incompatible members later.

```ts
interface UserI { name: string }
type UserT = { name: string };

declare function log(data: Record<string, unknown>): void;
declare const i: UserI;
declare const t: UserT;

log(t);   // ✅
log(i);   // ❌ Index signature for type 'string' is missing in type 'UserI'
```

Fix it at the receiving end (`data: object`, or a generic `T extends object`), or spread at the call site: `log({ ...i })`.

### 16.7 Empty interfaces

```ts
// ❌ An empty interface accepts anything non-nullish — it's almost never what you want
interface AnyObject { }
```

```ts
// ✅
type AnyObject = Record<string, unknown>;
```

### 16.8 Interface vs type in error messages

```ts
// With an interface
interface User { name: string; }

const u: User = { name: 42 };
// → "Type 'number' is not assignable to type 'string'"
```

```ts
// With a type alias
type User = { name: string };

const u: User = { name: 42 };
// → "Type '{ name: number; }' is not assignable to type '{ name: string; }'…"
```

The interface version names the property directly.

### 16.9 `interface` and generics

```ts
interface Box<T> {
  value: T;
}
```

```ts
type Box<T> = { value: T };
```

Both work. `interface` gives better errors.

---

## 17. Conditional Types

### 17.1 The basic form

```ts
type IsString<T> = T extends string ? true : false;

type A = IsString<string>;    // true
type B = IsString<number>;    // false
```

### 17.2 Distributive conditional types

When the checked type is a **naked type parameter**, the conditional distributes over union members.

```ts
type ToArray<T> = T extends any ? T[] : never;

type A = ToArray<string | number>;   // string[] | number[]
```

### 17.3 Non-distributive behaviour

```ts
type ToArrayNonDistributive<T> = [T] extends [any] ? T[] : never;

type A = ToArrayNonDistributive<string | number>;   // (string | number)[]
```

### 17.4 `infer`

```ts
type ElementOf<T> = T extends (infer E)[] ? E : never;

type A = ElementOf<string[]>;    // string
type B = ElementOf<number[]>;    // number
```

### 17.5 `infer` with `Promise`

```ts
type Unwrap<T> = T extends Promise<infer U> ? U : T;

type A = Unwrap<Promise<string>>;   // string
type B = Unwrap<string>;             // string
```

### 17.6 `infer` in function types

```ts
type FirstArg<T> = T extends (first: infer F, ...rest: any[]) => any ? F : never;

type A = FirstArg<(x: string, y: number) => void>;   // string
```

### 17.7 `infer` with `extends` constraints (TS 4.7+)

```ts
type FirstString<T> = T extends [infer S extends string, ...unknown[]] ? S : never;
```

### 17.8 `infer` with multiple candidates

```ts
type TupleOf<T> = T extends [infer A, infer B] ? [A, B] : never;

type A = TupleOf<[string, number]>;   // [string, number]
```

### 17.9 The `ReturnType` pattern

```ts
type MyReturnType<T> = T extends (...args: any[]) => infer R ? R : never;
```

### 17.10 Conditional types in generic functions

```ts
function stringify<T>(value: T): T extends string ? T : string {
  return (typeof value === 'string' ? value : JSON.stringify(value)) as any;
}
```

### 17.11 `infer` for extracting object properties

```ts
type Getters<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};

type G = Getters<{ name: string; age: number }>;
// { getName: () => string; getAge: () => number }
```

### 17.12 Recursive conditional types

```ts
type DeepReadonly<T> =
  T extends (infer U)[] ? readonly DeepReadonly<U>[] :
  T extends object ? { readonly [K in keyof T]: DeepReadonly<T[K]> } :
  T;
```

### 17.13 `Awaited`

```ts
type A = Awaited<Promise<string>>;   // string
type B = Awaited<Promise<Promise<number>>>;   // number
```

---

## 18. Mapped Types

### 18.1 The basic form

```ts
type ReadonlyAll<T> = {
  readonly [K in keyof T]: T[K];
};

type User = { id: string; name: string };
type ReadonlyUser = ReadonlyAll<User>;
```

### 18.2 Homomorphic mapped types

A mapped type is **homomorphic** when it uses `keyof T` directly — then it preserves modifiers, `?`, and `readonly` automatically.

```ts
type Optional<T> = { [K in keyof T]?: T[K] };
type Readonly<T> = { readonly [K in keyof T]: T[K] };
```

### 18.3 Non-homomorphic mapped types

A mapped type is **homomorphic** when it iterates `keyof T` directly (or a type parameter constrained to `keyof T`). Only then does it copy the `readonly` and `?` modifiers of the original properties. Iterating any other key set starts from a clean slate:

```ts
type Source = { readonly id: string; name?: string };

type Copy<T> = { [K in keyof T]: T[K] };                         // homomorphic
type Rebuilt<T> = { [K in Exclude<keyof T, never>]: T[K] };      // not homomorphic

type A = Copy<Source>;      // { readonly id: string; name?: string }
type B = Rebuilt<Source>;   // { id: string; name: string | undefined }  ← modifiers lost
```

Key remapping with `as` (§18.4) keeps the mapped type homomorphic.

### 18.4 Key remapping with `as`

```ts
type Getters<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};
```

```ts
type RemoveReadonly<T> = {
  -readonly [K in keyof T]: T[K];
};

type Nullable<T> = {
  [K in keyof T]: T[K] | null;
};
```

### 18.5 Filtering keys

```ts
type PickByValue<T, V> = {
  [K in keyof T as T[K] extends V ? K : never]: T[K];
};

type StringProps = PickByValue<{ id: string; age: number; name: string }, string>;
// { id: string; name: string }
```

### 18.6 Combined with conditionals

```ts
type GettersAndSetters<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
} & {
  [K in keyof T as `set${Capitalize<string & K>}`]: (value: T[K]) => void;
};
```

### 18.7 Mapped types over unions

```ts
type Flags<T> = {
  [K in keyof T]: boolean;
};

type UserFlags = Flags<{ id: string; name: string }>;
// { id: boolean; name: boolean }
```

### 18.8 The `as` clause and template literals

```ts
type EventHandlers<T> = {
  [K in keyof T as `on${Capitalize<string & K>}Change`]: (value: T[K]) => void;
};
```

### 18.9 `noUncheckedIndexedAccess` and mapped types

```ts
type Partial<T> = { [K in keyof T]?: T[K] };
```

Mapped types over an array type produce an array:

```ts
type NullableItems<T> = { [K in keyof T]: T[K] | null };
// For T = string[], this is (string | null)[]
```

### 18.10 The `Record` implementation

```ts
type Record<K extends keyof any, T> = {
  [P in K]: T;
};
```

### 18.11 The `Partial` implementation

```ts
type Partial<T> = {
  [P in keyof T]?: T[P];
};
```

### 18.12 The `Pick` implementation

```ts
type Pick<T, K extends keyof T> = {
  [P in K]: T[P];
};
```

### 18.13 The `Omit` implementation

```ts
type Omit<T, K extends keyof any> = Pick<T, Exclude<keyof T, K>>;
```

### 18.14 The `Required` implementation

```ts
type Required<T> = {
  [P in keyof T]-?: T[P];
};
```

> The `-?` modifier **removes** optionality; `-readonly` removes readonly.

### 18.15 Mapped type pitfalls

```ts
// ❌ `K` is string | number | symbol — template literals need `string & K`
type Getters<T> = { [K in keyof T as `get${K}`]: T[K] };            // error
type GettersOk<T> = { [K in keyof T as `get${string & K}`]: T[K] }; // ✅

// ⚠️ Iterating anything other than `keyof T` drops `readonly` and `?` (§18.3)
type Lossy<T> = { [K in Exclude<keyof T, never>]: T[K] };

// ✅ A homomorphic mapped type applied to a tuple or array maps the ELEMENTS
type Boxed<T> = { [K in keyof T]: { value: T[K] } };
type A = Boxed<[string, number]>;   // [{ value: string }, { value: number }]
```

Keep the iteration simple — `[K in keyof T]: …` — and put the complexity in the value type.

---

## 19. Template Literal Types

### 19.1 Basic template literal types

```ts
type Greeting = `Hello, ${string}`;

const a: Greeting = 'Hello, Jane';   // ✅
const b: Greeting = 'Goodbye, Jane'; // ❌
```

### 19.2 Combining with unions

```ts
type DomEvent = 'click' | 'focus';
type Handler = `on${Capitalize<DomEvent>}`;
// 'onClick' | 'onFocus'
```

### 19.3 Pattern matching with `infer`

```ts
type ParsePath<T extends string> =
  T extends `/users/${infer Id}` ? { userId: Id } :
  T extends `/posts/${infer Id}` ? { postId: Id } :
  never;

type A = ParsePath<'/users/42'>;   // { userId: '42' }
type B = ParsePath<'/posts/7'>;    // { postId: '7' }
```

### 19.4 CSS property helpers

```ts
type CssProperty = 'color' | 'background' | 'margin';

type CssValue<T extends string> = `${T}-${string}`;

type Margin = CssValue<'margin'>;   // 'margin-top' | 'margin-left' | …
```

### 19.5 Event handler names

```ts
type EventName<T> = `on${Capitalize<string & keyof T>}`;
```

### 19.6 Route definitions

```ts
type Route =
  | '/'
  | `/users/${string}`
  | `/posts/${string}`;

function navigate(route: Route) { }

navigate('/users/42');   // ✅
navigate('/nope');       // ❌
```

### 19.7 Template literal types and `keyof`

```ts
type Getters<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};
```

### 19.8 Uppercase/lowercase helpers

```ts
type Uppercase<S extends string> = intrinsic;
type Lowercase<S extends string> = intrinsic;
type Capitalize<S extends string> = intrinsic;
type Uncapitalize<S extends string> = intrinsic;
```

```ts
type ButtonEvent = 'click';
type Handler = `on${Capitalize<ButtonEvent>}`;   // 'onClick'
```

### 19.9 Practical use — typed API paths

```ts
type ApiPath =
  | '/users'
  | '/users/:id'
  | '/posts'
  | '/posts/:id';

function request<T>(path: ApiPath): Promise<T> {
  throw new Error('Not implemented');
}
```

### 19.10 Limitations

Template literal types can't do arithmetic or arbitrary pattern matching — only string concatenation and pattern matching with `infer`. They're not a parser generator.

---

## 20. Utility Types

### 20.1 Partial, Required, Readonly, Pick, Omit

```ts
interface User {
  id: string;
  name: string;
  email?: string;
}

type PartialUser = Partial<User>;
type RequiredUser = Required<User>;
type ReadonlyUser = Readonly<User>;
type Picked = Pick<User, 'id' | 'name'>;
type Omitted = Omit<User, 'email'>;
```

### 20.2 Record

```ts
type Users = Record<string, User>;
type Flags = Record<'admin' | 'editor', boolean>;
```

### 20.3 `Exclude` and `Extract`

```ts
type Status = 'idle' | 'loading' | 'success' | 'error';

type Excluded = Exclude<Status, 'error'>;
// 'idle' | 'loading' | 'success'

type Extracted = Extract<Status, 'loading' | 'error'>;
// 'loading' | 'error'
```

### 20.4 `NonNullable`

```ts
type A = NonNullable<string | null | undefined>;   // string
```

### 20.5 `ReturnType` and `Parameters`

```ts
function greet(name: string): string { return name; }

type Greet = ReturnType<typeof greet>;       // string
type GreetArgs = Parameters<typeof greet>;    // [name: string]
```

```ts
class Point { constructor(public x: number, public y: number) { } }

type PointArgs = ConstructorParameters<typeof Point>;   // [x: number, y: number]

// how the built-in is defined
type MyConstructorParameters<T extends abstract new (...args: any) => any> =
  T extends abstract new (...args: infer P) => any ? P : never;
```

### 20.6 `InstanceType`

```ts
class User { }
type UserInstance = InstanceType<typeof User>;   // User
```

### 20.7 `ThisType`

```ts
type ObjectDescriptor<T> = {
  data: T;
  getValue(this: ObjectDescriptor<T>): T;
};
```

### 20.8 `Awaited`

```ts
type A = Awaited<Promise<string>>;              // string
type B = Awaited<Promise<Promise<number>>>;      // number
```

### 20.9 `Uppercase` / `Lowercase` / `Capitalize`

```ts
type A = Uppercase<'hello'>;      // 'HELLO'
type B = Capitalize<'hello'>;     // 'Hello'
```

### 20.10 `NoInfer` (TS 5.4)

```ts
function createStreetLight<C extends string>(colors: C[], defaultColor?: NoInfer<C>) { }

createStreetLight(['red', 'yellow', 'green'], 'red');    // ✅
createStreetLight(['red', 'yellow', 'green'], 'blue');   // ❌ 'blue' is not one of the colours
```

`NoInfer<T>` stops that position from contributing to the inference of `T` (see §14.11).

### 20.11 `OmitThisParameter`

```ts
function greet(this: User, name: string) { }
type Greet = OmitThisParameter<typeof greet>;   // (name: string) => void
```

### 20.12 `PromiseConstructorLike` / `PromiseLike`

```ts
type Thenable<T> = PromiseLike<T>;
```

### 20.13 `IntrinsicElements` (React)

```ts
// React 18 and earlier — the global `JSX` namespace
type ButtonProps = JSX.IntrinsicElements['button'];
```

```ts
// React 19 and later — `JSX` moved under the `React` namespace
type ButtonProps = React.JSX.IntrinsicElements['button'];
```

> **React 19 removed the global `JSX` namespace.** With `@types/react@19` you get
> "Cannot find namespace 'JSX'" for the old form. Use `React.JSX.*` (or import the
> namespace explicitly) — and note this only affects *types*, not the JSX syntax itself.

### 20.14 Building your own

```ts
type DeepReadonly<T> = T extends (infer U)[]
  ? readonly DeepReadonly<U>[]
  : T extends object
    ? { readonly [K in keyof T]: DeepReadonly<T[K]> }
    : T;

type DeepPartial<T> = {
  [K in keyof T]?: T[K] extends object ? DeepPartial<T[K]> : T[K];
};

type Mutable<T> = {
  -readonly [K in keyof T]: T[K];
};

type Getters<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};
```

### 20.15 `ArrayElement` style helpers

```ts
type First<T extends readonly unknown[]> = T extends readonly [infer F, ...unknown[]] ? F : never;
type Last<T extends readonly unknown[]> = T extends readonly [...unknown[], infer L] ? L : never;
```

---

## 21. The `satisfies` Operator

`satisfies` (TS 4.9) **validates** a value against a type **without** changing the inferred type.

### 21.1 The problem it solves

```ts
// Without satisfies — the type widens, losing the literals
const theme = {
  primary: '#3b82f6',
  mode: 'dark',
};
// type: { primary: string; mode: string }

// With a type annotation — the literals are lost too
const theme: Theme = {
  primary: '#3b82f6',
  mode: 'dark',
};
// type: Theme — 'dark' is now just string
```

### 21.2 With `satisfies`

```ts
interface Theme {
  primary: string;
  mode: 'light' | 'dark';
}

const theme = {
  primary: '#3b82f6',
  mode: 'dark',
} satisfies Theme;

// type: { primary: string; mode: 'dark' }  ← literals preserved!
```

Now `theme.mode` is the literal `'dark'`, and `theme` is still checked against `Theme`.

### 21.3 `as const` vs `satisfies`

| | `as const` | `satisfies` |
|---|---|---|
| Makes properties `readonly` | ✅ | ❌ |
| Preserves literals | ✅ | ✅ (where the target type allows) |
| Validates the shape | ❌ | ✅ |
| Errors on extra properties | ❌ | ✅ (excess property check) |

```ts
// as const — maximal narrowing
const a = { mode: 'dark' } as const;
// { readonly mode: "dark" }

// satisfies — validation with inferred width
const b = { mode: 'dark' } satisfies { mode: 'light' | 'dark' };
// { mode: "dark" }
```

### 21.4 Catching typos

```ts
interface Routes {
  home: string;
  about: string;
  contact: string;
}

const routes = {
  home: '/',
  about: '/about',
  contct: '/contact',   // ❌ typo — satisfies catches it
} satisfies Routes;
```

### 21.5 The `as const satisfies` combination

```ts
const config = {
  apiUrl: 'https://api.example.com',
  retries: 3,
  features: ['a', 'b'],
} as const satisfies {
  apiUrl: `https://${string}`;
  retries: number;
  features: readonly string[];
};

// type: { readonly apiUrl: "https://api.example.com"; readonly retries: 3; readonly features: readonly ["a", "b"] }
```

This is the pattern for configuration objects: validate the shape, then freeze the literals.

### 21.6 `satisfies` with `Record`

```ts
const colors = {
  primary: '#3b82f6',
  danger: '#ef4444',
} satisfies Record<string, `#${string}`>;

// type: { primary: "#3b82f6"; danger: "#ef4444" } — each value is checked against the
// template literal type AND keeps its own literal type; the keys stay known too
```

### 21.7 `satisfies` with unions

```ts
type Result = { ok: true; value: string } | { ok: false; error: Error };

const success = { ok: true, value: 'a' } satisfies Result;
// type: { ok: true; value: string } — `ok` stays a literal
```

### 21.8 When to use `satisfies` vs an annotation

| Use `satisfies` | Use `: Type` |
|---|---|
| You want literals preserved | You want the type to *become* `Theme` |
| You want to catch typos | You want to guarantee the value stays assignable to `Theme` later |
| Config objects, route tables | Function return types, API boundaries |

---

## 22. Enums

### 22.1 Numeric enums

```ts
enum Direction {
  Up,        // 0
  Down,      // 1
  Left,      // 2
  Right,     // 3
}
```

```ts
const dir: Direction = Direction.Up;
dir === 0;            // ✅ — numeric enum members are numbers
Direction[0];         // 'Up' — numeric enums also get a reverse mapping (value → name)
```

### 22.2 String enums

```ts
enum Status {
  Idle = 'idle',
  Loading = 'loading',
}
```

> **String enums are opaque and one-directional.** There is no reverse mapping, and a plain string is not assignable to the enum: `const s: Status = 'idle'` is an error even though the runtime value is identical — you must write `Status.Idle`. (Comparing `Status.Idle === 'idle'` is allowed.)

### 22.3 The problems with enums

```ts
enum Direction { Up, Down }

const dir: Direction = 42;   // ❌ — arbitrary numbers are rejected
```

Since TypeScript 5.0, a numeric enum whose members are all literal rejects arbitrary numbers. But the asymmetry remains:

```ts
const n: number = Direction.Up;   // ✅ — enum members are assignable to number
```

And the **runtime** hole is the real problem — an enum is just a number (or string) at runtime, so nothing validates data that arrives from outside:

```ts
enum Status { Idle = 'idle', Loading = 'loading' }

const parsed = JSON.parse('{"status":"error"}') as { status: Status };
parsed.status === Status.Idle;   // false — and no compiler error, because of the `as`
```

### 22.4 Enums are not fully type-safe

```ts
enum Direction { Up, Down }

function move(d: Direction) { }

// ✅ any number is accepted at runtime
move(3 as any);
```

### 22.5 Enums are not erasable (until TS 5.x)

`enum` compiles to runtime code — it's not erasable syntax. That's why `erasableSyntaxOnly` exists (TS 5.8) and why `isolatedModules` + `const enum` don't mix.

### 22.6 `const enum`

```ts
const enum Direction {
  Up,
  Down,
}
```

Inlined at compile time — no runtime object. But it has issues with `isolatedModules` and bundlers.

### 22.7 The recommended alternative — union types

```ts
type Direction = 'up' | 'down';

function move(direction: Direction) { }

move('up');   // ✅
move('sideways');   // ❌
```

**Advantages:** zero runtime cost, fully erasable, simpler, better inference, works with `satisfies`.

### 22.8 The recommended alternative — const objects

When you need a *value* for each member:

```ts
const Direction = {
  Up: 'up',
  Down: 'down',
} as const;

type Direction = (typeof Direction)[keyof typeof Direction];
// 'up' | 'down'
```

```ts
function move(direction: Direction) { }

move(Direction.Up);   // ✅
move('sideways');     // ❌
```

### 22.9 When to use `enum`

Honestly: rarely.

| Use `enum` | Use a union |
|---|---|
| You need runtime values *and* the type | You need the type only |
| You're interoperating with an API that uses numeric enums | Almost everything else |
| You want reverse mapping (numeric value → name) or bit flags | — |

### 22.10 Enum members with values

```ts
enum Status {
  Idle = 'idle',
  Loading = 'loading',
  Success = 'success',
}

Object.values(Status);   // ['idle', 'loading', 'success']
```

### 22.11 Enum as a type and a value

```ts
enum Status { Idle = 'idle' }

let s: Status = Status.Idle;   // ✅
let t: Status = 'idle';        // ❌ — string enums are nominal
```

---

## 23. Namespaces

### 23.1 The syntax

```ts
namespace Geometry {
  export interface Point { x: number; y: number; }
  export function distance(a: Point, b: Point): number {
    return Math.hypot(a.x - b.x, a.y - b.y);
  }
}

const p: Geometry.Point = { x: 0, y: 0 };
Geometry.distance(p, { x: 3, y: 4 });
```

### 23.2 Why namespaces are discouraged

1. They add runtime code (an IIFE with an object).
2. They're not erasable syntax.
3. ES modules do the same job better.
4. They interfere with tree-shaking.
5. The "global namespace" pollution problem.

### 23.3 The migration

```ts
// Before
namespace Utils {
  export function format(s: string) { /* … */ }
}

// After
// utils.ts
export function format(s: string) { /* … */ }

// main.ts
import { format } from './utils';
```

### 23.4 `declare namespace` — ambient declarations

Still useful for describing **global** variables and existing JS libraries:

```ts
declare namespace MyLib {
  function doSomething(): void;
}
```

### 23.5 `declare module` — ambient module declarations

```ts
declare module 'legacy-lib' {
  export function oldApi(input: string): number;
}
```

### 23.6 Module augmentation

```ts
// express.d.ts — must be a module (have an import or export) to augment rather than replace
import 'express-serve-static-core';

declare module 'express-serve-static-core' {
  interface Request {
    user?: { id: string; role: 'admin' | 'user' };
  }
}
```

Augment the module that **declares** the interface. Express's `Request` is declared in `express-serve-static-core`, so that is the name to use.

### 23.7 The recommendation

**Use ES modules.** Reach for `declare namespace` only when describing the *global* scope of a script.

---

## 24. Modules & Type-Only Imports

### 24.1 `import type`

```ts
import type { User } from './types';

function render(user: User) { }
```

`import type` guarantees the import is **fully erased** at compile time — no runtime import is emitted.

### 24.2 `verbatimModuleSyntax`

With this flag (TS 5.0+), TypeScript **requires** type-only imports to be marked:

```ts
// ✅ Required with verbatimModuleSyntax
import type { User } from './types';
import { render } from './render';   // a value import

// ❌ Error: "import type" is required for type-only imports
import { User } from './types';
```

### 24.3 `isolatedModules`

```ts
import { type User, render } from './module';
```

This is the inline form — a value import with a type-only specifier.

### 24.4 `export type`

```ts
export type { User, Result };
export { render };
```

### 24.5 `declare` modules and re-exports

```ts
export type * from './types';   // TS 5.0+
```

### 24.6 Importing JSON

```ts
import data from './data.json' with { type: 'json' };
```

Requires `resolveJsonModule: true`.

### 24.7 Dynamic import types

```ts
const module = await import('./feature');
// module's type is inferred
```

```ts
type FeatureModule = typeof import('./feature');
```

### 24.8 `import()` types

```ts
type UserModule = typeof import('./user');

async function load(): Promise<UserModule> {
  return import('./user');
}
```

### 24.9 The `NodeNext` module resolution

```jsonc
{
  "compilerOptions": {
    "module": "nodenext",
    "moduleResolution": "nodenext"
  }
}
```

Under `nodenext`, TypeScript enforces Node's rules: `.js` extensions in relative imports, `import type` requirements, and correct `exports` map handling.

```ts
import { thing } from './thing.js';   // ✅ required with nodenext
```

### 24.10 `moduleResolution: bundler`

```jsonc
{
  "compilerOptions": {
    "module": "esnext",
    "moduleResolution": "bundler"
  }
}
```

Allows extensionless imports — matching what Vite, webpack, and esbuild do. Use this for front-end apps.

---

## 25. Declaration Files

### 25.1 What a `.d.ts` file is

A **declaration file** describes a module's types without containing implementation.

```ts
// types/legacy-lib.d.ts
declare module 'legacy-lib' {
  export interface Config {
    timeout: number;
  }
  export function init(config: Config): void;
}
```

### 25.2 Generating declarations

```jsonc
{
  "compilerOptions": {
    "declaration": true,
    "declarationMap": true,
    "emitDeclarationOnly": true,
    "outDir": "dist"
  }
}
```

### 25.3 `declarationMap`

Lets editors jump from a `.d.ts` back to the original `.ts` source. Requires publishing the source alongside the declarations.

### 25.4 Ambient declarations for globals

```ts
// types/globals.d.ts
declare const API_URL: string;
declare function track(event: string, payload?: Record<string, unknown>): void;

declare module '*.svg' {
  const src: string;
  export default src;
}
```

### 25.5 Wildcard module declarations

```ts
declare module '*.css';
declare module '*.png' {
  const content: string;
  export default content;
}
```

### 25.6 Global type augmentation

```ts
// types/global.d.ts
declare global {
  interface Window {
    myApp: { version: string };
  }
}

export {};
```

> The `export {}` makes the file a **module**, which is required for `declare global` to work.

### 25.7 `skipLibCheck`

```jsonc
{
  "compilerOptions": {
    "skipLibCheck": true
  }
}
```

Skips type checking of all `.d.ts` files. **Turn this on** — checking third-party declaration files wastes time and surfaces their bugs, not yours.

### 25.8 `@types` packages

```bash
npm install --save-dev @types/node @types/react
```

Types for untyped npm packages are published separately under the `@types` scope.

### 25.9 `DefinitelyTyped`

For packages with no `@types` package, [DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped) hosts community-maintained declarations.

### 25.10 Publishing types

```json
{
  "name": "my-lib",
  "types": "./dist/index.d.ts",
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "import": "./dist/index.js"
    }
  }
}
```

### 25.11 The `types` condition

Always put `"types"` **first** in an `exports` map — TypeScript matches conditions in order.

### 25.12 `typesVersions` for older consumers

```json
{
  "typesVersions": {
    "<=5.0": { "*": ["ts5.0/*"] }
  }
}
```

---

## 26. The `tsconfig.json`

### 26.1 The options that matter most

| Option | Default (TS 6.0 / 7.0) | What it does |
|---|---|---|
| `strict` | `true` | Enables all the strict flags below. Was `false` before 6.0. |
| `target` | Latest stable ECMAScript version | The JavaScript version to emit. `es5` is no longer supported. |
| `module` | `esnext` | The module system to emit |
| `moduleResolution` | Derived from `module` | How to resolve imports |
| `lib` | Derived from `target` | Which standard library APIs are available |
| `types` | `[]` | Which `@types/*` packages are loaded globally. No longer "everything in `node_modules/@types`" — list them (`["node"]`) or use `["*"]`. |
| `rootDir` | The tsconfig directory | Root of the input files (was "common source directory") |
| `jsx` | — | How JSX is compiled |
| `noEmit` | `false` | Don't write output files (use with a bundler) |
| `declaration` | `false` | Emit `.d.ts` files |
| `esModuleInterop` | `true` | CommonJS default-import interop. Can no longer be turned off. |
| `skipLibCheck` | `false` | Skip checking `.d.ts` files — **turn it on** |
| `resolveJsonModule` | Depends on `module` | Allow importing `.json` |
| `isolatedModules` | `false` | Ensure each file can be transpiled independently |
| `verbatimModuleSyntax` | `false` | Require `import type` for type-only imports |
| `noUncheckedSideEffectImports` | `true` | Error on `import './missing.css'` that resolves to nothing |

> **Upgrading from TypeScript 5.x?** These defaults changed in 6.0. The options that were deprecated in 6.0 are **errors** in 7.0: `target: "es5"`, `downlevelIteration`, `moduleResolution: "node"`/`"node10"`/`"classic"`, `module: "amd"`/`"umd"`/`"systemjs"`/`"none"`, `baseUrl`, `esModuleInterop: false`, and `alwaysStrict: false`. If a project "suddenly" cannot find `process` or `describe`, add `"types": ["node", "vitest/globals"]` (or whatever applies).

### 26.2 The `strict` family

`strict: true` turns on:

| Flag | What it catches |
|---|---|
| `noImplicitAny` | Un-annotated parameters |
| `strictNullChecks` | `undefined`/`null` not assignable to everything |
| `strictFunctionTypes` | Contravariant parameter checking |
| `strictBindCallApply` | Stricter `bind`/`call`/`apply` |
| `strictPropertyInitialization` | Class properties must be initialised |
| `noImplicitThis` | `this` is implicitly `any` |
| `alwaysStrict` | Emit `"use strict"` |
| `useUnknownInCatchVariables` | `catch (e)` is `unknown`, not `any` |

### 26.3 Additional strictness worth enabling

```jsonc
{
  "compilerOptions": {
    "noUncheckedIndexedAccess": true,     // arr[0] is T | undefined
    "exactOptionalPropertyTypes": true,   // { a?: string } ≠ { a: string | undefined }
    "noImplicitOverride": true,           // require `override` when overriding
    "noFallthroughCasesInSwitch": true,   // catch fallthrough bugs
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noPropertyAccessFromIndexSignature": true,
    "noImplicitReturns": true,            // all code paths must return
    "noImplicitAny": true,                // (already in strict)
    "useUnknownInCatchVariables": true,   // (already in strict)
    "allowUnusedLabels": false,
    "allowUnreachableCode": false
  }
}
```

### 26.4 `noUncheckedIndexedAccess` in detail

```ts
const items: string[] = ['a', 'b'];

const first = items[0];    // string | undefined — correct!
const second = items[1];   // string | undefined — even though it exists
```

This makes you handle the boundary case. It also affects `Record` lookups:

```ts
const config: Record<string, number> = {};
const value = config.anything;   // number | undefined
```

### 26.5 `exactOptionalPropertyTypes` in detail

```ts
interface Options {
  retries?: number;
}

// Without the flag
const a: Options = { retries: undefined };   // ✅

// With the flag
const b: Options = { retries: undefined };   // ❌ — omit the key instead
```

### 26.6 `noPropertyAccessFromIndexSignature`

```ts
interface Config {
  [key: string]: string;
}

config.apiUrl;       // ❌ — must use config['apiUrl']
config['apiUrl'];    // ✅
```

### 26.7 Module resolution modes

| Mode | For | Notes |
|---|---|---|
| `bundler` | Vite, webpack, esbuild, Parcel | Extensionless imports allowed |
| `node16` | Node 16+ | Follows Node's rules |
| `nodenext` | Current Node | Follows Node's rules, including `exports` maps |
| `node` / `node10` / `classic` | Legacy | Removed in TypeScript 7.0 |

```jsonc
// Front-end app
{ "module": "esnext", "moduleResolution": "bundler" }

// Node library
{ "module": "nodenext", "moduleResolution": "nodenext" }
```

### 26.8 `lib` and `target`

```jsonc
{
  "compilerOptions": {
    "target": "es2022",
    "lib": ["es2022", "dom", "dom.iterable"]
  }
}
```

- `target` — the syntax you can *use* and the output level.
- `lib` — the **APIs** available.

`lib` defaults to the APIs for `target`. Setting `target: "es2022"` but `lib: ["es5"]` would break `Promise`, `Map`, `Set`, etc.

```jsonc
// Node without the DOM
{ "lib": ["es2022"] }

// Browser code
{ "lib": ["es2022", "dom", "dom.iterable"] }
```

For Node, do not add `dom` to get `fetch` or `URL` — install `@types/node` and list it in `types`; it declares Node's own versions of those globals.

### 26.9 `paths` and `baseUrl`

```jsonc
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./src/*"],
      "~/*": ["./src/*"]
    }
  }
}
```

`baseUrl` is no longer needed — and no longer allowed: it was deprecated in TypeScript 6.0 and removed in 7.0. Write `paths` targets relative to the `tsconfig.json` (`"./src/*"`).

`paths` only affects **type checking**. The runtime or bundler needs to be told separately: Vite 8 can read them with `resolve: { tsconfigPaths: true }`; Node ignores them, so use `#`-prefixed subpath imports in `package.json` there.

### 26.10 `include`, `exclude`, `files`

```jsonc
{
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist", "**/*.test.ts"],
  "files": ["src/index.ts"]     // an explicit file list
}
```

### 26.11 `rootDir` and `outDir`

```jsonc
{
  "compilerOptions": {
    "rootDir": "./src",
    "outDir": "./dist"
  }
}
```

### 26.12 `references` and `composite`

```jsonc
// packages/core/tsconfig.json
{
  "compilerOptions": {
    "composite": true,
    "declaration": true,
    "rootDir": "src",
    "outDir": "dist"
  },
  "include": ["src"]
}
```

### 26.13 `noEmit` and the build workflow

```jsonc
{
  "compilerOptions": {
    "noEmit": true
  },
  "include": ["src"]
}
```

```json
{
  "scripts": {
    "typecheck": "tsc --noEmit",
    "build": "tsc -p tsconfig.build.json"
  }
}
```

### 26.14 `erasableSyntaxOnly` (TS 5.8)

```jsonc
{
  "compilerOptions": {
    "erasableSyntaxOnly": true
  }
}
```

Rejects syntax that generates runtime code — `enum`, `namespace` with runtime code, and parameter properties. Perfect for tools that only strip types (Node's type stripping, Bun, Deno).

### 26.15 `rewriteRelativeImportExtensions` (TS 5.7)

```jsonc
{
  "compilerOptions": {
    "rewriteRelativeImportExtensions": true,
    "allowImportingTsExtensions": true
  }
}
```

Lets you write `import { x } from './x.ts'` and have it emit as `./x.js`.

### 26.16 `noUncheckedSideEffectImports` (TS 5.6)

```jsonc
{
  "compilerOptions": {
    "noUncheckedSideEffectImports": true
  }
}
```

Requires that side-effect-only imports (`import './polyfill'`) actually exist — catching typos in polyfill paths.

### 26.17 A complete example

```jsonc
{
  "compilerOptions": {
    "target": "ES2022",
    "lib": ["ES2022", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "moduleResolution": "bundler",
    "jsx": "react-jsx",

    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noImplicitOverride": true,
    "noFallthroughCasesInSwitch": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,

    "esModuleInterop": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "verbatimModuleSyntax": true,
    "skipLibCheck": true,

    "noEmit": true,
    "sourceMap": true,

    "paths": { "@/*": ["./src/*"] }
  },
  "include": ["src", "types"]
}
```

---

## 27. Strict Mode

### 27.1 `strictNullChecks` — the big one

```ts
function len(value: string) {
  return value.length;
}

len(null);   // ❌ under strictNullChecks
```

### 27.2 Modelling absence explicitly

```ts
interface User {
  name: string;
  nickname?: string;      // string | undefined
}

function greet(user: User) {
  // console.log(user.nickname.length);  // ❌ — possibly undefined
  console.log(user.nickname?.length);        // ✅
  console.log(user.nickname?.length ?? 0);   // ✅
}
```

### 27.3 The `??` chain

```ts
const displayName = user.nickname ?? user.name ?? 'Anonymous';
```

### 27.4 `useUnknownInCatchVariables`

```ts
try {
  risky();
} catch (error) {
  // error: unknown  ✅
  if (error instanceof Error) {
    console.error(error.message);
  }
}
```

### 27.5 `noImplicitAny`

```ts
function add(a, b) { return a + b; }   // ❌ — a and b are implicitly any
```

### 27.6 `strictFunctionTypes`

```ts
type StringHandler = (value: string) => void;
type AnyHandler = (value: string | number) => void;

const upper: StringHandler = (value) => console.log(value.toUpperCase());

const handler: AnyHandler = upper;   // ❌ with strictFunctionTypes
handler(42);                         // …because this would crash at runtime
```

Function **parameters** are checked *contravariantly*: a function may be used where a wider parameter type is expected only if it can really handle that wider type. With `strictFunctionTypes` off, parameters are compared bivariantly and the assignment above compiles — unsound. (Methods written with method syntax, `on(value: string): void`, stay bivariant even in strict mode; write them as properties, `on: (value: string) => void`, to get the strict check.)

### 27.7 `strictPropertyInitialization`

```ts
class User {
  id: string;            // ❌ Property 'id' has no initializer
  name = 'Jane';         // ✅
}
```

### 27.8 `noImplicitThis`

```ts
const obj = {
  name: 'Jane',
  greet() { return this.name; },   // ✅ `this` is inferred
};

function loose() {
  return this;   // ❌ 'this' implicitly has type 'any'
}
```

### 27.9 Turning flags on gradually

```jsonc
{
  "compilerOptions": {
    "strict": true,
    "strictNullChecks": false   // ← you really want this OFF
  }
}
```

Better: migrate file by file.

```jsonc
{
  "files": ["src/legacy.ts"],
  "compilerOptions": { "strict": false }
}
```

```jsonc
{
  "include": ["src/new/**/*"],
  "compilerOptions": { "strict": true }
}
```

### 27.10 What `strict` doesn't catch

- Wrong logic
- Invalid API usage the types don't model
- Off-by-one errors
- Race conditions
- Anything about *runtime* data validity

Types are a **subset** of correctness, not the whole of it.

---

## 28. Defensive Programming

### 28.1 `unknown` at the boundary

```ts
async function loadConfig(): Promise<Config> {
  const response = await fetch('/api/config');
  const data: unknown = await response.json();
  return parseConfig(data);
}
```

### 28.2 Schema validation with Zod

Types are erased — they don't validate runtime data. Use a schema library.

```ts
import { z } from 'zod';

const UserSchema = z.object({
  id: z.string(),
  name: z.string(),
  email: z.email(),            // Zod 4; in Zod 3 this was z.string().email()
  age: z.number().int().positive(),
});

type User = z.infer<typeof UserSchema>;   // ✅ the type comes from the schema

function parseUser(data: unknown): User {
  return UserSchema.parse(data);   // throws if invalid
}
```

```ts
// Safe parsing
const result = UserSchema.safeParse(data);
if (result.success) {
  console.log(result.data);
} else {
  console.error(result.error.issues);
}
```

### 28.3 The runtime-type pattern without a library

```ts
function isRecord(value: unknown): value is Record<string, unknown> {
  return typeof value === 'object' && value !== null && !Array.isArray(value);
}

function hasKey<K extends string>(obj: unknown, key: K): obj is Record<K, unknown> {
  return isRecord(obj) && key in obj;
}
```

### 28.4 Validating an array of unknown

```ts
function isStringArray(value: unknown): value is string[] {
  return Array.isArray(value) && value.every((v) => typeof v === 'string');
}
```

### 28.5 `satisfies` for config validation

```ts
const ROUTES = {
  home: '/',
  about: '/about',
} satisfies Record<string, `/${string}`>;
```

`ROUTES.home` keeps its literal type `'/'`, and a typo such as `about: 'about'` (no leading slash) is a compile error.

### 28.6 Assertion functions

```ts
function assertDefined<T>(value: T | undefined | null, message = 'Value is required'): asserts value is T {
  if (value === undefined || value === null) {
    throw new Error(message);
  }
}
```

### 28.7 Exhaustiveness at runtime

```ts
function assertNever(value: never): never {
  throw new Error(`Unhandled value: ${JSON.stringify(value)}`);
}
```

### 28.8 Branded types for runtime-verified IDs

```ts
type UserId = string & { readonly __brand: 'UserId' };

function parseUserId(value: string): UserId {
  if (!/^u_\d+$/.test(value)) throw new Error('Invalid user id');
  return value as UserId;
}
```

### 28.9 Don't trust `any` from third-party code

```ts
// types/untyped-lib.d.ts  — an ambient module declaration lives in a .d.ts file
declare module 'untyped-lib' {
  export function getData(): any;
}
```

```ts
// ✅ Treat it as unknown and validate
import { getData } from 'untyped-lib';
const data: unknown = getData();
```

> **`declare module 'x'` means different things depending on the file.** In a **script** (a `.d.ts` file with no top-level import/export) it *declares* an ambient module. In a **module** it *augments* an existing one — and TS errors with "Invalid module name in augmentation" if that module doesn't exist. Keep ambient declarations in their own `.d.ts` file.

---

## 29. Type-Only APIs

### 29.1 `import type`

```tsx
import type { ReactNode } from 'react';

function Wrapper({ children }: { children: ReactNode }) {
  return <div>{children}</div>;
}
```

### 29.2 `export type`

```ts
export type { Props } from './types';
```

### 29.3 Inline type specifiers

```ts
import { type ReactNode, useState } from 'react';
```

### 29.4 `import()` in type position

```ts
// a TYPE exported by a module — no `typeof`
type ReactNodeType = import('react').ReactNode;

// the type of a VALUE exported by a module — needs `typeof`
type UseState = typeof import('react').useState;
```

### 29.5 `typeof import()` for dynamic modules

```ts
const routes = {
  home: () => import('./pages/Home'),
  about: () => import('./pages/About'),
} as const;

type RouteKey = keyof typeof routes;
```

### 29.6 Declaration merging across files

```ts
// types/express.d.ts
declare module 'express-serve-static-core' {
  interface Request {
    user?: { id: string };
  }
}
```

### 29.7 Ambient globals

```ts
declare global {
  interface Window {
    __APP_CONFIG__: { apiUrl: string };
  }
}

export {};
```

### 29.8 Why this matters

Erasing type-only imports:
- Reduces the emitted bundle.
- Avoids circular-import runtime issues.
- Makes it obvious that a symbol exists only at compile time.

---

## 30. Async & Iterators

### 30.1 Typing async functions

```ts
async function getUser(id: string): Promise<User> {
  const response = await fetch(`/api/users/${id}`);
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  return response.json();
}
```

### 30.2 `Promise.all` with mixed types

```ts
const [config, user] = await Promise.all([getConfig(), getUser(id)]);
// config: Config, user: User  ✅ — the tuple is preserved
```

### 30.3 `Promise.allSettled`

```ts
const results = await Promise.allSettled([getConfig(), getUser(id)]);
// results: [PromiseSettledResult<Config>, PromiseSettledResult<User>]  — a tuple, like Promise.all

const [config, user] = results;
if (config.status === 'fulfilled') {
  config.value;    // Config
} else {
  config.reason;   // any
}
```

### 30.4 `Promise.all` with a homogeneous array

```ts
const users = await Promise.all(ids.map(getUser));
// users: User[]  ✅
```

### 30.5 `async` iterators

```ts
async function* fetchPages(): AsyncGenerator<User> {
  let page = 1;
  while (true) {
    const users = await getUsers(page);
    if (users.length === 0) return;
    yield* users;
    page++;
  }
}

for await (const user of fetchPages()) {
  console.log(user);
}
```

### 30.6 Typing a generator

```ts
function* counter(): Generator<number, void, unknown> {
  let i = 0;
  while (true) yield i++;
}
```

### 30.7 `AsyncIterable` and `AsyncIterator`

```ts
function stream<T>(source: AsyncIterable<T>): AsyncGenerator<T> {
  throw new Error('Not implemented');
}
```

### 30.8 `for await...of` with `Symbol.asyncIterator`

```ts
class Countdown implements AsyncIterable<number> {
  constructor(private from: number) { }

  async *[Symbol.asyncIterator](): AsyncGenerator<number> {
    for (let i = this.from; i > 0; i--) {
      await new Promise((resolve) => setTimeout(resolve, 1000));
      yield i;
    }
  }
}

for await (const n of new Countdown(3)) {
  console.log(n);   // n: number
}
```

`Symbol.asyncIterator` is declared by the `es2018.asynciterable` lib, which every modern `target` includes — there is nothing to declare yourself.

### 30.9 Typed `fetch`

```ts
async function getJson<T>(url: string): Promise<T> {
  const response = await fetch(url);
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  return response.json() as Promise<T>;
}

const user = await getJson<User>('/api/users/1');
```

> The `as` cast is an **unchecked assertion** — it trusts the server. Validate with a schema when the data is untrusted.

### 30.10 A typed API client

```ts
type ApiRoutes = {
  '/api/users': User[];
  '/api/users/:id': User;
};

async function request<K extends keyof ApiRoutes>(
  path: K,
): Promise<ApiRoutes[K]> {
  const response = await fetch(path);
  return response.json() as Promise<ApiRoutes[K]>;
}
```

### 30.11 `Awaited` for nested promises

```ts
type Resolved = Awaited<ReturnType<typeof getUser>>;   // User
```

---

## 31. TypeScript with React

> The snippets below assume the usual imports are in scope:
> `import { useState, useReducer, useRef, useContext, createContext, forwardRef } from 'react';`
> and `import type { ReactNode } from 'react';` — add them to the top of your file.

### 31.1 Typing props

```tsx
interface ButtonProps {
  label: string;
  onClick?: () => void;
  variant?: 'primary' | 'secondary';
  children?: React.ReactNode;
}

export function Button({ label, onClick, variant = 'primary', children }: ButtonProps) {
  return (
    <button className={`btn btn--${variant}`} onClick={onClick}>
      {children ?? label}
    </button>
  );
}
```

### 31.2 Extending intrinsic element props

```tsx
interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: 'primary' | 'secondary';
}

export function Button({ variant = 'primary', ...props }: ButtonProps) {
  return <button className={`btn btn--${variant}`} {...props} />;
}
```

### 31.3 `React.FC` and why it's often avoided

```tsx
const Button: React.FC<ButtonProps> = ({ label }) => <button>{label}</button>;
```

`React.FC` no longer includes `children` implicitly (since React 18 types). Many teams prefer a plain function with an explicit props type — it avoids the implicit-children trap.

> **The return type of `FC` changed too.** In `@types/react@18` it was `ReactElement | null`;
> in `@types/react@19` it is `ReactNode | Promise<ReactNode>`. A component that returns
> `void` is no longer assignable to `React.FC`.

### 31.4 Children

```tsx
interface PanelProps {
  title: string;
  children: React.ReactNode;   // ✅ explicit
}
```

### 31.5 Event handlers

```tsx
function handleChange(event: React.ChangeEvent<HTMLInputElement>) {
  console.log(event.target.value);   // ✅ typed as string
}
```

```tsx
// Inline handlers infer automatically
<input onChange={(e) => setValue(e.target.value)} />
```

### 31.6 `useState` typing

```tsx
const [count, setCount] = useState(0);            // number
const [name, setName] = useState('');             // string
const [user, setUser] = useState<User | null>(null);
```

```tsx
// The explicit form
const [count, setCount] = useState<number>(0);
```

### 31.7 `useReducer` typing

```tsx
type State = { count: number };
type Action = { type: 'increment' } | { type: 'decrement' } | { type: 'reset' };

function reducer(state: State, action: Action): State {
  switch (action.type) {
    case 'increment': return { count: state.count + 1 };
    case 'decrement': return { count: state.count - 1 };
    case 'reset': return { count: 0 };
  }
}

const [state, dispatch] = useReducer(reducer, { count: 0 });
```

### 31.8 `useRef` typing

```tsx
const inputRef = useRef<HTMLInputElement>(null);
const timeoutRef = useRef<ReturnType<typeof setTimeout> | null>(null);

inputRef.current?.focus();
```

> **`useRef<T>(null)` gives `RefObject<T | null>`; `useRef<T>(null!)` gives `RefObject<T>`.** Prefer the first and use `?.`.

### 31.9 Typing context

```tsx
interface ThemeContextValue {
  theme: 'light' | 'dark';
  toggleTheme: () => void;
}

const ThemeContext = createContext<ThemeContextValue | undefined>(undefined);

function useTheme(): ThemeContextValue {
  const context = useContext(ThemeContext);
  if (!context) throw new Error('useTheme must be used within a ThemeProvider');
  return context;
}
```

### 31.10 Typing custom hooks

```tsx
function useFetch<T>(url: string): { data: T | null; error: Error | null; loading: boolean } {
  throw new Error('Not implemented');
}
```

### 31.11 Generic components

```tsx
interface ListProps<T> {
  items: T[];
  renderItem: (item: T) => React.ReactNode;
  keyExtractor: (item: T) => string;
}

function List<T>({ items, renderItem, keyExtractor }: ListProps<T>) {
  return <ul>{items.map((item) => <li key={keyExtractor(item)}>{renderItem(item)}</li>)}</ul>;
}
```

### 31.12 Props with unions (discriminated)

```tsx
type ButtonProps =
  | { variant: 'primary'; onClick: () => void }
  | { variant: 'link'; href: string };

function Button(props: ButtonProps) {
  if (props.variant === 'link') {
    return <a href={props.href}>…</a>;
  }
  return <button onClick={props.onClick}>…</button>;
}
```

### 31.13 `as const` for prop objects

```tsx
const variants = {
  primary: 'btn--primary',
  secondary: 'btn--secondary',
} as const;
```

### 31.14 Typing `styled-components`

```tsx
const Button = styled.button`
  padding: 0.5rem 1rem;
`;
```

### 31.15 `satisfies` for component prop maps

```tsx
const sizeClasses = {
  sm: 'text-sm',
  md: 'text-base',
  lg: 'text-lg',
} satisfies Record<'sm' | 'md' | 'lg', string>;
```

### 31.16 `forwardRef` and `ref` typing

```tsx
interface InputProps extends React.InputHTMLAttributes<HTMLInputElement> {
  label: string;
}

export const Input = forwardRef<HTMLInputElement, InputProps>(
  ({ label, ...props }, ref) => (
    <label>
      {label}
      <input ref={ref} {...props} />
    </label>
  ),
);

Input.displayName = 'Input';
```

### 31.17 Typing API data with a schema

```tsx
const UserSchema = z.object({ id: z.string(), name: z.string() });
type User = z.infer<typeof UserSchema>;

function UserCard({ user }: { user: User }) { /* … */ }
```

---

## 32. TypeScript with Node

### 32.1 A Node `tsconfig.json`

```jsonc
{
  "compilerOptions": {
    "target": "ES2022",
    "lib": ["ES2022"],
    "module": "nodenext",
    "moduleResolution": "nodenext",
    "types": ["node"],
    "strict": true,
    "outDir": "dist",
    "rootDir": "src",
    "declaration": true,
    "sourceMap": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "noUncheckedIndexedAccess": true
  },
  "include": ["src"]
}
```

### 32.2 Node's native type stripping (Node 22.6+)

```bash
node --experimental-strip-types app.ts
```

Node 22.18+ enables it by default. This requires **erasable syntax only** — no `enum`, no `namespace` with runtime code, no parameter properties:

```jsonc
{
  "compilerOptions": {
    "erasableSyntaxOnly": true
  }
}
```

### 32.3 `tsx` for a dev workflow

```bash
npx tsx watch src/index.ts
```

### 32.4 Typing the filesystem

```ts
import { readFile } from 'node:fs/promises';

const contents = await readFile('./data.json', 'utf8');
```

### 32.5 Typing process and env

```ts
const port = Number(process.env.PORT ?? '3000');
```

```ts
// A typed env helper
function requireEnv(name: string): string {
  const value = process.env[name];
  if (!value) throw new Error(`Missing environment variable: ${name}`);
  return value;
}

const apiKey = requireEnv('API_KEY');
```

### 32.6 Typing an Express handler

```ts
import type { Request, Response, NextFunction } from 'express';

function getUser(req: Request, res: Response, next: NextFunction) {
  res.json({ id: '1' });
}
```

### 32.7 Augmenting Express types

```ts
declare global {
  namespace Express {
    interface Request {
      user?: { id: string; role: 'admin' | 'user' };
    }
  }
}

export {};
```

### 32.8 `node:` prefixes

```ts
import { readFile } from 'node:fs/promises';
import path from 'node:path';
```

The `node:` prefix marks the import as a Node built-in and avoids bundler shimming.

### 32.9 `package.json` for a Node library

```json
{
  "name": "my-lib",
  "type": "module",
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "import": "./dist/index.js"
    }
  },
  "types": "./dist/index.d.ts",
  "files": ["dist"],
  "scripts": {
    "build": "tsc -p tsconfig.build.json"
  }
}
```

### 32.10 `type: "module"` and import extensions

Under `nodenext` + `type: "module"`, relative imports need the `.js` extension:

```ts
import { helper } from './helper.js';
```

### 32.11 `tsdown` / `tsup`-style builds

```bash
npx tsdown src/index.ts --dts --format esm,cjs
```

Generates both ESM and CJS plus declarations. `tsdown` (built on Rolldown) is the successor recommended by the `tsup` project, which is no longer actively maintained; the CLI is nearly identical.

---

## 33. Migrating JavaScript to TypeScript

### 33.1 Rename first, don't convert

```bash
git mv src/utils.js src/utils.ts
```

Fix the compile errors with minimal type annotations. **Don't rewrite the code at the same time** — you want to review two small, mechanical changes, not one big one.

### 33.2 Start with `allowJs`

```jsonc
{
  "compilerOptions": {
    "allowJs": true,
    "checkJs": false
  }
}
```

This lets TypeScript understand your JS files without checking them, so you can migrate incrementally.

### 33.3 Enable `checkJs` file by file

```jsonc
// jsconfig.json for JS projects, or tsconfig with allowJs
{
  "compilerOptions": {
    "allowJs": true,
    "checkJs": true,
    "strict": false
  },
  "include": ["src/legacy/**/*"]
}
```

### 33.4 The `// @ts-check` pragma

```js
// @ts-check
```

Type checks this single JS file without converting it. Great for finding the worst offenders first.

### 33.5 `// @ts-nocheck`

```js
// @ts-nocheck
```

Skips checking a file entirely.

### 33.6 `// @ts-expect-error`

```ts
// @ts-expect-error — the legacy API returns a string, not a number
const id = parseInt(rawId);
```

> **`@ts-expect-error` errors if the line *stops* being an error.** That's the point — it keeps the suppression honest. `@ts-ignore` doesn't, so it rots silently.

### 33.7 A migration order that works

1. `allowJs: true`, `checkJs: false`
2. Turn on `strict: false` first
3. Convert leaf utilities (pure functions, no dependencies) to `.ts`
4. Add types where they're obvious, `any` where they aren't
5. Flip `strict: true` and fix the fallout
6. Replace `any` with `unknown` and add narrowing
7. Replace `any` with proper types

### 33.8 Adding types without changing behaviour

```ts
// Before
export function slugify(text) {
  return text.toLowerCase().replace(/[^a-z0-9]+/g, '-');
}

// After
export function slugify(text: string): string {
  return text.toLowerCase().replace(/[^a-z0-9]+/g, '-');
}
```

### 33.9 Typing untyped third-party code

```ts
declare module 'some-untyped-lib' {
  export function doThing(input: string): Promise<void>;
}
```

### 33.10 Don't type the whole codebase at once

TypeScript's value is **incremental**. Convert one module, land it, move on. A big-bang conversion produces a diff nobody can review.

---

## 34. Common Errors & Fixes

### 34.1 "Object is possibly 'null' or 'undefined'"

```ts
function len(value: string | undefined) {
  return value.length;   // ❌
}
```

```ts
// ✅ Handle it
return value?.length ?? 0;

// ✅ Or assert the invariant
return value!.length;
```

### 34.2 "Type 'X' is not assignable to type 'Y'"

```ts
interface Animal { name: string; }
interface Dog extends Animal { breed: string; }

function setAnimal(a: Animal) { }

const dog: Dog = { name: 'Rex', breed: 'Beagle' };
setAnimal(dog);   // ✅ — Dog has all of Animal's members
```

```ts
const animal: Animal = { name: 'Rex' };
setAnimal(animal);   // ✅
```

```ts
setAnimal({ name: 'Rex' });   // ✅
setAnimal({ name: 'Rex', breed: 'Beagle' });   // ❌ — excess property
```

### 34.3 "Argument of type 'X' is not assignable to parameter of type 'Y'"

Usually a mismatch between `readonly` and mutable, or a missing generic parameter.

```ts
function process(items: string[]) { }
const readonlyItems: readonly string[] = ['a'];
process(readonlyItems);   // ❌ — readonly string[] isn't assignable to string[]
```

```ts
function process(items: readonly string[]) { }   // ✅
```

### 34.4 "Type 'X' is not assignable to type 'Y' with 'exactOptionalPropertyTypes'"

```ts
interface Options { retries?: number; }
const o: Options = { retries: undefined };   // ❌
```

```ts
interface Options { retries?: number | undefined; }   // ✅
```

### 34.5 "Element implicitly has an 'any' type because expression of type 'string' can't be used to index"

```ts
const prices = { apple: 1, pear: 2 };

function priceOf(name: string) {
  return prices[name];   // ❌ `string` could be any key, not just 'apple' | 'pear'
}
```

```ts
// ✅ accept only the real keys
function priceOf(name: keyof typeof prices) {
  return prices[name];
}

// ✅ or check at runtime when the key comes from outside
function lookup(name: string): number | undefined {
  return Object.hasOwn(prices, name) ? prices[name as keyof typeof prices] : undefined;
}

// ✅ or declare the object as a dictionary in the first place
const table: Record<string, number> = { apple: 1, pear: 2 };
```

### 34.6 "This expression is not callable"

```ts
const labels: { [key: string]: string } = {};
labels['doThing']();   // ❌ — "This expression is not callable. Type 'String' has no call signatures."

const handlers: { [key: string]: () => void } = {};
handlers['doThing']();   // ✅ (with noUncheckedIndexedAccess: "possibly undefined" — use ?.())
```

The value you are calling is not a function type — or is a union in which not every member is callable. Narrow it first.

### 34.7 "Cannot invoke an object which is possibly 'undefined'"

```ts
declare const fn: (() => void) | undefined;
fn();          // ❌
fn?.();        // ✅
fn!();         // ✅ (assertion)
```

### 34.8 "Spread types may only be created from object types"

```ts
declare const data: unknown;              // e.g. the result of JSON.parse
const copy = { ...data };                 // ❌ `unknown` might not be an object
```

```ts
// ✅ narrow to an object type first
if (typeof data === 'object' && data !== null) {
  const copy = { ...data };
}
```

### 34.9 "Property 'x' does not exist on type 'never'"

TypeScript has narrowed the value down to **nothing**: every member of the union was ruled out by earlier checks. In a `switch` with a `never` default that is the exhaustiveness check doing its job — add the missing case. Elsewhere it usually means a condition can never be true (for example, comparing against a value that is not in the union) or a variable was inferred as `never[]` from an empty array literal — annotate it.

### 34.10 "Type 'undefined' is not assignable to type 'string'"

```ts
const value: string = maybeUndefined;   // ❌
```

```ts
const value = maybeUndefined ?? '';      // ✅
```

### 34.11 "Cannot redeclare block-scoped variable"

Two `const`/`let`/`class` declarations with the same name in the same scope. Often caused by an accidental copy-paste or a missing import boundary.

### 34.12 "Function expression, which lacks return-type annotation, implicitly has an 'any' return type"

```ts
const fn = (x) => x;   // ❌ with noImplicitAny
const fn = (x: number): number => x;   // ✅
```

### 34.13 "Argument of type 'void' is not assignable"

```ts
function doSomething(): void { }
const result = doSomething();   // result is void
```

### 34.14 The `satisfies` operator vs an annotation error

```ts
const x = { a: 1 } satisfies Record<string, number>;
// ✅

const x: Record<string, number> = { a: 1 };
// ✅ but x.a is number, not 1
```

### 34.15 "Cannot find name 'process' or 'console'"

Your `lib` doesn't include the Node or DOM types:

```jsonc
{
  "compilerOptions": {
    "lib": ["ES2022", "DOM"],
    "types": ["node"]     // for Node globals
  }
}
```

### 34.16 "Cannot find module 'react' or its corresponding type declarations"

```bash
npm install --save-dev @types/react
```

### 34.17 Generic inference failing

```ts
function identity<T>(value: T): T { return value; }

const result = identity(1);   // ✅ number
const result2 = identity(null);   // T = null
```

Provide the type argument explicitly when inference can't work:

```ts
identity<string>(someValue);
```

### 34.18 `noUncheckedIndexedAccess` errors everywhere

This flag is strict but correct. Fix the code rather than disabling it:

```ts
const item = items[index];
if (!item) continue;   // ✅
```

Or use `.at()` and check for `undefined`.

### 34.19 Circular type references

```ts
interface Node {
  children: Node[];   // ✅ — arrays break the infinite expansion
}

type A = B;    // ❌ "Type alias 'A' circularly references itself"
type B = A;
```

Use an `interface` for one side of a mutual reference.

### 34.20 "Type instantiation is excessively deep"

Usually a deeply recursive conditional type. Break the recursion with a depth limit, or simplify.

```ts
// a tuple of decreasing numbers acts as a compile-time counter
type Prev = [never, 0, 1, 2, 3, 4, 5];

type DeepReadonly<T, Depth extends number = 5> =
  Depth extends 0 ? T :
  T extends readonly (infer U)[] ? readonly DeepReadonly<U, Prev[Depth]>[] :
  T extends object ? { readonly [K in keyof T]: DeepReadonly<T[K], Prev[Depth]> } :
  T;
```

---

## 35. Testing & Tooling

### 35.1 TypeScript-aware testing

```ts
import { describe, it, expect } from 'vitest';
import { formatPrice } from './price';

describe('formatPrice', () => {
  it('formats a number', () => {
    expect(formatPrice(1299)).toBe('$1,299.00');
  });
});
```

### 35.2 Typing test fixtures

```ts
import type { User } from './types';

export const createUser = (overrides: Partial<User> = {}): User => ({
  id: '1',
  name: 'Jane',
  email: 'jane@example.com',
  ...overrides,
});
```

### 35.3 Type-level tests

```ts
import { expectTypeOf } from 'vitest';
import type { Equal } from './types';

it('infers the right type', () => {
  expectTypeOf(getUser('1')).toEqualTypeOf<Promise<User>>();
});
```

```ts
// A manual Equal type
type Equal<X, Y> =
  (<T>() => T extends X ? 1 : 2) extends
  (<T>() => T extends Y ? 1 : 2) ? true : false;

type Assert<T extends true> = T;
type Test = Assert<Equal<ReturnType<typeof getUser>, Promise<User>>>;
```

### 35.4 ESLint with TypeScript

```js
// eslint.config.js
import { defineConfig } from 'eslint/config';
import js from '@eslint/js';
import tseslint from 'typescript-eslint';

export default defineConfig(
  js.configs.recommended,
  tseslint.configs.recommendedTypeChecked,
  {
    languageOptions: {
      parserOptions: {
        projectService: true,
        tsconfigRootDir: import.meta.dirname,
      },
    },
    rules: {
      '@typescript-eslint/no-unused-vars': ['error', { argsIgnorePattern: '^_' }],
      '@typescript-eslint/consistent-type-imports': 'error',
      '@typescript-eslint/no-explicit-any': 'warn',
      '@typescript-eslint/no-floating-promises': 'error',
    },
  },
);
```

> **TypeScript 7 and typescript-eslint.** Type-aware lint rules need the compiler's programmatic API, which the native 7.0 compiler does not expose yet. Until it does, install the JavaScript-based compiler alongside it — `npm i -D @typescript/typescript6` — which typescript-eslint and similar tools use, while `tsc` itself runs the fast native build. Check the typescript-eslint docs for the currently supported setup.

### 35.5 Type-aware lint rules worth enabling

| Rule | Catches |
|---|---|
| `no-floating-promises` | Forgetting `await` on a promise |
| `no-misused-promises` | Passing an async function where `void` is expected |
| `await-thenable` | `await`ing a non-promise |
| `no-unnecessary-type-assertion` | Redundant `as` casts |
| `no-non-null-assertion` | `!` operators |
| `require-await` | `async` functions with no `await` |
| `no-unsafe-assignment` | Assigning `any` to a typed variable |

### 35.6 Prettier

```bash
npx prettier --write "src/**/*.ts"
```

### 35.7 The `tsc --noEmit` CI step

```yaml
# .github/workflows/ci.yml
- run: npm ci
- run: npm run typecheck
- run: npm run lint
- run: npm test
```

### 35.8 Bundle size safety

```bash
npx tsc --noEmit --noUnusedLocals --noUnusedParameters
npx vite-bundle-visualizer
```

### 35.9 Type performance

TypeScript's checker is fast, but some patterns are pathological:

- Deeply recursive conditional types
- Huge unions (>10,000 members)
- Complex mapped types over large types
- `any` in hot generic positions

```bash
npx tsc --diagnostics
npx tsc --generateTrace ./trace
```

The `--generateTrace` output can be opened in `chrome://tracing` or [Perfetto](https://ui.perfetto.dev), or summarised with [`@typescript/analyze-trace`](https://github.com/microsoft/typescript-analyze-trace).

### 35.10 `tsc --watch` vs project references

For a large monorepo, project references give you incremental builds that `tsc --watch` can't.

---

## 36. Cheat Sheet

### 36.1 Basic annotations

```ts
let a: string;
let b: number = 1;
let c: boolean = true;
let d: string[] = [];
let e: [string, number] = ['a', 1];
let f: Record<string, number> = {};
```

### 36.2 Unions and intersections

```ts
type U = string | number;
type I = { a: string } & { b: number };
```

### 36.3 Utility types

```text
Partial<T>   Required<T>   Readonly<T>   Pick<T, K>   Omit<T, K>
Record<K,V>  Exclude<T,U>  Extract<T,U>  NonNullable<T>
ReturnType<F>  Parameters<F>  InstanceType<T>  Awaited<T>
Uppercase<S>  Lowercase<S>  Capitalize<S>  Uncapitalize<S>
NoInfer<T>   OmitThisParameter<F>
```

### 36.4 Generics

```ts
function f<T>(value: T): T { return value; }
function g<T extends { id: string }>(value: T): void { }
function h<K extends keyof T, T>(obj: T, key: K): T[K] { return obj[key]; }
```

### 36.5 Narrowing

```text
typeof x === 'string'
x instanceof Foo
'key' in x
x === null
Array.isArray(x)
value is Type           — user-defined guard
asserts value is Type  — assertion function
```

### 36.6 The special types

```text
unknown    — the top type (safe)
any        — opting out of checks (unsafe)
never      — the bottom type (impossible)
void       — nothing returned
```

### 36.7 Classes

```ts
class A extends B implements C {
  readonly prop = 'x';
  private secret = 'y';
  protected internal = 'z';
  #trulyPrivate = 'w';
  static staticProp = 's';

  constructor(public param: string) { super(); }
  get value(): number { return 1; }
  set value(v: number) { }
  override method(): void { super.method(); }
}
```

### 36.8 `satisfies` vs `as const` vs `: Type`

```ts
const a = { x: 1 } as const;               // readonly + literals
const b = { x: 1 } satisfies { x: number }; // validated, type inferred
const c: { x: number } = { x: 1 };          // the type IS { x: number }
```

### 36.9 Conditional and mapped types

```ts
type Cond<T> = T extends string ? 'str' : 'other';
type Mapped<T> = { readonly [K in keyof T]: T[K] };
type Remap<T> = { [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K] };
```

### 36.10 Template literal types

```ts
type Path = `/users/${string}`;
type Handler = `on${Capitalize<'click' | 'focus'>}`;   // 'onClick' | 'onFocus'
```

### 36.11 The strict flags that matter

```jsonc
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noImplicitOverride": true,
    "noFallthroughCasesInSwitch": true,
    "verbatimModuleSyntax": true,
    "isolatedModules": true,
    "skipLibCheck": true
  }
}
```

### 36.12 Common errors → fixes

| Error | Fix |
|---|---|
| Possibly 'null' or 'undefined' | `?.` / `??` / an explicit check |
| Not assignable to type | Fix the shape; don't `as` |
| Not assignable to 'readonly' | Accept `readonly T[]` in the signature |
| Excess property | Remove the property or widen the target |
| Implicitly has an 'any' type | Annotate it |
| Element implicitly has an 'any' type | `as const` or a generic constraint |
| Cannot invoke possibly 'undefined' | `fn?.()` |

---

## 37. Further Reading

### Official

- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html) — *the* reference
- [TypeScript release notes](https://www.typescriptlang.org/docs/handbook/release-notes/overview.html) — every version, including 6.0 and 7.0
- [TypeScript blog](https://devblogs.microsoft.com/typescript/) — release announcements and migration notes
- [TypeScript Documentation on GitHub](https://github.com/microsoft/TypeScript-Website)
- [TSConfig reference](https://www.typescriptlang.org/tsconfig/)

### Community

- [TypeScript Deep Dive](https://basarat.gitbook.io/typescript/) — Basarat Ali Syed (older, but the fundamentals hold)

### Tools

- [tsc CLI options](https://www.typescriptlang.org/docs/handbook/compiler-options.html)
- [typescript-eslint](https://typescript-eslint.io/)
- [Zod](https://zod.dev/) — runtime validation + inferred types
- [tsdown](https://tsdown.dev/) — library bundling with declarations (successor to tsup)
- [tsc-alias](https://github.com/justkey007/tsc-alias) — rewrite path aliases on emit
- [@typescript/analyze-trace](https://github.com/microsoft/typescript-analyze-trace) — find the slow spots in a `--generateTrace` output

### Deep dives

- [Total TypeScript's Type Challenges](https://www.totaltypescript.com/tutorials/type-challenges) — excellent practice
- [type-challenges (repo)](https://github.com/type-challenges/type-challenges)
- [Effective TypeScript](https://www.oreilly.com/library/view/effective-typescript/9781492053746/) — book

### Reference

- [Can I Use](https://caniuse.com/) — browser support
- [MDN JavaScript Reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference)

---

## Appendix A: A typed project skeleton

```
my-project/
├── src/
│   ├── index.ts
│   ├── types.ts
│   ├── api/
│   │   ├── client.ts
│   │   └── schemas.ts
│   └── components/
├── types/
│   ├── globals.d.ts
│   └── assets.d.ts
├── tsconfig.json
├── tsconfig.build.json
├── eslint.config.js
└── package.json
```

```jsonc
// tsconfig.json
{
  "compilerOptions": {
    "target": "ES2022",
    "lib": ["ES2022", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noImplicitOverride": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "esModuleInterop": true,
    "forceConsistentCasingInFileNames": true,
    "isolatedModules": true,
    "verbatimModuleSyntax": true,
    "skipLibCheck": true,
    "noEmit": true,
    "paths": { "@/*": ["./src/*"] }
  },
  "include": ["src", "types"]
}
```

```ts
// types/globals.d.ts
declare module '*.svg' {
  const src: string;
  export default src;
}

declare module '*.css' {
  const content: string;
  export default content;
}

interface ImportMetaEnv {
  readonly VITE_API_URL: string;
}

interface ImportMeta {
  readonly env: ImportMetaEnv;
}
```

## Appendix B: A typed API client

Two files — `schemas.ts` defines the shapes, `client.ts` validates against them at runtime.

```ts
// ── schemas.ts ──────────────────────────────────────────────
import { z } from 'zod';

export const UserSchema = z.object({
  id: z.string(),
  name: z.string(),
  email: z.email(),                 // Zod 4 (Zod 3: z.string().email())
  createdAt: z.iso.datetime(),      // Zod 4 (Zod 3: z.string().datetime())
});

export type User = z.infer<typeof UserSchema>;
```

```ts
// ── client.ts ───────────────────────────────────────────────
import { z } from 'zod';

export class ApiError extends Error {
  // explicit fields rather than parameter properties, so the file also works
  // with `erasableSyntaxOnly` / Node's built-in type stripping
  readonly status: number;
  readonly body: unknown;

  constructor(status: number, body: unknown, message = `HTTP ${status}`) {
    super(message);
    this.name = 'ApiError';
    this.status = status;
    this.body = body;
  }
}

export async function request<T>(
  path: string,
  schema: z.ZodType<T>,
  init?: RequestInit,
): Promise<T> {
  const response = await fetch(path, {
    ...init,
    headers: { 'Content-Type': 'application/json', ...init?.headers },
  });

  if (!response.ok) {
    throw new ApiError(response.status, await response.json().catch(() => null));
  }

  const data: unknown = await response.json();
  const result = schema.safeParse(data);

  if (!result.success) {
    throw new ApiError(response.status, data, 'Response did not match the schema');
  }

  return result.data;
}
```

## Appendix C: Type-level cheat sheet

```ts
// Extract
type ElementOf<T> = T extends (infer E)[] ? E : never;
type Awaited2<T> = T extends Promise<infer U> ? U : T;
type FnReturn<T> = T extends (...args: any[]) => infer R ? R : never;
type FirstArg<T> = T extends (first: infer F, ...rest: any[]) => any ? F : never;
type PropsOf<T> = T extends { props: infer P } ? P : never;

// Restrict
type Strings<T> = T extends string ? T : never;
type NonEmpty<T extends string> = T extends '' ? never : T;
type DeepReadonly<T> = T extends object ? { readonly [K in keyof T]: DeepReadonly<T[K]> } : T;

// Rename
type Getters<T> = { [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K] };
type Setters<T> = { [K in keyof T as `set${Capitalize<string & K>}`]: (value: T[K]) => void };

// Filter
type StringKeys<T> = { [K in keyof T]: T[K] extends string ? K : never }[keyof T];
type PickByType<T, V> = { [K in keyof T as T[K] extends V ? K : never]: T[K] };
```

---

*End of the TypeScript guide. Next: `guides/React.md`.*
