# Networking, multiplayer and threads

This guide covers everything in Godot 4.8 that talks to other machines or runs in parallel. The first half is the **low-level networking** toolbox: HTTP with `HTTPRequest` and `HTTPClient`, REST and JSON, certificates and TLS, raw TCP and UDP sockets, WebSockets, binary protocols with `StreamPeerBuffer`, ENet, and WebRTC. The middle part is the **high-level multiplayer API**: peers and peer IDs, RPCs with every `@rpc` option, authority, `MultiplayerSpawner`, `MultiplayerSynchronizer`, authentication, dedicated servers, and the design ideas behind good netcode (server authority, client-side prediction, reconciliation, interpolation, lag compensation, bandwidth, NAT). The last part is **threads**: `Thread`, `Mutex`, `Semaphore`, `WorkerThreadPool`, which engine APIs are safe to call from threads, thread groups for nodes, and why `await` is not threading.

Related topics live in other guides of the series. Signals and `await` as a language feature are in [GDScript](03-gdscript.md); the scene tree, `call_group` and `queue_free` in [Nodes, scenes and the scene tree](02-nodes-scenes-and-scene-tree.md); JSON, `FileAccess`, `var_to_bytes` and threaded resource loading in depth in [Resources, data and saving](04-resources-data-and-saving.md); physics and `CharacterBody` movement in [Physics](06-physics.md); input actions in [Input, navigation and game AI](11-input-navigation-and-ai.md); export presets, feature tags and the profiler in [Export, debugging, performance and testing](14-export-debugging-performance-and-testing.md).

> **Every example was run.** Each file starts with a file marker (`# file:` for GDScript, Python and shell, `; file:` for `project.godot` and `.tscn`). The `console` blocks show the real commands and their real output, produced with Godot 4.8-stable (`4.8.stable.official.6b1d9928d`) and Python 3.13 on x86-64 Linux. Every network example runs on your own machine, on `127.0.0.1`: servers start in the background (a command ending in `&`), clients run in the foreground, and when a server and two clients play together they really are three separate `godot --headless` processes. Network output contains things that change on every run: random peer IDs, ephemeral ports, dates, timings. The examples print *roles* ("server", "alice", "bob") instead of peer IDs wherever possible; where something random remains, `<any>` marks it, and a line `...` stands for lines that were left out.

Versions (December 2026): Godot 4.8-stable (standard build), Python 3.13 for the small test HTTP server (standard library only). No add-ons are needed, except for WebRTC on desktop (the `webrtc-native` GDExtension, explained but not run).

## Table of Contents

1. [The networking and threading landscape](#1-the-networking-and-threading-landscape)
2. [Setup for this guide](#2-setup-for-this-guide)
3. [HTTPRequest: HTTP the easy way](#3-httprequest-http-the-easy-way)
4. [REST and JSON in practice](#4-rest-and-json-in-practice)
5. [Downloads, timeouts, redirects and threads](#5-downloads-timeouts-redirects-and-threads)
6. [HTTPClient: HTTP by hand](#6-httpclient-http-by-hand)
7. [Crypto, certificates and TLS](#7-crypto-certificates-and-tls)
8. [TCP: StreamPeerTCP and TCPServer](#8-tcp-streampeertcp-and-tcpserver)
9. [Binary protocols with StreamPeerBuffer](#9-binary-protocols-with-streampeerbuffer)
10. [UDP: PacketPeerUDP and UDPServer](#10-udp-packetpeerudp-and-udpserver)
11. [WebSockets: WebSocketPeer client and server](#11-websockets-websocketpeer-client-and-server)
12. [ENetConnection: reliable UDP by hand](#12-enetconnection-reliable-udp-by-hand)
13. [WebRTC and the Web platform](#13-webrtc-and-the-web-platform)
14. [The high-level multiplayer API](#14-the-high-level-multiplayer-api)
15. [A first session: one server, two clients](#15-a-first-session-one-server-two-clients)
16. [RPCs in depth](#16-rpcs-in-depth)
17. [Authority](#17-authority)
18. [MultiplayerSpawner](#18-multiplayerspawner)
19. [MultiplayerSynchronizer](#19-multiplayersynchronizer)
20. [Authentication](#20-authentication)
21. [Other peers: WebSocket, offline and raw bytes](#21-other-peers-websocket-offline-and-raw-bytes)
22. [A server-authoritative arena](#22-a-server-authoritative-arena)
23. [Dedicated servers](#23-dedicated-servers)
24. [Netcode: prediction, reconciliation, interpolation](#24-netcode-prediction-reconciliation-interpolation)
25. [Threads](#25-threads)
26. [Mutex, Semaphore and producer/consumer](#26-mutex-semaphore-and-producerconsumer)
27. [WorkerThreadPool](#27-workerthreadpool)
28. [Thread safety and the scene tree](#28-thread-safety-and-the-scene-tree)
29. [A parallel computation, measured honestly](#29-a-parallel-computation-measured-honestly)
30. [await is not threading](#30-await-is-not-threading)
31. [Legacy you will still see](#31-legacy-you-will-still-see)
32. [Common pitfalls](#32-common-pitfalls)
33. [Cheat sheet](#33-cheat-sheet)
34. [Official references](#34-official-references)

---

## 1. The networking and threading landscape

Godot gives you networking at three levels. Pick the highest level that does the job.

| Level | Classes | Use it for |
|---|---|---|
| **HTTP** | `HTTPRequest` (a node, signal-based), `HTTPClient` (manual polling) | REST APIs, leaderboards, login services, downloading content, update checks |
| **Sockets and protocols** | `StreamPeerTCP`/`TCPServer`, `PacketPeerUDP`/`UDPServer`, `WebSocketPeer`, `StreamPeerTLS`, `PacketPeerDTLS`, `ENetConnection`, `WebRTCPeerConnection`, `StreamPeerUDS` (Unix domain sockets) | Your own protocol, talking to non-Godot servers, tools, chat servers, custom game servers |
| **High-level multiplayer** | `MultiplayerAPI`/`SceneMultiplayer`, `MultiplayerPeer` implementations (`ENetMultiplayerPeer`, `WebSocketMultiplayerPeer`, `WebRTCMultiplayerPeer`, `OfflineMultiplayerPeer`), `@rpc`, `MultiplayerSpawner`, `MultiplayerSynchronizer` | Godot-to-Godot games: lobbies, co-op, competitive games, with nodes calling each other's methods across the network |

Some facts that shape every example below:

- **Everything is non-blocking and polled.** No Godot socket class has a callback that fires by itself. A `StreamPeerTCP` only notices new data when you call `poll()`; a `WebSocketPeer` only moves when you call `poll()`; `ENetConnection.service()` pumps ENet. Nodes like `HTTPRequest` and the high-level `MultiplayerAPI` are polled *for you* once per frame by the scene tree, which is why they feel event-driven. If you use the low-level classes, you poll them, usually in `_process`.
- **The main loop is single-threaded by default.** `_process`, `_physics_process`, signals and `await` all run on the main thread, one after the other. Networking in Godot does not need threads: polling once per frame is enough for most games. Threads are for CPU work (procedural generation, pathfinding on big maps, compression) and for blocking calls you cannot avoid.
- **`127.0.0.1` is enough to test everything.** A server and clients can be separate processes on one machine, or even live in the same process (see [section 16](#16-rpcs-in-depth)).
- **Platform differences.** On the Web export, browsers allow only HTTP(S), WebSocket and WebRTC: there are no raw TCP or UDP sockets, so `ENetMultiplayerPeer`, `StreamPeerTCP` and `PacketPeerUDP` do not work there. On Android, networking needs the *Internet* permission: enable `permissions/internet` in the Android export preset, or every connection fails on the device while it works in the editor.

Threading has its own small toolbox:

| Class | What it is |
|---|---|
| `Thread` | One OS thread running a `Callable`; you must call `wait_to_finish()` and get the return value from it |
| `Mutex` | A lock (recursive) protecting shared data |
| `Semaphore` | A counter that threads wait on; used to wake workers |
| `WorkerThreadPool` | The engine's shared pool of worker threads; run tasks or "for each index" group tasks without creating threads |
| `Node.process_thread_group` | Lets whole branches of the scene tree process on worker threads |
| `ResourceLoader.load_threaded_request` | Background loading of scenes and resources (details in [guide 04](04-resources-data-and-saving.md)) |

## 2. Setup for this guide

All low-level examples live in one small project, `net/`. Each example is a script that extends `SceneTree` and runs with `--script`, so it needs no scene:

```ini
; file: net/project.godot
config_version=5

[application]
config/name="G12 Net"
run/max_fps=60
run/flush_stdout_on_print=true
```

Two settings matter for networking tools and servers that run headless:

- `run/max_fps=60`: without a frame cap, and with no window and no V-Sync to slow it down, a headless Godot process runs its main loop as fast as it can and uses a whole CPU core while it waits for packets.
- `run/flush_stdout_on_print=true`: when standard output goes to a file or a pipe (a server log, a process manager like systemd or Docker), the C library buffers it, and lines appear late or only when the process exits. This setting flushes after every `print()`. Its default is `false`, but `application/run/flush_stdout_on_print.debug` is `true`, so debug builds (the editor binary) already flush; set it explicitly so that exported release servers behave the same.

The HTTP examples talk to a tiny JSON API written in Python (standard library only, so `python3` is all you need). It is not a Godot file, but it is part of the test setup, so here it is in full:

```python
# file: net/tools/api_server.py
"""A tiny JSON API for the HTTP examples. Python standard library only.

Run: python3 net/tools/api_server.py PORT   (binds 127.0.0.1 only)
"""
import gzip, json, sys, time
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

ITEMS = {1: {"id": 1, "name": "sword", "price": 120},
         2: {"id": 2, "name": "shield", "price": 80}}
BLOB = bytes(i % 251 for i in range(200_000))   # deterministic "download"
TOKEN = "Bearer s3cret"

class Handler(BaseHTTPRequestHandler):
    protocol_version = "HTTP/1.1"               # keep-alive, like real servers

    def log_message(self, *args):               # keep the console quiet
        pass

    def reply(self, code, body=b"", ctype="application/json", extra=None):
        if isinstance(body, (dict, list)):
            body = json.dumps(body, sort_keys=True).encode()
        self.send_response(code)
        self.send_header("Content-Type", ctype)
        for k, v in (extra or {}).items():
            self.send_header(k, v)
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def do_GET(self):
        path, _, query = self.path.partition("?")
        if path == "/api/items":
            self.reply(200, sorted(ITEMS.values(), key=lambda i: i["id"]))
        elif path.startswith("/api/items/"):
            item = ITEMS.get(int(path.rsplit("/", 1)[1]))
            self.reply(200, item) if item else self.reply(404, {"error": "no such item"})
        elif path == "/echo":                    # shows what the client sent
            self.reply(200, {"query": query, "headers": {k: v for k, v in self.headers.items()
                             if k.lower() in ("user-agent", "accept", "accept-encoding", "x-game-version")}})
        elif path == "/slow":
            time.sleep(3)
            self.reply(200, {"slow": True})
        elif path == "/redirect":
            self.reply(302, b"", "text/plain", {"Location": "/api/items/1"})
        elif path == "/gzip":
            self.reply(200, gzip.compress(b'{"compressed": true}', mtime=0), "application/json",
                       {"Content-Encoding": "gzip"})
        elif path == "/blob":
            rng = self.headers.get("Range")      # "bytes=START-" for resumed downloads
            if rng:
                start = int(rng.split("=")[1].split("-")[0])
                self.reply(206, BLOB[start:], "application/octet-stream",
                           {"Content-Range": f"bytes {start}-{len(BLOB) - 1}/{len(BLOB)}"})
            else:
                self.reply(200, BLOB, "application/octet-stream")
        elif path == "/chunked":
            self.send_response(200)
            self.send_header("Content-Type", "text/plain")
            self.send_header("Transfer-Encoding", "chunked")
            self.end_headers()
            for part in (b"first,", b"second,", b"third"):
                self.wfile.write(b"%x\r\n%s\r\n" % (len(part), part))
            self.wfile.write(b"0\r\n\r\n")
        else:
            self.reply(404, {"error": "not found"})

    def do_POST(self):
        if self.headers.get("Authorization") != TOKEN:
            return self.reply(401, {"error": "missing or wrong token"})
        length = int(self.headers.get("Content-Length", 0))
        try:
            data = json.loads(self.rfile.read(length))
        except ValueError:
            return self.reply(400, {"error": "body is not JSON"})
        new_id = max(ITEMS) + 1
        ITEMS[new_id] = {"id": new_id, "name": data["name"], "price": data["price"]}
        self.reply(201, ITEMS[new_id], extra={"Location": f"/api/items/{new_id}"})

ThreadingHTTPServer(("127.0.0.1", int(sys.argv[1])), Handler).serve_forever()
```

When a Godot process is the server, the client must wait until the server is listening. Servers in this guide print a line such as `server: listening` into a log file, and this helper waits for it (and fails after 30 seconds instead of hanging):

```sh
# file: net/tools/wait_for.sh
# usage: sh wait_for.sh FILE TEXT  - wait until FILE contains TEXT (max 30 s)
i=0
until grep -q "$2" "$1" 2>/dev/null; do
	i=$((i + 1))
	if [ "$i" -gt 300 ]; then echo "timeout waiting for '$2' in $1"; exit 1; fi
	sleep 0.1
done
```

Ports: the examples use TCP and UDP ports 57120–57129 and 58000–58099 on `127.0.0.1`. If one of them is busy on your machine, change the number in both the server and the client.

## 3. HTTPRequest: HTTP the easy way

`HTTPRequest` is a **node**. You add it to the tree, call `request(url)`, and it emits `request_completed(result, response_code, headers, body)` when the whole response has arrived. Inside, it owns an `HTTPClient` and polls it every frame (or on its own thread, see [section 5](#5-downloads-timeouts-redirects-and-threads)). Because it is a node, it **must be inside the scene tree** to work: the tree is what drives its polling.

The two numbers in the signal are different things, and mixing them up is the most common HTTP bug in Godot code:

- `result` is an `HTTPRequest.Result` and says whether the *transport* worked: `RESULT_SUCCESS` (0), `RESULT_CANT_CONNECT`, `RESULT_CANT_RESOLVE`, `RESULT_CONNECTION_ERROR`, `RESULT_TLS_HANDSHAKE_ERROR`, `RESULT_NO_RESPONSE`, `RESULT_BODY_SIZE_LIMIT_EXCEEDED`, `RESULT_BODY_DECOMPRESS_FAILED`, `RESULT_REQUEST_FAILED`, `RESULT_DOWNLOAD_FILE_CANT_OPEN`, `RESULT_DOWNLOAD_FILE_WRITE_ERROR`, `RESULT_REDIRECT_LIMIT_REACHED`, `RESULT_TIMEOUT`.
- `response_code` is the HTTP status the *server* sent: 200, 201, 404, 500… A 404 is a successful transport (`result == 0`) carrying a "not found" answer.

The first example fetches a JSON list and parses it:

```gdscript
# file: net/http_get.gd
extends SceneTree

const BASE := "http://127.0.0.1:57120"


func _initialize() -> void:
	# The root window enters the tree only after _initialize(), so wait one frame
	# before using nodes that need the tree (HTTPRequest does).
	await process_frame
	var http := HTTPRequest.new()
	root.add_child(http)

	var err := http.request(BASE + "/api/items")
	if err != OK:
		push_error("request() failed: %s" % error_string(err))
		quit(1)
		return
	# request_completed has four arguments; await returns them as an Array.
	var response: Array = await http.request_completed
	var result: int = response[0]
	var code: int = response[1]
	var headers: PackedStringArray = response[2]
	var body: PackedByteArray = response[3]

	print("result: ", result, " (", "success" if result == HTTPRequest.RESULT_SUCCESS else "failure", ")")
	print("status: ", code)
	for h in headers:
		if h.begins_with("Content-"):
			print("header: ", h)
	var items: Variant = JSON.parse_string(body.get_string_from_utf8())
	for item: Dictionary in items:
		print("item %d: %s costs %d" % [item.id, item.name, item.price])
	quit()
```

```console
$ python3 net/tools/api_server.py 57120 &
$ curl -s http://127.0.0.1:57120/api/items
[{"id": 1, "name": "sword", "price": 120}, {"id": 2, "name": "shield", "price": 80}]
$ godot --headless --no-header --path net --script res://http_get.gd
result: 0 (success)
status: 200
header: Content-Type: application/json
header: Content-Length: 84
item 1: sword costs 120
item 2: shield costs 80
```

A few things in that output deserve a comment:

- **JSON numbers become `float`.** JSON has one number type, and Godot's `JSON` parser turns every number into a `float`. The `%d` format converts it back. When you store parsed values in typed variables, convert explicitly (`var price: int = int(item.price)`).
- **`await` on a signal with several arguments returns an `Array`.** With one argument it returns the value itself, with none it returns `null`.
- **One request at a time per node.** Calling `request()` again while a request is running returns `ERR_BUSY`. For several parallel requests, use several `HTTPRequest` nodes (they are cheap), or queue the requests.

Why the `await process_frame` at the start? A script that extends `SceneTree` runs `_initialize()` before the root window has entered the tree. Without that line, `request()` fails, and the error is worth seeing once:

```gdscript
# file: net/http_too_early.gd
extends SceneTree


func _initialize() -> void:
	var http := HTTPRequest.new()
	root.add_child(http)
	print("inside tree: ", http.is_inside_tree())
	print("request(): ", error_string(http.request("http://127.0.0.1:57120/api/items")))
	quit()
```

```console
$ godot --headless --no-header --path net --script res://http_too_early.gd
inside tree: false
ERROR: Condition "!is_inside_tree()" is true. Returning: ERR_UNCONFIGURED
   at: request_raw (scene/main/http_request.cpp:125)
   GDScript backtrace (most recent call first):
       [0] _initialize (res://http_too_early.gd:9)
request(): Unconfigured
```

In a normal game this does not happen: your `HTTPRequest` lives in a scene, and `_ready()` runs when the node is already inside the tree.

## 4. REST and JSON in practice

Real games call the same API from many places (login, inventory, leaderboard), so wrap `HTTPRequest` in a small client class. This one returns a typed result object from an `await`-able method, so callers never deal with the four raw signal arguments. It creates a fresh `HTTPRequest` per call, which allows several requests in flight at the same time and avoids `ERR_BUSY`:

```gdscript
# file: net/api_client.gd
class_name ApiClient
extends Node
## Minimal JSON REST client. Every call returns an ApiClient.Response.

class Response:
	var ok: bool = false          ## transport worked AND status is 2xx
	var result: int = 0           ## HTTPRequest.Result
	var status: int = 0           ## HTTP status code
	var data: Variant = null      ## parsed JSON (or null)
	var headers: Dictionary = {}  ## lower-case header name -> value

	func _to_string() -> String:
		return "ok=%s status=%d result=%s data=%s" % [ok, status, ApiClient.result_name(result), JSON.stringify(data, "", true)]

var base_url: String
var token: String = ""
var default_headers: PackedStringArray = ["Accept: application/json", "X-Game-Version: 1.4.2"]


func _init(p_base_url: String) -> void:
	base_url = p_base_url


## The enum name of an HTTPRequest.Result value, e.g. "RESULT_TIMEOUT".
static func result_name(value: int) -> String:
	for constant: String in ClassDB.class_get_enum_constants("HTTPRequest", "Result"):
		if ClassDB.class_get_integer_constant("HTTPRequest", constant) == value:
			return constant
	return str(value)


func get_json(path: String, query: Dictionary = {}) -> Response:
	var url := base_url + path
	if not query.is_empty():
		# HTTPClient has a handy static-like helper; it URL-encodes keys and values.
		url += "?" + HTTPClient.new().query_string_from_dict(query)
	return await _send(url, HTTPClient.METHOD_GET, "")


func post_json(path: String, payload: Variant) -> Response:
	return await _send(base_url + path, HTTPClient.METHOD_POST, JSON.stringify(payload))


func _send(url: String, method: HTTPClient.Method, body: String) -> Response:
	var http := HTTPRequest.new()
	http.timeout = 5.0                       # seconds; 0 means "wait forever"
	add_child(http)
	var headers := default_headers.duplicate()
	if method != HTTPClient.METHOD_GET:
		headers.append("Content-Type: application/json")
	if token != "":
		headers.append("Authorization: Bearer " + token)

	var response := Response.new()
	var err := http.request(url, headers, method, body)
	if err != OK:
		response.result = HTTPRequest.RESULT_REQUEST_FAILED
		http.queue_free()
		return response
	var raw: Array = await http.request_completed
	http.queue_free()

	response.result = raw[0]
	response.status = raw[1]
	for line: String in raw[2]:
		var colon := line.find(":")
		response.headers[line.left(colon).to_lower()] = line.substr(colon + 1).strip_edges()
	var text: String = (raw[3] as PackedByteArray).get_string_from_utf8()
	if text != "":
		var json := JSON.new()
		if json.parse(text) == OK:
			response.data = json.data
	response.ok = response.result == HTTPRequest.RESULT_SUCCESS and response.status >= 200 and response.status < 300
	return response
```

The demo walks through the cases every client must handle: success, a 404, a 401 because the token is missing, a created resource (201) with a `Location` header, a query string, and what the server actually receives as headers:

```gdscript
# file: net/rest_demo.gd
extends SceneTree


func _initialize() -> void:
	await process_frame
	var api := ApiClient.new("http://127.0.0.1:57120")
	root.add_child(api)

	print("GET item 1   -> ", await api.get_json("/api/items/1"))
	print("GET item 99  -> ", await api.get_json("/api/items/99"))
	print("POST no auth -> ", await api.post_json("/api/items", {"name": "bow", "price": 45}))

	api.token = "s3cret"
	var created := await api.post_json("/api/items", {"name": "bow", "price": 45})
	print("POST auth    -> ", created)
	print("  Location header: ", created.headers.get("location"))

	var echo := await api.get_json("/echo", {"player": "Zoë & co", "level": 3})
	print("query sent:  ", echo.data.query)
	var sent_headers: Dictionary = echo.data.headers
	for key: String in sent_headers.keys():
		print("header sent: ", key, ": ", sent_headers[key])
	quit()
```

`ApiClient` is a *global class* (`class_name`). The editor registers global classes when it scans the project, and writes them to `.godot/global_script_class_cache.cfg`. A project that was never opened in the editor has no such cache, and `--script` does not scan, so the demo would stop with `Parse Error: Identifier "ApiClient" not declared in the current scope.` Run an import once (it scans and registers the classes, and prints a lot of progress, hidden here), and repeat it whenever you add a `class_name` outside the editor:

```console
$ (godot --headless --path net --import; true) >/dev/null 2>&1
$ grep -o 'class": &"[A-Za-z]*' net/.godot/global_script_class_cache.cfg
class": &"ApiClient
```

> **Why `(godot ... --import; true)`?** Godot 4.8.0's headless editor sometimes crashes while it shuts down after `--import` has finished its work: it prints `ERROR: Parameter "singleton" is null.` (from `is_cmdline_mode`) and then the shell reports `Aborted (core dumped)`. The imported files and the class cache are complete by then. So the commands in this guide run the import in a subshell that ignores its exit status. In your own scripts and CI jobs, check the result (for example that `.godot/imported/` or `.godot/global_script_class_cache.cfg` exists) instead of the exit code; [guide 14](14-export-debugging-performance-and-testing.md) shows this in a CI pipeline.

```console
$ python3 net/tools/api_server.py 57120 &
$ curl -s -o /dev/null http://127.0.0.1:57120/api/items
$ godot --headless --no-header --path net --script res://rest_demo.gd
GET item 1   -> ok=true status=200 result=RESULT_SUCCESS data={"id":1.0,"name":"sword","price":120.0}
GET item 99  -> ok=false status=404 result=RESULT_SUCCESS data={"error":"no such item"}
POST no auth -> ok=false status=401 result=RESULT_SUCCESS data={"error":"missing or wrong token"}
POST auth    -> ok=true status=201 result=RESULT_SUCCESS data={"id":3.0,"name":"bow","price":45.0}
  Location header: /api/items/3
query sent:  player=Zo%C3%AB%20%26%20co&level=3
header sent: Accept: application/json
header sent: Accept-Encoding: gzip, deflate
header sent: User-Agent: GodotEngine/4.8.stable.official (Linux)
header sent: X-Game-Version: 1.4.2
```

Points worth noticing:

- **Godot sends its own `User-Agent`** (`GodotEngine/<version> (<OS>)`) unless you pass one, and `Accept-Encoding: gzip, deflate` because `accept_gzip` is `true` by default. Your own headers win when they have the same name.
- **`query_string_from_dict()` URL-encodes** (`Zoë & co` became `Zo%C3%AB%20%26%20co`). Never build query strings by hand with user input. For one value, `String.uri_encode()` does the same.
- **Status codes are data, not errors.** A 401 and a 404 arrive with `result == RESULT_SUCCESS`. The client decides what is "ok".
- **Send JSON as a `String`** with `request()`, or as bytes with `request_raw()` (for binary uploads: images, save files). For `multipart/form-data` file uploads, build the body bytes yourself with a boundary string; Godot has no helper for it.

The `await` style is the most readable. The classic style, connecting the signal to a method, is still useful when one long-lived `HTTPRequest` handles many requests one after another (for example a polling "check for messages" loop):

```gdscript
func _ready() -> void:
	$HTTPRequest.request_completed.connect(_on_request_completed)
	$HTTPRequest.request("https://example.com/api/messages")


func _on_request_completed(result: int, code: int, _headers: PackedStringArray, body: PackedByteArray) -> void:
	if result != HTTPRequest.RESULT_SUCCESS or code != 200:
		return
	var messages: Variant = JSON.parse_string(body.get_string_from_utf8())
	print(messages)
```

**Retries with backoff.** Networks fail. A transport error (`RESULT_CANT_CONNECT`, `RESULT_TIMEOUT`, `RESULT_CONNECTION_ERROR`) or a 5xx status is worth retrying a few times, with a growing delay so you do not hammer a struggling server; a 4xx status is not (the request itself is wrong). Here the "server" is a port where nobody listens:

```gdscript
# file: net/retry_demo.gd
extends SceneTree


func fetch_with_retry(api: ApiClient, path: String, attempts: int) -> ApiClient.Response:
	var delay := 0.1
	var response: ApiClient.Response
	for attempt in range(1, attempts + 1):
		response = await api.get_json(path)
		var transient := response.result != HTTPRequest.RESULT_SUCCESS or response.status >= 500
		print("attempt %d: %s" % [attempt, "ok" if response.ok else ApiClient.result_name(response.result)])
		if not transient:
			break
		await create_timer(delay).timeout
		delay *= 2.0            # exponential backoff: 0.1, 0.2, 0.4 ...
	return response


func _initialize() -> void:
	await process_frame
	var api := ApiClient.new("http://127.0.0.1:57129")   # nothing listens here
	root.add_child(api)
	var response := await fetch_with_retry(api, "/api/items", 3)
	print("final: ", response)
	quit()
```

```console
$ godot --headless --no-header --path net --script res://retry_demo.gd
attempt 1: RESULT_CANT_CONNECT
attempt 2: RESULT_CANT_CONNECT
attempt 3: RESULT_CANT_CONNECT
final: ok=false status=0 result=RESULT_CANT_CONNECT data=null
```

In a shipped game also add a little random *jitter* to the delay (`delay * randf_range(0.8, 1.2)`), so that a thousand clients that lost the connection at the same moment do not all retry at the same moment.

## 5. Downloads, timeouts, redirects and threads

`HTTPRequest` has a handful of properties that change how it receives the body:

| Property | Default | Meaning |
|---|---|---|
| `download_file` | `""` | Write the body to this file instead of keeping it in memory; the `body` argument of the signal is then empty |
| `download_chunk_size` | `65536` | Bytes read per poll; bigger chunks mean fewer polls for big files |
| `body_size_limit` | `-1` | Abort with `RESULT_BODY_SIZE_LIMIT_EXCEEDED` if the body is larger (protects against huge responses) |
| `max_redirects` | `8` | Follow up to this many 3xx redirects; `0` returns the 3xx response to you |
| `timeout` | `0.0` | Seconds before giving up with `RESULT_TIMEOUT`; `0` means no timeout |
| `accept_gzip` | `true` | Send `Accept-Encoding: gzip, deflate` and decompress the answer transparently |
| `use_threads` | `false` | Run the HTTP client on its own thread with blocking I/O instead of polling it once per frame |
| `append_to_download_file` | `false` | **New in 4.8.** If the server answers `206 Partial Content`, append to `download_file` instead of overwriting it |
| `keep_partial_download` | `false` | **New in 4.8.** Do not delete the partly written `download_file` when the request fails or is cancelled |

`get_downloaded_bytes()` and `get_body_size()` report progress (the body size is `-1` when the server did not send a `Content-Length`, for example with chunked transfer encoding).

This example downloads to a file with a progress readout, checks the file with a SHA-256 hash, then shows a size limit, a timeout, gzip and a redirect:

```gdscript
# file: net/http_download.gd
extends SceneTree

const BASE := "http://127.0.0.1:57120"

var http: HTTPRequest
var last_reported := 0


## Called every frame during the download: print progress when it changed.
func _report_progress() -> void:
	var done := http.get_downloaded_bytes()
	if done != last_reported:
		last_reported = done
		print("progress: %d of %d bytes" % [done, http.get_body_size()])


func fetch(request: HTTPRequest, path: String) -> Array:
	var err := request.request(BASE + path)
	assert(err == OK)
	return await request.request_completed


func _initialize() -> void:
	await process_frame
	http = HTTPRequest.new()
	root.add_child(http)

	# 1. Download to a file, with progress.
	http.download_file = "user://blob.bin"
	http.download_chunk_size = 32768
	process_frame.connect(_report_progress)
	var r := await fetch(http, "/blob")
	process_frame.disconnect(_report_progress)
	print("download: result=%s status=%d body in memory=%d bytes" % [ApiClient.result_name(r[0]), r[1], r[3].size()])
	print("file size: ", FileAccess.get_file_as_bytes("user://blob.bin").size())
	print("sha256:    ", FileAccess.get_sha256("user://blob.bin").left(16), "...")
	http.download_file = ""

	# 2. A size limit.
	http.body_size_limit = 1000
	r = await fetch(http, "/blob")
	print("limit:     ", ApiClient.result_name(r[0]))
	http.body_size_limit = -1

	# 3. A timeout. /slow answers after 3 s; we give up after 1 s.
	http.timeout = 1.0
	var start := Time.get_ticks_msec()
	r = await fetch(http, "/slow")
	print("timeout:   %s after ~%.0f s" % [ApiClient.result_name(r[0]), (Time.get_ticks_msec() - start) / 1000.0])
	http.timeout = 0.0

	# 4. gzip: the server compresses, HTTPRequest decompresses for us.
	r = await fetch(http, "/gzip")
	var encoding := ""
	for h: String in r[2]:
		if h.to_lower().begins_with("content-encoding"):
			encoding = h
	print("gzip:      ", encoding, " -> ", r[3].get_string_from_utf8())

	# 5. Redirects: followed by default, returned to us with max_redirects = 0.
	r = await fetch(http, "/redirect")
	print("redirect followed: status=%d body=%s" % [r[1], r[3].get_string_from_utf8()])
	http.max_redirects = 0
	r = await fetch(http, "/redirect")
	print("redirect returned: status=%d" % r[1])
	quit()
```

```console
$ python3 net/tools/api_server.py 57120 &
$ curl -s -o /dev/null http://127.0.0.1:57120/api/items
$ godot --headless --no-header --path net --script res://http_download.gd
progress: 32768 of 200000 bytes
progress: 65536 of 200000 bytes
progress: 98304 of 200000 bytes
progress: 131072 of 200000 bytes
progress: 163840 of 200000 bytes
progress: 196608 of 200000 bytes
download: result=RESULT_SUCCESS status=200 body in memory=0 bytes
file size: 200000
sha256:    e24bc62381f1224f...
limit:     RESULT_BODY_SIZE_LIMIT_EXCEEDED
timeout:   RESULT_TIMEOUT after ~1 s
gzip:      Content-Encoding: gzip -> {"compressed": true}
redirect followed: status=200 body={"id": 1, "name": "sword", "price": 120}
redirect returned: status=302
```

### Resuming a download (new in 4.8)

Before 4.8, a failed or cancelled download always deleted the partial file, and a new request always overwrote it, so resuming a big download (a content pack, a level) meant writing your own `HTTPClient` loop. Godot 4.8 adds two properties that make resuming possible with `HTTPRequest`:

- `keep_partial_download = true` keeps the bytes already written when the request fails, times out or is cancelled.
- `append_to_download_file = true` appends to the existing file, **but only when the server answers `206 Partial Content`**. Any other status (a plain 200) still overwrites the file, which is the safe behavior when the server ignores ranges.

What `HTTPRequest` does **not** do is ask for the missing part: you send the `Range: bytes=<size>-` header yourself, with the size of the partial file. The server must support ranges (most static file servers and CDNs do; check for `Accept-Ranges: bytes`).

```gdscript
# file: net/http_resume.gd
extends SceneTree

const URL := "http://127.0.0.1:57120/blob"
const PATH := "user://resumed.bin"


func _initialize() -> void:
	await process_frame
	var http := HTTPRequest.new()
	http.download_file = PATH
	http.download_chunk_size = 4096
	http.keep_partial_download = true        # new in 4.8
	http.append_to_download_file = true      # new in 4.8
	root.add_child(http)

	# First attempt: "lose the connection" once 50 000 bytes have arrived.
	http.request(URL)
	while http.get_downloaded_bytes() < 50000:
		await process_frame
	http.cancel_request()                    # no signal is emitted for a cancel
	print("append_to_download_file after cancel: ", http.append_to_download_file)
	http.append_to_download_file = true      # cancel_request() reset it: set it again
	var partial := FileAccess.get_file_as_bytes(PATH).size()
	print("partial file kept: ", partial >= 50000 and partial < 200000)

	# Second attempt: ask only for the missing bytes.
	http.request(URL, ["Range: bytes=%d-" % partial])
	var r: Array = await http.request_completed
	print("resume: status=%d" % r[1])
	print("file size: ", FileAccess.get_file_as_bytes(PATH).size())
	print("same as full download: ", FileAccess.get_sha256(PATH) == FileAccess.get_sha256("user://blob.bin"))
	quit()
```

```console
$ python3 net/tools/api_server.py 57120 &
$ curl -s -o /dev/null http://127.0.0.1:57120/api/items
$ godot --headless --no-header --path net --script res://http_resume.gd
append_to_download_file after cancel: false
partial file kept: true
resume: status=206
file size: 200000
same as full download: true
```

The partial size is different on every run (it depends on how many chunks arrived in one frame), which is why the script prints a check instead of the number. Without `keep_partial_download`, `cancel_request()` would have deleted the file; without `append_to_download_file`, the 206 answer would have overwritten it with only the tail of the data.

### `use_threads`

With `use_threads = false` (the default), the node polls its `HTTPClient` once per frame from the main thread. Each poll reads at most `download_chunk_size` bytes, so a big download needs many frames, and the speed depends on your frame rate: at 60 FPS and 64 KiB per poll, that is at most about 3.75 MiB/s. With `use_threads = true`, a dedicated thread runs the connection with blocking I/O, independent of the frame rate; the signal is still emitted on the main thread, so your code does not change. Use threads for big downloads, or when the game may run at a low frame rate (a loading screen). The cost is one OS thread per active request. On the Web platform, threads may not be available and the browser does the HTTP work anyway.

```gdscript
# file: net/http_threads.gd
extends SceneTree

var frames := 0


func _count_frame() -> void:
	frames += 1


func timed_download(threaded: bool) -> void:
	var http := HTTPRequest.new()
	http.use_threads = threaded
	http.download_chunk_size = 4096          # small chunks make the difference visible
	root.add_child(http)
	frames = 0
	process_frame.connect(_count_frame)
	http.request("http://127.0.0.1:57120/blob")
	var r: Array = await http.request_completed
	process_frame.disconnect(_count_frame)
	print("use_threads=%s: %d bytes in %s frames" % [threaded, r[3].size(), frames])
	http.queue_free()


func _initialize() -> void:
	await process_frame
	await timed_download(false)
	await timed_download(true)
	quit()
```

```console
$ python3 net/tools/api_server.py 57120 &
$ curl -s -o /dev/null http://127.0.0.1:57120/api/items
$ godot --headless --no-header --path net --script res://http_threads.gd
use_threads=false: 200000 bytes in 52 frames
use_threads=true: 200000 bytes in 0 frames
```

200 000 bytes in 4 KiB chunks need about 49 polls without threads, so about 49 frames (capped at 60 FPS by `run/max_fps`, almost a second); with a thread, the whole body arrives in a couple of frames.

## 6. HTTPClient: HTTP by hand

`HTTPClient` is the class under `HTTPRequest`. It is a `RefCounted`, not a node, so it works anywhere (in a tool script, in a thread, in a `MainLoop`), but you drive it yourself: connect, poll until connected, send a request, poll until the response arrives, then read the body chunk by chunk. Reasons to use it directly:

- **Keep-alive**: several requests over one TCP (and TLS) connection, which saves a handshake per request.
- **Streaming**: process the body as it arrives (for example a long chunked response, or server-sent events), instead of waiting for all of it.
- **Threads**: with `blocking_mode_enabled = true` it blocks instead of returning `ERR_BUSY`, which is simple inside a worker thread.

Its state machine is `get_status()`: `STATUS_DISCONNECTED` → `STATUS_RESOLVING` → `STATUS_CONNECTING` → `STATUS_CONNECTED` → (after `request()`) `STATUS_REQUESTING` → `STATUS_BODY` → back to `STATUS_CONNECTED` when the body is consumed (the connection stays open for the next request). Errors are `STATUS_CANT_RESOLVE`, `STATUS_CANT_CONNECT`, `STATUS_CONNECTION_ERROR`, `STATUS_TLS_HANDSHAKE_ERROR`.

```gdscript
# file: net/http_client_demo.gd
extends SceneTree

var client := HTTPClient.new()


func status_name() -> String:
	for constant: String in ClassDB.class_get_enum_constants("HTTPClient", "Status"):
		if ClassDB.class_get_integer_constant("HTTPClient", constant) == client.get_status():
			return constant
	return "?"


## Poll until the status leaves the given "busy" states, one frame at a time.
func poll_while(busy: Array[int]) -> void:
	while client.get_status() in busy:
		client.poll()
		await process_frame


func get_path(path: String) -> void:
	var err := client.request(HTTPClient.METHOD_GET, path, ["Accept: */*"])
	assert(err == OK)
	await poll_while([HTTPClient.STATUS_REQUESTING])
	print("GET %s -> %d, chunked=%s, length=%d" % [path, client.get_response_code(),
			client.is_response_chunked(), client.get_response_body_length()])
	var body := PackedByteArray()
	var chunks := 0
	while client.get_status() == HTTPClient.STATUS_BODY:
		client.poll()
		var chunk := client.read_response_body_chunk()
		if chunk.is_empty():
			await process_frame       # nothing yet: wait a frame, do not spin
		else:
			chunks += 1
			body.append_array(chunk)
	print("  body (%d bytes, %s): %s" % [body.size(), "1 read" if chunks == 1 else "several reads",
			body.get_string_from_utf8().left(60)])


func _initialize() -> void:
	var err := client.connect_to_host("127.0.0.1", 57120)   # "https://host" or a TLSOptions for TLS
	assert(err == OK)
	print("status: ", status_name())
	await poll_while([HTTPClient.STATUS_RESOLVING, HTTPClient.STATUS_CONNECTING])
	print("status: ", status_name())

	# Three requests over the same TCP connection (HTTP/1.1 keep-alive).
	await get_path("/api/items/2")
	await get_path("/chunked")
	await get_path("/api/items/1")
	print("status: ", status_name())
	client.close()
	quit()
```

```console
$ python3 net/tools/api_server.py 57120 &
$ curl -s -o /dev/null http://127.0.0.1:57120/api/items
$ godot --headless --no-header --path net --script res://http_client_demo.gd
status: STATUS_CONNECTING
status: STATUS_CONNECTED
GET /api/items/2 -> 200, chunked=false, length=40
  body (40 bytes, 1 read): {"id": 2, "name": "shield", "price": 80}
GET /chunked -> 200, chunked=true, length=-1
  body (18 bytes, several reads): first,second,third
GET /api/items/1 -> 200, chunked=false, length=40
  body (40 bytes, 1 read): {"id": 1, "name": "sword", "price": 120}
status: STATUS_CONNECTED
```

Notice that `_initialize()` did not need to wait for a frame: `HTTPClient` is not a node. The chunked response has a body length of `-1`, because the server did not know it in advance. `HTTPClient` decodes chunked transfer encoding for you, but it does **not** decompress gzip (only `HTTPRequest` does); if you send `Accept-Encoding: gzip` yourself, you get compressed bytes and can decompress them with `PackedByteArray.decompress_dynamic(-1, FileAccess.COMPRESSION_GZIP)`.

## 7. Crypto, certificates and TLS

TLS (Transport Layer Security, the "S" in HTTPS and WSS) does two jobs: it **encrypts** the connection, and it lets the client **verify** that it talks to the right server. Verification is where people get stuck, so it helps to know the pieces:

- A **key pair**: a private key that only the server knows, and a public key that anyone may see. Godot's `CryptoKey` holds either.
- A **certificate** (`X509Certificate`): the public key plus a name (the *common name*, `CN`, for example `CN=game.example.com`), validity dates, and a signature. A *certificate authority* (CA) signs certificates; a **self-signed** certificate is signed by its own key.
- A **trust store**: the list of CA certificates the client believes. Godot ships Mozilla's CA bundle inside the engine, so `https://` URLs of real websites work out of the box. You can replace the bundle with the project setting `network/tls/certificate_bundle_override` (a `.crt` file with PEM certificates).

During the handshake the server sends its certificate; the client checks that a trusted CA signed it (or that it *is* a trusted certificate), that it is valid now, and that its name matches the host name the client wanted. If any check fails, the handshake fails.

`TLSOptions` packages these choices, and every TLS-capable class accepts one (`HTTPRequest.set_tls_options()`, `HTTPClient.connect_to_host()`, `WebSocketPeer.connect_to_url()`, `StreamPeerTLS`, `PacketPeerDTLS`, `ENetConnection.dtls_*`, `WebSocketMultiplayerPeer`):

| Constructor | Meaning |
|---|---|
| `TLSOptions.client()` | Normal client: verify against the built-in CA bundle and the host name. The default when you pass nothing |
| `TLSOptions.client(cert_chain)` | Verify against *your* trusted certificate(s) instead, for a private CA or a self-signed server certificate (certificate pinning) |
| `TLSOptions.client(cert_chain, "name")` | Same, and expect the name `name` instead of the host you connected to (useful when you connect by IP address) |
| `TLSOptions.client_unsafe()` | Encrypt but **do not verify** anything. For local tests only: anyone in the middle can impersonate the server |
| `TLSOptions.server(key, cert)` | Server side: the private key and the certificate (chain) to present |

The `Crypto` class creates keys and certificates, and also does the other everyday cryptography: random bytes, hashing, HMAC, signing and RSA encryption.

```gdscript
# file: net/crypto_basics.gd
extends SceneTree


func _initialize() -> void:
	var crypto := Crypto.new()

	# Key pair and self-signed certificate (valid 2026-2036) for "localhost".
	var key: CryptoKey = crypto.generate_rsa(2048)
	var cert: X509Certificate = crypto.generate_self_signed_certificate(
			key, "CN=localhost,O=G12 Games,C=IT", "20260101000000", "20360101000000")
	key.save("user://server.key")          # PEM text; keep private keys out of your game files!
	cert.save("user://server.crt")
	print("key: ", key.save_to_string().get_slice("\n", 0))
	print("public key only: ", key.save_to_string(true).get_slice("\n", 0))
	print("cert: ", cert.save_to_string().get_slice("\n", 0))

	# Loading them back.
	var loaded := X509Certificate.new()
	print("load cert: ", error_string(loaded.load("user://server.crt")))

	# Secure random bytes (use these for tokens and keys, never randi()).
	print("random bytes: ", crypto.generate_random_bytes(16).size())

	# Hashing: one-shot helpers on String and PackedByteArray, or HashingContext for streams.
	print("sha256('hello'): ", "hello".sha256_text().left(16), "...")
	var ctx := HashingContext.new()
	ctx.start(HashingContext.HASH_SHA256)
	ctx.update("hel".to_utf8_buffer())
	ctx.update("lo".to_utf8_buffer())
	print("streamed:        ", ctx.finish().hex_encode().left(16), "...")

	# HMAC: proves a message came from someone who knows the shared secret.
	var secret := "server-secret".to_utf8_buffer()
	var message := "score=9000;player=alice".to_utf8_buffer()
	var mac := crypto.hmac_digest(HashingContext.HASH_SHA256, secret, message)
	var tampered := crypto.hmac_digest(HashingContext.HASH_SHA256, secret, "score=9999;player=alice".to_utf8_buffer())
	# Compare MACs in constant time, so an attacker cannot learn them byte by byte.
	print("hmac matches itself: ", crypto.constant_time_compare(mac, mac))
	print("hmac of tampered message matches: ", crypto.constant_time_compare(mac, tampered))

	# Signatures: sign a hash with the private key, verify with the public key.
	var digest := "patch-1.4.2.pck".sha256_buffer()
	var signature := crypto.sign(HashingContext.HASH_SHA256, digest, key)
	var public_key := CryptoKey.new()
	public_key.load_from_string(key.save_to_string(true), true)
	print("signature valid: ", crypto.verify(HashingContext.HASH_SHA256, digest, signature, public_key))

	# RSA encryption works only for small data (a few hundred bytes), e.g. a session key.
	var ciphertext := crypto.encrypt(public_key, "session-key-123".to_utf8_buffer())
	print("decrypted: ", crypto.decrypt(key, ciphertext).get_string_from_utf8())
	quit()
```

```console
$ godot --headless --no-header --path net --script res://crypto_basics.gd
key: -----BEGIN RSA PRIVATE KEY-----
public key only: -----BEGIN PUBLIC KEY-----
cert: -----BEGIN CERTIFICATE-----
load cert: OK
random bytes: 16
sha256('hello'): 2cf24dba5fb0a30e...
streamed:        2cf24dba5fb0a30e...
hmac matches itself: true
hmac of tampered message matches: false
signature valid: true
decrypted: session-key-123
```

For bulk encryption use `AESContext` (AES-ECB or AES-CBC with a key of 16 or 32 bytes); for encrypted save files, `FileAccess.open_encrypted_with_pass()` is simpler ([guide 04](04-resources-data-and-saving.md)).

### A TLS echo server and client in Godot

`StreamPeerTLS` wraps any `StreamPeer` (usually a `StreamPeerTCP`) in TLS. The server calls `accept_stream(tcp, TLSOptions.server(key, cert))`, the client calls `connect_to_stream(tcp, common_name, TLSOptions.client(...))`. Both then `poll()` until the status is `STATUS_CONNECTED`, and read and write as with plain TCP. To keep the example short, server and client live in the same process, and three clients try to connect with different trust settings:

```gdscript
# file: net/tls_echo.gd
extends SceneTree

const PORT := 57121

var key := CryptoKey.new()
var cert := X509Certificate.new()
var server := TCPServer.new()
var sessions: Array[StreamPeerTLS] = []   # server side, one per accepted client


func _initialize() -> void:
	# Reuse the key and certificate written by crypto_basics.gd.
	key.load("user://server.key")
	cert.load("user://server.crt")
	server.listen(PORT, "127.0.0.1")

	await try_client("pinned certificate", TLSOptions.client(cert))
	await try_client("default CA bundle", TLSOptions.client())
	await try_client("unsafe (no checks)", TLSOptions.client_unsafe())
	quit()


## Accept new TCP connections, wrap them in TLS, and echo what they send in upper case.
func serve() -> void:
	while server.is_connection_available():
		var tls := StreamPeerTLS.new()
		tls.accept_stream(server.take_connection(), TLSOptions.server(key, cert))
		sessions.append(tls)
	# Forget sessions that failed or were closed (polling them would print errors).
	sessions = sessions.filter(func(t: StreamPeerTLS) -> bool:
		return t.get_status() in [StreamPeerTLS.STATUS_HANDSHAKING, StreamPeerTLS.STATUS_CONNECTED])
	for tls in sessions:
		tls.poll()
		if tls.get_status() == StreamPeerTLS.STATUS_CONNECTED and tls.get_available_bytes() > 0:
			var text := tls.get_utf8_string(tls.get_available_bytes())
			tls.put_data(text.to_upper().to_utf8_buffer())


func try_client(label: String, options: TLSOptions) -> void:
	var tcp := StreamPeerTCP.new()
	tcp.connect_to_host("127.0.0.1", PORT)
	var tls := StreamPeerTLS.new()
	var connected := false
	for frame in 120:                      # give up after about 2 seconds
		serve()
		tcp.poll()
		if tcp.get_status() == StreamPeerTCP.STATUS_CONNECTED and tls.get_status() == StreamPeerTLS.STATUS_DISCONNECTED:
			# Wrap only once TCP is connected. "localhost" is the name we expect in the certificate.
			tls.connect_to_stream(tcp, "localhost", options)
		tls.poll()
		var status := tls.get_status()
		if status == StreamPeerTLS.STATUS_CONNECTED:
			connected = true
			break
		if status == StreamPeerTLS.STATUS_ERROR or status == StreamPeerTLS.STATUS_ERROR_HOSTNAME_MISMATCH:
			break
		await process_frame
	if not connected:
		print("%-20s -> handshake failed (status %d)" % [label, tls.get_status()])
		return
	tls.put_data("hello over tls".to_utf8_buffer())
	for frame in 60:
		serve()
		tls.poll()
		if tls.get_available_bytes() > 0:
			print("%-20s -> %s" % [label, tls.get_utf8_string(tls.get_available_bytes())])
			break
		await process_frame
	tls.disconnect_from_stream()
```

```console
$ godot --headless --no-header --path net --script res://tls_echo.gd
pinned certificate   -> HELLO OVER TLS
ERROR: TLS handshake error: -9984
   at: _do_handshake (modules/mbedtls/stream_peer_mbedtls.cpp:91)
   GDScript backtrace (most recent call first):
       [0] try_client (res://tls_echo.gd:51)
mbedtls error: returned -0x2700

default CA bundle    -> handshake failed (status 3)
mbedtls error: returned -0x7180

unsafe (no checks)   -> HELLO OVER TLS
```

Read the three results as three lessons. *Pinning* the certificate (passing it as the trusted chain) is the right way to use a self-signed certificate: the client trusts exactly that certificate and nothing else. The *default* options refuse a self-signed certificate, because no CA in the bundle signed it; the error lines are what you see in your own game when a server's certificate is wrong. *Unsafe* works, but it would also accept an attacker's certificate. The numbers in the error lines are mbedTLS error codes (mbedTLS is the TLS library inside Godot): `-0x2700` (`-9984`) is `MBEDTLS_ERR_X509_CERT_VERIFY_FAILED` on the client, "the certificate is not trusted"; `-0x7180` is the server's side of the same story, "the client sent a fatal alert and closed". Search for the hexadecimal code when you meet a new one.

### HTTPS with a pinned certificate

The same certificate can serve a non-Godot server. This Python HTTPS server uses the key and certificate Godot generated, and `HTTPRequest` trusts only that certificate. Because the client connects to `127.0.0.1` but the certificate says `localhost`, the client passes the expected name as the second argument of `TLSOptions.client()`:

```python
# file: net/tools/https_server.py
"""HTTPS variant of the API server. Usage: python3 https_server.py PORT CERT KEY"""
import json, ssl, sys
from http.server import BaseHTTPRequestHandler, HTTPServer

class Handler(BaseHTTPRequestHandler):
    def log_message(self, *args):
        pass

    def do_GET(self):
        body = json.dumps({"secure": True, "path": self.path}).encode()
        self.send_response(200)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

httpd = HTTPServer(("127.0.0.1", int(sys.argv[1])), Handler)
ctx = ssl.SSLContext(ssl.PROTOCOL_TLS_SERVER)
ctx.load_cert_chain(sys.argv[2], sys.argv[3])
httpd.socket = ctx.wrap_socket(httpd.socket, server_side=True)
httpd.serve_forever()
```

```gdscript
# file: net/https_get.gd
extends SceneTree


func get_with(label: String, options: TLSOptions) -> void:
	var http := HTTPRequest.new()
	if options != null:
		http.set_tls_options(options)
	root.add_child(http)
	http.request("https://127.0.0.1:57122/status")
	var r: Array = await http.request_completed
	print("%s: result=%s status=%d body=%s" % [label, ApiClient.result_name(r[0]), r[1], r[3].get_string_from_utf8()])
	http.queue_free()


func _initialize() -> void:
	await process_frame
	var cert := X509Certificate.new()
	cert.load("user://server.crt")
	await get_with("pinned", TLSOptions.client(cert, "localhost"))
	await get_with("default", null)
	quit()
```

The key and certificate are in `user://`, which for this project is `~/.local/share/godot/app_userdata/G12 Net/` on Linux (`%APPDATA%\Godot\app_userdata\G12 Net\` on Windows):

```console
$ python3 net/tools/https_server.py 57122 "$HOME/.local/share/godot/app_userdata/G12 Net/server.crt" "$HOME/.local/share/godot/app_userdata/G12 Net/server.key" &
$ curl -s --cacert "$HOME/.local/share/godot/app_userdata/G12 Net/server.crt" https://localhost:57122/ping
{"secure": true, "path": "/ping"}
$ godot --headless --no-header --path net --script res://https_get.gd
pinned: result=RESULT_SUCCESS status=200 body={"secure": true, "path": "/status"}
ERROR: TLS handshake error: -9984
   at: _do_handshake (modules/mbedtls/stream_peer_mbedtls.cpp:91)
mbedtls error: returned -0x2700

default: result=RESULT_TLS_HANDSHAKE_ERROR status=0 body=
```

For a real server, get a certificate from a public CA (Let's Encrypt is free) and the default `TLSOptions.client()` just works, on every platform. Keep pinning for private infrastructure (your own game server with your own CA), and never ship `client_unsafe()`.

## 8. TCP: StreamPeerTCP and TCPServer

TCP gives you a **reliable, ordered stream of bytes** between two programs. Reliable and ordered: every byte arrives, once, in order, or the connection breaks. *Stream*: there are no message boundaries. If the client writes `"abc"` and then `"def"`, the server may read `"abcdef"` in one go, or `"ab"` and then `"cdef"`. Every TCP protocol therefore needs **framing**: a way to know where a message ends (a length prefix, or a delimiter such as a newline).

The Godot classes:

- `TCPServer`: `listen(port, bind_address)`, then `is_connection_available()` and `take_connection()` each frame. It returns a `StreamPeerTCP` per client.
- `StreamPeerTCP`: `connect_to_host(host, port)`, then `poll()` every frame and check `get_status()` (`STATUS_NONE`, `STATUS_CONNECTING`, `STATUS_CONNECTED`, `STATUS_ERROR`). As a `StreamPeer` it reads and writes bytes and typed values (`put_u32`, `put_utf8_string`, `put_var`…). `set_no_delay(true)` disables Nagle's algorithm (the OS otherwise waits a little to merge small writes into one packet; turn it off for small, latency-sensitive messages).
- `PacketPeerStream`: wraps any `StreamPeer` and turns it into a `PacketPeer`, by adding a length prefix to every packet. With it, you get messages back exactly as they were sent.

A word of warning about the `get_*` methods of `StreamPeer` on a socket: `get_u32()`, `get_utf8_string()` and friends **wait** until enough bytes have arrived. On a TCP socket that blocks the main thread. Always check `get_available_bytes()` first, use `get_partial_data()`, or let `PacketPeerStream` do the framing.

This server accepts any number of clients and answers a tiny command protocol. It is a separate process that runs until its last client leaves:

```gdscript
# file: net/tcp_server.gd
extends SceneTree
## Command server: "ADD a b", "UPPER text", "BYE". One PacketPeerStream per client.

const PORT := 57123

var server := TCPServer.new()
var clients: Array[PacketPeerStream] = []
var served := 0


func _initialize() -> void:
	var err := server.listen(PORT, "127.0.0.1")    # never "*" in tests: that is every interface
	print("server: listening" if err == OK else "server: listen failed: " + error_string(err))


## MainLoop calls _process every frame; returning true ends the program.
func _process(_delta: float) -> bool:
	if server.is_connection_available():
		var tcp := server.take_connection()
		var peer := PacketPeerStream.new()
		peer.stream_peer = tcp
		clients.append(peer)
		print("server: client connected from %s" % tcp.get_connected_host())

	for peer: PacketPeerStream in clients.duplicate():   # a copy: we erase while iterating
		var tcp := peer.stream_peer as StreamPeerTCP
		tcp.poll()
		while peer.get_available_packet_count() > 0:
			var line := peer.get_packet().get_string_from_utf8()
			var reply := handle(line)
			print("server: got %-14s -> %s" % ["'" + line + "'", reply])
			peer.put_packet(reply.to_utf8_buffer())
		if tcp.get_status() != StreamPeerTCP.STATUS_CONNECTED:
			print("server: client left")
			clients.erase(peer)
			served += 1
	return served >= 1 and clients.is_empty()        # quit after the first client is done


func handle(line: String) -> String:
	var words := line.split(" ", false, 1)
	match words[0]:
		"ADD":
			var nums := words[1].split(" ")
			return str(int(nums[0]) + int(nums[1]))
		"UPPER":
			return words[1].to_upper()
		"BYE":
			return "bye"
	return "ERROR unknown command"
```

The client connects, waits for the connection, sends its commands, and prints each answer. It also shows that `PacketPeerStream` keeps message boundaries even though three messages are written back to back:

```gdscript
# file: net/tcp_client.gd
extends SceneTree

var tcp := StreamPeerTCP.new()
var peer := PacketPeerStream.new()
var pending := ["ADD 2 40", "UPPER hello tcp", "JUMP", "BYE"]
var answers := 0
var sent := false


func _initialize() -> void:
	tcp.connect_to_host("127.0.0.1", 57123)
	tcp.set_no_delay(true)
	peer.stream_peer = tcp


func _process(_delta: float) -> bool:
	if Engine.get_process_frames() > 600:           # safety net: never hang for more than 10 s
		print("client: timeout")
		return true
	tcp.poll()
	match tcp.get_status():
		StreamPeerTCP.STATUS_CONNECTING:
			return false
		StreamPeerTCP.STATUS_ERROR, StreamPeerTCP.STATUS_NONE:
			print("client: connection failed or closed")
			return true
	if not sent:
		print("client: connected to %s:%d" % [tcp.get_connected_host(), tcp.get_connected_port()])
		for command: String in pending:          # all four at once: framing keeps them apart
			peer.put_packet(command.to_utf8_buffer())
		sent = true
	while peer.get_available_packet_count() > 0:
		print("client: answer '%s'" % peer.get_packet().get_string_from_utf8())
		answers += 1
	if answers == pending.size():
		tcp.disconnect_from_host()
		return true
	return false
```

```console
$ godot --headless --no-header --path net --script res://tcp_server.gd > tcp_server.log 2>&1 &
$ sh net/tools/wait_for.sh tcp_server.log "server: listening"
$ godot --headless --no-header --path net --script res://tcp_client.gd
client: connected to 127.0.0.1:57123
client: answer '42'
client: answer 'HELLO TCP'
client: answer 'ERROR unknown command'
client: answer 'bye'
$ sh net/tools/wait_for.sh tcp_server.log "client left"
$ cat tcp_server.log
server: listening
server: client connected from 127.0.0.1
server: got 'ADD 2 40'     -> 42
server: got 'UPPER hello tcp' -> HELLO TCP
server: got 'JUMP'         -> ERROR unknown command
server: got 'BYE'          -> bye
server: client left
```

A real server keeps running and serves many clients; here it quits after its first client so the example ends. Things to take from it:

- **The OS picks the client's port** (an *ephemeral* port); `get_connected_port()` on the server side would show a random number, which is why it is not printed.
- **Disconnects are noticed by polling.** When the client closes, the server's `poll()` changes the status to `STATUS_NONE` (closed cleanly) or `STATUS_ERROR`. If a client's machine simply disappears (cable pulled, Wi-Fi lost), TCP may not notice for minutes: real protocols add their own *heartbeat* messages and a timeout.
- **Connecting to a port with no server** gives `STATUS_ERROR` quickly on `127.0.0.1`. On the internet, a firewall that drops packets makes `STATUS_CONNECTING` last until `network/limits/tcp/connect_timeout_seconds` (30 s by default).

`StreamPeerUDS` and `UDSServer` (Unix domain sockets, Linux and macOS only) have the same API with a file path instead of host and port: `server.listen("/tmp/game.sock")`, `peer.connect_to_host("/tmp/game.sock")`. They are useful to talk to local tools and launchers without opening a network port. Both TCP and UDS classes inherit from the common bases `StreamPeerSocket` and `SocketServer`.

## 9. Binary protocols with StreamPeerBuffer

Text protocols (JSON, lines of text) are easy to debug but large and slow to parse. Game traffic is usually **binary**: a few bytes for a message type, then fixed-size fields. `StreamPeerBuffer` is a `StreamPeer` that reads and writes an in-memory `PackedByteArray`, with a cursor (`seek()`, `get_position()`), so you can build and parse binary messages with the same `put_*`/`get_*` methods you use on sockets. Set `big_endian = true` when the other side expects network byte order (most non-Godot protocols); Godot's default is little-endian.

```gdscript
# file: net/binary_protocol.gd
extends SceneTree
## A compact "player state" message, encoded three ways.

enum Msg { PLAYER_STATE = 1, CHAT = 2 }


func encode_state(id: int, pos: Vector2, health: int, crouching: bool) -> PackedByteArray:
	var buf := StreamPeerBuffer.new()
	buf.put_u8(Msg.PLAYER_STATE)     # 1 byte: message type
	buf.put_u16(id)                  # 2 bytes: player id (0..65535)
	buf.put_float(pos.x)             # 4 bytes: 32-bit float (Godot floats are 64-bit!)
	buf.put_float(pos.y)             # 4 bytes
	buf.put_u8(health)               # 1 byte: 0..255
	buf.put_u8(1 if crouching else 0)
	return buf.data_array


func decode(bytes: PackedByteArray) -> Dictionary:
	var buf := StreamPeerBuffer.new()
	buf.data_array = bytes           # the cursor starts at 0
	var type := buf.get_u8()
	match type:
		Msg.PLAYER_STATE:
			return {"type": "state", "id": buf.get_u16(), "pos": Vector2(buf.get_float(), buf.get_float()),
					"health": buf.get_u8(), "crouching": buf.get_u8() == 1}
		Msg.CHAT:
			return {"type": "chat", "text": buf.get_utf8_string()}
	return {"type": "unknown %d" % type}


func _initialize() -> void:
	var packet := encode_state(513, Vector2(10.5, -3.25), 87, true)
	print("custom encoding: %d bytes: %s" % [packet.size(), packet.hex_encode()])
	print("decoded: ", decode(packet))

	# The same data with Godot's generic serialization (type tags, 64-bit floats when needed).
	var as_var := var_to_bytes([513, Vector2(10.5, -3.25), 87, true])
	print("var_to_bytes:    %d bytes" % as_var.size())
	var as_json := JSON.stringify({"id": 513, "x": 10.5, "y": -3.25, "health": 87, "crouching": true})
	print("JSON:            %d bytes" % as_json.length())

	# Strings: put_utf8_string writes a 32-bit length, then the UTF-8 bytes.
	var chat := StreamPeerBuffer.new()
	chat.put_u8(Msg.CHAT)
	chat.put_utf8_string("ciao, è tardi")
	print("chat: ", chat.data_array.size(), " bytes -> ", decode(chat.data_array))

	# Byte order: the same u32 in little-endian (Godot default) and big-endian (network order).
	var le := StreamPeerBuffer.new()
	le.put_u32(0x01020304)
	var be := StreamPeerBuffer.new()
	be.big_endian = true
	be.put_u32(0x01020304)
	print("little-endian: ", le.data_array.hex_encode(), "  big-endian: ", be.data_array.hex_encode())

	# PackedByteArray has encode_*/decode_* methods for fixed offsets, without a cursor.
	var raw := PackedByteArray()
	raw.resize(6)
	raw.encode_u16(0, 513)
	raw.encode_float(2, 10.5)
	print("encode_u16/float: ", raw.hex_encode(), " -> ", raw.decode_u16(0), ", ", raw.decode_float(2))

	# Precision: put_float stores 32 bits, so 0.1 comes back slightly different.
	var f := StreamPeerBuffer.new()
	f.put_float(0.1)
	f.put_double(0.1)
	f.seek(0)
	print("float32 0.1 -> %.10f   float64 0.1 -> %.10f" % [f.get_float(), f.get_double()])

	# Compression pays off for big, repetitive payloads (a level, a snapshot), not for tiny messages.
	var big := PackedByteArray()
	for i in 200:
		big.append_array(packet)
	var zipped := big.compress(FileAccess.COMPRESSION_ZSTD)
	print("200 states: %d bytes, zstd: %d bytes, round trip ok: %s" % [big.size(), zipped.size(),
			zipped.decompress(big.size(), FileAccess.COMPRESSION_ZSTD) == big])
	quit()
```

```console
$ godot --headless --no-header --path net --script res://binary_protocol.gd
custom encoding: 13 bytes: 01010200002841000050c05701
decoded: { "type": "state", "id": 513, "pos": (10.5, -3.25), "health": 87, "crouching": true }
var_to_bytes:    44 bytes
JSON:            58 bytes
chat: 19 bytes -> { "type": "chat", "text": "ciao, è tardi" }
little-endian: 04030201  big-endian: 01020304
encode_u16/float: 010200002841 -> 513, 10.5
float32 0.1 -> 0.1000000015   float64 0.1 -> 0.1000000000
200 states: 2600 bytes, zstd: 31 bytes, round trip ok: true
```

13 bytes, against 44 for `var_to_bytes` and 58 for JSON. (The zstd line is flattering because the 200 states are identical; real snapshots compress less.) At 20 updates per second for 16 players, that difference is the difference between a game that fits on a mobile connection and one that does not. Three rules for binary protocols:

1. **Validate everything you read.** A malicious or buggy peer can send a truncated packet or a length of 2 billion. Check `get_available_bytes()` before reading, cap string lengths, and check value ranges.
2. **Never decode objects from the network.** `bytes_to_var_with_objects()`, `get_var(true)` and `put_var(x, true)` can create objects with scripts, which means remote code execution. The plain `bytes_to_var()` and `get_var()` refuse objects, which is why they are the default.
3. **Version your protocol.** Put a protocol version in the first message (the handshake), so old clients get a clear "please update" instead of garbage.

## 10. UDP: PacketPeerUDP and UDPServer

UDP sends **datagrams**: independent packets, each delivered whole or not at all, possibly out of order, possibly twice. There is no connection, no retransmission, no congestion control. That sounds bad, but for fast games it is what you want: a lost position update is better skipped than resent late, because the next update is already on its way. Libraries such as ENet (next sections) add optional reliability and ordering on top of UDP.

- `PacketPeerUDP`: `bind(port)` to receive on a port, `set_dest_address(host, port)` then `put_packet()` to send, `get_packet()` with `get_packet_ip()`/`get_packet_port()` to know the sender. `connect_to_host(host, port)` makes it a "connected" UDP socket: it then only receives packets from that address (it does not contact anyone; UDP has no handshake).
- `UDPServer`: a helper that makes UDP look like TCP: `listen(port)`, `poll()`, and `take_connection()` returns one `PacketPeerUDP` per remote address that has sent something. It does no handshake either: a "connection" is just a new sender address.
- Packets larger than the path MTU (about 1500 bytes on Ethernet, minus headers, so keep game packets under about 1200 bytes) are fragmented by IP, and losing any fragment loses the whole packet.

```gdscript
# file: net/udp_demo.gd
extends SceneTree

const PORT := 57124

var server := UDPServer.new()
var peers: Array[PacketPeerUDP] = []
var alice := PacketPeerUDP.new()
var bob := PacketPeerUDP.new()


func _initialize() -> void:
	server.listen(PORT, "127.0.0.1")
	for client: PacketPeerUDP in [alice, bob]:
		client.connect_to_host("127.0.0.1", PORT)   # sets the destination; also filters replies

	# Three datagrams from alice, one from bob. Each arrives as its own packet.
	for text: String in ["alice: hi", "alice: pos 1,2", "alice: pos 1,3"]:
		alice.put_packet(text.to_utf8_buffer())
	bob.put_packet("bob: hello".to_utf8_buffer())

	for frame in 30:
		server.poll()                                  # UDPServer needs polling
		while server.is_connection_available():
			var peer := server.take_connection()
			peers.append(peer)
			print("server: new peer (", peer.get_packet_ip(), ")")
		for peer in peers:
			while peer.get_available_packet_count() > 0:
				var text := peer.get_packet().get_string_from_utf8()
				print("server: received '%s'" % text)
				peer.put_packet(("ack " + text.get_slice(": ", 1)).to_utf8_buffer())
		await process_frame

	for client: PacketPeerUDP in [alice, bob]:
		var acks: Array[String] = []
		while client.get_available_packet_count() > 0:
			acks.append(client.get_packet().get_string_from_utf8())
		print("client got: ", acks)
	quit()
```

```console
$ godot --headless --no-header --path net --script res://udp_demo.gd
server: new peer (127.0.0.1)
server: new peer (127.0.0.1)
server: received 'alice: hi'
server: received 'alice: pos 1,2'
server: received 'alice: pos 1,3'
server: received 'bob: hello'
client got: ["ack hi", "ack pos 1,2", "ack pos 1,3"]
client got: ["ack hello"]
```

On `127.0.0.1` nothing gets lost or reordered, so the output is stable; on a real network, any of those lines could be missing. Do not test UDP game code only on localhost: Linux can simulate a bad network with `tc qdisc add dev lo root netem loss 5% delay 80ms 20ms` (needs root; `tc qdisc del dev lo root` removes it), and tools such as clumsy do the same on Windows.

**LAN discovery** is the classic use of plain UDP in games: the host sends a small "I am a server" packet to the broadcast address every second, and clients listen on a known port. Broadcast needs `set_broadcast_enabled(true)` and the client must bind to all interfaces, so this snippet was not run here (this guide binds only to `127.0.0.1`):

```gdscript
# Host (one script): announce the game once per second (call from a Timer).
var announcer := PacketPeerUDP.new()

func _ready() -> void:
	announcer.set_broadcast_enabled(true)
	announcer.set_dest_address("255.255.255.255", 57125)

func _on_announce_timer_timeout() -> void:
	announcer.put_packet(JSON.stringify({"game": "G12", "name": "Room 1", "port": 57126}).to_utf8_buffer())
```

```gdscript
# Client (another script): listen for announcements.
var listener := PacketPeerUDP.new()

func _ready() -> void:
	listener.bind(57125)            # all interfaces, so broadcasts are received

func _process(_delta: float) -> void:
	while listener.get_available_packet_count() > 0:
		var info: Variant = JSON.parse_string(listener.get_packet().get_string_from_utf8())
		print("found server at ", listener.get_packet_ip(), ": ", info)
```

Wi-Fi access points and mobile platforms often filter broadcast; multicast (`join_multicast_group()`) and, on Android, a multicast lock are the usual alternatives.

## 11. WebSockets: WebSocketPeer client and server

A WebSocket is a message-based, reliable, ordered connection that starts as an HTTP request and then "upgrades". Because it looks like HTTP to proxies and firewalls, and because browsers support it, it is the protocol of choice for **Web exports**, for talking to web back ends (chat, matchmaking, live events), and for anything that must pass through corporate networks. Messages keep their boundaries (no framing to do), and each is either **text** (UTF-8) or **binary**. Use `wss://` for TLS.

`WebSocketPeer` is both the client and, with a little help from `TCPServer`, the server:

| | Client | Server |
|---|---|---|
| Open | `connect_to_url("ws://host:port/path", tls_options)` | `TCPServer.take_connection()`, then `WebSocketPeer.accept_stream(tcp)` (or a `StreamPeerTLS` for `wss://`) |
| Pump | `poll()` every frame | `poll()` every frame, per client |
| State | `get_ready_state()`: `STATE_CONNECTING`, `STATE_OPEN`, `STATE_CLOSING`, `STATE_CLOSED` | same |
| Send | `send_text(string)`, `send(bytes, WRITE_MODE_BINARY)`, `put_packet(bytes)` (binary) | same |
| Receive | `get_available_packet_count()`, `get_packet()`, `was_string_packet()` | same |
| Close | `close(code, reason)`; read `get_close_code()`, `get_close_reason()` when `STATE_CLOSED` | same |

Useful properties: `supported_protocols` (WebSocket sub-protocols to offer or accept), `handshake_headers` (extra HTTP headers, for example a session token), `heartbeat_interval` (send ping frames every N seconds, which keeps NAT mappings and proxies from closing an idle connection), and `inbound_buffer_size`/`outbound_buffer_size`/`max_queued_packets` (raise them for large messages).

The server below is a chat room: it broadcasts every text message to all clients, answers binary messages with their size, and closes politely when asked:

```gdscript
# file: net/ws_server.gd
extends SceneTree

const PORT := 57125

var tcp_server := TCPServer.new()
var peers: Array[WebSocketPeer] = []
var finished := 0


func _initialize() -> void:
	tcp_server.listen(PORT, "127.0.0.1")
	print("ws server: listening")


func _process(_delta: float) -> bool:
	while tcp_server.is_connection_available():
		var ws := WebSocketPeer.new()
		ws.supported_protocols = ["chat.v1"]
		ws.accept_stream(tcp_server.take_connection())   # performs the HTTP upgrade
		peers.append(ws)

	for ws: WebSocketPeer in peers.duplicate():
		var was_open := ws.get_ready_state() == WebSocketPeer.STATE_OPEN
		ws.poll()
		var state := ws.get_ready_state()
		if state == WebSocketPeer.STATE_OPEN and not was_open:
			print("ws server: client open, protocol '%s'" % ws.get_selected_protocol())
		while ws.get_available_packet_count() > 0:
			var packet := ws.get_packet()
			if ws.was_string_packet():
				var text := packet.get_string_from_utf8()
				print("ws server: text '%s'" % text)
				if text == "/quit":
					ws.close(4000, "see you")       # 4000-4999: free for applications
				else:
					for other in peers:
						other.send_text("[chat] " + text)
			else:
				print("ws server: binary message of %d bytes" % packet.size())
				ws.send(var_to_bytes({"size": packet.size()}))
		if state == WebSocketPeer.STATE_CLOSED:
			print("ws server: closed, code %d" % ws.get_close_code())
			peers.erase(ws)
			finished += 1
	return finished >= 1 and peers.is_empty()
```

```gdscript
# file: net/ws_client.gd
extends SceneTree

var ws := WebSocketPeer.new()
var said_hello := false


func _initialize() -> void:
	ws.supported_protocols = ["chat.v1"]
	ws.handshake_headers = ["X-Player: alice"]
	var err := ws.connect_to_url("ws://127.0.0.1:57125/chat")
	print("client: connect_to_url -> ", error_string(err))


func _process(_delta: float) -> bool:
	if Engine.get_process_frames() > 600:
		print("client: timeout")
		return true
	ws.poll()
	var state := ws.get_ready_state()
	if state == WebSocketPeer.STATE_OPEN and not said_hello:
		said_hello = true
		print("client: open, protocol '%s'" % ws.get_selected_protocol())
		ws.send_text("hello everyone")
		ws.send(PackedByteArray([1, 2, 3, 4, 5]))   # binary by default
	while ws.get_available_packet_count() > 0:
		var packet := ws.get_packet()
		if ws.was_string_packet():
			print("client: text   ", packet.get_string_from_utf8())
		else:
			print("client: binary ", bytes_to_var(packet))
			ws.send_text("/quit")                 # got both answers: ask the server to close
	if state == WebSocketPeer.STATE_CLOSED:
		print("client: closed by server, code %d, reason '%s'" % [ws.get_close_code(), ws.get_close_reason()])
		return true
	return false
```

```console
$ godot --headless --no-header --path net --script res://ws_server.gd > ws_server.log 2>&1 &
$ sh net/tools/wait_for.sh ws_server.log "listening"
$ godot --headless --no-header --path net --script res://ws_client.gd
client: connect_to_url -> OK
client: open, protocol 'chat.v1'
client: text   [chat] hello everyone
client: binary { "size": 5 }
client: closed by server, code 4000, reason 'see you'
$ sh net/tools/wait_for.sh ws_server.log "closed"
$ cat ws_server.log
ws server: listening
ws server: client open, protocol 'chat.v1'
ws server: text 'hello everyone'
ws server: binary message of 5 bytes
ws server: text '/quit'
ws server: closed, code 4000
```

Notes:

- **Close codes** follow RFC 6455: 1000 is a normal close, 1001 "going away", 1006 "abnormal" (the connection dropped without a close frame; you never send it yourself), 4000–4999 are for your application. Always read `get_close_code()` when the state becomes `STATE_CLOSED`, to tell a kick from a crash.
- **Do not close in the same frame as your last messages.** In a first version of this example the client sent `hello everyone`, the binary message and `/quit` together; the server answered all three in one frame (chat line, size reply, `close()`), and the client saw only the close: the two replies were lost. Close after the other side has acknowledged, or at least a frame later, and check `get_current_outbound_buffered_amount()` is `0`.
- **The server side needs nothing but Godot.** A web server such as nginx can sit in front of it and terminate TLS (it then forwards plain `ws://` to Godot). Alternatively, pass a `StreamPeerTLS` that you accepted with `TLSOptions.server(key, cert)` to `accept_stream()`.
- On the **Web export**, `WebSocketPeer` uses the browser's WebSocket. The browser controls some details: `handshake_headers` cannot be set, and pages served over `https://` can only open `wss://` connections.

## 12. ENetConnection: reliable UDP by hand

ENet is a small C library that adds what games need on top of UDP: connections, **channels** (independent ordered streams, so a lost chat message does not hold back movement data), and per-packet choice between reliable and unreliable delivery, plus fragmentation, bandwidth throttling and RTT measurement. Godot's high-level multiplayer uses it through `ENetMultiplayerPeer`; `ENetConnection` and `ENetPacketPeer` expose it directly, when you want ENet's transport with your own protocol (for example to talk to a non-Godot ENet server).

The ENet model:

- A **host** (`ENetConnection`) is one UDP socket. `create_host_bound(address, port, max_peers, max_channels)` for a server, `create_host(max_peers, max_channels)` for a client (random local port).
- `connect_to_host(address, port, channels)` returns an `ENetPacketPeer` immediately, in `STATE_CONNECTING`.
- `service(timeout_ms)` sends and receives, and returns **one event** as `[type, peer, data, channel]`: `EVENT_CONNECT`, `EVENT_DISCONNECT`, `EVENT_RECEIVE`, `EVENT_NONE` or `EVENT_ERROR`. Call it in a loop until it returns `EVENT_NONE`, every frame.
- `peer.send(channel, bytes, flags)` with `ENetPacketPeer.FLAG_RELIABLE`, `FLAG_UNSEQUENCED` (unreliable and unordered), `FLAG_UNRELIABLE_FRAGMENT`, or `0` (unreliable but sequenced: late packets are dropped, never delivered out of order).

```gdscript
# file: net/enet_raw.gd
extends SceneTree

const PORT := 57126
const CH_RELIABLE := 0
const CH_STATE := 1

var server := ENetConnection.new()
var client := ENetConnection.new()
var log_lines: Array[String] = []


func _initialize() -> void:
	print("server host: ", error_string(server.create_host_bound("127.0.0.1", PORT, 8, 2)))
	print("client host: ", error_string(client.create_host(1, 2)))
	server.compress(ENetConnection.COMPRESS_RANGE_CODER)
	client.compress(ENetConnection.COMPRESS_RANGE_CODER)  # both sides must agree
	var to_server := client.connect_to_host("127.0.0.1", PORT, 2)
	print("client peer state: ", to_server.get_state() == ENetPacketPeer.STATE_CONNECTING)

	for frame in 120:
		pump(server, "server")
		pump(client, "client")
		if frame == 10 and to_server.is_active():
			to_server.send(CH_RELIABLE, "join alice".to_utf8_buffer(), ENetPacketPeer.FLAG_RELIABLE)
			for i in 3:
				to_server.send(CH_STATE, ("pos %d" % i).to_utf8_buffer(), ENetPacketPeer.FLAG_UNSEQUENCED)
		if frame == 30:
			print("client RTT under 100 ms: ", to_server.get_statistic(ENetPacketPeer.PEER_ROUND_TRIP_TIME) < 100)
			to_server.peer_disconnect()      # graceful: the server gets EVENT_DISCONNECT
		await process_frame
	log_lines.sort()                         # server/client events interleave; sort for stable output
	for line in log_lines:
		print(line)
	server.destroy()
	client.destroy()
	quit()


func pump(host: ENetConnection, who: String) -> void:
	while true:
		var event: Array = host.service()
		var type: int = event[0]
		if type == ENetConnection.EVENT_NONE:
			return
		var peer: ENetPacketPeer = event[1]
		match type:
			ENetConnection.EVENT_CONNECT:
				log_lines.append("%s: connect from %s" % [who, peer.get_remote_address()])
			ENetConnection.EVENT_DISCONNECT:
				log_lines.append("%s: disconnect" % who)
			ENetConnection.EVENT_RECEIVE:
				# get_packet_flags() describes the NEXT packet: read it before get_packet().
				var reliable := peer.get_packet_flags() & ENetPacketPeer.FLAG_RELIABLE != 0
				var text := peer.get_packet().get_string_from_utf8()
				log_lines.append("%s: channel %d %s '%s'" % [who, event[3], "reliable" if reliable else "unreliable", text])
				if text.begins_with("join"):
					peer.send(CH_RELIABLE, ("welcome " + text.get_slice(" ", 1)).to_utf8_buffer(), ENetPacketPeer.FLAG_RELIABLE)
			ENetConnection.EVENT_ERROR:
				log_lines.append("%s: error" % who)
				return
```

```console
$ godot --headless --no-header --path net --script res://enet_raw.gd
server host: OK
client host: OK
client peer state: true
client RTT under 100 ms: true
client: channel 0 reliable 'welcome alice'
client: connect from 127.0.0.1
client: disconnect
server: channel 0 reliable 'join alice'
server: channel 1 unreliable 'pos 0'
server: channel 1 unreliable 'pos 1'
server: channel 1 unreliable 'pos 2'
server: connect from 127.0.0.1
server: disconnect
```

Other things `ENetConnection` can do: `broadcast()` to all peers, `bandwidth_limit()` and `channel_limit()`, `dtls_server_setup()`/`dtls_client_setup()` to encrypt the whole connection with DTLS (TLS for datagrams), `refuse_new_connections()`, `pop_statistic()` for host totals, and `socket_send()` to send a raw UDP packet from the same socket (used for NAT punch-through, see [section 24](#24-netcode-prediction-reconciliation-interpolation)). Per peer: `set_timeout()`, `ping_interval()`, `throttle_configure()`.

## 13. WebRTC and the Web platform

**WebRTC** is the browser standard for peer-to-peer connections. For games it provides *data channels*: reliable or unreliable, ordered or unordered message channels, encrypted with DTLS, between two machines that may both be behind NAT routers. WebRTC finds a path between them with **ICE** (Interactive Connectivity Establishment): it collects candidate addresses, asks a **STUN** server "what is my public address?", and falls back to a **TURN** relay server when no direct path works. What WebRTC does *not* include is **signaling**: before the peers can talk, they must exchange a *session description* (SDP offer and answer) and ICE candidates through some other channel, usually a small WebSocket server you write.

The Godot classes:

- `WebRTCPeerConnection`: one connection to one remote peer. `initialize({"iceServers": [...]})`, `create_data_channel(label, options)`, `create_offer()`, then exchange what the signals `session_description_created(type, sdp)` and `ice_candidate_created(media, index, name)` give you, feeding the remote side's values into `set_remote_description()` and `add_ice_candidate()`. Call `poll()` every frame.
- `WebRTCDataChannel`: a `PacketPeer`; `put_packet()`, `get_packet()`, `get_ready_state()`.
- `WebRTCMultiplayerPeer`: a `MultiplayerPeer` built from several `WebRTCPeerConnection`s (`create_server()`, `create_client(id)`, or `create_mesh(id)` for a full mesh, then `add_peer(connection, peer_id)`), so the whole high-level API (RPCs, spawners, synchronizers) works over WebRTC.

On the **Web export**, the browser implements WebRTC, and these classes work out of the box. On **desktop and mobile**, Godot ships the API but not the implementation: you add the official `webrtc-native` GDExtension (from the Asset Library or github.com/godotengine/webrtc-native; v1.2.2 at the time of writing, built for Godot 4.3 and later; it was not installed or tested for this guide). Without it, this is what happens:

```gdscript
# file: net/webrtc_check.gd
extends SceneTree


func _initialize() -> void:
	var pc := WebRTCPeerConnection.new()
	var err := pc.initialize({"iceServers": [{"urls": ["stun:stun.l.google.com:19302"]}]})
	print("initialize() returned: ", error_string(err))
	quit()
```

```console
$ godot --headless --no-header --path net --script res://webrtc_check.gd
WARNING: No default WebRTC extension configured.
     at: create (modules/webrtc/webrtc_peer_connection.cpp:53)
     GDScript backtrace (most recent call first):
         [0] _initialize (res://webrtc_check.gd:6)
ERROR: Required virtual method WebRTCPeerConnectionExtension::_initialize must be overridden before calling.
   at: _gdvirtual_print_required_error (./core/object/gdvirtual.gen.h:23)
   GDScript backtrace (most recent call first):
       [0] _initialize (res://webrtc_check.gd:7)
initialize() returned: OK
```

Note the trap: `initialize()` still returns `OK`. Check for the warning in your logs, or check for the extension at startup, before you build your matchmaking on it.

A data-channel connection between two peers looks like this (not run, because of the missing extension; the signaling transport is left out as `send_to_other_peer()`):

```gdscript
var pc := WebRTCPeerConnection.new()
var channel: WebRTCDataChannel

func start_as_offerer() -> void:
	pc.initialize({"iceServers": [{"urls": ["stun:stun.l.google.com:19302"]}]})
	pc.session_description_created.connect(func(type: String, sdp: String) -> void:
		pc.set_local_description(type, sdp)
		send_to_other_peer({"type": type, "sdp": sdp}))
	pc.ice_candidate_created.connect(func(media: String, index: int, name: String) -> void:
		send_to_other_peer({"media": media, "index": index, "name": name}))
	# negotiated + id: both sides create the same channel, no extra negotiation needed.
	channel = pc.create_data_channel("game", {"negotiated": true, "id": 1, "ordered": false, "maxRetransmits": 0})
	pc.create_offer()

func on_signaling_message(msg: Dictionary) -> void:   # called by your signaling client
	if msg.has("sdp"):
		pc.set_remote_description(msg.type, msg.sdp)    # the answerer then emits its own "answer"
	else:
		pc.add_ice_candidate(msg.media, msg.index, msg.name)

func _process(_delta: float) -> void:
	pc.poll()
	if channel.get_ready_state() == WebRTCDataChannel.STATE_OPEN:
		while channel.get_available_packet_count() > 0:
			print(channel.get_packet().get_string_from_utf8())
```

The official "WebRTC signaling" demo in the godot-demo-projects repository contains a complete signaling server and a `WebRTCMultiplayerPeer` lobby.

### JavaScriptBridge (Web export only)

In a Web export, `JavaScriptBridge` connects GDScript and the page's JavaScript: `eval(code)` runs JavaScript and returns simple values, `get_interface("window")` returns a `JavaScriptObject` whose properties and methods you can use from GDScript, `create_callback(callable)` turns a `Callable` into a JavaScript function (keep a reference to it, or it is freed), and `download_buffer(bytes, "save.json")` makes the browser download a file. On other platforms the singleton exists but does nothing, so guard calls with `OS.has_feature("web")`. Not run here (it needs a browser):

```gdscript
var _on_message_cb: JavaScriptObject   # keep the callback alive

func _ready() -> void:
	if not OS.has_feature("web"):
		return
	var window := JavaScriptBridge.get_interface("window")
	print("page URL: ", window.location.href)
	print("2 + 3 = ", JavaScriptBridge.eval("2 + 3"))
	# Receive postMessage() events from the hosting page (e.g. a portal's SDK).
	_on_message_cb = JavaScriptBridge.create_callback(_on_message)
	window.addEventListener("message", _on_message_cb)

func _on_message(args: Array) -> void:
	var event: JavaScriptObject = args[0]
	print("message from page: ", event.data)
```

Networking on the Web, summarized: `HTTPRequest` (subject to CORS: the server must send `Access-Control-Allow-Origin`), `WebSocketPeer` and `WebSocketMultiplayerPeer`, and WebRTC. No `StreamPeerTCP`, `PacketPeerUDP`, `ENetConnection` or `ENetMultiplayerPeer`, and no TLS options (the browser verifies certificates). A Web build can still be a *client* of a native server that speaks WebSocket.

## 14. The high-level multiplayer API

The high-level API lets nodes in different Godot processes call each other's methods (RPCs, remote procedure calls) and keep nodes and properties in sync, without you writing a protocol. The pieces:

- **`MultiplayerAPI`** is the coordinator. Every `SceneTree` has one, and every node reaches it through its `multiplayer` property. The default implementation is **`SceneMultiplayer`**, which adds authentication, raw byte messages, relay control and the replication used by spawners and synchronizers. The tree polls it once per frame (`SceneTree.multiplayer_poll`, `true` by default), which is when RPCs arrive and are executed.
- **`MultiplayerPeer`** is the transport. You create one (`ENetMultiplayerPeer` for native games, `WebSocketMultiplayerPeer` for the Web, `WebRTCMultiplayerPeer` for peer-to-peer) and assign it: `multiplayer.multiplayer_peer = peer`. Until you do, the API holds an **`OfflineMultiplayerPeer`**: you are "the server" of a game with no one else in it, which lets the same code run in single-player.
- **Peer IDs.** Every process in a session has a unique ID. The **server is always `1`**. Clients get random positive 32-bit numbers (never rely on their values or order). `multiplayer.get_unique_id()` is your own ID, `multiplayer.get_peers()` the IDs of the others you know, `multiplayer.is_server()` tells you which side you are. As a *target*, `0` means "everyone" and a negative ID `-n` means "everyone except `n`".
- **Node paths.** An RPC or a replication message names its target node by its path (relative to the multiplayer root). **The same node must exist at the same path on every peer**, or the message fails. This is why names matter so much in multiplayer scenes, and why `MultiplayerSpawner` exists.
- **Topology.** Godot's high-level API is client-server: clients talk to the server, and messages between clients are relayed by the server (`SceneMultiplayer.server_relay`, `true` by default). The server can be a dedicated process or one of the players ("listen server", "host"). ENet and WebRTC can also form a *mesh*, where everyone talks to everyone.

The signals of `MultiplayerAPI`:

| Signal | Emitted on | When |
|---|---|---|
| `peer_connected(id)` | everyone | Another peer joined (on clients: the server, `1`, and with relay also the other clients) |
| `peer_disconnected(id)` | everyone | A peer left or timed out |
| `connected_to_server()` | clients | The connection to the server is up (and authentication, if any, is complete) |
| `connection_failed()` | clients | The server could not be reached (ENet gives up after a few seconds) |
| `server_disconnected()` | clients | The server closed the connection or vanished |

`SceneMultiplayer` adds `peer_authenticating(id)`, `peer_authentication_failed(id)` (see [section 20](#20-authentication)) and `peer_packet(id, bytes)` (see [section 21](#21-other-peers-websocket-offline-and-raw-bytes)).

`ENetMultiplayerPeer` is created with:

| Method | Meaning |
|---|---|
| `create_server(port, max_clients = 32, max_channels = 0, in_bandwidth = 0, out_bandwidth = 0)` | Listen on UDP `port` (all interfaces unless you call `set_bind_ip("127.0.0.1")` first) |
| `create_client(address, port, channel_count = 0, in_bandwidth = 0, out_bandwidth = 0, local_port = 0)` | Connect to a server; the result arrives later as `connected_to_server` or `connection_failed` |
| `create_mesh(unique_id)` + `add_mesh_peer(id, enet_connection)` | Mesh networking (you do the connecting, e.g. after NAT punch-through) |
| `host` | The underlying `ENetConnection`, for compression (`host.compress()`), DTLS, statistics |
| `get_peer(id)` | The `ENetPacketPeer` of a connected peer: RTT, timeouts, packet loss |

Bandwidth `0` means unlimited. Leave `max_channels` and `channel_count` at `0` unless you use custom channels: Godot then allocates what the RPC configuration needs. UDP port forwarding is needed on the host's router for players on the internet (see [section 24](#24-netcode-prediction-reconciliation-interpolation) for NAT).

## 15. A first session: one server, two clients

The first example is a turn-based chat lobby, with every message going through the server. It runs as **three separate processes**: one server and two clients called alice and bob. It shows the whole life cycle: create the peers, connect, register with an RPC, exchange messages, disconnect.

```ini
; file: mp/project.godot
config_version=5

[application]
config/name="G12 Multiplayer"
run/max_fps=60
run/flush_stdout_on_print=true
```

```ini
; file: mp/lobby.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://lobby.gd" id="1"]

[node name="Lobby" type="Node"]
script = ExtResource("1")
```

```gdscript
# file: mp/lobby.gd
extends Node
## Run as: godot --path mp res://lobby.tscn -- --server
##     or: godot --path mp res://lobby.tscn -- --name=alice

const PORT := 57127

var role := ""                     # "server", or the player's name
var players: Dictionary[int, String] = {}   # server only: peer id -> name
var turn_order: Array[int] = []    # server only
var turn := 0                      # server only


func _ready() -> void:
	var args := OS.get_cmdline_user_args()        # the arguments after "--"
	if "--server" in args:
		start_server()
	else:
		start_client(args[0].trim_prefix("--name="))
	# Safety net for the example: no process runs longer than 20 seconds.
	get_tree().create_timer(20.0).timeout.connect(func() -> void:
		say("timeout!")
		get_tree().quit(1))


func say(text: String) -> void:
	print("%s: %s" % [role, text])


# --- Server side --------------------------------------------------------------

func start_server() -> void:
	role = "server"
	var peer := ENetMultiplayerPeer.new()
	peer.set_bind_ip("127.0.0.1")                 # before create_server()
	var err := peer.create_server(PORT, 4)
	if err != OK:
		say("cannot listen: " + error_string(err))
		get_tree().quit(1)
		return
	multiplayer.multiplayer_peer = peer
	multiplayer.peer_connected.connect(func(_id: int) -> void: say("a peer connected"))
	multiplayer.peer_disconnected.connect(_on_peer_disconnected)
	say("listening on %d, my id is %d" % [PORT, multiplayer.get_unique_id()])


func _on_peer_disconnected(id: int) -> void:
	say("%s left during the game" % players.get(id, "a peer"))
	players.erase(id)


## Clients call this on the server. any_peer: clients may call it. reliable: must arrive.
@rpc("any_peer", "reliable")
func register(player_name: String) -> void:
	if not multiplayer.is_server():
		return
	var sender := multiplayer.get_remote_sender_id()   # who called us
	players[sender] = player_name.left(16)             # never trust client data blindly
	if players.size() < 2:
		return
	turn_order.assign(players.keys())
	turn_order.sort_custom(func(a: int, b: int) -> bool: return players[a] < players[b])
	var names := turn_order.map(func(id: int) -> String: return players[id])
	say("players: " + ", ".join(names))
	start_game.rpc(names)                     # rpc(): call on every peer
	your_turn.rpc_id(turn_order[0])           # rpc_id(): call on one peer


@rpc("any_peer", "reliable")
func post_chat(text: String) -> void:
	var sender := multiplayer.get_remote_sender_id()
	if not multiplayer.is_server() or sender != turn_order[turn]:
		return                                # not your turn: ignore
	show_chat.rpc(players[sender], text)
	turn += 1
	if turn < turn_order.size():
		your_turn.rpc_id(turn_order[turn])
	else:
		end_game.rpc()
		# Give the message time to leave, then disconnect everyone from the server side.
		await get_tree().create_timer(0.5).timeout
		multiplayer.multiplayer_peer.close()      # drops every client at once
		say("session closed, shutting down")
		get_tree().quit()


## call_local: runs on the caller (the server) too, so the server's log shows the chat.
@rpc("authority", "call_local", "reliable")
func show_chat(from: String, text: String) -> void:
	say("[%s] %s" % [from, text])


# --- Client side --------------------------------------------------------------

func start_client(player_name: String) -> void:
	role = player_name
	var peer := ENetMultiplayerPeer.new()
	peer.create_client("127.0.0.1", PORT)
	multiplayer.multiplayer_peer = peer
	multiplayer.connected_to_server.connect(_on_connected)
	multiplayer.connection_failed.connect(func() -> void:
		say("could not connect")
		get_tree().quit(1))
	multiplayer.server_disconnected.connect(func() -> void:
		say("disconnected by the server")
		get_tree().quit())


func _on_connected() -> void:
	var id := multiplayer.get_unique_id()
	say("connected; my id is random: %s; am I the server? %s" % [id != 1, multiplayer.is_server()])
	register.rpc_id(1, role)                  # 1 is always the server


## The default mode is "authority": only the server (the authority of this node) may call it.
@rpc("authority", "reliable")
func start_game(names: Array) -> void:
	say("game starts with %s" % ", ".join(names))


@rpc("authority", "reliable")
func your_turn() -> void:
	say("my turn")
	post_chat.rpc_id(1, "hello from " + role)


@rpc("authority", "reliable")
func end_game() -> void:
	say("game over")                          # the server disconnects us next
```

The server goes to the background with its output in a log file; the helper from [section 2](#2-setup-for-this-guide) waits until it listens. Then both clients start at the same time (the shell's `&` inside the parentheses), each with its own log, and `wait` waits for both:

```console
$ godot --headless --no-header --path mp res://lobby.tscn -- --server > server.log 2>&1 &
$ sh net/tools/wait_for.sh server.log "listening"
$ (godot --headless --no-header --path mp res://lobby.tscn -- --name=alice > alice.log 2>&1 & godot --headless --no-header --path mp res://lobby.tscn -- --name=bob > bob.log 2>&1; wait)
$ sh net/tools/wait_for.sh server.log "shutting down"
$ cat server.log
server: listening on 57127, my id is 1
server: a peer connected
server: a peer connected
server: players: alice, bob
server: [alice] hello from alice
server: [bob] hello from bob
server: session closed, shutting down
$ cat alice.log
alice: connected; my id is random: true; am I the server? false
alice: game starts with alice, bob
alice: my turn
alice: [alice] hello from alice
alice: [bob] hello from bob
alice: game over
alice: disconnected by the server
$ cat bob.log
bob: connected; my id is random: true; am I the server? false
bob: game starts with alice, bob
bob: [alice] hello from alice
bob: my turn
bob: [bob] hello from bob
bob: game over
bob: disconnected by the server
```

Walk through it:

1. Peer IDs: the server says "my id is 1"; the clients only confirm their ID is not 1, because the real number is random on every run.
2. `register.rpc_id(1, role)` runs `register()` **on the server**, and inside it `multiplayer.get_remote_sender_id()` tells the server which client called. That ID is the only trustworthy identity: the `player_name` argument is just data the client chose.
3. Who joins first is a race (both clients start together), so the server sorts the players by name before deciding the turn order. Designing out races like this is a big part of multiplayer programming.
4. `start_game.rpc(names)` runs on all peers **except the caller** (the default `call_remote`), so the server does not print "game starts". `show_chat` is `call_local`, so it also runs on the server.
5. The server ends the session by closing its peer, which drops every client at once: the clients get `server_disconnected`; the server itself gets no `peer_disconnected` signals for a `close()`. It waits half a second first, so the `end_game` message is not cut off (the same lesson as in [section 11](#11-websockets-websocketpeer-client-and-server)). Disconnecting clients one by one with `disconnect_peer(id)` also works, but while trying it for this example, the server printed `ERROR: Unable to send packet on channel 0, max channels: 0`: it tried to tell the first client that the second one had left, while the first was already disconnecting. Harmless, but noisy. A client can also leave by itself with `multiplayer.multiplayer_peer.close()`; note that `close()` emits `server_disconnected` *locally*, so disconnect that handler first if it shows a "connection lost" screen. A client that crashes is noticed only by ENet's timeout (by default between about 5 and 30 seconds, adjustable per peer with `ENetPacketPeer.set_timeout()`).

In the editor you can run several instances without a terminal: **Debug > Customize Run Instances...**, enable **Enable Multiple Instances**, set the count, and give each instance its own launch arguments (for example `--server` for the first). The **Remote** scene tree and the debugger then let you pick which instance to inspect.

## 16. RPCs in depth

### A lab: server and clients in one process

Three processes are realistic, but slow to start and awkward for experiments. `SceneTree.set_multiplayer(api, root_path)` gives a **branch** of the tree its own `MultiplayerAPI`: every node under `root_path` uses that API, and node paths in RPCs are relative to `root_path`. So one process can host a server under `/root/Server` and clients under `/root/Alice` and `/root/Bob`, each with its own `SceneMultiplayer` and its own `ENetMultiplayerPeer`, talking over real UDP sockets on `127.0.0.1`. A node at `/root/Alice/Lab` and a node at `/root/Server/Lab` are "the same node" for the multiplayer API, because both are `Lab` relative to their root. This is also a good way to write automated multiplayer tests.

`NetLab` sets that up and collects log lines, printing them grouped by peer (server, alice, bob) so the output does not depend on the order in which packets were processed:

```gdscript
# file: mp/lab/net_lab.gd
class_name NetLab
extends RefCounted
## Runs a server and clients in ONE process, each in its own branch with its own MultiplayerAPI.

const ORDER := ["server", "alice", "bob", "carol"]

static var names: Dictionary[int, String] = {}   # peer id -> "server", "alice", ...
static var _lines: Array = []                     # [who, sequence, text]

var tree: SceneTree
var apis: Dictionary[String, SceneMultiplayer] = {}
var branches: Dictionary[String, Node] = {}


func _init(p_tree: SceneTree) -> void:
	tree = p_tree


## Creates the server and the clients; fills each branch with make_content.call(who).
## configure.call(who, api), if given, runs before connecting (e.g. to set auth callbacks).
func start(port: int, clients: Array[String], make_content: Callable, configure: Callable = Callable()) -> void:
	add_peer("server", port, make_content, configure)
	for who in clients:
		add_peer(who, port, make_content, configure)
	for who in clients:
		await wait_connected(who)


## Adds one more client later (a "late joiner").
func join(who: String, port: int, make_content: Callable, configure: Callable = Callable()) -> void:
	add_peer(who, port, make_content, configure)
	await wait_connected(who)


## Creates one peer (branch + API + ENet peer) without waiting for the connection.
func add_peer(who: String, port: int, make_content: Callable, configure: Callable = Callable()) -> void:
	var branch := Node.new()
	branch.name = who.capitalize()
	tree.root.add_child(branch)
	var api := SceneMultiplayer.new()
	if configure.is_valid():
		configure.call(who, api)
	tree.set_multiplayer(api, branch.get_path())
	branch.add_child(make_content.call(who))
	var peer := ENetMultiplayerPeer.new()
	if who == "server":
		peer.set_bind_ip("127.0.0.1")
		peer.create_server(port)
	else:
		peer.create_client("127.0.0.1", port)
	api.multiplayer_peer = peer
	apis[who] = api
	branches[who] = branch
	names[api.get_unique_id()] = who


## Connected = the client says so AND the server lists it among its peers.
func wait_connected(who: String) -> void:
	var api := apis[who]
	await wait_until(func() -> bool:
		return api.multiplayer_peer.get_connection_status() == MultiplayerPeer.CONNECTION_CONNECTED \
				and api.get_unique_id() in apis["server"].get_peers())
	names[api.get_unique_id()] = who


func node(who: String, path: NodePath) -> Node:
	return branches[who].get_node(path)


func wait_until(condition: Callable, max_frames: int = 300) -> void:
	for i in max_frames:
		if condition.call():
			return
		await tree.process_frame
	push_error("wait_until: timeout")


func frames(count: int) -> void:
	for i in count:
		await tree.process_frame


## Name of a peer id ("server", "alice"...), or "nobody" for 0 (a local call).
static func name_of(id: int) -> String:
	return names.get(id, "nobody" if id == 0 else "unknown")


## Log a line on behalf of the peer that owns this node.
static func say(from_node: Node, text: String) -> void:
	_lines.append([name_of(from_node.multiplayer.get_unique_id()), _lines.size(), text])


## Let the network settle, then print the collected lines grouped by peer.
func flush(title: String, settle_frames: int = 10) -> void:
	await frames(settle_frames)
	print("--- ", title)
	_lines.sort_custom(func(a: Array, b: Array) -> bool:
		var oa := ORDER.find(a[0])
		var ob := ORDER.find(b[0])
		return oa < ob or (oa == ob and a[1] < b[1]))
	for line: Array in _lines:
		print("  %-6s %s" % [line[0], line[2]])
	_lines.clear()
```

### The `@rpc` annotation

A method becomes callable over the network only if it is configured as an RPC, with the `@rpc` annotation or with `Node.rpc_config()`. The annotation takes up to four options, in any order:

| Option | Values | Default | Meaning |
|---|---|---|---|
| Who may call | `"authority"`, `"any_peer"` | `"authority"` | `authority`: only the node's multiplayer authority (the server, unless changed, see [section 17](#17-authority)) may call it remotely. `any_peer`: any peer may; check the sender yourself |
| Run locally too? | `"call_remote"`, `"call_local"` | `"call_remote"` | `call_local`: `rpc()` also runs the method on the calling peer |
| Delivery | `"reliable"`, `"unreliable"`, `"unreliable_ordered"` | `"unreliable"` | `reliable`: resent until acknowledged, in order. `unreliable`: may be lost or arrive out of order. `unreliable_ordered`: may be lost, but late packets are dropped instead of arriving after newer ones |
| Channel | an integer | `0` | Separate ordered streams; a lost reliable packet on channel 0 does not delay channel 1 |

The three string options may come in any order, but the channel, if you give one, **must be the fourth argument**: `@rpc("any_peer", "unreliable_ordered", 2)` is a parse error (`Invalid argument for annotation "@rpc": argument 3 should be "String" but is "int"`), so spell out all three strings when you set a channel. A bare `@rpc` means "only the authority may call this, not locally, unreliably, on channel 0". The unreliable default is a common source of "my RPC sometimes does nothing" bugs: write `"reliable"` for anything that must arrive (a chat message, "you died", "match starts").

To call one:

- `method_name.rpc(args...)` (or `rpc("method_name", args...)`) runs it on **every other peer** (and locally with `call_local`).
- `method_name.rpc_id(peer_id, args...)` runs it on **one peer** (`1` is the server). With `call_local`, calling your own ID runs it locally.
- A normal call `method_name(args...)` is just a local call.
- Inside the method, `multiplayer.get_remote_sender_id()` is the caller's peer ID. When `call_local` runs the method on the caller, it returns the caller's own ID (so the code works the same everywhere); in a plain local call it returns `0`.
- The return value of `rpc()` is an `Error` saying whether the message was *sent*, never the remote method's return value. To get an answer, the remote side calls you back with another RPC.

This node has one method of each kind:

```gdscript
# file: mp/lab/rpc_node.gd
extends Node


func say(text: String) -> void:
	NetLab.say(self, text)


func sender() -> String:
	return NetLab.name_of(multiplayer.get_remote_sender_id())


@rpc   # = @rpc("authority", "call_remote", "unreliable", 0)
func announce(text: String) -> void:
	say("announce '%s' (sender: %s)" % [text, sender()])


@rpc("call_local", "reliable")
func announce_local(text: String) -> void:
	say("announce_local '%s' (sender: %s)" % [text, sender()])


@rpc("any_peer", "reliable")
func ask(question: String) -> void:
	say("question '%s' from %s" % [question, sender()])
	if multiplayer.is_server():
		# The answer goes back with another RPC, to the peer who asked.
		reply.rpc_id(multiplayer.get_remote_sender_id(), question.length())


@rpc("authority", "reliable")
func reply(length: int) -> void:
	say("reply: the question had %d characters" % length)


@rpc("any_peer", "call_local", "reliable")
func shout(text: String) -> void:
	say("shout '%s' (sender: %s)" % [text, sender()])


@rpc("any_peer", "call_remote", "unreliable_ordered", 2)   # the channel must be the 4th argument
func position(seq: int, where: Vector2) -> void:
	say("position #%d %s (sender: %s)" % [seq, where, sender()])


func not_an_rpc() -> void:
	say("not_an_rpc ran (sender: %s)" % sender())
```

```gdscript
# file: mp/rpc_lab.gd
extends SceneTree


func _initialize() -> void:
	await process_frame
	var lab := NetLab.new(self)
	var make := func(_who: String) -> Node:
		var n := Node.new()
		n.name = "Lab"
		n.set_script(load("res://lab/rpc_node.gd"))
		return n
	await lab.start(58010, ["alice", "bob"], make)
	var server := lab.node("server", "Lab")
	var alice := lab.node("alice", "Lab")
	var bob := lab.node("bob", "Lab")

	server.announce.rpc("hello")
	await lab.flush("1. server: announce.rpc()  (call_remote: not on the server)")

	server.announce_local.rpc("hello again")
	await lab.flush("2. server: announce_local.rpc()  (call_local)")

	alice.ask.rpc_id(1, "how long is this?")
	await lab.flush("3. alice: ask.rpc_id(1, ...) and the server replies with another RPC")

	alice.shout.rpc("hi all")
	await lab.flush("4. alice: shout.rpc()  (any_peer + call_local; the server relays to bob)")

	for i in 3:
		bob.position.rpc_id(1, i, Vector2(i, 0))
	await lab.flush("5. bob: position.rpc_id(1, ...)  (unreliable_ordered, channel 2)")

	print("--- 6. alice: announce.rpc()  (authority only: the server refuses)")
	alice.announce.rpc("I am the server now")
	await lab.flush("    what ran")

	print("--- 7. calling a method that is not an RPC")
	var err: Error = server.rpc("not_an_rpc")
	print("  rpc() returned ", error_string(err))

	# rpc_config(): configure a method at runtime, on EVERY peer (the configuration is
	# not sent over the network), and BEFORE the node's first RPC: see step 9.
	for who: String in ["server", "alice", "bob"]:
		var fresh := Node.new()
		fresh.name = "Dynamic"
		fresh.set_script(load("res://lab/rpc_node.gd"))
		fresh.rpc_config("not_an_rpc", {
				"rpc_mode": MultiplayerAPI.RPC_MODE_ANY_PEER,
				"transfer_mode": MultiplayerPeer.TRANSFER_MODE_RELIABLE,
				"call_local": false,
				"channel": 0})
		lab.branches[who].add_child(fresh)
	lab.node("bob", "Dynamic").rpc_id(1, "not_an_rpc")
	await lab.flush("8. a fresh node configured with rpc_config(): bob calls not_an_rpc on the server")
	print("  rpc_config entries of Dynamic: ", lab.node("server", "Dynamic").get_node_rpc_config().keys())

	# Changing the configuration of a node that has already used RPCs has no effect:
	# the multiplayer API caches each node's RPC configuration on first use.
	for who: String in ["server", "alice", "bob"]:
		lab.node(who, "Lab").rpc_config("announce", {"rpc_mode": MultiplayerAPI.RPC_MODE_ANY_PEER})
	print("--- 9. rpc_config() on Lab after it was used: alice tries announce again")
	alice.announce.rpc_id(1, "still refused")
	await lab.flush("    what ran")
	quit()
```

`NetLab` is a new global class, so import once more before running:

```console
$ (godot --headless --path mp --import; true) >/dev/null 2>&1
$ godot --headless --no-header --path mp --script res://rpc_lab.gd
--- 1. server: announce.rpc()  (call_remote: not on the server)
  alice  announce 'hello' (sender: server)
  bob    announce 'hello' (sender: server)
--- 2. server: announce_local.rpc()  (call_local)
  server announce_local 'hello again' (sender: server)
  alice  announce_local 'hello again' (sender: server)
  bob    announce_local 'hello again' (sender: server)
--- 3. alice: ask.rpc_id(1, ...) and the server replies with another RPC
  server question 'how long is this?' from alice
  alice  reply: the question had 17 characters
--- 4. alice: shout.rpc()  (any_peer + call_local; the server relays to bob)
  server shout 'hi all' (sender: alice)
  alice  shout 'hi all' (sender: alice)
  bob    shout 'hi all' (sender: alice)
--- 5. bob: position.rpc_id(1, ...)  (unreliable_ordered, channel 2)
  server position #0 (0.0, 0.0) (sender: bob)
  server position #1 (1.0, 0.0) (sender: bob)
  server position #2 (2.0, 0.0) (sender: bob)
--- 6. alice: announce.rpc()  (authority only: the server refuses)
ERROR: RPC 'announce' is not allowed on node /root/Server/Lab from: <any>. Mode is "authority", authority is 1.
   at: _process_rpc (modules/multiplayer/scene_rpc_interface.cpp:263)
ERROR: RPC 'announce' is not allowed on node /root/Bob/Lab from: <any>. Mode is "authority", authority is 1.
   at: _process_rpc (modules/multiplayer/scene_rpc_interface.cpp:263)
---     what ran
--- 7. calling a method that is not an RPC
ERROR: Unable to get the RPC configuration for the function "not_an_rpc" at path: "/root/Server/Lab". This happens when the method is missing or not marked for RPCs in the local script.
   at: rpcp (modules/multiplayer/scene_rpc_interface.cpp:485)
   GDScript backtrace (most recent call first):
       [0] _initialize (res://rpc_lab.gd:39)
       [1] flush (res://lab/net_lab.gd:104)
       [2] frames (res://lab/net_lab.gd:81)
  rpc() returned Invalid parameter
--- 8. a fresh node configured with rpc_config(): bob calls not_an_rpc on the server
  server not_an_rpc ran (sender: bob)
  rpc_config entries of Dynamic: [&"not_an_rpc"]
--- 9. rpc_config() on Lab after it was used: alice tries announce again
ERROR: RPC 'announce' is not allowed on node /root/Server/Lab from: <any>. Mode is "authority", authority is 1.
   at: _process_rpc (modules/multiplayer/scene_rpc_interface.cpp:263)
---     what ran
```

What each step teaches:

1. `rpc()` with the default `call_remote` does not run on the caller.
2. `call_local` runs it on the caller too, and `get_remote_sender_id()` there is the caller's own ID (`1` for the server).
3. **Request and response** is two RPCs. The server answers with `rpc_id(sender, ...)`; there is no return value across the network.
4. A client's `rpc()` to everyone goes through the server, which **relays** it to the other clients; bob still sees alice as the sender. With `SceneMultiplayer.server_relay = false` (set on the server), clients can only talk to the server, which is safer for competitive games (fewer ways to spam other players) and is what most server-authoritative games want.
5. Unreliable ordered packets on channel 2: on `127.0.0.1` nothing is lost; on a real network some of them would be.
6. Alice may not call an `authority` method: the server **refuses it and prints an error**, and so does bob, to whom the server relayed it. Your code does not run, and you cannot catch the error in script; in a real game, a client that triggers this is either buggy or cheating.
7. A method without RPC configuration fails on the **caller**, with an error and `ERR_INVALID_PARAMETER`. (The GDScript backtrace under such errors also lists `flush` and `frames` from `NetLab`: lines of coroutines that were suspended at an `await` earlier. Read only the top line.)
8. `rpc_config(method, config)` does what the annotation does, at runtime: useful for methods of built-in classes or code generated at runtime. The dictionary keys are `rpc_mode` (`MultiplayerAPI.RPC_MODE_AUTHORITY`, `RPC_MODE_ANY_PEER`, `RPC_MODE_DISABLED`), `transfer_mode` (`MultiplayerPeer.TRANSFER_MODE_*`), `call_local` and `channel`. Configure it **on every peer**: the configuration is not sent over the network.
9. ...and configure it **before the node's first RPC**. The multiplayer API caches a node's RPC configuration the first time it is used, so the later change was ignored and the call was refused again.

One more trap, found while writing this lab: the first version of `NetLab` considered the session ready as soon as every *client* reported `CONNECTION_CONNECTED`, and the server's `announce.rpc()` in step 1 silently reached nobody. A client finishes its handshake slightly before the server lists it among its peers, and `rpc()` sends only to the peers the sender knows at that moment. On the server, **start talking to a client in (or after) its `peer_connected` signal**, never just because some time has passed.

What you may pass as arguments: any `Variant` that serializes (numbers, strings, vectors, colors, arrays, dictionaries, packed arrays). Objects are refused unless `SceneMultiplayer.allow_object_decoding` is `true`, which you should not enable for the same reason as in [section 9](#9-binary-protocols-with-streampeerbuffer): decoding objects from the network allows remote code execution. Send IDs or plain data, and keep big payloads (a whole level) out of RPCs: split them, or use `send_bytes()`.

Security checklist for `any_peer` RPCs, which are your game's public API:

- Check `multiplayer.get_remote_sender_id()` against what that peer is allowed to do (is it their player? their turn?).
- Validate every argument (ranges, lengths, types) as if a hacker wrote it, because one eventually will.
- Rate-limit expensive requests.
- Never let a client RPC decide an outcome (damage, score, inventory); let it *ask*, and let the server decide.

## 17. Authority

Every node has a **multiplayer authority**: the peer ID that "owns" it. By default it is `1`, the server, for every node. `set_multiplayer_authority(id, recursive = true)` changes it (for the node and, by default, all its children), `get_multiplayer_authority()` reads it, and `is_multiplayer_authority()` tells the local peer whether it is the authority. Authority decides two things:

- which peer may call the node's `"authority"` RPCs;
- which peer *sends* the node's `MultiplayerSynchronizer` state (the authority of the synchronizer node sends, the others receive; see [section 19](#19-multiplayersynchronizer)).

Authority is **local information**: setting it on one peer does not change it on the others. Every peer must set the same authority on the same node, usually from data they all have (for example, the player node is named after its peer ID, and each peer sets the authority from the name when the node enters the tree).

```gdscript
# file: mp/lab/avatar.gd
extends Node


func _enter_tree() -> void:
	# The node is named after its owner's peer id ("1929337877"). Every peer runs this,
	# so every peer agrees on the authority without sending anything.
	set_multiplayer_authority(name.to_int())


## Only the owner (authority) may call this; it runs on everyone else.
@rpc("authority", "call_remote", "unreliable_ordered")
func move_to(where: Vector2) -> void:
	NetLab.say(self, "%s's avatar moved to %s" % [NetLab.name_of(get_multiplayer_authority()), where])
```

```gdscript
# file: mp/authority_lab.gd
extends SceneTree


func _initialize() -> void:
	await process_frame
	var lab := NetLab.new(self)
	await lab.start(58020, ["alice", "bob"], func(_who: String) -> Node:
		var players := Node.new()
		players.name = "Players"
		return players)

	# Every peer creates the same avatar nodes, named after the peer ids.
	var ids: Dictionary[String, int] = {}
	for id: int in NetLab.names:
		ids[NetLab.names[id]] = id
	for who: String in ["server", "alice", "bob"]:
		for owner: String in ["alice", "bob"]:
			var avatar := Node.new()
			avatar.name = str(ids[owner])
			avatar.set_script(load("res://lab/avatar.gd"))
			var weapon := Node.new()
			weapon.name = "Weapon"
			avatar.add_child(weapon)
			lab.node(who, "Players").add_child(avatar)

	print("--- who is the authority of alice's avatar, as seen by each peer")
	for who: String in ["server", "alice", "bob"]:
		var avatar := lab.node(who, "Players/%d" % ids.alice)
		print("  %-6s authority=%s  is_multiplayer_authority()=%s  weapon authority=%s" % [who,
				NetLab.name_of(avatar.get_multiplayer_authority()), avatar.is_multiplayer_authority(),
				NetLab.name_of(avatar.get_node("Weapon").get_multiplayer_authority())])

	lab.node("alice", "Players/%d" % ids.alice).move_to.rpc(Vector2(3, 4))
	await lab.flush("alice moves her avatar")

	print("--- bob tries to move alice's avatar")
	lab.node("bob", "Players/%d" % ids.alice).move_to.rpc(Vector2(66, 66))
	await lab.flush("    what ran")

	var server_avatar := lab.node("server", "Players/%d" % ids.bob)
	server_avatar.set_multiplayer_authority(1, false)    # recursive = false: children keep theirs
	print("--- non-recursive change on the server only: avatar=%s weapon=%s" % [
			NetLab.name_of(server_avatar.get_multiplayer_authority()),
			NetLab.name_of(server_avatar.get_node("Weapon").get_multiplayer_authority())])
	quit()
```

```console
$ godot --headless --no-header --path mp --script res://authority_lab.gd
--- who is the authority of alice's avatar, as seen by each peer
  server authority=alice  is_multiplayer_authority()=false  weapon authority=alice
  alice  authority=alice  is_multiplayer_authority()=true  weapon authority=alice
  bob    authority=alice  is_multiplayer_authority()=false  weapon authority=alice
--- alice moves her avatar
  server alice's avatar moved to (3.0, 4.0)
  bob    alice's avatar moved to (3.0, 4.0)
--- bob tries to move alice's avatar
ERROR: RPC 'move_to' is not allowed on node /root/Server/Players/<any> from: <any>. Mode is "authority", authority is <any>.
   at: _process_rpc (modules/multiplayer/scene_rpc_interface.cpp:263)
ERROR: RPC 'move_to' is not allowed on node /root/Alice/Players/<any> from: <any>. Mode is "authority", authority is <any>.
   at: _process_rpc (modules/multiplayer/scene_rpc_interface.cpp:263)
---     what ran
--- non-recursive change on the server only: avatar=server weapon=bob
```

Bob's attempt was refused by alice's client and by the server alike, because everyone agrees that alice owns that node.

**Two ways to use authority** (the most important design decision of a multiplayer game):

| | Client authority | Server authority |
|---|---|---|
| Who owns the player node | Its player (`set_multiplayer_authority(peer_id)`) | The server (the default, `1`) |
| What the client sends | Its resulting state (position, animation) | Its *input* (keys, aim), via an `any_peer` RPC or a synchronizer that the client owns on an input-only child node |
| Who simulates | Each client its own player | The server, for everyone |
| Responsiveness | Instant for the local player | Needs client-side prediction to feel instant ([section 24](#24-netcode-prediction-reconciliation-interpolation)) |
| Cheating | Easy: a modified client can teleport | Hard: the server only accepts plausible inputs |
| Good for | Co-op, casual games, prototypes, games among friends | Competitive games, anything with rankings or an economy |

A common hybrid: the server owns the player node and its synchronizer (position, health), and the client owns a child `Input` node with its own synchronizer that replicates only the input state to the server. [Section 22](#22-a-server-authoritative-arena) builds exactly that.

## 18. MultiplayerSpawner

RPCs and synchronization need the same nodes at the same paths on every peer. For nodes that exist from the start (the level, the HUD), that is automatic: every peer loads the same scene. For nodes created *during* the game (players who join, bullets, pickups, monsters), something must create them everywhere. That is `MultiplayerSpawner`'s job:

- It watches one node, `spawn_path` (relative to the spawner). When the **authority** of the spawner (the server, by default) adds a child there whose scene is in the spawner's **spawnable scenes list**, the spawner tells every other peer to instantiate the same scene with the same name under the same path. When the authority frees the node, the others free theirs.
- Late joiners receive every node that currently exists, in one go, when they connect.
- For nodes that are not a plain scene, or that need setup data, a **`spawn_function`** builds the node from a `data` value: the authority calls `spawner.spawn(data)`, and **every** peer (the authority included) runs `spawn_function.call(data)` and the spawner adds the returned node.
- `spawn_limit` caps how many nodes the spawner may have alive (0 = unlimited), protecting clients from floods. Signals: `spawned(node)` and `despawned(node)` (emitted on the receiving peers).

In the editor, you fill the list in the inspector (**Auto Spawn List**) and set **Spawn Path**; in code, `add_spawnable_scene("res://...")`. In a `.tscn` file the list is stored as `_spawnable_scenes`, as the arena scene in [section 22](#22-a-server-authoritative-arena) shows.

The scenes for this lab, a coin with a value and a monster built in code:

```gdscript
# file: mp/lab/coin.gd
extends Node2D

@export var value: int = 1
```

```ini
; file: mp/lab/coin.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://lab/coin.gd" id="1"]

[node name="Coin" type="Node2D"]
script = ExtResource("1")
```

```gdscript
# file: mp/spawner_lab.gd
extends SceneTree

const PORT := 58030
var lab: NetLab


func make_world(who: String) -> Node:
	var world := Node2D.new()
	world.name = "World"
	# 1) A spawner with a spawnable scene: spawns whatever the server adds to World.
	var coins := MultiplayerSpawner.new()
	coins.name = "CoinSpawner"
	coins.spawn_path = ^".."                   # relative to the spawner: World
	coins.add_spawnable_scene("res://lab/coin.tscn")
	world.add_child(coins)
	# 2) A spawner with a spawn function, for monsters built from data.
	var monsters := Node.new()
	monsters.name = "Monsters"
	world.add_child(monsters)
	var monster_spawner := MultiplayerSpawner.new()
	monster_spawner.name = "MonsterSpawner"
	monster_spawner.spawn_path = ^"../Monsters"
	monster_spawner.spawn_limit = 2
	monster_spawner.spawn_function = make_monster    # must be set on every peer
	world.add_child(monster_spawner)
	for spawner: MultiplayerSpawner in [coins, monster_spawner]:
		spawner.spawned.connect(func(n: Node) -> void: NetLab.say(world, "spawned %s" % describe(n)))
		spawner.despawned.connect(func(n: Node) -> void: NetLab.say(world, "despawned %s" % n.name))
	return world


## Runs on EVERY peer with the same data. Must return a node that is not in the tree yet.
func make_monster(data: Variant) -> Node:
	var monster := Node2D.new()
	monster.name = "%s_%d" % [data.kind, data.serial]   # deterministic name: same on every peer
	monster.position = data.position
	monster.set_meta("hp", data.hp)
	return monster


func describe(n: Node) -> String:
	if n.has_method("get") and n.get("value") != null:
		return "%s (value=%d)" % [n.name, n.value]
	return "%s (hp=%d, position=%s)" % [n.name, n.get_meta("hp"), n.position]


func world_of(who: String) -> String:
	var names: Array[String] = []
	for n in lab.node(who, "World").get_children() + lab.node(who, "World/Monsters").get_children():
		if not n is MultiplayerSpawner and n.name != "Monsters":
			names.append(str(n.name))
	return ", ".join(names) if names else "(nothing)"


func _initialize() -> void:
	await process_frame
	lab = NetLab.new(self)
	await lab.start(PORT, ["alice", "bob"], make_world)
	var world := lab.node("server", "World")

	var coin: Node2D = load("res://lab/coin.tscn").instantiate()
	coin.name = "GoldCoin"
	coin.value = 50                       # set on the server only...
	world.add_child(coin)
	await lab.flush("1. server adds GoldCoin (value 50) under World")

	var spawner: MultiplayerSpawner = lab.node("server", "World/MonsterSpawner")
	spawner.spawn({"kind": "slime", "serial": 1, "hp": 30, "position": Vector2(5, 5)})
	spawner.spawn({"kind": "bat", "serial": 2, "hp": 10, "position": Vector2(9, 1)})
	await lab.flush("2. server: MonsterSpawner.spawn(data) twice")

	print("--- 3. a third monster, over spawn_limit = 2")
	spawner.spawn({"kind": "orc", "serial": 3, "hp": 99, "position": Vector2.ZERO})
	await lab.flush("    what was spawned")

	var cheat: Node2D = load("res://lab/coin.tscn").instantiate()
	cheat.name = "FreeMoney"
	lab.node("bob", "World").add_child(cheat)
	await lab.flush("4. bob adds a coin locally: it is not replicated")
	for who: String in ["server", "alice", "bob"]:
		print("  %-6s World: %s" % [who, world_of(who)])
	cheat.queue_free()

	world.get_node("GoldCoin").queue_free()
	await lab.flush("5. server frees GoldCoin")

	await lab.join("carol", PORT, make_world)
	await lab.flush("6. carol joins late and receives what exists now")
	print("  carol  World: ", world_of("carol"))
	quit()
```

```console
$ godot --headless --no-header --path mp --script res://spawner_lab.gd
--- 1. server adds GoldCoin (value 50) under World
  alice  spawned GoldCoin (value=1)
  bob    spawned GoldCoin (value=1)
--- 2. server: MonsterSpawner.spawn(data) twice
  alice  spawned slime_1 (hp=30, position=(5.0, 5.0))
  alice  spawned bat_2 (hp=10, position=(9.0, 1.0))
  bob    spawned slime_1 (hp=30, position=(5.0, 5.0))
  bob    spawned bat_2 (hp=10, position=(9.0, 1.0))
--- 3. a third monster, over spawn_limit = 2
ERROR: Spawn limit reached!
   at: spawn (modules/multiplayer/multiplayer_spawner.cpp:324)
   GDScript backtrace (most recent call first):
       [0] _initialize (res://spawner_lab.gd:74)
       [1] flush (res://lab/net_lab.gd:104)
       [2] frames (res://lab/net_lab.gd:81)
---     what was spawned
--- 4. bob adds a coin locally: it is not replicated
  server World: GoldCoin, slime_1, bat_2
  alice  World: GoldCoin, slime_1, bat_2
  bob    World: GoldCoin, FreeMoney, slime_1, bat_2
--- 5. server frees GoldCoin
  alice  despawned GoldCoin
  bob    despawned GoldCoin
--- 6. carol joins late and receives what exists now
  carol  spawned slime_1 (hp=30, position=(5.0, 5.0))
  carol  spawned bat_2 (hp=10, position=(9.0, 1.0))
  carol  World: slime_1, bat_2
```

The lab shows four rules worth remembering:

1. **The spawner replicates the scene, not its state.** The server set `value = 50` before adding the coin, but the clients' coins have the scene's default, `1`. To send initial state, either use a `spawn_function` with data (step 2: hp and position arrived), or add a `MultiplayerSynchronizer` with *spawn* properties to the scene (next section).
2. **Only the spawner's authority spawns.** Bob's local `FreeMoney` coin exists only on bob: no error, no replication. This is a classic bug in client-authoritative games: "my bullets are invisible to others". Ask the server to spawn (an `any_peer` RPC), or give the client authority over its own spawner.
3. **Names must match on every peer**, so give nodes deterministic names. If you add a scene twice under the same parent, Godot normally renames the second one to something like `@Node2D@2`, which the spawner refuses: `ERROR: Unable to auto-spawn node with reserved name: @Node2D@2. Make sure to add your replicated scenes via 'add_child(node, true)' to produce valid names.` Use `add_child(node, true)` (`force_readable_name`: you get `Coin2`, `Coin3`…) or set unique names yourself (player nodes are usually named after the peer ID).
4. **Limits protect the receivers.** Spawning past `spawn_limit` fails on the server with `Spawn limit reached!`. The limit also applies on clients, so a malicious server (in peer-hosted games) cannot flood them.

Late joiners (carol) get the current state of the spawner, not its history: the despawned `GoldCoin` never reaches her.

## 19. MultiplayerSynchronizer

`MultiplayerSynchronizer` keeps properties of a node in sync from the synchronizer's **authority** to everyone else. You list the properties in a `SceneReplicationConfig` (in the editor: select the synchronizer, and the **Replication** bottom panel appears; click **Add property to sync**). For each property:

| Setting | Meaning |
|---|---|
| **Spawn** (`property_set_spawn`) | Send the value together with the spawn message, so the node is created with the right state (this fixes the coin problem above) |
| **Replicate**: `REPLICATION_MODE_ALWAYS` (default) | Send the value every `replication_interval` (every frame when `0`), in the *sync* stream (unreliable, latest state wins) |
| **Replicate**: `REPLICATION_MODE_ON_CHANGE` | Send only when the value changes, in the *delta* stream (reliable), checked every `delta_interval` |
| **Replicate**: `REPLICATION_MODE_NEVER` | Never after spawn (spawn-only properties) |

Paths are relative to `root_path` (default `..`, the synchronizer's parent): `.:position` is the parent's `position`, `Sprite2D:modulate` is a child's property.

Which mode to choose: *always* for things that change all the time (positions, velocities); *on change* for things that change rarely but must arrive (health, score, a door's state); *never* for spawn-time identity (the player's name, the skin). Synchronizers replicate **property values only**: no signals, no method calls, and for `Resource` or `Object` properties only what `var_to_bytes` can encode without objects. Use RPCs for events ("play this sound now").

The hero scene, written by hand so you can see the format the editor saves:

```gdscript
# file: mp/lab/hero.gd
extends Node2D

@export var hp: int = 100
@export var nickname: String = "nobody"
var mana: int = 0          # not in the replication config: never sent
```

```ini
; file: mp/lab/hero.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://lab/hero.gd" id="1"]

[sub_resource type="SceneReplicationConfig" id="cfg"]
properties/0/path = NodePath(".:position")
properties/0/spawn = true
properties/0/replication_mode = 1
properties/1/path = NodePath(".:hp")
properties/1/spawn = true
properties/1/replication_mode = 2
properties/2/path = NodePath(".:nickname")
properties/2/spawn = true
properties/2/replication_mode = 0

[node name="Hero" type="Node2D"]
script = ExtResource("1")

[node name="Sync" type="MultiplayerSynchronizer" parent="."]
replication_config = SubResource("cfg")
```

`replication_mode` is `0` never, `1` always, `2` on change. The lab spawns a hero, changes it, and then plays with **visibility**:

```gdscript
# file: mp/sync_lab.gd
extends SceneTree

const PORT := 58040
var lab: NetLab
var syncs := {"full": 0, "delta": 0}


func make_world(_who: String) -> Node:
	var world := Node2D.new()
	world.name = "World"
	var spawner := MultiplayerSpawner.new()
	spawner.name = "Spawner"
	spawner.spawn_path = ^".."
	spawner.add_spawnable_scene("res://lab/hero.tscn")
	world.add_child(spawner)
	spawner.spawned.connect(func(_n: Node) -> void: NetLab.say(world, "Hero spawned"))
	spawner.despawned.connect(func(_n: Node) -> void: NetLab.say(world, "Hero despawned"))
	return world


func report(title: String) -> void:
	await lab.flush(title)
	for who: String in ["server", "alice", "bob"]:
		var hero := lab.branches[who].get_node_or_null("World/Hero")
		if hero == null:
			print("  %-6s (no hero)" % who)
		else:
			print("  %-6s %s hp=%d nickname=%s mana=%d" % [who, hero.position, hero.hp, hero.nickname, hero.mana])


func _initialize() -> void:
	await process_frame
	lab = NetLab.new(self)
	await lab.start(PORT, ["alice", "bob"], make_world)
	var ids: Dictionary[String, int] = {}
	for id: int in NetLab.names:
		ids[NetLab.names[id]] = id

	var hero: Node2D = load("res://lab/hero.tscn").instantiate()
	hero.position = Vector2(1, 2)
	hero.hp = 80
	hero.nickname = "Brave"
	hero.mana = 7
	lab.node("server", "World").add_child(hero)
	await report("1. server spawns the hero with state")

	var alice_sync: MultiplayerSynchronizer = lab.node("alice", "World/Hero/Sync")
	alice_sync.synchronized.connect(func() -> void: syncs.full += 1)
	alice_sync.delta_synchronized.connect(func() -> void: syncs.delta += 1)

	hero.position = Vector2(10, 20)
	hero.hp = 75
	hero.nickname = "Renamed"
	hero.mana = 3
	await report("2. server changes everything")
	print("  alice got full syncs: %s, delta syncs: %s" % [syncs.full > 0, syncs.delta > 0])

	var sync: MultiplayerSynchronizer = hero.get_node("Sync")
	sync.public_visibility = false
	sync.set_visibility_for(ids.alice, true)
	await report("3. visibility: only alice may see the hero")

	sync.public_visibility = true
	var naive := func(peer: int) -> bool: return peer != ids.alice
	sync.add_visibility_filter(naive)
	sync.update_visibility()
	hero.hp = 60
	await report("4. public again, plus a filter meant to hide it from alice")

	sync.remove_visibility_filter(naive)
	sync.add_visibility_filter(func(peer: int) -> bool: return peer != 0 and peer != ids.alice)
	sync.update_visibility()
	hero.hp = 55
	await report("5. the same filter, also rejecting peer 0 (\"everyone\")")
	quit()
```

```console
$ godot --headless --no-header --path mp --script res://sync_lab.gd
--- 1. server spawns the hero with state
  alice  Hero spawned
  bob    Hero spawned
  server (1.0, 2.0) hp=80 nickname=Brave mana=7
  alice  (1.0, 2.0) hp=80 nickname=Brave mana=0
  bob    (1.0, 2.0) hp=80 nickname=Brave mana=0
--- 2. server changes everything
  server (10.0, 20.0) hp=75 nickname=Renamed mana=3
  alice  (10.0, 20.0) hp=75 nickname=Brave mana=0
  bob    (10.0, 20.0) hp=75 nickname=Brave mana=0
  alice got full syncs: true, delta syncs: true
--- 3. visibility: only alice may see the hero
  alice  Hero despawned
  alice  Hero spawned
  bob    Hero despawned
  server (10.0, 20.0) hp=75 nickname=Renamed mana=3
  alice  (10.0, 20.0) hp=75 nickname=Renamed mana=0
  bob    (no hero)
--- 4. public again, plus a filter meant to hide it from alice
  bob    Hero spawned
  server (10.0, 20.0) hp=60 nickname=Renamed mana=3
  alice  (10.0, 20.0) hp=60 nickname=Renamed mana=0
  bob    (10.0, 20.0) hp=60 nickname=Renamed mana=0
--- 5. the same filter, also rejecting peer 0 ("everyone")
  alice  Hero despawned
  server (10.0, 20.0) hp=55 nickname=Renamed mana=3
  alice  (no hero)
  bob    (10.0, 20.0) hp=55 nickname=Renamed mana=0
```

What happened, step by step:

1. **Spawn properties** arrive with the spawn: position, hp and nickname are right on the clients from the first frame. `mana` is not in the configuration, so it stays at its default.
2. After the spawn, `position` (always) and `hp` (on change) follow the server; `nickname` (never) does not, so the clients still show "Brave". The `synchronized` signal fired for the full (always) state and `delta_synchronized` for the on-change state.
3. **Visibility controls spawning.** Making the hero invisible to bob *despawned* it on bob; it would also stop all sync traffic to him. Alice was despawned and respawned while the server recomputed visibility, and the respawn brought the *current* spawn values (nickname "Renamed"). This is the tool for *interest management*: do not send what a player cannot see (other rooms, far-away units), which saves bandwidth and makes wallhacks pointless.
4. **A trap with filters.** With `public_visibility = true`, the synchronizer first asks the filters about peer `0`, meaning "everyone at once". The naive filter returned `true` for `0`, so the hero stayed visible to everyone, alice included.
5. A filter that returns `false` for `0` forces the per-peer check, and alice loses the hero. Filters are re-evaluated every frame (`visibility_update_mode`: `VISIBILITY_PROCESS_IDLE` by default, `VISIBILITY_PROCESS_PHYSICS`, or `VISIBILITY_PROCESS_NONE` and call `update_visibility()` yourself), so keep them cheap.

Visibility is computed as: (public, or `set_visibility_for(peer, true)`) **and** every filter returns `true`.

**Rates and bandwidth.** `replication_interval` (seconds between *always* updates; `0` = every network frame) and `delta_interval` (seconds between *on change* checks) are the knobs. Twenty updates per second (`0.05`) is plenty for most games when clients interpolate (next paragraph). `SceneMultiplayer.max_sync_packet_size` (1350 bytes by default, under the typical MTU) and `max_delta_packet_size` cap the packets; a synchronizer with too much state is split or refused, so keep each one small.

**Interpolation is not built in.** A synchronizer sets the property as soon as a packet arrives, so at 20 updates per second remote players move in visible steps. The usual fix is to replicate the state into separate variables (`net_position`) and let the receiving side move the visible node smoothly towards it, or keep a small buffer of timestamped snapshots and render the past ([section 24](#24-netcode-prediction-reconciliation-interpolation) shows both). Enable [physics interpolation](06-physics.md) as well if your movement runs in `_physics_process`.

**Authority of a synchronizer.** The synchronizer node's multiplayer authority sends; everyone else receives. The authority of the *synchronized* node does not matter. So a client can own a synchronizer on its `Input` child node (client to server) while the server owns the synchronizer for the player's position (server to clients). A peer that receives sync data for a synchronizer it is the authority of ignores it.

## 20. Authentication

By default, any program that speaks the protocol can connect. `SceneMultiplayer` can hold every new connection in an **authenticating** state until both sides agree. While a peer authenticates, it can exchange raw messages with the server, but it is not in `get_peers()`, cannot call RPCs and receives no spawns or syncs; `peer_connected` (on the server) and `connected_to_server` (on the client) fire only after authentication.

| Piece | Where | Meaning |
|---|---|---|
| `auth_callback: Callable` | both sides | Set it to enable authentication. Called as `callback(peer_id, data: PackedByteArray)` for every auth message received |
| `send_auth(peer_id, data)` | both sides | Send an auth message (the client sends to `1`) |
| `complete_auth(peer_id)` | both sides | "I am satisfied with this peer." The connection opens when **both** sides have called it |
| `disconnect_peer(peer_id)` | server | Reject a peer |
| `auth_timeout` | both sides | Seconds before an unfinished authentication is dropped (3 s by default) |
| `peer_authenticating(id)` / `peer_authentication_failed(id)` | signals | Started / failed or timed out |

A typical flow: the client sends a token it got from your login web service (`HTTPRequest`, sections 3–4), the server checks it (another HTTP call to the same service, or a signature check), answers with a welcome message, and both complete. Never send a plain password to a game server you do not control; here the "password" keeps the example short:

```gdscript
# file: mp/auth_lab.gd
extends SceneTree

const PORT := 58050
const PASSWORDS := {"alice": "open sesame", "bob": "let me in"}   # bob's is wrong
var lab: NetLab


## Inside the callbacks, use lab.apis[who] rather than capturing `api`: a lambda stored
## in the API that captures the API itself is a reference cycle, which leaks at exit.
func configure(who: String, api: SceneMultiplayer) -> void:
	api.auth_timeout = 2.0
	var note := func(text: String) -> void: NetLab._lines.append([who, NetLab._lines.size(), text])
	if who == "server":
		api.auth_callback = func(id: int, data: PackedByteArray) -> void:
			var password := data.get_string_from_utf8()
			if password == "open sesame":
				note.call("password ok, welcome")
				lab.apis[who].send_auth(id, "welcome".to_utf8_buffer())
				lab.apis[who].complete_auth(id)
			else:
				note.call("wrong password '%s', kicking" % password)
				lab.apis[who].disconnect_peer(id)
		api.peer_authenticating.connect(func(_id: int) -> void: note.call("a peer is authenticating"))
		api.peer_authentication_failed.connect(func(_id: int) -> void: note.call("authentication failed"))
		api.peer_connected.connect(func(_id: int) -> void: note.call("peer_connected"))
	else:
		# The client also needs an auth_callback: it receives the server's answer there.
		api.auth_callback = func(id: int, data: PackedByteArray) -> void:
			note.call("server says '%s'" % data.get_string_from_utf8())
			lab.apis[who].complete_auth(id)
		api.peer_authenticating.connect(func(id: int) -> void:
			note.call("authenticating with the server, sending password")
			lab.apis[who].send_auth(id, PASSWORDS[who].to_utf8_buffer()))
		api.peer_authentication_failed.connect(func(_id: int) -> void: note.call("authentication failed"))
		api.connected_to_server.connect(func() -> void: note.call("connected_to_server"))
		api.server_disconnected.connect(func() -> void: note.call("server_disconnected"))


func _initialize() -> void:
	await process_frame
	lab = NetLab.new(self)
	var make := func(_who: String) -> Node: return Node.new()
	await lab.start(PORT, ["alice"], make, configure)
	await lab.flush("alice (right password)")
	lab.add_peer("bob", PORT, make, configure)
	await lab.flush("bob (wrong password)", 60)
	print("server peers: ", Array(lab.apis.server.get_peers()).map(NetLab.name_of))
	quit()
```

```console
$ godot --headless --no-header --path mp --script res://auth_lab.gd
--- alice (right password)
  server a peer is authenticating
  server password ok, welcome
  server peer_connected
  alice  authenticating with the server, sending password
  alice  server says 'welcome'
  alice  connected_to_server
--- bob (wrong password)
  server a peer is authenticating
  server wrong password 'let me in', kicking
  bob    authenticating with the server, sending password
  bob    authentication failed
  bob    server_disconnected
server peers: ["alice"]
```

## 21. Other peers: WebSocket, offline and raw bytes

**`WebSocketMultiplayerPeer`** runs the same high-level API over WebSockets, which is the only option for a **Web export** that talks to a server (browsers have no UDP). Its API mirrors ENet's: `create_server(port, bind_address, tls_server_options)` and `create_client("ws://host:port", tls_client_options)`. Everything above (RPCs, spawners, synchronizers, authentication) works unchanged; only the transport differs. Two differences to keep in mind: WebSocket is TCP underneath, so "unreliable" RPCs are in fact delivered reliably and in order (and a lost packet delays everything behind it), and channels are ignored. A native server can offer both transports at once only by running two `MultiplayerAPI`s; most games pick WebSocket for everyone when a Web build exists.

**`OfflineMultiplayerPeer`** is what every `MultiplayerAPI` holds before you assign a real peer: unique ID `1`, `is_server()` is `true`, no other peers. Calling `rpc()` on a `call_local` method just runs it locally. This lets single-player code reuse the multiplayer code paths, and it is how you "go offline" after a session: assign `OfflineMultiplayerPeer.new()` (or `null`, which does the same) to `multiplayer.multiplayer_peer`.

**Raw bytes.** `SceneMultiplayer.send_bytes(bytes, id = 0, mode = TRANSFER_MODE_RELIABLE, channel = 0)` sends a `PackedByteArray` that arrives in the `peer_packet(id, bytes)` signal, bypassing node paths and RPC encoding. Use it for your own compact messages (voice chat, a custom snapshot format) next to normal RPCs.

All three in one script: a WebSocket session (server and one client, each in its own branch), a raw-bytes message, and then the offline peer:

```gdscript
# file: mp/ws_offline_lab.gd
extends SceneTree

const PORT := 58060


func _initialize() -> void:
	await process_frame
	var branches: Dictionary[String, Node] = {}
	var apis: Dictionary[String, SceneMultiplayer] = {}
	for who: String in ["server", "alice"]:
		var branch := Node.new()
		branch.name = who.capitalize()
		root.add_child(branch)
		var echo := Node.new()
		echo.name = "Echo"
		echo.set_script(load("res://lab/echo_node.gd"))
		branch.add_child(echo)
		var api := SceneMultiplayer.new()
		set_multiplayer(api, branch.get_path())
		var peer := WebSocketMultiplayerPeer.new()
		if who == "server":
			print("ws server: ", error_string(peer.create_server(PORT, "127.0.0.1")))
		else:
			print("ws client: ", error_string(peer.create_client("ws://127.0.0.1:%d" % PORT)))
		api.multiplayer_peer = peer
		branches[who] = branch
		apis[who] = api
	apis.server.peer_packet.connect(func(_id: int, bytes: PackedByteArray) -> void:
		print("server: raw packet ", bytes.get_string_from_utf8()))

	while apis.alice.get_unique_id() not in apis.server.get_peers():
		await process_frame
	print("connected over WebSocket; alice is server? ", apis.alice.is_server())
	branches.alice.get_node("Echo").ping.rpc_id(1, "hello over ws")
	apis.alice.send_bytes("raw bytes!".to_utf8_buffer(), 1)
	for i in 10:
		await process_frame

	# Back to offline: the API keeps working, as a single-player "server".
	apis.alice.multiplayer_peer = OfflineMultiplayerPeer.new()
	print("offline: id=%d is_server=%s peers=%s" % [apis.alice.get_unique_id(), apis.alice.is_server(), apis.alice.get_peers()])
	branches.alice.get_node("Echo").ping.rpc("call_local still runs offline")
	quit()
```

```gdscript
# file: mp/lab/echo_node.gd
extends Node


@rpc("any_peer", "call_local", "reliable")
func ping(text: String) -> void:
	var where := "server" if multiplayer.is_server() else "client"
	print("%s: ping '%s' from peer %s" % [where, text, "1 (myself)" if multiplayer.get_remote_sender_id() == 1 else "<client>"])
```

```console
$ godot --headless --no-header --path mp --script res://ws_offline_lab.gd
ws server: OK
ws client: OK
connected over WebSocket; alice is server? false
server: ping 'hello over ws' from peer <client>
server: raw packet raw bytes!
offline: id=1 is_server=true peers=[]
server: ping 'call_local still runs offline' from peer 1 (myself)
```

Both sides wrote what they saw. Alice's connection opened only after the server's `complete_auth` *and* her own `complete_auth` (called when the welcome message arrived). Bob was kicked during authentication: the server never emitted `peer_connected` for him, and he got `peer_authentication_failed` followed by `server_disconnected`, never `connected_to_server`.

Two design notes. The auth exchange can have as many round trips as you like (a challenge-response with `Crypto.hmac_digest()` avoids sending any secret at all). And authentication is also the right moment to check the **protocol version** and refuse outdated clients with a clear message, before they can send a single RPC.

## 22. A server-authoritative arena

This larger example puts the pieces together in a small but complete server-authoritative game, run as three processes:

- The **server** owns everything. Players connect with a name and a password (authentication), the server spawns a player node for each (`MultiplayerSpawner`), and places coins.
- **Clients send inputs, not positions.** Each input is a numbered "move one step" request sent by RPC. The server checks that the sender owns the player, that the sequence number is the next one and the direction is valid, moves the player, keeps it inside the arena walls, and awards coins.
- The **state flows back** through a `MultiplayerSynchronizer` on each player: position always, score and last processed input number on change, the display name once at spawn.
- Bob also tries to cheat by moving alice's player; the server refuses.

```
arena/
├── arena.tscn      Arena (Node2D, arena.gd)
│                   ├── Players (Node2D)        players are spawned here
│                   ├── Coins (Node2D)          coins are spawned here
│                   ├── PlayerSpawner           spawnable: player.tscn
│                   └── CoinSpawner             spawnable: coin.tscn
├── player.tscn     Player (Node2D, player.gd) + Sync (MultiplayerSynchronizer)
└── coin.tscn       Coin (Node2D) + Sync (position, spawn only)
```

```ini
; file: mp/arena/player.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://arena/player.gd" id="1"]

[sub_resource type="SceneReplicationConfig" id="cfg"]
properties/0/path = NodePath(".:position")
properties/0/spawn = true
properties/0/replication_mode = 1
properties/1/path = NodePath(".:display_name")
properties/1/spawn = true
properties/1/replication_mode = 0
properties/2/path = NodePath(".:score")
properties/2/spawn = true
properties/2/replication_mode = 2
properties/3/path = NodePath(".:last_seq")
properties/3/spawn = true
properties/3/replication_mode = 2

[node name="Player" type="Node2D"]
script = ExtResource("1")

[node name="Sync" type="MultiplayerSynchronizer" parent="."]
replication_interval = 0.05
replication_config = SubResource("cfg")
```

```gdscript
# file: mp/arena/player.gd
extends Node2D
## A player. The node is named after its owner's peer id; the server is its authority.

signal moved(player: Node2D)
signal cheat_attempt(sender: int, player: Node2D)

const STEP := 32.0
const ARENA := Rect2(0, 0, 128, 128)

@export var display_name: String = ""
@export var score: int = 0
@export var last_seq: int = 0        # last input the server applied (for reconciliation)


func owner_id() -> int:
	return name.to_int()


## Clients ask; the server decides. any_peer because clients call it on a server-owned node.
@rpc("any_peer", "call_remote", "reliable")
func request_move(seq: int, direction: Vector2i) -> void:
	if not multiplayer.is_server():
		return
	var sender := multiplayer.get_remote_sender_id()
	if sender != owner_id():
		cheat_attempt.emit(sender, self)
		return
	if seq != last_seq + 1 or absi(direction.x) + absi(direction.y) != 1:
		return                              # duplicate, out of order, or not one step
	last_seq = seq
	var target := position + Vector2(direction) * STEP
	# The server enforces the rules: here, the arena walls.
	position = target.clamp(ARENA.position, ARENA.end)
	moved.emit(self)
```

```ini
; file: mp/arena/coin.tscn
[gd_scene format=3]

[sub_resource type="SceneReplicationConfig" id="cfg"]
properties/0/path = NodePath(".:position")
properties/0/spawn = true
properties/0/replication_mode = 0

[node name="Coin" type="Node2D"]

[node name="Sync" type="MultiplayerSynchronizer" parent="."]
replication_config = SubResource("cfg")
```

```ini
; file: mp/arena/arena.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://arena/arena.gd" id="1"]

[node name="Arena" type="Node2D"]
script = ExtResource("1")

[node name="Players" type="Node2D" parent="."]

[node name="Coins" type="Node2D" parent="."]

[node name="PlayerSpawner" type="MultiplayerSpawner" parent="."]
_spawnable_scenes = PackedStringArray("res://arena/player.tscn")
spawn_path = NodePath("../Players")
spawn_limit = 8

[node name="CoinSpawner" type="MultiplayerSpawner" parent="."]
_spawnable_scenes = PackedStringArray("res://arena/coin.tscn")
spawn_path = NodePath("../Coins")
```

The arena script is both server and client; the command line decides. Each client is a small bot that plays a fixed list of moves, so the run is repeatable:

```gdscript
# file: mp/arena/arena.gd
extends Node2D
## godot --path mp res://arena/arena.tscn -- --server
## godot --path mp res://arena/arena.tscn -- --name=alice --moves=RRRRRR

const PORT := 57128
const PASSWORD := "arena-2026"
const COIN_POSITIONS: Array[Vector2] = [Vector2(64, 0), Vector2(0, 96), Vector2(200, 200)]
const DIRECTIONS := {"R": Vector2i.RIGHT, "L": Vector2i.LEFT, "U": Vector2i.UP, "D": Vector2i.DOWN}

var role := ""
var api := SceneMultiplayer.new()
var names: Dictionary[int, String] = {}      # server: peer id -> player name
var finished: Array[int] = []                # server: peers that sent all their moves
var moves := ""                              # client: the bot's moves, e.g. "RRDD"
var cheat := false                           # client: also try to move someone else


func _ready() -> void:
	# Use our own SceneMultiplayer for this branch (/root/Arena), so we can set auth first.
	get_tree().set_multiplayer(api, get_path())
	var args := {}
	for arg in OS.get_cmdline_user_args():
		args[arg.get_slice("=", 0)] = arg.get_slice("=", 1)
	get_tree().create_timer(30.0).timeout.connect(func() -> void:
		say("timeout!")
		get_tree().quit(1))
	if args.has("--server") or OS.has_feature("dedicated_server"):
		start_server()
	else:
		start_client(args["--name"], args.get("--moves", ""), args.has("--cheat"))


func say(text: String) -> void:
	print("%s: %s" % [role, text])


func players() -> Array[Node]:
	var list := $Players.get_children()
	list.sort_custom(func(a: Node, b: Node) -> bool: return a.display_name < b.display_name)
	return list


# --- Server ---------------------------------------------------------------------

func start_server() -> void:
	role = "server"
	api.auth_callback = _server_auth
	api.server_relay = false                  # clients only ever talk to the server
	api.peer_connected.connect(_on_player_joined)
	var peer := ENetMultiplayerPeer.new()
	peer.set_bind_ip("127.0.0.1")
	var err := peer.create_server(PORT, 8)
	if err != OK:
		say("cannot listen: " + error_string(err))
		get_tree().quit(1)
		return
	api.multiplayer_peer = peer
	say("listening (display server: %s, dedicated_server feature: %s)" % [
			DisplayServer.get_name(), OS.has_feature("dedicated_server")])


func _server_auth(id: int, data: PackedByteArray) -> void:
	var hello: Variant = JSON.parse_string(data.get_string_from_utf8())
	if hello is Dictionary and hello.get("password") == PASSWORD and hello.get("name", "") is String:
		names[id] = (hello.name as String).left(12)
		api.complete_auth(id)
	else:
		api.disconnect_peer(id)


func _on_player_joined(id: int) -> void:
	var player: Node2D = preload("res://arena/player.tscn").instantiate()
	player.name = str(id)                     # same name on every peer, from the id
	player.display_name = names[id]
	player.moved.connect(_on_player_moved)
	player.cheat_attempt.connect(func(sender: int, target: Node2D) -> void:
		say("rejected: %s tried to move %s's player" % [names[sender], target.display_name]))
	$Players.add_child(player)                # the spawner replicates it
	if $Players.get_child_count() == 2:
		# Join order is a race, so start positions follow the names: (0, 0), (0, 32).
		var sorted := players()
		for i in sorted.size():
			sorted[i].position = Vector2(0, 32 * i)
		for i in COIN_POSITIONS.size():
			var coin: Node2D = preload("res://arena/coin.tscn").instantiate()
			coin.name = "Coin%d" % i
			coin.position = COIN_POSITIONS[i]
			$Coins.add_child(coin)
		say("players: %s; coins placed" % ", ".join(players().map(func(p: Node) -> String: return p.display_name)))
		start_game.rpc()


func _on_player_moved(player: Node2D) -> void:
	for coin in $Coins.get_children():
		if coin.position == player.position:
			player.score += 1
			coin.queue_free()                 # despawned everywhere


@rpc("any_peer", "reliable")
func done_moving() -> void:
	finished.append(api.get_remote_sender_id())
	if finished.size() < 2:
		return
	await get_tree().create_timer(0.5).timeout    # let the last syncs arrive
	for p in players():
		say("final: %s at %s, score %d, %d inputs applied" % [p.display_name, p.position, p.score, p.last_seq])
	show_results.rpc()
	await get_tree().create_timer(0.5).timeout
	api.multiplayer_peer.close()
	# Switch to offline at once, or the synchronizers would still try to send this frame.
	api.multiplayer_peer = OfflineMultiplayerPeer.new()
	say("shutting down")
	get_tree().quit()


# --- Client ---------------------------------------------------------------------

func start_client(player_name: String, p_moves: String, p_cheat: bool) -> void:
	role = player_name
	moves = p_moves
	cheat = p_cheat
	api.auth_callback = func(_id: int, _data: PackedByteArray) -> void: pass
	api.peer_authenticating.connect(func(id: int) -> void:
		var hello := {"name": player_name, "password": PASSWORD}
		api.send_auth(id, JSON.stringify(hello).to_utf8_buffer())
		api.complete_auth(id))
	api.connected_to_server.connect(func() -> void: say("connected and authenticated"))
	api.server_disconnected.connect(func() -> void:
		say("server closed the session")
		get_tree().quit())
	var peer := ENetMultiplayerPeer.new()
	peer.create_client("127.0.0.1", PORT)
	api.multiplayer_peer = peer


@rpc("authority", "reliable")
func start_game() -> void:
	say("game started; players: %s" % ", ".join(players().map(func(p: Node) -> String: return p.display_name)))
	var me: Node2D = $Players.get_node(str(api.get_unique_id()))
	for i in moves.length():
		me.request_move.rpc_id(1, i + 1, DIRECTIONS[moves[i]])
		await get_tree().process_frame        # one input per frame, like a real game
	if cheat:
		for p in players():
			if p != me:
				p.request_move.rpc_id(1, 1, Vector2i.DOWN)
	done_moving.rpc_id(1)


@rpc("authority", "reliable")
func show_results() -> void:
	for p in players():
		say("I see %s at %s with score %d" % [p.display_name, p.position, p.score])
	say("coins left: %s" % ", ".join($Coins.get_children().map(func(c: Node) -> String: return str(c.position))))
```

Alice walks right six times (into the wall at x = 128), bob walks down three times and also tries to move alice:

```console
$ godot --headless --no-header --path mp res://arena/arena.tscn -- --server > arena_server.log 2>&1 &
$ sh net/tools/wait_for.sh arena_server.log "listening"
$ (godot --headless --no-header --path mp res://arena/arena.tscn -- --name=alice --moves=RRRRRR > alice.log 2>&1 & godot --headless --no-header --path mp res://arena/arena.tscn -- --name=bob --moves=DDD --cheat > bob.log 2>&1; wait)
$ sh net/tools/wait_for.sh arena_server.log "shutting down"
$ cat arena_server.log
server: listening (display server: headless, dedicated_server feature: false)
server: players: alice, bob; coins placed
server: rejected: bob tried to move alice's player
server: final: alice at (128.0, 0.0), score 1, 6 inputs applied
server: final: bob at (0.0, 128.0), score 1, 3 inputs applied
server: shutting down
$ cat alice.log
alice: connected and authenticated
alice: game started; players: alice, bob
alice: I see alice at (128.0, 0.0) with score 1
alice: I see bob at (0.0, 128.0) with score 1
alice: coins left: (200.0, 200.0)
alice: server closed the session
$ cat bob.log
bob: connected and authenticated
bob: game started; players: alice, bob
bob: I see alice at (128.0, 0.0) with score 1
bob: I see bob at (0.0, 128.0) with score 1
bob: coins left: (200.0, 200.0)
bob: server closed the session
```

The three logs agree, and every number in them was decided by the server:

- Alice asked for six steps right, but the arena ends at x = 128, so the server stopped her there; all **six inputs were applied** (`last_seq` = 6), the last two just did not move her. Her client never computes a position: it shows what the server synchronizes.
- Both players picked up the coin on their path; the coin at (200, 200) is out of reach. Scores travel with *on change* replication; the collected coins were **despawned** on the clients by the spawner.
- Bob's attempt to move alice's player was refused with a log line on the server. The method is `any_peer` (clients must be able to call it), so the ownership check in `request_move` is the only thing standing between the game and a cheater. This is the general pattern: **`any_peer` RPCs are requests; the server validates the sender and the arguments**.
- `server_relay = false`: clients never hear from each other directly, which is right for a game where everything goes through the server anyway.
- Sending one input per frame by reliable RPC is the simplest correct scheme. Fast action games send the *last few* inputs in every unreliable packet instead (so a lost packet is covered by the next one), and the server acknowledges the latest sequence number it applied, which is what `last_seq` is for: the client needs it for reconciliation ([section 24](#24-netcode-prediction-reconciliation-interpolation)).

## 23. Dedicated servers

A **dedicated server** is a game process with no player in front of it: it runs the simulation, accepts connections and nothing else. A **listen server** is a player's game that also hosts. Godot makes the same project serve both roles; what changes is how you start and export it.

**Headless mode.** `--headless` replaces the display server and the audio driver with dummies: no window, no GPU needed, `RenderingServer` calls do nothing. Scripts, physics, navigation, animation and networking all run. `DisplayServer.get_name()` returns `"headless"`, which is a handy test, as is a command-line flag after `--` (read with `OS.get_cmdline_user_args()`), or a feature tag.

**Feature tags.** `OS.has_feature("dedicated_server")` is `true` in a binary exported with the *dedicated server* option. You can add your own tags to a preset (`custom_features="server"`) and check them with `OS.has_feature("server")`. The arena uses `args.has("--server") or OS.has_feature("dedicated_server")`, so the same scene runs as a server from the editor (with the flag) and as an exported server (without).

**Exporting a dedicated server.** In **Project > Export...**, add a Linux preset, and in its **Resources** tab set **Export Mode** to **Export as dedicated server**. That sets the `dedicated_server` feature, makes the binary start headless by itself, and lets you mark resources as *Strip Visuals* (textures, meshes and sounds are replaced by small placeholders, so the server package is smaller and loads faster), *Keep* or *Remove*, per file or folder. In `export_presets.cfg` it is the `dedicated_server=true` line. Export templates must be installed (see [guide 14](14-export-debugging-performance-and-testing.md)).

The arena gets a main scene, so the exported binary knows what to run (this replaces the earlier `mp/project.godot`), and a preset:

```ini
; file: mp/project.godot
config_version=5

[application]
config/name="G12 Multiplayer"
run/main_scene="res://arena/arena.tscn"
run/max_fps=60
run/flush_stdout_on_print=true
```

```ini
; file: mp/export_presets.cfg
[preset.0]

name="Linux Server"
platform="Linux"
runnable=true
dedicated_server=true
custom_features=""
export_filter="all_resources"
include_filter=""
exclude_filter="lab/*"
export_path="build/arena_server.x86_64"

[preset.0.options]

binary_format/embed_pck=true
binary_format/architecture="x86_64"
```

`binary_format/embed_pck=true` puts the game data inside the executable, so the server is a single file. The export prints a lot of progress (hidden here), and the output folder must exist:

```console
$ mkdir -p mp/build
$ (godot --headless --path mp --export-release "Linux Server" build/arena_server.x86_64; true) >/dev/null 2>&1
$ ls mp/build
arena_server.x86_64
```

Now the exported server, started *without* `--headless` and without `--server`, and the same two clients run from the editor binary:

```console
$ ./mp/build/arena_server.x86_64 > ded.log 2>&1 &
$ sh net/tools/wait_for.sh ded.log "listening"
$ (godot --headless --no-header --path mp res://arena/arena.tscn -- --name=alice --moves=RRRRRR > alice.log 2>&1 & godot --headless --no-header --path mp res://arena/arena.tscn -- --name=bob --moves=DDD --cheat > bob.log 2>&1; wait)
$ sh net/tools/wait_for.sh ded.log "shutting down"
$ cat ded.log
Godot Engine v4.8.stable.official.6b1d9928d - https://godotengine.org

server: listening (display server: headless, dedicated_server feature: true)
server: players: alice, bob; coins placed
server: rejected: bob tried to move alice's player
server: final: alice at (128.0, 0.0), score 1, 6 inputs applied
server: final: bob at (0.0, 128.0), score 1, 3 inputs applied
server: shutting down
$ rm -r mp/build
```

The first line is the engine banner, which exported release builds print (the editor commands in this guide hide it with `--no-header`). The server found its role from the feature tag and runs headless although nobody asked it to. (While writing this guide the exported server was also started with an X display available, on a virtual X server: it still chose the headless display server.)

**Running it for real.** A Linux server is usually started by systemd or in a container. A minimal Dockerfile (not run here; any small glibc-based Linux image works, because the export is a single binary):

```dockerfile
FROM debian:13-slim
COPY build/arena_server.x86_64 /srv/arena_server
EXPOSE 57128/udp
USER nobody
CMD ["/srv/arena_server"]
```

Checklist for a dedicated server:

- **Open the port for the right protocol**: UDP for ENet, TCP for WebSocket. Bind to all interfaces in production (`set_bind_ip("*")`, the default) and to `127.0.0.1` in tests.
- **Cap the frame rate** (`application/run/max_fps`, or `--max-fps 60`): a headless server otherwise spins a CPU core. Physics still ticks at `physics/common/physics_ticks_per_second`.
- **Flush logs** (`run/flush_stdout_on_print`), and log in a format your hosting reads. `print()` goes to stdout, `push_error()` and engine errors to stderr.
- **Do not depend on the screen**: no `Viewport` textures, no `get_viewport().get_mouse_position()`, no `Input` (there is no player). Keep game rules in plain nodes and data, and keep visuals in child nodes the server can ignore or free when `DisplayServer.get_name() == "headless"`.
- **Handle shutdown**: stop accepting players (`refuse_new_connections`), tell clients, save state, then quit. A crash restarts cleanly only if the server can start from a saved or empty state.
- **One process per match** is the common model: a matchmaker (often an HTTP service) starts a server process on a free port and sends its address to the players.

## 24. Netcode: prediction, reconciliation, interpolation

A server-authoritative game has a problem that no API solves for you: **latency**. If the round trip to the server takes 100 ms, a client that waits for the server before moving its own character feels sluggish, and other players' characters arrive as a series of jumps. The standard techniques:

- **Client-side prediction**: the client applies its own inputs immediately, with the same movement code as the server, and sends them (numbered) to the server.
- **Server reconciliation**: when an authoritative state arrives ("you are at x, and I applied your inputs up to number n"), the client resets to it and *replays* the inputs after `n` that the server has not seen yet. If the prediction was right, nothing visible changes; if the server disagreed (a wall the client did not know about, a collision with another player), the client snaps or blends to the corrected position.
- **Entity interpolation**: other players are drawn slightly in the past (for example 100 ms), between two known snapshots, so they move smoothly even though updates arrive 20 times per second and sometimes late.
- **Lag compensation**: when a client says "I shot at time t", the server rewinds the other players' hitboxes to where that client *saw* them (its time minus latency and interpolation delay) to decide the hit. Fair for the shooter, occasionally surprising for the victim ("I was already behind the wall!"), so cap the rewind (for example 200 ms).
- **Extrapolation** (dead reckoning): guessing ahead from the last velocity when snapshots are late. Good for vehicles and projectiles, bad for agile characters.

The simulation below shows the first three with a fake network that delays every message by 3 ticks in each direction. The client holds "right" for 8 ticks; the server has a door at x = 5 that the client does not know about. Three clients are compared: one that only shows the server state, one that predicts but never reconciles (it trusts the server state blindly when it arrives), and one that predicts and reconciles:

```gdscript
# file: net/netcode_sim.gd
extends SceneTree
## Deterministic simulation of prediction and reconciliation with 3 ticks of latency each way.

const LATENCY := 3
const DOOR := 5            # the server knows about it; the client's prediction does not

var server_x := 0
var server_last_seq := 0
var to_server: Array[Dictionary] = []   # messages in flight: {"arrive": tick, ...}
var to_client: Array[Dictionary] = []

var naive_x := 0           # client A: shows only what the server says
var blind_x := 0           # client B: predicts, then overwrites with server state
var recon_x := 0           # client C: predicts and reconciles
var pending: Array[Dictionary] = []     # client C: inputs not yet acknowledged


## The shared movement rule. The server passes the door; the client does not know it.
func step(x: int, dir: int, door: int) -> int:
	return mini(x + dir, door)


func _initialize() -> void:
	print("tick input | only-server  predict  predict+reconcile | server")
	for tick in 14:
		var dir := 1 if tick < 8 else 0
		var seq := tick + 1
		# --- client: predict and send
		if dir != 0:
			blind_x = step(blind_x, dir, 1000)
			recon_x = step(recon_x, dir, 1000)
			pending.append({"seq": seq, "dir": dir})
			to_server.append({"arrive": tick + LATENCY, "seq": seq, "dir": dir})
		# --- server: apply inputs that arrived, send state back
		for msg in to_server.filter(func(m: Dictionary) -> bool: return m.arrive == tick):
			server_x = step(server_x, msg.dir, DOOR)
			server_last_seq = msg.seq
		to_client.append({"arrive": tick + LATENCY, "x": server_x, "last_seq": server_last_seq})
		# --- client: receive state
		for state in to_client.filter(func(m: Dictionary) -> bool: return m.arrive == tick):
			naive_x = state.x
			blind_x = state.x
			# Reconciliation: drop acknowledged inputs, replay the rest on top of the server state.
			pending = pending.filter(func(p: Dictionary) -> bool: return p.seq > state.last_seq)
			recon_x = state.x
			for p in pending:
				recon_x = step(recon_x, p.dir, 1000)
		print("%4d %5s | %11d %8d %18d | %6d" % [tick, "right" if dir else "-", naive_x, blind_x, recon_x, server_x])
	quit()
```

```console
$ godot --headless --no-header --path net --script res://netcode_sim.gd
tick input | only-server  predict  predict+reconcile | server
   0 right |           0        1                  1 |      0
   1 right |           0        2                  2 |      0
   2 right |           0        3                  3 |      0
   3 right |           0        0                  4 |      1
   4 right |           0        0                  5 |      2
   5 right |           0        0                  6 |      3
   6 right |           1        1                  7 |      4
   7 right |           2        2                  8 |      5
   8     - |           3        3                  8 |      5
   9     - |           4        4                  8 |      5
  10     - |           5        5                  8 |      5
  11     - |           5        5                  7 |      5
  12     - |           5        5                  6 |      5
  13     - |           5        5                  5 |      5
```

How to read it:

- **Only-server** (column 1) is always right but 6 ticks (one round trip) late: at 60 ticks per second and 50 ms each way, that is 100 ms of input lag on every key press.
- **Predict without reconciling** (column 2) responds instantly for three ticks, then the first server state arrives, says "x = 0" (true when it was sent, 3 ticks ago), and yanks the character back from 3 to 0. From then on, every prediction is overwritten by an old state, so the character jumps back and then lags exactly like column 1: the infamous *rubber-banding*.
- **Predict and reconcile** (column 3) responds instantly *and* agrees with the server whenever the prediction was right: each server state is the past, and replaying the not-yet-acknowledged inputs on top of it brings it to the present. The door is where it goes wrong: the client, not knowing about it, predicted up to x = 8; as the server's acknowledgements of the blocked inputs arrive (ticks 11 to 13), the replayed inputs shrink and the client converges to 5. Real games hide such corrections by blending the displayed position towards the corrected one over a few frames, and make prediction as accurate as possible by sharing the movement code and the world state between client and server (`CharacterBody2D.move_and_slide()` behaves the same on both, given the same inputs and the same colliders).

In Godot terms: the client keeps its inputs in an array with sequence numbers and sends them to the server (as in the arena); the server applies them in `_physics_process` and synchronizes the position plus `last_seq`; the client's player script runs the movement for its own inputs immediately and, in the synchronizer's `synchronized` signal (or a setter on the replicated property), rewinds to the server state and replays the pending inputs. For this to work, replicate the authoritative state into separate variables, not straight into the node's visible `position`.

**Interpolation**, the other half, for remote players. Snapshots come every 3 ticks (20 per second at 60 ticks per second); drawing remote players a little in the past lets you always interpolate between two known snapshots:

```gdscript
# file: net/interpolation_sim.gd
extends SceneTree
## A remote player moves 30 px per tick. Snapshots arrive every 3 ticks.
## We render 4 ticks in the past and interpolate between the two surrounding snapshots.

const SNAPSHOT_EVERY := 3
const DELAY := 4
var snapshots: Array[Vector2] = []     # [tick, x] pairs, as received


func sample(render_tick: float) -> float:
	for i in range(snapshots.size() - 1, -1, -1):
		var a := snapshots[i]
		if a.x <= render_tick:
			if i + 1 < snapshots.size():
				var b := snapshots[i + 1]
				return lerpf(a.y, b.y, (render_tick - a.x) / (b.x - a.x))
			return a.y                 # no newer snapshot: hold (or extrapolate)
	return snapshots[0].y if snapshots else 0.0


func _initialize() -> void:
	print("tick | true x | latest snapshot | interpolated (rendered %d ticks behind)" % DELAY)
	for tick in 13:
		var true_x := 30.0 * tick
		if tick % SNAPSHOT_EVERY == 0:
			snapshots.append(Vector2(tick, true_x))
		var latest := snapshots[-1].y
		var shown := sample(tick - DELAY)
		print("%4d | %6.0f | %15.0f | %6.0f" % [tick, true_x, latest, shown])
	quit()
```

```console
$ godot --headless --no-header --path net --script res://interpolation_sim.gd
tick | true x | latest snapshot | interpolated (rendered 4 ticks behind)
   0 |      0 |               0 |      0
   1 |     30 |               0 |      0
   2 |     60 |               0 |      0
   3 |     90 |              90 |      0
   4 |    120 |              90 |      0
   5 |    150 |              90 |     30
   6 |    180 |             180 |     60
   7 |    210 |             180 |     90
   8 |    240 |             180 |    120
   9 |    270 |             270 |    150
  10 |    300 |             270 |    180
  11 |    330 |             270 |    210
  12 |    360 |             360 |    240
```

The "latest snapshot" column moves in jumps of 90 pixels every third tick; the interpolated column moves 30 pixels every tick, smoothly, at the cost of showing the player 4 ticks (about 67 ms) in the past. The delay must cover the snapshot interval plus some jitter; if a snapshot is late, the renderer holds or extrapolates briefly. In a game, store `[timestamp, state]` pairs when the synchronizer delivers them (the `synchronized` signal), and render remote players at `now - delay`. Godot's own physics interpolation ([guide 06](06-physics.md)) solves a different problem (physics ticks versus render frames) and combines well with this.

### Bandwidth

Budget it before you build. A snapshot of a moving character is roughly position (8 bytes as two 32-bit floats), velocity (8), rotation (4) and a few flags: about 24 bytes, plus about 30 bytes of UDP/IP and ENet headers per packet. With 16 players at 20 snapshots per second, the server sends each client 16 × 24 × 20 ≈ 7.7 KB/s of payload, about 120 KB/s for all clients: fine for a home connection's upload only barely, easy for a hosted server. Things that help, in order of impact:

1. Send less often (20–30 Hz instead of 60) and interpolate.
2. Send only what changed (`REPLICATION_MODE_ON_CHANGE`), and only to who can see it (visibility, [section 19](#19-multiplayersynchronizer)).
3. Quantize: positions as 16-bit integers in centimeters, angles as bytes (`StreamPeerBuffer`, `send_bytes()`).
4. Compress the transport: `ENetMultiplayerPeer.host.compress(ENetConnection.COMPRESS_RANGE_CODER)` (set the same on both sides).

Measure: `ENetConnection.pop_statistic(ENetConnection.HOST_TOTAL_SENT_DATA)` on the host, the debugger's **Network Profiler** (Debugger bottom panel > **Network Profiler** tab, showing RPC counts and synchronizer bandwidth per node), and per-peer `ENetPacketPeer.get_statistic(PEER_ROUND_TRIP_TIME)` and `PEER_PACKET_LOSS`.

### NAT, port forwarding and relays

Most players sit behind a **NAT** router: their computer has a private address (192.168.x.y), and the router shares one public address among all devices. Outgoing connections work; **incoming** ones do not, unless the router is told where to send them. Consequences and solutions:

| Situation | Solution |
|---|---|
| Your server is in a data center | Nothing to do: it has a public address. The usual choice for anything competitive |
| A player hosts (listen server) | **Port forwarding** on the host's router (manual), or **UPnP**: Godot's `UPNP` class can ask the router to open a port (`discover()`, `add_port_mapping(port, 0, "My game", "UDP")`, `delete_port_mapping()` when done). Many routers disable UPnP, and it never works behind carrier-grade NAT (common on mobile networks) |
| Two players both behind NAT | **NAT punch-through**: both contact a public rendezvous server, which tells each the other's public address; both send packets to each other at the same time, which opens the mappings. Works for many, not all, NAT types. `ENetConnection.socket_send()` and `ENetMultiplayerPeer.create_mesh()` with `add_mesh_peer()` are the building blocks; WebRTC does all of this for you with ICE/STUN |
| Punch-through fails | A **relay** (TURN server, or a platform relay such as Steam's networking or Epic Online Services, available through community GDExtensions) forwards the traffic. Costs bandwidth on the relay, always works |

UPnP in practice (not run here: it needs a real router):

```gdscript
func open_port_with_upnp(port: int) -> void:
	var upnp := UPNP.new()
	var err := upnp.discover()          # blocks for up to 2 s: do it in a thread or at startup
	if err != UPNP.UPNP_RESULT_SUCCESS or not upnp.get_gateway() or not upnp.get_gateway().is_valid_gateway():
		print("UPnP not available; ask the host to forward UDP port %d" % port)
		return
	upnp.add_port_mapping(port, port, "G12 game", "UDP")
	print("public address: ", upnp.query_external_address())
```

## 25. Threads

Everything so far ran on the **main thread**. A frame at 60 FPS lasts 16.7 ms; anything that takes longer (generating a big level, pathfinding over a huge grid, compressing a save, a blocking call such as `UPNP.discover()`) causes a visible hitch. **Threads** run code in parallel on other CPU cores. GDScript runs truly in parallel (there is no global interpreter lock), which makes threads useful for real speedups, and also means that all the classic threading bugs are possible.

When *not* to use threads: networking (polling is enough, sections 3–21), waiting for time (use timers and `await`), and anything that touches the scene tree a lot. Threads pay off for self-contained CPU work on data you can hand over and get back.

The threading examples use their own small project:

```ini
; file: threads/project.godot
config_version=5

[application]
config/name="G12 Threads"
run/max_fps=60
```

### `Thread`

A `Thread` object runs one `Callable`. `start(callable, priority)` starts it (`Thread.PRIORITY_LOW`, `PRIORITY_NORMAL`, `PRIORITY_HIGH`) and returns an error code; `wait_to_finish()` waits for it to end and **returns the callable's return value**. Every started thread must be waited for, exactly once, even if it has already finished: that is how its resources are released. Arguments are passed with `bind()`.

```gdscript
# file: threads/thread_basics.gd
extends SceneTree


## Runs on the worker thread. Returns [sum, "was this the main thread?"].
func sum_of_squares(from: int, to: int) -> Array:
	var total := 0
	for i in range(from, to):
		total += i * i
	return [total, Thread.is_main_thread()]


func _initialize() -> void:
	print("processor count (logical cores): ", OS.get_processor_count())   # 12 here
	print("main thread? ", Thread.is_main_thread(), ", id matches OS.get_main_thread_id(): ",
			OS.get_thread_caller_id() == OS.get_main_thread_id())

	var thread := Thread.new()
	var err := thread.start(sum_of_squares.bind(0, 1_000_000), Thread.PRIORITY_NORMAL)
	print("start(): ", error_string(err), ", started: ", thread.is_started())
	print("start() again while running: ", error_string(thread.start(sum_of_squares.bind(0, 10))))
	# ... the main thread is free to do other work here ...
	var result: Array = thread.wait_to_finish()  # blocks until done, returns the value
	print("result: %d, computed on the main thread: %s" % result)
	print("alive after wait: ", thread.is_alive(), ", started after wait: ", thread.is_started())

	# A Thread object can be reused once it was waited for.
	thread.start(func() -> String: return "second job")
	print("reused: ", thread.wait_to_finish())

	# Forgetting wait_to_finish(): Godot complains when the Thread object is freed.
	var forgotten := Thread.new()
	forgotten.start(func() -> void: pass)
	OS.delay_msec(50)
	forgotten = null
	quit()
```

```console
$ godot --headless --no-header --path threads --script res://thread_basics.gd
processor count (logical cores): <any>
main thread? true, id matches OS.get_main_thread_id(): true
start(): OK, started: true
ERROR: Thread already started.
   at: start (core/core_bind.cpp:1511)
   GDScript backtrace (most recent call first):
       [0] _initialize (res://thread_basics.gd:21)
start() again while running: Already in use
result: 333332833333500000, computed on the main thread: false
alive after wait: false, started after wait: false
reused: second job
WARNING: A Thread object is being destroyed without its completion having been realized.
Please call wait_to_finish() on it to ensure correct cleanup.
     at: ~Thread (core/os/thread.cpp:116)
     GDScript backtrace (most recent call first):
         [0] _initialize (res://thread_basics.gd:35)
```

The second `start()` failed with `ERR_ALREADY_IN_USE` (printed as `Already in use`) plus an engine error, because one `Thread` object runs one thing at a time. The warning at the end is what a forgotten `wait_to_finish()` looks like; in a node, call `wait_to_finish()` in `_exit_tree()` so a thread never outlives its owner.

Long-running threads (a background worker that lives as long as the game) need a way to **stop**: a flag that the thread checks regularly, protected by a mutex or set before posting a semaphore, as the next section shows. There is no way to kill a thread from outside.

## 26. Mutex, Semaphore and producer/consumer

### Race conditions and `Mutex`

When two threads read and write the same data, the result depends on timing. `counter += 1` is three steps (read, add, write); if two threads interleave them, one increment is lost. A `Mutex` (mutual exclusion lock) lets only one thread at a time run the code between `lock()` and `unlock()`, the *critical section*.

```gdscript
# file: threads/race.gd
extends SceneTree

const THREADS := 4
const INCREMENTS := 200_000

var counter := 0
var mutex := Mutex.new()


func add_unsafely() -> void:
	for i in INCREMENTS:
		counter += 1


func add_safely() -> void:
	for i in INCREMENTS:
		mutex.lock()
		counter += 1
		mutex.unlock()


func run(job: Callable) -> int:
	counter = 0
	var threads: Array[Thread] = []
	for i in THREADS:
		var t := Thread.new()
		t.start(job)
		threads.append(t)
	for t in threads:
		t.wait_to_finish()
	return counter


func _initialize() -> void:
	var expected := THREADS * INCREMENTS
	var unsafe := run(add_unsafely)
	print("without a mutex: %s" % ("correct" if unsafe == expected else "WRONG, increments were lost"))
	print("with a mutex:    %s (%d)" % ["correct" if run(add_safely) == expected else "WRONG", expected])

	# Godot's Mutex is recursive: the same thread may lock it again (and must unlock as often).
	mutex.lock()
	mutex.lock()
	print("locked twice by the same thread; try_lock from here: ", mutex.try_lock())
	mutex.unlock()
	mutex.unlock()
	mutex.unlock()
	quit()
```

```console
$ godot --headless --no-header --path threads --script res://race.gd
without a mutex: <any>
with a mutex:    correct (800000)
locked twice by the same thread; try_lock from here: true
```

The unsafe result is not guaranteed (that is the point of a race): on this machine, with 4 threads and 200 000 increments each, it was wrong in every one of a dozen runs, which is why the output above shows `<any>` for that line. Never "fix" a race by making it rare.

Mutex rules of thumb: hold a lock for as short a time as possible (copy the data you need, unlock, then work on the copy); never call something that may wait for another thread while you hold a lock (that is how *deadlocks* happen: thread A holds lock 1 and waits for lock 2, thread B holds lock 2 and waits for lock 1); and if you lock several mutexes, always lock them in the same order. `try_lock()` returns `false` instead of waiting, which is useful on the main thread when you would rather skip a frame than stall.

### `Semaphore` and a producer/consumer queue

A `Semaphore` is a counter: `post()` increments it, `wait()` decrements it, waiting (without using CPU) while it is zero. It is how a worker thread sleeps until there is work. The classic pattern is a job queue: the main thread (*producer*) appends jobs and posts once per job; workers (*consumers*) wait, take a job under the mutex, work without the lock, and store the result under the lock:

```gdscript
# file: threads/job_queue.gd
extends SceneTree
## Three worker threads compute "chunks" of a world; the main thread hands out jobs.

const WORKERS := 3

var mutex := Mutex.new()
var semaphore := Semaphore.new()
var jobs: Array[Vector2i] = []          # chunk coordinates to generate
var results: Dictionary[Vector2i, int] = {}
var quitting := false
var workers: Array[Thread] = []


func worker_loop() -> void:
	while true:
		semaphore.wait()                 # sleep until a job (or the quit signal) is posted
		mutex.lock()
		var stop := quitting and jobs.is_empty()
		var job := Vector2i.ZERO
		if not stop:
			job = jobs.pop_front()
		mutex.unlock()
		if stop:
			break
		var value := generate_chunk(job)     # the slow part runs without the lock
		mutex.lock()
		results[job] = value
		mutex.unlock()


## A stand-in for real work: a deterministic "height" for each chunk.
func generate_chunk(chunk: Vector2i) -> int:
	var rng := RandomNumberGenerator.new()
	rng.seed = hash(chunk)
	var height := 0
	for i in 20_000:
		height += rng.randi_range(0, 9)
	return height


func _initialize() -> void:
	for i in WORKERS:
		var t := Thread.new()
		t.start(worker_loop)
		workers.append(t)

	# Produce 12 jobs.
	for y in 3:
		for x in 4:
			mutex.lock()
			jobs.append(Vector2i(x, y))
			mutex.unlock()
			semaphore.post()

	# Shut down: set the flag, then wake every worker once so it can see it.
	mutex.lock()
	quitting = true
	mutex.unlock()
	semaphore.post(WORKERS)
	for t in workers:
		t.wait_to_finish()
	print("all %d workers stopped" % WORKERS)

	var keys := results.keys()
	keys.sort()
	print("chunks generated: ", keys.size())
	for chunk: Vector2i in keys.slice(0, 4):
		print("  chunk %s -> height %d" % [chunk, results[chunk]])
	quit()
```

```console
$ godot --headless --no-header --path threads --script res://job_queue.gd
all 3 workers stopped
chunks generated: 12
  chunk (0, 0) -> height 89042
  chunk (0, 1) -> height 90107
  chunk (0, 2) -> height 90347
  chunk (1, 0) -> height 88836
```

Which worker did which job changes from run to run, which is why nothing is printed from the workers and the results are sorted before printing. The results themselves are deterministic because each chunk's work depends only on its coordinates (the random generator is seeded from them). Notice the shutdown sequence: the quit flag is set under the mutex, then `post(WORKERS)` wakes every worker; each one finishes the remaining jobs first (`quitting and jobs.is_empty()`), then returns from its function, and `wait_to_finish()` collects it.

## 27. WorkerThreadPool

Creating a thread costs time and memory, and a game rarely needs its own long-lived threads. `WorkerThreadPool` is a singleton that owns one worker thread per logical core (setting `threading/worker_pool/max_threads`, `-1` = automatic) and runs **tasks** on them. The engine uses the same pool internally (resource loading, physics, navigation, rendering preparation), which is another reason to use it instead of extra threads: it avoids oversubscribing the CPU.

| Method | Meaning |
|---|---|
| `add_task(callable, high_priority = false, description = "")` | Run one callable; returns a task ID |
| `wait_for_task_completion(task_id)` | Wait for it; **required**, once per task, like `wait_to_finish()` |
| `is_task_completed(task_id)` | Poll without waiting (check it each frame, then call the wait, which returns at once) |
| `add_group_task(callable, elements, tasks_needed = -1, high_priority = false, description = "")` | Call `callable(index)` for every index in `0 .. elements - 1`, spread over the workers ("parallel for") |
| `wait_for_group_task_completion(group_id)`, `is_group_task_completed(group_id)`, `get_group_processed_element_count(group_id)` | Wait, poll, progress |

High-priority tasks go to the high-priority workers first; low-priority ones are limited to a share of the workers (`threading/worker_pool/low_priority_thread_ratio`, 0.3), so long background jobs cannot starve urgent ones. Tasks do not return values: write results into shared data structures (safely), or into an object the callable captured.

```gdscript
# file: threads/pool.gd
extends SceneTree

const N := 1000


func _initialize() -> void:
	# 1. One task.
	var answer := [0]                                   # an Array: shared by reference
	var task := WorkerThreadPool.add_task(func() -> void: answer[0] = 6 * 7, false, "the answer")
	WorkerThreadPool.wait_for_task_completion(task)
	print("task result: ", answer[0])

	# 2. A group task: a "parallel for" over N indices, results written into a pre-sized Array.
	var squares := []
	squares.resize(N)                                   # never resize while workers write
	var group := WorkerThreadPool.add_group_task(func(i: int) -> void: squares[i] = i * i, N)
	WorkerThreadPool.wait_for_group_task_completion(group)
	print("group task: %d elements, last = %d, all set: %s" % [squares.size(), squares[N - 1], not squares.has(null)])

	# 3. A packed array captured by a lambda is shared too (tested with 4.8)...
	var packed := PackedInt64Array()
	packed.resize(N)
	group = WorkerThreadPool.add_group_task(func(i: int) -> void: packed[i] = i * i, N)
	WorkerThreadPool.wait_for_group_task_completion(group)
	print("packed array after group task: last = %d" % packed[N - 1])

	# ...but an int (float, bool, String, Vector2...) is captured BY VALUE: the writes are lost.
	var total := 0
	group = WorkerThreadPool.add_group_task(func(i: int) -> void: total += i, N)
	WorkerThreadPool.wait_for_group_task_completion(group)
	print("int captured by the lambda, after group task: total = %d" % total)

	# 4. Polling instead of blocking: the main thread keeps running frames meanwhile.
	var slow := WorkerThreadPool.add_group_task(func(_i: int) -> void: OS.delay_msec(20), 24, 4)
	var frames := 0
	while not WorkerThreadPool.is_group_task_completed(slow):
		frames += 1
		await process_frame
	var processed := WorkerThreadPool.get_group_processed_element_count(slow)  # before the wait!
	WorkerThreadPool.wait_for_group_task_completion(slow)   # still required; frees the group ID
	print("polled group task finished after %s frames; processed %d of 24" % [
			"a few" if frames > 0 else "zero", processed])
	quit()
```

```console
$ godot --headless --no-header --path threads --script res://pool.gd
task result: 42
group task: 1000 elements, last = 998001, all set: true
packed array after group task: last = 998001
int captured by the lambda, after group task: total = 0
polled group task finished after a few frames; processed 24 of 24
```

Point 3 deserves attention because it fails silently. GDScript lambdas capture local variables when the lambda is created. Containers (`Array`, `Dictionary`), objects and, as the run shows, packed arrays end up shared between the lambda and the function, so writes are visible outside. Plain values (`int`, `float`, `bool`, `String`, vectors, `Color`…) are copied into the lambda: `total += i` changed the lambda's own copy (from several threads at once, racing), and the function's `total` stayed 0. The same rule made a frame counter stay at 0 in a first version of the `use_threads` example in [section 5](#5-downloads-timeouts-redirects-and-threads). Write results into a container or into member variables (`self.total`), and protect shared accumulators with a `Mutex` (or give each task its own slot and add them up afterwards, as in [section 29](#29-a-parallel-computation-measured-honestly)).

Point 4 shows two more rules: you may poll with `is_group_task_completed()` while frames keep running, but you must still call the wait function afterwards; and the wait **releases the group ID**, so ask for `get_group_processed_element_count()` before it (asking afterwards prints `ERROR: Invalid Group ID`).

Writing to *different indices* of a pre-sized `Array` from several threads, as in point 2, is safe. Appending, erasing or resizing while other threads use the same container is not: protect those with a `Mutex`.

## 28. Thread safety and the scene tree

What you may touch from a thread other than the main thread, in Godot 4.8:

| Thing | From other threads |
|---|---|
| Your own data (variables, arrays, dictionaries, `RefCounted` objects) | Yes, with the usual rules: concurrent reads are fine; writes need a `Mutex`, except writes to *different* elements of a container that nobody resizes |
| `print()`, `push_error()`, `OS`, `Time`, `Engine`, math, `RandomNumberGenerator` (one per thread), `FileAccess` on different files, `JSON`, `Crypto`, `HTTPClient`, sockets | Yes. Global singletons are thread-safe by default |
| `ResourceLoader.load()` and `load_threaded_request()` | Yes: loading in threads is supported (and is what `load_threaded_request` does for you) |
| Modifying the **same** `Resource` from several threads | No, unless you add a lock |
| Nodes **outside** the scene tree (created with `new()` or `instantiate()`, not yet added) | Yes: build whole branches in a thread, then add them on the main thread |
| Nodes **inside** the scene tree | **No.** The scene tree is not thread-safe. Use `call_deferred()`, `set_deferred()`, `call_thread_safe()`, or thread groups (below) |
| `RenderingServer`, `PhysicsServer2D/3D`, `NavigationServer` | Their calls are queued safely when the server runs on its own thread (`rendering/driver/threads/thread_model`, `physics/2d/run_on_separate_thread`…), but keep heavy use on the main thread unless you know the server's threading mode |

Godot 4 checks the scene-tree rule at runtime: touching a node that is inside the tree from a thread prints an error and the call does nothing. The tools to cross from a thread to the main thread:

- `node.call_deferred("method", args...)` or `node.method.call_deferred(args...)`: queue the call; it runs on the main thread at the end of the current frame (in the *idle* phase).
- `node.set_deferred("property", value)`: the same for a property.
- `node.call_thread_safe("method", args...)` / `set_thread_safe()`: call directly when already on the right thread, deferred otherwise. Handy in code that may run on either.
- Emitting a signal from a thread runs the connected methods **on that thread**; connect with `CONNECT_DEFERRED` to have them run on the main thread instead.

```gdscript
# file: threads/tree_safety.gd
extends SceneTree

var thread := Thread.new()
var label := Node.new()


func _initialize() -> void:
	await process_frame
	label.name = "Status"
	root.add_child(label)
	thread.start(work)
	while thread.is_alive():
		await process_frame
	thread.wait_to_finish()
	await process_frame                      # deferred calls run at the end of a frame
	print("main: children of root: ", root.get_children().map(func(n: Node) -> String: return n.name))
	print("main: status = ", label.get_meta("status", "?"))
	quit()


func work() -> void:
	# Wrong: this node is inside the tree. Godot refuses and prints an error.
	var orphan := Node.new()
	label.add_child(orphan)
	orphan.free()                            # it was not added, so free it ourselves
	# Right: build a whole branch outside the tree (allowed in any thread)...
	var level := Node.new()
	level.name = "GeneratedLevel"
	for i in 3:
		var room := Node.new()
		room.name = "Room%d" % i
		level.add_child(room)
	# ...and hand it to the main thread.
	root.add_child.call_deferred(level)
	label.set_meta.call_deferred("status", "level ready")
	print("thread: done, level has %d rooms" % level.get_child_count())
```

```console
$ godot --headless --no-header --path threads --script res://tree_safety.gd
ERROR: Adding children to a node inside the SceneTree is only allowed from the main thread. Use call_deferred("add_child",node).
   at: add_child (scene/main/node.cpp:1712)
   GDScript backtrace (most recent call first):
       [0] work (res://tree_safety.gd:25)
thread: done, level has 3 rooms
main: children of root: ["Status", "GeneratedLevel"]
main: status = level ready
```

### Thread groups: processing nodes in parallel

Since Godot 4.1, nodes can opt into **multi-threaded processing**. `Node.process_thread_group` (in the inspector under **Process > Thread Group**) is `PROCESS_THREAD_GROUP_INHERIT` (the default: same as the parent), `PROCESS_THREAD_GROUP_MAIN_THREAD`, or `PROCESS_THREAD_GROUP_SUB_THREAD`. A node set to *sub-thread* starts a **thread group**: it and its descendants (that inherit) run their `_process`/`_physics_process` on a worker thread, in parallel with other sub-thread groups. The main-thread nodes still run on the main thread, and the frame waits for all groups. `process_thread_group_order` orders groups, and `process_thread_messages` lets a group receive deferred messages during processing (`FLAG_PROCESS_THREAD_MESSAGES`, `..._PHYSICS`, `..._ALL`).

Inside a sub-thread group, a node may freely access the nodes **of its own group**. To affect anything else, use `call_deferred_thread_group()` / `set_deferred_thread_group()` (runs on the target's group) or `call_deferred()` (main thread). It fits workloads of many independent entities (crowds, boids, simulation cells) whose `_process` is expensive.

```gdscript
# file: threads/crowd_member.gd
extends Node
## Each crowd member is its own sub-thread group: their _process calls run in parallel.

var steps := 0
var checksum := 0
var stats: Node          # set by whoever creates us, before we enter the tree


func _process(_delta: float) -> void:
	# Some per-entity work.
	for i in 20_000:
		checksum = (checksum * 31 + i + steps) % 1_000_003
	steps += 1
	# stats is not in our thread group: never call it directly from here, defer instead.
	stats.call_deferred("report", name, Thread.is_main_thread())
```

```gdscript
# file: threads/stats.gd
extends Node
## Lives on the main thread; crowd members report to it with call_deferred().

var reports := 0
var from_main_thread := 0
var from_workers := 0


func report(_who: String, was_main_thread: bool) -> void:
	reports += 1
	if was_main_thread:
		from_main_thread += 1
	else:
		from_workers += 1
```

```gdscript
# file: threads/thread_groups.gd
extends SceneTree


func _initialize() -> void:
	await process_frame
	var stats := Node.new()
	stats.name = "Stats"
	stats.set_script(load("res://stats.gd"))
	root.add_child(stats)
	for i in 8:
		var member := Node.new()
		member.name = "Member%d" % i
		member.set_script(load("res://crowd_member.gd"))
		member.process_thread_group = Node.PROCESS_THREAD_GROUP_SUB_THREAD
		member.stats = stats
		root.add_child(member)
	for i in 10:
		await process_frame
	print("reports received: ", stats.reports >= 8 * 9)
	print("_process calls on the main thread: ", stats.from_main_thread)
	print("_process calls on worker threads: ", "many" if stats.from_workers >= 8 * 9 else stats.from_workers)
	var sums := root.get_children().filter(func(n: Node) -> bool: return n.name.begins_with("Member")).map(
			func(n: Node) -> int: return n.steps)
	print("every member processed the same number of frames: ", sums.all(func(s: int) -> bool: return s == sums[0]))
	quit()
```

```console
$ godot --headless --no-header --path threads --script res://thread_groups.gd
reports received: true
_process calls on the main thread: 0
_process calls on worker threads: many
every member processed the same number of frames: true
```

No `_process` call ran on the main thread: all eight members ran on worker threads, in parallel. The first version of `crowd_member.gd` looked up the stats node with `get_parent().get_node("Stats")` inside `_process`, and Godot refused, once per member and frame: ``ERROR: /root: The caller thread can't call the function `get_node_or_null()` on this node. Use `call_deferred()` or `call_deferred_thread_group()` instead.`` Even *reading* the tree outside your group is off limits; pass references in before the node enters the tree, as the final version does.

Thread groups help only when per-node work is heavy enough to outweigh the scheduling cost; for a few cheap nodes they are slower. Measure with the profiler ([guide 14](14-export-debugging-performance-and-testing.md)).

### Loading resources in the background

The most common use of threads in games is loading the next level without freezing the screen, and Godot does that for you: `ResourceLoader.load_threaded_request(path)` starts loading on worker threads, `load_threaded_get_status(path, progress)` reports `THREAD_LOAD_IN_PROGRESS`, `THREAD_LOAD_LOADED`, `THREAD_LOAD_FAILED` or `THREAD_LOAD_INVALID_RESOURCE` (and fills `progress[0]` with 0.0–1.0), and `load_threaded_get(path)` returns the resource. A loading screen polls the status every frame and updates a progress bar. [Guide 04](04-resources-data-and-saving.md) covers it in depth (sub-threads, cache modes, errors); here is the minimal shape:

```gdscript
# file: threads/background_load.gd
extends SceneTree


func _initialize() -> void:
	# Make something worth loading: a scene with 2000 nodes.
	var big := Node.new()
	big.name = "Big"
	for i in 2000:
		var child := Node2D.new()
		child.name = "N%d" % i
		big.add_child(child)
		child.owner = big
	var packed := PackedScene.new()
	packed.pack(big)
	ResourceSaver.save(packed, "user://big.tscn")
	big.free()

	ResourceLoader.load_threaded_request("user://big.tscn")
	var progress := []
	var frames := 0
	while ResourceLoader.load_threaded_get_status("user://big.tscn", progress) == ResourceLoader.THREAD_LOAD_IN_PROGRESS:
		frames += 1                       # a loading screen would draw progress[0] here
		await process_frame
	var scene: PackedScene = ResourceLoader.load_threaded_get("user://big.tscn")
	var instance := scene.instantiate()
	print("loaded while the main loop kept running; final progress %.1f; nodes: %d" % [progress[0], instance.get_child_count()])
	instance.free()
	quit()
```

```console
$ godot --headless --no-header --path threads --script res://background_load.gd
loaded while the main loop kept running; final progress 1.0; nodes: 2000
```

## 29. A parallel computation, measured honestly

How much faster do threads make real work? This benchmark counts the prime numbers below 400 000 by trial division (deliberately naive, so there is enough work), first on one thread, then twice with `WorkerThreadPool.add_group_task()` splitting the range into 64 chunks (once at the default low priority, once at high priority). Each chunk writes its count into its own slot of an `Array`, so no lock is needed; the main thread adds the slots up at the end. The run prints the counts (they must be equal, and equal to the known value 33 860), and the timings.

```gdscript
# file: threads/primes_bench.gd
extends SceneTree

const LIMIT := 400_000
const CHUNKS := 64


func is_prime(n: int) -> bool:
	if n < 2:
		return false
	if n % 2 == 0:
		return n == 2
	var d := 3
	while d * d <= n:
		if n % d == 0:
			return false
		d += 2
	return true


func count_range(from: int, to: int) -> int:
	var count := 0
	for n in range(from, to):
		if is_prime(n):
			count += 1
	return count


## Splits the range into CHUNKS tasks; each writes its count into its own slot.
func count_with_pool(high_priority: bool) -> int:
	var slots := []
	slots.resize(CHUNKS)
	var chunk_size := ceili(float(LIMIT) / CHUNKS)
	var group := WorkerThreadPool.add_group_task(func(i: int) -> void:
		slots[i] = count_range(i * chunk_size, mini((i + 1) * chunk_size, LIMIT)),
		CHUNKS, -1, high_priority, "count primes")
	WorkerThreadPool.wait_for_group_task_completion(group)
	return slots.reduce(func(a: int, b: int) -> int: return a + b, 0)


func timed(job: Callable) -> Array:
	var t0 := Time.get_ticks_usec()
	var result: int = job.call()
	return [result, (Time.get_ticks_usec() - t0) / 1e6]


func _initialize() -> void:
	var single := timed(count_range.bind(0, LIMIT))
	var low := timed(count_with_pool.bind(false))
	var high := timed(count_with_pool.bind(true))
	print("primes below %d: one thread %d, pool (low priority) %d, pool (high priority) %d" % [LIMIT, single[0], low[0], high[0]])
	print("all equal: ", single[0] == low[0] and low[0] == high[0])
	print("cores: %d" % OS.get_processor_count())
	print("one thread %.2f s | pool, low priority %.2f s (%.1fx) | pool, high priority %.2f s (%.1fx)" % [
			single[1], low[1], single[1] / low[1], high[1], single[1] / high[1]])
	quit()
```

```console
$ godot --headless --no-header --path threads --script res://primes_bench.gd
primes below 400000: one thread 33860, pool (low priority) 33860, pool (high priority) 33860
all equal: true
cores: <any>
one thread <any>
```

The timings depend on the machine and on what else it is doing, so the output above matches them with `<any>`. Honest numbers from the machine used for this guide: 12 logical cores, but busy with other jobs at the time (load average about 8). One thread took 1.0–1.4 s; the default **low-priority** group task gave a speedup of only 1.3–1.8x, the **high-priority** one 1.9–2.6x. Two lessons:

- `add_group_task()` and `add_task()` are **low priority by default**, and low-priority tasks may occupy only a fraction of the pool (`threading/worker_pool/low_priority_thread_ratio`, 0.3), so that background work never starves urgent work. For a computation the player is waiting for, pass `high_priority = true`.
- The speedup is always lower than the number of cores. Other processes compete for the CPU; logical cores from hyper-threading share execution units; chunks have unequal work (big numbers cost more to test, which is why the range is split into many more chunks than there are cores, so the pool can balance); and the serial part (starting tasks, adding up) does not shrink. On an idle machine expect much more than on this busy one, but measure your own workload before deciding that threads are worth their complexity.

## 30. await is not threading

`await` pauses a function until a signal is emitted, and the rest of the game keeps running meanwhile. That makes it look like parallelism, but it is not: an awaited function is a *coroutine* that runs on the main thread, and between two `await`s it runs without interruption. A function full of computation and no `await` blocks the frame exactly as if `await` did not exist.

```gdscript
# file: threads/await_vs_thread.gd
extends SceneTree

var frames := 0


func _process(_delta: float) -> bool:
	frames += 1                         # counts frames the main loop really ran
	return false


func busy_work() -> int:
	var x := 0
	var until := Time.get_ticks_msec() + 300
	while Time.get_ticks_msec() < until:    # 0.3 s of pure computation
		x += 1
	return x


## "Async" because it awaits... but the 0.3 s of work in between still blocks the frame.
func pretend_async() -> void:
	await process_frame
	busy_work()
	await process_frame


func _initialize() -> void:
	await process_frame
	var start := frames
	await pretend_async()
	print("frames while the coroutine computed for 0.3 s: %d (only its own two awaits)" % (frames - start))

	start = frames
	var task := WorkerThreadPool.add_task(busy_work)
	while not WorkerThreadPool.is_task_completed(task):
		await process_frame
	WorkerThreadPool.wait_for_task_completion(task)
	var ran := frames - start
	print("frames while a worker computed for 0.3 s: %s" % ("more than 10" if ran > 10 else str(ran)))
	quit()
```

```console
$ godot --headless --no-header --path threads --script res://await_vs_thread.gd
frames while the coroutine computed for 0.3 s: 2 (only its own two awaits)
frames while a worker computed for 0.3 s: more than 10
```

With the coroutine, the main loop ran only the frames that the two `await process_frame` lines waited for; during the 0.3 s of computation no frame ran at all (a player would see a freeze). With the worker task, the main loop kept running at 60 FPS (about 18 frames in 0.3 s). Coroutines are for *waiting* (for a timer, an animation, a network reply, a player's choice); threads are for *computing*. You can of course combine them, as here: start the work on a thread, then `await` frames (or a signal emitted with `call_deferred`) until it is done.

## 31. Legacy you will still see

Tutorials, answers and projects from Godot 3.x use names and syntax that no longer exist in 4.x. If you port such code, translate as follows.

| Godot 3.x | Godot 4.x |
|---|---|
| `NetworkedMultiplayerENet` | `ENetMultiplayerPeer` |
| `get_tree().network_peer = peer` | `multiplayer.multiplayer_peer = peer` |
| `get_tree().is_network_server()`, `get_network_unique_id()`, `get_rpc_sender_id()` | `multiplayer.is_server()`, `multiplayer.get_unique_id()`, `multiplayer.get_remote_sender_id()` |
| `get_tree().connect("network_peer_connected", ...)` | `multiplayer.peer_connected.connect(...)` (and `connected_to_server`, `connection_failed`, `server_disconnected`) |
| `remote func f()`, `master func`, `puppet func`, `remotesync func` | `@rpc("any_peer") func f()`, `@rpc("authority") func`, (no "puppet" mode: check `is_multiplayer_authority()` yourself), `@rpc("any_peer", "call_local")` |
| `rpc_unreliable("f")`, `rpc_unreliable_id(id, "f")` | `@rpc(..., "unreliable")` on the method, then `f.rpc()` / `f.rpc_id(id)` |
| `rset("prop", value)`, `remote var`, `puppet var` | Removed; use `MultiplayerSynchronizer`, or an RPC that sets the property |
| `set_network_master(id)`, `is_network_master()` | `set_multiplayer_authority(id)`, `is_multiplayer_authority()` |
| `WebSocketClient`, `WebSocketServer` | `WebSocketPeer` (client, and server with `TCPServer` + `accept_stream()`), `WebSocketMultiplayerPeer` |
| `StreamPeerSSL`, `SSL` names, `verify_ssl` arguments | `StreamPeerTLS`, `TLSOptions` |
| `HTTPRequest.request(url, headers, ssl_validate_domain, method, data)` | `request(url, headers, method, data)`; TLS settings through `set_tls_options()` |
| `Thread.start(self, "method", userdata, priority)` | `thread.start(method.bind(userdata), priority)` |
| `yield(obj, "signal")` | `await obj.signal` |
| `Semaphore.post()` and `wait()` returning `Error` | Both return nothing; `post(count)` can post several at once |
| `ResourceInteractiveLoader` | `ResourceLoader.load_threaded_request()` |

Within 4.x, early multiplayer code (from 4.0) configured synchronizer properties with two booleans, *sync* and *watch*; the `replication_mode` enum (always / on change / never) expresses the same choices, and the old `property_set_sync()`/`property_set_watch()` methods still exist. In 4.8, `HTTPRequest` gained `append_to_download_file` and `keep_partial_download` ([section 5](#5-downloads-timeouts-redirects-and-threads)).

## 32. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Using `HTTPRequest` before it is in the tree | `request()` returns `ERR_UNCONFIGURED`; "Condition "!is_inside_tree()" is true" | Add it to the tree first; in a `SceneTree` script, `await process_frame` before |
| Treating `response_code` as the error | 404/500 treated as success, or transport errors with code 0 ignored | Check `result == RESULT_SUCCESS` first, then the status code |
| A second `request()` on a busy `HTTPRequest` | `ERR_BUSY` | One node per concurrent request, or queue them |
| Expecting `append_to_download_file` to resume by itself | The file is overwritten, or the property was reset by `cancel_request()` | Send `Range: bytes=<size>-` yourself; set the property again before each request |
| JSON numbers used as `int` | `1.0` printed, type errors in typed code | `int(value)` after `JSON.parse_string()` |
| Android build cannot connect | Works in the editor, fails on the phone | Enable `permissions/internet` in the export preset |
| Self-signed certificate with default `TLSOptions` | `TLS handshake error: -9984` (`-0x2700`) | Pin it with `TLSOptions.client(cert)` or use a CA-signed certificate; never ship `client_unsafe()` |
| Reading a TCP stream with `get_u32()`, `get_utf8_string()` | Main thread freezes until data arrives | Check `get_available_bytes()` first, or use `PacketPeerStream` |
| Assuming TCP preserves message boundaries | Messages glued together or split | Frame messages (length prefix, delimiter, `PacketPeerStream`) |
| Testing UDP only on localhost | Works in tests, breaks on Wi-Fi | Simulate loss and delay (`tc netem`, clumsy) |
| Closing a WebSocket in the same frame as the last messages | The other side never gets them | Close after an acknowledgement or a frame later |
| `get_packet_flags()` after `get_packet()` | "Condition "packet_queue.is_empty()" is true" error | Read flags first; they describe the *next* packet |
| WebRTC on desktop without the extension | "No default WebRTC extension configured", yet `initialize()` returns `OK` | Install `webrtc-native`, or check for the warning |
| A bare `@rpc` for important messages | "Sometimes my RPC does nothing" | `@rpc` defaults to unreliable: add `"reliable"` |
| `@rpc("any_peer", "unreliable_ordered", 2)` | Parse error: argument 3 should be "String" | The channel must be the 4th argument |
| Client calls an `authority` RPC | `RPC '...' is not allowed on node ... Mode is "authority"` | Use `any_peer` and validate, or call it from the authority |
| Calling an RPC on a client the server does not know yet | Message silently missing | Wait for `peer_connected` on the sender's side |
| `rpc_config()` after the node already used RPCs, or on one peer only | Change ignored; calls refused | Configure before first use, on every peer |
| Trusting `any_peer` arguments | Cheating, crashes from bad data | Check `get_remote_sender_id()`, validate ranges, rate-limit |
| Different node names/paths on different peers | `Node not found` errors, RPCs lost | Deterministic names; spawn through `MultiplayerSpawner`; `add_child(node, true)` |
| Expecting the spawner to send properties | Clients see default values | `spawn_function` with data, or synchronizer *spawn* properties |
| Spawning on a client | Node exists only locally | Ask the server to spawn |
| Visibility filter with `public_visibility = true` returns `true` for peer 0 | Filter seems ignored | Return `false` for `0`, or use per-peer visibility |
| Storing a lambda that captures its own `MultiplayerAPI` | "ObjectDB instances were leaked at exit" | Look the API up inside the lambda instead of capturing it |
| `close()` then keeping the peer for a frame | "The multiplayer instance isn't currently active" errors | Assign `OfflineMultiplayerPeer.new()` right after `close()` |
| Headless server spinning at 100% CPU | One core fully used while idle | `application/run/max_fps` or `--max-fps` |
| Server logs appear late or only at exit | Empty log files while running | `application/run/flush_stdout_on_print=true` |
| Thread never waited | "A Thread object is being destroyed without its completion having been realized" | `wait_to_finish()` exactly once (in `_exit_tree()` for nodes) |
| Touching the scene tree from a thread | "...only allowed from the main thread", "The caller thread can't call the function..." | `call_deferred()`, `set_deferred()`, `call_thread_safe()`; build branches off-tree |
| Lambda writes an `int`/`Vector2`/`String` captured from the outer function | The outer variable never changes | Write into an `Array`, `Dictionary` or member variable |
| `get_group_processed_element_count()` after the wait | `Invalid Group ID` | Read it before `wait_for_group_task_completion()` |
| Not waiting for `WorkerThreadPool` tasks | Leaks, warnings at exit | Every task and group needs its wait call |
| Expecting low-priority group tasks to use all cores | Small speedup | `high_priority = true` for work the player waits for |
| Using `await` for heavy computation | Frame freezes despite "async" code | Move the work to a thread or the worker pool |

## 33. Cheat sheet

```gdscript
# --- HTTP ----------------------------------------------------------------------
var http := HTTPRequest.new()                 # must be in the tree: add_child(http)
http.timeout = 5.0                            # also: use_threads, download_file, body_size_limit
http.request(url, ["Content-Type: application/json", "Authorization: Bearer " + token],
		HTTPClient.METHOD_POST, JSON.stringify(data))
var r: Array = await http.request_completed   # [result, code, headers, body]
var ok: bool = r[0] == HTTPRequest.RESULT_SUCCESS and r[1] < 300
var parsed: Variant = JSON.parse_string((r[3] as PackedByteArray).get_string_from_utf8())
http.set_tls_options(TLSOptions.client(trusted_cert))   # pin a certificate
# Resume (4.8): keep_partial_download = true, append_to_download_file = true, "Range: bytes=N-"

# --- Sockets (poll every frame!) -------------------------------------------------
var server := TCPServer.new()                 # server.listen(port, "127.0.0.1")
var incoming := server.take_connection()      # when server.is_connection_available()
var tcp := StreamPeerTCP.new()                # tcp.connect_to_host(host, port); tcp.poll()
var framed := PacketPeerStream.new()          # framed.stream_peer = tcp; put_packet()/get_packet()
var udp := PacketPeerUDP.new()                # bind(port); set_dest_address(host, port); put_packet()
var ws := WebSocketPeer.new()                 # connect_to_url("wss://..."), or accept_stream(incoming)
var buf := StreamPeerBuffer.new()             # big_endian, put_u16(), get_u16(), data_array

# --- High-level multiplayer ------------------------------------------------------
var peer := ENetMultiplayerPeer.new()         # create_server(port, max) / create_client(ip, port)
multiplayer.multiplayer_peer = peer           # OfflineMultiplayerPeer.new() to go offline
multiplayer.peer_connected.connect(_on_peer)  # peer_disconnected, connected_to_server,
                                              # connection_failed, server_disconnected

@rpc("any_peer", "call_local", "reliable", 1) # who / run locally? / delivery / channel (4th!)
func f(x: int) -> void:
	var from := multiplayer.get_remote_sender_id()

# f.rpc(1)                      everyone (and me, because of call_local)
# f.rpc_id(1, 1)                only the server
# node.set_multiplayer_authority(peer_id)       on EVERY peer; is_multiplayer_authority()
# spawner.add_spawnable_scene("res://x.tscn"); spawner.spawn_function = make; spawner.spawn(data)
# parent.add_child(node, true)                  readable, replicable names
# config.property_set_replication_mode(^".:hp", SceneReplicationConfig.REPLICATION_MODE_ON_CHANGE)
# sync.public_visibility = false; sync.set_visibility_for(peer_id, true)
# scene_multiplayer.auth_callback = func(id: int, data: PackedByteArray) -> void: ...
#     send_auth(id, bytes), complete_auth(id) on both sides
# get_tree().set_multiplayer(SceneMultiplayer.new(), ^"/root/Branch")   several APIs, one process

# --- Dedicated server -------------------------------------------------------------
# DisplayServer.get_name() == "headless"; OS.has_feature("dedicated_server"); OS.get_cmdline_user_args()
# godot --headless --path game res://main.tscn -- --server
# godot --headless --path game --export-release "Linux Server" build/server.x86_64

# --- Threads ---------------------------------------------------------------------
# var t := Thread.new(); t.start(work.bind(arg)); var value: Variant = t.wait_to_finish()
# mutex.lock() ... mutex.unlock();  semaphore.post() / semaphore.wait()
# var id := WorkerThreadPool.add_task(work); WorkerThreadPool.wait_for_task_completion(id)
# var g := WorkerThreadPool.add_group_task(func(i: int) -> void: out[i] = f(i), n, -1, true)
# WorkerThreadPool.wait_for_group_task_completion(g)
# node.call_deferred("method", args); node.set_deferred("prop", v); node.call_thread_safe("method")
# node.process_thread_group = Node.PROCESS_THREAD_GROUP_SUB_THREAD
# ResourceLoader.load_threaded_request(path); ResourceLoader.load_threaded_get_status(path, progress)
```

## 34. Official references

- High-level multiplayer: https://docs.godotengine.org/en/stable/tutorials/networking/high_level_multiplayer.html
- Scene replication (spawners and synchronizers), blog post introducing them: https://godotengine.org/article/multiplayer-in-godot-4-0-scene-replication/
- Making HTTP requests: https://docs.godotengine.org/en/stable/tutorials/networking/http_request_class.html ; HTTP client class: https://docs.godotengine.org/en/stable/tutorials/networking/http_client_class.html
- TLS/SSL certificates: https://docs.godotengine.org/en/stable/tutorials/networking/ssl_certificates.html
- WebSocket: https://docs.godotengine.org/en/stable/tutorials/networking/websocket.html ; WebRTC: https://docs.godotengine.org/en/stable/tutorials/networking/webrtc.html ; webrtc-native: https://github.com/godotengine/webrtc-native
- Exporting for dedicated servers: https://docs.godotengine.org/en/stable/tutorials/export/exporting_for_dedicated_servers.html
- Using multiple threads: https://docs.godotengine.org/en/stable/tutorials/performance/using_multiple_threads.html ; thread-safe APIs: https://docs.godotengine.org/en/stable/tutorials/performance/thread_safe_apis.html
- Background loading: https://docs.godotengine.org/en/stable/tutorials/io/background_loading.html
- Class reference (4.8): `HTTPRequest`, `HTTPClient`, `TLSOptions`, `Crypto`, `StreamPeerTCP`, `TCPServer`, `PacketPeerUDP`, `UDPServer`, `WebSocketPeer`, `StreamPeerBuffer`, `ENetConnection`, `MultiplayerAPI`, `SceneMultiplayer`, `ENetMultiplayerPeer`, `MultiplayerSpawner`, `MultiplayerSynchronizer`, `SceneReplicationConfig`, `Thread`, `Mutex`, `Semaphore`, `WorkerThreadPool`: https://docs.godotengine.org/en/stable/classes/
- Godot demo projects (multiplayer bomber, WebSocket chat, WebRTC signaling): https://github.com/godotengine/godot-demo-projects/tree/master/networking
- Background reading on netcode: Gabriel Gambetta, "Fast-Paced Multiplayer": https://www.gabrielgambetta.com/client-server-game-architecture.html ; Glenn Fiedler, "Networking for Game Programmers": https://gafferongames.com/
