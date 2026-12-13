# Godot, explained through Burraco

A practical guide to Godot 4 (the project uses 4.7.2) built on the real code of
the Burraco client. Every concept points to where the project uses it, so you can
open the file and see it working. Paths are relative to the `GodotBurraco`
repository.

Burraco uses Godot in a slightly unusual way: almost the whole interface is
**built in code**, not in the editor's scene designer. That makes it a good
codebase for learning what the editor normally hides. The server is Node.js, so
Godot here is purely a client: screens, input, animation, sound, networking and
platform glue.

## Contents

1. The project and its files
2. Running and debugging
3. Scenes, nodes and the scene tree
4. GDScript as used here
5. Resources
6. Building interfaces with Control nodes
7. Custom drawing
8. Animation
9. Sound without audio files
10. Networking with WebSocketPeer
11. Saving small data: ConfigFile and FileAccess
12. Platforms and the outside world
13. Renderers and performance
14. Editor plugins and exports
15. Testing Godot code headless
16. Project choices: scenes, versions, upgrades
17. Pitfalls this project ran into
18. Glossary
19. Where to go from here

---

## 1. The project and its files

### `project.godot`

The project file is an INI-like text file the editor writes for you. The
settings that matter here:

```ini
[application]
config/name="Burraco"
run/main_scene="res://main.tscn"      ; what runs when the game starts
config/version="0.4.0"                 ; read at runtime, shown in the UI, sent in "hello"

[display]
window/stretch/mode="canvas_items"     ; scale the whole 2D UI with the window
window/stretch/aspect="expand"         ; keep the aspect, grow the visible area
window/handheld/orientation=6          ; "sensor": follow the phone's rotation

[editor_plugins]
enabled=PackedStringArray("res://addons/burraco_app_check/plugin.cfg")
```

Read any setting at runtime with `ProjectSettings.get_setting()`. For example,
`src/main.gd _hello()` sends `application/config/version` to the server.

### Paths: `res://` and `user://`

- `res://` is the project itself: scripts, images, `client.cfg`. It is
  **read-only** in exported games.
- `user://` is a per-app writable folder. On Linux it is
  `~/.local/share/godot/app_userdata/Burraco/`; on Android it is the app's private
  storage, so it disappears when the app is uninstalled. Burraco keeps profile
  tokens there (`main.gd _save_token()`) and the sound setting (`sound.gd`).

### Files Godot creates

| File | What it is | Commit it? |
| --- | --- | --- |
| `.godot/` | Import cache, editor state | No (git-ignored) |
| `*.import` | How an asset (image, sound) is imported | Yes |
| `*.uid` | A stable ID for a script or resource, so references survive renames | Yes |
| `.gdignore` | An empty file: "Godot, don't scan this folder" | Yes |

Burraco puts `.gdignore` in `server/`, `docs/`, `scripts/` and `android/build/`,
so Godot doesn't try to import thousands of unrelated files.

### What gets exported

`export_presets.cfg` lists the presets (Web, Windows, Android, Android Play, iOS,
macOS, Linux). Each preset's filters decide what goes into the game package:

```ini
export_filter="all_resources"
include_filter="client.cfg"          ; a raw file Godot wouldn't include by itself
exclude_filter="build/*,tests/*,server/*,…,android/*,web/*"
```

`client.cfg` isn't a Godot resource, so it must be included explicitly. Folders
with secrets or unrelated files (`android/`, `web/`) are excluded.

---

## 2. Running and debugging

### Running the project

- In the editor, **F5** runs the main scene, **F6** the scene being edited. From a
  terminal: `python3 scripts/godot.py run` (or `editor`), which uses the pinned
  Godot in `.tools/`.
- **Several windows at once** (handy for multiplayer): Debug → Customize Run
  Instances → Enable Multiple Instances, and set the count to 2 or 4. Each window
  is a separate client; give each a different local name in the lobby.
- **Arguments** go after `--` (`godot --path . -- --lobby`). In the editor, put
  them in Customize Run Instances.

### Seeing the scene tree of a running game

Because Burraco builds its nodes in code, the editor's **Scene** dock shows only
`main.tscn`'s single node. While the game runs, switch the Scene dock to
**Remote**: it shows the live tree (`Burraco`, `HomePage`, `TableView` and its
layers). Select a node to inspect and change its properties live in the
Inspector. This is the easiest way to understand a code-built UI.

### Printing and errors

| Call | Shows up as | Use for |
| --- | --- | --- |
| `print("text", value)` | Plain output | Progress lines, test markers (`BOT_STATE …`, `APP_CHECK …`) |
| `push_warning("…")` | `WARNING:` with the script line | Something odd but recoverable |
| `push_error("…")` | `ERROR:` with the script line | A failure; test `check()`s use it, and the runner treats `ERROR:` as a failure |
| `assert(condition, "…")` | Stops in debug builds | Programmer mistakes; removed in release exports |

A script error (calling a method on `null`, a wrong type) prints `SCRIPT ERROR`
and abandons the current function, but the game keeps running. That's why the
runner scans logs instead of trusting exit codes.

### Breakpoints and the debugger

Click left of a line number in the script editor, or write `breakpoint` in code.
When the game stops there, the **Debugger** panel shows the call stack and every
variable. Step with F10/F11. **Debugger → Monitors** shows FPS, memory, node
counts and draw calls over time. **Debugger → Profiler** shows which functions
take the time. Use it on the table rebuild (`table_view.gd _rebuild`) to see the
cost of a big hand.

### Debugging on an Android phone

- `print()` output goes to the phone's log under the tag `godot`:
  `adb logcat | grep -E " godot |APP_CHECK"`. That's how the App Check device
  test was followed.
- "**Remote Debugger: Unable to connect**" at startup is normal for a debug build
  launched without the editor: debug builds try to reach the editor's debugger.
  It's harmless.
- **One-click deploy:** with a phone connected over USB, the editor shows an
  Android icon at the top right. It exports, installs and runs, with the remote
  debugger attached (breakpoints, Remote tree) on the phone. It needs the editor's
  Android settings: SDK path, Java 17 or 21, and the debug keystore.

---

## 3. Scenes, nodes and the scene tree

### Nodes and the tree

Everything in a running Godot game is a **node** in one **scene tree**. A node has
a type (`Control`, `Label`, `AudioStreamPlayer`…), a name, a parent, children and
optionally a script. A **scene** (`.tscn`) is a saved branch of nodes.

Burraco's only scene, `main.tscn`, is a single `Control` named `Burraco` with the
script `src/main.gd`. Every other node is created in code:

```gdscript
# src/main.gd, _set_front(): show a front screen
front_screen = load(script_path).new()   # create a node from a script
front_screen.app = self                  # give it a reference back to main
add_child(front_screen)                  # put it in the tree → it becomes active
```

The tree at runtime is drawn in `docs/architecture.md` ("Startup and scene
hierarchy"). Doing everything in code has tradeoffs: you lose the visual editor,
but the UI is plain text, easy to review, and easy to rebuild for any screen size.

### Lifecycle callbacks

Godot calls these methods for you. They're "virtual" functions, starting with `_`:

| Callback | When | Burraco example |
| --- | --- | --- |
| `_init()` | The object is created | `sound.gd`: loads the sound setting and creates players |
| `_ready()` | The node and its children entered the tree | `main.gd`: reads config, builds the UI, applies arguments |
| `_process(delta)` | Every frame (`delta` = seconds since last frame) | `main.gd`: polls the WebSocket; `menu_screen.gd`: animates sparkles |
| `_draw()` | When the node must be redrawn | `playing_card.gd`, `player_seat.gd` |
| `_notification(what)` | Engine events | `main.gd`: app paused/resumed (mobile) |
| `_exit_tree()` | The node leaves the tree | `addons/…/plugin.gd`: removes export plugins |

### Creating and removing nodes

- `add_child(node)` attaches a node; it only starts working when in the tree
  (`is_inside_tree()`).
- `queue_free()` deletes a node at the end of the frame, which is safer than
  `free()` while it may still be in use. `main.gd _clear_table()` uses it.
- **Internal children:** `add_child(sound, false, Node.INTERNAL_MODE_BACK)`
  (`main.gd _ready`) hides the sound and App Check nodes from `get_children()`, so
  screen-counting code and tests don't see them.
- `is_instance_valid(node)` tells you whether a node you kept a reference to has
  been freed. It's used everywhere before touching `table_view` or `front_screen`.

### Deferred calls

`some_method.call_deferred()` runs a method at the end of the current frame. The
table uses it to rebuild once per frame even if several snapshots arrive
(`table_view.gd _resize`), and to start the deal animation after the layout
exists (`update_state`).

---

## 4. GDScript as used here

```gdscript
extends Control                          # this script is a Control node type

const Rules = preload("res://src/rules.gd")   # load another script at compile time
var peer: WebSocketPeer                   # typed variable (null until set)
var selected: Array = []
var motion_enabled := true                # type inferred from the value

func _hello(token: String = "") -> Dictionary:   # typed arguments and return
	var hello := {"action": "hello", "protocol": PROTOCOL_VERSION}
	if not token.is_empty():
		hello["app_check"] = token
	return hello
```

Patterns worth knowing:

- **Scripts as classes without `class_name`.** `preload("res://src/rules.gd")`
  returns the script; call its `static func`s directly (`Rules.rank(card)`), or
  `.new()` it to create an instance. `interface.gd` is a library of
  `static func`s that build widgets.
- **Lambdas and Callables.** Buttons and timers take functions:
  `button.pressed.connect(func(): app.show_home())`. A named method works too:
  `app_check.finished.connect(_token_ready)`.
- **String formatting** with `%`: `"Waiting for players: %d/%d" % [count, size]`.
- **JSON:** `JSON.parse_string(text)` returns a Dictionary, Array or `null`, so
  always check the type (`main.gd _read_packets`). `JSON.stringify(value)` goes
  the other way.
- **Dictionaries** from JSON have `float` numbers. Convert with `int(...)` before
  using them as integers, as in `int(state.get("room_id", 0))`.

### Signals

Signals are Godot's events: a node emits, others connect.

```gdscript
# src/app_check.gd
signal finished(token: String)     # declare
...
finished.emit(token)               # emit

# src/main.gd
app_check.finished.connect(_token_ready)    # listen
```

Built-in signals are everywhere: `Button.pressed`, `Control.resized`,
`Window.size_changed`, `SceneTreeTimer.timeout`. A one-time listener uses
`connect(callable, CONNECT_ONE_SHOT)` (`tests/test_network.gd token_from`).

### Await

`await` pauses a function until a signal fires. The tests use it heavily:

```gdscript
await process_frame                        # next frame
await create_timer(0.25).timeout          # a quarter second
var result: Array = await request.request_completed   # an HTTP reply
```

The game itself avoids long `await` chains and uses state machines instead (see
networking), because a paused function can resume after the screen it worked on
has been freed.

### More language features used here

- **Property setters** run code whenever a variable changes. The seat avatar's
  pulse redraws itself as a tween animates it:
  ```gdscript
  # src/player_seat.gd
  var pulse := 0.0:
  	set(value):
  		pulse = value
  		queue_redraw()
  ```
- **Inner classes** live inside another script: `class FakePlugin extends Object:`
  in `tests/test_network.gd` fakes the Android plugin, with its own signals and
  methods.
- **`Callable.bind()`** fixes some arguments in advance:
  `"card": _card.bind(0.09, 0.35)` (`sound.gd`) stores "call `_card` with these
  values" to run later.
- **Type checks and casts:** `if data is Dictionary:`, and `var config := data as
  Dictionary` (gives `null` instead of an error when the type is wrong).
- **`match`** is GDScript's switch: `match provider(): "static": … "native": … _: …`
  (`app_check.gd request`).
- **Dynamic properties:** `node.set("title_text", value)` and `node.get(name)` set
  properties by name. `main.gd _set_front()` uses it to pass settings to whichever
  screen it creates.
- **Constants as tables:** `const MIN_GAP := {"card": 0.035, …}` (`sound.gd`), and
  `enum` for named integers.
- **Not used here, but common** in scene-based projects:
  - `@export var speed := 10` shows a variable in the Inspector for editing per
    node;
  - `@onready var label := $Label` looks up a child node when `_ready` runs (`$` is
    shorthand for `get_node`).

  Burraco builds nodes in code, so it keeps references in variables instead.

---

## 5. Resources

A **Resource** is a data object that can be shared and saved: `Theme`,
`StyleBoxFlat`, `Font`, `Texture2D`, `AudioStreamWAV`, and also scripts and
scenes. Saved resources are `.tres` (text) or `.res` (binary) files; Burraco
creates its resources in code instead.

### preload vs load

```gdscript
const Rules = preload("res://src/rules.gd")       # resolved when the script compiles
front_screen = load(script_path).new()            # resolved at runtime, path can be a variable
```

`preload` needs a constant path and fails early if the file is missing. `load`
works with computed paths. Both cache: loading the same path twice returns the
same object.

### Resources are shared by reference

Assigning a resource doesn't copy it. Change a shared `StyleBoxFlat` and every
control using it changes. To vary a style, **duplicate** it first:

```gdscript
# src/mode_select.gd: hover/pressed/focus styles derived from one base style
var hover := base.duplicate()
hover.bg_color = base.bg_color.lightened(0.12)
```

`menu_screen.gd` does the same with a theme stylebox before tinting it. Forgetting
`duplicate()` is a classic source of "why did every button turn red?" bugs.

---

## 6. Building interfaces with Control nodes

### Positioning: anchors, offsets, presets

Every `Control` is placed by **anchors** (fractions of the parent, 0 to 1) and
**offsets** (pixels from those anchors). Presets set both at once:

```gdscript
set_anchors_and_offsets_preset(Control.PRESET_FULL_RECT)   # fill the parent
```

Safe areas (phone notches) are applied by shrinking a full-rect node's offsets
(`main.gd _apply_safe_area`).

### Containers

Containers position their children automatically. The lobby and the front
screens use them:

| Container | Does |
| --- | --- |
| `MarginContainer` | Padding around one child (`interface.gd setup`) |
| `VBoxContainer` / `HBoxContainer` / `BoxContainer` | Stack children vertically or horizontally |
| `GridContainer` | Rows and columns (the lobby's connection controls) |
| `CenterContainer` | Center one child (the reconnect banner) |
| `PanelContainer` | Draw a panel behind one child (the reconnect banner card) |
| `ScrollContainer` | Scroll larger content (meld lanes) |

Children say how they want to be sized: `size_flags_horizontal =
Control.SIZE_EXPAND_FILL` (take the spare space), and `custom_minimum_size`.

The table (`table_view.gd`) does **not** use containers. It computes every
position itself in `_rebuild()`, because the layout depends on the screen shape
(portrait, landscape, tablet) in ways containers can't express.

### Themes and styles

A `Theme` sets defaults for a whole subtree: fonts, colours, styleboxes.
`interface.gd setup()` creates one and assigns it to the root, so every Label and
Button below inherits it. To change one node only, use overrides:

```gdscript
label.add_theme_font_size_override("font_size", 24)
label.add_theme_color_override("font_color", Interface.GOLD)
button.add_theme_stylebox_override("normal", Interface.box(Color("244740"), 10))
```

A `StyleBoxFlat` is a rectangle with fill colour, corner radius, border and
shadow; most panels and buttons in Burraco are `StyleBoxFlat`s from
`interface.gd box()`.

### Input and mouse filters

Each Control has a `mouse_filter`:

- `MOUSE_FILTER_STOP`: receives clicks and taps and stops them.
- `MOUSE_FILTER_PASS`: receives them, then also lets the parent see them.
- `MOUSE_FILTER_IGNORE`: invisible to input.

The reconnect overlay (`table_view.gd _ready`, `ReconnectBanner`) is a full-rect
`ColorRect` with `STOP`, which blocks every tap on the table below while
reconnecting. Its label and card use `IGNORE`. Touch on mobile arrives as mouse
events by default, so the same code handles both.

### The layout pass: sizes arrive a frame later

A Control's `size` is computed during Godot's layout pass, not the moment you
create it. Right after `add_child()` a node may still have size `(0, 0)`, and
containers settle over the next frame or two. Consequences in this project:

- The table rebuilds with `_rebuild.call_deferred()` after a resize, when sizes are
  final.
- The tests wait a few frames (`settle_layout()` awaits `process_frame` four
  times) before measuring anything.
- `minimum_size_changed` fires when a node's needed size changes. The update
  screen re-lays itself out on it, after its wrapped text has measured itself.
- `get_combined_minimum_size()` asks how much space a node needs, including its
  children.

### Input events and focus

Input events travel through the tree in a fixed order:

1. `_input(event)` on every node (rarely needed).
2. `_gui_input(event)` on the Control under the pointer, or the focused one for
   keys.
3. `_shortcut_input`, then `_unhandled_key_input` / `_unhandled_input`: whatever
   no Control used.

Stop an event from going further with `accept_event()` (inside `_gui_input`) or
`get_viewport().set_input_as_handled()`. The pause page shows both:

```gdscript
# src/pause_page.gd
func _gui_input(event: InputEvent) -> void:
	# Tapping the dimmed area outside the card resumes, like closing a sheet.
	if event is InputEventMouseButton and event.pressed and event.button_index == MOUSE_BUTTON_LEFT:
		if not card.get_global_rect().has_point(event.global_position):
			resume()
			accept_event()

func _unhandled_key_input(event: InputEvent) -> void:
	if event.is_action_pressed("ui_cancel"):     # Esc by default
		resume()
		get_viewport().set_input_as_handled()
```

`ui_cancel`, `ui_accept`, `ui_left` and so on are built-in **input actions**
(Project Settings → Input Map), which you can remap or extend.

**Keyboard and gamepad focus:** `focus_mode` decides whether a Control can take
focus (`FOCUS_ALL` for hand cards, `FOCUS_NONE` for purely decorative buttons).
`grab_focus()` gives it focus: the home page focuses **Play**, and the mode select
its first option, so Enter works at once and arrow keys move between controls.

### Drawing order and transparency

- Later children are drawn **on top** of earlier ones.
- `z_index` overrides that: the table's `effects` layer (card flights) uses 100,
  and the reconnect overlay 200, so they always cover the cards.
- `clip_contents = true` hides anything a child draws outside its parent. The
  table clips, so flying cards never spill over the safe area.
- `modulate` tints a node **and its children**; `self_modulate` only the node
  itself. Setting `modulate.a = 0.0` makes a node invisible while it **keeps its
  place**. The opening deal hides hand cards this way until they "land".
  `visible = false` would instead remove them from container layouts.

### Coordinates and transforms

- `position` is relative to the parent; `global_position` to the whole canvas.
  `get_global_rect()` is the node's rectangle on the canvas, including its scale.
- `Vector2` and `Rect2` have useful helpers: `rect.has_point(p)`, `rect.grow(-5)`,
  `rect.encloses(other)`, `a.distance_to(b)`.
- With content scaling, logical canvas coordinates differ from screen pixels.
  Tests convert with the root's transform before injecting a tap:
  `root.get_final_transform() * point` (`test_layout.gd tap()`).

### Screen sizes

With `stretch/mode = canvas_items`, Godot renders the UI at a logical size and
scales it. `main.gd _update_scale()` sets `content_scale_size` from the real
screen density (DPI on native, `devicePixelRatio` on the Web), bounded so the
logical screen is at least about 360×320. Layout code then works in logical
pixels. `Window.size_changed` and `Control.resized` trigger a re-layout.

---

## 7. Custom drawing

A Control can draw itself. Override `_draw()`, and call `queue_redraw()` when its
appearance must change.

```gdscript
# src/playing_card.gd: a card is drawn, not an image
func _draw() -> void:
	var shape := StyleBoxFlat.new()
	shape.bg_color = Color("fffaf0")
	shape.set_corner_radius_all(int(minf(size.x, size.y) * 0.12))
	draw_style_box(shape, Rect2(Vector2.ZERO, size))
	draw_string(ThemeDB.fallback_font, Vector2(5, 24), "A♠", HORIZONTAL_ALIGNMENT_LEFT, -1, 22, ink)
```

`player_seat.gd` draws avatars with `draw_circle`; the menu backdrop
(`menu_screen.gd`) draws halos and sparkles, calling `queue_redraw()` from
`_process()` to animate them. This is why Burraco ships almost no image assets:
cards, avatars and the felt are all drawn. Coordinates in `_draw()` are local to
the node (0,0 is its top-left corner).

---

## 8. Animation

### Tweens

A **Tween** animates properties over time:

```gdscript
# table_view.gd: a "+N" score label rises and fades
var rise := float_label.create_tween()
rise.tween_interval(0.3)                       # wait first
rise.set_parallel(true)                        # following steps run together
rise.tween_property(float_label, "position:y", float_label.position.y - 34, 0.9) \
	.set_trans(Tween.TRANS_CUBIC).set_ease(Tween.EASE_OUT)
```

- `tween_property(node, "property:subproperty", target, seconds)` animates a value.
- `tween_callback(func)` runs code at a point in the sequence (sound effects).
- `tween_interval(seconds)` waits.
- A tween created with `node.create_tween()` dies with that node.

**Card flights** (`table_view.gd _fly`) use a temporary "ghost" card on the
`effects` layer that tweens from one position to another, then is freed. The real
cards are laid out without animation, which keeps the layout simple.

**The flip** when a dealt card lands (`_land_own`) sets `pivot_offset` to the
card's centre and tweens `scale` from `(0.05, 1)` to `(1, 1)`. One lesson from this
project: while that tween runs, the card's drawn rectangle differs from its layout
rectangle. A test that measured the drawn position failed at random (see
pitfalls).

### Timers

`get_tree().create_timer(seconds)` gives a one-shot `SceneTreeTimer`. Use its
`timeout` signal. App Check's 5-second timeout (`app_check.gd _start_timeout`) and
the resize debounce (`main.gd _window_resized`) use it. Timers advance with the
main loop, so they can't fire while the main thread is blocked.

---

## 9. Sound without audio files

`src/sound.gd` synthesises every effect from maths at startup: sine tones, noise
bursts, envelopes. It then wraps the samples in an `AudioStreamWAV`:

```gdscript
func _wav(samples: PackedFloat32Array) -> AudioStreamWAV:
	var data := PackedByteArray()
	data.resize(samples.size() * 2)
	for i in range(samples.size()):
		data.encode_s16(i * 2, int(clampf(samples[i], -1.0, 1.0) * 32000.0))
	var stream := AudioStreamWAV.new()
	stream.format = AudioStreamWAV.FORMAT_16_BITS
	stream.mix_rate = RATE
	stream.data = data
	return stream
```

It plays them through a pool of 10 `AudioStreamPlayer` nodes, so several sounds
can overlap, and throttles fast repeats (`MIN_GAP`). Effects are built one per
frame after startup, so the game starts quickly.

---

## 10. Networking with WebSocketPeer

Godot's `WebSocketPeer` is **polled**: nothing happens until you call `poll()`,
usually every frame.

```gdscript
# src/main.gd (simplified)
peer = WebSocketPeer.new()
peer.connect_to_url("wss://game.example.com")

func _process(_delta):
	if peer == null:
		return
	peer.poll()
	match peer.get_ready_state():
		WebSocketPeer.STATE_OPEN:
			while peer.get_available_packet_count() > 0:
				var data = JSON.parse_string(peer.get_packet().get_string_from_utf8())
				if data is Dictionary:
					_message(data)
		WebSocketPeer.STATE_CLOSED:
			var code := peer.get_close_code()     # the server's reason, e.g. 4001
```

Sending is `peer.send_text(JSON.stringify(data))`. Burraco builds a whole
connection **state machine** on this loop (`main.gd _process` and helpers):

- connecting, with a timeout;
- waiting for an App Check token (`awaiting_token`);
- the handshake (`hello`, then `find_match` or `resume`);
- keepalive pings, and spotting silent dead sockets;
- reconnecting with backoff (`reconnecting`, `reconnect_at`, `_retry_later`);
- refusals by close code (`_version_refused`).

Each state is a few variables checked every frame. That's more robust on mobile
than chains of `await`, because it survives the app being paused.

`wss://` URLs use TLS, and Godot verifies the server certificate by default. Keep
it that way in production.

---

## 11. Saving small data: ConfigFile and FileAccess

```gdscript
# main.gd _save_token(): store the profile token
var config := ConfigFile.new()
config.set_value("profile", "token", token)
config.save("user://burraco-profiles/<hash>.cfg")

# _find_request(): read it back
if config.load(path) == OK:
	token = str(config.get_value("profile", "token", ""))
```

`ConfigFile` reads and writes INI files; `client.cfg` is one too, read with
`config.load("res://client.cfg")`. For raw files use `FileAccess`
(`get_file_as_string`, `file_exists`); for folders, `DirAccess`
(`make_dir_recursive_absolute`). Always check return codes: `OK` means success.

---

## 12. Platforms and the outside world

### Detecting the platform

`OS.has_feature("web")`, `OS.has_feature("mobile")`, and `OS.get_name()`
(`"Android"`, `"iOS"`, `"Web"`, `"Windows"`, `"Linux"`…). Burraco uses them for
the Web URL logic, safe areas, and the `platform` field of `hello`.

### Command-line arguments

`OS.get_cmdline_user_args()` returns what follows `--` on the command line:
`godot --path . -- --bot --name=Bot1`. `main.gd _ready` reads `--bot`, `--lobby`,
`--url=`, and the test hooks.

### App lifecycle on mobile

`_notification(what)` receives `NOTIFICATION_APPLICATION_PAUSED`/`RESUMED`
(Android, iOS) and focus events. Burraco uses them to check the connection when the
app returns (`main.gd _returned_to_foreground`).

### The Web: JavaScriptBridge

In Web exports, GDScript can talk to the page:

```gdscript
JavaScriptBridge.eval("window.devicePixelRatio || 1")          # run JS, get a value
var api = JavaScriptBridge.get_interface("burracoAppCheck")    # a JS object
var on_done := JavaScriptBridge.create_callback(func(args): print(args[0]))
api.getToken().then(on_done)                                   # call into JS
```

Keep callbacks referenced in a variable (`app_check.gd web_callbacks`), or they may
be garbage-collected before the JavaScript calls them. `main.gd` also listens to
the page's `visibilitychange` event this way.

### Native plugins: Engine singletons

An Android or iOS plugin appears in GDScript as an **engine singleton**:

```gdscript
if Engine.has_singleton("BurracoAppCheck"):
	var native = Engine.get_singleton("BurracoAppCheck")
	native.connect("token_ready", _finish)     # signals declared by the plugin
	native.call("request_token")               # a method marked @UsedByGodot in Java
```

The Android side is a Java class extending `GodotPlugin`
(`android/plugins/app_check/…/BurracoAppCheck.java`):

- `getPluginName()` gives the singleton's name;
- `getPluginSignals()` declares signals;
- `@UsedByGodot` exposes methods;
- `emitSignal()`, wrapped in `runOnRenderThread()`, answers on Godot's thread.

The plugin registers itself through a `<meta-data>` entry in its
`AndroidManifest.xml`.

---

## 13. Renderers and performance

### Three renderers

| Renderer | Graphics API | For |
| --- | --- | --- |
| Forward+ | Vulkan / Direct3D 12 / Metal | Desktop 3D with advanced effects |
| Mobile | Vulkan / Metal | Phones and tablets |
| Compatibility | OpenGL 3.3 / OpenGL ES 3.0 / WebGL 2 | Older hardware and **all Web exports** |

The project sets `rendering/renderer/rendering_method="gl_compatibility"`, which
suits a 2D card game and matches the Web build. Godot keeps a **separate setting
for mobile** (`rendering_method.mobile`), and the project doesn't override it. So
on the Realme phone the log showed `Vulkan 1.1.128 - Forward Mobile`: the Android
build uses the Mobile renderer. To use Compatibility everywhere (consistent
behaviour, and older phones without good Vulkan support), set
`rendering/renderer/rendering_method.mobile="gl_compatibility"` too.

Headless runs (`--headless`) use a dummy renderer that draws nothing; the
screenshot tests run with a window under Xvfb and `--rendering-driver opengl3`.

### Keeping it fast

- `_process()` runs every frame on every node that has it, so keep it cheap.
  `main.gd` only polls the socket and checks timers there.
- Rebuild only on change: the table rebuilds when a snapshot arrives or the
  window resizes, not every frame. Selections update the existing hand without a
  rebuild.
- Call `queue_redraw()` only when the look changes. Godot redraws a node only
  when asked.
- Spread expensive startup work: `sound.gd` synthesises one effect per frame
  after startup instead of all of them at once.
- For battery on mobile, **Low Processor Mode** (Project Settings →
  Application → Run) redraws only when something changes. It isn't enabled here
  because the menus animate constantly.

---

## 14. Editor plugins and exports

### Editor plugins

Scripts marked `@tool` run **inside the editor**. An `EditorPlugin`
(`addons/burraco_app_check/plugin.gd`) is enabled in `project.godot` and can
extend the editor. Burraco's plugin registers two **export plugins**, which
change exports:

| Hook (`EditorExportPlugin`) | Used for |
| --- | --- |
| `_supports_platform(platform)` | Only Android (`export_plugin.gd`) or only Web (`web_export_plugin.gd`) |
| `_get_android_libraries()` | Add the plugin's `.aar` |
| `_get_android_dependencies()` | Add Firebase libraries (Maven coordinates) |
| `_get_android_manifest_application_element_contents()` | Write Firebase settings into the manifest |
| `_export_begin(features, …)` | Fail loudly if the plugin library is missing |
| `_get_export_options_overrides(platform)` | Append the Firebase script to the Web page's `<head>` |

### Exporting

An export combines your project with an **export template**: the prebuilt engine
for that platform. Templates are a separate download that must match the editor
version exactly (`python3 scripts/godot.py setup --templates`).

- **Android** can use the template APK as is, or a **Gradle build**: Godot copies
  an Android Studio-style project into `android/build/` and compiles it, which
  plugins require. `use_gradle_build=true` in the Android presets.
- Exports run headless from the command line:
  `godot --headless --export-debug "Android" out.apk` (wrapped by
  `scripts/godot.py export`).
- **Signing:** debug builds use a debug keystore; release builds your upload key,
  passed through `GODOT_ANDROID_KEYSTORE_RELEASE_*` environment variables.
- **iOS** exports produce an Xcode project, which is built and signed on a Mac.

---

## 15. Testing Godot code headless

Godot runs without a window with `--headless`, and runs a script instead of the
main scene with `--script`:

```bash
godot --headless --path . --script tests/test_rules.gd
```

Such a script extends `SceneTree`, the object that owns the whole tree:

```gdscript
extends SceneTree

func _initialize() -> void:        # runs once, instead of a main scene
	_run.call_deferred()

func _run() -> void:
	var app = load("res://main.tscn").instantiate()   # boot the real game
	root.add_child(app)
	await process_frame                                # let it set up
	check(app.front_screen.name == "HomePage", "starts on the home page")
	print("LAYOUT_TESTS failures=", failures)          # a marker the runner looks for
	quit(0 if failures == 0 else 1)
```

Techniques used in `tests/`:

- **Booting the real scene,** or a fixture subclass of `main.gd` whose
  `_request()` goes to a local copy of the game logic instead of a server
  (`tests/fixtures/layout_client.gd`).
- **Injecting input:** create `InputEventMouseButton` or `InputEventScreenTouch`
  events (pressed, then released) and feed them to `Input.parse_input_event()`,
  exactly as real input arrives (`test_layout.gd tap()`).
- **Launching real processes** with `OS.create_process()`: the Node server and
  extra Godot clients, whose logs are read back (`test_network.gd`).
- **Fake platform plugins** with `Engine.register_singleton("BurracoAppCheck",
  fake)` (`test_network.gd check_app_check_provider`).
- **HTTP from a test** with an `HTTPRequest` node (`test_network.gd health()`).
- **Screenshots:** run without `--headless` (under Xvfb on a server) and save
  `root.get_texture().get_image().save_png(...)`.

Godot doesn't fail a run when a script error occurs; it prints `SCRIPT ERROR` and
continues. So `scripts/godot.py` checks the exit code, the exact success marker,
error lines in the output, and the logs of child processes.

---

## 16. Project choices: scenes, versions, upgrades

### Code-built UI vs scenes

Burraco builds everything in code: one reviewer-friendly text format, and layouts
computed for any screen shape. Most Godot projects build screens as **scenes**
in the editor (`.tscn`), with scripts attached:

| Scenes in the editor | UI in code (Burraco) |
| --- | --- |
| See and arrange the layout visually | Read and review it as text |
| Reuse a scene as a building block (`instantiate()`) | Reuse functions (`interface.gd`) |
| `@export` values tweaked per node in the Inspector | Values passed in code |
| Designers can work without programming | Layout logic can compute anything (the table) |

Mixing is normal: you could design a new settings screen as a scene, load it with
`load("res://screens/settings.tscn").instantiate()`, and add it as a front screen.

### The pinned Godot version

`scripts/godot.py` pins **Godot 4.7.2**, with the SHA-512 of the editor and of the
templates. Everything must match that version:

- the export templates (`.tools/share/godot/export_templates/4.7.2.stable/`);
- the Android Gradle template in `android/build/` (version in
  `android/.build_version`);
- the Godot library the Android plugin compiles against (`org.godotengine:godot:4.7.2.stable`
  in `android/plugins/app_check/build.gradle`).

### Upgrading Godot

1. Update `VERSION` and both `HASHES` in `scripts/godot.py` from the official
   release's checksum file, then `python3 scripts/godot.py setup --templates`.
2. Open the project once in the new editor and let it re-import; commit changed
   `.import`/`.uid` files if any.
3. Reinstall the Android template (`python3 scripts/godot.py android-template`),
   update the Godot library version (and, if the template changed them, the
   Android Gradle Plugin and SDK versions) in the plugin's `build.gradle`, and
   rebuild it (`android-plugin`).
4. Run `python3 scripts/godot.py check`, export each platform you ship, and test on
   a device. Read the official "Upgrading" notes for API changes.

---

## 17. Pitfalls this project ran into

1. **Wrapped text measured too early.** A `Label` with `autowrap_mode` reports
   its height for its current width. Measured before it had a width, the update
   screen's message wrapped every character, and the panel became 1,669 px tall.
   Fix: give the label a width (`custom_minimum_size.x`), and re-layout on
   `minimum_size_changed` (`update_screen.gd`).
2. **Drawn rectangle vs layout rectangle.** `get_global_rect()` includes `scale`
   around `pivot_offset`. During the card-flip tween a card's drawn edge moved,
   so a layout test failed at random. Measure `position` and `size` for layout
   (`test_layout.gd check_hand_fits`).
3. **Timers need the main loop.** A `SceneTreeTimer` can't fire while the main
   thread is blocked, so a timeout can't rescue a blocking call. Keep native and
   network calls asynchronous.
4. **Plugin signals and threads.** Java callbacks arrive on Android's UI thread;
   emit Godot signals from Godot's thread (`runOnRenderThread`).
5. **JavaScript loads later than you think.** Module scripts load asynchronously,
   so the page defines `window.burracoAppCheck` immediately and lets `getToken()`
   wait (`web_export_plugin.gd head_script`).
6. **`user://` is tied to the installation.** On Android, uninstalling deletes it,
   including the profile token. A build signed with a different key can't update
   an installed app (`INSTALL_FAILED_UPDATE_INCOMPATIBLE`), and uninstalling loses
   that data.
7. **Java version for Android builds.** Godot 4.7's Gradle template (Gradle 8.11)
   doesn't run on Java 25. Set Editor Settings → Export → Android → Java SDK Path
   to a JDK 17 or 21.
8. **JSON numbers are floats.** Convert with `int()` before comparing to integer
   IDs or using them as indexes.
9. **Script errors don't stop the game,** or a test. Check logs, not just exit
   codes.

---

## 18. Glossary

| Term | Meaning |
| --- | --- |
| Node | The building block of a Godot game; everything running is a node in the tree |
| Scene tree | The single tree of all active nodes; `get_tree()` returns it |
| Scene (`.tscn`) | A saved branch of nodes, instantiated with `instantiate()` |
| Control | Base class for UI nodes (anchors, sizes, themes, GUI input) |
| CanvasItem | Base for everything drawn in 2D (`_draw`, `modulate`, `z_index`) |
| Resource | A shareable data object (theme, style, texture, sound, script) |
| Signal | An event a node emits and others connect to |
| Callable | A reference to a function (lambda, method, or `bind()`ed call) |
| Tween | An object that animates properties over time |
| Autoload | A node Godot adds at startup and keeps across scenes (not used here; `main.gd` owns everything) |
| Singleton (engine) | A global object such as `OS`, `Engine`, or a platform plugin (`BurracoAppCheck`) |
| Export template | Prebuilt engine for one platform, combined with the project when exporting |
| Export preset | Per-platform export settings (`export_presets.cfg`) |
| Gradle build | Android export that compiles a full Android project, needed for plugins |
| `res://` / `user://` | Project files (read-only when exported) / the app's writable folder |
| Headless | Running without a window or real renderer (tests, servers, exports) |
| `@tool` | Marks a script that runs inside the editor (plugins) |

---

## 19. Where to go from here

- Read `src/main.gd` top to bottom. It's the whole client lifecycle in one place.
- Change a colour in `interface.gd` (`GOLD`, `CREAM`) and run
  `python3 scripts/godot.py run` to see the theme at work.
- Add a sound: write a builder in `sound.gd`, register it in `builders`, and call
  `app.sound.play("name")` from a button.
- Follow one table action: the tap in `table_view.gd`, then `main.gd _request`,
  then the server (`server/src/room.js action`), then the next `state`, then
  `table_view.gd update_state` and its animations.
- Official documentation: <https://docs.godotengine.org/en/stable/>, especially
  "Scene tree", "GUI", "Tween", "Exporting" and "Android plugins".
