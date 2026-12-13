# 3D and rendering

This guide is about making 3D games with Godot 4.8. It starts with the math every 3D programmer needs (vectors, `Basis`, quaternions, `Transform3D`, local and global space) and the `Node3D` API built on it. It then covers geometry (primitive and procedural meshes with `ArrayMesh`, `SurfaceTool`, `ImmediateMesh` and `MeshDataTool`, `MultiMesh` for thousands of copies, importing glTF, Blender and FBX scenes), materials, cameras, lights and shadows, the `Environment` (sky, tonemapping, SSAO, SSIL, SSR, glow, fog, volumetric fog), camera attributes, the global illumination techniques (`LightmapGI`, `VoxelGI`, SDFGI, reflection probes), decals, CSG, `GridMap`, LOD and occlusion culling, and skeletons with the skeleton modifier family. It covers what 4.8 adds to 3D: `Trail3D`, texture mip streaming, screen-space contact shadows, multi-bounce occlusion, decals in the Compatibility renderer, bone skin scale and `BoneSpaceAdjuster3D`, `particles_anim_enabled` and the GridMap and lightmap additions. It ends with the three renderers compared, direct use of the `RenderingServer`, and XR basics.

Shaders (the spatial, sky and fog shading languages, visual shaders, particles in depth, custom `Trail3D` materials, post-processing and compute) are in [Shaders and visual effects](08-shaders-and-vfx.md). Collisions, bodies and raycasts are in [Physics](06-physics.md); playing animations on skeletons is in [Animation and audio](10-animation-and-audio.md); navigation meshes are in [Input, navigation and game AI](11-input-navigation-and-ai.md); profiling the GPU is in [Export, debugging, performance and testing](14-export-debugging-performance-and-testing.md). The basics of nodes and scenes are in [Nodes, scenes and the scene tree](02-nodes-scenes-and-scene-tree.md), and how resources and the import system work in [Resources, data and saving](04-resources-data-and-saving.md).

> **Every example was run.** Each file starts with a file marker comment (`# file:` for GDScript and shell scripts, `; file:` for `project.godot` and `.tscn`). The `console` blocks show the real commands and their real output, produced with Godot 4.8-stable (`4.8.stable.official.6b1d9928d`) on x86-64 Linux. Examples that only compute and print run with `--headless`. Examples that render pixels (screenshots, pixel checks, GPU statistics) ran with a real GPU (an NVIDIA RTX 2060 through Vulkan; the Compatibility renderer through OpenGL) on a virtual X display; on your desktop the same commands open a window for a moment. The screenshots in this guide are the images those commands saved (reduced to a 256-color palette with `pngquant` to keep them small). A few things cannot be run without extra hardware or software (an XR headset, Blender, the editor's lightmap baker); they are labeled as not run. In outputs, a line `...` would stand for lines left out; this guide needed none.

Versions (December 2026): Godot 4.8-stable (released 10 December 2026). Comparisons with the previous release were checked with Godot 4.7.2-stable.

## Table of Contents

1. [3D in Godot at a glance](#1-3d-in-godot-at-a-glance)
2. [Vectors](#2-vectors)
3. [Basis: rotation and scale](#3-basis-rotation-and-scale)
4. [Quaternions](#4-quaternions)
5. [Transform3D: placing things in space](#5-transform3d-placing-things-in-space)
6. [Node3D in practice: local and global](#6-node3d-in-practice-local-and-global)
7. [Meshes and MeshInstance3D](#7-meshes-and-meshinstance3d)
8. [MultiMeshInstance3D: thousands of copies](#8-multimeshinstance3d-thousands-of-copies)
9. [Importing 3D scenes: glTF, Blender, FBX](#9-importing-3d-scenes-gltf-blender-fbx)
10. [Materials: StandardMaterial3D and ORMMaterial3D](#10-materials-standardmaterial3d-and-ormmaterial3d)
11. [Cameras](#11-cameras)
12. [Lights and shadows](#12-lights-and-shadows)
13. [Environment and WorldEnvironment](#13-environment-and-worldenvironment)
14. [Camera attributes: exposure and depth of field](#14-camera-attributes-exposure-and-depth-of-field)
15. [Global illumination and LightmapGI](#15-global-illumination-and-lightmapgi)
16. [VoxelGI and SDFGI](#16-voxelgi-and-sdfgi)
17. [Reflection probes](#17-reflection-probes)
18. [Decals](#18-decals)
19. [CSG: constructive solid geometry](#19-csg-constructive-solid-geometry)
20. [GridMap and MeshLibrary](#20-gridmap-and-meshlibrary)
21. [LOD, visibility ranges and occlusion culling](#21-lod-visibility-ranges-and-occlusion-culling)
22. [Skeletons, bones and skeleton modifiers](#22-skeletons-bones-and-skeleton-modifiers)
23. [Trail3D and LineBase3D (new in 4.8)](#23-trail3d-and-linebase3d-new-in-48)
24. [Texture streaming (new in 4.8)](#24-texture-streaming-new-in-48)
25. [The three renderers compared](#25-the-three-renderers-compared)
26. [RenderingServer direct use](#26-renderingserver-direct-use)
27. [XR basics](#27-xr-basics)
28. [Legacy you will still see](#28-legacy-you-will-still-see)
29. [Common pitfalls](#29-common-pitfalls)
30. [Cheat sheet](#30-cheat-sheet)
31. [Official references](#31-official-references)

---

## 1. 3D in Godot at a glance

A 3D scene in Godot is a tree of nodes like any other scene ([guide 02](02-nodes-scenes-and-scene-tree.md)). What makes it 3D is that the nodes inherit from **`Node3D`** (called `Spatial` in Godot 3), which gives every node a **transform**: a position, a rotation and a scale, relative to its parent. A node with no visual is still useful as a pivot or a group; a node that draws something is a `VisualInstance3D`.

The important part of the class tree:

```text
Node3D                          transform, visibility, look_at, to_local/to_global
├─ VisualInstance3D             has a render "instance" (RID) and render layers
│  ├─ GeometryInstance3D        material_override, shadows, LOD, visibility ranges
│  │  ├─ MeshInstance3D         draws one Mesh resource
│  │  ├─ MultiMeshInstance3D    draws one MultiMesh (thousands of copies)
│  │  ├─ CSGShape3D …           constructive solid geometry (CSGBox3D, CSGCombiner3D …)
│  │  ├─ GPUParticles3D, CPUParticles3D
│  │  ├─ Label3D, Sprite3D, AnimatedSprite3D
│  │  └─ LineBase3D → Trail3D   new in 4.8
│  ├─ Light3D → DirectionalLight3D, OmniLight3D, SpotLight3D
│  ├─ Decal, ReflectionProbe, VoxelGI, LightmapGI, FogVolume, GPUParticlesAttractor3D …
├─ Camera3D → XRCamera3D
├─ Skeleton3D, BoneAttachment3D, SkeletonModifier3D …
├─ GridMap, OccluderInstance3D, WorldEnvironment (a Node, not a Node3D) …
└─ CollisionObject3D … (physics, guide 06)
```

**Conventions** you must know before any math:

| Thing | Godot's convention |
|---|---|
| Handedness | Right-handed coordinate system |
| Up | `+Y` (`Vector3.UP`) |
| Right | `+X` (`Vector3.RIGHT`) |
| Forward (cameras, lights, `look_at`) | `-Z` (`Vector3.FORWARD == Vector3(0, 0, -1)`) |
| Front of an imported model (glTF) | `+Z` (`Vector3.MODEL_FRONT`) - the opposite of `FORWARD` |
| Units | 1 unit = 1 meter (physics gravity is 9.8 units/s²) |
| Angles in code | radians (`rotation`), with `deg_to_rad()` / `rotation_degrees` for degrees |
| Default Euler order | YXZ (`Node3D.rotation_order`) |

The `-Z` forward / `+Z` model-front mismatch surprises everyone: a camera looks down its own `-Z`, but a character exported from Blender as glTF faces `+Z`. That is why `look_at()` has a `use_model_front` parameter (added in 4.3): pass `true` to point the model's `+Z` at the target instead of its `-Z`.

**How a 3D frame is drawn.** Nodes do not draw themselves. Each `VisualInstance3D` owns an *instance* in the `RenderingServer`, placed in a *scenario* (the server-side 3D world of a `World3D`). Every frame the renderer culls instances against the camera frustum (and optionally occluders), sorts opaque objects front to back and transparent ones back to front, renders shadow maps, a depth prepass, the opaque pass, the sky, the transparent pass, and then post-processing (SSAO, SSR, glow, tonemapping…). [Section 25](#26-renderingserver-direct-use) uses that server API directly; [section 24](#25-the-three-renderers-compared) compares the three renderers that implement it.

### A 3D scene written by hand

Every example that renders pixels in this guide lives in one project, `render/`. Its `project.godot` sets a small window and registers an autoload, `Shot`, that saves a screenshot when the command line asks for one and then quits:

```ini
; file: render/project.godot
config_version=5

[application]
config/name="G07 Render"

[autoload]
Shot="*res://shot.gd"

[display]
window/size/viewport_width=800
window/size/viewport_height=450

[rendering]
lights_and_shadows/multi_bounce_occlusion/enabled=true
```

```gdscript
# file: render/shot.gd
extends Node
## Usage: godot --path render SCENE.tscn -- --shot=NAME.png [--frames=N]
## Waits N frames (default 30), saves the viewport to res://shots/NAME.png, quits.

func _ready() -> void:
	var shot := ""
	var frames := 30
	for arg in OS.get_cmdline_user_args():
		if arg.begins_with("--shot="):
			shot = arg.trim_prefix("--shot=")
		elif arg.begins_with("--frames="):
			frames = arg.trim_prefix("--frames=").to_int()
	if shot.is_empty():
		return
	for i in frames:
		await get_tree().process_frame
	await RenderingServer.frame_post_draw
	DirAccess.make_dir_recursive_absolute("res://shots")
	var image := get_viewport().get_texture().get_image()
	image.save_png("res://shots/" + shot)
	print("saved shots/", shot, " ", image.get_size())
	get_tree().quit()
```

Two details matter. `RenderingServer.frame_post_draw` is emitted after the GPU finished the frame, so `get_image()` reads a complete picture. And the script waits 30 frames first, because effects that accumulate over time (auto-exposure, temporal antialiasing, SDFGI, volumetric fog) need a few frames to settle.

Now a first scene, written as a `.tscn` file by hand so you can see how 3D nodes are stored. A transform is serialized as `Transform3D(xx, xy, xz, yx, yy, yz, zx, zy, zz, ox, oy, oz)`: the three basis vectors (the node's local X, Y and Z axes, expressed in the parent's space) followed by the origin.

```ini
; file: render/first_scene.tscn
[gd_scene format=3]

[sub_resource type="PlaneMesh" id="floor_mesh"]
size = Vector2(8, 8)

[sub_resource type="StandardMaterial3D" id="floor_mat"]
albedo_color = Color(0.55, 0.6, 0.55, 1)

[sub_resource type="BoxMesh" id="box_mesh"]

[sub_resource type="StandardMaterial3D" id="box_mat"]
albedo_color = Color(0.85, 0.35, 0.2, 1)

[sub_resource type="SphereMesh" id="sphere_mesh"]

[sub_resource type="StandardMaterial3D" id="sphere_mat"]
albedo_color = Color(0.25, 0.45, 0.9, 1)
metallic = 0.6
roughness = 0.25

[sub_resource type="ProceduralSkyMaterial" id="sky_mat"]

[sub_resource type="Sky" id="sky"]
sky_material = SubResource("sky_mat")

[sub_resource type="Environment" id="env"]
background_mode = 2
sky = SubResource("sky")
tonemap_mode = 4

[node name="FirstScene" type="Node3D"]

[node name="WorldEnvironment" type="WorldEnvironment" parent="."]
environment = SubResource("env")

[node name="Sun" type="DirectionalLight3D" parent="."]
transform = Transform3D(0.866025, -0.353553, 0.353553, 0, 0.707107, 0.707107, -0.5, -0.612372, 0.612372, 0, 5, 0)
shadow_enabled = true

[node name="Floor" type="MeshInstance3D" parent="."]
mesh = SubResource("floor_mesh")
surface_material_override/0 = SubResource("floor_mat")

[node name="Box" type="MeshInstance3D" parent="."]
transform = Transform3D(0.866025, 0, -0.5, 0, 1, 0, 0.5, 0, 0.866025, -0.9, 0.5, 0)
mesh = SubResource("box_mesh")
surface_material_override/0 = SubResource("box_mat")

[node name="Sphere" type="MeshInstance3D" parent="."]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0.9, 0.5, 0.3)
mesh = SubResource("sphere_mesh")
surface_material_override/0 = SubResource("sphere_mat")

[node name="Camera3D" type="Camera3D" parent="."]
transform = Transform3D(1, 0, 0, 0, 0.894427, 0.447214, 0, -0.447214, 0.894427, 0, 2, 4)
```

`background_mode = 2` is `Environment.BG_SKY` and `tonemap_mode = 4` is `TONE_MAPPER_AGX`: a `.tscn` stores enums as integers. The camera transform is a rotation of about -26.6° around X (it looks slightly down) placed at `(0, 2, 4)`. Render it:

```console
$ godot --no-header --path render first_scene.tscn -- --shot=07-first-scene.png
saved shots/07-first-scene.png (800, 450)
```

![A box, a metallic sphere and a floor under a procedural sky, lit by a sun with shadows](images/07-first-scene.png)

Passing a scene path on the command line runs that scene instead of `run/main_scene`. Everything after `--` is ignored by the engine and returned by `OS.get_cmdline_user_args()`. Without `--headless`, Godot opens a window and renders with the GPU; the guide's examples that only print numbers run with `--headless`, which uses a dummy renderer and draws nothing.

## 2. Vectors

`Vector3` is a value type (copied on assignment, like an `int`) with three `float` components. `Vector3i` is the integer version, used for grid cells (`GridMap`, voxel worlds). Most of 3D game math is a handful of `Vector3` operations:

```gdscript
# file: math/vectors.gd
extends SceneTree

func _initialize() -> void:
	var a := Vector3(3, 0, 4)
	var b := Vector3(0, 2, 0)
	print("a + b        = ", a + b)
	print("a * 2        = ", a * 2)
	print("a * b        = ", a * b, "   (component-wise, not a dot product)")
	print("length       = ", a.length(), "   squared: ", a.length_squared())
	print("normalized   = ", a.normalized())
	print("distance     = ", a.distance_to(b))
	print("direction    = ", a.direction_to(b))

	# Dot product: |a||b|cos(angle). Sign tells "in front / behind".
	var forward := Vector3.FORWARD
	var to_enemy := Vector3(1, 0, -1).normalized()
	print("dot          = ", snappedf(forward.dot(to_enemy), 0.001), "  (> 0: in front)")
	print("angle        = ", snappedf(rad_to_deg(forward.angle_to(to_enemy)), 0.01), " deg")
	print("signed angle = ", snappedf(rad_to_deg(forward.signed_angle_to(to_enemy, Vector3.UP)), 0.01), " deg around UP")

	# Cross product: a vector perpendicular to both, right-hand rule.
	print("X cross Y    = ", Vector3.RIGHT.cross(Vector3.UP))
	print("Y cross X    = ", Vector3.UP.cross(Vector3.RIGHT))

	# Projection and sliding: split a velocity on a slope.
	var velocity := Vector3(4, -3, 0)
	var floor_normal := Vector3(0, 1, 0)
	print("slide        = ", velocity.slide(floor_normal))
	print("bounce       = ", velocity.bounce(floor_normal))
	print("project      = ", velocity.project(floor_normal))

	# Interpolation.
	print("lerp 25%     = ", a.lerp(b, 0.25))
	print("move_toward  = ", Vector3.ZERO.move_toward(a, 1.0))
	print("slerp 50%    = ", Vector3.RIGHT.slerp(Vector3.FORWARD, 0.5))
	print("rotated      = ", Vector3.RIGHT.rotated(Vector3.UP, deg_to_rad(90)))
	print("is_equal_approx: ", Vector3.RIGHT.rotated(Vector3.UP, TAU).is_equal_approx(Vector3.RIGHT),
		"  ==: ", Vector3.RIGHT.rotated(Vector3.UP, TAU) == Vector3.RIGHT)

	var cell := Vector3i((Vector3(2.7, -0.2, 5.5)).floor())
	print("cell         = ", cell)
	quit()
```

```console
$ cd math
$ printf 'config_version=5\n\n[application]\nconfig/name="G07 Math"\n' > project.godot
$ godot --headless --no-header --script vectors.gd
a + b        = (3.0, 2.0, 4.0)
a * 2        = (6.0, 0.0, 8.0)
a * b        = (0.0, 0.0, 0.0)   (component-wise, not a dot product)
length       = 5.0   squared: 25.0
normalized   = (0.6, 0.0, 0.8)
distance     = 5.38516473770142
direction    = (-0.557086, 0.371391, -0.742781)
dot          = 0.707  (> 0: in front)
angle        = 45.0 deg
signed angle = -45.0 deg around UP
X cross Y    = (0.0, 0.0, 1.0)
Y cross X    = (0.0, 0.0, -1.0)
slide        = (4.0, 0.0, 0.0)
bounce       = (4.0, 3.0, 0.0)
project      = (0.0, -3.0, 0.0)
lerp 25%     = (2.25, 0.5, 3.0)
move_toward  = (0.6, 0.0, 0.8)
slerp 50%    = (0.707107, 0.0, -0.707107)
rotated      = (-0.0, 0.0, -1.0)
is_equal_approx: true  ==: false
cell         = (2, -1, 5)
```

What to take from it:

- `a * b` multiplies component by component. The dot product is `a.dot(b)`.
- `X cross Y = Z` and `Y cross X = -Z`: the order matters, and the result follows the right-hand rule. Use `cross` to build a perpendicular axis (a "right" vector from "forward" and "up").
- `-0.0` appears in outputs: it equals `0.0` and is harmless.
- `rotated(UP, TAU)` (a full turn) does not give *exactly* `RIGHT` because of floating-point rounding. Compare vectors with `is_equal_approx()`, never with `==`.
- `slide` removes the part of a vector along a normal (what `move_and_slide` does on a floor), `bounce` mirrors it, `project` keeps only that part.
- `slerp` interpolates the direction along an arc and keeps the length; `lerp` moves in a straight line.
- `signed_angle_to(to, axis)` is positive for a counterclockwise turn around `axis`: turning from `FORWARD` toward `+X` (to the right) is clockwise seen from above, so the result is -45°.

## 3. Basis: rotation and scale

A **`Basis`** is a 3×3 matrix stored as three column vectors, `x`, `y` and `z`. Each column is where the node's local X, Y or Z axis points, expressed in the parent's space. The identity basis has `x = (1,0,0)`, `y = (0,1,0)`, `z = (0,0,1)`. A basis encodes rotation, scale and shear together:

- the **length** of each column is the scale along that axis;
- the **directions** of the columns are the rotation;
- if the columns are not perpendicular, the basis is sheared (rare, and usually a bug).

Multiplying a basis by a vector, `basis * v`, computes `basis.x * v.x + basis.y * v.y + basis.z * v.z`: it takes a vector in local space and returns it in parent space (without translation).

```gdscript
# file: math/basis.gd
extends SceneTree

func _initialize() -> void:
	var b := Basis(Vector3.UP, deg_to_rad(90))   # 90° around Y
	print("rotated basis : ", b)
	print("local X goes  : ", b.x.round())
	print("local -Z goes : ", (-b.z).round(), "  (the node's forward)")
	print("b * (1,0,0)   : ", (b * Vector3(1, 0, 0)).round())

	# Scale lives in the column lengths.
	var s := b.scaled(Vector3(2, 1, 1))
	print("scaled        : ", s.get_scale(), " determinant ", snappedf(s.determinant(), 0.001))
	print("orthonormal   : ", s.orthonormalized().get_scale().snappedf(0.001))

	# A mirror has a negative determinant.
	var m := Basis.from_scale(Vector3(-1, 1, 1))
	print("mirror det    : ", m.determinant())

	# Basis * Basis composes rotations: the RIGHT one is applied first.
	var yaw := Basis(Vector3.UP, deg_to_rad(90))
	var pitch := Basis(Vector3.RIGHT, deg_to_rad(90))
	print("yaw*pitch  * FORWARD = ", ((yaw * pitch) * Vector3.FORWARD).round())
	print("pitch*yaw  * FORWARD = ", ((pitch * yaw) * Vector3.FORWARD).round())

	# Inverse of a pure rotation is its transpose (cheap).
	print("inverse==transposed: ", yaw.inverse().is_equal_approx(yaw.transposed()))

	# Floating-point drift: rotating many times slowly breaks orthonormality.
	var drift := Basis.IDENTITY
	for i in 100000:
		drift = drift.rotated(Vector3(0.6, 0.8, 0).normalized(), 0.001)
	print("after 100000 rotations: det = ", drift.determinant(), " ok after orthonormalized: ",
		is_equal_approx(drift.orthonormalized().determinant(), 1.0))
	quit()
```

```console
$ cd math
$ godot --headless --no-header --script basis.gd
rotated basis : [X: (-0.0, 0.0, -1.0), Y: (0.0, 1.0, 0.0), Z: (1.0, 0.0, -0.0)]
local X goes  : (0.0, 0.0, -1.0)
local -Z goes : (-1.0, 0.0, 0.0)  (the node's forward)
b * (1,0,0)   : (0.0, 0.0, -1.0)
scaled        : (1.0, 1.0, 2.0) determinant 2.0
orthonormal   : (1.0, 1.0, 1.0)
mirror det    : -1.0
yaw*pitch  * FORWARD = (0.0, 1.0, 0.0)
pitch*yaw  * FORWARD = (-1.0, 0.0, 0.0)
inverse==transposed: true
after 100000 rotations: det = 1.00263702869415 ok after orthonormalized: true
```

The two `FORWARD` lines show the most important rule of matrix math: **`A * B` applies `B` first, then `A`**. `yaw * pitch` first pitches the forward vector up (to `+Y`), then yaws, which leaves an up vector unchanged. `pitch * yaw` first yaws forward to `-X`, then the pitch around X does nothing to it. When something rotates "the wrong way", check the order of a multiplication first.

Repeated small rotations accumulate rounding error, so a basis slowly stops being orthonormal (its axes are no longer exactly unit length and perpendicular). After many incremental updates (a spinning object updated every frame for hours), call `orthonormalized()`. Physics bodies and `Node3D.rotate*()` already do this for you.

### Euler angles and rotation order

**Euler angles** describe a rotation as three angles around X, Y and Z. `Node3D.rotation` is an Euler vector in radians, and `rotation_degrees` the same in degrees; this is what the inspector shows. Three angles are not enough information on their own: the result depends on the **order** in which the three rotations are applied. Godot's default order is **YXZ** (`EULER_ORDER_YXZ`), chosen for cameras and characters: yaw (Y) is the outermost rotation, so `rotation.y` turns around the world-up axis and `rotation.x` tilts the head up or down around the already-yawed X axis, with no roll mixed in.

```gdscript
# file: math/euler.gd
extends SceneTree

func _initialize() -> void:
	var e := Vector3(deg_to_rad(30), deg_to_rad(45), deg_to_rad(10))
	var by_order := Basis.from_euler(e)                 # default: EULER_ORDER_YXZ
	var by_hand := Basis(Vector3.UP, e.y) * Basis(Vector3.RIGHT, e.x) * Basis(Vector3.BACK, e.z)
	print("from_euler(YXZ) == Ry * Rx * Rz: ", by_order.is_equal_approx(by_hand))

	var xyz := Basis.from_euler(e, EULER_ORDER_XYZ)
	print("same angles, order XYZ, same rotation? ", by_order.is_equal_approx(xyz))

	# Round trip: get_euler() returns angles in the same order.
	print("get_euler (deg): ", (by_order.get_euler() * 180.0 / PI).snappedf(0.01))

	# Many angle triples describe the same rotation.
	var a := Basis.from_euler(Vector3(deg_to_rad(180), 0, deg_to_rad(180)))
	var b := Basis.from_euler(Vector3(0, deg_to_rad(180), 0))
	print("(180,0,180) and (0,180,0) are the same rotation: ", a.is_equal_approx(b))
	print("get_euler of (180,0,180) (deg): ", (a.get_euler() * 180.0 / PI).snappedf(0.01))

	# Gimbal lock: at pitch 90°, yaw and roll turn around the same axis.
	var g1 := Basis.from_euler(Vector3(deg_to_rad(90), deg_to_rad(30), 0))
	var g2 := Basis.from_euler(Vector3(deg_to_rad(90), 0, deg_to_rad(-30)))
	print("gimbal lock, (90,30,0) == (90,0,-30): ", g1.is_equal_approx(g2))
	print("get_euler of (90,0,-30) (deg): ", (g2.get_euler() * 180.0 / PI).snappedf(0.01))
	quit()
```

```console
$ cd math
$ godot --headless --no-header --script euler.gd
from_euler(YXZ) == Ry * Rx * Rz: true
same angles, order XYZ, same rotation? false
get_euler (deg): (30.0, 45.0, 10.0)
(180,0,180) and (0,180,0) are the same rotation: true
get_euler of (180,0,180) (deg): (0.0, 180.0, 0.0)
gimbal lock, (90,30,0) == (90,0,-30): true
get_euler of (90,0,-30) (deg): (90.0, 30.0, 0.0)
```

The last three results are why you should not store rotations as Euler angles in game logic. The same orientation has many Euler representations, `get_euler()` may hand back a different triple than the one you set, and at ±90° pitch one degree of freedom disappears (*gimbal lock*). Euler angles are fine for **input** (a yaw and a pitch from the mouse, clamped to ±89°) and for the inspector. For anything that composes or interpolates rotations, use a `Basis` or a `Quaternion`.

`Node3D.rotation_edit_mode` chooses what the inspector shows for a node: `Euler` (default), `Quaternion` or `Basis`. `Node3D.rotation_order` changes the Euler order of that node's `rotation` property.

## 4. Quaternions

A **`Quaternion`** stores a rotation (only a rotation: no scale) in four numbers `(x, y, z, w)`. For a rotation by angle θ around the unit axis **a**: `(x, y, z) = a · sin(θ/2)` and `w = cos(θ/2)`. You never need to read those numbers; what matters is what quaternions are good at:

- **Interpolation.** `slerp()` (spherical linear interpolation) rotates at a constant angular speed along the shortest arc. Interpolating Euler angles component by component wobbles and can take the long way round.
- **Composition** with `*`, like `Basis` (right operand first), and cheap to renormalize.
- **No gimbal lock.**

```gdscript
# file: math/quaternions.gd
extends SceneTree

func _initialize() -> void:
	var q := Quaternion(Vector3.UP, deg_to_rad(90))
	print("q            = ", q, "  (sin 45°, cos 45°)")
	print("q * FORWARD  = ", (q * Vector3.FORWARD).round())
	print("angle, axis  = ", snappedf(rad_to_deg(q.get_angle()), 0.001), " deg around ", q.get_axis())

	# Convert to and from Basis.
	var b := Basis(q)
	print("Basis(q)     = ", b.get_rotation_quaternion().is_equal_approx(q))

	# Slerp keeps a constant angular speed.
	var from := Quaternion.IDENTITY
	var to := Quaternion(Vector3.UP, deg_to_rad(120))
	for t in [0.0, 0.25, 0.5, 0.75, 1.0]:
		var r := from.slerp(to, t)
		print("slerp %.2f -> %6.2f deg" % [t, rad_to_deg(r.get_angle())])

	# q and -q are the same rotation. slerp takes the short way; slerpni does not check.
	var neg := -to
	print("-q same rotation: ", Basis(neg).is_equal_approx(Basis(to)))
	print("slerp   to -q at 0.5: ", snappedf(rad_to_deg(from.slerp(neg, 0.5).get_angle()), 0.01), " deg")
	print("slerpni to -q at 0.5: ", snappedf(rad_to_deg(from.slerpni(neg, 0.5).get_angle()), 0.01), " deg")

	# Euler round trip and "shortest arc between two directions".
	var euler_q := Quaternion.from_euler(Vector3(0, deg_to_rad(90), 0))
	print("from_euler   = ", euler_q.is_equal_approx(q))
	var arc := Quaternion(Vector3.FORWARD, Vector3.UP)   # rotation taking FORWARD onto UP
	print("arc * FORWARD = ", (arc * Vector3.FORWARD).round())

	# The axis must be normalized: this is a real error.
	var bad_axis := Vector3(1, 1, 0)
	print(Quaternion(bad_axis, 0.5))
	quit()
```

```console
$ cd math
$ godot --headless --no-header --script quaternions.gd
q            = (0, 0.707107, 0, 0.707107)  (sin 45°, cos 45°)
q * FORWARD  = (-1.0, 0.0, 0.0)
angle, axis  = 90.0 deg around (0.0, 1.0, 0.0)
Basis(q)     = true
slerp 0.00 ->   0.04 deg
slerp 0.25 ->  30.00 deg
slerp 0.50 ->  60.00 deg
slerp 0.75 ->  90.00 deg
slerp 1.00 -> 120.00 deg
-q same rotation: true
slerp   to -q at 0.5: 60.0 deg
slerpni to -q at 0.5: 120.0 deg
from_euler   = true
arc * FORWARD = (0.0, 1.0, 0.0)
ERROR: The axis Vector3 (1.0, 1.0, 0.0) must be normalized.
   at: Quaternion (core/math/quaternion.cpp:294)
   GDScript backtrace (most recent call first):
       [0] _initialize (res://quaternions.gd:35)
(0, 0, 0, 1)
```

The first slerp line prints 0.04° instead of 0: `get_angle()` computes `2 * acos(w)`, and `acos` is badly conditioned near 1, so tiny rounding errors in `w` become visible angles. Do not use `get_angle()` to test whether a rotation is "almost identity"; compare with `is_equal_approx(Quaternion.IDENTITY)` instead.

The "slerp to -q" lines show a subtle point. `q` and `-q` describe the same orientation (rotating by θ around **a** or by 360°−θ around −**a**). `slerp()` notices that the dot product is negative and flips one of them, so it rotates 60° to reach the halfway point of a 120° turn. `slerpni()` ("no invert") interpolates the raw numbers and takes the long way, 120° to the halfway point of a 240° turn. Use `slerp()` unless you know you need the other.

The last line shows the error Godot prints when the axis is not normalized: the constructor refuses and returns the identity. Always call `.normalized()` on an axis built from arbitrary numbers.

Other quaternion helpers: `inverse()` (the opposite rotation), `normalized()`, `angle_to()`, `spherical_cubic_interpolate()` (smooth through several keys, used by animation tracks), `log()`/`exp()`.

## 5. Transform3D: placing things in space

A **`Transform3D`** is a `Basis` plus an `origin` (`Vector3`): rotation, scale and translation in one value. `t * point` transforms a point: `t.basis * point + t.origin`. Every `Node3D.transform` is relative to the parent; `global_transform` is relative to the world. The rule that ties them together:

```text
child.global_transform == parent.global_transform * child.transform
```

```gdscript
# file: math/transforms.gd
extends SceneTree

func _initialize() -> void:
	# A turret on a ship: the ship is at (10,0,0) and turned 90° left (around +Y).
	var ship := Transform3D(Basis(Vector3.UP, deg_to_rad(90)), Vector3(10, 0, 0))
	# The turret is 2 m in front of the ship's center: local (0, 1, -2).
	var turret_local := Transform3D(Basis.IDENTITY, Vector3(0, 1, -2))
	var turret_global := ship * turret_local
	print("turret global origin: ", turret_global.origin.round())

	# Points: local -> global with *, global -> local with the inverse.
	var p_global := ship * Vector3(0, 0, -5)
	print("5 m ahead of ship   : ", p_global.round())
	print("back to local       : ", (ship.affine_inverse() * p_global).round())
	# Vectors that are directions: use the basis only (no translation).
	print("ship forward (world): ", (ship.basis * Vector3.FORWARD).round())

	# inverse() is only right without scale; affine_inverse() always is.
	var scaled := Transform3D(Basis.from_scale(Vector3(2, 2, 2)), Vector3(1, 0, 0))
	print("inverse() * t       : ", (scaled.inverse() * scaled).basis.get_scale())
	print("affine_inverse() * t: ", (scaled.affine_inverse() * scaled).basis.get_scale())

	# Helper constructors.
	var cam := Transform3D.IDENTITY.translated(Vector3(0, 5, 5)).looking_at(Vector3.ZERO)
	print("camera looks along  : ", (-cam.basis.z).snappedf(0.001))
	print("rotated (parent sp.): ", Transform3D.IDENTITY.translated(Vector3(1, 0, 0)).rotated(Vector3.UP, PI / 2).origin.round())
	print("rotated_local       : ", Transform3D.IDENTITY.translated(Vector3(1, 0, 0)).rotated_local(Vector3.UP, PI / 2).origin.round())

	# Interpolation: rotation is slerped, origin and scale are lerped.
	var a := Transform3D(Basis.IDENTITY, Vector3.ZERO)
	var b := Transform3D(Basis(Vector3.UP, deg_to_rad(90)), Vector3(4, 0, 0))
	var mid := a.interpolate_with(b, 0.5)
	print("halfway origin      : ", mid.origin, "  angle ", snappedf(rad_to_deg(mid.basis.get_rotation_quaternion().get_angle()), 0.01))
	quit()
```

```console
$ cd math
$ godot --headless --no-header --script transforms.gd
turret global origin: (8.0, 1.0, 0.0)
5 m ahead of ship   : (5.0, 0.0, 0.0)
back to local       : (0.0, 0.0, -5.0)
ship forward (world): (-1.0, 0.0, 0.0)
inverse() * t       : (4.0, 4.0, 4.0)
affine_inverse() * t: (1.0, 1.0, 1.0)
camera looks along  : (0.0, -0.707, -0.707)
rotated (parent sp.): (0.0, 0.0, -1.0)
rotated_local       : (1.0, 0.0, 0.0)
halfway origin      : (2.0, 0.0, 0.0)  angle 45.0
```

`rotated()` and `translated()` operate in the **parent** space (they pre-multiply), so the point at `(1,0,0)` swings around the parent's origin. `rotated_local()` and `translated_local()` operate in the transform's **own** space (they post-multiply), so the object turns on the spot. The same pair exists on `Node3D`, as `rotate()` vs `rotate_object_local()`.

`interpolate_with()` decomposes both transforms, slerps the rotations, lerps scale and origin, and recombines. That is the right tool for blending poses, smoothing a camera toward a target, or animating a door between "closed" and "open" transforms.

## 6. Node3D in practice: local and global

`Node3D` wraps a `Transform3D` with convenient properties and methods. The properties come in pairs, local and global:

| Local (relative to parent) | Global (relative to the world) |
|---|---|
| `transform` | `global_transform` |
| `position` | `global_position` |
| `rotation`, `rotation_degrees` (Euler) | `global_rotation`, `global_rotation_degrees` |
| `basis`, `quaternion` | `global_basis` |
| `scale` | (none: take `global_basis.get_scale()`) |

Reading a global property computes `parent.global_transform * transform` (Godot caches it and marks it dirty when an ancestor moves). Writing one computes the local transform that produces it. Global properties need the node to be inside the tree.

The movement methods:

| Method | Space | What it does |
|---|---|---|
| `translate(offset)` | local | moves along the node's own axes |
| `global_translate(offset)` | global | moves along world axes |
| `rotate(axis, angle)` | parent | rotates the node's basis around an axis given in parent space; the position does not change |
| `rotate_x/_y/_z(angle)` | parent | the same around a parent axis |
| `rotate_object_local(axis, angle)` | local | rotates around one of the node's own axes |
| `global_rotate(axis, angle)` | global | rotates the basis around an axis given in world space; the position does not change |
| `scale_object_local(scale)` | local | scales along the node's own axes |
| `look_at(target, up, use_model_front)` | global | turns `-Z` (or `+Z`) toward a global point |
| `look_at_from_position(pos, target, up)` | global | moves, then looks |
| `to_local(global_point)`, `to_global(local_point)` | | convert points |

```gdscript
# file: math/node3d.gd
extends SceneTree

func _initialize() -> void:
	# SceneTree scripts run before the root window enters the tree. Wait one
	# frame so that global_* properties and look_at() work.
	await process_frame

	var ship := Node3D.new()
	ship.name = "Ship"
	root.add_child(ship)
	ship.position = Vector3(10, 0, 0)
	ship.rotation_degrees = Vector3(0, 90, 0)

	var turret := Node3D.new()
	turret.name = "Turret"
	ship.add_child(turret)
	turret.position = Vector3(0, 1, -2)
	print("turret position        : ", turret.position)
	print("turret global_position : ", turret.global_position.round())
	print("to_global(0,0,-5)      : ", turret.to_global(Vector3(0, 0, -5)).round())
	print("to_local(world origin) : ", turret.to_local(Vector3.ZERO).round())

	# rotate() vs rotate_object_local(): pitch the turret up 30°, then yaw 90°.
	var a := Node3D.new()
	var b := Node3D.new()
	root.add_child(a)
	root.add_child(b)
	for n: Node3D in [a, b]:
		n.rotate_object_local(Vector3.RIGHT, deg_to_rad(30))   # pitch up
	a.rotate(Vector3.UP, deg_to_rad(90))                       # yaw around parent's Y
	b.rotate_object_local(Vector3.UP, deg_to_rad(90))          # yaw around its own, tilted Y
	print("rotate()              -> forward ", (-a.basis.z).snappedf(0.001), " up ", a.basis.y.snappedf(0.001))
	print("rotate_object_local() -> forward ", (-b.basis.z).snappedf(0.001), " up ", b.basis.y.snappedf(0.001))

	# translate() moves along local axes, global_translate() along world axes.
	var c := Node3D.new()
	root.add_child(c)
	c.rotation_degrees.y = 90
	c.translate(Vector3.FORWARD)
	print("translate(FORWARD)        : ", c.position.round())
	c.global_translate(Vector3.FORWARD)
	print("then global_translate(...): ", c.position.round())

	# look_at: -Z points at the target. use_model_front=true points +Z instead.
	var eye := Node3D.new()
	root.add_child(eye)
	eye.look_at_from_position(Vector3(0, 0, 0), Vector3(5, 0, 0))
	print("look_at -> -Z = ", (-eye.global_basis.z).round(), " rotation_degrees ", eye.rotation_degrees.round())
	eye.look_at(Vector3(5, 0, 0), Vector3.UP, true)
	print("model front -> +Z = ", eye.global_basis.z.round())

	# top_level: the node ignores the parent's transform (a projectile fired
	# from a moving gun, a camera that follows but must not inherit rotation).
	var bullet := Node3D.new()
	turret.add_child(bullet)
	bullet.position = Vector3(0, 0, -1)
	print("bullet global before top_level: ", bullet.global_position.round())
	bullet.top_level = true
	print("bullet global after top_level : ", bullet.global_position.round(), "  local ", bullet.position.round())
	ship.position.x += 100
	print("after the ship moved 100 m    : ", bullet.global_position.round())

	# Setting a global property computes the local one.
	turret.global_position = Vector3(0, 0, 0)
	print("turret local after global set : ", turret.position.round())
	quit()
```

```console
$ cd math
$ godot --headless --no-header --script node3d.gd
turret position        : (0.0, 1.0, -2.0)
turret global_position : (8.0, 1.0, 0.0)
to_global(0,0,-5)      : (3.0, 1.0, 0.0)
to_local(world origin) : (0.0, -1.0, -8.0)
rotate()              -> forward (-0.866, 0.5, 0.0) up (0.5, 0.866, 0.0)
rotate_object_local() -> forward (-1.0, 0.0, 0.0) up (0.0, 0.866, 0.5)
translate(FORWARD)        : (-1.0, 0.0, 0.0)
then global_translate(...): (-1.0, 0.0, -1.0)
look_at -> -Z = (1.0, 0.0, 0.0) rotation_degrees (0.0, -90.0, 0.0)
model front -> +Z = (1.0, 0.0, 0.0)
bullet global before top_level: (7.0, 1.0, 0.0)
bullet global after top_level : (7.0, 1.0, 0.0)  local (7.0, 1.0, 0.0)
after the ship moved 100 m    : (7.0, 1.0, 0.0)
turret local after global set : (0.0, 0.0, -110.0)
```

Read the `rotate()` vs `rotate_object_local()` lines carefully: both start from the same node pitched up by 30°. Yawing around the **parent's** Y keeps the nose 30° above the horizon (forward `y = 0.5`) and keeps the up vector in the same vertical plane as forward: no roll. That is what a first-person camera needs. Yawing around the node's **own**, tilted Y swings the nose down to the horizon and leaves the node rolled by 30° (its up vector now leans sideways, `z = 0.5`); that is how an aircraft turns. A first-person controller therefore usually has two nodes: a body that yaws (`rotate_y`) and a head/camera child that pitches (`rotate_x`), which keeps both rotations independent and never introduces roll.

`top_level = true` keeps the node's current global transform at the moment it is set (Godot converts it), and from then on its `transform` *is* global. It still belongs to the parent in the tree (it is freed with it, it inherits visibility).

### Transform notifications and visibility

A `Node3D` can ask to be told when its global transform changes, which is cheaper than polling every frame:

```gdscript
# file: math/notify.gd
extends SceneTree

class Watcher extends Node3D:
	func _notification(what: int) -> void:
		if what == NOTIFICATION_TRANSFORM_CHANGED:
			print("  ", name, " moved to ", global_position)

func _initialize() -> void:
	await process_frame
	var parent := Node3D.new()
	root.add_child(parent)
	var w := Watcher.new()
	w.name = "Watcher"
	parent.add_child(w)
	w.set_notify_transform(true)        # off by default
	print("moving the parent:")
	parent.position = Vector3(1, 0, 0)
	await process_frame                 # notifications are batched to the end of the frame
	print("moving the parent twice in one frame:")
	parent.position = Vector3(2, 0, 0)
	parent.position = Vector3(3, 0, 0)
	await process_frame

	parent.visible = false
	print("w.visible = ", w.visible, "  w.is_visible_in_tree() = ", w.is_visible_in_tree())
	quit()
```

```console
$ cd math
$ godot --headless --no-header --script notify.gd
moving the parent:
  Watcher moved to (1.0, 0.0, 0.0)
moving the parent twice in one frame:
  Watcher moved to (3.0, 0.0, 0.0)
w.visible = true  w.is_visible_in_tree() = false
```

Since 4.3, transform notifications are deferred and coalesced: two moves in one frame produce a single `NOTIFICATION_TRANSFORM_CHANGED`. `set_notify_local_transform()` is the variant for `NOTIFICATION_LOCAL_TRANSFORM_CHANGED` (only changes of the node's own `transform`). In 4.8 the old virtual methods `_enter_world()`/`_exit_world()` are gone; use `NOTIFICATION_ENTER_WORLD` and `NOTIFICATION_EXIT_WORLD`.

`visible = false` hides a node and all its children, but `visible` itself keeps the node's own flag; `is_visible_in_tree()` tells whether it is really drawn.

### Smooth motion: interpolating transforms over time

Many effects are "move the current transform a bit toward a target every frame". Use a frame-rate independent weight, `1 - exp(-speed * delta)`; a constant weight like `0.1` would make the motion depend on the frame rate.

```gdscript
# file: math/follow.gd
extends SceneTree

func _initialize() -> void:
	await process_frame
	var target := Transform3D(Basis(Vector3.UP, deg_to_rad(90)), Vector3(10, 2, 0))
	for fps: int in [30, 60, 144]:
		var cam := Transform3D.IDENTITY
		var delta := 1.0 / fps
		for frame in fps:   # simulate exactly one second
			cam = cam.interpolate_with(target, 1.0 - exp(-4.0 * delta))
		print("%3d fps: origin %s  yaw %.2f deg" % [fps, cam.origin.snappedf(0.001),
			rad_to_deg(cam.basis.get_euler().y)])
	quit()
```

```console
$ cd math
$ godot --headless --no-header --script follow.gd
 30 fps: origin (9.817, 1.963, 0.0)  yaw 88.35 deg
 60 fps: origin (9.817, 1.963, 0.0)  yaw 88.35 deg
144 fps: origin (9.817, 1.963, 0.0)  yaw 88.35 deg
```

The camera is at the same place after one second whatever the frame rate. For objects moved in `_physics_process`, Godot can also interpolate between physics ticks for you (*physics interpolation*, `physics/common/physics_interpolation`); see [guide 06](06-physics.md).

## 7. Meshes and MeshInstance3D

A **`Mesh`** is a resource: geometry stored on the GPU, made of one or more **surfaces**. Each surface is one draw call with one material, built from arrays of vertex data (positions, normals, UVs, colors…) and usually an index array. A **`MeshInstance3D`** node places a mesh in the world. Because the mesh is a resource, a thousand `MeshInstance3D` nodes can share one mesh in memory.

The `Mesh` family:

| Class | What it is |
|---|---|
| `ArrayMesh` | The general mesh: surfaces built from arrays. Imported models become `ArrayMesh`. |
| `PrimitiveMesh` subclasses | Parametric shapes generated on the fly: `BoxMesh`, `SphereMesh`, `CapsuleMesh`, `CylinderMesh` (cone with `top_radius = 0`), `PlaneMesh`, `QuadMesh`, `PrismMesh`, `TorusMesh`, `TextMesh` (extruded text), `PointMesh`, `TubeTrailMesh` and `RibbonTrailMesh` (for particle trails) |
| `ImmediateMesh` | Rebuilt by code every frame, for debug lines and small dynamic shapes |
| `PlaceholderMesh` | Has only an AABB; used in exported dedicated servers where geometry is stripped |

Primitive meshes expose their generated arrays, so you can see what they cost:

```gdscript
# file: meshes/primitives.gd
extends SceneTree

func _initialize() -> void:
	var meshes: Array[PrimitiveMesh] = [BoxMesh.new(), SphereMesh.new(), CapsuleMesh.new(),
		CylinderMesh.new(), PlaneMesh.new(), QuadMesh.new(), PrismMesh.new(), TorusMesh.new()]
	print("%-13s %8s %8s  %s" % ["mesh", "vertices", "indices", "AABB size"])
	for m in meshes:
		var arrays := m.get_mesh_arrays()
		var verts: PackedVector3Array = arrays[Mesh.ARRAY_VERTEX]
		var idx: PackedInt32Array = arrays[Mesh.ARRAY_INDEX]
		print("%-13s %8d %8d  %s" % [m.get_class(), verts.size(), idx.size(), m.get_aabb().size])

	var sphere := SphereMesh.new()
	sphere.radial_segments = 16
	sphere.rings = 8
	print("low-poly sphere: ", sphere.get_mesh_arrays()[Mesh.ARRAY_VERTEX].size(), " vertices")
	quit()
```

```console
$ cd meshes
$ printf 'config_version=5\n\n[application]\nconfig/name="G07 Meshes"\n' > project.godot
$ godot --headless --no-header --script primitives.gd
mesh          vertices  indices  AABB size
BoxMesh             24       36  (1.0, 1.0, 1.0)
SphereMesh        2210    12672  (0.998867, 1.0, 0.998867)
CapsuleMesh       1950    10368  (1.0, 2.0, 1.0)
CylinderMesh       522     2304  (1.0, 2.0, 1.0)
PlaneMesh            4        6  (2.0, 0.0, 2.0)
QuadMesh             4        6  (1.0, 1.0, 0.0)
PrismMesh           20       24  (1.0, 1.0, 1.0)
TorusMesh         2145    12288  (2.0, 0.5, 2.0)
low-poly sphere: 170 vertices
```

A box has 24 vertices, not 8: each corner belongs to three faces with three different normals (and UVs), and a vertex is the *combination* of all its attributes. Sharp edges always duplicate vertices; smooth surfaces share them.

`MeshInstance3D` adds per-instance things on top of the shared mesh:

- `surface_material_override/N` (`set_surface_override_material()`): replace surface N's material for this instance only ([section 13](#10-materials-standardmaterial3d-and-ormmaterial3d)).
- `skeleton` and `skin`: for skinned meshes ([section 22](#22-skeletons-bones-and-skeleton-modifiers)).
- Blend shape weights (`blend_shapes/NAME`), for morph targets such as facial expressions.
- `create_trimesh_collision()`, `create_convex_collision()`, `create_multiple_convex_collisions()`: generate physics shapes as a child `StaticBody3D` (what *Mesh > Create Collision Shape* in the editor toolbar does).

And from `GeometryInstance3D`: `material_override`, `material_overlay`, `cast_shadow`, `gi_mode`, `lod_bias`, the visibility range properties, `transparency` and `extra_cull_margin`.

### Winding order and normals

A triangle has a front and a back. Godot treats a triangle as **front-facing when its vertices appear in clockwise order** as seen by the camera, and by default it does not draw back faces (*backface culling*, `cull_mode = CULL_BACK` in the material). The vertex **normal** is a separate attribute used for lighting; it does not decide which side is front, but it should agree with the winding or lighting will look inside-out.

### ArrayMesh from raw arrays

The lowest level of mesh building: fill packed arrays, put them in an `Array` of size `Mesh.ARRAY_MAX` at the right indices, and call `add_surface_from_arrays()`:

```gdscript
# file: meshes/array_mesh.gd
extends SceneTree

func _initialize() -> void:
	# A 2x1 quad in the XY plane, facing +Z (toward a camera at +Z), two triangles.
	var vertices := PackedVector3Array([
		Vector3(-1, 0, 0), Vector3(-1, 1, 0), Vector3(1, 1, 0), Vector3(1, 0, 0)])
	var normals := PackedVector3Array([Vector3.BACK, Vector3.BACK, Vector3.BACK, Vector3.BACK])
	var uvs := PackedVector2Array([Vector2(0, 1), Vector2(0, 0), Vector2(1, 0), Vector2(1, 1)])
	# Clockwise as seen from +Z: bottom-left, top-left, top-right; then bottom-left, top-right, bottom-right.
	var indices := PackedInt32Array([0, 1, 2, 0, 2, 3])

	var arrays := []
	arrays.resize(Mesh.ARRAY_MAX)
	arrays[Mesh.ARRAY_VERTEX] = vertices
	arrays[Mesh.ARRAY_NORMAL] = normals
	arrays[Mesh.ARRAY_TEX_UV] = uvs
	arrays[Mesh.ARRAY_INDEX] = indices

	var mesh := ArrayMesh.new()
	mesh.add_surface_from_arrays(Mesh.PRIMITIVE_TRIANGLES, arrays)
	mesh.surface_set_name(0, "quad")
	print("surfaces: ", mesh.get_surface_count(), "  vertices: ", mesh.surface_get_array_len(0),
		"  indices: ", mesh.surface_get_array_index_len(0))
	print("aabb: ", mesh.get_aabb())
	var fmt := mesh.surface_get_format(0)
	print("has normals: ", fmt & Mesh.ARRAY_FORMAT_NORMAL != 0, "  has colors: ", fmt & Mesh.ARRAY_FORMAT_COLOR != 0)

	# MeshDataTool computes face normals from the winding: +Z, matching our normals.
	var mdt := MeshDataTool.new()
	mdt.create_from_surface(mesh, 0)
	print("face 0 normal from winding: ", mdt.get_face_normal(0))

	# Other primitive types: lines need no indices.
	var line_arrays := []
	line_arrays.resize(Mesh.ARRAY_MAX)
	line_arrays[Mesh.ARRAY_VERTEX] = PackedVector3Array([Vector3.ZERO, Vector3.UP, Vector3.UP, Vector3(1, 1, 0)])
	mesh.add_surface_from_arrays(Mesh.PRIMITIVE_LINES, line_arrays)
	print("surface 1 primitive: ", mesh.surface_get_primitive_type(1) == Mesh.PRIMITIVE_LINES)

	# Save as a binary resource (smaller and faster to load than .tres for meshes).
	print("save: ", error_string(ResourceSaver.save(mesh, "res://quad.res")))
	quit()
```

```console
$ cd meshes
$ godot --headless --no-header --script array_mesh.gd
surfaces: 1  vertices: 4  indices: 6
aabb: [P: (-1.0, 0.0, 0.0), S: (2.0, 1.0, 0.00001)]
has normals: true  has colors: false
face 0 normal from winding: (0.0, 0.0, 1.0)
surface 1 primitive: true
save: OK
```

The face normal that `MeshDataTool` computes from the clockwise order points to `+Z`, toward the viewer, which confirms the rule. Primitive types are `PRIMITIVE_POINTS`, `PRIMITIVE_LINES`, `PRIMITIVE_LINE_STRIP`, `PRIMITIVE_TRIANGLES` and `PRIMITIVE_TRIANGLE_STRIP`. Lines are always 1 pixel wide (GPUs do not support thick lines portably); for thick lines use quads, or `Trail3D` ([section 23](#23-trail3d-and-linebase3d-new-in-48)).

To change a mesh every frame without rebuilding it, keep the vertex count fixed and use `surface_update_vertex_region()` with the raw bytes, or move the work to a vertex shader ([guide 08](08-shaders-and-vfx.md)).

### SurfaceTool: procedural terrain

Filling arrays by hand is tedious. **`SurfaceTool`** builds a surface one vertex at a time: you set the attributes of the next vertex (`set_normal`, `set_uv`, `set_color`…) and then call `add_vertex()`, which "commits" the vertex with the current attributes. It can then deduplicate vertices (`index()`), compute normals (`generate_normals()`) and tangents (`generate_tangents()`, needed for normal maps), and create LODs.

A terrain from a heightmap made with `FastNoiseLite`, colored by height, used again in the next section and in a screenshot:

```gdscript
# file: render/terrain_builder.gd
class_name TerrainBuilder
extends RefCounted

const SIZE := 64          # quads per side
const CELL := 0.5         # meters per quad
const HEIGHT := 6.0       # maximum height

static func make_noise() -> FastNoiseLite:
	var noise := FastNoiseLite.new()
	noise.seed = 7
	noise.frequency = 0.03
	noise.fractal_octaves = 4
	return noise

static func height_at(noise: FastNoiseLite, x: float, z: float) -> float:
	# x, z in world meters, terrain centered on the origin.
	return (noise.get_noise_2d(x / CELL, z / CELL) * 0.5 + 0.5) * HEIGHT

static func color_for(h: float) -> Color:
	if h < 2.2:
		return Color(0.76, 0.70, 0.50)      # sand
	elif h < 4.0:
		return Color(0.30, 0.55, 0.25)      # grass
	return Color(0.50, 0.48, 0.46)          # rock

static func build(noise: FastNoiseLite) -> ArrayMesh:
	var st := SurfaceTool.new()
	st.begin(Mesh.PRIMITIVE_TRIANGLES)
	var half := SIZE * CELL / 2.0
	for z in SIZE:
		for x in SIZE:
			# Four corners of this quad, in world coordinates.
			var corners: Array[Vector3] = []
			for c: Vector2i in [Vector2i(0, 0), Vector2i(1, 0), Vector2i(1, 1), Vector2i(0, 1)]:
				var wx := (x + c.x) * CELL - half
				var wz := (z + c.y) * CELL - half
				corners.append(Vector3(wx, height_at(noise, wx, wz), wz))
			# Two clockwise triangles (seen from above): 0-1-2 and 0-2-3.
			for i: int in [0, 1, 2, 0, 2, 3]:
				var v := corners[i]
				st.set_color(color_for(v.y))
				st.set_uv(Vector2(v.x, v.z) / (SIZE * CELL) + Vector2(0.5, 0.5))
				st.add_vertex(v)
	st.index()               # merge identical vertices, build the index array
	st.generate_normals()    # smooth normals from the triangles
	return st.commit()
```

```gdscript
# file: meshes/terrain_stats.gd
extends SceneTree

func _initialize() -> void:
	var noise := TerrainBuilder.make_noise()
	var start := Time.get_ticks_usec()
	var mesh := TerrainBuilder.build(noise)
	var ms := (Time.get_ticks_usec() - start) / 1000.0
	print("vertices after index(): ", mesh.surface_get_array_len(0))
	print("indices: ", mesh.surface_get_array_index_len(0), " (", mesh.surface_get_array_index_len(0) / 3, " triangles)")
	print("aabb: ", mesh.get_aabb().position.snappedf(0.01), " size ", mesh.get_aabb().size.snappedf(0.01))
	print("built in under a second: ", ms < 1000.0)
	quit()
```

`class_name TerrainBuilder` is registered in the project's global class cache, which the editor (or an import run) builds. The `meshes/` project needs the file too, so copy it there and let Godot scan the project once with `--import`:

```console
$ cp render/terrain_builder.gd meshes/
$ cd meshes
$ (godot --headless --no-header --import; true) >/dev/null 2>&1
$ godot --headless --no-header --script terrain_stats.gd
vertices after index(): 4225
indices: 24576 (8192 triangles)
aabb: (-16.0, 1.36, -16.0) size (32.0, 3.82, 32.0)
built in under a second: true
```

> **Why `(godot ... --import; true)`?** Godot 4.8.0's headless editor sometimes crashes while it shuts down after `--import` has finished its work: it prints `ERROR: Parameter "singleton" is null.` (from `is_cmdline_mode`) and then the shell reports `Aborted (core dumped)`. The imported files and the class cache are complete by then. So the commands in this guide run the import in a subshell that ignores its exit status. In your own scripts and CI jobs, check the result (for example that `.godot/imported/` or `.godot/global_script_class_cache.cfg` exists) instead of the exit code; [guide 14](14-export-debugging-performance-and-testing.md) shows this in a CI pipeline.

Without `index()`, the mesh would have 6 vertices per quad (24 576); after it, each grid point is stored once (65 × 65 = 4 225), and the index array says how triangles reuse them. `generate_normals()` averages the face normals of the triangles that share a vertex, so the result is smooth; call `set_smooth_group(-1)` before adding vertices to get flat-shaded faces instead.

Other `SurfaceTool` entry points: `create_from(mesh, surface)` to edit an existing surface, `append_from(mesh, surface, transform)` to merge several meshes into one (fewer draw calls), `add_triangle_fan()`, `set_bones()`/`set_weights()` for skinned meshes, `set_custom(channel, color)` for shader data, and `generate_lod()` ([section 20](#21-lod-visibility-ranges-and-occlusion-culling)).

### ImmediateMesh: geometry rebuilt every frame

`ImmediateMesh` is the simple way to draw something that changes every frame: debug lines, a laser, a selection outline. You clear it and add vertices between `surface_begin()` and `surface_end()`. It is slow for large geometry (everything is re-uploaded every frame), so keep it to a few hundred vertices.

```gdscript
# file: meshes/immediate.gd
extends SceneTree

func _initialize() -> void:
	var im := ImmediateMesh.new()
	var material := StandardMaterial3D.new()
	material.shading_mode = BaseMaterial3D.SHADING_MODE_UNSHADED
	material.vertex_color_use_as_albedo = true

	# Draw the three axes as colored lines (what a debug gizmo does each frame).
	im.clear_surfaces()
	im.surface_begin(Mesh.PRIMITIVE_LINES, material)
	for axis: Vector3 in [Vector3.RIGHT, Vector3.UP, Vector3.BACK]:
		im.surface_set_color(Color(axis.x, axis.y, axis.z))
		im.surface_add_vertex(Vector3.ZERO)
		im.surface_add_vertex(axis)
	im.surface_end()
	print("surfaces: ", im.get_surface_count(), "  aabb: ", im.get_aabb())
	quit()
```

```console
$ cd meshes
$ godot --headless --no-header --script immediate.gd
surfaces: 1  aabb: [P: (0.0, 0.0, 0.0), S: (1.0, 1.0, 1.0)]
```

### MeshDataTool: editing vertices with adjacency

`MeshDataTool` loads one surface into an editable structure with **vertices, edges and faces** and their connections (which faces share an edge, which edges touch a vertex). It is the tool when you need topology: deforming along normals, finding boundary edges, coloring faces.

```gdscript
# file: meshes/mesh_data_tool.gd
extends SceneTree

func _initialize() -> void:
	# Start from a sphere converted to an ArrayMesh (MeshDataTool needs indexed triangles).
	var sphere := SphereMesh.new()
	sphere.radial_segments = 24
	sphere.rings = 12
	var mesh := ArrayMesh.new()
	mesh.add_surface_from_arrays(Mesh.PRIMITIVE_TRIANGLES, sphere.get_mesh_arrays())

	var mdt := MeshDataTool.new()
	mdt.create_from_surface(mesh, 0)
	print("vertices %d, edges %d, faces %d" % [mdt.get_vertex_count(), mdt.get_edge_count(), mdt.get_face_count()])

	# Push every vertex out along its normal by a noise amount: a lumpy asteroid.
	var noise := FastNoiseLite.new()
	noise.seed = 3
	noise.frequency = 1.0    # the default 0.01 is far too smooth for a 1 m object
	for i in mdt.get_vertex_count():
		var v := mdt.get_vertex(i)
		var n := mdt.get_vertex_normal(i)
		mdt.set_vertex(i, v + n * noise.get_noise_3dv(v * 4.0) * 0.3)

	# Adjacency: how many faces touch vertex 30, and which edges does face 0 have?
	print("faces around vertex 30: ", mdt.get_vertex_faces(30).size())
	print("edges of face 0: ", [mdt.get_face_edge(0, 0), mdt.get_face_edge(0, 1), mdt.get_face_edge(0, 2)])

	# Boundary edges belong to only one face. A closed sphere has... let's see.
	var boundary := 0
	for e in mdt.get_edge_count():
		if mdt.get_edge_faces(e).size() == 1:
			boundary += 1
	print("boundary edges: ", boundary)

	mesh.clear_surfaces()
	mdt.commit_to_surface(mesh)
	print("committed, aabb size now ", mesh.get_aabb().size.snappedf(0.001))
	quit()
```

```console
$ cd meshes
$ godot --headless --no-header --script mesh_data_tool.gd
vertices 350, edges 973, faces 624
faces around vertex 30: 6
edges of face 0: [0, 1, 2]
boundary edges: 74
committed, aabb size now (1.242, 1.175, 1.098)
```

The boundary count is the instructive surprise. A `SphereMesh` is generated like a globe with a UV seam: the vertices along the seam (and at the poles) are duplicated, because they need two different UV coordinates. To `MeshDataTool` those copies are different vertices, so the seam looks like an open edge. Topology code must weld vertices by position first if it needs a closed surface. After moving vertices, the stored normals are stale: recompute them (`SurfaceTool.create_from()` + `generate_normals()`) if lighting matters.

## 8. MultiMeshInstance3D: thousands of copies

Every `MeshInstance3D` costs a node, a render instance, and at least one draw call (batched by the renderer where possible). For grass, trees, rocks, crowds and bullets, use a **`MultiMesh`**: one mesh, one array of per-instance transforms (and optional colors and custom data), drawn with a single instanced draw call. A `MultiMeshInstance3D` node displays it.

The trade-offs:

- all instances share the mesh and the material (vary them with per-instance color and `INSTANCE_CUSTOM` in a shader);
- the whole MultiMesh is culled as one object, by one AABB: if any part is visible, all instances are drawn. Split a big forest into several chunks so culling still works;
- instances have no collision and no node; you manage them by index.

Scatter 2 000 trees on the terrain from the previous section, sampling the same noise for their height:

```gdscript
# file: render/terrain.gd
extends Node3D

func _ready() -> void:
	var noise := TerrainBuilder.make_noise()

	var ground := MeshInstance3D.new()
	ground.mesh = TerrainBuilder.build(noise)
	var ground_mat := StandardMaterial3D.new()
	ground_mat.vertex_color_use_as_albedo = true
	ground_mat.vertex_color_is_srgb = true       # our colors are sRGB values (see below)
	ground_mat.roughness = 0.95
	ground.material_override = ground_mat
	add_child(ground)

	# The tree: a cone (cylinder with top radius 0), shared by all instances.
	var cone := CylinderMesh.new()
	cone.top_radius = 0.0
	cone.bottom_radius = 0.35
	cone.height = 1.4
	cone.radial_segments = 8
	var tree_mat := StandardMaterial3D.new()
	tree_mat.vertex_color_use_as_albedo = true   # per-instance color arrives as COLOR
	tree_mat.vertex_color_is_srgb = true
	cone.material = tree_mat

	var mm := MultiMesh.new()
	mm.transform_format = MultiMesh.TRANSFORM_3D
	mm.use_colors = true                 # must be set BEFORE instance_count
	mm.mesh = cone
	mm.instance_count = 2000

	var rng := RandomNumberGenerator.new()
	rng.seed = 42
	var half := TerrainBuilder.SIZE * TerrainBuilder.CELL / 2.0 - 0.5
	var placed := 0
	var attempts := 0
	while placed < mm.instance_count:
		attempts += 1
		var x := rng.randf_range(-half, half)
		var z := rng.randf_range(-half, half)
		var h := TerrainBuilder.height_at(noise, x, z)
		if h < 2.3 or h > 4.0:
			continue                     # trees only on grass
		var s := rng.randf_range(0.6, 1.3)
		var basis := Basis(Vector3.UP, rng.randf() * TAU).scaled(Vector3(s, s, s))
		mm.set_instance_transform(placed, Transform3D(basis, Vector3(x, h + 0.7 * s, z)))
		mm.set_instance_color(placed, Color(0.1, rng.randf_range(0.3, 0.5), 0.12))
		placed += 1
	var trees := MultiMeshInstance3D.new()
	trees.multimesh = mm
	add_child(trees)
	print("trees: ", placed, " (", attempts, " attempts), one MultiMesh, aabb size ",
		mm.get_aabb().size.snappedf(0.1))

	var sun := DirectionalLight3D.new()
	sun.rotation_degrees = Vector3(-35, -40, 0)
	sun.shadow_enabled = true
	add_child(sun)

	var env := Environment.new()
	env.background_mode = Environment.BG_SKY
	env.sky = Sky.new()
	env.sky.sky_material = ProceduralSkyMaterial.new()
	env.tonemap_mode = Environment.TONE_MAPPER_AGX
	var world_env := WorldEnvironment.new()
	world_env.environment = env
	add_child(world_env)

	var cam := Camera3D.new()
	add_child(cam)
	cam.look_at_from_position(Vector3(0, 17, 19), Vector3(0, 0, -1))
```

```ini
; file: render/terrain.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://terrain.gd" id="1"]

[node name="Terrain" type="Node3D"]
script = ExtResource("1")
```

```console
$ (godot --headless --no-header --path render --import; true) >/dev/null 2>&1
$ godot --no-header --path render terrain.tscn -- --shot=07-terrain.png
trees: 2000 (2820 attempts), one MultiMesh, aabb size (32.1, 3.5, 32.1)
saved shots/07-terrain.png (800, 450)
```

![A procedural terrain colored sand, grass and rock, with 2000 instanced cone trees on the grass band](images/07-terrain.png)

Note `vertex_color_is_srgb = true` on both materials. The renderer works in *linear* color space, and by default `StandardMaterial3D` assumes vertex colors are already linear. The colors in the script were picked as ordinary sRGB values (the numbers a color picker shows), so without the flag they are used as if they were linear and the whole picture looks washed out, close to white. Colors in the inspector (`albedo_color`) are converted for you; vertex colors and colors you pass to shaders are not.

Points worth knowing about `MultiMesh`:

- `use_colors` and `use_custom_data` must be set **before** `instance_count`, which allocates the buffer. Changing them later clears the data.
- `visible_instance_count` draws only the first N instances (`-1` = all). It is the cheap way to "spawn" and "despawn" pooled instances without reallocating.
- For speed, write all instances at once with the `buffer` property: a `PackedFloat32Array` with 12 floats per instance for the transform (a 3×4 matrix, row by row), plus 4 for color and 4 for custom data if enabled. One assignment replaces thousands of `set_instance_transform()` calls.
- `custom_aabb` overrides the computed bounds, which you need when a vertex shader moves instances (wind) beyond the original bounds.
- For grass that follows the camera, generate the transforms on the GPU instead, with `GPUParticles3D` and a particle shader ([guide 08](08-shaders-and-vfx.md)).
- `MultiMesh` supports physics interpolation (`physics_interpolation_quality`, `set_buffer_interpolated()`).

## 9. Importing 3D scenes: glTF, Blender, FBX

Artists make models in Blender, Maya or similar, and Godot imports them. The recommended format is **glTF 2.0**, an open standard that stores meshes, materials, textures, skeletons, skins, animations, blend shapes, lights and cameras. It comes in two forms: `.gltf` (JSON plus separate `.bin` buffers and image files) and `.glb` (one binary file). Godot also imports `.blend` (through an installed Blender), `.fbx` (natively, with the ufbx library, since 4.3), `.obj` (static meshes only) and `.dae` (Collada, legacy).

### What import does

When a model file appears in the project, the editor's importer converts it once and caches the result in `.godot/imported/` as a `PackedScene` (`.scn`). Next to the source file it writes a `.import` file with the **import options**; commit that file, not the `.godot` folder ([guide 04](04-resources-data-and-saving.md) explains the import system). When you `load("res://models/crate.glb")` you get a `PackedScene`, which you instance like any scene. The source file itself is not shipped in exports.

An imported scene is **read-only in place**: if you edit it in the editor and save, your changes are lost on the next re-import. You customize it in one of these ways:

1. instance it inside your own scene and add nodes around it (or use *Editable Children*);
2. create an **inherited scene** (*Scene > New Inherited Scene*), which keeps a link to the import and stores your additions;
3. change the **import options** (double-click the file to open the *Advanced Import Settings* dialog: per-node, per-mesh, per-material and per-animation options);
4. write a **post-import script** that edits the scene in code every time it is imported.

### A glTF file made in code

Godot can also *write* glTF with `GLTFDocument`, which is handy for tools, runtime level editors, or (here) for producing a test model without Blender. This builds a small scene and exports it both as `.gltf` and as `.glb`:

```gdscript
# file: importing/make_model.gd
extends SceneTree

func _initialize() -> void:
	var root_node := Node3D.new()
	root_node.name = "Crate"

	var body := MeshInstance3D.new()
	body.name = "Body"
	var box := BoxMesh.new()
	var wood := StandardMaterial3D.new()
	wood.resource_name = "Wood"
	wood.albedo_color = Color(0.6, 0.4, 0.2)
	wood.roughness = 0.8
	box.material = wood
	body.mesh = box
	body.position.y = 0.5
	root_node.add_child(body)
	body.owner = root_node            # only owned nodes are exported

	# Name suffixes are read by Godot's importer: "-col" adds a static collision body.
	var ground := MeshInstance3D.new()
	ground.name = "Ground-col"
	var plane := PlaneMesh.new()
	plane.size = Vector2(4, 4)
	ground.mesh = plane
	root_node.add_child(ground)
	ground.owner = root_node

	var light := OmniLight3D.new()
	light.name = "Lamp"
	light.position = Vector3(1, 2, 1)
	root_node.add_child(light)
	light.owner = root_node

	var doc := GLTFDocument.new()
	var state := GLTFState.new()
	var err := doc.append_from_scene(root_node, state)
	print("append_from_scene: ", error_string(err))
	DirAccess.make_dir_recursive_absolute("res://models")
	print("write .gltf: ", error_string(doc.write_to_filesystem(state, "res://models/crate.gltf")))
	print("write .glb : ", error_string(doc.write_to_filesystem(state, "res://models/crate.glb")))
	print("extensions Godot supports: ", GLTFDocument.get_supported_gltf_extensions().size())
	root_node.free()
	quit()
```

```console
$ cd importing
$ printf 'config_version=5\n\n[application]\nconfig/name="G07 Importing"\n' > project.godot
$ godot --headless --no-header --script make_model.gd
append_from_scene: OK
write .gltf: OK
write .glb : OK
extensions Godot supports: 13
$ ls models
crate.glb
crate.gltf
crate0.bin
$ python3 -c "import json; d=json.load(open('models/crate.gltf')); print([n['name'] for n in d['nodes']]); print(d['materials'][0]); print(d['extensionsUsed'])"
['Crate', 'Body', 'Ground-col', 'Lamp']
{'name': 'Wood', 'pbrMetallicRoughness': {'baseColorFactor': [0.3185468316078186, 0.13286831974983215, 0.03310476243495941, 1.0], 'metallicFactor': 0.0, 'roughnessFactor': 0.800000011920929}}
['GODOT_single_root', 'KHR_lights_punctual']
```

`.gltf` is JSON, so you can read it: nodes, meshes, accessors (typed views into the binary buffer `crate0.bin`), materials in the glTF PBR model (`baseColorFactor`, `metallicFactor`, `roughnessFactor`), and extensions such as `KHR_lights_punctual` for the lamp. Note `baseColorFactor`: the material's color was `Color(0.6, 0.4, 0.2)`, but the file stores `0.3185, 0.1329, 0.0331`. glTF stores colors in **linear** space, and Godot converted the sRGB inspector color for you, the same distinction as the vertex colors in [section 8](#8-multimeshinstance3d-thousands-of-copies).

Now import the project and inspect the result. `--import` runs the editor's import step without opening a window and exits:

```gdscript
# file: importing/inspect.gd
extends SceneTree

func _initialize() -> void:
	for path: String in ["res://models/crate.gltf", "res://models/crate.glb"]:
		var packed: PackedScene = load(path)
		var scene := packed.instantiate()
		print(path, " -> ", packed.get_class(), ", root ", scene.get_class())
		_dump(scene, 1)
		scene.free()
	quit()

func _dump(node: Node, depth: int) -> void:
	var extra := ""
	if node is MeshInstance3D:
		var mesh: Mesh = (node as MeshInstance3D).mesh
		extra = " mesh=%s surfaces=%d material=%s" % [mesh.get_class(), mesh.get_surface_count(),
			mesh.surface_get_material(0).resource_name]
	print("  ".repeat(depth), node.name, " (", node.get_class(), ")", extra)
	for child in node.get_children():
		_dump(child, depth + 1)
```

```console
$ cd importing
$ (godot --headless --no-header --import; true) >/dev/null 2>&1
$ godot --headless --no-header --script inspect.gd
res://models/crate.gltf -> PackedScene, root Node3D
  Crate (Node3D)
    Body (MeshInstance3D) mesh=ArrayMesh surfaces=1 material=Wood
    Ground (MeshInstance3D) mesh=ArrayMesh surfaces=1 material=mesh_1
      StaticBody3D (StaticBody3D)
        CollisionShape3D (CollisionShape3D)
    Lamp (OmniLight3D)
res://models/crate.glb -> PackedScene, root Node3D
  Crate (Node3D)
    Body (MeshInstance3D) mesh=ArrayMesh surfaces=1 material=Wood2
    Ground (MeshInstance3D) mesh=ArrayMesh surfaces=1 material=mesh_1
      StaticBody3D (StaticBody3D)
        CollisionShape3D (CollisionShape3D)
    Lamp (OmniLight3D)
$ grep -E '^(importer|type|path)=' models/crate.glb.import
importer="scene"
type="PackedScene"
path="res://.godot/imported/crate.glb-018e8a5baea955dd581513ae61502257.scn"
```

What happened in the import:

- The glTF root became a `Node3D` named after the file; it gets the type and name you choose with `nodes/root_type` and `nodes/root_name`.
- Meshes became `ArrayMesh` resources with the material imported as a `StandardMaterial3D`.
- The node named `Ground-col` lost its suffix and gained a `StaticBody3D` with a `CollisionShape3D` (a concave trimesh shape built from the mesh). That is the **name suffix** system (`nodes/use_name_suffixes`), designed so artists can mark nodes in Blender without touching Godot.
- The `OmniLight3D` survived the round trip through `KHR_lights_punctual`.

The name suffixes you can use in the 3D package:

| Suffix | Result |
|---|---|
| `-col`, `-convcol` | keep the mesh, add a `StaticBody3D` with a concave (trimesh) / convex collision shape |
| `-colonly`, `-convcolonly` | replace the mesh by a `StaticBody3D` with the shape (invisible) |
| `-rigid` | the mesh becomes a `RigidBody3D` |
| `-noimp` | not imported |
| `-navmesh` | becomes a `NavigationRegion3D` mesh |
| `-occ`, `-occonly` | generate an `OccluderInstance3D` (keep / remove the mesh) |
| `-vehicle`, `-wheel` | `VehicleBody3D` / `VehicleWheel3D` |
| `-loop`, `-cycle` (on animations) | the animation loops |

With `nodes/use_node_type_suffixes` (on by default), a suffix can also be a node type in a Blender object name.

### Import options in the `.import` file

The `[params]` section of a scene `.import` file holds the options shown in the Import dock. The most important ones:

| Option | Default | Meaning |
|---|---|---|
| `nodes/root_type`, `nodes/root_name` | `""` | type and name of the root node (e.g. `CharacterBody3D`) |
| `nodes/root_scale`, `nodes/apply_root_scale` | `1.0`, `true` | scale the whole scene (centimeter models: `0.01`) |
| `nodes/import_as_skeleton_bones` | `false` | treat all nodes as bones (for some animation exports) |
| `meshes/ensure_tangents` | `true` | generate tangents if missing (normal maps need them) |
| `meshes/generate_lods` | `true` | build automatic mesh LODs ([section 20](#21-lod-visibility-ranges-and-occlusion-culling)) |
| `meshes/create_shadow_meshes` | `true` | position-only copy of the mesh for faster shadow passes |
| `meshes/light_baking` | `1` (static) | GI mode: 0 disabled, 1 static (`LightmapGI`/`VoxelGI`), 2 static with lightmap UV2 generation, 3 dynamic |
| `meshes/lightmap_texel_size` | `0.2` | lightmap resolution when UV2 is generated |
| `meshes/force_disable_compression` | `false` | vertex compression (on since 4.2) halves memory; disable for huge, precise meshes |
| `skins/use_named_skins` | `true` | share skins by name between meshes |
| `animation/import`, `animation/fps` | `true`, `30` | import animations, bake rate |
| `animation/import_rest_as_RESET` | `false` | create a `RESET` animation from the rest pose |
| `import_script/path` | `""` | post-import script |
| `materials/extract`, `materials/extract_path` | `0` | save materials as separate `.tres` files you can edit |
| `mesh_library/create_categories_from_hierarchy` | `false` | **new in 4.8**: when importing as a `MeshLibrary`, make item categories from the node hierarchy |
| `_subresources` | `{}` | per-node/mesh/material/animation options set in the Advanced Import Settings dialog |

Change an option by editing the file (or the Import dock, then *Reimport*). The editor reimports when the `.import` file changes; from the command line, `--import` does it.

### Post-import scripts

A post-import script extends `EditorScenePostImport` and gets the whole imported scene in `_post_import()`. Whatever it returns is what is saved. Use it to add scripts, set up collision layers, rename nodes, replace materials, attach LOD settings: anything you want to survive every re-import.

```gdscript
# file: importing/post_import.gd
@tool
extends EditorScenePostImport

func _post_import(scene: Node) -> Object:
	print("post-import of ", get_source_file())
	_walk(scene)
	scene.set_meta("imported_by", "post_import.gd")
	return scene     # return the scene, or null to abort the import

func _walk(node: Node) -> void:
	if node is MeshInstance3D:
		var mi := node as MeshInstance3D
		mi.cast_shadow = GeometryInstance3D.SHADOW_CASTING_SETTING_OFF if mi.name == "Ground" \
			else GeometryInstance3D.SHADOW_CASTING_SETTING_ON
		print("  ", mi.name, ": cast_shadow=", mi.cast_shadow)
	if node is StaticBody3D:
		(node as StaticBody3D).collision_layer = 2
		print("  ", node.name, ": collision_layer=2")
	for child in node.get_children():
		_walk(child)
```

```gdscript
# file: importing/check_post.gd
extends SceneTree

func _initialize() -> void:
	var scene: Node = (load("res://models/crate.glb") as PackedScene).instantiate()
	print("meta: ", scene.get_meta("imported_by", "none"))
	print("ground body layer: ", (scene.find_child("*StaticBody3D*", true, false) as StaticBody3D).collision_layer)
	scene.free()
	quit()
```

Point the `.glb` at the script with `sed` (what the Import dock does when you pick a script) and re-import:

```console
$ cd importing
$ sed -i 's|^import_script/path=.*|import_script/path="res://post_import.gd"|' models/crate.glb.import
$ (godot --headless --no-header --import; true) 2>&1 | grep -E '^ *(post-import|Body|Ground|StaticBody)'
post-import of res://models/crate.glb
  Body: cast_shadow=1
  Ground: cast_shadow=0
  StaticBody3D: collision_layer=2
$ godot --headless --no-header --script check_post.gd
meta: post_import.gd
ground body layer: 2
```

For a reusable, project-wide hook that runs on every imported scene, use an `EditorScenePostImportPlugin` registered by an editor plugin ([guide 13](13-csharp-gdextension-and-editor-plugins.md)); it can also add its own import options.

### Blender files

Godot imports `.blend` files directly if Blender is installed: set *Editor Settings > FileSystem > Import > Blender > Blender Path* (`filesystem/import/blender/blender_path`) to the Blender executable. The editor starts Blender in the background (it stays alive as an RPC server for `rpc_server_uptime` seconds to speed up the next import), asks it to export glTF, and imports that glTF. So a `.blend` file gets every glTF option plus Blender-specific ones (which objects, apply modifiers, export cameras and lights, and so on). The project setting `filesystem/import/blender/enabled` (default `true`) turns the importer off, for example on machines without Blender. Blender is not installed on the machine used for this guide, so this was not run.

Practical rules for Blender → Godot, whichever path you use:

- Apply scale and rotation in Blender (*Object > Apply > All Transforms*), otherwise the root has odd scales.
- Blender is Z-up; the glTF exporter converts to Y-up ("+Y Up" option). Characters should face Blender's `-Y`, which becomes glTF's `+Z` (`MODEL_FRONT`).
- Name collision proxies with the suffixes above.
- One material per surface; keep the number of materials (draw calls) low.
- Exporting `.glb` from Blender yourself and importing that (instead of `.blend`) is the more robust choice for teams: no Blender needed on every machine, and CI builds work.

### FBX and OBJ

Since 4.3 Godot imports FBX natively with ufbx (no FBX2glTF needed). The old FBX2glTF converter can still be used (`filesystem/import/fbx2gltf/enabled` and the `filesystem/import/fbx/fbx2gltf_path` editor setting). `.obj` files import as a single `Mesh` resource by default (not a scene), which is handy for simple props; `.obj` has no skeletons or animations.

### Loading glTF at runtime

Imported files are converted in the editor. To load a glTF the player provides (mods, user-generated content), parse it at runtime with `GLTFDocument.append_from_file()` (or `append_from_buffer()`) and `generate_scene()`:

```gdscript
# file: importing/runtime_load.gd
extends SceneTree

func _initialize() -> void:
	# Copy the model out of res:// to simulate a user-provided file.
	DirAccess.copy_absolute(ProjectSettings.globalize_path("res://models/crate.glb"),
		ProjectSettings.globalize_path("user://mod_crate.glb"))
	var doc := GLTFDocument.new()
	var state := GLTFState.new()
	var err := doc.append_from_file("user://mod_crate.glb", state)
	print("parse: ", error_string(err), "  meshes: ", state.get_meshes().size(),
		"  materials: ", state.get_materials().size(), "  nodes: ", state.get_nodes().size())
	var scene := doc.generate_scene(state)
	print("generated: ", scene.name, " with ", scene.get_child_count(), " children: ",
		scene.get_children().map(func(n: Node) -> String: return n.name))
	scene.free()
	quit()
```

```console
$ cd importing
$ godot --headless --no-header --script runtime_load.gd
parse: OK  meshes: 2  materials: 1  nodes: 4
generated: Crate with 3 children: ["Body", "Ground-col", "Lamp"]
```

The runtime path does not apply import-time processing: the `Ground-col` node keeps its name and gets no collision body, no LODs are generated, and no post-import script runs. If you need those at runtime, do them yourself after `generate_scene()`.

## 10. Materials: StandardMaterial3D and ORMMaterial3D

A **material** tells the renderer how a surface reacts to light. Godot's built-in material, **`StandardMaterial3D`**, is a physically based (PBR) material: you describe what the surface *is* (its base color, how metallic, how rough) and the lighting model computes how it looks under any light. Under the hood, every combination of enabled features generates a shader; the class is a convenient front end for writing that shader yourself, which [guide 08](08-shaders-and-vfx.md) covers (*Convert to ShaderMaterial* in the inspector's resource menu shows the generated code).

`StandardMaterial3D` and `ORMMaterial3D` both inherit from `BaseMaterial3D` and have the same properties. The only difference is textures: `ORMMaterial3D` reads ambient **O**cclusion, **R**oughness and **M**etallic from the red, green and blue channels of one texture (`orm_texture`), the convention used by glTF and most texture tools. One texture instead of three saves memory and sampling.

### The property groups

The inspector groups the properties; this table follows its order.

| Group | Key properties | What it does |
|---|---|---|
| Transparency | `transparency`, `alpha_scissor_threshold`, `blend_mode`, `cull_mode`, `depth_draw_mode`, `no_depth_test`, `depth_test` | how alpha is handled; which faces are drawn ([below](#transparency-modes-and-their-cost)) |
| Shading | `shading_mode` (unshaded, per-pixel, per-vertex), `diffuse_mode` (Burley, Lambert, Lambert wrap, toon), `specular_mode` (Schlick-GGX, toon, disabled), `disable_ambient_light`, `disable_fog`, `disable_specular_occlusion` | the lighting model |
| Vertex Color | `vertex_color_use_as_albedo`, `vertex_color_is_srgb` | multiply albedo by the mesh's vertex colors |
| Albedo | `albedo_color`, `albedo_texture`, `albedo_texture_force_srgb`, `albedo_texture_msdf` | base color: what color the surface reflects diffusely |
| ORM / Metallic / Roughness | `metallic` (0 dielectric, 1 metal), `metallic_specular` (0.5 = 4% reflectance, right for most non-metals), `roughness` (0 mirror, 1 matte), textures and channels | the two numbers of PBR |
| Emission | `emission_enabled`, `emission`, `emission_energy_multiplier`, `emission_operator`, `emission_texture` | light the surface gives off (it does not light other objects, except through GI and glow) |
| Normal Map | `normal_enabled`, `normal_texture`, `normal_scale` | fake surface detail by bending normals (needs tangents) |
| Bent Normal Map | `bent_normal_enabled`, `bent_normal_texture` | better ambient occlusion and specular occlusion from baked bent normals (added in 4.5) |
| Rim | `rim_enabled`, `rim`, `rim_tint` | velvet-like light at grazing angles |
| Clearcoat | `clearcoat_enabled`, `clearcoat`, `clearcoat_roughness` | a second, glossy layer (car paint, varnish) |
| Anisotropy | `anisotropy_enabled`, `anisotropy`, `anisotropy_flowmap` | stretched highlights (brushed metal, hair) |
| Ambient Occlusion | `ao_enabled`, `ao_texture`, `ao_light_affect`, `ao_on_uv2` | baked occlusion texture |
| Height | `heightmap_enabled`, `heightmap_scale`, `heightmap_deep_parallax` | parallax mapping: fake depth from a height texture |
| Subsurface Scattering | `subsurf_scatter_*` (Forward+) | light that enters and spreads (skin, wax, leaves) |
| Back Lighting | `backlight_enabled`, `backlight` | light passing through thin objects |
| Refraction | `refraction_enabled`, `refraction_scale` | distorts what is behind (reads the screen) |
| Detail | `detail_enabled`, `detail_mask`, `detail_albedo`, `detail_normal`, `detail_blend_mode`, `detail_uv_layer` | a second texture layer blended over the first |
| UV1 / UV2 | `uv1_scale`, `uv1_offset`, `uv1_triplanar`, `uv1_world_triplanar`, `uv1_triplanar_sharpness` | texture tiling; *triplanar* projects textures along the three axes, so meshes without good UVs (terrain, CSG) can be textured |
| Sampling | `texture_filter`, `texture_repeat` | nearest (pixel art) or linear, with or without mipmaps and anisotropy |
| Shadows | `disable_receive_shadows`, `shadow_to_opacity` | `shadow_to_opacity` makes a surface show *only* shadows (AR, shadow catchers) |
| Billboard | `billboard_mode` (disabled, enabled, Y-fixed, particles), `billboard_keep_scale` | turn the mesh to face the camera |
| Particles Anim | `particles_anim_enabled` (**new in 4.8**), `particles_anim_h_frames`, `particles_anim_v_frames`, `particles_anim_loop` | sprite-sheet animation driven by particles ([below](#new-in-48-particles_anim_enabled)) |
| Grow | `grow`, `grow_amount` | push vertices out along normals (outlines with a second pass) |
| Transform | `fixed_size`, `use_point_size`, `point_size`, `use_z_clip_scale`, `z_clip_scale`, `use_fov_override`, `fov_override` | constant screen size; first-person weapons that must not clip into walls and keep their own field of view (z-clip scale and FOV override added in 4.5) |
| Proximity Fade | `proximity_fade_enabled`, `proximity_fade_distance` | fade where the surface gets close to opaque geometry behind it (soft particles, water edges) |
| Distance Fade | `distance_fade_mode` (pixel alpha, pixel dither, object dither), `distance_fade_min_distance`, `distance_fade_max_distance` | fade with distance from the camera |
| Stencil | `stencil_mode` (outline, X-ray, custom), `stencil_color`, `stencil_outline_thickness`, `stencil_flags`, `stencil_compare`, `stencil_reference` | stencil-buffer effects (added in 4.5): outlines, see-through-walls highlights |

Here are the core PBR parameters and some of the special groups side by side. The scene is built in code: 18 spheres, one material each.

```gdscript
# file: render/materials.gd
extends Node3D

func _ready() -> void:
	var sphere := SphereMesh.new()
	sphere.radius = 0.4
	sphere.height = 0.8
	var rows: Array[String] = ["roughness 0 -> 1 (metallic 0)", "roughness 0 -> 1 (metallic 1)", "special groups"]
	for row in 3:
		for col in 6:
			var mat := StandardMaterial3D.new()
			mat.albedo_color = Color(0.8, 0.25, 0.2) if row == 0 else Color(0.95, 0.75, 0.4)
			mat.roughness = col / 5.0
			mat.metallic = 1.0 if row == 1 else 0.0
			if row == 2:
				_special(mat, col)
			var mi := MeshInstance3D.new()
			mi.mesh = sphere
			mi.material_override = mat
			mi.position = Vector3((col - 2.5) * 0.95, 1.05 - row * 1.15, 0)
			add_child(mi)
		var label := Label3D.new()
		label.text = rows[row]
		label.font_size = 40
		label.outline_size = 8
		label.pixel_size = 0.004
		label.position = Vector3(0, 1.57 - row * 1.15, 0)
		add_child(label)

	# A backdrop to see transparency and refraction against.
	var wall := MeshInstance3D.new()
	var wall_mesh := PlaneMesh.new()
	wall_mesh.size = Vector2(12, 6)
	wall_mesh.orientation = PlaneMesh.FACE_Z
	wall.mesh = wall_mesh
	var stripes := StandardMaterial3D.new()
	stripes.albedo_texture = _stripes()
	stripes.uv1_scale = Vector3(6, 3, 1)
	wall.material_override = stripes
	wall.position.z = -1.2
	add_child(wall)

	var sun := DirectionalLight3D.new()
	sun.rotation_degrees = Vector3(-30, -30, 0)
	add_child(sun)
	var env := Environment.new()
	env.background_mode = Environment.BG_SKY
	env.sky = Sky.new()
	env.sky.sky_material = ProceduralSkyMaterial.new()
	env.tonemap_mode = Environment.TONE_MAPPER_AGX
	env.glow_enabled = true
	var world_env := WorldEnvironment.new()
	world_env.environment = env
	add_child(world_env)
	var cam := Camera3D.new()
	cam.position = Vector3(0, 0.2, 3.9)
	add_child(cam)

func _special(mat: StandardMaterial3D, col: int) -> void:
	mat.roughness = 0.5
	match col:
		0:  # emission: bright enough to trigger glow
			mat.albedo_color = Color.BLACK
			mat.emission_enabled = true
			mat.emission = Color(1.0, 0.6, 0.1)
			mat.emission_energy_multiplier = 4.0
		1:  # alpha blending
			mat.transparency = BaseMaterial3D.TRANSPARENCY_ALPHA
			mat.albedo_color = Color(0.2, 0.6, 1.0, 0.35)
		2:  # refraction (reads the screen behind the object)
			mat.transparency = BaseMaterial3D.TRANSPARENCY_ALPHA
			mat.albedo_color = Color(1, 1, 1, 0.1)
			mat.roughness = 0.05
			mat.refraction_enabled = true
			mat.refraction_scale = 0.15
		3:  # rim + clearcoat
			mat.albedo_color = Color(0.1, 0.1, 0.4)
			mat.rim_enabled = true
			mat.rim = 1.0
			mat.clearcoat_enabled = true
			mat.clearcoat_roughness = 0.1
		4:  # toon shading
			mat.albedo_color = Color(0.3, 0.8, 0.4)
			mat.diffuse_mode = BaseMaterial3D.DIFFUSE_TOON
			mat.specular_mode = BaseMaterial3D.SPECULAR_TOON
		5:  # unshaded: ignores all lights
			mat.albedo_color = Color(0.9, 0.3, 0.8)
			mat.shading_mode = BaseMaterial3D.SHADING_MODE_UNSHADED

func _stripes() -> ImageTexture:
	var img := Image.create(16, 16, true, Image.FORMAT_RGB8)
	img.fill(Color(0.9, 0.9, 0.9))
	img.fill_rect(Rect2i(0, 0, 8, 16), Color(0.15, 0.15, 0.15))
	img.generate_mipmaps()
	return ImageTexture.create_from_image(img)
```

```ini
; file: render/materials.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://materials.gd" id="1"]

[node name="Materials" type="Node3D"]
script = ExtResource("1")
```

```console
$ godot --no-header --path render materials.tscn -- --shot=07-materials.png
saved shots/07-materials.png (800, 450)
```

![Three rows of spheres: dielectric and metallic roughness ramps, then emission, alpha, refraction, rim and clearcoat, toon and unshaded](images/07-materials.png)

How to read it:

- **Roughness** spreads the reflection of the sky. At 0 the dielectric (non-metal) sphere shows a sharp mirror image of the sky *on top of* its red color; at 1 it is matte.
- **Metallic** spheres have no diffuse color at all: a metal's color is the color of its *reflections*. A fully metallic, perfectly smooth sphere is a tinted mirror. Real materials are either metal (1) or not (0); values in between are for blends such as dusty metal.
- The **emissive** sphere glows: emission plus `glow_enabled` in the environment. Emission alone only makes the surface bright.
- The **alpha** sphere is see-through, and the **refraction** sphere bends the stripes behind it.
- **Rim** adds a light edge at grazing angles; **toon** quantizes light into hard bands; **unshaded** ignores lights entirely.

### Transparency modes and their cost

Transparency is the most expensive thing a material can do, and the most common source of rendering bugs. The modes:

| `transparency` | How it works | Cost and limits | Use it for |
|---|---|---|---|
| `TRANSPARENCY_DISABLED` | opaque | cheapest; drawn front to back, early depth test rejects hidden pixels | everything you can |
| `TRANSPARENCY_ALPHA_SCISSOR` | pixels with alpha below `alpha_scissor_threshold` are discarded; the rest are opaque | still in the opaque pass: sorted correctly, casts proper shadows; hard, aliased edges (smooth them with `alpha_antialiasing_mode` alpha-to-coverage and MSAA) | foliage, fences, hair cards |
| `TRANSPARENCY_ALPHA_HASH` | discards pixels with a dithered pattern proportional to alpha | opaque pass, no sorting problems; noisy, best with TAA/FSR2 | hair, fading objects |
| `TRANSPARENCY_ALPHA` | real blending in the transparent pass | sorted **per object** back to front, does not write depth, so overlapping parts of one mesh can draw in the wrong order; not seen by screen-space effects (SSAO, SSR, SSIL) and not in the depth prepass; every layer is shaded again (overdraw) | glass, water, effects |
| `TRANSPARENCY_ALPHA_DEPTH_PRE_PASS` | draws depth of the opaque-enough parts first, then blends | fixes self-sorting of complex meshes; one more pass | transparent characters, complex glass |

The transparent pass is sorted by the distance of each object's center (or AABB center, `sorting_use_aabb_center`) to the camera. When two transparent objects are drawn in the wrong order, fix it with `VisualInstance3D.sorting_offset` (a distance bias) or `Material.render_priority` (a strict order: higher draws later, on top). Other things that make a material go through the transparent pass even without alpha: `refraction_enabled`, `proximity_fade_enabled`, `distance_fade_mode` pixel alpha, and `blend_mode` other than mix.

### Which material wins: overrides and overlays

A mesh surface can get its material from four places. The first one that is set wins:

1. `GeometryInstance3D.material_override`: replaces the material of **all** surfaces of this instance;
2. `MeshInstance3D.surface_material_override/N`: replaces surface N for this instance;
3. the material stored in the mesh resource for surface N (`mesh.surface_set_material()`, or `PrimitiveMesh.material`);
4. none: the default gray material.

Two more layers draw *on top*: `GeometryInstance3D.material_overlay` renders every surface again with a second material (a hit flash, a selection highlight), and `Material.next_pass` chains another pass after a specific material (an outline drawn with `grow` and front-face culling).

```gdscript
# file: math/material_priority.gd
extends SceneTree

func named(n: String, color: Color) -> StandardMaterial3D:
	var m := StandardMaterial3D.new()
	m.resource_name = n
	m.albedo_color = color
	return m

func _initialize() -> void:
	var box := BoxMesh.new()
	box.material = named("mesh_material", Color.RED)
	var mi := MeshInstance3D.new()
	mi.mesh = box
	print("1. ", mi.get_active_material(0).resource_name)
	mi.set_surface_override_material(0, named("surface_override", Color.GREEN))
	print("2. ", mi.get_active_material(0).resource_name)
	mi.material_override = named("material_override", Color.BLUE)
	print("3. ", mi.get_active_material(0).resource_name)

	# Resources are shared: two instances with the same material change together.
	var shared := named("shared", Color.WHITE)
	var a := MeshInstance3D.new()
	var b := MeshInstance3D.new()
	a.material_override = shared
	b.material_override = shared
	(a.material_override as StandardMaterial3D).albedo_color = Color.YELLOW
	print("b's color changed too: ", (b.material_override as StandardMaterial3D).albedo_color == Color.YELLOW)
	# Give one instance its own copy:
	a.material_override = shared.duplicate()
	(a.material_override as StandardMaterial3D).albedo_color = Color.BLACK
	print("after duplicate(), b is still yellow: ", (b.material_override as StandardMaterial3D).albedo_color == Color.YELLOW)

	# Overlay and next_pass are extra passes, not replacements.
	var flash := named("hit_flash", Color(1, 1, 1, 0.5))
	flash.transparency = BaseMaterial3D.TRANSPARENCY_ALPHA
	mi.material_overlay = flash
	var outline := named("outline", Color.BLACK)
	outline.cull_mode = BaseMaterial3D.CULL_FRONT
	outline.grow = true
	outline.grow_amount = 0.02
	(mi.material_override as Material).next_pass = outline
	print("active is still: ", mi.get_active_material(0).resource_name,
		", next_pass: ", mi.get_active_material(0).next_pass.resource_name,
		", overlay: ", mi.material_overlay.resource_name)
	for n: Node in [mi, a, b]:
		n.queue_free()
	quit()
```

```console
$ cd math
$ godot --headless --no-header --script material_priority.gd
1. mesh_material
2. surface_override
3. material_override
b's color changed too: true
after duplicate(), b is still yellow: true
active is still: material_override, next_pass: outline, overlay: hit_flash
```

Sharing is a feature: one material used by 500 meshes is one shader and one set of uniforms, which the renderer batches well. It becomes a bug when you change a property to affect *one* object (a damage tint) and all of them change. Options: `duplicate()` the material for that instance (costs a new material, may break batching), set `resource_local_to_scene = true` on it so every instance of a scene gets a copy, or keep one material and pass per-instance data with **instance uniforms** in a shader ([guide 08](08-shaders-and-vfx.md)), or per-instance colors with `MultiMesh`.

### Textures, color spaces and filtering

Albedo and emission textures hold **sRGB** colors and are converted to linear when sampled. Normal, roughness, metallic, ORM and height textures hold **data** and must not be converted. The importer guesses which is which the first time a texture is used in a 3D material (that is what *Detect 3D* means in the texture import options) and, for normal maps, switches the compression to a normal-map friendly mode. Two practical consequences:

- Normal maps must be in the OpenGL convention (Y+, "green up"). Maps made for DirectX (Y−) look lit from the wrong side; invert the green channel, or enable *Normal Map Invert Y* in the import options.
- Pixel-art 3D needs `texture_filter = TEXTURE_FILTER_NEAREST_WITH_MIPMAPS` on the material (or the project default `rendering/textures/default_filters/texture_min_filter`), otherwise textures are blurred.

### New in 4.8: `particles_anim_enabled`

Particle systems often use a *sprite sheet*: one texture with several frames, and each particle shows one frame (a flipbook explosion, smoke puffs). `BaseMaterial3D` has always had `particles_anim_h_frames`, `particles_anim_v_frames` and `particles_anim_loop` for that, and the particle process material picks the frame (`anim_speed_*`, `anim_offset_*`). Until 4.7 the frame selection only worked together with `billboard_mode = BILLBOARD_PARTICLES`, and the inspector hid the frame properties otherwise.

4.8 adds a separate switch, **`particles_anim_enabled`** (also `FEATURE_PARTICLES_ANIMATION` for `set_feature()`), so a particle mesh that is *not* a camera-facing billboard (a quad that lies on the ground, a Y-fixed billboard, a mesh particle) can show sprite-sheet frames too. This test draws one particle with a three-frame sheet (red, green, blue) and asks for the last frame, with and without the flag and with and without particle billboarding, then reads the pixel in the middle of the screen:

```gdscript
# file: render/particles_anim.gd
extends Node3D

func _ready() -> void:
	var args := OS.get_cmdline_user_args()
	var anim_enabled := "--anim" in args
	var billboard := "--billboard" in args

	# A 3x1 sprite sheet: frame 0 red, frame 1 green, frame 2 blue.
	var img := Image.create(96, 32, false, Image.FORMAT_RGBA8)
	img.fill_rect(Rect2i(0, 0, 32, 32), Color.RED)
	img.fill_rect(Rect2i(32, 0, 32, 32), Color.GREEN)
	img.fill_rect(Rect2i(64, 0, 32, 32), Color.BLUE)

	var mat := StandardMaterial3D.new()
	mat.shading_mode = BaseMaterial3D.SHADING_MODE_UNSHADED
	mat.albedo_texture = ImageTexture.create_from_image(img)
	mat.billboard_mode = BaseMaterial3D.BILLBOARD_PARTICLES if billboard else BaseMaterial3D.BILLBOARD_DISABLED
	mat.particles_anim_h_frames = 3
	mat.particles_anim_v_frames = 1
	mat.particles_anim_enabled = anim_enabled
	var quad := QuadMesh.new()
	quad.material = mat

	var process := ParticleProcessMaterial.new()
	process.gravity = Vector3.ZERO
	process.anim_offset_min = 0.9      # 0..1 over the frames: 0.9 is the last frame
	process.anim_offset_max = 0.9
	var particles := GPUParticles3D.new()
	particles.amount = 1
	particles.lifetime = 100.0
	particles.process_material = process
	particles.draw_pass_1 = quad
	add_child(particles)

	var cam := Camera3D.new()
	cam.position = Vector3(0, 0, 1.5)
	add_child(cam)

	for i in 20:
		await get_tree().process_frame
	await RenderingServer.frame_post_draw
	var c := get_viewport().get_texture().get_image().get_pixelv(get_viewport().get_visible_rect().size / 2)
	var names: Array[String] = ["red", "green", "blue"]
	var channels: Array[float] = [c.r, c.g, c.b]
	print("billboard=%-5s particles_anim_enabled=%-5s -> %s" % [billboard, anim_enabled,
		names[channels.find(channels.max())]])
	get_tree().quit()
```

```ini
; file: render/particles_anim.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://particles_anim.gd" id="1"]

[node name="ParticlesAnim" type="Node3D"]
script = ExtResource("1")
```

```console
$ godot --no-header --path render particles_anim.tscn
billboard=false particles_anim_enabled=false -> green
$ godot --no-header --path render particles_anim.tscn -- --anim
billboard=false particles_anim_enabled=true  -> blue
$ godot --no-header --path render particles_anim.tscn -- --billboard
billboard=true  particles_anim_enabled=false -> blue
```

Without billboarding and without the flag, the quad shows the whole sheet, so the center pixel is the middle (green) frame. With the flag, the particle shows its frame (blue). With `BILLBOARD_PARTICLES`, frame selection works as before even when the flag is off, so materials made with 4.7 keep working; the flag is what you need for everything else.

## 11. Cameras

A **`Camera3D`** defines the point of view of the viewport it belongs to. Each `Viewport` (the main window, or a `SubViewport` for split screen, minimaps, render-to-texture) shows exactly one *current* camera: the first camera added becomes current, `make_current()` (or `current = true`) switches. A camera without a viewport ancestor shows nothing.

The three projections:

| `projection` | Defined by | Use |
|---|---|---|
| `PROJECTION_PERSPECTIVE` | `fov` (vertical by default, see `keep_aspect`), `near`, `far` | almost every 3D game |
| `PROJECTION_ORTHOGONAL` | `size` (height of the view in meters), `near`, `far` | isometric and strategy games, CAD views, 2.5D; no perspective shrinking |
| `PROJECTION_FRUSTUM` | `size`, `frustum_offset`, `near`, `far` | an off-center (sheared) frustum: portals, mirrors, head-tracked displays, tiled multi-monitor setups |

Other properties: `keep_aspect` (`KEEP_HEIGHT` keeps the vertical FOV when the window gets wider, the default; `KEEP_WIDTH` keeps the horizontal one, better for portrait phones), `h_offset`/`v_offset` (shift the image without moving the camera, for screen shake), `cull_mask` (which `layers` of `VisualInstance3D` this camera renders: hide the player's own body from the first-person camera but not from a mirror), and per-camera overrides `environment`, `attributes` and `compositor`.

`near` and `far` matter more than they seem: depth precision is spread between them, so a tiny `near` (0.001) with a huge `far` causes *z-fighting* (surfaces flicker through each other). Godot 4.3+ uses a reversed-Z depth buffer, which makes this much better than it was, but keep `near` as large as the game allows (0.05 is the default).

### From screen to world and back

The camera turns 3D points into screen pixels, and screen pixels into rays. Those helpers are what mouse picking, nameplates over heads and placing objects on the ground are built from:

```gdscript
# file: math/camera_math.gd
extends SceneTree

func _initialize() -> void:
	await process_frame
	# A SubViewport gives us a known size (800x450) independent of the window.
	var vp := SubViewport.new()
	vp.size = Vector2i(800, 450)
	root.add_child(vp)
	var cam := Camera3D.new()
	vp.add_child(cam)
	cam.look_at_from_position(Vector3(0, 2, 10), Vector3.ZERO)    # about 11° down

	# Mouse picking: the ray under the screen center hits the ground plane where?
	var mouse := Vector2(400, 225)
	var origin := cam.project_ray_origin(mouse)
	var dir := cam.project_ray_normal(mouse)
	var ground := Plane(Vector3.UP, 0.0)
	print("ray origin ", origin.snappedf(0.01), " dir ", dir.snappedf(0.001))
	print("center of screen hits the ground at ", ground.intersects_ray(origin, dir).snappedf(0.01))
	var corner_hit: Variant = ground.intersects_ray(cam.project_ray_origin(Vector2(0, 0)), cam.project_ray_normal(Vector2(0, 0)))
	print("top-left corner hits ", corner_hit, "  (null: the ray never reaches the ground)")

	# World -> screen: where to draw a nameplate for an enemy at (2, 1, 0)?
	var enemy := Vector3(2, 1, 0)
	print("enemy on screen at ", cam.unproject_position(enemy).round(), "  behind? ", cam.is_position_behind(enemy))
	print("is a point behind the camera 'on screen'? ", cam.unproject_position(Vector3(0, 20, 20)).round(),
		" behind: ", cam.is_position_behind(Vector3(0, 20, 20)))
	print("in frustum: ", cam.is_position_in_frustum(enemy), " / far away: ", cam.is_position_in_frustum(Vector3(0, 0, -5000)))

	# Screen + depth -> world: place something 5 m in front of the cursor.
	print("5 m under the cursor: ", cam.project_position(mouse, 5.0).snappedf(0.01))

	# Orthogonal: all rays are parallel, the origin moves instead.
	cam.set_orthogonal(20.0, 0.05, 100.0)
	print("ortho: origins ", cam.project_ray_origin(Vector2(0, 225)).snappedf(0.01), " and ",
		cam.project_ray_origin(Vector2(800, 225)).snappedf(0.01), ", same normal: ",
		cam.project_ray_normal(Vector2(0, 225)).is_equal_approx(cam.project_ray_normal(Vector2(800, 225))))

	# The frustum is six planes, handy for custom culling.
	cam.set_perspective(75.0, 0.05, 100.0)
	print("frustum planes: ", cam.get_frustum().size())
	quit()
```

```console
$ cd math
$ godot --headless --no-header --script camera_math.gd
ray origin (0.0, 2.0, 10.0) dir (0.0, -0.196, -0.981)
center of screen hits the ground at (0.0, 0.0, 0.0)
top-left corner hits <null>  (null: the ray never reaches the ground)
enemy on screen at (459.0, 196.0)  behind? false
is a point behind the camera 'on screen'? (400.0, 570.0) behind: true
in frustum: true / far away: false
5 m under the cursor: (0.0, 1.02, 5.1)
ortho: origins (-17.78, 1.99, 9.95) and (17.78, 1.99, 9.95), same normal: true
frustum planes: 6
```

`unproject_position()` returns a position even for points **behind** the camera (mirrored through the center), so always test `is_position_behind()` before drawing a 2D marker. For real mouse picking against physics bodies, cast the same ray into the physics world (`PhysicsRayQueryParameters3D.create(origin, origin + dir * 1000)`, see [guide 06](06-physics.md)).

## 12. Lights and shadows

Godot has three light nodes, all inheriting `Light3D`:

| Node | Emits | Key properties | Shadow technique |
|---|---|---|---|
| `DirectionalLight3D` | parallel rays from infinitely far away (sun, moon); position does not matter, only rotation, light travels along its `-Z` | `light_angular_distance` (sun size, softens shadows), `sky_mode` | cascaded shadow maps (PSSM), 1, 2 or 4 splits |
| `OmniLight3D` | in all directions from a point (bulb, torch) | `omni_range`, `omni_attenuation` | cube map or dual paraboloid (`omni_shadow_mode`) in the shadow atlas |
| `SpotLight3D` | a cone along `-Z` (flashlight, street lamp) | `spot_range`, `spot_angle` (half-angle, degrees), `spot_attenuation`, `spot_angle_attenuation` | one perspective map in the shadow atlas |

Common `Light3D` properties: `light_color`, `light_energy` (multiplier), `light_indirect_energy` (how much it contributes to baked/real-time GI), `light_volumetric_fog_energy`, `light_specular` (strength of highlights; 0.5 by default for omni and spot), `light_size` (physical size: larger lights give softer shadows that harden near the caster, PCSS), `light_negative` (subtracts light), `light_projector` (a texture projected like a slide, omni and spot only), `light_cull_mask` (which layers it lights), `shadow_caster_mask` (which layers cast its shadows, since 4.4), `light_bake_mode` (disabled, static, dynamic: how GI treats it), and `distance_fade_*` (turn far lights off smoothly, a big win in scenes with many lights).

With `rendering/lights_and_shadows/use_physical_light_units` enabled, lights also get `light_intensity_lumens` (omni, spot) or `light_intensity_lux` (directional) and `light_temperature` in Kelvin, and cameras use physical exposure ([section 14](#14-camera-attributes-exposure-and-depth-of-field)). It is all-or-nothing for a project and mostly useful when matching real-world photometric data.

### How shadows work, and why they need tuning

A **shadow map** is a depth image rendered from the light's point of view. When shading a pixel, the renderer projects it into the light's view and compares depths: if something closer to the light covers it, it is in shadow. Two artifacts follow from that comparison, and two parameters fight them:

- **Shadow acne**: the surface shadows *itself* in stripes, because the map has limited resolution and precision. `shadow_bias` pushes the comparison away from the light; `shadow_normal_bias` pushes the sample point out along the surface normal (scaled by the shadow map texel size, so it adapts to resolution). Godot's defaults are good for most scenes.
- **Peter panning**: with too much bias the shadow detaches from the object, which seems to float. Thin objects (a sheet of paper, a coin on a table) suffer first.

`shadow_blur` softens the filter, `shadow_opacity` makes shadows lighter than black (fake ambient), and the project settings `soft_shadow_filter_quality` and the atlas sizes trade quality for speed.

### Directional shadow cascades

A single shadow map covering a whole landscape would give each pixel of the map several meters of ground. **Cascaded shadow maps** split the view frustum by distance into up to four slices, each with its own map: the slice near the camera covers a small area in high detail, the far ones cover large areas coarsely. The `DirectionalLight3D` properties:

| Property | Default | Meaning |
|---|---|---|
| `directional_shadow_mode` | `SHADOW_PARALLEL_4_SPLITS` | `SHADOW_ORTHOGONAL` (one map), 2 splits, 4 splits |
| `directional_shadow_max_distance` | `100.0` | shadows stop at this distance: lower it for sharper shadows |
| `directional_shadow_split_1/2/3` | `0.1`, `0.2`, `0.5` | where each cascade ends, as a fraction of max distance |
| `directional_shadow_blend_splits` | `false` | blend between cascades to hide the seams (costs a bit) |
| `directional_shadow_fade_start` | `0.8` | shadows fade out from this fraction of max distance |
| `directional_shadow_pancake_size` | `20.0` | depth range trick for casters behind the camera; lower it if you see artifacts with long shadows, set 0 to disable |

The single most effective setting for sharper shadows is `directional_shadow_max_distance`: a third-person game rarely needs shadows 100 m away.

### A lit scene

Three lights with shadows on a set of pillars: a cool directional moon, a warm omni lamp and a spot light with a softer, larger source:

```gdscript
# file: render/lights.gd
extends Node3D

func _ready() -> void:
	var floor_mi := MeshInstance3D.new()
	var plane := PlaneMesh.new()
	plane.size = Vector2(14, 10)
	floor_mi.mesh = plane
	add_child(floor_mi)
	var pillar := CylinderMesh.new()
	pillar.top_radius = 0.18
	pillar.bottom_radius = 0.18
	pillar.height = 2.0
	for i in 7:
		var p := MeshInstance3D.new()
		p.mesh = pillar
		p.position = Vector3(-3.0 + i, 1.0, -1.0 + (i % 2) * 0.8)
		add_child(p)
	var ball := MeshInstance3D.new()
	ball.mesh = SphereMesh.new()
	ball.position = Vector3(0.4, 0.5, 1.4)
	add_child(ball)

	var moon := DirectionalLight3D.new()
	moon.light_color = Color(0.55, 0.65, 1.0)
	moon.light_energy = 0.35
	moon.rotation_degrees = Vector3(-50, 150, 0)
	moon.shadow_enabled = true
	moon.directional_shadow_max_distance = 30.0
	add_child(moon)

	var lamp := OmniLight3D.new()
	lamp.light_color = Color(1.0, 0.6, 0.25)
	lamp.light_energy = 3.0
	lamp.omni_range = 7.0
	lamp.position = Vector3(-2.3, 1.4, 1.0)
	lamp.shadow_enabled = true
	add_child(lamp)

	var spot := SpotLight3D.new()
	spot.light_color = Color(0.7, 1.0, 0.8)
	spot.light_energy = 6.0
	spot.spot_range = 12.0
	spot.spot_angle = 28.0
	spot.light_size = 0.4              # a large source: soft shadows (PCSS)
	spot.shadow_enabled = true
	add_child(spot)
	spot.look_at_from_position(Vector3(4.5, 4.0, 3.0), Vector3(1.0, 0.0, -0.5))

	var env := Environment.new()
	env.background_mode = Environment.BG_COLOR
	env.background_color = Color(0.02, 0.02, 0.04)
	env.ambient_light_source = Environment.AMBIENT_SOURCE_COLOR
	env.ambient_light_color = Color(0.05, 0.05, 0.08)
	env.tonemap_mode = Environment.TONE_MAPPER_AGX
	var world_env := WorldEnvironment.new()
	world_env.environment = env
	add_child(world_env)

	var cam := Camera3D.new()
	add_child(cam)
	cam.look_at_from_position(Vector3(0, 3.2, 6.5), Vector3(0, 0.6, 0))
```

```ini
; file: render/lights.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://lights.gd" id="1"]

[node name="Lights" type="Node3D"]
script = ExtResource("1")
```

```console
$ godot --no-header --path render lights.tscn -- --shot=07-lights.png
saved shots/07-lights.png (800, 450)
```

![Pillars lit by a warm omni light, a green spot light with soft shadows and a blue moonlight](images/07-lights.png)

The omni light's shadows radiate from one point; the spot light's shadows get softer the farther they are from the pillar (that is `light_size` at work), and the moon adds long, parallel, cool shadows.

**Light limits.** Forward+ uses *clustered* lighting: the screen is divided into tiles and depth slices, and each pixel only evaluates the lights that touch its cluster, so hundreds of omni and spot lights are fine (default limit 512 per cluster element, `rendering/limits/cluster_builder/max_clustered_elements`). The Mobile renderer allows 8 omni/spot lights per mesh (256 per view), the Compatibility renderer 8 per mesh by default (`rendering/limits/opengl/max_lights_per_object`), and both pay per light per object. Directional lights: up to 8, and only 4 can cast shadows. Shadows from omni lights are the most expensive (six cube faces); turn them off on small decorative lights.

### New in 4.8: screen-space contact shadows

Shadow maps miss the small shadows where an object touches the ground or where thin details overlap, because of limited resolution and bias. **Screen-space contact shadows** (SSCS) fix that with a short ray march in the depth buffer toward the light, for each pixel, and blend the result with the shadow map. 4.8 adds them for **directional lights** in the Forward+ renderer:

| Setting | Where | Default | Meaning |
|---|---|---|---|
| `rendering/lights_and_shadows/contact_shadow/enabled` | project setting | `false` | turns the effect on for the project |
| `rendering/lights_and_shadows/contact_shadow/shadow_length` | project setting | `1` (Medium) | ray length: `0` Short (fast), `1` Medium, `2` Long (slow) |
| `rendering/lights_and_shadows/contact_shadow/surface_thickness` | project setting | `0.01` | how thick the depth buffer is assumed to be, to avoid false occlusion |
| `Light3D.shadow_contact_shadows_allow` | per light | `true` | lets a light opt out |
| `Light3D.shadow_contact_shadows_blur` | per light | `1.0` | softens the contact shadows (`PARAM_CONTACT_SHADOW_BLUR`) |

The properties live in `Light3D`, so omni and spot lights have them too, but this test shows which lights the effect actually changes in 4.8. It renders a few thin boxes on a floor twice, without and with the project setting, and counts the pixels that differ. A project setting can be changed for one run without touching `project.godot` with an **`override.cfg`** file next to it: Godot loads it after `project.godot`, and it is the standard way to tweak settings per machine.

```ini
; file: contact/project.godot
config_version=5

[application]
config/name="G07 Contact Shadows"
run/main_scene="res://contact.tscn"

[display]
window/size/viewport_width=640
window/size/viewport_height=360
```

```gdscript
# file: contact/contact.gd
extends Node3D
## Args after "--": dir|omni|spot [--no-shadows] [--disallow] [--no-env]

func _ready() -> void:
	var args := OS.get_cmdline_user_args()
	var kind := args[0]
	var floor_mi := MeshInstance3D.new()
	var plane := PlaneMesh.new()
	plane.size = Vector2(10, 10)
	floor_mi.mesh = plane
	add_child(floor_mi)
	for i in 5:
		var box := BoxMesh.new()
		box.size = Vector3(0.3, 0.05 + i * 0.05, 0.3)
		var b := MeshInstance3D.new()
		b.mesh = box
		b.position = Vector3(-1.2 + i * 0.6, box.size.y / 2, 0)
		add_child(b)

	var light: Light3D
	match kind:
		"dir":
			light = DirectionalLight3D.new()
			light.rotation_degrees = Vector3(-20, 60, 0)
		"omni":
			var omni := OmniLight3D.new()
			omni.omni_range = 10.0
			omni.position = Vector3(2, 0.6, 1)
			light = omni
		"spot":
			var spot := SpotLight3D.new()
			spot.spot_range = 10.0
			light = spot
	light.light_energy = 3.0 if kind != "dir" else 1.0
	light.shadow_enabled = not "--no-shadows" in args
	light.shadow_contact_shadows_allow = not "--disallow" in args
	add_child(light)
	if kind == "spot":
		light.look_at_from_position(Vector3(2.5, 1, 1.5), Vector3.ZERO)
	if not "--no-env" in args:
		var world_env := WorldEnvironment.new()
		world_env.environment = Environment.new()
		add_child(world_env)

	var cam := Camera3D.new()
	add_child(cam)
	cam.look_at_from_position(Vector3(0, 1.5, 2.5), Vector3.ZERO)
	for i in 10:
		await get_tree().process_frame
	await RenderingServer.frame_post_draw
	var enabled: bool = ProjectSettings.get_setting("rendering/lights_and_shadows/contact_shadow/enabled")
	get_viewport().get_texture().get_image().save_png("res://out_%s.png" % ("on" if enabled else "off"))
	get_tree().quit()
```

```gdscript
# file: contact/compare.gd
extends SceneTree
## Counts pixels whose brightness differs between out_off.png and out_on.png.

func _initialize() -> void:
	var a := Image.load_from_file("res://out_off.png")
	var b := Image.load_from_file("res://out_on.png")
	var changed := 0
	for y in a.get_height():
		for x in a.get_width():
			if absf(a.get_pixel(x, y).get_luminance() - b.get_pixel(x, y).get_luminance()) > 0.03:
				changed += 1
	# The exact count varies a little from run to run (GPU timing), so print a verdict.
	print("contact shadows changed the image: ", "yes" if changed > 50 else "no (%d pixels)" % changed)
	quit()
```

```gdscript
# file: contact/run.sh
# Usage: sh run.sh ARGS...  renders without and with contact shadows, then compares.
rm -f override.cfg
godot --no-header --path . -- "$@"
printf '[rendering]\nlights_and_shadows/contact_shadow/enabled=true\n' > override.cfg
godot --no-header --path . -- "$@"
rm -f override.cfg
godot --headless --no-header --path . --script compare.gd
```

```ini
; file: contact/contact.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://contact.gd" id="1"]

[node name="Contact" type="Node3D"]
script = ExtResource("1")
```

```console
$ cd contact
$ sh run.sh dir
contact shadows changed the image: yes
$ sh run.sh dir --disallow
contact shadows changed the image: no (0 pixels)
$ sh run.sh dir --no-shadows
contact shadows changed the image: no (0 pixels)
$ sh run.sh dir --no-env
contact shadows changed the image: no (0 pixels)
$ sh run.sh omni
contact shadows changed the image: no (0 pixels)
$ sh run.sh spot
contact shadows changed the image: no (0 pixels)
```

What the numbers say about 4.8.0:

- Contact shadows change the image for a **directional light with shadows enabled** (in the runs for this guide, about 290 of the 230 400 pixels changed; the exact count varies slightly between runs, which is why the script prints a verdict). They refine the shadow map; a light without `shadow_enabled` gets none.
- `shadow_contact_shadows_allow = false` opts a light out.
- They need an **`Environment`** in the scene (a `WorldEnvironment` or a camera environment): with `--no-env` nothing changes. Keep a `WorldEnvironment` in scenes that rely on them.
- Omni and spot lights are not affected, even though the properties exist on them.

## 13. Environment and WorldEnvironment

An **`Environment`** resource holds everything that is not an object or a light: the background and sky, ambient light, reflections, tonemapping, and the screen-space and post-processing effects. You apply it with a **`WorldEnvironment`** node (one per scene; it affects every camera in that `World3D`), or per camera with `Camera3D.environment`, which wins. A project-wide fallback is set in `rendering/environment/defaults/default_environment`.

The groups, in inspector order:

| Group | Main properties | Notes |
|---|---|---|
| Background | `background_mode`: clear color, custom color, sky, canvas, keep, camera feed | `BG_CANVAS` shows a 2D layer behind 3D; `BG_CAMERA_FEED` is for AR |
| Sky | `sky` (a `Sky` resource with a material), `sky_custom_fov`, `sky_rotation` | the sky is also the source of ambient light and reflections |
| Ambient Light | `ambient_light_source` (background, disabled, color, sky), `ambient_light_color`, `ambient_light_energy`, `ambient_light_sky_contribution` | light that comes "from everywhere" |
| Reflected Light | `reflected_light_source` (background, disabled, sky) | what shiny surfaces reflect when no probe or SSR applies |
| Tonemap | `tonemap_mode` (linear, Reinhard, Filmic, ACES, AgX), `tonemap_exposure`, `tonemap_white`, `tonemap_agx_white`, `tonemap_agx_contrast` | maps HDR values to the screen |
| SSR | `ssr_enabled`, `ssr_max_steps`, `ssr_fade_in`, `ssr_fade_out`, `ssr_depth_tolerance` | screen-space reflections (Forward+) |
| SSAO | `ssao_enabled`, `ssao_radius`, `ssao_intensity`, `ssao_power`, `ssao_detail`, `ssao_horizon`, `ssao_sharpness`, `ssao_light_affect`, `ssao_ao_channel_affect` | screen-space ambient occlusion (Forward+) |
| SSIL | `ssil_enabled`, `ssil_radius`, `ssil_intensity`, `ssil_sharpness`, `ssil_normal_rejection` | screen-space indirect lighting: short-range color bleeding (Forward+) |
| SDFGI | `sdfgi_enabled`, `sdfgi_cascades`, `sdfgi_min_cell_size`, `sdfgi_use_occlusion`, `sdfgi_read_sky_light`, `sdfgi_energy`, … | real-time GI ([section 16](#16-voxelgi-and-sdfgi)) |
| Glow | `glow_enabled`, `glow_levels/1..7`, `glow_intensity`, `glow_strength`, `glow_bloom`, `glow_blend_mode`, `glow_hdr_threshold`, `glow_hdr_scale`, `glow_map` | bloom around bright pixels |
| Fog | `fog_enabled`, `fog_mode` (exponential, depth), `fog_light_color`, `fog_density`, `fog_height`, `fog_height_density`, `fog_sun_scatter`, `fog_aerial_perspective`, `fog_sky_affect`, `fog_depth_begin/end/curve` | cheap distance and height fog |
| Volumetric Fog | `volumetric_fog_enabled`, `volumetric_fog_density`, `volumetric_fog_albedo`, `volumetric_fog_emission`, `volumetric_fog_anisotropy`, `volumetric_fog_length`, `volumetric_fog_gi_inject`, `volumetric_fog_temporal_reprojection_*` | real participating media, light shafts (Forward+) |
| Adjustments | `adjustment_enabled`, `adjustment_brightness`, `adjustment_contrast`, `adjustment_saturation`, `adjustment_color_correction` (a 1D gradient or 3D LUT texture) | final color grading |

### Sky

A `Sky` resource wraps a sky material and pre-filters it into a *radiance map* used for ambient light and reflections (`radiance_size`, and `process_mode`: automatic, quality, incremental or real-time, which decides how often it is recomputed when the sky changes). The materials:

- `ProceduralSkyMaterial`: a simple gradient sky with sun disks from the directional lights (cheap, stylized).
- `PhysicalSkyMaterial`: Rayleigh and Mie scattering, so the sky color follows the sun's angle (sunsets for free).
- `PanoramaSkyMaterial`: an equirectangular HDR image (`.hdr`/`.exr`), the usual choice for realistic lighting.
- `ShaderMaterial` with a `sky` shader: anything else ([guide 08](08-shaders-and-vfx.md)).

`DirectionalLight3D.sky_mode` chooses whether a light contributes to the sky's sun disk, to the scene lighting, or both.

### Tonemapping and AgX

The renderer computes light in **HDR**: a sunlit white wall may have a value of 4, a lamp filament 50. A screen shows 0 to 1. The **tonemapper** compresses the range:

| Tonemapper | Character |
|---|---|
| Linear | no compression: everything above 1 clips to white. Only for unlit or 2D-style content |
| Reinhard | simple, soft roll-off, a bit flat |
| Filmic | film-like shoulder, good contrast |
| ACES | stronger contrast and saturation, very bright colors shift toward white/yellow |
| AgX (`TONE_MAPPER_AGX`, added in 4.4) | the modern default in Blender: very bright saturated colors desaturate gracefully toward white instead of turning into flat, oversaturated blobs. Tunable with `tonemap_agx_white` and `tonemap_agx_contrast` (4.5) |

Use AgX or Filmic for realistic scenes, and match what artists use in Blender (AgX since Blender 4.0) so assets look the same in both. `tonemap_exposure` scales the image before tonemapping; with Linear, Reinhard and Filmic `tonemap_white` sets the value that maps to pure white.

### Screen-space effects and multi-bounce occlusion

- **SSAO** darkens creases and contact areas from the depth buffer. `ssao_light_affect` lets it also darken direct light (physically wrong, but stylistically useful); `ssao_ao_channel_affect` controls how much it combines with material AO maps.
- **New in 4.8: multi-bounce occlusion.** Plain AO darkens everything by the same factor, but in reality light bounces inside a crease before escaping, and a bright (white) crease loses less light than a dark one. The multi-bounce approximation (from the GTAO paper) brightens and tints AO according to the surface albedo, so white corners no longer look dirty-gray. It applies to SSAO and material AO in Forward+, and is a project setting, `rendering/lights_and_shadows/multi_bounce_occlusion/enabled`: `false` in the class reference, but **new projects created with 4.8 have it set to `true`** in their `project.godot`. Projects upgraded from 4.7 keep it off, so they look the same as before. The `render/` project of this guide enables it.
- **SSIL** adds short-range bounce light: a red wall tints the floor next to it. It is cheaper than full GI and combines with it.
- **SSR** reflects what is on screen. Anything off screen or behind an object is missing, so it is combined with reflection probes or the sky as a fallback.

SSR, SSIL, SDFGI and volumetric fog are **Forward+ only**; SSAO works in Forward+ and Compatibility but not in Mobile ([section 25](#25-the-three-renderers-compared) has the full table). Renderers ignore the properties they do not support, silently, so one `Environment` can be shared across renderers.

### Fog and volumetric fog

**Fog** (`fog_enabled`) is a cheap formula applied per pixel: exponential fog by density, or depth fog between `fog_depth_begin` and `fog_depth_end`, plus optional height fog (`fog_height`, `fog_height_density`) and `fog_aerial_perspective` (distant objects take the color of the sky behind them). New in 4.8: **non-volumetric fog also affects sky reflections**, so a foggy scene no longer has crisp sky reflections on shiny objects (`fog_sky_affect` controls the sky itself).

**Volumetric fog** fills a 3D grid (froxels: frustum-aligned voxels) in front of the camera with a participating medium that lights scatter in, which produces light shafts and lit haze. It is Forward+ only and costs GPU time; quality is set in the project settings (`rendering/environment/volumetric_fog/volume_size`, `volume_depth`). `FogVolume` nodes add or remove fog locally in a box, ellipsoid, cone, cylinder or everywhere (`shape`), with a `FogMaterial` (density, albedo, emission, height falloff, a 3D density texture) or a `fog` shader.

### Seeing the effects

This scene renders the same small room four times with different environment settings and assembles the four images into one, so you can compare them:

```gdscript
# file: render/environment_demo.gd
extends Node3D

var env := Environment.new()
var cam := Camera3D.new()

func _ready() -> void:
	var white := StandardMaterial3D.new()
	white.albedo_color = Color(0.85, 0.85, 0.85)
	var red := StandardMaterial3D.new()
	red.albedo_color = Color(0.8, 0.1, 0.1)
	_box(Vector3(12, 0.2, 12), Vector3(0, -0.1, 0), white)        # floor
	_box(Vector3(0.2, 4, 12), Vector3(-3, 2, 0), red)              # red wall
	_box(Vector3(12, 4, 0.2), Vector3(0, 2, -3), white)            # back wall
	for i in 4:
		_box(Vector3(0.5, 0.5 + i * 0.4, 0.5), Vector3(-1.8 + i * 1.1, 0.25 + i * 0.2, -1.5), white)
	var glowing := StandardMaterial3D.new()
	glowing.emission_enabled = true
	glowing.emission = Color(0.3, 0.7, 1.0)
	glowing.emission_energy_multiplier = 6.0
	var orb := MeshInstance3D.new()
	orb.mesh = SphereMesh.new()
	orb.material_override = glowing
	orb.scale = Vector3(0.5, 0.5, 0.5)
	orb.position = Vector3(1.2, 1.5, 0.5)
	add_child(orb)

	var sun := DirectionalLight3D.new()
	sun.rotation_degrees = Vector3(-35, 35, 0)
	sun.light_energy = 0.5
	sun.shadow_enabled = true
	add_child(sun)
	var spot := SpotLight3D.new()
	spot.light_energy = 25.0
	spot.spot_range = 10.0
	spot.spot_angle = 18.0
	spot.shadow_enabled = true
	add_child(spot)
	spot.look_at_from_position(Vector3(1.5, 3.8, 1.0), Vector3(-0.8, 0, -1.2))

	env.background_mode = Environment.BG_SKY
	env.sky = Sky.new()
	env.sky.sky_material = ProceduralSkyMaterial.new()
	env.ambient_light_energy = 0.5
	var world_env := WorldEnvironment.new()
	world_env.environment = env
	add_child(world_env)
	add_child(cam)
	cam.look_at_from_position(Vector3(2.4, 1.9, 2.8), Vector3(-0.6, 0.7, -1.4))

	if "--grid" in OS.get_cmdline_user_args():
		_render_grid()

func _box(size: Vector3, pos: Vector3, mat: Material) -> void:
	var mesh := BoxMesh.new()
	mesh.size = size
	var mi := MeshInstance3D.new()
	mi.mesh = mesh
	mi.material_override = mat
	mi.position = pos
	add_child(mi)

func _configure(step: int) -> String:
	# Start from "everything off", then enable one group of effects.
	env.tonemap_mode = Environment.TONE_MAPPER_LINEAR
	env.ssao_enabled = false
	env.ssil_enabled = false
	env.glow_enabled = false
	env.fog_enabled = false
	env.volumetric_fog_enabled = false
	cam.attributes = null
	match step:
		0:
			return "linear tonemap, no effects"
		1:
			env.tonemap_mode = Environment.TONE_MAPPER_AGX
			env.ssao_enabled = true
			env.ssil_enabled = true
			return "AgX + SSAO + SSIL"
		2:
			env.tonemap_mode = Environment.TONE_MAPPER_AGX
			env.volumetric_fog_enabled = true
			env.volumetric_fog_density = 0.1
			return "AgX + volumetric fog"
		_:
			env.tonemap_mode = Environment.TONE_MAPPER_AGX
			env.glow_enabled = true
			env.glow_intensity = 1.0
			var attributes := CameraAttributesPractical.new()
			attributes.dof_blur_far_enabled = true
			attributes.dof_blur_far_distance = 4.5
			attributes.dof_blur_far_transition = 1.5
			cam.attributes = attributes
			return "AgX + glow + far DOF"

func _render_grid() -> void:
	var size := get_viewport().get_visible_rect().size
	var grid: Image = null
	for step in 4:
		print(step, ": ", _configure(step))
		for i in 40:        # temporal effects (volumetric fog) need frames to converge
			await get_tree().process_frame
		await RenderingServer.frame_post_draw
		var shot := get_viewport().get_texture().get_image()
		shot.resize(int(size.x / 2), int(size.y / 2), Image.INTERPOLATE_BILINEAR)
		if grid == null:   # same pixel format as the screenshots (RGB8), or blit_rect() fails
			grid = Image.create(int(size.x), int(size.y), false, shot.get_format())
		grid.blit_rect(shot, Rect2i(Vector2i.ZERO, shot.get_size()),
			Vector2i((step % 2) * shot.get_width(), (step / 2) * shot.get_height()))
	DirAccess.make_dir_recursive_absolute("res://shots")
	grid.save_png("res://shots/07-environment.png")
	print("saved shots/07-environment.png")
	get_tree().quit()
```

```ini
; file: render/environment_demo.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://environment_demo.gd" id="1"]

[node name="EnvironmentDemo" type="Node3D"]
script = ExtResource("1")
```

```console
$ godot --no-header --path render environment_demo.tscn -- --grid
0: linear tonemap, no effects
1: AgX + SSAO + SSIL
2: AgX + volumetric fog
3: AgX + glow + far DOF
saved shots/07-environment.png
```

![The same room four times: linear tonemap without effects, AgX with SSAO and SSIL, volumetric fog with a light shaft, glow with depth of field](images/07-environment.png)

Top left, with linear tonemapping and no effects, bright areas clip and the room looks flat. Top right, AgX keeps the highlights, SSAO darkens the contact areas between the boxes and the walls, and SSIL bleeds red from the wall onto the floor. Bottom left, volumetric fog turns the spot light into a visible cone. Bottom right, glow blooms around the emissive orb, and depth of field blurs the background.

## 14. Camera attributes: exposure and depth of field

Exposure and depth of field live in a **`CameraAttributes`** resource, set on `Camera3D.attributes` or as a default on `WorldEnvironment.camera_attributes`. There are two kinds:

- **`CameraAttributesPractical`**: artist-friendly. Depth of field by distances (`dof_blur_far_distance`, `dof_blur_far_transition`, `dof_blur_near_*`, `dof_blur_amount`), and auto exposure limits in ISO sensitivity (`auto_exposure_min_sensitivity`, `auto_exposure_max_sensitivity`).
- **`CameraAttributesPhysical`**: a real camera model. Exposure from `exposure_aperture` (f-stop), `exposure_shutter_speed` and `exposure_sensitivity` (ISO), depth of field from `frustum_focal_length` and `frustum_focus_distance`, and the field of view is derived from the focal length (it overrides the camera's `fov`, `near` and `far`). Use it together with physical light units.

Both share `exposure_multiplier`, `exposure_sensitivity`, and **auto exposure** (`auto_exposure_enabled`, `auto_exposure_scale`, `auto_exposure_speed`): the renderer measures the average scene brightness and adapts over time, the "eyes adjusting when you walk out of a cave" effect.

```gdscript
# file: math/camera_attributes.gd
extends SceneTree

func _initialize() -> void:
	var practical := CameraAttributesPractical.new()
	practical.dof_blur_far_enabled = true
	practical.dof_blur_far_distance = 20.0
	practical.auto_exposure_enabled = true
	print("practical: far DOF from ", practical.dof_blur_far_distance, " m, auto exposure speed ",
		practical.auto_exposure_speed)

	var physical := CameraAttributesPhysical.new()
	for focal in [18.0, 35.0, 50.0, 85.0, 200.0]:
		physical.frustum_focal_length = focal
		print("%5.0f mm lens -> vertical FOV %5.1f deg" % [focal, physical.get_fov()])
	# Exposure value at ISO 100 for f/16, 1/100 s: the "sunny 16" rule.
	print("aperture f/", physical.exposure_aperture, ", shutter 1/", physical.exposure_shutter_speed,
		" s, ISO ", physical.exposure_sensitivity)
	quit()
```

```console
$ cd math
$ godot --headless --no-header --script camera_attributes.gd
practical: far DOF from 20.0 m, auto exposure speed 0.5
   18 mm lens -> vertical FOV  67.4 deg
   35 mm lens -> vertical FOV  37.8 deg
   50 mm lens -> vertical FOV  27.0 deg
   85 mm lens -> vertical FOV  16.1 deg
  200 mm lens -> vertical FOV   6.9 deg
aperture f/16.0, shutter 1/100.0 s, ISO 100.0
```

The defaults of `CameraAttributesPhysical` (f/16, 1/100 s, ISO 100) are the photographer's "sunny 16" rule: correct for a sunlit scene of about 100 000 lux, which is what a directional light with physical units and default intensity represents.

## 15. Global illumination and LightmapGI

Direct lighting only computes light that travels straight from a light to a surface. In reality light **bounces**: a sunlit floor lights the ceiling, a red wall tints a white floor. That indirect light is called **global illumination (GI)**, and without it interiors look black wherever the sun does not reach directly. Godot offers several techniques, from cheap and static to expensive and dynamic:

| Technique | Renderers | Dynamic objects lit? | Dynamic lights / geometry? | Cost | Typical use |
|---|---|---|---|---|---|
| Ambient light + `ReflectionProbe` | all | yes | yes | lowest | outdoor scenes, fallback |
| `LightmapGI` (baked) | all (baking needs a GPU with Forward+ or Mobile) | through light probes | no (static only) | lowest at runtime, baking time and texture memory | interiors, mobile, Web, the highest quality |
| `VoxelGI` | Forward+ | yes | lights yes, geometry needs a re-bake | medium-high | small and medium interiors |
| SDFGI (in `Environment`) | Forward+ | yes | lights yes, geometry partly (static meshes only, updates as the camera moves) | high | large open worlds, day/night cycles |
| SSIL (in `Environment`) | Forward+ | yes | yes | medium | short-range bounce, on top of others |

Meshes take part in GI according to `GeometryInstance3D.gi_mode`: `GI_MODE_STATIC` (default: contributes to and receives baked GI), `GI_MODE_DYNAMIC` (only receives, for moving objects) or `GI_MODE_DISABLED`. Lights have `light_bake_mode`: `BAKE_STATIC` (baked into lightmaps completely, including direct light: zero runtime cost, but it cannot change), `BAKE_DYNAMIC` (the default: only its indirect light is baked; direct light and shadows are real-time) and `BAKE_DISABLED`.

![The same room lit four ways: direct light only, SSIL, VoxelGI and SDFGI](images/07-gi.png)

### LightmapGI

**LightmapGI** precomputes lighting with a GPU path tracer (in the editor) and stores it in textures mapped onto the static meshes, plus a grid of **light probes** that lights dynamic objects. At runtime it is just a texture lookup, so it is the cheapest GI and the only one that runs on every renderer, including mobile and Web.

The workflow, done in the editor:

1. Static meshes need a second UV channel, **UV2**, with no overlaps. For imported scenes set `meshes/light_baking` to *Static Lightmaps* in the import options (Godot unwraps UV2 for you, at `meshes/lightmap_texel_size` resolution); for a `MeshInstance3D` with a mesh resource use *Mesh > Unwrap UV2 for Lightmap/AO* in the 3D toolbar (`ArrayMesh.lightmap_unwrap()` in code). Primitive meshes have `add_uv2 = true`.
2. Add a `LightmapGI` node, choose `quality` (low to ultra), `bounces`, `directional` (stores the dominant light direction too, so normal maps keep working on baked light), `use_denoiser`, `texel_scale`, `max_texture_size`, `environment_mode` (how the sky contributes), `interior` (ignore the sky), and `shadowmask_mode` (since 4.4: bake only the shadows of a directional light while its direct light stays real-time, for distant shadows beyond the shadow map range).
3. Press **Bake Lightmaps** in the 3D editor toolbar when the node is selected. The result is a `LightmapGIData` resource (`.lmbake`) plus EXR textures saved next to the scene.

Baking is an editor feature: `LightmapGI` has no `bake()` method you could call from a game or from the command line, because the path tracer (`LightmapperRD`) is part of the editor build. This guide therefore does not bake one. In exported games, the baked data simply loads.

**New in 4.8:**

- `LightmapGI.specular_intensity` (default `0.0`): a strength for specular highlights reconstructed from the baked lightmap, so fully baked (`BAKE_STATIC`) lights can still produce some shine on glossy surfaces. The class reference has no description for it yet; with the default of 0 a scene looks as it did in 4.7.
- A new error code, `BAKE_ERROR_TEXTURE_EXCEEDS_DEVICE_LIMIT`, when the atlas would be larger than the GPU supports: lower `max_texture_size` or `texel_scale`.

Common lightmap problems: seams and black spots (UV2 islands too close: increase the lightmap texel size or padding), light leaking under walls (walls too thin compared with the texel size: make them thicker), blotchy noise (raise quality or the denoiser strength), and dynamic objects that look wrong (no probes near them: `generate_probes_subdiv`, or place `LightmapProbe` nodes by hand).

## 16. VoxelGI and SDFGI

### VoxelGI

**VoxelGI** voxelizes the static geometry inside its box (`size`, `subdiv` from 64 to 512 cells along the longest axis) once, at bake time, and then computes bounce light from that voxel representation in real time, every frame. Lights can move and change color; dynamic objects receive GI; but if the static geometry changes you must re-bake. Unlike lightmaps, **`VoxelGI.bake()` works at runtime**: a game can rebuild it after the player builds a wall, or (as here) set it up entirely in code.

The room in the picture above is built in code. Panel 3 bakes VoxelGI when the scene starts:

```gdscript
# file: render/gi.gd
extends Node3D

var env := Environment.new()
var voxel_gi := VoxelGI.new()

func _ready() -> void:
	var white := _mat(Color(0.8, 0.8, 0.8))
	_box(Vector3(6, 0.2, 6), Vector3(0, -0.1, 0), white)                         # floor
	_box(Vector3(6, 0.2, 2.5), Vector3(0, 3.1, -1.75), white)                    # roof with a gap
	_box(Vector3(6, 0.2, 2.5), Vector3(0, 3.1, 1.75), white)
	_box(Vector3(0.2, 3, 6), Vector3(-3, 1.5, 0), _mat(Color(0.8, 0.1, 0.1)))    # red wall
	_box(Vector3(0.2, 3, 6), Vector3(3, 1.5, 0), _mat(Color(0.1, 0.7, 0.15)))    # green wall
	_box(Vector3(6, 3, 0.2), Vector3(0, 1.5, -3), white)                         # back wall
	_box(Vector3(1, 1, 1), Vector3(-0.8, 0.5, -0.6), white)
	_box(Vector3(0.8, 1.8, 0.8), Vector3(1.0, 0.9, -1.2), white)

	var sun := DirectionalLight3D.new()
	sun.rotation_degrees = Vector3(-60, 25, 0)
	sun.shadow_enabled = true
	add_child(sun)

	env.background_mode = Environment.BG_COLOR
	env.background_color = Color(0.05, 0.05, 0.08)
	env.ambient_light_source = Environment.AMBIENT_SOURCE_COLOR
	env.ambient_light_color = Color.BLACK            # no fake ambient: only real bounces
	env.tonemap_mode = Environment.TONE_MAPPER_AGX
	var world_env := WorldEnvironment.new()
	world_env.environment = env
	add_child(world_env)

	voxel_gi.size = Vector3(6.4, 3.4, 6.4)            # must enclose the static geometry
	voxel_gi.position = Vector3(0, 1.5, 0)
	add_child(voxel_gi)

	var cam := Camera3D.new()
	cam.fov = 70
	add_child(cam)
	cam.look_at_from_position(Vector3(0, 1.5, 2.9), Vector3(0, 0.9, -1))
	_render_grid()

func _mat(c: Color) -> StandardMaterial3D:
	var m := StandardMaterial3D.new()
	m.albedo_color = c
	return m

func _box(size: Vector3, pos: Vector3, mat: Material) -> void:
	var mesh := BoxMesh.new()
	mesh.size = size
	var mi := MeshInstance3D.new()
	mi.mesh = mesh
	mi.material_override = mat
	mi.position = pos
	add_child(mi)

func _configure(step: int) -> String:
	env.ssil_enabled = false
	env.sdfgi_enabled = false
	voxel_gi.visible = false
	match step:
		0:
			return "direct light only"
		1:
			env.ssil_enabled = true
			return "SSIL"
		2:
			var start := Time.get_ticks_msec()
			if voxel_gi.data == null:
				voxel_gi.bake()               # voxelizes the children of our parent
			voxel_gi.visible = true
			print("   VoxelGI data: ", voxel_gi.data.get_class(), ", bounds ", voxel_gi.data.get_bounds().size.snappedf(0.1),
				", baked in under 5 s: ", Time.get_ticks_msec() - start < 5000)
			return "VoxelGI"
		_:
			env.sdfgi_enabled = true
			return "SDFGI"

func _render_grid() -> void:
	var size := get_viewport().get_visible_rect().size
	var grid: Image = null
	for step in 4:
		print(step, ": ", _configure(step))
		for i in 60:                          # SDFGI and VoxelGI converge over several frames
			await get_tree().process_frame
		await RenderingServer.frame_post_draw
		var shot := get_viewport().get_texture().get_image()
		shot.resize(int(size.x / 2), int(size.y / 2), Image.INTERPOLATE_BILINEAR)
		if grid == null:
			grid = Image.create(int(size.x), int(size.y), false, shot.get_format())
		grid.blit_rect(shot, Rect2i(Vector2i.ZERO, shot.get_size()),
			Vector2i((step % 2) * shot.get_width(), (step / 2) * shot.get_height()))
	DirAccess.make_dir_recursive_absolute("res://shots")
	grid.save_png("res://shots/07-gi.png")
	print("saved shots/07-gi.png")
	get_tree().quit()
```

```ini
; file: render/gi.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://gi.gd" id="1"]

[node name="GI" type="Node3D"]
script = ExtResource("1")
```

```console
$ godot --no-header --path render gi.tscn
0: direct light only
1: SSIL
   VoxelGI data: VoxelGIData, bounds (6.4, 3.4, 6.4), baked in under 5 s: true
2: VoxelGI
3: SDFGI
saved shots/07-gi.png
```

What the four panels show (image at the start of [section 15](#15-global-illumination-and-lightmapgi)):

1. **Direct light only**: the sun strip on the floor and the wall it hits are lit; everything else is black, because ambient light is set to black.
2. **SSIL**: some color bleeding near lit areas, but only from what is on screen, and only at short range.
3. **VoxelGI**: the whole room receives bounce light; the red and green walls tint the floor and the boxes.
4. **SDFGI**: similar, computed without any baking; it also picks up a little of the bluish background color as sky light (`sdfgi_read_sky_light`).

VoxelGI tips: keep the box tight around the geometry, `subdiv` 128 is a good default, `VoxelGIData` has `energy`, `bias`, `normal_bias`, `propagation` and `use_two_bounces` for tuning, and the project setting `rendering/global_illumination/voxel_gi/quality` trades quality for speed. Several `VoxelGI` nodes can cover different rooms. Thin walls leak light: make them at least one voxel thick.

### SDFGI

**SDFGI** (signed distance field GI) is enabled in the `Environment` (`sdfgi_enabled`), with no node and no baking. It builds cascades of signed distance fields around the camera from static meshes as you move, and traces bounce light through them. It suits large outdoor worlds and day/night cycles. Its limits: Forward+ only, a noticeable GPU cost, only `GI_MODE_STATIC` meshes contribute, small details are lost in the coarse cascades, and light can leak through thin walls. Tune it with `sdfgi_cascades`, `sdfgi_min_cell_size` (or `sdfgi_cascade0_distance` / `sdfgi_max_distance`), `sdfgi_use_occlusion` (reduces leaking), `sdfgi_y_scale` (flatten cascades for mostly horizontal worlds) and `sdfgi_bounce_feedback`. Project settings under `rendering/global_illumination/sdfgi/` set the ray count and frames to converge.

## 17. Reflection probes

Shiny materials need something to reflect. The sky is the default source, but indoors the sky is wrong (a polished floor in a dark corridor should not reflect a blue sky). A **`ReflectionProbe`** captures the scene around it into a cubemap and gives it to the objects inside its box (`size`).

| Property | Meaning |
|---|---|
| `update_mode` | `UPDATE_ONCE` (capture once, cheap: the default) or `UPDATE_ALWAYS` (every frame: expensive, for mirrors near moving objects) |
| `box_projection` | treats the cubemap as a box instead of infinitely far away, so reflections line up with the walls of a rectangular room |
| `interior` | do not capture the sky; use `ambient_mode` and `ambient_color` for ambient light inside the box instead |
| `intensity`, `blend_distance` | strength, and how softly it fades into neighbouring probes at the edges |
| `origin_offset` | where the capture happens, if the box center would be inside an object |
| `max_distance` | far clip of the capture |
| `enable_shadows` | render shadows into the capture (off by default for speed) |
| `cull_mask`, `reflection_mask` | which layers are captured / which layers receive the reflections |

```gdscript
var probe := ReflectionProbe.new()
probe.size = Vector3(8, 3, 6)          # match the room
probe.box_projection = true            # parallax-correct reflections in a box room
probe.interior = true                  # do not reflect the sky indoors
probe.ambient_mode = ReflectionProbe.AMBIENT_COLOR
probe.ambient_color = Color(0.1, 0.1, 0.12)
room.add_child(probe)
```

Combine probes with SSR: SSR gives accurate reflections of on-screen objects, the probe fills in everything else.

## 18. Decals

A **`Decal`** projects textures onto whatever geometry is inside its box, along its local `-Y` axis: bullet holes, footprints, graffiti, puddles, blob shadows under characters. It does not create geometry, so it works on any surface, including animated characters, and it costs nothing per affected mesh beyond the per-pixel work.

It has four texture slots (`set_texture(Decal.TEXTURE_ALBEDO, tex)`, `TEXTURE_NORMAL`, `TEXTURE_ORM`, `TEXTURE_EMISSION`), and controls `albedo_mix` (0 keeps the surface color but still applies normal/ORM), `modulate`, `emission_energy`, `normal_fade` (fade on surfaces facing away from the projection, so the decal does not smear down the sides of a wall), `upper_fade`/`lower_fade` (fade with distance along Y), `distance_fade_*` and `cull_mask`. All decal textures are packed into one **decal atlas** (`rendering/textures/decals/filter` controls its filtering).

**New in 4.8:**

- **Decals work in the Compatibility renderer**, so Web and low-end targets get them too. The number per scene is limited by `rendering/limits/opengl/max_decals` (default 64).
- The decal atlas **updates automatically** when a decal texture changes, so dynamic textures such as a `DrawableTexture2D` (drawn into on the GPU, for example paint splatter or footprints accumulated at runtime) or a `ViewportTexture` can be used as decal and light projector textures.

The building in the next section has a decal; the check below renders it with both Forward+ and Compatibility and samples a pixel where the decal is.

## 19. CSG: constructive solid geometry

**CSG** builds shapes by combining primitives with Boolean operations: **union** (merge), **subtraction** (cut one out of another) and **intersection** (keep the overlap). It is the fastest way to block out a level: a box room, subtract a box for the door, subtract a cylinder for a round window.

The nodes: `CSGBox3D`, `CSGSphere3D`, `CSGCylinder3D` (also cones), `CSGTorus3D`, `CSGPolygon3D` (a 2D polygon extruded by `depth`, spun around an axis, or swept along a `Path3D`), `CSGMesh3D` (any mesh, which must be closed and manifold), and `CSGCombiner3D` (groups children without adding a shape). Each child's `operation` says how it combines with the result of the siblings before it; only the **root** CSG node (the top one in a CSG hierarchy) produces a mesh and, with `use_collision = true`, a collision shape.

CSG is computed on the CPU (since 4.4 with the *manifold* library, which is fast and robust but requires closed, manifold inputs) and re-computed whenever a child moves. It is great for prototyping and for geometry that changes at runtime in simple ways; for final, static levels, **bake** it to a regular mesh: *CSG > Bake Mesh Instance* / *Bake Collision Shape* in the toolbar, or `bake_static_mesh()` and `bake_collision_shape()` in code (both added in 4.4).

A small house built entirely with CSG, with a decal on its front wall:

```gdscript
# file: render/building.gd
extends Node3D

func _ready() -> void:
	var house := CSGCombiner3D.new()
	house.name = "House"
	house.use_collision = true
	add_child(house)

	var plaster := StandardMaterial3D.new()
	plaster.albedo_color = Color(0.9, 0.85, 0.75)
	var walls := CSGBox3D.new()
	walls.size = Vector3(6, 3, 4)
	walls.position.y = 1.5
	walls.material = plaster
	house.add_child(walls)

	var inside := CSGBox3D.new()              # hollow it out
	inside.size = Vector3(5.6, 2.8, 3.6)
	inside.position.y = 1.5
	inside.operation = CSGShape3D.OPERATION_SUBTRACTION
	house.add_child(inside)

	var door := CSGBox3D.new()
	door.size = Vector3(1.0, 2.0, 1.0)
	door.position = Vector3(-1.5, 1.0, 2.0)
	door.operation = CSGShape3D.OPERATION_SUBTRACTION
	house.add_child(door)

	for x: float in [0.5, 2.0]:
		var window := CSGCylinder3D.new()     # round windows
		window.radius = 0.4
		window.height = 1.0
		window.sides = 24
		window.rotation_degrees.x = 90
		window.position = Vector3(x, 1.8, 2.0)
		window.operation = CSGShape3D.OPERATION_SUBTRACTION
		house.add_child(window)

	var roof := CSGPolygon3D.new()            # a triangle extruded along Z
	roof.polygon = PackedVector2Array([Vector2(-3.4, 0), Vector2(0, 1.8), Vector2(3.4, 0)])
	roof.depth = 4.6
	roof.position = Vector3(0, 3.0, 2.3)
	var tiles := StandardMaterial3D.new()
	tiles.albedo_color = Color(0.6, 0.2, 0.15)
	roof.material = tiles
	house.add_child(roof)

	var chimney := CSGBox3D.new()
	chimney.size = Vector3(0.6, 1.6, 0.6)
	chimney.position = Vector3(1.8, 4.0, -0.8)
	chimney.material = tiles
	house.add_child(chimney)

	# A decal projected onto the front wall: a sign, drawn into an image.
	var img := Image.create(128, 64, false, Image.FORMAT_RGBA8)
	img.fill(Color(0.1, 0.3, 0.8, 1.0))
	img.fill_rect(Rect2i(8, 8, 112, 48), Color(1, 1, 1, 1))
	img.fill_rect(Rect2i(16, 16, 96, 32), Color(0.1, 0.3, 0.8, 1.0))
	var decal := Decal.new()
	decal.name = "Sign"
	decal.set_texture(Decal.TEXTURE_ALBEDO, ImageTexture.create_from_image(img))
	decal.size = Vector3(1.6, 0.6, 0.8)       # x/z = area on the wall, y = projection depth
	decal.rotation_degrees.x = 90             # project along -Y -> turn it to project along -Z
	decal.position = Vector3(1.25, 0.75, 2.1)
	add_child(decal)

	var ground := MeshInstance3D.new()
	var plane := PlaneMesh.new()
	plane.size = Vector2(30, 30)
	ground.mesh = plane
	var grass := StandardMaterial3D.new()
	grass.albedo_color = Color(0.35, 0.55, 0.3)
	ground.material_override = grass
	add_child(ground)

	var sun := DirectionalLight3D.new()
	sun.rotation_degrees = Vector3(-40, 30, 0)
	sun.shadow_enabled = true
	add_child(sun)
	var env := Environment.new()
	env.background_mode = Environment.BG_SKY
	env.sky = Sky.new()
	env.sky.sky_material = ProceduralSkyMaterial.new()
	env.tonemap_mode = Environment.TONE_MAPPER_AGX
	var world_env := WorldEnvironment.new()
	world_env.environment = env
	add_child(world_env)
	var cam := Camera3D.new()
	add_child(cam)
	cam.look_at_from_position(Vector3(4.5, 3.2, 8.0), Vector3(0, 1.6, 0))

	# CSG updates are deferred: wait for the shapes to be computed.
	await get_tree().process_frame
	var mesh: ArrayMesh = house.bake_static_mesh()
	var tris := 0
	for s in mesh.get_surface_count():
		tris += mesh.surface_get_array_index_len(s) / 3 if mesh.surface_get_array_index_len(s) > 0 \
			else mesh.surface_get_array_len(s) / 3
	var shape: ConcavePolygonShape3D = house.bake_collision_shape()
	print("baked mesh: ", mesh.get_surface_count(), " surfaces, ", tris, " triangles")
	print("baked collision: ", shape.get_class(), " with ", shape.get_faces().size() / 3, " faces")
	print("renderer: ", RenderingServer.get_current_rendering_method())

	if "--probe-decal" in OS.get_cmdline_user_args():
		for i in 10:
			await get_tree().process_frame
		await RenderingServer.frame_post_draw
		var screen := get_viewport().get_texture().get_image()
		var c := screen.get_pixelv(cam.unproject_position(decal.global_position))
		print("pixel at the decal's center: ", "blue (decal drawn)" if c.b > c.r + 0.15 else "not blue (no decal)")
		get_tree().quit()
```

```ini
; file: render/building.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://building.gd" id="1"]

[node name="Building" type="Node3D"]
script = ExtResource("1")
```

```console
$ godot --no-header --path render building.tscn -- --shot=07-csg-building.png
baked mesh: 3 surfaces, 280 triangles
baked collision: ConcavePolygonShape3D with 280 faces
renderer: forward_plus
saved shots/07-csg-building.png (800, 450)
$ godot --no-header --path render building.tscn -- --probe-decal
baked mesh: 3 surfaces, 280 triangles
baked collision: ConcavePolygonShape3D with 280 faces
renderer: forward_plus
pixel at the decal's center: blue (decal drawn)
$ godot --no-header --path render building.tscn --rendering-method gl_compatibility -- --probe-decal
WARNING: Could not set V-Sync mode, as changing V-Sync mode is not supported by the graphics driver.
     at: set_use_vsync (platform/linuxbsd/x11/gl_manager_x11.cpp:372)
baked mesh: 3 surfaces, 280 triangles
baked collision: ConcavePolygonShape3D with 280 faces
renderer: gl_compatibility
pixel at the decal's center: blue (decal drawn)
```

![A small CSG house with a door, two round windows, a pitched roof, a chimney and a blue sign projected by a decal](images/07-csg-building.png)

`--rendering-method gl_compatibility` (or `forward_plus`, `mobile`) overrides the project's renderer for one run; `--rendering-driver` chooses the graphics API (`vulkan`, `d3d12`, `metal`, `opengl3`, `opengl3_es`). The same Compatibility command run with Godot 4.7.2 prints `not blue (no decal)`: before 4.8 that renderer ignored decals. The V-Sync warning comes from the virtual X server the examples of this guide were rendered on (its OpenGL driver cannot change V-Sync); on a normal desktop it does not appear.

The baked mesh has three surfaces although only two materials were assigned. The faces that a subtraction cuts into the walls (the door reveal, the inside of the windows, the interior) take the material of the **subtracting** shape, which here is none, so they form a third surface with the default material. Give the cutters a material when the cut faces are visible. The collision shape is a `ConcavePolygonShape3D` (a triangle soup), right for static level geometry.

## 20. GridMap and MeshLibrary

A **`GridMap`** is the 3D equivalent of a tile map: a 3D grid of cells, each holding an item from a **`MeshLibrary`** (a mesh, optional collision shapes, an optional navigation mesh, a preview icon and, new in 4.8, a category) with one of 24 orthogonal orientations. It is ideal for modular level kits (dungeon pieces, city blocks, voxel-ish worlds). Internally cells are grouped into **octants** (`cell_octant_size`, default 8×8×8 cells), and each octant becomes one multimesh per item type, so a GridMap with thousands of cells draws with few draw calls.

You normally make the `MeshLibrary` from a scene (each child `MeshInstance3D` becomes an item; a child `StaticBody3D` with shapes becomes its collision) with *Scene > Export As > MeshLibrary*, or by importing a glTF with *Import As: MeshLibrary* in the Import dock. New in 4.8: the scene importer option `mesh_library/create_categories_from_hierarchy` turns parent nodes into item categories, which the GridMap editor palette uses for filtering. It can also be built in code:

```gdscript
# file: math/gridmap.gd
extends SceneTree

func _initialize() -> void:
	await process_frame
	var lib := MeshLibrary.new()
	var floor_mesh := BoxMesh.new()
	floor_mesh.size = Vector3(2, 0.2, 2)
	lib.create_item(0)
	lib.set_item_name(0, "floor")
	lib.set_item_mesh(0, floor_mesh)
	lib.set_item_mesh_transform(0, Transform3D(Basis.IDENTITY, Vector3(0, -0.9, 0)))
	lib.set_item_category(0, &"ground")                   # new in 4.8
	var wall_mesh := BoxMesh.new()
	wall_mesh.size = Vector3(2, 2, 0.3)
	lib.create_item(1)
	lib.set_item_name(1, "wall")
	lib.set_item_mesh(1, wall_mesh)
	var shape := BoxShape3D.new()
	shape.size = wall_mesh.size
	lib.set_item_shapes(1, [shape, Transform3D.IDENTITY]) # pairs of shape, transform
	lib.set_item_category(1, &"structure")
	print("items: ", lib.get_item_list(), "  'wall' is id ", lib.find_item_by_name("wall"),
		"  categories: ", lib.get_item_category(0), ", ", lib.get_item_category(1))

	var grid := GridMap.new()
	grid.mesh_library = lib
	grid.cell_size = Vector3(2, 2, 2)
	root.add_child(grid)
	# A 10x10 floor and a wall along one edge, walls turned 90° on the side.
	for x in 10:
		for z in 10:
			grid.set_cell_item(Vector3i(x, 0, z), 0)
	var turned := grid.get_orthogonal_index_from_basis(Basis(Vector3.UP, PI / 2))
	for z in 10:
		grid.set_cell_item(Vector3i(0, 1, z), 1, turned)
	print("used cells: ", grid.get_used_cells().size(), ", walls: ", grid.get_used_cells_by_item(1).size())
	print("cell (3,0,4) holds item ", grid.get_cell_item(Vector3i(3, 0, 4)), ", empty cell -> ",
		grid.get_cell_item(Vector3i(3, 5, 4)), " (GridMap.INVALID_CELL_ITEM)")
	print("cell (3,0,4) center in local space: ", grid.map_to_local(Vector3i(3, 0, 4)))
	print("world point (7.3, 0.5, 2.9) is in cell ", grid.local_to_map(Vector3(7.3, 0.5, 2.9)))
	print("wall orientation index ", grid.get_cell_item_orientation(Vector3i(0, 1, 0)),
		" -> basis X axis ", grid.get_cell_item_basis(Vector3i(0, 1, 0)).x.round())
	print("octants in use: ", grid.get_used_octants().size(), " (octant size ", grid.cell_octant_size, ")")
	print("save library: ", error_string(ResourceSaver.save(lib, "res://kit.tres")))
	quit()
```

```console
$ cd math
$ godot --headless --no-header --script gridmap.gd
items: [0, 1]  'wall' is id 1  categories: ground, structure
used cells: 110, walls: 10
cell (3,0,4) holds item 0, empty cell -> -1 (GridMap.INVALID_CELL_ITEM)
cell (3,0,4) center in local space: (7.0, 1.0, 9.0)
world point (7.3, 0.5, 2.9) is in cell (3, 0, 1)
wall orientation index 16 -> basis X axis (0.0, 0.0, -1.0)
octants in use: 4 (octant size 8)
save library: OK
```

`map_to_local()` returns the **center** of a cell (because `cell_center_x/y/z` are `true`), and `local_to_map()` rounds down. Both work in the GridMap's local space; convert with `to_local()`/`to_global()` if the GridMap itself is moved. Orientation indices (0 to 23) encode the 24 rotations that map the grid to itself; convert with `get_orthogonal_index_from_basis()` and `get_basis_with_orthogonal_index()`.

**New in 4.8 for GridMap:**

- `debug_show_octants` and `debug_octant_color` draw the octant boundaries, to see how cells are batched (and to tune `cell_octant_size`: big octants mean fewer draw calls but coarser culling and slower updates when one cell changes).
- In the editor, the GridMap editing plane follows the view axis when you look through an **orthogonal** camera along X, Y or Z (axis override), so you can paint walls from a side view.
- `MeshLibrary` items have a category (`set_item_category()`/`get_item_category()`), shown in the palette.

GridMap cells can carry collision (from the item shapes; `collision_layer`, `collision_mask`) and navigation (`bake_navigation`, see [guide 11](11-input-navigation-and-ai.md)). For light baking, `make_baked_meshes()` produces regular meshes for the lightmapper.

## 21. LOD, visibility ranges and occlusion culling

Three tools reduce the work the GPU does for things that are far away or hidden.

### Automatic mesh LOD

**Mesh LOD** (level of detail) swaps a mesh for a simplified version of itself when it covers few pixels on screen. Godot generates LODs automatically when importing 3D scenes (`meshes/generate_lods`, on by default), with the meshoptimizer library: each LOD is a new *index buffer* over the same vertices, so it costs little memory. At runtime the renderer picks the LOD whose error is below `rendering/mesh_lod/lod_change/threshold_pixels` (default 1.0 pixel; raise it for more aggressive LOD), scaled per instance by `GeometryInstance3D.lod_bias` and per viewport by `Viewport.mesh_lod_threshold`. It is all automatic: no LOD nodes to manage.

For meshes made in code, generate LODs with `ImporterMesh`, the class the importer uses:

```gdscript
# file: meshes/lod.gd
extends SceneTree

func _initialize() -> void:
	var sphere := SphereMesh.new()
	var importer_mesh := ImporterMesh.new()
	importer_mesh.add_surface(Mesh.PRIMITIVE_TRIANGLES, sphere.get_mesh_arrays())
	# normal_merge_angle, normal_split_angle (degrees), bone transforms (none)
	importer_mesh.generate_lods(60.0, 25.0, [])
	print("original: ", sphere.get_mesh_arrays()[Mesh.ARRAY_INDEX].size() / 3, " triangles")
	for i in importer_mesh.get_surface_lod_count(0):
		print("  LOD %d: %4d triangles, used below an error of %.3f" % [i,
			importer_mesh.get_surface_lod_indices(0, i).size() / 3, importer_mesh.get_surface_lod_size(0, i)])
	var mesh: ArrayMesh = importer_mesh.get_mesh()   # an ArrayMesh with the LODs built in
	print("final mesh: ", mesh.get_class())
	quit()
```

```console
$ cd meshes
$ godot --headless --no-header --script lod.gd
original: 4224 triangles
  LOD 0: 2112 triangles, used below an error of 0.003
  LOD 1: 1056 triangles, used below an error of 0.004
  LOD 2:  528 triangles, used below an error of 0.009
  LOD 3:  264 triangles, used below an error of 0.019
  LOD 4:  132 triangles, used below an error of 0.041
  LOD 5:   66 triangles, used below an error of 0.094
  LOD 6:   32 triangles, used below an error of 0.149
  LOD 7:   16 triangles, used below an error of 0.328
  LOD 8:    8 triangles, used below an error of 0.491
final mesh: ArrayMesh
```

Each LOD halves the triangle count. The "error" is relative to the mesh size; the renderer converts it to pixels on screen. Mesh LOD does not apply to skinned meshes' bone weights in a meaningful way for animation quality, so characters often still use manual LODs.

### Visibility ranges (HLOD)

**Visibility ranges** show or hide a `GeometryInstance3D` by its distance to the camera: `visibility_range_begin` (hidden when closer), `visibility_range_end` (hidden when farther), with `_margin` values for hysteresis and `visibility_range_fade_mode` (`FADE_DISABLED`, `FADE_SELF` with a dither/alpha fade, `FADE_DEPENDENCIES`). This is how you do manual LODs (a detailed house close up, a box far away) and **hierarchical LOD**: with `Node3D.visibility_parent`, a group of detailed objects (the props in a building) is shown only while the parent's simplified version is hidden, so far away one object replaces hundreds. Visibility ranges are also the cheapest way to stop drawing small props beyond 50 m.

### Occlusion culling

Frustum culling (skipping what is outside the camera's view) is always on. **Occlusion culling** also skips what is *behind* other objects: the houses behind a big wall, the rooms behind a closed door. Godot's implementation rasterizes simple **occluder** shapes on the CPU (with Embree) into a small depth buffer and tests each object's bounding box against it.

1. Enable `rendering/occlusion_culling/use_occlusion_culling` in the project settings.
2. Add `OccluderInstance3D` nodes with an `occluder`: `BoxOccluder3D`, `QuadOccluder3D`, `SphereOccluder3D`, `PolygonOccluder3D` (drawn in the editor), or `ArrayOccluder3D` produced by **baking**: select the node and press *Bake Occluders* in the toolbar, which merges the static meshes (filtered by `bake_mask`, simplified by `bake_simplification_distance`) into one occluder.
3. Big, simple occluders are best: walls, terrain, buildings. Do not make occluders from small or thin things.

The test below counts the objects actually drawn (`RenderingServer.get_rendering_info()`) for 400 cubes behind a wall, with and without occlusion culling, with a visibility range, and finally the same cubes created directly in the `RenderingServer` ([section 26](#26-renderingserver-direct-use)):

```ini
; file: culling/project.godot
config_version=5

[application]
config/name="G07 Culling"
run/main_scene="res://culling.tscn"

[display]
window/size/viewport_width=640
window/size/viewport_height=360

[rendering]
occlusion_culling/use_occlusion_culling=true
```

```gdscript
# file: culling/culling.gd
extends Node3D

var cubes: Array[MeshInstance3D] = []

func drawn_objects() -> int:
	# Occlusion culling is asynchronous: give it frames to build its buffer.
	for i in 30:
		await get_tree().process_frame
	await RenderingServer.frame_post_draw
	return RenderingServer.get_rendering_info(RenderingServer.RENDERING_INFO_TOTAL_OBJECTS_IN_FRAME)

func _ready() -> void:
	var box := BoxMesh.new()
	box.size = Vector3(0.5, 0.5, 0.5)
	for x in 20:
		for z in 20:
			var mi := MeshInstance3D.new()
			mi.mesh = box
			mi.position = Vector3(x - 9.5, 0.5, -8.0 - z)
			add_child(mi)
			cubes.append(mi)
	var wall := MeshInstance3D.new()
	var wall_mesh := BoxMesh.new()
	wall_mesh.size = Vector3(30, 8, 0.5)
	wall.mesh = wall_mesh
	wall.position = Vector3(0, 4, -5)
	add_child(wall)
	var occluder := OccluderInstance3D.new()
	var shape := BoxOccluder3D.new()
	shape.size = wall_mesh.size
	occluder.occluder = shape
	wall.add_child(occluder)
	var cam := Camera3D.new()
	cam.position = Vector3(0, 1.7, 0)
	add_child(cam)

	var vp := get_viewport()
	vp.use_occlusion_culling = false
	print("frustum culling only:      ", await drawn_objects())
	vp.use_occlusion_culling = true
	print("with occlusion culling:    ", await drawn_objects())
	wall.visible = false           # hides the occluder too (it is a child)
	print("wall removed:              ", await drawn_objects())
	for c in cubes:
		c.visibility_range_end = 15.0
	print("visibility_range_end = 15: ", await drawn_objects())
	get_tree().quit()
```

```ini
; file: culling/culling.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://culling.gd" id="1"]

[node name="Culling" type="Node3D"]
script = ExtResource("1")
```

```console
$ godot --no-header --path culling
frustum culling only:      401
with occlusion culling:    1
wall removed:              400
visibility_range_end = 15: 122
```

With occlusion culling only the wall is drawn: the 400 cubes are skipped before any GPU work. Occlusion culling has a CPU cost and is a win only when a lot is hidden (cities, interiors); in open landscapes, leave it off. It uses the previous frames' depth, so a fast camera may see objects pop in for a frame; `rendering/occlusion_culling/jitter_projection` reduces that.

## 22. Skeletons, bones and skeleton modifiers

Characters are animated with a **skeleton**: a hierarchy of **bones**, each with a transform relative to its parent bone. The mesh is **skinned**: each vertex stores up to four (or eight) bone indices and weights (`ARRAY_BONES`, `ARRAY_WEIGHTS`), and the GPU moves the vertex with a weighted blend of its bones' transforms.

The pieces:

- **`Skeleton3D`**: holds the bones. Each bone has a **rest** (the bind pose, from the modelling tool) and a **pose** (the current transform, set by animation or code), both relative to the parent bone. `get_bone_global_pose()` gives the pose relative to the skeleton node.
- **`Skin`**: maps each bone to the inverse of its bind pose, so the mesh can be deformed. A `MeshInstance3D` points to the skeleton with `skeleton` (a node path) and uses a `skin`.
- **`BoneAttachment3D`**: a node that follows one bone (a sword in the hand, a hat on the head), or drives it with `override_pose`.
- **`SkeletonModifier3D`** (since 4.3): nodes placed as children of the `Skeleton3D` that modify the pose **after** animation is applied, in tree order, every frame: IK, look-at, physics, constraints, retargeting.

Animation itself (`AnimationPlayer`, `AnimationTree`, retargeting with `SkeletonProfile`) is in [guide 10](10-animation-and-audio.md).

### The modifier family

| Modifier | What it does |
|---|---|
| `LookAtModifier3D` | turns a bone (a head, a turret) toward a target, with angle limits and smooth transitions (`duration`, `transition_type`); 4.8 adds `use_rest_for_limitation` |
| `TwoBoneIK3D` | analytic IK for limbs: shoulder-elbow-hand, hip-knee-foot, with a pole target for the bend direction |
| `CCDIK3D`, `FABRIK3D`, `JacobianIK3D` (all `IterateIK3D`) | iterative IK for chains of any length (tails, tentacles, spines) |
| `SplineIK3D` | makes a bone chain follow a `Path3D` curve |
| `SpringBoneSimulator3D` | jiggle physics for hair, tails, clothes, with collision spheres/capsules/planes (`SpringBoneCollision3D`) |
| `BoneConstraint3D` family (`CopyTransformModifier3D`, `AimModifier3D`, `ConvertTransformModifier3D`) | copy or convert transforms between bones |
| `BoneTwistDisperser3D` | spreads a twist along a chain (forearm twist) |
| `LimitAngularVelocityModifier3D` | limits how fast bones may rotate |
| `RetargetModifier3D` | applies the pose of one skeleton to another with different proportions; 4.8 adds `copy_bone_skin_scale` |
| `PhysicalBoneSimulator3D` | ragdolls with `PhysicalBone3D` ([guide 06](06-physics.md)) |
| `XRBodyModifier3D`, `XRHandModifier3D` | drive a skeleton from XR body and hand tracking |
| `BoneSpaceAdjuster3D` (**new in 4.8**) | scales bones in their own space, either as skin scale (only the mesh around the bone) or as pose scale |
| `SkeletonIK3D` | the old IK node, kept for compatibility; prefer the classes above |

You can write your own modifier by extending `SkeletonModifier3D` and overriding `_process_modification_with_delta(delta)`.

### New in 4.8: bone skin scale

Scaling a bone's **pose** scales everything below it: scale the upper arm by 2 and the forearm and hand become twice as far away and twice as big. Often you want something else: a thicker arm, a bigger head, a muscular build, without changing where the child bones are. 4.8 adds a per-bone **skin scale** (`Skeleton3D.set_bone_skin_scale()`/`get_bone_skin_scale()`): it scales only the skinning of that bone (the vertices it deforms), not the pose hierarchy. `reset_bone_pose()` and `reset_bone_poses()` gained a parameter that says whether to reset skin scale too, and `BoneSpaceAdjuster3D` applies skin (or pose) scales as a modifier, so it can be blended with `influence` and stacked with animation.

A three-bone arm built in code shows the pose/skin distinction, IK, attachments and modifiers:

```gdscript
# file: math/skeleton.gd
extends SceneTree

var skel := Skeleton3D.new()

func hand() -> Vector3:
	return skel.get_bone_global_pose(2).origin.snappedf(0.01)

func _initialize() -> void:
	await process_frame
	root.add_child(skel)
	# Bones: shoulder (root) -> elbow -> hand, each 1 m above its parent at rest.
	for bone_name in ["shoulder", "elbow", "hand"]:
		skel.add_bone(bone_name)
	skel.set_bone_parent(1, 0)
	skel.set_bone_parent(2, 1)
	skel.set_bone_rest(1, Transform3D(Basis.IDENTITY, Vector3(0, 1, 0)))
	skel.set_bone_rest(2, Transform3D(Basis.IDENTITY, Vector3(0, 1, 0)))
	skel.reset_bone_poses()                       # pose = rest
	print("bones: ", skel.get_concatenated_bone_names(), "  hand at rest: ", hand())

	# Posing: rotate the shoulder 90° clockwise (around -Z): the arm points along +X.
	skel.set_bone_pose_rotation(0, Quaternion(Vector3.BACK, deg_to_rad(-90)))
	print("shoulder rotated: hand at ", hand())

	# Pose scale vs skin scale (new in 4.8).
	skel.set_bone_pose_scale(1, Vector3(2, 2, 2))
	print("elbow pose scale 2: hand at ", hand(), "  (children move)")
	skel.set_bone_pose_scale(1, Vector3.ONE)
	skel.set_bone_skin_scale(1, Vector3(2, 2, 2))
	print("elbow skin scale 2: hand at ", hand(), "  (only the skin is scaled)")
	skel.reset_bone_poses(false)
	print("reset_bone_poses(false) keeps skin scale: ", skel.get_bone_skin_scale(1))
	skel.reset_bone_poses(true)
	print("reset_bone_poses(true) resets it:         ", skel.get_bone_skin_scale(1))

	# A BoneAttachment3D follows the (modified) hand.
	var attachment := BoneAttachment3D.new()
	attachment.bone_name = "hand"
	skel.add_child(attachment)

	# Two-bone IK: reach for a target. A straight chain needs a pole to know where to bend.
	var target := Node3D.new()
	root.add_child(target)
	target.global_position = Vector3(1.2, 0.8, 0)
	var pole := Node3D.new()
	root.add_child(pole)
	pole.global_position = Vector3(0, 1, 2)       # bend the elbow toward +Z
	var ik := TwoBoneIK3D.new()
	skel.add_child(ik)
	ik.setting_count = 1
	ik.set_root_bone_name(0, "shoulder")
	ik.set_middle_bone_name(0, "elbow")
	ik.set_end_bone_name(0, "hand")
	ik.set_target_node(0, ik.get_path_to(target))
	ik.set_pole_node(0, ik.get_path_to(pole))
	ik.modification_processed.connect(func() -> void:
		print("  during modification: hand at ", hand()), CONNECT_ONE_SHOT)
	for i in 3:
		await process_frame
	print("after the frame: get_bone_global_pose() hand ", hand(),
		", attachment at ", attachment.global_position.snappedf(0.01))
	ik.active = false

	# BoneSpaceAdjuster3D: scale the elbow along its length, as pose scale this time.
	var adjuster := BoneSpaceAdjuster3D.new()
	skel.add_child(adjuster)
	adjuster.setting_size = 1
	adjuster.set_bone_name(0, "elbow")
	adjuster.set_bone_scale(0, Vector3(1, 3, 1))
	var seen := {}                                # last hand position seen during modification
	adjuster.modification_processed.connect(func() -> void: seen["hand"] = hand())
	await process_frame
	await process_frame
	print("adjuster, skin scale: hand at ", seen["hand"])
	adjuster.use_bone_skin_scale_for_all_bones = false
	adjuster.set_use_bone_skin_scale(0, false)
	await process_frame
	await process_frame
	print("adjuster, pose scale: hand at ", seen["hand"])
	quit()
```

```console
$ cd math
$ godot --headless --no-header --script skeleton.gd
bones: shoulder,elbow,hand  hand at rest: (0.0, 2.0, 0.0)
shoulder rotated: hand at (2.0, 0.0, 0.0)
elbow pose scale 2: hand at (3.0, 0.0, 0.0)  (children move)
elbow skin scale 2: hand at (2.0, 0.0, 0.0)  (only the skin is scaled)
reset_bone_poses(false) keeps skin scale: (2.0, 2.0, 2.0)
reset_bone_poses(true) resets it:         (1.0, 1.0, 1.0)
  during modification: hand at (1.2, 0.8, 0.0)
after the frame: get_bone_global_pose() hand (0.0, 2.0, 0.0), attachment at (1.2, 0.8, 0.0)
adjuster, skin scale: hand at (0.0, 2.0, 0.0)
adjuster, pose scale: hand at (0.0, 4.0, 0.0)
```

Four things to notice:

1. Pose scale on the elbow pushed the hand from x = 2 to x = 3 (the forearm became 2 m long); skin scale left it at x = 2, because it only changes how the mesh around the elbow bone is deformed.
2. Modifier results are **temporary**. During `modification_processed` (and in `skeleton_updated`, and for `BoneAttachment3D`) the hand is at the IK target; after the frame, `get_bone_global_pose()` returns the pose *before* modifiers again, because the skeleton restores the animated pose so that the next frame's animation and modifiers start from a clean state. Read modified poses in those signals or through a `BoneAttachment3D`.
3. Without a pole, a perfectly straight chain gives the IK no bend direction and it does nothing; real rigs have a slightly bent rest pose, but set a pole anyway to control which way the knee or elbow points.
4. `BoneSpaceAdjuster3D` in skin-scale mode (the default) does not move the hand; switched to pose scale, the 3× longer forearm puts the hand at y = 4.

## 23. Trail3D and LineBase3D (new in 4.8)

**`Trail3D`** draws a ribbon that follows its node through space: sword swings, tire marks, magic projectiles, comet tails. Before 4.8 you built this with `GPUParticles3D` trails or by rebuilding an `ImmediateMesh` every frame. `Trail3D` inherits the new abstract class **`LineBase3D`** (a `GeometryInstance3D`), which holds what line-based effects share: how the strip faces the camera, how UVs tile, and the material mode.

The trail records the global position of its node as it moves, adding a section every `min_section_length` meters, and drops old sections according to `limit_mode`:

| Property | Default | Meaning |
|---|---|---|
| `emitting` | `true` | record new points; set `false` to let the trail fade out, `clear()` to remove it |
| `limit_mode` | `LIMIT_MODE_LIFETIME` | `LIFETIME`: points die after `lifetime` seconds; `MAX_LENGTH`: the trail is at most `max_length` meters long |
| `lifetime` | `0.2` | seconds (lifetime mode) |
| `max_length` | `5.0` | meters (max-length mode) |
| `min_section_length` | `0.2` | distance between recorded points: smaller is smoother and costs more vertices |
| `width`, `width_curve` | `0.3`, none | ribbon width, and a `Curve` along the trail: 0 is the head (at the node, newest), 1 the oldest end |
| `color`, `color_gradient` | white, none | color, and a `Gradient` along the trail (same direction: offset 0 at the node) |
| `mesh_alignment` | `MESH_ALIGNMENT_BILLBOARD` | `BILLBOARD` turns the ribbon toward the camera; `LOCAL` keeps it in the node's local plane (a blade's edge) |
| `tiling_mode`, `tiling_multiplier` | `TILING_MODE_TILE`, `1.0` | `STRETCH` maps the texture once along the whole trail; `TILE` repeats it per meter |
| `pin_uv` | `false` | world-space UV pinning: the texture stays fixed in the world instead of sliding along the trail |
| `material_mode` | `MATERIAL_MODE_MIX` | `MIX` (alpha blend), `ADD` (additive, for glowing effects), `CUSTOM` (use `material`, a `ShaderMaterial`) |

`get_current_length()` returns the current length in meters. Custom trail shaders (scrolling noise, distortion, soft edges) are covered in [guide 08](08-shaders-and-vfx.md).

Two glowing orbs with trails, one limited by lifetime and one by length:

```gdscript
# file: render/trails.gd
extends Node3D

var time := 0.0
var orb_a := Node3D.new()
var orb_b := Node3D.new()
var trail_a := Trail3D.new()
var trail_b := Trail3D.new()

func _ready() -> void:
	for orb in [orb_a, orb_b]:
		var ball := MeshInstance3D.new()
		var sphere := SphereMesh.new()
		sphere.radius = 0.12
		sphere.height = 0.24
		ball.mesh = sphere
		var glow := StandardMaterial3D.new()
		glow.emission_enabled = true
		glow.emission = Color(1.0, 0.7, 0.3) if orb == orb_a else Color(0.3, 0.7, 1.0)
		glow.emission_energy_multiplier = 8.0
		ball.material_override = glow
		orb.add_child(ball)
		add_child(orb)

	# Orange: lifetime mode, tapering width, fading color.
	trail_a.lifetime = 1.2
	trail_a.width = 0.3
	trail_a.min_section_length = 0.05
	var taper := Curve.new()
	taper.add_point(Vector2(0, 1))   # 0 = the head, at the node: full width
	taper.add_point(Vector2(1, 0))   # 1 = the oldest end: zero width
	trail_a.width_curve = taper
	var fire := Gradient.new()
	fire.set_color(0, Color(1.0, 0.85, 0.3, 1.0))   # head: bright yellow
	fire.set_color(1, Color(1.0, 0.2, 0.05, 0.0))   # oldest end: transparent red
	trail_a.color_gradient = fire
	trail_a.material_mode = LineBase3D.MATERIAL_MODE_ADD
	orb_a.add_child(trail_a)

	# Blue: a fixed length of 4 m, constant width.
	trail_b.limit_mode = Trail3D.LIMIT_MODE_MAX_LENGTH
	trail_b.max_length = 4.0
	trail_b.width = 0.12
	trail_b.min_section_length = 0.05
	trail_b.color = Color(0.3, 0.7, 1.0, 0.9)
	trail_b.material_mode = LineBase3D.MATERIAL_MODE_ADD
	orb_b.add_child(trail_b)

	var ground := MeshInstance3D.new()
	var plane := PlaneMesh.new()
	plane.size = Vector2(12, 12)
	ground.mesh = plane
	ground.position.y = -1.0
	add_child(ground)
	var env := Environment.new()
	env.background_mode = Environment.BG_COLOR
	env.background_color = Color(0.02, 0.02, 0.05)
	env.ambient_light_source = Environment.AMBIENT_SOURCE_COLOR
	env.ambient_light_color = Color(0.08, 0.08, 0.12)
	env.glow_enabled = true
	env.tonemap_mode = Environment.TONE_MAPPER_AGX
	var world_env := WorldEnvironment.new()
	world_env.environment = env
	add_child(world_env)
	var cam := Camera3D.new()
	add_child(cam)
	cam.look_at_from_position(Vector3(0, 3.0, 5.0), Vector3(0, -0.2, 0))

func _process(delta: float) -> void:
	time += delta
	orb_a.position = Vector3(cos(time * 2.5) * 2.0, sin(time * 5.0) * 0.4, sin(time * 2.5) * 1.5)
	orb_b.position = Vector3(sin(time * 1.7) * 2.5, 0.6 + cos(time * 3.4) * 0.3, cos(time * 1.7) * 1.2)
	if Engine.get_process_frames() % 60 == 0:
		print("t=%.0f s  orange %.2f m  blue %.2f m" % [time, trail_a.get_current_length(), trail_b.get_current_length()])
```

```ini
; file: render/trails.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://trails.gd" id="1"]

[node name="Trails" type="Node3D"]
script = ExtResource("1")
```

`--fixed-fps 60` makes every frame advance exactly 1/60 s, so the run (and the picture) is the same every time:

```console
$ godot --no-header --path render trails.tscn --fixed-fps 60 -- --shot=07-trail.png --frames=200
t=0 s  orange 0.00 m  blue 0.00 m
t=1 s  orange 4.65 m  blue 4.00 m
t=2 s  orange 5.52 m  blue 4.00 m
t=3 s  orange 5.51 m  blue 4.00 m
saved shots/07-trail.png (800, 450)
```

![Two glowing orbs leaving trails: an orange tapering trail and a thin blue one of constant length](images/07-trail.png)

The orange trail keeps 1.2 s of motion, so its length depends on speed; the blue one is capped at 4 m whatever the speed. Points are recorded in **world space**: when the orb turns, the old part of the trail stays where it was, which is exactly what a trail should do (and why moving the trail's parent does not drag the whole trail along).

## 24. Texture streaming (new in 4.8)

Big games have more texture data than fits in video memory. **Texture mip streaming** keeps only the mipmap levels that are needed resident on the GPU and loads the others on demand, in the Forward+ and Mobile renderers:

- Enable `rendering/textures/streaming/enabled` in the project settings (off by default; changing it needs a restart).
- Import textures as **`StreamedTexture2D`**: in the Import dock, *Import As: StreamedTexture2D* (importer `streamed_texture_2d`, `ResourceImporterStreamedTexture`, which writes `.stex` files). Its options are the VRAM compression ones plus `streaming/min_lod_override` and `streaming/max_lod_override`.
- Tune globally with the project settings `rendering/textures/streaming/min_lod` and `max_lod` (how many mip levels may be dropped at least/at most; defaults 0 and 3), `inactivity_decay_rate_ms` (default 5000: how long a texture must go unused before it loses a level), `max_ops_per_second` (default 200) and `memory_budget_enabled`/`memory_budget_mb` (default off/512).
- At runtime the **`TextureStreaming`** singleton has `min_lod_override`, `max_lod_override`, `memory_budget_mb_override`, `get_memory_budget_bytes_used()`, `flush_texture_streaming()` and the `flush_completed` signal. The performance monitor `Performance.RENDER_STREAMING_TEXTURE_MEM_USED` reports the memory in use.
- The 3D viewport's new **Textures** menu shows streaming state in the editor.

A texture that is drawn stays at full resolution; one that has not been drawn for a while decays one mip level per `inactivity_decay_rate_ms`, down to `max_lod` levels; when it is drawn again it streams back in. This test shows the decay of a 1024×1024 texture on a plane that is hidden for 12 seconds:

```ini
; file: streaming/project.godot
config_version=5

[application]
config/name="G07 Streaming"
run/main_scene="res://streaming.tscn"

[rendering]
textures/streaming/enabled=true
```

```gdscript
# file: streaming/make_texture.gd
extends SceneTree

func _initialize() -> void:
	var img := Image.create(1024, 1024, false, Image.FORMAT_RGB8)
	for y in 16:
		for x in 16:
			img.fill_rect(Rect2i(x * 64, y * 64, 64, 64),
				Color(0.7, 0.3, 0.2) if (x + y) % 2 == 0 else Color(0.85, 0.8, 0.7))
	img.save_png("res://checker.png")
	quit()
```

```gdscript
# file: streaming/streaming.gd
extends Node3D

func streamed_bytes() -> int:
	return int(Performance.get_monitor(Performance.RENDER_STREAMING_TEXTURE_MEM_USED))

func wait(seconds: float) -> void:
	await get_tree().create_timer(seconds).timeout

func _ready() -> void:
	var texture: Texture2D = load("res://checker.png")
	print("loaded as ", texture.get_class(), " ", texture.get_size())
	var plane := MeshInstance3D.new()
	plane.mesh = PlaneMesh.new()
	var material := StandardMaterial3D.new()
	material.albedo_texture = texture
	plane.material_override = material
	add_child(plane)
	var cam := Camera3D.new()
	add_child(cam)
	cam.look_at_from_position(Vector3(0, 0.5, 1), Vector3.ZERO)

	await wait(1.0)
	print("visible:        ", streamed_bytes(), " bytes")
	plane.visible = false
	await wait(3.0)
	print("hidden for 3 s: ", streamed_bytes())
	await wait(4.0)
	print("hidden for 7 s: ", streamed_bytes())
	await wait(5.0)
	print("hidden for 12 s: ", streamed_bytes())
	plane.visible = true
	await wait(1.5)
	print("visible again:  ", streamed_bytes())
	TextureStreaming.min_lod_override = 3      # always drop the 3 largest levels
	await wait(1.5)
	print("min_lod_override = 3: ", streamed_bytes())
	get_tree().quit()
```

```ini
; file: streaming/streaming.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://streaming.gd" id="1"]

[node name="Streaming" type="Node3D"]
script = ExtResource("1")
```

```console
$ cd streaming
$ godot --headless --no-header --script make_texture.gd
$ printf '[remap]\n\nimporter="streamed_texture_2d"\n' > checker.png.import
$ (godot --headless --no-header --import; true) >/dev/null 2>&1
$ grep -E '^(importer|type)=' checker.png.import
importer="streamed_texture_2d"
type="StreamedTexture2D"
$ godot --no-header --path .
loaded as StreamedTexture2D (1024.0, 1024.0)
visible:        699064 bytes
hidden for 3 s: 699064
hidden for 7 s: 174776
hidden for 12 s: 43704
visible again:  699064
min_lod_override = 3: 10936
```

Writing a minimal `.import` file that names the importer, before the first import, is how you choose an importer without the editor; Godot fills in the default options. The numbers: 699 064 bytes is the full mip chain of a 1024×1024 texture in S3TC/BC1 compression (512 KiB for the top level plus a third for the mipmaps). After 5 s unseen it drops to the 512×512 chain (174 776), after 10 s to 256×256 (43 704), and it streams back to full resolution as soon as it is visible again. Streaming does not help textures that are always on screen; it helps open worlds and large levels where most textures are out of view most of the time.

## 25. The three renderers compared

Godot 4 has three renderers (*rendering methods*), chosen per project in `rendering/renderer/rendering_method` (with `.mobile` and `.web` overrides) or for one run with `--rendering-method`:

- **Forward+** (`forward_plus`): clustered forward rendering on Vulkan, Direct3D 12 or Metal. All features. Desktop and consoles.
- **Mobile** (`mobile`): a simpler forward renderer on the same `RenderingDevice` backends, tuned for tile-based mobile GPUs (fewer passes, lower precision). Most features, not the expensive ones.
- **Compatibility** (`gl_compatibility`): OpenGL 3.3 / OpenGL ES 3.0 / WebGL 2. Runs on old hardware and on the Web. LDR color, fewer effects, but the fastest on low-end devices.

The comparison below is from the official *Overview of renderers* page (the `latest` documentation, which describes 4.8) plus the 4.8 changes checked in this guide:

| Feature | Compatibility | Mobile | Forward+ |
|---|---|---|---|
| Lighting | single-pass forward (multi-pass for shadowed lights) | single-pass forward | clustered forward |
| Omni/spot lights | 8 per mesh (adjustable) | 8 per mesh, 256 per view | 512 per cluster (adjustable) |
| Directional lights | 8 | 8 | 8 |
| Soft shadows from light size (PCSS) | no | omni/spot | all |
| Light projector textures | no | yes | yes |
| Contact shadows (4.8) | no | no | directional lights |
| Reflection probes | 2 per mesh | 8 per mesh | up to 256 in view |
| LightmapGI | renders baked lightmaps (baking needs Forward+/Mobile) | yes | yes |
| VoxelGI, SDFGI, SSIL, SSR | no | no | yes |
| SSAO | yes | no | yes |
| Volumetric fog | no | no | yes |
| Fog, glow, tonemapping, adjustments | yes | yes | yes |
| Depth of field, auto exposure | no | yes | yes |
| Decals | yes, **new in 4.8** (64 per view, 8 per surface) | yes (8 per surface) | yes (clustered) |
| Subsurface scattering | no | no | yes |
| Texture streaming (4.8) | no | yes | yes |
| MSAA 3D / TAA / FSR2 / FXAA / SMAA | MSAA only | MSAA, FXAA, SMAA | all |
| Particle trails, particle SDF collision | no | yes | yes |
| `CompositorEffect`, compute shaders, `RenderingDevice` | no | yes | yes |
| Color buffer | RGBA8 (LDR) | RGB10A2 | RGBA16F (HDR) |
| Depth buffer | 24-bit | 24-bit, reverse Z | 32-bit, reverse Z |

Unsupported features are ignored, not errors: an `Environment` with SSR enabled simply has no SSR in Mobile. That makes it easy to share scenes, but it also means a project can look very different on another renderer. Test on the renderer you ship with.

Which to pick: Forward+ for desktop 3D that wants modern visuals; Mobile for phones, standalone VR headsets and weaker desktops; Compatibility for the Web, very old GPUs, and 2D or simple 3D. The choice can be made per platform with the `.mobile` and `.web` overrides of `rendering/renderer/rendering_method`. A script can check which one is running:

```gdscript
# file: render/which_renderer.gd
extends SceneTree

func _initialize() -> void:
	print("rendering method: ", RenderingServer.get_current_rendering_method())
	print("rendering driver: ", RenderingServer.get_current_rendering_driver_name())
	print("RenderingDevice available: ", RenderingServer.get_rendering_device() != null)
	quit()
```

```console
$ cd render
$ godot --no-header --script which_renderer.gd
rendering method: forward_plus
rendering driver: vulkan
RenderingDevice available: true
$ godot --no-header --rendering-method mobile --script which_renderer.gd
rendering method: mobile
rendering driver: vulkan
RenderingDevice available: true
$ godot --no-header --rendering-method gl_compatibility --script which_renderer.gd
WARNING: Could not set V-Sync mode, as changing V-Sync mode is not supported by the graphics driver.
     at: set_use_vsync (platform/linuxbsd/x11/gl_manager_x11.cpp:372)
rendering method: gl_compatibility
rendering driver: opengl3
RenderingDevice available: false
$ godot --headless --no-header --script which_renderer.gd
rendering method: forward_plus
rendering driver: vulkan
RenderingDevice available: false
```

With `--headless` the method and driver names still report the project's configuration (`forward_plus`, `vulkan`), but no `RenderingDevice` exists: the display server is headless and a dummy rasterizer accepts every call and draws nothing. That is why the headless examples in this guide can create meshes and materials, and why a check for "is anything really drawn?" should test `DisplayServer.get_name() == "headless"` rather than the rendering method.

## 26. RenderingServer direct use

Nodes are convenient, but each `MeshInstance3D` is an `Object` with a place in the scene tree, notifications, a transform cache and properties. For tens of thousands of simple objects (debris, bullets, a voxel world), you can skip the nodes and talk to the **`RenderingServer`** directly. Everything there is addressed by **RIDs** (resource IDs: opaque handles to server-side data):

- `get_world_3d().scenario`: the server-side 3D world your nodes live in;
- `mesh.get_rid()`, `material.get_rid()`: the server data behind resources;
- `RenderingServer.instance_create2(base, scenario)`: a visible instance of a base (a mesh, a light, a multimesh…) in a scenario;
- `instance_set_transform()`, `instance_set_visible()`, `instance_geometry_set_material_override()`…;
- `RenderingServer.free_rid(rid)`: you own what you create and must free it. Freeing is not automatic: a leaked RID is reported at exit.

The rules: keep a reference to the `Mesh` resource (if it is freed, the RID becomes invalid), free your RIDs before the scenario goes away, and call the server from the main thread unless you know the method is thread-safe. The `PhysicsServer3D` works the same way for bodies and shapes.

```gdscript
# file: render/server_instances.gd
extends Node3D

var mesh := BoxMesh.new()            # the resource must outlive the instances
var instances: Array[RID] = []

func _ready() -> void:
	mesh.size = Vector3(0.4, 0.4, 0.4)
	var scenario := get_world_3d().scenario
	var start := Time.get_ticks_usec()
	for x in 100:
		for z in 100:
			var rid := RenderingServer.instance_create2(mesh.get_rid(), scenario)
			RenderingServer.instance_set_transform(rid, Transform3D(Basis.IDENTITY, Vector3(x - 50, 0, -z - 2)))
			instances.append(rid)
	var server_us := Time.get_ticks_usec() - start

	start = Time.get_ticks_usec()
	var holder := Node3D.new()
	add_child(holder)
	for x in 100:
		for z in 100:
			var mi := MeshInstance3D.new()
			mi.mesh = mesh
			mi.position = Vector3(x - 50, 1, -z - 2)
			holder.add_child(mi)
	var node_us := Time.get_ticks_usec() - start
	print("10000 server instances: faster than 10000 MeshInstance3D nodes? ", server_us < node_us)
	print("speed-up at least 2x: ", node_us > 2 * server_us)

	var cam := Camera3D.new()
	add_child(cam)
	cam.position = Vector3(0, 3, 4)
	for i in 3:
		await get_tree().process_frame
	await RenderingServer.frame_post_draw
	print("objects drawn: ", RenderingServer.get_rendering_info(RenderingServer.RENDERING_INFO_TOTAL_OBJECTS_IN_FRAME))
	holder.queue_free()
	get_tree().quit()

func _exit_tree() -> void:
	for rid in instances:
		RenderingServer.free_rid(rid)
	print("freed ", instances.size(), " instances")
```

```ini
; file: render/server_instances.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://server_instances.gd" id="1"]

[node name="ServerInstances" type="Node3D"]
script = ExtResource("1")
```

```console
$ godot --no-header --path render server_instances.tscn
10000 server instances: faster than 10000 MeshInstance3D nodes? true
speed-up at least 2x: true
objects drawn: 17414
freed 10000 instances
```

The objects-drawn count is lower than 20 000 because frustum culling works for server instances just like for nodes. Creating instances on the server avoids the node overhead entirely, but you also give up everything nodes provide: no editor, no scene saving, no `visible` inheritance, no physics. In practice, try `MultiMesh` first ([section 8](#8-multimeshinstance3d-thousands-of-copies)): one instance for thousands of copies is cheaper still. Use direct server instances when objects need individual materials, culling, shadows settings or lifetimes, in numbers where nodes become the bottleneck.

## 27. XR basics

Godot supports virtual, augmented and mixed reality (*XR*) mainly through **OpenXR**, the cross-vendor standard (Meta Quest, Pico, Valve Index and SteamVR headsets, Windows Mixed Reality, Magic Leap, Android XR…), plus WebXR in browsers and, new in 4.8, Apple **visionOS**. None of this was run for this guide: it needs a headset.

The building blocks:

- **`XRServer`** and **`XRInterface`**: the server knows the interfaces (`OpenXRInterface`, `WebXRInterface`, `MobileVRInterface`, visionOS) and the tracked devices (trackers).
- **`XROrigin3D`**: the center of the tracked play space. Moving it moves the player (locomotion); 1 unit is 1 real meter, which is why getting scale right matters in VR.
- **`XRCamera3D`**: a child of the origin, positioned every frame from head tracking. It renders both eyes (stereo, with multiview where supported). 4.8 adds a `tracker` property to bind it to a specific tracker.
- **`XRController3D`**: a child of the origin for each hand controller (`tracker = &"left_hand"`, `&"right_hand"`), with button and axis signals through the OpenXR action map.
- **`XRAnchor3D`**, `XRNode3D`, `XRBodyModifier3D`, `XRHandModifier3D` (hand and body tracking to skeletons), `OpenXRCompositionLayer*` (crisp quads and cylinders for UI).

The minimum setup: enable `xr/openxr/enabled` and `xr/shaders/enabled` in the project settings (the editor needs a restart), build `XROrigin3D` → `XRCamera3D` (+ two `XRController3D`), and turn XR on for the main viewport:

```gdscript
# Not run here: needs an XR runtime and a headset.
extends Node3D

func _ready() -> void:
	var xr_interface := XRServer.find_interface("OpenXR")
	if xr_interface and xr_interface.is_initialized():
		DisplayServer.window_set_vsync_mode(DisplayServer.VSYNC_DISABLED)   # the headset paces frames
		get_viewport().use_xr = true
	else:
		push_warning("OpenXR not available; running on the flat screen")
```

Exporting to standalone headsets (Quest and other Android-based devices) uses the Android export with the vendor plugin from the *Godot OpenXR Vendors* plugin and the Mobile renderer ([guide 14](14-export-debugging-performance-and-testing.md)).

**New in 4.8 for XR:**

- **visionOS**: a new platform module with its own settings (`xr/visionos/enable_hand_tracking`, `enable_controller_tracking`, `upper_limb_visibility`, `persistent_system_overlays`, `dynamic_render_quality/*`).
- **XREAL Aura** glasses supported through OpenXR.
- **Foveated inset rendering**: `OpenXRFoveatedInsetViewport` (a `SubViewport`) renders a high-resolution inset where the eye looks, on runtimes that support it; `xr/openxr/create_default_foveated_inset_viewport` creates one automatically. Classic foveated rendering settings remain (`xr/openxr/foveation_level`, `foveation_dynamic`, `foveation_eye_tracked`).
- **WebXR** falls back to rendering without multiview when the browser lacks WebXR layers; `WebXRInterface.disable_webxr_layers` forces that path.
- OpenXR **spatial containers** (`OpenXRSpatialContainer*` classes, `xr/openxr/extensions/spatial_container/*`) and reorganized spatial-entity marker tracking settings.
- An experimental multi-layer projection camera (`RenderingServer.camera_set_xr_projections()`), and `XRServer.get_camera_projections()`/`get_camera_offsets()` for devices that need several projections.

The official XR documentation (linked at the end) walks through setting up a first VR project, the action map, passthrough and hand tracking.

## 28. Legacy you will still see

Tutorials, forum answers and older projects use names from Godot 3 or early 4.x. What they mean today:

| You see | Today (4.8) | Notes |
|---|---|---|
| `Spatial`, `MeshInstance`, `Camera`, `Skeleton`… | `Node3D`, `MeshInstance3D`, `Camera3D`, `Skeleton3D` | Godot 4.0 added the `3D` suffix |
| `translation`, `global_translation` | `position`, `global_position` | renamed in 4.0 |
| `Transform`, `Quat` | `Transform3D`, `Quaternion` | |
| `basis.xform(v)`, `xform_inv(v)` | `basis * v`, `v * basis` (or `basis.inverse() * v`) | `xform` methods were removed in 4.0 |
| `SpatialMaterial` | `StandardMaterial3D` / `ORMMaterial3D` | |
| `GIProbe`, `BakedLightmap` | `VoxelGI`, `LightmapGI` | |
| `CPUParticles`, `Particles` | `CPUParticles3D`, `GPUParticles3D` | [guide 08](08-shaders-and-vfx.md) |
| `ImmediateGeometry` | `ImmediateMesh` in a `MeshInstance3D` | |
| `Environment.ss_reflections_*`, `ssao_*` with blur settings | `ssr_*`, `ssao_*` | many effects were rewritten in 4.0 |
| `SkeletonIK` / `SkeletonIK3D` | `TwoBoneIK3D`, `CCDIK3D`, `FABRIK3D`, `JacobianIK3D`, `SplineIK3D` | the old node still exists for compatibility |
| `Skeleton3D.set_bone_global_pose_override()` | a `SkeletonModifier3D` | since 4.3 modifiers are the way to change poses after animation |
| `Node3D._enter_world()`, `_exit_world()` | `NOTIFICATION_ENTER_WORLD`, `NOTIFICATION_EXIT_WORLD` in `_notification()` | **removed in 4.8** |
| `reset_bone_pose(bone)`, `reset_bone_poses()` | the same with an optional `reset_bone_skin_scale` argument | signature changed in 4.8 |
| CSG built with the old internal algorithm | CSG built with *manifold* (4.4) | non-manifold `CSGMesh3D` inputs now fail instead of producing broken geometry |
| `Image.compress(…, astc_format)` | `Image.compress(…, profile)` with `COMPRESS_PROFILE_*` | breaking change in 4.8 |
| FBX imported through FBX2glTF | native ufbx importer (4.3) | the converter path remains optional |

## 29. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Comparing vectors or transforms with `==` | a check that should be true is false after some math | use `is_equal_approx()` ([section 2](#2-vectors)) |
| Matrix multiplication in the wrong order | an object rotates around the wrong axis or orbits instead of spinning | `A * B` applies `B` first; `rotate()` is parent space, `rotate_object_local()` is local ([section 6](#6-node3d-in-practice-local-and-global)) |
| Storing and interpolating rotations as Euler angles | wobbly interpolation, sudden flips, gimbal lock at ±90° | use `Quaternion.slerp()` or `Transform3D.interpolate_with()` ([section 4](#4-quaternions)) |
| `Quaternion(axis, angle)` with an axis that is not unit length | `ERROR: The axis Vector3 (...) must be normalized.` and an identity rotation | `axis.normalized()` |
| Using `inverse()` on a scaled transform | wrong positions after converting back to local space | `affine_inverse()` |
| Calling `look_at()` before the node is in the tree, or at its own position | `ERROR: Node not inside tree...` / `look_at() failed` | call it after `add_child()`; check the distance first ([section 1](#1-3d-in-godot-at-a-glance) and [section 6](#6-node3d-in-practice-local-and-global)) |
| `look_at()` straight up or down with `UP` as the up vector | warning about colinear vectors, the object spins around its axis | pass another up vector when looking vertically |
| A glTF character faces away from where it should look | the model walks backwards | `look_at(target, Vector3.UP, true)` (model front is `+Z`) |
| Vertex colors in sRGB without `vertex_color_is_srgb` | washed-out, almost white colors | set `vertex_color_is_srgb = true` ([section 8](#8-multimeshinstance3d-thousands-of-copies)) |
| Changing a shared material for one object | all objects using it change | `duplicate()`, `resource_local_to_scene`, or instance uniforms ([section 10](#10-materials-standardmaterial3d-and-ormmaterial3d)) |
| `TRANSPARENCY_ALPHA` used for foliage or fences | sorting errors, no proper shadows, overdraw | alpha scissor or alpha hash |
| Two transparent objects drawn in the wrong order | the far one appears in front | `sorting_offset` or `render_priority` |
| Setting `MultiMesh.use_colors` after `instance_count` | colors are ignored or the buffer is cleared | set formats first, then `instance_count` |
| One huge `MultiMesh` for a whole forest | the whole forest is drawn even when one tree is visible | split it into chunks |
| Editing an imported scene in place | changes lost on reimport | inherited scene, import options or a post-import script ([section 9](#9-importing-3d-scenes-gltf-blender-fbx)) |
| Expecting `-col` suffixes or post-import scripts at runtime with `GLTFDocument` | no collision on runtime-loaded models | runtime loading does no import processing; add it yourself |
| A camera with tiny `near` and huge `far` | z-fighting: surfaces flicker | raise `near`, lower `far` |
| Using `unproject_position()` for points behind the camera | markers appear mirrored on screen | check `is_position_behind()` first |
| Shadow acne or detached ("peter panning") shadows | stripes on lit surfaces / floating objects | tune `shadow_bias` and `shadow_normal_bias`; lower `directional_shadow_max_distance` for sharper shadows |
| Contact shadows enabled but nothing changes | no difference in the image | they need a directional light with `shadow_enabled`, an `Environment` in the scene, and Forward+ ([section 12](#12-lights-and-shadows)) |
| Effects enabled in an `Environment` but invisible | no SSR, SSIL, volumetric fog… | the renderer does not support them (Mobile, Compatibility): see [section 25](#25-the-three-renderers-compared) |
| Linear tonemapping in a lit scene | bright areas clip to flat white | AgX or Filmic |
| Thin walls with VoxelGI, SDFGI or lightmaps | light leaks through walls | thicker walls, occlusion options, smaller cells |
| Trying to bake `LightmapGI` from a game | there is no `bake()` method | bake in the editor; use `VoxelGI.bake()` for runtime GI |
| Reading bone poses after IK or other modifiers | `get_bone_global_pose()` ignores the modifiers | read inside `modification_processed`/`skeleton_updated`, or use `BoneAttachment3D` ([section 22](#22-skeletons-bones-and-skeleton-modifiers)) |
| Two-bone IK on a perfectly straight chain | the limb does not move | set a pole node or direction |
| Trail3D width curve or gradient reversed | the trail is thick and bright at the old end | offset 0 is at the node (newest), 1 is the oldest end |
| Occlusion culling checked on the first frame | nothing seems culled | it is asynchronous; it also needs the project setting and occluders |
| Freeing a `Mesh` while server instances use its RID | errors or invisible instances | keep a reference to the resource as long as the RIDs live; free RIDs yourself |
| Compatibility-only projects assuming decals work on 4.7 | no decals on the Web in 4.7 | decals in Compatibility need 4.8 |

## 30. Cheat sheet

```gdscript
# --- Math ---
Vector3.UP / RIGHT / FORWARD (0,0,-1) / BACK / MODEL_FRONT (0,0,1)
a.dot(b)  a.cross(b)  a.normalized()  a.length()  a.distance_to(b)  a.direction_to(b)
a.lerp(b, t)  a.slerp(b, t)  a.move_toward(b, d)  a.slide(n)  a.bounce(n)  a.rotated(axis, ang)
a.is_equal_approx(b)  a.signed_angle_to(b, axis)
Basis(axis, angle)  Basis.from_euler(v, EULER_ORDER_YXZ)  b.get_euler()  b.x / b.y / b.z
b.get_scale()  b.orthonormalized()  b.inverse()  b.transposed()  b * v   # columns = local axes
Quaternion(axis, angle)  Quaternion(from_dir, to_dir)  q.slerp(r, t)  q * v  Basis(q)
Transform3D(basis, origin)  t * point  t.basis * dir  t.affine_inverse()  t.inverse()
t.translated(v) / translated_local(v)  t.rotated(axis, a) / rotated_local(axis, a)
t.looking_at(target, up, use_model_front)  a.interpolate_with(b, w)
child.global_transform == parent.global_transform * child.transform

# --- Node3D ---
position / rotation / rotation_degrees / scale / basis / quaternion / transform
global_position / global_rotation / global_basis / global_transform
translate(v)  global_translate(v)  rotate(axis, a)  rotate_x/y/z(a)  rotate_object_local(axis, a)
look_at(target, up, use_model_front)  look_at_from_position(pos, target)
to_local(p)  to_global(p)  top_level = true  set_notify_transform(true)
-basis.z = forward    weight = 1.0 - exp(-speed * delta)

# --- Meshes ---
var st := SurfaceTool.new(); st.begin(Mesh.PRIMITIVE_TRIANGLES)
st.set_color(c); st.set_uv(uv); st.add_vertex(v)     # attributes BEFORE add_vertex
st.index(); st.generate_normals(); st.generate_tangents(); var mesh := st.commit()
arrays.resize(Mesh.ARRAY_MAX); arrays[Mesh.ARRAY_VERTEX] = verts; mesh.add_surface_from_arrays(...)
# front faces are clockwise as seen by the camera
mm.use_colors = true; mm.instance_count = N; mm.set_instance_transform(i, t)

# --- Materials ---
mat.albedo_color  metallic  roughness  emission_enabled/emission/emission_energy_multiplier
mat.transparency = BaseMaterial3D.TRANSPARENCY_ALPHA_SCISSOR   # prefer over ALPHA
mat.particles_anim_enabled = true                             # 4.8
material_override > surface_material_override/N > mesh material; material_overlay; next_pass

# --- Camera ---
cam.project_ray_origin(mouse)  cam.project_ray_normal(mouse)  Plane(UP, 0).intersects_ray(o, d)
cam.unproject_position(p)  cam.is_position_behind(p)  cam.project_position(screen, depth)

# --- Lights / environment ---
light.shadow_enabled  shadow_bias  shadow_normal_bias  light_size  directional_shadow_max_distance
light.shadow_contact_shadows_allow / shadow_contact_shadows_blur            # 4.8, directional
env.tonemap_mode = Environment.TONE_MAPPER_AGX
env.ssao_enabled  ssil_enabled  ssr_enabled  glow_enabled  fog_enabled  volumetric_fog_enabled  sdfgi_enabled
voxel_gi.bake()                     # works at runtime; LightmapGI bakes only in the editor
trail.lifetime / limit_mode / max_length / width_curve / color_gradient   # Trail3D, 4.8
```

```ini
; project.godot settings from this guide
[rendering]
lights_and_shadows/contact_shadow/enabled=true           ; 4.8
lights_and_shadows/contact_shadow/shadow_length=1        ; 0 short, 1 medium, 2 long
lights_and_shadows/multi_bounce_occlusion/enabled=true   ; 4.8, on in new projects
textures/streaming/enabled=true                          ; 4.8
occlusion_culling/use_occlusion_culling=true
mesh_lod/lod_change/threshold_pixels=1.0
renderer/rendering_method="forward_plus"                 ; or "mobile", "gl_compatibility"
```

```console
$ # skip-test (reference only)
$ godot --path proj scene.tscn -- --my-arg                 # run a scene, pass user args
$ godot --headless --path proj --import                    # import assets, then exit
$ godot --path proj --rendering-method gl_compatibility    # try another renderer
$ godot --path proj --rendering-driver opengl3             # or another graphics API
$ godot --path proj --fixed-fps 60                         # deterministic frame time
```

## 31. Official references

- 3D tutorials index: https://docs.godotengine.org/en/stable/tutorials/3d/index.html
- Introduction to 3D: https://docs.godotengine.org/en/stable/tutorials/3d/introduction_to_3d.html
- Vector math: https://docs.godotengine.org/en/stable/tutorials/math/vector_math.html ; matrices and transforms: https://docs.godotengine.org/en/stable/tutorials/math/matrices_and_transforms.html ; using 3D transforms: https://docs.godotengine.org/en/stable/tutorials/3d/using_transforms.html
- Procedural geometry (ArrayMesh, SurfaceTool, ImmediateMesh, MeshDataTool): https://docs.godotengine.org/en/stable/tutorials/3d/procedural_geometry/index.html
- MultiMesh: https://docs.godotengine.org/en/stable/tutorials/performance/using_multimesh.html
- Importing 3D scenes: https://docs.godotengine.org/en/stable/tutorials/assets_pipeline/importing_3d_scenes/index.html ; node type customization (name suffixes): https://docs.godotengine.org/en/stable/tutorials/assets_pipeline/importing_3d_scenes/node_type_customization.html ; import configuration and scripts: https://docs.godotengine.org/en/stable/tutorials/assets_pipeline/importing_3d_scenes/import_configuration.html
- Runtime file loading and saving (glTF at runtime): https://docs.godotengine.org/en/stable/tutorials/io/runtime_file_loading_and_saving.html
- Standard Material 3D: https://docs.godotengine.org/en/stable/tutorials/3d/standard_material_3d.html
- 3D lights and shadows: https://docs.godotengine.org/en/stable/tutorials/3d/lights_and_shadows.html
- Environment and post-processing: https://docs.godotengine.org/en/stable/tutorials/3d/environment_and_post_processing.html ; volumetric fog: https://docs.godotengine.org/en/stable/tutorials/3d/volumetric_fog.html ; high dynamic range: https://docs.godotengine.org/en/stable/tutorials/3d/high_dynamic_range.html ; physical light and camera units: https://docs.godotengine.org/en/stable/tutorials/3d/physical_light_and_camera_units.html
- Global illumination (introduction, LightmapGI, VoxelGI, SDFGI, reflection probes): https://docs.godotengine.org/en/stable/tutorials/3d/global_illumination/index.html
- Decals: https://docs.godotengine.org/en/stable/tutorials/3d/using_decals.html
- CSG: https://docs.godotengine.org/en/stable/tutorials/3d/csg_tools.html
- GridMaps: https://docs.godotengine.org/en/stable/tutorials/3d/using_gridmaps.html
- Mesh LOD: https://docs.godotengine.org/en/stable/tutorials/3d/mesh_lod.html ; visibility ranges: https://docs.godotengine.org/en/stable/tutorials/3d/visibility_ranges.html ; occlusion culling: https://docs.godotengine.org/en/stable/tutorials/3d/occlusion_culling.html
- Overview of renderers: https://docs.godotengine.org/en/latest/tutorials/rendering/renderers.html
- Optimization using Servers: https://docs.godotengine.org/en/stable/tutorials/performance/using_servers.html
- XR: https://docs.godotengine.org/en/stable/tutorials/xr/index.html
- Class reference: `Node3D`, `Transform3D`, `Basis`, `Quaternion`, `Camera3D`, `Light3D`, `Environment`, `BaseMaterial3D`, `Trail3D`, `Skeleton3D`, `RenderingServer` at https://docs.godotengine.org/en/stable/classes/
- Godot 4.8 release notes: https://godotengine.org/releases/4.8/ ; migrating to 4.8: https://docs.godotengine.org/en/latest/tutorials/migrating/upgrading_to_godot_4.8.html
- Companion case study (2D, 4.7.2): [Godot, explained through Burraco](../godot-guide-burraco.md)
