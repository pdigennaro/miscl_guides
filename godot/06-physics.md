# Physics

This guide is about making things collide in Godot 4.8: how the physics servers and the physics step work, the two 3D engines (Jolt and Godot Physics) and the 2D one, every kind of body (`StaticBody`, `AnimatableBody`, `CharacterBody`, `RigidBody`), areas, shapes, collision layers and masks, character movement with `move_and_slide` (platformers, top-down games, slopes, snapping, one-way and moving platforms, stairs), rigid-body forces and impulses, materials, ray casts and shape casts, direct space queries (including the **new non-allocating query API of 4.8**), joints, ragdolls, soft bodies, vehicles, physics interpolation, determinism, tuning, performance and debugging. 2D and 3D are covered side by side: the concepts are the same, and the guide switches between them wherever one shows an idea better.

The scene tree, `_process` and `_physics_process` in general are in [Nodes, scenes and the scene tree](02-nodes-scenes-and-scene-tree.md). Tile collision with `TileMapLayer` is in [2D](05-2d.md); meshes, glTF import and collision generation for imported scenes in [3D and rendering](07-3d-and-rendering.md); particle collision in [Shaders and visual effects](08-shaders-and-vfx.md); input actions and navigation in [Input, navigation and game AI](11-input-navigation-and-ai.md); networked physics in [Networking, multiplayer and threads](12-networking-multiplayer-and-threads.md).

> **Every example was run.** Each file starts with a file marker (`# file:` for GDScript, `; file:` for `project.godot` and `.tscn`). The `console` blocks show the real commands and their real output, produced with Godot 4.8-stable (`4.8.stable.official.6b1d9928d`, standard build) on x86-64 Linux. Almost all examples run headless with `--fixed-fps 60`, which makes every physics step exactly 1/60 s, so the printed numbers are reproducible on the same machine (see [section 20](#20-determinism-and-tuning) for what that guarantees). Two examples need a real window (mouse picking and a screenshot); they ran on a virtual X display. In outputs, `<any>` marks text that changes from run to run (benchmark timings) and a line `...` stands for lines left out. Several surprises found while writing the examples are kept and explained, because they are the same surprises you will meet.
>
> The commands that simulate 3D bodies with Jolt end with `2>/dev/null`, which hides standard error. The reason: when the machine is heavily loaded and the simulation runs much faster than real time (as with `--fixed-fps` in headless mode), Godot 4.8's Jolt module sometimes prints a one-time warning, `Jolt Physics job system exceeded the maximum number of jobs ... Waiting for jobs to become available...`, then waits and continues with identical results. It appeared at random in a few runs while this guide was tested, which would make the shown output unreproducible. None of these commands prints anything else to standard error; when you run them yourself, leave the redirection out.

Versions (December 2026): Godot 4.8-stable, with its built-in Jolt Physics module for 3D and Godot Physics for 2D. No add-ons are needed.

## Table of Contents

1. [How physics works in Godot](#1-how-physics-works-in-godot)
2. [Physics engines: Godot Physics and Jolt](#2-physics-engines-godot-physics-and-jolt)
3. [Collision objects and shapes](#3-collision-objects-and-shapes)
4. [Collision layers and masks](#4-collision-layers-and-masks)
5. [StaticBody and AnimatableBody](#5-staticbody-and-animatablebody)
6. [Areas](#6-areas)
7. [CharacterBody: the basics](#7-characterbody-the-basics)
8. [CharacterBody2D: platformers and top-down movement](#8-characterbody2d-platformers-and-top-down-movement)
9. [CharacterBody3D: slopes, steps and moving platforms](#9-characterbody3d-slopes-steps-and-moving-platforms)
10. [RigidBody: mass, forces and impulses](#10-rigidbody-mass-forces-and-impulses)
11. [RigidBody: `_integrate_forces`, sleeping, freezing, CCD and contacts](#11-rigidbody-_integrate_forces-sleeping-freezing-ccd-and-contacts)
12. [Physics materials: friction and bounce](#12-physics-materials-friction-and-bounce)
13. [RayCast and ShapeCast nodes](#13-raycast-and-shapecast-nodes)
14. [Direct space state queries](#14-direct-space-state-queries)
15. [New in 4.8: non-allocating queries](#15-new-in-48-non-allocating-queries)
16. [Joints](#16-joints)
17. [Ragdolls, soft bodies and vehicles](#17-ragdolls-soft-bodies-and-vehicles)
18. [Physics interpolation](#18-physics-interpolation)
19. [Custom integration and physics without nodes](#19-custom-integration-and-physics-without-nodes)
20. [Determinism and tuning](#20-determinism-and-tuning)
21. [Performance](#21-performance)
22. [Debugging physics](#22-debugging-physics)
23. [Legacy you will still see](#23-legacy-you-will-still-see)
24. [Common pitfalls](#24-common-pitfalls)
25. [Cheat sheet](#25-cheat-sheet)
26. [Official references](#26-official-references)

---

## 1. How physics works in Godot

### The big picture

A physics engine answers two questions, many times per second:

1. **Simulation**: given bodies with shapes, masses and velocities, where are they after a small time step, and which ones touch?
2. **Queries**: what does this ray hit? Which bodies overlap this circle? How far can this capsule move before it hits something?

In Godot, both jobs live in a **physics server**, a singleton that knows nothing about nodes. There is one server for 2D (`PhysicsServer2D`) and one for 3D (`PhysicsServer3D`). The nodes you add to a scene (`RigidBody3D`, `Area2D`, `CollisionShape2D`...) are thin wrappers: each one creates objects inside the server, sends it its settings, and reads back the results.

```text
 Scene tree (nodes)                         PhysicsServer2D / PhysicsServer3D
 ─────────────────                          ─────────────────────────────────
 World2D / World3D  ──────── owns ───────▶  space (RID)    one simulated "universe"
 RigidBody2D ────────────── creates ─────▶  body (RID)     mode, mass, layers, state
   └ CollisionShape2D ───── adds ────────▶  shape (RID)    attached to the body
 Area2D ─────────────────── creates ─────▶  area (RID)     overlap + gravity override
 PinJoint2D ─────────────── creates ─────▶  joint (RID)    links two bodies
 RayCast2D / your queries ─ ask ─────────▶  PhysicsDirectSpaceState2D of the space
```

The objects inside the server are identified by an **RID** (resource ID), an opaque handle. A `RID` is not a reference: it does not keep anything alive, and the server object must be freed explicitly (`PhysicsServer2D.free_rid(rid)`). Nodes do that for you in their destructor; when you use the server directly, you do it yourself.

Why this design? The server can run on its own thread, can be replaced by another implementation (this is how Jolt plugs in for 3D), and can be used without nodes at all, which is the fastest way to simulate thousands of simple objects (bullets, debris). The same pattern is used by `RenderingServer`, `AudioServer` and `NavigationServer2D/3D`.

Every `Viewport` has a `World2D` and (if it shows 3D) a `World3D`; each world owns one physics **space**. Bodies in different spaces never see each other. A `SubViewport` with `own_world_3d = true` gets a separate 3D space, which is how a "preview" scene can run physics without touching the main game.

### The physics step and `_physics_process`

The simulation advances in **fixed steps**. The project setting `physics/common/physics_ticks_per_second` (default `60`) sets how many steps make one second of game time, so each step simulates `1.0 / 60` seconds. Rendering frames, instead, come as fast as the display and the CPU allow, so the frame rate and the physics rate are independent:

- `_process(delta)` runs once per rendered frame. `delta` varies.
- `_physics_process(delta)` runs once per physics step, just **before** the server simulates that step. `delta` is always `1.0 / physics_ticks_per_second` (scaled by `Engine.time_scale`).

Each frame, the main loop adds the real elapsed time to an accumulator and runs as many physics steps as fit into it: zero, one or several. The order inside one step is: `_physics_process` of every node (and the internal physics processing of nodes such as `CharacterBody` platforms and `RayCast` nodes), then the server step (integrate forces, detect collisions, solve contacts, move bodies), then the nodes are synchronized with the new positions and signals such as `body_entered` are emitted. That is why **anything that moves bodies or reads collision results belongs in `_physics_process`**, not in `_process`: there, you see a consistent world, once per step.

Two settings protect the game when a frame is slow:

| Setting | Default | Meaning |
|---|---|---|
| `physics/common/physics_ticks_per_second` | `60` | Steps per second of game time. Higher = more accurate, more CPU. |
| `physics/common/max_physics_steps_per_frame` | `8` | At most this many steps per rendered frame. If a frame needs more, the extra time is dropped and the game **slows down** instead of spiralling into ever longer frames ("spiral of death"). |
| `physics/common/physics_jitter_fix` | `0.5` | Lets the loop shift a step slightly to match the display refresh, which reduces stutter. Set it to `0` with physics interpolation (see [section 18](#18-physics-interpolation)). |

The following project makes the relation visible. The command-line option `--fixed-fps N` tells Godot to pretend that every frame lasted exactly `1/N` seconds, whatever the real time is. That makes physics demos deterministic, and lets us simulate a slow machine.

```ini
; file: ticks/project.godot
config_version=5

[application]
config/name="G06 Ticks"
run/main_scene="res://main.tscn"
```

```ini
; file: ticks/main.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://main.gd" id="1"]

[node name="Main" type="Node"]
script = ExtResource("1")
```

```gdscript
# file: ticks/main.gd
extends Node

@export var stall_ms: int = 0  # set from the command line to fake one slow frame

var frames: int = 0
var steps: int = 0
var steps_this_frame: int = 0
var max_steps_seen: int = 0
var physics_time: float = 0.0


func _ready() -> void:
	# User arguments come after "--" on the command line.
	for arg: String in OS.get_cmdline_user_args():
		if arg.begins_with("--stall="):
			stall_ms = arg.trim_prefix("--stall=").to_int()


func _process(_delta: float) -> void:
	frames += 1
	max_steps_seen = maxi(max_steps_seen, steps_this_frame)
	steps_this_frame = 0
	if frames == 5 and stall_ms > 0:
		OS.delay_msec(stall_ms)  # a very slow frame
	if frames == 20:
		print("%d frames -> %d physics steps (max %d in one frame), %.3f s of physics time" % [
				frames, steps, max_steps_seen, physics_time])
		get_tree().quit()


func _physics_process(delta: float) -> void:
	steps += 1
	steps_this_frame += 1
	physics_time += delta
```

```console
$ godot --headless --no-header --path ticks --fixed-fps 60
20 frames -> 20 physics steps (max 1 in one frame), 0.333 s of physics time
$ godot --headless --no-header --path ticks --fixed-fps 120
20 frames -> 10 physics steps (max 1 in one frame), 0.167 s of physics time
$ godot --headless --no-header --path ticks --fixed-fps 20
20 frames -> 59 physics steps (max 3 in one frame), 0.983 s of physics time
$ godot --headless --no-header --path ticks --fixed-fps 4
20 frames -> 299 physics steps (max 15 in one frame), 4.983 s of physics time
$ godot --headless --no-header --path ticks -- --stall=1000
20 frames -> <any> physics steps (max 8 in one frame), <any> s of physics time
```

What the numbers say:

- At 60 frames per second each frame runs exactly one step. At 120, only every other frame runs a step: `_physics_process` is **not** called once per frame.
- At 20 frames per second each frame runs three steps, so `_physics_process` runs three times in a row with no frame in between. (59, not 60: the very first frame only starts the clock.)
- `--fixed-fps` bypasses `max_physics_steps_per_frame`: at 4 frames per second it runs 15 steps per frame so that game time stays exact. This is what you want for deterministic tests and movie recording (`--write-movie` uses it too), but it is not what a real game does.
- Without `--fixed-fps`, a one-second stall (the last run) needs about 60 steps to catch up, but the loop runs at most 8 and **drops the rest**: the game loses almost a second of game time. On a slow machine that looks like slow motion, which is better than freezing.

You can change the rate at run time with `Engine.physics_ticks_per_second` and `Engine.max_physics_steps_per_frame`. `Engine.get_physics_frames()` counts steps since start, `Engine.is_in_physics_frame()` tells whether code runs inside a step, and `Engine.get_physics_interpolation_fraction()` tells how far the current rendered frame is between the last step and the next one (used by interpolation, [section 18](#18-physics-interpolation)). Pausing the tree (`get_tree().paused = true`) stops `_physics_process` of pausable nodes *and* the simulation of the spaces they live in.

> **Choosing a tick rate.** 60 is right for most games. Fast games (racing, fighting, physics puzzles with small objects) use 120 or more for accuracy. Turn-based games can use 30. If the display runs at 144 Hz and physics at 60, moving objects stutter unless you use physics interpolation ([section 18](#18-physics-interpolation)).

### Using the server directly

The nodes are convenient, but you can talk to the server yourself. This script creates a floor and a falling ball **without a single physics node**: only RIDs. It runs as a standalone `SceneTree` script, which has its own `_physics_process`.

```ini
; file: servers/project.godot
config_version=5

[application]
config/name="G06 Servers"
```

```gdscript
# file: servers/raw_server.gd
extends SceneTree

var ball: RID
var ball_shape: RID
var floor_body: RID
var floor_shape: RID
var step: int = 0


func _initialize() -> void:
	# The root viewport's World2D owns the default 2D space.
	var space: RID = root.world_2d.space
	print("space RID valid: ", space.is_valid(), ", active: ", PhysicsServer2D.space_is_active(space))

	# A static floor: a world-boundary shape (an infinite line) at y = 300.
	floor_shape = PhysicsServer2D.world_boundary_shape_create()
	# Data for a world boundary: [normal, distance from origin along the normal].
	PhysicsServer2D.shape_set_data(floor_shape, [Vector2.UP, -300.0])
	floor_body = PhysicsServer2D.body_create()
	PhysicsServer2D.body_set_mode(floor_body, PhysicsServer2D.BODY_MODE_STATIC)
	PhysicsServer2D.body_add_shape(floor_body, floor_shape)
	PhysicsServer2D.body_set_space(floor_body, space)

	# A rigid ball of radius 16 that starts at y = 0.
	ball_shape = PhysicsServer2D.circle_shape_create()
	PhysicsServer2D.shape_set_data(ball_shape, 16.0)
	ball = PhysicsServer2D.body_create()
	PhysicsServer2D.body_set_mode(ball, PhysicsServer2D.BODY_MODE_RIGID)
	PhysicsServer2D.body_add_shape(ball, ball_shape)
	PhysicsServer2D.body_set_param(ball, PhysicsServer2D.BODY_PARAM_BOUNCE, 0.5)
	PhysicsServer2D.body_set_state(ball, PhysicsServer2D.BODY_STATE_TRANSFORM, Transform2D(0.0, Vector2(100, 0)))
	PhysicsServer2D.body_set_space(ball, space)


func _physics_process(_delta: float) -> bool:
	step += 1
	if step % 15 == 0:
		var xf: Transform2D = PhysicsServer2D.body_get_state(ball, PhysicsServer2D.BODY_STATE_TRANSFORM)
		var vel: Vector2 = PhysicsServer2D.body_get_state(ball, PhysicsServer2D.BODY_STATE_LINEAR_VELOCITY)
		print("step %3d  y = %6.1f  vy = %7.1f" % [step, xf.origin.y, vel.y])
	if step == 120:
		print("active objects: ", PhysicsServer2D.get_process_info(PhysicsServer2D.INFO_ACTIVE_OBJECTS))
		# RIDs are not reference counted: free them yourself.
		for rid: RID in [ball, ball_shape, floor_body, floor_shape]:
			PhysicsServer2D.free_rid(rid)
		return true  # returning true from a MainLoop callback ends the program
	return false
```

```console
$ godot --headless --no-header --fixed-fps 60 --path servers --script raw_server.gd
space RID valid: true, active: true
step  15  y =   28.4  vy =   226.2
step  30  y =  116.6  vy =   462.8
step  45  y =  263.2  vy =   693.5
step  60  y =  228.3  vy =  -160.5
step  75  y =  221.1  vy =    85.6
step  90  y =  274.7  vy =   325.6
step 105  y =  267.5  vy =    19.2
step 120  y =  279.8  vy =   -24.7
active objects: 1
```

Things to notice:

- The ball falls, bounces (bounce `0.5`) and settles at `y ≈ 284`: the floor line is at 300 and the radius is 16. Gravity came from the space's default area, which reads `physics/2d/default_gravity` (980 pixels/s²) and `physics/2d/default_gravity_vector` from the project settings.
- `shape_set_data` takes a different `Variant` per shape type (a float radius for a circle, `[normal, distance]` for a world boundary, a `Rect2`-like `Vector2` half-extent for a rectangle...). The shape *resources* (`CircleShape2D` and friends) hide that.
- The script runs inside a project (`--path servers`). Outside any project (`godot --script x.gd` in a folder with no `project.godot`), Godot 4.8 runs the script but in our tests the 2D and 3D spaces **did not simulate**: bodies stayed where they were. Always give standalone physics scripts a project.

When to use the server directly: many identical, simple objects (thousands of bullets) where nodes would cost too much, procedural worlds that create and destroy collision on the fly, or custom tools. For everything else, use nodes; they are already thin.

### How nodes map onto the servers

| Node | Server object | Notes |
|---|---|---|
| `World2D.space`, `World3D.space` | space | One per world. `get_world_2d().direct_space_state` gives the query object. |
| `StaticBody2D/3D` | body, mode `BODY_MODE_STATIC` | Never moves by itself. |
| `AnimatableBody2D/3D` | body, mode `BODY_MODE_KINEMATIC` | Moved by code or animation; pushes others. |
| `CharacterBody2D/3D` | body, mode `BODY_MODE_KINEMATIC` | Plus the `move_and_slide` logic, written in the node (not the server) on top of `body_test_motion`. |
| `RigidBody2D/3D` | body, mode `BODY_MODE_RIGID` (or `RIGID_LINEAR` with `lock_rotation`) | Freezing switches to static or kinematic mode. |
| `Area2D/3D` | area | Overlaps plus gravity, damping and audio overrides. |
| `CollisionShape2D/3D`, `CollisionPolygon2D/3D` | shape added to the parent's body or area | The node is a "shape owner"; the `Shape2D/3D` resource is the server shape. |
| `Joint2D/3D` subclasses | joint | Connects two bodies' RIDs. |
| `SoftBody3D` | soft body | 3D only. |
| `RayCast2D/3D`, `ShapeCast2D/3D` | none | They run a query every physics step. |

You can always get the RID behind a node: `CollisionObject2D.get_rid()`, `Shape2D.get_rid()`, `Joint2D.get_rid()`, `World2D.space`. That lets you mix the two levels, for example call `PhysicsServer2D.body_set_param()` on a node's body or exclude a node's RID from a query.

---

## 2. Physics engines: Godot Physics and Jolt

### Which engines exist

A physics engine is an implementation of the server interface. Godot 4.8 ships these:

| Dimension | Engine | Setting value | Notes |
|---|---|---|---|
| 2D | **Godot Physics 2D** | `GodotPhysics2D` (what `DEFAULT` means) | The only built-in 2D engine. Mature, used by nearly every 2D Godot game. |
| 3D | **Jolt Physics** | `Jolt Physics` | Built in since **4.4** (before that, the *Godot Jolt* extension). The open-source engine used by *Horizon Forbidden West*; faster and much more stable for stacks, many bodies and joints. Since 4.6 the Project Manager writes `3d/physics_engine="Jolt Physics"` into every new project ([guide 01](01-getting-started-and-editor.md) shows the generated file). |
| 3D | **Godot Physics 3D** | `GodotPhysics3D` | Godot's own 3D engine. Still maintained, simpler, a few features Jolt lacks (see below). |
| both | Dummy | `Dummy` | Does nothing. Useful for a dedicated server or a game that needs no physics. |

The choice is a project setting: **Project > Project Settings > Physics > 2D (or 3D) > Physics Engine** (`physics/2d/physics_engine`, `physics/3d/physics_engine`). It takes effect after a restart, because the server is created at startup. Third-party engines (for example Rapier, via GDExtension) register themselves in `PhysicsServer2DManager`/`PhysicsServer3DManager` and appear in the same list.

> **Watch out: `DEFAULT` is not Jolt.** The setting's built-in default value is `DEFAULT`, and in 4.8 `DEFAULT` still selects **Godot Physics 3D**. A project gets Jolt only if `project.godot` says `3d/physics_engine="Jolt Physics"`. So a hand-written `project.godot`, or a project upgraded from an older version, runs Godot Physics 3D. The experiment below proves it: it runs the same scene with `DEFAULT`, `Jolt Physics` and `GodotPhysics3D` and compares the results.

```ini
; file: engines/project.godot
config_version=5

[application]
config/name="G06 Engines"
run/main_scene="res://main.tscn"
```

```ini
; file: engines/main.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://main.gd" id="1"]

[node name="Main" type="Node3D"]
script = ExtResource("1")
```

```gdscript
# file: engines/main.gd
extends Node3D

var box: RigidBody3D
var step: int = 0


func _ready() -> void:
	print("engine setting: ", ProjectSettings.get_setting("physics/3d/physics_engine"))
	var ground := StaticBody3D.new()
	ground.add_child(_collider(Vector3(10, 1, 10)))
	add_child(ground)

	# A tilted box dropped from 3 m: it hits the ground on an edge and tumbles.
	box = RigidBody3D.new()
	box.add_child(_collider(Vector3.ONE))
	box.position = Vector3(0.3, 3.0, 0.0)
	box.rotation = Vector3(0.3, 0.2, 0.1)
	add_child(box)


func _collider(size: Vector3) -> CollisionShape3D:
	var shape := BoxShape3D.new()
	shape.size = size
	var cs := CollisionShape3D.new()
	cs.shape = shape
	return cs


func _physics_process(_delta: float) -> void:
	step += 1
	if step == 180:
		print("after 3 s: position ", box.position.snappedf(0.001), ", sleeping: ", box.sleeping)
		get_tree().quit()
```

Rather than editing `project.godot` three times, the example uses **`override.cfg`**: a file next to `project.godot` (or next to the exported executable) whose settings override the project's at startup. It is handy for testing and for letting players tweak settings without touching the game's files.

```console
$ godot --headless --no-header --fixed-fps 60 --path engines 2>/dev/null
engine setting: DEFAULT
after 3 s: position (0.339, 0.995, -0.201), sleeping: true
$ printf '[physics]\n3d/physics_engine="Jolt Physics"\n' > engines/override.cfg
$ godot --headless --no-header --fixed-fps 60 --path engines 2>/dev/null
engine setting: Jolt Physics
after 3 s: position (0.333, 1.0, -0.191), sleeping: true
$ printf '[physics]\n3d/physics_engine="GodotPhysics3D"\n' > engines/override.cfg
$ godot --headless --no-header --fixed-fps 60 --path engines 2>/dev/null
engine setting: GodotPhysics3D
after 3 s: position (0.339, 0.995, -0.201), sleeping: true
$ rm engines/override.cfg
```

The `DEFAULT` run and the `GodotPhysics3D` run are identical to the last digit, so `DEFAULT` is Godot Physics. Jolt gives a different, slightly better answer: the box rests at exactly `y = 1.0` (ground top at 0.5 plus half the box), while Godot Physics lets it sink 5 mm into the ground. Different engines never give the same trajectories; do not expect a scene tuned on one engine to behave identically on the other.

**Every 3D example in the rest of this guide sets `3d/physics_engine="Jolt Physics"`** in its `project.godot`, because that is what new projects get.

### Jolt compared with Godot Physics 3D

| Topic | Jolt Physics | Godot Physics 3D |
|---|---|---|
| Stability of stacks, piles, ragdolls | Very good (sequential impulse solver with sub-steps, sleeping islands) | Jittery stacks, bodies sink and drift |
| Performance with many bodies | Much faster, especially with many active bodies | Slower |
| Joint soft-limit properties (`bias`, `softness`, `relaxation` of `PinJoint3D`, `HingeJoint3D`, `ConeTwistJoint3D`, the `*_limit_*/softness` of `Generic6DOFJoint3D`...) | **Not supported**; a warning is printed if you change them from the default | Supported |
| Joints with only one body | The body is treated as `node_b` and the world as `node_a` (setting `physics/jolt_physics_3d/joints/world_node` to change) | The body is `node_a` |
| Shape margins | Uses a "convex radius" (`physics/jolt_physics_3d/collisions/collision_margin_fraction`) | Ignored |
| `WorldBoundaryShape3D` | Not infinite: a large square plane, `limits/world_boundary_shape_size` (default 2000 m) | Infinite |
| Ray cast `face_index` on concave meshes | `-1` unless `queries/enable_ray_cast_face_index` is on (costs memory) | Supported |
| Contacts of kinematic bodies with static bodies | Only with `simulation/generate_all_kinematic_contacts` | Reported |
| Contact impulses (`get_contact_impulse`) | Estimated before solving: accurate only for a single contact pair | Exact |
| Soft bodies | Supported | Supported |
| `run_on_separate_thread` | Supported, considered experimental | Supported |
| Velocity limits | Clamped by `limits/max_linear_velocity` (500 m/s) and `limits/max_angular_velocity` | No such setting |

The Jolt-specific settings live under **Physics > Jolt Physics 3D** (`physics/jolt_physics_3d/...`; you need *Advanced Settings* on to see most of them). The ones you are most likely to touch:

| Setting | Default | What it does |
|---|---|---|
| `simulation/velocity_steps`, `simulation/position_steps` | `10`, `2` | Solver iterations. More = stiffer stacks and joints, more CPU. |
| `simulation/use_enhanced_internal_edge_removal` | `true` | Removes "ghost collisions" when bodies slide over the internal edges of a mesh or between boxes. |
| `simulation/penetration_slop`, `simulation/speculative_contact_distance` | `0.02`, `0.02` | Allowed overlap and how early contacts are created. |
| `simulation/allow_sleep`, `sleep_velocity_threshold`, `sleep_time_threshold` | `true`, `0.03`, `0.5` | When bodies fall asleep. |
| `simulation/continuous_cd_movement_threshold`, `continuous_cd_max_penetration` | `0.75`, `0.25` | When CCD kicks in for bodies with `continuous_cd` on. |
| `queries/enable_ray_cast_face_index` | `false` | Needed for `face_index` in ray results. |
| `motion_queries/recovery_iterations`, `recovery_amount` | `4`, `0.4` | How `CharacterBody3D` gets out of overlaps. |
| `limits/max_bodies`, `max_body_pairs`, `max_contact_constraints` | `10240`, `65536`, `20480` | Fixed-size buffers. Raise them for huge scenes; Jolt prints an error when they overflow. |
| `limits/temporary_memory_buffer_size` | `32` (MiB) | Per-step scratch memory. |

The settings that apply to every engine are under **Physics > Common**, **Physics > 2D** and **Physics > 3D**: default gravity and its vector, default linear and angular damping, sleep thresholds, and for Godot Physics the solver settings (`physics/2d/solver/solver_iterations` and `physics/3d/solver/solver_iterations`, both `16`, contact bias and separation).

**Which one to pick.** 2D: Godot Physics 2D (there is no alternative built in). 3D: Jolt, unless you depend on a joint softness parameter or have an older project whose behavior you do not want to change. Switching an existing project is one setting, but retest everything that touches physics: rest positions, friction feel and joint behavior will change slightly.

---

## 3. Collision objects and shapes

### The class tree

Everything that takes part in collisions derives from `CollisionObject2D` or `CollisionObject3D`:

```text
CollisionObject2D / CollisionObject3D      layers, masks, shape owners, input picking
├── PhysicsBody2D / PhysicsBody3D          move_and_collide(), test_move(), collision exceptions
│   ├── StaticBody2D / 3D                  does not move (or moves "teleporting")
│   │   └── AnimatableBody2D / 3D          moved by code/animation, carries other bodies
│   ├── CharacterBody2D / 3D               moved by your code with move_and_slide()
│   ├── RigidBody2D / 3D                   moved by the simulation (forces, gravity, contacts)
│   │   └── VehicleBody3D                  ray-cast wheel car
│   └── PhysicalBone2D / PhysicalBone3D    one bone of a ragdoll
└── Area2D / Area3D                        detects overlaps, overrides gravity/damping
```

(`SoftBody3D` is a separate node: it derives from `MeshInstance3D` because it deforms its mesh.)

A collision object has **no shape of its own**. You give it one or more child nodes that own shapes:

- `CollisionShape2D` / `CollisionShape3D`: holds one `Shape2D`/`Shape3D` resource (a circle, a box...). The node's transform places the shape inside the body.
- `CollisionPolygon2D`: a polygon you draw in the editor; it is decomposed into shapes for you.
- `CollisionPolygon3D`: a 2D polygon extruded along its local Z axis by `depth`.

Several shape children make a **compound** body: a table is one `RigidBody3D` with five box shapes, not five bodies glued together. Compound bodies are cheap and perfectly rigid; joints between separate bodies are neither.

The child nodes are only editor conveniences called **shape owners**. Each owner registers its shapes with the parent's server object. In code, the same API is available without nodes: `create_shape_owner()`, `shape_owner_add_shape()`, `shape_owner_set_transform()`, `shape_owner_set_disabled()`.

### The shapes

**2D shapes** (`Shape2D` resources):

| Shape | Data | Use for |
|---|---|---|
| `CircleShape2D` | `radius` | Balls, round characters, bullets. Fastest. |
| `RectangleShape2D` | `size` | Boxes, tiles, platforms. |
| `CapsuleShape2D` | `radius`, `height` (total) or `mid_height` | Characters: the round bottom slides over steps and slopes. |
| `SegmentShape2D` | `a`, `b` | Thin walls and lines. |
| `SeparationRayShape2D` | `length`, `slide_on_slope` | A ray that *pushes the body away* from what it hits: "legs" that keep a character above ground and climb steps. |
| `WorldBoundaryShape2D` | `normal`, `distance` | An infinite line (floor or wall of the world). |
| `ConvexPolygonShape2D` | `points` | Any convex polygon. |
| `ConcavePolygonShape2D` | `segments` (pairs of points) | Arbitrary outlines made of segments. **Hollow**: only the segments collide. Static bodies only. |

**3D shapes** (`Shape3D` resources):

| Shape | Data | Use for |
|---|---|---|
| `SphereShape3D` | `radius` | Fastest 3D shape. |
| `BoxShape3D` | `size` | Crates, walls, most level geometry. |
| `CapsuleShape3D` | `radius`, `height` (total) or `mid_height` | Characters. |
| `CylinderShape3D` | `radius`, `height` | Barrels, pillars. Less stable than a capsule for rolling characters. |
| `SeparationRayShape3D` | `length`, `slide_on_slope` | Same idea as in 2D. |
| `WorldBoundaryShape3D` | `plane` | An infinite plane (finite but large in Jolt). |
| `ConvexPolygonShape3D` | `points` | A convex hull: rocks, debris, simplified props. Works on moving bodies. |
| `ConcavePolygonShape3D` | `faces` (triangles), `backface_collision` | A **triangle mesh** ("trimesh"): exact level geometry. Hollow; meant for static bodies. |
| `HeightMapShape3D` | `map_width`, `map_depth`, `map_data` | Terrain: a grid of heights, much lighter than the same terrain as a trimesh. |

### Convex versus concave

A shape is **convex** if the straight segment between any two of its points stays inside it: circle, box, capsule, a hull. Collision tests between convex shapes are fast and robust (the engines use algorithms such as GJK/EPA and SAT that only work on convex shapes), and a convex shape has a real *inside*: an object that ends up inside is pushed out.

A **concave** shape (`ConcavePolygonShape2D/3D`, also `HeightMapShape3D`) is just a soup of segments or triangles. It has no inside: a fast object that crosses a triangle is simply on the other side ("tunneling"), and two concave shapes cannot be tested against each other at all. Rules of thumb:

- Level geometry that does not move: concave (trimesh) is fine and exact.
- Anything that moves (`RigidBody`, `CharacterBody`, `AnimatableBody`): primitives first, then a few convex hulls. A rigid body with a concave shape is not supported by Godot Physics and is only partly supported by Jolt (it collides with convex shapes, never with another concave shape).
- Prefer several primitives over one complex hull: a car is a box plus a smaller box for the cabin.

From a mesh you get shapes with `Mesh.create_trimesh_shape()` (concave, exact) and `Mesh.create_convex_shape(clean, simplify)` (a hull). In the editor, select a `MeshInstance3D` and use the **Mesh** menu at the top of the 3D viewport, **Create Collision Shape...**, which offers *Trimesh*, *Single Convex*, *Simplified Convex* and *Multiple Convex* (convex decomposition), as a sibling or child static body. Imported glTF scenes can generate collision with name suffixes (`-col`, `-convcolonly`...) or the import dock's *Physics* options, see [guide 07](07-3d-and-rendering.md).

The following script uses shape resources directly, without any body. `Shape2D.collide()` tests two shapes at given transforms; it is a handy way to see what each shape covers. It also builds an L-shaped `CollisionPolygon2D` and shows that Godot **decomposes a concave polygon into convex pieces**, and creates hulls and trimeshes from a 3D mesh.

```ini
; file: shapes/project.godot
config_version=5

[application]
config/name="G06 Shapes"

[physics]

3d/physics_engine="Jolt Physics"
```

```gdscript
# file: shapes/shapes.gd
extends SceneTree


func _initialize() -> void:
	# 1. Which shapes touch a small probe circle at various points?
	var probe := CircleShape2D.new()
	probe.radius = 2.0
	var capsule := CapsuleShape2D.new()
	capsule.radius = 10.0
	capsule.height = 60.0  # total height, caps included
	var rect := RectangleShape2D.new()
	rect.size = Vector2(40, 20)
	var segment := SegmentShape2D.new()
	segment.a = Vector2(-30, 0)
	segment.b = Vector2(30, 0)
	var hull := ConvexPolygonShape2D.new()
	hull.points = PackedVector2Array([Vector2(0, -30), Vector2(30, 20), Vector2(-30, 20)])
	var outline := ConcavePolygonShape2D.new()  # the same triangle, as 3 hollow segments
	outline.segments = PackedVector2Array([Vector2(0, -30), Vector2(30, 20),
			Vector2(30, 20), Vector2(-30, 20), Vector2(-30, 20), Vector2(0, -30)])

	var shapes: Dictionary[String, Shape2D] = {
		"capsule": capsule, "rectangle": rect, "segment": segment,
		"convex hull": hull, "concave outline": outline,
	}
	var points: Array[Vector2] = [Vector2(0, 0), Vector2(0, 27), Vector2(18, 8), Vector2(0, 20)]
	print("%-16s %s" % ["probe at", "  ".join(points.map(func(p: Vector2) -> String: return "%-11s" % str(p)))])
	for shape_name: String in shapes:
		var row: PackedStringArray = []
		for p: Vector2 in points:
			var hit: bool = shapes[shape_name].collide(Transform2D.IDENTITY, probe, Transform2D(0.0, p))
			row.append("%-11s" % ("hit" if hit else "-"))
		print("%-16s %s" % [shape_name, "  ".join(row)])

	# 2. A concave polygon in a CollisionPolygon2D is split into convex parts.
	var body := StaticBody2D.new()
	var poly := CollisionPolygon2D.new()
	poly.polygon = PackedVector2Array([Vector2(0, 0), Vector2(100, 0), Vector2(100, 20),
			Vector2(20, 20), Vector2(20, 100), Vector2(0, 100)])  # an "L"
	body.add_child(poly)
	root.add_child(body)
	for owner_id: int in body.get_shape_owners():
		var count: int = body.shape_owner_get_shape_count(owner_id)
		print("L polygon, BUILD_SOLIDS: %d convex shapes: %s" % [count,
				", ".join(range(count).map(func(i: int) -> String:
					return body.shape_owner_get_shape(owner_id, i).get_class()))])
	poly.build_mode = CollisionPolygon2D.BUILD_SEGMENTS
	for owner_id: int in body.get_shape_owners():
		var shape: Shape2D = body.shape_owner_get_shape(owner_id, 0)
		print("L polygon, BUILD_SEGMENTS: %d shape: %s with %d segments" % [
				body.shape_owner_get_shape_count(owner_id), shape.get_class(),
				(shape as ConcavePolygonShape2D).segments.size() / 2])

	# 3. Shapes from a 3D mesh.
	var sphere_mesh := SphereMesh.new()  # 64 x 32 segments by default
	var trimesh: ConcavePolygonShape3D = sphere_mesh.create_trimesh_shape()
	var convex: ConvexPolygonShape3D = sphere_mesh.create_convex_shape(true, false)
	var simple: ConvexPolygonShape3D = sphere_mesh.create_convex_shape(true, true)
	print("sphere mesh -> trimesh: %d triangles, hull: %d points, simplified hull: %d points" % [
			trimesh.get_faces().size() / 3, convex.points.size(), simple.points.size()])

	# 4. A height map from 4 x 3 samples (row by row).
	var terrain := HeightMapShape3D.new()
	terrain.map_width = 4
	terrain.map_depth = 3
	terrain.map_data = PackedFloat32Array([0, 0, 1, 2,  0, 1, 2, 3,  1, 2, 3, 5])
	print("height map: %dx%d samples, heights %.1f..%.1f" % [terrain.map_width, terrain.map_depth,
			terrain.get_min_height(), terrain.get_max_height()])
	quit()
```

```console
$ godot --headless --no-header --path shapes --script shapes.gd
probe at         (0.0, 0.0)   (0.0, 27.0)  (18.0, 8.0)  (0.0, 20.0)
capsule          hit          hit          -            hit
rectangle        hit          -            hit          -
segment          hit          -            -            -
convex hull      hit          -            hit          hit
concave outline  -            -            -            hit
L polygon, BUILD_SOLIDS: 2 convex shapes: ConvexPolygonShape2D, ConvexPolygonShape2D
L polygon, BUILD_SEGMENTS: 1 shape: ConcavePolygonShape2D with 6 segments
sphere mesh -> trimesh: 4224 triangles, hull: 2050 points, simplified hull: 32 points
height map: 4x3 samples, heights 0.0..5.0
```

What to read in the output:

- The **concave outline** only "hits" on its segments: the point `(0, 0)`, deep inside the triangle, is not touching anything. That is what "hollow" means, and why a fast object can end up inside a concave shape and stay there.
- The L-shaped `CollisionPolygon2D` became **two convex polygons** in the default `BUILD_SOLIDS` mode, and one `ConcavePolygonShape2D` of 6 segments in `BUILD_SEGMENTS` mode. Solids work on any body; segments only on static bodies.
- A detailed mesh gives a heavy trimesh (4224 triangles for a default `SphereMesh`) and a heavy hull (2050 points). The simplified hull (32 points) is what you want on a moving body; and for a sphere, of course, a `SphereShape3D`.

### Shape tips

- **Disable, do not delete**: `CollisionShape2D.disabled = true` (or `set_deferred("disabled", true)` inside a physics callback, where changing the physics state directly is not allowed).
- **One-way collision (2D)**: `CollisionShape2D.one_way_collision = true` makes a platform you can jump through from below. `one_way_collision_direction` (default `Vector2(0, 1)`, "down" in local space) is the direction in which it blocks, and `one_way_collision_margin` makes it tolerant to fast bodies. Section [8](#8-characterbody2d-platformers-and-top-down-movement) uses it.
- **Do not scale collision shapes non-uniformly.** Change the shape's size (`radius`, `size`) instead of the node's `scale`. A non-uniformly scaled 3D body or shape is not supported (a circle stretched into an ellipse is not a circle any more), and even uniform scaling of a `RigidBody` is overwritten by the simulation. Scaling the *parent* of a whole static level uniformly is fine. See [the pitfalls](#24-common-pitfalls).
- **Shapes are resources and shared**: two `CollisionShape2D` nodes that use the same `RectangleShape2D` resource change together. Make it unique (*Make Unique* in the inspector, or `shape.duplicate()`) before resizing one.
- **Debug view**: **Debug > Visible Collision Shapes** in the editor's top menu (or `--debug-collisions` on the command line) draws every shape while the game runs. In 4.x, the colors come from **Project Settings > Debug > Shapes** (`debug/shapes/collision/shape_color`, `contact_color`, `max_contacts_displayed`), and each shape node has a `debug_color`.
- **Margins**: `Shape3D.margin` exists for historic reasons; Godot Physics ignores it and Jolt uses its own fraction setting. `custom_solver_bias` lets one shape push out of overlaps faster (rarely needed).

---

## 4. Collision layers and masks

### The rule

Every collision object has two 32-bit fields:

- **`collision_layer`**: the layers the object **is in**. "What am I?"
- **`collision_mask`**: the layers the object **scans**. "What do I care about?"

There are 32 layers, numbered 1 to 32 in the editor and in the `*_value` helper methods, and stored as bits 0 to 31 in the integer (layer *n* is the value `1 << (n - 1)`). By default every object is in layer 1 and scans layer 1, so everything collides with everything.

The rule, in one line: **A reacts to B if `A.collision_mask & B.collision_layer != 0`**. It is directional:

- An `Area` detects a body or another area if the area's mask contains the other's layer (and, for areas, the other area is `monitorable`). The body's mask does not matter.
- A moving `CharacterBody` (`move_and_slide`, `move_and_collide`) is stopped by what its own mask contains.
- Two `RigidBody` objects: the pair is processed if **either** mask matches, but each body **only reacts** if its own mask matches. If only A scans B, A bounces off B while B moves on as if A were a wall of infinite mass.
- `RayCast`, `ShapeCast` and space queries have only a mask: what they can hit.

### Naming layers

Name your layers in **Project Settings > General > Layer Names > 2D Physics** (and **3D Physics**). The names show up in the inspector's layer grid (hover a cell) and are stored in `project.godot`:

```ini
[layer_names]

2d_physics/layer_1="world"
2d_physics/layer_2="player"
2d_physics/layer_3="enemies"
```

Then in the inspector you tick cells by name instead of remembering numbers. In code, use the 1-based helpers `set_collision_layer_value(n, bool)`, `set_collision_mask_value(n, bool)`, `get_collision_mask_value(n)`, or bit operations. Plan the layers early (a typical 2D game: world, player, enemies, player bullets, enemy bullets, pickups, triggers, one-way platforms); changing them later means retesting every scene.

### A truth-table demo

The following project runs three experiments in one scene: two rigid balls colliding head-on, an `Area2D` with a body inside it, and a `CharacterBody2D` moving into a wall, each with every combination of "A scans B" and "B scans A".

```ini
; file: layers/project.godot
config_version=5

[application]
config/name="G06 Layers"
run/main_scene="res://main.tscn"

[layer_names]

2d_physics/layer_1="world"
2d_physics/layer_2="red"
2d_physics/layer_3="blue"
```

```ini
; file: layers/main.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://main.gd" id="1"]

[node name="Main" type="Node2D"]
script = ExtResource("1")
```

```gdscript
# file: layers/main.gd
extends Node2D

const RED: int = 2   # layer numbers, 1-based, as in the editor
const BLUE: int = 3

var balls: Array[Array] = []
var areas: Array[Array] = []
var movers: Array[Array] = []
var step: int = 0
var row_y: float = 0.0


func _ready() -> void:
	print("layer %d is named '%s', its bit value is %d" % [RED,
			ProjectSettings.get_setting("layer_names/2d_physics/layer_%d" % RED), 1 << (RED - 1)])
	for a_scans_b: bool in [true, false]:
		for b_scans_a: bool in [true, false]:
			_add_balls(a_scans_b, b_scans_a)
			_add_area(a_scans_b, b_scans_a)
			_add_mover(a_scans_b, b_scans_a)
			row_y += 200.0


func _configure(obj: CollisionObject2D, layer: int, scans: int, scan: bool) -> void:
	obj.collision_layer = 0
	obj.collision_mask = 0
	obj.set_collision_layer_value(layer, true)
	obj.set_collision_mask_value(scans, scan)


func _circle(radius: float) -> CollisionShape2D:
	var cs := CollisionShape2D.new()
	var circle := CircleShape2D.new()
	circle.radius = radius
	cs.shape = circle
	return cs


func _add_balls(a_scans_b: bool, b_scans_a: bool) -> void:
	var pair: Array[RigidBody2D] = []
	for side: float in [-1.0, 1.0]:
		var ball := RigidBody2D.new()
		ball.add_child(_circle(10.0))
		ball.gravity_scale = 0.0
		ball.linear_damp_mode = RigidBody2D.DAMP_MODE_REPLACE  # no damping at all
		ball.position = Vector2(50.0 * side, row_y)
		ball.linear_velocity = Vector2(-200.0 * side, 0.0)  # towards each other
		if side < 0.0:
			_configure(ball, RED, BLUE, a_scans_b)   # A is red
		else:
			_configure(ball, BLUE, RED, b_scans_a)   # B is blue
		add_child(ball)
		pair.append(ball)
	balls.append([a_scans_b, b_scans_a, pair[0], pair[1]])


func _add_area(a_scans_b: bool, b_scans_a: bool) -> void:
	var area := Area2D.new()  # A
	area.add_child(_circle(30.0))
	area.position = Vector2(1000.0, row_y)
	_configure(area, RED, BLUE, a_scans_b)
	var body := StaticBody2D.new()  # B, inside the area
	body.add_child(_circle(5.0))
	body.position = area.position
	_configure(body, BLUE, RED, b_scans_a)
	add_child(area)
	add_child(body)
	areas.append([a_scans_b, b_scans_a, area])


func _add_mover(a_scans_b: bool, b_scans_a: bool) -> void:
	var mover := CharacterBody2D.new()  # A
	mover.add_child(_circle(10.0))
	mover.position = Vector2(2000.0, row_y)
	_configure(mover, RED, BLUE, a_scans_b)
	var wall := StaticBody2D.new()  # B
	var cs := CollisionShape2D.new()
	var rect := RectangleShape2D.new()
	rect.size = Vector2(20, 100)
	cs.shape = rect
	wall.add_child(cs)
	wall.position = Vector2(2100.0, row_y)
	_configure(wall, BLUE, RED, b_scans_a)
	add_child(mover)
	add_child(wall)
	movers.append([a_scans_b, b_scans_a, mover])


func _physics_process(delta: float) -> void:
	step += 1
	for m: Array in movers:
		(m[2] as CharacterBody2D).move_and_collide(Vector2(300.0 * delta, 0.0))
	if step < 60:
		return
	print("A scans B | B scans A | balls: A vx, B vx  | area sees body | mover stopped by wall")
	for i: int in balls.size():
		var a: RigidBody2D = balls[i][2]
		var b: RigidBody2D = balls[i][3]
		var area: Area2D = areas[i][2]
		var mover: CharacterBody2D = movers[i][2]
		print("%-9s | %-9s | %6.0f, %6.0f     | %-14s | %s" % [balls[i][0], balls[i][1],
				a.linear_velocity.x, b.linear_velocity.x, area.has_overlapping_bodies(),
				mover.position.x < 2100.0])
	get_tree().quit()
```

```console
$ godot --headless --no-header --fixed-fps 60 --path layers
layer 2 is named 'red', its bit value is 2
A scans B | B scans A | balls: A vx, B vx  | area sees body | mover stopped by wall
true      | true      |      0,      0     | true           | true
true      | false     |   -200,   -200     | true           | true
false     | true      |    200,    200     | false          | false
false     | false     |    200,   -200     | false          | false
```

Read it row by row:

1. **Both scan each other**: the balls stop (equal masses, no bounce: the momentum cancels), the area sees the body, the mover is stopped.
2. **Only A scans B**: ball A is thrown back at B's speed while B keeps its velocity, as if A had hit a wall moving at -200. The area sees the body (only the area's mask matters). The mover is stopped (only the mover's mask matters).
3. **Only B scans A**: the mirror image for the balls: B is pushed along by A. The area does **not** see the body, even though the body scans the area. The mover passes through the wall, even though the wall "scans" the mover: static bodies never react to anything.
4. **Neither**: everything passes through everything.

The practical rules that follow:

- For an `Area` (a pickup, a trigger, a hitbox), set **the area's mask** to the layers of what it must detect. The other object's mask is irrelevant.
- For a character, its **own mask** decides what blocks it. Put walls on a "world" layer and have every mover scan it.
- Static bodies need a layer (so that others find them) but their mask does not matter.
- To make two rigid bodies ignore each other but still collide with everything else, either remove each other's layers from the masks, or use `add_collision_exception_with(other)` (per pair, no layer needed).
- Bullets usually do not need to scan each other: give "player bullets" a mask of "world" and "enemies" only, and they cost nothing when they cross.

---

## 5. StaticBody and AnimatableBody

### `StaticBody2D` / `StaticBody3D`

A static body never moves because of the simulation: walls, floors, the level. It costs almost nothing while it stands still, because the engine knows it has no velocity.

It has two properties that are often overlooked: `constant_linear_velocity` and `constant_angular_velocity`. They do **not** move the body; they tell colliding bodies that its surface moves. That is a **conveyor belt** (linear) or a turntable (angular) without any moving part.

You *can* move a static body by setting its `position`, but that is a **teleport**: the engine sees the body in a new place without any velocity, so objects on top are not carried along. They penetrate, get pushed out sideways, or fall through. For moving platforms, doors and elevators, use `AnimatableBody`.

### `AnimatableBody2D` / `AnimatableBody3D`

An animatable body is a static body for kinematic motion: you move it (from code, an `AnimationPlayer`, a `Tween`, a `PathFollow`), and the engine computes the velocity of that motion so that rigid bodies are pushed correctly and `CharacterBody` nodes standing on it are carried.

With `sync_to_physics = true` (the default), the body moves in step with the physics server: when you change its transform, the change is applied at the next physics step, which is what makes the motion smooth for objects on top. Turn it off only if you move the body with `move_and_collide()` yourself.

The demo puts a box on three platforms that move right at 100 pixels/s: a teleported static body, an animatable body, and a static body that stands still but has `constant_linear_velocity` set.

```ini
; file: platforms/project.godot
config_version=5

[application]
config/name="G06 Platforms"
run/main_scene="res://main.tscn"
```

```ini
; file: platforms/main.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://main.gd" id="1"]

[node name="Main" type="Node2D"]
script = ExtResource("1")
```

```gdscript
# file: platforms/main.gd
extends Node2D

const SPEED: float = 100.0

var teleported: StaticBody2D
var animatable: AnimatableBody2D
var conveyor: StaticBody2D
var boxes: Dictionary[String, RigidBody2D] = {}
var step: int = 0


func _ready() -> void:
	teleported = _platform(StaticBody2D.new(), 0.0) as StaticBody2D
	animatable = _platform(AnimatableBody2D.new(), 300.0) as AnimatableBody2D
	conveyor = _platform(StaticBody2D.new(), 600.0) as StaticBody2D
	conveyor.constant_linear_velocity = Vector2(SPEED, 0.0)
	boxes["static, teleported"] = _box(0.0)
	boxes["animatable"] = _box(300.0)
	boxes["conveyor"] = _box(600.0)


func _platform(body: PhysicsBody2D, y: float) -> PhysicsBody2D:
	var cs := CollisionShape2D.new()
	var rect := RectangleShape2D.new()
	rect.size = Vector2(400, 20)
	cs.shape = rect
	body.add_child(cs)
	body.position = Vector2(0, y)
	add_child(body)
	return body


func _box(platform_y: float) -> RigidBody2D:
	var box := RigidBody2D.new()
	var cs := CollisionShape2D.new()
	var rect := RectangleShape2D.new()
	rect.size = Vector2(20, 20)
	cs.shape = rect
	box.add_child(cs)
	box.position = Vector2(0, platform_y - 20)  # resting on the platform
	add_child(box)
	return box


func _physics_process(delta: float) -> void:
	step += 1
	if step > 30:  # let the boxes settle for half a second, then move
		teleported.position.x += SPEED * delta
		animatable.position.x += SPEED * delta
	if step == 30 + 120:
		print("after 2 s of motion (the platforms travelled 200 px):")
		for box_name: String in boxes:
			print("  %-20s box moved %5.1f px" % [box_name, boxes[box_name].position.x])
		get_tree().quit()
```

```console
$ godot --headless --no-header --fixed-fps 60 --path platforms
after 2 s of motion (the platforms travelled 200 px):
  static, teleported   box moved   0.0 px
  animatable           box moved 195.4 px
  conveyor             box moved 250.2 px
```

The box on the **teleported** static body did not move at all: the platform slid away under it (and it would fall once the platform is gone). The box on the **animatable** body travelled with it; a little less than 200 px because friction needs a few steps to accelerate it. The **conveyor** never moved, yet its box travelled 250 px: the belt "ran" for the whole 2.5 seconds, settling included. In 3D, the same applies to `StaticBody3D`, `AnimatableBody3D` and `constant_angular_velocity` (a turntable).

---

## 6. Areas

### What an area does

An `Area2D` / `Area3D` is a region that **detects** overlaps but never blocks anything. Uses: pickups, triggers ("the player entered the boss room"), hitboxes and hurtboxes, detection radii for AI, water and wind zones, gravity fields, audio zones.

| Property | Default | Meaning |
|---|---|---|
| `monitoring` | `true` | This area detects others and emits signals. |
| `monitorable` | `true` | Other areas can detect this one. |
| `collision_layer` / `collision_mask` | `1` / `1` | The area detects bodies and areas whose **layer** is in its **mask**. |
| `priority` | `0` | Order in which overlapping areas apply their overrides (higher first). |
| `gravity_space_override` | `SPACE_OVERRIDE_DISABLED` | How this area's gravity combines with others (see below). |
| `gravity`, `gravity_direction` | `980`/`(0, 1)` in 2D, `9.8`/`(0, -1, 0)` in 3D | Gravity inside the area. |
| `gravity_point`, `gravity_point_center`, `gravity_point_unit_distance` | `false` | Point gravity: pull towards a center (planets, black holes). With a unit distance, strength falls off with the square of the distance. |
| `linear_damp_space_override`, `linear_damp`, `angular_damp...` | disabled | Damping (drag) inside the area: water, mud. |
| `audio_bus_override`, `audio_bus_name` | `false`, `Master` | Sounds played by `AudioStreamPlayer2D/3D` inside the area go to this bus (an "underwater" muffled bus). |
| 3D only: `reverb_bus_*`, `wind_force_magnitude`, `wind_source_path`, `wind_attenuation_factor` | | Reverb sends for sound, and wind for `SoftBody3D`. |

Signals (all emitted during the physics step):

| Signal | Emitted when |
|---|---|
| `body_entered(body)`, `body_exited(body)` | A `PhysicsBody` (or a `TileMapLayer` with collision) starts or stops overlapping. |
| `area_entered(area)`, `area_exited(area)` | Another (monitorable) area starts or stops overlapping. |
| `body_shape_entered(body_rid, body, body_shape_index, local_shape_index)` and the `_exited`/`area_shape_` variants | Same, per shape: tells you *which* shape of a compound body entered which shape of the area (a headshot box). |

And the polling API: `get_overlapping_bodies()`, `get_overlapping_areas()`, `has_overlapping_bodies()`, `overlaps_body(node)`, `overlaps_area(node)`. The lists are updated once per physics step, so an area that was just created or moved reports the new state only after the next step.

### Detecting hits

A common pattern for bullets: the bullet is an `Area2D` moved by code (it does not need to bounce), the enemy has a "hurtbox" `Area2D`, and walls are static bodies. The demo also shows the weakness of that pattern: a very fast bullet jumps over a thin target between two steps. The fix is to **sweep** the movement with a ray query, which [section 14](#14-direct-space-state-queries) covers in detail.

```ini
; file: areas/project.godot
config_version=5

[application]
config/name="G06 Areas"
run/main_scene="res://main.tscn"

[layer_names]

2d_physics/layer_1="world"
2d_physics/layer_2="hurtboxes"
2d_physics/layer_3="bullets"
```

```ini
; file: areas/main.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://main.gd" id="1"]

[node name="Main" type="Node2D"]
script = ExtResource("1")
```

```gdscript
# file: areas/bullet.gd
class_name Bullet
extends Area2D

@export var velocity: Vector2 = Vector2(600, 0)
@export var sweep: bool = false  # use a ray to catch what we jump over

func _init() -> void:
	collision_layer = 0
	set_collision_layer_value(3, true)  # bullets
	collision_mask = 0
	set_collision_mask_value(1, true)   # world
	set_collision_mask_value(2, true)   # hurtboxes
	var cs := CollisionShape2D.new()
	var circle := CircleShape2D.new()
	circle.radius = 3.0
	cs.shape = circle
	add_child(cs)
	area_entered.connect(_on_hit)
	body_entered.connect(_on_hit)


func _physics_process(delta: float) -> void:
	var motion: Vector2 = velocity * delta
	if sweep:
		var query := PhysicsRayQueryParameters2D.create(global_position,
				global_position + motion, collision_mask)
		query.collide_with_areas = true
		var hit: Dictionary = get_world_2d().direct_space_state.intersect_ray(query)
		if not hit.is_empty():
			global_position = hit.position
			_on_hit(hit.collider)
			return
	position += motion


func _on_hit(what: Node) -> void:
	if is_queued_for_deletion():
		return  # already hit something this step
	print("  step %d: %s hit %s at x = %.0f" % [Engine.get_physics_frames(), name, what.name, position.x])
	queue_free()
```

```gdscript
# file: areas/main.gd
extends Node2D

var step: int = 0


func _ready() -> void:
	_hurtbox("Enemy", Vector2(400, 0), 40.0)
	_wall("Wall", Vector2(800, 100))
	_hurtbox("ThinTarget", Vector2(800, 200), 8.0)
	_hurtbox("ThinTarget2", Vector2(800, 300), 8.0)
	_bullet("SlowBullet", Vector2(0, 0), 600.0, false)       # meets the enemy
	_bullet("WallBullet", Vector2(0, 100), 600.0, false)     # meets the wall
	_bullet("FastBullet", Vector2(30, 200), 6000.0, false)   # 100 px per step
	_bullet("SweptBullet", Vector2(30, 300), 6000.0, true)   # same speed, with a ray


func _hurtbox(node_name: String, pos: Vector2, width: float) -> void:
	var area := Area2D.new()
	area.name = node_name
	area.collision_layer = 0
	area.set_collision_layer_value(2, true)  # hurtboxes
	area.collision_mask = 0                   # it detects nothing itself
	area.monitoring = false                   # ...so it does not even look
	var cs := CollisionShape2D.new()
	var rect := RectangleShape2D.new()
	rect.size = Vector2(width, 60)
	cs.shape = rect
	area.add_child(cs)
	area.position = pos
	add_child(area)


func _wall(node_name: String, pos: Vector2) -> void:
	var wall := StaticBody2D.new()
	wall.name = node_name
	var cs := CollisionShape2D.new()
	var rect := RectangleShape2D.new()
	rect.size = Vector2(40, 60)
	cs.shape = rect
	wall.add_child(cs)
	wall.position = pos
	add_child(wall)


func _bullet(node_name: String, pos: Vector2, speed: float, sweep: bool) -> void:
	var bullet := Bullet.new()
	bullet.name = node_name
	bullet.position = pos
	bullet.velocity = Vector2(speed, 0)
	bullet.sweep = sweep
	add_child(bullet)


func _physics_process(_delta: float) -> void:
	step += 1
	if step == 120:
		for child: Node in get_children():
			if child is Bullet:
				print("  %s is still flying, at x = %.0f" % [child.name, child.position.x])
		get_tree().quit()
```

The project uses `class_name Bullet`. Global class names are registered in a cache (`.godot/global_script_class_cache.cfg`) that the **editor** writes when it scans the project. A project that was never opened in the editor has no cache, so the first run fails (`--quit-after 10` stops it, because a failed main scene never quits by itself):

```console
$ godot --headless --no-header --fixed-fps 60 --path areas --quit-after 10
SCRIPT ERROR: Parse Error: Identifier "Bullet" not declared in the current scope.
          at: GDScript::reload (res://main.gd:47)
SCRIPT ERROR: Parse Error: Cannot infer the type of "bullet" variable because the value doesn't have a set type.
          at: GDScript::reload (res://main.gd:47)
SCRIPT ERROR: Parse Error: Could not find type "Bullet" in the current scope.
          at: GDScript::reload (res://main.gd:59)
ERROR: Failed to load script "res://main.gd" with error "Parse error".
   at: load (modules/gdscript/gdscript_resource_format.cpp:50)
```

`--import` runs the editor's scan and import headlessly, then exits. After that the class is known. (Its progress output is discarded here. While testing this guide, Godot 4.8 occasionally aborted *at exit* of `--import`, with `ERROR: Parameter "singleton" is null. at: is_cmdline_mode (editor/editor_node.cpp:...)`, after the work was done and the cache written; the parentheses and `; true` keep the shell from reporting that crash. In your own scripts, check that `.godot/global_script_class_cache.cfg` exists rather than relying on the exit code.)

```console
$ (godot --headless --path areas --import; true) > /dev/null 2>&1
$ ls areas/.godot/global_script_class_cache.cfg
areas/.godot/global_script_class_cache.cfg
$ godot --headless --no-header --fixed-fps 60 --path areas
  step 8: SweptBullet hit ThinTarget2 at x = 796
  step 39: SlowBullet hit Enemy at x = 380
  step 79: WallBullet hit Wall at x = 780
  FastBullet is still flying, at x = 11930
```

What happened:

- `SlowBullet` (10 px per step) entered the enemy's hurtbox. The hit is reported at `x = 380`, the first step at which the circles overlap: an area reports overlap *after* the fact, it does not stop anything.
- `WallBullet` entered the static body `Wall` through `body_entered`.
- `FastBullet` moves 100 px per step; the thin target is 8 px wide. No step ever placed the bullet over the target, so it flew through: this is **tunneling**. Areas (and rigid bodies without continuous collision detection) only test where objects *are* at each step, not the path between.
- `SweptBullet` has the same speed but casts a ray along each step's motion first, so it hits `ThinTarget2` at the exact point of contact (796, the left edge), one step earlier than the plain bullet would have reached it.

Two more details in this code:

- The hurtboxes set `monitoring = false` and an empty mask: they are only there **to be found** (`monitorable` stays `true`). Turning monitoring off where you do not need signals saves work.
- `_on_hit` is connected to both `area_entered` and `body_entered`. Inside a signal emitted by the physics step you may `queue_free()` or change properties, but you may **not** change the physics state directly: adding or removing collision objects and toggling `monitoring` or shape `disabled` must be deferred (`set_deferred("monitoring", false)`, `call_deferred("add_child", node)`). Doing it directly prints `Function blocked during in/out signal` style errors.

### Gravity, damping and priority

An area can replace or modify the gravity and the damping of the bodies inside it. `gravity_space_override` decides how:

| Mode | Effect |
|---|---|
| `SPACE_OVERRIDE_DISABLED` | The area does not touch gravity (default). |
| `SPACE_OVERRIDE_COMBINE` | Adds its gravity to what was computed so far, and continues with lower-priority areas. |
| `SPACE_OVERRIDE_COMBINE_REPLACE` | Adds its gravity, then **stops**: lower-priority areas and the world default are ignored. |
| `SPACE_OVERRIDE_REPLACE` | Replaces the gravity with its own and stops. |
| `SPACE_OVERRIDE_REPLACE_COMBINE` | Replaces what was computed so far with its own, but continues with lower-priority areas. |

Areas are evaluated in order of `priority`, highest first; the world's default gravity (the space's own area) comes last, unless a mode stopped the chain. Damping works the same way with `linear_damp_space_override` and `angular_damp_space_override`.

The demo drops four balls: one in plain world gravity, one in "water" (an area that combines a high linear damp), one in a "planet" (point gravity towards a center), and one in a zone where two areas overlap with different priorities.

```ini
; file: gravity/project.godot
config_version=5

[application]
config/name="G06 Gravity"
run/main_scene="res://main.tscn"
```

```ini
; file: gravity/main.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://main.gd" id="1"]

[node name="Main" type="Node2D"]
script = ExtResource("1")
```

```gdscript
# file: gravity/main.gd
extends Node2D

var balls: Dictionary[String, RigidBody2D] = {}
var step: int = 0


func _ready() -> void:
	# Water: extra damping on top of the default. Gravity unchanged.
	var water := _area(Vector2(1000, 0), 400.0)
	water.linear_damp_space_override = Area2D.SPACE_OVERRIDE_COMBINE
	water.linear_damp = 5.0

	# Planet: gravity towards the center of the area, 500 px/s^2 at any distance.
	var planet := _area(Vector2(2000, 0), 400.0)
	planet.gravity_space_override = Area2D.SPACE_OVERRIDE_REPLACE
	planet.gravity_point = true
	planet.gravity_point_center = Vector2.ZERO  # local to the area
	planet.gravity = 500.0

	# Two overlapping zones: "up" has the higher priority, so it wins.
	var down := _area(Vector2(3000, 0), 400.0)
	down.gravity_space_override = Area2D.SPACE_OVERRIDE_REPLACE
	down.gravity_direction = Vector2.DOWN
	down.gravity = 2000.0
	down.priority = 1
	var up := _area(Vector2(3000, 0), 400.0)
	up.gravity_space_override = Area2D.SPACE_OVERRIDE_REPLACE
	up.gravity_direction = Vector2.UP
	up.gravity = 100.0
	up.priority = 2

	balls["world gravity"] = _ball(Vector2(0, 0))
	balls["water (damp 5)"] = _ball(Vector2(1000, 0))
	balls["planet, starts 200 px right"] = _ball(Vector2(2200, 0))
	balls["priority 2 'up' wins"] = _ball(Vector2(3000, 0))


func _area(pos: Vector2, size: float) -> Area2D:
	var area := Area2D.new()
	var cs := CollisionShape2D.new()
	var rect := RectangleShape2D.new()
	rect.size = Vector2(size, size)
	cs.shape = rect
	area.add_child(cs)
	area.position = pos
	add_child(area)
	return area


func _ball(pos: Vector2) -> RigidBody2D:
	var ball := RigidBody2D.new()
	var cs := CollisionShape2D.new()
	var circle := CircleShape2D.new()
	circle.radius = 5.0
	cs.shape = circle
	ball.add_child(cs)
	ball.position = pos
	add_child(ball)
	return ball


func _physics_process(_delta: float) -> void:
	step += 1
	if step in [1, 15, 30]:
		print("t = %.2f s" % (step / 60.0))
		for ball_name: String in balls:
			var ball: RigidBody2D = balls[ball_name]
			# get_gravity() returns the total gravity acting on the body right now.
			print("  %-28s gravity %-14s velocity %s" % [ball_name,
					str(ball.get_gravity().round()), str(ball.linear_velocity.round())])
	if step == 30:
		get_tree().quit()
```

```console
$ godot --headless --no-header --fixed-fps 60 --path gravity
t = 0.02 s
  world gravity                gravity (0.0, 0.0)     velocity (0.0, 0.0)
  water (damp 5)               gravity (0.0, 0.0)     velocity (0.0, 0.0)
  planet, starts 200 px right  gravity (0.0, 0.0)     velocity (0.0, 0.0)
  priority 2 'up' wins         gravity (0.0, 0.0)     velocity (0.0, 0.0)
t = 0.25 s
  world gravity                gravity (0.0, 980.0)   velocity (0.0, 226.0)
  water (damp 5)               gravity (0.0, 980.0)   velocity (0.0, 137.0)
  planet, starts 200 px right  gravity (-500.0, -9.0) velocity (-107.0, 15.0)
  priority 2 'up' wins         gravity (0.0, -100.0)  velocity (0.0, -5.0)
t = 0.50 s
  world gravity                gravity (0.0, 980.0)   velocity (0.0, 463.0)
  water (damp 5)               gravity (0.0, 980.0)   velocity (0.0, 178.0)
  planet, starts 200 px right  gravity (-499.0, -23.0) velocity (-228.0, 11.0)
  priority 2 'up' wins         gravity (0.0, -100.0)  velocity (0.0, -30.0)
```

How to read it:

- At the first step every gravity is zero: `get_gravity()` reports what the last step applied, and nothing was applied yet.
- **Water**: the same gravity, but the velocity grows more slowly and levels off. With linear damping *d*, a body approaches the "terminal velocity" *g / d* (here about 980 / 5.1 ≈ 190 px/s, since the area's 5 is combined with the default 0.1).
- **Planet**: gravity points from the ball to the center (`-500` on X). The small Y component is not a bug: in its very first step the ball was not yet known to be inside the area (overlaps are detected during a step and used from the next one), so it got one step of world gravity downwards and is now slightly below the center.
- **Priority**: both areas cover the ball, both use `REPLACE`; the one with priority 2 is evaluated first, and `REPLACE` stops the chain, so the ball floats up at 100 px/s².

`PhysicsBody2D.get_gravity()` / `PhysicsBody3D.get_gravity()` (added in 4.3) works for every body type, so a `CharacterBody` can respect gravity areas too: use `velocity += get_gravity() * delta` instead of a hard-coded constant, and your character walks on planets.

---

## 7. CharacterBody: the basics

### What a character body is

A `CharacterBody2D` / `CharacterBody3D` is a body that **you** move. The engine does not apply gravity, forces or contacts to it; it only answers the question "if I move this far, what do I hit?" and resolves the motion so that the body never ends up inside a wall. That gives you complete control, which is what player characters, NPCs and many enemies need: precise jumps, instant direction changes, no bouncing off corners.

It offers two movement methods:

| Method | What it does | Use for |
|---|---|---|
| `move_and_collide(motion)` | Moves by `motion` (a displacement, **not** a velocity) and **stops** at the first collision. Returns a `KinematicCollision2D/3D` (or `null`). | Bouncing balls, projectiles, custom movement logic, anything where *you* decide what happens on contact. |
| `move_and_slide()` | Moves by `velocity * delta` (it reads the `velocity` property and the physics delta itself), **slides** along what it hits, up to `max_slides` times, updates `velocity`, and records floor/wall/ceiling contacts. Returns `true` if it collided. | Characters: walking, running, jumping, slopes, moving platforms. |

Both use the server's `body_test_motion` internally: they sweep the shape along the motion, find the first time of impact, move up to there (keeping a `safe_margin` gap), and report the contact.

`test_move(from, motion, collision = null, safe_margin = 0.08, recovery_as_collision = false)` answers the same question without moving: "would I hit something?" Use it for AI ("is there a wall ahead?") or to check a crouch-to-stand transition.

### `move_and_collide`: a bouncing ball

```ini
; file: kinematic/project.godot
config_version=5

[application]
config/name="G06 Kinematic"
run/main_scene="res://main.tscn"
```

```ini
; file: kinematic/main.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://main.gd" id="1"]

[node name="Main" type="Node2D"]
script = ExtResource("1")
```

```gdscript
# file: kinematic/main.gd
extends Node2D

var ball: CharacterBody2D
var ball_velocity: Vector2 = Vector2(300, 200)
var step: int = 0
var bounces: int = 0


func _ready() -> void:
	# A 400 x 300 box made of four static walls, its inside from (0, 0) to (400, 300).
	var walls := StaticBody2D.new()
	for r: Rect2 in [Rect2(-20, -20, 440, 20), Rect2(-20, 300, 440, 20),
			Rect2(-20, 0, 20, 300), Rect2(400, 0, 20, 300)]:
		var cs := CollisionShape2D.new()
		var rect := RectangleShape2D.new()
		rect.size = r.size
		cs.shape = rect
		cs.position = r.get_center()
		walls.add_child(cs)
	add_child(walls)

	ball = CharacterBody2D.new()
	var cs := CollisionShape2D.new()
	var circle := CircleShape2D.new()
	circle.radius = 10.0
	cs.shape = circle
	ball.add_child(cs)
	ball.position = Vector2(200, 150)
	add_child(ball)


func _physics_process(delta: float) -> void:
	step += 1
	var collision: KinematicCollision2D = ball.move_and_collide(ball_velocity * delta)
	if collision:
		bounces += 1
		if bounces <= 4:
			print("step %3d: hit at %s, normal %s, travelled %.1f of %.1f px, remainder %.1f px" % [
					step, str(collision.get_position().round()), str(collision.get_normal().snappedf(0.01)),
					collision.get_travel().length(), (ball_velocity * delta).length(),
					collision.get_remainder().length()])
		ball_velocity = ball_velocity.bounce(collision.get_normal())
		# Use the rest of this step's motion in the new direction.
		ball.move_and_collide(collision.get_remainder().bounce(collision.get_normal()))
	if step == 300:
		var r := ball.position
		print("after 5 s: %d bounces, ball at %s, still inside: %s" % [bounces, str(r.round()),
				Rect2(10, 10, 380, 280).grow(0.5).has_point(r)])
		var wall_ahead: bool = ball.test_move(ball.global_transform, ball_velocity.normalized() * 1000.0)
		print("test_move 1000 px ahead finds a wall: ", wall_ahead)
		get_tree().quit()
```

```console
$ godot --headless --no-header --fixed-fps 60 --path kinematic
step  38: hit at (400.0, 277.0), normal (-1.0, 0.0), travelled 6.0 of 6.0 px, remainder 0.0 px
step  42: hit at (370.0, 300.0), normal (0.0, -1.0), travelled 5.9 of 6.0 px, remainder 0.1 px
step 114: hit at (0.0, 50.0), normal (1.0, 0.0), travelled 5.9 of 6.0 px, remainder 0.1 px
step 126: hit at (70.0, 0.0), normal (0.0, 1.0), travelled 5.8 of 6.0 px, remainder 0.2 px
after 5 s: 8 bounces, ball at (180.0, 30.0), still inside: true
test_move 1000 px ahead finds a wall: true
```

Notes:

- The `KinematicCollision2D` tells you everything about the contact: `get_position()` (the contact point), `get_normal()` (pointing away from what was hit), `get_travel()` (how far the body actually moved), `get_remainder()` (the part of the motion that was not done), `get_collider()`, `get_collider_shape()`, `get_collider_velocity()`, `get_angle(up_direction)` and `get_depth()`.
- A collision is reported also when the body *ends* its motion within the safe margin of a wall (step 38: it travelled the full 6 px and is now touching). The next call would hit immediately.
- Bouncing is two lines: reflect the velocity with `Vector2.bounce(normal)` and spend the remainder. With `move_and_slide` you would use `Vector2.slide(normal)` instead, which is what it does internally.
- `test_move` found a wall without moving the ball.

### `move_and_slide` and its properties

`move_and_slide()` is the workhorse. Each call:

1. Takes `velocity` (pixels or meters per second) and the current physics delta.
2. If the body is on a moving platform, first moves it with the platform.
3. Moves, and on each hit **slides** the remaining motion along the surface (up to `max_slides` times, default 4 in 2D and 6 in 3D).
4. Classifies each contact as **floor**, **wall** or **ceiling** by the angle between the contact normal and `up_direction`.
5. Optionally **snaps** the body down to the floor so it does not take off at the top of a slope.
6. Updates `velocity` (for example, sets the vertical part to 0 when you land) and the state queried by `is_on_floor()` and friends.

Call it **once per physics step**, in `_physics_process`, after changing `velocity`. Calling it twice per step doubles the motion and confuses the floor detection.

| Property | Default (2D / 3D) | Meaning |
|---|---|---|
| `motion_mode` | `MOTION_MODE_GROUNDED` | `GROUNDED`: there is a floor, walls and a ceiling (platformers, third-person games). `FLOATING`: everything is a wall (top-down games, space, swimming). |
| `up_direction` | `(0, -1)` / `(0, 1, 0)` | Which way is "up" for floor detection. Change it to walk on walls or ceilings (gravity flips, planets). |
| `floor_max_angle` | 45° (`0.785` rad) | Steepest surface that still counts as floor. Steeper = wall. |
| `floor_stop_on_slope` | `true` | When standing still on a slope, do not slide down because of gravity. |
| `floor_constant_speed` | `false` | Move at the same speed along the slope as on flat ground (otherwise you are slower uphill and faster downhill, because the horizontal velocity is projected onto the slope). |
| `floor_block_on_wall` | `true` | Do not let the body climb walls by sliding along them. |
| `floor_snap_length` | `1` px / `0.1` m | How far down to look for a floor to stick to when walking over a crest or down a slope. Snapping only happens while you are not moving up (it does not cancel jumps). `apply_floor_snap()` forces it. |
| `slide_on_ceiling` | `true` | When you hit a ceiling while jumping, slide along it instead of stopping horizontally. |
| `wall_min_slide_angle` | 15° | In floating mode: minimum angle to slide along a wall instead of stopping. |
| `max_slides` | `4` / `6` | Maximum number of slide iterations per call. |
| `platform_on_leave` | `PLATFORM_ON_LEAVE_ADD_VELOCITY` | What happens to the platform's velocity when you leave it: add it (you keep the momentum of a moving platform), add only the upward part, or nothing. |
| `platform_floor_layers`, `platform_wall_layers` | all / none | Which layers count as moving platforms when touched as floor or as wall. |
| `safe_margin` | `0.08` px / `0.001` m | Extra gap kept from colliders. Larger is more robust against getting stuck, smaller is more precise. Raise it a bit (e.g. 0.1 px, or 0.01 m in 3D) if a character gets stuck on tile seams. |

And the methods that read the result of the last `move_and_slide()`:

| Method | Returns |
|---|---|
| `is_on_floor()`, `is_on_wall()`, `is_on_ceiling()` | Whether the last call touched a floor/wall/ceiling. |
| `is_on_floor_only()`, `is_on_wall_only()`, `is_on_ceiling_only()` | Only that kind of surface. |
| `get_floor_normal()`, `get_floor_angle(up_direction)`, `get_wall_normal()` | Contact details. |
| `get_platform_velocity()` (3D also `get_platform_angular_velocity()`) | Velocity of the platform you stand on. |
| `get_real_velocity()` | The velocity actually achieved (position change / delta), not the requested one. |
| `get_position_delta()`, `get_last_motion()` | Total movement and the last slide segment. |
| `get_slide_collision_count()`, `get_slide_collision(i)`, `get_last_slide_collision()` | Every collision of the last call, as `KinematicCollision2D/3D`. Use these to push rigid bodies or detect what you stomped on. |

---

## 8. CharacterBody2D: platformers and top-down movement

This section builds a complete platformer controller and puts it through a series of scripted tests: jumping, slopes, snapping, one-way platforms and moving platforms. The input comes from real input actions; a test driver presses them with `Input.action_press()`, exactly as a player would, so the controller is the same code you would ship.

### The project

The input map lives in `project.godot`. Each action lists its events; the editor writes many more fields per event, but only the ones you set are needed:

```ini
; file: platformer/project.godot
config_version=5

[application]
config/name="G06 Platformer"
run/main_scene="res://test_driver.tscn"

[input]

move_left={
"deadzone": 0.2,
"events": [Object(InputEventKey,"physical_keycode":65), Object(InputEventKey,"physical_keycode":4194319)]
}
move_right={
"deadzone": 0.2,
"events": [Object(InputEventKey,"physical_keycode":68), Object(InputEventKey,"physical_keycode":4194321)]
}
jump={
"deadzone": 0.2,
"events": [Object(InputEventKey,"physical_keycode":32)]
}

[layer_names]

2d_physics/layer_1="world"
2d_physics/layer_2="player"
2d_physics/layer_3="one_way"
```

(65 is A, 68 is D, 32 is Space, 4194319 and 4194321 are the Left and Right arrow keys; in the editor you set these in **Project > Project Settings > Input Map**.)

The player scene: a `CharacterBody2D` with a capsule. A capsule is the usual choice for characters, because its rounded bottom glides over small steps and seams between tiles instead of catching on them.

```ini
; file: platformer/player.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://player.gd" id="1"]

[sub_resource type="CapsuleShape2D" id="CapsuleShape2D_1"]
radius = 10.0
height = 40.0

[node name="Player" type="CharacterBody2D"]
collision_layer = 2
collision_mask = 5
script = ExtResource("1")

[node name="CollisionShape2D" type="CollisionShape2D" parent="."]
shape = SubResource("CapsuleShape2D_1")
```

`collision_layer = 2` is the "player" layer (bit value 2); `collision_mask = 5` is 1 + 4, the "world" and "one_way" layers.

### The controller

```gdscript
# file: platformer/player.gd
extends CharacterBody2D
## A platformer controller: acceleration, variable jump height, coyote time and jump buffering.

@export var max_speed: float = 200.0           ## px/s
@export var acceleration: float = 1500.0       ## px/s² on the ground
@export var air_acceleration: float = 800.0    ## px/s² in the air
@export var friction: float = 2000.0           ## px/s² when no input on the ground
@export var jump_height: float = 80.0          ## px, apex of a full jump
@export var jump_cut: float = 0.5              ## velocity kept when jump is released early
@export var coyote_time: float = 0.1           ## s, you can still jump after leaving a ledge
@export var jump_buffer: float = 0.1           ## s, a jump pressed just before landing counts
@export var gravity_on_floor: bool = false     ## also apply gravity while standing (see "slopes")

var _coyote_left: float = 0.0
var _buffer_left: float = 0.0


func jump_velocity() -> float:
	# v² = 2 g h  ->  v = sqrt(2 g h), negative because up is -Y in 2D.
	return -sqrt(2.0 * get_gravity().length() * jump_height)


func _physics_process(delta: float) -> void:
	# 1. Gravity (from the world or from any gravity area we are in).
	if not is_on_floor() or gravity_on_floor:
		velocity += get_gravity() * delta

	# 2. Timers for forgiving jumps.
	_coyote_left = coyote_time if is_on_floor() else maxf(_coyote_left - delta, 0.0)
	_buffer_left = jump_buffer if Input.is_action_just_pressed("jump") else maxf(_buffer_left - delta, 0.0)

	# 3. Jump.
	if _buffer_left > 0.0 and _coyote_left > 0.0:
		velocity.y = jump_velocity()
		_buffer_left = 0.0
		_coyote_left = 0.0
	if Input.is_action_just_released("jump") and velocity.y < 0.0:
		velocity.y *= jump_cut  # short hop when the button is released early

	# 4. Horizontal movement.
	var direction: float = Input.get_axis("move_left", "move_right")
	if direction != 0.0:
		var accel: float = acceleration if is_on_floor() else air_acceleration
		velocity.x = move_toward(velocity.x, direction * max_speed, accel * delta)
	elif is_on_floor():
		velocity.x = move_toward(velocity.x, 0.0, friction * delta)

	# 5. Move. Exactly once per physics step.
	move_and_slide()
```

Why each piece is there:

- **Gravity only in the air.** On the floor, `move_and_slide` would cancel it anyway, but adding it there makes the body press into slopes and slide.
- **`get_gravity()`** instead of a constant: the character respects gravity areas and the project setting.
- **The jump velocity is computed from a height.** Designers think in "the jump reaches 80 px", not in "-396 px/s".
- **Coyote time** lets the jump work for 0.1 s after you run off a ledge. **Jump buffering** accepts a jump pressed 0.1 s before landing. Both make a game feel fair; players notice their absence, not their presence.
- **`move_toward` for acceleration** makes the motion frame-rate independent and easy to tune.

### The test driver

The driver builds a small level for each scenario, presses actions on given steps, and prints what the character does. Choose the scenario on the command line after `--`.

```ini
; file: platformer/test_driver.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://test_driver.gd" id="1"]

[node name="TestDriver" type="Node2D"]
script = ExtResource("1")
```

```gdscript
# file: platformer/test_driver.gd
extends Node2D

const PLAYER_SCENE: PackedScene = preload("res://player.tscn")

var player: CharacterBody2D
var step: int = 0
var scenario: String = "jump"
## step -> [action, pressed]
var timeline: Dictionary[int, Array] = {}
var log_every: int = 5
var last_step: int = 60
var extra_log: Callable = func() -> String: return ""
var on_step: Callable = func() -> void: pass


func _ready() -> void:
	for arg: String in OS.get_cmdline_user_args():
		if arg.begins_with("--scenario="):
			scenario = arg.get_slice("=", 1)
	player = PLAYER_SCENE.instantiate()
	add_child(player)
	# Each scenario is a script with a static setup() that builds the level.
	var scenario_script: GDScript = load("res://scenarios/%s.gd" % scenario)
	scenario_script.setup(self)
	print("== scenario: ", scenario)


func _physics_process(_delta: float) -> void:
	# Input.action_press() inside a physics step is seen as "just pressed" by
	# is_action_just_pressed() in the NEXT physics step (checked in this guide).
	step += 1
	if timeline.has(step):
		var event: Array = timeline[step]
		if event[1]:
			Input.action_press(event[0])
		else:
			Input.action_release(event[0])


func _process(_delta: float) -> void:
	# Logged once per frame, after the physics step of this frame (with --fixed-fps 60
	# every frame has exactly one step).
	on_step.call()
	if step % log_every == 0 or timeline.has(step):
		print("step %3d  pos (%6.1f, %6.1f)  vel (%6.1f, %6.1f)  floor %-5s wall %-5s %s" % [
				step, player.position.x, player.position.y, player.velocity.x, player.velocity.y,
				player.is_on_floor(), player.is_on_wall(), extra_log.call()])
	if step >= last_step:
		get_tree().quit()


# --- level helpers ----------------------------------------------------------------

func add_box(rect: Rect2, layer: int = 1) -> StaticBody2D:
	var body := StaticBody2D.new()
	body.collision_layer = 1 << (layer - 1)
	var cs := CollisionShape2D.new()
	var shape := RectangleShape2D.new()
	shape.size = rect.size
	cs.shape = shape
	cs.position = rect.get_center()
	body.add_child(cs)
	add_child(body)
	return body


func add_polygon(points: PackedVector2Array) -> StaticBody2D:
	var body := StaticBody2D.new()
	var poly := CollisionPolygon2D.new()
	poly.polygon = points
	body.add_child(poly)
	add_child(body)
	return body


func press(at_step: int, action: String, release_at: int = -1) -> void:
	timeline[at_step] = [action, true]
	if release_at > 0:
		timeline[release_at] = [action, false]


func floor_angle() -> String:
	return "angle %4.1f°" % rad_to_deg(player.get_floor_angle()) if player.is_on_floor() else ""

```

### Jumping

```gdscript
# file: platformer/scenarios/jump.gd
extends RefCounted
# The ground's top is at y = 0. The capsule is 40 px tall, so standing means y = -20.

static func setup(d: Node2D) -> void:
	d.add_box(Rect2(-500, 0, 1000, 50))
	d.player.position = Vector2(0, -20)
	d.press(10, "jump", 60)           # hold the button: full jump
	d.last_step = 60
```

```console
$ godot --headless --no-header --fixed-fps 60 --path platformer -- --scenario=jump
== scenario: jump
step   5  pos (   0.0,  -20.0)  vel (   0.0,    0.0)  floor true  wall false
step  10  pos (   0.0,  -20.0)  vel (   0.0,    0.0)  floor true  wall false
step  15  pos (   0.0,  -50.3)  vel (   0.0, -330.6)  floor false wall false
step  20  pos (   0.0,  -73.8)  vel (   0.0, -249.0)  floor false wall false
step  25  pos (   0.0,  -90.5)  vel (   0.0, -167.3)  floor false wall false
step  30  pos (   0.0, -100.3)  vel (   0.0,  -85.6)  floor false wall false
step  35  pos (   0.0, -103.4)  vel (   0.0,   -4.0)  floor false wall false
step  40  pos (   0.0,  -99.6)  vel (   0.0,   77.7)  floor false wall false
step  45  pos (   0.0,  -89.1)  vel (   0.0,  159.4)  floor false wall false
step  50  pos (   0.0,  -71.7)  vel (   0.0,  241.0)  floor false wall false
step  55  pos (   0.0,  -47.6)  vel (   0.0,  322.7)  floor false wall false
step  60  pos (   0.0,  -20.0)  vel (   0.0,    0.0)  floor true  wall false
```

What the numbers show:

- The jump was pressed at step 10 but the body leaves the ground at step 11: `Input.is_action_just_pressed()` sees a press made by `Input.action_press()` during a physics step only in the **next** step. With a real keyboard, the press arrives between steps and is seen at the next one; it is the same one-step latency.
- The apex is about 83 px above the start, not the 80 px the formula promises. The formula is for continuous motion; the simulation integrates in steps of 1/60 s, and the first step moves at the full jump speed before gravity has acted. The error is about `v · Δt / 2` (3.3 px here). If exact heights matter (a level designed around them), measure them like this rather than trusting the formula.
- On landing, `move_and_slide` set `velocity.y` to 0 and `is_on_floor()` became true.

### Slopes and walls

```gdscript
# file: platformer/scenarios/slopes.gd
extends RefCounted

static func setup(d: Node2D) -> void:
	# Flat ground, a 30° ramp up, a plateau, then a 60° slope (steeper than floor_max_angle).
	var rise30: float = 200.0 * tan(deg_to_rad(30.0))   # 115.5
	var rise60: float = 60.0 * tan(deg_to_rad(60.0))    # 103.9
	d.add_polygon(PackedVector2Array([
		Vector2(-500, 50), Vector2(-500, 0), Vector2(200, 0),
		Vector2(400, -rise30), Vector2(500, -rise30),
		Vector2(560, -rise30 - rise60), Vector2(800, -rise30 - rise60), Vector2(800, 50),
	]))
	d.player.position = Vector2(0, -20)
	d.press(5, "move_right")
	d.last_step = 200
	d.log_every = 10
	d.extra_log = d.floor_angle
```

```console
$ godot --headless --no-header --fixed-fps 60 --path platformer -- --scenario=slopes
== scenario: slopes
step   5  pos (   0.4,  -20.0)  vel (  25.0,    0.0)  floor true  wall false angle  0.0°
step  10  pos (   8.7,  -20.0)  vel ( 150.0,    0.0)  floor true  wall false angle  0.0°
step  20  pos (  41.7,  -20.1)  vel ( 200.0,    0.0)  floor true  wall false angle  0.0°
step  30  pos (  75.0,  -20.1)  vel ( 200.0,    0.0)  floor true  wall false angle  0.4°
step  40  pos ( 108.3,  -20.1)  vel ( 200.0,    0.0)  floor true  wall false angle  0.2°
step  50  pos ( 141.7,  -20.1)  vel ( 200.0,    0.0)  floor true  wall false angle  0.4°
step  60  pos ( 175.0,  -20.1)  vel ( 200.0,    0.0)  floor true  wall false angle  0.8°
step  70  pos ( 205.6,  -24.8)  vel ( 200.0,    0.0)  floor true  wall false angle 30.0°
step  80  pos ( 230.6,  -39.3)  vel ( 200.0,    0.0)  floor true  wall false angle 30.0°
step  90  pos ( 255.6,  -53.7)  vel ( 200.0,    0.0)  floor true  wall false angle 30.1°
step 100  pos ( 280.6,  -68.1)  vel ( 200.0,    0.0)  floor true  wall false angle 30.1°
step 110  pos ( 305.6,  -82.6)  vel ( 200.0,    0.0)  floor true  wall false angle 30.0°
step 120  pos ( 330.6,  -97.0)  vel ( 200.0,    0.0)  floor true  wall false angle 30.1°
step 130  pos ( 355.6, -111.4)  vel ( 200.0,    0.0)  floor true  wall false angle 30.1°
step 140  pos ( 380.6, -125.9)  vel ( 200.0,    0.0)  floor true  wall false angle 30.1°
step 150  pos ( 408.4, -135.5)  vel ( 200.0,    0.0)  floor true  wall false angle  0.0°
step 160  pos ( 441.7, -135.5)  vel ( 200.0,    0.0)  floor true  wall false angle  0.0°
step 170  pos ( 475.0, -135.5)  vel ( 200.0,    0.0)  floor true  wall false angle  0.0°
step 180  pos ( 494.3, -135.5)  vel (   0.0,    0.0)  floor true  wall true  angle  0.0°
step 190  pos ( 494.3, -135.5)  vel (   0.0,    0.0)  floor true  wall true  angle  0.0°
step 200  pos ( 494.3, -135.5)  vel (   0.0,    0.0)  floor true  wall true  angle  0.0°
```

The run, step by step:

- Steps 5 to 20: acceleration from 0 to `max_speed` (1500 px/s² reaches 200 px/s in 8 steps).
- Steps 70 to 140: on the 30° ramp. `is_on_floor()` stays true and the floor angle is 30°. The horizontal progress drops from 33.3 to 25 px per 10 steps: `move_and_slide` keeps the *velocity's length* when the motion slides along the slope, but part of that motion now goes up. Set `floor_constant_speed = true` to keep the same speed along the ground as on flat ground, whatever the slope.
- Steps 180 and later: the 60° slope is steeper than `floor_max_angle` (45°), so it is a **wall**. The character stops (`velocity.x` is 0 because sliding along a wall that faces the motion leaves nothing) and `is_on_wall()` is true. `floor_block_on_wall = true` (default) is what prevents it from slowly climbing that wall.
- The tiny angles (0.1° to 0.8°) on the flat ground are not a slope: the contact normal between the capsule's round bottom and the ground is computed from the closest points after a slightly imperfect motion, so it wobbles by a fraction of a degree (a test with a plain rectangle as the floor shows the same). Never compare floor angles or normals for exact equality; use a tolerance (`is_equal_approx`, or `get_floor_angle() < deg_to_rad(1.0)`).

### Standing on a slope, and snapping

Two properties control what happens on slopes when there is no input or when the ground falls away:

```gdscript
# file: platformer/scenarios/idle_on_slope.gd
extends RefCounted

static func setup(d: Node2D) -> void:
	# A 30° ramp; the player is dropped onto it and touches nothing.
	d.add_polygon(PackedVector2Array([Vector2(-300, 100), Vector2(300, -246.4), Vector2(300, 100)]))
	d.player.position = Vector2(0, -90)
	d.player.gravity_on_floor = true
	for arg: String in OS.get_cmdline_user_args():
		if arg == "--no-stop":
			d.player.floor_stop_on_slope = false
	d.last_step = 90
	d.log_every = 30
```

```console
$ godot --headless --no-header --fixed-fps 60 --path platformer -- --scenario=idle_on_slope
== scenario: idle_on_slope
step  30  pos (  -2.1,  -93.6)  vel (   0.0,    0.0)  floor true  wall false
step  60  pos (  -2.1,  -93.6)  vel (   0.0,    0.0)  floor true  wall false
step  90  pos (  -2.1,  -93.6)  vel (   0.0,    0.0)  floor true  wall false
$ godot --headless --no-header --fixed-fps 60 --path platformer -- --scenario=idle_on_slope --no-stop
== scenario: idle_on_slope
step  30  pos (  -5.5,  -91.6)  vel (   0.0,    0.0)  floor true  wall false
step  60  pos (  -9.0,  -89.6)  vel (   0.0,    0.0)  floor true  wall false
step  90  pos ( -12.6,  -87.6)  vel (   0.0,    0.0)  floor true  wall false
```

This scenario turns on `gravity_on_floor`, so gravity keeps pulling the character into the ramp. With `floor_stop_on_slope = true` (default), `move_and_slide` cancels the part of that pull that would slide the body down, and the character stays where it landed. With `false`, it slides down the ramp like a box on ice.

Most controllers (including Godot's own *CharacterBody2D: Basic Movement* script template) apply gravity **only in the air**. Then nothing pulls the character along the slope and `floor_stop_on_slope` changes nothing; you can check it by removing the `gravity_on_floor = true` line. Applying gravity on the floor too is useful when you *want* sliding (ice, steep "slide" zones) or when you need a constant downward velocity for other reasons.

Now running *down* a slope. At 200 px/s, a 30° slope drops 1.9 px per step under the character, but `floor_snap_length` is only 1 px by default:

```gdscript
# file: platformer/scenarios/downhill.gd
extends RefCounted

static func setup(d: Node2D) -> void:
	# A plateau at y = 0, then a 30° slope down to the right.
	d.add_polygon(PackedVector2Array([Vector2(-200, 300), Vector2(-200, 0), Vector2(100, 0),
			Vector2(500, 230.9), Vector2(500, 300)]))
	d.player.position = Vector2(0, -20)
	for arg: String in OS.get_cmdline_user_args():
		if arg.begins_with("--snap="):
			d.player.floor_snap_length = arg.get_slice("=", 1).to_float()
	d.press(2, "move_right")
	d.last_step = 110
	d.log_every = 1000  # no per-step lines; on_step prints a summary
	var airborne: Array[int] = [0]  # an array, so that the lambda can modify it
	d.on_step = func() -> void:
		if d.player.position.x > 110.0 and not d.player.is_on_floor():
			airborne[0] += 1
		if d.step == d.last_step:
			print("snap %4.1f px: %2d steps in the air on the slope, now at (%.0f, %.0f)" % [
					d.player.floor_snap_length, airborne[0], d.player.position.x, d.player.position.y])
```

```console
$ godot --headless --no-header --fixed-fps 60 --path platformer -- --scenario=downhill --snap=0
== scenario: downhill
step   2  pos (   0.4,  -20.0)  vel (  25.0,    0.0)  floor true  wall false
snap  0.0 px: 69 steps in the air on the slope, now at (354, 123)
$ godot --headless --no-header --fixed-fps 60 --path platformer -- --scenario=downhill --snap=1
== scenario: downhill
step   2  pos (   0.4,  -20.0)  vel (  25.0,    0.0)  floor true  wall false
snap  1.0 px: 69 steps in the air on the slope, now at (354, 120)
$ godot --headless --no-header --fixed-fps 60 --path platformer -- --scenario=downhill --snap=4
== scenario: downhill
step   2  pos (   0.4,  -20.0)  vel (  25.0,    0.0)  floor true  wall false
snap  4.0 px:  0 steps in the air on the slope, now at (354, 125)
```

With a snap of 0 or 1 px the character spends the **whole** slope in the air: each step it runs off the slope horizontally, falls, lands, and runs off again. That makes `is_on_floor()` flicker (no jump allowed, "falling" animation, landing sounds every few frames). With 4 px of snap, `move_and_slide` pulls the body down onto the slope after each move, and it never leaves the floor. The needed length is about `speed · Δt · tan(slope angle)`, plus a margin: here 200/60 · tan 30° = 1.9 px. A common value for 2D platformers is 8 to 16 px; snapping is automatically suspended while the character moves upwards, so it does not eat jumps.

### One-way platforms

A one-way platform blocks only from one side. In 2D, tick `one_way_collision` on the platform's `CollisionShape2D` (or `CollisionPolygon2D`). The platform then only blocks bodies that come from the side opposite to `one_way_collision_direction`, which defaults to `Vector2(0, 1)`: bodies falling onto it from above. Jumping through from below works automatically.

```gdscript
# file: platformer/scenarios/one_way.gd
extends RefCounted

static func setup(d: Node2D) -> void:
	d.add_box(Rect2(-500, 0, 1000, 50))
	# A thin platform 60 px above the ground, on the "one_way" layer (3).
	var platform: StaticBody2D = d.add_box(Rect2(-100, -60, 200, 10), 3)
	(platform.get_child(0) as CollisionShape2D).one_way_collision = true
	d.player.position = Vector2(0, -20)
	d.press(5, "jump", 40)
	d.last_step = 60
	d.log_every = 5
```

```console
$ godot --headless --no-header --fixed-fps 60 --path platformer -- --scenario=one_way
== scenario: one_way
step   5  pos (   0.0,  -20.0)  vel (   0.0,    0.0)  floor true  wall false
step  10  pos (   0.0,  -50.3)  vel (   0.0, -330.6)  floor false wall false
step  15  pos (   0.0,  -73.8)  vel (   0.0, -249.0)  floor false wall false
step  20  pos (   0.0,  -90.5)  vel (   0.0, -167.3)  floor false wall false
step  25  pos (   0.0, -100.3)  vel (   0.0,  -85.6)  floor false wall false
step  30  pos (   0.0, -103.4)  vel (   0.0,   -4.0)  floor false wall false
step  35  pos (   0.0,  -99.6)  vel (   0.0,   77.7)  floor false wall false
step  40  pos (   0.0,  -89.1)  vel (   0.0,  159.4)  floor false wall false
step  45  pos (   0.0,  -80.0)  vel (   0.0,    0.0)  floor true  wall false
step  50  pos (   0.0,  -80.0)  vel (   0.0,    0.0)  floor true  wall false
step  55  pos (   0.0,  -80.0)  vel (   0.0,    0.0)  floor true  wall false
step  60  pos (   0.0,  -80.0)  vel (   0.0,    0.0)  floor true  wall false
```

The head goes through the platform (at the apex the capsule's center is at y = -103 and its bottom at -83, above the platform's top at -60), and then the character lands **on** it: it stands at y = -80, the platform's top (-60) minus half the capsule. To let the player drop down through it ("down + jump"), take the platform's layer out of the player's mask for a few steps, or call `add_collision_exception_with(platform)` and remove it once the player is below.

One-way collision is a 2D feature. In 3D, the usual technique is a ray or an area below the platform that disables its collision while the player is beneath it.

### Moving platforms

A `CharacterBody` standing on an `AnimatableBody` (or a `RigidBody`, or anything on a layer in `platform_floor_layers`) is carried by it: `move_and_slide` adds the platform's motion before its own. When the character leaves the platform (jumps or walks off), `platform_on_leave` decides what happens to the platform's velocity.

```gdscript
# file: platformer/scenarios/moving_platform.gd
extends RefCounted

static func setup(d: Node2D) -> void:
	var platform := AnimatableBody2D.new()
	var cs := CollisionShape2D.new()
	var rect := RectangleShape2D.new()
	rect.size = Vector2(120, 20)
	cs.shape = rect
	platform.add_child(cs)
	platform.position = Vector2(0, 10)  # top at y = 0
	d.add_child(platform)
	# Move it right at 120 px/s for the whole test, with a tween in the physics step.
	var tween: Tween = d.create_tween().set_process_mode(Tween.TWEEN_PROCESS_PHYSICS)
	tween.tween_property(platform, "position:x", 240.0, 2.0)

	d.player.position = Vector2(0, -20)
	for arg: String in OS.get_cmdline_user_args():
		if arg == "--do-nothing":
			d.player.platform_on_leave = CharacterBody2D.PLATFORM_ON_LEAVE_DO_NOTHING
	d.press(60, "jump", 90)
	d.last_step = 90
	d.log_every = 15
	d.extra_log = func() -> String:
		return "platform x %5.1f  real vel x %5.1f" % [platform.position.x, d.player.get_real_velocity().x]
```

```console
$ godot --headless --no-header --fixed-fps 60 --path platformer -- --scenario=moving_platform
== scenario: moving_platform
step  15  pos (  28.0,  -20.0)  vel (   0.0,    0.0)  floor true  wall false platform x  28.0  real vel x 120.0
step  30  pos (  58.0,  -20.0)  vel (   0.0,    0.0)  floor true  wall false platform x  58.0  real vel x 120.0
step  45  pos (  88.0,  -20.0)  vel (   0.0,    0.0)  floor true  wall false platform x  88.0  real vel x 120.0
step  60  pos ( 118.0,  -20.0)  vel (   0.0,    0.0)  floor true  wall false platform x 118.0  real vel x 120.0
step  75  pos ( 148.0,  -90.5)  vel ( 120.0, -167.3)  floor false wall false platform x 148.0  real vel x 120.0
step  90  pos ( 178.0,  -99.6)  vel ( 120.0,   77.7)  floor false wall false platform x 178.0  real vel x 120.0
$ godot --headless --no-header --fixed-fps 60 --path platformer -- --scenario=moving_platform --do-nothing
== scenario: moving_platform
step  15  pos (  28.0,  -20.0)  vel (   0.0,    0.0)  floor true  wall false platform x  28.0  real vel x 120.0
step  30  pos (  58.0,  -20.0)  vel (   0.0,    0.0)  floor true  wall false platform x  58.0  real vel x 120.0
step  45  pos (  88.0,  -20.0)  vel (   0.0,    0.0)  floor true  wall false platform x  88.0  real vel x 120.0
step  60  pos ( 118.0,  -20.0)  vel (   0.0,    0.0)  floor true  wall false platform x 118.0  real vel x 120.0
step  75  pos ( 120.0,  -90.5)  vel (   0.0, -167.3)  floor false wall false platform x 148.0  real vel x   0.0
step  90  pos ( 120.0,  -99.6)  vel (   0.0,   77.7)  floor false wall false platform x 178.0  real vel x   0.0
```

The character stands still on the platform (`velocity.x` is 0) but travels with it: `get_real_velocity()` reports 120 px/s. When it jumps at step 60:

- with the default `PLATFORM_ON_LEAVE_ADD_VELOCITY`, the platform's velocity is added to the character's own: `velocity.x` becomes 120 and the character keeps moving with the platform while in the air, as physics says it should;
- with `PLATFORM_ON_LEAVE_DO_NOTHING`, it stops dead at x = 120 when it leaves, which feels wrong on a fast platform but is sometimes wanted for precise platforming.

`PLATFORM_ON_LEAVE_ADD_UPWARD_VELOCITY` adds only the upward part (a rising elevator boosts your jump; a sideways platform does not fling you).

The platform was moved by a `Tween` running in the physics step. An `AnimationPlayer` with *Callback Mode Process* set to *Physics* (`callback_mode_process = ANIMATION_CALLBACK_MODE_PROCESS_PHYSICS`) works the same way, as does a `PathFollow2D` moved in `_physics_process`. Moving platforms in `_process` makes characters on them jitter.

### Top-down movement: `MOTION_MODE_FLOATING`

In a top-down game there is no floor and no gravity: every surface is a wall. Use `motion_mode = MOTION_MODE_FLOATING`. The difference shows when the character runs into a wall at a shallow angle. The demo pushes bodies at 200 px/s into a vertical wall at 5°, 10°, 20° and 45° from the wall's normal, in both modes:

```ini
; file: topdown/project.godot
config_version=5

[application]
config/name="G06 Topdown"
```

```gdscript
# file: topdown/topdown.gd
extends SceneTree

const SPEED: float = 200.0
var runs: Array[Dictionary] = []
var step: int = 0


func _initialize() -> void:
	var i: int = 0
	for mode: CharacterBody2D.MotionMode in [CharacterBody2D.MOTION_MODE_FLOATING,
			CharacterBody2D.MOTION_MODE_GROUNDED]:
		for angle: float in [5.0, 10.0, 20.0, 45.0]:
			var origin := Vector2(i * 1000, 0)  # each run far from the others
			i += 1
			var wall := StaticBody2D.new()
			var wall_shape := CollisionShape2D.new()
			var rect := RectangleShape2D.new()
			rect.size = Vector2(20, 2000)
			wall_shape.shape = rect
			wall.add_child(wall_shape)
			wall.position = origin + Vector2(100, 0)
			root.add_child(wall)

			var body := CharacterBody2D.new()
			var body_shape := CollisionShape2D.new()
			var circle := CircleShape2D.new()
			circle.radius = 10.0
			body_shape.shape = circle
			body.add_child(body_shape)
			body.position = origin + Vector2(50, 0)
			body.motion_mode = mode
			root.add_child(body)
			runs.append({"mode": mode, "angle": angle, "body": body,
					"direction": Vector2.RIGHT.rotated(deg_to_rad(angle))})


func _physics_process(_delta: float) -> bool:
	step += 1
	for run: Dictionary in runs:
		var body: CharacterBody2D = run.body
		body.velocity = run.direction * SPEED  # "input": keep pushing into the wall
		body.move_and_slide()
	if step == 60:
		print("mode      angle  speed along the wall (px/s)")
		for run: Dictionary in runs:
			var body: CharacterBody2D = run.body
			print("%-9s %4.0f°  %5.0f" % ["floating" if run.mode == CharacterBody2D.MOTION_MODE_FLOATING
					else "grounded", run.angle, body.get_real_velocity().y])
	return step == 60
```

```console
$ godot --headless --no-header --fixed-fps 60 --path topdown --script topdown.gd
mode      angle  speed along the wall (px/s)
floating     5°      0
floating    10°      1
floating    20°    198
floating    45°    199
grounded     5°     17
grounded    10°     35
grounded    20°     68
grounded    45°    141
```

- **Floating**: below `wall_min_slide_angle` (15°) the body simply stops, which avoids the annoying slow creep along a wall when you push almost straight into it. Above it, the body slides at (nearly) its **full speed**, the way top-down games feel best.
- **Grounded**: the body slides with only the component of the velocity parallel to the wall (200 · sin *angle*: 17, 35, 68, 141 px/s). That is physically "correct", but in a top-down game it feels sticky.

A complete top-down controller is the platformer one without gravity and jumps:

```gdscript
extends CharacterBody2D

@export var speed: float = 220.0
@export var acceleration: float = 2000.0

func _ready() -> void:
	motion_mode = MOTION_MODE_FLOATING

func _physics_process(delta: float) -> void:
	var input: Vector2 = Input.get_vector("move_left", "move_right", "move_up", "move_down")
	velocity = velocity.move_toward(input * speed, acceleration * delta)
	move_and_slide()
```

`Input.get_vector()` returns a vector whose length is at most 1 and applies the actions' dead zones, so diagonal movement is not faster than straight movement.

### Pushing rigid bodies

A `CharacterBody` is kinematic: it pushes rigid bodies with infinite force (they are shoved out of the way) but is never pushed back. For a more controlled push, iterate over the slide collisions and apply an impulse yourself:

```gdscript
const PUSH: float = 40.0

func _physics_process(delta: float) -> void:
	# ... compute velocity ...
	move_and_slide()
	for i: int in get_slide_collision_count():
		var collision: KinematicCollision2D = get_slide_collision(i)
		var rigid := collision.get_collider() as RigidBody2D
		if rigid:
			rigid.apply_central_impulse(-collision.get_normal() * PUSH)
```

To make the character *not* shove rigid bodies at all (only push them with your impulse), remove their layer from the character's mask and detect them with a slightly larger `Area2D` or with `test_move`.

---

## 9. CharacterBody3D: slopes, steps and moving platforms

Everything in the previous section applies to 3D, with meters instead of pixels, `Vector3` instead of `Vector2`, and `up_direction = Vector3.UP`. Defaults differ where units do: `floor_snap_length` is `0.1` m, `safe_margin` is `0.001` m, `max_slides` is `6`.

### A third-person controller

The typical 3D controller turns the 2D input vector into a direction relative to the camera, so that "forward" means "away from the camera":

```gdscript
# file: character3d/player.gd
extends CharacterBody3D

@export var speed: float = 5.0            ## m/s
@export var acceleration: float = 30.0    ## m/s²
@export var jump_height: float = 1.2      ## m
@export var camera: Camera3D              ## optional; movement is relative to it

## Set by tests (or AI) instead of reading the keyboard. Length 0..1, x = right, y = back.
var input_override: Variant = null


func _physics_process(delta: float) -> void:
	if not is_on_floor():
		velocity += get_gravity() * delta
	elif Input.is_action_just_pressed("jump"):
		velocity.y = sqrt(2.0 * get_gravity().length() * jump_height)

	var input: Vector2 = input_override if input_override != null else \
			Input.get_vector("move_left", "move_right", "move_forward", "move_back")
	# Camera-relative: project the camera's axes onto the ground plane.
	var basis_ref: Basis = camera.global_basis if camera else Basis.IDENTITY
	var forward: Vector3 = Vector3(basis_ref.z.x, 0.0, basis_ref.z.z).normalized()
	var right: Vector3 = Vector3(basis_ref.x.x, 0.0, basis_ref.x.z).normalized()
	var wish: Vector3 = right * input.x + forward * input.y

	var horizontal := Vector3(velocity.x, 0.0, velocity.z)
	horizontal = horizontal.move_toward(wish * speed, acceleration * delta)
	velocity.x = horizontal.x
	velocity.z = horizontal.z
	move_and_slide()
```

(`Input.get_vector()` returns `y = +1` for "back", because screen and 2D coordinates grow downwards; the camera's `basis.z` also points backwards, so the two signs match.)

### Ramps, a step, and "legs"

The test runs five characters side by side: towards a 30° ramp, a 50° ramp, a 25 cm step, the same step with a `SeparationRayShape3D` "leg", and onto an elevator and a carousel (both `AnimatableBody3D`).

```ini
; file: character3d/project.godot
config_version=5

[application]
config/name="G06 Character3D"
run/main_scene="res://main.tscn"

[input]

move_left={"deadzone": 0.2, "events": [Object(InputEventKey,"physical_keycode":65)]}
move_right={"deadzone": 0.2, "events": [Object(InputEventKey,"physical_keycode":68)]}
move_forward={"deadzone": 0.2, "events": [Object(InputEventKey,"physical_keycode":87)]}
move_back={"deadzone": 0.2, "events": [Object(InputEventKey,"physical_keycode":83)]}
jump={"deadzone": 0.2, "events": [Object(InputEventKey,"physical_keycode":32)]}

[physics]

3d/physics_engine="Jolt Physics"
```

```ini
; file: character3d/main.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://main.gd" id="1"]

[node name="Main" type="Node3D"]
script = ExtResource("1")
```

```gdscript
# file: character3d/main.gd
extends Node3D

const Player: GDScript = preload("res://player.gd")

var runs: Array[Dictionary] = []
var step: int = 0
var elevator: AnimatableBody3D
var carousel: AnimatableBody3D


func _ready() -> void:
	var lanes: Array[String] = ["ramp 30°", "ramp 50°", "step 25 cm", "step + leg", "elevator", "carousel"]
	for i: int in lanes.size():
		var lane := Node3D.new()
		lane.position = Vector3(0, 0, i * 20)  # 20 m apart, they never meet
		add_child(lane)
		_box(lane, Vector3(40, 1, 10), Vector3(0, -0.5, 0))  # the ground, top at y = 0
		var walk := true
		var legs := false
		match lanes[i]:
			"ramp 30°":
				_box(lane, Vector3(10, 1, 10), Vector3(6, 0, 0), 30.0)
			"ramp 50°":
				_box(lane, Vector3(10, 1, 10), Vector3(6, 0, 0), 50.0)
			"step 25 cm":
				_box(lane, Vector3(10, 0.25, 10), Vector3(7, 0.125, 0))
			"step + leg":
				_box(lane, Vector3(10, 0.25, 10), Vector3(7, 0.125, 0))
				legs = true
			"elevator":
				elevator = _platform(lane, Vector3(4, 0.5, 4), Vector3(0, 0.25, 0))  # top at y = 0.5
				walk = false
			"carousel":
				carousel = _platform(lane, Vector3(6, 0.5, 6), Vector3(0, 0.25, 0))
				walk = false
		var start: Vector3 = Vector3(0, 0.9, 0)  # capsule center 0.9 m above the ground
		if not walk:
			start = Vector3(2.0 if lanes[i] == "carousel" else 0.0, 1.4, 0)  # on the platform
		var player := _player(lane, start, legs)
		runs.append({"name": lanes[i], "player": player, "walk": walk})


func _box(parent: Node3D, size: Vector3, pos: Vector3, tilt_degrees: float = 0.0) -> void:
	var body := StaticBody3D.new()
	var cs := CollisionShape3D.new()
	var shape := BoxShape3D.new()
	shape.size = size
	cs.shape = shape
	body.add_child(cs)
	body.position = pos
	body.rotation.z = deg_to_rad(tilt_degrees)  # a box rotated around its center = a ramp
	parent.add_child(body)


func _platform(parent: Node3D, size: Vector3, pos: Vector3) -> AnimatableBody3D:
	var body := AnimatableBody3D.new()
	var cs := CollisionShape3D.new()
	var shape := BoxShape3D.new()
	shape.size = size
	cs.shape = shape
	body.add_child(cs)
	body.position = pos
	parent.add_child(body)
	return body


func _player(parent: Node3D, pos: Vector3, legs: bool) -> CharacterBody3D:
	var player := CharacterBody3D.new()
	player.set_script(Player)
	var cs := CollisionShape3D.new()
	var capsule := CapsuleShape3D.new()
	capsule.radius = 0.4
	capsule.height = 1.8
	cs.shape = capsule
	player.add_child(cs)
	if legs:
		# Shorter capsule, raised; a downward separation ray of 0.6 m holds it up.
		capsule.height = 1.3
		cs.position.y = 0.25
		var leg := CollisionShape3D.new()
		var ray := SeparationRayShape3D.new()
		ray.length = 0.6
		ray.slide_on_slope = true
		leg.shape = ray
		leg.rotation.x = deg_to_rad(90)  # the ray points along local +Z; rotate it to point down
		leg.position.y = -0.3
		player.add_child(leg)
	player.position = pos
	parent.add_child(player)
	return player


func _physics_process(delta: float) -> void:
	step += 1
	for run: Dictionary in runs:
		var player: CharacterBody3D = run.player
		player.input_override = Vector2(1, 0) if run.walk else Vector2.ZERO  # "right" = +X
	elevator.position.y += 1.0 * delta                      # up at 1 m/s
	carousel.rotation.y += deg_to_rad(90.0) * delta         # 90°/s
	if step == 120:
		print("%-11s %-21s %-6s %-6s %s" % ["lane", "position", "floor", "wall", "floor angle"])
		for run: Dictionary in runs:
			var player: CharacterBody3D = run.player
			print("%-11s %-21s %-6s %-6s %4.1f°" % [run.name, str(player.position.snappedf(0.01)),
					player.is_on_floor(), player.is_on_wall(), rad_to_deg(player.get_floor_angle())])
		print("platform turned %.0f°" % rad_to_deg(carousel.rotation.y))
		var p: CharacterBody3D = runs[5].player
		print("carousel: player went round %.0f°, get_platform_angular_velocity() = %s" % [
				rad_to_deg(Vector2(2, 0).angle_to(Vector2(p.position.x, -p.position.z))),
				p.get_platform_angular_velocity().snappedf(0.01)])
		get_tree().quit()
```

```console
$ godot --headless --no-header --fixed-fps 60 --path character3d 2>/dev/null
lane        position              floor  wall   floor angle
ramp 30°    (8.38, 2.91, 0.0)     true   false  30.0°
ramp 50°    (5.16, 0.9, 0.0)      true   true    0.0°
step 25 cm  (1.63, 0.9, 0.0)      true   true    0.0°
step + leg  (9.54, 1.15, 0.0)     true   false   0.0°
elevator    (0.0, 3.37, 0.0)      true   false   0.0°
carousel    (-2.08, 1.4, -0.11)   true   false   0.0°
platform turned 178°
carousel: player went round 177°, get_platform_angular_velocity() = (0.0, 1.57, 0.0)
```

Lane by lane:

- **Ramp 30°**: the character walked up and is still on the floor, at 30°.
- **Ramp 50°**: steeper than `floor_max_angle` (45°): a wall. It stopped at its foot.
- **Step 25 cm**: a plain capsule cannot climb a step higher than its rounded bottom allows; it is a wall.
- **Step + leg**: the `SeparationRayShape3D` touches the step first and *separates* the body upwards along the ray, so the character glides onto the step (y rose by 0.25). This is the cheapest way to climb stairs and small obstacles. Rays do not stop horizontal motion, so the shorter capsule must stay above the step height. `slide_on_slope = true` keeps the ray from pushing the body sideways on slopes.
- **Elevator**: the platform rose 2 m in 2 s and the character with it (from 1.4 to 3.37: it stands 0.03 m deeper than at the start because of the snap and the safe margin).
- **Carousel**: a `CharacterBody3D` on a rotating `AnimatableBody3D` is turned with it: `get_platform_angular_velocity()` reports 90°/s (1.57 rad/s) around Y. Its own orientation is not turned; if the character must keep facing the same way relative to the platform, rotate it yourself by `get_platform_angular_velocity().y * delta`.

> **A lesson from writing this example.** In its first version, the elevator and the carousel were flush with the ground (both tops at y = 0). With Godot Physics the character rode them; with Jolt it stood still while the carousel turned under it. The reason was not Jolt: two floors at exactly the same height touch the capsule at the same time, and which one becomes "the floor" (and therefore the platform) is arbitrary. Raising the platforms 0.5 m fixed it for both engines. If a character is not carried by a platform, check what `get_slide_collision(i).get_collider()` and a ray down from its feet return.

### Stairs without separation rays

Separation rays are simple but have limits: the character "floats" by the ray length, and very fast motion may clip edges. The other common technique is a **step-up test**, done by hand before `move_and_slide()`: when the body is on the floor and hits a wall, `test_move` a copy of its transform upwards by the maximum step height, then forwards; if that is free, move the body up and let snapping put it down on the step. A sketch:

```gdscript
const MAX_STEP: float = 0.35

func _try_step_up(motion: Vector3) -> void:
	var horizontal := Vector3(motion.x, 0.0, motion.z)
	if not is_on_floor() or horizontal.is_zero_approx():
		return
	if not test_move(global_transform, horizontal):
		return  # nothing in the way
	var raised: Transform3D = global_transform.translated(Vector3.UP * MAX_STEP)
	if test_move(global_transform, Vector3.UP * MAX_STEP):
		return  # no head room
	if test_move(raised, horizontal):
		return  # still blocked: a real wall, not a step
	global_position.y += MAX_STEP  # floor snap brings us down onto the step
```

Call it with `velocity * delta` just before `move_and_slide()`, and give the character a `floor_snap_length` at least as large as `MAX_STEP`, so that it lands on the step instead of falling from 35 cm.

### Other 3D character tips

- **Rotate the model, not the body**: keep the `CharacterBody3D` upright and rotate a child mesh towards the movement direction (`model.rotation.y = lerp_angle(model.rotation.y, atan2(-velocity.x, -velocity.z), 10.0 * delta)`). The capsule is symmetric anyway.
- **First-person**: rotate the body around Y with the mouse and a child camera pivot around X, and use `-global_basis.z` as forward.
- **`up_direction` for planets**: set `up_direction = -get_gravity().normalized()` every step and align the body's basis with it, and the same code walks around a sphere with point gravity ([section 6](#6-areas)).
- **Crouching**: change the capsule height (shared shapes! make it unique), and before standing up check with `test_move` or a `ShapeCast3D` that there is room above.
- **Pushing rigid bodies**: same as in 2D, with `KinematicCollision3D` and `apply_impulse(-normal * force, position - rigid.global_position)`.

---

## 10. RigidBody: mass, forces and impulses

### What the simulation does each step

A `RigidBody2D` / `RigidBody3D` is moved by the engine. Each physics step, for each awake rigid body, the solver:

1. **Integrates forces**: adds gravity (times `gravity_scale`), constant forces and the forces you applied this step to the velocity: `v += (F / m) · Δt`, and likewise for torque and angular velocity (through the inverse inertia tensor). Then it applies damping.
2. **Detects contacts** with other bodies (broad phase with bounding boxes, then narrow phase with exact shapes).
3. **Solves contacts and joints**: computes impulses that stop bodies from interpenetrating, with friction and bounce, iterating a few times (the solver iterations) because each contact affects the others.
4. **Integrates velocities** into new positions and rotations.
5. **Puts bodies to sleep** when they barely moved for a while.

You influence the body through its **properties** and **forces**, not by setting its position. Setting `position` or `rotation` of an active `RigidBody` from code fights the simulation (it is overwritten by the next step, or teleports the body without informing contacts). To place a rigid body, do it before adding it to the tree, freeze it, or set `state.transform` inside `_integrate_forces` ([section 11](#11-rigidbody-_integrate_forces-sleeping-freezing-ccd-and-contacts)).

### Mass, inertia, center of mass

| Property | Default | Meaning |
|---|---|---|
| `mass` | `1.0` (kg in 3D) | Resistance to linear acceleration. Only *ratios* of masses matter for collisions between bodies. |
| `inertia` | `0` = automatic | Resistance to angular acceleration. Computed from the shapes and the mass unless you set it (2D: a float; 3D: the diagonal of the inertia tensor in local axes). |
| `center_of_mass_mode`, `center_of_mass` | `AUTO` | `AUTO` puts it at the shapes' center; `CUSTOM` lets you lower it (a car that does not tip over, a weeble toy). |
| `gravity_scale` | `1.0` | Multiplies gravity for this body (0: floats; negative: falls up). |
| `linear_damp`, `angular_damp`, `*_damp_mode` | `0`, `DAMP_MODE_COMBINE` | Extra damping, added to (combine) or replacing (replace) the project default (`physics/2d/default_linear_damp` = 0.1, `3d` = 0.1) and area overrides. |
| `lock_rotation` | `false` | Never rotate (a rigid-body character that should stay upright). |
| `physics_material_override` | `null` | Friction and bounce ([section 12](#12-physics-materials-friction-and-bounce)). |

### Forces, impulses and velocities

| Method | Units (3D) | When | Effect |
|---|---|---|---|
| `apply_central_force(force)` | N | Every step, while it lasts | Accelerates; the effect depends on how long you apply it. Cleared after each step. |
| `apply_force(force, position)` | N, m | Every step | Same, at a point **relative to the body's origin, in global orientation**; off-center forces also create torque. |
| `apply_torque(torque)` | N·m | Every step | Angular acceleration. |
| `add_constant_central_force()`, `add_constant_force()`, `add_constant_torque()`, or the `constant_force`/`constant_torque` properties | | Set once | Applied every step until you reset them (thrusters, wind). |
| `apply_central_impulse(impulse)` | N·s | Once | Instant change of velocity: `Δv = J / m` (a kick, an explosion, a jump). |
| `apply_impulse(impulse, position)` | N·s, m | Once | Instant change of linear and angular velocity. |
| `apply_torque_impulse(impulse)` | N·m·s | Once | Instant spin. |
| `linear_velocity`, `angular_velocity` | m/s, rad/s | Any time | Overwrite the velocity (fine for initial velocities and occasional resets; it ignores mass). |
| `set_axis_velocity(v)` | m/s | Any time | Sets the velocity along one axis, keeps the others (a jump that ignores the current fall speed). |

Rule of thumb: **forces** for things that last (engines, springs, wind), **impulses** for events (hits, jumps, explosions), **velocity** for initial conditions.

**New in 4.8:** `get_velocity_at_position(global_point)` and `get_velocity_at_local_position(local_point)` return the velocity of a point of the body, linear plus rotational (`v + ω × r`). Before 4.8 you computed it yourself (`linear_velocity + angular_velocity.cross(point - global_position - center_of_mass)`). Useful for friction effects, sparks and sounds at the contact point, or a character standing on a spinning rigid platform.

The demo applies each kind of push to a 2 kg box (1 × 1 × 1 m) in zero gravity:

```ini
; file: rigid/project.godot
config_version=5

[application]
config/name="G06 Rigid"
run/main_scene="res://forces.tscn"

[physics]

3d/physics_engine="Jolt Physics"
3d/default_gravity=0.0
3d/default_linear_damp=0.0
3d/default_angular_damp=0.0
```

```ini
; file: rigid/forces.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://forces.gd" id="1"]

[node name="Forces" type="Node3D"]
script = ExtResource("1")
```

```gdscript
# file: rigid/forces.gd
extends Node3D

var boxes: Dictionary[String, RigidBody3D] = {}
var step: int = 0


func _ready() -> void:
	var names: Array[String] = ["central impulse 4 N·s", "force 4 N for 1 s", "impulse 4 N·s at edge",
			"torque impulse 1", "constant force 1 N"]
	for i: int in names.size():
		var box := RigidBody3D.new()
		var cs := CollisionShape3D.new()
		cs.shape = BoxShape3D.new()  # 1 m cube
		box.add_child(cs)
		box.mass = 2.0
		box.position = Vector3(0, i * 10, 0)  # far apart
		box.can_sleep = false
		add_child(box)
		boxes[names[i]] = box
	# Impulses: once.
	boxes["central impulse 4 N·s"].apply_central_impulse(Vector3(4, 0, 0))
	boxes["impulse 4 N·s at edge"].apply_impulse(Vector3(4, 0, 0), Vector3(0, 0.5, 0))
	boxes["torque impulse 1"].apply_torque_impulse(Vector3(0, 1, 0))
	boxes["constant force 1 N"].constant_force = Vector3(1, 0, 0)
	var inv: Basis = boxes["torque impulse 1"].get_inverse_inertia_tensor()
	print("in _ready, inverse inertia: ", inv.x.x, " (not computed yet)")


func _physics_process(_delta: float) -> void:
	step += 1
	if step <= 60:
		boxes["force 4 N for 1 s"].apply_central_force(Vector3(4, 0, 0))  # every step, for 60 steps
	if step == 60:
		var inv: Basis = boxes["torque impulse 1"].get_inverse_inertia_tensor()
		print("automatic inertia of a 2 kg unit cube: %.4f kg·m² (formula m·(a²+b²)/12 = %.4f)" % [
				1.0 / inv.x.x, 2.0 * (1.0 + 1.0) / 12.0])
		print("after 1 s:")
		for box_name: String in boxes:
			var box: RigidBody3D = boxes[box_name]
			print("  %-24s v = %-17s ω = %-17s" % [box_name, str(box.linear_velocity.snappedf(0.01)),
					str(box.angular_velocity.snappedf(0.01))])
		var spinning: RigidBody3D = boxes["impulse 4 N·s at edge"]
		var corner: Vector3 = spinning.global_position + spinning.global_basis * Vector3(0.5, 0.5, 0.5)
		print("New in 4.8: velocity of a corner of the spinning box: ",
				spinning.get_velocity_at_position(corner).snappedf(0.01), ", of its center: ",
				spinning.get_velocity_at_local_position(Vector3.ZERO).snappedf(0.01))
		get_tree().quit()
```

```console
$ godot --headless --no-header --fixed-fps 60 --path rigid 2>/dev/null
in _ready, inverse inertia: 1.0 (not computed yet)
automatic inertia of a 2 kg unit cube: 0.3333 kg·m² (formula m·(a²+b²)/12 = 0.3333)
after 1 s:
  central impulse 4 N·s    v = (2.0, 0.0, 0.0)   ω = (0.0, 0.0, 0.0)
  force 4 N for 1 s        v = (1.97, 0.0, 0.0)  ω = (0.0, 0.0, 0.0)
  impulse 4 N·s at edge    v = (2.0, 0.0, 0.0)   ω = (0.0, 0.0, -6.0)
  torque impulse 1         v = (0.0, 0.0, 0.0)   ω = (0.0, 3.0, 0.0)
  constant force 1 N       v = (0.49, 0.0, 0.0)  ω = (0.0, 0.0, 0.0)
New in 4.8: velocity of a corner of the spinning box: (5.9, -1.66, 0.0), of its center: (2.0, 0.0, 0.0)
```

Reading the results:

- The inertia is computed when the body enters the simulation, not in `_ready` (it still shows the placeholder 1.0 there). After the first step it is the textbook value for a cube, `m(a² + b²)/12 = 0.333`.
- The central impulse of 4 N·s on 2 kg gave exactly 2 m/s, immediately.
- The force of 4 N should give 2 m/s after one second, but shows 1.97: the force applied in step 60 is integrated *after* this print, so 59 of the 60 pushes have been applied. The same applies to the constant force (59/60 · 0.5).
- The same 4 N·s applied 0.5 m above the center gave the same linear velocity **and** a spin of `r × J / I = 0.5 · 4 / 0.333 = 6` rad/s (negative around Z: the top is pushed towards +X).
- The torque impulse of 1 gave `1 / 0.333 = 3` rad/s.
- The corner of the spinning box moves at the center's 2 m/s plus the rotational part.

### A falling stack: why Jolt, and what tuning does

Stacks are the classic stress test of a physics engine: every box rests on the one below, errors accumulate upwards, and a weak solver makes towers jitter, creep and fall. This demo drops a tower of twenty 1 m boxes, each slightly offset, and reports every 2.5 seconds for 10 seconds.

```ini
; file: stack/project.godot
config_version=5

[application]
config/name="G06 Stack"
run/main_scene="res://stack.tscn"

[physics]

3d/physics_engine="Jolt Physics"
```

```ini
; file: stack/stack.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://stack.gd" id="1"]

[sub_resource type="BoxShape3D" id="ground_shape"]
size = Vector3(20, 1, 20)

[node name="Stack" type="Node3D"]
script = ExtResource("1")

[node name="Ground" type="StaticBody3D" parent="."]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, -0.5, 0)

[node name="CollisionShape3D" type="CollisionShape3D" parent="Ground"]
shape = SubResource("ground_shape")
```

```gdscript
# file: stack/stack.gd
extends Node3D

const COUNT: int = 20
var boxes: Array[RigidBody3D] = []
var step: int = 0


func _ready() -> void:
	var shape := BoxShape3D.new()  # one shared 1 m cube shape: sharing is fine and saves memory
	for i: int in COUNT:
		var box := RigidBody3D.new()
		var cs := CollisionShape3D.new()
		cs.shape = shape
		box.add_child(cs)
		# Stacked with a 2 cm gap, every other box shifted 5 cm to the side.
		box.position = Vector3(0.05 * (i % 2), 0.5 + i * 1.02, 0)
		add_child(box)
		boxes.append(box)
	print("engine: %s, %d ticks/s" % [ProjectSettings.get_setting("physics/3d/physics_engine"),
			Engine.physics_ticks_per_second])


func _physics_process(_delta: float) -> void:
	step += 1
	var ticks: int = Engine.physics_ticks_per_second
	if step % (ticks * 5 / 2) == 0:
		var top: RigidBody3D = boxes[-1]
		var asleep: int = boxes.filter(func(b: RigidBody3D) -> bool: return b.sleeping).size()
		print("t = %4.1f s  top box at %-21s tower height %6.3f m  asleep %2d/%d" % [
				float(step) / ticks, "(%.2f, %.2f, %.2f)" % [top.position.x, top.position.y, top.position.z],
				top.position.y + 0.5, asleep, COUNT])
	if step == ticks * 10:
		get_tree().quit()
```

First with the defaults, then with Godot Physics, then with Jolt and more solver iterations, and finally with Jolt at 120 physics ticks per second (note `--fixed-fps 120`, so that each frame still runs one step):

```console
$ godot --headless --no-header --fixed-fps 60 --path stack 2>/dev/null
engine: Jolt Physics, 60 ticks/s
t =  2.5 s  top box at (0.01, 19.43, 0.13)   tower height 19.935 m  asleep  0/20
t =  5.0 s  top box at (-0.30, 19.42, 0.72)  tower height 19.915 m  asleep  0/20
t =  7.5 s  top box at (-1.63, 19.25, 2.12)  tower height 19.748 m  asleep  0/20
t = 10.0 s  top box at (-8.06, 9.89, 9.46)   tower height 10.389 m  asleep  0/20
$ printf '[physics]\n3d/physics_engine="GodotPhysics3D"\n' > stack/override.cfg
$ godot --headless --no-header --fixed-fps 60 --path stack 2>/dev/null
engine: GodotPhysics3D, 60 ticks/s
t =  2.5 s  top box at (-1.23, 7.06, 0.02)   tower height  7.557 m  asleep  0/20
t =  5.0 s  top box at (-4.21, 0.49, -1.48)  tower height  0.994 m  asleep  3/20
t =  7.5 s  top box at (-4.21, 0.49, -1.48)  tower height  0.994 m  asleep 20/20
t = 10.0 s  top box at (-4.21, 0.49, -1.48)  tower height  0.994 m  asleep 20/20
$ printf '[physics]\njolt_physics_3d/simulation/velocity_steps=30\njolt_physics_3d/simulation/position_steps=6\n' > stack/override.cfg
$ godot --headless --no-header --fixed-fps 60 --path stack 2>/dev/null
engine: Jolt Physics, 60 ticks/s
t =  2.5 s  top box at (-0.00, 19.46, -0.11) tower height 19.964 m  asleep  0/20
t =  5.0 s  top box at (0.06, 19.46, -0.08)  tower height 19.964 m  asleep  0/20
t =  7.5 s  top box at (0.08, 19.46, -0.01)  tower height 19.964 m  asleep 20/20
t = 10.0 s  top box at (0.08, 19.46, -0.01)  tower height 19.964 m  asleep 20/20
$ printf '[physics]\ncommon/physics_ticks_per_second=120\n' > stack/override.cfg
$ godot --headless --no-header --fixed-fps 120 --path stack 2>/dev/null
engine: Jolt Physics, 120 ticks/s
t =  2.5 s  top box at (0.05, 19.49, 0.01)   tower height 19.986 m  asleep 20/20
t =  5.0 s  top box at (0.05, 19.49, 0.01)   tower height 19.986 m  asleep 20/20
t =  7.5 s  top box at (0.05, 19.49, 0.01)   tower height 19.986 m  asleep 20/20
t = 10.0 s  top box at (0.05, 19.49, 0.01)   tower height 19.986 m  asleep 20/20
$ rm stack/override.cfg
```

What this shows:

- **Jolt, defaults**: the tower stands for several seconds with each box only 3 mm into the one below (height 19.935 instead of 20), but it is never quite at rest: it rocks by a few centimeters, the rocking grows, and around 10 s it falls.
- **Godot Physics**: the tower collapses in under 2.5 s. Godot Physics is fine for a few bodies in contact, not for tall stacks.
- **Jolt with 30 velocity steps and 6 position steps** (instead of 10 and 2): the solver converges better, the rocking dies out, and all twenty boxes fall asleep at 7.5 s.
- **Jolt at 120 ticks per second**: halving the time step is even more effective. The tower settles within 2.5 s, deeper contacts are smaller (19.986 m), and everything sleeps. It costs twice the CPU of 60 Hz, but for a physics-heavy game that is often the right trade.

Outputs are deterministic here because every run uses the same steps (`--fixed-fps`), the same engine and the same machine; see [section 20](#20-determinism-and-tuning) for what that does and does not guarantee.

---

## 11. RigidBody: `_integrate_forces`, sleeping, freezing, CCD and contacts

### `_integrate_forces`: the safe place to touch the state

`_integrate_forces(state)` is called during the physics step, for this body, **with the body's direct state**: a `PhysicsDirectBodyState2D/3D` object that reads and writes the server's data without delay. Use it when you need to:

- set the position or velocity safely (teleport, respawn, clamp the speed): `state.transform = ...`, `state.linear_velocity = ...`;
- read contacts (with `contact_monitor` on): `state.get_contact_count()`, `get_contact_collider_object(i)`, `get_contact_local_position(i)`, `get_contact_local_normal(i)`, `get_contact_impulse(i)`;
- apply forces that depend on the current state (springs, hover, buoyancy, steering);
- replace the integration altogether with `custom_integrator = true` (the engine then applies no gravity and no damping; you do it in this callback, using `state.step`, `state.total_gravity`, `state.total_linear_damp`).

`_physics_process` runs before the step and sees the state of the previous step; `_integrate_forces` runs inside it. For simple pushes, both work; for anything that reads and then writes the state, prefer `_integrate_forces`.

### Freezing and sleeping

**Sleeping** is an optimization: when a body has moved less than the sleep thresholds (`physics/3d/sleep_threshold_linear` and `..._angular`, or Jolt's own settings) for long enough, the engine stops simulating it until something touches it or you apply a force or change its velocity. `can_sleep = false` keeps it always awake (a player-controlled rigid body), the `sleeping` property tells (and sets) the state, and `sleeping_state_changed` fires when it changes. Sleeping is the main reason why a scene with a thousand resting crates is cheap.

**Freezing** turns the rigid body off: `freeze = true` makes it static (`FREEZE_MODE_STATIC`, default) or kinematic (`FREEZE_MODE_KINEMATIC`). A frozen kinematic body can be moved from code and pushes other bodies like an `AnimatableBody`. Use it for objects that are carried (a box held by the player) or that wait for an event (a crate that falls when shot). Unfreeze, and the simulation takes over again with the velocity you give it.

### The demo

This project collects four small experiments: contacts read in `_integrate_forces`, a hover controller, a safe teleport, and freezing. Each is a standalone script.

```ini
; file: rigid_more/project.godot
config_version=5

[application]
config/name="G06 Rigid More"

[physics]

3d/physics_engine="Jolt Physics"
```

```gdscript
# file: rigid_more/hover_ball.gd
extends RigidBody3D
## Hovers at target_height above the ground with a spring-damper, and reports its contacts.

@export var target_height: float = 2.0
@export var stiffness: float = 40.0   ## N per meter of error (per kg)
@export var damping: float = 8.0      ## N per m/s (per kg)
@export var hover_enabled: bool = false
var teleport_to: Variant = null       ## set from outside; applied safely in _integrate_forces
var _last_contact_count: int = 0


func _init() -> void:
	contact_monitor = true      # needed for contacts and body_entered/exited
	max_contacts_reported = 4   # 0 by default: no contacts would be reported
	var cs := CollisionShape3D.new()
	var sphere := SphereShape3D.new()
	sphere.radius = 0.5
	cs.shape = sphere
	add_child(cs)


func _integrate_forces(state: PhysicsDirectBodyState3D) -> void:
	if teleport_to != null:
		state.transform = Transform3D(Basis.IDENTITY, teleport_to)
		state.linear_velocity = Vector3.ZERO
		teleport_to = null
	if hover_enabled:
		var error: float = target_height - state.transform.origin.y
		var force: float = mass * (stiffness * error - damping * state.linear_velocity.y)
		# Cancel gravity too, so that the spring only fights the error.
		state.apply_central_force(Vector3(0, force, 0) - state.total_gravity * mass)
	# Report contacts only when their number changes, or the log would have one line per step.
	var count: int = state.get_contact_count()
	if count != _last_contact_count:
		_last_contact_count = count
		print("    %d contact(s)" % count)
		for i: int in count:
			print("    with %s at %s, normal %s, impulse %s" % [
					state.get_contact_collider_object(i).name,
					state.get_contact_local_position(i).snappedf(0.01),
					state.get_contact_local_normal(i).snappedf(0.01),
					state.get_contact_impulse(i).snappedf(0.1)])
```

```gdscript
# file: rigid_more/demo.gd
extends SceneTree

const HoverBall: GDScript = preload("res://hover_ball.gd")
var ball: RigidBody3D
var step: int = 0


func _initialize() -> void:
	var ground := StaticBody3D.new()
	ground.name = "Ground"
	var cs := CollisionShape3D.new()
	var box := BoxShape3D.new()
	box.size = Vector3(20, 1, 20)
	cs.shape = box
	ground.add_child(cs)
	ground.position.y = -0.5
	root.add_child(ground)

	ball = HoverBall.new()
	ball.name = "Ball"
	ball.position = Vector3(0, 1.5, 0)
	ball.body_entered.connect(func(body: Node) -> void: print("  body_entered: ", body.name))
	ball.sleeping_state_changed.connect(func() -> void: print("  step %d: sleeping = %s" % [step, ball.sleeping]))
	root.add_child(ball)


func _physics_process(_delta: float) -> bool:
	step += 1
	match step:
		1:
			print("step 1: falling from 1.5 m")
		28, 29:
			print("step %d: y = %.3f" % [step, ball.position.y])
		60:
			print("step 60: y = %.3f, hover on" % ball.position.y)
			ball.hover_enabled = true
			ball.sleeping = false  # it may already be asleep: wake it up
		240:
			print("step 240: hovering at y = %.3f, vy = %.3f; teleport to (5, 4, 0)" % [
					ball.position.y, ball.linear_velocity.y])
			ball.teleport_to = Vector3(5, 4, 0)
		241:
			print("step 241: position %s" % ball.position.snappedf(0.01))
		300:
			print("step 300: freeze (static), then set position")
			ball.hover_enabled = false
			ball.freeze = true
			ball.position = Vector3(0, 3, 0)  # fine while frozen
		330:
			print("step 330: frozen at y = %.2f; unfreeze" % ball.position.y)
			ball.freeze = false
		400:
			print("step 400: y = %.3f" % ball.position.y)
			return true
	return false
```

```console
$ godot --headless --no-header --fixed-fps 60 --path rigid_more --script demo.gd 2>/dev/null
step 1: falling from 1.5 m
step 28: y = 0.486
    1 contact(s)
    with Ground at (0.0, -0.01, 0.0), normal (0.0, 1.0, 0.0), impulse (0.0, 4.5, 0.0)
  body_entered: Ground
step 29: y = 0.486
  step 57: sleeping = true
step 60: y = 0.486, hover on
    0 contact(s)
step 240: hovering at y = 2.000, vy = 0.000; teleport to (5, 4, 0)
step 241: position (5.0, 4.0, 0.0)
step 300: freeze (static), then set position
step 330: frozen at y = 3.00; unfreeze
    1 contact(s)
    with Ground at (0.0, -0.02, 0.0), normal (0.0, 1.0, 0.0), impulse (0.0, 6.9, 0.0)
  body_entered: Ground
step 400: y = 0.484
```

Things worth noticing:

- **Contacts need two settings**: `contact_monitor = true` and `max_contacts_reported > 0`. Without them, `get_contact_count()` is always 0 and `body_entered` never fires. They cost a little, so they are off by default.
- `get_contact_local_position()` is, despite its name, **in global coordinates** (the contact is at y ≈ 0, the ground's surface, not at -0.5 in the ball's space). The "local" means "on this body" as opposed to the collider. The impulse of the landing (4.5 N·s) is the ball's momentum after a 1 m fall: `m · √(2 g h) = 4.43`.
- The ball **fell asleep** at step 57, one second after landing. Changing `hover_enabled` alone would not have woken it, because a sleeping body's `_integrate_forces` is not called. Setting `sleeping = false` does.
- The **hover** is a spring-damper on the height error: after three seconds it is exactly at 2.000 m with no vertical velocity. A critically damped spring has `damping = 2 · √stiffness` (here 12.6); 8 is a bit under-damped and overshoots once.
- The **teleport** happened inside `_integrate_forces` and is visible at the very next step, with no interpolation or contact artifacts.
- While **frozen**, the body ignored gravity and accepted a new `position`; after unfreezing it fell 2.5 m and landed with an impulse of 6.9 N·s.

### Continuous collision detection (CCD)

By default, a rigid body is moved by `velocity · Δt` per step and then checked for overlaps (**discrete** detection). A small, fast body can be on one side of a thin wall in one step and on the other side in the next, without ever overlapping it: it tunnels through, exactly like the fast `Area2D` bullet of [section 6](#6-areas). **CCD** sweeps the body along its motion and catches the first contact.

| | Property | Values |
|---|---|---|
| 2D | `continuous_cd` (`CCDMode`) | `CCD_MODE_DISABLED` (default), `CCD_MODE_CAST_RAY` (cheap: a ray from the center), `CCD_MODE_CAST_SHAPE` (the full shape is swept, more accurate) |
| 3D | `continuous_cd` (`bool`) | `false` (default), `true`. Jolt uses linear casts (tuned by `simulation/continuous_cd_movement_threshold` and `continuous_cd_max_penetration`). |

```gdscript
# file: rigid_more/ccd.gd
extends SceneTree

var runs: Array[Array] = []  # [label, body, wall_x]
var step: int = 0


func _initialize() -> void:
	# 3D: a 10 cm ball at 300 m/s (5 m per step) towards a 20 cm wall at x = 10 m.
	for ccd: bool in [false, true]:
		var z: float = 10.0 if ccd else 0.0
		_wall_3d(Vector3(10, 0, z))
		var ball := RigidBody3D.new()
		var cs := CollisionShape3D.new()
		var sphere := SphereShape3D.new()
		sphere.radius = 0.05
		cs.shape = sphere
		ball.add_child(cs)
		ball.gravity_scale = 0.0
		ball.continuous_cd = ccd
		ball.position = Vector3(0.3, 0, z)
		ball.linear_velocity = Vector3(300, 0, 0)
		root.add_child(ball)
		runs.append(["3D continuous_cd = %s" % ccd, ball, 10.0])
	# 2D: a 2 px ball at 6000 px/s (100 px per step) towards a 10 px wall at x = 1000.
	for mode: RigidBody2D.CCDMode in [RigidBody2D.CCD_MODE_DISABLED, RigidBody2D.CCD_MODE_CAST_RAY,
			RigidBody2D.CCD_MODE_CAST_SHAPE]:
		var y: float = 100.0 * mode
		_wall_2d(Vector2(1000, y))
		var ball := RigidBody2D.new()
		var cs := CollisionShape2D.new()
		var circle := CircleShape2D.new()
		circle.radius = 2.0
		cs.shape = circle
		ball.add_child(cs)
		ball.gravity_scale = 0.0
		ball.continuous_cd = mode
		ball.position = Vector2(30, y)
		ball.linear_velocity = Vector2(6000, 0)
		root.add_child(ball)
		runs.append(["2D " + ["CCD_MODE_DISABLED", "CCD_MODE_CAST_RAY", "CCD_MODE_CAST_SHAPE"][mode],
				ball, 1000.0])


func _wall_3d(pos: Vector3) -> void:
	var wall := StaticBody3D.new()
	var cs := CollisionShape3D.new()
	var box := BoxShape3D.new()
	box.size = Vector3(0.2, 4, 4)
	cs.shape = box
	wall.add_child(cs)
	wall.position = pos
	root.add_child(wall)


func _wall_2d(pos: Vector2) -> void:
	var wall := StaticBody2D.new()
	var cs := CollisionShape2D.new()
	var rect := RectangleShape2D.new()
	rect.size = Vector2(10, 80)
	cs.shape = rect
	wall.add_child(cs)
	wall.position = pos
	root.add_child(wall)


func _physics_process(_delta: float) -> bool:
	step += 1
	if step < 30:
		return false
	for run: Array in runs:
		var body: Node = run[1]
		var x: float = body.position.x
		print("%-30s x = %8.2f  -> %s" % [run[0], x, "stopped by the wall" if x < run[2] else "TUNNELED"])
	return true
```

```console
$ godot --headless --no-header --fixed-fps 60 --path rigid_more --script ccd.gd 2>/dev/null
3D continuous_cd = false       x =   141.73  -> TUNNELED
3D continuous_cd = true        x =     9.86  -> stopped by the wall
2D CCD_MODE_DISABLED           x =  2858.61  -> TUNNELED
2D CCD_MODE_CAST_RAY           x =   993.04  -> stopped by the wall
2D CCD_MODE_CAST_SHAPE         x =  2858.61  -> TUNNELED
```

- **3D**: the 10 cm ball at 300 m/s went straight through the wall without CCD (its positions were x = 0.3, 5.3, 10.3: never inside the 20 cm wall) and was stopped with `continuous_cd = true`.
- **2D**: `CCD_MODE_CAST_RAY` stopped the ball. In this test, `CCD_MODE_CAST_SHAPE` did **not**: with Godot Physics 2D in 4.8 the small, very fast ball still tunneled (in other runs, bigger and slower balls were stopped by it). Test CCD with your real sizes and speeds; for small fast bodies, `CAST_RAY` is the reliable choice.
- CCD costs a sweep per step per body. Enable it only for bodies that are small relative to their speed (bullets, golf balls, fast debris). For bullets that do not need to bounce, a ray query each step ([section 14](#14-direct-space-state-queries)) is even cheaper.

Other ways to fight tunneling: thicker walls (static colliders can be thick: nobody sees the inside of a wall), a higher tick rate, a lower maximum speed, and `WorldBoundaryShape` for the outer limits of the world.

---

## 12. Physics materials: friction and bounce

A `PhysicsMaterial` resource, assigned to `physics_material_override` of a static, animatable or rigid body, has four properties:

| Property | Default | Meaning |
|---|---|---|
| `friction` | `1.0` | 0 = ice, 1 = rubber on concrete. Resistance to sliding. |
| `bounce` | `0.0` | 0 = no bounce, 1 = perfectly elastic. Fraction of the impact speed that is given back. |
| `rough` | `false` | When two materials meet, the friction normally used is the **lower** of the two. A rough material makes its friction win (the higher one is used). |
| `absorbent` | `false` | Bounce values of the two bodies are normally **added**; an absorbent material **subtracts** its bounce instead (a mat that kills bounces). |

`CharacterBody` ignores materials for its own motion (you decide its motion), but its material still matters to rigid bodies that hit it.

The demo drops a ball with `bounce = 0.5` on four floors, and puts boxes on a 20° ramp with different friction. A box stays put on a slope when its friction coefficient is at least `tan(angle)`, here `tan 20° = 0.36`.

```ini
; file: materials/project.godot
config_version=5

[application]
config/name="G06 Materials"
run/main_scene="res://main.tscn"

[physics]

3d/physics_engine="Jolt Physics"
```

```ini
; file: materials/main.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://main.gd" id="1"]

[node name="Main" type="Node3D"]
script = ExtResource("1")
```

```gdscript
# file: materials/main.gd
extends Node3D

var balls: Array[Array] = []   # [label, ball, highest point after the first bounce]
var boxes: Array[Array] = []   # [label, box, start position]
var step: int = 0


func _material(friction: float, bounce: float, rough: bool = false, absorbent: bool = false) -> PhysicsMaterial:
	var m := PhysicsMaterial.new()
	m.friction = friction
	m.bounce = bounce
	m.rough = rough
	m.absorbent = absorbent
	return m


func _static_box(size: Vector3, pos: Vector3, material: PhysicsMaterial, tilt: float = 0.0) -> void:
	var body := StaticBody3D.new()
	var cs := CollisionShape3D.new()
	var box := BoxShape3D.new()
	box.size = size
	cs.shape = box
	body.add_child(cs)
	body.physics_material_override = material
	body.position = pos
	body.rotation.z = deg_to_rad(tilt)
	add_child(body)


func _ready() -> void:
	# Bounce: a ball (bounce 0.5) dropped from 2 m on four floors.
	var floors: Array[Array] = [
		["floor bounce 0", _material(1.0, 0.0)],
		["floor bounce 0.5", _material(1.0, 0.5)],
		["floor bounce 0.3, absorbent", _material(1.0, 0.3, false, true)],
		["floor bounce 1.0", _material(1.0, 1.0)],
	]
	for i: int in floors.size():
		var x: float = i * 5.0
		_static_box(Vector3(4, 1, 4), Vector3(x, -0.5, 0), floors[i][1])
		var ball := RigidBody3D.new()
		var cs := CollisionShape3D.new()
		var sphere := SphereShape3D.new()
		sphere.radius = 0.25
		cs.shape = sphere
		ball.add_child(cs)
		ball.physics_material_override = _material(1.0, 0.5)
		ball.position = Vector3(x, 2.25, 0)  # bottom of the ball at 2 m
		add_child(ball)
		balls.append([floors[i][0], ball, 0.0])

	# Friction: boxes on a 20° ramp (ramp friction 1.0).
	var box_materials: Array[Array] = [
		["box friction 0.2", _material(0.2, 0.0)],
		["box friction 0.5", _material(0.5, 0.0)],
		["ramp 0.2 + box 0.5", _material(0.5, 0.0)],
		["ramp 0.2 + box 0.5 rough", _material(0.5, 0.0, true)],
	]
	for i: int in box_materials.size():
		var z: float = 10.0 + i * 5.0
		var ramp_material: PhysicsMaterial = _material(0.2, 0.0) if i >= 2 else _material(1.0, 0.0)
		_static_box(Vector3(10, 1, 4), Vector3(0, 0, z), ramp_material, 20.0)
		var box := RigidBody3D.new()
		var cs := CollisionShape3D.new()
		cs.shape = BoxShape3D.new()
		box.add_child(cs)
		box.physics_material_override = box_materials[i][1]
		# On the ramp's surface: rotate like the ramp, and lift along its normal.
		box.rotation.z = deg_to_rad(20.0)
		box.position = Vector3(0, 0, z) + Vector3.UP.rotated(Vector3.BACK, deg_to_rad(20.0)) * 1.0
		add_child(box)
		boxes.append([box_materials[i][0], box, box.position])


func _physics_process(_delta: float) -> void:
	step += 1
	for entry: Array in balls:
		var ball: RigidBody3D = entry[1]
		if step > 45:  # after the first impact (the fall from 2 m takes about 0.64 s)
			entry[2] = maxf(entry[2], ball.position.y - 0.25)
	if step == 150:
		print("ball bounce 0.5 dropped from 2 m:")
		for entry: Array in balls:
			print("  %-30s first rebound %.2f m" % [entry[0], entry[2]])
		print("boxes on a 20° ramp (tan 20° = 0.36), ramp friction 1.0 unless noted:")
		for entry: Array in boxes:
			var box: RigidBody3D = entry[1]
			print("  %-30s slid %.2f m" % [entry[0], box.position.distance_to(entry[2])])
		get_tree().quit()
```

```console
$ godot --headless --no-header --fixed-fps 60 --path materials 2>/dev/null
ball bounce 0.5 dropped from 2 m:
  floor bounce 0                 first rebound 0.42 m
  floor bounce 0.5               first rebound 1.83 m
  floor bounce 0.3, absorbent    first rebound 0.02 m
  floor bounce 1.0               first rebound 1.83 m
boxes on a 20° ramp (tan 20° = 0.36), ramp friction 1.0 unless noted:
  box friction 0.2               slid 4.32 m
  box friction 0.5               slid 0.00 m
  ramp 0.2 + box 0.5             slid 4.32 m
  ramp 0.2 + box 0.5 rough       slid 0.00 m
```

How the values combine (with Jolt; Godot Physics uses the same rules):

- **Bounce adds up** and is capped at 1. Ball 0.5 on floor 0 bounces with 0.5: it should rise to `0.5² · 2 m = 0.5 m` and reaches 0.42 m (Jolt loses a little energy in the contact). On floor 0.5 the sum is 1.0, and the ball comes back to 1.83 m of the 2 m. Floor 1.0 gives the same result: 1.5 is capped at 1.
- **An absorbent material subtracts** its bounce: 0.5 − 0.3 = 0.2, and the ball barely leaves the floor (`0.2² · 2 = 0.08 m` in theory, 0.02 m here).
- **Friction uses the lower value**: a box with 0.2 slides (0.2 < 0.36) even on a ramp of 1.0, and a 0.5 box slides on a 0.2 ramp. A **rough** material imposes its own (higher) value: the rough 0.5 box holds on the 0.2 ramp.

A practical setup: give the level a material with `friction = 1` and leave dynamic objects at their own values (the lower one wins, so the object decides), and mark special surfaces (ice: `friction 0.05`, trampolines: `bounce 1` and the player's object `bounce 0`) explicitly. Remember that a `PhysicsMaterial` is a shared resource: changing it at run time changes every body that uses it.

Real bounces depend on more than `bounce`: Jolt ignores bounce below `simulation/bounce_velocity_threshold` (1 m/s by default) so that resting objects do not vibrate, and damping steals some energy in flight.

---

## 13. RayCast and ShapeCast nodes

A **ray cast** answers "what is the first thing along this line?". A **shape cast** answers "if I sweep this shape along this line, what does it hit first, and what does it touch?". Godot gives you both as nodes, which query the space automatically **every physics step**, and as direct queries ([section 14](#14-direct-space-state-queries)), which run once, when you ask.

| Node | Main properties | Results |
|---|---|---|
| `RayCast2D` / `RayCast3D` | `target_position` (local, relative to the node), `collision_mask`, `collide_with_areas` (false), `collide_with_bodies` (true), `exclude_parent` (true), `hit_from_inside` (false); 3D: `hit_back_faces` (true) | `is_colliding()`, `get_collider()`, `get_collision_point()`, `get_collision_normal()`, `get_collider_shape()`, `get_collider_rid()`; 3D: `get_collision_face_index()` |
| `ShapeCast2D` / `ShapeCast3D` | the same, plus `shape`, `margin`, `max_results` (32) | `get_collision_count()`, `get_collider(i)`, `get_collision_point(i)`, `get_collision_normal(i)`, `get_closest_collision_safe_fraction()`, `get_closest_collision_unsafe_fraction()`, `collision_result` |

Things to know:

- The node updates **during the physics step**, after your `_physics_process`. So in `_physics_process` you read the result of the *previous* step. If you just moved or rotated the ray and need the answer now, call `force_raycast_update()` / `force_shapecast_update()`.
- `exclude_parent = true` makes the ray ignore the body it is attached to, the usual case. Use `add_exception(node)` for other objects to ignore.
- `hit_from_inside = false`: a ray that starts inside a shape does not report it. With `true`, it reports a hit at the origin with a zero normal.
- A shape cast reports **all** shapes it touches at its first point of contact (up to `max_results`), and also shapes it overlaps at its start. A shape cast with `target_position` zero is a cheap overlap test ("is there room to stand up?").
- Every enabled cast node costs a query per step, even if nobody reads it. Disable the ones you do not need (`enabled = false`) and call `force_raycast_update()` when you need them.

### A patrolling enemy

The classic use: an enemy walks until a ray tells it that there is a wall ahead or **no floor** ahead, then turns around.

```ini
; file: casts/project.godot
config_version=5

[application]
config/name="G06 Casts"
run/main_scene="res://main.tscn"
```

```gdscript
# file: casts/patroller.gd
extends CharacterBody2D

@export var speed: float = 120.0
var direction: float = 1.0

@onready var wall_ray: RayCast2D = $WallRay
@onready var floor_ray: RayCast2D = $FloorRay


func _physics_process(delta: float) -> void:
	velocity.x = direction * speed
	if not is_on_floor():
		velocity += get_gravity() * delta
	move_and_slide()
	# The rays update during the physics step, i.e. AFTER this function, so their results
	# describe where we were before move_and_slide(). Ask for fresh results instead:
	wall_ray.force_raycast_update()
	floor_ray.force_raycast_update()
	if is_on_floor() and (wall_ray.is_colliding() or not floor_ray.is_colliding()):
		var reason: String = "wall" if wall_ray.is_colliding() else "ledge"
		direction = -direction
		wall_ray.target_position.x = absf(wall_ray.target_position.x) * direction
		floor_ray.position.x = absf(floor_ray.position.x) * direction
		wall_ray.force_raycast_update()  # mirrored: refresh before the next decision
		floor_ray.force_raycast_update()
		print("  step %3d: turned at x = %5.1f because of a %s" % [Engine.get_physics_frames(), position.x, reason])
```

```ini
; file: casts/main.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://main.gd" id="1"]
[ext_resource type="Script" path="res://patroller.gd" id="2"]

[sub_resource type="RectangleShape2D" id="ground"]
size = Vector2(400, 20)

[sub_resource type="RectangleShape2D" id="wall"]
size = Vector2(20, 100)

[sub_resource type="CapsuleShape2D" id="body"]
radius = 10.0
height = 30.0

[sub_resource type="CircleShape2D" id="probe"]
radius = 12.0

[node name="Main" type="Node2D"]
script = ExtResource("1")

[node name="Ground" type="StaticBody2D" parent="."]
position = Vector2(0, 10)

[node name="Shape" type="CollisionShape2D" parent="Ground"]
shape = SubResource("ground")

[node name="Wall" type="StaticBody2D" parent="."]
position = Vector2(-190, -50)

[node name="Shape" type="CollisionShape2D" parent="Wall"]
shape = SubResource("wall")

[node name="Patroller" type="CharacterBody2D" parent="."]
position = Vector2(0, -15)
script = ExtResource("2")

[node name="Shape" type="CollisionShape2D" parent="Patroller"]
shape = SubResource("body")

[node name="WallRay" type="RayCast2D" parent="Patroller"]
target_position = Vector2(20, 0)

[node name="FloorRay" type="RayCast2D" parent="Patroller"]
position = Vector2(12, 0)
target_position = Vector2(0, 30)

[node name="Probe" type="ShapeCast2D" parent="."]
position = Vector2(0, -200)
shape = SubResource("probe")
target_position = Vector2(0, 400)
```

The ground is 400 px wide (from -200 to 200) with a wall at its left end. The `Probe` is a `ShapeCast2D` that sweeps a circle from high above straight down through the level.

```gdscript
# file: casts/main.gd
extends Node2D

var step: int = 0


func _physics_process(_delta: float) -> void:
	step += 1
	if step == 1:
		# Nothing has been computed yet in the first step: force an update to read it now.
		var probe: ShapeCast2D = $Probe
		print("probe before the first step: colliding = %s" % probe.is_colliding())
		probe.force_shapecast_update()
		print("after force_shapecast_update(): %d collision(s), first: %s at %s, safe fraction %.3f" % [
				probe.get_collision_count(), probe.get_collider(0).name,
				probe.get_collision_point(0).round(), probe.get_closest_collision_safe_fraction()])
	if step == 360:
		get_tree().quit()
```

```console
$ godot --headless --no-header --fixed-fps 60 --path casts
probe before the first step: colliding = false
after force_shapecast_update(): 1 collision(s), first: Patroller at (0.0, -30.0), safe fraction 0.395
  step  95: turned at x = 190.0 because of a ledge
  step 271: turned at x = -162.0 because of a wall
```

- Before the first physics step, the shape cast has no result (`colliding = false`), even though the scene is complete. `force_shapecast_update()` runs the query immediately: the circle, swept from y = -200 downwards, first touches the patroller's head at y = -30, after 39.5% of its motion.
- The patroller turned at the right edge of the ground (its floor ray, 12 px ahead, found nothing) and at the wall.
- The patroller calls `force_raycast_update()` right after `move_and_slide()`. Without it, the rays still describe the previous position, and in the very first step they have no result at all: the first version of this script "turned at a ledge" at step 1, in the middle of the ground, because `floor_ray.is_colliding()` was still `false`. This one-step lag is the most common surprise with cast nodes.

---

## 14. Direct space state queries

### The space state

The nodes are conveniences; the real API is the **direct space state**, an object of type `PhysicsDirectSpaceState2D` / `PhysicsDirectSpaceState3D` that runs a query against a space immediately and returns the result:

```gdscript
var space: PhysicsDirectSpaceState2D = get_world_2d().direct_space_state     # from any Node2D / CanvasItem
var space3d: PhysicsDirectSpaceState3D = get_world_3d().direct_space_state   # from any Node3D
```

It is only safe to use during the physics step: in `_physics_process` (or `_integrate_forces`, through `state.get_space_state()`). The data reflects the positions of the last completed step. With `physics/2d/run_on_separate_thread` (or 3D) enabled, using it outside the physics step is an error.

Every query takes a **parameters object** (since Godot 4.0; Godot 3 used long argument lists):

| Query | Parameters object | Returns (classic API) |
|---|---|---|
| `intersect_ray(params)` | `PhysicsRayQueryParameters2D/3D`: `from`, `to`, `collision_mask`, `exclude`, `collide_with_bodies/areas`, `hit_from_inside`, 3D `hit_back_faces` | `Dictionary`: `position`, `normal`, `collider`, `collider_id`, `rid`, `shape`, 3D also `face_index`. Empty if nothing was hit. |
| `intersect_point(params, max_results = 32)` | `PhysicsPointQueryParameters2D/3D`: `position`, mask, exclude, flags; 2D `canvas_instance_id` | `Array[Dictionary]`: `collider`, `collider_id`, `rid`, `shape` for every shape containing the point |
| `intersect_shape(params, max_results = 32)` | `PhysicsShapeQueryParameters2D/3D`: `shape` (or `shape_rid`), `transform`, `motion`, `margin`, mask, exclude, flags | `Array[Dictionary]`: same keys, every shape overlapping the query shape |
| `cast_motion(params)` | shape parameters, with `motion` | `PackedFloat32Array` `[safe, unsafe]`: fractions of `motion` that can be travelled without touching, and at which contact happens (`[1, 1]` if nothing is hit) |
| `collide_shape(params, max_results = 32)` | shape parameters | `Array` of points, in pairs: point on the query shape, point on the other shape |
| `get_rest_info(params)` | shape parameters | `Dictionary` about the closest contact: `point`, `normal`, `rid`, `collider_id`, `shape`, `linear_velocity` |

Notes:

- `PhysicsRayQueryParameters2D.create(from, to, mask = 0xFFFFFFFF, exclude = [])` is a static shortcut for the most common case.
- `exclude` takes **RIDs** (`body.get_rid()`), not nodes.
- `collide_with_areas` is `false` by default: rays pass through areas unless you ask.
- The queries see bodies at the positions of the last step. A body you created or moved in this `_physics_process` is not where you think yet.

### A tour of every query (2D)

```ini
; file: queries/project.godot
config_version=5

[application]
config/name="G06 Queries"
run/main_scene="res://queries2d.tscn"

[physics]

3d/physics_engine="Jolt Physics"
```

```ini
; file: queries/queries2d.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://queries2d.gd" id="1"]

[node name="Queries2D" type="Node2D"]
script = ExtResource("1")
```

```gdscript
# file: queries/queries2d.gd
extends Node2D


func _ready() -> void:
	# A floor, a crate standing on it, and a trigger area around the crate.
	_body(StaticBody2D.new(), "Floor", Rect2(-500, 0, 1000, 40))
	_body(StaticBody2D.new(), "Crate", Rect2(100, -60, 60, 60))
	var trigger := Area2D.new()
	trigger.name = "Trigger"
	var cs := CollisionShape2D.new()
	var circle := CircleShape2D.new()
	circle.radius = 80.0
	cs.shape = circle
	trigger.add_child(cs)
	trigger.position = Vector2(130, -30)
	add_child(trigger)


func _body(body: CollisionObject2D, body_name: String, rect: Rect2) -> void:
	body.name = body_name
	var cs := CollisionShape2D.new()
	var shape := RectangleShape2D.new()
	shape.size = rect.size
	cs.shape = shape
	cs.position = rect.get_center()
	body.add_child(cs)
	add_child(body)


func _physics_process(_delta: float) -> void:
	# The bodies added in _ready() are already in the space at the first physics step.
	var space: PhysicsDirectSpaceState2D = get_world_2d().direct_space_state

	# 1. intersect_ray: a horizontal ray at y = -30, from the left.
	var ray := PhysicsRayQueryParameters2D.create(Vector2(-300, -30), Vector2(300, -30))
	var hit: Dictionary = space.intersect_ray(ray)
	print("intersect_ray: %s at %s, normal %s" % [hit.collider.name, hit.position, hit.normal])
	ray.collide_with_areas = true
	hit = space.intersect_ray(ray)
	print("  with areas:  %s at %s" % [hit.collider.name, hit.position.round()])
	ray.collide_with_areas = false
	ray.exclude = [get_node("Crate").get_rid()]
	print("  excluding the crate: ", space.intersect_ray(ray))

	# 2. intersect_point: what contains this point?
	var point := PhysicsPointQueryParameters2D.new()
	point.position = Vector2(130, -30)
	point.collide_with_areas = true
	print("intersect_point: ", space.intersect_point(point).map(
			func(r: Dictionary) -> String: return r.collider.name))

	# 3. intersect_shape: what overlaps a 300 px wide box?
	var shape_query := PhysicsShapeQueryParameters2D.new()
	var box := RectangleShape2D.new()
	box.size = Vector2(300, 100)
	shape_query.shape = box
	shape_query.transform = Transform2D(0.0, Vector2(0, -20))
	print("intersect_shape: ", space.intersect_shape(shape_query).map(
			func(r: Dictionary) -> String: return r.collider.name))

	# 4. cast_motion: how far can a 20 px circle move right before touching something?
	var circle := CircleShape2D.new()
	circle.radius = 10.0
	shape_query.shape = circle
	shape_query.transform = Transform2D(0.0, Vector2(-100, -30))
	shape_query.motion = Vector2(400, 0)
	var fractions: PackedFloat32Array = space.cast_motion(shape_query)
	print("cast_motion: safe %.4f, unsafe %.4f -> stops at x = %.1f" % [fractions[0], fractions[1],
			-100.0 + 400.0 * fractions[0]])

	# 5. collide_shape and get_rest_info: a circle that overlaps the crate's left side.
	shape_query.motion = Vector2.ZERO
	shape_query.transform = Transform2D(0.0, Vector2(95, -30))
	var points: Array[Vector2] = space.collide_shape(shape_query)
	print("collide_shape: %d point pairs, first pair %s / %s" % [points.size() / 2, points[0], points[1]])
	var rest: Dictionary = space.get_rest_info(shape_query)
	print("get_rest_info: point %s, normal %s, collider %s" % [rest.point, rest.normal,
			instance_from_id(rest.collider_id).name])
	get_tree().quit()
```

```console
$ godot --headless --no-header --fixed-fps 60 --path queries
intersect_ray: Crate at (100.0, -30.0), normal (-1.0, 0.0)
  with areas:  Trigger at (50.0, -30.0)
  excluding the crate: {  }
intersect_point: ["Crate", "Trigger"]
intersect_shape: ["Crate", "Floor"]
cast_motion: safe 0.4727, unsafe 0.4766 -> stops at x = 89.1
collide_shape: 1 point pairs, first pair (105.0, -30.0) / (100.0, -30.0)
get_rest_info: point (100.0, -30.0), normal (-1.0, 0.0), collider Crate
```

What each query told us:

- **`intersect_ray`** stops at the first hit: the crate's left face at x = 100, with the face's normal. With `collide_with_areas = true`, the trigger's circle is hit first (at x = 50). Excluding the crate's RID leaves nothing: the result is an empty dictionary, so always test `hit.is_empty()` before reading keys.
- **`intersect_point`** lists every shape that contains the point: the crate and (with areas enabled) the trigger.
- **`intersect_shape`** lists every shape overlapping the box. The order is not meaningful.
- **`cast_motion`** says the circle can travel 47.27% of the motion safely (to x = 89.1, its edge 0.9 px before the crate) and touches at 47.66%. Use the *safe* fraction to move, the *unsafe* one to know when contact happens.
- **`collide_shape`** gives the contact points of an overlap, in pairs; **`get_rest_info`** gives the deepest contact with its normal, which is what you need to push something out of a wall.

### Picking 3D objects with the mouse

To find what is under the mouse in 3D, turn the 2D screen position into a ray with the camera (`project_ray_origin()` and `project_ray_normal()`) and cast it. The demo "clicks" at the screen positions of three objects and of the empty sky. It also shows the alternative: with **physics picking** (`Viewport.physics_object_picking = true`, the project setting `physics/common/enable_object_picking` is on by default), every `CollisionObject3D` with `input_ray_pickable = true` receives mouse events through its `input_event` signal, and the engine does the ray cast for you.

```gdscript
# file: queries/pick3d.gd
extends SceneTree

var camera: Camera3D
var objects: Array[CollisionObject3D] = []
var step: int = 0


func _initialize() -> void:
	root.physics_object_picking = true
	camera = Camera3D.new()
	root.add_child(camera)
	camera.look_at_from_position(Vector3(0, 6, 8), Vector3.ZERO)

	objects.append(_object(StaticBody3D.new(), "Floor", Vector3(0, -0.5, 0), Vector3(20, 1, 20)))
	objects.append(_object(RigidBody3D.new(), "Crate", Vector3(-2, 0.5, 0), Vector3.ONE))
	var pickup: Area3D = _object(Area3D.new(), "Pickup", Vector3(2, 0.5, 0), Vector3(0.6, 0.6, 0.6))
	objects.append(pickup)
	for obj: CollisionObject3D in objects:
		obj.input_event.connect(_on_input_event.bind(obj))


func _object(obj: CollisionObject3D, obj_name: String, pos: Vector3, size: Vector3) -> CollisionObject3D:
	obj.name = obj_name
	var cs := CollisionShape3D.new()
	var box := BoxShape3D.new()
	box.size = size
	cs.shape = box
	obj.add_child(cs)
	obj.position = pos
	root.add_child(obj)
	return obj


func _on_input_event(_cam: Node, event: InputEvent, pos: Vector3, _normal: Vector3,
		_shape: int, obj: CollisionObject3D) -> void:
	if event is InputEventMouseButton and event.pressed:
		print("    input_event on %s at %s" % [obj.name, pos.snappedf(0.01)])


func pick(screen_pos: Vector2) -> String:
	var from: Vector3 = camera.project_ray_origin(screen_pos)
	var to: Vector3 = from + camera.project_ray_normal(screen_pos) * 100.0
	var query := PhysicsRayQueryParameters3D.create(from, to)
	query.collide_with_areas = true  # the pickup is an Area3D
	var hit: Dictionary = root.world_3d.direct_space_state.intersect_ray(query)
	return "nothing" if hit.is_empty() else "%s at %s" % [hit.collider.name, hit.position.snappedf(0.01)]


func _physics_process(_delta: float) -> bool:
	step += 1
	if step == 2:
		print("viewport size: ", root.get_visible_rect().size)
		var targets: Dictionary[String, Vector2] = {
			"crate": camera.unproject_position(Vector3(-2, 0.5, 0)),
			"pickup": camera.unproject_position(Vector3(2, 0.5, 0)),
			"floor": camera.unproject_position(Vector3(0, 0, 3)),
			"sky": Vector2(576, 5),
		}
		for target: String in targets:
			var screen_pos: Vector2 = targets[target].round()
			print("click on the %s at %s -> ray hits %s" % [target, screen_pos, pick(screen_pos)])
			# The same click as a real mouse event, for physics picking:
			var click := InputEventMouseButton.new()
			click.button_index = MOUSE_BUTTON_LEFT
			click.pressed = true
			click.position = screen_pos
			root.push_input(click)
	return step == 4
```

Mouse picking needs a real window: with `--headless` the root viewport is only 64 × 64 pixels and physics picking never runs. So this example runs **without** `--headless` (it opens a window for a fraction of a second):

```console
$ godot --no-header --fixed-fps 60 --path queries --script pick3d.gd 2>/dev/null
viewport size: (1152.0, 648.0)
click on the crate at (489.0, 307.0) -> ray hits Crate at (-1.88, 0.83, 0.5)
click on the pickup at (663.0, 307.0) -> ray hits Pickup at (1.93, 0.7, 0.3)
click on the floor at (576.0, 424.0) -> ray hits Floor at (0.0, 0.0, 3.0)
click on the sky at (576.0, 5.0) -> ray hits nothing
    input_event on Crate at (-1.88, 0.83, 0.5)
    input_event on Pickup at (1.93, 0.7, 0.3)
    input_event on Floor at (0.0, 0.0, 3.0)
```

- In 3D the ray hits the crate's front face (z = 0.5), the pickup area (only because `collide_with_areas = true`), and the floor; the sky click finds nothing.
- `camera.unproject_position()` is the inverse operation: from a 3D point to the screen. Together they cover "what is under the cursor" and "where do I draw the health bar above this enemy".
- Physics picking delivered the same three hits as `input_event` signals, during the frame after the clicks. It uses the same ray, from the camera, with the objects' layers (`input_ray_pickable`, and `collision_layer` of the objects is checked against nothing: picking sees every pickable object). For 2D, the same exists with `CollisionObject2D.input_pickable` and `input_event`, and `intersect_point` with the mouse position in world coordinates (`get_global_mouse_position()`).
- The click events are pushed with `Viewport.push_input()`, which is also a handy way to write automated UI and input tests.

---

## 15. New in 4.8: non-allocating queries

### Why

The classic queries return a new `Dictionary` (or an `Array` of dictionaries) for every call. Building a dictionary means allocating memory, hashing string keys and filling values, and then reading it back means looking those keys up again. For one ray per frame that is nothing; for an AI system that casts a few thousand rays per step, it shows up in the profiler.

Godot 4.8 adds a second version of every query that writes into a **result object** you allocate once and reuse. Each method returns `true` if something was found:

| Classic (still available) | New in 4.8 | Result class (2D / 3D) |
|---|---|---|
| `intersect_ray(params) -> Dictionary` | `intersect_ray_into(params, result) -> bool` | `PhysicsIntersectRayResult2D/3D`: `collider`, `collider_id`, `collider_rid`, `collider_shape`, `position`, `normal`; 3D also `collider_face_index` |
| `intersect_point(params, max) -> Array[Dictionary]` | `intersect_point_into(params, result) -> bool` | `PhysicsIntersectPointResult2D/3D`: `max_intersections` (32), `get_intersection_count()`, `get_collider(i)`, `get_collider_id(i)`, `get_collider_rid(i)`, `get_collider_shape(i)` |
| `intersect_shape(params, max) -> Array[Dictionary]` | `intersect_shape_into(params, result) -> bool` | `PhysicsIntersectShapeResult2D/3D`: same as the point result |
| `cast_motion(params) -> PackedFloat32Array` | `cast_motion_into(params, result) -> bool` | `PhysicsCastMotionResult2D/3D`: `safe_fraction`, `unsafe_fraction` |
| `collide_shape(params, max) -> Array` | `collide_shape_into(params, result) -> bool` | `PhysicsCollideShapeResult2D/3D`: `max_collisions` (32), `get_collision_count()`, `get_point_on_queried_shape(i)`, `get_point_on_colliding_shape(i)` |
| `get_rest_info(params) -> Dictionary` | `get_rest_info_into(params, result) -> bool` | `PhysicsGetRestInfoResult2D/3D`: `point`, `normal`, `collider_id`, `collider_rid`, `collider_shape`, `collider_velocity` |

The result objects are `RefCounted` and their properties are read-only; the maximum number of results is set on the result object (`max_intersections`, `max_collisions`) instead of as an argument. Besides speed, you get **typed** results: `result.position` is a `Vector3` the editor knows about, while `hit.position` on a dictionary is a `Variant` and a typo in a key is only found at run time. The old methods are not deprecated.

### Both APIs side by side, and a benchmark

```gdscript
# file: queries/into.gd
extends SceneTree

const RAYS: int = 100_000


func _initialize() -> void:
	# A grid of 400 boxes on a floor, 3 m apart.
	var shape := BoxShape3D.new()
	for x: int in 20:
		for z: int in 20:
			var body := StaticBody3D.new()
			body.name = "Box_%d_%d" % [x, z]
			var cs := CollisionShape3D.new()
			cs.shape = shape
			body.add_child(cs)
			body.position = Vector3(x * 3, 0.5, z * 3)
			root.add_child(body)


func _physics_process(_delta: float) -> bool:
	var space: PhysicsDirectSpaceState3D = root.world_3d.direct_space_state
	var query := PhysicsRayQueryParameters3D.create(Vector3(-5, 0.5, 0), Vector3(100, 0.5, 0))

	# Classic: a new Dictionary per call.
	var hit: Dictionary = space.intersect_ray(query)
	print("intersect_ray:      %s at %s" % [hit.collider.name, hit.position])
	# 4.8: one result object, reused.
	var ray_result := PhysicsIntersectRayResult3D.new()
	if space.intersect_ray_into(query, ray_result):
		print("intersect_ray_into: %s at %s, normal %s" % [ray_result.collider.name,
				ray_result.position, ray_result.normal])

	var shape_query := PhysicsShapeQueryParameters3D.new()
	var big := SphereShape3D.new()
	big.radius = 4.0
	shape_query.shape = big
	shape_query.transform = Transform3D(Basis.IDENTITY, Vector3(6, 0, 6))
	var overlaps := PhysicsIntersectShapeResult3D.new()
	overlaps.max_intersections = 64
	space.intersect_shape_into(shape_query, overlaps)
	print("intersect_shape:      %d bodies" % space.intersect_shape(shape_query, 64).size())
	print("intersect_shape_into: %d bodies" % overlaps.get_intersection_count())

	var small := SphereShape3D.new()
	small.radius = 0.4
	shape_query.shape = small
	shape_query.transform = Transform3D(Basis.IDENTITY, Vector3(-5, 0.5, 0))
	shape_query.motion = Vector3(20, 0, 0)
	var motion := PhysicsCastMotionResult3D.new()
	space.cast_motion_into(shape_query, motion)
	print("cast_motion: %s" % space.cast_motion(shape_query))
	print("cast_motion_into: safe %.4f unsafe %.4f" % [motion.safe_fraction, motion.unsafe_fraction])

	shape_query.motion = Vector3.ZERO
	shape_query.transform = Transform3D(Basis.IDENTITY, Vector3(0, 0.5, 3.8))  # 0.1 m into Box_0_1
	var rest := PhysicsGetRestInfoResult3D.new()
	if space.get_rest_info_into(shape_query, rest):
		print("get_rest_info_into: %s, point %s, normal %s" % [instance_from_id(rest.collider_id).name,
				rest.point.snappedf(0.01), rest.normal.snappedf(0.01)])

	# Benchmarks: the same rays with both APIs.
	_benchmark(space, "long rays through the grid", Vector3(105, 0, 0))
	_benchmark(space, "short rays, one box each", Vector3(5, 0, 0))
	return true


func _benchmark(space: PhysicsDirectSpaceState3D, label: String, length: Vector3) -> void:
	var queries: Array[PhysicsRayQueryParameters3D] = []
	for i: int in 100:
		var from := Vector3(-2, 0.5, i * 0.6)
		queries.append(PhysicsRayQueryParameters3D.create(from, from + length))
	var hits_old: int = 0
	var t0: int = Time.get_ticks_usec()
	for i: int in RAYS:
		var r: Dictionary = space.intersect_ray(queries[i % 100])
		if not r.is_empty():
			hits_old += 1
	var t_old: int = Time.get_ticks_usec() - t0
	var result := PhysicsIntersectRayResult3D.new()
	var hits_new: int = 0
	t0 = Time.get_ticks_usec()
	for i: int in RAYS:
		if space.intersect_ray_into(queries[i % 100], result):
			hits_new += 1
	var t_new: int = Time.get_ticks_usec() - t0
	print("%s: %d rays, same hits: %s, _into faster: %s" % [label, RAYS, hits_old == hits_new,
			t_new < t_old])
	print("  timing: %d ms vs %d ms, x%.1f" % [t_old / 1000, t_new / 1000, float(t_old) / t_new])
```

```console
$ godot --headless --no-header --path queries --script into.gd 2>/dev/null
intersect_ray:      Box_0_0 at (-0.5, 0.5, 0.0)
intersect_ray_into: Box_0_0 at (-0.5, 0.5, 0.0), normal (-1.0, 0.0, 0.0)
intersect_shape:      9 bodies
intersect_shape_into: 9 bodies
cast_motion: [0.2049560546875, 0.20504760742188]
cast_motion_into: safe 0.2050 unsafe 0.2050
get_rest_info_into: Box_0_1, point (0.0, 0.5, 3.5), normal (0.0, 0.0, 1.0)
long rays through the grid: 100000 rays, same hits: true, _into faster: true
  timing: <any>
short rays, one box each: 100000 rays, same hits: true, _into faster: true
  timing: <any>
```

Results:

- Both APIs return the same data. `cast_motion` returns a `PackedFloat32Array` (here `[0.205, 0.205]`: the 0.4 m sphere travels 4.1 of the 20 m before touching the first box), `cast_motion_into` the same numbers as named properties.
- `get_rest_info_into` reports the contact on the face of `Box_0_1` at z = 3.5, with the normal pointing out of the box, towards the query shape.
- **The new API was faster in every run**, and gave the same hits. The timings (shown as `<any>` because they change from run to run) were about 140 ms against 90 ms for the long rays (×1.5) and 90 ms against 47 ms for the short rays (×2) on this machine. The more work the query itself does (a long ray crossing many boxes), the smaller the share of the dictionary, and the smaller the gain. The release notes speak of up to ten times faster queries; the gain you see depends on how large a share of the total cost the `Dictionary` was. In this GDScript loop the interpreter's own work is part of every iteration, so the ratio is lower. Measure in your own code before and after.

When to switch: in code that runs many queries per step (AI perception, bullets, vehicles, custom character controllers, procedural placement). For a handful of queries per frame, use whichever reads better.

---

## 16. Joints

A **joint** constrains how two bodies can move relative to each other: a hinge lets them rotate around one axis, a pin keeps two points together, a spring pulls them towards a rest distance. Joints connect `PhysicsBody` nodes through the `node_a` and `node_b` properties (node paths). If one of them is empty, the body is attached to a fixed point in the world. The joint node's own position and orientation define the anchor point and axes, at the moment the joint is created.

| 2D joint | Constraint | Main properties |
|---|---|---|
| `PinJoint2D` | The two bodies share a point; free rotation around it. A pendulum, a chain link, a wheel axle. | `softness`; `angular_limit_enabled/lower/upper`; `motor_enabled`, `motor_target_velocity` |
| `GrooveJoint2D` | A point of body B slides along a segment (groove) of body A. A piston, a sliding door. | `length`, `initial_offset` |
| `DampedSpringJoint2D` | A spring between two anchor points. Suspension, bouncy connections. | `length` (max), `rest_length`, `stiffness`, `damping` |
| All 2D joints | | `bias` (how fast errors are corrected), `disable_collision` (true: the two bodies do not collide with each other) |

| 3D joint | Constraint | Main properties |
|---|---|---|
| `PinJoint3D` | Ball-and-socket: shared point, free rotation in all directions. | `params/bias`, `params/damping`, `params/impulse_clamp` (not in Jolt) |
| `HingeJoint3D` | Rotation around the joint's local Z axis only. Doors, wheels, levers. | `angular_limit/enable`, `lower`, `upper`; `motor/enable`, `target_velocity`, `max_impulse` |
| `SliderJoint3D` | Translation along (and rotation around) the local X axis. Pistons, drawers. | `linear_limit/upper_distance`, `lower_distance`; `angular_limit/*` and the `*_motion`/`*_ortho` softness groups |
| `ConeTwistJoint3D` | Ball-and-socket with a cone limit (swing) and a twist limit. Shoulders, hips: ragdolls. | `swing_span`, `twist_span` (`bias`, `softness`, `relaxation` not in Jolt) |
| `Generic6DOFJoint3D` | Each of the 3 linear and 3 angular axes can be locked, limited, sprung or motorized. Anything else. | per axis: `linear_limit_x/*`, `angular_limit_x/*`, `*_motor_x/*`, `*_spring_x/*`; **new in 4.8**: `linear_drive_x/force_limit`, `angular_drive_x/torque_limit`, `set_angular_target_rotation()` |
| All 3D joints | | `exclude_nodes_from_collision` (true), `solver_priority` |

Joints are solved iteratively with the contacts, so long chains of light bodies hanging from heavy ones stretch and jitter. Keep mass ratios between connected bodies below about 1:10, use more solver iterations (or Jolt's steps) or a higher tick rate for chains, and prefer one compound body over several jointed ones when nothing should move.

### 2D joints: a pendulum, a spring and a groove

```ini
; file: joints/project.godot
config_version=5

[application]
config/name="G06 Joints"
run/main_scene="res://joints2d.tscn"

[physics]

3d/physics_engine="Jolt Physics"
2d/default_linear_damp=0.0
2d/default_angular_damp=0.0
```

```ini
; file: joints/joints2d.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://joints2d.gd" id="1"]

[node name="Joints2D" type="Node2D"]
script = ExtResource("1")
```

```gdscript
# file: joints/joints2d.gd
extends Node2D

var bob: RigidBody2D        # pendulum
var weight: RigidBody2D     # on a spring
var slider: RigidBody2D     # in a groove
var step: int = 0
var last_bob_x: float = 0.0
var crossings: Array[int] = []


func _ball(pos: Vector2, radius: float) -> RigidBody2D:
	var body := RigidBody2D.new()
	var cs := CollisionShape2D.new()
	var circle := CircleShape2D.new()
	circle.radius = radius
	cs.shape = circle
	body.add_child(cs)
	body.position = pos
	add_child(body)
	return body


func _anchor(pos: Vector2) -> StaticBody2D:
	var anchor := StaticBody2D.new()
	anchor.position = pos
	add_child(anchor)
	return anchor


func _ready() -> void:
	# 1. Pendulum: a ball 200 px below a pin, started 10° to the side.
	var pivot: StaticBody2D = _anchor(Vector2(0, 0))
	bob = _ball(Vector2.DOWN.rotated(deg_to_rad(-10.0)) * 200.0, 10.0)
	var pin := PinJoint2D.new()
	pin.position = pivot.position   # the anchor point
	add_child(pin)
	pin.node_a = pin.get_path_to(pivot)
	pin.node_b = pin.get_path_to(bob)
	last_bob_x = bob.position.x

	# 2. A 2 kg weight on a spring (stiffness 20, rest length 100) hanging from an anchor.
	var hook: StaticBody2D = _anchor(Vector2(500, 0))
	# DampedSpringJoint2D attaches to body B at the point `length` below the joint (local +Y),
	# so the weight must start there: at the fully stretched length.
	weight = _ball(Vector2(500, 300), 10.0)
	weight.mass = 2.0
	var spring := DampedSpringJoint2D.new()
	spring.position = hook.position
	spring.length = 300.0       # the spring can stretch up to 300 px
	spring.rest_length = 100.0
	spring.stiffness = 20.0
	spring.damping = 0.5
	add_child(spring)
	spring.node_a = spring.get_path_to(hook)
	spring.node_b = spring.get_path_to(weight)

	# 3. A ball in a horizontal groove, 200 px long, pushed to the right.
	var rail: StaticBody2D = _anchor(Vector2(1000, 0))
	slider = _ball(Vector2(1000, 0), 10.0)
	slider.gravity_scale = 0.0
	slider.linear_velocity = Vector2(300, 0)
	var groove := GrooveJoint2D.new()
	groove.position = rail.position
	groove.rotation = deg_to_rad(-90.0)  # the groove runs along the joint's local +Y; turn it to +X
	groove.length = 200.0
	groove.initial_offset = 0.0
	add_child(groove)
	groove.node_a = groove.get_path_to(rail)
	groove.node_b = groove.get_path_to(slider)


func _physics_process(_delta: float) -> void:
	step += 1
	if signf(bob.position.x) != signf(last_bob_x):
		crossings.append(step)
	last_bob_x = bob.position.x
	if step == 600:
		var periods: Array = []
		for i: int in range(2, crossings.size(), 2):
			periods.append(crossings[i] - crossings[i - 2])
		print("pendulum: length %.1f px, period %s steps; theory 2π·√(L/g) = %.1f steps" % [
				bob.position.length(), periods, TAU * sqrt(200.0 / 980.0) * 60.0])
		print("spring: weight at y = %.1f; theory rest + m·g/k = %.1f" % [weight.position.y,
				100.0 + 2.0 * 980.0 / 20.0])
		print("groove: ball at x = %.1f (the groove runs from 1000 to 1200)" % slider.position.x)
		get_tree().quit()
```

```console
$ godot --headless --no-header --fixed-fps 60 --path joints
pendulum: length 200.0 px, period [170, 171, 171] steps; theory 2π·√(L/g) = 170.3 steps
spring: weight at y = 197.5; theory rest + m·g/k = 198.0
groove: ball at x = 1200.0 (the groove runs from 1000 to 1200)
```

- **Pendulum**: the measured period (170 to 171 steps) matches the small-angle formula `2π√(L/g)` = 170.3 steps. A `PinJoint2D` keeps the length at exactly 200 px.
- **Spring**: the 2 kg weight settles where the spring force balances gravity: `rest_length + m·g/stiffness` = 198 px (the 0.5 px difference is the damping still at work). In 2D, `stiffness` is force per pixel of stretch.
- **Groove**: the ball slid to the end of the groove and stopped there.

> **The 2D spring and groove surprise.** `DampedSpringJoint2D` and `GrooveJoint2D` are defined along the joint's local **+Y** axis: anchor A is the joint's position, and the other end is `length` pixels along +Y. Body B is attached at that end, *in its position at the moment the joint is created*. The first version of this demo put the weight 100 px below the hook with `length = 300`: the spring's end was then 200 px below the ball's center, and the "weight" ended up hanging 2.5 px *above* the hook. Place body B at the end of the joint (or rotate the joint), as above.

### 3D joints: a door, a drawer, a shoulder, and a 4.8 drive

```gdscript
# file: joints/joints3d.gd
extends SceneTree

var door: RigidBody3D
var drawer: RigidBody3D
var arm: RigidBody3D
var turret: RigidBody3D
var step: int = 0
var max_swing: float = 0.0


func _body(body_name: String, pos: Vector3, size: Vector3) -> RigidBody3D:
	var body := RigidBody3D.new()
	body.name = body_name
	var cs := CollisionShape3D.new()
	var box := BoxShape3D.new()
	box.size = size
	cs.shape = box
	body.add_child(cs)
	body.position = pos
	root.add_child(body)
	return body


func _attach(joint: Joint3D, pos: Vector3, body: RigidBody3D) -> void:
	# Only node_b is set: node_a empty means "attached to the world".
	joint.position = pos
	root.add_child(joint)
	joint.node_b = NodePath("../" + body.name)  # root is not in the tree yet: use relative paths


func _initialize() -> void:
	# 1. A door (1 x 2 m) on a vertical hinge at its left edge, opened by a motor,
	#    with a limit at 90°.
	door = _body("Door", Vector3(0.5, 1, 0), Vector3(1, 2, 0.05))
	var hinge := HingeJoint3D.new()
	hinge.rotation.x = deg_to_rad(-90.0)  # the hinge axis is the joint's local Z: make it vertical
	hinge.set_flag(HingeJoint3D.FLAG_USE_LIMIT, true)
	hinge.set_param(HingeJoint3D.PARAM_LIMIT_LOWER, deg_to_rad(-90.0))
	hinge.set_param(HingeJoint3D.PARAM_LIMIT_UPPER, deg_to_rad(90.0))
	hinge.set_flag(HingeJoint3D.FLAG_ENABLE_MOTOR, true)
	hinge.set_param(HingeJoint3D.PARAM_MOTOR_TARGET_VELOCITY, deg_to_rad(90.0))  # 90°/s
	hinge.set_param(HingeJoint3D.PARAM_MOTOR_MAX_IMPULSE, 50.0)
	_attach(hinge, Vector3(0, 1, 0), door)

	# 2. A drawer on a slider along X, free between 0 and 0.4 m, pushed out.
	drawer = _body("Drawer", Vector3(10, 0, 0), Vector3(0.5, 0.2, 0.5))
	drawer.gravity_scale = 0.0
	drawer.linear_velocity = Vector3(2, 0, 0)
	var slider := SliderJoint3D.new()
	slider.set_param(SliderJoint3D.PARAM_LINEAR_LIMIT_LOWER, 0.0)
	slider.set_param(SliderJoint3D.PARAM_LINEAR_LIMIT_UPPER, 0.4)
	_attach(slider, Vector3(10, 0, 0), drawer)

	# 3. An "arm" hanging straight down from a shoulder: a cone-twist joint allows a 30° swing.
	#    The arm is kicked sideways hard; the cone stops it.
	arm = _body("Arm", Vector3(20, -0.5, 0), Vector3(0.1, 1, 0.1))
	arm.angular_velocity = Vector3(0, 0, 8.0)
	var shoulder := ConeTwistJoint3D.new()
	shoulder.rotation.z = deg_to_rad(-90.0)  # the cone axis is the joint's local X: point it down
	shoulder.set_param(ConeTwistJoint3D.PARAM_SWING_SPAN, deg_to_rad(30.0))
	shoulder.set_param(ConeTwistJoint3D.PARAM_TWIST_SPAN, deg_to_rad(10.0))
	_attach(shoulder, Vector3(20, 0, 0), arm)

	# 4. New in 4.8 (Jolt): a 6DOF joint that drives a turret to a target orientation.
	turret = _body("Turret", Vector3(30, 0, 0), Vector3(1, 0.5, 2))
	turret.gravity_scale = 0.0
	var mount := Generic6DOFJoint3D.new()
	for axis: String in ["x", "y", "z"]:
		mount.set("angular_limit_%s/enabled" % axis, false)   # free to rotate...
		mount.set("angular_spring_%s/enabled" % axis, true)   # ...but sprung
		mount.set("angular_spring_%s/stiffness" % axis, 50.0)
		mount.set("angular_spring_%s/damping" % axis, 5.0)
	mount.set_angular_target_rotation(Quaternion(Vector3.UP, deg_to_rad(120.0)))  # the springs' target
	_attach(mount, Vector3(30, 0, 0), turret)


func _physics_process(_delta: float) -> bool:
	step += 1
	# The arm's swing: angle between "down" and the arm's own down axis.
	max_swing = maxf(max_swing, rad_to_deg(Vector3.DOWN.angle_to(-arm.global_basis.y)))
	if step in [30, 60, 120]:
		print("t = %.1f s: door %5.1f°  drawer %.2f m  arm max swing %4.1f°  turret yaw %5.1f°" % [
				step / 60.0, rad_to_deg(door.rotation.y), drawer.position.x - 10.0, max_swing,
				rad_to_deg(turret.rotation.y)])
	return step == 120
```

```console
$ godot --headless --no-header --fixed-fps 60 --path joints --script joints3d.gd 2>/dev/null
t = 0.5 s: door -43.5°  drawer 0.40 m  arm max swing 29.7°  turret yaw 127.0°
t = 1.0 s: door -88.5°  drawer 0.40 m  arm max swing 29.7°  turret yaw 119.8°
t = 2.0 s: door -92.6°  drawer 0.40 m  arm max swing 29.7°  turret yaw 120.1°
```

- **Door**: the motor turned it at 90°/s and the limit stopped it at about 90° (the motor keeps pushing against the limit, which gives slightly, to -92.6°). The sign of the angle follows the joint's axis: flip the motor's `target_velocity` to open the other way.
- **Drawer**: pushed at 2 m/s, it stopped at the slider's upper limit, 0.4 m.
- **Arm**: kicked at 8 rad/s, it swung up to 29.7° and the 30° cone stopped it.
- **Turret** (new in 4.8): `set_angular_target_rotation()` turned the angular springs into a drive towards an orientation (120° of yaw): it overshot to 127° and settled at 120°. The target needs the angular springs enabled with a non-zero stiffness; the stiffness and damping set how fast and how smoothly it gets there, and the new `angular_drive_*/torque_limit` caps the torque. This is **Jolt only**: Godot Physics prints `Quaternion angular target rotations for Generic6DOFJoint3D are only supported by Jolt Physics` and ignores it. It is the building block for "powered ragdolls" that try to follow an animation.

> **Joints remember the pose they were created in.** The limits of a joint are measured from the bodies' relative transform *when the joint is created* (when it enters the tree with both bodies set). In the first version of this demo the arm started tilted 80° and the 30° cone then allowed it to swing between 50° and 110°: the cone was centered on the starting pose. Build ragdolls and mechanisms in their rest pose, then move them.

---

## 17. Ragdolls, soft bodies and vehicles

### Ragdolls: `PhysicalBone3D` and `PhysicalBoneSimulator3D`

A ragdoll is a skeleton whose bones are driven by rigid bodies linked by joints. In Godot 4.3+ the setup is:

```text
Skeleton3D
└── PhysicalBoneSimulator3D            a SkeletonModifier3D: writes the simulated poses into the skeleton
    ├── PhysicalBone3D "Physical Bone Hips"     a rigid body + a joint to its parent bone
    ├── PhysicalBone3D "Physical Bone Spine"
    └── ...
```

In the editor: select the `Skeleton3D` of an imported character, and in the **Skeleton3D** menu at the top of the 3D viewport choose **Create Physical Skeleton**. Godot adds the simulator and one `PhysicalBone3D` per bone with a capsule shape and a joint. Then tune the shapes (they are rarely right), delete bones you do not need (fingers), set `joint_type` (`JOINT_TYPE_CONE` for shoulders and hips, `JOINT_TYPE_HINGE` for knees and elbows) and the joint limits under `joint_constraints/*` in the inspector.

At run time:

| Call | Effect |
|---|---|
| `simulator.physical_bones_start_simulation(bones = [])` | Start simulating all bones, or only the named ones (a "partial ragdoll": an arm hit by a bullet). |
| `simulator.physical_bones_stop_simulation()` | Stop; the animation drives the skeleton again. |
| `simulator.active`, `simulator.influence` | Turn the modifier on/off, or blend between animation (0) and ragdoll (1). |
| `bone.apply_impulse()`, `apply_central_impulse()` | Hit a bone (the shot that kills the character). |
| `simulator.physical_bones_add_collision_exception(rid)` | Ignore a body (the character's own capsule). |

Before 4.3, `physical_bones_start_simulation()` and its siblings were methods of `Skeleton3D`. They still exist there for compatibility; new code should use the simulator node.

The demo builds a three-bone "spine" in code, starts the simulation, knocks it over, and reads the bone positions.

```ini
; file: special/project.godot
config_version=5

[application]
config/name="G06 Special Bodies"
run/main_scene="res://ragdoll.tscn"

[physics]

3d/physics_engine="Jolt Physics"
```

```ini
; file: special/ragdoll.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://ragdoll.gd" id="1"]

[node name="Ragdoll" type="Node3D"]
script = ExtResource("1")
```

```gdscript
# file: special/ragdoll.gd
extends Node3D

var skeleton: Skeleton3D
var simulator: PhysicalBoneSimulator3D
var step: int = 0


func _ready() -> void:
	var ground := StaticBody3D.new()
	var ground_shape := CollisionShape3D.new()
	var box := BoxShape3D.new()
	box.size = Vector3(10, 1, 10)
	ground_shape.shape = box
	ground.add_child(ground_shape)
	ground.position.y = -0.5
	add_child(ground)

	# A skeleton with three bones stacked upwards, 0.5 m apart, its root 1 m above the ground.
	skeleton = Skeleton3D.new()
	skeleton.position.y = 1.0
	add_child(skeleton)
	var parent: int = -1
	for bone_name: String in ["Hips", "Spine", "Head"]:
		var bone: int = skeleton.add_bone(bone_name)
		skeleton.set_bone_parent(bone, parent)
		skeleton.set_bone_rest(bone, Transform3D(Basis.IDENTITY,
				Vector3.ZERO if parent == -1 else Vector3(0, 0.5, 0)))
		parent = bone
	skeleton.reset_bone_poses()

	simulator = PhysicalBoneSimulator3D.new()
	skeleton.add_child(simulator)
	for bone_name: String in ["Hips", "Spine", "Head"]:
		var physical := PhysicalBone3D.new()
		physical.name = "Physical " + bone_name
		physical.set("bone_name", bone_name)          # a dynamic property, set it with set()
		physical.joint_type = PhysicalBone3D.JOINT_TYPE_CONE
		var cs := CollisionShape3D.new()
		var capsule := CapsuleShape3D.new()
		capsule.radius = 0.1
		capsule.height = 0.5
		cs.shape = capsule
		physical.add_child(cs)
		simulator.add_child(physical)
		physical.global_transform = skeleton.global_transform * \
				skeleton.get_bone_global_pose(skeleton.find_bone(bone_name))

	# The simulated pose only exists while the skeleton applies its modifiers:
	# read it from the skeleton_updated signal.
	skeleton.skeleton_updated.connect(_on_skeleton_updated)
	simulator.physical_bones_start_simulation()
	print("simulating: ", simulator.is_simulating_physics())


func _physics_process(_delta: float) -> void:
	step += 1
	if step == 5:
		(simulator.get_node("Physical Head") as PhysicalBone3D).apply_central_impulse(Vector3(1, 0, 0))
	if step % 40 == 0:
		print("step %3d: physical bones at %s" % [step, simulator.get_children().map(
				func(b: PhysicalBone3D) -> Vector3: return b.global_position.snappedf(0.01))])
		print("          skeleton pose of Head, read outside the update: %s" % [
				(skeleton.global_transform * skeleton.get_bone_global_pose(2)).origin.snappedf(0.01)])
	if step == 120:
		get_tree().quit()


func _on_skeleton_updated() -> void:
	if step > 0 and step % 40 == 0:
		print("          skeleton pose of Head, inside skeleton_updated: %s" % [
				(skeleton.global_transform * skeleton.get_bone_global_pose(2)).origin.snappedf(0.01)])
```

```console
$ godot --headless --no-header --fixed-fps 60 --path special 2>/dev/null
simulating: true
step  40: physical bones at [(0.07, 0.22, 0.0), (0.27, 0.68, 0.0), (0.73, 0.87, 0.0)]
          skeleton pose of Head, read outside the update: (0.0, 2.0, 0.0)
          skeleton pose of Head, inside skeleton_updated: (0.73, 0.87, 0.0)
step  80: physical bones at [(0.31, 0.09, 0.0), (0.81, 0.1, 0.0), (1.31, 0.09, 0.0)]
          skeleton pose of Head, read outside the update: (0.0, 2.0, 0.0)
          skeleton pose of Head, inside skeleton_updated: (1.31, 0.09, 0.0)
step 120: physical bones at [(0.31, 0.09, 0.0), (0.81, 0.1, 0.0), (1.31, 0.09, 0.0)]
          skeleton pose of Head, read outside the update: (0.0, 2.0, 0.0)
          skeleton pose of Head, inside skeleton_updated: (1.31, 0.09, 0.0)
```

The ragdoll fell over and came to rest lying on the ground (the three bones at y ≈ 0.1, 0.5 m apart along X). Two lessons:

- The `PhysicalBone3D` bodies are where the simulation happens; their `global_position` is always current.
- Since Godot 4.3, skeleton modifiers (and the simulator is one) apply their result only during the skeleton's update, and `get_bone_global_pose()` returns the *unmodified* pose outside it: (0, 2, 0) here, the rest pose, as if nothing had happened. Read modified poses in the `skeleton_updated` signal, or attach nodes to bones with `BoneAttachment3D`, which does it for you. The skeleton's `modifier_callback_mode_process` decides whether modifiers run in the idle or the physics frame.

### Soft bodies: `SoftBody3D`

A `SoftBody3D` simulates a mesh as a set of points connected by springs: cloth, flags, jelly, rubber balls (with `pressure_coefficient`). It is a `MeshInstance3D`: assign a mesh (with enough subdivisions, each vertex becomes a simulated point) and the node deforms it. Main properties: `simulation_precision` (iterations), `total_mass`, `linear_stiffness`, `pressure_coefficient`, `damping_coefficient`, `drag_coefficient`, and **pinned points**: vertices fixed in space or attached to another node (`set_point_pinned(index, pinned, attachment_path, insert_at)`). In the editor, pin vertices by clicking them in the 3D viewport while the soft body is selected. **New in 4.8:** the `point_count` property tells how many points the soft body has, so you can loop over `get_point_transform(i)`. Both Jolt and Godot Physics support soft bodies (Jolt's is faster and more stable); 2D has no soft bodies (fake them with `Skeleton2D` and springs, or with a polygon of `RigidBody2D` joined by `DampedSpringJoint2D`).

### Vehicles: `VehicleBody3D` and `VehicleWheel3D`

`VehicleBody3D` is a `RigidBody3D` with **ray-cast wheels**: each `VehicleWheel3D` child casts a ray downwards, simulates a spring-damper suspension and applies friction forces at the contact point. It is simple and robust for arcade driving. Main controls: `engine_force`, `brake` and `steering` on the body (applied to wheels marked `use_as_traction` / `use_as_steering`) or per wheel. Wheel properties: `wheel_radius`, `wheel_rest_length`, `suspension_travel`, `suspension_stiffness` (about 50 for an off-road car, 200 for a race car), `damping_compression`, `damping_relaxation`, `wheel_friction_slip` (lower = drifts more), `wheel_roll_influence` (lower = less body roll, fewer roll-overs). Lower the center of mass (`center_of_mass_mode = CUSTOM`) for stability. For realistic driving (tire models, gearboxes, differentials) use a dedicated add-on.

The demo drops a cloth pinned at two corners, and drives a car:

```gdscript
# file: special/soft_vehicle.gd
extends SceneTree

var cloth: SoftBody3D
var car: VehicleBody3D
var step: int = 0


func _initialize() -> void:
	var ground := StaticBody3D.new()
	var ground_shape := CollisionShape3D.new()
	var box := BoxShape3D.new()
	box.size = Vector3(200, 1, 200)
	ground_shape.shape = box
	ground.add_child(ground_shape)
	ground.position.y = -0.5
	root.add_child(ground)

	# A 2 x 2 m cloth, 8 x 8 subdivisions -> 9 x 9 = 81 points, 3 m up, pinned at two corners.
	cloth = SoftBody3D.new()
	var plane := PlaneMesh.new()
	plane.size = Vector2(2, 2)
	plane.subdivide_width = 7
	plane.subdivide_depth = 7
	cloth.mesh = plane
	cloth.position = Vector3(0, 3, 0)
	cloth.set_point_pinned(0, true)   # pin BEFORE the body enters the tree
	cloth.set_point_pinned(8, true)
	root.add_child(cloth)

	# An 800 kg car with rear-wheel drive and front steering.
	car = VehicleBody3D.new()
	car.mass = 800.0
	var body_shape := CollisionShape3D.new()
	var chassis := BoxShape3D.new()
	chassis.size = Vector3(1.8, 0.6, 4.0)
	body_shape.shape = chassis
	car.add_child(body_shape)
	for pos: Vector3 in [Vector3(-0.9, 0, 1.4), Vector3(0.9, 0, 1.4), Vector3(-0.9, 0, -1.4), Vector3(0.9, 0, -1.4)]:
		var wheel := VehicleWheel3D.new()
		wheel.position = pos
		wheel.wheel_radius = 0.4
		wheel.wheel_rest_length = 0.3
		wheel.suspension_travel = 0.3
		wheel.suspension_stiffness = 40.0
		wheel.use_as_traction = pos.z < 0.0   # rear wheels
		wheel.use_as_steering = pos.z > 0.0   # front wheels
		car.add_child(wheel)
	car.position = Vector3(20, 1.2, 0)
	root.add_child(car)


func _physics_process(_delta: float) -> bool:
	step += 1
	if step == 1:
		print("cloth points (new in 4.8: point_count): ", cloth.point_count)
	if step == 30:
		car.engine_force = 2000.0   # newtons, shared by the traction wheels
	if step == 150:
		car.steering = deg_to_rad(20.0)
	if step % 60 == 0:
		var free_corner: Vector3 = cloth.get_point_transform(80)
		print("t = %.0f s  cloth pinned corner %s, free corner y = %.2f | car at %s, %.1f m/s, heading %.0f°" % [
				step / 60.0, cloth.get_point_transform(0).snappedf(0.01), free_corner.y,
				car.position.snappedf(0.1), car.linear_velocity.length(), rad_to_deg(car.rotation.y)])
	return step == 300
```

```console
$ godot --headless --no-header --fixed-fps 60 --path special --script soft_vehicle.gd 2>/dev/null
cloth points (new in 4.8: point_count): 81
t = 1 s  cloth pinned corner (1.0, 3.0, 1.0), free corner y = 1.78 | car at (20.0, 0.7, 0.5), 1.8 m/s, heading 0°
t = 2 s  cloth pinned corner (1.0, 3.0, 1.0), free corner y = 1.31 | car at (20.0, 0.6, 4.4), 6.2 m/s, heading 0°
t = 3 s  cloth pinned corner (1.0, 3.0, 1.0), free corner y = 1.99 | car at (21.7, 0.6, 12.0), 9.7 m/s, heading 30°
t = 4 s  cloth pinned corner (1.0, 3.0, 1.0), free corner y = 2.27 | car at (31.8, 0.6, 14.2), 12.7 m/s, heading 109°
t = 5 s  cloth pinned corner (1.0, 3.0, 1.0), free corner y = 1.48 | car at (34.8, 0.6, 2.3), 15.0 m/s, heading -154°
```

- The cloth reported 81 points (9 × 9 vertices of the subdivided plane). Its two pinned corners stayed at y = 3 while the free corner swings below them.
- Pin points **before** the soft body enters the tree (or in the editor). In a test while writing this guide, `set_point_pinned()` called on a soft body that was already simulating (with Jolt) did not hold the point: it slowly slid down.
- The car sat on its suspension (body at y = 0.6), accelerated with 2000 N to 15 m/s in 4.5 s, and turned with 20° of steering from t = 2.5 s.

---

## 18. Physics interpolation

### The problem

Physics runs at a fixed rate; the screen refreshes at its own rate. If physics runs at 60 Hz and the monitor at 144 Hz, some frames show the same physics state twice and some show a new one: objects move in uneven steps and look **jittery**, even though the game runs at 144 fps. The same happens, much worse, if you lower the tick rate to save CPU. And at 60 Hz on a 60 Hz screen, small timing variations still make a step land in the "wrong" frame now and then (that is what `physics_jitter_fix` tries to hide).

### The solution

**Physics interpolation** decouples the two: every rendered frame shows the object at a position *interpolated between the last two physics steps*, according to how far the frame is between them (`Engine.get_physics_interpolation_fraction()`). The display lags behind the physics by at most one step, but motion becomes perfectly smooth at any frame rate.

- Turn it on with **Project Settings > Physics > Common > Physics Interpolation** (`physics/common/physics_interpolation = true`), or at run time with `get_tree().physics_interpolation = true`. It exists for 2D since 4.3 and for 3D since 4.4.
- Set `physics/common/physics_jitter_fix` to `0` when it is on (the editor suggests it).
- Move objects **only in `_physics_process`** (or let the physics engine move them). Anything you move in `_process` is not interpolated correctly.
- Per node, `physics_interpolation_mode` is `INHERIT` (default), `ON` or `OFF`. Turn it off for things that must follow the frame exactly: the mouse cursor, a crosshair, UI, or a camera that you already smooth in `_process`.
- After a **teleport** (respawn, level change, a portal), call `reset_physics_interpolation()` on the node *after* moving it, or it will visibly slide from the old place to the new one during one step.
- `Node3D.get_global_transform_interpolated()` returns the interpolated transform, for code in `_process` that needs the displayed position (a camera following a physics object, a 3D UI marker). The camera itself is interpolated too.
- In 3D, the interpolation is done by the scene tree (`SceneTreeFTI`, "fixed timestep interpolation"; `physics/3d/physics_interpolation/scene_traversal` chooses its strategy). In 2D, it is done in the rendering server, so a `Node2D` has no interpolated-transform getter: you see the effect only on screen.

### Seeing it in numbers

This demo uses an extreme setting to make the effect obvious: 10 physics ticks per second, 60 frames per second. A node moves 1 m per tick (10 m/s). Each frame prints the node's real position and the interpolated one. At tick 3, two other nodes teleport 100 m, one with `reset_physics_interpolation()` and one without.

```ini
; file: interp/project.godot
config_version=5

[application]
config/name="G06 Interpolation"
run/main_scene="res://main.tscn"

[physics]

common/physics_ticks_per_second=10
common/physics_interpolation=true
common/physics_jitter_fix=0.0
```

```ini
; file: interp/main.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://main.gd" id="1"]

[node name="Main" type="Node3D"]
script = ExtResource("1")

[node name="Mover" type="Node3D" parent="."]

[node name="TeleportReset" type="Node3D" parent="."]

[node name="TeleportNoReset" type="Node3D" parent="."]
```

```gdscript
# file: interp/main.gd
extends Node3D

var tick: int = 0
var frame: int = 0

@onready var mover: Node3D = $Mover
@onready var with_reset: Node3D = $TeleportReset
@onready var without_reset: Node3D = $TeleportNoReset


func _physics_process(_delta: float) -> void:
	tick += 1
	mover.position.x += 1.0
	if tick == 3:
		with_reset.position.x = 100.0
		with_reset.reset_physics_interpolation()
		without_reset.position.x = 100.0


func _process(_delta: float) -> void:
	frame += 1
	if frame > 30:
		get_tree().quit()
		return
	if frame < 16:
		return  # print the frames around the teleport only
	print("frame %2d tick %d fraction %.2f | mover x %.0f shown %.2f | teleport: reset shown %6.2f, no reset shown %6.2f" % [
			frame, tick, Engine.get_physics_interpolation_fraction(), mover.global_position.x,
			mover.get_global_transform_interpolated().origin.x,
			with_reset.get_global_transform_interpolated().origin.x,
			without_reset.get_global_transform_interpolated().origin.x])
```

```console
$ godot --headless --no-header --fixed-fps 60 --path interp
frame 16 tick 2 fraction 0.67 | mover x 2 shown 1.67 | teleport: reset shown   0.00, no reset shown   0.00
frame 17 tick 2 fraction 0.83 | mover x 2 shown 1.83 | teleport: reset shown   0.00, no reset shown   0.00
frame 18 tick 2 fraction 1.00 | mover x 2 shown 2.00 | teleport: reset shown   0.00, no reset shown   0.00
frame 19 tick 3 fraction 0.17 | mover x 3 shown 2.17 | teleport: reset shown 100.00, no reset shown  16.67
frame 20 tick 3 fraction 0.33 | mover x 3 shown 2.33 | teleport: reset shown 100.00, no reset shown  33.33
frame 21 tick 3 fraction 0.50 | mover x 3 shown 2.50 | teleport: reset shown 100.00, no reset shown  50.00
frame 22 tick 3 fraction 0.67 | mover x 3 shown 2.67 | teleport: reset shown 100.00, no reset shown  66.67
frame 23 tick 3 fraction 0.83 | mover x 3 shown 2.83 | teleport: reset shown 100.00, no reset shown  83.33
frame 24 tick 3 fraction 1.00 | mover x 3 shown 3.00 | teleport: reset shown 100.00, no reset shown 100.00
frame 25 tick 4 fraction 0.17 | mover x 4 shown 3.17 | teleport: reset shown 100.00, no reset shown 100.00
frame 26 tick 4 fraction 0.33 | mover x 4 shown 3.33 | teleport: reset shown 100.00, no reset shown 100.00
frame 27 tick 4 fraction 0.50 | mover x 4 shown 3.50 | teleport: reset shown 100.00, no reset shown 100.00
frame 28 tick 4 fraction 0.67 | mover x 4 shown 3.67 | teleport: reset shown 100.00, no reset shown 100.00
frame 29 tick 4 fraction 0.83 | mover x 4 shown 3.83 | teleport: reset shown 100.00, no reset shown 100.00
frame 30 tick 4 fraction 1.00 | mover x 4 shown 4.00 | teleport: reset shown 100.00, no reset shown 100.00
```

Reading the table:

- Physics runs once every 6 frames (10 Hz against 60 fps). The mover's real position jumps by 1 m per tick, but the **shown** position advances 1/6 m per frame: smooth motion.
- The shown position lags one tick behind: at tick 3 the mover is at x = 3, but the frame shows 2.17. That delay (one physics step at most) is the price of smoothness; at 60 Hz it is 16.7 ms and nobody notices.
- The node teleported **without reset** is shown flying from 0 to 100 m during the six frames after the teleport. With a real object, that is a visible streak across the screen. With `reset_physics_interpolation()`, it appears at 100 m immediately.

When to turn interpolation on: always, if your game has a camera following a physics object and players with high-refresh monitors; it is cheap. It also lets you lower `physics_ticks_per_second` (to 30, say) in games that do not need precise physics, halving their physics cost without visible stutter.

---

## 19. Custom integration and physics without nodes

### `custom_integrator`: your own motion rules

With `custom_integrator = true`, the engine still detects and solves collisions for the body, but **does not apply gravity or damping**. You do it in `_integrate_forces`, with `state.step` (the time step), `state.total_gravity` (gravity from the world and areas) and `state.total_linear_damp`. Use it when the built-in model is wrong for your object: quadratic air drag for projectiles, buoyancy, magnetic pulls, "arcade" motion that ignores gravity in some states.

The demo compares the default linear damping with a quadratic drag (force proportional to the square of the speed, like real air resistance) on two falling balls:

```gdscript
# file: integrator/drag_ball.gd
extends RigidBody2D

@export var drag: float = 0.002   ## quadratic drag coefficient


func _integrate_forces(state: PhysicsDirectBodyState2D) -> void:
	if not custom_integrator:
		return
	var v: Vector2 = state.linear_velocity
	# Gravity, then a drag force opposite to the velocity, proportional to speed².
	v += state.total_gravity * state.step
	v -= v.normalized() * drag * v.length_squared() * state.step
	state.linear_velocity = v
```

```ini
; file: integrator/project.godot
config_version=5

[application]
config/name="G06 Integrator"
```

```gdscript
# file: integrator/fall.gd
extends SceneTree

const DragBall: GDScript = preload("res://drag_ball.gd")
var balls: Array[RigidBody2D] = []
var step: int = 0


func _initialize() -> void:
	for custom: bool in [false, true]:
		var ball: RigidBody2D = DragBall.new()
		var cs := CollisionShape2D.new()
		cs.shape = CircleShape2D.new()
		ball.add_child(cs)
		ball.custom_integrator = custom
		ball.position = Vector2(200.0 * int(custom), 0)
		root.add_child(ball)
		balls.append(ball)


func _physics_process(_delta: float) -> bool:
	step += 1
	if step % 60 == 0:
		print("t = %d s  default (linear damp 0.1): %4.0f px/s   custom quadratic drag: %4.0f px/s" % [
				step / 60, balls[0].linear_velocity.y, balls[1].linear_velocity.y])
	return step == 300
```

```console
$ godot --headless --no-header --fixed-fps 60 --path integrator --script fall.gd
t = 1 s  default (linear damp 0.1):  919 px/s   custom quadratic drag:  606 px/s
t = 2 s  default (linear damp 0.1): 1764 px/s   custom quadratic drag:  679 px/s
t = 3 s  default (linear damp 0.1): 2530 px/s   custom quadratic drag:  683 px/s
t = 4 s  default (linear damp 0.1): 3222 px/s   custom quadratic drag:  684 px/s
t = 5 s  default (linear damp 0.1): 3849 px/s   custom quadratic drag:  684 px/s
```

The default ball keeps accelerating: linear damping (here the project default, 0.1) removes a fixed *fraction* of the velocity per second, so it only limits the speed at a very high value. The custom one reaches the terminal velocity of quadratic drag, `√(g / drag) = √(980 / 0.002) ≈ 700 px/s` (684 with the discrete steps), within two seconds, like a real falling object. Collisions still work normally for both.

### Physics without nodes, at scale

Every node costs memory, a place in the scene tree, notifications and, for physics nodes, a synchronization of its transform with the server after each step. For thousands of simple objects (bullets in a bullet-hell game, debris, particles that must collide), skip the nodes:

- **Query-only objects**: keep the bullets as plain data (`PackedVector2Array` of positions and velocities) and move them in one `_physics_process` with one `intersect_ray_into()` per bullet ([section 15](#15-new-in-48-non-allocating-queries)). Draw them with a `MultiMeshInstance2D` or in `_draw()`. No physics objects exist at all.
- **Server objects**: create areas or bodies with `PhysicsServer2D.area_create()` / `body_create()` as in [section 1](#1-how-physics-works-in-godot), set their transforms with `area_set_transform()`, and receive overlaps through `area_set_monitor_callback(area, callable)`. You manage the RIDs and must free them.

Measure before doing this: a few hundred physics nodes are fine on any machine.

---

## 20. Determinism and tuning

### What "deterministic" means here

A simulation is **deterministic** if the same inputs give exactly the same outputs. Godot's physics is deterministic in a narrow sense: the same build of the engine, on the same platform and CPU architecture, with the same scene built in the same order, stepped with the same time steps, gives the same results. That is why every output in this guide could be checked by a test harness.

It is **not** guaranteed across:

- different engines (Jolt versus Godot Physics) or engine versions;
- different platforms, compilers or CPUs (floating-point results can differ in the last bit, and differences grow quickly in a chaotic system like a pile of boxes);
- different time steps: a frame-rate-dependent step (without `--fixed-fps`, a real game) changes the number of steps per frame, and anything you do in `_process` then interacts with physics differently;
- a different order of creation: the solver processes bodies and contacts in internal order, which depends on the order in which they were added;
- `run_on_separate_thread` timing, and anything random you do (`randf()` without a fixed seed).

So: lockstep multiplayer that relies on identical physics on every machine does not work with Godot's built-in engines. Networked games use server authority, with clients predicting and correcting ([guide 12](12-networking-multiplayer-and-threads.md)). Replays should record positions, not just inputs. Tests, like the ones in this guide, can rely on determinism on one machine.

The demo drops 30 balls into a box and prints a fingerprint (a hash) of their final positions:

```ini
; file: determinism/project.godot
config_version=5

[application]
config/name="G06 Determinism"
run/main_scene="res://pile.tscn"
```

```ini
; file: determinism/pile.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://pile.gd" id="1"]

[node name="Pile" type="Node2D"]
script = ExtResource("1")
```

```gdscript
# file: determinism/pile.gd
extends Node2D

var balls: Array[RigidBody2D] = []
var step: int = 0


func _ready() -> void:
	var walls := StaticBody2D.new()
	for rect: Rect2 in [Rect2(-120, 0, 240, 20), Rect2(-140, -400, 20, 420), Rect2(120, -400, 20, 420)]:
		var cs := CollisionShape2D.new()
		var shape := RectangleShape2D.new()
		shape.size = rect.size
		cs.shape = shape
		cs.position = rect.get_center()
		walls.add_child(cs)
	add_child(walls)
	var order: Array = range(30)
	if "--reverse" in OS.get_cmdline_user_args():
		order.reverse()  # same balls, same positions, created in the opposite order
	for i: int in order:
		var ball := RigidBody2D.new()
		var cs := CollisionShape2D.new()
		var circle := CircleShape2D.new()
		circle.radius = 12.0
		cs.shape = circle
		ball.add_child(cs)
		ball.position = Vector2(-90 + (i % 7) * 30 + (i / 7) * 3, -60 - (i / 7) * 40)
		ball.set_meta("id", i)  # the ball's identity, independent of creation order
		add_child(ball)
		balls.append(ball)


func _physics_process(_delta: float) -> void:
	step += 1
	if step == Engine.physics_ticks_per_second * 4:  # 4 s of game time
		balls.sort_custom(func(a: RigidBody2D, b: RigidBody2D) -> bool: return a.get_meta("id") < b.get_meta("id"))
		var positions: PackedFloat64Array = []
		for ball: RigidBody2D in balls:
			positions.append(ball.position.x)
			positions.append(ball.position.y)
		print("fingerprint %08x  awake: %d  collision pairs: %d" % [hash(positions.to_byte_array()),
				Performance.get_monitor(Performance.PHYSICS_2D_ACTIVE_OBJECTS),
				Performance.get_monitor(Performance.PHYSICS_2D_COLLISION_PAIRS)])
		get_tree().quit()
```

```console
$ godot --headless --no-header --fixed-fps 60 --path determinism
fingerprint 768298a1  awake: 0  collision pairs: 86
$ godot --headless --no-header --fixed-fps 60 --path determinism
fingerprint 768298a1  awake: 0  collision pairs: 86
$ godot --headless --no-header --fixed-fps 60 --path determinism -- --reverse
fingerprint e0cb010f  awake: 0  collision pairs: 92
$ printf '[physics]\ncommon/physics_ticks_per_second=120\n' > determinism/override.cfg
$ godot --headless --no-header --fixed-fps 120 --path determinism
fingerprint 4d66f7b3  awake: 0  collision pairs: 80
$ rm determinism/override.cfg
```

- Two identical runs give the **same fingerprint**: deterministic on one machine.
- Creating the same balls in the **reverse order** gives a different pile: the solver visits bodies and contacts in a different order, small differences in the first contacts grow, and the balls settle in different places.
- **120 ticks per second** also gives a different (and slightly more precise) pile.
- The `Performance` monitors report that all 30 balls fell asleep (0 awake) and how many contact pairs the broad phase is tracking. `PHYSICS_2D_ACTIVE_OBJECTS`, `PHYSICS_2D_COLLISION_PAIRS`, `PHYSICS_2D_ISLAND_COUNT` and their 3D counterparts are also shown in the editor's **Debugger > Monitors** tab.

### Tuning knobs, in order of effectiveness

| Knob | Where | Effect |
|---|---|---|
| Tick rate | `physics/common/physics_ticks_per_second` | The strongest one: smaller steps fix tunneling, stacking, jittery joints and fast-object problems at once. Costs CPU linearly. Combine with physics interpolation. |
| Solver iterations | Godot Physics: `physics/2d/solver/solver_iterations`, `physics/3d/solver/solver_iterations` (16). Jolt: `physics/jolt_physics_3d/simulation/velocity_steps` (10) and `position_steps` (2) | Stiffer stacks and joints. Cheaper than more ticks, less effective ([section 10](#10-rigidbody-mass-forces-and-impulses)). |
| Contact settings | Godot Physics: `physics/2d/solver/contact_recycle_radius`, `contact_max_separation`, `contact_max_allowed_penetration`, `default_contact_bias`. Jolt: `penetration_slop`, `speculative_contact_distance`, `baumgarte_stabilization_factor` | How much overlap is tolerated and how fast it is corrected. Larger bias = faster but bouncier corrections. |
| Sleep thresholds | `physics/2d/sleep_threshold_linear`, `..._angular`, `physics/2d/time_before_sleep` (and 3D); Jolt: `simulation/sleep_velocity_threshold`, `sleep_time_threshold` | Higher = bodies sleep sooner (cheaper, may freeze slow motions). |
| CCD | per body | Only for small fast bodies. |
| Mass ratios | per body | Keep connected or stacked bodies within about 1:10. A 1 kg box under a 100 kg box will be crushed into the ground. |
| Scale | your content | Engines are tuned for objects of "human" size: 0.1 to 10 m in 3D, roughly 10 to 1000 px in 2D. Very small or very large objects need adjusted thresholds. In 3D, 1 unit = 1 meter and gravity is 9.8: keep it that way. |

---

## 21. Performance

Physics cost comes from three places: the **broad phase** (finding pairs of objects whose bounding boxes overlap), the **narrow phase** (exact shape tests for those pairs) and the **solver** (contacts and joints of awake bodies). Sleeping and static bodies are almost free in the solver; every awake pair costs.

| Tip | Why |
|---|---|
| Use primitive shapes (circle/sphere, capsule, box) whenever possible. | Primitive-versus-primitive tests are the fastest. Convex hulls cost more per point; concave meshes cost per triangle near the object. |
| Keep convex hulls small (`create_convex_shape(true, true)`, or "Simplified Convex" in the editor). | A 2000-point hull of a sphere mesh is pointless ([section 3](#3-collision-objects-and-shapes)). |
| Use `HeightMapShape3D` for terrain rather than a trimesh. | Much less memory and faster queries. |
| Merge static geometry: one `StaticBody` with many shapes, or one trimesh per area of the level. | Fewer objects for the broad phase. `TileMapLayer` merges tile collision into larger shapes for you (`collision_enabled`, physics quadrant size). |
| Let bodies sleep (`can_sleep = true`, the default). | Sleeping bodies cost nothing until touched. |
| Use layers and masks so that objects that never interact never form pairs. | Pairs are filtered before the narrow phase. Bullets that do not scan each other cost nothing when they cross. |
| Disable what you do not use: `monitoring = false` on areas that only need to be found, `enabled = false` on `RayCast`/`ShapeCast` nodes you do not read every step, `contact_monitor = false` on rigid bodies. | Each of these runs work every step. |
| Do not move static bodies every frame; use `AnimatableBody` for moving geometry. | Moving a static body rebuilds broad-phase data and wakes its neighbors. |
| Prefer one query that returns many results (`intersect_shape`) to many small queries, and use the 4.8 `*_into` methods in hot loops. | Less overhead per result ([section 15](#15-new-in-48-non-allocating-queries)). |
| Use Jolt for 3D. | It is faster in nearly every scene with many bodies, and multithreaded. |
| Consider `physics/2d/run_on_separate_thread` / `3d/run_on_separate_thread`. | Runs the physics step in parallel with the main thread. Then you must only touch physics from `_physics_process` and signals; profile, because the synchronization has a cost. |
| Lower the tick rate with interpolation for games that do not need precise physics. | 30 Hz halves the cost. |

To see where the time goes, use the editor's **Debugger > Profiler** (the *Physics Time* and per-function times) and the **Monitors** tab (*Physics 2D/3D*: active objects, collision pairs, islands), or `Performance.get_monitor()` from code. A collision-pair count that grows with the square of your object count means objects that should not interact are scanning each other.

---

## 22. Debugging physics

- **Visible collision shapes**: in the editor, **Debug > Visible Collision Shapes** before running; on the command line, `--debug-collisions`. Shapes, rays and contact points are drawn over the game. Colors come from **Project Settings > Debug > Shapes** and each shape node's `debug_color`.
- **Visible paths and navigation** are separate options in the same menu (`--debug-paths`, `--debug-navigation`).
- **Remote scene tree**: while the game runs, the Scene dock's **Remote** tab shows the live nodes; select a body to see its `linear_velocity`, `sleeping`, contacts and so on in the inspector, updated live.
- **Print from the physics step**, as this guide does, with values rounded (`snappedf`, `"%.2f"`), and run with `--fixed-fps 60` so that two runs can be compared line by line.
- **Isolate**: a body that behaves strangely in a level usually behaves the same in an empty scene with a floor; build that scene, it takes two minutes and removes all doubt about layers, scripts and other bodies.

Here is the slopes level of [section 8](#8-characterbody2d-platformers-and-top-down-movement), rendered with `--debug-collisions` (this runs with a window, not headless, to get real pixels):

```gdscript
# file: platformer/shot.gd
extends SceneTree
## Runs a scenario with a camera and saves a screenshot after 120 physics steps.


func _initialize() -> void:
	var driver: Node2D = load("res://test_driver.tscn").instantiate()
	root.add_child(driver)
	var camera := Camera2D.new()
	camera.position = Vector2(300, -80)
	camera.zoom = Vector2(1.6, 1.6)
	driver.add_child(camera)
	for i: int in 121:
		await physics_frame
	await RenderingServer.frame_post_draw  # wait until the frame is really drawn
	root.get_texture().get_image().save_png("res://debug_collisions.png")
	print("saved a %s screenshot" % root.get_texture().get_size())
	quit()
```

```console
$ godot --no-header --fixed-fps 60 --debug-collisions --path platformer --script shot.gd -- --scenario=slopes | tail -1
saved a (1152.0, 648.0) screenshot
```

![The slopes level with visible collision shapes](images/06-debug-collisions.png)

The capsule is the player, on the 30° ramp. The level was one `CollisionPolygon2D`, but you see **three colors**: Godot decomposed the concave outline into three convex polygons, and the debug view gives each shape its own color. Their internal edges are invisible to the eye but not to the physics engine: a body sliding across the edge between two shapes can catch on it (the "bumps on tile seams" problem). Fewer, larger shapes and rounded character shapes keep that small.

---

## 23. Legacy you will still see

Godot 3 tutorials and old projects use names that no longer exist. The 3-to-4 converter (offered by the Project Manager when you open a Godot 3 project, or `godot --headless --convert-3to4` in the project folder) renames most of them, but code copied from forums does not convert itself.

| Godot 3.x | Godot 4.x |
|---|---|
| `KinematicBody2D` / `KinematicBody` | `CharacterBody2D` / `CharacterBody3D` |
| `move_and_slide(velocity, up, stop_on_slope, max_slides, floor_max_angle)` returning the new velocity | `velocity`, `up_direction`, `floor_stop_on_slope`, `max_slides`, `floor_max_angle` are properties; `move_and_slide()` takes no arguments and returns a `bool` |
| `move_and_slide_with_snap(velocity, snap, ...)` | `floor_snap_length` property (and `apply_floor_snap()`) |
| `RigidBody.mode = MODE_STATIC / MODE_KINEMATIC / MODE_CHARACTER` | `freeze = true` with `freeze_mode` `STATIC`/`KINEMATIC`; `lock_rotation = true` for "character" |
| `RigidBody.add_force(offset, force)`, `add_central_force()`, `add_torque()` (persistent) | `add_constant_force(force, position)`, `add_constant_central_force()`, `add_constant_torque()`; note the swapped argument order |
| `RigidBody.applied_force`, `applied_torque` | `constant_force`, `constant_torque` |
| `RigidBody.apply_impulse(offset, impulse)` | `apply_impulse(impulse, position)` (arguments swapped) |
| `RigidBody.friction`, `bounce` | `physics_material_override` (a `PhysicsMaterial`) |
| `Physics2DDirectSpaceState.intersect_ray(from, to, exclude, mask, ...)` | `PhysicsDirectSpaceState2D.intersect_ray(PhysicsRayQueryParameters2D)`; 4.8 adds `intersect_ray_into()` |
| `Physics2DServer`, `PhysicsServer` | `PhysicsServer2D`, `PhysicsServer3D` |
| `set_collision_layer_bit(bit, value)` (0-based bits) | `set_collision_layer_value(layer, value)` (1-based layer numbers) |
| `Area.space_override`, `gravity_vec`, `gravity_distance_scale` | `gravity_space_override`, `gravity_direction`, `gravity_point_unit_distance` |
| `physics/common/physics_fps` | `physics/common/physics_ticks_per_second` |
| `get_floor_velocity()` | `get_platform_velocity()` |
| `Skeleton.physical_bones_start_simulation()` | `PhysicalBoneSimulator3D.physical_bones_start_simulation()` (4.3+) |
| The *Godot Jolt* GDExtension (Jolt before 4.4), settings under `physics/jolt_3d/` and `JoltHingeJoint3D` etc. | Built-in Jolt since 4.4, settings under `physics/jolt_physics_3d/`; the extension's custom joint nodes were not carried over |

Within Godot 4: physics interpolation came to 2D in **4.3** and 3D in **4.4**; `PhysicsBody.get_gravity()` arrived in **4.3**; Jolt was built in with **4.4**; the ragdoll simulator node in **4.3**; and **4.8** added the `*_into` queries, `get_velocity_at_position()`/`get_velocity_at_local_position()`, `SoftBody3D.point_count`, and the 6DOF drive limits and angular target rotation.

---

## 24. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Moving bodies or reading collisions in `_process` | Jitter, missed collisions, behavior that changes with the frame rate | Move in `_physics_process`; read results there too ([section 1](#1-how-physics-works-in-godot)) |
| Setting `position` of an active `RigidBody` | The body snaps back, or teleports and explodes out of overlaps | Set `state.transform` in `_integrate_forces`, or freeze it first ([section 11](#11-rigidbody-_integrate_forces-sleeping-freezing-ccd-and-contacts)) |
| Moving a `StaticBody` for a moving platform | Objects on it are not carried, they slide off or fall through | Use `AnimatableBody2D/3D` ([section 5](#5-staticbody-and-animatablebody)) |
| Masks set on the wrong object | An area never fires; a character walks through walls | The *detecting/moving* object's mask must contain the other's layer ([section 4](#4-collision-layers-and-masks)) |
| Scaling a collision shape or a rigid body with `scale` | Wrong collisions, warnings, the scale is reset | Resize the shape resource instead; keep body scale at 1 |
| Shared shape resource edited on one instance | All copies change size | *Make Unique* / `shape.duplicate()` |
| Fast small objects | Tunneling through walls ([section 6](#6-areas), [section 11](#11-rigidbody-_integrate_forces-sleeping-freezing-ccd-and-contacts)) | CCD (`CAST_RAY` in 2D), ray sweeps, thicker walls, more ticks |
| Concave (trimesh) shape on a moving body | Falls through floors, no collision with other trimeshes | Convex hulls or primitives on moving bodies |
| `contact_monitor` off or `max_contacts_reported = 0` | `RigidBody.body_entered` never fires, `get_contact_count()` is 0 | Enable both ([section 11](#11-rigidbody-_integrate_forces-sleeping-freezing-ccd-and-contacts)) |
| Changing physics state inside a physics signal | Errors about being "in/out signal" or "flushing queries" | `set_deferred()`, `call_deferred()` |
| `is_action_just_pressed` with simulated input | The action is seen one step later than pressed | Expected: `Input.action_press()` in a step is "just pressed" in the next one ([section 8](#8-characterbody2d-platformers-and-top-down-movement)) |
| Reading `RayCast` results right after moving | Results describe the previous position (or nothing, at the first step) | `force_raycast_update()` ([section 13](#13-raycast-and-shapecast-nodes)) |
| `floor_snap_length` too short | `is_on_floor()` flickers when running down slopes | Snap ≥ speed · Δt · tan(slope), e.g. 8–16 px ([section 8](#8-characterbody2d-platformers-and-top-down-movement)) |
| Two floors at the same height | The "wrong" one is treated as the platform; not carried | Avoid coplanar overlapping floors ([section 9](#9-characterbody3d-slopes-steps-and-moving-platforms)) |
| Joint created with bodies in a non-rest pose | Limits are centered on the wrong pose | Build in the rest pose ([section 16](#16-joints)) |
| `DampedSpringJoint2D`/`GrooveJoint2D` with body B not at the joint's end | Body yanked to an unexpected place | Body B at `length` along the joint's local +Y ([section 16](#16-joints)) |
| Expecting `DEFAULT` to be Jolt | Old Godot Physics behavior in a "new" 3D project | Set `physics/3d/physics_engine="Jolt Physics"` explicitly ([section 2](#2-physics-engines-godot-physics-and-jolt)) |
| Reading a ragdoll's bone poses with `get_bone_global_pose()` | Always the rest pose | Read in `skeleton_updated`, or use `BoneAttachment3D` ([section 17](#17-ragdolls-soft-bodies-and-vehicles)) |
| Teleporting with physics interpolation on | Objects streak across the screen | `reset_physics_interpolation()` after moving ([section 18](#18-physics-interpolation)) |
| `class_name` scripts in a project never opened in the editor | `Identifier "X" not declared` in headless runs | Run `godot --headless --path . --import` once ([section 6](#6-areas)) |
| Standalone physics script run without a project | Bodies never move | Run inside a project (`--path`) ([section 1](#1-how-physics-works-in-godot)) |
| Mouse picking in headless tests | `input_event` never fires; the viewport is 64 × 64 | Run picking tests with a (virtual) display ([section 14](#14-direct-space-state-queries)) |
| Tall stacks or long chains | Wobble, creep, collapse | Jolt, more solver steps, higher tick rate, mass ratios ≤ 1:10 ([section 10](#10-rigidbody-mass-forces-and-impulses)) |
| `Jolt Physics job system exceeded the maximum number of jobs` warning | Printed once, at random, in some headless `--fixed-fps` test runs on a heavily loaded machine | The module then waits for finished jobs to be reclaimed and continues; results were identical. If you see it in a normally running game, report it as the message asks |

---

## 25. Cheat sheet

```gdscript
# --- Settings ----------------------------------------------------------------
# physics/common/physics_ticks_per_second = 60      max_physics_steps_per_frame = 8
# physics/common/physics_interpolation = true        physics_jitter_fix = 0.0
# physics/3d/physics_engine = "Jolt Physics"         physics/2d/default_gravity = 980
Engine.physics_ticks_per_second = 120
get_tree().physics_interpolation = true

# --- Layers ------------------------------------------------------------------
collision_layer = 0; set_collision_layer_value(2, true)   # "I am in layer 2"
set_collision_mask_value(1, true)                          # "I scan layer 1"
add_collision_exception_with(other_body)

# --- CharacterBody2D ---------------------------------------------------------
if not is_on_floor(): velocity += get_gravity() * delta
if Input.is_action_just_pressed("jump") and is_on_floor(): velocity.y = -sqrt(2.0 * 980.0 * height)
velocity.x = move_toward(velocity.x, Input.get_axis("left", "right") * speed, accel * delta)
move_and_slide()                     # once per physics step
is_on_floor(); is_on_wall(); get_floor_normal(); get_slide_collision(i); get_real_velocity()
# floor_max_angle, floor_snap_length, floor_constant_speed, floor_stop_on_slope, up_direction,
# motion_mode = MOTION_MODE_FLOATING (top-down), platform_on_leave, safe_margin
var c: KinematicCollision2D = move_and_collide(velocity * delta)   # stop at first hit
if c: velocity = velocity.bounce(c.get_normal())

# --- RigidBody ---------------------------------------------------------------
apply_central_impulse(Vector3.UP * 5.0)        # once: kicks, jumps, explosions
apply_central_force(thrust)                     # every step
constant_force = Vector3(0, 0, -10)             # until changed
apply_impulse(impulse, hit_point - global_position)
get_velocity_at_position(point)                 # 4.8
func _integrate_forces(state: PhysicsDirectBodyState3D) -> void:
	state.transform.origin = spawn_point        # safe teleport
# contact_monitor = true; max_contacts_reported = 4; body_entered.connect(...)
# freeze = true; freeze_mode = FREEZE_MODE_KINEMATIC; continuous_cd = true; can_sleep

# --- Queries -----------------------------------------------------------------
var space := get_world_3d().direct_space_state
var q := PhysicsRayQueryParameters3D.create(from, to, mask, [get_rid()])
var hit := space.intersect_ray(q)               # {} if nothing
var r := PhysicsIntersectRayResult3D.new()      # 4.8: reuse it
if space.intersect_ray_into(q, r): print(r.collider, r.position, r.normal)
# intersect_point / intersect_shape / cast_motion / collide_shape / get_rest_info (+ _into)
ray.force_raycast_update()                      # RayCast nodes update during the step
var origin := camera.project_ray_origin(mouse_pos)
var dir := camera.project_ray_normal(mouse_pos)

# --- Areas -------------------------------------------------------------------
area.body_entered.connect(_on_body_entered)
area.gravity_space_override = Area3D.SPACE_OVERRIDE_REPLACE; area.gravity_point = true
area.set_deferred("monitoring", false)          # inside physics callbacks

# --- Interpolation -----------------------------------------------------------
node.reset_physics_interpolation()              # after a teleport
node.physics_interpolation_mode = Node.PHYSICS_INTERPOLATION_MODE_OFF
var shown: Transform3D = node.get_global_transform_interpolated()
```

```console
$ # skip-test (summary of the commands used in this guide)
$ godot --headless --path game --fixed-fps 60                # deterministic physics steps
$ godot --headless --path game --import                      # build the class cache once
$ godot --path game --debug-collisions                       # draw shapes while running
$ printf '[physics]\n3d/physics_engine="GodotPhysics3D"\n' > game/override.cfg   # try another engine
```

---

## 26. Official references

- Physics introduction: https://docs.godotengine.org/en/stable/tutorials/physics/physics_introduction.html
- Using CharacterBody2D/3D: https://docs.godotengine.org/en/stable/tutorials/physics/using_character_body_2d.html
- Using Jolt Physics: https://docs.godotengine.org/en/stable/tutorials/physics/using_jolt_physics.html
- Ray-casting: https://docs.godotengine.org/en/stable/tutorials/physics/ray-casting.html
- Using Area2D: https://docs.godotengine.org/en/stable/tutorials/physics/using_area_2d.html
- Rigid bodies: https://docs.godotengine.org/en/stable/tutorials/physics/rigid_body.html
- Collision shapes (2D and 3D): https://docs.godotengine.org/en/stable/tutorials/physics/collision_shapes_2d.html and https://docs.godotengine.org/en/stable/tutorials/physics/collision_shapes_3d.html
- Ragdoll system: https://docs.godotengine.org/en/stable/tutorials/physics/ragdoll_system.html
- Soft bodies: https://docs.godotengine.org/en/stable/tutorials/physics/soft_body.html
- Physics interpolation: https://docs.godotengine.org/en/stable/tutorials/physics/interpolation/index.html
- Troubleshooting physics issues: https://docs.godotengine.org/en/stable/tutorials/physics/troubleshooting_physics_issues.html
- Large world coordinates: https://docs.godotengine.org/en/stable/tutorials/physics/large_world_coordinates.html
- Class reference: `PhysicsServer2D`, `PhysicsServer3D`, `PhysicsDirectSpaceState2D`, `PhysicsDirectSpaceState3D`, `CharacterBody2D`, `CharacterBody3D`, `RigidBody2D`, `RigidBody3D`, `Area2D`, `Area3D`, `Generic6DOFJoint3D`: https://docs.godotengine.org/en/stable/classes/
- Jolt Physics (the library): https://github.com/jrouwe/JoltPhysics
- Godot 4.8 release notes: https://godotengine.org/releases/4.8/

Related guides in this series: the scene tree and `_physics_process` in [guide 02](02-nodes-scenes-and-scene-tree.md), `TileMapLayer` physics layers in [guide 05](05-2d.md), meshes, imports and `GridMap` collision in [guide 07](07-3d-and-rendering.md), particle collision in [guide 08](08-shaders-and-vfx.md), input actions and navigation in [guide 11](11-input-navigation-and-ai.md), networking physics in [guide 12](12-networking-multiplayer-and-threads.md), profiling in [guide 14](14-export-debugging-performance-and-testing.md), and every 4.8 change in [guide 15](15-whats-new-in-4.8-and-migrating.md).
