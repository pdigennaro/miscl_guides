# The Complete React Guide

> From "what is a component" to Server Components, Actions, and the rendering model — updated for React 19.3 and Vite 8.

---

## Table of Contents

**Part I — Foundations**

1. [What React Is (and Is Not)](#1-what-react-is-and-is-not)
2. [Setting Up a Project](#2-setting-up-a-project)
3. [The Component Model](#3-the-component-model)
4. [JSX: Syntax and Rules](#4-jsx-syntax-and-rules)
5. [Props](#5-props)
6. [How React Updates the DOM](#6-how-react-updates-the-dom)
7. [State with `useState`](#7-state-with-usestate)
8. [Event Handling](#8-event-handling)
9. [Conditional Rendering](#9-conditional-rendering)
10. [Lists and Keys](#10-lists-and-keys)
11. [Forms and Controlled Inputs](#11-forms-and-controlled-inputs)
12. [Where to Put State](#12-where-to-put-state)

**Part II — Effects and Refs**

13. [`useEffect`: The Mental Model](#13-useeffect-the-mental-model)
14. [Effect Dependencies and Cleanup](#14-effect-dependencies-and-cleanup)
15. [Effects You Probably Do Not Need](#15-effects-you-probably-do-not-need)
16. [Refs and the DOM](#16-refs-and-the-dom)
17. [`forwardRef` and `useImperativeHandle`](#17-forwardref-and-useimperativehandle)
18. [`useReducer`](#18-usereducer)
19. [`useMemo` and `useCallback`](#19-usememo-and-usecallback)
20. [Custom Hooks](#20-custom-hooks)

**Part III — Composition and Shared State**

21. [Composition and `children`](#21-composition-and-children)
22. [Context](#22-context)
23. [Context Performance and Splitting](#23-context-performance-and-splitting)
24. [Reducer + Context: A Small Store](#24-reducer--context-a-small-store)
25. [Error Boundaries](#25-error-boundaries)
26. [Suspense and Lazy Loading](#26-suspense-and-lazy-loading)

**Part IV — Advanced Patterns**

27. [`memo` and Re-render Control](#27-memo-and-re-render-control)
28. [State Management Libraries](#28-state-management-libraries)
29. [Portals](#29-portals)
30. [StrictMode](#30-strictmode)
31. [React 19: Actions and Concurrent Features](#31-react-19-actions-and-concurrent-features)
32. [Server Components and the RSC Model](#32-server-components-and-the-rsc-model)
33. [Frameworks and Rendering Strategies](#33-frameworks-and-rendering-strategies)
34. [React with TypeScript](#34-react-with-typescript)
35. [Accessibility](#35-accessibility)
36. [Testing](#36-testing)
37. [Performance Profiling](#37-performance-profiling)
38. [Common Mistakes](#38-common-mistakes)
39. [Anti-Patterns](#39-anti-patterns)
40. [The Cheat Sheet](#40-the-cheat-sheet)
41. [Further Reading](#41-further-reading)

**Appendices**

- [Appendix A: Project Structure](#appendix-a-project-structure)
- [Appendix B: A Typed Data Layer](#appendix-b-a-typed-data-layer)
- [Appendix C: Testing Patterns Cookbook](#appendix-c-testing-patterns-cookbook)

---

## 1. What React Is (and Is Not)

React is a **library for building user interfaces out of components**. It is not a
framework, not a router, not a data-fetching tool, and not a styling system. It
renders a tree of components and keeps the DOM in sync with your data.

### 1.1 The one-sentence version

> React takes a description of what the UI should look like for a given state,
> and figures out the minimum set of DOM operations needed to make the browser
> match it.

### 1.2 The three ideas that explain everything

Everything in React falls out of three ideas:

1. **Components** are plain functions that return a description of UI.
2. **State** is the data that changes over time.
3. **The render** is a pure function of (state, props) → UI description.

```jsx
function Counter() {
  const [count, setCount] = useState(0);   // state

  return (
    <button onClick={() => setCount(count + 1)}>
      Clicked {count} times
    </button>
  );                                        // render
}
```

When `count` changes, React re-runs `Counter`, gets a new description, and
updates only the text node that changed. It does **not** re-create the button.

### 1.3 What React is NOT

| Common belief | Reality |
|---|---|
| "React is a virtual DOM" | React uses a virtual tree as an implementation detail, but the real abstraction is *declarative rendering*. React can render to native views, to a terminal, to JSON, to a canvas. |
| "React re-renders the whole page" | React re-runs component functions, but it diffs the result and only touches changed DOM nodes. |
| "React is only for single-page apps" | React renders on the server too (RSC, SSR, static generation). |
| "You need Redux/Router/etc. to build an app" | You need *something*, but many of those concerns can be ~30 lines of your own code. See §24. |
| "Class components are the modern way" | Function components have been the default since React 16.8. Classes still work but are rare in new code. |

### 1.4 A complete, runnable React app

The smallest real React app — this is the entire `main.jsx`:

```jsx
import { createRoot } from 'react-dom/client';

function App() {
  return <h1>Hello, world</h1>;
}

const container = document.getElementById('root');
if (!container) throw new Error('Missing #root element');

createRoot(container).render(<App />);
```

`createRoot` takes a DOM container and takes over rendering inside it. Everything
else in this guide happens inside `App` and its descendants.

> **`ReactDOM.render` no longer exists.** It was removed in React 19. Use
> `createRoot` from `react-dom/client`. For server-rendered HTML use
> `hydrateRoot` from the same module.

### 1.5 The render cycle

```
        setState / setProps
                 │
                 ▼
      ┌──────────────────────┐
      │  React re-renders    │   re-run component functions
      │  the affected tree   │   (pure, no side effects)
      └──────────┬───────────┘
                 │
                 ▼
      ┌──────────────────────┐
      │  React diffs the     │   compare new tree vs. old tree
      │  new tree vs. old    │
      └──────────┬───────────┘
                 │
                 ▼
      ┌──────────────────────┐
      │  React commits the   │   apply the minimal DOM mutations
      │  minimal DOM changes │   (then run layout & paint)
      └──────────────────────┘
```

Two phases matter for your debugging:

- **Render phase** — React calls your components. It must be **pure**. No network
  calls, no `document.write`, no mutating props.
- **Commit phase** — React mutates the DOM, then runs layout effects and
  passive effects (`useEffect`). Side effects live here.

> **Strict Mode renders twice in development.** Inside `<StrictMode>`, React
> intentionally double-invokes component functions (and re-runs effects once)
> in development builds to surface impure renders. Your component must be pure
> enough that running it twice produces the same result. See §30.

---

## 2. Setting Up a Project

### 2.1 Create a new app

```bash
npm create vite@latest my-app -- --template react-ts
cd my-app
npm install
npm run dev
```

Vite gives you a dev server with hot module replacement, a production build via
Rolldown (the Rust bundler that replaced Rollup and esbuild in Vite 8), and TypeScript
support out of the box.

Other common starters:

| Tool | Command | Notes |
|---|---|---|
| Vite | `npm create vite@latest` | Fast, minimal, the default choice for SPAs |
| Next.js | `npx create-next-app@latest` | Full framework with RSC, routing, SSR |
| Remix / React Router | `npx create-react-router@latest` | Data APIs, SSR |
| Astro | `npm create astro@latest` | Ships zero JS by default, islands of React |

> **Create React App is deprecated.** It is no longer actively maintained. New
> projects should use Vite or a framework.

### 2.2 The project skeleton

```
my-app/
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts
└── src/
    ├── main.tsx          ← createRoot(...).render(<App />)
    ├── App.tsx
    ├── components/
    ├── hooks/
    ├── lib/
    └── styles/
```

### 2.3 `main.tsx`

```tsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import App from './App';

const rootElement = document.getElementById('root');
if (!rootElement) throw new Error('Missing #root element');

createRoot(rootElement).render(
  <StrictMode>
    <App />
  </StrictMode>,
);
```

### 2.4 TypeScript configuration

Use `jsx: react-jsx` (the automatic runtime, so you never import `React` just
for JSX). `preserve` is for toolchains that transform JSX themselves, and
`react-jsxdev` is a development-only variant that bundlers select for you:

```jsonc
// tsconfig.json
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
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true,
    "isolatedModules": true,
    "verbatimModuleSyntax": true,
    "skipLibCheck": true,
    "noEmit": true
  },
  "include": ["src"]
}
```

> **`jsx: "react-jsx"`** tells TypeScript to use the automatic JSX runtime, so
> you do not need `import React from 'react'` in every file. If you set
> `"jsx": "preserve"`, the compiler leaves JSX alone and your bundler must
> handle it — that is fine for Vite, but then `tsc` will not type-check JSX
> correctly.

### 2.5 The ESLint plugin that matters

```bash
npm i -D eslint-plugin-react-hooks
```

The React Hooks lint rules catch the single most common React bug: stale
closures from missing dependencies. They are worth keeping on, even when they
annoy you — each warning is usually a real bug.

> With React 19.2+, `eslint-plugin-react-hooks` v6 ships a flat config and
> understands `useEffectEvent`. Upgrade to v6 before enabling
> `useEffectEvent` so the linter does not demand it as a dependency.

### 2.6 React Compiler

React Compiler (v1.0, released October 2025) is a build-time Babel plugin that
automatically memoizes values and components. If you enable it, most manual
`useMemo`, `useCallback`, and `React.memo` calls become unnecessary.

```bash
npm i -D babel-plugin-react-compiler@latest
```

```bash
npm i -D @rolldown/plugin-babel
```

```js
// vite.config.ts — Vite 8 with @vitejs/plugin-react 6
import { defineConfig } from 'vite';
import react, { reactCompilerPreset } from '@vitejs/plugin-react';
import babel from '@rolldown/plugin-babel';

export default defineConfig({
  plugins: [
    react(),
    babel({ presets: [reactCompilerPreset()] }),
  ],
});
```

`@vitejs/plugin-react` 6 no longer bundles Babel, which is why the compiler is
wired in through a separate Babel plugin. On Vite 7 and earlier (plugin-react
5 and below) the older form still applies:

```js
react({ babel: { plugins: ['babel-plugin-react-compiler'] } })
```

> Enable the compiler **after** your app works and your lint rule set is clean.
> It changes when components re-render, so it is much easier to debug a pure
> codebase first. If you rely on manual memoization, see §19 and §27 for what
> becomes redundant.

---

## 3. The Component Model

### 3.1 A component is a function

```jsx
function Welcome(props) {
  return <h1>Hello, {props.name}!</h1>;
}
```

Components must:

- Start with an **uppercase** letter (lowercase names are treated as HTML tags).
- **Return a React node** — an element, a string, a number, `null`, an array, or
  a fragment.
- Take **no arguments except `props`** (and, historically, `context` as a second
  argument — no longer needed).

### 3.2 Components are called, not constructed

React *calls* your function to get a description of the UI. This has concrete
consequences:

```jsx
let renderCount = 0;

function Broken() {
  renderCount++;                    // ⚠️ side effect during render
  document.title = 'Hello';         // ⚠️ so is this
  return <p>hello</p>;
}
```

React may call your component more often than you expect — twice in
development under `<StrictMode>`, again whenever a render is interrupted and
restarted. It does **not** warn about impure renders; it relies on the double
call to make the bug visible (here, `renderCount` goes up by two). The fix is
to keep rendering pure and move side effects into an event handler or, when
you are synchronising with something external, into `useEffect`.

### 3.3 Composition beats configuration

Rather than building one mega-component with 40 boolean props, compose small ones.

```jsx
// ❌ Configuration by props
function Page({ showHeader, showFooter, showSidebar, headerTitle, footerText }) {
  return (
    <div>
      {showHeader && <header>{headerTitle}</header>}
      <div>{showSidebar && <aside>...</aside>}</div>
      {showFooter && <footer>{footerText}</footer>}
    </div>
  );
}
```

```jsx
// ✅ Composition with children
function Page({ header, sidebar, footer, children }) {
  return (
    <div className="page">
      {header}
      <div className="page__body">
        {sidebar}
        <main>{children}</main>
      </div>
      {footer}
    </div>
  );
}

// Usage
<Page
  header={<Header title="Dashboard" />}
  sidebar={<Sidebar />}
  footer={<Footer />}
>
  <Dashboard />
</Page>
```

The composed version is easier to test, easier to reuse, and needs no boolean
flags.

### 3.4 Pure components

A pure component is a function of its props that returns the same JSX for the
same props, with no side effects.

```jsx
// ✅ Pure
function ItemList({ items }) {
  return (
    <ul>
      {items.map((item) => (
        <li key={item.id}>{item.label}</li>
      ))}
    </ul>
  );
}
```

```jsx
// ❌ Impure: mutates the props it was given
function ItemList({ items }) {
  items.sort();               // mutates the caller's array
  items.push({ id: 'x' });    // and adds to it
  return <ul>{items.map((i) => <li key={i.id}>{i.label}</li>)}</ul>;
}
```

Copy before you sort:

```jsx
const sorted = [...items].sort((a, b) => a.label.localeCompare(b.label));
```

### 3.5 Returning arrays and fragments

A component can return an array — but React wants a `key` on each item:

```jsx
function Sidebar() {
  return (
    <>
      <NavLink to="/home">Home</NavLink>
      <NavLink to="/settings">Settings</NavLink>
    </>
  );
}
```

Use `<>...</>` (the shorthand for `<Fragment>`) when you need to group children
without adding a DOM node.

### 3.6 Component types

React ships no component base class you need. But knowing the three kinds helps:

```tsx
// 1. Function component — the default
function Button({ label }: { label: string }) {
  return <button>{label}</button>;
}

// 2. Class component — legacy, still supported
import { Component } from 'react';

class LegacyButton extends Component<{ label: string }> {
  render() {
    return <button>{this.props.label}</button>;
  }
}

// 3. Memo/exotic component — React.memo wraps a function component
const MemoButton = memo(function Button({ label }: { label: string }) {
  return <button>{label}</button>;
});
```

### 3.7 `children` as a prop

`children` is just a prop. The JSX you nest becomes the value of `children`:

```jsx
<Layout>
  <p>Hello</p>
</Layout>
```

```jsx
function Layout({ children }) {
  return <div className="layout">{children}</div>;
}
```

You can also pass it explicitly, or pass multiple children as an array:

```jsx
<Layout children={<p>Hello</p>} />
```

```jsx
<Layout>
  <Header />
  <Footer />
</Layout>
```

---

## 4. JSX: Syntax and Rules

JSX is a syntax extension that lets you describe DOM structure in JavaScript.

### 4.1 It compiles to `createElement`

```jsx
<button className="primary" onClick={handleClick}>Save</button>
```

becomes roughly:

```jsx
jsx('button', {
  className: 'primary',
  onClick: handleClick,
  children: 'Save',
});
```

With the modern runtime (`jsx: "react-jsx"`) you never import `jsx` yourself —
the compiler injects `import { jsx } from 'react/jsx-runtime'`.

### 4.2 The rules

1. **Return a single root element.** Use a fragment to return siblings.
2. **Close every tag.** `<br />` — self-closing is required for void elements.
3. **`className`, not `class`.** `class` is a reserved word in JavaScript.
4. **`htmlFor`, not `for`.** Same reason.
5. **`style` takes an object**, not a string.
6. **Curly braces escape to JavaScript.** `{/* comment */}` is a JSX comment.
7. **Tags are case-sensitive.** `<User />` is a component; `<user />` is an HTML tag.

### 4.3 Expressions

```jsx
const user = { name: 'Ada', age: 36 };

<div>
  <h1>{user.name}</h1>
  <p>Age: {user.age}</p>
  <p>{user.age > 18 ? 'Adult' : 'Minor'}</p>
  <p>{`Hello, ${user.name}`}</p>
</div>
```

### 4.4 `style` is an object

```jsx
<div style={{ color: 'red', fontSize: 16, marginTop: '1rem' }} />
```

Camel-case the CSS property names. Numbers get `px` appended automatically (except
unitless properties like `opacity`, `zIndex`, `flex`, `lineHeight`).

### 4.5 Spread attributes

```jsx
const props = { id: 'name', disabled: true };

<input {...props} />
```

Order matters — later props win:

```jsx
// ✅ the later prop wins
const ok = <input {...props} disabled={false} />;

// ❌ the spread wins
const notOk = <input disabled={false} {...props} />;
```

### 4.6 Conditional rendering

```jsx
{isVisible && <Modal />}
{count > 0 && <Badge count={count} />}
{user && <Profile user={user} />}
```

Be careful with `0`:

```jsx
// ❌ renders "0" when messages.length is 0
{messages.length && <MessageList messages={messages} />}

// ✅
{messages.length > 0 && <MessageList messages={messages} />}
```

### 4.7 `key` — the most important JSX prop

```jsx
{items.map((item) => (
  <li key={item.id}>{item.label}</li>
))}
```

`key` tells React which item in the old list corresponds to which item in the new
list. Without stable keys, React reuses the wrong DOM nodes and component state
gets attached to the wrong rows. See §10.

### 4.8 Rendering `children` vs. explicit props

```jsx
// children
<Modal title="Delete?" />
```

```jsx
// explicit props
<Modal header={<h2>Delete?</h2>} footer={<Button>OK</Button>} />
```

Both work. The `children` form is terser; the explicit form is clearer when
there are several slots.

### 4.9 JSX does not add an extra DOM element

```jsx
<>
  <Header />
  <Main />
</>
```

Renders exactly `<Header />` and `<Main />` as siblings — no wrapper `<div>`,
no `<span>`, nothing.

### 4.10 Common JSX mistakes

| Mistake | Fix |
|---|---|
| `class="btn"` | `className="btn"` |
| `for="email"` | `htmlFor="email"` |
| `style="color: red"` | `style={{ color: 'red' }}` |
| `<!-- comment -->` | `{/* comment */}` |
| `<br>` | `<br />` |
| Expecting a space between elements on separate lines | Add `{' '}` — JSX drops whitespace that contains a newline |
| `<User />` where `User` is lowercase in scope | Rename the variable to start uppercase |

Whitespace handling is worth remembering. Within a line, text is kept as
written. Whitespace that **contains a newline** is removed at the start and
end of each line; consecutive lines of plain text are then joined with a
single space, but nothing is inserted between an element and its neighbour:

```jsx
// → "Hello world"  (the newline between the words is removed)
const a = (
  <h1>
    Hello
    world
  </h1>
);

// → "Hello world"
const b = (
  <h1>
    Hello world
  </h1>
);

// → "Helloworld"  (no space is inserted next to an element on its own line)
const c = (
  <h1>
    <span>Hello</span>
    <span>world</span>
  </h1>
);
```

The rule to remember: **JSX strips whitespace that contains a newline**, and
keeps whitespace within a line exactly as written. Use `{' '}` whenever you
need a space that a line break would otherwise eat:

```jsx
const d = (
  <h1>
    <span>Hello</span>{' '}
    <span>world</span>
  </h1>
);   // → "Hello world"
```

---

## 5. Props

### 5.1 Props are read-only

```jsx
function Profile({ name }) {
  name = 'changed';       // ⚠️ mutating a prop
  return <p>{name}</p>;
}
```

Props are a one-way snapshot. A parent re-renders → new props flow down. A child
never changes its own props; it asks the parent to change them by calling a
callback.

### 5.2 Destructuring with defaults

```jsx
function Button({ label, variant = 'primary', disabled = false, onClick }) {
  return (
    <button className={`btn btn--${variant}`} disabled={disabled} onClick={onClick}>
      {label}
    </button>
  );
}
```

Defaults only apply when the prop is `undefined` — not when it is `null`. If you
want `null` to fall back too:

```jsx
function Button({ label = 'Click' }) {
  // label === null → stays null, not 'Click'
}
```

### 5.3 Passing JSX as children

```jsx
function Card({ title, children, footer }) {
  return (
    <article className="card">
      <header>
        <h2>{title}</h2>
      </header>
      <div className="card__body">{children}</div>
      {footer && <footer className="card__footer">{footer}</footer>}
    </article>
  );
}
```

```jsx
<Card title="Hello">
  <p>Any JSX goes here.</p>
</Card>
```

### 5.4 Props are a snapshot

This trips up nearly everyone:

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  function handleClick() {
    setCount(count + 1);
    setCount(count + 1);      // ⚠️ still 0 — both reads see the same render's count
  }

  return <button onClick={handleClick}>{count}</button>;
}
```

`count` is a `const` captured in *this* render's closure. Calling `setCount`
twice with `count + 1` schedules the same value twice. Use the updater form:

```jsx
function handleClick() {
  setCount((c) => c + 1);     // ✅ each call sees the latest queued value
  setCount((c) => c + 1);     // ✅ count increases by 2
}
```

### 5.5 Props are shallowly compared

React compares props with `Object.is` (shallow) to decide whether to re-render
a `memo`ized component. A new object literal is a new reference:

```jsx
// ❌ a new object every render → memo never helps
<Chart config={{ color: 'red', size: 10 }} />

// ✅ stable reference
const config = useMemo(() => ({ color: 'red', size: 10 }), []);
<Chart config={config} />
```

### 5.6 Spreading props onto a DOM element

```jsx
function TextInput({ label, ...inputProps }) {
  return (
    <label>
      {label}
      <input {...inputProps} />
    </label>
  );
}

<TextInput label="Name" placeholder="Ada" required />
```

The `...rest` pattern is how you build flexible wrapper components.

### 5.7 `key` is not a normal prop

`key` and `ref` are special. React consumes them and does **not** pass them to
your component.

```jsx
function Item({ name, id }) {
  // props.id is undefined — `key` never reaches you
  console.log(id);   // undefined
}
```

If you need the id inside the component, pass it under a different name:

```jsx
<Item key={item.id} itemId={item.id} name={item.name} />
```

---

## 6. How React Updates the DOM

### 6.1 The render is a snapshot

When a component renders, it reads the *current* props and state. Those values
are frozen for that render.

```jsx
function Timer() {
  const [seconds, setSeconds] = useState(0);

  useEffect(() => {
    const id = setInterval(() => setSeconds((s) => s + 1), 1000);
    return () => clearInterval(id);
  }, []);

  return <p>Second {seconds}</p>;
}
```

Each tick produces a *new* render with a *new* `seconds` value. The previous
render's `seconds` was never mutated — it was replaced.

### 6.2 Reconciliation

React builds a tree of React elements (the "virtual" part) and diffs it against
the previous tree:

- **Different type** → tear down the old subtree, mount a new one.
- **Same type** → keep the DOM node, update changed attributes, recurse into children.
- **Same type, different `key`** → treat as a different node.
- **Same type, same `key`** → reuse and update in place.

```jsx
// Same position, different type → React destroys and recreates the <div>
{isActive ? <div className="box" /> : <span className="box" />}
```

That is why changing an element's type resets its state — the DOM node (and any
component state attached to it) is thrown away.

### 6.3 Batching

React batches all state updates within one event handler into a single re-render:

```jsx
function handleClick() {
  setA(1);
  setB(2);
  setC(3);
  // React re-renders ONCE with a=1, b=2, c=3
}
```

Updates outside React events (in a `setTimeout`, a native event listener, or a
promise) are **not** batched in React 17 and earlier. React 18+ auto-batching
covers promises, timeouts, and native handlers, so this is mostly a historical
concern now — but it still matters for the *render count* in tests.

### 6.4 State updates are queued, not immediate

```jsx
const [count, setCount] = useState(0);

console.log(count);   // 0
setCount(1);
console.log(count);   // still 0 — the render has not happened yet
```

State is a snapshot of the render it belongs to.

### 6.5 The commit phase order

For a single update, React does this:

1. **Render** — call components, compute the new tree.
2. **Reconcile** — diff old and new.
3. **Commit** — mutate the DOM.
4. **Layout effects** — `useLayoutEffect` runs synchronously after DOM mutation,
   before the browser paints.
5. **Paint.**
6. **Passive effects** — `useEffect` runs after paint (usually).

```jsx
useLayoutEffect(() => {
  // DOM is updated, but the browser has not painted yet
  inputRef.current?.focus();
}, []);
```

Use `useLayoutEffect` only when you must read or adjust the DOM before the
user sees it (measuring, focusing, scrolling to an anchor). It blocks painting —
prefer `useEffect` for everything else.

### 6.6 StrictMode double-rendering

In development, React renders components **twice** and runs effects **an extra
mount → unmount → mount** cycle. This is intentional: it surfaces impure
renders and missing cleanup.

```jsx
// ❌ breaks in StrictMode — the interval is created twice on mount
useEffect(() => {
  const id = setInterval(tick, 1000);
  return () => clearInterval(id);
}, []);
```

Wait — that example is actually *correct*, because the cleanup runs between the
two mounts. The pattern that breaks is one **without** cleanup:

```jsx
// ❌ two subscriptions, only one removed
useEffect(() => {
  socket.connect();
}, []);
```

If your effect creates something that needs tearing down, return a cleanup
function. See §14.

### 6.7 React never mutates your state

```jsx
// ❌ mutating an array in state
setItems(items.push(newItem));

// ✅
setItems([...items, newItem]);
```

React compares the *reference* of the new state to the old one to decide
whether to re-render. If you mutate in place and pass the same array back,
the reference is unchanged, so React skips the update — and the UI shows stale
data. (`items.push()` is doubly wrong: it mutates **and** returns the new
length, so the snippet above would replace the array with a number.)

---

## 7. State with `useState`

### 7.1 The shape of `useState`

```jsx
import { useState } from 'react';

const [state, setState] = useState(initialState);
```

`useState` returns a pair: the current value and a setter. The value is
**constant for the lifetime of the component** — it never changes in place.

```jsx
function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

### 7.2 State is per-component-instance

```jsx
function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}

function App() {
  return (
    <>
      <Counter />   {/* has its own count = 0 */}
      <Counter />   {/* has its own count = 0 too */}
    </>
  );
}
```

Two counters, two independent states. State belongs to the *instance*, not the
component function.

### 7.3 Updating state

```jsx
// Direct value — fine when the new value does not depend on the old one
setName('Ada');

// Updater function — use when the new value depends on the old one
setCount((c) => c + 1);
setItems((prev) => [...prev, newItem]);
setUser((prev) => ({ ...prev, name: 'Ada' }));
```

### 7.4 Lazy initial state

Passing a function to `useState` defers the computation until the first render:

```jsx
// ❌ computed on every render, even though it is only used once
const [rows] = useState(computeExpensiveRows());

// ✅ computed once, on mount
const [rows] = useState(() => computeExpensiveRows());
```

The lazy form only matters for expensive initializers. You can pass the
function directly — React calls it once and uses the **return value**:

```jsx
const [rows] = useState(computeExpensiveRows);   // same as () => computeExpensiveRows()
```

The flip side: because React calls any function you pass, storing a function
*as* state needs an extra wrapper.

```jsx
// ❌ React calls `handler` and stores whatever it returns
const [callback, setCallback] = useState(handler);

// ✅ stores the function itself
const [callback, setCallback] = useState(() => handler);
setCallback(() => otherHandler);   // the same applies to the setter
```

### 7.5 Objects and arrays in state

Treat state as immutable. Replace, never mutate:

```jsx
// ❌ mutation — same reference, React may skip the re-render
form.name = 'Ada';
setForm(form);

// ✅ replacement — new reference, React re-renders
setForm({ ...form, name: 'Ada' });
```

```jsx
// ❌
items.push(newItem);     // mutates the existing array…
setItems(items);         // …same reference, so React bails out

// ✅
setItems([...items, newItem]);

// ✅ remove by index
setItems(items.filter((_, i) => i !== index));

// ✅ remove by id
setItems(items.filter((item) => item.id !== id));

// ✅ update by id
setItems(items.map((item) => (item.id === id ? { ...item, done: true } : item)));
```

### 7.6 Nested state updates

```jsx
// ❌ stale closure — 'items' is from this render
setItems(items.filter((item) => item.id !== id));

// ✅ updater form — always sees the latest items
setItems((prev) => prev.filter((item) => item.id !== id));
```

The updater form is required whenever the next value depends on the previous
one, especially inside async callbacks.

### 7.7 State is not synchronised

```jsx
setCount(count + 1);
setCount(count + 1);
setCount(count + 1);
// count increases by 1, not 3
```

```jsx
setCount((c) => c + 1);
setCount((c) => c + 1);
setCount((c) => c + 1);
// count increases by 3
```

### 7.8 Resetting state with a key

The standard way to reset a component's state is to change its `key`:

```jsx
function Form() {
  const [values, setValues] = useState({ name: '', email: '' });

  return (
    <form>
      <input
        value={values.name}
        onChange={(e) => setValues({ ...values, name: e.target.value })}
      />
    </form>
  );
}

function App() {
  const [formKey, setFormKey] = useState(0);
  return (
    <>
      <button onClick={() => setFormKey((k) => k + 1)}>Reset</button>
      <Form key={formKey} />
    </>
  );
}
```

Changing `key` unmounts the old `Form` and mounts a fresh one — so the state
resets. This is the idiomatic "reset a form" pattern.

### 7.9 What is not state

State should hold data that affects the rendered output and changes over time.
Do **not** put these in state:

```jsx
// ❌ derived state
const [fullName, setFullName] = useState(`${first} ${last}`);

// ✅ derive it during render
const fullName = `${first} ${last}`;
```

```jsx
// ❌ props mirrored into state
const [email, setEmail] = useState(props.email);

// ❌ — the prop will overwrite your state anyway
useEffect(() => setEmail(props.email), [props.email]);
```

```jsx
// ❌ a ref is not state — it does not trigger a re-render
const timerId = useRef(null);
```

See §15 for the full list of effects you probably do not need.

### 7.10 State updater functions must be pure

React may call your updater function **twice** in development to check purity,
and may call it again during a re-render. Never perform side effects inside one:

```jsx
// ❌ impure updater
setItems((prev) => {
  logToAnalytics(prev.length);   // runs twice in development
  return [...prev, newItem];
});
```

---

## 8. Event Handling

### 8.1 Handlers are props

```jsx
function Button({ onClick, children }) {
  return <button onClick={onClick}>{children}</button>;
}

<Button onClick={() => console.log('clicked')}>Click me</Button>;
```

### 8.2 Always wrap with a function

```jsx
// ❌ calls handleClick immediately, passing the event object as the argument
const wrong = <button onClick={handleClick()}>Click</button>;

// ✅
const right = <button onClick={handleClick}>Click</button>;

// ✅ when you need arguments
const withArg = <button onClick={() => handleClick(item.id)}>Delete</button>;
```

### 8.3 The event object

React passes a **SyntheticEvent** — a cross-browser wrapper around the native
event.

```jsx
function handleSubmit(event) {
  event.preventDefault();   // stop the browser's native form submission
  const form = new FormData(event.currentTarget);
  console.log(form.get('email'));
}

<form onSubmit={handleSubmit}>
  <input name="email" type="email" />
  <button type="submit">Save</button>
</form>
```

> `event.currentTarget` is the element the handler is attached to. Use it with
> `FormData` — that is how you read a whole form without one `useState` per
> field. `event.target` is the element that *actually* triggered the event,
> which may be a child.

### 8.4 Preventing default behaviour

```jsx
<a href="/docs" onClick={(e) => { e.preventDefault(); navigate('/docs'); }}>
  Docs
</a>
```

For a real SPA, use a router's `<Link>` instead of hand-rolling this.

### 8.5 Propagation

```jsx
function Outer() {
  return (
    <div onClick={() => console.log('outer')}>
      <button onClick={(e) => {
        e.stopPropagation();
        console.log('inner');
      }}>
        Click
      </button>
    </div>
  );
}
```

`e.stopPropagation()` stops the event bubbling to ancestors. React's synthetic
event has no `stopImmediatePropagation()`; if you really need to stop other
**native** listeners on the same element, call it on the underlying event:
`e.nativeEvent.stopImmediatePropagation()`.

### 8.6 Capture phase

```jsx
<div onClickCapture={() => console.log('capture')}>
  <button onClick={() => console.log('bubble')}>Click</button>
</div>
```

Capture runs top-down before bubbling runs bottom-up. Rarely needed, but it is
the only way to intercept an event before a child handles it.

### 8.7 Keyboard events

```jsx
<input
  onKeyDown={(e) => {
    if (e.key === 'Enter') {
      e.preventDefault();
      submit();
    }
  }}
/>
```

Prefer `<form>` and `onSubmit` over `onKeyDown` — it handles Enter, the on-screen
keyboard on mobile, and accessibility for free.

### 8.8 Event pooling is gone

In React 16, synthetic events were pooled and nulled out after the handler.
Since React 17 they are **not** pooled, so you can safely `await` inside a
handler and read `event.target` afterwards.

---

## 9. Conditional Rendering

### 9.1 The four tools

```jsx
function Status() {
  // 1. if/else before the return
  if (isLoading) return <Spinner />;
  if (error) return <ErrorBox error={error} />;

  // 4. switch via an IIFE (rarely worth it)
  return (
    <>
      {/* 2. ternary */}
      {isLoading ? <Spinner /> : <Content />}

      {/* 3. logical AND */}
      {isVisible && <Modal />}
    </>
  );
}
```

### 9.2 Chaining conditionals

```jsx
{isLoading ? (
  <Spinner />
) : error ? (
  <ErrorBox error={error} />
) : data ? (
  <Content data={data} />
) : (
  <EmptyState />
)}
```

Readable enough for three branches. Beyond that, extract a component or use a
lookup object.

### 9.3 Rendering `null`, `undefined`, `false`

React renders nothing for `null`, `undefined`, `true`, and `false`:

```jsx
const a = <div>{null}</div>;       // renders nothing
const b = <div>{undefined}</div>;  // renders nothing
const c = <div>{false}</div>;      // renders nothing
const d = <div>{0}</div>;          // renders "0"
const e = <div>{''}</div>;         // renders nothing
```

### 9.4 Avoid early returns that skip hooks

```jsx
// ❌ conditional hook — breaks the rules of hooks
function Item({ item }) {
  if (!item) return null;
  const [open, setOpen] = useState(false);   // ⚠️ hook after a conditional return
  return <div onClick={() => setOpen(!open)}>{item.name}</div>;
}
```

Call all hooks first, then branch:

```jsx
function Item({ item }) {
  const [open, setOpen] = useState(false);
  if (!item) return null;
  return <div onClick={() => setOpen(!open)}>{item.name}</div>;
}
```

### 9.5 `&&` and the number-zero trap

```jsx
{items.length && <List items={items} />}     // ❌ renders "0"
{items.length > 0 && <List items={items} />}  // ✅
```

### 9.6 Conditional rendering and state

When a component is unmounted, its state is **destroyed**. This surprises people:

```jsx
{isEditing ? <EditForm initial={item} /> : <Display item={item} />}
```

Switching between the two branches throws away the form's state. If you need to
keep it, render both and hide one with CSS, or lift the state up.

---

## 10. Lists and Keys

### 10.1 Rendering a list

```jsx
function TodoList({ todos }) {
  return (
    <ul>
      {todos.map((todo) => (
        <li key={todo.id}>{todo.title}</li>
      ))}
    </ul>
  );
}
```

### 10.2 Why keys matter

React's diffing algorithm compares items **by index** unless you give it a
`key`. When the list order changes, index-based matching reuses the wrong DOM
nodes and the wrong component state.

```jsx
// ❌ index as key — state sticks to the position, not the item
{items.map((item, index) => <Row key={index} item={item} />)}

// ✅ stable id
{items.map((item) => <Row key={item.id} item={item} />)}
```

A concrete failure:

```jsx
function Row({ item }) {
  const [text, setText] = useState('');
  return (
    <li>
      <input value={text} onChange={(e) => setText(e.target.value)} />
      <span>{item.label}</span>
    </li>
  );
}
```

Type into the first input, then reorder the list. With `key={index}` the text
stays in the first *position* — which is now a different item. With
`key={item.id}` the text stays with the item it belongs to.

### 10.3 Rules for keys

- **Keys must be unique among siblings.**
- **Keys must be stable** — derived from the item's identity, not its position
  or the current render.
- **Keys are scoped to the array**, not the whole component tree. Two different
  arrays can both use `key="1"`.

```jsx
// ❌ key from a random or index-like value
{items.map((item) => <Row key={Math.random()} item={item} />)}
{items.map((item) => <Row key={Date.now()} item={item} />)}
{items.map((item, index) => <Row key={index} item={item} />)}

// ✅ stable identifiers
{items.map((item) => <Row key={item.id} item={item} />)}
{items.map((item) => <Row key={item.slug} item={item} />)}
{items.map((item) => <Row key={`${groupId}-${item.id}`} item={item} />)}
```

### 10.4 Generating stable IDs

If your data has no ID, generate one **once** — when the item is created, not
during render:

```jsx
const [todos, setTodos] = useState(() => []);

function addTodo(title) {
  setTodos((prev) => [
    ...prev,
    { id: crypto.randomUUID(), title, done: false },
  ]);
}
```

Do not generate IDs inside `map` — every render would produce new keys, forcing
a full remount of every row.

### 10.5 Keys and state

Two rules follow from how React matches elements:

1. **If the key stays the same, the state stays.** The component is updated, not
   remounted.
2. **If the key changes, the state is thrown away** and the component remounts.

```jsx
// Changing the key on the *same* component resets its state
<Profile key={userId} userId={userId} />
```

### 10.6 Keys for conditionally rendered items

```jsx
// ✅ give each branch its own key so React can tell them apart
{isEditing ? (
  <EditForm key="edit" item={item} />
) : (
  <DisplayForm key="display" item={item} />
)}
```

Without the keys, switching branches can reuse the wrong instance.

### 10.7 Rendering fragments in a list

```jsx
{items.map((item) => (
  <Fragment key={item.id}>
    <dt>{item.term}</dt>
    <dd>{item.definition}</dd>
  </Fragment>
))}
```

You must use the long form `<Fragment>` here — the shorthand `<>` cannot take a
`key`.

### 10.8 Performance note

React's diffing is O(n) for a list with keys. Without keys it is still O(n) but
the *results* can be wrong. The keys matter more than the performance.

---

## 11. Forms and Controlled Inputs

### 11.1 The two approaches

**Controlled** — React owns the value:

```jsx
function Form() {
  const [email, setEmail] = useState('');

  return (
    <input
      value={email}
      onChange={(e) => setEmail(e.target.value)}
    />
  );
}
```

**Uncontrolled** — the DOM owns the value; React only reads it on submit:

```jsx
function Form() {
  function handleSubmit(e) {
    e.preventDefault();
    const data = new FormData(e.currentTarget);
    console.log(data.get('email'));
  }

  return (
    <form onSubmit={handleSubmit}>
      <input name="email" defaultValue="" />
      <button type="submit">Save</button>
    </form>
  );
}
```

### 11.2 When to use which

| Situation | Use |
|---|---|
| The field's value drives other UI | Controlled |
| A large form with many fields | Uncontrolled + `FormData` |
| You need validation on every keystroke | Controlled |
| A file input | Uncontrolled (always) |
| Integrating with a third-party form library | Uncontrolled |

### 11.3 `FormData` — the uncontrolled escape hatch

```jsx
function handleSubmit(event) {
  event.preventDefault();
  const formData = new FormData(event.currentTarget);

  const payload = {
    email: formData.get('email'),
    name: formData.get('name'),
    topics: formData.getAll('topics'),   // checkboxes with the same name
  };

  fetch('/api/profile', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(payload),
  });
}

<form onSubmit={handleSubmit}>
  <input name="name" defaultValue="Ada" />
  <input name="email" type="email" required />
  <label>
    <input type="checkbox" name="topics" value="react" /> React
  </label>
  <label>
    <input type="checkbox" name="topics" value="ts" /> TypeScript
  </label>
  <button type="submit">Save</button>
</form>
```

### 11.4 Controlled inputs with a type

```tsx
function TypedInput({
  value,
  onValueChange,
}: {
  value: string;
  onValueChange: (value: string) => void;
}) {
  return (
    <input
      value={value}
      onChange={(e) => onValueChange(e.target.value)}
    />
  );
}
```

Always name the callback `onX` and pass the value — not the event — so the
component is easy to use from a test or from a parent that does not use an
`<input>`.

### 11.5 Checkboxes and radios

```jsx
const [isSubscribed, setIsSubscribed] = useState(false);

<label>
  <input
    type="checkbox"
    checked={isSubscribed}
    onChange={(e) => setIsSubscribed(e.target.checked)}
  />
  Subscribe
</label>
```

Note `e.target.checked` for checkboxes, `e.target.value` for everything else.

```jsx
const [plan, setPlan] = useState('free');

<label>
  <input
    type="radio"
    name="plan"
    value="free"
    checked={plan === 'free'}
    onChange={(e) => setPlan(e.target.value)}
  />
  Free
</label>
```

### 11.6 Selects

```jsx
const [country, setCountry] = useState('fr');

<select value={country} onChange={(e) => setCountry(e.target.value)}>
  <option value="fr">France</option>
  <option value="jp">Japan</option>
  <option value="br">Brazil</option>
</select>
```

### 11.7 Number inputs

```jsx
<input
  type="number"
  value={quantity}
  onChange={(e) => setQuantity(e.target.valueAsNumber)}
/>
```

`e.target.value` is a **string** for number inputs. `valueAsNumber` gives you a
number (or `NaN` when the field is empty).

### 11.8 Validation

HTML validation attributes work with controlled inputs:

```jsx
<input
  type="email"
  required
  minLength={3}
  pattern="[A-Za-z0-9]+"
  value={email}
  onChange={(e) => setEmail(e.target.value)}
/>
```

For richer validation, keep an errors object in state:

```tsx
type Values = { email: string; age: number };
type Errors = Partial<Record<keyof Values, string>>;

function validate(values: Values): Errors {
  const errors: Errors = {};

  if (!values.email.includes('@')) errors.email = 'Enter a valid email';
  if (values.age < 18) errors.age = 'Must be 18 or older';

  return errors;
}
```

### 11.9 Resetting a form

```jsx
function Form() {
  const [values, setValues] = useState({ email: '', name: '' });

  function reset() {
    setValues({ email: '', name: '' });
  }

  return (
    <form onSubmit={(e) => { e.preventDefault(); save(values); }}>
      <input
        value={values.email}
        onChange={(e) => setValues({ ...values, email: e.target.value })}
      />
      <button type="button" onClick={reset}>Reset</button>
      <button type="submit">Save</button>
    </form>
  );
}
```

Note `type="button"` on the reset button — otherwise it submits the form.

### 11.10 Common form mistakes

| Mistake | Consequence |
|---|---|
| `value` without `onChange` | React logs "You provided a `value` prop to a form field without an `onChange` handler" and the field is read-only |
| `checked` without `onChange` | Same, for checkboxes and radios |
| `defaultValue` and `value` together | React warns; pick one |
| Forgetting `e.preventDefault()` in `onSubmit` | The page reloads and you lose state |
| Using `name` on a controlled input without a `<form>` | The value is not submitted anywhere |
| `<button>` inside a form with no `type` | Defaults to `type="submit"` — it submits the form |

---

## 12. Where to Put State

### 12.1 Colocate it

Keep state as close to where it is used as possible.

```jsx
function Sidebar({ open, onClose }) {
  return (
    <>
      {open && <nav>...</nav>}
      <button onClick={onClose}>Close</button>
    </>
  );
}

function SidebarToggle({ onClick }) {
  return <button onClick={onClick}>Toggle</button>;
}

// ❌ state lifted to the top for no reason
function Page() {
  const [isSidebarOpen, setIsSidebarOpen] = useState(false);
  return (
    <div>
      <Sidebar open={isSidebarOpen} onClose={() => setIsSidebarOpen(false)} />
      <SidebarToggle onClick={() => setIsSidebarOpen(!isSidebarOpen)} />
    </div>
  );
}

// ✅ colocated
function SidebarOnly() {
  const [isOpen, setIsOpen] = useState(false);
  return (
    <>
      <button onClick={() => setIsOpen(!isOpen)}>Toggle</button>
      {isOpen && <nav>...</nav>}
    </>
  );
}
```

### 12.2 Lift it when two siblings need it

The classic "state lives in the closest common ancestor" rule:

```jsx
function App() {
  const [temperature, setTemperature] = useState(20);

  return (
    <>
      <TemperatureInput value={temperature} onChange={setTemperature} />
      <TemperatureDisplay value={temperature} />
    </>
  );
}
```

If the two components are far apart in the tree, you probably want a different
mechanism — context (§22) or a store (§24, §28).

### 12.3 Do not mirror props into state

```jsx
// ❌ two sources of truth
function Profile({ user }) {
  const [name, setName] = useState(user.name);
  useEffect(() => setName(user.name), [user.name]);
  return <input value={name} onChange={(e) => setName(e.target.value)} />;
}
```

When `user.name` changes, there is a render where `name` is stale, and the
effect then corrects it. Use a `key` to reset, or just use the prop directly.

```jsx
// ✅ derive it
function Profile({ user }) {
  return <span>{user.name}</span>;
}
```

```jsx
// ✅ reset when the identity changes
function Profile({ user }) {
  const [name, setName] = useState(user.name);
  return <input key={user.id} defaultValue={user.name} onChange={(e) => setName(e.target.value)} />;
}
```

### 12.4 Don't keep props or derived data in state

```jsx
// ❌ derived state
const [filtered, setFiltered] = useState([]);
useEffect(() => {
  setFiltered(items.filter((i) => i.category === category));
}, [items, category]);

// ✅ derive during render
const filtered = items.filter((i) => i.category === category);
```

### 12.5 The decision checklist

Ask, in order:

1. Does it affect what is rendered? → **State**.
2. Can it be computed from existing props/state? → **Derive it** during render.
3. Is it the same as a prop? → **Use the prop**. Do not duplicate it.
4. Do two siblings need it? → **Lift it** to their common parent.
5. Is it deep in the tree and needed widely? → **Context** (§22) or a store.
6. Is it expensive to recompute? → **`useMemo`** (§19).

---

## 13. `useEffect`: The Mental Model

### 13.1 What an effect is for

`useEffect` synchronises your component with an **external system** — something
React does not control.

External systems include: the network, the DOM, `localStorage`, a WebSocket, a
third-party widget, a subscription, a timer, an animation frame.

```jsx
import { useEffect } from 'react';

function useDocumentTitle(title) {
  useEffect(() => {
    document.title = title;
  }, [title]);
}
```

### 13.2 The signature

```jsx
useEffect(() => {
  // setup — runs after the component is committed to the DOM

  return () => {
    // cleanup — runs before the next setup, and on unmount
  };
}, [dependency1, dependency2]);
```

### 13.3 The lifecycle

```
mount
  ├─ render
  ├─ commit (DOM updated)
  ├─ layout effects
  ├─ paint
  └─ effect setup ─────────────┐
                                │  (dependency changed?)
  update                        │
  ├─ render                     │
  ├─ commit                     │
  ├─ layout effects             │
  ├─ paint                      │
  └─ cleanup ──→ setup ─────────┘
                                │
unmount                         │
  └─ cleanup ───────────────────┘
```

### 13.4 A complete example

```jsx
function useOnlineStatus() {
  const [isOnline, setIsOnline] = useState(navigator.onLine);

  useEffect(() => {
    const handleOnline = () => setIsOnline(true);
    const handleOffline = () => setIsOnline(false);

    window.addEventListener('online', handleOnline);
    window.addEventListener('offline', handleOffline);

    return () => {
      window.removeEventListener('online', handleOnline);
      window.removeEventListener('offline', handleOffline);
    };
  }, []);

  return isOnline;
}
```

The cleanup removes the listeners, so switching between components that use this
hook does not leak handlers.

### 13.5 Empty dependency array

```jsx
useEffect(() => {
  // runs once, after the first commit
}, []);
```

With `[]`, the effect runs on mount and the cleanup runs on unmount. The
closure captures the values from the **first** render — which is why you must
not depend on changing values.

### 13.6 No dependency array

```jsx
useEffect(() => {
  // runs after every render
});
```

Usually a performance problem. If you find yourself here, ask whether the
effect should exist at all (§15).

### 13.7 Reading fresh values without re-running the effect

```jsx
function ChatRoom({ roomId }) {
  const [message, setMessage] = useState('');

  useEffect(() => {
    // ❌ `message` is captured from the first render — always ''
    socket.on('message', () => console.log(message));
  }, [roomId]);
}
```

Options, in order of preference:

1. Add the value to the dependency array (and accept re-subscribing).
2. Use the **updater form** of `setState` to read the latest value.
3. Use `useEffectEvent` (React 19.2+) for the "event handler called from an
   effect" case. See §31.4.

### 13.8 Effects run after paint

`useEffect` is deferred — React runs it after the browser has painted. That is
why it is the right default: your UI is already on screen.

`useLayoutEffect` runs before the paint. Use it only for:

- Reading layout (`getBoundingClientRect`) and adjusting it synchronously.
- Focusing an input on mount.
- Scrolling to an anchor.

```jsx
function AutoFocus() {
  const ref = useRef(null);

  useLayoutEffect(() => {
    ref.current?.focus();
  }, []);

  return <input ref={ref} />;
}
```

> On the server, `useLayoutEffect` warns. Use `useIsomorphicLayoutEffect` (a
> `typeof window !== 'undefined'` check) in libraries that render on both.

### 13.9 Effects and the render phase

```jsx
// ❌ side effect during render — runs twice in development
function Item({ id }) {
  track(id);
  return <li>{id}</li>;
}
```

The render phase must be pure. Move the side effect into an effect or an event
handler.

### 13.10 The dependency array

Every value from the component scope used inside the effect must be listed:

```jsx
function Example({ userId, onSave }) {
  useEffect(() => {
    loadUser(userId).then(onSave);
  }, [userId, onSave]);   // both are used inside
}
```

Omit a dependency only when you are certain the effect should not re-run when it
changes — and then say why in a comment. The lint rule
(`react-hooks/exhaustive-deps`) can be disabled per line:

```jsx
useEffect(() => {
  // eslint-disable-next-line react-hooks/exhaustive-deps
}, []);
```

Disabling it is a decision, not a fix. Each one is a potential stale closure.

### 13.11 Cleanup must be symmetric

```jsx
useEffect(() => {
  const connection = createConnection(roomId);
  connection.connect();
  return () => connection.disconnect();   // ✅ undoes exactly what setup did
}, [roomId]);
```

Every `addEventListener` needs a matching `removeEventListener`; every
`setInterval` needs `clearInterval`; every `subscribe` needs `unsubscribe`.

---

## 14. Effect Dependencies and Cleanup

### 14.1 Cleanup runs before the next setup

```jsx
useEffect(() => {
  console.log('setup with', roomId);
  return () => console.log('cleanup for', roomId);
}, [roomId]);
```

Changing `roomId` from `'a'` to `'b'` produces:

```
setup with a
cleanup for a
setup with b
```

And on unmount:

```
cleanup for b
```

### 14.2 The stale closure problem

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    const id = setInterval(() => {
      console.log(count);      // ⚠️ always 0
    }, 1000);
    return () => clearInterval(id);
  }, []);                       // ⚠️ count is missing
}
```

The effect only runs once, so the closure keeps the `count` from the first
render. Three fixes:

```jsx
// ✅ 1. Add the dependency
useEffect(() => {
  const id = setInterval(() => console.log(count), 1000);
  return () => clearInterval(id);
}, [count]);

// ✅ 2. Use the updater form (no subscription needed for the value itself)
useEffect(() => {
  const id = setInterval(() => setCount((c) => c + 1), 1000);
  return () => clearInterval(id);
}, []);

// ✅ 3. Use a ref for the latest value
const countRef = useRef(count);
countRef.current = count;
useEffect(() => {
  const id = setInterval(() => console.log(countRef.current), 1000);
  return () => clearInterval(id);
}, []);
```

### 14.3 Aborting a fetch

```jsx
function useUser(userId) {
  const [user, setUser] = useState(null);
  const [error, setError] = useState(null);

  useEffect(() => {
    const controller = new AbortController();

    fetch(`/api/users/${userId}`, { signal: controller.signal })
      .then((res) => res.json())
      .then(setUser)
      .catch((err) => {
        if (err.name !== 'AbortError') setError(err);
      });

    return () => controller.abort();
  }, [userId]);

  return { user, error };
}
```

Without the abort, a slow response for `userId=1` can land after the user has
navigated to `userId=2`, overwriting the newer data with stale data.

### 14.4 Debouncing

```jsx
function useDebouncedValue(value, delayMs) {
  const [debounced, setDebounced] = useState(value);

  useEffect(() => {
    const id = setTimeout(() => setDebounced(value), delayMs);
    return () => clearTimeout(id);   // cancel the pending timer
  }, [value, delayMs]);

  return debounced;
}
```

The cleanup is what makes it a debounce rather than a delay: every keystroke
cancels the previous timer.

### 14.5 Subscriptions

```jsx
useEffect(() => {
  const unsubscribe = store.subscribe((state) => setState(state));
  setState(store.getState());   // sync the initial value
  return unsubscribe;
}, []);
```

### 14.6 `AbortController` for any async work

```jsx
useEffect(() => {
  const controller = new AbortController();

  (async () => {
    try {
      const response = await fetch(url, { signal: controller.signal });
      setData(await response.json());
    } catch (err) {
      if (!controller.signal.aborted) setError(err);
    }
  })();

  return () => controller.abort();
}, [url]);
```

### 14.7 Cleanup that depends on changing values

```jsx
useEffect(() => {
  const id = setInterval(() => {
    setElapsed((e) => e + 1);
  }, 1000);
  return () => clearInterval(id);
}, []);   // ✅ no changing values used inside
```

```jsx
useEffect(() => {
  const id = setInterval(() => {
    setValue((v) => v + step);   // ✅ updater form — no dependency needed
  }, 1000);
  return () => clearInterval(id);
}, [step]);
```

### 14.8 The "depend on everything" trap

A common mistake is to add every value to the dependency array and thereby
re-create the subscription on every render:

```jsx
// ❌ re-subscribes whenever `theme` changes, even though the subscription
//    does not depend on the theme
useEffect(() => {
  const connection = createConnection(roomId);
  connection.on('connected', () => showNotification('Connected!', theme));
  connection.connect();
  return () => connection.disconnect();
}, [roomId, theme]);
```

React 19.2 added `useEffectEvent` for exactly this shape — see §31.4.

---

## 15. Effects You Probably Do Not Need

Most `useEffect` calls in real codebases are one of these four mistakes.

### 15.1 Transforming data for rendering

```jsx
// ❌ an effect for a pure computation
const [visibleItems, setVisibleItems] = useState([]);
useEffect(() => {
  setVisibleItems(items.filter((i) => i.visible));
}, [items]);

// ✅ compute it during render
const visibleItems = items.filter((i) => i.visible);
```

If the computation is genuinely expensive, wrap it in `useMemo` (§19) — but
still compute it during render.

### 15.2 Resetting state when a prop changes

```jsx
// ❌
useEffect(() => {
  setDraft(initialDraft);
}, [initialDraft]);

// ✅ use a key to reset the component
<Editor key={documentId} initialDraft={initialDraft} />;
```

### 15.3 Handling a user event

```jsx
// ❌
useEffect(() => {
  if (submitted) {
    sendAnalytics('submitted');
    setSubmitted(false);
  }
}, [submitted]);

// ✅ do it in the handler
function handleSubmit() {
  sendAnalytics('submitted');
  setSubmitted(false);
}
```

### 15.4 Notifying a parent

```jsx
// ❌
useEffect(() => {
  onChange(value);
}, [value]);

// ✅ raise it from the handler that caused it
function handleInput(e) {
  const next = e.target.value;
  setValue(next);
  onChange(next);
}
```

### 15.5 The decision rule

> If the effect only uses values from your own component and sets your own
> state, it is probably unnecessary. Compute the value during render instead.

Legitimate effects almost always **talk to something outside React**: the
network, the DOM, a timer, a subscription, an imperative library.

---

## 16. Refs and the DOM

### 16.1 What a ref is

A ref is a mutable box that persists across renders and holds a value that
does **not** trigger a re-render.

```jsx
import { useRef } from 'react';

function TextInput() {
  const inputRef = useRef(null);
  return <input ref={inputRef} />;
}
```

After mount, `inputRef.current` is the DOM node.

### 16.2 The three uses of a ref

1. **Access the DOM** — focus, measure, scroll, play a video.
2. **Store a mutable value** that should not trigger a render.
3. **Keep a value across renders** without triggering a render.

```jsx
// 1. Access the DOM
inputRef.current?.focus();
inputRef.current?.getBoundingClientRect();
videoRef.current?.play();

// 2. Mutable value
const renderCount = useRef(0);
renderCount.current += 1;

// 3. Previous value
const previousValue = useRef(value);
useEffect(() => {
  previousValue.current = value;
}, [value]);
```

### 16.3 Refs vs. state

| | `useRef` | `useState` |
|---|---|---|
| Mutable | ✅ always | ❌ replaced, never mutated |
| Triggers a re-render | ❌ | ✅ |
| Read during render | ⚠️ not reliable | ✅ |
| Write during render | ✅ (carefully) | ❌ |

If the UI must reflect the value, use state. If it must not, use a ref.

### 16.4 Reading a ref during render

Do not read `ref.current` during render — the DOM may not be up to date, and on
the first render it is `null`.

```jsx
// ❌
const width = divRef.current?.clientWidth;   // null on the first render

// ✅ measure in an effect
const [width, setWidth] = useState(0);
useEffect(() => {
  setWidth(divRef.current?.clientWidth ?? 0);
}, []);
```

### 16.5 `useRef` vs. a plain variable

```jsx
// ❌ a plain variable is reset on every render
let timerId = null;

function Component() {
  timerId = setInterval(tick, 1000);   // a new timer on every render
}

// ✅
const timerId = useRef(null);
```

A `useRef` value survives re-renders because React keeps the same ref object.

### 16.6 Callback refs

When you need the node *and* to run code when it changes:

```jsx
function Chart({ data }) {
  const [node, setNode] = useState(null);

  useEffect(() => {
    if (!node) return;
    const observer = new ResizeObserver((entries) => {
      const entry = entries[0];
      if (!entry) return;
      console.log('resized', entry.contentRect);
    });
    observer.observe(node);
    return () => observer.disconnect();
  }, [node]);

  return <div ref={setNode} />;
}
```

React calls the callback with `null` when the node is detached, and with the
node when it is attached. Returning a cleanup from the callback is supported in
React 19.

### 16.7 Ref cleanup functions (React 19)

In React 19, a callback ref may return a cleanup function:

```jsx
<div ref={(node) => {
  // setup
  return () => {
    // cleanup — runs before the ref is detached or re-created
  };
}} />
```

This removes the need for a separate effect just to tear down ref-related
setup.

### 16.8 Sharing a ref between components

React 19 lets you pass `ref` as a regular prop to function components — no
`forwardRef` needed:

```jsx
function MyInput({ placeholder, ref }) {
  return <input ref={ref} placeholder={placeholder} />;
}

function Parent() {
  const inputRef = useRef(null);
  return (
    <>
      <MyInput ref={inputRef} placeholder="Name" />
      <button onClick={() => inputRef.current?.focus()}>Focus</button>
    </>
  );
}
```

In React 18 and earlier you had to wrap the component in `forwardRef`. See §17.

---

## 17. `forwardRef` and `useImperativeHandle`

### 17.1 The problem `forwardRef` solved

Before React 19, `ref` was not a normal prop — React intercepted it and only
handed it to `forwardRef` components or DOM elements. If you wanted to expose a
DOM node from your own component, you had to opt in:

```tsx
import { forwardRef } from 'react';

type MyInputProps = { placeholder?: string };

const MyInput = forwardRef<HTMLInputElement, MyInputProps>(
  function MyInput({ placeholder }, ref) {
    return <input ref={ref} placeholder={placeholder} />;
  },
);
```

In React 19 this is unnecessary — `ref` is just a prop:

```jsx
function MyInput({ placeholder, ref }) {
  return <input ref={ref} placeholder={placeholder} />;
}
```

> `forwardRef` still works and is not deprecated — it is simply no longer
> required. Many libraries still use it, so you should understand it.

### 17.2 `useImperativeHandle`

By default, `ref` gives the parent the **DOM node** your component rendered.
`useImperativeHandle` lets you expose a different API.

```tsx
import { forwardRef, useImperativeHandle, useRef } from 'react';

type FancyInputProps = { placeholder?: string };
type FancyInputHandle = {
  focus: () => void;
  clear: () => void;
  readonly value: string;
};

const FancyInput = forwardRef<FancyInputHandle, FancyInputProps>(
  function FancyInput({ placeholder }, ref) {
    const inputRef = useRef<HTMLInputElement>(null);

    useImperativeHandle(ref, () => ({
      focus: () => {
        inputRef.current?.focus();
      },
      clear: () => {
        if (inputRef.current) inputRef.current.value = '';
      },
      get value() {
        return inputRef.current?.value ?? '';
      },
    }), []);

    return <input ref={inputRef} placeholder={placeholder} />;
  },
);
```

The parent then gets the *custom* handle:

```jsx
function Parent() {
  const inputRef = useRef(null);

  return (
    <>
      <FancyInput ref={inputRef} />
      <button onClick={() => inputRef.current?.focus()}>Focus</button>
    </>
  );
}
```

### 17.3 When to use `useImperativeHandle`

- The component is a wrapper around an imperative widget (a chart, a map, a
  date picker).
- You want to expose a narrow, intentional API rather than the whole DOM node.
- You want to hide the implementation detail.

Do **not** use it for ordinary form fields — exposing the DOM node is simpler
and more flexible.

### 17.4 The React 19 version

```tsx
type FancyInputHandle = {
  focus: () => void;
  clear: () => void;
};

function FancyInput({
  placeholder,
  ref,
}: {
  placeholder?: string;
  ref: React.Ref<FancyInputHandle>;
}) {
  const inputRef = useRef<HTMLInputElement>(null);

  useImperativeHandle(ref, () => ({
    focus: () => {
      inputRef.current?.focus();
    },
    clear: () => {
      if (inputRef.current) inputRef.current.value = '';
    },
  }), []);

  return <input ref={inputRef} placeholder={placeholder} />;
}
```

Same behaviour, no wrapper component.

> **The ref's type is the *handle* type, not the DOM element type.**
> `useImperativeHandle<T, R extends T>` requires the handle to be assignable to
> the ref's type — so `forwardRef<FancyInputHandle, Props>`, not
> `forwardRef<HTMLInputElement, Props>`. The DOM node stays private inside the
> component.

---

## 18. `useReducer`

### 18.1 The signature

```jsx
const [state, dispatch] = useReducer(reducer, initialState);
const [state2, dispatch2] = useReducer(reducer, initialArg, init);
```

- `reducer(state, action)` — a pure function returning the next state.
- `initialState` — the starting value.
- `init` — optional lazy initializer, called once.

### 18.2 A basic reducer

```jsx
import { useReducer } from 'react';

function reducer(state, action) {
  switch (action.type) {
    case 'increment':
      return { ...state, count: state.count + 1 };
    case 'decrement':
      return { ...state, count: state.count - 1 };
    case 'reset':
      return { count: 0 };
    default:
      throw new Error(`Unknown action: ${action.type}`);
  }
}

function Counter() {
  const [state, dispatch] = useReducer(reducer, { count: 0 });

  return (
    <>
      <p>{state.count}</p>
      <button onClick={() => dispatch({ type: 'increment' })}>+</button>
      <button onClick={() => dispatch({ type: 'decrement' })}>-</button>
      <button onClick={() => dispatch({ type: 'reset' })}>Reset</button>
    </>
  );
}
```

### 18.3 Actions describe *what happened*, not what to do

```jsx
// ❌ setState-like — the component decides everything
dispatch({ type: 'SET_COUNT', value: 42 });

// ✅ intent-revealing
dispatch({ type: 'cart/itemAdded', item: selectedItem });
```

Good action types read like a log of the application's behaviour.

### 18.4 Reducers must be pure

```jsx
// ❌ impure
function reducer(state, action) {
  switch (action.type) {
    case 'increment':
      state.count += 1;   // mutates the old state
      logToAnalytics();   // side effect
      return state;       // same reference — React will not re-render
    default:
      return state;
  }
}

// ✅ pure
function reducer(state, action) {
  switch (action.type) {
    case 'increment':
      return { ...state, count: state.count + 1 };
    default:
      return state;
  }
}
```

A reducer may be called twice in development. It must not mutate, fetch, or
have side effects.

### 18.5 `useReducer` vs. `useState`

| | `useState` | `useReducer` |
|---|---|---|
| Best for | One or two independent values | Several values that change together |
| Update style | `setX(1)` | `dispatch({ type: 'x' })` |
| Logic location | In the event handler | In the reducer, testable in isolation |
| Typing | Simple | Needs an action union type |

### 18.6 Typed reducers

```tsx
type Action =
  | { type: 'increment'; by: number }
  | { type: 'reset' }
  | { type: 'set'; value: number };

type State = { count: number };

function reducer(state: State, action: Action): State {
  switch (action.type) {
    case 'increment':
      return { ...state, count: state.count + action.by };
    case 'reset':
      return { count: 0 };
    case 'set':
      return { ...state, count: action.value };
    default: {
      const exhaustive: never = action;   // compile error if a case is missing
      return exhaustive;
    }
  }
}
```

The `never` check makes the compiler tell you when you add a new action type
but forget to handle it. See §34.6.

### 18.7 Lazy initialisation

```jsx
const [state, dispatch] = useReducer(reducer, initialArg, init);
```

```jsx
const [state, dispatch] = useReducer(
  reducer,
  { items: [] },
  (initial) => ({ ...initial, items: loadItems() }),
);
```

### 18.8 Reducers do not have access to props

A reducer is a pure function of `(state, action)` — it cannot read props. If it
needs them, include them in the action:

```jsx
dispatch({ type: 'rename', newName: name });
```

---

## 19. `useMemo` and `useCallback`

### 19.1 `useMemo` — cache a computed value

```jsx
const visibleItems = useMemo(
  () => items.filter((i) => i.category === category),
  [items, category],
);
```

React recomputes the function only when a dependency changes, and returns the
cached value otherwise.

### 19.2 `useCallback` — cache a function

```jsx
const handleSubmit = useCallback((values) => {
  save(values);
}, [save]);
```

`useCallback(fn, deps)` is exactly `useMemo(() => fn, deps)`.

### 19.3 When they are worth it

Memoisation only pays off when one of these is true:

- The computation is genuinely expensive (profiling, not guessing).
- The result is a dependency of a memoised child component.
- The result is a dependency of another hook's dependency array.
- The function is passed to a memoised child component.

```jsx
// ✅ meaningful: Child is memoised, so a stable callback avoids a re-render
const Row = memo(function Row({ item, onSelect }) {
  return <li onClick={() => onSelect(item.id)}>{item.label}</li>;
});

function List({ items }) {
  const [selected, setSelected] = useState(null);
  const handleSelect = useCallback((id) => setSelected(id), []);
  return items.map((item) => <Row key={item.id} item={item} onSelect={handleSelect} />);
}
```

### 19.4 When they are not

```jsx
// ❌ pointless overhead
const value = useMemo(() => a + b, [a, b]);
const handler = useCallback(() => console.log('hi'), []);
```

Wrapping every callback in `useCallback` makes the code harder to read and
slower to write, for no measurable gain.

### 19.5 The dependency rule is the same

```jsx
const total = useMemo(() => {
  let sum = 0;
  for (const item of items) sum += item.price;
  return sum;
}, [items]);
```

Everything from the component scope used inside must be in the dependency
array.

### 19.6 Memoising state, not derived data

```jsx
// ❌ useMemo around derived state is a smell
const [filtered, setFiltered] = useState([]);
const memo = useMemo(() => items.filter((i) => i.active), [items]);
useEffect(() => setFiltered(memo), [memo]);
```

Just derive it:

```jsx
const filtered = items.filter((i) => i.category === category);
```

### 19.7 `useMemo` is not a guarantee

React may discard a memoised value (React docs call this "forgetting" your
value). Never rely on `useMemo` for correctness — only for performance.

```jsx
// ❌ never put a side effect in useMemo
const id = useMemo(() => {
  createAnalyticsEvent();
  return crypto.randomUUID();
}, []);
```

### 19.8 The React Compiler changes the calculus

With the React Compiler enabled, values are memoised automatically. Manual
`useMemo`/`useCallback` become redundant in most cases — and leaving them in
adds noise. If you adopt the compiler, remove the manual memoisation it
replaces, one at a time, measuring as you go.

---

## 20. Custom Hooks

### 20.1 What a custom hook is

A custom hook is a **function whose name starts with `use`** that calls other
hooks. It lets you extract reusable stateful logic into its own function.

```jsx
import { useState } from 'react';

function useToggle(initial = false) {
  const [isOn, setIsOn] = useState(initial);
  const toggle = () => setIsOn((on) => !on);
  const turnOn = () => setIsOn(true);
  const turnOff = () => setIsOn(false);

  return { isOn, toggle, turnOn, turnOff };
}
```

```jsx
function Toolbar() {
  const { isOn, toggle } = useToggle();

  return (
    <button onClick={toggle}>
      {isOn ? 'On' : 'Off'}
    </button>
  );
}
```

### 20.2 The rules of custom hooks

- Name it starting with `use`.
- Call it at the top level of a component or another hook — never inside a
  condition, a loop, or a nested function.
- It may use React hooks, but it is not itself "React" — it is just a function.

The `use` prefix is what lets the linter (and React DevTools) recognise it as a
hook and enforce the rules of hooks.

### 20.3 Custom hooks are shared, not global

Each call to a custom hook creates **completely independent state**. Two
components calling `useToggle()` get two separate `isOn` values.

```jsx
function Panel() {
  const { isOn } = useToggle();
  return <p>{isOn ? 'on' : 'off'}</p>;
}

function App() {
  return (
    <>
      <Panel />   {/* its own state */}
      <Panel />   {/* its own state */}
    </>
  );
}
```

### 20.4 Custom hooks can return anything

```jsx
// a tuple, like useState
const [value, setValue] = useLocalStorage('theme', 'light');

// an object
const { data, error, isLoading } = useFetch('/api/users');

// a single value
const isOnline = useOnlineStatus();
```

Returning a tuple mirrors the `useState` convention. Returning an object is
clearer when there are three or more values.

### 20.5 A realistic hook

```jsx
import { useEffect, useState } from 'react';

export function useLocalStorage(key, initialValue) {
  const [storedValue, setStoredValue] = useState(() => {
    try {
      const item = window.localStorage.getItem(key);
      return item ? JSON.parse(item) : initialValue;
    } catch {
      return initialValue;
    }
  });

  useEffect(() => {
    try {
      window.localStorage.setItem(key, JSON.stringify(storedValue));
    } catch {
      // storage full or unavailable (private mode) — ignore
    }
  }, [key, storedValue]);

  return [storedValue, setStoredValue];
}
```

### 20.6 Hooks that hide a `useEffect`

A custom hook is the right home for an effect that has a clear lifecycle:

```jsx
export function useEventListener(target, event, handler, options) {
  useEffect(() => {
    const element = target ?? window;
    element.addEventListener(event, handler, options);
    return () => element.removeEventListener(event, handler, options);
  }, [target, event, handler, options]);
}
```

### 20.7 Naming and organisation

- Start with a verb: `useFetch`, `useDebounce`, `useLocalStorage`.
- Put them in `src/hooks/` or next to the component they serve.
- A hook that is used by exactly one component is usually better as a plain
  function — do not add the `use` prefix unless it actually uses hooks.

---

## 21. Composition and `children`

### 21.1 `children` is just a prop

```jsx
function Layout({ children }) {
  return <div className="layout">{children}</div>;
}
```

```jsx
<Layout>
  <p>Anything goes here.</p>
</Layout>
```

is equivalent to:

```jsx
<Layout children={<p>Anything goes here.</p>} />
```

### 21.2 Multiple slots

```jsx
function Dialog({ title, children, actions }) {
  return (
    <div role="dialog" aria-modal="true" aria-label={title}>
      <header>
        <h2>{title}</h2>
      </header>
      <div>{children}</div>
      <footer>{actions}</footer>
    </div>
  );
}

<Dialog
  title="Delete project?"
  actions={<><Button>Cancel</Button><Button variant="danger">Delete</Button></>}
>
  <p>This cannot be undone.</p>
</Dialog>
```

### 21.3 Render props

Pass a function as a prop to control what the component renders:

```jsx
function List({ items, renderItem }) {
  return <ul>{items.map((item, i) => <li key={i}>{renderItem(item, i)}</li>)}</ul>;
}

<List
  items={users}
  renderItem={(user) => (
    <>
      <strong>{user.name}</strong>
      <span>{user.role}</span>
    </>
  )}
/>
```

### 21.4 Children as a function

```jsx
function DataSource({ children }) {
  const [state, setState] = useState({ status: 'loading', data: null });

  useEffect(() => {
    load().then((data) => setState({ status: 'success', data }));
  }, []);

  return children(state);
}

<DataSource>
  {({ status, data }) => {
    if (status === 'loading') return <Spinner />;
    return <List items={data} />;
  }}
</DataSource>
```

### 21.5 Specialised components

A component that wraps another with fixed behaviour:

```jsx
function PrimaryButton(props) {
  return <Button variant="primary" {...props} />;
}

function DeleteButton({ onDelete, children }) {
  return (
    <Button variant="danger" onClick={onDelete}>
      {children ?? 'Delete'}
    </Button>
  );
}
```

### 21.6 Compound components

A parent that provides context, and children that read it:

```jsx
const TabsContext = createContext(null);

function Tabs({ defaultTab, children }) {
  const [active, setActive] = useState(defaultTab);
  return (
    <TabsContext.Provider value={{ active, setActive }}>
      <div className="tabs">{children}</div>
    </TabsContext.Provider>
  );
}

function useTabs() {
  const context = useContext(TabsContext);
  if (!context) throw new Error('useTabs must be used inside <Tabs>');
  return context;
}

function Tab({ id, children }) {
  const { active, setActive } = useTabs();
  return (
    <button
      role="tab"
      aria-selected={active === id}
      onClick={() => setActive(id)}
    >
      {children}
    </button>
  );
}

function TabPanel({ id, children }) {
  const { active } = useTabs();
  return active === id ? <div role="tabpanel">{children}</div> : null;
}
```

```jsx
<Tabs defaultTab="overview">
  <Tab id="overview">Overview</Tab>
  <Tab id="settings">Settings</Tab>
  <TabPanel id="overview">Overview content</TabPanel>
  <TabPanel id="settings">Settings content</TabPanel>
</Tabs>
```

### 21.7 Slots over configuration

Prefer explicit slots (`header`, `footer`, `actions`) over a long list of
booleans. A component with ten boolean props is really ten components.

---

## 22. Context

### 22.1 What context is for

Context passes data down the tree without threading it through every
intermediate component.

```jsx
import { createContext, useContext } from 'react';

const ThemeContext = createContext('light');

function App() {
  return (
    <ThemeContext.Provider value="dark">
      <Toolbar />
    </ThemeContext.Provider>
  );
}

function Toolbar() {
  const theme = useContext(ThemeContext);
  return <button className={`btn btn--${theme}`}>Save</button>;
}
```

`Toolbar` does not need `App` to be its parent — it just needs to be *below* the
provider.

### 22.2 Creating and reading

```jsx
// theme-context.js
import { createContext } from 'react';

export const ThemeContext = createContext('light');
```

```jsx
// Toolbar.jsx
import { useContext } from 'react';
import { ThemeContext } from './theme-context';

export function Toolbar() {
  const theme = useContext(ThemeContext);
  return <button className={`btn btn--${theme}`}>Save</button>;
}
```

### 22.3 Always provide a default value

```jsx
const ThemeContext = createContext('light');           // ✅
const ThemeContext = createContext();                  // ⚠️ undefined by default
const ThemeContext = createContext(null);              // ⚠️ null by default
```

A default of `undefined` is a useful signal: it lets consumers detect "no
provider above me".

### 22.4 Guard against a missing provider

```jsx
function useTheme() {
  const context = useContext(ThemeContext);
  if (context === undefined) {
    throw new Error('useTheme must be used within a ThemeProvider');
  }
  return context;
}
```

This turns a confusing `undefined is not an object` error into a clear message.

### 22.5 The value is a prop

The `value` prop is compared with `Object.is`. A new object every render
invalidates every consumer.

```jsx
function App() {
  const [theme, setTheme] = useState('light');

  // ❌ a new object every render → every consumer re-renders
  const badValue = { theme, setTheme };

  // ✅ memoise it
  const value = useMemo(() => ({ theme, setTheme }), [theme]);

  return (
    <>
      <ThemeContext.Provider value={badValue}>
        <Bad />
      </ThemeContext.Provider>

      <ThemeContext.Provider value={value}>
        <Good />
      </ThemeContext.Provider>
    </>
  );
}
```

### 22.6 Two providers of the same context nest

```jsx
<ThemeContext.Provider value="light">
  <div>
    <ThemeContext.Provider value="dark">
      <Toolbar />        {/* sees "dark" */}
    </ThemeContext.Provider>
    <Footer />          {/* sees "light" */}
  </div>
</ThemeContext.Provider>
```

### 22.7 Context is not state management

Context is a **delivery mechanism**, not a store. It does not:

- Track changes over time.
- Provide a `dispatch`.
- Handle derived state.

For those, combine context with `useReducer` (§24).

### 22.8 Context and re-renders

Every consumer of a context re-renders when the context value changes — even if
it does not use the part of the value it provides. Splitting contexts (§23)
limits the blast radius.

---

## 23. Context Performance and Splitting

### 23.1 The problem

```jsx
// One context with everything in it
const AppContext = createContext(null);

function AppProviders({ children }) {
  const [user, setUser] = useState(null);
  const [theme, setTheme] = useState('light');
  const [notifications, setNotifications] = useState([]);

  const value = { user, setUser, theme, setTheme, notifications, setNotifications };

  return (
    <AppContext.Provider value={value}>
      {children}
    </AppContext.Provider>
  );
}
```

When `notifications` changes, `value` is a new object, so **every** consumer of
`AppContext` re-renders — even `ThemeToggle`, which only cares about `theme`.

### 23.2 Split by update frequency

```jsx
const ThemeContext = createContext('light');
const UserContext = createContext(null);
const NotificationContext = createContext([]);
```

Now a notification update only re-renders the components that read
`NotificationContext`.

### 23.3 Split by volatility

```jsx
// changes often
const CartContext = createContext(null);

// changes rarely
const PreferencesContext = createContext({});
```

### 23.4 Provider components hide the split

```jsx
function ThemeProvider({ children }) {
  const [theme, setTheme] = useState('light');
  const value = useMemo(() => ({ theme, setTheme }), [theme]);
  return <ThemeContext.Provider value={value}>{children}</ThemeContext.Provider>;
}
```

### 23.5 `useSyncExternalStore` for external stores

When the state lives outside React (a router, a query cache, a store
library), `useSyncExternalStore` lets React subscribe correctly without
context re-render issues:

```jsx
import { useSyncExternalStore } from 'react';

// subscribe(callback) must return an unsubscribe function
const subscribe = (onStoreChange) => store.subscribe(onStoreChange);

function useStore(selector) {
  return useSyncExternalStore(
    subscribe,
    () => selector(store.getState()),   // client snapshot
    () => selector(store.getState()),   // server snapshot (needed for SSR)
  );
}

const theme = useStore((state) => state.theme);   // re-renders only when `theme` changes
```

The snapshot must be **referentially stable** while the store is unchanged:
select an existing value (`state.theme`), never build a new object or array in
the selector, or React will re-render in a loop.

```jsx
// subscribe / getSnapshot can also wrap a browser API
const subscribeOnline = (callback) => {
  window.addEventListener('online', callback);
  window.addEventListener('offline', callback);
  return () => {
    window.removeEventListener('online', callback);
    window.removeEventListener('offline', callback);
  };
};

const useOnline = () => useSyncExternalStore(subscribeOnline, () => navigator.onLine, () => true);
```

### 23.6 Context is not a substitute for state colocation

Before reaching for context, check whether the state is genuinely needed far
down the tree. Most of the time, lifting it a few levels or colocating it is
better.

---

## 24. Reducer + Context: A Small Store

This is the "no library" version of a state management library. It is about 40
lines and covers a surprising number of applications.

### 24.1 The store

```tsx
import { createContext, useContext, useReducer } from 'react';
import type { ReactNode } from 'react';

interface StoreValue<S, A> {
  state: S;
  dispatch: (action: A) => void;
}

// eslint-disable-next-line @typescript-eslint/no-explicit-any
const StoreContext = createContext<StoreValue<any, any> | null>(null);

export function StoreProvider<S, A>({
  reducer,
  initialState,
  children,
}: {
  reducer: (state: S, action: A) => S;
  initialState: S;
  children: ReactNode;
}) {
  const [state, dispatch] = useReducer(reducer, initialState);
  return (
    <StoreContext.Provider value={{ state, dispatch }}>
      {children}
    </StoreContext.Provider>
  );
}

export function useStore<S, A>() {
  const context = useContext(StoreContext);
  if (!context) throw new Error('useStore must be used inside <StoreProvider>');
  return context as unknown as StoreValue<S, A>;
}
```

### 24.2 The reducer

```jsx
const initialState = {
  cart: [],
  isOpen: false,
};

function cartReducer(state, action) {
  switch (action.type) {
    case 'cart/add':
      return { ...state, cart: [...state.cart, action.item] };

    case 'cart/remove':
      return { ...state, cart: state.cart.filter((i) => i.id !== action.id) };

    case 'cart/clear':
      return { ...state, cart: [] };

    case 'cart/toggle':
      return { ...state, isOpen: !state.isOpen };

    default:
      return state;
  }
}
```

### 24.3 Consuming it

```jsx
function CartButton() {
  const { state, dispatch } = useStore();
  const count = state.cart.length;

  return (
    <button onClick={() => dispatch({ type: 'cart/toggle' })}>
      Cart ({count})
    </button>
  );
}

function CartList() {
  const { state, dispatch } = useStore();

  return (
    <ul>
      {state.cart.map((item) => (
        <li key={item.id}>
          {item.name}
          <button onClick={() => dispatch({ type: 'cart/remove', id: item.id })}>
            Remove
          </button>
        </li>
      ))}
    </ul>
  );
}
```

### 24.4 Splitting the context

The single context above re-renders every consumer on every action. Split it:

```jsx
const StateContext = createContext(null);
const DispatchContext = createContext(null);

export function StoreProvider({ reducer, initialState, children }) {
  const [state, dispatch] = useReducer(reducer, initialState);
  return (
    <StateContext.Provider value={state}>
      <DispatchContext.Provider value={dispatch}>
        {children}
      </DispatchContext.Provider>
    </StateContext.Provider>
  );
}

export function useStoreState() {
  const state = useContext(StateContext);
  if (!state) throw new Error('Missing <StoreProvider>');
  return state;
}

export function useStoreDispatch() {
  const dispatch = useContext(DispatchContext);
  if (!dispatch) throw new Error('Missing <StoreProvider>');
  return dispatch;
}
```

Now components that only dispatch (`dispatch` is stable) never re-render when the
state changes.

### 24.5 When to reach for a library

Reach for Zustand, Redux Toolkit, Jotai or similar when you need:

- Devtools time-travel.
- Persistence middleware.
- Selectors that subscribe to a slice.
- A large amount of cross-cutting state.

Until then, the reducer + context pattern above is enough — and you understand
exactly how it works.

---

## 25. Error Boundaries

### 25.1 What an error boundary does

An error boundary catches render errors in its subtree and shows a fallback
instead of unmounting the whole app.

```tsx
import { Component } from 'react';
import type { ErrorInfo, ReactNode } from 'react';

interface ErrorBoundaryProps {
  fallback?: ReactNode | ((error: Error, reset: () => void) => ReactNode);
  children: ReactNode;
}

interface ErrorBoundaryState {
  hasError: boolean;
  error: Error | null;
}

class ErrorBoundary extends Component<ErrorBoundaryProps, ErrorBoundaryState> {
  constructor(props: ErrorBoundaryProps) {
    super(props);
    this.state = { hasError: false, error: null };
  }

  static getDerivedStateFromError(error: Error): ErrorBoundaryState {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, errorInfo: ErrorInfo) {
    console.error('Uncaught error:', error, errorInfo);
    reportToSentry(error, errorInfo);
  }

  reset = () => this.setState({ hasError: false, error: null });

  render() {
    const { hasError, error } = this.state;
    const { fallback, children } = this.props;

    if (hasError && error) {
      if (typeof fallback === 'function') return fallback(error, this.reset);
      return fallback ?? <p>Something went wrong.</p>;
    }
    return children;
  }
}
```

Error boundaries must still be class components — there is no hook
equivalent. In practice most apps use the `react-error-boundary` package,
which wraps this pattern. React 19 also lets you observe errors at the root:
`createRoot(el, { onCaughtError, onUncaughtError, onRecoverableError })`.

### 25.2 Using it

```jsx
<ErrorBoundary fallback={<p>Could not load the chart.</p>}>
  <Chart data={data} />
</ErrorBoundary>
```

```jsx
<ErrorBoundary
  fallback={(error, reset) => (
    <div>
      <p>Something went wrong: {error.message}</p>
      <button onClick={reset}>Try again</button>
    </div>
  )}
>
  <Chart data={data} />
</ErrorBoundary>
```

### 25.3 Error boundaries must be class components

There is no hook equivalent — React has no `useErrorBoundary` for *catching*.
Libraries like `react-error-boundary` wrap the class in a friendlier API.

### 25.4 What error boundaries do NOT catch

- Errors in event handlers.
- Errors in asynchronous code (`setTimeout`, a promise).
- Errors during server rendering.
- Errors thrown in the boundary's own render.

Handle those yourself:

```jsx
function handleClick() {
  try {
    doSomething();
  } catch (error) {
    setError(error);
  }
}
```

```jsx
useEffect(() => {
  fetchData().catch(setError);
}, []);
```

### 25.5 Where to put them

- Around each major route or panel.
- Around widgets that render third-party content.
- Around the whole app as a last resort.

Do not wrap every component — a boundary per leaf hides real bugs.

### 25.6 `react-error-boundary`

```jsx
import { ErrorBoundary } from 'react-error-boundary';

<ErrorBoundary
  fallbackRender={({ error, resetErrorBoundary }) => (
    <div>
      <p>{error.message}</p>
      <button onClick={resetErrorBoundary}>Retry</button>
    </div>
  )}
>
  <Chart data={data} />
</ErrorBoundary>
```

---

## 26. Suspense and Lazy Loading

### 26.1 `React.lazy`

Split a big component into its own chunk and load it on demand.

```jsx
import { lazy, Suspense } from 'react';

const SettingsPage = lazy(() => import('./SettingsPage'));

function App() {
  return (
    <Suspense fallback={<PageSkeleton />}>
      <SettingsPage />
    </Suspense>
  );
}
```

`lazy` takes a function returning a **promise of a module with a default
export**.

### 26.2 The fallback

The fallback shows while the chunk is loading. Keep it close in size to the real
content so the layout does not jump.

```jsx
<Suspense fallback={<div style={{ height: 400 }} aria-busy="true" />}>
  <SettingsPage />
</Suspense>
```

### 26.3 Named exports need a wrapper

`lazy` requires a **default** export:

```jsx
// ❌ no default export
export function SettingsPage() {
  return <h1>Settings</h1>;
}

// ✅
export default function SettingsPage() {
  return <h1>Settings</h1>;
}
```

```jsx
// or wrap it
const SettingsPage = lazy(() =>
  import('./SettingsPage').then((m) => ({ default: m.SettingsPage })),
);
```

### 26.4 Prefetching on hover

```jsx
function SettingsLink() {
  const preload = () => {
    const load = () => import('./SettingsPage');
    load();
  };

  return (
    <a href="/settings" onMouseEnter={preload}>
      Settings
    </a>
  );
}
```

Frameworks like Next.js and React Router provide prefetching built in.

### 26.5 Suspense for data, not just code

Since React 19, `use` reads a promise and suspends until it resolves:

```tsx
import { Suspense, use } from 'react';

interface User {
  id: string;
  name: string;
}

declare function fetchUser(id: string): Promise<User>;

// The promise is a PROP — it is created outside this component
function UserName({ userPromise }: { userPromise: Promise<User> }) {
  const user = use(userPromise);   // suspends while loading
  return <h2>{user.name}</h2>;
}
```

```tsx
// A Server Component (or a framework loader, or a cache) creates the promise
// once and passes it down; the client streams the result in.
export default function Page({ id }: { id: string }) {
  const userPromise = fetchUser(id);   // not awaited

  return (
    <Suspense fallback={<UserSkeleton />}>
      <UserName userPromise={userPromise} />
    </Suspense>
  );
}
```

> The promise must be **stable** across renders. Never write
> `use(fetchUser(id))` in a Client Component: each render would create a new
> promise and suspend again, forever. Create it in a Server Component, a route
> loader, or a cache (TanStack Query, SWR, or your framework's `cache`) — not
> inline during a client render.

### 26.6 `use` and context

`use` can also read a context, and it may be called conditionally:

```jsx
function useOptionalTheme() {
  const theme = use(ThemeContext);   // may be undefined if the default is undefined
  return theme ?? 'light';
}
```

### 26.7 Transitions

`startTransition` marks an update as non-urgent, so React keeps the current UI
on screen while the new one prepares.

```jsx
import { startTransition, useState } from 'react';

function Search() {
  const [query, setQuery] = useState('');
  const [results, setResults] = useState([]);

  function handleChange(e) {
    const next = e.target.value;
    setQuery(next);                                    // urgent — updates the input now
    startTransition(() => {
      setResults(runSearch(next));                    // non-urgent — can be interrupted
    });
  }

  return <input value={query} onChange={handleChange} />;
}
```

### 26.8 `useDeferredValue`

The simpler version, for deferring a *value* rather than an update:

```jsx
import { useDeferredValue } from 'react';

function Search({ query }) {
  const deferredQuery = useDeferredValue(query);
  const results = useMemo(() => search(deferredQuery), [deferredQuery]);

  return (
    <>
      <input value={query} readOnly />
      <Results results={results} />
    </>
  );
}
```

The input stays responsive while the (slower) list catches up.

### 26.9 Suspense boundaries and the server

On the server, a Suspense boundary renders its fallback into the HTML and
streams the real content in later. This is how frameworks deliver fast
first paint.

### 26.10 `Suspense` needs a sibling

```jsx
// ❌ a Suspense boundary with no sibling to suspend
<Suspense fallback={<Spinner />}>{children}</Suspense>
```

`<Suspense>` needs at least one child that can suspend. If nothing suspends,
the fallback never appears — which is correct, but be aware of it when
debugging "my fallback never shows".

---

## 27. `memo` and Re-render Control

### 27.1 What `memo` does

`memo` skips re-rendering a component when its props have not changed (compared
shallowly with `Object.is`).

```tsx
import { memo } from 'react';

interface RowProps {
  item: { id: string; label: string };
  onSelect: (id: string) => void;
}

const Row = memo(function Row({ item, onSelect }: RowProps) {
  console.log('Row rendered:', item.id);
  return <li onClick={() => onSelect(item.id)}>{item.label}</li>;
});
```

### 27.2 The comparison is shallow

```jsx
// ❌ a new object every render → the memo never helps
<Row item={{ id: 1, label: 'One' }} onSelect={handleSelect} />
```

```jsx
// ✅ stable references
const item = useMemo(() => ({ id: 1, label: 'One' }), []);
const handleSelect = useCallback((id) => setSelected(id), []);
<Row item={item} onSelect={handleSelect} />
```

### 27.3 `memo` and children

`React.memo` compares props **shallowly**, and `children` is a prop. A new
JSX element for `children` on every render defeats the memo:

```jsx
// ❌ children is a new object every render
const bad = (
  <Panel>
    <Content data={data} />
  </Panel>
);

// ✅ pass the data, let Panel render the children
const good = <Panel data={data} />;
```

This is why the "pass children instead of config" advice has a performance
caveat: composition moves the re-render boundary.

### 27.4 `memo` and context

`memo` does **not** prevent a re-render caused by a context change. A component
that reads context always re-renders when that context's value changes, even if
it is memoised.

```jsx
const Row = memo(function Row({ item }) {
  const theme = useContext(ThemeContext);   // ← still re-renders on theme change
  return <li className={theme}>{item.label}</li>;
});
```

### 27.5 `memo` and state

A memoised component re-renders when **its own state** changes. `memo` only
blocks re-renders caused by a parent.

### 27.6 When to use it

- The component is genuinely expensive to render (profiled).
- It renders often with the same props.
- It is a large list item in a long list.

### 27.7 When not to

```jsx
// ❌ premature optimisation
const SimpleLabel = memo(function SimpleLabel({ text }) {
  return <span>{text}</span>;
});
```

Memoisation has a cost: extra memory for the previous props, and an extra
comparison on every render. For a trivial component the comparison is more
expensive than the render.

### 27.8 Measuring first

React DevTools' Profiler tab records why each component re-rendered:

- **Props changed** — the props are genuinely different.
- **Hook changed** — state or a context value changed.
- **The parent component rendered** — the parent re-rendered, and the props are
  not equal.

Only the third case is something `memo` can fix.

---

## 28. State Management Libraries

### 28.1 When you need one

| Signal | Tool |
|---|---|
| State in a few components | `useState` + lifting |
| State shared across a subtree | Context (§22) |
| Complex transitions | `useReducer` (§18) |
| A small global store | Reducer + context (§24) |
| Devtools, persistence, middleware | Zustand / Redux Toolkit / Jotai |
| Server state (caching, retries, dedupe) | TanStack Query / SWR |

### 28.2 The server-state distinction

**Client state** is state your app owns: whether a modal is open, the current
filter, a draft message.

**Server state** is a mirror of something on the server: a list of users, the
current user, a paginated feed. It has different concerns — caching, staleness,
retries, deduplication, garbage collection, refetch on focus.

Most "state management" problems in modern apps are actually server-state
problems. A library like TanStack Query solves them better than a generic
store.

```jsx
import { useQuery } from '@tanstack/react-query';

function UserList() {
  const { data, isPending, error } = useQuery({
    queryKey: ['users'],
    queryFn: fetchUsers,
  });

  if (isPending) return <Spinner />;
  if (error) return <ErrorBox error={error} />;

  return <ul>{data.map((user) => <li key={user.id}>{user.name}</li>)}</ul>;
}
```

### 28.3 Zustand

A minimal store with selectors.

```bash
npm install zustand
```

```jsx
import { create } from 'zustand';

const useCartStore = create((set) => ({
  items: [],
  addItem: (item) => set((state) => ({ items: [...state.items, item] })),
  removeItem: (id) =>
    set((state) => ({ items: state.items.filter((i) => i.id !== id) })),
}));

function CartButton() {
  const count = useCartStore((state) => state.items.length);
  return <button>Cart ({count})</button>;
}
```

The selector means `CartButton` only re-renders when `items.length` changes.

### 28.4 Redux Toolkit

The full-featured option: a single store, reducers, middleware, and excellent
DevTools.

```jsx
import { createSlice, configureStore } from '@reduxjs/toolkit';

const cartSlice = createSlice({
  name: 'cart',
  initialState: { items: [] },
  reducers: {
    addItem(state, action) {
      state.items.push(action.payload);   // Immer handles the immutability
    },
    removeItem(state, action) {
      state.items = state.items.filter((i) => i.id !== action.payload);
    },
  },
});

export const { addItem, removeItem } = cartSlice.actions;

export const store = configureStore({
  reducer: { cart: cartSlice.reducer },
});
```

```jsx
import { useSelector, useDispatch } from 'react-redux';

function CartButton() {
  const count = useSelector((state) => state.cart.items.length);
  const dispatch = useDispatch();
  return <button onClick={() => dispatch(addItem(someItem))}>Cart ({count})</button>;
}
```

### 28.5 Jotai

An atom-based model.

```jsx
import { atom, useAtom, useAtomValue } from 'jotai';

const countAtom = atom(0);
const doubledAtom = atom((get) => get(countAtom) * 2);

function Counter() {
  const [count, setCount] = useAtom(countAtom);
  const doubled = useAtomValue(doubledAtom);
  return <button onClick={() => setCount((c) => c + 1)}>{count} / {doubled}</button>;
}
```

### 28.6 Choosing

| Library | Best for |
|---|---|
| Built-in context + reducer | Small apps, learning, low dependency budget |
| Zustand | Most apps — small API, good TypeScript, no boilerplate |
| Redux Toolkit | Large apps, complex workflows, teams that want structure |
| Jotai | Fine-grained, atom-based state |
| TanStack Query | Server state |

---

## 29. Portals

### 29.1 What a portal does

`createPortal` renders a subtree into a different part of the DOM, while keeping
it logically part of the React tree.

```jsx
import { createPortal } from 'react-dom';

function Modal({ children }) {
  return createPortal(
    <div className="modal-backdrop">
      <div className="modal">{children}</div>
    </div>,
    document.body,
  );
}
```

### 29.2 Why it helps

- Escapes `overflow: hidden` and `z-index` stacking contexts.
- Keeps the modal's DOM at the top level, so it is not clipped by a
  `transform`ed ancestor.
- Events still bubble through the React tree, not the DOM tree.

### 29.3 The container element

```jsx
function Modal({ children }) {
  const [container, setContainer] = useState(null);

  useEffect(() => {
    setContainer(document.getElementById('modal-root'));
  }, []);

  if (!container) return null;

  return createPortal(<div className="modal">{children}</div>, container);
}
```

```html
<!-- index.html -->
<body>
  <div id="root"></div>
  <div id="modal-root"></div>
</body>
```

### 29.4 Event bubbling still follows the React tree

A click inside a portal bubbles to the React parent that rendered the portal —
not to the DOM parent. This surprises people and occasionally helps.

---

## 30. StrictMode

### 30.1 Enabling it

```jsx
import { StrictMode } from 'react';

createRoot(container).render(
  <StrictMode>
    <App />
  </StrictMode>,
);
```

### 30.2 What it does in development

1. **Double-renders** components — calling the render function twice and
   discarding one result.
2. **Re-runs effects** — mount → unmount → mount.
3. **Double-invokes** reducers, state updater functions, and some lifecycle
   methods.

### 30.3 Why

StrictMode surfaces bugs you would otherwise hit in production only:

- Impure renders (random values, `Date.now()`, mutation during render).
- Missing effect cleanup (leaked subscriptions, timers, sockets).
- Broken assumptions about effect ordering.

### 30.4 What it does NOT do in production

None of it. `StrictMode` checks are development-only — there is no runtime cost
in a production build.

### 30.5 Writing code that survives StrictMode

```jsx
// ❌ impure render — a different value on the second call
function Component() {
  const id = Math.random().toString(36);
  return <div id={id} />;
}
```

```jsx
// ✅ pure render
function Component() {
  const [id] = useState(() => crypto.randomUUID());
  return <div id={id} />;
}
```

```jsx
// ❌ missing cleanup
useEffect(() => {
  const id = setInterval(tick, 1000);
}, []);
```

```jsx
// ✅ cleanup
useEffect(() => {
  const id = setInterval(tick, 1000);
  return () => clearInterval(id);
}, []);
```

### 30.6 `captureOwnerStack` (React 19.1)

A development-only helper that returns the stack of the component that rendered
the current one.

```jsx
import { captureOwnerStack } from 'react';

function Component() {
  const stack = captureOwnerStack();   // dev only
  return <div />;
}
```

Useful in error-reporting libraries to show *who rendered the thing that
crashed*.

---

## 31. React 19: Actions and Concurrent Features

React 19 (December 2024) introduced Actions; 19.1 and 19.2 added more.

### 31.1 Actions

An **Action** is an async function passed to React. React manages its pending
state and its errors for you.

```jsx
import { useActionState } from 'react';

async function submitForm(prevState, formData) {
  const name = formData.get('name');
  await saveName(name);
  return { success: true, name };
}

function Form() {
  const [state, formAction, isPending] = useActionState(submitForm, {
    success: false,
    name: '',
  });

  return (
    <form action={formAction}>
      <input name="name" />
      <button disabled={isPending}>{isPending ? 'Saving…' : 'Save'}</button>
      {state.success && <p>Saved {state.name}</p>}
    </form>
  );
}
```

`useActionState` returns `[state, action, isPending]`:

- `state` — whatever your action function returned (or the previous state).
- `action` — pass this to `<form action={...}>` or call it from an event
  handler.
- `isPending` — true while the action is running.

### 31.2 `useOptimistic`

Show a result before the server confirms it.

```jsx
import { useOptimistic, useState } from 'react';

function Messages() {
  const [messages, setMessages] = useState(initialMessages);
  const [optimisticMessages, addOptimistic] = useOptimistic(
    messages,
    (state, newMessage) => [...state, { text: newMessage, pending: true }],
  );

  async function send(formData) {
    const text = formData.get('message');
    addOptimistic(text);
    await postMessage(text);
    setMessages((prev) => [...prev, { text }]);
  }

  return (
    <form action={send}>
      {optimisticMessages.map((m, i) => (
        <p key={i} style={{ opacity: m.pending ? 0.5 : 1 }}>{m.text}</p>
      ))}
      <input name="message" />
    </form>
  );
}
```

The optimistic value stays until the real state catches up — then React
re-renders with the real list.

### 31.3 `ref` as a regular prop

React 19 lets function components receive `ref` as a prop, so `forwardRef` is
no longer required. See §16.8 and §17.4.

### 31.4 `useEffectEvent` (React 19.2)

An "Effect Event" is a function that is called *from* an effect but is not a
dependency of it. It always sees the latest props and state.

```jsx
import { useEffectEvent } from 'react';

function ChatRoom({ roomId, theme }) {
  const onConnected = useEffectEvent(() => {
    showNotification('Connected!', theme);   // always the latest theme
  });

  useEffect(() => {
    const connection = createConnection(roomId);
    connection.on('connected', () => onConnected());
    connection.connect();
    return () => connection.disconnect();
  }, [roomId]);   // ✅ theme is not a dependency
}
```

Rules:

- An Effect Event must be declared in the same component or hook as the effect
  that uses it.
- It must **not** be listed in a dependency array.
- It should only be called from effects, not from render or event handlers.

> Use `useEffectEvent` for *event-shaped* logic fired from an effect. Do not
> reach for it merely to silence the lint rule.

### 31.5 `<Activity>` (React 19.2)

`<Activity>` hides a subtree **without unmounting it** — state is preserved,
effects are cleaned up, and updates are deferred while hidden.

```jsx
import { Activity } from 'react';

function App() {
  const [tab, setTab] = useState('notes');

  return (
    <>
      <button onClick={() => setTab('notes')}>Notes</button>
      <button onClick={() => setTab('about')}>About</button>

      <Activity mode={tab === 'notes' ? 'visible' : 'hidden'}>
        <Notes />
      </Activity>

      <Activity mode={tab === 'about' ? 'visible' : 'hidden'}>
        <About />
      </Activity>
    </>
  );
}
```

Compare with `{tab === 'notes' && <Notes />}`: the conditional **unmounts** the
component, so its state is lost. `<Activity>` keeps the state and lets React
pre-render hidden content, which makes navigation feel instant.

- `mode="visible"` — normal behaviour: mounted, effects running, updates
  processed.
- `mode="hidden"` — the DOM is hidden, effects are cleaned up, and updates are
  deferred until React has nothing else to do.

### 31.6 `<ViewTransition>` (React 19.3)

Animates elements as they enter, exit, move, or resize, using the browser's
View Transition API.

```jsx
import { ViewTransition } from 'react';

function App() {
  const [isShowing, setIsShowing] = useState(false);

  return (
    <>
      <button onClick={() => setIsShowing((s) => !s)}>Toggle</button>
      {isShowing && (
        <ViewTransition>
          <Panel />
        </ViewTransition>
      )}
    </>
  );
}
```

Updates must be **Transitions** to animate — urgent updates do not animate.

```jsx
import { startTransition } from 'react';

startTransition(() => setIsShowing(true));
```

`addTransitionType` tags *why* a transition happened, so the same change can
animate differently:

```jsx
import { ViewTransition, startTransition, addTransitionType } from 'react';

function go(direction) {
  startTransition(() => {
    addTransitionType(direction);   // 'next' or 'back'
    setStep((s) => s + 1);
  });
}

<ViewTransition
  enter={{ default: 'none', next: 'from-right', back: 'from-left' }}
  exit={{ default: 'none', next: 'to-left', back: 'to-right' }}
>
  <section>{content}</section>
</ViewTransition>
```

> **Import `ViewTransition` from `react`.** The DOM library also declares a
> global `ViewTransition` (the browser API), and an unimported name resolves to
> that one — which is not a React component.

> View Transitions require browser support (`startViewTransition`). React
> degrades gracefully where it is missing — the update still happens, just
> without the animation. Check `caniuse.com` for the current browser matrix.

### 31.7 Fragment refs (React 19.3)

Pass a `ref` to a `<Fragment>` to get a `FragmentInstance` — a handle on the
fragment's DOM children *as a group*, without adding a wrapper element.

```tsx
import { Fragment, useEffect, useRef } from 'react';
import type { FragmentInstance } from 'react';

function Component() {
  const fragmentRef = useRef<FragmentInstance>(null);

  useEffect(() => {
    fragmentRef.current?.focus();
  }, []);

  return (
    <Fragment ref={fragmentRef}>
      {posts.map((post) => (
        <Heading key={post.id}>{post.title}</Heading>
      ))}
    </Fragment>
  );
}
```

The `FragmentInstance` exposes: `addEventListener`, `removeEventListener`,
`dispatchEvent`, `focus`, `focusLast`, `blur`, `observeUsing`,
`unobserveUsing`, `getClientRects`, `getRootNode`, `compareDocumentPosition`,
and `scrollIntoView`.

This solves the "I only added a `<div>` to hold a ref" problem, and it works
for third-party components that do not forward refs.

### 31.8 `browser()` (React 19.3)

`browser()` lets a component opt out of server rendering explicitly.

```jsx
import { use } from 'react';
import { browser } from 'react-dom';

function LocalTime() {
  use(browser());   // suspends on the server, renders normally in the browser
  return <p>{new Intl.DateTimeFormat().resolvedOptions().timeZone}</p>;
}
```

On the server, the nearest Suspense boundary's fallback is rendered into the
HTML. On the client, `use(browser())` does not suspend, so hydration proceeds
normally.

This replaces the common `const [mounted, setMounted] = useState(false)`
pattern, which caused hydration mismatches and double renders.

### 31.9 Trusted Types (React 19.3)

React now passes values to DOM APIs **without string coercion**, so a page with
`Content-Security-Policy: require-trusted-types-for 'script'` can use its
Trusted Types policies as intended. Previously React coerced values with
`'' + value`, which turned `TrustedHTML` objects back into plain strings that
the browser would reject.

### 31.10 Metadata

React 19 can hoist `<title>` and `<meta>` tags into the document head from
anywhere in the tree.

```jsx
function Page() {
  return (
    <>
      <title>Dashboard</title>
      <meta name="description" content="Your dashboard" />
      <h1>Dashboard</h1>
    </>
  );
}
```

### 31.11 `useId`

Generates a unique, stable id that is safe for both server and client
rendering.

```jsx
import { useId } from 'react';

function Field() {
  const id = useId();
  return (
    <>
      <label htmlFor={id}>Name</label>
      <input id={id} />
    </>
  );
}
```

> Since React 19.2, `useId` generates ids with `_` instead of `:` (for example
> `_r_1_` rather than `:r1:`). Colons are invalid in CSS selectors without
> escaping.

### 31.12 What was removed in React 19

| Removed | Replacement |
|---|---|
| `ReactDOM.render` | `createRoot` from `react-dom/client` |
| `ReactDOM.hydrate` | `hydrateRoot` from `react-dom/client` |
| `react-dom` string refs | `useRef` |
| `defaultProps` on function components | Default parameters |
| `propTypes` on function components | PropTypes are ignored for function components |
| `ReactDOM.findDOMNode` | Refs |
| Legacy Context (`contextTypes`) | `createContext` |

---

## 32. Server Components and the RSC Model

### 32.1 The two kinds of component

| | Client Component | Server Component |
|---|---|---|
| Runs on the server | ✅ once, to pre-render the initial HTML (SSR) | ✅ only there |
| Runs in the browser | ✅ hydrates, then re-renders on updates | ❌ never |
| Can use `useState` / `useEffect` / event handlers | ✅ | ❌ |
| Can use other hooks | ✅ | Only the stateless ones (`use`, `useId`) |
| Can be `async` and `await` data directly | ❌ | ✅ |
| Can access the DOM / browser APIs | ✅ (in effects and handlers) | ❌ |
| Can read server-only resources (database, secrets, file system) | ❌ | ✅ |
| Code shipped in the client bundle | ✅ | ❌ |
| Default in the Next.js App Router | Opt in with `'use client'` | ✅ the default |

"Client Component" is a slightly misleading name: with SSR it still renders on
the server for the first HTML. The difference is that its code is *also* sent
to the browser, where it hydrates and becomes interactive.

### 32.2 The `'use client'` directive

```jsx
// app/page.jsx — a Server Component by default
export default async function Page() {
  const data = await fetch('https://api.example.com/users').then((r) => r.json());
  return <UserList users={data} />;
}
```

```jsx
// components/Counter.jsx
'use client';

import { useState } from 'react';

export function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

`'use client'` marks the **boundary**: everything imported *from* that module
into a server component becomes a client component. It is not a per-component
switch in the usual sense — it is a module-level boundary that the bundler
follows.

### 32.3 Rules of Server Components

- No `useState`, `useEffect`, `useRef` (except `use`).
- No event handlers (`onClick`, `onChange`).
- No browser APIs (`window`, `localStorage`).
- No `forwardRef` or `ref` props.
- You *can* use `async`/`await`, and read from the database or filesystem.

### 32.4 Passing data across the boundary

Only **serialisable** props can cross from a server component to a client
component: plain objects and arrays, primitives, `Date`, `Map`/`Set`, typed
arrays, promises, JSX — and **Server Functions**.

```jsx
// ✅ serialisable data
const good = <ClientList items={[{ id: 1, name: 'Ada' }]} />;

// ❌ an ordinary function cannot be passed to a client component
const bad = <ClientList onSelect={() => console.log('hi')} />;

// ✅ a Server Function ('use server') can — the client receives a reference
//    that calls back to the server
const alsoGood = <ClientList onSelect={selectItemAction} />;
```

If the callback has to run **in the browser**, define it inside a Client
Component instead. A Server Component can still slot server-rendered content
into a client one through `children`:

```jsx
// server component
<ClientShell>
  <ServerRenderedChild />
</ClientShell>
```

Since React 19.3 a Server Component can also render a context provider that
was created in a `'use client'` module — `<ThemeContext value="dark">` — so
shared values no longer need a wrapper Client Component.

### 32.5 The `"use server"` directive

Marks a function as a **Server Function** (called a *Server Action* when it is used as a form `action`) — it runs on the server, not in the
browser.

```jsx
// app/actions.js
'use server';

import { revalidatePath } from 'next/cache';   // Next.js; other frameworks have their own API

export async function createTodo(formData) {
  const title = formData.get('title');
  await db.todo.create({ title });
  revalidatePath('/todos');
}
```

> A Server Function is a **public HTTP endpoint**. Validate its arguments and
> check authentication and authorisation inside it, exactly as you would in an
> API route.

```jsx
// app/page.jsx
import { createTodo } from './actions';

export default function Page() {
  return (
    <form action={createTodo}>
      <input name="title" />
      <button type="submit">Add</button>
    </form>
  );
}
```

Server Actions are exposed over the network, so **always authenticate and
authorise inside them**. Never trust the caller.

### 32.6 The mental model

```
Server Component (server)
  ├── renders
  ├── can read the database
  ├── passes serialisable props ──► Client Component (browser)
  │                                    └── can use state, effects, handlers
  └── renders children ──────────► Client Component (browser)
```

A Server Component can render a Client Component, and can pass children
(already-rendered server output) into it. A Client Component cannot import a
Server Component.

### 32.7 `await` in Server Components, `use` in Client Components

A Server Component can be `async`, so it simply awaits:

```tsx
interface User {
  id: string;
  name: string;
}

declare function getUser(id: string): Promise<User>;

async function Page({ id }: { id: string }) {
  const user = await getUser(id);
  return <h1>{user.name}</h1>;
}
```

To avoid blocking the whole page, start the request on the server **without**
awaiting it, pass the promise down, and let a Client Component read it with
`use` inside a `<Suspense>` boundary (see §26.5).

### 32.8 RSC is not "SSR"

| | SSR | Server Components |
|---|---|---|
| Runs on the server | ✅ | ✅ |
| Ships JS to the client | ✅ (all of it) | ❌ (server components stay on the server) |
| Can use state/effects | ✅ | ❌ |
| Caching | per-request | per-route, often cached |

SSR sends HTML **and** the JavaScript to hydrate it. RSC sends HTML plus only
the JavaScript for the client components.

---

## 33. Frameworks and Rendering Strategies

### 33.1 The rendering strategies

| Strategy | When the HTML is produced | Use for |
|---|---|---|
| **Static (SSG)** | At build time | Marketing pages, docs, blogs |
| **Incremental (ISR)** | At build time, then revalidated | E-commerce product pages |
| **Server-side rendering (SSR)** | Per request | Personalised, frequently changing pages |
| **Streaming SSR** | Per request, streamed | Slow data sources, progressive loading |
| **Client-side rendering (CSR)** | In the browser | Highly interactive dashboards, behind a login |
| **Partial pre-rendering (PPR)** | Static shell at build, dynamic on request | The modern hybrid |

### 33.2 Vite (SPA)

Everything renders in the browser. Simple, fast to build, and fine for apps
behind a login.

```jsx
// main.jsx
import { createRoot } from 'react-dom/client';
import App from './App';

const container = document.getElementById('root');
if (!container) throw new Error('Missing #root element');

createRoot(container).render(<App />);
```

You handle routing, data fetching, and code splitting yourself.

### 33.3 Next.js (App Router)

```jsx
// app/page.jsx — a Server Component
export default async function Page() {
  const posts = await getPosts();
  return <PostList posts={posts} />;
}
```

```jsx
// app/posts/[id]/page.jsx
export async function generateStaticParams() {
  const posts = await getPosts();
  return posts.map((post) => ({ id: post.id }));
}

export default async function PostPage({ params }) {
  const { id } = await params;   // `params` is a Promise since Next.js 15
  const post = await getPost(id);
  return <article>{post.body}</article>;
}
```

### 33.4 React Router

```jsx
import { createBrowserRouter, RouterProvider } from 'react-router';   // v7+; v6 used 'react-router-dom'

const router = createBrowserRouter([
  {
    path: '/',
    element: <RootLayout />,
    children: [
      { index: true, element: <Home /> },
      { path: 'posts/:id', element: <Post /> },
    ],
  },
]);

createRoot(document.getElementById('root')).render(
  <RouterProvider router={router} />,
);
```

### 33.5 Choosing a rendering strategy per route

```
Is the data public and the same for everyone?
  → Static (SSG) — fastest, cacheable at the CDN
Is it public but changes occasionally?
  → Incremental (ISR) — revalidate every N seconds
Is it personalised per user?
  → SSR — render per request
Is it behind a login and highly interactive?
  → CSR — render in the browser
```

### 33.6 Hydration

The HTML React sent is *reused* by attaching event handlers and building the
client-side tree. This is why a mismatch between server and client output
causes a hydration error.

Common causes:

- `Date.now()` or `Math.random()` during render.
- `window` / `localStorage` during render.
- Reading the browser locale or timezone.
- Invalid HTML nesting (`<div>` inside `<p>`).

React 19.3's `browser()` hook (§31.8) fixes the browser-API class of problems.

### 33.7 Islands (Astro)

Render static HTML by default and hydrate only the interactive parts.

```jsx
// src/components/Counter.jsx
import { useState } from 'react';

export default function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>Count: {count}</button>;
}
```

```astro
---
// src/pages/index.astro
import Counter from '../components/Counter.jsx';
---
<html>
  <body>
    <h1>Static by default</h1>
    <Counter client:visible />
  </body>
</html>
```

---

## 34. React with TypeScript

### 34.1 Typing props

```tsx
interface ButtonProps {
  label: string;
  variant?: 'primary' | 'secondary';
  disabled?: boolean;
  onClick?: () => void;
  children?: React.ReactNode;
}

export function Button({
  label,
  variant = 'primary',
  disabled = false,
  onClick,
  children,
}: ButtonProps) {
  return (
    <button className={`btn btn--${variant}`} disabled={disabled} onClick={onClick}>
      {children ?? label}
    </button>
  );
}
```

### 34.2 Typing children

```tsx
interface PanelProps {
  title: string;
  children: React.ReactNode;   // not React.ReactElement — that is too narrow
}
```

`React.ReactNode` includes strings, numbers, arrays, `null`, and `undefined`.
`React.ReactElement` is only a single element — using it for `children` is a
common mistake that rejects plain text.

### 34.3 Typing event handlers

```tsx
function handleChange(event: React.ChangeEvent<HTMLInputElement>) {
  console.log(event.target.value);   // string
}

function handleSubmit(event: React.FormEvent<HTMLFormElement>) {
  event.preventDefault();
}

function handleClick(event: React.MouseEvent<HTMLButtonElement>) {
  console.log(event.currentTarget.disabled);
}
```

### 34.4 Typing refs

```tsx
const inputRef = useRef<HTMLInputElement>(null);
const divRef = useRef<HTMLDivElement>(null);
```

### 34.5 Typing `useState`

```tsx
const [count, setCount] = useState(0);            // number
const [user, setUser] = useState<User | null>(null);
const [items, setItems] = useState<Item[]>([]);
const [status, setStatus] = useState<'idle' | 'loading' | 'done'>('idle');
```

The generic is inferred from the initial value. When the initial value is
`null` and the real type is an object, annotate it explicitly.

### 34.6 Exhaustiveness with `never`

```tsx
type Status = 'idle' | 'loading' | 'done';

function assertNever(value: never): never {
  throw new Error(`Unexpected value: ${value}`);
}

function label(status: Status) {
  switch (status) {
    case 'idle': return 'Waiting';
    case 'loading': return 'Loading';
    case 'done': return 'Finished';
    default: return assertNever(status);
  }
}
```

Add a new member to `Status` and the compiler points at the missing case.

### 34.7 Typing context

```tsx
interface ThemeContextValue {
  theme: 'light' | 'dark';
  setTheme: (theme: 'light' | 'dark') => void;
}

const ThemeContext = createContext<ThemeContextValue | undefined>(undefined);

export function useTheme() {
  const context = useContext(ThemeContext);
  if (!context) throw new Error('useTheme must be used inside a ThemeProvider');
  return context;
}
```

### 34.8 Typing a reducer

```tsx
type State = { status: 'idle' | 'loading' | 'done'; data: string | null };
type Action =
  | { type: 'start' }
  | { type: 'success'; data: string }
  | { type: 'failure'; error: string };

function reducer(state: State, action: Action): State {
  switch (action.type) {
    case 'start':
      return { status: 'loading', data: null };
    case 'success':
      return { status: 'done', data: action.data };
    case 'failure':
      return { status: 'done', data: null };
    default:
      return assertNever(action);
  }
}
```

### 34.9 Generic components

```tsx
interface ListProps<T> {
  items: T[];
  renderItem: (item: T) => React.ReactNode;
  keyExtractor: (item: T) => string;
}

function List<T>({ items, renderItem, keyExtractor }: ListProps<T>) {
  return (
    <ul>
      {items.map((item) => (
        <li key={keyExtractor(item)}>{renderItem(item)}</li>
      ))}
    </ul>
  );
}
```

### 34.10 Typed custom hooks

```tsx
export function useFetch<T>(url: string): {
  data: T | null;
  error: Error | null;
  isLoading: boolean;
} {
  const [data, setData] = useState<T | null>(null);
  const [error, setError] = useState<Error | null>(null);
  const [isLoading, setIsLoading] = useState(true);

  useEffect(() => {
    const controller = new AbortController();
    setIsLoading(true);

    fetch(url, { signal: controller.signal })
      .then((res) => res.json() as Promise<T>)
      .then(setData)
      .catch((err: unknown) => {
        if (!(err instanceof DOMException && err.name === 'AbortError')) {
          setError(err instanceof Error ? err : new Error(String(err)));
        }
      })
      .finally(() => setIsLoading(false));

    return () => controller.abort();
  }, [url]);

  return { data, error, isLoading };
}
```

### 34.11 Props with discriminated unions

```tsx
type ButtonProps =
  | { variant: 'primary'; onClick: () => void; label: string }
  | { variant: 'link'; href: string; label: string };

function Button(props: ButtonProps) {
  if (props.variant === 'link') {
    return <a href={props.href}>{props.label}</a>;
  }
  return <button onClick={props.onClick}>{props.label}</button>;
}
```

### 34.12 `React.FC`

`React.FC` no longer includes `children` implicitly (since React 18 types), and
in `@types/react@19` its return type is `ReactNode | Promise<ReactNode>` — so a
component returning `void` is no longer assignable to it. Many teams prefer a
plain function with an explicit props type.

### 34.13 `useRef` and the null problem

```tsx
const inputRef = useRef<HTMLInputElement>(null);
inputRef.current?.focus();          // ✅ optional chaining
inputRef.current!.focus();          // ⚠️ assertion — only if you know it is set
```

---

## 35. Accessibility

Accessibility is not a feature you add later — it is a property of the markup
you write. Most React accessibility problems are HTML problems.

### 35.1 Semantic HTML first

```jsx
// ❌ a div with a click handler
const bad = <div onClick={() => setOpen(!open)}>Menu</div>;

// ✅ a real button
const good = <button type="button" onClick={() => setOpen(!open)}>Menu</button>;
```

A real `<button>` gives you keyboard activation, focus, a role, and the correct
behaviour for free.

### 35.2 Every input needs a label

```jsx
// ❌
const bad = <input type="email" placeholder="Email" />;

// ✅
const good = (
  <>
    <label htmlFor="email">Email</label>
    <input id="email" type="email" />
  </>
);
```

```jsx
// ✅ visually hidden label
<label>
  <span className="sr-only">Search</span>
  <input type="search" placeholder="Search" />
</label>
```

### 35.3 `useId` for generated ids

```jsx
function Field({ label, ...props }) {
  const id = useId();
  return (
    <div>
      <label htmlFor={id}>{label}</label>
      <input id={id} {...props} />
    </div>
  );
}
```

### 35.4 ARIA only when HTML cannot do it

The first rule of ARIA is: **do not use ARIA**. Prefer native semantics.

```jsx
// ✅ native
const good = <button aria-pressed={isPressed} onClick={toggle}>Bold</button>;

// ❌ reinventing a button
const bad = (
  <div role="button" tabIndex={0} onKeyDown={handleKeyDown} onClick={toggle}>
    Bold
  </div>
);
```

### 35.5 Common ARIA attributes

| Attribute | Use |
|---|---|
| `aria-label` | Accessible name for an element with no text content |
| `aria-labelledby` | Points at the id of the element that labels this one |
| `aria-describedby` | Points at a description (e.g. an error message) |
| `aria-hidden="true"` | Hides an element from assistive technology |
| `aria-live="polite"` | Announces changes to the region (e.g. search results) |
| `aria-expanded` | For a control that shows/hides content |
| `aria-current="page"` | Marks the current nav item |
| `aria-busy="true"` | Marks a region as loading |

### 35.6 A live region for async results

```jsx
function SearchResults({ results, isLoading }) {
  return (
    <div aria-live="polite" aria-busy={isLoading}>
      {isLoading ? 'Searching…' : `${results.length} results`}
    </div>
  );
}
```

### 35.7 Focus management

Manage focus when content appears or disappears:

```jsx
function Dialog({ open, onClose, children }) {
  const dialogRef = useRef(null);

  useEffect(() => {
    if (open) dialogRef.current?.focus();
  }, [open]);

  if (!open) return null;

  return (
    <div role="dialog" aria-modal="true" aria-label="Dialog" ref={dialogRef} tabIndex={-1}>
      {children}
      <button onClick={onClose}>Close</button>
    </div>
  );
}
```

### 35.8 Keyboard support

If you handle `onClick`, handle the keyboard too — or use a real `<button>`,
which does it for you.

```jsx
// ✅ with a real button, this is unnecessary
<button onClick={handleClick}>Save</button>
```

### 35.9 Don't disable zoom, don't remove outlines

```jsx
// ❌
const bad = <button style={{ outline: 'none' }}>Save</button>;

// ✅ keep the outline, or replace it with something clearly visible
const good = <button style={{ outlineOffset: '2px' }}>Save</button>;
```

```css
:focus-visible {
  outline: 2px solid var(--color-focus);
  outline-offset: 2px;
}
```

### 35.10 Announce errors

```jsx
{error && (
  <p id="email-error" role="alert">
    {error}
  </p>
)}

<input
  id="email"
  aria-invalid={Boolean(error)}
  aria-describedby={error ? 'email-error' : undefined}
/>
```

### 35.11 Colour is not the only signal

Do not rely on colour alone to convey meaning — add an icon, text, or shape.

### 35.12 Testing accessibility

```bash
npm i -D vitest-axe
```

```jsx
import { expect, it } from 'vitest';
import { render } from '@testing-library/react';
import { axe } from 'vitest-axe';
import * as matchers from 'vitest-axe/matchers';

expect.extend(matchers);   // registers toHaveNoViolations (do this once, in a setup file)

it('has no accessibility violations', async () => {
  const { container } = render(<LoginForm />);
  expect(await axe(container)).toHaveNoViolations();
});
```

Automated checks catch only a minority of accessibility problems (roughly a third).
Also test with the keyboard only: tab through the page and make sure you can
see where you are and reach every control.

---

## 36. Testing

### 36.1 The toolchain

```bash
npm i -D vitest @testing-library/react @testing-library/jest-dom @testing-library/user-event jsdom
```

```js
// vite.config.ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  test: {
    environment: 'jsdom',
    globals: true,
    setupFiles: ['./src/test/setup.ts'],
  },
});
```

```ts
// src/test/setup.ts
import '@testing-library/jest-dom/vitest';
```

### 36.2 The guiding principle

> **Test the way a user interacts with your component, not the way it is
> implemented.** Query by role, label, and text — the same things a screen
> reader user would use.

```jsx
// ❌ testing implementation details
expect(wrapper.find('button').prop('onClick')).toBeDefined();
expect(container.querySelector('.counter-value').textContent).toBe('1');

// ✅ testing behaviour
const button = screen.getByRole('button', { name: /increment/i });
await user.click(button);
expect(screen.getByText('1')).toBeInTheDocument();
```

### 36.3 A basic component test

```jsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, expect, it } from 'vitest';
import { Counter } from './Counter';

describe('Counter', () => {
  it('increments when clicked', async () => {
    const user = userEvent.setup();
    render(<Counter />);

    const button = screen.getByRole('button', { name: /increment/i });
    expect(screen.getByText('0')).toBeInTheDocument();

    await user.click(button);

    expect(screen.getByText('1')).toBeInTheDocument();
  });
});
```

### 36.4 The queries, in priority order

1. `getByRole` — the best. It matches how assistive technology sees the UI.
2. `getByLabelText` — for form fields.
3. `getByPlaceholderText` — a fallback for inputs.
4. `getByText` — for content.
5. `getByDisplayValue` — for populated inputs.
6. `getByAltText` — for images.
7. `getByTestId` — the last resort.

Each query comes in several variants:

| Variant | No match | One match | Several matches | Async |
|---|---|---|---|---|
| `getBy…` | throws | element | throws | no |
| `queryBy…` | `null` | element | throws | no |
| `findBy…` | rejects | element | rejects | yes — retries until the timeout |
| `getAllBy…` / `queryAllBy…` / `findAllBy…` | throws / `[]` / rejects | array | array | only `findAllBy…` |

Use `getBy…` by default, `queryBy…` to assert that something is **absent**,
and `findBy…` for content that appears asynchronously.

### 36.5 `userEvent` over `fireEvent`

```jsx
// ❌ fireEvent does not simulate real interaction
fireEvent.change(input, { target: { value: 'hello' } });

// ✅ userEvent fires the full event sequence
await user.type(input, 'hello');
await user.click(button);
await user.hover(element);
await user.selectOptions(select, 'fr');
```

`user.type` fires `keydown`, `keypress`, `input`, and `change` — so state
updates behave as they do for a real user.

### 36.6 `await` your interactions

```jsx
// ❌ the assertion may run before React re-renders
await user.click(button);
expect(screen.getByText('1')).toBeInTheDocument();   // ✅ this is fine

fireEvent.click(button);
expect(screen.getByText('1')).toBeInTheDocument();   // ⚠️ usually fine, but be careful
```

Use `await user.*` and `await screen.findBy*` for anything asynchronous.

### 36.7 `findBy` for async content

```jsx
const message = await screen.findByText('Saved successfully');
expect(message).toBeInTheDocument();
```

`findBy*` returns a promise and retries until the element appears (or the
timeout expires). `getBy*` is synchronous and throws immediately.

### 36.8 Query within a container

```jsx
const form = screen.getByRole('form', { name: /login/i });
const emailInput = within(form).getByLabelText(/email/i);
```

### 36.9 Testing with a provider

```jsx
function renderWithProviders(ui) {
  return render(
    <QueryClientProvider client={queryClient}>
      <ThemeProvider>{ui}</ThemeProvider>
    </QueryClientProvider>,
  );
}
```

### 36.10 Mocking `fetch`

```jsx
import { vi } from 'vitest';

beforeEach(() => {
  vi.stubGlobal('fetch', vi.fn());
});

it('shows the user', async () => {
  fetch.mockResolvedValue({
    ok: true,
    json: async () => ({ id: 1, name: 'Ada' }),
  });

  render(<UserProfile id={1} />);

  expect(await screen.findByText('Ada')).toBeInTheDocument();
});
```

For a full mock server, use MSW:

```jsx
import { setupServer } from 'msw/node';   // tests run in Node ('msw/browser' is for the browser, 'msw/native' for React Native)
import { http, HttpResponse } from 'msw';

const server = setupServer(
  http.get('https://api.example.com/users/1', () =>
    HttpResponse.json({ id: 1, name: 'Ada' }),
  ),
);

beforeAll(() => server.listen({ onUnhandledRequest: 'error' }));
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

### 36.11 Timers

```jsx
import { vi } from 'vitest';
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';

beforeEach(() => vi.useFakeTimers());
afterEach(() => vi.useRealTimers());

it('debounces', async () => {
  // userEvent waits between keystrokes with real timers — tell it how to
  // advance the fake ones, or the test hangs
  const user = userEvent.setup({ advanceTimers: vi.advanceTimersByTime });

  render(<Search />);
  await user.type(screen.getByRole('searchbox'), 'abc');

  expect(screen.queryByText('Results')).not.toBeInTheDocument();

  await vi.advanceTimersByTimeAsync(300);

  expect(screen.getByText('Results')).toBeInTheDocument();
});
```

### 36.12 What to test

- **Behaviour, not implementation.** Do not assert on internal state.
- **What a user sees.** Assert on text, roles, and accessible names.
- **The edges.** Empty states, loading states, error states.

Do not test:
- That React re-renders (that is React's job).
- Private helper functions (test them through the public surface).
- Third-party libraries.

### 36.13 Custom render with providers

```jsx
// src/test/utils.tsx
import { render } from '@testing-library/react';
import type { ReactElement, ReactNode } from 'react';

function Providers({ children }: { children: ReactNode }) {
  return (
    <QueryClientProvider client={new QueryClient()}>
      <ThemeProvider>{children}</ThemeProvider>
    </QueryClientProvider>
  );
}

export function renderWithProviders(ui: ReactElement) {
  return render(ui, { wrapper: Providers });
}

export * from '@testing-library/react';
```

---

## 37. Performance Profiling

### 37.1 Measure before you optimise

The React DevTools Profiler records every render. It shows the duration of each
commit and, for each component, *why* it rendered:

- **Props changed**
- **Hook changed**
- **The parent component rendered**

Only the third is fixable with `memo`.

### 37.2 The Profiler in development

```jsx
import { Profiler } from 'react';

<Profiler id="App" onRender={(id, phase, actualDuration) => {
  console.log(`${id} ${phase} took ${actualDuration}ms`);
}}>
  <App />
</Profiler>
```

### 37.3 React 19.2 Performance Tracks

React 19.2 integrates with the browser's Performance panel: a **Scheduler** track
shows how React splits work into priorities, and a **Component** track shows
when each component renders and how long it took. Open DevTools → Performance →
record → reload.

### 37.4 The most common causes of slow renders

| Cause | Fix |
|---|---|
| A large list rendered at once | Virtualise it (react-window / TanStack Virtual) |
| An expensive calculation in render | `useMemo` |
| A new object/array prop every render | `useMemo`, or hoist it out of the component |
| An inline function prop | `useCallback` (only if the child is memoised) |
| Re-rendering the whole tree on every keystroke | `useDeferredValue`, or move state down |
| Context with a large value | Split the context (§23) |
| A huge component re-rendering on every parent render | `memo` + split the component |

### 37.5 Virtualisation

Rendering 10,000 rows is slow no matter how efficient React is. Render only
what is visible.

```jsx
import { useVirtualizer } from '@tanstack/react-virtual';

function VirtualList({ items }) {
  const parentRef = useRef(null);
  const virtualizer = useVirtualizer({
    count: items.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 40,
    overscan: 5,
  });

  return (
    <div ref={parentRef} style={{ height: 400, overflow: 'auto' }}>
      <div style={{ height: virtualizer.getTotalSize(), position: 'relative' }}>
        {virtualizer.getVirtualItems().map((virtualRow) => (
          <div
            key={virtualRow.key}
            style={{
              position: 'absolute',
              top: 0,
              left: 0,
              width: '100%',
              transform: `translateY(${virtualRow.start}px)`,
            }}
          >
            {items[virtualRow.index].label}
          </div>
        ))}
      </div>
    </div>
  );
}
```

### 37.6 Code splitting

```jsx
const Editor = lazy(() => import('./Editor'));

<Suspense fallback={<Skeleton />}>
  <Editor />
</Suspense>
```

Route-level splitting is usually the biggest single win in a large app.

### 37.7 Reducing work in an effect

```jsx
// ❌ recomputes on every render of any dependency
useEffect(() => {
  const sorted = expensiveSort(items);
  setSorted(sorted);
}, [items]);

// ✅ compute during render, memoise if needed
const sorted = useMemo(() => expensiveSort(items), [items]);
```

### 37.8 `content-visibility` for long pages

```css
.section {
  content-visibility: auto;
  contain-intrinsic-size: auto 500px;
}
```

The browser skips rendering off-screen sections entirely. This is often the
biggest win for long, static pages — and it needs no React changes.

---

## 38. Common Mistakes

### 38.1 Mutating state

```jsx
// ❌ mutates the array AND sets state to push()'s return value (a number)
setItems(items.push(newItem));

// ❌ mutates, then passes the same reference — React skips the re-render
items.push(newItem);
setItems(items);

// ✅ new array / new object
setItems([...items, newItem]);
setForm({ ...form, name: 'x' });
```

### 38.2 Using state for derived values

```jsx
// ❌ two sources of truth that can disagree
const [total, setTotal] = useState(0);
useEffect(() => setTotal(price * quantity), [price, quantity]);

// ✅
const total = price * quantity;
```

### 38.3 Missing effect dependencies

```jsx
// ❌ stale closure
useEffect(() => {
  fetch(`/api/users/${userId}`).then(setUser);
}, []);

// ✅
useEffect(() => {
  fetch(`/api/users/${userId}`).then(setUser);
}, [userId]);
```

### 38.4 Conditional hooks

```jsx
// ❌
if (isOpen) {
  const [value, setValue] = useState(0);
}

// ✅
const [value, setValue] = useState(0);
if (isOpen) { /* ... */ }
```

### 38.5 Rendering `0`

```jsx
// ❌ renders "0"
{items.length && <List items={items} />}

// ✅
{items.length > 0 && <List items={items} />}
```

### 38.6 Using an index as a key

```jsx
// ❌
{items.map((item, i) => <Row key={i} item={item} />)}

// ✅
{items.map((item) => <Row key={item.id} item={item} />)}
```

### 38.7 Forgetting `preventDefault`

```jsx
// ❌ the page reloads
const bad = <form onSubmit={handleSubmit}></form>;

// ✅
const good = <form onSubmit={(e) => { e.preventDefault(); handleSubmit(e); }}></form>;
```

### 38.8 Not cleaning up subscriptions

```jsx
// ❌ leaks a handler on every render
useEffect(() => {
  window.addEventListener('resize', onResize);
}, [onResize]);

// ✅
useEffect(() => {
  window.addEventListener('resize', onResize);
  return () => window.removeEventListener('resize', onResize);
}, [onResize]);
```

### 38.9 Setting state during render

```jsx
// ❌ infinite loop
function Component({ id }) {
  const [data, setData] = useState(null);
  if (!data) setData(fetchSync(id));
  return <div>{data}</div>;
}
```

Adjust state during render only in this specific pattern:

```jsx
function Component({ id }) {
  const [prevId, setPrevId] = useState(id);
  const [data, setData] = useState(null);

  if (id !== prevId) {
    setPrevId(id);
    setData(null);
  }

  return <div>{data}</div>;
}
```

### 38.10 Using `key` to reset when you meant `key` to reorder

Changing a `key` remounts the component and **discards its state**. If you
wanted to keep the state, you wanted a different key — or no key change at all.

### 38.11 Trusting `event.target` in a delegated handler

```jsx
// ⚠️ target may be a child element — and it is typed as EventTarget
const withTarget = (
  <button onClick={(e) => console.log((e.target as HTMLElement).textContent)}>
    Click
  </button>
);

// ✅ currentTarget is the element the handler is attached to
const withCurrentTarget = (
  <button onClick={(e) => console.log(e.currentTarget.textContent)}>Click</button>
);
```

Use `e.currentTarget` for the element the handler is on.

### 38.12 `useEffect` for a derived value

See §15. If an effect only reads your own state and sets your own state, delete
it and compute the value during render.

---

## 39. Anti-Patterns

### 39.1 The mega-component

```jsx
// ❌ 800 lines, 30 props, 12 booleans
function ProductPage({ product, user, cart, isLoading, showReviews, showRelated, ...rest }) {
  // ...
}
```

**Fix:** split it. Extract the data fetching, the layout, and each section into
its own component. Pass data down, not configuration.

### 39.2 Prop drilling

```jsx
// ❌ passing `theme` through five components that do not use it
<Layout theme={theme}>
  <Sidebar theme={theme}>
    <Header theme={theme} />
  </Sidebar>
</Layout>
```

**Fix:** move `theme` into a context, or restructure so the intermediate
components do not need to be in between.

### 39.3 Copy-paste instead of composition

```jsx
// ❌ three nearly identical components
function UserCard() { return <Card role="user" />; }
function AdminCard() { return <Card role="admin" />; }
function GuestCard() { return <Card role="guest" />; }
```

**Fix:** one component with a variant prop, or a shared layout with slots.

### 39.4 Effects as a substitute for derivation

```jsx
// ❌
const [filtered, setFiltered] = useState([]);
useEffect(() => setFiltered(filter(items)), [items]);
```

**Fix:** `const filtered = filter(items)`.

### 39.5 Global mutable variables

```jsx
// ❌
let currentUser = null;
export function setCurrentUser(u) { currentUser = u; }
```

**Fix:** context, a store, or props. Global mutable state makes rendering
non-deterministic and untestable.

### 39.6 `useState` for something that should be a prop

```jsx
// ❌
function Profile({ user }) {
  const [name, setName] = useState(user.name);
}
```

**Fix:** use the prop, or use `key` to reset local state when the identity
changes.

### 39.7 Manual memoisation everywhere

```jsx
// ❌ noise that costs more than it saves
const a = useMemo(() => x + y, [x, y]);
const b = useCallback(() => doThing(a), [a]);
const c = useMemo(() => ({ a, b }), [a, b]);
```

**Fix:** measure first. Enable the React Compiler and let it do this.

### 39.8 Reaching for a state library too early

A `useState` in the right place beats a store with boilerplate. Most apps that
"need Redux" need `useState` and `useReducer`.

### 39.9 Side effects in render

```jsx
// ❌
function Component() {
  analytics.track('render');
  return <div />;
}
```

**Fix:** move it into an effect or an event handler.

### 39.10 Fetching in a loop without cancelling

```jsx
// ❌ races: an older response can overwrite a newer one
useEffect(() => {
  fetch(`/api/${id}`).then(setData);
}, [id]);
```

**Fix:** use an `AbortController` (§14.3) — or a data-fetching library that
handles it.

---

## 40. The Cheat Sheet

### 40.1 Imports

```jsx
import {
  useState, useEffect, useRef, useReducer, useMemo, useCallback, useContext,
  createContext, memo, lazy, Suspense, Fragment, StrictMode,
} from 'react';
import { createRoot, hydrateRoot } from 'react-dom/client';
import { createPortal } from 'react-dom';
```

### 40.2 Hook reference

| Hook | Purpose |
|---|---|
| `useState(initial)` | Local state. Returns `[value, setValue]`. |
| `useReducer(reducer, initialArg, init?)` | Complex state transitions. Returns `[state, dispatch]`. |
| `useEffect(fn, deps)` | Synchronise with an external system. |
| `useLayoutEffect(fn, deps)` | Read/adjust the DOM before paint. |
| `useRef(initial)` | A mutable box that does not trigger a render. |
| `useMemo(fn, deps)` | Cache a computed value. |
| `useCallback(fn, deps)` | Cache a function. |
| `useContext(ctx)` | Read a context value. |
| `useId()` | A stable unique id for `aria-*` and labels. |
| `useTransition()` | Returns `[isPending, startTransition]` for non-urgent updates. |
| `useDeferredValue(v)` | Defer a value to keep the UI responsive. |
| `useOptimistic(state, fn)` | Show an optimistic value until the real one lands. |
| `useActionState(fn, init)` | Returns `[state, formAction, isPending]` for an async action. |
| `use(promise)` | Read a promise or context — may suspend. |
| `useEffectEvent(fn)` | A non-reactive function called from an effect (19.2+). |
| `useSyncExternalStore(sub, get, getServer?)` | Subscribe to an external store. |
| `useImperativeHandle(ref, create, deps?)` | Customise what a parent sees through a ref. |
| `useFormStatus()` (from `react-dom`) | Pending state of the enclosing `<form>`. |

### 40.3 Core concepts

| Concept | In one line |
|---|---|
| Component | A function that returns a description of UI. |
| Props | Read-only inputs. A snapshot of the parent's render. |
| State | Data that changes over time; owned by the component instance. |
| Render | A pure function of (props, state) → UI. |
| Commit | The phase where React mutates the DOM. |
| Effect | Synchronisation with something outside React. |
| Key | Identity of an element in a list. |
| Ref | A mutable handle to a value or a DOM node. |
| Context | A way to pass data down without prop drilling. |
| Lifting state | Moving state to the closest common ancestor. |
| Colocation | Keeping state close to where it is used. |

### 40.4 Deciding where state lives

```
Derived from props/state?  → compute during render
Same as a prop?             → use the prop
Needed by two siblings?     → lift to their common parent
Needed deep in the tree?    → context
A complex set of rules?     → useReducer
Global, with devtools?      → a store library
Server data?                → a query library (TanStack Query / SWR)
```

### 40.5 The rules of hooks

1. Only call hooks at the top level of a component or hook.
2. Only call hooks from React functions (components or custom hooks).
3. Name custom hooks starting with `use`.
4. Never call hooks inside conditions, loops, or nested functions.

### 40.6 React 19 changes at a glance

| Change | Detail |
|---|---|
| `ref` as a prop | `forwardRef` no longer required |
| Actions | Async functions with managed pending/error state |
| `useActionState` | `[state, action, isPending]` |
| `useOptimistic` | Show a result before the server confirms it |
| `use(promise)` | Unwrap a promise or context; may suspend |
| `<Activity>` | Hide a subtree, keep its state (19.2) |
| `useEffectEvent` | Non-reactive function called from an effect (19.2) |
| `<ViewTransition>` | Animate enter/exit/move/resize (19.3) |
| Fragment refs | A ref on `<Fragment>` for a group of DOM children (19.3) |
| `browser()` | Opt a component out of SSR (19.3) |
| Metadata | `<title>` / `<meta>` hoisted to the head |
| `ReactDOM.render` | **Removed** — use `createRoot` |
| `defaultProps` | **Removed** for function components |
| `propTypes` | **Ignored** for function components |
| `findDOMNode` | **Removed** — use refs |

---

## 41. Further Reading

### Official

- [React documentation](https://react.dev/) — the reference and the tutorials.
- [React 19 release post](https://react.dev/blog/2024/12/05/react-19)
- [React 19.2 release post](https://react.dev/blog/2025/10/01/react-19-2) — `<Activity>`, `useEffectEvent`
- [React 19.3 release post](https://react.dev/blog/2026/09/09/react-19-3) — View Transitions, Fragment Refs, `browser()`
- [React API reference](https://react.dev/reference/react)
- [React Compiler](https://react.dev/learn/react-compiler)
- [Thinking in React](https://react.dev/learn/thinking-in-react)

### Deep dives

- [You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect) — the official guide to §15.
- [Separating Events from Effects](https://react.dev/learn/separating-events-from-effects) — the guide to `useEffectEvent`.
- [You Probably Don't Need Derived State](https://legacy.reactjs.org/blog/2018/06/07/you-probably-dont-need-derived-state.html) — an older blog post, but the reasoning still applies.
- [Rules of Hooks](https://react.dev/reference/rules/rules-of-hooks)
- [React DevTools](https://react.dev/learn/react-developer-tools) — the Profiler and the React Compiler linter.

### Ecosystem

- [TanStack Query](https://tanstack.com/query) — server state.
- [TanStack Virtual](https://tanstack.com/virtual) — list virtualisation.
- [Zustand](https://zustand.docs.pmnd.rs) — minimal client-state store.
- [Redux Toolkit](https://redux-toolkit.js.org) — batteries-included state.
- [Jotai](https://jotai.org) — atom-based state.
- [React Router](https://reactrouter.com) — routing and data APIs.
- [Next.js](https://nextjs.org) — the React framework with RSC.
- [React Hook Form](https://react-hook-form.com) — performant form state.
- [Testing Library](https://testing-library.com/docs/react-testing-library/intro/) — behaviour-focused testing.

---

## Appendix A: Project Structure

A practical layout for a mid-sized React application.

```
my-app/
├── index.html
├── package.json
├── tsconfig.json
├── public/
├── src/
│   ├── main.tsx              ← createRoot(...).render(<App />)
│   ├── App.tsx               ← routes, global providers
│   ├── router.tsx
│   ├── components/           ← reusable, presentational
│   │   ├── ui/               ← Button, Input, Dialog, Select
│   │   └── layout/           ← Header, Sidebar, Page
│   ├── features/             ← domain folders (vertical slices)
│   │   ├── auth/
│   │   │   ├── api.ts
│   │   │   ├── hooks.ts
│   │   │   ├── components/
│   │   │   └── types.ts
│   │   └── cart/
│   ├── hooks/                ← shared custom hooks
│   ├── lib/                  ← fetch wrapper, query client, utils
│   ├── providers/            ← ThemeProvider, AuthProvider
│   ├── store/                ← Zustand stores (if used)
│   ├── types/                ← shared types
│   ├── styles/
│   └── test/
│       ├── setup.ts
│       └── utils.tsx
└── vite.config.ts
```

### The `lib/fetch.ts` wrapper

```ts
export class ApiError extends Error {
  constructor(
    readonly status: number,
    readonly body: unknown,
    message = `HTTP ${status}`,
  ) {
    super(message);
    this.name = 'ApiError';
  }
}

export async function apiFetch<T>(
  path: string,
  init?: RequestInit,
): Promise<T> {
  const response = await fetch(path, {
    ...init,
    headers: {
      'Content-Type': 'application/json',
      ...init?.headers,
    },
  });

  if (!response.ok) {
    throw new ApiError(response.status, await response.json().catch(() => null));
  }

  return response.json() as Promise<T>;
}
```

### A feature folder

```
features/cart/
├── api.ts            ← the server calls
├── hooks.ts          ← useCart(), useAddToCart()
├── components/       ← CartButton, CartLine
└── types.ts          ← CartItem, Cart
```

Feature folders (a.k.a. vertical slices) keep everything about a domain
together, which beats splitting by file type.

---

## Appendix B: A Typed Data Layer

A small, type-safe data layer built on TanStack Query — no global store needed
for server data.

```tsx
// features/users/api.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';

export interface User {
  id: string;
  name: string;
  email: string;
  createdAt: string;
}

export interface CreateUserInput {
  name: string;
  email: string;
}

async function fetchUsers(): Promise<User[]> {
  const response = await fetch('/api/users');
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  return response.json() as Promise<User[]>;
}

async function createUser(input: CreateUserInput): Promise<User> {
  const response = await fetch('/api/users', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(input),
  });
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  return response.json() as Promise<User>;
}

export function useUsers() {
  return useQuery({
    queryKey: ['users'],
    queryFn: fetchUsers,
    staleTime: 60_000,
  });
}

export function useCreateUser() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: createUser,
    onSuccess: () => {
      void queryClient.invalidateQueries({ queryKey: ['users'] });
    },
  });
}
```

```tsx
// features/users/components/UserList.tsx
import { useUsers } from '../api';

export function UserList() {
  const { data: users, isPending, error } = useUsers();

  if (isPending) return <p>Loading…</p>;
  if (error) return <p role="alert">Could not load users.</p>;

  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

```tsx
// features/users/components/CreateUserForm.tsx
import { useActionState } from 'react';
import { useCreateUser } from '../api';
import type { CreateUserInput } from '../api';

const initialState: { error: string | null } = { error: null };

export function CreateUserForm() {
  const createUser = useCreateUser();
  const [state, formAction, isPending] = useActionState(
    async (_prev: typeof initialState, formData: FormData) => {
      const input: CreateUserInput = {
        name: String(formData.get('name') ?? ''),
        email: String(formData.get('email') ?? ''),
      };

      try {
        await createUser.mutateAsync(input);
        return { error: null };
      } catch (error) {
        return { error: error instanceof Error ? error.message : 'Unknown error' };
      }
    },
    initialState,
  );

  return (
    <form action={formAction}>
      <label htmlFor="name">Name</label>
      <input id="name" name="name" required />

      <label htmlFor="email">Email</label>
      <input id="email" name="email" type="email" required />

      <button disabled={isPending}>{isPending ? 'Creating…' : 'Create'}</button>

      {state.error && <p role="alert">{state.error}</p>}
    </form>
  );
}
```

---

## Appendix C: Testing Patterns Cookbook

### Testing a hook with `renderHook`

```jsx
import { renderHook, act, waitFor } from '@testing-library/react';
import { describe, expect, it } from 'vitest';
import { useCounter } from './useCounter';

describe('useCounter', () => {
  it('increments', () => {
    const { result } = renderHook(() => useCounter());

    expect(result.current.count).toBe(0);

    act(() => {
      result.current.increment();
    });

    expect(result.current.count).toBe(1);
  });
});
```

### Testing a component with a provider

```jsx
import { render, screen } from '@testing-library/react';
import { ThemeProvider } from '../providers/ThemeProvider';

function renderWithTheme(ui) {
  return render(<ThemeProvider>{ui}</ThemeProvider>);
}

it('applies the dark theme', () => {
  renderWithTheme(<ThemedButton label="Save" />);
  expect(screen.getByRole('button', { name: 'Save' })).toHaveClass('btn--dark');
});
```

### Testing an error boundary

```jsx
import { render, screen } from '@testing-library/react';
import { expect, it, vi } from 'vitest';
import { ErrorBoundary } from './ErrorBoundary';

function Boom(): never {
  throw new Error('boom');
}

it('shows the fallback', () => {
  vi.spyOn(console, 'error').mockImplementation(() => {});

  render(
    <ErrorBoundary fallback={<p>Something went wrong.</p>}>
      <Boom />
    </ErrorBoundary>,
  );

  expect(screen.getByText('Something went wrong.')).toBeInTheDocument();
});
```

### Testing keyboard interaction

```jsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { expect, it, vi } from 'vitest';

it('submits on Enter', async () => {
  const user = userEvent.setup();
  const onSubmit = vi.fn();
  render(<SearchForm onSubmit={onSubmit} />);

  await user.type(screen.getByRole('searchbox'), 'hello{Enter}');

  expect(onSubmit).toHaveBeenCalledWith('hello');
});
```

### Testing that something is *not* there

```jsx
expect(screen.queryByRole('alert')).not.toBeInTheDocument();
```

### Snapshot testing — use sparingly

```jsx
expect(container).toMatchSnapshot();
```

Snapshots are useful for large, stable markup. They are a poor choice for
anything interactive — a snapshot cannot tell you that the button still works.

---

*End of the React guide. Next: `guides/Nodejs.md`.*
