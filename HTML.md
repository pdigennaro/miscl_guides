# The Complete HTML Guide

> Everything you need to write modern, semantic, accessible, performant HTML — from first principles to the cutting-edge platform features.

---

## Table of Contents

1. [What HTML Actually Is](#1-what-html-actually-is)
2. [Setting Up Your Environment](#2-setting-up-your-environment)
3. [Document Anatomy](#3-document-anatomy)
4. [Elements, Tags & Nesting](#4-elements-tags--nesting)
5. [Attributes](#5-attributes)
6. [Text, Entities & Unicode](#6-text-entities--unicode)
7. [Semantic HTML & Document Outline](#7-semantic-html--document-outline)
8. [Text-Level Elements](#8-text-level-elements)
9. [Lists](#9-lists)
10. [Links](#10-links)
11. [Images & Responsive Images](#11-images--responsive-images)
12. [Tables](#12-tables)
13. [Forms — Part 1: Structure](#13-forms--part-1-structure)
14. [Forms — Part 2: Inputs in Depth](#14-forms--part-2-inputs-in-depth)
15. [Forms — Part 3: Validation & Submission](#15-forms--part-3-validation--submission)
16. [Embedded & Media Content](#16-embedded--media-content)
17. [Canvas](#17-canvas)
18. [SVG](#18-svg)
19. [MathML](#19-mathml)
20. [The `<head>`: Metadata, SEO & Social](#20-the-head-metadata-seo--social)
21. [Resource Loading & Performance Hints](#21-resource-loading--performance-hints)
22. [Scripts, Modules & Import Maps](#22-scripts-modules--import-maps)
23. [Accessibility (a.k.a. a11y)](#23-accessibility-aka-a11y)
24. [ARIA in Depth](#24-aria-in-depth)
25. [Internationalization](#25-internationalization)
26. [Security & Privacy](#26-security--privacy)
27. [HTML Performance](#27-html-performance)
28. [Web Components](#28-web-components)
29. [Modern Platform Features](#29-modern-platform-features)
30. [The DOM: Scripting Your Document](#30-the-dom-scripting-your-document)
31. [Progressive Enhancement](#31-progressive-enhancement)
32. [Common Mistakes & Anti-Patterns](#32-common-mistakes--anti-patterns)
33. [Tooling, Validation & Workflow](#33-tooling-validation--workflow)
34. [Cheat Sheet](#34-cheat-sheet)
35. [Further Reading](#35-further-reading)

---

## 1. What HTML Actually Is

HTML (HyperText Markup Language) is the **default markup language for documents designed to be displayed in a browser**. It is a *markup* language, not a programming language: its job is to describe the **structure and meaning** of content, not how it should look or behave.

> **The core idea:** HTML describes *what things are*, CSS describes *how they look*, JavaScript describes *how they behave*.

That separation is called the **separation of concerns**, and it is the single most important idea in this guide. Every technique below either protects that separation or deliberately bends it for a good reason.

### 1.1 Why semantics matter

Consider two ways of rendering a page:

```html
<!-- ❌ Non-semantic: div soup -->
<div class="header">
  <div class="nav"><a href="/">Home</a> <a href="/about">About</a></div>
</div>
<div class="main">
  <div class="h1"><b>Welcome</b></div>
  <div class="p">Some text.</div>
</div>
```

```html
<!-- ✅ Semantic: the browser and assistive tech understand it -->
<header>
  <nav aria-label="Main">
    <a href="/">Home</a>
    <a href="/about">About</a>
  </nav>
</header>
<main>
  <h1>Welcome</h1>
  <p>Some text.</p>
</main>
```

The second version costs the same to write but buys you, for free:

| Benefit | What it means in practice |
|---|---|
| **Accessibility** | Screen readers announce "navigation landmark", "heading level 1" automatically. You never hand-roll `role="navigation"`. |
| **SEO** | Search engines understand page structure, heading hierarchy, and article boundaries. |
| **Browser behavior** | `<details>` toggles, `<dialog>` traps focus, `<table>` exposes a data grid to the a11y tree, `<video>` gets a native player. |
| **Maintainability** | `header` still means "the top of this thing", even when you use it 12 times per page. |
| **Styling** | `header` gives you a hook with zero specificity wars and zero `.header-header-tall` naming disasters. |
| **Resilience** | A CSS failure or a JS crash degrades a semantic document gracefully. |

### 1.2 The three layers of the platform

```
┌─────────────────────────────────────────────────────────────┐
│  HTML   →  structure & meaning    (what it is)              │
│  CSS    →  presentation          (how it looks)             │
│  JS     →  behavior              (what it does)             │
└─────────────────────────────────────────────────────────────┘
           All three are one document, one origin,
           one accessibility tree, one performance budget.
```

### 1.3 The spec, honestly

HTML is standardized by the **WHATWG** (Web Hypertext Application Technology Working Group). The living spec is [html.spec.whatwg.org/multipage](https://html.spec.whatwg.org/multipage/) — it is *the* authority, not the W3C's older HTML 4.01 / XHTML documents.

You will see three "versions" mentioned in the wild:

| Version | Status | Use it? |
|---|---|---|
| HTML 4.01 (1999) | Obsolete | ❌ No. Legacy reference only. |
| XHTML 1.0 / 1.1 | Obsolete as a recommendation | ❌ No. |
| **HTML Living Standard** | Current | ✅ Yes. This is what every browser implements today. |

"HTML5" is now just a colloquial name for the Living Standard. It has no version number anymore — features get added continuously.

---

## 2. Setting Up Your Environment

### 2.1 The minimal modern setup

You need three things: an editor, a local server, and a browser devtools panel.

**Editor — VS Code (recommended)**

Install these extensions:
- **Live Server** (ritwickdey) — serves the folder over HTTP with live reload
- **Emmet** (built into VS Code) — abbreviation-based HTML expansion
- **HTML Hint / html-validate** — inline linting
- **Prettier** — opinionated formatting
- **EditorConfig** — consistent whitespace across a team

**Local server** — Live Server covers it, but the modern built-in alternative is one command:

```bash
# Python (already on most Linux/macOS)
python3 -m http.server 5173

# Node (npx, no install)
npx serve .

# PHP
php -S localhost:8000
```

> **Why a server and not `file://`?** `file://` blocks `fetch()` and ES modules (CORS/origin rules), disables service workers, and behaves differently for `localStorage` partitioning. Never ship or debug via `file://`.

### 2.2 Emmet: write HTML at speed

Type the abbreviation, press `Tab`:

| Abbreviation | Expands to |
|---|---|
| `!` | Full HTML5 boilerplate |
| `html:5` | Full HTML5 boilerplate |
| `div>p*3` | `<div><p></p><p></p><p></p></div>` |
| `ul>li.item*5` | `<ul><li class="item"></li>×5</ul></ul>` |
| `a[href="https://x.com"]{Link}` | `<a href="https://x.com">Link</a>` |
| `input:checkbox` | `<input type="checkbox" id="check1">` |
| `form#signup.large` | `<form id="signup" class="large"></form>` |

### 2.3 A page template to start from

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>Page title — Site name</title>
    <meta name="description" content="A concise summary of this page." />
    <link rel="stylesheet" href="styles.css" />
  </head>
  <body>
    <!-- content -->
    <script type="module" src="main.js"></script>
  </body>
</html>
```

---

## 3. Document Anatomy

### 3.1 The skeleton

```html
<!doctype html>            <!-- 1. Doctype: tells the browser to use standards mode -->
<html lang="en">           <!-- 2. Root element: the document element -->
  <head>                  <!-- 3. Metadata: not rendered -->
    <meta charset="utf-8" />
    <title>My Page</title>
  </head>
  <body>                  <!-- 4. Content: everything the user sees -->
    <h1>Hello</h1>
  </body>
</html>
```

### 3.2 The doctype

```html
<!doctype html>
```

This is **not** an HTML element and **not** a tag. It is a document-type declaration that switches the browser into **standards mode** (as opposed to *quirks mode*, which emulates the buggy behavior of 1999 browsers).

- It is **mandatory** in practice. Without it, **every** browser — including current ones — falls back to quirks mode, and your CSS (box sizing, table and image layout, percentage heights) behaves differently.
- It must come first in the file. Only whitespace and comments may precede it — anything else (text, another tag) triggers quirks mode. Putting it on line 1 is the simplest rule.
- It is case-insensitive: `<!DOCTYPE html>` and `<!doctype html>` are equivalent.
- **There is no "HTML5 doctype" vs "XHTML doctype"** — both HTML5 and XHTML5 use `<!doctype html>`. (XHTML5 additionally requires self-closing tags and `application/xhtml+xml` MIME type; almost nobody does this.)

```html
<!-- ❌ Old, unnecessary, and a source of bugs -->
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
  "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
```

### 3.3 `<html>` — the root element

```html
<html lang="en" dir="ltr">
```

| Attribute | Purpose |
|---|---|
| `lang` | **Required.** The primary language of the document. Drives font selection, hyphenation, screen-reader pronunciation, and translation prompts. Use BCP 47 tags: `en`, `en-GB`, `zh-Hans`, `pt-BR`. |
| `dir` | Text direction: `ltr` (left-to-right) or `rtl` (right-to-left). Optional — the default is `ltr`. |
| `class`, `id`, `data-*` | Usual global attributes. |

> **Never omit `lang`.** A page without `lang` is read by screen readers using the user's default voice, which may be a completely wrong language. It is also a WCAG 3.1.1 failure.

### 3.4 `<head>` — metadata

Contains everything about the page *except* the visible content:

```html
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>HTML Guide</title>

  <link rel="stylesheet" href="styles.css" />
  <link rel="icon" href="/favicon.svg" type="image/svg+xml" />
  <link rel="canonical" href="https://example.com/guide/html" />

  <meta name="description" content="A complete guide to modern HTML." />
  <meta name="robots" content="index, follow" />
  <meta property="og:title" content="The Complete HTML Guide" />
  <meta property="og:type" content="article" />
  <meta property="og:url" content="https://example.com/guide/html" />
  <meta property="og:image" content="https://example.com/og.png" />
  <meta name="twitter:card" content="summary_large_image" />

  <script type="application/ld+json">
    { "@context": "https://schema.org", "@type": "TechArticle", "headline": "The Complete HTML Guide" }
  </script>

  <script type="module" src="main.js"></script>
</head>
```

**Order matters.** The `charset` declaration must be within the **first 1024 bytes** of the document so the parser can pick the encoding before it decodes anything else. The `viewport` meta should come early too.

### 3.5 `<body>` — content

Everything the user perceives. Modern HTML puts **only** content here; metadata lives in `<head>`. (You *can* move metadata elements into `<body>` — `<meta>`, `<link>`, `<title>`, `<style>`, `<script>` are all allowed there — but it's rarely a good idea. The one common exception is a `<script>` placed right before the content it manipulates.)

```html
<body>
  <header>…</header>
  <main>…</main>
  <footer>…</footer>
</body>
```

---

## 4. Elements, Tags & Nesting

### 4.1 Vocabulary

- **Element** — a component defined by the spec (`<p>`, `<a>`, `<button>`).
- **Tag** — the syntactic markers used to write an element: start tag `<p>`, end tag `</p>`.
- **Void element** — an element with no content and no end tag: `<br>`, `<img>`, `<input>`, `<meta>`, `<link>`, `<hr>`.
- **Raw text element** — content is not parsed as markup: `<script>`, `<style>`.
- **Escapable raw text element** — similar, but entities are honored: `<textarea>`, `<title>`.
- **Foreign content** — embedded namespaces (SVG, MathML) where parsing rules differ.

```html
<!-- Void elements: no end tag. The trailing slash is optional and ignored;
     this guide writes it for consistency with JSX and formatters. -->
<meta charset="utf-8" />
<img src="logo.png" alt="Company logo" />
<input type="text" name="q" />

<!-- Normal elements need an end tag. A slash does NOT self-close them:
     <div /> is parsed as an opening <div>. -->
<p>Paragraph.</p>
<div>Block.</div>
```

### 4.2 Void elements (complete list)

```html
<area> <base> <br> <col> <embed> <hr> <img> <input>
<link> <meta> <source> <track> <wbr>
```

(`<param>` is also parsed as a void element, but it is obsolete along with the plugins it configured.)

### 4.3 Nesting rules

HTML has **content models**: not every element may contain every other.

```html
<!-- ✅ Correct: flow content can contain phrasing content -->
<p>You can <strong>bold</strong> and <em>italicize</em> inside a paragraph.</p>

<!-- ❌ Invalid: block content inside a paragraph. The parser will close <p> early. -->
<p>
  <div>A div inside a p</div>
</p>

<!-- ❌ Invalid: anchors cannot nest -->
<a href="/one">One</a>
<a href="/two">Two</a>  <!-- works -->

<a href="/one">
  <a href="/two">Two</a>  <!-- ❌ parser splits this -->
</a>
```

**Key content models:**

| Model | May contain | Examples |
|---|---|---|
| **Flow content** | Almost anything | `<div>`, `<section>`, `<article>`, `<main>` |
| **Phrasing content** | Text and inline elements only | `<span>`, `<a>`, `<strong>`, `<img>`, `<button>` |
| **Heading content** | Phrasing content, no nested headings | `<h1>`–`<h6>` |
| **Embedded content** | `<img>`, `<iframe>`, `<svg>`, `<object>`, `<video>` | — |
| **Interactive content** | `<a>`, `<button>`, `<input>`, `<select>`, `<textarea>`, `<label>`, `<details>` | — |

### 4.4 Optional end tags

HTML5 lets you omit end tags in unambiguous cases (`</li>`, `</p>`, `</td>`…). **Do it anyway** — explicit closing tags are clearer, and they keep the DOM predictable when you generate HTML programmatically.

```html
<!-- Legal but discouraged -->
<ul>
  <li>One
  <li>Two
</ul>

<!-- Recommended -->
<ul>
  <li>One</li>
  <li>Two</li>
</ul>
```

### 4.5 Case, whitespace, and formatting

- Tag names are **case-insensitive** in HTML: `<DIV>` === `<div>`.
- Attribute names are case-insensitive; **attribute values are case-sensitive** (`alt="Home"` ≠ `alt="home"`).
- The parser always produces **lowercase** tag and attribute names in the DOM.
- **Whitespace is generally insignificant** — HTML collapses runs of whitespace into a single space.
- Inside `<pre>`, `<textarea>`, and `<script>`/`<style>`, whitespace is preserved.

```html
<!-- These render identically -->
<p>Hello    world</p>
<p>Hello world</p>
```

To force a line break or preserve space, you need elements or CSS:

```html
<br />        <!-- explicit break -->
&nbsp;       <!-- non-breaking space -->
&emsp;       <!-- em space -->
white-space: pre;   <!-- CSS: preserve whitespace -->
```

### 4.6 Comments

```html
<!-- A normal comment -->
<!--
  A multi-line comment.
  Useful for annotating sections.
-->
```

Comments **cannot** be nested. The first `-->` always closes the comment.

> **Never comment out code with `<!-- -->`** to disable it. Use `<!-- HTML comments -->` only for human notes, and comment out *markup* with `<template>` or by removing the nodes in JS. For script comments, use `//` and `/* */`.

---

## 5. Attributes

### 5.1 The three forms

```html
<!-- Boolean attribute: present = true, absent = false -->
<input type="checkbox" checked />
<input type="checkbox" checked="checked" />   <!-- same thing, legacy style -->
<input type="checkbox" checked="false" />     <!-- ❌ STILL true! -->

<!-- Quoted value: always use double quotes (or single) -->
<div class="card" data-id="42"></div>

<!-- Unquoted value: technically legal, but never do it -->
<div class=card></div>   <!-- ❌ breaks if the value has spaces -->
```

> **Rule of thumb:** always quote attribute values. Always use double quotes for consistency.

### 5.2 Boolean attributes (complete list in common use)

`allowfullscreen`, `async`, `autofocus`, `autoplay`, `checked`, `controls`, `default`, `defer`, `disabled`, `formnovalidate`, `hidden`, `inert`, `ismap`, `itemscope`, `loop`, `multiple`, `muted`, `nomodule`, `novalidate`, `open`, `playsinline`, `readonly`, `required`, `reversed`, `selected`.

```html
<button disabled>Can't touch this</button>
<script src="app.js" defer></script>
<details open>
  <summary>Open by default</summary>
  …
</details>
```

### 5.3 Global attributes

Available on **every** HTML element:

| Attribute | Notes |
|---|---|
| `id` | Unique document-wide identifier. Must not contain spaces. |
| `class` | Space-separated list of style hooks. |
| `style` | Inline CSS. Use sparingly — hard to maintain, hard to override. |
| `title` | Advisory tooltip. **Not** a substitute for a visible label. |
| `lang` | Language of the element's content. |
| `dir` | `ltr` / `rtl` / `auto`. |
| `hidden` | Hides the element (and removes it from the a11y tree). CSS `display` overrides it. |
| `inert` | Makes the subtree non-interactive and hidden from the a11y tree. |
| `tabindex` | Tab order control. `0` = natural, `-1` = focusable but not tabbable, `>0` = explicit order. |
| `accesskey` | Keyboard shortcut (legacy; use carefully). |
| `autocapitalize`, `autocorrect`, `spellcheck`, `translate` | Input/text behaviors. |
| `contenteditable` | Makes the element editable; `true`, `false`, `plaintext-only`. |
| `draggable` | `true` / `false` / `auto`. |
| `popover` | Makes the element a popover, shown in the top layer (§29.1). |
| `enterkeyhint` | Virtual-keyboard return label: `done`, `go`, `search`, `send`… |
| `inputmode` | Virtual keyboard layout hint: `text`, `numeric`, `tel`, `email`, `url`, `search`, `decimal`. |
| `is` | Custom built-in element (upgrade path). |
| `itemid`, `itemprop`, `itemref`, `itemscope`, `itemtype` | Microdata (see §21). |
| `nonce` | CSP nonce for inline `<script>`/`<style>`. |
| `part` | Exposes the element to Shadow DOM `::part()` styling. |
| `popover` | Makes the element a popover (`auto` / `manual` / `hint`). |
| `slot` | Assigns the element to a named shadow slot. |
| `exportparts` | Exposes internal parts for outer styling. |

### 5.4 Data attributes

```html
<article data-post-id="8421" data-category="guides" data-draft="false">
  <h2>Semantic HTML</h2>
</article>
```

```js
const card = document.querySelector('article');
card.dataset.postId;     // "8421"  (camelCase)
card.dataset.category;   // "guides"
card.dataset.draft;      // "false"  (always a string!)
```

Rules:
- Always `data-*` (lowercase prefix). `data-post-id` → `dataset.postId`.
- The value is **always a string** — even `"false"`, `"0"`, `"null"`. Parse explicitly.
- Don't encode complex data in data attributes. Use JSON in a `<script type="application/json">` if you need structure, and validate it.
- Data attributes are *not* for styling or behavior contracts — they are a general-purpose hook for JS and frameworks.

### 5.5 ARIA in attributes

```html
<button aria-pressed="false" aria-describedby="tip-1">Sound</button>
<p id="tip-1">Toggles notification sounds</p>
```

Full coverage in [§24](#24-aria-in-depth).

---

## 6. Text, Entities & Unicode

### 6.1 Character references

Reserved characters must be escaped when they appear as literal text:

| Character | Named entity | Numeric | Use |
|---|---|---|---|
| `&` | `&amp;` | `&#38;` | Ampersand — mandatory in text and URLs |
| `<` | `&lt;` | `&#60;` | Less-than — mandatory in text |
| `>` | `&gt;` | `&#62;` | Greater-than — required in `]]>` |
| `"` | `&quot;` | `&#34;` | Double quote — required inside attribute values |
| `'` | `&apos;` | `&#39;` | Apostrophe — required in single-quoted attributes |
| space | `&nbsp;` | `&#160;` | Non-breaking space |

```html
<p>Tom &amp; Jerry &lt;3 &gt; this</p>
<p title="He said &quot;hi&quot;">Quoted</p>
```

### 6.2 The full named-entity set (HTML5)

HTML5 defines **~2,231 named character references**. You don't need them all, but you should know the common ones:

```html
<!-- Typography -->
&hellip;    &mdash;    &ndash;    &laquo;    &raquo;    &lsquo;    &rsquo;
&ldquo;    &rdquo;    &sbquo;    &bull;    &middot;   &dagger;   &sect;
&para;     &copy;     &reg;      &trade;    &deg;      &plusmn;   &times;

<!-- Arrows & math -->
&larr;  &uarr;  &rarr;  &darr;  &harr;  &lArr;  &rArr;
&le;    &ge;    &ne;    &asymp;  &infin;  &sum;    &prod;    &radic;
&alpha; &beta;  &gamma; &delta; &pi;    &sigma;  &omega;

<!-- Currency & symbols -->
&euro;  &pound; &yen;  &cent;  &curren; &dollar;

<!-- Spaces & invisibles -->
&nbsp;   &ensp;   &emsp;   &thinsp;  &shy;    &zwj;    &zwnj;
```

### 6.3 Numeric references

```html
<p>&#8212;</p>            <!-- em dash -->
<p>&#x2014;</p>          <!-- same, hex -->
<p>&#128512;</p>          <!-- 😀 by code point -->
<p>&#x1F600;</p>         <!-- same, hex -->
```

Numeric references are **code points**, not bytes — so `&#128512;` is one emoji, not two characters.

### 6.4 Encoding

```html
<meta charset="utf-8" />
```

| Encoding | Status |
|---|---|
| **UTF-8** | ✅ Use this. The web default. |
| `iso-8859-1` (Latin-1) | Legacy. |
| `windows-1252` | Legacy (a Latin-1 superset). |
| `shift_jis`, `euc-kr`, `gbk` | Legacy CJK encodings. |

The `<meta charset>` must be in the first 1024 bytes. Without it, browsers sniff for a `Content-Type` HTTP header, then fall back to a default encoding — which is how you get mojibake (`Ã©` instead of `é`).

> **Serve UTF-8 at the server too.** The HTTP `Content-Type: text/html; charset=utf-8` header takes precedence over the meta tag. Send both.

### 6.5 Unicode in practice

```html
<p lang="fr">Ça va ? — 你好 — مرحبا</p>

<!-- Bidirectional text isolation (essential for mixed-direction content) -->
<p dir="rtl">الاسم <bdi dir="ltr">user@example.com</bdi></p>

<!-- Explicit direction overrides -->
<bdo dir="rtl">Override</bdo>

<!-- Zero-width joiner / non-joiner for emoji and scripts -->
<p>👩‍💻 👨‍👩‍👧‍👦</p>
```

`lang` and `dir` on the right elements make text work correctly with screen readers, hyphenation, font fallback, and search.

---

## 7. Semantic HTML & Document Outline

Semantic elements describe **what a section of content is for**. A screen reader user navigating by landmark hears "banner", "main", "contentinfo"; a search crawler knows where the article begins.

### 7.1 The sectioning elements

```html
<body>
  <header>            <!-- introductory content, usually site-wide -->
    <nav aria-label="Breadcrumb">…</nav>
  </header>

  <main>              <!-- the dominant content of the document; exactly ONE -->
    <article>         <!-- a self-contained composition -->
      <header>
        <h1>Title</h1>
        <p><time datetime="2026-11-13">November 13, 2026</time></p>
      </header>

      <section>       <!-- a thematic grouping of content -->
        <h2>History</h2>
        …
      </section>

      <aside>         <!-- tangentially related content -->
        <h2>Related reading</h2>
      </aside>

      <footer>        <!-- closing info for the nearest sectioning ancestor -->
        <p>Published by …</p>
      </footer>
    </article>
  </main>

  <footer>            <!-- site-wide footer -->
    <p>&copy; 2026</p>
  </footer>
</body>
```

### 7.2 The landmark elements

Only these create ARIA landmarks natively:

| Element | Implicit ARIA role | Notes |
|---|---|---|
| `<main>` | `main` | **Exactly one per document.** The primary content. Skip it if the page is mostly a search result? No — `<main>` is still correct; `<search>` also exists now. |
| `<nav>` | `navigation` | Major navigation blocks. Multiple `<nav>`s are fine — **label each one** with `aria-label`. |
| `<header>` | `banner` (only when a direct child of `<body>`) | Not a landmark when nested inside `<article>`/`<section>`. |
| `<footer>` | `contentinfo` (only when a direct child of `<body>`) | Same nesting rule. |
| `<aside>` | `complementary` | Tangential content. |
| `<section>` | `region` (only **if it has an accessible name**) | Name it with `aria-labelledby` to become a landmark. |
| `<form>` | `form` (only if it has an accessible name) | `<form aria-label="Search">`. |
| `<search>` | `search` | The modern `<form>` for search UIs. |

```html
<!-- Multiple navs: give each an accessible name -->
<nav aria-label="Primary">…</nav>
<nav aria-label="Footer">…</nav>

<!-- Turn a section into a named landmark -->
<section aria-labelledby="pricing-heading">
  <h2 id="pricing-heading">Pricing</h2>
  …
</section>
```

### 7.3 Heading hierarchy

```html
<h1>Page title</h1>          <!-- one per page, describes the whole page -->
  <h2>Major section</h2>
    <h3>Subsection</h3>
    <h3>Subsection</h3>
  <h2>Another major section</h2>
```

Rules of thumb:
- **Do not skip levels** (`h1` → `h3`) — screen reader users navigate by heading level.
- The `<h1>` should describe the page, not the site name. Put the site name in the `<header>` as a `<a>` or `<p>`.
- **One `<h1>` per page, then `<h2>`–`<h6>` by depth — everywhere.** The "document outline algorithm", which was meant to let every `<section>` or `<article>` restart at `<h1>`, was never implemented by browsers or assistive technology and was removed from the HTML standard in 2022. Browsers are also removing the old default styles that shrank an `<h1>` nested in a sectioning element.
- Use `<hgroup>` to group a heading with its supporting `<p>`:

```html
<hgroup>
  <h1>The Complete HTML Guide</h1>
  <p>From first principles to web components</p>
</hgroup>
```

> **`<div>` is not a heading, and `<br>` is not a heading.** Both are common in the wild and both break document navigation.

### 7.4 Choosing the right element

| Need | Use | Not |
|---|---|---|
| A block of content | `<div>` or a semantic element | — |
| A clickable action | `<button>` | `<a href="#">` |
| A navigation to another resource | `<a href>` | `<button>` |
| A self-contained composition | `<article>` | `<section>` |
| A thematic grouping with a heading | `<section>` | `<div>` |
| Tangential content | `<aside>` | `<div class="sidebar">` |
| A data table | `<table>` | CSS grid with `div`s |
| A list of items | `<ul>`/`<ol>` | `<div>`s with `<br>` |
| Preformatted text | `<pre>` | `<code>` (that's for short inline snippets) |

### 7.5 `<article>` vs `<section>` vs `<div>`

```html
<!-- article: independently distributable, makes sense on its own (a blog post, a product) -->
<article>
  <h2>How to write semantic HTML</h2>
  <p>…</p>
</article>

<!-- section: a thematic grouping within a document, usually with a heading -->
<section>
  <h2>Frequently asked questions</h2>
  <p>…</p>
</section>

<!-- div: no semantic meaning whatsoever — the fallback -->
<div class="layout-grid">
  <div class="column">…</div>
</div>
```

A useful test: *could this be sent to someone else and still make sense standalone?* → `<article>`. *Is this a grouping of related content within a larger thing?* → `<section>`. *Is it purely presentational?* → `<div>`.

### 7.6 `<header>` and `<footer>` in context

```html
<article>
  <header>
    <h2>Article title</h2>
    <p class="byline">By <a href="/authors/jo">Jo</a></p>
  </header>

  <p>Body…</p>

  <footer>
    <p>Tags: <a href="/t/html">html</a></p>
  </footer>
</article>
```

Inside an `<article>`, `<header>`/`<footer>` are **not** landmarks — they are scoped to that article. This is what lets you have dozens of `<header>`s on a blog without spamming the landmark list.

### 7.7 `<address>`

```html
<address>
  <p>Jane Doe</p>
  <p>1 Infinite Loop<br />Cupertino, CA 95014</p>
  <p><a href="mailto:jane@example.com">jane@example.com</a></p>
</address>
```

`<address>` represents **contact information for a person or organization** — typically the author of the nearest `<article>` or the site owner. It is *not* a postal address exclusively, and it is not styled specially by default (it *is* italic, so `font-style: normal` is common).

### 7.8 `<figure>` and `<figcaption>`

```html
<figure>
  <img src="flexbox-diagram.webp" alt="A flex container with three items aligned along the main axis" />
  <figcaption>
    Figure 1: Items in a flex container distribute space based on <code>flex-grow</code>.
  </figcaption>
</figure>

<!-- Self-contained media -->
<figure>
  <blockquote>
    <p>The web is made of documents.</p>
  </blockquote>
  <figcaption>— Tim Berners-Lee</figcaption>
</figure>

<!-- A code sample -->
<figure>
  <pre><code>const x = 1;</code></pre>
  <figcaption>Example 2.1</figcaption>
</figure>
```

A `<figure>` is self-contained content that is *referenced* by the main flow — a diagram, a photo, a quote, a table, code.

### 7.9 `<details>` and `<summary>` — native disclosure

```html
<details>
  <summary>What is the DOM?</summary>
  <p>
    The DOM (Document Object Model) is the browser's in-memory tree representation of
    your HTML document. Every node is an object you can read and modify with JavaScript.
  </p>
</details>

<details name="faq" open>
  <summary>Can I have multiple open at once?</summary>
  <p>Yes — the <code>name</code> attribute makes them an exclusive accordion group.</p>
</details>
```

| Attribute | Element | Effect |
|---|---|---|
| `open` | `<details>` | Renders the content expanded. |
| `name` | `<details>` | Groups them: only one in the group can be open at a time (exclusive accordion). |

`<summary>` must be the **first child** of `<details>`. It's the clickable disclosure triangle + label.

```html
<!-- Accordion pattern, zero JavaScript -->
<details name="faq">
  <summary>Shipping</summary>
  <p>We ship in 2–3 business days.</p>
</details>
<details name="faq">
  <summary>Returns</summary>
  <p>30-day returns, no questions asked.</p>
</details>
```

### 7.10 `<dialog>` — native modal

```html
<dialog id="confirm-dialog">
  <h2>Delete this file?</h2>
  <p>This cannot be undone.</p>
  <form method="dialog">
    <button value="cancel">Cancel</button>
    <button value="confirm" class="danger">Delete</button>
  </form>
</dialog>
```

```js
const dialog = document.querySelector('#confirm-dialog');

dialog.showModal();      // modal: blocks interaction with the rest of the page
dialog.show();           // non-modal: like a popover
dialog.close('confirm'); // returns a value
dialog.returnValue;      // 'confirm'

dialog.addEventListener('close', () => {
  if (dialog.returnValue === 'confirm') deleteFile();
});
```

`showModal()` gives you for free: focus trapping, `Esc` to close, an inert background, a top-layer element that isn't affected by `z-index` or stacking contexts, and the `::backdrop` pseudo-element.

```css
dialog::backdrop {
  background: rgb(0 0 0 / 0.5);
  backdrop-filter: blur(2px);
}
```

### 7.11 `<time>`

```html
<p>
  Published <time datetime="2026-11-13">13 November 2026</time>.
  Modified <time datetime="2026-11-13T14:32:00Z">about an hour ago</time>.
</p>

<p>Meeting: <time datetime="19:30">7:30 PM</time></p>
<p>Duration: <time datetime="PT2H30M">2 hours 30 minutes</time></p>
```

The `datetime` attribute holds a **machine-readable** value in a standard format; the element's text is the **human-readable** rendering. Everyone — including screen reader users — gets the text; the `datetime` value is for software: search engines, browser features, scripts, and microformats parsers.

Valid `datetime` formats: `YYYY`, `YYYY-MM`, `YYYY-MM-DD`, `YYYY-MM-DDTHH:MM` (with optional `:SS` and `Z`/offset), `HH:MM`, `PT#H#M#S` (duration).

### 7.12 `<output>`

```html
<label for="amount">Amount</label>
<input type="range" id="amount" min="0" max="100" value="25" />
<output for="amount" id="amount-out">25</output>
```

`<output>` represents the result of a calculation. It's associated with the elements that produced it via the `for` attribute, and it's automatically announced (live region) when its content changes.

---

## 8. Text-Level Elements

### 8.1 The complete inline toolkit

| Element | Meaning | Notes |
|---|---|---|
| `<abbr>` | Abbreviation | Always pair with `title` **and** visible expansion. |
| `<b>` | Bold | Bring attention to; no extra meaning. |
| `<bdi>` | Bidirectional isolate | Isolates content of unknown direction. |
| `<bdo>` | Bidirectional override | Forces direction on its content. |
| `<br>` | Line break | Use `<br>` sparingly — it's presentational. |
| `<cite>` | Creative work title | Book, film, article, poem — not a person's name. |
| `<code>` | Fragment of code | Inline. Pair with `<pre>` for blocks. |
| `<data>` | Machine-readable value | `value` attribute mirrors the text. |
| `<dfn>` | Defining instance | The term being defined by the description. |
| `<em>` | Emphasis | Semantic stress — screen readers change inflection. |
| `<i>` | Idiomatic text | Foreign words, technical terms, ship names. |
| `<kbd>` | Keyboard input | `<kbd>Ctrl</kbd>+<kbd>C</kbd>`. |
| `<mark>` | Highlighted text | Relevant to the current context/search. |
| `<q>` | Inline quotation | Adds curly quotes automatically. |
| `<rp>` | Ruby fallback parenthesis | For browsers without ruby support. |
| `<rt>` | Ruby text annotation | The reading of the base text. |
| `<ruby>` | Ruby annotation | Phonetic guide for CJK text. |
| `<s>` | Strike-through | No longer accurate/relevant text. |
| `<samp>` | Sample output | Example from a computer program. |
| `<small>` | Side comments | Legal fine print, footnote-level info. |
| `<span>` | Generic inline | The inline `<div>` — no inherent meaning. |
| `<strong>` | Strong importance | Serious importance, not just visual weight. |
| `<sub>` / `<sup>` | Subscript / superscript | |
| `<time>` | Machine-readable date/time | See §7.11. |
| `<u>` | Underline annotation | Non-textual annotation — *not* for links. |
| `<var>` | Variable | Program variable or math. |
| `<wbr>` | Word break opportunity | Zero-width break hint. |

### 8.2 `<strong>` vs `<b>`, `<em>` vs `<i>`

The distinction is about **meaning**, not appearance: `<strong>` and `<em>` say something about the content, `<b>` and `<i>` are stylistic conventions. In practice most screen readers do **not** announce either by default, so never rely on them alone to convey something critical — say it in the text.

```html
<!-- Important (serious importance) -->
<strong>Warning: this action is irreversible.</strong>

<!-- Purely visual weight -->
<b>Total</b>

<!-- Stress emphasis (changes inflection when read aloud) -->
<p>I <em>really</em> want this.</p>

<!-- Idiomatic (a foreign term) -->
<p>He said <i>bonjour</i> and left.</p>
```

Rule: **use `<strong>`/`<em>` for meaning, `<b>`/`<i>` for appearance.** If the difference doesn't change the content's meaning, use the b/i variants.

### 8.3 `<code>`, `<kbd>`, `<samp>`, `<var>`, `<pre>`

```html
<p>Use the <code>npm install</code> command.</p>

<p>Press <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>P</kbd> to open the command palette.</p>

<p>Server response: <samp>200 OK</samp></p>

<p>Declare <var>x</var> before you use it.</p>

<pre><code class="language-js">
const greet = (name) => `Hello, ${name}!`;
</code></pre>
```

Combine `<pre>` (preformatted) with `<code>` (semantic code) for blocks. Never put a `<pre>` inside a `<code>` alone — `<code>` is inline content.

```html
<!-- ✅ Correct nesting -->
<pre><code>…</code></pre>

<!-- ❌ Wrong -->
<code><pre>…</pre></code>
```

### 8.4 `<ruby>` — phonetic guides

```html
<ruby>漢<rp>(</rp><rt>かん</rt><rp>)</rp>字<rp>(</rp><rt>じ</rt><rp>)</rp></ruby>
```

Simplified (browsers handle the fallback parentheses):

```html
<ruby>漢字<rt>かんじ</rt></ruby>
```

| Tag | Purpose |
|---|---|
| `<ruby>` | The container. |
| `<rt>` | The ruby text (the pronunciation). |
| `<rp>` | Fallback parentheses, shown only if ruby is unsupported. |

### 8.5 `<mark>` and `<s>` — highlighting vs strike-through

```html
<!-- Marked as relevant in this context -->
<p>Search results for <mark>semantic</mark> in HTML.</p>

<!-- No longer accurate -->
<p>Price: <s>$49.99</s> <strong>$29.99</strong></p>
```

`<s>` conveys *inaccuracy or irrelevance*, not "the user clicked a strikethrough link" — that's `<del>`.

### 8.6 `<abbr>`

```html
<abbr title="Cascading Style Sheets">CSS</abbr>
<abbr title="HyperText Markup Language">HTML</abbr>
```

> **Accessibility note:** screen readers usually read the `title` attribute, which duplicates the visible text. Best practice is to include the expansion in the visible text too: `<abbr title="Cascading Style Sheets">CSS (Cascading Style Sheets)</abbr>`. Better still, use a `<dfn>` for a term definition and skip `abbr` entirely.

### 8.7 `<dfn>`

```html
<p>
  A <dfn>quorum</dfn> is the minimum number of members that must be present for a
  group to conduct business.
</p>
```

The `<dfn>` element marks the term being defined by its nearest `<dd>`/`<p>` sibling. Do **not** add `title` to a `<dfn>` — that creates a duplicate announcement.

### 8.8 Line breaks and the `<br>` debate

```html
<!-- Address: <br> is appropriate -->
<address>
  Jane Doe<br />
  1 Infinite Loop<br />
  Cupertino, CA 95014
</address>

<!-- Paragraphs: <br> is the wrong tool -->
<p>First line<br />Second line</p>   <!-- ❌ use two <p>s -->
```

### 8.9 `<q>` vs `<blockquote>`

```html
<!-- Inline quote -->
<p>She said <q>I will be there soon</q> and hung up.</p>
<!-- Renders: She said “I will be there soon” and hung up. -->

<!-- Block quote -->
<blockquote cite="https://example.com/original">
  <p>The web is a sea of documents.</p>
</blockquote>
```

`cite` on `<blockquote>` gives the *source URL*. Note that `<blockquote>` does **not** automatically add quotation marks (unlike `<q>`), and that it should contain one or more block-level elements (`<p>`, not bare text).

---

## 9. Lists

### 9.1 The three list types

```html
<!-- Unordered: no meaningful order -->
<ul>
  <li>Apples</li>
  <li>Oranges</li>
</ul>

<!-- Ordered: meaningful sequence -->
<ol>
  <li>Preheat the oven</li>
  <li>Mix the batter</li>
  <li>Bake for 20 minutes</li>
</ol>

<!-- Description list: term → definition -->
<dl>
  <dt>HTML</dt>
  <dd>The HyperText Markup Language.</dd>

  <dt>CSS</dt>
  <dd>The language used to style HTML documents.</dd>

  <dt>JavaScript</dt>
  <dd>The language used to make web pages interactive.</dd>
</dl>
```

### 9.2 `<ol>` attributes

```html
<ol start="5">…</ol>              <!-- starts at 5 -->
<ol type="A">…</ol>              <!-- A, B, C -->
<ol type="I">…</ol>              <!-- I, II, III -->
<ol reversed>…</ol>              <!-- counting down -->
<ol reversed start="10">…</ol>   <!-- 10, 9, 8… -->

<li value="7">Item seven</li>     <!-- override this item's number -->
```

> **Prefer CSS counters for custom numbering.** `list-style-type` handles the common cases and respects user preferences (e.g., RTL flipping) far better than hand-rolled counters.

### 9.3 Nested lists

```html
<ul>
  <li>Fruits
    <ul>
      <li>Apple</li>
      <li>Banana</li>
    </ul>
  </li>
  <li>Vegetables</li>
</ul>
```

The nested list must be a **direct child of an `<li>`** — not a direct child of the parent `<ul>`.

### 9.4 Description list grouping

```html
<dl>
  <dt>Name</dt>
  <dd>Ada</dd>

  <dt>Role</dt>
  <dd>Mathematician</dd>

  <dt>Known for</dt>
  <dd>
    <ul>
      <li>The Analytical Engine</li>
      <li>First algorithm</li>
    </ul>
  </dd>
</dl>
```

A `<dl>` can contain:
- `<dt>` (term) followed by one or more `<dd>` (description)
- `<div>` wrappers around a `<dt>`/`<dd>` pair (HTML5.2+) — useful for microdata and styling:

```html
<dl>
  <div>
    <dt>HTTP</dt>
    <dd>HyperText Transfer Protocol</dd>
  </div>
</dl>
```

### 9.5 Lists for navigation

```html
<nav aria-label="Main navigation">
  <ul>
    <li><a href="/">Home</a></li>
    <li><a href="/guides/html">HTML</a></li>
    <li><a href="/guides/css">CSS</a></li>
  </ul>
</nav>
```

**Never** use a bunch of `<div>`s with `<br>`s as a navigation menu. A `<nav>` with a `<ul>` of `<li>`s of `<a>`s is the standard, and screen readers announce "list of 3 items".

### 9.6 The `role="list"` accessibility gotcha

When you set `list-style: none` in CSS, some browsers (Safari/VoiceOver) drop the list semantics entirely. Fix:

```css
ul[role="list"] {
  list-style: none;
}
```

```html
<ul role="list">
  <li>Still announced as a list</li>
</ul>
```

---

## 10. Links

### 10.1 The `<a>` element

```html
<a href="https://example.com">External site</a>
<a href="/guides/html">Internal path</a>
<a href="#section-3">Jump to section 3</a>
<a href="mailto:jane@example.com">Email Jane</a>
<a href="tel:+1-555-0100">Call us</a>
<a href="sms:+15550100">Text us</a>
<a href="guide.html" download>Download guide.html</a>
<a href="report.pdf" download="Q3-report.pdf">Download the report</a>
```

### 10.2 `<a>` vs `<button>`

| Use `<a>` | Use `<button>` |
|---|---|
| Navigating to another URL (or a route) | Performing an action (submit, open, delete) |
| Opens in a new tab (`target="_blank"`) | Opens a dialog/menu/toggle |
| Changes the URL (history entry) | Stays on the same page |
| Can be copied, bookmarked, right-clicked | Not a hyperlink |

```html
<!-- ❌ A link that isn't a link -->
<a href="#" onclick="doSomething()">Save</a>

<!-- ✅ A button that does what it says -->
<button type="button" onclick="doSomething()">Save</button>

<!-- ❌ A button that navigates -->
<button onclick="location.href='/home'">Home</button>

<!-- ✅ A link that navigates -->
<a href="/home">Home</a>
```

### 10.3 Absolute vs relative URLs

```html
<!-- Absolute: full URL -->
<a href="https://example.com/page">Other origin</a>

<!-- Root-relative: from domain root -->
<a href="/about">About</a>
<a href="/assets/img/logo.svg">Logo</a>

<!-- Document-relative: relative to the current file -->
<a href="docs/guide.html">Guide</a>
<a href="../sibling/page.html">Sibling</a>

<!-- Fragment only: same page -->
<a href="#top">Back to top</a>
```

Root-relative URLs are generally better than document-relative for site navigation — they survive moving files around.

### 10.4 `target` and the `rel` that must accompany it

```html
<a href="https://example.com" target="_blank" rel="noopener noreferrer">Example</a>
```

| `rel` value | Why |
|---|---|
| `noopener` | The opened page gets no reference to `window.opener`, so it can't navigate your tab. **Always required.** |
| `noreferrer` | Also strips the `Referer` header. Good for privacy; breaks analytics attribution. |
| `nofollow` | Tells search engines not to follow the link. |
| `external` | Semantics only — **no security effect**. |
| `ugc` / `sponsored` | Marks user-generated or paid content. |
| `me` | Links to your social profile on some platforms. |
| `search` | Indicates a search-engine result link. |

> **`target="_blank"` without `rel="noopener"` is a real (if modern-browser-mitigated) vulnerability.** Modern browsers imply `noopener` for `target="_blank"`, but add it explicitly for older browsers and clarity.

**Never use `target="_blank"` for internal navigation** — it breaks the back button and traps users on mobile.

### 10.5 `download`

```html
<!-- Downloads with a suggested filename -->
<a href="/files/report.pdf" download="Q3-report.pdf">Download report</a>

<!-- download with no value → uses the URL's filename -->
<a href="/files/report.pdf" download>Download report</a>
```

Notes:
- `download` only works on **same-origin** URLs (and `blob:`/`data:` URLs).
- It does nothing for cross-origin links.
- Serving `Content-Disposition: attachment` achieves the same thing server-side and is more reliable.

### 10.6 Link text that works

```html
<!-- ❌ Meaningless to screen readers -->
<a href="/docs">Click here</a>
<a href="/docs">Read more</a>
<a href="https://example.com">Link</a>

<!-- ✅ Descriptive -->
<a href="/guides/html">The complete HTML guide</a>
<a href="/docs">Read the API documentation</a>
<a href="https://w3.org">W3C</a>
<a href="/files/report.pdf" download>Download the Q3 report (PDF, 2 MB)</a>
```

### 10.7 Links to email, phone, and SMS

```html
<a href="mailto:jane@example.com?subject=Question%20about%20HTML">
  Email Jane
</a>

<a href="tel:+15550100">+1 (555) 010-0</a>

<a href="sms:+15550100?body=Hi%20there">Text us</a>
```

URL-encode `?`, `&`, and spaces in `mailto` query strings.

### 10.8 `ping` (rarely used)

```html
<a href="/track" ping="/track/click">Tracked link</a>
```

Sends a POST to the listed URLs when the link is clicked. Privacy-sensitive; essentially unused today.

### 10.9 In-page anchors

```html
<a href="#section-2">Jump to Section 2</a>

<h2 id="section-2">Section 2</h2>
```

Use `id` on the heading, not on a wrapper `<div>`. Add `scroll-margin-top` in CSS so sticky headers don't cover the target:

```css
h2 {
  scroll-margin-top: 4rem;
}
```

### 10.10 Links inside headings and headings inside links

```html
<!-- ✅ Headings can contain links -->
<h2><a href="/guides/html">The HTML Guide</a></h2>

<!-- ✅ Also valid: <a> has a "transparent" content model, so it may wrap
     headings and other flow content (but never interactive elements) -->
<a href="/guides/html">
  <h2>The HTML Guide</h2>
  <p>Everything from doctype to web components.</p>
</a>
```

The first form is usually better for accessibility: a block link's accessible name becomes *all* of its text, which is verbose in a screen reader's list of links. For a whole-card click target, keep the link inside the heading and stretch it with CSS (`a::after { content: ''; position: absolute; inset: 0; }`).

## 11. Images & Responsive Images

### 11.1 The `<img>` element

```html
<img src="photo.jpg" alt="A cat asleep on a keyboard" />
```

Required: `src`. Strongly recommended: `alt`.

| Attribute | Purpose |
|---|---|
| `src` | Image URL. |
| `alt` | Alternative text. `alt=""` marks the image as decorative. |
| `width` / `height` | Intrinsic dimensions (px). Prevents layout shift. |
| `srcset` | Multiple candidate URLs + descriptors. |
| `sizes` | Media condition that tells the browser how wide the slot will be. |
| `loading` | `eager` (the default) or `lazy` — defer loading until the image is near the viewport. |
| `decoding` | `sync`, `async` or `auto` (the default) — a hint about decoding off the main thread. |
| `fetchpriority` | `high`, `low` or `auto` — resource loading priority. Use `high` on the LCP image. |
| `referrerpolicy` | Controls the `Referer` header. |
| `crossorigin` | CORS for the image (needed for canvas pixel access). |
| `ismap` / `usemap` | Image maps (legacy). |

### 11.2 `alt` text — the rules

```html
<!-- ✅ Informative image: describe the content and purpose -->
<img src="chart.png" alt="Bar chart showing sales growth of 40% from Q1 to Q4" />

<!-- ✅ Decorative image: empty alt removes it from the a11y tree -->
<img src="divider.svg" alt="" />

<!-- ✅ Image that is also a link: describe the destination -->
<a href="/articles/2026-review">
  <img src="cover.jpg" alt="Read the 2026 annual review" />
</a>

<!-- ❌ Filename as alt -->
<img src="IMG_4821.jpg" alt="IMG_4821.jpg" />

<!-- ❌ "image of" / "picture of" boilerplate -->
<img src="cat.jpg" alt="image of a cat" />

<!-- ❌ Missing alt — screen readers read the filename -->
<img src="cat.jpg" />
```

Decision tree:

1. Does the image convey information not in the surrounding text? → **Describe it.**
2. Is it purely decorative (background, separator, spacer)? → **`alt=""`.**
3. Is it inside a link? → **Describe the link's destination.**
4. Is it a complex chart/diagram? → **Brief alt + a longer description nearby** (or `aria-describedby` pointing to a `<figcaption>` / adjacent text).

### 11.3 `width` and `height` — prevent layout shift

```html
<img src="photo.jpg" alt="…" width="800" height="600" />
```

The browser uses the aspect ratio from these attributes to reserve space before the image loads. **CLS (Cumulative Layout Shift) drops to near zero** for images with dimensions. You can still override with CSS (`width: 100%; height: auto;`) while keeping the ratio.

```css
img {
  max-width: 100%;
  height: auto;
}
```

### 11.4 `srcset` and `sizes`

```html
<!-- Without sizes: the browser assumes 100vw -->
<img
  src="hero-800.jpg"
  srcset="hero-400.jpg 400w,
          hero-800.jpg 800w,
          hero-1200.jpg 1200w,
          hero-1600.jpg 1600w"
  sizes="100vw"
  alt="Mountain range at sunset"
  width="1600"
  height="900"
/>
```

**`sizes` is a hint about the *slot size* at layout time.** It tells the browser how many pixels the image will occupy *before* CSS loads — so the browser can pick the best candidate.

```html
<!-- Half-width on desktop, full-width on mobile -->
<img
  src="card-800.jpg"
  srcset="card-400.jpg 400w,
          card-800.jpg 800w,
          card-1200.jpg 1200w"
  sizes="(min-width: 1024px) 33vw, (min-width: 768px) 50vw, 100vw"
  alt="A product card"
/>
```

**How it works:** the browser reads `sizes`, computes the display width, multiplies by device pixel ratio, then picks the smallest candidate that satisfies that width.

### 11.5 `<picture>` — art direction and format fallback

```html
<picture>
  <!-- Modern format first: served only if supported -->
  <source srcset="hero.avif" type="image/avif" />
  <source srcset="hero.webp" type="image/webp" />
  <source srcset="hero-800.jpg 800w, hero-1600.jpg 1600w"
          sizes="100vw"
          media="(min-width: 768px)" />
  <!-- Fallback for everything else -->
  <img src="hero.jpg" alt="Mountain range at sunset" width="1600" height="900" />
</picture>
```

The browser evaluates `<source>` elements **top to bottom** and uses the **first match**. The `<img>` is the mandatory fallback — it is always the last element.

| Use `<picture>` for | Use `srcset`/`sizes` for |
|---|---|
| Art direction (different crops per breakpoint) | Resolution switching (same image, different sizes) |
| Format fallback (AVIF → WebP → JPEG) | Simple density/resolution switching |
| Different aspect ratios per breakpoint | |

### 11.6 Lazy loading and priority

```html
<!-- Below-the-fold: lazy -->
<img src="below-fold.jpg" alt="…" loading="lazy" width="800" height="600" />

<!-- LCP candidate: eager + high priority, never lazy -->
<img src="hero.jpg" alt="…" fetchpriority="high" width="1600" height="900" />
```

> **Never lazy-load the LCP image.** Lazy loading defers the request until it approaches the viewport, which delays the Largest Contentful Paint and hurts your Core Web Vitals score.

### 11.7 Decoding and priority hints

```html
<img src="photo.jpg" alt="…" decoding="async" fetchpriority="low" />
```

`decoding="async"` tells the browser to decode off the main thread.

### 11.8 Images inside `<figure>`

```html
<figure>
  <img src="diagram.png" alt="Request lifecycle: DNS → TCP → TLS → HTTP" />
  <figcaption>How a browser loads a web page.</figcaption>
</figure>
```

### 11.9 Icons and CSS backgrounds vs `<img>`

```html
<!-- Informational icon: alt text -->
<img src="warning.svg" alt="Warning" width="24" height="24" />

<!-- Decorative icon next to text: empty alt -->
<img src="chevron.svg" alt="" width="16" height="16" />

<!-- Purely decorative background: use CSS -->
<div class="hero" style="background-image: url('hero.jpg')"></div>
```

### 11.10 Audio, video and `<track>`

```html
<video controls poster="poster.webp" width="1280" height="720">
  <source src="movie.mp4" type="video/mp4" />
  <source src="movie.webm" type="video/webm" />
  <track kind="captions" src="captions.vtt" srclang="en" label="English" default />
  <track kind="subtitles" src="subs-es.vtt" srclang="es" label="Español" />
  <track kind="descriptions" src="desc-en.vtt" srclang="en" label="English audio descriptions" />
  <p>
    Your browser doesn't support HTML video.
    <a href="movie.mp4">Download the video</a> instead.
  </p>
</video>

<audio controls>
  <source src="podcast.mp3" type="audio/mpeg" />
  <source src="podcast.ogg" type="audio/ogg" />
</audio>
```

**Caption tracks are an accessibility requirement** for public video. WebVTT format:

```vtt
WEBVTT

00:00:00.000 --> 00:00:04.000
Welcome to the show.

00:00:04.000 --> 00:00:09.500
Today we're talking about semantic HTML.
```

Video attributes: `controls`, `autoplay` (muted, or browsers block it), `loop`, `muted`, `playsinline` (essential for iOS), `preload="none|metadata|auto"`, `poster`, `width`/`height`.

> `autoplay` with sound is blocked by every modern browser. Autoplaying muted video is allowed but is a **dark pattern** — WCAG 2.2.2 requires a mechanism to pause it (the `controls` attribute satisfies this).

---

## 12. Tables

### 12.1 The complete structure

```html
<table>
  <caption>
    Quarterly revenue by product line, 2026 (in USD millions)
  </caption>

  <colgroup>
    <col />
    <col span="3" class="numeric" />
  </colgroup>

  <thead>
    <tr>
      <th scope="col">Product</th>
      <th scope="col" abbr="Q1">First quarter</th>
      <th scope="col" abbr="Q2">Second quarter</th>
      <th scope="col">Total</th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <th scope="row">Widget Pro</th>
      <td>12.4</td>
      <td>14.1</td>
      <td>26.5</td>
    </tr>
    <tr>
      <th scope="row">Widget Lite</th>
      <td>8.2</td>
      <td>7.9</td>
      <td>16.1</td>
    </tr>
  </tbody>

  <tfoot>
    <tr>
      <th scope="row">Total</th>
      <td>20.6</td>
      <td>22.0</td>
      <td>42.6</td>
    </tr>
  </tfoot>
</table>
```

### 12.2 Every part explained

| Element | Role |
|---|---|
| `<table>` | The table itself. |
| `<caption>` | Title/description. **First child.** Always visible (can be visually hidden with CSS). |
| `<colgroup>` / `<col>` | Column definitions for styling and shared `span`. |
| `<thead>` | Header row group. |
| `<tbody>` | Body row group(s). |
| `<tfoot>` | Footer row group. |
| `<tr>` | Table row. |
| `<th>` | Header cell. |
| `<td>` | Data cell. |

### 12.3 `scope` — the single most important table attribute

```html
<th scope="col">Header</th>   <!-- names a column -->
<th scope="row">Header</th>   <!-- names a row -->
<th scope="colgroup">…</th>   <!-- spans a group of columns -->
<th scope="rowgroup">…</th>   <!-- spans a group of rows -->
```

Without `scope`, screen readers must guess the association — and they often guess wrong. `scope="col"` on header cells in `<thead>`, `scope="row"` on row headers in `<tbody>`.

### 12.4 `colspan` and `rowspan`

```html
<tr>
  <th scope="col" colspan="2">Europe</th>
  <th scope="col" colspan="3">North America</th>
</tr>
<tr>
  <th scope="row">France</th>
  <td>10</td><td>20</td><td>30</td><td>40</td>
</tr>
```

| Attribute | Meaning |
|---|---|
| `colspan="n"` | This cell spans *n* columns. |
| `rowspan="n"` | This cell spans *n* rows (downward). |
| `headers="id1 id2"` | Explicitly associates this cell with header cells by `id`. The nuclear option — use only when `scope` and `abbr` can't express the relationship. |

**Complexity rule:** WCAG 1.3.1 requires that tables be perceivable. A table with merged cells that cannot be navigated is a failure. Keep `colspan`/`rowspan` simple, and add `headers` when relationships are genuinely non-obvious.

### 12.5 Styling tables well

```css
table {
  border-collapse: collapse;
  width: 100%;
  font-variant-numeric: tabular-nums;
}

th,
td {
  padding: 0.5rem 0.75rem;
  text-align: left;
  border-bottom: 1px solid rgb(0 0 0 / 0.1);
}

thead th {
  position: sticky;
  top: 0;
  background: Canvas;
  z-index: 1;
}

tbody tr:hover {
  background: rgb(0 0 0 / 0.03);
}

caption {
  caption-side: bottom;
  padding-block: 0.75rem;
  text-align: left;
  color: GrayText;
  font-size: 0.875rem;
}
```

### 12.6 Responsive tables

A data table can't shrink below its content. Three practical strategies:

**A. Horizontal scroll wrapper** (simplest, most common):

```html
<div class="table-scroll" tabindex="0" role="region" aria-label="Revenue table">
  <table>…</table>
</div>
```

```css
.table-scroll {
  overflow-x: auto;
}
```

> `tabindex="0"` + `role="region"` + a label makes the scroll container keyboard-accessible and announced — a WCAG 2.1.1 requirement for scrollable content. Don't forget it.

**B. CSS `display` overrides** — turns table parts into blocks. This **destroys** the implicit ARIA roles in some browsers, so add explicit roles back:

```css
@media (max-width: 40rem) {
  table, thead, tbody, tr, th, td { display: block; }
  thead { position: absolute; clip-path: inset(50%); }
  tr { border: 1px solid; margin-block-end: 1rem; }
  td::before { content: attr(data-label) ": "; font-weight: bold; }
}
```

```html
<td data-label="First quarter">12.4</td>
```

**C. Priority columns** — hide the least important columns on small screens:

```css
@media (max-width: 40rem) {
  .col-secondary { display: none; }
}
```

### 12.7 When NOT to use a table

Tables are for **tabular data** — a two-dimensional relationship between rows and columns. They are **not** for layout.

```html
<!-- ❌ Layout table (never do this) -->
<table>
  <tr>
    <td><div class="sidebar">…</div></td>
    <td><div class="content">…</div></td>
  </tr>
</table>

<!-- ✅ Modern layout -->
<div class="layout">
  <aside class="sidebar">…</aside>
  <main class="content">…</main>
</div>
```

```css
.layout {
  display: grid;
  grid-template-columns: 20rem 1fr;
  gap: 2rem;
}
```

Also **don't** use tables for a simple list of label/value pairs — use a `<dl>`. And don't use them for images in a grid — use CSS Grid.

### 12.8 Data tables and the a11y tree

Native `<table>` exposes a **grid** to assistive technology, including row/column counts and cell positions. Reimplementing that with `<div role="table">` requires you to manually add `role="row"`, `role="cell"`, `role="columnheader"`, `role="rowheader"` to *every* element — and getting it wrong breaks the whole thing. Use a real `<table>`.

### 12.9 Small demo: a sortable data table

```html
<table id="scores">
  <caption>Sortable scores — click a header to sort</caption>
  <thead>
    <tr>
      <th scope="col" aria-sort="none">
        <button type="button" data-sort="name">Name</button>
      </th>
      <th scope="col" aria-sort="none">
        <button type="button" data-sort="score">Score</button>
      </th>
    </tr>
  </thead>
  <tbody>
    <tr><th scope="row">Ada</th><td>98</td></tr>
    <tr><th scope="row">Linus</th><td>91</td></tr>
    <tr><th scope="row">Grace</th><td>95</td></tr>
  </tbody>
</table>
```

```js
const table = document.querySelector('#scores');
const buttons = table.querySelectorAll('th button');
const rows = () => [...table.tBodies[0].rows];

buttons.forEach((button) => {
  button.addEventListener('click', () => {
    const key = button.dataset.sort;
    const current = button.closest('th').getAttribute('aria-sort');
    const dir = current === 'ascending' ? -1 : 1;

    table.querySelectorAll('th[aria-sort]').forEach((th) =>
      th.setAttribute('aria-sort', 'none')
    );
    button.closest('th').setAttribute('aria-sort', dir === 1 ? 'ascending' : 'descending');

    const isNumeric = key === 'score';
    rows()
      .sort((a, b) => {
        const column = button.closest('th').cellIndex;   // sort by the clicked column
        const av = a.cells[column].textContent.trim();
        const bv = b.cells[column].textContent.trim();
        return dir * (isNumeric ? +av - +bv : av.localeCompare(bv));
      })
      .forEach((row) => table.tBodies[0].append(row));
  });
});
```

Note: the sort button lives **inside** the `<th>`, and `aria-sort` on the `<th>` conveys state. This is the accessible sortable-table pattern.

## 13. Forms — Part 1: Structure

Forms are where HTML is most often misused. A well-formed form is accessible, works without JavaScript, and validates for free.

### 13.1 The anatomy

```html
<form action="/subscribe" method="post">
  <fieldset>
    <legend>Your details</legend>

    <div>
      <label for="email">Email address</label>
      <input type="email" id="email" name="email" autocomplete="email" required />
    </div>

    <div>
      <label for="plan">Plan</label>
      <select id="plan" name="plan">
        <option value="free">Free</option>
        <option value="pro" selected>Pro</option>
      </select>
    </div>

    <button type="submit">Subscribe</button>
  </fieldset>
</form>
```

### 13.2 `<form>` attributes

| Attribute | Notes |
|---|---|
| `action` | URL to submit to. Omit it to submit to the current URL. |
| `method` | `get` (query string, bookmarkable, cacheable) or `post` (body). |
| `enctype` | `application/x-www-form-urlencoded` (default) or `multipart/form-data` (files). |
| `accept-charset` | Encoding for the submission. Almost always `UTF-8`. |
| `autocomplete` | `on` / `off` — a hint for the whole form. |
| `novalidate` | Skip native validation on submit. Use sparingly. |
| `target` | Where to load the response (`_self`, `_blank`, a named frame). |
| `rel` | Relationship of the linked resource (for `target="_blank"`, use `noopener`). |

```html
<!-- File upload -->
<form action="/upload" method="post" enctype="multipart/form-data">
  <input type="file" name="avatar" accept="image/*" />
  <button type="submit">Upload</button>
</form>

<!-- GET: values appear in the URL -->
<form action="/search" method="get">
  <input type="search" name="q" />
  <button type="submit">Search</button>
</form>
<!-- → /search?q=html -->
```

> **`method="get"` for search forms.** The query string is shareable, bookmarkable, and back-button friendly. `post` for anything that changes state.

### 13.3 Labels — the most important form element

```html
<!-- ✅ The for/id pairing -->
<label for="email">Email address</label>
<input type="email" id="email" name="email" />

<!-- ✅ Implicit label (wrapping) -->
<label>
  Email address
  <input type="email" name="email" />
</label>

<!-- ❌ Placeholder as label -->
<input type="email" placeholder="Email address" />
```

Why labels matter:
- Clicking the label focuses the input.
- Screen readers announce the label with the field.
- The browser can derive the accessible name from it.
- Zooming users can hit the right target (a small placeholder-only field is a WCAG 2.5.8 Target Size Minimum risk).

**Placeholder text disappears as soon as the user types** and is often too low-contrast to pass WCAG 1.4.3. Use placeholders for *examples* (`jane@example.com`), never as the only label.

### 13.4 The `for` / `id` / `name` triad

| Attribute | Purpose | Required? |
|---|---|---|
| `id` | Unique in the document; referenced by `for=`; the anchor target | Yes (unless using implicit labels) |
| `name` | The key sent to the server; **not** the same as `id` | Yes, for submitted fields |
| `for` | Points a `<label>` at a control's `id` | With explicit labels |

```html
<label for="user-email">Email</label>
<input type="email" id="user-email" name="email" />
```

> `id` and `name` are frequently different — `id="user-email"` for the DOM, `name="email"` for the payload. That's fine and often preferable.

### 13.5 Grouping: `<fieldset>` and `<legend>`

```html
<fieldset>
  <legend>Shipping address</legend>

  <label for="street">Street</label>
  <input type="text" id="street" name="street" />

  <label for="city">City</label>
  <input type="text" id="city" name="city" />
</fieldset>
```

- `<fieldset>` groups related controls.
- `<legend>` is the group's label — it must be the **first child** of `<fieldset>`.
- `<legend>` is exposed to screen readers as the group name.
- The `disabled` attribute on a `<fieldset>` disables every control inside it.

```html
<fieldset disabled>
  <legend>Unavailable options</legend>
  …
</fieldset>
```

### 13.6 Grouping without a fieldset

For radio buttons and checkboxes that form one question, use `<fieldset>` + `<legend>`, or `role="radiogroup"` with `aria-labelledby`:

```html
<fieldset>
  <legend>Preferred contact method</legend>

  <input type="radio" id="c-email" name="contact" value="email" checked />
  <label for="c-email">Email</label>

  <input type="radio" id="c-phone" name="contact" value="phone" />
  <label for="c-phone">Phone</label>
</fieldset>
```

```html
<!-- ARIA equivalent, when fieldset/legend won't do -->
<div role="radiogroup" aria-labelledby="contact-heading">
  <h3 id="contact-heading">Preferred contact method</h3>
  …
</div>
```

### 13.7 The button family

```html
<button type="submit">Save changes</button>
<button type="reset">Reset</button>
<button type="button">Cancel</button>
```

| `type` | Behavior |
|---|---|
| `submit` | Submits the owning form. **Default** for `<button>` — but always specify it explicitly. |
| `reset` | Resets the form to its default values. |
| `button` | Does nothing special. **Always set this on buttons inside forms that shouldn't submit.** |

> **The classic bug:** a `<button>` inside a form with no `type` attribute submits the form when clicked. Every non-submit button in a form needs `type="button"`.

```html
<!-- ❌ Clicking "Add row" submits the form -->
<form>
  <button>Add row</button>
</form>

<!-- ✅ -->
<form>
  <button type="button">Add row</button>
  <button type="submit">Save</button>
</form>
```

Other button attributes: `disabled`, `form`, `formaction`, `formmethod`, `formnovalidate`, `formenctype`, `formtarget`, `name`, `value`, `popovertarget`.

### 13.8 `<button>` vs `<input type="submit">`

Use `<button>`:

- It can contain HTML (icons, spans, images).
- It supports `<button popovertarget="menu">` for popovers.
- It has better default styling control and `:disabled` semantics.
- It's not submitted with the form unless it has a `name` and is the submitter.

```html
<button type="submit" name="intent" value="save">Save</button>
<button type="submit" name="intent" value="delete" class="danger">Delete</button>
```

When submitted, the clicked button's `name=value` pair is included — this is how you implement **multiple submit actions** on one form.

### 13.9 `<datalist>` — autocomplete suggestions

```html
<label for="browser">Browser</label>
<input type="text" id="browser" name="browser" list="browsers" />
<datalist id="browsers">
  <option value="Chrome"></option>
  <option value="Firefox"></option>
  <option value="Safari"></option>
  <option value="Edge"></option>
</datalist>
```

A `<datalist>` provides *suggestions*; the input still accepts any value. It's a native autocomplete widget with no JavaScript. Styling its dropdown is limited and browser-dependent.

### 13.10 `<output>`, `<progress>`, `<meter>`

```html
<!-- Calculation result -->
<label for="price">Price</label>
<input type="range" id="price" name="price" min="0" max="1000" value="250" />
<output for="price" name="priceOut" id="priceOut">250</output>

<!-- Task progress -->
<progress id="upload" value="45" max="100">45%</progress>

<!-- A measurement within a known range -->
<meter id="disk" value="0.4" min="0" max="1" low="0.3" high="0.8" optimum="0.5">
  40% used
</meter>
```

| Element | Meaning |
|---|---|
| `<output>` | Result of a calculation. Live region. |
| `<progress>` | Progress toward completion. Indeterminate if no `value`. |
| `<meter>` | A static measurement within a range (disk usage, a score). |

---

## 14. Forms — Part 2: Inputs in Depth

### 14.1 Every `<input>` type

```html
<input type="text" name="username" />
<input type="password" name="password" />
<input type="email" name="email" />
<input type="url" name="website" />
<input type="tel" name="phone" />
<input type="number" name="qty" min="1" max="99" step="1" />
<input type="range" name="volume" min="0" max="100" />
<input type="date" name="start" />
<input type="time" name="at" />
<input type="datetime-local" name="when" />
<input type="month" name="period" />
<input type="week" name="week" />
<input type="color" name="tint" />
<input type="file" name="upload" />
<input type="search" name="q" />
<input type="checkbox" name="agree" />
<input type="radio" name="choice" value="a" />
<input type="hidden" name="csrf" value="…" />
<input type="image" name="submit-btn" src="submit.png" alt="Submit" />
```

### 14.2 `type="text"`

```html
<input
  type="text"
  id="username"
  name="username"
  placeholder="ada_lovelace"
  autocomplete="username"
  autocapitalize="none"
  spellcheck="false"
  maxlength="30"
  minlength="3"
  pattern="[A-Za-z0-9_]{3,30}"
  required
  readonly
  disabled
/>
```

| Attribute | Effect |
|---|---|
| `value` | Initial value. |
| `placeholder` | Hint text (not a label). |
| `maxlength` / `minlength` | Character limits (enforced natively). |
| `pattern` | A regex the **whole** value must match. An empty value still passes — add `required` if the field is mandatory. |
| `size` | Visible width in characters (default 20). |
| `required` | Must not be empty. |
| `readonly` | Value shown but not editable; still submitted. |
| `disabled` | Not editable, **not focusable, and not submitted**. |
| `autocomplete` | Browser autofill hint. |
| `inputmode` | Virtual keyboard hint (doesn't validate). |

(The example lists every attribute for reference. A real input would not be `required`, `readonly` and `disabled` at once — `readonly` and `disabled` controls are excluded from constraint validation.)
| `enterkeyhint` | Virtual keyboard's Enter label. |
| `spellcheck` | Browser spell-checking. |
| `autocapitalize` | `none`/`sentences`/`words`/`characters`. |

### 14.3 `type="password"`

```html
<input type="password" name="password" autocomplete="current-password" minlength="12" required />
```

- The value is masked (but not encrypted — TLS is what protects it).
- Password managers recognize it; use `autocomplete="current-password"` / `"new-password"` appropriately.
- **`autocomplete="off"` on passwords is ignored by Chrome** and provides no protection. Don't rely on it.
- Never write your own password field as `<input type="text">` with a JS toggle — use the built-in reveal button (Chrome/Safari) or a `<button>` that toggles `type` while preserving the value.

### 14.4 `type="email"`

```html
<input type="email" name="email" autocomplete="email" multiple placeholder="you@example.com" />
```

Validation rules:
- Must contain `@`.
- Must contain no spaces.
- Must have something before and after the `@`.
- `multiple` allows a comma-separated list.
- It's **not** a full RFC 5322 check — it won't reject `a@b` even though `a@b` has no valid domain.

```html
<!-- A stricter, more practical pattern -->
<input type="email" name="email" pattern="[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}" />
```

> **Use `type="email"` plus `type="text"` fallback logic.** `type="email"` triggers the `@` key on mobile keyboards and browser-native validation — but it also **blocks leading/trailing spaces** in some browsers. If you need to accept unusual-but-valid addresses, use `type="text"` with `inputmode="email"` and a `pattern`.

### 14.5 `type="url"`

```html
<input type="url" name="website" placeholder="https://example.com" />
```

Requires an absolute URL with a scheme. `example.com` is invalid; `https://example.com` is valid.

### 14.6 `type="tel"`

```html
<input type="tel" name="phone" autocomplete="tel" placeholder="+1 555 010 0100" />
```

`type="tel"` performs **no validation** — it's a formatting hint only. Validate the number yourself if it matters. `autocomplete="tel"` is the right autofill token.

### 14.7 `type="number"`

```html
<input type="number" id="qty" name="qty" min="1" max="99" step="1" value="1" required />
```

| Attribute | Effect |
|---|---|
| `min` / `max` | Range bounds. |
| `step` | Allowed increments. `step="any"` allows any value. |
| `valueAsNumber` | JS: the numeric value (or `NaN`). |

Gotchas:
- The value is submitted as a string; parse it server-side.
- `valueAsNumber` returns `NaN` for invalid input — check for it.
- Spin buttons (arrows) are hidden in some browsers and are a usability problem; use `type="text" inputmode="numeric"` for pure digit entry.
- A `type="number"` input ignores leading zeros and whitespace on submit — a problem for ZIP codes and phone numbers. Use `type="text"` with `inputmode="numeric"` for those.

```html
<!-- Wrong for a ZIP code -->
<input type="number" name="zip" />

<!-- Right -->
<input type="text" name="zip" inputmode="numeric" pattern="\d{5}(-\d{4})?" maxlength="10" />
```

### 14.8 `type="range"`

```html
<input type="range" id="volume" name="volume" min="0" max="100" step="5" value="50" />
```

- Renders a slider.
- **Always show the current value** — use `<output>` or CSS `content`:
  ```css
  input[type='range'] {
    --value: 50;
    --percent: calc((var(--value) - 0) / (100 - 0) * 100%);
    background: linear-gradient(to right, Highlight var(--percent), GrayText var(--percent));
  }
  ```
  ```js
  const range = document.querySelector('#volume');
  const out = document.querySelector('#volume-out');
  range.addEventListener('input', () => {
    out.value = range.value;
    range.style.setProperty('--value', range.value);
  });
  ```
- `range` has no visible text value for screen readers unless you add `aria-valuetext`:
  ```html
  <input type="range" aria-valuetext="50 percent" />
  ```

### 14.9 `type="date"` and friends

```html
<input type="date" name="start" min="2026-01-01" max="2026-12-31" />
<input type="time" name="at" />
<input type="datetime-local" name="when" />
<input type="month" name="period" />
<input type="week" name="week" />
```

- Chrome/Edge/Safari render a date picker; Firefox added one too (desktop menu picker + mobile widget).
- **Always check for empty values** — the value is `""` when unfilled, and `valueAsDate` is `null`.
- The displayed format follows the user's locale; the *submitted* format is always `YYYY-MM-DD`.
- `datetime-local` has no timezone (deliberately). Use `type="text"` + JS if you need timezone-aware datetimes.

```js
const input = document.querySelector('#start');
console.log(input.value);        // "2026-11-13" or ""
console.log(input.valueAsDate);  // Date or null
```

### 14.10 `type="color"`

```html
<input type="color" name="tint" value="#3b82f6" />
```

- Always include a visible text fallback of the current value; the swatch alone conveys nothing to screen readers.
- `value` is always lowercase `#rrggbb`.
- No alpha channel in the native widget.

```html
<label for="tint">Accent colour</label>
<input type="color" id="tint" name="tint" value="#3b82f6" />
<output id="tint-hex" for="tint">#3b82f6</output>
```

### 14.11 `type="file"`

```html
<input type="file" name="avatar" accept="image/png,image/jpeg" multiple />
```

| Attribute | Effect |
|---|---|
| `accept` | Comma-separated MIME types and/or extensions: `image/*`, `.pdf`, `image/png,.jpg` |
| `multiple` | Allow multiple files |
| `capture` | `user` / `environment` — directly open the camera on mobile |

The value is read via the `File` API:

```js
const input = document.querySelector('#avatar');

input.addEventListener('change', () => {
  for (const file of input.files) {
    console.log(file.name, file.size, file.type);
  }
});
```

> **`accept` is a filter, not a validation.** It only filters the file picker. Always validate file type and size server-side, and re-check on the client before upload.

### 14.12 `type="checkbox"`

```html
<!-- Single checkbox (boolean) -->
<input type="checkbox" id="agree" name="agree" value="yes" checked />
<label for="agree">I agree to the terms</label>

<!-- Checkbox group: same name, different values -->
<fieldset>
  <legend>Notifications</legend>
  <input type="checkbox" id="n-email" name="notify" value="email" checked />
  <label for="n-email">Email</label>
  <input type="checkbox" id="n-sms" name="notify" value="sms" />
  <label for="n-sms">SMS</label>
</fieldset>
```

- Unchecked checkboxes are **not submitted** at all.
- A checked checkbox with no `value` submits `on`.
- `indeterminate` is a DOM-only property for tri-state checkboxes — set it in JS.

### 14.13 `type="radio"`

```html
<fieldset>
  <legend>Plan</legend>
  <input type="radio" id="plan-free" name="plan" value="free" checked />
  <label for="plan-free">Free</label>

  <input type="radio" id="plan-pro" name="plan" value="pro" />
  <label for="plan-pro">Pro</label>
</fieldset>
```

- Radio buttons with the **same `name`** form an exclusive group; only one can be selected.
- The group is navigated with arrow keys, not Tab — Tab moves out of the whole group.
- Use `required` on **one** radio in the group to make the group required.

```js
const group = document.querySelectorAll('input[name="plan"]');
const checked = [...group].find((r) => r.checked);
```

### 14.14 `type="hidden"`

```html
<input type="hidden" name="user_id" value="8421" />
```

Hidden inputs are for values that shouldn't be edited — but they are **not secret**. The user can see and change them in devtools, so never put anything security-relevant (passwords, tokens, role flags) in a hidden input. Validate server-side.

### 14.15 `type="search"`

```html
<input type="search" name="q" placeholder="Search…" />
```

Looks like a text input but browsers add a clear (×) button in some engines and handle `Esc` to clear. Pair with `<label>` — the placeholder isn't enough.

### 14.16 `type="image"`

```html
<input type="image" name="coords" src="submit.png" alt="Submit the form" />
```

Submits the form with the clicked coordinates (`coords.x=10`, `coords.y=24`). Rarely used; `<button type="submit">` is better.

### 14.17 The `<textarea>`

```html
<label for="bio">Short bio</label>
<textarea
  id="bio"
  name="bio"
  rows="4"
  cols="40"
  maxlength="280"
  placeholder="Tell us about yourself"
  required
></textarea>
```

- The value goes **between the tags**, not in a `value` attribute.
- **The first newline after the opening tag is ignored** by the parser — this bites everyone:
  ```html
  <textarea>
    Hello
  </textarea>
  <!-- value is "    Hello\n  " — only the single newline right after the
       opening tag is dropped; the indentation and the trailing newline stay -->
  ```
  Put the content on the same line as the opening tag.
- `rows` sets the visible height; `cols` sets the visible width (CSS `width`/`height` are better).
- `wrap="soft"` (default) vs `wrap="hard"`.
- `wrap="off"` is non-standard (though widely supported); use CSS `white-space: pre; overflow-x: auto` to stop wrapping — useful for code.
- `.value` gives the current value; `.defaultValue` the original.

```html
<textarea id="bio" name="bio" rows="4" placeholder="…"></textarea>
```

### 14.18 The `<select>`

```html
<label for="country">Country</label>
<select id="country" name="country" required>
  <option value="">Choose a country…</option>
  <option value="fr">France</option>
  <option value="de" selected>Germany</option>
  <option value="jp">Japan</option>
</select>
```

```html
<!-- Grouped options -->
<select id="language">
  <optgroup label="Front-end">
    <option value="html">HTML</option>
    <option value="css">CSS</option>
  </optgroup>
  <optgroup label="Back-end">
    <option value="node">Node.js</option>
  </optgroup>
</select>

<!-- Multiple selection -->
<select id="langs" multiple size="4">
  <option value="en">English</option>
  <option value="fr">French</option>
</select>
```

| Attribute | Element | Effect |
|---|---|---|
| `selected` | `<option>` | Pre-selected. |
| `disabled` | `<option>` | Not selectable. |
| `value` | `<option>` | Submitted value (defaults to the text content). |
| `label` | `<option>` | Display label, different from the value. |
| `multiple` | `<select>` | Multiple selection (Ctrl/Cmd-click). |
| `size` | `<select>` | Visible row count. |

**Key rule:** the first option in a select used as a "choose one" prompt should have `value=""` and be `selected` by default, so an unanswered question doesn't silently submit a real value.

```html
<select id="plan" name="plan" required>
  <option value="" selected disabled>Select a plan…</option>
  <option value="free">Free</option>
  <option value="pro">Pro</option>
</select>
```

With `required`, an empty value blocks submission. The `disabled` option prevents users from re-selecting the placeholder.

### 14.19 A multi-select UI with checkboxes

When `multiple` selects are hard to use (mobile!), checkboxes with a shared `name` are better:

```html
<fieldset>
  <legend>Select languages</legend>
  <input type="checkbox" id="en" name="langs" value="en" checked />
  <label for="en">English</label>
  <input type="checkbox" id="fr" name="langs" value="fr" />
  <label for="fr">French</label>
</fieldset>
```

### 14.20 Read the form data in JavaScript

```js
const form = document.querySelector('#signup');

// The modern way
const data = new FormData(form);
data.get('email');          // "jane@example.com"
data.getAll('langs');       // ["en", "fr"]
data.has('agree');          // true/false
[...data.entries()];        // [["email", "…"], …]

// As an object (⚠️ the LAST value wins for repeated keys — use getAll for multi-value fields)
Object.fromEntries(data);  // { email: "…", langs: "fr" }

// As JSON
const json = JSON.stringify(Object.fromEntries(data));
```

```js
// Reading individual controls
const email = document.querySelector('#email');
email.value;              // current value
email.valueAsNumber;      // number inputs
email.checkValidity();    // boolean
email.validationMessage;  // browser message
email.validity;           // ValidityState object
```

```js
// The form itself
form.checkValidity();
form.reportValidity();     // shows the native bubbles
form.reset();              // back to default values
form.submit();             // ⚠️ bypasses validation AND the submit event!
```

> **Never call `form.submit()`** — it skips both constraint validation and the `submit` event handler. Use `form.requestSubmit()` (which validates and fires the event) or `button.click()`.

### 14.21 The `FormData` + `fetch` pattern

```js
form.addEventListener('submit', async (event) => {
  event.preventDefault();           // stop the native navigation
  // Passing the submitter includes the pressed button's name/value,
  // exactly as a native submission would
  const data = new FormData(form, event.submitter);

  try {
    const response = await fetch(form.action, {
      method: form.method.toUpperCase(),
      body: data,                    // don't set Content-Type manually
    });
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    console.log('Saved');
  } catch (error) {
    console.error(error);
  }
});
```

> **Don't set `Content-Type` manually** when sending `FormData` — the browser must set it (including the `boundary` for `multipart/form-data`).

### 14.22 Form state and `disabled` vs `readonly`

| | Editable | Focusable | Submitted | In a11y tree |
|---|---|---|---|---|
| Normal | ✅ | ✅ | ✅ | ✅ |
| `readonly` | ❌ | ✅ | ✅ | ✅ |
| `disabled` | ❌ | ❌ | ❌ | ❌ |

Use `readonly` for "you can't change this" and `disabled` for "this option isn't available right now" (a disabled control isn't focusable, so users can't discover it).

---

## 15. Forms — Part 3: Validation & Submission

### 15.1 Constraint validation API

Every form control implements the **constraint validation API**:

```js
const input = document.querySelector('#email');

input.validity.valueMissing;   // empty + required
input.validity.typeMismatch;   // wrong type (email/url/number)
input.validity.patternMismatch; // failed `pattern`
input.validity.rangeUnderflow;  // below min
input.validity.rangeOverflow;   // above max
input.validity.stepMismatch;    // not aligned to step
input.validity.tooLong;         // exceeded maxlength
input.validity.tooShort;        // under minlength
input.validity.badInput;        // unparseable value
input.validity.customError;     // setValidity() was called with a custom message
input.validity.valid;           // everything passes

input.checkValidity();   // returns boolean
input.reportValidity();  // returns boolean + shows the native UI
input.setCustomValidity('This is not a valid ISBN.');  // custom error
input.setCustomValidity('');                          // clear it
```

### 15.2 The CSS validation pseudo-classes

```css
/* Automatically style valid/invalid fields — no JS needed */
input:valid {
  border-color: green;
}

input:invalid {
  border-color: red;
}

/* Only show errors once the user has interacted (avoids red-on-load) */
input:user-invalid {
  border-color: red;
}

input:user-valid {
  border-color: green;
}

input:placeholder-shown {
  border-style: dashed;
}

input:required {
  border-left: 3px solid blue;
}

input:optional {
  border-left: 3px solid grey;
}

input:read-only {
  background: #eee;
}

input:disabled {
  opacity: 0.6;
}
```

> **`:user-invalid` is the one to use for error styling.** `:invalid` matches immediately on page load, so an empty required field glows red before the user has done anything — confusing and visually hostile.

### 15.3 Custom validation

```js
const password = document.querySelector('#password');
const confirm = document.querySelector('#confirm');

function validateMatch() {
  if (confirm.value === '') return;                 // don't complain about empty
  if (confirm.value !== password.value) {
    confirm.setCustomValidity('Passwords do not match.');
  } else {
    confirm.setCustomValidity('');
  }
}

confirm.addEventListener('input', validateMatch);
```

### 15.4 Validation messages

```html
<label for="username">
  Username
  <span aria-hidden="true">*</span>
</label>
<input
  type="text"
  id="username"
  name="username"
  required
  aria-required="true"
  aria-describedby="username-hint username-error"
  title="3–30 characters: letters, numbers, and underscores"
/>
<p id="username-hint">3–30 characters: letters, numbers, and underscores.</p>
<p id="username-error" role="alert" hidden></p>
```

```js
const error = document.querySelector('#username-error');
input.addEventListener('invalid', (e) => {
  e.preventDefault();                       // suppress the native bubble
  error.textContent = input.validationMessage;
  error.hidden = false;
  input.setAttribute('aria-invalid', 'true');
});
input.addEventListener('input', () => {
  if (input.validity.valid) {
    error.hidden = true;
    input.removeAttribute('aria-invalid');
  }
});
```

### 15.5 `aria-describedby` — wiring up help and errors

```html
<input
  type="email"
  id="email"
  name="email"
  aria-describedby="email-hint"
/>
<p id="email-hint">We'll only use this for receipts.</p>
```

`aria-describedby` can reference **multiple IDs** (space separated). Screen readers read them after the label and value.

> **Don't use `aria-label` on inputs when a `<label>` exists** — `aria-label` *overrides* the visible label. Use `aria-describedby` for extra info.

### 15.6 `aria-invalid`

```html
<input type="text" id="email" name="email" aria-invalid="true" aria-describedby="email-error" />
```

Set `aria-invalid="true"` when validation fails, and remove it when it passes. Combined with `:user-invalid` styling, this is the accessible pattern.

### 15.7 `novalidate` and custom validation

```html
<form action="/subscribe" method="post" novalidate>
  …
</form>
```

`novalidate` disables the *browser's* automatic blocking submission, but **the constraint validation API still works** — `checkValidity()` still returns false, and the `:invalid` pseudo-class still matches. This is how you build async validation with server-side checks.

```js
form.addEventListener('submit', async (event) => {
  event.preventDefault();

  if (!form.checkValidity()) {
    form.reportValidity();
    return;
  }

  const data = new FormData(form);
  const response = await fetch('/subscribe', { method: 'POST', body: data });

  if (response.status === 422) {
    const { errors } = await response.json();
    showFieldError('email', errors.email);
  }
});
```

### 15.8 The `submit` event

```js
form.addEventListener('submit', (event) => {
  event.preventDefault();
  const submitter = event.submitter;   // which button (modern browsers)
  console.log(submitter?.name, submitter?.value);
});
```

The `submit` event fires only when the form passes constraint validation (unless `novalidate` is set). `event.submitter` tells you which button was pressed.

### 15.9 Submission and `FormData` on the server

**`method="get"`** → query string:

```
GET /search?q=html&page=2
```

**`method="post"` with `application/x-www-form-urlencoded`** → body:

```
email=jane%40example.com&plan=pro
```

**`method="post"` with `multipart/form-data`** → parts with a boundary:

```
------WebKitFormBoundary
Content-Disposition: form-data; name="avatar"; filename="cat.png"
Content-Type: image/png

<binary data>
```

### 15.10 Server-side validation (the only real validation)

Client-side validation is a **courtesy to the user**, never a security control. Everything must be re-validated server-side:

```js
// Express example
app.post('/subscribe', (req, res) => {
  const { email, plan } = req.body;

  if (!email || !/^[^@\s]+@[^@\s]+\.[^@\s]+$/.test(email)) {
    return res.status(422).json({ errors: { email: 'Invalid email address.' } });
  }

  const plans = ['free', 'pro'];
  if (!plans.includes(plan)) {
    return res.status(422).json({ errors: { plan: 'Unknown plan.' } });
  }

  res.status(201).json({ ok: true });
});
```

### 15.11 Preventing double submission

```js
form.addEventListener('submit', (event) => {
  event.preventDefault();
  const button = event.submitter;
  button.disabled = true;
  button.textContent = 'Saving…';

  fetch(form.action, { method: 'POST', body: new FormData(form) })
    .then((r) => r.json())
    .then((data) => {
      if (data.error) throw new Error(data.error);
      button.disabled = false;
      button.textContent = 'Save';
    })
    .catch((error) => {
      button.disabled = false;
      button.textContent = 'Save';
      showError(error.message);
    });
});
```

### 15.12 Multi-step forms

```html
<form id="wizard" novalidate>
  <fieldset data-step="1">
    <legend>Step 1: Account</legend>
    …
    <button type="button" class="next">Next</button>
  </fieldset>

  <fieldset data-step="2" hidden>
    <legend>Step 2: Payment</legend>
    …
    <button type="button" class="back">Back</button>
    <button type="submit">Finish</button>
  </fieldset>
</form>
```

```js
const form = document.querySelector('#wizard');
const steps = [...form.querySelectorAll('fieldset')];
let index = 0;

function show(i) {
  steps.forEach((step, n) => (step.hidden = n !== i));
  index = i;
}

form.addEventListener('click', (event) => {
  if (event.target.matches('.next')) {
    event.preventDefault();
    // validate only the controls of the current step before moving on
    const fields = [...steps[index].querySelectorAll('input, select, textarea')];
    const valid = fields.every((field) => field.reportValidity());
    if (valid && index + 1 < steps.length) {
      show(index + 1);
    }
  }
  if (event.target.matches('.back')) {
    event.preventDefault();
    if (index > 0) show(index - 1);
  }
});
```

### 15.13 Form autofill tokens

`autocomplete` is one of the highest-leverage attributes for conversion and accessibility. Standard tokens:

| Token | Use on |
|---|---|
| `name` | The user's full name |
| `given-name` / `family-name` | Name parts |
| `email` | Email address |
| `username` | Username |
| `new-password` / `current-password` | Password fields |
| `one-time-code` | OTP / 2FA codes |
| `organization` | Company |
| `street-address` | Street |
| `address-level1` / `address-level2` | State / city |
| `postal-code` | ZIP / postcode |
| `country` | Country name |
| `tel` / `tel-national` | Phone |
| `organization-title` | Job title |
| `cc-number` / `cc-exp` / `cc-csc` | Payment (requires the form to be HTTPS and named correctly) |
| `off` / `on` | Opt out / opt in (whole form) |

```html
<form autocomplete="on">
  <input type="text" name="name" autocomplete="name" />
  <input type="email" name="email" autocomplete="email" />
  <input type="tel" name="phone" autocomplete="tel" />
  <input type="text" name="address" autocomplete="street-address" />
  <input type="text" name="zip" autocomplete="postal-code" />
</form>
```

> Chrome and Safari show autofill **suggestion dropdowns** on focus, then a full autofill on click. Keeping `name` attributes semantically meaningful (not `field1`, `field2`) is what makes autofill work reliably.

### 15.14 `<input type="hidden">` for a multi-step form

Because hidden inputs aren't submitted when the form is on another step, carry state across steps with hidden inputs:

```html
<input type="hidden" name="step" value="1" />
```

### 15.15 Form security notes

- **CSRF tokens** belong in a hidden input, generated server-side, verified on POST:
  ```html
  <input type="hidden" name="_csrf" value="a-random-server-generated-token" />
  ```
- Never put secrets in hidden inputs — they're editable by the user.
- Use `autocomplete="off"` carefully: Chrome ignores it for logins; `autocomplete="username"` + `autocomplete="current-password"` is the correct combination for login forms.
- File uploads: validate MIME type **and** magic bytes server-side, cap the size, and never trust the filename (sanitize it, or regenerate it).
- `maxlength` on inputs is client-side only — enforce real limits server-side.

## 16. Embedded & Media Content

### 16.1 `<iframe>`

```html
<iframe
  src="https://example.com/map"
  title="A map showing the location of our office"
  width="600"
  height="400"
  loading="lazy"
  referrerpolicy="strict-origin-when-cross-origin"
  allow="geolocation; camera"
  sandbox="allow-scripts allow-same-origin allow-popups"
></iframe>
```

| Attribute | Purpose |
|---|---|
| `src` | Document to embed. |
| `title` | **Required for accessibility.** Screen readers announce the frame title; without it, they say "frame". |
| `sandbox` | Restricts capabilities. The single most important security attribute. |
| `allow` | Feature Policy — grants specific APIs (geolocation, camera, microphone, clipboard). |
| `allowfullscreen` | Lets the frame go fullscreen. |
| `loading="lazy"` | Lazy-load offscreen frames. |
| `referrerpolicy` | Controls the `Referer` header. |
| `sandbox` + `allow` | Both can be combined. |
| `name` | Target frame name for `<a target>`. |
| `srcdoc` | Inline HTML document as the frame's content. |

### 16.2 The `sandbox` attribute

Without `sandbox`, an embedded document has *nearly* full power over the parent. With it, you opt capabilities in one at a time.

| Value | Grants |
|---|---|
| *(empty)* | Maximum restriction: no scripts, no forms, no same-origin, no popups, no top navigation. |
| `allow-scripts` | JavaScript runs. |
| `allow-same-origin` | The frame keeps its origin — **dangerous together with `allow-scripts`** (it can then remove its own sandbox). |
| `allow-forms` | Form submission. |
| `allow-popups` | `window.open` works. |
| `allow-popups-to-escape-sandbox` | Popups escape the sandbox. |
| `allow-top-navigation` | The frame can navigate the top-level page. |
| `allow-presentation` | Fullscreen API. |
| `allow-downloads` | Downloads. |
| `allow-modals` | `alert()`, `confirm()`, `print()`, `print()`. |
| `allow-orientation-lock`, `allow-pointer-lock`, `allow-storage-access-by-user-activation` | Specialized. |

```html
<!-- Safest possible: a static untrusted embed -->
<iframe src="https://untrusted.example/embed" sandbox title="Embedded content"></iframe>
```

> **`allow-scripts` + `allow-same-origin` together is equivalent to no sandbox** for same-origin content. If you must have both, ensure the content is genuinely trusted.

### 16.3 Lazy-loading and performance

```html
<iframe src="https://youtube.com/embed/xyz" loading="lazy" title="Video: Intro to HTML"></iframe>
```

Third-party iframes are among the heaviest elements on the web. Consider:
- `loading="lazy"` for below-the-fold embeds.
- Facades: show a static image/poster and only load the iframe on click.
- Sandbox aggressively.

```html
<!-- Facade pattern: no third-party code until the user asks -->
<div class="video-facade">
  <img src="/poster.webp" alt="Video: Intro to HTML" width="1280" height="720" loading="lazy" />
  <button type="button" data-video="https://youtube.com/embed/xyz">
    Play video
  </button>
</div>
```

### 16.4 `<embed>` and `<object>`

```html
<!-- Rarely used; plugin-era -->
<embed src="movie.swf" type="application/x-shockwave-flash" />

<object data="movie.pdf" type="application/pdf" width="600" height="400">
  <p>Your browser can't display PDFs. <a href="movie.pdf">Download it</a>.</p>
</object>
```

`<object>`'s advantage over `<iframe>`: it can provide **fallback content** for browsers that can't render it. Modern practice is `<iframe>` for documents, `<img>`/`<video>`/`<audio>` for media, and `<embed>`/`<object>` only for exotic cases (SVG documents, 3D models).

### 16.5 `<portal>` (abandoned)

`<portal>` was a Chromium experiment for seamless page-to-page navigation. It never shipped by default, no other engine implemented it, and it has been removed. Do not use it.

For what it tried to solve, use **cross-document view transitions** (§29.4) for the animation and the **Speculation Rules API** (§22.8) to prerender the next page.

---

## 17. Canvas

`<canvas>` is a **bitmap drawing surface**. It gives you a 2D/WebGL context and nothing else — no accessibility tree, no DOM nodes, no semantics. Everything in a canvas is invisible to assistive tech unless you add alternatives yourself.

### 17.1 Basic setup

```html
<canvas id="chart" width="600" height="300" role="img" aria-label="Sales rose from 12 to 42 over four quarters">
  Sales rose from 12 million in Q1 to 42 million in Q4.
</canvas>
```

| Attribute | Notes |
|---|---|
| `width` / `height` | The **bitmap** dimensions. Setting them defines the drawing surface resolution. |
| `role="img"` + `aria-label` | Essential — a canvas is a black box to screen readers. |
| Fallback content | The inner content is rendered when canvas isn't supported (and by some crawlers). |

### 17.2 The `width`/`height` vs CSS size trap

```html
<!-- The bitmap is 300×150; CSS stretches it to 600×300 → blurry -->
<canvas id="c" width="300" height="150" style="width: 600px; height: 300px"></canvas>
```

To get a crisp, retina-ready canvas, size the bitmap to the device pixel ratio:

```js
const canvas = document.querySelector('#c');
const ctx = canvas.getContext('2d');
const dpr = window.devicePixelRatio || 1;

function resize() {
  const { width, height } = canvas.getBoundingClientRect();
  canvas.width = Math.round(width * dpr);
  canvas.height = Math.round(height * dpr);
  ctx.setTransform(dpr, 0, 0, dpr, 0, 0);   // draw in CSS pixels again
}

resize();
window.addEventListener('resize', resize);
```

### 17.3 Drawing primitives

```js
const ctx = canvas.getContext('2d');

// Rectangles
ctx.fillStyle = '#3b82f6';
ctx.fillRect(10, 10, 100, 50);
ctx.strokeStyle = '#0f172a';
ctx.lineWidth = 2;
ctx.strokeRect(10, 10, 100, 50);
ctx.clearRect(0, 0, 50, 50);

// Paths
ctx.beginPath();
ctx.moveTo(0, 0);
ctx.lineTo(100, 50);
ctx.lineTo(50, 120);
ctx.closePath();
ctx.fill();

// Arcs & circles
ctx.beginPath();
ctx.arc(200, 100, 40, 0, Math.PI * 2);
ctx.fill();

// Text
ctx.font = '16px system-ui, sans-serif';
ctx.fillStyle = '#334155';
ctx.textAlign = 'center';
ctx.fillText('Hello canvas', 200, 200);

// Gradients
const gradient = ctx.createLinearGradient(0, 0, 200, 0);
gradient.addColorStop(0, '#3b82f6');
gradient.addColorStop(1, '#22d3ee');
ctx.fillStyle = gradient;
ctx.fillRect(0, 220, 200, 60);

// Images
const img = new Image();
img.src = '/logo.png';
img.onload = () => ctx.drawImage(img, 0, 0, 100, 100);
```

### 17.4 The animation loop

```js
function frame(timestamp) {
  const t = timestamp / 1000;             // seconds since page load
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  ctx.beginPath();
  ctx.arc(100, 100, 20 + 20 * Math.sin(t * 2), 0, Math.PI * 2);
  ctx.fill();
  requestAnimationFrame(frame);
}
requestAnimationFrame(frame);
```

Always use `requestAnimationFrame` rather than `setInterval` for animation — it syncs with the browser's paint cycle and pauses in background tabs.

### 17.5 The offscreen canvas pattern (blur, filters)

```js
const canvas = document.querySelector('#source');
const ctx = canvas.getContext('2d', { willReadFrequently: true });
const imageData = ctx.getImageData(0, 0, canvas.width, canvas.height);
const data = imageData.data;

for (let i = 0; i < data.length; i += 4) {
  const r = data[i], g = data[i + 1], b = data[i + 2];
  const gray = 0.299 * r + 0.587 * g + 0.114 * b;
  data[i] = data[i + 1] = data[i + 2] = gray;
}

ctx.putImageData(imageData, 0, 0);
```

### 17.6 Canvas accessibility

Because canvas content is invisible to assistive technology:

1. Always provide `role="img"` + `aria-label` (or `aria-labelledby` pointing at a caption).
2. Put a text summary in the fallback content.
3. Provide the data in an adjacent accessible table for data visualisations.
4. Make canvas-based controls keyboard-accessible with a parallel DOM control layer.

```html
<canvas id="chart" role="img" aria-labelledby="chart-title chart-desc">
  <p id="chart-title">Quarterly sales</p>
  <p id="chart-desc">Sales grew from 12M in Q1 to 42M in Q4.</p>
</canvas>
```

### 17.7 When *not* to use canvas

| Task | Use |
|---|---|
| Charts, graphs | SVG (or a charting library) — accessible, scalable, styleable with CSS |
| Animations of DOM content | CSS animations/transitions |
| Rich text editing | `contenteditable` + `document.execCommand`/the Editing API, or a library |
| Games / heavy pixel work | Canvas or WebGL |
| Images and logos | `<img>` / inline SVG |

### 17.8 WebGL and WebGPU

```js
const gl = canvas.getContext('webgl2');
```

Canvas also hosts `webgl`, `webgl2` (3D), `bitmaprenderer` (fast, cheap 2D blits), and `webgpu` (the modern successor to WebGL). WebGPU is now widely available in Chrome/Edge, Safari 26+, and Firefox (Windows).

```html
<canvas id="gpu" width="800" height="600"></canvas>
```

---

## 18. SVG

SVG (Scalable Vector Graphics) is a **XML-based graphics language**. Inline SVG in HTML is a first-class citizen: it can be styled with CSS, scripted with the DOM, and made accessible.

### 18.1 Three ways to use SVG

```html
<!-- 1. Inline: full DOM access, CSS styling, scriptable, accessible -->
<svg viewBox="0 0 24 24" width="24" height="24" aria-hidden="true">
  <path d="M12 2 2 7l10 5 10-5-10-5Z" fill="currentColor" />
</svg>

<!-- 2. As an image: no DOM access, cacheable, CSS can't style internals -->
<img src="/logo.svg" alt="Company logo" width="120" height="40" />

<!-- 3. As an <object>: separate document, scriptable, can have its own styles -->
<object type="image/svg+xml" data="/chart.svg" aria-label="Sales chart"></object>
```

| | Inline | `<img>` | `<object>` |
|---|---|---|---|
| CSS style internals | ✅ | ❌ | ❌ (own document) |
| Script internals | ✅ | ❌ | ✅ |
| `currentColor` inheritance | ✅ | ❌ | ❌ |
| Accessible (title/desc, roles) | ✅ | via `alt` | via `title`/`desc` |
| Cacheable as a separate file | ❌ | ✅ | ✅ |
| Animatable with CSS | ✅ | ❌ | ✅ |

**Use inline SVG** for icons that inherit `color` and need to respond to state. Use `<img>` for static, cacheable illustrations.

### 18.2 The `viewBox` — the most important attribute

```html
<svg viewBox="0 0 24 24" width="24" height="24">…</svg>
```

`viewBox="minX minY width height"` defines the **internal coordinate system**. The `width`/`height` attributes set the *displayed* size. This is what makes SVG scale:

```html
<!-- 24×24 coordinate system, displayed at any size -->
<svg viewBox="0 0 24 24" width="16" height="16">…</svg>
<svg viewBox="0 0 24 24" width="48" height="48">…</svg>
```

**Always set a `viewBox`** (or `preserveAspectRatio` behaviour changes). If you use `width="100%"` without a `height`, the SVG collapses to 0 height in some contexts — set `height="auto"` in CSS.

```css
svg.icon {
  width: 1.5em;
  height: 1.5em;
}
```

### 18.3 Core shapes

```html
<svg viewBox="0 0 200 100" width="200" height="100">
  <rect x="10" y="10" width="60" height="40" fill="#3b82f6" rx="8" ry="8" />
  <circle cx="110" cy="40" r="30" fill="#22d3ee" />
  <ellipse cx="170" cy="40" rx="25" ry="15" fill="#f472b6" />
  <line x1="0" y1="80" x2="200" y2="80" stroke="#0f172a" stroke-width="2" />
  <polyline points="0,90 50,70 100,95 150,75 200,90" fill="none" stroke="#16a34a" stroke-width="3" />
  <polygon points="100,10 130,40 70,40" fill="#facc15" />
</svg>
```

### 18.4 Paths

```html
<path d="M 10 10 H 90 V 90 H 10 Z" fill="#e2e8f0" />
```

| Command | Meaning | Relative |
|---|---|---|
| `M` | Move to | `m` |
| `L` | Line to | `l` |
| `H` / `V` | Horizontal / vertical line | `h` / `v` |
| `C` | Cubic Bézier (3 points) | `c` |
| `S` | Smooth cubic Bézier | `s` |
| `Q` | Quadratic Bézier (2 points) | `q` |
| `T` | Smooth quadratic | `t` |
| `A` | Elliptical arc | `a` |
| `Z` | Close path | `z` |

```html
<!-- Rounded rectangle -->
<path d="M 10 0 H 90 A 10 10 0 0 1 100 10 V 40 A 10 10 0 0 1 90 50 H 10 A 10 10 0 0 1 0 40 V 10 A 10 10 0 0 1 10 0 Z" />
```

### 18.5 Gradients, patterns & filters

```html
<svg viewBox="0 0 200 100" width="200" height="100">
  <defs>
    <linearGradient id="grad" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#3b82f6" />
      <stop offset="100%" stop-color="#22d3ee" />
    </linearGradient>

    <radialGradient id="radial">
      <stop offset="0%" stop-color="#fde68a" />
      <stop offset="100%" stop-color="#f59e0b" />
    </radialGradient>

    <pattern id="dots" width="10" height="10" patternUnits="userSpaceOnUse">
      <circle cx="2" cy="2" r="1" fill="#94a3b8" />
    </pattern>

    <filter id="blur">
      <feGaussianBlur stdDeviation="2" />
    </filter>
  </defs>

  <rect width="200" height="100" fill="url(#grad)" />
  <circle cx="50" cy="50" r="40" fill="url(#radial)" />
  <rect x="110" y="10" width="80" height="80" fill="url(#dots)" filter="url(#blur)" />
</svg>
```

> **`id` collisions are a classic SVG-in-HTML bug.** If you inline the same SVG twice, the second copy's `url(#grad)` may resolve to the first copy's gradient. Modern browsers scope `url()` references to the nearest SVG root, but IDs are still global in the document — prefix them (`#logo-grad`) or use `<use>` + `<symbol>`.

### 18.6 `<symbol>` and `<use>` — icon sprites

```html
<!-- The sprite: hidden once, defined once -->
<svg xmlns="http://www.w3.org/2000/svg" style="display: none">
  <symbol id="icon-home" viewBox="0 0 24 24">
    <path d="M3 10.5 12 3l9 7.5V21H3z" fill="currentColor" />
  </symbol>
  <symbol id="icon-search" viewBox="0 0 24 24">
    <circle cx="11" cy="11" r="7" fill="none" stroke="currentColor" stroke-width="2" />
    <path d="m16.5 16.5 5 5" stroke="currentColor" stroke-width="2" />
  </symbol>
</svg>

<!-- Usage -->
<svg width="24" height="24" aria-hidden="true"><use href="#icon-home" /></svg>
<button type="button">
  <svg width="24" height="24" aria-hidden="true"><use href="#icon-search" /></svg>
  <span>Search</span>
</button>
```

`href` is the modern attribute; `xlink:href` is the legacy form.

### 18.7 Styling SVG with CSS

```html
<svg class="icon" viewBox="0 0 24 24" aria-hidden="true">
  <path class="icon__path" d="…" />
</svg>
```

```css
.icon {
  width: 1.5rem;
  height: 1.5rem;
  fill: currentColor;
  stroke: currentColor;
  stroke-width: 2;
  stroke-linecap: round;
  stroke-linejoin: round;
  transition: color 150ms ease;
}

.icon--primary { color: var(--color-primary); }
button:hover .icon { color: var(--color-primary); }

/* Hover state on a part */
.icon__path {
  transition: d 300ms ease;
}
```

**Presentational attributes have lower priority than CSS.** `fill="#000"` in the markup is overridden by `fill: red` in a stylesheet.

### 18.8 Accessibility for SVG

```html
<!-- Decorative: hidden from assistive tech -->
<svg viewBox="0 0 24 24" aria-hidden="true" focusable="false">…</svg>

<!-- Meaningful: titled and described -->
<svg viewBox="0 0 100 100" role="img" aria-labelledby="chart-title chart-desc">
  <title id="chart-title">Bar chart of quarterly sales</title>
  <desc id="chart-desc">Sales rose from 12 million in Q1 to 42 million in Q4.</desc>
  <rect x="10" y="50" width="20" height="40" fill="#3b82f6" />
  …
</svg>

<!-- Interactive SVG: focusable, with a name -->
<svg viewBox="0 0 100 100" role="button" tabindex="0" aria-label="Play video">
  …
</svg>
```

> **`focusable="false"`** on decorative SVGs prevents old IE/Edge from adding them to the tab order.

Interactive SVG elements can take keyboard focus and ARIA roles:

```html
<svg viewBox="0 0 200 100">
  <a href="/details" aria-label="View details for Q1">…</a>
  <circle cx="50" cy="50" r="20" tabindex="0" role="button" aria-label="Add to cart" />
</svg>
```

### 18.9 Animating SVG

```css
.icon--spin {
  animation: spin 1s linear infinite;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

/* The transform-origin must be the centre */
.icon--spin {
  transform-origin: center;
  transform-box: fill-box;
}
```

SMIL animation (`<animate>`, `<animateTransform>`) also works and is supported in all modern browsers except old Edge/IE.

### 18.10 SVG in CSS and JS

```css
/* As a background */
.hero {
  background-image: url("/hero.svg");
  background-size: cover;
}

/* As a mask */
.mask {
  mask: url("/mask.svg") center / contain no-repeat;
}
```

```js
// Load and manipulate an SVG file
const response = await fetch('/chart.svg');
const text = await response.text();
document.querySelector('#host').innerHTML = text;

// Or use the DOM directly
const svg = document.querySelector('#host svg');
svg.setAttribute('width', '200');
```

> Injecting SVG via `innerHTML` executes scripts in some contexts — sanitize untrusted SVG.

---

## 19. MathML

MathML is a native markup language for mathematical notation, built into browsers.

```html
<math display="block">
  <mrow>
    <msup>
      <mi>a</mi>
      <mn>2</mn>
    </msup>
    <mo>+</mo>
    <msup>
      <mi>b</mi>
      <mn>2</mn>
    </msup>
    <mo>=</mo>
    <msup>
      <mi>c</mi>
      <mn>2</mn>
    </msup>
  </mrow>
</math>
```

```html
<!-- A fraction -->
<math>
  <mfrac>
    <mrow><mi>a</mi><mo>+</mo><mi>b</mi></mrow>
    <mrow><mi>c</mi><mo>+</mo><mi>d</mi></mrow>
  </mfrac>
</math>

<!-- Roots -->
<math>
  <msqrt><mi>x</mi><mo>+</mo><mn>1</mn></msqrt>
</math>

<math>
  <mroot>
    <mi>x</mi>
    <mn>3</mn>
  </mroot>
</math>

<!-- Accessible, with a text alternative -->
<math aria-label="a squared plus b squared equals c squared">
  <mrow>…</mrow>
</math>
```

### 19.1 The MathML elements you'll actually use

| Element | Meaning |
|---|---|
| `<math>` | The root math element. `display="block"` for centred, standalone math. |
| `<mrow>` | A horizontal group of elements. |
| `<mi>` | Identifier (variable name). |
| `<mn>` | Number. |
| `<mo>` | Operator (`+`, `−`, `×`, `=`). |
| `<mtext>` | Arbitrary text. |
| `<mfrac>` | Fraction: two children (numerator, denominator). |
| `<msup>` / `<msub>` | Superscript / subscript. |
| `<msubsup>` | Both. |
| `<msqrt>` / `<mroot>` | Square root / n-th root. |
| `<mtable>` / `<mtr>` / `<mtd>` | Math tables. |
| `<mfenced>` | Parentheses (deprecated in favour of `<mo>`). |
| `<menclose>` | Fenced expression. |

Modern browsers support MathML Core (a subset) natively — no MathJax needed for basic notation. MathJax/KaTeX remain useful for complex interactive or TeX-driven layouts.

## 20. The `<head>`: Metadata, SEO & Social

### 20.1 Essential metadata

```html
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>The Complete HTML Guide — Site Name</title>
  <meta name="description" content="Learn modern HTML: semantics, forms, accessibility, performance, and web components. Complete guide with examples." />
  <link rel="canonical" href="https://example.com/guides/html" />
  <meta name="robots" content="index, follow, max-image-preview:large" />
  <meta name="author" content="Jane Doe" />
  <meta name="theme-color" content="#3b82f6" />
</head>
```

| Tag | Purpose |
|---|---|
| `<title>` | The tab/heading title. **The single most important on-page SEO and a11y signal.** Must be unique per page. |
| `<meta name="description">` | The search-result snippet. ~155–160 characters. Not a ranking factor, but it determines click-through rate. |
| `<meta name="robots">` | `index`/`noindex`, `follow`/`nofollow`, `noarchive`, `nosnippet`, `max-snippet`, `max-image-preview`. |
| `<meta name="googlebot">` | Google's own directive (rarely needed). |
| `<meta name="author">` | Content author. |
| `<meta name="theme-color">` | Browser UI colour (address bar on mobile). |
| `<meta name="color-scheme">` | `light` / `dark` / `light dark` — tells the UA to render form controls and scrollbars appropriately. |
| `<meta name="referrer">` | Default referrer policy for the document. |
| `<link rel="canonical">` | The authoritative URL for this page (dedupes URLs). |

### 20.2 Viewport

```html
<meta name="viewport" content="width=device-width, initial-scale=1" />
```

| Token | Meaning |
|---|---|
| `width=device-width` | The layout viewport equals the device width. |
| `initial-scale=1` | 1 CSS pixel = 1 device pixel at the device's own resolution. |
| `viewport-fit=cover` | Extend to the notch/safe areas (pair with `env(safe-area-inset-*)` in CSS). |
| `maximum-scale` / `minimum-scale` / `user-scalable` | **Don't set these.** Pinching to zoom is an essential accessibility feature (WCAG 1.4.4). |

> **`user-scalable=no` is an accessibility violation** and is ignored by iOS Safari since iOS 10 anyway.

### 20.3 Open Graph (Facebook, LinkedIn, Slack, Discord)

```html
<meta property="og:type" content="website" />
<meta property="og:site_name" content="Example Site" />
<meta property="og:title" content="The Complete HTML Guide" />
<meta property="og:description" content="Everything you need to write modern, semantic HTML." />
<meta property="og:url" content="https://example.com/guides/html" />
<meta property="og:image" content="https://example.com/og/html.png" />
<meta property="og:image:width" content="1200" />
<meta property="og:image:height" content="630" />
<meta property="og:image:alt" content="A laptop displaying HTML source code" />
<meta property="og:locale" content="en_US" />
```

Use `property=` (not `name=`) for Open Graph — crawlers read the `property` attribute.

### 20.4 Twitter/X cards

```html
<meta name="twitter:card" content="summary_large_image" />
<meta name="twitter:title" content="The Complete HTML Guide" />
<meta name="twitter:description" content="Everything you need to write modern HTML." />
<meta name="twitter:image" content="https://example.com/og/html.png" />
<meta name="twitter:image:alt" content="A laptop displaying HTML source code" />
<meta name="twitter:site" content="@example" />
<meta name="twitter:creator" content="@jane" />
```

| `twitter:card` value | Layout |
|---|---|
| `summary` | Small square image |
| `summary_large_image` | Large 2:1 image — the default choice for articles |
| `player` | Video/audio player card |

**Twitter falls back to Open Graph** for anything you don't specify.

### 20.5 Alternate languages and mobile apps

```html
<!-- Tell search engines about translations -->
<link rel="alternate" hreflang="en" href="https://example.com/guides/html" />
<link rel="alternate" hreflang="en-GB" href="https://example.co.uk/guides/html" />
<link rel="alternate" hreflang="fr" href="https://example.fr/guides/html" />
<link rel="alternate" hreflang="x-default" href="https://example.com/guides/html" />

<!-- Deep links into native apps -->
<link rel="alternate" href="myapp://content/123" />

<!-- RSS -->
<link rel="alternate" type="application/rss+xml" title="Blog" href="/feed.xml" />

<!-- PDF -->
<link rel="alternate" type="application/pdf" href="/guide.pdf" />
```

### 20.6 Favicons and app icons

```html
<link rel="icon" href="/favicon.ico" sizes="any" />
<link rel="icon" href="/icon.svg" type="image/svg+xml" />
<link rel="icon" href="/icon-32.png" sizes="32x32" type="image/png" />
<link rel="icon" href="/icon-192.png" sizes="192x192" type="image/png" />
<link rel="apple-touch-icon" href="/apple-touch-icon.png" />
<link rel="manifest" href="/site.webmanifest" />
```

```json
{
  "name": "Example Site",
  "short_name": "Example",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#3b82f6",
  "icons": [
    { "src": "/icon-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "/icon-512.png", "sizes": "512x512", "type": "image/png" }
  ]
}
```

### 20.7 Structured data — JSON-LD

JSON-LD is the recommended way to mark up structured data. It's a `<script>` block that crawlers read.

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "The Complete HTML Guide",
  "description": "Everything you need to write modern, semantic, accessible HTML.",
  "image": ["https://example.com/og/html.png"],
  "datePublished": "2026-11-13T09:00:00Z",
  "dateModified": "2026-11-13T09:00:00Z",
  "author": {
    "@type": "Person",
    "name": "Jane Doe",
    "url": "https://example.com/authors/jane"
  },
  "publisher": {
    "@type": "Organization",
    "name": "Example",
    "logo": {
      "@type": "ImageObject",
      "url": "https://example.com/logo.png"
    }
  },
  "mainEntityOfPage": {
    "@type": "WebPage",
    "@id": "https://example.com/guides/html"
  },
  "keywords": ["html", "web development", "accessibility"],
  "wordCount": 12500
}
</script>
```

**Never** put untrusted data into JSON-LD without escaping — closing the `</script>` sequence inside a string can break out of the block. Escape `<` as `\u003c` in server-generated JSON-LD.

Common schema.org types: `Article`, `TechArticle`, `BlogPosting`, `Product`, `Recipe`, `Event`, `Organization`, `Person`, `FAQPage`, `BreadcrumbList`, `SoftwareApplication`, `Course`.

### 20.8 Microdata (the older alternative)

```html
<article itemscope itemtype="https://schema.org/Recipe">
  <h1 itemprop="name">Pancakes</h1>
  <p itemprop="description">Fluffy weekend pancakes.</p>
  <meta itemprop="prepTime" content="PT10M" />
  <meta itemprop="cookTime" content="PT15M" />

  <span itemprop="author" itemscope itemtype="https://schema.org/Person">
    <span itemprop="name">Jane</span>
  </span>
</article>
```

| Attribute | Purpose |
|---|---|
| `itemscope` | Starts a new item. |
| `itemtype` | The schema.org type URL. |
| `itemprop` | Names a property of the item. |
| `itemid` | A unique URL for the item. |
| `itemref` | Points to other `itemid`s for additional properties. |

**JSON-LD is preferred over microdata.** Microdata bloats the DOM and is harder to maintain. RDFa is a third option — effectively unused.

### 20.9 `<title>` best practices

```html
<!-- ❌ -->
<title>Page 3</title>
<title>Home</title>

<!-- ✅ -->
<title>Semantic HTML: A Complete Guide | Example</title>
```

- Front-load the important words (they're used as the search-result link text).
- Keep it under ~60 characters so it isn't truncated.
- Include the brand at the end, separated by `|`, `·`, or `—`.
- Every page needs a unique one.

---

## 21. Resource Loading & Performance Hints

### 21.1 `<link>` and its `rel` values

```html
<!-- Stylesheet -->
<link rel="stylesheet" href="styles.css" />

<!-- Preload: fetch this resource now, at high priority -->
<link rel="preload" href="/fonts/inter.woff2" as="font" type="font/woff2" crossorigin />
<link rel="preload" href="/img/hero.webp" as="image" fetchpriority="high" />

<!-- Prefetch: likely to be needed on the *next* navigation -->
<link rel="prefetch" href="/next-page.js" as="script" />

<!-- (rel="prerender" is deprecated — use the Speculation Rules API, §22.8) -->

<!-- Preconnect: open the TCP/TLS connection early -->
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />

<!-- DNS prefetch: resolve the hostname only -->
<link rel="dns-prefetch" href="https://example.com" />

<!-- Module preload: fetch a module and its dependency graph -->
<link rel="modulepreload" href="/app.js" />

<!-- Manifest, canonical, icons, prefetch — all covered above -->
```

| `rel` | When to use |
|---|---|
| `stylesheet` | A CSS file. |
| `preload` | You know the resource is needed **on this page, right now**, and it's not discoverable by the parser (fonts, hero images). |
| `prefetch` | Likely needed on the **next** navigation (idle time, low priority). |
| `prerender` | Next navigation, and you want the full page rendered ahead of time. Expensive. |
| `preconnect` | A third-party origin you'll need — saves DNS + TCP + TLS round trips. |
| `dns-prefetch` | A third-party origin — saves DNS only. Cheaper than `preconnect`. |
| `modulepreload` | A JS module needed immediately. Avoids the module waterfall. |

> **Preload is not free.** Every preloaded resource competes for bandwidth. Over-preloading delays the resources that matter. Preload only what is (a) definitely needed, (b) not discoverable by the parser, and (c) high priority — typically fonts and LCP images.

```html
<!-- ✅ The font preload pattern -->
<link rel="preload" href="/fonts/inter-var.woff2" as="font" type="font/woff2" crossorigin />
<style>
  @font-face {
    font-family: 'Inter';
    src: url('/fonts/inter-var.woff2') format('woff2') tech('variations');
    font-display: swap;
  }
</style>
```

`crossorigin` on the preload is **required** — fonts are fetched in CORS mode, and without the attribute the preload is fetched twice.

### 21.2 The `as` attribute

`as` tells the browser what the resource is, so it can:
- Prioritise it correctly.
- Verify the preload matches (a mismatch logs a console warning and is ignored).
- Apply CORS rules (`as="font"` requires `crossorigin`).

Valid values: `audio`, `video`, `track`, `script`, `style`, `font`, `image`, `fetch`, `object`, `embed`, `document`, `worker`, `sharedworker`, `manifest`.

### 21.3 Media attributes on `<link>` and `<script>`

```html
<link rel="stylesheet" href="print.css" media="print" />
<link rel="stylesheet" href="styles.css" media="(min-width: 48rem)" />
<script src="analytics.js" async></script>
```

`media` on `<link>` makes the stylesheet **non-render-blocking** when it doesn't match. A classic print-CSS trick.

### 21.4 Font loading

```html
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Inter:wght@400;700&display=swap" />
```

```css
@font-face {
  font-family: 'Inter';
  src: url('/fonts/inter.woff2') format('woff2');
  font-weight: 100 900;
  font-style: normal;
  font-display: swap;      /* or: optional, fallback, block */
  unicode-range: U+0000-00FF, U+0131, U+0152-0153;
}
```

| `font-display` | Behaviour |
|---|---|
| `block` | Invisible text for up to 3s. FOIT. |
| `swap` | Fallback shown immediately, swapped when the font loads. FOUT. |
| `optional` | Font used only if it loads within ~100ms. No layout shift. |
| `fallback` | Short block period, then swap. |

### 21.5 Script loading: `defer`, `async`, `type="module"`

```html
<!-- Classic: parser-blocking, executes in order, before DOMContentLoaded -->
<script src="legacy.js"></script>

<!-- defer: download in parallel, execute in order, after parsing -->
<script src="deferred.js" defer></script>

<!-- async: download in parallel, execute as soon as it arrives (any order) -->
<script src="analytics.js" async></script>

<!-- Module: deferred by default, always in strict mode, CORS-checked -->
<script type="module" src="app.js"></script>

<!-- Inline module: deferred by default -->
<script type="module">
  import { render } from './render.js';
  render();
</script>
```

| | Blocks parsing? | Execution order | `DOMContentLoaded` |
|---|---|---|---|
| Classic | ✅ Yes | In document order | After all classic + deferred scripts |
| `defer` | ❌ No | In document order | After all deferred scripts |
| `async` | ❌ No | As soon as loaded | **Not** blocked by it |
| `type="module"` | ❌ No | In document order (like `defer`) | After module execution |

**Rule of thumb:**
- `defer` for your own scripts (order matters, needs the DOM).
- `async` for third-party analytics — order doesn't matter and it shouldn't block anything.
- `type="module"` for everything new (it implies `defer`).

### 21.6 `nomodule` and legacy browsers

```html
<script type="module" src="app.js"></script>
<script nomodule src="app.legacy.js"></script>
```

Modern browsers ignore `<script nomodule>`; old browsers ignore `<script type="module">`. You only need this if you still support pre-ES-module browsers (i.e., IE11 or very old Safari) — most projects no longer do.

### 21.7 Preloading modules to break the waterfall

ES module graphs are inherently sequential: the browser discovers `import` dependencies one level deep at a time.

```html
<link rel="modulepreload" href="/app.js" />
<link rel="modulepreload" href="/router.js" />
<link rel="modulepreload" href="/components/card.js" />
```

Or do it in JS:

```js
const links = [
  { rel: 'modulepreload', href: '/router.js' },
  { rel: 'modulepreload', href: '/components/card.js' },
];
for (const link of links) {
  const el = document.createElement('link');
  el.rel = link.rel;
  el.href = link.href;
  document.head.append(el);
}
```

### 21.8 Priority hints and `fetchpriority`

```html
<!-- LCP image: high priority -->
<img src="/hero.webp" alt="…" fetchpriority="high" />

<!-- Below-the-fold: lazy, low priority -->
<img src="/below.webp" alt="…" loading="lazy" fetchpriority="low" />

<!-- The stylesheet is more important than the print stylesheet -->
<link rel="stylesheet" href="styles.css" fetchpriority="high" />
<link rel="stylesheet" href="print.css" media="print" fetchpriority="low" />
```

### 21.9 Content-Security-Policy via meta

```html
<meta
  http-equiv="Content-Security-Policy"
  content="default-src 'self';
           script-src 'self' 'nonce-r4nd0m' https://cdn.example.com;
           style-src 'self' 'nonce-r4nd0m';
           img-src 'self' data: https:;
           font-src 'self' https://fonts.gstatic.com;
           connect-src 'self' https://api.example.com;
           base-uri 'self';
           form-action 'self';
           object-src 'none'"
/>
```

> **Prefer the HTTP header** over the `<meta>` tag. `frame-ancestors`, `report-uri`, and `sandbox` are **ignored** in `<meta>`, and some directives behave inconsistently. Use the meta version only where you can't set headers.

---

## 22. Scripts, Modules & Import Maps

### 22.1 The `<script>` element

```html
<!-- External -->
<script src="app.js"></script>

<!-- Inline -->
<script>
  console.log('hello');
</script>

<!-- Module -->
<script type="module" src="app.js"></script>

<!-- JSON data block (not executed) -->
<script type="application/json" id="page-data">
  { "title": "HTML Guide", "tags": ["html", "a11y"] }
</script>

<!-- Import map -->
<script type="importmap">
  { "imports": { "lodash": "/vendor/lodash.js" } }
</script>
```

### 22.2 Reading JSON from a script tag

```html
<script type="application/json" id="page-data">
  { "title": "HTML Guide", "tags": ["html", "a11y"] }
</script>
```

```js
const data = JSON.parse(document.querySelector('#page-data').textContent);
```

This is a clean way to pass server-rendered data to client-side JavaScript without a network round trip. Escape `<` as `\u003c` in the JSON to be safe.

### 22.3 ES modules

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

const c = new Circle();
console.log(area(2), math.PI);
```

```js
// Dynamic import
const { area } = await import('./math.js');

// Conditional import
if (userNeedsEditor) {
  const { Editor } = await import('./editor.js');
  app.setEditor(new Editor());
}
```

| Syntax | Meaning |
|---|---|
| `import x from 'm'` | Default import |
| `import { a, b as c } from 'm'` | Named imports (with renaming) |
| `import * as ns from 'm'` | Namespace import |
| `import 'm'` | Side-effect only |
| `export default` | One default export per module |
| `export { a, b }` | Named exports |
| `export * from 'm'` | Re-export everything |
| `export { a } from 'm'` | Re-export specific names |
| `export const x = 1` | Inline export |

### 22.4 Module resolution and `type="module"` gotchas

- Module scripts are **always deferred** and execute in document order.
- They run in **strict mode** automatically.
- They are subject to **CORS** — they must be served with CORS headers (same-origin is fine).
- `file://` breaks modules — you need a real server.
- Top-level `await` is allowed in modules.

### 22.5 Import maps

Import maps let you map bare specifiers to real URLs, so you don't need a bundler.

```html
<script type="importmap">
{
  "imports": {
    "react": "https://esm.sh/react@19.0.0",
    "react-dom/client": "https://esm.sh/react-dom@19.0.0/client",
    "date-fns/": "https://esm.sh/date-fns@4.1.0/",
    "@app/": "/src/"
  }
}
</script>

<script type="module">
  import React from 'react';
  import { format } from 'date-fns/format';
  import { helper } from '@app/utils/helper.js';
</script>
```

Rules:
- Historically a document could have **only one** import map. Newer browsers merge several, but for broad compatibility keep a single map. (`"scopes"` — different mappings for different importing paths — is a key *inside* the map, not a second map.)
- It must appear **before any module script** in the document.
- Trailing-slash keys map a **prefix**; exact keys map a **single specifier**.

```json
{
  "imports": {
    "react": "https://esm.sh/react@19.0.0",
    "date-fns/": "https://esm.sh/date-fns@4.1.0/"
  },
  "scopes": {
    "/legacy/": {
      "react": "https://esm.sh/react@17.0.2"
    }
  }
}
```

### 22.6 When to use import maps vs a bundler

| | Import map | Bundler (Vite, esbuild, webpack) |
|---|---|---|
| Setup | Zero | Real build step |
| Dev experience | Raw URLs, no HMR | HMR, fast rebuild |
| Tree-shaking | ❌ | ✅ |
| TypeScript | ❌ | ✅ (transpiles) |
| Best for | Small libraries, no-build progressive enhancement, CDN-based apps | Real applications |

### 22.7 Inline module scripts and CSP

```html
<!-- Requires a nonce or hash under a strict CSP -->
<script type="module" nonce="r4nd0m">
  import { init } from './app.js';
  init();
</script>
```

Under `script-src 'self'` (no `unsafe-inline`), inline scripts are blocked. Nonces and hashes are the escape hatch:

```html
<script type="module" nonce="r4nd0m">…</script>
```

### 22.8 `type` attribute values for `<script>`

| `type` | Behaviour |
|---|---|
| *(omitted)* | Classic script. |
| `module` | ES module. |
| `application/ld+json` | Not executed — structured data. |
| `application/json` | Not executed — data block. |
| `importmap` | Not executed — import map. |
| `speculationrules` | Not executed — Speculation Rules API. |

```html
<!-- Speculation Rules: prefetch + prerender the next page -->
<script type="speculationrules">
{
  "prerender": [
    { "where": { "href_matches": "/*" }, "eagerness": "moderate" }
  ]
}
</script>
```

The **Speculation Rules API** lets you declaratively opt into prerendering for likely navigations, with automatic rollback if the user doesn't navigate. Chrome-only (and Safari 18.2+).

## 23. Accessibility (a.k.a. a11y)

Accessibility is not a feature you add at the end. It's a property of the document you write from the first line.

### 23.1 The four principles (WCAG)

| Principle | Question | In HTML terms |
|---|---|---|
| **Perceivable** | Can people perceive it? | Text alternatives for images, captions for video, semantic structure, colour contrast, zoom support |
| **Operable** | Can they use it? | Keyboard access, focus order, no traps, time limits that can be extended |
| **Understandable** | Can they understand it? | Clear labels, consistent navigation, error messages that say how to fix it, `lang` set |
| **Robust** | Does it work with their tools? | Valid markup, correct ARIA, compatible with screen readers |

### 23.2 Semantic HTML first — always

**The first rule of ARIA:**

> *Don't use ARIA if a native HTML element provides the semantics you need.*

That is the first rule in the W3C's [*Using ARIA*](https://www.w3.org/TR/using-aria/) guide. Native elements come with keyboard behaviour, focus management, and role mapping already correct and tested by browser vendors.

```html
<!-- ❌ ARIA reinventing a button -->
<div role="button" tabindex="0" onclick="save()">Save</div>
<!-- No Enter/Space activation, no disabled state, no form participation -->

<!-- ✅ -->
<button type="button" onclick="save()">Save</button>
```

```html
<!-- ❌ ARIA reinventing a list -->
<ul role="presentation">
  <li role="listitem">…</li>
</ul>

<!-- ✅ -->
<ul><li>…</li></ul>
```

### 23.3 Keyboard accessibility

Every interactive element must be reachable and operable with the keyboard.

| Key | Action |
|---|---|
| `Tab` / `Shift+Tab` | Move focus forward / backward |
| `Enter` | Activate a link or button; submit a form |
| `Space` | Toggle a checkbox, activate a button, select a radio |
| `Arrow keys` | Move within radio groups, `select` lists, menus, grids, tab lists |
| `Home` / `End` | First / last item in a composite widget |
| `Esc` | Close a dialog, popover, or menu |
| `Page Up` / `Page Down` | Scroll |

**The `tabindex` rules:**

```html
<!-- Natural order — the default -->
<button>Focusable</button>

<!-- Not reachable by Tab, but programmatically focusable -->
<button tabindex="-1">Focusable via JS only</button>

<!-- ❌ NEVER do this: positive tabindex overrides the natural order globally -->
<button tabindex="3">Third</button>
```

> **Never use a positive `tabindex`.** It creates a fragile global ordering that breaks the moment the DOM changes. Fix order in the DOM instead.

### 23.4 Focus management

```css
/* A visible focus indicator — never remove it without replacing it */
:focus-visible {
  outline: 2px solid currentColor;
  outline-offset: 2px;
}

/* For very old browsers */
:focus:not(:focus-visible) {
  outline: none;
}
```

```html
<!-- Skip link: the first focusable element on the page -->
<a class="skip-link" href="#main-content">Skip to main content</a>
```

```css
.skip-link {
  position: absolute;
  top: -100%;
  left: 0.5rem;
  padding: 0.5rem 1rem;
  background: #fff;
  color: #0f172a;
  z-index: 100;
}

.skip-link:focus {
  top: 0.5rem;
}
```

```html
<main id="main-content" tabindex="-1">
  …
</main>
```

`tabindex="-1"` on the target lets JS move focus there (`element.focus()`) without adding it to the tab order.

### 23.5 `aria-*` attributes — the four categories

| Category | Attributes | Purpose |
|---|---|---|
| **Roles** | `role="button"`, `role="dialog"`, `role="alert"` | What the element *is*. |
| **States** | `aria-expanded`, `aria-selected`, `aria-checked`, `aria-pressed`, `aria-disabled`, `aria-busy` | Current condition. |
| **Properties** | `aria-label`, `aria-labelledby`, `aria-describedby`, `aria-controls`, `aria-owns`, `aria-live` | Static relationships/info. |
| **Values** | `aria-level`, `aria-valuenow`, `aria-valuemin`, `aria-valuemax`, `aria-valuetext` | Numeric range info. |

### 23.6 Common ARIA patterns

**Accordion:**

```html
<h3>
  <button
    type="button"
    aria-expanded="false"
    aria-controls="panel-1"
    id="accordion-1"
  >
    Shipping
  </button>
</h3>
<div id="panel-1" role="region" aria-labelledby="accordion-1" hidden>
  <p>We ship in 2–3 business days.</p>
</div>
```

**Tabs:**

```html
<div role="tablist" aria-label="Settings">
  <button role="tab" id="tab-1" aria-selected="true" aria-controls="panel-1">General</button>
  <button role="tab" id="tab-2" aria-selected="false" aria-controls="panel-2" tabindex="-1">Advanced</button>
</div>

<div role="tabpanel" id="panel-1" aria-labelledby="tab-1">…</div>
<div role="tabpanel" id="panel-2" aria-labelledby="tab-2" hidden>…</div>
```

The roving-tabindex pattern: the selected tab has `tabindex="0"`, the rest `tabindex="-1"`, and arrow keys move selection.

**Disclosure (details/summary):** the native `<details>` already does this — don't add ARIA to it.

**Modal dialog:**

```html
<div role="dialog" aria-modal="true" aria-labelledby="dialog-title">
  <h2 id="dialog-title">Confirm</h2>
  …
</div>
```

But use `<dialog>.showModal()` instead — it gives you focus trapping, `Esc`, and inertness for free.

**Tooltip:**

```html
<button type="button" aria-describedby="tip">Info</button>
<span role="tooltip" id="tip">Extra information</span>
```

**Live region (status):**

```html
<div role="status" aria-live="polite" aria-atomic="true"></div>
```

**Alert:**

```html
<div role="alert" aria-live="assertive" aria-atomic="true"></div>
```

### 23.7 Accessible names

Every interactive element needs an accessible name. In priority order:

1. **Native text content**: `<button>Save</button>`
2. **`<label for>`**: `<input id="email"><label for="email">Email</label>`
3. **`aria-labelledby`** (references visible text):
   ```html
   <button aria-labelledby="btn-text">…</button><span id="btn-text" hidden>Save changes</span>
   ```
4. **`aria-label`** (a string): `<button aria-label="Close dialog">×</button>`

> **`aria-label` overrides the visible text.** If a button shows "Save" but has `aria-label="Submit form"`, the screen reader says "Submit form" while sighted users see "Save". That's a WCAG 2.5.3 (Label in Name) failure. Rule: the accessible name must **contain** the visible label text.

```html
<!-- ❌ Mismatch -->
<button aria-label="Submit the form">Save</button>

<!-- ✅ Visible text is inside the accessible name -->
<button aria-label="Save — submit the form">Save</button>
```

### 23.8 `aria-describedby` vs `aria-labelledby` vs `aria-label`

| Attribute | Purpose | Use for |
|---|---|---|
| `aria-label` | The name | Short, self-contained labels on icon buttons |
| `aria-labelledby` | The name, from other elements | When the visible text is elsewhere in the DOM |
| `aria-describedby` | Extra description | Help text, error messages, hints |
| `aria-details` | Extended description | Long-form content (better support than `describedby` for big blocks) |

### 23.9 `aria-hidden` and `inert`

```html
<!-- Hide decorative content from screen readers (it stays visible) -->
<button aria-hidden="true" tabindex="-1">★</button>

<!-- Hide content from everyone AND remove it from the tab order -->
<div inert>
  <button>This button can't be focused</button>
</div>
```

| | Visible | In a11y tree | Focusable |
|---|---|---|---|
| `aria-hidden="true"` | ✅ | ❌ | ✅ (still focusable — a bug!) |
| `hidden` | ❌ | ❌ | ❌ |
| `inert` | ✅ | ❌ | ❌ |

> **Never put `aria-hidden="true"` on a focusable element.** It's a WCAG failure and a common source of "ghost focus" bugs. Use `inert` for the whole subtree, or `aria-hidden` + `tabindex="-1"` on the children.

### 23.10 The accessibility tree

```
DOM  ──(browser computes)──▶  Accessibility Tree  ──▶  Screen reader
```

The accessibility tree is a *filtered* view of the DOM. Browsers compute it from:
- The element's **implicit role** (from the tag).
- Any explicit `role` attribute (overrides the implicit role).
- The accessible **name** and **description**.
- **State** properties.
- Visibility (`display: none`, `visibility: hidden`, `hidden`, `aria-hidden`).

Useful tools for inspecting it:
- **Chrome DevTools → Elements → Accessibility pane** (the tree of computed roles).
- **Firefox → Accessibility Inspector** (full tree, contrast checks, form labels).
- **axe DevTools** (extension) — automated rule checking.
- **Chrome's "Rendering → DOM snapshots"** (`chrome://accessibility/`).

### 23.11 Colour and contrast

WCAG contrast ratios:

| Level | Normal text | Large text (≥18.66px bold or ≥24px) |
|---|---|---|
| AA | 4.5:1 | 3:1 |
| AAA | 7:1 | 4.5:1 |

```css
/* ✅ Passes AA */
color: #1e293b;        /* on #ffffff → 14.6:1 */
background: #ffffff;

/* ❌ Fails AA */
color: #a3a3a3;        /* on #ffffff → 2.5:1 */
```

**Never encode information in colour alone.** Add text, an icon, or a pattern:

```html
<span class="status status--error">
  <span aria-hidden="true">✕</span> Failed
</span>
```

Also remember:
- Focus indicators need 3:1 contrast against adjacent colours.
- UI components and graphical objects need 3:1 (WCAG 1.4.11).
- `prefers-color-scheme` and `prefers-contrast` for user preferences.
- `forced-colors` mode (Windows High Contrast) — use `forced-color-adjust` sparingly and test.

```css
@media (prefers-contrast: more) {
  :root { --border-color: #000; }
}

@media (forced-colors: active) {
  .status { border: 1px solid currentColor; }
}
```

### 23.12 Motion and animation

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

WCAG 2.3.3 (AAA) forbids animation that triggers vestibular disorders. Respect the user's OS-level preference.

### 23.13 Media accessibility

```html
<!-- Captions -->
<video controls>
  <source src="movie.mp4" type="video/mp4" />
  <track kind="captions" src="captions.vtt" srclang="en" label="English" default />
</video>

<!-- Audio description (as a separate described video or a description track) -->
<video controls>
  <source src="movie.mp4" type="video/mp4" />
  <track kind="descriptions" src="desc.vtt" srclang="en" label="English descriptions" />
</video>

<!-- Transcript for audio -->
<audio controls src="interview.mp3"></audio>
<p><a href="/interview-transcript">Read the transcript</a></p>
```

### 23.14 Accessibility testing checklist

**Automated (catches ~30–40% of issues):**
- [ ] axe DevTools / Lighthouse accessibility audit — every page
- [ ] WAVE (wave.webaim.org)
- [ ] Chrome Lighthouse → Accessibility tab

**Manual:**
- [ ] Unplug the mouse — can you complete every task?
- [ ] `Tab` through the page — is the order logical? Is every focus target visible?
- [ ] `Shift+Tab` back out — no traps.
- [ ] Zoom to 200% and 400% — no horizontal scroll, no overlapping content.
- [ ] Read the page with a screen reader (NVDA + Firefox, VoiceOver + Safari, Orca + Firefox).
- [ ] Turn on the OS high-contrast mode.
- [ ] Turn on "reduce motion".
- [ ] Greyscale the page — is any information lost?
- [ ] Disable CSS — is the content still in a sensible order?
- [ ] Disable JavaScript — does the core task still work?

### 23.15 Landmark summary for a screen reader user

```
Banner      →  <header> at body level
Navigation  →  <nav> (labelled)
Main        →  <main>
Complementary → <aside>
Content info→  <footer> at body level
Form        →  <form> (labelled)
Search      →  <search>
```

---

## 24. ARIA in Depth

### 24.1 The full role catalogue (the useful subset)

**Landmarks:**
`banner`, `complementary`, `contentinfo`, `form`, `main`, `navigation`, `region`, `search`

**Document structure:**
`article`, `blockquote`, `caption`, `cell`, `code`, `columnheader`, `definition`, `deletion`, `directory`, `document`, `emphasis`, `figure`, `generic`, `group`, `heading`, `img`, `insertion`, `list`, `listitem`, `math`, `none`, `note`, `paragraph`, `presentation`, `row`, `rowgroup`, `rowheader`, `separator`, `strong`, `subscript`, `superscript`, `table`, `term`, `time`, `toolbar`

**Widgets:**
`button`, `checkbox`, `combobox`, `grid`, `gridcell`, `link`, `listbox`, `menu`, `menubar`, `menuitem`, `menuitemcheckbox`, `menuitemradio`, `option`, `progressbar`, `radio`, `radiogroup`, `scrollbar`, `searchbox`, `separator`, `slider`, `spinbutton`, `switch`, `tab`, `table`, `tablist`, `tabpanel`, `textbox`, `tree`, `treegrid`, `treeitem`

**Live regions:**
`alert`, `log`, `marquee`, `status`, `timer`

**Window/overlay:**
`dialog`, `alertdialog`

**Document/application:**
`application`, `associationlist`, `comment`, `command`, `composite`, `input`, `range`, `section`, `sectionhead`, `select`, `toolbar`, `widget`, `window`

### 24.2 The abstract roles you should never use directly

`command`, `composite`, `input`, `landmark`, `range`, `roletype`, `section`, `sectionhead`, `select`, `structure`, `widget`, `window` are **abstract** — they exist to organise the taxonomy and must not be used in markup.

### 24.3 Roles that map to native elements

| Prefer | Over |
|---|---|
| `<button>` | `role="button"` |
| `<a href>` | `role="link"` |
| `<h1>`–`<h6>` | `role="heading" aria-level="3"` |
| `<ul>`/`<ol>` | `role="list"` |
| `<input type="checkbox">` | `role="checkbox" aria-checked="true"` |
| `<input type="radio">` | `role="radio"` |
| `<select>` | `role="combobox"` / `role="listbox"` |
| `<table>` | `role="table"`, `role="row"`, `role="cell"` |
| `<img alt="…">` | `role="img"` |
| `<nav>` | `role="navigation"` |
| `<form>` | `role="form"` |
| `<details>`/`<summary>` | `role="group"` + `aria-expanded` |

### 24.4 The most-used ARIA attributes

| Attribute | Applies to | Notes |
|---|---|---|
| `aria-expanded` | `button`, `combobox`, etc. | `true`/`false` |
| `aria-selected` | `option`, `tab`, `row`, `gridcell`, `columnheader`, `rowheader`, `treeitem` | Boolean |
| `aria-checked` | `checkbox`, `radio`, `menuitemcheckbox`, `menuitemradio`, `switch`, `treeitem` | `true`/`false`/`mixed` |
| `aria-pressed` | `button` | Toggle button state |
| `aria-disabled` | any | Prefer the `disabled` attribute on native controls |
| `aria-hidden` | any | Hides from the a11y tree only |
| `aria-modal` | `dialog`, `alertdialog` | `true` |
| `aria-busy` | any | "Loading" — announce when done |
| `aria-invalid` | `input`, `textarea`, `select` | `true`/`false`/`grammar`/`spelling` |
| `aria-required` | `input`, etc. | Prefer `required` |
| `aria-live` | region | `off` (default), `polite`, `assertive` |
| `aria-atomic` | live region | Announce the whole region on change |
| `aria-relevant` | live region | `additions`, `removals`, `text`, `all` |
| `aria-current` | link, etc. | `page`, `step`, `location`, `date`, `time`, `true` |
| `aria-posinset` / `aria-setsize` | `option`, `row`, `tabitem`, `treeitem` | Position in a set |
| `aria-level` | `heading`, `listitem`, `treeitem` | Hierarchy depth |
| `aria-orientation` | `scrollbar`, `slider`, `separator`, `tablist` | `horizontal`/`vertical` |
| `aria-valuenow` / `aria-valuemin` / `aria-valuemax` | `slider`, `spinbutton`, `progressbar`, `scrollbar` | Range |
| `aria-valuetext` | `slider`, `spinbutton` | Human-readable value ("50 percent") |
| `aria-describedby` | any | Description |
| `aria-controls` | any | References an element this one controls |
| `aria-owns` | any | Reparents elements in the a11y tree |
| `aria-labelledby` | any | Name from other elements |
| `aria-flowto` | any | Sequential reading order (limited support) |

### 24.5 `aria-live` in practice

```html
<!-- Polite: waits for a pause, doesn't interrupt -->
<div id="search-status" role="status" aria-live="polite"></div>

<!-- Assertive: interrupts immediately. Use sparingly (errors only). -->
<div id="form-error" role="alert"></div>
```

```js
const status = document.querySelector('#search-status');

function announce(message) {
  status.textContent = '';        // force a change so it re-announces
  requestAnimationFrame(() => {
    status.textContent = message;
  });
}

announce('12 results found');
```

> The live region must exist in the DOM **before** the content changes. Inserting a region and its text at the same time often isn't announced.

### 24.6 `aria-current`

```html
<nav aria-label="Breadcrumb">
  <ol>
    <li><a href="/">Home</a></li>
    <li><a href="/guides">Guides</a></li>
    <li><a href="/guides/html" aria-current="page">HTML</a></li>
  </ol>
</nav>
```

`aria-current="page"` tells the user where they are. `aria-current="step"` is for step indicators.

### 24.7 The "no ARIA is better than bad ARIA" rule

An element with an **incorrect** role is often worse than an element with **no** role, because AT trusts the role and applies the wrong expectations.

```html
<!-- ❌ role="list" on a div that isn't a list -->
<div role="list">
  <div role="listitem">Item</div>
</div>

<!-- ✅ Just use a real list -->
<ul><li>Item</li></ul>
```

### 24.8 `role="presentation"` and `role="none"`

Remove semantics where they're noise:

```html
<!-- A table used purely for layout — keep it out of the a11y tree -->
<table role="presentation">
  <tr>
    <td><img src="/logo.svg" alt="Example" /></td>
    <td><nav aria-label="Footer">…</nav></td>
  </tr>
</table>

<!-- Nesting an image inside a link: the image needs no role -->
<a href="/home">
  <img src="/logo.svg" alt="" role="presentation" />
</a>
```

### 24.9 Hiding content — the full toolkit

```html
<!-- Visually hidden but available to screen readers -->
<span class="sr-only">Skip to content</span>

<!-- Hidden from everyone -->
<div hidden>Not rendered, not in the a11y tree</div>

<!-- Hidden from AT but still visible (rare) -->
<span aria-hidden="true">★</span>

<!-- Hidden from AT and not focusable -->
<div inert>…</div>
```

```css
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip-path: inset(50%);          /* `clip` is deprecated; keep it only as a legacy fallback */
  white-space: nowrap;
  border: 0;
}
```

> **Don't use `display: none` or `visibility: hidden` for screen-reader-only text** — those remove it from the a11y tree entirely.

### 24.10 ARIA and CSS attribute selectors

```css
/* Style based on ARIA state */
[aria-expanded="true"] .chevron {
  transform: rotate(180deg);
}

[aria-current="page"] {
  font-weight: 700;
  text-decoration: underline;
}

/* Disabled-looking styles driven by the real state */
[aria-disabled="true"] {
  opacity: 0.6;
  cursor: not-allowed;
}
```

Styling from ARIA attributes keeps the visual state and the announced state in sync — there is only one source of truth. Do **not** write `[aria-hidden="true"] { display: none; }`: `aria-hidden` exists precisely for content that stays *visible* (decorative icons, duplicated text) but should be skipped by assistive technology.

### 24.11 Native semantics vs ARIA — a decision table

| Need | Use this |
|---|---|
| A button that does something | `<button>` |
| A link to a URL | `<a href>` |
| A disclosure | `<details>`/`<summary>` |
| A modal | `<dialog>` + `showModal()` |
| A menu of actions | `<menu>` or `role="menu"` (only for application-style menus) |
| A list of links | `<nav><ul><li><a>` |
| A tooltip | `title` attribute or `role="tooltip"` + `aria-describedby` |
| Live updating text | `role="status"` |
| An error announcement | `role="alert"` |
| Tabs | `<button role="tab">` in a `role="tablist"` |
| A progress indicator | `<progress>` or `role="progressbar"` with `aria-valuenow` |

## 25. Internationalization

### 25.1 Language declaration

```html
<html lang="en">
```

The `lang` attribute tells:
- Screen readers which pronunciation rules to use.
- Browsers which font and hyphenation rules to apply.
- Search engines which language your page is in.
- Translation tools that a "Translate this page" offer is appropriate.

**Put `lang` on every element that introduces a language change:**

```html
<p>The French word for "hello" is <span lang="fr">bonjour</span>.</p>
<p>He replied: <q lang="ja">こんにちは</q></p>

<p lang="de">Dieser Absatz ist auf Deutsch.</p>
```

### 25.2 BCP 47 language tags

```
language[-script][-region][-variant]
```

| Tag | Meaning |
|---|---|
| `en` | English (any region) |
| `en-US` | English (United States) |
| `en-GB` | English (United Kingdom) |
| `zh-Hans` | Chinese (Simplified script) |
| `zh-Hant` | Chinese (Traditional script) |
| `pt-BR` | Portuguese (Brazil) |
| `sr-Latn` | Serbian (Latin script) |

Use `lang` (not `xml:lang`) in HTML.

### 25.3 Right-to-left languages

```html
<html lang="ar" dir="rtl">
```

Set `dir="rtl"` on the root for RTL languages; `dir` is inherited. Then use CSS logical properties so the layout flips automatically:

```css
/* ❌ Physical properties: don't flip */
.card {
  margin-left: 1rem;
  padding-right: 2rem;
  text-align: left;
}

/* ✅ Logical properties: flip automatically */
.card {
  margin-inline-start: 1rem;
  padding-inline-end: 2rem;
  text-align: start;
}
```

| Physical | Logical |
|---|---|
| `margin-left` / `margin-right` | `margin-inline-start` / `margin-inline-end` |
| `padding-left` / `padding-right` | `padding-inline-start` / `padding-inline-end` |
| `border-left` / `border-right` | `border-inline-start` / `border-inline-end` |
| `text-align: left` | `text-align: start` |
| `width` | `inline-size` |
| `height` | `block-size` |
| `left` / `right` | `inset-inline-start` / `inset-inline-end` |
| `float: left` | `float: inline-start` |

### 25.4 Bidirectional text isolation

```html
<!-- An email address inside RTL text -->
<p dir="rtl">
  تم الإرسال إلى <bdi dir="ltr">user@example.com</bdi> بنجاح
</p>

<!-- Force a specific direction -->
<p dir="rtl"><bdo dir="ltr">This stays LTR</bdo></p>

<!-- Let the browser decide (first strong character wins) -->
<p dir="auto">Hello</p>
```

| Element | Purpose |
|---|---|
| `bdi` | Isolate — the element's direction is determined independently. **Use this.** |
| `bdo` | Override — forces a direction on its contents. |
| `dir="auto"` | Determine direction from the content's first strong character. |

### 25.5 Dates, numbers and currency

```html
<time datetime="2026-11-13">13/11/2026</time>
```

For runtime formatting, use the `Intl` API — never hand-roll it:

```js
new Intl.DateTimeFormat('fr-FR', { dateStyle: 'long' })
     .format(new Date('2026-11-13'));
// → "13 novembre 2026"

new Intl.NumberFormat('de-DE', { style: 'currency', currency: 'EUR' })
     .format(1234.5);
// → "1.234,50 €"

new Intl.RelativeTimeFormat('es', { numeric: 'auto' })
     .format(-3, 'day');
// → "hace 3 días"
```

### 25.6 `<ruby>` for East Asian text

See §8.4. Ruby annotations are the standard way to show furigana/phonetic guides.

### 25.7 Locale-aware sorting

```js
const names = ['Zoë', 'Adam', 'Émile', 'Bär'];
names.sort((a, b) => a.localeCompare(b, 'de'));
// → ["Adam", "Bär", "Émile", "Zoë"]
```

`localeCompare` with an explicit locale handles accented characters and language-specific collation rules. Plain `sort()` compares UTF-16 code units and gives nonsense results.

---

## 26. Security & Privacy

### 26.1 Cross-Site Scripting (XSS)

The core rule: **never insert untrusted data into HTML without escaping.**

```js
// ❌ XSS vulnerability
element.innerHTML = userInput;

// ✅ Safe: textContent never parses HTML
element.textContent = userInput;

// ✅ Safe: build DOM nodes explicitly
const li = document.createElement('li');
li.textContent = userInput;
ul.append(li);
```

**Safe HTML insertion** when you genuinely need markup:

```js
const template = document.querySelector('#row-template');
const fragment = template.content.cloneNode(true);
fragment.querySelector('.name').textContent = untrustedName;
list.append(fragment);
```

```html
<template id="row-template">
  <li><span class="name"></span></li>
</template>
```

### 26.2 Escaping for HTML contexts

```js
const escapeHTML = (str) =>
  str.replace(/[&<>"']/g, (c) => ({
    '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;',
  }[c]));
```

For **URL contexts**, escape differently — `javascript:` URLs are an XSS vector:

```js
const safeUrl = (url) => {
  const u = new URL(url, location.origin);
  if (!['http:', 'https:', 'mailto:'].includes(u.protocol)) return '#';
  return u.href;
};
```

**Better:** don't put URLs in `href` at all — use `data-*` attributes and handle the navigation in JS with an allow-list.

### 26.3 `target="_blank"` and `window.opener`

```html
<a href="https://external.example" target="_blank" rel="noopener noreferrer">External</a>
```

```js
// Or, in JS
window.open(url, '_blank', 'noopener,noreferrer');
```

`rel="noopener"` severs `window.opener` so the new page can't navigate your tab ("tabnabbing"). Modern browsers imply it; add it explicitly.

### 26.4 Content Security Policy

```html
<!-- meta version (header is better) -->
<meta http-equiv="Content-Security-Policy"
      content="default-src 'self'; img-src 'self' data:; script-src 'self' 'nonce-r4nd0m'" />
```

**The best XSS defence is a CSP with no `unsafe-inline`.** With `script-src 'self'`, an injected `<script>` won't run — it can only inject markup and CSS.

```
Content-Security-Policy:
  default-src 'self';
  script-src 'self' 'nonce-{random}' 'strict-dynamic';
  style-src 'self' 'nonce-{random}';
  img-src 'self' data: https:;
  font-src 'self';
  connect-src 'self';
  frame-src 'none';
  object-src 'none';
  base-uri 'none';
  form-action 'self';
  frame-ancestors 'none';
  upgrade-insecure-requests
```

| Directive | Controls |
|---|---|
| `default-src` | Fallback for all the below |
| `script-src` | Scripts (and `script-src-elem`) |
| `style-src` | Stylesheets (and `style-src-elem`) |
| `img-src` | Images |
| `font-src` | Fonts |
| `connect-src` | `fetch`, XHR, WebSocket, EventSource |
| `frame-src` | `<iframe>`, `<frame>` |
| `media-src` | `<audio>`, `<video>` |
| `object-src` | `<object>`, `<embed>` |
| `worker-src` | Web Workers |
| `base-uri` | `<base href>` — restrict to prevent base-tag injection |
| `form-action` | Where forms can submit |
| `frame-ancestors` | Who may embed this page (clickjacking) |
| `upgrade-insecure-requests` | Upgrade all HTTP to HTTPS |

> **`base-uri 'none'` matters.** An injected `<base href="https://evil.example/">` rewrites every relative URL on your page — a subtle, devastating attack that doesn't require script execution.

### 26.5 Subresource Integrity (SRI)

```html
<script
  src="https://cdn.example.com/lib.js"
  integrity="sha384-8f3A+Kx1EjTLOUMR8WPkQ2oQORdYH3Nk5wL8ZQ5Z2n6m9pQ1rXc="
  crossorigin="anonymous"
></script>

<link
  rel="stylesheet"
  href="https://cdn.example.com/styles.css"
  integrity="sha384-…"
  crossorigin="anonymous"
/>
```

SRI makes the browser verify the file's hash. If a CDN is compromised and serves modified code, the browser refuses to execute it.

`crossorigin="anonymous"` is **required** for SRI on cross-origin resources (even for `crossorigin` same-origin requests).

Generate a hash:

```bash
openssl dgst -sha384 -binary file.js | openssl base64 -A
```

### 26.6 Sandboxing untrusted content

```html
<!-- A third-party widget -->
<iframe
  src="https://widget.example/embed"
  sandbox="allow-scripts allow-popups"
  referrerpolicy="no-referrer"
  title="Third-party widget"
></iframe>
```

```html
<!-- A user-generated document in a new context -->
<iframe
  :src="srcdoc"
  sandbox=""
  referrerpolicy="no-referrer"
></iframe>
```

### 26.7 The `<base>` tag risk

```html
<!-- ✅ Legitimate use: all relative links resolve from the CDN -->
<base href="https://cdn.example.com/assets/" />

<!-- ⚠️ Injected <base> rewrites every relative URL on the page -->
```

Defend with `base-uri 'none'` in your CSP.

### 26.8 Form security

```html
<!-- CSRF token -->
<input type="hidden" name="_csrf" value="server-generated-random-token" />
```

```js
// Always set cookies that are used for authentication with:
Set-Cookie: session=abc123; HttpOnly; Secure; SameSite=Lax; Path=/
```

| Cookie flag | Purpose |
|---|---|
| `HttpOnly` | JavaScript can't read it → blunts XSS session theft |
| `Secure` | Only sent over HTTPS |
| `SameSite=Lax` | Not sent on cross-site POSTs → CSRF defence |

### 26.9 Privacy-conscious markup

```html
<!-- Don't leak referrer data -->
<meta name="referrer" content="strict-origin-when-cross-origin" />
<a href="https://partner.example" rel="noopener noreferrer">Partner</a>

<!-- Only collect what you need -->
<input type="email" name="email" autocomplete="email" />
<!-- Don't add autocomplete="off" to personal fields: it makes forms harder and doesn't stop autofill in Chrome -->

<!-- Disable the "URL bar reveals full URL" behaviour on sensitive pages -->
<meta name="referrer" content="no-referrer" />
```

```html
<!-- Defer third-party scripts until consent -->
<script type="text/plain" id="analytics" data-src="https://analytics.example/script.js"></script>
```

```js
// Load after consent
if (userHasConsented) {
  const s = document.createElement('script');
  s.src = document.querySelector('#analytics').dataset.src;
  s.async = true;
  document.head.append(s);
}
```

### 26.10 Autofill and sensitive data

```html
<!-- Correct: enables password managers -->
<form autocomplete="on">
  <input type="text" name="username" autocomplete="username" />
  <input type="password" name="password" autocomplete="current-password" />
</form>

<!-- Correct: a new password -->
<input type="password" name="new-password" autocomplete="new-password" />
```

Never store passwords in `value` attributes, never log them, never put them in hidden inputs.

### 26.11 `<meta http-equiv>` — the remaining ones

```html
<meta charset="utf-8" />
<meta http-equiv="Content-Security-Policy" content="…" />
<meta http-equiv="refresh" content="30" />          <!-- auto-refresh -->
<meta http-equiv="refresh" content="5;url=/new" />  <!-- redirect after 5s -->
<meta http-equiv="x-ua-compatible" content="ie=edge" />  <!-- legacy IE -->
```

> **`Content-Security-Policy` and `Content-Type` should be HTTP headers, not meta tags.** `<meta http-equiv="refresh">` is also bad for accessibility (it interrupts the user) and SEO.

---

## 27. HTML Performance

### 27.1 The critical rendering path

```
HTML bytes → Parse → DOM
                  ↘
CSS bytes  → Parse → CSSOM ──→ Render tree → Layout → Paint → Composite
                  ↗
JS  → executes (blocks parsing unless async/defer/module)
```

**CSS is render-blocking; scripts can be parser-blocking.** That's why `<link rel="stylesheet">` belongs in `<head>` and `<script>` belongs at the end of `<body>` (or uses `defer`/`type="module"`).

### 27.2 The biggest HTML-level performance wins

| Technique | Impact |
|---|---|
| Inline critical CSS | Removes a render-blocking round trip |
| `defer` / `type="module"` for all scripts | Removes parser blocking |
| `preconnect` to third-party origins | Saves DNS+TCP+TLS on the critical path |
| `preload` the LCP image and fonts | Makes the LCP resource start earlier |
| `loading="lazy"` on below-the-fold images | Cuts initial bytes dramatically |
| `width`/`height` on every image/iframe/video | Eliminates CLS |
| Minify HTML | 10–20% fewer bytes |
| Avoid unnecessary DOM nodes | Faster parsing and layout |
| Use `content-visibility: auto` on long pages | Skips rendering offscreen content |
| Prefer `<template>` + clone over creating many elements | Faster bulk DOM construction |

### 27.3 Inline critical CSS

```html
<head>
  <style>
    /* The above-the-fold styles, inlined */
    body { margin: 0; font-family: system-ui, sans-serif; }
    .hero { min-height: 100vh; display: grid; place-items: center; }
  </style>
  <!-- The rest, loaded asynchronously -->
  <link rel="stylesheet" href="main.css" media="print" onload="this.media='all'" />
  <noscript><link rel="stylesheet" href="main.css" /></noscript>
</head>
```

The `media="print"` → `onload="this.media='all'"` trick loads the stylesheet without blocking the first render. (Use a `<noscript>` fallback for no-JS users.)

### 27.4 `content-visibility` — skip offscreen rendering

```css
.card-grid > * {
  content-visibility: auto;
  contain-intrinsic-size: auto 300px;
}
```

The browser skips rendering content that isn't on screen, and only lays it out when it approaches the viewport. Huge win on long pages. `contain-intrinsic-size` prevents scrollbar jumping.

### 27.5 Lazy loading everything below the fold

```html
<img src="/card.webp" alt="…" loading="lazy" decoding="async" width="400" height="300" />
<iframe src="https://youtube.com/embed/x" loading="lazy" title="…" width="560" height="315"></iframe>
```

### 27.6 Building DOM efficiently

```js
// ❌ Slow: many reflows
const list = document.querySelector('#list');
for (let i = 0; i < 1000; i++) {
  const li = document.createElement('li');
  li.textContent = `Item ${i}`;
  list.append(li);
}

// ✅ Fast: build a fragment, insert once
const fragment = document.createDocumentFragment();
for (let i = 0; i < 1000; i++) {
  const li = document.createElement('li');
  li.textContent = `Item ${i}`;
  fragment.append(li);
}
list.append(fragment);
```

```js
// ✅ Even faster: parse HTML from a string
list.innerHTML = items.map((item) => `<li>${escapeHTML(item)}</li>`).join('');
```

### 27.7 Preload scanners and attribute order

The browser's preload scanner scans the HTML for `<img src>`, `<link rel>`, and `<script src>` **before** the full parser gets there. It discovers resources as soon as the tag is *parsed*, so earlier tags = earlier fetches.

Put the most important resources early in the document, and load the LCP image in the `<head>` if you know it:

```html
<head>
  <link rel="preload" as="image" href="/hero.webp" fetchpriority="high" />
</head>
```

### 27.8 `fetchpriority` on the LCP element

```html
<img src="/hero.webp" alt="…" fetchpriority="high" width="1200" height="630" />
```

### 27.9 Measure, don't guess

```js
// Core Web Vitals, measured in the field
import { onLCP, onCLS, onINP } from 'web-vitals';

onLCP(console.log);
onCLS(console.log);
onINP(console.log);
```

| Metric | What it measures | Target |
|---|---|---|
| **LCP** | Largest Contentful Paint | ≤ 2.5s |
| **INP** | Interaction to Next Paint | ≤ 200ms |
| **CLS** | Cumulative Layout Shift | ≤ 0.1 |

### 27.10 HTML minification

```bash
npx html-minifier-terser --collapse-whitespace --remove-comments --minify-css --minify-js index.html -o dist/index.html
```

```js
// In a Vite project
import { defineConfig } from 'vite';
import { minify } from 'html-minifier-terser';

export default defineConfig({
  plugins: [
    {
      name: 'minify-html',
      apply: 'build',
      transformIndexHtml: {
        order: 'post',
        handler: (html) => minify(html, {
          collapseWhitespace: true,
          removeComments: true,
          minifyCSS: true,
          minifyJS: true,
        }),
      },
    },
  ],
});
```

## 28. Web Components

Web Components are three native APIs — **Custom Elements**, **Shadow DOM**, and **`<template>`** — that let you build encapsulated, reusable widgets without a framework.

### 28.1 `<template>`

```html
<template id="user-card-template">
  <div class="card">
    <img class="avatar" alt="" width="48" height="48" />
    <div>
      <p class="name"></p>
      <p class="email"></p>
    </div>
  </div>
</template>
```

```js
const template = document.querySelector('#user-card-template');
const node = template.content.cloneNode(true);
node.querySelector('.name').textContent = 'Jane Doe';
document.querySelector('#host').append(node);
```

Key properties:
- The content is **inert**: scripts don't run, images don't load, `getElementById` doesn't find it.
- `template.content` is a `DocumentFragment` — clone it with `cloneNode(true)`.
- It's not rendered until inserted into the DOM.

### 28.2 Custom Elements

```js
class HelloWorld extends HTMLElement {
  static observedAttributes = ['name'];

  constructor() {
    super();
    this.attachShadow({ mode: 'open' });   // once, in the constructor — attaching twice throws
  }

  connectedCallback() {                    // may run several times (the element can be moved)
    this.render();
  }

  // Also called for attributes present in the markup — before connectedCallback
  attributeChangedCallback(name, oldValue, newValue) {
    if (oldValue !== newValue) this.render();
  }

  render() {
    const name = this.getAttribute('name') ?? 'world';
    this.shadowRoot.textContent = `Hello, ${name}!`;   // textContent, so the attribute cannot inject markup
  }
}

customElements.define('hello-world', HelloWorld);
```

```html
<hello-world name="Jane"></hello-world>
```

**The lifecycle callbacks:**

| Callback | When |
|---|---|
| `constructor()` | Element created or upgraded. Must not set attributes or add children here. |
| `connectedCallback()` | Added to the DOM (may be called again after moves). |
| `disconnectedCallback()` | Removed from the DOM. |
| `attributeChangedCallback()` | An observed attribute changed. |
| `adoptedCallback()` | Moved to a different document. |
| `formAssociatedCallback()` | Form-associated custom element becomes form-associated. |

> **`constructor()` rules:** call `super()`, don't add attributes or children, and don't touch `this.children` — the element isn't upgraded yet, so the parser may not have parsed its contents.

### 28.3 The `is` attribute — customised built-ins

```html
<p is="fancy-paragraph">This paragraph is extra fancy.</p>
```

```js
class FancyParagraph extends HTMLParagraphElement {
  connectedCallback() {
    this.style.setProperty('--fancy', '1');
  }
}

customElements.define('fancy-paragraph', FancyParagraph, { extends: 'p' });
```

> **Safari does not support customised built-ins** (`is="…"`) and WebKit has said it will not implement them. Without a polyfill the element above is just a plain `<p>` there. Prefer autonomous custom elements (`<fancy-paragraph>`) unless you control the browser.

Where it is supported, any built-in element can be extended by subclassing its interface (`HTMLButtonElement`, `HTMLInputElement`, …) and passing `{ extends: 'tag' }`. Commonly extended elements: `p`, `ul`, `ol`, `li`, `table`, `tbody`, `thead`, `tfoot`, `tr`, `td`, `th`, `form`, `button`, `input`, `select`, `option`, `textarea`, `a`, `img`, `details`, `dialog`, `fieldset`, `label`, `legend`.

### 28.4 Shadow DOM

```js
const shadow = this.attachShadow({ mode: 'open' });
```

| Mode | `element.shadowRoot` | Use |
|---|---|---|
| `open` | Returns the shadow root | Most components — inspectable, styleable by JS |
| `closed` | `null` | Rare; hides internals permanently |

**The key benefit: encapsulation.** Styles inside the shadow root don't leak out, and page styles don't leak in (except inherited properties and a handful of "cross-boundary" ones).

### 28.5 Shadow DOM and global styles

```css
/* Inside the component's shadow stylesheet: style the host element itself */
:host { display: block; font-family: inherit; }
:host([disabled]) { opacity: 0.5; }
:host(.compact) { padding: 0.25rem; }
/* :host-context(.dark) exists only in Chromium — avoid it; use a custom property instead */
```

```css
/* Page stylesheet: selectors do NOT reach into a shadow root */
my-card p { color: red; }        /* ❌ never matches a <p> inside the shadow tree */

/* …but INHERITED properties and custom properties do flow in through the host */
body { font-family: system-ui; color: #1e293b; }   /* ✅ inherited by shadow content */
my-card { --card-accent: #3b82f6; }                /* ✅ readable with var() inside */
```

To let the outside world style inside, expose **custom properties** (they inherit across the shadow boundary) or named parts with `::part()`.

### 28.6 `::part()` and `exportparts`

```html
<!-- Component -->
<my-card>
  <span part="title">Hello</span>
  <span part="body">Content</span>
</my-card>
```

```css
/* Outside the shadow root */
my-card::part(title) {
  font-weight: 700;
  color: rebeccapurple;
}
```

```js
// Inside the component: expose a part to the outside
this.shadowRoot.querySelector('.title').setAttribute('part', 'title');
// Or use exportparts in the template:
this.shadowRoot.innerHTML = `<div exportparts="title">…</div>`;
```

### 28.7 Styling shadow DOM with CSS custom properties

```html
<my-button variant="primary">Save</my-button>
```

```js
class MyButton extends HTMLElement {
  connectedCallback() {
    this.attachShadow({ mode: 'open' });
    this.shadowRoot.innerHTML = `
      <style>
        button {
          background: var(--btn-bg, #2563eb);
          color: var(--btn-fg, #fff);
          padding: var(--btn-pad, 0.5rem 1rem);
          border-radius: var(--btn-radius, 0.375rem);
        }
      </style>
      <button part="button"><slot></slot></button>
    `;
  }
}
customElements.define('my-button', MyButton);
```

```css
my-button {
  --btn-bg: #16a34a;
  --btn-radius: 999px;
}
```

This is the idiomatic theming mechanism for web components.

### 28.8 Slots

```html
<!-- Component -->
<my-card>
  <h2 slot="header">Title</h2>
  <p>Default content</p>
</my-card>
```

```js
this.shadowRoot.innerHTML = `
  <div class="card">
    <div class="header"><slot name="header"></slot></div>
    <div class="body"><slot></slot></div>
  </div>
`;
```

| Slot feature | Syntax |
|---|---|
| Named slot | `<slot name="header"></slot>` |
| Default slot | `<slot></slot>` |
| Fallback content | `<slot>Fallback text</slot>` |
| Slot assignment | `slot="header"` on the child |
| Assigned nodes (JS) | `slot.assignedNodes()` / `assignedElements()` |

### 28.9 Form-associated custom elements

A custom element can participate in form submission and validation.

```js
class MyField extends HTMLElement {
  static formAssociated = true;   // ← the opt-in

  constructor() {
    super();
    this._value = '';
    this._validity = { valueMissing: false, typeMismatch: false, customError: false };
    this._validationMessage = '';
    this._internals = this.attachInternals();
  }

  get value() { return this._value; }
  set value(v) { this._value = v; this._internals.setFormValue(v); }

  get form() { return this._internals.form; }
  get name() { return this.getAttribute('name'); }
  get type() { return 'custom-field'; }
  get validity() { return this._internals.validity; }
  get validationMessage() { return this._internals.validationMessage; }
  checkValidity() { return this._internals.checkValidity(); }
  reportValidity() { return this._internals.reportValidity(); }

  setCustomValidity(message) {
    this._validationMessage = message;
    this._internals.setValidity(
      message ? { customError: true } : {},
      message,
      this
    );
  }

  formResetCallback() { this.value = this.getAttribute('value') ?? ''; }
  formStateRestoreCallback(state) { this.value = state ?? ''; }
}

customElements.define('my-field', MyField);
```

```html
<form>
  <my-field name="nickname" required></my-field>
  <button type="submit">Save</button>
</form>
```

Now the element participates in `FormData`, native validation, and form reset/restore.

### 28.10 Declarative Shadow DOM

Instead of calling `attachShadow()` in JavaScript, declare it in HTML — the shadow root is available as soon as the element is parsed, which eliminates FOUC and layout shift.

```html
<user-card>
  <template shadowrootmode="open">
    <style>
      .name { font-weight: 700; }
    </style>
    <slot></slot>
  </template>
  <span>Jane Doe</span>
</user-card>
```

Server-side rendering frameworks (Lit, Next.js, Astro, Vite plugins) support this. Browser support is good in Chrome/Safari; Firefox added support in 123.

### 28.11 `<slot>` fallback and slotchange

```js
this.shadowRoot.querySelector('slot').addEventListener('slotchange', (event) => {
  const assigned = event.target.assignedElements();
  console.log('Slot content changed:', assigned.length);
});
```

### 28.12 Custom element best practices

1. **Lazy upgrade** — define custom elements after `DOMContentLoaded` so the parser isn't blocked.
   ```js
   customElements.define('my-el', MyEl);
   ```
2. **Guard against double definition:**
   ```js
   if (!customElements.get('my-el')) customElements.define('my-el', MyEl);
   ```
3. **Clean up in `disconnectedCallback`** — remove global listeners, abort controllers.
4. **Never assume `connectedCallback` runs once** — it can be called again.
5. **Use `AbortController`** to clean up listeners in one shot.
   ```js
   this._controller = new AbortController();
   window.addEventListener('resize', this.onResize, { signal: this._controller.signal });
   // disconnectedCallback() { this._controller.abort(); }
   ```
6. **Prefer the `ElementInternals` API** over polyfilling shadow DOM for form participation.

### 28.13 When to reach for web components

| Great fit | Poor fit |
|---|---|
| Design-system components shared across frameworks | Complex app-level state |
| Widgets embedded in CMS/legacy content | Anything requiring a framework ecosystem |
| Progressive enhancement over existing HTML | Highly interactive, stateful UIs (use React/Vue) |
| Embeddable third-party widgets | SEO-critical, server-rendered content |

> **Note on the ecosystem:** many teams have moved to plain custom elements with a lightweight reactive layer (Lit, or `htm` + `preact`) rather than the full custom-elements polyfill story. Check what's current before committing to a large web-components codebase.

---

## 29. Modern Platform Features

### 29.1 The Popover API

Any element can become a popover with the `popover` attribute:

```html
<button type="button" popovertarget="tips">Show tips</button>

<div id="tips" popover>
  <p>Popovers are rendered in the top layer.</p>
</div>
```

```html
<!-- Manual popover: open/close only via JS -->
<div id="menu" popover="manual">…</div>
```

```js
const popover = document.querySelector('#tips');
popover.showPopover();
popover.hidePopover();
popover.togglePopover();
popover.matches(':popover-open');   // state check
```

**What's free with `popover`:**
- Rendered in the **top layer** (above everything, ignores `z-index`).
- `Esc` closes it.
- Light dismiss (click outside closes it) — for `auto` popovers.
- **Only one auto popover open at a time** — no z-index juggling.
- The rest of the page stays **interactive** — a popover is non-modal. (Only `<dialog>.showModal()` makes everything else inert.)
- Focus moves sensibly: keyboard order continues into the popover from its invoker, and focus returns to the invoker on close.

```js
// Declarative toggling with the invoker
const button = document.querySelector('#toggle');
button.addEventListener('beforetoggle', (event) => {
  console.log(event.newState); // 'open' or 'closed'
});
```

```html
<button type="button" popovertarget="tips" popovertargetaction="show">
  Show
</button>
```

**Style it:**

```css
[popover] {
  border: none;
  padding: 1rem;
  border-radius: 0.5rem;
  box-shadow: 0 10px 30px rgb(0 0 0 / 0.2);
}

[popover]::backdrop {
  background: rgb(0 0 0 / 0.3);
}
```

### 29.2 The `popover` attribute vs `role="dialog"`

| | `popover` | `role="dialog"` |
|---|---|---|
| Top layer | ✅ | ❌ |
| Light dismiss | ✅ (`auto`) | Manual |
| Esc to close | ✅ | Manual |
| Modal (background inert) | ❌ (it's non-modal) | Use `aria-modal="true"` + focus management |
| Focus management | Moves focus into the popover | Manual |

For a **modal** dialog, use `<dialog>.showModal()`. For a **non-modal** popup (a tooltip, a dropdown, a toast), use `popover`.

### 29.3 The `inert` attribute

```html
<div id="sidebar" inert>
  <!-- can't be focused or clicked while inert -->
</div>
```

```js
document.querySelector('#sidebar').inert = true;   // disable
document.querySelector('#sidebar').inert = false;  // enable
```

Perfect for: disabling a background while a modal is open, or disabling a form until a prerequisite is met.

### 29.4 View Transitions API

```js
document.startViewTransition(() => {
  // Mutate the DOM
  container.innerHTML = newContent;
});
```

The browser snapshots the old state, applies your change, and animates between the two. Same-document view transitions are Baseline (Chrome 111+, Safari 18+, Firefox 144+); feature-detect with `if (document.startViewTransition)` and just apply the change otherwise.

Cross-document transitions — between two same-origin pages of a multi-page site — need no JavaScript; both pages opt in with CSS: `@view-transition { navigation: auto; }`.

```css
::view-transition-old(root) {
  animation: fade-out 200ms ease both;
}

::view-transition-new(root) {
  animation: fade-in 200ms ease both;
}

@media (prefers-reduced-motion: reduce) {
  ::view-transition-group(*),
  ::view-transition-old(*),
  ::view-transition-new(*) {
    animation: none !important;
  }
}
```

```js
// Transition types — labels you can target from CSS
document.startViewTransition({
  update: () => { /* mutate */ },
  types: ['slide'],
});
```

```css
/* Types are matched on the root element, not passed to the pseudo-element */
html:active-view-transition-type(slide)::view-transition-old(root) {
  animation: slide-out 300ms both;
}
html:active-view-transition-type(slide)::view-transition-new(root) {
  animation: slide-in 300ms both;
}
```

### 29.5 The `<dialog>` element — full API

```js
const dialog = document.querySelector('#my-dialog');

dialog.showModal();     // modal: blocks the rest of the page
dialog.show();          // non-modal
dialog.close('result'); // close, optionally with a return value
dialog.close();

dialog.returnValue;     // the value passed to close()

dialog.addEventListener('close', () => {
  console.log('closed with', dialog.returnValue);
});

dialog.addEventListener('cancel', (event) => {
  // Fired when Esc is pressed; event.preventDefault() keeps it open
  event.preventDefault();
});
```

**The `closedby` attribute** (newer) controls how the dialog closes:

```html
<dialog closedby="any">        <!-- Esc, light dismiss, or the close button -->
<dialog closedby="closerequest"> <!-- Esc or a form method="dialog" -->
```

```html
<dialog id="confirm">
  <form method="dialog">
    <button value="cancel">Cancel</button>
    <button value="ok">OK</button>
  </form>
</dialog>
```

### 29.6 `hidden="until-found"` and the `beforematch` event

```html
<div hidden="until-found" id="answer">
  <p>Here's the answer you were looking for.</p>
</div>
```

```js
document.querySelector('#answer').addEventListener('beforematch', () => {
  console.log('This element is about to be revealed by find-in-page');
});
```

The browser can reveal hidden-but-indexed content when the user searches for text inside it. Supported in Chromium, Firefox 139+ and Safari 26.2+ — Baseline since December 2025. In older browsers the content simply stays hidden, so pair it with a visible toggle.

### 29.7 `contenteditable` — the rich text editor

```html
<div contenteditable="true" role="textbox" aria-multiline="true" aria-label="Description">
  <p>Start typing…</p>
</div>
```

| Value | Behaviour |
|---|---|
| `true` | Editable, rich text (paste keeps formatting) |
| `false` | Not editable |
| `plaintext-only` | Editable, formatting stripped on paste (newer) |

```js
const editor = document.querySelector('#editor');

editor.addEventListener('input', () => {
  console.log(editor.innerHTML);
});

// Formatting commands
document.execCommand('bold');          // deprecated but still works everywhere
document.execCommand('formatBlock', false, '<h2>');
document.execCommand('insertUnorderedList');
document.execCommand('removeFormat');

// Paste as plain text
editor.addEventListener('paste', (event) => {
  event.preventDefault();
  const text = event.clipboardData.getData('text/plain');
  document.execCommand('insertText', false, text);
});
```

> `execCommand` is deprecated but has **no replacement** yet — it's still the only cross-browser way to do rich-text formatting. Use it behind a well-tested editor library in production.

**Security:** sanitise the HTML on paste and on save. `contenteditable` output can contain arbitrary pasted markup.

### 29.8 The `<template>` element and `<slot>` — cloning

```js
const template = document.querySelector('#tpl');
const clone = template.content.cloneNode(true);
```

### 29.9 Native `<details>` and CSS-only accordions

```html
<details name="faq" open>
  <summary>Question</summary>
  <p>Answer</p>
</details>
```

```css
details {
  border: 1px solid #ddd;
  border-radius: 0.5rem;
  padding: 0.75rem 1rem;
}

summary {
  cursor: pointer;
  font-weight: 600;
}

details[open] summary {
  margin-bottom: 0.5rem;
}
```

### 29.10 Invoker commands: `command` and `commandfor`

Invoker commands connect a button to another element **declaratively** — no JavaScript for the common cases:

```html
<button command="show-modal" commandfor="my-dialog">Open</button>

<dialog id="my-dialog">
  <p>Hello!</p>
  <button command="close" commandfor="my-dialog">Close</button>
</dialog>

<button command="toggle-popover" commandfor="menu">Menu</button>
<div id="menu" popover>…</div>
```

| `command` value | Effect on the target |
|---|---|
| `show-modal` | `dialog.showModal()` |
| `close` | `dialog.close()` |
| `request-close` | `dialog.requestClose()` — fires `cancel`, so it can be prevented |
| `show-popover` / `hide-popover` / `toggle-popover` | The popover methods |
| `--anything` | A custom command: the target receives a `command` event |

```js
// Custom commands start with two dashes
document.querySelector('#player').addEventListener('command', (event) => {
  if (event.command === '--play') event.target.play();
});
```

Baseline since December 2025 (Chrome 135+, Firefox 144+, Safari 26.2+). For older browsers, a small script that calls `showModal()` is the fallback.

### 29.11 Interest invokers: `interestfor` (experimental)

`interestfor` does for **hover and keyboard focus** what `popovertarget` does for clicks — the platform's answer to tooltips and hover cards:

```html
<a href="/users/ada" interestfor="ada-card">Ada Lovelace</a>

<div id="ada-card" popover="hint">
  <p>Mathematician. Wrote the first published algorithm.</p>
</div>
```

When the user shows interest in the link (hovers, focuses it with the keyboard, or long-presses on touch), the browser opens the target popover after a short delay and closes it when interest is lost. Chromium-only (142+) at the time of writing — treat it as progressive enhancement and keep the link useful on its own.

---

## 30. The DOM: Scripting Your Document

### 30.1 Reading the DOM

```js
document.querySelector('main');            // first match (CSS selector)
document.querySelectorAll('li');           // NodeList of all matches
document.getElementById('app');            // by id
document.getElementsByClassName('card');   // live HTMLCollection
document.getElementsByTagName('p');        // live HTMLCollection
document.createElement('div');            // create a detached element
```

`querySelector`/`querySelectorAll` use full CSS selectors — including `:hover`, `::before`, `:scope`.

### 30.2 Traversing

```js
const el = document.querySelector('main');

el.parentElement;          // parent element
el.children;               // HTMLCollection of child elements
el.firstElementChild;
el.lastElementChild;
el.nextElementSibling;
el.previousElementSibling;
el.closest('.card');       // nearest ancestor matching a selector
el.matches('.card');       // does this element match?
```

### 30.3 Creating and inserting nodes

```js
const li = document.createElement('li');
li.className = 'item';
li.textContent = 'Hello';

// Insert
list.append(li);                       // add at the end
list.prepend(li);                      // add at the start
list.before(li);                       // insert before the list
list.after(li);                        // insert after the list
list.insertBefore(li, referenceNode);
list.replaceChildren(...newChildren);   // replace all children
list.replaceWith(newNode);             // replace the element itself

// Move (moving an existing node relocates it)
target.append(existingNode);

// Clone
const copy = existingNode.cloneNode(true);  // deep clone
```

### 30.4 Removing nodes

```js
element.remove();                 // modern
element.parentNode.removeChild(element);  // legacy
```

Removing a node does **not** remove its event listeners — they stay attached and fire again if you re-insert it. Once nothing references the node any more (no variables, no closures, no collections), the node and its listeners are garbage-collected together.

### 30.5 Text vs HTML

```js
element.textContent = 'Plain text';     // safe, replaces all children
element.innerHTML = '<b>Markup</b>';    // parses HTML (XSS risk)
element.insertAdjacentHTML('beforeend', '<li>Hi</li>');
```

### 30.6 Attributes and properties

```html
<input type="checkbox" id="agree" checked />
```

```js
const input = document.querySelector('#agree');

input.getAttribute('type');        // "checkbox"  (attribute)
input.type;                        // "checkbox"  (property)
input.checked;                     // true        (property)
input.hasAttribute('checked');     // true        (attribute — reflects the initial state)
input.dataset.foo = 'bar';
input.setAttribute('aria-expanded', 'true');
input.removeAttribute('disabled');
```

**Attribute vs property:** attributes are the HTML markup; properties are the live DOM state. `getAttribute('checked')` keeps returning `""` (present — the *initial* state) even after the user unchecks the box, and `null` if the attribute was never there; `.checked` returns the real, current state.

### 30.7 Classes, styles and the `dataset`

```js
el.classList.add('active');
el.classList.remove('active');
el.classList.toggle('active', force);
el.classList.contains('active');
el.classList.replace('old', 'new');

el.style.color = 'red';
el.style.setProperty('--custom-prop', 'blue');
el.style.getPropertyValue('--custom-prop');

el.dataset.userId = '42';       // → data-user-id="42"
```

### 30.8 Events

```js
element.addEventListener('click', (event) => { /* … */ });
element.removeEventListener('click', handler);
element.addEventListener('click', handler, { once: true, signal: controller.signal });
```

| Event | When |
|---|---|
| `click` | Activation |
| `input` | The value changed (fires on every keystroke) |
| `change` | The value changed **and** the element lost focus (fires on commit) |
| `submit` | A form is submitted |
| `keydown` / `keyup` | Keyboard |
| `focus` / `blur` | Focus (don't bubble) |
| `focusin` / `focusout` | Focus (do bubble) |
| `scroll` | Scrolling (does not bubble) |
| `pointerdown` / `pointerup` / `pointermove` | Pointer input |
| `touchstart` / `touchmove` / `touchend` | Touch |
| `transitionend` / `animationend` | CSS finished |
| `DOMContentLoaded` | The document is parsed |
| `load` | All resources are loaded |

**`input` vs `change`:** use `input` for live feedback (search filtering, counters) and `change` for commit-time work.

```js
// Event delegation — one listener for a whole list
list.addEventListener('click', (event) => {
  const button = event.target.closest('[data-action]');
  if (!button) return;
  console.log(button.dataset.action);
});
```

### 30.9 Event delegation

Attach one listener to a container and let it handle descendants — far more efficient and resilient to DOM changes.

```js
document.querySelector('#todo-list').addEventListener('click', (event) => {
  const removeBtn = event.target.closest('button[data-remove]');
  if (!removeBtn) return;
  removeBtn.closest('li').remove();
});
```

### 30.10 Passive, capture, and once

```js
// passive: promise not to call preventDefault → better scroll performance
window.addEventListener('scroll', onScroll, { passive: true });
window.addEventListener('touchstart', onTouch, { passive: true });

// capture: fire during the capture phase (before the target)
window.addEventListener('click', onClick, { capture: true });

// once: auto-remove after the first invocation
document.querySelector('#dialog').addEventListener('close', handler, { once: true });
```

### 30.11 When the DOM is ready

```html
<script src="app.js" defer></script>
```

```js
// defer / type="module" scripts already run after parsing
document.querySelector('#app').textContent = 'ready';

// If you must (classic script at the end of body, or dynamically injected)
document.addEventListener('DOMContentLoaded', () => { /* … */ });

// Or wait for images too
window.addEventListener('load', () => { /* … */ });
```

```js
// Dynamically injected scripts are async by default — await them
async function loadScript(src) {
  await new Promise((resolve, reject) => {
    const s = document.createElement('script');
    s.src = src;
    s.onload = resolve;
    s.onerror = reject;
    document.head.append(s);
  });
}
```

### 30.12 The `DOMContentLoaded` / `load` / `beforeunload` trio

```js
document.addEventListener('DOMContentLoaded', init);

window.addEventListener('load', () => {
  // All images, stylesheets and sub-resources are loaded
});

// beforeunload is often blocked and discouraged — prefer the Page Lifecycle API
window.addEventListener('beforeunload', (event) => {
  if (hasUnsavedChanges) {
    event.preventDefault();
    event.returnValue = '';
  }
});
```

### 30.13 MutationObserver

```js
const observer = new MutationObserver((mutations) => {
  for (const mutation of mutations) {
    console.log(mutation.type, mutation.target, mutation.addedNodes);
  }
});

observer.observe(document.querySelector('#list'), {
  childList: true,
  subtree: true,
  attributes: true,
  attributeFilter: ['class'],
  characterData: true,
});

observer.disconnect();
```

### 30.14 IntersectionObserver — lazy loading and reveal animations

```js
const observer = new IntersectionObserver(
  (entries) => {
    for (const entry of entries) {
      if (entry.isIntersecting) {
        entry.target.classList.add('is-visible');
        observer.unobserve(entry.target);   // one-shot
      }
    }
  },
  { threshold: 0.1, rootMargin: '0px 0px -50px 0px' }
);

document.querySelectorAll('.reveal').forEach((el) => observer.observe(el));
```

This replaces scroll listeners for visibility detection — far more efficient.

### 30.15 ResizeObserver — element size changes

```js
const observer = new ResizeObserver((entries) => {
  for (const entry of entries) {
    const { width, height } = entry.contentRect;
    console.log(`${entry.target.id}: ${width}×${height}`);
  }
});

observer.observe(document.querySelector('#chart'));
```

### 30.16 `innerHTML` sanitisation

```js
// ❌ Never do this with untrusted input
element.innerHTML = userInput;

// ✅ Use a sanitiser (DOMPurify)
import DOMPurify from 'dompurify';
element.innerHTML = DOMPurify.sanitize(userInput);
```

### 30.17 The DOM vs the HTML parser

Understanding the parser explains a lot of "weird" HTML behaviour:

```js
// The browser normalises your HTML
document.body.innerHTML = '<p>one<p>two';
document.body.innerHTML;
// → "<p>one</p><p>two</p>"   (the second <p> auto-closes the first)
```

```js
// The parser fixes unclosed tags
document.write('<div><span>hello');   // legacy, avoid
```

```js
// A table is parsed specially: text directly inside <table> is moved out
document.querySelector('table').innerHTML = 'oops';
// The text becomes a sibling of the table, not a child
```

## 31. Progressive Enhancement

Progressive enhancement means the page starts as a working document and gets better as capabilities arrive — rather than starting broken and hoping JavaScript saves it.

### 31.1 The three layers

```
Layer 1 (HTML)          → content and structure, works everywhere
Layer 2 (CSS)           → presentation, degrades to readable plain text
Layer 3 (JavaScript)    → interactivity, degrades to no interactivity
```

### 31.2 A practical example

```html
<!-- Works with zero JavaScript: a real link, a real form -->
<nav>
  <a href="/menu">Menu</a>
</nav>

<form action="/search" method="get">
  <label for="q">Search</label>
  <input type="search" id="q" name="q" />
  <button type="submit">Search</button>
</form>

<!-- The JS version enhances it in place -->
<script type="module">
  // Intercept the form and submit via fetch, updating the results in place
  const form = document.querySelector('form');
  form.addEventListener('submit', async (event) => {
    event.preventDefault();
    const data = new FormData(form);
    const results = await fetch(`/api/search?q=${data.get('q')}`).then((r) => r.json());
    renderResults(results);
  });
</script>
```

Without JS: the link navigates, the form does a normal GET, the page works.
With JS: it's a single-page experience.

### 31.3 The same principle for components

```html
<!-- Base: a working form -->
<form id="upload" action="/upload" method="post" enctype="multipart/form-data">
  <input type="file" name="file" />
  <button type="submit">Upload</button>
</form>

<!-- Enhanced: drag-and-drop + progress -->
<script type="module">
  // …adds DnD, progress bar, and an XHR upload, while the native form remains the fallback
</script>
```

### 31.4 Feature detection, not user-agent sniffing

```js
// ❌ User-agent sniffing — brittle, privacy-problematic, and now largely blocked
if (/Android/.test(navigator.userAgent)) { /* … */ }

// ✅ Feature detection
if ('IntersectionObserver' in window) {
  // use it
}

if (CSS.supports('selector(:has(a))')) {
  // use :has()
}

if (HTMLDialogElement.prototype.showModal) {
  dialog.showModal();
}
```

```js
// CSS features: ask the CSS engine
CSS.supports('display', 'grid');                    // property + value
CSS.supports('(container-type: inline-size)');      // a full @supports condition
CSS.supports('selector(:has(a))');                  // a selector
```

### 31.5 `noscript`

```html
<noscript>
  <style>
    /* Styles that only apply when JavaScript is disabled */
    .js-only { display: none; }
  </style>

  <p class="notification">
    JavaScript is disabled. Some interactive features won't work, but you can still
    browse all content.
  </p>
</noscript>
```

```html
<!-- Conditional class on <html>, set by JS -->
<html lang="en">
<head>
  <script>document.documentElement.classList.add('js');</script>
</head>
<body>
  <div class="js-only">…</div>
</body>
</html>
```

```css
/* Content that only makes sense with JS */
.no-js-only { display: none; }
.js .no-js-only { display: block; }
```

### 31.6 When JavaScript is genuinely required

Some things genuinely need JS — and that's fine. Just make sure the **content** is still in the HTML, and the page degrades to a readable version:

```html
<div id="app" data-fallback-url="/dashboard">
  <noscript>
    <p>This dashboard needs JavaScript. <a href="/dashboard">Open the server-rendered version</a>.</p>
  </noscript>
</div>
```

Server-side rendering (or static HTML generation) is the classic answer: ship the rendered HTML, hydrate it with JS.

---

## 32. Common Mistakes & Anti-Patterns

### 32.1 Structural mistakes

```html
<!-- ❌ Missing doctype → quirks mode -->
<html><head><title>x</title></head><body>…</body></html>

<!-- ❌ Missing lang -->
<html>

<!-- ❌ Non-semantic div soup -->
<div class="header"><div class="nav">…</div></div>

<!-- ❌ Multiple <main> -->
<main>…</main><main>…</main>

<!-- ❌ Heading levels skipped -->
<h1>Page</h1><h3>Section</h3>

<!-- ❌ <div> as a button -->
<div class="btn" onclick="go()">Go</div>

<!-- ❌ <a> as a button -->
<a href="javascript:void(0)" onclick="go()">Go</a>

<!-- ❌ Empty links and buttons -->
<a href="#"></a>
<button></button>

<!-- ❌ Block element inside <p> -->
<p><div>x</div></p>

<!-- ❌ Nested interactive content -->
<button><button>Nested</button></button>
<a href="/x"><button>Nested</button></a>

<!-- ❌ <marquee>, <blink>, <font>, <center>, <frame> -->
<marquee>Still here?</marquee>
```

### 32.2 Form mistakes

```html
<!-- ❌ Placeholder as label -->
<input type="text" placeholder="Email" />

<!-- ❌ No label at all -->
<input type="text" name="email" />

<!-- ❌ Button without type inside a form -->
<form><button>Save</button></form>

<!-- ❌ For/id mismatch -->
<label for="email">Email</label><input type="email" id="mail" />

<!-- ❌ Number input for a ZIP code -->
<input type="number" name="zip" />

<!-- ❌ Hidden field as the only submit control -->
<input type="hidden" name="action" value="save" />

<!-- ❌ Disabled select without a fallback option -->
<select name="plan"><option value="pro">Pro</option></select>

<!-- ❌ autofocus on the main submit button -->
<button type="submit" autofocus>Submit</button>
```

### 32.3 Accessibility mistakes

```html
<!-- ❌ Positive tabindex -->
<div tabindex="1">…</div>

<!-- ❌ aria-hidden on a focusable element -->
<button aria-hidden="true">×</button>

<!-- ❌ aria-label that contradicts the visible text -->
<button aria-label="Submit">Save</button>

<!-- ❌ Generic div instead of a button -->
<div role="button" tabindex="0">Save</div>

<!-- ❌ An image with a useless alt -->
<img src="banner.jpg" alt="banner" />

<!-- ❌ An iframe without a title -->
<iframe src="https://example.com"></iframe>

<!-- ❌ A table used for layout without role="presentation" -->
<table><tr><td>…</td></tr></table>

<!-- ❌ Redundant ARIA on native elements -->
<nav role="navigation">
<button role="button">
```

### 32.4 Performance mistakes

```html
<!-- ❌ Parser-blocking scripts in the head -->
<head>
  <script src="app.js"></script>
</head>

<!-- ❌ Render-blocking CSS from a third party -->
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Inter" />

<!-- ❌ Lazy-loading the LCP image -->
<img src="/hero.jpg" alt="…" loading="lazy" />

<!-- ❌ Missing dimensions → CLS -->
<img src="/photo.jpg" alt="…" />

<!-- ❌ Huge inline base64 images in HTML -->
<img src="data:image/png;base64,iVBORw0KGgo…" alt="…" />

<!-- ❌ Preloading everything -->
<link rel="preload" href="/a.js" as="script" />
<link rel="preload" href="/b.js" as="script" />
<link rel="preload" href="/c.js" as="script" />
```

### 32.5 SEO mistakes

```html
<!-- ❌ Duplicate titles across pages -->
<title>Home</title>

<!-- ❌ No description -->
<meta name="description" content="" />

<!-- ❌ Missing canonical on a page reachable via many URLs -->

<!-- ❌ Multiple H1s that say nothing (not fatal, but poor) -->
```

### 32.6 Security mistakes

```html
<!-- ❌ innerHTML with untrusted data -->
<script>element.innerHTML = userInput;</script>

<!-- ❌ javascript: URLs -->
<a href="javascript:alert('hi')">Click</a>

<!-- ❌ target="_blank" without rel -->
<a href="https://x.com" target="_blank">X</a>

<!-- ❌ A wildcard CSP or unsafe-inline -->
<meta http-equiv="Content-Security-Policy" content="script-src 'unsafe-inline' 'unsafe-eval'" />

<!-- ❌ Secrets in hidden inputs -->
<input type="hidden" name="role" value="admin" />
```

### 32.7 The modern `<div>`-soup alternative

If you find yourself writing `<div class="button">`, `<div class="list-item">`, or `<div class="heading">` — pause. There is almost always a native element.

| Instead of | Use |
|---|---|
| `<div class="button">` | `<button>` |
| `<div class="link">` | `<a href>` |
| `<div class="heading-xl">` | `<h1>`–`<h6>` |
| `<div class="list">` | `<ul>`/`<ol>` |
| `<div class="list-item">` | `<li>` |
| `<div class="paragraph">` | `<p>` |
| `<div class="bold">` | `<strong>` |
| `<div class="italic">` | `<em>` |
| `<div class="image">` | `<img>` |
| `<div class="label">` | `<label>` |
| `<div class="table-row">` | `<tr>` |
| `<div class="sidebar">` | `<aside>` |
| `<div class="card">` | `<article>` or `<section>` |

---

## 33. Tooling, Validation & Workflow

### 33.1 Validators

| Tool | Use |
|---|---|
| [Nu HTML Checker](https://validator.w3.org/nu/) | The reference validator. Paste HTML or give it a URL. |
| [W3C Markup Validator](https://validator.w3.org/) | Same engine, friendlier UI. |
| `npx html-validate` | Lint HTML in CI. |
| `npx htmlhint` | Lint HTML locally. |
| [WAVE](https://wave.webaim.org/) | Accessibility evaluation. |
| [axe DevTools](https://www.deque.com/axe/devtools/) | Browser accessibility + quality rules. |
| [Lighthouse](https://developer.chrome.com/docs/lighthouse/overview/) | Performance, a11y, SEO, best practices. |

### 33.2 `html-validate` configuration

```json
{
  "extends": ["html-validate:recommended"],
  "rules": {
    "no-inline-style": "error",
    "require-sri": ["error", { "target": "script" }],
    "wcag/h30": "error",
    "element-required-attributes": "error"
  },
  "elements": ["html5"]
}
```

```bash
npx html-validate "src/**/*.html"
```

### 33.3 Prettier for HTML

```bash
npx prettier --write "**/*.html"
```

```json
{
  "printWidth": 100,
  "htmlWhitespaceSensitivity": "css",
  "singleQuote": false
}
```

### 33.4 ESLint for HTML

ESLint does not understand HTML on its own. Two plugins fill the gap:

- [`@html-eslint/eslint-plugin`](https://html-eslint.org/) lints the **markup** (duplicate ids, missing `alt`, missing `lang`, …).
- [`eslint-plugin-html`](https://github.com/BenoitZugmeyer/eslint-plugin-html) lints the **JavaScript inside** `<script>` tags with your normal rules.

```js
// eslint.config.js
import html from '@html-eslint/eslint-plugin';

export default [
  {
    ...html.configs['flat/recommended'],
    files: ['**/*.html'],
    rules: {
      ...html.configs['flat/recommended'].rules,
      '@html-eslint/no-duplicate-id': 'error',
      '@html-eslint/require-img-alt': 'error',
    },
  },
];
```

### 33.5 A pre-commit hook

```bash
npx lint-staged
```

```json
{
  "lint-staged": {
    "*.html": ["prettier --write", "html-validate"]
  }
}
```

### 33.6 Browser testing

| Browser | Engine | Notes |
|---|---|---|
| Chrome, Edge, Opera, Brave | Blink | |
| Firefox | Gecko | |
| Safari (macOS/iOS) | WebKit | iOS Safari is the strictest — test there. |

Use **BrowserStack/Sauce Labs** if you support real users on many platforms.

### 33.7 A sensible project structure

```
project/
├── public/
│   ├── index.html
│   ├── about.html
│   ├── favicon.svg
│   └── robots.txt
├── src/
│   ├── components/
│   │   ├── site-header.html
│   │   └── site-footer.html
│   ├── styles/
│   │   └── main.css
│   └── scripts/
│       └── main.js
├── package.json
└── README.md
```

### 33.8 Server configuration for correct MIME types

```nginx
# nginx — inside the http or server block
include       mime.types;        # maps file extensions to Content-Type
charset       utf-8;             # appends "; charset=utf-8" to text responses

gzip on;
# text/html is always compressed; listing it again only produces a warning
gzip_types text/css application/javascript application/json image/svg+xml;
```

Do not set `Content-Type` with `add_header` — nginx would send a second, duplicate header next to the one it derives from `mime.types`.

```js
// Express — correct charset and caching
app.use(express.static('public', {
  setHeaders(res, filePath) {
    if (filePath.endsWith('.html')) {
      res.setHeader('Content-Type', 'text/html; charset=utf-8');
    }
  },
}));
```

### 33.9 `robots.txt` and `sitemap.xml`

```text
# public/robots.txt
User-agent: *
Allow: /
Disallow: /admin/

Sitemap: https://example.com/sitemap.xml
```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://example.com/</loc>
    <lastmod>2026-11-13</lastmod>
    <changefreq>weekly</changefreq>
    <priority>1.0</priority>
  </url>
</urlset>
```

### 33.10 A preflight checklist before shipping

- [ ] `<!doctype html>` is the first thing in the file
- [ ] `<html lang="…">` is set
- [ ] `<meta charset="utf-8">` is within the first 1024 bytes
- [ ] `<meta name="viewport">` is present
- [ ] Every page has a unique, descriptive `<title>`
- [ ] `<meta name="description">` is present
- [ ] One `<h1>` per page, with no skipped levels
- [ ] Every image has an `alt` (empty for decorative)
- [ ] Every image/iframe/video has `width`/`height` (or an aspect ratio)
- [ ] Every form control has an associated `<label>`
- [ ] Every `<button>` in a form has an explicit `type`
- [ ] Every iframe has a `title`
- [ ] The page works with JavaScript disabled
- [ ] The page works at 200% and 400% zoom without horizontal scrolling
- [ ] The page is fully keyboard navigable with a visible focus indicator
- [ ] Colour contrast meets WCAG AA
- [ ] `prefers-reduced-motion` is respected
- [ ] The HTML validates (Nu HTML Checker)
- [ ] Lighthouse: Performance ≥ 90, Accessibility = 100, Best Practices ≥ 90, SEO = 100
- [ ] No console errors
- [ ] Structured data validates (Google Rich Results Test)

---

## 34. Cheat Sheet

### 34.1 Document skeleton

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Page title</title>
  <meta name="description" content="Page description">
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <header>…</header>
  <main>…</main>
  <footer>…</footer>
  <script type="module" src="main.js"></script>
</body>
</html>
```

### 34.2 Semantic structure

```
header, nav, main, section, article, aside, footer
h1–h6, p, ul/ol/li, dl/dt/dd
figure/figcaption, blockquote, cite, q, time, address
details/summary, dialog, template, slot
```

### 34.3 Void elements

```
area base br col embed hr img input link meta param source track wbr
```

### 34.4 Global attributes

```
id class style title lang dir hidden inert tabindex
role aria-* data-* contenteditable translate draggable
```

### 34.5 Form attributes

```
action method enctype name value type required readonly disabled
placeholder pattern min max step minlength maxlength multiple checked
selected autocomplete inputmode list form formaction accept
```

### 34.6 Form elements

```
form fieldset legend label input textarea select optgroup option
button datalist output progress meter
```

### 34.7 Input types

```
text password email url tel number range date time datetime-local
month week color file search checkbox radio hidden image
```

### 34.8 Media elements

```
img picture source video audio track iframe embed object
canvas svg (with path, circle, rect, line, polyline, polygon, use, symbol, defs, g, text, tspan)
```

### 34.9 Head elements

```
title meta link base style script noscript template
```

### 34.10 ARIA quick reference

```html
<!-- Names -->
aria-label="…"                aria-labelledby="id1 id2"

<!-- Relationships -->
aria-describedby="id"         aria-controls="id"       aria-owns="id"

<!-- State -->
aria-expanded="true"          aria-selected="true"     aria-checked="mixed"
aria-pressed="true"           aria-disabled="true"     aria-hidden="true"
aria-invalid="true"           aria-required="true"     aria-busy="true"
aria-current="page"           aria-modal="true"        aria-live="polite"

<!-- Value -->
aria-valuenow="5"  aria-valuemin="0"  aria-valuemax="10"  aria-valuetext="5 of 10"
```

### 34.11 Escape sequences

```
&  →  &amp;      <  →  &lt;       >  →  &gt;
"  →  &quot;     '  →  &apos;     space → &nbsp;
```

### 34.12 Character reference shortcuts

```
&copy; &reg; &trade; &hellip; &mdash; &ndash; &laquo; &raquo;
&deg; &plusmn; &times; &divide; &euro; &pound; &yen;
&larr; &rarr; &uarr; &darr; &harr;
```

### 34.13 Script loading

```html
<script src="a.js"></script>            <!-- blocking -->
<script src="b.js" defer></script>       <!-- ordered, non-blocking -->
<script src="c.js" async></script>      <!-- unordered, non-blocking -->
<script type="module" src="d.js"></script>  <!-- deferred + strict + CORS -->
```

### 34.15 CSS the HTML supports

```html
<style>…</style>
<link rel="stylesheet" href="…">
<style media="print">…</style>
<style scoped>…</style>   <!-- obsolete, don't use -->
```

---

## 35. Further Reading

### Specifications

- [HTML Living Standard (WHATWG)](https://html.spec.whatwg.org/multipage/) — *the* authority
- [HTML Standard — Element index](https://html.spec.whatwg.org/multipage/indices.html#elements-3)
- [MDN HTML reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference) — the best practical reference
- [SVG 2 specification](https://www.w3.org/TR/SVG2/)
- [MathML Core](https://w3c.github.io/mathml-core/)
- [ARIA in HTML (W3C)](https://www.w3.org/TR/html-aria/) — *which ARIA is allowed on which element* — essential reference

### Accessibility

- [WCAG 2.2 Quick Reference](https://www.w3.org/WAI/WCAG22/quickref/)
- [WAI-ARIA 1.2](https://www.w3.org/TR/wai-aria-1.2/)
- [ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/) — patterns for tabs, dialogs, menus, comboboxes
- [WebAIM](https://webaim.org/) — excellent tutorials
- [The A11Y Project Checklist](https://www.a11yproject.com/checklist/)
- [Inclusive Components](https://inclusive-components.design/) — component-by-component a11y

### Performance

- [web.dev Learn Performance](https://web.dev/learn/performance)
- [Core Web Vitals](https://web.dev/articles/vitals)
- [MDN Performance Guide](https://developer.mozilla.org/en-US/docs/Web/Performance)

### Standards and specifications index

- [WHATWG](https://whatwg.org/) — HTML, DOM, URL, fetch, etc.
- [W3C Technical Reports](https://www.w3.org/TR/)

### Tools

- [html-validate](https://html-validate.org/)
- [Prettier](https://prettier.io/)
- [Nu HTML Checker](https://validator.w3.org/nu/)
- [axe DevTools](https://www.deque.com/axe/devtools/)
- [Lighthouse](https://developer.chrome.com/docs/lighthouse/overview/)
- [Can I Use](https://caniuse.com/) — browser support

---

## Appendix A: A complete example page

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Semantic HTML — A Practical Example</title>
  <meta name="description" content="A complete, accessible HTML page demonstrating semantics, forms, media and structured data.">
  <link rel="canonical" href="https://example.com/guides/html">
  <link rel="icon" href="/favicon.svg" type="image/svg+xml">
  <link rel="stylesheet" href="styles.css">

  <meta property="og:type" content="article">
  <meta property="og:title" content="Semantic HTML — A Practical Example">
  <meta property="og:image" content="https://example.com/og/example.png">

  <script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "TechArticle",
    "headline": "Semantic HTML — A Practical Example",
    "datePublished": "2026-11-13",
    "author": { "@type": "Person", "name": "Jane Doe" }
  }
  </script>
</head>

<body>
  <a class="skip-link" href="#main">Skip to content</a>

  <header>
    <nav aria-label="Main">
      <ul>
        <li><a href="/" aria-current="page">Home</a></li>
        <li><a href="/guides">Guides</a></li>
      </ul>
    </nav>
  </header>

  <main id="main" tabindex="-1">
    <article>
      <hgroup>
        <h1>Semantic HTML</h1>
        <p>A practical example.</p>
      </hgroup>

      <p>Published <time datetime="2026-11-13">13 November 2026</time></p>

      <figure>
        <img
          src="/images/tree.webp"
          alt="A labelled HTML element tree with the html element at the root"
          width="800"
          height="450"
          loading="lazy"
          decoding="async"
        >
        <figcaption>The DOM tree.</figcaption>
      </figure>

      <section aria-labelledby="form-heading">
        <h2 id="form-heading">Subscribe</h2>

        <form action="/subscribe" method="post" novalidate>
          <fieldset>
            <legend>Your details</legend>

            <p>
              <label for="email">Email address</label>
              <input
                type="email"
                id="email"
                name="email"
                autocomplete="email"
                required
                aria-describedby="email-hint"
              >
              <span id="email-hint">We only use this for receipts.</span>
            </p>

            <p>
              <label for="plan">Plan</label>
              <select id="plan" name="plan" required>
                <option value="" selected disabled>Choose a plan…</option>
                <option value="free">Free</option>
                <option value="pro">Pro</option>
              </select>
            </p>

            <p>
              <label for="newsletter">
                <input type="checkbox" id="newsletter" name="newsletter" value="yes">
                Send me the monthly newsletter
              </label>
            </p>

            <p>
              <button type="submit">Subscribe</button>
              <button type="button" data-action="preview">Preview</button>
            </p>
          </fieldset>
        </form>
      </section>

      <aside aria-labelledby="related-heading">
        <h2 id="related-heading">Related</h2>
        <ul>
          <li><a href="/guides/css">The CSS Guide</a></li>
          <li><a href="/guides/javascript">The JavaScript Guide</a></li>
        </ul>
      </aside>

      <footer>
        <p><small>&copy; 2026 Example. All rights reserved.</small></p>
      </footer>
    </article>
  </main>

  <footer>
    <p><a href="/privacy">Privacy</a> · <a href="/terms">Terms</a></p>
  </footer>

  <script type="module" src="/scripts/main.js"></script>
</body>
</html>
```

## Appendix B: HTML5 feature detection

```js
const features = {
  dialog: 'HTMLDialogElement' in window,
  popover: HTMLElement.prototype.hasOwnProperty('popover'),
  details: 'HTMLDetailsElement' in window,
  template: 'HTMLTemplateElement' in window,
  picture: 'HTMLPictureElement' in window,
  lazyLoading: 'loading' in HTMLImageElement.prototype,
  srcset: 'srcset' in HTMLImageElement.prototype,
  inputMode: 'inputMode' in HTMLInputElement.prototype,
  intersectionObserver: 'IntersectionObserver' in window,
  resizeObserver: 'ResizeObserver' in window,
  serviceWorker: 'serviceWorker' in navigator,
  webComponents: 'attachShadow' in Element.prototype,
  moduleScript: 'noModule' in HTMLScriptElement.prototype,
  popoverInvokers: 'popoverTargetElement' in HTMLButtonElement.prototype,
  invokerCommands: 'commandForElement' in HTMLButtonElement.prototype,
  viewTransitions: 'startViewTransition' in document,
};

console.table(features);
```

---

*End of the HTML guide. Next: `guides/CSS.md`.*
