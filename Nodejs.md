# The Complete Node.js Guide

> The runtime, the event loop, the module system, the built-ins — and how to
> ship something that does not fall over at 3am.

---

## Table of Contents

**Part I — Foundations**

1. [What Node.js Is](#1-what-nodejs-is)
2. [Installing and Running](#2-installing-and-running)
3. [The Event Loop](#3-the-event-loop)
4. [The Module System](#4-the-module-system)
5. [`package.json` and npm](#5-packagejson-and-npm)
6. [The `node:` Prefix](#6-the-node-prefix)
7. [The REPL and `--eval`](#7-the-repl-and---eval)
8. [Environment Variables](#8-environment-variables)

**Part II — The Core Runtime**

9. [Buffers](#9-buffers)
10. [Typed Arrays and ArrayBuffers](#10-typed-arrays-and-arraybuffers)
11. [The `fs` Module](#11-the-fs-module)
12. [Paths and URLs](#12-paths-and-urls)
13. [Streams](#13-streams)
14. [Events and the EventEmitter](#14-events-and-the-eventemitter)
15. [Timers](#15-timers)
16. [Process and Signals](#16-process-and-signals)
17. [Child Processes](#17-child-processes)
18. [Worker Threads](#18-worker-threads)
19. [Cluster](#19-cluster)

**Part III — Networking**

20. [HTTP Servers](#20-http-servers)
21. [The `fetch` API](#21-the-fetch-api)
22. [WebSockets](#22-websockets)
23. [TCP, TLS and DNS](#23-tcp-tls-and-dns)
24. [Email](#24-email)

**Part IV — Async and Control Flow**

25. [Promises in Node](#25-promises-in-node)
26. [Async Iteration](#26-async-iteration)
27. [Cancellation with `AbortController`](#27-cancellation-with-abortcontroller)
28. [Error Handling Patterns](#28-error-handling-patterns)
29. [`AsyncLocalStorage`](#29-asynclocalstorage)

**Part V — Tooling and Production**

30. [The Built-in Test Runner](#30-the-built-in-test-runner)
31. [TypeScript in Node](#31-typescript-in-node)
32. [Debugging](#32-debugging)
33. [Profiling and Performance](#33-profiling-and-performance)
34. [The Permission Model](#34-the-permission-model)
35. [`node:sqlite`](#35-nodesqlite)
36. [Security](#36-security)
37. [Common Errors](#37-common-errors)
38. [Anti-Patterns](#38-anti-patterns)
39. [The Cheat Sheet](#39-the-cheat-sheet)
40. [Further Reading](#40-further-reading)

**Appendices**

- [Appendix A: Project Structure](#appendix-a-project-structure)
- [Appendix B: A Typed HTTP Server](#appendix-b-a-typed-http-server)
- [Appendix C: A CLI Toolkit](#appendix-c-a-cli-toolkit)

---

## 1. What Node.js Is

Node.js is a **JavaScript runtime** built on V8, with libuv for I/O and an
event loop for concurrency. It runs your JavaScript outside the browser, on a
server, a CI runner, a CLI, or a device.

### 1.1 What it gives you

- **A runtime.** V8 — the same engine that runs Chrome — with fast JIT
  compilation.
- **An event loop.** Thousands of concurrent connections without a thread per
  connection.
- **libuv.** A cross-platform async I/O layer for files, sockets, DNS, timers,
  and processes.
- **Built-ins.** `http`, `fs`, `crypto`, `zlib`, `worker_threads`, `test`,
  `sqlite` — all in the box, all maintained with the runtime.
- **A package manager and registry.** npm ships with Node.

### 1.2 What it does not give you

- **A framework.** Express, Fastify, Hono and friends are third-party.
- **A database.** `node:sqlite` is a built-in SQLite binding, but Postgres,
  MySQL and MongoDB all need a driver.
- **A bundler.** Node runs what you give it; use esbuild, tsc or a bundler if
  you need one.
- **A deployment story.** That is your platform's job.

### 1.3 The one-sentence version

> Node runs your JavaScript on the server, using one thread for your code and
> a pool of threads underneath for everything that blocks.

### 1.4 A complete server

```js
import { createServer } from 'node:http';

const server = createServer((req, res) => {
  res.writeHead(200, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify({ ok: true, url: req.url }));
});

server.listen(3000, () => {
  console.log('Listening on http://localhost:3000');
});
```

That is a working HTTP server with no dependencies.

### 1.5 Node is single-threaded — with an important caveat

Your JavaScript runs on **one thread** (the main thread). That means:

```js
// ❌ blocks EVERYTHING for 5 seconds
while (Date.now() < end) { /* busy wait */ }

// ❌ also blocks everything
const blocking = fs.readFileSync('big-file.json');
```

Work that blocks the main thread blocks *all* requests. Two solutions:

1. **Do not block.** Use the async API (`fs.promises.readFile`).
2. **Move it off-thread.** Use `worker_threads` for CPU-bound work, or child
   processes for isolation.

### 1.6 When Node is the right choice

| Good fit | Poor fit |
|---|---|
| APIs, web servers, gateways | CPU-heavy number crunching (use workers) |
| Real-time (websockets, SSE) | Blocking, thread-per-request models |
| CLIs and build tooling | Apps needing a GUI |
| Microservices | Heavy data-science / ML workloads (Python has the ecosystem) |
| Serverless functions | Hard real-time or memory-constrained embedded systems |

---

## 2. Installing and Running

### 2.1 Install

Use `nvm` (or `fnm`, or `volta`) to manage versions:

```bash
nvm install --lts
nvm use --lts
nvm ls
```

### 2.2 Release lines

| Line | Codename | Status (November 2026) | Support ends |
|---|---|---|---|
| 27 | — | Alpha (pre-release; 27.0.0 is due April 2027) | — |
| 26 | — | **Active LTS** (since October 2026) | April 2029 |
| 24 | Krypton | Maintenance LTS | April 2028 |
| 22 | Jod | Maintenance LTS | April 2027 |
| 20 | Iron | End of life | April 2026 |

> **Target the latest LTS.** Node 26 is the Active LTS line; Node 24 and 22
> still receive security and critical fixes. Node 20 reached end of life in
> April 2026. From Node 27 onwards there is **one major release a year**
> (April), and every major becomes LTS that October — the old odd/even split
> is gone. Check the [release schedule](https://nodejs.org/en/about/previous-releases)
> before pinning a version.

### 2.3 Run a file

```bash
node server.js          # run a file
node --watch server.js  # restart on change (stable)
node --env-file=.env server.js
node --inspect server.js   # attach the debugger
node --run start        # npm run start, without the npm noise
```

### 2.4 Common flags

```bash
node --help
node --version
node -e "console.log(2 ** 10)"
node -p "process.versions.v8"
node --input-type=module -e "import('node:fs').then(fs => console.log(fs.constants))"
```

### 2.5 A `package.json` scripts block

```jsonc
{
  "name": "my-service",
  "version": "1.0.0",
  "type": "module",
  "engines": {
    "node": ">=24"
  },
  "scripts": {
    "start": "node src/server.js",
    "dev": "node --watch src/server.js",
    "test": "node --test",
    "lint": "eslint ."
  }
}
```

### 2.6 Process signals you should know

| Signal | Meaning |
|---|---|
| `SIGINT` | Ctrl+C — terminate gracefully |
| `SIGTERM` | `kill` — terminate gracefully |
| `SIGKILL` | `kill -9` — cannot be caught |
| `SIGUSR1` | Start the inspector (Node's default) |
| `SIGHUP` | Terminal closed |

Handle `SIGTERM` and `SIGINT` so your server finishes in-flight requests
before exiting.

---

## 3. The Event Loop

### 3.1 The phases

Node's event loop has several phases. This is the simplified version:

```
   ┌──────────────────────────────────────────────────────────┐
   │                                                          │
   ▼                                                          │
timers  ──►  pending callbacks  ──►  poll  ──►  check  ──►  close callbacks
   │                                                              │
   └──────────────────────────────────────────────────────────────┘
```

| Phase | What runs |
|---|---|
| **timers** | `setTimeout` / `setInterval` callbacks whose time has come |
| **pending callbacks** | Deferred I/O callbacks, e.g. some TCP errors |
| **poll** | Retrieve new I/O events; execute I/O callbacks |
| **check** | `setImmediate` callbacks |
| **close callbacks** | e.g. `socket.on('close')` |

Between each phase, Node drains the **microtask queue** — that is, all pending
promise callbacks.

### 3.2 `setTimeout(0)` vs `setImmediate`

```js
setTimeout(() => console.log('timeout'), 0);
setImmediate(() => console.log('immediate'));
```

From the **main module**, the order is non-deterministic. From **inside an
I/O callback**, `setImmediate` always runs first.

```js
fs.readFile('file.txt', () => {
  setTimeout(() => console.log('timeout'), 0);   // runs second
  setImmediate(() => console.log('immediate'));  // runs first
});
```

Rule of thumb: use `setImmediate` for "do this as soon as possible after the
current I/O", and `setTimeout(fn, 0)` only when you actually want a timer.

### 3.3 Microtasks vs macrotasks

**Microtasks** (promise callbacks) run to completion *before* the event loop
moves on.

```js
console.log('1');            // sync
setTimeout(() => console.log('2'), 0);   // macrotask
Promise.resolve().then(() => console.log('3'));   // microtask
console.log('4');            // sync
```

Output:

```
1
4
3
2
```

### 3.4 Microtask starvation

A microtask that queues more microtasks **never yields** to the event loop.
The process hangs — no I/O runs, no timers fire.

```js
// ❌ infinite loop — the process freezes
function repeat() {
  Promise.resolve().then(repeat);
}
repeat();
```

```js
// ❌ adding a timer does not help — the microtask queue never empties
function repeat() {
  Promise.resolve().then(repeat);
}
setInterval(() => console.log('still alive'), 1000);
```

The `setInterval` still never fires, because microtasks are drained
exhaustively before the timers phase. To yield, use `setImmediate`:

```js
function repeat() {
  setImmediate(() => repeat());
}
```

### 3.5 The event loop in async/await

`await` is a microtask boundary.

```js
async function main() {
  console.log('a');
  await null;
  console.log('b');
}

console.log('1');
main();
console.log('2');
```

Output: `1`, `a`, `2`, `b`.

### 3.6 Blocking the loop

```js
// ❌ 100ms of blocking delays every other request
const blocking = fs.readFileSync('large.json', 'utf8');

// ✅ the event loop keeps serving other requests
const data = await fs.promises.readFile('large.json', 'utf8');
```

### 3.7 `process.nextTick` vs `setImmediate`

```js
setImmediate(() => console.log('immediate'));
process.nextTick(() => console.log('nextTick'));
```

`process.nextTick` runs **before** promise microtasks and before anything
else. It is the highest-priority queue — and the easiest way to starve the
loop. Prefer `queueMicrotask` or `await` over `nextTick` in new code.

### 3.8 The `--trace-event-categories` flag

To see what the loop is doing, record trace events and open the resulting
`node_trace.*.log` file in `chrome://tracing` or [Perfetto](https://ui.perfetto.dev):

```bash
node --trace-event-categories v8,node.async_hooks app.js
```

Categories are a single **comma-separated** list (see §33.5).

---

## 4. The Module System

### 4.1 ESM vs CommonJS

| | ESM (`import`) | CommonJS (`require`) |
|---|---|---|
| Syntax | `import` / `export` | `require` / `module.exports` |
| Standardised | ✅ ECMAScript | Node-specific |
| Async | ✅ top-level `await` | ❌ |
| Strict mode | Always | Opt-in |
| Live bindings | ✅ | ❌ (snapshot) |
| Loading the other format | `import` can load CommonJS | `require()` can load ESM in Node 22.12+ (unless the module uses top-level `await`) |

**Use ESM.** It is the standard, it is supported everywhere, and Node's own
documentation now assumes it.

### 4.2 Enabling ESM

```jsonc
// package.json
{
  "type": "module"
}
```

Or name the file `.mjs`. The reverse — `"type": "commonjs"` or the `.cjs`
extension — forces CommonJS.

### 4.3 Importing

```js
// default export
import fs from 'node:fs';

// named exports
import { readFile, writeFile } from 'node:fs/promises';

// namespace import
import * as path from 'node:path';

// mixed — a type and a value in one import (TypeScript only)
import { createServer } from 'node:http';

// re-export
export { readFile } from 'node:fs/promises';
```

### 4.4 Dynamic import

```js
const { default: heavy } = await import('./heavy-module.js');
```

Dynamic `import()` works in both CommonJS and ESM, and is how you load a
module conditionally or lazily.

### 4.5 CommonJS interop

```js
import { createRequire } from 'node:module';
const require = createRequire(import.meta.url);

const legacy = require('legacy-cjs-package');
```

Or, in CommonJS:

```js
const fs = require('node:fs');
```

### 4.6 `import.meta`

```js
console.log(import.meta.url);        // file:// URL of this module
console.log(import.meta.dirname);    // the directory (Node 20.11+)
console.log(import.meta.filename);   // the full path
console.log(import.meta.resolve('./other.js'));
```

### 4.7 The file extension is required

```js
// ❌ ERR_MODULE_NOT_FOUND
import { helper } from './helper';
```

```js
// ✅
import { helper } from './helper.js';
```

Node's ESM resolver has no extension guessing and no directory `index.js`
fallback. The extension you write must be the extension on disk.

### 4.8 JSON modules

```js
import config from './config.json' with { type: 'json' };
```

The `with { type: 'json' }` import attribute is required.

### 4.9 Top-level await

```js
const config = await readFile('./config.json', 'utf8');
const db = await connect();
```

Top-level await works in ESM. It blocks the module's evaluation — but not the
event loop, because awaiting yields.

### 4.10 Circular dependencies

ESM handles cycles through **live bindings**, but the behaviour depends on
evaluation order and is easy to get wrong. Prefer restructuring to avoid
cycles. In CommonJS, a cycle usually yields `undefined` for a partially
initialised export.

### 4.11 Package entry points

```jsonc
// package.json
{
  "name": "my-lib",
  "type": "module",
  "main": "./src/index.js",
  "exports": {
    ".": "./src/index.js",
    "./utils": "./src/utils.js"
  },
  "files": ["src"]
}
```

`exports` replaces `main` and gives you control over what consumers can
import. Subpath patterns are supported too:

```jsonc
{
  "exports": {
    ".": "./src/index.js",
    "./features/*": "./src/features/*.js"
  }
}
```

### 4.12 Conditional exports

```jsonc
{
  "exports": {
    ".": {
      "import": "./src/index.mjs",
      "require": "./src/index.cjs",
      "default": "./src/index.js"
    }
  }
}
```

---

## 5. `package.json` and npm

### 5.1 The essential fields

```jsonc
{
  "name": "my-service",
  "version": "1.0.0",
  "description": "Does a thing",
  "type": "module",
  "main": "./src/index.js",
  "exports": "./src/index.js",
  "bin": {
    "my-cli": "./bin/cli.js"
  },
  "scripts": {
    "start": "node src/server.js",
    "dev": "node --watch src/server.js",
    "test": "node --test",
    "lint": "eslint ."
  },
  "engines": {
    "node": ">=24"
  },
  "dependencies": {},
  "devDependencies": {}
}
```

### 5.2 Dependencies vs devDependencies

- **dependencies** — needed at runtime. Installed with `npm install --omit=dev`.
- **devDependencies** — only needed to develop (test runners, linters, type
  definitions). Installed with `npm install`.

### 5.3 Common commands

```bash
npm install                  # install everything
npm install --omit=dev       # production install
npm ci                       # exact install from package-lock.json (CI!)
npm outdated
npm audit                    # known vulnerabilities
npm audit fix
npm ls --depth=0
npm link                     # symlink a local package
npm pack                     # create a tarball
npm version patch            # bump and tag
npm publish
```

> **Use `npm ci` in CI.** It installs exactly what the lockfile says, and
> fails if the lockfile is out of date with `package.json`.

### 5.4 Semver ranges

```jsonc
{
  "dependencies": {
    "express": "^5.1.0",       // >=5.1.0 <6.0.0
    "zod": "~3.25.0",          // >=3.25.0 <3.26.0
    "chalk": "5.1.0",          // exactly 5.1.0
    "left-pad": "*",           // any version
    "webpack": ">=5.0.0 <6.0.0"
  }
}
```

### 5.5 `npm scripts` and lifecycle hooks

```jsonc
{
  "scripts": {
    "prebuild": "rimraf dist",
    "build": "tsc -p tsconfig.build.json",
    "postbuild": "node scripts/verify-build.js",
    "prestart": "node scripts/check-env.js",
    "start": "node dist/server.js"
  }
}
```

`preX` runs before `X`, `postX` runs after — for **any** script name, not
just the built-in lifecycle ones. `npm run build` above runs `prebuild`,
`build`, then `postbuild`. (pnpm and Yarn 2+ deliberately do **not** run
`pre`/`post` for user-defined scripts, so do not rely on them if the project
may switch package manager — chain explicitly with `&&` instead.)

### 5.6 Workspaces

```jsonc
// root package.json
{
  "workspaces": ["packages/*", "apps/*"]
}
```

```bash
npm install          # installs and links every workspace
npm run build -w @my/ui
npm test --workspaces
```

### 5.7 `npm exec` and `npx`

```bash
npx create-next-app my-app     # download and run a package
npm exec -- eslint .           # run a locally installed binary
```

### 5.8 Alternatives worth knowing

| Tool | Why |
|---|---|
| **pnpm** | Fast, content-addressed store, strict by default |
| **yarn** | Berry (v2+) with plug'n'play |
| **bun** | All-in-one runtime, bundler, package manager |
| **corepack** | Pins the package manager version via the `packageManager` field. Bundled with Node up to v24; from Node 25 install it yourself (`npm i -g corepack`) |

```bash
corepack enable
corepack use pnpm@latest
```

---

## 6. The `node:` Prefix

### 6.1 Always use it

```js
import fs from 'node:fs';          // ✅
import legacyFs from 'fs';         // ⚠️ works, but is ambiguous to readers and tools
```

The `node:` prefix makes it obvious that the import is a built-in, and it can
never be confused with an npm package of the same name by a bundler, an
import map, or a `paths` mapping. Newer built-ins — `node:test`,
`node:sqlite`, `node:sea` — are **only** available with the prefix.

### 6.2 The built-in modules worth knowing

| Module | What it does |
|---|---|
| `node:fs` | File system |
| `node:fs/promises` | The promise-based fs API |
| `node:path` | Path manipulation |
| `node:url` | URL parsing |
| `node:http` / `node:https` | HTTP servers and clients |
| `node:net` | Raw TCP / IPC |
| `node:tls` | TLS sockets |
| `node:dgram` | UDP |
| `node:dns` | DNS resolution |
| `node:crypto` | Hashing, signing, random bytes, ciphers |
| `node:child_process` | Spawn other processes |
| `node:worker_threads` | CPU-bound work in threads |
| `node:cluster` | Multiple processes sharing a port |
| `node:zlib` | gzip, deflate, brotli |
| `node:stream` | Stream implementations |
| `node:events` | EventEmitter |
| `node:buffer` | Buffer |
| `node:timers` / `node:timers/promises` | Timers, promise-based |
| `node:util` | `promisify`, `inspect`, `format`, `types` |
| `node:assert` | Assertions |
| `node:test` | The test runner |
| `node:async_hooks` | `AsyncLocalStorage` |
| `node:perf_hooks` | Performance measurement |
| `node:sqlite` | Built-in SQLite |
| `node:sea` | Single executable applications |
| `node:readline` | Line-based input |
| `node:url` | `URL`, `URLSearchParams`, `fileURLToPath` (prefer these to the legacy `node:querystring`) |

### 6.3 `node:util` — the bits you will actually use

```js
import { promisify } from 'node:util';
import { execFile } from 'node:child_process';
import { inspect } from 'node:util';
import { types } from 'node:util';

const execFileAsync = promisify(execFile);   // callback API → promise API

console.log(inspect(someObject, { depth: 2, colors: true }));

if (types.isDate(value)) { /* ... */ }
```

### 6.4 `node:timers/promises`

```js
import { setTimeout, setImmediate } from 'node:timers/promises';

await setTimeout(1000);
await setTimeout(1000, 'done', { signal });   // resolves with 'done'; rejects with AbortError if the signal aborts
// { ref: false } makes the timer not keep the process alive on its own
await setImmediate();
```

---

## 7. The REPL and `--eval`

### 7.1 The REPL

```bash
node
> const x = 1
> x + 1
2
> .help          # special commands
> .exit
```

Useful REPL commands: `.help`, `.exit`, `.break`, `.clear`, `.editor`,
`.save`, `.load`.

### 7.2 `--eval`

```bash
node -e "console.log(process.platform)"
node --eval "import('node:fs').then(fs => console.log(fs.existsSync('.')))"
```

`--input-type=module` makes `-e` evaluate as ESM:

```bash
node --input-type=module -e "import os from 'node:os'; console.log(os.platform())"
```

### 7.3 Reading from stdin

```bash
cat file.txt | node -e "
  let data = '';
  process.stdin.setEncoding('utf8');
  process.stdin.on('data', (chunk) => { data += chunk; });
  process.stdin.on('end', () => console.log(data.length));
"
```

### 7.4 The debugger REPL

```bash
node --inspect-brk server.js
```

Then attach Chrome DevTools, or use `node inspect`.

---

## 8. Environment Variables

### 8.1 Reading them

```js
console.log(process.env.PORT);
console.log(process.env['DATABASE_URL']);
```

`process.env` is a special object: assigning to a property sets the
environment variable for *child processes* too.

```js
process.env.NODE_ENV = 'production';
```

### 8.2 `.env` files, natively

```bash
node --env-file=.env server.js
node --env-file=.env --env-file=.env.local server.js
```

Node loads the file and populates `process.env`. Real environment variables
take precedence over the file, so you can override in production.

> Use `--env-file-if-exists=.env` (Node 22.9+) if the file is optional.

### 8.3 Validating them

Do not trust `process.env` — validate at startup and fail loudly.

```js
// env.js
const required = ['DATABASE_URL', 'JWT_SECRET'];

export function readEnv(env = process.env) {
  const missing = required.filter((key) => !env[key]);
  if (missing.length > 0) {
    throw new Error(`Missing required environment variables: ${missing.join(', ')}`);
  }

  return {
    DATABASE_URL: env.DATABASE_URL,
    JWT_SECRET: env.JWT_SECRET,
    PORT: Number(env.PORT ?? 3000),
    NODE_ENV: env.NODE_ENV ?? 'development',
  };
}
```

```js
// server.js
const env = readEnv();
console.log(`Starting in ${env.NODE_ENV} on port ${env.PORT}`);
```

### 8.4 Never commit secrets

Add a `.gitignore`:

```gitignore
node_modules/
.env
.env.*
!.env.example
```

And commit a `.env.example` with the keys but no values.

### 8.5 `process.env` vs a config module

Reading `process.env` all over your code makes it hard to test. Read it once
at startup and pass the values around.

```js
// ❌ scattered
if (process.env.NODE_ENV === 'production') { /* ... */ }

// ✅ one place
const config = readEnv();
if (config.NODE_ENV === 'production') { /* ... */ }
```

---

## 9. Buffers

### 9.1 What a Buffer is

A `Buffer` is a fixed-length chunk of memory outside V8's heap. It is how Node
represents binary data.

```js
import { Buffer } from 'node:buffer';

const buf = Buffer.from('hello');
console.log(buf);                 // <Buffer 68 65 6c 6c 6f>
console.log(buf.toString());      // 'hello'
console.log(buf.length);          // 5
```

### 9.2 Creating buffers

```js
Buffer.from('hello');                 // from a string (utf8 by default)
Buffer.from('68656c6c6f', 'hex');     // from a hex string → <Buffer 68 65 6c 6c 6f>
Buffer.from([1, 2, 3]);               // from an array of bytes
Buffer.from(arrayBuffer);             // from an ArrayBuffer
Buffer.from(arrayBuffer, 0, 4);       // a view over part of it
Buffer.alloc(1024);                   // 1024 zero-filled bytes
Buffer.allocUnsafe(1024);             // 1024 uninitialised bytes — faster, not zeroed
```

> **`allocUnsafe` does not zero the memory.** Use `alloc` unless you are about
> to overwrite every byte.

### 9.3 Encoding and decoding

```js
const buf = Buffer.from('hello');

buf.toString();          // 'hello' (utf8)
buf.toString('base64');
buf.toString('hex');     // '68656c6c6f'
buf.toString('utf8', 0, 3);   // 'hel' — with a range

Buffer.from('68656c6c6f', 'hex').toString();   // 'hello'
```

### 9.4 Writing and reading

```js
const buf = Buffer.alloc(10);

buf.write('hello');            // returns 5 (bytes written)
buf.write('hello', 0, 'utf8'); // with an offset
buf.writeUInt16BE(513, 0);     // numbers: big-endian
buf.writeUInt16LE(513, 0);     // little-endian

buf.readUInt16BE(0);
buf[0];                        // byte 0 as a number
buf.subarray(0, 5);            // a view — does NOT copy
```

### 9.5 `subarray` vs `slice`

Both return a **view** onto the same memory — neither copies. This is the
opposite of `Array.prototype.slice` and `Uint8Array.prototype.slice`, which
is why `Buffer.prototype.slice` is deprecated: use `subarray` so the intent is
obvious.

```js
const buf = Buffer.from('hello world');
const view = buf.subarray(0, 5);
view[0] = 0x48;    // changes `buf` too!

const copy = Buffer.from(buf.subarray(0, 5));   // an independent copy
```

### 9.6 Concatenating and comparing

```js
const combined = Buffer.concat([bufA, bufB]);
Buffer.compare(bufA, bufB);            // -1, 0, or 1
bufA.equals(bufB);                     // boolean
```

### 9.7 Slicing without copying

For large buffers, prefer streams over concatenating everything in memory.

---

## 10. Typed Arrays and ArrayBuffers

### 10.1 The family

| Class | Bytes per element |
|---|---|
| `Int8Array`, `Uint8Array`, `Uint8ClampedArray` | 1 |
| `Int16Array`, `Uint16Array` | 2 |
| `Int32Array`, `Uint32Array` | 4 |
| `Float32Array` | 4 |
| `Float64Array` | 8 |
| `BigInt64Array`, `BigUint64Array` | 8 |
| `Float16Array` | 2 (Node 24+) |

### 10.2 ArrayBuffer

```js
const buffer = new ArrayBuffer(8);
const view = new DataView(buffer);

view.setInt32(0, 123456);      // write at byte 0
console.log(view.getInt32(0)); // read it back

new Uint8Array(buffer);        // a typed view over the same bytes
```

### 10.3 Typed arrays

```js
const bytes = new Uint8Array(4);
bytes[0] = 255;
console.log(bytes);                 // Uint8Array(4) [255, 0, 0, 0]

const values = new Int32Array([1, 2, 3]);
console.log(values.length);         // 3
console.log(values[10]);            // undefined — out of bounds
```

### 10.4 Why it matters

Typed arrays avoid the overhead of JavaScript numbers and are how Node's
network and crypto code moves bytes around. Use them when you are processing
binary data, or when you need a fixed-size, zero-copy buffer.

---

## 11. The `fs` Module

### 11.1 The two APIs

```js
// callback (legacy)
import { readFile } from 'node:fs';

readFile('file.txt', (err, data) => { /* ... */ });
```

```js
// promise (modern)
import { readFile } from 'node:fs/promises';

const text = await readFile('file.txt', 'utf8');
```

```js
// sync (blocks!)
import { readFileSync } from 'node:fs';

const text = readFileSync('file.txt', 'utf8');
```

Use the promise API. Use the sync API only in scripts, CLIs, and startup
code where blocking is harmless.

### 11.2 Reading

```js
import { readFile, readdir, stat, access } from 'node:fs/promises';

// as a string
const text = await readFile('notes.txt', 'utf8');

// as a Buffer
const buf = await readFile('image.png');

// a directory
const entries = await readdir('.');          // names only
const withTypes = await readdir('.', { withFileTypes: true });
for (const entry of withTypes) {
  console.log(entry.name, entry.isDirectory());
}

// metadata
const info = await stat('file.txt');
console.log(info.size, info.isFile(), info.mtime);

// existence
await access('file.txt', constants.F_OK);   // import { access, constants } from 'node:fs/promises'
```

### 11.3 Writing

```js
import { writeFile, appendFile, mkdir, rm, rename, copyFile } from 'node:fs/promises';

await writeFile('out.txt', 'hello');
await writeFile('out.txt', 'hello', 'utf8');
await appendFile('log.txt', 'a new line\n');
await mkdir('nested/dir', { recursive: true });
await rm('old-dir', { recursive: true, force: true });
await rename('a.txt', 'b.txt');
await copyFile('a.txt', 'b.txt');
```

### 11.4 `fs.promises` vs `fs/promises`

```js
// ✅ preferred
import { readFile } from 'node:fs/promises';
```

```js
// ⚠️ same thing, older style
import { promises } from 'node:fs';

const { readFile: readFileLegacy } = promises;
```

### 11.5 File handles

The `FileHandle` API is more robust than path-based calls, because it is not
affected by the file being renamed or deleted underneath you.

```js
import { open } from 'node:fs/promises';

const file = await open('data.txt', 'r');

try {
  const { bytesRead, buffer } = await file.read(Buffer.alloc(64), 0, 64, 0);
  console.log(buffer.toString('utf8', 0, bytesRead));
} finally {
  await file.close();
}
```

### 11.6 Globbing (Node 22+)

```js
import { glob } from 'node:fs/promises';

for await (const file of glob('src/**/*.ts')) {
  console.log(file);
}

// glob() returns an async iterator, not a promise — collect it with Array.fromAsync
const entries = await Array.fromAsync(
  glob('src/**/*.ts', { exclude: (p) => p.includes('node_modules') }),
);
```

### 11.7 Watching for changes

```js
import { watch } from 'node:fs';

const watcher = watch('./src', { recursive: true }, (eventType, filename) => {
  console.log(eventType, filename);
});

watcher.close();
```

> `recursive: true` works on macOS and Windows, and on Linux only since
> Node 20. `fs.watch` is also documented as not 100% consistent across
> platforms (duplicate events, missing filenames). For production, use
> `chokidar`.

### 11.8 The async iterator form

```js
import { readdir } from 'node:fs/promises';
import { join } from 'node:path';

async function* walk(dir) {
  for (const entry of await readdir(dir, { withFileTypes: true })) {
    const full = join(dir, entry.name);
    if (entry.isDirectory()) yield* walk(full);
    else yield full;
  }
}

for await (const file of walk('.')) {
  console.log(file);
}
```

### 11.9 Atomic writes

Write to a temporary file and rename — a rename is atomic on the same
filesystem.

```js
import { writeFile, rename, rm } from 'node:fs/promises';

export async function writeFileAtomic(path, data) {
  const tmp = `${path}.${process.pid}.tmp`;
  try {
    await writeFile(tmp, data);
    await rename(tmp, path);
  } catch (error) {
    await rm(tmp, { force: true });
    throw error;
  }
}
```

### 11.10 Temporary files and directories

```js
import { mkdtemp, rm } from 'node:fs/promises';
import { tmpdir } from 'node:os';
import { join } from 'node:path';

const dir = await mkdtemp(join(tmpdir(), 'myapp-'));
try {
  // ... use dir ...
} finally {
  await rm(dir, { recursive: true, force: true });
}
```

---

## 12. Paths and URLs

### 12.1 `node:path`

```js
import path from 'node:path';

path.join('a', 'b', 'c');          // 'a/b/c'
path.resolve('/a', 'b');            // '/a/b' — absolute
path.dirname('/a/b/c.txt');         // '/a/b'
path.basename('/a/b/c.txt');        // 'c.txt'
path.basename('/a/b/c.txt', '.txt');// 'c'
path.extname('/a/b/c.txt');         // '.txt'
path.isAbsolute('/a');              // true
path.normalize('a/../b/./c');       // 'b/c'
path.relative('/a/b', '/a/c');     // '../c'
```

### 12.2 `path.posix` and `path.win32`

```js
path.posix.join('a', 'b');   // 'a/b'
path.win32.join('a', 'b');   // 'a\\b'
```

Use `path.posix` for URLs and for anything that must behave the same on every
platform.

### 12.3 Never use string concatenation for paths

```js
// ❌ breaks on Windows
const file = dir + '/' + name;

// ✅
const safeFile = path.join(dir, name);
```

### 12.4 `node:url`

```js
import { fileURLToPath, pathToFileURL } from 'node:url';

const filePath = fileURLToPath(new URL('./config.json', import.meta.url));
const fileUrl = pathToFileURL('/tmp/data.bin');
```

### 12.5 The `URL` class

```js
const url = new URL('https://example.com:8080/path?q=1#hash');

url.protocol;   // 'https:'
url.hostname;   // 'example.com'
url.port;       // '8080'
url.pathname;   // '/path'
url.search;     // '?q=1'
url.hash;       // '#hash'
url.searchParams.get('q');  // '1'
```

`URL` is a global in Node — you do not need to import it.

### 12.6 `URLSearchParams`

```js
const params = new URLSearchParams({ page: '2', sort: 'name' });
params.toString();                  // 'page=2&sort=name'
params.get('page');                 // '2'
params.append('tag', 'a');
params.has('sort');
```

### 12.7 `node:url` — `fileURLToPath` and friends

ES modules have no `__dirname`. Since Node 20.11 use `import.meta.dirname`
and `import.meta.filename`:

```js
import { join } from 'node:path';

const configPath = join(import.meta.dirname, '..', 'config.json');
```

On older versions, derive it from `import.meta.url`:

```js
import { fileURLToPath } from 'node:url';
import { dirname, join } from 'node:path';

const here = dirname(fileURLToPath(import.meta.url));
const configPath = join(here, '..', 'config.json');
```

---

## 13. Streams

### 13.1 Why streams

A stream processes data **incrementally**. Instead of loading a 2 GB file into
memory, you read 64 KB at a time.

### 13.2 The four types

| Type | Purpose |
|---|---|
| **Readable** | A source you read from (`fs.createReadStream`, `process.stdin`) |
| **Writable** | A destination you write to (`fs.createWriteStream`, `process.stdout`) |
| **Duplex** | Both, independently (`net.Socket`, `tls.TLSSocket`) |
| **Transform** | A Duplex that transforms the data (`zlib.createGzip`) |

### 13.3 Piping

```js
import { createReadStream, createWriteStream } from 'node:fs';
import { pipeline } from 'node:stream/promises';
import { createGzip } from 'node:zlib';

await pipeline(
  createReadStream('big.log'),
  createGzip(),
  createWriteStream('big.log.gz'),
);
```

> **Always use `pipeline`.** It handles errors from *every* stage, destroys
> streams on failure, and waits for everything to finish. Manual
> `.pipe()` chains leak file descriptors when one stage errors.

### 13.4 The callback form

```js
import { pipeline } from 'node:stream';
import { createReadStream, createWriteStream } from 'node:fs';

pipeline(
  createReadStream('in.txt'),
  createWriteStream('out.txt'),
  (err) => {
    if (err) console.error(err);
  },
);
```

### 13.5 Consuming a readable stream

```js
import { createReadStream } from 'node:fs';

const stream = createReadStream('file.txt');

stream.on('data', (chunk) => {
  console.log(chunk.length);
});

stream.on('end', () => {
  console.log('done');
});

stream.on('error', (err) => {
  console.error(err);
});
```

### 13.6 Async iteration

```js
for await (const chunk of createReadStream('file.txt')) {
  console.log(chunk.length);
}
```

This is the cleanest way to consume a stream, and it handles errors and
cleanup for you.

### 13.7 Writing

```js
import { createWriteStream } from 'node:fs';

const out = createWriteStream('out.txt');

out.write('hello ');
out.write('world');
out.end();   // required — the data is not flushed until end()

out.on('finish', () => console.log('written'));
```

### 13.8 `Readable.from` and a custom `Writable`

`Readable.from` turns any iterable or async iterable into a stream. There is
no `Writable.from` — write a small `Writable` (or pass an async function to
`pipeline`).

```js
import { Readable, Writable } from 'node:stream';
import { pipeline } from 'node:stream/promises';

const source = Readable.from(['a', 'b', 'c']);

const sink = new Writable({
  write(chunk, encoding, callback) {
    console.log(chunk.toString());
    callback();
  },
});

await pipeline(source, sink);   // propagates errors and cleans up both ends
```

### 13.9 A Transform stream

```js
import { Transform } from 'node:stream';

const upperCase = new Transform({
  transform(chunk, encoding, callback) {
    callback(null, chunk.toString().toUpperCase());
  },
});
```

### 13.10 Backpressure

Every stream has an internal buffer (`highWaterMark`). If the destination is
slower than the source, `writable.write()` returns `false` — the signal to
stop writing until the `'drain'` event fires.

```js
import { once } from 'node:events';

for (const chunk of chunks) {
  if (!writable.write(chunk)) {
    await once(writable, 'drain');   // wait for the buffer to empty
  }
}
```

Both `pipeline` and `.pipe()` do this for you at every stage. The difference
is **errors**: `.pipe()` does not forward them or destroy the other streams,
so a failed stage leaks file descriptors. Prefer `pipeline`.

### 13.11 `objectMode`

Streams are byte streams by default. `objectMode` lets you push JavaScript
objects.

```js
import { Readable } from 'node:stream';

const objects = Readable.from(
  [{ id: 1 }, { id: 2 }],
  { objectMode: true },
);
```

### 13.12 `node:stream/consumers`

```js
import { text, json, buffer, arrayBuffer, blob } from 'node:stream/consumers';
import { createReadStream } from 'node:fs';

const contents = await text(createReadStream('file.txt'));
const config = await json(createReadStream('config.json'));
```

Each helper reads a whole stream (Node or web) into memory and returns a
promise — the stream equivalent of `response.text()` / `response.json()`.

### 13.13 `node:stream/iter`

`node:stream/iter` (added in Node 25.9, also in Node 26) is an
**experimental** stream API built on async iterables rather than
EventEmitters. It needs the `--experimental-stream-iter` flag and its API may
still change, so keep it out of production code for now.

```js
// node --experimental-stream-iter read.js
import { open } from 'node:fs/promises';
import { text } from 'node:stream/iter';

const file = await open('input.txt', 'r');
console.log(await text(file.pull()));
await file.close();
```

For stable code, a classic `Readable` is already async-iterable (§13.6).

---

## 14. Events and the EventEmitter

### 14.1 The pattern

```js
import { EventEmitter } from 'node:events';

const emitter = new EventEmitter();

emitter.on('greet', (name) => {
  console.log(`Hello, ${name}`);
});

emitter.emit('greet', 'Ada');
```

### 14.2 `once` and `off`

```js
emitter.once('ready', () => console.log('only once'));
emitter.off('greet', handler);       // remove a listener
```

### 14.3 `error` events are special

An `error` event with no listener **throws**. Always handle it.

```js
emitter.on('error', (err) => {
  console.error(err);
});
```

### 14.4 Capture rejections with `captureRejections`

```js
const emitter = new EventEmitter({ captureRejections: true });
```

Async listeners that reject then have their rejection routed to the
`error` event instead of an unhandled rejection.

### 14.5 `once` with `AbortSignal`

```js
import { once } from 'node:events';

// resolves with an ARRAY of the arguments passed to emit()
const [value] = await once(emitter, 'ready', { signal: controller.signal });
```

### 14.6 The `error` monitor

```js
import { EventEmitter } from 'node:events';

emitter.on(EventEmitter.errorMonitor, (err) => {
  metrics.increment('emitter.errors');   // observe only
});
```

A listener on `errorMonitor` sees every `'error'` event **without** consuming
it: if there is no regular `'error'` listener, the process still crashes.

### 14.7 `events.once` for promises

```js
import { once } from 'node:events';

const [value] = await once(emitter, 'data');
```

### 14.8 `EventEmitterAsyncResource`

For libraries that want to preserve async context inside a listener.

```js
import { EventEmitterAsyncResource } from 'node:events';

const resource = new EventEmitterAsyncResource({ name: 'my-thing' });
resource.on('event', () => { /* runs in the resource's async context */ });
resource.emit('event');
```

### 14.9 `node:events` in practice

Most of Node's core APIs are EventEmitters: `process`, HTTP servers, streams,
child processes, `fs.watch`.

---

## 15. Timers

### 15.1 The basics

```js
const id = setTimeout(() => console.log('later'), 1000);
clearTimeout(id);

const interval = setInterval(() => console.log('tick'), 1000);
clearInterval(interval);
```

### 15.2 Promise-based timers

```js
import { setTimeout as sleep } from 'node:timers/promises';

await sleep(1000);
await sleep(1000, 'value');
```

### 15.3 `unref` and `ref`

An active timer keeps the event loop alive. `unref()` lets the process exit
even though the timer is pending.

```js
const id = setInterval(() => checkForWork(), 60_000);
id.unref();   // the process can now exit if nothing else is pending
```

Use it for background polling that should not stop the process from exiting.

### 15.4 `setImmediate`

```js
import { setImmediate } from 'node:timers/promises';

await setImmediate();     // runs in the check phase
```

### 15.5 Timers in the browser vs Node

| | Browser | Node |
|---|---|---|
| Minimum delay | ~4 ms (nested clamp) | ~1 ms |
| Return value | A number | A `Timeout` object |
| `.unref()` | ❌ | ✅ |

### 15.6 `AbortSignal.timeout()`

```js
const signal = AbortSignal.timeout(5000);

const response = await fetch('https://example.com', { signal });
```

If you call `controller.abort()`, the fetch rejects with an `AbortError`. A signal from `AbortSignal.timeout()` rejects with a `TimeoutError` instead — check `error.name` for both.

### 15.7 Long timers overflow

`setTimeout` with a delay larger than 2³¹ − 1 ms (~24.8 days) fires
**immediately**. Do not use `setTimeout` for scheduling far-future work.

---

## 16. Process and Signals

### 16.1 `process` essentials

```js
process.argv;                 // command-line arguments
process.env;                  // environment variables
process.cwd();                // current working directory
process.platform;             // 'linux' | 'darwin' | 'win32'
process.arch;                 // 'x64' | 'arm64'
process.pid;                  // process id
process.uptime();             // seconds since start
process.memoryUsage();        // { rss, heapTotal, heapUsed, external }
process.cpuUsage();
process.version;              // 'v24.22.3'
process.versions;             // { node, v8, uv, ... }
process.title;                // the process name
process.exitCode;             // set this instead of calling exit()
```

### 16.2 Exit codes

```js
process.exitCode = 1;   // the process exits with 1 when the event loop drains
```

Prefer setting `exitCode` over `process.exit()` — `process.exit()` kills
pending I/O immediately.

```js
// ❌ may truncate output
process.exit(1);

// ✅
process.exitCode = 1;
```

### 16.3 `process.exit()`

```js
process.exit(0);      // success
process.exit(1);      // failure
```

Use it only in CLI scripts where you know nothing is pending. In a server, set
`exitCode` and let the event loop drain.

### 16.4 `beforeExit` and `exit`

```js
process.on('beforeExit', (code) => {
  // the event loop is empty — but you can schedule more work here
});

process.on('exit', (code) => {
  // synchronous only — the loop is over
});
```

### 16.5 Signals

```js
process.on('SIGTERM', () => {
  console.log('Shutting down...');
  server.close(() => process.exit(0));
});

process.on('SIGINT', () => {
  console.log('Interrupted');
  process.exit(130);   // 128 + signal number
});
```

### 16.6 A graceful shutdown helper

```js
function createShutdownHandler(server, { timeout = 10_000 } = {}) {
  let shuttingDown = false;

  return async function shutdown(signal) {
    if (shuttingDown) return;
    shuttingDown = true;

    console.log(`Received ${signal}. Shutting down.`);

    const timer = setTimeout(() => {
      console.error('Forcing shutdown after timeout.');
      process.exit(1);
    }, timeout);
    timer.unref();

    server.close(async (err) => {
      if (err) {
        console.error(err);
        process.exit(1);
      }
      clearTimeout(timer);
      console.log('Shutdown complete.');
      process.exit(0);
    });
  };
}

const shutdown = createShutdownHandler(server);   // one handler, one shared flag
process.on('SIGTERM', shutdown);
process.on('SIGINT', shutdown);
```

### 16.7 `uncaughtException` and `unhandledRejection`

```js
process.on('uncaughtException', (error) => {
  console.error('Uncaught exception:', error);
  process.exit(1);   // the process state is unknown — exit
});

process.on('unhandledRejection', (reason) => {
  console.error('Unhandled rejection:', reason);
  process.exit(1);
});
```

> **Do not try to keep running after an uncaught exception.** The process state
> is undefined. Log it, exit, and let your supervisor restart you.

### 16.8 `process.hrtime.bigint()`

High-resolution timing that is not affected by clock adjustments.

```js
const start = process.hrtime.bigint();
doWork();
const elapsedMs = Number(process.hrtime.bigint() - start) / 1e6;
```

### 16.9 `process.memoryUsage()`

```js
const { rss, heapUsed, heapTotal, external } = process.memoryUsage();
```

- `rss` — total resident set size (what the OS thinks the process uses).
- `heapUsed` / `heapTotal` — V8's JavaScript heap.

### 16.10 `process.setUncaughtExceptionCaptureCallback`

```js
process.setUncaughtExceptionCaptureCallback((error) => {
  logger.error(error);
});
```

---

## 17. Child Processes

### 17.1 Three ways to run another program

| API | Use for |
|---|---|
| `exec` | A shell command; capture the output |
| `execFile` | A program with an argument array; no shell |
| `spawn` | A long-running process with streaming I/O |

### 17.2 `exec`

```js
import { exec } from 'node:child_process';
import { promisify } from 'node:util';

const execAsync = promisify(exec);

const { stdout, stderr } = await execAsync('ls -la');
```

> `exec` runs through a shell, so the command string is parsed by the shell.
> Never pass user input into it.

### 17.3 `execFile`

```js
import { execFile } from 'node:child_process';
import { promisify } from 'node:util';

const execFileAsync = promisify(execFile);

const { stdout } = await execFileAsync('git', ['rev-parse', 'HEAD']);
```

Safer than `exec` — no shell, so no injection.

### 17.4 `spawn`

```js
import { spawn } from 'node:child_process';

const child = spawn('ffmpeg', ['-i', 'input.mp4', 'output.webm']);

child.stdout.on('data', (chunk) => process.stdout.write(chunk));
child.stderr.pipe(process.stderr);

child.on('close', (code) => {
  console.log(`Exited with ${code}`);
});
```

### 17.5 `spawn` with a shell

```js
spawn('ls -la', { shell: true });
```

Only when you need shell features (pipes, globs) — and never with untrusted
input.

### 17.6 Buffering the output

```js
const child = spawn('node', ['-e', 'console.log("hi")']);
let output = '';
child.stdout.on('data', (chunk) => { output += chunk; });
child.on('close', () => console.log(output));
```

For large output, pipe it instead of buffering.

### 17.7 Errors and exit codes

```js
child.on('error', (err) => {
  console.error('Failed to spawn:', err.message);
});

child.on('close', (code, signal) => {
  if (code !== 0) console.error(`Exited with code ${code}, signal ${signal}`);
});
```

A non-zero exit code is **not** an `error` event — check `close` yourself.

### 17.8 Killing a child

```js
child.kill('SIGTERM');
```

```js
// with a timeout, escalating to SIGKILL
const timeout = setTimeout(() => child.kill('SIGKILL'), 5000);
child.on('close', () => clearTimeout(timeout));
```

### 17.9 `exec` with a timeout

```js
try {
  await execAsync('sleep 100', { timeout: 1000, killSignal: 'SIGKILL' });
} catch (error) {
  console.error('Timed out:', error.killed);
}
```

### 17.10 Detached child processes

```js
const child = spawn('node', ['worker.js'], {
  detached: true,
  stdio: 'ignore',
});

child.unref();
```

The child keeps running after the parent exits — useful for daemons.

---

## 18. Worker Threads

### 18.1 When to use them

Worker threads are for **CPU-bound** work: image processing, parsing huge
files, cryptography, compression.

Do **not** use them for I/O-bound work — the event loop already handles that
concurrently.

### 18.2 The worker file

```js
// worker.js
import { parentPort, workerData } from 'node:worker_threads';

// workerData is the value passed to `new Worker(..., { workerData })`
parentPort.postMessage(heavyComputation(workerData));

function heavyComputation(data) {
  let total = 0;
  for (let i = 0; i < data.n; i++) total += Math.sqrt(i);
  return total;
}
```

### 18.3 Starting a worker

```js
import { Worker } from 'node:worker_threads';

const worker = new Worker('./worker.js', {
  workerData: { n: 1_000_000 },
});

worker.on('message', (result) => {
  console.log(result);
  worker.terminate();
});

worker.on('error', (err) => console.error(err));
worker.on('exit', (code) => console.log(`Worker exited with ${code}`));
```

### 18.4 A promise-based wrapper

```js
import { Worker } from 'node:worker_threads';

function runWorker(scriptPath, workerData) {
  return new Promise((resolve, reject) => {
    const worker = new Worker(scriptPath, { workerData });

    worker.once('message', (result) => {
      resolve(result);
      worker.terminate();
    });

    worker.once('error', reject);
    worker.once('exit', (code) => {
      if (code !== 0) reject(new Error(`Worker stopped with exit code ${code}`));
    });
  });
}

const result = await runWorker('./worker.js', { n: 1_000_000 });
```

### 18.5 Sharing memory

```js
import { Worker } from 'node:worker_threads';

const sab = new SharedArrayBuffer(1024);   // create it first…

const worker = new Worker('./worker.js', {
  workerData: { sab },                     // …then share it (shared, not copied)
});
```

With `SharedArrayBuffer`, multiple threads can read and write the same memory.
Plain reads and writes can race, so use `Atomics` for correctness. `Atomics`
is a global — there is nothing to import.

```js
const values = new Int32Array(sab);
Atomics.add(values, 0, 1);      // atomic increment
Atomics.notify(values, 0);      // wake threads blocked in Atomics.wait
```

### 18.6 The worker pool

```js
import { Worker } from 'node:worker_threads';
import os from 'node:os';

const poolSize = Math.min(os.availableParallelism() - 1, 8);
```

`os.availableParallelism()` is better than `os.cpus().length` — it respects
cgroup limits and container CPU quotas.

### 18.7 `MessageChannel` and `MessagePort`

```js
import { MessageChannel } from 'node:worker_threads';

const { port1, port2 } = new MessageChannel();

port2.on('message', (msg) => console.log('got', msg));
port1.postMessage({ hello: 'world' });
```

### 18.8 Worker vs child process

| | Worker thread | Child process |
|---|---|---|
| Memory | Shared (optionally) | Separate |
| Startup cost | Low (~30 ms) | High (~100 ms+) |
| Communication | Fast (structured clone) | IPC / pipes |
| Isolation | None | Full |
| Crash impact | Can take down the process | Contained |

Use a **child process** when you need isolation (running untrusted code, or
code that might crash the runtime). Use a **worker thread** when you need
speed and shared data.

---

## 19. Cluster

### 19.1 What it does

`cluster` forks the current process into multiple workers that all listen on
the same port. The operating system's load balancer distributes connections.

```js
import cluster from 'node:cluster';
import { createServer } from 'node:http';
import os from 'node:os';

if (cluster.isPrimary) {
  const workers = Math.min(os.availableParallelism(), 4);

  for (let i = 0; i < workers; i++) {
    cluster.fork();
  }

  cluster.on('exit', (worker, code, signal) => {
    console.log(`Worker ${worker.process.pid} died (${signal || code})`);
    cluster.fork();   // replace it
  });
} else {
  createServer((req, res) => {
    res.end(`Handled by ${process.pid}\n`);
  }).listen(3000);
}
```

### 19.2 `isPrimary` vs `isMaster`

`cluster.isPrimary` is the modern name; `cluster.isMaster` still works.

### 19.3 `cluster.isWorker`

```js
if (cluster.isWorker) {
  // this is a forked worker
}
```

### 19.4 Scheduling policy

```js
cluster.schedulingPolicy = cluster.SCHED_RR;   // set before the first fork()
```

Round-robin (`SCHED_RR`) is already the default everywhere **except
Windows**, where the default (`SCHED_NONE`) leaves distribution to the
operating system and can be uneven. You can also set it with the
`NODE_CLUSTER_SCHED_POLICY` environment variable (`rr` or `none`).

### 19.5 The limits of `cluster`

- It only helps servers that share a listening socket (`net`, `http`, `https`) — it does nothing for other kinds of work.
- It does not help with CPU-bound work — use worker threads for that.
- On container platforms (Kubernetes, ECS), a **process manager** or the
  platform's own load balancing is usually better than `cluster`.
- Each worker is a full process with its own heap — memory usage multiplies.

> In practice, most production deployments run **one Node process per
> container** and let the platform scale it horizontally. `cluster` is mostly
> useful on a single machine.

---

## 20. HTTP Servers

### 20.1 The smallest server

```js
import { createServer } from 'node:http';

const server = createServer((req, res) => {
  res.writeHead(200, { 'Content-Type': 'text/plain' });
  res.end('Hello, world');
});

server.listen(3000, () => {
  console.log('Listening on http://localhost:3000');
});
```

### 20.2 The request object

```js
function handler(req, res) {
  req.method;        // 'GET'
  req.url;           // '/search?q=node'
  req.headers;       // { host: '...', 'user-agent': '...' }
  req.httpVersion;   // '1.1'
  req.socket;        // the underlying socket
}
```

`req.url` is a **path**, not a URL — it does not include the host, and it
includes the query string.

### 20.3 The response object

```js
res.statusCode = 201;
res.setHeader('Content-Type', 'application/json');
res.setHeader('X-Custom', 'value');
res.write('chunk');
res.end();
```

`res.writeHead(status, headers)` sets the status and headers in one call and
must come before any `res.write()`.

### 20.4 Sending JSON

```js
function json(res, status, payload) {
  const body = JSON.stringify(payload);
  res.writeHead(status, {
    'Content-Type': 'application/json; charset=utf-8',
    'Content-Length': Buffer.byteLength(body),
  });
  res.end(body);
}
```

Setting `Content-Length` is good practice — it lets the client know when the
body is complete without chunked encoding.

### 20.5 Reading a body

```js
async function readBody(req) {
  const chunks = [];
  let size = 0;

  for await (const chunk of req) {
    size += chunk.length;
    if (size > 1_000_000) {
      throw new Error('Request body too large');
    }
    chunks.push(chunk);
  }

  return Buffer.concat(chunks);
}
```

Always enforce a size limit. Without one, a single request can exhaust your
memory.

### 20.6 Parsing JSON bodies

```js
async function readJson(req) {
  const body = await readBody(req);
  if (body.length === 0) return {};

  try {
    return JSON.parse(body.toString('utf8'));
  } catch {
    throw new Error('Invalid JSON body');
  }
}
```

### 20.7 Routing

Node's HTTP server has no router. Write one, or use a framework.

```js
const routes = new Map([
  ['GET /users', listUsers],
  ['POST /users', createUser],
]);

const server = createServer(async (req, res) => {
  const url = new URL(req.url, `http://${req.headers.host}`);
  const key = `${req.method} ${url.pathname}`;
  const handler = routes.get(key);

  if (!handler) {
    res.writeHead(404, { 'Content-Type': 'application/json' });
    res.end(JSON.stringify({ error: 'Not found' }));
    return;
  }

  try {
    await handler(req, res, { params: Object.fromEntries(url.searchParams) });
  } catch (error) {
    res.writeHead(500, { 'Content-Type': 'application/json' });
    res.end(JSON.stringify({ error: 'Internal server error' }));
  }
});
```

### 20.8 `keep-alive` and timeouts

```js
const server = createServer(handler);

server.keepAliveTimeout = 65_000;    // default 5s
server.headersTimeout = 66_000;      // must be > keepAliveTimeout
server.requestTimeout = 300_000;     // default 5 minutes
```

### 20.9 Graceful shutdown

```js
server.close(() => {
  console.log('Server closed');
  process.exit(0);
});
```

`server.close()` stops accepting new connections and waits for existing ones
to finish. `server.closeIdleConnections()` and `server.closeAllConnections()`
give you more control.

### 20.10 `server.listen` options

```js
server.listen({
  port: 3000,
  host: '0.0.0.0',       // all IPv4 interfaces (omit it and Node listens on `::`, i.e. IPv6 + IPv4)
  backlog: 511,
  ipv6Only: false,
});
```

### 20.11 HTTPS

```js
import { createServer } from 'node:https';
import { readFileSync } from 'node:fs';

const server = createServer(
  {
    key: readFileSync('certs/key.pem'),
    cert: readFileSync('certs/cert.pem'),
  },
  handler,
);
```

### 20.12 Serving static files safely

```js
import { createReadStream } from 'node:fs';
import { stat } from 'node:fs/promises';
import { extname, join, normalize, sep } from 'node:path';

const MIME = {
  '.html': 'text/html; charset=utf-8',
  '.css': 'text/css; charset=utf-8',
  '.js': 'text/javascript; charset=utf-8',
  '.json': 'application/json; charset=utf-8',
  '.svg': 'image/svg+xml',
  '.png': 'image/png',
};

async function serveStatic(req, res, root) {
  const requested = decodeURIComponent(new URL(req.url, 'http://x').pathname);
  const relative = normalize(requested).replace(/^(\.\.[/\\])+/, '');
  const filePath = join(root, relative);

  // never serve outside the root
  if (!filePath.startsWith(root + sep) && filePath !== root) {
    res.writeHead(403).end('Forbidden');
    return;
  }

  try {
    const info = await stat(filePath);
    if (!info.isFile()) throw new Error('Not a file');

    res.writeHead(200, {
      'Content-Type': MIME[extname(filePath)] ?? 'application/octet-stream',
      'Content-Length': info.size,
    });
    createReadStream(filePath).pipe(res);
  } catch {
    res.writeHead(404, { 'Content-Type': 'text/plain' }).end('Not found');
  }
}
```

> **Always resolve and check the path.** `path.join(root, userInput)` with
> `..` segments can escape the root — a directory traversal vulnerability.

---

## 21. The `fetch` API

### 21.1 It is built in

```js
const response = await fetch('https://api.example.com/users');
const data = await response.json();
```

`fetch` is a global in Node 18+. It is powered by **Undici**.

### 21.2 Checking the status

```js
const response = await fetch(url);

if (!response.ok) {
  throw new Error(`HTTP ${response.status} ${response.statusText}`);
}

const data = await response.json();
```

`fetch` does **not** reject on a 404 or 500 — it only rejects on network
errors. Always check `response.ok`.

### 21.3 Methods, headers, and body

```js
const response = await fetch('https://api.example.com/users', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    Authorization: `Bearer ${token}`,
  },
  body: JSON.stringify({ name: 'Ada' }),
});
```

### 21.4 Timeouts

```js
const signal = AbortSignal.timeout(5000);

try {
  const response = await fetch(url, { signal });
} catch (error) {
  if (error.name === 'TimeoutError') {      // AbortSignal.timeout() → TimeoutError
    console.error('Request timed out');
  } else if (error.name === 'AbortError') { // controller.abort() → AbortError
    console.error('Request was cancelled');
  } else {
    throw error;
  }
}
```

### 21.5 Streaming a response

```js
const response = await fetch(url);

for await (const chunk of response.body) {
  process.stdout.write(chunk);
}
```

`response.body` is a web `ReadableStream`. Convert it to a Node stream with
`Readable.fromWeb()`:

```js
import { Readable } from 'node:stream';

const nodeStream = Readable.fromWeb(response.body);
nodeStream.pipe(createWriteStream('file.bin'));
```

### 21.6 Upload a file

```js
import { createReadStream, openAsBlob } from 'node:fs';

const response = await fetch('https://api.example.com/upload', {
  method: 'POST',
  body: createReadStream('video.mp4'),
  duplex: 'half',      // required for streaming request bodies
});

// or, when the server needs a Content-Length, let fetch compute it from a Blob
await fetch('https://api.example.com/upload', {
  method: 'POST',
  body: await openAsBlob('video.mp4'),
});
```

### 21.7 Form data

```js
const form = new FormData();
form.append('title', 'My post');
form.append('file', new Blob(['contents']), 'note.txt');

const response = await fetch('https://api.example.com/posts', {
  method: 'POST',
  body: form,
});
```

Do not set `Content-Type` manually — `fetch` sets it with the boundary.

### 21.8 A timeout helper

```js
async function fetchWithTimeout(url, options = {}, timeoutMs = 5000) {
  const timeout = AbortSignal.timeout(timeoutMs);

  // combine with the caller's signal instead of replacing it
  const signal = options.signal
    ? AbortSignal.any([options.signal, timeout])
    : timeout;

  try {
    return await fetch(url, { ...options, signal });
  } catch (error) {
    if (error.name === 'TimeoutError') {
      throw new Error(`Request to ${url} timed out after ${timeoutMs}ms`, { cause: error });
    }
    throw error;   // includes AbortError from the caller's own signal
  }
}
```

### 21.9 A retry helper

```js
async function fetchWithRetry(url, options = {}, { retries = 3, backoff = 500 } = {}) {
  let lastError;

  for (let attempt = 0; attempt <= retries; attempt++) {
    try {
      const response = await fetch(url, options);
      if (response.status >= 500 && attempt < retries) {
        lastError = new Error(`HTTP ${response.status}`);
      } else {
        return response;
      }
    } catch (error) {
      lastError = error;
    }

    if (attempt === retries) break;        // no point sleeping after the last try

    const delay = backoff * 2 ** attempt;
    await new Promise((resolve) => setTimeout(resolve, delay));
  }

  throw lastError;
}
```

### 21.10 The `undici` package

Node's bundled `fetch` is Undici, but the package is not directly importable.
Install it if you need its extra features — connection pooling, interceptors,
mocks:

```bash
npm install undici
```

```js
import { Agent, setGlobalDispatcher } from 'undici';

const agent = new Agent({ connections: 64, keepAliveTimeout: 10_000 });
setGlobalDispatcher(agent);
```

### 21.11 `node:http` vs `fetch`

| | `fetch` | `node:http` |
|---|---|---|
| Direction | Client | Client and server |
| Style | Promise-based | Event-based |
| Streaming | Web streams | Node streams |
| HTTP/2 | Not by default (Undici can opt in with `allowH2`) | Separate `node:http2` module |

Use `fetch` for outgoing requests, `node:http` for servers.

---

## 22. WebSockets

### 22.1 The `ws` package

Node has no built-in WebSocket *server*. The `ws` package is the standard
choice.

```bash
npm install ws
```

### 22.2 A WebSocket server

```js
import { WebSocketServer } from 'ws';
import { createServer } from 'node:http';

const server = createServer();
const wss = new WebSocketServer({ server });

wss.on('connection', (socket, request) => {
  console.log('Client connected:', request.url);

  socket.on('message', (data, isBinary) => {
    if (!isBinary) {
      socket.send(`echo: ${data.toString()}`);
    }
  });

  socket.on('close', () => console.log('Client disconnected'));
});

server.listen(3000);
```

### 22.3 Broadcasting

```js
function broadcast(wss, message) {
  for (const client of wss.clients) {
    if (client.readyState === 1) {   // WebSocket.OPEN
      client.send(message);
    }
  }
}
```

### 22.4 Heartbeats

A dead connection can stay "open" forever. Ping periodically:

```js
wss.on('connection', (socket) => {
  socket.isAlive = true;
  socket.on('pong', () => {
    socket.isAlive = true;
  });
});

const interval = setInterval(() => {
  for (const socket of wss.clients) {
    if (!socket.isAlive) {
      socket.terminate();
      continue;
    }
    socket.isAlive = false;
    socket.ping();
  }
}, 30_000);

wss.on('close', () => clearInterval(interval));
```

### 22.5 The client side

Node 22+ has a built-in `WebSocket` global (the browser API).

```js
const socket = new WebSocket('wss://example.com/ws');

socket.addEventListener('open', () => {
  socket.send('hello');
});

socket.addEventListener('message', (event) => {
  console.log('Received:', event.data);
});

socket.addEventListener('close', () => {
  console.log('Closed');
});
```

For older Node, use the `ws` package's client or `undici`'s WebSocket.

### 22.6 Server-Sent Events

For one-way streaming, SSE is simpler than WebSockets and works over plain
HTTP.

```js
function sseHandler(req, res) {
  res.writeHead(200, {
    'Content-Type': 'text/event-stream',
    'Cache-Control': 'no-cache',
    Connection: 'keep-alive',
  });

  res.write('retry: 3000\n\n');   // client reconnect delay

  const interval = setInterval(() => {
    res.write(`data: ${JSON.stringify({ time: Date.now() })}\n\n`);
  }, 1000);

  req.on('close', () => clearInterval(interval));
}
```

The client:

```js
// browser code — EventSource is a browser API (in Node it is still behind --experimental-eventsource)
const source = new EventSource('https://example.com/events');
source.onmessage = (event) => console.log(JSON.parse(event.data));
```

---

## 23. TCP, TLS and DNS

### 23.1 `node:net` — TCP

```js
import { createServer } from 'node:net';

const server = createServer((socket) => {
  socket.on('data', (chunk) => {
    socket.write(`echo: ${chunk}`);
  });
  socket.on('end', () => socket.end());
});

server.listen(9000, () => console.log('TCP on 9000'));
```

### 23.2 Connecting

```js
import { connect } from 'node:net';

const socket = connect(9000, '127.0.0.1', () => {
  socket.write('hello\n');
});

socket.on('data', (data) => console.log(data.toString()));
```

### 23.3 `node:tls` — secure TCP

```js
import { connect } from 'node:tls';

const socket = connect({
  host: 'example.com',
  port: 443,
  servername: 'example.com',
  rejectUnauthorized: true,
}, () => {
  socket.write('hello');
});
```

### 23.4 `node:dgram` — UDP

```js
import { createSocket } from 'node:dgram';

const socket = createSocket('udp4');

socket.on('message', (msg, rinfo) => {
  console.log(`${rinfo.address}:${rinfo.port} — ${msg}`);
});

socket.bind(41234);
socket.send('hello', 41234, '127.0.0.1');
```

### 23.5 DNS

```js
import { resolve4, resolve6, lookup, promises as dns } from 'node:dns';

// callback form
resolve4('example.com', (err, addresses) => { /* ... */ });

// promise form
const addresses = await dns.resolve4('example.com');

// the one you usually want — respects /etc/hosts and the OS resolver
const { address, family } = await dns.lookup('example.com');
```

> **`dns.lookup` vs `dns.resolve`.** `lookup` uses the operating system's
> resolver (so `/etc/hosts` works). `resolve` queries DNS servers directly.
> For connecting to a host, use `lookup`.

### 23.6 `dns.promises.Resolver`

```js
import { Resolver } from 'node:dns/promises';

const resolver = new Resolver();
resolver.setServers(['8.8.8.8', '1.1.1.1']);
const addresses = await resolver.resolve4('example.com');
```

### 23.7 IP address helpers

```js
import { isIP, isIPv4, isIPv6 } from 'node:net';

isIP('127.0.0.1');      // 4
isIPv4('127.0.0.1');    // true
isIPv6('::1');          // true
```

---

## 24. Email

### 24.1 `nodemailer`

Sending email needs a library — Node has no built-in SMTP client.

```bash
npm install nodemailer
```

### 24.2 Sending

```js
import nodemailer from 'nodemailer';

const transporter = nodemailer.createTransport({
  host: 'smtp.example.com',
  port: 587,
  secure: false,       // STARTTLS on 587
  auth: {
    user: process.env.SMTP_USER,
    pass: process.env.SMTP_PASS,
  },
});

const info = await transporter.sendMail({
  from: '"Example" <noreply@example.com>',
  to: 'user@example.com',
  subject: 'Welcome',
  text: 'Thanks for signing up!',
  html: '<p>Thanks for signing up!</p>',
});

console.log(info.messageId);
```

### 24.3 With OAuth2

```js
const transporter = nodemailer.createTransport({
  service: 'gmail',
  auth: {
    type: 'OAuth2',
    user: process.env.GMAIL_USER,
    clientId: process.env.GMAIL_CLIENT_ID,
    clientSecret: process.env.GMAIL_CLIENT_SECRET,
    refreshToken: process.env.GMAIL_REFRESH_TOKEN,
  },
});
```

### 24.4 Attachments

```js
await transporter.sendMail({
  from: 'noreply@example.com',
  to: 'user@example.com',
  subject: 'Your invoice',
  text: 'Attached.',
  attachments: [
    { filename: 'invoice.pdf', path: './invoice.pdf' },
    { filename: 'notes.txt', content: 'Some text', encoding: 'utf8' },
  ],
});
```

### 24.5 Templates

```js
await transporter.sendMail({
  from: 'noreply@example.com',
  to: 'user@example.com',
  subject: 'Welcome',
  html: await renderTemplate('welcome', { name: 'Ada' }),
});
```

### 24.6 Verifying the connection

```js
await transporter.verify();
```

Do this at startup — it turns a misconfigured SMTP server into a fast,
obvious failure rather than a mystery at 2am.

---

## 25. Promises in Node

### 25.1 The basics

```js
import { readFile } from 'node:fs/promises';

const contents = await readFile('file.txt', 'utf8');
```

### 25.2 `Promise.all`

```js
const [users, posts] = await Promise.all([fetchUsers(), fetchPosts()]);
```

All run concurrently. If **any** rejects, `Promise.all` rejects immediately
with that first error. The other operations are **not cancelled** — they keep
running and their results (or later rejections) are silently discarded. Pass
an `AbortSignal` if you need to stop them, and use `Promise.allSettled` when
you want partial results.

### 25.3 `Promise.allSettled`

```js
const results = await Promise.allSettled([fetchA(), fetchB(), fetchC()]);

for (const result of results) {
  if (result.status === 'fulfilled') {
    console.log(result.value);
  } else {
    console.error('Failed:', result.reason);
  }
}
```

### 25.4 `Promise.race` and `Promise.any`

```js
// the first to settle (fulfilled or rejected)
const first = await Promise.race([fetchA(), fetchB()]);

// the first to fulfil (ignores rejections)
const firstSuccess = await Promise.any([fetchA(), fetchB()]);
```

### 25.5 `Promise.any` rejects with `AggregateError`

```js
try {
  await Promise.any([fetchA(), fetchB()]);
} catch (error) {
  if (error instanceof AggregateError) {
    console.error('All failed:', error.errors);
  }
}
```

### 25.6 Timeouts without a third party

```js
function withTimeout(promise, ms, message = 'Operation timed out') {
  let timer;

  const timeout = new Promise((_, reject) => {
    timer = setTimeout(() => reject(new Error(message)), ms);
  });

  return Promise.race([promise, timeout]).finally(() => clearTimeout(timer));
}
```

### 25.7 `util.promisify`

```js
import { promisify } from 'node:util';
import { execFile } from 'node:child_process';

const execFileAsync = promisify(execFile);
const { stdout } = await execFileAsync('git', ['status']);
```

`promisify` assumes the standard `(err, value)` callback as the last argument.
Two things to know:

```js
import { promisify } from 'node:util';

// 1. Methods lose `this` — bind them first
const query = promisify(db.query.bind(db));

// 2. Functions with a non-standard callback can define their own promise
//    version under `promisify.custom`; promisify() returns it as-is
legacyApi[promisify.custom] = (input) =>
  new Promise((resolve) => legacyApi(input, (a, b) => resolve({ a, b })));
```

Most core modules already ship a promise API (`node:fs/promises`,
`node:timers/promises`, `node:dns/promises`) — prefer it over `promisify`.

### 25.8 `AbortController` with any promise

```js
const controller = new AbortController();
const signal = controller.signal;

const promise = someAsyncWork({ signal });

controller.abort();   // rejects the promise
```

---

## 26. Async Iteration

### 26.1 The protocol

Any object with a `Symbol.asyncIterator` method can be `for await`-ed.

```js
async function* numbersUpTo(limit) {
  for (let i = 1; i <= limit; i++) {
    yield i;
  }
}

for await (const n of numbersUpTo(3)) {
  console.log(n);   // 1, 2, 3
}
```

### 26.2 Consuming streams and generators uniformly

```js
for await (const chunk of createReadStream('file.txt')) {
  console.log(chunk.length);
}
```

The `for await` loop handles backpressure and cleanup.

### 26.3 Manual iteration

```js
const iterator = numbersUpTo(3)[Symbol.asyncIterator]();

const { value, done } = await iterator.next();
```

### 26.4 `yield*`

```js
async function* combined() {
  yield* numbersUpTo(3);
  yield* ['a', 'b'];
}
```

### 26.5 Async generators with a return value

```js
async function* paginate(fetchPage) {
  let page = 1;
  while (true) {
    const result = await fetchPage(page);
    if (result.items.length === 0) return result.total;
    yield* result.items;
    page++;
  }
}

let total;
for await (const item of paginate(fetchPage)) {
  // ...
}
```

### 26.6 `Readable.from` with an async generator

```js
import { Readable } from 'node:stream';

const stream = Readable.from(paginate(fetchPage));

for await (const item of stream) {
  console.log(item);
}
```

### 26.7 Symbol.asyncDispose

Node 24+ supports `await using` for async cleanup (in TypeScript 5.2+ it works on older runtimes via down-levelling):

```js
async function withResource() {
  await using resource = await acquireResource();
  // resource.release() is called automatically
}
```

> **`await using` requires Node 24 or newer.** On Node 22 this is a syntax
> error ("Unexpected identifier"), not a runtime error. It also needs a
> `Symbol.asyncDispose` polyfill on runtimes that lack it.

---

## 27. Cancellation with `AbortController`

### 27.1 The basics

```js
const controller = new AbortController();

setTimeout(() => controller.abort(), 1000);

try {
  const response = await fetch(url, { signal: controller.signal });
} catch (error) {
  if (error.name === 'AbortError') {
    console.log('Aborted');
  }
}
```

### 27.2 `AbortSignal.timeout`

```js
const signal = AbortSignal.timeout(5000);
```

### 27.3 Combining signals

```js
const timeoutSignal = AbortSignal.timeout(5000);
const userSignal = controller.signal;

const signal = AbortSignal.any([timeoutSignal, userSignal]);

await fetch(url, { signal });
```

`AbortSignal.any` aborts when **any** of the inputs aborts.

### 27.4 Aborting `fetch` and streams

```js
const response = await fetch(url, { signal });

for await (const chunk of response.body) {
  if (shouldStop) controller.abort();
}
```

### 27.5 `AbortSignal` in your own APIs

```js
async function query(sql, { signal } = {}) {
  const result = await db.query(sql, { signal });
  return result;
}
```

Pass the signal all the way down so the whole operation can be cancelled.

### 27.6 Cleaning up on abort

```js
const controller = new AbortController();

process.on('SIGTERM', () => controller.abort());

const res = await fetch(url, { signal: controller.signal });
```

---

## 28. Error Handling Patterns

### 28.1 Callback errors are first-class

```js
import { readFile } from 'node:fs';

readFile('file.txt', 'utf8', (err, data) => {
  if (err) {
    console.error('Failed:', err.message);
    return;
  }
  console.log(data);
});
```

### 28.2 Promises reject

```js
try {
  const data = await readFile('file.txt', 'utf8');
} catch (error) {
  if (error.code === 'ENOENT') {
    console.error('File not found');
  } else {
    throw error;
  }
}
```

### 28.3 Error codes

Node's system errors have a `code` property:

| Code | Meaning |
|---|---|
| `ENOENT` | No such file or directory |
| `EACCES` | Permission denied |
| `EEXIST` | File already exists |
| `EISDIR` | Is a directory |
| `ENOTDIR` | Not a directory |
| `EMFILE` | Too many open files |
| `ECONNREFUSED` | Connection refused |
| `ECONNRESET` | Connection reset by peer |
| `EADDRINUSE` | Address already in use |
| `ETIMEDOUT` | Connection timed out |

```js
function isNodeError(error) {
  return error instanceof Error && 'code' in error;
}
```

### 28.4 `cause` for error chains

```js
try {
  await doWork();
} catch (error) {
  throw new Error('Failed to process order', { cause: error });
}
```

The original error is preserved at `error.cause` — invaluable in logs.

### 28.5 Custom error classes

```js
export class HttpError extends Error {
  constructor(status, message, options) {
    super(message, options);
    this.name = 'HttpError';
    this.status = status;
  }
}

export class NotFoundError extends HttpError {
  constructor(resource) {
    super(404, `${resource} not found`);
    this.name = 'NotFoundError';
  }
}
```

### 28.6 `AggregateError` for multiple failures

`Promise.all` rejects with the **first** error only. `AggregateError` comes
from `Promise.any` (when every promise rejects), or you can build one
yourself from `Promise.allSettled`:

```js
const results = await Promise.allSettled([stepOne(), stepTwo()]);
const failures = results.filter((r) => r.status === 'rejected').map((r) => r.reason);

if (failures.length > 0) {
  throw new AggregateError(failures, `${failures.length} step(s) failed`);
}
```

### 28.7 The top-level handler

```js
process.on('uncaughtException', (error) => {
  logger.error({ error }, 'Uncaught exception');
  process.exit(1);
});

process.on('unhandledRejection', (reason) => {
  logger.error({ reason }, 'Unhandled rejection');
  process.exit(1);
});
```

### 28.8 Don't swallow errors

```js
// ❌ silent failure
try {
  await save();
} catch {}

// ✅ log, then handle
try {
  await save();
} catch (error) {
  logger.error({ error }, 'Save failed');
  showErrorToUser('Could not save. Please try again.');
}
```

### 28.9 Error boundaries for HTTP

```js
function errorHandler(err, req, res, next) {
  const status = err.status ?? 500;

  logger.error({ err, req: req.url }, 'Request failed');

  res.writeHead(status, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify({
    error: process.env.NODE_ENV === 'production'
      ? 'Internal server error'
      : err.message,
  }));
}
```

> Never leak stack traces or internal error messages to clients in
> production.

---

## 29. `AsyncLocalStorage`

### 29.1 What it does

`AsyncLocalStorage` keeps a value available across asynchronous calls, without
threading it through every function.

```js
import { AsyncLocalStorage } from 'node:async_hooks';

const storage = new AsyncLocalStorage();

storage.run({ requestId: 'abc-123' }, () => {
  setTimeout(() => {
    console.log(storage.getStore().requestId);   // 'abc-123'
  }, 100);
});
```

### 29.2 A request-id middleware

```js
import { randomUUID } from 'node:crypto';

function requestContext(req, res, next) {
  const requestId = req.headers['x-request-id'] ?? randomUUID();

  storage.run({ requestId }, () => {
    res.setHeader('X-Request-Id', requestId);
    next();
  });
}
```

Now every log line, deep in the call stack, can include the request id:

```js
function log(message) {
  const { requestId } = storage.getStore() ?? {};
  console.log(JSON.stringify({ level: 'info', message, requestId }));
}
```

### 29.3 `enterWith`

```js
storage.enterWith({ requestId });
```

Sets the store for the rest of the current synchronous execution and its
async continuations — but not for code that was already scheduled.

### 29.4 Why it is not a replacement for explicit parameters

`AsyncLocalStorage` is **implicit** state. It is excellent for cross-cutting
concerns (logging, tracing, request ids, transactions) and terrible for
business logic that needs to be visible in the signature.

Use explicit parameters for anything a reader would need to know about.

### 29.5 The `AsyncResource` API

```js
import { AsyncResource } from 'node:async_hooks';

const resource = new AsyncResource('my-operation');
resource.runInAsyncScope(() => {
  // ...
});
resource.emitDestroy();
```

### 29.6 `async_hooks` for diagnostics

```js
import { createHook } from 'node:async_hooks';
import { writeSync } from 'node:fs';

const hook = createHook({
  init(asyncId, type, triggerAsyncId) {
    // console.log is itself asynchronous — calling it here recurses forever.
    writeSync(1, `${type}(${asyncId}) triggered by ${triggerAsyncId}\n`);
  },
});

hook.enable();
```

`createHook` is a low-level, experimental API with a real performance cost,
and the Node docs discourage it. Reach for `AsyncLocalStorage` (context) or
`node:diagnostics_channel` (instrumentation) first; use raw hooks only for
short debugging sessions.

---

## 30. The Built-in Test Runner

### 30.1 The zero-dependency baseline

Node ships a test runner and an assertion library. A small project needs
neither Jest nor Vitest.

```js
// math.test.js
import { describe, it } from 'node:test';
import assert from 'node:assert/strict';

describe('add', () => {
  it('sums two numbers', () => {
    assert.equal(1 + 2, 3);
  });
});
```

```bash
node --test
```

### 30.2 Discovery

`node --test` with no arguments finds files matching:

```
**/*.test.{cjs,mjs,js,cts,mts,ts}
**/*-test.{cjs,mjs,js,cts,mts,ts}
**/*_test.{cjs,mjs,js,cts,mts,ts}
**/test-*.{cjs,mjs,js,cts,mts,ts}
**/test.{cjs,mjs,js,cts,mts,ts}
**/test/**/*.{cjs,mjs,js,cts,mts,ts}
```

You can also pass explicit globs:

```bash
node --test "src/**/*.test.js"
```

### 30.3 The API

```js
import { describe, it, before, after, beforeEach, afterEach, mock } from 'node:test';
```

| Function | Purpose |
|---|---|
| `describe(name, fn)` | A suite |
| `it(name, fn)` / `test(name, fn)` | A test |
| `it.skip` / `describe.skip` | Skip |
| `it.todo(name)` | A placeholder |
| `before(fn)` | Once before the suite |
| `after(fn)` | Once after the suite |
| `beforeEach(fn)` | Before each test |
| `afterEach(fn)` | After each test |
| `mock.fn()` | A spy |
| `mock.method(obj, name)` | Replace a method |
| `mock.timers` | Fake timers |

### 30.4 `assert/strict` vs `assert`

```js
import assert from 'node:assert/strict';

assert.equal(1, 1);       // strict: uses ===
assert.strictEqual(1, 1);  // same thing
assert.notEqual(1, 2);
assert.deepEqual({ a: 1 }, { a: 1 });
assert.deepStrictEqual({ a: 1 }, { a: 1 });
assert.ok(value);
assert.throws(() => { throw new Error('x'); });
await assert.rejects(asyncFn);    // returns a promise — forget the await and the test passes vacuously
assert.match('hello', /ell/);
assert.throws(() => JSON.parse('{'), SyntaxError);
```

`assert/strict` is the modern default — its `equal` is `strictEqual`.

### 30.5 Async tests

```js
it('fetches a user', async () => {
  const user = await fetchUser('1');
  assert.equal(user.name, 'Ada');
});
```

### 30.6 Subtests

```js
it('has subtests', async (t) => {
  await t.test('first', () => {
    assert.ok(true);
  });

  await t.test('second', async () => {
    assert.ok(true);
  });
});
```

### 30.7 Mocking

```js
import { mock } from 'node:test';

test('calls the function', () => {
  const fn = mock.fn();
  fn('hello');

  assert.equal(fn.mock.callCount(), 1);
  assert.deepEqual(fn.mock.calls[0].arguments, ['hello']);
});
```

```js
// replacing a method
const original = obj.method;
obj.method = mock.fn();
obj.method();
assert.equal(obj.method.mock.callCount(), 1);
obj.method = original;
```

### 30.8 Fake timers

```js
import { mock } from 'node:test';

test('times out', async (t) => {
  t.mock.timers.enable({ apis: ['setTimeout'] });

  const fn = mock.fn();
  setTimeout(fn, 1000);

  t.mock.timers.tick(1000);
  assert.equal(fn.mock.callCount(), 1);
});
```

### 30.9 Snapshots

```js
import { test } from 'node:test';

test('renders the greeting', (t) => {
  t.assert.snapshot(renderGreeting('Ada'));
});
```

```bash
node --test --test-update-snapshots   # write or refresh the .snapshot files
node --test                           # compare against them
```

Snapshot testing is stable in Node 23.4+.

### 30.10 Running a single test

```bash
node --test --test-name-pattern="sums two numbers"
node --test --test-only
```

### 30.11 Coverage

```bash
node --test --experimental-test-coverage
```

> Coverage is still **experimental** in every release line. Treat it as
> informational, not as a CI gate.

### 30.12 Watch mode

```bash
node --test --watch
```

> Watch mode is also still **experimental**.

### 30.13 Test isolation

`node --test` runs each test file in its **own process**, so one file cannot
pollute another's globals.

### 30.14 Stability summary

| Feature | Status |
|---|---|
| Runner core (`node --test`) | Stable (since v20) |
| Snapshot testing | Stable (since v23.4) |
| Fake timers (`mock.timers`) | Stable (since v23.1) |
| TypeScript test files | Stable type stripping (since v24.12) |
| Coverage | Experimental |
| Watch mode | Experimental |
| Module mocking (`mock.module`) | Early development |
| Test tags (v26.2+, `--experimental-test-tag-filter`) | Early development |

### 30.15 When to use something else

| Need | Use |
|---|---|
| Unit and integration tests | `node:test` — zero dependencies |
| Browser testing | Playwright |
| Snapshot-heavy UI / component tests | Vitest (or Jest) |
| Coverage gates | `c8`, or Vitest with its V8 coverage provider |

---

## 31. TypeScript in Node

### 31.1 Running TypeScript directly

Node can run `.ts` files with no build step.

```bash
node app.ts
```

This works because of **type stripping**: Node parses the file, replaces type
annotations with whitespace, and runs the resulting JavaScript. There is **no
type checking** and **no transformation**.

```ts
// app.ts
function greet(name: string): string {
  return `Hello, ${name}`;
}

console.log(greet('Ada'));
```

```js
// what actually runs
function greet(name         ) {
  return `Hello, ${name}`;
}
```

Type stripping is stable since Node 24.12 and enabled by default since
Node 22.18 / 23.6.

### 31.2 The recommended `tsconfig.json`

```jsonc
{
  "compilerOptions": {
    "target": "esnext",
    "module": "nodenext",
    "moduleResolution": "nodenext",
    "rewriteRelativeImportExtensions": true,
    "erasableSyntaxOnly": true,
    "verbatimModuleSyntax": true,
    "noEmit": true,
    "strict": true,
    "skipLibCheck": true
  },
  "include": ["src"]
}
```

- **`erasableSyntaxOnly`** — makes `tsc` flag anything Node cannot strip.
- **`verbatimModuleSyntax`** — forces `import type` for type-only imports.
- **`rewriteRelativeImportExtensions`** — lets you write `./foo.ts` in imports, and rewrites them to `./foo.js` when `tsc` emits.

Node does not read `tsconfig.json`: `paths` aliases are ignored (use `#`-prefixed [subpath imports](https://nodejs.org/api/packages.html#subpath-imports) in `package.json`), and `.tsx` files are not supported.

### 31.3 What type stripping cannot do

TypeScript features that need code generation are rejected:

```ts
enum Color { Red, Green }        // ❌ emits a runtime object
namespace N { export let x = 1 } // ❌ runtime namespace
class C { constructor(private id: string) {} }  // ❌ parameter property
```

`erasableSyntaxOnly: true` catches these in your editor before Node does.

### 31.4 Type-only imports

```ts
import type { User } from './types.ts';              // ✅ erased
import { createUser, type UserInput } from './api.ts'; // ✅ mixed
import { User } from './types.ts';                    // ❌ treated as a value import
```

Without `type`, Node tries to import `User` at runtime and fails.

> The `node:` prefix and `.ts` extensions are both required in Node ESM.
> `import './types.js'` will not resolve to `types.ts`.

### 31.5 Keep `tsc` in the loop

Running `.ts` files does **not** type-check them. Node happily runs code with
type errors.

```bash
tsc --noEmit    # in CI
```

Add it to your `test` script:

```jsonc
{
  "scripts": {
    "typecheck": "tsc --noEmit",
    "test": "node --test",
    "ci": "npm run typecheck && npm test"
  }
}
```

### 31.6 When you need full TypeScript

If you use enums, namespaces, parameter properties, or legacy
(`experimentalDecorators`) decorators, Node cannot simply erase the types.
Use a transformer:

```bash
npm i -D tsx
node --import tsx app.ts
```

> Node 22–25 offered `--experimental-transform-types` for this. The flag was
> **removed in Node 26** — use `tsx`, or compile with `tsc` first.

Deno and Bun transform by default.

### 31.7 `tsc` for a real build

```jsonc
// tsconfig.build.json
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "noEmit": false,
    "outDir": "dist",
    "rootDir": "src",
    "sourceMap": true,
    "declaration": true
    // keep rewriteRelativeImportExtensions on: it turns './foo.ts' into
    // './foo.js' in the emitted files
  },
  "include": ["src"]
}
```

```bash
tsc -p tsconfig.build.json
```

### 31.8 Typing Node built-ins

```bash
npm i -D @types/node
```

```jsonc
{
  "compilerOptions": {
    "types": ["node"]
  }
}
```

### 31.9 Node 22+ can `require()` ESM

```js
// from CommonJS
const { readFile } = require('node:fs/promises');
const someModule = require('./esm-module.js');   // sync ESM, Node 22+
```

Only synchronous ESM can be required — if the ESM module has top-level
`await`, it cannot.

---

## 32. Debugging

### 32.1 The inspector

```bash
node --inspect server.js         # start with the inspector on 127.0.0.1:9229
node --inspect-brk server.js     # break before the first line
node --inspect=0.0.0.0 server.js # all interfaces — ⚠️ anyone who can reach the port can run code; only inside a trusted network or container
```

Then open `chrome://inspect` in Chrome and click **inspect**.

### 32.2 Attaching to a running process

```bash
kill -USR1 "$PID"      # start the inspector on a running process
```

### 32.3 `node:inspector` in code

```js
import { Session } from 'node:inspector/promises';

const session = new Session();
session.connect();

await session.post('Debugger.enable');
await session.post('Debugger.pause');
```

### 32.4 `console` methods

```js
console.log('a', 1, { b: 2 });
console.error('failed');
console.warn('careful');
console.info('info');
console.debug('debug');

console.table([{ name: 'a', n: 1 }, { name: 'b', n: 2 }]);
console.time('work');
doWork();
console.timeEnd('work');

console.group('Group');
console.log('inside');
console.groupEnd();

console.assert(value > 0, 'value must be positive');
```

### 32.5 `util.inspect` options

```js
import { inspect } from 'node:util';

console.log(inspect(bigObject, { depth: 4, colors: true, maxArrayLength: 10 }));
```

### 32.6 `DEBUG` and `NODE_DEBUG`

Two different conventions, often confused:

```bash
DEBUG=express:* node server.js        # third-party libraries using the `debug` package
NODE_DEBUG=http,net node server.js    # Node's own core modules (see §32.8)
```

`DEBUG` is a convention of the `debug` npm package (Express, Socket.IO and
many others use it). Node core ignores it and reads `NODE_DEBUG` instead.

### 32.7 Writing to stderr

Keep stdout for data and stderr for diagnostics:

```js
process.stderr.write(`[${new Date().toISOString()}] message\n`);
```

### 32.8 `--trace-warnings`

```bash
node --trace-warnings server.js
```

Shows the stack for each warning.

### 32.9 `NODE_DEBUG`

```bash
NODE_DEBUG=http,net,tls node server.js
```

Very verbose internal logging — useful when you need to see what Node is
actually doing.

### 32.10 `--watch` for development

```bash
node --watch src/server.js
node --watch-path=./src node src/server.js
```

---

## 33. Profiling and Performance

### 33.1 `perf_hooks`

```js
import { performance } from 'node:perf_hooks';

const start = performance.now();
doWork();
const elapsed = performance.now() - start;
```

### 33.2 Measuring a function

```js
import { performance } from 'node:perf_hooks';

function measure(name, fn) {
  const start = performance.now();
  const result = fn();
  console.log(`${name}: ${(performance.now() - start).toFixed(2)}ms`);
  return result;
}
```

### 33.3 The V8 CPU profiler

```bash
node --cpu-prof app.js         # writes a .cpuprofile file
node --cpu-prof-dir=./profiles app.js
```

Load the profile in Chrome DevTools → Performance, or in the VS Code
`vscode-js-profile` extension.

### 33.4 The heap profiler

```bash
node --heap-prof app.js
node --heap-prof-dir=./profiles app.js
```

### 33.5 `--trace-event-categories`

```bash
node --trace-event-categories node.async_hooks,node.promises,v8 app.js
```

Produces a trace file you can load in Chrome DevTools.

### 33.6 `perf_hooks` monitors

```js
import { PerformanceObserver, constants } from 'node:perf_hooks';

const observer = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    console.log(entry.name, entry.duration);
  }
});

observer.observe({ entryTypes: ['measure', 'function'] });
```

### 33.7 Event loop latency

```js
import { monitorEventLoopDelay } from 'node:perf_hooks';

const h = monitorEventLoopDelay({ resolution: 20 });
h.enable();

setInterval(() => {
  console.log('mean lag (ms):', (h.mean / 1e6).toFixed(2));
  console.log('p99 lag (ms):', (h.percentile(99) / 1e6).toFixed(2));
}, 1000);
```

This is the single best metric for a Node service: **how late is the event
loop?** A healthy server is under 10 ms.

### 33.8 `autocannon` for load testing

```bash
npx autocannon -c 100 -d 10 http://localhost:3000
```

### 33.9 Optimisation checklist

1. **Profile first.** Do not guess.
2. **Check event loop lag.** If it is high, something is blocking.
3. **Look for synchronous I/O.** `readFileSync`, `execSync`, and JSON parsing of
   huge payloads all block.
4. **Move CPU work to workers.**
5. **Reuse connections.** Use an agent with keep-alive.
6. **Cache what you can.** With a TTL and a bounded size.
7. **Stream large payloads** instead of buffering them.

---

## 34. The Permission Model

### 34.1 What it is

Node's permission model restricts what a process can do — which files it can
read, which network hosts it can reach, which child processes it can spawn.

```bash
node --permission --allow-fs-read=./data app.js
```

The flag was added in Node 20 and became **stable** in Node 22.13 / 23.5.

### 34.2 Flags

| Flag | Allows |
|---|---|
| `--allow-fs-read=<path>` | Reading files |
| `--allow-fs-write=<path>` | Writing files |
| `--allow-child-process` | Spawning child processes |
| `--allow-worker` | Creating workers |
| `--allow-addons` | Loading native addons |
| `--allow-wasi` | Using WASI |
| `--allow-ffi` | Using the experimental `node:ffi` module (also needs `--experimental-ffi`) |
| `--allow-net` | Any network access. It is **all or nothing** — there is no per-host allow-list |

File-system paths accept wildcards, and comma-separated lists:

```bash
node --permission \
  --allow-fs-read=/home/test/*,/home/.gitignore \
  --allow-fs-write=/tmp/ \
  app.js
```

### 34.3 Runtime checks

When `--permission` is enabled, a `permission` property is added to `process`:

```js
if (process.permission.has('fs.write', '/etc/passwd')) {
  // ...
}

process.permission.has('fs.read');                 // is any read allowed?
process.permission.has('fs.read', process.cwd());  // is this path readable?
```

A process can also give permissions up. `process.permission.drop()` is
irreversible — a good way to read your configuration and then lock the
process down:

```js
const config = JSON.parse(readFileSync('/etc/app/config.json', 'utf8'));
process.permission.drop('fs.read');   // no more file reads from here on
```

> There is **no `node:permission` module** — the API lives on `process`, and
> `process.permission` is `undefined` unless the process was started with
> `--permission`.

### 34.4 `--permission-audit`

`--permission-audit` performs the permission checks but **logs** violations
instead of denying access — useful for discovering what a script actually
needs before you lock it down.

```bash
node --permission-audit app.js
```

It is a recent addition, so check `node --help` on your version. Violations are published through the
`node:diagnostics_channel` module.

### 34.5 The constraints

The permission model is a **seat belt**, not a sandbox:

- A child process starts **without** the restrictions unless you pass the
  flags to it (and spawning needs `--allow-child-process` in the first place).
  Worker threads inherit the parent's permissions by default.
- It does **not** restrict file descriptors that were already open, and
  `node:sqlite` needs care.
- `--env-file` and similar startup flags read files before the model is
  initialised, so they are not subject to it.
- Symbolic links are followed even when they point outside the allowed paths.
- It is **not a defence against malicious code**: code that is determined to
  escape can.

### 34.6 Where it helps

- Reducing the blast radius of a bug or a compromised dependency in code you
  otherwise trust.
- Locking down a CLI or build script that should only touch one directory.
- Proving (with `--permission-audit`) what a script really needs.

For genuinely **untrusted** code, use OS-level isolation — a container, a VM,
or a separate low-privilege user — not the permission model alone.

---

## 35. `node:sqlite`

### 35.1 The built-in module

Node ships a SQLite binding. No native compilation, no `better-sqlite3` build
step.

```js
import { DatabaseSync } from 'node:sqlite';

const db = new DatabaseSync('app.db');

db.exec('CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY, name TEXT)');

const insert = db.prepare('INSERT INTO users (name) VALUES (?)');
insert.run('Ada');

const rows = db.prepare('SELECT * FROM users').all();
console.log(rows);
```

> `node:sqlite` is available in Node 22.5+ and is still marked experimental in
> some lines. Check the release notes for your target version.

### 35.2 Parameters

Always use parameters — never string-concatenate values into SQL.

```js
const statement = db.prepare('SELECT * FROM users WHERE name = ?');
const row = statement.get('Ada');
const rows = statement.all('Ada');     // bound parameters are per call

const named = db.prepare('SELECT * FROM users WHERE name = :name');
named.get({ name: 'Ada' });
```

### 35.3 Transactions

```js
db.exec('BEGIN');
try {
  db.prepare('INSERT INTO users (name) VALUES (?)').run('Ada');
  db.prepare('INSERT INTO users (name) VALUES (?)').run('Grace');
  db.exec('COMMIT');
} catch (error) {
  db.exec('ROLLBACK');
  throw error;
}
```

### 35.4 Prepared statements are reused

```js
const insert = db.prepare('INSERT INTO users (name) VALUES (?)');

for (const name of names) {
  insert.run(name);
}
```

### 35.5 `BigInt` results

By default SQLite `INTEGER` columns are read as JavaScript **numbers**, and a
value beyond `Number.MAX_SAFE_INTEGER` throws rather than silently losing
precision. Opt in to `BigInt` when you store 64-bit integers:

```js
const statement = db.prepare('SELECT id FROM users');
console.log(typeof statement.get().id);   // 'number'

statement.setReadBigInts(true);
console.log(typeof statement.get().id);   // 'bigint'

// or for every statement on the connection
const db64 = new DatabaseSync('app.db', { readBigInts: true });
```

### 35.6 In-memory databases

```js
const db = new DatabaseSync(':memory:');
```

Perfect for tests.

### 35.7 When to use it

- A single-process app that needs local persistence.
- A CLI tool with a cache.
- Tests that want a real database with no setup.
- An Electron-style local-first app.

For a multi-process server, use Postgres or another client/server database.

---

## 36. Security

### 36.1 Input validation

Validate everything that crosses a trust boundary.

```js
import { z } from 'zod';

const CreateUser = z.object({
  name: z.string().min(1).max(100),
  email: z.string().email(),
  age: z.number().int().min(0).max(150),
});

function handleCreateUser(req, res) {
  const result = CreateUser.safeParse(req.body);

  if (!result.success) {
    res.writeHead(400, { 'Content-Type': 'application/json' });
    res.end(JSON.stringify({ error: result.error.issues }));
    return;
  }

  // result.data is now typed as { name: string; email: string; age: number }
  res.writeHead(201, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify(result.data));
}
```

### 36.2 Path traversal

```js
function resolveWithinRoot(rootDir, requestPath) {
  // ❌ vulnerable: path.join('/srv/public', '../../etc/passwd') escapes the root
  // const filePath = path.join(rootDir, requestPath);

  let decoded;
  try {
    decoded = decodeURIComponent(requestPath);   // '%2e%2e%2f' → '../'
  } catch {
    return null;                                 // malformed escape sequence
  }
  if (decoded.includes('\0')) return null;       // null bytes

  // ✅ resolve to an absolute path, then verify it is still inside the root
  const root = path.resolve(rootDir);
  const filePath = path.resolve(root, '.' + path.sep + decoded);

  if (filePath !== root && !filePath.startsWith(root + path.sep)) {
    return null;   // the path escapes the root
  }

  return filePath;
}
```

Stripping `../` with a regex is not enough — always resolve, then compare
against the root. If the directory may contain symlinks, compare
`fs.realpath()` results instead.

### 36.3 SQL injection

Always use parameters:

```js
// ❌
db.exec(`SELECT * FROM users WHERE name = '${name}'`);

// ✅
db.prepare('SELECT * FROM users WHERE name = ?').get(name);
```

### 36.4 Command injection

```js
// ❌ user input reaches a shell
exec(`convert ${file} out.png`);

// ✅ pass arguments as an array, no shell
execFile('convert', [file, 'out.png']);
```

### 36.5 Prototype pollution

```js
function safeMerge(target, source) {
  for (const [key, value] of Object.entries(source)) {
    if (key === '__proto__' || key === 'constructor' || key === 'prototype') continue;
    if (value && typeof value === 'object') {
      target[key] = safeMerge(target[key] ?? {}, value);
    } else {
      target[key] = value;
    }
  }
  return target;
}
```

Or use `Object.create(null)` for dictionary-like objects, and `Map` when you
can.

### 36.6 Denial of service

- Limit request body size (§20.5).
- Set timeouts on every request and every upstream call.
- Rate-limit by IP or API key.
- Set `server.maxHeadersCount` and `maxRequestsPerSocket`.

```js
server.maxHeadersCount = 100;
server.maxRequestsPerSocket = 1000;
```

### 36.7 `helmet` for HTTP headers (Express)

```bash
npm install helmet
```

```js
import helmet from 'helmet';

app.use(helmet());
```

### 36.8 CORS

```js
app.use((req, res, next) => {
  res.setHeader('Access-Control-Allow-Origin', 'https://example.com');
  res.setHeader('Access-Control-Allow-Methods', 'GET,POST,OPTIONS');
  res.setHeader('Access-Control-Allow-Headers', 'Content-Type,Authorization');
  if (req.method === 'OPTIONS') {
    res.writeHead(204).end();
    return;
  }
  next();
});
```

Never combine `Access-Control-Allow-Origin: *` with credentials.

### 36.9 Secrets

- Never commit `.env` files.
- Use a secret manager (AWS Secrets Manager, Vault, 1Password).
- Rotate secrets.
- Do not log secrets — redact them.

### 36.10 Dependency security

```bash
npm audit
npm audit fix
npm ci          # exact versions from the lockfile in CI
```

Use `npm ci`, not `npm install`, in CI — it guarantees the lockfile is
respected.

### 36.11 `crypto` for randomness and hashing

```js
import { randomBytes, randomUUID, createHash, timingSafeEqual } from 'node:crypto';

randomUUID();                        // a v4 UUID
randomBytes(32).toString('hex');     // 32 random bytes

createHash('sha256').update('input').digest('hex');
```

For password hashing, use `scrypt` or `argon2` — **not** a plain hash:

```js
import { scrypt, randomBytes, timingSafeEqual } from 'node:crypto';
import { promisify } from 'node:util';

const scryptAsync = promisify(scrypt);   // scryptSync blocks the event loop for ~100 ms

const salt = randomBytes(16);
const hash = await scryptAsync(password, salt, 64);   // store salt + hash

// later: verify
const candidate = await scryptAsync(attempt, salt, 64);
const ok = timingSafeEqual(candidate, hash);
```

### 36.12 TLS

```js
import { createServer } from 'node:https';

const server = createServer(
  {
    key: readFileSync(process.env.TLS_KEY_PATH, 'utf8'),
    cert: readFileSync(process.env.TLS_CERT_PATH, 'utf8'),
    minVersion: 'TLSv1.2',
  },
  handler,
);
```

---

## 37. Common Errors

### 37.1 `ERR_MODULE_NOT_FOUND`

```
Error [ERR_MODULE_NOT_FOUND]: Cannot find module '/app/helper.js'
```

ESM does not guess extensions or directory indexes. Add the full path:

```js
import { helper } from './helper.js';
```

### 37.2 `ERR_REQUIRE_ESM` and `ERR_REQUIRE_ASYNC_MODULE`

```
Error [ERR_REQUIRE_ESM]: require() of ES Module ... not supported
```

You are requiring an ES module from CommonJS on an **older** Node. Since
Node 22.12, `require()` can load ES modules, so upgrading usually fixes it.
The one remaining failure is a module (or one of its dependencies) that uses
top-level `await`:

```
Error [ERR_REQUIRE_ASYNC_MODULE]: require() cannot be used on an ESM graph with top-level await
```

In that case convert the caller to ESM, or load it with dynamic `import()`.

### 37.3 `ERR_UNKNOWN_FILE_EXTENSION` (`.ts` files)

```
Error [ERR_UNKNOWN_FILE_EXTENSION]: Unknown file extension ".ts"
```

Your Node version does not support type stripping, or `--experimental-strip-types`
is off. Node 22.18+ has it on by default.

### 37.4 `EADDRINUSE`

```
Error: listen EADDRINUSE: address already in use :::3000
```

```bash
lsof -i :3000          # macOS / Linux
ss -lptn 'sport = :3000'
```

Or let the OS pick a free port:

```js
server.listen(0, () => {
  console.log(`Listening on ${server.address().port}`);
});
```

### 37.5 `ECONNREFUSED`

The other end is not listening — wrong port, the service is down, or a
firewall is blocking it.

### 37.6 `EMFILE` — too many open files

```js
import { open } from 'node:fs/promises';

const handle = await open('file.txt');
// ... use it ...
await handle.close();     // always close
```

Also check the process limit:

```bash
ulimit -n
```

### 37.7 `ENOTFOUND`

DNS failed. Check the hostname, the DNS configuration, and the network.

### 37.8 `EPIPE` — broken pipe

The client disconnected before you finished writing.

```js
process.stdout.on('error', (error) => {
  if (error.code === 'EPIPE') process.exit(0);
});
```

### 37.9 `UnhandledPromiseRejectionWarning`

An async function rejected and nothing caught it. In modern Node this
**crashes the process** by default. Fix it:

```js
try {
  await riskyThing();
} catch (error) {
  logger.error(error);
}
```

### 37.10 `Maximum call stack size exceeded`

Infinite recursion.

```js
// ❌
function brokenFact(n) {
  return n * brokenFact(n - 1);   // no base case
}

// ✅
function fact(n) {
  if (n <= 1) return 1;
  return n * fact(n - 1);
}
```

### 37.11 `Cannot read properties of undefined`

Almost always `undefined` from an optional chain, a missing object, or a
destructuring of a missing property.

```js
const value = obj?.deep?.value ?? 'default';
```

### 37.12 `ERR_OUT_OF_RANGE`

A `Buffer` index or a typed-array index was out of bounds.

### 37.13 `EISDIR` — reading a directory as a file

```js
const info = await stat(path);
if (!info.isFile()) throw new Error('Not a file');
```

---

## 38. Anti-Patterns

### 38.1 The callback pyramid

```js
// ❌
fs.readFile('a.txt', (err, a) => {
  fs.readFile('b.txt', (err, b) => {
    fs.writeFile('c.txt', a + b, (err) => {
      console.log(err);
    });
  });
});
```

```js
// ✅
const a = await readFile('a.txt');
const b = await readFile('b.txt');
await writeFile('c.txt', a + b);
```

### 38.2 Synchronous I/O in a request handler

```js
// ❌ blocks the whole server
app.get('/config', (req, res) => {
  const config = JSON.parse(readFileSync('config.json', 'utf8'));
  res.json(config);
});
```

### 38.3 Mixing `await` and callbacks

```js
// ❌ the callback fires after the response is sent
app.get('/user', async (req, res) => {
  const user = await getUser(id);
  res.json(user);
  callback();   // wrong
});
```

### 38.4 Swallowing errors

```js
// ❌ silent failure
try {
  await save();
} catch {}
```

### 38.5 `process.exit()` in a server

```js
// ❌ kills in-flight requests
if (!config.ok) process.exit(1);
```

```js
// ✅
if (!config.ok) {
  logger.error('Bad config');
  process.exitCode = 1;
  server.close();
}
```

### 38.6 Reading the whole body into memory

```js
// ❌ a 2 GB upload exhausts your heap
const chunks = [];
for await (const chunk of req) chunks.push(chunk);
const body = Buffer.concat(chunks);
```

Stream it, and enforce a size limit.

### 38.7 A global mutable config object

```js
// ❌ hidden state, hard to test
global.config = {};
```

```js
// ✅ explicit, injectable
export function createApp(config) { /* ... */ }
```

### 38.8 `process.env` scattered everywhere

Read it once at startup, validate it, and pass it around.

### 38.9 Not handling `SIGTERM`

Containers stop with `SIGTERM`. Without a handler, Node is killed mid-request.

### 38.10 An unbounded cache

```js
// ❌ memory grows forever
const cache = new Map();

function get(key) {
  if (!cache.has(key)) cache.set(key, compute(key));
  return cache.get(key);
}
```

Use an LRU with a maximum size, or a TTL.

### 38.11 Blocking the event loop in a hot path

```js
// ❌ JSON.parse of a huge payload, on every request
const payload = JSON.parse(await readFile('huge.json', 'utf8'));
```

Parse once at startup, cache the result, or move it to a worker.

### 38.12 Running the server and the worker in one process

If the worker crashes, the server goes down with it. Run them as separate
processes, supervised separately.

---

## 39. The Cheat Sheet

### 39.1 Built-in modules

```js
import fs from 'node:fs';
import { readFile } from 'node:fs/promises';
import path from 'node:path';
import { fileURLToPath } from 'node:url';
import { createServer } from 'node:http';
import { createHash, randomUUID } from 'node:crypto';
import { Worker } from 'node:worker_threads';
import { spawn } from 'node:child_process';
import { EventEmitter } from 'node:events';
import { pipeline } from 'node:stream/promises';
import { AsyncLocalStorage } from 'node:async_hooks';
import { describe, it } from 'node:test';
import assert from 'node:assert/strict';
```

### 39.2 Core globals

| Global | What it is |
|---|---|
| `process` | The current process |
| `Buffer` | Binary data |
| `console` | Logging |
| `fetch` | HTTP client (Undici) |
| `URL`, `URLSearchParams` | URL handling |
| `TextEncoder`, `TextDecoder` | UTF-8 conversion |
| `structuredClone` | Deep clone |
| `queueMicrotask` | Schedule a microtask |
| `setImmediate` | Check-phase callback |
| `performance` | High-resolution timing |
| `WebSocket` | WebSocket client (Node 22+) |
| `crypto` | The WebCrypto global |

### 39.3 The `process` object

```js
process.argv;          process.env;
process.cwd();         process.platform;
process.arch;          process.pid;
process.uptime();      process.memoryUsage();
process.hrtime.bigint();
process.exitCode = 1;
```

### 39.4 Timers

```js
import { setTimeout as sleep } from 'node:timers/promises';

await sleep(1000);
await setTimeout(1000, 'value');
```

### 39.5 Streams cheat sheet

```js
import { pipeline } from 'node:stream/promises';
import { Readable, Writable, Transform } from 'node:stream';

await pipeline(source, transform, destination);

for await (const chunk of source) { /* ... */ }
```

### 39.6 Reading and writing files

```js
import { readFile, writeFile, readdir, stat, mkdir, rm } from 'node:fs/promises';

const text = await readFile('a.txt', 'utf8');
await writeFile('b.txt', text);
```

### 39.7 HTTP server skeleton

```js
import { createServer } from 'node:http';

const server = createServer(async (req, res) => {
  res.writeHead(200, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify({ ok: true }));
});

server.listen(3000);
```

### 39.8 `fetch` with a timeout

```js
const response = await fetch(url, { signal: AbortSignal.timeout(5000) });
if (!response.ok) throw new Error(`HTTP ${response.status}`);
const data = await response.json();
```

### 39.9 Error codes cheat sheet

| Code | Meaning |
|---|---|
| `ENOENT` | Not found |
| `EACCES` | Permission denied |
| `EEXIST` | Already exists |
| `EISDIR` | Is a directory |
| `EMFILE` | Too many open files |
| `ECONNREFUSED` | Connection refused |
| `ECONNRESET` | Connection reset |
| `EADDRINUSE` | Port in use |
| `ETIMEDOUT` | Timed out |

### 39.10 Running TypeScript

```bash
node app.ts              # type stripping (stable in Node 24.12+)
node --test              # the built-in test runner
tsc --noEmit             # type checking in CI
```

### 39.11 Version-gated features

| Feature | Minimum |
|---|---|
| ESM `import` | 12+ |
| `node:` prefix | 14.18+ / 16+ |
| `fetch` | 18+ |
| `node:test` | 18+ (stable 20) |
| `--env-file` | 20.6+ |
| `import.meta.dirname` | 20.11+ |
| `node:sqlite` | 22.5+ |
| `require(esm)` | 22.12+ |
| Type stripping (default) | 22.18+ / 23.6+ |
| `WebSocket` global | 22+ |
| `node:stream/iter` (experimental, flagged) | 25.9+ |
| `await using` | 24+ |
| `Temporal` global | 26+ |
| `fs.glob` | 22+ |
| `AbortSignal.any` | 20.3+ |
| `mock.timers` (stable) | 23.1+ |
| Snapshots (stable) | 23.4+ |

---

## 40. Further Reading

### Official

- [Node.js documentation](https://nodejs.org/docs/latest/api/)
- [Node.js releases](https://nodejs.org/en/about/previous-releases/) — the release schedule and LTS dates.
- [Introduction to Node.js](https://nodejs.org/en/learn/getting-started/introduction-to-nodejs) — the official getting-started guide.
- [Learn Node.js](https://nodejs.org/en/learn) — the official tutorials.
- [Node.js Best Practices](https://github.com/goldbergyoni/nodebestpractices) — a large, well-maintained community list.
- [Node.js Security Best Practices](https://nodejs.org/en/learn/getting-started/security-best-practices)

### Modules

- [Undici](https://undici.nodejs.org) — the `fetch` implementation.
- [nodejs/node-abi](https://github.com/nodejs/node-abi) — native addon ABI versions.
- [npm documentation](https://docs.npmjs.com/)

### Tooling

- [pnpm](https://pnpm.io) — fast, strict package manager.
- [corepack](https://github.com/nodejs/corepack) — pin your package manager (a separate install from Node 25).
- [tsx](https://tsx.is) — run TypeScript with full transformation.
- [c8](https://github.com/bcoe/c8) — coverage via V8.
- [Autocannon](https://github.com/mcollina/autocannon) — HTTP load testing.

### Testing

- [node:test documentation](https://nodejs.org/api/test.html)
- [Playwright](https://playwright.dev) — browser and end-to-end testing.

---

## Appendix A: Project Structure

```
my-service/
├── package.json
├── tsconfig.json
├── .env
├── .env.example
├── .gitignore
├── Dockerfile
├── src/
│   ├── index.ts          ← the entry point
│   ├── config.ts         ← validated environment
│   ├── server.ts         ← creates the HTTP server
│   ├── router.ts
│   ├── middleware/
│   │   ├── request-id.ts
│   │   ├── logger.ts
│   │   └── error-handler.ts
│   ├── routes/
│   │   ├── health.ts
│   │   ├── users.ts
│   │   └── posts.ts
│   ├── services/         ← business logic
│   ├── repositories/     ← data access
│   ├── lib/              ← db, logger, http client
│   └── types.ts
├── test/
│   ├── unit/
│   ├── integration/
│   └── helpers/
├── scripts/
└── tools/
```

### `src/config.ts`

```ts
export interface Config {
  readonly nodeEnv: 'development' | 'test' | 'production';
  readonly port: number;
  readonly host: string;
  readonly databaseUrl: string;
  readonly logLevel: 'debug' | 'info' | 'warn' | 'error';
}

function readConfig(env: NodeJS.ProcessEnv = process.env): Config {
  const required = (key: string): string => {
    const value = env[key];
    if (!value) throw new Error(`Missing required environment variable: ${key}`);
    return value;
  };

  return {
    nodeEnv: (env.NODE_ENV ?? 'development') as Config['nodeEnv'],
    port: Number(env.PORT ?? 3000),
    host: env.HOST ?? '0.0.0.0',
    databaseUrl: required('DATABASE_URL'),
    logLevel: (env.LOG_LEVEL ?? 'info') as Config['logLevel'],
  };
}

export const config = readConfig();
```

### `src/lib/logger.ts`

```ts
import { AsyncLocalStorage } from 'node:async_hooks';

const storage = new AsyncLocalStorage<{ requestId?: string }>();

export function withRequestContext<T>(context: { requestId?: string }, fn: () => T): T {
  return storage.run(context, fn);
}

export const logger = {
  info(message: string, extra: Record<string, unknown> = {}) {
    console.log(JSON.stringify({
      level: 'info',
      message,
      requestId: storage.getStore()?.requestId,
      time: new Date().toISOString(),
      ...extra,
    }));
  },
  error(message: string, error?: unknown) {
    console.error(JSON.stringify({
      level: 'error',
      message,
      requestId: storage.getStore()?.requestId,
      time: new Date().toISOString(),
      error: error instanceof Error ? error.message : String(error),
    }));
  },
};
```

---

## Appendix B: A Typed HTTP Server

A small, dependency-free HTTP server with typed routes, body parsing, and
error handling.

```ts
// src/http.ts
import { createServer, type IncomingMessage, type ServerResponse } from 'node:http';

export type Method = 'GET' | 'POST' | 'PUT' | 'PATCH' | 'DELETE';

export interface RequestContext {
  params: Record<string, string>;
  query: URLSearchParams;
  body: unknown;
}

export type Handler = (
  req: IncomingMessage,
  res: ServerResponse,
  ctx: RequestContext,
) => void | Promise<void>;

interface Route {
  method: Method;
  pattern: RegExp;
  paramNames: string[];
  handler: Handler;
}

export class Router {
  private readonly routes: Route[] = [];

  add(method: Method, path: string, handler: Handler): this {
    const paramNames: string[] = [];
    const pattern = new RegExp(
      `^${path.replace(/:([A-Za-z0-9_]+)/g, (_match, name: string) => {
        paramNames.push(name);
        return '([^/]+)';
      })}/?$`,
    );

    this.routes.push({ method, pattern, paramNames, handler });
    return this;
  }

  get(path: string, handler: Handler) { return this.add('GET', path, handler); }
  post(path: string, handler: Handler) { return this.add('POST', path, handler); }
  put(path: string, handler: Handler) { return this.add('PUT', path, handler); }
  patch(path: string, handler: Handler) { return this.add('PATCH', path, handler); }
  delete(path: string, handler: Handler) { return this.add('DELETE', path, handler); }

  match(method: string, pathname: string): { route: Route; params: Record<string, string> } | null {
    for (const route of this.routes) {
      if (route.method !== method) continue;

      const match = route.pattern.exec(pathname);
      if (!match) continue;

      const params: Record<string, string> = {};
      route.paramNames.forEach((name, index) => {
        params[name] = decodeURIComponent(match[index + 1] ?? '');
      });

      return { route, params };
    }
    return null;
  }
}

export function json(res: ServerResponse, status: number, payload: unknown): void {
  const body = JSON.stringify(payload);
  res.writeHead(status, {
    'Content-Type': 'application/json; charset=utf-8',
    'Content-Length': Buffer.byteLength(body),
  });
  res.end(body);
}

export async function readJsonBody(req: IncomingMessage, limit = 1_000_000): Promise<unknown> {
  const chunks: Buffer[] = [];
  let size = 0;

  for await (const chunk of req) {
    size += chunk.length;
    if (size > limit) throw new Error('Request body too large');
    chunks.push(chunk);
  }

  if (size === 0) return undefined;

  try {
    return JSON.parse(Buffer.concat(chunks).toString('utf8'));
  } catch {
    throw new Error('Invalid JSON body');
  }
}
```

```ts
// src/server.ts
import { createServer } from 'node:http';
import { Router, json, readJsonBody } from './http.ts';

// stand-ins for a real data layer
const users = new Map<string, { id: string; name: string; email: string }>();

async function findUser(id: string) {
  return users.get(id);
}

async function createUser(input: { name: string; email: string }) {
  const user = { id: crypto.randomUUID(), ...input };
  users.set(user.id, user);
  return user;
}

const router = new Router();

router.get('/health', (_req, res) => {
  json(res, 200, { status: 'ok', uptime: process.uptime() });
});

router.get('/users/:id', async (req, res, ctx) => {
  const user = await findUser(ctx.params.id);
  if (!user) {
    json(res, 404, { error: 'User not found' });
    return;
  }
  json(res, 200, user);
});

router.post('/users', async (req, res, ctx) => {
  const created = await createUser(ctx.body as { name: string; email: string });
  json(res, 201, created);
});

const server = createServer(async (req, res) => {
  const url = new URL(req.url ?? '/', `http://${req.headers.host ?? 'localhost'}`);

  const matched = router.match(req.method ?? 'GET', url.pathname);
  if (!matched) {
    json(res, 404, { error: 'Not found' });
    return;
  }

  try {
    const body = req.method === 'POST' || req.method === 'PUT' || req.method === 'PATCH'
      ? await readJsonBody(req)
      : undefined;

    await matched.route.handler(req, res, {
      params: matched.params,
      query: url.searchParams,
      body,
    });
  } catch (error) {
    // log the detail, but never send internal error messages to the client
    console.error(error);
    if (!res.headersSent) json(res, 500, { error: 'Internal server error' });
  }
});

server.listen(3000, () => {
  console.log(`Listening on http://localhost:${(server.address() as { port: number }).port}`);
});
```

---

## Appendix C: A CLI Toolkit

### Parsing arguments

Node 18+ has `util.parseArgs`.

```js
import { parseArgs } from 'node:util';

const { values, positionals } = parseArgs({
  options: {
    port: { type: 'string', short: 'p', default: '3000' },
    verbose: { type: 'boolean', short: 'v', default: false },
    'dry-run': { type: 'boolean', default: false },
  },
  allowPositionals: true,
});

console.log(values.port, values.verbose, positionals);
```

```bash
node cli.js --port 8080 -v file.txt
```

### A minimal CLI framework

```js
#!/usr/bin/env node
import { parseArgs } from 'node:util';

const { values, positionals } = parseArgs({
  options: {
    help: { type: 'boolean', short: 'h', default: false },
    version: { type: 'boolean', default: false },
  },
  allowPositionals: true,
});

const [command, ...args] = positionals;

const commands = {
  async greet({ args }) {
    const [name = 'world'] = args;
    console.log(`Hello, ${name}!`);
  },
  async sum({ args }) {
    const total = args.reduce((acc, n) => acc + Number(n), 0);
    console.log(total);
  },
};

if (values.help || !command) {
  console.log(`Usage: cli <command> [args]

Commands:
  greet [name]   Say hello
  sum <n...>     Add numbers`);
  process.exit(values.help ? 0 : 1);
}

const handler = commands[command];

if (!handler) {
  console.error(`Unknown command: ${command}`);
  process.exit(1);
}

try {
  await handler({ args, values });
} catch (error) {
  console.error(error instanceof Error ? error.message : error);
  process.exit(1);
}
```

### Reading stdin

```js
import { createInterface } from 'node:readline';

const rl = createInterface({ input: process.stdin, output: process.stdout });

for await (const line of rl) {
  console.log(`You typed: ${line}`);
}
```

### Writing to stderr for diagnostics

```js
const log = (message) => process.stderr.write(`${message}\n`);
const out = (message) => process.stdout.write(`${message}\n`);

log('warning: falling back to defaults');
out('result');
```

This lets a user pipe stdout into another command while still seeing
diagnostics on the terminal.

### Exit codes

| Code | Meaning |
|---|---|
| 0 | Success |
| 1 | General failure |
| 2 | Usage error |
| 64 | Bad command-line usage (`EX_USAGE`) |
| 65 | Bad data (`EX_DATAERR`) |
| 66 | Cannot open input (`EX_NOINPUT`) |
| 70 | Internal software error (`EX_SOFTWARE`) |
| 75 | Temporary failure, try again (`EX_TEMPFAIL`) |
| 130 | Interrupted (Ctrl+C) |

### A shebang and executable bit

```js
#!/usr/bin/env node
```

```bash
chmod +x bin/cli.js
```

### Packaging a CLI

```jsonc
{
  "name": "my-cli",
  "bin": {
    "my-cli": "./bin/cli.js"
  },
  "files": ["bin"]
}
```

```bash
npm link     # install it globally for development
npm publish
```

---

*End of the Node.js guide.*
