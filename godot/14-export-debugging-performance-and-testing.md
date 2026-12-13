# Export, debugging, performance and testing

This guide is about the last mile: turning a Godot project into something people can run, and making sure it is fast and correct. It covers **exporting** (export templates, the `export_presets.cfg` file, what goes into the package, feature tags, PCK and ZIP packs, patches, DLC and mods, encryption, size) and every platform (Linux, Windows, Web, Android with the 4.8 SDK manager and AAR export, macOS, iOS, visionOS, dedicated servers). Then **debugging** (the debugger panels, the remote scene tree, the command-line debugger, custom debugger messages, logging, custom loggers, crashes), **performance** (measuring, monitors, CPU, GPU and memory optimization, with benchmarks), and **testing** (a test runner in plain GDScript, scene tests with simulated input, GUT, gdUnit4, golden images, CI pipelines). It ends with a shipping checklist.

Other guides go deeper into topics that are only touched here: GDScript itself and its performance rules in [guide 03](03-gdscript.md), resources, the import system and save files in [guide 04](04-resources-data-and-saving.md), physics tuning in [guide 06](06-physics.md), rendering features (LOD, occlusion culling, `MultiMeshInstance3D`) in [guide 07](07-3d-and-rendering.md), shaders in [guide 08](08-shaders-and-vfx.md), dedicated multiplayer servers and threads in [guide 12](12-networking-multiplayer-and-threads.md), export plugins and editor plugins in [guide 13](13-csharp-gdextension-and-editor-plugins.md). The user's case study [Godot, explained through Burraco](../godot-guide-burraco.md) shows a real project with Android and Web exports and a headless test suite.

> **Every example was run.** Each file starts with a file marker (`# file:` for GDScript, shell and YAML, `; file:` for `project.godot`, `.tscn`, `.cfg`). The `console` blocks show the real commands and their real output, produced on x86-64 Linux with **Godot 4.8-stable** (`4.8.stable.official.6b1d9928d`) and the official 4.8 export templates. In outputs, `<any>` marks text that changes on every run (timings, addresses, paths, dates), and a line `...` stands for lines that were left out. Rendering examples ran on a virtual X display with an NVIDIA GPU through Vulkan; on your desktop you just run the same `godot` command. Things that need hardware or accounts this machine does not have (a Mac, an iPhone, an Android phone, Wine for Windows, a GitHub runner) are explained and clearly marked as not run.

Versions used (December 2026): Godot 4.8-stable, export templates 4.8.stable, GUT 9.7.1, gdUnit4 6.2.3, OpenJDK 21 (for Gradle builds) and OpenJDK 25 (`keytool`), Android SDK build-tools 37.0.0 and platform 36, Gradle 8.14.5 (the version pinned by the 4.8 Android build template), Python 3.13 (for the local web server).

## Table of Contents

1. [From project to shipped game](#1-from-project-to-shipped-game)
2. [Export templates](#2-export-templates)
3. [The example project](#3-the-example-project)
4. [The `export_presets.cfg` file](#4-the-export_presetscfg-file)
5. [Exporting from the command line](#5-exporting-from-the-command-line)
6. [What goes into the package](#6-what-goes-into-the-package)
7. [Feature tags](#7-feature-tags)
8. [PCK and ZIP packs, DLC and mods](#8-pck-and-zip-packs-dlc-and-mods)
9. [Patches](#9-patches)
10. [Encryption](#10-encryption)
11. [Debug and release templates, size and stripping](#11-debug-and-release-templates-size-and-stripping)
12. [Linux and Windows](#12-linux-and-windows)
13. [Dedicated server exports](#13-dedicated-server-exports)
14. [Web](#14-web)
15. [Android](#15-android)
16. [macOS, iOS and visionOS](#16-macos-ios-and-visionos)
17. [The debugger in the editor](#17-the-debugger-in-the-editor)
18. [Debugging from the command line](#18-debugging-from-the-command-line)
19. [Custom debugger messages with `EngineDebugger`](#19-custom-debugger-messages-with-enginedebugger)
20. [Errors, logging and custom loggers](#20-errors-logging-and-custom-loggers)
21. [Crashes and backtraces](#21-crashes-and-backtraces)
22. [Measuring performance](#22-measuring-performance)
23. [CPU optimization in GDScript](#23-cpu-optimization-in-gdscript)
24. [Fewer nodes: servers, `MultiMesh` and pooling](#24-fewer-nodes-servers-multimesh-and-pooling)
25. [GPU optimization](#25-gpu-optimization)
26. [Memory: usage, leaks and orphan nodes](#26-memory-usage-leaks-and-orphan-nodes)
27. [Automated testing: a test runner in plain GDScript](#27-automated-testing-a-test-runner-in-plain-gdscript)
28. [Testing scenes: input and frames](#28-testing-scenes-input-and-frames)
29. [GUT](#29-gut)
30. [gdUnit4](#30-gdunit4)
31. [Golden-image tests](#31-golden-image-tests)
32. [CI pipelines](#32-ci-pipelines)
33. [Shipping checklist](#33-shipping-checklist)
34. [Legacy you will still see](#34-legacy-you-will-still-see)
35. [Common pitfalls](#35-common-pitfalls)
36. [Cheat sheet](#36-cheat-sheet)
37. [Official references](#37-official-references)

---

## 1. From project to shipped game

The Godot editor is a program that can also *run* your game: when you press F5, the editor starts a second copy of itself that loads your project folder. Your players do not have the editor. They get an **export**: a copy of the engine compiled without the editor (an **export template**) plus your project's data packed into one file (a **PCK**, short for "pack").

```text
 your project folder                     export template            what the player gets
 ─────────────────────                   ───────────────            ────────────────────
 project.godot          ──┐              linux_release.x86_64  ──►  game.x86_64   (the engine)
 main.tscn, *.gd          │  export                                game.pck      (your data)
 art/*.png  (+ .import) ──┼──────────►   (one per platform,
 .godot/imported/*.ctex ──┘   preset      debug and release)       or one file with the PCK embedded
```

What the export does, in order:

1. It reads an **export preset** from `export_presets.cfg`: which platform, which files, which options.
2. It collects the files to export. Imported assets are exported in their *imported* form (`.godot/imported/*.ctex`, not the original `.png`), text scenes are converted to binary, and GDScript is compiled to binary tokens.
3. It writes them into a PCK (or ZIP) file, together with `project.binary`, a binary copy of `project.godot` with the feature-tag overrides for the target.
4. It copies the matching export template next to it (and, depending on the platform, wraps everything in an `.apk`, `.app`, `.zip` or web page).

When the exported game starts, the engine looks for a PCK with the same name as the executable (`game.pck` next to `game.x86_64`), or inside the executable itself, and mounts it as `res://`. From then on `res://` is read-only, and `user://` points to a per-user data folder as usual.

The rest of the export part of this guide follows this pipeline: templates (section 2), presets (4), the command line (5), the content of the package (6), feature tags (7), packs (8–10), size (11), then every platform.

## 2. Export templates

An export template is a build of the engine for one platform, one architecture and one build type, without the editor. There are two build types:

| Template | Used by | Contains |
|---|---|---|
| **debug** (`template_debug`) | `--export-debug`, "Export With Debug" | assertions, `print_debug`, the remote debugger, error checks with messages, debug drawing (`--debug-collisions`), profiling |
| **release** (`template_release`) | `--export-release`, the default | optimized, no remote debugger, `assert()` removed, fewer checks |

Templates must match the editor version **exactly**: the 4.8-stable editor needs the `4.8.stable` templates. They are installed per user, outside any project:

| OS | Template folder |
|---|---|
| Linux | `~/.local/share/godot/export_templates/4.8.stable/` |
| Windows | `%APPDATA%\Godot\export_templates\4.8.stable\` |
| macOS | `~/Library/Application Support/Godot/export_templates/4.8.stable/` |

To install them from the editor: **Editor → Manage Export Templates… → Download and Install** (it downloads a ~1 GB `.tpz` file from a mirror), or **Install from File** with a `.tpz` you downloaded from https://godotengine.org/download/archive/. A `.tpz` is a plain ZIP file with a `templates/` folder inside, so on a build server you can install it with `unzip` (section 32 does that).

```console
$ godot --version
4.8.stable.official.6b1d9928d
$ cat ~/.local/share/godot/export_templates/4.8.stable/version.txt
4.8.stable
$ ls ~/.local/share/godot/export_templates/4.8.stable/
android_debug.apk
android_release.apk
android_source.zip
icudt_godot.dat
ios.zip
linux_debug.arm32
linux_debug.arm64
linux_debug.x86_32
linux_debug.x86_64
linux_release.arm32
linux_release.arm64
linux_release.x86_32
linux_release.x86_64
macos.zip
version.txt
visionos.zip
web_debug.zip
web_dlink_debug.zip
web_dlink_nothreads_debug.zip
web_dlink_nothreads_release.zip
web_dlink_release.zip
web_nothreads_debug.zip
web_nothreads_release.zip
web_release.zip
windows_debug_arm64.exe
windows_debug_arm64_console.exe
windows_debug_x86_32.exe
windows_debug_x86_32_console.exe
windows_debug_x86_64.exe
windows_debug_x86_64_console.exe
windows_release_arm64.exe
windows_release_arm64_console.exe
windows_release_x86_32.exe
windows_release_x86_32_console.exe
windows_release_x86_64.exe
windows_release_x86_64_console.exe
```

What the names mean:

- `linux_*`, `windows_*`: one executable per architecture. The `_console.exe` variants are tiny wrappers that keep a console window open on Windows (section 12).
- `web_*.zip`: the WebAssembly builds. `nothreads` builds run without `SharedArrayBuffer` and need no special HTTP headers; `dlink` builds can load GDExtension libraries (section 14).
- `android_debug.apk`, `android_release.apk`: prebuilt APKs that the editor opens, fills with your data and signs again. `android_source.zip` is the Gradle project used for custom builds and AAR export (section 15).
- `macos.zip`, `ios.zip`, `visionos.zip`: an app bundle and two Xcode projects (section 16).
- `icudt_godot.dat`: the ICU data for complex text layout (Arabic, Hindi, Thai line breaking), copied into exports that need it.

The **.NET (C#) editor uses different templates** (`4.8.stable.mono`), with the .NET runtime included; you cannot use the standard templates with a C# project. [Guide 13](13-csharp-gdextension-and-editor-plugins.md) covers C# exports.

A **custom template** is a template you compiled yourself from the engine source with SCons, for example to enable PCK encryption (section 10), to remove unused engine features (section 11), or to apply an engine patch. Each preset can point to one with the `custom_template/debug` and `custom_template/release` options.

## 3. The example project

Most export examples use one small project, `ship/`, "G14 Ship". It has a main scene that prints what it sees (version, build type, feature tags, which files exist), some data files, a bonus level meant to be sold as DLC, a development tool that must not ship, and an SVG icon.

```ini
; file: ship/project.godot
config_version=5

[application]

config/name="G14 Ship"
config/version="1.0.0"
config/icon="res://art/icon.svg"
run/main_scene="res://main.tscn"

[game]

max_level=20
max_level.demo=3
```

`[game]` is a custom section: any `section/key` you add to `project.godot` becomes a project setting you can read with `ProjectSettings`. `max_level.demo=3` is a **feature-tag override**, explained in section 7.

```gdscript
# file: ship/main.gd
extends Node
## Loads the extra packs found next to the executable, then reports what it sees.


func _ready() -> void:
	_load_extra_packs()
	print("G14 Ship ", ProjectSettings.get_setting("application/config/version"))
	print("  debug build: ", OS.is_debug_build(), ", editor: ", OS.has_feature("editor"))
	print("  demo: ", OS.has_feature("demo"), ", max level: ",
			ProjectSettings.get_setting_with_override("game/max_level"))
	print("  levels.json: ", ResourceLoader.exists("res://data/levels.json"),
			", credits.txt: ", FileAccess.file_exists("res://data/credits.txt"),
			", dev tool: ", ResourceLoader.exists("res://tools/make_levels.gd"))
	if FileAccess.file_exists("res://data/credits.txt"):
		var credits := FileAccess.get_file_as_string("res://data/credits.txt").strip_edges()
		print("  credits: ", credits.split("\n")[-1])  # The last line.
	if ResourceLoader.exists("res://dlc/bonus.tscn"):
		var bonus: PackedScene = load("res://dlc/bonus.tscn")
		add_child(bonus.instantiate())
	get_tree().quit()


## Mounts every .pck in a "packs" folder next to the executable (DLC, mods, patches).
func _load_extra_packs() -> void:
	if OS.has_feature("editor"):
		return  # In the editor, everything is already in res://.
	var dir := OS.get_executable_path().get_base_dir().path_join("packs")
	if not DirAccess.dir_exists_absolute(dir):
		return
	var files := DirAccess.get_files_at(dir)
	files.sort()  # Load in a predictable order: later packs win.
	for file in files:
		if file.get_extension() == "pck":
			var ok := ProjectSettings.load_resource_pack(dir.path_join(file))
			print("  pack ", file, ": ", "loaded" if ok else "FAILED")
```

```ini
; file: ship/main.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://main.gd" id="1"]

[node name="Main" type="Node"]
script = ExtResource("1")
```

The bonus level, a scene with its own script:

```ini
; file: ship/dlc/bonus.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://dlc/bonus.gd" id="1"]

[node name="Bonus" type="Node"]
script = ExtResource("1")
```

```gdscript
# file: ship/dlc/bonus.gd
extends Node


func _ready() -> void:
	print("  bonus level: hello from the DLC (", get_script().resource_path, ")")
```

Two data files. `levels.json` is a resource (Godot has a JSON resource loader since 4.0), `credits.txt` is not: Godot does not know the `.txt` extension, which matters in section 6.

```text
# file: ship/data/credits.txt
Made with Godot 4.8 for the G14 guide.
```

The JSON file cannot hold a comment line, so it is created from the shell in the next console block. The development tool, which generates levels and must never reach players:

```gdscript
# file: ship/tools/make_levels.gd
extends SceneTree
## Development tool: writes data/levels.json. Not part of the game.


func _init() -> void:
	var levels: Array[Dictionary] = []
	for i in 3:
		levels.append({"id": i + 1, "enemies": (i + 1) * 4})
	var file := FileAccess.open("res://data/levels.json", FileAccess.WRITE)
	file.store_string(JSON.stringify({"levels": levels}, "\t"))
	print("wrote ", levels.size(), " levels")
	quit()
```

An icon. SVG is text, so it can carry a comment; Godot imports it as a texture.

```xml
<!-- file: ship/art/icon.svg -->
<svg xmlns="http://www.w3.org/2000/svg" width="128" height="128" viewBox="0 0 128 128">
  <rect width="128" height="128" rx="24" fill="#2a6f97"/>
  <path d="M24 84 L64 28 L104 84 Z" fill="#f4d35e"/>
  <rect x="20" y="88" width="88" height="12" rx="6" fill="#ee964b"/>
</svg>
```

Exports go to `ship/build/`. A file named **`.gdignore`** tells Godot to ignore a folder completely: without it, the editor would import the PNG icons of the web export as project assets, and the next export would ship them inside the game (this really happened while writing this guide: an Android APK contained the web export's `index.png`). The content of `.gdignore` does not matter.

```text
# file: ship/build/.gdignore
Exported builds live here. Godot must not import them.
```

Generate the JSON with the tool, import the project (this creates `.godot/`, the `.import` files and the UID cache), and run it in the editor's runtime:

```console
$ cd ship
$ godot --headless --no-header --script tools/make_levels.gd
wrote 3 levels
$ (godot --headless --quiet --import; true) >/dev/null 2>&1
$ godot --headless --no-header
G14 Ship 1.0.0
  debug build: true, editor: true
  demo: false, max level: 20
  levels.json: true, credits.txt: true, dev tool: true
  credits: Made with Godot 4.8 for the G14 guide.
  bonus level: hello from the DLC (res://dlc/bonus.gd)
```

When the game runs from the editor binary, everything in the folder is visible, and `OS.is_debug_build()` is `true`. The export will change that.

## 4. The `export_presets.cfg` file

An **export preset** is a named set of export settings for one platform. You create presets in **Project → Export…** (the Export dialog): **Add…** picks a platform, the right side shows its options in tabs (**Options**, **Resources**, **Features**, **Encryption**, **Scripts**, **Patching**), and **Export Project…** or **Export PCK/ZIP…** runs it. New in 4.8: the Options tab has a **filter** field, so you can type `icon` or `keystore` instead of scrolling.

The editor saves all presets to **`export_presets.cfg`** in the project root. It is a `ConfigFile` (INI-like text, the same format as `project.godot`): values are Godot `Variant`s written as text (`"strings"`, `true`, `PackedStringArray(...)`, `{dictionaries}`), and lines starting with `;` are comments. You can write it by hand, generate it in CI, and review it in version control. Here is the file for the ship project:

```ini
; file: ship/export_presets.cfg
; Export presets of the G14 Ship project. One [preset.N] section per preset,
; followed by its [preset.N.options] section with the platform options.

[preset.0]

name="Linux"
platform="Linux"
runnable=true
dedicated_server=false
custom_features=""
export_filter="all_resources"
include_filter="data/*.txt"
exclude_filter="tools/*, dlc/*"
export_path="build/linux/ship.x86_64"
script_export_mode=2

[preset.0.options]

binary_format/embed_pck=false
binary_format/architecture="x86_64"
texture_format/s3tc_bptc=true
texture_format/etc2_astc=false

[preset.1]

name="Linux Demo"
platform="Linux"
runnable=false
custom_features="demo"
export_filter="all_resources"
include_filter="data/*.txt"
exclude_filter="tools/*, dlc/*"
export_path="build/demo/ship-demo.x86_64"

[preset.1.options]

binary_format/embed_pck=true
binary_format/architecture="x86_64"

[preset.2]

name="DLC Bonus"
platform="Linux"
runnable=false
export_filter="resources"
export_files=PackedStringArray("res://dlc/bonus.tscn")
include_filter=""
exclude_filter=""
export_path="build/linux/packs/bonus.pck"

[preset.2.options]

binary_format/architecture="x86_64"
```

How to read it:

| Key (in `[preset.N]`) | Meaning |
|---|---|
| `name` | The name you pass on the command line (`--export-release "Linux"`). Must be unique. |
| `platform` | The exporter: `"Linux"`, `"Windows Desktop"`, `"macOS"`, `"Web"`, `"Android"`, `"iOS"`, `"visionOS"`. |
| `runnable` | This preset is the one used by one-click deploy (the platform icons at the top right of the editor) and by "Remote Debug". One runnable preset per platform. |
| `dedicated_server` | Export as a dedicated server (section 13). |
| `custom_features` | Comma-separated custom feature tags (section 7). |
| `export_filter` | Which resources: `"all_resources"`, `"scenes"` (selected scenes and their dependencies), `"resources"` (selected resources and their dependencies), `"exclude"` (everything except the selected ones), `"customized"` (per-file modes, used by dedicated servers). The selected files go in `export_files`. |
| `include_filter` / `exclude_filter` | Comma-separated glob patterns, relative to `res://`, for files to add (non-resource files) or remove (section 6). |
| `export_path` | Default output path. The command line can override it. |
| `script_export_mode` | GDScript in the package: `0` text, `1` binary tokens, `2` compressed binary tokens (the default). |
| `encrypt_pck`, `encrypt_directory`, `encryption_include_filters`, `encryption_exclude_filters`, `seed` | Encryption (section 10). |
| `patches` | Base packs for patch exports (section 9). |

`[preset.N.options]` holds the platform options: everything you see in the Options tab, named by its path (`binary_format/embed_pck`, `application/icon`, `package/unique_name`…). **Options you leave out take their default value**, so a hand-written file can stay short; when you save from the editor, it writes every option. The full option list per platform is in the class reference pages `EditorExportPlatformLinuxBSD`, `EditorExportPlatformWindows`, `EditorExportPlatformWeb`, `EditorExportPlatformAndroid`, `EditorExportPlatformMacOS`, `EditorExportPlatformIOS` and `EditorExportPlatformVisionOS`.

Three traps of the format:

- **`include_filter` and `exclude_filter` are required**, even when empty. Without them every export prints `ERROR: Couldn't find the given section "preset.0" and key "include_filter", and no default was given.`

- **An `[preset.N.options]` section with no keys disappears.** `ConfigFile` does not keep empty sections, and the exporter then prints `ERROR: Cannot get keys from nonexistent section "preset.0.options"` (it still exports with defaults). Always put at least one option in it; `binary_format/architecture` is a harmless choice.
- **Secrets are not in this file.** Keystore passwords and the encryption key are stored in **`.godot/export_credentials.cfg`** (same section names), which is inside `.godot/` and therefore not committed. In CI you pass them as environment variables instead (sections 10 and 15).

Commit `export_presets.cfg` to version control. It is a project file like `project.godot`.

## 5. Exporting from the command line

Four commands export a preset. All of them start the editor without a window, so they need `--headless` on a server, and the project path (`--path`, or run them inside the project folder):

| Command | Produces |
|---|---|
| `--export-release <preset> <path>` | the full game (template + PCK), release template |
| `--export-debug <preset> <path>` | the full game, debug template |
| `--export-pack <preset> <path>` | only the data, as `.pck` or `.zip` (decided by the extension) |
| `--export-patch <preset> <path>` | only the files that changed since the base packs (section 9) |

The output path is relative to the project folder, and **its directory must exist**. Add `--quiet` to hide the progress lines (errors are still printed). A successful export exits with code 0, a failed one with 1.

A known problem of Godot 4.8.0, which you will meet in scripts: now and then, the headless editor **crashes while shutting down** after a successful import or export (and after a failed one too). It prints `ERROR: Parameter "singleton" is null. at: is_cmdline_mode (editor/editor_node.cpp:6811)`, bash adds `Aborted (core dumped)`, and the exit code is 134 instead of 0 or 1. The work is complete at that point: the files were written before the shutdown. While writing this guide it happened in roughly one run out of ten on a busy machine, and never in 40 runs on an idle one. So the import and export commands in this guide use a **crash-safe form**: `(godot … --export-release …; true) >/dev/null 2>&1` runs the command in a subshell, hides its output (including bash's "Aborted" message) and ignores its exit status; the next command then checks the result itself, by listing or running the exported files. The error examples just above keep their output, with a `...` line and `<any>` exit code for the same reason. Section 32 shows how a CI script copes with it without hiding real errors.

```console
$ cd ship
$ mkdir -p build/linux build/demo
$ (godot --headless --quiet --export-release "Linux" build/linux/ship.x86_64; true) >/dev/null 2>&1
$ ls build/linux
ship.pck
ship.x86_64
$ ./build/linux/ship.x86_64 --headless --no-header
G14 Ship 1.0.0
  debug build: false, editor: false
  demo: false, max level: 20
  levels.json: true, credits.txt: true, dev tool: false
  credits: Made with Godot 4.8 for the G14 guide.
```

Compare with the editor run in section 3: `debug build` is now `false` (release template), the development tool and the bonus level were excluded by `exclude_filter`, and `credits.txt` is there because of `include_filter`. The binary is the unchanged template; the PCK is a few kilobytes:

```console
$ cd ship
$ cmp build/linux/ship.x86_64 ~/.local/share/godot/export_templates/4.8.stable/linux_release.x86_64 && echo "the executable is the template"
the executable is the template
$ du -b build/linux/ship.pck
<any>	build/linux/ship.pck
```

The usual mistakes, and what Godot says. A preset name that does not exist lists the valid ones; a missing output folder fails the export:

```console
$ cd ship
$ godot --headless --quiet --export-release "Linus" build/linux/ship.x86_64; echo "exit code: $?"
ERROR: Invalid export preset name: Linus.
The following presets were detected in this project's `export_presets.cfg`:

        "Linux"
        "Linux Demo"
        "DLC Bonus"

   at: _fs_changed (editor/editor_node.cpp:1487)
...
exit code: <any>
$ godot --headless --quiet --export-release "Linux" nowhere/ship.x86_64; echo "exit code: $?"
ERROR: Prepare Template: The given export path doesn't exist.
   at: add_message (./editor/export/editor_export_platform.h:277)
ERROR: Project export for preset "Linux" failed.
   at: _fs_changed (editor/editor_node.cpp:1487)
...
exit code: <any>
```

In the second case Godot 4.8.0 also tends to crash while shutting down after the failed export (`ERROR: Parameter "singleton" is null` and `Aborted`, exit code 134 instead of 1). That is an engine bug, but harmless: the exit code is non-zero either way, which is all a build script should check.

Other useful details:

- The first export of a fresh checkout imports the project first (the "first_scan_filesystem" progress lines without `--quiet`). In CI, run `godot --headless --import` as a separate step, so import errors and export errors are easy to tell apart.
- The editor binary must be the same version as the templates. A 4.7 editor will not find `4.8.stable` templates and fails with a "No export template found" error.
- `--export-debug` uses the debug template and also sets the `debug` feature tag; `--export-release` sets `release`.
- On Windows use `godot.exe` or the `_console.exe` editor binary to see the output in a terminal.

## 6. What goes into the package

The best way to see what an export contains is to export a **ZIP** instead of a PCK: `--export-pack` writes the same files, and `unzip -l` lists them. The ZIP is also a valid pack: a game can load it like a PCK.

```console
$ cd ship
$ (godot --headless --quiet --export-pack "Linux" build/content.zip; true) >/dev/null 2>&1
$ unzip -Z1 build/content.zip | sort
.godot/exported/133200997/export-3070c538c03ee49b7677ff960a3f5195-main.scn
.godot/global_script_class_cache.cfg
.godot/imported/icon.svg-<any>.ctex
.godot/uid_cache.bin
art/icon.svg
art/icon.svg.import
data/credits.txt
data/levels.json
main.gd.remap
main.gdc
main.tscn.remap
project.binary
```

Every line has a reason:

- **`main.gdc` and `main.gd.remap`**: the script was compiled to *binary tokens* (`script_export_mode=2`: tokenized and compressed). The `.remap` file says "`res://main.gd` is really `res://main.gdc`". Tokenized scripts load faster and are smaller, but they are **not** protection: they decompile easily (use encryption, section 10, if you care). Mode `0` ships the plain text, which you need if you use the GDScript language server against an exported game, or if a tool reads your scripts as text.
- **`.godot/exported/…-main.scn` and `main.tscn.remap`**: the text scene was converted to the binary format (`.scn`), which loads faster. The project setting `editor/export/convert_text_resources_to_binary` (default `true`) controls this.
- **`.godot/imported/icon.svg-….ctex` and `art/icon.svg.import`**: imported assets are exported in their **imported** form, and normally the source file is *not* in the package. Code that opens `res://art/some_texture.png` with `FileAccess` works in the editor and fails in the export; use `load()`, which follows the `.import` file.
- **`art/icon.svg`**: the exception. The project icon (`application/config/icon`) and the boot splash image are also stored as source files, because the engine needs them before the import system is running (for the window icon and the splash screen).
- **`data/levels.json`**: JSON files are resources (they have a loader), so `all_resources` includes them.
- **`data/credits.txt`**: only there because of `include_filter="data/*.txt"`. Godot does not know `.txt`, `.md`, `.yaml`, `.csv` read by your own code, `.db` files, and so on: they are **non-resource files**, never exported unless an include filter names them.
- **`project.binary`**: the project settings, with feature overrides applied for this platform.
- **`.godot/uid_cache.bin`, `.godot/global_script_class_cache.cfg`**: the UID table (so `uid://` paths work) and the `class_name` table.

`tools/make_levels.gd` and `dlc/` are missing because of `exclude_filter`. Filters are globs relative to `res://` (`*` matches any text including `/`), separated by commas.

The resource filter modes (the **Resources** tab, "Export Mode"):

| `export_filter` | Editor label | What is exported |
|---|---|---|
| `all_resources` | Export all resources in the project | everything Godot can load |
| `scenes` | Export selected scenes (and dependencies) | the scenes in `export_files` and everything they use |
| `resources` | Export selected resources (and dependencies) | the files in `export_files` and everything they use |
| `exclude` | Export all resources except selected | everything except `export_files` (dependencies of other files still go in) |
| `customized` | Export as dedicated server / customized | per-file modes in `customized_files`: `"keep"`, `"strip"` (replace visuals with placeholders), `"remove"` |

Ways to keep files out of every export:

- A `.gdignore` file in a folder hides the whole folder from Godot (no import, not visible in the FileSystem dock, never exported). Use it for build outputs, raw art sources, documentation.
- `exclude_filter` per preset (as above).
- Files whose names start with `.` are ignored.
- Addons that only make sense in the editor (test frameworks, level editors) should be excluded with a filter such as `addons/gut/*, test/*`, otherwise their scripts end up in the game.

## 7. Feature tags

A **feature tag** is a string that describes the build the game is running in. `OS.has_feature("tag")` checks it at run time. Godot sets many tags automatically, and each preset can add **custom** tags.

```console
$ cd ship
$ (godot --headless --quiet --export-release "Linux Demo" build/demo/ship-demo.x86_64; true) >/dev/null 2>&1
$ ls build/demo
ship-demo.x86_64
$ ./build/demo/ship-demo.x86_64 --headless --no-header
G14 Ship 1.0.0
  debug build: false, editor: false
  demo: true, max level: 3
  levels.json: true, credits.txt: true, dev tool: false
  credits: Made with Godot 4.8 for the G14 guide.
```

The demo preset has `custom_features="demo"`, so `OS.has_feature("demo")` is true, and `game/max_level.demo=3` overrides `game/max_level`. It also has `binary_format/embed_pck=true`: the PCK is appended to the executable, so there is only one file to ship.

Here are the built-in tags, checked in each kind of build with a small script:

```gdscript
# file: features/print_features.gd
extends SceneTree


func _init() -> void:
	var tags: PackedStringArray = [
		"editor", "editor_hint", "editor_runtime", "template", "debug", "release",
		"pc", "mobile", "web", "linux", "windows", "macos", "android", "ios",
		"x86_64", "arm64", "64", "32", "double", "single",
		"threads", "nothreads", "movie", "dedicated_server",
		"s3tc", "bptc", "etc2", "astc",
	]
	var present: PackedStringArray = []
	for tag in tags:
		if OS.has_feature(tag):
			present.append(tag)
	print(" ".join(present))
	quit()
```

```console
$ godot --headless --no-header --script features/print_features.gd
editor editor_runtime debug pc linux x86_64 64 single threads s3tc bptc etc2
```

That is the editor binary running a script as if it were a game (`editor_runtime`). `astc` is missing because this project did not enable "Import ETC2 ASTC" (section 15); the texture-format tags follow the project's import settings in the editor and the export options in an export. The groups:

| Tags | Meaning |
|---|---|
| `editor`, `editor_hint`, `editor_runtime` | Running from an editor binary. `editor_hint` = inside the editor itself (tool scripts, plugins); `editor_runtime` = the game (or a `--script`) run by the editor binary. |
| `template`, `debug`, `release` | `template` = an exported game. `debug` = editor or debug template; `release` = release template. |
| `pc`, `mobile`, `web` | Platform family. |
| `linux`, `windows`, `macos`, `android`, `ios`, `visionos`, `web_android`, `web_ios`, `web_linuxbsd`, … | Platform (the `web_*` tags tell you the OS under the browser). |
| `x86_64`, `x86_32`, `arm64`, `arm32`, `rv64`, `wasm32`, `64`, `32` | CPU architecture. |
| `single`, `double` | Float precision of the build (`double` = a large-world build). |
| `threads`, `nothreads` | Whether the build has threads (relevant on the Web). |
| `s3tc`, `bptc`, `etc2`, `astc` | Texture compression formats the export supports (desktop: S3TC/BPTC; mobile: ETC2/ASTC). |
| `movie` | Running with `--write-movie` (section 33). |
| `dedicated_server` | Exported as a dedicated server. |
| your own | From the preset's **Features** tab (`custom_features`). |

### Overriding project settings per feature

Any project setting can have a variant with a suffix: `setting.tag`. When the tag is present, the variant wins. The engine's own defaults use this: `debug/file_logging/enable_file_logging` is `false`, but `enable_file_logging.pc` is `true`, so logging to a file is on only on desktop. Common uses:

```ini
display/window/size/viewport_width.mobile=720
rendering/renderer/rendering_method.mobile="mobile"
rendering/renderer/rendering_method.web="gl_compatibility"
application/config/name.demo="G14 Ship (Demo)"
application/run/flush_stdout_on_print.debug=true
```

In the editor, the Project Settings dialog has a **"+"** (**Add override for…**) in the context menu of every setting, or you type `name.tag` in the "Add" field at the top.

**Read your own settings with `get_setting_with_override()`.** This surprised me while writing the example: `ProjectSettings.get_setting("game/max_level")` returns the *base* value, 20, even in the demo build. The engine reads its own settings through the override-aware path; your code must ask for it:

```ini
; file: features/project.godot
config_version=5

[application]

config/name="G14 Features"

[game]

max_level=20
max_level.demo=3
max_level.debug=99
```

```gdscript
# file: features/overrides.gd
extends SceneTree


func _init() -> void:
	var key := "game/max_level"
	print("get_setting:               ", ProjectSettings.get_setting(key))
	print("get_setting_with_override: ", ProjectSettings.get_setting_with_override(key))
	print("as if 'demo' were set:     ",
			ProjectSettings.get_setting_with_override_and_custom_features(key, ["demo"]))
	quit()
```

```console
$ cd features
$ godot --headless --no-header --script overrides.gd
get_setting:               20
get_setting_with_override: 99
as if 'demo' were set:     3
```

The editor is a debug build, so `max_level.debug` wins. `get_setting_with_override_and_custom_features()` (new in 4.4) lets a tool ask "what would a build with these tags see?"; note that it uses *only* the given tags.

When to use what:

- **`OS.has_feature()` in code** for behavior: show a "Buy the full game" button in the demo, use touch controls on `mobile`, skip the quit button on `web`.
- **Setting overrides** for configuration: window size, renderer, limits.
- **Separate presets with custom tags** for build variants: `demo`, `steam`, `itch`, `playtest`, `china`.

To test a custom tag without exporting, use **Debug → Customize Run Instances…** in the editor: each instance has a **Feature Tags** field (and launch arguments).

## 8. PCK and ZIP packs, DLC and mods

A **pack** is a virtual file system: a list of paths (`res://…`) and their bytes. The exported game mounts its main pack as `res://`. Godot reads two pack formats:

- **PCK**: Godot's own format. Fast to open, can be **embedded** at the end of an executable, can be **encrypted**, can hold **patches** with delta encoding.
- **ZIP**: a normal ZIP archive with the same paths. Easy to inspect and to build with other tools; cannot be embedded or encrypted.

The main pack is found in this order: a pack embedded in the executable, then a `.pck` with the executable's name next to it. With the default `binary_format/embed_pck=false` you ship two files (`ship.x86_64` + `ship.pck`); with `true` you ship one, as the demo did in section 7.

The `--main-pack <file>` option runs any pack (PCK or ZIP) with a given engine binary, but only with the **editor** binary: export templates refuse it, as they refuse `--path` and a `project.godot` in the current folder, so that players cannot run arbitrary data with your executable (these are the options marked `X` in `godot --help`).

```console
$ cd ship
$ ./build/linux/ship.x86_64 --headless --no-header --main-pack build/content.zip
ERROR: `--main-pack` was specified on the command line, but this Godot binary was compiled without support for path overrides. Aborting.
To be able to use it, use the `disable_path_overrides=no` SCons option when compiling Godot.

   at: setup (main/main.cpp:1858)
$ cd build
$ godot --headless --no-header --main-pack content.zip
G14 Ship 1.0.0
  debug build: true, editor: true
  demo: false, max level: 20
  levels.json: true, credits.txt: true, dev tool: false
  credits: Made with Godot 4.8 for the G14 guide.
```

The editor binary running the exported pack is a quick way to test a pack without a full export. (It runs from `build/` because, inside the project folder, the editor would find `project.godot` first.)

### Loading more packs at run time: DLC and mods

`ProjectSettings.load_resource_pack(path, replace_files := true, offset := 0)` mounts another PCK or ZIP **on top of** `res://`. After that, its files are visible with normal `res://` paths, as if they had always been in the project. This is how Godot games do DLC, mods, and (section 9) patches.

The DLC preset from section 4 exports only `res://dlc/bonus.tscn` and its dependencies (`export_filter="resources"`). The main game excludes `dlc/*`, so the base game does not have the bonus level until the pack is present. `main.gd` loads every `.pck` from a `packs/` folder next to the executable.

```console
$ cd ship
$ mkdir -p build/linux/packs
$ (godot --headless --quiet --export-pack "DLC Bonus" build/linux/packs/bonus.pck; true) >/dev/null 2>&1
$ ./build/linux/ship.x86_64 --headless --no-header
  pack bonus.pck: loaded
G14 Ship 1.0.0
  debug build: false, editor: false
  demo: false, max level: 20
  levels.json: true, credits.txt: true, dev tool: false
  credits: Made with Godot 4.8 for the G14 guide.
  bonus level: hello from the DLC (res://dlc/bonus.gd)
```

What is inside a DLC pack:

```console
$ cd ship
$ (godot --headless --quiet --export-pack "DLC Bonus" build/bonus.zip; true) >/dev/null 2>&1
$ unzip -Z1 build/bonus.zip | sort
.godot/exported/133200997/export-60d6c2a12afee1d1abe011c3c901b7b1-bonus.scn
.godot/global_script_class_cache.cfg
.godot/uid_cache.bin
art/icon.svg
dlc/bonus.gd.remap
dlc/bonus.gdc
dlc/bonus.tscn.remap
project.binary
```

The script came along because the scene depends on it, and the project icon is in every pack (section 6). The pack also carries its own `uid_cache.bin` (Godot merges it, so `uid://` references to DLC files work after loading) and a `project.binary`, which is ignored when the pack is loaded at run time: **project settings never change after startup**.

How mounting works, and what surprises people:

- **Later packs win.** With `replace_files=true` (the default), a file in the new pack replaces a file with the same path. With `false`, existing files are kept and only new paths are added: use that for mods that may only *add* content.
- **Already-loaded resources do not change.** `load()` caches resources by path. If a scene or script was loaded before the pack was mounted, you keep the old version. Mount packs as early as possible: in the `_init()` of the first autoload, before any scene is loaded. The example loads them in the main scene's `_ready()`, which is fine for new files (the bonus level) but too late to replace `main.gd` itself.
- **Code in packs runs with full rights.** GDScript in a mod pack can read files, open sockets, and call `OS.execute()`. There is no sandbox. Only load packs you trust, and tell your players that mods are code.
- **Packs must come from the same Godot version** (major and minor) as the game. A 4.7 pack may load in 4.8 because the format did not change, but scripts compiled to binary tokens and binary resources are tied to the engine version that exported them.
- **C# projects:** the pack holds no C# code; a C# mod also needs its assembly loaded with `Assembly.LoadFile()` before mounting the pack ([guide 13](13-csharp-gdextension-and-editor-plugins.md)).
- **Offsets:** `offset` lets you load a pack stored inside another file (for example appended to a save file or to the executable).

To make a **mod kit**, give modders a copy of your project (or a stripped-down one with the classes mods may extend), let them build a pack with "Export PCK/ZIP" from their own preset, and load packs from a `mods/` folder in `user://`, usually with `replace_files=false`.

## 9. Patches

A **patch** is a pack that contains only the files that changed since one or more **base packs**. Patch export was added in Godot 4.4; **delta encoding** (store only the changed *bytes* of a file, not the whole file) was added in 4.6.

Suppose version 1.0.0 shipped with the `ship.pck` exported in section 5, and version 1.0.1 only fixes the credits text:

```text
# file: ship/data/credits.txt
Made with Godot 4.8 for the G14 guide.
Patch 1.0.1: thanks to everyone who reported bugs!
```

`--export-patch` compares the project with the base packs given in `--patches` (comma-separated) and writes only the differences. A ZIP version shows what is in it:

```console
$ cd ship
$ (godot --headless --quiet --export-patch "Linux" build/linux/packs/patch-1.0.1.pck --patches build/linux/ship.pck; true) >/dev/null 2>&1
$ (godot --headless --quiet --export-patch "Linux" build/patch-1.0.1.zip --patches build/linux/ship.pck; true) >/dev/null 2>&1
$ unzip -Z1 build/patch-1.0.1.zip | sort
.godot/exported/133200997/export-3070c538c03ee49b7677ff960a3f5195-main.scn
data/credits.txt
$ ./build/linux/ship.x86_64 --headless --no-header
  pack bonus.pck: loaded
  pack patch-1.0.1.pck: loaded
G14 Ship 1.0.0
  debug build: false, editor: false
  demo: false, max level: 20
  levels.json: true, credits.txt: true, dev tool: false
  credits: Patch 1.0.1: thanks to everyone who reported bugs!
  bonus level: hello from the DLC (res://dlc/bonus.gd)
```

The patch holds the changed `credits.txt`, as expected, and also `main.scn`, which did not change. The reason is instructive: the binary scene differs by four bytes between the two exports. Recent Godot versions (4.7 and 4.8) give every node in a scene a `unique_id`, saved in the `.tscn` as `[node name="Main" type="Node" unique_id=184797639]`. The scenes of this guide were written by hand without those IDs, so every export invents new random ones, and the converted `main.scn` is never byte-identical. Scenes saved by the editor have stable IDs (and a `uid=` in their header), so in a real project only changed files end up in the patch. If a patch is unexpectedly large, list it as a ZIP and look for files like this.

Note also that the version still says `1.0.0`: `project.binary` is only read at startup from the main pack, and a patch never changes project settings. If you change a project setting, ship a full build.

Rules for patches:

- **Your game loads them.** Godot does not look for patches by itself. Load them in order (oldest first) with `load_resource_pack()`, early, from an autoload's `_init()`:

  ```gdscript
  # In an autoload listed first in Project Settings > Globals > Autoload.
  extends Node


  func _init() -> void:
  	var dir := OS.get_executable_path().get_base_dir().path_join("patches")
  	if not DirAccess.dir_exists_absolute(dir):
  		return
  	var names := DirAccess.get_files_at(dir)
  	names.sort()  # patch-1.0.1.pck, patch-1.0.2.pck, ...
  	for file_name in names:
  		if file_name.ends_with(".pck"):
  			ProjectSettings.load_resource_pack(dir.path_join(file_name))
  ```

  Because the autoload's script is already loaded when its `_init()` runs, a patch cannot replace the loader script itself. Keep the loader small and stable.
- **Base packs in the preset.** Instead of `--patches`, list the base packs in the preset's **Patching** tab (`patches=PackedStringArray("build/linux/ship.pck")` in `export_presets.cfg`), and **Export PCK/ZIP… → Export as Patch** in the dialog. For 1.0.2, list `ship.pck` *and* `patch-1.0.1.pck`, so the new patch does not repeat what 1.0.1 already contains.
- **Keep the exact base packs.** Archive every shipped PCK. Re-exporting an old version is not guaranteed to produce identical bytes.
- **Delta encoding** (`patch_delta_encoding=true` in the preset, Patching tab): for each changed file, store a binary diff against the base pack's version if it saves at least `patch_delta_min_reduction` (a fraction). The diff is compressed with Zstandard (`patch_delta_compression_level_zstd`, default 19). `patch_delta_include_filters` / `patch_delta_exclude_filters` choose which files may be delta-encoded. Delta patches require the base packs at run time to be **exactly** the ones you listed, loaded in the same order; a mismatch breaks the patched files. They also make loading the patched files slower. Diffs of compressed data are large, so to get small deltas also turn off compression for the patched content (the `script_export_mode` 1 instead of 2 for scripts, the "Compress Binary Resources" editor setting for resources).
- Store platforms (Steam, Google Play, the App Store) have their own update mechanisms that already send binary diffs of whole files. Patch PCKs matter most for self-distributed games and for launchers that download updates themselves.

## 10. Encryption

A PCK can be encrypted with AES-256 (CFB mode). There are two levels: encrypt **file contents** (`encrypt_pck=true`, with `encryption_include_filters` / `encryption_exclude_filters` choosing which files), and also encrypt the **directory** (`encrypt_directory=true`), so nobody can even list the file names.

Encryption needs a 256-bit key, written as 64 hexadecimal characters. Generate one, keep it secret, and never commit it:

```console
$ # skip-test (prints a different random key every time)
$ openssl rand -hex 32
<64 hexadecimal characters>
```

The editor stores the key in `.godot/export_credentials.cfg` (**Encryption** tab, "Encryption Key"); on the command line, the environment variable **`GODOT_SCRIPT_ENCRYPTION_KEY`** overrides it. (Each command in the console blocks of this guide runs in its own shell, so environment variables are given on the same line as the command.)

The rest of the guide uses more presets than section 4 showed: one per platform. Here is the complete file (version 2), which replaces the first one. The new presets are explained in the sections that use them.

```ini
; file: ship/export_presets.cfg
; Version 2: every preset used in this guide.

[preset.0]

name="Linux"
platform="Linux"
runnable=true
dedicated_server=false
custom_features=""
export_filter="all_resources"
include_filter="data/*.txt"
exclude_filter="tools/*, dlc/*"
export_path="build/linux/ship.x86_64"
script_export_mode=2

[preset.0.options]

binary_format/embed_pck=false
binary_format/architecture="x86_64"
texture_format/s3tc_bptc=true
texture_format/etc2_astc=false

[preset.1]

name="Linux Demo"
platform="Linux"
runnable=false
custom_features="demo"
export_filter="all_resources"
include_filter="data/*.txt"
exclude_filter="tools/*, dlc/*"
export_path="build/demo/ship-demo.x86_64"

[preset.1.options]

binary_format/embed_pck=true
binary_format/architecture="x86_64"

[preset.2]

name="DLC Bonus"
platform="Linux"
runnable=false
export_filter="resources"
export_files=PackedStringArray("res://dlc/bonus.tscn")
include_filter=""
exclude_filter=""
export_path="build/linux/packs/bonus.pck"

[preset.2.options]

binary_format/architecture="x86_64"

[preset.3]

name="Linux Encrypted"
platform="Linux"
runnable=false
export_filter="all_resources"
include_filter="data/*.txt"
exclude_filter="tools/*, dlc/*"
export_path="build/encrypted/ship.x86_64"
encrypt_pck=true
encrypt_directory=true
encryption_include_filters="*"
encryption_exclude_filters=""
seed=0

[preset.3.options]

binary_format/architecture="x86_64"

[preset.4]

name="Windows"
platform="Windows Desktop"
runnable=true
export_filter="all_resources"
include_filter="data/*.txt"
exclude_filter="tools/*, dlc/*"
export_path="build/windows/ship.exe"

[preset.4.options]

binary_format/architecture="x86_64"
binary_format/embed_pck=false
application/modify_resources=true
application/icon="res://art/icon.svg"
application/file_version="1.0.0.0"
application/product_version="1.0.0.0"
application/company_name="G14 Example"
application/product_name="G14 Ship"
application/file_description="G14 Ship"
application/copyright="(c) 2026 G14 Example"
debug/export_console_wrapper=1
codesign/enable=false

[preset.5]

name="Web"
platform="Web"
runnable=true
export_filter="all_resources"
include_filter="data/*.txt"
exclude_filter="tools/*, dlc/*"
export_path="build/web/index.html"

[preset.5.options]

variant/thread_support=false
variant/extensions_support=false
html/canvas_resize_policy=2
html/focus_canvas_on_start=true
progressive_web_app/enabled=false
vram_texture_compression/for_desktop=true
vram_texture_compression/for_mobile=false

[preset.6]

name="Web Threads"
platform="Web"
runnable=false
export_filter="all_resources"
include_filter="data/*.txt"
exclude_filter="tools/*, dlc/*"
export_path="build/web-threads/index.html"

[preset.6.options]

variant/thread_support=true
progressive_web_app/enabled=true
progressive_web_app/ensure_cross_origin_isolation_headers=true

[preset.7]

name="Server"
platform="Linux"
runnable=false
dedicated_server=true
export_filter="customized"
customized_files={
"res://": "strip",
"res://dlc/": "remove",
"res://tools/": "remove"
}
include_filter="data/*.txt"
exclude_filter=""
export_path="build/server/ship-server.x86_64"

[preset.7.options]

binary_format/embed_pck=true
binary_format/architecture="x86_64"

[preset.8]

name="Android"
platform="Android"
runnable=false
export_filter="all_resources"
include_filter="data/*.txt"
exclude_filter="tools/*, dlc/*"
export_path="build/android/ship.apk"

[preset.8.options]

gradle_build/use_gradle_build=false
architectures/arm64-v8a=true
architectures/x86_64=false
package/unique_name="org.example.g14ship"
package/name="G14 Ship"
version/code=1
version/name=""
screen/immersive_mode=true

[preset.9]

name="Android AAR"
platform="Android"
runnable=false
export_filter="all_resources"
include_filter="data/*.txt"
exclude_filter="tools/*, dlc/*"
export_path="build/aar/ship.aar"

[preset.9.options]

gradle_build/use_gradle_build=true
gradle_build/export_format=2
architectures/arm64-v8a=true
architectures/x86_64=false
package/unique_name="org.example.g14ship"
```

Export the encrypted preset with a key, and run it:

```console
$ cd ship
$ mkdir -p build/encrypted
$ (GODOT_SCRIPT_ENCRYPTION_KEY=6a1f3c0e9b2d4f8a7c5e1b3d9f0a2c4e6b8d0f1a3c5e7b9d2f4a6c8e0b1d3f5a godot --headless --quiet --export-release "Linux Encrypted" build/encrypted/ship.x86_64; true) >/dev/null 2>&1
$ env -u DISPLAY -u WAYLAND_DISPLAY ./build/encrypted/ship.x86_64 --headless --no-header
ERROR: The MD5 sum of the decrypted file does not match the expected value. It could be that the file is corrupt, or that the provided decryption key is invalid.
   at: open_and_parse (core/io/file_access_encrypted.cpp:90)
ERROR: Can't open encrypted pack directory.
   at: try_open_pack (core/io/file_access_pack.cpp:348)
ERROR: The MD5 sum of the decrypted file does not match the expected value. It could be that the file is corrupt, or that the provided decryption key is invalid.
   at: open_and_parse (core/io/file_access_encrypted.cpp:90)
ERROR: Can't open encrypted pack directory.
   at: try_open_pack (core/io/file_access_pack.cpp:348)
ERROR: Error: Couldn't load project data at path "<any>/ship/build/encrypted". Is the .pck file missing?

"project.godot" was found in the current working directory. To be able to load a project from the CWD, use the `disable_path_overrides=no` SCons option when compiling Godot.

   at: setup (main/main.cpp:2114)
```

(`env -u DISPLAY -u WAYLAND_DISPLAY` hides the desktop from the game for this one command. When an exported game cannot load its data, it shows the error in a **message box** too, even with `--headless`, and waits for a click; without a display it only prints. Players see that box when your PCK is missing or damaged.)

The export worked, but the game cannot open its own pack. This is expected, and it is the most important fact about PCK encryption: **the key is compiled into the export template**. The official templates contain an all-zero key, so they cannot read a pack encrypted with your key. The last error also shows a security feature of export templates: they refuse to load a `project.godot` from the current folder, so a player cannot replace your game's data by dropping a project next to it.

To use encryption you must **compile your own export template** with the same key. This was not done for this guide (a template build takes a long time and the full engine build toolchain), but the procedure is:

```console
$ # skip-test (needs the Godot 4.8 source and a full C++ toolchain; takes a long time)
$ git clone --depth 1 --branch 4.8-stable https://github.com/godotengine/godot.git
$ cd godot
$ export SCRIPT_AES256_ENCRYPTION_KEY=6a1f3c0e9b2d4f8a7c5e1b3d9f0a2c4e6b8d0f1a3c5e7b9d2f4a6c8e0b1d3f5a
$ scons platform=linuxbsd target=template_release production=yes
$ ls bin/
godot.linuxbsd.template_release.x86_64
```

Then set the preset's `custom_template/release` to that file, and use the same key for the export. Repeat for every platform you ship (and for `template_debug` if you ship debug builds).

How much protection is this? Less than people hope. The key is inside the executable, and anyone with a debugger or a disassembler can extract it; tools that do this for Godot games exist. Encryption stops casual browsing of your files and simple asset extraction, nothing more. Do not put secrets (API keys, server passwords) in a game, encrypted or not: if the game can read it, so can a determined player.

## 11. Debug and release templates, size and stripping

**Debug or release?** Ship release builds. Use debug builds for testers and for remote debugging on devices: they connect to the editor's debugger, print better errors, keep `assert()`, and support the debug-draw options. The differences that matter to your code:

| | Debug template | Release template |
|---|---|---|
| `OS.is_debug_build()` | `true` | `false` |
| feature tags | `debug` | `release` |
| `assert(cond, msg)` | checked | **removed** (the condition is not even evaluated, so never put side effects in it) |
| `print_debug()`, `push_error` backtraces | file and line | less detail |
| GDScript warnings, error checks | yes | fewer |
| remote debugger, profilers | yes | no |
| performance | slower (extra checks) | optimized |

**Size.** An export is the template plus your data. The template is the larger part for small games:

```console
$ ls -l ~/.local/share/godot/export_templates/4.8.stable/{linux_release.x86_64,windows_release_x86_64.exe,web_nothreads_release.zip,android_release.apk} | awk '{print $5, $9}' | sed 's|/.*/||'
102850785 android_release.apk
75827976 linux_release.x86_64
9705503 web_nothreads_release.zip
104544768 windows_release_x86_64.exe
```

About 76 MB for the Linux binary, 32 MB of WebAssembly for the web (more in section 14), and an APK that contains the engine for four CPU architectures (an export only keeps the architectures you enable). Ways to make the game smaller, from cheap to expensive:

1. **Export only what is used.** Use `exclude_filter` and `.gdignore` (section 6). Check the ZIP listing.
2. **Compress assets well.** Texture compression modes, audio as Ogg Vorbis rather than WAV, `.glb` with only used animations. [Guide 04](04-resources-data-and-saving.md) covers import options.
3. **Compress the download.** Executables compress well: distribute ZIPs or installers; serve web builds with Brotli or gzip.
4. **Android: one architecture per upload.** Use Android App Bundles (AAB, `gradle_build/export_format=1`) for Google Play, which delivers only the matching architecture to each phone.
5. **Build a smaller template.** Compile the engine yourself without what you do not use. The editor can produce a **build profile** for you: **Project → Tools → Engine Compilation Configuration Editor…** detects which classes your project uses and saves a `.gdbuild` file; pass it to SCons with `build_profile=path/to/profile.gdbuild`. Common SCons options for small templates: `target=template_release production=yes optimize=size_extra lto=full disable_3d=yes` (2D-only games), `module_<name>_enabled=no` to drop modules (for example `module_text_server_adv_enabled=no module_text_server_fb_enabled=yes` replaces the complex text layout server with the simpler one, if you do not need Arabic, Hindi, Thai, etc.). Web templates built this way can shrink a lot. This is advanced work and was not done for this guide.

**Debug symbols.** The official templates are stripped: a crash backtrace shows addresses but no function names (section 21). New in 4.8, the desktop exporters have an option **`debug/export_debug_symbols`**, meant for templates that come with separate debug-symbol files (for example a custom build): the export then copies the symbols next to the game, so you can keep them for crash analysis. With the official 4.8 templates, enabling it produced no extra file on this machine.

## 12. Linux and Windows

**Linux** exports are a single ELF executable for the chosen architecture (`x86_64`, `x86_32`, `arm64`, `arm32`, plus `rv64`, `ppc64`, `loongarch64` if you build those templates yourself) and a PCK, or one file with the PCK embedded. The executable needs a normal desktop Linux (glibc, X11 or Wayland, Vulkan or OpenGL drivers). Tips:

- Ship a `.tar.gz` (or `.zip`) that keeps the executable bit; or an AppImage/Flatpak/Snap built with their own tools; or upload to Steam.
- Players can choose the display server with `--display-driver wayland` or `x11`, and the renderer with `--rendering-driver opengl3` if Vulkan does not work.
- The **SSH Remote Deploy** options (`ssh_remote_deploy/*`) let one-click deploy copy and run the game on another machine over SSH.

**Windows** exports produce a `.exe` and a `.pck`. With **`debug/export_console_wrapper`** (`0` no, `1` debug only (default), `2` always), the export adds a small `*.console.exe` that starts the game with a console window attached, so `print()` output is visible: useful for testers.

```console
$ cd ship
$ mkdir -p build/windows
$ (godot --headless --quiet --export-debug "Windows" build/windows/ship.exe; true) >/dev/null 2>&1
$ ls build/windows
ship.console.exe
ship.exe
ship.pck
$ file build/windows/ship.exe build/windows/ship.console.exe
build/windows/ship.exe:         PE32+ executable for MS Windows 5.02 (GUI), x86-64, 14 sections
build/windows/ship.console.exe: PE32+ executable for MS Windows 5.02 (console), x86-64, 12 sections
$ strings -el build/windows/ship.exe | grep -A1 -x -E 'ProductName|CompanyName|FileVersion'
FileVersion
1.0.0.0
--
CompanyName
G14 Example
ProductName
G14 Ship
```

With `application/modify_resources=true` (the default), the exporter writes the icon and the version information into the `.exe` itself; this works on any OS, without the `rcedit` tool that Godot 3 and early 4.x needed. The icon comes from `application/icon` (or `application/config/windows_native_icon`, a `.ico` file); an SVG or PNG is converted to a multi-size `.ico`.

The exported game was **not run** here: this Linux machine has no Windows and no Wine. On Windows you double-click `ship.exe`, or run `ship.console.exe` in a terminal to see the output.

Other Windows options:

- **Code signing** (`codesign/*`): unsigned executables trigger SmartScreen warnings ("Windows protected your PC"). Godot signs with `signtool` on Windows or `osslsigncode` on Linux/macOS (editor setting `export/windows/osslsigncode`), using a certificate from a certificate authority. Signing was not done here (it needs a paid certificate).
- **Direct3D 12 and ANGLE**: `application/export_d3d12` copies the D3D12 Agility SDK DLLs next to the game when you use the D3D12 rendering driver; `application/export_angle` copies the ANGLE DLLs used by the Compatibility renderer as a fallback where native OpenGL drivers are poor.
- **Architectures**: `x86_64`, `x86_32`, `arm64` (Windows on ARM).

## 13. Dedicated server exports

A **dedicated server** is a build of your game that runs without a window or audio, on a machine in a data center, and hosts multiplayer matches ([guide 12](12-networking-multiplayer-and-threads.md) covers the networking). Any export template can run headless, so a server is mostly a normal export with two differences:

1. **`dedicated_server=true`**: the game gets the `dedicated_server` feature tag and starts in headless mode automatically, without `--headless`.
2. **`export_filter="customized"`** with **`customized_files`**: a mode per file or folder: `"strip"` replaces visual resources (textures, meshes, materials) by **placeholders** that keep their size and type but no pixels or vertices, `"keep"` exports them unchanged, `"remove"` leaves them out. Folder paths end with `/`. In the editor: preset → **Resources** tab → Export Mode "Export as dedicated server", then a mode per file in the tree.

The server preset of section 10 strips everything, removes the DLC folder and the tools. Here a test script shows what happens to the icon texture:

```gdscript
# file: ship/tools/server_probe.gd
extends SceneTree
## Run with --script in an exported server: shows what "strip" did to a texture.


func _init() -> void:
	var icon: Texture2D = load("res://art/icon.svg")
	print("dedicated_server: ", OS.has_feature("dedicated_server"),
			", display: ", DisplayServer.get_name())
	print("icon: ", icon.get_class(), " ", icon.get_size())
	quit()
```

That file is in `tools/`, which the server preset removes, so it is run from outside the pack with the editor (for comparison) and then compared with the server's view of `main.gd`:

```console
$ cd ship
$ mkdir -p build/server
$ (godot --headless --quiet --export-release "Server" build/server/ship-server.x86_64; true) >/dev/null 2>&1
$ ls build/server
ship-server.x86_64
$ ./build/server/ship-server.x86_64 --no-header
G14 Ship 1.0.0
  debug build: false, editor: false
  demo: false, max level: 20
  levels.json: true, credits.txt: true, dev tool: false
  credits: Patch 1.0.1: thanks to everyone who reported bugs!
$ godot --headless --no-header --script tools/server_probe.gd
dedicated_server: false, display: headless
icon: CompressedTexture2D (128.0, 128.0)
$ (godot --headless --quiet --export-pack "Server" build/server-content.zip; true) >/dev/null 2>&1
$ unzip -Z1 build/server-content.zip | grep -E 'icon|dlc|tools' | sort
.godot/exported/<any>/export-<any>-icon.res
art/icon.svg
art/icon.svg.import
```

The server started without `--headless` and without a window. There is no `dlc/` or `tools/` in its pack. The icon was exported as a small `.res` file (a `PlaceholderTexture2D` that only remembers its size) instead of the compressed texture: on a big game this removes most of the size, and the server never loads image data into memory. The source `icon.svg` is still there because it is the project icon (section 6).

Server tips:

- Use the same project as the client, so both share scenes and scripts; separate behavior with `OS.has_feature("dedicated_server")`.
- `"strip"` keeps the *resource types*, so code like `sprite.texture.get_size()` still works on the server. Code that reads pixels (`get_image()`) does not.
- Run the server with a process manager (systemd, Docker), and give it a clean way to stop (an admin command or RPC that saves state and calls `get_tree().quit()`).
- Linux ARM64 servers are cheaper on some clouds: set `binary_format/architecture="arm64"`.

## 14. Web

A web export runs the engine compiled to **WebAssembly** in the browser, with WebGL 2. Only the **Compatibility** renderer works on the Web (WebGPU support is not in 4.8), so if your project uses Forward+ or Mobile, add the override `rendering/renderer/rendering_method.web="gl_compatibility"` and test with that renderer. The export writes a folder of files around `index.html`:

```console
$ cd ship
$ mkdir -p build/web build/web-threads
$ (godot --headless --quiet --export-release "Web" build/web/index.html; true) >/dev/null 2>&1
$ ls -l build/web | awk 'NR > 1 {print $5, $9}'
6605 index.apple-touch-icon.png
2968 index.audio.position.worklet.js
7298 index.audio.worklet.js
5436 index.html
2394 index.icon.png
282807 index.js
<any> index.pck
21443 index.png
32012415 index.wasm
```

| File | What it is |
|---|---|
| `index.html` | The page: a canvas, a loading bar, and a `GODOT_CONFIG` object with the export options. Replace it with `html/custom_html_shell`, or add tags with `html/head_include`. |
| `index.js` | Emscripten's loader and Godot's JavaScript glue (the `Engine` class). |
| `index.wasm` | The engine (32 MB). |
| `index.pck` | Your game data. |
| `index.audio.worklet.js`, `index.audio.position.worklet.js` | Audio processing on the audio thread. |
| `index.png`, `index.icon.png`, `index.apple-touch-icon.png` | Boot splash and icons. |

The WebAssembly file is big but compresses to less than a third, and web servers should send it compressed:

```console
$ cd ship
$ gzip -9 -c build/web/index.wasm | wc -c | awk '{printf "%.1f MB gzipped\n", $1 / 1000000}'
9.6 MB gzipped
```

### Serving the files

Browsers do not run a web export from `file://`. You need a web server. For testing, Python's built-in one is enough:

```console
$ python3 -m http.server 57140 --bind 127.0.0.1 --directory ship/build/web &
$ curl -s http://127.0.0.1:57140/index.html | grep -o '<title>.*</title>\|GODOT_THREADS_ENABLED = [a-z]*'
<title>G14 Ship</title>
GODOT_THREADS_ENABLED = false
$ curl -s -o /dev/null -w '%{http_code} %{content_type} %{size_download}\n' http://127.0.0.1:57140/index.wasm
200 application/wasm 32012415
```

Then open `http://127.0.0.1:57140/` in a browser. (Opening a browser was not part of this test; the `curl` calls show that the server delivers the page and the engine with the right `application/wasm` type, which browsers require for fast WebAssembly compilation.) The editor can do all this for you: with a runnable Web preset, the **Remote Deploy** button (the HTML5 icon at the top right) exports, starts a local server, and opens the browser.

### Threads or no threads

Since Godot 4.3, web exports come in two **variants** (`variant/thread_support`):

- **No threads** (default, `false`): runs everywhere, on any web host, also inside iframes on itch.io and other portals. Audio runs on the main thread, so it can crackle if a frame takes too long; raising the project setting `audio/driver/output_latency.web` helps.
- **Threads** (`true`): needs `SharedArrayBuffer`, which browsers only allow on pages that are **cross-origin isolated**. The server must send two HTTP headers on every file: `Cross-Origin-Opener-Policy: same-origin` and `Cross-Origin-Embedder-Policy: require-corp`. Use it when you need `Thread`/`WorkerThreadPool` performance or better audio, and you control the server.

Python's simple server does not send those headers. Here is one that does:

```python
# file: serve.py
"""Serve a folder with the headers a threaded Godot web export needs."""
import http.server
import sys


class IsolatedHandler(http.server.SimpleHTTPRequestHandler):
    def end_headers(self):
        self.send_header("Cross-Origin-Opener-Policy", "same-origin")
        self.send_header("Cross-Origin-Embedder-Policy", "require-corp")
        self.send_header("Cache-Control", "no-cache")
        super().end_headers()


if __name__ == "__main__":
    port, folder = int(sys.argv[1]), sys.argv[2]
    handler = lambda *args: IsolatedHandler(*args, directory=folder)
    http.server.ThreadingHTTPServer(("127.0.0.1", port), handler).serve_forever()
```

```console
$ cd ship
$ (godot --headless --quiet --export-release "Web Threads" build/web-threads/index.html; true) >/dev/null 2>&1
$ ls build/web-threads
index.144x144.png
index.180x180.png
index.512x512.png
index.apple-touch-icon.png
index.audio.position.worklet.js
index.audio.worklet.js
index.html
index.icon.png
index.js
index.manifest.json
index.offline.html
index.pck
index.png
index.service.worker.js
index.wasm
$ python3 ../serve.py 57141 build/web-threads &
$ curl -sI http://127.0.0.1:57141/index.html | grep -i '^cross-origin'
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
$ curl -s http://127.0.0.1:57141/index.html | grep -o 'GODOT_THREADS_ENABLED = [a-z]*'
GODOT_THREADS_ENABLED = true
```

The threaded preset also enabled the **Progressive Web App** options, which add a manifest, icons, an offline page and a **service worker**. With `progressive_web_app/ensure_cross_origin_isolation_headers=true`, the service worker adds the two headers itself on hosts where you cannot configure the server (GitHub Pages, for example): the first load reloads the page once, after which threads work. Real hosting tips: configure the headers on your server (nginx: `add_header`; Netlify/Cloudflare: a `_headers` file), serve `.wasm` with `Content-Type: application/wasm`, and enable Brotli or gzip.

Other web-specific points:

- **`variant/extensions_support`** selects the `dlink` templates, needed only for GDExtension libraries compiled for the web. They are slower to start; leave it off otherwise.
- **Audio and input need a user gesture**: browsers start audio only after a click or key press. Show a "Click to start" screen.
- **`user://`** on the Web lives in the browser's IndexedDB; it is per site and the user can clear it.
- **No `OS.execute()`, no raw sockets**: networking is `HTTPRequest`, `WebSocketPeer` and WebRTC only ([guide 12](12-networking-multiplayer-and-threads.md)).
- **JavaScript bridge**: `JavaScriptBridge.eval()` and `JavaScriptBridge.get_interface()` call into the page (the Burraco case study uses it).
- **Mobile browsers** add the `web_android` / `web_ios` tags; textures need `vram_texture_compression/for_mobile=true` (ETC2/ASTC) to look right there, at the cost of a bigger download.
- New in 4.8: the **Web editor** (the editor running in a browser) can debug the games it runs: the game and the editor talk through a browser **MessagePort** instead of a TCP socket, so breakpoints and the remote scene tree work there too. Exported web games still cannot be remote-debugged from a desktop editor, because browsers do not allow raw TCP.

## 15. Android

Android exports produce an **APK** (install directly), an **AAB** (Android App Bundle, required by Google Play) or, new in 4.8, an **AAR** (an Android library that embeds the game in another Android app). Android needs more setup than any other platform: a Java JDK, the Android SDK, and a signing key.

### What you need

| Tool | Why | Editor setting |
|---|---|---|
| **Android SDK** (platform-tools, build-tools, a platform) | `apksigner` to sign, `adb` to install, the platform to compile Gradle builds | `export/android/android_sdk_path` |
| **Java JDK 17 or newer** (a full JDK with `javac`, not a JRE) | runs `apksigner` and Gradle | `export/android/java_sdk_path` |
| **A keystore** | every APK must be signed; debug builds use a debug key, release builds your own key | `export/android/debug_keystore*` |

New in 4.8: the **Android SDK Manager**. If the paths are empty, the editor offers to download and set up the Android SDK and a Java SDK for you ("Setup Android SDK?", "Setup Java SDK?" dialogs, from **Editor Settings → Export → Android** or when you add an Android preset). It installs the command-line tools, accepts the licenses, and installs the packages Godot needs. On first use the editor also generates a debug keystore (`keystores/debug.keystore` in the editor data folder) with `keytool`. This machine already had an SDK in `/opt/android/sdks`, so the SDK manager was not used.

For headless and CI use, the editor settings live in `~/.config/godot/editor_settings-4.8.tres`, and Godot also reads signing data from environment variables, which keeps secrets out of files: `GODOT_ANDROID_KEYSTORE_DEBUG_PATH`, `GODOT_ANDROID_KEYSTORE_DEBUG_USER`, `GODOT_ANDROID_KEYSTORE_DEBUG_PASSWORD`, and the same three with `RELEASE`.

### A self-contained editor for builds

To avoid touching the global editor settings (useful in CI, and when two projects need different JDKs), this guide uses Godot's **self-contained mode**: if a file named `._sc_` (or `_sc_`) is next to the editor binary, the editor keeps its settings, caches and keystores in an `editor_data/` folder beside it, and ignores `~/.config/godot`. Export templates are then looked up in `editor_data/export_templates/`, so link the installed ones there.

```console
$ mkdir -p android-editor/editor_data/export_templates
$ cp "$(readlink -f "$(command -v godot)")" android-editor/godot
$ touch android-editor/._sc_
$ ln -sfn ~/.local/share/godot/export_templates/4.8.stable android-editor/editor_data/export_templates/4.8.stable
$ ls -A android-editor
._sc_
editor_data
godot
```

Its editor settings, with the SDK and the JDK of this machine (adjust both paths to yours; Gradle needs a JDK that it supports, and the Gradle 8.14 used by the 4.8 template does not run on JDK 25, so JDK 21 is used):

```ini
; file: android-editor/editor_data/editor_settings-4.8.tres
[gd_resource type="EditorSettings" format=3]

[resource]
export/android/android_sdk_path = "/opt/android/sdks"
export/android/java_sdk_path = "/usr/lib64/jvm/java-21-openjdk-21"
```

### A debug APK

First a debug keystore. `keytool` comes with the JDK; the alias and passwords below are the conventional Android debug values:

```console
$ cd ship
$ mkdir -p build/android
$ keytool -genkeypair -keystore build/debug.keystore -storepass android -alias androiddebugkey -keypass android -keyalg RSA -keysize 2048 -validity 10000 -dname "CN=Android Debug,O=Android,C=US"
Generating 2048-bit RSA key pair and self-signed certificate (SHA384withRSA) with a validity of 10,000 days
	for: CN=Android Debug, O=Android, C=US
$ GODOT_ANDROID_KEYSTORE_DEBUG_PATH=$PWD/build/debug.keystore GODOT_ANDROID_KEYSTORE_DEBUG_USER=androiddebugkey GODOT_ANDROID_KEYSTORE_DEBUG_PASSWORD=android ../android-editor/godot --headless --quiet --export-debug "Android" build/android/ship.apk
ERROR: Cannot export project with preset "Android" due to configuration errors:
ETC2/ASTC texture compression is required for Android export. In the Project Settings, search for 'ETC2' in the search field, or enable 'Advanced Settings', and go to Rendering > Textures > VRAM Compression to enable 'Import ETC2 ASTC'.

   at: _fs_changed (editor/editor_node.cpp:1471)
ERROR: Project export for preset "Android" failed.
   at: _fs_changed (editor/editor_node.cpp:1487)
...
```

Desktop GPUs use S3TC/BPTC compressed textures, phones use ETC2/ASTC. The project must import textures in both formats to export for both. Version 2 of `project.godot` turns that on:

```ini
; file: ship/project.godot
config_version=5

[application]

config/name="G14 Ship"
config/version="1.0.0"
config/icon="res://art/icon.svg"
run/main_scene="res://main.tscn"

[game]

max_level=20
max_level.demo=3

[rendering]

textures/vram_compression/import_etc2_astc=true
```

```console
$ cd ship
$ (godot --headless --quiet --import; true) >/dev/null 2>&1
$ (GODOT_ANDROID_KEYSTORE_DEBUG_PATH=$PWD/build/debug.keystore GODOT_ANDROID_KEYSTORE_DEBUG_USER=androiddebugkey GODOT_ANDROID_KEYSTORE_DEBUG_PASSWORD=android ../android-editor/godot --headless --quiet --export-debug "Android" build/android/ship.apk; true) >/dev/null 2>&1
$ ls build/android
ship.apk
ship.apk.idsig
$ /opt/android/sdks/build-tools/37.0.0/aapt2 dump badging build/android/ship.apk 2>/dev/null | head -4
package: name='org.example.g14ship' versionCode='1' versionName='1.0.0' platformBuildVersionName='16' platformBuildVersionCode='36' compileSdkVersion='36' compileSdkVersionCodename='16'
install-location:'auto'
minSdkVersion:'24'
targetSdkVersion:'36'
$ /opt/android/sdks/build-tools/37.0.0/apksigner verify --print-certs build/android/ship.apk 2>/dev/null | head -1
V3.0 Signer: certificate DN: CN=Android Debug, O=Android, C=US
$ unzip -Z1 build/android/ship.apk | grep -E '^lib/|^assets/main' | sort
assets/main.gd.remap
assets/main.gdc
assets/main.tscn.remap
lib/arm64-v8a/libc++_shared.so
lib/arm64-v8a/libgodot_android.so
```

What happened: without Gradle (`gradle_build/use_gradle_build=false`), the exporter takes the prebuilt `android_debug.apk` template, removes the architectures you did not enable, puts your project files under `assets/` (the APK *is* the pack), rewrites the manifest (package name, version, permissions, icons), aligns the file and signs it with `apksigner` (the `.idsig` file is the signature for incremental installs, APK signature scheme v4). `versionName` came from `application/config/version` because the preset's `version/name` is empty.

The APK was **not installed or run**: this machine has no Android phone or emulator. With a phone in USB debugging mode you would run `adb install -r build/android/ship.apk`, or use **one-click deploy** in the editor (mark the Android preset as runnable, connect the phone, click the Android icon at the top right): it exports a debug build, installs it, starts it, and connects the remote debugger, so breakpoints, the remote scene tree and the profilers work on the phone. A runnable Android preset makes the editor poll `adb` for devices in the background (in a headless export you see `cannot connect to daemon at tcp:5037` if no adb server is running); that is why the preset in this guide is not runnable.

**Release builds** need your own upload key, created once and kept forever (if you lose it, you cannot update the app; Google Play App Signing can protect you from that): `keytool -genkeypair -keystore release.keystore -alias mygame -keyalg RSA -keysize 2048 -validity 10000`, then pass it with the `GODOT_ANDROID_KEYSTORE_RELEASE_*` variables or the preset's `keystore/release*` options (stored in `.godot/export_credentials.cfg`), and export with `--export-release`. For Google Play, export an **AAB** (`gradle_build/export_format=1`), which requires a Gradle build.

### Gradle builds and the `android/` folder

A **Gradle build** (`gradle_build/use_gradle_build=true`) compiles a real Android project from source instead of patching the prebuilt APK. You need it for AAB and AAR output, Android plugins (Godot Android plugins v2 are AAR libraries), custom Java/Kotlin code, a custom `AndroidManifest.xml`, newer target SDKs, and code minification (new in 4.8: `gradle_build/minification` enables R8 to shrink the Java/Kotlin code).

The Gradle project lives in your project, in **`res://android/build/`**, and is created from `android_source.zip` by **Project → Install Android Build Template…** or by `--install-android-build-template` on the command line. New in 4.8: the editor creates (and recreates, after an engine upgrade) the build folder automatically when a Gradle export needs it, and the folder's layout changed: your game data and launcher now go into a **`dataLib`** library module, next to `assetPackInstallTime` and `fusedDepsLib` modules. If you have customized files in an older `android/build`, reinstall the template and move your changes.

### New in 4.8: AAR export

An **AAR** is an Android library. The 4.8 AAR export packages your game (its `res://` content, its manifest entries and launcher resources) as a library that an existing Android app can include, to show a Godot game or 3D view inside a native app. Set `gradle_build/export_format=2` ("Export AAR") with Gradle builds on. Release only: the exporter says "Exporting a debug AAR is not supported", and AARs are not signed (the host app is signed instead).

```console
$ cd ship
$ mkdir -p build/aar
$ ../android-editor/godot --headless --quiet --install-android-build-template --export-release "Android AAR" build/aar/ship.aar
WARNING: Signing AAR is not supported.
     at: export_project_helper (platform/android/export/export_plugin.cpp:<any>)
...
$ cat android/.build_version
4.8.stable
$ ls android/build
assetPackInstallTime
build.gradle
config.gradle
dataLib
fusedDepsLib
gradle
gradle.properties
gradlew
gradlew.bat
libs
proguard-rules.pro
settings.gradle
src
$ ls android/build/libs/release
godot-lib.template_release.aar
$ unzip -Z1 build/aar/ship.aar | grep -E '^assets/main|\.jar$|^AndroidManifest|\.so$' | sort
AndroidManifest.xml
assets/main.gd.remap
assets/main.gdc
assets/main.tscn.remap
classes.jar
lint.jar
```

The Gradle run printed nothing because of `--quiet` (without it you see the whole Gradle log); the first Gradle build on a machine also downloads Gradle and the Android Gradle plugin, which takes minutes. The `...` covers two harmless shutdown warnings (`Scan thread aborted…` and a leaked object) printed after the template was installed.

Note what is **not** in the AAR: no `.so` files. The AAR has your game; the engine itself is the **Godot library** (`godot-lib.template_release.aar`, also in `android/build/libs/release/`, and published on Maven Central as `org.godotengine:godot`). The host app depends on both, and starts the game with Godot's Android API (a `GodotFragment` or the `GodotHost` interface). Embedding was not tested here (it needs a host Android app and a device); see the official "Android library" documentation for the host side.

## 16. macOS, iOS and visionOS

None of these exports were run: they need a Mac with Xcode for signing and building, and Apple developer accounts for distribution. This section explains how they work.

**macOS.** The export produces a `.app` bundle (inside a `.zip` or `.dmg`), built from the `macos.zip` template. The engine is a **universal** binary (x86-64 and Apple silicon). The preset's `binary_format/architecture` (`universal`, `arm64` or `x86_64`) lets you ship a smaller single-architecture build; 4.8 reworked this architecture selector in the export dialog, and the 4.8 editor itself is also offered as separate Apple silicon and Intel downloads. macOS refuses to run downloaded apps that are not signed and **notarized**:

- **Code signing** (`codesign/*`): with Xcode's `codesign` on a Mac, or with **rcodesign** on any OS (Godot supports both). Use a "Developer ID Application" certificate for distribution outside the Mac App Store.
- **Notarization** (`notarization/*`): Apple scans the signed app and issues a ticket. Godot can submit with `notarytool` (Mac) or rcodesign, using an App Store Connect API key or an Apple ID with an app-specific password.
- Secrets come from environment variables in CI: `GODOT_MACOS_CODESIGN_CERTIFICATE_FILE`, `GODOT_MACOS_CODESIGN_CERTIFICATE_PASSWORD`, `GODOT_MACOS_CODESIGN_PROVISIONING_PROFILE`, `GODOT_MACOS_NOTARIZATION_API_UUID`, `GODOT_MACOS_NOTARIZATION_API_KEY`, `GODOT_MACOS_NOTARIZATION_API_KEY_ID`, `GODOT_MACOS_NOTARIZATION_APPLE_ID_NAME`, `GODOT_MACOS_NOTARIZATION_APPLE_ID_PASSWORD`.
- An unsigned build still works if the user right-clicks → **Open** (or removes the quarantine attribute), which is fine for testers.
- Entitlements (`codesign/entitlements/*`) declare what the app may do: microphone, camera, network server, "allow JIT"/"disable library validation" (needed for some GDExtensions).

**iOS.** The export produces an **Xcode project**, not an app: you open it on a Mac, build, sign and upload with Xcode (or let Godot run `xcodebuild` when it runs on a Mac). You need an Apple Developer account, an App ID matching `application/bundle_identifier`, and provisioning profiles (`application/provisioning_profile_*`, or the `GODOT_APPLE_PLATFORM_PROVISIONING_PROFILE_UUID_*` variables). iOS uses the Metal or Vulkan-over-MoltenVK rendering drivers (Mobile renderer) or OpenGL ES (Compatibility). Plugins are `.gdip` files; new in 4.8, a `.gdip` can declare **Swift Package Manager** dependencies with exact version pinning, and export plugins can add them with `EditorExportPlugin.add_apple_embedded_platform_spm_package()`. One-click deploy can install on a connected device or the simulator.

**visionOS** (Apple Vision Pro) uses the same Xcode-project flow as iOS (the iOS and visionOS exporters share the "Apple embedded platform" code), with options for the app's role and immersion style; 4.8 extended its options (`application/app_role`, `application/immersion_style`, layered icons, hand and accessory tracking usage descriptions). XR details are in [guide 07](07-3d-and-rendering.md).

## 17. The debugger in the editor

When you run the game from the editor (F5, F6, or **Run Current Scene**), the game is a separate process that connects back to the editor over TCP (port 6007 by default, editor setting `network/debug/remote_port`). Everything in the **Debugger** bottom panel travels over that connection. The panel has these tabs:

| Tab | What it shows | Typical use |
|---|---|---|
| **Stack Trace** | When the game is paused at a breakpoint or error: the call stack, and the variables of the selected frame (locals, members, globals) in an inspector you can also *edit* | Step through code (F10 step over, F11 step into, Shift+F11 step out, F12 break/continue) |
| **Errors** | Every `push_error`, `push_warning`, script error and engine error, with a stack trace per entry. A red/yellow counter appears on the tab | Find errors that scrolled past in the Output panel; double-click to jump to the line |
| **Evaluator** | An expression evaluator for the paused frame | Try `player.velocity.length()` without adding `print()`s |
| **Profiler** | Time per frame spent in each script function and engine category, recorded while you press **Start** | Find the slow function |
| **Visual Profiler** | CPU and GPU time of each rendering step (culling, shadows, opaque pass, post-processing…), per frame | Find out whether the GPU or the CPU is the bottleneck, and where |
| **Network Profiler** | Bandwidth per node and RPC/synchronizer traffic for the high-level multiplayer API | Spot chatty `MultiplayerSynchronizer`s ([guide 12](12-networking-multiplayer-and-threads.md)) |
| **Monitors** | Graphs of every `Performance` monitor over time: FPS, frame time, memory, object and node counts, draw calls, physics, navigation, and your custom monitors | Watch for leaks (counts that only go up) and spikes |
| **Video RAM** | Every texture and buffer in GPU memory, with size and format | Find a 4096×4096 texture that should be 512×512 |
| **Misc** | The control that was last clicked, the input under the mouse | "Which Control ate my click?" |

**Breakpoints**: click in the gutter of the script editor, or write the `breakpoint` keyword in code (it works only in debug runs). Script errors also pause the game at the faulty line. The debugger's toolbar has **Skip Breakpoints** and **Ignore Error Breaks** toggles; `--skip-breakpoints` and `--ignore-error-breaks` are the command-line equivalents.

**The remote scene tree.** While the game runs, the Scene dock has two tabs: **Local** (the scene you edit) and **Remote** (the live scene tree of the running game). Selecting a node in the Remote tab shows its *current* properties in the Inspector, and **changing a value there changes it in the running game**. This is invaluable for "where is my node, and why is it invisible?" questions. Since 4.4, the **Game** view (the embedded game, enabled by default for new projects since 4.8) lets you click on objects in the running game to select them in the remote tree, and new in 4.8 you can also move, resize and scale `CanvasItem`s there directly.

**Live editing.** With **Debug → Synchronize Scene Changes**, edits you make in the editor to the scene that is running are sent to the game: move a node in the 2D view and it moves in the game. With **Debug → Synchronize Script Changes**, saving a script reloads it in the running game (the script's state is kept where possible; it is "hot reload", and it works for many but not all changes). Both are on by default.

**Debug drawing** (menu **Debug**): **Visible Collision Shapes**, **Visible Paths**, **Visible Navigation**, **Visible Avoidance**, **Debug CanvasItem Redraws**, **Deploy with Remote Debug** (for one-click deploy to devices), **Small Deploy with Network Filesystem** (the device loads files from the editor over the network instead of a full export, for fast iteration). The command-line equivalents are in the next section.

**Several instances**: **Debug → Customize Run Instances…** starts 2 or more copies of the game at once, each with its own arguments and feature tags, which is how you test multiplayer locally.

The debugger connects to **exported debug builds** too: run the game with `--remote-debug tcp://<editor-ip>:6007` while the editor is open, and it behaves like a game started with F5. Release builds do not contain the debugger.

## 18. Debugging from the command line

Godot has a text-mode debugger built in. `-d` (`--debug`) starts the game with the **local stdout debugger**: when a breakpoint or an error is hit, the game stops and reads commands from the terminal. `-b` (`--breakpoints`) sets breakpoints as `file:line` pairs, comma-separated. This works over SSH, inside Docker, and in CI.

```ini
; file: dbg/project.godot
config_version=5

[application]

config/name="G14 Debugging"
run/main_scene="res://main.tscn"
```

```gdscript
# file: dbg/main.gd
extends Node

var score: int = 0


func add_points(points: int) -> int:
	var bonus: int = points * 2
	score += points + bonus
	return score


func _ready() -> void:
	add_points(5)
	add_points(7)
	print("score: ", score)
	get_tree().quit()
```

```ini
; file: dbg/main.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://main.gd" id="1"]

[node name="Main" type="Node"]
script = ExtResource("1")
```

Here the commands come from `printf` through a pipe, so the session is reproducible; normally you type them. The breakpoint is on line 9, `score += points + bonus` (line 1 is the `# file:` comment):

```console
$ cd dbg
$ printf 'bt\nlv\nmv\np points * 10\nc\nbt\nc\n' | godot --headless --no-header -d -b res://main.gd:9

Debugger Break, Reason: 'Breakpoint'
*Frame 0 - res://main.gd:9 in function 'add_points'
Enter "help" for assistance.
debug> *Frame 0 - res://main.gd:9 in function 'add_points'
 Frame 1 - res://main.gd:14 in function '_ready'
debug> points: 5
bonus: 10
debug> score: 0
debug> 50
debug> 
Debugger Break, Reason: 'Breakpoint'
*Frame 0 - res://main.gd:9 in function 'add_points'
Enter "help" for assistance.
debug> *Frame 0 - res://main.gd:9 in function 'add_points'
 Frame 1 - res://main.gd:15 in function '_ready'
debug> score: 36
```

`bt` prints the stack, `lv` the local variables, `mv` the member variables, `p` evaluates an expression, `c` continues. At the second stop, the caller is line 15 (`add_points(7)`). The full command list:

```console
$ cd dbg
$ printf 'help\nc\nc\n' | godot --headless --no-header -d -b res://main.gd:9 | sed -n '/command list/,/quit/p'
debug> Built-In Debugger command list:

	c,continue		 Continue execution.
	bt,backtrace		 Show stack trace (frames).
	fr,frame <frame>:	 Change current frame.
	lv,locals		 Show local variables for current frame.
	mv,members		 Show member variables for "this" in frame.
	gv,globals		 Show global variables.
	p,print <expr>		 Execute and print variable in expression.
	s,step			 Step to next line.
	n,next			 Next line.
	fin,finish		 Step out of current frame.
	br,break [source:line]	 List all breakpoints or place a breakpoint.
	delete [source:line]:	 Delete one/all breakpoints.
	set [key=value]:	 List all options, or set one.
	q,quit			 Quit application.
```

A word of warning for automation: with `-d`, a **script error also stops** at a `debug>` prompt. In a CI job with no input, that prompt waits forever (or, with stdin closed, loops). Run tests *without* `-d` (errors are then just printed and the game continues), or put a timeout around the command. This is why the gdUnit4 runner in section 30 passes a dummy `--remote-debug` address.

The other debug options (all need the editor binary or a **debug** template, marked `D` in `godot --help`):

| Option | Effect |
|---|---|
| `--remote-debug tcp://host:port` | Connect to an editor's debugger (or a custom one, next section) |
| `--debug-collisions` | Draw collision shapes (like Debug → Visible Collision Shapes) |
| `--debug-paths` | Draw `Path2D`/`Path3D` curves |
| `--debug-navigation` | Draw navigation meshes and agent paths |
| `--debug-avoidance` | Draw avoidance radii and obstacles |
| `--debug-canvas-item-redraw` | Flash a rectangle when a `CanvasItem` redraws (to debug low-processor mode) |
| `--debug-stringnames` | Print all `StringName` allocations at exit |
| `--debug-mute-audio` | Mute the game |
| `--profiling` | Start the script profiler from launch |
| `--skip-breakpoints`, `--ignore-error-breaks` | Do not stop at breakpoints / errors |
| `-v`, `--verbose` | Verbose engine output (loading, drivers, leaks with details) |
| `--gpu-validation`, `--gpu-abort` | Graphics API validation layers (find rendering-driver bugs) |
| `--frame-delay <ms>` | Simulate a slow machine |
| `--time-scale <x>` | Run the game faster or slower |

Collision debug drawing on a small scene, rendered to an image. This scene has a ball (a `CharacterBody2D` with a circle shape and no sprite) and a floor (a `StaticBody2D` with a rectangle):

```ini
; file: dbg/collisions.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://screenshot.gd" id="1"]

[sub_resource type="CircleShape2D" id="ball"]
radius = 24.0

[sub_resource type="RectangleShape2D" id="floor"]
size = Vector2(280, 20)

[node name="Collisions" type="Node2D"]
script = ExtResource("1")

[node name="Ball" type="CharacterBody2D" parent="."]
position = Vector2(160, 70)

[node name="Shape" type="CollisionShape2D" parent="Ball"]
shape = SubResource("ball")

[node name="Floor" type="StaticBody2D" parent="."]
position = Vector2(160, 140)

[node name="Shape" type="CollisionShape2D" parent="Floor"]
shape = SubResource("floor")
```

```gdscript
# file: dbg/screenshot.gd
extends Node2D
## Saves one rendered frame to the path given after "--", then quits.


func _ready() -> void:
	await RenderingServer.frame_post_draw
	await RenderingServer.frame_post_draw
	var path: String = OS.get_cmdline_user_args()[0]
	get_viewport().get_texture().get_image().save_png(path)
	print("saved ", path.get_file(), ", collision debug: ", get_tree().debug_collisions_hint)
	get_tree().quit()
```

```console
$ cd dbg
$ godot --no-header --resolution 320x180 --scene res://collisions.tscn -- ../plain.png
saved plain.png, collision debug: false
$ godot --no-header --resolution 320x180 --debug-collisions --scene res://collisions.tscn -- ../collisions.png
saved collisions.png, collision debug: true
```

Without the flag the frame is empty (nothing in the scene has a texture); with it, the shapes are drawn in the debug color (`debug/shapes/collision/shape_color`):

![The same scene with --debug-collisions: a circle and a rectangle drawn in translucent cyan on a grey background](images/14-debug-collisions.png)

`get_tree().debug_collisions_hint` (and `debug_paths_hint`, `debug_navigation_hint`) tell your code whether the option is active, so you can draw your own debug overlays only when it is.

## 19. Custom debugger messages with `EngineDebugger`

The connection between the game and the editor is a message channel you can use yourself. A game sends `EngineDebugger.send_message("prefix:name", data)`; an **editor plugin** with an `EditorDebuggerPlugin` receives messages whose prefix it claims, and can answer. Use it for custom debug tools: a panel that shows AI states, a "teleport player here" button, a live tuning slider.

The pieces:

- In the game: `EngineDebugger.is_active()` (is a debugger connected?), `send_message(message, data: Array)`, and `register_message_capture(prefix, callable)` to receive messages sent to the game. The callable gets the message **without** the prefix and returns `true` if it handled it.
- In the editor: a class extending `EditorDebuggerPlugin` with `_has_capture(prefix)` and `_capture(message, data, session_id)`; `get_session(id).send_message()` to answer; `_setup_session(id)` to add a tab to the Debugger panel for each running game. Register it with `EditorPlugin.add_debugger_plugin()`.

A complete example, in its own project:

```ini
; file: dbgmsg/project.godot
config_version=5

[application]

config/name="G14 Debugger Messages"
run/main_scene="res://main.tscn"

[editor_plugins]

enabled=PackedStringArray("res://addons/g14_debug/plugin.cfg")
```

```ini
; file: dbgmsg/addons/g14_debug/plugin.cfg
[plugin]

name="G14 Debug"
description="Receives g14: debugger messages from the running game."
author="G14 guide"
version="1.0"
script="plugin.gd"
```

```gdscript
# file: dbgmsg/addons/g14_debug/plugin.gd
@tool
extends EditorPlugin

var _debugger := G14DebuggerPlugin.new()


func _enter_tree() -> void:
	add_debugger_plugin(_debugger)


func _exit_tree() -> void:
	remove_debugger_plugin(_debugger)


class G14DebuggerPlugin extends EditorDebuggerPlugin:
	func _has_capture(capture: String) -> bool:
		return capture == "g14"

	func _capture(message: String, data: Array, session_id: int) -> bool:
		print("[editor] got ", message, " ", data)
		if message == "g14:hello":
			get_session(session_id).send_message("g14:welcome", ["you are on ", data[0]])
		return true
```

```gdscript
# file: dbgmsg/main.gd
extends Node


func _ready() -> void:
	print("[game] debugger active: ", EngineDebugger.is_active())
	if not EngineDebugger.is_active():
		get_tree().quit()  # Without a debugger nobody would answer.
		return
	EngineDebugger.register_message_capture("g14", _on_g14_message)
	EngineDebugger.send_message("g14:hello", ["level_1"])


func _exit_tree() -> void:
	if EngineDebugger.has_capture("g14"):
		EngineDebugger.unregister_message_capture("g14")


func _on_g14_message(message: String, data: Array) -> bool:
	print("[game] got ", message, " ", data)
	get_tree().quit()
	return true
```

```ini
; file: dbgmsg/main.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://main.gd" id="1"]

[node name="Main" type="Node"]
script = ExtResource("1")
```

To run it without a window, start the editor headless with its debug server on a chosen port (`--debug-server`), wait until it has loaded, then start the game with `--remote-debug` pointing to it. In the editor you would just press F5.

```console
$ cd dbgmsg
$ (godot --headless --quiet --import; true) >/dev/null 2>&1
$ godot --headless -e --no-header --debug-server tcp://127.0.0.1:57142 > ../editor.log 2>&1 &
$ timeout 60 sh -c 'until grep -q "DONE.*loading_editor_layout" ../editor.log; do sleep 0.5; done'
$ godot --headless --no-header --remote-debug tcp://127.0.0.1:57142
[game] debugger active: true
[game] got welcome ["you are on ", "level_1"]
$ grep '\[editor\]' ../editor.log
[editor] got g14:hello ["level_1"]
$ godot --headless --no-header
[game] debugger active: false
```

Things to notice:

- The editor plugin sees the full message name (`g14:hello`); the game's capture callable sees it **without** the prefix (`welcome`).
- Always check `EngineDebugger.is_active()`. Without a debugger, `send_message()` prints `ERROR: Can't send message. No active debugger`, and code that waits for an answer waits forever. Release builds never have a debugger.
- Unregister captures when the node leaves the tree, so a callable to a freed object is never called.
- For your own **profilers**, `EngineDebugger.register_profiler()` with an `EngineProfiler` subclass sends per-frame data that an `EditorDebuggerPlugin` can graph; that is how custom tabs like a "Network Profiler" are built.

## 20. Errors, logging and custom loggers

### The print family

| Function | Goes to | Notes |
|---|---|---|
| `print(a, b, …)` | stdout | Joins arguments without separators |
| `prints(a, b)`, `printt(a, b)` | stdout | Joined with spaces / tabs |
| `printraw(…)` | stdout | No newline |
| `print_rich("[b]x[/b]")` | stdout | BBCode; colors in the editor's Output and ANSI colors in a terminal |
| `print_verbose(…)` | stdout | Only with `--verbose` or `debug/settings/stdout/verbose_stdout` |
| `printerr(…)` | stderr | Plain text, no backtrace |
| `push_warning(…)` | stderr | `WARNING:` + location + script backtrace; listed in the Debugger's Errors tab |
| `push_error(…)` | stderr | `ERROR:` + location + script backtrace; listed in the Errors tab; **does not stop** the game |
| `print_debug(…)` | stdout | Adds the calling file and line, in debug builds |
| `assert(cond, "msg")` | stderr | Stops at the line in debug builds; **removed** in release builds |

A runtime **script error** (calling a method on `null`, a wrong type at run time, an index out of range) prints `SCRIPT ERROR:` with a backtrace, aborts the *current function*, and the game keeps running. In the editor it pauses at the line (unless disabled). It is easy to miss them in a release build, which is why a custom logger (below) that reports them is valuable.

```ini
; file: logs/project.godot
config_version=5

[application]

config/name="G14 Logs"
run/main_scene="res://main.tscn"

[debug]

file_logging/enable_file_logging=true
file_logging/max_log_files=3
```

```gdscript
# file: logs/main.gd
extends Node

var _enemy: Node = null


func _ready() -> void:
	print("print: plain text, numbers ", 42, " and vectors ", Vector2(1, 2))
	prints("prints:", "spaces", "between")
	print_rich("[b]print_rich[/b]: [color=green]colors in the terminal[/color]")
	print_verbose("print_verbose: only with --verbose")
	printerr("printerr: to stderr")
	push_warning("push_warning: health is low")
	_load_level()
	_hit_enemy()
	print("still running after the script error")
	get_tree().quit()


func _load_level() -> void:
	push_error("push_error: level 3 is missing, using level 1")


func _hit_enemy() -> void:
	_enemy.queue_free()  # _enemy is null: a script error.
	print("this line is never reached")
```

```ini
; file: logs/main.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://main.gd" id="1"]

[node name="Main" type="Node"]
script = ExtResource("1")
```

```console
$ cd logs
$ godot --headless --no-header
print: plain text, numbers 42 and vectors (1.0, 2.0)
prints: spaces between
print_rich: colors in the terminal
printerr: to stderr
WARNING: push_warning: health is low
     at: push_warning (core/variant/variant_utility.cpp:1034)
     GDScript backtrace (most recent call first):
         [0] _ready (res://main.gd:13)
ERROR: push_error: level 3 is missing, using level 1
   at: push_error (core/variant/variant_utility.cpp:1024)
   GDScript backtrace (most recent call first):
       [0] _load_level (res://main.gd:21)
       [1] _ready (res://main.gd:14)
SCRIPT ERROR: Cannot call method 'queue_free' on a null value.
          at: _hit_enemy (res://main.gd:25)
          GDScript backtrace (most recent call first):
              [0] _hit_enemy (res://main.gd:25)
              [1] _ready (res://main.gd:15)
still running after the script error
```

(The colors of `print_rich` are ANSI escape codes in a terminal; they are not visible in this listing.) The error locations say `core/variant/variant_utility.cpp`: that is where `push_error` is implemented in C++. The useful location is the **GDScript backtrace** under it, which Godot prints for script errors and `push_*` calls since 4.5 (also in release builds if `debug/settings/gdscript/always_track_call_stacks` is on).

### Log files

With `debug/file_logging/enable_file_logging` on (the default on desktop, through the `.pc` override), everything printed also goes to **`user://logs/godot.log`**. At each start the previous log is renamed with a timestamp, and only `max_log_files` are kept. On Linux, `user://` is `~/.local/share/godot/app_userdata/<project name>/`. Ask players to send you this file when something goes wrong.

```console
$ cd logs
$ rm -rf ~/.local/share/godot/app_userdata/G14\ Logs
$ godot --headless --no-header > /dev/null 2>&1
$ godot --headless --no-header > /dev/null 2>&1
$ ls ~/.local/share/godot/app_userdata/G14\ Logs/logs/
godot.log
godot<any>.log
$ tail -3 ~/.local/share/godot/app_userdata/G14\ Logs/logs/godot.log
       [0] _hit_enemy (res://main.gd:25)
       [1] _ready (res://main.gd:15)
still running after the script error
$ godot --headless --no-header --log-file ../custom.log > /dev/null 2>&1
$ head -2 ../custom.log
print: plain text, numbers 42 and vectors (1.0, 2.0)
prints: spaces between
```

The second run renamed the first run's log to `godot<date>T<time>.log`. The log contains both stdout and stderr. `--log-file <path>` writes to another file instead. Related settings:

- `debug/file_logging/log_path` (default `user://logs/godot.log`).
- `application/run/flush_stdout_on_print`: flush stdout after every `print()`. Off by default in release builds for speed, on in debug builds (`.debug` override). Turn it on if your logs are read live by another program (a server supervisor, a test runner) and lines arrive late or are lost when the game crashes.
- `application/run/disable_stdout` / `disable_stderr`: silence output completely.

### Custom loggers: capture every error

Since Godot 4.5, you can add your own **`Logger`**: a class that receives every message and every error the engine prints, from any thread. Override `_log_message(message, error)` for print output and `_log_error(...)` for errors and warnings, and register it with `OS.add_logger()`. Use it to show errors on screen in a playtest build, to count errors in a test run, or to send crash reports.

```gdscript
# file: logs/error_collector.gd
class_name ErrorCollector
extends Logger
## Collects errors and warnings. Called from any thread, so it uses a mutex.

var entries: PackedStringArray = []
var _mutex := Mutex.new()


func _log_error(function: String, file: String, line: int, code: String,
		rationale: String, editor_notify: bool, error_type: int,
		script_backtraces: Array[ScriptBacktrace]) -> void:
	var kind: String = ["error", "warning", "script error", "shader error"][error_type]
	var text := rationale if not rationale.is_empty() else code
	var where := "%s:%d" % [file, line]  # The C++ location by default.
	if not script_backtraces.is_empty() and script_backtraces[0].get_frame_count() > 0:
		var bt := script_backtraces[0]
		where = "%s:%d in %s()" % [bt.get_frame_file(0), bt.get_frame_line(0), bt.get_frame_function(0)]
	_mutex.lock()
	entries.append("%s: %s (%s)" % [kind, text, where])
	_mutex.unlock()


func _log_message(message: String, error: bool) -> void:
	pass  # Plain print()/printerr() output; ignored here.
```

```gdscript
# file: logs/logger_demo.gd
extends SceneTree


func _init() -> void:
	var collector := ErrorCollector.new()
	OS.add_logger(collector)
	push_warning("low health")
	push_error("inventory is full")
	var numbers: Array[int] = [1, 2, 3]
	print("numbers[5] = ", numbers.get(5))  # Out of range: an engine error, not a crash.
	OS.remove_logger(collector)
	print("--- collected ", collector.entries.size(), " entries ---")
	for entry in collector.entries:
		print(entry)
	quit()
```

```console
$ cd logs
$ (godot --headless --quiet --import; true) >/dev/null 2>&1
$ godot --headless --no-header --script logger_demo.gd 2>/dev/null
numbers[5] = <null>
--- collected 3 entries ---
warning: low health (res://logger_demo.gd:8 in _init())
error: inventory is full (res://logger_demo.gd:9 in _init())
error: Index p_index = 5 is out of bounds (p_instance->size() = 3). (res://logger_demo.gd:11 in _init())
```

The `--import` step is needed once in a fresh project: `class_name` classes such as `ErrorCollector` are registered by the editor's file scan, and a `--script` run in a never-imported project fails with `Identifier "ErrorCollector" not declared in the current scope`. The errors were still printed to stderr (hidden here with `2>/dev/null`); a logger observes, it does not swallow. The third entry is an engine error raised deep in C++ (`Array.get()` checks its index), yet the logger still knows which GDScript line caused it, thanks to the script backtrace that comes with every error. The `error_type` values are the `Logger.ErrorType` constants: `ERROR_TYPE_ERROR`, `ERROR_TYPE_WARNING`, `ERROR_TYPE_SCRIPT`, `ERROR_TYPE_SHADER`.

Rules for loggers: they may be called from any thread (use a `Mutex`), they must be fast, and they must never call `print`/`push_error` themselves (that would recurse). `Engine.capture_script_backtraces(include_variables)` gives you the current script stack at any time, as `ScriptBacktrace` objects, for your own reports.

## 21. Crashes and backtraces

A **crash** is when the engine itself dies: a segmentation fault in C++ code, a GDExtension bug, a driver failure, or a deliberate `OS.crash()`. Godot installs a **crash handler** that prints the C++ backtrace and, since 4.5, the GDScript backtrace, then exits.

```gdscript
# file: logs/crash.gd
extends SceneTree


func _init() -> void:
	OS.crash("save file corrupted beyond repair")
```

```console
$ cd logs
$ godot --headless --no-header --script crash.gd; echo "exit code: $?"
ERROR: save file corrupted beyond repair
   at: crash (core/core_bind.cpp:<any>)
   GDScript backtrace (most recent call first):
       [0] _init (res://crash.gd:6)

================================================================
handle_crash: Program crashed with signal 4
Engine version: Godot Engine v4.8.stable.official (6b1d9928daae3867beddb1110a99468b4b09cf34)
Dumping the backtrace. Please include this when reporting the bug on: https://github.com/godotengine/godot/issues
...
-- END OF C++ BACKTRACE --
================================================================
GDScript backtrace (most recent call first):
    [0] _init (res://crash.gd:6)
-- END OF GDSCRIPT BACKTRACE --
================================================================
...
exit code: 134
```

The left-out lines are the C++ frames, as addresses like `[3] 5619…598 (main+fe9598) - godot(+0xfe9598)`: the official binaries are stripped, so they show offsets, not function names. To turn them into names you need the matching debug symbols (a custom build with `debug_symbols=yes`, or the separate symbol files of section 11) and a tool like `addr2line -e godot.debug 0xfe9598`. The **GDScript** backtrace needs no symbols, which is usually what you need for game bugs.

What to know:

- `OS.crash(message)` is for situations where continuing is worse than stopping (corrupted state). It is meant for testing your crash reporting, too.
- The text after "Please include this when reporting the bug" comes from `debug/settings/crash_handler/message` (the editor overrides it with Godot's issue tracker URL; in your exports it says "…to the project developer"). Put your support address there.
- `--disable-crash-handler` turns the handler off, so the operating system's own handler (a core dump, a debugger, Windows Error Reporting) gets the crash.
- On the next start, you can detect that the previous run crashed (write a "running" marker file at startup, delete it on clean exit) and offer to send `user://logs/` (the previous log is kept with a timestamp).
- Crash-reporting services (Sentry has an official Godot SDK as a GDExtension) collect crashes and errors automatically with symbol upload. A custom `Logger` (section 20) can feed them script errors too.

## 22. Measuring performance

The first rule of optimization: **measure before you change anything**, on the slowest machine you target, with a release (or at least debug-export) build. Guessing is usually wrong, and the editor run is not representative (the editor itself uses CPU and GPU time).

What to measure:

- **Frame time**, not FPS. 60 FPS means 16.67 ms per frame; going from 60 to 50 FPS costs 3.3 ms, from 30 to 20 costs 16.7 ms. Milliseconds add up, FPS does not.
- **Where the time goes**: the CPU (scripts, physics, scene tree, culling, draw-call submission) or the GPU (pixels, vertices, shaders). They work in parallel; the slower one sets the frame rate.
- **Spikes**, not only averages. A 100 ms hitch every few seconds (loading, shader compilation, garbage) is worse than a steady 20 ms.

The tools, from the simplest:

| Tool | Gives |
|---|---|
| `Time.get_ticks_usec()` around code | time of one piece of code, in microseconds |
| `Performance.get_monitor(...)` | engine counters: frame times, memory, objects, nodes, draw calls, physics, pipelines |
| `Performance.add_custom_monitor(...)` | your own counters, graphed in the Debugger's Monitors tab |
| `--print-fps` | FPS and ms per frame printed once per second |
| Debugger → **Profiler** | time per script function and engine area |
| Debugger → **Visual Profiler** | CPU and GPU time per rendering step |
| 2D/3D viewport **View Frame Time** / **View Information** | quick frame time and draw-call numbers in the editor (new in 4.8 for the 2D editor) |
| `--gpu-profile` | GPU time per rendering step, printed to stdout |
| External profilers | `perf`/Hotspot, Tracy (with a custom build), RenderDoc and vendor GPU tools (Nsight, Radeon GPU Profiler) for shaders |

### Timing code

`Time.get_ticks_usec()` returns microseconds since the engine started. Timing a single run is noisy (other programs, CPU frequency changes, the first call warming caches), so run the code several times and keep the **best** time: the minimum is the most stable estimate of what the code costs, because noise only ever adds time.

```gdscript
# file: perf/bench.gd
class_name Bench
extends RefCounted
## Small benchmark helpers: best-of-N timing and an honest verdict.


## Runs `callable` `runs` times and returns the fastest run in microseconds.
static func best_of(callable: Callable, runs: int = 7) -> int:
	var best: int = 1 << 62
	for i in runs:
		var start := Time.get_ticks_usec()
		callable.call()
		best = mini(best, Time.get_ticks_usec() - start)
	return maxi(best, 1)


## Compares two variants and prints whether `fast` beats `slow` by at least `factor`.
## Raw timings depend on the machine, so only the verdict is printed.
static func compare(label: String, slow: Callable, fast: Callable, factor: float) -> void:
	var ratio := float(best_of(slow)) / float(best_of(fast))
	var verdict := "faster" if ratio >= factor else "NOT clearly faster"
	print("%-38s %s (threshold %.1fx)" % [label, verdict, factor])
```

The benchmarks in this guide print verdicts against a threshold instead of raw numbers, because the numbers depend on your machine and on what else it is doing; the thresholds are well below the ratios measured while writing (noted in the text), so the verdicts are stable.

### Engine monitors and custom monitors

`Performance` exposes about 60 counters (the `Performance.Monitor` enum): `TIME_FPS`, `TIME_PROCESS` and `TIME_PHYSICS_PROCESS` (seconds spent in the last frame's process and physics steps), `MEMORY_STATIC`, `OBJECT_COUNT`, `OBJECT_NODE_COUNT`, `OBJECT_ORPHAN_NODE_COUNT`, `RENDER_TOTAL_DRAW_CALLS_IN_FRAME`, `RENDER_VIDEO_MEM_USED`, `PHYSICS_2D_ACTIVE_OBJECTS`, `NAVIGATION_*`, `PIPELINE_COMPILATIONS_*`, and new in 4.8 `RENDER_STREAMING_TEXTURE_MEM_USED` for texture streaming. Every one of them is graphed in the Debugger's **Monitors** tab.

**Custom monitors** add your own numbers to that tab: enemies alive, pathfinding requests per frame, the size of a queue. The callable is called by the debugger when it samples (about once per second), so keep it cheap.

```ini
; file: perf/project.godot
config_version=5

[application]

config/name="G14 Performance"
run/main_scene="res://monitors.tscn"
```

```gdscript
# file: perf/monitors.gd
extends Node2D

var _enemies: Array[Node2D] = []


func _ready() -> void:
	Performance.add_custom_monitor("game/enemies", _count_enemies)
	Performance.add_custom_monitor("game/last_wave_ms", func() -> float: return 4.0,
			[], Performance.MONITOR_TYPE_TIME)
	var nodes_before := Performance.get_monitor(Performance.OBJECT_NODE_COUNT)
	for i in 500:
		var enemy := Node2D.new()
		add_child(enemy)
		_enemies.append(enemy)
	await get_tree().process_frame
	print("custom monitors: ", Performance.get_custom_monitor_names())
	print("game/enemies = ", Performance.get_custom_monitor("game/enemies"))
	print("nodes added: ", int(Performance.get_monitor(Performance.OBJECT_NODE_COUNT) - nodes_before))
	print("process time is measured: ", Performance.get_monitor(Performance.TIME_PROCESS) >= 0.0)
	print("static memory > 1 MB: ", Performance.get_monitor(Performance.MEMORY_STATIC) > 1e6)
	Performance.remove_custom_monitor("game/enemies")
	Performance.remove_custom_monitor("game/last_wave_ms")
	get_tree().quit()


func _count_enemies() -> int:
	return _enemies.size()
```

```ini
; file: perf/monitors.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://monitors.gd" id="1"]

[node name="Monitors" type="Node2D"]
script = ExtResource("1")
```

```console
$ cd perf
$ (godot --headless --quiet --import; true) >/dev/null 2>&1
$ godot --headless --no-header
custom monitors: [&"game/enemies", &"game/last_wave_ms"]
game/enemies = 500
nodes added: 500
process time is measured: true
static memory > 1 MB: true
```

The optional fourth argument of `add_custom_monitor()` (a `Performance.MonitorType`: quantity, memory, time, percentage) tells the Monitors tab how to format the value (new in 4.5; before, every custom monitor was a plain number). Custom monitors only exist while the game runs with the debugger; they cost nothing in release builds if you register them only `if OS.is_debug_build()`.

### FPS from the command line

`--print-fps` prints the frame rate once per second, with a real window (in headless mode nothing is rendered, so nothing is printed). Combined with `--max-fps`, `--frame-delay` (simulate a slower CPU) and `--disable-vsync`, it is a quick smoke test. An empty scene is enough to try it:

```ini
; file: perf/idle.tscn
[gd_scene format=3]

[node name="Idle" type="Node2D"]
```

```console
$ cd perf
$ godot --no-header --print-fps --max-fps 30 --resolution 320x180 --quit-after 100 --scene res://idle.tscn
Requested V-Sync mode: Enabled - FPS will likely be capped to the monitor refresh rate.
Project FPS: <any> (<any> mspf)
...
```

(`--benchmark` and `--benchmark-file` are something else: they measure the editor's own startup and project loading, for engine developers.)

### The profilers

Open **Debugger → Profiler**, press **Start**, play the slow part, press **Stop**. The left side lists the measured functions with **Self** time (the function's own code) and **Inclusive** time (with everything it calls), per frame; click a frame in the graph to see that frame. Read it like this: the frame-time graph shows *when* it is slow, the table shows *which function*. Script functions appear as `res://path.gd::function`; engine categories ("Physics Time", "Process Time", "Navigation Process") show the engine's share. The profiler slows the game down while it runs, so compare relative numbers, not absolute ones.

**Debugger → Visual Profiler** shows, for each frame, the CPU time and the GPU time of each rendering stage (Forward+ and Mobile renderers). If the GPU column is larger, optimize rendering (section 25); if the CPU column is larger, see the regular profiler (scripts, physics) and the culling/draw-call numbers.

## 23. CPU optimization in GDScript

GDScript is an interpreted language: each line costs much more than the same line in C++. That is fine for game logic, which runs a few thousand lines per frame; it becomes a problem in loops over thousands of objects per frame. In order of importance:

1. **Do less work.** Do not update what did not change, do not run every frame what can run 10 times per second (a `Timer`), stop processing nodes that are off-screen (`VisibleOnScreenNotifier2D/3D`, `set_process(false)`), use physics layers so fewer pairs are tested.
2. **Let the engine do the work.** One call to a built-in function written in C++ (`Array.sort()`, `PackedFloat32Array` math, `Geometry2D`, `AStarGrid2D`, physics queries, `MultiMesh`) is faster than the same loop in GDScript.
3. **Write typed GDScript.** With static types the compiler emits specialized instructions (typed arithmetic, direct method calls without lookup by name).
4. **Avoid repeated lookups and allocations** in hot code: cache node references (`@onready var`), reuse arrays, prefer `StringName` (`&"name"`) for keys that are compared often.
5. **Move hot code to C# or C++** (GDExtension) when 1–4 are not enough ([guide 13](13-csharp-gdextension-and-editor-plugins.md)).

Here are measurements for points 3 and 4:

```gdscript
# file: perf/cpu_bench.gd
extends SceneTree
## Typed vs untyped code, cached vs repeated node lookups, allocation vs reuse.

const N := 200_000

var _holder: Node
var _target: Node2D


func untyped_math():
	var total = 0.0
	for i in N:
		var x = i * 0.5
		total += x * x
	return total


func typed_math() -> float:
	var total: float = 0.0
	for i: int in N:
		var x: float = i * 0.5
		total += x * x
	return total


func untyped_vectors():
	var sum = Vector2.ZERO
	for i in N:
		var v = Vector2(i, 1)
		sum += v.normalized()
	return sum


func typed_vectors() -> Vector2:
	var sum := Vector2.ZERO
	for i: int in N:
		var v := Vector2(i, 1)
		sum += v.normalized()
	return sum


func lookup_every_time() -> void:
	for i in 20_000:
		var node: Node2D = _holder.get_node("Level/Actors/Target")
		node.position.x += 1.0


func lookup_once() -> void:
	var node := _target
	for i in 20_000:
		node.position.x += 1.0


func allocate_every_time() -> int:
	var count := 0
	for i in N / 10:
		var neighbors: Array[int] = [i - 1, i + 1, i - 10, i + 10]
		count += neighbors.size()
	return count


func reuse_one_array() -> int:
	var count := 0
	var neighbors: Array[int] = [0, 0, 0, 0]
	for i in N / 10:
		neighbors[0] = i - 1
		neighbors[1] = i + 1
		neighbors[2] = i - 10
		neighbors[3] = i + 10
		count += neighbors.size()
	return count


func sort_in_gdscript() -> void:
	var values := _random_values()
	for i in range(1, values.size()):  # Insertion sort.
		var key := values[i]
		var j := i - 1
		while j >= 0 and values[j] > key:
			values[j + 1] = values[j]
			j -= 1
		values[j + 1] = key


func sort_builtin() -> void:
	var values := _random_values()
	values.sort()


func _random_values() -> PackedInt32Array:
	var rng := RandomNumberGenerator.new()
	rng.seed = 14
	var values := PackedInt32Array()
	values.resize(2000)
	for i in values.size():
		values[i] = rng.randi_range(0, 100_000)
	return values


func _initialize() -> void:
	_holder = Node.new()
	root.add_child(_holder)
	var level := Node.new()
	level.name = "Level"
	_holder.add_child(level)
	var actors := Node.new()
	actors.name = "Actors"
	level.add_child(actors)
	_target = Node2D.new()
	_target.name = "Target"
	actors.add_child(_target)

	Bench.compare("typed math vs untyped", untyped_math, typed_math, 1.1)
	Bench.compare("typed vectors vs untyped", untyped_vectors, typed_vectors, 1.1)
	Bench.compare("cached node vs get_node() each time", lookup_every_time, lookup_once, 1.3)
	Bench.compare("reused array vs new array each time", allocate_every_time, reuse_one_array, 1.2)
	Bench.compare("built-in sort vs GDScript sort", sort_in_gdscript, sort_builtin, 10.0)
	_holder.free()
	quit()
```

```console
$ cd perf
$ godot --headless --no-header --script cpu_bench.gd
typed math vs untyped                  faster (threshold 1.1x)
typed vectors vs untyped               faster (threshold 1.1x)
cached node vs get_node() each time    faster (threshold 1.3x)
reused array vs new array each time    faster (threshold 1.2x)
built-in sort vs GDScript sort         faster (threshold 10.0x)
```

On the machine used for this guide the measured ratios were about 1.36× (typed math), 1.28× (typed vectors), 2× (cached lookup) and 1.6× (array reuse); the built-in sort is more than a hundred times faster than the same algorithm in GDScript. The typed-code gain is modest per line but free, and it grows with method calls on typed objects. Turn on the warnings `debug/gdscript/warnings/untyped_declaration` and `unsafe_*` to find untyped code ([guide 03](03-gdscript.md)).

More CPU habits that matter:

- **`_process` on hundreds of nodes** costs a call per node per frame, even if the function returns at once. One manager node that loops over plain data is cheaper than 1000 nodes with their own `_process`.
- **Signals and `call_group`** are convenient, not free. For thousands of calls per frame, call methods directly.
- **String building** in loops: collect parts in a `PackedStringArray` and `"".join()` them once.
- **Physics**: fewer active bodies, simpler shapes (spheres and boxes, not trimesh), fewer layer/mask pairs, `PhysicsServer` queries with the 4.8 non-allocating `*_into()` methods in hot loops (see [guide 06](06-physics.md)), a lower `physics/common/physics_ticks_per_second` if the game allows it, and Jolt for 3D (the default in new 4.x projects).
- **Threads** for heavy, independent work (procedural generation, pathfinding batches): `WorkerThreadPool` ([guide 12](12-networking-multiplayer-and-threads.md)).
- **Loading**: `ResourceLoader.load_threaded_request()` loads in the background, so loading screens do not freeze ([guide 04](04-resources-data-and-saving.md)).

## 24. Fewer nodes: servers, `MultiMesh` and pooling

Nodes are convenient but each one costs memory (a few hundred bytes to kilobytes), a place in the tree, notifications, and for visual nodes a transform update and culling work. When you need *thousands* of similar things (bullets, particles drawn by hand, grass, tiles, crowd members), use fewer nodes:

- **Servers.** Nodes are a friendly layer over the **servers** (`RenderingServer`, `PhysicsServer2D/3D`, `NavigationServer`, `AudioServer`). You can talk to the servers directly with `RID`s (resource IDs): create a canvas item or an instance, set its transform, draw into it, free it. No node, no scene tree.
- **`MultiMesh`** draws one mesh many times with per-instance transforms and colors, in one draw call ([guide 07](07-3d-and-rendering.md) covers `MultiMeshInstance2D/3D` in depth). Particles (`GPUParticles2D/3D`) are the same idea on the GPU.
- **Object pooling.** Instead of instantiating and freeing a bullet scene for every shot, keep finished bullets in a pool and reuse them. Instantiating a scene is not cheap (it creates every node and copies every property); reusing a node is a few property writes.
- **Free children from the end.** Removing a child from the front of a big child list shifts all the others; removing from the end does not.

```gdscript
# file: perf/node_bench.gd
extends SceneTree
## Nodes vs RenderingServer, instancing vs pooling, freeing from the end vs the front.

var _texture: Texture2D
var _bullet_scene: PackedScene
var _host: Node2D
var _pool: Array[Node] = []


func sprites_as_nodes() -> void:
	var parent := Node2D.new()
	_host.add_child(parent)
	for i in 2000:
		var sprite := Sprite2D.new()
		sprite.texture = _texture
		sprite.position = Vector2(i % 50, i / 50) * 10.0
		parent.add_child(sprite)
	parent.free()


func sprites_on_the_server() -> void:
	var rs := RenderingServer
	var items: Array[RID] = []
	for i in 2000:
		var item := rs.canvas_item_create()
		rs.canvas_item_set_parent(item, _host.get_canvas_item())
		rs.canvas_item_add_texture_rect(item, Rect2(-4, -4, 8, 8), _texture.get_rid())
		rs.canvas_item_set_transform(item, Transform2D(0.0, Vector2(i % 50, i / 50) * 10.0))
		items.append(item)
	for item in items:
		rs.free_rid(item)  # Server objects are not freed automatically.


func instance_every_shot() -> void:
	for i in 300:
		var bullet := _bullet_scene.instantiate()
		_host.add_child(bullet)
		bullet.free()


func reuse_from_pool() -> void:
	for i in 300:
		var bullet: Node = _pool.pop_back() if not _pool.is_empty() else _bullet_scene.instantiate()
		_host.add_child(bullet)
		_host.remove_child(bullet)  # "Despawn": out of the tree, kept for later.
		_pool.append(bullet)


func free_from_front() -> void:
	var parent := _make_parent(4000)
	while parent.get_child_count() > 0:
		parent.get_child(0).free()
	parent.free()


func free_from_back() -> void:
	var parent := _make_parent(4000)
	for i in range(parent.get_child_count() - 1, -1, -1):
		parent.get_child(i).free()
	parent.free()


func _make_parent(children: int) -> Node:
	var parent := Node.new()
	_host.add_child(parent)
	for i in children:
		parent.add_child(Node.new())
	return parent


func _make_bullet_scene() -> PackedScene:
	var bullet := Node2D.new()
	bullet.name = "Bullet"
	for part in ["Sprite", "Trail", "Glow", "Smoke", "Spark"]:
		var child := Sprite2D.new()
		child.name = part
		bullet.add_child(child)
		child.owner = bullet  # Only owned nodes are saved in a PackedScene.
	var scene := PackedScene.new()
	scene.pack(bullet)
	bullet.free()
	return scene


func _initialize() -> void:
	_host = Node2D.new()
	root.add_child(_host)
	var image := Image.create(8, 8, false, Image.FORMAT_RGBA8)
	_texture = ImageTexture.create_from_image(image)
	_bullet_scene = _make_bullet_scene()

	Bench.compare("RenderingServer vs 2000 Sprite2D nodes", sprites_as_nodes, sprites_on_the_server, 1.5)
	Bench.compare("pooling vs instantiate + free", instance_every_shot, reuse_from_pool, 3.0)
	Bench.compare("free children from back vs front", free_from_front, free_from_back, 10.0)
	for bullet in _pool:
		bullet.free()
	_host.free()
	quit()
```

```console
$ cd perf
$ godot --headless --no-header --script node_bench.gd
RenderingServer vs 2000 Sprite2D nodes faster (threshold 1.5x)
pooling vs instantiate + free          faster (threshold 3.0x)
free children from back vs front       faster (threshold 10.0x)
```

Measured ratios here: about 3× for the server version, about 19× for pooling (instancing a 6-node scene and freeing it is the expensive part), and about 70× for freeing 4000 children from the back instead of the front. Notes:

- The server version needs manual cleanup: RIDs are not reference-counted, and forgetting `free_rid()` leaks (Godot prints `WARNING: N RIDs of type "CanvasItem" were leaked` at exit).
- Pooled nodes are out of the tree, so they do not process; reset their state (position, velocity, timers) when you take them from the pool, and free the pool when the level ends.
- **New in 4.8: removing many children is much faster.** The 4.8 release notes give 3134 ms → 14 ms for 16,000 children. In a test while writing this guide, freeing 16,000 children *from the back* took about 11.6 s with 4.7.2 and 10 ms with 4.8; `queue_free()` on every child was already fast in 4.7. Freeing from the *front* is still quadratic in 4.8 (about 9 s for 16,000 children), so the advice above stands. Freeing the *parent* frees all its children efficiently in both versions.

## 25. GPU optimization

The GPU draws the frame. Its cost depends on how many **draw calls** the CPU submits, how many **vertices** it transforms, how many **pixels** it shades (and how many times each pixel is shaded), and how expensive the **shaders** are.

### Draw calls and instancing

A **draw call** is one command from the CPU to the GPU: "draw this mesh with this material". Each one has CPU overhead in the driver. Godot reduces them automatically, but how depends on the renderer. This scene draws 2000 identical boxes, as 2000 `MeshInstance3D` nodes or as one `MultiMeshInstance3D`:

```ini
; file: gpu/project.godot
config_version=5

[application]

config/name="G14 GPU"
run/main_scene="res://boxes.tscn"
```

```gdscript
# file: gpu/boxes.gd
extends Node3D
## Draws COUNT boxes as separate nodes or as one MultiMesh (argument after "--").

const COUNT := 2000


func _ready() -> void:
	var camera := Camera3D.new()
	camera.position = Vector3(0, 0, 60)
	add_child(camera)
	add_child(DirectionalLight3D.new())
	var mode: String = OS.get_cmdline_user_args()[0]
	var mesh := BoxMesh.new()
	mesh.size = Vector3.ONE * 0.5
	if mode == "nodes":
		for i in COUNT:
			var box := MeshInstance3D.new()
			box.mesh = mesh
			box.position = _grid_position(i)
			add_child(box)
	else:
		var multimesh := MultiMesh.new()
		multimesh.transform_format = MultiMesh.TRANSFORM_3D
		multimesh.mesh = mesh
		multimesh.instance_count = COUNT
		for i in COUNT:
			multimesh.set_instance_transform(i, Transform3D(Basis(), _grid_position(i)))
		var instance := MultiMeshInstance3D.new()
		instance.multimesh = multimesh
		add_child(instance)
	for i in 5:
		await RenderingServer.frame_post_draw
	print("%-9s %-13s objects=%d draw_calls=%d nodes=%d" % [mode,
			RenderingServer.get_current_rendering_method(),
			Performance.get_monitor(Performance.RENDER_TOTAL_OBJECTS_IN_FRAME),
			Performance.get_monitor(Performance.RENDER_TOTAL_DRAW_CALLS_IN_FRAME),
			Performance.get_monitor(Performance.OBJECT_NODE_COUNT)])
	get_tree().quit()


func _grid_position(i: int) -> Vector3:
	return Vector3(i % 50 - 25, i / 50 - 20, 0)
```

```ini
; file: gpu/boxes.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://boxes.gd" id="1"]

[node name="Boxes" type="Node3D"]
script = ExtResource("1")
```

```console
$ cd gpu
$ godot --no-header --resolution 640x360 -- nodes
nodes     forward_plus  objects=2000 draw_calls=1 nodes=2004
$ godot --no-header --resolution 640x360 -- multimesh
multimesh forward_plus  objects=1 draw_calls=1 nodes=5
$ godot --no-header --resolution 640x360 --rendering-method gl_compatibility -- nodes 2>&1 | grep objects
nodes     gl_compatibility objects=2000 draw_calls=2000 nodes=2004
$ godot --no-header --resolution 640x360 --rendering-method gl_compatibility -- multimesh 2>&1 | grep objects
multimesh gl_compatibility objects=1 draw_calls=1 nodes=5
```

What this shows:

- **Forward+ (and Mobile) batch identical meshes automatically**: 2000 nodes with the same mesh and material became **one** draw call. The renderer groups instances that share mesh and material into one instanced draw.
- **Compatibility (OpenGL, and every web export) does not**: 2000 nodes are 2000 draw calls. `MultiMesh` makes it one.
- Even when draw calls are equal, 2000 nodes cost CPU: 2000 objects to cull, 2000 transforms to update, 2004 nodes in the tree. `MultiMesh` has 1 object (it is culled as a whole, so make one per area, not one for the whole world).

To keep draw calls low: share materials (the same `Material` resource, not identical copies), use texture atlases so different objects can share a material, merge static geometry, and use `MultiMesh` for repeated objects. In 2D, Godot batches consecutive `CanvasItem`s with the same texture and material automatically (in all renderers); changing textures, materials, `z_index` ordering, or `clip_children` breaks batches.

### Pixels: overdraw, resolution, effects

If the Visual Profiler shows the GPU time dominated by the opaque or transparent passes, you are probably **fill-rate bound**: too many pixels, or pixels shaded several times.

- **Transparency is expensive**: each transparent layer is shaded on top of the previous ones (overdraw), and transparent objects are sorted and drawn one by one. Use alpha scissor (`transparency = Alpha Scissor`) for foliage instead of alpha blending; keep big transparent particles few. The 3D viewport's **Display Overdraw** debug draw mode shows overdraw as brightness.
- **Resolution scaling**: render 3D at a lower resolution and upscale (`rendering/scaling_3d/mode`: bilinear, FSR 1.0, FSR 2.2, MetalFX on Apple; `scale` 0.5–1.0). The 2D UI stays sharp.
- **Expensive effects**: SSAO, SSIL, SSR, volumetric fog, SDFGI, glow, shadows from many lights. Offer quality settings ([guide 07](07-3d-and-rendering.md) lists the costs); multi-bounce occlusion is on by default in new 4.8 projects.
- **Shadows**: fewer shadow-casting lights, smaller shadow atlas sizes, `DirectionalLight3D` shadow max distance as small as possible, disable `cast_shadow` on small objects.

### Vertices: LOD and culling

- **Mesh LOD**: imported meshes get automatic levels of detail (simpler meshes at distance); tune `rendering/mesh_lod/lod_change/threshold_pixels`. **Visibility ranges** (HLOD) switch whole objects by distance.
- **Frustum culling** is automatic. **Occlusion culling** (`OccluderInstance3D`, bake in the editor, enable `rendering/occlusion_culling/use_occlusion_culling`) skips objects hidden behind walls: big wins in indoor and city scenes, nothing in open fields.
- In 2D, `VisibleOnScreenEnabler2D` disables processing of off-screen nodes; the renderer culls by itself.

### Shader compilation stutter

A **pipeline** is the GPU's compiled form of a shader together with the render state it is used with. Compiling one takes milliseconds to hundreds of milliseconds, and it happens the first time a material is drawn in a given situation: this is the classic **stutter** when a new effect appears for the first time. Godot attacks it in three ways:

- **Ubershaders** (4.4, Forward+ and Mobile): when a pipeline is not ready, Godot draws with a generic, slower "ubershader" version and compiles the specialized pipeline in the background. The first frame is a bit slower instead of freezing.
- **Pipeline cache**: compiled pipelines are saved to disk (`rendering/rendering_device/pipeline_cache/enable`), so the *second* run of the game does not compile them again.
- **Shader baker** (4.5): an export option (`shader_baker/enabled` in desktop, Android and iOS presets) that compiles the shaders of the project **at export time** for the target platform's graphics API, so even the very first run does not compile them. It makes the export slower and the package bigger. On Metal and Direct3D 12, where shader compilation is slowest, it matters most.

The `PIPELINE_COMPILATIONS_*` monitors count compilations, by reason. Here a material with new features appears at run time:

```gdscript
# file: gpu/pipelines.gd
extends Node3D
## Counts pipeline compilations when new materials appear.


func _ready() -> void:
	var camera := Camera3D.new()
	camera.position = Vector3(0, 0, 5)
	add_child(camera)
	add_child(DirectionalLight3D.new())
	await _frames(3)
	print("at start:                  ", _compilations())
	_add_torus(Color.RED, -1.0)
	await _frames(3)
	print("after a new material:      ", _compilations())
	_add_torus(Color.BLUE, 1.0)
	await _frames(3)
	print("after a similar material:  ", _compilations())
	get_tree().quit()


func _add_torus(color: Color, x: float) -> void:
	var material := StandardMaterial3D.new()
	material.albedo_color = color
	material.metallic = 0.7
	material.rim_enabled = true  # A feature no other material in the scene uses.
	var torus := MeshInstance3D.new()
	torus.mesh = TorusMesh.new()
	torus.material_override = material
	torus.position.x = x
	add_child(torus)


func _compilations() -> String:
	return "surface=%d specialization=%d" % [
			Performance.get_monitor(Performance.PIPELINE_COMPILATIONS_SURFACE),
			Performance.get_monitor(Performance.PIPELINE_COMPILATIONS_SPECIALIZATION)]


func _frames(count: int) -> void:
	for i in count:
		await RenderingServer.frame_post_draw
```

```ini
; file: gpu/pipelines.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://pipelines.gd" id="1"]

[node name="Pipelines" type="Node3D"]
script = ExtResource("1")
```

```console
$ cd gpu
$ godot --no-header --resolution 320x180 --scene res://pipelines.tscn
at start:                  surface=0 specialization=0
after a new material:      surface=3 specialization=2
after a similar material:  surface=3 specialization=2
```

The first rim-lit material caused 3 surface pipeline compilations (plus 2 background specializations); the second one, with the same *features* but a different color, reused them. `StandardMaterial3D` generates one shader per combination of enabled features, so a project with few feature combinations compiles few shaders. To avoid stutter in a game: keep the number of material feature combinations small, preload and show new effects once during a loading screen (draw them off-screen for one frame), enable the shader baker for release builds, and watch these monitors in the Debugger while you play.

## 26. Memory: usage, leaks and orphan nodes

Godot does not have a garbage collector. Memory is managed in two ways, and each has its own way to leak:

- **`RefCounted`** objects (all `Resource`s, and classes that extend `RefCounted`) are freed when the last reference disappears. They leak when two objects reference each other (a **cycle**): neither count reaches zero.
- **Other `Object`s, including every `Node`**, live until you free them (`free()`, `queue_free()`, or freeing their parent). A node removed from the tree with `remove_child()` and then forgotten is an **orphan node**: it still uses memory, forever.

The tools:

| Tool | Shows |
|---|---|
| `OS.get_static_memory_usage()`, `OS.get_static_memory_peak_usage()` | bytes allocated by the engine (`Performance.MEMORY_STATIC`, `MEMORY_STATIC_MAX`) |
| `Performance.OBJECT_COUNT`, `OBJECT_RESOURCE_COUNT`, `OBJECT_NODE_COUNT` | live objects, resources, nodes |
| `Performance.OBJECT_ORPHAN_NODE_COUNT` | nodes not in the tree and not freed |
| `Node.print_orphan_nodes()`, `Node.get_orphan_node_ids()` | which nodes are orphans (debug builds) |
| `RENDER_VIDEO_MEM_USED`, Debugger → Video RAM | GPU memory |
| `--verbose` at exit | the list of leaked objects ("ObjectDB instances leaked at exit") |

```gdscript
# file: perf/leaks.gd
extends Node


class Player extends RefCounted:
	var name: String
	var party: Party


class Party extends RefCounted:
	var members: Array[Player] = []


class WeakPlayer extends RefCounted:
	var name: String
	var party: WeakRef  # Does not keep the party alive.


func _ready() -> void:
	# 1. Orphan nodes: removed from the tree and forgotten.
	var orphans_before := Performance.get_monitor(Performance.OBJECT_ORPHAN_NODE_COUNT)
	var popup := Node.new()
	popup.name = "ForgottenPopup"
	add_child(popup)
	remove_child(popup)  # Removed, not freed.
	print("orphans: +", _delta(Performance.OBJECT_ORPHAN_NODE_COUNT, orphans_before))
	print("orphan ids: ", Node.get_orphan_node_ids().size())
	popup.free()  # The fix: free it (or queue_free() instead of remove_child()).
	print("after free: +", _delta(Performance.OBJECT_ORPHAN_NODE_COUNT, orphans_before))

	# 2. A RefCounted cycle: player -> party -> player.
	var objects_before := Performance.get_monitor(Performance.OBJECT_COUNT)
	_make_cycle()
	print("objects leaked by the cycle: ", _delta(Performance.OBJECT_COUNT, objects_before))

	# 3. The same structure with a WeakRef back-reference.
	objects_before = Performance.get_monitor(Performance.OBJECT_COUNT)
	_make_weak()
	print("objects leaked with WeakRef: ", _delta(Performance.OBJECT_COUNT, objects_before))

	# 4. A node that is never added and never freed: reported at exit.
	var menu := Node.new()
	menu.name = "ForgottenMenu"
	get_tree().quit()


func _delta(monitor: Performance.Monitor, before: float) -> int:
	return int(Performance.get_monitor(monitor) - before)


func _make_cycle() -> void:
	var party := Party.new()
	var player := Player.new()
	player.name = "Ada"
	player.party = party
	party.members.append(player)
	# Both local variables end here, but each object keeps the other alive.


func _make_weak() -> void:
	var party := Party.new()
	var player := WeakPlayer.new()
	player.name = "Ada"
	player.party = weakref(party)
	# Party.members expects Player, so this demo only stores the weak side.
```

```ini
; file: perf/leaks.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://leaks.gd" id="1"]

[node name="Leaks" type="Node"]
script = ExtResource("1")
```

```console
$ cd perf
$ godot --headless --no-header --scene res://leaks.tscn
orphans: +1
orphan ids: 1
after free: +0
objects leaked by the cycle: 2
objects leaked with WeakRef: 0
WARNING: 1 ObjectDB instance was leaked at exit (run with `--verbose` for details).
   at: cleanup (core/object/object.cpp:<any>)
$ godot --headless --no-header --verbose --scene res://leaks.tscn 2>&1 | grep -E '^(Leaked|Hint)'
Leaked instance: Node:<any> - Node path: 
Hint: Leaked instances typically happen when nodes are removed from the scene tree (with `remove_child()`) but not freed (with `free()` or `queue_free()`).
```

The cycle leaked two objects while the game ran (the object count went up by 2 and stayed there). At exit, only the forgotten `Node` is reported, and `--verbose` names its class. The two cycle objects are not reported because they are instances of GDScript classes, and GDScript breaks such leftovers while it shuts down (a multi-pass shutdown, improved in 4.8); a leak in a running game is still a leak, so watch the counters, not only the exit warning. Ways out of cycles: make one direction a `WeakRef` (`weakref(obj)`, then `ref.get_ref()` which returns `null` once the object is gone), break the cycle explicitly when you are done (`party.members.clear()`), or make the owner a `Node` that you free.

Memory habits:

- Use `queue_free()` to remove nodes you do not need; use `remove_child()` only when you will add the node again (pooling, moving between parents).
- Watch `OBJECT_NODE_COUNT` and `OBJECT_ORPHAN_NODE_COUNT` in the Monitors tab while you play a level several times: if they grow every time, something leaks. Test frameworks can check this automatically (GUT's `assert_no_new_orphans()`, gdUnit4's orphan detection, section 29–30).
- **Resources are cached**: `load()` returns the same object while someone holds it. A huge texture stays in memory as long as any node, script variable or `preload` constant refers to it. `preload` in a script keeps the resource for as long as the script is loaded (usually forever).
- **Textures dominate memory**: use VRAM compression, mipmaps only where needed, sizes that fit the screen. New in 4.8 (Forward+/Mobile): **texture streaming** (`rendering/textures/streaming/enabled`) loads high mip levels only when they are needed, and `RENDER_STREAMING_TEXTURE_MEM_USED` shows its memory ([guide 07](07-3d-and-rendering.md)).
- The Debugger's Video RAM tab lists every texture with its size: sort by size and question the top entries.

For **physics** performance and tuning (tick rate, solver iterations, sleeping bodies, shape choice, Jolt settings, the non-allocating query API), see [guide 06](06-physics.md).

## 27. Automated testing: a test runner in plain GDScript

Automated tests run your code without a human, and tell you when something breaks. In Godot they run headless: `godot --headless --script runner.gd` starts the engine without a window, runs the tests, and ends with an **exit code** (0 = all passed, anything else = failure) that CI systems understand. You do not need a framework for that. A small runner in plain GDScript, about 100 lines, already gives you test discovery, assertions, scene tests with real frames, error detection and leak detection. Sections 29 and 30 show the two popular frameworks, GUT and gdUnit4, which add much more.

The project under test, `testing/`, has an inventory class and a player scene:

```ini
; file: testing/project.godot
config_version=5

[application]

config/name="G14 Testing"
config/version="2.3.0"
run/main_scene="res://game/main.tscn"

[input]

move_right={
"deadzone": 0.2,
"events": [Object(InputEventKey,"resource_local_to_scene":false,"resource_name":"","device":-1,"window_id":0,"alt_pressed":false,"shift_pressed":false,"ctrl_pressed":false,"meta_pressed":false,"pressed":false,"keycode":0,"physical_keycode":68,"key_label":0,"unicode":100,"location":0,"echo":false,"script":null)
]
}
```

The `[input]` section defines the action `move_right` bound to the physical **D** key (`physical_keycode` 68), in the format the editor writes from **Project Settings → Input Map**.

```gdscript
# file: testing/game/inventory.gd
class_name Inventory
extends RefCounted
## A stack-based inventory. Pure logic: easy to unit test.

signal item_added(item: String, new_count: int)

const MAX_STACK := 99

var _counts: Dictionary[String, int] = {}


func add(item: String, count: int = 1) -> int:
	assert(count > 0, "count must be positive")
	var new_count: int = mini(_counts.get(item, 0) + count, MAX_STACK)
	_counts[item] = new_count
	item_added.emit(item, new_count)
	return new_count


func remove(item: String, count: int = 1) -> bool:
	if count_of(item) < count:
		return false
	_counts[item] -= count
	if _counts[item] == 0:
		_counts.erase(item)
	return true


func count_of(item: String) -> int:
	return _counts.get(item, 0)
```

```gdscript
# file: testing/game/player.gd
class_name Player
extends CharacterBody2D
## Moves right while "move_right" is held (left with the built-in "ui_left").

const SPEED := 120.0


func _physics_process(_delta: float) -> void:
	velocity.x = Input.get_axis(&"ui_left", &"move_right") * SPEED
	move_and_slide()
```

```ini
; file: testing/game/player.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://game/player.gd" id="1"]

[sub_resource type="RectangleShape2D" id="body"]
size = Vector2(16, 16)

[node name="Player" type="CharacterBody2D"]
script = ExtResource("1")

[node name="Shape" type="CollisionShape2D" parent="."]
shape = SubResource("body")
```

A main scene, so the project can also be exported and smoke-tested in CI:

```gdscript
# file: testing/game/main.gd
extends Node2D


func _ready() -> void:
	add_child(preload("res://game/player.tscn").instantiate())
	print("G14 Testing %s started (%s build)" % [
			ProjectSettings.get_setting("application/config/version"),
			"debug" if OS.is_debug_build() else "release"])
	if "--smoke-test" in OS.get_cmdline_user_args():
		await get_tree().create_timer(0.5).timeout
		print("smoke test passed")
		get_tree().quit()
```

```ini
; file: testing/game/main.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://game/main.gd" id="1"]

[node name="Main" type="Node2D"]
script = ExtResource("1")
```

Test outputs and exports go to `build/`, and gdUnit4 (section 30) writes to `reports/`; neither may be imported by the editor:

```text
# file: testing/build/.gdignore
CI outputs.
```

```text
# file: testing/reports/.gdignore
gdUnit4 reports.
```

### The runner

Each test file extends a base class with assertion methods. Every method whose name starts with `test_` is a test; each test gets a fresh instance of its file, added to the scene tree, so tests can add nodes and wait for frames.

```gdscript
# file: testing/tests/test_case.gd
class_name TestCase
extends Node
## Base class for tests run by tests/runner.gd.

var failures: PackedStringArray = []


## Called before / after every test method. Override as needed.
func before_each() -> void:
	pass


func after_each() -> void:
	pass


func assert_eq(actual: Variant, expected: Variant, message: String = "") -> void:
	if typeof(actual) != typeof(expected) or actual != expected:
		_fail("expected %s but got %s" % [var_to_str(expected), var_to_str(actual)], message)


func assert_true(condition: bool, message: String = "") -> void:
	if not condition:
		_fail("expected true", message)


func assert_almost_eq(actual: float, expected: float, tolerance: float,
		message: String = "") -> void:
	if absf(actual - expected) > tolerance:
		_fail("expected %s ± %s but got %s" % [expected, tolerance, actual], message)


## Waits for `count` physics frames (deterministic with --fixed-fps).
func physics_frames(count: int) -> void:
	for i in count:
		await get_tree().physics_frame


func _fail(what: String, message: String) -> void:
	# Frame 0 is _fail, frame 1 the assert_* method, frame 2 the test.
	var where := ""
	var backtraces := Engine.capture_script_backtraces()
	if not backtraces.is_empty() and backtraces[0].get_frame_count() > 2:
		where = " (%s:%d)" % [backtraces[0].get_frame_file(2).get_file(),
				backtraces[0].get_frame_line(2)]
	failures.append(what + (": " + message if message else "") + where)
```

```gdscript
# file: testing/tests/runner.gd
extends SceneTree
## Minimal test runner.
## Usage: godot --headless --fixed-fps 60 --script tests/runner.gd [-- res://dir ...]

const DEFAULT_DIRS: PackedStringArray = ["res://tests/unit", "res://tests/scene"]


## Counts errors (not warnings) printed while a test runs.
class ErrorCounter extends Logger:
	var count := 0
	var _mutex := Mutex.new()

	func _log_error(_function: String, _file: String, _line: int, _code: String,
			_rationale: String, _editor_notify: bool, error_type: int,
			_script_backtraces: Array[ScriptBacktrace]) -> void:
		if error_type != ERROR_TYPE_WARNING:
			_mutex.lock()
			count += 1
			_mutex.unlock()


func _initialize() -> void:
	# The root viewport enters the tree only after _initialize() returns:
	# wait one frame, or nodes added below are not "inside the tree" yet.
	await process_frame
	var dirs := OS.get_cmdline_user_args()
	if dirs.is_empty():
		dirs = DEFAULT_DIRS
	var errors := ErrorCounter.new()
	OS.add_logger(errors)
	var passed := 0
	var failed := 0
	for dir in dirs:
		for path in _find_test_files(dir):
			print(path.trim_prefix("res://"))
			var script: GDScript = load(path)
			for method in script.get_script_method_list():
				var test_name: String = method.name
				if not test_name.begins_with("test_"):
					continue
				await process_frame  # Start every test at the same point of a frame.
				var orphans_before := Performance.get_monitor(Performance.OBJECT_ORPHAN_NODE_COUNT)
				var errors_before := errors.count
				var test: TestCase = script.new()
				root.add_child(test)
				test.before_each()
				await test.call(test_name)  # Works for normal methods and coroutines.
				test.after_each()
				var problems := test.failures.duplicate()
				test.free()
				if errors.count > errors_before:
					problems.append("%d error(s) printed during the test" % (errors.count - errors_before))
				var leaked := int(Performance.get_monitor(Performance.OBJECT_ORPHAN_NODE_COUNT) - orphans_before)
				if leaked > 0:
					problems.append("%d orphan node(s) leaked" % leaked)
				if problems.is_empty():
					passed += 1
					print("  PASS ", test_name)
				else:
					failed += 1
					print("  FAIL ", test_name)
					for problem in problems:
						print("       ", problem)
	OS.remove_logger(errors)
	print("%d passed, %d failed" % [passed, failed])
	quit(1 if failed > 0 else 0)


func _find_test_files(dir: String) -> PackedStringArray:
	var found: PackedStringArray = []
	for file in DirAccess.get_files_at(dir):
		if file.begins_with("test_") and file.ends_with(".gd"):
			found.append(dir.path_join(file))
	found.sort()
	return found
```

How it works, and why:

- `await process_frame` at the start is essential, and easy to forget. In a script that `extends SceneTree`, `_initialize()` runs **before** the root viewport is inside the tree. A node added to `root` at that moment is not inside the tree either, so `get_tree()` returns `null` in it, and the first scene test fails with `ERROR: Parameter "data.tree" is null` followed by `Invalid access to property or key 'physics_frame' on a base object of type 'null instance'`. One frame later, everything works.
- Each test also starts after an `await process_frame`, so it begins at the same point of a frame whatever the previous test did. Without it, the number of physics steps a scene test sees depends on where the previous test stopped (it ended inside a physics step, so the next one would get one extra step).
- `get_script_method_list()` lists the methods of the test script (in declaration order), which is how the runner discovers `test_*` methods without any registration.
- `await test.call(name)` waits for tests that are coroutines (tests that `await` frames or signals) and returns at once for normal methods.
- A custom **`Logger`** (section 20) counts errors printed during each test: a `push_error()` or a script error in game code fails the test even if all assertions passed. Without this, a test can "pass" while the game prints errors.
- The **orphan-node** count before and after each test catches nodes that the code removed from the tree but never freed (section 26).
- `quit(1 if failed > 0 else 0)` sets the process exit code. `SceneTree.quit(exit_code)` is the only correct way to end with a code; the code is returned when the engine finishes the frame.

Unit tests for the inventory:

```gdscript
# file: testing/tests/unit/test_inventory.gd
extends TestCase

var inventory: Inventory


func before_each() -> void:
	inventory = Inventory.new()


func test_add_returns_the_new_count() -> void:
	assert_eq(inventory.add("potion", 3), 3)
	assert_eq(inventory.add("potion", 2), 5)


func test_stacks_are_capped() -> void:
	inventory.add("arrow", 150)
	assert_eq(inventory.count_of("arrow"), Inventory.MAX_STACK)


func test_remove_more_than_owned_fails() -> void:
	inventory.add("gem", 1)
	assert_true(not inventory.remove("gem", 2), "cannot remove 2 of 1")
	assert_eq(inventory.count_of("gem"), 1)


func test_item_added_signal() -> void:
	var received: Array = []
	inventory.item_added.connect(func(item: String, count: int) -> void:
		received.append([item, count]))
	inventory.add("gem")
	inventory.add("gem")
	assert_eq(received, [["gem", 1], ["gem", 2]])
```

## 28. Testing scenes: input and frames

Unit tests check pure logic. **Scene tests** load a real scene, run real frames, simulate input, and check the result. Two things make them deterministic:

- **`--fixed-fps 60`**: every frame advances game time by exactly 1/60 s, regardless of how fast the machine is (also with `--headless`, where frames would otherwise run as fast as possible). Physics runs once per frame at the default 60 ticks per second.
- **Awaiting frames**: `await get_tree().physics_frame` waits for the next physics step; `await get_tree().process_frame` for the next process step.

Input can be simulated in two ways:

- `Input.action_press(&"move_right")` / `Input.action_release(...)`: sets the action state directly. Simple, and independent of key bindings.
- `Input.parse_input_event(event)`: injects a real `InputEvent` (a key, a mouse click, a touch) as if the device sent it, through the whole input pipeline (`_input`, `_unhandled_input`, GUI, actions). Use it to test bindings and UI. It works in headless mode too. Events are **buffered** (and similar events accumulated) until the engine flushes them during the next frame, so *when* the press takes effect depends on where in the frame you are; call `Input.flush_buffered_events()` right after to deliver them immediately. Without it, the key test below moved the player by 58 pixels in one run and 60 in another.

```gdscript
# file: testing/tests/scene/test_player.gd
extends TestCase

const PlayerScene := preload("res://game/player.tscn")

var player: Player


func before_each() -> void:
	player = PlayerScene.instantiate()
	add_child(player)


func after_each() -> void:
	Input.action_release(&"move_right")


func test_moves_right_while_action_is_held() -> void:
	Input.action_press(&"move_right")
	await physics_frames(60)
	# 59, not 60, physics steps moved the player: see the text.
	assert_almost_eq(player.position.x, 59 * 2.0, 0.001)


func test_d_key_moves_right() -> void:
	var key := InputEventKey.new()
	key.physical_keycode = KEY_D
	key.pressed = true
	Input.parse_input_event(key)
	Input.flush_buffered_events()  # Deliver now, not at the next frame.
	await physics_frames(30)
	var released := key.duplicate() as InputEventKey
	released.pressed = false
	Input.parse_input_event(released)
	Input.flush_buffered_events()
	await physics_frames(30)
	assert_almost_eq(player.position.x, 29 * 2.0, 0.001, "stops when the key is released")


func test_stops_at_a_wall() -> void:
	var wall := StaticBody2D.new()
	var shape := CollisionShape2D.new()
	shape.shape = RectangleShape2D.new()
	(shape.shape as RectangleShape2D).size = Vector2(4, 100)
	wall.add_child(shape)
	wall.position = Vector2(50, 0)
	add_child(wall)
	Input.action_press(&"move_right")
	await physics_frames(60)
	assert_true(player.position.x < 40.0, "player went through the wall: x = %s" % player.position.x)
	assert_true(player.is_on_wall(), "player should touch the wall")
```

Run the unit and scene tests:

```console
$ cd testing
$ (godot --headless --quiet --import; true) >/dev/null 2>&1
$ godot --headless --no-header --fixed-fps 60 --script tests/runner.gd; echo "exit code: $?"
tests/unit/test_inventory.gd
  PASS test_add_returns_the_new_count
  PASS test_stacks_are_capped
  PASS test_remove_more_than_owned_fails
  PASS test_item_added_signal
tests/scene/test_player.gd
  PASS test_moves_right_while_action_is_held
  PASS test_d_key_moves_right
  PASS test_stops_at_a_wall
7 passed, 0 failed
exit code: 0
```

**Why 59 and not 60?** At 120 pixels per second and 1/60 s per step the player moves 2 pixels per physics step, so 60 steps would be 120 pixels. But `SceneTree.physics_frame` is emitted at the *start* of each physics step, *before* the nodes' `_physics_process()` runs. When the 60th `await` returns, the 60th step has not moved the player yet: 59 steps did. This one-frame offset surprises everyone once; the cure is to know it, or to wait one extra frame before asserting. The same happens in the key test (29 steps, then the release).

Now a file of deliberately broken tests, to see what failures look like:

```gdscript
# file: testing/tests/broken/test_broken.gd
extends TestCase


func test_wrong_expectation() -> void:
	var inventory := Inventory.new()
	inventory.add("sword")
	assert_eq(inventory.count_of("sword"), 2, "we expected two swords")


func test_code_with_a_script_error() -> void:
	var missing: Node = null
	missing.queue_free()  # Script error: the test function stops here.


func test_leaks_a_node() -> void:
	var menu := Node.new()
	add_child(menu)
	remove_child(menu)  # Removed but never freed.


func test_with_wrong_type() -> void:
	assert_eq(Inventory.new().add("coin", 1), 1.0)
```

```console
$ cd testing
$ godot --headless --no-header --fixed-fps 60 --script tests/runner.gd -- res://tests/broken 2>/dev/null; echo "exit code: $?"
tests/broken/test_broken.gd
  FAIL test_wrong_expectation
       expected 2 but got 1: we expected two swords (test_broken.gd:8)
  FAIL test_code_with_a_script_error
       1 error(s) printed during the test
  FAIL test_leaks_a_node
       1 orphan node(s) leaked
  FAIL test_with_wrong_type
       expected 1.0 but got 1 (test_broken.gd:23)
0 passed, 4 failed
exit code: 1
```

(`2>/dev/null` hides the script error's own message, which is printed to stderr.) The last test shows a design choice: `assert_eq` compares types strictly, so `1` (an `int`) is not equal to `1.0` (a `float`), although `1 == 1.0` is `true` in GDScript. Strict checks catch accidental type changes in game data.

More techniques for scene tests:

- **Signals with a timeout**: `await` a signal, but never forever. A helper that races the signal against `get_tree().create_timer(2.0).timeout` keeps a broken test from hanging CI.
- **Time scale**: `Engine.time_scale = 4.0` makes timers and physics run faster in game time for long scenarios (with `--fixed-fps`, the simulated time per frame grows too).
- **Mouse and UI**: create `InputEventMouseButton` with `position` in viewport coordinates and `parse_input_event()` it; for `Control`s, wait one `process_frame` after adding them so their layout is computed. The Burraco case study clicks its UI exactly this way.
- **Randomness**: seed it (`seed(1234)`, or a `RandomNumberGenerator` with a fixed `seed`) in `before_each()`.
- **Autoloads**: a `--script` runner whose script `extends SceneTree` does not run your main scene, but it does add the project's autoloads to the tree before `_initialize()`; tests can use them, and should reset their state in `before_each()`.

## 29. GUT

**GUT** (Godot Unit Test, https://github.com/bitwes/Gut) is the oldest Godot test framework, written in GDScript. It adds a large assertion library, doubles (mocks) and stubs, spies on signals, parameterized tests, an editor panel to run tests, JUnit XML output for CI, and orphan detection. The version used here is **9.7.1** (July 2026), the latest release when this guide was written. It was released for Godot 4.7 (from GUT's `godot_4_7` branch); it ran this guide's tests with 4.8 without problems.

Install it into the project's `addons/` folder. In the editor you would use the **AssetLib** tab; on the command line, download the release archive from GitHub into a work folder, and copy the `addons/gut` folder:

```console
$ mkdir -p downloads
$ curl -sSL -o downloads/gut-9.7.1.zip https://github.com/bitwes/Gut/archive/refs/tags/v9.7.1.zip
$ unzip -q -o downloads/gut-9.7.1.zip 'Gut-9.7.1/addons/gut/*' -d downloads
$ mkdir -p testing/addons && cp -r downloads/Gut-9.7.1/addons/gut testing/addons/
$ ls testing/addons/gut/plugin.cfg testing/addons/gut/gut_cmdln.gd
testing/addons/gut/gut_cmdln.gd
testing/addons/gut/plugin.cfg
```

(Enabling the plugin in **Project Settings → Plugins** adds GUT's panel to the editor; the command-line runner works without enabling it.) GUT tests extend `GutTest`; files start with `test_` and methods with `test_`:

```gdscript
# file: testing/tests/gut/test_inventory_gut.gd
extends GutTest

var inventory: Inventory


func before_each() -> void:
	inventory = Inventory.new()


func test_add_returns_the_new_count() -> void:
	assert_eq(inventory.add("potion", 3), 3)
	assert_eq(inventory.add("potion", 2), 5)


func test_item_added_signal() -> void:
	watch_signals(inventory)
	inventory.add("gem")
	assert_signal_emitted_with_parameters(inventory, "item_added", ["gem", 1])


func test_counts_are_capped(params: Array = use_parameters([[1, 1], [98, 98], [99, 99], [150, 99]])) -> void:
	inventory.add("arrow", params[0])
	assert_eq(inventory.count_of("arrow"), params[1], "adding %d arrows" % params[0])


func test_player_walks_right() -> void:
	var player: Player = add_child_autofree(load("res://game/player.tscn").instantiate())
	Input.action_press(&"move_right")
	await wait_physics_frames(30)
	Input.action_release(&"move_right")
	assert_gt(player.position.x, 50.0)
	assert_no_new_orphans()
```

`use_parameters()` runs a test once per entry; `add_child_autofree()` adds a node and frees it after the test; `wait_physics_frames()` awaits physics steps; `assert_no_new_orphans()` checks for leaked nodes. Run GUT headless with its command-line script:

```console
$ cd testing
$ (godot --headless --quiet --import; true) >/dev/null 2>&1
$ mkdir -p build
$ godot --headless --no-header --fixed-fps 60 -s addons/gut/gut_cmdln.gd -gdir=res://tests/gut -gexit -gjunit_xml_file=res://build/gut-results.xml; echo "exit code: $?"
---  GUT  ---
[INFO]:  using [<any>] for temporary output.
Godot version:  4.8.0
GUT version:  9.7.1


res://tests/gut/test_inventory_gut.gd
* test_add_returns_the_new_count
* test_item_added_signal
* test_counts_are_capped<parameterized>
    - params[0]([1, 1])
    - params[1]([98, 98])
    - params[2]([99, 99])
    - params[3]([150, 99])
* test_player_walks_right
4/4 passed.




==============================================
= Run Summary
==============================================

Totals
------
Scripts               1
Tests                 4
Passing Tests         4
Asserts               9
Time              <any>


---- All tests passed! ----
GUT 0.0.0:  https://github.com/bitwes/Gut/releases/tag/v0.0.0 is now available!

Results saved to res://build/gut-results.xml
exit code: 0
$ grep -o 'tests="[0-9]*" failures="[0-9]*"' build/gut-results.xml | head -1
tests="4" failures="0"
```

Notes on the output:

- `-gdir` chooses the test folder (repeatable), `-gexit` quits when done (without it the window stays open), `-gjunit_xml_file` writes a JUnit XML report that CI servers display. `-gselect=<file part>` and `-gunit_test_name=<test part>` run a subset. The options can also live in a `.gutconfig.json` file.
- The exit code is 0 when all tests pass and 1 otherwise.
- The last line ("GUT 0.0.0 … is now available") is GUT's version check: its table of "which GUT for which Godot" does not know 4.8 yet, so it suggests a version that does not exist. It does not affect the run; ignore it until a release for 4.8 appears.
- A parameterized test counts as one test, with its cases listed under it.
- Exclude the framework and the tests from exports: `exclude_filter="addons/gut/*, tests/*"`.

## 30. gdUnit4

**gdUnit4** (https://github.com/godot-gdunit-labs/gdUnit4, formerly under the MikeSchulze account) is the other major framework. It is also written in GDScript and also supports C#. It has fluent assertions (`assert_int(x).is_equal(3)`), mocks and spies, parameterized tests, fuzzing, a **scene runner** that simulates input and frames, an editor inspector with a test tree, and HTML and JUnit XML reports. The version used here is **6.2.3** (November 2026); its CI already tested against Godot 4.8 development snapshots.

```console
$ curl -sSL -o downloads/gdunit4-6.2.3.zip https://github.com/godot-gdunit-labs/gdUnit4/archive/refs/tags/v6.2.3.zip
$ unzip -q -o downloads/gdunit4-6.2.3.zip 'gdUnit4-6.2.3/addons/gdUnit4/*' -d downloads
$ cp -r downloads/gdUnit4-6.2.3/addons/gdUnit4 testing/addons/
$ ls testing/addons/gdUnit4/bin
GdUnitCmdTool.gd
GdUnitCopyLog.gd
```

A test suite extends `GdUnitTestSuite`. The scene test uses gdUnit4's `scene_runner()`, which loads a scene, lets you simulate actions, keys and mouse, and steps frames:

```gdscript
# file: testing/tests/gdunit/inventory_test.gd
extends GdUnitTestSuite


func test_add_returns_the_new_count() -> void:
	var inventory := Inventory.new()
	assert_int(inventory.add("potion", 3)).is_equal(3)
	assert_int(inventory.add("potion", 2)).is_equal(5)


func test_remove_more_than_owned_fails() -> void:
	var inventory := Inventory.new()
	inventory.add("gem")
	assert_bool(inventory.remove("gem", 2)).is_false()
	assert_int(inventory.count_of("gem")).is_equal(1)


func test_item_added_signal() -> void:
	var inventory := Inventory.new()
	monitor_signals(inventory)
	inventory.add("gem")
	await assert_signal(inventory).is_emitted("item_added", ["gem", 1])


@warning_ignore("unused_parameter")
func test_counts_are_capped(added: int, expected: int, test_parameters := [
		[1, 1], [99, 99], [150, 99]]) -> void:
	var inventory := Inventory.new()
	inventory.add("arrow", added)
	assert_int(inventory.count_of("arrow")).is_equal(expected)


func test_player_walks_right() -> void:
	var runner := scene_runner("res://game/player.tscn")
	runner.simulate_action_press("move_right")
	await runner.simulate_frames(30)
	runner.simulate_action_release("move_right")
	var player: Player = runner.scene()
	assert_float(player.position.x).is_greater(30.0)
```

gdUnit4 ships `runtest.sh` (`runtest.cmd` on Windows), which runs its command-line tool and then copies the reports. The tool is `addons/gdUnit4/bin/GdUnitCmdTool.gd`:

```console
$ cd testing
$ (godot --headless --quiet --import; true) >/dev/null 2>&1
$ GODOT_BIN=$(command -v godot) bash addons/gdUnit4/runtest.sh --headless --fixed-fps 60 --add res://tests/gdunit --ignoreHeadlessMode > ../gdunit.log 2>&1; echo "exit code: $?"
exit code: 0
$ grep -E 'PASSED|FAILED|Overall Summary|Executed test' ../gdunit.log | sed -E 's/ [0-9]+ms//'
  res://tests/gdunit/inventory_test.gd > test_add_returns_the_new_count PASSED
  res://tests/gdunit/inventory_test.gd > test_remove_more_than_owned_fails PASSED
  res://tests/gdunit/inventory_test.gd > test_item_added_signal PASSED
  res://tests/gdunit/inventory_test.gd > test_counts_are_capped:0 (1, 1) PASSED
  res://tests/gdunit/inventory_test.gd > test_counts_are_capped:1 (99, 99) PASSED
  res://tests/gdunit/inventory_test.gd > test_counts_are_capped:2 (150, 99) PASSED
  res://tests/gdunit/inventory_test.gd > test_player_walks_right PASSED
Statistics: 7 test cases | 0 errors | 0 failures | 0 flaky | 0 skipped | 0 orphans | PASSED
Overall Summary: 7 test cases | 0 errors | 0 failures | 0 flaky | 0 skipped | 0 orphans |
Executed test suites: (1/1)
Executed test cases : (7/7)
$ ls reports/report_1
<any>
...
```

Details:

- **`--fixed-fps 60`** matters for the scene test: `simulate_frames(30)` waits 30 *process* frames, and without a fixed frame rate a headless run produces frames as fast as it can, while physics still advances in real time. The first version of this test, without the option, failed with "Expecting to be greater than: 30.000000 but was 24.000000": only 12 physics steps had happened in the 210 ms the 30 frames took. Godot options can be added anywhere on the `runtest.sh` command line; it passes them on.
- The exit code is 0 when all tests pass, and 100 when some fail.
- `--add <dir or file>` selects tests (repeatable), `--ignore <suite:test>` skips, `-rd <dir>` sets the report folder, `-c` continues after failures. The output is colored and starts by clearing the screen, so it is redirected to a file here and filtered.
- **`--ignoreHeadlessMode`** is required with `--headless`: gdUnit4 refuses to run headless by default because, as its warning says, real `InputEvent`s are not delivered in headless mode. Action simulation (as above) works; tests that need real mouse or keyboard event delivery should run with a (virtual) display instead. In CI on Linux, `xvfb-run` provides one.
- `runtest.sh` starts Godot with `-d --remote-debug tcp://127.0.0.1:0`: debug mode, plus a debugger address that can never connect, so that a script error does not drop into the interactive `debug>` prompt of section 18 and hang CI.
- The `reports/` folder has an HTML report (`index.html`) and JUnit XML (`results.xml`).

GUT or gdUnit4? Both are mature. GUT is simpler and very GDScript-flavored; gdUnit4 has richer assertions, a scene runner, C# support and a more IDE-like editor integration. The hand-written runner of section 27 is enough for many projects and has no dependency to update. Whatever you choose, run it in CI on every push.

## 31. Golden-image tests

A **golden-image test** renders a scene, compares the picture with a stored reference ("golden") image, and fails if too many pixels differ. It catches rendering regressions: a shader change, a broken material, a UI layout that moved. It needs a real renderer (not `--headless`), so it runs with a display (on Linux CI, a virtual one with `xvfb-run`), and the reference must be made on the same renderer and driver, because GPUs and drivers produce slightly different pixels. Use a tolerance, and keep the scenes simple and static.

```ini
; file: testing/tests/golden/badge.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://tests/golden/golden_test.gd" id="1"]

[node name="Badge" type="Node2D"]
script = ExtResource("1")

[node name="Background" type="ColorRect" parent="."]
offset_right = 160.0
offset_bottom = 90.0
color = Color(0.16, 0.44, 0.59, 1)

[node name="Star" type="Polygon2D" parent="."]
position = Vector2(80, 45)
color = Color(0.96, 0.83, 0.37, 1)
polygon = PackedVector2Array(0, -36, 9, -11, 34, -11, 14, 4, 21, 29, 0, 14, -21, 29, -14, 4, -34, -11, -9, -11)
```

```gdscript
# file: testing/tests/golden/golden_test.gd
extends Node2D
## Renders this scene and compares it with the golden image.
## Arguments after "--": "update" rewrites the golden image, "break" simulates a regression.

const GOLDEN := "res://tests/golden/expected/badge.png"
const CHANNEL_TOLERANCE := 0.02   # per color channel, 0..1
const MAX_DIFFERENT := 0.001      # fraction of pixels allowed to differ


func _ready() -> void:
	var args := OS.get_cmdline_user_args()
	if "break" in args:
		$Star.position.x += 3  # A "bug": the star moved by 3 pixels.
	await RenderingServer.frame_post_draw
	await RenderingServer.frame_post_draw
	var image := get_viewport().get_texture().get_image()
	if "update" in args:
		image.save_png(GOLDEN)
		print("golden image written: ", image.get_size())
		get_tree().quit(0)
		return
	var expected := Image.load_from_file(GOLDEN)
	var different := _count_different(image, expected)
	var total := image.get_width() * image.get_height()
	var ok := different <= int(total * MAX_DIFFERENT)
	print("%s: %d of %d pixels differ" % ["PASS" if ok else "FAIL", different, total])
	get_tree().quit(0 if ok else 1)


func _count_different(actual: Image, expected: Image) -> int:
	if actual.get_size() != expected.get_size():
		return actual.get_width() * actual.get_height()
	var count := 0
	for y in actual.get_height():
		for x in actual.get_width():
			var a := actual.get_pixel(x, y)
			var e := expected.get_pixel(x, y)
			if maxf(maxf(absf(a.r - e.r), absf(a.g - e.g)), absf(a.b - e.b)) > CHANNEL_TOLERANCE:
				count += 1
	return count
```

The golden images live in a folder with a `.gdignore`, so the editor does not import them as textures (and they are not exported):

```text
# file: testing/tests/golden/expected/.gdignore
Golden images: compared as raw PNG files, never imported.
```

```console
$ cd testing
$ godot --no-header --resolution 160x90 --scene res://tests/golden/badge.tscn -- update
golden image written: (160, 90)
$ godot --no-header --resolution 160x90 --scene res://tests/golden/badge.tscn; echo "exit code: $?"
PASS: 0 of 14400 pixels differ
exit code: 0
$ godot --no-header --resolution 160x90 --scene res://tests/golden/badge.tscn -- break; echo "exit code: $?"
FAIL: <any> of 14400 pixels differ
exit code: 1
```

![The golden image: a yellow star on a blue rectangle](images/14-golden-badge.png)

In a real project you would commit the golden images, generate them once per renderer (Forward+, Compatibility) on the CI machine, and when a test fails, save the actual image and a difference image as CI artifacts so a human can decide whether the change is a bug or an intended improvement (then update the golden).

## 32. CI pipelines

**Continuous integration** runs the tests and the exports on a server for every push. Godot needs no license or login, so CI only needs to: download the editor binary and the export templates (and cache them), import the project, run the tests, export, and keep the builds as artifacts. The steps are the same everywhere, so put them in a script that you can also run locally:

```bash
# file: testing/ci/run_ci.sh
# The CI steps for the G14 Testing project. Run from anywhere: bash ci/run_ci.sh
# GODOT may point to the editor binary; the default is "godot" from PATH.
set -euo pipefail
GODOT="${GODOT:-godot}"
cd "$(dirname "$0")/.."

echo "== Godot $("$GODOT" --version)"

# Runs an editor command (import or export) with its output in a log file.
# Godot 4.8.0 sometimes aborts while shutting down after a successful run
# (exit code 134, "Parameter "singleton" is null"): accept that one case.
editor_step() {
	local log="build/$1.log"
	shift
	"$GODOT" --headless --quiet "$@" > "$log" 2>&1 && return 0
	local code=$?
	if [ "$code" -eq 134 ] && grep -q 'is_cmdline_mode' "$log"; then
		return 0
	fi
	cat "$log"
	return "$code"
}

mkdir -p build/linux

echo "== Import"
editor_step import --import

echo "== Unit and scene tests"
"$GODOT" --headless --no-header --fixed-fps 60 --script tests/runner.gd

echo "== GUT"
"$GODOT" --headless --no-header --fixed-fps 60 -s addons/gut/gut_cmdln.gd -gdir=res://tests/gut -gexit \
	-gjunit_xml_file=res://build/gut-results.xml > build/gut.log 2>&1 \
	|| { cat build/gut.log; exit 1; }
grep -E '^(Tests|Passing Tests) ' build/gut.log

echo "== Export Linux"
editor_step export-linux --export-release "Linux" build/linux/g14-testing.x86_64

echo "== Smoke test of the exported game"
./build/linux/g14-testing.x86_64 --headless --no-header -- --smoke-test

echo "== All good"
```

`set -euo pipefail` makes the script stop at the first failing command, so CI fails when any step fails. The editor steps (import and export) write their output to log files in `build/` that are printed only on failure, and they tolerate the 4.8.0 shutdown crash described in section 5, but only when the log shows that exact crash; a real export error still fails the build. The smoke test runs the exported game, which proves the export is usable whatever the exit code said. The project needs an export preset for it; it excludes the tests and the test frameworks from the game:

```ini
; file: testing/export_presets.cfg
[preset.0]

name="Linux"
platform="Linux"
runnable=true
export_filter="all_resources"
include_filter=""
exclude_filter="tests/*, addons/gut/*, addons/gdUnit4/*, reports/*"
export_path="build/linux/g14-testing.x86_64"

[preset.0.options]

binary_format/embed_pck=true
binary_format/architecture="x86_64"
```

(`build/` and `reports/` have `.gdignore` files since section 27.)

Run it locally, exactly as CI would:

```console
$ cd testing
$ GODOT=$(command -v godot) bash ci/run_ci.sh
== Godot 4.8.stable.official.6b1d9928d
== Import
== Unit and scene tests
tests/unit/test_inventory.gd
  PASS test_add_returns_the_new_count
  PASS test_stacks_are_capped
  PASS test_remove_more_than_owned_fails
  PASS test_item_added_signal
tests/scene/test_player.gd
  PASS test_moves_right_while_action_is_held
  PASS test_d_key_moves_right
  PASS test_stops_at_a_wall
7 passed, 0 failed
== GUT
Tests                 4
Passing Tests         4
== Export Linux
== Smoke test of the exported game
G14 Testing 2.3.0 started (release build)
smoke test passed
== All good
```

### GitHub Actions

The workflow downloads Godot 4.8 and its templates (cached between runs), then calls the same script. It was **not run** here (it needs GitHub's runners), but every command in it was run locally above or in section 2.

```yaml
# file: testing/.github/workflows/ci.yml
name: CI

on:
  push:
  pull_request:

env:
  GODOT_VERSION: "4.8"

jobs:
  test-and-export:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v5

      - name: Cache Godot and export templates
        id: cache-godot
        uses: actions/cache@v4
        with:
          path: |
            ~/godot
            ~/.local/share/godot/export_templates
          key: godot-${{ env.GODOT_VERSION }}-stable

      - name: Download Godot and export templates
        if: steps.cache-godot.outputs.cache-hit != 'true'
        run: |
          base=https://github.com/godotengine/godot/releases/download/${GODOT_VERSION}-stable
          mkdir -p ~/godot ~/.local/share/godot/export_templates
          curl -sSL -o godot.zip "$base/Godot_v${GODOT_VERSION}-stable_linux.x86_64.zip"
          unzip -q godot.zip -d ~/godot
          mv ~/godot/Godot_v${GODOT_VERSION}-stable_linux.x86_64 ~/godot/godot
          curl -sSL -o templates.tpz "$base/Godot_v${GODOT_VERSION}-stable_export_templates.tpz"
          unzip -q templates.tpz -d /tmp/templates
          mv /tmp/templates/templates ~/.local/share/godot/export_templates/${GODOT_VERSION}.stable

      - name: Import, test, export
        run: bash ci/run_ci.sh
        env:
          GODOT: /home/runner/godot/godot

      - name: Upload test results
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-results
          path: build/gut-results.xml

      - name: Upload Linux build
        uses: actions/upload-artifact@v4
        with:
          name: g14-testing-linux
          path: build/linux/
```

Remarks:

- The download URLs follow the pattern of the official releases on GitHub (`…/releases/download/4.8-stable/Godot_v4.8-stable_linux.x86_64.zip` and `…_export_templates.tpz`); both were checked to exist. The templates file is about 1 GB; caching it is what keeps CI fast.
- A `.tpz` is a ZIP with a `templates/` folder, which is moved to `~/.local/share/godot/export_templates/4.8.stable/`.
- For golden-image tests, wrap the command in `xvfb-run -a` (install `xvfb` and Mesa with `apt-get`); the Compatibility renderer on Mesa's software rasterizer is the most reproducible choice on CI machines.
- Secrets (Android keystore, encryption key) go into the repository's **Actions secrets** and reach Godot as the environment variables of sections 10 and 15.
- Community actions and Docker images wrap these steps (for example `chickensoft-games/setup-godot`, or the `barichello/godot-ci` images); pin their versions if you use them. Check for newer major versions of the `actions/*` steps when you copy this file.
- For Android in CI, install a JDK (`actions/setup-java`) and the SDK (or let the 4.8 editor's SDK manager do it), write the editor settings file or use a self-contained editor as in section 15.

### GitLab CI

```yaml
# file: testing/.gitlab-ci.yml
stages:
  - test

variables:
  GODOT_VERSION: "4.8"

test-and-export:
  stage: test
  image: ubuntu:24.04
  cache:
    key: godot-$GODOT_VERSION
    paths:
      - .godot-cache/
  before_script:
    - apt-get update -qq && apt-get install -y -qq curl unzip ca-certificates libfontconfig1 > /dev/null
    - |
      base=https://github.com/godotengine/godot/releases/download/${GODOT_VERSION}-stable
      mkdir -p .godot-cache
      if [ ! -f .godot-cache/godot ]; then
        curl -sSL -o godot.zip "$base/Godot_v${GODOT_VERSION}-stable_linux.x86_64.zip"
        unzip -q godot.zip -d .godot-cache
        mv .godot-cache/Godot_v${GODOT_VERSION}-stable_linux.x86_64 .godot-cache/godot
        curl -sSL -o templates.tpz "$base/Godot_v${GODOT_VERSION}-stable_export_templates.tpz"
        unzip -q templates.tpz -d .godot-cache
      fi
      mkdir -p ~/.local/share/godot/export_templates
      ln -sfn "$PWD/.godot-cache/templates" ~/.local/share/godot/export_templates/${GODOT_VERSION}.stable
  script:
    - GODOT=$PWD/.godot-cache/godot bash ci/run_ci.sh
  artifacts:
    when: always
    paths:
      - build/linux/
    reports:
      junit: build/gut-results.xml
```

Also **not run** here (it needs a GitLab runner). GitLab caches only paths inside the project, hence the `.godot-cache/` folder and the symbolic link for the templates; add `.godot-cache/` to `.gitignore`, and put a `.gdignore` in it, so Godot does not scan the 1 GB of templates. `reports: junit:` makes GitLab show test results in merge requests.

## 33. Shipping checklist

Before you upload a build:

- [ ] **Version**: set `application/config/version` (for example `1.4.2`). Android uses it as `versionName` when the preset's `version/name` is empty (section 15), but `version/code` must be an integer that **grows with every upload**. Windows has its own `application/file_version` and `product_version` (four numbers). Show the version in the game (main menu, crash reports, log) by reading the setting; tag the commit in version control.
- [ ] **Release build**, exported from a clean checkout by CI, not from your editor with local changes.
- [ ] **Icons**: `application/config/icon` (used for the window and as the default everywhere), `windows_native_icon` (`.ico`), `macos_native_icon` (`.icns`), Android adaptive icons (`launcher_icons/*`: foreground, background, monochrome, 432×432), iOS and web icons in their presets.
- [ ] **Boot splash**: `application/boot_splash/image`, `bg_color`, `stretch_mode` (default 1, "keep aspect"; replaced the old `fullsize` in 4.4), `use_filter`, `show_image`, and `minimum_display_time` (ms). The Godot logo splash is optional: set your own image, or `show_image=false` for just a background color.
- [ ] **Name**: `application/config/name` (window title, `user://` folder name; changing it later moves the save folder unless you set `application/config/custom_user_dir_name`).
- [ ] **Exclusions**: tests, test frameworks, tools, raw art, `.gdignore`'d folders; check the ZIP listing (section 6).
- [ ] **Settings for players**: `display/window/*` defaults, a working fullscreen toggle (new in 4.8, Alt+Enter is a built-in shortcut: action `ui_toggle_fullscreen`, disable with `display/window/size/enable_toggle_fullscreen_shortcut`), vsync, a quality menu.
- [ ] **Logs and crash message**: file logging on, `debug/settings/crash_handler/message` with your support address.
- [ ] **Performance** on the weakest target machine, with a release build (sections 22–26).
- [ ] **Signing**: Android release key (backed up!), Windows code signing, macOS signing and notarization.
- [ ] **Legal**: Godot's MIT license text and third-party notices (`Engine.get_license_text()`, `Engine.get_copyright_info()`, the **Help → About → Third-party Licenses** list) in your credits or a license file.

### Recording trailers with `--write-movie`

**Movie Maker mode** renders the game to a video file frame by frame, at a fixed frame rate, no matter how long each frame takes to render: the result is perfectly smooth even on a slow machine or with every quality setting at maximum. Use it for trailers and for reproducible captures of bugs. The output format follows the extension: `.avi` (MJPEG, with audio), `.png` (a numbered image sequence plus a `.wav` for audio), or `.ogv` (Ogg Theora, new in 4.5). The editor has a **Movie Maker** toggle next to the play buttons; on the command line:

```console
$ mkdir -p movie
$ godot --no-header --path gpu --resolution 320x180 --write-movie ../movie/frame.png --quit-after 10 -- multimesh
<any>
<any>
...
$ ls movie
frame.wav
frame00000000.png
frame00000001.png
frame00000002.png
frame00000003.png
frame00000004.png
frame00000005.png
```

The scene quits itself after five frames, so the movie has six images, plus the audio track (silent here). `--write-movie` implies `--fixed-fps` (default 60, or `editor/movie_writer/fps`), so game time advances exactly one frame per image; the `movie` feature tag is set, so your code can hide debug overlays or enable higher quality while recording. Convert an image sequence to video with `ffmpeg -framerate 60 -i frame%08d.png -i frame.wav trailer.mp4`.

## 34. Legacy you will still see

Older tutorials, forum answers and projects use names and workflows that changed:

| You may see | In Godot 4.8 | Notes |
|---|---|---|
| `--export "Preset" path` (Godot 3) | `--export-release "Preset" path` | Godot 3 also had `--export-debug`; `--no-window` became `--headless` |
| `--export-pack` producing only `.pck` | `.pck` or `.zip` by extension | ZIP packs have been supported for a long time; patches came in 4.4 |
| `HTML5` platform name | `Web` | Renamed in 4.0; templates are `web_*.zip` |
| Web export always needing COOP/COEP headers | Thread support off by default (4.3+) | Only threaded builds need cross-origin isolation |
| `rcedit` for Windows icons | Built in (`application/modify_resources`) | No external tool needed |
| `custom_template/*` paths to `.zip` for Web in old guides | Same option, current template names | `web_nothreads_*`, `web_dlink_*` variants exist |
| `script_encryption_key` in `export_presets.cfg` | `.godot/export_credentials.cfg` or `GODOT_SCRIPT_ENCRYPTION_KEY` | Secrets left the preset file in 4.x |
| GDScript exported as text, or "compiled" `.gdc` bytecode (Godot 3) | Binary tokens (`script_export_mode`), compressed by default | Godot 4.0–4.2 exported text; binary tokens returned in 4.3 |
| `application/boot_splash/fullsize` | `application/boot_splash/stretch_mode` (4.4) | |
| `print_stack()`, `get_stack()` for backtraces | Still exist; `Engine.capture_script_backtraces()` and `ScriptBacktrace` (4.5) | Error output includes the GDScript backtrace since 4.5 |
| Custom crash/error capture by parsing `godot.log` | `Logger` and `OS.add_logger()` (4.5) | |
| `Performance.add_custom_monitor(id, callable, args)` without a type | Optional `type` argument (4.5) | |
| Old Android "custom build" in `res://android/build` with the app module at the root | 4.8 layout with `dataLib`, `fusedDepsLib`, `assetPackInstallTime` modules | Reinstall the build template after upgrading |
| Godot 3 `OS.get_ticks_msec()` | `Time.get_ticks_msec()` / `Time.get_ticks_usec()` | |
| GUT 7 (`extends "res://addons/gut/test.gd"`) | GUT 9 (`extends GutTest`) | |
| gdUnit4 under `MikeSchulze/gdUnit4` | `godot-gdunit-labs/gdUnit4` | The old URL redirects |

## 35. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Headless editor crash at shutdown in 4.8.0 | `ERROR: Parameter "singleton" is null. at: is_cmdline_mode`, `Aborted (core dumped)`, exit code 134 after an otherwise good import/export | Check the output files instead of the exit status; in CI accept 134 only with that message (section 32) |
| Export templates of another version | "No export template found at the expected path" | Install the templates that match the editor exactly (`4.8.stable`) |
| Output directory does not exist | `Prepare Template: The given export path doesn't exist.` | `mkdir -p` the folder first |
| Wrong preset name on the command line | `Invalid export preset name` with the list of presets | Use the `name` from `export_presets.cfg`, quoted |
| Empty `[preset.N.options]` section | `Cannot get keys from nonexistent section "preset.0.options"` | Put at least one option in it |
| Missing `include_filter`/`exclude_filter` keys | `Couldn't find the given section … key "include_filter"` | Write them, even empty |
| Build output inside the project without `.gdignore` | Exported icons/PNGs imported and shipped inside the next export | `.gdignore` in `build/`, or export outside the project |
| Non-resource file (`.txt`, `.csv` read by your code, `.db`) missing in the export | Works in the editor, `FileAccess.open()` fails in the game | Add it to `include_filter` |
| Opening an imported asset with `FileAccess` | Works in the editor, fails in the export (the source file is not exported) | Use `load()`; or include the source explicitly |
| `ProjectSettings.get_setting()` for a setting with feature overrides | Always returns the base value | `get_setting_with_override()` |
| `--main-pack` or `--path` with an exported game | `this Godot binary was compiled without support for path overrides` | Use the editor binary to run packs; templates refuse it by design |
| Loading a patch or mod after the scene was loaded | Changes to already-loaded scenes or scripts do not appear | Load packs in the first autoload's `_init()` |
| Hand-written scenes without `unique_id`s | Patches contain unchanged scenes | Save scenes from the editor |
| Encrypted PCK with the official templates | `The MD5 sum of the decrypted file does not match…`, `Can't open encrypted pack directory` | Build a custom template with `SCRIPT_AES256_ENCRYPTION_KEY` |
| Android preset without ETC2/ASTC import | "ETC2/ASTC texture compression is required for Android export" | Enable `rendering/textures/vram_compression/import_etc2_astc` |
| Android Gradle build with a JRE or a too new JDK | `does not provide the required capabilities: [JAVA_COMPILER]` | Point `export/android/java_sdk_path` to a full JDK supported by the template's Gradle (17 or 21) |
| Runnable Android preset on a machine without adb | `cannot connect to daemon at tcp:5037` in every export | Make the preset non-runnable on build machines |
| Lost Android release keystore | Cannot publish updates | Back it up; use Play App Signing |
| Threaded web export on a server without COOP/COEP | Black screen, `SharedArrayBuffer is not defined` in the browser console | Send the headers, enable the PWA header workaround, or export without threads |
| Web export opened from `file://` | Nothing loads | Serve it over HTTP |
| `assert()` with side effects | Works in debug, behavior changes in release | Never put needed code inside `assert()` |
| `-d` in CI | The job hangs at a `debug>` prompt after a script error | Do not use `-d` in CI, or set a dummy `--remote-debug` and a timeout |
| `EngineDebugger.send_message()` without a debugger | `Can't send message. No active debugger`, code waits forever for a reply | Check `EngineDebugger.is_active()` |
| Logger that prints | Infinite recursion | Never call `print`/`push_error` from a `Logger` |
| Optimizing without measuring | Hours spent, no gain | Profile first (section 22) |
| Benchmarks that print raw times | Results change every run | Best-of-N timing; compare ratios against a threshold |
| Hundreds of nodes with `_process` | High "Process Time" in the profiler | One manager node, servers, `MultiMesh` |
| Freeing children from the front | Quadratic time on big lists | Free from the back, `queue_free()`, or free the parent |
| Many `StandardMaterial3D` feature combinations | Stutter when new objects appear | Fewer combinations, shader baker, warm up in loading screens |
| `remove_child()` without `free()` | Growing `OBJECT_ORPHAN_NODE_COUNT`, "ObjectDB instances were leaked at exit" | `queue_free()`; pools must free their nodes at the end |
| `RefCounted` cycles | Object count grows while playing | `WeakRef` for back-references, or break the cycle |
| A `SceneTree` test runner that adds nodes in `_initialize()` | `Parameter "data.tree" is null` in the first scene test | `await process_frame` before running tests |
| Scene tests without `--fixed-fps` | Positions differ between runs and machines | `--fixed-fps 60`, and assert with a tolerance |
| Off-by-one frame in scene tests | 59 steps instead of 60 | `physics_frame` is emitted before `_physics_process`; wait one more frame |
| `parse_input_event()` timing | Input applied one frame later, results vary | `Input.flush_buffered_events()` after injecting |
| `class_name` scripts in a never-imported project | `Identifier "X" not declared in the current scope` in `--script` runs | Run `godot --headless --import` first (always in CI) |
| Test frameworks shipped in the game | Larger export, test code in players' hands | `exclude_filter="addons/gut/*, addons/gdUnit4/*, tests/*"` |
| gdUnit4 headless without `--ignoreHeadlessMode` | It refuses to run | Add the flag, or run with a virtual display |

## 36. Cheat sheet

```bash
# Export
godot --headless --import                                   # import once (CI)
godot --headless --quiet --export-release "Linux" build/linux/game.x86_64
godot --headless --quiet --export-debug   "Windows" build/win/game.exe
godot --headless --quiet --export-pack    "DLC" build/dlc.pck      # or .zip
godot --headless --quiet --export-patch   "Linux" build/patch.pck --patches build/base.pck
godot --headless --install-android-build-template --export-release "Android AAR" build/game.aar
GODOT_SCRIPT_ENCRYPTION_KEY=<64 hex> godot --headless --export-release ...
GODOT_ANDROID_KEYSTORE_RELEASE_PATH=... _USER=... _PASSWORD=... godot ...
unzip -Z1 build/content.zip | sort                          # what is in a pack
godot --main-pack build/content.zip                         # run a pack with the editor binary
python3 -m http.server 8000 --directory build/web           # serve a no-threads web build

# Debug
godot -d -b res://main.gd:12                                # stdout debugger with a breakpoint
godot --remote-debug tcp://127.0.0.1:6007                   # attach to an editor
godot -e --debug-server tcp://127.0.0.1:6007                # editor with a chosen debug port
godot --debug-collisions --debug-paths --debug-navigation
godot --verbose                                             # leaks listed at exit
godot --log-file /tmp/game.log
godot --disable-crash-handler

# Performance
godot --print-fps --max-fps 60 --disable-vsync
godot --frame-delay 20                                      # simulate a slow CPU
godot --gpu-profile

# Tests
godot --headless --fixed-fps 60 --script tests/runner.gd    # exit code 0 / 1
godot --headless -s addons/gut/gut_cmdln.gd -gdir=res://tests/gut -gexit -gjunit_xml_file=res://build/gut.xml
GODOT_BIN=$(command -v godot) addons/gdUnit4/runtest.sh --headless --add res://tests/gdunit --ignoreHeadlessMode
godot --write-movie out.avi --quit-after 600                # trailer, fixed 60 FPS
```

```gdscript
# Feature tags and settings
OS.has_feature("demo")                      # custom tag from the preset
OS.is_debug_build()                         # editor or debug template
ProjectSettings.get_setting_with_override("game/max_level")   # honors "game/max_level.demo"

# Packs
ProjectSettings.load_resource_pack("user://mods/hat.pck", false)   # add only, no replace

# Logging
push_error("x"); push_warning("x"); printerr("x"); print_rich("[b]x[/b]")
OS.add_logger(MyLogger.new())               # class MyLogger extends Logger: _log_error / _log_message
Engine.capture_script_backtraces()          # Array[ScriptBacktrace]
OS.crash("unrecoverable state")

# Debugger channel
if EngineDebugger.is_active():
	EngineDebugger.register_message_capture("my", func(msg: String, data: Array) -> bool: return true)
	EngineDebugger.send_message("my:event", [42])

# Measuring
var t := Time.get_ticks_usec()
Performance.get_monitor(Performance.RENDER_TOTAL_DRAW_CALLS_IN_FRAME)
Performance.add_custom_monitor("game/enemies", func() -> int: return enemies.size())
Node.print_orphan_nodes()

# Tests
await get_tree().physics_frame              # emitted BEFORE _physics_process
Input.action_press(&"jump"); Input.parse_input_event(ev); Input.flush_buffered_events()
get_tree().quit(exit_code)
```

`export_presets.cfg` skeleton:

```ini
[preset.0]
name="Linux"
platform="Linux"                 ; Linux, "Windows Desktop", macOS, Web, Android, iOS, visionOS
runnable=true
dedicated_server=false
custom_features="demo,steam"
export_filter="all_resources"    ; scenes, resources, exclude, customized
include_filter="data/*.txt"      ; non-resource files to add
exclude_filter="tests/*, addons/gut/*"
export_path="build/linux/game.x86_64"
script_export_mode=2             ; 0 text, 1 tokens, 2 compressed tokens
encrypt_pck=false
patches=PackedStringArray()

[preset.0.options]
binary_format/embed_pck=false
binary_format/architecture="x86_64"
```

## 37. Official references

- Exporting projects: https://docs.godotengine.org/en/stable/tutorials/export/exporting_projects.html
- Export templates and the command line: https://docs.godotengine.org/en/stable/tutorials/editor/command_line_tutorial.html
- Exporting packs, patches and mods: https://docs.godotengine.org/en/stable/tutorials/export/exporting_pcks.html
- Feature tags: https://docs.godotengine.org/en/stable/tutorials/export/feature_tags.html
- Exporting for dedicated servers: https://docs.godotengine.org/en/stable/tutorials/export/exporting_for_dedicated_servers.html
- Exporting for Windows / Linux / macOS / Web / Android / iOS: https://docs.godotengine.org/en/stable/tutorials/export/index.html
- Android: gradle builds and the Android library (AAR): https://docs.godotengine.org/en/stable/tutorials/platform/android/index.html
- Compiling with PCK encryption key: https://docs.godotengine.org/en/stable/contributing/development/compiling/compiling_with_script_encryption_key.html
- Optimizing a build for size: https://docs.godotengine.org/en/stable/contributing/development/compiling/optimizing_for_size.html
- Running code in the editor / self-contained mode: https://docs.godotengine.org/en/stable/tutorials/io/data_paths.html#self-contained-mode
- Debugger panel: https://docs.godotengine.org/en/stable/tutorials/scripting/debug/debugger_panel.html
- Overview of debugging tools: https://docs.godotengine.org/en/stable/tutorials/scripting/debug/overview_of_debugging_tools.html
- Logging (custom loggers, log files): https://docs.godotengine.org/en/stable/tutorials/scripting/logging.html
- Performance: https://docs.godotengine.org/en/stable/tutorials/performance/index.html
- The profiler: https://docs.godotengine.org/en/stable/tutorials/scripting/debug/the_profiler.html
- Using servers: https://docs.godotengine.org/en/stable/tutorials/performance/using_servers.html
- Reducing stutter from shader compilation: https://docs.godotengine.org/en/stable/tutorials/performance/pipeline_compilations.html
- Creating movies (Movie Maker): https://docs.godotengine.org/en/stable/tutorials/animation/creating_movies.html
- Class reference: `EditorExportPreset`, `EditorExportPlatform*`, `EngineDebugger`, `EditorDebuggerPlugin`, `Logger`, `ScriptBacktrace`, `Performance`, `ProjectSettings`, `OS`, `Time`: https://docs.godotengine.org/en/stable/classes/
- Godot 4.8 release notes: https://godotengine.org/releases/4.8/
- GUT: https://github.com/bitwes/Gut and https://gut.readthedocs.io/
- gdUnit4: https://github.com/godot-gdunit-labs/gdUnit4 and its documentation linked from the repository
