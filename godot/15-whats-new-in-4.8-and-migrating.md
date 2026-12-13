# What's new in Godot 4.8, and migrating

This guide is the series' reference for **Godot 4.8**: every notable feature of the release, each with a short explanation (what it is, why it matters, the exact API names) and a small runnable example; the breaking changes, each shown with the old code, the real 4.8 error or behaviour, and the fix; the defaults that differ between new and upgraded projects; a grouped summary of the complete API diff between 4.7.2 and 4.8; step-by-step migration from 4.7, from earlier 4.x versions and from Godot 3.x (with the 3-to-4 converter run on a real 3.x project); and a short history of Godot 4 with the release and support policy.

The other guides of the series cover the same features in their context: GUI in [guide 09](09-ui-and-localization.md), physics in [guide 06](06-physics.md), animation in [guide 10](10-animation-and-audio.md), rendering in [guide 07](07-3d-and-rendering.md) and [guide 08](08-shaders-and-vfx.md), input in [guide 11](11-input-navigation-and-ai.md), C# and editor plugins in [guide 13](13-csharp-gdextension-and-editor-plugins.md), export in [guide 14](14-export-debugging-performance-and-testing.md). Here each feature is compact, and links there for depth. If you already use Godot 4.x, this is the guide to read first.

> **Every example was run.** Each file starts with a file marker (`# file:` for GDScript and shell, `; file:` for `project.godot`, `.tscn`, `.tres`, `.import` and `.cfg`, `// file:` for C#, `<!-- file: -->` for XML). The `console` blocks show the real commands and their real output, produced on x86-64 Linux with **Godot 4.8-stable** (`4.8.stable.official.6b1d9928d`) as `godot`, the 4.8 .NET build as `godot-mono` with the .NET SDK 10.0.404, and **Godot 4.7.2-stable** as `godot47` for the before/after comparisons. Headless examples use `--headless`; examples that render images ran in a window (on a virtual X display, Vulkan on an NVIDIA RTX 2060 for Forward+, OpenGL for the Compatibility renderer). In outputs, `<any>` marks text that changes from run to run (object IDs, timings, file dates), and a line `...` stands for lines left out. Items that need a device, a headset or Windows are labeled as not run.

Versions (December 2026): Godot 4.8-stable (10 December 2026), Godot 4.7.2-stable (18 August 2026), .NET 10, `Godot.NET.Sdk` 4.8.0.

## Table of Contents

1. [Godot 4.8 at a glance](#1-godot-48-at-a-glance)
2. [Two binaries: `godot` and `godot47`](#2-two-binaries-godot-and-godot47)
3. [Core and scripting API](#3-core-and-scripting-api)
4. [GDScript](#4-gdscript)
5. [GUI controls](#5-gui-controls)
6. [Theme sounds](#6-theme-sounds)
7. [Physics](#7-physics)
8. [Animation](#8-animation)
9. [3D and rendering](#9-3d-and-rendering)
10. [Visual shaders and the shading language](#10-visual-shaders-and-the-shading-language)
11. [Input, display and platforms](#11-input-display-and-platforms)
12. [Audio](#12-audio)
13. [Editor and editor plugins](#13-editor-and-editor-plugins)
14. [C# and .NET](#14-c-and-net)
15. [XR](#15-xr)
16. [Breaking changes: old code, the 4.8 error, and the fix](#16-breaking-changes-old-code-the-48-error-and-the-fix)
17. [Changed defaults: new projects vs existing projects](#17-changed-defaults-new-projects-vs-existing-projects)
18. [The complete API diff 4.7 → 4.8, by area](#18-the-complete-api-diff-47--48-by-area)
19. [Migrating from 4.7 to 4.8, step by step](#19-migrating-from-47-to-48-step-by-step)
20. [Migrating from earlier 4.x versions](#20-migrating-from-earlier-4x-versions)
21. [Migrating from Godot 3.x](#21-migrating-from-godot-3x)
22. [A short history of Godot 4](#22-a-short-history-of-godot-4)
23. [Legacy you will still see](#23-legacy-you-will-still-see)
24. [Common pitfalls](#24-common-pitfalls)
25. [Cheat sheet](#25-cheat-sheet)
26. [Official references](#26-official-references)

---

## 1. Godot 4.8 at a glance

Godot 4.8-stable was released on **10 December 2026**, six months after 4.7 (18 June 2026). The official announcement is titled "Putting all the pieces together": it has few brand-new systems, and many features that finish or connect systems added in 4.3–4.7. About 400 people contributed more than 2000 commits.

The headline features, with the section of this guide that shows each one and the guide of the series that covers it in context:

| Area | What is new in 4.8 | Here | In context |
|---|---|---|---|
| VFX | `Trail3D` node (and its base `LineBase3D`): ribbons behind moving objects | [§9.1](#91-trail3d) | [guide 07](07-3d-and-rendering.md), [guide 08](08-shaders-and-vfx.md) |
| Scripting | `FuzzySearch` / `FuzzySearchMatch`: the editor's fuzzy matcher, now for your games | [§3.1](#31-fuzzysearch) | [guide 09](09-ui-and-localization.md) |
| Editor | Main-screen plugins become docks (`EditorDock`, `add_dock()`) | [§13.1](#131-main-screens-are-now-docks) | [guide 13](13-csharp-gdextension-and-editor-plugins.md) |
| Shaders | Visual shader node groups (subgraphs): `VisualShaderGroup`, `VisualShaderNodeGroup` | [§10.1](#101-visual-shader-node-groups) | [guide 08](08-shaders-and-vfx.md) |
| Rendering | Texture mip streaming (`StreamedTexture2D`, `TextureStreaming`) | [§9.6](#96-texture-mip-streaming) | [guide 07](07-3d-and-rendering.md) |
| Rendering | Screen-space contact shadows; multi-bounce ambient occlusion | [§9.2](#92-screen-space-contact-shadows), [§9.3](#93-multi-bounce-ambient-occlusion) | [guide 07](07-3d-and-rendering.md) |
| GUI | `Label`/`RichTextLabel` automatic font size; `SpinBox.format`; tab sizing modes; `BoxContainer.reverse_sort`; `BaseButton.press()`; sticky `Tree` items | [§5](#5-gui-controls) | [guide 09](09-ui-and-localization.md) |
| GUI / audio | Sound theme items: controls play sounds from the theme | [§6](#6-theme-sounds) | [guide 09](09-ui-and-localization.md) |
| Physics | Non-allocating query API (`intersect_ray_into()` and five more); `RigidBody*.get_velocity_at_position()` | [§7](#7-physics) | [guide 06](06-physics.md) |
| Animation | Makima interpolation; animation-tree observers; `AnimationPlayer.clear_cache_on_stop` | [§8](#8-animation) | [guide 10](10-animation-and-audio.md) |
| Input | Gamepad touchpads, device orientation, built-in Alt+Enter fullscreen toggle, gyro auto-calibration | [§11](#11-input-display-and-platforms) | [guide 11](11-input-navigation-and-ai.md) |
| Android | SDK manager in the editor, AAR export, new Gradle build layout | [§11.6](#116-platform-notes) | [guide 14](14-export-debugging-performance-and-testing.md) |
| C# | .NET 10 minimum, `[IgnoreMember]` | [§14](#14-c-and-net) | [guide 13](13-csharp-gdextension-and-editor-plugins.md) |
| XR | OpenXR spatial containers, foveated inset rendering, visionOS improvements | [§15](#15-xr) | [guide 07](07-3d-and-rendering.md) |

And what can break an existing project (details in [§16](#16-breaking-changes-old-code-the-48-error-and-the-fix) and [§17](#17-changed-defaults-new-projects-vs-existing-projects)):

- a script that `extends` one of its own inner classes no longer compiles;
- `ClassDB.can_instantiate()` no longer knows `class_name` scripts;
- `Image.compress()` takes a `profile` instead of `astc_format`;
- C# needs .NET 10;
- editor plugins with a main screen, and `EditorInterface.get_editor_main_screen()`, behave differently;
- GDExtensions must be rebuilt and may not shadow members of their base class;
- the Android build template folder has a new layout;
- new projects get different defaults (multi-bounce occlusion, joypad focus, "Balloon" focus strategy, embedded game view), and every project gets an Alt+Enter fullscreen shortcut.

> **New in 4.8** is how other guides of this series mark these features. This guide is the place where all of them are collected, each with a compact, runnable example. The complete machine-made API diff between 4.7.2 and 4.8 is summarized, area by area, in [§18](#18-the-complete-api-diff-47--48-by-area): nothing in it is left out.

## 2. Two binaries: `godot` and `godot47`

Most examples in this guide run with **`godot`, the 4.8 binary**. To show what changed, some examples also run the same code with **`godot47`, a Godot 4.7.2 binary**. If you want to reproduce those, download 4.7.2 from the [download archive](https://godotengine.org/download/archive/) and make a link to it called `godot47` on your `PATH` (or replace the name in the commands):

```console
$ godot --version
4.8.stable.official.6b1d9928d
$ godot47 --version
4.7.2.stable.official.ed1daf0bf
```

Two binaries can live side by side without problems. Editor settings are per minor version (`~/.config/godot/editor_settings-4.8.tres` and `editor_settings-4.7.tres` on Linux), so the two editors do not fight over them. Projects are the risky part: when 4.8 opens and saves a project, the files may use features 4.7 cannot read. Keep the project under version control before you open it with a newer version ([§19](#19-migrating-from-47-to-48-step-by-step)).

Every example project in this guide is small: a `project.godot` with a name, and one or more scripts. The first one holds the core and scripting examples:

```ini
; file: core/project.godot
config_version=5

[application]
config/name="G15 Core"
```

## 3. Core and scripting API

### 3.1 FuzzySearch

**New in 4.8.** `FuzzySearch` is the matcher behind the editor's *Quick Open* dialog (Ctrl+Shift+O) and the command palette, now exposed to scripts. It finds strings that *mostly* match a query, while allowing gaps ("plyr" finds "player"), small typos, and tokens out of order. You can use it for an in-game item search, a console command finder, a level select filter, or an editor plugin.

The API is two `RefCounted` classes, both marked *experimental* in the class reference (the API may still change in 4.9):

| Member | Default | Meaning |
|---|---|---|
| `search(query, target) -> FuzzySearchMatch` | | Match one string; returns `null` when there is no match |
| `search_all(query, targets: PackedStringArray) -> Array[FuzzySearchMatch]` | | Match many strings; results sorted by score, best first |
| `case_sensitive` | `false` | Whether case must match |
| `max_misses` | `2` | Query characters that may be missing from the target before it is rejected |
| `use_exact_tokens` | `false` | Each space-separated token must appear as an exact substring (no gaps, no misses) |
| `start_offset` | `0` | Characters to skip at the start of every target (for example `6` to skip `res://`) |
| `max_results` | `100` | Upper bound for `search_all()` |
| `filter_low_scores` | `true` | Drop results much worse than the best ones (`search_all()` only) |
| `filter_cutoff`, `filter_factor` | `30.0`, `0.1` | Tune that filter |
| `FuzzySearchMatch.score` | | Higher is better; only comparable within one query |
| `FuzzySearchMatch.target`, `original_index` | | The matched string and its index in the input array |
| `FuzzySearchMatch.get_matched_substrings() -> Array[Vector2i]` | | Matched intervals: `x` = start, `y` = length |

A small item search that highlights the matched letters with BBCode, ready for a `RichTextLabel`:

```gdscript
# file: core/fuzzy.gd
extends SceneTree

const ITEMS: PackedStringArray = [
	"Iron Sword", "Iron Shield", "Steel Sword", "Sword of Storms",
	"Healing Potion", "Greater Healing Potion", "Poison Dagger", "Shadow Cloak",
]


## Wraps every matched interval of the target in [b]...[/b].
func highlight(m: FuzzySearchMatch) -> String:
	var text := m.target
	var parts: Array[Vector2i] = m.get_matched_substrings()
	# Insert from the end, so earlier indices stay valid.
	parts.sort_custom(func(a: Vector2i, b: Vector2i) -> bool: return a.x > b.x)
	for p: Vector2i in parts:
		text = text.insert(p.x + p.y, "[/b]").insert(p.x, "[b]")
	return text


func show(fs: FuzzySearch, query: String) -> void:
	print("query '%s':" % query)
	for m: FuzzySearchMatch in fs.search_all(query, ITEMS):
		print("  %4d  #%d  %s" % [m.score, m.original_index, highlight(m)])


func _init() -> void:
	var fs := FuzzySearch.new()
	show(fs, "swrd")           # gaps are fine
	show(fs, "heal pot")       # several tokens
	show(fs, "sowrd")          # a typo (two letters swapped)
	fs.use_exact_tokens = true
	show(fs, "sword iron")     # exact tokens, any order
	print(fs.search("dagger", "Shadow Cloak"))  # no match -> null
	quit()
```

```console
$ godot --headless --no-header --path core --script fuzzy.gd
query 'swrd':
    26  #3  [b]Sw[/b]o[b]rd[/b] of Storms
    22  #0  Iron [b]Sw[/b]o[b]rd[/b]
    22  #2  [b]S[/b]teel S[b]w[/b]o[b]rd[/b]
query 'heal pot':
   257  #4  [b]Heal[/b]ing [b]Pot[/b]ion
   253  #5  Greater [b]Heal[/b]ing [b]Pot[/b]ion
query 'sowrd':
    10  #2  [b]S[/b]teel Sw[b]ord[/b]
    10  #3  [b]S[/b]w[b]ord[/b] of Storms
     6  #0  Iron [b]S[/b]w[b]ord[/b]
query 'sword iron':
   288  #0  [b]Iron[/b] [b]Sword[/b]
<Object#null>
```

Points worth knowing:

- **Scores are relative.** Compare them only between results of the same query. There is no 0–100 scale.
- **`search_all()` filters.** With `filter_low_scores` on, weak matches disappear when there are strong ones. For a list of ten items, set it to `false` to see everything that matched at all.
- **Paths:** for file lists, set `start_offset = 6` so that `res://` does not count. The editor's Quick Open also ranks exact prefix matches of the file name first in 4.8.
- The matcher works on Unicode strings, but it does not know about accents (`é` is not `e`). Normalize both sides yourself if that matters.

UI uses of this, such as a filter box over an `ItemList`, are in [guide 09](09-ui-and-localization.md).

### 3.2 ClassDB.is_class_exposed

**New in 4.8.** `ClassDB.get_class_list()` returns *every* registered class, including internal ones that the engine uses but that are not part of the scripting API (the GDScript function state, the internal physics server implementations, movie writers…). `ClassDB.is_class_exposed(class)` tells them apart, which matters for tools that list classes: a "create node" dialog, a serializer, a documentation generator.

```gdscript
# file: core/classdb.gd
extends SceneTree


func _init() -> void:
	var all := ClassDB.get_class_list()
	var hidden: PackedStringArray = []
	for c: String in all:
		if not ClassDB.is_class_exposed(c):
			hidden.append(c)
	print("%d classes, %d not exposed:" % [all.size(), hidden.size()])
	for c: String in hidden:
		print("  ", c)
	print("Node exposed: ", ClassDB.is_class_exposed(&"Node"))
	print("GodotPhysicsServer3D exposed: ", ClassDB.is_class_exposed(&"GodotPhysicsServer3D"))
	quit()
```

```console
$ godot --headless --no-header --path core --script classdb.gd
1086 classes, 17 not exposed:
  GDScriptFunctionState
  GDScriptNativeClass
  GLTFDocumentExtensionPhysics
  GLTFDocumentExtensionTextureKTX
  GLTFDocumentExtensionTextureWebP
  GodotNavigationServer2D
  GodotPhysicsServer2D
  GodotPhysicsServer3D
  MovieWriterMJPEG
  MovieWriterOGV
  MovieWriterPNGWAV
  ResourceFormatImporterSaver
  SceneCacheInterface
  SceneRPCInterface
  SceneReplicationInterface
  ShaderGraph
  ThemeContext
Node exposed: true
GodotPhysicsServer3D exposed: false
```

The exact list depends on the build (an editor build has more classes than an export template). The related breaking change, `ClassDB.can_instantiate()` and `class_name` scripts, is in [§16.2](#162-classdbcan_instantiate-and-global-class-names).

### 3.3 Small core additions

All of these are new in 4.8:

| API | What it does |
|---|---|
| `Vector2.inverse()` | `Vector2(1.0 / x, 1.0 / y)`. (`Vector3`, `Vector4` already had it; `Vector2` did not.) Division by zero gives `inf`, not an error. |
| `bool` `<=` and `>=` operators | `bool` already had `<` and `>`; now all four comparisons exist (`false < true`). Useful in generic sorting code. |
| `ResourceLoader.get_resource_type(path)` | The type of a resource file **without loading it** (reads the header or the import metadata). Empty string if the path is not a resource. |
| `OS.get_preferred_locales()` | The user's preferred locales in order (`["it_IT", "en_US"]`). Implemented on macOS, iOS and Windows; other platforms return the single OS locale. Use it to choose a translation that you actually have. |
| `TextServer.get_short_name()` | The short name of the text server (`advanced` for the default ICU / HarfBuzz / Graphite server, `dummy` for the no-op one); the full name, such as `"ICU / HarfBuzz / Graphite (Built-in)"`, is still accepted: the value that the `--text-driver` command-line option accepts. |
| `Shader.set_include_path(path)` | For shaders created from code (no `resource_path`): where relative `#include` paths are resolved from. |
| `HTTPRequest.keep_partial_download`, `append_to_download_file` | Resume large downloads: keep the partial file on failure, then send a `Range` header and append the `206 Partial Content` body. See [guide 12](12-networking-multiplayer-and-threads.md). |
| `@GlobalScope.PROPERTY_HINT_AUDIO_BUS` | Property hint: a `String`/`StringName` property is an audio bus name; the inspector shows a bus picker. Used by `audio/buses/gui_theme_bus` ([§6](#6-theme-sounds)). |

```gdscript
# file: core/small.gd
extends SceneTree


func _init() -> void:
	print(Vector2(2, 4).inverse(), " ", Vector2(0, 4).inverse())
	print(false <= true, " ", true >= true, " ", true <= false)
	var bools: Array[bool] = [true, false, true]
	bools.sort()
	print(bools)
	# Resource type without loading the file:
	var res := Resource.new()
	ResourceSaver.save(res, "user://thing.tres")
	print(ResourceLoader.get_resource_type("user://thing.tres"))
	print("'", ResourceLoader.get_resource_type("user://missing.tres"), "'")
	print(OS.get_preferred_locales().size() >= 1)
	print(TextServerManager.get_primary_interface().get_short_name())
	quit()
```

```console
$ godot --headless --no-header --path core --script small.gd
(0.5, 0.25) (inf, 0.25)
true true false
[false, true, true]
Resource
''
true
advanced
$ godot47 --headless --no-header --path core --script small.gd
SCRIPT ERROR: Parse Error: Cannot find member "inverse" in base "Vector2".
          at: GDScript::reload (res://small.gd:6)
SCRIPT ERROR: Parse Error: Function "inverse()" not found in base Vector2.
          at: GDScript::reload (res://small.gd:6)
SCRIPT ERROR: Parse Error: Cannot find member "inverse" in base "Vector2".
          at: GDScript::reload (res://small.gd:6)
SCRIPT ERROR: Parse Error: Function "inverse()" not found in base Vector2.
          at: GDScript::reload (res://small.gd:6)
SCRIPT ERROR: Parse Error: Invalid operands to operator <=, bool and bool.
          at: GDScript::reload (res://small.gd:7)
SCRIPT ERROR: Parse Error: Invalid operands to operator >=, bool and bool.
          at: GDScript::reload (res://small.gd:7)
SCRIPT ERROR: Parse Error: Invalid operands to operator <=, bool and bool.
          at: GDScript::reload (res://small.gd:7)
SCRIPT ERROR: Parse Error: Static function "get_resource_type()" not found in base "GDScriptNativeClass".
          at: GDScript::reload (res://small.gd:14)
SCRIPT ERROR: Parse Error: Static function "get_resource_type()" not found in base "GDScriptNativeClass".
          at: GDScript::reload (res://small.gd:15)
SCRIPT ERROR: Parse Error: Static function "get_preferred_locales()" not found in base "GDScriptNativeClass".
          at: GDScript::reload (res://small.gd:16)
ERROR: Failed to load script "res://small.gd" with error "Parse error".
   at: load (modules/gdscript/gdscript_resource_format.cpp:46)
```

The second run shows what happens when code written for 4.8 meets 4.7: a parse error for `inverse()` that stops the whole script. Keep that in mind when you write a plugin that must work in both versions ([§19](#19-migrating-from-47-to-48-step-by-step)).

`PROPERTY_HINT_AUDIO_BUS` in a `_get_property_list()` or `@export_custom`:

```gdscript
# file: core/bus_hint.gd
@tool
extends Node

## Shows a drop-down of the project's audio buses in the inspector.
@export_custom(PROPERTY_HINT_AUDIO_BUS, "") var bus: StringName = &"Master"


func _ready() -> void:
	var idx := AudioServer.get_bus_index(bus)
	print("bus %s has index %d" % [bus, idx])
```

```console
$ godot --headless --no-header --path core --check-only --script bus_hint.gd && echo parsed
parsed
$ godot47 --headless --no-header --path core --check-only --script bus_hint.gd
ERROR: Annotation "@export_custom" requires 2 arguments.
   at: export_custom_annotation (modules/gdscript/gdscript_parser.cpp:5021)
SCRIPT ERROR: Parse Error: Identifier "PROPERTY_HINT_AUDIO_BUS" not declared in the current scope.
          at: GDScript::reload (res://bus_hint.gd:6)
SCRIPT ERROR: Parse Error: Argument 1 of annotation "@export_custom" isn't a constant expression.
          at: GDScript::reload (res://bus_hint.gd:6)
ERROR: Failed to load script "res://bus_hint.gd" with error "Parse error".
   at: load (modules/gdscript/gdscript_resource_format.cpp:46)
```

### 3.4 Core behaviour changes and speed-ups

- **Removing many children is much faster, in one specific pattern.** The release notes measure 16 000 children: 3134 ms in 4.7, 14 ms in 4.8. The fix (PR #120942) speeds up removing the **last** child while the children list is read again between removals, for example a loop that calls `get_child(get_child_count() - 1)` and removes it. [Guide 02](02-nodes-scenes-and-scene-tree.md) measures this: about 7.3 s in 4.7.2 against 14 ms in 4.8 for 16 000 children. Other patterns did not change: freeing 16 000 plain `Node` children with `queue_free()` took about 15 ms on both versions in this guide's environment, and removing from the **front** while re-reading the list is still slow (quadratic) in 4.8. If you pool nodes to avoid removal storms, measure your own pattern in 4.8 before deciding.
- **Objects inside text resources use one property per line.** When a `.tscn`/`.tres` stores an inline `Object(...)` value, 4.8 writes each property on its own line. Diffs in version control become readable; old files still load.
- **LibGodot** (Godot as a library, since 4.6) now stops with a clear message instead of misbehaving when a second main thread tries to start it.
- **`ClassDB.can_instantiate()`** no longer considers global script classes: see [§16.2](#162-classdbcan_instantiate-and-global-class-names).

## 4. GDScript

The GDScript changes in 4.8 are small but visible every day: better warnings, nicer documentation comments, a cleaned-up inheritance rule. The language itself is covered in [guide 03](03-gdscript.md).

### 4.1 Strings used as comments: the standalone expression warning

Many people write block comments as bare strings, a habit from Python:

```gdscript
"""
This function does something.
"""
```

GDScript has no block comments, so this is a **string expression whose value is thrown away**. Godot 4.7 already warned about other useless expressions (`1 + 2` on its own line), but strings were silently accepted. **New in 4.8:** strings get the same `STANDALONE_EXPRESSION` warning ("Standalone expression (the line may have no effect)"), controlled by the project setting `debug/gdscript/warnings/standalone_expression` (Ignore / Warn / Error, default Warn).

Warnings appear in the script editor, not in a headless run. A trick to see them on the command line: raise them to *Error* in a test project, then check the script.

```ini
; file: gds/project.godot
config_version=5

[application]
config/name="G15 GDScript"

[debug]

gdscript/warnings/standalone_expression=2
gdscript/warnings/onready_with_cast=2
```

```gdscript
# file: gds/standalone.gd
extends Node


func _ready() -> void:
	"Single-line string used as a comment"
	"""
	Multi-line string used as a block comment.
	"""
	1 + 2
	print("ready")
```

```console
$ godot47 --headless --no-header --path gds --check-only --script standalone.gd
SCRIPT ERROR: Parse Error: Standalone expression (the line may have no effect). (Warning treated as error.)
          at: GDScript::reload (res://standalone.gd:10)
ERROR: Failed to load script "res://standalone.gd" with error "Parse error".
   at: load (modules/gdscript/gdscript_resource_format.cpp:46)
$ godot --headless --no-header --path gds --check-only --script standalone.gd
SCRIPT ERROR: Parse Error: Standalone expression (the line may have no effect). (Warning treated as error.)
          at: GDScript::reload (res://standalone.gd:6)
SCRIPT ERROR: Parse Error: Standalone expression (the line may have no effect). (Warning treated as error.)
          at: GDScript::reload (res://standalone.gd:7)
SCRIPT ERROR: Parse Error: Standalone expression (the line may have no effect). (Warning treated as error.)
          at: GDScript::reload (res://standalone.gd:10)
ERROR: Failed to load script "res://standalone.gd" with error "Parse error".
   at: load (modules/gdscript/gdscript_resource_format.cpp:50)
```

4.7 reports only `1 + 2` (line 10); 4.8 also reports the two strings (lines 6 and 7). After upgrading, a project that used strings as comments may show dozens of new warnings. They are harmless, but the fix is easy: use `#` comments, or `##` documentation comments before a declaration. If you really want the strings, set the warning to *Ignore* in **Project → Project Settings → Debug → GDScript** (enable *Advanced Settings*), or silence one line with `@warning_ignore("standalone_expression")`.

### 4.2 The `onready_with_cast` warning

**New in 4.8.** A very common pattern is

```gdscript
@onready var label := $Label as Label
```

`as` returns `null` silently when the node is not a `Label`, so a wrong scene shows up much later as "null instance" errors far from the cause. The new warning `ONREADY_WITH_CAST` (`debug/gdscript/warnings/onready_with_cast`, default Warn) suggests the safer form: a typed variable without `as`, which fails *immediately*, with a clear message, if the type is wrong.

```gdscript
# file: gds/onready.gd
extends Node

@onready var a = $Label as Label           # warning
@onready var b := $Label as Label          # warning
@onready var c: Label = $Label             # preferred: errors at once if wrong
@onready var d := get_node("Label") as Label  # no warning (only $ / % paths)
```

```console
$ godot --headless --no-header --path gds --check-only --script onready.gd
SCRIPT ERROR: Parse Error: "as" will silently return "null" if the type of "$Label" is wrong. Prefer assigning the node directly to an explicitly typed variable to get an error in such cases. (Warning treated as error.)
          at: GDScript::reload (res://onready.gd:5)
SCRIPT ERROR: Parse Error: "as" will silently return "null" if the type of "$Label" is wrong. Prefer assigning the node directly to an explicitly typed variable to get an error in such cases. (Warning treated as error.)
          at: GDScript::reload (res://onready.gd:4)
ERROR: Failed to load script "res://onready.gd" with error "Parse error".
   at: load (modules/gdscript/gdscript_resource_format.cpp:50)
```

The warning covers `$Path` and `%Unique` shorthands, not explicit `get_node()` calls.

### 4.3 Admonitions in documentation comments

GDScript documentation comments (`##`) build the in-editor help for your own classes (see [guide 03](03-gdscript.md)). **New in 4.8**, the help viewer renders four admonition tags as colored boxes, like the engine's own class reference: `[note]`, `[warning]`, `[tip]` and `[important]`.

```gdscript
# file: gds/lib/inventory.gd
class_name Inventory
extends RefCounted
## Stores items by name.
##
## [note]Item names are case-sensitive.[/note]
##
## [warning]Not thread-safe: use it from the main thread only.[/warning]
##
## [tip]Call [method add] once with a count instead of in a loop.[/tip]
##
## [important]Call [method clear] when a level ends.[/important]

var _items: Dictionary[String, int] = {}


## Adds [param count] copies of [param item].
func add(item: String, count: int = 1) -> void:
	_items[item] = _items.get(item, 0) + count


## Removes every item.
func clear() -> void:
	_items.clear()
```

Open the class in the editor with **Ctrl+click** on `Inventory`, or search it in **Help → Search Help** (F1), to see the boxes. The tags are stored as plain text, so the XML that `--doctool --gdscript-docs` produces (for publishing your documentation) is the same in 4.7 and 4.8; only the renderer changed:

```console
$ mkdir -p gds-docs && godot --headless --no-header --path gds --doctool ../gds-docs --gdscript-docs res://lib >/dev/null 2>&1; sed -n '3,11p' gds-docs/Inventory.xml
	<brief_description>
		Stores items by name.
	</brief_description>
	<description>
		[note]Item names are case-sensitive.[/note]
[warning]Not thread-safe: use it from the main thread only.[/warning]
[tip]Call [method add] once with a count instead of in a loop.[/tip]
[important]Call [method clear] when a level ends.[/important]
	</description>
```

Notice how paragraphs work: consecutive `##` lines are joined with spaces, and an empty `##` line starts a new line. Leave an empty `##` line between admonitions, as above, so that each one is its own block. Only the help viewer changed: 4.7 did not draw these tags as boxes.

### 4.4 Other GDScript changes

- **Errors and warnings are underlined at the exact location** (the column, not just the line) in the script editor. Colors: editor settings `text_editor/theme/highlighting/error_underline_color` and `warning_underline_color`; tooltips on hover: `text_editor/behavior/diagnostics/enable_tooltips` (all new in 4.8).
- **Breaking: a script can no longer inherit from its own inner class** (`extends Base` where `Base` is declared inside the same file). See [§16.1](#161-scripts-that-extend-their-own-inner-class).
- **Multi-pass shutdown**: when the engine exits, GDScript frees scripts in several passes, which removes most "leaked script instance" noise at exit with cyclic references between scripts.
- **Language server**: the never-implemented stub methods `codeLens`, `colorPresentation` and `foldingRange` were removed from `GDScriptTextDocument`. Only an external tool that called these stubs directly is affected.
- **Experimental symbol renaming**: in the script editor, right-click a symbol → *Rename Symbol (Experimental)*. The editor itself warns that the feature "can be unreliable, and in worst case, cause data loss", so commit first. It works through the *Find in Files* machinery (text search across the project with a preview), so check the preview: it does not understand types, and it can rename an unrelated symbol with the same name.

## 5. GUI controls

Every control in this section is covered in depth in [guide 09](09-ui-and-localization.md). Here each 4.8 addition gets a compact, runnable demonstration. GUI layout works in headless mode (fonts are loaded and measured; nothing is drawn), so the examples print sizes and positions. At the end, one scene renders all of it into a screenshot.

```ini
; file: gui/project.godot
config_version=5

[application]
config/name="G15 GUI"
```

### 5.1 Label and RichTextLabel: automatic font size

**New in 4.8.** Fitting text into a fixed box (a button, a speech bubble, a score panel in many languages) used to need a script that measured the text and changed the font size in a loop. Now `Label` and `RichTextLabel` do it themselves:

| Member | Default | Meaning |
|---|---|---|
| `resize_font_to_fit` | `false` | Pick the **largest** size between the two limits at which the text fits the control's size without being cut |
| `minimum_font_size` | `10` | Lower limit; also used for the control's minimum height (so containers do not squash it) |
| `maximum_font_size` | `60` | Upper limit (if smaller than the minimum, the minimum wins) |
| `get_rendered_font_size()` | | The size actually used (with the feature off: the theme font size) |

The label **grows** short text too, up to `maximum_font_size`: the feature is "fit", not only "shrink". If you want text that only shrinks, set `maximum_font_size` to your normal theme size.

```gdscript
# file: gui/autosize.gd
extends SceneTree


func _init() -> void:
	await process_frame
	for text: String in ["Hi", "Game Over", "A considerably longer headline", "Text that cannot fit at all, even at the minimum size"]:
		var label := Label.new()
		label.text = text
		label.resize_font_to_fit = true  # before setting the size! (see below)
		label.minimum_font_size = 12
		label.maximum_font_size = 40
		label.size = Vector2(240, 48)
		root.add_child(label)
		await process_frame
		print("%-55s -> %d px" % ['"' + text + '"', label.get_rendered_font_size()])
		label.queue_free()

	# Autowrap: the text may use several lines.
	var wrapped := Label.new()
	wrapped.text = "A considerably longer headline"
	wrapped.autowrap_mode = TextServer.AUTOWRAP_WORD_SMART
	wrapped.resize_font_to_fit = true
	wrapped.size = Vector2(240, 120)
	root.add_child(wrapped)
	await process_frame
	print("same text with autowrap in 240x120 -> %d px, %d lines" % [wrapped.get_rendered_font_size(), wrapped.get_line_count()])

	# RichTextLabel: [font_size] tags scale relative to the fitted size.
	var rtl := RichTextLabel.new()
	rtl.bbcode_enabled = true
	rtl.fit_content = false
	rtl.scroll_active = false
	rtl.text = "Score [font_size=32]9000[/font_size]"
	rtl.resize_font_to_fit = true
	rtl.size = Vector2(240, 48)
	root.add_child(rtl)
	await process_frame
	print("RichTextLabel -> %d px" % rtl.get_rendered_font_size())
	quit()
```

```console
$ godot --headless --no-header --path gui --script autosize.gd
"Hi"                                                    -> 34 px
"Game Over"                                             -> 34 px
"A considerably longer headline"                        -> 16 px
"Text that cannot fit at all, even at the minimum size" -> 12 px
same text with autowrap in 240x120 -> 31 px, 2 lines
RichTextLabel -> 17 px
```

**Order matters in code.** Without `resize_font_to_fit`, a label's minimum width is the width of its text at the theme size, and setting `size` to something smaller is silently clamped to that minimum. With `resize_font_to_fit` on, the minimum width drops to almost nothing. So enable the feature *before* setting the size (in a scene file this is not a problem, the editor stores the final size). Set it after, and the label keeps the wide size and the theme font size: this demo printed 16 px for every long text when the lines were in the other order.

The last label is cut even at 12 px: the minimum always wins, and the overrun is handled by `text_overrun_behavior` as usual (add an ellipsis there). With `RichTextLabel`, a `[font_size=N]` tag is **relative**: N is scaled by the ratio between the fitted size and the theme size (the class reference's example: theme 16, `[font_size=24]`, fitted 32 → 48 px). Fitting runs again whenever the text, the size or the theme changes, so it is not free: avoid it on a label whose text changes every frame (a timer with milliseconds); there, a fixed size with a monospaced font is cheaper.

### 5.2 SpinBox: `format` replaces `prefix` and `suffix`

**New in 4.8.** `SpinBox.format` is a `%`-style format string (the same rules as GDScript's `%` operator) applied to the value. It replaces `prefix` and `suffix`, which are now **deprecated** (they still work, and are used only when `format` is empty). One string can put the unit anywhere, control decimals, and be translated as a whole, including **plurals** with `plural_format`:

| Member | Default | Meaning |
|---|---|---|
| `format` | `""` | For example `"%d ms"`, `"%0.2f%%"`, `"x%d"`; empty = plain number |
| `plural_format` | `""` | Plural form, chosen through `tr_n()` with the value as the count (needs `format` too; if one uses `%s` the other must as well) |
| `format_auto_translate_mode` | `AUTO_TRANSLATE_MODE_DISABLED` | Whether `format` / `plural_format` go through the translation system. **Disabled by default**, and `plural_format` is used only when it is enabled |

An invalid format shows `<Invalid>` in the box, and the editor shows a configuration warning on the node.

```gdscript
# file: gui/spinbox.gd
extends SceneTree


func show(sb: SpinBox) -> void:
	await process_frame
	print("format %-10s value %-5s -> %s" % ['"%s"' % sb.format, sb.value, sb.get_line_edit().text])


func _init() -> void:
	var sb := SpinBox.new()
	sb.step = 0.01
	sb.value = 42.5
	root.add_child(sb)
	for f: String in ["", "%d ms", "%0.2f%%", "x%.1f", "(%s)", "%d %d"]:
		sb.format = f
		await show(sb)

	# Plurals: "1 life", "3 lives".
	sb.step = 1
	sb.format = "%d life"
	sb.plural_format = "%d lives"
	print("translation disabled (the default):")
	for v: int in [1, 3]:
		sb.value = v
		await show(sb)
	print("translation enabled:")
	sb.format_auto_translate_mode = Node.AUTO_TRANSLATE_MODE_ALWAYS
	for v: int in [1, 3]:
		sb.value = v
		await show(sb)

	# The deprecated way, still working when format is empty:
	sb.format = ""
	sb.suffix = "px"
	await show(sb)
	quit()
```

```console
$ godot --headless --no-header --path gui --script spinbox.gd
format ""         value 42.5  -> 42.5
format "%d ms"    value 42.5  -> 42 ms
format "%0.2f%%"  value 42.5  -> 42.50%
format "x%.1f"    value 42.5  -> x42.5
format "(%s)"     value 42.5  -> (42.5)
format "%d %d"    value 42.5  -> <Invalid>
translation disabled (the default):
format "%d life"  value 1.0   -> 1 life
format "%d life"  value 3.0   -> 3 life
translation enabled:
format "%d life"  value 1.0   -> 1 life
format "%d life"  value 3.0   -> 3 lives
format ""         value 3.0   -> 3 px
```

`"%d %d"` needs two values and gets one: `<Invalid>`. Translation of `plural_format` uses the translation catalog of the project: with a `.po` file that has a plural entry for `"%d life"`, the correct form for each language is chosen (Polish has three forms, Japanese one). Localization is covered in [guide 09](09-ui-and-localization.md).

To migrate: `prefix = "$"` becomes `format = "$%s"`; `suffix = "kg"` becomes `format = "%s kg"`. Use `%s` to keep the SpinBox's own number formatting (it respects `step`: `42.5` with step `0.01` prints `42.5`), or `%0.2f` to force decimals.

### 5.3 TabBar and TabContainer: tab sizing modes

**New in 4.8:** `TabBar.tab_sizing` and `TabContainer.tab_sizing` (enum `TabBar.SizingMode`):

| Constant | Value | Tab widths |
|---|---|---|
| `TAB_SIZING_FIT_CONTENT` | 0 | Each tab fits its own title (the old behaviour, still the default) |
| `TAB_SIZING_UNIFORM` | 1 | Every tab as wide as the widest one |
| `TAB_SIZING_JUSTIFY` | 2 | Content width, then all tabs grow proportionally to fill the bar |
| `TAB_SIZING_EXPAND` | 3 | All tabs equal and filling the bar; falls back to fit-content when there is not enough room |

```gdscript
# file: gui/tabs.gd
extends SceneTree


func _init() -> void:
	await process_frame
	var names := ["FIT_CONTENT", "UNIFORM", "JUSTIFY", "EXPAND"]
	for mode: int in range(TabBar.TAB_SIZING_MAX):
		var bar := TabBar.new()
		bar.size = Vector2(600, 32)
		bar.tab_sizing = mode
		for title: String in ["Map", "Inventory", "Quests"]:
			bar.add_tab(title)
		root.add_child(bar)
		await process_frame
		var widths: Array[int] = []
		for i in bar.tab_count:
			widths.append(int(bar.get_tab_rect(i).size.x))
		print("%-12s %s" % [names[mode], widths])
	quit()
```

```console
$ godot --headless --no-header --path gui --script tabs.gd
FIT_CONTENT  [54, 95, 74]
UNIFORM      [95, 95, 95]
JUSTIFY      [146, 255, 199]
EXPAND       [200, 200, 200]
```

On a 600 px bar: *fit content* leaves space on the right; *uniform* makes all tabs 95 px (the width of "Inventory"); *justify* keeps the proportions and fills the bar; *expand* gives each tab exactly a third.

### 5.4 BoxContainer.reverse_sort, SIZE_MAXIMIZE, BaseButton.press()

**`BoxContainer.reverse_sort`** (new in 4.8, default `false`) lays out the children in reverse order, without changing the order in the tree. Typical uses: a right-to-left toolbar, a chat log that grows upwards, swapping "OK / Cancel" order per platform while keeping the focus order of the tree.

**`Control.SIZE_MAXIMIZE`** (new size flag, value 16) asks the parent container to use the control's `custom_maximum_size` (a property added in 4.7) when computing the layout: the container's minimum size includes that maximum, and the flagged control gets priority to reach it. Combine it with `SIZE_EXPAND_FILL` for "grow up to N pixels". It does not guarantee the maximum is reached.

**`BaseButton.press()`** (new in 4.8) presses the button *as if the user did it*: it calls `_pressed()` / `_toggled()` and emits `pressed` / `toggled` according to `toggle_mode`, and does nothing if the button is `disabled`. It does not grab focus or play the pressed animation. Compare with the older ways:

| Code | Toggles state | Emits `pressed` | Respects `disabled` |
|---|---|---|---|
| `button.press()` (4.8) | yes, in toggle mode | yes | yes |
| `button.pressed.emit()` | no | yes | **no** |
| `button.button_pressed = true` | yes (toggle mode) | no (emits `toggled` only) | no |
| `button.set_pressed_no_signal(true)` | yes | no | no |

```gdscript
# file: gui/buttons.gd
extends SceneTree


func _init() -> void:
	var box := HBoxContainer.new()
	box.size = Vector2(300, 40)
	root.add_child(box)
	for title: String in ["One", "Two", "Three"]:
		var b := Button.new()
		b.text = title
		b.name = title
		box.add_child(b)
	await process_frame
	print("normal:   ", _xs(box))
	box.reverse_sort = true
	await process_frame
	print("reversed: ", _xs(box), "  (tree order unchanged: ", box.get_child(0).name, " is still child 0)")

	var ok := Button.new()
	ok.pressed.connect(func() -> void: print("  pressed"))
	ok.toggled.connect(func(on: bool) -> void: print("  toggled ", on))
	root.add_child(ok)
	print("press() on a normal button:")
	ok.press()
	ok.toggle_mode = true
	print("press() twice in toggle mode:")
	ok.press()
	ok.press()
	ok.disabled = true
	print("press() on a disabled button:")
	ok.press()
	print("pressed.emit() on a disabled button:")
	ok.pressed.emit()
	quit()


func _xs(box: BoxContainer) -> Dictionary:
	var out := {}
	for c: Control in box.get_children():
		out[c.name] = c.position.x
	return out
```

```console
$ godot --headless --no-header --path gui --script buttons.gd
normal:   { &"One": 0.0, &"Two": 44.0, &"Three": 88.0 }
reversed: { &"One": 101.0, &"Two": 57.0, &"Three": 0.0 }  (tree order unchanged: One is still child 0)
press() on a normal button:
  pressed
press() twice in toggle mode:
  toggled true
  pressed
  toggled false
  pressed
press() on a disabled button:
pressed.emit() on a disabled button:
  pressed
```

`press()` is what you want for keyboard shortcuts, gamepad "confirm" buttons, automated UI tests, and tutorials that click a button for the player: it goes through the same path as a real click, so a disabled button stays disabled.

### 5.5 More GUI additions

| Addition | What it does |
|---|---|
| `BaseButton` theme constant `click_margin` | Extra margin (px) around a button that still counts as a click: bigger touch targets without bigger visuals |
| `Tree` theme constant `scroll_max_sticky_items` (and editor setting `interface/editor/appearance/max_sticky_tree_items`) | Parent items "stick" to the top of the tree while you scroll through their children, like sticky headers in a code editor; `0` disables it |
| `PopupMenu.set_item_indeterminate()`, `is_item_indeterminate()`, theme icons `indeterminate`, `indeterminate_disabled`; `NativeMenu.set_item_indeterminate()`; `MenuButton` property `popup/item_N/indeterminate` | A third state for check items ("some selected"), drawn as a dash. No automatic behaviour: you set it |
| `FileDialog.drive_selector_enabled`, `filters_enabled`, `navigation_buttons_enabled` (+ `CUSTOMIZATION_*` constants) | Hide parts of the built-in file dialog. `FileDialog.title` is no longer documented on `FileDialog`/`AcceptDialog`/`ConfirmationDialog`: it is the inherited `Window.title` (nothing changes for scripts) |
| `ScrollContainer` constants `SCROLL_HINT_MODE_TOP_AND_BOTTOM`, `LEFT_AND_RIGHT`, `TOP`, `BOTTOM`, `LEFT`, `RIGHT` for `scroll_hint_mode`; theme `scrollbar_margin_*` | More choices for the "there is more content" shadow (4.7 had DISABLED, ALL, TOP_AND_LEFT, BOTTOM_AND_RIGHT), and margins around the scroll bars |
| `ItemList` theme items `disabled`, `disabled_hovered`, `font_disabled_color`, `font_disabled_hovered_color`, `scrollbar_*` | Styling for disabled items |
| `FoldableContainer.get_title_bar_control()`, `get_title_bar_control_count()`; theme `icon_max_width` | Read back the controls added with `add_title_bar_control()` |
| `Slider` theme `grabber_max_size`, `tick_max_size`; `ScrollBar` `icon_max_size`; `SpinBox`/`FoldableContainer` `icon_max_width` | Limit icon sizes for high-DPI themes |
| `TextEdit.selection_handle_enabled` | Touch selection handles (drag to extend the selection) |
| `Window.set_ime_rect()`, `DisplayServer.window_set_ime_rect()` | Tell the OS where the text cursor area is, so the input-method candidate window appears next to it |
| `Window.fullscreen_shortcut_enabled` | See [§11.4](#114-the-built-in-fullscreen-toggle) |
| `gui/common/auto_focus_strategy` = *Balloon* | See [§5.6](#56-focus-strategy-balloon) |
| `gui/fonts/compatibility/msdf_legacy_scaling` (default `false`) | Compatibility switch for the scaling of MSDF fonts, which changed in 4.8; turn it on if MSDF text in an existing UI changed size after the upgrade |
| AccessKit screen readers on Android and iOS | Screen-reader support, added on desktop in 4.5, now also on mobile |

### 5.6 Focus strategy "Balloon"

Keyboard and gamepad navigation moves focus to "the next control" in a direction. When no neighbor is set explicitly (`focus_neighbor_left` and so on), Godot has to guess. **New in 4.8**, the project setting `gui/common/auto_focus_strategy` chooses the guessing algorithm:

| Value | Name | How it picks the next control |
|---|---|---|
| 0 | *Legacy* | The 4.7 algorithm, based on the distance between the nearest points of the two controls. It can pick a near control that is mostly off the row (or column) |
| 1 | *Balloon* | The new algorithm: it searches outwards from the focused control in the pressed direction, like a balloon inflating, and favors controls that line up with it. Irregular layouts feel more natural |

The default value of the setting is *Legacy* (0), so **existing projects keep the old behaviour**; the Project Manager writes `gui/common/auto_focus_strategy=1` into the `project.godot` of **new** projects. See [§17](#17-changed-defaults-new-projects-vs-existing-projects) for all changed defaults, and [guide 09](09-ui-and-localization.md) for focus navigation in general.

The difference is easiest to see on an irregular layout. This test moves focus to the right from a button with two candidates: a big panel slightly lower, and a small button far to the right on the same row.

```gdscript
# file: gui/focus.gd
extends SceneTree


func _init() -> void:
	# Focus neighbors are searched among Controls, so use a Control parent
	# (the root Window is not a Control).
	var panel := Control.new()
	panel.size = Vector2(800, 600)
	root.add_child(panel)
	var start := _button(panel, "Start", Rect2(0, 100, 100, 40))
	_button(panel, "Low", Rect2(200, 260, 110, 170))  # nearer, but below the row
	_button(panel, "Row", Rect2(300, 130, 70, 60))    # farther, overlaps the row
	await process_frame
	start.grab_focus()
	print("project setting: ", ProjectSettings.get_setting("gui/common/auto_focus_strategy"))
	# The setting is read at each search, so we can compare both here.
	for strategy: int in [0, 1]:
		ProjectSettings.set_setting("gui/common/auto_focus_strategy", strategy)
		var next := start.find_valid_focus_neighbor(SIDE_RIGHT)
		print("strategy %d (%s): right of Start is %s" % [strategy, ["Legacy", "Balloon"][strategy], next.name])
	quit()


func _button(parent: Control, title: String, rect: Rect2) -> Button:
	var b := Button.new()
	b.name = title
	b.text = title
	b.position = rect.position
	b.size = rect.size
	parent.add_child(b)
	return b
```

```console
$ godot --headless --no-header --path gui --script focus.gd
project setting: 0
strategy 0 (Legacy): right of Start is Low
strategy 1 (Balloon): right of Start is Row
```

*Legacy* picks `Low`, whose edge is nearer even though it is mostly below the row; *Balloon* picks `Row`, the control a player expects when pressing "right". In a real project, set the value once in `project.godot` (`[gui]` section, `common/auto_focus_strategy=1`) or in **Project Settings → GUI → Common → Auto Focus Strategy**, and test your menus with a gamepad after changing it.

### 5.7 All of it on screen

A scene that shows the GUI features of this section, rendered with the Compatibility renderer and saved as a PNG. Run without `--headless`: it opens a window for a moment.

```gdscript
# file: gui/showcase.gd
extends SceneTree


func _init() -> void:
	var bg := ColorRect.new()
	bg.color = Color(0.13, 0.14, 0.17)
	bg.size = Vector2(760, 420)
	root.add_child(bg)
	# Auto-sized labels, all in 230x50 boxes.
	var y := 10.0
	for text: String in ["Hi", "Game Over", "A considerably longer headline"]:
		var frame := Panel.new()
		frame.position = Vector2(10, y)
		frame.size = Vector2(230, 50)
		root.add_child(frame)
		var label := Label.new()
		label.text = text
		label.resize_font_to_fit = true
		label.size = frame.size
		label.horizontal_alignment = HORIZONTAL_ALIGNMENT_CENTER
		label.vertical_alignment = VERTICAL_ALIGNMENT_CENTER
		frame.add_child(label)
		y += 60.0
	# Tab sizing modes.
	y = 10.0
	for mode: int in range(TabBar.TAB_SIZING_MAX):
		var bar := TabBar.new()
		bar.position = Vector2(260, y)
		bar.size = Vector2(480, 32)
		bar.tab_sizing = mode
		for title: String in ["Map", "Inventory", "Quests"]:
			bar.add_tab(title)
		root.add_child(bar)
		y += 45.0
	# SpinBox formats.
	var x := 10.0
	for f: String in ["%d ms", "%0.1f%%", "%d lives"]:
		var sb := SpinBox.new()
		sb.position = Vector2(x, 220)
		sb.custom_minimum_size = Vector2(140, 0)
		sb.step = 0.1 if "%%" in f else 1.0
		sb.value = 3
		sb.format = f
		root.add_child(sb)
		x += 160.0
	# Reversed box.
	var box := HBoxContainer.new()
	box.position = Vector2(10, 280)
	box.reverse_sort = true
	for title: String in ["1st child", "2nd child", "3rd child"]:
		var b := Button.new()
		b.text = title
		box.add_child(b)
	root.add_child(box)
	# A popup-style check list with an indeterminate item.
	var cb := CheckBox.new()
	cb.text = "click_margin = 12 (invisible, but clickable)"
	cb.add_theme_constant_override(&"click_margin", 12)
	cb.position = Vector2(10, 340)
	root.add_child(cb)
	for i in 5:
		await process_frame
	await RenderingServer.frame_post_draw
	root.get_texture().get_image().save_png("res://showcase.png")
	print("saved showcase.png")
	quit()
```

```console
$ godot --no-header --rendering-driver opengl3 --resolution 760x420 --path gui --script showcase.gd
WARNING: Could not set V-Sync mode, as changing V-Sync mode is not supported by the graphics driver.
     at: set_use_vsync (platform/linuxbsd/x11/gl_manager_x11.cpp:372)
saved showcase.png
```

![GUI features of Godot 4.8: auto-sized labels, tab sizing modes, SpinBox formats and a reversed HBoxContainer](images/15-gui-showcase.png)

Left column: three labels in identical boxes; each picked its own font size. Right: the four tab sizing modes (fit content, uniform, justify, expand). Below: `SpinBox.format` values, and an `HBoxContainer` with `reverse_sort` drawing its children right to left.

## 6. Theme sounds

**New in 4.8.** A `Theme` can hold **sounds**, next to colors, constants, fonts, font sizes, icons and styleboxes. Controls play them on their own: a click when a button is pressed, a tick when focus moves, a buzz when a disabled button is pressed. Before 4.8 every project wrote this glue code itself (connect every button's `pressed` and `focus_entered` signal to an `AudioStreamPlayer`).

The pieces:

| API | Meaning |
|---|---|
| `Theme.DATA_TYPE_SOUND` | The new theme data type (value 6) |
| `Theme.set_sound(name, theme_type, stream)`, `get_sound()`, `has_sound()`, `clear_sound()`, `rename_sound()`, `get_sound_list(theme_type)`, `get_sound_type_list()` | Same pattern as the other item types |
| `Control.add_theme_sound_override(name, stream)`, `remove_theme_sound_override()`, `has_theme_sound_override()` | Per-control override (also on `Window`) |
| `Control.get_theme_sound(name, theme_type = &"")`, `has_theme_sound()` | Look the sound up through the theme chain, like `get_theme_color()` |
| `Control.play_theme_sound(stream)` | Play a sound non-positionally on the GUI bus. For your own custom controls |
| `ThemeDB.fallback_sound` | Used when no theme defines a sound (default: none) |
| Project setting `audio/buses/gui_theme_bus` | Audio bus for all theme sounds (default `Master`; the inspector shows a bus picker thanks to `PROPERTY_HINT_AUDIO_BUS`) |

The value of a sound item is any `AudioStream`: an `AudioStreamWAV` or Ogg file, or an `AudioStreamRandomizer` that varies pitch and volume so that repeated clicks do not sound mechanical.

Sound items by control (all new in 4.8):

| Control | Sound items |
|---|---|
| `BaseButton` (so `Button`, `CheckBox`, `CheckButton`, `OptionButton`, `MenuButton`, `TextureButton`…) | `hover_sound` (mouse only), `pressed_sound` (any input), `pressed_disabled_sound`, `focus_sound` (keyboard/gamepad focus only, not mouse or touch) |
| `LineEdit`, `TextEdit` | `text_changed_sound`, `text_change_rejected_sound`, `caret_moved_sound`, `caret_move_rejected_sound`, `focus_sound`; `LineEdit` also `text_submitted_sound` |
| `Slider` | `value_changed_sound`, `value_change_rejected_sound`, `drag_started_sound`, `drag_ended_sound`, `focus_sound` |
| `ScrollBar` | `value_changed_sound`, `value_change_rejected_sound`, `drag_started_sound`, `drag_ended_sound` |
| `SpinBox` | `pressed_sound`, `pressed_disabled_sound`, `focus_sound` |
| `TabBar`, `TabContainer` | `hover_sound`, `pressed_sound`, `pressed_disabled_sound`, `focus_sound`, `drag_started_sound`, `drag_ended_sound` |
| `ItemList` | `item_hovered_sound`, `item_selected_sound`, `item_selected_disabled_sound`, `focus_sound` |
| `Tree` | `item_hovered_sound`, `item_selected_sound`, `focus_sound` |
| `PopupMenu` | `item_hovered_sound`, `item_activated_sound`, `item_activated_disabled_sound` |
| `FoldableContainer` | `folded_sound`, `expanded_sound`, `focus_sound` |

The default theme has **no** sounds and `ThemeDB.fallback_sound` is empty, so existing projects stay silent after the upgrade.

The example builds a theme in code, saves it, and looks sounds up the way a control does. To make the lookups visible, the "sounds" are tiny `AudioStream` subclasses with a name (in a real project they are imported `.wav`/`.ogg` files):

```gdscript
# file: gui/named_sound.gd
class_name NamedSound
extends AudioStream
## A silent stream with a name, to show which sound a control would play.

@export var label: String = ""


static func named(text: String) -> NamedSound:
	var s := NamedSound.new()
	s.label = text
	return s


func _instantiate_playback() -> AudioStreamPlayback:
	return AudioStreamWAV.new().instantiate_playback()
```

```gdscript
# file: gui/theme_sounds.gd
extends SceneTree


func _init() -> void:
	var theme := Theme.new()
	theme.set_sound(&"pressed_sound", &"Button", NamedSound.named("click.wav"))
	theme.set_sound(&"focus_sound", &"Button", NamedSound.named("tick.wav"))
	theme.set_sound(&"pressed_disabled_sound", &"Button", NamedSound.named("buzz.wav"))
	print("types with sounds: ", theme.get_sound_type_list())
	print("Button sounds:     ", theme.get_sound_list("Button"))
	ResourceSaver.save(theme, "res://ui_theme.tres")

	var panel := Control.new()
	panel.theme = theme
	var ok := Button.new()
	var cancel := Button.new()
	panel.add_child(ok)
	panel.add_child(cancel)
	var check := CheckBox.new()  # type variation of Button: inherits its sounds
	panel.add_child(check)
	root.add_child.call_deferred(panel)
	await process_frame

	print("ok     pressed: ", _name(ok.get_theme_sound(&"pressed_sound")))
	print("check  pressed: ", _name(check.get_theme_sound(&"pressed_sound")))
	print("ok     hover:   ", _name(ok.get_theme_sound(&"hover_sound")))
	cancel.add_theme_sound_override(&"pressed_sound", NamedSound.named("cancel.wav"))
	print("cancel pressed: ", _name(cancel.get_theme_sound(&"pressed_sound")), " (override)")
	print("GUI bus: ", ProjectSettings.get_setting("audio/buses/gui_theme_bus"))
	print("fallback: ", ThemeDB.fallback_sound)
	quit()


func _name(s: AudioStream) -> String:
	return (s as NamedSound).label if s is NamedSound else "(none)"
```

```console
$ (godot --headless --path gui --import; true) >/dev/null 2>&1
$ godot --headless --no-header --path gui --script theme_sounds.gd
types with sounds: ["Button"]
Button sounds:     ["pressed_sound", "focus_sound", "pressed_disabled_sound"]
ok     pressed: click.wav
check  pressed: click.wav
ok     hover:   (none)
cancel pressed: cancel.wav (override)
GUI bus: Master
fallback: <Object#null>
$ grep -A4 '^\[resource\]' gui/ui_theme.tres
[resource]
Button/sounds/focus_sound = SubResource("<any>")
Button/sounds/pressed_disabled_sound = SubResource("<any>")
Button/sounds/pressed_sound = SubResource("<any>")
```

> **Why `(godot ... --import; true)`?** Godot 4.8.0's headless editor sometimes crashes while it shuts down after `--import` has finished its work: it prints `ERROR: Parameter "singleton" is null.` (from `is_cmdline_mode`) and then the shell reports `Aborted (core dumped)`. The imported files and the class cache are complete by then. So the commands in this guide run the import in a subshell that ignores its exit status. In your own scripts and CI jobs, check the result (for example that `.godot/imported/` or `.godot/global_script_class_cache.cfg` exists) instead of the exit code; [guide 14](14-export-debugging-performance-and-testing.md) shows this in a CI pipeline.

In the `.tres` file, sounds use the key `Type/sounds/name`, like `Type/colors/name` for colors. The `CheckBox` found the `Button` sounds because its theme type falls back to `Button`, exactly like its colors and styleboxes.

The class name `NamedSound` is a global class, registered in `.godot/global_script_class_cache.cfg`; that is why the example first runs `--import`, which scans the project the way the editor does. Sounds were not *played* here because a headless run has no audio output. In a game, the control calls `play_theme_sound()` itself at the right moment. Your own custom controls can do the same:

```gdscript
# file: gui/stepper.gd
class_name Stepper
extends Control
## A custom control that plays theme sounds like the built-in ones.

signal stepped(value: int)

var value: int = 0


func step(delta: int) -> void:
	value += delta
	play_theme_sound(get_theme_sound(&"value_changed_sound", &"Slider"))
	stepped.emit(value)
```

`get_theme_sound(name, &"Slider")` reuses the `Slider` sound of the theme, so one theme setting covers both. Tips:

- Put the GUI sounds on their own bus (`audio/buses/gui_theme_bus = "UI"`), so that a "UI volume" slider in your options menu works and a pause-menu low-pass filter on the music bus does not muffle the clicks.
- Use `AudioStreamRandomizer` with a small `random_pitch` for `hover_sound`/`focus_sound`, which play very often.
- `focus_sound` does **not** play for mouse or touch focus, only keyboard and gamepad navigation. That is deliberate: mouse users hear `hover_sound` instead.

The theme editor (the *Theme* bottom panel, shown when a `Theme` resource is being edited) handles the new item type too. See [guide 09](09-ui-and-localization.md) for themes and [guide 10](10-animation-and-audio.md) for buses.

## 7. Physics

Physics in depth is in [guide 06](06-physics.md). Two additions of 4.8 matter for most games.

### 7.1 Non-allocating space queries

The classic query methods of `PhysicsDirectSpaceState2D/3D` (`intersect_ray()`, `intersect_point()`, `intersect_shape()`, `cast_motion()`, `collide_shape()`, `get_rest_info()`) return a new `Dictionary` (or an `Array` of dictionaries) **on every call**. Allocating and filling a dictionary with string keys is slow compared with the query itself, and AI code that casts hundreds of rays per frame (line of sight, ground probes, avoidance whiskers) pays it every time.

**New in 4.8**, each method has an `_into` twin that writes into a **result object you allocate once and reuse**. The release notes measure up to 10× faster queries. The old methods remain and are not deprecated.

| Classic (allocates) | 4.8 non-allocating | Result class (2D / 3D) | What the result holds |
|---|---|---|---|
| `intersect_ray(params) -> Dictionary` | `intersect_ray_into(params, result) -> bool` | `PhysicsIntersectRayResult2D/3D` | `position`, `normal`, `collider`, `collider_id`, `collider_rid`, `collider_shape`, 3D: `collider_face_index` |
| `intersect_point(params, max) -> Array[Dictionary]` | `intersect_point_into(params, result) -> bool` | `PhysicsIntersectPointResult2D/3D` | `max_intersections` (set it), `get_intersection_count()`, `get_collider(i)`, `get_collider_id(i)`, `get_collider_rid(i)`, `get_collider_shape(i)` |
| `intersect_shape(params, max) -> Array[Dictionary]` | `intersect_shape_into(params, result) -> bool` | `PhysicsIntersectShapeResult2D/3D` | same as the point result (`max_intersections` default 32) |
| `cast_motion(params) -> PackedFloat32Array` | `cast_motion_into(params, result) -> bool` | `PhysicsCastMotionResult2D/3D` | `safe_fraction`, `unsafe_fraction` |
| `collide_shape(params, max) -> Array` | `collide_shape_into(params, result) -> bool` | `PhysicsCollideShapeResult2D/3D` | `max_collisions`, `get_collision_count()`, `get_point_on_queried_shape(i)`, `get_point_on_colliding_shape(i)` |
| `get_rest_info(params) -> Dictionary` | `get_rest_info_into(params, result) -> bool` | `PhysicsGetRestInfoResult2D/3D` | `point`, `normal`, `collider_id`, `collider_rid`, `collider_shape`, `collider_velocity` |

The `bool` return value says whether anything was hit. **On a miss the result object is not cleared**: it still holds the previous hit. Always check the return value before reading the result.

```ini
; file: physics/project.godot
config_version=5

[application]
config/name="G15 Physics"

[physics]

3d/physics_engine="Jolt Physics"
```

```gdscript
# file: physics/queries.gd
extends SceneTree


func _init() -> void:
	await process_frame
	var floor_body := _static_box("Floor", Vector3(10, 1, 10), Vector3.ZERO)
	_static_box("Crate", Vector3(1, 1, 1), Vector3(3, 1, 0))
	await physics_frame
	await physics_frame
	var space := root.world_3d.direct_space_state

	# 1. A ray, both ways.
	var ray := PhysicsRayQueryParameters3D.create(Vector3(3, 10, 0), Vector3(3, -10, 0))
	print("intersect_ray():      ", space.intersect_ray(ray))
	var hit := PhysicsIntersectRayResult3D.new()  # allocate once, reuse
	if space.intersect_ray_into(ray, hit):
		print("intersect_ray_into(): ", hit.collider.name, " at ", hit.position, " normal ", hit.normal)

	# 2. A miss does not clear the result object.
	var miss := PhysicsRayQueryParameters3D.create(Vector3(50, 10, 0), Vector3(50, -10, 0))
	var found := space.intersect_ray_into(miss, hit)
	print("miss returned ", found, ", but hit.collider is still ", hit.collider.name)

	# 3. A shape query that reports several colliders.
	var shape := PhysicsShapeQueryParameters3D.new()
	var sphere := SphereShape3D.new()
	sphere.radius = 1.0
	shape.shape = sphere
	shape.transform.origin = Vector3(2.5, 1, 0)
	var overlaps := PhysicsIntersectShapeResult3D.new()
	overlaps.max_intersections = 8
	if space.intersect_shape_into(shape, overlaps):
		for i in overlaps.get_intersection_count():
			print("sphere overlaps ", overlaps.get_collider(i).name)

	# 4. Sweep the sphere down from y = 6: how far can it move?
	shape.transform.origin = Vector3(3, 6, 0)
	shape.motion = Vector3(0, -6, 0)
	var cast := PhysicsCastMotionResult3D.new()
	if space.cast_motion_into(shape, cast):
		print("cast: safe %.3f, unsafe %.3f -> stops at y = %.2f" % [cast.safe_fraction, cast.unsafe_fraction, 6.0 - 6.0 * cast.safe_fraction])

	# 5. The point of it: 100 000 rays, dictionary vs reused result.
	var t0 := Time.get_ticks_usec()
	for i in 100_000:
		space.intersect_ray(ray)
	var t1 := Time.get_ticks_usec()
	for i in 100_000:
		space.intersect_ray_into(ray, hit)
	var t2 := Time.get_ticks_usec()
	print("100k rays: dictionary %d ms, _into %d ms (%.1fx faster)" % [(t1 - t0) / 1000, (t2 - t1) / 1000, float(t1 - t0) / (t2 - t1)])
	floor_body.queue_free()
	quit()


func _static_box(node_name: String, size: Vector3, pos: Vector3) -> StaticBody3D:
	var body := StaticBody3D.new()
	body.name = node_name
	var cs := CollisionShape3D.new()
	var box := BoxShape3D.new()
	box.size = size
	cs.shape = box
	body.add_child(cs)
	body.position = pos
	root.add_child(body)
	return body
```

```console
$ godot --headless --no-header --path physics --script queries.gd
intersect_ray():      { "position": (3.0, 1.5, 0.0), "normal": (0.0, 1.0, 0.0), "face_index": -1, "collider_id": <any>, "collider": Crate:<StaticBody3D#<any>>, "shape": 0, "rid": RID(<any>) }
intersect_ray_into(): Crate at (3.0, 1.5, 0.0) normal (0.0, 1.0, 0.0)
miss returned false, but hit.collider is still Crate
sphere overlaps Crate
sphere overlaps Floor
cast: safe 0.583, unsafe 0.583 -> stops at y = 2.50
100k rays: dictionary <any> ms, _into <any> ms (<any>x faster)
```

The timing line changes from run to run and from machine to machine (it was between 4× and 7× in a few runs here, for a cheap ray against two boxes; the gain grows with the number of results, because each result is a dictionary). The pattern for game code: keep one result object per node (or per thread) in a member variable, and reuse it.

```gdscript
# file: physics/line_of_sight.gd
class_name LineOfSight
extends Node3D
## Checks whether targets are visible, without allocating per query.

var _params := PhysicsRayQueryParameters3D.new()
var _hit := PhysicsIntersectRayResult3D.new()


func can_see(target: Node3D) -> bool:
	_params.from = global_position
	_params.to = target.global_position
	_params.exclude = []
	if not get_world_3d().direct_space_state.intersect_ray_into(_params, _hit):
		return true  # nothing in between
	return _hit.collider == target
```

```console
$ godot --headless --no-header --path physics --check-only --script line_of_sight.gd && echo ok
ok
```

### 7.2 Velocity of a point on a rigid body

**New in 4.8:** `RigidBody2D/3D.get_velocity_at_position(global_point)` and `get_velocity_at_local_position(offset)`. A rotating body's points move at different speeds: the velocity of a point is `linear_velocity + angular_velocity × r`, where `r` is the vector from the center of mass to the point. You need it for wheel slip, for the speed of the tip of a swinging sword (damage proportional to speed), for sparks flying off a spinning saw, and for sound volume of impacts.

Note the argument of `get_velocity_at_local_position()`: an **offset from the body's origin, in global orientation** (the same convention as `apply_impulse(impulse, position)`), not a point in the body's local, rotated space.

```gdscript
# file: physics/point_velocity.gd
extends SceneTree


func _init() -> void:
	await process_frame
	var wheel := RigidBody3D.new()
	wheel.gravity_scale = 0.0
	wheel.angular_damp_mode = RigidBody3D.DAMP_MODE_REPLACE
	wheel.linear_damp_mode = RigidBody3D.DAMP_MODE_REPLACE
	var cs := CollisionShape3D.new()
	cs.shape = SphereShape3D.new()
	wheel.add_child(cs)
	wheel.position = Vector3(0, 5, 0)
	root.add_child(wheel)
	# Rolling to the right at 1 m/s: spin around -Z at 1 rad/s, radius 1 m.
	wheel.linear_velocity = Vector3(1, 0, 0)
	wheel.angular_velocity = Vector3(0, 0, -1)
	await physics_frame
	for p: Vector3 in [Vector3(0, 1, 0), Vector3(0, 0, 0), Vector3(0, -1, 0), Vector3(1, 0, 0)]:
		var v := wheel.get_velocity_at_local_position(p)
		print("offset %s -> velocity %s" % [p, v.snappedf(0.01)])
	var top := wheel.global_position + Vector3(0, 1, 0)
	print("global top %s -> %s" % [top.snappedf(0.01), wheel.get_velocity_at_position(top).snappedf(0.01)])
	quit()
```

```console
$ godot --headless --no-header --path physics --script point_velocity.gd
offset (0.0, 1.0, 0.0) -> velocity (2.0, 0.0, 0.0)
offset (0.0, 0.0, 0.0) -> velocity (1.0, 0.0, 0.0)
offset (0.0, -1.0, 0.0) -> velocity (0.0, 0.0, 0.0)
offset (1.0, 0.0, 0.0) -> velocity (1.0, -1.0, 0.0)
global top (0.0, 6.0, 0.0) -> (2.0, 0.0, 0.0)
```

That is the physics of a rolling wheel: the top moves at twice the body's speed, the contact point at the bottom is momentarily at rest, and the front moves down.

### 7.3 Other physics additions

| Addition | Notes |
|---|---|
| `Generic6DOFJoint3D.FLAG_ENABLE_ANGULAR_MOTOR`, `set_angular_target_rotation(Quaternion)`, `get_angular_target_rotation()`, `clear_angular_target_rotation()`, `has_target_rotation()` | Drive a joint to a target **orientation** (a servo), for active ragdolls and robotic arms. **Jolt only**. Server side: `PhysicsServer3D.generic_6dof_joint_set_angular_target_rotation()`, `G6DOF_JOINT_FLAG_ENABLE_ANGULAR_MOTOR` |
| `Generic6DOFJoint3D` `angular_drive_{x,y,z}/torque_limit`, `linear_drive_{x,y,z}/force_limit` (`PARAM_ANGULAR_DRIVE_TORQUE_LIMIT`, `PARAM_LINEAR_DRIVE_FORCE_LIMIT`) | Maximum torque/force used by both the spring drive and the motor; default unlimited. Jolt only |
| `SoftBody3D.point_count` | Number of simulated points (read-only) |
| `PhysicalBone3D.get_joint_rid()` | The joint's RID, to tweak it through `PhysicsServer3D` |
| `ModifierBoneTarget3D.physics_interpolation_mode`, `SpringBoneCollision3D.physics_interpolation_mode` | These helper nodes can now opt out of physics interpolation |

Physics server extensions (`PhysicsServer3DExtension`) must implement the two new virtuals `_generic_6dof_joint_get_angular_target_rotation` and `_generic_6dof_joint_set_angular_target_rotation`.

## 8. Animation

Animation in depth is in [guide 10](10-animation-and-audio.md).

```ini
; file: anim/project.godot
config_version=5

[application]
config/name="G15 Animation"
```

### 8.1 Makima interpolation

**New in 4.8:** `Animation.INTERPOLATION_MAKIMA` (value 5) and `INTERPOLATION_MAKIMA_ANGLE` (6), the *modified Akima* spline. Cubic interpolation is smooth but **overshoots**: between two keys with the same value it bulges beyond them, so a door that should stay open wobbles, and a character that should hold a pose drifts. Makima is almost as smooth, overshoots much less, and stays perfectly flat when three or more neighboring keys have the same value. It costs slightly more than cubic. The `_ANGLE` variant interpolates rotations along the shortest path, like `INTERPOLATION_CUBIC_ANGLE`.

In the editor: in the track's interpolation menu (the curve icon at the right end of a track) choose *Makima* or *Makima Angle*. In code:

```gdscript
# file: anim/makima.gd
extends SceneTree


func _init() -> void:
	var anim := Animation.new()
	anim.length = 4.0
	var track := anim.add_track(Animation.TYPE_VALUE)
	anim.track_set_path(track, ".:position:x")
	# Rise, hold for two seconds, fall back.
	for key: Vector2 in [Vector2(0, 0), Vector2(1, 10), Vector2(2, 10), Vector2(3, 10), Vector2(4, 0)]:
		anim.track_insert_key(track, key.x, key.y)
	var modes := {
		"LINEAR": Animation.INTERPOLATION_LINEAR,
		"CUBIC": Animation.INTERPOLATION_CUBIC,
		"MAKIMA": Animation.INTERPOLATION_MAKIMA,
	}
	print("time    ", "  ".join(range(0, 9).map(func(i: int) -> String: return "%5.1f" % (i * 0.5))))
	for mode_name: String in modes:
		anim.track_set_interpolation_type(track, modes[mode_name])
		var row: PackedStringArray = []
		for i in range(0, 9):
			row.append("%5.2f" % anim.value_track_interpolate(track, i * 0.5))
		print("%-7s %s" % [mode_name, "  ".join(row)])
	quit()
```

```console
$ godot --headless --no-header --path anim --script makima.gd
time      0.0    0.5    1.0    1.5    2.0    2.5    3.0    3.5    4.0
LINEAR   0.00   5.00  10.00  10.00  10.00  10.00  10.00   5.00   0.00
CUBIC    0.00   4.38  10.00  10.62  10.00  10.62  10.00   4.38   0.00
MAKIMA   0.00   6.62  10.00  10.00  10.00  10.00  10.00   6.62   0.00
```

Cubic reaches 10.62 while it should hold at 10; Makima holds exactly 10 between t = 1 and t = 3 and is still curved on the way up and down. Use Makima for hand-keyed motion where poses must hold (doors, UI slide-ins, camera rails, mechanical parts), and keep cubic where a little overshoot looks lively.

### 8.2 Animation tree observers

`AnimationTree` nodes such as `OneShot` and `Transition` run inside the tree, and before 4.8 there was no event when a one-shot finished or a transition completed: scripts polled `parameters/.../active` every frame, or put method-call tracks into the animations. **New in 4.8: observers**, resources that emit signals for one node of the tree (all marked *experimental*):

| Observer | Observes | Signals |
|---|---|---|
| `AnimationNodeObserverOneShot` | `AnimationNodeOneShot` | `started()`, `fade_in_finished()` (only with a fade-in time > 0), `fade_out_started()` (only with a fade-out time > 0), `finished()` |
| `AnimationNodeObserverTransition` | `AnimationNodeTransition` | `state_started(state: String)`, `state_finished(state: String)` (after the crossfade, or just before the next `state_started` without crossfade) |
| `AnimationNodeObserverBlendSpace` | `AnimationNodeBlendSpace1D/2D` | `closest_point_changed(closest_point_name: StringName)` |

An observer is a **parameter** of the node, like `request` or `current_state`: `parameters/<NodeName>/observer`. It is empty by default. Create one and assign it, in the inspector of the `AnimationTree` (*Parameters → NodeName → Observer → New AnimationNodeObserverOneShot*) or in code. Observers are `resource_local_to_scene` by default, so each instance of a character scene gets its own.

```gdscript
# file: anim/observers.gd
extends SceneTree

var clock: float = 0.0


func _init() -> void:
	var character := Node3D.new()
	var player := AnimationPlayer.new()
	character.add_child(player)
	var tree := AnimationTree.new()
	character.add_child(tree)
	root.add_child.call_deferred(character)
	await process_frame

	var lib := AnimationLibrary.new()
	for anim_name: String in ["idle", "attack", "walk", "run"]:
		lib.add_animation(anim_name, _anim(1.0))
	player.add_animation_library(&"", lib)

	# BlendTree: Transition(walk/run) -> OneShot(attack) -> output
	var blend := AnimationNodeBlendTree.new()
	var walk := AnimationNodeAnimation.new()
	walk.animation = &"walk"
	var run := AnimationNodeAnimation.new()
	run.animation = &"run"
	var attack := AnimationNodeAnimation.new()
	attack.animation = &"attack"
	var gait := AnimationNodeTransition.new()
	gait.input_count = 2
	gait.set_input_name(0, "walk")
	gait.set_input_name(1, "run")
	gait.xfade_time = 0.3
	var shot := AnimationNodeOneShot.new()
	shot.fadein_time = 0.2
	shot.fadeout_time = 0.3
	blend.add_node(&"Walk", walk)
	blend.add_node(&"Run", run)
	blend.add_node(&"Gait", gait)
	blend.add_node(&"Attack", attack)
	blend.add_node(&"Shot", shot)
	blend.connect_node(&"Gait", 0, &"Walk")
	blend.connect_node(&"Gait", 1, &"Run")
	blend.connect_node(&"Shot", 0, &"Gait")
	blend.connect_node(&"Shot", 1, &"Attack")
	blend.connect_node(&"output", 0, &"Shot")
	tree.anim_player = tree.get_path_to(player)
	tree.tree_root = blend
	tree.callback_mode_process = AnimationMixer.ANIMATION_CALLBACK_MODE_PROCESS_MANUAL

	# Observers: create, assign, connect.
	var shot_obs := AnimationNodeObserverOneShot.new()
	tree.set("parameters/Shot/observer", shot_obs)
	shot_obs.started.connect(_log.bind("attack started"))
	shot_obs.fade_in_finished.connect(_log.bind("attack fade-in finished: hitbox on"))
	shot_obs.fade_out_started.connect(_log.bind("attack fade-out started: hitbox off"))
	shot_obs.finished.connect(_log.bind("attack finished"))
	var gait_obs := AnimationNodeObserverTransition.new()
	tree.set("parameters/Gait/observer", gait_obs)
	gait_obs.state_started.connect(func(s: String) -> void: _log("state_started " + s))
	gait_obs.state_finished.connect(func(s: String) -> void: _log("state_finished " + s))

	tree.set("parameters/Shot/request", AnimationNodeOneShot.ONE_SHOT_REQUEST_FIRE)
	for i in 20:
		clock = i * 0.1
		if i == 12:
			_log("-> request run")
			tree.set("parameters/Gait/transition_request", "run")
		tree.advance(0.1)
	quit()


func _log(what: String) -> void:
	print("t=%.1f  %s" % [clock, what])


func _anim(length: float) -> Animation:
	var a := Animation.new()
	a.length = length
	var t := a.add_track(Animation.TYPE_VALUE)
	a.track_set_path(t, ".:position:x")
	a.track_insert_key(t, 0.0, 0.0)
	a.track_insert_key(t, length, 1.0)
	return a
```

```console
$ godot --headless --no-header --path anim --script observers.gd
t=0.0  attack started
t=0.2  attack fade-in finished: hitbox on
t=0.7  attack fade-out started: hitbox off
t=1.0  attack finished
t=1.2  -> request run
t=1.2  state_started run
t=1.5  state_finished walk
```

The times are those of the `advance()` step in which the signal fired. Note that the initial state of the transition (`walk`) did not emit `state_started`: the signal is about transitions, so read `parameters/Gait/current_state` for the state at startup. `state_finished walk` comes after the 0.3 s crossfade. Typical uses: enable a weapon hitbox between `fade_in_finished` and `fade_out_started`, play footstep sounds on `state_started`, unlock input on `finished`. The class reference marks observers as experimental, so their API may still change.

### 8.3 AnimationPlayer.clear_cache_on_stop

`AnimationPlayer` (an `AnimationMixer`) builds a **track cache** when an animation starts: it resolves every track's node path and property once, so that playback does not look them up every frame. Until 4.8 the cache was always cleared when playback stopped, and rebuilt on the next `play()`. **New in 4.8:** `clear_cache_on_stop` (default `true`, the old behaviour). Set it to `false` on players that start and stop animations very often (hit flashes, UI feedback on many items): the next `play()` skips the rebuild.

Keep the default when the nodes that the tracks point to are added, removed or renamed between plays: a stale cache would then point at the wrong nodes until the cache is rebuilt (call `clear_caches()` yourself after such changes).

```gdscript
# file: anim/cache.gd
extends SceneTree


func _init() -> void:
	var p := AnimationPlayer.new()
	print("clear_cache_on_stop default: ", p.clear_cache_on_stop)
	p.clear_cache_on_stop = false
	print("now: ", p.is_clear_cache_on_stop_enabled())
	p.free()
	quit()
```

```console
$ godot --headless --no-header --path anim --script cache.gd
clear_cache_on_stop default: true
now: false
```

### 8.4 Skeletons: skin scale and BoneSpaceAdjuster3D

**New in 4.8:** each bone of a `Skeleton3D` has a **skin scale** (`set_bone_skin_scale(bone, Vector3)`, `get_bone_skin_scale(bone)`): it scales the mesh skinned to that bone **without** scaling the child bones, unlike the pose scale. Big-head mode, muscle growth, cartoon squash on one limb. Because the children are not moved, joints can separate; the new modifier `BoneSpaceAdjuster3D` (a `SkeletonModifier3D`) converts a bone's scale into the position of its children to keep them attached (`use_bone_skin_scale_for_all_bones`, default `true`, handles every bone whose skin scale is not 1; or configure settings per bone with `set_bone()`, `set_use_bone_skin_scale()`, `set_bone_scale()`).

`reset_bone_pose(bone, reset_bone_skin_scale = false)` and `reset_bone_poses(reset_bone_skin_scale = false)` gained the optional argument (a compatible change). `RetargetModifier3D.copy_bone_skin_scale` copies it when retargeting.

```gdscript
# file: anim/skin_scale.gd
extends SceneTree


func _init() -> void:
	var skel := Skeleton3D.new()
	var root_bone := skel.add_bone("Hips")
	var head := skel.add_bone("Head")
	skel.set_bone_parent(head, root_bone)
	skel.set_bone_rest(head, Transform3D(Basis(), Vector3(0, 1, 0)))
	skel.reset_bone_poses()
	skel.set_bone_skin_scale(head, Vector3(2, 2, 2))  # big-head mode
	print("head skin scale: ", skel.get_bone_skin_scale(head))
	print("head pose scale: ", skel.get_bone_pose_scale(head), " (unchanged)")
	skel.reset_bone_poses()
	print("after reset_bone_poses():     ", skel.get_bone_skin_scale(head))
	skel.reset_bone_poses(true)
	print("after reset_bone_poses(true): ", skel.get_bone_skin_scale(head))
	skel.free()
	quit()
```

```console
$ godot --headless --no-header --path anim --script skin_scale.gd
head skin scale: (2.0, 2.0, 2.0)
head pose scale: (1.0, 1.0, 1.0) (unchanged)
after reset_bone_poses():     (2.0, 2.0, 2.0)
after reset_bone_poses(true): (1.0, 1.0, 1.0)
```

Other 3D animation additions, for completeness: `CopyTransformModifier3D` and `ConvertTransformModifier3D` have per-setting `set_global()`/`is_global()` (work in global instead of local space); `LookAtModifier3D.use_rest_for_limitation` and `IterateIK3D.set_joint_use_rest_for_limitation()` measure rotation limits from the rest pose; `AnimationNodeBlendSpace2D.triangles` was removed from the API (breaking for C#, see [§16.8](#168-smaller-api-breaks)).

## 9. 3D and rendering

3D and rendering are covered in [guide 07](07-3d-and-rendering.md), shaders and effects in [guide 08](08-shaders-and-vfx.md). The examples of this section render real images, so they run **without** `--headless`, with the default Forward+ renderer (Vulkan). Each one opens a window for a second.

```ini
; file: render/project.godot
config_version=5

[application]
config/name="G15 Render"
```

### 9.1 Trail3D

**New in 4.8:** `Trail3D`, a node that leaves a ribbon behind itself as it moves: sword swings, fireballs, rockets, magic spells, tire marks, a dash effect. Before 4.8 this needed `GPUParticles3D` with the trail options (heavy, and hard to control) or a hand-written `ImmediateMesh`. `Trail3D` inherits from the new abstract base `LineBase3D` (a `GeometryInstance3D`), which holds the shared enums.

| Property | Default | Meaning |
|---|---|---|
| `emitting` | `true` | Record new points. Setting it to `true` again clears the trail |
| `limit_mode` | `LIMIT_MODE_LIFETIME` | Length limit: by age (`lifetime`) or by distance (`LIMIT_MODE_MAX_LENGTH`, `max_length`) |
| `lifetime` | `0.2` | Seconds a point lives (lifetime mode) |
| `max_length` | | Maximum length in meters (max-length mode) |
| `min_section_length` | `0.2` | A new section is added only after moving this far: the trail's resolution |
| `width`, `width_curve` | `0.3`, none | Width in meters; the curve scales it along the trail (offset 0 = the head, at the node) |
| `color`, `color_gradient` | white, none | Color, and a gradient along the trail (offset 0 = the head). Overbright colors are not supported: use the material for glow |
| `mesh_alignment` | `MESH_ALIGNMENT_BILLBOARD` | `BILLBOARD` turns the ribbon towards the camera (good for fire, magic); `LOCAL` keeps the node's orientation (good for a sword blade or tire marks) |
| `tiling_mode`, `tiling_multiplier` | `TILING_MODE_TILE`, `1.0` | Texture UVs: stretched over the whole trail, or tiled every meter |
| `pin_uv` | `false` | Pin UVs to world space so the texture does not slide along the trail as it grows |
| `material_mode` | `MATERIAL_MODE_MIX` | Built-in material with alpha blending (`MIX`), additive blending (`ADD`), or your own `material` (`CUSTOM`, a `ShaderMaterial` with a `spatial` shader) |
| `clear()`, `get_current_length()` | | Remove all points; current length in meters |

The trail is recorded in **world space** from the node's global position, so a `Trail3D` is usually a child of the moving object (the sword tip, the projectile).

```gdscript
# file: render/trail.gd
extends SceneTree


func _init() -> void:
	await process_frame
	var env := Environment.new()
	env.background_mode = Environment.BG_COLOR
	env.background_color = Color(0.05, 0.06, 0.1)
	env.glow_enabled = true
	var world_env := WorldEnvironment.new()
	world_env.environment = env
	root.add_child(world_env)
	var camera := Camera3D.new()
	camera.position = Vector3(0, 2.5, 5)
	root.add_child(camera)
	camera.look_at(Vector3(0, 1.0, 0))

	# Two projectiles, each with a trail as a child.
	var fireball := _projectile(Color(1, 0.55, 0.1))
	var fire_trail := Trail3D.new()
	fire_trail.lifetime = 1.0
	fire_trail.width = 0.5
	fire_trail.material_mode = LineBase3D.MATERIAL_MODE_ADD
	fire_trail.color_gradient = _gradient(Color(1, 0.85, 0.3, 1), Color(0.9, 0.1, 0.0, 0))
	fire_trail.width_curve = _taper()
	fireball.add_child(fire_trail)

	var spark := _projectile(Color(0.4, 0.8, 1))
	var spark_trail := Trail3D.new()
	spark_trail.limit_mode = Trail3D.LIMIT_MODE_MAX_LENGTH
	spark_trail.max_length = 3.0
	spark_trail.width = 0.15
	spark_trail.min_section_length = 0.05
	spark_trail.color_gradient = _gradient(Color(0.7, 0.95, 1, 1), Color(0.2, 0.4, 1, 0))
	spark.add_child(spark_trail)

	# Move them for 1.5 seconds (90 frames at --fixed-fps 60).
	for frame in 90:
		var t := frame / 60.0
		fireball.position = Vector3(cos(t * 4.0) * 2.0, 0.3 + t * 0.8, sin(t * 4.0) * 2.0)
		spark.position = Vector3(-2.5 + t * 3.0, 2.0 + sin(t * 10.0) * 0.4, 0.5)
		await process_frame
	print("fire trail: %.1f m (lifetime %.1f s), spark trail: %.1f m (max %.1f m)" % [
		fire_trail.get_current_length(), fire_trail.lifetime,
		spark_trail.get_current_length(), spark_trail.max_length])
	await RenderingServer.frame_post_draw
	root.get_texture().get_image().save_png("res://trail.png")
	quit()


func _projectile(color: Color) -> Node3D:
	var body := MeshInstance3D.new()
	var sphere := SphereMesh.new()
	sphere.radius = 0.12
	sphere.height = 0.24
	body.mesh = sphere
	var mat := StandardMaterial3D.new()
	mat.shading_mode = BaseMaterial3D.SHADING_MODE_UNSHADED
	mat.albedo_color = color
	body.material_override = mat
	root.add_child(body)
	return body


func _gradient(head: Color, tail: Color) -> Gradient:
	var g := Gradient.new()
	g.set_color(0, head)
	g.set_color(1, tail)
	return g


func _taper() -> Curve:
	var c := Curve.new()
	c.add_point(Vector2(0, 1))
	c.add_point(Vector2(1, 0))
	return c
```

```console
$ godot --no-header --resolution 640x360 --fixed-fps 60 --path render --script trail.gd
fire trail: 8.0 m (lifetime 1.0 s), spark trail: 3.0 m (max 3.0 m)
```

![Two Trail3D nodes: an additive orange fireball trail spiraling upwards, limited by lifetime, and a thin blue spark trail limited by length](images/15-trail3d.png)

The fireball's trail is limited by **time** (one second of movement, about 8 m at this speed); the spark's by **length** (3 m, whatever its speed). With `--fixed-fps 60` the frame times are fixed, so the lengths are the same at every run. Trails in a real game: [guide 08](08-shaders-and-vfx.md).

### 9.2 Screen-space contact shadows

Shadow maps have limited resolution and need a *bias* to avoid "shadow acne", so small objects and the base of objects lose their shadow: things look like they float ("Peter Panning"). **New in 4.8**: *screen-space contact shadows* (Forward+ and Mobile) trace a short ray in screen space from each pixel towards the light and darken pixels whose ray hits something. They fill exactly the gap that shadow maps leave: small details and contact points.

| Setting | Default | Meaning |
|---|---|---|
| `rendering/lights_and_shadows/contact_shadow/enabled` | `false` | Turn the effect on, for the whole project |
| `rendering/lights_and_shadows/contact_shadow/shadow_length` | `1` | **Enum**, not a distance: `0` *Short (Fast)*, `1` *Medium (Average)*, `2` *Long (Slow)* |
| `rendering/lights_and_shadows/contact_shadow/surface_thickness` | `0.01` | Assumed thickness of surfaces (0.001–0.1); larger values give fewer light leaks, more false shadows |
| `Light3D.shadow_contact_shadows_allow` | `true` | Per light: allow contact shadows for this light |
| `Light3D.shadow_contact_shadows_blur` (`PARAM_CONTACT_SHADOW_BLUR`) | `1.0` | Per light: soften the edges (0 = sharp) |

Contact shadows work only for lights with `shadow_enabled = true` (a test with shadows off showed no difference at all). The same scene, rendered twice with only the project setting changed through an `override.cfg` file (a file next to `project.godot` that overrides project settings, handy for tests):

```gdscript
# file: render/contact.gd
extends SceneTree
## Renders small boxes in grazing sunlight. Usage: ... -- output.png


func _init() -> void:
	var output: String = OS.get_cmdline_user_args()[0]
	await process_frame
	var env := Environment.new()
	env.background_mode = Environment.BG_COLOR
	env.background_color = Color(0.55, 0.6, 0.7)
	env.ambient_light_source = Environment.AMBIENT_SOURCE_COLOR
	env.ambient_light_color = Color(0.5, 0.55, 0.65)
	env.ambient_light_energy = 0.5
	var world_env := WorldEnvironment.new()
	world_env.environment = env
	root.add_child(world_env)
	var sun := DirectionalLight3D.new()
	sun.shadow_enabled = true
	sun.rotation_degrees = Vector3(-25, 60, 0)
	sun.directional_shadow_max_distance = 400.0  # a coarse shadow map, on purpose
	root.add_child(sun)
	var camera := Camera3D.new()
	camera.position = Vector3(0, 0.35, 0.9)
	camera.fov = 40
	root.add_child(camera)
	camera.look_at(Vector3(0, 0.03, 0))
	var ground := MeshInstance3D.new()
	var plane := PlaneMesh.new()
	plane.size = Vector2(20, 20)
	ground.mesh = plane
	root.add_child(ground)
	var mat := StandardMaterial3D.new()
	mat.albedo_color = Color(0.85, 0.45, 0.3)
	var rng := RandomNumberGenerator.new()
	rng.seed = 3
	for i in 14:  # boxes of 3 to 8 cm
		var box := MeshInstance3D.new()
		var mesh := BoxMesh.new()
		var s := rng.randf_range(0.03, 0.08)
		mesh.size = Vector3(s, s, s)
		box.mesh = mesh
		box.position = Vector3(rng.randf_range(-0.35, 0.35), s / 2, rng.randf_range(-0.3, 0.2))
		box.rotation.y = rng.randf() * TAU
		box.material_override = mat
		root.add_child(box)
	for i in 30:
		await process_frame
	await RenderingServer.frame_post_draw
	root.get_texture().get_image().save_png("res://" + output)
	quit()
```

A helper that puts two renders side by side and measures how much they differ:

```gdscript
# file: render/compare.gd
extends SceneTree
## Usage: ... -- left.png right.png combined.png


func _init() -> void:
	var args := OS.get_cmdline_user_args()
	var left := Image.load_from_file("res://" + args[0])
	var right := Image.load_from_file("res://" + args[1])
	var w := left.get_width()
	var h := left.get_height()
	var changed := 0
	for y in range(0, h, 2):
		for x in range(0, w, 2):
			var d := left.get_pixel(x, y) - right.get_pixel(x, y)
			if absf(d.r) + absf(d.g) + absf(d.b) > 0.05:
				changed += 1
	print("%.1f%% of the pixels changed" % (100.0 * changed / (w * h / 4)))
	var out := Image.create_empty(w * 2 + 8, h, false, Image.FORMAT_RGB8)
	out.fill(Color.WHITE)
	out.blit_rect(left.duplicate() as Image, Rect2i(0, 0, w, h), Vector2i.ZERO)
	right.convert(left.get_format())
	out.blit_rect(right, Rect2i(0, 0, w, h), Vector2i(w + 8, 0))
	out.save_png("res://" + args[2])
	quit()
```

```console
$ godot --no-header --resolution 480x300 --path render --script contact.gd -- contact_off.png
$ printf '[rendering]\n\nlights_and_shadows/contact_shadow/enabled=true\nlights_and_shadows/contact_shadow/shadow_length=2\n' > render/override.cfg
$ godot --no-header --resolution 480x300 --path render --script contact.gd -- contact_on.png
$ rm render/override.cfg
$ godot --headless --no-header --path render --script compare.gd -- contact_off.png contact_on.png contact.png
2.9% of the pixels changed
```

![Left: small boxes with almost no shadows from a coarse shadow map. Right: the same scene with contact shadows, each box casts a clear shadow on the ground](images/15-contact-shadows.png)

On the left, the coarse shadow map loses the shadows of the small boxes; on the right, contact shadows give each box a crisp shadow where it touches the ground. In real projects you keep a good shadow map and use contact shadows for the last few centimeters (grass, debris, feet on the floor).

> **Pitfall seen while writing this guide:** `shadow_length` looks like a distance but is an enum. Setting it to `4` or `16` did not raise an error at load time: the renderer printed dozens of `ERROR: Parameter "pipeline" is null.` lines, drew no contact shadows, and the process crashed at exit. Use 0, 1 or 2.

### 9.3 Multi-bounce ambient occlusion

Screen-space ambient occlusion (SSAO) darkens creases and corners. Plain AO assumes that occluded light is simply lost, which makes **bright** surfaces too dark: in reality light bounces between two white walls several times before it is absorbed. **New in 4.8** (Forward+): *multi-bounce* occlusion approximates those bounces from the surface color, so AO on bright surfaces is lighter and slightly tinted by the albedo, while on dark surfaces it barely changes.

| Setting | Default value of the setting | New projects |
|---|---|---|
| `rendering/lights_and_shadows/multi_bounce_occlusion/enabled` | `false` | `true` (written into `project.godot` by the Project Manager) |

It affects SSAO from `Environment.ssao_enabled` and the material's AO texture. Because the setting's default is `false`, **an upgraded project looks the same as in 4.7**, while a project created with 4.8 gets the new look ([§17](#17-changed-defaults-new-projects-vs-existing-projects)).

```gdscript
# file: render/ao.gd
extends SceneTree
## A bright room corner with strong SSAO. Usage: ... -- output.png


func _init() -> void:
	var output: String = OS.get_cmdline_user_args()[0]
	await process_frame
	var env := Environment.new()
	env.background_mode = Environment.BG_COLOR
	env.background_color = Color(0.8, 0.85, 0.9)
	env.ambient_light_source = Environment.AMBIENT_SOURCE_COLOR
	env.ambient_light_color = Color.WHITE
	env.ssao_enabled = true
	env.ssao_radius = 1.0
	env.ssao_intensity = 3.0
	env.ssao_power = 1.5
	var world_env := WorldEnvironment.new()
	world_env.environment = env
	root.add_child(world_env)
	var camera := Camera3D.new()
	camera.position = Vector3(1.6, 1.4, 2.6)
	root.add_child(camera)
	camera.look_at(Vector3(0, 0.4, 0))
	var white := _material(Color(0.9, 0.9, 0.9))
	var parts := [
		[Vector3(8, 0.1, 8), Vector3(0, -0.05, 0), white],               # floor
		[Vector3(8, 4, 0.1), Vector3(0, 2, -1), white],                  # back wall
		[Vector3(0.1, 4, 8), Vector3(-1.2, 2, 0), white],                # side wall
		[Vector3(0.6, 0.6, 0.6), Vector3(-0.7, 0.3, -0.5), _material(Color(0.95, 0.55, 0.2))],
		[Vector3(0.5, 1.0, 0.5), Vector3(0.2, 0.5, -0.6), _material(Color(0.15, 0.15, 0.2))],
		[Vector3(0.4, 0.4, 0.4), Vector3(0.6, 0.2, 0.3), white],
	]
	for p: Array in parts:
		var box := MeshInstance3D.new()
		var mesh := BoxMesh.new()
		mesh.size = p[0]
		box.mesh = mesh
		box.position = p[1]
		box.material_override = p[2]
		root.add_child(box)
	for i in 30:
		await process_frame
	await RenderingServer.frame_post_draw
	root.get_texture().get_image().save_png("res://" + output)
	quit()


func _material(color: Color) -> StandardMaterial3D:
	var m := StandardMaterial3D.new()
	m.albedo_color = color
	return m
```

```console
$ godot --no-header --resolution 480x300 --path render --script ao.gd -- ao_off.png
$ printf '[rendering]\n\nlights_and_shadows/multi_bounce_occlusion/enabled=true\n' > render/override.cfg
$ godot --no-header --resolution 480x300 --path render --script ao.gd -- ao_on.png
$ rm render/override.cfg
$ godot --headless --no-header --path render --script compare.gd -- ao_off.png ao_on.png ao.png
27.7% of the pixels changed
```

![Left: a white room corner with heavy, dark ambient occlusion. Right: with multi-bounce occlusion the corners are lighter and the orange box is more saturated](images/15-multi-bounce-ao.png)

The white corners on the right are lighter, the orange box keeps more of its color, and the dark box is nearly unchanged. If an upgraded project should look like a new 4.8 project, set the option yourself; if a new project should look like your 4.7 game, turn it off.

### 9.4 Lighting, materials and particles

| Addition | What it does |
|---|---|
| `LightmapGI.specular_intensity` | Strength of the specular (shiny) lighting baked into lightmaps with directional data; lower it if baked highlights look too strong. `BAKE_ERROR_TEXTURE_EXCEEDS_DEVICE_LIMIT`: new bake error when the lightmap atlas is bigger than the GPU allows |
| Decals in the Compatibility renderer, `rendering/limits/opengl/max_decals` | Decals now work in the Compatibility renderer, so also on the Web and on low-end devices |
| Decal atlas updates automatically | A decal or projector texture that changes (for example a `DrawableTexture2D`, added in 4.7) updates without re-creating the decal |
| Non-volumetric fog affects sky reflections | Reflections of a foggy sky are foggy too |
| `BaseMaterial3D.particles_anim_enabled`, `FEATURE_PARTICLES_ANIMATION` | Particle flipbook animation (`particles_anim_h_frames`, `_v_frames`, `_loop`) is now a feature toggle of its own |
| `ParticleProcessMaterial.particle_flag_preserve_color` (`PARTICLE_FLAG_PRESERVE_COLOR`) | Keep the particle's color instead of multiplying it by the color ramp/initial color |
| `BlitMaterial.BLEND_MODE_PREMULTIPLIED_ALPHA` | Premultiplied-alpha blending for `DrawableTexture2D` blits |
| Depth buffer resolve | With MSAA, the depth buffer is resolved after the transparent pass **only** when `access_resolved_depth` is true in a `CompositorEffect`; see [§16.8](#168-smaller-api-breaks) |
| Shading language: booleans convert implicitly to `float`/`int`/`uint` | Only inside **vector and matrix constructors**: `vec3(a > b)` compiles in 4.8 and is an error in 4.7. 4.8.0 has a bug here: bool **literals** compile but become 0 (`vec4(true, ...)` starts with `0.0`), and a bare bool variable or named `const bool` is still an error. Comparison and `!` expressions convert correctly. Keep writing `float(flag)` for portable code; [guide 08](08-shaders-and-vfx.md) shows the measured results. The shader compiler also formats float constants deterministically now |
| `Mesh.ARRAY_FLAG_USE_STORAGE_BUFFER` / `RenderingServer.ARRAY_FLAG_USE_STORAGE_BUFFER`; `RenderingServer.mesh_surface_get_vertex_buffer_rd_rid()`, `..._attribute_buffer_rd_rid()`, `..._skin_buffer_rd_rid()`, `..._index_buffer_rd_rid()` | Create mesh buffers usable as storage buffers, and get their `RenderingDevice` RIDs: compute shaders can read or write mesh vertices directly (GPU deformation, GPU culling) |
| `RenderingServer.texture_replace_compatible(texture, by_texture)` | Replace a texture's data with a compatible texture without re-creating it |
| `RenderingServer.light_set_allow_contact_shadows()`, `LIGHT_PARAM_CONTACT_SHADOW_BLUR` | Server-side versions of the contact shadow properties |
| `RenderingDevice.SUPPORTS_RASTERIZATION_RATE_MAP`, `TEXTURE_SLICE_2D_ARRAY`, `texture_get_nearest_supported_samples()` | Variable rasterization rate (Metal), and helpers; `texture_create_shared_from_slice()` gained a `layers` argument |
| `Shader.set_include_path()` | See [§3.3](#33-small-core-additions) |
| Experimental multi-layer projection camera, `RenderingServer.camera_set_xr_projections()` | For XR devices with more than two views ([§15](#15-xr)) |

### 9.5 Images: alpha-test coverage, ASTC 6×6 and compression profiles

**Alpha-tested** textures (leaves, grass, fences: pixels are either fully visible or cut out by `alpha_scissor_threshold`) have a classic problem: mipmaps average the alpha, so a texture where 30% of pixels are opaque becomes a uniform 30%-alpha blur at small sizes, which is *below* the 50% threshold. Distant trees lose their leaves. **New in 4.8**, `Image.generate_mipmaps()` can rescale the alpha of each mip level so that the same fraction of pixels passes the threshold:

```text
generate_mipmaps(renormalize: bool = false, preserve_alpha_test_coverage: bool = false, alpha_test_threshold: float = 0.5) -> Error
```

The import dock exposes the same thing for textures (`mipmaps/preserve_alpha_test_coverage`, `mipmaps/alpha_test_threshold`), together with a new `compress/high_quality_mode` option for 2D and layered textures.

```ini
; file: images/project.godot
config_version=5

[application]
config/name="G15 Images"
```

```gdscript
# file: images/coverage.gd
extends SceneTree
## "Foliage": 30% of the pixels are opaque, the rest fully transparent.


func coverage(img: Image, level: int) -> float:
	var offset := img.get_mipmap_offset(level)
	var w := maxi(img.get_width() >> level, 1)
	var data := img.get_data().slice(offset, offset + w * w * 4)
	var passing := 0
	for i in w * w:
		if data[i * 4 + 3] >= 128:  # alpha >= 0.5
			passing += 1
	return float(passing) / (w * w)


func _init() -> void:
	var rng := RandomNumberGenerator.new()
	rng.seed = 15
	var leaves := Image.create_empty(64, 64, false, Image.FORMAT_RGBA8)
	for y in 64:
		for x in 64:
			leaves.set_pixel(x, y, Color(0.2, 0.7, 0.2, 1.0 if rng.randf() < 0.3 else 0.0))
	print("%-24s%s" % ["mip level:", "".join(["64px", "32px", "16px", "8px", "4px", "2px"].map(func(t: String) -> String: return "%7s" % t))])
	for preserve: bool in [false, true]:
		var img := leaves.duplicate() as Image
		img.generate_mipmaps(false, preserve, 0.5)
		var row: PackedStringArray = []
		for level in 6:
			row.append("%6d%%" % roundi(coverage(img, level) * 100))
		print("%-24s%s" % ["preserve coverage " + str(preserve), "".join(row)])
	quit()
```

```console
$ godot --headless --no-header --path images --script coverage.gd
mip level:                 64px   32px   16px    8px    4px    2px
preserve coverage false     30%    33%     6%     0%     0%     0%
preserve coverage true      30%    33%    31%    42%    50%    50%
```

Without the option, the opaque fraction falls to 6% at 16 px and to 0% below; with it, it stays around 30% until the levels become too small to represent 30% (a 2×2 level can only show 0, 25, 50, 75 or 100%).

**ASTC** (the texture compression of mobile GPUs and Apple Silicon) gained a **6×6** block size, `Image.FORMAT_ASTC_6x6` and `FORMAT_ASTC_6x6_HDR` (3.56 bits per pixel, between 4×4 = 8 bpp and 8×8 = 2 bpp). `Image.compress()` and `compress_from_channels()` now take a **compression profile** instead of an ASTC block size (this is a breaking change, see [§16.3](#163-imagecompress-astc_format-became-profile)):

| `Image.CompressProfile` | Value | ASTC block |
|---|---|---|
| `COMPRESS_PROFILE_AUTOMATIC` | 0 | Chosen from the image: 8×8 for single-channel (grayscale) content, 6×6 for two channels, 4×4 otherwise |
| `COMPRESS_PROFILE_MAX_QUALITY` | 1 | 4×4 |
| `COMPRESS_PROFILE_COMPRESSED` | 2 | 6×6 |
| `COMPRESS_PROFILE_MAX_COMPRESSION` | 3 | 8×8 |

```gdscript
# file: images/astc.gd
extends SceneTree


func _init() -> void:
	var names := {Image.FORMAT_ASTC_4x4: "ASTC 4x4", Image.FORMAT_ASTC_6x6: "ASTC 6x6", Image.FORMAT_ASTC_8x8: "ASTC 8x8"}
	for profile: Image.CompressProfile in [Image.COMPRESS_PROFILE_AUTOMATIC, Image.COMPRESS_PROFILE_MAX_QUALITY, Image.COMPRESS_PROFILE_COMPRESSED, Image.COMPRESS_PROFILE_MAX_COMPRESSION]:
		for color: Color in [Color(0.3, 0.6, 0.9), Color(0.5, 0.5, 0.5)]:
			var img := Image.create_empty(256, 256, false, Image.FORMAT_RGBA8)
			img.fill(color)
			img.compress(Image.COMPRESS_ASTC, Image.COMPRESS_SOURCE_GENERIC, profile)
			print("profile %d, %s image -> %s, %d bytes" % [profile, "color" if color.s > 0 else "gray ", names[img.get_format()], img.get_data_size()])
	quit()
```

```console
$ godot --headless --no-header --path images --script astc.gd
profile 0, color image -> ASTC 4x4, 65536 bytes
profile 0, gray  image -> ASTC 8x8, 16384 bytes
profile 1, color image -> ASTC 4x4, 65536 bytes
profile 1, gray  image -> ASTC 4x4, 65536 bytes
profile 2, color image -> ASTC 6x6, 29584 bytes
profile 2, gray  image -> ASTC 6x6, 29584 bytes
profile 3, color image -> ASTC 8x8, 16384 bytes
profile 3, gray  image -> ASTC 8x8, 16384 bytes
```

A 256×256 RGBA8 image is 262 144 bytes; ASTC 4×4 is 65 536 (4:1), 6×6 is 29 584 (about 9:1) and 8×8 is 16 384 (16:1). Texture import uses the automatic profile, so imported ASTC textures can now be 6×6. `Image.compress()` itself only works in editor builds (an exported game gets `ERR_UNAVAILABLE`).

### 9.6 Texture mip streaming

Large 3D games keep hundreds of high-resolution textures in video memory, but most surfaces are far away and only need small mip levels. **New in 4.8 (experimental, Forward+ and Mobile)**: *texture mip streaming* loads only the mip levels that the camera actually needs, and loads more detail when you get closer. Before 4.8, every imported texture was fully resident in VRAM.

How to use it:

1. Enable `rendering/textures/streaming/enabled` in the project settings.
2. Import the textures that should stream with the **StreamedTexture2D** importer (`streamed_texture_2d`): select them in the FileSystem dock, *Import* dock → *Import As: StreamedTexture2D* → *Reimport*. The imported data is a `.stex` file instead of `.ctex`, and loading the texture gives a `StreamedTexture2D` instead of a `CompressedTexture2D`. Everything that accepts a `Texture2D` accepts it.
3. Tune the budget with the settings below, or at runtime with the `TextureStreaming` singleton. In the editor, the 3D viewport has a new *Textures* menu to inspect streaming.

| Setting / API | Default | Meaning |
|---|---|---|
| `rendering/textures/streaming/enabled` | `false` | Master switch |
| `rendering/textures/streaming/min_lod`, `max_lod` | `0`, `3` | Range of mip levels the streamer may drop (0 = full resolution) |
| `rendering/textures/streaming/memory_budget_enabled`, `memory_budget_mb` | `false`, `512` | Optional VRAM budget for streamed textures |
| `rendering/textures/streaming/max_ops_per_second` | `200` | Rate limit for loads, to avoid hitches |
| `rendering/textures/streaming/inactivity_decay_rate_ms` | `5000` | How long an unused high mip stays loaded before it is released |
| `TextureStreaming.min_lod_override`, `max_lod_override`, `memory_budget_mb_override` | `-1`, `-1`, 4294967295 | Runtime overrides (for a graphics-quality menu); the "off" values fall back to the project settings |
| `TextureStreaming.flush_texture_streaming()`, signal `flush_completed` | | Finish all queued loads now (before a cutscene or a screenshot) |
| `TextureStreaming.get_memory_budget_bytes_used()`, `Performance.RENDER_STREAMING_TEXTURE_MEM_USED` | | VRAM currently used by streamed textures |
| `StreamedTexture2D.min_lod_override`, `max_lod_override`; import options `streaming/min_lod_override`, `streaming/max_lod_override` | `0` | Per-texture limits (`0` = use the project setting, `1`–`14` = LOD 0–13) |

A complete run: one texture imported for streaming, one normally, then a quad seen from different distances.

```ini
; file: streaming/project.godot
config_version=5

[application]
config/name="G15 Streaming"

[rendering]

textures/streaming/enabled=true
```

```gdscript
# file: streaming/make_textures.gd
extends SceneTree


func _init() -> void:
	var img := Image.create_empty(512, 512, false, Image.FORMAT_RGB8)
	for y in 512:
		for x in 512:
			img.set_pixel(x, y, Color(0.7, 0.35, 0.2) if (x / 32 + y / 16) % 2 == 0 else Color(0.85, 0.8, 0.75))
	img.save_png("res://bricks.png")
	img.save_png("res://plain.png")
	quit()
```

```ini
; file: streaming/bricks.png.import
[remap]

importer="streamed_texture_2d"
```

A hand-written `.import` file with only the importer name is enough: the import step fills in everything else. That is also how you switch many textures at once from a script or in version control.

```gdscript
# file: streaming/check.gd
extends SceneTree


func _init() -> void:
	for path: String in ["res://bricks.png", "res://plain.png"]:
		var tex: Texture2D = load(path)
		print("%s -> %s %s" % [path, tex.get_class(), tex.get_size()])
	quit()
```

```gdscript
# file: streaming/distance.gd
extends SceneTree


func _init() -> void:
	await process_frame
	var camera := Camera3D.new()
	root.add_child(camera)
	var quad := MeshInstance3D.new()
	var mesh := QuadMesh.new()
	mesh.size = Vector2(2, 2)
	quad.mesh = mesh
	var mat := StandardMaterial3D.new()
	mat.albedo_texture = load("res://bricks.png")
	mat.shading_mode = BaseMaterial3D.SHADING_MODE_UNSHADED
	quad.material_override = mat
	root.add_child(quad)
	for distance: float in [200.0, 2.0]:
		camera.position = Vector3(0, 0, distance)
		for i in 60:
			await process_frame
		TextureStreaming.flush_texture_streaming()
		await process_frame
		_report("camera at %3d m" % distance)
	camera.position = Vector3(0, 0, 200)
	await create_timer(6.0).timeout
	_report("back at 200 m, 6 s later")
	var loaded := TextureStreaming.get_memory_budget_bytes_used()
	quad.visible = false
	await create_timer(3.0).timeout
	_report("quad hidden for 3 s")
	await create_timer(7.0).timeout
	print("quad hidden for 10 s: mips released: ", TextureStreaming.get_memory_budget_bytes_used() < loaded)
	quit()


func _report(what: String) -> void:
	print("%-26s %3d KiB of streamed textures in VRAM" % [what + ":", TextureStreaming.get_memory_budget_bytes_used() / 1024])
```

```console
$ godot --headless --no-header --path streaming --script make_textures.gd
$ (godot --headless --path streaming --import; true) >/dev/null 2>&1
$ grep -E '^(importer|type|path)' streaming/bricks.png.import
importer="streamed_texture_2d"
type="StreamedTexture2D"
path.s3tc="res://.godot/imported/bricks.png-d949ec369d9f5322a1ea15fdf6b91ae6.s3tc.stex"
$ godot --headless --no-header --path streaming --script check.gd
res://bricks.png -> StreamedTexture2D (512.0, 512.0)
res://plain.png -> CompressedTexture2D (512.0, 512.0)
$ godot --no-header --resolution 640x360 --path streaming --script distance.gd
camera at 200 m:             2 KiB of streamed textures in VRAM
camera at   2 m:            42 KiB of streamed textures in VRAM
back at 200 m, 6 s later:   42 KiB of streamed textures in VRAM
quad hidden for 3 s:        42 KiB of streamed textures in VRAM
quad hidden for 10 s: mips released: true
```

From 200 m the quad covers a few pixels and needs only the smallest mips (2 KiB); from 2 m the streamer loads the higher levels (for a quad this size on a 640×360 window, it stopped at 42 KiB: the full 512×512 level was never needed). Going back to 200 m did **not** free anything, even 6 s later: while a texture is still drawn, the streamer keeps its loaded mips. Once the quad was hidden, the memory was released after about `inactivity_decay_rate_ms` (5 s by default), one or two mip levels at a time (the exact amount at a given second varies from run to run, so the demo prints only whether memory went down). This hysteresis avoids reloading textures every time the camera turns.

Streaming is experimental in 4.8: measure before and after, and keep UI and 2D textures on the normal importer (they are always seen at full size).

### 9.7 GridMap, MeshLibrary and other 3D additions

| Addition | What it does |
|---|---|
| `GridMap.debug_show_octants`, `debug_octant_color` | Show the octants (the chunks GridMap batches into meshes and physics bodies), to tune `cell_octant_size` |
| GridMap editor: axis override following an orthogonal camera | Editing floors from a top or side view picks the right axis automatically |
| `MeshLibrary.set_item_category()`, `get_item_category()`; `item/N/category` and the other `item/N/*` properties are now documented; import option `mesh_library/create_categories_from_hierarchy` | Group the tiles of a large mesh library in the GridMap palette; scene import can create the categories from the node hierarchy |
| `EditorNode3DGizmo.is_selected()` | For gizmo plugins |
| Freelook inertia | The editor's freelook navigation has inertia again by default |

## 10. Visual shaders and the shading language

### 10.1 Visual shader node groups

**New in 4.8:** visual shader **node groups** (subgraphs). A group is a reusable piece of a visual shader graph with its own inputs and outputs, saved as a resource and used like a single node, much like a function in code. Before 4.8, the only ways to reuse graph logic were copy-paste or writing a `VisualShaderNodeCustom` in GDScript.

| Class | Role |
|---|---|
| `VisualShaderGroup` (`Resource`) | The subgraph: `group_name`, input and output ports (`insert_input_port(id, type, name)`, `insert_output_port()`, `set_input_port_name()`…), and a graph API like `VisualShader`'s (`add_node()`, `connect_nodes()`, `get_node_connections()`…), without the shader-type argument |
| `VisualShaderNodeGroup` | The node that uses a group inside a `VisualShader` (or inside another group): its `group` property; its ports mirror the group's ports |
| `VisualShaderNodeGroupInput`, `VisualShaderNodeGroupOutput` | The nodes inside the group that expose the group's inputs (as outputs) and outputs (as inputs) |

In the editor: select some nodes in the visual shader editor, right-click → **Make Node Group**. The selection is replaced by a group node, and the group can be saved as a `.tres` and reused in other shaders. Double-click a group node to edit its contents.

**What surprises people:** each group compiles to a separate shader **function**. Inside a function, only *global* built-ins are available. Stage-specific values such as `NORMAL`, `VIEW`, `UV` or `VERTEX` are not: a node that reads them silently gets a default value (zero), and parameter (uniform) and varying nodes are not allowed at all. **Pass such values in through group inputs.** The example below shows exactly this.

A group file written by hand, so that the format is visible: a rim-light ("fresnel glow") effect with four inputs and one output.

```ini
; file: vshader/fresnel_glow.tres
[gd_resource type="VisualShaderGroup" format=3]

[sub_resource type="VisualShaderNodeGroupInput" id="in"]

[sub_resource type="VisualShaderNodeGroupOutput" id="out"]

[sub_resource type="VisualShaderNodeFresnel" id="fresnel"]

[sub_resource type="VisualShaderNodeFloatOp" id="multiply"]
operator = 2

[resource]
group_name = "Fresnel Glow"
input_port_count = 4
input_port_0/name = "normal"
input_port_0/type = 4
input_port_1/name = "view"
input_port_1/type = 4
input_port_2/name = "power"
input_port_3/name = "strength"
output_port_count = 1
output_port_0/name = "glow"
nodes/2/node = SubResource("in")
nodes/2/position = Vector2(-400, 0)
nodes/3/node = SubResource("out")
nodes/3/position = Vector2(400, 0)
nodes/4/node = SubResource("fresnel")
nodes/4/position = Vector2(-100, 0)
nodes/5/node = SubResource("multiply")
nodes/5/position = Vector2(150, 0)
nodes/connections = PackedInt32Array(2, 0, 4, 0, 2, 1, 4, 1, 2, 2, 4, 3, 4, 0, 5, 0, 2, 3, 5, 1, 5, 0, 3, 0)
```

Port types are `VisualShaderNode.PortType` values (`0` scalar, the default; `4` = `PORT_TYPE_VECTOR_3D`). `nodes/connections` is a flat list of `from_node, from_port, to_node, to_port` quadruples. The `Fresnel` node's inputs are `normal` (0), `view` (1), `invert` (2) and `power` (3).

The shader that uses it, built in code: the `NORMAL` and `VIEW` built-ins of the fragment stage go into the group as inputs.

```ini
; file: vshader/project.godot
config_version=5

[application]
config/name="G15 Visual Shader"
```

```gdscript
# file: vshader/build.gd
extends SceneTree
## Builds a visual shader that uses the Fresnel Glow group, prints the
## generated code, and renders a sphere with it (unless --headless).


func _init() -> void:
	var shader := VisualShader.new()
	var group_node := VisualShaderNodeGroup.new()
	group_node.group = load("res://fresnel_glow.tres")
	var frag := VisualShader.TYPE_FRAGMENT
	shader.add_node(frag, group_node, Vector2(0, 0), 2)
	shader.add_node(frag, _input("normal"), Vector2(-300, 0), 3)
	shader.add_node(frag, _input("view"), Vector2(-300, 100), 4)
	shader.add_node(frag, _float(2.0), Vector2(-300, 200), 5)
	shader.add_node(frag, _float(4.0), Vector2(-300, 300), 6)
	var color := VisualShaderNodeColorConstant.new()
	color.constant = Color(0.2, 0.7, 1.0)
	shader.add_node(frag, color, Vector2(0, 200), 7)
	var tint := VisualShaderNodeVectorOp.new()
	tint.operator = VisualShaderNodeVectorOp.OP_MUL
	shader.add_node(frag, tint, Vector2(200, 100), 8)
	for c: Array in [[3, 0, 2, 0], [4, 0, 2, 1], [5, 0, 2, 2], [6, 0, 2, 3], [2, 0, 8, 0], [7, 0, 8, 1], [8, 0, 0, 5]]:
		shader.connect_nodes(frag, c[0], c[1], c[2], c[3])  # last one: Output port 5 = Emission
	var code := shader.code
	var start := code.find("// Group: Fresnel Glow")
	print(code.substr(start, code.find("void fragment()") - start).strip_edges())

	if DisplayServer.get_name() == "headless":
		quit()
		return
	await process_frame
	var env := Environment.new()
	env.background_mode = Environment.BG_COLOR
	env.background_color = Color(0.02, 0.02, 0.04)
	env.glow_enabled = true
	var world_env := WorldEnvironment.new()
	world_env.environment = env
	root.add_child(world_env)
	var light := DirectionalLight3D.new()
	light.rotation_degrees = Vector3(-40, 30, 0)
	light.light_energy = 0.4
	root.add_child(light)
	var camera := Camera3D.new()
	camera.position = Vector3(0, 0, 1.6)
	root.add_child(camera)
	var sphere := MeshInstance3D.new()
	sphere.mesh = SphereMesh.new()
	var mat := ShaderMaterial.new()
	mat.shader = shader
	sphere.material_override = mat
	root.add_child(sphere)
	for i in 10:
		await process_frame
	await RenderingServer.frame_post_draw
	root.get_texture().get_image().save_png("res://glow.png")
	quit()


func _input(input_name: String) -> VisualShaderNodeInput:
	var node := VisualShaderNodeInput.new()
	node.input_name = input_name
	return node


func _float(value: float) -> VisualShaderNodeFloatConstant:
	var node := VisualShaderNodeFloatConstant.new()
	node.constant = value
	return node
```

```console
$ godot --headless --no-header --path vshader --script build.gd
// Group: Fresnel Glow
void group_Fresnel_Glow_9bdccf9a(in vec3 p_normal, in vec3 p_view, in float p_power, in float p_strength, out float p_glow) {
// Group Input:2
	vec3 n_out2p0 = p_normal;
	vec3 n_out2p1 = p_view;
	float n_out2p2 = p_power;
	float n_out2p3 = p_strength;


// Fresnel:4
	float n_out4p0 = pow(1.0 - clamp(dot(n_out2p0, n_out2p1), 0.0, 1.0), n_out2p2);


// FloatOp:5
	float n_out5p0 = n_out4p0 * n_out2p3;


// Group Output:3
	p_glow = n_out5p0;


}
$ godot --no-header --resolution 400x300 --path vshader --script build.gd >/dev/null 2>&1; ls vshader/glow.png
vshader/glow.png
```

The group became a GLSL function, `group_Fresnel_Glow_<hash>(...)`, and every node inside it became code in that function. The parameters `p_normal` and `p_view` replace the `NORMAL` and `VIEW` built-ins, which a function cannot see.

![A dark sphere with a blue rim glow produced by the Fresnel Glow node group](images/15-visual-shader-group.png)

Try it: in the group file, delete the two connections from the group input to the Fresnel node (`2, 0, 4, 0, 2, 1, 4, 1,`). The shader still compiles, but the Fresnel node reads `vec3(0.0)` for both vectors and the glow becomes a constant: that is the "silent default" mentioned above. The visual shader editor shows a warning on such nodes.

### 10.2 Shading language changes

- Booleans convert implicitly inside vector and matrix constructors (with a 4.8.0 bug for literals); see the note in [§9.4](#94-lighting-materials-and-particles).
- Float constants are printed deterministically when shaders are compiled, which keeps shader caches stable.
- `Shader.set_include_path()` resolves `#include` for shaders created in code ([§3.3](#33-small-core-additions)).
- *Inline previews of text-based shader operations* (new in 4.7) and the visual shader editor overhaul (4.3) are covered in [guide 08](08-shaders-and-vfx.md).

## 11. Input, display and platforms

Input in depth: [guide 11](11-input-navigation-and-ai.md). Platforms and export: [guide 14](14-export-debugging-performance-and-testing.md).

```ini
; file: input/project.godot
config_version=5

[application]
config/name="G15 Input"
```

### 11.1 Gamepad touchpads

**New in 4.8 (experimental):** the touchpads of PlayStation controllers (DualShock 4, DualSense) are readable, with multi-touch. Supported on Windows, Linux, macOS and iOS.

| Method | Returns |
|---|---|
| `Input.get_joy_num_touchpads(device)` | Number of touchpads (0 if none) |
| `Input.get_joy_touchpad_fingers(device, touchpad = 0)` | `PackedInt32Array` of the finger IDs currently touching |
| `Input.get_joy_touchpad_finger_position(device, finger, touchpad = 0)` | `Vector2` from (0, 0) to (1, 1); (-1, -1) when that finger is not touching |
| `Input.get_joy_touchpad_finger_pressure(device, finger, touchpad = 0)` | Pressure, where the hardware reports it |

```gdscript
# file: input/touchpad.gd
extends Node
## Moves a cursor with the touchpad of the first gamepad, like a laptop trackpad.

@export var speed: float = 800.0
var _last := Vector2(-1, -1)


func _process(_delta: float) -> void:
	if Input.get_joy_num_touchpads(0) == 0:
		return
	var fingers := Input.get_joy_touchpad_fingers(0)
	if fingers.is_empty():
		_last = Vector2(-1, -1)
		return
	var pos := Input.get_joy_touchpad_finger_position(0, fingers[0])
	if _last.x >= 0.0:
		get_viewport().warp_mouse(get_viewport().get_mouse_position() + (pos - _last) * speed)
	_last = pos
```

This needs a real controller, so it was only checked for syntax here (`--check-only`), not run.

```console
$ godot --headless --no-header --path input --check-only --script touchpad.gd && echo ok
ok
```

### 11.2 Motion sensors: gyro auto-calibration and device orientation

Gamepad gyroscopes and accelerometers became readable in 4.7. Gyros drift: at rest they report a small nonzero rotation. **New in 4.8**, Godot calibrates them automatically while the pad lies still, **on by default**: `Input.set_joy_motion_sensors_auto_calibration_enabled(device, enable)`, `is_joy_motion_sensors_auto_calibration_enabled(device)`. Turn it off if your game runs its own calibration step.

**New in 4.8 (experimental): device orientation** on phones and tablets. `Input.get_device_orientation()` returns a `Quaternion`: the rotation from the device to the world, fused from the device's sensors by the OS. This is what an AR-style "look around by moving the phone" camera needs; before, you had to fuse gravity, gyroscope and magnetometer yourself. It is implemented on Android and iOS and must be enabled with `input_devices/sensors/enable_device_orientation` (default `false`, because it keeps sensors powered). On other platforms it returns the identity, unless you set a value yourself with `Input.set_device_orientation()` to test in the editor.

```gdscript
# file: input/orientation.gd
extends SceneTree


func _init() -> void:
	print("sensor setting: ", ProjectSettings.get_setting("input_devices/sensors/enable_device_orientation"))
	print("orientation on a PC: ", Input.get_device_orientation())
	# Fake a phone turned 90 degrees to the left, for testing:
	Input.set_device_orientation(Quaternion(Vector3.UP, PI / 2))
	var q := Input.get_device_orientation()
	print("faked: ", q, " -> forward is now ", (q * Vector3.FORWARD).snappedf(0.001))
	print("gamepad 0 auto-calibration: ", Input.is_joy_motion_sensors_auto_calibration_enabled(0), " (no gamepad connected)")
	quit()
```

```console
$ godot --headless --no-header --path input --script orientation.gd
sensor setting: false
orientation on a PC: (0, 0, 0, 1)
faked: (0, 0.707107, 0, 0.707107) -> forward is now (-1.0, 0.0, 0.0)
gamepad 0 auto-calibration: false (no gamepad connected)
```

A camera that follows the phone, in a real project, is one line in `_process()`: `camera.quaternion = Input.get_device_orientation()` (plus a fixed correction for your scene's axes).

Also new: `InputEventScreenTouch.long_press` (`true` for a long press, Android and iOS); and the `DisplayServer.orientation_changed` signal now passes a `DisplayServer.SensorOrientation` (`SENSOR_ORIENTATION_UNDEFINED`, `PORTRAIT`, `LANDSCAPE`) instead of an `int` (a break for C#, see [§16.8](#168-smaller-api-breaks)).

### 11.3 Joypads in unfocused windows

When the game window is not focused (the player alt-tabbed to a browser), a gamepad still sent input to the game in 4.7. **New in 4.8**: `input_devices/joypads/ignore_joypad_on_unfocused_application` (also `Input.ignore_joypad_on_unfocused_application` at runtime). When on, joypad buttons, axes, motion sensors and LED changes are ignored and vibration stops while the application is unfocused. The setting's default is `false`, but **new projects** get `true` in `project.godot`. Local-multiplayer games where players use other apps on the same PC, and apps that are meant to be controlled in the background (stream overlays, music visualizers), want it off.

### 11.4 The built-in fullscreen toggle

**New in 4.8:** every Godot game toggles fullscreen with **Alt+Enter** (**Ctrl+Cmd+F** on macOS), the convention of Windows games. It is a normal input action, `ui_toggle_fullscreen` (with a `.macos` override), so players can rebind it in your input settings menu. This applies to **all** projects, upgraded ones included. Control it with:

- the project setting `display/window/size/enable_toggle_fullscreen_shortcut` (default `true`): turn it off if Alt+Enter means something else in your game, or if you already implement your own toggle;
- `Window.fullscreen_shortcut_enabled`: per window at runtime (the main window takes the project setting; other windows default to `false`).

This test presses Alt+Enter twice in a real window:

```gdscript
# file: input/fullscreen.gd
extends SceneTree


func _init() -> void:
	await process_frame
	var keys: PackedStringArray = []
	for e: InputEvent in InputMap.action_get_events(&"ui_toggle_fullscreen"):
		keys.append(e.as_text())
	print("ui_toggle_fullscreen: ", keys, ", shortcut enabled: ", root.fullscreen_shortcut_enabled)
	print("mode: ", _mode())
	for i in 2:
		_press_alt_enter()
		for f in 10:
			await process_frame
		print("after Alt+Enter: ", _mode())
	quit()


func _press_alt_enter() -> void:
	var key := InputEventKey.new()
	key.keycode = KEY_ENTER
	key.alt_pressed = true
	key.pressed = true
	Input.parse_input_event(key)
	var release := key.duplicate() as InputEventKey
	release.pressed = false
	Input.parse_input_event(release)


func _mode() -> String:
	return {Window.MODE_WINDOWED: "windowed", Window.MODE_FULLSCREEN: "fullscreen", Window.MODE_EXCLUSIVE_FULLSCREEN: "exclusive fullscreen"}.get(root.mode, str(root.mode))
```

```console
$ godot --no-header --rendering-driver opengl3 --resolution 320x200 --path input --script fullscreen.gd 2>&1 | grep -v -i v-sync
     at: set_use_vsync (platform/linuxbsd/x11/gl_manager_x11.cpp:372)
ui_toggle_fullscreen: ["Alt+Enter"], shortcut enabled: true
mode: windowed
after Alt+Enter: fullscreen
after Alt+Enter: windowed
```

In a game with a "fullscreen" checkbox in its options menu, connect to the window's `size_changed` signal (or check `get_window().mode` when the menu opens), because the player can now change the mode behind the menu's back.

### 11.5 Display server additions

| Addition | What it does |
|---|---|
| `DisplayServer.send_toast_notification(title, text, image, callback) -> int`, `hide_toast_notification(id)`, constants `NOTIFICATION_ACTIVATED`, `NOTIFICATION_DISMISSED`, `NOTIFICATION_FAILED`, `INVALID_NOTIFICATION_ID` | OS notifications ("toasts") with an image and a callback that tells you whether the user clicked or dismissed it. Implemented on Windows in 4.8 (with icons and actions); other platforms return `INVALID_NOTIFICATION_ID` (-1), as on Linux here |
| `DisplayServer.FEATURE_EMBEDDED` | The display server embeds windows into another process (macOS) |
| `DisplayServer.get_display_cutouts(screen = -1)`, `get_display_safe_area(screen = -1)` | Gained an optional screen argument (compatible change) |
| `DisplayServer.window_set_ime_rect()`, `Window.set_ime_rect()` | See [§5.5](#55-more-gui-additions) |
| `input_devices/compatibility/windows/disable_raw_event_bulk_processing` | Windows: turn off the new bulk processing of raw input events if a device misbehaves |
| `input/ui_graph_delete.macos` | macOS default for deleting nodes in graph editors |

```gdscript
# file: input/toast.gd
extends SceneTree


func _init() -> void:
	var id := DisplayServer.send_toast_notification("Download finished", "Level pack 3 is ready.", null,
		func(result: int) -> void: print("toast result ", result))
	print("toast id: ", id, " (INVALID_NOTIFICATION_ID = ", DisplayServer.INVALID_NOTIFICATION_ID, ")")
	print("safe area of screen 0: ", DisplayServer.get_display_safe_area(0))
	quit()
```

```console
$ godot --headless --no-header --path input --script toast.gd
toast id: -1 (INVALID_NOTIFICATION_ID = -1)
safe area of screen 0: [P: (0, 0), S: (0, 0)]
```

With the headless display server there is no screen, so the safe area is empty. On Windows, `id` is a positive number and the callback receives one of the `NOTIFICATION_*` constants later. That part was not run (no Windows machine here).

### 11.6 Platform notes

**Android.**

- **Android SDK Manager in the editor**: Godot can download and set up the Android SDK and a Java SDK itself (*Setup Android SDK*, *Setup Java SDK*), and stores the paths in the editor settings, instead of you installing Android Studio first. The Gradle build folder (`res://android/build`) is created, and re-created after an engine upgrade, automatically.
- **AAR export**: export the game as an Android library (`.aar`) to embed it in an existing Android app.
- **Breaking: new layout of `res://android/build`.** Project files moved into a `dataLib` module, for example `GodotApp.java` is now `res://android/build/dataLib/src/main/java/com/godot/game/GodotApp.java`, and `res` is `res://android/build/dataLib/src/main/res`. If you customized the build template, see [§16.7](#167-android-build-template-layout).
- New export option `gradle_build/minification` (shrink the Java/Kotlin code with R8), better touch handling, `InputEventScreenTouch.long_press`, AccessKit screen readers.

**Apple.** visionOS module ([§15](#15-xr)); Swift Package Manager dependencies can be declared in `.gdip` plugin files with exact version pinning (`EditorExportPlugin.add_apple_embedded_platform_spm_package()` for export plugins); the macOS export has an architecture selector, and the editor is downloadable separately for Apple Silicon and Intel. CoreAudio sleeps when the game is silent (less battery use).

**Windows.** Toast notifications; the editor shows task progress in the taskbar (also on macOS); Visual Studio 2026 is required for C# ([§14](#14-c-and-net)).

**Web.** The editor debugger can connect to a web export through a `MessagePort` (debug a game running in the browser from the editor); fixes for the sample-based audio driver; WebXR without multiview ([§15](#15-xr)).

**All desktop platforms.** New export option `debug/export_debug_symbols` for Windows, Linux and macOS: write the debug symbols of the export template next to the build, for crash reports with symbol names (see [guide 14](14-export-debugging-performance-and-testing.md)).

## 12. Audio

| Addition | What it does |
|---|---|
| Theme sounds, `audio/buses/gui_theme_bus` | [§6](#6-theme-sounds) |
| `PROPERTY_HINT_AUDIO_BUS` | [§3.3](#33-small-core-additions) |
| CoreAudio (macOS/iOS) sleeps on silence | Lower power use when nothing plays |
| Web: sample-driver fixes | More reliable audio in web exports |
| `AudioEffectInstance._process(src_buffer: const AudioFrame*, dst_buffer: AudioFrame*, frame_count: int)` | The source buffer is now typed `const AudioFrame*` instead of `const void*`. Only GDExtension effects are affected (scripts cannot implement it) |
| `MovieWriter._write_frame(frame_image, audio_frame_block: const int32_t*)` | Same kind of change for custom movie writers in GDExtension |

Audio in depth: [guide 10](10-animation-and-audio.md).

## 13. Editor and editor plugins

### 13.1 Main screens are now docks

The editor's *main screens* (2D, 3D, Script, Game, Asset Store, and those added by plugins) were a separate system from the docks (Scene, FileSystem, Inspector…). 4.6 made docks movable and floating and introduced `EditorDock`; **4.8 turns the main screens into docks too**. A main screen is now an `EditorDock` in the slot `EditorDock.DOCK_SLOT_MAIN_SCREEN`. Users can float a main screen in its own window (for example the script editor on a second monitor: *Make Floating* is now the dock feature), and plugins use one API for both.

The 4.8 API for plugins:

| API | Meaning |
|---|---|
| `EditorDock` | The dock container (a `MarginContainer`): `title`, `icon_name` or `dock_icon`, `default_slot`, `available_layouts`, `closable`, `global`, `dock_shortcut`, `transient`, signals `opened`, `closed` |
| `EditorDock.DOCK_SLOT_MAIN_SCREEN` (11), `DOCK_LAYOUT_MAIN_SCREEN` (8) | **New**: the main screen slot, and the layout flag that allows a dock there |
| `EditorDock.allow_switch_screen` | **New**: when the user selects a node that another main screen handles (2D, 3D), the editor may switch away from this dock |
| `EditorDock._update_layout_and_slot(layout, slot)` | **New** virtual: called when the dock moves (replaces `_update_layout()`, now deprecated) |
| `EditorPlugin.add_dock(dock)`, `remove_dock(dock)` | Add and remove the dock |
| `EditorInterface.get_dock_by_name(name)` | **New**: find a dock by its untranslated title (`"2D"`, `"Scene"`, `"FileSystem"`…) |
| `EditorInterface.is_exiting()` | **New**: `true` while the editor is shutting down (skip expensive cleanup) |
| `_has_main_screen()`, `_make_visible()`, `_get_plugin_name()`, `_get_plugin_icon()`, `EditorInterface.get_editor_main_screen()` | The old main-screen API: deprecated, still works through a compatibility container |
| `ScriptEditor` now inherits `EditorDock` (was `PanelContainer`) | Breaking for code that relied on the base class |

A plugin with a main-screen dock in the 4.8 style, and one in the old style, enabled together in one project:

```ini
; file: editor/project.godot
config_version=5

[application]
config/name="G15 Editor"

[editor_plugins]

enabled=PackedStringArray("res://addons/board/plugin.cfg", "res://addons/legacy_board/plugin.cfg")
```

```ini
; file: editor/addons/board/plugin.cfg
[plugin]

name="Board"
description="A main-screen dock, 4.8 style."
author="G15"
version="1.0"
script="plugin.gd"
```

```gdscript
# file: editor/addons/board/plugin.gd
@tool
extends EditorPlugin

var dock: EditorDock


func _enter_tree() -> void:
	dock = EditorDock.new()
	dock.title = "Board"
	dock.icon_name = &"Node"  # an icon of the editor theme
	dock.available_layouts = EditorDock.DOCK_LAYOUT_MAIN_SCREEN | EditorDock.DOCK_LAYOUT_FLOATING
	dock.default_slot = EditorDock.DOCK_SLOT_MAIN_SCREEN
	var label := Label.new()
	label.text = "Hello from a main-screen dock"
	dock.add_child(label)
	add_dock(dock)
	print("board: found by name: ", EditorInterface.get_dock_by_name("Board") == dock)
	for dock_name: String in ["2D", "3D", "Script", "Game", "Scene", "FileSystem"]:
		var d := EditorInterface.get_dock_by_name(dock_name)
		print("board: dock %-10s %-16s slot %d" % [dock_name, d.get_class(), d.default_slot])
	# Quit the editor after it has finished starting (this is a test).
	get_tree().create_timer(1.0).timeout.connect(get_tree().quit)


func _exit_tree() -> void:
	remove_dock(dock)
	dock.queue_free()
```

```ini
; file: editor/addons/legacy_board/plugin.cfg
[plugin]

name="LegacyBoard"
description="A main screen, 4.7 style."
author="G15"
version="1.0"
script="plugin.gd"
```

```gdscript
# file: editor/addons/legacy_board/plugin.gd
@tool
extends EditorPlugin

var panel: Label


func _has_main_screen() -> bool:
	return true


func _get_plugin_name() -> String:
	return "LegacyBoard"


func _get_plugin_icon() -> Texture2D:
	return EditorInterface.get_editor_theme().get_icon(&"Node", &"EditorIcons")


func _enter_tree() -> void:
	panel = Label.new()
	panel.text = "old-style main screen"
	EditorInterface.get_editor_main_screen().add_child(panel)
	print("legacy_board: main screen container is a ", EditorInterface.get_editor_main_screen().get_class())
	_make_visible(false)


func _make_visible(visible: bool) -> void:
	if panel:
		panel.visible = visible


func _exit_tree() -> void:
	panel.queue_free()
```

To run the editor in a test without touching your real editor settings, point the XDG directories (Linux) to a scratch folder:

```console
$ (XDG_CONFIG_HOME=$PWD/xdg/config XDG_DATA_HOME=$PWD/xdg/data XDG_CACHE_HOME=$PWD/xdg/cache godot --headless -e --path editor; true) 2>&1 | grep -E '^(board|legacy_board)'
board: found by name: true
board: dock 2D         CanvasItemEditor slot 11
board: dock 3D         Node3DEditor     slot 11
board: dock Script     ScriptEditor     slot 11
board: dock Game       EditorDock       slot 11
board: dock Scene      SceneTreeDock    slot 2
board: dock FileSystem FileSystemDock   slot 3
legacy_board: main screen container is a LegacyMainScreenContainer
```

The built-in main screens report `default_slot` 11, `DOCK_SLOT_MAIN_SCREEN`; the Game view is a plain `EditorDock`. The legacy plugin still works: its control is added to a `LegacyMainScreenContainer` that 4.8 creates for compatibility. The same legacy plugin in 4.7:

```console
$ sed -i 's|"res://addons/board/plugin.cfg", ||' editor/project.godot
$ (XDG_CONFIG_HOME=$PWD/xdg/config XDG_DATA_HOME=$PWD/xdg/data XDG_CACHE_HOME=$PWD/xdg/cache godot47 --headless -e --path editor --quit-after 200; true) 2>&1 | grep -E '^(board|legacy_board)'
legacy_board: main screen container is a VBoxContainer
```

In 4.7 the main screen was a plain `VBoxContainer`. Code that walked its children, or assumed that only one main screen is visible at a time, breaks in 4.8 (a dock can float while another main screen is shown). Migrate plugins to `EditorDock` + `DOCK_SLOT_MAIN_SCREEN`; [guide 13](13-csharp-gdextension-and-editor-plugins.md) shows a complete plugin.

### 13.2 Other editor changes

| Area | Change |
|---|---|
| Embedded game view | The *Game* main screen's toolbar chooses **Embedded**, **Floating** or **Disabled** (run in a separate window). **New projects embed the game by default.** In the running game you can now also *move, resize and scale* `CanvasItem`s from the editor (selecting and inspecting arrived in 4.4) |
| Project Manager | Offers the **Project Upgrade Tool** when you open a project from an older version (the tool itself exists since 4.5: **Project → Tools → Upgrade Project Files**) |
| Scene dock | Drag across the eye icons to toggle visibility of many nodes |
| Script editor | The outline is a `Tree`; errors underlined at the exact column; *Rename Symbol (Experimental)* ([§4.4](#44-other-gdscript-changes)); *Find in Files* shows a replace preview, and its extensions are the editor setting `text_editor/behavior/general/find_in_file_extensions` (it was the project setting `editor/script/search_in_file_extensions`) |
| FileSystem dock | Ctrl+scroll zoom; wildcard search with `*` and `?`; *Play Scene* in the context menu |
| Inspector | Some nodes create their required resources when added in the editor (not from code), new resources expand automatically, deprecated properties are grayed out, metadata shows raw names, enum tooltips show the integer value, resources can be copied and pasted (`EditorInspector.get_property_clipboard()`, `set_property_clipboard()`), more compact header |
| 2D / 3D viewports | Redesigned toolbars; 2D gets *View Information* and *View Frametime*; 3D gets a *Textures* menu for streaming ([§9.6](#96-texture-mip-streaming)) |
| Color picker | Defaults to the HSV circle |
| Export dialog | Filter for preset options |
| Import | Option *preserve alpha test coverage* for mipmaps ([§9.5](#95-images-alpha-test-coverage-astc-66-and-compression-profiles)) |
| Localization | Pseudolocalization preview in the editor (the translation preview came in 4.5) |
| Asset Store | Editor setting `asset_store/show_incompatible_assets` |
| Editor settings renamed | `interface/editors/derive_script_globals_by_name` → `docks/scene_tree/derive_script_globals_by_name` |
| New editor settings | `interface/editor/appearance/max_sticky_tree_items`, `interface/editor/docks/main_screen_dock_tab_style`, `text_editor/behavior/diagnostics/enable_tooltips`, `text_editor/help/show_property_setters_and_getters`, `text_editor/theme/highlighting/error_underline_color`, `warning_underline_color` |
| Plugin API additions | `EditorContextMenuPlugin._get_menu_options()`, `EditorExportPreset.resolve_encryption_key()`, `EditorInterface.get_scene_paint_2d()` and the `ScenePaint2DEditor` class (the 2D scene painter of 4.7, which now shows on-screen instructions), `EditorSpinSlider` theme items (`label_bg`, `label_color`, `line_edit_margin`, …) |
| Freelook | Inertia on again by default |

### 13.3 GDExtension

- **Rebuild extensions against the 4.8 API** (godot-cpp's 4.8 branch, or the matching gdext version for Rust). The extension interface stays backwards compatible in principle, but new virtual signatures (`AudioEffectInstance._process`, `MovieWriter._write_frame`, `PhysicsServer3DExtension`, `TextServerExtension._font_validate()` and `_get_short_name()`, `OpenXRExtensionWrapper` additions) need recompiled bindings.
- **Breaking: no shadowing of base-class members.** An extension class can no longer register a method or property with the same name as one of its base class, unless the base member is a virtual (`GDVIRTUAL`) meant to be overridden. Loading such a class fails with `Object 'X' already has member 'Y'`. Rename the member.
- Details and the build setup: [guide 13](13-csharp-gdextension-and-editor-plugins.md).

## 14. C# and .NET

- **.NET 10 is the minimum** (4.7 needed .NET 8). Visual Studio 2026 is required on Windows. Change `<TargetFramework>` in your `.csproj` to `net10.0` (or let the editor do it when it opens the project).
- **`[IgnoreMember]`** (namespace `Godot`): excludes a C# member from being registered as a Godot method or property, so it is invisible to GDScript, the inspector and `Call()`/`Get()`, and costs nothing in the generated glue code. Use it for C#-only helpers, caches, and members with types Godot cannot marshal (which otherwise give source generator warnings).
- **Faster interop** (function pointers instead of delegates for engine calls), and debug builds of `GodotSharp` are now optimized.

```xml
<!-- file: csharp/G15CSharp.csproj -->
<Project Sdk="Godot.NET.Sdk/4.8.0">
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <EnableDynamicLoading>true</EnableDynamicLoading>
  </PropertyGroup>
</Project>
```

```ini
; file: csharp/project.godot
config_version=5

[application]
config/name="G15 CSharp"

[dotnet]

project/assembly_name="G15CSharp"
```

```csharp
// file: csharp/Inventory.cs
using System.Collections.Generic;
using Godot;

public partial class Inventory : Node
{
    public int Gold { get; set; } = 10;

    // C#-only cache: not registered with Godot.
    [IgnoreMember]
    public List<string> Cache { get; } = new();

    public void AddGold(int amount) => Gold += amount;

    [IgnoreMember]
    public void DebugDump() => GD.Print($"Gold: {Gold}, cache: {Cache.Count}");
}
```

```gdscript
# file: csharp/check.gd
extends SceneTree


func _init() -> void:
	var inv: Node = load("res://Inventory.cs").new()
	var methods: PackedStringArray = []
	for m: Dictionary in inv.get_script().get_script_method_list():
		methods.append(m.name)
	print("methods seen by Godot: ", methods)
	inv.AddGold(5)
	print("Gold = ", inv.get("Gold"), ", Cache = ", inv.get("Cache"), ", has DebugDump: ", inv.has_method("DebugDump"))
	inv.free()
	quit()
```

```console
$ cd csharp
$ dotnet build -v q -nologo 2>&1 | grep -E 'error|Build succeeded'
Build succeeded.
$ godot-mono --headless --no-header --path . --script check.gd
methods seen by Godot: ["AddGold"]
Gold = 15, Cache = <null>, has DebugDump: false
$ sed 's/net10.0/net8.0/' G15CSharp.csproj > ../G15CSharp.net8.csproj && mkdir -p ../csharp8 && mv ../G15CSharp.net8.csproj ../csharp8/G15CSharp.csproj && cp Inventory.cs ../csharp8/
$ cd ../csharp8
$ dotnet build -v q -nologo 2>&1 | grep -o 'error NU1202: Package GodotSharp 4.8.0 is not compatible with net8.0.*' | sort -u
error NU1202: Package GodotSharp 4.8.0 is not compatible with net8.0 (.NETCoreApp,Version=v8.0). Package GodotSharp 4.8.0 supports: net10.0 (.NETCoreApp,Version=v10.0)
```

GDScript sees `AddGold` and `Gold`, but not `DebugDump` or `Cache`. The second build shows what a 4.7 project gets after updating the SDK version without changing the target framework. C# in depth, including exports and signals: [guide 13](13-csharp-gdextension-and-editor-plugins.md).

## 15. XR

The XR changes are for headset developers; none of them were run here (no headset). Summary, with exact names:

| Addition | What it does |
|---|---|
| **OpenXR spatial containers**: `OpenXRSpatialContainerExtension`, `OpenXRSpatialContainerSelfRenderingExtension`, `OpenXRSpatialContainerState`; settings `xr/openxr/extensions/spatial_container/enabled`, `bounds`, `bounds_mode` | Run the app as a bounded "volume" next to other apps in shared mixed-reality space (instead of taking over the whole view) |
| **Foveated inset rendering**: `OpenXRFoveatedInsetViewport` (a `SubViewport`), `xr/openxr/create_default_foveated_inset_viewport`; `OpenXRInterface.VIEW_CONFIGURATION_*` (`MONO`, `STEREO`, `STEREO_WITH_INSET`…), `get_active_view_configuration()`, `get_recommended_target_size()`; `OpenXRAPIExtension.get_primary_view_count()` | Headsets with a high-resolution inset display (Varjo-style) render extra views |
| Multi-view cameras: `XRInterface.get_camera_offsets()`, `get_camera_projections()`, `XRServer.TRACKER_CAMERA`, `XRCamera3D.tracker`, `RenderingServer.camera_set_xr_projections()` | Experimental multi-layer projection camera |
| Marker tracking: `OpenXRSpatialMarkerTrackingCapability.MARKER_APRIL_TAG`, `MARKER_ARUCO`, `MARKER_QR_CODE`, `MARKER_MICRO_QR_CODE`, `start_built_in_tracking()`, `stop_built_in_tracking()`, `get_built_in_tracking_state()`; `OpenXRSpatialEntityExtension.TRACKING_*` states; plane tracking: same methods on `OpenXRSpatialPlaneTrackingCapability`, `OpenXRPlaneTracker.get_vertices()`, `get_indices()` | Built-in tracking without writing the spatial-entity plumbing |
| Renamed settings | `xr/openxr/extensions/spatial_entity/enable_marker_tracking` → `.../spatial_entity/marker_tracking/enable`; `enable_builtin_marker_tracking` → `marker_tracking/enable_builtin_for_types`; `april_tag_dict`, `aruco_dict` moved under `marker_tracking/` |
| `OpenXRSpatialEntityExtension.create_spatial_context()` gained a `failed_callback` argument | Compatible for scripts (optional), see [§16.8](#168-smaller-api-breaks) |
| visionOS: settings `xr/visionos/*` (`enable_hand_tracking`, `enable_controller_tracking`, `dynamic_render_quality/*`, `persistent_system_overlays`, `upper_limb_visibility`); export options `application/app_role`, `application/immersion_style`, layered icons, privacy strings (`capabilities/performance_a12` and `performance_gaming_tier` were removed) | Native visionOS immersive apps |
| `xr/openxr/extensions/frame_synthesis/flip_y`, `XRInterface.XR_VRS_TEXTURE_FORMAT_RASTERIZATION_RATE_MAP` | Frame synthesis fix-up, and Metal variable rasterization for foveation |
| WebXR: `WebXRInterface.disable_webxr_layers`; fallback without multiview | Browsers without the WebXR layers / multiview support |
| `OpenXRExtensionWrapper` virtuals `_get_camera_offsets()`, `_get_camera_projections()`, `_set_spatial_container_create_info_and_get_next_pointer()`, `_set_spatial_container_views_locate_info_and_get_next_pointer()`; `OpenXRStructureBase.get_header()` | For extension authors |
| XREAL Aura support | New device support in the OpenXR vendors plugin ecosystem |

## 16. Breaking changes: old code, the 4.8 error, and the fix

Godot's minor releases try hard not to break projects, and 4.8 breaks little. Each item below shows code that worked in 4.7, what 4.8 does with it (run with both binaries), and the fix. One project holds all the examples:

```ini
; file: breaking/project.godot
config_version=5

[application]
config/name="G15 Breaking"
```

### 16.1 Scripts that extend their own inner class

A script could inherit from an inner class declared in the same file. It was an odd pattern (the class depends on something defined inside itself) and it complicated the GDScript compiler, so **4.8 removes it**.

```gdscript
# file: breaking/inner_old.gd
extends Base

class Base:
	extends Node

	func hello() -> String:
		return "hello from Base"
```

```gdscript
# file: breaking/inner_test.gd
extends SceneTree


func _init() -> void:
	var script: Script = load("res://inner_old.gd")
	if script.can_instantiate():
		var node: Node = script.new()
		print("4.7 style works: ", node.hello())
		node.free()
	else:
		print("inner_old.gd cannot be instantiated")
	quit()
```

```console
$ godot47 --headless --no-header --path breaking --script inner_test.gd
4.7 style works: hello from Base
$ godot --headless --no-header --path breaking --script inner_test.gd
SCRIPT ERROR: Parse Error: Could not find base class "Base".
          at: GDScript::reload (res://inner_old.gd:2)
          GDScript backtrace (most recent call first):
              [0] _init (res://inner_test.gd:6)
ERROR: Failed to load script "res://inner_old.gd" with error "Parse error".
   at: load (modules/gdscript/gdscript_resource_format.cpp:50)
   GDScript backtrace (most recent call first):
       [0] _init (res://inner_test.gd:6)
inner_old.gd cannot be instantiated
```

Note that `load()` still returned a `Script` object: a script with a parse error loads as a broken resource, so check `can_instantiate()` (or the error) before calling `new()`.

**Fix:** move the base class to its own file (the clean solution), or extend the inner class *through the file path*, which is still allowed:

```gdscript
# file: breaking/inner_fixed.gd
extends "res://inner_fixed.gd".Base

class Base:
	extends Node

	func hello() -> String:
		return "hello from Base"
```

```gdscript
# file: breaking/inner_test2.gd
extends SceneTree


func _init() -> void:
	var node: Node = load("res://inner_fixed.gd").new()
	print(node.hello())
	node.free()
	quit()
```

```console
$ godot --headless --no-header --path breaking --script inner_test2.gd
hello from Base
```

### 16.2 ClassDB.can_instantiate() and global class names

In 4.7, `ClassDB.can_instantiate()` returned `true` for a `class_name` script, even though `ClassDB.class_exists()` said the class did not exist and `ClassDB.instantiate()` could not create it. 4.8 makes `ClassDB` consistent: it only knows engine and GDExtension classes.

```gdscript
# file: breaking/enemy.gd
class_name Enemy
extends Node3D
```

```gdscript
# file: breaking/classdb_test.gd
extends SceneTree


func _init() -> void:
	print("ClassDB.class_exists(Enemy):    ", ClassDB.class_exists(&"Enemy"))
	print("ClassDB.can_instantiate(Enemy): ", ClassDB.can_instantiate(&"Enemy"))
	quit()
```

```console
$ (godot --headless --path breaking --import; true) >/dev/null 2>&1
$ godot47 --headless --no-header --path breaking --script classdb_test.gd
ClassDB.class_exists(Enemy):    false
ClassDB.can_instantiate(Enemy): true
$ godot --headless --no-header --path breaking --script classdb_test.gd
ClassDB.class_exists(Enemy):    false
ERROR: Cannot get class 'Enemy'.
   at: can_instantiate (core/object/class_db.cpp:834)
   GDScript backtrace (most recent call first):
       [0] _init (res://classdb_test.gd:7)
ClassDB.can_instantiate(Enemy): false
```

(The `--import` step builds the global class list, `.godot/global_script_class_cache.cfg`, which `class_name` lookups need.)

**Fix:** treat script classes as scripts. `ProjectSettings.get_global_class_list()` lists them, with their path and base class; to create one by name, load its script:

```gdscript
# file: breaking/classdb_fixed.gd
extends SceneTree


## Creates an instance of an engine class or a global script class by name.
func create_by_name(class_name_: StringName) -> Object:
	if ClassDB.class_exists(class_name_):  # engine or GDExtension class
		return ClassDB.instantiate(class_name_) if ClassDB.can_instantiate(class_name_) else null
	for info: Dictionary in ProjectSettings.get_global_class_list():
		if info["class"] == class_name_:
			return load(info["path"]).new()
	return null


func _init() -> void:
	var enemy := create_by_name(&"Enemy")
	print(enemy.get_class(), " is Node3D: ", enemy is Node3D, ", script: ", enemy.get_script().resource_path)
	var timer := create_by_name(&"Timer")
	print(timer.get_class())
	enemy.free()
	timer.free()
	quit()
```

```console
$ godot --headless --no-header --path breaking --script classdb_fixed.gd
Node3D is Node3D: true, script: res://enemy.gd
Timer
```

Checking `ClassDB.class_exists()` first also avoids the `ERROR: Cannot get class 'Enemy'.` line that 4.8 prints when `can_instantiate()` is asked about a class it does not know.

### 16.3 Image.compress(): astc_format became profile

The third argument of `Image.compress()` and `compress_from_channels()` was `astc_format: Image.ASTCFormat` (4×4 or 8×8). In 4.8 it is `profile: Image.CompressProfile` ([§9.5](#95-images-alpha-test-coverage-astc-66-and-compression-profiles)). The `ASTCFormat` enum still exists, so old code still *looks* fine.

```gdscript
# file: breaking/astc_old.gd
extends SceneTree


func _init() -> void:
	var img := Image.create_empty(256, 256, false, Image.FORMAT_RGBA8)
	img.fill(Color(0.3, 0.6, 0.9))
	img.compress(Image.COMPRESS_ASTC, Image.COMPRESS_SOURCE_GENERIC, Image.ASTC_FORMAT_8x8)
	print("typed enum:  ", img.get_format() == Image.FORMAT_ASTC_8x8, " (8x8?)")
	quit()
```

```gdscript
# file: breaking/astc_untyped.gd
extends SceneTree


func _init() -> void:
	var img := Image.create_empty(256, 256, false, Image.FORMAT_RGBA8)
	img.fill(Color(0.3, 0.6, 0.9))
	var block_size = 1  # untyped: "ASTC_FORMAT_8x8" stored in a variable or a file
	img.compress(Image.COMPRESS_ASTC, Image.COMPRESS_SOURCE_GENERIC, block_size)
	print("untyped int: format ", img.get_format(), ", 8x8 = ", Image.FORMAT_ASTC_8x8, ", 4x4 = ", Image.FORMAT_ASTC_4x4)
	quit()
```

```console
$ godot47 --headless --no-header --path breaking --script astc_old.gd
typed enum:  true (8x8?)
$ godot --headless --no-header --path breaking --script astc_old.gd
SCRIPT ERROR: Parse Error: Cannot pass a value of type "Image.ASTCFormat" as "Image.CompressProfile".
          at: GDScript::reload (res://astc_old.gd:8)
SCRIPT ERROR: Parse Error: Invalid argument for "compress()" function: argument 3 should be "Image.CompressProfile" but is "Image.ASTCFormat".
          at: GDScript::reload (res://astc_old.gd:8)
ERROR: Failed to load script "res://astc_old.gd" with error "Parse error".
   at: load (modules/gdscript/gdscript_resource_format.cpp:50)
$ godot47 --headless --no-header --path breaking --script astc_untyped.gd
untyped int: format 37, 8x8 = 37, 4x4 = 35
$ godot --headless --no-header --path breaking --script astc_untyped.gd
untyped int: format 35, 8x8 = 37, 4x4 = 35
```

With the enum constant, the 4.8 parser stops with a clear error. With a plain integer, the code runs **silently differently**: `1` meant 8×8 in 4.7 and means `COMPRESS_PROFILE_MAX_QUALITY` (4×4) in 4.8, so the texture is four times larger. **Fix:** pass `Image.COMPRESS_PROFILE_MAX_COMPRESSION` for the old 8×8, `COMPRESS_PROFILE_MAX_QUALITY` for 4×4, or `COMPRESS_PROFILE_AUTOMATIC`; and search the project for `compress(` calls with a third argument.

### 16.4 C#: .NET 10

Covered in [§14](#14-c-and-net), with the real `NU1202` error a `net8.0` project gets. **Fix:** `<TargetFramework>net10.0</TargetFramework>`, install the .NET 10 SDK, and Visual Studio 2026 on Windows (or Rider / VS Code with the .NET 10 SDK). Libraries that your project references must support .NET 10 (most .NET 8 libraries do, because .NET is forward compatible).

### 16.5 Editor plugins: main screens, ScriptEditor, get_editor_main_screen()

Covered in [§13.1](#131-main-screens-are-now-docks). Old main-screen plugins keep working, but `EditorInterface.get_editor_main_screen()` returns a compatibility container, not the real main screen, and `ScriptEditor` now inherits `EditorDock` instead of `PanelContainer`: code that did `EditorInterface.get_script_editor() is PanelContainer`, or used `PanelContainer` theme items on it, must change. **Fix:** move to `EditorDock` with `DOCK_SLOT_MAIN_SCREEN`.

### 16.6 GDExtension: no shadowing of base members

An extension class that registers a method or property whose name already exists in a base class now fails to load with `Object 'X' already has member 'Y'` (unless the base member is a `GDVIRTUAL` meant for overriding). This was never safe (scripts and the editor saw two members with one name), but it was not checked. This could not be run here without building a broken extension; the message is from the official migration guide. **Fix:** rename the member in the extension, and rebuild all extensions against the 4.8 API ([§13.3](#133-gdextension)).

### 16.7 Android build template layout

The Gradle project in `res://android/build` (the *custom build* template, used by plugins and custom Android code) was reorganized around a `dataLib` module:

| 4.7 path | 4.8 path |
|---|---|
| `res://android/build/src/main/java/com/godot/game/GodotApp.java` | `res://android/build/dataLib/src/main/java/com/godot/game/GodotApp.java` |
| `res://android/build/res/` | `res://android/build/dataLib/src/main/res/` |

**Fix:** if you never edited files there, delete `res://android/build` and let 4.8 recreate it (4.8 recreates it automatically when the template is out of date; from the command line, `--install-android-build-template` together with `--export-release` or `--export-debug` does the same). If you edited it, reinstall the template and port your changes into the new paths. Keep custom Android code in Android plugins rather than in the template: plugins survive upgrades. This was not run here (no device), but the file layout is from the official migration guide.

### 16.8 Smaller API breaks

Removed or changed members, from the API diff and the official migration guide. "GDScript: compatible" means existing GDScript code keeps working.

| Change | Who is affected | What to do |
|---|---|---|
| `Node3D._enter_world()` / `_exit_world()` (undocumented virtuals) are no longer called | Scripts that defined them | Use `_notification()` with `NOTIFICATION_ENTER_WORLD` / `NOTIFICATION_EXIT_WORLD` (demo below) |
| `AnimationNodeBlendSpace2D.triangles` removed from the API | C# (GDScript: compatible, the internal property still exists) | Use the blend space's methods (`get_triangle_count()`, `get_triangle_point()`) |
| `DisplayServer.orientation_changed(orientation)` now `SensorOrientation` instead of `int` | C# handlers | Change the parameter type |
| `DisplayServer.get_display_cutouts()`, `get_display_safe_area()` gained `screen = -1` | Nobody (compatible) | — |
| `Image.generate_mipmaps()` gained `preserve_alpha_test_coverage`, `alpha_test_threshold` | Nobody (compatible) | — |
| `Skeleton3D.reset_bone_pose()`, `reset_bone_poses()` gained `reset_bone_skin_scale = false` | Nobody (compatible) | — |
| `RenderingDevice.texture_create_shared_from_slice()` gained `layers` | Nobody (compatible) | — |
| `OpenXRSpatialEntityExtension.create_spatial_context()` gained `failed_callback` | Nobody (compatible) | — |
| `AudioEffectInstance._process()`, `MovieWriter._write_frame()` pointer types | GDExtension | Rebuild |
| `GDScriptTextDocument.codeLens()`, `colorPresentation()`, `foldingRange()` removed | Tools calling the language server's internal object | They were empty stubs: drop the calls |
| `AcceptDialog.title`, `ConfirmationDialog.title`, `FileDialog.title` no longer documented on those classes | Nobody: it is the inherited `Window.title` | — |
| Depth buffer resolved after the transparent pass only when `access_resolved_depth` is `true` | `CompositorEffect`s that read the resolved depth with MSAA | Set `access_resolved_depth = true` on the effect |
| Project setting `editor/script/search_in_file_extensions` removed | Projects that set it | Editor setting `text_editor/behavior/general/find_in_file_extensions` |
| Project settings `xr/openxr/extensions/spatial_entity/{enable_marker_tracking, enable_builtin_marker_tracking, april_tag_dict, aruco_dict}` moved | XR projects | New names under `.../spatial_entity/marker_tracking/` ([§15](#15-xr)) |
| Editor setting `interface/editors/derive_script_globals_by_name` → `docks/scene_tree/derive_script_globals_by_name` | Your editor preferences | Set it again |
| `EditorExportPlatformVisionOS` options `capabilities/performance_a12`, `capabilities/performance_gaming_tier` removed | visionOS exports | Remove them from `export_presets.cfg` |
| `SpinBox.prefix`, `suffix` deprecated | Nobody yet (still work) | `format` ([§5.2](#52-spinbox-format-replaces-prefix-and-suffix)) |
| `EditorInterface.get_editor_main_screen()`, `EditorPlugin._has_main_screen()` and friends, `EditorDock._update_layout()` deprecated | Editor plugins | [§13.1](#131-main-screens-are-now-docks) |

The `_enter_world()` change, run with both versions:

```gdscript
# file: breaking/world_node.gd
extends Node3D


func _enter_world() -> void:  # 4.7 only: undocumented virtual
	print("  _enter_world() called")


func _notification(what: int) -> void:
	if what == NOTIFICATION_ENTER_WORLD:
		print("  NOTIFICATION_ENTER_WORLD received")
```

```gdscript
# file: breaking/world_test.gd
extends SceneTree


func _init() -> void:
	root.add_child.call_deferred(load("res://world_node.gd").new())
	await process_frame
	quit()
```

```console
$ godot47 --headless --no-header --path breaking --script world_test.gd
  _enter_world() called
  NOTIFICATION_ENTER_WORLD received
$ godot --headless --no-header --path breaking --script world_test.gd
  NOTIFICATION_ENTER_WORLD received
```

No error, no warning: in 4.8 the method is simply never called. That is the dangerous kind of break; search your project for `_enter_world` and `_exit_world`.

## 17. Changed defaults: new projects vs existing projects

Godot avoids changing the behaviour of existing projects. When 4.8 introduces a better default, it usually adds the option with its **old** behaviour as the setting's default value, and the **Project Manager writes the new value into `project.godot` when it creates a new project**. So the same engine behaves differently in a project created with 4.7 (upgraded) and in a project created with 4.8.

| Behaviour | Setting | Value if absent (upgraded projects) | New 4.8 projects |
|---|---|---|---|
| Multi-bounce ambient occlusion ([§9.3](#93-multi-bounce-ambient-occlusion)) | `rendering/lights_and_shadows/multi_bounce_occlusion/enabled` | `false` | `true` |
| Ignore joypads while the app is unfocused ([§11.3](#113-joypads-in-unfocused-windows)) | `input_devices/joypads/ignore_joypad_on_unfocused_application` | `false` | `true` |
| Automatic focus navigation ([§5.6](#56-focus-strategy-balloon)) | `gui/common/auto_focus_strategy` | `0` (*Legacy*) | `1` (*Balloon*) |
| Embedded game view in the editor ([§13.2](#132-other-editor-changes)) | The *Game* view toolbar: Embedded / Floating / Disabled (an editor choice, stored with the project's editor metadata, not in `project.godot`) | what you used before | Embedded |

And two changes that apply to **every** project, old and new:

| Behaviour | Setting | Default |
|---|---|---|
| Alt+Enter (Ctrl+Cmd+F on macOS) toggles fullscreen ([§11.4](#114-the-built-in-fullscreen-toggle)) | `display/window/size/enable_toggle_fullscreen_shortcut` | `true` |
| Gamepad gyro auto-calibration ([§11.2](#112-motion-sensors-gyro-auto-calibration-and-device-orientation)) | `Input.set_joy_motion_sensors_auto_calibration_enabled(device, false)` to opt out (code only) | on |

The values that a project actually uses can be printed. Here an "upgraded" project (no lines) and a project with the lines that make it behave like a new 4.8 project:

```gdscript
# file: defaults/show.gd
extends SceneTree

const SETTINGS: PackedStringArray = [
	"rendering/lights_and_shadows/multi_bounce_occlusion/enabled",
	"input_devices/joypads/ignore_joypad_on_unfocused_application",
	"gui/common/auto_focus_strategy",
	"display/window/size/enable_toggle_fullscreen_shortcut",
]


func _init() -> void:
	print(ProjectSettings.get_setting("application/config/name"), ":")
	for s: String in SETTINGS:
		print("  %-62s = %s" % [s, ProjectSettings.get_setting(s)])
	quit()
```

```ini
; file: defaults/upgraded/project.godot
config_version=5

[application]
config/name="G15 Upgraded from 4.7"
```

```ini
; file: defaults/new48/project.godot
config_version=5

[application]
config/name="G15 Like a new 4.8 project"

[gui]

common/auto_focus_strategy=1

[input_devices]

joypads/ignore_joypad_on_unfocused_application=true

[rendering]

lights_and_shadows/multi_bounce_occlusion/enabled=true
```

```console
$ godot --headless --no-header --path defaults/upgraded --script ../show.gd
G15 Upgraded from 4.7:
  rendering/lights_and_shadows/multi_bounce_occlusion/enabled    = false
  input_devices/joypads/ignore_joypad_on_unfocused_application   = false
  gui/common/auto_focus_strategy                                 = 0
  display/window/size/enable_toggle_fullscreen_shortcut          = true
$ godot --headless --no-header --path defaults/new48 --script ../show.gd
G15 Like a new 4.8 project:
  rendering/lights_and_shadows/multi_bounce_occlusion/enabled    = true
  input_devices/joypads/ignore_joypad_on_unfocused_application   = true
  gui/common/auto_focus_strategy                                 = 1
  display/window/size/enable_toggle_fullscreen_shortcut          = true
```

So, to choose:

- **An upgraded project that should get the new 4.8 behaviour**: add the lines of `new48/project.godot` (or set the options in **Project → Project Settings**, *Advanced Settings* on), and pick *Embedded* in the Game view toolbar.
- **A new project that should behave like 4.7**: set `multi_bounce_occlusion/enabled=false`, `ignore_joypad_on_unfocused_application=false`, `auto_focus_strategy=0`.
- **Any project that must not react to Alt+Enter** (for example because Alt+Enter is a game key, or you have your own fullscreen option and want a single code path): `display/window/size/enable_toggle_fullscreen_shortcut=false` in the `[display]` section.

Defaults that changed in **earlier** 4.x versions, and that an old project may still carry, are in [§20](#20-migrating-from-earlier-4x-versions).

## 18. The complete API diff 4.7 → 4.8, by area

This section lists **every** difference between the class references of 4.7.2 and 4.8 (generated with `godot --doctool` from both versions and compared by machine), grouped by area. *(+)* means added, *(−)* removed, *(Δ)* changed signature. Where a section of this guide explains the item, it is linked. 4.8 has **33 new classes**, **no removed classes**, and no newly deprecated classes (deprecations in 4.8 are on members: `SpinBox.prefix`/`suffix`, the main-screen plugin API, `EditorDock._update_layout()`).

### 18.1 New classes

| Area | Classes |
|---|---|
| Core | `FuzzySearch`, `FuzzySearchMatch` ([§3.1](#31-fuzzysearch)) |
| Physics | `PhysicsIntersectRayResult2D/3D`, `PhysicsIntersectPointResult2D/3D`, `PhysicsIntersectShapeResult2D/3D`, `PhysicsCastMotionResult2D/3D`, `PhysicsCollideShapeResult2D/3D`, `PhysicsGetRestInfoResult2D/3D` (12 classes, [§7.1](#71-non-allocating-space-queries)) |
| Animation | `AnimationNodeObserver`, `AnimationNodeObserverBlendSpace`, `AnimationNodeObserverOneShot`, `AnimationNodeObserverTransition` ([§8.2](#82-animation-tree-observers)); `BoneSpaceAdjuster3D` ([§8.4](#84-skeletons-skin-scale-and-bonespaceadjuster3d)) |
| 3D / VFX | `LineBase3D`, `Trail3D` ([§9.1](#91-trail3d)) |
| Textures | `StreamedTexture2D`, `ResourceImporterStreamedTexture`, `TextureStreaming` (singleton) ([§9.6](#96-texture-mip-streaming)) |
| Visual shaders | `VisualShaderGroup`, `VisualShaderNodeGroup`, `VisualShaderNodeGroupInput`, `VisualShaderNodeGroupOutput` ([§10.1](#101-visual-shader-node-groups)) |
| Editor | `ScenePaint2DEditor` ([§13.2](#132-other-editor-changes)) |
| XR | `OpenXRFoveatedInsetViewport`, `OpenXRSpatialContainerExtension`, `OpenXRSpatialContainerSelfRenderingExtension`, `OpenXRSpatialContainerState` ([§15](#15-xr)) |

### 18.2 Core, scripting and global scope

| Class | Change |
|---|---|
| `@GlobalScope` | (+) `PROPERTY_HINT_AUDIO_BUS`; (+) singleton `TextureStreaming` |
| `bool` | (+) operators `<=`, `>=` |
| `Vector2` | (+) `inverse()` |
| `ClassDB` | (+) `is_class_exposed()` |
| `OS` | (+) `get_preferred_locales()` |
| `ResourceLoader` | (+) `get_resource_type()` |
| `HTTPRequest` | (+) `append_to_download_file`, `keep_partial_download` |
| `TextServer` | (+) `get_short_name()`; `TextServerExtension`: (+) `_font_validate()`, `_get_short_name()` |
| `Shader` | (+) `set_include_path()` |
| `GDScriptTextDocument` | (−) `codeLens()`, `colorPresentation()`, `foldingRange()` |
| `Performance` | (+) `RENDER_STREAMING_TEXTURE_MEM_USED` |

All in [§3](#3-core-and-scripting-api) and [§4](#4-gdscript).

### 18.3 GUI

| Class | Change |
|---|---|
| `Control` | (+) `SIZE_MAXIMIZE`; (+) `add_theme_sound_override()`, `get_theme_sound()`, `has_theme_sound()`, `has_theme_sound_override()`, `play_theme_sound()`, `remove_theme_sound_override()` |
| `Window` | (+) `fullscreen_shortcut_enabled`, `set_ime_rect()`; (+) `add_theme_sound_override()`, `get_theme_sound()`, `has_theme_sound()`, `has_theme_sound_override()`, `remove_theme_sound_override()` |
| `Theme` | (+) `DATA_TYPE_SOUND`, `set_sound()`, `get_sound()`, `has_sound()`, `clear_sound()`, `rename_sound()`, `get_sound_list()`, `get_sound_type_list()` |
| `ThemeDB` | (+) `fallback_sound` |
| `Label` | (+) `resize_font_to_fit`, `minimum_font_size`, `maximum_font_size`, `get_rendered_font_size()` |
| `RichTextLabel` | (+) the same four; (+) `resource_access_flags` and `RESOURCE_ACCESS_RESOURCES`, `_USERDATA`, `_FILESYSTEM`, `_PIPE`, `_NETWORK` |
| `SpinBox` | (+) `format`, `plural_format`, `format_auto_translate_mode`; theme (+) `focus_sound`, `pressed_sound`, `pressed_disabled_sound`, `icon_max_width` |
| `TabBar` | (+) `tab_sizing`, `TAB_SIZING_FIT_CONTENT`, `_UNIFORM`, `_JUSTIFY`, `_EXPAND`, `_MAX`; theme (+) `hover_sound`, `pressed_sound`, `pressed_disabled_sound`, `focus_sound`, `drag_started_sound`, `drag_ended_sound` |
| `TabContainer` | (+) `tab_sizing`; theme (+) the same six sounds as `TabBar` |
| `BoxContainer` | (+) `reverse_sort` |
| `BaseButton` | (+) `press()`; theme (+) `click_margin`, `hover_sound`, `pressed_sound`, `pressed_disabled_sound`, `focus_sound` |
| `LineEdit` | theme (+) `text_changed_sound`, `text_change_rejected_sound`, `text_submitted_sound`, `caret_moved_sound`, `caret_move_rejected_sound`, `focus_sound` |
| `TextEdit` | (+) `selection_handle_enabled`; theme (+) `text_changed_sound`, `text_change_rejected_sound`, `caret_moved_sound`, `caret_move_rejected_sound`, `focus_sound` |
| `Slider` | theme (+) `value_changed_sound`, `value_change_rejected_sound`, `drag_started_sound`, `drag_ended_sound`, `focus_sound`, `grabber_max_size`, `tick_max_size` |
| `ScrollBar` | theme (+) `value_changed_sound`, `value_change_rejected_sound`, `drag_started_sound`, `drag_ended_sound`, `icon_max_size` |
| `ScrollContainer` | (+) `SCROLL_HINT_MODE_TOP_AND_BOTTOM`, `_LEFT_AND_RIGHT`, `_TOP`, `_BOTTOM`, `_LEFT`, `_RIGHT`; theme (+) `scrollbar_margin_top`, `_bottom`, `_left`, `_right` |
| `ItemList` | theme (+) `disabled`, `disabled_hovered`, `font_disabled_color`, `font_disabled_hovered_color`, `scrollbar_h_separation`, `scrollbar_margin_top`, `_bottom`, `_left`, `_right`, `focus_sound`, `item_hovered_sound`, `item_selected_sound`, `item_selected_disabled_sound` |
| `Tree` | theme (+) `scroll_max_sticky_items`, `focus_sound`, `item_hovered_sound`, `item_selected_sound` |
| `PopupMenu` | (+) `set_item_indeterminate()`, `is_item_indeterminate()`, property `item_{index}/indeterminate`; theme (+) `indeterminate`, `indeterminate_disabled`, `item_hovered_sound`, `item_activated_sound`, `item_activated_disabled_sound` |
| `MenuButton` | (+) property `popup/item_{index}/indeterminate` |
| `NativeMenu` | (+) `set_item_indeterminate()`, `is_item_indeterminate()` |
| `FoldableContainer` | (+) `get_title_bar_control()`, `get_title_bar_control_count()`; theme (+) `folded_sound`, `expanded_sound`, `focus_sound`, `icon_max_width` |
| `FileDialog` | (+) `drive_selector_enabled`, `filters_enabled`, `navigation_buttons_enabled`, `CUSTOMIZATION_DRIVE_SELECTOR`, `CUSTOMIZATION_FILTERS`, `CUSTOMIZATION_NAVIGATION_BUTTONS`; (−) `title` (now only on `Window`) |
| `AcceptDialog`, `ConfirmationDialog` | (−) `title` (documentation only: the inherited `Window.title` is used) |

Explained in [§5](#5-gui-controls) and [§6](#6-theme-sounds).

### 18.4 Physics

| Class | Change |
|---|---|
| `PhysicsDirectSpaceState2D`, `PhysicsDirectSpaceState3D` | (+) `intersect_ray_into()`, `intersect_point_into()`, `intersect_shape_into()`, `cast_motion_into()`, `collide_shape_into()`, `get_rest_info_into()` |
| `RigidBody2D`, `RigidBody3D` | (+) `get_velocity_at_position()`, `get_velocity_at_local_position()` |
| `Generic6DOFJoint3D` | (+) `FLAG_ENABLE_ANGULAR_MOTOR`, `PARAM_ANGULAR_DRIVE_TORQUE_LIMIT`, `PARAM_LINEAR_DRIVE_FORCE_LIMIT`, `angular_drive_{x,y,z}/torque_limit`, `linear_drive_{x,y,z}/force_limit`, `set_angular_target_rotation()`, `get_angular_target_rotation()`, `clear_angular_target_rotation()`, `has_target_rotation()` |
| `PhysicsServer3D` | (+) `G6DOF_JOINT_FLAG_ENABLE_ANGULAR_MOTOR`, `G6DOF_JOINT_ANGULAR_DRIVE_TORQUE_LIMIT`, `G6DOF_JOINT_LINEAR_DRIVE_FORCE_LIMIT`, `generic_6dof_joint_set_angular_target_rotation()`, `generic_6dof_joint_get_angular_target_rotation()` |
| `PhysicsServer3DExtension` | (+) `_generic_6dof_joint_set_angular_target_rotation()`, `_generic_6dof_joint_get_angular_target_rotation()` |
| `SoftBody3D` | (+) `point_count` |
| `PhysicalBone3D` | (+) `get_joint_rid()` |

Explained in [§7](#7-physics).

### 18.5 Animation and skeletons

| Class | Change |
|---|---|
| `Animation` | (+) `INTERPOLATION_MAKIMA`, `INTERPOLATION_MAKIMA_ANGLE` |
| `AnimationPlayer` | (+) `clear_cache_on_stop` |
| `Skeleton3D` | (+) `set_bone_skin_scale()`, `get_bone_skin_scale()`; (Δ) `reset_bone_pose(bone, reset_bone_skin_scale = false)`, `reset_bone_poses(reset_bone_skin_scale = false)` |
| `RetargetModifier3D` | (+) `copy_bone_skin_scale` |
| `CopyTransformModifier3D`, `ConvertTransformModifier3D` | (+) `set_global()`, `is_global()` |
| `LookAtModifier3D` | (+) `use_rest_for_limitation` |
| `IterateIK3D` | (+) `set_joint_use_rest_for_limitation()`, `is_joint_using_rest_for_limitation()` |
| `ModifierBoneTarget3D`, `SpringBoneCollision3D` | (+) `physics_interpolation_mode` (now documented as an override) |
| `AnimationNodeBlendSpace2D` | (−) `triangles` (from the documented API) |

Explained in [§8](#8-animation).

### 18.6 Rendering, 3D and images

| Class | Change |
|---|---|
| `Light3D` | (+) `shadow_contact_shadows_allow`, `shadow_contact_shadows_blur`, `PARAM_CONTACT_SHADOW_BLUR` |
| `LightmapGI` | (+) `specular_intensity`, `BAKE_ERROR_TEXTURE_EXCEEDS_DEVICE_LIMIT` |
| `BaseMaterial3D` | (+) `particles_anim_enabled`, `FEATURE_PARTICLES_ANIMATION` |
| `ParticleProcessMaterial` | (+) `particle_flag_preserve_color`, `PARTICLE_FLAG_PRESERVE_COLOR` |
| `BlitMaterial` | (+) `BLEND_MODE_PREMULTIPLIED_ALPHA` |
| `Mesh` | (+) `ARRAY_FLAG_USE_STORAGE_BUFFER` |
| `GridMap` | (+) `debug_show_octants`, `debug_octant_color` |
| `MeshLibrary` | (+) `set_item_category()`, `get_item_category()`; properties `item/{index}/category`, `/mesh`, `/mesh_cast_shadow`, `/mesh_transform`, `/name`, `/navigation_layers`, `/navigation_mesh`, `/navigation_mesh_transform`, `/preview`, `/shapes` (newly documented) |
| `Image` | (+) `FORMAT_ASTC_6x6`, `FORMAT_ASTC_6x6_HDR`, `COMPRESS_PROFILE_AUTOMATIC`, `_MAX_QUALITY`, `_COMPRESSED`, `_MAX_COMPRESSION`, `_MAX`; (Δ) `generate_mipmaps(renormalize, preserve_alpha_test_coverage, alpha_test_threshold)`; (Δ) `compress()`/`compress_from_channels()`: `astc_format` → `profile` |
| `RenderingServer` | (+) `ARRAY_FLAG_USE_STORAGE_BUFFER`, `LIGHT_PARAM_CONTACT_SHADOW_BLUR`, `light_set_allow_contact_shadows()`, `camera_set_xr_projections()`, `mesh_surface_get_vertex_buffer_rd_rid()`, `mesh_surface_get_attribute_buffer_rd_rid()`, `mesh_surface_get_skin_buffer_rd_rid()`, `mesh_surface_get_index_buffer_rd_rid()`, `texture_replace_compatible()` |
| `RenderingDevice` | (+) `SUPPORTS_RASTERIZATION_RATE_MAP`, `TEXTURE_SLICE_2D_ARRAY`, `texture_get_nearest_supported_samples()`; (Δ) `texture_create_shared_from_slice()` gains `layers` |
| `ResourceImporterTexture` | (+) `compress/high_quality_mode`, `mipmaps/preserve_alpha_test_coverage`, `mipmaps/alpha_test_threshold` |
| `ResourceImporterLayeredTexture` | (+) `compress/high_quality_mode` |
| `ResourceImporterScene` | (+) `mesh_library/create_categories_from_hierarchy` |
| `MovieWriter` | (Δ) `_write_frame(frame_image, audio_frame_block: const int32_t*)` |

Explained in [§9](#9-3d-and-rendering).

### 18.7 Input, display and audio

| Class | Change |
|---|---|
| `Input` | (+) `get_device_orientation()`, `set_device_orientation()`, `get_joy_num_touchpads()`, `get_joy_touchpad_fingers()`, `get_joy_touchpad_finger_position()`, `get_joy_touchpad_finger_pressure()`, `set_joy_motion_sensors_auto_calibration_enabled()`, `is_joy_motion_sensors_auto_calibration_enabled()` |
| `InputEventScreenTouch` | (+) `long_press` |
| `DisplayServer` | (+) `FEATURE_EMBEDDED`, `INVALID_NOTIFICATION_ID`, `NOTIFICATION_ACTIVATED`, `NOTIFICATION_DISMISSED`, `NOTIFICATION_FAILED`, `SENSOR_ORIENTATION_UNDEFINED`, `_PORTRAIT`, `_LANDSCAPE`, `send_toast_notification()`, `hide_toast_notification()`, `window_set_ime_rect()`; (Δ) `get_display_cutouts(screen)`, `get_display_safe_area(screen)` |
| `AudioEffectInstance` | (Δ) `_process(src_buffer: const AudioFrame*, …)` (was `const void*`) |

Explained in [§11](#11-input-display-and-platforms) and [§12](#12-audio).

### 18.8 Editor and export

| Class | Change |
|---|---|
| `EditorDock` | (+) `DOCK_SLOT_MAIN_SCREEN`, `DOCK_LAYOUT_MAIN_SCREEN`, `allow_switch_screen`, `_update_layout_and_slot()` |
| `EditorInterface` | (+) `get_dock_by_name()`, `get_scene_paint_2d()`, `is_exiting()` |
| `EditorInspector` | (+) `get_property_clipboard()`, `set_property_clipboard()` |
| `EditorContextMenuPlugin` | (+) `_get_menu_options()` |
| `EditorNode3DGizmo` | (+) `is_selected()` |
| `EditorSpinSlider` | theme (+) `label_bg`, `label_color`, `line_edit_margin`, `line_edit_margin_empty`, `read_only_label_color` |
| `EditorExportPlugin` | (+) `add_apple_embedded_platform_spm_package()` |
| `EditorExportPreset` | (+) `resolve_encryption_key()` |
| `EditorExportPlatformAndroid` | (+) `gradle_build/minification` |
| `EditorExportPlatformWindows`, `EditorExportPlatformLinuxBSD`, `EditorExportPlatformMacOS` | (+) `debug/export_debug_symbols` |
| `EditorExportPlatformVisionOS` | (+) `application/app_role`, `application/immersion_style`, `icons/icon_back_layer_1024x1024`, `icons/icon_middle_layer_1024x1024`, `icons/icon_front_layer_1024x1024`, `privacy/hand_tracking_usage_description` (+ `_localized`), `privacy/accessory_tracking_usage_description` (+ `_localized`); (−) `capabilities/performance_a12`, `capabilities/performance_gaming_tier` |
| `EditorSettings` | (+) `asset_store/show_incompatible_assets`, `docks/scene_tree/derive_script_globals_by_name`, `interface/editor/appearance/max_sticky_tree_items`, `interface/editor/docks/main_screen_dock_tab_style`, `text_editor/behavior/diagnostics/enable_tooltips`, `text_editor/behavior/general/find_in_file_extensions`, `text_editor/help/show_property_setters_and_getters`, `text_editor/theme/highlighting/error_underline_color`, `text_editor/theme/highlighting/warning_underline_color`; (−) `interface/editors/derive_script_globals_by_name` |
| `ScriptEditor` | base class `PanelContainer` → `EditorDock` (from the migration guide; not visible as a member change) |

Explained in [§13](#13-editor-and-editor-plugins) and [§11.6](#116-platform-notes).

### 18.9 XR

| Class | Change |
|---|---|
| `OpenXRInterface` | (+) `VIEW_CONFIGURATION_UNSET`, `_UNKNOWN`, `_MONO`, `_STEREO`, `_STEREO_WITH_INSET`, `get_active_view_configuration()`, `get_recommended_target_size()` |
| `OpenXRAPIExtension` | (+) `get_primary_view_count()` |
| `OpenXRExtensionWrapper` | (+) `_get_camera_offsets()`, `_get_camera_projections()`, `_set_spatial_container_create_info_and_get_next_pointer()`, `_set_spatial_container_views_locate_info_and_get_next_pointer()` |
| `OpenXRPlaneTracker` | (+) `get_vertices()`, `get_indices()` |
| `OpenXRSpatialEntityExtension` | (+) `TRACKING_ENABLED`, `TRACKING_NOT_ACTIVE`, `TRACKING_NO_PERMISSION`, `TRACKING_SETTING_UP`, `TRACKING_SETUP_FAILED`, `TRACKING_UNSUPPORTED_CAPABILITY`; (Δ) `create_spatial_context()` gains `failed_callback` |
| `OpenXRSpatialMarkerTrackingCapability` | (+) `MARKER_APRIL_TAG`, `MARKER_ARUCO`, `MARKER_QR_CODE`, `MARKER_MICRO_QR_CODE`, `start_built_in_tracking()`, `stop_built_in_tracking()`, `get_built_in_tracking_state()` |
| `OpenXRSpatialPlaneTrackingCapability` | (+) `start_built_in_tracking()`, `stop_built_in_tracking()`, `get_built_in_tracking_state()` |
| `OpenXRStructureBase` | (+) `get_header()` |
| `XRInterface` | (+) `XR_VRS_TEXTURE_FORMAT_RASTERIZATION_RATE_MAP`, `get_camera_offsets()`, `get_camera_projections()`; `XRInterfaceExtension`: (+) `_get_camera_offsets()`, `_get_camera_projections()` |
| `XRServer` | (+) `TRACKER_CAMERA`, `get_camera_offsets()`, `get_camera_projections()` |
| `XRCamera3D` | (+) `tracker`, `process_mode` (documented override) |
| `WebXRInterface` | (+) `disable_webxr_layers` |

Explained in [§15](#15-xr).

### 18.10 Project settings

Members of `ProjectSettings`.

Added (37):

| Area | Settings |
|---|---|
| Audio | `audio/buses/gui_theme_bus` |
| GDScript | `debug/gdscript/warnings/onready_with_cast` |
| Display / GUI | `display/window/size/enable_toggle_fullscreen_shortcut`, `gui/common/auto_focus_strategy`, `gui/fonts/compatibility/msdf_legacy_scaling` |
| Input | `input/ui_toggle_fullscreen`, `input/ui_toggle_fullscreen.macos`, `input/ui_graph_delete.macos`, `input_devices/compatibility/windows/disable_raw_event_bulk_processing`, `input_devices/sensors/enable_device_orientation` |
| Rendering | `rendering/lights_and_shadows/contact_shadow/enabled`, `…/contact_shadow/shadow_length`, `…/contact_shadow/surface_thickness`, `rendering/lights_and_shadows/multi_bounce_occlusion/enabled`, `rendering/limits/opengl/max_decals` |
| Texture streaming | `rendering/textures/streaming/enabled`, `min_lod`, `max_lod`, `memory_budget_enabled`, `memory_budget_mb`, `max_ops_per_second`, `inactivity_decay_rate_ms` |
| XR | `xr/openxr/create_default_foveated_inset_viewport`, `xr/openxr/extensions/frame_synthesis/flip_y`, `xr/openxr/extensions/spatial_container/enabled`, `…/spatial_container/bounds`, `…/spatial_container/bounds_mode`, `xr/openxr/extensions/spatial_entity/marker_tracking/enable`, `…/marker_tracking/enable_builtin_for_types`, `…/marker_tracking/april_tag_dict`, `…/marker_tracking/aruco_dict`, `xr/visionos/dynamic_render_quality/enable`, `xr/visionos/dynamic_render_quality/maximum_quality`, `xr/visionos/enable_controller_tracking`, `xr/visionos/enable_hand_tracking`, `xr/visionos/persistent_system_overlays`, `xr/visionos/upper_limb_visibility` |

`input_devices/joypads/ignore_joypad_on_unfocused_application` is not in this list because the setting itself is older; what changed in 4.8 is its value in new projects ([§17](#17-changed-defaults-new-projects-vs-existing-projects)).

Removed (5): `editor/script/search_in_file_extensions` (now an editor setting), `xr/openxr/extensions/spatial_entity/april_tag_dict`, `…/aruco_dict`, `…/enable_builtin_marker_tracking`, `…/enable_marker_tracking` (moved under `marker_tracking/`).

## 19. Migrating from 4.7 to 4.8, step by step

A checklist for an existing 4.7 project. Most projects need only steps 1–3 and 9; the others apply if you use the feature.

1. **Commit everything** to version control (or copy the project folder). Opening the project in 4.8 re-imports assets and may re-save scenes and resources in the newer format; 4.7 may not read them afterwards. Close the 4.7 editor first.

2. **Update the tooling**: install the 4.8 editor and the 4.8 export templates (**Editor → Manage Export Templates**, or unpack `Godot_v4.8-stable_export_templates.tpz` into `~/.local/share/godot/export_templates/4.8.stable/` on Linux, `%APPDATA%\Godot\export_templates\4.8.stable\` on Windows). Update CI images that download a fixed Godot version.

3. **Open the project in the 4.8 Project Manager.** It detects the older version and offers the **Project Upgrade Tool** (also in the editor later: **Project → Tools → Upgrade Project Files…**). The tool re-saves every scene and resource with the current format, so that the files change *once*, in one commit, instead of a few at a time whenever you happen to save them. Commit that result separately from your own changes, with a message like "Upgrade project files to Godot 4.8", so that the diff of real changes stays readable.

4. **Fix the scripts.** Open the script editor and look at the errors and warnings (or run your project's tests headless). The usual suspects in 4.8:
   - scripts that `extend` their own inner class ([§16.1](#161-scripts-that-extend-their-own-inner-class));
   - `Image.compress()` with a third argument ([§16.3](#163-imagecompress-astc_format-became-profile));
   - `ClassDB.can_instantiate()` on `class_name` scripts ([§16.2](#162-classdbcan_instantiate-and-global-class-names));
   - methods named `_enter_world` / `_exit_world` ([§16.8](#168-smaller-api-breaks));
   - many new `STANDALONE_EXPRESSION` warnings where strings were used as comments ([§4.1](#41-strings-used-as-comments-the-standalone-expression-warning)), and `ONREADY_WITH_CAST` warnings ([§4.2](#42-the-onready_with_cast-warning)).

   A quick check of all scripts from the command line (with warnings raised to errors temporarily, as in [§4.1](#41-strings-used-as-comments-the-standalone-expression-warning), if you want them listed):

   ```console
   $ # skip-test (example for your own project)
   $ find . -name '*.gd' -not -path './.godot/*' -not -path './addons/*' | while read -r f; do godot --headless --no-header --path . --check-only --script "${f#./}" >/dev/null 2>&1 || echo "FAILS: $f"; done
   ```

5. **C# projects**: install the .NET 10 SDK (and Visual Studio 2026 on Windows), set `<TargetFramework>net10.0</TargetFramework>` and `Sdk="Godot.NET.Sdk/4.8.0"` in the `.csproj`, update NuGet packages that you reference, rebuild ([§14](#14-c-and-net)). Consider `[IgnoreMember]` on C#-only members.

6. **Android with the custom build template**: reinstall the build template and move customizations to the new `dataLib` layout ([§16.7](#167-android-build-template-layout)); try the editor's Android SDK Manager if you set up a new machine.

7. **Editor plugins** (your own and those in `addons/`): update third-party addons to their 4.8 versions; for your own main-screen plugins, move from `_has_main_screen()` / `get_editor_main_screen()` to an `EditorDock` with `DOCK_SLOT_MAIN_SCREEN` ([§13.1](#131-main-screens-are-now-docks)).

8. **GDExtensions**: rebuild against the 4.8 API (godot-cpp `4.8` branch, or the matching gdext release), set `compatibility_minimum = "4.8"` in the `.gdextension` file if you use 4.8-only API, and rename members that shadow base-class members ([§16.6](#166-gdextension-no-shadowing-of-base-members)).

9. **Decide about the new defaults** ([§17](#17-changed-defaults-new-projects-vs-existing-projects)): the Alt+Enter fullscreen shortcut is active in every project; choose whether you want multi-bounce AO, the Balloon focus strategy and ignoring unfocused joypads.

10. **Test**: run the game, play through menus with keyboard and gamepad (focus strategy), check 3D scenes for lighting differences, export for each platform and run the exports (export templates changed too), and run your automated tests ([guide 14](14-export-debugging-performance-and-testing.md)).

11. **Adopt new features** when convenient: `Label.resize_font_to_fit` instead of custom fitting code, `BaseButton.press()` in UI tests, theme sounds instead of signal glue, `_into` physics queries in hot loops, Makima for hand-keyed animation, `Trail3D` instead of particle trails, `SpinBox.format` instead of `prefix`/`suffix`.

To go **back** to 4.7 after an upgrade: check out the commit from step 1. Do not open a project saved by 4.8 in 4.7 and expect it to work.

## 20. Migrating from earlier 4.x versions

If your project is on 4.0–4.6, upgrade one step at a time in your head, but in one go in practice: open it with 4.8, run the Project Upgrade Tool, and then go through the items of every version between yours and 4.8. The official migration pages list every API change with its compatibility for GDScript and C# (source and binary). The items that a typical game project hits:

**4.0 → 4.1** (July 2023)

- GDExtension: extensions must be rebuilt (`compatibility_minimum = 4.1` in the `.gdextension` file); the entry point signature changed.
- `Area2D.priority` / `Area3D.priority` became `int`; `PhysicsDirectSpaceState2D/3D.collide_shape()` returns an array of points.
- Navigation: `NavigationAgent2D/3D` avoidance was rewritten: `set_velocity()` became the `velocity` property, `NavigationAgent3D.agent_height_offset` → `path_height_offset`, `ignore_y` removed; server `agent_set_callback()` → `agent_set_avoidance_callback()`.
- `EditorInterface` now inherits `Object` (not `Node`).
- Behaviour: a `SubViewportContainer` must have `mouse_filter` *Stop* or *Pass* for input to reach its `SubViewport`; physics picking now marks input events as handled.

**4.1 → 4.2** (November 2023)

- The **mesh format changed** (vertex compression): the editor offers to upgrade mesh surfaces (*Restart & Upgrade*); **Project → Tools → Upgrade Mesh Surfaces** does it later. Commit first.
- `AnimationPlayer` and `AnimationTree` got the common base `AnimationMixer`: `playback_active` → `active`, `method_call_mode` → `callback_mode_method`, `playback_process_mode` → `callback_mode_process`, `AnimationTree.process_callback` → `callback_mode_process`; the `animation_finished`/`animation_started` signals moved to `AnimationMixer` (C# breaks).
- `TileMap.cell_quadrant_size` → `rendering_quadrant_size`; `GraphEdit`/`GraphNode` reworked (`GraphElement`).
- `Font.set_fallbacks()` → the `fallbacks` property.

**4.2 → 4.3** (August 2024)

- **TileMap layers became `TileMapLayer` nodes** (the `TileMap` node is deprecated; the editor converts a TileMap with *Extract TileMap layers as individual TileMapLayer nodes*).
- **Reverse-Z depth buffer**: custom shaders that read `DEPTH` or write depth may need changes.
- `Skeleton3D.bone_pose_changed` → `skeleton_updated`; `BoneAttachment3D.on_bone_pose_update` → `on_skeleton_update`; the new `SkeletonModifier3D` system.
- Behaviour: Android permissions are no longer requested automatically (`OS.request_permission()`); default font outline color is black; `Node.auto_translate` deprecated for `auto_translate_mode`; binary serialization of scripted objects and typed arrays changed; the multiplayer caching protocol changed (4.3 peers do not talk to 4.2 peers).

**4.3 → 4.4** (March 2025)

- **`.uid` files**: every script and shader gets a `.uid` file next to it (universal UID support). Commit them to version control; move files from the editor (or move the `.uid` with them).
- `@export_file` stores `uid://` paths when set in the inspector (use `@export_file_path`, 4.5, for plain paths).
- `FileAccess.store_*()` methods return `bool` (C# binary break).
- **Jolt Physics** is available as a built-in 3D engine (`physics/3d/physics_engine`); CSG uses the Manifold library (non-manifold meshes not supported).
- Behaviour: `Curve` enforces its value range (adjust `min_value`/`max_value` if points are outside 0–1); Android sensor events are off by default (*Input Devices → Sensors*).

**4.4 → 4.5** (September 2025)

- **`Resource.duplicate(true)` only duplicates internal (embedded) resources**; use `duplicate_deep(Resource.DEEP_DUPLICATE_ALL)` for the old deep copy.
- `Node.get_rpc_config()` → `get_node_rpc_config()`; `JSONRPC.set_scope()` → `set_method()`.
- TileMapLayer physics **chunking** is on by default (`physics_quadrant_size`; set it to 1 for the old per-cell bodies); `get_coords_for_body_rid()` returns different values.
- Navigation regions update asynchronously by default (`navigation/world/region_use_async_iterations`).
- C# Android exports need .NET 9 at least.

**4.5 → 4.6** (January 2026)

- **New projects use Jolt Physics** for 3D and **Direct3D 12** on Windows.
- **Glow defaults changed** (blend mode *Screen*, lower intensity, different levels): an `Environment` that relied on the old defaults looks much brighter; set the values explicitly.
- `.tscn` files no longer write `load_steps` and store unique node IDs: re-saving produces big diffs once (use **Project → Tools → Upgrade Project Files**).
- `MeshInstance3D.skeleton` default became empty instead of `".."` (restore with `animation/compatibility/default_parent_skeleton_in_mesh_instance_3d`).
- `AnimationPlayer.current_animation`, `assigned_animation`, `autoplay` became `StringName` (C# break); `StreamPeerTCP` methods moved to the new `StreamPeerSocket` base.

**4.6 → 4.7** (June 2026)

- **New projects use the `canvas_items` stretch mode with `expand` aspect** (`display/window/stretch/mode`, `aspect`).
- Input: mouse and keyboard events have the device IDs `InputEvent.DEVICE_ID_MOUSE` / `DEVICE_ID_KEYBOARD` instead of 0.
- GDScript: assigning an element of a packed-array property no longer calls the property's setter for the whole array; an override of a method with a typed return must return explicitly (`return null`).
- `AudioStreamPlayer.area_mask` default changed from 1 to 0 (affects `Area` audio bus overrides); Jolt `WorldBoundaryShape3D` plane sign and `SoftBody3D` mass changed.
- `RichTextLabel.add_image()` size arguments are `float` with `width_unit`/`height_unit`; `Animation.length` is `double` in C#; `LookAtModifier3D.relative` default false; minimum macOS 11.
- C# minimum .NET 8.

**4.7 → 4.8**: this guide ([§16](#16-breaking-changes-old-code-the-48-error-and-the-fix), [§17](#17-changed-defaults-new-projects-vs-existing-projects), [§19](#19-migrating-from-47-to-48-step-by-step)).

The official pages: `https://docs.godotengine.org/en/latest/tutorials/migrating/upgrading_to_godot_4.N.html` for N = 1 … 8 (see [Official references](#26-official-references)).

## 21. Migrating from Godot 3.x

Godot 4 was a rewrite of large parts of the engine (renderer, physics, GDScript 2.0, a new scene format version). A 3.x project does not open as-is: it must be **converted**. Godot 4 includes a converter that handles the mechanical part: renamed classes, properties, many methods, annotations and some syntax. The rest is manual.

### 21.1 Before you start

- Upgrade the project to the **latest stable 3.x** release first (3.6 as of December 2026; 3.7 is in beta) and make it run without errors there.
- In 3.x, replace the `Tween` **node** with `create_tween()` and the OS time functions with the `Time` singleton (both exist in 3.5+ and are what 4.x uses), and rename `.shader` files to `.gdshader`.
- **Back up or commit.** The converter edits files in place and makes no backup.
- Expect real work. For anything bigger than a game jam project, budget days, not minutes.

### 21.2 The converter on a small 3.x project

A small 3.x project, written by hand in the 3.x format: `config_version=4`, scenes in `format=2`, GDScript 1.0 syntax.

```ini
; file: old3/project.godot
config_version=4

[application]

config/name="G15 Old Game"
run/main_scene="res://player.tscn"

[display]

window/size/width=640
window/size/height=360

[rendering]

quality/driver/driver_name="GLES2"
```

```gdscript
# file: old3/player.gd
tool
extends KinematicBody2D

signal hit(damage)

export var speed = 200.0
export(int, 0, 100) var health = 100 setget set_health
onready var sprite = $Sprite

var velocity = Vector2()

func _ready():
	connect("hit", self, "_on_hit")
	$Timer.connect("timeout", self, "_on_timer_timeout", [42])
	yield(get_tree().create_timer(0.5), "timeout")
	print("ready, rotation_degrees: ", rotation_degrees)

func _physics_process(delta):
	velocity.x = Input.get_action_strength("ui_right") - Input.get_action_strength("ui_left")
	velocity = move_and_slide(velocity * speed, Vector2.UP)
	if is_on_floor():
		sprite.flip_h = velocity.x < 0
	update()

func set_health(value):
	health = clamp(value, 0, 100)
	emit_signal("hit", 100 - health)

func _on_hit(damage):
	print("hit for ", damage)

func _on_timer_timeout(code):
	var file = File.new()
	file.open("user://log.txt", File.WRITE)
	file.store_line(str(code, " ", OS.get_ticks_msec()))
	file.close()
	var enemy = preload("res://enemy.tscn").instance()
	add_child(enemy)
	if not get_children().empty():
		print(get_tree().get_nodes_in_group("enemies").size())
```

```ini
; file: old3/player.tscn
[gd_scene load_steps=3 format=2]

[ext_resource path="res://player.gd" type="Script" id=1]

[sub_resource type="RectangleShape2D" id=1]
extents = Vector2( 16, 24 )

[node name="Player" type="KinematicBody2D"]
script = ExtResource( 1 )

[node name="Sprite" type="Sprite" parent="."]

[node name="CollisionShape2D" type="CollisionShape2D" parent="."]
shape = SubResource( 1 )

[node name="Timer" type="Timer" parent="."]
autostart = true

[node name="Light" type="Light2D" parent="."]

[node name="Spot" type="Position2D" parent="."]
```

```ini
; file: old3/enemy.tscn
[gd_scene format=2]

[node name="Enemy" type="Spatial"]

[node name="Mesh" type="MeshInstance" parent="."]
```

The converter has two command-line modes. **`--validate-conversion-3to4`** only reports what it would change; **`--convert-3to4`** changes the files. Both take two optional arguments, the maximum file size in kB and the maximum number of lines (defaults 4000 kB and 100 000 lines; bigger files are skipped). The same conversion is offered by the Project Manager when you open a 3.x project (*Convert Full Project*).

```console
$ cp -r old3 old3-original
$ godot --headless --no-header --path old3 --validate-conversion-3to4 2>&1 | grep -v ' took '
Starting checking if project conversion can be done.
Checking for conversion - 1/4 file - "project.godot" with size - 0 KB
		Line(11), window/size/width -> window/size/viewport_width  -  LINE """ window/size/width=640 """
		Line(12), window/size/height -> window/size/viewport_height  -  LINE """ window/size/height=360 """
Checking for conversion - 2/4 file - "player.gd" with size - 1 KB
ERROR: PCRE2 Error: unknown substring
   at: sub (core/string/regex.cpp:358)
ERROR: PCRE2 Error: unknown substring
   at: sub (core/string/regex.cpp:358)
		Line(3), KinematicBody2D -> CharacterBody2D  -  LINE """ extends KinematicBody2D """
		Line(9), Sprite -> Sprite2D  -  LINE """ onready var sprite = $Sprite """
		Line (1) - FULL LINES - """ export(int, 0, 100) var health = 100 setget set_health """  =====>  """ export var health = 100: set = set_health """
		Line (1) - FULL LINES - """ connect("hit", self, "_on_hit") """  =====>  """ connect("hit", Callable(self, "_on_hit")) """
		Line (1) - FULL LINES - """ $Timer.connect("timeout", self, "_on_timer_timeout", [42]) """  =====>  """ $Timer.connect("timeout", Callable(self, "_on_timer_timeout").bind(42)) """
		Line (1) - FULL LINES - """ yield(get_tree().create_timer(0.5), "timeout") """  =====>  """ await get_tree().create_timer(0.5).timeout """
		Line (1) - FULL LINES - """ velocity = move_and_slide(velocity * speed, Vector2.UP) """  =====>  """ set_velocity(velocity * speed)	set_up_direction(Vector2.UP)	move_and_slide()	velocity = velocity """
		Line (1) - FULL LINES - """ file.store_line(str(code, " ", OS.get_ticks_msec())) """  =====>  """ file.store_line(str(code, " ", Time.get_ticks_msec())) """
		Line (1) - FULL LINES - """ var enemy = preload("res://enemy.tscn").instance() """  =====>  """ var enemy = preload("res://enemy.tscn").instantiate() """
		Line (1) - FULL LINES - """ if not get_children().empty(): """  =====>  """ if not get_children().is_empty(): """
		Line(2), tool -> @tool  -  LINE """ @tool """
		Line(7), export -> @export  -  LINE """ @export var speed = 200.0 """
		Line(8), export -> @export  -  LINE """ @export var health = 100: set = set_health """
Checking for conversion - 3/4 file - "player.tscn" with size - 0 KB
		Line(9), KinematicBody2D -> CharacterBody2D  -  LINE """ [node name="Player" type="KinematicBody2D"] """
		Line(12), Sprite -> Sprite2D  -  LINE """ [node name="Sprite" type="Sprite" parent="."] """
		Line(20), Light -> Light3D  -  LINE """ [node name="Light" type="Light2D" parent="."] """
		Line(20), Light2D -> PointLight2D  -  LINE """ [node name="Light" type="Light2D" parent="."] """
		Line(22), Position2D -> Marker2D  -  LINE """ [node name="Spot" type="Position2D" parent="."] """
Checking for conversion - 4/4 file - "enemy.tscn" with size - 0 KB
		Line(4), Spatial -> Node3D  -  LINE """ [node name="Enemy" type="Spatial"] """
		Line(6), MeshInstance -> MeshInstance3D  -  LINE """ [node name="Mesh" type="MeshInstance" parent="."] """
Checking for valid conversion ended - all files(4), files which would be converted(4), files which would not be converted(0).
```

The report already shows the converter's limits: it plans to rename a node called `Light` to `Light3D` (a text-based rename that matched a node *name*, not a type), and it turns `move_and_slide()` into four lines ending with the useless `velocity = velocity`. The two `PCRE2 Error: unknown substring` lines are noise from the converter's own regular expressions. Now the real conversion:

```console
$ godot --headless --no-header --path old3 --convert-3to4 2>&1 | grep -E '^Conversion ended'
Conversion ended - all files(4), converted files: (4), not converted files: (0).
$ diff -u old3-original/player.gd old3/player.gd
--- old3-original/player.gd	<any>
+++ old3/player.gd	<any>
@@ -1,24 +1,27 @@
+@tool
 # file: old3/player.gd
-tool
-extends KinematicBody2D
+extends CharacterBody2D

 signal hit(damage)

-export var speed = 200.0
-export(int, 0, 100) var health = 100 setget set_health
-onready var sprite = $Sprite
+@export var speed = 200.0
+@export var health = 100: set = set_health
+@onready var sprite = $Sprite2D

 var velocity = Vector2()

 func _ready():
-	connect("hit", self, "_on_hit")
-	$Timer.connect("timeout", self, "_on_timer_timeout", [42])
-	yield(get_tree().create_timer(0.5), "timeout")
+	connect("hit", Callable(self, "_on_hit"))
+	$Timer.connect("timeout", Callable(self, "_on_timer_timeout").bind(42))
+	await get_tree().create_timer(0.5).timeout
 	print("ready, rotation_degrees: ", rotation_degrees)

 func _physics_process(delta):
 	velocity.x = Input.get_action_strength("ui_right") - Input.get_action_strength("ui_left")
-	velocity = move_and_slide(velocity * speed, Vector2.UP)
+	set_velocity(velocity * speed)
+	set_up_direction(Vector2.UP)
+	move_and_slide()
+	velocity = velocity
 	if is_on_floor():
 		sprite.flip_h = velocity.x < 0
 	update()
@@ -33,9 +36,9 @@
 func _on_timer_timeout(code):
 	var file = File.new()
 	file.open("user://log.txt", File.WRITE)
-	file.store_line(str(code, " ", OS.get_ticks_msec()))
+	file.store_line(str(code, " ", Time.get_ticks_msec()))
 	file.close()
-	var enemy = preload("res://enemy.tscn").instance()
+	var enemy = preload("res://enemy.tscn").instantiate()
 	add_child(enemy)
-	if not get_children().empty():
+	if not get_children().is_empty():
 		print(get_tree().get_nodes_in_group("enemies").size())
$ diff old3-original/player.tscn old3/player.tscn
9c9
< [node name="Player" type="KinematicBody2D"]
---
> [node name="Player" type="CharacterBody2D"]
12c12
< [node name="Sprite" type="Sprite" parent="."]
---
> [node name="Sprite2D" type="Sprite2D" parent="."]
20c20
< [node name="Light" type="Light2D" parent="."]
---
> [node name="Light3D" type="PointLight2D" parent="."]
22c22
< [node name="Spot" type="Position2D" parent="."]
---
> [node name="Spot" type="Marker2D" parent="."]
$ diff old3-original/project.godot old3/project.godot
0a1
> ; Project was converted by built-in tool to Godot 4
2c3
< config_version=4
---
> config_version=5
11,12c12,13
< window/size/width=640
< window/size/height=360
---
> window/size/viewport_width=640
> window/size/viewport_height=360
```

(The first line of the original is this guide's `# file:` marker; note that the converter moved `@tool` above it, to the very first line.) What the converter did well: `tool` → `@tool`, `export` → `@export`, `onready` → `@onready`, `setget` → `: set = set_health`, `yield(..., "timeout")` → `await ....timeout`, `connect()` to the `Callable` form (with `bind()` for the extra arguments), `instance()` → `instantiate()`, `empty()` → `is_empty()`, `OS.get_ticks_msec()` → `Time.get_ticks_msec()`, class renames in scripts and scenes, and the window size settings.

What it got wrong or left alone: the `(int, 0, 100)` range of the export was dropped; the node `Light` was renamed to `Light3D` (it is a `PointLight2D`); the script's own `velocity` now clashes with `CharacterBody2D.velocity`; `update()` was not renamed to `queue_redraw()`; `File` was not converted to `FileAccess`; the GLES2 driver setting stayed (it has no effect in 4.x). The 4.8 parser lists the remaining errors:

```console
$ godot --headless --no-header --path old3 --check-only --script player.gd
SCRIPT ERROR: Parse Error: Member "velocity" redefined (original in native class 'CharacterBody2D')
          at: GDScript::reload (res://player.gd:11)
SCRIPT ERROR: Parse Error: Function "update()" not found in base self.
          at: GDScript::reload (res://player.gd:27)
SCRIPT ERROR: Parse Error: Identifier "File" not declared in the current scope.
          at: GDScript::reload (res://player.gd:37)
SCRIPT ERROR: Parse Error: Identifier "File" not declared in the current scope.
          at: GDScript::reload (res://player.gd:38)
ERROR: Failed to load script "res://player.gd" with error "Parse error".
   at: load (modules/gdscript/gdscript_resource_format.cpp:50)
```

The script after manual porting, in idiomatic Godot 4 (typed, signals as objects, `FileAccess`):

```gdscript
# file: old3/player.gd
@tool
extends CharacterBody2D

signal hit(damage: int)

@export var speed: float = 200.0
@export_range(0, 100) var health: int = 100: set = set_health
@onready var sprite: Sprite2D = $Sprite2D


func _ready() -> void:
	if Engine.is_editor_hint():
		return
	hit.connect(_on_hit)
	$Timer.timeout.connect(_on_timer_timeout.bind(42))
	health = 70
	await get_tree().create_timer(0.5).timeout
	print("ready, rotation_degrees: ", rotation_degrees)


func _physics_process(_delta: float) -> void:
	if Engine.is_editor_hint():
		return
	velocity.x = (Input.get_action_strength("ui_right") - Input.get_action_strength("ui_left")) * speed
	move_and_slide()
	if is_on_floor():
		sprite.flip_h = velocity.x < 0
	queue_redraw()


func set_health(value: int) -> void:
	health = clampi(value, 0, 100)
	hit.emit(100 - health)


func _on_hit(damage: int) -> void:
	print("hit for ", damage)


func _on_timer_timeout(code: int) -> void:
	var file := FileAccess.open("user://log.txt", FileAccess.WRITE)
	file.store_line(str(code, " ", Time.get_ticks_msec()))
	var enemy := preload("res://enemy.tscn").instantiate()
	add_child(enemy)
	print("timer: spawned ", enemy.name, ", children: ", get_child_count())
	get_tree().quit()
```

```console
$ sed -i 's/name="Light3D" type="PointLight2D"/name="Light" type="PointLight2D"/' old3/player.tscn
$ godot --headless --no-header --path old3
hit for 30
ready, rotation_degrees: 0.0
timer: spawned Enemy, children: 6
```

Notes on what changed by hand: `@tool` scripts run in the editor too, so the game logic is guarded with `Engine.is_editor_hint()`; `_physics_process` uses the built-in `velocity`; `File` became `FileAccess` (which closes the file when the variable goes out of scope). The scene still uses `format=2` and `extents`: Godot 4 loads both, and re-saves them as `format=3` and `size` the first time you save the scene in the editor (or run the Project Upgrade Tool).

### 21.3 The main renames and syntax changes

**Nodes and classes** (the converter renames these; full list in the official guide):

| Godot 3 | Godot 4 |
|---|---|
| `Spatial` | `Node3D` |
| `KinematicBody`, `KinematicBody2D` | `CharacterBody3D`, `CharacterBody2D` |
| `Area`, `RigidBody`, `StaticBody`, `CollisionShape`, `MeshInstance`, `Camera`, … | Same name + `3D` (`Area3D`, `RigidBody3D`, …) |
| `Sprite`, `AnimatedSprite` | `Sprite2D`, `AnimatedSprite2D` |
| `Position2D`, `Position3D` | `Marker2D`, `Marker3D` |
| `Light2D` | `PointLight2D` |
| `Particles`, `Particles2D`, `ParticlesMaterial` | `GPUParticles3D`, `GPUParticles2D`, `ParticleProcessMaterial` |
| `VisibilityNotifier2D`, `VisibilityEnabler2D` | `VisibleOnScreenNotifier2D`, `VisibleOnScreenEnabler2D` |
| `Navigation2D`/`Navigation`, `NavigationPolygonInstance`, `NavigationMeshInstance` | removed; `NavigationRegion2D`, `NavigationRegion3D` |
| `YSort` | `Node2D` with `y_sort_enabled` |
| `Tween` (node) | `create_tween()` (`Tween` is now a `RefCounted`) |
| `GIProbe`, `BakedLightmap` | `VoxelGI`, `LightmapGI` |
| `SpatialMaterial` | `StandardMaterial3D` |
| `StreamTexture` | `CompressedTexture2D` |
| `VisualServer`, `Physics2DServer` | `RenderingServer`, `PhysicsServer2D` |
| `File`, `Directory` | `FileAccess`, `DirAccess` (static constructors, close on release) |
| `ViewportContainer`, `Viewport` (node) | `SubViewportContainer`, `SubViewport` |
| `ToolButton` | `Button` with `flat = true` |
| `DynamicFont`, `BitmapFont` | `FontFile` |
| `OpenSimplexNoise` | `FastNoiseLite` |

**GDScript syntax:**

| Godot 3 | Godot 4 |
|---|---|
| `tool` | `@tool` |
| `export var x = 1`, `export(int, 0, 10) var y` | `@export var x := 1`, `@export_range(0, 10) var y: int` |
| `onready var n = $Node` | `@onready var n: Node = $Node` |
| `var hp setget set_hp, get_hp` | `var hp: int: set = set_hp, get = get_hp` (or inline `set(value):` blocks) |
| `yield(obj, "signal")`, `yield(get_tree().create_timer(1), "timeout")` | `await obj.signal`, `await get_tree().create_timer(1).timeout` |
| `connect("sig", self, "_method", [arg])` | `sig.connect(_method.bind(arg))` |
| `emit_signal("sig", x)` | `sig.emit(x)` (the string form still works) |
| `funcref(obj, "m")` | `Callable(obj, "m")` or just `obj.m` |
| `.instance()` | `.instantiate()` |
| `master`, `puppet`, `remote`, `remotesync` | `@rpc("authority")`, `@rpc("any_peer", "call_local")` … |
| `move_and_slide(velocity, up)` returning the velocity | set the `velocity` property and `up_direction`, then `move_and_slide()` |
| `update()` (redraw) | `queue_redraw()` |
| `empty()` | `is_empty()` |
| `OS.get_ticks_msec()`, `OS.get_datetime()` | `Time.get_ticks_msec()`, `Time.get_datetime_dict_from_system()` |
| `rand_range(a, b)` | `randf_range(a, b)` |
| `PoolStringArray` and the other `Pool*Array` | `PackedStringArray`, `Packed*Array` |
| `Color.palegreen` | `Color.PALE_GREEN` |
| Parent `_ready()`/`_process()` called automatically | Call `super()` explicitly in the override |

**Other changes to plan for:**

- **Rendering**: GLES2 is gone. The three renderers are Forward+ (Vulkan / D3D12 / Metal), Mobile, and Compatibility (OpenGL 3.3 / ES 3.0 / WebGL 2, the closest to 3.x GLES3). Shaders: `.gdshader`, `hint_albedo`/`hint_color` → `source_color`, particle shaders use `start()`/`process()`, the lighting model changed. Environment quality settings moved to project settings.
- **Physics**: Bullet was removed; 3D uses Godot Physics or Jolt (default for new projects since 4.6).
- **TileMap**: the 3.x `TileMap`/`TileSet` are converted, but the tile set editor and terrains are new; in 4.3+ use `TileMapLayer`.
- **C#**: Mono became .NET (.NET 6 in 4.0, .NET 10 in 4.8); C# APIs follow .NET naming conventions; mobile export of C# projects came back during 4.x, experimental from 4.2 (see [guide 13](13-csharp-gdextension-and-editor-plugins.md)).
- **Editor settings** are separate per version; copy `editor_settings-3.tres` to `editor_settings-4.8.tres` only if you want to start from your old settings (many keys changed).
- `.gitignore`: ignore `.godot/` (the 4.x cache folder) instead of `.import/`.

## 22. A short history of Godot 4

| Version | Released | Headline features |
|---|---|---|
| **4.0** | 1 March 2023 | The big rewrite: Vulkan renderers (Forward+, Mobile) and a GLES3 Compatibility renderer, SDFGI and VoxelGI, volumetric fog and `FogVolume`, compute shaders, a new Godot Physics, `CharacterBody`, the new `Tween`, GDScript 2.0 (annotations, `await`, lambdas, typed arrays), GDExtension (experimental), .NET 6 |
| **4.1** | 6 July 2023 | Experimental multithreaded scene processing, `static` variables, C# `[GlobalClass]`, `NoiseTexture3D`, inline docs with `##`, rewritten 2D/3D avoidance, Vulkan pipeline cache |
| **4.2** | 30 November 2023 | `AnimationMixer` base, `GraphEdit`/`GraphNode` rework (`GraphElement`), `MultiplayerSynchronizer` improvements, 2D navigation mesh baking, `Line2D.closed`, the `EditorInterface` singleton, `rotate_toward()` / `angle_difference()`, experimental C# mobile export |
| **4.3** | 15 August 2024 | Interactive music (`AudioStreamInteractive`, `AudioStreamPlaylist`, `AudioStreamSynchronized`), 2D physics interpolation, visual shader editor overhaul, `TileMapLayer` nodes, single-threaded Web exports, `SkeletonModifier3D`, `Parallax2D`, the `is not` operator |
| **4.4** | 3 March 2025 | Jolt Physics built in, embedded game window, interactive in-game editing, ubershaders against shader stutter, 3D physics interpolation, universal UID support (`.uid` files), `LookAtModifier3D`, `SpringBoneSimulator3D` |
| **4.5** | 15 September 2025 | Stencil buffer, screen reader support (AccessKit), script backtraces and custom loggers, shader baker, live translation preview, chunked tilemap physics, `FoldableContainer`, `BoneConstraint3D` |
| **4.6** | 26 January 2026 | Jolt by default for new projects, movable and floating docks, new IK framework (`TwoBoneIK3D`, `FABRIK3D`, `CCDIK3D`, `SplineIK3D`, `JacobianIK3D`…), SSR overhaul, unique node IDs, LibGodot, separate select and transform modes, octahedral reflection maps |
| **4.7** | 18 June 2026 | `AreaLight3D`, `Control` offset transform, `DrawableTexture2D`, HDR output, full game development on Android, the Asset Store, inline shader previews, one-way collision on `CollisionShape2D`, gamepad gyro, the 2D scene painter |
| **4.8** | 10 December 2026 | `Trail3D`, Android SDK manager, `FuzzySearch`, main screens as docks, visual shader node groups, texture mip streaming, OpenXR spatial containers, symbol renaming (experimental), and everything else in this guide |

Patch releases (4.x.y) followed most versions: for example 4.6.1–4.6.3 and 4.7.1–4.7.2 (18 August 2026). The dates are those of the `stable` releases on the official [download archive](https://godotengine.org/download/archive/).

### 22.1 Versioning and support policy

- Godot *loosely* follows semantic versioning, `major.minor.patch`. **Major** versions (3 → 4) break compatibility and remove deprecated features; there is no date for Godot 5. **Minor** versions (4.7 → 4.8) add features and avoid breaking projects, with small exceptions when a change unblocks many more projects than it breaks (the items of [§16](#16-breaking-changes-old-code-the-48-error-and-the-fix)). **Patch** versions (4.7.1 → 4.7.2) contain only low-risk fixes, security fixes and new platform requirements: always safe to take.
- New minor versions arrive **two or three times a year**; patch releases as needed.
- A minor version is supported **at least until the next minor version is released and has received its first patch release**; in practice, fixes are backported on a best-effort basis while people use a version. There are **no long-term-support (LTS)** releases.
- **Deprecated** APIs generally keep working until Godot 5 (they are shown grayed out in the inspector and marked in the class reference).
- Pre-releases (dev, beta, RC) are not meant for production.

Status in December 2026, from the official release policy page:

| Version | Status |
|---|---|
| 4.9 (in development) | Expected around Q2/Q3 2027 |
| 4.8 | Supported: bug fixes, security fixes, platform updates |
| 4.7 | Supported: bug fixes, security fixes, platform updates |
| 4.6 | Partially supported: security and platform fixes only |
| 4.0 – 4.5 | End of life (last releases: 4.0.4, 4.1.4, 4.2.2, 4.3, 4.4.1, 4.5.2) |
| 3.6 | Supported (the 3.x branch); 3.7 in beta |
| 3.5 and older | End of life |

For a project in production: move to new patch releases at once, to new minor releases when you have time to test (this guide's [§19](#19-migrating-from-47-to-48-step-by-step)), and do not stay more than one minor version behind if you want to keep receiving fixes.

## 23. Legacy you will still see

Code written for 4.7 and earlier, in tutorials, plugins and your own projects, that still works in 4.8 but has a better replacement:

| You will see | Replace with | Since |
|---|---|---|
| `spin_box.prefix = "$"`, `suffix = " kg"` | `spin_box.format = "$%s"`, `"%s kg"` | 4.8 |
| A loop that shrinks `add_theme_font_size_override("font_size", …)` until the text fits | `label.resize_font_to_fit = true` | 4.8 |
| `button.pressed.emit()` to simulate a click | `button.press()` (respects `disabled` and `toggle_mode`) | 4.8 |
| Connecting every button's `pressed`/`focus_entered` to an `AudioStreamPlayer` | Theme sounds | 4.8 |
| `var hit := space.intersect_ray(query)` in a hot loop | `space.intersect_ray_into(query, result)` with a reused result | 4.8 |
| `body.linear_velocity + body.angular_velocity.cross(point - body.global_position)` | `body.get_velocity_at_position(point)` | 4.8 |
| `GPUParticles3D` with trails, or an `ImmediateMesh` ribbon | `Trail3D` | 4.8 |
| Polling `parameters/OneShot/active` every frame | `AnimationNodeObserverOneShot` signals | 4.8 |
| Copy-pasted visual shader node clusters | Visual shader node groups | 4.8 |
| Custom fuzzy matching code (Levenshtein…) for search boxes | `FuzzySearch` | 4.8 |
| `EditorPlugin._has_main_screen()`, `get_editor_main_screen().add_child()` | `EditorDock` + `add_dock()` + `DOCK_SLOT_MAIN_SCREEN` | 4.8 |
| `Image.compress(…, Image.ASTC_FORMAT_8x8)` | `Image.compress(…, Image.COMPRESS_PROFILE_MAX_COMPRESSION)` | 4.8 (old form fails) |
| `func _enter_world()` in a `Node3D` script | `_notification(NOTIFICATION_ENTER_WORLD)` | 4.8 (old form silently ignored) |
| `extends InnerClass` of the same file | A separate file, or `extends "res://file.gd".Inner` | 4.8 (old form fails) |
| Your own Alt+Enter handler | The built-in `ui_toggle_fullscreen` action | 4.8 |
| `TileMap` with layers | `TileMapLayer` nodes | 4.3 |
| `resource.duplicate(true)` expecting a full deep copy | `resource.duplicate_deep(Resource.DEEP_DUPLICATE_ALL)` | 4.5 |
| `yield`, `export`, `onready`, `setget`, `connect("sig", self, "m")` | `await`, `@export`, `@onready`, `set =`/`get =`, `sig.connect(m)` | 4.0 |

## 24. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Opening a 4.7 project in 4.8 without a commit | Scenes re-saved in the new format; 4.7 cannot open them reliably | Commit first; run the Project Upgrade Tool and commit its result separately |
| Script `extends` its own inner class | `Parse Error: Could not find base class "Base".` | Move the class to its own file, or `extends "res://this_file.gd".Base` ([§16.1](#161-scripts-that-extend-their-own-inner-class)) |
| `ClassDB.can_instantiate("MyClassName")` for a `class_name` script | Returns `false` and prints `ERROR: Cannot get class 'MyClassName'.` | `ProjectSettings.get_global_class_list()` and `load(path).new()` ([§16.2](#162-classdbcan_instantiate-and-global-class-names)) |
| `Image.compress()` with an `ASTCFormat` third argument | Parse error; with a plain `int`, a different (larger) format, silently | Use `Image.CompressProfile` values ([§16.3](#163-imagecompress-astc_format-became-profile)) |
| `_enter_world()` / `_exit_world()` overrides | Never called in 4.8, no error | `NOTIFICATION_ENTER_WORLD` / `NOTIFICATION_EXIT_WORLD` ([§16.8](#168-smaller-api-breaks)) |
| C# project still targets `net8.0` | `error NU1202: Package GodotSharp 4.8.0 is not compatible with net8.0` | `<TargetFramework>net10.0</TargetFramework>` ([§14](#14-c-and-net)) |
| `resize_font_to_fit` enabled after setting the size in code | The label stays wide and uses the theme font size | Enable it before setting `size` ([§5.1](#51-label-and-richtextlabel-automatic-font-size)) |
| `plural_format` on a `SpinBox` seems ignored | Always the singular form | `format_auto_translate_mode` is *Disabled* by default: enable it ([§5.2](#52-spinbox-format-replaces-prefix-and-suffix)) |
| Reading a physics `_into` result after a miss | Stale data from the previous hit | Check the `bool` return value first ([§7.1](#71-non-allocating-space-queries)) |
| `contact_shadow/shadow_length` set to a distance like `4` | Dozens of `Parameter "pipeline" is null` errors, no contact shadows, crash at exit | It is an enum: 0, 1 or 2 ([§9.2](#92-screen-space-contact-shadows)) |
| Contact shadows on, nothing changes | Light without shadows | Contact shadows need `shadow_enabled = true` on the light |
| Visual shader group uses `NORMAL`, `UV`, `VIEW`… inside | Node outputs zero; effect missing | Pass built-ins in through group inputs ([§10.1](#101-visual-shader-node-groups)) |
| Animation observer never fires | `parameters/<node>/observer` is empty by default | Create and assign an observer resource ([§8.2](#82-animation-tree-observers)) |
| Expecting the transition observer to report the start state | No `state_started` for the initial state | Read `parameters/<node>/current_state` at startup |
| Alt+Enter used as a game key | The window toggles fullscreen | `display/window/size/enable_toggle_fullscreen_shortcut=false` ([§11.4](#114-the-built-in-fullscreen-toggle)) |
| Upgraded project looks different from a new 4.8 project (AO, focus, gamepads) | Different defaults | Set the settings of [§17](#17-changed-defaults-new-projects-vs-existing-projects) explicitly |
| Many new warnings after upgrading | `STANDALONE_EXPRESSION` on strings used as comments, `ONREADY_WITH_CAST` | Use `#` comments and typed `@onready` variables, or lower the warning level |
| Old main-screen editor plugin walks `get_editor_main_screen()` children | Finds only a compatibility container | Port to `EditorDock` ([§13.1](#131-main-screens-are-now-docks)) |
| GDExtension registers a member that exists in its base class | `Object 'X' already has member 'Y'` | Rename it; rebuild against 4.8 |
| Customized `res://android/build` after upgrading | Build errors, missing files | New `dataLib/` layout: reinstall and port changes ([§16.7](#167-android-build-template-layout)) |
| Texture streaming does not free memory when the camera moves away | Memory stays at the higher level | Mips are kept while the texture is drawn; they decay only after it is unused for `inactivity_decay_rate_ms` |
| Running the 3.x converter and trusting it | Renamed node names (`Light` → `Light3D`), clashes with new built-in members, unconverted `File`/`update()` | Review every diff; fix the rest by hand ([§21](#21-migrating-from-godot-3x)) |

## 25. Cheat sheet

```gdscript
# FuzzySearch (experimental)
var fs := FuzzySearch.new()                # case_sensitive, max_misses = 2, use_exact_tokens, start_offset, max_results
for m: FuzzySearchMatch in fs.search_all("plyr", names):
	print(m.score, m.target, m.original_index, m.get_matched_substrings())  # Vector2i(start, length)

# Small core additions
ClassDB.is_class_exposed(&"GodotPhysicsServer3D")   # false: internal
Vector2(2, 4).inverse()                              # (0.5, 0.25)
ResourceLoader.get_resource_type("res://x.tres")     # without loading
OS.get_preferred_locales()

# GUI
label.resize_font_to_fit = true                      # before setting size in code
label.minimum_font_size = 12; label.maximum_font_size = 40
label.get_rendered_font_size()
spin.format = "%d ms"; spin.plural_format = "%d lives"   # + format_auto_translate_mode
tab_bar.tab_sizing = TabBar.TAB_SIZING_EXPAND        # FIT_CONTENT, UNIFORM, JUSTIFY, EXPAND
box.reverse_sort = true
control.size_flags_horizontal = Control.SIZE_EXPAND_FILL | Control.SIZE_MAXIMIZE
button.press()
popup.set_item_indeterminate(i, true)

# Theme sounds
theme.set_sound(&"pressed_sound", &"Button", preload("res://click.wav"))
control.add_theme_sound_override(&"pressed_sound", stream)
control.play_theme_sound(control.get_theme_sound(&"value_changed_sound", &"Slider"))
# Project setting: audio/buses/gui_theme_bus

# Physics
var hit := PhysicsIntersectRayResult3D.new()         # reuse
if space.intersect_ray_into(params, hit): print(hit.collider, hit.position, hit.normal)
# also: intersect_point_into, intersect_shape_into, cast_motion_into, collide_shape_into, get_rest_info_into
body.get_velocity_at_position(global_point)
body.get_velocity_at_local_position(offset)

# Animation
anim.track_set_interpolation_type(t, Animation.INTERPOLATION_MAKIMA)   # or MAKIMA_ANGLE
tree.set("parameters/Shot/observer", AnimationNodeObserverOneShot.new())  # started, fade_in_finished, fade_out_started, finished
player.clear_cache_on_stop = false
skeleton.set_bone_skin_scale(bone, Vector3(2, 2, 2)); skeleton.reset_bone_poses(true)

# Rendering
var trail := Trail3D.new()   # lifetime | limit_mode=LIMIT_MODE_MAX_LENGTH + max_length, width, width_curve, color_gradient, mesh_alignment, material_mode
image.generate_mipmaps(false, true, 0.5)             # preserve alpha-test coverage
image.compress(Image.COMPRESS_ASTC, Image.COMPRESS_SOURCE_GENERIC, Image.COMPRESS_PROFILE_COMPRESSED)  # 6x6
TextureStreaming.flush_texture_streaming(); TextureStreaming.get_memory_budget_bytes_used()

# Input / display
Input.get_device_orientation()                       # Quaternion (Android/iOS, setting needed)
Input.get_joy_touchpad_fingers(dev); Input.get_joy_touchpad_finger_position(dev, finger)
Input.set_joy_motion_sensors_auto_calibration_enabled(dev, false)
get_window().fullscreen_shortcut_enabled = false
DisplayServer.send_toast_notification("Title", "Text", null, callback)   # Windows

# Editor plugin (4.8)
var dock := EditorDock.new()
dock.default_slot = EditorDock.DOCK_SLOT_MAIN_SCREEN
dock.available_layouts = EditorDock.DOCK_LAYOUT_MAIN_SCREEN | EditorDock.DOCK_LAYOUT_FLOATING
add_dock(dock)                                       # remove_dock(dock) + queue_free() on exit
EditorInterface.get_dock_by_name("Script")
```

```ini
; project.godot: behave like a new 4.8 project
[gui]
common/auto_focus_strategy=1
[input_devices]
joypads/ignore_joypad_on_unfocused_application=true
[rendering]
lights_and_shadows/multi_bounce_occlusion/enabled=true
lights_and_shadows/contact_shadow/enabled=true      ; optional, shadow_length 0|1|2
textures/streaming/enabled=true                     ; optional, experimental
[display]
window/size/enable_toggle_fullscreen_shortcut=true  ; false to disable Alt+Enter
```

```console
$ # skip-test (command summary)
$ godot --headless --path . --import                                  # rebuild caches / class list
$ godot --headless --no-header --path . --check-only --script x.gd    # parse a script
$ godot --path old3x --validate-conversion-3to4 [max_kb] [max_lines]  # report 3.x conversion
$ godot --path old3x --convert-3to4 [max_kb] [max_lines]              # convert in place (no backup!)
$ godot --doctool docs --gdscript-docs res://lib                      # XML docs of your scripts
```

## 26. Official references

- Godot 4.8 release page: https://godotengine.org/releases/4.8/ ; announcement: https://godotengine.org/article/godot-4-8-putting-all-the-pieces-together/
- Upgrading to Godot 4.8: https://docs.godotengine.org/en/latest/tutorials/migrating/upgrading_to_godot_4.8.html
- Upgrading to Godot 4.1 … 4.7: https://docs.godotengine.org/en/latest/tutorials/migrating/upgrading_to_godot_4.1.html (replace `4.1` with `4.2` … `4.7`); index: https://docs.godotengine.org/en/latest/tutorials/migrating/index.html
- Upgrading from Godot 3 to Godot 4: https://docs.godotengine.org/en/latest/tutorials/migrating/upgrading_to_godot_4.html
- Release policy: https://docs.godotengine.org/en/latest/about/release_policy.html
- Download archive (all versions and dates): https://godotengine.org/download/archive/
- Release pages of earlier versions: https://godotengine.org/releases/4.3/ … https://godotengine.org/releases/4.7/ ; announcements of 4.0 (https://godotengine.org/article/godot-4-0-sets-sail/), 4.1 (https://godotengine.org/article/godot-4-1-is-here/), 4.2 (https://godotengine.org/article/godot-4-2-arrives-in-style/)
- Class reference (latest): https://docs.godotengine.org/en/latest/classes/ , for example `class_fuzzysearch.html`, `class_trail3d.html`, `class_texturestreaming.html`, `class_visualshadergroup.html`, `class_animationnodeobserveroneshot.html`, `class_editordock.html`, `class_physicsdirectspacestate3d.html`
- Changelog of the engine: https://github.com/godotengine/godot/blob/master/CHANGELOG.md
- The converter's rename tables (3.x → 4.x): `editor/project_upgrade/renames_map_3_to_4.cpp` in https://github.com/godotengine/godot
- The companion case study: [Godot, explained through Burraco](../godot-guide-burraco.md) (4.7.2)
