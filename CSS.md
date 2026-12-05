# The Complete CSS Guide

> From the cascade to container queries — modern, performant, maintainable CSS with real examples.

---

## Table of Contents

1. [What CSS Is](#1-what-css-is)
2. [Setting Up Your Environment](#2-setting-up-your-environment)
3. [Anatomy of a Stylesheet](#3-anatomy-of-a-stylesheet)
4. [The Cascade](#4-the-cascade)
5. [Specificity](#5-specificity)
6. [Cascade Layers](#6-cascade-layers)
7. [Inheritance](#7-inheritance)
8. [The Box Model](#8-the-box-model)
9. [Sizing](#9-sizing)
10. [Units](#10-units)
11. [Colors](#11-colors)
12. [Selectors](#12-selectors)
13. [Typography](#13-typography)
14. [Backgrounds, Borders & Shadows](#14-backgrounds-borders--shadows)
15. [Lists, Tables & Forms](#15-lists-tables--forms)
16. [The Layout Algorithms](#16-the-layout-algorithms)
17. [Positioning](#17-positioning)
18. [Flexbox](#18-flexbox)
19. [Grid](#19-grid)
20. [Container Queries](#20-container-queries)
21. [Responsive Design](#21-responsive-design)
22. [CSS Functions](#22-css-functions)
23. [Custom Properties & Theming](#23-custom-properties--theming)
24. [Transforms, Transitions & Animations](#24-transforms-transitions--animations)
25. [Scroll-Driven Animations](#25-scroll-driven-animations)
26. [View Transitions](#26-view-transitions)
27. [Filters, Blending & Masks](#27-filters-blending--masks)
28. [Accessibility](#28-accessibility)
29. [Performance](#29-performance)
30. [Architecture](#30-architecture)
31. [Tooling](#31-tooling)
32. [Common Mistakes & Anti-Patterns](#32-common-mistakes--anti-patterns)
33. [Cheat Sheet](#33-cheat-sheet)
34. [Further Reading](#34-further-reading)

---

## 1. What CSS Is

CSS (Cascading Style Sheets) is the language that describes **how HTML should look**. It is a declarative, at-will language: you describe the desired *end state*, and the browser computes the visual result.

### 1.1 The three pillars of the language

```
SELECTORS   →  "which elements does this rule apply to?"
PROPERTIES  →  "what visual property are we setting?"
VALUES      →  "to what value?"
```

```css
.card {                 /* selector   */
  background: #1e293b; /* property  → value */
}
```

### 1.2 The core ideas

| Idea | What it means |
|---|---|
| **The cascade** | When multiple rules could apply, the cascade decides which wins — by origin, layer, specificity, and order. |
| **Inheritance** | Some properties flow down to children automatically. |
| **The box model** | Every element is a box; layout is the arrangement of boxes. |
| **Layout contexts** | Every box is laid out by a *formatting context* (block, flex, grid, inline…). |
| **Composition over collision** | Modern CSS (nesting, layers, `:where()`, container queries) reduces the need for specificity wars. |

### 1.3 CSS is not a programming language — but it increasingly is

CSS has **no variables for logic** in the traditional sense, no functions with user-defined bodies, and no loops. But it now has:

- Native nesting
- Custom properties with `@property` typing
- Math functions (`calc`, `min`, `max`, `clamp`, `round`, `mod`, `rem`)
- Container queries and style queries
- Scroll-driven animations
- View transitions

Modern CSS is a declarative system with a real type system for custom properties and a rich layout engine. The rest of this guide is a tour of it.

### 1.4 The specs

| Spec | Governs |
|---|---|
| **CSS Syntax** | How CSS is written: at-rules, declarations, values, parsing. |
| **CSS Cascading and Inheritance** | The cascade, specificity, `!important`, origin. |
| **CSS Selectors** | The selector language. |
| **CSS Box Model** | `content`, `padding`, `border`, `margin`, `box-sizing`. |
| **CSS Display / CSS Box Alignment / CSS Flexbox / CSS Grid** | The layout systems. |
| **CSS Conditional Rules** | `@media`, `@supports`, `@container`. |
| **CSS Values and Units** | Colors, lengths, `calc()`, `clamp()`. |
| **CSS Color** | `rgb()`, `hsl()`, `oklch()`, `color-mix()`, relative colors. |
| **CSS Fonts / CSS Text** | Typography. |
| **CSS Transforms / CSS Animations / CSS Scroll Animations** | Motion. |
| **CSS Nesting**, **CSS Cascade 5** (`@layer`), **CSS Scoping** (`@scope`) | Modern composition. |

All are maintained by the W3C CSS WG, and many are still evolving in the CSS Next drafts.

---

## 2. Setting Up Your Environment

### 2.1 Editor setup

**VS Code** with:
- **CSS Peek** — jump to a definition inline
- **Prettier** — consistent formatting
- **EditorConfig** — consistent whitespace
- **stylelint** — linting
- **Emmet** — abbreviation expansion for CSS too

**DevTools** are non-negotiable. The CSS panel in Chrome/Firefox/Safari shows:
- The matched rules and the cascade order
- Computed styles
- The box model diagram
- Grid/flex overlays
- Coverage analysis

### 2.2 The modern reset

Every project should start with a reset. This is a modern, opinionated one:

```css
/* Modern reset — https://github.com/tonychoq/reset-css or your own */
*,
*::before,
*::after {
  box-sizing: border-box;
}

* {
  margin: 0;
}

html {
  -webkit-text-size-adjust: 100%;
  tab-size: 4;
}

body {
  min-height: 100dvh;
  line-height: 1.5;
  -webkit-font-smoothing: antialiased;
}

img,
picture,
svg,
video,
canvas {
  display: block;
  max-width: 100%;
}

input,
button,
textarea,
select {
  font: inherit;
  color: inherit;
}

p,
h1,
h2,
h3,
h4,
h5,
h6 {
  overflow-wrap: break-word;
}

h1,
h2,
h3,
h4,
h5,
h6 {
  text-wrap: balance;
}

p {
  text-wrap: pretty;
}

#root,
#__next {
  isolation: isolate;
}

@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

### 2.3 A starter dev setup

```bash
npm create vite@latest my-project -- --template vanilla
cd my-project
npm install
npm run dev
```

Vite handles CSS with PostCSS out of the box, plus CSS Modules, PostCSS plugins, and Lightning CSS minification.

### 2.4 A `style.css` to start from

```css
:root {
  --color-bg: #ffffff;
  --color-text: #0f172a;
  --color-primary: #2563eb;
  --space-1: 0.25rem;
  --space-2: 0.5rem;
  --space-3: 1rem;
  --space-4: 1.5rem;
  --radius: 0.5rem;
  --font-sans: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
}

body {
  font-family: var(--font-sans);
  color: var(--color-text);
  background: var(--color-bg);
}
```

---

## 3. Anatomy of a Stylesheet

### 3.1 Rules, declarations, at-rules

```css
/* Comment */

/* A style rule */
.selector {
  property: value;
  property: value;
}

/* An at-rule */
@media (width >= 48rem) {
  .selector { color: red; }
}

@import url("other.css");
@charset "utf-8";
@layer base, components, utilities;
```

### 3.2 Declaration syntax

```css
property: value;
property: value !important;
```

- Property names are **case-insensitive** (`COLOR` = `color`).
- Keywords, units, colour names and function names are also **case-insensitive** (`NONE` = `none`, `10PX` = `10px`). What **is** case-sensitive: custom property names (`--Brand` ≠ `--brand`), author-defined names (`@keyframes`, `@container`, `@layer`, counters, grid areas), most URLs, and class/id selectors.
- A declaration without a value is invalid and dropped.
- A declaration with an unknown property is dropped.
- A declaration with an invalid *value* is dropped — **only that declaration**, not the whole rule.

```css
.card {
  color: red;
  colr: blue;     /* dropped — unknown property */
  color: 12px;    /* dropped — invalid value */
  background: aqua;  /* ✅ kept */
}
```

### 3.3 Vendor prefixes

Modern CSS rarely needs prefixes. The remaining ones:

```css
.thing {
  -webkit-backdrop-filter: blur(10px);   /* Safari needs the prefix */
  backdrop-filter: blur(10px);
}

input[type='search']::-webkit-search-cancel-button {
  -webkit-appearance: none;
}
```

Use **Autoprefixer** or **Lightning CSS** (which handles prefixes automatically and correctly) rather than hand-writing them.

### 3.4 At-rules you'll use every day

```css
@media (width >= 48rem) { … }      /* conditional */
@supports (display: grid) { … }    /* feature query */
@container card (width > 300px) { … } /* container query */
@layer base, components;           /* layer ordering */
@import "reset.css";               /* import (must be first) */
@charset "utf-8";                  /* must be first */
@font-face { … }                    /* font definition */
@keyframes slide { … }              /* keyframes */
@property --angle { … }            /* typed custom property */
@page { … }                        /* print page boxes */
@font-feature-values { … }         /* font feature values */
@scope (.card) { … }               /* style scoping */
@starting-style { … }              /* entry transitions */
@view-transition { … }             /* view transition config */
@counter-style thumbs { … }        /* custom list markers */
```

### 3.5 Comments

```css
/* Single line */

/*
  Multi-line comment.
*/
```

CSS has no nesting for comments (unlike SCSS) — a `/* */` inside a `/* */` terminates the outer one.

---

## 4. The Cascade

When several declarations target the same property of the same element, the cascade picks the winner by comparing them on these criteria, in order. The first criterion that differs decides.

```
1. Origin & Importance   (transitions, !important, author / user / user-agent)
      ↓
2. Context               (shadow DOM: for normal declarations the outer page beats the component's :host styles)
      ↓
3. Element-attached      (a style="…" attribute beats any selector-based rule of the same origin)
      ↓
4. Cascade Layers        (LATER-declared layer wins; unlayered styles beat all layers)
      ↓
5. Specificity           (higher specificity wins)
      ↓
6. Scope proximity       (@scope: the rule whose scope root is closer wins)
      ↓
7. Source Order          (later declaration wins)
```

Inheritance is **not** part of the cascade: it only supplies a value when no declaration at all applies to an inherited property (§7).

### 4.1 Origins

There are three core origins: **user-agent** (the browser's default stylesheet), **user** (the reader's own stylesheet or settings), and **author** (your CSS). From highest priority to lowest:

1. Transitions (a running transition overrides everything)
2. User-agent `!important`
3. User `!important`
4. Author `!important`
5. Animations (`@keyframes` values)
6. Author normal
7. User normal
8. User-agent normal

Notice that `!important` **inverts** the origin order: normally author beats user beats browser, but among important declarations browser beats user beats author.

Then context, layers, specificity, scope proximity and order — **within** each origin/importance bucket.

> **Practical consequence:** a user with a custom stylesheet can always override your `!important` rules with their own `!important`, while your normal styles beat their normal styles. That's the correct design — the reader has the last word. It is also why a running animation overrides normal declarations but not `!important` ones.

### 4.2 A cascade walkthrough

```html
<p id="intro" class="lead highlight">Hello</p>
```

```css
/* 1. Browser default */
p { color: black; }

/* 2. Author, low specificity */
p { color: green; }

/* 3. Author, higher specificity */
.lead { color: blue; }

/* 4. Author, even higher */
#intro { color: purple; }

/* 5. Inline style */
<p style="color: orange">  /* wins over everything above */
```

Result: **orange** (inline styles beat all non-important author rules).

Now add:

```css
#intro { color: purple !important; }
```

Result: **purple** — `!important` beats inline style.

### 4.3 The `:where()` escape hatch

`:where()` has **zero specificity**, always. This is the modern fix for specificity wars:

```css
/* ❌ The old way: bump specificity forever */
.card .card__title .card__title { font-size: 2rem; }

/* ✅ The modern way: zero specificity base + a normal class */
.card :where(.card__title) { font-size: 2rem; }
```

```css
:where(h1, h2, h3) { margin-block: 0; }        /* specificity 0,0,0 */
:is(h1, h2, h3) { margin-block: 0; }          /* specificity 0,0,1 */
```

> **`:is()` takes the specificity of its most specific argument. `:where()` always contributes zero.**

### 4.4 `!important` — when it's acceptable

- Resetting third-party styles you can't control.
- Utility classes that must beat component styles (e.g. `.hidden { display: none !important; }`).
- Accessibility overrides you need to guarantee.

```css
.visually-hidden:not(:focus):not(:active) {
  clip-path: inset(50%);
}
```

Never use `!important` to win an argument with your own stylesheet — that's what layers are for.

---

## 5. Specificity

### 5.1 The specificity formula

Specificity is **three numbers**, compared left to right:

```
( A = ID selectors , B = class-like selectors , C = type-like selectors )
```

| Selector | Specificity | Written as |
|---|---|---|
| `#hero` | (1, 0, 0) | 100 |
| `.btn.primary` | (0, 2, 0) | 020 |
| `a:hover` | (0, 1, 1) | 011 |
| `[type="text"]` | (0, 1, 0) | 010 |
| `::before` | (0, 0, 1) | 001 |
| `p` | (0, 0, 1) | 001 |
| `:where(.a, .b)` | (0, 0, 0) | 000 |
| `:is(#a, p)` | (1, 0, 0) | 100 |

This is exactly the model in **CSS Selectors Level 4, §15 "Calculating a selector's specificity"**, which defines three components:

> - count the number of ID selectors in the selector (= A)
> - count the number of class selectors, attribute selectors, and pseudo-classes in the selector (= B)
> - count the number of type selectors and pseudo-elements in the selector (= C)
> - ignore the universal selector

> **Inline styles are not a specificity value.** A `style="…"` attribute is resolved at a *separate step* in the cascade sorting order (§4.1) — above every normal author declaration, but below any author `!important`. The four-number notation `(1,0,0,0)` you'll meet in older references (and in GeoServer's CQL/CSS dialect, where the first slot means "inline") is a teaching convention, not the CSS standard. Browsers behave the same way, so the practical rule is: inline style beats any normal author rule, and loses to any `!important` author rule.

### 5.2 What counts as what

**ID-level (A):**
- `#id`

**Class-level (B):**
- `.class`
- `[attribute]`
- `:pseudo-class` — *all* of them, including `:hover`, `:focus`, `:not()`, `:is()`, `:has()`
- `:where()` contributes **zero**

**Element-level (C):**
- `div`, `p`, `h1`
- `::before`, `::after`, `::marker`, `::selection`, `::placeholder`

Each type selector **and each pseudo-element** adds exactly `0-0-1` to the C column — a pseudo-element carries the same weight as a type selector, no more. There is **no separate "pseudo-element" slot** in the specificity tuple; the four-number model is not the CSS standard.

The universal selector `*` adds **nothing**, and the same goes for a `*` anywhere in the compound selector.

```css
*                /* (0,0,0) */
div *            /* (0,0,1) — only the div counts */
```

### 5.3 Specificity of the functional pseudo-classes

```css
:not(.foo)          /* (0,1,0) — takes the specificity of its argument */
:not(#foo)          /* (1,0,0) */
:is(.foo, #bar)     /* (1,0,0) — the MOST specific argument */
:where(.foo, #bar)  /* (0,0,0) — always zero */
:has(.foo)          /* (0,1,0) — most specific argument */
:has(#foo)          /* (1,0,0) */
```

Two details that trip people up:

- **The argument is evaluated as a complete selector**, so `:not(em, strong#foo)` is **(1,0,1)** — the specificity of `strong#foo`, not of whichever argument happened to match.
- **The most specific argument wins, not the matching one.** `:is(em, #foo)` is **(1,0,0)** even when it matches a plain `<em>`.

This is why `:is()` and `:not()` are "dangerous" in a specificity sense and `:where()` is safe.

### 5.4 Specificity is not a number — it's a tuple

A common misconception: `0,1,0` is "10" and `0,0,10` is "10". They're not equal.

```css
/* (0,1,0) beats (0,0,10) — ten elements lose to one class */
.card { color: red; }
h1 h2 h3 h4 h5 h6 h7 h8 h9 h10 { color: blue; }
```

### 5.5 The specificity war and how to end it

```css
/* ❌ The war */
.card { color: black; }
.card.active { color: blue; }
.card.active.is-open { color: green; }
.page .card.active.is-open { color: red; }
```

**Better approaches, in order of preference:**

1. **Cascade layers** (§6) — order by intent, not specificity.
2. **`:where()`** for zero-specificity base styles.
3. **CSS nesting** with `&` — same specificity as the parent unless `&` appears.
4. **CSS Modules** — scope class names, eliminating collisions entirely.

```css
/* ✅ Layer-based: order is declared up front */
@layer reset, base, components, utilities;

@layer components {
  .card { color: black; }
  .card.is-open { color: green; }
}

@layer utilities {
  .text-red { color: red; }   /* always wins over components */
}
```

---

## 6. Cascade Layers

`@layer` lets you declare **priority bands**. Within a layer, specificity still applies — but a rule in a **later** layer always beats a rule in an earlier layer, regardless of specificity.

### 6.1 Declaring layer order

```css
/* Order matters! The FIRST declared layer has the LOWEST priority. */
@layer reset, base, components, utilities;
```

```css
@layer base {
  body { font-family: system-ui; }
}

@layer components {
  .card { padding: 1rem; }
  .card.is-highlighted { background: yellow; }
}

@layer utilities {
  .card { background: red; }  /* wins — later layer */
}
```

### 6.2 Anonymous layers

```css
@layer { .unlayered { color: red; } }   /* anonymous layer */
```

Anonymous layers are appended **after** all named layers declared before them. Multiple anonymous layers are ordered by appearance.

### 6.3 Layer order and unlayered styles

**Unlayered styles beat all layered styles** (for normal declarations). This is crucial: if your third-party CSS isn't in a layer, your layered styles lose to it.

```css
/* 1. Declare the complete order ONCE, first. A layer's position is fixed
      the first time its name appears, so do this before anything else. */
@layer base, third-party, components, utilities;

/* 2. Bring third-party CSS under control by importing it INTO a layer.
      (@import must come before any other rules except @charset and @layer statements.) */
@import "library.css" layer(third-party);
```

### 6.4 Nested layers

```css
@layer components {
  @layer cards, buttons;
}
```

The full order is: `components.cards`, `components.buttons`, `components`.

### 6.5 `!important` reverses layer order

This is the one genuinely surprising rule:

> For `!important` declarations the layer order is **reversed**: **earlier** layers win, and every layer beats unlayered `!important` styles.

```css
@layer a, b;

@layer a { .x { color: red !important; } }    /* red wins — the EARLIER layer */
@layer b { .x { color: blue !important; } }
```

The logic: `!important` means "this must not be overridden". A low-priority layer such as `reset` uses it to protect a declaration from the higher layers that would normally win.

### 6.6 `revert-layer`

```css
/* Undo a declaration back to what the previous layer would give */
.thing {
  color: red;
  color: revert-layer;   /* → falls back to the next-lower layer's value */
}
```

### 6.7 A practical layer architecture

```css
@layer reset, tokens, base, layout, components, utilities;

@import "reset.css" layer(reset);
@import "tokens.css" layer(tokens);

@layer base {
  html { color-scheme: light dark; }
  body { font-family: var(--font-sans); }
}

@layer components {
  .btn { /* … */ }
  .card { /* … */ }
}

@layer utilities {
  .sr-only { /* … */ }
  .hidden { display: none !important; }
}
```

This structure is the backbone of modern CSS architecture. It replaces the old "specificity ladder" with an explicit, readable priority order.

---

## 7. Inheritance

### 7.1 Which properties inherit

**Inherited by default** (a partial list):

```
color, font, font-family, font-size, font-style, font-weight, font-variant,
line-height, letter-spacing, word-spacing, text-align, text-indent, text-transform,
text-shadow, visibility, white-space, word-break, overflow-wrap,
list-style, list-style-type, list-style-position,
cursor, direction, quotes, tab-size, border-collapse, border-spacing,
caret-color, accent-color, color-scheme,
--* (all custom properties)
```

`text-decoration` and its longhands (`-line`, `-color`, `-thickness`) are **not** inherited — an underline is *drawn through* descendants rather than inherited by them, which is why `text-decoration: none` on a child cannot remove a parent's underline.

**Not inherited by default:**

```
margin, padding, border, background, width, height, display, position,
top/right/bottom/left, transform, opacity, overflow, z-index,
flex, grid, align-items, justify-content, box-shadow, filter
```

### 7.2 The universal inheritance keywords

```css
p {
  color: inherit;      /* take the parent's computed value */
  margin: initial;     /* the property's initial value (browser default) */
  margin: unset;       /* inherit if inherited, else initial */
  margin: revert;      /* the user-agent/user origin value, ignoring author styles */
  margin: revert-layer;/* the next lower layer's value */
}

* {
  all: unset;          /* reset every property to inherit-or-initial */
}

* {
  all: revert;         /* restore browser defaults for everything */
}
```

| Keyword | Use it for |
|---|---|
| `inherit` | Forcing a child to match the parent |
| `initial` | Resetting to the spec's initial value |
| `unset` | The safe default reset (`inherit` or `initial` as appropriate) |
| `revert` | Opting out of author styles entirely (user styles win) |
| `revert-layer` | Falling back to the previous cascade layer |

### 7.3 `all: unset` vs `all: revert`

```css
/* A link that should look exactly like its surroundings */
.link {
  all: unset;
  color: var(--color-primary);
  cursor: pointer;
  text-decoration: underline;
}
```

`all: unset` resets every property (except `direction` and `unicode-bidi`): inherited properties go back to **inheriting** from the parent — so `font`, `color` and `line-height` do match the surroundings — and non-inherited ones go back to their spec **initial** value. That second part is the catch: you also throw away the browser's default stylesheet, including `display` (a `<div>` becomes `inline`), `cursor`, and the **focus outline**. Put back what you need, and always restore a visible `:focus-visible` style.

`all: revert` is gentler: it rolls back only *your* (author) styles and keeps the browser defaults — usually what you want when "resetting" a component. `all: revert-layer` rolls back to the previous cascade layer.

### 7.4 Forcing inheritance in a component

```css
.card {
  font-family: var(--font-sans);
  font-size: 1rem;
  line-height: 1.5;
  color: var(--color-text);
}

/* Children inherit all of it */
.card a          { color: inherit; text-decoration-thickness: 1px; }
.card button     { font: inherit; }
.card input      { font: inherit; }
```

This is the foundation of the "component owns its typography" pattern — much better than fighting inherited styles from ancestors.

---

## 8. The Box Model

Every element is a rectangular box with four concentric layers:

```
┌─────────────────────────────────────┐
│  margin                             │  ← outside the border, pushes siblings
│  ┌───────────────────────────────┐  │
│  │  border                       │  │  ← the element's edge
│  │  ┌─────────────────────────┐  │  │
│  │  │  padding                │  │  │  ← space between content and border
│  │  │  ┌───────────────────┐  │  │  │
│  │  │  │  content          │  │  │  │  ← width/height apply here
│  │  │  └───────────────────┘  │  │  │
│  │  └─────────────────────────┘  │  │
│  └───────────────────────────────┘  │
└─────────────────────────────────────┘
```

### 8.1 `box-sizing`

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}
```

| Value | `width: 100px` + `padding: 10px` + `border: 2px` means |
|---|---|
| `content-box` (default) | Total width = 100 + 20 + 4 = **124px** |
| `border-box` | Total width = **100px** (padding and border are inside) |

`border-box` is the modern default because it makes "set the width, add padding" intuitive. Always apply it globally.

### 8.2 Sizing rules under `border-box`

With `box-sizing: border-box`:
- `width` includes padding and border.
- `height` includes padding and border.
- `min-width`/`max-width` and `min-height`/`max-height` follow the same box — they include padding and border too.
- Margins are never included.

### 8.3 Margin collapsing

Vertical margins between **block-level siblings** collapse into one:

```css
p { margin: 1rem 0; }
/* The gap between two paragraphs is 1rem, not 2rem */
```

Collapsing also happens between a parent's `margin-top` and its first child's `margin-top` (if there's no padding/border/inline content between them).

**Margins do NOT collapse:**
- Between flex items
- Between grid items
- Between a parent and a child when the parent has `overflow` other than `visible`, or a `border`/`padding`
- Horizontally (left/right margins never collapse)
- Inside a container with `display: flex` or `display: grid`

**Preventing collapse:**

```css
/* The modern fix: flow-root creates a new block formatting context */
.wrapper { display: flow-root; }

/* Or: overflow: hidden (but that clips) */
.wrapper { overflow: auto; }
```

### 8.4 The four-box sizing helpers

```css
/* Content */
width: 200px;
height: 100px;

/* Padding and border are inside */
box-sizing: border-box;

/* Intrinsic sizing */
min-width: 0;
max-width: 60ch;
min-height: 100dvh;

/* Aspect ratio */
aspect-ratio: 16 / 9;
```

### 8.5 `min-width: auto` — the flexbox trap

Flex items have `min-width: auto` by default, meaning they **won't shrink below their content size**. This is the classic "flexbox won't shrink" bug:

```css
/* ❌ The text won't shrink, causing overflow */
.flex-row { display: flex; }
.flex-row > * { flex: 1; }

/* ✅ */
.flex-row > * { flex: 1; min-width: 0; }    /* for flex */
.grid-item { min-width: 0; }                /* for grid */
```

---

## 9. Sizing

### 9.1 Width and height

```css
.element {
  width: 300px;
  height: 200px;

  width: 50%;
  height: 100dvh;

  width: max-content;    /* as wide as the content */
  width: min-content;    /* as narrow as possible */
  width: fit-content;    /* min(max-content, available) */
  width: stretch;        /* fill the grid area (grid items only) */
}
```

### 9.2 `max-*` and `min-*`

```css
.responsive-image {
  max-width: 100%;
  height: auto;      /* preserves the aspect ratio */
}
```

### 9.3 `aspect-ratio`

```css
.thumb {
  width: 100%;
  aspect-ratio: 16 / 9;
  object-fit: cover;
}

.square { aspect-ratio: 1; }

/* Ratio can be overridden when there isn't enough space */
.card { aspect-ratio: 16 / 9; }
@media (width < 30rem) { .card { aspect-ratio: 4 / 3; } }
```

```css
/* The aspect-ratio box is affected by box-sizing */
.badge {
  aspect-ratio: 1;
  border-radius: 50%;
  border: 2px solid;   /* with content-box, the box grows past 1:1 */
}
```

### 9.4 `min()` / `max()` / `fit-content()`

```css
/* Fluid width, clamped between two bounds */
.container {
  width: min(100% - 2rem, 75rem);
  margin-inline: auto;
}

/* A card that's never wider than its content, but shrinks when needed */
.card {
  width: fit-content;
  max-width: 100%;
}

/* A grid track */
.grid {
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 20rem), 1fr));
}
```

### 9.5 Absolute positioning

```css
.tooltip {
  position: absolute;
  inset: 0;             /* top/right/bottom/left: 0 */
  /* or */
  inset: 1rem auto auto 1rem;
}
```

### 9.6 Sizing in the box model — `padding` vs `margin`

```css
/* Padding is inside the border — the element grows */
.card { padding: 2rem; }

/* Margin is outside — it pushes siblings apart */
.card { margin: 2rem; }
```

### 9.7 `box-sizing` and `width` on replaced elements

```html
<img src="photo.jpg" alt="" width="800" height="450" />
```

```css
img {
  max-width: 100%;
  height: auto;   /* needed to preserve the aspect ratio */
}
```

The HTML `width`/`height` attributes set the **intrinsic size** and the aspect ratio; CSS can override them.

---

## 10. Units

### 10.1 Absolute units

| Unit | Meaning |
|---|---|
| `px` | CSS pixel (1/96 inch) |
| `cm`, `mm`, `q` | Physical lengths (rarely used on screen) |
| `in` | Inches |
| `pt` | Points (1/72 inch) |
| `pc` | Picas (12pt) |
| `px` | Reference pixel |

### 10.2 Font-relative units

| Unit | Relative to | Typical use |
|---|---|---|
| `em` | The element's own `font-size` | Padding, gaps (scales with the element) |
| `rem` | The **root** `font-size` | Type scale, global spacing |
| `ch` | The width of `0` in the font | Line length (`max-width: 65ch`) |
| `ex` | The height of `x` | Rare |
| `lh` | The line-height | Aligning to the baseline grid |
| `rcap` | The cap height | Vertical rhythm |
| `ic` | The width of `0` in the fallback font | Rare |

```css
body { font-size: 100%; }        /* 16px default */
h1 { font-size: 2.5rem; }        /* scales with the user's root font size */
p  { font-size: 1rem; }

.card { padding: 1.5em; }        /* scales with .card's font-size */
```

> **`rem` respects the user's browser font-size setting; `px` does not.** This is why `rem` is the accessible choice for body text and most spacing. Setting `html { font-size: 62.5%; }` to make `1rem = 10px` is a common but harmful hack — it breaks users who set a larger default font size.

### 10.3 Viewport units

| Unit | Meaning |
|---|---|
| `vw` | 1% of the viewport width |
| `vh` | 1% of the viewport height |
| `vmin` | The smaller of `vw` / `vh` |
| `vmax` | The larger of `vw` / `vh` |
| `svw`, `svh` | The **small** viewport: browser toolbars fully **shown**, so the smallest visible area |
| `lvw`, `lvh` | The **large** viewport: toolbars fully **retracted**, so the largest visible area (what `vh` usually equals on mobile) |
| `dvw`, `dvh` | The **dynamic** viewport (changes as toolbars hide/show) |
| `vi`, `vb` | Inline / block axis of the viewport |
| `svmin`, `lvmin`, `dvmin` | Combined variants |

```css
/* Full-height app shell that always matches the visible area. dvh updates as
   toolbars slide in and out; use svh instead if that resizing is distracting. */
.app {
  min-height: 100dvh;
  display: grid;
  grid-template-rows: auto 1fr auto;
}

/* Safe areas for notched devices */
.footer {
  padding-bottom: max(1rem, env(safe-area-inset-bottom));
}
```

### 10.4 Container query units

```css
.card-container { container-type: inline-size; }

.card-title {
  font-size: clamp(1rem, 5cqi, 2rem);
}
```

| Unit | Relative to |
|---|---|
| `cqw` | Container inline size (width) |
| `cqh` | Container block size (height) |
| `cqi` | Container inline size (inline axis) |
| `cqb` | Container block size (block axis) |
| `cqmin` | The smaller of `cqi` / `cqb` |
| `cqmax` | The larger of `cqi` / `cqb` |

### 10.5 Percentage rules

| Property | Percentage refers to |
|---|---|
| `width` | The containing block's **content** width |
| `height` | The containing block's **content** height (or the containing block if it's not explicitly sized — then `auto`) |
| `padding` / `margin` (all four sides) | The containing block's **inline size** — its width in horizontal writing modes. Yes, top and bottom too. |
| `top` / `bottom` | The containing block's **height** |
| `left` / `right` | The containing block's **width** |
| `transform` | The element's own border box |
| `background-position` | The positioning area minus the image size |
| `font-size` | The **parent's** font-size |
| `line-height` | The element's own font-size |

> **The classic gotcha:** `padding-top: 10%` is relative to the **width**, not the height. For aspect-ratio boxes, use `aspect-ratio` instead of percentage padding hacks.

### 10.6 The one-value/one-value rule

```css
padding: 1rem;        /* all four sides */
padding: 1rem 2rem;    /* block | inline */
padding: 1rem 2rem 3rem;         /* top | inline | bottom */
padding: 1rem 2rem 3rem 4rem;    /* top | right | bottom | left */
```

The same shorthand pattern applies to `margin`, `border`, `inset`, `gap`, `place-items`, `place-content`, `overflow`, and `border-radius`.

---

## 11. Colors

### 11.1 The colour syntaxes

```css
color: #1e293b;                                    /* Hex (4, 8 digits) */
color: #abc;                                       /* 3-digit shorthand */
color: #1e293bcc;                                  /* 8-digit: with alpha */
color: rgb(30 41 59);                              /* Legacy syntax */
color: rgb(30 41 59 / 0.8);                        /* Modern syntax with slash alpha */
color: hsl(220 39% 18%);                           /* Legacy */
color: hsl(220 39% 18% / 80%);                     /* Modern */
color: oklch(0.28 0.05 260);                       /* OKLCH — perceptual */
color: oklab(0.28 -0.02 -0.05);
color: lch(28% 30 260);
color: lab(28% 20 260);
color: color(srgb 0.12 0.16 0.23);                 /* Color 4 */
color: light-dark(#1e293b, #e2e8f0);              /* Auto light/dark */
```

### 11.2 Hex with alpha

```css
/* 8-digit hex: #RRGGBBAA */
background: #3b82f680;

/* 4-digit hex: #RGBA */
background: #3b8f80;

/* Percentage alpha */
background: rgb(59 130 246 / 40%);
```

### 11.3 Why OKLCH is better

HSL is **not perceptually uniform**: `hsl(60 100% 50%)` (yellow) looks much brighter than `hsl(240 100% 50%)` (blue), even though both are "100% lightness, 50%".

OKLCH is designed around human perception:

```css
/* Same L, same C, different hue → same perceived lightness */
color: oklch(0.7 0.15 30);    /* warm */
color: oklch(0.7 0.15 250);   /* cool — looks equally bright */
```

**The three channels:**
- **L** (lightness): 0 (black) → 1 (white)
- **C** (chroma): 0 (grey) → ~0.4 (most saturated in sRGB)
- **H** (hue): 0–360

### 11.4 Generating an OKLCH palette

```css
:root {
  --blue-500: oklch(0.62 0.19 255);
  --blue-600: oklch(0.55 0.20 255);
  --blue-700: oklch(0.48 0.20 255);
}
```

Or with `color-mix()`:

```css
.button {
  background: var(--blue-600);
  background: color-mix(in oklab, var(--blue-600) 80%, white);
}
```

### 11.5 `color-mix()`

```css
/* Mix two colors */
color: color-mix(in srgb, red 50%, blue);
color: color-mix(in oklab, red 30%, transparent);  /* transparency-aware */

/* Mix with a percentage for one color only */
color: color-mix(in srgb, var(--brand) 80%, var(--text));
```

The first argument is the interpolation space: `srgb`, `srgb-linear`, `display-p3`, `rec2020`, `a98-rgb`, `prophoto-rgb`, `lab`, `oklab`, `lch`, `oklch`, `hsl`, `hwb`, `xyz`.

> **Use `in oklab`** (or `in oklch`) by default — it produces perceptually even gradients without the "muddy middle" that `srgb` gives you.

### 11.6 Relative color syntax

```css
/* Derive from another color */
.card {
  --base: oklch(0.62 0.19 255);
  background: var(--base);
}

.card:hover {
  background: oklch(from var(--base) calc(l * 0.9) c h);
  /*                    ↑ lightness  ↑ chroma ↑ hue */
}

.card--light {
  background: oklch(from var(--base) 0.85 c h);
}

/* Adjust the alpha channel */
.card--faded {
  background: oklch(from var(--base) l c h / 50%);
}

/* Mix channels from two colors */
.card--accent {
  border-color: oklch(from var(--base) l c h);
}
```

This is enormously useful for generating hover/active states from a single token.

### 11.7 `currentColor`

```css
.button {
  color: rebeccapurple;
  border: 1px solid currentColor;
}
```

`currentColor` = the computed `color` of the element. Essential for inline SVG icons.

### 11.8 The system colour palette

```css
.button {
  background: ButtonFace;
  color: ButtonText;
  border: 1px solid ButtonBorder;
}

.text { color: CanvasText; background: Canvas; }
.link { color: LinkText; }
.placeholder { color: GrayText; }
```

System colours automatically adapt to the user's theme and to forced-colors mode.

### 11.9 `color-scheme`

```css
:root {
  color-scheme: light dark;   /* tell the UA both are supported */
}
```

This makes scrollbars, form controls, and the canvas background follow the user's theme — and is a prerequisite for `light-dark()`.

### 11.10 `light-dark()`

```css
:root {
  color-scheme: light dark;
  --bg: light-dark(#ffffff, #0f172a);
  --text: light-dark(#0f172a, #e2e8f0);
}

body {
  background: var(--bg);
  color: var(--text);
}
```

### 11.11 Colour contrast in practice

```css
/* ✅ 14.6:1 — passes AAA */
color: #1e293b;
background: #ffffff;

/* ✅ 4.8:1 — passes AA for normal text (needs 4.5:1) */
color: #64748b;
background: #ffffff;

/* ❌ 2.5:1 — fails AA */
color: #a3a3a3;
background: #ffffff;
```

Use the WCAG formula to check relative luminance, or just test with a tool.

## 12. Selectors

### 12.1 The universal selector

```css
* { box-sizing: border-box; }
*::before, *::after { box-sizing: border-box; }
```

`::before` and `::after` are **not** inherited from `*` — you must select them explicitly.

### 12.2 Type selectors

```css
p { color: black; }
h1, h2, h3 { font-weight: 700; }
input[type='text'] { /* … */ }
```

### 12.3 Class selectors

```css
.card { /* … */ }
.card.is-open { /* … */ }
.card--featured { /* … */ }
```

### 12.4 ID selectors

```css
#app { /* … */ }
```

Use IDs for JavaScript hooks and fragment targets, not for styling — an ID has specificity (1,0,0) and can't be reused.

### 12.5 Attribute selectors

```css
a[href] { /* any link with href */ }
a[href^='https:'] { /* external */ }
a[href^='/'] { /* root-relative */ }
a[href$='.pdf'] { /* PDF */ }
a[href*='example'] { /* contains */ }
input[type='checkbox'] { /* exact match */ }
input[type='checkbox' i] { /* case-insensitive flag */ }
[disabled] { /* presence */ }
[aria-expanded='true'] { /* state */ }
```

| Operator | Matches |
|---|---|
| `[attr]` | Contains the attribute |
| `[attr=val]` | Exactly `val` |
| `[attr~=val]` | Whitespace-separated word list contains `val` |
| `[attr\|=val]` | Exactly `val` or starts with `val-` |
| `[attr^=val]` | Starts with `val` |
| `[attr$=val]` | Ends with `val` |
| `[attr*=val]` | Contains `val` |

### 12.6 Combinators

```css
/* Descendant (space) — any ancestor depth */
.card p { /* … */ }

/* Child (>) — direct parent only */
.card > p { /* … */ }

/* Adjacent sibling (+) — immediately after */
h2 + p { /* … */ }

/* General sibling (~) — any later sibling */
h2 ~ p { /* … */ }
```

### 12.7 Pseudo-classes — user-action state

```css
a:hover { }
a:active { }
a:focus { }
a:focus-visible { }   /* keyboard focus only — prefer this */
a:visited { }
a:link { }
a:target { }         /* the URL fragment target */
a:any-link { }      /* :link or :visited */
```

### 12.8 Pseudo-classes — structural

```css
li:first-child { }
li:last-child { }
li:nth-child(2n) { }         /* even */
li:nth-child(2n + 1) { }    /* odd */
li:nth-of-type(2) { }       /* same element type */
p:only-child { }
p:only-of-type { }
p:empty { }                 /* no children, including text */
tr:nth-child(odd) { }
```

**`:nth-child()` syntax:** `an+b`
- `2n` → 2, 4, 6 …
- `2n+1` → 1, 3, 5 …
- `-n+3` → the first 3
- `3` → exactly the 3rd

```css
/* "of S" — filter by a selector */
li:nth-child(2 of .featured) { }
```

### 12.9 Pseudo-classes — form state

```css
input:enabled { }
input:disabled { }
input:read-only { }
input:read-write { }
input:placeholder-shown { }
input:checked { }
input:indeterminate { }
input:required { }
input:optional { }
input:valid { }
input:invalid { }
input:in-range { }
input:out-of-range { }
input:autofill { }
input:user-valid { }      /* validated after interaction */
input:user-invalid { }    /* ✅ use this for error styling */
```

### 12.10 Pseudo-classes — the logical ones

```css
:root { }             /* the <html> element */
:host { }             /* inside a shadow root */
:host-context(.dark) { }
:scope { }            /* the reference element in :has()/:is() */
```

### 12.11 `:is()` — matching any of a list

```css
:is(h1, h2, h3, h4) {
  font-size: clamp(1.25rem, 2vw, 2rem);
  text-wrap: balance;
}
```

Specificity = the **most specific** argument. Great for tightening a base rule:

```css
:where(h1, h2, h3, h4) { margin: 0; }   /* (0,0,0) — easy to override later */
```

### 12.12 `:where()` — zero specificity

```css
/* Every descendant of .app is unstyled by default */
.app :where(a, button) {
  color: inherit;
  text-decoration: none;
}

/* Project-wide element defaults */
:where(body, h1, h2, p) {
  margin-block: 0;
}
```

`:where()` is the single most valuable tool for avoiding specificity wars.

### 12.13 `:not()` — matching everything except

```css
/* Don't style disabled buttons */
button:not(:disabled) { cursor: pointer; }

/* Multiple selectors in :not() (Selectors Level 4) */
div:not(.a, .b) { }

/* "Of S" syntax */
li:not(:nth-child(2n + 1)) { }
```

### 12.14 `:has()` — the "parent" selector

`:has()` matches an element **if it has a descendant/sibling that matches the argument**.

```css
/* Style a parent that contains a specific child */
.card:has(img) { padding: 0; }
.card:has(.badge) { border-color: gold; }

/* Form state styling based on the parent's contents */
.form-group:has(input:invalid) { border-color: red; }
.form-group:has(input:focus-visible) { outline: 2px solid blue; }

/* Headings with links inside */
h2:has(> a) { text-decoration: underline dotted; }

/* Sibling combinator inside :has() */
.item:has(+ .item:hover) { }

/* "Of S" syntax */
li:has(> img:is(.hero, .featured)) { }
```

**`:has()` is the most powerful selector in CSS.** It enables genuinely state-driven styling that previously required JavaScript.

```css
/* The "parent state" pattern — zero JS */
.card:has(:checked) { border-color: green; }
.card:has(input:focus-visible) { box-shadow: 0 0 0 3px var(--focus-ring); }
details:has(> summary:hover) { background: var(--hover-bg); }
```

### 12.15 Pseudo-elements

```css
p::before { content: '→ '; }
p::after { content: ' ←'; }

::first-line { }
::first-letter { }
::selection { }
::placeholder { }
::marker { }
::backdrop { }
::part(button) { }
::slotted(span) { }
::view-transition-old(root) { }
::view-transition-new(root) { }
::highlight(safe) { }
::grammar-error { }
::spelling-error { }
```

Note the **double colon** for pseudo-elements (`::before`) vs the legacy single colon (` :before`). Both work; use `::`.

### 12.16 `::marker` — list markers

```css
li::marker {
  color: var(--color-primary);
  font-weight: bold;
}

ul { list-style-type: '✓  '; }        /* custom string marker */
ol { list-style-type: decimal; }
```

### 12.17 `::selection`

```css
::selection {
  background: var(--color-primary);
  color: white;
}

/* Firefox-specific */
::-moz-selection { }
```

### 12.18 `::placeholder`

```css
input::placeholder {
  color: var(--color-muted);
  opacity: 1;   /* Firefox defaults to 0.54 opacity */
}
```

### 12.19 `::part()` and `::slotted()` — shadow DOM

```css
/* Outside: style a part exposed by the component */
my-card::part(title) { font-weight: 700; }

/* Inside: style slotted content */
my-card::slotted(span) { color: red; }
```

### 12.20 Nesting

Native CSS nesting is Baseline (2023) and removes the need for Sass/Less for most projects.

```css
.card {
  padding: 1rem;
  background: white;

  & .title {
    font-weight: 700;
  }

  &.is-open {
    box-shadow: 0 0 0 1px blue;
  }

  &:hover {
    background: #f8fafc;
  }

  /* Without &, this is equivalent to & :is(...) */
  .icon { flex-shrink: 0; }

  /* Nesting a media query */
  @media (width >= 48rem) {
    padding: 2rem;
  }
}

@supports (display: grid) {
  .grid { display: grid; }
}
```

**Specificity of nesting:** the nested rule's specificity is that of its parent, *plus* the nested part. `&` contributes the parent's specificity.

```css
/* This rule has specificity (0,2,0) */
.card {
  &.is-open { }
}
```

Using `&` is optional at the start of a nested selector, but **required** when you're appending a suffix (`.card &`).

### 12.21 `@scope` — explicit scoping

`@scope` is Baseline since December 2025 (Chrome 118+, Safari 17.4+, Firefox 146+). Use `@supports at-rule(@scope)` or plain nesting as a fallback for older browsers.

```css
@scope (.card) {
  :scope { border: 1px solid var(--card-border); }   /* the .card itself */
  p { color: var(--card-text); }
  a { color: var(--card-link); }
}

/* "Donut" scope: from .card down to — but not including — .card__content.
   Markup slotted into the content area keeps its own styles. */
@scope (.card) to (.card__content) {
  img { border-radius: 0.5rem; }
}

/* Scoping to a limited subtree */
@scope (.sidebar) to (.content) {
  a { color: blue; }
}
```

Scoped rules add no specificity for the scope root, and when two scopes both match, the one whose root is **closer** to the element wins ("scope proximity", §4).

### 12.22 `:focus-visible` — the right focus style

```css
/* Only show the ring for keyboard users */
:focus-visible {
  outline: 2px solid var(--color-primary);
  outline-offset: 2px;
}

/* Older browser fallback */
:focus:not(:focus-visible) {
  outline: none;
}
```

### 12.23 `:user-invalid` — error styling without shouting

```css
/* ❌ Red on page load, before the user has done anything */
input:invalid { border-color: red; }

/* ✅ Only after the user has interacted and failed */
input:user-invalid { border-color: red; }
```

---

## 13. Typography

### 13.1 The font stack

```css
body {
  font-family: system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
}
```

```css
:root {
  --font-sans: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
  --font-serif: Georgia, Cambria, "Times New Roman", serif;
  --font-mono: ui-monospace, SFMono-Regular, "SF Mono", Menlo, Consolas, monospace;
}
```

**Always include a generic family last** (`sans-serif`, `serif`, `monospace`) as the ultimate fallback.

### 13.2 The system font stack

```css
font-family: system-ui;
```

One keyword that gives you the OS's native UI font — the fastest-loading, most native-feeling option (no network request, no FOUT). Modern default.

### 13.3 Font shorthand

```css
font: italic small-caps bold condensed 16px/1.5 "Helvetica Neue", sans-serif;
```

Order: `style variant weight stretch size/line-height family`.

> **The `font` shorthand resets everything it doesn't set** — including `font-size-adjust`, `line-height` (to the size's default), and `font-feature-settings`. Use longhands in components.

### 13.4 The longhands

```css
p {
  font-family: var(--font-sans);
  font-size: 1rem;
  font-weight: 400;
  font-style: normal;
  font-stretch: 100%;
  font-variant-numeric: tabular-nums;
  font-optical-sizing: auto;
  line-height: 1.6;
  letter-spacing: 0.01em;
  word-spacing: 0;
  font-feature-settings: "liga" 1, "kern" 1;
  font-variant-ligatures: common-ligatures contextual;
  font-kerning: normal;
  font-synthesis: none;
  text-rendering: optimizeLegibility;
}
```

### 13.5 Line height

```css
/* Unitless — best for body text: scales with the font size */
p { line-height: 1.6; }

/* Fixed — useful when you need exact vertical rhythm */
h1 { line-height: 1.2; }
```

> **Always use a unitless `line-height`.** A unitless value is inherited as a *ratio* and recomputed per element, so nested text sizes stay proportional. A fixed `line-height: 24px` is inherited literally and breaks nesting.

### 13.6 Letter spacing and word spacing

```css
/* Uppercase text needs LOOSER tracking (a little extra letter-spacing) */
h1 {
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

/* Display type can go tighter */
.display { letter-spacing: -0.02em; }
```

**Never** use negative letter-spacing on small text — it hurts legibility.

### 13.7 Text wrapping

```css
h1, h2, h3 {
  text-wrap: balance;   /* evens out the lines of a heading */
}

p {
  text-wrap: pretty;    /* avoids orphans (a single word on the last line) */
}
```

`balance` is capped at ~6 lines by the browser; `pretty` works at any length.

### 13.8 Line length

```css
.article {
  max-width: 65ch;   /* 65–75 characters per line is the readable range */
}
```

The `ch` unit is the width of `0` in the current font — a good approximation of average character width.

### 13.9 `font-size` and the fluid type scale

```css
h1 {
  font-size: clamp(2rem, 1.5rem + 2.5vw, 3.5rem);
}
```

`clamp(min, preferred, max)` — the middle value is fluid, clamped between the bounds.

### 13.10 `rem` vs `em` in type scales

```css
/* em — relative to the parent's font size */
.card h3 { font-size: 1.2em; }

/* rem — relative to the root */
.card h3 { font-size: 1.2rem; }
```

Use `rem` for a global scale that doesn't compound, `em` for components that should scale with their container.

### 13.11 `font-size-adjust` — matching fallback metrics

```css
@font-face {
  font-family: "Inter Fallback";
  src: local("Arial");
  size-adjust: 107%;
  ascent-override: 90%;
  descent-override: 22%;
  line-gap-override: 0%;
}

/* Use the fallback while Inter loads, with matching metrics */
body {
  font-family: "Inter", "Inter Fallback";
}
```

This eliminates layout shift when web fonts load — a genuinely underused technique.

### 13.12 `@font-face`

```css
@font-face {
  font-family: "Inter";
  src: url("/fonts/inter.woff2") format("woff2");
  font-weight: 100 900;      /* variable font range */
  font-style: normal;
  font-display: swap;
  unicode-range: U+0000-00FF, U+0131, U+0152-0153, U+2000-206F;
}
```

| Property | Purpose |
|---|---|
| `src` | Source URL + `format()` hint |
| `font-weight` | The weight(s) this file provides |
| `font-style` | `normal`, `italic`, or `oblique 0deg 20deg` |
| `font-display` | `auto`, `block`, `swap`, `fallback`, `optional` |
| `unicode-range` | Which characters this file covers |
| `size-adjust`, `ascent-override`, `descent-override`, `line-gap-override` | Metric overrides for fallback matching |
| `font-named-instance` | Named instance of a variable font |

### 13.13 Variable fonts

```css
@font-face {
  font-family: "Inter Variable";
  src: url("/fonts/inter-var.woff2") format("woff2") tech("variations");
  font-weight: 100 900;
  font-stretch: 25% 200%;
}

h1 {
  font-weight: 750;   /* any value in the axis range */
  font-variation-settings: "wght" 750, "wdth" 100;
}
```

**Variable axes:**
- `wght` — weight (100–900)
- `wdth` — width
- `slnt` — slant
- `ital` — italic (0/1)
- `opsz` — optical size
- `GRAD` — grade (Microsoft's variable font)

```css
/* Optical sizing for display type */
.display {
  font-optical-sizing: auto;
  font-variation-settings: "opsz" 48;
}
```

### 13.14 `font-feature-settings` vs the `font-variant-*` properties

```css
/* Preferred: the high-level properties */
.tabular-nums { font-variant-numeric: tabular-nums; }
.oldstyle-nums { font-variant-numeric: oldstyle-nums; }
.lining-nums { font-variant-numeric: lining-nums; }
.small-caps { font-variant-caps: small-caps; }
.superscript { font-variant-position: super; }
.alternates { font-variant-alternates: styleset(2); }

/* Low-level escape hatch */
.special { font-feature-settings: "liga" 0, "dlig" 1; }
```

### 13.15 OpenType features

| Feature | Tag | Effect |
|---|---|---|
| Standard ligatures | `liga` | `fi` → `fi` |
| Discretionary ligatures | `dlig` | Decorative `ct` → `ct` |
| Contextual alternates | `calt` | Script-aware forms |
| Tabular figures | `tnum` | Fixed-width digits |
| Proportional figures | `pnum` | Variable-width digits |
| Old-style figures | `onum` | Text figures |
| Fraction | `frac` | `1/2` → ½ |
| Superscript | `sups` | `2` → ² |
| Small caps | `smcp` | Small capitals |
| Slashed zero | `zero` | 0 with a slash |

### 13.16 Text decoration

```css
a {
  text-decoration: underline;
  text-decoration-color: var(--color-primary);
  text-decoration-thickness: 0.1em;
  text-underline-offset: 0.2em;
  text-decoration-skip-ink: auto;   /* skip descenders */
}
```

```css
/* A custom underline that doesn't affect layout */
.underline {
  background-image: linear-gradient(currentColor, currentColor);
  background-size: 100% 1px;
  background-repeat: no-repeat;
  background-position: 0 100%;
}
```

### 13.17 `text-transform`

```css
.eyebrow {
  text-transform: uppercase;
  letter-spacing: 0.08em;
  font-size: 0.75rem;
}
```

> **`text-transform` only changes rendering, not the DOM value.** If case matters (e.g., a search query), the submitted value is still the original.

### 13.18 Multi-line truncation

```css
.clamp-2 {
  display: -webkit-box;
  -webkit-line-clamp: 2;
  line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
```

### 13.19 Vertical writing

```css
.vertical-text {
  writing-mode: vertical-rl;
  text-orientation: mixed;
}
```

| `writing-mode` | Direction |
|---|---|
| `horizontal-tb` | Horizontal, top-to-bottom (default) |
| `vertical-rl` | Vertical, right-to-left columns (traditional CJK) |
| `vertical-lr` | Vertical, left-to-right columns |
| `sideways-rl` / `sideways-lr` | Rotated text |

### 13.20 Hyphenation and word breaking

```css
p {
  hyphens: auto;             /* hyphenate when needed */
  hyphenate-limit-chars: 6 3 3;
  overflow-wrap: break-word;  /* break long words if they'd overflow */
}

.url { overflow-wrap: anywhere; }  /* break anywhere if needed */
```

| Property | Behaviour |
|---|---|
| `overflow-wrap: normal` | Break only at natural opportunities |
| `overflow-wrap: break-word` | Break a long word only if it can't fit on its own line |
| `overflow-wrap: anywhere` | Break anywhere, and affect min-content size |
| `word-break: break-all` | Break anywhere, always (harsh — avoid) |
| `word-break: break-word` | Deprecated alias of `overflow-wrap: break-word` |

### 13.21 Small caps, all caps, and `font-variant`

```css
.brand {
  font-variant-caps: all-small-caps;
}
```

### 13.22 OpenType and OpenType features on headings

```css
h1 {
  font-size: clamp(2rem, 5vw, 4rem);
  line-height: 1.05;
  letter-spacing: -0.02em;
  font-weight: 800;
  text-wrap: balance;
}
```

## 14. Backgrounds, Borders & Shadows

### 14.1 Background shorthand

```css
.hero {
  background: url("/hero.webp") no-repeat center / cover, #1e293b;
  /*           image                repeat  position / size    color */
}
```

Order: `<image> <position> / <size> <repeat> <attachment> <origin> <clip> <color>`.

### 14.2 The background longhands

```css
.element {
  background-color: #f8fafc;
  background-image: url("pattern.svg");
  background-repeat: repeat-x;
  background-position: center top;
  background-size: 100% auto;
  background-attachment: scroll;      /* scroll | fixed | local */
  background-origin: padding-box;     /* border-box | padding-box | content-box */
  background-clip: padding-box;       /* border-box | padding-box | content-box */
  background-blend-mode: multiply;
}
```

### 14.3 Background sizing keywords

```css
.hero {
  background-size: cover;      /* scale to cover, preserving ratio */
  background-size: contain;    /* scale to fit inside */
  background-size: 50% 100%;   /* width height */
  background-size: auto;       /* intrinsic */
  background-size: 100% auto;  /* full width, proportional height */
}
```

### 14.4 Multiple backgrounds

```css
.element {
  background-image:
    url("/overlay.png"),
    url("/base.webp"),
    linear-gradient(to right, #1e293b, transparent);
  background-size: cover, cover, cover;
  background-position: center, center, center;
  background-blend-mode: normal, normal, multiply;
}
```

The **first** background layer is painted on top.

### 14.5 Gradients

```css
/* Linear */
background: linear-gradient(to right, #3b82f6, #22d3ee);
background: linear-gradient(180deg, transparent, rgb(0 0 0 / 0.4));
background: linear-gradient(45deg, red, blue);

/* Radial */
background: radial-gradient(circle at 30% 20%, #fff, #3b82f6);

/* Conic */
background: conic-gradient(from 180deg, red, yellow, green, blue, red);

/* Repeating */
background: repeating-linear-gradient(
  45deg,
  #e2e8f0 0 10px,
  #cbd5e1 10px 20px
);
```

**Interpolation space:** add `in oklab` for perceptually smooth gradients:

```css
background: linear-gradient(in oklab, #3b82f6, #f43f5e);
```

### 14.6 Gradient hard stops

```css
.progress {
  background: linear-gradient(
    90deg,
    var(--color-primary) 0 var(--progress, 50%),
    var(--color-track) var(--progress, 50%) 100%
  );
}
```

### 14.7 `background-clip: text`

```css
.gradient-text {
  background: linear-gradient(90deg, #3b82f6, #f43f5e);
  background-clip: text;
  -webkit-background-clip: text;
  color: transparent;
}
```

### 14.8 Border shorthand

```css
.box {
  border: 1px solid #e2e8f0;
  border-width: 2px;      /* top | right | bottom | left */
  border-style: solid;
  border-color: currentColor;
  border-radius: 0.5rem;  /* 8px | 50% | 0.5rem 1rem */
}
```

| Style | Notes |
|---|---|
| `none` | **The default** — no border, and the computed width is 0 |
| `solid` | A single line; by far the most common |
| `dashed` | Dashes; the dash length scales with border-width |
| `dotted` | Round dots |
| `double` | Two lines (needs ≥3px) |
| `groove`, `ridge`, `inset`, `outset` | Legacy 3D effects — avoid |
| `hidden` | Same as `solid`, but resolves to the higher-priority `border-color` |

### 14.9 Logical borders

```css
.card {
  border-inline-start: 4px solid var(--color-primary);
  padding-inline-start: 1rem;
}
```

Automatically flips in RTL.

### 14.10 Border radius

```css
.box {
  border-radius: 8px;          /* all corners */
  border-radius: 8px 16px;      /* horizontal | vertical */
  border-radius: 8px 16px 24px 32px;  /* TL TR BR BL */
  border-radius: 50%;           /* circle */
}

/* Elliptical */
.ellipse { border-radius: 50% / 25%; }

/* Per-corner logical */
.box { border-start-start-radius: 8px; }
```

### 14.11 Outline vs border

```css
:focus-visible {
  outline: 2px solid var(--color-primary);
  outline-offset: 2px;
}
```

| | `border` | `outline` |
|---|---|---|
| Affects layout | ✅ Yes | ❌ No |
| Follows border-radius | ✅ Yes | ❌ No (in most browsers) |
| Can be multiple sides | ✅ | ❌ (shorthand only) |
| Intended for | Decoration | Focus indication |

> **Use `outline` for focus rings** — it doesn't shift layout. Use `border` for decoration.

### 14.12 `box-shadow`

```css
.card {
  box-shadow: 0 1px 2px rgb(0 0 0 / 0.05);
  /*         offset-x offset-y blur radius spread color */
}

.card--hover {
  box-shadow: 0 4px 12px rgb(0 0 0 / 0.12);
}

/* Multiple shadows — first is on top */
.card {
  box-shadow:
    0 1px 2px rgb(0 0 0 / 0.06),
    0 8px 24px rgb(0 0 0 / 0.08),
    inset 0 1px 0 rgb(255 255 255 / 0.6);
}
```

| Value | Meaning |
|---|---|
| `offset-x` `offset-y` | The shadow's position |
| `blur` | Blur radius (larger = softer) |
| `spread` | Grows/shrinks the shadow shape |
| `inset` | Inner shadow |
| `color` | Defaults to `currentColor` |

### 14.13 `text-shadow`

```css
h1 {
  text-shadow: 0 1px 0 rgb(255 255 255 / 0.5);
}
```

### 14.14 `drop-shadow` — for images and SVG

```css
img {
  filter: drop-shadow(0 4px 8px rgb(0 0 0 / 0.2));
}
```

Unlike `box-shadow`, `drop-shadow` follows the **alpha channel** — so it works correctly on transparent PNGs and SVG icons.

### 14.15 `outline-offset` and `outline-style`

```css
.button:focus-visible {
  outline: 2px solid var(--color-primary);
  outline-offset: 3px;
  outline-style: dashed;   /* solid | dashed | dotted | double | groove | ridge | inset | outset */
}
```

### 14.16 Borders that don't affect layout

```css
/* An inset "border" using a pseudo-element */
.bordered {
  position: relative;
}

.bordered::after {
  content: '';
  position: absolute;
  inset: 0;
  border: 1px solid var(--color-border);
  border-radius: inherit;
  pointer-events: none;
}
```

---

## 15. Lists, Tables & Forms

### 15.1 List styling

```css
ul { list-style-type: disc; }
ol { list-style-type: decimal; }
ul { list-style-position: outside; }   /* inside | outside */
ul { list-style-image: url("/bullet.svg"); }
ul { list-style: none; }
```

### 15.2 Custom counters

```css
.steps {
  counter-reset: step;
  list-style: none;
}

.steps > li {
  counter-increment: step;
}

.steps > li::before {
  content: counter(step) ". ";
  font-weight: bold;
  color: var(--color-primary);
}
```

**Nested counters** with `counters()`:

```css
.toc {
  counter-reset: toc;
}

.toc li {
  counter-increment: toc;
}

.toc li::before {
  content: counters(toc, '.') ' ';
}
```

### 15.3 Table styling

```css
table {
  border-collapse: collapse;
  border-spacing: 0;
  width: 100%;
}

th, td {
  padding: 0.75rem 1rem;
  text-align: left;
  border-bottom: 1px solid var(--color-border);
}

thead th {
  background: var(--color-surface);
  font-weight: 600;
  text-align: start;
}

caption {
  caption-side: bottom;
  padding-top: 0.75rem;
  color: var(--color-muted);
  font-size: 0.875rem;
}

tbody tr:hover {
  background: var(--color-hover);
}

/* Numeric alignment */
.numeric { text-align: right; font-variant-numeric: tabular-nums; }
```

```css
/* Separate borders (the default) */
table { border-collapse: separate; border-spacing: 2px; }
```

### 15.4 `position: sticky` table headers

```css
thead th {
  position: sticky;
  top: 0;
  z-index: 1;
  background: var(--color-surface);
}
```

### 15.5 Styling form controls

The examples in this chapter use these tokens — define them once in `:root` (or in a `@layer tokens` block):

```css
:root {
  --color-primary: #2563eb;
  --color-surface: #ffffff;
  --color-border: #e2e8f0;
  --color-border-strong: #94a3b8;
  --color-muted: #64748b;
  --color-hover: rgb(0 0 0 / 0.03);
  --color-track: #cbd5e1;
}
```

> **Always define every custom property a snippet references.** An undefined `var()` doesn't just fail silently — the declaration becomes *invalid at computed-value time*, and the property falls back to its inherited or initial value. A `border: 1.5px solid var(--color-border-strong)` with an undefined token renders as **no border at all**, not a black one.

```css
input, textarea, select, button {
  font: inherit;
  color: inherit;
}

input[type='text'],
input[type='email'],
textarea,
select {
  padding: 0.6rem 0.75rem;
  border: 1px solid var(--color-border);
  border-radius: 0.375rem;
  background: var(--color-surface);
  width: 100%;
}

input:focus-visible,
textarea:focus-visible,
select:focus-visible {
  outline: 2px solid var(--color-primary);
  outline-offset: 1px;
  border-color: var(--color-primary);
}
```

### 15.6 `appearance` — removing native styling

```css
.select {
  appearance: none;
  background-image: url("/chevron.svg");
  background-repeat: no-repeat;
  background-position: right 0.75rem center;
  padding-right: 2.5rem;
}

/* Keep the native look but style the dropdown */
.select {
  appearance: base-select;   /* newer, experimental */
}
```

> **Removing `appearance` hurts usability.** Native selects get platform-appropriate pickers on mobile (a native wheel picker on iOS!) and keyboard behaviour for free. Prefer `appearance: none` only for custom-styled multi-selects or radio buttons.

### 15.7 `accent-color` — one-line theming

```css
input[type='checkbox'],
input[type='radio'],
input[type='range'] {
  accent-color: var(--color-primary);
}
```

This recolours native checkboxes, radios, and range sliders — retaining all platform behaviour.

### 15.8 Styling checkboxes and radios

There are three options, in increasing order of control and fragility.

#### Option 1 — `accent-color` (recommended for most cases)

One line, keeps every native behaviour (keyboard, platform pickers, high-contrast mode):

```css
input[type='checkbox'],
input[type='radio'] {
  accent-color: var(--color-primary);
}
```

#### Option 2 — a fully custom control

If you need a bespoke look, restyle the native control with `appearance: none` and draw the state with a pseudo-element.

```html
<label class="field">
  <input type="checkbox" class="checkbox" name="newsletter" />
  <span>Send me the newsletter</span>
</label>
```

```css
:root {
  --color-primary: #2563eb;
  --color-surface: #ffffff;
  --color-border-strong: #94a3b8;
}

.checkbox {
  appearance: none;              /* required: drops the native widget */
  display: inline-grid;          /* inline-level — see the note below */
  place-content: center;
  inline-size: 1.15em;
  block-size: 1.15em;
  margin: 0;
  font-size: inherit;            /* so the `em` maths below scales with the text */
  border: 1.5px solid var(--color-border-strong);
  border-radius: 0.25em;
  background: var(--color-surface);
  cursor: pointer;
  vertical-align: -0.15em;       /* optical alignment with the label text */
}

.checkbox::before {
  content: '';
  inline-size: 0.7em;
  block-size: 0.7em;
  transform: scale(0);
  transition: transform 120ms ease;
  box-shadow: inset 1em 1em var(--color-primary);
  clip-path: polygon(14% 44%, 0 65%, 50% 100%, 100% 16%, 80% 0%, 43% 62%);
}

.checkbox:checked::before {
  transform: scale(1);
}

/* The indeterminate (partially selected) state */
.checkbox:indeterminate::before {
  transform: scale(1);
  inline-size: 0.7em;
  block-size: 0.14em;
  background: var(--color-primary);
  box-shadow: none;              /* cancel the checkmark fill */
  clip-path: none;               /* cancel the checkmark shape */
  border-radius: 1px;
}

/* `appearance: none` removes the native focus ring — put one back */
.checkbox:focus-visible {
  outline: 2px solid var(--color-primary);
  outline-offset: 2px;
}
```

**How the checkmark is drawn:** `box-shadow: inset 1em 1em` is an *offset* inset shadow, not a spread. Because the offset (1em) is larger than the box (0.7em), the shadow shape lands entirely outside the padding box — so the whole box is filled with the shadow colour. `clip-path` then cuts the checkmark shape out of that filled square.

This is why the units must be consistent: **the offset has to stay larger than the box, or the fill stops covering it and the shape breaks.** Using `em` for both locks the ratio (1 : 0.7) at any font size. Mixing `rem` for the box with `em` for the shadow only works by accident — form controls don't inherit `font-size`, so `1em` on an `<input>` resolves against the UA default (~13.33px), not your root size.

```css
/* ❌ Fragile — 1em (≈13.33px, the UA input size) must exceed 0.7rem (11.2px) */
.checkbox::before {
  inline-size: 0.7rem;
  box-shadow: inset 1em 1em var(--color-primary);
}

/* ✅ Robust — the ratio is fixed regardless of font-size */
.checkbox::before {
  inline-size: 0.7em;
  box-shadow: inset 1em 1em var(--color-primary);
}
```

#### Radios

A radio needs a dot, not a checkmark — and a different shape entirely:

```css
.radio {
  appearance: none;
  display: inline-grid;
  place-content: center;
  inline-size: 1.15em;
  block-size: 1.15em;
  margin: 0;
  font-size: inherit;
  border: 1.5px solid var(--color-border-strong);
  border-radius: 50%;
  background: var(--color-surface);
  cursor: pointer;
  vertical-align: -0.15em;
}

.radio::before {
  content: '';
  inline-size: 0.55em;
  block-size: 0.55em;
  border-radius: 50%;
  background: var(--color-primary);
  transform: scale(0);
  transition: transform 120ms ease;
}

.radio:checked::before {
  transform: scale(1);
}

.radio:focus-visible {
  outline: 2px solid var(--color-primary);
  outline-offset: 2px;
}
```

#### Four requirements you must not skip

1. **`appearance: none`** — without it the native widget is drawn on top and the pseudo-element is invisible.
2. **An explicit `display` value** — Firefox only paints `::before` on a checkbox/radio when `appearance: none` *and* an explicit `display` are both set. `display: grid` works, but it makes the input **block-level**, which drops it onto its own line above the label. Use `display: inline-grid`.
3. **A `:focus-visible` rule** — `appearance: none` removes the native focus indicator, so you must supply one or keyboard users get no feedback.
4. **Keep the real `<input>` in the DOM.** Never replace it with a `<div>`. Use `appearance: none`, not `display: none` — `display: none` removes the control from the accessibility tree *and* the tab order.

#### The `:indeterminate` state needs JavaScript

`:indeterminate` is a DOM property, not an attribute — it cannot be set in HTML:

```js
const selectAll = document.querySelector('#select-all');
const boxes = document.querySelectorAll('input[name="items"]');

function sync() {
  const checked = [...boxes].filter((box) => box.checked);
  selectAll.indeterminate = checked.length > 0 && checked.length < boxes.length;
  selectAll.checked = checked.length === boxes.length;
}

boxes.forEach((box) => box.addEventListener('change', sync));
selectAll.addEventListener('change', () => {
  boxes.forEach((box) => (box.checked = selectAll.checked));
  sync();
});

sync();
```

#### Option 3 — the label-based fallback (maximum compatibility)

If you need to support browsers where `appearance: none` on a checkbox is undesirable, or you want the mark to be a sibling rather than a child, hide the input visually and style the label:

```html
<label class="check">
  <input type="checkbox" name="terms" class="check__input" />
  <span class="check__box" aria-hidden="true"></span>
  <span class="check__label">I accept the terms</span>
</label>
```

```css
.check {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  cursor: pointer;
}

/* Hide visually but keep it in the a11y tree and the tab order */
.check__input {
  position: absolute;
  inline-size: 1px;
  block-size: 1px;
  opacity: 0;
  pointer-events: none;
}

.check__box {
  inline-size: 1.15em;
  block-size: 1.15em;
  border: 1.5px solid var(--color-border-strong);
  border-radius: 0.25em;
  background: var(--color-surface);
  flex: none;
}

.check__input:checked + .check__box {
  background: var(--color-primary);
  border-color: var(--color-primary);
}

/* The focus ring goes on the visible box, not the hidden input */
.check__input:focus-visible + .check__box {
  outline: 2px solid var(--color-primary);
  outline-offset: 2px;
}
```

> **Never use `display: none` or `visibility: hidden`** to hide the real input — both remove it from the accessibility tree and the tab order. Use the `position: absolute` + `opacity: 0` pattern above, or `appearance: none`.

### 15.9 The modern sibling-selector toggle

```css
/* A checkbox that controls a panel — no JS */
.toggle { position: absolute; opacity: 0; pointer-events: none; }

.toggle:checked + .panel {
  display: block;
}

.toggle:focus-visible + .panel {
  outline: 2px solid var(--color-primary);
}
```

```html
<input type="checkbox" id="toggle" class="toggle">
<div class="panel">Controlled by the checkbox above</div>
```

### 15.10 Styling `::placeholder`

```css
input::placeholder {
  color: var(--color-muted);
  opacity: 1;
}
```

### 15.11 `caret-color`

```css
input {
  caret-color: var(--color-primary);
}
```

### 15.12 File input styling

```css
input[type='file']::file-selector-button {
  padding: 0.5rem 1rem;
  border: 1px solid var(--color-border);
  border-radius: 0.375rem;
  background: var(--color-surface);
  cursor: pointer;
  margin-right: 0.75rem;
}
```

### 15.13 Range input styling

```css
input[type='range'] {
  appearance: none;
  height: 0.5rem;
  border-radius: 999px;
  background: linear-gradient(
    to right,
    var(--color-primary) 0 var(--percent, 50%),
    var(--color-track) var(--percent, 50%) 100%
  );
}

input[type='range']::-webkit-slider-thumb {
  appearance: none;
  width: 1.25rem;
  height: 1.25rem;
  border-radius: 50%;
  background: white;
  border: 2px solid var(--color-primary);
  cursor: pointer;
}

input[type='range']::-moz-range-thumb {
  width: 1.25rem;
  height: 1.25rem;
  border-radius: 50%;
  background: white;
  border: 2px solid var(--color-primary);
  cursor: pointer;
}
```

### 15.14 Scrollbar styling

```css
* {
  scrollbar-width: thin;
  scrollbar-color: var(--color-border) transparent;
}

/* WebKit */
::-webkit-scrollbar { width: 12px; height: 12px; }
::-webkit-scrollbar-track { background: transparent; }
::-webkit-scrollbar-thumb {
  background: var(--color-border);
  border-radius: 999px;
  border: 3px solid transparent;
  background-clip: content-box;
}
```

```css
/* Reserve space so the layout doesn't shift when a scrollbar appears */
html {
  scrollbar-gutter: stable;
}
```

### 15.15 `outline: none` — when and how

```css
/* ❌ Never without a replacement */
:focus { outline: none; }

/* ✅ Replace it with something better */
:focus-visible {
  outline: 2px solid var(--color-primary);
  outline-offset: 2px;
}
```

### 15.16 `outline` and `forced-colors`

In forced-colors mode, the UA overrides colours. `outline: 2px solid transparent` still draws a visible outline in some browsers, but the most robust focus indicator is:

```css
:focus-visible {
  outline: 3px solid Highlight;
  outline-offset: 2px;
}
```

### 15.17 Styling a scroll container

```css
.scroller {
  overflow: auto;
  overscroll-behavior: contain;   /* prevent scroll chaining */
  scroll-snap-type: y mandatory;
  scroll-padding-block: 4rem;
}

.scroller > * {
  scroll-snap-align: start;
}
```

## 16. The Layout Algorithms

### 16.1 The box tree

Every element generates one or more **boxes**. The `display` property decides what kind:

```
display: block      → one block-level box
display: inline     → inline-level boxes (possibly multiple, split across lines)
display: inline-block → an inline-level box that participates in inline layout
display: flex       → a flex container (children become flex items)
display: grid       → a grid container (children become grid items)
display: contents   → the element generates NO box (children participate in the parent's layout)
display: none       → no box at all
```

### 16.2 Block formatting context (BFC)

A BFC is a region where block boxes are laid out. Establishing a BFC changes margin collapsing and float containment.

```css
/* Ways to establish a BFC */
.container {
  display: flow-root;      /* modern, no side effects */
  overflow: hidden;        /* also creates one, but clips */
  float: left;
  position: absolute;
  position: fixed;
  display: flex;
  display: grid;
  contain: layout;
}
```

**`display: flow-root` is the right tool** — it creates a BFC without side effects.

### 16.3 `display: contents` — removing the wrapper

```html
<ul class="list">
  <li>One</li>
</ul>
```

```css
.list {
  display: contents;
}
```

The `<ul>` generates no box; the `<li>`s become direct children of the `<ul>`'s parent. Useful for making a list participate in a parent's grid/flex layout.

> **Accessibility caveat:** in older browsers, `display: contents` removed the element's semantics from the accessibility tree. This was fixed in Chrome/Firefox/Safari, but test with your AT if list semantics matter.

### 16.4 `display: none` vs `visibility: hidden` vs `opacity: 0`

| | Layout space | In a11y tree | Focusable | Animatable |
|---|---|---|---|---|
| `display: none` | ❌ Removed | ❌ | ❌ | ❌ |
| `visibility: hidden` | ✅ Kept | ❌ | ❌ | ❌ (discrete) |
| `opacity: 0` | ✅ Kept | ✅ | ✅ | ✅ |
| `content-visibility: hidden` | ❌ Removed | ❌ | ❌ | ❌ |

### 16.5 Anonymous boxes and whitespace

Whitespace between inline elements generates anonymous inline boxes. Between block elements it's collapsed and removed.

```css
/* Whitespace between inline-block elements creates gaps */
.inline-block {
  display: inline-block;
  width: 50px;
}

/* Fix with flex/grid (gap) or font-size: 0 on the parent */
.parent {
  display: flex;
  gap: 0;
}
```

### 16.6 Absolutely positioned elements and their containing block

An absolutely positioned element's containing block is:
- The nearest **positioned** ancestor (`position` other than `static`), or
- The initial containing block (the viewport-sized root), or
- The nearest ancestor with `transform`, `filter`, `perspective`, `backdrop-filter`, `contain: paint/layout/strict`, `will-change` of any of those, or `container-type`.

```css
.parent { position: relative; }
.child { position: absolute; inset: 0; }
```

> **A `transform` on an ancestor creates a containing block for `position: fixed` descendants.** This is a classic bug: a `transform` on a modal container makes `position: fixed` children scroll with the page instead of staying fixed to the viewport.

### 16.7 Normal flow and the containing block chain

```
Initial containing block (the viewport)
  └─ html
      └─ body
          └─ ... (block boxes stack vertically, margins collapse)
```

### 16.8 Absolutely positioned sizing rules

```css
.abs {
  position: absolute;
  left: 0;
  right: 0;        /* both left and right set → width shrinks to fit */
  width: auto;
}

.abs {
  position: absolute;
  left: 0;
  width: 200px;    /* width set → right is ignored */
}
```

---

## 17. Positioning

### 17.1 The five position values

```css
.static { position: static; }      /* default — normal flow */
.relative { position: relative; }  /* offset from its normal position */
.absolute { position: absolute; }  /* relative to the nearest positioned ancestor */
.fixed { position: fixed; }        /* relative to the viewport */
.sticky { position: sticky; }      /* relative until it hits a threshold */
```

### 17.2 `position: relative`

```css
.badge {
  position: relative;
  top: -0.25rem;   /* offset without affecting siblings */
}
```

Also creates a containing block for absolutely positioned descendants and a stacking context.

### 17.3 `position: absolute`

```css
.popover {
  position: absolute;
  inset: 0;
  z-index: 10;
}
```

With `top`/`bottom` both set and `height: auto`, the element **stretches** to fill.

### 17.4 `position: fixed`

```css
.header {
  position: fixed;
  inset-block-start: 0;
  inset-inline: 0;
}
```

Fixed elements are positioned relative to the viewport — **unless** an ancestor has a `transform`, `filter`, `perspective`, `backdrop-filter`, `contain: paint`, or `will-change: transform`.

### 17.5 `position: sticky`

```css
.sidebar {
  position: sticky;
  top: 1rem;
  align-self: start;   /* required in flex/grid so the item doesn't stretch */
}
```

**Sticky requires:**
1. A scrolling ancestor (usually the viewport).
2. The sticky element to be inside a container that is taller than the sticky element.
3. No ancestor with `overflow: hidden/auto/scroll` (unless that's the intended scroller) — this is the #1 reason "sticky doesn't work".

```css
/* The fix for overflow: hidden ancestors */
.scroll-container {
  overflow: clip;   /* doesn't create a scroll container */
}
```

### 17.6 `inset` shorthand

```css
.element {
  inset: 0;                    /* top/right/bottom/left */
  inset: 1rem;                 /* all sides */
  inset: 1rem 2rem;            /* block | inline */
  inset: 1rem 2rem 3rem;       /* top | inline | bottom */
  inset: 1rem 2rem 3rem 4rem;  /* top | right | bottom | left */
}
```

### 17.7 Logical inset properties

```css
.element {
  inset-block-start: 1rem;      /* top in LTR, bottom in RTL */
  inset-inline-start: 1rem;     /* left in LTR, right in RTL */
}
```

| Physical | Logical |
|---|---|
| `top` / `bottom` | `inset-block-start` / `inset-block-end` |
| `left` / `right` | `inset-inline-start` / `inset-inline-end` |

### 17.8 Stacking contexts

A stacking context is a z-index "island". Within a stacking context, `z-index` orders siblings. **But a child can't paint above its stacking-context parent** — this is why `z-index: 9999` on a child of a `z-index: 1` parent still renders below a sibling with `z-index: 2`.

**Elements that create a stacking context:**

1. The root element (`html`)
2. `position: relative/absolute` with `z-index` other than `auto`
3. `position: fixed` or `sticky` (always)
4. `opacity` less than 1
5. `mix-blend-mode` other than `normal`
6. `transform`, `filter`, `backdrop-filter`, `perspective` other than `none`
7. `will-change` with any of the above properties
8. `contain: paint` / `layout` / `strict` / `content`
9. `top-layer` elements (`dialog::backdrop`, popovers, fullscreen)
10. `flex`/`grid` items with `z-index` other than `auto`
11. Elements with `isolation: isolate`
12. `view-transition-name` other than `none`

### 17.9 The z-index scale

```css
:root {
  --z-base: 0;
  --z-dropdown: 100;
  --z-sticky: 200;
  --z-header: 300;
  --z-overlay: 400;
  --z-modal: 500;
  --z-toast: 600;
  --z-tooltip: 700;
}
```

Never use arbitrary values like `z-index: 99999`. Define a scale and use it.

### 17.10 `isolation: isolate`

```css
.card {
  isolation: isolate;   /* creates a stacking context without z-index */
}
```

Useful for containing a `mix-blend-mode` or a negative z-index child so it doesn't escape the card.

### 17.11 `position: sticky` + `overflow` troubleshooting

```css
/* ❌ Sticky breaks because this ancestor scrolls */
.wrapper { overflow: hidden; }

/* ✅ Use clip instead — no scroll container */
.wrapper { overflow: clip; }
```

### 17.12 Centering with absolute positioning

```css
.modal {
  position: absolute;
  inset: 0;
  display: grid;
  place-items: center;
}
```

**Prefer grid/flex centering over `top: 50%; left: 50%; translate(-50%, -50%)`** — the grid approach handles dynamic sizes automatically.

### 17.13 The `translate`/`top`/`left` vs `transform` trade-off

```css
/* Animates without triggering layout (compositor-friendly) */
.badge {
  transition: transform 200ms;
}
.badge.is-shifted {
  transform: translateX(1rem);
}
```

```css
/* Triggers layout on every frame — avoid in animations */
.badge {
  transition: left 200ms;
}
```

---

## 18. Flexbox

Flexbox lays out items in **one dimension** (a row or a column).

### 18.1 The two axes

```
Main axis    → the direction items flow (row = horizontal, column = vertical)
Cross axis   → perpendicular to it
```

```css
.container {
  display: flex;
  flex-direction: row;          /* main axis: horizontal */
  flex-direction: column;       /* main axis: vertical */
}
```

### 18.2 The complete property set

```css
.container {
  display: flex;

  /* Flex container */
  flex-direction: row | row-reverse | column | column-reverse;
  flex-wrap: nowrap | wrap | wrap-reverse;
  gap: 1rem;
  align-content: flex-start | center | flex-end | space-between | space-around | space-evenly | stretch;
  justify-content: flex-start | center | flex-end | space-between | space-around | space-evenly | start | end | left | right;
  align-items: stretch | flex-start | center | flex-end | baseline | start | end | self-start | self-end;
  place-content: <align-content> <justify-content>;
  place-items: <align-items> <justify-content>;
}

.item {
  /* Flex item */
  flex-grow: 0;
  flex-shrink: 1;
  flex-basis: auto;
  flex: <grow> <shrink> <basis>;   /* shorthand */
  order: 0;
  align-self: auto | flex-start | center | flex-end | baseline | stretch;
}
```

### 18.3 The `flex` shorthand

```css
/* flex: <grow> <shrink> <basis> */
flex: 1;          /* → 1 1 0%   (the "fill equally" shorthand) */
flex: 0 0 auto;   /* → don't grow, don't shrink, base = content size */
flex: auto;       /* → 1 1 auto */
flex: 1 1 200px;  /* grow, shrink, 200px basis */
flex: 100% 1 0;   /* grow only */
```

> **`flex: 1` sets `flex-basis: 0%`, not `auto`.** That's the key difference from `flex: 1 1 auto` — with a `0` basis, all items get equal space regardless of content size.

### 18.4 `flex-basis` vs `width`

`flex-basis` is the **initial main size** before free space is distributed. `width` acts as the fallback when `flex-basis` is `auto`.

```css
.item {
  flex-basis: 200px;   /* preferred */
  width: 200px;        /* fallback */
}
```

### 18.5 `flex-grow` and `flex-shrink`

```css
/* Item A gets 2× the free space of item B */
.a { flex-grow: 2; }
.b { flex-grow: 1; }
```

```css
/* Prevent shrinking below content size */
.item {
  min-width: 0;        /* the classic fix */
  flex-shrink: 0;      /* don't shrink at all */
}
```

### 18.6 `min-width: 0` — the universal flexbox fix

By default, flex items have `min-width: auto`, which prevents shrinking below the content's min-content size.

```css
/* ❌ Text overflows the container */
.row { display: flex; }
.row > * { flex: 1; }

/* ✅ */
.row > * { flex: 1; min-width: 0; }
```

### 18.7 `justify-content` — main axis distribution

```css
justify-content: flex-start;    /* default */
justify-content: flex-end;
justify-content: center;
justify-content: space-between;  /* space between items */
justify-content: space-around;   /* space around each item */
justify-content: space-evenly;   /* equal space between AND at the ends */
```

### 18.8 `align-items` — cross axis alignment

```css
align-items: stretch;      /* default — fill the cross axis */
align-items: flex-start;
align-items: center;
align-items: flex-end;
align-items: baseline;     /* align text baselines */
align-items: start;        /* cross-start, aware of writing mode */
align-items: end;
```

> **`stretch` only applies when the item has no explicit cross-axis size** (`height` in a row container).

### 18.9 `align-content` — multi-line containers

Only matters when `flex-wrap: wrap` creates multiple lines.

```css
.container {
  display: flex;
  flex-wrap: wrap;
  align-content: space-between;   /* distribute the lines */
  justify-content: space-around;  /* distribute the items within each line */
}
```

### 18.10 `align-self`

```css
.item {
  align-self: center;   /* override the container's align-items */
}
```

### 18.11 `order`

```css
.item:nth-child(1) { order: 3; }
.item:nth-child(2) { order: 1; }
.item:nth-child(3) { order: 2; }
```

> **`order` only changes visual order — the DOM and tab order are unchanged.** This is an accessibility problem for keyboard users. Use it for decorative reordering only, and ensure the visual order still makes sense.

### 18.12 Centering with auto margins

```css
.container {
  display: flex;
}

.centered {
  margin: auto;   /* centers on both axes */
}
```

This works because auto margins absorb all free space.

### 18.13 Practical patterns

```css
/* Toolbar: items on the left, actions on the right */
.toolbar {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}
.toolbar__spacer { margin-inline-start: auto; }

/* Card with a footer pinned to the bottom */
.card {
  display: flex;
  flex-direction: column;
}
.card__body { flex: 1; }

/* Responsive: wrap on narrow screens */
.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;
}

/* Input with a button attached */
.input-group {
  display: flex;
}
.input-group > input {
  flex: 1;
  min-width: 0;
}

/* Equal-width columns */
.columns {
  display: flex;
}
.columns > * {
  flex: 1 1 0;    /* equal basis → equal widths */
}
```

### 18.14 `gap` vs margins

```css
/* ✅ gap — no margin collapsing, works in both axes */
.container {
  display: flex;
  gap: 1rem;
  row-gap: 0.5rem;
  column-gap: 2rem;
}
```

> **Prefer `gap` over margin-based spacing.** Margins on flex items don't collapse, create asymmetry, and can't distinguish row/column gaps.

### 18.15 When flexbox is the wrong tool

Use **Grid** when you need:
- Two-dimensional layout (rows *and* columns)
- Explicit column alignment across separate containers
- Overlapping items
- A masonry-like layout

Use **Flexbox** when you need:
- A single row or column of items
- Distribution of space along one axis
- Content-sized items

---

## 19. Grid

Grid lays out items in **two dimensions** with explicit tracks.

### 19.1 The container properties

```css
.grid {
  display: grid;

  grid-template-columns: repeat(3, 1fr);
  grid-template-rows: auto auto;
  grid-auto-flow: row;
  grid-auto-rows: auto;
  gap: 1rem;
  row-gap: 1rem;
  column-gap: 1rem;
  align-items: stretch;
  justify-items: stretch;
  align-content: normal;
  justify-content: normal;
}
```

### 19.2 `fr` — the fractional unit

`1fr` = a share of the *free space* (after fixed tracks and gaps are subtracted).

```css
grid-template-columns: 1fr 1fr 1fr;   /* three equal columns */
grid-template-columns: 2fr 1fr;       /* 2:1 ratio */
grid-template-columns: 200px 1fr;     /* fixed + flexible */
grid-template-columns: 1fr 200px;     /* flexible + fixed */
```

```css
/* minmax() — a floor and a ceiling */
grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
```

### 19.3 `repeat()`

```css
grid-template-columns: repeat(3, 1fr);
grid-template-columns: repeat(2, 100px 200px);   /* 4 columns: 100px 200px 100px 200px */
grid-auto-rows: minmax(4rem, auto);              /* repeat() is not allowed in grid-auto-* */
```

### 19.4 The responsive auto-fit / auto-fill pattern

```css
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 18rem), 1fr));
  gap: 1.5rem;
}
```

| | `auto-fit` | `auto-fill` |
|---|---|---|
| Empty tracks | Collapse to zero | Remain (as empty space) |
| Result | Fills the container | Keeps the item width constant |
| Use when | You want items to stretch | You want a consistent card width |

`min(100%, 18rem)` prevents overflow on narrow viewports — the standard modern idiom.

### 19.5 `grid-template-areas`

```css
.layout {
  display: grid;
  grid-template-areas:
    "header header header"
    "sidebar main   main"
    "sidebar footer footer";
  grid-template-columns: 16rem 1fr 1fr;
  grid-template-rows: auto 1fr auto;
  gap: 1rem;
}

.header  { grid-area: header; }
.sidebar { grid-area: sidebar; }
.main    { grid-area: main; }
.footer  { grid-area: footer; }
```

```css
@media (width < 48rem) {
  .layout {
    grid-template-areas:
      "header"
      "main"
      "sidebar"
      "footer";
    grid-template-columns: 1fr;
  }
}
```

### 19.6 Named grid lines

```css
.grid {
  display: grid;
  grid-template-columns:
    [full-start] minmax(1rem, 1fr)
    [content-start] min(65ch, 100% - 2rem) [content-end]
    minmax(1rem, 1fr) [full-end];
}

.content { grid-column: content; }
.full-bleed { grid-column: full; }
```

### 19.7 `span`

```css
.item {
  grid-column: span 2;      /* spans 2 columns */
  grid-row: span 3;         /* spans 3 rows */
  grid-column: 1 / -1;      /* from the first to the last column */
  grid-column: 2 / 4;       /* lines 2 through 3 */
}
```

### 19.8 Line numbering

```
1  2  3  4  5
   ↑     ↑
  -2    -1     (negative from the end)
```

```css
.grid {
  grid-column: 2 / 4;
}
```

### 19.9 `grid-auto-flow` and dense packing

```css
.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
  grid-auto-flow: dense;   /* backfill holes left by spanning items */
}
```

### 19.10 Placing items by area

```css
.hero {
  grid-column: 1 / -1;
  grid-row: span 2;
}

.card {
  grid-column: span 2;
  grid-row: span 2;
}

.wide { grid-column: span 2; }
.tall { grid-row: span 2; }
```

### 19.11 `align-items`, `justify-items`, `place-items`

```css
.grid {
  align-items: start;      /* block axis (row axis in a row-flow grid) */
  justify-items: center;   /* inline axis */
  place-items: center;     /* both */
}

.item {
  justify-self: end;
  align-self: start;
  place-self: center end;
}
```

### 19.12 `align-content` and `justify-content`

These distribute the **tracks** within the container (when the tracks don't fill it).

```css
.grid {
  align-content: space-between;
  justify-content: center;
  place-content: center;
}
```

### 19.13 The `fr` sizing gotchas

```css
/* ❌ fr has a minimum of auto → content-based minimum */
.grid { grid-template-columns: 1fr 1fr; }

/* ✅ Fix overflow with minmax(0, 1fr) */
.grid { grid-template-columns: minmax(0, 1fr) minmax(0, 1fr); }
```

### 19.14 `min-content`, `max-content`, `fit-content()`

```css
.grid {
  grid-template-columns:
    min-content        /* as narrow as the content allows */
    max-content        /* as wide as the content wants */
    fit-content(20rem) /* at most 20rem, otherwise content-sized */
    1fr;               /* the rest */
}
```

### 19.15 Subgrid

Subgrid lets a grid item's own tracks align with its parent's tracks — the key to nested grids that line up.

```css
.parent-grid {
  display: grid;
  grid-template-columns: 1fr 2fr;
}

.card {
  display: grid;
  grid-template-columns: subgrid;
  grid-row: span 2;      /* the card must span multiple parent rows to be useful */
}
```

**Subgrid is the missing piece for card layouts.** A classic pattern:

```css
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(16rem, 1fr));
  gap: 1rem;
}

.card {
  display: grid;
  grid-template-rows: subgrid;
  grid-row: span 4;   /* title, body, meta, footer */
}
```

With subgrid, every card's title row is the same height, every body row is the same height, etc. — no manual alignment hacks.

> **Subgrid support:** Chrome 117+, Safari 16+, Firefox 71+. It is Baseline.

### 19.16 Grid vs Flexbox — the decision

| Need | Use |
|---|---|
| Rows **and** columns | Grid |
| One axis only | Flexbox |
| Overlapping items | Grid |
| Content-sized columns | Flexbox (or Grid with `auto`) |
| Aligning across separate containers | Grid (+ subgrid) |
| Centering one item | Both (`place-items: center`) |
| Masonry | Grid (dense) or the native `masonry` (experimental) |

### 19.17 A complete page layout with Grid

```css
.page {
  display: grid;
  /* every row string must name the same number of columns */
  grid-template-areas:
    "header header"
    "nav    main"
    "footer footer";
  grid-template-columns: 16rem minmax(0, 1fr);
  grid-template-rows: auto 1fr auto;
  min-height: 100dvh;
  gap: 1.5rem;
}

.page > header { grid-area: header; }
.page > nav    { grid-area: nav; }
.page > main   { grid-area: main; }
.page > footer { grid-area: footer; }

@media (width < 64rem) {
  .page {
    grid-template-areas: "header" "nav" "main" "footer";   /* keep every placed area, or its item is auto-placed */
    grid-template-columns: minmax(0, 1fr);
    grid-template-rows: auto auto 1fr auto;
  }
}
```

## 20. Container Queries

Container queries style an element based on **the size of its container**, not the viewport. This is the biggest layout advance in years: components become genuinely reusable.

### 20.1 The basic pattern

```css
/* Declare the container */
.card-wrapper {
  container-type: inline-size;
  container-name: card;
}

/* Query it */
@container card (width > 24rem) {
  .card {
    grid-template-columns: 12rem 1fr;
  }
}
```

### 20.2 `container-type`

| Value | Behaviour |
|---|---|
| `inline-size` | Applies size containment to the **inline** axis (width in horizontal writing modes). Height is still content-based. **The default choice.** |
| `size` | Containment on both axes. The element's size no longer depends on its contents. |
| `normal` | No containment — the element is not a query container, but *can* be a style container. |

```css
.container {
  container-type: inline-size;
}
```

### 20.3 `container-name`

```css
.sidebar {
  container-type: inline-size;
  container-name: sidebar;
}

@container sidebar (width > 30rem) { … }
```

Without a name, the query matches the **nearest** ancestor container.

### 20.4 The `@container` rule

```css
/* Anonymous container */
@container (width > 40rem) { … }

/* Named container */
@container card (width > 40rem) { … }

/* Multiple conditions — AND */
@container card (width > 30rem) and (width < 60rem) { … }

/* Range syntax */
@container card (30rem <= width <= 60rem) { … }

/* Height queries */
@container card (height > 20rem) { … }
```

### 20.5 Container query units

```css
.card-wrapper { container-type: inline-size; }

.card__title {
  font-size: clamp(1.1rem, 4cqi, 2rem);
}

.card__image {
  width: 100cqi;
  aspect-ratio: 16/9;
}
```

| Unit | Meaning |
|---|---|
| `cqw` | Container width |
| `cqh` | Container height |
| `cqi` | Container inline size |
| `cqb` | Container block size |
| `cqmin` | Smaller of `cqi`/`cqb` |
| `cqmax` | Larger of `cqi`/`cqb` |

### 20.6 Style queries

Style queries ask "does my **container** have this custom property value?" — they're for theming and variants.

```css
/* Every element is a style container by default (container-type: normal),
   so a name is all you need. The container must be an ANCESTOR of what you style. */
.theme { container-name: theme; }

@container theme style(--theme: dark) {
  .card {
    background: #0f172a;
    color: #e2e8f0;
  }
}
```

```html
<div class="theme" style="--theme: dark">
  <div class="card">…</div>
</div>
```

The custom property is read from the container (set on it directly, or inherited by it). An element cannot style-query **itself** — only its descendants can react to it.

### 20.7 The component-driven recipe

```css
/* The component is container-agnostic */
.card {
  display: grid;
  gap: 1rem;
  padding: 1rem;
  border-radius: 0.75rem;
  background: var(--card-bg);
}

@container (width > 30rem) {
  .card {
    grid-template-columns: 14rem 1fr;
    align-items: start;
  }
}
```

Now the card adapts to **wherever** it's placed — sidebar, main column, mobile. No knowledge of the viewport.

### 20.8 Container queries + media queries together

```css
/* Below 40rem: stack */
.card { grid-template-columns: 1fr; }

/* Container is wide enough: go side-by-side */
@container (width > 30rem) {
  .card { grid-template-columns: 14rem 1fr; }
}

/* But on a small *viewport*, always stack (e.g. print, tiny phones) */
@media (width < 25rem) {
  .card { grid-template-columns: 1fr; }
}
```

### 20.9 `container-type: size` and its caveat

```css
.holder {
  container-type: size;   /* both axes */
  height: 30rem;          /* MUST have an explicit size */
}
```

With `container-type: size`, the container's size **cannot depend on its contents** — you must set an explicit height, or it collapses to zero.

### 20.10 Container query support

Container queries are Baseline (Chrome 105+, Safari 16+, Firefox 110+). Container *style* queries for custom properties are more recent (Chrome 111+, Safari 18+, Firefox 151+) — treat them as progressive enhancement until your audience has caught up.

---

## 21. Responsive Design

### 21.1 The three approaches

| Approach | How | Best for |
|---|---|---|
| **Fluid** | `clamp()`, `%`, `vw`, container units | Type scales, spacing, fluid grids |
| **Breakpoint** | `@media` queries | Structural changes (1 column → 3) |
| **Container** | `@container` queries | Reusable components |

**The modern answer is all three**: fluid by default, breakpoints for structure, containers for components.

### 21.2 Media query syntax

```css
/* Classic */
@media (min-width: 48rem) { … }

/* Range syntax — modern and clearer */
@media (width >= 48rem) { … }
@media (width < 48rem) { … }
@media (48rem <= width < 64rem) { … }
```

Range syntax is Baseline (Chrome 104+, Safari 16.4+, Firefox 102+).

### 21.3 Media types

```css
@media screen { … }
@media print { … }
@media all { … }
```

### 21.4 Media features

```css
/* Orientation */
@media (orientation: landscape) { … }

/* Resolution */
@media (resolution: 2dppx) { … }

/* Colour */
@media (prefers-color-scheme: dark) { … }
@media (prefers-contrast: more) { … }
@media (color-gamut: p3) { … }
@media (monochrome) { … }

/* Motion */
@media (prefers-reduced-motion: reduce) { … }

/* Pointer */
@media (hover: hover) and (pointer: fine) { … }
@media (pointer: coarse) { … }
@media (any-hover: hover) { … }

/* Input */
@media (any-pointer: coarse) { … }

/* Display */
@media (display-mode: standalone) { … }   /* installed PWA */
@media (display-mode: browser) { … }

/* User preference */
@media (prefers-reduced-transparency: reduce) { … }
@media (prefers-reduced-data: reduce) { … }
@media (update: slow) { … }                 /* e-ink devices */
```

### 21.5 The pointer/hover media queries

```css
/* Only apply hover effects to devices that can hover */
@media (hover: hover) and (pointer: fine) {
  .button:hover {
    background: var(--color-primary-hover);
  }
}
```

On touch devices, `:hover` can "stick" after a tap — so never make hover the *only* way to reveal information.

### 21.6 Mobile-first

Write the base styles for the smallest case, then layer up.

```css
/* Base — mobile */
.grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1rem;
}

@media (width >= 48rem) {
  .grid { grid-template-columns: repeat(2, 1fr); }
}

@media (width >= 64rem) {
  .grid { grid-template-columns: repeat(4, 1fr); }
}
```

### 21.7 Fluid type with `clamp()`

```css
h1 {
  font-size: clamp(2rem, 1.2rem + 3.5vw, 4rem);
}

body {
  font-size: clamp(1rem, 0.95rem + 0.25vw, 1.125rem);
}
```

The formula: `clamp(min, base + slope × viewport-width, max)`.

### 21.8 Fluid spacing

```css
:root {
  --space-xs: clamp(0.5rem, 0.4rem + 0.5vw, 0.75rem);
  --space-sm: clamp(0.75rem, 0.6rem + 0.75vw, 1rem);
  --space-md: clamp(1rem, 0.8rem + 1vw, 1.5rem);
  --space-lg: clamp(1.5rem, 1.1rem + 2vw, 3rem);
  --space-xl: clamp(2rem, 1.4rem + 3vw, 5rem);
}
```

### 21.9 Fluid containers

```css
.container {
  width: min(100% - 2rem, 72rem);
  margin-inline: auto;
}

.container--narrow {
  width: min(100% - 2rem, 45rem);
}
```

### 21.10 The fluid type scale with custom properties

```css
:root {
  --step--1: clamp(0.83rem, 0.81rem + 0.1vw, 0.89rem);
  --step-0:  clamp(1rem, 0.96rem + 0.2vw, 1.13rem);
  --step-1:  clamp(1.2rem, 1.13rem + 0.35vw, 1.41rem);
  --step-2:  clamp(1.44rem, 1.32rem + 0.6vw, 1.76rem);
  --step-3:  clamp(1.73rem, 1.54rem + 0.95vw, 2.21rem);
  --step-4:  clamp(2.07rem, 1.79rem + 1.4vw, 2.77rem);
  --step-5:  clamp(2.49rem, 2.07rem + 2.1vw, 3.47rem);
}

h1 { font-size: var(--step-4); }
h2 { font-size: var(--step-3); }
p  { font-size: var(--step-0); }
```

### 21.11 `@supports` — feature queries

```css
@supports (display: grid) {
  .layout { display: grid; }
}

@supports (display: grid) and (gap: 1rem) {
  .layout { gap: 1rem; }
}

@supports not (backdrop-filter: blur(10px)) {
  .modal { background: rgb(15 23 42 / 0.98); }
}
```

```css
/* Test a selector */
@supports selector(:has(a)) {
  .card:has(img) { padding: 0; }
}
```

### 21.12 Print styles

```css
@media print {
  @page {
    size: A4;
    margin: 2cm;
  }

  body {
    font-size: 11pt;
    color: black;
    background: white;
  }

  .site-header,
  .site-nav,
  .sidebar,
  .no-print {
    display: none !important;
  }

  a[href^='http']::after {
    content: " (" attr(href) ")";
    font-size: 0.85em;
    color: #555;
  }

  a[href^='#']::after {
    content: "";   /* don't print internal anchors */
  }

  h1, h2, h3 {
    break-after: avoid;   /* don't orphan a heading */
  }

  figure, table, blockquote {
    break-inside: avoid;
  }

  img {
    max-width: 100% !important;
    print-color-adjust: exact;
  }
}
```

### 21.13 `@page` and paged media

```css
@page {
  size: A4 portrait;
  margin: 2cm 1.5cm;

  @top-center {
    content: "The Complete CSS Guide";
  }

  @bottom-right {
    content: counter(page) " / " counter(pages);
  }
}
```

### 21.14 Content breakpoints vs device breakpoints

```css
/* ✅ Break when the content needs it */
@media (width >= 48rem) { … }

/* ❌ Break when a specific device happens to match */
@media (width >= 414px) { … }   /* iPhone 8 Plus */
```

Design for the content, not for a device list.

### 21.15 Responsive images in CSS

```css
img {
  max-width: 100%;
  height: auto;
}

.hero {
  background-image: image-set(
    url("/hero-800.avif") type("image/avif"),
    url("/hero-800.webp") type("image/webp"),
    url("/hero-800.jpg") type("image/jpeg")
  );
  background-size: cover;
}
```

### 21.16 `dvh` for mobile viewport issues

```css
.app-shell {
  min-height: 100vh;   /* small viewport height — safe but may leave a gap */
  min-height: 100dvh;  /* dynamic — tracks the collapsing toolbar */
}
```

### 21.17 When to use a media query vs a container query

| Change | Use |
|---|---|
| Page-level layout (nav → sidebar) | Media query |
| Component internals (card stacking) | Container query |
| Print | Media query (`print`) |
| User preference (dark mode, reduced motion) | Media query |
| Component internals within a known layout region | Container query |

---

## 22. CSS Functions

### 22.1 `calc()`

```css
width: calc(100% - 2rem);
width: calc(100% / 3);
padding: calc(1rem + 2px);
grid-template-columns: repeat(auto-fit, minmax(min(100%, 20rem), 1fr));
```

**Rules:**
- `+` and `-` require **spaces** around them.
- `*` and `/` don't.
- Division by a **number** only (`calc(100% / 3)` ✅, `calc(100% / 3rem)` ❌).
- You can nest `calc()` inside `min()`, `max()`, `clamp()`.

```css
/* ✅ */
width: calc(100% - 2rem);
width: calc(100%/3);

/* ❌ */
width: calc(100% -2rem);
```

### 22.2 `min()`, `max()`, `clamp()`

```css
width: min(100%, 60rem);
width: max(50%, 20rem);
width: clamp(1rem, 2.5vw, 2rem);
font-size: clamp(1rem, 0.9rem + 0.5vw, 1.25rem);
```

### 22.3 `round()`, `mod()`, `rem()`

```css
/* Round to the nearest multiple of 8 */
width: round(up, 100px, 8px);

/* Modulo */
transform: translateX(mod(100%, 3rem));

/* Remainder */
left: rem(100%, 3rem);
```

### 22.4 `var()` and custom property fallbacks

```css
:root {
  --color-primary: #2563eb;
}

.button {
  background: var(--color-primary);
  color: var(--color-text, #ffffff);   /* fallback */
  padding: var(--space, 1rem) var(--space, 1rem);
}
```

**How the fallback is parsed:** everything after the **first** comma is the fallback, further commas included. `var(--font, Georgia, serif)` falls back to `Georgia, serif`. Nest for a chain of custom properties: `var(--a, var(--b, red))`.

The fallback is used only when the property is **not set** (or set to the guaranteed-invalid value). If `--a` *is* set but its value makes no sense for the property — `color: var(--a)` with `--a: 12px` — the declaration becomes "invalid at computed-value time" and the property falls back to its inherited or initial value, **not** to your fallback and not to an earlier declaration.

### 22.5 `env()`

```css
.footer {
  padding-bottom: max(1rem, env(safe-area-inset-bottom));
}

.app {
  padding-left: env(safe-area-inset-left);
}
```

### 22.6 `attr()` — typed attribute values

```css
/* Reading an attribute as a string */
.card::after {
  content: attr(data-label);
}

/* Typed attribute values (newer) */
.progress-bar {
  --value: attr(data-value type(<number>), 0);
  width: calc(var(--value) * 1%);
}
```

> Typed `attr()` is very new (Chromium-only at the time of writing). Use with a fallback.

### 22.7 `url()`

```css
background-image: url("/images/bg.png");
background-image: url("/fonts/icon.svg#fragment");
background-image: url(data:image/svg+xml;base64,PHN2Zy8+);
```

### 22.8 `image()`, `image-set()`, `cross-fade()`

```css
.element {
  background-image: image-set(
    "/img/hero.avif" type("image/avif"),
    "/img/hero.webp" type("image/webp"),
    "/img/hero.jpg" type("image/jpeg")
  );
}

.element {
  background-image: cross-fade(url("a.png") 50%, url("b.png") 50%);
}
```

### 22.9 `calc-size()` and `interpolate-size()` (emerging)

```css
:root {
  interpolate-size: allow-keywords;
}

input {
  field-sizing: content;   /* auto-grow inputs */
  min-width: 10ch;
  max-width: 40ch;
}
```

Very new (Chromium-only). Use `field-sizing: content` with a fallback of `width: 100%`.

---

## 23. Custom Properties & Theming

### 23.1 Custom properties vs variables

CSS custom properties are **inherited** by default and work at runtime — they can be changed by JavaScript or by a media query, and they cascade like any other property.

```css
:root {
  --brand: #2563eb;
}

.button {
  background: var(--brand);
}
```

### 23.2 Where to define them

```css
:root { --brand: #2563eb; }        /* the document root */
.component { --brand: #16a34a; }   /* scoped to a subtree */
```

```html
<div class="card" style="--brand: #f43f5e">
  <button class="button">Themed</button>
</div>
```

### 23.3 Theming with `data-` attributes

```css
:root {
  --bg: #ffffff;
  --surface: #f8fafc;
  --text: #0f172a;
  --border: #e2e8f0;
}

[data-theme='dark'] {
  --bg: #0f172a;
  --surface: #1e293b;
  --text: #e2e8f0;
  --border: #334155;
}

@media (prefers-color-scheme: dark) {
  :root:not([data-theme='light']) {
    --bg: #0f172a;
    --surface: #1e293b;
    --text: #e2e8f0;
    --border: #334155;
  }
}

body {
  background: var(--bg);
  color: var(--text);
}
```

### 23.4 Token architecture

```css
:root {
  /* Primitive tokens — raw values */
  --blue-500: oklch(0.62 0.19 255);
  --blue-600: oklch(0.55 0.20 255);
  --gray-100: oklch(0.97 0.005 250);
  --gray-900: oklch(0.21 0.02 260);

  /* Semantic tokens — what the primitive is used for */
  --color-primary: var(--blue-600);
  --color-surface: var(--gray-100);
  --color-text: var(--gray-900);
  --color-border: color-mix(in oklab, var(--gray-900) 12%, transparent);
}
```

Primitive → semantic separation is what makes theming work at scale.

### 23.5 `@property` — typed custom properties

Without `@property`, custom properties are untyped strings and can't be animated or validated.

```css
@property --angle {
  syntax: '<angle>';
  inherits: false;
  initial-value: 0deg;
}

@property --progress {
  syntax: '<number>';
  inherits: false;
  initial-value: 0;
}

@property --brand-color {
  syntax: '<color>';
  inherits: true;
  initial-value: #2563eb;
}
```

```css
/* Now it animates! A plain custom property would jump from 0deg to 360deg. */
.spinner {
  background: conic-gradient(from var(--angle), #2563eb, transparent);
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  to { --angle: 360deg; }
}
```

**`@property` descriptors:**
- `syntax` — the value grammar (`<length>`, `<color>`, `<number>`, `<length-percentage>`, a custom keyword like `+`/`#` for a set of keywords, `*` for anything)
- `inherits` — `true` or `false`
- `initial-value` — required unless `syntax` is `*`

### 23.6 The W3C Design Tokens format

The design tokens community group defines a JSON format that tools can consume:

```json
{
  "color": {
    "primary": {
      "value": "{color.blue.600}",
      "type": "color"
    }
  },
  "spacing": {
    "md": { "value": "1rem", "type": "dimension" }
  }
}
```

```css
@property --color-primary-md {
  syntax: '<color>';
  inherits: true;
  initial-value: #2563eb;
}
```

### 23.7 `light-dark()` — one-liner theming

```css
:root {
  color-scheme: light dark;
}

.card {
  background: light-dark(#ffffff, #1e293b);
  color: light-dark(#0f172a, #e2e8f0);
  border-color: light-dark(#e2e8f0, #334155);
}
```

`light-dark()` requires `color-scheme` to be set — otherwise it always resolves to the light value.

### 23.8 Custom property gotchas

```css
/* ❌ Custom properties are substituted as tokens, not parsed as values */
:root { --gap: 10px; }
.box { padding: var(--gap) var(--gap); }   /* ✅ works */

/* ❌ */
.box { padding: var(--gap 10px); }         /* invalid */

/* ✅ Use calc() to combine */
.box { margin-top: calc(var(--gap) * 2); }

/* ❌ Custom properties can't be used in media query conditions */
@media (--my-breakpoint) { }               /* not supported */

/* ✅ Use custom properties for values, not conditions */
@media (min-width: 48rem) { }
```

### 23.9 The `initial` value of an unregistered custom property

An unregistered custom property is invalid at computed-value time if it's substituted into a property that can't accept it — which makes the property fall back to `inherit` or `initial`.

```css
:root { --not-a-color: 12px; }
.box { color: var(--not-a-color); }   /* → color falls back to inherit */
```

`@property` fixes this with `syntax` validation and an `initial-value`.

### 23.10 Registering a custom property for animation

```css
@property --glow {
  syntax: '<length>';
  inherits: false;
  initial-value: 0px;
}

.button {
  --glow: 0px;
  box-shadow: 0 0 var(--glow) var(--brand);
  transition: --glow 200ms ease;
}

.button:hover {
  --glow: 12px;
}
```

### 23.11 The cascade and custom properties

Custom properties are resolved **at computed-value time**, which means:

```css
:root { --brand: blue; }
.card { color: var(--brand); }

.card:hover { --brand: red; }  /* the color changes on hover */
```

But this doesn't work:

```css
.card {
  --brand: blue;
  color: var(--brand);
}

.card .child {
  --brand: red;   /* ❌ doesn't change .card's color */
}
```

## 24. Transforms, Transitions & Animations

### 24.1 The three concepts

| | Transitions | Animations | Transforms |
|---|---|---|---|
| **What** | Animates between two states | Animates over a timeline | Changes geometry |
| **When** | On a state change (hover, class) | On load, on trigger, infinite | Always |
| **How** | `transition` | `@keyframes` + `animation` | `transform` |
| **State changes** | Implicitly | No state change needed | Not a state change |

### 24.2 `transform` — the 2D functions

```css
.element {
  transform: translateX(10px) translateY(20px);
  transform: scale(1.5);
  transform: rotate(45deg);
  transform: skew(10deg, 5deg);
  transform: scaleX(2) scaleY(0.5);
}
```

### 24.3 The 3D functions

```css
.scene {
  perspective: 1000px;
}

.cube {
  transform-style: preserve-3d;
  transform: rotateX(45deg) rotateY(45deg);
}

.face {
  position: absolute;
  transform: translateZ(50px);
  backface-visibility: hidden;
}
```

| Property | Purpose |
|---|---|
| `perspective` | The distance from the viewer (on the parent) |
| `perspective-origin` | Where the vanishing point is (default `50% 50%`) |
| `transform-style: preserve-3d` | Allows children to exist in 3D space |
| `backface-visibility` | Hides the back face of an element |
| `transform-origin` | The anchor point for transforms (default `50% 50%`) |

```css
.element {
  transform-origin: top right;    /* or: 100% 0 */
  transform-origin: bottom;       /* shorthand */
}
```

### 24.4 `translate` — the modern way to move

```css
.element {
  translate: 10px 20px;   /* independent of rotate/scale */
  rotate: 45deg;
  scale: 1.5;
}
```

The individual properties are separate from `transform`, so they compose predictably:

```css
.element {
  transform: rotate(45deg) scale(2);
  translate: 100px 0;    /* applied AFTER the transform */
}
```

### 24.5 `transform` vs the individual properties

| | `transform` | `translate` / `rotate` / `scale` |
|---|---|---|
| Order | Left to right, applied right-to-left | Fixed: translate → rotate → scale |
| Composability | Can be overwritten | Each is independent |
| Specificity | Same | Same |

**Prefer the individual properties** in component code — they don't clobber each other.

### 24.6 `transition` shorthand

```css
.element {
  transition: opacity 200ms ease-in-out,
              transform 200ms ease-in-out,
              background-color 150ms linear;
}
```

Order: `<property> <duration> <timing-function> <delay>`.

### 24.7 Transition properties

```css
.element {
  transition-property: opacity, transform;
  transition-duration: 200ms;
  transition-timing-function: ease;
  transition-delay: 0ms;
}
```

```css
/* The "all" trap */
.element {
  transition: all 200ms ease;   /* ❌ animates EVERYTHING, including layout properties */
}
```

### 24.8 Transitionable properties

Almost every property with numeric or colour values **can** be transitioned. The useful question is what each one costs per frame:

| Cost | Properties |
|---|---|
| **Compositor only** — cheapest; can stay smooth even when the main thread is busy | `transform`, `translate`, `rotate`, `scale`, `opacity`, usually `filter` / `backdrop-filter` |
| **Paint** — repainted every frame, no layout | `color`, `background-color`, `border-color`, `box-shadow`, `outline-color`, `text-shadow`, `fill`, `stroke`, `clip-path` |
| **Layout** — recalculates geometry every frame | `width`, `height`, `margin`, `padding`, `top` / `left`, `font-size`, `grid-template-*` |
| **Discrete** — flips at one point rather than interpolating | `display`, `visibility`, `content-visibility`, `overlay` (see §24.9) |

Gradients (`background-image`) do not interpolate — cross-fade two layers with `opacity`, or animate a registered custom property (§23.5).

> **Animating layout properties forces layout on every frame.** Prefer `transform` and `opacity` for anything large, frequent, or long-running.

```css
/* ❌ Layout on every frame */
.panel { transition: height 300ms ease; }

/* ✅ Compositor-friendly */
.panel { transition: transform 300ms ease; }
```

Sometimes you really do need to animate size — an accordion, say. `height: auto` cannot be transitioned directly; the robust trick is a grid row:

```css
.accordion__panel {
  display: grid;
  grid-template-rows: 0fr;
  transition: grid-template-rows 300ms ease;
}
.accordion__panel > * { overflow: hidden; }
.accordion__panel.is-open { grid-template-rows: 1fr; }
```

(Chromium also supports `interpolate-size: allow-keywords`, which lets `height: 0` → `height: auto` transition directly; use it as progressive enhancement.)

### 24.9 `transition-behavior: allow-discrete`

```css
[popover] {
  opacity: 0;
  transition: opacity 200ms, display 200ms allow-discrete, overlay 200ms allow-discrete;
}

[popover]:popover-open {
  opacity: 1;
}
```

Without `allow-discrete`, `display: none` → `display: block` can't be transitioned — the element just appears instantly.

### 24.10 `@starting-style` — entry transitions

```css
.dialog {
  opacity: 0;
  transform: translateY(1rem);
  transition: opacity 200ms, transform 200ms, display 200ms allow-discrete;
}

.dialog:popover-open {
  opacity: 1;
  transform: translateY(0);
}

@starting-style {
  .dialog:popover-open {
    opacity: 0;
    transform: translateY(1rem);
  }
}
```

`@starting-style` defines the *entry* state — the "from" of the transition when the element first appears.

### 24.11 Timing functions

```css
transition-timing-function: linear;
transition-timing-function: ease;
transition-timing-function: ease-in;
transition-timing-function: ease-out;
transition-timing-function: ease-in-out;
transition-timing-function: cubic-bezier(0.34, 1.56, 0.64, 1);   /* back-out */
transition-timing-function: steps(5, end);
transition-timing-function: steps(5, jump-none);
transition-timing-function: linear(
  0, 0.25 25%, 0.5 50%, 0.75 75%, 1
);
```

### 24.12 `cubic-bezier()`

```css
/* The signature */
cubic-bezier(x1, y1, x2, y2);
```

The x values must be in `[0, 1]`. The y values can exceed that range for overshoot.

```css
--ease-out-soft: cubic-bezier(0.22, 1, 0.36, 1);   /* Material-ish */
--ease-spring: cubic-bezier(0.34, 1.56, 0.64, 1);  /* overshoot */
--ease-in-out-quint: cubic-bezier(0.83, 0, 0.17, 1);
```

### 24.13 `linear()` easing

```css
/* Piecewise linear — approximates a complex curve */
transition-timing-function: linear(0, 0.25 25%, 0.5 50%, 0.75 75%, 1);
transition-timing-function: linear(0, 0.009, 0.035 2.1%, 0.141, 0.281 6.5%, 0.723 16.7%, 0.938, 1.017 30.1%, 1.076, 1.121 43.9%, 1.164 52.4%, 1.194 63.7%, 1.196 70.1%, 1.186 79.5%, 1.154 91.8%, 1.117 100%);
```

### 24.14 `steps()`

```css
/* A typewriter effect */
.typewriter {
  animation: typing 2s steps(20) infinite;
}

@keyframes typing {
  from { width: 0; }
  to   { width: 20ch; }
}
```

```css
/* A ticking clock */
.clock {
  animation: tick 1s steps(60, end) infinite;
}
```

### 24.15 `@keyframes`

```css
@keyframes slide-in {
  from {
    opacity: 0;
    transform: translateX(-1rem);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

.element {
  animation: slide-in 300ms ease-out both;
}
```

**Percentage vs keyword keyframes:** `0%`/`100%` or `from`/`to` — interchangeable.

### 24.16 The `animation` shorthand

```css
animation: <name> <duration> <timing-function> <delay> <iteration-count> <direction> <fill-mode> <play-state> <composition>;
```

```css
animation: spin 1s linear infinite;
animation: fade 200ms ease-out 100ms both;
animation: pulse 2s ease-in-out infinite alternate;
```

### 24.17 `animation-fill-mode`

| Value | Behaviour |
|---|---|
| `none` | Before the animation starts and after it ends, the element uses its normal styles |
| `forwards` | Retain the last keyframe after the animation ends |
| `backwards` | Apply the first keyframe during the delay |
| `both` | Both `forwards` and `backwards` |

> **`animation-fill-mode: both` is almost always what you want** — it prevents a flash of the unstyled state.

### 24.18 `animation-direction` and `animation-iteration-count`

```css
animation-direction: normal | reverse | alternate | alternate-reverse;
animation-iteration-count: 3 | infinite | 2.5;
```

`alternate` is the key to a smooth back-and-forth:

```css
.pulse {
  animation: pulse 2s ease-in-out infinite alternate;
}

@keyframes pulse {
  from { transform: scale(1); }
  to   { transform: scale(1.05); }
}
```

### 24.19 `animation-play-state`

```css
.animation {
  animation-play-state: running;   /* default */
  animation-play-state: paused;
}
```

```css
/* Pause on hover */
.animation:hover {
  animation-play-state: paused;
}
```

### 24.20 Multiple animations

```css
.element {
  animation:
    fade-in 300ms ease-out both,
    slide-up 300ms ease-out both;
}
```

### 24.21 `animation-composition: add | replace | accumulate`

```css
.element {
  animation-composition: add;   /* combine with the underlying value */
}
```

### 24.22 Animating with `transform` vs `left`/`top`

```css
/* ❌ Layout-triggering — janky */
.toast {
  transition: transform 300ms ease, top 300ms ease;
  top: -100px;
}
.toast.is-visible { top: 0; }

/* ✅ Compositor-only */
.toast {
  transition: transform 300ms ease;
  transform: translateY(-100%);
}
.toast.is-visible { transform: translateY(0); }
```

### 24.23 `will-change`

```css
.element {
  will-change: transform, opacity;
}
```

**Use it sparingly.** `will-change` permanently allocates GPU memory. Apply it right before the animation, remove it after:

```css
.card {
  transition: transform 200ms ease;
}

.card.is-animating {
  will-change: transform;
}
```

Prefer `transform: translateZ(0)` sparingly, or just use `translate`/`scale` (which promote to the compositor anyway).

### 24.24 `animation-timeline` (scroll-driven)

```css
.progress-bar {
  animation: grow linear;
  animation-timeline: scroll();
}

@keyframes grow {
  from { transform: scaleX(0); }
  to   { transform: scaleX(1); }
}
```

### 24.25 The `animation` shorthand and timeline reset

```css
.element {
  animation: fade 1s linear both;
  animation-timeline: scroll();   /* overrides the implicit document timeline */
}
```

> **The `animation` shorthand resets `animation-timeline` to `auto`.** Declare the shorthand **first**, then `animation-timeline`, or use longhands.

### 24.26 Hover + focus + active state machine

```css
.button {
  transition: background-color 150ms, border-color 150ms, transform 100ms;
}

.button:hover:not(:disabled) {
  background: var(--color-primary-hover);
}

.button:active:not(:disabled) {
  transform: translateY(1px);
}

.button:focus-visible {
  outline: 2px solid var(--color-primary);
  outline-offset: 2px;
}

.button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}
```

### 24.27 Respecting reduced motion

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

**Prefer reducing, not removing, motion.** A gentle cross-fade is usually fine; a large translation is not.

```css
@media (prefers-reduced-motion: reduce) {
  .hero {
    animation: fade-only 200ms ease-out both;
  }
}
```

### 24.28 Scroll behaviour

```css
html {
  scroll-behavior: smooth;
}

@media (prefers-reduced-motion: reduce) {
  html { scroll-behavior: auto; }
}
```

```css
.target {
  scroll-margin-block-start: 5rem;   /* offset for sticky headers */
}
```

### 24.29 Scroll snap

```css
.carousel {
  display: flex;
  overflow-x: auto;
  scroll-snap-type: x mandatory;
  scroll-padding-inline: 1rem;
  gap: 1rem;
}

.carousel > * {
  scroll-snap-align: center;
  flex: 0 0 min(80%, 24rem);
}
```

```css
/* Scroll-only snap containers */
.scroller {
  overflow-y: scroll;
  scroll-snap-type: y proximity;
  overscroll-behavior-y: contain;
}
```

### 24.30 `overscroll-behavior`

```css
.modal {
  overscroll-behavior: contain;   /* prevent scroll chaining to the page */
}
```

---

## 25. Scroll-Driven Animations

Scroll-driven animations link an animation's progress to a scroll position — no JavaScript, runs on the compositor.

> **Support:** Chrome 115+, Safari 26+ and — most recently — Firefox, which made them Baseline in late 2026. Many users are still on older versions, so feature-detect (`@supports (animation-timeline: scroll())`) and make sure the page works without the animation.

### 25.1 `scroll()` — the document scroll

```css
.progress {
  position: fixed;
  inset: 0 0 auto 0;
  height: 3px;
  background: var(--color-primary);
  transform-origin: left;
  animation: grow linear;
  animation-timeline: scroll(root block);
}

@keyframes grow {
  from { transform: scaleX(0); }
  to   { transform: scaleX(1); }
}
```

### 25.2 `view()` — element visibility

```css
.reveal {
  animation: fade-in linear both;
  animation-timeline: view();
  animation-range: entry 0% cover 40%;
}

@keyframes fade-in {
  from { opacity: 0; transform: translateY(2rem); }
  to   { opacity: 1; transform: translateY(0); }
}
```

### 25.3 Named scroll timelines

```css
.scroller {
  scroll-timeline: --scroller y;
  overflow-y: scroll;
}

.pinned {
  position: sticky;
  height: 100vh;
}

.pinned__content {
  animation: slide-in linear both;     /* a @keyframes name; the duration comes from the scroll range */
  animation-timeline: --scroller;      /* set AFTER the shorthand, which resets it */
}
```

### 25.4 Named view timelines

```css
.hero {
  view-timeline-name: --hero;
  view-timeline-axis: block;
}

.hero__image {
  animation: parallax linear;
  animation-timeline: --hero;
  animation-range: exit 0% exit 100%;
}

@keyframes parallax {
  from { transform: translateY(0); }
  to   { transform: translateY(20%); }
}
```

### 25.5 `animation-range`

```css
animation-range: normal;              /* 0%–100% of the timeline */
animation-range: entry 0% entry 100%; /* entering the viewport */
animation-range: exit 0% exit 100%;   /* leaving the viewport */
animation-range: contain 0% contain 100%;
animation-range: cover 0% cover 100%;  /* the whole time any part is visible */
```

### 25.6 `animation-timeline` values

| Value | Timeline |
|---|---|
| `auto` | The default **time-based** document timeline (an ordinary animation) |
| `none` | No timeline — the animation does not progress |
| `scroll()` | The nearest ancestor scroll container, block axis |
| `scroll(root)` | The document viewport |
| `view()` | This element's visibility progress in its nearest scroller |
| `<dashed-ident>` | A named timeline (`scroll-timeline-name` / `view-timeline-name`), e.g. `--scroller` |

### 25.7 A sticky parallax section

```css
.section {
  height: 200vh;
  position: relative;
}

.section__sticky {
  position: sticky;
  top: 0;
  height: 100vh;
  overflow: hidden;
}

.section__item {
  position: absolute;
  inset: 0;
  animation: swap linear both;
  animation-timeline: view();
  animation-range: cover 0% cover 100%;
  opacity: 0;
}

@keyframes swap {
  0%   { opacity: 0; }
  40%  { opacity: 1; }
  60%  { opacity: 1; }
  100% { opacity: 0; }
}
```

### 25.8 Progressive enhancement and reduced motion

`animation-play-state` and `animation-duration` have no effect on a scroll-driven animation — its progress **is** the scroll position. What you do control is whether the animation is applied at all:

```css
/* Default: the finished state, so nothing is hidden if the animation never runs */
.reveal { opacity: 1; }

@supports (animation-timeline: view()) {
  @media (prefers-reduced-motion: no-preference) {
    .reveal {
      animation: fade-in linear both;
      animation-timeline: view();
      animation-range: entry 0% entry 100%;
    }
  }
}

@keyframes fade-in {
  from { opacity: 0; translate: 0 2rem; }
}
```

---

## 26. View Transitions

The View Transitions API animates between two DOM states with a single call.

### 26.1 The basic usage

```js
document.startViewTransition(() => {
  // Any DOM mutation here is captured and animated
  container.innerHTML = newContent;
});
```

The browser:
1. Snapshots the old state.
2. Runs your callback.
3. Snapshots the new state.
4. Animates between them.

### 26.2 `view-transition-name`

```css
.card {
  view-transition-name: card-1;   /* each element needs a UNIQUE name */
}

.card:nth-child(2) { view-transition-name: card-2; }
```

> **Names must be unique** among rendered elements, or the transition is skipped with a console error.

### 26.3 Styling the transition

```css
::view-transition-old(root),
::view-transition-new(root) {
  animation-duration: 300ms;
}

/* Customize a specific named transition */
::view-transition-old(card-1) {
  animation: fade-out 200ms ease both;
}

::view-transition-new(card-1) {
  animation: fade-in 200ms ease both;
}
```

### 26.4 The pseudo-element tree

```
::view-transition
├── ::view-transition-group(*)
│   ├── ::view-transition-image-pair(*)
│   │   ├── ::view-transition-old(*)
│   │   └── ::view-transition-new(*)
│   └── ::view-transition-new(*)   (for groups with only one snapshot)
└── ::view-transition-new(*)
```

### 26.5 Group vs image-pair

| Pseudo | Purpose |
|---|---|
| `::view-transition-group(x)` | The wrapper that animates position and size |
| `::view-transition-image-pair(x)` | Contains the old and new snapshots |
| `::view-transition-old(x)` | The old snapshot |
| `::view-transition-new(x)` | The new snapshot |

### 26.6 Custom animations

```css
::view-transition-old(root) {
  animation: fade-out 200ms ease-in both;
  mix-blend-mode: normal;
}

::view-transition-new(root) {
  animation: fade-in 300ms ease-out both;
  mix-blend-mode: normal;
}

@keyframes fade-out {
  to { opacity: 0; }
}

@keyframes fade-in {
  from { opacity: 0; }
}
```

> **Set `mix-blend-mode: normal`** on the old/new snapshots — the default `plus-lighter` blending can look wrong with opacity animations.

### 26.7 `view-transition-class`

```css
.hero {
  view-transition-class: hero;
}

::view-transition-group(.hero) {
  animation-duration: 600ms;
}
```

Classes let you style a group of named transitions at once.

### 26.8 Cross-document view transitions

```css
@view-transition {
  navigation: auto;
}

@view-transition {
  navigation: auto;
  types: slide;
}
```

Requires same-origin navigation and is supported in Chromium and Safari.

### 26.9 `startViewTransition` with types and a callback

```js
const transition = document.startViewTransition({
  update: () => {
    renderNewState();
  },
  types: ['slide-forward'],
});

transition.ready.then(() => {
  console.log('The transition has started');
});

transition.finished.then(() => {
  console.log('The transition has completed');
});

transition.updateCallbackDone.catch((error) => {
  console.error('The update failed', error);
});
```

### 26.10 Skipping a transition

```js
if (matchMedia('(prefers-reduced-motion: reduce)').matches) {
  updateUI();
} else {
  document.startViewTransition(updateUI);
}
```

## 27. Filters, Blending & Masks

### 27.1 `filter`

```css
.element {
  filter: blur(4px);
  filter: brightness(1.2);
  filter: contrast(1.1);
  filter: grayscale(100%);
  filter: sepia(50%);
  filter: saturate(150%);
  filter: hue-rotate(90deg);
  filter: invert(100%);
  filter: opacity(0.5);
  filter: drop-shadow(0 4px 8px rgb(0 0 0 / 0.3));
}
```

Multiple filters apply **left to right**:

```css
/* Grayscale then sepia — a "vintage" look */
filter: grayscale(1) sepia(0.4);
```

> **`filter` creates a stacking context and a containing block** for fixed/absolute descendants. `filter: blur()` on a parent will break `position: fixed` children.

### 27.2 `backdrop-filter`

```css
.glass {
  background: rgb(255 255 255 / 0.5);
  backdrop-filter: blur(12px) saturate(180%);
  -webkit-backdrop-filter: blur(12px) saturate(180%);
}
```

The classic "frosted glass" effect. It blurs everything painted **behind** the element.

### 27.3 `mix-blend-mode`

```css
.hero {
  background: #3b82f6;
  isolation: isolate;   /* contain the blending */
}

.hero__text {
  mix-blend-mode: difference;
  color: white;
}
```

| Mode | Effect |
|---|---|
| `normal` | Default |
| `multiply` | Darken (multiply the colour values) |
| `screen` | Lighten |
| `overlay` | Contrast-preserving combination |
| `darken` / `lighten` | Per-channel min/max |
| `color-dodge` / `color-burn` | High-contrast lighten/darken |
| `hard-light` / `soft-light` | Light/dark variants |
| `difference` | Invert where they overlap |
| `exclusion` | Like difference but lower contrast |
| `hue` / `saturation` / `color` / `luminosity` | Non-separable modes |

**Always pair `mix-blend-mode` with `isolation: isolate`** on the container — otherwise the blending escapes and blends with the page background.

### 27.4 `background-blend-mode`

```css
.hero {
  background-image: url("/texture.png"), linear-gradient(135deg, #3b82f6, #f43f5e);
  background-blend-mode: overlay, normal;
}
```

### 27.5 `clip-path`

```css
.element {
  clip-path: polygon(50% 0%, 100% 100%, 0% 100%);
  clip-path: circle(40% at 50% 50%);
  clip-path: inset(10% 20% 10% 20%);
  clip-path: url(#clip-shape);
}
```

`clip-path` is animatable (unlike `clip`).

### 27.6 Masks

```css
.element {
  mask-image: url("/mask.svg");
  mask-size: cover;
  mask-position: center;
  mask-repeat: no-repeat;
  mask-composite: intersect;   /* add | subtract | intersect | exclude */
  -webkit-mask-image: url("/mask.svg");
}

/* Multiple masks */
.element {
  mask-image: url("/a.svg"), url("/b.svg");
  mask-composite: intersect;
}

/* Fade the edges of a scroller */
.fade-scroller {
  mask-image: linear-gradient(to bottom, transparent, black 10%, black 90%, transparent);
}
```

### 27.7 `shape-outside` — text wrapping around a shape

```css
.shape {
  float: left;
  width: 150px;
  height: 150px;
  shape-outside: circle(50%);
  shape-margin: 1rem;
  clip-path: circle(40%);
}
```

```css
/* An image with a transparent background can define the wrap shape */
.shape {
  shape-outside: url("/blob.svg");
}
```

### 27.8 `object-fit` and `object-position`

```css
img {
  width: 100%;
  height: 300px;
  object-fit: cover;      /* fill the box, preserving ratio, cropping */
  object-position: center; /* or: 50% 25% */
}
```

| `object-fit` | Behaviour |
|---|---|
| `fill` | Default — stretches, distorting the image |
| `contain` | Scales to fit entirely (letterboxing) |
| `cover` | Scales to fill, cropping the overflow |
| `none` | No scaling |
| `scale-down` | `none` or `contain`, whichever is smaller |

### 27.9 `image-rendering`

```css
.pixel-art {
  image-rendering: pixelated;   /* crisp nearest-neighbour scaling */
}
```

### 27.10 `border-image`

```css
.element {
  border-image: url("/border.png") 30 fill / 1rem round;
}
```

Rarely used, but worth knowing.

---

## 28. Accessibility

### 28.1 Focus indicators

```css
:focus-visible {
  outline: 2px solid var(--color-primary);
  outline-offset: 2px;
  border-radius: 2px;
}

/* Never remove the indicator without replacing it */
:focus:not(:focus-visible) {
  outline: none;
}
```

### 28.2 `prefers-reduced-motion`

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

### 28.3 `prefers-color-scheme`

```css
:root {
  color-scheme: light dark;
}

@media (prefers-color-scheme: dark) {
  :root {
    --bg: #0f172a;
    --text: #e2e8f0;
  }
}
```

### 28.4 `prefers-contrast`

```css
@media (prefers-contrast: more) {
  :root {
    --border: currentColor;
    --text: #000;
  }
}
```

### 28.5 `forced-colors` (Windows High Contrast)

```css
@media (forced-colors: active) {
  /* Let the system take over */
  .button {
    border: 1px solid ButtonBorder;
    background: ButtonFace;
    color: ButtonText;
  }

  /* Preserve a specific colour if you really must */
  .brand-mark {
    forced-color-adjust: none;
  }
}
```

**Never use `forced-color-adjust: none` lightly** — it removes the user's chosen colours, which is exactly what forced-colors mode is for.

### 28.6 `prefers-reduced-transparency`

```css
@media (prefers-reduced-transparency: reduce) {
  .glass {
    background: var(--color-surface);
    backdrop-filter: none;
  }
}
```

### 28.7 `prefers-reduced-data`

```css
@media (prefers-reduced-data: reduce) {
  .video-preview { display: none; }
}
```

### 28.8 Touch target sizing

```css
.button {
  min-height: 44px;   /* comfortable touch size: WCAG 2.5.5 (AAA) and Apple's guidance */
  min-width: 44px;    /* WCAG 2.5.8 (AA) only requires 24 × 24 CSS px */
  padding-inline: 1rem;
}
```

### 28.9 `pointer` media queries

```css
@media (pointer: coarse) {
  .card {
    /* Larger tap targets, no hover-only affordances */
  }
}
```

### 28.10 Visually hidden text

```css
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip-path: inset(50%);
  white-space: nowrap;
  border: 0;
}
```

### 28.11 Colour contrast

```css
/* ❌ Fails AA for normal text */
.muted { color: #a3a3a3; }

/* ✅ Passes AA */
.muted { color: #64748b; }
```

### 28.12 `prefers-reduced-motion` and view transitions

```js
const update = () => { /* … */ };

if (matchMedia('(prefers-reduced-motion: reduce)').matches) {
  update();
} else {
  document.startViewTransition(update);
}
```

---

## 29. Performance

### 29.1 Which properties are cheap?

| Property | Cost | Why |
|---|---|---|
| `transform`, `opacity` | ✅ **Compositor only** | Handled by the GPU; no layout or paint |
| `filter`, `backdrop-filter` | ⚠️ Paint-heavy | Repaints the element (and sometimes the backdrop) |
| `color`, `background-color`, `box-shadow` | ⚠️ Paint | Repaint, but no layout |
| `width`, `height`, `margin`, `padding`, `top` | ❌ **Layout** | Recalculates geometry for the subtree |
| `font-size` | ❌ Layout | Reflows everything |

**Rule: animate only `transform` and `opacity`.**

### 29.2 `content-visibility: auto`

```css
.card-list > * {
  content-visibility: auto;
  contain-intrinsic-size: auto 20rem;
}
```

The browser skips rendering offscreen content entirely. `contain-intrinsic-size` provides a placeholder size so the scrollbar doesn't jump.

```css
section {
  content-visibility: auto;
  contain-intrinsic-size: auto 500px;
}
```

### 29.3 `contain`

```css
.card {
  contain: layout style paint;   /* isolate the subtree's layout/style/paint */
}

.card {
  contain: content;   /* layout + style + paint + size */
}
```

| Value | Isolates |
|---|---|
| `layout` | Layout (the descendants can't affect the outside) |
| `style` | Counter and quote scoping |
| `paint` | Overflow and painting |
| `size` | Size (the element's size ignores its contents) |
| `content` | `layout` + `style` + `paint` |

### 29.4 `contain-intrinsic-size`

```css
.skeleton {
  content-visibility: auto;
  contain-intrinsic-size: 0 300px;
}
```

The two-value syntax is `auto <size>` — "remember the last real size, otherwise use 300px".

### 29.5 Avoiding layout thrash

```js
// ❌ Read then write, in a loop → layout thrashing
items.forEach((item) => {
  const height = item.offsetHeight;    // read → forces layout
  item.style.height = height + 10 + 'px';  // write → invalidates layout
});

// ✅ Batch reads, then batch writes
const heights = items.map((item) => item.offsetHeight);
items.forEach((item, i) => {
  item.style.height = heights[i] + 10 + 'px';
});
```

### 29.6 `will-change` — use it right

```css
/* ❌ Permanent will-change on many elements wastes GPU memory */
* { will-change: transform; }

/* ✅ Apply on interaction */
.card:hover {
  will-change: transform;
}
```

### 29.7 Reduce the number of DOM nodes

```css
/* A deep DOM tree costs layout and style recalculation time */
```

Prefer flat structures; avoid wrapper divs that exist only for styling when a modern selector can do the job.

### 29.8 `content-visibility` vs `display: none`

| | `display: none` | `content-visibility: auto` |
|---|---|---|
| Rendered | No | Only when near the viewport |
| In the accessibility tree | No | ✅ Yes |
| Find-in-page | No | ✅ Yes |
| Layout cost | None | Skipped when offscreen |
| Scrollbar space | Collapsed | Placeholder size |

**`content-visibility: auto` is better than `display: none` for long lists** — the content stays accessible and searchable.

### 29.9 CSS size budget

| Technique | Saving |
|---|---|
| Minification | ~20–30% |
| Remove unused CSS (PurgeCSS) | 50–90% on large sites |
| Logical property merging | ~5% |
| `@layer` + shared utilities | 10–20% |

### 29.10 Render-blocking CSS

```html
<!-- Normal: render-blocking -->
<link rel="stylesheet" href="styles.css" />

<!-- Non-blocking: loads in parallel, applied when ready -->
<link rel="stylesheet" href="styles.css" media="print" onload="this.media='all'" />
<noscript><link rel="stylesheet" href="styles.css" /></noscript>
```

### 29.11 `@import` is slow

```css
/* ❌ Each @import is a serial round trip */
@import url("base.css");
@import url("layout.css");
```

```html
<!-- ✅ Parallel <link> tags -->
<link rel="stylesheet" href="base.css" />
<link rel="stylesheet" href="layout.css" />
```

---

## 30. Architecture

### 30.1 The layer stack

```css
@layer reset, tokens, base, layout, components, utilities, overrides;
```

| Layer | Contains | Example |
|---|---|---|
| `reset` | Normalisation | `*, *::before { box-sizing: border-box }` |
| `tokens` | Custom properties | `--color-primary` |
| `base` | Element defaults | `body { font-family: … }` |
| `layout` | Page scaffolding | `.container`, `.grid` |
| `components` | Reusable widgets | `.button`, `.card` |
| `utilities` | Single-purpose overrides | `.mt-4`, `.hidden` |
| `overrides` | Last-resort exceptions | — |

### 30.2 BEM

```css
/* Block */
.card { }

/* Element */
.card__title { }
.card__body { }

/* Modifier */
.card--featured { }
.card--featured .card__title { }

/* State */
.card.is-open { }
```

```html
<div class="card card--featured is-open">
  <h3 class="card__title">Title</h3>
  <div class="card__body">…</div>
</div>
```

### 30.3 Utility-first

```html
<div class="flex items-center gap-3 p-4 rounded-lg bg-surface shadow-sm">
  <span class="text-sm font-medium">Label</span>
</div>
```

**When it works well:** large teams, design systems with many one-off combinations, highly responsive layouts.
**When it doesn't:** small projects, HTML that becomes unreadable, teams that don't want to learn a utility vocabulary.

### 30.4 CSS Modules

```css
/* Card.module.css */
.card {
  border-radius: 0.5rem;
}
```

```jsx
import styles from './Card.module.css';

<div className={styles.card}>…</div>
```

- Every class is hashed and scoped → zero collisions.
- Works with any framework or with plain HTML.
- Composes with global files via `@layer`.

### 30.5 CSS-in-JS

| Library | Notes |
|---|---|
| `styled-components` | Runtime, tagged templates, good DX |
| `@emotion/styled` | Similar, more configurable |
| `vanilla-extract` | **Zero-runtime** — compiles to CSS files at build time |
| `Panda CSS` | Build-time, token-based, supports atomic output |
| `linaria` | Zero-runtime, CSS-in-JS syntax |

**Trade-off:** CSS-in-JS gives you component-scoped styling with props, but adds runtime cost and breaks the plain-CSS mental model. Zero-runtime solutions (vanilla-extract, Panda, Tailwind v4, Astro's scoped styles) keep the performance of static CSS.

### 30.6 Tailwind CSS v4

```css
/* v4 is CSS-first — configuration lives in CSS */
@import "tailwindcss";

@theme {
  --color-brand: oklch(0.62 0.19 255);
  --font-display: "Inter", sans-serif;
  --radius-card: 0.75rem;
  --spacing-gutter: 1.5rem;
}

@layer components {
  .card {
    border-radius: var(--radius-card);
    padding: var(--spacing-gutter);
  }
}
```

```html
<div class="flex items-center gap-3 rounded-card bg-brand/10 p-4">
  Hello
</div>
```

### 30.7 Atomic CSS (e.g. Tachyons, UnoCSS)

One class per declaration. The HTML gets long, but the CSS file stays small and cacheable.

### 30.8 A component-scoped pattern with native CSS

```css
/* components/card.css */
@layer components {
  /* The WRAPPER is the container. An element cannot query itself:
     @container rules only match descendants of the container. */
  .card-slot {
    container-type: inline-size;
  }

  .card {
    display: grid;
    gap: 0.75rem;
    padding: 1rem;
    border-radius: 0.75rem;
    background: var(--surface);
  }

  @container (width > 24rem) {
    .card {
      grid-template-columns: 8rem 1fr;
      align-items: start;
    }
  }

  .card__title {
    font-weight: 600;
    font-size: 1.125rem;
  }
}
```

```html
<div class="card-slot">
  <article class="card">…</article>
</div>
```

### 30.9 Naming conventions

| Convention | Style | Example |
|---|---|---|
| BEM | `.block__element--modifier` | `.card__title--large` |
| SUIT | `.block-element--modifier` | `.card-title--large` |
| Utility | `.flex`, `.mt-4` | — |
| Atomic | `.d-flex`, `.mt-4` | — |
| Component-scoped | `.Card__title` | — |

**Pick one and be consistent.** Mixed conventions are worse than any single one.

### 30.10 Where to put the CSS

| Approach | File layout |
|---|---|
| One big file | `styles.css` |
| Split by concern | `base.css`, `layout.css`, `components.css` |
| Split by page | `home.css`, `about.css` |
| Co-located | `Card.css` next to `Card.tsx` |
| CSS Modules | `Card.module.css` |

For medium-sized apps, **split by concern** with layers is the sweet spot.

### 30.11 `!important` policy

```css
/* Only for genuine utilities */
.hidden { display: none !important; }
.visually-hidden { /* … */ }
```

Everything else should use layers.

### 30.12 A `stylelint` configuration

```json
{
  "extends": ["stylelint-config-standard", "stylelint-config-recess-order"],
  "rules": {
    "selector-not-notation": "complex",
    "custom-property-pattern": null,
    "declaration-property-value-no-unknown": true,
    "no-descending-specificity": null,
    "declaration-no-important": [true, { "severity": "warning" }]
  }
}
```

---

## 31. Tooling

### 31.1 Vite

```js
// vite.config.js
export default defineConfig({
  css: {
    modules: {
      localsConvention: 'camelCaseOnly',
      generateScopedName: '[name]__[local]__[hash:base64:5]',
    },
    devSourcemap: true,
    transformer: 'lightningcss',   // or 'postcss'
  },
});
```

### 31.2 PostCSS

```bash
npm install -D postcss postcss-nesting postcss-preset-env autoprefixer
```

```js
// postcss.config.js
export default {
  plugins: {
    'postcss-preset-env': { stage: 2, features: { 'nesting-rules': true } },
    'postcss-nesting': {},
    autoprefixer: {},
  },
};
```

### 31.3 Lightning CSS

Lightning CSS is an alternative to PostCSS — a single Rust-based tool that parses, transforms, and minifies. It's much faster and handles browser targets natively.

```bash
npx lightningcss-cli --targets ">= 0.25%" --minify input.css -o output.css   # the CLI is a separate package
```

```js
// Vite
export default defineConfig({
  css: { transformer: 'lightningcss' },
});
```

### 31.4 Autoprefixer

```bash
# Autoprefixer is a PostCSS plugin, not a CLI — run it through postcss-cli
npx postcss input.css --use autoprefixer -o output.css
```

Modern CSS needs very few prefixes, but Autoprefixer (or Lightning CSS) still earns its keep for `text-size-adjust`, `user-select`, `backdrop-filter` on Safari before 18, and older targets. Targets come from your `browserslist` config.

### 31.5 PostCSS plugins worth knowing

| Plugin | Purpose |
|---|---|
| `postcss-nesting` | Native nesting for older targets |
| `postcss-preset-env` | Use newer CSS today: picks the transforms below from your browser targets |
| `postcss-custom-media` | `@custom-media` → `@media` |
| `postcss-custom-properties` | Static fallbacks for custom properties (rarely needed now) |
| `postcss-media-minmax` | Range syntax (`width >= 40rem`) → `min-width` / `max-width` for old browsers |
| `autoprefixer` | Vendor prefixes |
| `cssnano` | Minification (or use Lightning CSS) |

### 31.6 CSS minification

```bash
# cssnano is also a PostCSS plugin
npx postcss input.css --use cssnano -o output.css
```

```js
// PostCSS in Vite
export default defineConfig({
  css: {
    postcss: {
      plugins: [cssnano({ preset: 'default' })],
    },
  },
});
```

### 31.7 PurgeCSS / content scanning

```bash
npx purgecss --content "./src/**/*.html" --css "./src/styles.css"
```

Modern Tailwind and UnoCSS do this automatically.

### 31.8 Stylelint

```bash
npx stylelint "src/**/*.css"
```

### 31.9 Formatting

```bash
npx prettier --write "src/**/*.css"
```

```json
{
  "singleQuote": false,
  "printWidth": 100
}
```

### 31.10 A full modern build setup

```bash
npm init -y
npm install -D vite lightningcss stylelint prettier
```

```js
// vite.config.js
import { defineConfig } from 'vite';

export default defineConfig({
  css: {
    transformer: 'lightningcss',
    lightningcss: {
      targets: { chrome: 111 << 16, firefox: 128 << 16, safari: 16 << 16 },
    },
  },
  build: {
    cssMinify: 'lightningcss',
  },
});
```

```json
// package.json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "lint:css": "stylelint \"src/**/*.css\"",
    "format": "prettier --write \"src/**/*.css\""
  }
}
```

### 31.11 VS Code settings for CSS

```json
{
  "editor.codeActionsOnSave": {
    "source.fixAll.stylelint": true
  },
  "css.validate": true,
  "css.lint.unknownAtRules": "ignore",
  "editor.formatOnSave": true,
  "[css]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  }
}
```

---

## 32. Common Mistakes & Anti-Patterns

### 32.1 Specificity and cascade mistakes

```css
/* ❌ The specificity war */
.nav .nav__item .nav__link.is-active.is-highlighted { color: red; }

/* ✅ Layers + :where() */
@layer components, utilities;
@layer components { .nav__link { color: inherit; } }
@layer utilities { .text-red { color: red; } }
```

### 32.2 Layout mistakes

```css
/* ❌ Flex items that won't shrink */
.row > * { flex: 1; }

/* ✅ */
.row > * { flex: 1; min-width: 0; }

/* ❌ Margin-based flex gaps (asymmetric, fragile) */
.item + .item { margin-top: 1rem; }

/* ✅ */
.row { display: flex; gap: 1rem; }

/* ❌ Fixed heights */
.card { height: 200px; }

/* ✅ */
.card { min-height: 200px; }
```

### 32.3 Responsive mistakes

```css
/* ❌ Desktop-first with max-width (harder to maintain) */
@media (max-width: 48rem) { … }

/* ✅ Mobile-first with min-width */
@media (width >= 48rem) { … }

/* ❌ Device-specific breakpoints */
@media (width >= 414px) { … }

/* ✅ Content-driven breakpoints */
@media (width >= 48rem) { … }
```

### 32.4 Animation mistakes

```css
/* ❌ Animating layout properties */
.panel { transition: height 300ms; }

/* ✅ */
.panel { transition: transform 300ms; }

/* ❌ Animating everything */
* { transition: all 300ms; }

/* ✅ */
.card { transition: opacity 200ms, transform 200ms; }

/* ❌ Forcing a scroll on load */
html { scroll-behavior: smooth; }

/* ✅ */
@media (prefers-reduced-motion: no-preference) {
  html { scroll-behavior: smooth; }
}
```

### 32.5 Typography mistakes

```css
/* ❌ Fixed px for body text — ignores the user's font-size setting */
body { font-size: 16px; }

/* ✅ */
body { font-size: 1rem; }

/* ❌ A fixed line-height on nested text */
body { line-height: 24px; }   /* inherited literally by children */

/* ✅ */
body { line-height: 1.5; }

/* ❌ The 62.5% hack */
html { font-size: 62.5%; }

/* ❌ Uppercase without adjusting letter-spacing */
.eyebrow { text-transform: uppercase; }

/* ✅ */
.eyebrow { text-transform: uppercase; letter-spacing: 0.08em; }
```

### 32.6 Colour mistakes

```css
/* ❌ Colour as the only signal */
.status-error { color: red; }

/* ✅ */
.status-error { color: var(--error); border-left: 3px solid currentColor; }
.status-error::before { content: '✕ '; }

/* ❌ Low-contrast grey */
.muted { color: #ccc; }

/* ✅ */
.muted { color: color-mix(in oklab, var(--text) 60%, var(--bg)); }
```

### 32.7 Performance mistakes

```css
/* ❌ Permanent will-change */
* { will-change: transform, opacity; }

/* ✅ */
.animating { will-change: transform; }

/* ❌ Animating box-shadow and filters on large elements */
.card { transition: box-shadow 300ms; }

/* ✅ Animate a pseudo-element's opacity instead */
.card::after {
  content: '';
  position: absolute;
  inset: 0;
  box-shadow: 0 8px 24px rgb(0 0 0 / 0.2);
  opacity: 0;
  transition: opacity 300ms;
}
.card:hover::after { opacity: 1; }
```

### 32.8 Architecture mistakes

```css
/* ❌ !important everywhere */
.title { font-size: 2rem !important; }
.page .title { font-size: 2rem !important; }

/* ✅ Use layers */

/* ❌ IDs for styling */
#nav { }

/* ✅ Classes */

/* ❌ Global class names without a convention */
.card { }  /* collides with another library's .card */
```

### 32.9 The `!important` escape hatch — justified uses

```css
/* Utility classes that must win */
.hidden { display: none !important; }
.invisible { visibility: hidden !important; }

/* Print overrides */
@media print {
  .no-print { display: none !important; }
}

/* Third-party overrides you can't control */
.third-party-widget .their-class { margin: 0 !important; }

/* Accessibility guarantees */
@media (prefers-reduced-motion: reduce) {
  * { animation-duration: 0.01ms !important; }
}
```

### 32.10 Common browser-support traps

| Feature | Trap |
|---|---|
| `backdrop-filter` | Needs the `-webkit-` prefix in Safari before 18 |
| `aspect-ratio` | Needs `height: auto` on images to preserve the ratio |
| `:has()` | Missing in Firefox before 121 and Safari before 15.4 — provide a fallback |
| `gap` in flexbox | Unsupported in Safari < 14.1 |
| `position: sticky` | Broken by an ancestor with `overflow: hidden` |
| `min()` / `max()` / `clamp()` | Safe everywhere now; a unitless `0` inside them is invalid — write `0px` |
| `inset` | Fallback to `top`/`right`/`bottom`/`left` if supporting old browsers |
| `subgrid` | Needs Firefox 71+, Chrome 117+, Safari 16+ |
| `field-sizing` | Not yet in every engine — keep a `rows` / `min-height` fallback |
| Scroll-driven animations | Only recently in Safari (26) and Firefox — wrap in `@supports (animation-timeline: scroll())` |

### 32.11 Debugging techniques

```css
/* Add a debug outline to everything */
* {
  outline: 1px solid red;
}

/* Outline only the elements matching a selector */
*:has(.card) { outline: 2px solid blue; }
```

**DevTools:**
- **Inspect → Computed**: shows the final resolved value (and which rule won).
- **Styles pane**: struck-through declarations are overridden; hover a declaration to highlight the matching elements.
- **Flexbox/Grid overlays**: toggle the grid/track overlay.
- **Rendering → Paint flashing**: shows what's being repainted.
- **Rendering → Layer borders**: shows compositor layers.
- **Performance panel**: record a trace and look for long "Recalculate Style" or "Layout" tasks.

---

## 33. Cheat Sheet

### 33.1 The reset

```css
*, *::before, *::after { box-sizing: border-box; }
* { margin: 0; }
img, svg, video, canvas { display: block; max-width: 100%; }
```

### 33.2 Selectors

```
*                .class              #id
element          [attr] [attr="v"]    [attr^="v"] [attr$="v"] [attr*="v"]
:hover :focus :focus-visible :active :disabled :checked :required :valid :invalid
:first-child :last-child :nth-child(2n+1) :only-child :empty
:not(.x) :is(.a,.b) :where(.a,.b) :has(.x) :root
::before ::after ::marker ::placeholder ::selection ::first-line ::part()
```

### 33.3 Combinators

```
descendant (space)   child (>)   adjacent (+)   general sibling (~)
```

### 33.4 Layout

```css
display: block | inline | inline-block | flex | grid | contents | flow-root | none;
position: static | relative | absolute | fixed | sticky;
```

### 33.5 Box model

```css
box-sizing: content-box | border-box;
margin: <top> <right> <bottom> <left>;
padding: <top> <right> <bottom> <left>;
border: <width> <style> <color>;
border-radius: <radius>;
```

### 33.6 Sizing

```css
width / height / min-* / max-* / aspect-ratio
inline-size / block-size
min-content / max-content / fit-content()
```

### 33.7 Units

```
px  em  rem  ch  ex  lh  rcap
vw  vh  vmin  vmax  svw  svh  lvw  lvh  dvw  dvh
cqw  cqh  cqi  cqb  cqmin  cqmax
%  fr
```

### 33.8 Functions

```css
calc()  min()  max()  clamp()  round()  mod()  rem()
var()   env()  attr()  url()   image()  image-set()  cross-fade()
```

### 33.9 Colours

```css
#rgb  #rrggbb  #rrggbbaa
rgb()  hsl()  hwb()  lab()  lch()  oklab()  oklch()  color()
color-mix(in oklab, a 50%, b)
light-dark(#fff, #000)
currentColor
```

### 33.10 Flexbox

```css
flex-direction: row | column | row-reverse | column-reverse;
flex-wrap: nowrap | wrap;
flex: <grow> <shrink> <basis>;
justify-content: flex-start | center | flex-end | space-between | space-around | space-evenly;
align-items: stretch | flex-start | center | flex-end | baseline;
align-content: <distribute lines>;
gap: <row-gap> <column-gap>;
order: <n>;
```

### 33.11 Grid

```css
grid-template-columns: repeat(3, 1fr);
grid-template-rows: auto 1fr;
grid-template-areas: "a b" "c d";
grid-auto-flow: row | column | dense;
grid-auto-columns / grid-auto-rows;
gap / row-gap / column-gap;
justify-items / align-items / justify-content / align-content / place-items / place-content;
grid-column / grid-row: <start> / <end> | span <n>;
```

### 33.12 Responsive

```css
@media (width >= 48rem) { … }
@media (width < 48rem) { … }
@media (prefers-color-scheme: dark) { … }
@media (prefers-reduced-motion: reduce) { … }
@media (hover: hover) { … }
@media (pointer: coarse) { … }
@media print { … }

@supports (display: grid) { … }
@container (width > 30rem) { … }
```

### 33.13 Motion

```css
transition: <property> <duration> <easing> <delay>;
transform: translate() rotate() scale() skew();
transition-timing-function: ease | linear | cubic-bezier() | steps() | linear();
@keyframes name { from {} to {} }
animation: <name> <duration> <easing> <delay> <count> <direction> <fill>;
animation-timeline: scroll() | view() | --name;
```

### 33.14 Cascade control

```css
@layer reset, base, components, utilities;
:where(.x) { }       /* zero specificity */
:is(.a, .b) { }     /* most specific argument */
@property --x { syntax: '<length>'; inherits: false; initial-value: 0px; }
```

### 33.15 Logical properties

```css
margin-inline / margin-block / padding-inline / padding-block
inset-inline / inset-block
border-inline-start / border-block-end
inline-size / block-size
text-align: start | end
```

---

## 34. Further Reading

### Specifications

- [CSS Specifications (W3C)](https://www.w3.org/Style/CSS/)
- [MDN CSS Reference](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference) — the best practical reference
- [CSS Cascading 5 (Layers)](https://www.w3.org/TR/css-cascade-5/)
- [CSS Nesting](https://www.w3.org/TR/css-nesting-1/)
- [CSS Scoping (`@scope`)](https://drafts.csswg.org/css-scoping-1/)
- [CSS Grid Layout 2](https://drafts.csswg.org/css-grid-2/)
- [CSS Color 4](https://www.w3.org/TR/css-color-4/)

### Learn

- [web.dev Learn CSS](https://web.dev/learn/css)
- [MDN CSS Learning Area](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics)
- [CSS-Tricks — Almanac](https://css-tricks.com/almanac/) — property reference
- [Every Layout](https://every-layout.dev/) — layout patterns, by Heydon Pickering and Andy Bell
- [Josh Comeau — Interactive Lessons](https://www.joshwcomeau.com/) — the best interactive CSS explanations
- [web.dev CSS Layout Guide](https://web.dev/learn/css/layout)

### Reference

- [Can I Use](https://caniuse.com/) — browser support tables
- [MDN Browser Compatibility Data](https://github.com/mdn/browser-compat-data)
- [Baseline](https://web.dev/baseline) — "is this safe to use everywhere?"

### Accessibility

- [WCAG 2.2 Quick Reference](https://www.w3.org/WAI/WCAG22/quickref/)
- [Inclusive Components](https://inclusive-components.design/)
- [The A11Y Project](https://www.a11yproject.com/)

### Performance

- [web.dev Rendering Performance](https://web.dev/articles/rendering-performance)
- [MDN Performance Guide](https://developer.mozilla.org/en-US/docs/Web/Performance)

---

## Appendix A: A complete component stylesheet

```css
/* ========== Tokens ========== */
@layer tokens {
  :root {
    --brand-500: oklch(0.62 0.19 255);
    --brand-600: oklch(0.55 0.2 255);
    --brand-700: oklch(0.48 0.2 255);

    --neutral-0: oklch(1 0 0);
    --neutral-50: oklch(0.985 0.002 250);
    --neutral-200: oklch(0.92 0.006 250);
    --neutral-500: oklch(0.55 0.02 250);
    --neutral-900: oklch(0.21 0.02 260);

    --surface: var(--neutral-50);
    --text: var(--neutral-900);
    --text-muted: color-mix(in oklab, var(--text) 65%, var(--surface));
    --border: color-mix(in oklab, var(--text) 12%, transparent);
    --brand: var(--brand-600);

    --space-1: 0.25rem;
    --space-2: 0.5rem;
    --space-3: 0.75rem;
    --space-4: 1rem;
    --space-6: 1.5rem;

    --radius-sm: 0.375rem;
    --radius-md: 0.5rem;
    --radius-lg: 0.75rem;

    --shadow-sm: 0 1px 2px rgb(0 0 0 / 0.06);
    --shadow-md: 0 4px 12px rgb(0 0 0 / 0.1);

    --font-sans: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
    --font-mono: ui-monospace, SFMono-Regular, Menlo, monospace;

    --duration-fast: 150ms;
    --duration-base: 250ms;
    --ease-out: cubic-bezier(0.22, 1, 0.36, 1);
  }

  @media (prefers-color-scheme: dark) {
    :root {
      --surface: oklch(0.21 0.02 260);
      --text: oklch(0.97 0.005 250);
      --brand: var(--brand-500);
    }
  }
}

/* ========== Base ========== */
@layer base {
  * {
    box-sizing: border-box;
  }

  body {
    margin: 0;
    background: var(--surface);
    color: var(--text);
    font-family: var(--font-sans);
    line-height: 1.6;
    -webkit-font-smoothing: antialiased;
  }

  :focus-visible {
    outline: 2px solid var(--brand);
    outline-offset: 2px;
  }
}

/* ========== Components ========== */
@layer components {
  .btn {
    --btn-bg: var(--brand);
    --btn-fg: white;

    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: var(--space-2);
    min-height: 2.75rem;
    padding: var(--space-2) var(--space-4);
    border: 1px solid transparent;
    border-radius: var(--radius-md);
    background: var(--btn-bg);
    color: var(--btn-fg);
    font: inherit;
    font-weight: 500;
    text-decoration: none;
    cursor: pointer;
    transition: background-color var(--duration-fast) ease,
                transform var(--duration-fast) ease;
  }

  .btn:hover {
    --btn-bg: color-mix(in oklab, var(--brand) 88%, black);
  }

  .btn:active {
    transform: translateY(1px);
  }

  .btn:disabled {
    opacity: 0.55;
    cursor: not-allowed;
  }

  .btn--secondary {
    --btn-bg: transparent;
    --btn-fg: var(--text);
    border-color: var(--border);
  }

  /* Wrap each card in .card-slot — the container must be an ancestor of .card */
  .card-slot {
    container-type: inline-size;
  }

  .card {
    display: grid;
    gap: var(--space-3);
    padding: var(--space-4);
    border: 1px solid var(--border);
    border-radius: var(--radius-lg);
    background: var(--surface);
    box-shadow: var(--shadow-sm);
  }

  .card__title {
    margin: 0;
    font-size: 1.125rem;
    font-weight: 600;
    text-wrap: balance;
  }

  .card__body {
    margin: 0;
    color: var(--text-muted);
  }

  @container (width > 22rem) {
    .card {
      grid-template-columns: 8rem 1fr;
      align-items: start;
    }
  }

  .field {
    display: grid;
    gap: var(--space-2);
  }

  .field__label {
    font-weight: 500;
  }

  .field__input {
    padding: var(--space-2) var(--space-3);
    border: 1px solid var(--border);
    border-radius: var(--radius-sm);
    background: var(--surface);
    font: inherit;
    color: inherit;
  }

  .field__input:focus-visible {
    border-color: var(--brand);
    outline: 2px solid var(--brand);
    outline-offset: 1px;
  }

  .field__hint {
    font-size: 0.875rem;
    color: var(--text-muted);
  }
}

/* ========== Utilities ========== */
@layer utilities {
  .sr-only {
    position: absolute;
    width: 1px;
    height: 1px;
    padding: 0;
    margin: -1px;
    overflow: hidden;
    clip-path: inset(50%);
    white-space: nowrap;
    border: 0;
  }

  .hidden { display: none !important; }
  .stack > * + * { margin-block-start: var(--space-4); }
}
```

## Appendix B: Feature detection in CSS

```css
/* Feature queries */
@supports (display: grid) { }
@supports (gap: 1rem) { }
@supports (container-type: inline-size) { }
@supports (color: oklch(0.5 0.1 200)) { }
@supports selector(:has(a)) { }
@supports (animation-timeline: scroll()) { }
@supports (transition-behavior: allow-discrete) { }
@supports (backdrop-filter: blur(1px)) { }

/* Fallback pattern */
.card {
  display: grid;
  grid-template-columns: 1fr;
}

@supports (grid-template-columns: subgrid) {
  .card {
    grid-template-columns: subgrid;
  }
}

/* Progressive enhancement for :has() */
.card { padding: 1rem; }

@supports selector(:has(img)) {
  .card:has(img) { padding: 0; }
}
```

```js
// Runtime detection
const supports = (property, value) =>
  CSS.supports(property, value);

console.log('subgrid:', supports('grid-template-columns', 'subgrid'));
console.log('container queries:', supports('container-type', 'inline-size'));
console.log('has():', CSS.supports('selector(:has(a))'));
```

## Appendix C: A responsive layout cheat sheet

```css
/* Fluid container */
.container {
  width: min(100% - 2rem, 72rem);
  margin-inline: auto;
}

/* Fluid type */
h1 { font-size: clamp(2rem, 1.2rem + 3.5vw, 4rem); }

/* Fluid spacing */
.section { padding-block: clamp(2rem, 1.4rem + 3vw, 5rem); }

/* Auto-fitting grid */
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 18rem), 1fr));
  gap: 1.5rem;
}

/* Responsive without media queries */
.hero {
  display: grid;
  gap: 2rem;
  align-items: center;
}

@container (width > 40rem) {
  .hero { grid-template-columns: 1fr 1fr; }
}

/* Safe area */
.footer {
  padding-bottom: max(1rem, env(safe-area-inset-bottom));
}

/* Sticky header with correct scroll offset */
.header {
  position: sticky;
  top: 0;
  z-index: 100;
  background: rgb(255 255 255 / 0.8);
  backdrop-filter: blur(10px);
}

:target {
  scroll-margin-block-start: 5rem;
}
```

---

*End of the CSS guide. Next: `guides/JavaScript.md`.*
