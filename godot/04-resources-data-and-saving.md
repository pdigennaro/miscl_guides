# Resources, data and saving

This guide is about data in Godot: the data you author in the editor and ship with the game, and the data the game writes at run time. The first half is about **resources**, Godot's unit of data: what a `Resource` is and how the engine caches and shares it, how to write your own resource types, the `.tres`, `.tscn`, `.res` and `.scn` file formats line by line, UIDs, `ResourceLoader` and `ResourceSaver`, loading in the background, sharing and duplicating resources, and the import system that turns PNG, WAV and glTF files into resources. The second half is about **files**: `FileAccess` and `DirAccess`, the `res://` and `user://` file systems, `ConfigFile`, JSON, Godot's own binary serialization, base64, hashing and encryption, custom project settings, and then a complete save-game system with slots, versions, migrations, atomic writes and autosave, and a settings system for audio, video and key bindings.

Nodes, scenes and the scene tree (what a `PackedScene` *does* when you instantiate it) are in [guide 02](02-nodes-scenes-and-scene-tree.md). The GDScript language itself (`class_name`, `@export` annotations, typed arrays) is in [guide 03](03-gdscript.md); this guide uses those features and explains only what is specific to resources. Texture compression, materials and texture streaming in 3D are in [guide 07](07-3d-and-rendering.md). Writing editor plugins, including import plugins, is in [guide 13](13-csharp-gdextension-and-editor-plugins.md). Exporting and PCK files are in [guide 14](14-export-debugging-performance-and-testing.md). Threads in general are in [guide 12](12-networking-multiplayer-and-threads.md).

> **Every example was run.** Every file with a file marker on its first line (`# file:` for GDScript and shell scripts, `; file:` for `project.godot`, `.tscn`, `.tres` and `.cfg`) was written to disk, and every `console` block shows the real command and its real output, produced with Godot **4.8-stable** (`4.8.stable.official.6b1d9928d`) on x86-64 Linux. Most examples are small projects (one folder each) run headless: `godot --headless --no-header --path PROJECT --script TOOL.gd` runs a script that `extends SceneTree` inside a project, and `godot --headless --path PROJECT --import` first scans the project once, so that `class_name` types and imported assets exist (section 3 explains why). In outputs, `<any>` marks text that changes from machine to machine (paths, user names, random IDs), and a line `...` stands for lines left out.

Versions (December 2026): Godot 4.8-stable (10 December 2026). Where a feature is recent, the text says which 4.x version added it, for readers on older versions. **New in 4.8** marks the 4.8 changes: object values written one property per line in text files, `ResourceLoader.get_resource_type()`, the streamed texture importer, and the "preserve alpha test coverage" import option.

## Table of Contents

1. [Data in Godot at a glance](#1-data-in-godot-at-a-glance)
2. [What a resource is](#2-what-a-resource-is)
3. [Custom resources](#3-custom-resources)
4. [The text formats: `.tres` and `.tscn` line by line](#4-the-text-formats-tres-and-tscn-line-by-line)
5. [Binary formats and conversion](#5-binary-formats-and-conversion)
6. [UIDs](#6-uids)
7. [`ResourceSaver` in depth](#7-resourcesaver-in-depth)
8. [Sub-resources and external resources](#8-sub-resources-and-external-resources)
9. [Sharing, duplicating and `local_to_scene`](#9-sharing-duplicating-and-local_to_scene)
10. [The `changed` signal](#10-the-changed-signal)
11. [Loading: `preload`, `load` and `ResourceLoader`](#11-loading-preload-load-and-resourceloader)
12. [Background loading and loading screens](#12-background-loading-and-loading-screens)
13. [`ResourcePreloader`](#13-resourcepreloader)
14. [Custom resource formats](#14-custom-resource-formats)
15. [The import system](#15-the-import-system)
16. [`res://`, `user://` and the real file system](#16-res-user-and-the-real-file-system)
17. [`FileAccess`](#17-fileaccess)
18. [`DirAccess`](#18-diraccess)
19. [`ConfigFile`](#19-configfile)
20. [JSON](#20-json)
21. [Godot's own serialization: `var_to_str` and `var_to_bytes`](#21-godots-own-serialization-var_to_str-and-var_to_bytes)
22. [Bytes, base64, hashing and encryption](#22-bytes-base64-hashing-and-encryption)
23. [Custom project settings](#23-custom-project-settings)
24. [Designing a save system](#24-designing-a-save-system)
25. [A complete save-game system](#25-a-complete-save-game-system)
26. [Settings: audio, video and key bindings](#26-settings-audio-video-and-key-bindings)
27. [Common pitfalls](#27-common-pitfalls)
28. [Cheat sheet](#28-cheat-sheet)
29. [Official references](#29-official-references)

---

## 1. Data in Godot at a glance

Godot has two families of tools for data, and most confusion comes from mixing them up.

- **Resources** are objects that hold data and can be saved to a file and loaded back *as objects*: a texture, a material, a sound, a scene, an animation, or your own `ItemData`. The editor understands them: you edit them in the Inspector, drag them onto properties, and the engine loads them, caches them and shares them. Resources are how you author game content.
- **Plain files** are bytes and text that your code reads and writes: a settings file, a JSON save, a binary save, a log. You decide the format; the engine only gives you the tools (`FileAccess`, `ConfigFile`, `JSON`, `var_to_bytes` and others). Plain files are usually how you store what the *player* produces.

| You want to store… | Use | Where | Section |
|---|---|---|---|
| Game content authored in the editor (items, enemy stats, levels, dialogue) | custom `Resource` (`.tres`) | `res://` | [3](#3-custom-resources) |
| Scenes | `PackedScene` (`.tscn`) | `res://` | [4](#4-the-text-formats-tres-and-tscn-line-by-line) |
| Large generated data, faster loading | binary resources (`.res`, `.scn`) | `res://` | [5](#5-binary-formats-and-conversion) |
| Player settings (volume, resolution, key bindings) | `ConfigFile` (`.cfg`) | `user://` | [19](#19-configfile), [26](#26-settings-audio-video-and-key-bindings) |
| Save games | JSON, `var_to_bytes`, or `ConfigFile` (resources only with care) | `user://` | [24](#24-designing-a-save-system) |
| Data exchanged with web services or other tools | JSON | anywhere | [20](#20-json) |
| Your own file format (a level editor's output, a CSV table) | `FileAccess`, or a custom `ResourceFormatLoader` | anywhere | [17](#17-fileaccess), [14](#14-custom-resource-formats) |
| Settings the *developer* tunes (difficulty constants, feature switches) | custom project settings or a config resource | `project.godot` / `res://` | [23](#23-custom-project-settings) |

Two virtual file systems tie it together: **`res://`** is the project folder (read-only once the game is exported), and **`user://`** is a writable folder per game and per user. [Section 16](#16-res-user-and-the-real-file-system) shows where each one lives on every operating system.

## 2. What a resource is

`Resource` is a class. It inherits `RefCounted`, which inherits `Object`:

```
Object
└── RefCounted        (freed automatically when the last reference goes away)
    └── Resource      (adds: a path, a name, saving/loading, the "changed" signal, local_to_scene)
        ├── Texture2D, Mesh, Material, Shader, AudioStream, Font, Theme, StyleBox ...
        ├── PackedScene, Script (GDScript, CSharpScript), Animation, TileSet ...
        └── your own resources (scripts that "extends Resource")
```

Because it is a `RefCounted`, a resource lives as long as something holds a reference to it: a variable, a property of a node, an element of an array. When the last reference disappears, Godot frees it immediately; there is no garbage collector and no `free()` to call. A `Node`, by contrast, lives in the scene tree and you free it yourself with `queue_free()` ([guide 02](02-nodes-scenes-and-scene-tree.md)).

| | `Node` | `Resource` |
|---|---|---|
| What it is | something that *does* things in the running game | something that *holds* data |
| Memory | freed manually (`queue_free`), or with its parent | reference counted, freed automatically |
| Lives in | the scene tree | anywhere: properties, variables, arrays, the resource cache |
| Callbacks | `_ready`, `_process`, input, notifications | none (no `_process`); only `_init`, setters and signals |
| Shared? | a node has exactly one parent | one resource can be used by any number of nodes |
| Saved as | part of a scene (`.tscn`) | its own file (`.tres`, `.res`) or inside another file |

What a resource adds to `RefCounted`:

- **`resource_path`**: the file the resource was loaded from (`res://items/sword.tres`), or an empty string for a resource made in code. For a resource stored *inside* another file, the path has the form `res://level.tscn::StyleBoxFlat_x3k2p` (section 8).
- **`resource_name`**: an optional, human-readable name. The editor shows it in the Inspector and in resource pickers. It has no other meaning to the engine.
- **The resource cache**: `ResourceLoader` keeps a table from path to *loaded object*. Loading a path that is already in the table returns the same object instead of reading the file again.
- **Saving and loading** through `ResourceSaver` and `ResourceLoader`, with format plugins for text, binary and imported files.
- **`changed`**: a signal that the resource emits when its data changes (section 10).
- **`resource_local_to_scene`**: a switch that gives every instance of a scene its own copy (section 9).
- **`get_rid()`**: many built-in resources (textures, meshes, materials, shapes) are thin wrappers around data that lives in a *server* (`RenderingServer`, `PhysicsServer3D`, `AudioServer`). `get_rid()` returns the server-side handle, a `RID`. You only need it when you talk to servers directly.

### The resource cache, demonstrated

The cache is the most important thing to understand about resources, because it explains both why loading is cheap and why "changing one changes all". Here is a first project:

```ini
; file: res_basics/project.godot
config_version=5

[application]

config/name="G04 Resource Basics"
```

```gdscript
# file: res_basics/cache_demo.gd
extends SceneTree

func _init() -> void:
	DirAccess.make_dir_recursive_absolute("res://data")

	# 1. A resource made in code has no path.
	var made := Gradient.new()
	print("new resource path: '%s'" % made.resource_path)

	# 2. Saving writes a file, but does not give the object a path.
	var err := ResourceSaver.save(made, "res://data/fade.tres")
	print("save: %s, path still '%s'" % [error_string(err), made.resource_path])

	# 3. Loading the same path twice returns the SAME object.
	var a: Gradient = load("res://data/fade.tres")
	var b: Gradient = load("res://data/fade.tres")
	print("a == b: ", a == b, ", a == made: ", a == made)
	print("a.resource_path: ", a.resource_path)
	print("cached: ", ResourceLoader.has_cached("res://data/fade.tres"))
	print("references to a: ", a.get_reference_count())

	# 4. A change through one reference is visible through the other.
	a.set_color(0, Color.RED)
	print("b color 0: ", b.get_color(0))

	# 5. When the last reference goes away, the object is freed
	#    and the cache forgets it. The next load reads the file again.
	a = null
	b = null
	print("cached after release: ", ResourceLoader.has_cached("res://data/fade.tres"))
	var c: Gradient = load("res://data/fade.tres")
	print("reloaded color 0: ", c.get_color(0))

	# 6. Two objects cannot have the same path.
	var other := Gradient.new()
	other.resource_path = "res://data/fade.tres"
	print("other path: '%s'" % other.resource_path)

	# 7. take_over_path() forces it: the new object replaces the cached one.
	other.take_over_path("res://data/fade.tres")
	print("load() now returns other: ", load("res://data/fade.tres") == other)
	print("c lost its path: '%s'" % c.resource_path)
	quit()
```

```console
$ godot --headless --no-header --path res_basics --script cache_demo.gd
new resource path: ''
save: OK, path still ''
a == b: true, a == made: false
a.resource_path: res://data/fade.tres
cached: true
references to a: 2
b color 0: (1.0, 0.0, 0.0, 1.0)
cached after release: false
reloaded color 0: (0.0, 0.0, 0.0, 1.0)
ERROR: Another resource is loaded from path 'res://data/fade.tres' (possible cyclic resource inclusion).
   at: set_path (core/io/resource.cpp:104)
   GDScript backtrace (most recent call first):
       [0] _init (res://cache_demo.gd:37)
other path: ''
load() now returns other: true
c lost its path: ''
```

Read the output line by line:

- **Saving does not set the path.** `ResourceSaver.save()` writes the file; the object in memory stays path-less, so a later `load()` creates a *second* object (`a == made` is `false`). If you want the saved object to *be* the file, call `made.take_over_path("res://data/fade.tres")` after saving. (`ResourceSaver.FLAG_CHANGE_PATH` sounds like it does this, but in 4.8 the path is set only while saving and restored afterwards: section 7.)
- **Loading returns the cached object.** Both `load()` calls return the same `Gradient`. Two references, `a` and `b`, plus none from the cache: the cache does not hold a reference of its own, which is why the reference count is 2.
- **Release frees.** Setting `a` and `b` to `null` drops the count to 0, the gradient is freed, and the path leaves the cache. The next `load()` reads the file again, so the red color (never saved) is gone.
- **A path is unique.** Assigning a path that a live object already uses fails with an error (the hint "possible cyclic resource inclusion" in the message is misleading here: it is just a second object asking for a path that is taken); `take_over_path()` is the explicit way to steal it, and the old object loses its path.

The cache is per *path*, not per file content: two different paths to copies of the same file give two objects. And the cache only holds resources that are currently referenced; it is not a memory pool that keeps things around "just in case". If you want something to stay loaded between scenes, keep a reference (for example in an autoload, or with a `ResourcePreloader`, section 13).

### Built-in resource types

Most of what the editor's FileSystem dock shows is resources. Godot 4.8 has a few hundred resource classes; a script can count them:

```gdscript
# file: res_basics/count_types.gd
extends SceneTree

func _init() -> void:
	var all := ClassDB.get_inheriters_from_class("Resource")
	print("classes that inherit Resource: ", all.size())
	for base: String in ["Texture", "Material", "Mesh", "Shape3D", "AudioStream", "StyleBox", "InputEvent"]:
		print("  %-12s %3d subclasses" % [base, ClassDB.get_inheriters_from_class(base).size()])
	quit()
```

```console
$ godot --headless --no-header --path res_basics --script count_types.gd
classes that inherit Resource: 429
  Texture       44 subclasses
  Material      12 subclasses
  Mesh          16 subclasses
  Shape3D        9 subclasses
  AudioStream   10 subclasses
  StyleBox       4 subclasses
  InputEvent    16 subclasses
```

The ones you meet every day:

| Family | Classes | Typical file |
|---|---|---|
| Scenes and scripts | `PackedScene`, `GDScript`, `CSharpScript`, `Shader`, `ShaderInclude`, `VisualShader` | `.tscn`, `.gd`, `.cs`, `.gdshader` |
| Textures | `CompressedTexture2D` (an imported image), `ImageTexture`, `AtlasTexture`, `GradientTexture1D/2D`, `NoiseTexture2D`, `ViewportTexture`, `StreamedTexture2D` (new in 4.8), texture arrays and 3D textures | `.png` → imported, `.tres` |
| Materials | `StandardMaterial3D`, `ORMMaterial3D`, `ShaderMaterial`, `CanvasItemMaterial`, `ParticleProcessMaterial` | `.tres` |
| Meshes | `ArrayMesh`, `ImporterMesh`, primitive meshes (`BoxMesh`, `SphereMesh`...), `MeshLibrary`, `MultiMesh` | `.glb` → imported, `.res` |
| Physics | `Shape2D`/`Shape3D` subclasses, `PhysicsMaterial` | inside scenes |
| Audio | `AudioStreamWAV`, `AudioStreamOggVorbis`, `AudioStreamMP3`, `AudioStreamRandomizer`, `AudioBusLayout`, audio effects | `.wav`/`.ogg` → imported |
| Animation | `Animation`, `AnimationLibrary`, `AnimationNode*` (blend trees, state machines) | `.res`, `.tres` |
| UI | `Theme`, `StyleBoxFlat`/`StyleBoxTexture`, `FontFile`, `SystemFont`, `LabelSettings` | `.tres`, `.ttf` → imported |
| Worlds | `Environment`, `Sky`, `World3D`, `TileSet`, `NavigationMesh`, `NavigationPolygon` | `.tres` |
| Small data | `Curve`, `Curve2D/3D`, `Gradient`, `InputEvent*`, `Translation`, `JSON` | `.tres`, `.json` |

Even `InputEventKey` (a key press) and `JSON` (a parsed JSON document) are resources; that is why the input map can be saved in `project.godot` and why a `.json` file can be loaded with `load()` (section 20).

## 3. Custom resources

A custom resource is a script that `extends Resource`. Its `@export` properties are what gets saved, and the Inspector edits them like those of any built-in resource. This is the idiomatic way to author game data in Godot: item definitions, enemy stats, weapon tuning, dialogue lines, level metadata, configuration.

Why resources instead of JSON or a spreadsheet for authored content:

- **Typed and checked.** A property declared `@export var price: int` cannot hold a string. A typo in a property name is an error in the editor, not a silent bug at run time.
- **Edited in the Inspector**, with ranges, enums, color pickers, file pickers and drag-and-drop of textures and sounds.
- **References are real references.** An item's `icon` is a `Texture2D`, not a path string you have to load. Moving the PNG in the FileSystem dock updates every reference (UIDs, section 6).
- **Behavior lives with data.** A resource script can have methods (`get_sell_price()`), signals and setters.
- **Loaded, cached and shared by the engine** like any other asset, including in the background.

### `class_name`, `@export` and the global class cache

Here is an item system: a base `Item`, a `Weapon` subclass, and an `ItemDatabase` that holds a list of items.

```ini
; file: items/project.godot
config_version=5

[application]

config/name="G04 Items"
```

```gdscript
# file: items/item.gd
## One kind of item. Every potion in the game shares the same Item resource;
## the inventory stores how many the player has, not copies of this object.
class_name Item
extends Resource

enum Rarity { COMMON, RARE, EPIC }

@export var id: StringName
@export var display_name: String = ""
@export_multiline var description: String = ""
@export var icon: Texture2D
@export var rarity: Rarity = Rarity.COMMON
@export_range(0, 9999, 1, "suffix:gold") var price: int = 0
@export var stackable: bool = true
@export_range(1, 999) var max_stack: int = 99
@export var tags: Array[StringName] = []

## Saved, but not shown in the Inspector (added in Godot 4.3).
@export_storage var times_balanced: int = 0

## Not exported: never saved. Use for caches and run-time state.
var _sell_cache: int = -1


func get_sell_price() -> int:
	if _sell_cache < 0:
		var factor: float = [0.5, 0.6, 0.75][rarity]
		_sell_cache = int(price * factor)
	return _sell_cache


func _to_string() -> String:
	return "%s(%s, %d gold)" % [display_name, Rarity.keys()[rarity].to_lower(), price]
```

```gdscript
# file: items/weapon.gd
class_name Weapon
extends Item

@export var damage: int = 1
@export_range(0.1, 5.0, 0.05, "suffix:s") var cooldown: float = 0.5


func dps() -> float:
	return damage / cooldown
```

```gdscript
# file: items/item_database.gd
## A list of every item, with a lookup by id.
class_name ItemDatabase
extends Resource

@export var items: Array[Item] = []:
	set(value):
		items = value
		_index.clear()

var _index: Dictionary[StringName, Item] = {}


func find(item_id: StringName) -> Item:
	if _index.is_empty():
		for item: Item in items:
			_index[item.id] = item
	return _index.get(item_id)
```

`class_name Item` registers `Item` as a **global class**: you can write `Item.new()`, use `Item` as a type, and pick "Item" in the editor's *Create New Resource* dialog (FileSystem dock → right-click → *Create New → Resource...*). The editor records all global classes in `.godot/global_script_class_cache.cfg`. That file is created when the editor scans the project. In a fresh checkout that has never been opened in the editor, the cache does not exist yet, and a script that uses `Item` fails to parse. That is why every project in this guide that uses `class_name` is scanned once with `--import` first (in CI you do the same):

```console
$ { godot --headless --path items --import; } >/dev/null 2>&1
$ ls items/.godot
editor
global_script_class_cache.cfg
imported
uid_cache.bin
```

The `.godot/` folder is a cache: never commit it to version control, and you can delete it at any time (the editor rebuilds it).

Two remarks on that command. `--import` prints a progress log, which we throw away. And in 4.8.0 on Linux, `--import` sometimes aborts *while shutting down*, after the scan is finished and saved (the log ends with `ERROR: Parameter "singleton" is null. at: is_cmdline_mode`); the result is complete, so the crash is harmless. Grouping the command with `{ ...; }` sends the shell's "Aborted (core dumped)" notice to `/dev/null` as well, which keeps the outputs in this guide clean.

### Writing `.tres` files by hand

The editor writes `.tres` files for you when you save a resource (Inspector → the save icon → *Save As...*). They are plain text, so you can also write them by hand, generate them from a spreadsheet with a script, and review them in diffs. Section 4 explains the format in detail; here are three items:

```ini
; file: items/data/potion.tres
[gd_resource type="Resource" script_class="Item" format=3]

[ext_resource type="Script" path="res://item.gd" id="1_item"]

[resource]
script = ExtResource("1_item")
id = &"potion"
display_name = "Healing Potion"
description = "Restores 25 HP."
price = 40
tags = Array[StringName]([&"consumable", &"healing"])
```

```ini
; file: items/data/sword.tres
[gd_resource type="Resource" script_class="Weapon" format=3]

[ext_resource type="Script" path="res://weapon.gd" id="1_weapon"]

[sub_resource type="Gradient" id="Gradient_blade"]
colors = PackedColorArray(0.6, 0.6, 0.7, 1, 1, 1, 1, 1)

[sub_resource type="GradientTexture2D" id="GradientTexture2D_icon"]
gradient = SubResource("Gradient_blade")
width = 32
height = 32

[resource]
script = ExtResource("1_weapon")
id = &"sword"
display_name = "Iron Sword"
icon = SubResource("GradientTexture2D_icon")
rarity = 1
price = 150
stackable = false
max_stack = 1
damage = 12
cooldown = 0.6
```

```ini
; file: items/data/items.tres
[gd_resource type="Resource" script_class="ItemDatabase" format=3]

[ext_resource type="Script" path="res://item_database.gd" id="1_db"]
[ext_resource type="Script" path="res://item.gd" id="2_item"]
[ext_resource type="Resource" path="res://data/potion.tres" id="3_potion"]
[ext_resource type="Resource" path="res://data/sword.tres" id="4_sword"]

[sub_resource type="Resource" id="Resource_gem"]
script = ExtResource("2_item")
id = &"gem"
display_name = "Ruby"
rarity = 2
price = 500
max_stack = 10

[resource]
script = ExtResource("1_db")
items = Array[ExtResource("2_item")]([ExtResource("3_potion"), ExtResource("4_sword"), SubResource("Resource_gem")])
```

The sword's icon is a `GradientTexture2D` generated by the engine, so this example needs no image file. The ruby lives *inside* `items.tres` (a sub-resource) instead of in its own file; section 8 explains the difference.

```gdscript
# file: items/list_items.gd
extends SceneTree

func _init() -> void:
	var db: ItemDatabase = load("res://data/items.tres")
	for item: Item in db.items:
		print(item, " sells for ", item.get_sell_price(), " | tags: ", item.tags)

	var sword := db.find(&"sword") as Weapon
	print("sword is a Weapon: ", sword is Weapon, ", dps: %.1f" % sword.dps())
	print("sword icon: ", sword.icon.get_class(), " ", sword.icon.get_size())
	print("unknown id: ", db.find(&"banana"))

	# The database and the potion file are the same objects load() returns.
	var potion: Item = load("res://data/potion.tres")
	print("db potion is the cached potion: ", db.items[0] == potion)
	print("ruby path: ", db.items[2].resource_path)
	quit()
```

```console
$ godot --headless --no-header --path items --script list_items.gd
Healing Potion(common, 40 gold) sells for 20 | tags: [&"consumable", &"healing"]
Iron Sword(rare, 150 gold) sells for 90 | tags: []
Ruby(epic, 500 gold) sells for 375 | tags: []
sword is a Weapon: true, dps: 20.0
sword icon: GradientTexture2D (32.0, 32.0)
unknown id: <null>
db potion is the cached potion: true
ruby path: res://data/items.tres::Resource_gem
```

Notes on the output:

- `db.items[0] == potion` is `true`: loading `items.tres` loaded `potion.tres` as a dependency and put it in the cache, so a later `load()` of the potion returns the same object.
- The ruby's path is `res://data/items.tres::Resource_gem`: the file that contains it, `::`, and its ID inside that file.
- `Rarity` is saved as an integer (`rarity = 1`), not as a name. Reordering an enum's values silently changes the meaning of every saved file. Add new values at the end, or give them explicit numbers (`enum Rarity { COMMON = 0, RARE = 1, EPIC = 2 }`).

### Saving custom resources from code

`ResourceSaver.save()` writes any resource, including custom ones. Only **exported** properties (and `@export_storage` ones) are written, and only when they differ from the default value:

```gdscript
# file: items/make_item.gd
extends SceneTree

func _init() -> void:
	var shield := Item.new()
	shield.id = &"shield"
	shield.display_name = "Wooden Shield"
	shield.price = 60
	shield.times_balanced = 3        # @export_storage: saved
	shield._sell_cache = 999         # not exported: not saved
	var err := ResourceSaver.save(shield, "res://data/shield.tres")
	print("save: ", error_string(err))
	print(FileAccess.get_file_as_string("res://data/shield.tres"))
	quit()
```

```console
$ godot --headless --no-header --path items --script make_item.gd
save: OK
[gd_resource type="Resource" script_class="Item" format=3]

[ext_resource type="Script" path="res://item.gd" id="1_kksb7"]

[resource]
script = ExtResource("1_kksb7")
id = &"shield"
display_name = "Wooden Shield"
price = 60
times_balanced = 3
```

`description`, `rarity`, `stackable` and the others are missing from the file because they still have their default values. When the file is loaded, the script creates the object with its defaults and then sets only the listed properties. One consequence: **changing a default in the script changes every saved resource that relies on it**. That is usually what you want for authored data (fix the default once), and usually *not* what you want for save games (section 24).

The ext_resource ID (`1_xxxxx`) is generated by the saver from a hash; the value differs from file to file and is not meaningful. Any unique string works, which is why the hand-written files above use readable IDs such as `"1_item"`.

### `_init()` must work without arguments

The loader creates a resource by calling `new()` with **no arguments** and then sets its properties. If `_init()` has required parameters, loading cannot construct the object:

```gdscript
# file: items/bad_item.gd
class_name BadItem
extends Resource

@export var id: StringName

func _init(p_id: StringName) -> void:   # required argument: breaks loading
	id = p_id
```

```ini
; file: items/data/bad.tres
[gd_resource type="Resource" script_class="BadItem" format=3]

[ext_resource type="Script" path="res://bad_item.gd" id="1_bad"]

[resource]
script = ExtResource("1_bad")
id = &"broken"
```

```gdscript
# file: items/load_bad.gd
extends SceneTree

func _init() -> void:
	var res: Resource = load("res://data/bad.tres")
	print("loaded: ", res != null, ", has script: ", res.get_script() != null)
	print("id: ", res.get(&"id"))
	quit()
```

```console
$ { godot --headless --path items --import; } >/dev/null 2>&1
$ godot --headless --no-header --path items --script load_bad.gd
ERROR: Error constructing a GDScriptInstance: 'Resource(bad_item.gd)::_init': Method expected 1 argument(s), but called with 0
   at: _create_instance (modules/gdscript/gdscript.cpp:195)
   GDScript backtrace (most recent call first):
       [0] _init (res://load_bad.gd:5)
loaded: true, has script: false
id: <null>
```

The load does not fail outright: it prints an error, and you get a `Resource` *without its script*, so every custom property is gone. Give every parameter a default (`func _init(p_id: StringName = &"") -> void:`) and the problem disappears. (We ran `--import` again because `bad_item.gd` adds a new global class.)

### Data-driven design with resources

Custom resources scale from a few tuning values to a whole content pipeline. Common patterns:

- **Definitions vs. instances.** An `Item` resource is the *definition* of an item, shared by every copy in the game. An inventory slot stores a reference to the definition plus per-instance state (count, durability) in a small class or dictionary. Do not duplicate a definition per instance just to store a count.
- **Stats blocks.** An `EnemyStats` resource (`max_hp`, `speed`, `damage`, a `Curve` for scaling with level) assigned to an exported property of the enemy scene. Designers make `goblin_stats.tres`, `orc_stats.tres` and drag them in. Remember that shared resources are shared: per-enemy *current* HP must not live in the shared stats (section 9).
- **Configuration objects.** A `DifficultyConfig` resource with `@export_group("Combat")` and friends, swapped by loading `easy.tres` or `hard.tres`.
- **Strategy objects.** Resources can have methods and be subclassed: an `AttackPattern` base resource with `func pick_target(...)`, and `NearestTarget`/`WeakestTarget` subclasses. A node exports `@export var pattern: AttackPattern` and the designer picks a behavior in the Inspector.
- **Databases.** Either one resource with an array (as above), or a folder of `.tres` files scanned at start-up with `ResourceLoader.list_directory()` (section 11).

What resources are *not* good for: player save data that must be safe to load from untrusted sources (section 24), and very large tables that a spreadsheet tool should own (export them to CSV or JSON, or generate `.tres` from them with a script).

## 4. The text formats: `.tres` and `.tscn` line by line

`.tres` (text resource) and `.tscn` (text scene) are the same format with a different first line. A `.tscn` file is a saved `PackedScene` resource, written in a scene-friendly layout. Both are designed to be readable, diff-friendly and mergeable in version control, which is why they are the default in the editor.

### A scene built in code and saved

The quickest way to learn the format is to build a scene in code, save it and read the result. This project has a small `player.tscn`, written by hand, and a tool script that builds a level around it:

```ini
; file: formats/project.godot
config_version=5

[application]

config/name="G04 Formats"
```

```gdscript
# file: formats/level.gd
extends Node2D

func _on_start_pressed() -> void:
	print("start pressed in ", name)
```

```ini
; file: formats/player.tscn
[gd_scene format=3]

[sub_resource type="CircleShape2D" id="CircleShape2D_body"]
radius = 12.0

[node name="Player" type="CharacterBody2D"]

[node name="Shape" type="CollisionShape2D" parent="."]
shape = SubResource("CircleShape2D_body")
```

```gdscript
# file: formats/build_scene.gd
extends SceneTree

func _init() -> void:
	var level := Node2D.new()
	level.name = "Level"
	level.set_script(load("res://level.gd"))

	# An instance of another scene.
	var player: Node = load("res://player.tscn").instantiate()
	player.position = Vector2(64, 32)
	_add(level, player)

	# A node with a resource made in code (becomes a sub_resource).
	var sprite := Sprite2D.new()
	sprite.name = "Sign"
	var mat := CanvasItemMaterial.new()
	mat.blend_mode = CanvasItemMaterial.BLEND_MODE_ADD
	sprite.material = mat
	sprite.modulate = Color(1, 0.5, 0.5)
	sprite.set_meta(&"note", "read me")
	sprite.add_to_group(&"interactive", true)   # true = persistent: saved
	_add(level, sprite)

	# A button whose signal is connected to the level script.
	var button := Button.new()
	button.name = "Start"
	button.text = "Start"
	_add(level, button)
	button.pressed.connect(level._on_start_pressed, CONNECT_PERSIST)

	# A child WITHOUT an owner: it is not saved.
	var forgotten := Node.new()
	forgotten.name = "Forgotten"
	level.add_child(forgotten)

	var packed := PackedScene.new()
	print("pack: ", error_string(packed.pack(level)))
	print("save: ", error_string(ResourceSaver.save(packed, "res://level.tscn")))
	level.free()
	print(FileAccess.get_file_as_string("res://level.tscn"))

	# Load it back and use it.
	var copy: Node = load("res://level.tscn").instantiate()
	print("children: ", copy.get_children().map(func(n: Node) -> String: return n.name))
	print("player at ", copy.get_node("Player").position)
	print("groups of Sign: ", copy.get_node("Sign").get_groups())
	copy.get_node("Start").pressed.emit()
	copy.free()
	quit()


## Adds a child and makes the scene root its owner, so that pack() saves it.
func _add(root: Node, child: Node) -> void:
	root.add_child(child)
	child.owner = root
```

```console
$ godot --headless --no-header --path formats --script build_scene.gd
pack: OK
save: OK
[gd_scene format=3]

[ext_resource type="Script" path="res://level.gd" id="1_vonw3"]
[ext_resource type="PackedScene" path="res://player.tscn" id="2_oi3di"]

[sub_resource type="CanvasItemMaterial" id="CanvasItemMaterial_0b4ue"]
blend_mode = 1

[node name="Level" type="Node2D" unique_id=<any>]
script = ExtResource("1_vonw3")

[node name="Player" type="CharacterBody2D" parent="." unique_id=<any> instance=ExtResource("2_oi3di")]
position = Vector2(64, 32)

[node name="Sign" type="Sprite2D" parent="." unique_id=<any> groups=["interactive"]]
modulate = Color(1, 0.5, 0.5, 1)
material = SubResource("CanvasItemMaterial_0b4ue")
metadata/note = "read me"

[node name="Start" type="Button" parent="." unique_id=<any>]
text = "Start"

[connection signal="pressed" from="Start" to="." method="_on_start_pressed"]

children: ["Player", "Sign", "Start"]
player at (64.0, 32.0)
groups of Sign: [&"interactive"]
start pressed in Level
```

Line by line:

- **`[gd_scene format=3]`** opens a scene; a resource file opens with `[gd_resource type="..." format=3]`. `format=3` is the Godot 4 format version (Godot 3 wrote `format=2`). Files saved by the editor also carry `uid="uid://..."` (section 6). Files saved before Godot 4.6 also have `load_steps=N`, the number of resources to load, used for progress bars; it is deprecated and ignored, so you can delete it.
- **`[ext_resource type="..." path="..." id="..."]`** declares a dependency on another file: here the level script and the player scene. `id` is the name this file uses for it (`ExtResource("1_xxxxx")`); editor-saved files add `uid=`. The loader loads every external resource first, through the cache.
- **`[sub_resource type="..." id="..."]`** is a resource stored *inside* this file, followed by its non-default properties. The `CanvasItemMaterial` made in code became `CanvasItemMaterial_xxxxx`. Sub-resources must appear before they are used, so the saver writes them in dependency order.
- **`[node name="Level" type="Node2D"]`** is the root: no `parent`. Its properties follow (`script = ExtResource(...)`).
- **`unique_id=…`** (added in Godot 4.6) is a random number that identifies the node even if it is renamed or moved. The editor uses it to keep inherited and instanced scenes in sync. It is optional, and older files do not have it.
- **`[node name="Player" ... instance=ExtResource(...)]`** is an *instance* of another scene. The `type` written next to it is only informative: the real type comes from `player.tscn` (files written by older versions, and many hand-written ones, leave it out). Only the properties you changed on the instance are stored (`position`). The instance's children (`Shape`) are not repeated: they come from `player.tscn` every time it loads, so a change to the player scene reaches every level.
- **`parent="."`** is a path relative to the root; a grandchild would have `parent="Sign"` or `parent="Sign/Inner"`.
- **`groups=["interactive"]`** appears because the group was added with `persistent = true`. Groups added at run time without that flag are not saved.
- **`metadata/note = "read me"`** is node metadata (`set_meta`).
- **`[connection signal="pressed" from="Start" to="." method="_on_start_pressed"]`** stores a signal connection. Only connections made with `CONNECT_PERSIST` (the editor's *Node → Signals* dock does that for you) are saved. Optional attributes are `flags=` (one-shot, deferred...), `binds=` and `unbinds=`.
- **`Forgotten` is missing.** `pack()` saves only nodes whose `owner` is the root (or an instanced scene that is owned). Nodes added in code without `owner = root` are left out silently: the most common surprise when building scenes in code.

Other lines you will meet in editor-saved scenes:

| Line | Meaning |
|---|---|
| `[node name="X" parent="." index="0"]` | position among siblings when it differs from file order (in inherited scenes) |
| `[node name="Enemy" parent="." instance_placeholder="res://enemy.tscn"]` | an `InstancePlaceholder`: the scene is instanced later, on demand ("Load As Placeholder") |
| `[editable path="Player"]` | "Editable Children" is on for that instance: changes to its inner nodes are saved in this file |
| `[gd_scene ... ]` then `[node name="Boss" instance=ExtResource("1")]` | an *inherited scene*: the root itself is an instance of the base scene |
| `owner="..."` | rare; owner different from the root |

### Values: Godot's text syntax for `Variant`

Every property value uses the same syntax as `var_to_str()` (section 21) and `ConfigFile`. It looks like GDScript constructors, and it can express every built-in type:

| Type | Example in a file |
|---|---|
| `bool`, `int`, `float`, `String` | `true`, `42`, `0.5`, `"text with \"quotes\""` |
| `StringName`, `NodePath` | `&"idle"`, `NodePath("../Player:position")` |
| vectors, rects, colors | `Vector2(1, 2)`, `Vector3i(0, 1, 0)`, `Rect2(0, 0, 32, 32)`, `Color(1, 0, 0, 1)` |
| transforms | `Transform2D(1, 0, 0, 1, 64, 32)`, `Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 0, 0)` |
| packed arrays | `PackedFloat32Array(0, 0.5, 1)`, `PackedStringArray("a", "b")`, `PackedColorArray(...)` |
| untyped and typed arrays | `[1, "two"]`, `Array[int]([1, 2])`, `Array[ExtResource("2_item")]([...])` |
| dictionaries | `{"a": 1}`, `Dictionary[String, int]({"hp": 5})` |
| resources | `ExtResource("id")`, `SubResource("id")`, `null` |
| plain objects | `Object(InputEventKey, "keycode": 32, ...)` (only in `project.godot`, `ConfigFile` and `var_to_str`) |

### New in 4.8: `Object(...)` values are written one property per line

Some files store objects that are not saved as separate resources: the input map in `project.godot` is the familiar case, and `ConfigFile` values that hold an `InputEvent` are another. Godot 4.7 wrote such an `Object(...)` value on one very long line, which made diffs of `project.godot` unreadable when you changed a key binding. Godot 4.8 writes one property per line:

```gdscript
# file: formats/input_map_format.gd
extends SceneTree

func _init() -> void:
	var jump := InputEventKey.new()
	jump.physical_keycode = KEY_SPACE
	ProjectSettings.set_setting("input/jump", {"deadzone": 0.2, "events": [jump]})
	ProjectSettings.save_custom("res://saved_project.godot")
	var text := FileAccess.get_file_as_string("res://saved_project.godot")
	print(text.substr(text.find("[input]")))
	quit()
```

```console
$ godot --headless --no-header --path formats --script input_map_format.gd
[input]

jump={
"deadzone": 0.2,
"events": [Object(InputEventKey,
"resource_local_to_scene": false,
"resource_name": "",
"device": 16,
"window_id": 0,
"alt_pressed": false,
"shift_pressed": false,
"ctrl_pressed": false,
"meta_pressed": false,
"pressed": false,
"keycode": 0,
"physical_keycode": 32,
"key_label": 0,
"unicode": 0,
"location": 0,
"echo": false,
"script": null
)]
}
```

Godot 4.7 wrote the same action as `"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,...,"script":null)` on a single line. Both forms load in both versions; only the writer changed, so the first time you save `project.godot` with 4.8, the input section is rewritten once. `var_to_str()` (section 21) still writes an object on one line.

### Merging and editing by hand

Because the format is text, merge conflicts are usually solvable by hand. A few rules keep hand edits safe:

- Every `ExtResource("x")` and `SubResource("x")` must match an `id` declared above it in the same file.
- IDs are local to the file; any unique string works. The editor keeps existing IDs when it re-saves, which keeps diffs small.
- A property line that does not exist on the class is ignored with a warning when the file loads (and dropped at the next save). Removing a line resets that property to its default.
- If you rename a script property, old files still contain the old name: write the property under its new name by hand, or keep a setter-only alias until all files are re-saved.
- `res://` paths in `path=` break when files move outside the editor; the `uid=` attribute repairs that (section 6).

## 5. Binary formats and conversion

`.res` and `.scn` hold the same data as `.tres` and `.tscn` in a binary layout. Godot picks the format from the extension when you save:

| | Text (`.tres`, `.tscn`) | Binary (`.res`, `.scn`) |
|---|---|---|
| Readable, diffable, mergeable | yes | no |
| Size | larger, especially for arrays of numbers | smaller; optional compression |
| Load speed | slower (parsing) | faster |
| Typical use | almost everything you author | big generated data: meshes, animations imported from 3D files, baked lightmap data, navigation meshes |

```gdscript
# file: formats/binary_demo.gd
extends SceneTree

func _init() -> void:
	# An animation with 2000 keys: a realistic chunk of numeric data.
	var anim := Animation.new()
	anim.length = 20.0
	var track := anim.add_track(Animation.TYPE_VALUE)
	anim.track_set_path(track, NodePath("Sprite:position"))
	for i in 2000:
		anim.track_insert_key(track, i * 0.01, Vector2(i, sin(i * 0.1) * 100.0))

	var paths := {
		"text   .tres": "res://anim.tres",
		"binary .res ": "res://anim.res",
		"binary .res compressed": "res://anim_z.res",
	}
	for label: String in paths:
		var path: String = paths[label]
		var flags := ResourceSaver.FLAG_COMPRESS if path.ends_with("_z.res") else ResourceSaver.FLAG_NONE
		ResourceSaver.save(anim, path, flags)
		var head := FileAccess.get_file_as_bytes(path).slice(0, 4)
		print("%-24s %7d bytes, starts with %s" % [label, FileAccess.get_size(path), head.get_string_from_ascii()])

	# All three load to equivalent objects.
	for path: String in paths.values():
		var loaded: Animation = load(path)
		print(path.get_file(), ": ", loaded.track_get_key_count(0), " keys, last ", loaded.track_get_key_value(0, 1999))
	quit()
```

```console
$ godot --headless --no-header --path formats --script binary_demo.gd
text   .tres               69720 bytes, starts with [gd_
binary .res                40674 bytes, starts with RSRC
binary .res compressed     18237 bytes, starts with RSCC
anim.tres: 2000 keys, last (1999.0, -91.7572)
anim.res: 2000 keys, last (1999.0, -91.7572)
anim_z.res: 2000 keys, last (1999.0, -91.7572)
```

A binary file starts with the 4-byte magic `RSRC` (or `RSCC` when compressed). The text file starts with `[gd_` and is 1.7 times the size of the binary file here, and almost 4 times the compressed one, because every number is written out in decimal.

### Converting between formats

To convert, load and save with another extension. A small tool script converts every `.tres` in a folder:

```gdscript
# file: formats/convert_to_binary.gd
## Usage: godot --headless --path PROJECT --script convert_to_binary.gd -- res://folder
extends SceneTree

func _init() -> void:
	var args := OS.get_cmdline_user_args()
	var folder: String = args[0] if args.size() > 0 else "res://"
	for file: String in DirAccess.get_files_at(folder):
		if file.get_extension() != "tres":
			continue
		var src := folder.path_join(file)
		var dst := src.get_basename() + ".res"
		var res := ResourceLoader.load(src, "", ResourceLoader.CACHE_MODE_IGNORE)
		var err := ResourceSaver.save(res, dst)
		print("%s -> %s: %s" % [src, dst.get_file(), error_string(err)])
	quit()
```

```console
$ mkdir -p formats/conv && cp formats/anim.tres formats/conv/a.tres && cp formats/anim.tres formats/conv/b.tres
$ godot --headless --no-header --path formats --script convert_to_binary.gd -- res://conv
res://conv/a.tres -> a.res: OK
res://conv/b.tres -> b.res: OK
```

Everything after `--` on the command line is ignored by Godot and returned by `OS.get_cmdline_user_args()`.

Converting the files in your project is rarely necessary, because **the export does it for you**: the project setting `editor/export/convert_text_resources_to_binary` (on by default) stores every `.tres` and `.tscn` as binary inside the exported PCK. You keep text files in version control and ship binary ones. In the editor, you can also save any resource in either format: in the Inspector, click the resource's drop-down → *Save As...* and pick the `.res` extension.

Binary files keep references by path and UID, like text files. Do not use binary formats for files you want to edit by hand or merge; the editor cannot merge them, and Git sees them as opaque blobs.

## 6. UIDs

A path such as `res://art/stone.png` breaks when you move the file. Since Godot 4.0, every resource can also have a **UID**, a unique 64-bit number written as text like `uid://cvn3w5hq7rrdt`. References store both the UID and the path; when the file moves, the UID still finds it.

Where UIDs live:

- **Text resources and scenes** store their own UID in the header: `[gd_resource type="Gradient" format=3 uid="uid://..."]`.
- **Binary resources** store it in the binary header.
- **Imported files** (PNG, WAV, glTF...) store it in their `.import` file (section 15).
- **Scripts and shaders** cannot hold a UID inside themselves, so since **Godot 4.4** the editor writes a sidecar file next to them: `player.gd.uid`, `water.gdshader.uid`. Commit these `.uid` files to version control, and move or rename them together with their script (the FileSystem dock does that automatically; a file manager does not).
- **`.godot/uid_cache.bin`** maps every UID to its current path. The editor builds it when it scans the project, and the export ships it, so `load("uid://...")` works in the exported game.

The editor assigns a UID when it saves or imports a file. Files written by your running game get no UID (you do not need one for save files).

### Moving a file: the UID wins

```ini
; file: uids/project.godot
config_version=5

[application]

config/name="G04 UIDs"
```

`stone.tres` has a UID in its header. `wall.tres` references it with that UID but with an *old* path, as if the file had been moved with a file manager; `floor.tres` references it with the right path but a UID that does not exist:

```ini
; file: uids/materials/stone.tres
[gd_resource type="Gradient" format=3 uid="uid://stone4grey"]

[resource]
colors = PackedColorArray(0.5, 0.5, 0.5, 1, 0.2, 0.2, 0.2, 1)
```

```ini
; file: uids/wall.tres
[gd_resource type="GradientTexture1D" format=3]

[ext_resource type="Gradient" uid="uid://stone4grey" path="res://old_folder/stone.tres" id="1_stone"]

[resource]
gradient = ExtResource("1_stone")
```

```ini
; file: uids/floor.tres
[gd_resource type="GradientTexture1D" format=3]

[ext_resource type="Gradient" uid="uid://nosuchuid1" path="res://materials/stone.tres" id="1_stone"]

[resource]
gradient = ExtResource("1_stone")
```

```gdscript
# file: uids/uid_demo.gd
extends SceneTree

func _init() -> void:
	for path: String in ["res://wall.tres", "res://floor.tres"]:
		var tex: GradientTexture1D = load(path)
		print(path, " -> gradient from ", tex.gradient.resource_path)

	print("uid_to_path: ", ResourceUID.uid_to_path("uid://stone4grey"))
	print("path_to_uid: ", ResourceUID.path_to_uid("res://materials/stone.tres"))
	print("ensure_path: ", ResourceUID.ensure_path("uid://stone4grey"))
	print("load by uid: ", load("uid://stone4grey").resource_path)

	# Scripts get their UID from the .uid sidecar file.
	var script_uid := ResourceUID.path_to_uid("res://uid_demo.gd")
	print("script uid matches .uid file: ",
			script_uid == FileAccess.get_file_as_string("res://uid_demo.gd.uid").strip_edges())

	# Numeric form: what the engine uses internally.
	var id := ResourceUID.text_to_id("uid://stone4grey")
	print("as int: ", id, " back to text: ", ResourceUID.id_to_text(id))
	print("unknown uid: ", ResourceUID.text_to_id("uid://nosuchuid1") != ResourceUID.INVALID_ID,
			", registered: ", ResourceUID.has_id(ResourceUID.text_to_id("uid://nosuchuid1")))
	quit()
```

The UID database is built by a project scan, so we scan first:

```console
$ { godot --headless --path uids --import; } >/dev/null 2>&1
$ ls uids
floor.tres
materials
project.godot
uid_demo.gd
uid_demo.gd.uid
wall.tres
$ godot --headless --no-header --path uids --script uid_demo.gd
res://wall.tres -> gradient from res://materials/stone.tres
WARNING: res://floor.tres:4 - ext_resource, invalid UID: uid://nosuchuid1 - using text path instead: res://materials/stone.tres
     at: load (scene/resources/resource_format_text.cpp:489)
     GDScript backtrace (most recent call first):
         [0] _init (res://uid_demo.gd:6)
res://floor.tres -> gradient from res://materials/stone.tres
uid_to_path: res://materials/stone.tres
path_to_uid: uid://stone4grey
ensure_path: res://materials/stone.tres
load by uid: res://materials/stone.tres
script uid matches .uid file: true
as int: 1127591584099876 back to text: uid://stone4grey
unknown uid: true, registered: false
```

What happened:

- `wall.tres` names a path that does not exist, but its UID is registered, so the loader follows the UID silently. This is what makes moving files safe.
- `floor.tres` names a UID that nobody has: the loader warns and falls back to the text path. The editor would fix the reference the next time it saves `floor.tres`.
- The scan created `uid_demo.gd.uid` for the script.
- `ResourceUID.path_to_uid()` returns the path unchanged when a file has no UID, and `ensure_path()` turns either form into a path. Use them when you store references in your own files: store the UID text, and resolve it with `ensure_path()`.

Without the scan, `wall.tres` fails to load: the UID is unknown, the old path does not exist, and you get `ext_resource, invalid UID ... using text path instead` followed by `Cannot open file`. In a project that the editor has opened, this never happens.

The `ResourceUID` singleton API in brief:

| Method | Use |
|---|---|
| `create_id()` / `create_id_for_path(path)` | make a new random ID |
| `id_to_text(id)` / `text_to_id(text)` | convert between `int` and `"uid://..."` |
| `has_id(id)`, `get_id_path(id)` | query the database |
| `add_id(id, path)`, `set_id(id, path)`, `remove_id(id)` | change the in-memory database (it is not saved to `uid_cache.bin`) |
| `uid_to_path(uid)`, `path_to_uid(path)`, `ensure_path(path_or_uid)` | static helpers for converting between the two forms |

`ResourceSaver.set_uid(path, id)` writes a UID into an existing resource file, and `ResourceLoader.get_resource_uid(path)` reads it (`-1` if none).

In the editor, *right-click a file → Copy UID* copies its UID, and the *Project → Tools → Upgrade UIDs* menu re-saves resources so that every reference has a UID (useful after upgrading a 4.3 project, before `.uid` files existed).

## 7. `ResourceSaver` in depth

```gdscript
ResourceSaver.save(resource: Resource, path: String = "", flags: int = FLAG_NONE) -> Error
```

The extension of `path` selects the format saver (`tres`/`tscn` → text, `res`/`scn` → binary, other extensions → custom savers, section 14). With an empty path, the resource is saved to its own `resource_path`. The folder must exist; otherwise `save()` prints an error and returns `ERR_FILE_CANT_OPEN`. Flags can be combined with `|`:

| Flag | Effect |
|---|---|
| `FLAG_RELATIVE_PATHS` | write dependency paths relative to the saved file (`"textures/orange.tres"`, `"../art/x.png"`) instead of `res://`. In 4.8 only the binary saver honors it; the text saver ignores it |
| `FLAG_BUNDLE_RESOURCES` | embed external resources as sub-resources: the file becomes self-contained |
| `FLAG_CHANGE_PATH` | while saving, give the resource the new path (affects how its sub-resources are named). The path is restored when `save()` returns. |
| `FLAG_OMIT_EDITOR_PROPERTIES` | skip properties meant only for the editor |
| `FLAG_SAVE_BIG_ENDIAN` | binary formats only: big-endian numbers |
| `FLAG_COMPRESS` | binary formats only: compress (magic `RSCC`) |
| `FLAG_REPLACE_SUBRESOURCE_PATHS` | give sub-resources paths in the new file |

```gdscript
# file: formats/saver_flags.gd
extends SceneTree

func _init() -> void:
	DirAccess.make_dir_recursive_absolute("res://saver/textures")
	var gradient := Gradient.new()
	gradient.set_color(1, Color.ORANGE)
	ResourceSaver.save(gradient, "res://saver/textures/orange.tres")

	var tex := GradientTexture1D.new()
	tex.gradient = load("res://saver/textures/orange.tres")

	ResourceSaver.save(tex, "res://saver/default.tres")
	ResourceSaver.save(tex, "res://saver/bundled.tres", ResourceSaver.FLAG_BUNDLE_RESOURCES)
	for file: String in ["default", "bundled"]:
		print("--- ", file)
		print(FileAccess.get_file_as_string("res://saver/%s.tres" % file).strip_edges())

	# FLAG_RELATIVE_PATHS: honored by the binary saver only.
	ResourceSaver.save(tex, "res://saver/relative.tres", ResourceSaver.FLAG_RELATIVE_PATHS)
	ResourceSaver.save(tex, "res://saver/relative.res", ResourceSaver.FLAG_RELATIVE_PATHS)
	print("--- relative paths")
	var text := FileAccess.get_file_as_string("res://saver/relative.tres")
	print(".tres stores: ", "res:// path" if text.contains("res://saver/textures") else "relative path")
	var binary := _printable(FileAccess.get_file_as_bytes("res://saver/relative.res"))
	print(".res stores:  ", "res:// path" if binary.contains("res://saver/textures") else "relative path",
			" (", binary.contains("textures/orange.tres"), ")")

	print("--- errors and paths")
	print("missing folder: ", error_string(ResourceSaver.save(tex, "res://nope/x.tres")))
	print("unknown extension: ", error_string(ResourceSaver.save(tex, "res://saver/x.png")))
	var fresh := Gradient.new()
	ResourceSaver.save(fresh, "res://saver/fresh.tres", ResourceSaver.FLAG_CHANGE_PATH)
	print("path after FLAG_CHANGE_PATH: '%s'" % fresh.resource_path)
	fresh.take_over_path("res://saver/fresh.tres")
	print("path after take_over_path: '%s'" % fresh.resource_path)
	fresh.set_color(0, Color.BLUE)
	print("save to own path: ", error_string(ResourceSaver.save(fresh)))
	print("extensions for Gradient: ", ResourceSaver.get_recognized_extensions(fresh))
	quit()


## The bytes as text, with non-printable bytes shown as dots.
func _printable(bytes: PackedByteArray) -> String:
	var out := ""
	for b: int in bytes:
		out += char(b) if b >= 32 and b < 127 else "."
	return out
```

```console
$ godot --headless --no-header --path formats --script saver_flags.gd
--- default
[gd_resource type="GradientTexture1D" format=3]

[ext_resource type="Gradient" path="res://saver/textures/orange.tres" id="1_cfcve"]

[resource]
gradient = ExtResource("1_cfcve")
--- bundled
[gd_resource type="GradientTexture1D" format=3]

[sub_resource type="Gradient" id="Gradient_bqq7t"]
colors = PackedColorArray(0, 0, 0, 1, 1, 0.64705884, 0, 1)

[resource]
gradient = SubResource("Gradient_bqq7t")
--- relative paths
.tres stores: res:// path
.res stores:  relative path (true)
--- errors and paths
ERROR: Cannot save file 'res://nope/x.tres'.
   at: save (scene/resources/resource_format_text.cpp:1712)
   GDScript backtrace (most recent call first):
       [0] _init (res://saver_flags.gd:30)
missing folder: Can't open
unknown extension: File unrecognized
path after FLAG_CHANGE_PATH: ''
path after take_over_path: 'res://saver/fresh.tres'
save to own path: OK
extensions for Gradient: ["tres", "res"]
```

Points to take away:

- **Bundled** turned the external gradient into a sub-resource: the file no longer depends on `orange.tres`. This is how you make a self-contained copy of a resource (for sharing a level, for instance).
- **Errors come back as `Error` values** and are also printed. Always check the result of `save()` in game code; `error_string()` gives a readable name.
- **To make the in-memory object own the file**, call `take_over_path()` after the first save. Then `save(res)` with no path saves it in place, and `load()` returns this object.

## 8. Sub-resources and external resources

A resource that another resource (or a scene) uses can be stored in two ways:

- **External**: in its own file (`stone.tres`), referenced with `[ext_resource]`. Its `resource_path` is the file path. Every file that uses it shares one loaded object.
- **Sub-resource** (also called *built-in* or *embedded*): stored inside the file that uses it, in a `[sub_resource]` section. Its `resource_path` is `"res://owner_file.tres::Type_id"`, and `is_built_in()` returns `true`. It is loaded with that file and belongs to it.

In the editor, a resource you create directly in the Inspector (click an empty property → *New StyleBoxFlat*) is a sub-resource of the scene. *Save As...* in the resource's drop-down turns it into an external file, and *Make Unique* turns an external one back into a sub-resource copy.

```gdscript
# file: formats/sub_vs_ext.gd
extends SceneTree

func _init() -> void:
	var level: Node = load("res://level.tscn").instantiate()
	var mat := (level.get_node("Sign") as Sprite2D).material
	print("Sign material path: ", mat.resource_path)
	print("built in: ", mat.is_built_in(), ", id in file: ", mat.resource_scene_unique_id.begins_with("CanvasItemMaterial_"))
	var script: Script = level.get_script()
	print("level script path: ", script.resource_path, ", built in: ", script.is_built_in())
	print("dependencies of level.tscn:")
	for dep: String in ResourceLoader.get_dependencies("res://level.tscn"):
		print("  ", dep)
	level.free()
	quit()
```

```console
$ godot --headless --no-header --path formats --script sub_vs_ext.gd
Sign material path: res://level.tscn::CanvasItemMaterial_0b4ue
built in: true, id in file: true
level script path: res://level.gd, built in: false
dependencies of level.tscn:
  res://level.gd
  res://player.tscn
```

`get_dependencies()` lists only *external* dependencies. For files written by a script (no UIDs), each entry is a plain path. When the reference has a UID, the entry has the form `uid://...::::res://path` (UID, an empty type field, path; for `wall.tres` of section 6 it is `"uid://stone4grey::::res://old_folder/stone.tres"`), so take the last `::` slice for the path, or better resolve the UID with `ResourceUID.ensure_path()`, because the path part may be stale.

When to use which:

| Use an external file when... | Use a sub-resource when... |
|---|---|
| several scenes or resources use it (a shared material, a theme, an item definition) | only this scene or resource uses it (a collision shape sized for this node) |
| it is big and you want it out of the scene file (meshes, animations) | it is small, and keeping it in place makes the scene self-contained |
| it should be edited in one place | changing it should affect only this place |

Built-in scripts (a script saved inside a `.tscn`) are possible too, but they cannot have `class_name`, are harder to find and to diff, and get no `.uid` file. Prefer `.gd` files.

## 9. Sharing, duplicating and `local_to_scene`

Because loaded resources are cached and shared, **every node that uses a resource uses the same object**. That is a feature: a hundred trees share one mesh and one material, so they cost memory once and can be drawn in one batch. It becomes a bug when you store *per-instance* state in a shared resource.

### The classic bug: "hitting one enemy changes all of them"

```ini
; file: sharing/project.godot
config_version=5

[application]

config/name="G04 Sharing"
```

```gdscript
# file: sharing/enemy_stats.gd
class_name EnemyStats
extends Resource

@export var max_hp: int = 30
@export var speed: float = 80.0

## BUG: run-time state stored in a resource that every enemy shares.
var hp: int = 30
```

```ini
; file: sharing/goblin_stats.tres
[gd_resource type="Resource" script_class="EnemyStats" format=3]

[ext_resource type="Script" path="res://enemy_stats.gd" id="1_stats"]

[resource]
script = ExtResource("1_stats")
max_hp = 30
```

```glsl
// file: sharing/flash.gdshader
shader_type canvas_item;

uniform float flash : hint_range(0.0, 1.0) = 0.0;

void fragment() {
	COLOR.rgb = mix(COLOR.rgb, vec3(1.0), flash);
}
```

```gdscript
# file: sharing/enemy.gd
extends Node2D

@export var stats: EnemyStats

@onready var sprite: Sprite2D = $Sprite


func hit(damage: int) -> void:
	stats.hp -= damage
	(sprite.material as ShaderMaterial).set_shader_parameter(&"flash", 1.0)


func describe() -> String:
	# get_shader_parameter() returns null until the parameter is set on this
	# material; the shader's default value (0.0) applies until then.
	var flash: Variant = (sprite.material as ShaderMaterial).get_shader_parameter(&"flash")
	return "%s hp=%d flash=%.1f" % [name, stats.hp, 0.0 if flash == null else flash]
```

```ini
; file: sharing/enemy.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://enemy.gd" id="1_enemy"]
[ext_resource type="Resource" path="res://goblin_stats.tres" id="2_stats"]
[ext_resource type="Shader" path="res://flash.gdshader" id="3_flash"]

[sub_resource type="ShaderMaterial" id="ShaderMaterial_flash"]
shader = ExtResource("3_flash")

[node name="Enemy" type="Node2D"]
script = ExtResource("1_enemy")
stats = ExtResource("2_stats")

[node name="Sprite" type="Sprite2D" parent="."]
material = SubResource("ShaderMaterial_flash")
```

```gdscript
# file: sharing/bug_demo.gd
extends SceneTree

func _initialize() -> void:
	var scene_path: String = OS.get_cmdline_user_args()[0]
	var scene: PackedScene = load(scene_path)
	var enemies: Array[Node] = []
	for i in 3:
		var enemy := scene.instantiate()
		enemy.name = "Enemy%d" % i
		root.add_child(enemy)
		enemies.append(enemy)
	# In a --script run the root enters the tree only after _initialize():
	# wait one frame so that _ready() (and @onready) has run on the enemies.
	await process_frame
	enemies[0].hit(10)                 # hit only the first one
	for enemy in enemies:
		print(enemy.describe())
	quit()
```

```console
$ { godot --headless --path sharing --import; } >/dev/null 2>&1
$ godot --headless --no-header --path sharing --script bug_demo.gd -- res://enemy.tscn
Enemy0 hp=20 flash=1.0
Enemy1 hp=20 flash=1.0
Enemy2 hp=20 flash=1.0
```

All three enemies lost 10 HP and all three flash, because:

- `stats` is the external `goblin_stats.tres`. Every instance loads the same path, so the cache hands out the same `EnemyStats` object.
- The `ShaderMaterial` is a sub-resource of `enemy.tscn`. A `PackedScene` loads its sub-resources once; every `instantiate()` assigns *the same* material object to the new `Sprite`. Sub-resources are shared between instances too, which surprises many people.

### Fix 1: `resource_local_to_scene`

Setting `resource_local_to_scene = true` on a resource tells `instantiate()` to make a copy for each instance. In the editor, it is the *Local to Scene* checkbox in the resource's *Resource* section of the Inspector. In the file it is one line. It works for sub-resources and for external files alike; for an external file, the flag is stored in that file, so every scene that uses it gets copies:

```ini
; file: sharing/enemy_local.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://enemy.gd" id="1_enemy"]
[ext_resource type="Resource" path="res://goblin_stats_local.tres" id="2_stats"]
[ext_resource type="Shader" path="res://flash.gdshader" id="3_flash"]

[sub_resource type="ShaderMaterial" id="ShaderMaterial_flash"]
resource_local_to_scene = true
shader = ExtResource("3_flash")

[node name="Enemy" type="Node2D"]
script = ExtResource("1_enemy")
stats = ExtResource("2_stats")

[node name="Sprite" type="Sprite2D" parent="."]
material = SubResource("ShaderMaterial_flash")
```

```ini
; file: sharing/goblin_stats_local.tres
[gd_resource type="Resource" script_class="EnemyStats" format=3]

[ext_resource type="Script" path="res://enemy_stats.gd" id="1_stats"]

[resource]
resource_local_to_scene = true
script = ExtResource("1_stats")
max_hp = 30
```

```console
$ godot --headless --no-header --path sharing --script bug_demo.gd -- res://enemy_local.tscn
Enemy0 hp=20 flash=1.0
Enemy1 hp=30 flash=0.0
Enemy2 hp=30 flash=0.0
```

Each instance now has its own copy. The copy is made from the *saved* data, so `hp` (not exported) is back at its default for each copy.

### Fix 2: duplicate in code

When you cannot or do not want to change the resource, duplicate it in the node that needs a private copy:

```gdscript
# file: sharing/enemy_dup.gd
extends "res://enemy.gd"

func _ready() -> void:
	stats = stats.duplicate()
	sprite.material = sprite.material.duplicate()
```

```ini
; file: sharing/enemy_dup.tscn
[gd_scene format=3]

[ext_resource type="PackedScene" path="res://enemy.tscn" id="1_base"]
[ext_resource type="Script" path="res://enemy_dup.gd" id="2_dup"]

[node name="Enemy" instance=ExtResource("1_base")]
script = ExtResource("2_dup")
```

This is an *inherited scene*: the root is an instance of `enemy.tscn`, with only the script replaced.

```console
$ godot --headless --no-header --path sharing --script bug_demo.gd -- res://enemy_dup.tscn
Enemy0 hp=20 flash=1.0
Enemy1 hp=30 flash=0.0
Enemy2 hp=30 flash=0.0
```

Like `local_to_scene`, `duplicate()` copies only the *stored* properties (the exported ones): a plain `var` such as `hp` starts at its default in the copy, whatever value it had in the original. If a copy must carry run-time state, export it with `@export_storage`, or copy it by hand after duplicating.

### Fix 3 (usually the best): keep state out of shared resources

The cleanest design keeps the *definition* shared and the *state* on the node:

```gdscript
# file: sharing/enemy_good.gd
extends Node2D

@export var stats: EnemyStats           # shared, read-only definition

var hp: int                             # per-instance state lives on the node

func _ready() -> void:
	hp = stats.max_hp
```

No copies, no surprises, and the memory cost of a thousand enemies is a thousand integers. For shader parameters that differ per instance, Godot has **instance uniforms** (`instance uniform float flash;` in a `spatial` or `canvas_item` shader, set with `set_instance_shader_parameter()`), which avoid duplicating the material and keep batching intact; see [guide 08](08-shaders-and-vfx.md).

### `_setup_local_to_scene()`: initializing local copies

When a local-to-scene copy is made, Godot calls the virtual `_setup_local_to_scene()` on the *copy*. Use it to initialize per-instance state, or to connect the copy to its scene; `get_local_scene()` returns the scene root the copy belongs to:

```gdscript
# file: sharing/local_stats.gd
class_name LocalStats
extends Resource

@export var max_hp: int = 30
var hp: int = 0


func _setup_local_to_scene() -> void:
	hp = max_hp
	print("  local copy for ", get_local_scene().name, ", hp=", hp)
```

```ini
; file: sharing/turret.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://local_stats.gd" id="1_stats"]

[sub_resource type="Resource" id="Resource_stats"]
resource_local_to_scene = true
script = ExtResource("1_stats")
max_hp = 50

[node name="Turret" type="Node2D"]
metadata/stats = SubResource("Resource_stats")
```

```gdscript
# file: sharing/turret_demo.gd
extends SceneTree

func _init() -> void:
	var scene: PackedScene = load("res://turret.tscn")
	var a := scene.instantiate()
	var b := scene.instantiate()
	print("same stats object: ", a.get_meta(&"stats") == b.get_meta(&"stats"))
	a.free()
	b.free()
	quit()
```

```console
$ { godot --headless --path sharing --import; } >/dev/null 2>&1
$ godot --headless --no-header --path sharing --script turret_demo.gd
  local copy for Turret, hp=50
  local copy for Turret, hp=50
same stats object: false
```

`local_to_scene` applies only when a `PackedScene` is instantiated. A resource that you `load()` directly and assign in code is shared as usual: duplicate it yourself.

### `duplicate()` and `duplicate_deep()`

`duplicate()` makes a new resource of the same class (and script) and copies the stored properties (exported ones, not plain `var`s). The details changed in **Godot 4.5**, which also added `duplicate_deep()`:

| Call | Arrays and dictionaries | Sub-resources without a path (built in) | Resources from other files |
|---|---|---|---|
| `duplicate()` (shallow) | **shared** with the original | shared | shared |
| `duplicate(true)` | copied | copied | shared |
| `duplicate_deep(DEEP_DUPLICATE_NONE)` | copied | shared | shared |
| `duplicate_deep()` = `duplicate_deep(DEEP_DUPLICATE_INTERNAL)` | copied | copied | shared |
| `duplicate_deep(DEEP_DUPLICATE_ALL)` | copied | copied | copied |

Before 4.5, `duplicate(true)` also copied resources from other files. If old code relied on that, use `duplicate_deep(Resource.DEEP_DUPLICATE_ALL)`. Let us verify the table:

```gdscript
# file: sharing/loadout.gd
class_name Loadout
extends Resource

@export var name: String = ""
@export var tags: Array[String] = []
@export var curve: Curve                     # a resource
@export var extras: Array[Resource] = []     # resources inside an array
```

```gdscript
# file: sharing/duplicate_demo.gd
extends SceneTree

func compare(label: String, a: Loadout, b: Loadout) -> void:
	print("%-30s tags shared: %-5s curve shared: %-5s extras[0] shared: %s" % [
			label, is_same(a.tags, b.tags), a.curve == b.curve, a.extras[0] == b.extras[0]])


func run(title: String, original: Loadout) -> void:
	print(title)
	compare("duplicate()", original, original.duplicate())
	compare("duplicate(true)", original, original.duplicate(true))
	compare("duplicate_deep(NONE)", original, original.duplicate_deep(Resource.DEEP_DUPLICATE_NONE))
	compare("duplicate_deep() INTERNAL", original, original.duplicate_deep())
	compare("duplicate_deep(ALL)", original, original.duplicate_deep(Resource.DEEP_DUPLICATE_ALL))


func _init() -> void:
	var built_in := Loadout.new()
	built_in.tags = ["fast"]
	built_in.curve = Curve.new()
	built_in.extras = [Gradient.new()]
	run("Built-in sub-resources:", built_in)

	ResourceSaver.save(Curve.new(), "res://shared_curve.tres")
	ResourceSaver.save(Gradient.new(), "res://shared_gradient.tres")
	var external := Loadout.new()
	external.tags = ["fast"]
	external.curve = load("res://shared_curve.tres")
	external.extras = [load("res://shared_gradient.tres")]
	run("Resources from other files:", external)

	# The classic shallow-copy trap: the array is the same object.
	var copy := built_in.duplicate()
	copy.tags.append("modified")
	print("original tags after changing the shallow copy: ", built_in.tags)
	quit()
```

```console
$ { godot --headless --path sharing --import; } >/dev/null 2>&1
$ godot --headless --no-header --path sharing --script duplicate_demo.gd
Built-in sub-resources:
duplicate()                    tags shared: true  curve shared: true  extras[0] shared: true
duplicate(true)                tags shared: false curve shared: false extras[0] shared: false
duplicate_deep(NONE)           tags shared: false curve shared: true  extras[0] shared: true
duplicate_deep() INTERNAL      tags shared: false curve shared: false extras[0] shared: false
duplicate_deep(ALL)            tags shared: false curve shared: false extras[0] shared: false
Resources from other files:
duplicate()                    tags shared: true  curve shared: true  extras[0] shared: true
duplicate(true)                tags shared: false curve shared: true  extras[0] shared: true
duplicate_deep(NONE)           tags shared: false curve shared: true  extras[0] shared: true
duplicate_deep() INTERNAL      tags shared: false curve shared: true  extras[0] shared: true
duplicate_deep(ALL)            tags shared: false curve shared: false extras[0] shared: false
original tags after changing the shallow copy: ["fast", "modified"]
```

Two more details:

- A property can override the mode: properties declared with the `PROPERTY_USAGE_ALWAYS_DUPLICATE` or `PROPERTY_USAGE_NEVER_DUPLICATE` usage flags (in `_get_property_list()`, or built-in ones such as a mesh's surfaces) are always or never copied.
- `duplicate()` does not copy `resource_path` (the copy has none) and does not copy signal connections.

`copy_from_resource(other)` is the opposite direction: it copies the properties of another resource of the same class into an existing object, so every node that references the object sees the new values. `reset_state()` clears non-exported state (your resource implements `_reset_state()`); the loader calls it before reloading a resource in place with `CACHE_MODE_REPLACE`.

## 10. The `changed` signal

`Resource.changed` tells listeners that the resource's data changed. Built-in resources emit it themselves: a `Gradient` when a color changes, a `Curve` when a point moves, a `StyleBoxFlat` when its color changes. That is how the editor and the nodes that use a resource know to redraw. Your own resources emit it with `emit_changed()`, usually from a setter:

```gdscript
# file: sharing/player_stats.gd
class_name PlayerStats
extends Resource

@export var max_hp: int = 100:
	set(value):
		max_hp = maxi(value, 1)
		hp = mini(hp, max_hp)
		emit_changed()

@export var hp: int = 100:
	set(value):
		var clamped := clampi(value, 0, max_hp)
		if clamped == hp:
			return                       # no change, no signal
		hp = clamped
		emit_changed()

@export var perks: Array[StringName] = []
```

```gdscript
# file: sharing/changed_demo.gd
extends SceneTree

var stats := PlayerStats.new()
var curve := Curve.new()


func _init() -> void:
	stats.changed.connect(_on_stats_changed)

	print("damage 30:")
	stats.hp -= 30
	print("damage 0 (no change):")
	stats.hp -= 0
	print("lower max_hp to 50:")
	stats.max_hp = 50
	print("append a perk (no setter runs, no signal):")
	stats.perks.append(&"tough")
	print("assign a new array (setter-less property, still no signal):")
	stats.perks = [&"tough", &"fast"]

	print("built-in resources emit it too:")
	curve.changed.connect(_on_curve_changed)
	curve.add_point(Vector2(0.5, 0.5))
	quit()


func _on_stats_changed() -> void:
	print("  changed: hp %d/%d" % [stats.hp, stats.max_hp])


func _on_curve_changed() -> void:
	print("  curve changed, points: ", curve.point_count)
```

```console
$ { godot --headless --path sharing --import; } >/dev/null 2>&1
$ godot --headless --no-header --path sharing --script changed_demo.gd
damage 30:
  changed: hp 70/100
damage 0 (no change):
lower max_hp to 50:
  changed: hp 50/50
  changed: hp 50/50
append a perk (no setter runs, no signal):
assign a new array (setter-less property, still no signal):
built-in resources emit it too:
  curve changed, points: 1
```

Notes:

- Lowering `max_hp` printed two lines: the `max_hp` setter assigns `hp`, whose setter emits, and then `max_hp` emits itself. Listeners must tolerate several `changed` signals for one logical change (or you collect changes and emit once).
- The signal has no arguments. Listeners read the values they care about.
- Mutating an array or dictionary in place (`append`, `erase`, `dict[key] = value`) does not call a setter, so nothing is emitted. Either call `emit_changed()` yourself after such changes, or expose methods (`add_perk()`) that do it.
- `changed` is the standard way to build *data-driven UI*: a health bar holds a reference to the `PlayerStats` resource and redraws on `changed`, so it does not need to know who changed the HP. Because resources are shared, every node that shows the same stats updates at once.
- In `@tool` scripts, emitting `changed` also makes the editor refresh nodes that use the resource.
- Godot connects to `changed` itself: for example, a `GradientTexture1D` listens to its gradient and regenerates when it changes. Avoid emitting `changed` in a tight loop on resources that are used by many nodes; batch your changes and emit once.

## 11. Loading: `preload`, `load` and `ResourceLoader`

There are three ways to load a resource in GDScript:

```gdscript
const ENEMY_SCENE := preload("res://enemy.tscn")       # at compile time
var icon: Texture2D = load("res://icons/sword.png")    # at run time, blocking
var music := ResourceLoader.load("res://music.ogg", "AudioStream", ResourceLoader.CACHE_MODE_REUSE)
```

| | `preload(path)` | `load(path)` | `ResourceLoader.load(path, type_hint, cache_mode)` |
|---|---|---|---|
| When it loads | when the *script* is loaded (compile time) | when the line runs | when the line runs |
| Path | a constant string literal | any expression | any expression |
| Static type | known to the compiler (`const X := preload(...)` has the right type) | `Resource` (cast or annotate) | `Resource` |
| Failure | the script fails to compile | returns `null` and prints an error | returns `null` and prints an error |
| Cache | uses the cache | uses the cache | you choose the cache mode |
| Typical use | scenes and small assets the script always needs | paths chosen at run time (levels, mods, user choice) | special cases: reloading, type hints, bypassing the cache |

`load()` is a shortcut for `ResourceLoader.load(path)`. Both block the calling thread until the resource and all its dependencies are loaded. For anything big, load in the background (section 12).

Pitfalls of `preload`:

- Everything a script preloads is loaded when the script is loaded, and kept in memory as long as the script is: a `preload()` of every level in an autoload loads every level at start-up.
- **Cyclic preloads**: if `a.tscn` has a script that preloads `b.tscn`, and `b.tscn`'s script preloads `a.tscn`, loading fails with a cyclic reference error. Break the cycle with `load()` at run time in one of the two.
- In C# there is no `preload`; use `GD.Load<T>()` or exported properties.

### What `ResourceLoader` offers

```gdscript
# file: sharing/loader_api.gd
extends SceneTree

func _init() -> void:
	print("exists enemy.tscn: ", ResourceLoader.exists("res://enemy.tscn"))
	print("exists as Texture2D: ", ResourceLoader.exists("res://enemy.tscn", "Texture2D"))
	print("exists missing.tscn: ", ResourceLoader.exists("res://missing.tscn"))

	# New in 4.8: the type of a resource file, without loading it.
	for path: String in ["res://enemy.tscn", "res://goblin_stats.tres", "res://flash.gdshader", "res://enemy.gd"]:
		print("type of %s: %s" % [path.get_file(), ResourceLoader.get_resource_type(path)])

	print("extensions for Texture2D: ", Array(ResourceLoader.get_recognized_extensions_for_type("Texture2D")).slice(0, 6), "...")

	# list_directory() sees resources the way load() does (also in exported games).
	var listing := ResourceLoader.list_directory("res://")
	print(".tres files in res://: ", Array(listing).filter(func(f: String) -> bool: return f.ends_with(".tres")))

	var bad: Resource = load("res://missing.tscn")
	print("load of a missing file returns: ", bad)

	# A type hint that does not match: the load fails.
	# The type hint only helps pick a loader; it is not a type check.
	var wrong := ResourceLoader.load("res://goblin_stats.tres", "Texture2D")
	print("wrong hint still loads: ", wrong != null, ", is a Texture2D: ", wrong is Texture2D)
	quit()
```

```console
$ godot --headless --no-header --path sharing --script loader_api.gd
exists enemy.tscn: true
exists as Texture2D: false
exists missing.tscn: false
type of enemy.tscn: PackedScene
type of goblin_stats.tres: Resource
type of flash.gdshader: Shader
type of enemy.gd: GDScript
extensions for Texture2D: ["tres", "atlastex", "curvetex", "dpitex", "meshtex", "res"]...
.tres files in res://: ["goblin_stats.tres", "goblin_stats_local.tres", "shared_curve.tres", "shared_gradient.tres"]
ERROR: Cannot open file 'res://missing.tscn'.
   at: load (scene/resources/resource_format_text.cpp:1386)
   GDScript backtrace (most recent call first):
       [0] _init (res://loader_api.gd:19)
ERROR: Failed loading resource: res://missing.tscn.
   at: _load (core/io/resource_loader.cpp:317)
   GDScript backtrace (most recent call first):
       [0] _init (res://loader_api.gd:19)
load of a missing file returns: <Object#null>
wrong hint still loads: true, is a Texture2D: false
```

- `exists(path, type_hint)` checks that a loader recognizes the file (optionally as a given type) without loading it. It is the right test in exported games, where `FileAccess.file_exists()` says `false` for imported files such as `icon.png` (only `icon.png.import` and the imported data exist in the export; section 15).
- **New in 4.8:** `get_resource_type(path)` returns the class of the resource in a file (`""` if no loader recognizes it), without loading it. Useful for file browsers and mod loaders.
- `list_directory(path)` lists the *resources* in a folder: in an exported game, where `foo.tscn` may be stored as `foo.tscn.remap` and `icon.png` only as `icon.png.import`, it still returns the original names you can pass to `load()`. Use it instead of `DirAccess` to scan `res://` (folders end with `/`).
- **The type hint is not a type check.** It helps the engine pick a loader when several could handle a file; a file of another type still loads. Check the result with `is` (or a typed variable, which raises a script error on mismatch).
- `get_dependencies(path)` (section 8), `has_cached(path)`, `get_cached_ref(path)` (the cached object or `null`, without loading), `get_resource_uid(path)`.
- `set_abort_on_missing_resources(false)` lets scenes load even when a dependency is missing (the property stays empty). The editor uses it to open broken scenes.

### Cache modes

The third argument of `ResourceLoader.load()` (and of `load_threaded_request()`) controls the cache:

| Mode | Main resource | Its dependencies | Use |
|---|---|---|---|
| `CACHE_MODE_REUSE` (default) | from cache if loaded; otherwise load and cache | same | almost always |
| `CACHE_MODE_IGNORE` | always a new object, not added to the cache | from the cache when possible | a private, independent copy of a file |
| `CACHE_MODE_IGNORE_DEEP` | new object | new objects too | a completely independent copy, as if loaded in another game |
| `CACHE_MODE_REPLACE` | the cached object is *updated in place* from the file | from the cache | hot-reloading a file that changed on disk (mods, live tuning) |
| `CACHE_MODE_REPLACE_DEEP` | updated in place | updated in place too | hot-reloading a resource and everything it uses |

```gdscript
# file: sharing/cache_modes.gd
extends SceneTree

func _init() -> void:
	var gradient := Gradient.new()
	gradient.set_color(0, Color.BLUE)
	ResourceSaver.save(gradient, "res://mode_gradient.tres")
	var tex := GradientTexture1D.new()
	tex.gradient = load("res://mode_gradient.tres")
	tex.width = 64
	ResourceSaver.save(tex, "res://mode_texture.tres")
	tex = null
	gradient = null

	var cached_tex: GradientTexture1D = load("res://mode_texture.tres")
	var cached_grad: Gradient = cached_tex.gradient
	var modes := {
		"REUSE": ResourceLoader.CACHE_MODE_REUSE,
		"IGNORE": ResourceLoader.CACHE_MODE_IGNORE,
		"IGNORE_DEEP": ResourceLoader.CACHE_MODE_IGNORE_DEEP,
		"REPLACE": ResourceLoader.CACHE_MODE_REPLACE,
		"REPLACE_DEEP": ResourceLoader.CACHE_MODE_REPLACE_DEEP,
	}
	for mode_name: String in modes:
		# Change the objects in memory (but not the files).
		cached_tex.width = 999
		cached_grad.set_color(0, Color.RED)
		var got: GradientTexture1D = ResourceLoader.load("res://mode_texture.tres", "", modes[mode_name])
		print("%-12s same texture: %-5s same gradient: %-5s | cached width: %d, cached color 0 is red: %s" % [
				mode_name, got == cached_tex, got.gradient == cached_grad,
				cached_tex.width, cached_grad.get_color(0) == Color.RED])
	quit()
```

```console
$ godot --headless --no-header --path sharing --script cache_modes.gd
REUSE        same texture: true  same gradient: true  | cached width: 999, cached color 0 is red: true
IGNORE       same texture: false same gradient: true  | cached width: 999, cached color 0 is red: true
IGNORE_DEEP  same texture: false same gradient: false | cached width: 999, cached color 0 is red: true
REPLACE      same texture: true  same gradient: true  | cached width: 64, cached color 0 is red: true
REPLACE_DEEP same texture: true  same gradient: true  | cached width: 64, cached color 0 is red: false
```

The `REPLACE` modes overwrite only the properties that are *in the file*. Properties at their default value are not written to the file (section 3), so a property you changed in memory from its default stays changed after a replace. Keep this in mind when you build hot reloading on top of it.

## 12. Background loading and loading screens

`load()` blocks: while a big level loads, the game freezes, the window stops responding, and on some platforms the OS may offer to kill it. The threaded loader loads on worker threads while your game keeps running and drawing a loading screen:

```gdscript
ResourceLoader.load_threaded_request(path, type_hint := "", use_sub_threads := false, cache_mode := CACHE_MODE_REUSE) -> Error
ResourceLoader.load_threaded_get_status(path, progress: Array = []) -> ThreadLoadStatus
ResourceLoader.load_threaded_get(path) -> Resource
```

1. `load_threaded_request()` starts the load and returns immediately.
2. Each frame, `load_threaded_get_status()` returns `THREAD_LOAD_IN_PROGRESS`, `THREAD_LOAD_LOADED`, `THREAD_LOAD_FAILED` or `THREAD_LOAD_INVALID_RESOURCE` (nothing was requested for that path). If you pass an array, its element 0 is set to the progress, from 0.0 to 1.0.
3. When the status is `LOADED`, `load_threaded_get()` returns the resource. Called earlier, it *blocks* until the load finishes, which is a convenient way to "start early, wait later".

`use_sub_threads = true` lets the loader load dependencies in parallel on several threads; it is faster for scenes with many dependencies.

### A complete loading screen

This project generates a "big" level (40 animations of 2000 keys each, about 2.8 MB of text) and loads it behind a loading screen with a progress bar:

```ini
; file: loading/project.godot
config_version=5

[application]

config/name="G04 Loading"
run/main_scene="res://loading_screen.tscn"
```

```gdscript
# file: loading/make_level.gd
## Generates res://levels/big_level.tscn and its 40 data files.
extends SceneTree

func _init() -> void:
	DirAccess.make_dir_recursive_absolute("res://levels/chunks")
	var chunks: Array[Animation] = []
	for c in 40:
		var anim := Animation.new()
		var track := anim.add_track(Animation.TYPE_VALUE)
		anim.track_set_path(track, NodePath(".:position"))
		for i in 2000:
			anim.track_insert_key(track, i * 0.01, Vector2(i, c))
		var path := "res://levels/chunks/chunk_%02d.tres" % c
		ResourceSaver.save(anim, path)
		chunks.append(load(path))

	var level := Node2D.new()
	level.name = "BigLevel"
	level.set_script(load("res://big_level.gd"))
	level.set(&"chunks", chunks)
	var packed := PackedScene.new()
	packed.pack(level)
	print("saved level: ", error_string(ResourceSaver.save(packed, "res://levels/big_level.tscn")))
	level.free()
	quit()
```

```gdscript
# file: loading/big_level.gd
extends Node2D

@export var chunks: Array[Animation] = []

func _ready() -> void:
	print("BigLevel ready with %d chunks, last key: %s" % [
			chunks.size(), chunks[-1].track_get_key_value(0, 1999)])
	get_tree().quit()
```

```gdscript
# file: loading/loading_screen.gd
extends Control

const TARGET := "res://levels/big_level.tscn"

@onready var bar: ProgressBar = $Bar
@onready var label: Label = $Label

var _progress: Array = []
var _last_status := -1
var _highest := 0.0
var _went_backwards := false


func _ready() -> void:
	var err := ResourceLoader.load_threaded_request(TARGET, "PackedScene", true)
	print("request: ", error_string(err))
	# Asking for a path that was never requested:
	print("status of an unrequested path: ",
			ResourceLoader.load_threaded_get_status("res://nothing.tscn") == ResourceLoader.THREAD_LOAD_INVALID_RESOURCE)


func _process(_delta: float) -> void:
	var status := ResourceLoader.load_threaded_get_status(TARGET, _progress)
	var progress: float = _progress[0]
	if progress < _highest:
		_went_backwards = true
	_highest = maxf(_highest, progress)
	bar.value = progress * 100.0
	label.text = "Loading... %d%%" % int(progress * 100.0)

	if status != _last_status:   # print only status changes: the frame count varies
		_last_status = status
		print("status: ", ["INVALID_RESOURCE", "IN_PROGRESS", "FAILED", "LOADED"][status])

	match status:
		ResourceLoader.THREAD_LOAD_LOADED:
			print("progress went backwards: ", _went_backwards, ", final: ", bar.value, "%")
			var scene: PackedScene = ResourceLoader.load_threaded_get(TARGET)
			get_tree().change_scene_to_packed(scene)
		ResourceLoader.THREAD_LOAD_FAILED, ResourceLoader.THREAD_LOAD_INVALID_RESOURCE:
			label.text = "Could not load the level."
			set_process(false)
```

```ini
; file: loading/loading_screen.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://loading_screen.gd" id="1_screen"]

[node name="LoadingScreen" type="Control"]
layout_mode = 3
anchors_preset = 15
anchor_right = 1.0
anchor_bottom = 1.0
script = ExtResource("1_screen")

[node name="Label" type="Label" parent="."]
layout_mode = 1
anchors_preset = 8
anchor_left = 0.5
anchor_top = 0.5
anchor_right = 0.5
anchor_bottom = 0.5
offset_left = -80.0
offset_top = -40.0
offset_right = 80.0
offset_bottom = -17.0
text = "Loading..."
horizontal_alignment = 1

[node name="Bar" type="ProgressBar" parent="."]
layout_mode = 1
anchors_preset = 8
anchor_left = 0.5
anchor_top = 0.5
anchor_right = 0.5
anchor_bottom = 0.5
offset_left = -200.0
offset_top = -10.0
offset_right = 200.0
offset_bottom = 17.0
```

```console
$ godot --headless --no-header --path loading --script make_level.gd
saved level: OK
$ godot --headless --no-header --path loading
request: OK
status of an unrequested path: true
status: IN_PROGRESS
status: LOADED
progress went backwards: false, final: 100.0%
BigLevel ready with 40 chunks, last key: (1999.0, 39.0)
```

The loading screen keeps running its `_process()` while the level loads on other threads; with a window you would see the bar fill. Then `change_scene_to_packed()` swaps the loading screen for the level ([guide 02](02-nodes-scenes-and-scene-tree.md) covers scene changes).

Rules for background loading:

- **Always collect the result** with `load_threaded_get()`. Until you do, the loader keeps the request (and the resource) alive.
- **Requesting a path that is already loading or loaded is fine**: you get the same resource; the cache is shared with `load()`.
- A plain `load()` of a path that is loading in the background waits for that load instead of starting another.
- **Do not touch the scene tree from loading threads**. The threaded loader only creates resources; nodes are created when *you* call `instantiate()` on the main thread. Instantiating a huge scene can itself take a while: if it does, split the level into parts and instantiate them over several frames.
- Resources whose loading has side effects in your scripts (an `_init()` that touches singletons) run on a worker thread here: keep `_init()` of resources free of scene-tree access.
- To preload *several* things (the level, its music, the player's skins), request them all at once and average their progress values.

## 13. `ResourcePreloader`

`ResourcePreloader` is a node that holds a named list of resources. The resources are loaded with the scene that contains the node, and stay in memory as long as the node exists. In the editor, select the node and use the *ResourcePreloader* bottom panel to add files; in code, `add_resource()`, `get_resource()`, `has_resource()`, `get_resource_list()`, `remove_resource()` and `rename_resource()`.

```ini
; file: sharing/sfx_bank.tscn
[gd_scene format=3]

[ext_resource type="Resource" path="res://goblin_stats.tres" id="1_goblin"]

[sub_resource type="Gradient" id="Gradient_fire"]
colors = PackedColorArray(1, 0.2, 0, 1, 1, 0.9, 0, 1)

[node name="Bank" type="ResourcePreloader"]
resources = [PackedStringArray("goblin", "fire"), [ExtResource("1_goblin"), SubResource("Gradient_fire")]]
```

```gdscript
# file: sharing/preloader_demo.gd
extends SceneTree

func _init() -> void:
	var bank: ResourcePreloader = load("res://sfx_bank.tscn").instantiate()
	print("names: ", bank.get_resource_list())
	print("goblin max_hp: ", bank.get_resource(&"goblin").max_hp)
	print("has ice: ", bank.has_resource(&"ice"))
	bank.add_resource(&"ice", Gradient.new())
	print("names now: ", bank.get_resource_list())
	bank.free()
	quit()
```

```console
$ godot --headless --no-header --path sharing --script preloader_demo.gd
names: ["goblin", "fire"]
goblin max_hp: 30
has ice: false
names now: ["goblin", "fire", "ice"]
```

The `resources` property is stored as a pair of arrays: names, then resources. In GDScript code, `preload()` constants or an exported `Dictionary[StringName, Resource]` usually do the same job with better typing; `ResourcePreloader` is handy when a scene should keep a set of resources alive (for example, all sound effects of a level, so they are not loaded the first time they play) and designers manage the list in the editor.

## 14. Custom resource formats

`ResourceFormatLoader` and `ResourceFormatSaver` teach `load()` and `ResourceSaver.save()` a new file format. Use them when a file format comes from another tool (a level editor, a dialogue tool, a spreadsheet export) and you want those files to behave like any other resource: loadable with `load()`, assignable in the Inspector, cached, loaded in the background.

A loader that turns a CSV table into an `ItemDatabase`-like resource:

```ini
; file: csvdb/project.godot
config_version=5

[application]

config/name="G04 CSV Format"
run/main_scene="res://main.tscn"
```

```gdscript
# file: csvdb/table.gd
## A table of rows, loaded from a .table file (CSV with a header line).
class_name Table
extends Resource

@export var columns: PackedStringArray = []
@export var rows: Array[Dictionary] = []


func find(column: String, value: Variant) -> Dictionary:
	for row: Dictionary in rows:
		if row.get(column) == value:
			return row
	return {}
```

```gdscript
# file: csvdb/table_loader.gd
## Loads .table files. A global class that extends ResourceFormatLoader is
## registered automatically when the game starts. Add @tool to also use it
## in the editor (FileSystem dock, Inspector).
@tool
class_name TableLoader
extends ResourceFormatLoader


func _get_recognized_extensions() -> PackedStringArray:
	return PackedStringArray(["table"])


func _handles_type(type: StringName) -> bool:
	return type == &"Resource"


func _get_resource_type(path: String) -> String:
	return "Resource" if path.get_extension() == "table" else ""


func _get_resource_script_class(path: String) -> String:
	return "Table" if path.get_extension() == "table" else ""


func _load(path: String, _original_path: String, _use_sub_threads: bool, _cache_mode: int) -> Variant:
	var file := FileAccess.open(path, FileAccess.READ)
	if file == null:
		return FileAccess.get_open_error()        # return an Error code on failure
	var table := Table.new()
	table.columns = file.get_csv_line()
	while not file.eof_reached():
		var values := file.get_csv_line()
		if values.size() != table.columns.size():
			continue                                # skips the empty last line
		var row: Dictionary = {}
		for i in values.size():
			var text := values[i]
			row[table.columns[i]] = text.to_int() if text.is_valid_int() else text
		table.rows.append(row)
	return table
```

```gdscript
# file: csvdb/table_saver.gd
@tool
class_name TableSaver
extends ResourceFormatSaver


func _get_recognized_extensions(resource: Resource) -> PackedStringArray:
	return PackedStringArray(["table"]) if resource is Table else PackedStringArray()


func _recognize(resource: Resource) -> bool:
	return resource is Table


func _save(resource: Resource, path: String, _flags: int) -> Error:
	var table := resource as Table
	var file := FileAccess.open(path, FileAccess.WRITE)
	if file == null:
		return FileAccess.get_open_error()
	file.store_csv_line(table.columns)
	for row: Dictionary in table.rows:
		var values := PackedStringArray()
		for column: String in table.columns:
			values.append(str(row.get(column, "")))
		file.store_csv_line(values)
	return OK
```

```gdscript
# file: csvdb/main.gd
extends Node

func _ready() -> void:
	var monsters: Table = load("res://monsters.table")
	print("columns: ", monsters.columns)
	print("rows: ", monsters.rows.size())
	print("orc: ", monsters.find("name", "Orc"))
	print("cached like any resource: ", load("res://monsters.table") == monsters)
	print("type without loading: ", ResourceLoader.get_resource_type("res://monsters.table"))

	monsters.rows.append({"name": "Troll", "hp": 80, "zone": "Swamp"})
	print("save: ", error_string(ResourceSaver.save(monsters, "user://monsters_v2.table")))
	print(FileAccess.get_file_as_string("user://monsters_v2.table"))
	get_tree().quit()
```

```ini
; file: csvdb/main.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://main.gd" id="1_main"]

[node name="Main" type="Node"]
script = ExtResource("1_main")
```

The data file is plain CSV, so we create it with `printf` (a CSV file has no room for a file-marker comment):

```console
$ printf 'name,hp,zone\nGoblin,12,Forest\nOrc,30,"Hills, North"\nWolf,9,Forest\n' > csvdb/monsters.table
$ { godot --headless --path csvdb --import; } >/dev/null 2>&1
$ godot --headless --no-header --path csvdb
columns: ["name", "hp", "zone"]
rows: 3
orc: { "name": "Orc", "hp": 30, "zone": "Hills, North" }
cached like any resource: true
type without loading: Resource
save: OK
name,hp,zone
Goblin,12,Forest
Orc,30,"Hills, North"
Wolf,9,Forest
Troll,80,Swamp
```

How it works and what to watch for:

- `_load()` returns the resource, or an `Error` code on failure. `get_csv_line()` handles quoted fields (`"Hills, North"`) and `store_csv_line()` adds the quotes back.
- `_handles_type()` and `_get_resource_type()` tell the engine what the file contains; `_get_resource_script_class()` lets the editor show it as a `Table`. Other optional virtuals: `_get_dependencies()` and `_rename_dependencies()` (if your format references other files), `_get_resource_uid()` (if it stores a UID), `_exists()`, `_recognize_path()`, `_get_classes_used()`.
- **Registration.** Global classes (`class_name`) that extend `ResourceFormatLoader` or `ResourceFormatSaver` are registered when the game starts. They are *not* registered for `--script` runs: there, call `ResourceLoader.add_resource_format_loader(TableLoader.new())` yourself. Without `class_name`, register them manually as well, and unregister with `remove_resource_format_loader()` when done.
- **Export.** By default the export includes only resources it knows. Add `*.table` to the export preset's *Resources → Filters to export non-resource files/folders* (in `export_presets.cfg`: `include_filter="*.table"`), or the files are missing from the exported game ([guide 14](14-export-debugging-performance-and-testing.md)).
- **Loader or importer?** A custom loader parses the original file *every time it is loaded*, also in the exported game. An **import plugin** (section 15) converts the file once, in the editor, into a normal resource that the game loads fast, and the original file is not shipped. Prefer an importer for formats that are expensive to parse or that you do not want to ship; prefer a loader for formats the game must read at run time, such as mods or files the player edits.

## 15. The import system

A PNG, a WAV or a glTF file is not a Godot resource. Godot does not load them directly in the game: the editor **imports** them first, converting each source file into an engine-ready resource (a GPU-friendly texture, a resampled sound, a scene), and the game loads the converted data. This keeps loading fast and lets you choose per file how it is converted.

How it works:

1. When the editor scans the project (at start-up, when it regains focus, or with `godot --headless --import`), it finds files that an **importer** recognizes (`.png`, `.jpg`, `.webp`, `.svg`, `.exr`, `.hdr`, `.wav`, `.ogg`, `.mp3`, `.glb`, `.gltf`, `.blend`, `.fbx`, `.obj`, `.ttf`, `.otf`, `.csv` translations...).
2. For each one it writes a sidecar file `NAME.import` with the importer name, the import options, the UID and the path of the result.
3. It runs the importer and writes the result into `res://.godot/imported/`, with an `.md5` file that records the source's hash. When the source or the options change, it re-imports.
4. `load("res://leaf.png")` reads `leaf.png.import`, follows its `path=` and loads the imported file. The original PNG is not touched at run time.
5. **The export ships the imported files and the `.import` files, not the sources.** An exported game has no `leaf.png`, so `FileAccess.open("res://leaf.png")` fails there, while `load()` works.

Commit the source files and their `.import` files to version control; never commit `.godot/`.

### Generating and importing some assets

So that this guide needs no binary files, a tool script generates an image, a sound and a 3D model:

```ini
; file: importing/project.godot
config_version=5

[application]

config/name="G04 Importing"
```

```gdscript
# file: importing/make_assets.gd
extends SceneTree

func _init() -> void:
	# A "foliage" image: 30% of the pixels are opaque, in a random pattern.
	var leaf := Image.create(64, 64, false, Image.FORMAT_RGBA8)
	for y in 64:
		for x in 64:
			var opaque := hash(Vector2i(x, y)) % 100 < 30
			leaf.set_pixel(x, y, Color(0.2, 0.7, 0.2, 1.0 if opaque else 0.0))
	print("leaf.png: ", error_string(leaf.save_png("res://leaf.png")))
	print("leaf_preserve.png: ", error_string(leaf.save_png("res://leaf_preserve.png")))

	# A tiny pixel-art sprite.
	var hero := Image.create(16, 16, false, Image.FORMAT_RGBA8)
	hero.fill(Color.ORANGE)
	print("hero.png: ", error_string(hero.save_png("res://hero.png")))

	# Half a second of a 440 Hz tone, 16-bit mono.
	var wav := AudioStreamWAV.new()
	wav.format = AudioStreamWAV.FORMAT_16_BITS
	wav.mix_rate = 22050
	var samples := PackedByteArray()
	samples.resize(11025 * 2)
	for i in 11025:
		samples.encode_s16(i * 2, int(sin(TAU * 440.0 * i / 22050.0) * 8000.0))
	wav.data = samples
	print("beep.wav: ", error_string(wav.save_to_wav("res://beep.wav")))

	# A glTF model: a crate with one box mesh.
	var crate := Node3D.new()
	crate.name = "Crate"
	var box := MeshInstance3D.new()
	box.name = "Box"
	box.mesh = BoxMesh.new()
	crate.add_child(box)
	box.owner = crate
	var gltf := GLTFDocument.new()
	var state := GLTFState.new()
	gltf.append_from_scene(crate, state)
	print("crate.glb: ", error_string(gltf.write_to_filesystem(state, "res://crate.glb")))
	crate.free()
	quit()
```

```console
$ godot --headless --no-header --path importing --script make_assets.gd
leaf.png: OK
leaf_preserve.png: OK
hero.png: OK
beep.wav: OK
crate.glb: OK
$ { godot --headless --path importing --import; } >/dev/null 2>&1
$ ls importing
beep.wav
beep.wav.import
crate.glb
crate.glb.import
hero.png
hero.png.import
leaf.png
leaf.png.import
leaf_preserve.png
leaf_preserve.png.import
make_assets.gd
make_assets.gd.uid
project.godot
$ ls importing/.godot/imported
beep.wav-bc4655fdf7ad7a97d3e9727a4f4dc437.md5
beep.wav-bc4655fdf7ad7a97d3e9727a4f4dc437.sample
crate.glb-11de5f70ef5d8500a8a6f5dba3849bb5.md5
crate.glb-11de5f70ef5d8500a8a6f5dba3849bb5.scn
hero.png-87aa9197b739ca3ad1031ac3d1b82853.ctex
hero.png-87aa9197b739ca3ad1031ac3d1b82853.md5
leaf.png-0e9d76829832ff594866ce6c2825e3d2.ctex
leaf.png-0e9d76829832ff594866ce6c2825e3d2.md5
leaf_preserve.png-5d01a515c9c10631001b31bfa457d746.ctex
leaf_preserve.png-5d01a515c9c10631001b31bfa457d746.md5
```

Every source file now has an `.import` file, and `.godot/imported/` holds the results: `.ctex` (compressed texture), `.sample` (imported WAV) and `.scn` (the glTF converted to a binary scene), each with an `.md5` file. The long hex part of each name is a hash of the source path, so two files with the same name in different folders do not collide.

### Anatomy of an `.import` file

```console
$ cat importing/leaf.png.import
[remap]

importer="texture"
type="CompressedTexture2D"
uid="uid://<any>"
path="res://.godot/imported/leaf.png-0e9d76829832ff594866ce6c2825e3d2.ctex"
metadata={
"vram_texture": false
}

[deps]

source_file="res://leaf.png"
dest_files=["res://.godot/imported/leaf.png-0e9d76829832ff594866ce6c2825e3d2.ctex"]

[params]

compress/mode=0
compress/high_quality=false
compress/high_quality_mode=0
compress/lossy_quality=0.7
compress/uastc_level=0
compress/rdo_quality_loss=0.0
compress/hdr_compression=1
compress/normal_map=0
compress/channel_pack=0
mipmaps/generate=false
mipmaps/limit=-1
mipmaps/preserve_alpha_test_coverage=false
mipmaps/alpha_test_threshold=0.5
roughness/mode=0
roughness/src_normal=""
process/channel_remap/red=0
process/channel_remap/green=1
process/channel_remap/blue=2
process/channel_remap/alpha=3
process/fix_alpha_border=true
process/premult_alpha=false
process/normal_map_invert_y=false
process/hdr_as_srgb=false
process/hdr_clamp_exposure=false
process/size_limit=0
detect_3d/compress_to=1
```

- **`[remap]`**: `importer` (which importer converts the file), `type` (the class `load()` returns), `uid` (the resource's UID, random per file), and `path` (the imported file). For textures imported in several GPU formats you see `path.s3tc=`, `path.etc2=` and so on; the engine picks the one the GPU supports. `metadata` is importer data, here "not a VRAM-compressed texture".
- **`[deps]`**: the source file and every file the importer produced.
- **`[params]`**: every import option, with its value. This is what the *Import* dock edits.

To change options in the editor: select the file in the FileSystem dock, open the **Import** dock (next to the Scene dock), change the options and click **Reimport**. The *Preset* menu in the Import dock applies presets ("2D Pixel", "3D", "Lossless"...) and can save the current options as the default for that importer (stored in `project.godot` under `[importer_defaults]`). Select several files to change them together. 3D scenes and some audio files also have an **Advanced Import Settings** dialog (double-click the file) for per-mesh, per-material and per-animation options; those land in the `_subresources` parameter.

Because `.import` files are text, you can also write them. A file with only some `[params]` gets the default for the rest. The next scan notices that the `.import` file changed and re-imports.

```gdscript
# file: importing/inspect_imports.gd
extends SceneTree

func _init() -> void:
	var leaf: Texture2D = load("res://leaf.png")
	var img := leaf.get_image()
	print("leaf.png -> %s, %s, mipmaps: %s" % [leaf.get_class(), img.get_size(), img.has_mipmaps()])

	var beep: AudioStreamWAV = load("res://beep.wav")
	print("beep.wav -> %s, %.2f s, %d Hz, loop mode %d" % [beep.get_class(), beep.get_length(), beep.mix_rate, beep.loop_mode])

	var crate: PackedScene = load("res://crate.glb")
	var node := crate.instantiate()
	print("crate.glb -> %s, root %s (%s), children: %s" % [crate.get_class(), node.name, node.get_class(),
			node.get_children().map(func(c: Node) -> String: return "%s:%s" % [c.name, c.get_class()])])
	node.free()

	print("type from the .import file: ", ResourceLoader.get_resource_type("res://leaf.png"))
	print("UID from the .import file: ", ResourceLoader.get_resource_uid("res://leaf.png") != -1)
	quit()
```

```console
$ godot --headless --no-header --path importing --script inspect_imports.gd
leaf.png -> CompressedTexture2D, (64, 64), mipmaps: false
beep.wav -> AudioStreamWAV, 0.50 s, 22050 Hz, loop mode 0
crate.glb -> PackedScene, root Crate (Node3D), children: ["Box:MeshInstance3D"]
type from the .import file: CompressedTexture2D
UID from the .import file: true
```

### Common import options

Textures (`importer="texture"`, the default for images):

| Option | What it does | Typical values |
|---|---|---|
| `compress/mode` | 0 Lossless (PNG/WebP in memory, exact), 1 Lossy (WebP), 2 VRAM Compressed (S3TC/BPTC on desktop, ETC2/ASTC on mobile: small in GPU memory, needed for 3D), 3 VRAM Uncompressed, 4 Basis Universal | 2D: Lossless; 3D: VRAM Compressed |
| `mipmaps/generate` | build smaller versions for distant/minified drawing | on for 3D textures, off for UI and pixel art |
| `mipmaps/preserve_alpha_test_coverage` | **new in 4.8**, see below | on for foliage, fences, hair |
| `process/fix_alpha_border` | bleed colors into transparent pixels to avoid dark halos | on |
| `process/premult_alpha` | premultiply color by alpha | off unless your shaders expect it |
| `process/size_limit` | downscale larger images | 0 (no limit) |
| `detect_3d/compress_to` | when the editor sees the texture used in 3D, switch it to VRAM compression | 1 (VRAM compressed) |
| `compress/normal_map`, `roughness/*` | normal-map and roughness handling for 3D materials | auto |

For pixel art, use the "2D Pixel" preset (lossless, no mipmaps) and set the project's default texture filter to *Nearest* (`rendering/textures/canvas_textures/default_texture_filter`); see [guide 05](05-2d.md). Other image importers exist for special cases: `texture_atlas` (pack many images into one), `cubemap_texture`, `2d_array_texture`, `3d_texture`, `bitmap` (a `BitMap` for click masks), `image` (a plain `Image` resource), and `font_data_image` (bitmap fonts).

Audio (`wav`, `oggvorbis`, `mp3` importers):

| Option | What it does |
|---|---|
| `edit/loop_mode` (WAV) / `loop` (Ogg, MP3) | loop the sound: WAV 0 detect from file, 1 disabled, 2 forward, 3 ping-pong, 4 backward |
| `edit/loop_begin`, `edit/loop_end` (WAV), `loop_offset` (Ogg, MP3) | loop points |
| `force/mono`, `force/max_rate`, `force/8_bit` (WAV) | reduce size |
| `edit/trim`, `edit/normalize` (WAV) | trim silence, normalize volume |
| `compress/mode` (WAV) | 0 PCM (exact), 1 IMA ADPCM, 2 Quite OK Audio (QOA, the default since 4.3; small and cheap to decode) |
| `bpm`, `beat_count`, `bar_beats` (Ogg, MP3) | musical metadata for interactive music |

3D scenes (`scene` importer, for `.glb`, `.gltf`, `.blend`, `.fbx`, `.obj` as scene): `nodes/root_type` and `nodes/root_name` (the type and name of the imported root), `nodes/root_scale`, `meshes/generate_lods`, `meshes/create_shadow_meshes`, `meshes/light_baking`, `animation/import`, `animation/fps`, `skins/use_named_skins`, and `nodes/use_name_suffixes` (node names ending in `-col`, `-rigid`, `-navmesh`... create physics bodies and navigation meshes). [Guide 07](07-3d-and-rendering.md) covers importing 3D scenes in depth.

Two special importers:

- **`keep`** ("Keep File (exported as is)" in the *Import As* menu): no conversion; the original file is exported unchanged. Use it for files your code reads itself with `FileAccess`, such as a JSON file you parse at run time or a WAV you decode yourself.
- **`skip`** ("Skip (not imported)"): the file is ignored and not exported. Use it for source files that live in the project folder but are not game data (a PSD next to its PNG, for example). A folder can be hidden from the editor entirely with an empty `.gdignore` file inside it.

### Changing options: foliage and "preserve alpha test coverage" (new in 4.8)

Foliage, fences and hair are often drawn with **alpha testing** (alpha scissor): a pixel is either drawn or discarded, depending on whether its alpha is above a threshold. Mipmaps *average* alpha, so in the small mip levels used at a distance, most pixels fall below the threshold and the foliage thins out and disappears. The new texture import option `mipmaps/preserve_alpha_test_coverage` (with `mipmaps/alpha_test_threshold`, default 0.5) rescales the alpha of each mip level so that the same fraction of pixels passes the test as in the full-size image. The same feature is available in code as new parameters of `Image.generate_mipmaps(renormalize, preserve_alpha_test_coverage, alpha_test_threshold)`.

We give the two leaf images different options by writing their `.import` files, re-import, and measure the share of pixels above the threshold in each mip level:

```ini
; file: importing/leaf.png.import
[remap]

importer="texture"
type="CompressedTexture2D"

[params]

compress/mode=0
mipmaps/generate=true
```

```ini
; file: importing/leaf_preserve.png.import
[remap]

importer="texture"
type="CompressedTexture2D"

[params]

compress/mode=0
mipmaps/generate=true
mipmaps/preserve_alpha_test_coverage=true
mipmaps/alpha_test_threshold=0.5
```

```gdscript
# file: importing/coverage.gd
extends SceneTree

## Share of pixels whose alpha is >= 0.5 in one mip level of an RGBA8 image.
func coverage(img: Image, level: int) -> float:
	var w := maxi(img.get_width() >> level, 1)
	var h := maxi(img.get_height() >> level, 1)
	var start := img.get_mipmap_offset(level)
	var data := img.get_data().slice(start, start + w * h * 4)
	var passing := 0
	for i in range(3, data.size(), 4):
		if data[i] >= 128:
			passing += 1
	return float(passing) / (w * h)


func _init() -> void:
	for path: String in ["res://leaf.png", "res://leaf_preserve.png"]:
		var img := (load(path) as Texture2D).get_image()
		var line := "%-24s" % path.get_file()
		for level in img.get_mipmap_count() + 1:
			line += " %4.2f" % coverage(img, level)
		print(line)
	quit()
```

```console
$ { godot --headless --path importing --import; } >/dev/null 2>&1
$ godot --headless --no-header --path importing --script coverage.gd
leaf.png                 0.31 0.35 0.12 0.00 0.00 0.00 0.00
leaf_preserve.png        0.31 0.35 0.35 0.36 0.31 0.50 0.00
```

The columns are mip levels 0 (64×64) to 6 (1×1). Without the option, coverage collapses to zero from the 8×8 level on: at a distance, the bush is gone. With it, coverage stays near the original 30% down to 2×2 (a 1×1 level cannot hold 30%). The option only matters for textures drawn with alpha testing; for alpha-blended textures, leave it off. Materials and alpha scissor are covered in [guide 07](07-3d-and-rendering.md).

### Texture streaming importer (new in 4.8)

Godot 4.8 adds **texture mip streaming** for the Forward+ and Mobile renderers: large 3D textures keep only the mip levels that the camera currently needs in GPU memory, loading finer levels as you get closer, within a memory budget. It is switched on with the project setting `rendering/textures/streaming/enabled` (with `memory_budget_mb`, `min_lod`, `max_lod` and friends), and a texture takes part when it is imported with the **`streamed_texture_2d`** importer (*Import As → Streamed Texture 2D* in the Import dock). The result is a `StreamedTexture2D` stored as `.stex` files:

```ini
; file: importing/hero.png.import
[remap]

importer="streamed_texture_2d"
type="StreamedTexture2D"
```

```console
$ { godot --headless --path importing --import; } >/dev/null 2>&1
$ grep -E '^(importer|type|path)' importing/hero.png.import
importer="streamed_texture_2d"
type="StreamedTexture2D"
path.s3tc="res://.godot/imported/hero.png-87aa9197b739ca3ad1031ac3d1b82853.s3tc.stex"
$ sed -n '/\[params\]/,$p' importing/hero.png.import | tail -n +3
compress/high_quality=false
compress/hdr_compression=1
compress/normal_map=0
compress/channel_pack=0
roughness/mode=0
roughness/src_normal=""
streaming/min_lod_override=0
streaming/max_lod_override=0
```

The streamed importer always produces VRAM-compressed data (here S3TC/BPTC, the desktop formats), and has its own options such as `streaming/min_lod_override` and `streaming/max_lod_override`. The run-time side (the `TextureStreaming` singleton, budgets, the viewport's *Textures* debug menu) is in [guide 07](07-3d-and-rendering.md).

### Re-importing from the command line

```console
$ # skip-test (shown for reference; the commands above are the real runs)
$ godot --headless --path my_project --import
```

`--import` starts the editor without a window, scans the project, imports everything that is new or changed, and quits. Use it:

- in CI before running tests or exporting, because a fresh checkout has no `.godot/` folder;
- after changing `.import` files outside the editor;
- after switching branches, to avoid the import wait when the editor opens.

`--export-release` and `--export-debug` import first as well. To force a full re-import, delete `.godot/imported/` (or the whole `.godot/`) and run `--import` again.

### Loading images and sounds that were not imported

Imported resources must exist when the game is exported. Files that the *player* provides at run time (a screenshot, a custom avatar, a mod's sounds) cannot be imported; load them from the raw bytes instead:

```gdscript
# file: importing/runtime_load.gd
extends SceneTree

func _init() -> void:
	# Pretend the player dropped an image and a sound into user://.
	DirAccess.copy_absolute(ProjectSettings.globalize_path("res://hero.png"), OS.get_user_data_dir().path_join("avatar.png"))
	DirAccess.copy_absolute(ProjectSettings.globalize_path("res://beep.wav"), OS.get_user_data_dir().path_join("custom.wav"))

	var image := Image.load_from_file("user://avatar.png")
	var texture := ImageTexture.create_from_image(image)
	print("avatar: ", texture.get_class(), " ", texture.get_size())

	var sound := AudioStreamWAV.load_from_file("user://custom.wav")
	print("sound: ", sound.get_class(), " %.2f s" % sound.get_length())

	# load() does not work for files that were never imported:
	print("ResourceLoader.exists(user://avatar.png): ", ResourceLoader.exists("user://avatar.png"))
	quit()
```

```console
$ godot --headless --no-header --path importing --script runtime_load.gd
avatar: ImageTexture (16.0, 16.0)
sound: AudioStreamWAV 0.50 s
ResourceLoader.exists(user://avatar.png): false
```

`Image.load_from_file()` supports PNG, JPEG, WebP, SVG, BMP, TGA, KTX, DDS, HDR and EXR (the formats compiled into the build); `AudioStreamOggVorbis.load_from_file()` and `AudioStreamMP3.load_from_file()` (MP3: set `data` from the bytes) cover the other sound formats. glTF files can be loaded at run time with `GLTFDocument.append_from_file()` + `generate_scene()`.

### Import plugins

When none of the built-in importers fits (a custom level format, a spreadsheet you want to turn into resources), an **`EditorImportPlugin`** adds a new importer: it declares the extensions it handles, its options and presets, and implements `_import()`, which reads the source and saves a resource with `ResourceSaver.save()` to the path the editor gives it. The editor then treats your format like PNG: `.import` files, re-import on change, options in the Import dock, and only the converted resource is exported. Writing one requires an editor plugin; see [guide 13](13-csharp-gdextension-and-editor-plugins.md). Compare with a run-time `ResourceFormatLoader` in [section 14](#14-custom-resource-formats).

## 16. `res://`, `user://` and the real file system

Godot code uses virtual paths:

| Prefix | Meaning | Writable? |
|---|---|---|
| `res://` | the project folder (in the editor), the PCK/APK contents (exported) | in the editor: yes. Exported: see below |
| `user://` | a per-game, per-user data folder | always |
| `uid://` | a resource by UID (only for loading resources) | no |
| absolute (`/home/me/x.txt`, `C:/Users/me/x.txt`) | the real file system | as the OS allows |

Godot always uses `/` as the separator, also on Windows (`C:/Users/...`). `ProjectSettings.globalize_path()` turns a virtual path into a real one, and `localize_path()` does the reverse.

### Where `user://` is

| Platform | Default `user://` | With `application/config/use_custom_user_dir` |
|---|---|---|
| Windows | `%APPDATA%\Godot\app_userdata\[project name]` | `%APPDATA%\[custom_user_dir_name or project name]` |
| macOS | `~/Library/Application Support/Godot/app_userdata/[project name]` | `~/Library/Application Support/[name]` |
| Linux | `~/.local/share/godot/app_userdata/[project name]` (respects `$XDG_DATA_HOME`) | `~/.local/share/[name]` |
| Android | the app's internal storage (`/data/data/[package]/files`); removed when the app is uninstalled | same |
| iOS | the app's `Documents` folder | same |
| Web | an in-browser virtual file system persisted in IndexedDB, per origin | same |

For a shipped game, turn on **`application/config/use_custom_user_dir`** and set **`application/config/custom_user_dir_name`** (for example `"MyStudio/MyGame"`). Otherwise the save folder is named after the project inside a folder called `Godot`, which looks odd to players and changes if you rename the project.

```ini
; file: paths/project.godot
config_version=5

[application]

config/name="G04 Paths"
run/main_scene="res://main.tscn"
```

```gdscript
# file: paths/where.gd
extends SceneTree

func _init() -> void:
	print("user:// = ", OS.get_user_data_dir())
	print("globalize user://saves/1.json = ", ProjectSettings.globalize_path("user://saves/1.json"))
	print("globalize res:// = ", ProjectSettings.globalize_path("res://"))
	print("localize back = ", ProjectSettings.localize_path(ProjectSettings.globalize_path("res://where.gd")))
	print("OS data dir = ", OS.get_data_dir())
	print("OS config dir = ", OS.get_config_dir())
	print("OS cache dir = ", OS.get_cache_dir())
	print("documents = ", OS.get_system_dir(OS.SYSTEM_DIR_DOCUMENTS))
	quit()
```

```console
$ godot --headless --no-header --path paths --script where.gd
user:// = /home/<any>/.local/share/godot/app_userdata/G04 Paths
globalize user://saves/1.json = /home/<any>/.local/share/godot/app_userdata/G04 Paths/saves/1.json
globalize res:// = /home/<any>/paths/
localize back = res://where.gd
OS data dir = /home/<any>/.local/share
OS config dir = /home/<any>/.config
OS cache dir = /home/<any>/.cache
documents = /home/<any>/Documents
```

`OS.get_data_dir()`, `get_config_dir()` and `get_cache_dir()` are the OS's base folders (useful if you want to follow platform conventions yourself); `get_system_dir()` returns well-known folders such as Documents, Pictures and Downloads. To let the player open their save folder, call `OS.shell_open(ProjectSettings.globalize_path("user://"))` (desktop only).

### `res://` in an exported game

The usual rule is "`res://` is read-only once exported". What actually happens on desktop is more subtle, and worth seeing once. We export this project for Linux with the real export template and run it:

```gdscript
# file: paths/main.gd
extends Node

func _ready() -> void:
	print("running an export template: ", OS.has_feature("template"))
	print("res://main.gd exists as a file: ", FileAccess.file_exists("res://main.gd"))
	print("res://main.gd loadable: ", ResourceLoader.exists("res://main.gd"))
	print("files really in res://: ", DirAccess.get_files_at("res://"))

	var file := FileAccess.open("res://notes.txt", FileAccess.WRITE)
	print("open res://notes.txt for writing: ", error_string(FileAccess.get_open_error()))
	file.store_string("written at run time")
	file.close()
	print("res://notes.txt is really: ", ProjectSettings.globalize_path("res://notes.txt"))

	var save := FileAccess.open("user://notes.txt", FileAccess.WRITE)
	print("open user://notes.txt for writing: ", error_string(FileAccess.get_open_error()))
	save.close()
	get_tree().quit()
```

```ini
; file: paths/main.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://main.gd" id="1_main"]

[node name="Main" type="Node"]
script = ExtResource("1_main")
```

```ini
; file: paths/export_presets.cfg
[preset.0]

name="Linux"
platform="Linux"
runnable=true
export_filter="all_resources"
include_filter=""
exclude_filter="where.gd"
export_path="build/game.x86_64"

[preset.0.options]

binary_format/architecture="x86_64"
```

```console
$ cd paths
$ { godot --headless --path . --import; } >/dev/null 2>&1
$ mkdir -p build
$ { godot --headless --path . --export-release Linux build/game.x86_64; } >/dev/null 2>&1
$ ls build
game.pck
game.x86_64
$ ./build/game.x86_64 --headless 2>&1 | tail -n +3
running an export template: true
res://main.gd exists as a file: false
res://main.gd loadable: true
files really in res://: ["main.gd.remap", "main.gdc", "main.tscn.remap", "project.binary"]
open res://notes.txt for writing: OK
res://notes.txt is really: notes.txt
open user://notes.txt for writing: OK
$ ls build
game.pck
game.x86_64
notes.txt
$ rm -rf build
```

What this shows:

- **`main.gd` is not a file in the export.** Scripts are stored compiled (`main.gdc`) with a `.remap` file, `.tscn` files are converted to binary, and images exist only as imported data. `FileAccess.file_exists("res://main.gd")` is `false`, but `ResourceLoader.exists()` and `load()` work. Never use `FileAccess` to check for resources.
- **`DirAccess` on `res://` sees the packed names** (`main.gd.remap`, `project.binary`...), not the names you know. Use `ResourceLoader.list_directory()` to list resources (section 11).
- **Writing to `res://` "worked" here, but not where you think.** On desktop, a path in `res://` that is not in the PCK falls back to the folder of the executable, so `notes.txt` landed next to `game.x86_64`. The PCK itself is never modified. If the game is installed in a read-only location (`C:\Program Files`, a macOS `.app` bundle, a Linux package, Steam's install folder with restricted permissions), the write fails. On Android, iOS and the Web, `res://` is inside the package and every write fails. **Write only to `user://`.**

(The export command, like `--import`, sometimes aborts while shutting down in 4.8.0, after the files are written; hence the `{ ...; }` again. The export ships compiled scripts and binary scenes; [guide 14](14-export-debugging-performance-and-testing.md) explains export presets and PCK files.)

## 17. `FileAccess`

`FileAccess` reads and writes files: text, binary, compressed and encrypted. You open a file with a static method, which returns a `FileAccess` object or `null`:

```gdscript
var file := FileAccess.open("user://log.txt", FileAccess.WRITE)
if file == null:
	push_error("cannot open: %s" % error_string(FileAccess.get_open_error()))
	return
file.store_line("hello")
# The file is closed when 'file' goes out of scope (FileAccess is RefCounted),
# or explicitly with file.close().
```

| Mode | Reads | Writes | File must exist | Truncates |
|---|---|---|---|---|
| `READ` | yes | no | yes | no |
| `WRITE` | no | yes | no (created) | **yes** |
| `READ_WRITE` | yes | yes | yes | no |
| `WRITE_READ` | yes | yes | no (created) | **yes** |

To *append*, open with `READ_WRITE` (or `WRITE` if it does not exist) and call `seek_end()` first. There is no append mode.

### Text

```ini
; file: files/project.godot
config_version=5

[application]

config/name="G04 Files"
```

```gdscript
# file: files/text_files.gd
extends SceneTree

func _init() -> void:
	var path := "user://journal.txt"

	# Write: store_line adds "\n", store_string does not.
	var out := FileAccess.open(path, FileAccess.WRITE)
	out.store_line("Day 1: found a sword")
	out.store_line("Day 2: lost the sword")
	out.store_string("Day 3: ")
	out.store_string("found it again\n")
	out.close()

	# Append: READ_WRITE + seek_end.
	var app := FileAccess.open(path, FileAccess.READ_WRITE)
	app.seek_end()
	app.store_line("Day 4: sold it")
	app.close()

	# Read line by line.
	var inp := FileAccess.open(path, FileAccess.READ)
	var n := 0
	while not inp.eof_reached():
		var line := inp.get_line()
		if line.is_empty() and inp.eof_reached():
			break                      # the empty "line" after the last \n
		n += 1
		print("%d: %s" % [n, line])
	print("length in bytes: ", inp.get_length(), ", position: ", inp.get_position())
	inp.close()

	# Read everything at once.
	print("lines: ", FileAccess.get_file_as_string(path).strip_edges().split("\n").size())

	# CSV with quoting.
	var csv := FileAccess.open("user://scores.csv", FileAccess.WRITE)
	csv.store_csv_line(PackedStringArray(["name", "score", "comment"]))
	csv.store_csv_line(PackedStringArray(["Ana", "120", "fast, clean"]))
	csv.store_csv_line(PackedStringArray(["Bo", "95", "said \"gg\""]))
	csv.close()
	print(FileAccess.get_file_as_string("user://scores.csv").strip_edges())
	var rd := FileAccess.open("user://scores.csv", FileAccess.READ)
	rd.get_csv_line()                  # header
	print("row 2: ", rd.get_csv_line())
	print("row 3: ", rd.get_csv_line())

	# Errors: a missing file.
	var missing := FileAccess.open("user://nope.txt", FileAccess.READ)
	print("missing: ", missing, ", error: ", error_string(FileAccess.get_open_error()))
	print("get_file_as_string of a missing file: '%s'" % FileAccess.get_file_as_string("user://nope.txt"))
	quit()
```

```console
$ godot --headless --no-header --path files --script text_files.gd
1: Day 1: found a sword
2: Day 2: lost the sword
3: Day 3: found it again
4: Day 4: sold it
length in bytes: 80, position: 80
lines: 4
name,score,comment
Ana,120,"fast, clean"
Bo,95,"said ""gg"""
row 2: ["Ana", "120", "fast, clean"]
row 3: ["Bo", "95", "said \"gg\""]
missing: <Object#null>, error: File not found
get_file_as_string of a missing file: ''
```

Things to know:

- **Text is UTF-8.** `store_string()` writes UTF-8; `get_line()` and `get_as_text()` decode UTF-8. Line endings: `get_line()` strips `\n` and `\r\n`. For other encodings, read bytes with `get_buffer()` and decode with `get_string_from_utf16()`, `get_string_from_ascii()` and friends.
- **`eof_reached()` becomes true only after a read hits the end**, so a file ending with `\n` yields one extra empty line in a `while not eof_reached()` loop. Skip it, as above, or split `get_as_text()` instead.
- **`store_*` methods return `bool`** (since 4.4): `false` means the write failed (disk full, file not writable). `get_error()` gives details.
- `FileAccess.get_file_as_string()` and `get_file_as_bytes()` are one-call reads; on failure they return an empty value and set `get_open_error()`.

### Binary: writing a WAV file by hand

Binary files store numbers in a fixed number of bytes. `FileAccess` writes **little-endian** by default (set `big_endian = true` for the other order):

| Method pair | Bytes | Notes |
|---|---|---|
| `store_8` / `get_8` | 1 | unsigned 0..255; for signed values, convert yourself |
| `store_16` / `get_16` | 2 | unsigned |
| `store_32` / `get_32` | 4 | unsigned |
| `store_64` / `get_64` | 8 | signed `int` |
| `store_half` / `get_half` | 2 | 16-bit float |
| `store_float` / `get_float` | 4 | 32-bit float |
| `store_double` / `get_double` | 8 | 64-bit float |
| `store_real` / `get_real` | 4 or 8 | size of `real_t` in this build (4 unless built with double precision) |
| `store_pascal_string` / `get_pascal_string` | 4 + n | length-prefixed UTF-8 |
| `store_buffer` / `get_buffer(n)` | n | raw bytes |

A real use: the WAV format. This writes a WAV header and samples byte by byte, then lets Godot's own WAV loader check the result:

```gdscript
# file: files/write_wav.gd
extends SceneTree

const RATE := 22050

func _init() -> void:
	var samples := PackedByteArray()
	samples.resize(RATE * 2)                       # 1 s, 16-bit mono
	for i in RATE:
		var value := int(sin(TAU * 330.0 * i / RATE) * 12000.0)
		samples.encode_s16(i * 2, value)

	var f := FileAccess.open("user://tone.wav", FileAccess.WRITE)
	f.store_buffer("RIFF".to_ascii_buffer())
	f.store_32(36 + samples.size())                # size of the rest of the file
	f.store_buffer("WAVE".to_ascii_buffer())
	f.store_buffer("fmt ".to_ascii_buffer())
	f.store_32(16)                                 # size of the fmt chunk
	f.store_16(1)                                  # PCM
	f.store_16(1)                                  # channels
	f.store_32(RATE)                               # sample rate
	f.store_32(RATE * 2)                           # bytes per second
	f.store_16(2)                                  # bytes per frame
	f.store_16(16)                                 # bits per sample
	f.store_buffer("data".to_ascii_buffer())
	f.store_32(samples.size())
	f.store_buffer(samples)
	print("written: ", f.get_position(), " bytes")
	f.close()

	# Read the header back field by field.
	var r := FileAccess.open("user://tone.wav", FileAccess.READ)
	print("magic: ", r.get_buffer(4).get_string_from_ascii(), ", rest: ", r.get_32())
	r.seek(22)                                     # jump to "channels"
	print("channels: ", r.get_16(), ", rate: ", r.get_32())

	# Godot's WAV loader agrees.
	var stream := AudioStreamWAV.load_from_file("user://tone.wav")
	print("loaded: %.2f s at %d Hz, stereo: %s" % [stream.get_length(), stream.mix_rate, stream.stereo])
	quit()
```

```console
$ godot --headless --no-header --path files --script write_wav.gd
written: 44144 bytes
magic: RIFF, rest: 44136
channels: 1, rate: 22050
loaded: 1.00 s at 22050 Hz, stereo: false
```

### Signed values, endianness and floats

```gdscript
# file: files/binary_details.gd
extends SceneTree

func _init() -> void:
	var f := FileAccess.open("user://numbers.bin", FileAccess.WRITE_READ)
	f.store_8(-1)            # stored as 255: store_8 keeps the low 8 bits
	f.store_16(-2)           # stored as 65534
	f.store_64(-3)           # 64-bit values are signed
	f.store_float(0.1)       # 32-bit: loses precision
	f.store_double(0.1)
	f.store_half(0.1)
	f.store_pascal_string("héllo")
	f.big_endian = true
	f.store_32(1)
	f.big_endian = false

	f.seek(0)
	var byte := f.get_8()
	print("get_8: ", byte, " as signed: ", byte - 256 if byte > 127 else byte)
	var short := f.get_16()
	print("get_16: ", short, " as signed: ", (short + 32768) % 65536 - 32768)
	print("get_64: ", f.get_64())
	print("float: %.10f  double: %.10f  half: %.10f" % [f.get_float(), f.get_double(), f.get_half()])
	print("pascal: ", f.get_pascal_string())
	print("last 4 bytes (big-endian 1): ", f.get_buffer(4))
	print("eof: ", f.eof_reached(), ", length: ", f.get_length())
	f.get_8()
	print("after reading past the end: eof ", f.eof_reached(), ", error ", error_string(f.get_error()))
	quit()
```

```console
$ godot --headless --no-header --path files --script binary_details.gd
get_8: 255 as signed: -1
get_16: 65534 as signed: -2
get_64: -3
float: 0.1000000015  double: 0.1000000000  half: 0.0999755859
pascal: héllo
last 4 bytes (big-endian 1): [0, 0, 0, 1]
eof: false, length: 39
after reading past the end: eof true, error End of file
```

`PackedByteArray` has the same tools without a file: `encode_u8/s8/u16/s16/u32/s32/u64/s64/half/float/double(offset, value)` and the `decode_*` counterparts, which handle signed values for you (section 22).

### `store_var` and `get_var`

`store_var(value)` writes any `Variant` (numbers, strings, vectors, arrays, dictionaries, packed arrays...) in Godot's binary serialization format, with a length prefix, and `get_var()` reads it back with its type. This is the quickest way to write a binary save file:

```gdscript
# file: files/store_var_demo.gd
extends SceneTree

func _init() -> void:
	var data := {
		"name": "Ana",
		"level": 7,
		"position": Vector2(120.5, 64),
		"inventory": [&"sword", &"potion"],
		"visited": PackedInt32Array([1, 4, 9]),
		"color": Color.TEAL,
	}
	var f := FileAccess.open("user://quick.save", FileAccess.WRITE)
	f.store_var(data)
	f.store_var(42)
	f.close()
	print("file size: ", FileAccess.get_size("user://quick.save"), " bytes")

	var r := FileAccess.open("user://quick.save", FileAccess.READ)
	var back: Dictionary = r.get_var()
	var answer: int = r.get_var()
	print(back)
	print("position type: ", type_string(typeof(back.position)), ", answer: ", answer)
	print("equal: ", back == data)

	# Objects are NOT stored unless you ask (and you should not, see section 21).
	var w := FileAccess.open("user://object.save", FileAccess.WRITE)
	w.store_var(Curve.new())
	w.close()
	var o := FileAccess.open("user://object.save", FileAccess.READ)
	print("object read back without allow_objects: ", o.get_var().get_class())
	quit()
```

```console
$ godot --headless --no-header --path files --script store_var_demo.gd
file size: 232 bytes
{ "name": "Ana", "level": 7, "position": (120.5, 64.0), "inventory": [&"sword", &"potion"], "visited": [1, 4, 9], "color": (0.0, 0.502, 0.502, 1.0) }
position type: Vector2, answer: 42
equal: true
object read back without allow_objects: EncodedObjectAsID
```

Note that types survive: `Vector2`, `StringName`, `PackedInt32Array` and `Color` come back as themselves, which JSON cannot do (section 20). An object stored without `full_objects = true` is written as its instance ID only, and comes back as an `EncodedObjectAsID` placeholder, not as the object. The format is described in section 21.

### Compressed files

`open_compressed(path, mode, compression)` wraps a file in a block compressor. Reading requires the same compression mode:

```gdscript
# file: files/compressed.gd
extends SceneTree

func _init() -> void:
	var text := ""
	for i in 2000:
		text += "enemy_%d spawned at (%d, %d)\n" % [i % 20, i % 100, i % 37]

	var plain := FileAccess.open("user://log_plain.txt", FileAccess.WRITE)
	plain.store_string(text)
	plain.close()
	print("plain:   %6d bytes" % FileAccess.get_size("user://log_plain.txt"))

	var modes := {
		"FASTLZ": FileAccess.COMPRESSION_FASTLZ,
		"DEFLATE": FileAccess.COMPRESSION_DEFLATE,
		"ZSTD": FileAccess.COMPRESSION_ZSTD,
		"GZIP": FileAccess.COMPRESSION_GZIP,
	}
	for mode_name: String in modes:
		var path := "user://log_%s.bin" % mode_name.to_lower()
		var f := FileAccess.open_compressed(path, FileAccess.WRITE, modes[mode_name])
		f.store_string(text)
		f.close()
		var r := FileAccess.open_compressed(path, FileAccess.READ, modes[mode_name])
		var same := r.get_as_text() == text
		print("%-8s %6d bytes, round trip ok: %s" % [mode_name + ":", FileAccess.get_size(path), same])

	# A plain open sees Godot's own container format, not raw zstd/gzip data.
	var raw := FileAccess.get_file_as_bytes("user://log_gzip.bin")
	print("magic of the GZIP file: ", raw.slice(0, 4).get_string_from_ascii())
	quit()
```

```console
$ godot --headless --no-header --path files --script compressed.gd
plain:    56258 bytes
FASTLZ:   19929 bytes, round trip ok: true
DEFLATE:  10796 bytes, round trip ok: true
ZSTD:      9817 bytes, round trip ok: true
GZIP:     10964 bytes, round trip ok: true
magic of the GZIP file: GCPF
```

The files have a Godot-specific header (magic `GCPF`) and are compressed in blocks, so they are not `.gz` or `.zst` files that other tools can open. The compression mode is not detected when reading: always open a file with the mode it was written with (store the mode in your format if it can vary); for data that other tools must read, compress a buffer with `PackedByteArray.compress()` and write that, or use `ZIPPacker`. `COMPRESSION_BROTLI` exists for decompression only.

### Encrypted files

`open_encrypted_with_pass(path, mode, password)` encrypts with AES-256 (CFB mode) using a key derived from the password, and stores an MD5 of the content to detect a wrong password or tampering. `open_encrypted(path, mode, key)` takes a 32-byte key directly.

```gdscript
# file: files/encrypted.gd
extends SceneTree

func _init() -> void:
	var f := FileAccess.open_encrypted_with_pass("user://secret.dat", FileAccess.WRITE, "correct horse")
	f.store_var({"gold": 9999, "unlocked": ["all"]})
	f.close()
	var bytes := FileAccess.get_file_as_bytes("user://secret.dat")
	print("size: ", bytes.size(), ", magic: ", bytes.slice(0, 4).get_string_from_ascii())

	var ok := FileAccess.open_encrypted_with_pass("user://secret.dat", FileAccess.READ, "correct horse")
	print("right password: ", ok.get_var())

	var bad := FileAccess.open_encrypted_with_pass("user://secret.dat", FileAccess.READ, "wrong")
	print("wrong password: ", bad, ", error: ", error_string(FileAccess.get_open_error()))

	# A raw 32-byte key (for example from Crypto.generate_random_bytes(32)):
	var key := "0123456789abcdef0123456789abcdef".to_utf8_buffer()
	var k := FileAccess.open_encrypted("user://secret2.dat", FileAccess.WRITE, key)
	k.store_string("with a raw key")
	k.close()
	print(FileAccess.open_encrypted("user://secret2.dat", FileAccess.READ, key).get_as_text())
	quit()
```

```console
$ godot --headless --no-header --path files --script encrypted.gd
size: 124, magic: GDEC
right password: { "gold": 9999, "unlocked": ["all"] }
ERROR: The MD5 sum of the decrypted file does not match the expected value. It could be that the file is corrupt, or that the provided decryption key is invalid.
   at: open_and_parse (core/io/file_access_encrypted.cpp:90)
   GDScript backtrace (most recent call first):
       [0] _init (res://encrypted.gd:14)
wrong password: <Object#null>, error: File corrupt
with a raw key
```

**What encryption does and does not protect.** The password or key must be in your game, so anyone who decompiles the game can find it. Encrypting save files stops casual editing with a text editor and makes cheating less convenient; it does not stop a determined player, and it is not a way to protect data from the player. Use it when you want saves to be "not trivially editable", and validate the data you load anyway. (`ConfigFile` has `save_encrypted_pass()` / `load_encrypted_pass()` with the same format.) To protect the *game files* themselves, Godot can encrypt the PCK at export with a key compiled into custom export templates ([guide 14](14-export-debugging-performance-and-testing.md)).

### Static helpers and file metadata

```gdscript
# file: files/file_info.gd
extends SceneTree

func _init() -> void:
	var path := "user://journal.txt"
	print("exists: ", FileAccess.file_exists(path), ", size: ", FileAccess.get_size(path))
	print("md5:    ", FileAccess.get_md5(path))
	print("sha256: ", FileAccess.get_sha256(path))
	var modified := FileAccess.get_modified_time(path)
	print("modified within the last minute: ", Time.get_unix_time_from_system() - modified < 60)
	print("permissions: %o" % FileAccess.get_unix_permissions(path))

	# A temporary file, deleted when the object is freed (unless keep = true).
	var tmp := FileAccess.create_temp(FileAccess.WRITE_READ, "g04", "txt")
	tmp.store_string("scratch data")
	var tmp_path := tmp.get_path_absolute()
	print("temp file exists while open: ", FileAccess.file_exists(tmp_path))
	tmp = null
	print("temp file exists after release: ", FileAccess.file_exists(tmp_path))

	# resize() truncates or extends an open file.
	var f := FileAccess.open("user://numbers.bin", FileAccess.READ_WRITE)
	f.resize(4)
	f.close()
	print("resized: ", FileAccess.get_size("user://numbers.bin"))
	quit()
```

```console
$ godot --headless --no-header --path files --script file_info.gd
exists: true, size: 80
md5:    6235ac0d614d947e7383df06da092fb1
sha256: e9f0b89eaed5038e495b727478540b7b3e095e5499b68035c72735ed1c699fd6
modified within the last minute: true
permissions: 644
temp file exists while open: true
temp file exists after release: false
resized: 4
```

Other static helpers: `get_access_time()`, `get_read_only_attribute()` / `set_read_only_attribute()`, `get_hidden_attribute()` / `set_hidden_attribute()` (Windows and macOS), `set_unix_permissions()`, and extended attributes (`get_extended_attribute()` and friends, for file systems that support them).

## 18. `DirAccess`

`DirAccess` lists, creates, renames, copies and deletes files and folders. Most operations have a static form (`make_dir_recursive_absolute(path)`) and an instance form on a `DirAccess` opened at a folder (`dir.make_dir_recursive("sub")`, relative to that folder).

```gdscript
# file: files/dirs.gd
extends SceneTree

func _init() -> void:
	# Create a small tree.
	print("make_dir_recursive: ", error_string(DirAccess.make_dir_recursive_absolute("user://saves/slot_1/thumbs")))
	DirAccess.make_dir_recursive_absolute("user://saves/slot_2")
	for p: String in ["user://saves/slot_1/game.json", "user://saves/slot_1/thumbs/shot.png", "user://saves/slot_2/game.json", "user://saves/.hidden"]:
		FileAccess.open(p, FileAccess.WRITE).store_string("x")

	# Simple listing (static).
	print("folders: ", DirAccess.get_directories_at("user://saves"))
	print("files in slot_1: ", DirAccess.get_files_at("user://saves/slot_1"))

	# Recursive listing.
	print("tree:")
	_walk("user://saves", 1)

	# Hidden files are skipped unless include_hidden is true.
	var dir := DirAccess.open("user://saves")
	print("hidden by default: ", dir.get_files())
	dir.include_hidden = true
	print("with include_hidden: ", dir.get_files())

	# Copy, rename, remove.
	print("copy (relative): ", error_string(dir.copy("slot_2/game.json", "slot_2/game.bak")))
	print("copy (full paths): ", error_string(dir.copy("user://saves/slot_2/game.json", "user://saves/slot_2/game.bak")))
	print("files in slot_2: ", DirAccess.get_files_at("user://saves/slot_2"))
	print("rename: ", error_string(dir.rename("slot_2", "slot_3")))
	print("folders now: ", dir.get_directories())
	print("remove non-empty folder: ", error_string(dir.remove("slot_3")))
	print("remove recursively: ", error_string(_remove_tree("user://saves/slot_3")))
	print("folders now: ", dir.get_directories())

	print("exists: ", DirAccess.dir_exists_absolute("user://saves/slot_1"), " ", dir.file_exists("slot_1/game.json"))
	print("space left > 0: ", dir.get_space_left() > 0)
	print("open missing dir: ", DirAccess.open("user://nope"), " ", error_string(DirAccess.get_open_error()))
	quit()


func _walk(path: String, depth: int) -> void:
	var dir := DirAccess.open(path)
	dir.list_dir_begin()                  # skips "." and ".." (include_navigational is false)
	var name := dir.get_next()
	while name != "":
		print("  ".repeat(depth), name, "/" if dir.current_is_dir() else "")
		if dir.current_is_dir():
			_walk(path.path_join(name), depth + 1)
		name = dir.get_next()
	dir.list_dir_end()


## DirAccess.remove() only deletes empty folders: delete the contents first.
func _remove_tree(path: String) -> Error:
	for file: String in DirAccess.get_files_at(path):
		var err := DirAccess.remove_absolute(path.path_join(file))
		if err != OK:
			return err
	for sub: String in DirAccess.get_directories_at(path):
		var err := _remove_tree(path.path_join(sub))
		if err != OK:
			return err
	return DirAccess.remove_absolute(path)
```

```console
$ godot --headless --no-header --path files --script dirs.gd
make_dir_recursive: OK
folders: ["slot_1", "slot_2"]
files in slot_1: ["game.json"]
tree:
  slot_1/
    thumbs/
      shot.png
    game.json
  slot_2/
    game.json
hidden by default: []
with include_hidden: [".hidden"]
ERROR: Failed to open 'slot_2/game.json'.
   at: copy (core/io/dir_access.cpp:423)
   GDScript backtrace (most recent call first):
       [0] _init (res://dirs.gd:26)
copy (relative): File not found
copy (full paths): OK
files in slot_2: ["game.bak", "game.json"]
rename: OK
folders now: ["slot_1", "slot_3"]
remove non-empty folder: Failed
remove recursively: OK
folders now: ["slot_1"]
exists: true true
space left > 0: true
open missing dir: <Object#null> Invalid parameter
```

Notes:

- The `list_dir_begin()` / `get_next()` / `list_dir_end()` loop returns files and folders in no guaranteed order; `get_files()` and `get_directories()` return sorted arrays and are simpler.
- `remove()` deletes a file or an *empty* folder. For a whole tree, recurse as above. `OS.move_to_trash(global_path)` sends a file or folder to the system trash instead (desktop only), which is kinder for player-visible deletions.
- **`copy()` does not resolve paths relative to the opened folder** (the relative copy above failed), while `rename()` and `remove()` do. Pass full `user://` or absolute paths to `copy()`, or use the static `copy_absolute()`.
- `rename()` across devices (another disk) may fail; copy and remove instead.
- `DirAccess.open()` of a missing folder returns `null`; `get_open_error()` reports it as `ERR_INVALID_PARAMETER` in 4.8, so test for `null` rather than for a specific error.
- `DirAccess.create_temp(prefix)` makes a temporary folder that is removed when the object is freed.
- In exported games, use `ResourceLoader.list_directory()` for `res://`, as shown in section 16.

## 19. `ConfigFile`

`ConfigFile` reads and writes INI-style files: `[sections]` with `key=value` lines, where values use Godot's text syntax for `Variant` (the same syntax as `.tres` files), so a value can be a `Vector2`, a `Color`, an array or a dictionary, not just a string. `project.godot` and `export_presets.cfg` are `ConfigFile`s. It is the natural format for **settings**: human-readable, easy to edit, typed.

```ini
; file: config/project.godot
config_version=5

[application]

config/name="G04 Config"
```

```gdscript
# file: config/config_demo.gd
extends SceneTree

const PATH := "user://settings.cfg"

func _init() -> void:
	var cfg := ConfigFile.new()
	cfg.set_value("audio", "master_db", -6.0)
	cfg.set_value("audio", "muted", false)
	cfg.set_value("video", "window_size", Vector2i(1280, 720))
	cfg.set_value("video", "vsync", true)
	cfg.set_value("player", "name", "Ana")
	cfg.set_value("player", "color", Color(0.2, 0.6, 1.0))
	cfg.set_value("player", "recent_levels", ["forest", "caves"])
	print("save: ", error_string(cfg.save(PATH)))
	print(FileAccess.get_file_as_string(PATH))

	var loaded := ConfigFile.new()
	var err := loaded.load(PATH)
	if err != OK:
		push_error("could not load settings: " + error_string(err))
	print("sections: ", loaded.get_sections())
	print("keys in video: ", loaded.get_section_keys("video"))
	var size: Vector2i = loaded.get_value("video", "window_size", Vector2i(1920, 1080))
	print("window size: ", size, " (", type_string(typeof(size)), ")")
	print("missing key with default: ", loaded.get_value("video", "fullscreen", false))
	print("has audio/muted: ", loaded.has_section_key("audio", "muted"))

	loaded.erase_section_key("player", "recent_levels")
	loaded.erase_section("audio")
	print("after erasing: ", loaded.get_sections(), " ", loaded.get_section_keys("player"))

	# Parse from a string (for example, settings downloaded or embedded in code).
	var from_text := ConfigFile.new()
	print("parse: ", error_string(from_text.parse("[gameplay]\ndifficulty=2\nhints=true\n")))
	print("difficulty: ", from_text.get_value("gameplay", "difficulty"))

	# A missing file is an error you should handle (first run).
	print("load missing: ", error_string(ConfigFile.new().load("user://nope.cfg")))
	quit()
```

```console
$ godot --headless --no-header --path config --script config_demo.gd
save: OK
[audio]

master_db=-6.0
muted=false

[video]

window_size=Vector2i(1280, 720)
vsync=true

[player]

name="Ana"
color=Color(0.2, 0.6, 1, 1)
recent_levels=["forest", "caves"]

sections: ["audio", "video", "player"]
keys in video: ["window_size", "vsync"]
window size: (1280, 720) (Vector2i)
missing key with default: false
has audio/muted: true
after erasing: ["video", "player"] ["name", "color"]
parse: OK
difficulty: 2
load missing: File not found
```

Details:

- `get_value(section, key, default)` returns the default when the key is missing. Without a default, a missing key is an error. Always pass a default when you read settings, so that old settings files keep working when you add new settings.
- Values keep their types (`Vector2i`, `Color`), unlike JSON.
- `set_value(section, key, null)` deletes the key.
- `save()` writes the whole file: comments you added by hand are lost.
- `encode_to_text()` returns the text without writing a file; `parse()` reads from a string.
- `save_encrypted_pass()` / `load_encrypted_pass()` and `save_encrypted()` / `load_encrypted()` (with a 32-byte key) use the same format as `FileAccess.open_encrypted*()`.

**A security note that surprises people:** because `ConfigFile` uses the full `Variant` text syntax, a `.cfg` file can contain an `Object(...)` value, and that object can carry a script that runs when the file is loaded:

```ini
; file: config/evil.cfg
[player]

name="Ana"
pet=Object(RefCounted,"script":Object(GDScript,"script/source":"extends RefCounted
func _init() -> void:
	print(\"!!! code from a .cfg file is running\")
"))
```

```gdscript
# file: config/load_evil.gd
extends SceneTree

func _init() -> void:
	var cfg := ConfigFile.new()
	print("load: ", error_string(cfg.load("res://evil.cfg")))
	print("name: ", cfg.get_value("player", "name"))
	quit()
```

```console
$ godot --headless --no-header --path config --script load_evil.gd
!!! code from a .cfg file is running
load: OK
name: Ana
```

The code ran *during* `load()`, before the game read any value. For a settings file that only the local player writes, this does not matter much (whoever can write the file can already run code as that user). For anything that crosses a trust boundary, **never load `ConfigFile`, `str_to_var()` text or `.tres`/`.res` files that come from someone else**: downloaded save files, shared levels, mod files, data from a server. Section 21 shows the safe formats, and section 24 discusses save files.

## 20. JSON

JSON is the format for exchanging data with anything that is not Godot: web services, other tools, other languages. Godot's `JSON` class parses and writes it.

```gdscript
# file: config/json_demo.gd
extends SceneTree

func _init() -> void:
	var save := {
		"version": 3,
		"player": {"name": "Ana", "hp": 42, "speed": 1.5, "alive": true},
		"inventory": ["sword", "potion"],
		"checkpoint": null,
	}

	# Writing. The indent argument makes it readable; keys are sorted by default.
	var compact := JSON.stringify(save)
	print(compact)
	print(JSON.stringify(save, "  ", false))     # indent, keep insertion order

	# Reading, quick form: returns null on error.
	var data: Variant = JSON.parse_string(compact)
	print("parsed type: ", type_string(typeof(data)))
	var hp: Variant = data.player.hp
	print("hp = ", hp, " of type ", type_string(typeof(hp)))     # !!! float
	print("version == 3: ", data.version == 3, ", is int: ", data.version is int)
	quit()
```

```console
$ godot --headless --no-header --path config --script json_demo.gd
{"checkpoint":null,"inventory":["sword","potion"],"player":{"alive":true,"hp":42,"name":"Ana","speed":1.5},"version":3}
{
  "version": 3,
  "player": {
    "name": "Ana",
    "hp": 42,
    "speed": 1.5,
    "alive": true
  },
  "inventory": [
    "sword",
    "potion"
  ],
  "checkpoint": null
}
parsed type: Dictionary
hp = 42.0 of type float
version == 3: true, is int: false
```

**Every JSON number becomes a `float`.** JSON has a single number type, so `42` comes back as `42.0`. Comparisons with `==` still work (`42.0 == 42`), but `is int` is false, `typeof()` is `TYPE_FLOAT`, assigning to a typed `int` variable converts, and `str()` prints `42.0`. Convert explicitly when you read: `var hp := int(data.player.hp)`. Very large integers (above 2^53) lose precision when parsed, so store 64-bit IDs as strings.

### Errors, and the `JSON` object

`JSON.parse_string()` returns `null` on error and prints an error. For good error messages (for example, for a mod loader), create a `JSON` object and use `parse()`:

```gdscript
# file: config/json_errors.gd
extends SceneTree

func _init() -> void:
	var text := '{\n  "name": "Ana",\n  "hp": 42\n  "items": ["sword"]\n}'   # missing comma
	var json := JSON.new()
	var err := json.parse(text)
	if err != OK:
		# get_error_line() counts from 0; add 1 for a human-friendly line number.
		print("parse error at line %d: %s" % [json.get_error_line() + 1, json.get_error_message()])

	# Leniencies: trailing commas and leading zeros are accepted...
	print("lenient: ", JSON.parse_string('{"a": [1, 2,], "b": 007,}'))
	# ...but single quotes, comments, NaN and unquoted keys are errors.
	for bad: String in ["{'a': 1}", '{"a": 1} // note', '{"a": NaN}', '{a: 1}']:
		print("%-18s -> %s" % [bad, json.get_error_message() if json.parse(bad) != OK else "ok"])

	err = json.parse('{"ok": true}')
	print("second parse: ", error_string(err), ", data: ", json.data)

	# A .json file in the project is a resource: load() returns a JSON object.
	var file := FileAccess.open("res://levels.json", FileAccess.WRITE)
	file.store_string('{"levels": ["forest", "caves", "castle"]}')
	file.close()
	var res: JSON = load("res://levels.json")
	print("loaded as ", res.get_class(), ": ", res.data.levels)
	quit()
```

```console
$ godot --headless --no-header --path config --script json_errors.gd
parse error at line 4: Expected '}' or ','
lenient: { "a": [1.0, 2.0], "b": 7.0 }
{'a': 1}           -> Unexpected character
{"a": 1} // note   -> Expected 'EOF'
{"a": NaN}         -> Expected 'true', 'false', or 'null', got 'NaN'
{a: 1}             -> Expected key
second parse: OK, data: { "ok": true }
loaded as JSON: ["forest", "caves", "castle"]
```

Godot's parser accepts a few things that standard JSON forbids (trailing commas, leading zeros), so a file that Godot reads may still be rejected by other tools: validate files that you also give to other programs. Comments, single quotes, unquoted keys and `NaN` are errors. The second `parse()` on the same object resets the error state.

### Godot types in JSON: `from_native()` and `to_native()`

`JSON.stringify()` turns values JSON cannot represent into strings: a `Vector2(1, 2)` becomes `"(1.0, 2.0)"`, and it does not come back as a vector. Since **Godot 4.4**, `JSON.from_native()` converts any `Variant` into a JSON-compatible structure that records the type, and `JSON.to_native()` converts it back:

```gdscript
# file: config/json_native.gd
extends SceneTree

func _init() -> void:
	var state := {
		"position": Vector2(120.5, 64),
		"tint": Color.TEAL,
		"cells": PackedInt32Array([1, 4, 9]),
		"level": 7,
		"name": &"hero",
	}
	print("plain stringify: ", JSON.stringify(state))

	var encoded: Variant = JSON.from_native(state)
	var text := JSON.stringify(encoded)
	print("from_native: ", text)

	var back: Dictionary = JSON.to_native(JSON.parse_string(text))
	print("to_native: ", back)
	print("types: ", back.values().map(func(v: Variant) -> String: return type_string(typeof(v))))
	print("equal to the original: ", back == state)
	quit()
```

```console
$ godot --headless --no-header --path config --script json_native.gd
plain stringify: {"cells":[1,4,9],"level":7,"name":"hero","position":"(120.5, 64.0)","tint":"(0.0, 0.502, 0.502, 1.0)"}
from_native: {"args":["s:position",{"args":[120.5,64.0],"type":"Vector2"},"s:tint",{"args":[0.0,0.501960813999176,0.501960813999176,1.0],"type":"Color"},"s:cells",{"args":[1,4,9],"type":"PackedInt32Array"},"s:level","i:7","s:name","sn:hero"],"type":"Dictionary"}
to_native: { "position": (120.5, 64.0), "tint": (0.0, 0.502, 0.502, 1.0), "cells": [1, 4, 9], "level": 7, "name": &"hero" }
types: ["Vector2", "Color", "PackedInt32Array", "int", "StringName"]
equal to the original: true
```

The encoding is verbose (every value is tagged: `"i:7"` for an int, `"s:..."` for a string, `"sn:..."` for a `StringName`, objects with `"type"` and `"args"`), but it round-trips exactly, including integers, which plain JSON turns into floats. Objects are only encoded with `full_objects = true` and decoded with `allow_objects = true`; leave both off for data you do not trust.

When to use which:

- **Plain JSON** (`stringify` / `parse_string`) for data that other programs read or write: web APIs, tools, files a modder edits by hand. Convert types yourself (`{"x": pos.x, "y": pos.y}`).
- **`from_native` / `to_native`** when only Godot reads the data but you want a text format: debug-friendly saves, network messages between Godot peers.

## 21. Godot's own serialization: `var_to_str` and `var_to_bytes`

Godot can serialize any `Variant` in two native formats:

| Function pair | Format | Same as |
|---|---|---|
| `var_to_str(v)` / `str_to_var(s)` | text | values in `.tres`, `.tscn`, `ConfigFile`, `project.godot` |
| `var_to_bytes(v)` / `bytes_to_var(b)` | binary | `FileAccess.store_var()`/`get_var()`, `PacketPeer.put_var()`, `Marshalls.variant_to_base64()` |
| `var_to_bytes_with_objects(v)` / `bytes_to_var_with_objects(b)` | binary, objects included | `store_var(v, true)` / `get_var(true)` |

```gdscript
# file: config/variant_formats.gd
extends SceneTree

func _init() -> void:
	var value := {"pos": Vector3(1, 2, 3), "tags": [&"a", &"b"], "hp": 42, "ratio": 0.25}

	var text := var_to_str(value)
	print("var_to_str:\n", text)
	print("round trip: ", str_to_var(text) == value)

	var bytes := var_to_bytes(value)
	print("var_to_bytes: %d bytes, starts with %s" % [bytes.size(), bytes.slice(0, 8)])
	print("round trip: ", bytes_to_var(bytes) == value)

	# Corrupt or truncated data does not crash: you get null and an error.
	print("truncated: ", bytes_to_var(bytes.slice(0, 10)))
	quit()
```

```console
$ godot --headless --no-header --path config --script variant_formats.gd
var_to_str:
{
"hp": 42,
"pos": Vector3(1, 2, 3),
"ratio": 0.25,
"tags": [&"a", &"b"]
}
round trip: true
var_to_bytes: 124 bytes, starts with [27, 0, 0, 0, 4, 0, 0, 0]
round trip: true
ERROR: Condition "len < 4" is true. Returning: ERR_INVALID_DATA
   at: decode_variant (core/io/marshalls.cpp:185)
   GDScript backtrace (most recent call first):
       [0] _init (res://variant_formats.gd:16)
ERROR: Error when trying to decode Variant.
   at: decode_variant (core/io/marshalls.cpp:818)
   GDScript backtrace (most recent call first):
       [0] _init (res://variant_formats.gd:16)
truncated: <null>
```

The binary format starts each value with a 4-byte type header (27 = `Dictionary` here, followed by the entry count), then the data, little-endian. It is compact and fast, it keeps every type, and it is stable across Godot 4.x versions. It is not meant to be read by other programs (although the format is documented: see *Binary serialization API* in the official docs).

### Objects and security

All three formats can include **objects**, and an object can carry a script. Deserializing an object means creating it and running its script's `_init()`, so whoever wrote the data can run code in your game:

- `str_to_var()` **always** decodes `Object(...)` values (and so do `ConfigFile.load()` and `.tres` loading, sections 19 and 24).
- The binary functions are **safe by default**: `bytes_to_var()`, `get_var()` and `Marshalls.base64_to_variant()` refuse objects unless you pass `allow_objects = true` (or use the `_with_objects` variant).

```gdscript
# file: config/object_payload.gd
extends SceneTree

func _init() -> void:
	# What an attacker would put in a save file: an object with a script.
	var payload := 'Object(RefCounted,"script":Object(GDScript,"script/source":"extends RefCounted\nfunc _init() -> void:\n\tprint(\\"!!! attacker code runs\\")\n"))'
	print("str_to_var:")
	str_to_var(payload)

	# The binary decoder refuses objects unless explicitly allowed.
	var obj := RefCounted.new()
	var bytes := var_to_bytes_with_objects({"thing": obj})
	print("bytes_to_var (safe default): ", bytes_to_var(bytes))
	print("bytes_to_var_with_objects: ", bytes_to_var_with_objects(bytes).thing.get_class())
	quit()
```

```console
$ godot --headless --no-header --path config --script object_payload.gd
str_to_var:
!!! attacker code runs
ERROR: Condition "!p_allow_objects" is true. Returning: ERR_UNAUTHORIZED
   at: decode_variant (core/io/marshalls.cpp:703)
   GDScript backtrace (most recent call first):
       [0] _init (res://object_payload.gd:13)
ERROR: Error when trying to decode Variant.
   at: decode_variant (core/io/marshalls.cpp:827)
   GDScript backtrace (most recent call first):
       [0] _init (res://object_payload.gd:13)
bytes_to_var (safe default): <null>
bytes_to_var_with_objects: RefCounted
```

The rule: for untrusted data, use JSON or `bytes_to_var()` / `get_var()` **without** objects, and validate what you get. Use `var_to_str()` / `str_to_var()` and `ConfigFile` only for data you wrote yourself and that has not left the machine.

## 22. Bytes, base64, hashing and encryption

### `PackedByteArray`

`PackedByteArray` is the type for raw bytes. It converts to and from strings, numbers and compressed data:

```gdscript
# file: config/bytes_demo.gd
extends SceneTree

func _init() -> void:
	var text := "Grüße, 世界"
	var utf8 := text.to_utf8_buffer()
	print("utf8: ", utf8.size(), " bytes, hex ", utf8.hex_encode())
	print("utf16: ", text.to_utf16_buffer().size(), " bytes, utf32: ", text.to_utf32_buffer().size(), " bytes")
	print("back: ", utf8.get_string_from_utf8())
	print("from hex: ", "476f646f74".hex_decode().get_string_from_utf8())

	# Numbers at offsets (little-endian), with signed variants.
	var buf := PackedByteArray()
	buf.resize(18)
	buf.encode_s16(0, -2)              # bytes 0-1
	buf.encode_u32(2, 4000000000)      # bytes 2-5
	buf.encode_float(6, 1.5)           # bytes 6-9
	buf.encode_double(10, PI)          # bytes 10-17
	print("decode: ", buf.decode_s16(0), " ", buf.decode_u32(2), " ", buf.decode_float(6), " ", buf.decode_double(10))
	print("raw: ", buf)

	# Compression of a buffer (a standard format for GZIP and DEFLATE).
	var big := ("abc".repeat(1000)).to_utf8_buffer()
	var packed := big.compress(FileAccess.COMPRESSION_GZIP)
	print("gzip: %d -> %d bytes, magic %s" % [big.size(), packed.size(), packed.slice(0, 2).hex_encode()])
	print("decompress: ", packed.decompress(big.size(), FileAccess.COMPRESSION_GZIP) == big)
	print("decompress_dynamic: ", packed.decompress_dynamic(-1, FileAccess.COMPRESSION_GZIP).size())

	# Base64, for putting bytes in text (JSON, URLs, clipboard).
	var b64 := Marshalls.raw_to_base64(utf8)
	print("base64: ", b64, " -> ", Marshalls.base64_to_raw(b64).get_string_from_utf8())
	print("utf8_to_base64: ", Marshalls.utf8_to_base64("hi"), " ", Marshalls.base64_to_utf8("aGk="))
	var v64 := Marshalls.variant_to_base64({"pos": Vector2(1, 2)})
	print("variant_to_base64: ", v64, " -> ", Marshalls.base64_to_variant(v64))
	quit()
```

```console
$ godot --headless --no-header --path config --script bytes_demo.gd
utf8: 15 bytes, hex 4772c3bcc39f652c20e4b896e7958c
utf16: 18 bytes, utf32: 36 bytes
back: Grüße, 世界
from hex: Godot
decode: -2 4000000000 1.5 3.14159265358979
raw: [254, 255, 0, 40, 107, 238, 0, 0, 192, 63, 24, 45, 68, 84, 251, 33, 9, 64]
gzip: 3000 -> 41 bytes, magic 1f8b
decompress: true
decompress_dynamic: 3000
base64: R3LDvMOfZSwg5LiW55WM -> Grüße, 世界
utf8_to_base64: aGk= hi
variant_to_base64: GwAAAAEAAAAEAAAAAwAAAHBvcwAFAAAAAACAPwAAAEA= -> { "pos": (1.0, 2.0) }
```

A practical use of `variant_to_base64()`: "save codes" that a player can copy and paste, or a level shared as text. Decode them with the default `allow_objects = false`.

### Hashing

`String` has quick hash methods (`"x".md5_text()`, `"x".sha256_text()`, `sha1_text()`), `FileAccess.get_md5()`/`get_sha256()` hash files, and `HashingContext` hashes data in chunks, which is how you hash a big file without loading it all:

```gdscript
# file: config/hashing.gd
extends SceneTree

func _init() -> void:
	print("sha256 of 'abc': ", "abc".sha256_text())

	var f := FileAccess.open("user://big.bin", FileAccess.WRITE)
	for i in 100:
		f.store_buffer(("chunk %d;" % i).repeat(100).to_utf8_buffer())
	f.close()

	var ctx := HashingContext.new()
	ctx.start(HashingContext.HASH_SHA256)
	var r := FileAccess.open("user://big.bin", FileAccess.READ)
	while r.get_position() < r.get_length():
		ctx.update(r.get_buffer(4096))
	var digest := ctx.finish().hex_encode()
	print("chunked == FileAccess.get_sha256: ", digest == FileAccess.get_sha256("user://big.bin"))

	# HMAC: a keyed hash. Detects any change made without the key.
	var crypto := Crypto.new()
	var key := "server-secret".to_utf8_buffer()
	var msg := '{"score": 1200}'.to_utf8_buffer()
	var tag := crypto.hmac_digest(HashingContext.HASH_SHA256, key, msg)
	print("hmac: ", tag.hex_encode().substr(0, 16), "...")
	var forged := crypto.hmac_digest(HashingContext.HASH_SHA256, key, '{"score": 9999}'.to_utf8_buffer())
	print("forged message verifies: ", crypto.constant_time_compare(tag, forged))
	print("random bytes: ", crypto.generate_random_bytes(16).size())
	quit()
```

```console
$ godot --headless --no-header --path config --script hashing.gd
sha256 of 'abc': ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad
chunked == FileAccess.get_sha256: true
hmac: 942c97cd64c41849...
forged message verifies: false
random bytes: 16
```

Uses in a save system: a SHA-256 of the save content stored next to it detects corruption (a truncated or damaged file); an HMAC with a key detects editing by someone without the key (but the key is in your game, see the note on encryption in section 17). For leaderboards and anything competitive, only the **server** can be trusted: sign or validate there.

### Encryption beyond files

`FileAccess.open_encrypted*()` (section 17) covers files. For buffers there are `AESContext` (AES-ECB and AES-CBC with your own key and IV), and `Crypto` with `CryptoKey` for RSA keys, `encrypt()`/`decrypt()`, `sign()`/`verify()`, and self-signed X.509 certificates. These belong to networking more than to saving; see [guide 12](12-networking-multiplayer-and-threads.md).

## 23. Custom project settings

`ProjectSettings` holds `project.godot`. You can add your own settings there: tuning values the *developer* changes (not the player), which then appear in *Project → Project Settings* (with *Advanced Settings* on) like the built-in ones and can have per-platform or per-build overrides.

Settings are added in `project.godot` (by the editor, by hand, or by an editor plugin):

```ini
; file: settings/project.godot
config_version=5

[application]

config/name="G04 Settings"

[game]

combat/base_damage=12
combat/crit_multiplier=1.5
combat/crit_multiplier.mobile=1.25
debug/show_hitboxes=false
debug/show_hitboxes.debug=true
```

```gdscript
# file: settings/settings_demo.gd
extends SceneTree

func _init() -> void:
	print("base_damage: ", ProjectSettings.get_setting("game/combat/base_damage"))
	print("missing with default: ", ProjectSettings.get_setting("game/combat/armor", 0))

	# Feature tags: "name.feature" overrides "name" when the feature is active.
	# get_setting() returns the raw value; get_setting_with_override() applies tags.
	print("crit raw: ", ProjectSettings.get_setting("game/combat/crit_multiplier"))
	print("crit with override: ", ProjectSettings.get_setting_with_override(&"game/combat/crit_multiplier"))
	print("crit as on mobile: ", ProjectSettings.get_setting_with_override_and_custom_features(
			&"game/combat/crit_multiplier", PackedStringArray(["mobile"])))
	print("hitboxes (debug build): ", ProjectSettings.get_setting_with_override(&"game/debug/show_hitboxes"))

	# Registering a setting with a type hint, as an editor plugin would.
	if not ProjectSettings.has_setting("game/combat/difficulty"):
		ProjectSettings.set_setting("game/combat/difficulty", 1)
	ProjectSettings.set_initial_value("game/combat/difficulty", 1)
	ProjectSettings.add_property_info({
		"name": "game/combat/difficulty",
		"type": TYPE_INT,
		"hint": PROPERTY_HINT_ENUM,
		"hint_string": "Easy,Normal,Hard",
	})
	ProjectSettings.set_as_basic("game/combat/difficulty", true)
	print("difficulty: ", ProjectSettings.get_setting("game/combat/difficulty"))
	quit()
```

```console
$ godot --headless --no-header --path settings --script settings_demo.gd
base_damage: 12
missing with default: 0
crit raw: 1.5
crit with override: 1.5
crit as on mobile: 1.25
hitboxes (debug build): true
difficulty: 1
```

- **Feature-tag overrides** (`name.feature`) select a value per platform (`.windows`, `.android`, `.web`, `.mobile`), per build (`.debug`, `.release`, `.editor`), or per custom feature tag defined in an export preset. The engine applies them to its own settings at start-up; for your own settings, read with `get_setting_with_override()`. In a run from the editor binary, `debug` and `editor` are active, so `show_hitboxes` is `true` here.
- `set_initial_value()` sets the default, so the setting is not written to `project.godot` while it equals the default. `add_property_info()` gives it a type and an editor widget. `set_as_basic()` shows it without *Advanced Settings*.
- `ProjectSettings.save()` writes `project.godot`. Do that only from editor plugins, never from the running game: in an exported game it cannot write the packed settings, and player settings do not belong there.
- **`override.cfg`**: a file named `override.cfg` next to the executable (or in the project folder) is loaded after `project.godot` and overrides any setting in it, also in exported games. It is useful for testers and server operators (`[display]` settings for a dedicated server, `[debug]` switches). `ProjectSettings.save_custom("override.cfg")` writes one. Some games ship with this as an "advanced settings" escape hatch; be aware that any player can use it.

Custom project settings are for values that belong to the *build*. For values the *player* changes, use a settings file in `user://` (section 26), and for designer-facing data with structure, a config resource (section 3).

## 24. Designing a save system

A save system answers four questions: *what* to save, *in which format*, *how to write it safely*, and *how to read files written by older versions of the game*.

### What to save

Save **state**, not content. Content (levels, item definitions, enemy stats) is already in the game files; the save needs only what the player changed:

- The **player**: position, health, inventory (as item IDs and counts, not item resources), equipment, skills, quest flags.
- **World changes**: chests opened, doors unlocked, enemies killed for good, items picked up or dropped, NPC dialogue progress.
- **Meta data**: the current level, play time, save date, game version, a short summary and maybe a thumbnail for the load menu.

Do not save: things the game can recompute (derived stats, caches), transient effects (particles, tweens in flight), and references to resources by object (save `&"potion"`, and look it up in the item database when loading). The smaller the save, the easier it is to keep loading it when the game changes.

### Choosing a format

| | Resources (`.tres`/`.res` via `ResourceSaver`) | JSON | Binary (`store_var` / `var_to_bytes`) | `ConfigFile` |
|---|---|---|---|---|
| Effort | lowest: save a custom `SaveData` resource | moderate: convert types by hand (or `from_native`) | low: any `Variant` | low |
| Godot types (vectors, colors) | yes | no (or verbose with `from_native`) | yes | yes |
| Human-readable / debuggable | yes (`.tres`) | yes | no | yes |
| Size and speed | medium | larger, slower | smallest, fastest | medium |
| Other tools can read it | no | yes | no | yes (INI-like) |
| Survives class refactoring | fragile: tied to script paths and property names | robust: you control the mapping | robust | robust |
| **Safe to load from an untrusted source** | **no**: can contain scripts that run on load | **yes** | **yes**, with objects disallowed (default) | **no**: `Object(...)` values run scripts |

The security row is the one people miss. A `.tres` file can contain a built-in script as a sub-resource, and loading the file runs it:

```ini
; file: savesec/project.godot
config_version=5

[application]

config/name="G04 Save Security"
```

```ini
; file: savesec/downloaded_save.tres
[gd_resource type="Resource" format=3]

[sub_resource type="GDScript" id="GDScript_evil"]
script/source = "extends Resource

func _init() -> void:
	print(\"!!! code from a save file is running. It could read or delete anything in \", OS.get_user_data_dir())
"

[resource]
script = SubResource("GDScript_evil")
```

```gdscript
# file: savesec/load_save.gd
extends SceneTree

func _init() -> void:
	var save: Resource = ResourceLoader.load("res://downloaded_save.tres")
	print("loaded: ", save != null)
	quit()
```

```console
$ godot --headless --no-header --path savesec --script load_save.gd
!!! code from a save file is running. It could read or delete anything in /home/pietro/.local/share/godot/app_userdata/G04 Save Security
loaded: true
```

If players share save files (forums, cloud saves you do not control, "100% save" downloads), resources and `ConfigFile` are an attack vector: the code runs with all the permissions of your game. Godot has no "safe mode" for resource loading. Community add-ons exist that scan `.tres` files for scripts before loading them, but the simplest defense is to use a format that cannot contain code: **JSON, or `var_to_bytes()`/`store_var()` with objects disallowed**. Resources remain an excellent choice for *settings and saves that never leave the player's machine* and for authored content.

### Writing safely

- **Atomic writes.** If the game crashes, the power fails or the disk fills up in the middle of a save, the file is half-written and the player loses everything. Write to a temporary file, check that every write succeeded, close it, and only then rename it over the real file. A rename on the same disk is atomic: the file is either the old version or the new one.
- **Keep a backup.** Before replacing the save, move the previous one to `.bak`. If the new file turns out to be damaged, load the backup.
- **Detect corruption.** Store a checksum (SHA-256) of the content in the file, and verify it when loading.
- **Version every file.** Write a format version number. When the format changes, bump it and write a **migration** that upgrades old data step by step (v1 → v2 → v3). Never remove a migration: a player may come back after two years with a v1 save.
- **Refuse files from the future.** A save written by a newer game version may contain data the old version does not understand; refuse it with a clear message instead of loading it half.
- **Save at safe moments.** Not in the middle of a cutscene, a transition or a physics step that is moving things. Many games only allow saving at checkpoints or when no enemy is near, which also keeps the saved state simple.
- **Saving the scene tree.** Godot's documented pattern: put every node that has state in a group (say `persist`), give each one a `save_state()` method that returns a dictionary, and a method that restores from it. The save manager walks the group. Nodes spawned at run time also save their scene path and parent, so they can be instantiated again.

## 25. A complete save-game system

This project puts all of section 24 together:

- a `SaveManager` autoload with named slots, a header line with magic, version and SHA-256 checksum, a JSON payload, atomic writes with a `.bak` backup, verification and fallback, migrations from older formats, a slot list for a load menu, autosave into rotating slots, and save-on-quit;
- a small world with a player, chests (placed in the level) and coins (placed) and dropped items (spawned at run time), all in the `persist` group;
- a `Demo` autoload that plays scripted sessions chosen on the command line, so that each step runs in a **new process**, like a player quitting and coming back.

```ini
; file: savegame/project.godot
config_version=5

[application]

config/name="G04 Save Game"
config/version="1.3.0"
run/main_scene="res://boot.tscn"

[autoload]

SaveManager="*res://save_manager.gd"
Demo="*res://demo.gd"
```

### The world

```gdscript
# file: savegame/player.gd
extends Node2D

var hp: int = 100
var gold: int = 0
var inventory: Array[StringName] = []


func save_state() -> Dictionary:
	return {
		"position": [position.x, position.y],     # JSON has no Vector2
		"hp": hp,
		"gold": gold,
		"inventory": inventory.map(func(id: StringName) -> String: return str(id)),
	}


func load_state(data: Dictionary) -> void:
	position = Vector2(data.position[0], data.position[1])
	hp = int(data.hp)                              # JSON numbers are floats
	gold = int(data.gold)
	inventory.assign(data.inventory.map(func(id: String) -> StringName: return StringName(id)))
```

```gdscript
# file: savegame/chest.gd
extends Node2D

const DROP := preload("res://drop.tscn")

@export var loot: StringName = &"potion"
var opened: bool = false


func open() -> void:
	if opened:
		return
	opened = true
	var drop: Node2D = DROP.instantiate()
	drop.item_id = loot
	drop.position = position + Vector2(0, 16)
	get_parent().get_node("Drops").add_child(drop)


func save_state() -> Dictionary:
	return {"opened": opened}


func load_state(data: Dictionary) -> void:
	opened = data.opened
```

```gdscript
# file: savegame/coin.gd
extends Node2D

@export var value: int = 5


func collect(player: Node) -> void:
	player.gold += value
	queue_free()


func save_state() -> Dictionary:
	return {"value": value}


func load_state(data: Dictionary) -> void:
	value = int(data.value)
```

```gdscript
# file: savegame/drop.gd
## An item lying on the ground. Spawned at run time, so the save stores its scene.
extends Node2D

var item_id: StringName = &""


func _ready() -> void:
	add_to_group(&"persist")


func save_state() -> Dictionary:
	return {"item": str(item_id), "position": [position.x, position.y]}


func load_state(data: Dictionary) -> void:
	item_id = StringName(data.item)
	position = Vector2(data.position[0], data.position[1])
```

```ini
; file: savegame/drop.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://drop.gd" id="1_drop"]

[node name="Drop" type="Node2D"]
script = ExtResource("1_drop")
```

```ini
; file: savegame/coin.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://coin.gd" id="1_coin"]

[node name="Coin" type="Node2D" groups=["persist"]]
script = ExtResource("1_coin")
```

```ini
; file: savegame/world.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://player.gd" id="1_player"]
[ext_resource type="Script" path="res://chest.gd" id="2_chest"]
[ext_resource type="PackedScene" path="res://coin.tscn" id="3_coin"]

[node name="World" type="Node2D"]

[node name="Player" type="Node2D" parent="." groups=["persist"]]
script = ExtResource("1_player")

[node name="ChestA" type="Node2D" parent="." groups=["persist"]]
position = Vector2(100, 0)
script = ExtResource("2_chest")
loot = &"sword"

[node name="ChestB" type="Node2D" parent="." groups=["persist"]]
position = Vector2(300, 0)
script = ExtResource("2_chest")

[node name="Coin1" parent="." instance=ExtResource("3_coin")]
position = Vector2(50, 50)

[node name="Coin2" parent="." instance=ExtResource("3_coin")]
position = Vector2(150, 50)
value = 10

[node name="Coin3" parent="." instance=ExtResource("3_coin")]
position = Vector2(250, 50)

[node name="Drops" type="Node2D" parent="."]
```

```ini
; file: savegame/boot.tscn
[gd_scene format=3]

[node name="Boot" type="Node"]
```

### The save manager

```gdscript
# file: savegame/save_manager.gd
## Autoload "SaveManager": slots, checksums, atomic writes, backups,
## migrations and autosave.
extends Node

signal saved(slot: String)
signal loaded(slot: String)

const SAVE_DIR := "user://saves"
const MAGIC := "G04SAVE"
const FORMAT_VERSION := 3
const PERSIST_GROUP := &"persist"
const AUTOSAVE_SLOTS := 3

## Migrations: MIGRATIONS[n] upgrades a version-n dictionary to version n + 1.
var MIGRATIONS: Dictionary[int, Callable] = {
	1: _migrate_1_to_2,
	2: _migrate_2_to_3,
}

var play_time: float = 0.0
var _autosave_timer: Timer
var _autosave_count: int = 0


func _ready() -> void:
	DirAccess.make_dir_recursive_absolute(SAVE_DIR)
	_autosave_timer = Timer.new()
	_autosave_timer.timeout.connect(autosave)
	add_child(_autosave_timer)


func _process(delta: float) -> void:
	play_time += delta


func slot_path(slot: String) -> String:
	return SAVE_DIR.path_join(slot + ".save")


# --- Saving -----------------------------------------------------------------

func save_game(slot: String) -> Error:
	var payload := JSON.stringify(_collect(), "\t")
	var header := "%s %d %s" % [MAGIC, FORMAT_VERSION, payload.sha256_text()]
	var err := _write_atomic(slot_path(slot), header + "\n" + payload)
	if err == OK:
		saved.emit(slot)
	else:
		push_error("saving %s failed: %s" % [slot, error_string(err)])
	return err


func _collect() -> Dictionary:
	var world := get_tree().current_scene
	var placed: Dictionary[String, Dictionary] = {}
	var spawned: Array[Dictionary] = []
	for node: Node in get_tree().get_nodes_in_group(PERSIST_GROUP):
		if node.is_queued_for_deletion():
			continue                               # collected this frame: gone
		var state: Dictionary = node.save_state()
		if node.owner == world:                    # part of the level file
			placed[str(world.get_path_to(node))] = state
		else:                                      # created at run time
			state["scene"] = node.scene_file_path
			state["parent"] = str(world.get_path_to(node.get_parent()))
			spawned.append(state)
	var player: Node = world.get_node("Player")
	return {
		"meta": {
			"level": world.scene_file_path,
			"game_version": ProjectSettings.get_setting("application/config/version"),
			"saved_at": Time.get_datetime_string_from_system(true),
			"play_time": snappedf(play_time, 0.01),
			"summary": "%d HP, %d gold" % [player.hp, player.gold],
		},
		"placed": placed,
		"spawned": spawned,
	}


## Writes to a temporary file, then replaces the old save in one rename.
## The previous save is kept as NAME.save.bak.
func _write_atomic(path: String, text: String) -> Error:
	var tmp := path + ".tmp"
	var file := FileAccess.open(tmp, FileAccess.WRITE)
	if file == null:
		return FileAccess.get_open_error()
	var ok := file.store_string(text)
	file.close()
	if not ok:
		DirAccess.remove_absolute(tmp)
		return ERR_FILE_CANT_WRITE
	if FileAccess.file_exists(path):
		var backup := path + ".bak"
		if FileAccess.file_exists(backup):
			DirAccess.remove_absolute(backup)
		var err := DirAccess.rename_absolute(path, backup)
		if err != OK:
			return err
	return DirAccess.rename_absolute(tmp, path)


# --- Loading ----------------------------------------------------------------

## Loads a slot: verifies it, falls back to the backup, migrates old formats,
## reloads the level and restores the state. Use with await.
func load_game(slot: String) -> Error:
	var result := _read_verified(slot_path(slot))
	if result.is_empty():
		push_warning("save '%s' is missing or damaged, trying the backup" % slot)
		result = _read_verified(slot_path(slot) + ".bak")
		if result.is_empty():
			return ERR_FILE_CORRUPT
	var version: int = result.version
	if version > FORMAT_VERSION:
		push_error("save '%s' was made by a newer version of the game (format %d)" % [slot, version])
		return ERR_FILE_UNRECOGNIZED
	var data := _migrate(result.data, version)
	if version < FORMAT_VERSION:
		print("  migrated '%s' from format %d to %d" % [slot, version, FORMAT_VERSION])

	get_tree().change_scene_to_file(data.meta.level)
	await get_tree().scene_changed
	_apply(data)
	play_time = data.meta.play_time
	loaded.emit(slot)
	return OK


## Returns {"version": int, "data": Dictionary}, or {} if the file is
## missing, damaged or not a save file.
func _read_verified(path: String) -> Dictionary:
	if not FileAccess.file_exists(path):
		return {}
	var text := FileAccess.get_file_as_string(path)
	var newline := text.find("\n")
	if newline < 0:
		return {}
	var header := text.substr(0, newline).split(" ")
	var payload := text.substr(newline + 1)
	if header.size() != 3 or header[0] != MAGIC or not header[1].is_valid_int():
		return {}
	if payload.sha256_text() != header[2]:
		return {}
	var data: Variant = JSON.parse_string(payload)
	if not data is Dictionary:
		return {}
	return {"version": header[1].to_int(), "data": data}


## Upgrades the data one format version at a time.
func _migrate(data: Dictionary, version: int) -> Dictionary:
	while version < FORMAT_VERSION:
		data = MIGRATIONS[version].call(data)
		version += 1
	return data


func _apply(data: Dictionary) -> void:
	var world := get_tree().current_scene
	for node: Node in get_tree().get_nodes_in_group(PERSIST_GROUP):
		var path := str(world.get_path_to(node))
		if data.placed.has(path):
			node.load_state(data.placed[path])
		else:
			node.free()                            # placed in the level, gone in the save
	for state: Dictionary in data.spawned:
		var node: Node = load(state.scene).instantiate()
		world.get_node(state.parent).add_child(node)
		node.load_state(state)


# --- Migrations ---------------------------------------------------------------

## v1 (game 1.0): flat dictionary, chests listed by name, position as x/y keys.
func _migrate_1_to_2(old: Dictionary) -> Dictionary:
	var placed: Dictionary = {
		"Player": {"x": old.player_x, "y": old.player_y, "hp": old.hp,
				"gold": old.gold, "inventory": []},
	}
	for chest: String in ["ChestA", "ChestB"]:
		placed[chest] = {"opened": chest in old.opened_chests}
	for coin: String in old.coins_left:
		placed[coin] = {"value": 5}
	return {
		"meta": {"level": old.level, "game_version": "1.0.0", "saved_at": "",
				"play_time": 0.0, "summary": "%d HP, %d gold" % [old.hp, old.gold]},
		"placed": placed,
		"spawned": [],
	}


## v2 (game 1.1) -> v3 (game 1.2): positions became [x, y] arrays.
func _migrate_2_to_3(old: Dictionary) -> Dictionary:
	var player: Dictionary = old.placed.Player
	player.position = [player.x, player.y]
	player.erase("x")
	player.erase("y")
	return old


# --- Slots, autosave, quitting ------------------------------------------------

## The data a load menu needs, newest first.
func list_slots() -> Array[Dictionary]:
	var slots: Array[Dictionary] = []
	for file: String in DirAccess.get_files_at(SAVE_DIR):
		if file.get_extension() != "save":
			continue
		var result := _read_verified(SAVE_DIR.path_join(file))
		var info := {"slot": file.get_basename()}
		if result.is_empty():
			info.status = "damaged"
		elif result.version > FORMAT_VERSION:
			info.status = "made by a newer version"
		else:
			var data := _migrate(result.data.duplicate(true), result.version)
			info.status = "ok"
			info.merge({"version": result.version, "summary": data.meta.summary,
					"saved_at": data.meta.saved_at})
		slots.append(info)
	slots.sort_custom(func(a: Dictionary, b: Dictionary) -> bool:
		return a.get("saved_at", "") > b.get("saved_at", ""))
	return slots


func delete_slot(slot: String) -> void:
	for suffix: String in ["", ".bak", ".tmp"]:
		if FileAccess.file_exists(slot_path(slot) + suffix):
			DirAccess.remove_absolute(slot_path(slot) + suffix)


func start_autosave(seconds: float) -> void:
	_autosave_timer.start(seconds)


## Rotates between auto_0, auto_1 and auto_2, so one bad autosave never
## overwrites the only good one.
func autosave() -> void:
	var slot := "auto_%d" % (_autosave_count % AUTOSAVE_SLOTS)
	_autosave_count += 1
	save_game(slot)


func _notification(what: int) -> void:
	# Desktop: the window is closing. Mobile: the app goes to the background
	# (it may be killed there without further notice).
	if what == NOTIFICATION_WM_CLOSE_REQUEST or what == NOTIFICATION_APPLICATION_PAUSED:
		if get_tree().current_scene and get_tree().current_scene.has_node("Player"):
			save_game("quicksave")
```

Design notes:

- **The file format** is one header line, `G04SAVE 3 <sha256>`, followed by indented JSON. The header can be checked before parsing, and the checksum covers the exact bytes of the payload. (A checksum computed on re-encoded JSON would not match, because parsing turns `42` into `42.0`.)
- **Placed and spawned nodes** are told apart by `owner`: nodes from the level file are owned by the level's root, nodes added at run time have no owner. Placed nodes are saved by path; a placed node that is *missing* from the save (a collected coin) is freed after the level reloads. Spawned nodes are saved with their scene and parent and instantiated again.
- **Loading reloads the level** with `change_scene_to_file()` and waits for the `scene_changed` signal, so the state is applied to a fresh level, not to whatever the player did since.
- **`node.free()` instead of `queue_free()`** in `_apply()`: the coin must be gone immediately, before any other code sees it.
- **Migrations** are small functions, applied in sequence. Each one only knows two formats.

### The scripted sessions

```gdscript
# file: savegame/demo.gd
## Autoload "Demo": runs one scripted session chosen on the command line,
## e.g.  godot --headless --path savegame -- play
extends Node


func _ready() -> void:
	var args := OS.get_cmdline_user_args()
	if args.is_empty():
		return
	await get_tree().process_frame                # let the boot scene settle
	match args[0]:
		"play": await _play()
		"load": await _load(args[1])
		"slots": _slots()
		"corrupt": _corrupt(args[1])
		"legacy": _write_legacy(args[1])
		"future": _write_future(args[1])
		"autosave": await _autosave()
	get_tree().quit()


func _play() -> void:
	SaveManager.delete_slot("slot_1")
	get_tree().change_scene_to_file("res://world.tscn")
	await get_tree().scene_changed
	var world := get_tree().current_scene
	var player: Node2D = world.get_node("Player")

	player.position = Vector2(120, 40)
	world.get_node("Coin2").collect(player)
	world.get_node("ChestA").open()                 # drops a sword
	print("first save: ", error_string(SaveManager.save_game("slot_1")))

	player.position = Vector2(260, 40)
	player.hp -= 35
	world.get_node("Coin3").collect(player)
	player.inventory.append(&"potion")
	print("second save: ", error_string(SaveManager.save_game("slot_1")))
	await get_tree().process_frame                 # let queue_free() happen
	_print_world("state when saved")
	print("files: ", DirAccess.get_files_at(SaveManager.SAVE_DIR))


func _load(slot: String) -> void:
	var err: Error = await SaveManager.load_game(slot)
	print("load %s: %s" % [slot, error_string(err)])
	if err == OK:
		_print_world("state after loading")


func _slots() -> void:
	for info: Dictionary in SaveManager.list_slots():
		if info.status == "ok":
			print("%-10s format %d  %s" % [info.slot, info.version, info.summary])
		else:
			print("%-10s %s" % [info.slot, info.status])


## Simulates a crash in the middle of writing: cuts the file in half.
func _corrupt(slot: String) -> void:
	var path := SaveManager.slot_path(slot)
	var file := FileAccess.open(path, FileAccess.READ_WRITE)
	file.resize(file.get_length() / 2)
	file.close()
	print("cut %s to %d bytes" % [path.get_file(), FileAccess.get_size(path)])


## A save written by version 1.0 of the game (format 1).
func _write_legacy(slot: String) -> void:
	var payload := JSON.stringify({
		"level": "res://world.tscn",
		"player_x": 30, "player_y": 70, "hp": 64, "gold": 15,
		"opened_chests": ["ChestB"],
		"coins_left": ["Coin1"],
	})
	var file := FileAccess.open(SaveManager.slot_path(slot), FileAccess.WRITE)
	file.store_string("G04SAVE 1 %s\n%s" % [payload.sha256_text(), payload])
	print("wrote a format-1 save to ", slot)


func _write_future(slot: String) -> void:
	var payload := "{}"
	var file := FileAccess.open(SaveManager.slot_path(slot), FileAccess.WRITE)
	file.store_string("G04SAVE 9 %s\n%s" % [payload.sha256_text(), payload])


func _autosave() -> void:
	get_tree().change_scene_to_file("res://world.tscn")
	await get_tree().scene_changed
	SaveManager.saved.connect(func(slot: String) -> void: print("autosaved to ", slot))
	SaveManager.start_autosave(0.2)
	for i in 4:
		await SaveManager.saved
	print("autosave files: ", Array(DirAccess.get_files_at(SaveManager.SAVE_DIR)).filter(
			func(f: String) -> bool: return f.begins_with("auto_")))


func _print_world(title: String) -> void:
	var world := get_tree().current_scene
	var player: Node2D = world.get_node("Player")
	print(title, ":")
	print("  player at %s, hp %d, gold %d, inventory %s" % [player.position, player.hp, player.gold, player.inventory])
	for chest: String in ["ChestA", "ChestB"]:
		print("  %s opened: %s" % [chest, world.get_node(chest).opened])
	var coins := world.get_children().filter(func(n: Node) -> bool: return n.name.begins_with("Coin"))
	print("  coins left: ", coins.map(func(n: Node) -> String: return n.name))
	print("  drops: ", world.get_node("Drops").get_children().map(
			func(n: Node) -> String: return "%s at %s" % [n.item_id, n.position]))
```

### Running it

A new game: collect a coin, open a chest (which drops a sword), save; play on, save again:

```console
$ { godot --headless --path savegame --import; } >/dev/null 2>&1
$ godot --headless --no-header --path savegame -- play
first save: OK
second save: OK
state when saved:
  player at (260.0, 40.0), hp 65, gold 15, inventory [&"potion"]
  ChestA opened: true
  ChestB opened: false
  coins left: ["Coin1"]
  drops: ["sword at (100.0, 16.0)"]
files: ["slot_1.save", "slot_1.save.bak"]
```

The file on disk (the checksum and the date change on every save):

```console
$ head -c 60 ~/.local/share/godot/app_userdata/G04\ Save\ Game/saves/slot_1.save; echo
G04SAVE 3 <any>
$ sed -n '2,12p' ~/.local/share/godot/app_userdata/G04\ Save\ Game/saves/slot_1.save
{
	"meta": {
		"game_version": "1.3.0",
		"level": "res://world.tscn",
		"play_time": <any>,
		"saved_at": "<any>",
		"summary": "65 HP, 15 gold"
	},
	"placed": {
		"ChestA": {
			"opened": true
```

A **new process** loads it. The coins collected before saving are gone, the chest is open, and the dropped sword is back where it was:

```console
$ godot --headless --no-header --path savegame -- load slot_1
load slot_1: OK
state after loading:
  player at (260.0, 40.0), hp 65, gold 15, inventory [&"potion"]
  ChestA opened: true
  ChestB opened: false
  coins left: ["Coin1"]
  drops: ["sword at (100.0, 16.0)"]
```

A crash while saving is simulated by cutting the file in half. Loading detects the bad checksum and falls back to the backup, which is the *first* save:

```console
$ godot --headless --no-header --path savegame -- corrupt slot_1
cut slot_1.save to 314 bytes
$ godot --headless --no-header --path savegame -- load slot_1
WARNING: save 'slot_1' is missing or damaged, trying the backup
     at: push_warning (core/variant/variant_utility.cpp:1034)
     GDScript backtrace (most recent call first):
         [0] load_game (res://save_manager.gd:111)
         [1] _load (res://demo.gd:46)
         [2] _ready (res://demo.gd:14)
load slot_1: OK
state after loading:
  player at (120.0, 40.0), hp 100, gold 10, inventory []
  ChestA opened: true
  ChestB opened: false
  coins left: ["Coin1", "Coin3"]
  drops: ["sword at (100.0, 16.0)"]
```

A player returns with a save from version 1.0 of the game. It is migrated in two steps:

```console
$ godot --headless --no-header --path savegame -- legacy old_save
wrote a format-1 save to old_save
$ godot --headless --no-header --path savegame -- load old_save
  migrated 'old_save' from format 1 to 3
load old_save: OK
state after loading:
  player at (30.0, 70.0), hp 64, gold 15, inventory []
  ChestA opened: false
  ChestB opened: true
  coins left: ["Coin1"]
  drops: []
```

A save from a *newer* version is refused, and an unknown slot is reported:

```console
$ godot --headless --no-header --path savegame -- future from_2030
$ godot --headless --no-header --path savegame -- load from_2030
ERROR: save 'from_2030' was made by a newer version of the game (format 9)
   at: push_error (core/variant/variant_utility.cpp:1024)
   GDScript backtrace (most recent call first):
       [0] load_game (res://save_manager.gd:117)
       [1] _load (res://demo.gd:46)
       [2] _ready (res://demo.gd:14)
load from_2030: File unrecognized
$ godot --headless --no-header --path savegame -- load nothing_here
WARNING: save 'nothing_here' is missing or damaged, trying the backup
     at: push_warning (core/variant/variant_utility.cpp:1034)
     GDScript backtrace (most recent call first):
         [0] load_game (res://save_manager.gd:111)
         [1] _load (res://demo.gd:46)
         [2] _ready (res://demo.gd:14)
load nothing_here: File corrupt
```

The slot list for a load menu (the damaged `slot_1` is listed as such, so the menu can offer to restore the backup, and the old save is migrated in memory to read its summary):

```console
$ godot --headless --no-header --path savegame -- slots
from_2030  made by a newer version
old_save   format 1  64 HP, 15 gold
slot_1     damaged
```

Autosave every 0.2 seconds, rotating over three files:

```console
$ godot --headless --no-header --path savegame -- autosave
autosaved to auto_0
autosaved to auto_1
autosaved to auto_2
autosaved to auto_0
autosave files: ["auto_0.save", "auto_0.save.bak", "auto_1.save", "auto_2.save"]
```

What to add in a real game:

- **A thumbnail**: `get_viewport().get_texture().get_image()`, scaled down, saved as PNG next to the save (`slot_1.png`) for the load menu.
- **Save in a thread** if the data is large: collect the dictionary on the main thread (the scene tree is not thread-safe), then serialize and write it on a `WorkerThreadPool` task ([guide 12](12-networking-multiplayer-and-threads.md)).
- **Platform storage**: on consoles and some stores, saves must go through the platform's API; on the Web, `user://` lives in IndexedDB and can be cleared with the browser data; on Android, an uninstall deletes `user://`. Cloud saves (Steam Cloud and friends) sync files in `user://` that you declare in the store's settings.
- **Never trust a save in competitive features.** Saves are on the player's machine; anything that affects leaderboards or other players must be validated by a server.

## 26. Settings: audio, video and key bindings

Settings differ from saves: there is one set per player (not per slot), they must be applied *before* the first scene is shown, and they must survive game updates that add new options. A `ConfigFile` in `user://` fits well: readable, typed, and old files simply lack the new keys, which then take their defaults.

```ini
; file: gamesettings/project.godot
config_version=5

[application]

config/name="G04 Settings File"
run/main_scene="res://main.tscn"

[autoload]

Settings="*res://settings.gd"

[input]

jump={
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
"physical_keycode": 32,
"key_label": 0,
"unicode": 32,
"location": 0,
"echo": false,
"script": null
)]
}
```

(That `[input]` section is what the editor writes for an action `jump` bound to Space, in the one-property-per-line form of 4.8.)

```gdscript
# file: gamesettings/settings.gd
## Autoload "Settings": loads user://settings.cfg at start-up, applies it,
## and saves changes. Missing keys take the defaults below.
extends Node

const PATH := "user://settings.cfg"
const VERSION := 2
const REMAPPABLE: Array[StringName] = [&"jump"]

const DEFAULTS := {
	"audio": {"master": 1.0, "music": 0.8, "sfx": 0.8},
	"video": {"window_mode": DisplayServer.WINDOW_MODE_WINDOWED, "vsync": true, "max_fps": 0, "scale": 1.0},
	"game": {"language": "en", "subtitles": true},
}

var _config := ConfigFile.new()


func _ready() -> void:
	_ensure_buses()
	load_settings()
	apply_all()


func get_value(section: String, key: String) -> Variant:
	return _config.get_value(section, key, DEFAULTS[section][key])


func set_value(section: String, key: String, value: Variant) -> void:
	_config.set_value(section, key, value)
	apply_all()


func load_settings() -> void:
	var err := _config.load(PATH)
	if err == ERR_FILE_NOT_FOUND:
		print("settings: first run, using defaults")
		return
	if err != OK:
		push_warning("settings: cannot read %s (%s), using defaults" % [PATH, error_string(err)])
		_config.clear()
		return
	var version: int = _config.get_value("meta", "version", 1)
	if version < 2:
		# Version 1 stored volumes in decibels. Convert to linear 0..1.
		for key: String in ["master", "music", "sfx"]:
			if _config.has_section_key("audio", key):
				_config.set_value("audio", key, db_to_linear(_config.get_value("audio", key)))
		print("settings: migrated from version ", version)


func save_settings() -> Error:
	_config.set_value("meta", "version", VERSION)
	# Key bindings: store plain data, not InputEvent objects (see section 21).
	for action: StringName in REMAPPABLE:
		var keys: Array[int] = []
		for event: InputEvent in InputMap.action_get_events(action):
			if event is InputEventKey:
				keys.append(event.physical_keycode)
		_config.set_value("input", action, keys)
	return _config.save(PATH)


func apply_all() -> void:
	for bus: String in ["master", "music", "sfx"]:
		var index := AudioServer.get_bus_index(bus.capitalize())
		AudioServer.set_bus_volume_linear(index, get_value("audio", bus))
	DisplayServer.window_set_mode(get_value("video", "window_mode"))
	DisplayServer.window_set_vsync_mode(DisplayServer.VSYNC_ENABLED if get_value("video", "vsync") else DisplayServer.VSYNC_DISABLED)
	Engine.max_fps = get_value("video", "max_fps")
	get_tree().root.content_scale_factor = get_value("video", "scale")
	TranslationServer.set_locale(get_value("game", "language"))
	for action: StringName in REMAPPABLE:
		if _config.has_section_key("input", action):
			InputMap.action_erase_events(action)
			for keycode: int in _config.get_value("input", action):
				var event := InputEventKey.new()
				event.physical_keycode = keycode as Key
				InputMap.action_add_event(action, event)


func rebind(action: StringName, keycode: Key) -> void:
	InputMap.action_erase_events(action)
	var event := InputEventKey.new()
	event.physical_keycode = keycode
	InputMap.action_add_event(action, event)


func reset_bindings() -> void:
	InputMap.load_from_project_settings()           # back to project.godot's map
	for action: StringName in REMAPPABLE:
		if _config.has_section_key("input", action):
			_config.erase_section_key("input", action)


## A real game defines its buses in the editor (Audio tab at the bottom);
## this example creates them in code so the project stays small.
func _ensure_buses() -> void:
	for bus: String in ["Music", "Sfx"]:
		if AudioServer.get_bus_index(bus) == -1:
			AudioServer.add_bus()
			AudioServer.set_bus_name(AudioServer.bus_count - 1, bus)
```

```gdscript
# file: gamesettings/main.gd
extends Node

func _ready() -> void:
	var args := OS.get_cmdline_user_args()
	match args[0] if args.size() > 0 else "show":
		"change":
			Settings.set_value("audio", "music", 0.25)
			Settings.set_value("video", "max_fps", 144)
			Settings.set_value("game", "language", "it")
			Settings.rebind(&"jump", KEY_W)
			print("save: ", error_string(Settings.save_settings()))
		"reset":
			Settings.reset_bindings()
			print("save: ", error_string(Settings.save_settings()))
	_show()
	get_tree().quit()


func _show() -> void:
	print("music volume: %.2f linear (%.1f dB)" % [
			AudioServer.get_bus_volume_linear(AudioServer.get_bus_index("Music")),
			AudioServer.get_bus_volume_db(AudioServer.get_bus_index("Music"))])
	print("max fps: ", Engine.max_fps, ", locale: ", TranslationServer.get_locale())
	print("jump keys: ", InputMap.action_get_events(&"jump").map(
			func(e: InputEventKey) -> String: return OS.get_keycode_string(e.physical_keycode)))
```

```ini
; file: gamesettings/main.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://main.gd" id="1_main"]

[node name="Main" type="Node"]
script = ExtResource("1_main")
```

First run (no settings file), then a run that changes and saves settings, then a plain run that shows they were loaded and applied at start-up:

```console
$ godot --headless --no-header --path gamesettings
settings: first run, using defaults
music volume: 0.80 linear (-1.9 dB)
max fps: 0, locale: en
jump keys: ["Space"]
$ godot --headless --no-header --path gamesettings -- change
settings: first run, using defaults
save: OK
music volume: 0.25 linear (-12.0 dB)
max fps: 144, locale: it
jump keys: ["W"]
$ godot --headless --no-header --path gamesettings
music volume: 0.25 linear (-12.0 dB)
max fps: 144, locale: it
jump keys: ["W"]
$ cat ~/.local/share/godot/app_userdata/G04\ Settings\ File/settings.cfg
[audio]

music=0.25

[video]

max_fps=144

[game]

language="it"

[meta]

version=2

[input]

jump=Array[int]([87])
```

An old settings file (version 1, volumes in decibels, jump bound to W) is migrated, and resetting the key bindings restores the project's map:

```console
$ printf '[audio]\n\nmusic=-6.0\n\n[input]\n\njump=[87]\n' > ~/.local/share/godot/app_userdata/G04\ Settings\ File/settings.cfg
$ godot --headless --no-header --path gamesettings
settings: migrated from version 1
music volume: 0.50 linear (-6.0 dB)
max fps: 0, locale: en
jump keys: ["W"]
$ godot --headless --no-header --path gamesettings -- reset
settings: migrated from version 1
save: OK
music volume: 0.50 linear (-6.0 dB)
max fps: 0, locale: en
jump keys: ["Space"]
```

Notes on the design:

- **Apply settings in an autoload's `_ready()`**, which runs before the main scene, so the first frame already has the right volume, window mode and bindings.
- **Store volumes as linear values (0..1)** and convert for the bus with `set_bus_volume_linear()` (added in 4.4; before that, `set_bus_volume_db(index, linear_to_db(v))`). A slider from 0 to 1 then feels natural; decibels are logarithmic.
- **Store key bindings as plain data** (physical key codes, joypad buttons and axes), not as `InputEvent` objects. Storing the objects in a `ConfigFile` works (you saw the 4.8 format in section 4), but plain integers are safer to load and easier to migrate. Use `physical_keycode` so that bindings follow key *positions* (WASD stays WASD on an AZERTY keyboard), and show them to the player with `DisplayServer.keyboard_get_label_from_physical()` ([guide 11](11-input-navigation-and-ai.md)).
- **Version the settings file too**, and migrate, as for saves. The version-1 file above had a value in decibels; without the migration, `-6.0` would have been read as a linear volume.
- **Window and display settings** (`window_set_mode`, vsync, resolution) do nothing visible in a headless run, but the calls are the same with a window. Some settings (renderer, MSAA through project settings) need a restart; tell the player.
- **Do not put player settings in `project.godot` or `override.cfg`.** Those are the developer's files.

## 27. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Per-instance state in a shared resource | Damaging one enemy damages all; one material change recolors every instance | Keep state on the node; or `resource_local_to_scene`; or `duplicate()` in `_ready()` (section 9) |
| Assuming sub-resources of a scene are per instance | Same as above, with a resource created in the Inspector | Sub-resources are shared between instances too: enable *Local to Scene* |
| `duplicate()` and arrays | Changing the copy's array changes the original | `duplicate()` is shallow: use `duplicate(true)` or `duplicate_deep()` |
| Relying on pre-4.5 `duplicate(true)` | External resources are no longer copied | `duplicate_deep(Resource.DEEP_DUPLICATE_ALL)` |
| `_init()` with required parameters in a resource script | `Method expected 1 argument(s), but called with 0`; the loaded resource has no script and no data | Give every `_init()` parameter a default |
| Reordering an exported `enum` | Saved resources silently change meaning | Append new values; or give explicit numbers |
| Renaming an exported property | Old `.tres` files lose that value (warning, then default) | Edit files, or keep a compatibility setter until all files are re-saved |
| `class_name` not found in CI or a fresh checkout | `Identifier "Item" not declared in the current scope` | Run `godot --headless --import` once first (builds `.godot/global_script_class_cache.cfg`) |
| Nodes created in code missing from a saved scene | `PackedScene.pack()` drops them silently | Set `child.owner = root` for every node to save |
| Expecting `ResourceSaver.save()` to set the path | `load()` returns a different object than the one you saved | `take_over_path(path)` after saving |
| Saving into a folder that does not exist | `Cannot save file`, `ERR_FILE_CANT_OPEN` | `DirAccess.make_dir_recursive_absolute()` first |
| `preload()` of big or many resources in autoloads | Slow start-up, high memory | `load()` when needed, or threaded loading |
| Cyclic `preload()` between scenes | Load error about a cyclic reference | Use `load()` at run time in one direction |
| Blocking `load()` of a big level | The game freezes; the OS says "not responding" | `ResourceLoader.load_threaded_request()` with a loading screen |
| Forgetting `load_threaded_get()` | The resource stays in memory | Always collect requested loads |
| Treating the type hint as a check | `ResourceLoader.load(path, "Texture2D")` returns some other type | Check with `is` |
| `FileAccess.file_exists("res://icon.png")` in an export | `false`, although `load()` works | `ResourceLoader.exists()` for resources |
| Listing `res://` with `DirAccess` in an export | Names end in `.remap`, `.import`, `.gdc` | `ResourceLoader.list_directory()` |
| Reading images with `FileAccess`/`Image.load()` from `res://` in an export | File not found: sources are not exported | `load()` the imported resource; or import as *Keep File* |
| Writing to `res://` | Works in the editor; fails (or writes next to the executable) in exports | Write only to `user://` |
| JSON numbers | `42` comes back as `42.0`; `is int` is false; large IDs lose digits | Convert with `int()`; store big IDs as strings |
| `JSON.stringify()` of vectors and colors | They come back as strings like `"(1.0, 2.0)"` | Convert by hand, or `JSON.from_native()`/`to_native()` |
| Loading `.tres`, `ConfigFile` or `str_to_var()` data from other people | Arbitrary code runs on load | JSON or `bytes_to_var()`/`get_var()` without objects for untrusted data |
| Expecting encryption to stop cheaters | Players find the key in the game and edit saves anyway | Accept it; validate on a server where it matters |
| Writing the save file in place | A crash mid-save destroys the only save | Write a temp file, then rename; keep a backup |
| No version number in save files | An update cannot read old saves | Version every format; write migrations |
| `eof_reached()` loops | One extra empty line at the end | Skip the last empty line, or split `get_as_text()` |
| Opening a compressed file with the wrong mode | Garbage or errors when reading | Read with the mode it was written with |
| `DirAccess.copy()` with relative paths | `Failed to open` / `File not found` | Pass full `user://` paths |
| `DirAccess.remove()` on a non-empty folder | `Failed` | Delete the contents recursively first |
| `--import` aborting at exit in 4.8.0 (`Parameter "singleton" is null`) | "Aborted (core dumped)" after a complete import | Harmless; ignore the exit status, or rerun |
| `CACHE_MODE_REPLACE` and default values | A property changed in memory survives the reload | Only values stored in the file are replaced; defaults are not written |

## 28. Cheat sheet

```gdscript
# --- Resources ---------------------------------------------------------------
class_name ItemData extends Resource           # custom resource type
@export var price: int = 0                      # saved
@export_storage var internal: int = 0           # saved, hidden in the Inspector
var cache: int = 0                              # not saved
func _init(p: int = 0) -> void: pass           # parameters need defaults

var r: ItemData = load("res://items/sword.tres")          # cached, blocking
const SCENE := preload("res://enemy.tscn")                # at compile time
ResourceLoader.load(path, "", ResourceLoader.CACHE_MODE_IGNORE)   # fresh copy
ResourceLoader.exists(path)                     # resource exists (works in exports)
ResourceLoader.get_resource_type(path)          # class without loading (new in 4.8)
ResourceLoader.list_directory("res://items")    # resources in a folder (works in exports)
ResourceSaver.save(res, "res://x.tres")         # .tres/.tscn text, .res/.scn binary
ResourceSaver.save(res, "res://x.res", ResourceSaver.FLAG_COMPRESS)
res.take_over_path("res://x.tres")              # make this object "be" the file
res.duplicate()                                 # shallow: arrays and sub-resources shared
res.duplicate_deep()                            # internal sub-resources copied (4.5+)
res.duplicate_deep(Resource.DEEP_DUPLICATE_ALL) # everything copied
res.emit_changed()                              # notify listeners of "changed"
# resource_local_to_scene = true   -> one copy per scene instance; _setup_local_to_scene()

# --- Background loading ------------------------------------------------------
ResourceLoader.load_threaded_request(path, "", true)
var p := []
match ResourceLoader.load_threaded_get_status(path, p):     # p[0] = 0.0 .. 1.0
	ResourceLoader.THREAD_LOAD_LOADED: var scene: PackedScene = ResourceLoader.load_threaded_get(path)

# --- UIDs ------------------------------------------------------------------------
ResourceUID.path_to_uid("res://a.tres")         # "uid://..." (or the path if none)
ResourceUID.uid_to_path("uid://...")
ResourceUID.ensure_path(path_or_uid)
load("uid://cvn3w5hq7rrdt")

# --- Files -------------------------------------------------------------------------
var f := FileAccess.open("user://x.txt", FileAccess.WRITE)   # null on error
if f == null: push_error(error_string(FileAccess.get_open_error()))
f.store_line("text"); f.store_32(7); f.store_var({"a": 1}); f.close()
FileAccess.get_file_as_string(path); FileAccess.get_file_as_bytes(path)
FileAccess.open_compressed(path, FileAccess.WRITE, FileAccess.COMPRESSION_ZSTD)
FileAccess.open_encrypted_with_pass(path, FileAccess.WRITE, "password")
DirAccess.make_dir_recursive_absolute("user://saves")
DirAccess.get_files_at("user://saves"); DirAccess.rename_absolute(a, b); DirAccess.remove_absolute(p)
OS.get_user_data_dir(); ProjectSettings.globalize_path("user://")

# --- Formats -------------------------------------------------------------------------
var cfg := ConfigFile.new(); cfg.set_value("audio", "music", 0.8); cfg.save("user://settings.cfg")
cfg.load("user://settings.cfg"); cfg.get_value("audio", "music", 1.0)    # always pass a default
JSON.stringify(data, "\t"); JSON.parse_string(text)                       # numbers -> float
JSON.from_native(value); JSON.to_native(parsed)                           # keeps Godot types (4.4+)
var_to_str(v); str_to_var(s)                    # text; str_to_var decodes objects: trusted data only
var_to_bytes(v); bytes_to_var(b)                # binary; objects refused by default
Marshalls.raw_to_base64(bytes); Marshalls.variant_to_base64(v)
"text".sha256_text(); FileAccess.get_sha256(path); HashingContext; Crypto.hmac_digest()
```

```console
$ # skip-test (reference only)
$ godot --headless --path PROJECT --import                 # scan + import (CI, fresh checkout)
$ godot --headless --path PROJECT --script tool.gd -- args # tool script; args via OS.get_cmdline_user_args()
```

| File | What it is | Commit it? |
|---|---|---|
| `*.tres`, `*.tscn` | text resources and scenes | yes |
| `*.res`, `*.scn` | binary resources and scenes | yes (if you made them) |
| `*.import` | import options and UID of a source file | yes |
| `*.gd.uid`, `*.gdshader.uid` | UIDs of scripts and shaders (4.4+) | yes |
| `.godot/` | caches: imported files, class cache, UID cache | no |
| `project.godot`, `export_presets.cfg` | `ConfigFile`s: project settings, export presets | yes (`export_presets.cfg` may contain secrets: check) |
| `override.cfg` | local overrides of project settings | usually no |
| `user://...` | player data | not in the project |

## 29. Official references

- [Resources](https://docs.godotengine.org/en/stable/tutorials/scripting/resources.html) and [the `Resource` class](https://docs.godotengine.org/en/stable/classes/class_resource.html)
- [TSCN file format](https://docs.godotengine.org/en/stable/engine_details/file_formats/tscn.html)
- [Background loading](https://docs.godotengine.org/en/stable/tutorials/io/background_loading.html), [`ResourceLoader`](https://docs.godotengine.org/en/stable/classes/class_resourceloader.html), [`ResourceSaver`](https://docs.godotengine.org/en/stable/classes/class_resourcesaver.html), [`ResourceUID`](https://docs.godotengine.org/en/stable/classes/class_resourceuid.html)
- [Import process](https://docs.godotengine.org/en/stable/tutorials/assets_pipeline/import_process.html), [importing images](https://docs.godotengine.org/en/stable/tutorials/assets_pipeline/importing_images.html), [importing audio samples](https://docs.godotengine.org/en/stable/tutorials/assets_pipeline/importing_audio_samples.html), [importing 3D scenes](https://docs.godotengine.org/en/stable/tutorials/assets_pipeline/importing_3d_scenes/index.html)
- [File system](https://docs.godotengine.org/en/stable/tutorials/scripting/filesystem.html) and [data paths](https://docs.godotengine.org/en/stable/tutorials/io/data_paths.html)
- [`FileAccess`](https://docs.godotengine.org/en/stable/classes/class_fileaccess.html), [`DirAccess`](https://docs.godotengine.org/en/stable/classes/class_diraccess.html), [`ConfigFile`](https://docs.godotengine.org/en/stable/classes/class_configfile.html), [`JSON`](https://docs.godotengine.org/en/stable/classes/class_json.html), [`Marshalls`](https://docs.godotengine.org/en/stable/classes/class_marshalls.html)
- [Saving games](https://docs.godotengine.org/en/stable/tutorials/io/saving_games.html), [runtime file loading and saving](https://docs.godotengine.org/en/stable/tutorials/io/runtime_file_loading_and_saving.html)
- [Binary serialization API](https://docs.godotengine.org/en/stable/tutorials/io/binary_serialization_api.html)
- [`ProjectSettings`](https://docs.godotengine.org/en/stable/classes/class_projectsettings.html) and [feature tags](https://docs.godotengine.org/en/stable/tutorials/export/feature_tags.html)
- [Upgrading to Godot 4.8](https://docs.godotengine.org/en/latest/tutorials/migrating/upgrading_to_godot_4.8.html), and for 4.5's resource duplication changes, [upgrading to Godot 4.5](https://docs.godotengine.org/en/stable/tutorials/migrating/upgrading_to_godot_4.5.html)
- In this series: [guide 02](02-nodes-scenes-and-scene-tree.md) (scenes, instancing, autoloads), [guide 03](03-gdscript.md) (`@export` and typing), [guide 07](07-3d-and-rendering.md) (3D import, texture streaming), [guide 12](12-networking-multiplayer-and-threads.md) (threads), [guide 13](13-csharp-gdextension-and-editor-plugins.md) (import plugins), [guide 14](14-export-debugging-performance-and-testing.md) (export, PCK), [guide 15](15-whats-new-in-4.8-and-migrating.md) (what's new), and the case study [Godot, explained through Burraco](../godot-guide-burraco.md).
