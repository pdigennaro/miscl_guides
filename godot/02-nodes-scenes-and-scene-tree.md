# Nodes, scenes and the scene tree

This guide explains Godot's architecture: how every engine object is built on `Object` and registered in `ClassDB`, how memory works (`RefCounted` versus manual freeing), what a `Node` is and which node families exist, how the `SceneTree` runs the game, the exact order of the node life cycle and its notifications, per-frame processing with priorities, pausing and thread groups, scenes as `PackedScene` resources (instancing, the `.tscn` format line by line, ownership, inheritance, editable children, placeholders, building and saving scenes in code), node paths and `%UniqueName`, changing the tree, groups, signals in depth, the `SceneTree` API (scene changes, timers, deferred calls), autoloads, freeing nodes and finding orphans, custom main loops, and how to compose a game from small reusable nodes. It ends with a larger example, a small arena game built from components.

The GDScript language itself (syntax, static typing, lambdas, `await`, annotations) is in [guide 03](03-gdscript.md); this guide uses it and explains only what is specific to nodes and scenes. Resources, `.tres` files and saving are in [guide 04](04-resources-data-and-saving.md); 2D, physics and UI nodes in depth are in guides [05](05-2d.md), [06](06-physics.md) and [09](09-ui-and-localization.md); threads in [guide 12](12-networking-multiplayer-and-threads.md); `@tool` scripts and editor plugins in [guide 13](13-csharp-gdextension-and-editor-plugins.md). For how a real project uses these ideas, see the case study [Godot, explained through Burraco](../godot-guide-burraco.md).

> **Every example was run.** Each file starts with a file marker (`# file:` for GDScript, `; file:` for `project.godot` and `.tscn`), and every example project is a small folder with its own `project.godot`. The `console` blocks show the real commands and their real output, produced with Godot **4.8-stable** (`4.8.stable.official.6b1d9928d`) on x86-64 Linux, all headless. Run the commands from the folder that contains the project folders; `cd` lines change into a project. Errors shown in outputs are real errors, provoked on purpose. In outputs, `<any>` marks text that changes from run to run (random IDs, timings).

Most examples are either a **project with a main scene** (`godot --headless --no-header` runs it) or a **script that extends `SceneTree`** run with `godot --headless --no-header --script file.gd`, which is the quickest way to try something without a scene. Section [6](#6-the-scene-tree) explains the difference.

## Table of Contents

1. [The big picture](#1-the-big-picture)
2. [`Object`: the root of everything](#2-object-the-root-of-everything)
3. [Memory: `RefCounted` versus manual management](#3-memory-refcounted-versus-manual-management)
4. [`ClassDB`: the class registry](#4-classdb-the-class-registry)
5. [`Node` and the node families](#5-node-and-the-node-families)
6. [The scene tree](#6-the-scene-tree)
7. [The node life cycle](#7-the-node-life-cycle)
8. [Notifications](#8-notifications)
9. [Processing: `_process` and `_physics_process`](#9-processing-_process-and-_physics_process)
10. [Process modes and pausing](#10-process-modes-and-pausing)
11. [Process thread groups (multithreaded processing)](#11-process-thread-groups-multithreaded-processing)
12. [Scenes and `PackedScene`](#12-scenes-and-packedscene)
13. [The `.tscn` format, `owner` and saving scenes](#13-the-tscn-format-owner-and-saving-scenes)
14. [Scene inheritance, editable children and placeholders](#14-scene-inheritance-editable-children-and-placeholders)
15. [Node paths and finding nodes](#15-node-paths-and-finding-nodes)
16. [Changing the tree: adding, removing, moving](#16-changing-the-tree-adding-removing-moving)
17. [Groups](#17-groups)
18. [Signals in depth](#18-signals-in-depth)
19. [The `SceneTree` API](#19-the-scenetree-api)
20. [Autoloads (singletons)](#20-autoloads-singletons)
21. [Freeing nodes: `queue_free`, `free` and orphans](#21-freeing-nodes-queue_free-free-and-orphans)
22. [A custom `MainLoop`](#22-a-custom-mainloop)
23. [Composition and architecture](#23-composition-and-architecture)
24. [A larger example: a small arena game built from components](#24-a-larger-example-a-small-arena-game-built-from-components)
25. [Common pitfalls](#25-common-pitfalls)
26. [Cheat sheet](#26-cheat-sheet)
27. [Official references](#27-official-references)

---

## 1. The big picture

Godot's architecture fits in four sentences:

1. Everything the engine exposes is an **`Object`**: a C++ class registered in a central registry called **`ClassDB`**, with properties, methods, signals and constants that scripts can discover and call by name.
2. Objects come in two memory flavours. **`RefCounted`** objects (and their big subclass **`Resource`**) free themselves when nobody references them. Everything else, above all **`Node`**, lives until somebody frees it.
3. Nodes are arranged in a tree. The running game has exactly one tree, the **`SceneTree`**, whose root is a **`Window`**. A node does nothing on its own: it starts receiving callbacks (`_ready`, `_process`, input, physics) when it *enters* that tree.
4. A **scene** is a branch of nodes saved to a file (`.tscn`) as a **`PackedScene`** resource. You *instantiate* it to get a fresh copy of the branch, and you add that copy to the tree. A level, a player, a bullet, a button and a whole menu are all scenes, and scenes contain other scenes.

```text
Object                                   (manual memory, free())
├── RefCounted                           (automatic memory, reference counting)
│   ├── Resource  (Texture2D, PackedScene, Script, your own data classes, ...)
│   └── Tween, SceneTreeTimer, FileAccess, RandomNumberGenerator, ...
├── Node                                 (manual memory, but freed with its parent)
│   ├── CanvasItem
│   │   ├── Node2D        (2D games: Sprite2D, CharacterBody2D, Camera2D, ...)
│   │   └── Control       (user interfaces: Button, Label, Container, ...)
│   ├── Node3D            (3D games: MeshInstance3D, Camera3D, RigidBody3D, ...)
│   ├── Viewport
│   │   ├── Window        (the root of the tree; also popups and dialogs)
│   │   └── SubViewport
│   └── Timer, AudioStreamPlayer, AnimationPlayer, HTTPRequest, CanvasLayer, ...
└── MainLoop
    └── SceneTree         (drives the frame loop)
```

How this compares with other engines:

| Concept | Godot | Unity | Unreal |
|---|---|---|---|
| Thing in the world | `Node` (one type, one script) | `GameObject` + many `Component`s | `Actor` + `ActorComponent`s |
| Reusable template | scene (`.tscn`), nestable, inheritable | prefab, prefab variant | Blueprint class |
| Level | also a scene | scene | level/map |
| Behaviour | the node's own type plus one script; composition with child nodes | components on the same object | components and Blueprint graphs |
| Events | signals (built into `Object`) | C# events, UnityEvent | delegates, event dispatchers |
| Global services | autoloads (nodes added under the root at startup) | singletons, ScriptableObjects | subsystems, GameInstance |

The key difference: in Godot a node has *one* job, and you build behaviour by putting nodes under nodes. "A player with a sprite, a collision shape, a sound and a timer" is five nodes in a small tree, saved as `player.tscn`. The rest of this guide explains every piece: the object model (sections [2](#2-object-the-root-of-everything) to [4](#4-classdb-the-class-registry)), nodes and the tree ([5](#5-node-and-the-node-families) to [10](#10-process-modes-and-pausing)), scenes ([12](#12-scenes-and-packedscene) to [14](#14-scene-inheritance-editable-children-and-placeholders)), finding and organising nodes ([15](#15-node-paths-and-finding-nodes) to [17](#17-groups)), signals ([18](#18-signals-in-depth)), the `SceneTree` and memory ([19](#19-the-scenetree-api) to [22](#22-a-custom-mainloop)) and how to put it all together ([23](#23-composition-and-architecture) and [24](#24-a-larger-example-a-small-arena-game-built-from-components)).

---

## 2. `Object`: the root of everything

`Object` is the base class of every engine class and every script class. A script is attached to an object and *extends* its class: `extends Node2D` means "this script adds to a `Node2D`". If a script has no `extends` line it extends `RefCounted`.

Everything that `Object` offers works the same for C++ classes, GDScript, C# and GDExtension classes, because it goes through `ClassDB` and the script's own member tables, by **name**:

| Feature | Methods |
|---|---|
| Properties by name | `get(name)`, `set(name, value)`, `get_indexed("position:x")`, `set_indexed(...)`, `get_property_list()` |
| Methods by name | `call(name, ...)`, `callv(name, array)`, `call_deferred(...)`, `has_method(name)`, `get_method_list()`, `get_method_argument_count(name)` |
| Signals | `connect`, `disconnect`, `emit_signal`, `has_signal`, `get_signal_list`, `add_user_signal` (section [18](#18-signals-in-depth)) |
| Type checks | `get_class()` (the engine class), `is_class(name)`, the `is` operator, `get_script()` |
| Identity | `get_instance_id()`, `instance_from_id(id)`, `is_instance_valid(obj)` |
| Metadata | `set_meta`, `get_meta`, `has_meta`, `remove_meta`, `get_meta_list` |
| Notifications | `_notification(what)`, `notification(what)` |
| Life | `_init()`, `free()`, `NOTIFICATION_PREDELETE`, `cancel_free()` |
| Text | `to_string()` / `_to_string()`, `tr()` (translation) |

### Properties, methods and calls by name

GDScript compiles `hero.hp = 5` into a direct, fast access when the type is known. But the same property is also reachable by name with `set("hp", 5)`, and that is what the inspector, the animation system, tweens, saving, networking and the editor use. The first example shows the name-based API on a plain script class.

Every example project in this guide has its own tiny `project.godot`. The `config/name` decides the folder for `user://` data, so each project gets a unique name.

```ini
; file: objects/project.godot
config_version=5

[application]
config/name="G02 Objects"
```

```gdscript
# file: objects/hero.gd
class_name Hero
extends Object
## A plain Object subclass: no tree, no automatic memory management.

signal hp_changed(new_hp: int)

var hero_name: String = "Ayla"
var hp: int = 10:
	set(value):
		hp = clampi(value, 0, max_hp)
		hp_changed.emit(hp)
var max_hp: int = 10


func heal(amount: int) -> int:
	hp += amount
	return hp


func _to_string() -> String:
	return "Hero(%s, %d/%d)" % [hero_name, hp, max_hp]
```

```gdscript
# file: objects/by_name.gd
extends SceneTree
## Run with: godot --headless --no-header --script by_name.gd


func _init() -> void:
	var hero := Hero.new()
	hero.hp_changed.connect(func(v: int) -> void: print("  signal hp_changed(", v, ")"))

	# 1. Typed, direct access (fast, checked by the compiler).
	hero.hp = 4
	# 2. The same through the name-based API (what the engine itself uses).
	hero.set("hp", 7)
	print("get('hp') = ", hero.get("hp"))
	print("call('heal', 100) = ", hero.call("heal", 100))
	print("callv('heal', [1]) = ", hero.callv("heal", [1]))
	print("has_method('heal'): ", hero.has_method("heal"), ", argument count: ", hero.get_method_argument_count("heal"))
	print("has_signal('hp_changed'): ", hero.has_signal("hp_changed"))

	# 3. Unknown names: set() is silently ignored, get() returns null.
	hero.set("hit_points", 99)
	print("get('hit_points') = ", hero.get("hit_points"))

	# 4. The script's own properties, as the inspector sees them.
	for prop: Dictionary in hero.get_property_list():
		if prop.usage & PROPERTY_USAGE_SCRIPT_VARIABLE:
			print("  property ", prop.name, ": ", type_string(prop.type))

	# 5. Engine class versus script class.
	print(hero, " get_class()=", hero.get_class(), " is Hero: ", hero is Hero,
			" script: ", hero.get_script().resource_path)
	hero.free()
	quit()
```

A script that uses a `class_name` defined in another file needs the project's **global class cache** (`.godot/global_script_class_cache.cfg`). The editor writes it every time it scans the project. In a fresh folder that was never opened in the editor, the cache does not exist yet, and the first run fails:

```console
$ cd objects
$ godot --headless --no-header --script by_name.gd
SCRIPT ERROR: Parse Error: Identifier "Hero" not declared in the current scope.
          at: GDScript::reload (res://by_name.gd:7)
SCRIPT ERROR: Parse Error: Cannot infer the type of "hero" variable because the value doesn't have a set type.
          at: GDScript::reload (res://by_name.gd:7)
SCRIPT ERROR: Parse Error: Could not find type "Hero" in the current scope.
          at: GDScript::reload (res://by_name.gd:30)
ERROR: Failed to load script "res://by_name.gd" with error "Parse error".
   at: load (modules/gdscript/gdscript_resource_format.cpp:50)
```

The fix is to let Godot scan the project once. `--import` does the scan (and imports assets, if there are any) and exits; `--quiet` hides its progress bar. The command runs in a subshell that ignores its exit status, and its output is discarded, because Godot 4.8.0 sometimes prints a harmless `ERROR: Parameter "singleton" is null.` (from `is_cmdline_mode`) when the headless import exits, and now and then even crashes there (`Aborted (core dumped)`); the import itself is complete by then. You need this step once per fresh checkout, and again after you add a new `class_name` without opening the editor. Opening the project in the editor does the same thing.

```console
$ cd objects
$ (godot --headless --no-header --quiet --import; true) >/dev/null 2>&1
$ godot --headless --no-header --script by_name.gd
  signal hp_changed(4)
  signal hp_changed(7)
get('hp') = 7
  signal hp_changed(10)
call('heal', 100) = 10
  signal hp_changed(10)
callv('heal', [1]) = 10
has_method('heal'): true, argument count: 1
has_signal('hp_changed'): true
get('hit_points') = <null>
  property hero_name: String
  property hp: int
  property max_hp: int
Hero(Ayla, 10/10) get_class()=Object is Hero: true script: res://hero.gd
```

Things to notice:

- The setter of `hp` runs for `hero.hp = 4` *and* for `set("hp", 7)`: both go through the same property. Inside the class, `hp = ...` in the setter itself writes the raw variable (no recursion).
- `set()` with a name that does not exist does **nothing and reports nothing**. A typo in a string name is a silent bug. Prefer typed access, and when you must use names, keep them in constants or use `&"name"` `StringName` literals that you check with `has_method`/`in`.
- `get_class()` returns the *engine* class (`Object`), not the script class. Use `is Hero` or `get_script()` to test the script type. `get_property_list()` returns every property, including the engine's own (`script`, and for nodes `name`, `position`, ...). Each entry is a dictionary with `name`, `class_name`, `type`, `hint`, `hint_string` and `usage`; the `usage` flags tell you where it comes from and whether it is saved (`PROPERTY_USAGE_STORAGE`) or shown in the inspector (`PROPERTY_USAGE_EDITOR`).

`get_indexed`/`set_indexed` accept a *property path* with `:` subnames, the same syntax as `NodePath` property paths and animation tracks: `node.set_indexed("position:x", 10.0)` changes only the `x` component.

### Virtual properties: `_get`, `_set` and `_get_property_list`

An object can invent properties at run time. Override `_get_property_list()` to *declare* them (so the inspector and the saver see them), `_get()` to *read* them and `_set()` to *write* them. The engine calls these only for names that are not real properties. Return `true` from `_set` (or a non-null value from `_get`) to say "handled".

This is how engine classes such as `AnimationTree` ("parameters/...") or `TileSet` expose a variable number of properties. In your own code it is useful for data-driven objects: a stat block whose stats come from a file, a bag of settings, or a proxy to another object.

```gdscript
# file: objects/stat_block.gd
class_name StatBlock
extends RefCounted
## Exposes one property per stat, e.g. "stats/strength", without declaring each one.

const PREFIX := "stats/"
var _values: Dictionary[StringName, int] = {}


func _init(names: Array[StringName] = []) -> void:
	for n in names:
		_values[n] = 10


func _get_property_list() -> Array[Dictionary]:
	var props: Array[Dictionary] = []
	for n in _values:
		props.append({
			"name": PREFIX + n,
			"type": TYPE_INT,
			"hint": PROPERTY_HINT_RANGE,
			"hint_string": "1,20",
			"usage": PROPERTY_USAGE_DEFAULT,  # shown in the inspector AND saved
		})
	return props


func _get(property: StringName) -> Variant:
	if property.begins_with(PREFIX):
		return _values.get(StringName(property.trim_prefix(PREFIX)))
	return null  # not ours: let the engine continue


func _set(property: StringName, value: Variant) -> bool:
	if property.begins_with(PREFIX):
		var key := StringName(property.trim_prefix(PREFIX))
		if key in _values:
			_values[key] = clampi(value, 1, 20)
			return true
	return false


# Optional: tell the inspector what "revert to default" means (the circular arrow icon).
func _property_can_revert(property: StringName) -> bool:
	return property.begins_with(PREFIX)


func _property_get_revert(_property: StringName) -> Variant:
	return 10
```

```gdscript
# file: objects/virtual_props.gd
extends SceneTree


func _init() -> void:
	var stats := StatBlock.new([&"strength", &"agility"])
	stats.set("stats/strength", 50)      # clamped by _set
	print("strength = ", stats.get("stats/strength"))
	print("agility  = ", stats.get("stats/agility"))
	print("unknown  = ", stats.get("stats/luck"))
	print("revert value: ", stats.property_get_revert("stats/agility"))
	for prop: Dictionary in stats.get_property_list():
		if str(prop.name).begins_with("stats/"):
			print("declared: ", prop.name, " hint_string=", prop.hint_string)
	quit()
```

```console
$ cd objects
$ (godot --headless --no-header --quiet --import; true) >/dev/null 2>&1
$ godot --headless --no-header --script virtual_props.gd
strength = 20
agility  = 10
unknown  = <null>
revert value: 10
declared: stats/strength hint_string=1,20
declared: stats/agility hint_string=1,20
```

Related hooks: `_validate_property(property: Dictionary)` lets a script change how an *existing* property is shown (for example hide `speed` when `mode` is `STATIC`, by clearing `PROPERTY_USAGE_EDITOR` from `property.usage`), and `notify_property_list_changed()` tells the inspector to ask again after the list changed. Both are editor tooling topics covered with `@tool` scripts in [guide 13](13-csharp-gdextension-and-editor-plugins.md).

### Metadata

Every object carries a small dictionary of **metadata**: arbitrary named values that are not part of the class. `set_meta`, `get_meta(name, default)`, `has_meta`, `remove_meta` and `get_meta_list` manage it. Metadata is saved with scenes and resources (it appears in `.tscn` files as `metadata/name = value`) and can be edited in the inspector (*Add Metadata* at the bottom of every object).

Use it for small tags that a tool or a level designer attaches to a node without writing a script: "this door needs key `red`", "this spawn point belongs to team 2". Do not use it as a replacement for real properties in your own scripts: it is untyped, not autocompleted, and slower than a variable.

```gdscript
# file: objects/meta.gd
extends SceneTree


func _init() -> void:
	var door := Node2D.new()
	door.set_meta(&"required_key", "red")
	door.set_meta(&"locked", true)
	print("required_key: ", door.get_meta(&"required_key"))
	print("missing with default: ", door.get_meta(&"weight", 0.0))
	print("has locked: ", door.has_meta(&"locked"), "  list: ", door.get_meta_list())
	door.remove_meta(&"locked")
	print("after remove: ", door.get_meta_list())
	print("missing without default:")
	print(door.get_meta(&"weight"))
	door.free()
	quit()
```

```console
$ cd objects
$ godot --headless --no-header --script meta.gd
required_key: red
missing with default: 0.0
has locked: true  list: [&"required_key", &"locked"]
after remove: [&"required_key"]
missing without default:
ERROR: The object does not have any 'meta' values with the key 'weight'.
   at: get_meta (core/object/object.cpp:1130)
   GDScript backtrace (most recent call first):
       [0] _init (res://meta.gd:15)
<null>
```

### Creation, identity and destruction

An object is created with `ClassName.new()` (engine classes and script classes alike); arguments of `new()` go to `_init()`. Before the memory is released, it sends `NOTIFICATION_PREDELETE`: that is the object's destructor hook, the last moment it can clean up. A script receives every notification in `_notification(what: int)`.

Each object has a 64-bit **instance ID** (`get_instance_id()`), unique for the run and never reused while the program runs. Store the ID instead of the reference when you want to refer to something that might disappear, and turn it back with `instance_from_id(id)`, which returns `null` once the object is gone.

```gdscript
# file: objects/lifetime.gd
extends SceneTree


class Tracked extends Object:
	var label: String

	func _init(p_label: String) -> void:
		label = p_label
		print("  _init ", label)

	func _notification(what: int) -> void:
		if what == NOTIFICATION_PREDELETE:
			print("  PREDELETE ", label, " (last chance to clean up)")


func _init() -> void:
	var a := Tracked.new("a")
	var id: int = a.get_instance_id()
	print("instance_from_id finds it: ", instance_from_id(id) == a)
	a.free()
	print("after free: instance_from_id -> ", instance_from_id(id))
	print("is_instance_valid(a): ", is_instance_valid(a))
	print("a is now: ", a)
	quit()  # quit() only sets a flag: the tree stops after this function returns
	print("using it anyway:")
	print(a.label)  # runtime error: the function stops here
```

```console
$ cd objects
$ godot --headless --no-header --script lifetime.gd
  _init a
instance_from_id finds it: true
  PREDELETE a (last chance to clean up)
after free: instance_from_id -> <Object#null>
is_instance_valid(a): false
a is now: <Freed Object>
using it anyway:
SCRIPT ERROR: Invalid access to property or key 'label' on a base object of type 'previously freed'.
          at: _init (res://lifetime.gd:27)
          GDScript backtrace (most recent call first):
              [0] _init (res://lifetime.gd:27)
```

What the output teaches:

- After `free()`, the variable `a` still holds a *dangling* reference. Godot detects it (it prints `<Freed Object>` and the error says `previously freed`) instead of crashing, because every access checks the instance ID against the object database. Still, it is a bug: test with `is_instance_valid(obj)` when an object might have been freed by someone else.
- `instance_from_id()` returns a null object for a freed ID. IDs are never reused during a run, so a stored ID cannot accidentally point to a *different* object.
- `NOTIFICATION_PREDELETE` arrives *before* the memory is released, so the object is still fully usable inside the handler.
- An error inside a function stops that function, not the game. That is why `quit()` comes before the bad line: in a `SceneTree` script, a function that never reaches `quit()` would leave the process running forever.
- Scripts never see `NOTIFICATION_POSTINITIALIZE`: the engine sends it before the script is attached. Use `_init()`.

---

## 3. Memory: `RefCounted` versus manual management

Godot has no garbage collector. It uses two simple rules:

| Base class | Who frees it | How |
|---|---|---|
| `Object` (direct subclasses) | you | `free()`. Forgetting it is a leak. |
| `RefCounted`, `Resource` | the engine | Every variable, array slot, dictionary value or property that holds the object counts as one *reference*. When the count drops to zero, the object is freed immediately (deterministically, at that line). |
| `Node` | you, or its parent | `free()` / `queue_free()`. Freeing a node frees all its children. Nodes in the tree are freed when the tree shuts down. |

So in practice you almost never call `free()` on plain objects: your data classes extend `RefCounted` (the default when a script has no `extends`) or `Resource`, and your nodes are freed with the scene they belong to. The only objects you manage by hand are nodes that you create in code and never add to the tree, and the rare plain `Object` subclass.

```gdscript
# file: objects/memory.gd
extends SceneTree


class Data extends RefCounted:
	var label: String
	var other: Data  # a strong reference

	func _init(p_label: String) -> void:
		label = p_label

	func _notification(what: int) -> void:
		if what == NOTIFICATION_PREDELETE:
			print("    freed ", label)


func make_temp() -> void:
	var t := Data.new("temp")
	print("  in function, refs = ", t.get_reference_count())
	# t goes out of scope here -> count 0 -> freed at once


func _init() -> void:
	print("1. scope:")
	make_temp()
	print("  back in caller")

	print("2. sharing:")
	var a := Data.new("shared")
	var list: Array[Data] = [a, a]
	print("  refs = ", a.get_reference_count())
	list.clear()
	print("  after list.clear(), refs = ", a.get_reference_count())
	a = null
	print("  after a = null")

	print("3. a cycle leaks:")
	var x := Data.new("x")
	var y := Data.new("y")
	x.other = y
	y.other = x
	var probe: WeakRef = weakref(x)
	x = null
	y = null
	print("  x still alive after x = null and y = null: ", probe.get_ref() != null)

	print("4. a weak reference breaks the cycle:")
	var parent := Data.new("parent")
	var child := Data.new("child")
	parent.other = child
	var back: WeakRef = weakref(parent)  # does not count as a reference
	print("  weak ref resolves to ", (back.get_ref() as Data).label)
	parent = null
	print("  after parent = null, weak ref -> ", back.get_ref())
	child = null

	print("5. free() on a RefCounted:")
	quit()
	var r := Data.new("r")
	r.free()  # error, and the function stops here
```

```console
$ cd objects
$ godot --headless --no-header --script memory.gd
1. scope:
  in function, refs = 1
    freed temp
  back in caller
2. sharing:
  refs = 3
  after list.clear(), refs = 1
    freed shared
  after a = null
3. a cycle leaks:
  x still alive after x = null and y = null: true
4. a weak reference breaks the cycle:
  weak ref resolves to parent
    freed parent
  after parent = null, weak ref -> <null>
    freed child
5. free() on a RefCounted:
ERROR: Can't free a RefCounted object.
   at: callp (core/object/object.cpp:864)
   GDScript backtrace (most recent call first):
       [0] _init (res://memory.gd:60)
SCRIPT ERROR: Attempted to free a RefCounted object.
          at: _init (res://memory.gd:60)
          GDScript backtrace (most recent call first):
              [0] _init (res://memory.gd:60)
    freed r
    freed x
```

Read the output in order:

1. A local variable is a reference. When the function returns, the count drops to zero and the object is freed *at that moment*, before the caller prints its next line. There is no garbage collector pause and no "eventually".
2. An array holding the same object twice counts twice (`refs = 3`: `a` plus two slots).
3. **Cycles leak.** Two `RefCounted` objects that point at each other keep each other alive forever, even after every outside reference is gone. Typical case: a parent data object holds its children and each child holds its parent.
4. Break cycles with a `WeakRef` (`weakref(obj)`, then `get_ref()`, which returns `null` once the object is gone) or by storing an instance ID. Make the "owning" direction strong and the "back" direction weak.
5. `free()` on a `RefCounted` is an error. Drop the references instead (`r = null`).

The two `freed` lines at the very end come from the shutdown. Since 4.8, GDScript shuts down in several passes and clears script variables first, which also breaks leftover cycles, so this run ends without a leak warning (4.7.2 printed `WARNING: 4 ObjectDB instances were leaked at exit`). That is cosmetic: while the game runs, the cycle stays in memory.

**Nodes are not reference counted.** A `Node` that you create with `new()` or `instantiate()` and never add to the tree, or that you remove from the tree with `remove_child()` and forget, is an **orphan**: it lives until the program ends. Section [21](#21-freeing-nodes-queue_free-free-and-orphans) shows how to find orphans and how `queue_free()` differs from `free()`.

When the program exits with objects still alive, Godot prints a leak warning; `--verbose` lists the leaked objects:

```console
$ cd objects
$ printf 'extends SceneTree\n\nfunc _init() -> void:\n\tvar n := Node.new()\n\tquit()\n' > leak.gd
$ godot --headless --no-header --script leak.gd
WARNING: 1 ObjectDB instance was leaked at exit (run with `--verbose` for details).
   at: cleanup (core/object/object.cpp:2609)
$ godot --headless --no-header --verbose --script leak.gd 2>&1 | grep -A1 "Leaked instance"
Leaked instance: Node:<any> - Node path:
Hint: Leaked instances typically happen when nodes are removed from the scene tree (with `remove_child()`) but not freed (with `free()` or `queue_free()`).
```

---

## 4. `ClassDB`: the class registry

Every engine class registers itself in **`ClassDB`** at startup: its name, its parent class, and its methods, properties, signals, constants and enums. `ClassDB` is what makes the name-based `Object` API work, what the inspector reads to build its fields, what the documentation is generated from (`godot --doctool`), and what GDScript, C# and GDExtension bind to. You can query it from scripts, which is handy for tools, debug consoles, serialisers and editor plugins.

```gdscript
# file: objects/classdb.gd
extends SceneTree


func chain(cls: StringName) -> String:
	var parts: PackedStringArray = [cls]
	while ClassDB.get_parent_class(cls) != &"":
		cls = ClassDB.get_parent_class(cls)
		parts.append(cls)
	return " -> ".join(parts)


func _init() -> void:
	print(chain(&"Button"))
	print(chain(&"CharacterBody3D"))
	print("classes registered: ", ClassDB.get_class_list().size() > 1000)
	print("Sprite2D is a CanvasItem: ", ClassDB.is_parent_class(&"Sprite2D", &"CanvasItem"))
	print("direct and indirect subclasses of Container: ", ClassDB.get_inheriters_from_class(&"Container").size())

	# Abstract classes exist but cannot be instantiated.
	for cls: StringName in [&"Node", &"CanvasItem", &"Resource", &"Shape2D", &"PhysicsBody2D"]:
		print("  can_instantiate(%s) = %s" % [cls, ClassDB.can_instantiate(cls)])

	var timer: Object = ClassDB.instantiate(&"Timer")
	print("instantiated: ", timer.get_class(), ", wait_time = ", timer.get("wait_time"))
	timer.free()

	# Introspection.
	print("Node2D has method 'look_at': ", ClassDB.class_has_method(&"Node2D", &"look_at"))
	print("Node2D own properties: ", ClassDB.class_get_property_list(&"Node2D", true).size())
	print("default Node2D.scale: ", ClassDB.class_get_property_default_value(&"Node2D", &"scale"))
	print("Node.ProcessMode: ", ClassDB.class_get_enum_constants(&"Node", &"ProcessMode"))
	print("Node signals: ", ClassDB.class_get_signal_list(&"Node", true).map(
			func(s: Dictionary) -> String: return s.name).slice(0, 5), "...")
	var img: Image = ClassDB.class_call_static(&"Image", &"create_empty", 4, 2, false, Image.FORMAT_RGBA8)
	print("static call Image.create_empty -> ", img.get_size())
	quit()
```

```console
$ cd objects
$ godot --headless --no-header --script classdb.gd
Button -> BaseButton -> Control -> CanvasItem -> Node -> Object
CharacterBody3D -> PhysicsBody3D -> CollisionObject3D -> Node3D -> Node -> Object
classes registered: true
Sprite2D is a CanvasItem: true
direct and indirect subclasses of Container: 34
  can_instantiate(Node) = true
  can_instantiate(CanvasItem) = false
  can_instantiate(Resource) = true
  can_instantiate(Shape2D) = false
  can_instantiate(PhysicsBody2D) = false
instantiated: Timer, wait_time = 1.0
Node2D has method 'look_at': true
Node2D own properties: 13
default Node2D.scale: (1.0, 1.0)
Node.ProcessMode: ["PROCESS_MODE_INHERIT", "PROCESS_MODE_PAUSABLE", "PROCESS_MODE_WHEN_PAUSED", "PROCESS_MODE_ALWAYS", "PROCESS_MODE_DISABLED"]
Node signals: ["ready", "renamed", "tree_entered", "tree_exiting", "tree_exited"]...
static call Image.create_empty -> (4, 2)
```

`can_instantiate` is `false` for abstract classes such as `CanvasItem`, `Shape2D` or `PhysicsBody2D`: they exist only to be inherited. In the editor's *Create New Node* dialog they appear greyed out. `Resource` itself is concrete (an empty resource is valid).

### New in 4.8: `is_class_exposed` and the `can_instantiate` change

The registry also holds **internal classes**: classes the engine registers for its own use but does not expose to scripts or to the documentation (GDScript's own `GDScriptFunctionState`, the concrete physics servers, the built-in movie writers...). Before 4.8 there was no way to tell them apart from public classes. **New in 4.8:** `ClassDB.is_class_exposed(class)` returns `false` for them.

The second 4.8 change fixes an inconsistency. In 4.7, `ClassDB.can_instantiate("Hero")` returned `true` for a *global script class* (a script with `class_name Hero`), but `ClassDB.instantiate("Hero")` then failed, because `ClassDB` only holds engine and GDExtension classes. **In 4.8, `can_instantiate` no longer considers global script class names**: it reports an error and returns `false`. To work with script classes by name, use `ProjectSettings.get_global_class_list()`, which returns one dictionary per `class_name` with the class name, its base, its script path and whether it is abstract or a tool script.

```gdscript
# file: objects/classdb_48.gd
extends SceneTree


func _init() -> void:
	var hidden: PackedStringArray = []
	for cls in ClassDB.get_class_list():
		if not ClassDB.is_class_exposed(cls):
			hidden.append(cls)
	hidden.sort()
	print("internal (not exposed) classes: ", hidden.size())
	print("  for example: ", ", ".join(hidden.slice(0, 4)))

	# Script classes are not in ClassDB:
	print("class_exists(Hero): ", ClassDB.class_exists(&"Hero"))
	print("can_instantiate(Hero):")
	print(ClassDB.can_instantiate(&"Hero"))

	# The right way: the global class list.
	for info: Dictionary in ProjectSettings.get_global_class_list():
		if info.class == &"Hero":
			print("Hero: base=", info.base, " path=", info.path, " abstract=", info.is_abstract)
			var hero: Object = load(info.path).new()
			print("made one: ", hero)
			hero.free()
	quit()
```

```console
$ cd objects
$ godot --headless --no-header --script classdb_48.gd
internal (not exposed) classes: 17
  for example: GDScriptFunctionState, GDScriptNativeClass, GLTFDocumentExtensionPhysics, GLTFDocumentExtensionTextureKTX
class_exists(Hero): false
can_instantiate(Hero):
ERROR: Cannot get class 'Hero'.
   at: can_instantiate (core/object/class_db.cpp:834)
   GDScript backtrace (most recent call first):
       [0] _init (res://classdb_48.gd:17)
false
Hero: base=Object path=res://hero.gd abstract=false
made one: Hero(Ayla, 10/10)
```

In tools that take a class name from the user (a debug console, a level file, a mod), check `ClassDB.class_exists(name) and ClassDB.is_class_exposed(name) and ClassDB.can_instantiate(name)` before `ClassDB.instantiate(name)`, and look script classes up in `ProjectSettings.get_global_class_list()`.

---

## 5. `Node` and the node families

`Node` is the base of everything that can live in the scene tree. A bare `Node` has no position and draws nothing; it has a **name**, a **parent**, an ordered list of **children**, **groups**, a **process mode**, an optional **owner** and an optional script. Bare `Node`s are perfectly useful: game rules, state machines, managers and autoloads are usually plain `Node`s.

Everything else adds one capability on top. The main families:

| Family | Base class | Adds | Typical members |
|---|---|---|---|
| Logic | `Node` | nothing; tree membership, processing, signals | `Timer`, `AnimationPlayer`, `AudioStreamPlayer`, `HTTPRequest`, `MultiplayerSpawner`, `NavigationAgent2D`, your managers |
| 2D | `CanvasItem` → `Node2D` | a 2D transform (`position`, `rotation`, `scale`, `skew`), drawing, `visible`, `modulate`, `z_index` | `Sprite2D`, `CharacterBody2D`, `Area2D`, `TileMapLayer`, `Camera2D`, `GPUParticles2D` ([guide 05](05-2d.md)) |
| User interface | `CanvasItem` → `Control` | a rectangle (`position`, `size`), anchors, layout by containers, focus, GUI input, themes | `Button`, `Label`, `VBoxContainer`, `Panel`, `TextureRect` ([guide 09](09-ui-and-localization.md)) |
| 3D | `Node3D` | a 3D `Transform3D` (`basis` + `origin`), `visible` | `MeshInstance3D`, `Camera3D`, `DirectionalLight3D`, `CharacterBody3D`, `GridMap` ([guide 07](07-3d-and-rendering.md)) |
| Viewports | `Viewport` | its own render target, 2D canvas, 3D world, input routing | `Window` (the root, popups, dialogs), `SubViewport` |
| Layers | `CanvasLayer` | a separate 2D drawing layer with its own transform (HUDs that ignore the camera) | `CanvasLayer`, `ParallaxBackground` (legacy) |

Some rules that follow from the families:

- **Transforms are inherited through the family only.** A `Node2D` under another `Node2D` moves with it. A `Node2D` under a plain `Node` starts a new 2D hierarchy: the plain `Node` has no transform, so it breaks the chain. The same holds for `Node3D`.
- **`visible` is inherited** through `CanvasItem` and `Node3D` chains. `is_visible_in_tree()` tells you whether a node *and all its ancestors* are visible.
- A `Control` inside a `Node2D` works, but it is laid out relative to the `Node2D`. A `Control` inside a `Container` is positioned *by the container*; setting its `position` by hand is overwritten.
- A `CanvasLayer` cuts the 2D chain: its children draw on their own layer, unaffected by `Camera2D`. Put the HUD there.

```ini
; file: tree/project.godot
config_version=5

[application]
config/name="G02 Tree"
```

```gdscript
# file: tree/families.gd
extends SceneTree


func _initialize() -> void:
	var ship := Node2D.new()
	ship.name = "Ship"
	ship.position = Vector2(100, 50)
	ship.rotation_degrees = 90.0
	var gun := Node2D.new()
	gun.name = "Gun"
	gun.position = Vector2(20, 0)  # 20 px "in front of" the ship
	ship.add_child(gun)

	var logic := Node.new()
	logic.name = "Logic"
	var orphan_2d := Node2D.new()
	orphan_2d.name = "Marker"
	orphan_2d.position = Vector2(5, 5)
	logic.add_child(orphan_2d)  # Node2D under a plain Node: chain broken

	var hud := CanvasLayer.new()
	hud.name = "HUD"
	var score := Label.new()
	score.name = "Score"
	score.text = "Score: 0"
	hud.add_child(score)

	var world := Node3D.new()
	world.name = "World"
	world.position = Vector3(0, 10, 0)
	var camera := Camera3D.new()
	camera.name = "Camera"
	camera.position = Vector3(0, 2, 5)
	world.add_child(camera)

	for n: Node in [ship, logic, hud, world]:
		root.add_child(n)
	await process_frame  # the root enters the tree after _initialize()

	root.print_tree_pretty()
	print("Gun.global_position    = ", gun.global_position.round())
	print("Marker.global_position = ", orphan_2d.global_position)
	print("Camera.global_position = ", camera.global_position)
	ship.visible = false
	print("Gun.visible = ", gun.visible, ", Gun.is_visible_in_tree() = ", gun.is_visible_in_tree())
	print("Score label size (computed from the text): ", score.size.x > 0)
	quit()
```

```console
$ cd tree
$ godot --headless --no-header --script families.gd
 ┖╴root
    ┠╴Ship
    ┃  ┖╴Gun
    ┠╴Logic
    ┃  ┖╴Marker
    ┠╴HUD
    ┃  ┖╴Score
    ┖╴World
       ┖╴Camera

Gun.global_position    = (100.0, 70.0)
Marker.global_position = (5.0, 5.0)
Camera.global_position = (0.0, 12.0, 5.0)
Gun.visible = true, Gun.is_visible_in_tree() = false
Score label size (computed from the text): true
```

The gun sits 20 pixels along the ship's local x axis; the ship is rotated 90°, so in global coordinates the gun is 20 pixels *below* it (Godot's 2D y axis points down). The `Marker` reports its local position as its global one, because its parent `Logic` has no transform. `print_tree_pretty()` is a quick way to see a tree in the console; `get_tree_string_pretty()` returns the same text as a `String`.

### Names

Every child has a name that is unique among its siblings, because names are how paths find nodes. The rules:

- Names cannot contain `.` `:` `@` `/` `"` `%`; invalid characters are replaced with `_`. `String.validate_node_name()` does the same conversion for you.
- When you add a child whose name is already taken (or a node with no name), Godot picks a unique name. By default it is a cheap generated name like `@Node@2`, which is fast but ugly. Pass `force_readable_name = true` to `add_child()` to get `Enemy2`, `Enemy3`... instead; it costs more for large numbers of siblings.
- Names that start with `@` are reserved for generated names, which is why `@` is not allowed in names you choose.

```gdscript
# file: tree/names.gd
extends SceneTree


func _initialize() -> void:
	var first := Node.new()
	first.name = "Enemy"
	root.add_child(first)
	var clash := Node.new()
	clash.name = "Enemy"
	root.add_child(clash)  # name taken -> generated name
	var readable := Node.new()
	readable.name = "Enemy"
	root.add_child(readable, true)  # force_readable_name
	var unnamed := Node.new()
	root.add_child(unnamed)
	var bad := Node.new()
	bad.name = "door/1:a.b"
	root.add_child(bad)
	for child in root.get_children():
		print(child.name)
	print("validate_node_name: ", "x/y.z%w".validate_node_name())
	quit()
```

```console
$ cd tree
$ godot --headless --no-header --script names.gd
Enemy
@Node@2
Enemy2
@Node@3
door_1_a_b
validate_node_name: x_y_z_w
```

---

## 6. The scene tree

The **`SceneTree`** is the object that runs the game. It is a `MainLoop`: the engine's `main()` creates it, calls `initialize()`, then calls `process()`/`physics_process()` once per frame until it is told to quit. The tree owns:

- **`root`**, a `Window` node: the game window (or the only viewport in headless mode). Every node in the game is a descendant of it.
- **Autoloads**: nodes listed in *Project Settings → Globals → Autoload*, added as children of `root` before the main scene, in the order listed (section [20](#20-autoloads-singletons)).
- **`current_scene`**: the main scene (`application/run/main_scene`), another child of `root`. `change_scene_to_file()` swaps it.
- Groups, timers, tweens, the pause state, the multiplayer API and the frame signals (`process_frame`, `physics_frame`).

The path of a node in the tree is `/root/...`. A typical running game looks like this:

```text
/root                     Window   (SceneTree.root)
/root/Events              Node     autoload
/root/Music               Node     autoload
/root/Level1              Node2D   current_scene
/root/Level1/Player       CharacterBody2D (an instance of player.tscn)
/root/Level1/Player/Sprite2D
/root/Level1/HUD          CanvasLayer
```

`get_tree()` returns the tree from any node that is *inside* it. A node that is not in the tree has `get_tree() == null` and `is_inside_tree() == false`: it receives no callbacks, does not draw and does not collide. That is the main reason to add nodes to the tree; the other is memory (section [21](#21-freeing-nodes-queue_free-free-and-orphans)).

The examples so far used a script that **extends `SceneTree`** and is run with `--script`. That is the easiest way to try something without a scene. Two details:

- In `_init()` the tree is not running yet, so nodes you add do not enter the tree. `_initialize()` runs after `_init()`, but the root itself only enters the tree after `_initialize()` returns; that is why the examples `await process_frame` before using the tree.
- There is no main scene, so `current_scene` is `null`.

A real game has a main scene in `project.godot` instead. The next sections use small projects with a main scene, which is how your game will run.

---

## 7. The node life cycle

A node goes through these stages. The virtual methods (`_init`, `_enter_tree`, ...) are what you override in scripts; each also exists as a **notification** (section [8](#8-notifications)) and some as **signals**.

| Stage | Virtual method | Notification | Signal | Order in a branch |
|---|---|---|---|---|
| Created | `_init()` | (none for scripts) | | top-down, while the scene is instantiated |
| Got a parent | | `NOTIFICATION_PARENTED` | parent's `child_entered_tree` comes later | |
| Scene finished loading | | `NOTIFICATION_SCENE_INSTANTIATED` (scene root only) | | |
| Entered the tree | `_enter_tree()` | `NOTIFICATION_ENTER_TREE` | `tree_entered` | **parent first**, then children (pre-order) |
| All children entered | | `NOTIFICATION_POST_ENTER_TREE` | | children first |
| Ready | `_ready()` | `NOTIFICATION_READY` | `ready` | **children first**, then parent (post-order) |
| Running | `_process`, `_physics_process`, `_input`, ... | `NOTIFICATION_PROCESS`, ... | | by priority, then tree order |
| Leaving the tree | `_exit_tree()` | `NOTIFICATION_EXIT_TREE` | `tree_exiting`, then `tree_exited` | **children first** (last child first), then parent |
| Lost its parent | | `NOTIFICATION_UNPARENTED` | | |
| Freed | | `NOTIFICATION_PREDELETE` | | parent first, then it frees its children |

The two orders are worth memorising:

- **`_enter_tree` goes down** (parent before children): when a parent enters, its children are not in the tree yet.
- **`_ready` goes up** (children before parent): when a parent's `_ready` runs, all its children are ready. That is why a parent can safely call into its children in `_ready`, and why `@onready var label := $Label` works.

### A demo that prints the exact order

The probe script logs every stage. Each line shows the node's name; in `_init` the name is still empty, because a scene assigns properties (including `name`) *after* creating the object.

```ini
; file: lifecycle/project.godot
config_version=5

[application]
config/name="G02 Lifecycle"
run/main_scene="res://main.tscn"
```

```gdscript
# file: lifecycle/probe.gd
extends Node
## Logs every life-cycle step of the node it is attached to.


func _init() -> void:
	print("_init                 name='%s'" % name)


func _enter_tree() -> void:
	print("  _enter_tree         ", name)


func _ready() -> void:
	print("  _ready              ", name)


func _exit_tree() -> void:
	print("  _exit_tree          ", name)


func _notification(what: int) -> void:
	match what:
		NOTIFICATION_PARENTED:
			print("PARENTED              ", name)
		NOTIFICATION_SCENE_INSTANTIATED:
			print("SCENE_INSTANTIATED    ", name)
		NOTIFICATION_ENTER_TREE:
			print("ENTER_TREE            ", name)
		NOTIFICATION_POST_ENTER_TREE:
			print("POST_ENTER_TREE       ", name)
		NOTIFICATION_READY:
			print("READY                 ", name)
		NOTIFICATION_EXIT_TREE:
			print("EXIT_TREE             ", name)
		NOTIFICATION_UNPARENTED:
			print("UNPARENTED            ", name)
		NOTIFICATION_PREDELETE:
			print("PREDELETE             ", name)
```

The scene is written by hand here (section [13](#13-the-tscn-format-owner-and-saving-scenes) explains the format line by line). `Main` has children `A` and `B`; `A` has a child `A1`. All four use the probe script.

```ini
; file: lifecycle/main.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://probe.gd" id="1_probe"]

[node name="Main" type="Node"]
script = ExtResource("1_probe")

[node name="A" type="Node" parent="."]
script = ExtResource("1_probe")

[node name="A1" type="Node" parent="A"]
script = ExtResource("1_probe")

[node name="B" type="Node" parent="."]
script = ExtResource("1_probe")
```

`--quit-after 2` stops the game after two frames, so we also see the shutdown.

```console
$ cd lifecycle
$ godot --headless --no-header --quit-after 2
_init                 name=''
_init                 name=''
PARENTED              A
_init                 name=''
PARENTED              A1
_init                 name=''
PARENTED              B
SCENE_INSTANTIATED    Main
PARENTED              Main
ENTER_TREE            Main
  _enter_tree         Main
ENTER_TREE            A
  _enter_tree         A
ENTER_TREE            A1
  _enter_tree         A1
ENTER_TREE            B
  _enter_tree         B
POST_ENTER_TREE       A1
  _ready              A1
READY                 A1
POST_ENTER_TREE       A
  _ready              A
READY                 A
POST_ENTER_TREE       B
  _ready              B
READY                 B
POST_ENTER_TREE       Main
  _ready              Main
READY                 Main
  _exit_tree          B
EXIT_TREE             B
  _exit_tree          A1
EXIT_TREE             A1
  _exit_tree          A
EXIT_TREE             A
  _exit_tree          Main
EXIT_TREE             Main
PREDELETE             Main
UNPARENTED            Main
PREDELETE             B
UNPARENTED            B
PREDELETE             A
UNPARENTED            A
PREDELETE             A1
UNPARENTED            A1
```

What the output shows:

1. **Instantiation** (the first seven lines) happens before anything is in the tree: each node is created (`_init`), its properties are set, and it is attached to its parent (`PARENTED`). The scene root gets `SCENE_INSTANTIATED` when its whole branch is built. Then the root is added to the tree (`PARENTED Main`, its parent being `/root`).
2. **Entering**: `ENTER_TREE`/`_enter_tree` go top-down: `Main`, `A`, `A1`, `B`. The notification comes first, then the virtual method.
3. **Ready**: bottom-up, and per node `POST_ENTER_TREE` → `_ready` → `READY`. `A1` is ready before `A`, and `A` and `B` before `Main`.
4. **Shutdown** (after two frames): `_exit_tree` runs children first, last child first: `B`, then `A1`, `A`, and `Main` last. Then the nodes are freed: `Main` gets `PREDELETE` first and then frees its children.

Two practical consequences:

- **Do not use the scene in `_init()`.** Exported properties still have their default values (the scene assigns them afterwards), the node has no parent and is not in the tree. Use `_init()` only for things that do not depend on either: creating internal objects, setting defaults. And give `_init()` no required parameters in scripts that are used in scenes: the scene loader calls `_init()` with no arguments.
- **Use `_ready()` for setup that needs children or the tree**, and `_enter_tree()` for things that must happen every time the node enters (registering in a manager, for example), with the matching cleanup in `_exit_tree()`.

### Removing, re-adding, `request_ready()` and freeing

`_ready()` runs **once** per node, the first time it enters the tree. If you remove a node and add it again (or move it to another parent), `_enter_tree` and `_exit_tree` run again, but `_ready` does not, unless you call **`request_ready()`** before adding it back. `@onready` variables are also initialised only once, just before the first `_ready`.

```gdscript
# file: lifecycle/runtime.gd
extends Node
## Drives a few tree operations on the probe nodes and prints what happens.


func _ready() -> void:
	run.call_deferred()  # wait until the whole scene is ready


func run() -> void:
	var a: Node = $A
	print("--- remove_child(A)")
	remove_child(a)
	print("A inside tree: ", a.is_inside_tree(), ", ready: ", a.is_node_ready())
	print("--- add_child(A) again")
	add_child(a)
	print("--- remove, request_ready(), add again")
	remove_child(a)
	a.request_ready()
	add_child(a)
	print("--- B.queue_free()")
	var b: Node = $B
	b.queue_free()
	print("B still valid right after queue_free(): ", is_instance_valid(b),
			", queued: ", b.is_queued_for_deletion())
	await get_tree().process_frame
	print("B valid after the frame ended: ", is_instance_valid(b))
	get_tree().quit()
```

```ini
; file: lifecycle/runtime.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://runtime.gd" id="1_run"]
[ext_resource type="Script" path="res://probe.gd" id="2_probe"]

[node name="Runtime" type="Node"]
script = ExtResource("1_run")

[node name="A" type="Node" parent="."]
script = ExtResource("2_probe")

[node name="B" type="Node" parent="."]
script = ExtResource("2_probe")
```

Passing a scene path on the command line runs that scene instead of the main scene:

```console
$ cd lifecycle
$ godot --headless --no-header res://runtime.tscn
_init                 name=''
PARENTED              A
_init                 name=''
PARENTED              B
ENTER_TREE            A
  _enter_tree         A
ENTER_TREE            B
  _enter_tree         B
POST_ENTER_TREE       A
  _ready              A
READY                 A
POST_ENTER_TREE       B
  _ready              B
READY                 B
--- remove_child(A)
  _exit_tree          A
EXIT_TREE             A
UNPARENTED            A
A inside tree: false, ready: true
--- add_child(A) again
PARENTED              A
ENTER_TREE            A
  _enter_tree         A
POST_ENTER_TREE       A
--- remove, request_ready(), add again
  _exit_tree          A
EXIT_TREE             A
UNPARENTED            A
PARENTED              A
ENTER_TREE            A
  _enter_tree         A
POST_ENTER_TREE       A
  _ready              A
READY                 A
--- B.queue_free()
B still valid right after queue_free(): true, queued: true
PREDELETE             B
  _exit_tree          B
EXIT_TREE             B
UNPARENTED            B
B valid after the frame ended: false
  _exit_tree          A
EXIT_TREE             A
PREDELETE             A
UNPARENTED            A
```

New facts from this run:

- After `remove_child(A)` the node is out of the tree (`_exit_tree`, `UNPARENTED`) but still alive and still "ready" (`is_node_ready()` is `true`). Adding it back gives `_enter_tree` but **no `_ready`**.
- After `request_ready()`, the next entry runs `_ready` again. Use it when a node's `_ready` builds state that must be rebuilt in its new place. Note that `@onready` variables are *not* re-evaluated.
- `queue_free()` does not free immediately. The node stays valid until the end of the current frame; `is_queued_for_deletion()` tells you it is scheduled. Then **`PREDELETE` comes first, while the node is still in the tree**, followed by `_exit_tree` and `UNPARENTED`. So in a `PREDELETE` handler `get_tree()` still works.
- At shutdown, the tree frees the remaining nodes, so `A` exits too.

---

## 8. Notifications

A **notification** is an integer message sent to an object with `object.notification(what)`. The object's class handles it in C++, and then the script's `_notification(what)` receives it. All the life-cycle steps above are notifications; the virtual methods (`_ready`, `_process`, `_enter_tree`...) are convenience wrappers that the engine calls while handling the matching notification.

Why do notifications exist next to virtual methods? Three reasons:

1. **Many events have no virtual method**: `NOTIFICATION_WM_CLOSE_REQUEST` (the user closed the window), `NOTIFICATION_APPLICATION_PAUSED`/`RESUMED` (mobile app sent to the background), `NOTIFICATION_TRANSLATION_CHANGED` (the language changed), `NOTIFICATION_WM_SIZE_CHANGED`, `NOTIFICATION_OS_MEMORY_WARNING`, `CanvasItem.NOTIFICATION_VISIBILITY_CHANGED`, `Node3D.NOTIFICATION_TRANSFORM_CHANGED`, `NOTIFICATION_CHILD_ORDER_CHANGED`, `NOTIFICATION_PATH_RENAMED`, `NOTIFICATION_PAUSED`/`UNPAUSED`, and the `PREDELETE` you saw.
2. **They reach every class in the inheritance chain.** A GDScript `_notification` is called for the base script *and* the derived script, without `super`. Virtual methods such as `_ready` are not: if a derived script overrides `_ready`, the base script's `_ready` runs only if the derived one calls `super()`.
3. **They can be broadcast** to a whole branch with `propagate_notification(what)`, or to a group with `SceneTree.notify_group()`.

Some notifications are only sent if you ask for them, because they would be expensive for every node: `Node2D`/`Node3D` send `NOTIFICATION_TRANSFORM_CHANGED` only after `set_notify_transform(true)` (and `NOTIFICATION_LOCAL_TRANSFORM_CHANGED` after `set_notify_local_transform(true)`).

```gdscript
# file: tree/base_unit.gd
class_name BaseUnit
extends Node2D


func _ready() -> void:
	print("BaseUnit._ready (only if the child calls super)")


func _notification(what: int) -> void:
	if what == NOTIFICATION_READY:
		print("BaseUnit._notification(READY)  <- always runs")
```

```gdscript
# file: tree/archer.gd
class_name Archer
extends BaseUnit

const NOTIFICATION_ROUND_STARTED := 9001  # custom: pick values far from the engine's


func _ready() -> void:
	print("Archer._ready")  # no super() here


func _notification(what: int) -> void:
	match what:
		NOTIFICATION_READY:
			print("Archer._notification(READY)")
		NOTIFICATION_TRANSFORM_CHANGED:
			print("Archer moved to ", global_position)
		NOTIFICATION_ROUND_STARTED:
			print("Archer: round started")
		NOTIFICATION_WM_CLOSE_REQUEST:
			print("Archer: window close requested, saving...")
```

```gdscript
# file: tree/notifications.gd
extends SceneTree


func _initialize() -> void:
	var archer := Archer.new()
	root.add_child(archer)
	await process_frame
	print("--- transform notifications are opt-in:")
	archer.position = Vector2(1, 1)  # nothing printed
	archer.set_notify_transform(true)
	archer.position = Vector2(2, 2)
	await process_frame  # TRANSFORM_CHANGED is delivered later, once per frame at most
	print("--- a custom notification broadcast to the whole tree:")
	root.propagate_notification(Archer.NOTIFICATION_ROUND_STARTED)
	print("--- simulate the user closing the window:")
	auto_accept_quit = false  # we decide when to quit
	root.propagate_notification(Node.NOTIFICATION_WM_CLOSE_REQUEST)
	quit()
```

```console
$ cd tree
$ (godot --headless --no-header --quiet --import; true) >/dev/null 2>&1
$ godot --headless --no-header --script notifications.gd
Archer._ready
BaseUnit._notification(READY)  <- always runs
Archer._notification(READY)
Archer moved to (0.0, 0.0)
--- transform notifications are opt-in:
Archer moved to (2.0, 2.0)
--- a custom notification broadcast to the whole tree:
Archer: round started
--- simulate the user closing the window:
Archer: window close requested, saving...
```

Read it line by line:

- `Archer._ready` runs, `BaseUnit._ready` does not (no `super()`), but **both** `_notification` methods receive `READY`, base class first. If you need setup in a base class that subclasses cannot forget to call, put it in `_notification(NOTIFICATION_READY)` (or `NOTIFICATION_ENTER_TREE`) instead of `_ready`.
- `Archer moved to (0.0, 0.0)` is printed once on the first frame, when the node entered the tree, even before opting in. After that, `position = (1, 1)` sends nothing; after `set_notify_transform(true)` the change to `(2, 2)` is reported. The notification is not sent at the moment of the assignment: the engine collects transform changes and delivers them later in the frame, once per node.
- `propagate_notification()` calls `notification()` on the node and all its descendants; `notify_group()` (section [17](#17-groups)) does it for a group.
- With `auto_accept_quit = false` (also a project setting, *Application → Config → Auto Accept Quit*), closing the window only sends `NOTIFICATION_WM_CLOSE_REQUEST` to every node; the game keeps running until you call `get_tree().quit()`. That is the standard "Save before quitting?" hook. On Android the back button sends `NOTIFICATION_WM_GO_BACK_REQUEST` (and quits unless `quit_on_go_back` is `false`).

Custom notification numbers are fine for broadcasting simple events down a branch, but signals (section [18](#18-signals-in-depth)) and groups are clearer for most game events. Keep custom numbers well above the engine's (the engine uses values below 10000 in practice, e.g. `NOTIFICATION_WM_CLOSE_REQUEST` is 1006, `NOTIFICATION_TRANSLATION_CHANGED` is 2010).

---

## 9. Processing: `_process` and `_physics_process`

Once a node is in the tree, the engine can call two per-frame methods on it:

| | `_process(delta)` | `_physics_process(delta)` |
|---|---|---|
| Called | once per **rendered frame** | once per **physics tick**, at a fixed rate |
| Rate | as fast as rendering goes (limited by V-Sync or `Engine.max_fps`) | `Engine.physics_ticks_per_second` (project setting *Physics → Common → Physics Ticks per Second*, default 60) |
| `delta` | varies from frame to frame | constant: `1.0 / physics_ticks_per_second` (times `Engine.time_scale`) |
| Use for | visuals, animation, UI, camera smoothing, timers in game logic | movement with physics bodies (`move_and_slide`), forces, anything that must be deterministic |

Both are enabled automatically **if the script defines the method**. You can switch them off and on with `set_process(false)` / `set_physics_process(false)` (and check with `is_processing()`). A disabled callback costs nothing.

On a frame where rendering is slower than physics, the engine runs **several** physics ticks before the next `_process`; on a fast frame it may run **none**. `Engine.max_physics_steps_per_frame` (default 8) caps the catch-up so that a long stall does not cause a "spiral of death". Physics interpolation (in [guide 06](06-physics.md)) smooths the visual result when the render rate and the tick rate differ.

### Order: priorities and tree order

Every frame the tree walks all processing nodes. The order is:

1. **`process_priority`** (for `_process`) and **`process_physics_priority`** (for `_physics_process`): lower values run first, default `0`. They are independent: a node can be first in physics and last in process.
2. For equal priority, **tree order**: depth-first, parent before children, siblings in child order (the same order as `_enter_tree`).

Per frame, the main loop does roughly this: input events → physics ticks (each: `physics_frame` signal, `_physics_process` of all nodes, then the physics server step) → `process_frame` signal → `_process` of all nodes → deferred calls and deletions → rendering.

```ini
; file: processing/project.godot
config_version=5

[application]
config/name="G02 Processing"
run/main_scene="res://main.tscn"

[physics]
common/physics_ticks_per_second=30
```

```gdscript
# file: processing/worker.gd
extends Node


func _process(_delta: float) -> void:
	print("  _process          ", name, " (priority ", process_priority, ")")


func _physics_process(_delta: float) -> void:
	print("  _physics_process  ", name, " (physics priority ", process_physics_priority, ")")
```

```gdscript
# file: processing/main.gd
extends Node


func _ready() -> void:
	print("physics ticks per second: ", Engine.physics_ticks_per_second)
	get_tree().physics_frame.connect(func() -> void: print("physics_frame signal"))
	get_tree().process_frame.connect(func() -> void: print("process_frame signal"))


func _physics_process(delta: float) -> void:
	print("  _physics_process  Main, delta = %.4f" % delta)


func _process(delta: float) -> void:
	print("  _process          Main, delta = %.4f" % delta)
	get_tree().quit()  # one frame is enough; quit() takes effect at the end of the frame
```

The scene sets the priorities in the file. `Early` has `process_priority = -10` so it runs first even though it is the last child. `Late` has `process_physics_priority = 10`.

```ini
; file: processing/main.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://main.gd" id="1_main"]
[ext_resource type="Script" path="res://worker.gd" id="2_worker"]

[node name="Main" type="Node"]
script = ExtResource("1_main")

[node name="Late" type="Node" parent="."]
process_physics_priority = 10
script = ExtResource("2_worker")

[node name="Normal" type="Node" parent="."]
script = ExtResource("2_worker")

[node name="Early" type="Node" parent="."]
process_priority = -10
script = ExtResource("2_worker")
```

`--fixed-fps 30` makes the engine pretend every frame lasts exactly 1/30 s, so there is exactly one physics tick per frame and the output is deterministic:

```console
$ cd processing
$ godot --headless --no-header --fixed-fps 30
physics ticks per second: 30
physics_frame signal
  _physics_process  Main, delta = 0.0333
  _physics_process  Normal (physics priority 0)
  _physics_process  Early (physics priority 0)
  _physics_process  Late (physics priority 10)
process_frame signal
  _process          Early (priority -10)
  _process          Main, delta = 0.0333
  _process          Late (priority 0)
  _process          Normal (priority 0)
```

The output confirms the rules:

- `Main` runs first among priority-0 nodes in both lists because it is the parent (tree order).
- In physics, `Late` (physics priority 10) runs last; in process it is back in tree order, because the two priorities are separate. `Early` (process priority -10) runs before everyone in `_process`, but in tree order in `_physics_process`.
- `physics_frame` is emitted before the physics callbacks, `process_frame` before the process callbacks.
- `delta` is 1/30 s in both, because the physics rate is 30 and `--fixed-fps 30` fixes the frame time.

Priorities are the clean way to say "the camera follows after everything moved" (camera: high `process_priority`) or "the input reader runs before the movement code" (low priority). The alternative, relying on tree order, breaks as soon as someone reorders nodes in the editor.

### `delta`, `Engine.time_scale` and the physics rate

Always multiply speeds by `delta` in `_process`, so movement is the same at 30 and at 144 frames per second: `position.x += speed * delta`. In `_physics_process`, `delta` is constant, but still use it, because it changes if you change the tick rate or the time scale.

`Engine.time_scale` (default `1.0`) scales the `delta` of both callbacks, `SceneTreeTimer`s, `Timer` nodes, tweens and animations: `0.5` is slow motion, `2.0` fast forward, `0.0` freezes game time (but unlike pausing, callbacks still run with `delta = 0`). It does **not** change how *often* physics ticks: at 20 ticks per second and `time_scale = 0.5`, there are still 20 ticks per real second, each advancing the simulation by 0.025 s instead of 0.05 s.

```gdscript
# file: processing/time_scale.gd
extends SceneTree
## SceneTree scripts can override MainLoop's _process/_physics_process directly.
## Returning true from them ends the main loop.

var frames: int = 0
var ticks: int = 0
var game_time: float = 0.0


func _initialize() -> void:
	Engine.physics_ticks_per_second = 20
	Engine.time_scale = 0.5
	create_timer(1.0).timeout.connect(
			func() -> void: print("1 s game-time timer fired at frame ", frames))
	# create_timer(time, process_always, process_in_physics, ignore_time_scale)
	create_timer(1.0, true, false, true).timeout.connect(
			func() -> void: print("1 s real-time timer fired at frame ", frames))


func _physics_process(delta: float) -> bool:
	ticks += 1
	if ticks == 1:
		print("physics delta = %.4f (1/20 s x 0.5)" % delta)
	return false


func _process(delta: float) -> bool:
	frames += 1
	game_time += delta
	if frames == 10:
		print("process delta = %.4f (1/60 s x 0.5)" % delta)
	if frames == 120:  # 2 real seconds at --fixed-fps 60
		print("after %d frames: %d physics ticks, game time %.1f s" % [frames, ticks, game_time])
		return true
	return false
```

```console
$ cd processing
$ godot --headless --no-header --fixed-fps 60 --script time_scale.gd
physics delta = 0.0250 (1/20 s x 0.5)
process delta = 0.0083 (1/60 s x 0.5)
1 s real-time timer fired at frame 59
1 s game-time timer fired at frame 119
after 120 frames: 40 physics ticks, game time 1.0 s
```

Two real seconds pass (120 frames at a fixed 60 fps); game time advances only one second. The timer created with `ignore_time_scale = true` fires after one *real* second (frame 59-60), the normal one after one second of game time (frame 119-120). There are 40 physics ticks, 20 per real second, as explained above.

`physics_ticks_per_second` can be changed at run time, but it is usually set once in the project settings. Higher rates (120, 240) make fast objects collide more reliably and cost more CPU; 60 is right for most games. Do not use `Engine.max_fps` or V-Sync to "fix" logic that is not multiplied by `delta`.

### Internal processing

Engine nodes need per-frame work even when your script does not define `_process` (an `AnimationPlayer` advancing, a `Timer` counting down). They use separate **internal** callbacks, `set_process_internal(true)` and `NOTIFICATION_INTERNAL_PROCESS`/`NOTIFICATION_INTERNAL_PHYSICS_PROCESS`, so `set_process(false)` on a `Timer` does not stop it (use `stop()` or `paused`). Scripts can use internal processing too, which is handy in a base class that must tick even if a subclass defines its own `_process`.

---

## 10. Process modes and pausing

`get_tree().paused = true` pauses the game. What "paused" means for each node depends on its **process mode** (`process_mode` property, *Inspector → Node → Process → Mode*):

| Mode | Runs when the tree is not paused | Runs when paused | Typical use |
|---|---|---|---|
| `PROCESS_MODE_INHERIT` (default) | like its parent | like its parent | almost everything |
| `PROCESS_MODE_PAUSABLE` | yes | no | gameplay (this is what the root uses, so INHERIT means pausable by default) |
| `PROCESS_MODE_WHEN_PAUSED` | no | yes | pause menu |
| `PROCESS_MODE_ALWAYS` | yes | yes | music, fade transitions, the global HUD, debug overlays |
| `PROCESS_MODE_DISABLED` | no | no | switch a whole branch off without removing it |

"Runs" means *everything*: `_process`, `_physics_process`, input callbacks (`_input`, `_unhandled_input`, GUI input), `Timer` nodes, `AnimationPlayer`, `AnimatedSprite2D`, particles, and the physics simulation of bodies. A paused `RigidBody2D` freezes in mid-air. `_ready`, `_enter_tree` and signals are not affected: a paused node still receives signals and still runs code you call directly.

When a node switches between running and not running because of pausing, it receives `NOTIFICATION_PAUSED` or `NOTIFICATION_UNPAUSED`. `can_process()` tells whether the node runs right now.

```ini
; file: pausing/project.godot
config_version=5

[application]
config/name="G02 Pausing"
run/main_scene="res://game.tscn"
```

```gdscript
# file: pausing/counter.gd
extends Node
## Counts how many frames this node processed.

var processed: int = 0


func _process(_delta: float) -> void:
	processed += 1


func _notification(what: int) -> void:
	if what == NOTIFICATION_PAUSED:
		print("  ", name, " got NOTIFICATION_PAUSED")
	elif what == NOTIFICATION_UNPAUSED:
		print("  ", name, " got NOTIFICATION_UNPAUSED")
```

```gdscript
# file: pausing/game.gd
extends Node

var frame: int = 0
@onready var counters: Array[Node] = find_children("*", "Node", true).filter(
		func(n: Node) -> bool: return "processed" in n)


func _ready() -> void:
	# The driver must keep running while paused. Its children inherit ALWAYS
	# unless they set their own mode: that is why World is explicitly PAUSABLE.
	process_mode = Node.PROCESS_MODE_ALWAYS


func _process(_delta: float) -> void:
	frame += 1
	if frame == 10:
		report("after 10 running frames")
		print("pausing")
		get_tree().paused = true
	elif frame == 20:
		report("after 10 paused frames")
		print("unpausing")
		get_tree().paused = false
	elif frame == 21:
		get_tree().quit()


func report(title: String) -> void:
	print(title, ":")
	for c in counters:
		print("  %-22s mode=%-11s can_process=%-5s processed=%d" % [
				get_path_to(c), mode_name(c.process_mode), c.can_process(), c.processed])
		c.processed = 0


func mode_name(mode: ProcessMode) -> String:
	return ["INHERIT", "PAUSABLE", "WHEN_PAUSED", "ALWAYS", "DISABLED"][mode]
```

`process_mode` values in a `.tscn` are the enum integers: 1 = `PAUSABLE`, 2 = `WHEN_PAUSED`, 3 = `ALWAYS`, 4 = `DISABLED` (0 = `INHERIT` is the default and is not written).

```ini
; file: pausing/game.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://game.gd" id="1_game"]
[ext_resource type="Script" path="res://counter.gd" id="2_counter"]

[node name="Game" type="Node"]
script = ExtResource("1_game")

[node name="World" type="Node" parent="."]
process_mode = 1
script = ExtResource("2_counter")

[node name="Player" type="Node" parent="World"]
script = ExtResource("2_counter")

[node name="PauseMenu" type="Node" parent="."]
process_mode = 2
script = ExtResource("2_counter")

[node name="ResumeButton" type="Node" parent="PauseMenu"]
script = ExtResource("2_counter")

[node name="Music" type="Node" parent="."]
process_mode = 3
script = ExtResource("2_counter")

[node name="Debug" type="Node" parent="."]
process_mode = 4
script = ExtResource("2_counter")
```

```console
$ cd pausing
$ godot --headless --no-header --fixed-fps 60
after 10 running frames:
  World                  mode=PAUSABLE    can_process=true  processed=9
  World/Player           mode=INHERIT     can_process=true  processed=9
  PauseMenu              mode=WHEN_PAUSED can_process=false processed=0
  PauseMenu/ResumeButton mode=INHERIT     can_process=false processed=0
  Music                  mode=ALWAYS      can_process=true  processed=9
  Debug                  mode=DISABLED    can_process=false processed=0
pausing
  World got NOTIFICATION_PAUSED
  Player got NOTIFICATION_PAUSED
  PauseMenu got NOTIFICATION_UNPAUSED
  ResumeButton got NOTIFICATION_UNPAUSED
after 10 paused frames:
  World                  mode=PAUSABLE    can_process=false processed=0
  World/Player           mode=INHERIT     can_process=false processed=0
  PauseMenu              mode=WHEN_PAUSED can_process=true  processed=10
  PauseMenu/ResumeButton mode=INHERIT     can_process=true  processed=10
  Music                  mode=ALWAYS      can_process=true  processed=10
  Debug                  mode=DISABLED    can_process=false processed=0
unpausing
  World got NOTIFICATION_UNPAUSED
  Player got NOTIFICATION_UNPAUSED
  PauseMenu got NOTIFICATION_PAUSED
  ResumeButton got NOTIFICATION_PAUSED
```

What the run shows:

- While running, `PauseMenu` (`WHEN_PAUSED`) and its `INHERIT` child do not process at all; `Debug` (`DISABLED`) never does.
- After `paused = true`, the pausable branch stops at once (in the same frame) and the pause menu starts. `Music` (`ALWAYS`) never notices.
- **`NOTIFICATION_PAUSED`/`UNPAUSED` describe the node's own processing, not the tree.** When the tree pauses, the pause *menu* receives `UNPAUSED`, because it starts running. Use these notifications to stop and resume things the engine does not pause for you, such as a video stream or a network timer measured with `Time.get_ticks_msec()`.
- **INHERIT means "same as my parent", not "pausable".** `Game` is `ALWAYS` (it is the driver), so `World` had to be set to `PAUSABLE` explicitly; without that line, `Player` would keep running during the pause. The usual layout is to keep the scene root at `INHERIT` (pausable) and mark only the pause menu, the music and the transitions.

Other things pausing affects or does not affect:

- `SceneTree.create_timer(time, process_always = true)`: such timers keep running while paused unless you pass `false`. `Timer` nodes follow their node's process mode (and have their own `paused` property).
- Tweens created with `create_tween()` on a node follow that node; `Tween.set_pause_mode()` overrides it.
- Input callbacks (`_input`, `_unhandled_input`, `Control._gui_input`) reach only nodes that can process: a paused game does not react to input, the pause menu does.
- `Engine.time_scale = 0` is *not* a pause: callbacks still run, with `delta = 0`.

---

## 11. Process thread groups (multithreaded processing)

By default every `_process` and `_physics_process` runs on the main thread, one node after another. Since Godot 4.1 you can split the tree into **process thread groups** (`process_thread_group`, *Inspector → Node → Process → Thread Group*):

| Value | Meaning |
|---|---|
| `PROCESS_THREAD_GROUP_INHERIT` (default) | belong to the parent's group |
| `PROCESS_THREAD_GROUP_MAIN_THREAD` | start a group processed on the main thread |
| `PROCESS_THREAD_GROUP_SUB_THREAD` | start a group processed on a worker thread (`WorkerThreadPool`) |

Groups with the same `process_thread_group_order` run *in parallel*; lower orders run first. Within a group, nodes run in the usual order. The catch is that a node in a sub-thread group may only touch nodes **of its own group**. Everything else must be done through thread-safe messages:

- `call_deferred()` / `set_deferred()` and `Callable.call_deferred()`: run on the main thread at the end of the frame.
- `call_deferred_thread_group()`, `set_deferred_thread_group()`, `notify_deferred_thread_group()`: run when the *target's* group is processed next.
- `call_thread_safe()`, `set_thread_safe()`, `notify_thread_safe()`: run immediately if the caller is on the right thread, otherwise deferred.
- `process_thread_messages` (`FLAG_PROCESS_THREAD_MESSAGES*`) decides whether a sub-thread group handles its queued messages before `_process`, before `_physics_process`, or both.

Thread groups pay off for many independent, CPU-heavy nodes (hundreds of agents doing their own pathfinding math). For a handful of nodes the synchronisation costs more than it saves. Threads in general are in [guide 12](12-networking-multiplayer-and-threads.md).

```gdscript
# file: tree/thread_groups.gd
extends SceneTree


class Scoreboard extends Node:
	var results: PackedStringArray = []

	func add_result(who: String, value: int, on_main_thread: bool) -> void:
		# Runs on the main thread (deferred), so touching this node is safe.
		results.append("%s: %d (computed on main thread: %s)" % [who, value, on_main_thread])


class Worker extends Node:
	var board: Scoreboard
	var bad: bool = false
	var done: bool = false

	func _process(_delta: float) -> void:
		if done:
			return
		done = true
		var total: int = 0
		for i in 200_000:  # some CPU work
			total += i % 7
		var on_main := OS.get_thread_caller_id() == OS.get_main_thread_id()
		if bad:
			board.name = "Renamed"  # touching a node of another group: refused
		# Correct: queue the call; it runs on the main thread at the end of the frame.
		board.add_result.call_deferred(String(name), total, on_main)


func _initialize() -> void:
	var board := Scoreboard.new()
	board.name = "Scoreboard"
	root.add_child(board)
	for g in 2:
		var group := Node.new()
		group.name = "Group%d" % g
		group.process_thread_group = Node.PROCESS_THREAD_GROUP_SUB_THREAD
		var worker := Worker.new()
		worker.name = "Worker%d" % g
		worker.board = board
		worker.bad = g == 0
		group.add_child(worker)
		root.add_child(group)
	await process_frame
	await process_frame
	board.results.sort()  # the workers ran in parallel: arrival order is random
	print("\n".join(board.results))
	quit()
```

```console
$ cd tree
$ godot --headless --no-header --script thread_groups.gd
ERROR: Changing the name to nodes inside the SceneTree is only allowed from the main thread. Use `set_name.call_deferred(new_name)`.
   at: set_name (scene/main/node.cpp:1440)
   GDScript backtrace (most recent call first):
       [0] _process (res://thread_groups.gd:27)
Worker0: 599994 (computed on main thread: false)
Worker1: 599994 (computed on main thread: false)
```

Both workers ran on worker threads. `Worker0` tried to rename a node outside its group and was refused; the error message tells you what to do instead. The results are sorted before printing because the two workers really run at the same time, so their deferred calls arrive in a random order.

---

## 12. Scenes and `PackedScene`

A **scene** is a tree of nodes saved to a file. In memory it is a **`PackedScene`** resource: a compact, flat description of the nodes (type, name, parent), their non-default property values, their groups and their signal connections. A `PackedScene` is *not* a tree of nodes: it is a recipe. **`instantiate()`** follows the recipe and returns a brand-new branch of nodes, whose root you then add to the tree.

```gdscript
const ENEMY_SCENE: PackedScene = preload("res://enemy.tscn")  # loaded when the script loads

func spawn(at: Vector2) -> void:
	var enemy := ENEMY_SCENE.instantiate() as Enemy  # a new, independent copy
	enemy.position = at                               # configure it before it enters the tree
	add_child(enemy)                                  # now _enter_tree/_ready run
```

Key facts:

- **Every `instantiate()` makes independent nodes.** Changing one enemy's `hp` does not change another's.
- **Resources inside the scene are shared** between all copies: the `CircleShape2D` of the hit box, a material, a texture. They are loaded once and referenced by every instance. That is good for memory, but if you change `shape.radius` at run time, every enemy changes. Mark the resource *Local to Scene* (`resource_local_to_scene = true`) to get one copy per instance, or `duplicate()` it in code. Resources are the topic of [guide 04](04-resources-data-and-saving.md).
- **`preload()` versus `load()`**: `preload` loads at script-compile time (the path must be a constant) and the scene stays in memory while the script is loaded; `load` loads when the line runs. Both return the cached `PackedScene` if it is already loaded. For big scenes loaded on demand, see `ResourceLoader.load_threaded_request()` in guide 04.
- The instance root remembers where it came from in **`scene_file_path`**. Its descendants have an empty `scene_file_path` (unless they are themselves instances of another scene) and their **`owner`** is the instance root (section [13](#13-the-tscn-format-owner-and-saving-scenes)).
- **Configure before adding.** Set properties after `instantiate()` and before `add_child()`, so `_ready` sees the final values. If a value must be passed in, give the scene's script a `setup(...)` method and call it before `add_child`, or use exported properties. `_init()` cannot take arguments in scene scripts.

### A first scene, by hand

The enemy is a `Node2D` with a sprite, a hit box with a circle shape, and a cooldown timer whose `timeout` signal is connected to the enemy's script. It is written by hand here; in the editor you would build it in the *Scene* dock and save it with *Scene → Save Scene* (`Ctrl+S`).

```ini
; file: scenes/project.godot
config_version=5

[application]
config/name="G02 Scenes"
```

```gdscript
# file: scenes/enemy.gd
class_name Enemy
extends Node2D

signal died(enemy: Enemy)

@export var max_hp: int = 30
@export var speed: float = 40.0
var hp: int


func _ready() -> void:
	hp = max_hp


func take_damage(amount: int) -> void:
	hp -= amount
	if hp <= 0:
		died.emit(self)
		queue_free()


func _on_cooldown_timeout() -> void:
	pass  # attack again
```

```ini
; file: scenes/enemy.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://enemy.gd" id="1_enemy"]

[sub_resource type="CircleShape2D" id="CircleShape2D_hit"]
radius = 12.0

[node name="Enemy" type="Node2D" groups=["enemies"]]
script = ExtResource("1_enemy")
speed = 55.0

[node name="Sprite" type="Sprite2D" parent="."]
unique_name_in_owner = true
modulate = Color(1, 0.3, 0.3, 1)

[node name="Hitbox" type="Area2D" parent="."]

[node name="Shape" type="CollisionShape2D" parent="Hitbox"]
shape = SubResource("CircleShape2D_hit")

[node name="Cooldown" type="Timer" parent="."]
wait_time = 1.5
autostart = true

[connection signal="timeout" from="Cooldown" to="." method="_on_cooldown_timeout"]
```

```gdscript
# file: scenes/instancing.gd
extends SceneTree

const ENEMY_SCENE: PackedScene = preload("res://enemy.tscn")


func _initialize() -> void:
	var a := ENEMY_SCENE.instantiate() as Enemy
	var b := ENEMY_SCENE.instantiate() as Enemy
	a.name = "EnemyA"
	b.name = "EnemyB"
	a.max_hp = 100  # instance-specific values: set before add_child
	root.add_child(a)
	root.add_child(b)
	await process_frame

	print("a.hp=", a.hp, "  b.hp=", b.hp, "  speed from the scene file: ", b.speed)
	print("a.scene_file_path = ", a.scene_file_path)
	var shape_a: Shape2D = a.get_node("Hitbox/Shape").shape
	var shape_b: Shape2D = b.get_node("Hitbox/Shape").shape
	print("same shape resource in both instances: ", shape_a == shape_b)
	var timer: Timer = a.get_node("Cooldown")
	print("Cooldown.owner = ", timer.owner.name, ", scene_file_path = '", timer.scene_file_path, "'")
	print("connected from the file: ", timer.timeout.is_connected(a._on_cooldown_timeout))
	print("in group 'enemies': ", get_nodes_in_group(&"enemies").size(), " nodes")
	print("unique name %Sprite: ", a.get_node("%Sprite").get_path())

	# What is inside the recipe?
	var state := ENEMY_SCENE.get_state()
	for i in state.get_node_count():
		print("  node %d: %-8s type=%-16s parent=%s props=%d" % [i, state.get_node_name(i),
				state.get_node_type(i), state.get_node_path(i, true), state.get_node_property_count(i)])
	print("  connections: ", state.get_connection_count())
	quit()
```

```console
$ cd scenes
$ (godot --headless --no-header --quiet --import; true) >/dev/null 2>&1
$ godot --headless --no-header --script instancing.gd
a.hp=100  b.hp=30  speed from the scene file: 55.0
a.scene_file_path = res://enemy.tscn
same shape resource in both instances: true
Cooldown.owner = EnemyA, scene_file_path = ''
connected from the file: true
in group 'enemies': 2 nodes
unique name %Sprite: /root/EnemyA/Sprite
  node 0: Enemy    type=Node2D           parent= props=2
  node 1: Sprite   type=Sprite2D         parent=. props=2
  node 2: Hitbox   type=Area2D           parent=. props=0
  node 3: Shape    type=CollisionShape2D parent=./Hitbox props=1
  node 4: Cooldown type=Timer            parent=. props=2
  connections: 1
```

Notice:

- `a.hp` is 100 because `max_hp` was set before `add_child`, so `_ready` saw it. `speed` is 55, the value stored in the scene file, not the script default 40.
- Both instances use **the same** `CircleShape2D` object.
- The connection, the group and the unique name were all restored from the file.
- `get_state()` returns the **`SceneState`**, the recipe itself: for each node its name, type, parent path and the properties that differ from the defaults (only 2 for the root: the script and `speed`). Only non-default values are stored; that keeps scene files small and lets scenes pick up new defaults when you change a script.

`PackedScene.instantiate(edit_state)` takes an optional `GenEditState`. Games always use the default `GEN_EDIT_STATE_DISABLED`; the other values (`GEN_EDIT_STATE_INSTANCE`, `_MAIN`, `_MAIN_INHERITED`) keep extra information that the *editor* needs (for example to know which nodes belong to an inherited scene) and are for editor plugins.

---

## 13. The `.tscn` format, `owner` and saving scenes

### The format line by line

`.tscn` ("text scene") is an INI-like text format designed to be readable and to produce small diffs in version control. Comments start with `;`. Here is `enemy.tscn` from above, annotated:

| Line | Meaning |
|---|---|
| `[gd_scene format=3]` | Header. `format=3` is the Godot 4 format. The editor also writes `uid="uid://..."`, the scene's unique ID, so references survive renames and moves. Files written by older 4.x versions may also contain `load_steps=N` (a hint for progress bars); current versions no longer write it, and both forms load. |
| `[ext_resource type="Script" path="res://enemy.gd" id="1_enemy"]` | An **external resource**: a file this scene uses (scripts, textures, other scenes). `id` is a local identifier used below. The editor adds `uid="uid://..."` and looks the file up by UID first, then by `path`. |
| `[sub_resource type="CircleShape2D" id="CircleShape2D_hit"]` + properties | A **built-in resource**: a resource stored *inside* this file, with its non-default properties on the following lines. |
| `[node name="Enemy" type="Node2D" groups=["enemies"]]` | The **root node**: the first `[node]` has no `parent`. `groups` lists persistent groups. |
| `script = ExtResource("1_enemy")` | A property. Values use Godot's text syntax for `Variant`s: `Vector2(1, 2)`, `Color(1, 0.3, 0.3, 1)`, `"strings"`, `&"string_names"`, `NodePath("A/B")`, `[arrays]`, `{dictionaries}`, `ExtResource("id")`, `SubResource("id")`. |
| `[node name="Sprite" type="Sprite2D" parent="."]` | A child. `parent` is a path **relative to the root**: `"."` is the root, `"Hitbox"` a child of the root, `"Hitbox/Shape"` deeper. Nodes appear in tree order. |
| `unique_name_in_owner = true` | The node can be found with `%Sprite` (section [15](#15-node-paths-and-finding-nodes)). |
| `[connection signal="timeout" from="Cooldown" to="." method="_on_cooldown_timeout"]` | A signal connection made in the editor's *Node → Signals* dock. Optional keys: `flags=N` (connect flags), `binds=[...]`, `unbinds=N`. |

Other things you will see in real files:

| Syntax | Meaning |
|---|---|
| `[node name="Player" parent="." instance=ExtResource("2_xyz")]` | An **instance** of another scene; following lines override its properties. No `type`: the type comes from the instanced scene. |
| `[node name="Boss" instance=ExtResource("1_base")]` as the *first* node | **Scene inheritance**: this whole scene extends `base.tscn` (section [14](#14-scene-inheritance-editable-children-and-placeholders)). |
| `[node name="Sprite" parent="Player"]` with no `type` | Overrides properties of a node that belongs to an instanced or inherited scene. |
| `[editable path="Player"]` | *Editable Children* is enabled for that instance. |
| `instance_placeholder="res://room.tscn"` | An `InstancePlaceholder` (load later). |
| `index="0"` | The position among siblings, when it differs from file order (inherited scenes). |
| `unique_id=123456789` | A per-node ID that the editor uses to follow nodes across renames and moves in inherited and instanced scenes. You will see it in every file saved by recent versions; files without it load fine. |
| `metadata/value = 5` | Metadata (section [2](#2-object-the-root-of-everything)). |
| `[node ... node_paths=PackedStringArray("target")]` | Tells the loader that the exported property `target` holds a `Node` reference stored as a path. |

The resource format `.tres` uses the same syntax with `[gd_resource type="..." format=3]` and a final `[resource]` section; it is covered in [guide 04](04-resources-data-and-saving.md). For shipping, the editor can convert text scenes to binary `.scn` on export (*Project Settings → Editor → Export → Convert Text Resources to Binary*, on by default).

### `owner`: which nodes belong to the scene

When a scene is saved (by the editor or by `PackedScene.pack()`), Godot does **not** save every descendant of the root. It saves the root and every descendant whose **`owner`** is that root. Everything else is considered "not part of this scene" and silently skipped.

- Nodes created in the editor get the right owner automatically.
- Nodes loaded from a scene file get `owner` = the instance root (you saw `Cooldown.owner = EnemyA`).
- **Nodes you create in code have `owner = null`.** If you build a branch in code and want to save it (a level editor, a procedural generator that saves its result, an editor plugin), you must set `owner` on every node, to the root you will pack.
- The nodes *inside* an instanced sub-scene keep their own owner (the sub-scene's root). They are not saved individually; the sub-scene is saved as a reference (`instance=ExtResource(...)`) plus any overridden properties.

The owner also defines the scope of `%UniqueName` lookups and of `find_child(..., owned = true)`.

### Building a scene in code and saving it

```gdscript
# file: scenes/build_and_save.gd
extends SceneTree


func _initialize() -> void:
	var coin := Node2D.new()
	coin.name = "Coin"

	var sprite := Sprite2D.new()
	sprite.name = "Sprite"
	sprite.modulate = Color.GOLD
	coin.add_child(sprite)
	sprite.owner = coin  # part of the scene

	var area := Area2D.new()
	area.name = "Pickup"
	coin.add_child(area)
	area.owner = coin
	area.add_to_group(&"pickups", true)  # persistent = true: saved in the file
	area.set_meta(&"value", 5)

	var shape := CollisionShape2D.new()
	shape.name = "Shape"
	shape.shape = CircleShape2D.new()
	(shape.shape as CircleShape2D).radius = 8.0
	area.add_child(shape)
	shape.owner = coin

	var helper := Timer.new()
	helper.name = "DebugTimer"
	coin.add_child(helper)  # no owner: will NOT be saved

	# Persistent connections are saved too (CONNECT_PERSIST is what the editor uses).
	area.body_entered.connect(coin.queue_free.unbind(1), CONNECT_PERSIST)

	var packed := PackedScene.new()
	var err := packed.pack(coin)
	print("pack: ", error_string(err))
	err = ResourceSaver.save(packed, "res://coin.tscn")
	print("save: ", error_string(err))
	coin.free()  # the branch was never in the tree: free it ourselves

	var copy: Node = load("res://coin.tscn").instantiate()
	print("reloaded:")
	copy.print_tree_pretty()
	copy.free()
	quit()
```

```console
$ cd scenes
$ godot --headless --no-header --script build_and_save.gd
pack: OK
save: OK
reloaded:
 ┖╴Coin
    ┠╴Sprite
    ┖╴Pickup
       ┖╴Shape
$ cat coin.tscn
[gd_scene format=3]

[sub_resource type="CircleShape2D" id="CircleShape2D_<any>"]
radius = 8.0

[node name="Coin" type="Node2D" unique_id=<any>]

[node name="Sprite" type="Sprite2D" parent="." unique_id=<any>]
modulate = Color(1, 0.84313726, 0, 1)

[node name="Pickup" type="Area2D" parent="." unique_id=<any> groups=["pickups"]]
metadata/value = 5

[node name="Shape" type="CollisionShape2D" parent="Pickup" unique_id=<any>]
shape = SubResource("CircleShape2D_<any>")

[connection signal="body_entered" from="Pickup" to="." method="queue_free" unbinds=1]
```

The `DebugTimer` is missing from both the reloaded tree and the file, because it had no owner. No error, no warning: forgetting `owner` is the classic "my saved scene is empty" bug. The persistent connection was saved with `unbinds=1` (section [18](#18-signals-in-depth) explains `unbind`). The `unique_id` values are random and the `CircleShape2D_...` id is generated, which is why they are shown as `<any>`.

To save something that is *already* in the running tree (for example a level the player built), pack the level's root: all nodes that were loaded from the level file already have it as owner; set `owner` only on the nodes you added at run time.

**New in 4.8:** when a property holds a plain `Object` that is not a `Resource` (rare: for example an `Object` inside an array in metadata), text scene and resource files now write it with one property per line, `Object(Object,` / `"script": null` / `)`, instead of everything on one long line, so diffs stay readable.

---

## 14. Scene inheritance, editable children and placeholders

### Instancing with overrides

When a scene contains an instance of another scene, the file stores only a reference plus the properties you changed on the instance root. Change `enemy.tscn` later, and every level picks up the change, except for the overridden properties.

**Editable Children** (right-click an instance in the *Scene* dock → *Editable Children*) lets you also change properties of the nodes *inside* that one instance, for example the colour of one particular enemy's sprite. The file records `[editable path="..."]` and the overridden child properties. Use it sparingly: it couples the level to the internal structure of the enemy scene, and renaming a node inside `enemy.tscn` silently drops the override. Prefer exposing what levels may change as exported properties on the scene root.

### Scene inheritance

An **inherited scene** (*Scene → New Inherited Scene...*, or right-click a `.tscn` in the *FileSystem* dock → *New Inherited Scene*) starts as a copy of a base scene and records only differences: changed properties, extra nodes, extra connections. Nodes that come from the base cannot be deleted or renamed in the inherited scene (the *Scene* dock shows their names in a different colour). In the file, the first node has `instance=ExtResource(...)` instead of `type`.

Use inheritance for "the same thing with variations": `boss.tscn` inherits `enemy.tscn` and adds a crown and more hit points. Do not build deep inheritance chains (three levels is already hard to follow); for most variation, one scene plus exported properties, or composition with child scenes, is simpler (section [23](#23-composition-and-architecture)).

Note the difference from *script* inheritance: a scene inherits *nodes and values*; a script inherits *code*. They are independent: an inherited scene may keep the base script, extend it (`extends "res://enemy.gd"` or `extends Enemy`) or replace it.

### `InstancePlaceholder`: load a sub-scene later

A node can be an instance with **Load as Placeholder** enabled (right-click the instance → *Load as Placeholder*). At run time it is not loaded; an `InstancePlaceholder` node stands in its place, remembering the scene path and the overridden properties. Call `create_instance()` when you need the real thing, for example when the player approaches a room. Before that, the sub-scene costs almost nothing. (For big scenes, loading in a background thread with `ResourceLoader.load_threaded_request()` is the other half of the story, in [guide 04](04-resources-data-and-saving.md).)

```gdscript
# file: scenes/boss.gd
extends Enemy
## The boss reuses Enemy and adds a phase change.

var enraged: bool = false


func take_damage(amount: int) -> void:
	super(amount)
	if not enraged and hp < max_hp / 2:
		enraged = true
		speed *= 2.0
```

```ini
; file: scenes/boss.tscn
[gd_scene format=3]

[ext_resource type="PackedScene" path="res://enemy.tscn" id="1_base"]
[ext_resource type="Script" path="res://boss.gd" id="2_boss"]

[node name="Boss" instance=ExtResource("1_base")]
script = ExtResource("2_boss")
max_hp = 500
scale = Vector2(2, 2)

[node name="Sprite" parent="." index="0"]
modulate = Color(0.6, 0.2, 1, 1)

[node name="Crown" type="Sprite2D" parent="."]
position = Vector2(0, -20)
```

```ini
; file: scenes/room.tscn
[gd_scene format=3]

[node name="Room" type="Node2D"]

[node name="Chest" type="Node2D" parent="."]
```

The level instances the enemy twice (one with Editable Children), the boss once, and the room as a placeholder:

```ini
; file: scenes/level.tscn
[gd_scene format=3]

[ext_resource type="PackedScene" path="res://enemy.tscn" id="1_enemy"]
[ext_resource type="PackedScene" path="res://boss.tscn" id="2_boss"]

[node name="Level" type="Node2D"]

[node name="Grunt" parent="." instance=ExtResource("1_enemy")]
position = Vector2(100, 0)

[node name="Elite" parent="." instance=ExtResource("1_enemy")]
position = Vector2(200, 0)
max_hp = 80

[node name="Sprite" parent="Elite" index="0"]
modulate = Color(1, 0.8, 0, 1)

[node name="Boss" parent="." instance=ExtResource("2_boss")]
position = Vector2(400, 0)

[node name="SecretRoom" parent="." instance_placeholder="res://room.tscn"]
position = Vector2(0, 300)

[editable path="Elite"]
```

```gdscript
# file: scenes/level_demo.gd
extends SceneTree


func _initialize() -> void:
	var level: Node2D = load("res://level.tscn").instantiate()
	root.add_child(level)
	await process_frame
	level.print_tree_pretty()

	for name: String in ["Grunt", "Elite", "Boss"]:
		var e := level.get_node(name) as Enemy
		print("%-5s hp=%3d speed=%.0f sprite=%s script=%s" % [name, e.hp, e.speed,
				(e.get_node("Sprite") as Sprite2D).modulate.to_html(false),
				e.get_script().resource_path.get_file()])

	var boss := level.get_node("Boss") as Enemy
	boss.take_damage(300)
	print("boss after 300 damage: hp=", boss.hp, " speed=", boss.speed)

	# Inheritance is visible in the SceneState.
	var boss_state: SceneState = (load("res://boss.tscn") as PackedScene).get_state()
	print("boss.tscn base scene: ", boss_state.get_base_scene_state().get_path())

	# The placeholder.
	var ph := level.get_node("SecretRoom") as InstancePlaceholder
	print("placeholder: ", ph.get_class(), " -> ", ph.get_instance_path(),
			" stored values: ", ph.get_stored_values())
	var room: Node = ph.create_instance(true)  # true = replace the placeholder
	print("after create_instance: ", level.get_node("SecretRoom").get_class(),
			" at ", (room as Node2D).position, ", children: ", room.get_child_count())
	quit()
```

```console
$ cd scenes
$ godot --headless --no-header --script level_demo.gd
 ┖╴Level
    ┠╴Grunt
    ┃  ┠╴Sprite
    ┃  ┠╴Hitbox
    ┃  ┃  ┖╴Shape
    ┃  ┖╴Cooldown
    ┠╴Elite
    ┃  ┠╴Sprite
    ┃  ┠╴Hitbox
    ┃  ┃  ┖╴Shape
    ┃  ┖╴Cooldown
    ┠╴Boss
    ┃  ┠╴Sprite
    ┃  ┠╴Hitbox
    ┃  ┃  ┖╴Shape
    ┃  ┠╴Cooldown
    ┃  ┖╴Crown
    ┖╴SecretRoom

Grunt hp= 30 speed=55 sprite=ff4d4d script=enemy.gd
Elite hp= 80 speed=55 sprite=ffcc00 script=enemy.gd
Boss  hp=500 speed=55 sprite=9933ff script=boss.gd
boss after 300 damage: hp=200 speed=110.0
boss.tscn base scene: res://enemy.tscn
placeholder: InstancePlaceholder -> res://room.tscn stored values: { &"position": (0.0, 300.0) }
after create_instance: Node2D at (0.0, 300.0), children: 1
```

---

## 15. Node paths and finding nodes

### `NodePath` syntax

A **`NodePath`** is a path through the tree, like a file path, optionally followed by a property path:

| Path | Meaning |
|---|---|
| `"Weapon"` | the child named `Weapon` |
| `"Weapon/Muzzle"` | a grandchild |
| `".."` | the parent; `"../Enemies/Goblin"` a sibling's child |
| `"."` | the node itself |
| `"/root/Main/Player"` | absolute: from the tree root (fragile; avoid in game code) |
| `"%HealthBar"` | the node marked *Access as Unique Name* in the same scene (see below) |
| `"%Panel/Title"` | a path that starts from a unique node |
| `"Player:position:x"` | node `Player`, property `position`, sub-property `x` (used by animation tracks and `get_node_and_resource`; the property part alone, `"position:x"`, is what `get_indexed`/`set_indexed` and tweens take) |

In GDScript `^"Weapon/Muzzle"` is a `NodePath` literal; plain strings are converted automatically when a `NodePath` is expected.

### The lookup functions

| Call | Returns | When nothing is found |
|---|---|---|
| `get_node(path)` | the node | `null` **and an error** |
| `$Weapon/Muzzle`, `$"Path With Spaces"` | shorthand for `get_node(...)` | same |
| `%HealthBar` | shorthand for `get_node("%HealthBar")` | same |
| `get_node_or_null(path)` | the node | `null`, silently |
| `has_node(path)` | `bool` | `false` |
| `find_child(pattern, recursive = true, owned = true)` | the first descendant whose *name* matches (`*` and `?` wildcards) | `null` |
| `find_children(pattern, type = "", recursive = true, owned = true)` | all matches, optionally filtered by class (`"Area2D"`, or a script `class_name`) | empty array |
| `get_children(include_internal = false)`, `get_child(i)`, `get_child_count()` | direct children; negative `i` counts from the end | error if out of range |
| `get_parent()`, `find_parent(pattern)` | ancestors | `null` |
| `get_path()`, `get_path_to(node)` | absolute path, relative path | |
| `is_ancestor_of(node)` | `bool` | |

`get_node()` on a relative path is fast (a lookup per path element), but it still costs a hash lookup per element. Do not call it every frame in hot code; cache the result in an `@onready var`. `find_child`/`find_children` walk the whole branch: use them for tools and setup, not per frame. The `owned = true` default means "only nodes whose owner is the same as this node's", so by default `find_child` does **not** look inside instanced sub-scenes, nor at nodes created in code (which have no owner). Pass `owned = false` to search everything.

### `%UniqueName`

Mark a node with *Access as Unique Name* (right-click it in the *Scene* dock; a `%` icon appears; in the file: `unique_name_in_owner = true`) and any node *of the same scene* can find it with `%Name`, wherever it is in the scene's hierarchy. Moving the node to another container later does not break `%HealthBar`, while it would break `$UI/Panel/VBox/HealthBar`. That makes unique names the best choice for UI scenes, which get rearranged often.

Rules: a unique name is unique *per owner* (per scene), not globally. Two instances of the same scene each have their own `%HealthBar`. From outside the scene, you cannot use `%` directly on the inner nodes; go through the instance: `$Player.get_node("%Sprite")` or `get_node("Player/%Sprite")` (the `%` lookup then uses the owner of `Player`'s nodes).

```ini
; file: paths/project.godot
config_version=5

[application]
config/name="G02 Paths"
run/main_scene="res://main.tscn"
```

```ini
; file: paths/main.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://main.gd" id="1_main"]

[node name="Main" type="Node"]
script = ExtResource("1_main")

[node name="UI" type="CanvasLayer" parent="."]

[node name="Panel" type="PanelContainer" parent="UI"]

[node name="VBox" type="VBoxContainer" parent="UI/Panel"]

[node name="Score" type="Label" parent="UI/Panel/VBox"]
unique_name_in_owner = true
text = "0"

[node name="HealthBar" type="ProgressBar" parent="UI/Panel/VBox"]
unique_name_in_owner = true
value = 100.0

[node name="Player" type="Node2D" parent="."]
position = Vector2(50, 60)

[node name="Weapon" type="Node2D" parent="Player"]

[node name="Muzzle" type="Marker2D" parent="Player/Weapon"]
position = Vector2(16, 0)

[node name="Enemies" type="Node2D" parent="."]

[node name="Goblin1" type="Area2D" parent="Enemies"]

[node name="Goblin2" type="Area2D" parent="Enemies"]

[node name="Orc" type="CharacterBody2D" parent="Enemies"]
```

```gdscript
# file: paths/main.gd
extends Node

# Cached lookups: evaluated once, just before _ready().
@onready var muzzle: Marker2D = $Player/Weapon/Muzzle
@onready var health_bar: ProgressBar = %HealthBar
@onready var score: Label = %Score


func _ready() -> void:
	print("muzzle path:          ", muzzle.get_path())
	print("muzzle relative path: ", get_path_to(muzzle))
	print("health bar via %:     ", get_path_to(health_bar))
	var parts: Array = get_node_and_resource(^"Player/Weapon/Muzzle:position:x")
	print("node + property path: ", parts[0].name, " ", parts[2])
	print("get_indexed:          ", $Player.get_indexed(^"position:x"))
	print("from Muzzle, ../..:   ", muzzle.get_node(^"../..").name)
	print("negative index:       ", $Enemies.get_child(-1).name)
	print("find_child('Gob*'):   ", find_child("Gob*").name)
	print("find_children Area2D: ", find_children("*", "Area2D").map(func(n: Node) -> StringName: return n.name))
	print("find_parent('Ma*'):   ", muzzle.find_parent("Ma*").name)
	print("Player ancestor of muzzle: ", $Player.is_ancestor_of(muzzle))

	# A node created in code has no owner, so find_child skips it by default:
	var spawned := Node2D.new()
	spawned.name = "Goblin3"
	$Enemies.add_child(spawned)
	print("owned only: ", find_children("Goblin*").size(), ", all: ", find_children("Goblin*", "", true, false).size())

	print("get_node_or_null: ", get_node_or_null("Nope"))
	print("get_node on a missing path:")
	var missing: Node = get_node("Player/Shield")
	print("-> ", missing)
	get_tree().quit()
```

```console
$ cd paths
$ godot --headless --no-header
muzzle path:          /root/Main/Player/Weapon/Muzzle
muzzle relative path: Player/Weapon/Muzzle
health bar via %:     UI/Panel/VBox/HealthBar
node + property path: Muzzle :position:x
get_indexed:          50.0
from Muzzle, ../..:   Player
negative index:       Orc
find_child('Gob*'):   Goblin1
find_children Area2D: [&"Goblin1", &"Goblin2"]
find_parent('Ma*'):   Main
Player ancestor of muzzle: true
owned only: 2, all: 3
get_node_or_null: <Object#null>
get_node on a missing path:
ERROR: Node not found: "Player/Shield" (relative to "/root/Main").
   at: get_node (scene/main/node.cpp:1993)
   GDScript backtrace (most recent call first):
       [0] _ready (res://main.gd:32)
-> <Object#null>
```

Notes on the output:

- `%HealthBar` found the bar three containers deep without spelling out the path.
- `get_node_and_resource()` splits a path into the node, a resource on the path (none here) and the remaining property path.
- `Goblin3` was added in code and has no owner, so the default `find_children` (owned only) missed it.
- A missing path with `get_node()` (and therefore `$` and `%`) prints `Node not found` with both paths, then returns `null`; the next access to it then fails. Use `get_node_or_null()` when absence is normal.

### Choosing how a node gets a reference to another

| Technique | Good for | Breaks when |
|---|---|---|
| `$Child/Path` in `@onready` | children of your own scene | someone renames or moves the child |
| `%UniqueName` | nodes deep inside your own scene, especially UI | the unique flag is removed or another node takes the name |
| `@export var target: Node2D` (assigned in the inspector) | references across the scene, set by the level designer; checked by type | the target is deleted (the inspector field becomes empty) |
| Signals (section [18](#18-signals-in-depth)) | telling *unknown* listeners that something happened | never: the emitter does not know the listeners |
| Groups (section [17](#17-groups)) | finding "all enemies", "the player" without a path | a node forgets to join the group |
| Autoload (section [20](#20-autoloads-singletons)) | global services | overused, it becomes a global-variable dump |
| `get_node("/root/...")`, `get_parent().get_parent()` | almost never | the tree changes at all |

An exported node reference is stored in the scene file as a path (with `node_paths=PackedStringArray("target")` in the `[node]` header) and resolved when the scene loads, so it survives as long as the target stays in the same scene. The editor updates the path when you rename or move the target in the editor.

---

## 16. Changing the tree: adding, removing, moving

| Method | What it does |
|---|---|
| `add_child(node, force_readable_name = false, internal = INTERNAL_MODE_DISABLED)` | append a child; it enters the tree if the parent is in it |
| `add_sibling(node)` | insert right after this node in the parent |
| `remove_child(node)` | detach (the node becomes an orphan: free it or add it somewhere else) |
| `reparent(new_parent, keep_global_transform = true)` | remove and add in one step; by default keeps the on-screen position |
| `move_child(node, to_index)` | reorder siblings; for `CanvasItem`s the order is also the drawing order (later siblings draw on top) |
| `get_index()` | position among siblings |
| `replace_by(node, keep_groups = false)` | put `node` where this node is and move this node's children to it |
| `duplicate(flags = DUPLICATE_DEFAULT)` | copy a node and its children (`DUPLICATE_SIGNALS`, `_GROUPS`, `_SCRIPTS`, `_USE_INSTANTIATION`); the copy is not in the tree |
| `queue_free()` / `free()` | delete (section [21](#21-freeing-nodes-queue_free-free-and-orphans)) |

Signals that report structural changes: `child_entered_tree(node)`, `child_exiting_tree(node)`, `child_order_changed` on the parent, `tree_entered`/`tree_exiting`/`tree_exited`/`renamed` on the node, and `SceneTree.node_added`/`node_removed`/`tree_changed` for the whole tree.

**Internal children** (`add_child(node, false, Node.INTERNAL_MODE_FRONT or INTERNAL_MODE_BACK)`) are hidden from `get_children()`, `get_child_count()` and `get_child()` unless you pass `include_internal = true`, and they stay before (front) or after (back) the normal children whatever you `move_child`. Engine nodes use them for their private parts (the scroll bars of a `ScrollContainer`, the popup of an `OptionButton`). Use them for helper nodes your script creates that users of the node should not see.

```gdscript
# file: tree/tree_ops.gd
extends SceneTree


func names(n: Node, internal: bool = false) -> String:
	return str(n.get_children(internal).map(func(c: Node) -> String: return c.name))


func _initialize() -> void:
	var world := Node2D.new()
	world.name = "World"
	root.add_child(world)
	var room_a := Node2D.new()
	room_a.name = "RoomA"
	room_a.position = Vector2(100, 0)
	var room_b := Node2D.new()
	room_b.name = "RoomB"
	room_b.position = Vector2(500, 0)
	world.add_child(room_a)
	world.add_child(room_b)
	var key := Node2D.new()
	key.name = "Key"
	key.position = Vector2(10, 10)
	room_a.add_child(key)
	var on_order := func() -> void: print("  (World.child_order_changed)")
	world.child_order_changed.connect(on_order)
	await process_frame

	print("key global before reparent: ", key.global_position)
	key.reparent(room_b)  # keep_global_transform = true
	print("after reparent: parent=", key.get_parent().name, " local=", key.position,
			" global=", key.global_position)

	var lamp := Node2D.new()
	lamp.name = "Lamp"
	room_a.add_sibling(lamp)  # right after RoomA
	print("children: ", names(world))
	world.move_child(room_b, 0)
	print("after move_child(RoomB, 0): ", names(world), "  RoomB index=", room_b.get_index())

	var helper := Node.new()
	helper.name = "Helper"
	world.add_child(helper, false, Node.INTERNAL_MODE_BACK)
	print("public: ", names(world), "  with internal: ", names(world, true))

	var copy := room_b.duplicate() as Node2D
	copy.name = "RoomC"
	world.add_child(copy)
	print("duplicate has its own children: ", names(copy), ", same Key object: ",
			copy.get_node("Key") == key)

	var hall := Node2D.new()
	hall.name = "Hall"
	room_a.replace_by(hall)
	print("after replace_by: ", names(world), "  RoomA in tree: ", room_a.is_inside_tree())
	room_a.free()  # replace_by does not free the old node
	world.child_order_changed.disconnect(on_order)  # quiet shutdown
	quit()
```

```console
$ cd tree
$ godot --headless --no-header --script tree_ops.gd
key global before reparent: (110.0, 10.0)
after reparent: parent=RoomB local=(-390.0, 10.0) global=(110.0, 10.0)
  (World.child_order_changed)
  (World.child_order_changed)
children: ["RoomA", "Lamp", "RoomB"]
  (World.child_order_changed)
after move_child(RoomB, 0): ["RoomB", "RoomA", "Lamp"]  RoomB index=0
  (World.child_order_changed)
public: ["RoomB", "RoomA", "Lamp"]  with internal: ["RoomB", "RoomA", "Lamp", "Helper"]
  (World.child_order_changed)
duplicate has its own children: ["Key"], same Key object: false
  (World.child_order_changed)
  (World.child_order_changed)
  (World.child_order_changed)
after replace_by: ["RoomB", "Hall", "Lamp", "RoomC"]  RoomA in tree: false
```

Things to notice:

- `reparent()` kept the key's **global** position (110, 10) by recalculating its local position relative to the new parent. With `reparent(room_b, false)` the key would keep its local `(10, 10)` and jump to (510, 10).
- `add_sibling` emits `child_order_changed` twice (the node is added at the end and then moved). Every structural change emits it, so do not do heavy work in that handler.
- The internal `Helper` is invisible to `get_children()`.
- `duplicate()` makes new nodes (the copy has its own `Key`); resources are still shared unless you add flags or mark them *Local to Scene*. Duplicating a node that came from a scene re-instantiates it from the scene when `DUPLICATE_USE_INSTANTIATION` is set (part of the default flags).
- `replace_by()` moved RoomA's children to `Hall` and left RoomA out of the tree, but alive: we free it.

### "Parent node is busy setting up children"

While a parent is adding a branch to the tree (during the `_enter_tree`/`_ready` cascade), it cannot accept new children. Adding one from a child's `_ready` fails:

```gdscript
# file: tree/busy.gd
extends SceneTree


class Spawner extends Node:
	func _ready() -> void:
		var extra := Node.new()
		extra.name = "Extra"
		get_parent().add_child(extra)  # fails: the parent is busy
		var extra2 := Node.new()
		extra2.name = "Extra2"
		get_parent().add_child.call_deferred(extra2)  # works: runs at the end of the frame
		extra.free()  # the failed one would otherwise leak


func _initialize() -> void:
	var parent := Node.new()
	parent.name = "Parent"
	var spawner := Spawner.new()
	spawner.name = "Spawner"
	parent.add_child(spawner)
	root.add_child(parent)
	await process_frame
	print("children: ", parent.get_children().map(func(n: Node) -> StringName: return n.name))
	quit()
```

```console
$ cd tree
$ godot --headless --no-header --script busy.gd
ERROR: Parent node is busy setting up children, `add_child()` failed. Consider using `add_child.call_deferred(child)` instead.
   at: add_child (scene/main/node.cpp:1721)
   GDScript backtrace (most recent call first):
       [0] _ready (res://busy.gd:9)
children: [&"Spawner", &"Extra2"]
```

The same applies to removing nodes from inside some engine callbacks (physics callbacks such as `body_entered` refuse changes to the physics state: "Can't change this state while flushing queries"). The fix is always the same: defer the change with `call_deferred` (section [19](#19-the-scenetree-api)).

### New in 4.8: removing many children is faster

Godot keeps a node's children in a hash map plus a cached array for index access. Before 4.8, *every* `remove_child()` invalidated the cached array, and the next `get_child()` or `get_child_count()` rebuilt it. A loop that removes a child and then reads the children again therefore cost O(n²). **In 4.8**, removing the **last** child keeps the cache valid (it just pops the last element), so the common "clear from the back" loop is linear. The release notes measured 16 000 removals at 3134 ms before and 14 ms after. Removing from the *front* in the same interleaved way is still quadratic.

```gdscript
# file: tree/remove_many.gd
extends SceneTree

const COUNT := 5000


func make_parent() -> Node:
	var parent := Node.new()
	root.add_child(parent)
	for i in COUNT:
		parent.add_child(Node.new())
	return parent


func time_ms(clear: Callable) -> float:
	var parent := make_parent()
	var start := Time.get_ticks_usec()
	clear.call(parent)
	var ms := (Time.get_ticks_usec() - start) / 1000.0
	parent.free()
	return ms


func _initialize() -> void:
	await process_frame
	var from_back := time_ms(func(p: Node) -> void:
		while p.get_child_count() > 0:  # reads the children after every removal
			var c := p.get_child(-1)
			p.remove_child(c)
			c.free())
	var from_front := time_ms(func(p: Node) -> void:
		while p.get_child_count() > 0:
			var c := p.get_child(0)
			p.remove_child(c)
			c.free())
	var snapshot := time_ms(func(p: Node) -> void:
		for c in p.get_children():  # one read, then only removals
			p.remove_child(c)
			c.free())
	print("interleaved, from the back:  %.1f ms" % from_back)
	print("interleaved, from the front: %.1f ms" % from_front)
	print("snapshot with get_children(): %.1f ms" % snapshot)
	print("front is more than 10x slower than back: ", from_front > 10.0 * from_back)
	print("snapshot is more than 10x faster than front: ", snapshot * 10.0 < from_front)
	quit()
```

The absolute times depend on the machine (`<any>` below); the comparisons do not:

For comparison, the same script under Godot 4.7.2 printed about 640 ms for *both* interleaved loops (and 3.5 ms for the snapshot) on the machine used for this guide. The lesson works for every version: **take a snapshot with `get_children()` and then remove**, or free the parent, instead of re-reading the children after each removal. And if you just want to delete them all, `queue_free()` each child from a snapshot.

```console
$ cd tree
$ godot --headless --no-header --script remove_many.gd
interleaved, from the back:  <any> ms
interleaved, from the front: <any> ms
snapshot with get_children(): <any> ms
front is more than 10x slower than back: true
snapshot is more than 10x faster than front: true
```

---

## 17. Groups

A **group** is a named tag on a node. A node can be in any number of groups, and the `SceneTree` keeps an index of every group, so finding all members is cheap. Groups answer questions like "all enemies", "everything that must be saved", "everything that reacts to the alarm" without knowing paths.

Adding a node to a group:

- In the editor: select the node, *Node* dock → *Groups* tab → type a name → *Add*. Groups added in the editor are **persistent** (saved in the scene: `groups=["enemies"]` in the `[node]` header).
- In code: `add_to_group(&"enemies")`. Pass `persistent = true` if it must be saved when the scene is packed.
- **Global groups** (since 4.3): *Project Settings → Global Groups* lists project-wide group names with a description. They show up in every scene's group list so names stay consistent. They are stored in `project.godot` as `[global_group]` entries; at run time they behave exactly like any other group (a group exists only while it has members).

| Call | Purpose |
|---|---|
| `node.add_to_group(g, persistent = false)`, `remove_from_group(g)`, `is_in_group(g)`, `get_groups()` | membership |
| `get_tree().get_nodes_in_group(g)` | all members, in **tree order** (an array copy) |
| `get_tree().get_first_node_in_group(g)` | the first one, e.g. the single `"player"` |
| `get_tree().get_node_count_in_group(g)`, `has_group(g)` | counting |
| `get_tree().call_group(g, method, args...)` | call a method on every member that has it (members without it are skipped silently) |
| `get_tree().set_group(g, property, value)` | set a property on every member |
| `get_tree().notify_group(g, notification)` | send a notification |
| `call_group_flags(flags, ...)`, `set_group_flags`, `notify_group_flags` | with `GROUP_CALL_REVERSE` (reverse tree order), `GROUP_CALL_DEFERRED` (at the end of the frame), `GROUP_CALL_UNIQUE` (merge identical deferred calls) |

```ini
; file: groups/project.godot
config_version=5

[application]
config/name="G02 Groups"
run/main_scene="res://level.tscn"

[global_group]

enemies="Everything that can hurt the player"
saveable="Nodes whose state goes into the save file"
```

```gdscript
# file: groups/guard.gd
extends Node2D

var alert: bool = false


func on_alarm(source: String) -> void:
	alert = true
	print("  ", name, " heard the alarm from ", source)


func save_state() -> Dictionary:
	return {"name": name, "alert": alert}
```

```ini
; file: groups/level.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://level.gd" id="1_level"]
[ext_resource type="Script" path="res://guard.gd" id="2_guard"]

[node name="Level" type="Node2D"]
script = ExtResource("1_level")

[node name="Player" type="Node2D" parent="." groups=["player", "saveable"]]

[node name="GuardA" type="Node2D" parent="." groups=["enemies", "saveable"]]
script = ExtResource("2_guard")

[node name="Turret" type="Node2D" parent="." groups=["enemies"]]

[node name="Room" type="Node2D" parent="."]

[node name="GuardB" type="Node2D" parent="Room" groups=["enemies", "saveable"]]
script = ExtResource("2_guard")
```

```gdscript
# file: groups/level.gd
extends Node2D


func _ready() -> void:
	var tree := get_tree()
	var names := func(nodes: Array[Node]) -> Array: return nodes.map(func(n: Node) -> StringName: return n.name)
	print("enemies: ", names.call(tree.get_nodes_in_group(&"enemies")))
	print("the player: ", tree.get_first_node_in_group(&"player").name)
	print("GuardB groups: ", $Room/GuardB.get_groups())

	print("call_group (Turret has no on_alarm: skipped silently):")
	tree.call_group(&"enemies", &"on_alarm", "Level")

	print("deferred + reverse:")
	tree.call_group_flags(SceneTree.GROUP_CALL_DEFERRED | SceneTree.GROUP_CALL_REVERSE,
			&"enemies", &"on_alarm", "a deferred call")
	print("  (call_group_flags returned; the deferred calls run at the end of the frame)")

	tree.set_group(&"enemies", &"modulate", Color.RED)
	print("Turret modulate: ", $Turret.modulate)

	# A runtime-only member: joins the group but would not be saved with the scene.
	var drone := Node2D.new()
	drone.name = "Drone"
	drone.add_to_group(&"enemies")
	add_child(drone)
	print("enemies now: ", tree.get_node_count_in_group(&"enemies"))
	drone.queue_free()

	await tree.process_frame
	var save: Array = []
	for n in tree.get_nodes_in_group(&"saveable"):
		if n.has_method(&"save_state"):
			save.append(n.save_state())
	print("save data: ", save)
	print("global group description: ", ProjectSettings.get_setting("global_group/enemies"))
	tree.quit()
```

```console
$ cd groups
$ godot --headless --no-header
enemies: [&"GuardA", &"Turret", &"GuardB"]
the player: Player
GuardB groups: [&"enemies", &"saveable"]
call_group (Turret has no on_alarm: skipped silently):
  GuardA heard the alarm from Level
  GuardB heard the alarm from Level
deferred + reverse:
  (call_group_flags returned; the deferred calls run at the end of the frame)
Turret modulate: (1.0, 0.0, 0.0, 1.0)
enemies now: 4
  GuardB heard the alarm from a deferred call
  GuardA heard the alarm from a deferred call
save data: [{ "name": &"GuardA", "alert": true }, { "name": &"GuardB", "alert": true }]
global group description: Everything that can hurt the player
```

What to take from it:

- `get_nodes_in_group` returns members in tree order (`GuardB` is deeper, so last); `GROUP_CALL_REVERSE` flips it.
- `call_group` skips members that do not have the method, without any message. Handy (a mixed group of guards and turrets) and dangerous (a typo in the method name does nothing). The `StringName` literal `&"on_alarm"` avoids a conversion but does not check the name.
- `GROUP_CALL_DEFERRED` queues the calls; they ran after `_ready` finished. Deferred group calls are the safe way to broadcast from inside physics callbacks or during tree changes.
- `set_group` set `modulate` on every enemy, including the script-less `Turret`.
- The group index is maintained by the tree: a node joins its groups when it enters the tree and leaves them when it exits. A node *outside* the tree is not returned by `get_nodes_in_group`, even if `is_in_group()` is true.

Groups versus the alternatives: use a group when you need "all X" or "the X" and do not want to care where they are. When one object needs to react to an *event* of another, a signal is clearer. When the set of objects is fixed and local (the three wheels of a car), direct references (`@export` or `$`) are simplest.

---

## 18. Signals in depth

A **signal** is a named event that an object can **emit**. Other code **connects** a `Callable` (a method of an object, or a lambda) to the signal; on emission, every connected callable is called, in connection order, **synchronously**: `emit()` returns after all of them have run. Signals are Godot's implementation of the observer pattern and are built into `Object`, so every object (nodes, resources, plain objects) can have them.

The point of signals is **decoupling**: the emitter does not know who listens. A `Button` emits `pressed` without knowing about your menu; your `Player` emits `health_changed` without knowing about the HUD, the sound system or the achievement tracker.

### Declaring, connecting, emitting

```gdscript
signal health_changed(new_value: int, max_value: int)  # typed parameters (documentation + editor)
signal died                                             # no parameters

health_changed.emit(hp, max_hp)              # emit: the Signal is a property of the object
player.health_changed.connect(_on_health_changed)
player.died.connect(func() -> void: print("game over"))
await player.died                            # suspend the current function until the next emission
```

- Signal parameter types are **not enforced** at emission: `emit("oops")` still calls the listeners. A wrong **number** of arguments is caught at call time, per listener, with an error.
- Connecting the same callable twice is an error (`already connected`), unless you use `CONNECT_REFERENCE_COUNTED`.
- `emit_signal(&"died")` and `connect(&"died", callable)` are the older, name-based forms. They still work and are what you use when the signal name is data.
- `add_user_signal(name, arguments)` adds a signal to a single object at run time (no `signal` declaration).
- Built-in signals are everywhere: `Button.pressed`, `Timer.timeout`, `Area2D.body_entered(body)`, `AnimationPlayer.animation_finished(name)`, `Node.ready`, `Node.tree_exited`, `Resource.changed`, `SceneTree.process_frame`...

### Connecting in the editor

Select the emitting node, open the *Node* dock → *Signals* tab, double-click a signal (or select it and press *Connect...*), pick the receiving node and a method name (the default is `_on_<emitter>_<signal>`, e.g. `_on_cooldown_timeout`). The editor adds the method to the receiver's script if it does not exist. The connection is stored in the **scene file** as a `[connection ...]` line (you saw one in `enemy.tscn`), so it exists only for nodes of that scene, and it is made when the scene is instantiated (before `_ready`). The *Advanced* toggle of the dialog exposes the flags and extra bound arguments. A green "connection" icon appears next to methods connected in the editor in the script editor's gutter.

Editor connections are easy to see in the *Node* dock; code connections are easy to see in the code. Teams usually pick one style per kind of connection: editor connections inside a scene (a button to its own menu script), code connections across scenes (the HUD listening to the player).

### A complete first example

```ini
; file: signals/project.godot
config_version=5

[application]
config/name="G02 Signals"
```

```gdscript
# file: signals/basics.gd
extends SceneTree


class Player extends Node:
	signal health_changed(new_value: int, max_value: int)
	signal died

	var max_hp: int = 10
	var hp: int = 10

	func take_damage(amount: int) -> void:
		hp = maxi(hp - amount, 0)
		print("  emitting health_changed")
		health_changed.emit(hp, max_hp)
		print("  emit returned")
		if hp == 0:
			died.emit()


class Hud extends Node:
	func _on_health_changed(value: int, max_value: int) -> void:
		print("    HUD: ", value, "/", max_value)


func _initialize() -> void:
	var player := Player.new()
	var hud := Hud.new()
	root.add_child(player)
	root.add_child(hud)

	player.health_changed.connect(hud._on_health_changed)
	player.health_changed.connect(func(v: int, _m: int) -> void: print("    sound: ouch (", v, ")"))
	player.died.connect(func() -> void: print("    died -> game over screen"))

	print("take_damage(3):")
	player.take_damage(3)

	# await: this function pauses here until 'died' is emitted.
	_kill_later.call_deferred(player)
	print("waiting for 'died'...")
	await player.died
	print("resumed after died")

	print("the same signal, by name: ", player.has_signal(&"died"))
	player.emit_signal(&"health_changed", 99, 100)
	print("a Signal is a value: ", player.died, ", connections: ", player.died.get_connections().size())
	quit()


func _kill_later(p: Player) -> void:
	p.take_damage(100)
```

```console
$ cd signals
$ godot --headless --no-header --script basics.gd
take_damage(3):
  emitting health_changed
    HUD: 7/10
    sound: ouch (7)
  emit returned
waiting for 'died'...
  emitting health_changed
    HUD: 0/10
    sound: ouch (0)
  emit returned
    died -> game over screen
resumed after died
the same signal, by name: true
    HUD: 99/100
    sound: ouch (99)
a Signal is a value: Node::[signal]died, connections: 1
```

The listeners ran *inside* `emit()`, in the order they were connected, before `emit returned` was printed. `await player.died` turned `_initialize` into a coroutine: it returned to the engine at that line and resumed when the signal fired. While the listeners run, the emitter is in the middle of `take_damage`; if a listener frees the emitter or changes its state, the rest of `take_damage` runs on a changed object. That is the main reason for `CONNECT_DEFERRED`.

### Connection flags

`connect(callable, flags)` takes a bit mask of `Object.ConnectFlags`:

| Flag | Effect | Use it for |
|---|---|---|
| `CONNECT_DEFERRED` | the call is queued and runs at the end of the frame (idle time), not inside `emit()` | listeners that change the tree, free nodes or touch physics state; avoiding re-entrancy |
| `CONNECT_ONE_SHOT` | disconnected automatically after the first call | "do this once when X happens" |
| `CONNECT_REFERENCE_COUNTED` | connecting the same callable again increments a counter instead of failing; it stays connected until disconnected as many times | several independent parts of code that each need the same connection |
| `CONNECT_PERSIST` | saved when the scene is packed (the editor sets it); no effect at run time | tools that build scenes in code (section [13](#13-the-tscn-format-owner-and-saving-scenes)) |
| `CONNECT_APPEND_SOURCE_OBJECT` | the emitting object is passed as an extra argument, after the emitted arguments and before bound ones | one handler for many emitters (e.g. 20 buttons) |

```gdscript
# file: signals/flags.gd
extends SceneTree

signal ping(n: int)


func _initialize() -> void:
	print("1. CONNECT_DEFERRED:")
	ping.connect(func(n: int) -> void: print("   deferred listener got ", n), CONNECT_DEFERRED)
	ping.emit(1)
	print("   emit() returned (the deferred listener has not run yet)")
	await process_frame
	_clear()

	print("2. CONNECT_ONE_SHOT:")
	ping.connect(func(n: int) -> void: print("   one-shot listener got ", n), CONNECT_ONE_SHOT)
	ping.emit(1)
	ping.emit(2)
	print("   connections left: ", ping.get_connections().size())

	print("3. connecting twice without and with CONNECT_REFERENCE_COUNTED:")
	ping.connect(_listener)
	ping.connect(_listener)  # error
	_clear()
	ping.connect(_listener, CONNECT_REFERENCE_COUNTED)
	ping.connect(_listener, CONNECT_REFERENCE_COUNTED)  # count = 2, still one call per emit
	ping.emit(3)
	ping.disconnect(_listener)
	print("   after one disconnect, still connected: ", ping.is_connected(_listener))
	ping.disconnect(_listener)
	print("   after two disconnects, still connected: ", ping.is_connected(_listener))

	print("4. CONNECT_APPEND_SOURCE_OBJECT:")
	for button_name: String in ["Play", "Quit"]:
		var b := Button.new()
		b.name = button_name
		b.pressed.connect(_on_any_button.bind("menu"), CONNECT_APPEND_SOURCE_OBJECT)
		root.add_child(b)
		b.pressed.emit()  # simulate a click
	quit()


func _listener(n: int) -> void:
	print("   _listener got ", n)


func _on_any_button(source: Object, tag: String) -> void:
	print("   pressed: ", (source as Node).name, " (", tag, ")")


func _clear() -> void:
	for c: Dictionary in ping.get_connections():
		ping.disconnect(c.callable)
```

```console
$ cd signals
$ godot --headless --no-header --script flags.gd
1. CONNECT_DEFERRED:
   emit() returned (the deferred listener has not run yet)
   deferred listener got 1
2. CONNECT_ONE_SHOT:
   one-shot listener got 1
   connections left: 0
3. connecting twice without and with CONNECT_REFERENCE_COUNTED:
ERROR: Signal 'ping' is already connected to given callable 'SceneTree(flags.gd)::_listener' in that object.
   at: connect (core/object/object.cpp:1630)
   GDScript backtrace (most recent call first):
       [0] _initialize (res://flags.gd:23)
   _listener got 3
   after one disconnect, still connected: true
   after two disconnects, still connected: false
4. CONNECT_APPEND_SOURCE_OBJECT:
   pressed: Play (menu)
   pressed: Quit (menu)
```

### `Callable`, `bind` and `unbind`

A **`Callable`** is a value that represents "call this method on this object" (`player.take_damage`) or "call this lambda" (`func(x): ...`). Signals connect to callables, and callables can be adapted to fit a signal:

- **`bind(args...)`** appends fixed arguments **after** the emitted ones. `button.pressed.connect(_on_level_chosen.bind(3))` calls `_on_level_chosen(3)`; `area.body_entered.connect(_on_enter.bind("lava"))` calls `_on_enter(body, "lava")`.
- **`unbind(n)`** drops the **last `n`** emitted arguments. `area.body_entered.connect(queue_free.unbind(1))` lets a no-argument method receive a one-argument signal.
- `bindv(array)`, `get_bound_arguments()`, `get_argument_count()`, `get_object()`, `get_method()`, `is_valid()` (false once the object is freed), `call()`, `callv()`, `call_deferred()`.

The argument order is: emitted arguments (minus the unbound ones), then `CONNECT_APPEND_SOURCE_OBJECT`'s source, then bound arguments.

**Disconnecting a lambda** requires the *same* callable: two lambdas with identical code are different callables, and so is the result of every `bind()` call. Keep the callable in a variable if you need to disconnect it later. A bound method callable is compared by object, method and bound arguments, so `sig.disconnect(_on_x.bind(1))` works when you connected `_on_x.bind(1)`.

**Freed listeners**: when the object of a *method* callable is freed, its connections are removed automatically. The same happens for a **lambda that uses `self`** (any member variable or method of the script that created it): such a lambda is bound to that object. A lambda that uses **nothing** from its object is not bound to it and stays connected after the object is freed. That is harmless for a pure logger, but surprising if you expected "the node is gone, so its listeners are gone". When in doubt, connect methods, or disconnect lambdas yourself in `_exit_tree`.

```gdscript
# file: signals/callables.gd
extends SceneTree

signal picked(item: String, amount: int)


class Inventory extends Node:
	func add(item: String, amount: int, source: String) -> void:
		print("   Inventory.add(", item, ", ", amount, ", from ", source, ")")

	func make_self_logger() -> Callable:
		# Uses 'name', a member: the lambda captures self and is bound to this node.
		return func(item: String, _amount: int) -> void: print("   ", name, " logs ", item)

	func make_plain_logger() -> Callable:
		# Uses nothing from the node: not bound to it.
		return func(item: String, _amount: int) -> void: print("   plain lambda logs ", item)


func _initialize() -> void:
	var inv := Inventory.new()
	root.add_child(inv)

	print("bind: emitted args first, then bound args")
	var bound := inv.add.bind("chest")
	print("   bound callable takes ", bound.get_argument_count(), " args, bound: ", bound.get_bound_arguments())
	picked.connect(bound)
	picked.emit("coin", 5)
	picked.disconnect(inv.add.bind("chest"))  # an equal bound callable: works
	print("   connected after disconnect: ", picked.is_connected(bound))

	print("unbind: drop the last emitted args")
	var only_item := func(item: String) -> void: print("   only the item: ", item)
	picked.connect(only_item.unbind(1))
	picked.emit("gem", 1)
	picked.disconnect(only_item.unbind(1))

	print("method, self-capturing lambda, plain lambda: what survives free()?")
	picked.connect(inv.add.bind("method"))
	picked.connect(inv.make_self_logger())
	picked.connect(inv.make_plain_logger())
	print("   connections: ", picked.get_connections().size())
	inv.free()
	print("   after free: ", picked.get_connections().size(), " connection(s) left")
	picked.emit("key", 1)

	print("introspection")
	for c: Dictionary in picked.get_connections():
		print("   ", c.signal.get_name(), " -> ", c.callable, " flags=", c.flags)
	_clear()

	print("a listener with the wrong number of parameters")
	picked.connect(func(item: String) -> void: print("   never printed ", item))
	picked.emit("sword", 1)
	quit()


func _clear() -> void:
	for c: Dictionary in picked.get_connections():
		picked.disconnect(c.callable)
```

```console
$ cd signals
$ godot --headless --no-header --script callables.gd
bind: emitted args first, then bound args
   bound callable takes 2 args, bound: ["chest"]
   Inventory.add(coin, 5, from chest)
   connected after disconnect: false
unbind: drop the last emitted args
   only the item: gem
method, self-capturing lambda, plain lambda: what survives free()?
   connections: 3
   after free: 1 connection(s) left
   plain lambda logs key
introspection
   picked -> <anonymous lambda>(lambda) flags=0
a listener with the wrong number of parameters
ERROR: Error calling from signal 'picked' to callable: 'GDScript::<anonymous lambda>': Method expected 1 argument(s), but called with 2.
   at: emit_signalp (core/object/object.cpp:1384)
   GDScript backtrace (most recent call first):
       [0] _initialize (res://callables.gd:54)
```

Two more tools:

- `set_block_signals(true)` mutes **all** signals of one object until you unblock it (useful while you set many properties in a row and do not want `value_changed` to fire for each one; `Range.set_value_no_signal()` and similar `*_no_signal` methods do it for one call).
- `Signal` is a value: you can store it, pass it to a function, `await` it, or compare two of them. `await` on a signal from a node that gets freed before emitting never resumes; the coroutine is simply dropped.

### Signals, direct calls or groups? "Call down, signal up"

The rule of thumb used by most Godot projects:

- **Call down.** A parent knows its children (it created them or they are in its scene), so it calls their methods directly: `$HealthBar.set_value(hp)`, `weapon.fire()`.
- **Signal up.** A child does not know who its parent is or who cares, so it emits a signal: `died`, `item_picked`, `button pressed`. The parent (or whoever instanced it) connects.
- **Siblings** do not talk to each other directly; their common parent connects one's signal to the other's method. That wiring code is the only place that knows both.
- **Far away, many-to-many** (the HUD, the audio system and the achievement tracker all care that an enemy died somewhere in the level): an **event bus**, below, or a group call.

This keeps every scene runnable on its own (*Run Current Scene*, `F6`): a `Player` scene that only emits signals and never calls `get_parent().get_node("HUD")` works in an empty test scene.

### The event bus pattern

An **event bus** is an autoload (a node added to the tree at startup; section [20](#20-autoloads-singletons)) that holds nothing but signals. Any node can emit them, any node can listen, and neither side needs a path to the other.

```ini
; file: eventbus/project.godot
config_version=5

[application]
config/name="G02 Event Bus"
run/main_scene="res://main.tscn"

[autoload]

Events="*res://events.gd"
```

```gdscript
# file: eventbus/events.gd
extends Node
## Global event bus. Only signals here: no state, no logic.

@warning_ignore("unused_signal")  # emitted from other scripts
signal enemy_killed(enemy_name: String, points: int)
@warning_ignore("unused_signal")
signal coin_collected(total: int)
@warning_ignore("unused_signal")
signal game_over(reason: String)
```

`@warning_ignore("unused_signal")` silences the warning GDScript gives for signals that are declared but never emitted *in the same script*, which is exactly the design of an event bus.

```gdscript
# file: eventbus/enemy.gd
extends Node
## Knows nothing about the HUD or the score: it just announces its death.

@export var points: int = 10


func die() -> void:
	Events.enemy_killed.emit(name, points)
	queue_free()
```

```gdscript
# file: eventbus/score_keeper.gd
extends Node

var score: int = 0


func _enter_tree() -> void:
	Events.enemy_killed.connect(_on_enemy_killed)


func _exit_tree() -> void:
	# The bus outlives this node; method connections would be removed when the
	# node is freed anyway, but disconnecting on exit also covers remove_child().
	Events.enemy_killed.disconnect(_on_enemy_killed)


func _on_enemy_killed(enemy_name: String, points: int) -> void:
	score += points
	print("  ScoreKeeper: +", points, " for ", enemy_name, " -> ", score)
	if score >= 30:
		Events.game_over.emit("score limit reached")
```

```gdscript
# file: eventbus/achievements.gd
extends Node

var kills: int = 0


func _ready() -> void:
	Events.enemy_killed.connect(func(_n: String, _p: int) -> void:
		kills += 1
		if kills == 2:
			print("  Achievements: unlocked 'Double trouble'"))
	Events.game_over.connect(func(reason: String) -> void: print("  Achievements: game over (", reason, ")"))
```

```gdscript
# file: eventbus/main.gd
extends Node


func _ready() -> void:
	Events.game_over.connect(_on_game_over)
	# Call down: Main owns the enemies, so it may call them directly.
	for enemy: Node in $Enemies.get_children():
		print("killing ", enemy.name)
		enemy.die()


func _on_game_over(reason: String) -> void:
	print("Main: game over because ", reason, "; quitting")
	get_tree().quit()
```

```ini
; file: eventbus/main.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://main.gd" id="1_main"]
[ext_resource type="Script" path="res://enemy.gd" id="2_enemy"]
[ext_resource type="Script" path="res://score_keeper.gd" id="3_score"]
[ext_resource type="Script" path="res://achievements.gd" id="4_ach"]

[node name="Main" type="Node"]
script = ExtResource("1_main")

[node name="ScoreKeeper" type="Node" parent="."]
script = ExtResource("3_score")

[node name="Achievements" type="Node" parent="."]
script = ExtResource("4_ach")

[node name="Enemies" type="Node" parent="."]

[node name="Goblin" type="Node" parent="Enemies"]
script = ExtResource("2_enemy")

[node name="Orc" type="Node" parent="Enemies"]
script = ExtResource("2_enemy")
points = 25

[node name="Rat" type="Node" parent="Enemies"]
script = ExtResource("2_enemy")
points = 1
```

```console
$ cd eventbus
$ godot --headless --no-header
killing Goblin
  ScoreKeeper: +10 for Goblin -> 10
killing Orc
  ScoreKeeper: +25 for Orc -> 35
  Achievements: game over (score limit reached)
Main: game over because score limit reached; quitting
  Achievements: unlocked 'Double trouble'
killing Rat
  ScoreKeeper: +1 for Rat -> 36
  Achievements: game over (score limit reached)
Main: game over because score limit reached; quitting
```

This output is worth reading slowly, because it shows two classic surprises:

1. **Nested emission.** When the Orc dies, `enemy_killed` calls `ScoreKeeper` first, which emits `game_over` *from inside* its handler. All `game_over` listeners run immediately, and only then does `enemy_killed` continue with its next listener, `Achievements`. So "Double trouble" is unlocked *after* the game-over message.
2. **`quit()` is not immediate.** `Main` called `quit()`, but its loop kept killing the Rat, and the score keeper announced the game over a second time.

Both are fixed by not reacting inside the emission: emit `game_over` deferred (it then runs after the current frame's code, once all `enemy_killed` listeners are done) and only once:

```gdscript
# file: eventbus/score_keeper.gd
extends Node

var score: int = 0
var over: bool = false


func _enter_tree() -> void:
	Events.enemy_killed.connect(_on_enemy_killed)


func _exit_tree() -> void:
	Events.enemy_killed.disconnect(_on_enemy_killed)


func _on_enemy_killed(enemy_name: String, points: int) -> void:
	score += points
	print("  ScoreKeeper: +", points, " for ", enemy_name, " -> ", score)
	if score >= 30 and not over:
		over = true
		Events.game_over.emit.call_deferred("score limit reached")
```

```console
$ cd eventbus
$ godot --headless --no-header
killing Goblin
  ScoreKeeper: +10 for Goblin -> 10
killing Orc
  ScoreKeeper: +25 for Orc -> 35
  Achievements: unlocked 'Double trouble'
killing Rat
  ScoreKeeper: +1 for Rat -> 36
  Achievements: game over (score limit reached)
Main: game over because score limit reached; quitting
```

Now every kill is processed completely, the game over is announced once, after the loop. The Rat still dies, because `Main`'s loop runs to the end in the same frame; if that matters, the loop must check a "game over" flag itself.

Event bus guidelines:

- Keep it to signals. Once the bus starts holding state ("current score", "player node"), it becomes a global variable store, and every scene depends on it.
- Name signals as facts in the past tense (`enemy_killed`, `level_completed`), not as commands (`kill_enemy`): a signal reports, a method commands.
- Prefer local signals when the emitter and listener are close (a parent and its child). The bus is for cross-cutting events.
- Search the project for `Events.` to see every emitter and listener; that is the price of decoupling.

---

## 19. The `SceneTree` API

### Changing scenes

| Method | What it does |
|---|---|
| `change_scene_to_file(path)` | load the `.tscn`, then switch (returns an `Error` if loading fails) |
| `change_scene_to_packed(packed_scene)` | switch to an already loaded `PackedScene` |
| `change_scene_to_node(node)` | switch to a node you already instantiated and configured |
| `reload_current_scene()` | re-instantiate the current scene from its file (a level restart) |
| `unload_current_scene()` | remove and free the current scene, leaving none |
| `current_scene` | the current scene's root node |
| signal `scene_changed` | emitted once the new scene is in the tree and ready |

A scene change happens in two steps:

1. **Immediately**, inside the call, the old scene is **removed** from the tree (its `_exit_tree` runs) and `current_scene` becomes `null`. The old scene is freed at the end of the frame.
2. **Later in the frame**, the new scene is added to `root`, becomes `current_scene`, runs its `_ready`, and the tree emits `scene_changed`.

So code that runs after `change_scene_to_*()` inside the old scene is running in a node that is no longer in the tree: `get_tree()` returns `null` there, and so do `$` lookups to anything outside the scene. Make the scene change the last thing a function does, or keep a reference to the tree first. To run code once the new scene exists, put it in that scene's `_ready`, or `await get_tree().scene_changed` from something that survives the change (an autoload).

Everything under `root` that is *not* the current scene survives a scene change: autoloads, and any node you added directly to `root`. That is how music keeps playing across levels.

For loading screens with big scenes, load the `PackedScene` in the background with `ResourceLoader.load_threaded_request()` and then use `change_scene_to_packed()` ([guide 04](04-resources-data-and-saving.md)). For transitions (fade out, change, fade in), an autoload with a `CanvasLayer` and a `ColorRect` that keeps existing across the change is the usual solution.

```ini
; file: scenetree/project.godot
config_version=5

[application]
config/name="G02 SceneTree"
run/main_scene="res://title.tscn"

[autoload]

Game="*res://game_state.gd"
```

```gdscript
# file: scenetree/game_state.gd
extends Node
## Autoload: survives scene changes.

var level: int = 0
var restarts: int = 0


func _ready() -> void:
	get_tree().scene_changed.connect(_on_scene_changed)


func _on_scene_changed() -> void:
	var scene := get_tree().current_scene
	print("[Game] scene_changed -> current_scene = ", scene.name)
	if scene.name == &"Ending":
		get_tree().quit(3)  # exit code 3
```

```gdscript
# file: scenetree/title.gd
extends Node


func _ready() -> void:
	print("Title ready; waiting 0.5 s (a SceneTreeTimer)")
	await get_tree().create_timer(0.5).timeout
	Game.level = 1
	var tree := get_tree()  # keep it: after the next line this node is out of the tree
	var err := tree.change_scene_to_file("res://level.tscn")
	print("change_scene_to_file returned ", error_string(err))
	print("  Title still inside the tree: ", is_inside_tree())
	print("  current_scene right now: ", tree.current_scene)


func _exit_tree() -> void:
	print("Title leaves the tree")


func _notification(what: int) -> void:
	if what == NOTIFICATION_PREDELETE:
		print("Title freed")
```

```gdscript
# file: scenetree/level.gd
extends Node


func _ready() -> void:
	print("Level ", Game.level, " ready (restarts so far: ", Game.restarts, ")")
	if Game.restarts == 0:
		Game.restarts += 1
		get_tree().reload_current_scene.call_deferred()
	else:
		# Build the next scene in code and switch to it.
		var ending := Node.new()
		ending.name = "Ending"
		get_tree().change_scene_to_node.call_deferred(ending)
```

```ini
; file: scenetree/title.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://title.gd" id="1_title"]

[node name="Title" type="Node"]
script = ExtResource("1_title")
```

```ini
; file: scenetree/level.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://level.gd" id="1_level"]

[node name="Level" type="Node"]
script = ExtResource("1_level")
```

`; echo "exit code: $?"` prints the process exit code, which `quit(3)` set:

```console
$ cd scenetree
$ godot --headless --no-header; echo "exit code: $?"
Title ready; waiting 0.5 s (a SceneTreeTimer)
Title leaves the tree
change_scene_to_file returned OK
  Title still inside the tree: false
  current_scene right now: <Object#null>
Title freed
Level 1 ready (restarts so far: 0)
[Game] scene_changed -> current_scene = Level
Level 1 ready (restarts so far: 1)
[Game] scene_changed -> current_scene = Level
[Game] scene_changed -> current_scene = Ending
exit code: 3
```

The run shows both steps: `Title leaves the tree` is printed *inside* `change_scene_to_file()`, before it returns; right after the call, the title is out of the tree and `current_scene` is `null`. The title is freed at the end of that frame, and the level arrives after that. `reload_current_scene()` and `change_scene_to_node()` were called with `call_deferred()` from `_ready`, which is the safe way: changing scenes from inside the `_ready` of the scene that is being added would remove it while the tree is still adding it.

### Timers

`get_tree().create_timer(seconds, process_always = true, process_in_physics = false, ignore_time_scale = false)` returns a `SceneTreeTimer`, a lightweight `RefCounted` with a `timeout` signal. It needs no node and frees itself after firing, which makes `await get_tree().create_timer(0.5).timeout` the shortest way to wait. `process_always = true` (the default) means it keeps counting while the tree is paused.

For repeating timers, timers you want to stop, restart or inspect (`time_left`), or timers that should pause with their branch, use a **`Timer` node** (`wait_time`, `one_shot`, `autostart`, `start()`, `stop()`, `paused`, `timeout`).

A pitfall with `await` on a scene timer: if the node that awaits is freed before the timer fires, the coroutine is cancelled silently (good). But if it is only *removed* from the tree, it resumes anyway, and `get_tree()` then returns `null`:

```gdscript
# file: tree/await_timer.gd
extends SceneTree


class Waiter extends Node:
	func wait_then_report() -> void:
		await get_tree().create_timer(0.1).timeout
		print(name, " resumed; inside tree: ", is_inside_tree())
		print(name, " get_tree() = ", get_tree())


func _initialize() -> void:
	var freed := Waiter.new()
	freed.name = "Freed"
	var removed := Waiter.new()
	removed.name = "Removed"
	root.add_child(freed)
	root.add_child(removed)
	await process_frame
	freed.wait_then_report()
	removed.wait_then_report()
	freed.free()                 # its coroutine is dropped
	root.remove_child(removed)   # its coroutine will resume outside the tree
	await create_timer(0.3).timeout
	removed.free()
	quit()
```

```console
$ cd tree
$ godot --headless --no-header --script await_timer.gd
Removed resumed; inside tree: false
ERROR: Parameter "data.tree" is null.
   at: get_tree (scene/main/node.h:559)
   GDScript backtrace (most recent call first):
       [0] wait_then_report (res://await_timer.gd:9)
Removed get_tree() = <Object#null>
```

Guard resumed coroutines with `if not is_inside_tree(): return` when the node can be removed while waiting.

### Frame signals, `quit`, `root`

- `process_frame` is emitted at the start of every process frame (before any `_process`), `physics_frame` at the start of every physics tick. `await get_tree().process_frame` waits one frame; a common trick to let a `Control` layout settle or a freed node disappear.
- `quit(exit_code = 0)` ends the game at the end of the current frame (code after it still runs). On desktop the process exits with `exit_code`; mobile platforms do not allow apps to quit themselves cleanly, so check the platform guidelines.
- `root` is the main `Window`. Through it you control the window (`root.title`, `root.size`, `root.mode`, content scale and stretch, see [guide 09](09-ui-and-localization.md) and [guide 05](05-2d.md)). `get_window()` from any node returns the `Window` it is displayed in (the root, or a sub-window).
- Others: `get_frame()` (frames processed by the tree), `get_node_count()`, `node_added`/`node_removed` signals (whole tree), `paused`, `get_processed_tweens()`, `create_tween()` (a tween not bound to a node).

### Deferred calls: `call_deferred` and `set_deferred`

A **deferred call** is queued in the engine's *message queue* and runs at the end of the current frame, after all `_process` callbacks (more precisely: whenever the tree flushes its queue, which happens after process and after physics). Use it when doing something *now* would be unsafe or too early:

- changing the tree while the engine is iterating it (adding children during `_ready` of a sibling, freeing in a physics callback);
- changing physics state inside physics callbacks (`collision_shape.set_deferred("disabled", true)` in `body_entered`);
- waiting for the rest of the scene to finish `_ready`;
- coalescing work: several events in one frame trigger one deferred rebuild.

Forms: `obj.call_deferred(&"method", args...)`, `method_callable.call_deferred(args...)` (preferred: checked by the compiler), `obj.set_deferred(&"property", value)`, `SceneTree.call_group_flags(GROUP_CALL_DEFERRED, ...)`, and connections with `CONNECT_DEFERRED`. Deferred calls run in the order they were queued; calls queued *while the queue is flushing* run in the same flush.

```gdscript
# file: tree/deferred.gd
extends SceneTree

var log_lines: PackedStringArray = []


func _initialize() -> void:
	var box := Node2D.new()
	box.name = "Box"
	root.add_child(box)
	await process_frame

	print("1. queueing")
	_say.call_deferred("first deferred call")
	box.set_deferred(&"position", Vector2(5, 5))
	box.call_deferred(&"set_name", "Crate")
	_say.call_deferred("second deferred call (queues a third)")
	print("2. still in the same function: position=", box.position, " name=", box.name)
	await process_frame
	print("3. next frame: position=", box.position, " name=", box.name)
	quit()


func _say(text: String) -> void:
	print("   ", text)
	if text.begins_with("second"):
		_say.call_deferred("third, queued during the flush: runs in the same flush")
```

```console
$ cd tree
$ godot --headless --no-header --script deferred.gd
1. queueing
2. still in the same function: position=(0.0, 0.0) name=Box
   first deferred call
   second deferred call (queues a third)
   third, queued during the flush: runs in the same flush
3. next frame: position=(5.0, 5.0) name=Crate
```

---

## 20. Autoloads (singletons)

An **autoload** is a scene or script that Godot instantiates at startup and adds as a child of `root`, **before** the main scene, in the order listed in *Project Settings → Globals → Autoload*. It stays there for the whole run, across scene changes. With *Global Variable* enabled (the default), its name becomes a global identifier in every script: `Events.enemy_killed`, `Music.play_track()`, `SaveSystem.save()`.

In `project.godot`, autoloads live in the `[autoload]` section:

```text
[autoload]

Events="*res://autoload/events.gd"       ; * = also register a global variable named Events
Music="*res://autoload/music.tscn"       ; a scene: its root node is the autoload
Debug="res://autoload/debug.gd"          ; no *: only reachable as /root/Debug
```

A script autoload must extend `Node` (or a subclass); Godot creates the node and attaches the script. A scene autoload is instantiated like any scene, so it can have children, for example `AudioStreamPlayer`s for music.

Good uses: an event bus, the save system, the audio manager, the scene-transition overlay, settings, a debug console. Bad uses: holding references to gameplay nodes ("the player", "the current level"), which become dangling after a scene change; dumping every variable of the game into one global "GameManager".

Alternatives:

- **`static var` and `static func` on a `class_name` script** give global state and functions without a node, without an entry in the project settings, and without processing. They cannot receive callbacks (`_process`, input) or use signals as easily (signals need an instance), and they are not visible in the remote scene tree.
- **`Engine.register_singleton(name, object)`** registers a non-node object (used by GDExtension and engine plugins). Scripts reach it with `Engine.get_singleton(name)`.
- A **custom `Resource`** loaded with `preload` from several scenes is shared (one instance), which is a lightweight way to share data (see [guide 04](04-resources-data-and-saving.md)).

```ini
; file: autoloads/project.godot
config_version=5

[application]
config/name="G02 Autoloads"
run/main_scene="res://main.tscn"

[autoload]

Settings="*res://settings.gd"
Music="*res://music.tscn"
Debug="res://debug.gd"
```

```gdscript
# file: autoloads/settings.gd
extends Node

var volume: float = 0.8


func _ready() -> void:
	var main := get_tree().current_scene
	print("Settings ready; current_scene = ", main.name, ", inside tree: ",
			main.is_inside_tree(), ", ready: ", main.is_node_ready())
```

```gdscript
# file: autoloads/music.gd
extends Node

var track: String = ""


func _ready() -> void:
	print("Music ready, volume from Settings: ", Settings.volume,
			", my child: ", get_child(0).name)


func play(name_of_track: String) -> void:
	track = name_of_track
	print("Music: now playing ", track)
```

```ini
; file: autoloads/music.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://music.gd" id="1_music"]

[node name="Music" type="Node"]
process_mode = 3
script = ExtResource("1_music")

[node name="Player" type="AudioStreamPlayer" parent="."]
bus = &"Master"
```

```gdscript
# file: autoloads/debug.gd
extends Node


func _ready() -> void:
	print("Debug ready (no global variable: use /root/Debug)")


func report() -> String:
	return "debug report OK"
```

```gdscript
# file: autoloads/scores.gd
class_name Scores
## Global state without a node: static variables and functions.

static var best: int = 0


static func submit(score: int) -> bool:
	if score > best:
		best = score
		return true
	return false
```

```gdscript
# file: autoloads/main.gd
extends Node


func _ready() -> void:
	print("Main ready")
	print("root children: ", get_tree().root.get_children().map(
			func(n: Node) -> StringName: return n.name))
	Music.play("title_theme.ogg")
	print("Music is a ", Music.get_class(), " at ", Music.get_path(),
			", processing while paused: ", Music.process_mode == PROCESS_MODE_ALWAYS)
	print(get_node("/root/Debug").report())
	print("new best: ", Scores.submit(120), ", best = ", Scores.best)
	get_tree().quit()
```

```ini
; file: autoloads/main.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://main.gd" id="1_main"]

[node name="Main" type="Node"]
script = ExtResource("1_main")
```

```console
$ cd autoloads
$ (godot --headless --no-header --quiet --import; true) >/dev/null 2>&1
$ godot --headless --no-header
Settings ready; current_scene = Main, inside tree: true, ready: false
Music ready, volume from Settings: 0.8, my child: Player
Debug ready (no global variable: use /root/Debug)
Main ready
root children: [&"Settings", &"Music", &"Debug", &"Main"]
Music: now playing title_theme.ogg
Music is a Node at /root/Music, processing while paused: true
debug report OK
new best: true, best = 120
```

The order of the output is the order of `root`'s children: autoloads first, in the project-settings order, then the main scene. Each is ready before the next. When `Settings._ready` runs, the main scene is already *in* the tree (all of `root`'s children enter together) but not *ready*: do not reach into the current scene from an autoload's `_ready`. Connect to `get_tree().scene_changed`, or let scenes register themselves with the autoload in their own `_ready`.

Other rules:

- The autoload's node name is the autoload name; it is reachable as `/root/Name` even without the global variable.
- A script with `class_name Settings` cannot also be the autoload `Settings`: GDScript reports `Parse Error: Class "Settings" hides an autoload singleton.` Give the class no `class_name`, or a different one.
- Autoloads are normal nodes: they process, receive input, can be paused (set `process_mode` to `ALWAYS` for music and transitions, as `music.tscn` does), and are freed at exit.
- In `@tool` scripts and editor plugins, autoloads are only instantiated in the editor if their script is a `@tool` script.

---

## 21. Freeing nodes: `queue_free`, `free` and orphans

| | `free()` | `queue_free()` |
|---|---|---|
| When | immediately | at the end of the current frame (after `_process` and deferred calls) |
| Safe while the node is busy (emitting a signal, in its own `_process`, in a physics callback, iterated by its parent) | no: errors such as `Object is locked and can't be freed`, or crashes in C++ code | yes |
| Several calls | the second is a use-after-free bug | harmless: `is_queued_for_deletion()` becomes `true` once |
| Children | freed too | freed too |
| Use for | nodes you own that are not in use (built in code, never added; tools) | anything in the running game |

In game code, `queue_free()` is the default. Remember that a queued node is still valid and still in the tree until the end of the frame: it still processes in the current frame and may still collide. If that matters, also hide it, disable its collision with `set_deferred("disabled", true)` or `process_mode = PROCESS_MODE_DISABLED`.

A variable holding a node does **not** keep it alive (nodes are not reference counted). After the node is freed, the variable is a *freed instance*: compare with `is_instance_valid(node)` before using it, or listen to `tree_exiting` and clear your reference.

### Orphan nodes

An **orphan** is a node that is not in the tree and has no parent that will free it. It is a leak: memory and, for many node types, engine resources (canvas items, physics bodies). Orphans come from:

- `remove_child(node)` without freeing or re-adding the node;
- `instantiate()` or `new()` without `add_child()` (for example on an error path);
- `replace_by()` without freeing the replaced node;
- a node kept in an array "for later" whose owner forgot it.

Tools to find them:

- `Node.print_orphan_nodes()` (static) prints every orphan with its ID, name, type and source scene; `Node.get_orphan_node_ids()` returns their IDs.
- The monitor `Performance.OBJECT_ORPHAN_NODE_COUNT`, also visible in the editor's *Debugger → Monitors → Object → Orphan Nodes* while the game runs. A number that keeps growing is a leak.
- At exit, `--verbose` lists leaked instances (section [3](#3-memory-refcounted-versus-manual-management)).

```gdscript
# file: tree/freeing.gd
extends SceneTree


func _initialize() -> void:
	var bomb := Node.new()
	bomb.name = "Bomb"
	root.add_child(bomb)
	bomb.add_user_signal("exploded")
	bomb.connect("exploded", func() -> void: bomb.free())
	await process_frame

	print("1. free() inside the node's own signal emission:")
	bomb.emit_signal("exploded")
	print("   bomb still valid: ", is_instance_valid(bomb))
	bomb.disconnect("exploded", bomb.get_signal_connection_list("exploded")[0].callable)
	bomb.connect("exploded", func() -> void: bomb.queue_free())
	bomb.emit_signal("exploded")
	print("   with queue_free(): valid=", is_instance_valid(bomb), " queued=", bomb.is_queued_for_deletion())
	await process_frame
	print("   next frame: valid=", is_instance_valid(bomb))

	print("2. orphans:")
	var level := Node2D.new()
	level.name = "Level"
	root.add_child(level)
	for i in 3:
		var coin := Node2D.new()
		coin.name = "Coin%d" % i
		level.add_child(coin)
	var removed := level.get_child(0)
	level.remove_child(removed)              # orphan 1
	var never_added := Node2D.new()          # orphan 2
	never_added.name = "NeverAdded"
	print("   orphan count: ", Node.get_orphan_node_ids().size(),
			", monitor: ", Performance.get_monitor(Performance.OBJECT_ORPHAN_NODE_COUNT))
	Node.print_orphan_nodes()
	removed.queue_free()                     # queue_free works outside the tree too
	never_added.free()
	await process_frame
	print("   after cleanup: ", Node.get_orphan_node_ids().size())
	quit()
```

```console
$ cd tree
$ godot --headless --no-header --script freeing.gd
1. free() inside the node's own signal emission:
ERROR: Object is locked and can't be freed.
   at: callp (core/object/object.cpp:870)
   GDScript backtrace (most recent call first):
       [0] <anonymous lambda> (res://freeing.gd:10)
       [1] _initialize (res://freeing.gd:14)
SCRIPT ERROR: Attempted to free a locked object (calling or emitting).
          at: <anonymous lambda> (res://freeing.gd:10)
          GDScript backtrace (most recent call first):
              [0] <anonymous lambda> (res://freeing.gd:10)
              [1] _initialize (res://freeing.gd:14)
   bomb still valid: true
   with queue_free(): valid=true queued=true
   next frame: valid=false
2. orphans:
   orphan count: 2, monitor: 2.0
<any> - Stray Node: Coin0 (Type: Node2D) (Source:)
<any> - Stray Node: NeverAdded (Type: Node2D) (Source:)
   after cleanup: 0
```

The first part shows why `queue_free()` exists: a node cannot be freed while it is emitting a signal (the engine *locks* it); the attempt fails with an error and the node lives on. The second part shows the two orphans by name and type (`Source:` would show the scene file for instanced nodes). `queue_free()` also works on a node outside the tree.

Headless test runs are a good place to assert `Node.get_orphan_node_ids().is_empty()` at the end of a test ([guide 14](14-export-debugging-performance-and-testing.md) covers testing).

---

## 22. A custom `MainLoop`

`SceneTree` is only the *default* main loop. The engine drives any `MainLoop` subclass through the same virtual methods: `_initialize()`, then per frame `_physics_process(delta)` (once per physics tick) and `_process(delta)`, each returning `true` to quit, and finally `_finalize()`. A custom main loop has no scene tree: no nodes process, no `_ready`, no groups, no signals from the tree. You still have the servers (`RenderingServer`, `PhysicsServer2D`, `AudioServer`...), input, resources, files and threads.

Uses: command-line tools that use Godot's file formats or networking, test runners, servers that manage everything with servers and RIDs, or experiments. To make a project use one, set *Project Settings → Application → Run → Main Loop Type* (`application/run/main_loop_type`) to the `class_name` of your script; the project must still have a main scene set (*Run → Main Scene*), or Godot refuses to start with `Error: Can't run project: no main scene defined in the project.`, even though a custom main loop never loads it. For one-off scripts, `godot --script my_loop.gd` is enough, because a script that extends `MainLoop` (or `SceneTree`) is used as the main loop.

```gdscript
# file: tree/counter_loop.gd
extends MainLoop
## A main loop without a scene tree: counts frames and physics ticks for 1 s of game time.

var time: float = 0.0
var frames: int = 0
var ticks: int = 0


func _initialize() -> void:
	print("initialize: physics ticks per second = ", Engine.physics_ticks_per_second)
	print("is this a SceneTree? ", (self as Object) is SceneTree)


func _physics_process(_delta: float) -> bool:
	ticks += 1
	return false


func _process(delta: float) -> bool:
	frames += 1
	time += delta
	return time >= 1.0  # true = quit


func _finalize() -> void:
	print("finalize after %d frames and %d physics ticks" % [frames, ticks])
```

```console
$ cd tree
$ godot --headless --no-header --fixed-fps 30 --script counter_loop.gd
initialize: physics ticks per second = 60
is this a SceneTree? false
finalize after 31 frames and 61 physics ticks
```

With `--fixed-fps 30`, every frame lasts 1/30 s and physics runs at the default 60 ticks per second, so there are two ticks per frame; the loop needed 31 frames because thirty additions of 1/30 in floating point stay just below 1.0.

`MainLoop` also receives OS-level notifications through `_notification` (`NOTIFICATION_WM_CLOSE_REQUEST`, `NOTIFICATION_APPLICATION_PAUSED`, `NOTIFICATION_OS_MEMORY_WARNING`, ...), the same events the tree forwards to its nodes. In practice almost every game uses the `SceneTree`; extending `SceneTree` (as most examples in this guide do) gives you a script-driven entry point *with* the tree.

---

## 23. Composition and architecture

Godot gives you three ways to share behaviour between game objects:

1. **Script inheritance**: `Boss extends Enemy extends Character`. Fine for a shallow "is a" relationship, painful when deep: what if the boss also needs the player's inventory?
2. **Scene inheritance**: variations of one scene (section [14](#14-scene-inheritance-editable-children-and-placeholders)).
3. **Composition with child nodes**: behaviours are separate nodes, each with one job (`HealthComponent`, `HitboxComponent`, `MoverComponent`, `LootDropComponent`), saved as scenes or `class_name` scripts and added as children where needed. The parent script just coordinates.

Composition is the natural fit for Godot, because the engine already works this way: a `CharacterBody2D` gets its shape from a child `CollisionShape2D`, its looks from a child `Sprite2D`, its sound from a child `AudioStreamPlayer2D`. Your own components follow the same pattern.

### Rules that make components reusable

- **One job per component**, exposed through methods (call down) and signals (signal up). A `HealthComponent` knows nothing about sprites, scores or game over; it emits `died`.
- **Dependencies are injected, not searched for.** A component that needs another node gets it through an `@export` property set in the inspector (or by the spawner before `add_child`), instead of `get_parent().get_node("../Player")`. Exported node references are checked by type and visible in the editor, and the component works in any scene.
- **Find components by type when you must.** A small static helper such as `HealthComponent.find_in(node)` lets a weapon damage *anything* that has health, without knowing whether it is a player, an enemy or a barrel.
- **Scene-unique names (`%Health`) inside each entity scene** keep the entity script robust when the designer reorganises the tree.
- **Wiring happens in one place**: the entity script wires its own components in `_ready`; the level wires entities to the HUD and to each other. Nobody else reaches into another scene's internals.
- **Configure before `add_child`, apply in `_ready`.** A spawner calls `enemy.setup(target)` before adding the enemy; `setup` only stores values, because `@onready` variables are not set yet; `_ready` applies them.
- **Use the event bus for cross-cutting events** (score, achievements, audio), local signals for everything else.

A useful test for any scene: open it alone and press *Run Current Scene* (`F6`). If it crashes because something outside it is missing, it has a hidden dependency; turn it into an export or a signal.

### Typical project layout

```text
res://
├── autoload/            events.gd, save_system.gd, music.tscn
├── components/          health_component.gd, mover_component.gd, weapon_component.gd
├── entities/
│   ├── player/          player.tscn, player.gd, player.png
│   └── enemies/         enemy.tscn, enemy.gd, boss.tscn
├── levels/              arena.tscn, arena.gd, level_01.tscn
├── ui/                  hud.tscn, pause_menu.tscn, theme.tres
└── main.tscn            (or the first level / the title screen)
```

Group files by feature (everything for the player in one folder), not by type ("all scripts", "all textures"): a feature folder can be moved, copied to another project or deleted as one unit. Godot's own [project organization](https://docs.godotengine.org/en/stable/tutorials/best_practices/project_organization.html) page recommends `snake_case` file and folder names (some file systems are case-insensitive, and exported games on those platforms break on case mismatches).

---

## 24. A larger example: a small arena game built from components

This example puts the guide together: an arena where a stationary player fights waves of enemies. It uses three reusable components, two entity scenes, a level that spawns waves from a `PackedScene` export, a HUD wired by the level, an event bus autoload, groups for targeting, unique names, exported node references and signals. It has no physics and no graphics, so it runs headless and deterministically with `--fixed-fps 60`, but the structure is exactly what a real game uses; add sprites and collision shapes and it is a game.

```text
Arena (Node2D, arena.gd)                     levels/arena.tscn
├── Player (instance of player.tscn)          group "player"
│   ├── %Health   HealthComponent
│   └── %Weapon   WeaponComponent  -> targets group "enemies"
├── Enemies (Node2D)                          waves are spawned here
│   └── W1E0 (instance of enemy.tscn)         group "enemies"
│       ├── %Health  HealthComponent
│       ├── %Mover   MoverComponent  -> target injected by the spawner
│       └── %Weapon  WeaponComponent -> targets group "player"
└── HUD (CanvasLayer)
    ├── %Score       Label
    └── %PlayerHP    Label
Events (autoload)                             enemy_died, player_died
```

```ini
; file: arena/project.godot
config_version=5

[application]
config/name="G02 Arena"
run/main_scene="res://levels/arena.tscn"

[autoload]

Events="*res://autoload/events.gd"

[physics]
common/physics_ticks_per_second=60
```

```gdscript
# file: arena/autoload/events.gd
extends Node
## Cross-cutting game events.

@warning_ignore("unused_signal")
signal enemy_died(enemy_name: String, points: int)
@warning_ignore("unused_signal")
signal player_died
```

The three components. Each is a `class_name` script on a plain `Node`, so it appears in the *Create New Node* dialog and can be added to any entity:

```gdscript
# file: arena/components/health_component.gd
class_name HealthComponent
extends Node
## Hit points. Emits signals; does not know who owns it.

signal health_changed(current: int, maximum: int)
signal died

@export_range(1, 1000) var max_health: int = 10
var current: int


func _ready() -> void:
	current = max_health


func damage(amount: int) -> void:
	if current == 0:
		return  # already dead: ignore hits that arrive in the same frame
	current = maxi(current - amount, 0)
	health_changed.emit(current, max_health)
	if current == 0:
		died.emit()


func is_alive() -> bool:
	return current > 0


## Returns the HealthComponent child of [param node], or null.
static func find_in(node: Node) -> HealthComponent:
	for child in node.get_children():
		if child is HealthComponent:
			return child
	return null
```

```gdscript
# file: arena/components/mover_component.gd
class_name MoverComponent
extends Node
## Moves [member body] towards [member target] every physics tick.

@export var body: Node2D  ## injected in the scene: the node to move
@export var speed: float = 50.0
var target: Node2D  ## injected at run time by whoever spawns the entity


func _physics_process(delta: float) -> void:
	if body == null or not is_instance_valid(target):
		return
	var to_target := target.global_position - body.global_position
	var stop_distance := 10.0
	if to_target.length() > stop_distance:
		body.global_position += to_target.limit_length(
				minf(speed * delta, to_target.length() - stop_distance))
```

```gdscript
# file: arena/components/weapon_component.gd
class_name WeaponComponent
extends Node
## Hits the nearest member of [member target_group] within [member reach].

signal hit(target: Node2D, damage: int)

@export var body: Node2D
@export var target_group: StringName = &"enemies"
@export var damage: int = 1
@export var reach: float = 30.0
@export var cooldown: float = 0.5
var _wait: float = 0.0


func _physics_process(delta: float) -> void:
	_wait -= delta
	if _wait > 0.0 or body == null:
		return
	var target := _nearest_target()
	if target == null:
		return
	var health := HealthComponent.find_in(target)
	if health and health.is_alive():
		_wait = cooldown
		hit.emit(target, damage)  # signal first, so listeners see the hit before a death
		health.damage(damage)


func _nearest_target() -> Node2D:
	var best: Node2D = null
	var best_distance := reach
	for candidate: Node2D in get_tree().get_nodes_in_group(target_group):
		if candidate.is_queued_for_deletion():
			continue
		var d := body.global_position.distance_to(candidate.global_position)
		if d <= best_distance:
			best = candidate
			best_distance = d
	return best
```

The player and enemy scenes. Note the `node_paths=PackedStringArray("body")` in the component headers: it tells the loader that the exported `body` property is a node reference stored as the path `".."` (the entity root). In the editor you would just drag the root onto the *Body* field in the inspector.

```gdscript
# file: arena/entities/player.gd
extends Node2D

@onready var health: HealthComponent = %Health


func _ready() -> void:
	health.died.connect(_on_died)


func _on_died() -> void:
	Events.player_died.emit()
	queue_free()
```

```ini
; file: arena/entities/player.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://entities/player.gd" id="1_player"]
[ext_resource type="Script" path="res://components/health_component.gd" id="2_health"]
[ext_resource type="Script" path="res://components/weapon_component.gd" id="3_weapon"]

[node name="Player" type="Node2D" groups=["player"]]
script = ExtResource("1_player")

[node name="Health" type="Node" parent="."]
unique_name_in_owner = true
script = ExtResource("2_health")
max_health = 20

[node name="Weapon" type="Node" parent="." node_paths=PackedStringArray("body")]
unique_name_in_owner = true
script = ExtResource("3_weapon")
body = NodePath("..")
target_group = &"enemies"
damage = 3
reach = 60.0
cooldown = 0.4
```

```gdscript
# file: arena/entities/enemy.gd
class_name ArenaEnemy
extends Node2D

@export var points: int = 10
var _target: Node2D

@onready var health: HealthComponent = %Health
@onready var mover: MoverComponent = %Mover


## Called by the spawner BEFORE add_child(): only store values here,
## because @onready variables are not assigned yet.
func setup(target: Node2D) -> void:
	_target = target


func _ready() -> void:
	mover.target = _target
	health.died.connect(_on_died)


func _on_died() -> void:
	queue_free()  # first: listeners of enemy_died may count the enemies still alive
	Events.enemy_died.emit(String(name), points)
```

```ini
; file: arena/entities/enemy.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://entities/enemy.gd" id="1_enemy"]
[ext_resource type="Script" path="res://components/health_component.gd" id="2_health"]
[ext_resource type="Script" path="res://components/mover_component.gd" id="3_mover"]
[ext_resource type="Script" path="res://components/weapon_component.gd" id="4_weapon"]

[node name="Enemy" type="Node2D" groups=["enemies"]]
script = ExtResource("1_enemy")

[node name="Health" type="Node" parent="."]
unique_name_in_owner = true
script = ExtResource("2_health")
max_health = 6

[node name="Mover" type="Node" parent="." node_paths=PackedStringArray("body")]
unique_name_in_owner = true
script = ExtResource("3_mover")
body = NodePath("..")
speed = 60.0

[node name="Weapon" type="Node" parent="." node_paths=PackedStringArray("body")]
unique_name_in_owner = true
script = ExtResource("4_weapon")
body = NodePath("..")
target_group = &"player"
damage = 2
reach = 12.0
cooldown = 1.0
```

The level: it owns the waves (call down), listens to the bus and to the player's components (signal up), and wires the HUD. The enemy scene and the waves are exported, so a designer can make a new level by changing values in the inspector.

```gdscript
# file: arena/levels/arena.gd
extends Node2D

@export var enemy_scene: PackedScene
@export var waves: Array[int] = [2, 3]
@export var spawn_distance: float = 120.0
@export var time_limit: float = 30.0

var score: int = 0
var wave: int = 0
var elapsed: float = 0.0
var finished: bool = false

@onready var player: Node2D = %Player
@onready var enemies: Node2D = %Enemies
@onready var score_label: Label = %Score
@onready var hp_label: Label = %PlayerHP


func _ready() -> void:
	Events.enemy_died.connect(_on_enemy_died)
	Events.player_died.connect(_finish.bind("the player died"))
	# Wire the player's components to the HUD and to the log (siblings never talk directly).
	var player_health: HealthComponent = player.get_node("%Health")
	player_health.health_changed.connect(_on_player_health_changed)
	var player_weapon: WeaponComponent = player.get_node("%Weapon")
	player_weapon.hit.connect(func(target: Node2D, damage: int) -> void:
		var hp := HealthComponent.find_in(target)
		_log("player hits %s for %d (%d left)" % [target.name, damage, hp.current - damage]))
	_next_wave()


func _physics_process(delta: float) -> void:
	elapsed += delta
	if elapsed >= time_limit:
		_finish("time is up")


func _next_wave() -> void:
	if finished:
		return
	if wave == waves.size():
		_finish("all waves cleared")
		return
	wave += 1
	var count: int = waves[wave - 1]
	for i in count:
		var enemy := enemy_scene.instantiate() as ArenaEnemy
		enemy.name = "W%dE%d" % [wave, i]
		enemy.position = player.position + Vector2.RIGHT.rotated(TAU * i / count) * spawn_distance
		enemy.points = 10 * wave
		enemy.setup(player)  # dependency injection before add_child
		enemies.add_child(enemy)
	_log("wave %d: %d enemies" % [wave, count])


func _on_enemy_died(enemy_name: String, points: int) -> void:
	score += points
	score_label.text = "Score: %d" % score
	_log("%s died, +%d -> %s" % [enemy_name, points, score_label.text])
	var alive := enemies.get_children().filter(
			func(e: Node) -> bool: return not e.is_queued_for_deletion())
	if alive.is_empty():
		_next_wave.call_deferred()


func _on_player_health_changed(current: int, maximum: int) -> void:
	hp_label.text = "HP %d/%d" % [current, maximum]
	_log("player hurt -> " + hp_label.text)


func _finish(reason: String) -> void:
	if finished:
		return
	finished = true
	_log("game over: %s. %s, waves reached: %d" % [reason, score_label.text, wave])
	get_tree().quit()


func _log(text: String) -> void:
	print("[%5.2f s] %s" % [elapsed, text])
```

```ini
; file: arena/levels/arena.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://levels/arena.gd" id="1_arena"]
[ext_resource type="PackedScene" path="res://entities/player.tscn" id="2_player"]
[ext_resource type="PackedScene" path="res://entities/enemy.tscn" id="3_enemy"]

[node name="Arena" type="Node2D"]
script = ExtResource("1_arena")
enemy_scene = ExtResource("3_enemy")
waves = Array[int]([2, 3])

[node name="Player" parent="." instance=ExtResource("2_player")]
unique_name_in_owner = true
position = Vector2(200, 150)

[node name="Enemies" type="Node2D" parent="."]
unique_name_in_owner = true

[node name="HUD" type="CanvasLayer" parent="."]

[node name="Score" type="Label" parent="HUD"]
unique_name_in_owner = true
text = "Score: 0"

[node name="PlayerHP" type="Label" parent="HUD"]
unique_name_in_owner = true
offset_top = 24.0
text = "HP 20/20"
```

```console
$ cd arena
$ (godot --headless --no-header --quiet --import; true) >/dev/null 2>&1
$ godot --headless --no-header --fixed-fps 60
[ 0.00 s] wave 1: 2 enemies
[ 1.02 s] player hits W1E1 for 3 (3 left)
[ 1.43 s] player hits W1E1 for 3 (0 left)
[ 1.43 s] W1E1 died, +10 -> Score: 10
[ 1.80 s] player hurt -> HP 18/20
[ 1.85 s] player hits W1E0 for 3 (3 left)
[ 2.27 s] player hits W1E0 for 3 (0 left)
[ 2.27 s] W1E0 died, +10 -> Score: 20
[ 2.27 s] wave 2: 3 enemies
[ 3.28 s] player hits W2E1 for 3 (3 left)
[ 3.70 s] player hits W2E1 for 3 (0 left)
[ 3.70 s] W2E1 died, +20 -> Score: 40
[ 4.07 s] player hurt -> HP 16/20
[ 4.07 s] player hurt -> HP 14/20
[ 4.12 s] player hits W2E2 for 3 (3 left)
[ 4.53 s] player hits W2E2 for 3 (0 left)
[ 4.53 s] W2E2 died, +20 -> Score: 60
[ 4.95 s] player hits W2E0 for 3 (3 left)
[ 5.07 s] player hurt -> HP 12/20
[ 5.37 s] player hits W2E0 for 3 (0 left)
[ 5.37 s] W2E0 died, +20 -> Score: 80
[ 5.37 s] game over: all waves cleared. Score: 80, waves reached: 2
```

Things worth noticing in the run and the code:

- **Nothing in a component refers to a specific scene.** The same `WeaponComponent` is the player's gun (targets the group `enemies`) and the enemy's claws (targets `player`); only exported values differ. `HealthComponent.find_in()` lets weapons damage anything with health.
- **Dependencies are injected**: `body` by the scene file (`node_paths`), `target` by the level through `setup()` before `add_child()`, the enemy scene through the level's `enemy_scene` export.
- **The level wires siblings.** The player does not know the HUD exists; the level connects the player's `health_changed` to the HUD label.
- **Order inside a death matters.** `ArenaEnemy._on_died()` calls `queue_free()` *before* emitting `enemy_died`. The first version of this example emitted first; the level's "are all enemies gone?" check then still counted the dying enemy as alive, and the second wave never came. With `queue_free()` first, `is_queued_for_deletion()` is already `true` when the listeners run.
- **The next wave is spawned with `call_deferred`**, because `_on_enemy_died` runs inside a chain of calls that started in a weapon's `_physics_process`; adding nodes there works, but deferring keeps the frame's logic simple: first everything about this hit, then the new wave.
- **Groups replace paths for targeting**: a weapon finds its targets wherever they are in the tree.

### Reusing it: a harder level by inheritance

Because everything a designer may want to tune is exported, a new level needs no code. This one *inherits* `arena.tscn`, changes the waves, and uses *Editable Children* on the player instance to lower the player's health:

```ini
; file: arena/levels/arena_hard.tscn
[gd_scene format=3]

[ext_resource type="PackedScene" path="res://levels/arena.tscn" id="1_base"]

[node name="Arena" instance=ExtResource("1_base")]
waves = Array[int]([4, 6])
spawn_distance = 80.0

[node name="Health" parent="Player" index="0"]
max_health = 6

[editable path="Player"]
```

```console
$ cd arena
$ godot --headless --no-header --fixed-fps 60 res://levels/arena_hard.tscn
[ 0.00 s] wave 1: 4 enemies
[ 0.35 s] player hits W1E3 for 3 (3 left)
[ 0.77 s] player hits W1E3 for 3 (0 left)
[ 0.77 s] W1E3 died, +10 -> Score: 10
[ 1.13 s] player hurt -> HP 4/6
[ 1.13 s] player hurt -> HP 2/6
[ 1.13 s] player hurt -> HP 0/6
[ 1.13 s] game over: the player died. Score: 10, waves reached: 1
```

The inherited level stores only its differences: two exported values on the root, and one property of a node inside the player instance (`[editable path="Player"]` plus the `Health` override). Four enemies arriving at once from closer range overwhelm a player with 6 HP; the three hits land in the same physics tick, and `player_died` ends the game through the same `_finish()` path. From here, a real game adds sprites, `Area2D` hit boxes instead of distance checks ([guide 06](06-physics.md)), a pause menu (section [10](#10-process-modes-and-pausing)), a title scene and scene changes (section [19](#19-the-scenetree-api)), and saving ([guide 04](04-resources-data-and-saving.md)); none of it requires changing the components.

---

## 25. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Using children or exported values in `_init()` | `null` children, default values instead of the scene's values | Move the code to `_ready()` (or `_enter_tree()`) |
| `_init()` with required parameters in a scene script | The scene fails to instantiate | Give every parameter a default, and pass data with a `setup()` method or exported properties |
| Overriding `_ready()` in a subclass without `super()` | The base class setup silently does not run | Call `super()`, or put base setup in `_notification(NOTIFICATION_READY)` |
| Expecting `_ready()` again after re-adding a node | Setup code does not run after `remove_child` + `add_child` / `reparent` | Call `request_ready()` before adding it back, or use `_enter_tree()` |
| `class_name` not found in a fresh checkout run headless | `Parse Error: Identifier "Hero" not declared in the current scope.` | Run `godot --headless --import` once (or open the project in the editor) to build the global class cache |
| Typo in a name passed to `set()`, `call_group()` or `has_method()` | Nothing happens, no error | Use typed access and method callables (`node.method`), `StringName` constants, `has_method` checks in tools |
| `Object` subclass never freed; `RefCounted` cycle | `ObjectDB instances were leaked at exit`; memory grows | `free()` plain objects; break cycles with `WeakRef` or IDs; prefer `RefCounted`/`Resource` for data |
| Calling `free()` on a `RefCounted` | `Can't free a RefCounted object.` | Drop references (`= null`) instead |
| `free()` on a node that is busy (emitting, processing, in a physics callback) | `Object is locked and can't be freed.` or a crash | Use `queue_free()` |
| Using a node after it was freed | `Invalid access ... on a base object of type 'previously freed'` | Check `is_instance_valid()`, clear references on `tree_exiting`, or store instance IDs |
| `remove_child()` without freeing | Orphans; `Node.print_orphan_nodes()` lists them; orphan monitor grows | `queue_free()` the node or add it elsewhere |
| Adding a child to a parent that is setting up its children | `Parent node is busy setting up children, add_child() failed.` | `add_child.call_deferred(node)` |
| Node built in code and saved without `owner` | The saved `.tscn` lacks those nodes | Set `owner` on every node to the root you pack |
| Shared resource modified at run time | Changing one instance's shape/material changes all instances | Enable *Local to Scene* or `duplicate()` the resource |
| `get_node()` with a path that breaks after a re-parent in the editor | `Node not found: "..."` | Use `%UniqueName`, exported node references, or signals |
| `$` lookups in `_process` | Slower code | Cache in `@onready var` |
| `find_child()` does not find a node created in code or inside an instance | Returns `null` | Pass `owned = false` |
| Code after `change_scene_to_file()` uses the tree | `get_tree()` returns `null`: the old scene was already removed | Make the change the last statement; continue in the new scene's `_ready` or after `await get_tree().scene_changed` in an autoload |
| `quit()` treated as immediate | Code after it still runs, events fire twice | Return right after `quit()`; guard with a `finished` flag |
| Listeners that change state during an emission | Events observed out of order (nested emission) | Connect with `CONNECT_DEFERRED`, or emit with `signal.emit.call_deferred(...)` |
| Connecting the same callable twice | `Signal '...' is already connected to given callable` | Check `is_connected()` or use `CONNECT_REFERENCE_COUNTED` |
| Disconnecting a lambda with a new lambda | The connection stays | Store the callable in a variable and disconnect that |
| A lambda that does not use `self` outlives its node | It keeps being called after the node was freed | Disconnect it in `_exit_tree`, or connect a method |
| Listener with a different parameter count | `Error calling from signal ... Method expected 1 argument(s), but called with 2.` | Match the signature, or use `bind()` / `unbind()` |
| Child with `PROCESS_MODE_INHERIT` under an `ALWAYS` parent | Keeps running during pause | Set the branch to `PAUSABLE` explicitly |
| Gameplay logic in `_process` that should be physics | Behaviour changes with frame rate | Use `_physics_process`, multiply by `delta` |
| Relying on tree order for update order | Breaks when someone reorders nodes | Use `process_priority` / `process_physics_priority` |
| Touching other nodes from a sub-thread process group | `... only allowed from the main thread` errors | `call_deferred`, `call_deferred_thread_group`, `call_thread_safe` |
| Reading a node's children after each removal in a loop | Clearing thousands of children takes seconds | Snapshot with `get_children()` first or remove from the back (fast since 4.8); or free the parent |
| `class_name` equal to an autoload name | `Parse Error: Class "Settings" hides an autoload singleton.` | Rename one of them |
| Reaching into the current scene from an autoload's `_ready` | Nodes not ready yet | Connect to `scene_changed`, or let scenes register themselves |
| `ClassDB.can_instantiate("MyScriptClass")` (4.8) | Error `Cannot get class 'MyScriptClass'.` and `false` | Look script classes up in `ProjectSettings.get_global_class_list()` and `load(path).new()` |
| A coroutine resumes in a node that was removed from the tree | `Parameter "data.tree" is null.` | Check `is_inside_tree()` after `await` |

---

## 26. Cheat sheet

```gdscript
# --- Object -------------------------------------------------------------------
obj.set(&"hp", 5); obj.get(&"hp"); obj.call(&"heal", 3); obj.callv(&"heal", [3])
obj.has_method(&"heal"); obj.has_signal(&"died"); obj.get_property_list()
obj.set_indexed(^"position:x", 10.0); obj.get_indexed(^"position:x")
obj.set_meta(&"key", "red"); obj.get_meta(&"key", default); obj.has_meta(&"key")
obj.get_instance_id(); instance_from_id(id); is_instance_valid(obj)
obj.free()                                  # Object / Node only, never RefCounted
var w: WeakRef = weakref(obj); w.get_ref()  # null once gone
func _get(p: StringName) -> Variant / _set(p, v) -> bool / _get_property_list() -> Array[Dictionary]
func _notification(what: int) -> void       # NOTIFICATION_PREDELETE, ...

# --- ClassDB --------------------------------------------------------------------
ClassDB.class_exists(c); ClassDB.is_class_exposed(c)  # (4.8); ClassDB.can_instantiate(c)
ClassDB.instantiate(c); ClassDB.get_parent_class(c); ClassDB.is_parent_class(c, base)
ClassDB.class_get_property_list(c, true); ClassDB.class_has_method(c, m)
ProjectSettings.get_global_class_list()      # script classes (class_name)

# --- Life cycle (order) ---------------------------------------------------------
# _init (top-down, while instantiating) -> _enter_tree (top-down) -> _ready (bottom-up)
# -> _process/_physics_process -> _exit_tree (children first) -> PREDELETE
request_ready()                              # run _ready again on next entry
is_node_ready(); is_inside_tree()

# --- Processing -----------------------------------------------------------------
set_process(false); set_physics_process(false)
process_priority = -10; process_physics_priority = 10     # lower runs first
Engine.time_scale = 0.5; Engine.physics_ticks_per_second = 60
process_mode = PROCESS_MODE_ALWAYS   # INHERIT | PAUSABLE | WHEN_PAUSED | ALWAYS | DISABLED
get_tree().paused = true
process_thread_group = PROCESS_THREAD_GROUP_SUB_THREAD

# --- Scenes ---------------------------------------------------------------------
const SCENE := preload("res://enemy.tscn")
var e := SCENE.instantiate() as Enemy; e.setup(x); add_child(e)
var packed := PackedScene.new(); node.owner = root; packed.pack(root)
ResourceSaver.save(packed, "res://out.tscn")
(placeholder as InstancePlaceholder).create_instance(true)
SCENE.get_state()                             # SceneState: inspect the recipe

# --- Finding nodes --------------------------------------------------------------
$Child/Grandchild; %UniqueName; get_node(^"../Sibling"); get_node_or_null(p); has_node(p)
find_child("Gob*"); find_children("*", "Area2D", true, false); get_children(); get_child(-1)
get_parent(); find_parent("Le*"); get_path(); get_path_to(n); is_ancestor_of(n)
@onready var label: Label = %Score
@export var target: Node2D

# --- Changing the tree ----------------------------------------------------------
add_child(n, true); add_sibling(n); remove_child(n); n.reparent(p); move_child(n, 0)
add_child(n, false, Node.INTERNAL_MODE_BACK); n.replace_by(other); n.duplicate()
add_child.call_deferred(n)
for c in get_children(): c.queue_free()

# --- Groups ---------------------------------------------------------------------
add_to_group(&"enemies", true); remove_from_group(&"enemies"); is_in_group(&"enemies")
get_tree().get_nodes_in_group(&"enemies"); get_tree().get_first_node_in_group(&"player")
get_tree().call_group(&"enemies", &"on_alarm", arg)
get_tree().call_group_flags(SceneTree.GROUP_CALL_DEFERRED, &"enemies", &"on_alarm")
get_tree().set_group(&"enemies", &"visible", false); get_tree().notify_group(g, what)

# --- Signals --------------------------------------------------------------------
signal health_changed(value: int, max_value: int)
health_changed.emit(hp, max_hp)
x.health_changed.connect(_on_health_changed)
x.died.connect(_on_died, CONNECT_ONE_SHOT | CONNECT_DEFERRED)
button.pressed.connect(_on_level.bind(3)); area.body_entered.connect(queue_free.unbind(1))
x.died.disconnect(_on_died); x.died.is_connected(_on_died); x.died.get_connections()
await x.died
set_block_signals(true)

# --- SceneTree ------------------------------------------------------------------
get_tree().change_scene_to_file("res://level.tscn")   # old scene leaves the tree NOW
get_tree().change_scene_to_packed(packed); get_tree().change_scene_to_node(node)
get_tree().reload_current_scene(); get_tree().current_scene
await get_tree().create_timer(1.0).timeout
await get_tree().process_frame; await get_tree().physics_frame
get_tree().quit(exit_code)
call_deferred(&"m"); method.call_deferred(args); set_deferred(&"prop", v)
queue_free(); is_queued_for_deletion(); Node.print_orphan_nodes()
```

`project.godot` fragments:

```ini
[application]
run/main_scene="res://main.tscn"
config/auto_accept_quit=true

[autoload]
Events="*res://autoload/events.gd"

[global_group]
enemies="Everything that hurts the player"

[physics]
common/physics_ticks_per_second=60
```

Command line used in this guide:

```text
godot --headless --no-header                         run the project's main scene
godot --headless --no-header res://other.tscn        run another scene
godot --headless --no-header --script tool.gd        run a SceneTree/MainLoop script
godot --headless --no-header --quiet --import        build .godot/ (global classes, imports)
godot ... --fixed-fps 60                             deterministic frame time
godot ... --quit-after 2                             stop after N frames
godot ... --verbose                                  details, e.g. leaked instances at exit
```

---

## 27. Official references

- Scenes and nodes: https://docs.godotengine.org/en/stable/getting_started/step_by_step/nodes_and_scenes.html
- Scene tree: https://docs.godotengine.org/en/stable/tutorials/scripting/scene_tree.html
- Nodes and scene instances: https://docs.godotengine.org/en/stable/tutorials/scripting/nodes_and_scene_instances.html
- Overridable functions (life cycle): https://docs.godotengine.org/en/stable/tutorials/scripting/overridable_functions.html
- Idle and physics processing: https://docs.godotengine.org/en/stable/tutorials/scripting/idle_and_physics_processing.html
- Godot notifications: https://docs.godotengine.org/en/stable/tutorials/best_practices/godot_notifications.html
- Pausing games and process mode: https://docs.godotengine.org/en/stable/tutorials/scripting/pausing_games.html
- Groups: https://docs.godotengine.org/en/stable/tutorials/scripting/groups.html
- Using signals: https://docs.godotengine.org/en/stable/getting_started/step_by_step/signals.html
- Scene unique nodes: https://docs.godotengine.org/en/stable/tutorials/scripting/scene_unique_nodes.html
- Singletons (autoload): https://docs.godotengine.org/en/stable/tutorials/scripting/singletons_autoload.html
- Change scenes manually: https://docs.godotengine.org/en/stable/tutorials/scripting/change_scenes_manually.html
- Instancing with signals: https://docs.godotengine.org/en/stable/tutorials/scripting/instancing_with_signals.html
- Object class (memory, notifications): https://docs.godotengine.org/en/stable/engine_details/architecture/object_class.html
- TSCN file format: https://docs.godotengine.org/en/stable/engine_details/file_formats/tscn.html
- Best practices: scene organization, autoloads versus regular nodes, scenes versus scripts, "when and how to avoid using nodes for everything": https://docs.godotengine.org/en/stable/tutorials/best_practices/index.html
- Thread-safe APIs and process thread groups: https://docs.godotengine.org/en/stable/tutorials/performance/thread_safe_apis.html
- Class reference: [Object](https://docs.godotengine.org/en/stable/classes/class_object.html), [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html), [Node](https://docs.godotengine.org/en/stable/classes/class_node.html), [SceneTree](https://docs.godotengine.org/en/stable/classes/class_scenetree.html), [ClassDB](https://docs.godotengine.org/en/stable/classes/class_classdb.html), [PackedScene](https://docs.godotengine.org/en/stable/classes/class_packedscene.html), [SceneState](https://docs.godotengine.org/en/stable/classes/class_scenestate.html), [InstancePlaceholder](https://docs.godotengine.org/en/stable/classes/class_instanceplaceholder.html), [Signal](https://docs.godotengine.org/en/stable/classes/class_signal.html), [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html), [MainLoop](https://docs.godotengine.org/en/stable/classes/class_mainloop.html), [Engine](https://docs.godotengine.org/en/stable/classes/class_engine.html)
- Godot 4.8 release notes: https://godotengine.org/releases/4.8/ ; the child-removal speed-up: https://github.com/godotengine/godot/pull/120942
