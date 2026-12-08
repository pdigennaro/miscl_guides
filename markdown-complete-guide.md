# The Complete Markdown Guide

_Every piece of Markdown syntax you are likely to need, from headings to footnotes, math and diagrams._
_Covers [CommonMark](https://commonmark.org/) (the standard core) and [GitHub Flavored Markdown](https://github.github.com/gfm/) (GFM), the dialect used by GitHub, GitLab, VS Code previews and most tools._

**How to read this guide.** Each feature shows the Markdown source in a code block, followed by the rendered result where it helps. Features marked **(GFM)** are extensions: they work on GitHub and most modern renderers, but not in a strict CommonMark parser. Features marked **(GitHub)** are specific to GitHub and a few tools that copy it.

## Table of contents

1. [What Markdown is](#1-what-markdown-is)
2. [Paragraphs and line breaks](#2-paragraphs-and-line-breaks)
3. [Headings](#3-headings)
4. [Emphasis and inline formatting](#4-emphasis-and-inline-formatting)
5. [Blockquotes](#5-blockquotes)
6. [Lists](#6-lists)
7. [Code](#7-code)
8. [Links](#8-links)
9. [Images](#9-images)
10. [Tables](#10-tables)
11. [Horizontal rules](#11-horizontal-rules)
12. [Escaping characters](#12-escaping-characters)
13. [Raw HTML](#13-raw-html)
14. [Footnotes](#14-footnotes)
15. [Alerts and callouts](#15-alerts-and-callouts)
16. [Math](#16-math)
17. [Diagrams with Mermaid](#17-diagrams-with-mermaid)
18. [Emoji, mentions and references](#18-emoji-mentions-and-references)
19. [Front matter](#19-front-matter)
20. [Style conventions and linting](#20-style-conventions-and-linting)
21. [Common pitfalls](#21-common-pitfalls)
22. [Cheat sheet](#22-cheat-sheet)
23. [Sources and further reading](#23-sources-and-further-reading)

---

## 1. What Markdown is

Markdown is a plain-text format that converts to HTML. It was created by John Gruber in 2004 with one goal: the source should be readable as-is, without looking like markup. A Markdown file usually has the extension `.md` (sometimes `.markdown`).

The original description left many edge cases undefined, so different tools rendered the same text differently. **CommonMark** (2014 onwards) is a precise specification that fixes those ambiguities. **GFM** is a strict superset of CommonMark that adds tables, task lists, strikethrough, autolinks and a few safety rules. If something works in CommonMark, it works almost everywhere.

| Dialect | Where you meet it |
| --- | --- |
| CommonMark | The baseline for most modern parsers (markdown-it, commonmark.js, cmark) |
| GFM | GitHub, GitLab, Gitea, VS Code preview, Obsidian, many static site generators |
| MultiMarkdown, Pandoc Markdown | Academic writing, document conversion (adds citations, definition lists, metadata) |
| MDX | React-based docs sites; Markdown that can embed JSX components |

---

## 2. Paragraphs and line breaks

A **paragraph** is one or more consecutive lines of text. Separate paragraphs with a blank line.

```markdown
This is the first paragraph.
It continues on this line, and the two lines are joined with a space.

This is the second paragraph.
```

A single newline inside a paragraph does **not** create a line break in the output. To force a **hard line break** (`<br>`), use one of:

```markdown
Line one with two trailing spaces··
Line two (the dots stand for spaces)

Line one with a trailing backslash\
Line two

Line one with an HTML tag<br>
Line two
```

The backslash form is the safest: trailing spaces are invisible and many editors strip them automatically.

> **Note.** GitHub renders single newlines as breaks in issues, comments and pull requests, but **not** in `.md` files in a repository. Don't rely on that behaviour in documents.

---

## 3. Headings

### 3.1 ATX headings (recommended)

Start a line with 1 to 6 `#` characters followed by a space.

```markdown
# Heading 1
## Heading 2
### Heading 3
#### Heading 4
##### Heading 5
###### Heading 6
```

Rules:

- The space after `#` is required: `#Heading` is a plain paragraph in CommonMark.
- Closing hashes are optional and ignored: `## Heading ##`.
- Up to three leading spaces are allowed; four make it a code block.

### 3.2 Setext headings

An older style, only for levels 1 and 2: underline the text with `=` or `-`.

```markdown
Heading 1
=========

Heading 2
---------
```

Prefer ATX headings: they are easier to scan and support all six levels. Beware that a line of `---` directly under a paragraph turns that paragraph into a heading instead of drawing a rule (see [section 11](#11-horizontal-rules)).

### 3.3 Heading anchors (GFM)

GitHub and most renderers give each heading an `id` so you can link to it. The id is built from the heading text:

1. Lowercase everything.
2. Remove punctuation except hyphens and underscores.
3. Replace spaces with hyphens.
4. If the id already exists, append `-1`, `-2`, and so on.

| Heading | Anchor |
| --- | --- |
| `## Getting Started` | `#getting-started` |
| `## 3. Headings` | `#3-headings` |
| `## What's new in v2.0?` | `#whats-new-in-v20` |
| `## C++ & Rust` | `#c--rust` |

```markdown
See [Getting Started](#getting-started).
```

---

## 4. Emphasis and inline formatting

| Markdown | Result | Notes |
| --- | --- | --- |
| `*italic*` or `_italic_` | *italic* | |
| `**bold**` or `__bold__` | **bold** | |
| `***bold italic***` | ***bold italic*** | Also `**_bold italic_**` |
| `~~strikethrough~~` | ~~strikethrough~~ | **(GFM)** One tilde also works on GitHub |
| `` `code` `` | `code` | See [section 7](#7-code) |
| `<sub>2</sub>` | H<sub>2</sub>O | HTML, no Markdown syntax |
| `<sup>2</sup>` | x<sup>2</sup> | HTML |
| `<mark>text</mark>` | <mark>text</mark> | HTML; not rendered on every platform |
| `<kbd>Ctrl</kbd>` | <kbd>Ctrl</kbd>+<kbd>C</kbd> | HTML; shows a keyboard key |
| `<ins>text</ins>` | <ins>underlined</ins> | HTML; Markdown has no underline syntax |

### Asterisks vs underscores

Inside a word, only asterisks work:

```markdown
un*frigging*believable    → un<em>frigging</em>believable
un_frigging_believable    → stays literal (good for snake_case_names)
```

So prefer `*` for emphasis, and you never have to worry about variable names with underscores.

### Emphasis needs to "touch" the text

The opening delimiter must not be followed by a space, and the closing one must not be preceded by a space:

```markdown
** not bold **     → literal asterisks
**bold**           → bold
```

---

## 5. Blockquotes

Start each line with `>`.

```markdown
> This is a quote.
> It can span several lines.
>
> And several paragraphs, if you keep the `>` on the blank line.
```

> This is a quote.
> It can span several lines.
>
> And several paragraphs, if you keep the `>` on the blank line.

### Nesting and other content

Blockquotes can contain any Markdown, including other blockquotes:

```markdown
> ## A heading in a quote
>
> - a list item
> - another one
>
> > A nested quote.
```

> ## A heading in a quote
>
> - a list item
> - another one
>
> > A nested quote.

### Lazy continuation

CommonMark lets you omit `>` on continuation lines of a paragraph. This works but makes the source harder to read, so add the `>` everywhere.

```markdown
> This line is quoted
and so is this one, lazily.
```

---

## 6. Lists

### 6.1 Unordered lists

Use `-`, `*` or `+` followed by a space. Pick one and use it consistently; switching markers starts a **new list**.

```markdown
- Apples
- Oranges
- Pears
```

### 6.2 Ordered lists

Use a number followed by `.` or `)`.

```markdown
1. First
2. Second
3. Third
```

Only the **first** number matters: it sets the starting value. The rest are ignored, so you can number everything `1.` and reorder freely.

```markdown
1. First
1. Second
1. Third

7. Starts at seven
8. Eight
```

To stop a sentence from becoming a list, escape the dot: `2026\. A great year.`

### 6.3 Nested lists

Indent the child so it lines up with the **text** of the parent item (not with its marker).

```markdown
- Fruit
  - Apple
  - Pear
- Vegetables
  1. Carrot
  2. Leek
     - Organic only

1. Step one
   - detail (3 spaces, aligned with "Step")
10. Step ten
    - detail (4 spaces, aligned with "Step")
```

- Fruit
  - Apple
  - Pear
- Vegetables
  1. Carrot
  2. Leek
     - Organic only

Two spaces under `- ` and three under `1. ` is the usual rule. Four spaces also works in most renderers, and is what the original Markdown required.

### 6.4 Multiple paragraphs and blocks in a list item

Indent the continuation to the item's text column. Leave a blank line before it.

````markdown
1. Install the tool.

   This paragraph belongs to item 1.

   ```bash
   npm install -g example
   ```

2. Run it.

   > A quote inside item 2.
````

### 6.5 Tight and loose lists

If any items are separated by a blank line, the list is **loose** and each item is wrapped in `<p>`, which adds vertical space. Without blank lines the list is **tight**. Stay consistent within a list.

### 6.6 Task lists (GFM)

```markdown
- [x] Write the draft
- [ ] Review it
- [ ] Publish
  - [x] Subtasks work too
```

- [x] Write the draft
- [ ] Review it
- [ ] Publish
  - [x] Subtasks work too

On GitHub, task lists in issues and pull requests can be ticked directly in the browser.

### 6.7 Definition lists (not standard)

CommonMark and GFM have no definition lists. Pandoc, PHP Markdown Extra and some static site generators support this:

```markdown
Term
: Definition of the term.
```

For portable documents, use HTML instead:

```html
<dl>
  <dt>Term</dt>
  <dd>Definition of the term.</dd>
</dl>
```

---

## 7. Code

### 7.1 Inline code

Wrap text in backticks. Nothing inside is interpreted as Markdown.

```markdown
Run `git status` to see changes. The `**` here is not bold.
```

To include a backtick, use a longer fence and pad with spaces:

```markdown
`` Use `backticks` like this ``    → Use `backticks` like this
`` ` ``                            → a single backtick
```

### 7.2 Fenced code blocks

Put three backticks (or three tildes) on the lines before and after. Add a **language identifier** after the opening fence for syntax highlighting.

````markdown
```python
def greet(name: str) -> str:
    return f"Hello, {name}"
```
````

```python
def greet(name: str) -> str:
    return f"Hello, {name}"
```

Common identifiers: `bash`, `shell`, `console`, `powershell`, `c`, `cpp`, `csharp`, `java`, `kotlin`, `swift`, `go`, `rust`, `python`, `javascript` / `js`, `typescript` / `ts`, `jsx`, `tsx`, `html`, `css`, `scss`, `json`, `yaml`, `toml`, `xml`, `sql`, `dockerfile`, `makefile`, `markdown` / `md`, `diff`, `text` / `plaintext`.

### 7.3 Showing a code fence inside a code block

Use a longer outer fence: four backticks around a block containing three, or tildes around backticks.

`````markdown
````markdown
```js
console.log("inner");
```
````
`````

### 7.4 Diff highlighting

The `diff` language colours added and removed lines:

```diff
  unchanged line
- removed line
+ added line
```

### 7.5 Indented code blocks

Any line indented by four spaces (or a tab), after a blank line, is a code block.

```markdown
Normal paragraph.

    indented code
    more code
```

Prefer fenced blocks: they support a language and are not triggered by accident when you indent a list continuation wrongly.

---

## 8. Links

### 8.1 Inline links

```markdown
[Link text](https://example.com)
[Link with a title](https://example.com "Shown on hover")
[Relative link to another file](./docker-guide.md)
[Link to a heading in another file](./git-complete-guide.md#7-ssh-integration)
[Link to a heading in this file](#8-links)
```

If the URL contains spaces or parentheses, wrap it in angle brackets or encode it:

```markdown
[Spec](<docs/my file (draft).md>)
[Spec](docs/my%20file%20%28draft%29.md)
```

### 8.2 Reference links

Keep long URLs out of the text by defining them once, anywhere in the document (usually at the end).

```markdown
Read the [CommonMark spec][cm] and the [GFM spec][gfm].
You can also use the text itself as the label: [CommonMark][].
Or even shorter: [CommonMark].

[cm]: https://spec.commonmark.org/ "CommonMark Spec"
[gfm]: https://github.github.com/gfm/
[CommonMark]: https://commonmark.org/
```

Labels are case-insensitive. Definitions do not appear in the output.

### 8.3 Autolinks

```markdown
<https://example.com>
<someone@example.com>
```

**(GFM)** Bare URLs starting with `http://`, `https://` or `www.` are linked automatically: https://example.com

To prevent autolinking, wrap the URL in backticks: `https://example.com`.

### 8.4 Email and other schemes

```markdown
[Email us](mailto:someone@example.com)
[Call](tel:+390000000000)
```

---

## 9. Images

An image is a link with a `!` in front. The text in brackets is the **alt text**, read by screen readers and shown if the image fails to load. Always write meaningful alt text.

```markdown
![Octocat smiling and waving](https://myoctocat.com/assets/images/base-octocat.svg)
![Diagram of the build](./images/build.png "Optional title")
```

### 9.1 Reference-style images

```markdown
![Project logo][logo]

[logo]: ./images/logo.png
```

### 9.2 Linked images

Put the image inside a link's text:

```markdown
[![Build status](https://example.com/badge.svg)](https://example.com/ci)
```

This is how README badges are made.

### 9.3 Size and alignment

Markdown has no syntax for size. Use HTML:

```html
<img src="./images/logo.png" alt="Project logo" width="200">

<p align="center">
  <img src="./images/logo.png" alt="Project logo" width="120">
</p>
```

### 9.4 Light and dark variants (GitHub)

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./logo-dark.png">
  <img alt="Project logo" src="./logo-light.png">
</picture>
```

---

## 10. Tables

Tables are a **(GFM)** extension.

```markdown
| Name    | Role      | Years |
| ------- | --------- | ----: |
| Alice   | Developer |     5 |
| Bob     | Designer  |    12 |
```

| Name    | Role      | Years |
| ------- | --------- | ----: |
| Alice   | Developer |     5 |
| Bob     | Designer  |    12 |

Rules:

- The second line (the **delimiter row**) is required. Each cell needs at least three hyphens in strict parsers.
- The outer pipes are optional, but including them is clearer.
- Columns do not need to line up in the source. Aligning them is nice for readers, but tedious to maintain.
- A blank line must come before the table (not just a paragraph line), or some renderers miss it.

### 10.1 Alignment

```markdown
| Left | Center | Right |
| :--- | :----: | ----: |
| a    |   b    |     c |
```

| Left | Center | Right |
| :--- | :----: | ----: |
| a    |   b    |     c |

### 10.2 Formatting inside cells

Inline Markdown works: `**bold**`, `` `code` ``, links, images. Block content does not: no lists, headings or code blocks.

- Escape a pipe inside a cell as `\|`, also inside inline code: `` `a \| b` ``.
- Force a line break inside a cell with `<br>`.
- Leave a cell empty by writing nothing between the pipes.

```markdown
| Command        | Meaning                    |
| -------------- | -------------------------- |
| `a \|\| b`     | Logical OR                 |
| `ls`           | List files<br>in a folder  |
```

For complex tables (merged cells, lists in cells) use an HTML `<table>`.

---

## 11. Horizontal rules

Three or more `-`, `*` or `_` on their own line, optionally with spaces between them.

```markdown
---
***
___
- - -
```

---

Put a **blank line before** `---`. Otherwise the line above becomes a setext heading:

```markdown
Some text
---          ← turns "Some text" into an H2
```

---

## 12. Escaping characters

Put a backslash before a character to show it literally.

```markdown
\*not italic\*
\# not a heading
1\. not a list
\[not a link\](url)
```

Characters that can be escaped:

```text
\  `  *  _  {  }  [  ]  <  >  (  )  #  +  -  .  !  |  ~
```

Other ways to show special characters:

- Inside inline code or a code block nothing needs escaping.
- HTML entities work: `&lt;` (<), `&gt;` (>), `&amp;` (&), `&copy;` (©), `&nbsp;` (non-breaking space), `&#124;` (|).

---

## 13. Raw HTML

Most renderers pass HTML through, so you can use it where Markdown has no syntax. GitHub sanitizes it: `<script>`, `<style>`, `<iframe>`, event attributes (`onclick`) and most `style` attributes are removed.

### 13.1 Collapsible sections

````html
<details>
<summary>Click to expand</summary>

Markdown **works** here, as long as you leave a blank line
after `<summary>` and before `</details>`.

```bash
echo "hidden code"
```

</details>
````

<details>
<summary>Click to expand</summary>

Markdown **works** here, as long as you leave a blank line after `<summary>` and before `</details>`.

</details>

Add `open` to start expanded: `<details open>`.

### 13.2 Markdown inside HTML blocks

An HTML block ends at the first blank line. Markdown is **not** processed inside an HTML block unless there is a blank line between the HTML tag and the Markdown content:

```html
<div align="center">

**This is bold**, because of the blank lines around it.

</div>
```

### 13.3 Comments

HTML comments are hidden in the rendered output:

```markdown
<!-- TODO: add a screenshot here -->
```

A trick for comments that do not even reach the HTML (works in most parsers): an unused reference definition.

```markdown
[//]: # (This line is never rendered.)
```

### 13.4 Useful tags

| Tag | Use |
| --- | --- |
| `<br>` | Line break, including in tables |
| `<kbd>` | Keyboard keys |
| `<sub>`, `<sup>` | Subscript, superscript |
| `<details>`, `<summary>` | Collapsible block |
| `<img width="…">` | Sized images |
| `<a id="custom-anchor"></a>` | A custom link target |
| `<abbr title="…">` | Abbreviation with tooltip |

---

## 14. Footnotes

Footnotes are supported on GitHub, GitLab, Pandoc, Obsidian and markdown-it (with a plugin), but are not part of CommonMark.

```markdown
Markdown was created in 2004.[^1] CommonMark followed later.[^spec]

[^1]: By John Gruber, with Aaron Swartz.
[^spec]: The first version of the spec appeared in 2014.
    Indent following lines to continue the footnote.
```

Footnote labels can be numbers or words; they are renumbered in order of use. The notes themselves are collected at the bottom of the page with back-links.

---

## 15. Alerts and callouts

**(GitHub)** Blockquotes starting with a special marker render as coloured callouts. GitLab, Obsidian and several docs tools support the same syntax.

```markdown
> [!NOTE]
> Useful information that readers should know, even when skimming.

> [!TIP]
> Helpful advice for doing things better or more easily.

> [!IMPORTANT]
> Key information users need to know to achieve their goal.

> [!WARNING]
> Urgent info that needs immediate attention to avoid problems.

> [!CAUTION]
> Advises about risks or negative outcomes of certain actions.
```

> [!NOTE]
> Useful information that readers should know, even when skimming.

> [!WARNING]
> Urgent info that needs immediate attention to avoid problems.

In renderers without alert support they fall back to an ordinary blockquote showing `[!NOTE]`, which is still readable.

---

## 16. Math

**(GitHub, GitLab, Obsidian, Jupyter, many docs tools)** LaTeX math rendered with MathJax or KaTeX.

Inline math with single dollars, or with `$` and backticks when the expression contains characters Markdown would interpret:

```markdown
The area is $A = \pi r^2$.
Inline, safer form: $`\sqrt{x_1 + x_2}`$
```

Block math with double dollars on their own lines, or a `math` code block:

````markdown
$$
\sum_{i=1}^{n} i = \frac{n(n+1)}{2}
$$

```math
e^{i\pi} + 1 = 0
```
````

$$
\sum_{i=1}^{n} i = \frac{n(n+1)}{2}
$$

To write a literal dollar sign near math, escape it: `\$5`.

---

## 17. Diagrams with Mermaid

**(GitHub, GitLab, Obsidian, VS Code with an extension, many docs tools)** A code block with the language `mermaid` is drawn as a diagram.

````markdown
```mermaid
flowchart LR
    A[Write Markdown] --> B{Renders?}
    B -- yes --> C[Commit]
    B -- no --> D[Fix syntax]
    D --> A
```
````

```mermaid
flowchart LR
    A[Write Markdown] --> B{Renders?}
    B -- yes --> C[Commit]
    B -- no --> D[Fix syntax]
    D --> A
```

Other diagram types include `sequenceDiagram`, `classDiagram`, `stateDiagram-v2`, `erDiagram`, `gantt`, `pie`, `gitGraph` and `mindmap`.

```mermaid
sequenceDiagram
    participant App
    participant API
    App->>API: GET /users
    API-->>App: 200 OK
```

GitHub also renders `geojson`, `topojson` (maps) and `stl` (3D models) code blocks.

---

## 18. Emoji, mentions and references

These are **(GitHub)** features of issues, pull requests, comments and, partly, repository files.

| Syntax | Result |
| --- | --- |
| `:rocket:` `:tada:` `:+1:` | Emoji shortcodes (also just type the Unicode emoji 🚀) |
| `@username` | Mentions a user and notifies them |
| `@org/team` | Mentions a team |
| `#123` | Links to issue or PR 123 in the same repo |
| `owner/repo#123` | Links to an issue in another repo |
| `a1b2c3d` (commit SHA) | Links to that commit |
| `https://github.com/.../blob/...#L10-L20` | Permalink to lines 10 to 20, rendered as a code snippet in comments |

---

## 19. Front matter

Static site generators (Jekyll, Hugo, Astro, Docusaurus), Obsidian and others read metadata from a **YAML block at the very top** of the file. It is not part of Markdown: GitHub displays it as a small table, other renderers may show it as text.

```markdown
---
title: The Complete Markdown Guide
date: 2026-12-08
tags: [markdown, reference]
draft: false
---

# The Complete Markdown Guide
```

Hugo also accepts TOML front matter between `+++` lines.

---

## 20. Style conventions and linting

Markdown is forgiving, so consistency has to come from habits or a linter. Widely used conventions (and the default rules of [markdownlint](https://github.com/DavidAnson/markdownlint)):

- One `#` H1 per document, at the top. Don't skip levels (H2 → H4).
- ATX headings (`#`), with a blank line before and after.
- `-` for unordered lists, consistent across the file.
- `*` for italics, `**` for bold.
- Fenced code blocks, always with a language (`text` if none applies).
- Blank lines around lists, code blocks, tables and block quotes.
- No trailing spaces; use `\` for hard breaks.
- One sentence per line, or wrapped at a fixed width, or no wrapping at all: pick one. One sentence per line gives the cleanest git diffs.
- Relative links for files in the same repository, so they work on forks and branches.
- The file ends with a single newline.

Tools:

| Tool | Purpose |
| --- | --- |
| `markdownlint-cli2` | Lint against configurable rules (`.markdownlint.jsonc`) |
| Prettier | Auto-format Markdown, including tables |
| `lychee`, `markdown-link-check` | Find broken links |
| VS Code: *Markdown All in One*, *markdownlint* | Preview, TOC generation, shortcuts, inline lint |

---

## 21. Common pitfalls

| Symptom | Cause | Fix |
| --- | --- | --- |
| A list, heading or table renders as plain text | No blank line before it | Add a blank line above |
| `#Title` is not a heading | Missing space after `#` | `# Title` |
| A paragraph became a big heading | `---` directly under text | Blank line before `---`, or use `***` |
| Nested list items appear flat | Child indented less than the parent's text column | Indent 2 spaces under `-`, 3 under `1.` |
| Code inside a list breaks the list | Code block not indented to the item's text | Indent the fence to match the item text |
| Lines run together | Single newline is not a break | Blank line (new paragraph) or `\` at line end |
| `snake_case_name` shows italics | Some older renderers | Wrap it in backticks |
| A list starts at the wrong number | Only the first number counts | Fix the first number |
| `2026. was a year` became a list | Number + dot at line start | `2026\.` |
| Markdown inside `<div>` not rendered | HTML block swallowed it | Blank lines between the tags and the content |
| Table not rendered on a strict parser | Tables are GFM, not CommonMark | Use a GFM-capable renderer or HTML |
| Anchor link does not work | Wrong slug | Lowercase, drop punctuation, spaces → `-` |
| Image not shown on GitHub | Absolute local path (`C:\...`) | Relative path from the `.md` file |

---

## 22. Cheat sheet

````markdown
# H1            ## H2           ### H3

*italic*        **bold**        ***both***       ~~strike~~
`inline code`   <kbd>Ctrl</kbd>  H<sub>2</sub>O   x<sup>2</sup>

> blockquote
> > nested

- item               1. first            - [ ] todo
  - nested           2. second           - [x] done

[text](https://url "title")      [text][ref]      <https://auto.link>
![alt text](image.png)           [![alt](badge.svg)](https://link)
[ref]: https://url

```lang
code block
```

| Left | Center | Right |
| :--- | :----: | ----: |
| a    |   b    |     c |

---                         horizontal rule
\*                          escaped character
line one\                   hard line break
text[^1]                    footnote reference
[^1]: Footnote text.

> [!NOTE]                   GitHub alert (NOTE, TIP, IMPORTANT, WARNING, CAUTION)
> Text

$inline math$    $$ block math $$    ```mermaid    <details><summary>
<!-- comment -->
````

---

## 23. Sources and further reading

- [CommonMark Spec](https://spec.commonmark.org/): the precise rules, with hundreds of examples.
- [CommonMark interactive tutorial](https://commonmark.org/help/tutorial/): ten-minute introduction.
- [GitHub Flavored Markdown Spec](https://github.github.com/gfm/): tables, task lists, strikethrough, autolinks.
- [GitHub Docs: Basic writing and formatting syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax): alerts, footnotes, mentions.
- [GitHub Docs: Creating diagrams](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams) and [Writing mathematical expressions](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/writing-mathematical-expressions).
- [Mermaid documentation](https://mermaid.js.org/): all diagram types.
- [Markdown Guide](https://www.markdownguide.org/): friendly reference with per-tool compatibility tables.
- [markdownlint rules](https://github.com/DavidAnson/markdownlint/blob/main/doc/Rules.md): what each lint rule checks and why.
- [John Gruber's original Markdown description](https://daringfireball.net/projects/markdown/syntax): of historical interest.
