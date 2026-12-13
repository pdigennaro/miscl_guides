# Godot Reference

A reference series for the Godot game engine, version 4.8. It covers the editor and project layout, nodes, scenes and the scene tree, the GDScript language, resources and saving, 2D, physics, 3D and rendering, shaders and visual effects, user interfaces and localization, animation and audio, input and navigation, networking, multiplayer and threads, C#, GDExtension and editor plugins, exporting, debugging, performance and testing, and a guide to everything new in Godot 4.8 with a migration path from earlier versions.

For a practical case study on a real project, see the companion guide [Godot, explained through Burraco](../godot-guide-burraco.md). It uses 4.7.2, and almost everything in it still applies to 4.8.

## Reading order

| # | Guide | Read it when you… |
|---|---|---|
| 01 | [Getting started and the editor](01-getting-started-and-editor.md) | start: what Godot is and how it compares to other engines, installing it (standard and .NET builds, export templates), the Project Manager, a tour of the editor (docks, main screens, the embedded game view, inspector, FileSystem), project structure (`project.godot`, `res://`, `user://`, `.godot/`, `.import`, UIDs and `.uid` files), project settings, renderers (Forward+, Mobile, Compatibility), the command line (`--headless`, `--script`, `--path`, `--quit-after`), version control, and a first complete 2D game built step by step |
| 02 | [Nodes, scenes and the scene tree](02-nodes-scenes-and-scene-tree.md) | understand Godot's architecture: `Object`, `RefCounted` and `Node`, the scene tree, the node life cycle (`_init`, `_enter_tree`, `_ready`, `_exit_tree`, notifications), `_process` and `_physics_process`, process modes and pausing, scenes as reusable units, instancing, inheritance and ownership, node paths and `%UniqueName`, groups, signals in depth, `SceneTree` (changing scenes, timers, `call_group`), autoloads, `queue_free` and memory, composition patterns |
| 03 | [GDScript](03-gdscript.md) | write GDScript: syntax, variables and constants, built-in types (`Vector2/3`, `Transform`, `Color`, `StringName`, `NodePath`, packed arrays), static typing and type inference, typed arrays and dictionaries, functions, lambdas and `Callable`, classes, `class_name`, inner classes, inheritance and `super`, properties with setters and getters, enums, `match`, variadic functions, annotations (`@export*`, `@onready`, `@tool`, `@warning_ignore`, `@abstract`, `@rpc`), `static`, signals and `await` coroutines, errors and assertions, warnings, documentation comments, format strings, the style guide, the debugger, performance tips |
| 04 | [Resources, data and saving](04-resources-data-and-saving.md) | handle data: `Resource` and custom resources, `.tres` and `.tscn` text formats, `.res` binary formats, UIDs, `ResourceLoader` and `ResourceSaver`, background loading, `preload` vs `load`, resource sharing and `local_to_scene`, the import system and import options, file access (`FileAccess`, `DirAccess`), `ConfigFile`, JSON, binary serialization, save-game systems and versioning, user settings, encryption |
| 05 | [2D](05-2d.md) | make 2D games: `CanvasItem` and `Node2D`, 2D transforms and coordinate spaces, `Sprite2D`, `AnimatedSprite2D` and sprite sheets, `TileMapLayer` and `TileSet` (terrains, custom data, physics, scene tiles), the 2D scene painter, `Camera2D`, `Parallax2D`, `CanvasLayer`, `PointLight2D`/`DirectionalLight2D` and shadows, `CPUParticles2D`/`GPUParticles2D`, custom drawing with `_draw`, `Line2D`, `Polygon2D`, `Path2D`, `Skeleton2D`, pixel art settings, multiple resolutions and stretch modes |
| 06 | [Physics](06-physics.md) | make things collide: physics engines (Godot Physics 2D, Jolt for 3D), bodies (`StaticBody`, `CharacterBody`, `RigidBody`, `AnimatableBody`), `Area`, shapes, collision layers and masks, `move_and_slide` and platformer/top-down movement, slopes, floors and moving platforms, rigid-body forces, joints, raycasts and shape casts, direct space state queries (including the new non-allocating query API in 4.8), physics interpolation, soft bodies, ragdolls, determinism and tuning |
| 07 | [3D and rendering](07-3d-and-rendering.md) | make 3D games: `Node3D` and 3D math (basis, quaternions, transforms), meshes and `MeshInstance3D`, importing glTF and Blender scenes, `StandardMaterial3D`, cameras, lights and shadows, `WorldEnvironment` (sky, tonemapping, SSAO, multi-bounce occlusion, SSR, SSIL, glow, fog, volumetric fog), global illumination (`LightmapGI`, `VoxelGI`, SDFGI), reflection probes, decals, `CSG`, `GridMap`, `MultiMeshInstance3D`, LOD, occlusion culling, skeletons and skeleton modifiers, `Trail3D`, texture streaming, the three renderers compared, XR basics |
| 08 | [Shaders and visual effects](08-shaders-and-vfx.md) | write shaders: the Godot shading language (`canvas_item`, `spatial`, `particles`, `sky`, `fog`), uniforms, varyings, built-ins, render modes, screen-reading and depth, global uniforms and instance uniforms, shader includes, visual shaders and node groups (new in 4.8), particle systems in depth (process materials, sub-emitters, attractors, collision), `Trail3D` and line-based effects, post-processing, `Compositor` effects and `RenderingDevice` compute shaders |
| 09 | [User interfaces and localization](09-ui-and-localization.md) | build interfaces: `Control` basics, anchors, offsets and size flags, containers, themes and the theme editor (including sound theme items, new in 4.8), focus and keyboard/gamepad navigation, buttons, `Label` and automatic font sizing, `RichTextLabel` and BBCode, `LineEdit`/`TextEdit`/`CodeEdit`, `Tree`, `ItemList`, `TabContainer`, popups and dialogs, menus, windows and sub-windows, DPI and scaling, localization (`TranslationServer`, `.po` and CSV, plurals, pseudolocalization), right-to-left text, accessibility and screen readers |
| 10 | [Animation and audio](10-animation-and-audio.md) | bring things to life: `Tween`, `AnimationPlayer`, tracks and interpolation (including Makima, new in 4.8), animation libraries, `AnimationTree`, blend spaces, state machines and observers (new in 4.8), root motion, skeletal animation and retargeting, `AudioStreamPlayer` (2D/3D), audio buses and effects, `AudioStreamRandomizer`, interactive and synchronized music, procedural audio with `AudioStreamGenerator`, microphone input |
| 11 | [Input, navigation and game AI](11-input-navigation-and-ai.md) | control and move things: the input system (`InputEvent`, `_input` vs `_unhandled_input`, the input map, actions), keyboard, mouse, touch, gamepads (rumble, gyro, touchpads), device orientation, text input; navigation (`NavigationRegion`, `NavigationAgent`, baking, links, avoidance, layers, `NavigationServer` APIs), `AStar2D`/`AStar3D`/`AStarGrid2D`, steering, state machines and behavior patterns for AI |
| 12 | [Networking, multiplayer and threads](12-networking-multiplayer-and-threads.md) | go online and parallel: `HTTPRequest` and `HTTPClient`, REST and JSON, `WebSocketPeer`, `StreamPeerTCP`, `PacketPeerUDP`, TLS, the high-level multiplayer API (`ENetMultiplayerPeer`, `WebSocketMultiplayerPeer`, WebRTC), RPCs, authority, `MultiplayerSpawner` and `MultiplayerSynchronizer`, dedicated servers, lag and prediction basics; `Thread`, `Mutex`, `Semaphore`, `WorkerThreadPool`, thread-safe APIs and scene-tree threading |
| 13 | [C#, GDExtension and editor plugins](13-csharp-gdextension-and-editor-plugins.md) | go beyond GDScript: C# in Godot (.NET 10, project setup, signals, exports, `[IgnoreMember]`, interop and performance), mixing C# and GDScript, GDExtension with godot-cpp (and Rust's gdext in brief), `@tool` scripts, `EditorPlugin`, docks (`EditorDock`, and main screens as docks in 4.8), inspector plugins, import and export plugins, custom nodes, the `EditorInterface` API |
| 14 | [Export, debugging, performance and testing](14-export-debugging-performance-and-testing.md) | ship and harden a game: export presets and templates, exporting from the command line, PCK files, patches and DLC, platform notes (Windows, macOS, Linux, Android with the SDK manager and AAR export, iOS, Web), feature tags, the debugger, remote scene tree, profilers and monitors, `Performance` and custom monitors, optimization for CPU, GPU and memory, logging, crash reporting, automated testing (headless runs, GUT, gdUnit4), CI pipelines |
| 15 | [What's new in Godot 4.8 and migrating](15-whats-new-in-4.8-and-migrating.md) | upgrade: every notable 4.8 feature with a runnable example, the breaking changes and changed defaults, a migration checklist from 4.7 (and from earlier 4.x and from 3.x), and a short history of what each 4.x release added |

Suggested paths:

- **New to Godot**: 01 → 02 → 03 → 05 → 06 → 09, then 10 and 11.
- **Coming from Unity or Unreal**: 01 → 02 → 03 → 07 → 13 → 14.
- **2D game**: 01 → 02 → 03 → 05 → 06 → 10 → 11 → 14.
- **3D game**: 01 → 02 → 03 → 07 → 06 → 08 → 10 → 14.
- **Already using Godot 4.x**: 15 first, then the sections it links to.

## Conventions used in every guide

- **Baseline (snapshot, December 2026)**: Godot **4.8-stable** (released 10 December 2026), standard build and .NET build. C# uses .NET 10. The examples run on x86-64 Linux. APIs removed or deprecated in 4.8 appear only in *Legacy you will still see* sections.
- **Every example was run.** Every file with a file marker on its first line (`# file:` for GDScript and shell, `; file:` for `project.godot`, `.tscn` and `.tres`, `// file:` for C#, C++ and shaders) was written to disk and run with Godot 4.8. The `console` blocks show the real commands and their real output. Most examples run headless (`godot --headless`), so they print text rather than open a window. Things that need a device or a store account (consoles, iOS, Android devices, XR headsets) are shown and explained, and labeled as not run.
- **`godot` means the 4.8 editor binary.** Put it on your `PATH` as `godot` (the .NET build as `godot-mono` if you use C#), or replace the name in the commands.
- **Structure**: each guide has a table of contents, numbered sections, *Common pitfalls* (pitfall / symptom / fix), a *Cheat sheet* and *Official references*.
- **GDScript is the main language.** It is statically typed wherever possible, because typed code is faster and catches errors earlier. C# is covered in [guide 13](13-csharp-gdextension-and-editor-plugins.md), and other guides show C# equivalents where they differ in an interesting way.

## Quick start

```console
$ godot --version
4.8.stable.official.6b1d9928d
$ mkdir hello && cd hello
$ printf 'config_version=5\n\n[application]\nconfig/name="Hello"\n' > project.godot
$ printf 'extends SceneTree\n\nfunc _init() -> void:\n\tprint("Hello from Godot ", Engine.get_version_info().string)\n\tquit()\n' > hello.gd
$ godot --headless --no-header --script hello.gd
Hello from Godot 4.8-stable (official)
```

To open the same folder in the editor, run `godot -e` in it, or import it from the Project Manager (`godot -p`).
