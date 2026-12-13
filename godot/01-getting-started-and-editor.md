# Getting started and the editor

This guide is where the Godot series starts. It explains what a game engine is and what Godot in particular is, where it comes from, its license and its design ideas, and how it compares with Unity, Unreal and other engines. Then it gets practical: installing Godot (standard and .NET builds, export templates, portable "self-contained" installs), the Project Manager, a detailed tour of the 4.8 editor, the files a project is made of (`project.godot`, `res://`, `user://`, `.godot/`, `.import` and `.uid` files), project settings and how to read and override them from code, the three renderers, and the command line. It ends with a complete small 2D game, **Spark Runner**, built step by step from text files and tested by an automated bot, plus the basics of version control for Godot projects.

The architecture behind nodes and scenes (life cycle, signals, the scene tree) is in [Nodes, scenes and the scene tree](02-nodes-scenes-and-scene-tree.md). The GDScript language itself is in [GDScript](03-gdscript.md). Resources, the `.tres`/`.tscn` formats in depth and the import system are in [Resources, data and saving](04-resources-data-and-saving.md). Exporting is in [Export, debugging, performance and testing](14-export-debugging-performance-and-testing.md). This guide touches all of those topics only as far as a beginner needs them, and links on.

> **Every example was run.** Every file whose first line is a file marker (`# file:` for GDScript and shell scripts, `; file:` for `project.godot`, `.tscn`, `.cfg` files) was written to disk exactly as shown, and every `console` block shows the real commands and their real output, produced with **Godot 4.8-stable** (`4.8.stable.official.6b1d9928d`) on x86-64 Linux. Most examples run with `--headless`, so they print text instead of opening a window. The examples that render pictures ran on a virtual X display. In outputs, `<any>` marks text that changes from machine to machine (paths, GPU names, timings), and a line `...` stands for lines left out. Editor workflows that need a mouse are described in prose with exact menu paths; the screenshots in this guide were taken of the real 4.8 editor.

Versions (December 2026): Godot 4.8-stable (released 10 December 2026), standard and .NET builds; the .NET build needs the .NET 10 SDK. Previous release: 4.7.2 (August 2026).

## Table of Contents

1. [What Godot is](#1-what-godot-is)
2. [Installing Godot](#2-installing-godot)
3. [The Project Manager](#3-the-project-manager)
4. [A tour of the editor](#4-a-tour-of-the-editor)
5. [Project structure and the files Godot writes](#5-project-structure-and-the-files-godot-writes)
6. [Project settings](#6-project-settings)
7. [Renderers and rendering drivers](#7-renderers-and-rendering-drivers)
8. [The command line](#8-the-command-line)
9. [Your first game: Spark Runner](#9-your-first-game-spark-runner)
10. [Version control and teamwork](#10-version-control-and-teamwork)
11. [Where things are: a map of the series](#11-where-things-are-a-map-of-the-series)
12. [Common pitfalls](#12-common-pitfalls)
13. [Cheat sheet](#13-cheat-sheet)
14. [Official references](#14-official-references)

---

## 1. What Godot is

### What a game engine does

A game is a program that runs a loop, many times per second: read input, update the state of the world (movement, physics, rules, AI), draw the world, play sound, repeat. Writing that loop is easy. Everything around it is not: loading images, models and sounds in many formats; drawing thousands of objects fast on very different GPUs; collision detection; text rendering in every language; user interface widgets; animation; networking; saving; and building the result for Windows, macOS, Linux, Android, iOS and the web.

A **game engine** is a reusable package of all that machinery, plus (usually) an **editor**: a visual tool where you place objects, tune their properties, write scripts and press *Play*. You write only what is specific to your game: the rules, the content, the feel. The engine decides *how* things are drawn and simulated; you decide *what* exists and how it behaves.

### Godot in one paragraph

**Godot** is a free and open-source, general-purpose 2D and 3D game engine with an integrated editor. It runs on Windows, macOS, Linux and *BSD (the editor also runs on Android, on XR headsets and in a web browser), and it exports games to desktop, mobile, the web and XR devices; console ports are available through third-party companies. You build games from **nodes** organized in **scenes**, and you script them in **GDScript** (a Python-like language made for the engine), **C#** (the .NET build), or native code through **GDExtension** (C++, Rust and other languages). The whole editor is a single executable of about 140 MB that needs no installation.

### A short history

| Year | Event |
|---|---|
| 2001–2014 | Juan Linietsky and Ariel Manzur develop the engine in-house in Argentina and use it for commercial projects. |
| Feb 2014 | Godot is published on GitHub under the **MIT license**. |
| Dec 2014 | Godot 1.0. |
| 2016 | Godot 2.0 (scene inheritance, a better editor). |
| Jan 2018 | Godot 3.0: physically based 3D renderer, C# support, GDNative. The 3.x branch is maintained for years (3.6 in 2024). |
| Mar 2023 | **Godot 4.0**: a new Vulkan-based renderer, GDScript 2.0 (static typing, lambdas, `await`), GDExtension, new physics and text systems. Not compatible with 3.x projects without conversion. |
| 2023–2025 | 4.1 (Jul 2023), 4.2 (Nov 2023), 4.3 (Aug 2024), 4.4 (Mar 2025: `.uid` files, the game embedded in the editor, Jolt physics built in, typed dictionaries), 4.5 (Sep 2025: Project Upgrade Tool, abstract classes, stencil buffer). |
| 2026 | 4.6 (Jan 2026: Jolt and Direct3D 12 become the defaults for new projects, LibGodot), 4.7 (Jun 2026: the new Asset Store replaces the Asset Library, HDR output, gyro input), **4.8 (10 Dec 2026)**. |

The project is developed by hundreds of contributors (about 400 for 4.8) and is funded by donations through the **Godot Foundation**, a non-profit created in 2022; before that the project was a member of the Software Freedom Conservancy. A new minor 4.x version comes out roughly every four to six months, with patch releases (4.7.1, 4.7.2…) in between. Minor versions are mostly compatible; each has a migration page listing the few breaking changes ([guide 15](15-whats-new-in-4.8-and-migrating.md) covers 4.8's).

### The license: MIT

Godot is licensed under the **MIT license**, one of the most permissive open-source licenses:

- You can use it for any purpose, including commercial games, for free. There are no royalties, no revenue thresholds, no seat licenses and no mandatory splash screen.
- Your game belongs to you. The license does not apply to your game's code or content.
- The one obligation: games you distribute must include Godot's copyright and license notice (and those of the third-party libraries Godot contains) somewhere the user can see it, for example a credits screen or a text file shipped with the game.

The engine carries that legal text itself, so you can show it from code. This standalone script prints the version information, the first lines of the license and the number of bundled third-party components:

```gdscript
# file: about/about.gd
extends SceneTree
## Prints what this Godot build is and the license text it must ship with.


func _initialize() -> void:
	var info: Dictionary = Engine.get_version_info()
	print("Version: ", info.string, "  (hex 0x%06x)" % info.hex)
	print("Major/minor/patch: %d.%d.%d, status '%s', build '%s'" % [
			info.major, info.minor, info.patch, info.status, info.build])
	var license: PackedStringArray = Engine.get_license_text().split("\n")
	for i: int in 4:
		print("| ", license[i])
	print("Third-party components: ", Engine.get_copyright_info().size())
	print("Licenses used by them: ", Engine.get_license_info().size())
	quit()
```

```console
$ godot --version
4.8.stable.official.6b1d9928d
$ godot --headless --no-header --script about/about.gd
Version: 4.8-stable (official)  (hex 0x040800)
Major/minor/patch: 4.8.0, status 'stable', build 'official'
| Copyright (c) 2014-present Godot Engine contributors (see AUTHORS.md).
| Copyright (c) 2007-2014 Juan Linietsky, Ariel Manzur.
|
| Permission is hereby granted, free of charge, to any person obtaining a copy
Third-party components: 104
Licenses used by them: 19
```

`extends SceneTree` with `--script` is the way to run a script without a scene, like a small command-line program; [section 8](#8-the-command-line) explains it. A credits screen typically shows `Engine.get_license_text()` and the entries of `Engine.get_copyright_info()`.

### The design philosophy

A few ideas run through the whole engine. Knowing them early makes the rest of Godot predictable.

**Everything is a node.** A **node** is the basic building block: a sprite, a camera, a timer, a button, a sound player, a physics body, a light. Each node type does one thing and has properties you edit in the Inspector. Nodes form a **tree**: every node has one parent and any number of children. A child moves with its parent, is drawn after it and is freed with it.

**Everything is a scene.** A **scene** is a tree of nodes saved to a file (`.tscn`). There is no separate concept for "level", "prefab", "actor" or "widget": a player, a bullet, a health bar, a menu and a whole level are all scenes. A scene can be **instanced** (placed as a node) inside another scene any number of times, and can **inherit** from another scene. A running game is itself one big tree, the **scene tree**, made of instanced scenes. [Guide 02](02-nodes-scenes-and-scene-tree.md) is about this model.

**Composition over inheritance.** You build behavior by combining nodes (a `CharacterBody2D` with a `Sprite2D`, a `CollisionShape2D` and an `AnimationPlayer` as children) rather than by deep class hierarchies. A script *extends* one node type and adds behavior to that one node.

**Signals for loose coupling.** A node announces events with **signals** (`pressed`, `body_entered`, `timeout`, or your own `died`); other nodes connect to them. The emitter does not need to know who listens.

**Resources are data.** Textures, sounds, meshes, materials, fonts, animations and your own data classes are **resources**: reference-counted objects that can be saved to files and shared by many nodes.

**Servers under the nodes.** Nodes are a convenient front end. Underneath, low-level **servers** (`RenderingServer`, `PhysicsServer2D/3D`, `AudioServer`, `NavigationServer2D/3D`, `DisplayServer`) do the real work. You can talk to the servers directly when you need thousands of objects without the cost of thousands of nodes.

**The editor is a Godot game.** The editor is built with the engine's own UI nodes. That is why the editor and your game behave the same on every platform, why plugins can extend the editor with the same nodes you use in games, and why `@tool` scripts can run inside it.

**Text formats and small size.** Scenes, resources and the project file are human-readable text by default, which works well with Git. The editor is one executable with no installer, no account and no launcher.

### How Godot compares with other engines

All of these engines can make successful games; the right one depends on the project and the team. The table describes the general situation in late 2026; check each vendor's current terms yourself.

| | **Godot 4.8** | **Unity 6** | **Unreal Engine 5** | **GameMaker** | **Defold** | **Bevy** |
|---|---|---|---|---|---|---|
| License and cost | MIT, free, open source | proprietary; free tier and paid plans | source available; royalty on revenue above a threshold | proprietary; free for non-commercial use, paid for commercial | free, source available (Defold license) | MIT/Apache-2.0, free, open source |
| Languages | GDScript, C#, C++/Rust via GDExtension | C# | C++, Blueprints (visual) | GML | Lua | Rust |
| Editor | integrated, ~140 MB, starts in seconds | integrated, large install via Hub | integrated, very large install | integrated | integrated, small | no official editor (code-first) |
| 2D | dedicated 2D engine (pixel coordinates, own renderer path) | 2D on top of the 3D engine | limited (Paper2D) | 2D only, excellent | 2D first, 3D possible | 2D and 3D |
| 3D | good, three renderers; not the high end of AAA | strong, wide range | AAA, state of the art | minimal | basic | growing |
| Platforms | desktop, Android, iOS, web, XR; consoles through third parties | all, including consoles | all, including consoles | desktop, mobile, web, consoles | desktop, mobile, web, consoles | desktop, web, mobile (less mature) |
| Scene model | tree of nodes; scenes nest and inherit | GameObjects with components; prefabs | Actors with components; levels; Blueprints | rooms and objects | collections and game objects | ECS (entities, components, systems) |

Where Godot is strong: 2D games of every kind, small and medium 3D games, fast iteration, tools and applications (the editor itself proves the UI system), teams that want to own and modify their engine, education, web exports (with the Compatibility renderer), and anyone who wants no licensing surprises. Where to think twice: games that need cutting-edge AAA rendering, very large open worlds without custom work, or console releases without a porting partner.

#### Translating concepts from Unity and Unreal

| Unity | Unreal | Godot |
|---|---|---|
| Scene | Level / Map | scene (`.tscn`) used as the main scene |
| GameObject | Actor | `Node` (usually `Node2D`/`Node3D`) |
| Component | Component | a child node, or the script on a node |
| Prefab | Blueprint class | a scene, instanced with `PackedScene.instantiate()` |
| Prefab variant | Blueprint subclass | inherited scene |
| MonoBehaviour script | Actor C++ class / Blueprint graph | a script attached to a node (`extends Node2D`) |
| `Awake` / `Start` | constructor / `BeginPlay` | `_init` / `_ready` |
| `Update` / `FixedUpdate` | `Tick` | `_process(delta)` / `_physics_process(delta)` |
| Coroutines | Latent actions / timers | `await` on signals, `Timer`, `SceneTree.create_timer()` |
| C# events / UnityEvent | Delegates / event dispatchers | signals |
| ScriptableObject | Data Asset | custom `Resource` (`.tres`) |
| Tags | Tags | groups |
| Layers | Collision channels | collision layers and masks, visibility layers |
| `Assets/` folder | `Content/` folder | the project folder, `res://` |
| `PlayerPrefs`, `persistentDataPath` | SaveGame | files in `user://` (`ConfigFile`, `FileAccess`) |
| Canvas, UGUI / UI Toolkit | UMG | `Control` nodes and themes |
| Animator | Animation Blueprint | `AnimationPlayer`, `AnimationTree` |
| Package Manager, Asset Store | Fab | Asset Store, plugins in `addons/` |

The biggest mental shift for Unity users: in Godot a script *is* a node type. You do not add many scripts to one object; you add child nodes, each with its own script if needed. For Unreal users: there is no separate Blueprint asset; a scene with a script plays that role, and GDScript plays the role of Blueprints as the fast, engine-integrated language.

### Where this series goes

[Section 11](#11-where-things-are-a-map-of-the-series) has the full map. In short: this guide gets you set up and through a first game; [02](02-nodes-scenes-and-scene-tree.md) and [03](03-gdscript.md) are the foundations every Godot developer needs; [04](04-resources-data-and-saving.md) covers data; 05–11 cover the subsystems (2D, physics, 3D, shaders, UI, animation and audio, input and AI); 12–14 cover networking, other languages, plugins, export and testing; [15](15-whats-new-in-4.8-and-migrating.md) lists everything new in 4.8.

---

## 2. Installing Godot

### Choosing a build: standard or .NET

Each release comes in two editions:

| Build | Download name (Linux example) | Scripting | Needs |
|---|---|---|---|
| **Standard** | `Godot_v4.8-stable_linux.x86_64.zip` | GDScript, GDExtension | nothing |
| **.NET** (formerly called "Mono") | `Godot_v4.8-stable_mono_linux_x86_64.zip` | C# **and** GDScript, GDExtension | the .NET 10 SDK (4.8 raised the minimum from .NET 8) |

Pick the standard build unless you want C#. The .NET build can run GDScript too, but it is bigger (about 220 MB unpacked versus 140 MB), needs the .NET SDK installed, and its games need the .NET runtime packed with the export. You can install both side by side; the projects are compatible as long as they contain no C# scripts. Platform support differs a little between the two builds (check the C# platform notes before you choose C# for a web or mobile game). [Guide 13](13-csharp-gdextension-and-editor-plugins.md) covers C#.

What you get after unzipping:

| OS | Standard build | .NET build |
|---|---|---|
| Linux | one executable `Godot_v4.8-stable_linux.x86_64` (also `arm64`, `arm32` builds) | a folder with the executable and a `GodotSharp/` folder that must stay next to it |
| Windows | `Godot_v4.8-stable_win64.exe` and `Godot_v4.8-stable_win64_console.exe` | same, plus `GodotSharp/` |
| macOS | `Godot.app` (4.8 ships separate Apple silicon and Intel downloads; the website detects the right one) | `Godot_mono.app` |

On Windows, the `_console.exe` variant is the same editor with a console window attached, so that `print()` output and errors appear in a terminal; use it for command-line work. On macOS, the first launch of a downloaded app may need *right-click → Open* (or `xattr -dr com.apple.quarantine Godot.app`) because the app is not from the App Store.

There is no installer: put the executable somewhere and run it. For the command line, make it available as `godot`. On Linux, for example:

```console
$ # skip-test (installs into your home directory)
$ mkdir -p ~/.local/bin ~/apps/godot-4.8
$ unzip Godot_v4.8-stable_linux.x86_64.zip -d ~/apps/godot-4.8
$ ln -s ~/apps/godot-4.8/Godot_v4.8-stable_linux.x86_64 ~/.local/bin/godot
$ godot --version
4.8.stable.official.6b1d9928d
```

The version string reads *version.status.build.commit*: `official` means a build made by the Godot team; custom builds say `custom_build`.

### Other ways to get Godot

| Source | Notes |
|---|---|
| **godotengine.org/download** | The official downloads. Older versions and pre-releases (dev, beta, rc) are in the download archive. |
| **GitHub releases** (`godotengine/godot-builds`) | Same files; useful for scripts and CI. |
| **Steam** | Free. Updates automatically, which can surprise you in the middle of a project; use Steam's *Betas* tab to stay on a branch. The Steam build runs in **self-contained mode** (see below), so its settings are separate from a downloaded editor. |
| **itch.io** | Free, through the itch app, also with automatic updates. |
| **Flathub** (`org.godotengine.Godot`, .NET: `org.godotengine.GodotSharp`) | Sandboxed: the editor data lives under `~/.var/app/org.godotengine.Godot/`, and launching external tools (a code editor, Blender) needs extra sandbox permissions. |
| **Package managers** | Windows: `winget install GodotEngine.GodotEngine`, Scoop (extras bucket), Chocolatey; macOS: `brew install --cask godot` (and `godot-mono`); Linux distributions package it too, sometimes a version or two behind. Check which version you get with `godot --version`. |
| **Android, Meta Quest, Pico** | The Android editor (Google Play, or the APK from the website) and the XR editor for headsets. |
| **Web editor** | `editor.godotengine.org`: runs in the browser; good for trying things, limited for real work. |
| **Build from source** | `scons` with a C++ toolchain; needed for custom engine modules, smaller custom export templates, or console ports. |

Stay on one version per project and upgrade on purpose. Keeping several editors side by side is normal (for example 4.7.2 for an old project and 4.8 for new ones); they share the editor data folder, but settings are per minor version (`editor_settings-4.7.tres`, `editor_settings-4.8.tres`).

### Export templates

The editor can only *build* games for a platform if it has the matching **export templates**: precompiled engine binaries without the editor (a debug and a release variant per platform and CPU), which the exporter combines with your project's data. They are a separate, large download (about 1 GB compressed, 2 GB installed) named `Godot_v4.8-stable_export_templates.tpz` (a zip file). The .NET build has its own templates (`..._mono_export_templates.tpz`).

Install them from the editor with **Editor → Manage Export Templates…**: *Download and Install* fetches the right version from a mirror, or *Install from File* takes a `.tpz` you downloaded. They go into the editor data folder, in a directory named after the exact version, here on Linux:

```console
$ ls ~/.local/share/godot/export_templates/
4.8.stable
$ cat ~/.local/share/godot/export_templates/4.8.stable/version.txt
4.8.stable
$ ls ~/.local/share/godot/export_templates/4.8.stable/ | grep -E 'linux|windows_release_x86_64|web_release'
linux_debug.arm32
linux_debug.arm64
linux_debug.x86_32
linux_debug.x86_64
linux_release.arm32
linux_release.arm64
linux_release.x86_32
linux_release.x86_64
web_release.zip
windows_release_x86_64.exe
windows_release_x86_64_console.exe
```

The version must match exactly: a 4.8 editor ignores 4.7.2 templates, and a 4.8.1 editor wants `4.8.1.stable`. To install by hand, unzip the `.tpz`; it contains a `templates/` folder whose contents go into `export_templates/4.8.stable/`. Export presets and the export process are in [guide 14](14-export-debugging-performance-and-testing.md).

### Where the editor keeps its data

The editor stores three kinds of per-user data, in the standard places of each OS:

| Kind | Contents | Windows | macOS | Linux |
|---|---|---|---|---|
| **Data** | export templates, the project list (`projects.cfg`), Android debug keystore, `user://` folders of projects (`app_userdata/`) | `%APPDATA%\Godot\` | `~/Library/Application Support/Godot/` | `~/.local/share/godot/` |
| **Settings** | `editor_settings-4.8.tres`, editor layouts, feature profiles, script templates, text editor themes | `%APPDATA%\Godot\` | `~/Library/Application Support/Godot/` | `~/.config/godot/` |
| **Cache** | thumbnails, documentation cache, temporary files; safe to delete while Godot is closed | `%TEMP%\Godot\` | `~/Library/Caches/Godot/` | `~/.cache/godot/` |

On Linux these follow the XDG specification, so `XDG_DATA_HOME`, `XDG_CONFIG_HOME` and `XDG_CACHE_HOME` move them. Per-*project* editor state (open scenes, folded code, the dock layout of that project) is not here but in the project's own `.godot/editor/` folder ([section 5](#5-project-structure-and-the-files-godot-writes)).

### Self-contained (portable) mode

If a file named **`_sc_`** or **`._sc_`** exists next to the editor executable, the editor runs in **self-contained mode**: all of its data, settings and cache go into an `editor_data/` folder next to the executable instead of the per-user folders above. This gives you a portable editor on a USB stick, a version that cannot touch your other installs' settings, or a reproducible editor for CI. On macOS the file goes in `Godot.app/Contents/MacOS/`. The folder must be writable.

Try it with a copy of the editor (the copy is about 140 MB; it is deleted at the end):

```console
$ mkdir -p portable && cp "$(command -v godot)" portable/godot
$ touch portable/._sc_
$ mkdir -p sc_project
$ printf 'config_version=5\n\n[application]\nconfig/name="G01 Portable"\n' > sc_project/project.godot
$ (portable/godot --headless --path sc_project --import --quiet; true) >/dev/null 2>&1
$ ls -A portable
._sc_
editor_data
godot
$ ls portable/editor_data
cache
editor_settings-4.8.tres
export_templates
feature_profiles
keystores
script_templates
temp
text_editor_themes
$ printf 'extends SceneTree\nfunc _init() -> void:\n\tprint(OS.get_user_data_dir())\n\tquit()\n' > sc_project/where.gd
$ portable/godot --headless --no-header --path sc_project --script where.gd
<any>/.local/share/godot/app_userdata/G01 Portable
```

Three things to notice. First, the self-contained editor created its own settings file and folders in `editor_data/`, instead of using `~/.config/godot` and `~/.local/share/godot`. Second, the *game's* `user://` folder is still the normal per-user location: self-contained mode is an editor feature and does not apply to running or exported games (to store data next to an exported game, build a path from `OS.get_executable_path()`). [Section 5](#5-project-structure-and-the-files-godot-writes) explains `user://`. Third, the project lives in its own folder. A self-contained editor refuses to open a project in its own folder, because its `editor_data/` would mix with the project's files:

```console
$ cp sc_project/project.godot portable/
$ portable/godot --headless --path portable --import --quiet
ERROR: You are trying to run a self-contained editor at the same location as a project. This is not allowed, since editor files will mix with project files.
   at: setup2 (main/main.cpp:3253)
WARNING: 2 ObjectDB instances were leaked at exit (run with `--verbose` for details).
     at: cleanup (core/object/object.cpp:2609)
$ rm -rf portable sc_project
```

### Checking the installation

`godot --version` proves the binary runs. To check that rendering works on your GPU, open the editor (`godot -p`) or run any project without `--headless`; the first line Godot prints names the renderer and the GPU, for example `Vulkan 1.4.312 - Forward+ - Using Device #0: NVIDIA - NVIDIA GeForce RTX 2060`. If Vulkan is unavailable, Godot falls back automatically (to Direct3D 12 on Windows, or to the OpenGL Compatibility renderer); [section 7](#7-renderers-and-rendering-drivers) explains the options. If the editor does not start at all after an upgrade, `godot -e --recovery-mode` opens a project with tool scripts, editor plugins and GDExtensions disabled.

---

## 3. The Project Manager

Start the editor without arguments (or with `godot -p`) and you get the **Project Manager**: the list of projects the editor knows, and the place to create, import and open them. The list itself is stored in `projects.cfg` in the editor data folder; projects are just folders, and nothing is copied anywhere.

### The project list

The window has two tabs at the top, **Projects** and **Asset Store**, and a **Settings** button at the top right. The Projects tab has:

- **Create**, **Import** (pick a `project.godot` or a `.zip` of a project) and **Scan** (search a folder tree for projects and add them all), a filter box and a **Sort** menu (Last Edited, Name, Path, Tags).
- The list: a star to mark favorites (they stay on top), the project icon, name, path, the Godot version it was last saved with, and the last-edited date. An arrow next to the version means the project comes from an older version.
- On the right: **Edit** (open in the editor; its drop-down has *Edit in verbose mode* and *Edit in recovery mode*), **Run** (run the main scene without the editor), **Rename**, **Duplicate**, **Manage Tags** (labels to group projects, searchable with `tag:name` in the filter), **Remove** (from the list; the files stay unless you ask), **Remove Missing**.

**Settings** opens the *Quick Settings*: editor language, editor style and color preset, display scale, network mode, update checks, and the **directory naming convention** for new project folders (default *kebab-case*, so "Hello Godot" becomes `hello-godot/`). In 4.8, hovering a setting's name shows its documentation. *Edit All Settings* opens the full Editor Settings.

**Network mode** is *Offline* in a fresh installation (as in the screenshots of this guide): the editor makes no network requests (no update checks, no Asset Store) until you switch it to *Online*. This is deliberate privacy-by-default behavior. The Asset Store tab asks you before going online.

### Creating a project

**Create** opens this dialog (the real 4.8 dialog; the path is the default project folder of the machine where the screenshot was taken):

![The Create New Project dialog of the Godot 4.8 Project Manager](images/01-project-manager-create.png)

| Field | Meaning |
|---|---|
| **Project Name** | Written to `application/config/name`. It is also the default name of the game window and of the `user://` folder, so pick something stable. |
| **Project Path** | The parent folder. With **Create Folder** on, a subfolder named after the project (with the naming convention) is created. The folder must be empty or not exist. |
| **Renderer** | **Forward+**, **Mobile** or **Compatibility**. The description on the right explains each one; [section 7](#7-renderers-and-rendering-drivers) compares them. It can be changed later (Project Settings → Rendering → Renderer), but scenes may need adjustments because the renderers support different features. The default is the editor setting `project_manager/default_renderer`. |
| **Version Control Metadata** | **Git** (default) writes a `.gitignore` and a `.gitattributes`; **None** writes neither. |

**Create** writes the project and opens it in the editor. These are the files the 4.8 Project Manager wrote for a Forward+ project named "Hello Godot", copied here verbatim (only the file-marker comment lines were added, and the logo in `icon.svg` was replaced by a smaller drawing):

```ini
; file: hello-godot/project.godot
; Engine configuration file.
; It's best edited using the editor UI and not directly,
; since the parameters that go here are not all obvious.
;
; Format:
;   [section] ; section goes between []
;   param=value ; assign values to parameters

config_version=5

[application]

config/name="Hello Godot"
config/features=PackedStringArray("4.8", "Forward Plus")
config/icon="res://icon.svg"

[display]

window/stretch/mode="canvas_items"
window/stretch/aspect="expand"

[gui]

common/auto_focus_strategy=1

[input_devices]

joypads/ignore_joypad_on_unfocused_application=true

[physics]

3d/physics_engine="Jolt Physics"

[rendering]

rendering_device/driver.windows="d3d12"
lights_and_shadows/multi_bounce_occlusion/enabled=true
```

```gitignore
# file: hello-godot/.gitignore
# Godot 4+ specific ignores
.godot/
/android/
```

```gitattributes
# file: hello-godot/.gitattributes
# Normalize EOL for all files that Git considers text files.
* text=auto eol=lf
```

```ini
# file: hello-godot/.editorconfig
root = true

[*]
charset = utf-8
```

```xml
<!-- file: hello-godot/icon.svg -->
<svg xmlns="http://www.w3.org/2000/svg" width="128" height="128"><rect width="128" height="128" rx="24" fill="#478cbf"/><circle cx="44" cy="62" r="14" fill="#fff"/><circle cx="84" cy="62" r="14" fill="#fff"/><circle cx="44" cy="64" r="6" fill="#414042"/><circle cx="84" cy="64" r="6" fill="#414042"/></svg>
```

The `project.godot` is short because the editor writes only values that differ from the engine defaults. What each line says about 4.8:

- `config/features` records the engine version and renderer the project was made with. The Project Manager compares it with its own version to warn before upgrading (see below).
- The `[display]` stretch settings make the game scale with the window ([guide 05](05-2d.md) explains stretch modes).
- `common/auto_focus_strategy=1` is the new "Balloon" automatic focus strategy for keyboard/gamepad UI navigation, which 4.8 enables for new projects ([guide 09](09-ui-and-localization.md)).
- `ignore_joypad_on_unfocused_application=true`: new 4.8 projects ignore gamepad input while the game window is not focused.
- `3d/physics_engine="Jolt Physics"`: since 4.6, new projects use Jolt for 3D physics ([guide 06](06-physics.md)).
- `driver.windows="d3d12"`: since 4.6, new projects use Direct3D 12 on Windows ([section 7](#7-renderers-and-rendering-drivers)).
- `multi_bounce_occlusion/enabled=true`: the new 4.8 multi-bounce ambient occlusion, on for new projects ([guide 07](07-3d-and-rendering.md)).

Existing projects keep their old values when you upgrade, so a project created with 4.5 and one created with 4.8 can behave differently on the same 4.8 editor. When something differs between two projects, compare their `project.godot` files first.

On first open, the editor scans the folder, imports the icon and creates the hidden `.godot/` folder. `--import` does the same from the command line and then quits:

```console
$ (godot --headless --path hello-godot --import --quiet; true) >/dev/null 2>&1
$ cd hello-godot
$ find . -type f | sort
./.editorconfig
./.gitattributes
./.gitignore
./.godot/.gdignore
./.godot/editor/filesystem_cache10
./.godot/editor/project_metadata.cfg
./.godot/global_script_class_cache.cfg
./.godot/imported/icon.svg-218a8f2b3041327d8a5756f3a245f83b.ctex
./.godot/imported/icon.svg-218a8f2b3041327d8a5756f3a245f83b.md5
./.godot/uid_cache.bin
./icon.svg
./icon.svg.import
./project.godot
```

`.godot/` is the editor's cache for this project; [section 5](#5-project-structure-and-the-files-godot-writes) explains every file in it. You do not need the Project Manager at all to make a project: any folder with a `project.godot` file is a project, and the examples in this series create theirs by hand.

### Templates and the Asset Store

The Project Manager's **Asset Store** tab lists *templates* and demo projects from the Godot Asset Store (`store.godotengine.org`): complete projects you download as a starting point. The Asset Store, introduced with Godot 4.7, replaced the older Asset Library; it needs *Online* network mode. Inside the editor, the **Asset Store** main screen lists add-ons (plugins, scripts, shaders, art) that install into the current project, usually under `res://addons/`.

The official demo projects (`godotengine/godot-demo-projects` on GitHub) are an excellent source of small, focused examples for almost every feature.

### Opening a project from an older version

When you open a project last saved by an older version, the Project Manager warns you. This is the dialog for a project last edited in 4.7:

![The upgrade warning of the 4.8 Project Manager, with the Back Up Project First and Upgrade All Project Files options](images/01-project-upgrade.png)

- **Back Up Project First** copies the project folder before opening it.
- **Upgrade All Project Files** (new in the 4.8 Project Manager) runs the **Project Upgrade Tool** while opening: it re-saves every scene and resource in the current format, so you get one big, clean "upgrade" commit instead of format changes trickling into later commits as files happen to be saved. The tool exists since 4.5 and you can run it any time from **Project → Tools → Upgrade Project Files…**.
- **See Migration Guide** opens the official page listing the breaking changes of the new version.

Use version control (or the backup option) before upgrading, upgrade on a branch, and read the migration notes; [guide 15](15-whats-new-in-4.8-and-migrating.md) has the 4.7 → 4.8 checklist. Going back is not supported: a project saved by 4.8 may not open correctly in 4.7.

Opening a **Godot 3.x** project offers a conversion to 4.x instead (also available as `godot --convert-3to4` on the command line). The converter renames APIs and properties, but a real 3 → 4 migration always needs manual work.

### Recovery mode

If a project crashes the editor while loading (a broken `@tool` script, a GDExtension built for another version, a faulty plugin), the next start offers **recovery mode**, and *Edit → Edit in recovery mode* in the Project Manager forces it (`godot -e --recovery-mode` on the command line). Recovery mode disables tool scripts, editor plugins, GDExtensions and other features that typically cause startup crashes, so you can open the project and fix the problem.

---

## 4. A tour of the editor

### The main window

This is the 4.8 editor with the main scene of this guide's game open in the 2D screen and the `Player` node selected:

![The Godot 4.8 editor: menus and main screen buttons at the top, the Scene and FileSystem docks on the left, the 2D viewport in the middle, the Inspector on the right, the bottom panel tabs at the bottom](images/01-editor-2d.png)

From top to bottom and left to right:

| Area | What it is |
|---|---|
| **Menu bar** (top left) | *Scene*, *Project*, *Debug*, *Editor*, *Help* (tables below). |
| **Main screen buttons** (top center) | **2D**, **3D**, **Script**, **Game**, **Asset Store**. They switch the big central area. Plugins can add more. |
| **Run bar** (top right) | Run the project, pause, stop, run the current scene, run a specific scene, and the **Movie Maker** toggle (records the run to a video file, see [section 8](#8-the-command-line)). |
| **Scene dock** (left, top) | The node tree of the open scene, with an *Import* tab beside it (import options of the selected asset). |
| **FileSystem dock** (left, bottom) | The project's files (`res://`), with a *History* tab beside it (recently edited objects). |
| **Scene tabs** (center top) | One tab per open scene; `+` makes a new scene. |
| **Main screen** (center) | The 2D or 3D viewport, the script editor, the running game, or the Asset Store. |
| **Inspector** (right) | The properties of the selected node or resource, with a *Signals* tab beside it (and more tabs behind the arrows). |
| **Bottom panel** | *Output*, *Debugger*, *Audio*, *Animation*, *Shader Editor*; context-dependent panels (TileMap, TileSet, SpriteFrames, Theme, Polygon, …) appear when you select something that uses them. The version label and a pin button sit at its right. |

All of this is configurable: docks can be dragged to other slots, made floating (separate windows), or closed, and layouts can be saved.

### Main screens are docks in 4.8

Until 4.7 the five main screens were a special area that only plugins with `_has_main_screen()` could extend. **New in 4.8:** the main screens are regular **docks** that live in a dedicated "main screen" slot. Practical consequences:

- You can make a main screen *floating* (for example the script editor on a second monitor, or the 3D viewport in its own window) or close it like any other dock, and reopen it from **Editor → Editor Docks**.
- Docks can be dragged into empty margins to create new dock slots (4.8 also added this).
- The look of the main screen tabs is the editor setting `interface/editor/docks/main_screen_dock_tab_style`.
- For plugin authors: a main screen is now an `EditorDock` added with `add_dock()`; the old `_has_main_screen()`/`_make_visible()` virtual methods are deprecated but still work ([guide 13](13-csharp-gdextension-and-editor-plugins.md)).

### The menus

| Menu | Main items (Windows/Linux shortcuts) |
|---|---|
| **Scene** | New Scene (Ctrl+N), New Inherited Scene (Ctrl+Shift+N), Open Scene (Ctrl+O), Reopen Closed Scene (Ctrl+Shift+T), Open Recent, Save Scene (Ctrl+S), Save Scene As (Ctrl+Shift+S), Save All Scenes (Ctrl+Alt+Shift+S), Quick Open (Alt+Shift+O), Quick Open Scene (Ctrl+Shift+O), Quick Open Script (Ctrl+Alt+O), Export As (MeshLibrary, TileSet…), Undo/Redo, Reload Saved Scene, Close Scene (Ctrl+Shift+W), Close All Scenes, Quit (Ctrl+Q) |
| **Project** | Project Settings (Ctrl+Shift+,), Find in Files (Ctrl+Shift+F), Replace in Files (Ctrl+Shift+R), Version Control, Export…, Pack Project as ZIP, Setup Android Build, Open User Data Folder, Tools (Upgrade Project Files, Orphan Resource Explorer, and others), Reload Current Project, Quit to Project List (Ctrl+Shift+Q) |
| **Debug** | Deploy with Remote Debug, Small Deploy with Network Filesystem, Visible Collision Shapes, Visible Paths, Visible Navigation, Visible Avoidance, Debug CanvasItem Redraws, Synchronize Scene Changes, Synchronize Script Changes, Keep Debug Server Open, Customize Run Instances |
| **Editor** | Editor Settings, Command Palette (Ctrl+Shift+P), Editor Docks, Editor Layout, Take Screenshot, Toggle Fullscreen, Open Editor Data/Settings Folder, Manage Editor Features, Manage Export Templates, Configure FBX Importer |
| **Help** | Search Help (F1), Online Documentation, Forum, Community, Copy System Info, Report a Bug, Suggest a Feature, Send Docs Feedback, About Godot, Support Godot Development |

The **Command Palette** (Ctrl+Shift+P) searches every editor command by name: the fastest way to find a feature whose menu you forgot. **Quick Open** (Alt+Shift+O) finds any file by fuzzy name; in 4.8 exact prefix matches rank first, and the same fuzzy matcher is available to your games as the `FuzzySearch` class. **Copy System Info** copies the Godot version, OS and GPU, which is what a bug report needs first.

The *Debug* toggles change the **next** run: *Visible Collision Shapes* draws physics shapes in the running game (the command-line flag is `--debug-collisions`), *Synchronize Scene Changes* pushes edits you make in the editor into the running game, and *Synchronize Script Changes* reloads edited scripts in the running game (hot reload; it works for many but not all changes).

### Running the game

| Action | Windows/Linux | macOS |
|---|---|---|
| Run project (the main scene) | F5 | Cmd+B |
| Run current scene | F6 | Cmd+R |
| Run a specific scene | Ctrl+Shift+F5 | Cmd+Shift+R |
| Pause | F7 | Cmd+Ctrl+Y |
| Stop | F8 | Cmd+. |

The first time you run a project without a main scene, the editor asks which scene to use and stores it in `application/run/main_scene`. The game always runs as a **separate process**, so a crash in your game does not take the editor down; the editor talks to it over a local debugger connection (that is how the Debugger panel, the remote scene tree and breakpoints work). In 4.8 the FileSystem dock's context menu also has **Play Scene**, which runs a scene without opening it first.

`print()` output and errors of the running game go to the **Output** panel; errors and warnings also appear, with stack traces, in the **Debugger → Errors** tab.

### The Game screen and the embedded game

Since 4.4 the running game can be **embedded** in the editor's **Game** main screen, with a toolbar to inspect it. This is the game of this guide running embedded, with a bot playing it:

![The Godot 4.8 Game screen: the game toolbar above the embedded running game, the remote scene tree on the left](images/01-editor-game.png)

The **Game toolbar**, from left to right:

| Control | Use |
|---|---|
| **Pause** / **Next frame** | Freeze the game (it still renders, so you can select things) and advance one frame at a time. |
| **Speed** (`1.0×`) | Run the game slower or faster (multiplies `Engine.time_scale`; physics ticks scale too). |
| **Input / 2D / 3D** | *Input* sends mouse and keyboard to the game. *2D* and *3D* stop game input and let you click nodes in the running game to select them, and move a free camera. |
| **Camera override** | Detach a free editor-style camera from the game's camera, to look around a paused or running game. |
| **Visibility** (eye) and **Mute** | Show or hide the selection highlight; mute only the game's audio. |
| **Size** (`1022x574` in the picture) and sizing menu | The current game size; *Fixed Size*, *Keep Aspect Ratio* or *Stretch to Fit*. |
| **Embed mode buttons** | **Embedded** in the Game screen, **Floating** (a separate window that still has the Game toolbar), or **Disabled** (a plain window like an exported game). **New in 4.8:** these are three buttons instead of a drop-down. |

What 4.8 changes:

- **New projects run embedded by default.** Existing projects keep their previous setting. The editor setting `run/window_placement/game_embed_mode` forces one mode for every project you open.
- **Editing CanvasItems in the running game.** In *2D* mode you can now not only select nodes in the running game (possible since 4.4) but also **move, resize and scale** `Node2D` and `Control` nodes directly in the game view, with the same handles as in the 2D editor. Changes made this way live only in the running game; to keep a change, edit the node in the Scene dock's *Local* tree while *Debug → Synchronize Scene Changes* is on, or copy the value back.

When the game runs, the Scene dock gets two buttons, **Remote** and **Local** (visible in the picture). *Remote* shows the live scene tree of the running game; selecting a node there shows its current property values in the Inspector, and you can change them live. *Local* is the scene as saved on disk. The remote tree is one of the best debugging tools Godot has; [guide 14](14-export-debugging-performance-and-testing.md) covers it with the profilers.

Embedding has limits: on Android the game always uses a floating window; *single-window mode* (an editor setting) disables embedding; and when you run several instances at once (*Debug → Customize Run Instances*), only the first one is embedded. Fullscreen and other window-mode changes are not supported while embedded. In code, `Engine.is_embedded_in_editor()` tells a game it runs embedded.

### The 2D and 3D screens

The **2D** screen edits everything drawn on the 2D canvas: `Node2D` scenes and user interfaces (`Control` nodes). The **3D** screen edits `Node3D` scenes. The editor switches automatically to the right screen when you open a scene or select a node.

Both have a **toolbar** above the viewport, cleaned up and simplified in 4.8 with a more logical order and a look that matches the Game toolbar. The 2D toolbar holds the **Select** (Q), **Move** (W), **Rotate** (E) and **Scale** (S) tools, the paint tool of the **2D scene painter** (added in 4.7; it paints instances of a scene with the mouse, [guide 05](05-2d.md)), list selection, pivot editing, **pan** and **ruler** tools, **lock** and **group** buttons (stop a node from being selected, or its children from being selected separately), the **snapping** options (smart snap, grid snap, and a menu for the steps), an area with tools for the selected node type, and the **View** menu (grid, guides, origin, viewport rectangle, and **new in 4.8**, *View Information* and *View Frametime* panels, which until now existed only in 3D).

Useful viewport habits:

- Middle mouse drag or Space + drag pans; the mouse wheel zooms; F (or *View → Frame Selection*) frames the selection.
- Alt + drag moves a node regardless of the current tool; Shift keeps proportions or angles; Ctrl snaps.
- In 3D, hold the **right mouse button** to fly with WASD/QE (*freelook*). In 4.8 freelook has inertia again by default, with snappier defaults.
- In 3D, the gizmo at the top right of the viewport switches between views; Numpad 1/3/7 give front, side and top views and Numpad 5 toggles orthogonal.
- The purple rectangle in the 2D view is the game's viewport size (the window size from Project Settings).

### The Script screen

![The Godot 4.8 script editor: the script list and method outline on the left, the code in the middle, the minimap on the right](images/01-editor-script.png)

The built-in script editor edits GDScript, shaders' text and plain text files. It has:

- On the left, the **list of open scripts** (with a filter) and the **outline** of the current script (with a filter and a sort button). **New in 4.8:** the outline is a tree that also shows the methods of inner classes, and the selection is saved with the project.
- At the top, its own menus (*File, Edit, Search, Go To, Debug*), and **Online Docs** / **Search Help** (F1). Ctrl+click on a symbol (or Alt+F1 for contextual help) opens its definition or its documentation page. The built-in documentation includes your own scripts' documentation comments ([guide 03](03-gdscript.md)).
- Code completion that knows the scene: `$` completes node paths of the scene the script is attached to, and dragging a node from the Scene dock into the code with Ctrl held writes an `@onready var` for it.
- On the code: breakpoints (click in the gutter), bookmarks, folding, the **minimap**, and a status bar with zoom, line:column and the indentation type (the bottom right says **Tabs**: GDScript indents with tabs by default).
- **New in 4.8:** errors and warnings are underlined with a wavy line at their exact location, with a tooltip; **Find in Files** shows a **preview** of replacements (old and new text side by side) before applying them; and an **experimental symbol renaming** builds on Find in Files and checks that each match really is the identifier being renamed (double-check the results; it is marked experimental for a reason).
- *Make Floating* moves the script editor to its own window; in 4.8 this uses the general dock system.

You can use an **external editor** instead (VS Code, Rider, Neovim, Emacs…): set *Editor Settings → Text Editor → External*. The editor runs a **GDScript language server** (LSP, port 6005) and a **debug adapter** (DAP, port 6006) while it is open, which external editors connect to for completion, errors and breakpoints. The Output panel in the first screenshot shows both servers starting. The ports can be changed with `--lsp-port` and `--dap-port`.

### The Asset Store screen

The **Asset Store** main screen browses add-ons for the current project. Downloads install into the project, usually under `res://addons/<name>/`; editor plugins must then be enabled in **Project Settings → Plugins**. Like everything online in the editor, it needs network mode *Online*.

### The Scene dock

The Scene dock shows the tree of the scene you are editing. The root node is at the top; instanced scenes show a "clapperboard" icon (click it to open that scene), scripts show a "scroll" icon, and the eye toggles visibility. Main actions:

- **+** (Ctrl+A) adds a child node from the **Create New Node** dialog, which lists every node class in a tree by inheritance, with search and descriptions. The **chain** button instances a scene file as a child.
- On an empty scene, the dock offers quick roots: *2D Scene* (`Node2D`), *3D Scene* (`Node3D`), *User Interface* (`Control`) or *Other Node*.
- Right-click a node for: Add Child Node, Instantiate Child Scene, Attach/Detach Script, Change Type, Reparent, Make Scene Root, **Save Branch as Scene** (turns a subtree into its own reusable scene), **Access as Unique Name** (`%Name` access from scripts, [guide 02](02-nodes-scenes-and-scene-tree.md)), Copy Node Path, Editable Children (edit inside an instanced scene), Delete.
- Drag nodes to reorder or reparent them. **New in 4.8:** drag across several nodes' eye icons to toggle all of their visibility in one stroke, and long trees keep their parent items **sticky** at the top while you scroll.
- The filter box searches node names; `type:Sprite2D` and `group:enemies` filters also work.

### The Inspector

The Inspector edits the properties of the selected object. Properties are grouped by the class that defines them, from the most derived class down to `Object` (in the screenshot: *Player* (the script's exported variables), *Area2D*, *CollisionObject2D*, *Node2D*, *CanvasItem*, *Node*). Values that differ from the default show a **revert** arrow. Hovering a property name shows its documentation.

Main features:

- The header: back/forward through the edit history, the edited object, and a ⋮ menu with *Expand/Collapse All*, *Copy/Paste Properties*, *Make Sub-Resources Unique*, *Save* of the edited resource, and the documentation link.
- **Resource properties** (a texture, a shape, a material) show an editor inline; the drop-down creates a new resource, loads one, makes it unique, saves it to a file or copies it. A resource that is embedded in the scene is a *sub-resource*; one saved as `.tres` and loaded is *external* and can be shared ([guide 04](04-resources-data-and-saving.md)).
- Many numeric fields are **sliders**: drag horizontally; hold Shift for fine steps; you can type expressions such as `16*3` or `PI/4`.
- Right-click a property for *Copy Value*, *Paste Value*, *Copy Property Path* (the path to use with `set()`/`get()` or in an `AnimationPlayer` track) and favorites (pinned at the top for that class).
- The filter box searches property names.

**New in 4.8:**

- A **cleaner header**: creating or loading a resource moved into the ⋮ menu; the edit history is still reachable by right-clicking the *Previous* arrow.
- Several built-in nodes **create the resources they require automatically** when you add them in the editor, so a new node is usable at once instead of showing a warning. Nodes created from code are not affected: a node made with `.new()` still starts with empty resource properties until you set them.
- Newly created resources **expand automatically**, so you see their properties at once.
- **Deprecated properties are grayed out**, and their tooltip names the replacement.
- Metadata entries show their **raw names** instead of capitalized labels, and **enum tooltips show the integer value** of each option (handy when you see a number in a `.tscn` file).
- Copying and pasting resources goes through the property clipboard, which plugins can now use too (`EditorInspector.get_property_clipboard()`).

The **Signals** tab (beside the Inspector) lists the selected node's signals and their connections; double-click a signal to connect it to a method. The **Groups** tab manages the node's groups. Both are covered in [guide 02](02-nodes-scenes-and-scene-tree.md).

### The FileSystem dock

The FileSystem dock shows `res://`. Everything in the project folder appears here except hidden files and folders containing a `.gdignore` file.

- **Always move, rename and delete project files from this dock**, not from your OS file manager. The dock updates references in scenes and resources, and moves the companion `.import` and `.uid` files. (Thanks to UIDs, moving files outside the editor is much less dangerous than before 4.4, but the dock remains the safe way.)
- Double-click opens a scene or script; drag a file into the Scene dock or the viewport to instance it, or into an Inspector property to assign it.
- Right-click → *New* creates folders, scenes, scripts, resources and text files; *Open in External Program*, *Show in File Manager*, *Copy Path*, *Copy UID*, *Set as Main Scene*, *Add to Favorites*, folder colors, and **Play Scene** (new in 4.8).
- The search box filters by name. **New in 4.8:** it understands **wildcards** (`*` any text, `?` one character, for example `enemy_*.tscn`), and **Ctrl + mouse wheel** zooms the dock (bigger thumbnails).
- The button next to the path toggles split mode (a tree plus a file list with thumbnails), useful for art-heavy projects.

### The bottom panels

- **Output**: `print()` output, warnings and errors from the editor and the running game. Filter buttons on the right show or hide messages, errors, warnings and editor messages. The editor setting `run/output/always_clear_output_on_play` clears it on each run.
- **Debugger**: tabs *Stack Trace* (when paused at a breakpoint or error), *Errors*, *Profiler*, *Visual Profiler*, *Monitors*, *Video RAM*, *Misc* (which control was last clicked, and the like), *Network Profiler*. [Guide 14](14-export-debugging-performance-and-testing.md) explains them.
- **Audio**: the audio bus layout ([guide 10](10-animation-and-audio.md)).
- **Animation**: the timeline editor for `AnimationPlayer` ([guide 10](10-animation-and-audio.md)).
- **Shader Editor**: text shaders and visual shaders ([guide 08](08-shaders-and-vfx.md)).

Ctrl+J toggles the last opened bottom panel; Shift+F12 maximizes it. The editor setting `run/bottom_panel/action_on_play` decides whether running the game opens Output, Debugger or nothing.

### Editor settings, layouts and the look of the editor

**Editor → Editor Settings** holds the per-user preferences (stored in `editor_settings-4.8.tres`, [section 2](#where-the-editor-keeps-its-data)). It has a search box and an *Advanced Settings* toggle; the most useful ones for newcomers:

| Setting | Why you might change it |
|---|---|
| Interface → Editor → Display Scale, Editor Language | HiDPI screens; the editor is translated to many languages. |
| Interface → Theme → Style, Color Preset, Base/Accent Color, Spacing Preset | Light themes, compact layouts. |
| Interface → Editor → Display → Single Window Mode | Puts dialogs and floating docks inside the main window (needed on some tiling window managers; disables game embedding). |
| Text Editor → Behavior → Indent (Type, Size) | Tabs (default) or spaces for scripts. |
| Text Editor → External | Use an external code editor. |
| Run → Auto Save → Save Before Running | On by default. |
| Run → Window Placement → Game Embed Mode | Force embedded/floating/disabled for all projects. |
| FileSystem → Directories → Default Project Path | Where the Project Manager creates projects. |
| Network → Debug → Remote Port | The debugger port the game connects to (6007). |

Shortcuts are under the **Shortcuts** tab of the same dialog; every editor action can be rebound.

**Editor → Editor Layout** saves and loads dock arrangements (*Save*, *Delete*, *Default*). **Distraction Free Mode** (Ctrl+Shift+F11, or the expand button at the top right of the main screen) hides all docks to maximize the viewport or the code; with the editor setting `interface/editor/behavior/separate_distraction_mode` on, the Script screen remembers its own distraction-free state separately from 2D/3D/Game. **Editor → Manage Editor Features** creates *feature profiles* that hide node types, docks and editor features (useful to simplify the editor for designers or students).

The editor's own UI and settings for a project are saved in the project's `.godot/editor/` folder: open scenes, the last selected screen, folded code, per-project dock layout. That is why deleting `.godot/` also "resets" the editor's view of the project.

---

## 5. Project structure and the files Godot writes

### A project is a folder with a `project.godot`

Godot has no project database. A **project** is a folder that contains a file named `project.godot`; everything inside that folder (and its subfolders) belongs to the project. A typical, well-organized project looks like this:

```text
my-game/
├── project.godot          project settings (the only required file)
├── export_presets.cfg     export configurations (created when you add a preset)
├── icon.svg               the project icon
├── icon.svg.import        import settings of icon.svg (one .import per importable asset)
├── .gitignore  .gitattributes  .editorconfig
├── addons/                editor plugins and add-ons (from the Asset Store or your own)
├── scenes/                .tscn scenes (some teams group by feature instead: player/, enemies/, ui/)
├── scripts/               .gd scripts and their .gd.uid files
├── assets/                art, audio, fonts, models (the source files) and their .import files
└── .godot/                the editor's cache for this project: never edit, never commit
```

Godot imposes no folder layout except `.godot/` and the convention of `addons/` for plugins. Two widely used conventions: **snake_case** for file and folder names (some platforms have case-sensitive file systems and exported games are, so `Player.tscn` vs `player.tscn` bugs only show up after export), and keeping a scene, its script and its private assets together.

### `res://` and `user://`

Godot code never uses OS paths for project files. It uses two virtual roots:

| Path | Points to | Writable? | Use it for |
|---|---|---|---|
| `res://` | the project folder (in an exported game: the data packed into the `.pck` file) | in the editor yes, in exported games **no** | scenes, scripts, assets: everything that ships with the game |
| `user://` | a per-user folder created for the project, see below | yes, always | save games, settings, logs, caches, downloaded content |

`user://` resolves to `app_userdata/<project name>/` inside the editor data folder of [section 2](#where-the-editor-keeps-its-data), for example `~/.local/share/godot/app_userdata/My Game/` on Linux or `%APPDATA%\Godot\app_userdata\My Game\` on Windows. On Android and iOS it is the app's private storage; on the web it is a virtual file system stored in the browser's IndexedDB. With **Project Settings → Application → Config → Use Custom User Dir**, the folder becomes `~/.local/share/<name>` (`%APPDATA%\<name>`) instead, where `<name>` is the project name or **Custom User Dir Name**; that name can contain slashes, for example `Studio Name/Game Name`. Shipping games usually turn this on so that the save folder does not sit inside a folder called "Godot".

This small project prints where everything is, and checks `OS.get_temp_dir()`, the OS temporary folder:

```ini
; file: paths/project.godot
config_version=5

[application]

config/name="G01 Paths"
```

```gdscript
# file: paths/paths.gd
extends SceneTree
## Shows how Godot's virtual paths map to real folders.


func _initialize() -> void:
	print("res://            -> ", ProjectSettings.globalize_path("res://"))
	print("user://           -> ", ProjectSettings.globalize_path("user://"))
	print("OS.get_user_data_dir: ", OS.get_user_data_dir())
	print("localize_path: ", ProjectSettings.localize_path(ProjectSettings.globalize_path("res://paths.gd")))
	print("temp dir is absolute: ", OS.get_temp_dir().is_absolute_path())
	var file := FileAccess.open("user://hello.txt", FileAccess.WRITE)
	file.store_line("written at runtime")
	file.close()
	print("user://hello.txt exists: ", FileAccess.file_exists("user://hello.txt"))
	var failed := FileAccess.open("res://cannot_write_in_export.txt", FileAccess.WRITE)
	print("writing to res:// from an editor run works: ", failed != null)
	quit()
```

```console
$ godot --headless --no-header --path paths --script paths.gd
res://            -> <any>/paths/
user://           -> <any>/.local/share/godot/app_userdata/G01 Paths/
OS.get_user_data_dir: <any>/.local/share/godot/app_userdata/G01 Paths
localize_path: res://paths.gd
temp dir is absolute: true
user://hello.txt exists: true
writing to res:// from an editor run works: true
$ rm -rf ~/.local/share/godot/app_userdata/"G01 Paths" paths/cannot_write_in_export.txt
```

The script could write into `res://` because it runs from the editor binary on the project folder. In an exported game that write fails (the pack is read-only), which is a classic "works in the editor, breaks after export" bug. Rule: **write only to `user://`**. Reading and writing files is covered in [guide 04](04-resources-data-and-saving.md).

### `project.godot`

`project.godot` is an INI-like text file (the same format as Godot's `ConfigFile`): `[section]` headers and `key=value` lines, where the value is a Godot value written in its text form (`"string"`, `42`, `1.5`, `true`, `Vector2(1, 2)`, `Color(1, 0, 0, 1)`, `PackedStringArray("a", "b")`, `{ "dict": 1 }`, `Object(InputEventKey, …)`). Lines starting with `;` are comments. A setting's full name is `section/key`: the key `config/name` in section `[application]` is the setting `application/config/name`.

What you should know about it:

- `config_version=5` is the format version of Godot 4 and must be the first setting.
- Only settings that differ from the defaults are written. The complete list (about 970 settings in 4.8) is in **Project → Project Settings** (with *Advanced Settings* on) and in the `ProjectSettings` class reference.
- The editor rewrites the file when you change a setting, keeping your values but not your comments or formatting. Editing it by hand is fine while the editor is closed (or reload the project afterwards).
- Some settings are read only at startup (window size, renderer, physics engine); the editor marks them "changes require a restart".
- Input actions (`[input]`), autoloads (`[autoload]`), named layers (`[layer_names]`), enabled plugins (`[editor_plugins]`) and global groups (`[global_group]`) also live here.

### The `.godot/` folder

The first time the editor (or `--import`) sees a project, it creates `.godot/`, the project's private cache. Here it is for a small project:

```ini
; file: layout/project.godot
config_version=5

[application]

config/name="G01 Layout"
run/main_scene="res://main.tscn"
```

```xml
<!-- file: layout/icon.svg -->
<svg xmlns="http://www.w3.org/2000/svg" width="64" height="64"><rect width="64" height="64" rx="12" fill="#478cbf"/><circle cx="22" cy="30" r="8" fill="#fff"/><circle cx="42" cy="30" r="8" fill="#fff"/></svg>
```

```gdscript
# file: layout/main.gd
extends Node2D


func _ready() -> void:
	print("Logo texture: ", $Logo.texture.resource_path, ", size ", $Logo.texture.get_size())
	get_tree().quit()
```

```ini
; file: layout/main.tscn
[gd_scene format=3 uid="uid://bmainscene001"]

[ext_resource type="Script" uid="uid://cvgglyyqh5qq5" path="res://main.gd" id="1"]
[ext_resource type="Texture2D" uid="uid://dtjt1tffkeibr" path="res://icon.svg" id="2"]

[node name="Main" type="Node2D"]
script = ExtResource("1")

[node name="Logo" type="Sprite2D" parent="."]
position = Vector2(100, 80)
texture = ExtResource("2")
```

The scene refers to the script and the image both by **UID** (`uid://…`) and by path. The UIDs here were written by hand so that the outputs below are stable; normally Godot generates them. For Godot to know which file has which UID, the script gets a companion `main.gd.uid` file and the image keeps its UID in its `.import` file. In a project made in the editor these files are created for you; here they are written by hand too (an `.import` file may contain only the `[remap]` section with the `uid`; Godot fills in the rest):

```ini
; file: layout/icon.svg.import
[remap]

importer="texture"
type="CompressedTexture2D"
uid="uid://dtjt1tffkeibr"
```

```console
$ printf 'uid://cvgglyyqh5qq5\n' > layout/main.gd.uid
$ (godot --headless --path layout --import --quiet; true) >/dev/null 2>&1
$ cd layout
$ find . -type f | sort
./.godot/.gdignore
./.godot/editor/filesystem_cache10
./.godot/editor/main.tscn-folding-3070c538c03ee49b7677ff960a3f5195.cfg
./.godot/editor/project_metadata.cfg
./.godot/global_script_class_cache.cfg
./.godot/imported/icon.svg-218a8f2b3041327d8a5756f3a245f83b.ctex
./.godot/imported/icon.svg-218a8f2b3041327d8a5756f3a245f83b.md5
./.godot/uid_cache.bin
./icon.svg
./icon.svg.import
./main.gd
./main.gd.uid
./main.tscn
./project.godot
$ godot --headless --no-header --path . --quit-after 5
Logo texture: res://icon.svg, size (64.0, 64.0)
```

| Path | What it is |
|---|---|
| `.godot/imported/` | The **imported** versions of assets: `icon.svg` became `icon.svg-<hash>.ctex`, a compressed GPU-ready texture. Each has an `.md5` file so the editor knows when the source changed. 3D models become `.scn`, sounds `.sample`/`.oggvorbisstr`, and so on. |
| `.godot/uid_cache.bin` | The map from every UID to the current path of its file. |
| `.godot/global_script_class_cache.cfg` | The registry of global classes (scripts with `class_name`). See the pitfall in [section 9](#step-1-the-project-and-a-moving-ship). |
| `.godot/editor/` | Editor state for this project: `filesystem_cache10` (the scanned file list), `project_metadata.cfg` (recent files, the editor executable path), and, after a session in the editor, the dock layout, script editor state, code folding and the documentation cache of your scripts. |
| `.godot/shader_cache/`, `.godot/exported/` | Compiled shaders and other derived data (appear when needed). |
| `.godot/.gdignore` | Makes the editor ignore the folder itself. |

Everything in `.godot/` can be regenerated: close the editor, delete the folder, and the next start re-imports everything (which takes a while for big projects). Deleting it is the standard fix for a confused import cache. It must **not** be committed to version control: it is large, machine-specific and changes constantly.

### `.import` files

Godot does not use most asset files directly. An image, a sound or a 3D model is **imported**: converted once into an engine-ready format in `.godot/imported/`, with options you choose in the **Import** dock (compression, filtering, mipmaps, loop points, 3D import settings…). The options are stored next to the source in a `.import` file:

```console
$ cat layout/icon.svg.import
[remap]

importer="texture"
type="CompressedTexture2D"
uid="uid://dtjt1tffkeibr"
path="res://.godot/imported/icon.svg-218a8f2b3041327d8a5756f3a245f83b.ctex"
metadata={
"vram_texture": false
}

[deps]

source_file="res://icon.svg"
dest_files=["res://.godot/imported/icon.svg-218a8f2b3041327d8a5756f3a245f83b.ctex"]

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
svg/scale=1.0
editor/scale_with_editor_scale=false
editor/convert_colors_with_editor_theme=false
```

`[remap]` says which importer was used, which resource type the game will get when it loads `res://icon.svg`, its UID, and where the imported data is. `[deps]` lists sources and outputs. `[params]` are the import options; the two lines `mipmaps/preserve_alpha_test_coverage` and `mipmaps/alpha_test_threshold` are new in 4.8. **Commit `.import` files**: they hold your import settings and the UID. When the game asks for `res://icon.svg`, Godot reads the `.import` file and loads the `.ctex` file; in an exported game the original `icon.svg` is not even included, only the imported version and the `.import` file. [Guide 04](04-resources-data-and-saving.md) covers the import system in depth.

### UIDs and `.uid` files

Every resource file has a **UID**, a unique 64-bit ID written as `uid://` plus letters and digits. References between files store both the UID and the path (`[ext_resource ... uid="uid://dtjt1tffkeibr" path="res://icon.svg"]`). When loading, Godot looks up the UID first and uses the path only as a fallback, so **moving or renaming a file does not break the scenes that use it**, as long as the UID travels with the file.

Where a file's UID is stored depends on the file type:

| File type | UID stored in |
|---|---|
| Text scenes and resources (`.tscn`, `.tres`) | the file's own header: `[gd_scene format=3 uid="uid://…"]` |
| Binary resources (`.scn`, `.res`) | inside the file |
| Imported assets (images, audio, models, fonts) | the `.import` file |
| Scripts and shaders (`.gd`, `.cs`, `.gdshader`, `.gdshaderinc`) and other files with no room for metadata | a companion **`.uid` file**: `main.gd.uid` holds one line, `uid://cvgglyyqh5qq5` |

`.uid` files were added in Godot **4.4**; before that, scripts and shaders were referenced by path only. When you upgrade an older project, 4.4+ creates `.uid` files for all scripts the first time, so expect a commit full of them. **Commit `.uid` files** and move them together with their script (the FileSystem dock does this automatically).

To see the safety net work, move the image *outside* the editor, together with its `.import` file, and run the game again:

```console
$ cd layout
$ mkdir art && mv icon.svg icon.svg.import art/
$ godot --headless --no-header --path . --quit-after 5
ERROR: Resource file not found: res://icon.svg (expected type: Texture2D)
   at: _load (core/io/resource_loader.cpp:325)
ERROR: res://main.tscn:12 - Parse Error: [ext_resource] referenced non-existent resource at: res://icon.svg.
   at: _parse_ext_resource (scene/resources/resource_format_text.cpp:155)
SCRIPT ERROR: Invalid access to property or key 'resource_path' on a base object of type 'null instance'.
          at: _ready (res://main.gd:6)
          GDScript backtrace (most recent call first):
              [0] _ready (res://main.gd:6)
$ (godot --headless --path . --import --quiet; true) >/dev/null 2>&1
$ godot --headless --no-header --path . --quit-after 5
Logo texture: res://art/icon.svg, size (64.0, 64.0)
```

The first run fails: `uid_cache.bin` still maps the UID to the old path, and the old path no longer exists. After a rescan (here `--import`; in the editor, simply focusing the editor window triggers it), the cache knows the new location and the scene loads the image from `res://art/icon.svg` even though `main.tscn` still says `path="res://icon.svg"`. The editor would also update that stale path the next time it saves the scene. The UIDs can be used directly in code, which is how you write references that survive moves:

```gdscript
# file: layout/uids.gd
extends SceneTree


func _initialize() -> void:
	var id: int = ResourceLoader.get_resource_uid("res://art/icon.svg")
	print("UID of the image: ", ResourceUID.id_to_text(id), " (", id, ")")
	print("uid://dtjt1tffkeibr -> ", ResourceUID.uid_to_path("uid://dtjt1tffkeibr"))
	print("main.gd -> ", ResourceUID.path_to_uid("res://main.gd"))
	var texture: Texture2D = load("uid://dtjt1tffkeibr")
	print("loaded by UID: ", texture.resource_path)
	quit()
```

```console
$ godot --headless --no-header --path layout --script uids.gd
UID of the image: uid://dtjt1tffkeibr (8512630539400928371)
uid://dtjt1tffkeibr -> res://art/icon.svg
main.gd -> uid://cvgglyyqh5qq5
loaded by UID: res://art/icon.svg
```

In the editor, the FileSystem dock's context menu has **Copy UID**; paste the UID into `load()` or `preload()` for a reference that survives moves. Two mistakes to avoid: copying a file with your file manager duplicates its UID (Godot then warns about a duplicate UID and assigns a new one to one of them; duplicate in the FileSystem dock instead), and deleting `.uid` files makes every reference fall back to paths.

### Other files you will meet

| File | Purpose | Commit it? |
|---|---|---|
| `export_presets.cfg` | Export configurations ([guide 14](14-export-debugging-performance-and-testing.md)). | yes. Since 4.3 secrets (encryption key, signing passwords) live in `.godot/export_credentials.cfg` instead |
| `override.cfg` | Overrides project settings at startup, next to `project.godot` or next to an exported game's executable ([section 6](#overriding-settings-overridecfg-and-the-command-line)). | usually no (it is for local or player tweaks) |
| `*.gd.uid`, `*.gdshader.uid` | UIDs of scripts and shaders. | yes |
| `*.import` | Import settings and UIDs of assets. | yes |
| `default_bus_layout.tres` | The audio bus layout. | yes |
| `.gdignore` | An empty file; the folder that contains it (and its subfolders) is invisible to the editor and is not imported or exported. Use it for documentation, raw art sources, or tools. | yes |
| `addons/<name>/plugin.cfg` | Declares an editor plugin. | yes |
| `*.translation`, `*.import` of CSV files | Generated from translation spreadsheets. | the `.import`, not generated outputs |
| `android/` | The Android build template, if you use Gradle builds. | it is in the default `.gitignore` |
| `.godot/` | The cache. | **no** |

`.gdignore` in action, with a folder of raw files that must not be imported:

```console
$ mkdir -p layout/raw_art && cp layout/art/icon.svg layout/raw_art/source.svg
$ touch layout/raw_art/.gdignore
$ (godot --headless --path layout --import --quiet; true) >/dev/null 2>&1
$ ls -a layout/raw_art
.
..
.gdignore
source.svg
```

No `source.svg.import` appeared: the folder is invisible to Godot.

---

## 6. Project settings

**Project → Project Settings** (Ctrl+Shift+,) edits `project.godot`. The dialog has tabs: **General** (all settings, by category, with a search box and an *Advanced Settings* switch that shows the less common ones), **Input Map** (actions, [section 9](#9-your-first-game-spark-runner) and [guide 11](11-input-navigation-and-ai.md)), **Localization**, **Globals** (autoloads and global groups, [guide 02](02-nodes-scenes-and-scene-tree.md)), **Plugins**, **Import Defaults**, and **Shader Globals**. Hovering a setting shows its documentation.

The settings beginners touch first:

| Setting | What it does |
|---|---|
| `application/config/name` | Game name: window title, `user://` folder name. |
| `application/run/main_scene` | The scene started by F5 and by exported games. |
| `application/config/icon` | Window and project-manager icon. |
| `display/window/size/viewport_width`, `viewport_height` | The base resolution of the game (default 1152×648). |
| `display/window/size/window_width_override`, `window_height_override` | A different initial window size (e.g. a 640×360 pixel-art game in a 1280×720 window). |
| `display/window/stretch/mode`, `aspect` | How the game scales when the window is resized ([guide 05](05-2d.md)). |
| `rendering/renderer/rendering_method` | Forward+, Mobile or Compatibility ([section 7](#7-renderers-and-rendering-drivers)). |
| `rendering/environment/defaults/default_clear_color` | The background color where nothing is drawn. |
| `physics/common/physics_ticks_per_second` | Physics rate (default 60). |
| `debug/gdscript/warnings/*` | Which GDScript warnings are on, and whether they are errors ([guide 03](03-gdscript.md)). |

### Reading settings from code

`ProjectSettings` is a singleton available everywhere. Settings are addressed by their full name:

```ini
; file: settings/project.godot
config_version=5

[application]

config/name="G01 Settings"
config/version="1.2.0"

[my_game]

difficulty=2
difficulty.mobile=1
greeting="Hello from project.godot"
greeting.debug="Hello from a debug run"
```

```gdscript
# file: settings/read.gd
extends SceneTree
## Reads project settings, with and without feature-tag overrides.


func _initialize() -> void:
	var tags: PackedStringArray = []
	for tag: String in ["editor", "editor_runtime", "template", "debug", "release", "pc",
			"mobile", "web", "linux", "windows", "macos", "x86_64", "64", "threads"]:
		if OS.has_feature(tag):
			tags.append(tag)
	print("Active feature tags: ", ", ".join(tags))
	print("Name: ", ProjectSettings.get_setting("application/config/name"))
	print("Version: ", ProjectSettings.get_setting("application/config/version"))
	print("Viewport width (a default): ", ProjectSettings.get_setting("display/window/size/viewport_width"))
	print("Missing, with fallback: ", ProjectSettings.get_setting("my_game/lives", 3),
			" (has_setting: ", ProjectSettings.has_setting("my_game/lives"), ")")
	print("get_setting(greeting):               ", ProjectSettings.get_setting("my_game/greeting"))
	print("get_setting_with_override(greeting): ", ProjectSettings.get_setting_with_override("my_game/greeting"))
	print("difficulty here: ", ProjectSettings.get_setting_with_override("my_game/difficulty"))
	print("difficulty on a phone: ", ProjectSettings.get_setting_with_override_and_custom_features(
			"my_game/difficulty", PackedStringArray(["mobile"])))
	quit()
```

```console
$ godot --headless --no-header --path settings --script read.gd
Active feature tags: editor, editor_runtime, debug, pc, linux, x86_64, 64, threads
Name: G01 Settings
Version: 1.2.0
Viewport width (a default): 1152
Missing, with fallback: 3 (has_setting: false)
get_setting(greeting):               Hello from project.godot
get_setting_with_override(greeting): Hello from a debug run
difficulty here: 2
difficulty on a phone: 1
```

What this shows:

- `get_setting(name, default)` returns the stored value, the engine default for built-in settings that are not in the file (`viewport_width` is 1152), or your fallback for unknown names.
- A setting name followed by `.` and a **feature tag** (`greeting.debug`, `difficulty.mobile`) is an **override**: it applies only when the running platform or build has that feature. The editor shows these with the *Add Override* button next to a setting.
- `get_setting()` returns the **base** value; `get_setting_with_override()` applies the overrides that match the current features. Read your own overridable settings with `get_setting_with_override()`. (The engine applies overrides of its own settings, like `rendering/renderer/rendering_method.mobile`, automatically.)
- `get_setting_with_override_and_custom_features()` (added in 4.4) answers "what would this be on a platform with these features?", which is useful in tools and tests.

**Feature tags** describe where the game runs: the platform (`windows`, `linux`, `macos`, `android`, `ios`, `web`), its family (`pc`, `mobile`), the CPU (`x86_64`, `arm64`, `64`), the build (`editor` for the editor binary, `editor_runtime` for a game started from the editor, `template` for export templates, `debug`/`release`), texture formats (`s3tc`, `etc2`, `astc`), and **custom tags** you add in an export preset (`demo`, `steam`, `free_version`). `OS.has_feature("demo")` is then how a demo build knows it is a demo. [Guide 14](14-export-debugging-performance-and-testing.md) covers export features.

### Changing settings and adding your own

`set_setting()` changes a value for the running session only; most engine settings are read at startup, so changing `display/window/size/viewport_width` at runtime does nothing visible (use `get_window().size` and friends instead). To persist settings, call `save()`, which rewrites `project.godot`. That is for **editor tools**, not for games: in an exported game `project.godot` is inside the read-only pack. Player settings belong in `user://` ([guide 04](04-resources-data-and-saving.md)).

A tool or plugin can register a custom setting with a type, a hint and a default, so that it appears nicely in the Project Settings dialog:

```gdscript
# file: settings/register.gd
extends SceneTree
## Adds a custom project setting, as an editor plugin would, and saves it.


func _initialize() -> void:
	const NAME := "my_game/gameplay/max_players"
	if not ProjectSettings.has_setting(NAME):
		ProjectSettings.set_setting(NAME, 4)
	ProjectSettings.set_initial_value(NAME, 4)
	ProjectSettings.add_property_info({
		"name": NAME,
		"type": TYPE_INT,
		"hint": PROPERTY_HINT_RANGE,
		"hint_string": "1,16,1",
	})
	ProjectSettings.set_as_basic(NAME, true)
	ProjectSettings.set_setting(NAME, 8)
	print("save(): ", error_string(ProjectSettings.save()))
	quit()
```

```console
$ godot --headless --no-header --path settings --script register.gd
save(): OK
$ cat settings/project.godot
; Engine configuration file.
; It's best edited using the editor UI and not directly,
; since the parameters that go here are not all obvious.
;
; Format:
;   [section] ; section goes between []
;   param=value ; assign values to parameters

config_version=5

[application]

config/name="G01 Settings"
config/version="1.2.0"
config/features=PackedStringArray("4.8")

[my_game]

difficulty=2
difficulty.mobile=1
greeting="Hello from project.godot"
greeting.debug="Hello from a debug run"
gameplay/max_players=8
```

Notice what `save()` did: it added the standard header comment and `config/features`, and wrote the new value under a `[my_game]` section, with the key `gameplay/max_players`. The initial value (4) is what the revert arrow in the dialog goes back to; a setting equal to its initial value is not written at all. `set_as_basic()` makes it visible without *Advanced Settings*. The property info (the range 1–16) is not saved: a plugin registers it again every time the editor starts.

### Overriding settings: `override.cfg` and the command line

A file named **`override.cfg`** in the project folder (or, for exported games, next to the executable) is loaded after `project.godot` and replaces any setting it contains. It uses the same format. Typical uses: a local developer tweak that must not be committed, or letting players and testers change a setting without rebuilding the game.

```ini
; file: settings/override.cfg
[my_game]

greeting="Hello from override.cfg"
difficulty=5
```

```console
$ godot --headless --no-header --path settings --script read.gd
Active feature tags: editor, editor_runtime, debug, pc, linux, x86_64, 64, threads
Name: G01 Settings
Version: 1.2.0
Viewport width (a default): 1152
Missing, with fallback: 3 (has_setting: false)
get_setting(greeting):               Hello from override.cfg
get_setting_with_override(greeting): Hello from a debug run
difficulty here: 5
difficulty on a phone: 1
$ rm settings/override.cfg
```

`difficulty` changed, and `get_setting("my_game/greeting")` now returns the override.cfg value, but `get_setting_with_override()` still returns the `.debug` variant: a feature override is a different setting (`greeting.debug`), and the matching feature still wins. To block `override.cfg` in a shipped game (for competitive games, for example), enable `application/config/disable_project_settings_override`; `application/config/project_settings_override` names a different override file.

Some settings also have **command-line** equivalents that win over everything: `--resolution 1280x720`, `--rendering-method mobile`, `--fixed-fps 60`, `--audio-driver Dummy` ([section 8](#8-the-command-line)).

---

## 7. Renderers and rendering drivers

Godot 4.8 has three **renderers** (rendering methods). They draw the same scenes, but with different techniques, feature sets and hardware requirements.

| | **Forward+** | **Mobile** | **Compatibility** |
|---|---|---|---|
| Setting value | `forward_plus` | `mobile` | `gl_compatibility` |
| Graphics APIs | Vulkan, Direct3D 12, Metal (through Godot's `RenderingDevice`) | Vulkan, Direct3D 12, Metal (`RenderingDevice`) | OpenGL 3.3, OpenGL ES 3.0, WebGL 2 |
| Designed for | desktop GPUs | phones and tablets (tile-based GPUs), also usable on desktop | old or weak hardware, the web, simple 2D games |
| Lights | clustered: many lights per object | limited lights per object | limited lights per object |
| Global illumination | `LightmapGI`, `VoxelGI`, SDFGI | `LightmapGI` | `LightmapGI` |
| Screen-space effects | SSAO, SSIL, SSR, multi-bounce AO (new in 4.8), volumetric fog | a subset (no SSR, SSIL, SDFGI, volumetric fog) | fewer still (glow, fog, tonemapping) |
| Other | compute shaders, `Compositor` effects, texture streaming (new in 4.8) | compute shaders, texture streaming | decals since 4.8 (so web games get decals) |
| Web export | no | no | **yes** (the only one) |

How to pick:

- **2D game for desktop and the web, or pixel art**: Compatibility is often enough and runs everywhere; Forward+ or Mobile are fine too for desktop-only 2D.
- **3D game for desktop and consoles**: Forward+.
- **Game for phones** (2D or 3D), or a desktop game that must run on integrated GPUs: Mobile.
- **Must run in a browser**: Compatibility.
- When unsure, start with Forward+ for 3D and Compatibility for simple 2D; switching later is possible, but scenes tuned for one renderer (lights, effects, shaders using renderer-specific features) need adjustments.

The project setting `rendering/renderer/rendering_method` chooses the renderer; it has overrides `.mobile` (default `mobile`) and `.web` (default `gl_compatibility`), so a Forward+ project automatically uses Mobile on phones and Compatibility on the web. A **rendering driver** is the graphics API under a renderer:

| Setting | Values | Default |
|---|---|---|
| `rendering/rendering_device/driver` (Forward+, Mobile), per platform with `.windows`, `.linuxbsd`, `.macos`, `.android`, `.ios` | `vulkan`, `d3d12` (Windows), `metal` (Apple) | Vulkan; Metal on Apple platforms; new projects since 4.6 write `d3d12` for Windows |
| `rendering/gl_compatibility/driver` (Compatibility), per platform | `opengl3`, `opengl3_es` (Linux, Android), `opengl3_angle` (Windows, macOS: OpenGL emulated through ANGLE over Direct3D/Metal) | `opengl3` |

**Fallbacks** keep games running on machines without the preferred API: `rendering/rendering_device/fallback_to_vulkan`, `fallback_to_d3d12` and `fallback_to_opengl3` (Forward+/Mobile fall back to the other modern API, then to Compatibility), and `rendering/gl_compatibility/fallback_to_angle`, `fallback_to_native`, `fallback_to_gles`. All default to `true`.

The renderer can be chosen per run on the command line, which is how this probe shows all three on the same machine (it opens a small window, on the machine that produced this guide a virtual display with an NVIDIA RTX 2060 for Vulkan and Mesa's software OpenGL):

```ini
; file: renderers/project.godot
config_version=5

[application]

config/name="G01 Renderers"
```

```gdscript
# file: renderers/probe.gd
extends SceneTree
## Prints which renderer and graphics API this run uses.


func _initialize() -> void:
	await process_frame
	print("rendering method: ", RenderingServer.get_current_rendering_method())
	print("rendering driver: ", RenderingServer.get_current_rendering_driver_name())
	print("RenderingDevice:  ", RenderingServer.get_rendering_device() != null)
	print("adapter:          '", RenderingServer.get_video_adapter_name(), "'")
	quit()
```

```console
$ godot --path renderers --script probe.gd --resolution 320x180
Godot Engine v4.8.stable.official.6b1d9928d - https://godotengine.org
Vulkan 1.4.312 - Forward+ - Using Device #0: NVIDIA - NVIDIA GeForce RTX 2060

rendering method: forward_plus
rendering driver: vulkan
RenderingDevice:  true
adapter:          'NVIDIA GeForce RTX 2060'
$ godot --path renderers --script probe.gd --resolution 320x180 --rendering-method mobile
Godot Engine v4.8.stable.official.6b1d9928d - https://godotengine.org
Vulkan 1.4.312 - Forward Mobile - Using Device #0: NVIDIA - NVIDIA GeForce RTX 2060

rendering method: mobile
rendering driver: vulkan
RenderingDevice:  true
adapter:          'NVIDIA GeForce RTX 2060'
$ godot --path renderers --script probe.gd --resolution 320x180 --rendering-method gl_compatibility
Godot Engine v4.8.stable.official.6b1d9928d - https://godotengine.org
WARNING: Could not set V-Sync mode, as changing V-Sync mode is not supported by the graphics driver.
     at: set_use_vsync (platform/linuxbsd/x11/gl_manager_x11.cpp:372)
OpenGL API 4.6 (Core Profile) Mesa 26.2.8 - Compatibility - Using Device: Mesa - llvmpipe (LLVM 23.1.7, 256 bits)

rendering method: gl_compatibility
rendering driver: opengl3
RenderingDevice:  false
adapter:          'llvmpipe (LLVM 23.1.7, 256 bits)'
$ godot --headless --path renderers --script probe.gd
Godot Engine v4.8.stable.official.6b1d9928d - https://godotengine.org

rendering method: forward_plus
rendering driver: vulkan
RenderingDevice:  false
adapter:          ''
```

The first line of each run is Godot's header: the API and its version, the renderer, and the GPU (`--no-header` hides it). The header names the Mobile renderer "Forward Mobile". Two things surprise people. First, `--headless` still *reports* Forward+ and Vulkan (the project's settings), but nothing is drawn: the adapter name is empty and there is no `RenderingDevice`, because headless mode uses a dummy display and rendering server. Headless runs can test logic, not pixels. Second, only Forward+ and Mobile have a `RenderingDevice`; compute shaders and `Compositor` effects ([guide 08](08-shaders-and-vfx.md)) do not exist in Compatibility.

Other rendering flags: `--rendering-driver opengl3` (selects the driver; picking an OpenGL driver also selects Compatibility), `--gpu-index N` (choose a GPU on multi-GPU machines; `--verbose` lists them), `--gpu-validation` (graphics API validation layers for debugging). [Guide 07](07-3d-and-rendering.md) compares the renderers' features in depth.

---

## 8. The command line

The editor executable is also the game runner, a script interpreter, the importer, the exporter and a documentation generator. Everything in this series is driven from the command line, and so are CI pipelines. `godot --help` prints about 130 lines; this section covers the options you will actually use.

### Reading `--help`

Each option has a letter that says where it works:

```console
$ godot --help | sed -n '7,12p'

Option legend (this build = editor):
  R  Available in editor builds, debug export templates and release export templates.
  D  Available in editor builds and debug export templates only.
  X  Only available in editor builds, and export templates compiled with `disable_path_overrides=false`.
  E  Only available in editor builds.
```

**R** options also work in exported games, so players can use them (`MyGame.exe --resolution 1280x720`). **E** options exist only in the editor binary. **X** options work in the editor and in templates compiled with `disable_path_overrides=false`, which official templates are not, so a player cannot run arbitrary scripts with your shipped game. A few useful filtered views of the help:

```console
$ godot --help | grep -E -- '--(headless|path|scene|quit-after|fixed-fps|script|check-only) '
  --quit-after <int>                 R  Quit after the given number of iterations. Set to 0 to disable.
  --path <directory>                 X  Path to a project (<directory> must contain a "project.godot" file).
  --scene <path>                     X  Path or UID of a scene in the project that should be started.
  --headless                         R  Enable headless mode (--display-driver headless --audio-driver Dummy). Useful for servers and with --script.
                                        --fixed-fps is forced when enabled, but it can be used to change movie FPS.
                                        --quit-after can be used to specify the number of frames to write.
  --fixed-fps <fps>                  R  Force a fixed number of frames per second. This setting disables real-time synchronization.
  -s, --script <script>              X  Run a script.
  --check-only                       X  Only parse for errors and quit (use with --script).
```

### Running projects and scenes

| Command | What it does |
|---|---|
| `godot` (in a project folder) | Runs the project's main scene; outside a project, opens the Project Manager. |
| `godot --path DIR` | Runs the project in `DIR`. |
| `godot --path DIR res://levels/test.tscn` or `--scene res://…` | Runs a specific scene (a path or a `uid://`). |
| `godot -e` / `godot -e --path DIR` | Opens the editor on the project. |
| `godot -p` | Opens the Project Manager. |
| `godot path/to/project.godot` | Runs that project. |
| `godot --main-pack game.pck` | Runs an exported data pack ([below](#exporting-from-the-command-line)). |

### Running scripts without a scene: `--script`

`--script file.gd` runs a script whose class extends `SceneTree` or `MainLoop`, instead of the main scene. The script becomes the **main loop** of the engine, so the usual scene tree callbacks are replaced by main-loop callbacks:

| Method | When it runs |
|---|---|
| `_initialize()` | once, after the engine is set up (preferred over `_init()`: the tree and `root` exist) |
| `_process(delta) -> bool` and `_physics_process(delta) -> bool` | every frame; return `true` to quit |
| `_finalize()` | once, at exit |

With `extends SceneTree`, you have a full scene tree: `root` is the root window, you can add nodes with `root.add_child()`, use `create_timer()`, `await process_frame`, load scenes, and call `quit(exit_code)`. With `extends MainLoop` you get only the bare loop, which is enough for pure computations:

```gdscript
# file: cli/loop.gd
extends MainLoop
## The smallest possible main loop: runs three frames, then quits.

var frames: int = 0


func _initialize() -> void:
	print("MainLoop started")


func _process(_delta: float) -> bool:
	frames += 1
	return frames >= 3


func _finalize() -> void:
	print("MainLoop finished after %d frames" % frames)
```

```ini
; file: cli/project.godot
config_version=5

[application]

config/name="G01 CLI"
```

```console
$ godot --headless --no-header --path cli --script loop.gd
MainLoop started
MainLoop finished after 3 frames
```

Paths given to `--script` are relative to the project (`--path`) or absolute. Without `--path`, Godot looks for a `project.godot` in the current folder and its parents; if there is none, the script runs without a project.

**Exit codes**: `quit(code)` (SceneTree) or `OS.set_exit_code()` sets the process exit code, so scripts work in shell pipelines and CI. Script errors do not change the exit code by themselves: a test script must decide its own exit code.

```gdscript
# file: cli/exit_code.gd
extends SceneTree


func _initialize() -> void:
	var ok: bool = 2 + 2 == 5
	print("check passed" if ok else "check failed")
	quit(0 if ok else 3)
```

```console
$ godot --headless --no-header --path cli --script exit_code.gd; echo "exit code: $?"
check failed
exit code: 3
```

### Checking scripts for errors: `--check-only`

`--check-only` with `--script` parses and type-checks a script without running it. This is a fast lint step for CI and for editors without the language server:

```gdscript
# file: cli/broken.gd
extends SceneTree


func _initialize() -> void:
	var speed: int = "fast"
	print(speeed)
```

```console
$ godot --headless --no-header --path cli --check-only --script broken.gd; echo "exit code: $?"
SCRIPT ERROR: Parse Error: Cannot assign a value of type "String" as "int".
          at: GDScript::reload (res://broken.gd:6)
SCRIPT ERROR: Parse Error: Cannot assign a value of type String to variable "speed" with specified type int.
          at: GDScript::reload (res://broken.gd:6)
SCRIPT ERROR: Parse Error: Identifier "speeed" not declared in the current scope.
          at: GDScript::reload (res://broken.gd:7)
ERROR: Failed to load script "res://broken.gd" with error "Parse error".
   at: load (modules/gdscript/gdscript_resource_format.cpp:50)
exit code: 1
$ godot --headless --no-header --path cli --check-only --script loop.gd; echo "exit code: $?"
exit code: 0
$ rm cli/broken.gd
```

The exit code is 1 on errors and 0 when the script is valid. The same error appears twice in slightly different words because two analysis passes report it. To check every script of a project, loop over the files (`for f in $(find . -name '*.gd'); do godot --headless --check-only --script "$f" || exit 1; done`), or simply import the project, which also compiles scripts and prints their errors. Scripts that use `class_name` types of the project need the project imported first ([section 9](#step-1-the-project-and-a-moving-ship) explains why).

### Passing your own arguments: `--` and `OS.get_cmdline_user_args()`

Everything after a lone `--` (or `++`) is ignored by the engine and given to your code through `OS.get_cmdline_user_args()`. `OS.get_cmdline_args()` returns the arguments the engine did not consume itself:

```gdscript
# file: cli/args.gd
extends SceneTree
## Parses "--key=value" user arguments into a dictionary.


func _initialize() -> void:
	print("engine args: ", OS.get_cmdline_args())
	print("user args:   ", OS.get_cmdline_user_args())
	var options: Dictionary[String, String] = {}
	for arg: String in OS.get_cmdline_user_args():
		if arg.begins_with("--") and "=" in arg:
			var parts: PackedStringArray = arg.trim_prefix("--").split("=", true, 1)
			options[parts[0]] = parts[1]
		else:
			options[arg.trim_prefix("--")] = "true"
	print("options:     ", options)
	var level: int = options.get("level", "1").to_int()
	print("starting level ", level, " for ", options.get("name", "nobody"))
	quit()
```

```console
$ godot --headless --no-header --path cli --script args.gd -- --level=3 --name=Ada --cheats
engine args: ["--script", "args.gd"]
user args:   ["--level=3", "--name=Ada", "--cheats"]
options:     { "level": "3", "name": "Ada", "cheats": "true" }
starting level 3 for Ada
$ godot --headless --no-header --path cli --script args.gd
engine args: ["--script", "args.gd"]
user args:   []
options:     {  }
starting level 1 for nobody
```

User arguments work in exported games too (`./MyGame.x86_64 -- --level=3`), which makes them the standard way to pass a server port, a test level, or a "bot mode" flag like the one the game in [section 9](#9-your-first-game-spark-runner) uses. In the editor, **Project Settings → Editor → Run → Main Run Args** (`editor/run/main_run_args`) passes arguments when you press F5; write them as on the command line, including the `--`.

### Headless, timing and frame control

| Option | Effect |
|---|---|
| `--headless` | No window, no GPU, no audio (`--display-driver headless --audio-driver Dummy`). For servers, tools, tests. Nodes still run; nothing is drawn. |
| `--quit` / `--quit-after N` | Quit after the first frame, or after N frames (main-loop iterations). A safety net for automated runs: a script that errors before calling `quit()` would otherwise run forever. |
| `--fixed-fps N` | Each frame advances the game clock by exactly 1/N second, and the engine runs as fast as it can instead of in real time. Makes runs deterministic and fast. |
| `--time-scale X` | Multiplies game time (like `Engine.time_scale`). |
| `--max-fps N` | Limits the frame rate (saves power). |
| `--print-fps` | Prints the frame rate once per second. |
| `--frame-delay MS` | Simulates a slow machine by sleeping each frame. |
| `--disable-vsync` | Turns off V-Sync. |
| `--resolution WxH`, `--position X,Y`, `-f`, `-w`, `-m`, `-t` | Window size, position, fullscreen, windowed, maximized, always on top. |
| `--rendering-method`, `--rendering-driver`, `--gpu-index` | [Section 7](#7-renderers-and-rendering-drivers). |
| `--audio-driver Dummy` | No sound without going fully headless. |
| `-l fr` / `--language fr` | Force a locale for testing translations. |
| `--log-file PATH` | Write the log to a specific file. By default games write logs to `user://logs/` (`debug/file_logging/enable_file_logging`, on for desktop). |
| `-v`, `--verbose` / `-q`, `--quiet` / `--no-header` | More output / only errors / no version header line. |

`--fixed-fps` deserves an example, because it turns time-dependent code into reproducible tests. This scene moves a node at 100 pixels per second and prints where it is after one second:

```gdscript
# file: cli/mover.gd
extends Node2D

var elapsed: float = 0.0
var frames: int = 0


func _process(delta: float) -> void:
	position.x += 100.0 * delta
	elapsed += delta
	frames += 1
	if elapsed >= 0.999:
		print("after %d frames of %.4f s: x = %.2f, wall clock: %s" % [
				frames, delta, position.x,
				"fast" if Time.get_ticks_msec() < 900 else "real time"])
		get_tree().quit()
```

```ini
; file: cli/mover.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://mover.gd" id="1"]

[node name="Mover" type="Node2D"]
script = ExtResource("1")
```

```console
$ godot --headless --no-header --path cli --fixed-fps 60 mover.tscn
after 60 frames of 0.0167 s: x = 100.00, wall clock: fast
$ godot --headless --no-header --path cli --fixed-fps 60 --time-scale 2 mover.tscn
after 30 frames of 0.0333 s: x = 100.00, wall clock: fast
$ godot --headless --no-header --path cli --fixed-fps 25 mover.tscn
after 25 frames of 0.0400 s: x = 100.83, wall clock: fast
```

With `--fixed-fps 60` the result is exact: 60 frames of 1/60 s, and the run takes a fraction of a second instead of one second of real time. A normal real-time run gives slightly different numbers every time. With `--time-scale 2`, each frame advances 2/60 s, so one second of game time takes 30 frames. The 25 FPS run is the surprise: it ends 0.83 pixels too far. Godot's *physics jitter fix* (`physics/common/physics_jitter_fix`, default 0.5) nudges each process delta to keep frames in step with the 60 Hz physics ticks, and 25 does not divide 60. For deterministic tests, use a frame rate equal to the physics rate (or set the jitter fix to 0).

`--print-fps` is the opposite tool: it measures real performance. It prints the frame rate about once per second (the exact count and values vary from run to run, so the output below uses wildcards). This runs an empty scene for 300 frames, capped at 60 FPS:

```ini
; file: cli/idle.tscn
[gd_scene format=3]

[node name="Idle" type="Node"]
```

```console
$ godot --headless --no-header --path cli --print-fps --max-fps 60 --quit-after 300 idle.tscn
...
Project FPS: <any>
...
```

In the editor, the same number is in **Debugger → Monitors**, and in the 2D and 3D viewports under *View → View Frametime* (2D gained it in 4.8).

### Importing: `--import`

`--import` starts the editor, waits until every asset is imported (and scripts with `class_name` are registered), then quits. It is the first step of every CI job and of every fresh clone that you want to run without opening the editor. It prints progress bars; `--quiet` keeps only errors:

```console
$ (godot --headless --path cli --import; true) 2>&1 | grep loading_editor_layout | tail -n 3
[   0% ] loading_editor_layout | Loading editor layout...
[  16% ] loading_editor_layout | Loading docks...
[ DONE ] loading_editor_layout
```

> **Why `(godot ... --import; true)`?** Godot 4.8.0's headless editor sometimes crashes while it shuts down after `--import` has finished its work: it prints `ERROR: Parameter "singleton" is null.` (from `is_cmdline_mode`) and then the shell reports `Aborted (core dumped)`. The imported files and the class cache are complete by then. So the commands in this guide run the import in a subshell that ignores its exit status. In your own scripts and CI jobs, check the result (for example that `.godot/imported/` or `.godot/global_script_class_cache.cfg` exists) instead of the exit code; [guide 14](14-export-debugging-performance-and-testing.md) shows this in a CI pipeline.

### Recording a run: `--write-movie`

**Movie Maker mode** renders every frame to a file at a fixed frame rate, no matter how slow the rendering is, which gives perfectly smooth trailers and makes visual bugs reproducible. The format follows the extension: `.avi` (MJPEG video plus WAV audio), `.png` (one PNG per frame, numbered), or other formats provided by plugins. It needs a real renderer (not `--headless`). The game of [section 9](#run-it-for-real-a-recorded-frame) uses it to produce the picture of the game. In the editor, the film-reel button at the right of the run bar toggles Movie Maker mode for the next run, and *Project Settings → Editor → Movie Writer* sets the default file and FPS. Useful companions: `--fixed-fps` (the movie FPS; forced on by `--write-movie`), `--quit-after N` (number of frames), `--disable-vsync` (faster). `Engine.get_write_movie_path()` tells the game that it is being recorded, so it can hide debug overlays.

### Generating documentation: `--doctool`

`--doctool DIR` writes the engine's class reference as XML files (one per class). That is how the API reference used for this series was produced, and it is the only way to get the exact API of a custom engine build. Combined with `--gdscript-docs`, it instead generates XML documentation from the `##` documentation comments of your own scripts:

```gdscript
# file: cli/lib/health.gd
class_name Health
extends Node
## Tracks hit points and reports death.
##
## Add it as a child of anything that can be damaged.

## Emitted once when [member current] reaches zero.
signal died

## Maximum hit points.
@export var max_hp: int = 10
## Current hit points.
var current: int = 10


## Removes [param amount] hit points. Returns the remaining hit points.
func damage(amount: int) -> int:
	current = maxi(current - amount, 0)
	if current == 0:
		died.emit()
	return current
```

```console
$ mkdir -p cli/docs
$ godot --headless --no-header --path cli --doctool docs --gdscript-docs res://lib
$ cat cli/docs/Health.xml
<?xml version="1.0" encoding="UTF-8" ?>
<class name="Health" inherits="Node" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="https://raw.githubusercontent.com/godotengine/godot/master/doc/class.xsd">
	<brief_description>
		Tracks hit points and reports death.
	</brief_description>
	<description>
		Add it as a child of anything that can be damaged.
	</description>
	<tutorials>
	</tutorials>
	<methods>
		<method name="damage">
			<return type="int" />
			<param index="0" name="amount" type="int" />
			<description>
				Removes [param amount] hit points. Returns the remaining hit points.
			</description>
		</method>
	</methods>
	<members>
		<member name="max_hp" type="int" setter="" getter="" default="10">
			Maximum hit points.
		</member>
		<member name="current" type="int" setter="" getter="" default="10">
			Current hit points.
		</member>
	</members>
	<signals>
		<signal name="died">
			<description>
				Emitted once when [member current] reaches zero.
			</description>
		</signal>
	</signals>
</class>
$ mkdir -p engine_api && cd engine_api && godot --headless --no-header --doctool . > /dev/null && find . -name '*.xml' | wc -l && ls doc/classes | head -n 3
1109
@GlobalScope.xml
AABB.xml
AESContext.xml
$ rm -rf engine_api
```

The XML uses the same BBCode-like markup (`[member current]`, `[param amount]`) as the built-in help, which shows your documented scripts in **Search Help** (F1) next to the engine classes. [Guide 03](03-gdscript.md) covers documentation comments. Related options: `--dump-extension-api` writes `extension_api.json` for GDExtension bindings, `--dump-gdextension-interface` writes the C header ([guide 13](13-csharp-gdextension-and-editor-plugins.md)).

### Exporting from the command line

Exports use the presets in `export_presets.cfg`, which you normally create with **Project → Export…** ([guide 14](14-export-debugging-performance-and-testing.md)). The file is plain text. A minimal Linux preset looks like this:

```ini
; file: cli/export_presets.cfg
[preset.0]

name="Linux"
platform="Linux"
runnable=true
export_filter="all_resources"
include_filter=""
exclude_filter="docs/*"
export_path="build/game.x86_64"

[preset.0.options]

binary_format/architecture="x86_64"
```

`--export-release PRESET PATH` builds the full game (the export template plus the data), `--export-debug` a debug build, and `--export-pack PRESET file.pck` only the **data pack**, without an executable. A pack can be run by any Godot binary of the same version with `--main-pack`, which shows what an exported game really is: an engine executable plus a `.pck` with your project's imported, converted files:

```console
$ cd cli
$ printf '[gd_scene format=3]\n\n[ext_resource type="Script" path="res://mover.gd" id="1"]\n\n[node name="Mover" type="Node2D"]\nscript = ExtResource("1")\n' > main.tscn
$ printf '\n[application]\nrun/main_scene="res://main.tscn"\n' >> project.godot
$ mkdir -p build && godot --headless --path . --export-pack "Linux" build/game.pck 2>&1 | grep -o 'Storing File: .*'
Storing File: res://lib/health.gdc
Storing File: res://args.gdc
Storing File: res://exit_code.gdc
Storing File: res://.godot/exported/133200997/export-ec180281cfbcb7ab8e8973dc7749cd0c-idle.scn
Storing File: res://loop.gdc
Storing File: res://.godot/exported/133200997/export-3070c538c03ee49b7677ff960a3f5195-main.scn
Storing File: res://mover.gdc
Storing File: res://.godot/exported/133200997/export-573a78e32cb04ecfb020f11b6136c847-mover.scn
Storing File: res://lib/health.gd.remap
Storing File: res://args.gd.remap
Storing File: res://exit_code.gd.remap
Storing File: res://idle.tscn.remap
Storing File: res://loop.gd.remap
Storing File: res://main.tscn.remap
Storing File: res://mover.gd.remap
Storing File: res://mover.tscn.remap
Storing File: res://.godot/global_script_class_cache.cfg
Storing File: res://.godot/uid_cache.bin
Storing File: res://project.binary
$ ls build
game.pck
$ cd .. && godot --headless --no-header --main-pack cli/build/game.pck --fixed-fps 60
after 60 frames of 0.0167 s: x = 100.00, wall clock: fast
```

The list of stored files shows what exporting does to a project. Scripts are stored as `.gdc` files (GDScript in a compact binary token form) with a `.gd.remap` file redirecting the original path to them; the text scene became a binary `.scn` under `.godot/exported/` with a `.tscn.remap`; `project.godot` became `project.binary`; the UID and class caches travel along; and `export_presets.cfg`, `docs/` (excluded by the preset's `exclude_filter`) and other non-resource files stayed out. The pack ran from another folder, without the project: everything it needed was inside `game.pck`. (The `printf … >> project.godot` added a second `[application]` section; Godot merges duplicate sections, but the editor would tidy that up on the next save.) Exporting full executables, the debug/release difference, PCK encryption, patches and per-platform details are in [guide 14](14-export-debugging-performance-and-testing.md).

### Other options worth knowing

| Option | Use |
|---|---|
| `-d`, `--debug` | Run with the local command-line debugger: breakpoints and errors stop in the terminal (type `help` there). |
| `-b`, `--breakpoints res://player.gd:12,res://enemy.gd:40` | Set breakpoints from the command line. |
| `--remote-debug tcp://127.0.0.1:6007` | Connect to an editor's debugger (this is what the editor passes to the game it starts). |
| `--debug-collisions`, `--debug-paths`, `--debug-navigation`, `--debug-avoidance` | The *Debug* menu toggles. |
| `--recovery-mode` | Open the editor without tool scripts, plugins and GDExtensions. |
| `--editor-pseudolocalization` | Show the editor itself pseudolocalized, to test plugin UIs for untranslated text. |
| `--lsp-port`, `--dap-port`, `--debug-server` | Ports of the language server, debug adapter and debug server of the editor. |
| `--convert-3to4`, `--validate-conversion-3to4` | Convert a Godot 3 project (or preview what would change). |
| `--build-solutions` | Build the C# solution (.NET build). |
| `--install-android-build-template` | Install the Gradle template before an Android export. |
| `--benchmark`, `--benchmark-file` | Print or save startup timing. |
| `--single-threaded-scene` | Disable threaded node processing groups, for debugging. |

Compared with 4.7.2, the 4.8 help lists four new options: `-q` as a short form of `--quiet`, `--skip-breakpoints` (ignore breakpoints when a debugger is connected), `--clear-shader-cache` (rebuild the shader cache at launch) and `--debug-mute-audio` (mute the game's audio).

---

## 9. Your first game: Spark Runner

Time to build a complete game. **Spark Runner** is a small top-down arcade game: you steer a ship around an arena, collect spinning yellow sparks, and avoid red drones that chase you. A new drone arrives every few seconds and each spark makes new drones faster. Touch a drone and the game is over; press R to play again.

The game uses no image or sound files: every shape is a `Polygon2D` or drawn with `_draw()`. Every file is shown in full, as text. In the editor you would build the same scenes by clicking (the steps are described along the way), but writing them by hand once is the best way to understand what the editor saves. To prove that the game works, it gets an **autopilot**: a bot that plays through the same input actions a human uses, so the whole game can run headless and print what happened.

This is the finished game, recorded with `--write-movie` at the end of this section:

![Spark Runner: a blue ship, yellow sparks, red drones and the score in the top-left corner](images/01-spark-runner.png)

The plan, as a scene tree:

```text
Main (Node2D, main.gd)          the rules: spawning, score, game over, restart
├── Sparks (Node2D)             container for spark instances (spark.tscn)
├── Drones (Node2D)             container for drone instances (drone.tscn)
├── Player (player.tscn)        Area2D + Polygon2D + CollisionShape2D, player.gd
├── DroneTimer (Timer)          spawns a drone every 4 seconds
└── HUD (hud.tscn)              CanvasLayer with two Labels, hud.gd
```

Each game object is its own scene: `player.tscn`, `spark.tscn`, `drone.tscn` and `hud.tscn` are instanced into `main.tscn` (the player and the HUD once, in the file; sparks and drones many times, from code). Objects communicate the Godot way: the player **emits signals** (`spark_collected`, `hit`) and `Main` **reacts**; the player knows nothing about score or game over.

### Step 1: the project and a moving ship

First the project file. Besides the name and the main scene, it sets a 640×360 game resolution shown in a 1280×720 window, the background color, the Compatibility renderer (a 2D game this simple runs everywhere with it), and the **input actions**:

```ini
; file: spark_runner/project.godot
config_version=5

[application]

config/name="G01 Spark Runner"
run/main_scene="res://main.tscn"
config/features=PackedStringArray("4.8")

[display]

window/size/viewport_width=640
window/size/viewport_height=360
window/size/window_width_override=1280
window/size/window_height_override=720
window/stretch/mode="canvas_items"

[input]

move_left={"deadzone": 0.2, "events": [Object(InputEventKey,"device":-1,"physical_keycode":65), Object(InputEventKey,"device":-1,"physical_keycode":4194319)]}
move_right={"deadzone": 0.2, "events": [Object(InputEventKey,"device":-1,"physical_keycode":68), Object(InputEventKey,"device":-1,"physical_keycode":4194321)]}
move_up={"deadzone": 0.2, "events": [Object(InputEventKey,"device":-1,"physical_keycode":87), Object(InputEventKey,"device":-1,"physical_keycode":4194320)]}
move_down={"deadzone": 0.2, "events": [Object(InputEventKey,"device":-1,"physical_keycode":83), Object(InputEventKey,"device":-1,"physical_keycode":4194322)]}
restart={"deadzone": 0.2, "events": [Object(InputEventKey,"device":-1,"physical_keycode":82), Object(InputEventKey,"device":-1,"physical_keycode":4194309)]}

[rendering]

renderer/rendering_method="gl_compatibility"
environment/defaults/default_clear_color=Color(0.07, 0.08, 0.13, 1)
```

**Input actions** give names to inputs: the game asks "is `move_left` pressed?" instead of "is the A key pressed?", so players can remap keys and a gamepad can be added later without touching the code. In the editor, they are made in **Project Settings → Input Map**: type a name, *Add*, then the **+** button next to the action and press the key. The editor then stores each event as an `Object(…)` with all of its properties. The hand-written form above lists only the properties that matter; the others keep their defaults:

- `physical_keycode` is a key by its **position** on a US QWERTY keyboard: 65 is `KEY_A`, 68 `KEY_D`, 87 `KEY_W`, 83 `KEY_S`, 82 `KEY_R`, and 4194319–4194322 are `KEY_LEFT`, `KEY_UP`, `KEY_RIGHT`, `KEY_DOWN`; 4194309 is `KEY_ENTER`. Physical keys mean WASD stays in the same place on French AZERTY or German QWERTZ keyboards. (Use `keycode` instead for keys whose *label* matters, like "press I for inventory".)
- `"device": -1` means any device.
- `deadzone` matters for analog sticks: below 0.2 the action counts as released.

The editor writes the same events much more verbosely. **Changed in 4.8:** objects inside text files are written with **one property per line**, which makes diffs of input maps readable:

```text
move_left={
"deadzone": 0.2,
"events": [Object(InputEventKey,
"resource_local_to_scene": false,
"resource_name": "",
"device": -1,
"window_id": 0,
"alt_pressed": false,
...
"physical_keycode": 65,
...
"script": null
)]
}
```

Now the player. A ship that collects things and touches enemies only needs to *detect overlaps*, not to be pushed around by physics, so it is an `Area2D`: an invisible region that reports when other areas enter it. Its children give it a shape for detection (`CollisionShape2D` with a `CircleShape2D`) and a look (`Polygon2D`, an arrow pointing right):

```ini
; file: spark_runner/player.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://player.gd" id="1"]

[sub_resource type="CircleShape2D" id="CircleShape2D_1"]
radius = 10.0

[node name="Player" type="Area2D"]
script = ExtResource("1")

[node name="Body" type="Polygon2D" parent="."]
color = Color(0.35, 0.8, 1, 1)
polygon = PackedVector2Array(14, 0, -10, -10, -5, 0, -10, 10)

[node name="CollisionShape2D" type="CollisionShape2D" parent="."]
shape = SubResource("CircleShape2D_1")

[connection signal="area_entered" from="." to="." method="_on_area_entered"]
```

How to read a `.tscn` file ([guide 04](04-resources-data-and-saving.md) has the full format):

- `[gd_scene format=3]` is the header; `format=3` is the Godot 4 text format. Scenes saved by the editor also have a `uid` here.
- `[ext_resource]` declares a file the scene uses (here the script), with a local `id`.
- `[sub_resource]` declares a resource stored *inside* the scene (here the circle shape).
- `[node]` sections build the tree. The first node has no `parent` and is the root; `parent="."` means "child of the root"; deeper nodes use paths like `parent="Body"`. Below each header are the properties that differ from the defaults.
- `[connection]` connects a signal: when the root's `area_entered` fires, call `_on_area_entered` on the root. In the editor you make this in the **Signals** tab: double-click `area_entered`, pick the node, accept the method name.

In the editor: *Scene → New Scene*, *Other Node* → `Area2D`, rename it `Player`; add a `Polygon2D` child and draw the points in the 2D view (or type them in the Inspector); add a `CollisionShape2D` and choose *New CircleShape2D* in its `Shape` property; attach a script with the scroll button; *Scene → Save Scene* as `player.tscn`.

The script:

```gdscript
# file: spark_runner/player.gd
class_name Player
extends Area2D
## The ship the player steers. It reports what it touches with signals.

signal spark_collected(spark: Area2D)
signal hit

@export var speed: float = 180.0

var active: bool = true
var arena: Rect2 = Rect2(0, 0, 640, 360)


func _physics_process(delta: float) -> void:
	if not active:
		return
	var direction: Vector2 = Input.get_vector("move_left", "move_right", "move_up", "move_down")
	position += direction * speed * delta
	position = position.clamp(arena.position, arena.end)
	if direction != Vector2.ZERO:
		rotation = direction.angle()


func _on_area_entered(area: Area2D) -> void:
	if not active:
		return
	if area.is_in_group("sparks"):
		spark_collected.emit(area)
	elif area.is_in_group("drones"):
		hit.emit()
```

Line by line, what matters for a first game:

- `class_name Player` registers a **global class**: other scripts can use `Player` as a type. `extends Area2D` says which node type this script extends; the script *is* that node.
- `signal` declares the events this node emits. Other nodes connect to them.
- `@export` shows `speed` in the Inspector (you saw it as *Speed 180.0* in the editor screenshot of [section 4](#4-a-tour-of-the-editor)), so it can be tuned per instance without code.
- `_physics_process(delta)` runs at a fixed 60 times per second; `delta` is the time since the last call (1/60 s). Multiplying by `delta` makes the speed "pixels per second" regardless of frame rate.
- `Input.get_vector()` combines four actions into one direction vector of length at most 1, so diagonal movement is not faster than straight movement.
- `is_in_group()` identifies what we touched. Groups are tags on nodes; sparks and drones add themselves to theirs.

The main scene, for now, holds only the player:

```ini
; file: spark_runner/main.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://main.gd" id="1"]
[ext_resource type="PackedScene" path="res://player.tscn" id="2"]

[node name="Main" type="Node2D"]
script = ExtResource("1")

[node name="Player" parent="." instance=ExtResource("2")]
position = Vector2(320, 180)
```

`instance=ExtResource("2")` makes the node an **instance** of `player.tscn`; the `position` line overrides one property of that instance. In the editor, you drag `player.tscn` from the FileSystem dock into the scene.

```gdscript
# file: spark_runner/main.gd
extends Node2D
## Step 1: the arena and the player.

const ARENA: Rect2 = Rect2(16, 16, 608, 328)

@onready var player: Player = $Player


func _ready() -> void:
	player.arena = ARENA
	if "--bot" in OS.get_cmdline_user_args():
		var bot: Node = preload("res://bot.gd").new()
		bot.name = "Bot"
		add_child(bot)


func _draw() -> void:
	draw_rect(ARENA, Color(0.3, 0.35, 0.5), false, 2.0)
```

`$Player` is shorthand for `get_node("Player")`, and `@onready` delays the assignment until the node is ready (children exist then). `_draw()` is called once to draw the arena border; [guide 05](05-2d.md) covers custom drawing. When the game is started with `-- --bot`, `Main` adds a bot node. For step 1 the "bot" is a simple test driver that holds *right* and *down*, exactly as if a player held D and S:

```gdscript
# file: spark_runner/bot.gd
extends Node
## Step 1 test driver: holds "right" and "down" and reports where the ship goes.

var frames: int = 0

@onready var player: Node2D = get_parent().get_node("Player")


func _ready() -> void:
	Input.action_press("move_right")
	Input.action_press("move_down")


func _physics_process(_delta: float) -> void:
	frames += 1
	if frames == 60 or frames == 180:
		print("after %d frames: player at %s" % [frames, player.position.snapped(Vector2(0.01, 0.01))])
	if frames == 180:
		get_tree().quit()
```

`Input.action_press()` makes the engine believe the action is held, through the same input system that real keys go through. Now run it. A first, very common surprise:

```console
$ godot --headless --no-header --path spark_runner --fixed-fps 60 --quit-after 300 -- --bot
SCRIPT ERROR: Parse Error: Could not find type "Player" in the current scope.
          at: GDScript::reload (res://main.gd:7)
ERROR: Failed to load script "res://main.gd" with error "Parse error".
   at: load (modules/gdscript/gdscript_resource_format.cpp:50)
```

`Player` is unknown because **global classes are registered by the editor**: when it scans the project it writes every `class_name` into `.godot/global_script_class_cache.cfg`, and running a project reads that file. A project that was never opened in the editor (a fresh clone, a CI checkout, or files you just wrote) has no cache yet. The fix is to import once (`--import`, or open the project in the editor), and again whenever you add or rename a `class_name`. (`--quit-after 300` is the safety net that ended this broken run; without it, a game whose script failed to load never quits.)

```console
$ (godot --headless --path spark_runner --import --quiet; true) >/dev/null 2>&1
$ godot --headless --no-header --path spark_runner --fixed-fps 60 --quit-after 300 -- --bot
after 60 frames: player at (447.28, 307.28)
after 180 frames: player at (624.0, 344.0)
```

After one second the ship moved 127.28 pixels on each axis: 180 × 1/√2, because `get_vector()` normalized the diagonal. After three seconds it is stuck at the arena's bottom-right corner (16 + 608 = 624, 16 + 328 = 344) because of `clamp()`.

### Step 2: sparks and a score

A spark is another `Area2D`, drawn with `_draw()` as a four-pointed star:

```ini
; file: spark_runner/spark.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://spark.gd" id="1"]

[sub_resource type="CircleShape2D" id="CircleShape2D_1"]
radius = 8.0

[node name="Spark" type="Area2D"]
script = ExtResource("1")

[node name="CollisionShape2D" type="CollisionShape2D" parent="."]
shape = SubResource("CircleShape2D_1")
```

```gdscript
# file: spark_runner/spark.gd
extends Area2D
## A collectible spark: a spinning yellow star drawn with _draw().

const POINTS: int = 4
const OUTER: float = 9.0
const INNER: float = 3.5


func _ready() -> void:
	add_to_group("sparks")


func _process(delta: float) -> void:
	rotation += 3.0 * delta


func _draw() -> void:
	var star := PackedVector2Array()
	for i: int in POINTS * 2:
		var radius: float = OUTER if i % 2 == 0 else INNER
		star.append(Vector2.from_angle(TAU * i / (POINTS * 2)) * radius)
	draw_colored_polygon(star, Color(1.0, 0.85, 0.2))
```

`_draw()` runs once and its result is cached; rotating the node rotates the cached drawing for free (call `queue_redraw()` when the drawing itself must change). `_process(delta)` runs every rendered frame and is the place for visual-only animation; `_physics_process` is for gameplay that must run at a fixed rate. [Guide 02](02-nodes-scenes-and-scene-tree.md) explains the difference in depth.

`Main` now keeps three sparks on screen, counts the score, and needs random positions. The random generator gets a fixed **seed** when one is passed on the command line, so automated runs are repeatable:

```ini
; file: spark_runner/main.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://main.gd" id="1"]
[ext_resource type="PackedScene" path="res://player.tscn" id="2"]

[node name="Main" type="Node2D"]
script = ExtResource("1")

[node name="Sparks" type="Node2D" parent="."]

[node name="Player" parent="." instance=ExtResource("2")]
position = Vector2(320, 180)
```

```gdscript
# file: spark_runner/main.gd
extends Node2D
## Step 2: sparks to collect and a score.

const SPARK_SCENE: PackedScene = preload("res://spark.tscn")
const ARENA: Rect2 = Rect2(16, 16, 608, 328)
const SPARKS_ON_SCREEN: int = 3

var score: int = 0
var rng: RandomNumberGenerator = RandomNumberGenerator.new()

@onready var player: Player = $Player
@onready var sparks: Node2D = $Sparks


func _ready() -> void:
	player.arena = ARENA
	player.spark_collected.connect(_on_player_spark_collected)
	var args: PackedStringArray = OS.get_cmdline_user_args()
	for arg: String in args:
		if arg.begins_with("--seed="):
			rng.seed = int(arg.trim_prefix("--seed="))
	if "--bot" in args:
		var bot: Node = preload("res://bot.gd").new()
		bot.name = "Bot"
		add_child(bot)
	for i: int in SPARKS_ON_SCREEN:
		_spawn_spark()


func _draw() -> void:
	draw_rect(ARENA, Color(0.3, 0.35, 0.5), false, 2.0)


func _random_point_away_from_player(min_distance: float) -> Vector2:
	var point: Vector2
	while true:
		point = Vector2(
				rng.randf_range(ARENA.position.x + 20, ARENA.end.x - 20),
				rng.randf_range(ARENA.position.y + 20, ARENA.end.y - 20))
		if point.distance_to(player.position) >= min_distance:
			break
	return point


func _spawn_spark() -> void:
	var spark: Area2D = SPARK_SCENE.instantiate()
	spark.position = _random_point_away_from_player(60.0)
	sparks.add_child(spark)


func _on_player_spark_collected(spark: Area2D) -> void:
	spark.queue_free()
	score += 1
	print("spark %d collected at frame %d" % [score, Engine.get_physics_frames()])
	_spawn_spark.call_deferred()
```

The new ideas:

- `preload()` loads the spark scene when the script is compiled; `SPARK_SCENE.instantiate()` creates a new copy of its node tree, and `add_child()` puts it in the game. This is how every bullet, enemy and pickup in every Godot game is created.
- `player.spark_collected.connect(...)` connects the signal from code (instead of a `[connection]` line). The method receives the signal's argument, the spark.
- `queue_free()` deletes the spark safely at the end of the frame. Never `free()` a node in the middle of a physics callback.
- `call_deferred()` postpones `_spawn_spark()` until the end of the frame. Adding a new `Area2D` while the physics engine is reporting overlaps ("flushing queries") is not allowed; Godot would print an error telling you to use `call_deferred`.

The bot for step 2 steers toward the nearest spark and stops after five:

```gdscript
# file: spark_runner/bot.gd
extends Node
## Step 2 autopilot: flies to the nearest spark, quits after five.

@onready var main: Node2D = get_parent()


func _physics_process(_delta: float) -> void:
	if main.score >= 5:
		get_tree().quit()
		return
	var me: Vector2 = main.player.position
	var target: Vector2 = me
	for spark: Node2D in main.sparks.get_children():
		if me.distance_to(spark.position) < me.distance_to(target) or target == me:
			target = spark.position
	var direction: Vector2 = me.direction_to(target)
	_set_axis(&"move_left", &"move_right", direction.x)
	_set_axis(&"move_up", &"move_down", direction.y)


func _set_axis(negative: StringName, positive: StringName, value: float) -> void:
	Input.action_release(negative)
	Input.action_release(positive)
	if value < 0.0:
		Input.action_press(negative, -value)
	elif value > 0.0:
		Input.action_press(positive, value)
```

`Input.action_press(action, strength)` takes a strength between 0 and 1, like an analog stick; `get_vector()` uses those strengths, so the bot can fly in any direction, not only in eight. `&"move_left"` is a `StringName` literal, the type Godot uses for action names (a plain string works too, but is converted every call).

```console
$ godot --headless --no-header --path spark_runner --fixed-fps 60 --quit-after 3000 -- --bot --seed=7
spark 1 collected at frame 20
spark 2 collected at frame 85
spark 3 collected at frame 105
spark 4 collected at frame 131
spark 5 collected at frame 210
```

### Step 3: drones and game over

Drones are red squares that drift toward a target, faster as the score grows:

```ini
; file: spark_runner/drone.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://drone.gd" id="1"]

[sub_resource type="RectangleShape2D" id="RectangleShape2D_1"]
size = Vector2(18, 18)

[node name="Drone" type="Area2D"]
script = ExtResource("1")

[node name="Body" type="Polygon2D" parent="."]
color = Color(1, 0.3, 0.35, 1)
polygon = PackedVector2Array(-9, -9, 9, -9, 9, 9, -9, 9)

[node name="CollisionShape2D" type="CollisionShape2D" parent="."]
shape = SubResource("RectangleShape2D_1")
```

```gdscript
# file: spark_runner/drone.gd
extends Area2D
## An enemy drone that drifts toward its target.

@export var speed: float = 60.0

var target: Node2D


func _ready() -> void:
	add_to_group("drones")


func _physics_process(delta: float) -> void:
	if target == null:
		return
	position = position.move_toward(target.position, speed * delta)
	$Body.rotation += 2.0 * delta
```

`Main` gets a `Drones` container and a `Timer` node that spawns a drone every four seconds. A `Timer` counts down and emits `timeout`; it is a node, so it pauses with the game and is freed with the scene. When the player is hit, the game stops: the player is deactivated, the timer stopped, and the drones frozen with `process_mode`:

```ini
; file: spark_runner/main.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://main.gd" id="1"]
[ext_resource type="PackedScene" path="res://player.tscn" id="2"]

[node name="Main" type="Node2D"]
script = ExtResource("1")

[node name="Sparks" type="Node2D" parent="."]

[node name="Drones" type="Node2D" parent="."]

[node name="Player" parent="." instance=ExtResource("2")]
position = Vector2(320, 180)

[node name="DroneTimer" type="Timer" parent="."]
wait_time = 4.0
```

```gdscript
# file: spark_runner/main.gd
extends Node2D
## Step 3: drones and game over.

const SPARK_SCENE: PackedScene = preload("res://spark.tscn")
const DRONE_SCENE: PackedScene = preload("res://drone.tscn")
const ARENA: Rect2 = Rect2(16, 16, 608, 328)
const SPARKS_ON_SCREEN: int = 3

var score: int = 0
var is_game_over: bool = false
var rng: RandomNumberGenerator = RandomNumberGenerator.new()

@onready var player: Player = $Player
@onready var sparks: Node2D = $Sparks
@onready var drones: Node2D = $Drones
@onready var drone_timer: Timer = $DroneTimer


func _ready() -> void:
	player.arena = ARENA
	player.spark_collected.connect(_on_player_spark_collected)
	player.hit.connect(_on_player_hit)
	drone_timer.timeout.connect(_spawn_drone)
	var args: PackedStringArray = OS.get_cmdline_user_args()
	for arg: String in args:
		if arg.begins_with("--seed="):
			rng.seed = int(arg.trim_prefix("--seed="))
	if "--bot" in args:
		var bot: Node = preload("res://bot.gd").new()
		bot.name = "Bot"
		add_child(bot)
	for i: int in SPARKS_ON_SCREEN:
		_spawn_spark()
	_spawn_drone()
	drone_timer.start()


func _draw() -> void:
	draw_rect(ARENA, Color(0.3, 0.35, 0.5), false, 2.0)


func _random_point_away_from_player(min_distance: float) -> Vector2:
	var point: Vector2
	while true:
		point = Vector2(
				rng.randf_range(ARENA.position.x + 20, ARENA.end.x - 20),
				rng.randf_range(ARENA.position.y + 20, ARENA.end.y - 20))
		if point.distance_to(player.position) >= min_distance:
			break
	return point


func _spawn_spark() -> void:
	var spark: Area2D = SPARK_SCENE.instantiate()
	spark.position = _random_point_away_from_player(60.0)
	sparks.add_child(spark)


func _spawn_drone() -> void:
	var drone: Area2D = DRONE_SCENE.instantiate()
	drone.position = _random_point_away_from_player(200.0)
	drone.speed = 55.0 + 3.0 * score
	drone.target = player
	drones.add_child(drone)


func _on_player_spark_collected(spark: Area2D) -> void:
	spark.queue_free()
	score += 1
	_spawn_spark.call_deferred()


func _on_player_hit() -> void:
	is_game_over = true
	player.active = false
	drone_timer.stop()
	drones.process_mode = Node.PROCESS_MODE_DISABLED
	print("Game over: %d sparks at %.1f s" % [score, Engine.get_physics_frames() / 60.0])
```

`process_mode = PROCESS_MODE_DISABLED` on the `Drones` container stops `_physics_process` for all its children at once, because children inherit the process mode of their parent by default. This is a small version of what `get_tree().paused` does for the whole game ([guide 02](02-nodes-scenes-and-scene-tree.md)).

The step 3 bot also steers away from drones within 90 pixels, a simple "steering behavior": the direction to the nearest spark plus a push away from each close drone, stronger the closer the drone is ([guide 11](11-input-navigation-and-ai.md) covers steering and AI). It quits when the game is over:

```gdscript
# file: spark_runner/bot.gd
extends Node
## Step 3 autopilot: seeks sparks, avoids drones, quits at game over.

@onready var main: Node2D = get_parent()


func _physics_process(_delta: float) -> void:
	if main.is_game_over:
		get_tree().quit()
		return
	var direction: Vector2 = _desired_direction()
	_set_axis(&"move_left", &"move_right", direction.x)
	_set_axis(&"move_up", &"move_down", direction.y)


func _desired_direction() -> Vector2:
	var me: Vector2 = main.player.position
	var goal := Vector2.ZERO
	var nearest: float = INF
	for spark: Node2D in main.sparks.get_children():
		var distance: float = me.distance_to(spark.position)
		if distance < nearest:
			nearest = distance
			goal = me.direction_to(spark.position)
	for drone: Node2D in main.drones.get_children():
		var away: Vector2 = me - drone.position
		if away.length() < 90.0:
			goal += away.normalized() * (90.0 - away.length()) / 30.0
	return goal.normalized()


func _set_axis(negative: StringName, positive: StringName, value: float) -> void:
	Input.action_release(negative)
	Input.action_release(positive)
	if value < 0.0:
		Input.action_press(negative, -value)
	elif value > 0.0:
		Input.action_press(positive, value)
```

```console
$ godot --headless --no-header --path spark_runner --fixed-fps 60 --quit-after 20000 -- --bot --seed=7
Game over: 16 sparks at 25.6 s
$ godot --headless --no-header --path spark_runner --fixed-fps 60 --quit-after 20000 -- --bot --seed=1
Game over: 21 sparks at 22.3 s
```

Different seeds, different games, but each seed always gives the same game: the random generator is seeded, the frame rate is fixed, and the physics engine is deterministic within one build on one machine. That repeatability is what makes a bot useful as a test: change the code, run the same seeds, compare.

### Step 4: a HUD, the game-over screen and restart

The **HUD** (heads-up display) shows the score and the game-over message. User interface nodes (`Control`s such as `Label`) are positioned with **anchors** and **offsets**, relative to the screen rather than to the game world. Putting them under a `CanvasLayer` draws them on top of the game and keeps them in place even if a camera moves:

```ini
; file: spark_runner/hud.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://hud.gd" id="1"]

[node name="HUD" type="CanvasLayer"]
script = ExtResource("1")

[node name="ScoreLabel" type="Label" parent="."]
unique_name_in_owner = true
offset_left = 24.0
offset_top = 20.0
offset_right = 200.0
offset_bottom = 43.0
text = "Sparks: 0"

[node name="MessageLabel" type="Label" parent="."]
unique_name_in_owner = true
visible = false
anchors_preset = 8
anchor_left = 0.5
anchor_top = 0.5
anchor_right = 0.5
anchor_bottom = 0.5
offset_left = -150.0
offset_top = -40.0
offset_right = 150.0
offset_bottom = 40.0
grow_horizontal = 2
grow_vertical = 2
horizontal_alignment = 1
vertical_alignment = 1
text = "GAME OVER"
```

`anchors_preset = 8` is the *Center* preset of the editor's anchor menu: all four anchors at 0.5 (the middle of the screen) and offsets of ±150 and ±40 pixels around it. `unique_name_in_owner = true` is the editor's *Access as Unique Name*: the script can find the node as `%MessageLabel` wherever it is in the scene. [Guide 09](09-ui-and-localization.md) covers anchors, containers and themes.

```gdscript
# file: spark_runner/hud.gd
class_name Hud
extends CanvasLayer
## Score display and the game-over message.

@onready var _score_label: Label = %ScoreLabel
@onready var _message_label: Label = %MessageLabel


func set_score(value: int) -> void:
	_score_label.text = "Sparks: %d" % value


func show_message(text: String) -> void:
	_message_label.text = text
	_message_label.show()


func hide_message() -> void:
	_message_label.hide()
```

The final main scene adds the HUD instance. Note how small it is: the scene describes *structure*, the scripts describe *behavior*:

```ini
; file: spark_runner/main.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://main.gd" id="1"]
[ext_resource type="PackedScene" path="res://player.tscn" id="2"]
[ext_resource type="PackedScene" path="res://hud.tscn" id="3"]

[node name="Main" type="Node2D"]
script = ExtResource("1")

[node name="Sparks" type="Node2D" parent="."]

[node name="Drones" type="Node2D" parent="."]

[node name="Player" parent="." instance=ExtResource("2")]
position = Vector2(320, 180)

[node name="DroneTimer" type="Timer" parent="."]
wait_time = 4.0

[node name="HUD" parent="." instance=ExtResource("3")]
```

The final `main.gd` moves the setup into `new_game()`, so that the same function starts the first game and every restart. Restart listens for the `restart` action in `_unhandled_input()`, the input callback that receives events no UI element consumed:

```gdscript
# file: spark_runner/main.gd
extends Node2D
## Game rules: spawns sparks and drones, keeps the score, handles game over.

const SPARK_SCENE: PackedScene = preload("res://spark.tscn")
const DRONE_SCENE: PackedScene = preload("res://drone.tscn")
const ARENA: Rect2 = Rect2(16, 16, 608, 328)
const SPARKS_ON_SCREEN: int = 3

var score: int = 0
var is_game_over: bool = false
var rng: RandomNumberGenerator = RandomNumberGenerator.new()

@onready var player: Player = $Player
@onready var sparks: Node2D = $Sparks
@onready var drones: Node2D = $Drones
@onready var drone_timer: Timer = $DroneTimer
@onready var hud: Hud = $HUD


func _ready() -> void:
	player.arena = ARENA
	player.spark_collected.connect(_on_player_spark_collected)
	player.hit.connect(_on_player_hit)
	drone_timer.timeout.connect(_spawn_drone)
	var args: PackedStringArray = OS.get_cmdline_user_args()
	for arg: String in args:
		if arg.begins_with("--seed="):
			rng.seed = int(arg.trim_prefix("--seed="))
	if "--bot" in args:
		var bot: Node = preload("res://bot.gd").new()
		bot.name = "Bot"
		add_child(bot)
	new_game()


func _draw() -> void:
	draw_rect(ARENA, Color(0.3, 0.35, 0.5), false, 2.0)


func _unhandled_input(event: InputEvent) -> void:
	if is_game_over and event.is_action_pressed("restart"):
		new_game()


func new_game() -> void:
	for node: Node in sparks.get_children() + drones.get_children():
		node.queue_free()
	score = 0
	is_game_over = false
	player.position = ARENA.get_center()
	player.active = true
	drones.process_mode = Node.PROCESS_MODE_INHERIT
	hud.set_score(score)
	hud.hide_message()
	for i: int in SPARKS_ON_SCREEN:
		_spawn_spark()
	_spawn_drone()
	drone_timer.start()


func _random_point_away_from_player(min_distance: float) -> Vector2:
	var point: Vector2
	while true:
		point = Vector2(
				rng.randf_range(ARENA.position.x + 20, ARENA.end.x - 20),
				rng.randf_range(ARENA.position.y + 20, ARENA.end.y - 20))
		if point.distance_to(player.position) >= min_distance:
			break
	return point


func _spawn_spark() -> void:
	var spark: Area2D = SPARK_SCENE.instantiate()
	spark.position = _random_point_away_from_player(60.0)
	sparks.add_child(spark)


func _spawn_drone() -> void:
	var drone: Area2D = DRONE_SCENE.instantiate()
	drone.position = _random_point_away_from_player(200.0)
	drone.speed = 55.0 + 3.0 * score
	drone.target = player
	drones.add_child(drone)


func _on_player_spark_collected(spark: Area2D) -> void:
	spark.queue_free()
	score += 1
	hud.set_score(score)
	_spawn_spark.call_deferred()


func _on_player_hit() -> void:
	is_game_over = true
	player.active = false
	drone_timer.stop()
	drones.process_mode = Node.PROCESS_MODE_DISABLED
	hud.show_message("GAME OVER\nSparks: %d\nPress R to restart" % score)
	print("Game over: %d sparks" % score)
```

The final bot plays two games. After the first game over it waits 1.5 seconds, as a person reading the message would, then presses **R** by injecting a real key event with `Input.parse_input_event()`. Unlike `action_press()`, which sets an action's state directly, a parsed event travels the whole input pipeline: `_input()`, the GUI, `_unhandled_input()`, and the input map, which turns the R key into the `restart` action. So this also tests the input map:

```gdscript
# file: spark_runner/bot.gd
extends Node
## Autopilot for automated runs: plays through the input actions, exactly
## as a human would, restarts once with the R key, then quits.

const GAMES_TO_PLAY: int = 2
const RESTART_DELAY_FRAMES: int = 90

var games_played: int = 0
var frames: int = 0
var frames_since_game_over: int = 0

@onready var main: Node2D = get_parent()


func _physics_process(_delta: float) -> void:
	if main.is_game_over:
		_handle_game_over()
		return
	frames += 1
	var direction: Vector2 = _desired_direction()
	_set_axis(&"move_left", &"move_right", direction.x)
	_set_axis(&"move_up", &"move_down", direction.y)


func _handle_game_over() -> void:
	if frames_since_game_over == 0:
		_release_all()
		games_played += 1
		print("Bot: game %d lasted %.1f s, score %d, HUD says %s" % [
				games_played, frames / 60.0, main.score, main.hud.get_node("%ScoreLabel").text])
	frames_since_game_over += 1
	if frames_since_game_over < RESTART_DELAY_FRAMES:
		return
	if games_played == GAMES_TO_PLAY:
		get_tree().quit()
	else:
		_press_key(KEY_R)
		frames = 0
		frames_since_game_over = 0


func _desired_direction() -> Vector2:
	var me: Vector2 = main.player.position
	var goal := Vector2.ZERO
	var nearest: float = INF
	for spark: Node2D in main.sparks.get_children():
		var distance: float = me.distance_to(spark.position)
		if distance < nearest:
			nearest = distance
			goal = me.direction_to(spark.position)
	for drone: Node2D in main.drones.get_children():
		var away: Vector2 = me - drone.position
		if away.length() < 90.0:
			goal += away.normalized() * (90.0 - away.length()) / 30.0
	return goal.normalized()


func _set_axis(negative: StringName, positive: StringName, value: float) -> void:
	Input.action_release(negative)
	Input.action_release(positive)
	if value < 0.0:
		Input.action_press(negative, -value)
	elif value > 0.0:
		Input.action_press(positive, value)


func _release_all() -> void:
	for action: StringName in [&"move_left", &"move_right", &"move_up", &"move_down"]:
		Input.action_release(action)


func _press_key(keycode: Key) -> void:
	var key := InputEventKey.new()
	key.physical_keycode = keycode
	key.pressed = true
	Input.parse_input_event(key)
	var release: InputEventKey = key.duplicate()
	release.pressed = false
	Input.parse_input_event(release)
```

A new `class_name` (`Hud`) was added, so import again before running:

```console
$ (godot --headless --path spark_runner --import --quiet; true) >/dev/null 2>&1
$ godot --headless --no-header --path spark_runner --fixed-fps 60 --quit-after 30000 -- --bot --seed=7
Game over: 16 sparks
Bot: game 1 lasted 25.6 s, score 16, HUD says Sparks: 16
Game over: 16 sparks
Bot: game 2 lasted 28.7 s, score 16, HUD says Sparks: 16
```

This is the moment of the first game over, from the recording made in the next step:

![Spark Runner after a collision: the GAME OVER message with the score and the restart hint in the middle of the arena](images/01-spark-runner-game-over.png)

The whole loop works: two games, a game over each time, a restart triggered by a real R key event, and a HUD that matches the score. To play it yourself, run `godot --path spark_runner` (WASD or arrow keys, R or Enter to restart), or open it in the editor with `godot -e --path spark_runner` and press F5. The screenshots in [section 4](#4-a-tour-of-the-editor) show this project in the editor.

### Run it for real: a recorded frame

`--headless` proves the logic, not the pixels. To see the game without sitting in front of it, record it with Movie Maker mode. This records 10 seconds at 60 FPS as PNG files while the bot plays (on a machine with a display; this guide used a virtual one):

```console
$ mkdir -p movie && godot --path spark_runner --write-movie "$PWD/movie/frame.png" --quit-after 600 -- --bot --seed=7 2>&1 | grep -E 'frames at|ERROR'
600 frames at 60 FPS (movie length: 00:00:10:00), recorded in <any>
$ ls movie/*.png | wc -l
600
$ ls movie | grep -v png
frame.wav
```

Each frame is a 1280×720 PNG (the window size override; the 640×360 game is scaled up by the `canvas_items` stretch mode, so text and shapes stay sharp), numbered from `frame00000000.png`, and the game's audio is saved next to them as `frame.wav`. The picture at the start of this section is `frame00000590.png`. The summary line says how long recording took compared with real time; the rest of the Movie Maker summary (CPU, GPU and encoding times) depends on the machine and was filtered out here.

```console
$ rm -rf movie
```

### Where to go from here

The game is small but has the structure of a real one: scenes for every object, signals from objects to the rules, a HUD on a canvas layer, input actions, and an automated test. Natural next steps, with the guide that covers each:

- Replace the shapes with sprites and an `AnimatedSprite2D`, add a `Camera2D` with screen shake, particles when a spark is collected ([guide 05](05-2d.md)).
- Make the ship a `CharacterBody2D` that slides along walls, use collision layers instead of groups ([guide 06](06-physics.md)).
- A title screen, a pause menu, a theme ([guide 09](09-ui-and-localization.md)); sounds and tweens ([guide 10](10-animation-and-audio.md)).
- Gamepad support (add joypad events to the actions), smarter drones ([guide 11](11-input-navigation-and-ai.md)).
- A saved high score in `user://` ([guide 04](04-resources-data-and-saving.md)).
- Export it for Windows, Linux and the web, and turn the bot into a CI test ([guide 14](14-export-debugging-performance-and-testing.md)).

---

## 10. Version control and teamwork

Godot projects work well with Git because almost everything is text: `project.godot`, `.tscn` scenes, `.tres` resources, `.gd` scripts, `.import` and `.uid` files. Use version control from the first day, even alone: it is your undo history across sessions, and the safety net for engine upgrades.

### What to commit and what to ignore

The Project Manager's default `.gitignore` ignores only `.godot/` and `/android/`. In practice teams add a few more lines:

```gitignore
# file: spark_runner/.gitignore
# Godot 4+ specific ignores
.godot/
/android/

# Exported builds and Movie Maker output
/build/
/movie/

# Local overrides that must not be shared
override.cfg

# C# build output (only for .NET projects)
.mono/
data_*/
mono_crash.*.json
```

```gitattributes
# file: spark_runner/.gitattributes
# Normalize EOL for all files that Git considers text files.
* text=auto eol=lf
```

`* text=auto eol=lf` keeps line endings consistent between Windows and other systems; Godot writes LF everywhere. Let Git confirm what would be committed for the game of [section 9](#9-your-first-game-spark-runner):

```console
$ cd spark_runner
$ git init -q
$ git add -A
$ git status --short
A  .gitattributes
A  .gitignore
A  bot.gd
A  bot.gd.uid
A  drone.gd
A  drone.gd.uid
A  drone.tscn
A  hud.gd
A  hud.gd.uid
A  hud.tscn
A  main.gd
A  main.gd.uid
A  main.tscn
A  player.gd
A  player.gd.uid
A  player.tscn
A  project.godot
A  spark.gd
A  spark.gd.uid
A  spark.tscn
$ git check-ignore -v .godot/uid_cache.bin
.gitignore:3:.godot/	.godot/uid_cache.bin
$ rm -rf .git
```

Everything needed to rebuild the project is there (scenes, scripts, their `.uid` files, the project file), and the cache is not. A teammate who clones the repository runs `godot --headless --import` (or opens the project in the editor) once to rebuild `.godot/`.

| Commit | Do not commit |
|---|---|
| `project.godot`, `export_presets.cfg` | `.godot/` |
| scenes, resources, scripts, shaders | exported builds |
| `.import` and `.uid` files | `override.cfg` (if used locally) |
| `addons/` (or pin them as submodules) | `.godot/export_credentials.cfg` (inside `.godot/` anyway) |
| source assets (images, sounds, models) | editor settings (they are per user, outside the project) |

Large binary assets (textures, audio, `.blend` and `.glb` files) work in plain Git for small projects; for bigger ones, use **Git LFS** (`git lfs track "*.png" "*.ogg" "*.glb"`) so that the repository history does not balloon.

### Working together on scenes

Text scenes merge reasonably well, but some rules avoid pain:

- **Small scenes merge better than big ones.** Split levels and UIs into instanced sub-scenes so that two people rarely edit the same file. This is also simply good Godot design.
- **Avoid editing the same scene at the same time.** A `.tscn` conflict is solvable by hand (the format is readable, as [section 9](#9-your-first-game-spark-runner) showed), but resolving it requires understanding `id`s and node paths. When in doubt, take one side and redo the other change in the editor.
- **Keep sub-resources in mind.** When you change a shape or a material inside a scene, the `[sub_resource]` sections change; resources shared by many scenes belong in their own `.tres` files.
- **Upgrade the engine together.** Everyone on a project should use the same Godot version (written in `config/features`). Upgrade on a branch, run the Project Upgrade Tool once ([section 3](#opening-a-project-from-an-older-version)), commit the result, then merge.
- **Expect some noise.** The editor rewrites files it touches: re-saving a scene can reorder or add lines (UIDs, `unique_id` numbers on nodes, new default properties after an upgrade). Review diffs before committing and keep unrelated re-saves out of feature commits.
- **Code style.** The default `.editorconfig` sets UTF-8. Agree on tabs (the GDScript default) and on the GDScript style guide; the `gdtoolkit` package (`gdformat`, `gdlint`) can enforce it in CI.

The editor also supports version control plugins (**Project → Version Control**), through a VCS interface that third-party plugins (such as the official `godot-git-plugin`, a GDExtension) implement. Most people simply use Git from the terminal or their IDE.

---

## 11. Where things are: a map of the series

The rest of the series, organized by the question you have:

| Question | Where |
|---|---|
| How do nodes, scenes, signals and the scene tree really work? What runs when? | [02 Nodes, scenes and the scene tree](02-nodes-scenes-and-scene-tree.md) |
| How do I write GDScript properly (types, classes, `await`, annotations)? | [03 GDScript](03-gdscript.md) |
| How do resources, `.tres`, loading, importing and saving games work? | [04 Resources, data and saving](04-resources-data-and-saving.md) |
| Sprites, tile maps, cameras, parallax, 2D lights, particles, drawing, resolutions? | [05 2D](05-2d.md) |
| Collisions, character movement, rigid bodies, raycasts, physics queries? | [06 Physics](06-physics.md) |
| 3D scenes, materials, lights, environment, GI, importing models, the renderers in depth? | [07 3D and rendering](07-3d-and-rendering.md) |
| Shaders, visual shaders, particles in depth, post-processing, compute? | [08 Shaders and visual effects](08-shaders-and-vfx.md) |
| Menus, HUDs, themes, containers, fonts, translations, accessibility? | [09 User interfaces and localization](09-ui-and-localization.md) |
| Tweens, animation players and trees, skeletons, sound and music? | [10 Animation and audio](10-animation-and-audio.md) |
| Keyboard, mouse, touch and gamepads; pathfinding; game AI? | [11 Input, navigation and game AI](11-input-navigation-and-ai.md) |
| HTTP, sockets, multiplayer, threads? | [12 Networking, multiplayer and threads](12-networking-multiplayer-and-threads.md) |
| C#, C++/Rust extensions, editor plugins and tools? | [13 C#, GDExtension and editor plugins](13-csharp-gdextension-and-editor-plugins.md) |
| Exporting, debugging, profiling, optimizing, automated tests, CI? | [14 Export, debugging, performance and testing](14-export-debugging-performance-and-testing.md) |
| What changed in 4.8, and how do I upgrade? | [15 What's new in Godot 4.8 and migrating](15-whats-new-in-4.8-and-migrating.md) |
| A real project explained end to end | [Godot, explained through Burraco](../godot-guide-burraco.md) (a card game in 4.7.2) |

And where things are *in the engine*, for quick orientation:

| You want to… | Look in… |
|---|---|
| change how the game starts, its window, renderer, physics rate, input | **Project → Project Settings** (`project.godot`) |
| change how the editor looks and behaves | **Editor → Editor Settings** (`editor_settings-4.8.tres`) |
| see errors and prints | **Output** and **Debugger → Errors** |
| inspect the running game | **Game** screen, Scene dock → **Remote** |
| find any command | **Command Palette** (Ctrl+Shift+P) |
| look up a class | **Help → Search Help** (F1), or Ctrl+click in the script editor |
| find a file | **Quick Open** (Alt+Shift+O), the FileSystem filter (wildcards in 4.8) |
| change import options of an asset | select it, then the **Import** dock, *Reimport* |
| see where `user://` is | **Project → Open User Data Folder** |
| find the editor's own files | **Editor → Open Editor Data/Settings Folder** |

---

## 12. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Running a fresh clone or hand-written project without importing | `Parse Error: Could not find type "Player" in the current scope`, or textures that fail to load | Run `godot --headless --path . --import` (or open the project in the editor) once, and again after adding a `class_name` |
| A script error before `quit()` in an automated run | The process never ends; CI hangs until its timeout | Always add `--quit-after N` to automated runs; give tests explicit exit codes with `quit(code)` |
| Writing files into `res://` | Works in the editor, fails in the exported game | Write only to `user://`; use `res://` for read-only game data |
| Moving or renaming files in the OS file manager, without their `.import`/`.uid` files | `Resource file not found`, broken references in scenes | Move files in the FileSystem dock; if done outside, move the companion files too and rescan |
| Copying a file with the OS file manager | Warnings about duplicate UIDs | Duplicate in the FileSystem dock, or delete the copied `.uid`/UID line and let Godot generate a new one |
| Committing `.godot/` | Huge repository, constant conflicts on cache files | Add `.godot/` to `.gitignore` and remove it from the index (`git rm -r --cached .godot`) |
| Not committing `.import` or `.uid` files | Import settings lost on other machines, references fall back to paths | Commit them; they are small text files |
| Reading your own feature-overridden setting with `get_setting()` | The `.mobile`/`.debug` variant is ignored | Use `ProjectSettings.get_setting_with_override()` |
| Expecting `set_setting()` to change the window or renderer at runtime | Nothing happens | Those are read at startup; use `override.cfg`, command-line flags, or runtime APIs (`get_window().size`, `DisplayServer`) |
| Testing rendering with `--headless` | Empty screenshots, no `RenderingDevice`, empty adapter name | Headless has a dummy renderer; render on a display or a virtual one (Xvfb) |
| Upgrading Godot in the middle of a project without a plan | Unexpected diffs in many files, behavior changes | Use version control, upgrade on a branch, run *Upgrade All Project Files*, read the migration guide ([guide 15](15-whats-new-in-4.8-and-migrating.md)) |
| Different projects behave differently on the same Godot version | Different physics engine, focus behavior or AO between "identical" projects | New-project defaults change between versions (Jolt in 4.6, multi-bounce AO in 4.8…); compare `project.godot` files |
| Steam or package-manager Godot updating itself | The project suddenly opens in a newer version | Pin the version (Steam betas branch) or use the plain download for long projects |
| Running a self-contained editor on a project in its own folder | `You are trying to run a self-contained editor at the same location as a project` | Keep projects in their own folders |
| `--fixed-fps` with a rate that does not divide the physics rate | Tiny differences from the expected positions | Use the physics tick rate (60), or set `physics/common/physics_jitter_fix` to 0 for tests |
| Adding physics nodes while overlaps are being reported | `Can't change this state while flushing queries` errors | Use `call_deferred()` (as `_spawn_spark.call_deferred()` in [section 9](#9-your-first-game-spark-runner)) |
| An occasional error at the end of `--import` | `ERROR: Parameter "singleton" is null.` `at: is_cmdline_mode (editor/editor_node.cpp:…)`, seen intermittently with 4.8 while preparing this guide, with the import otherwise complete | Harmless for the imported files; it can also end in `Aborted (core dumped)`. Run it as `(godot --headless --import; true)` and check that `.godot/imported/` exists instead of trusting the exit code |
| Case mismatches in file names | Works on Windows/macOS, files missing in the exported game or on Linux | Use lowercase `snake_case` names and the exact case in paths |

---

## 13. Cheat sheet

```console
$ # skip-test (summary of commands shown earlier)
$ godot --version                                   # 4.8.stable.official.6b1d9928d
$ godot -p                                          # Project Manager
$ godot -e --path my-game                           # open the editor on a project
$ godot -e --path my-game --recovery-mode           # open without tool scripts/plugins/GDExtensions
$ godot --path my-game                              # run the main scene
$ godot --path my-game res://levels/test.tscn       # run one scene
$ godot --headless --path my-game --import          # import assets, register class_names, quit
$ godot --headless --path my-game --script tool.gd  # run a SceneTree/MainLoop script
$ godot --headless --check-only --script tool.gd    # parse and type-check only
$ godot --path my-game -- --level=3 --bot           # user args: OS.get_cmdline_user_args()
$ godot --headless --path my-game --fixed-fps 60 --quit-after 600   # deterministic, bounded run
$ godot --path my-game --write-movie out.avi --quit-after 600       # record 10 s of video
$ godot --path my-game --rendering-method mobile    # forward_plus | mobile | gl_compatibility
$ godot --headless --path my-game --export-release "Linux" build/game.x86_64
$ godot --headless --path my-game --export-pack "Linux" build/game.pck
$ godot --main-pack build/game.pck                  # run a data pack
$ godot --doctool docs --gdscript-docs res://lib    # XML docs from ## comments
```

```gdscript
# Versions and environment
Engine.get_version_info()          # {major, minor, patch, status, build, hex, string, ...}
OS.has_feature("mobile")           # feature tags: editor, debug, release, pc, web, custom tags...
OS.get_cmdline_user_args()         # arguments after "--"
Engine.is_editor_hint()            # true in @tool code running in the editor
Engine.is_embedded_in_editor()     # game running in the Game screen

# Paths
ProjectSettings.globalize_path("user://save.dat")   # real OS path
OS.get_user_data_dir()                              # user:// as an OS path

# Settings
ProjectSettings.get_setting("application/config/name")
ProjectSettings.get_setting("my_game/x", 10)                  # with fallback
ProjectSettings.get_setting_with_override("my_game/x")        # applies .feature overrides
ProjectSettings.get_setting_with_override_and_custom_features("my_game/x", ["mobile"])

# UIDs
ResourceLoader.get_resource_uid("res://icon.svg")   # int; ResourceUID.id_to_text() -> "uid://..."
ResourceUID.uid_to_path("uid://...")                # current path
load("uid://...")                                   # load by UID: survives moves

# Scripts run with --script
extends SceneTree   # _initialize(), _process(delta) -> bool, _finalize(), quit(exit_code)

# Simulated input (bots, tests)
Input.action_press(&"move_left", 0.5)    # strength 0..1
Input.action_release(&"move_left")
Input.parse_input_event(event)           # full pipeline: _input, GUI, _unhandled_input
```

| Path or file | Meaning |
|---|---|
| `res://` | project folder (read-only pack in exports) |
| `user://` | per-user writable data: `…/godot/app_userdata/<name>/` |
| `project.godot` | project settings (`config_version=5`) |
| `override.cfg` | overrides settings at startup |
| `export_presets.cfg` | export presets |
| `*.import`, `*.uid` | import settings + UIDs: commit them |
| `.godot/` | cache: never commit, safe to delete |
| `.gdignore` | hide a folder from Godot |
| `_sc_` / `._sc_` next to the editor | self-contained mode, data in `editor_data/` |

| Editor shortcut (Windows/Linux) | Action |
|---|---|
| F5 / F6 / Ctrl+Shift+F5 | run project / current scene / chosen scene |
| F7 / F8 | pause / stop |
| Ctrl+Shift+P | Command Palette |
| Alt+Shift+O, Ctrl+Shift+O, Ctrl+Alt+O | Quick Open: any file, scene, script |
| Ctrl+Shift+F | Find in Files |
| F1 | Search Help |
| Ctrl+Shift+F11 | Distraction Free Mode |
| Ctrl+J / Shift+F12 | toggle / maximize the bottom panel |
| Ctrl+S, Ctrl+Shift+Alt+S | save scene, save all scenes |
| Ctrl+A (Scene dock) | add a child node |
| Q, W, E, S (2D) | select, move, rotate, scale tools |

---

## 14. Official references

- Godot website and downloads: https://godotengine.org/download/ ; download archive: https://godotengine.org/download/archive/
- Godot 4.8 release page: https://godotengine.org/releases/4.8/
- Migrating to Godot 4.8: https://docs.godotengine.org/en/latest/tutorials/migrating/upgrading_to_godot_4.8.html
- Documentation home: https://docs.godotengine.org/en/stable/
- Introduction to Godot and its design: https://docs.godotengine.org/en/stable/getting_started/introduction/index.html
- Your first 2D game (official tutorial): https://docs.godotengine.org/en/stable/getting_started/first_2d_game/index.html
- Using the Project Manager: https://docs.godotengine.org/en/stable/tutorials/editor/project_manager.html
- Inspector dock: https://docs.godotengine.org/en/stable/tutorials/editor/inspector_dock.html
- Game embedding: https://docs.godotengine.org/en/stable/tutorials/editor/game_embedding.html
- Customizing the interface: https://docs.godotengine.org/en/stable/tutorials/editor/customizing_editor.html
- Default editor shortcuts: https://docs.godotengine.org/en/stable/tutorials/editor/default_key_mapping.html
- Command line tutorial: https://docs.godotengine.org/en/stable/tutorials/editor/command_line_tutorial.html
- File system and data paths: https://docs.godotengine.org/en/stable/tutorials/io/data_paths.html
- Project organization: https://docs.godotengine.org/en/stable/tutorials/best_practices/project_organization.html
- Version control systems: https://docs.godotengine.org/en/stable/tutorials/best_practices/version_control_systems.html
- Overview of renderers: https://docs.godotengine.org/en/stable/tutorials/rendering/renderers.html
- Feature tags: https://docs.godotengine.org/en/stable/tutorials/export/feature_tags.html
- Creating movies (Movie Maker mode): https://docs.godotengine.org/en/stable/tutorials/animation/creating_movies.html
- `ProjectSettings` class: https://docs.godotengine.org/en/stable/classes/class_projectsettings.html
- `ResourceUID` class: https://docs.godotengine.org/en/stable/classes/class_resourceuid.html
- Asset Store: https://store.godotengine.org/ ; about the Asset Store: https://docs.godotengine.org/en/stable/community/asset_store/what_is_asset_store.html
- License and third-party notices: https://godotengine.org/license/ ; complying with licenses: https://docs.godotengine.org/en/stable/about/complying_with_licenses.html
- Official demo projects: https://github.com/godotengine/godot-demo-projects
