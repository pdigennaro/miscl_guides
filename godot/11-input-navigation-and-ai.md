# Input, navigation and game AI

This guide is about making things move on purpose: because a player pressed something, or because an AI decided to. The first part is the **input system**: how an event travels from the operating system to your nodes (`_input`, GUI, `_shortcut_input`, `_unhandled_key_input`, `_unhandled_input`), the `InputEvent` class hierarchy, the **input map** and actions, polling with the `Input` singleton, buffering, remapping controls at runtime, and every device: keyboard, mouse, touch, gamepads (rumble, gyro, touchpads), motion sensors and device orientation, text input and IME, and the built-in fullscreen shortcut that is new in 4.8. The second part is **navigation**: the `NavigationServer2D`/`NavigationServer3D` architecture, navigation meshes and baking, path queries, `NavigationRegion`, `NavigationAgent`, avoidance, obstacles, links, layers and `TileMapLayer` navigation, then pathfinding without the server with `AStar2D`, `AStar3D` and `AStarGrid2D`. The third part is **game AI**: steering behaviors, finite state machines, behavior trees, utility AI, perception (sight and hearing), and a complete demo of guards that patrol, chase and give up.

Related topics live in other guides. `CharacterBody2D`, `move_and_slide`, collision layers, raycasts and the 4.8 non-allocating query API are in [guide 06](06-physics.md). `TileMapLayer` and `TileSet` in general are in [guide 05](05-2d.md). Focus navigation between `Control`s, `LineEdit` and UI themes are in [guide 09](09-ui-and-localization.md). `AnimationTree` state machines (for animation, not for AI) are in [guide 10](10-animation-and-audio.md). Threads and `WorkerThreadPool` are in [guide 12](12-networking-multiplayer-and-threads.md). Node life cycle, signals and groups are in [guide 02](02-nodes-scenes-and-scene-tree.md).

> **Every example was run.** Each file starts with a file marker (`# file:` for GDScript, `; file:` for `project.godot` and `.tscn`). The `console` blocks show the real commands and their real output, produced with Godot 4.8-stable (`4.8.stable.official.6b1d9928d`) on x86-64 Linux. Almost everything runs headless (`--headless`): a human cannot press keys in a test, so the examples **inject** input with `Input.parse_input_event()` and `Input.action_press()`, which go through exactly the same pipeline as real hardware events. Movement and AI demos use `--fixed-fps 60` so that every frame has the same `delta` and the output is identical on every run. Things that need real hardware (a gamepad with a gyro, a phone, a pen tablet) are explained and clearly labeled as not run. A few examples run under an X11 server (the fullscreen toggle needs a real window); on your desktop you just run the same `godot` command.

Versions (December 2026): Godot 4.8-stable. Third-party addons mentioned: LimboAI 1.9.0 (released 12 December 2026, requires Godot 4.8) and Beehave 2.9.3 (August 2026).

## Table of Contents

1. [Input at a glance](#1-input-at-a-glance)
2. [The input pipeline](#2-the-input-pipeline)
3. [The InputEvent class hierarchy](#3-the-inputevent-class-hierarchy)
4. [Actions and the input map](#4-actions-and-the-input-map)
5. [Polling with the Input singleton](#5-polling-with-the-input-singleton)
6. [Game-feel input: buffering and coyote time](#6-game-feel-input-buffering-and-coyote-time)
7. [Remapping controls at runtime and saving them](#7-remapping-controls-at-runtime-and-saving-them)
8. [Keyboard](#8-keyboard)
9. [Mouse](#9-mouse)
10. [Touch and gestures](#10-touch-and-gestures)
11. [Gamepads](#11-gamepads)
12. [Motion sensors and device orientation](#12-motion-sensors-and-device-orientation)
13. [Text input and IME](#13-text-input-and-ime)
14. [Shortcuts and the built-in fullscreen toggle](#14-shortcuts-and-the-built-in-fullscreen-toggle)
15. [Navigation at a glance](#15-navigation-at-a-glance)
16. [The NavigationServer: maps, regions and sync timing](#16-the-navigationserver-maps-regions-and-sync-timing)
17. [Navigation meshes and baking](#17-navigation-meshes-and-baking)
18. [Path queries](#18-path-queries)
19. [NavigationRegion2D in scenes](#19-navigationregion2d-in-scenes)
20. [NavigationAgent2D: following a path](#20-navigationagent2d-following-a-path)
21. [Avoidance and obstacles](#21-avoidance-and-obstacles)
22. [Links and navigation layers](#22-links-and-navigation-layers)
23. [3D navigation](#23-3d-navigation)
24. [TileMapLayer navigation](#24-tilemaplayer-navigation)
25. [AStar2D and AStar3D](#25-astar2d-and-astar3d)
26. [AStarGrid2D](#26-astargrid2d)
27. [Steering behaviors](#27-steering-behaviors)
28. [Finite state machines](#28-finite-state-machines)
29. [Behavior trees](#29-behavior-trees)
30. [Utility AI](#30-utility-ai)
31. [Perception: sight and hearing](#31-perception-sight-and-hearing)
32. [Complete demo: guards that patrol, chase and return](#32-complete-demo-guards-that-patrol-chase-and-return)
33. [Legacy you will still see](#33-legacy-you-will-still-see)
34. [Common pitfalls](#34-common-pitfalls)
35. [Cheat sheet](#35-cheat-sheet)
36. [Official references](#36-official-references)

---

## 1. Input at a glance

Godot gives you input in two ways, and almost every game uses both:

- **Events** (push). Every key press, mouse movement, touch or gamepad change becomes an `InputEvent` object. Godot delivers it to your nodes through virtual methods (`_input`, `_unhandled_input`, ...) and to `Control`s through `_gui_input`. Events are the right tool for **things that happen once**: open the pause menu, fire one shot, click a tile, type a letter. Each event is delivered exactly once, even if the frame rate is low, and it carries details: which key, where the mouse was, how hard the trigger was pulled.
- **Polling** (pull). The `Input` singleton remembers the current state of every key, button and action. In `_process` or `_physics_process` you ask `Input.is_action_pressed("run")` or `Input.get_vector(...)`. Polling is the right tool for **continuous** things: walking, aiming, accelerating.

Between hardware and your code sit three layers:

```text
 OS / hardware
     │  (DisplayServer: windows, mouse, keyboard, touch, IME;  joypad drivers via SDL)
     ▼
 Input singleton ── updates its state (pressed keys, actions, axes, mouse position)
     │              buffers events and flushes them once per frame
     ▼
 Window / Viewport ── delivers the event to nodes in a fixed order:
     _input → GUI (_gui_input) → _shortcut_input → _unhandled_key_input
           → _unhandled_input → physics picking (CollisionObject input_event)
```

The **input map** (Project Settings → Input Map tab, stored in `project.godot`) sits beside this: it names *actions* like `jump` or `move_left` and binds events to them, so game code never mentions concrete keys. Section 4 covers it.

Which callback should you use?

| You want to… | Use |
|---|---|
| Move or aim every frame | Polling in `_physics_process`: `Input.get_vector()`, `Input.is_action_pressed()` |
| React to a game action once (jump, shoot, interact) | `_unhandled_input(event)` with `event.is_action_pressed("jump")` |
| Catch something before the GUI does (a debug key, a global “close” key) | `_input(event)` |
| Implement a keyboard shortcut that a focused `LineEdit` must not steal | `_shortcut_input(event)` |
| Handle clicks on a `Control` | `_gui_input(event)` or the `gui_input` signal |
| Handle clicks on a physics object in the world | `CollisionObject2D/3D._input_event()` or the `input_event` signal, with `Viewport.physics_object_picking` |

The rule of thumb from the official docs: **gameplay input belongs in `_unhandled_input`**, so that a click on a button or typing in a text field does not also make your character jump.

## 2. The input pipeline

Every example project in the input sections is one folder, `input/`. It starts with a minimal `project.godot`:

```ini
; file: input/project.godot
config_version=5

[application]
config/name="G11 Input"
```

The first experiment is a small “spy” node that prints every callback it receives. The pipeline is easiest to understand by watching it:

```gdscript
# file: input/spy.gd
extends Node
## Prints every input callback it receives. Set `stop_in` to the name of a
## callback ("_input", "_shortcut_input", ...) to mark the event handled there.

@export var stop_in: String = ""

func _input(event: InputEvent) -> void:
	_seen("_input", event)

func _shortcut_input(event: InputEvent) -> void:
	_seen("_shortcut_input", event)

func _unhandled_key_input(event: InputEvent) -> void:
	_seen("_unhandled_key_input", event)

func _unhandled_input(event: InputEvent) -> void:
	_seen("_unhandled_input", event)

func _seen(callback: String, event: InputEvent) -> void:
	print("  %-6s %-21s %s" % [name, callback, event.as_text()])
	if callback == stop_in:
		print("  %-6s set_input_as_handled()" % name)
		get_viewport().set_input_as_handled()
```

The test script builds a tree with three spies and a `Panel` (a `Control`), then injects events. `Input.parse_input_event()` feeds an event into the engine as if it came from the hardware. It does not deliver it immediately: Godot *buffers* events and delivers them once per frame. `Input.flush_buffered_events()` delivers the queue right now, which keeps the output of a test easy to follow.

```gdscript
# file: input/pipeline.gd
extends SceneTree

const Spy := preload("res://spy.gd")

var first: Spy
var child: Spy
var last: Spy

func _initialize() -> void:
	# root ─┬─ First ── Child
	#       ├─ Panel   (a Control covering 0..100 px)
	#       └─ Last
	first = Spy.new()
	first.name = "First"
	child = Spy.new()
	child.name = "Child"
	first.add_child(child)
	root.add_child(first)
	var panel := Panel.new()
	panel.name = "Panel"
	panel.size = Vector2(100, 100)
	panel.gui_input.connect(func(e: InputEvent) -> void:
		print("  %-6s %-21s %s" % ["Panel", "gui_input (signal)", e.as_text()]))
	root.add_child(panel)
	last = Spy.new()
	last.name = "Last"
	root.add_child(last)
	run.call_deferred()

func run() -> void:
	print("1. Key A, nobody handles it")
	Input.parse_input_event(key(KEY_A))
	print("  parse_input_event() returned: the event is only queued")
	Input.flush_buffered_events()

	print("2. Key A, Child handles it in _input")
	child.stop_in = "_input"
	send(key(KEY_A))
	child.stop_in = ""

	print("3. Click inside the Panel")
	send(click(Vector2(50, 50)))

	print("4. Click outside the Panel")
	send(click(Vector2(300, 50)))

	print("5. Key B, Last handles it in _shortcut_input")
	last.stop_in = "_shortcut_input"
	send(key(KEY_B))
	quit()

func send(event: InputEvent) -> void:
	Input.parse_input_event(event)
	Input.flush_buffered_events()

func key(code: Key) -> InputEventKey:
	var e := InputEventKey.new()
	e.keycode = code
	e.physical_keycode = code
	e.pressed = true
	return e

func click(pos: Vector2) -> InputEventMouseButton:
	var e := InputEventMouseButton.new()
	e.button_index = MOUSE_BUTTON_LEFT
	e.pressed = true
	e.position = pos
	e.global_position = pos
	return e
```

```console
$ godot --headless --no-header --path input --script pipeline.gd
1. Key A, nobody handles it
  parse_input_event() returned: the event is only queued
  Last   _input                A
  Child  _input                A
  First  _input                A
  Last   _shortcut_input       A
  Child  _shortcut_input       A
  First  _shortcut_input       A
  Last   _unhandled_key_input  A
  Child  _unhandled_key_input  A
  First  _unhandled_key_input  A
  Last   _unhandled_input      A
  Child  _unhandled_input      A
  First  _unhandled_input      A
2. Key A, Child handles it in _input
  Last   _input                A
  Child  _input                A
  Child  set_input_as_handled()
3. Click inside the Panel
  Last   _input                Left Mouse Button
  Child  _input                Left Mouse Button
  First  _input                Left Mouse Button
  Panel  gui_input (signal)    Left Mouse Button
4. Click outside the Panel
  Last   _input                Left Mouse Button
  Child  _input                Left Mouse Button
  First  _input                Left Mouse Button
  Last   _unhandled_input      Left Mouse Button
  Child  _unhandled_input      Left Mouse Button
  First  _unhandled_input      Left Mouse Button
5. Key B, Last handles it in _shortcut_input
  Last   _input                B
  Child  _input                B
  First  _input                B
  Last   _shortcut_input       B
  Last   set_input_as_handled()
```

Read the output slowly; it contains the whole pipeline.

**Order between nodes.** Inside one callback, nodes are visited in **reverse tree order**: `Last` (the last child of the root) first, then `Child` (the deepest node of the earlier branch), then `First`. In other words, the node drawn on top (later in the tree) gets the first chance. That matches what players expect from overlapping things: the topmost one reacts.

**Order between callbacks.** For one event, Godot runs the whole `_input` pass first, then the GUI, then `_shortcut_input`, then `_unhandled_key_input` (keys only), then `_unhandled_input`. In case 1 nothing consumed the key, so every spy saw it four times.

**Stopping an event.** `get_viewport().set_input_as_handled()` marks the event as consumed: no later node and no later stage sees it (case 2: `First` never saw the key, and none of the unhandled callbacks ran). `Control.accept_event()` does the same from inside `_gui_input`.

**The GUI stage.** The GUI sits between `_input` and the shortcut/unhandled stages. Mouse events go to the `Control` under the pointer, keyboard and gamepad events go to the `Control` that has **focus**. A `Control` with the default `mouse_filter = MOUSE_FILTER_STOP` consumes the mouse events it receives, so in case 3 none of the `_unhandled_input` callbacks ran. In case 4 the click missed the panel, so it continued to `_unhandled_input`. This is exactly why gameplay code belongs in `_unhandled_input`: clicks on the HUD do not leak into the game world. The three filters are:

| `mouse_filter` | Receives mouse events? | Lets them continue? |
|---|---|---|
| `MOUSE_FILTER_STOP` (default for most Controls) | yes | no: the event is handled |
| `MOUSE_FILTER_PASS` | yes | yes: to the parent `Control`, and to `_unhandled_input` if nobody accepts it |
| `MOUSE_FILTER_IGNORE` (default for `Label`) | no | the event goes through as if the Control were not there |

A full-screen `Control` with `STOP` (a transparent root `Control` of a HUD scene is the classic) silently eats every click; see [Common pitfalls](#34-common-pitfalls).

**`_shortcut_input`** (case 5) exists for keyboard shortcuts. It runs *after* the GUI, so a focused `LineEdit` gets to consume typed letters first, but *before* `_unhandled_key_input`. It receives `InputEventKey`, `InputEventShortcut` and `InputEventJoypadButton` events. **`_unhandled_key_input`** receives only key events; it exists so that a node that only cares about keys does not pay for the flood of mouse-motion events. Godot enables each callback automatically when your script defines it; `set_process_input(false)`, `set_process_unhandled_input(false)` and friends turn them off at run time.

### Physics picking: clicking objects in the world

After `_unhandled_input`, if `Viewport.physics_object_picking` is `true`, the viewport checks which `CollisionObject2D` (or `3D`) is under the mouse or touch point and calls its `_input_event()` method and emits its `input_event` signal. It also emits `mouse_entered` / `mouse_exited` on those objects. Picking is off by default because it costs a physics query per mouse event. The object must have `input_pickable = true` (the default for `Area2D`; check it for bodies) and a shape.

```gdscript
# file: input/picking.gd
extends SceneTree

func _initialize() -> void:
	root.physics_object_picking = true
	for i in 2:
		var area := Area2D.new()
		area.name = "Coin%d" % i
		area.position = Vector2(100 + 200 * i, 100)
		var shape := CollisionShape2D.new()
		var circle := CircleShape2D.new()
		circle.radius = 30.0
		shape.shape = circle
		area.add_child(shape)
		area.input_event.connect(_on_area_input.bind(area))
		area.mouse_entered.connect(func() -> void: print(area.name, " mouse_entered"))
		root.add_child(area)
	run.call_deferred()

func _on_area_input(_viewport: Node, event: InputEvent, shape_idx: int, area: Area2D) -> void:
	if event is InputEventMouseButton and event.pressed:
		print(area.name, " clicked (shape ", shape_idx, ") at ", event.position)

func run() -> void:
	await physics_frame  # shapes must be in the physics space before picking works
	for pos: Vector2 in [Vector2(110, 95), Vector2(500, 500), Vector2(290, 110)]:
		var e := InputEventMouseButton.new()
		e.button_index = MOUSE_BUTTON_LEFT
		e.pressed = true
		e.position = pos
		print("click at ", pos)
		Input.parse_input_event(e)
		await physics_frame
		await physics_frame
	quit()
```

This one runs **without** `--headless`: physics picking needs a real window that owns the mouse, and the headless display server has none (headless, the script prints the three `click at` lines and nothing else). A window opens for a fraction of a second:

```console
$ godot --no-header --path input --script picking.gd
click at (110.0, 95.0)
Coin0 mouse_entered
Coin0 clicked (shape 0) at (110.0, 95.0)
click at (500.0, 500.0)
click at (290.0, 110.0)
Coin1 mouse_entered
Coin1 clicked (shape 0) at (290.0, 110.0)
```

Picking is processed during the physics step, so the script waits for physics frames after each click. Two more properties tune it: `physics_object_picking_sort` (sort 2D objects by Z index/tree order so the top object comes first) and `physics_object_picking_first_only` (stop after the first object, which needs `sort`). In 3D, picking casts a ray from the active `Camera3D` through the mouse position.

### Buffering and accumulation

Two `Input` settings shape *when* events arrive:

- **Buffering.** Events from the OS are queued and flushed once per process frame, between iterations of the engine. `Input.flush_buffered_events()` flushes by hand (the engine does it itself at least once per frame). The project setting `input_devices/buffering/agile_event_flushing` (default `false`) flushes key, touch and joystick events before *every* process and physics frame, which helps devices that run several physics ticks per rendered frame. The class reference notes that it is currently implemented only on Android.
- **Accumulation.** `Input.use_accumulated_input` (default `true`) merges similar consecutive events of one frame (mouse motion, screen drag) into one event with the summed `relative`. That keeps `_input` from running 1000 times per second with a gaming mouse. Turn it off for drawing programs, where every sample matters:

```gdscript
func _ready() -> void:
	Input.use_accumulated_input = false  # every mouse sample becomes its own event
```

### Other ways input enters a viewport

- `Viewport.push_input(event, in_local_coords)` delivers an event to a specific viewport through the whole pipeline; `push_unhandled_input` is the deprecated shortcut to the unhandled stage only. `Viewport.push_text_input(text)` sends text as if typed. A `SubViewportContainer` forwards input to its `SubViewport` children automatically (when the container's `mouse_filter` lets it).
- `Viewport.gui_disable_input = true` turns off the GUI stage for one viewport.
- **Pausing**: when `get_tree().paused` is `true`, nodes whose `process_mode` makes them paused do not receive any input callback. A pause menu therefore needs `process_mode = PROCESS_MODE_WHEN_PAUSED` (or `ALWAYS`). See [guide 02](02-nodes-scenes-and-scene-tree.md).

## 3. The InputEvent class hierarchy

`InputEvent` is a `Resource`, so events can be stored in `.tres` files, exported, duplicated and compared. The engine itself can list the subclasses:

```gdscript
# file: input/hierarchy.gd
extends SceneTree

func _initialize() -> void:
	print_tree_of("InputEvent", 0)
	quit()

func print_tree_of(cls: StringName, depth: int) -> void:
	print("  ".repeat(depth), cls)
	var kids: Array = Array(ClassDB.get_inheriters_from_class(cls)).filter(
		func(c: StringName) -> bool: return ClassDB.get_parent_class(c) == cls)
	kids.sort()
	for c: StringName in kids:
		print_tree_of(c, depth + 1)
```

```console
$ godot --headless --no-header --path input --script hierarchy.gd
InputEvent
  InputEventAction
  InputEventFromWindow
    InputEventScreenDrag
    InputEventScreenTouch
    InputEventWithModifiers
      InputEventGesture
        InputEventMagnifyGesture
        InputEventPanGesture
      InputEventKey
      InputEventMouse
        InputEventMouseButton
        InputEventMouseMotion
  InputEventJoypadButton
  InputEventJoypadMotion
  InputEventMIDI
  InputEventShortcut
```

What each class is for, with its most important properties (all names checked against the 4.8 class reference):

| Class | Produced by | Key properties |
|---|---|---|
| `InputEvent` | base class | `device` (int; `DEVICE_ID_EMULATION` = -1 for events Godot synthesizes, `DEVICE_ID_KEYBOARD` = 16, `DEVICE_ID_MOUSE` = 32), `is_pressed()`, `is_echo()`, `is_canceled()`, `is_action*()`, `as_text()`, `is_match()`, `xformed_by()`, `accumulate()` |
| `InputEventFromWindow` | events that belong to a window | `window_id` |
| `InputEventWithModifiers` | keys, mouse, gestures | `alt_pressed`, `shift_pressed`, `ctrl_pressed`, `meta_pressed`, `command_or_control_autoremap`, `get_modifiers_mask()`, `is_command_or_control_pressed()` |
| `InputEventKey` | keyboard | `keycode`, `physical_keycode`, `key_label`, `unicode`, `location`, `pressed`, `echo` |
| `InputEventMouse` | mouse base | `position`, `global_position`, `button_mask` |
| `InputEventMouseButton` | buttons and wheel | `button_index`, `pressed`, `double_click`, `factor`, `canceled` |
| `InputEventMouseMotion` | mouse and pen movement | `relative`, `screen_relative`, `velocity`, `screen_velocity`, `pressure`, `tilt`, `pen_inverted` |
| `InputEventScreenTouch` | finger down/up | `index`, `position`, `pressed`, `double_tap`, `canceled`, `long_press` (new in 4.8) |
| `InputEventScreenDrag` | finger moves | `index`, `position`, `relative`, `screen_relative`, `velocity`, `screen_velocity`, `pressure`, `tilt`, `pen_inverted` |
| `InputEventGesture` | trackpad gestures base | `position` |
| `InputEventMagnifyGesture` | pinch on a trackpad (macOS, some Android) | `factor` |
| `InputEventPanGesture` | two-finger scroll on a trackpad | `delta` |
| `InputEventJoypadButton` | gamepad buttons | `button_index`, `pressed`, `pressure` |
| `InputEventJoypadMotion` | sticks and triggers | `axis`, `axis_value` (-1..1 for sticks, 0..1 for triggers) |
| `InputEventAction` | your code (synthetic) | `action`, `pressed`, `strength`, `event_index` |
| `InputEventShortcut` | sent by the engine for shortcuts | `shortcut` (a `Shortcut` resource) |
| `InputEventMIDI` | MIDI keyboards (after `OS.open_midi_inputs()`) | `channel`, `message`, `pitch`, `velocity`, `instrument`, `pressure`, `controller_number`, `controller_value` |

Useful methods on every event:

- `as_text()` gives a human-readable form (`"Ctrl+S"`, `"Left Mouse Button"`); use it for debug output and for displaying bindings.
- `is_match(other, exact_match = true)` compares the *identity* of two events (same key and modifiers, same button) and ignores the state (pressed or not). The input map uses it.
- `xformed_by(transform)` returns a copy with positions transformed; `CanvasItem.make_input_local(event)` uses it to give you mouse positions in a node's local coordinates.
- `is_action_type()` is `true` for events that can be bound to actions (keys, buttons, axes, `InputEventAction`), `false` for motion events.

Testing the type of an event is done with `is`, after which GDScript narrows the type inside the block:

```gdscript
func _unhandled_input(event: InputEvent) -> void:
	if event is InputEventMouseButton and event.pressed:
		print(event.button_index)        # typed access, autocompletion works
	elif event is InputEventKey and event.keycode == KEY_ESCAPE:
		get_tree().quit()
```

## 4. Actions and the input map

An **action** is a name for something the player can do (`jump`, `move_left`, `pause`), bound to any number of events (Space, the gamepad's A button, a touch-screen button that injects it). Game code asks about actions, never about keys. That gives you three things at once: several devices per action, remappable controls, and readable code.

### Defining actions in the editor

Open **Project → Project Settings → Input Map**. Type a name in *Add New Action* and press **Add**, then click the **+** next to the action to add an event: the dialog listens for a key, mouse button or gamepad input, or lets you pick one from a list. For keys it has a dropdown to choose between **Physical Keycode** (the key's position, recommended for movement), **Keycode** (the letter as the current layout labels it) and **Key Label**; section 8 explains the difference. Each action also has a **deadzone** (default 0.2, more on that below). Enable *Show Built-in Actions* to see and edit the `ui_*` actions that `Control`s use (`ui_accept`, `ui_cancel`, `ui_left`, ... and the new `ui_toggle_fullscreen`).

### The format in `project.godot`

The editor stores actions in the `[input]` section. Each action is a dictionary with a `deadzone` and a list of serialized `InputEvent` objects. You can write it by hand: any property you leave out keeps its default. Version 2 of the project file defines the actions used in the rest of the input sections:

```ini
; file: input/project.godot
config_version=5

[application]

config/name="G11 Input"

[input]

move_left={
"deadzone": 0.2,
"events": [Object(InputEventKey,"device":-1,"physical_keycode":65), Object(InputEventKey,"device":-1,"keycode":4194319), Object(InputEventJoypadMotion,"device":-1,"axis":0,"axis_value":-1.0)]
}
move_right={
"deadzone": 0.2,
"events": [Object(InputEventKey,"device":-1,"physical_keycode":68), Object(InputEventKey,"device":-1,"keycode":4194321), Object(InputEventJoypadMotion,"device":-1,"axis":0,"axis_value":1.0)]
}
move_up={
"deadzone": 0.2,
"events": [Object(InputEventKey,"device":-1,"physical_keycode":87), Object(InputEventJoypadMotion,"device":-1,"axis":1,"axis_value":-1.0)]
}
move_down={
"deadzone": 0.2,
"events": [Object(InputEventKey,"device":-1,"physical_keycode":83), Object(InputEventJoypadMotion,"device":-1,"axis":1,"axis_value":1.0)]
}
jump={
"deadzone": 0.5,
"events": [Object(InputEventKey,"device":-1,"physical_keycode":32), Object(InputEventJoypadButton,"device":-1,"button_index":0)]
}
save={
"deadzone": 0.5,
"events": [Object(InputEventKey,"device":-1,"command_or_control_autoremap":true,"keycode":83)]
}
```

A few details in that file:

- The numbers are `Key` and `JoyAxis` enum values: 65 is `KEY_A`, 32 is `KEY_SPACE`, 4194319 is `KEY_LEFT` (special keys live above `KEY_SPECIAL` = 4194304), axis 0 is `JOY_AXIS_LEFT_X`.
- `"device": -1` means “any device”. An action event with a specific device id only matches events from that device; that is how local multiplayer binds a gamepad per player (section 11).
- `command_or_control_autoremap: true` makes the `save` binding Ctrl+S on Windows/Linux and Cmd+S on macOS.

When the editor writes the file, it serializes *every* property of the event. In 4.8 the text format writes objects with **one property per line**, which makes diffs in version control far more readable. You can see exactly what Godot writes with `ProjectSettings.save_custom()`:

```gdscript
# file: input/dump_action.gd
extends SceneTree

func _initialize() -> void:
	var e := InputEventKey.new()
	e.device = -1
	e.physical_keycode = KEY_SHIFT
	ProjectSettings.set_setting("input/sprint", {"deadzone": 0.2, "events": [e]})
	ProjectSettings.save_custom("user://dump.godot")
	var text := FileAccess.get_file_as_string("user://dump.godot")
	print(text.substr(text.find("sprint={")).strip_edges())
	quit()
```

```console
$ godot --headless --no-header --path input --script dump_action.gd
sprint={
"deadzone": 0.2,
"events": [Object(InputEventKey,
"resource_local_to_scene": false,
"resource_name": "",
"device": -1,
"window_id": 0,
"alt_pressed": false,
"shift_pressed": false,
"ctrl_pressed": false,
"meta_pressed": false,
"pressed": false,
"keycode": 0,
"physical_keycode": 4194325,
"key_label": 0,
"unicode": 0,
"location": 0,
"echo": false,
"script": null
)]
}
```

### Defining and changing actions in code

`InputMap` is the singleton that holds the actions at run time. It is filled from `project.godot` at startup and you can change it freely; changes are **not** saved (section 7 shows how to persist them):

```gdscript
# file: input/inputmap_code.gd
extends SceneTree

func _initialize() -> void:
	InputMap.add_action("interact", 0.3)          # name and deadzone (default 0.2)
	var e := InputEventKey.new()
	e.physical_keycode = KEY_E
	InputMap.action_add_event("interact", e)
	var b := InputEventJoypadButton.new()
	b.button_index = JOY_BUTTON_X
	InputMap.action_add_event("interact", b)
	print("has interact: ", InputMap.has_action("interact"))
	print("deadzone: ", snappedf(InputMap.action_get_deadzone("interact"), 0.01))
	for ev in InputMap.action_get_events("interact"):
		print("  ", ev.as_text())
	print("description of ui_accept: ", InputMap.get_action_description("ui_accept"))
	var probe := InputEventKey.new()
	probe.physical_keycode = KEY_E
	print("E is interact: ", InputMap.event_is_action(probe, "interact"))
	InputMap.action_erase_events("interact")
	print("events after erase: ", InputMap.action_get_events("interact").size())
	InputMap.erase_action("interact")
	print("custom actions in project: ", InputMap.get_actions().filter(
		func(a: StringName) -> bool: return not String(a).begins_with("ui_")))
	quit()
```

```console
$ godot --headless --no-header --path input --script inputmap_code.gd
has interact: true
deadzone: 0.3
  E - Physical
  Joypad Button 2 (Left Action, Sony Square, Xbox X, Nintendo Y)
description of ui_accept: Enter or Kp Enter or Space
E is interact: true
events after erase: 0
custom actions in project: [&"move_left", &"move_right", &"move_up", &"move_down", &"jump", &"save"]
```

`InputMap.load_from_project_settings()` throws away all changes and reloads the actions from the project settings; it is the “reset to defaults” button of a controls menu.

### Pressed, strength and deadzone

An action is not just on or off. Each action has a **strength** between 0 and 1: a key gives 1, a trigger or a stick gives a fraction. The **deadzone** is the strength below which the action counts as not pressed. It exists because analog sticks never rest exactly at zero, and a worn stick may report 0.1 forever.

Above the deadzone, `get_action_strength()` is **rescaled** so that it starts at 0 right after the deadzone and reaches 1 at the end of the travel: `(raw - deadzone) / (1 - deadzone)`. `get_action_raw_strength()` gives the value before rescaling. The next script feeds keyboard and stick events into the actions defined above, and watches both the events and the polled state:

```gdscript
# file: input/actions.gd
extends SceneTree

class Watcher extends Node:
	func _unhandled_input(event: InputEvent) -> void:
		if event.is_action_pressed("jump"):
			print("  event: jump pressed (", event.as_text(), ")")
		elif event.is_action_released("jump"):
			print("  event: jump released")
		elif event.is_action("move_left"):
			print("  event: move_left strength ", snappedf(event.get_action_strength("move_left"), 0.01))

func _initialize() -> void:
	root.add_child(Watcher.new())
	run.call_deferred()

func run() -> void:
	print("== keyboard")
	send(key(KEY_SPACE, true))
	state("jump")
	send(key(KEY_SPACE, false))
	state("jump")
	print("== stick on move_left, deadzone 0.2")
	for v: float in [-0.1, -0.6, -1.0, 0.0]:
		send(stick(JOY_AXIS_LEFT_X, v))
		state("move_left")
	print("== action_press(): polling yes, events no")
	Input.action_press("jump")
	state("jump")
	Input.action_release("jump")
	print("== parse an InputEventAction: polling and events")
	var a := InputEventAction.new()
	a.action = &"jump"
	a.pressed = true
	send(a)
	state("jump")
	quit()

func state(action: StringName) -> void:
	print("  poll: pressed=%s strength=%.2f raw=%.2f" % [Input.is_action_pressed(action),
		Input.get_action_strength(action), Input.get_action_raw_strength(action)])

func send(e: InputEvent) -> void:
	Input.parse_input_event(e)
	Input.flush_buffered_events()

func key(physical: Key, pressed: bool) -> InputEventKey:
	var e := InputEventKey.new()
	e.physical_keycode = physical
	e.keycode = physical
	e.pressed = pressed
	return e

func stick(axis: JoyAxis, value: float) -> InputEventJoypadMotion:
	var e := InputEventJoypadMotion.new()
	e.device = 0
	e.axis = axis
	e.axis_value = value
	return e
```

```console
$ godot --headless --no-header --path input --script actions.gd
== keyboard
  event: jump pressed (Space)
  poll: pressed=true strength=1.00 raw=1.00
  event: jump released
  poll: pressed=false strength=0.00 raw=0.00
== stick on move_left, deadzone 0.2
  event: move_left strength 0.0
  poll: pressed=false strength=0.00 raw=0.10
  event: move_left strength 0.5
  poll: pressed=true strength=0.50 raw=0.60
  event: move_left strength 1.0
  poll: pressed=true strength=1.00 raw=1.00
  event: move_left strength 0.0
  poll: pressed=false strength=0.00 raw=0.00
== action_press(): polling yes, events no
  poll: pressed=true strength=1.00 raw=1.00
== parse an InputEventAction: polling and events
  event: jump pressed (Space - Physical)
  poll: pressed=true strength=1.00 raw=1.00
```

What to notice:

- At -0.1 the stick is inside the deadzone: not pressed, strength 0, but the raw strength is 0.10. At -0.6 the strength is (0.6 - 0.2) / 0.8 = 0.50.
- The event for -0.1 still arrived in `_unhandled_input`: the deadzone filters the *action state*, not the event stream. `event.get_action_strength()` already applies it.
- `Input.action_press()` changes only the polled state; `_input` and friends never see it. It is the tool for virtual buttons and for tests of code that polls.
- Parsing an `InputEventAction` goes through the whole pipeline, so both event handlers and polling see it. Its `as_text()` prints the first event bound to the action (`Space - Physical`), not the action name.

### `exact_match` and modifiers

Every action query has an `exact_match` parameter (default `false`). With `false`, extra modifiers are ignored: Shift+Space still counts as `jump`, which is what you want when the player sprints with Shift and jumps with Space. With `true`, the modifiers must match exactly: use it when Ctrl+S (`save`) and S (`move_down`) must not trigger each other.

### Axes and vectors

For movement, do not read four actions and subtract by hand. `Input.get_axis(negative, positive)` returns `strength(positive) - strength(negative)` in -1..1. `Input.get_vector(neg_x, pos_x, neg_y, pos_y, deadzone = -1)` returns a `Vector2` with a **circular deadzone** and length clamped to 1, so diagonal movement is not faster than straight movement. Its deadzone defaults to the average of the four actions' deadzones.

```gdscript
# file: input/vector.gd
extends SceneTree

func _initialize() -> void:
	run.call_deferred()

func run() -> void:
	print("keys D+S: ", Input.get_vector("move_left", "move_right", "move_up", "move_down"))
	press(KEY_D)
	press(KEY_S)
	var v := Input.get_vector("move_left", "move_right", "move_up", "move_down")
	print("keys D+S: %s length %.3f" % [v, v.length()])
	var manual := Vector2(Input.get_axis("move_left", "move_right"), Input.get_axis("move_up", "move_down"))
	print("two get_axis calls: %s length %.3f" % [manual, manual.length()])
	release(KEY_D)
	release(KEY_S)
	for p: Vector2 in [Vector2(0.15, 0.15), Vector2(0.5, 0.0), Vector2(0.9, 0.9)]:
		stick(p)
		var g := Input.get_vector("move_left", "move_right", "move_up", "move_down")
		print("stick %s -> (%.2f, %.2f)" % [p, g.x, g.y])
	quit()

func press(k: Key) -> void:
	_key(k, true)

func release(k: Key) -> void:
	_key(k, false)

func _key(k: Key, pressed: bool) -> void:
	var e := InputEventKey.new()
	e.physical_keycode = k
	e.pressed = pressed
	Input.parse_input_event(e)
	Input.flush_buffered_events()

func stick(p: Vector2) -> void:
	for axis: JoyAxis in [JOY_AXIS_LEFT_X, JOY_AXIS_LEFT_Y]:
		var e := InputEventJoypadMotion.new()
		e.device = 0
		e.axis = axis
		e.axis_value = p.x if axis == JOY_AXIS_LEFT_X else p.y
		Input.parse_input_event(e)
	Input.flush_buffered_events()
```

```console
$ godot --headless --no-header --path input --script vector.gd
keys D+S: (0.0, 0.0)
keys D+S: (0.707107, 0.707107) length 1.000
two get_axis calls: (1.0, 1.0) length 1.414
stick (0.15, 0.15) -> (0.01, 0.01)
stick (0.5, 0.0) -> (0.38, 0.00)
stick (0.9, 0.9) -> (0.71, 0.71)
```

The stick at (0.15, 0.15) has length 0.21, just past the 0.2 circular deadzone, so it gives a tiny vector instead of a jump to (0.19, 0.19). Two `get_axis` calls gave a diagonal of length 1.414: a player who walks diagonally would be 41 % faster. A stick pushed to the corner (0.9, 0.9) is clamped to length 1.

### Built-in `ui_*` actions

Godot ships about 40 `ui_*` actions (`ui_accept`, `ui_cancel`, `ui_left`, `ui_focus_next`, `ui_text_*`, `ui_toggle_fullscreen`...). `Control`s use them for keyboard and gamepad navigation, so you can edit their events but not remove them. Prefer your own actions for gameplay: if you bind gameplay to `ui_accept`, pressing Enter on a menu button will also jump.

## 5. Polling with the Input singleton

The `Input` singleton keeps the global input state. It is updated when events are *parsed*, before they reach any node, so **`set_input_as_handled()` does not affect polling**: a key consumed by a `LineEdit` still reads as pressed through `Input.is_key_pressed()`. If your character walks while the player types in a chat box, check whether a text field has focus (`get_viewport().gui_get_focus_owner()`), or use event-based input for that action.

The polling API, grouped:

| Question | Method |
|---|---|
| Is the action held? Was it pressed or released this frame? | `is_action_pressed(a, exact_match)`, `is_action_just_pressed(a, exact_match)`, `is_action_just_released(a, exact_match)` |
| Was it pressed by this exact event? (useful inside `_input`) | `is_action_just_pressed_by_event(a, event, exact_match)`, `is_action_just_released_by_event(...)` |
| How much? | `get_action_strength(a)`, `get_action_raw_strength(a)`, `get_axis(neg, pos)`, `get_vector(nx, px, ny, py, deadzone)` |
| Raw keys (avoid for gameplay) | `is_key_pressed(keycode)`, `is_physical_key_pressed(keycode)`, `is_key_label_pressed(keycode)` |
| Mouse | `is_mouse_button_pressed(button)`, `get_mouse_button_mask()`, `get_last_mouse_velocity()`, `get_last_mouse_screen_velocity()` |
| Anything at all? (“press any key”) | `is_anything_pressed()` |
| Simulate | `action_press(a, strength)`, `action_release(a)`, `parse_input_event(e)` |

### `just_pressed` and frames

`is_action_just_pressed()` is `true` during the frame in which the press happened. Godot tracks this **separately for process frames and physics ticks**, so calling it from `_process` and from `_physics_process` both work, each exactly once per press. And a press and a release that both happen between two frames (a very fast tap on a low-fps machine) are not lost: `just_pressed` and `just_released` are both `true` on the next frame (this was fixed during the 4.x series). The old behavior, which lost such taps, is still available with `input_devices/compatibility/legacy_just_pressed_behavior`.

```gdscript
# file: input/frames.gd
extends SceneTree

class Poller extends Node:
	func _process(_delta: float) -> void:
		if Input.is_action_just_pressed("jump"):
			print("  _process          frame %d: just_pressed" % Engine.get_process_frames())

	func _physics_process(_delta: float) -> void:
		if Input.is_action_just_pressed("jump"):
			print("  _physics_process  tick  %d: just_pressed" % Engine.get_physics_frames())
		if Input.is_action_just_released("jump"):
			print("  _physics_process  tick  %d: just_released" % Engine.get_physics_frames())

func _initialize() -> void:
	root.add_child(Poller.new())
	run.call_deferred()

func run() -> void:
	print("a tap: press and release before the next frame")
	Input.action_press("jump")
	Input.action_release("jump")
	for i in 3:
		await physics_frame
	print("exact_match with Shift+Space:")
	var shift_space := InputEventKey.new()
	shift_space.physical_keycode = KEY_SPACE
	shift_space.shift_pressed = true
	shift_space.pressed = true
	Input.parse_input_event(shift_space)
	Input.flush_buffered_events()
	print("  jump? ", Input.is_action_pressed("jump"), "   exact jump? ", Input.is_action_pressed("jump", true))
	quit()
```

```console
$ godot --headless --no-header --fixed-fps 60 --path input --script frames.gd
a tap: press and release before the next frame
  _process          frame 0: just_pressed
  _physics_process  tick  2: just_pressed
  _physics_process  tick  2: just_released
exact_match with Shift+Space:
  jump? true   exact jump? false
  _process          frame 3: just_pressed
```

The tap was seen once by `_process` and once by `_physics_process`, and in the physics tick it is both “just pressed” and “just released”. A jump written as `if Input.is_action_just_pressed("jump")` in `_physics_process` therefore never misses a tap. (The last `_process` line comes from the Shift+Space press, which also counts as `jump` without `exact_match`.)

### Events or polling?

Both are fine for actions; the choice is about *when* you want to know:

- In `_physics_process`, poll: movement must be computed every tick anyway, and `is_action_just_pressed` is tick-accurate.
- For one-shot actions, `_unhandled_input` with `event.is_action_pressed("x")` respects the GUI (clicks on buttons do not leak) and runs even when no frame logic is active.
- `event.is_action_pressed(action, allow_echo = false)` ignores key repeat (echo) events unless you pass `allow_echo = true`. A menu cursor that should auto-repeat when the key is held wants `true`.

## 6. Game-feel input: buffering and coyote time

“Input buffering” has two meanings. Section 2 covered the engine's event buffer. The other meaning is a **game-design** technique: remember a press for a short time so that it still counts if it came slightly too early. Two classic platformer tricks:

- **Jump buffer**: the player presses jump a few frames *before* landing. Without a buffer the press is lost and the game feels unresponsive. With a buffer, the jump happens on landing.
- **Coyote time**: the player presses jump a few frames *after* walking off a ledge (like the cartoon coyote who runs off a cliff). Without it, the press is ignored because the character is no longer on the floor.

Both are timers counted in physics ticks. The example simulates a character with a scripted sequence of presses, so the result is deterministic; in a real game the same `_physics_process` code drives a `CharacterBody2D` ([guide 06](06-physics.md)).

```gdscript
# file: input/jump_buffer.gd
extends SceneTree
## Four scripted scenarios, each run with the tricks off and on.
## The floor is scripted too: we only care about the timing of the press.

const BUFFER_TICKS := 6   # 0.1 s at 60 ticks/s
const COYOTE_TICKS := 6

class Jumper extends Node:
	var use_tricks := true
	var on_floor := false
	var land_at := -1        # tick (relative) at which we touch the floor
	var ledge_at := -1       # tick (relative) at which we walk off a ledge
	var start := 0
	var buffer_left := 0
	var coyote_left := 0
	var jumped := ""

	func _physics_process(_delta: float) -> void:
		var t := Engine.get_physics_frames() - start
		if t == land_at:
			on_floor = true
		if t == ledge_at:
			on_floor = false
			coyote_left = COYOTE_TICKS if use_tricks else 0
		if Input.is_action_just_pressed("jump"):
			buffer_left = BUFFER_TICKS if use_tricks else 1
		if buffer_left > 0 and jumped.is_empty() and (on_floor or coyote_left > 0):
			jumped = "JUMP at tick %d%s" % [t, "" if on_floor else " (coyote time)"]
		buffer_left = maxi(buffer_left - 1, 0)
		coyote_left = maxi(coyote_left - 1, 0)

func _initialize() -> void:
	run.call_deferred()

func run() -> void:
	for scenario: String in ["early", "late"]:
		for tricks: bool in [false, true]:
			var j := Jumper.new()
			j.use_tricks = tricks
			j.start = Engine.get_physics_frames()
			if scenario == "early":    # falling, lands at tick 8
				j.land_at = 8
			else:                      # standing, walks off at tick 3
				j.on_floor = true
				j.ledge_at = 3
			root.add_child(j)
			while Engine.get_physics_frames() - j.start < 5:
				await physics_frame
			Input.action_press("jump")
			Input.action_release("jump")
			while Engine.get_physics_frames() - j.start < 20:
				await physics_frame
			print("%-5s press, tricks %-3s -> %s" % [scenario, "on" if tricks else "off",
				j.jumped if j.jumped else "press lost, no jump"])
			j.free()
	quit()
```

```console
$ godot --headless --no-header --fixed-fps 60 --path input --script jump_buffer.gd
early press, tricks off -> press lost, no jump
early press, tricks on  -> JUMP at tick 8
late  press, tricks off -> press lost, no jump
late  press, tricks on  -> JUMP at tick 6 (coyote time)
```

With the tricks off, both presses are lost: the press reaches the game in tick 6, two ticks before the landing in the first scenario and three ticks after leaving the ledge in the second. With the tricks on, the early press is remembered and fires on the landing tick, and the late press still jumps because the coyote timer was running. Typical values are 0.08–0.15 s for both. Many games also add a **jump cut** (releasing jump early reduces `vy`), using `is_action_just_released`.

## 7. Remapping controls at runtime and saving them

A controls menu needs four pieces: show the current bindings, listen for a new event, replace the binding (and resolve conflicts), and save/load the result. The `InputMap` does the work at run time; saving is up to you. Because `InputEvent` is a `Resource`, a `ConfigFile` can store events directly, in the same text format `project.godot` uses.

The module below is written as a script you would register as an **autoload** (Project Settings → Globals → Autoload) named `Keybinds`, so that the saved bindings are loaded before any scene runs:

```gdscript
# file: input/keybinds.gd
extends Node
## Remappable controls, saved to user://keybinds.cfg.

const PATH := "user://keybinds.cfg"
const REMAPPABLE: Array[StringName] = [&"move_left", &"move_right", &"move_up", &"move_down", &"jump"]

signal binding_changed(action: StringName)

func _ready() -> void:
	load_bindings()

## Replaces the keyboard (or gamepad) binding of `action` with `event`.
## Keyboard and gamepad bindings are kept separately, so remapping a key
## does not remove the gamepad button. Returns the action that lost the event, if any.
func rebind(action: StringName, event: InputEvent) -> StringName:
	var stolen_from := &""
	for other in REMAPPABLE:
		if other != action and InputMap.action_has_event(other, event):
			InputMap.action_erase_event(other, event)
			stolen_from = other
	for old in InputMap.action_get_events(action):
		if _same_device_kind(old, event):
			InputMap.action_erase_event(action, old)
	InputMap.action_add_event(action, event)
	binding_changed.emit(action)
	return stolen_from

func save_bindings() -> void:
	var cfg := ConfigFile.new()
	for action in REMAPPABLE:
		cfg.set_value("bindings", action, InputMap.action_get_events(action))
	cfg.save(PATH)

func load_bindings() -> void:
	var cfg := ConfigFile.new()
	if cfg.load(PATH) != OK:
		return                      # first run: keep project defaults
	for action in REMAPPABLE:
		if not cfg.has_section_key("bindings", action):
			continue                # an action added in a later version of the game
		InputMap.action_erase_events(action)
		for e: InputEvent in cfg.get_value("bindings", action):
			InputMap.action_add_event(action, e)

func reset_to_defaults() -> void:
	InputMap.load_from_project_settings()
	DirAccess.remove_absolute(PATH)

func describe(action: StringName) -> String:
	var parts: PackedStringArray = []
	for e in InputMap.action_get_events(action):
		parts.append(e.as_text())
	return ", ".join(parts)

func _same_device_kind(a: InputEvent, b: InputEvent) -> bool:
	var a_pad := a is InputEventJoypadButton or a is InputEventJoypadMotion
	var b_pad := b is InputEventJoypadButton or b is InputEventJoypadMotion
	return a_pad == b_pad
```

The “press a key…” part of the menu is a node that captures the next suitable event in `_input` (before the GUI, so the menu's own buttons do not react to the key) and consumes it:

```gdscript
# file: input/rebind_listener.gd
extends Node
## Waits for the next key or gamepad button and reports it.

signal captured(event: InputEvent)

func _ready() -> void:
	set_process_input(false)

func listen() -> void:
	set_process_input(true)

func _input(event: InputEvent) -> void:
	var ok: bool = (event is InputEventKey and event.pressed and not event.echo) \
		or (event is InputEventJoypadButton and event.pressed) \
		or (event is InputEventJoypadMotion and absf(event.axis_value) > 0.5)
	if not ok:
		return
	get_viewport().set_input_as_handled()
	set_process_input(false)
	if event is InputEventKey and event.keycode == KEY_ESCAPE:
		captured.emit(null)          # Escape cancels
		return
	var clean: InputEvent = event.duplicate()
	clean.device = -1                # bind for any device
	if clean is InputEventKey:
		clean.pressed = false
	if clean is InputEventJoypadMotion:
		clean.axis_value = signf(clean.axis_value)
	captured.emit(clean)
```

Two details in the listener matter. The captured event is **cleaned**: the stored binding must not remember `pressed = true` or the exact stick deflection 0.73. And `device` is set to -1 so the binding works on any keyboard or pad. The test drives a full session: remap `jump` to E, steal D from `move_right` for `move_left`, save, “restart” by reloading the project defaults, and load:

```gdscript
# file: input/remap_test.gd
extends SceneTree

const Keybinds := preload("res://keybinds.gd")
const Listener := preload("res://rebind_listener.gd")

var binds: Keybinds
var listener: Listener

func _initialize() -> void:
	DirAccess.remove_absolute(ProjectSettings.globalize_path(Keybinds.PATH))
	binds = Keybinds.new()
	listener = Listener.new()
	root.add_child(binds)
	root.add_child(listener)
	run.call_deferred()

func run() -> void:
	show_bindings("defaults")
	await rebind_with_key(&"jump", KEY_E)
	await rebind_with_key(&"move_left", KEY_D)
	show_bindings("after remapping")
	binds.save_bindings()
	print("--- ", Keybinds.PATH, " (first lines)")
	var text := FileAccess.get_file_as_string(Keybinds.PATH)
	for line in text.split("\n").slice(0, 6):
		print(line)
	InputMap.load_from_project_settings()
	show_bindings("after restart, before loading")
	binds.load_bindings()
	show_bindings("after load_bindings()")
	quit()

func rebind_with_key(action: StringName, physical: Key) -> void:
	print("> remap %s: press a key..." % action)
	listener.listen()
	var e := InputEventKey.new()
	e.physical_keycode = physical
	e.pressed = true
	Input.parse_input_event.call_deferred(e)
	var got: InputEvent = await listener.captured
	var lost := binds.rebind(action, got)
	print("  %s is now %s%s" % [action, got.as_text(),
		"" if lost.is_empty() else " (removed from %s)" % lost])

func show_bindings(title: String) -> void:
	print("[", title, "]")
	for a in [&"jump", &"move_left", &"move_right"]:
		print("  %-10s %s" % [a, binds.describe(a)])
```

```console
$ godot --headless --no-header --path input --script remap_test.gd
[defaults]
  jump       Space - Physical, Joypad Button 0 (Bottom Action, Sony Cross, Xbox A, Nintendo B)
  move_left  A - Physical, Left, Joypad Motion on Axis 0 (Left Stick X-Axis, Joystick 0 X-Axis) with Value -1.00
  move_right D - Physical, Right, Joypad Motion on Axis 0 (Left Stick X-Axis, Joystick 0 X-Axis) with Value 1.00
> remap jump: press a key...
  jump is now E - Physical
> remap move_left: press a key...
  move_left is now D - Physical (removed from move_right)
[after remapping]
  jump       Joypad Button 0 (Bottom Action, Sony Cross, Xbox A, Nintendo B), E - Physical
  move_left  Joypad Motion on Axis 0 (Left Stick X-Axis, Joystick 0 X-Axis) with Value -1.00, D - Physical
  move_right Right, Joypad Motion on Axis 0 (Left Stick X-Axis, Joystick 0 X-Axis) with Value 1.00
--- user://keybinds.cfg (first lines)
[bindings]

move_left=Array[InputEvent]([Object(InputEventJoypadMotion,
"resource_local_to_scene": false,
"resource_name": "",
"device": -1,
[after restart, before loading]
  jump       Space - Physical, Joypad Button 0 (Bottom Action, Sony Cross, Xbox A, Nintendo B)
  move_left  A - Physical, Left, Joypad Motion on Axis 0 (Left Stick X-Axis, Joystick 0 X-Axis) with Value -1.00
  move_right D - Physical, Right, Joypad Motion on Axis 0 (Left Stick X-Axis, Joystick 0 X-Axis) with Value 1.00
[after load_bindings()]
  jump       Joypad Button 0 (Bottom Action, Sony Cross, Xbox A, Nintendo B), E - Physical
  move_left  Joypad Motion on Axis 0 (Left Stick X-Axis, Joystick 0 X-Axis) with Value -1.00, D - Physical
  move_right Right, Joypad Motion on Axis 0 (Left Stick X-Axis, Joystick 0 X-Axis) with Value 1.00
```

Points worth copying into your own controls menu:

- **One keyboard binding per action** in this design: `rebind()` replaces *all* keyboard events of the action, which is why `move_left` lost both A and the Left arrow but kept the stick. If you want primary and secondary keys, store a slot index with each binding.
- **Conflicts**: decide on a policy. Here a key moves to the new action and the old action loses it (D was removed from `move_right`, which now only has the arrow key and the stick). Other games refuse the binding, or swap the two.
- **Save only what the player changed** (here: the remappable actions). Do not overwrite the whole `[input]` section of `project.godot`: it is read-only in exported games anyway.
- **Versioning**: when a game update adds an action, old save files do not contain it; `load_bindings()` keeps the project default for missing keys.
- **Display**: `as_text()` is fine for debugging, but a polished menu shows `key_label`-based names or icons (`OS.get_keycode_string(DisplayServer.keyboard_get_label_from_physical(physical_keycode))`, section 8) so an AZERTY player sees “Z” for the key in the W position.

## 8. Keyboard

### Three ways to name a key

An `InputEventKey` carries three key codes, because “which key” has three different answers on a non-US keyboard. Take a French AZERTY keyboard, where the letters Q and A are swapped compared with QWERTY, and the player presses the key **in the top-left letter position** (the one labeled Q on a US keyboard, A on a French one):

| Property | Meaning | Value in that example | Use it for |
|---|---|---|---|
| `physical_keycode` | The key's **position**, named after the US QWERTY layout | `KEY_Q` | movement and any binding where position matters (WASD) |
| `keycode` | The key **as the current layout maps it**, ignoring Shift | `KEY_A` | shortcuts that are mnemonic (Ctrl+S “save”, I for inventory) |
| `key_label` | What is **printed on the key cap** for the current layout | `KEY_A` | showing the key to the player |
| `unicode` | The **character typed**, with Shift, AltGr and dead keys applied | `97` (“a”) | text; never for bindings |

`keycode` and `key_label` differ on layouts whose keys carry non-Latin letters. On a Russian keyboard the key in the Q position shows Й: its `key_label` is Й, while its `keycode` is the *Latin* letter of that key, Q, so that Ctrl+C and Ctrl+S still work there. In practice: **bind movement with physical keycodes, bind mnemonic shortcuts with keycodes, display bindings with labels**. The input map dialog in the editor shows which kind each binding is (`A - Physical` versus `A`).

The next script builds the event a French keyboard would send for that key and inspects it. It also shows the other key properties: `location` (left or right Shift, Ctrl, Alt...), modifiers, `echo` (key repeat), and the helper methods:

```gdscript
# file: input/keyboard.gd
extends SceneTree

func _initialize() -> void:
	# What the OS sends on an AZERTY keyboard for the key in QWERTY's "Q" position:
	var e := InputEventKey.new()
	e.physical_keycode = KEY_Q
	e.keycode = KEY_A
	e.key_label = KEY_A
	e.unicode = "a".unicode_at(0)
	e.pressed = true
	print("as_text():                 ", e.as_text())
	print("as_text_physical_keycode():", e.as_text_physical_keycode())
	print("as_text_keycode():         ", e.as_text_keycode())
	print("as_text_key_label():       ", e.as_text_key_label())
	print("char typed:                ", String.chr(e.unicode))

	# Modifiers are flags on the event, and also bits in a "keycode with modifiers".
	var save := InputEventKey.new()
	save.keycode = KEY_S
	save.ctrl_pressed = true
	save.shift_pressed = true
	print("Ctrl+Shift+S as_text:      ", save.as_text())
	var combo := save.get_keycode_with_modifiers()
	print("with modifiers:            ", combo, " == KEY_S|KEY_MASK_CTRL|KEY_MASK_SHIFT: ",
		combo == (KEY_S | KEY_MASK_CTRL | KEY_MASK_SHIFT))
	print("OS.get_keycode_string():   ", OS.get_keycode_string(combo))
	print("OS.find_keycode_from_string(\"Escape\"): ", OS.find_keycode_from_string("Escape") == KEY_ESCAPE)

	# Left and right modifier keys share a keycode; `location` tells them apart.
	var rshift := InputEventKey.new()
	rshift.keycode = KEY_SHIFT
	rshift.location = KEY_LOCATION_RIGHT
	print("right shift:               ", rshift.as_text(), " / ", rshift.as_text_location())

	# Echo: holding a key makes the OS repeat it.
	var repeat := e.duplicate()
	repeat.echo = true
	InputMap.add_action("letter_a")
	var bind := InputEventKey.new()
	bind.keycode = KEY_A
	InputMap.action_add_event("letter_a", bind)
	print("repeat counts as pressed?  ", repeat.is_action_pressed("letter_a"),
		" / with allow_echo: ", repeat.is_action_pressed("letter_a", true))

	# Command on macOS, Control elsewhere:
	var cmd := InputEventKey.new()
	cmd.keycode = KEY_Z
	cmd.command_or_control_autoremap = true
	print("autoremap Ctrl/Cmd+Z:      ", cmd.as_text(), " ctrl_pressed=", cmd.ctrl_pressed)
	quit()
```

```console
$ godot --headless --no-header --path input --script keyboard.gd
as_text():                 A
as_text_physical_keycode():Q
as_text_keycode():         A
as_text_key_label():       A
char typed:                a
Ctrl+Shift+S as_text:      Ctrl+Shift+S
with modifiers:            301989971 == KEY_S|KEY_MASK_CTRL|KEY_MASK_SHIFT: true
OS.get_keycode_string():   Ctrl+Shift+S
OS.find_keycode_from_string("Escape"): true
right shift:               Shift / right
repeat counts as pressed?  false / with allow_echo: true
autoremap Ctrl/Cmd+Z:      Ctrl+Z ctrl_pressed=true
```

`command_or_control_autoremap` set `ctrl_pressed` because this machine runs Linux; on macOS the same event would set `meta_pressed` (the Command key).

### Asking the OS about the layout

`DisplayServer` can translate a physical key into the current layout, which is how you show “Z” for the forward key to an AZERTY player while the binding stays physical. Those functions need a real display server: headless, they print `ERROR: Not supported by this display server.` and return the input unchanged. With a window (here an X11 server with a US layout; on your machine the output shows your layout):

```gdscript
# file: input/layout.gd
extends SceneTree

func _initialize() -> void:
	var count := DisplayServer.keyboard_get_layout_count()
	var current := DisplayServer.keyboard_get_current_layout()
	print("layouts: ", count, ", current: ", DisplayServer.keyboard_get_layout_name(current),
		" (", DisplayServer.keyboard_get_layout_language(current), ")")
	for physical: Key in [KEY_W, KEY_A, KEY_S, KEY_D, KEY_Q, KEY_Z]:
		var label := DisplayServer.keyboard_get_label_from_physical(physical)
		print("  key in the %s position is labeled %s" % [OS.get_keycode_string(physical), OS.get_keycode_string(label)])
	quit()
```

```console
$ godot --no-header --path input --script layout.gd
layouts: 1, current: English (US) (us)
  key in the W position is labeled W
  key in the A position is labeled A
  key in the S position is labeled S
  key in the D position is labeled D
  key in the Q position is labeled Q
  key in the Z position is labeled Z
```

On an AZERTY layout the W and A positions print `Z` and `Q`. `Input.is_key_pressed(KEY_A)`, `Input.is_physical_key_pressed(KEY_A)` and `Input.is_key_label_pressed(KEY_A)` are the polling equivalents of the three properties.

### Keyboard pitfalls

- **Ghosting**: cheap keyboards cannot report some combinations of three or more keys (for example two arrows plus Space). The class reference warns that `is_action_just_pressed` may then return `false` although a key is pressed. Avoid requiring three-key chords for important actions.
- **Text versus keys**: never build text from `keycode`; use `unicode` (or a `LineEdit`). `unicode` already applies Shift, AltGr, dead keys and the layout.
- **Bindings set one code only**: an event stored in the input map should have only one of `keycode`, `physical_keycode` or `unicode` set. When events are compared, `keycode` is checked first, then `physical_keycode`, then `unicode`.
- **IME and virtual keyboards** send `unicode` press events without a matching release event.
- **Echo events** arrive while a key is held. `is_action_pressed()` on an event ignores them by default; `event.is_echo()` tells you directly.

## 9. Mouse

### Buttons, wheel and motion

The mouse produces `InputEventMouseButton` (buttons *and* wheel steps) and `InputEventMouseMotion`. The wheel is reported as buttons `MOUSE_BUTTON_WHEEL_UP`/`DOWN`/`LEFT`/`RIGHT`, each step as a press immediately followed by a release; `factor` holds the amount for high-precision touchpads and mice (1.0 for one classic notch). Motion events carry:

- `position`: in the viewport's coordinates (after stretch/scaling); `global_position` is the same for the root viewport.
- `relative`: movement since the last motion event, in viewport coordinates; `screen_relative`: the same in screen pixels, *unscaled*. Use `screen_relative` for camera look, so that the sensitivity does not change with the window size or stretch mode (it was added in 4.3; before that people used `relative`).
- `velocity` / `screen_velocity`: pixels per second, computed by the engine.
- `button_mask`: which buttons are held during the motion (a drag).
- `pressure`, `tilt`, `pen_inverted`: pen tablets.

Positions are in the coordinate system of the viewport. A `Node2D` that is moved, rotated or scaled (or a `Camera2D`) needs the position converted: `get_global_mouse_position()` and `get_local_mouse_position()` on any `CanvasItem`, or `make_input_local(event)` for a whole event.

```gdscript
# file: input/mouse.gd
extends SceneTree

class Board extends Node2D:
	func _unhandled_input(event: InputEvent) -> void:
		if event is InputEventMouseButton:
			var b := event as InputEventMouseButton
			var what := "pressed" if b.pressed else "released"
			if b.button_index in [MOUSE_BUTTON_WHEEL_UP, MOUSE_BUTTON_WHEEL_DOWN]:
				print("  wheel %s %s factor=%.1f" % [
					"up" if b.button_index == MOUSE_BUTTON_WHEEL_UP else "down", what, b.factor])
				return
			var local := make_input_local(event) as InputEventMouseButton
			print("  button %d %s%s at viewport %s = board %s" % [b.button_index, what,
				" (double click)" if b.double_click else "", b.position, local.position])
		elif event is InputEventMouseMotion:
			var m := event as InputEventMouseMotion
			print("  motion to %s relative %s dragging-left=%s" % [m.position, m.relative,
				m.button_mask & MOUSE_BUTTON_MASK_LEFT != 0])

func _initialize() -> void:
	var board := Board.new()
	board.position = Vector2(100, 50)   # the board is moved and scaled
	board.scale = Vector2(2, 2)
	root.add_child(board)
	run.call_deferred()

func run() -> void:
	send(button(MOUSE_BUTTON_LEFT, true, Vector2(140, 90)))
	send(motion(Vector2(160, 90), Vector2(20, 0), MOUSE_BUTTON_MASK_LEFT))
	send(button(MOUSE_BUTTON_LEFT, false, Vector2(160, 90)))
	var dbl := button(MOUSE_BUTTON_LEFT, true, Vector2(160, 90))
	dbl.double_click = true
	send(dbl)
	send(button(MOUSE_BUTTON_WHEEL_UP, true, Vector2(160, 90)))
	send(button(MOUSE_BUTTON_WHEEL_UP, false, Vector2(160, 90)))
	print("polled: left held? ", Input.is_mouse_button_pressed(MOUSE_BUTTON_LEFT),
		" mask=", Input.get_mouse_button_mask())
	quit()

func send(e: InputEvent) -> void:
	Input.parse_input_event(e)
	Input.flush_buffered_events()

func button(index: MouseButton, pressed: bool, pos: Vector2) -> InputEventMouseButton:
	var e := InputEventMouseButton.new()
	e.button_index = index
	e.pressed = pressed
	e.position = pos
	e.global_position = pos
	if pressed and index == MOUSE_BUTTON_LEFT:
		e.button_mask = MOUSE_BUTTON_MASK_LEFT
	return e

func motion(pos: Vector2, rel: Vector2, mask: int) -> InputEventMouseMotion:
	var e := InputEventMouseMotion.new()
	e.position = pos
	e.global_position = pos
	e.relative = rel
	e.button_mask = mask
	return e
```

```console
$ godot --headless --no-header --path input --script mouse.gd
  button 1 pressed at viewport (140.0, 90.0) = board (20.0, 20.0)
  motion to (160.0, 90.0) relative (20.0, 0.0) dragging-left=true
  button 1 released at viewport (160.0, 90.0) = board (30.0, 20.0)
  button 1 pressed (double click) at viewport (160.0, 90.0) = board (30.0, 20.0)
  wheel up pressed factor=1.0
  wheel up released factor=1.0
polled: left held? true mask=1
```

The click at viewport (140, 90) is at (20, 20) on the board: subtract the board's position (100, 50), divide by its scale 2. A double click arrives as a *second press* with `double_click = true`, after the normal press/release pair, so a handler that opens something on single click must be ready for that.

### Mouse modes, warping and cursors

`Input.mouse_mode` controls the system cursor:

| Mode | Cursor | Use |
|---|---|---|
| `MOUSE_MODE_VISIBLE` | normal | menus, strategy games |
| `MOUSE_MODE_HIDDEN` | hidden over the window, free to leave | custom-drawn cursor |
| `MOUSE_MODE_CAPTURED` | hidden and locked to the window centre; only `relative` motion | first-person camera |
| `MOUSE_MODE_CONFINED` | visible, cannot leave the window | RTS edge scrolling |
| `MOUSE_MODE_CONFINED_HIDDEN` | hidden, cannot leave the window | custom cursor that must stay inside |

`Input.warp_mouse(position)` (or `Viewport.warp_mouse`) moves the cursor; it works on Windows, macOS and Linux only. `Input.set_custom_mouse_cursor(image, shape, hotspot)` replaces the system cursor for one `CursorShape` (arrow, I-beam, pointing hand, ...) with a `Texture2D` or `Image` up to 256×256 (128×128 or less recommended); `Control.mouse_default_cursor_shape` chooses which shape a control shows on hover. Project Settings → Display → Mouse Cursor sets a custom image without code. All of this needs a real window, so this example runs with a display:

```gdscript
# file: input/mouse_modes.gd
extends SceneTree

func _initialize() -> void:
	run.call_deferred()

func run() -> void:
	await process_frame
	var names := ["VISIBLE", "HIDDEN", "CAPTURED", "CONFINED", "CONFINED_HIDDEN"]
	for mode: Input.MouseMode in [Input.MOUSE_MODE_CAPTURED, Input.MOUSE_MODE_CONFINED, Input.MOUSE_MODE_VISIBLE]:
		Input.mouse_mode = mode
		await process_frame
		print("mouse_mode is now ", names[Input.mouse_mode])
	root.warp_mouse(Vector2(200, 150))
	await process_frame
	print("after warp_mouse: ", root.get_mouse_position())
	var img := Image.create(16, 16, false, Image.FORMAT_RGBA8)
	img.fill(Color.RED)
	Input.set_custom_mouse_cursor(img, Input.CURSOR_ARROW, Vector2(8, 8))
	print("custom cursor support: ", DisplayServer.has_feature(DisplayServer.FEATURE_CUSTOM_CURSOR_SHAPE))
	Input.set_custom_mouse_cursor(null)   # back to the system cursor
	quit()
```

```console
$ godot --no-header --path input --script mouse_modes.gd
mouse_mode is now CAPTURED
mouse_mode is now CONFINED
mouse_mode is now VISIBLE
after warp_mouse: (200.0, 150.0)
custom cursor support: true
```

In `MOUSE_MODE_CAPTURED`, a first-person camera uses only `screen_relative`:

```gdscript
const SENSITIVITY := 0.002  # radians per pixel

func _unhandled_input(event: InputEvent) -> void:
	if event is InputEventMouseMotion and Input.mouse_mode == Input.MOUSE_MODE_CAPTURED:
		rotate_y(-event.screen_relative.x * SENSITIVITY)
		$Camera3D.rotate_x(-event.screen_relative.y * SENSITIVITY)
		$Camera3D.rotation.x = clampf($Camera3D.rotation.x, -1.4, 1.4)
	elif event.is_action_pressed("ui_cancel"):
		Input.mouse_mode = Input.MOUSE_MODE_VISIBLE
	elif event is InputEventMouseButton and event.pressed:
		Input.mouse_mode = Input.MOUSE_MODE_CAPTURED
```

Browsers only allow capturing the mouse in response to a click (the web export enforces that), which is why the capture above happens on a click and not in `_ready()`.

## 10. Touch and gestures

A touch screen produces `InputEventScreenTouch` when a finger goes down or up and `InputEventScreenDrag` when it moves. Every finger has an `index` (0 for the first finger, 1 for the second, ...), so multi-touch code keeps a dictionary from index to position.

Two project settings bridge mouse and touch (Project Settings → Input Devices → Pointing):

- `emulate_mouse_from_touch` (default **on**): the first finger also produces mouse events, so a game written for the mouse works on phones. Buttons and other `Control`s rely on this.
- `emulate_touch_from_mouse` (default off): the mouse produces touch events, so you can test touch code on a desktop. Both are also properties of `Input`.

Touch events from Android and iOS have extra flags: `double_tap`, `canceled` (the OS took over the touch, for example for a system gesture; treat it as “abort”, not as a release), and **new in 4.8, `long_press`**: `true` on a touch event the OS recognized as a long press. It replaces the old Android-only setting `input_devices/pointing/android/enable_long_press_as_right_click`, which is now deprecated.

Trackpads (and Android when `input_devices/pointing/android/enable_pan_and_scale_gestures` is on) produce *gesture* events instead of raw touches: `InputEventMagnifyGesture` (pinch, `factor`) and `InputEventPanGesture` (two-finger scroll, `delta`).

The example tracks fingers, turns a two-finger spread into a zoom factor (the classic pinch-to-zoom), reacts to a long press, and shows that the mouse turns into touch when emulation is on:

```gdscript
# file: input/touch.gd
extends SceneTree

class TouchTracker extends Node:
	var fingers: Dictionary[int, Vector2] = {}
	var start_distance := 0.0
	var zoom := 1.0

	func _unhandled_input(event: InputEvent) -> void:
		if event is InputEventScreenTouch:
			var t := event as InputEventScreenTouch
			if t.long_press:
				print("  long press at ", t.position, " -> open context menu")
				return
			if t.pressed:
				fingers[t.index] = t.position
			else:
				fingers.erase(t.index)
			print("  finger %d %s, fingers down: %s" % [t.index, "down" if t.pressed else "up", fingers.keys()])
			if fingers.size() == 2:
				start_distance = fingers[0].distance_to(fingers[1]) / zoom
		elif event is InputEventScreenDrag:
			var d := event as InputEventScreenDrag
			fingers[d.index] = d.position
			if fingers.size() == 2 and start_distance > 0.0:
				zoom = fingers[0].distance_to(fingers[1]) / start_distance
				print("  pinch: zoom %.2f" % zoom)
		elif event is InputEventMagnifyGesture:
			zoom *= (event as InputEventMagnifyGesture).factor
			print("  trackpad magnify: zoom %.2f" % zoom)

func _initialize() -> void:
	root.add_child(TouchTracker.new())
	run.call_deferred()

func run() -> void:
	print("two fingers, spread apart:")
	send(touch(0, true, Vector2(100, 100)))
	send(touch(1, true, Vector2(200, 100)))
	send(drag(1, Vector2(250, 100)))
	send(drag(0, Vector2(50, 100)))
	send(touch(1, false, Vector2(250, 100)))
	send(touch(0, false, Vector2(50, 100)))
	print("long press (sent by Android/iOS, new in 4.8):")
	var lp := touch(0, true, Vector2(30, 40))
	lp.long_press = true
	send(lp)
	send(touch(0, false, Vector2(30, 40)))
	print("mouse with emulate_touch_from_mouse:")
	Input.emulate_touch_from_mouse = true
	var click := InputEventMouseButton.new()
	click.button_index = MOUSE_BUTTON_LEFT
	click.pressed = true
	click.position = Vector2(5, 5)
	send(click)
	quit()

func send(e: InputEvent) -> void:
	Input.parse_input_event(e)
	Input.flush_buffered_events()

func touch(index: int, pressed: bool, pos: Vector2) -> InputEventScreenTouch:
	var e := InputEventScreenTouch.new()
	e.index = index
	e.pressed = pressed
	e.position = pos
	return e

func drag(index: int, pos: Vector2) -> InputEventScreenDrag:
	var e := InputEventScreenDrag.new()
	e.index = index
	e.position = pos
	return e
```

```console
$ godot --headless --no-header --path input --script touch.gd
two fingers, spread apart:
  finger 0 down, fingers down: [0]
  finger 1 down, fingers down: [0, 1]
  pinch: zoom 1.50
  pinch: zoom 2.00
  finger 1 up, fingers down: [0]
  finger 0 up, fingers down: []
long press (sent by Android/iOS, new in 4.8):
  long press at (30.0, 40.0) -> open context menu
  finger 0 up, fingers down: []
mouse with emulate_touch_from_mouse:
  finger 0 down, fingers down: [0]
```

Spreading the fingers from 100 px to 200 px apart doubled the zoom. The emulated mouse click produced a touch with index 0, which is why the tracker printed `finger 0 down` without a real touch screen. (The emulated mouse events from touch go to `_input` too; a handler that accepts both mouse and touch must avoid reacting twice, usually by handling only one of the two.)

Touch-screen controls in the UI: `TouchScreenButton` is a `Node2D` (not a `Control`) that injects an action while pressed, with a `shape` and `visibility_mode = VISIBILITY_TOUCHSCREEN_ONLY` to hide it on desktop. A virtual joystick is usually a small custom `Control` that calls `Input.action_press("move_left", strength)` and friends, so gameplay code that polls `get_vector()` works unchanged.

## 11. Gamepads

### How Godot sees a gamepad

Godot uses **SDL 3** internally for gamepads on Windows, macOS, Linux and iOS, together with SDL's community **game controller database**: a big list of mapping strings that tell how each known pad's raw buttons and axes map to a standard layout. Thanks to it, every known controller looks like an Xbox-style pad: `JOY_BUTTON_A` is the bottom face button whether it is labeled A (Xbox), Cross (PlayStation) or B (Nintendo, where the *position* still matches). The enum names follow positions; the `as_text()` of a button event spells out all three names, as seen in section 4.

| Enum | Physical control |
|---|---|
| `JOY_BUTTON_A`, `_B`, `_X`, `_Y` | bottom, right, left, top face buttons |
| `JOY_BUTTON_BACK`, `_GUIDE`, `_START` | Select/Share, Home/PS, Start/Options |
| `JOY_BUTTON_LEFT_SHOULDER`, `_RIGHT_SHOULDER` | L1/LB, R1/RB |
| `JOY_BUTTON_LEFT_STICK`, `_RIGHT_STICK` | stick clicks (L3, R3) |
| `JOY_BUTTON_DPAD_UP/DOWN/LEFT/RIGHT` | D-pad |
| `JOY_BUTTON_MISC1`, `_PADDLE1..4`, `_TOUCHPAD` | Share/capture, back paddles, touchpad click |
| `JOY_AXIS_LEFT_X/Y`, `JOY_AXIS_RIGHT_X/Y` | sticks, -1..1, **Y is positive downwards** |
| `JOY_AXIS_TRIGGER_LEFT/RIGHT` | L2/R2, 0..1 |

Each connected pad has a **device id** (0, 1, 2...). Events carry it in `event.device`.

### Connection and information

```gdscript
func _ready() -> void:
	Input.joy_connection_changed.connect(_on_joy_connection_changed)
	for device in Input.get_connected_joypads():
		_describe(device)

func _on_joy_connection_changed(device: int, connected: bool) -> void:
	if connected:
		_describe(device)
	else:
		print("pad %d disconnected: pause the game and show a 'reconnect' message" % device)

func _describe(device: int) -> void:
	print("pad %d: %s guid=%s known=%s" % [device, Input.get_joy_name(device),
		Input.get_joy_guid(device), Input.is_joy_known(device)])
	print("  info: ", Input.get_joy_info(device))  # raw_name, vendor_id, product_id, ...
```

This fragment was not run with a real controller (none is attached to the test machine). With a DualSense on Linux it prints a name like `PS5 Controller`, `known=true`, and `get_joy_info()` returns a dictionary with `raw_name`, `vendor_id`, `product_id` and, when available, `serial_number` and `steam_input_index`.

Without hardware, everything that is based on events can still be tested, because the `Input` singleton updates its joypad state from parsed events. The example shows the classic **local multiplayer** setup: one set of actions per player, each bound to one device id:

```gdscript
# file: input/joypads.gd
extends SceneTree

func _initialize() -> void:
	# Player actions: p1_jump on pad 0, p2_jump on pad 1.
	for player in [1, 2]:
		var action := "p%d_jump" % player
		InputMap.add_action(action)
		var b := InputEventJoypadButton.new()
		b.device = player - 1
		b.button_index = JOY_BUTTON_A
		InputMap.action_add_event(action, b)
	run.call_deferred()

func run() -> void:
	print("connected pads (none attached here): ", Input.get_connected_joypads())
	print("pad 1 presses A:")
	send(button(1, JOY_BUTTON_A, true))
	print("  p1_jump=%s p2_jump=%s jump=%s" % [Input.is_action_pressed("p1_jump"),
		Input.is_action_pressed("p2_jump"), Input.is_action_pressed("jump")])
	print("  is_joy_button_pressed(1, A) = ", Input.is_joy_button_pressed(1, JOY_BUTTON_A))
	print("pad 0 pulls the right trigger halfway and moves the right stick:")
	send(axis(0, JOY_AXIS_TRIGGER_RIGHT, 0.5))
	send(axis(0, JOY_AXIS_RIGHT_X, -0.8))
	print("  trigger=%.2f right_x=%.2f" % [Input.get_joy_axis(0, JOY_AXIS_TRIGGER_RIGHT),
		Input.get_joy_axis(0, JOY_AXIS_RIGHT_X)])
	print("rumble on a pad that does not exist:")
	Input.start_joy_vibration(0, 0.3, 1.0, 0.25)
	print("  has_joy_vibration=%s is_joy_vibrating=%s" % [Input.has_joy_vibration(0), Input.is_joy_vibrating(0)])
	quit()

func send(e: InputEvent) -> void:
	Input.parse_input_event(e)
	Input.flush_buffered_events()

func button(device: int, index: JoyButton, pressed: bool) -> InputEventJoypadButton:
	var e := InputEventJoypadButton.new()
	e.device = device
	e.button_index = index
	e.pressed = pressed
	return e

func axis(device: int, which: JoyAxis, value: float) -> InputEventJoypadMotion:
	var e := InputEventJoypadMotion.new()
	e.device = device
	e.axis = which
	e.axis_value = value
	return e
```

```console
$ godot --headless --no-header --path input --script joypads.gd
connected pads (none attached here): []
pad 1 presses A:
  p1_jump=false p2_jump=true jump=true
  is_joy_button_pressed(1, A) = true
pad 0 pulls the right trigger halfway and moves the right stick:
  trigger=0.50 right_x=-0.80
rumble on a pad that does not exist:
  has_joy_vibration=false is_joy_vibrating=false
```

`jump` was also pressed by pad 1 because its binding in `project.godot` uses `"device": -1` (all devices). In a local multiplayer game, use per-player actions (or check `event.device` yourself) for everything.

### Mappings for unknown controllers

If a pad is not in the database, `Input.is_joy_known(device)` is `false` and its buttons come out in a raw, arbitrary order. Fixes, from best to worst:

1. Players can generate a mapping with an SDL tool (for example the open-source *SDL2 Gamepad Tool*, or Steam's controller configuration) and you load it with `Input.add_joy_mapping(mapping_string, update_existing = true)`. The string format is SDL's: `GUID,name,a:b0,b:b1,...,platform:Linux`.
2. The environment variable `SDL_GAMECONTROLLERCONFIG` can hold mappings, one per line, and is read at startup; useful for testing.
3. `Input.remove_joy_mapping(guid)` removes a mapping. `Input.should_ignore_device(vendor_id, product_id)` tells whether SDL ignores a device (the `SDL_GAMECONTROLLER_IGNORE_DEVICES` environment variable; Steam Input uses it to hide the physical device behind its virtual one, so you do not get every press twice).

```gdscript
func _ready() -> void:
	# A mapping string from the SDL community database format (shortened example).
	Input.add_joy_mapping("03000000c82d00000090000011010000,8BitDo Zero 2,a:b1,b:b0,x:b4,y:b3,back:b10,start:b11,leftx:a0,lefty:a1,platform:Linux", true)
```

(Not run: `add_joy_mapping()` itself works without a pad, but its effect can only be seen with that pad connected.)

### Rumble and lights

```gdscript
func hit_feedback(device: int) -> void:
	if Input.has_joy_vibration(device):
		# weak motor 0.3, strong motor 1.0, for 0.25 s (0 = as long as possible, about 65 s)
		Input.start_joy_vibration(device, 0.3, 1.0, 0.25)
	if Input.has_joy_light(device):
		Input.set_joy_light(device, Color.RED)   # DualShock 4 / DualSense light bar
```

`stop_joy_vibration()`, `get_joy_vibration_strength()`, `get_joy_vibration_duration()` and `get_joy_vibration_remaining_duration()` complete the set. On phones, `Input.vibrate_handheld(duration_ms, amplitude)` vibrates the device itself (Android needs the `VIBRATE` permission in the export preset). Neither was run here: there is no motor on the test machine; the `joypads.gd` output above shows that the calls are harmless without a pad.

### Motion sensors (gyro), 4.7 and 4.8

Since **Godot 4.7**, gamepads with motion sensors (DualShock 4, DualSense, Switch Pro, Joy-Cons, Steam Controller...) expose them, on Windows, Linux, macOS and iOS:

- `Input.has_joy_motion_sensors(device)`, `set_joy_motion_sensors_enabled(device, enable)` (sensors are off until you enable them, and they drain the battery: disable them when not needed), `is_joy_motion_sensors_enabled(device)`, `get_joy_motion_sensors_rate(device)` (Hz).
- `get_joy_gyroscope(device)`: angular speed in rad/s around X (pitch), Y (yaw), Z (roll), counter-clockwise positive. `get_joy_accelerometer(device)`: m/s² including gravity; `get_joy_gravity(device)`: the gravity part only.
- Calibration: a gyroscope at rest does not read exactly zero. Manual calibration is `start_joy_motion_sensors_calibration(device)` while the pad lies still, then `stop_joy_motion_sensors_calibration(device)`; `is_joy_motion_sensors_calibrating()`, `is_joy_motion_sensors_calibrated()`, `get_joy_motion_sensors_calibration()` (a dictionary with `gyroscope_offset`), `set_joy_motion_sensors_calibration()` to restore a saved one, and `clear_joy_motion_sensors_calibration()`.
- **New in 4.8: automatic calibration**, on by default. While enabled, Godot refines the calibration whenever it detects the pad is held still, so most games need no calibration screen at all, and drift from a warming controller is corrected over time. `Input.set_joy_motion_sensors_auto_calibration_enabled(device, enable)` and `is_joy_motion_sensors_auto_calibration_enabled(device)` control it. Manual calibration pauses it while it runs.

Gyro aiming, as a sketch (not run, it needs a pad with a gyro):

```gdscript
const GYRO_SENSITIVITY := 1.5

func _ready() -> void:
	if 0 in Input.get_connected_joypads() and Input.has_joy_motion_sensors(0):
		Input.set_joy_motion_sensors_enabled(0, true)

func _process(delta: float) -> void:
	if Input.is_joy_motion_sensors_enabled(0):
		var gyro := Input.get_joy_gyroscope(0)            # rad/s, already calibrated
		$Camera3D.rotation.y += gyro.y * GYRO_SENSITIVITY * delta   # yaw
		$Camera3D.rotation.x += gyro.x * GYRO_SENSITIVITY * delta   # pitch
```

### Touchpads on gamepads, new in 4.8

DualShock 4 and DualSense pads have a touchpad with multi-touch, readable in 4.8 on Windows, Linux, macOS and iOS by polling:

- `Input.get_joy_num_touchpads(device)`: how many touchpads (0 if none).
- `Input.get_joy_touchpad_fingers(device, touchpad = 0)`: a `PackedInt32Array` of finger ids currently touching.
- `Input.get_joy_touchpad_finger_position(device, finger, touchpad = 0)`: 0..1 in both axes, (0, 0) top-left; `Vector2(-1, -1)` if that finger is not touching.
- `Input.get_joy_touchpad_finger_pressure(device, finger, touchpad = 0)`: 0..1, or -1.

Clicking the touchpad is the button `JOY_BUTTON_TOUCHPAD`. Without a pad the functions return the “nothing” values, which this tiny check confirms:

```gdscript
# file: input/touchpad.gd
extends SceneTree

func _initialize() -> void:
	var device := 0
	print("touchpads: ", Input.get_joy_num_touchpads(device))
	print("fingers: ", Input.get_joy_touchpad_fingers(device))
	print("finger 0 at ", Input.get_joy_touchpad_finger_position(device, 0),
		" pressure ", Input.get_joy_touchpad_finger_pressure(device, 0))
	print("auto-calibration on pad 0: ", Input.is_joy_motion_sensors_auto_calibration_enabled(device))
	quit()
```

```console
$ godot --headless --no-header --path input --script touchpad.gd
touchpads: 0
fingers: []
finger 0 at (-1.0, -1.0) pressure -1.0
auto-calibration on pad 0: false
```

(The auto-calibration flag reads `false` because there is no pad 0; for a connected pad with sensors it starts `true`.) A typical use: a swipe on the touchpad to scroll a map, by comparing finger positions between frames.

### When the game is not focused

**New in 4.8**, *new projects* set `input_devices/joypads/ignore_joypad_on_unfocused_application` to `true` (the engine default is still `false`, so existing projects keep the old behavior). When it is on, joypad input, motion sensors and light changes are ignored, and vibration stops, while the game window is not focused: pressing a button while you browse the web on the second monitor no longer moves your character. `Input.ignore_joypad_on_unfocused_application` changes it at run time.

## 12. Motion sensors and device orientation

Phones and tablets have their own sensors, read through `Input` (Android and iOS only; on other platforms the getters return zero):

| Method | Unit | Project setting to enable (Android) |
|---|---|---|
| `get_accelerometer()` | m/s², including gravity | `input_devices/sensors/enable_accelerometer` |
| `get_gravity()` | m/s², gravity only | `input_devices/sensors/enable_gravity` |
| `get_gyroscope()` | rad/s | `input_devices/sensors/enable_gyroscope` |
| `get_magnetometer()` | µT | `input_devices/sensors/enable_magnetometer` |
| `get_device_orientation()` **(new in 4.8)** | `Quaternion` | `input_devices/sensors/enable_device_orientation` |

All of these settings are off by default, so a game that does not use sensors does not keep them powered. `get_device_orientation()` uses the OS's own **sensor fusion** (Android's game rotation vector, iOS's `CMDeviceMotion.attitude`), so you get a stable, drift-free orientation without combining accelerometer and gyroscope yourself. It returns the rotation from the device frame (in portrait: X right, Y up, Z towards the viewer) to the world frame; `Quaternion.IDENTITY` when unsupported.

Each getter has a setter (`set_accelerometer()`, `set_gravity()`, `set_gyroscope()`, `set_magnetometer()`, `set_device_orientation()`), intended for debugging on a desktop. On a phone, the hardware overwrites the value immediately. On a desktop the value you set is what the getter returns, which makes tilt controls testable:

```gdscript
# file: input/tilt.gd
extends SceneTree
## Tilt-to-steer from the gravity vector, tested with fake sensor values.

const MAX_TILT := deg_to_rad(30.0)

func steering() -> float:
	var g := Input.get_gravity()
	if g.is_zero_approx():
		return 0.0                        # no sensor: fall back to buttons
	var tilt := atan2(g.x, -g.y)          # rotation around the screen's normal
	return clampf(tilt / MAX_TILT, -1.0, 1.0)

func _initialize() -> void:
	print("no sensor data: steering %.2f" % steering())
	for degrees: float in [0.0, 15.0, -45.0]:
		var a := deg_to_rad(degrees)
		Input.set_gravity(Vector3(sin(a), -cos(a), 0.0) * 9.81)
		print("device rolled %+5.1f deg: steering %+.2f" % [degrees, steering()])
	Input.set_device_orientation(Quaternion(Vector3.BACK, deg_to_rad(20.0)))
	var roll := Input.get_device_orientation().get_euler().z
	print("device orientation roll: %.1f deg" % rad_to_deg(roll))
	quit()
```

```console
$ godot --headless --no-header --path input --script tilt.gd
no sensor data: steering 0.00
device rolled  +0.0 deg: steering +0.00
device rolled +15.0 deg: steering +0.50
device rolled -45.0 deg: steering -1.00
device orientation roll: 20.0 deg
```

Screen orientation (portrait/landscape) is a different thing: it is set in Project Settings → Display → Window → Handheld → Orientation, or at run time with `DisplayServer.screen_set_orientation()`, and changes are reported by the `DisplayServer.orientation_changed` signal. **Changed in 4.8**: that signal's argument is now a `DisplayServer.SensorOrientation` (`SENSOR_ORIENTATION_UNDEFINED`, `_PORTRAIT`, `_LANDSCAPE`). Not run here: it needs a phone.

## 13. Text input and IME

For text, use the text controls (`LineEdit`, `TextEdit`, `CodeEdit`; [guide 09](09-ui-and-localization.md)). They handle everything that is hard: `unicode` characters, dead keys, the caret, selection, clipboard, and the **IME**.

An **IME** (Input Method Editor) is the OS component that turns several key presses into one character, which is how people type Chinese, Japanese or Korean: the user types `nihao`, a small window offers 你好, and only the confirmed text is inserted. While the user composes, the text is “pre-edit” text that is not yet part of the string. Godot's text controls show the pre-edit text inline and place the OS candidate window next to the caret.

For a custom text control you do it yourself:

- `DisplayServer.has_feature(DisplayServer.FEATURE_IME)` tells whether the platform supports IME.
- `get_window().set_ime_active(true)` turns the IME on while your control has focus, and `set_ime_position(pos)` places the candidate window. **New in 4.8**: `Window.set_ime_rect(rect)` (and `DisplayServer.window_set_ime_rect()`) passes the whole caret rectangle, so the OS can avoid covering it.
- Your node receives `NOTIFICATION_OS_IME_UPDATE` when the composition changes; read it with `DisplayServer.ime_get_text()` and `DisplayServer.ime_get_selection()`.
- Confirmed text arrives as `InputEventKey` events with `unicode` set (and `keycode` often `KEY_NONE`).

On phones, `DisplayServer.virtual_keyboard_show(existing_text, position, type, max_length)` opens the on-screen keyboard (`KEYBOARD_TYPE_NUMBER`, `_EMAIL_ADDRESS`, `_PASSWORD`, `_URL`, ...) and `virtual_keyboard_get_height()` tells you how much of the screen it covers; `LineEdit.virtual_keyboard_type` does this for you.

The part that can be shown headless is the last bullet: key events with only `unicode` set are typed into the focused `LineEdit`, including non-ASCII characters:

```gdscript
# file: input/text.gd
extends SceneTree

func _initialize() -> void:
	run.call_deferred()

func run() -> void:
	var line := LineEdit.new()
	line.size = Vector2(200, 30)
	line.text_submitted.connect(func(t: String) -> void: print("submitted: ", t))
	root.add_child(line)
	line.grab_focus()
	for ch in "Grüße, 世界":
		var e := InputEventKey.new()
		e.pressed = true
		e.unicode = ch.unicode_at(0)
		Input.parse_input_event(e)
	var enter := InputEventKey.new()
	enter.keycode = KEY_ENTER
	enter.pressed = true
	Input.parse_input_event(enter)
	Input.flush_buffered_events()
	print("text: %s (%d characters), caret at %d" % [line.text, line.text.length(), line.caret_column])
	print("IME supported by this display server: ", DisplayServer.has_feature(DisplayServer.FEATURE_IME))
	quit()
```

```console
$ godot --headless --no-header --path input --script text.gd
submitted: Grüße, 世界
text: Grüße, 世界 (9 characters), caret at 9
IME supported by this display server: false
```

Enter triggered `ui_text_submit`, a built-in action the `LineEdit` listens to. Notice also that while a `LineEdit` has focus it consumes the key events it uses, so gameplay code in `_unhandled_input` does not see the letters; but *polling* still sees them (section 5).

`ui_unicode_start` (Ctrl+Shift+U by default) is a built-in action that lets the user type a character by its hexadecimal code point in text controls, like on Linux desktops.

## 14. Shortcuts and the built-in fullscreen toggle

### `Shortcut` resources

A `Shortcut` is a resource holding a list of events (`events`), with `matches_event(event)` and `get_as_text()`. Buttons and menus accept one: `BaseButton.shortcut` presses the button when the shortcut fires, and `PopupMenu.add_shortcut()` shows the key next to a menu item. `BaseButton.shortcut_in_tooltip` adds the key to the tooltip. Shortcuts are processed in the `_shortcut_input` stage, so they do not fire while a `LineEdit` consumes the keys. `Control.shortcut_context` limits a button's shortcut to when focus is inside a given node, which matters when two panels both use Ctrl+F.

The events in a `Shortcut` can be actions: an `InputEventAction` with `action = &"save"` makes the button follow the player's remapping.

```gdscript
# file: input/shortcut.gd
extends SceneTree

func _initialize() -> void:
	var button := Button.new()
	button.text = "Save"
	var sc := Shortcut.new()
	var by_action := InputEventAction.new()
	by_action.action = &"save"            # Ctrl+S / Cmd+S from project.godot
	sc.events = [by_action]
	button.shortcut = sc
	button.pressed.connect(func() -> void: print("  Save button pressed"))
	root.add_child(button)
	print("shortcut text: ", sc.get_as_text())
	run.call_deferred()

func run() -> void:
	var ctrl_s := InputEventKey.new()
	ctrl_s.keycode = KEY_S
	ctrl_s.ctrl_pressed = true
	ctrl_s.pressed = true
	print("pressing Ctrl+S:")
	Input.parse_input_event(ctrl_s)
	Input.flush_buffered_events()
	quit()
```

```console
$ godot --headless --no-header --path input --script shortcut.gd
shortcut text: Ctrl+S
pressing Ctrl+S:
  Save button pressed
```

### New in 4.8: Alt+Enter toggles fullscreen

Every Godot 4.8 game has a built-in fullscreen toggle: the action **`ui_toggle_fullscreen`**, bound to **Alt+Enter** (Ctrl+Cmd+F on macOS, through `ui_toggle_fullscreen.macos`). It switches the main window between windowed and fullscreen mode. It is controlled by:

- `display/window/size/enable_toggle_fullscreen_shortcut` (default `true`): turn it off in Project Settings if your game handles Alt+Enter itself, or must never be windowed.
- `Window.fullscreen_shortcut_enabled`: the per-window switch (the class default is `false`; the main window takes the project setting).
- The events bound to `ui_toggle_fullscreen` can be changed in the Input Map like any built-in action, but the action cannot be removed.
- The embedded game view in the editor does not support fullscreen, so the shortcut does nothing there.

It needs a real window to switch, so this demo runs with a display:

```gdscript
# file: input/fullscreen.gd
extends SceneTree

const MODES := {Window.MODE_WINDOWED: "windowed", Window.MODE_FULLSCREEN: "fullscreen",
	Window.MODE_EXCLUSIVE_FULLSCREEN: "exclusive fullscreen"}

func _initialize() -> void:
	run.call_deferred()

func run() -> void:
	print("shortcut enabled on the main window: ", root.fullscreen_shortcut_enabled)
	print("bound to: ", InputMap.action_get_events("ui_toggle_fullscreen")[0].as_text())
	await process_frame
	print("mode: ", MODES[root.mode])
	for i in 2:
		var alt_enter := InputEventKey.new()
		alt_enter.keycode = KEY_ENTER
		alt_enter.alt_pressed = true
		alt_enter.pressed = true
		Input.parse_input_event(alt_enter)
		for f in 3:
			await process_frame
		print("after Alt+Enter: ", MODES[root.mode])
	quit()
```

```console
$ godot --no-header --path input --script fullscreen.gd
shortcut enabled on the main window: true
bound to: Alt+Enter
mode: windowed
after Alt+Enter: fullscreen
after Alt+Enter: windowed
```

To keep a custom implementation (for example one that also saves the choice in the settings file), disable the setting and bind your own action, or keep the built-in one and react to the window's `size_changed` signal to update your options menu.

## 15. Navigation at a glance

“Navigation” is the problem of getting an agent from A to B through a level, around walls, without walking into other agents. Godot solves it in layers:

1. **Where can agents walk?** A **navigation mesh** (navmesh): a set of convex polygons that cover the walkable area, shrunk by the agent's radius so that a path along the edge does not clip walls. In 2D the resource is `NavigationPolygon`, in 3D `NavigationMesh`. You draw it, or **bake** it from the level's collision shapes and meshes.
2. **Which way?** A **path query**: A* over the polygons, then a *funnel* algorithm that pulls the path tight around corners. Result: a list of points.
3. **How to follow it?** A `NavigationAgent2D/3D` node: it requests paths, tells you the next point to walk to, detects arrival, and re-plans when the target or the map changes.
4. **How not to bump into others?** **Avoidance** (RVO, reciprocal velocity obstacles): agents adjust their velocity to avoid each other and dynamic obstacles. It is separate from pathfinding and optional.

All of this runs in a **server**, `NavigationServer2D` / `NavigationServer3D`, like physics and rendering. Nodes (`NavigationRegion2D`, `NavigationAgent2D`, `NavigationLink2D`, `NavigationObstacle2D` and the 3D versions) are convenient front-ends that create and update server objects for you.

Navigation meshes are not the only option. Section 25 and 26 cover the `AStar` classes, which are often a better fit for grids and graphs:

| Situation | Use |
|---|---|
| Free movement in 2D or 3D levels with arbitrary shapes; many agents; avoidance | `NavigationServer` + `NavigationRegion` + `NavigationAgent` |
| A tile/grid game (tactics, roguelike, Sokoban) where movement is from cell to cell | `AStarGrid2D` |
| A graph of waypoints, rooms, stations, a road network, a hex grid | `AStar2D` / `AStar3D` |
| Steering without a map (chase the player in an open field, flocking) | steering behaviors (section 27) |

## 16. The NavigationServer: maps, regions and sync timing

### The objects

| Server object | Node front-end | What it is |
|---|---|---|
| **map** | (every `World2D`/`World3D` has one: `get_world_2d().navigation_map`) | a navigation “world”: regions, links, agents and obstacles that can see each other |
| **region** | `NavigationRegion2D/3D`, also `TileMapLayer` cells | one navigation mesh placed in a map with a transform, layers and costs |
| **link** | `NavigationLink2D/3D` | a connection between two points that are not connected by the mesh (jump, ladder, teleporter) |
| **agent** | `NavigationAgent2D/3D` (avoidance part) | a moving thing that takes part in avoidance |
| **obstacle** | `NavigationObstacle2D/3D` | something agents avoid (dynamic: a radius; static: a polygon) |

All are referenced by `RID` (resource ID, an opaque handle; see [guide 02](02-nodes-scenes-and-scene-tree.md)). With the nodes you rarely see RIDs, but every node has `get_rid()` and `get_navigation_map()` if you need to talk to the server directly.

Regions on the same map are **merged** automatically: where the edges of two navigation meshes touch (or come within `edge_connection_margin`), the server connects them. This is how a level made of several region nodes, or a tile map, becomes one walkable area.

### Synchronization: why the map is empty on the first frame

Changes to the navigation server are not applied immediately. The server collects them and **synchronizes** each map once per physics frame, at the end of the frame's physics step. Every sync that changes something increases the map's **iteration id** (`map_get_iteration_id()`) and emits `NavigationServer2D.map_changed(map)`. Until the first sync, the map is empty, and every query returns an empty path.

In addition, in current 4.x versions the expensive parts of a sync can run on background threads: the project settings `navigation/world/map_use_async_iterations` and `navigation/world/region_use_async_iterations` (both `true` by default) let the game continue while a region or map is rebuilt, at the price of one or two extra frames of delay. Here is what that means for code that queries a path in `_ready()`:

```ini
; file: nav/project.godot
config_version=5

[application]

config/name="G11 Navigation"
```

```gdscript
# file: nav/level.gd
## Shared helpers for the navigation examples.

## A 400 x 300 room with a 100 x 200 wall hanging from the top in the middle.
static func room_polygon(agent_radius: float) -> NavigationPolygon:
	var poly := NavigationPolygon.new()
	poly.agent_radius = agent_radius
	var source := NavigationMeshSourceGeometryData2D.new()
	source.add_traversable_outline(PackedVector2Array([
		Vector2(0, 0), Vector2(400, 0), Vector2(400, 300), Vector2(0, 300)]))
	source.add_obstruction_outline(PackedVector2Array([
		Vector2(150, 0), Vector2(250, 0), Vector2(250, 200), Vector2(150, 200)]))
	NavigationServer2D.bake_from_source_geometry_data(poly, source)
	return poly

## Rounds every point so that the printed paths are stable and short.
static func fmt(path: PackedVector2Array) -> String:
	var parts: PackedStringArray = []
	for p in path:
		parts.append("(%d, %d)" % [roundi(p.x), roundi(p.y)])
	return "[" + ", ".join(parts) + "]"
```

```gdscript
# file: nav/sync_demo.gd
extends SceneTree

const Level := preload("res://level.gd")

func _initialize() -> void:
	var region := NavigationRegion2D.new()
	region.navigation_polygon = Level.room_polygon(10.0)
	root.add_child(region)
	NavigationServer2D.map_changed.connect(func(_m: RID) -> void:
		print("    map_changed during physics frame ", Engine.get_physics_frames()))
	run.call_deferred(region)

func run(region: NavigationRegion2D) -> void:
	var map := root.get_world_2d().navigation_map
	for i in 6:
		var path := NavigationServer2D.map_get_path(map, Vector2(50, 50), Vector2(350, 50), true)
		print("physics frame %d: map iteration %d, region iteration %d, path has %d points" % [
			Engine.get_physics_frames(), NavigationServer2D.map_get_iteration_id(map),
			NavigationServer2D.region_get_iteration_id(region.get_rid()), path.size()])
		await physics_frame
	quit()
```

```console
$ godot --headless --no-header --path nav --script sync_demo.gd
physics frame 1: map iteration 0, region iteration 0, path has 0 points
physics frame 2: map iteration 0, region iteration 0, path has 0 points
    map_changed during physics frame 2
physics frame 3: map iteration 1, region iteration 1, path has 0 points
physics frame 4: map iteration 1, region iteration 1, path has 0 points
    map_changed during physics frame 4
physics frame 5: map iteration 2, region iteration 1, path has 4 points
physics frame 6: map iteration 2, region iteration 1, path has 4 points
```

The first path appears several physics frames after the region was added: the region was built on a background thread (region iteration 1), and only the *next* map sync picked it up. Code that asks for a path in `_ready()` gets nothing, and an agent that computes its path once and never again stands still forever. That is the classic “my agent does not move” bug. The fixes:

1. **Use `NavigationAgent2D/3D`**: it re-requests its path whenever the map changes, so it starts moving as soon as the map is ready (section 20).
2. **Wait for the map** before querying by hand. Two conditions: the map has synchronized at least once (iteration id above 0; *some* queries print an error before that, as shown below), and it contains polygons (with async regions, the first sync may still be empty):

```gdscript
# file: nav/wait_for_map.gd
extends SceneTree

const Level := preload("res://level.gd")

func _initialize() -> void:
	var region := NavigationRegion2D.new()
	region.navigation_polygon = Level.room_polygon(10.0)
	root.add_child(region)
	run.call_deferred()

## Returns once the map has synchronized and contains navigation polygons.
func wait_for_navigation(map: RID) -> void:
	while NavigationServer2D.map_get_iteration_id(map) == 0 \
			or not NavigationServer2D.map_get_closest_point_owner(map, Vector2.ZERO).is_valid():
		await physics_frame

func run() -> void:
	var map := root.get_world_2d().navigation_map
	print("asking too early:")
	NavigationServer2D.map_get_closest_point_owner(map, Vector2.ZERO)
	await wait_for_navigation(map)
	print("map ready at physics frame ", Engine.get_physics_frames())
	print(Level.fmt(NavigationServer2D.map_get_path(map, Vector2(50, 50), Vector2(350, 50), true)))
	quit()
```

```console
$ godot --headless --no-header --path nav --script wait_for_map.gd
asking too early:
ERROR: NavigationServer navigation map query failed because it was made before first map synchronization.
	NavigationServer 'map_changed' signal can be used to receive update notifications.
	NavigationServer 'map_get_iteration_id()' can be used to check if a map has finished its newest iteration.
   at: get_closest_point_owner (modules/navigation_2d/nav_map_2d.cpp:176)
   GDScript backtrace (most recent call first):
       [0] run (res://wait_for_map.gd:21)
map ready at physics frame 5
[(50, 50), (140, 210), (260, 210), (350, 50)]
```

3. **Disable async iterations** for maps or regions where immediate availability matters more than smooth frame times: the two project settings above, or per object at run time with `NavigationServer2D.map_set_use_async_iterations(map, false)` and `region_set_use_async_iterations(region_rid, false)`. The rest of this guide sets both project settings to `false`, which makes the frame at which things happen easy to predict:

```ini
; file: nav/project.godot
config_version=5

[application]

config/name="G11 Navigation"

[navigation]

world/map_use_async_iterations=false
world/region_use_async_iterations=false
```

```console
$ godot --headless --no-header --path nav --script sync_demo.gd
physics frame 1: map iteration 0, region iteration 0, path has 0 points
    map_changed during physics frame 1
physics frame 2: map iteration 1, region iteration 1, path has 4 points
physics frame 3: map iteration 1, region iteration 1, path has 4 points
physics frame 4: map iteration 1, region iteration 1, path has 4 points
physics frame 5: map iteration 1, region iteration 1, path has 4 points
physics frame 6: map iteration 1, region iteration 1, path has 4 points
```

Now the path is available after the first sync, at the end of physics frame 1. The error message above is worth reading: it names the two tools, the `map_changed` signal and `map_get_iteration_id()`. `NavigationServer2D.map_force_update(map)` forces an immediate synchronization (and flushes every queued server command); in a test with a region node added in the same frame, it raised the iteration id to 1 but the path was still empty, so do not rely on it for freshly added nodes.

Other server-wide switches: `NavigationServer2D.set_active(false)` pauses all navigation processing (useful for a pause menu with many agents), and `get_process_info(NavigationServer2D.INFO_*)` reports counts of maps, regions, agents, polygons and edges, which the debugger's *Monitors* tab also shows. Project Settings → *Navigation* holds the defaults: `navigation/2d/default_cell_size` (1.0), `default_edge_connection_margin` (1.0), `default_link_connection_radius` (4.0), and the 3D equivalents (cell size 0.25, cell height 0.25).

## 17. Navigation meshes and baking

### What baking does

A navigation mesh can be drawn by hand (in the editor: select a `NavigationRegion2D`, create a new `NavigationPolygon` and click the outline points in the 2D viewport), but usually you **bake** it: the baker collects the walkable area (*traversable outlines*) and the blocked areas (*obstruction outlines*), subtracts the obstructions, **shrinks** everything by `agent_radius`, and splits the result into convex polygons.

Baking has two steps, and they can be called separately:

1. **Parsing** source geometry: walk a node tree and collect outlines from `CollisionPolygon2D`, `CollisionShape2D` (on `StaticBody2D`), `Polygon2D`, `MeshInstance2D`, `TileMapLayer` collision and other nodes, as configured by the polygon's `parsed_geometry_type` (`PARSED_GEOMETRY_MESH_INSTANCES`, `PARSED_GEOMETRY_STATIC_COLLIDERS`, `PARSED_GEOMETRY_BOTH`), `parsed_collision_mask` and `source_geometry_mode` (`SOURCE_GEOMETRY_ROOT_NODE_CHILDREN`: the children of the region; `SOURCE_GEOMETRY_GROUPS_WITH_CHILDREN` / `SOURCE_GEOMETRY_GROUPS_EXPLICIT`: nodes in the group named by `source_geometry_group_name`). This step touches the scene tree, so it must run on the main thread: `NavigationServer2D.parse_source_geometry_data(polygon, source, root_node)`.
2. **Baking** the polygon from the collected `NavigationMeshSourceGeometryData2D`: `NavigationServer2D.bake_from_source_geometry_data(polygon, source)` or the `_async` version that runs on a worker thread and calls a callback when done. This step does not touch the tree, so it is thread-safe.

`NavigationRegion2D.bake_navigation_polygon(on_thread = true)` does both for the region's own polygon and emits `bake_finished`; that is what the editor's **Bake NavigationPolygon** button calls.

The important `NavigationPolygon` properties:

| Property | Default | Meaning |
|---|---|---|
| `agent_radius` | 10.0 | margin kept from obstructions and from the outer border |
| `cell_size` | 1.0 | rasterization cell; must match the map's cell size (`navigation/2d/default_cell_size`), or you get a warning and imprecise merging |
| `border_size` | 0.0 | extra margin used when baking in chunks, so that neighbouring chunks connect |
| `baking_rect`, `baking_rect_offset` | empty | bake only inside this rectangle (for chunked or partial baking) |
| `sample_partition_type` | `SAMPLE_PARTITION_CONVEX_PARTITION` | how the area is split into polygons; `SAMPLE_PARTITION_TRIANGULATE` gives triangles |

The `Level.room_polygon()` helper above bakes directly from outlines. The next example shows the effect of `agent_radius`, then bakes the same room from **scene nodes** (static bodies with collision shapes, the usual case), and finally bakes asynchronously:

```gdscript
# file: nav/bake.gd
extends SceneTree

const Level := preload("res://level.gd")

func _initialize() -> void:
	for radius: float in [0.0, 10.0, 40.0]:
		var poly := Level.room_polygon(radius)
		print("agent_radius %4.1f: %d vertices, %d polygons, bounds of vertices %s" % [
			radius, poly.get_vertices().size(), poly.get_polygon_count(), bounds(poly.get_vertices())])
	run.call_deferred()

func run() -> void:
	# A level as nodes: a floor outline (traversable) and a wall (StaticBody2D).
	var level := Node2D.new()
	root.add_child(level)
	var wall := StaticBody2D.new()
	wall.position = Vector2(200, 100)        # center of the 100 x 200 wall
	var shape := CollisionShape2D.new()
	var rect := RectangleShape2D.new()
	rect.size = Vector2(100, 200)
	shape.shape = rect
	wall.add_child(shape)
	level.add_child(wall)

	var poly := NavigationPolygon.new()
	poly.agent_radius = 10.0
	poly.parsed_geometry_type = NavigationPolygon.PARSED_GEOMETRY_STATIC_COLLIDERS
	poly.add_outline(PackedVector2Array([Vector2(0, 0), Vector2(400, 0), Vector2(400, 300), Vector2(0, 300)]))
	var source := NavigationMeshSourceGeometryData2D.new()
	NavigationServer2D.parse_source_geometry_data(poly, source, level)
	print("parsed: %d traversable outline(s), %d obstruction outline(s)" % [
		source.get_traversable_outlines().size(), source.get_obstruction_outlines().size()])
	print("obstruction: ", Level.fmt(source.get_obstruction_outlines()[0]))
	NavigationServer2D.bake_from_source_geometry_data_async(poly, source, func() -> void:
		print("async bake finished: %d polygons" % poly.get_polygon_count()))
	print("baking in the background: ", NavigationServer2D.is_baking_navigation_polygon(poly))
	while NavigationServer2D.is_baking_navigation_polygon(poly):
		await process_frame
	await process_frame
	quit()

func bounds(points: PackedVector2Array) -> String:
	var r := Rect2(points[0], Vector2.ZERO)
	for p in points:
		r = r.expand(p)
	return "(%d, %d)-(%d, %d)" % [r.position.x, r.position.y, r.end.x, r.end.y]
```

```console
$ godot --headless --no-header --path nav --script bake.gd
agent_radius  0.0: 8 vertices, 3 polygons, bounds of vertices (0, 0)-(400, 300)
agent_radius 10.0: 8 vertices, 3 polygons, bounds of vertices (10, 10)-(390, 290)
agent_radius 40.0: 8 vertices, 3 polygons, bounds of vertices (40, 40)-(360, 260)
parsed: 0 traversable outline(s), 1 obstruction outline(s)
obstruction: [(150, 0), (250, 0), (250, 200), (150, 200), (150, 0)]
baking in the background: true
async bake finished: 3 polygons
```

Parsing found only the wall: the floor outline came from the polygon's own `add_outline()`, which baking treats as traversable. With radius 0 the walkable area touches the walls; with radius 10 it keeps 10 px away from the border and from the wall; with radius 40 the 100 px gap under the wall (y 200 to 300) shrinks to 20 px but is still there. A path computed on that mesh keeps an agent's *centre* inside it, so a circle of that radius never overlaps a wall. **Bake one navigation mesh per agent size** (a mouse and a troll need different meshes), on different maps or different navigation layers.

The node outlines were picked up from the `StaticBody2D` because the polygon's `parsed_geometry_type` includes static colliders, and its default `parsed_collision_mask` includes every layer. In the editor, the `NavigationRegion2D` toolbar's *Bake NavigationPolygon* button does the same with the region's children.

### Runtime baking for changing levels

For procedurally generated or destructible levels, bake at run time: parse once on the main thread, then bake on a thread with `bake_from_source_geometry_data_async()` and assign the result to the region in the callback. Changing a region's polygon is cheap; the next sync merges it. To avoid rebaking a huge level for a small change, split it into **chunks**, one region each, baked with `baking_rect` and a `border_size` so that the chunk edges line up. You can also add your own geometry to a source data object (`add_obstruction_outline`, `add_projected_obstruction`, `merge`) or register a custom **source geometry parser** with `NavigationServer2D.source_geometry_parser_create()` and `source_geometry_parser_set_callback()`, so that your own node types contribute outlines when the editor or your code bakes.

## 18. Path queries

### `map_get_path()`: the quick way

`NavigationServer2D.map_get_path(map, from, to, optimize, navigation_layers = 1)` returns a `PackedVector2Array`. With `optimize = true` the path is pulled tight with the funnel algorithm (corridor funnel); with `false` it goes through the middle of the polygon edges it crosses. If the target is outside the navigation mesh, the path ends at the closest reachable point; if the start is outside, it starts at the closest point. `map_get_closest_point(map, point)` gives that closest point directly; `map_get_closest_point_owner()` gives the region that owns it.

### `query_path()`: everything

`NavigationServer2D.query_path(parameters, result)` takes a `NavigationPathQueryParameters2D` and fills a `NavigationPathQueryResult2D`. Both are `RefCounted` objects designed to be **reused** (create them once, not every frame). The parameters:

| Parameter | Purpose |
|---|---|
| `map`, `start_position`, `target_position`, `navigation_layers` | the basics |
| `path_postprocessing` | `PATH_POSTPROCESSING_CORRIDORFUNNEL` (default: shortest path), `PATH_POSTPROCESSING_EDGECENTERED` (middle of crossed edges), `PATH_POSTPROCESSING_NONE` (raw polygon positions) |
| `simplify_path`, `simplify_epsilon` | remove nearly-collinear points (Ramer–Douglas–Peucker) |
| `metadata_flags` | which per-point metadata to return: `PATH_METADATA_INCLUDE_TYPES` (region or link), `_RIDS`, `_OWNERS` (the node that owns the region/link) |
| `excluded_regions`, `included_regions` | restrict the search to some regions (arrays of RIDs) |
| `path_return_max_length`, `path_return_max_radius` | cut the returned path after this length or outside this radius from the start: good for long trips re-planned often |
| `path_search_max_polygons`, `path_search_max_distance` | limit the search effort: a partial path toward the target is returned when the limit is hit |
| `pathfinding_algorithm` | currently only `PATHFINDING_ALGORITHM_ASTAR` |

The result has `path`, `path_length`, `path_types`, `path_rids` and `path_owner_ids` (one entry per path point). `NavigationServer2D.simplify_path(path, epsilon)` simplifies any path.

```gdscript
# file: nav/query.gd
extends SceneTree

const Level := preload("res://level.gd")

var params := NavigationPathQueryParameters2D.new()
var result := NavigationPathQueryResult2D.new()

func _initialize() -> void:
	var region := NavigationRegion2D.new()
	region.name = "Room"
	region.navigation_polygon = Level.room_polygon(10.0)
	root.add_child(region)
	run.call_deferred()

func run() -> void:
	await physics_frame
	await physics_frame
	var map := root.get_world_2d().navigation_map
	var from := Vector2(50, 50)
	var to := Vector2(350, 50)
	print("optimized:     ", Level.fmt(NavigationServer2D.map_get_path(map, from, to, true)))
	print("not optimized: ", Level.fmt(NavigationServer2D.map_get_path(map, from, to, false)))
	print("target inside the wall (200, 100) -> ends at the closest point:")
	print("  ", Level.fmt(NavigationServer2D.map_get_path(map, from, Vector2(200, 100), true)))
	print("closest point to (200, 100): ", NavigationServer2D.map_get_closest_point(map, Vector2(200, 100)).round())

	params.map = map
	params.start_position = from
	params.target_position = to
	for mode: int in [NavigationPathQueryParameters2D.PATH_POSTPROCESSING_CORRIDORFUNNEL,
			NavigationPathQueryParameters2D.PATH_POSTPROCESSING_EDGECENTERED,
			NavigationPathQueryParameters2D.PATH_POSTPROCESSING_NONE]:
		params.path_postprocessing = mode
		NavigationServer2D.query_path(params, result)
		print("postprocessing %d: length %.1f %s" % [mode, result.path_length, Level.fmt(result.path)])

	params.path_postprocessing = NavigationPathQueryParameters2D.PATH_POSTPROCESSING_CORRIDORFUNNEL
	params.path_return_max_length = 120.0
	NavigationServer2D.query_path(params, result)
	print("max length 120: length %.1f %s" % [result.path_length, Level.fmt(result.path)])
	params.path_return_max_length = 0.0

	NavigationServer2D.query_path(params, result)
	var owner_node := instance_from_id(result.path_owner_ids[0]) as Node
	print("metadata: types %s, first point owned by '%s'" % [result.path_types, owner_node.name])

	var zigzag := PackedVector2Array([Vector2(0, 0), Vector2(50, 4), Vector2(100, -3),
		Vector2(150, 5), Vector2(200, 0), Vector2(200, 100)])
	print("simplify_path, epsilon 10: ", Level.fmt(NavigationServer2D.simplify_path(zigzag, 10.0)))
	quit()
```

```console
$ godot --headless --no-header --path nav --script query.gd
optimized:     [(50, 50), (140, 210), (260, 210), (350, 50)]
not optimized: [(50, 50), (75, 250), (325, 250), (350, 50)]
target inside the wall (200, 100) -> ends at the closest point:
  [(50, 50), (140, 210), (260, 210), (260, 100)]
closest point to (200, 100): (260.0, 100.0)
postprocessing 0: length 487.2 [(50, 50), (140, 210), (260, 210), (350, 50)]
postprocessing 1: length 653.1 [(50, 50), (75, 250), (325, 250), (350, 50)]
postprocessing 2: length 487.2 [(50, 50), (140, 210), (260, 210), (350, 50)]
max length 120: length 120.0 [(50, 50), (109, 155)]
metadata: types [0, 0, 0, 0], first point owned by 'Room'
simplify_path, epsilon 10: [(0, 0), (200, 0), (200, 100)]
```

What the output teaches:

- The optimized path is the shortest: straight to the corner of the shrunk wall (140, 210), along it, and up to the target. The non-optimized one (and `EDGECENTERED`, which is the same thing) goes through the middle of each polygon edge it crosses and is longer; that is what you want on tile maps where agents should walk through cell centres. `NONE` returns the raw corridor positions; on this simple mesh they happen to be the same corners the funnel picked.
- A target inside the wall is not an error: the path ends at the closest point on the navigation mesh. Check `path[-1].distance_to(target)` if you need to know whether the target is reachable (`NavigationAgent2D.is_target_reachable()` does that).
- `path_return_max_length` cut the path at 120 units: the agent gets a short path and re-plans as it goes.
- `simplify_path()` dropped the points that are within 10 units of a straight line; `simplify_path`/`simplify_epsilon` in the parameters do the same on query results (useful on dense tile-map paths).
- `path_types` holds 0 (`PATH_SEGMENT_TYPE_REGION`) for every point here; with links you would see 1 (`PATH_SEGMENT_TYPE_LINK`), see section 22. `path_owner_ids` are object ids: `instance_from_id()` turns them back into the region node.

### Costs

Every region has a `travel_cost` (a multiplier on the distance travelled inside it, default 1.0) and an `enter_cost` (a flat cost added when the path enters it, default 0.0). Links have the same pair. The pathfinder minimises total cost, not distance, which is how you make agents prefer roads to mud. The next example places two regions side by side: a direct but expensive “swamp” and a detour on a “road”:

```gdscript
# file: nav/costs.gd
extends SceneTree
## Four touching regions:      West | Swamp | East
##                                  | Road  |
## The swamp is the direct way, the road a short detour south.

const Level := preload("res://level.gd")

func rect_region(name: String, rect: Rect2) -> NavigationRegion2D:
	var poly := NavigationPolygon.new()
	poly.agent_radius = 0.0
	var src := NavigationMeshSourceGeometryData2D.new()
	src.add_traversable_outline(PackedVector2Array([rect.position, Vector2(rect.end.x, rect.position.y),
		rect.end, Vector2(rect.position.x, rect.end.y)]))
	NavigationServer2D.bake_from_source_geometry_data(poly, src)
	var region := NavigationRegion2D.new()
	region.name = name
	region.navigation_polygon = poly
	root.add_child(region)
	return region

func _initialize() -> void:
	rect_region("West", Rect2(0, 0, 50, 200))
	rect_region("Swamp", Rect2(50, 0, 200, 100))
	rect_region("Road", Rect2(50, 100, 200, 100))
	rect_region("East", Rect2(250, 0, 50, 200))
	run.call_deferred()

func run() -> void:
	await physics_frame
	await physics_frame
	var map := root.get_world_2d().navigation_map
	var swamp := root.get_node("Swamp") as NavigationRegion2D
	for cost: float in [1.0, 3.0]:
		swamp.travel_cost = cost
		await physics_frame
		await physics_frame
		var path := NavigationServer2D.map_get_path(map, Vector2(25, 50), Vector2(275, 50), true)
		print("swamp travel_cost %.0f: %s" % [cost, Level.fmt(path)])
	quit()
```

```console
$ godot --headless --no-header --path nav --script costs.gd
swamp travel_cost 1: [(25, 50), (50, 50), (250, 50), (275, 50)]
swamp travel_cost 3: [(25, 50), (50, 100), (250, 100), (275, 50)]
```

With cost 1 the path goes straight through the swamp. With cost 3 it detours over the road, touching the corners where the road meets the swamp: a slightly longer distance at cost 1 beats 200 units at cost 3. Note how the four separate regions merged into one walkable area automatically, because their edges touch. One subtlety: costs only influence the choice of *which polygons* to cross. If start and target are in the same polygon, the path is a straight line whatever the cost, so a big region with a single polygon cannot be “expensive to cross”.

## 19. NavigationRegion2D in scenes

In a real project the navigation mesh lives in a scene. This is what the editor writes for a `NavigationRegion2D` with an outline and a baked polygon; the `NavigationPolygon` is a sub-resource with three arrays: `vertices`, `polygons` (each an array of vertex indices, convex) and `outlines` (the source outlines used for baking). Writing it by hand is fine, and baking at run time fills `vertices` and `polygons` for you, so the hand-written version only needs the outline. The wall is a `StaticBody2D` child, which the bake picks up:

```ini
; file: nav/room.tscn
[gd_scene format=3]

[sub_resource type="NavigationPolygon" id="NavigationPolygon_room"]
agent_radius = 10.0
outlines = Array[PackedVector2Array]([PackedVector2Array(0, 0, 400, 0, 400, 300, 0, 300)])

[sub_resource type="RectangleShape2D" id="RectangleShape2D_wall"]
size = Vector2(100, 200)

[node name="Room" type="NavigationRegion2D"]
navigation_polygon = SubResource("NavigationPolygon_room")

[node name="Wall" type="StaticBody2D" parent="."]
position = Vector2(200, 100)

[node name="Shape" type="CollisionShape2D" parent="Wall"]
shape = SubResource("RectangleShape2D_wall")
```

```gdscript
# file: nav/room_test.gd
extends SceneTree

const Level := preload("res://level.gd")

func _initialize() -> void:
	var room := (load("res://room.tscn") as PackedScene).instantiate() as NavigationRegion2D
	root.add_child(room)
	run.call_deferred(room)

func run(room: NavigationRegion2D) -> void:
	print("before baking: %d polygons" % room.navigation_polygon.get_polygon_count())
	room.bake_navigation_polygon()          # on a thread by default
	await room.bake_finished
	print("after baking: %d polygons" % room.navigation_polygon.get_polygon_count())
	await physics_frame
	await physics_frame
	var map := room.get_navigation_map()
	print(Level.fmt(NavigationServer2D.map_get_path(map, Vector2(50, 50), Vector2(350, 50), true)))
	quit()
```

```console
$ godot --headless --no-header --path nav --script room_test.gd
before baking: 0 polygons
after baking: 3 polygons
[(50, 50), (140, 210), (260, 210), (350, 50)]
```

In the editor, the workflow is: add a `NavigationRegion2D`, create a `NavigationPolygon` in its inspector, draw the outer outline with the polygon tool in the 2D viewport (or leave it empty and let the walls' parent be the root of parsing), put the level's static bodies **as children of the region** (or in the source group), and click **Bake NavigationPolygon** in the toolbar. Turn on **Debug → Visible Navigation** in the editor's top menu to see the navigation mesh (cyan polygons), the edge connections between regions and the agents' paths while the game runs. The colours and toggles are under `debug/shapes/navigation/2d/*` in the project settings.

`NavigationRegion2D` properties worth knowing: `enabled` (switch a region off, for example a bridge that collapsed), `navigation_layers` (section 22), `enter_cost`/`travel_cost` (section 18), and `use_edge_connections` (whether this region connects to neighbours by nearby edges). Regions can be moved, rotated and scaled like any `Node2D`; the server follows the transform, which allows moving platforms, but every move rebuilds the map's connections, so avoid moving large regions every frame.

## 20. NavigationAgent2D: following a path

`NavigationAgent2D` is a plain `Node` that you add as a child of the thing that moves (usually a `CharacterBody2D`). It does **not move anything** itself. The usual loop:

1. Set `agent.target_position`. The agent requests a path from the server (on its parent's current global position).
2. Every physics frame, ask `agent.get_next_path_position()`: the next point to walk towards. The agent advances along the path internally when the parent comes within `path_desired_distance` of a point.
3. Move the body towards that point at your own speed.
4. Stop when `agent.is_navigation_finished()` is true.

The agent re-plans by itself when the target changes, when the map changes (that is why it survives the first-frame problem of section 16), and when the parent strays further than `path_max_distance` from the path.

Important properties:

| Property | Default (2D) | Meaning |
|---|---|---|
| `path_desired_distance` | 20.0 | how close to a path point counts as “reached”, then the agent moves on to the next point. Too small: the body orbits a point it overshoots. |
| `target_desired_distance` | 10.0 | how close to the final target counts as arrived (`target_reached` signal) |
| `path_max_distance` | 100.0 | re-plan if the body is further than this from the path |
| `navigation_layers` | 1 | which regions the paths may use |
| `path_postprocessing`, `simplify_path`, `path_metadata_flags`, `path_return_max_*`, `path_search_max_*` | | the query parameters of section 18 |
| `avoidance_enabled`, `radius`, `max_speed`, `neighbor_distance`, `max_neighbors`, `time_horizon_agents`, `time_horizon_obstacles`, `avoidance_layers`, `avoidance_mask`, `avoidance_priority` | off | RVO avoidance (section 21) |
| `debug_enabled` | false | draws this agent's path in the running game |

Signals: `path_changed`, `waypoint_reached(details)`, `link_reached(details)`, `target_reached`, `navigation_finished`, `velocity_computed(safe_velocity)`. The `details` dictionaries contain `position`, `type`, `rid` and `owner` (depending on `path_metadata_flags`).

```gdscript
# file: nav/walker.gd
extends CharacterBody2D
## Walks to `agent.target_position` along the navigation mesh.

@export var speed := 120.0
@onready var agent: NavigationAgent2D = $Agent

func _ready() -> void:
	agent.path_changed.connect(func() -> void:
		print("  [%3d] path_changed: %s" % [tick(), _fmt(agent.get_current_navigation_path())]))
	agent.waypoint_reached.connect(func(d: Dictionary) -> void:
		print("  [%3d] waypoint_reached %s" % [tick(), Vector2i(d.position.round())]))
	agent.target_reached.connect(func() -> void:
		print("  [%3d] target_reached at %s" % [tick(), Vector2i(global_position.round())]))
	agent.navigation_finished.connect(func() -> void:
		print("  [%3d] navigation_finished" % tick()))

func _physics_process(_delta: float) -> void:
	if agent.is_navigation_finished():
		velocity = Vector2.ZERO
		return
	var next := agent.get_next_path_position()
	velocity = global_position.direction_to(next) * speed
	move_and_slide()
	if tick() % 60 == 0:
		print("  [%3d] at %s, %.0f px to go" % [tick(), Vector2i(global_position.round()), agent.distance_to_target()])

func tick() -> int:
	return Engine.get_physics_frames()

func _fmt(path: PackedVector2Array) -> String:
	var parts: PackedStringArray = []
	for p in path:
		parts.append(str(Vector2i(p.round())))
	return " ".join(parts)
```

```ini
; file: nav/walker.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://walker.gd" id="1"]

[node name="Walker" type="CharacterBody2D"]
motion_mode = 1
script = ExtResource("1")

[node name="Agent" type="NavigationAgent2D" parent="."]
path_desired_distance = 4.0
target_desired_distance = 4.0
```

`motion_mode = 1` is `MOTION_MODE_FLOATING`, the right mode for top-down movement (no floor, no gravity; see [guide 06](06-physics.md)).

```gdscript
# file: nav/agent_demo.gd
extends SceneTree

func _initialize() -> void:
	root.add_child((load("res://room.tscn") as PackedScene).instantiate())
	var walker := (load("res://walker.tscn") as PackedScene).instantiate() as CharacterBody2D
	walker.position = Vector2(50, 50)
	root.add_child(walker)
	run.call_deferred(walker)

func run(walker: CharacterBody2D) -> void:
	var room := root.get_node("Room") as NavigationRegion2D
	room.bake_navigation_polygon(false)     # bake on the main thread: done when it returns
	var agent := walker.get_node("Agent") as NavigationAgent2D
	print("set target in frame ", Engine.get_physics_frames())
	agent.target_position = Vector2(350, 50)
	while not agent.is_navigation_finished() or Engine.get_physics_frames() < 3:
		await physics_frame
	await physics_frame
	quit()
```

```console
$ godot --headless --no-header --fixed-fps 60 --path nav --script agent_demo.gd
set target in frame 1
  [  1] path_changed:
  [  2] path_changed: (50, 50) (140, 210) (260, 210) (350, 50)
  [  2] waypoint_reached (50, 50)
  [ 60] at (108, 153), 263 px to go
  [ 92] waypoint_reached (140, 210)
  [120] at (196, 208), 221 px to go
  [151] waypoint_reached (260, 210)
  [180] at (287, 158), 125 px to go
  [240] at (347, 55), 5 px to go
  [242] waypoint_reached (350, 50)
  [242] target_reached at (348, 53)
  [242] navigation_finished
```

Notice the order of events. The target was set before the map had synchronized, so the first `path_changed` (tick 1) delivered an empty path. One tick later the map was ready and the agent re-planned by itself, with no extra code. The first waypoint is the start position, reached immediately. Then the walker went around the wall, reporting each waypoint, and the agent emitted `target_reached` and `navigation_finished` when it came within `target_desired_distance` (4 px) of the target.

`target_reached` and `navigation_finished` are not the same: if the target is unreachable (inside a wall, on another island), the agent still *finishes* at the end of the path, closest to the target, but never emits `target_reached`. Use `is_target_reachable()` to tell the player “can't go there”.

### Common agent mistakes

- **Calling `get_next_path_position()` only sometimes.** It is what advances the agent along the path; call it every physics frame while moving.
- **Desired distances larger than a step but smaller than the speed allows.** With `speed = 300` at 60 fps the body moves 5 px per tick; a `path_desired_distance` of 2 makes it overshoot, turn around, overshoot again. Keep the desired distances above `speed / physics_ticks_per_second`.
- **Setting `target_position` every frame** to a moving target re-plans every frame. For a chasing enemy, update the target a few times per second (a `Timer`), or only when the target moved more than some distance.
- **Expecting the agent to move the body.** It never does; you call `move_and_slide()`.

## 21. Avoidance and obstacles

Pathfinding plans around the static level. **Avoidance** handles moving things: two agents that walk towards each other in a corridor both follow their paths into a collision unless they adjust. Godot implements **RVO2** (reciprocal velocity obstacles): every agent with avoidance enabled tells the server the velocity it *wants*; the server computes, for all agents at once, a *safe* velocity close to that one that avoids collisions within a time horizon, and gives it back through the `velocity_computed` signal.

So the loop changes:

```text
without avoidance:  velocity = desired;  move_and_slide()
with avoidance:     agent.velocity = desired     (a request to the server)
                    ... later, during the server sync ...
                    velocity_computed(safe) -> velocity = safe;  move_and_slide()
```

The parameters, all on `NavigationAgent2D`:

- `radius`: the agent's size for avoidance (independent of the navmesh's `agent_radius`).
- `max_speed`: the safe velocity is clamped to it.
- `neighbor_distance`, `max_neighbors`: which other agents are considered.
- `time_horizon_agents`, `time_horizon_obstacles`: how far ahead (seconds) to look; larger values react earlier and more smoothly but also more “timidly”.
- `avoidance_layers` / `avoidance_mask`: which agents and obstacles this agent avoids (like collision layers). `avoidance_priority` (0..1): an agent with a higher priority does not give way to lower ones.

Avoidance does not know the navigation mesh: the safe velocity can push an agent off the mesh or into a wall. That is why the body still moves with `move_and_slide()` (which respects collisions), and why avoidance works best in open areas.

```gdscript
# file: nav/avoidance.gd
extends SceneTree
## Two agents walk towards each other on the same line, with and without avoidance.

class Mover extends CharacterBody2D:
	var agent := NavigationAgent2D.new()
	var speed := 100.0
	var goal := Vector2.ZERO

	func _init(start: Vector2, target: Vector2, avoid: bool) -> void:
		position = start
		goal = target
		motion_mode = MOTION_MODE_FLOATING
		agent.avoidance_enabled = avoid
		agent.radius = 15.0
		agent.max_speed = speed
		agent.neighbor_distance = 200.0
		agent.time_horizon_agents = 1.0
		agent.velocity_computed.connect(_on_velocity_computed)
		add_child(agent)
		agent.target_position = target   # required, see below

	func _physics_process(_delta: float) -> void:
		var desired := position.direction_to(goal) * speed
		if position.distance_to(goal) < 5.0:
			desired = Vector2.ZERO
		if agent.avoidance_enabled:
			agent.velocity = desired           # ask; the answer comes in velocity_computed
		else:
			_on_velocity_computed(desired)

	func _on_velocity_computed(safe: Vector2) -> void:
		velocity = safe
		move_and_slide()

func _initialize() -> void:
	run.call_deferred()

func run() -> void:
	for avoid: bool in [false, true]:
		var a := Mover.new(Vector2(0, 100), Vector2(300, 100), avoid)
		var b := Mover.new(Vector2(300, 100), Vector2(0, 100), avoid)
		root.add_child(a)
		root.add_child(b)
		var closest := INF
		for i in 240:
			await physics_frame
			closest = minf(closest, a.position.distance_to(b.position))
		print("avoidance %-5s: closest distance %3.0f, both arrived: %s" % [
			avoid, closest, a.position.distance_to(a.goal) < 10.0 and b.position.distance_to(b.goal) < 10.0])
		a.free()
		b.free()
	quit()
```

```console
$ godot --headless --no-header --fixed-fps 60 --path nav --script avoidance.gd
avoidance false: closest distance   0, both arrived: true
avoidance true : closest distance  30, both arrived: true
```

One line in `_init()` deserves attention: `agent.target_position = target`. This demo never uses the agent's path, but **a `NavigationAgent2D` only forwards `velocity` to the avoidance server after `target_position` has been set at least once**. Without that line, `velocity_computed` is still emitted every frame, always with `(0, 0)`, and the agents never move. (The server-level API, `NavigationServer2D.agent_set_velocity()` with an avoidance callback, has no such condition.)

Without avoidance the two centres passed through each other (distance 0: the bodies have no collision shapes here, so nothing stops them). With avoidance they kept two radii (30 px) apart, sidestepped and still arrived. (The exact end positions differ by a pixel between runs: avoidance runs on several threads, so the example prints only robust facts.) No navigation region was needed: avoidance works on the map's agents alone, and the agents here never asked for a path.

### Obstacles

`NavigationObstacle2D` is something agents avoid. It has two modes:

- **Dynamic** (`radius` > 0): a moving circle. Set its `velocity` each frame if it moves, so agents can predict it. Agents avoid it with `time_horizon_obstacles`.
- **Static** (`vertices` set): a polygon outline. Agents with avoidance treat it as a hard wall: they will not enter it, and an agent placed inside it is pushed out. The winding order matters: clockwise vertices push agents out, counter-clockwise ones keep them in (a fence).

Obstacles affect **avoidance only**, not paths, unless you turn on `affect_navigation_mesh`: then the obstacle's outline is included as an obstruction when a navigation mesh is baked (with `carve_navigation_mesh` it is cut out exactly, ignoring the agent radius). That is a baking-time effect; it does not update the mesh while the obstacle moves. For a door that opens and closes, the usual solution is a separate small region (the doorway) that you enable and disable.

```gdscript
# file: nav/obstacle.gd
extends SceneTree
## An agent with avoidance wants to walk straight through a static obstacle (a box).

func _initialize() -> void:
	var box := NavigationObstacle2D.new()
	box.position = Vector2(150, 100)
	box.vertices = PackedVector2Array([Vector2(-20, -40), Vector2(20, -40), Vector2(20, 40), Vector2(-20, 40)])
	root.add_child(box)
	var body := CharacterBody2D.new()
	body.motion_mode = CharacterBody2D.MOTION_MODE_FLOATING
	body.position = Vector2(0, 100)
	var agent := NavigationAgent2D.new()
	agent.avoidance_enabled = true
	agent.radius = 10.0
	agent.max_speed = 100.0
	agent.time_horizon_obstacles = 0.5
	agent.velocity_computed.connect(func(safe: Vector2) -> void:
		body.velocity = safe
		body.move_and_slide())
	body.add_child(agent)
	root.add_child(body)
	agent.target_position = Vector2(300, 100)
	run.call_deferred(body, agent)

func run(body: CharacterBody2D, agent: NavigationAgent2D) -> void:
	var max_dy := 0.0
	for i in 300:
		agent.velocity = Vector2.RIGHT * 100.0       # always wants to go straight right
		await physics_frame
		max_dy = maxf(max_dy, absf(body.position.y - 100.0))
		if i % 60 == 59:
			print("t=%.0fs  at %s" % [(i + 1) / 60.0, Vector2i(body.position.round())])
	print("largest sideways deviation: %.0f px (the box is 80 px tall)" % max_dy)
	quit()
```

```console
$ godot --headless --no-header --fixed-fps 60 --path nav --script obstacle.gd
t=1s  at (85, 100)
t=2s  at (115, 100)
t=3s  at (119, 100)
t=4s  at (120, 100)
t=5s  at (120, 100)
largest sideways deviation: 0 px (the box is 80 px tall)
```

The agent always *asked* to go straight right. Avoidance slowed it down as it approached and stopped it at x = 120: the box's left face (x = 130) minus the agent's radius (10). It did not enter the static obstacle, and it did not go around it either, not even by a pixel. That is the nature of avoidance: a local reflex that keeps velocities safe, not a planner. Getting around things is the job of the path (put the box into the navigation mesh as an obstruction, so the path bends around it); avoidance then only has to handle what the path cannot know about, such as other moving agents.

## 22. Links and navigation layers

### Links

A `NavigationLink2D` connects two points that the navigation mesh does not connect: a gap to jump, a ladder, a teleporter, a door between two separate regions. `start_position` and `end_position` are local to the link node; the link snaps each end to the closest navigation mesh within the map's `link_connection_radius` (default 4.0 in 2D). `bidirectional` (default `true`) allows travel both ways; `travel_cost` and `enter_cost` work like on regions, so a ladder can be slow.

When an agent's path crosses a link, the path contains the link's two points with type `PATH_SEGMENT_TYPE_LINK`, and the agent emits `link_reached(details)` when it arrives at the link start. **Godot does not animate the traversal**: your code decides what happens (play a jump animation, teleport the body to `details.link_exit_position`, wait for an elevator).

### Navigation layers

Every region, link and agent (and path query) has a 32-bit `navigation_layers` mask. A path may use a region or link only if they share at least one bit with the query. Uses: water that only boats may cross, doors that only keys open, “vents” that only small enemies use. Name the layers in Project Settings → Layer Names → 2D Navigation (`layer_names/2d_navigation/layer_N`).

The example: two islands; a link (a bridge) joins them; a third region (water) on layer 2 is a shorter, direct way that only a boat can use.

```gdscript
# file: nav/links_layers.gd
extends SceneTree

const Level := preload("res://level.gd")

func rect_region(name: String, rect: Rect2, layers: int) -> void:
	var poly := NavigationPolygon.new()
	poly.agent_radius = 0.0
	var src := NavigationMeshSourceGeometryData2D.new()
	src.add_traversable_outline(PackedVector2Array([rect.position, Vector2(rect.end.x, rect.position.y),
		rect.end, Vector2(rect.position.x, rect.end.y)]))
	NavigationServer2D.bake_from_source_geometry_data(poly, src)
	var region := NavigationRegion2D.new()
	region.name = name
	region.navigation_polygon = poly
	region.navigation_layers = layers
	root.add_child(region)

func _initialize() -> void:
	rect_region("WestIsland", Rect2(0, 0, 100, 200), 1)
	rect_region("EastIsland", Rect2(200, 0, 100, 200), 1)
	rect_region("Water", Rect2(100, 0, 100, 100), 2)           # touches both islands
	var bridge := NavigationLink2D.new()
	bridge.name = "Bridge"
	bridge.start_position = Vector2(95, 180)
	bridge.end_position = Vector2(205, 180)
	bridge.travel_cost = 1.0
	root.add_child(bridge)
	run.call_deferred()

func run() -> void:
	await physics_frame
	await physics_frame
	var params := NavigationPathQueryParameters2D.new()
	var result := NavigationPathQueryResult2D.new()
	params.map = root.get_world_2d().navigation_map
	params.start_position = Vector2(50, 50)
	params.target_position = Vector2(250, 50)
	for who: String in ["walker (layer 1)", "boat (layers 1+2)"]:
		params.navigation_layers = 1 if who.begins_with("walker") else 1 | 2
		NavigationServer2D.query_path(params, result)
		var owners: PackedStringArray = []
		for id in result.path_owner_ids:
			owners.append((instance_from_id(id) as Node).name)
		print("%s: %s" % [who, Level.fmt(result.path)])
		print("    types %s via %s" % [result.path_types, owners])
	quit()
```

```console
$ godot --headless --no-header --path nav --script links_layers.gd
walker (layer 1): [(50, 50), (95, 180), (205, 180), (250, 50)]
    types [0, 1, 0, 0] via ["WestIsland", "Bridge", "EastIsland", "EastIsland"]
boat (layers 1+2): [(50, 50), (100, 50), (200, 50), (250, 50)]
    types [0, 0, 0, 0] via ["WestIsland", "WestIsland", "Water", "EastIsland"]
```

The walker's path goes down its island, enters the bridge at (95, 180) (a point of type 1, `PATH_SEGMENT_TYPE_LINK`, owned by `Bridge`), leaves it at (205, 180) and walks up the other island. The boat, whose query includes layer 2, crosses the water directly. On an agent, set `navigation_layers` the same way, and handle `link_reached` to play the bridge-crossing animation.

## 23. 3D navigation

Everything above exists in 3D with the same names and a `3D` suffix: `NavigationServer3D`, `NavigationRegion3D` + `NavigationMesh`, `NavigationAgent3D`, `NavigationLink3D`, `NavigationObstacle3D`, `NavigationPathQueryParameters3D`. The differences:

- **Baking is voxel-based** (the Recast library): the source geometry (meshes and/or static collision shapes) is rasterized into cells of `cell_size` × `cell_height` (0.25 × 0.25 by default; must match the map's cell size and height), then walkable surfaces are found using the agent's `agent_height` (1.5), `agent_radius` (0.5), `agent_max_climb` (0.25, step height) and `agent_max_slope` (45°). Smaller cells are more precise and much slower to bake.
- The agent has `height`, `path_height_offset` and `keep_y_velocity`, and avoidance is 2D (on the XZ plane) unless `use_3d_avoidance` is on (for flying or swimming agents).
- `NavigationMeshSourceGeometryData3D` takes triangles: `add_mesh()`, `add_faces()`, `add_mesh_array()`, plus `add_projected_obstruction(vertices, elevation, height, carve)`.
- `map_get_closest_point_to_segment()` and `map_get_closest_point_normal()` exist only in 3D (for example to find where a mouse ray hits the navmesh).

```gdscript
# file: nav/nav3d.gd
extends SceneTree
## Bakes a navigation mesh for a 20 x 20 m floor with a 4 x 4 m box in the middle,
## then asks for a path across the box.

func _initialize() -> void:
	var source := NavigationMeshSourceGeometryData3D.new()
	var floor_mesh := PlaneMesh.new()
	floor_mesh.size = Vector2(20, 20)
	source.add_mesh_array(floor_mesh.get_mesh_arrays(), Transform3D.IDENTITY)
	var box := BoxMesh.new()
	box.size = Vector3(4, 2, 4)
	source.add_mesh_array(box.get_mesh_arrays(), Transform3D(Basis.IDENTITY, Vector3(0, 1, 0)))

	var navmesh := NavigationMesh.new()
	navmesh.agent_radius = 0.5
	NavigationServer3D.bake_from_source_geometry_data(navmesh, source)
	print("baked: %d vertices, %d polygons" % [navmesh.get_vertices().size(), navmesh.get_polygon_count()])

	var region := NavigationRegion3D.new()
	region.navigation_mesh = navmesh
	root.add_child(region)
	run.call_deferred(region)

func run(region: NavigationRegion3D) -> void:
	await physics_frame
	await physics_frame
	var map := region.get_navigation_map()
	var raw := NavigationServer3D.map_get_path(map, Vector3(-6, 0, 0), Vector3(6, 0, 0), true)
	var path := NavigationServer3D.simplify_path(raw, 0.25)
	print("path: %d points, %d after simplify_path()" % [raw.size(), path.size()])
	var parts: PackedStringArray = []
	for p in path:
		parts.append("(%.1f, %.1f, %.1f)" % [p.x, p.y, p.z])
	print("simplified: ", ", ".join(parts))
	var on_top := NavigationServer3D.map_get_closest_point(map, Vector3(0, 5, 0))
	print("closest navmesh point above the box centre: (%.1f, %.1f, %.1f)" % [on_top.x, on_top.y, on_top.z])
	quit()
```

```console
$ godot --headless --no-header --path nav --script nav3d.gd
baked: 25 vertices, 21 polygons
path: 9 points, 4 after simplify_path()
simplified: (-6.0, 0.5, 0.0), (-2.2, 0.5, 2.8), (2.2, 0.5, 2.8), (6.0, 0.5, 0.0)
closest navmesh point above the box centre: (0.0, 2.5, 0.0)
```

The source geometry was added with `add_mesh_array(mesh.get_mesh_arrays(), transform)`. `add_mesh(mesh, transform)` also works, but it reads the triangles back from the `RenderingServer` (the GPU side) and prints a warning that this is slow at run time; for run-time baking, feed collision shapes or procedural arrays. The raw path had several points almost on top of each other around the corner (the funnel follows Recast's small polygons), so it was simplified. Note that the path is at y = 0.5, not 0: the baked mesh floats slightly above the source surface (a voxelization effect of up to a couple of `cell_height`s), and so do path points; agents snap to the floor through physics anyway.

The path walks around a corner of the box, keeping roughly the agent radius (0.5 m) away from it; the margin at the corner is not exact, because Recast simplifies the baked outline (`edge_max_error`) and works in 0.25 m cells. The top of the box is walkable too (it is a flat surface higher than `agent_max_climb`, so it is a separate, unconnected island), which is why the closest point above its centre is at y = 2.5 (the box top at 2, plus the same half-metre offset). If agents must not stand on obstacles, filter with `filter_ledge_spans`/`filter_low_hanging_obstacles`/`filter_walkable_low_height_spans`, or keep obstacles out of the walkable geometry by using `PARSED_GEOMETRY_STATIC_COLLIDERS` and collision layers.

The `NavigationAgent3D` loop is the same as in 2D, with `Vector3`:

```gdscript
extends CharacterBody3D

@export var speed := 4.0
@onready var agent: NavigationAgent3D = $NavigationAgent3D

func _physics_process(delta: float) -> void:
	if agent.is_navigation_finished():
		return
	var next := agent.get_next_path_position()
	var horizontal := (next - global_position) * Vector3(1, 0, 1)
	velocity.x = horizontal.normalized().x * speed
	velocity.z = horizontal.normalized().z * speed
	if not is_on_floor():
		velocity += get_gravity() * delta
	move_and_slide()
```

In the editor, a `NavigationRegion3D` bakes from its children with the **Bake NavigationMesh** button; `GridMap` items and `MeshLibrary` entries can carry their own navigation meshes (4.8 exposes them as `item/{index}/navigation_mesh` and `navigation_layers` properties of `MeshLibrary`).

## 24. TileMapLayer navigation

A `TileSet` can have **navigation layers** (in the TileSet editor: *Navigation Layers* in the inspector, then paint a navigation polygon on each tile in the *Paint* tab). Every `TileMapLayer` that uses the tile set then registers, for each painted cell, the tile's navigation polygon as part of a region on the world's navigation map. Paths work across the whole layer immediately; no baking step.

The catch: tile navigation polygons are **not shrunk by an agent radius**, so agents hug wall corners, and paths along tile edges have many points. For a precise result, bake a `NavigationRegion2D` from the tile map's *collision* shapes instead (the 2D source parser reads `TileMapLayer` collision; set `TileMapLayer.navigation_enabled = false` to stop the tiles' own navigation). Tile navigation is ideal for grid games where agents walk tile centres: use `PATH_POSTPROCESSING_EDGECENTERED`.

The example builds a tile set and a tile map in code (normally you paint both in the editor): one tile with a full-square navigation polygon, painted everywhere except a wall.

```gdscript
# file: nav/tiles.gd
extends SceneTree

const Level := preload("res://level.gd")
const TILE := 32

func _initialize() -> void:
	var tile_set := TileSet.new()
	tile_set.tile_size = Vector2i(TILE, TILE)
	tile_set.add_navigation_layer()
	tile_set.set_navigation_layer_layers(0, 1)

	var atlas := TileSetAtlasSource.new()
	var image := Image.create(TILE, TILE, false, Image.FORMAT_RGBA8)
	atlas.texture = ImageTexture.create_from_image(image)
	atlas.texture_region_size = Vector2i(TILE, TILE)
	tile_set.add_source(atlas, 0)
	atlas.create_tile(Vector2i.ZERO)
	var floor_nav := NavigationPolygon.new()
	var h := TILE / 2.0                      # polygon is relative to the tile centre
	floor_nav.vertices = PackedVector2Array([Vector2(-h, -h), Vector2(h, -h), Vector2(h, h), Vector2(-h, h)])
	floor_nav.add_polygon(PackedInt32Array([0, 1, 2, 3]))
	atlas.get_tile_data(Vector2i.ZERO, 0).set_navigation_polygon(0, floor_nav)

	var layer := TileMapLayer.new()
	layer.tile_set = tile_set
	var rows := [
		"..........",
		"..........",
		"....#.....",
		"....#.....",
		"....#.....",
		"....#.....",
	]
	for y in rows.size():
		for x in rows[y].length():
			if rows[y][x] == ".":
				layer.set_cell(Vector2i(x, y), 0, Vector2i.ZERO)
	root.add_child(layer)
	run.call_deferred(layer)

func run(layer: TileMapLayer) -> void:
	await physics_frame
	await physics_frame
	var map := layer.get_navigation_map()
	var from := layer.map_to_local(Vector2i(2, 4))
	var to := layer.map_to_local(Vector2i(7, 4))
	print("regions on the map: ", NavigationServer2D.map_get_regions(map).size())
	var params := NavigationPathQueryParameters2D.new()
	var result := NavigationPathQueryResult2D.new()
	params.map = map
	params.start_position = from
	params.target_position = to
	for mode: int in [NavigationPathQueryParameters2D.PATH_POSTPROCESSING_CORRIDORFUNNEL,
			NavigationPathQueryParameters2D.PATH_POSTPROCESSING_EDGECENTERED]:
		params.path_postprocessing = mode
		NavigationServer2D.query_path(params, result)
		var cells: PackedStringArray = []
		for p in result.path:
			cells.append(str(layer.local_to_map(p)))
		print("%s:\n  pixels %s\n  cells  %s" % ["funnel" if mode == 0 else "edge-centered",
			Level.fmt(result.path), " ".join(cells)])
	quit()
```

```console
$ godot --headless --no-header --path nav --script tiles.gd
regions on the map: 56
funnel:
  pixels [(80, 144), (96, 128), (112, 96), (128, 64), (160, 64), (192, 96), (224, 128), (240, 144)]
  cells  (2, 4) (3, 4) (3, 3) (4, 2) (5, 2) (6, 3) (7, 4) (7, 4)
edge-centered:
  pixels [(80, 144), (96, 144), (112, 128), (112, 96), (112, 64), (128, 48), (160, 48), (176, 64), (192, 80), (208, 96), (208, 128), (224, 144), (240, 144)]
  cells  (2, 4) (3, 4) (3, 4) (3, 3) (3, 2) (4, 1) (5, 1) (5, 2) (6, 2) (6, 3) (6, 4) (7, 4) (7, 4)
```

Every painted cell became its own region (56 of them), merged through their touching edges. The tile's polygon was given as explicit `vertices` and a polygon of indices: the older `make_polygons_from_outlines()` still works but is deprecated in favour of baking. The funnel path touches the wall's top corners exactly, because tile polygons have no agent radius, and it has extra bends: as the class reference warns, the funnel on tile layouts suffers “artificial corners” from the jagged corridor of square cells. The edge-centred path goes through the middle of each tile edge it crosses, the natural path for a grid game. `TileMapLayer.navigation_enabled` turns the layer's navigation on or off, and `navigation_visibility_mode` controls the debug drawing.

## 25. AStar2D and AStar3D

`AStar2D` and `AStar3D` are self-contained A* pathfinders over a **graph** you build: points with integer ids and positions, and connections between them. They have nothing to do with the navigation server and need no scene tree; they are `RefCounted` objects you can use anywhere, also on a thread. Use them for waypoint networks, room graphs, road maps, hex grids, or any “nodes and edges” world.

How A* works, in one paragraph: it explores the graph from the start, always expanding the point with the lowest `g + h`, where `g` is the cost of the best known route from the start and `h` is a *heuristic* estimate of the remaining cost to the goal. If `h` never overestimates (for example the straight-line distance), A* finds the cheapest path, and it explores far fewer points than a blind search.

The API in short: `add_point(id, position, weight_scale = 1.0)`, `connect_points(id, to_id, bidirectional = true)`, `disconnect_points()`, `remove_point()`, `set_point_disabled(id)` (temporarily unusable, for a closed door), `get_id_path(from_id, to_id, allow_partial_path = false)` and `get_point_path(...)` (positions), `get_closest_point(position)` (snap a world position to the graph), `get_closest_position_in_segment(position)`, `get_available_point_id()`. A point's `weight_scale` multiplies the cost of *entering* it.

```ini
; file: ai/project.godot
config_version=5

[application]

config/name="G11 AI"
```

```gdscript
# file: ai/waypoints.gd
extends SceneTree
## A small town as a waypoint graph:
##
##   Gate(0) ──── Market(1) ──── Temple(2)
##      │            │               │
##   Farm(3) ──── Well(4) ──────── Tower(5)
##                   │
##                Mine(6)

const NAMES := ["Gate", "Market", "Temple", "Farm", "Well", "Tower", "Mine"]

func _initialize() -> void:
	var astar := AStar2D.new()
	var positions := [Vector2(0, 0), Vector2(100, 0), Vector2(200, 0),
		Vector2(0, 100), Vector2(100, 100), Vector2(200, 100), Vector2(100, 200)]
	for id in positions.size():
		astar.add_point(id, positions[id])
	for pair: Array in [[0, 1], [1, 2], [0, 3], [1, 4], [2, 5], [3, 4], [4, 5], [4, 6]]:
		astar.connect_points(pair[0], pair[1])

	show(astar, "Farm -> Tower", 3, 5)
	astar.set_point_weight_scale(4, 5.0)          # the Well square is crowded on market day
	show(astar, "crowded Well", 3, 5)
	astar.set_point_disabled(1)                   # ...and the Market is closed
	show(astar, "Market closed too", 3, 5)
	astar.set_point_disabled(1, false)
	astar.set_point_weight_scale(4, 1.0)
	astar.disconnect_points(4, 6)                 # the mine road collapsed
	show(astar, "Gate -> Mine", 0, 6)
	print("  with allow_partial_path: ", names_of(astar.get_id_path(0, 6, true)))
	print("closest waypoint to (180, 120): ", NAMES[astar.get_closest_point(Vector2(180, 120))])
	print("closest position on any road to (150, 40): ", astar.get_closest_position_in_segment(Vector2(150, 40)))
	quit()

func show(astar: AStar2D, title: String, from: int, to: int) -> void:
	print("%-18s %s" % [title + ":", names_of(astar.get_id_path(from, to))])

func names_of(ids: PackedInt64Array) -> String:
	if ids.is_empty():
		return "(no path)"
	var parts: PackedStringArray = []
	for id in ids:
		parts.append(NAMES[id])
	return " > ".join(parts)
```

```console
$ godot --headless --no-header --path ai --script waypoints.gd
Farm -> Tower:     Farm > Well > Tower
crowded Well:      Farm > Gate > Market > Temple > Tower
Market closed too: Farm > Well > Tower
Gate -> Mine:      (no path)
  with allow_partial_path: Gate > Farm > Well
closest waypoint to (180, 120): Tower
closest position on any road to (150, 40): (150.0, 0.0)
```

From the Farm the direct way to the Tower goes through the Well (200 units). With the Well's weight at 5, entering it costs 500, so the 400-unit detour over the Gate, the Market and the Temple wins. With the Market also disabled, the detour no longer exists, and the expensive Well is the only way left. Disabling keeps the point and its connections, so re-enabling is instant. With `allow_partial_path = true`, an unreachable target returns the path to the reachable point *closest to the target* (here the Well, right above the Mine) instead of an empty array, which is usually what a game wants (“walk as close as you can”).

### Custom costs: subclassing

The cost between two connected points is the distance times the weight of the point entered, and the heuristic is the distance to the goal. To change either, extend the class and override `_compute_cost(from_id, to_id)` and `_estimate_cost(from_id, end_id)`. Typical reasons: Manhattan distance for 4-way movement, one-way slopes that are expensive uphill, terrain types stored in your own dictionary. In 4.x, `_estimate_cost` must not overestimate if you want optimal paths.

```gdscript
# file: ai/hills.gd
extends SceneTree
## Walking uphill costs three times as much as walking downhill.

class HillAStar extends AStar3D:
	func _compute_cost(from_id: int, to_id: int) -> float:
		var a := get_point_position(from_id)
		var b := get_point_position(to_id)
		var climb := maxf(b.y - a.y, 0.0)
		return a.distance_to(b) + climb * 3.0

	func _estimate_cost(from_id: int, end_id: int) -> float:
		return get_point_position(from_id).distance_to(get_point_position(end_id))

func _initialize() -> void:
	var plain := AStar3D.new()
	var hills := HillAStar.new()
	for astar: AStar3D in [plain, hills]:
		astar.add_point(0, Vector3(0, 0, 0))     # valley A
		astar.add_point(1, Vector3(10, 8, 0))    # over the pass (short, steep)
		astar.add_point(2, Vector3(10, 0, 12))   # around the hill (long, flat)
		astar.add_point(3, Vector3(20, 0, 0))    # valley B
		for pair: Array in [[0, 1], [1, 3], [0, 2], [2, 3]]:
			astar.connect_points(pair[0], pair[1])
	print("plain AStar3D: ", plain.get_id_path(0, 3))
	print("HillAStar:     ", hills.get_id_path(0, 3))
	quit()
```

```console
$ godot --headless --no-header --path ai --script hills.gd
plain AStar3D: [0, 1, 3]
HillAStar:     [0, 2, 3]
```

Over the pass is 25.6 units long, around the hill 31.2: the plain version takes the pass. With uphill costing extra, climbing 8 units adds 24 and the flat detour wins.

Practical notes:

- Ids are `int` (64-bit) and do not need to be consecutive, but `reserve_space(n)` helps when you add many. A common trick for grids is `id = x + y * width`.
- `AStar2D.neighbor_filter_enabled` together with an override of `_filter_neighbor(from_id, neighbor_id)` lets you skip neighbours dynamically (for example a door that only some units can open) without disconnecting points.
- Paths are computed synchronously. For hundreds of agents, cache paths, compute them over several frames, or move the work to a thread ([guide 12](12-networking-multiplayer-and-threads.md)); an `AStar2D` object is not thread-safe while you modify it.

## 26. AStarGrid2D

`AStarGrid2D` is A* specialised for a rectangular grid. You do not add points or connections: you set a `region` (or `size`) and `cell_size`, call `update()`, and mark cells solid or weighted. It is the right tool for tile-based games, and much faster and simpler than building an `AStar2D` for a grid.

Its settings:

| Property | Values |
|---|---|
| `region` (`Rect2i`), `cell_size`, `offset`, `cell_shape` | the grid; `CELL_SHAPE_SQUARE`, `CELL_SHAPE_ISOMETRIC_RIGHT`, `CELL_SHAPE_ISOMETRIC_DOWN` (point positions for isometric maps) |
| `diagonal_mode` | `DIAGONAL_MODE_ALWAYS` (default), `DIAGONAL_MODE_NEVER`, `DIAGONAL_MODE_AT_LEAST_ONE_WALKABLE`, `DIAGONAL_MODE_ONLY_IF_NO_OBSTACLES` |
| `default_compute_heuristic`, `default_estimate_heuristic` | `HEURISTIC_EUCLIDEAN` (default), `HEURISTIC_MANHATTAN`, `HEURISTIC_OCTILE`, `HEURISTIC_CHEBYSHEV` |
| `jumping_enabled` | jump point search: much faster on open grids, ignores weights |

Changing `region`, `cell_size`, `diagonal_mode`... marks the grid *dirty* (`is_dirty()`); call `update()` before the next query, which also **clears all solid cells and weights**, so set those afterwards. `set_point_solid(cell)`, `fill_solid_region(rect)`, `set_point_weight_scale(cell, w)`, `fill_weight_scale_region(rect, w)` work on a valid grid. `get_id_path(from, to, allow_partial_path)` returns cells (`Vector2i`), `get_point_path()` returns positions (cell corner + `offset`; use `offset = cell_size / 2` to get cell centres).

The example loads a map from ASCII art (`#` wall, `~` swamp) and prints the path for each diagonal mode on the map:

```gdscript
# file: ai/grid.gd
extends SceneTree

const MAP := [
	"S.#.......",
	".#..#.....",
	"....#.##..",
	"..###..#..",
	"......##.G",
]

func build() -> AStarGrid2D:
	var grid := AStarGrid2D.new()
	grid.region = Rect2i(0, 0, MAP[0].length(), MAP.size())
	grid.cell_size = Vector2(16, 16)
	grid.update()                                  # must come before set_point_solid
	for y in MAP.size():
		for x in MAP[y].length():
			match MAP[y][x]:
				"#": grid.set_point_solid(Vector2i(x, y))
				"~": grid.set_point_weight_scale(Vector2i(x, y), 4.0)
	return grid

func find(ch: String) -> Vector2i:
	for y in MAP.size():
		var x: int = MAP[y].find(ch)
		if x >= 0:
			return Vector2i(x, y)
	return Vector2i(-1, -1)

func draw(path: Array[Vector2i]) -> void:
	var rows: Array[String] = []
	for line: String in MAP:
		rows.append(line)
	for cell in path:
		if MAP[cell.y][cell.x] == ".":
			rows[cell.y][cell.x] = "o"
	for line in rows:
		print("    ", line)

func _initialize() -> void:
	var start := find("S")
	var goal := find("G")
	var modes := {
		"ALWAYS": AStarGrid2D.DIAGONAL_MODE_ALWAYS,
		"NEVER": AStarGrid2D.DIAGONAL_MODE_NEVER,
		"AT_LEAST_ONE_WALKABLE": AStarGrid2D.DIAGONAL_MODE_AT_LEAST_ONE_WALKABLE,
		"ONLY_IF_NO_OBSTACLES": AStarGrid2D.DIAGONAL_MODE_ONLY_IF_NO_OBSTACLES,
	}
	for name: String in modes:
		var grid := build()
		grid.diagonal_mode = modes[name]
		grid.update()                              # diagonal_mode made the grid dirty...
		grid = rebuild_cells(grid)                 # ...and update() cleared the walls
		var path := grid.get_id_path(start, goal)
		print("DIAGONAL_MODE_%s: %d steps" % [name, path.size() - 1])
		draw(path)
	quit()

func rebuild_cells(grid: AStarGrid2D) -> AStarGrid2D:
	for y in MAP.size():
		for x in MAP[y].length():
			if MAP[y][x] == "#":
				grid.set_point_solid(Vector2i(x, y))
	return grid
```

```console
$ godot --headless --no-header --path ai --script grid.gd
DIAGONAL_MODE_ALWAYS: 10 steps
    So#.ooo...
    .#oo#..o..
    ....#.##o.
    ..###..#.o
    ......##.G
DIAGONAL_MODE_NEVER: 17 steps
    S.#oooo...
    o#.o#.ooo.
    oooo#.##o.
    ..###..#oo
    ......##.G
DIAGONAL_MODE_AT_LEAST_ONE_WALKABLE: 11 steps
    S.#.o.....
    o#.o#ooo..
    .oo.#.##o.
    ..###..#.o
    ......##.G
DIAGONAL_MODE_ONLY_IF_NO_OBSTACLES: 14 steps
    S.#ooo....
    o#.o#.ooo.
    ooo.#.##o.
    ..###..#.o
    ......##.G
```

Read the four maps side by side:

- `ALWAYS` takes diagonals even between two walls: in the first row, the path steps from (1, 0) to (2, 1), squeezing between the walls at (2, 0) and (1, 1). On a grid that is “cutting corners through walls”, which a character with a body cannot do.
- `NEVER` moves only in four directions: more steps, no diagonals.
- `AT_LEAST_ONE_WALKABLE` allows a diagonal if at least one of the two orthogonal neighbours is free (no squeezing between two walls, but corner cutting along one wall is allowed).
- `ONLY_IF_NO_OBSTACLES` allows a diagonal only if both orthogonal neighbours are free: the usual choice for characters, since they never clip a corner.

Also note the trap in the code: `update()` resets solid cells, so the example re-applies them after changing the mode. In a real game, set `diagonal_mode` *before* the first `update()`.

### Heuristics, weights, jumping and partial paths

Use the heuristic that matches the movement: `MANHATTAN` for 4-way movement, `OCTILE` for 8-way movement where diagonals cost √2, `CHEBYSHEV` where diagonals cost the same as straight steps, `EUCLIDEAN` for “as the crow flies”. `default_compute_heuristic` is the cost of a step, `default_estimate_heuristic` the guess of the remaining cost. Weights make cells more expensive to enter, which agents then avoid if a detour is cheap enough. `jumping_enabled` switches to **jump point search**, which skips over runs of open cells and is several times faster on big open maps, but it ignores weights.

```gdscript
# file: ai/grid_more.gd
extends SceneTree

const MAP := [
	"S...~~~~...",
	"....~~~~...",
	"....~~~~...",
	"...........",
	"...######..",
	"...#....#.G",
]

func build() -> AStarGrid2D:
	var grid := AStarGrid2D.new()
	grid.region = Rect2i(0, 0, MAP[0].length(), MAP.size())
	grid.diagonal_mode = AStarGrid2D.DIAGONAL_MODE_ONLY_IF_NO_OBSTACLES
	grid.default_compute_heuristic = AStarGrid2D.HEURISTIC_OCTILE
	grid.default_estimate_heuristic = AStarGrid2D.HEURISTIC_OCTILE
	grid.update()
	for y in MAP.size():
		for x in MAP[y].length():
			match MAP[y][x]:
				"#": grid.set_point_solid(Vector2i(x, y))
				"~": grid.set_point_weight_scale(Vector2i(x, y), 5.0)
	return grid

func draw(path: Array[Vector2i]) -> void:
	var rows: Array[String] = []
	for line: String in MAP:
		rows.append(line)
	for cell in path:
		var ch: String = MAP[cell.y][cell.x]
		if ch in [".", "~"]:
			rows[cell.y][cell.x] = "o" if ch == "." else "*"
	for line in rows:
		print("    ", line)

func _initialize() -> void:
	var start := Vector2i(0, 0)
	var goal := Vector2i(10, 0)
	var grid := build()
	print("weighted swamp (~ costs 5x), path avoids it:")
	draw(grid.get_id_path(start, goal))
	grid.jumping_enabled = true
	print("jumping_enabled: faster search, but weights are ignored:")
	draw(grid.get_id_path(start, goal))
	grid.jumping_enabled = false
	print("goal walled in -> empty path: ", grid.get_id_path(start, Vector2i(5, 5)))
	var partial := grid.get_id_path(start, Vector2i(5, 5), true)
	print("allow_partial_path: ends at ", partial[-1], " (closest reachable cell)")
	grid.offset = Vector2(8, 8)
	grid.cell_size = Vector2(16, 16)
	grid.update()
	print("point path with offset = half a cell: ", grid.get_point_path(Vector2i(0, 0), Vector2i(2, 0)))
	quit()
```

```console
$ godot --headless --no-header --path ai --script grid_more.gd
weighted swamp (~ costs 5x), path avoids it:
    So..~~~~..o
    ..o.~~~~.o.
    ...o~~~~o..
    ....oooo...
    ...######..
    ...#....#.G
jumping_enabled: faster search, but weights are ignored:
    S...~~~~..o
    ....~~~~...
    ....~~~~...
    ...........
    ...######..
    ...#....#.G
goal walled in -> empty path: []
allow_partial_path: ends at (5, 3) (closest reachable cell)
point path with offset = half a cell: [(8.0, 8.0), (24.0, 8.0), (40.0, 8.0)]
```

The weighted path went around the swamp (a `*` would mark a swamp cell on the path; there is none). With jumping enabled the result looks almost empty: jump point search returns only the *jump points*, the cells where the path changes direction, and here that is just the start and the goal, a straight line right through the swamp. Interpolate between the points yourself if you need every cell. The goal at (5, 5) is enclosed by walls, so the normal query returns an empty array; with `allow_partial_path` you get a path to the reachable cell closest to it. And the last line shows another `update()` trap: after changing `cell_size` and calling `update()`, the grid is reset, which is fine here because only positions were needed.

To use `AStarGrid2D` with a `TileMapLayer`, set `region` to `layer.get_used_rect()`, `cell_size` to the tile size, mark cells solid from tile custom data (for example a `walkable` boolean layer in the `TileSet`, read with `layer.get_cell_tile_data(cell).get_custom_data("walkable")`), and convert between cells and positions with `layer.map_to_local()` / `layer.local_to_map()`.

## 27. Steering behaviors

Pathfinding answers “which way”; **steering** answers “how do I move right now” in a way that looks natural. Steering behaviors (Craig Reynolds, 1999) treat each agent as a simple vehicle with a position, a velocity, a maximum speed and a maximum *steering force*. Each behavior computes a *desired velocity*; the steering force is the change needed to get there, `(desired - velocity) / reaction_time`, clamped to `max_force`. Because the force is limited, agents accelerate, turn and brake smoothly instead of snapping.

| Behavior | Desired velocity |
|---|---|
| **Seek** | full speed towards the target |
| **Flee** | full speed away from the target (often only within a panic radius) |
| **Arrive** | like seek, but slows down inside a *slowing radius* so it stops on the target instead of overshooting |
| **Wander** | towards a point on a small circle projected in front of the agent, whose angle drifts randomly: smooth, organic random movement |
| **Separation** | away from nearby neighbours, stronger the closer they are (crowds, flocks) |
| **Pursuit / evade** | seek / flee the target's *predicted* position (position + velocity × time) |
| **Path following** | seek the next point of a path (what `NavigationAgent2D` gives you) |

Behaviors combine by **weighted sum** of their forces (separation × 1.5 + seek × 1.0 ...), or by priority (use the first one that returns a non-zero force). The vehicle then integrates: `velocity += force * delta`, clamp to `max_speed`, `position += velocity * delta`. With a `CharacterBody2D`, the last step is `move_and_slide()`.

The implementation is pure math, so it can be tested without any scene. All randomness uses a seeded `RandomNumberGenerator`, so the output is the same on every run:

```gdscript
# file: ai/steering.gd
extends RefCounted
## Steering behaviors for a 2D vehicle. All methods return a steering force.

var position := Vector2.ZERO
var velocity := Vector2.ZERO
var max_speed := 100.0
var max_force := 400.0       # maximum acceleration, px/s²
var reaction_time := 0.25    # how fast the velocity follows the desired velocity
var wander_angle := 0.0

## The core of every behavior: steer from the current to the desired velocity.
func steer_towards(desired: Vector2) -> Vector2:
	return ((desired - velocity) / reaction_time).limit_length(max_force)

func seek(target: Vector2) -> Vector2:
	return steer_towards(position.direction_to(target) * max_speed)

func flee(threat: Vector2, panic_radius: float = 150.0) -> Vector2:
	if position.distance_to(threat) > panic_radius:
		return Vector2.ZERO
	return steer_towards(threat.direction_to(position) * max_speed)

func arrive(target: Vector2, slowing_radius: float = 80.0) -> Vector2:
	var to_target := target - position
	var distance := to_target.length()
	if distance < 0.5:
		return steer_towards(Vector2.ZERO)                # brake
	var speed := max_speed * minf(distance / slowing_radius, 1.0)
	return steer_towards(to_target / distance * speed)

func wander(rng: RandomNumberGenerator, distance: float = 60.0, radius: float = 30.0, jitter: float = 0.6) -> Vector2:
	wander_angle += rng.randf_range(-jitter, jitter)
	var heading := velocity.normalized() if velocity.length() > 0.1 else Vector2.RIGHT
	var circle_centre := position + heading * distance
	var target := circle_centre + Vector2.from_angle(wander_angle) * radius
	return seek(target)

func separation(neighbours: Array, radius: float = 40.0) -> Vector2:
	var push := Vector2.ZERO
	for other in neighbours:
		if other == self:
			continue
		var away: Vector2 = position - other.position
		var d := away.length()
		if d > 0.0 and d < radius:
			push += away / d * (radius - d) / radius      # stronger when closer
	if push == Vector2.ZERO:
		return Vector2.ZERO
	return steer_towards(push.normalized() * max_speed)

func integrate(force: Vector2, delta: float) -> void:
	velocity = (velocity + force * delta).limit_length(max_speed)
	position += velocity * delta
```

```gdscript
# file: ai/steering_demo.gd
extends SceneTree

const Steering := preload("res://steering.gd")

const DT := 1.0 / 60.0

func _initialize() -> void:
	print("== seek vs arrive, target at x=200 (printed every 0.5 s)")
	var seeker := Steering.new()
	var arriver := Steering.new()
	var target := Vector2(200, 0)
	for step in 241:
		if step % 30 == 0:
			print("  t=%.1f  seek x=%6.1f v=%6.1f   arrive x=%6.1f v=%5.1f" % [step * DT,
				seeker.position.x, seeker.velocity.x, arriver.position.x, arriver.velocity.x])
		seeker.integrate(seeker.seek(target), DT)
		arriver.integrate(arriver.arrive(target), DT)

	print("== flee: a rabbit 100 px from a fox, panic radius 150")
	var rabbit := Steering.new()
	rabbit.position = Vector2(100, 0)
	for step in 121:
		if step % 30 == 0:
			print("  t=%.1f  distance from fox %.0f" % [step * DT, rabbit.position.length()])
		rabbit.integrate(rabbit.flee(Vector2.ZERO), DT)

	print("== wander (seeded): positions every second")
	var rng := RandomNumberGenerator.new()
	rng.seed = 42
	var wanderer := Steering.new()
	wanderer.velocity = Vector2(50, 0)
	var trail: PackedStringArray = []
	for step in 301:
		if step % 60 == 0:
			trail.append(str(Vector2i(wanderer.position.round())))
		wanderer.integrate(wanderer.wander(rng), DT)
	print("  ", " ".join(trail))

	print("== separation + seek: 3 agents start on top of each other")
	var crowd: Array[Steering] = []
	for i in 3:
		var s := Steering.new()
		s.position = Vector2(i * 2.0, 0)          # almost the same spot
		crowd.append(s)
	for step in 181:
		for s in crowd:
			var force := s.separation(crowd) * 1.5 + s.arrive(Vector2(100, 0)) * 0.5
			s.integrate(force, DT)
	var gaps: PackedStringArray = []
	for i in 3:
		gaps.append("%.0f" % crowd[i].position.distance_to(crowd[(i + 1) % 3].position))
	print("  after 3 s, distances between the agents: ", ", ".join(gaps))
	quit()
```

The demo loads `steering.gd` with `preload()` into a constant and uses the constant as a type. The scripts of this part do that instead of `class_name` on purpose: a `class_name` is registered in the project's *global class cache*, which the editor builds when it opens the project. A project that has never been opened in the editor does not have it yet, and a script that uses the name fails with `Could not find type "Steering" in the current scope` (`godot --headless --path ai --import` builds the cache from the command line). In your own projects, which you open in the editor, `class_name` is the more convenient choice.

```console
$ godot --headless --no-header --path ai --script steering_demo.gd
== seek vs arrive, target at x=200 (printed every 0.5 s)
  t=0.0  seek x=   0.0 v=   0.0   arrive x=   0.0 v=  0.0
  t=0.5  seek x=  29.6 v=  87.4   arrive x=  29.6 v= 87.4
  t=1.0  seek x=  77.0 v=  98.4   arrive x=  77.0 v= 98.4
  t=1.5  seek x= 126.7 v=  99.8   arrive x= 126.7 v= 99.0
  t=2.0  seek x= 176.7 v= 100.0   arrive x= 167.7 v= 61.9
  t=2.5  seek x= 211.6 v=  -6.7   arrive x= 188.8 v= 26.7
  t=3.0  seek x= 194.9 v=  22.2   arrive x= 197.0 v=  9.1
  t=3.5  seek x= 197.8 v= -11.9   arrive x= 199.5 v=  2.4
  t=4.0  seek x= 198.2 v=  13.9   arrive x= 200.0 v=  0.3
== flee: a rabbit 100 px from a fox, panic radius 150
  t=0.0  distance from fox 100
  t=0.5  distance from fox 130
  t=1.0  distance from fox 177
  t=1.5  distance from fox 224
  t=2.0  distance from fox 272
== wander (seeded): positions every second
  (0, 0) (77, -35) (141, -105) (192, -184) (228, -267) (259, -357)
== separation + seek: 3 agents start on top of each other
  after 3 s, distances between the agents: 41, 41, 83
```

What the numbers show:

- **Seek overshoots**: it arrives at full speed, passes x = 200 (211.6 at 2.5 s), turns around, and keeps jittering around the target. **Arrive** starts braking 80 px before the target and settles on x = 200 with almost zero velocity.
- **Flee** only acts inside the panic radius: the rabbit accelerates away until it is 150 px from the fox, then stops steering and coasts on at the speed it has (add friction, or *arrive* at a safe spot, to stop it).
- **Wander** produces a smooth, meandering trail, the same on every run thanks to the seed.
- **Separation** pushed the three agents apart while *arrive* pulled them to the same target: they settle in a row about 41 px apart, just outside the 40 px separation radius, instead of stacking on one point.

## 28. Finite state machines

A **finite state machine** (FSM) models behavior as a set of **states** (patrol, chase, attack, flee) and **transitions** between them (sees player → chase). At any moment exactly one state is active, and only its logic runs. FSMs are the most common structure for game AI because they are easy to read, debug and tune. Their weakness is growth: with many states, the transitions multiply. Hierarchical state machines (states that contain sub-machines) and behavior trees (section 29) are the answers.

### Enum-based

For a handful of states, an `enum` and a `match` in one script are perfectly fine. The important habit is to change state only through one function, so that *enter* and *exit* logic has a single place:

```gdscript
# file: ai/fsm_enum.gd
extends SceneTree
## A turret: IDLE -> (target in range) -> AIM -> (aimed for 0.5 s) -> FIRE -> (reloaded) -> AIM/IDLE

enum State { IDLE, AIM, FIRE }

var state := State.IDLE
var state_time := 0.0
var target_in_range := false
var shots := 0

func change_state(new_state: State) -> void:
	if new_state == state:
		return
	print("  t=%.2f  %s -> %s" % [time, State.keys()[state], State.keys()[new_state]])
	# exit logic of the old state would go here
	state = new_state
	state_time = 0.0
	if state == State.FIRE:            # enter logic
		shots += 1

func update(delta: float) -> void:
	state_time += delta
	match state:
		State.IDLE:
			if target_in_range:
				change_state(State.AIM)
		State.AIM:
			if not target_in_range:
				change_state(State.IDLE)
			elif state_time >= 0.5:
				change_state(State.FIRE)
		State.FIRE:
			if state_time >= 0.25:     # reload time
				change_state(State.AIM if target_in_range else State.IDLE)

var time := 0.0

func _initialize() -> void:
	var dt := 0.05
	for step in 40:                     # 2 seconds of simulated time
		time = step * dt
		target_in_range = time >= 0.2 and time < 1.6
		update(dt)
	print("shots fired: ", shots)
	quit()
```

```console
$ godot --headless --no-header --path ai --script fsm_enum.gd
  t=0.20  IDLE -> AIM
  t=0.75  AIM -> FIRE
  t=1.00  FIRE -> AIM
  t=1.55  AIM -> FIRE
  t=1.80  FIRE -> IDLE
shots fired: 2
```

### Node-based, with signals

When states get bigger, give each state its own script, as a child node of a `StateMachine` node. Each state implements `enter()`, `exit()`, `physics_update(delta)` and asks for transitions by emitting a signal instead of knowing the other states. The machine owns the switching. The structure is visible in the scene tree, each state is small, and states can be reused between characters.

```gdscript
# file: ai/state.gd
extends Node
## Base class for one state of a StateMachine.

signal transition_requested(new_state: StringName)

## Set by the StateMachine: the node the states control.
var actor: Node

func enter(_previous: StringName) -> void:
	pass

func exit() -> void:
	pass

func physics_update(_delta: float) -> void:
	pass
```

```gdscript
# file: ai/state_machine.gd
extends Node
## Runs one child State at a time.

const State := preload("res://state.gd")

signal state_changed(from: StringName, to: StringName)

@export var initial_state: Node
var current: State

func _ready() -> void:
	for child in get_children():
		var state := child as State
		state.actor = owner
		state.transition_requested.connect(_on_transition_requested)
	current = initial_state as State
	current.enter(&"")

func _physics_process(delta: float) -> void:
	current.physics_update(delta)

func _on_transition_requested(new_state: StringName) -> void:
	var next := get_node_or_null(NodePath(new_state)) as State
	if next == null or next == current:
		return
	var previous := current.name
	current.exit()
	current = next
	current.enter(previous)
	state_changed.emit(previous, current.name)
```

```gdscript
# file: ai/states/idle.gd
extends "res://state.gd"

func physics_update(_delta: float) -> void:
	if actor.hungry >= 3:
		transition_requested.emit(&"Eat")
	elif actor.noise_heard:
		transition_requested.emit(&"Investigate")
```

```gdscript
# file: ai/states/eat.gd
extends "res://state.gd"

func enter(_previous: StringName) -> void:
	actor.hungry = 0

func physics_update(_delta: float) -> void:
	transition_requested.emit(&"Idle")
```

```gdscript
# file: ai/states/investigate.gd
extends "res://state.gd"

var time_left := 0.0

func enter(_previous: StringName) -> void:
	time_left = 0.5
	actor.noise_heard = false

func physics_update(delta: float) -> void:
	time_left -= delta
	if time_left <= 0.0:
		transition_requested.emit(&"Idle")
```

```gdscript
# file: ai/villager.gd
extends Node

var hungry := 0
var noise_heard := false

func _ready() -> void:
	$StateMachine.state_changed.connect(func(from: StringName, to: StringName) -> void:
		print("  tick %3d: %s -> %s" % [Engine.get_physics_frames(), from, to]))
```

```ini
; file: ai/villager.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://villager.gd" id="1"]
[ext_resource type="Script" path="res://state_machine.gd" id="2"]
[ext_resource type="Script" path="res://states/idle.gd" id="3"]
[ext_resource type="Script" path="res://states/eat.gd" id="4"]
[ext_resource type="Script" path="res://states/investigate.gd" id="5"]

[node name="Villager" type="Node"]
script = ExtResource("1")

[node name="StateMachine" type="Node" parent="." node_paths=PackedStringArray("initial_state")]
script = ExtResource("2")
initial_state = NodePath("Idle")

[node name="Idle" type="Node" parent="StateMachine"]
script = ExtResource("3")

[node name="Eat" type="Node" parent="StateMachine"]
script = ExtResource("4")

[node name="Investigate" type="Node" parent="StateMachine"]
script = ExtResource("5")
```

The `.tscn` shows how an exported node reference is stored: `node_paths=PackedStringArray("initial_state")` on the node header tells the loader that `initial_state` is a `NodePath` to resolve into a node. The driver script feeds the villager some events:

```gdscript
# file: ai/fsm_nodes.gd
extends SceneTree

func _initialize() -> void:
	var villager := (load("res://villager.tscn") as PackedScene).instantiate()
	root.add_child(villager)
	run.call_deferred(villager)

func run(villager: Node) -> void:
	for tick in 90:
		match tick:
			10: villager.noise_heard = true
			20, 25, 30: villager.hungry += 1
			60: villager.noise_heard = true
		await physics_frame
	quit()
```

```console
$ godot --headless --no-header --fixed-fps 60 --path ai --script fsm_nodes.gd
  tick  11: Idle -> Investigate
  tick  42: Investigate -> Idle
  tick  43: Idle -> Eat
  tick  44: Eat -> Idle
  tick  61: Idle -> Investigate
```

The *Investigate* state lasted 0.5 s (about 30 ticks at 60 fps), *Eat* lasted one tick. The states extend the base script by path (`extends "res://state.gd"`); with `class_name State` in `state.gd` you would write `extends State`.

Variations you will meet: a **pushdown automaton** keeps a stack of states, so “stunned” can be pushed on top of “chase” and popped back; a **hierarchical** machine nests a whole machine inside a state (“combat” contains aim/fire/reload). `AnimationTree`'s state machine ([guide 10](10-animation-and-audio.md)) is for animations, not for AI, but an AI state often requests an animation state with `travel()`.

## 29. Behavior trees

A **behavior tree** (BT) organizes decisions as a tree that is evaluated (“ticked”) from the root, many times per second. Each node returns one of three statuses: **SUCCESS**, **FAILURE** or **RUNNING** (still busy, tick me again). The building blocks:

- **Leaves**: *conditions* (is the player visible? → SUCCESS/FAILURE) and *actions* (move to X → RUNNING until there, then SUCCESS).
- **Sequence** (→): ticks children in order; stops and returns the first FAILURE or RUNNING; SUCCESS if all succeed. “Do A, then B, then C.”
- **Selector** (?, also called fallback): ticks children in order; returns the first SUCCESS or RUNNING; FAILURE if all fail. “Try A, else B, else C.”
- **Decorators**: one child, change its result (inverter, repeat, cooldown, timeout).

A selector of sequences reads like a priority list, top priority first. Re-evaluating from the root every tick makes the tree **reactive**: when the player appears, the “chase” branch wins on the next tick, without any explicit transition. That is the main advantage over FSMs, at the cost of being harder to read for small behaviors.

A minimal implementation fits in one file. A **blackboard** (here a `Dictionary`) is the shared memory the leaves read and write:

```gdscript
# file: ai/bt.gd
extends RefCounted
## A tiny behavior tree library.

enum Status { SUCCESS, FAILURE, RUNNING }

class BTNode:
	var name := ""
	func tick(_bb: Dictionary) -> Status:
		return Status.FAILURE

class Sequence extends BTNode:
	var children: Array[BTNode] = []
	func _init(n: String, c: Array[BTNode]) -> void:
		name = n
		children = c
	func tick(bb: Dictionary) -> Status:
		for child in children:
			var s := child.tick(bb)
			if s != Status.SUCCESS:
				return s
		return Status.SUCCESS

class Selector extends BTNode:
	var children: Array[BTNode] = []
	func _init(n: String, c: Array[BTNode]) -> void:
		name = n
		children = c
	func tick(bb: Dictionary) -> Status:
		for child in children:
			var s := child.tick(bb)
			if s != Status.FAILURE:
				return s
		return Status.FAILURE

class Condition extends BTNode:
	var test: Callable
	func _init(n: String, t: Callable) -> void:
		name = n
		test = t
	func tick(bb: Dictionary) -> Status:
		return Status.SUCCESS if test.call(bb) else Status.FAILURE

class Action extends BTNode:
	var run: Callable           # returns a Status
	func _init(n: String, r: Callable) -> void:
		name = n
		run = r
	func tick(bb: Dictionary) -> Status:
		var s: Status = run.call(bb)
		if bb.get("last_action", "") != name:
			print("    tick %2d: %s" % [bb.tick, name])
			bb.last_action = name
		return s

class Inverter extends BTNode:
	var child: BTNode
	func _init(c: BTNode) -> void:
		child = c
		name = "not " + c.name
	func tick(bb: Dictionary) -> Status:
		match child.tick(bb):
			Status.SUCCESS: return Status.FAILURE
			Status.FAILURE: return Status.SUCCESS
		return Status.RUNNING
```

A guard's tree: flee when badly hurt, attack when close, chase when the player is visible, otherwise patrol:

```text
Selector "root"
├── Sequence "flee"     : [low health?]  → [run away]
├── Sequence "attack"   : [player close?] → [strike]
├── Sequence "chase"    : [player visible?] → [move to player]
└── Action  "patrol"
```

```gdscript
# file: ai/bt_demo.gd
extends SceneTree

const BT := preload("res://bt.gd")

func build() -> BT.BTNode:
	return BT.Selector.new("root", [
		BT.Sequence.new("flee", [
			BT.Condition.new("low health?", func(bb: Dictionary) -> bool: return bb.health < 30),
			BT.Action.new("run away", func(_bb: Dictionary) -> BT.Status: return BT.Status.RUNNING),
		]),
		BT.Sequence.new("attack", [
			BT.Condition.new("player close?", func(bb: Dictionary) -> bool: return bb.distance < 2.0),
			BT.Action.new("strike", func(bb: Dictionary) -> BT.Status:
				bb.health -= 15          # the player hits back
				return BT.Status.SUCCESS),
		]),
		BT.Sequence.new("chase", [
			BT.Condition.new("player visible?", func(bb: Dictionary) -> bool: return bb.visible),
			BT.Action.new("move to player", func(bb: Dictionary) -> BT.Status:
				bb.distance = maxf(bb.distance - 1.0, 0.0)
				return BT.Status.RUNNING),
		]),
		BT.Action.new("patrol", func(_bb: Dictionary) -> BT.Status: return BT.Status.RUNNING),
	] as Array[BT.BTNode])

func _initialize() -> void:
	var tree := build()
	var bb := {"health": 100, "distance": 6.0, "visible": false, "tick": 0}
	for tick in 20:
		bb.tick = tick
		bb.visible = tick >= 3          # the player shows up at tick 3
		var status := tree.tick(bb)
		if tick == 19:
			print("final: health %d, root status %s" % [bb.health, BT.Status.keys()[status]])
	quit()
```

```console
$ godot --headless --no-header --path ai --script bt_demo.gd
    tick  0: patrol
    tick  3: move to player
    tick  8: strike
    tick 13: run away
final: health 25, root status RUNNING
```

Nobody wrote a transition from *strike* to *run away*: when the health dropped below 30, the higher-priority “flee” branch simply started winning. That is the reactivity of behavior trees. A production BT adds more: actions that are *interrupted* when a higher branch takes over (an `abort()` call to stop animations or release reservations), memory sequences that resume where they left off instead of restarting, decorators (cooldown, time limit, repeat), parallel nodes, and a visual editor and debugger.

### Addons

For real projects, use a maintained addon instead of growing your own:

- **LimboAI** (version **1.9.0**, December 2026; requires Godot 4.8 or later): behavior trees *and* hierarchical state machines, with a visual BT editor, a debugger, blackboard plans and many built-in tasks. Written in C++, available both as a GDExtension from the Asset Library and as a custom engine module build; tasks can be written in GDScript.
- **Beehave** (version **2.9.3**, August 2026): behavior trees built as nodes in the scene tree, written in GDScript, with a debugger view.

Check each addon's page for the Godot versions it supports before upgrading the engine: GDExtension addons in particular are built against a minimum engine version.

## 30. Utility AI

**Utility AI** scores every possible action and picks the highest score. Each action's score is the product (or average) of **considerations**: functions that map a piece of the world state (hunger 0..1, distance to enemy, ammo) through a **response curve** to 0..1. It shines when many needs compete smoothly (life simulations, The Sims-style NPCs, tactical choices), where an FSM would need dozens of transitions.

```gdscript
# file: ai/utility.gd
extends SceneTree
## An NPC chooses between eating, sleeping, working and fleeing.

# Response curves: input and output in 0..1.
static func linear(x: float) -> float: return clampf(x, 0.0, 1.0)
static func quadratic(x: float) -> float: return clampf(x, 0.0, 1.0) ** 2
static func inverse(x: float) -> float: return 1.0 - clampf(x, 0.0, 1.0)
static func threshold(x: float, t: float) -> float: return 1.0 if x >= t else 0.0

func score_actions(s: Dictionary) -> Dictionary:
	return {
		"eat": quadratic(s.hunger) * inverse(s.danger),
		"sleep": quadratic(s.tiredness) * inverse(s.danger) * (0.5 if s.daytime else 1.0),
		"work": 0.4 * inverse(s.hunger) * inverse(s.tiredness) * (1.0 if s.daytime else 0.2),
		"flee": threshold(s.danger, 0.6) * linear(s.danger),
	}

func best(scores: Dictionary) -> String:
	var choice := ""
	var top := -1.0
	for action: String in scores:
		if scores[action] > top:
			top = scores[action]
			choice = action
	return choice

func _initialize() -> void:
	var situations := [
		{"label": "morning, rested", "hunger": 0.2, "tiredness": 0.1, "danger": 0.0, "daytime": true},
		{"label": "noon, hungry", "hunger": 0.8, "tiredness": 0.3, "danger": 0.0, "daytime": true},
		{"label": "night, tired", "hunger": 0.4, "tiredness": 0.7, "danger": 0.0, "daytime": false},
		{"label": "hungry, wolf near", "hunger": 0.8, "tiredness": 0.3, "danger": 0.7, "daytime": true},
	]
	for s: Dictionary in situations:
		var scores := score_actions(s)
		var parts: PackedStringArray = []
		for action: String in scores:
			parts.append("%s %.2f" % [action, scores[action]])
		print("%-18s -> %-5s (%s)" % [s.label, best(scores), ", ".join(parts)])
	quit()
```

```console
$ godot --headless --no-header --path ai --script utility.gd
morning, rested    -> work  (eat 0.04, sleep 0.01, work 0.29, flee 0.00)
noon, hungry       -> eat   (eat 0.64, sleep 0.04, work 0.06, flee 0.00)
night, tired       -> sleep (eat 0.16, sleep 0.49, work 0.01, flee 0.00)
hungry, wolf near  -> flee  (eat 0.19, sleep 0.01, work 0.06, flee 0.70)
```

Utility AI is easy to extend (add an action with its considerations; nothing else changes) but harder to predict, so log the scores while tuning, as above. Common refinements: add a small bonus to the current action (*momentum*) to avoid flickering between two close scores, and pick randomly among the top few for variety. Utility scoring also combines well with the other techniques: a behavior tree's selector can pick its branch by utility, and an FSM can use utility to choose its next state.

## 31. Perception: sight and hearing

AI that knows everything (where the player is through walls) feels unfair. **Perception** limits what an agent knows to what it could plausibly see or hear.

**Sight** is usually three tests, cheapest first:

1. **Range**: `distance_to(target) <= view_distance`.
2. **Field of view**: the angle between the agent's facing direction and the direction to the target is below half the cone angle. With normalized vectors, `facing.dot(to_target) >= cos(half_angle)`: no trigonometry per check.
3. **Line of sight**: a raycast from the eyes to the target hits nothing in between (walls on a collision layer the ray checks).

**Hearing** is event-based: something makes a noise of a given loudness (radius) at a position; every listener within that radius hears it, and usually remembers the *position* of the noise, not the source. With physics, a noise can be a short-lived `Area2D` on a “noise” collision layer and each listener an `Area2D` whose `area_entered` signal fires; without physics, a function that loops over listeners (or a group with `call_group`) works just as well.

The example uses the 4.8 non-allocating ray query `PhysicsDirectSpaceState2D.intersect_ray_into()`, which fills a reusable `PhysicsIntersectRayResult2D` object instead of allocating a new `Dictionary` per call ([guide 06](06-physics.md) covers the API):

```gdscript
# file: ai/senses.gd
extends Node2D
## Sight (range + cone + line of sight) and hearing for a guard.

signal noise_heard(position: Vector2, loudness: float)

@export var view_distance := 200.0
@export_range(0.0, 180.0) var view_angle_degrees := 90.0   # the full cone
@export var walls_mask := 1

var facing := Vector2.RIGHT
var _ray := PhysicsRayQueryParameters2D.new()
var _hit := PhysicsIntersectRayResult2D.new()

func _ready() -> void:
	add_to_group(&"listeners")

func can_see(target: Vector2) -> bool:
	return why_not_seen(target).is_empty()

## Returns "" if the target is visible, otherwise the reason.
func why_not_seen(target: Vector2) -> String:
	var to_target := target - global_position
	if to_target.length() > view_distance:
		return "too far"
	if facing.dot(to_target.normalized()) < cos(deg_to_rad(view_angle_degrees / 2.0)):
		return "outside the view cone"
	_ray.from = global_position
	_ray.to = target
	_ray.collision_mask = walls_mask
	if get_world_2d().direct_space_state.intersect_ray_into(_ray, _hit):
		return "blocked by %s" % (_hit.collider as Node).name
	return ""

## Call on every listener in range: get_tree().call_group(&"listeners", &"hear", pos, radius)
func hear(source: Vector2, loudness: float) -> void:
	if global_position.distance_to(source) <= loudness:
		noise_heard.emit(source, loudness)
```

```gdscript
# file: ai/senses_demo.gd
extends SceneTree

const Senses := preload("res://senses.gd")

func _initialize() -> void:
	var wall := StaticBody2D.new()
	wall.name = "Pillar"
	wall.position = Vector2(150, 0)
	var shape := CollisionShape2D.new()
	var rect := RectangleShape2D.new()
	rect.size = Vector2(20, 40)
	shape.shape = rect
	wall.add_child(shape)
	root.add_child(wall)
	var guard := Senses.new()
	guard.name = "Guard"
	root.add_child(guard)                         # at (0, 0), facing right
	guard.noise_heard.connect(func(pos: Vector2, loudness: float) -> void:
		print("  heard a noise (radius %d) at %s" % [loudness, pos]))
	run.call_deferred(guard)

func run(guard: Senses) -> void:
	await physics_frame                           # let the pillar enter the physics space
	for target: Vector2 in [Vector2(100, 20), Vector2(250, 0), Vector2(190, 0),
			Vector2(-80, 0), Vector2(60, 100)]:
		var reason := guard.why_not_seen(target)
		print("target at %-12s %s" % [target, "SEEN" if reason.is_empty() else "not seen: " + reason])
	print("noises:")
	for noise: Array in [[Vector2(300, 0), 120.0], [Vector2(0, 150), 200.0]]:
		call_group(&"listeners", &"hear", noise[0], noise[1])
	quit()
```

```console
$ godot --headless --no-header --path ai --script senses_demo.gd
target at (100.0, 20.0) SEEN
target at (250.0, 0.0) not seen: too far
target at (190.0, 0.0) not seen: blocked by Pillar
target at (-80.0, 0.0) not seen: outside the view cone
target at (60.0, 100.0) not seen: outside the view cone
noises:
  heard a noise (radius 200) at (0.0, 150.0)
```

The pillar hid the target at (190, 0) although it was in range and in the cone; (60, 100) is 59° off the facing direction, outside the 45° half-cone. The gunshot at (300, 0) with a radius of 120 did not reach the guard 300 px away; the louder noise did.

Sight checks are cheap but not free: a raycast per guard per frame is fine for tens of guards; for hundreds, check a few guards per frame in rotation, or only when the cheap range and cone tests pass (as `why_not_seen()` does, by testing the ray last). Add a reaction delay (seeing for 0.3 s before reacting) and a memory (last known position, time last seen): both make AI feel fairer and smarter at the same time.

In 3D the same three tests apply with `Vector3`, `PhysicsDirectSpaceState3D` and the eyes at head height; checking two or three points on the target (head, chest, feet) avoids a guard that cannot see a player whose centre is behind a low wall.

## 32. Complete demo: guards that patrol, chase and return

The last example puts the pieces together: a navigation mesh baked from the level's walls, guards that follow paths with `NavigationAgent2D`, sight with a view cone and raycasts, hearing, and a state machine with four states:

```text
            sees player                     loses sight
 PATROL ───────────────────► CHASE ─────────────────────► SEARCH
   ▲  ▲                        ▲  ▲                          │ │
   │  └──── heard a noise ─────┼──┼── (goes to the noise) ───┘ │ (2 s at the last known
   │                           │  └──────── sees player ───────┘  position, nothing found)
   │        reached post       │ sees player                     ▼
   └────────────────────────  RETURN ◄─────────────────────────────
```

The level is the room from the navigation sections: 400 × 300 with a wall hanging from the top in the middle. A guard patrols the left side. The “player” follows a scripted route: it starts hidden behind the wall, walks down and into the left half, turns around, runs to the exit in the bottom-right corner and leaves the level. A second guard dozes at its post in the top-right corner, facing the wall, until it *hears* the first guard's alarm. Everything runs at a fixed 60 ticks per second, so the output is the same on every run.

```ini
; file: ai/project.godot
config_version=5

[application]

config/name="G11 AI"

[navigation]

world/map_use_async_iterations=false
world/region_use_async_iterations=false
```

```gdscript
# file: ai/guard.gd
extends CharacterBody2D

const Senses := preload("res://senses.gd")

enum GuardState { PATROL, CHASE, SEARCH, RETURN }

@export var patrol_points: PackedVector2Array = []
@export var speed := 70.0
@export var chase_speed := 110.0

var state := GuardState.PATROL
var player: Node2D
var last_known := Vector2.ZERO
var search_time := 0.0
var patrol_index := 0
var repath_ticks := 0

@onready var agent: NavigationAgent2D = $Agent
@onready var senses: Senses = $Senses

func _ready() -> void:
	senses.noise_heard.connect(_on_noise_heard)
	if patrol_points.is_empty():
		patrol_points = PackedVector2Array([global_position])
	agent.target_position = patrol_points[0]

func change_state(new_state: GuardState, why: String) -> void:
	if new_state == state:
		return
	print("[%4d] %-7s %-6s -> %-6s at %-10s %s" % [Engine.get_physics_frames(), name,
		GuardState.keys()[state], GuardState.keys()[new_state], str(Vector2i(global_position.round())), why])
	state = new_state
	match state:
		GuardState.PATROL:
			agent.target_position = patrol_points[patrol_index]
		GuardState.CHASE:
			get_tree().call_group(&"listeners", &"hear", global_position, 400.0)   # shout!
		GuardState.SEARCH:
			search_time = 2.0
			agent.target_position = last_known
		GuardState.RETURN:
			agent.target_position = patrol_points[0]
			patrol_index = 0

func _physics_process(delta: float) -> void:
	var sees := is_instance_valid(player) and senses.can_see(player.global_position)
	if sees:
		last_known = player.global_position
	match state:
		GuardState.PATROL:
			if sees:
				change_state(GuardState.CHASE, "spotted the player")
			elif agent.is_navigation_finished() and patrol_points.size() > 1:
				patrol_index = (patrol_index + 1) % patrol_points.size()
				agent.target_position = patrol_points[patrol_index]
		GuardState.CHASE:
			if not sees:
				change_state(GuardState.SEARCH, "lost sight, last seen at %s" % Vector2i(last_known.round()))
			else:
				repath_ticks -= 1
				if repath_ticks <= 0:                # re-plan 6 times per second, not every tick
					agent.target_position = last_known
					repath_ticks = 10
		GuardState.SEARCH:
			if sees:
				change_state(GuardState.CHASE, "found the player again")
			elif agent.is_navigation_finished():
				search_time -= delta
				if search_time <= 0.0:
					change_state(GuardState.RETURN, "gave up")
		GuardState.RETURN:
			if sees:
				change_state(GuardState.CHASE, "spotted the player on the way back")
			elif agent.is_navigation_finished():
				change_state(GuardState.PATROL, "back at the post")
	_move(chase_speed if state == GuardState.CHASE else speed)

func _move(move_speed: float) -> void:
	if agent.is_navigation_finished():
		velocity = Vector2.ZERO
		return
	var next := agent.get_next_path_position()
	velocity = global_position.direction_to(next) * move_speed
	if velocity.length() > 1.0:
		senses.facing = velocity.normalized()      # look where you walk
	move_and_slide()

func _on_noise_heard(source: Vector2, _loudness: float) -> void:
	if state == GuardState.PATROL or state == GuardState.RETURN:
		last_known = source
		change_state(GuardState.SEARCH, "heard a noise at %s" % Vector2i(source.round()))
```

```ini
; file: ai/guard.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://guard.gd" id="1"]
[ext_resource type="Script" path="res://senses.gd" id="2"]

[sub_resource type="CircleShape2D" id="CircleShape2D_body"]
radius = 8.0

[node name="Guard" type="CharacterBody2D"]
collision_layer = 2
collision_mask = 1
motion_mode = 1
script = ExtResource("1")

[node name="Shape" type="CollisionShape2D" parent="."]
shape = SubResource("CircleShape2D_body")

[node name="Agent" type="NavigationAgent2D" parent="."]
path_desired_distance = 6.0
target_desired_distance = 6.0

[node name="Senses" type="Node2D" parent="."]
script = ExtResource("2")
view_distance = 220.0
view_angle_degrees = 120.0
```

The level: walls as static bodies, the navigation region that bakes from them, the guards and the player. It is built in code to keep the example in one file; in a project it would be a scene.

```gdscript
# file: ai/demo.gd
extends SceneTree

const GuardScene := preload("res://guard.tscn")
const Guard := preload("res://guard.gd")

var player := Node2D.new()
var route := PackedVector2Array([Vector2(300, 60), Vector2(300, 260), Vector2(110, 260),
	Vector2(390, 260), Vector2(390, 290)])
var route_index := 0

func _initialize() -> void:
	var region := NavigationRegion2D.new()
	var poly := NavigationPolygon.new()
	poly.agent_radius = 12.0
	poly.parsed_geometry_type = NavigationPolygon.PARSED_GEOMETRY_STATIC_COLLIDERS
	poly.add_outline(PackedVector2Array([Vector2(0, 0), Vector2(400, 0), Vector2(400, 300), Vector2(0, 300)]))
	region.navigation_polygon = poly
	root.add_child(region)
	add_wall(region, Rect2(150, 0, 100, 200))        # the wall in the middle
	add_wall(region, Rect2(-10, -10, 420, 10))       # outer walls
	add_wall(region, Rect2(-10, 300, 420, 10))
	add_wall(region, Rect2(-10, 0, 10, 300))
	add_wall(region, Rect2(400, 0, 10, 300))

	player.name = "Player"
	player.position = route[0]
	root.add_child(player)
	spawn("GuardL", Vector2(60, 40), [Vector2(60, 40), Vector2(60, 260)])
	spawn("GuardR", Vector2(380, 20), [Vector2(380, 20)])       # dozes at its post, facing the wall
	run.call_deferred(region)

func add_wall(parent: Node, rect: Rect2) -> void:
	var body := StaticBody2D.new()
	body.name = "Wall"
	body.position = rect.get_center()
	var shape := CollisionShape2D.new()
	var box := RectangleShape2D.new()
	box.size = rect.size
	shape.shape = box
	body.add_child(shape)
	parent.add_child(body)

func spawn(guard_name: String, at: Vector2, points: Array[Vector2]) -> void:
	var guard := GuardScene.instantiate() as Guard
	guard.name = guard_name
	guard.position = at
	guard.patrol_points = PackedVector2Array(points)
	guard.player = player
	root.add_child(guard)

func run(region: NavigationRegion2D) -> void:
	region.bake_navigation_polygon(false)
	print("navigation mesh: %d polygons" % region.navigation_polygon.get_polygon_count())
	for tick in 900:                                   # 15 seconds
		move_player(1.0 / 60.0)
		await physics_frame
	for guard_name: String in ["GuardL", "GuardR"]:
		var g := root.get_node(guard_name) as Guard
		print("end: %s is in state %s at %s" % [guard_name, Guard.GuardState.keys()[g.state],
			Vector2i(g.global_position.round())])
	quit()

func move_player(delta: float) -> void:
	if route_index >= route.size():
		return
	var target := route[route_index]
	player.position = player.position.move_toward(target, 150.0 * delta)
	if player.position.is_equal_approx(target):
		route_index += 1
		if route_index == route.size():
			print("[%4d] Player leaves the level through the exit" % Engine.get_physics_frames())
			player.queue_free()
```

```console
$ godot --headless --no-header --fixed-fps 60 --path ai --script demo.gd
navigation mesh: 3 polygons
[ 120] GuardL  PATROL -> CHASE  at (60, 178)  spotted the player
[ 120] GuardR  PATROL -> SEARCH at (380, 20)  heard a noise at (60, 178)
[ 121] GuardL  CHASE  -> SEARCH at (60, 180)  lost sight, last seen at (203, 260)
[ 122] GuardL  SEARCH -> CHASE  at (61, 180)  found the player again
[ 194] GuardR  SEARCH -> CHASE  at (335, 94)  found the player again
[ 281] Player leaves the level through the exit
[ 282] GuardL  CHASE  -> SEARCH at (318, 262) lost sight, last seen at (390, 290)
[ 282] GuardR  CHASE  -> SEARCH at (343, 232) lost sight, last seen at (390, 290)
[ 461] GuardR  SEARCH -> RETURN at (386, 286) gave up
[ 464] GuardL  SEARCH -> RETURN at (385, 287) gave up
[ 684] GuardR  RETURN -> PATROL at (380, 26)  back at the post
[ 841] GuardL  RETURN -> PATROL at (63, 45)   back at the post
end: GuardL is in state PATROL at (62, 114)
end: GuardR is in state PATROL at (380, 26)
```

Follow the story in the log:

1. Tick 120: the left guard, walking down its patrol line, sees the player in the lower half of the room and switches to CHASE. Entering CHASE *shouts* (a noise with a 400 px radius through `call_group`), which wakes the right guard: it heads for the place of the shout in SEARCH state.
2. Ticks 121–122: a flicker. The guard turned towards the player (its facing follows its velocity), and for one tick the player was outside the cone. Real games smooth this with a short *memory*: keep chasing for, say, half a second after losing sight before switching to SEARCH.
3. Tick 194: the right guard, on its way around the wall, spots the player too. Both chase.
4. Tick 281: the player leaves the level (`queue_free()`; the guards test the reference with `is_instance_valid()`). Both guards lose sight, SEARCH the last known position (the exit), give up after two seconds there, RETURN to their posts and resume PATROL.

Each state's logic is a few lines because the heavy lifting is elsewhere: the navigation agent re-plans paths, the senses answer “can I see it?”, and the state machine only decides. That split (perception → decision → movement) is the structure of almost every game AI, whatever technique you use for the decision part.

## 33. Legacy you will still see

Tutorials and old projects use names that changed. The ones related to this guide:

| Old (Godot 3.x or early 4.x) | Now (4.8) |
|---|---|
| `InputEventKey.scancode`, `physical_scancode` | `keycode`, `physical_keycode` (and `key_label`, added in 4.2) |
| `KEY_CONTROL`, `BUTTON_LEFT`, `BUTTON_WHEEL_UP`, `JOY_L2`, `JOY_ANALOG_LX` | `KEY_CTRL`, `MOUSE_BUTTON_LEFT`, `MOUSE_BUTTON_WHEEL_UP`, `JOY_AXIS_TRIGGER_LEFT`, `JOY_AXIS_LEFT_X` |
| `InputEventMouseMotion.speed`, `InputEventScreenDrag.speed` | `velocity` (and `screen_velocity`, `screen_relative` since 4.3) |
| `InputEventKey.command`, `InputEventWithModifiers.command` | `command_or_control_autoremap`, `is_command_or_control_pressed()` |
| `Input.get_action_strength()` with a hand-written deadzone | per-action deadzone in the input map; `get_axis()`, `get_vector()` |
| `is_action_just_pressed` missing fast taps | fixed in 4.x; old behavior: `input_devices/compatibility/legacy_just_pressed_behavior` |
| `_unhandled_key_input(event: InputEventKey)` | `_unhandled_key_input(event: InputEvent)`; `_shortcut_input()` added in 4.0 |
| `Viewport.push_unhandled_input()` | `Viewport.push_input()` |
| Android setting `input_devices/pointing/android/enable_long_press_as_right_click` | `InputEventScreenTouch.long_press` (new in 4.8; the setting is deprecated) |
| `Navigation2D` / `Navigation` nodes, `get_simple_path()` | `NavigationServer2D/3D.map_get_path()`, `NavigationRegion2D/3D` on the world's map |
| `NavigationPolygonInstance`, `NavigationMeshInstance` | `NavigationRegion2D`, `NavigationRegion3D` |
| `NavigationAgent.set_target_location()`, `get_next_location()`, `get_final_location()` | `target_position`, `get_next_path_position()`, `get_final_position()` |
| `NavigationAgent.set_velocity()` then `velocity_computed` without a target | still the same API, but remember the agent forwards velocity only after `target_position` was set (section 21) |
| `NavigationObstacle2D.estimate_radius`, obstacles that needed a parent body | `radius` / `vertices`, independent obstacles (4.1) |
| `NavigationPolygon.make_polygons_from_outlines()`, `NavigationMeshGenerator.bake()` | baking with `NavigationServer2D/3D.parse_source_geometry_data()` and `bake_from_source_geometry_data()`; both old functions are deprecated |
| `TileMap` (one node, several layers) with navigation per layer | `TileMapLayer` (4.3), one node per layer, `navigation_enabled` |
| `AStar` (3D) | `AStar3D` |
| `AStarGrid2D.size` | `region` (a `Rect2i`, can start at negative cells) |

## 34. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Gameplay input in `_input` | clicking a HUD button also shoots; typing in chat moves the character | handle gameplay in `_unhandled_input`; keep `_input` for things that must precede the GUI |
| A full-screen `Control` with `mouse_filter = STOP` | clicks never reach `_unhandled_input` or physics picking | set `MOUSE_FILTER_IGNORE` on layout-only `Control`s (or `PASS`) |
| Polling while a text field has focus | the character walks while the player types WASD in a `LineEdit` | polling ignores `set_input_as_handled()`; check `gui_get_focus_owner()` or use events |
| `Input.action_press()` in a test of `_input` code | handlers never run | `action_press()` changes only the polled state; use `Input.parse_input_event()` |
| Expecting `parse_input_event()` to dispatch immediately | the handler has not run on the next line | events are buffered; call `Input.flush_buffered_events()` or wait for the next frame |
| Binding movement with `keycode` | WASD is scattered on AZERTY and Dvorak keyboards | bind movement with `physical_keycode`; show it with `keyboard_get_label_from_physical()` |
| Two `get_axis()` calls for 2D movement | diagonal movement is 41 % faster | `Input.get_vector()` |
| Remapping by editing `project.godot` at run time | changes lost, or not writable in exports | change `InputMap` and save your own `ConfigFile` in `user://` |
| Storing a captured event as a binding unchanged | the binding only matches when the stick is at exactly 0.73, or only on pad 2 | clean it: `pressed = false`, axis value ±1, `device = -1` |
| Physics picking does not fire | `input_event` never emitted on an `Area2D` | `Viewport.physics_object_picking = true`, `input_pickable = true`, a shape; picking needs a real window |
| Joypad works only when the window is focused (or the opposite) | players complain in 4.8 new projects | `input_devices/joypads/ignore_joypad_on_unfocused_application` (true in new 4.8 projects) |
| Alt+Enter toggles fullscreen though your game uses it | unexpected fullscreen switches in 4.8 | disable `display/window/size/enable_toggle_fullscreen_shortcut` or rebind `ui_toggle_fullscreen` |
| Path query in `_ready()` | empty path; agent never moves | wait for the map (iteration id > 0 and polygons present), or let `NavigationAgent` re-plan; or disable async iterations |
| Querying a map before its first sync | `ERROR: NavigationServer navigation map query failed because it was made before first map synchronization` | same as above |
| `get_next_path_position()` not called every physics frame | the agent never advances, or `is_navigation_finished()` stays false | call it every physics frame while moving |
| `path_desired_distance` smaller than one step | the body orbits or jitters around waypoints | keep it above `speed / physics_ticks_per_second` |
| Avoidance agent never moves | `velocity_computed` always gives `(0, 0)` | set `target_position` once; enable `avoidance_enabled`; set `velocity` every physics frame |
| Avoidance used instead of a path | agents stop in front of obstacles forever | avoidance is local; bake obstacles into the navmesh and follow paths |
| One navmesh for all agent sizes | big agents clip walls, small ones keep a weird distance | bake one mesh per size (`agent_radius`), on separate maps or layers |
| Regions that do not connect | paths stop at a region border | edges must be within `edge_connection_margin`; same `cell_size` as the map; check the debug view (Debug → Visible Navigation) |
| `travel_cost` seems ignored | path goes straight through an “expensive” region | costs only matter between polygons; start and target in the same polygon give a straight line |
| `AStarGrid2D.update()` after setting walls | all walls disappear | set `region`/`cell_size`/`diagonal_mode` first, call `update()`, then set solid cells and weights |
| `DIAGONAL_MODE_ALWAYS` on a grid | paths squeeze between two diagonal walls | `DIAGONAL_MODE_ONLY_IF_NO_OBSTACLES` for characters |
| `jumping_enabled` with weights | paths cross expensive cells | jump point search ignores weights; disable it where weights matter |
| `class_name` scripts in a project never opened in the editor | `Could not find type "X" in the current scope` | open the project in the editor once, or run `godot --headless --path . --import` |
| Enum named like a global class (`class_name`) | parse errors such as `Invalid operands "State" and "Guard.State"` | give them distinct names; global class names share one namespace |
| Error inside a `SceneTree` script's coroutine | the process never exits (no `quit()`) | test with a timeout; check the first `SCRIPT ERROR` |

## 35. Cheat sheet

```gdscript
# --- events -------------------------------------------------------------
func _unhandled_input(event: InputEvent) -> void:
	if event.is_action_pressed("jump"):              # ignores echo by default
		jump()
	elif event is InputEventMouseButton and event.pressed and event.button_index == MOUSE_BUTTON_LEFT:
		click(get_global_mouse_position())
	get_viewport().set_input_as_handled()            # stop propagation (if you used it)

# --- polling ------------------------------------------------------------
var dir := Input.get_vector("move_left", "move_right", "move_up", "move_down")
var steer := Input.get_axis("move_left", "move_right")
if Input.is_action_just_pressed("jump"): pass        # works in _process and _physics_process
var t := Input.get_action_strength("accelerate")     # 0..1, deadzone applied

# --- input map ----------------------------------------------------------
InputMap.add_action("dash", 0.2)
var e := InputEventKey.new(); e.physical_keycode = KEY_SHIFT
InputMap.action_add_event("dash", e)
InputMap.load_from_project_settings()                # reset to project defaults

# --- injecting (tests, virtual buttons) -----------------------------------
Input.parse_input_event(event); Input.flush_buffered_events()
Input.action_press("jump"); Input.action_release("jump")

# --- devices --------------------------------------------------------------
Input.mouse_mode = Input.MOUSE_MODE_CAPTURED         # FPS camera: use event.screen_relative
Input.joy_connection_changed.connect(func(id: int, on: bool) -> void: pass)
Input.start_joy_vibration(0, 0.3, 1.0, 0.25)
Input.set_joy_motion_sensors_enabled(0, true); var gyro := Input.get_joy_gyroscope(0)
Input.get_joy_touchpad_fingers(0)                    # 4.8
Input.get_device_orientation()                       # 4.8, phones
get_window().fullscreen_shortcut_enabled = false     # 4.8: disable Alt+Enter on a window

# --- navigation -----------------------------------------------------------
var map := get_world_2d().navigation_map
var path := NavigationServer2D.map_get_path(map, from, to, true)
await NavigationServer2D.map_changed                 # or check map_get_iteration_id(map) > 0
$NavigationAgent2D.target_position = goal
func _physics_process(_d: float) -> void:
	if $NavigationAgent2D.is_navigation_finished(): return
	velocity = global_position.direction_to($NavigationAgent2D.get_next_path_position()) * speed
	move_and_slide()
NavigationServer2D.parse_source_geometry_data(poly, source, root_node)
NavigationServer2D.bake_from_source_geometry_data_async(poly, source, on_done)

# --- AStar ------------------------------------------------------------------
var grid := AStarGrid2D.new()
grid.region = Rect2i(0, 0, 32, 32); grid.cell_size = Vector2(16, 16)
grid.diagonal_mode = AStarGrid2D.DIAGONAL_MODE_ONLY_IF_NO_OBSTACLES
grid.update()                                        # then:
grid.set_point_solid(Vector2i(3, 4))
var cells := grid.get_id_path(Vector2i(0, 0), Vector2i(10, 10), true)
```

| Need | API |
|---|---|
| Order of callbacks | `_input` → GUI `_gui_input` → `_shortcut_input` → `_unhandled_key_input` → `_unhandled_input` → physics picking |
| Key identity | `physical_keycode` (position), `keycode` (Latin label, shortcuts), `key_label` (display), `unicode` (text) |
| Mouse delta | `screen_relative` (camera), `relative` (viewport units) |
| Touch | `InputEventScreenTouch` (`index`, `pressed`, `double_tap`, `long_press`), `InputEventScreenDrag` |
| Gamepad | `JOY_BUTTON_*`, `JOY_AXIS_*`, `event.device`, `Input.get_joy_*`, SDL mappings with `add_joy_mapping()` |
| Navmesh | `NavigationPolygon`/`NavigationMesh` + `NavigationRegion2D/3D`; bake with the server |
| Path | `map_get_path()` or `query_path(params, result)` (postprocessing, metadata, simplify, limits) |
| Follow | `NavigationAgent2D/3D`: `target_position`, `get_next_path_position()`, `is_navigation_finished()` |
| Avoid | `avoidance_enabled`, `velocity` → `velocity_computed(safe)`; `NavigationObstacle2D/3D` |
| Special connections | `NavigationLink2D/3D` + `link_reached`; restrict with `navigation_layers` |
| Graph/grid pathfinding | `AStar2D`/`AStar3D` (graph, override `_compute_cost`), `AStarGrid2D` (grid) |
| AI structure | perception (cone + raycast, noises) → decision (FSM, BT, utility) → movement (agent, steering) |

## 36. Official references

- Input: [Input examples](https://docs.godotengine.org/en/stable/tutorials/inputs/input_examples.html), [Using InputEvent](https://docs.godotengine.org/en/stable/tutorials/inputs/inputevent.html), [Mouse and input coordinates](https://docs.godotengine.org/en/stable/tutorials/inputs/mouse_and_input_coordinates.html), [Controllers, gamepads and joysticks](https://docs.godotengine.org/en/stable/tutorials/inputs/controllers_gamepads_joysticks.html), [Handling quit requests](https://docs.godotengine.org/en/stable/tutorials/inputs/handling_quit_requests.html), [Customizing the mouse cursor](https://docs.godotengine.org/en/stable/tutorials/inputs/custom_mouse_cursor.html)
- Class reference: [Input](https://docs.godotengine.org/en/stable/classes/class_input.html), [InputEvent](https://docs.godotengine.org/en/stable/classes/class_inputevent.html), [InputEventKey](https://docs.godotengine.org/en/stable/classes/class_inputeventkey.html), [InputEventScreenTouch](https://docs.godotengine.org/en/stable/classes/class_inputeventscreentouch.html), [InputMap](https://docs.godotengine.org/en/stable/classes/class_inputmap.html), [Viewport](https://docs.godotengine.org/en/stable/classes/class_viewport.html), [Shortcut](https://docs.godotengine.org/en/stable/classes/class_shortcut.html)
- Navigation: [Navigation overview 2D](https://docs.godotengine.org/en/stable/tutorials/navigation/navigation_introduction_2d.html), [Using navigation meshes](https://docs.godotengine.org/en/stable/tutorials/navigation/navigation_using_navigationmeshes.html), [Using NavigationAgents](https://docs.godotengine.org/en/stable/tutorials/navigation/navigation_using_navigationagents.html), [Using agent avoidance](https://docs.godotengine.org/en/stable/tutorials/navigation/navigation_using_agent_avoidance.html), [Using NavigationPathQueryObjects](https://docs.godotengine.org/en/stable/tutorials/navigation/navigation_using_navigationpathqueryobjects.html), [Using NavigationLinks](https://docs.godotengine.org/en/stable/tutorials/navigation/navigation_using_navigationlinks.html), [Using navigation layers](https://docs.godotengine.org/en/stable/tutorials/navigation/navigation_using_navigationlayers.html), [Navigation debug tools](https://docs.godotengine.org/en/stable/tutorials/navigation/navigation_debug_tools.html)
- Class reference: [NavigationServer2D](https://docs.godotengine.org/en/stable/classes/class_navigationserver2d.html), [NavigationAgent2D](https://docs.godotengine.org/en/stable/classes/class_navigationagent2d.html), [NavigationPathQueryParameters2D](https://docs.godotengine.org/en/stable/classes/class_navigationpathqueryparameters2d.html), [AStar2D](https://docs.godotengine.org/en/stable/classes/class_astar2d.html), [AStarGrid2D](https://docs.godotengine.org/en/stable/classes/class_astargrid2d.html)
- Godot 4.8 release notes: [Godot 4.8: putting all the pieces together](https://godotengine.org/article/godot-4-8-putting-all-the-pieces-together/), [Upgrading to Godot 4.8](https://docs.godotengine.org/en/latest/tutorials/migrating/upgrading_to_godot_4.8.html)
- Addons: [LimboAI](https://github.com/limbonaut/limboai), [Beehave](https://github.com/bitbrain/beehave)
- SDL game controller database: [mdqinc/SDL_GameControllerDB](https://github.com/mdqinc/SDL_GameControllerDB)
- Background: Craig Reynolds, [Steering Behaviors For Autonomous Characters](https://www.red3d.com/cwr/steer/) (1999); Jur van den Berg et al., [RVO2 library](https://gamma.cs.unc.edu/RVO2/)
