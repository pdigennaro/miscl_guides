# Shaders and visual effects

This guide is about the code that runs on the graphics card. It starts with how a GPU draws a frame, because shaders only make sense once you know what the vertex and fragment stages are and why they run millions of times per frame. Then it covers the Godot shading language completely: the shader types (`canvas_item`, `spatial`, `particles`, `sky`, `fog`, `texture_blit`), render modes, data types, built-in variables per stage, uniforms and their hints, global and per-instance uniforms, varyings, constants, structs, functions and the preprocessor with `.gdshaderinc` includes. A cookbook of 2D and 3D effects follows, with rendered results: dissolve, outline, palette swap, water distortion, hit flash, toon shading, rim light, triplanar mapping, wind, water with depth-based foam, holograms, a sky shader, a fog volume and full-screen post-processing. The last part covers visual shaders (including node groups, new in 4.8), particle systems in depth, `Trail3D` (new in 4.8), `Compositor` effects and compute shaders on `RenderingDevice`, and how Godot compiles and caches shaders.

Materials without code (`StandardMaterial3D`), lights, environments, global illumination and the three renderers are in [guide 07](07-3d-and-rendering.md). 2D nodes such as `Sprite2D`, `Light2D` and `CanvasLayer` are in [guide 05](05-2d.md). Animating shader parameters with `AnimationPlayer` is in [guide 10](10-animation-and-audio.md). GPU profiling is in [guide 14](14-export-debugging-performance-and-testing.md).

> **Every example was run.** Each file starts with a file marker (`// file:` for shaders, `# file:` for GDScript, `; file:` for `project.godot`, `.tscn` and `.tres`, `<!-- file: -->` for SVG). The `console` blocks show the real commands and their real output, produced with Godot **4.8-stable** (`4.8.stable.official.6b1d9928d`) on x86-64 Linux with an NVIDIA RTX 2060 (Vulkan, Forward+ renderer). Unlike most guides of this series, most commands here do **not** use `--headless`: a headless Godot uses a dummy renderer that never compiles a shader and never draws a pixel. They open a small window for a moment, render, save a screenshot or print a result, and quit. The screenshots in this guide were produced by those commands. In outputs, `<any>` marks text that changes between machines and a line `...` stands for lines left out.

## Table of Contents

1. [How a GPU draws a frame](#1-how-a-gpu-draws-a-frame)
2. [Shaders in Godot: files, resources and materials](#2-shaders-in-godot-files-resources-and-materials)
3. [The project for this guide and a first shader](#3-the-project-for-this-guide-and-a-first-shader)
4. [The shading language: types, variables and control flow](#4-the-shading-language-types-variables-and-control-flow)
5. [Functions, structs, constants and the preprocessor](#5-functions-structs-constants-and-the-preprocessor)
6. [Uniforms in depth](#6-uniforms-in-depth)
7. [Varyings and interpolation](#7-varyings-and-interpolation)
8. [Shader types, processor functions and render modes](#8-shader-types-processor-functions-and-render-modes)
9. [Reading the screen, depth and normals](#9-reading-the-screen-depth-and-normals)
10. [Shader errors and debugging](#10-shader-errors-and-debugging)
11. [2D cookbook](#11-2d-cookbook)
12. [3D cookbook](#12-3d-cookbook)
13. [Sky shaders](#13-sky-shaders)
14. [Fog volumes and fog shaders](#14-fog-volumes-and-fog-shaders)
15. [Post-processing](#15-post-processing)
16. [Driving shaders from GDScript](#16-driving-shaders-from-gdscript)
17. [Visual shaders](#17-visual-shaders)
18. [Particles in depth](#18-particles-in-depth)
19. [Trail3D and line effects](#19-trail3d-and-line-effects)
20. [Compositor effects](#20-compositor-effects)
21. [Compute shaders with RenderingDevice](#21-compute-shaders-with-renderingdevice)
22. [Shader compilation, caches and performance](#22-shader-compilation-caches-and-performance)
23. [Common pitfalls](#23-common-pitfalls)
24. [Cheat sheet](#24-cheat-sheet)
25. [Official references](#25-official-references)

---

## 1. How a GPU draws a frame

A **shader** is a small program that runs on the GPU (graphics processing unit). To write good shaders you need a mental model of what the GPU does with them, so this section explains the pipeline before any code.

### CPU and GPU

The CPU runs your game logic: GDScript, physics, the scene tree. Once per frame, Godot's renderer walks the visible objects and sends the GPU a list of **draw calls**. A draw call says: "draw this mesh (a buffer of vertices and triangle indices) with this shader, these textures and these parameter values, into this image". The GPU executes the draw calls in order and writes pixels into a **framebuffer** (an image in video memory). At the end of the frame the framebuffer is shown on the screen.

The GPU is very different from a CPU. A CPU has a few powerful cores that each run their own instruction stream. A GPU has thousands of small cores grouped into units that execute the **same instruction at the same time** on many data items (32 on NVIDIA, a "warp"; 32 or 64 on AMD, a "wavefront"). This is why shaders are written as a function for **one** vertex or **one** pixel: the GPU runs that function for all of them in parallel.

### The pipeline

For each draw call, data flows through fixed stages. Two of them are programmable, and those are the shaders you write:

```text
 vertex buffer ──► VERTEX SHADER ──► primitive assembly ──► rasterizer ──► FRAGMENT SHADER ──► depth test ──► blending ──► framebuffer
 (positions,       runs once per      (groups vertices      (finds the       runs once per      (keep only the  (mix with the
  normals, UVs)    vertex: moves it    into triangles,       pixels each      covered pixel:     nearest          color that is
                   to the screen       clips and culls)      triangle covers, computes its      surface)         already there)
                                                             interpolates     color
                                                             vertex outputs)
```

1. **Vertex shader.** Runs once per vertex. Its main job is to transform the vertex position from the mesh's own space (model space) into **clip space**, the coordinate system the GPU uses for the screen. It can also move vertices (waves, wind, bending) and compute values to pass on to later stages. In Godot this is the `vertex()` function.
2. **Primitive assembly and clipping.** The GPU groups vertices into triangles (or lines or points), throws away triangles outside the view, and **culls** back faces (triangles that face away from the camera) unless told otherwise.
3. **Rasterization.** The rasterizer finds every pixel center covered by a triangle. For each one it creates a **fragment**: a candidate pixel. The values that the vertex shader output for the three corners (color, UV, normal, any custom value) are **interpolated** across the triangle, so each fragment gets a blend of its three corners weighted by its position (barycentric coordinates). Interpolation is perspective-correct by default: values are spread evenly in 3D, not in screen space.
4. **Fragment shader.** Runs once per fragment. It computes the fragment's color and other surface properties: sample textures, compute lighting, decide transparency, or `discard` the fragment. In Godot this is the `fragment()` function. Godot also has a `light()` function: it runs once per fragment **per light** and adds that light's contribution.
5. **Depth test.** In 3D, each pixel has a depth value in a **depth buffer**. A fragment that is farther away than what is already drawn at that pixel is dropped. Opaque objects write their depth so later fragments behind them are rejected.
6. **Blending.** The fragment's color is combined with the color already in the framebuffer: replaced (opaque), mixed by alpha (`blend_mix`), added (`blend_add`), and so on.

Two consequences matter for every shader you write:

- **The fragment shader usually costs the most.** A 1920×1080 screen has about 2 million pixels; a mesh has a few thousand vertices. Work moved from `fragment()` to `vertex()` runs far less often (and is interpolated for free), as long as the value changes smoothly across the triangle.
- **Each invocation is independent.** A fragment cannot read the result of its neighbor in the same draw call, and a vertex cannot see other vertices. Effects that need neighbors (blur, outlines from depth, edge detection) read a **texture** that holds the result of an earlier pass, such as the screen texture or the depth buffer ([section 9](#9-reading-the-screen-depth-and-normals)).

### Coordinate spaces

A 3D vertex goes through several spaces. Godot's built-in variables are named after them, so learn the names once:

| Space | What it is | Matrix that leaves it |
|---|---|---|
| Model (local, object) space | Coordinates as stored in the mesh | `MODEL_MATRIX` (to world) |
| World space | The shared scene coordinates | `VIEW_MATRIX` (to view) |
| View (camera, eye) space | Camera at the origin, looking down **-Z** | `PROJECTION_MATRIX` (to clip) |
| Clip space | 4D homogeneous coordinates (`x, y, z, w`) | the GPU divides by `w` |
| NDC (normalized device coordinates) | `x` and `y` in -1..1; `z` in 0..1 in Godot 4 (Vulkan convention, reversed-Z) | the viewport transform |
| Screen space | Pixels; `FRAGCOORD.xy`; `SCREEN_UV` is the same in 0..1 | |

`MODELVIEW_MATRIX` is `VIEW_MATRIX * MODEL_MATRIX`. In 2D (`canvas_item` shaders) the chain is shorter: local → `MODEL_MATRIX` → canvas (world) → `CANVAS_MATRIX` → screen → `SCREEN_MATRIX` → clip.

### Interpolation, derivatives and quads

The GPU always shades fragments in 2×2 blocks called **quads**. It does this so it can compute **derivatives**: how fast a value changes from one pixel to the next (`dFdx`, `dFdy`, `fwidth`). Texture sampling uses derivatives of the UV to pick the right **mipmap** level (a smaller, pre-filtered copy of the texture) so that distant textures do not shimmer. Two practical results:

- Small triangles are expensive: a triangle that covers one pixel still costs a whole quad (4 fragment invocations).
- Derivatives are undefined inside branches that only some pixels of a quad take. Sampling a texture with mipmaps inside such a branch can produce seams; use `textureLod()` or move the sampling out of the branch.

### Precision

GPU math is 32-bit floating point (`highp`) on desktop. Mobile GPUs also have 16-bit (`mediump`) math that is faster and uses less power, but only has about 3 decimal digits of precision: it is fine for colors, bad for positions and big UV coordinates. Godot defaults to `highp`; you can write `mediump float x;` or `lowp` as a hint, which desktop GPUs ignore. Floating point is never exact: never compare floats with `==`; use a tolerance or `step()`/`smoothstep()`. `TIME` grows forever, and after hours its precision drops (a float has 24 bits of mantissa), so animations that use `sin(TIME * speed)` start to stutter after a few hours; the project setting `rendering/limits/time/time_rollover_secs` (default 3600) wraps `TIME` to limit that.

### Branching and divergence

Because a warp runs one instruction for 32 items, an `if` where some items go one way and some the other makes the warp run **both** sides, with the inactive items masked. That is called **divergence**. A branch on a uniform value (the same for every pixel) is cheap, because all items go the same way. A branch on a per-pixel value costs both sides. Small branches are fine; do not avoid `if` at any cost, but prefer `mix()`, `step()`, `clamp()` and `smoothstep()` for simple selections, because they are branch-free and often clearer.

### Overdraw and transparency

**Overdraw** is when the same pixel is shaded several times in one frame. Opaque objects are sorted front to back, and Godot's Forward+ and Mobile renderers also run a **depth prepass** so that the fragment shader runs only for the visible surface. Transparent objects cannot use this: they are sorted back to front and every layer is shaded and blended. Many large transparent layers (smoke particles, fullscreen fog quads, stacked UI) multiply the fragment cost. Keep transparent particles small, use `alpha_scissor` or `discard` (alpha testing) for foliage instead of real transparency, and prefer `blend_add` for glowing effects (order-independent).

### Shaders, materials and pipelines in Godot terms

- You write shaders in the **Godot shading language**, which looks like GLSL ES 3.0 with some changes (no `main()`, built-in variables in capitals, `uniform` hints, render modes).
- Godot translates your code into GLSL, adds its own code around it (lighting, shadows, fog, the parts that read meshes), and compiles it: to SPIR-V for Vulkan, Direct3D 12 and Metal (through translation) in the Forward+ and Mobile renderers, and to GLSL for OpenGL in the Compatibility renderer.
- A GPU **pipeline** is a compiled shader plus fixed state (blend mode, depth test, cull mode, vertex format). Pipelines are expensive to create, which causes the "first-time stutter" that [section 22](#22-shader-compilation-caches-and-performance) explains (and the ubershaders that fix it since Godot 4.4).

---

## 2. Shaders in Godot: files, resources and materials

Godot separates the **program** from the **values** it uses:

| Thing | Class | File | What it holds |
|---|---|---|---|
| Shader | `Shader` | `.gdshader` (text) | The code. Shared by every material that uses it. |
| Shader include | `ShaderInclude` | `.gdshaderinc` (text) | Code pasted into shaders with `#include`. |
| Shader material | `ShaderMaterial` | inside a `.tscn`, or its own `.tres` | A reference to a `Shader` plus values for its uniforms. |
| Visual shader | `VisualShader` (a `Shader` subclass) | `.tres` | A node graph that generates shader code ([section 17](#17-visual-shaders)). |
| Built-in materials | `StandardMaterial3D`, `ORMMaterial3D`, `CanvasItemMaterial`, `ParticleProcessMaterial`, `PanoramaSkyMaterial`, `ProceduralSkyMaterial`, `PhysicalSkyMaterial`, `FogMaterial`, `BlitMaterial` | `.tres` | Materials whose shader Godot generates from properties. |

A material is assigned to a node, and the node draws with it:

| Where | Property | Notes |
|---|---|---|
| Any 2D node or `Control` | `CanvasItem.material` | `use_parent_material` makes a child reuse its parent's material. |
| A 3D mesh surface | `Mesh.surface_set_material()` / the mesh resource | Shared by every instance of that mesh. |
| One `MeshInstance3D` surface | `surface_material_override/<n>` | Overrides the mesh's material for this instance. |
| Any `GeometryInstance3D` | `material_override` | Replaces all surfaces. |
| Any `GeometryInstance3D` | `material_overlay` | Draws the whole mesh **again** on top with this material (outlines, hit flashes on complex meshes). |
| A material | `next_pass` | Another material drawn after this one on the same geometry (the classic inverted-hull outline). |
| A material | `render_priority` | Sorting order for transparent materials (higher draws later, on top). |

Two facts surprise people:

- **Materials are resources, and resources are shared.** Ten enemies instanced from one scene share one `ShaderMaterial`. Changing `material.set_shader_parameter("flash", 1.0)` on one enemy flashes all ten. Either make the material **local to scene** (`resource_local_to_scene = true`, each instance gets a copy), duplicate it in code, or better, use **instance uniforms** ([section 6](#6-uniforms-in-depth)), which store the value per node without new materials.
- **A `ShaderMaterial` with a different shader is a different pipeline**, and switching pipelines costs CPU and GPU time. Many objects with the same shader and different uniform values are cheaper than many different shaders.

In the editor, you create a shader by selecting a node, clicking its `Material` property, choosing **New ShaderMaterial**, then clicking the material's `Shader` property and choosing **New Shader...** (it asks for the shader type and a file name). Double-clicking a `.gdshader` file opens the **shader editor** at the bottom (in 4.8 the shader editor is a dock and can be made floating). Any `StandardMaterial3D` can be turned into code: right-click the material in the inspector and choose **Convert to ShaderMaterial**; the generated code is a good way to learn how Godot builds its materials.

---

## 3. The project for this guide and a first shader

Most examples of this guide live in one project, `shaders/`. It has a small autoload, `Capture`, that takes a screenshot when you pass `--shot=FILE` after `--` on the command line, so every rendered example can be reproduced with one command.

```ini
; file: shaders/project.godot
config_version=5

[application]

config/name="G08 Shaders"

[autoload]

Capture="*res://tools/capture.gd"

[display]

window/size/viewport_width=640
window/size/viewport_height=360

[shader_globals]

sun_color={
"type": "color",
"value": Color(1, 1, 1, 1)
}
wind_strength={
"type": "float",
"value": 0.5
}
```

```gdscript
# file: shaders/tools/capture.gd
extends Node
## Autoload. With `-- --shot=FILE [--frames=N]` on the command line it waits N frames,
## saves the rendered viewport to FILE (relative to the project folder) and quits.

func _ready() -> void:
	var path := ""
	var frames := 5
	for arg: String in OS.get_cmdline_user_args():
		if arg.begins_with("--shot="):
			path = arg.trim_prefix("--shot=")
		elif arg.begins_with("--frames="):
			frames = arg.trim_prefix("--frames=").to_int()
	if path.is_empty():
		return
	for i in frames:
		await get_tree().process_frame
	# The image of a frame is ready only after the GPU has finished drawing it.
	await RenderingServer.frame_post_draw
	var image: Image = get_viewport().get_texture().get_image()
	DirAccess.make_dir_recursive_absolute(path.get_base_dir())
	var err := image.save_png(path)
	print("saved %s %dx%d (%s)" % [path, image.get_width(), image.get_height(), error_string(err)])
	get_tree().quit()
```

### A first `canvas_item` shader

The first shader colors a full-screen `ColorRect`. Read it line by line:

```glsl
// file: shaders/first/first.gdshader
shader_type canvas_item;    // 1. every shader starts with its type

// 2. uniforms are inputs set from outside (inspector, GDScript, materials)
uniform vec4 inner_color : source_color = vec4(1.0, 0.8, 0.2, 1.0);
uniform vec4 outer_color : source_color = vec4(0.1, 0.1, 0.3, 1.0);
uniform float radius : hint_range(0.0, 1.0) = 0.35;

// 3. fragment() runs once for every pixel the ColorRect covers
void fragment() {
	// UV goes from (0,0) at the top-left corner to (1,1) at the bottom-right.
	vec2 p = UV - vec2(0.5);
	// Correct for the aspect ratio so the circle is round.
	// SCREEN_PIXEL_SIZE is 1/viewport size; the ColorRect fills the screen here.
	p.x *= SCREEN_PIXEL_SIZE.y / SCREEN_PIXEL_SIZE.x;
	float d = length(p);
	// smoothstep gives a soft edge 0.02 wide instead of a jagged one.
	float inside = 1.0 - smoothstep(radius - 0.01, radius + 0.01, d);
	// Rings that move outward with time.
	float rings = 0.5 + 0.5 * sin(d * 60.0 - TIME * 4.0);
	vec3 outside = mix(outer_color.rgb, outer_color.rgb * 2.0, rings * smoothstep(0.9, 0.3, d));
	COLOR = vec4(mix(outside, inner_color.rgb, inside), 1.0);
}
```

```ini
; file: shaders/first/first.tscn
[gd_scene format=3]

[ext_resource type="Shader" path="res://first/first.gdshader" id="1_sh"]

[sub_resource type="ShaderMaterial" id="ShaderMaterial_1"]
shader = ExtResource("1_sh")
shader_parameter/inner_color = Color(1, 0.55, 0.15, 1)
shader_parameter/radius = 0.3

[node name="First" type="ColorRect"]
material = SubResource("ShaderMaterial_1")
anchors_preset = 15
anchor_right = 1.0
anchor_bottom = 1.0
```

The `.tscn` shows how a material stores its values: one `shader_parameter/<name>` line per uniform whose value differs from the shader's default. `outer_color` is missing, so it uses the default from the code.

```console
$ godot --no-header --path shaders res://first/first.tscn -- --shot=shots/first.png
saved shots/first.png 640x360 (OK)
```

![A first canvas_item shader: an orange disc with soft edges on a dark blue background with rings](images/08-first-shader.png)

Things to notice in this first shader:

- **There is no `main()`.** You write *processor functions* (`vertex()`, `fragment()`, `light()`), and Godot calls them from its own main function.
- **Built-ins are in capitals** (`UV`, `COLOR`, `TIME`, `SCREEN_PIXEL_SIZE`). Some are inputs, some are outputs, some are both. For a `ColorRect`, `COLOR` starts as the rect's `color` property. For a `Sprite2D`, `COLOR` in `fragment()` starts as the texture color times the vertex color, and the vertex color already includes the node's `modulate` and `self_modulate`. So `COLOR *= something` keeps modulation, while `COLOR = texture(TEXTURE, UV)` throws it away (a test with a red-modulated sprite confirms this). If you do not write `COLOR` at all, the default is used.
- **`source_color` matters.** Colors picked in the inspector are in sRGB (gamma) space. `source_color` tells Godot to convert them to the color space the shader works in (linear in Forward+ and Mobile 3D) and shows a color picker in the inspector. Without it you get a plain vector editor and colors that look washed out in 3D.
- **`hint_range(min, max)`** gives a slider in the inspector and documents the expected range; it does not clamp values set from code.
- **Float literals need a decimal point.** `1.0` is a `float`, `1` is an `int`, and the language does not convert between them silently: `float x = 1;` is an error. See [section 4](#4-the-shading-language-types-variables-and-control-flow).

### The same thing in code

Everything above can be built from GDScript. This is useful for tools and procedural content, and it shows the API you use at run time:

```gdscript
# file: shaders/first/first_in_code.gd
extends SceneTree

func _initialize() -> void:
	var shader := Shader.new()
	shader.code = """
shader_type canvas_item;
uniform vec4 tint : source_color = vec4(1.0);
void fragment() {
	COLOR = vec4(UV, 0.0, 1.0) * tint;
}
"""
	var material := ShaderMaterial.new()
	material.shader = shader
	material.set_shader_parameter("tint", Color(1.0, 0.5, 0.5))

	var rect := ColorRect.new()
	rect.size = Vector2(64, 64)
	rect.material = material
	root.add_child(rect)

	print("mode: ", shader.get_mode() == Shader.MODE_CANVAS_ITEM)
	for u: Dictionary in shader.get_shader_uniform_list():
		print("uniform %s: type %s, hint_string '%s'" % [u.name, type_string(u.type), u.hint_string])
	print("tint = ", material.get_shader_parameter("tint"))
	await RenderingServer.frame_post_draw
	var pixel: Color = root.get_texture().get_image().get_pixel(63, 63)
	print("bottom-right pixel: ", pixel)
	quit()
```

```console
$ godot --no-header --path shaders --script res://first/first_in_code.gd
mode: true
uniform tint: type Color, hint_string ''
tint = (1.0, 0.5, 0.5, 1.0)
bottom-right pixel: (0.9922, 0.498, 0.0, 1.0)
```

The bottom-right pixel is not exactly `(1.0, 0.5, 0.0)`. Fragments are shaded at the **center** of each pixel, so the last pixel of a 64-pixel rect has `UV.x = 63.5 / 64 = 0.9922`. Times the tint `(1, 0.5, 0.5)` that gives red 0.9922 and green 0.496, stored as 8-bit values (253/255 and 127/255). Reading pixels back like this is a handy way to test a shader automatically. (`--no-header` only hides the engine's banner line with the version and GPU name.)

> **Why not `--headless`?** Try it: with `--headless` Godot uses a dummy rendering server. It never compiles the shader (so it never reports errors) and `RenderingServer.frame_post_draw` is never emitted, so a script that awaits it hangs forever. Shader work needs a real renderer: a desktop session, or a virtual X server such as `Xvfb` on a build server. For CI see [guide 14](14-export-debugging-performance-and-testing.md).

---

## 4. The shading language: types, variables and control flow

The Godot shading language is based on GLSL ES 3.0. If you know GLSL, most of this section is familiar; the differences are listed at the end of [section 5](#5-functions-structs-constants-and-the-preprocessor).

### Data types

| Type | What it is |
|---|---|
| `void` | No value (function return type only) |
| `bool`, `bvec2`, `bvec3`, `bvec4` | Booleans and boolean vectors |
| `int`, `ivec2`, `ivec3`, `ivec4` | Signed 32-bit integers and vectors |
| `uint`, `uvec2`, `uvec3`, `uvec4` | Unsigned 32-bit integers (`5u`) and vectors |
| `float`, `vec2`, `vec3`, `vec4` | 32-bit floats and vectors (the workhorse) |
| `mat2`, `mat3`, `mat4` | Square float matrices, **column-major** |
| `sampler2D`, `isampler2D`, `usampler2D` | 2D textures returning float, int or uint |
| `sampler2DArray`, `isampler2DArray`, `usampler2DArray` | Texture arrays (layers) |
| `sampler3D`, `isampler3D`, `usampler3D` | 3D (volume) textures |
| `samplerCube` | Cube maps |
| `samplerCubeArray` | Arrays of cube maps (Forward+ and Mobile only) |
| `samplerExternalOES` | Android camera and video textures (Compatibility only) |

GDScript types map to shader types when you set uniforms: `float` → `float`, `int` → `int`, `bool` → `bool`, `Vector2/3/4` → `vec2/3/4`, `Vector2i/3i/4i` → `ivec2/3/4`, `Color` → `vec4` (or `vec3`), `Basis` → `mat3`, `Transform3D` and `Projection` → `mat4`, `Transform2D` → `mat3`/`mat4`, `Texture2D` → `sampler2D`, `PackedFloat32Array` → `float[]`, `PackedVector3Array` → `vec3[]`, `PackedColorArray` → `vec4[]`.

### Literals and conversions

- `1` is an `int`, `1u` an `uint`, `1.0` (or `1.`, `.5`, `1e3`) a `float`, `0xFF` a hexadecimal `int`. A trailing `f` (`1.0f`) is accepted.
- There is **no implicit conversion** between `int` and `float` in assignments and most operators: `float x = 1;` is a compile error, and so is `2 * 0.5`. Write `float(1)`, `2.0 * 0.5` or `float(i) * 0.5`. This is the most common error of people coming from other languages. (Integer constants passed directly as function arguments are an exception: `pow(x, 2)` works.)
- Conversions are constructor calls: `float(i)`, `int(f)` (truncates toward zero), `uint(i)`, `bool(f)`, `vec3(1.0)` (all three components 1.0), `vec4(v.xy, 0.0, 1.0)` (components from several values), `mat3(m4)` (upper-left 3×3), `ivec2(v)`.

### Vectors, swizzling and matrices

Vector components are read with `x y z w`, `r g b a` or `s t p q` (all three name sets mean the same thing). You can read any combination in any order, **swizzling**: `v.xy`, `v.zyx`, `v.rrr`, `color.bgra`. You can also assign to a swizzle as long as no component repeats: `v.xz = vec2(0.0);`. Arithmetic on vectors is component by component: `vec3(1, 2, 3) * vec3(2)` is `vec3(2, 4, 6)`, and a scalar is applied to every component (`v * 0.5`).

Matrices are stored by **columns**: `m[1]` is the second column, `m[1][0]` its first row. `m * v` treats `v` as a column vector (the usual transform), while `v * m` treats it as a row vector, which is the same as `transpose(m) * v`. Godot's built-in matrices (`MODEL_MATRIX`, `VIEW_MATRIX`) are meant to be used as `MATRIX * vec4(position, 1.0)`, with `w = 1.0` for points and `w = 0.0` for directions (so translation is ignored).

### Precision qualifiers

`lowp`, `mediump` and `highp` can precede a type: `mediump vec3 tint;`. On desktop GPUs they change nothing. On mobile GPUs with the Mobile or Compatibility renderer, `mediump` can be faster and use less power, at the cost of 16-bit precision. Godot uses `highp` by default. Use `mediump` only for colors and values in small ranges, and measure.

### A shader calculator

A shader cannot `print()`. To see what the language really computes, this guide uses a small tool: a shader include whose `fragment()` calls a function `run_test(int t)` that you write, and stores the four components of its result in the pixels of row `t`, bit by bit (`floatBitsToUint` spreads the 32 bits of each float over the four 8-bit color channels of one pixel, so nothing is rounded). A GDScript reads the pixels back, decodes the floats and prints them with the label written after each `case`. It is a good example of three things at once: an include, a `switch` on the pixel coordinate, and reading GPU results back on the CPU.

```glsl
// file: shaders/tools/calc.gdshaderinc
// Turns a canvas_item shader into a calculator: pixel (x, y) stores component x
// of run_test(y), with the 32 bits of the float spread over the 4 color bytes.
render_mode blend_disabled, unshaded;

void fragment() {
	ivec2 cell = ivec2(FRAGCOORD.xy);
	vec4 result = run_test(cell.y);
	COLOR = unpackUnorm4x8(floatBitsToUint(result[cell.x]));
}
```


```gdscript
# file: shaders/tools/calc.gd
extends SceneTree
## Runs a "calculator" shader (see calc.gdshaderinc) and prints the vec4 of every
## `case N: // label` found in its source.  Usage: --script res://tools/calc.gd -- res://x.gdshader

func _initialize() -> void:
	var path: String = OS.get_cmdline_user_args()[0]
	var shader: Shader = load(path)
	var labels := {}
	var re := RegEx.create_from_string(r"case (\d+):\s*//\s*(.*)")
	for m: RegExMatch in re.search_all(shader.code):
		labels[m.get_string(1).to_int()] = m.get_string(2).strip_edges()
	var rect := ColorRect.new()
	rect.size = Vector2(4, labels.size())
	rect.material = ShaderMaterial.new()
	rect.material.shader = shader
	root.transparent_bg = true
	root.add_child(rect)
	await RenderingServer.frame_post_draw
	var img := root.get_texture().get_image()
	for row: int in labels:
		var parts := PackedStringArray()
		for x in 4:
			var bytes := PackedByteArray()
			var c := img.get_pixel(x, row)
			bytes.append_array([c.r8, c.g8, c.b8, c.a8])
			parts.append(String.num(bytes.decode_float(0), 4))
		print("%-40s -> (%s)" % [labels[row], ", ".join(parts)])
	quit()
```


The first test file checks integer and float arithmetic, swizzles and matrices:

```glsl
// file: shaders/lang/numbers.gdshader
shader_type canvas_item;

vec4 run_test(int t) {
	switch (t) {
		case 0: // 7 / 2, -7 / 2, 7 % 3, -7 % 3
			return vec4(float(7 / 2), float(-7 / 2), float(7 % 3), float(-7 % 3));
		case 1: // mod(-7.0, 3.0), fract(-0.25), floor, trunc
			return vec4(mod(-7.0, 3.0), fract(-0.25), floor(-1.5), trunc(-1.5));
		case 2: // 0u - 1u, 5 & 3, 5 | 3, 1 << 4
			return vec4(float(0u - 1u), float(5 & 3), float(5 | 3), float(1 << 4));
		case 3: // vec4(1,2,3,4).wzyx
			return vec4(1.0, 2.0, 3.0, 4.0).wzyx;
		case 4: // v.rg = v.gr (swap two components)
		{
			vec4 v = vec4(1.0, 2.0, 3.0, 4.0);
			v.rg = v.gr;
			return v;
		}
		case 5: // mat2(c0, c1)[1] (column 1)
			return vec4(mat2(vec2(1.0, 2.0), vec2(3.0, 4.0))[1], 0.0, 0.0);
		case 6: // m * vec2(1,0) and vec2(1,0) * m
		{
			mat2 m = mat2(vec2(1.0, 2.0), vec2(3.0, 4.0));
			return vec4(m * vec2(1.0, 0.0), vec2(1.0, 0.0) * m);
		}
		case 7: // smoothstep, step, clamp, mix
			return vec4(smoothstep(0.0, 1.0, 0.25), step(0.5, 0.4), clamp(1.7, 0.0, 1.0), mix(10.0, 20.0, 0.25));
		case 8: // length, dot, cross(x, y).z, distance
			return vec4(length(vec2(3.0, 4.0)), dot(vec3(1.0, 2.0, 3.0), vec3(4.0, 5.0, 6.0)),
					cross(vec3(1.0, 0.0, 0.0), vec3(0.0, 1.0, 0.0)).z, distance(vec2(0.0), vec2(1.0)));
		case 9: // 0.1 + 0.2, 1e-8 + 1.0 - 1.0, 16777217.0
			return vec4(0.1 + 0.2, 1e-8 + 1.0 - 1.0, 16777217.0, 0.0);
	}
	return vec4(-1.0);
}

#include "res://tools/calc.gdshaderinc"
```


```console
$ godot --no-header --path shaders --script res://tools/calc.gd -- res://lang/numbers.gdshader
7 / 2, -7 / 2, 7 % 3, -7 % 3             -> (3.0, -3.0, 1.0, -1.0)
mod(-7.0, 3.0), fract(-0.25), floor, trunc -> (2.0, 0.75, -2.0, -1.0)
0u - 1u, 5 & 3, 5 | 3, 1 << 4            -> (4294967296.0, 1.0, 7.0, 16.0)
vec4(1,2,3,4).wzyx                       -> (4.0, 3.0, 2.0, 1.0)
v.rg = v.gr (swap two components)        -> (2.0, 1.0, 3.0, 4.0)
mat2(c0, c1)[1] (column 1)               -> (3.0, 4.0, 0.0, 0.0)
m * vec2(1,0) and vec2(1,0) * m          -> (1.0, 2.0, 1.0, 3.0)
smoothstep, step, clamp, mix             -> (0.1562, 0.0, 1.0, 12.5)
length, dot, cross(x, y).z, distance     -> (5.0, 32.0, 1.0, 1.4142)
0.1 + 0.2, 1e-8 + 1.0 - 1.0, 16777217.0  -> (0.3, 0.0, 16777216.0, 0.0)
```

What the results teach:

- **Integer division truncates toward zero** (`-7 / 2` is `-3`) and `%` keeps the sign of the left operand (`-7 % 3` is `-1`). `mod()` on floats is different: it uses `floor`, so `mod(-7.0, 3.0)` is `2.0`. For wrapping coordinates you usually want `mod()` or `fract()`, which never return negative values.
- **`uint` wraps around**: `0u - 1u` is 4294967295. Converted to a float it prints as 4294967296.0, because a 32-bit float has only 24 bits of mantissa and rounds to the nearest representable value.
- **Swizzles** reorder freely, and `v.rg = v.gr` swaps two components in one line.
- **Matrices are column-major**: `mat2(c0, c1)[1]` is the second column `(3, 4)`. `m * vec2(1, 0)` picks the first column, `vec2(1, 0) * m` the first row.
- **Floats are approximate.** `1e-8 + 1.0 - 1.0` is `0.0` (the `1e-8` is lost next to `1.0`), and `16777217.0` cannot be stored: it becomes `16777216.0`. The `0.1 + 0.2` result is printed rounded to 4 digits; it is not exactly 0.3 either.
- `smoothstep(0.0, 1.0, 0.25)` is `0.15625` (`3x² - 2x³`), not `0.25`: it eases in and out. `step(edge, x)` is `0.0` when `x < edge`, else `1.0`.

### Control flow

The language has `if`/`else`, `for`, `while`, `do`/`while`, `switch`, `break`, `continue` and `return`, with C syntax. Fragment shaders also have `discard`: it throws the current fragment away (nothing is written, not even depth). Loops need a bound the compiler can live with: a loop that depends on a uniform is fine, an infinite loop hangs the GPU driver and usually crashes the game.

The second test file uses control flow, functions, structs and arrays (explained in the next section):

```glsl
// file: shaders/lang/program.gdshader
shader_type canvas_item;

#define SQUARE(x) ((x) * (x))
#define STEPS 4

const float SCALE = 2.0;
const vec3 WEIGHTS[3] = { vec3(1.0, 0.0, 0.0), vec3(0.0, 1.0, 0.0), vec3(0.0, 0.0, 1.0) };

struct Hit {
	bool found;
	float distance;
	vec2 point;
};

// Arguments are copied in by default; `out` copies a result back, `inout` does both.
void split(float value, out float whole, out float part) {
	whole = floor(value);
	part = value - whole;
}

void bump(inout int counter) {
	counter += 10;
}

Hit ray_circle(vec2 origin, vec2 dir, vec2 center, float radius) {
	vec2 oc = origin - center;
	float b = dot(oc, dir);
	float c = dot(oc, oc) - radius * radius;
	float h = b * b - c;
	if (h < 0.0) {
		return Hit(false, -1.0, vec2(0.0));
	}
	float d = -b - sqrt(h);
	return Hit(true, d, origin + dir * d);
}

vec4 odd_sum(int limit) {
	int i = 0;
	int odd = 0;
	while (true) {
		i++;
		if (i > limit) {
			break;
		}
		if (i % 2 == 0) {
			continue;
		}
		odd += i;
	}
	return vec4(float(i), float(odd), 0.0, 0.0);
}

int fall_through(int x) {
	int hits = 0;
	switch (x) {
		case 1:
			hits += 1; // no break: continues into case 2
		case 2:
			hits += 10;
			break;
		default:
			hits += 100;
			break;
	}
	return hits;
}

vec4 run_test(int t) {
	switch (t) {
		case 0: // for loop: sum 1..STEPS, SQUARE(3.0)
		{
			int sum = 0;
			for (int i = 1; i <= STEPS; i++) {
				sum += i;
			}
			return vec4(float(sum), SQUARE(3.0), SCALE, 0.0);
		}
		case 1: // while + continue + break (odd_sum)
			return odd_sum(9);
		case 2: // do-while runs at least once
		{
			int n = 100;
			do {
				n++;
			} while (n < 10);
			return vec4(float(n), 0.0, 0.0, 0.0);
		}
		case 3: // out and inout parameters
		{
			float w;
			float p;
			split(3.75, w, p);
			int counter = 1;
			bump(counter);
			return vec4(w, p, float(counter), 0.0);
		}
		case 4: // arrays: local, constant, length()
		{
			float a[4] = float[](1.0, 2.0, 3.0, 4.0);
			a[2] = 30.0;
			return vec4(a[2], float(a.length()), WEIGHTS[1].y, float(WEIGHTS.length()));
		}
		case 5: // struct returned from a function
		{
			Hit h = ray_circle(vec2(-5.0, 0.0), vec2(1.0, 0.0), vec2(0.0), 2.0);
			return vec4(h.found ? 1.0 : 0.0, h.distance, h.point);
		}
		case 6: // switch falls through without break
			return vec4(float(fall_through(1)), float(fall_through(2)), float(fall_through(5)), 0.0);
		case 7: // any, all, lessThan, not on bvec
		{
			bvec2 lt = lessThan(vec2(1.0, 5.0), vec2(2.0, 2.0));
			return vec4(float(any(lt)), float(all(lt)), float(not(lt).y), 0.0);
		}
	}
	return vec4(-1.0);
}

#include "res://tools/calc.gdshaderinc"
```


```console
$ godot --no-header --path shaders --script res://tools/calc.gd -- res://lang/program.gdshader
for loop: sum 1..STEPS, SQUARE(3.0)      -> (10.0, 9.0, 2.0, 0.0)
while + continue + break (odd_sum)       -> (10.0, 25.0, 0.0, 0.0)
do-while runs at least once              -> (101.0, 0.0, 0.0, 0.0)
out and inout parameters                 -> (3.0, 0.75, 11.0, 0.0)
arrays: local, constant, length()        -> (30.0, 4.0, 1.0, 3.0)
struct returned from a function          -> (1.0, 3.0, -2.0, 0.0)
switch falls through without break       -> (11.0, 10.0, 100.0, 0.0)
any, all, lessThan, not on bvec          -> (1.0, 0.0, 1.0, 0.0)
```

Two parser rules about `switch` cost me time while writing this guide, so they are worth knowing (both observed in 4.8.0):

- **End every case with `break` or `return`, including `default`.** A `default:` (or last `case`) without `break` makes the parser treat the statements **after** the `switch` as part of that case; a function that ends with `return` after such a switch fails with *"Expected at least one 'return' statement in a non-void function"*.
- **Keep loops out of `switch` cases.** A `while` with `break`/`continue` inside a `case` fails with *"'continue' is not allowed outside of a loop"* or confusing identifier errors, and `continue` inside a `switch` inside a loop is rejected too. Put the loop in a function (as `odd_sum()` above) and call it from the case.

### Built-in functions

The built-in functions are the GLSL ES 3.0 set. The ones you use every day:

| Group | Functions |
|---|---|
| Interpolation and ranges | `mix(a, b, t)`, `clamp(x, lo, hi)`, `step(edge, x)`, `smoothstep(e0, e1, x)`, `min`, `max`, `abs`, `sign` |
| Rounding | `floor`, `ceil`, `round`, `roundEven`, `trunc`, `fract`, `mod`, `modf` |
| Exponential | `pow`, `exp`, `exp2`, `log`, `log2`, `sqrt`, `inversesqrt` |
| Trigonometry | `sin`, `cos`, `tan`, `asin`, `acos`, `atan(y, x)`, `sinh`, `cosh`, `tanh`, `radians`, `degrees` |
| Geometry | `length`, `distance`, `dot`, `cross`, `normalize`, `reflect`, `refract`, `faceforward` |
| Matrices | `transpose`, `inverse`, `determinant`, `outerProduct`, `matrixCompMult` |
| Comparison (vectors) | `lessThan`, `lessThanEqual`, `greaterThan`, `greaterThanEqual`, `equal`, `notEqual`, `any`, `all`, `not` |
| Textures | `texture(s, uv)`, `texture(s, uv, bias)`, `textureLod(s, uv, lod)`, `textureGrad`, `textureProj`, `texelFetch(s, ivec2, lod)`, `textureSize(s, lod)`, `textureQueryLod`, `textureQueryLevels`, `textureGather` |
| Derivatives (fragment only) | `dFdx`, `dFdy`, `fwidth`, and `dFdxCoarse/Fine`, `dFdyCoarse/Fine`, `fwidthCoarse/Fine` |
| Bits and packing | `floatBitsToInt`, `floatBitsToUint`, `intBitsToFloat`, `uintBitsToFloat`, `packHalf2x16`, `unpackHalf2x16`, `packUnorm2x16`, `packSnorm4x8`, `unpackUnorm4x8`, `bitfieldExtract`, `bitfieldInsert`, `bitCount`, `findLSB`, `findMSB`, `fma`, `frexp`, `ldexp`, `isnan`, `isinf` |

`texture()` needs derivatives to pick a mipmap, so it is only fully defined in `fragment()`; in `vertex()` use `textureLod(s, uv, 0.0)` or `texelFetch()`. `texelFetch()` reads one exact texel by integer coordinate, with no filtering: use it for data textures (lookup tables, heightmaps read in a compute-like way).

---

## 5. Functions, structs, constants and the preprocessor

### Functions

Functions are declared like in C, **before** they are used (there are no forward declarations), outside the processor functions:

```glsl
float luminance(vec3 c) {
	return dot(c, vec3(0.2126, 0.7152, 0.0722));
}
```

- Parameters are copied in by default (`in`). An `out` parameter is written by the function and copied back to the caller; `inout` is copied both ways (see `split()` and `bump()` in `program.gdshader` above, whose results are `(3.0, 0.75, 11.0)`). There are no references or pointers.
- **No recursion.** GPUs have no call stack; the compiler inlines functions.
- Functions can be **overloaded** by parameter types: `float hash(vec2 p)` and `float hash(vec3 p)` can coexist.
- A parameter can be `const` (`void f(const float x)`), which forbids writing to it.
- Processor functions (`vertex`, `fragment`, `light`, `start`, `process`, `sky`, `fog`, `blit`) cannot be called. Built-ins such as `UV` or `TIME` are available only inside them, so pass what a helper needs as parameters. (`TIME` is an exception: it can be used in any function.)

### Structs

A `struct` groups values. It can be used for local variables, function parameters and return values, and constants, but **not** as a uniform or a varying:

```glsl
struct Hit {
	bool found;
	float distance;
	vec2 point;
};

Hit h = Hit(true, 3.0, vec2(-2.0, 0.0));  // constructor with every field in order
```

`ray_circle()` in `program.gdshader` returns a `Hit`; the test prints `(1.0, 3.0, -2.0, 0.0)`: a ray from x = -5 hits a circle of radius 2 at x = -2, at distance 3.

### Constants and arrays

`const` declares a compile-time constant, at the top level or inside a function: `const float SCALE = 2.0;`. Constants can be arrays: `const vec3 WEIGHTS[3] = { ... };` (brace syntax) or `float[](1.0, 2.0)` (constructor syntax). Local arrays have a fixed size; `.length()` returns it. Uniform arrays are allowed (`uniform vec4 palette[8];`, set from GDScript with a `PackedColorArray`); arrays of arrays are not.

### The preprocessor

Before the shader is parsed, a **preprocessor** (like the C one) runs over the text. It runs in the `Shader` resource on the CPU, not on the GPU. The directives:

| Directive | Meaning |
|---|---|
| `#define NAME value` | Replace `NAME` with `value` everywhere after this line. `#define F(x) ((x) * 2.0)` defines a macro with arguments; `##` concatenates tokens; a `\` at the end of a line continues the definition. |
| `#undef NAME` | Forget a definition. |
| `#if expr`, `#elif expr`, `#else`, `#endif` | Keep or drop code. `expr` uses integer constants, `defined(NAME)`, `&&`, `\|\|`, comparisons. |
| `#ifdef NAME`, `#ifndef NAME` | Shorthand for `#if defined(NAME)` / `#if !defined(NAME)`. |
| `#error message` | Stop compilation with an error (useful to reject unsupported combinations). |
| `#include "path"` | Paste a `.gdshaderinc` file here. |
| `#pragma disable_preprocessor` | Skip the preprocessor for this file (faster loading; `#if` and friends then fail). |

Built-in defines (since Godot 4.4) let one shader adapt to the renderer: `CURRENT_RENDERER` equals `RENDERER_FORWARD_PLUS` (2), `RENDERER_MOBILE` (1) or `RENDERER_COMPATIBILITY` (0).

**Includes** are `.gdshaderinc` files (resource type `ShaderInclude`). In the editor, create one with **FileSystem dock → right-click → Create New → Resource... → ShaderInclude**, or from the shader editor's **File → New Shader Include...** menu. A path can be absolute (`res://...`) or relative to the including file. Includes can include other includes (up to 25 levels), but not in a cycle. When an include changes, every shader that uses it recompiles. An include guard (`#ifndef X` / `#define X` / `#endif`) makes double inclusion harmless:

```glsl
// file: shaders/lang/lib/easing.gdshaderinc
// A small library. An include guard is not needed for a single include,
// but it protects against including the file twice through other includes.
#ifndef EASING_INC
#define EASING_INC

float ease_out_cubic(float x) {
	float inv = 1.0 - clamp(x, 0.0, 1.0);
	return 1.0 - inv * inv * inv;
}

// Macros can take arguments. Wrap every use of an argument in parentheses.
#define REMAP(v, a, b, c, d) ((c) + ((v) - (a)) * ((d) - (c)) / ((b) - (a)))

#endif
```


```glsl
// file: shaders/lang/preproc.gdshader
shader_type canvas_item;

#include "lib/easing.gdshaderinc" // relative to this file
#include "res://lang/lib/easing.gdshaderinc" // absolute; the guard makes it a no-op

#define QUALITY 2
// #define DEBUG_VIEW

vec4 run_test(int t) {
	switch (t) {
		case 0: // ease_out_cubic(0.5), REMAP(5, 0..10 -> 100..200)
			return vec4(ease_out_cubic(0.5), REMAP(5.0, 0.0, 10.0, 100.0, 200.0), 0.0, 0.0);
		case 1: // QUALITY branch chosen at compile time
#if QUALITY >= 2
			return vec4(2.0, 0.0, 0.0, 0.0);
#else
			return vec4(1.0, 0.0, 0.0, 0.0);
#endif
		case 2: // DEBUG_VIEW defined?
#ifdef DEBUG_VIEW
			return vec4(1.0, 0.0, 0.0, 0.0);
#else
			return vec4(0.0, 0.0, 0.0, 0.0);
#endif
		case 3: // CURRENT_RENDERER, RENDERER_FORWARD_PLUS, MOBILE, COMPATIBILITY
			return vec4(float(CURRENT_RENDERER), float(RENDERER_FORWARD_PLUS), float(RENDERER_MOBILE), float(RENDERER_COMPATIBILITY));
	}
	return vec4(-1.0);
}

#include "res://tools/calc.gdshaderinc"
```


```console
$ godot --no-header --path shaders --script res://tools/calc.gd -- res://lang/preproc.gdshader
ease_out_cubic(0.5), REMAP(5, 0..10 -> 100..200) -> (0.875, 150.0, 0.0, 0.0)
QUALITY branch chosen at compile time    -> (2.0, 0.0, 0.0, 0.0)
DEBUG_VIEW defined?                      -> (0.0, 0.0, 0.0, 0.0)
CURRENT_RENDERER, RENDERER_FORWARD_PLUS, MOBILE, COMPATIBILITY -> (2.0, 2.0, 1.0, 0.0)
```

The same shader on the Compatibility renderer (`--rendering-method gl_compatibility`) reports `CURRENT_RENDERER` = 0. (The `...` stands for a V-Sync warning that the OpenGL driver of the virtual display used to make this guide prints; on a normal desktop it does not appear.)

```console
$ godot --no-header --path shaders --rendering-method gl_compatibility --script res://tools/calc.gd -- res://lang/preproc.gdshader
...
ease_out_cubic(0.5), REMAP(5, 0..10 -> 100..200) -> (0.875, 150.0, 0.0, 0.0)
QUALITY branch chosen at compile time    -> (2.0, 0.0, 0.0, 0.0)
DEBUG_VIEW defined?                      -> (0.0, 0.0, 0.0, 0.0)
CURRENT_RENDERER, RENDERER_FORWARD_PLUS, MOBILE, COMPATIBILITY -> (0.0, 2.0, 1.0, 0.0)
```

#### Includes in shaders created from code

A shader created with `Shader.new()` has no file path, so a relative `#include` has nothing to be relative to. **New in 4.8:** `Shader.set_include_path(path)` gives such a shader a path to resolve includes from (only the folder of `path` is used, the file does not need to exist). Call it **before** setting `code`, because the preprocessor runs when `code` is assigned:

```gdscript
# file: shaders/lang/include_path.gd
extends SceneTree
## A shader created in code has no resource path, so a relative #include has
## nothing to be relative to. New in 4.8: Shader.set_include_path().

const CODE := """shader_type canvas_item;
#include "lib/easing.gdshaderinc"
uniform float amount : hint_range(0.0, 1.0) = 0.5;
void fragment() {
	COLOR.rgb *= ease_out_cubic(amount);
}
"""

func _initialize() -> void:
	var plain := Shader.new()
	plain.code = CODE
	print("without include path: %d uniform(s)" % plain.get_shader_uniform_list().size())

	var with_path := Shader.new()
	with_path.set_include_path("res://lang/generated.gdshader") # only the folder matters
	with_path.code = CODE
	print("with include path: %d uniform(s)" % with_path.get_shader_uniform_list().size())
	quit()
```


```console
$ godot --no-header --path shaders --script res://lang/include_path.gd
--Main Shader--
    1 | shader_type canvas_item;
E   2-> #include "lib/easing.gdshaderinc"
    3 | uniform float amount : hint_range(0.0, 1.0) = 0.5;
    4 | void fragment() {
SHADER ERROR: Tokenizer: Unknown character #35: '#'
          at: (null) (:2)
          GDScript backtrace (most recent call first):
              [0] _initialize (res://lang/include_path.gd:17)
ERROR: Shader compilation failed.
   at: set_code (servers/rendering/renderer_rd/renderer_canvas_render_rd.cpp:1589)
   GDScript backtrace (most recent call first):
       [0] _initialize (res://lang/include_path.gd:17)
without include path: 0 uniform(s)
with include path: 1 uniform(s)
```

The first shader failed in an unhelpful way: when the preprocessor cannot resolve an include it leaves the text unchanged, and the parser then complains about the `#` character. Read *"Unknown character #35: '#'"* as "a preprocessor directive was not processed". You get the same error when you pass code with directives directly to `RenderingServer.shader_set_code()`, which bypasses the `Shader` resource and therefore the preprocessor.

### New in 4.8: booleans in vector constructors

Godot 4.8 lets boolean values be converted implicitly to `float`, `int` and `uint` when they are passed to a **vector or matrix constructor**: `vec3(a > b)` gives `vec3(1.0)` or `vec3(0.0)`. In 4.7 you had to write `vec3(float(a > b))` or use a ternary. The release notes call this "bool constants implicitly convert to float/int/uint". Here is what 4.8.0 really does:

```glsl
// file: shaders/lang/bools.gdshader
shader_type canvas_item;

const bool USE_FOG = true;

vec4 run_test(int t) {
	bool lit = t > 100;
	switch (t) {
		case 0: // vec4(true, false, 2 > 1, !false)
			return vec4(true, false, 2 > 1, !false);
		case 1: // ivec2(true) and uvec2(false, true)
			return vec4(vec2(ivec2(true)), vec2(uvec2(false, true)));
		case 2: // vec3(!lit) with a bool variable
			return vec4(vec3(!lit), 0.0);
		case 3: // float(USE_FOG), float(lit) (always worked)
			return vec4(float(USE_FOG), float(lit), 0.0, 0.0);
	}
	return vec4(-1.0);
}

#include "res://tools/calc.gdshaderinc"
```


```console
$ godot --no-header --path shaders --script res://tools/calc.gd -- res://lang/bools.gdshader
vec4(true, false, 2 > 1, !false)         -> (0.0, 0.0, 1.0, 1.0)
ivec2(true) and uvec2(false, true)       -> (0.0, 0.0, 0.0, 0.0)
vec3(!lit) with a bool variable          -> (1.0, 1.0, 1.0, 0.0)
float(USE_FOG), float(lit) (always worked) -> (1.0, 0.0, 0.0, 0.0)
```

The same file with Godot 4.7.2 does not compile (not run by the harness, which only has 4.8; this is the real output of the 4.7.2 binary):

```console
$ # skip-test (needs Godot 4.7.2 installed as godot-4.7)
$ godot-4.7 --no-header --path shaders --script res://tools/calc.gd -- res://lang/bools.gdshader
--res://lang/bools.gdshader--
    8 |  switch (t) {
    9 |  case 0: 
E  10->  return vec4(true, false, 2 > 1, !false);
   11 |  case 1: 
   12 |  return vec4(vec2(ivec2(true)), vec2(uvec2(false, true)));
SHADER ERROR: Invalid arguments for the built-in function: "vec4(bool,bool,bool,bool)".
          at: (null) (res://lang/bools.gdshader:10)
...
```

Look closely at the 4.8 results, because they show a **bug in 4.8.0**:

- Boolean **expressions** convert correctly: `2 > 1` and `!false` give `1.0`, and `vec3(!lit)` gives `(1, 1, 1)`.
- Boolean **literals** compile but become `0`: `vec4(true, false, ...)` starts with `0.0, 0.0`, and `ivec2(true)` and `uvec2(false, true)` are all zeros. The cause is in the 4.8.0 source (`servers/rendering/shader_language.cpp`): the code that folds a constant argument into the constructor calls `convert_constant()` without its "in constructor" flag, so the bool-to-number conversion is accepted by the type check but never performed.
- A bare bool **variable** or named `const bool` (`vec3(lit)`, `vec3(USE_FOG)`) is still a compile error, as in 4.7: only literals and operator expressions take the new path.

Until this is fixed, keep writing `float(flag)` (or `flag ? 1.0 : 0.0`) for literals and named booleans; the explicit form works in every version.

---

## 6. Uniforms in depth

A **uniform** is a value that is the same for every vertex and pixel of a draw call ("uniform" across the draw), set from outside the shader. Syntax:

```glsl
uniform TYPE NAME [: HINT, HINT, ...] [= DEFAULT];
```

Every uniform appears in the inspector of the `ShaderMaterial` under **Shader Parameters**, and can be set from code with `material.set_shader_parameter("name", value)`.

### Hints

Hints describe how a uniform is edited and, for textures, how it is sampled.

| Hint | Applies to | Effect |
|---|---|---|
| `source_color` | `vec3`, `vec4`, `sampler2D` | The value is an sRGB color: shown with a color picker and converted to linear when the renderer works in linear space. Use it for every **color** texture (albedo, emission) and every color uniform. |
| `color_conversion_disabled` | after `source_color` | Color picker, but no sRGB → linear conversion. |
| `hint_range(min, max[, step])` | `int`, `float` | A slider. Does not clamp values set from code. |
| `hint_enum("A", "B", "C:10")` | `int` | A drop-down; `"C:10"` gives that entry the value 10. |
| `hint_normal` | `sampler2D` | A normal map. An unassigned one reads as a flat normal `(0.5, 0.5, 1.0)`, and the editor offers to reimport assigned textures as normal maps. |
| `hint_default_white`, `hint_default_black`, `hint_default_transparent` | `sampler2D` | What the texture reads as when none is assigned. Without a hint an unassigned texture reads as opaque white (tested: `(1, 1, 1, 1)`, black `(0, 0, 0, 1)`, transparent `(0, 0, 0, 0)`). |
| `hint_anisotropy` | `sampler2D` | Flow map for anisotropic highlights. |
| `hint_roughness_r/_g/_b/_a/_normal/_gray` | `sampler2D` | Which channel holds roughness, used for roughness limiting from a normal map. |
| `filter_nearest`, `filter_linear`, `filter_nearest_mipmap`, `filter_linear_mipmap`, `filter_nearest_mipmap_anisotropic`, `filter_linear_mipmap_anisotropic` | samplers | Texture filtering. Without a hint, 2D uses the node's `texture_filter` property (which defaults to the project setting `rendering/textures/canvas_textures/default_texture_filter`, linear), and 3D uses linear filtering with mipmaps and anisotropy (`rendering/textures/default_filters/*`). Pixel art wants `filter_nearest`. |
| `repeat_enable`, `repeat_disable` | samplers | Whether UVs outside 0..1 wrap around or clamp to the edge. |
| `hint_screen_texture`, `hint_depth_texture`, `hint_normal_roughness_texture` | `sampler2D` | Not set by you: the renderer binds the screen, the depth buffer or the normal-roughness buffer ([section 9](#9-reading-the-screen-depth-and-normals)). |
| `no_editor` | any | Stored in the material but hidden in the inspector. |
| `no_storage` | any | Shown in the inspector, but not saved in the material. |
| `instance_index(n)` | `instance uniform` | Forces the slot `n` (0-15) of an instance uniform (see below). |

`filter_*` and `repeat_*` hints set the **sampler** state, which belongs to the shader, not to the texture. A texture assigned to a `filter_nearest` sampler is read without filtering even if the texture was imported with filtering.

### Uniform groups

`group_uniforms NAME;` starts a group in the inspector and `group_uniforms;` ends it. `group_uniforms outer.inner;` makes a subgroup. Groups are only presentation; they do not change the code.

```glsl
// file: shaders/uniforms/showcase.gdshader
shader_type canvas_item;

group_uniforms surface;
uniform vec4 albedo : source_color = vec4(1.0);
uniform vec3 raw_data_color : source_color, color_conversion_disabled = vec3(0.5);
uniform float roughness : hint_range(0.0, 1.0, 0.05) = 0.5;
uniform int mode : hint_enum("Off", "Soft", "Hard:10") = 0;
group_uniforms;

group_uniforms textures.detail;
uniform sampler2D detail_tex : source_color, hint_default_white, filter_nearest, repeat_enable;
uniform sampler2D detail_normal : hint_normal, filter_linear_mipmap_anisotropic;
uniform sampler2D mask : hint_default_black, repeat_disable;
group_uniforms;

uniform vec4 palette[4] : source_color;
uniform mat3 hidden_matrix : no_editor;
uniform bool enabled = true;

void fragment() {
	vec4 d = texture(detail_tex, UV) * texture(mask, UV) + texture(detail_normal, UV);
	COLOR = albedo * d * float(enabled) + palette[mode % 4] + vec4(raw_data_color * hidden_matrix, roughness);
}
```


`Shader.get_shader_uniform_list(true)` returns the uniforms in the format of `Object.get_property_list()`, with the groups when you pass `true`. This script prints them and tries the `ShaderMaterial` API:

```gdscript
# file: shaders/uniforms/list.gd
extends SceneTree

const HINTS := {PROPERTY_HINT_NONE: "", PROPERTY_HINT_RANGE: "range", PROPERTY_HINT_ENUM: "enum",
		PROPERTY_HINT_RESOURCE_TYPE: "resource", PROPERTY_HINT_COLOR_NO_ALPHA: "color_no_alpha"}

func _initialize() -> void:
	var shader: Shader = load("res://uniforms/showcase.gdshader")
	for u: Dictionary in shader.get_shader_uniform_list(true):
		if u.usage == PROPERTY_USAGE_GROUP:
			print("[group '%s']" % u.name)
		else:
			var in_editor: bool = u.usage & PROPERTY_USAGE_EDITOR
			print("  %-15s %-17s %-15s %s%s" % [u.name, type_string(u.type), HINTS.get(u.hint, u.hint),
					u.hint_string, "" if in_editor else "(storage only, hidden in the inspector)"])

	var mat := ShaderMaterial.new()
	mat.shader = shader
	print("roughness before set: ", mat.get_shader_parameter("roughness"))
	mat.set_shader_parameter("roughness", 5.0) # outside hint_range: not clamped
	print("roughness after set:  ", mat.get_shader_parameter("roughness"))
	mat.set_shader_parameter("roughness", null) # back to the shader default
	print("roughness reset:      ", mat.get_shader_parameter("roughness"))
	mat.set_shader_parameter("palette", PackedColorArray([Color.RED, Color.GREEN]))
	print("palette: ", mat.get_shader_parameter("palette"))
	print("default of roughness in the shader: ",
			RenderingServer.shader_get_parameter_default(shader.get_rid(), "roughness"))
	quit()
```


```console
$ godot --no-header --path shaders --script res://uniforms/list.gd
[group 'surface']
  albedo          Color
  raw_data_color  Color             color_no_alpha
  roughness       float             range           0.0,1.0,0.05000000074506
  mode            int               enum            Off,Soft,Hard:10
[group 'textures/detail']
  detail_tex      Object            resource        Texture2D
  detail_normal   Object            resource        Texture2D
  mask            Object            resource        Texture2D
[group '']
  palette         PackedColorArray
  hidden_matrix   Basis                             (storage only, hidden in the inspector)
  enabled         bool
roughness before set: <null>
roughness after set:  5.0
roughness reset:      <null>
palette: [(1.0, 0.0, 0.0, 1.0), (0.0, 1.0, 0.0, 1.0)]
default of roughness in the shader: 0.5
```

What to notice:

- `textures.detail` became the path `textures/detail`; the empty group closes the previous one.
- A `vec3` with `source_color` becomes a `Color` without alpha; textures are `Object`s restricted to `Texture2D`; uniform arrays map to packed arrays.
- `get_shader_parameter()` returns `null` for a parameter that was never set: the material stores **only the values you set**, and the shader's default applies otherwise. Setting `null` removes the stored value again. `RenderingServer.shader_get_parameter_default()` reads the default from the shader.
- `hint_range` did not stop the value 5.0.

#### Texture uniforms and samplers

A `sampler2D` uniform is a texture plus a sampler. Assign any `Texture2D`: an imported image, a `GradientTexture1D`/`GradientTexture2D` (great for color ramps), a `NoiseTexture2D` (procedural noise generated on a thread; it is blank for the first frames), a `CurveTexture`, a `ViewportTexture`, or a `DrawableTexture2D`. For 3D lookups use `sampler3D` with a `NoiseTexture3D` or an imported 3D texture, and `sampler2DArray` for texture arrays (`Texture2DArray`).

### Global uniforms

A **global uniform** has one value for the whole project, shared by every shader that declares it. Typical uses: wind direction for all vegetation, the player position for grass that bends away from the player, a day-night color, a "world curvature" amount. Declare it in **Project Settings → Shader Globals** (a tab of the Project Settings window, next to Input Map). The editor writes it to `project.godot`:

```ini
; file: shaders/project.godot
config_version=5

[application]

config/name="G08 Shaders"

[autoload]

Capture="*res://tools/capture.gd"

[display]

window/size/viewport_width=640
window/size/viewport_height=360

[shader_globals]

sun_color={
"type": "color",
"value": Color(1, 1, 1, 1)
}
wind_strength={
"type": "float",
"value": 0.5
}
```


In a shader, declare it with `global uniform`, with **no** default value or hint (the value comes from the project):

```glsl
global uniform vec4 sun_color;
```

Set it from code with `RenderingServer.global_shader_parameter_set("sun_color", Color(...))`. The change is visible to all shaders on the next frame, with no material lookup. Global uniforms work in `canvas_item`, `spatial`, `particles`, `sky` and `fog` shaders. Their total size is limited by `rendering/limits/global_shader_variables/buffer_size` (65536 by default).

### Instance uniforms

An **instance uniform** has one value per node (per `GeometryInstance3D` in 3D, per `CanvasItem` in 2D), stored in a global buffer instead of in the material. Many nodes can share one material, keep one pipeline and still look different, and you do not need to duplicate materials:

```glsl
instance uniform vec4 tint : source_color = vec4(1.0);
```

Set it with `node.set_instance_shader_parameter("tint", value)`, or in the inspector under **Instance Shader Parameters** (in the node's `GeometryInstance3D` or `CanvasItem` section; the editor writes `instance_shader_parameters/tint = ...` into the `.tscn`). Limits: at most 16 instance uniforms per shader, no textures and no arrays. `instance_index(n)` pins a uniform to slot `n` when two shaders on the same node would otherwise collide.

This scene uses all three kinds of uniform on three `ColorRect`s that **share** one material:

```glsl
// file: shaders/uniforms/instances.gdshader
shader_type canvas_item;

// One value per node, stored outside the material.
instance uniform vec4 tint : source_color = vec4(1.0);
// One value for the whole project, declared in Project Settings > Shader Globals.
global uniform vec4 sun_color;
// A normal uniform: one value per material.
uniform float brightness = 1.0;

void fragment() {
	COLOR = vec4(tint.rgb * sun_color.rgb * brightness, 1.0);
}
```


```ini
; file: shaders/uniforms/instances.tscn
[gd_scene format=3]

[ext_resource type="Shader" path="res://uniforms/instances.gdshader" id="1_sh"]
[ext_resource type="Script" path="res://uniforms/instances.gd" id="2_sc"]

[sub_resource type="ShaderMaterial" id="ShaderMaterial_shared"]
shader = ExtResource("1_sh")

[node name="Instances" type="Node2D"]
script = ExtResource("2_sc")

[node name="Red" type="ColorRect" parent="."]
material = SubResource("ShaderMaterial_shared")
offset_right = 10.0
offset_bottom = 10.0
instance_shader_parameters/tint = Color(1, 0, 0, 1)

[node name="Green" type="ColorRect" parent="."]
material = SubResource("ShaderMaterial_shared")
offset_left = 10.0
offset_right = 20.0
offset_bottom = 10.0
instance_shader_parameters/tint = Color(0, 1, 0, 1)

[node name="White" type="ColorRect" parent="."]
material = SubResource("ShaderMaterial_shared")
offset_left = 20.0
offset_right = 30.0
offset_bottom = 10.0
```


```gdscript
# file: shaders/uniforms/instances.gd
extends Node2D

func _ready() -> void:
	await report("as loaded")

	# Global uniform: every shader in the project that declares it sees the change.
	RenderingServer.global_shader_parameter_set("sun_color", Color(1, 1, 0.5))
	await report("sun_color = (1, 1, 0.5)")

	# Instance uniform: only this node changes, the material is untouched.
	$White.set_instance_shader_parameter("tint", Color(0, 0, 1))
	await report("White tint = blue")

	# Material uniform: the material is shared, so all three nodes change.
	($Red.material as ShaderMaterial).set_shader_parameter("brightness", 0.5)
	await report("brightness = 0.5 on the shared material")
	get_tree().quit()

func report(title: String) -> void:
	await RenderingServer.frame_post_draw
	var img := get_viewport().get_texture().get_image()
	var cols := PackedStringArray()
	for x: int in [5, 15, 25]:
		var c := img.get_pixel(x, 5)
		cols.append("(%.2f, %.2f, %.2f)" % [c.r, c.g, c.b])
	print("%-40s %s" % [title, "  ".join(cols)])
```


```console
$ godot --no-header --path shaders res://uniforms/instances.tscn
as loaded                                (1.00, 0.00, 0.00)  (0.00, 1.00, 0.00)  (1.00, 1.00, 1.00)
sun_color = (1, 1, 0.5)                  (1.00, 0.00, 0.00)  (0.00, 1.00, 0.00)  (1.00, 1.00, 0.50)
White tint = blue                        (1.00, 0.00, 0.00)  (0.00, 1.00, 0.00)  (0.00, 0.00, 0.50)
brightness = 0.5 on the shared material  (0.50, 0.00, 0.00)  (0.00, 0.50, 0.00)  (0.00, 0.00, 0.25)
```

The global changed every node, the instance uniform changed only `White`, and the material parameter changed all three because the material is shared. That last line is the classic bug of "I flashed one enemy and all of them flashed"; the instance uniform is the clean fix.

Global uniforms can also be **added at run time**, for example by a plugin or a level that needs its own. What happens when a shader uses a global that does not exist, and what you can and cannot read back:

```gdscript
# file: shaders/uniforms/runtime_global.gd
extends SceneTree
## A global uniform that is not declared in Project Settings, added at run time.

func _initialize() -> void:
	var shader := Shader.new()
	shader.code = """shader_type canvas_item;
global uniform float fog_amount;
void fragment() {
	COLOR = vec4(fog_amount, 0.0, 0.0, 1.0);
}
"""
	var rect := ColorRect.new()
	rect.size = Vector2(4, 4)
	rect.material = ShaderMaterial.new()
	rect.material.shader = shader
	root.add_child(rect)
	# Drawing it now prints a warning and uses an undefined value.
	await RenderingServer.frame_post_draw

	# Globals created at run time are not saved to project.godot.
	RenderingServer.global_shader_parameter_add("fog_amount", RenderingServer.GLOBAL_VAR_TYPE_FLOAT, 0.25)
	await show_pixel("added with value 0.25")

	RenderingServer.global_shader_parameter_set("fog_amount", 0.75)
	await show_pixel("set to 0.75")

	# Reading a global back only works in the editor.
	print("global_shader_parameter_get: ", RenderingServer.global_shader_parameter_get("fog_amount"))
	quit()

func show_pixel(title: String) -> void:
	await RenderingServer.frame_post_draw
	print("%-22s red = %.2f" % [title, root.get_texture().get_image().get_pixel(1, 1).r])
```


```console
$ godot --no-header --path shaders --script res://uniforms/runtime_global.gd
WARNING: Shader uses global parameter 'fog_amount', but it was removed at some point. Material will not display correctly.
     at: update_uniform_buffer (servers/rendering/renderer_rd/storage_rd/material_storage.cpp:773)
...
added with value 0.25  red = 0.25
set to 0.75            red = 0.75
ERROR: This function should never be used outside the editor, it can severely damage performance.
   at: global_shader_parameter_get (servers/rendering/renderer_rd/storage_rd/material_storage.cpp:1949)
   GDScript backtrace (most recent call first):
       [0] _initialize (res://uniforms/runtime_global.gd:29)
       [1] show_pixel (res://uniforms/runtime_global.gd:34)
global_shader_parameter_get: <null>
```

- A missing global is **not** a compile error at run time: Godot prints *"Shader uses global parameter ..., but it was removed at some point"* every time it updates the material, and the value is undefined. (In the editor, saving a shader that uses an undeclared global is an error.)
- `global_shader_parameter_get()` and `global_shader_parameter_get_list()` only work in the editor; at run time they print an error and return `null`/empty. Keep your own copy of values you need to read back, for example in an autoload.

### Size limits

Uniforms of one material are stored in a uniform buffer: at most 65536 bytes on desktop (4096 `vec4`s) and 16384 bytes on mobile. `vec2` and `vec3` are padded to the size of a `vec4` in arrays, so `uniform vec3 points[1000]` uses as much as `vec4 points[1000]`. For larger data, use a texture (and `texelFetch`) or a storage buffer in a compute shader ([section 21](#21-compute-shaders-with-renderingdevice)).

---

## 7. Varyings and interpolation

A **varying** passes a value from one processor function to a later one. The usual case is `vertex()` → `fragment()`: each vertex writes a value, the rasterizer interpolates it across the triangle, and each fragment reads its blend. Declare varyings at the top level:

```glsl
varying vec3 world_pos;          // smooth (default): perspective-correct interpolation
varying flat int material_id;    // flat: no interpolation, one vertex's value for the whole triangle
```

Rules:

- Write a varying in `vertex()`, read it in `fragment()` or `light()`. You can also write it in `fragment()` and read it in `light()` (useful to pass a value you computed per pixel to the lighting function).
- Allowed types are scalars, vectors, matrices and arrays of them. Integer varyings must be `flat` (integers cannot be interpolated).
- Each varying costs interpolation hardware; GPUs have a limited number of slots (about 15 `vec4`s are always safe).

This test writes the same value into a smooth and a flat varying on a 100×10 `ColorRect`:

```glsl
// file: shaders/varyings/varyings.gdshader
shader_type canvas_item;

varying float smooth_x;        // interpolated across the triangle (default)
varying flat float flat_x;     // taken from one vertex, the "provoking vertex"
varying vec2 local_pos;        // vertex() output reused by fragment()

uniform float width = 100.0;

void vertex() {
	// VERTEX is in the node's local space here, in pixels for a ColorRect.
	smooth_x = VERTEX.x / width;
	flat_x = VERTEX.x / width;
	local_pos = VERTEX;
}

void fragment() {
	// Red: the interpolated value. Green: the flat value. Blue: from local_pos.
	COLOR = vec4(smooth_x, flat_x, local_pos.y / 10.0, 1.0);
}
```


```gdscript
# file: shaders/varyings/varyings.gd
extends SceneTree

func _initialize() -> void:
	var rect := ColorRect.new()
	rect.size = Vector2(100, 10)
	rect.material = ShaderMaterial.new()
	rect.material.shader = load("res://varyings/varyings.gdshader")
	root.add_child(rect)
	await RenderingServer.frame_post_draw
	var img := root.get_texture().get_image()
	for x: int in [0, 25, 50, 75, 99]:
		var c := img.get_pixel(x, 5)
		print("x = %2d: smooth %.2f  flat %.2f  local_pos.y / 10 = %.2f" % [x, c.r, c.g, c.b])
	quit()
```


```console
$ godot --no-header --path shaders --script res://varyings/varyings.gd
x =  0: smooth 0.00  flat 0.00  local_pos.y / 10 = 0.55
x = 25: smooth 0.25  flat 0.00  local_pos.y / 10 = 0.55
x = 50: smooth 0.51  flat 0.00  local_pos.y / 10 = 0.55
x = 75: smooth 0.75  flat 0.00  local_pos.y / 10 = 0.55
x = 99: smooth 1.00  flat 0.00  local_pos.y / 10 = 0.55
```

The smooth varying goes from 0 to 1 across the rect. (The value at x = 50 is 0.51, not 0.50, because pixel 50's center is at 50.5.) The flat varying is 0 everywhere: a `ColorRect` is two triangles, and for both of them the **provoking vertex** (the one vertex whose value a flat varying takes; which corner that is depends on the graphics API and the order of the vertices) is a left corner. Flat varyings are useful for per-triangle data such as a material index or a face ID; do not rely on which vertex provides the value unless you control the mesh.

**Moving work from `fragment()` to `vertex()`.** Anything that changes linearly across a triangle can be computed per vertex and interpolated for free: world positions, view directions for simple effects, scrolling UVs. Anything non-linear (a `smoothstep` edge, a texture lookup, lighting with sharp highlights) must stay per fragment, because interpolation would blur it.

---

## 8. Shader types, processor functions and render modes

The first line of a shader, `shader_type X;`, decides what the shader is for, which processor functions it may define, which built-ins exist and which render modes are allowed.

| `shader_type` | Used by | Processor functions |
|---|---|---|
| `canvas_item` | 2D nodes and `Control`s (`CanvasItem.material`) | `vertex()`, `fragment()`, `light()` |
| `spatial` | 3D meshes, `MultiMeshInstance3D`, particle meshes, `Trail3D`, `CSG` shapes | `vertex()`, `fragment()`, `light()` |
| `particles` | `GPUParticles2D/3D.process_material` | `start()`, `process()` |
| `sky` | `Sky.sky_material` in a `WorldEnvironment` | `sky()` |
| `fog` | `FogVolume.material` (volumetric fog) | `fog()` |
| `texture_blit` | `DrawableTexture2D.blit_rect()` | `blit()` |

**Render modes** are switches that change the code Godot generates around your functions. They go on one line after `shader_type`, separated by commas: `render_mode unshaded, cull_disabled, blend_add;`.

All tables below list the built-ins as the official reference documents them for 4.8, and every name in them was compiled in a test shader with 4.8.0 for this guide. `in` means read-only, `out` write-only, `inout` both. `TIME` (seconds since start, `in float`), `PI`, `TAU` and `E` exist in every shader type.

### `canvas_item`

**Render modes**: `blend_mix` (default), `blend_add`, `blend_sub`, `blend_mul`, `blend_premul_alpha`, `blend_disabled`, `unshaded` (ignore `Light2D`s), `light_only` (draw only where lit), `skip_vertex_transform` (you transform `VERTEX` yourself), `world_vertex_coords` (`VERTEX` is in world/canvas space instead of local space).

| Function | Built-ins |
|---|---|
| `vertex()` | `in mat4 MODEL_MATRIX` (local → world), `in mat4 CANVAS_MATRIX` (world → screen), `in mat4 SCREEN_MATRIX` (screen → clip), `in int INSTANCE_ID`, `in vec4 INSTANCE_CUSTOM`, `in bool AT_LIGHT_PASS`, `in vec2 TEXTURE_PIXEL_SIZE`, `inout vec2 VERTEX` (local space, in pixels), `in int VERTEX_ID`, `inout vec2 UV`, `inout vec4 COLOR` (vertex color × modulate), `inout float POINT_SIZE`, `in vec4 CUSTOM0`, `in vec4 CUSTOM1` |
| `fragment()` | `in vec4 FRAGCOORD` (pixel position; `.xy` in pixels), `in vec2 SCREEN_PIXEL_SIZE` (1 / viewport size), `in vec4 REGION_RECT`, `in vec2 POINT_COORD`, `sampler2D TEXTURE`, `in vec2 TEXTURE_PIXEL_SIZE` (1 / texture size), `in bool AT_LIGHT_PASS`, `sampler2D SPECULAR_SHININESS_TEXTURE`, `in vec4 SPECULAR_SHININESS`, `in vec2 UV`, `in vec2 SCREEN_UV`, `inout vec3 NORMAL`, `sampler2D NORMAL_TEXTURE`, `out vec3 NORMAL_MAP`, `out float NORMAL_MAP_DEPTH`, `inout vec2 VERTEX`, `inout vec2 SHADOW_VERTEX`, `inout vec3 LIGHT_VERTEX`, `inout vec4 COLOR` |
| `light()` | `in vec4 FRAGCOORD`, `in vec3 NORMAL`, `in vec4 COLOR`, `in vec2 UV`, `sampler2D TEXTURE`, `in vec2 TEXTURE_PIXEL_SIZE`, `in vec2 SCREEN_UV`, `in vec2 POINT_COORD`, `in vec4 LIGHT_COLOR`, `in float LIGHT_ENERGY`, `in vec3 LIGHT_POSITION`, `in vec3 LIGHT_DIRECTION`, `in bool LIGHT_IS_DIRECTIONAL`, `in vec3 LIGHT_VERTEX`, `inout vec4 LIGHT`, `in vec4 SPECULAR_SHININESS`, `out vec4 SHADOW_MODULATE` |

`canvas_item` shaders can also read the 2D **signed distance field** that `LightOccluder2D`s generate (enable `sdf_collision` on them): `texture_sdf(vec2 sdf_pos)`, `texture_sdf_normal(vec2 sdf_pos)`, `sdf_to_screen_uv(vec2)` and `screen_uv_to_sdf(vec2)`. That is how 2D shaders do soft shadows, ray-marched light shafts or particles that avoid walls.

Note that in `fragment()`, `UV` is `in`: you cannot assign to it (copy it into a local variable instead), and `VERTEX` is in the space chosen by the render mode.

### `spatial`

**Render modes**:

| Group | Modes |
|---|---|
| Blending | `blend_mix` (default), `blend_add`, `blend_sub`, `blend_mul`, `blend_premul_alpha` |
| Depth | `depth_draw_opaque` (default), `depth_draw_always`, `depth_draw_never`, `depth_prepass_alpha`, `depth_test_disabled`, `depth_test_default`, `depth_test_inverted` |
| Culling | `cull_back` (default), `cull_front`, `cull_disabled` |
| Lighting models | `diffuse_burley` (default), `diffuse_lambert`, `diffuse_lambert_wrap`, `diffuse_toon`, `specular_schlick_ggx` (default), `specular_toon`, `specular_disabled` |
| Lighting switches | `unshaded`, `vertex_lighting` (per-vertex lighting, cheap), `shadows_disabled` (receive no shadows), `ambient_light_disabled`, `shadow_to_opacity` (shadow catcher for AR), `fog_disabled`, `sss_mode_skin` |
| Transform | `skip_vertex_transform`, `world_vertex_coords`, `particle_trails` (for meshes used as particle trails) |
| Anti-aliasing | `alpha_to_coverage`, `alpha_to_coverage_and_one` |
| Debug | `wireframe`, `debug_shadow_splits` |

Spatial shaders can also use the **stencil buffer** (experimental, since 4.5) with a separate `stencil_mode` line, for example `stencil_mode write, compare_always, 2;` on one material and `stencil_mode read, compare_equal, 2;` on another (the flags are `read`, `write`, `write_if_depth_fail` and a comparison: `compare_always`, `compare_equal`, `compare_not_equal`, `compare_less`, `compare_less_or_equal`, `compare_greater`, `compare_greater_or_equal`; the number is the reference value). Stencil reads only work for transparent materials. Use it for portals, x-ray silhouettes and outlines.

Global built-ins in every spatial function: `in bool OUTPUT_IS_SRGB`, `in float CLIP_SPACE_FAR`, `in bool IS_MULTIVIEW`, `in bool IN_SHADOW_PASS` (true while rendering shadow maps: skip expensive work there).

| Function | Built-ins |
|---|---|
| `vertex()` | **Camera and view**: `in vec2 VIEWPORT_SIZE`, `in mat4 VIEW_MATRIX`, `in mat4 INV_VIEW_MATRIX`, `in mat4 MAIN_CAM_INV_VIEW_MATRIX`, `in mat4 INV_PROJECTION_MATRIX`, `inout mat4 PROJECTION_MATRIX`, `in vec3 CAMERA_POSITION_WORLD`, `in vec3 CAMERA_DIRECTION_WORLD`, `in uint CAMERA_VISIBLE_LAYERS`, `in int VIEW_INDEX`, `in int VIEW_MONO_LEFT`, `in int VIEW_RIGHT`, `in vec3 EYE_OFFSET`. **Node**: `in mat4 MODEL_MATRIX`, `in mat3 MODEL_NORMAL_MATRIX`, `inout mat4 MODELVIEW_MATRIX`, `inout mat3 MODELVIEW_NORMAL_MATRIX`, `in vec3 NODE_POSITION_WORLD`, `in vec3 NODE_POSITION_VIEW`, `in int INSTANCE_ID`, `in vec4 INSTANCE_CUSTOM`. **Vertex**: `inout vec3 VERTEX` (model space), `in int VERTEX_ID`, `inout vec3 NORMAL`, `inout vec3 TANGENT`, `inout vec3 BINORMAL`, `inout vec2 UV`, `inout vec2 UV2`, `inout vec4 COLOR`, `inout float POINT_SIZE`, `in uvec4 BONE_INDICES`, `in vec4 BONE_WEIGHTS`, `in vec4 CUSTOM0`...`CUSTOM3`. **Outputs**: `out vec4 POSITION` (overrides the final clip-space position), `out float ROUGHNESS`, `out float Z_CLIP_SCALE` |
| `fragment()` | **Inputs**: `in vec2 VIEWPORT_SIZE`, `in vec4 FRAGCOORD`, `in bool FRONT_FACING`, `in vec3 VIEW` (fragment → camera, view space), `in vec2 UV`, `in vec2 UV2`, `in vec4 COLOR`, `in vec2 POINT_COORD`, `in vec3 VERTEX` (view space), `in vec2 SCREEN_UV`, the camera/node matrices and positions as in `vertex()`. **Geometry outputs**: `inout vec3 NORMAL`, `inout vec3 TANGENT`, `inout vec3 BINORMAL`, `out vec3 NORMAL_MAP`, `out float NORMAL_MAP_DEPTH`, `out vec3 BENT_NORMAL_MAP`, `inout vec3 LIGHT_VERTEX`, `out float DEPTH`. **Surface (PBR) outputs**: `out vec3 ALBEDO`, `out float ALPHA`, `out float ALPHA_SCISSOR_THRESHOLD`, `out float ALPHA_HASH_SCALE`, `out float ALPHA_ANTIALIASING_EDGE`, `out vec2 ALPHA_TEXTURE_COORDINATE`, `out float PREMUL_ALPHA_FACTOR`, `out float METALLIC`, `out float SPECULAR`, `out float ROUGHNESS`, `out float RIM`, `out float RIM_TINT`, `out float CLEARCOAT`, `out float CLEARCOAT_ROUGHNESS`, `out float ANISOTROPY`, `out vec2 ANISOTROPY_FLOW`, `out float SSS_STRENGTH`, `out vec4 SSS_TRANSMITTANCE_COLOR`, `out float SSS_TRANSMITTANCE_DEPTH`, `out float SSS_TRANSMITTANCE_BOOST`, `inout vec3 BACKLIGHT`, `out float AO`, `out float AO_LIGHT_AFFECT`, `out vec3 EMISSION`, `out vec4 FOG`, `out vec4 RADIANCE`, `out vec4 IRRADIANCE`, `out float STREAMING_LOD` |
| `light()` | `in vec2 VIEWPORT_SIZE`, `in vec4 FRAGCOORD`, the matrices, `in vec3 NORMAL`, `in vec2 SCREEN_UV`, `in vec2 UV`, `in vec2 UV2`, `in vec3 VIEW`, `in vec3 LIGHT` (direction to the light), `in vec3 LIGHT_COLOR` (color × energy, × π), `in float SPECULAR_AMOUNT`, `in bool LIGHT_IS_DIRECTIONAL`, `in bool LIGHT_IS_AREA`, `in vec3 LIGHT_AREA_DIFFUSE_MULTIPLIER`, `in vec3 LIGHT_AREA_SPECULAR_MULTIPLIER`, `in float ATTENUATION` (distance and shadow), `in vec3 ALBEDO`, `in vec3 BACKLIGHT`, `in float METALLIC`, `in float ROUGHNESS`, `out vec3 DIFFUSE_LIGHT`, `out vec3 SPECULAR_LIGHT`, `out float ALPHA` |

How the spatial stages fit together:

- `vertex()` runs per vertex in **model space** (unless `world_vertex_coords`). After it, Godot multiplies `VERTEX` by `MODELVIEW_MATRIX` and `PROJECTION_MATRIX`, unless you set `POSITION` (full control, used for full-screen quads) or use `skip_vertex_transform` (then `VERTEX` must be in view space when `vertex()` ends).
- `fragment()` works in **view space**: `VERTEX`, `NORMAL` and `VIEW` are relative to the camera. To get world space use `INV_VIEW_MATRIX` (or pass a varying from `vertex()`).
- Writing `ALPHA` (or `ALPHA_SCISSOR_THRESHOLD`, `ALPHA_HASH_SCALE`) is what makes a material transparent. Writing `ALPHA` moves the material to the transparent pass even if you write `1.0`, with the sorting and overdraw costs that brings. Write it only when you need it.
- `light()` is called once per light per fragment and **adds** to `DIFFUSE_LIGHT` and `SPECULAR_LIGHT` (they start at zero). If a shader defines `light()`, Godot's built-in lighting model is replaced for direct lights; ambient light, reflections and GI still use the built-in code. `LIGHT_COLOR` already includes the light's energy and a factor of π, which is why the usual diffuse term is `ALBEDO * LIGHT_COLOR * ATTENUATION * max(dot(NORMAL, LIGHT), 0.0) / PI`.

### `particles`

A particle shader does not draw anything: it runs once per particle to **update its state** (transform, velocity, color, custom data), on the GPU. The particle node then draws its mesh once per particle with that state. `ParticleProcessMaterial` is a built-in particle shader with properties ([section 18](#18-particles-in-depth)).

**Render modes**: `keep_data` (do not reset data on restart), `disable_force` (ignore attractors), `disable_velocity` (do not move the particle by `VELOCITY` automatically), `collision_use_scale` (scale the collision radius with the particle).

| Function | Built-ins |
|---|---|
| `start()` and `process()` | `in float LIFETIME`, `in float DELTA`, `in uint NUMBER` (a unique number since the emitter started), `in uint INDEX` (slot 0..amount-1), `in mat4 EMISSION_TRANSFORM`, `in uint RANDOM_SEED`, `inout bool ACTIVE`, `inout vec4 COLOR`, `inout vec3 VELOCITY`, `inout mat4 TRANSFORM`, `inout vec4 CUSTOM` (`.y` is the age ratio 0..1 by convention, used by animation and the built-in material), `inout float MASS`, `in vec4 USERDATA1`...`USERDATA6`, `in uint FLAG_EMIT_POSITION`, `FLAG_EMIT_ROT_SCALE`, `FLAG_EMIT_VELOCITY`, `FLAG_EMIT_COLOR`, `FLAG_EMIT_CUSTOM`, `in vec3 EMITTER_VELOCITY`, `in float INTERPOLATE_TO_END`, `in float AMOUNT_RATIO` |
| `start()` only | `in bool RESTART_POSITION`, `in bool RESTART_ROT_SCALE`, `in bool RESTART_VELOCITY`, `in bool RESTART_COLOR`, `in bool RESTART_CUSTOM` |
| `process()` only | `in bool RESTART`, `in bool COLLIDED`, `in vec3 COLLISION_NORMAL`, `in float COLLISION_DEPTH`, `in vec3 ATTRACTOR_FORCE` |

`emit_subparticle(mat4 xform, vec3 velocity, vec4 color, vec4 custom, uint flags)` emits a particle in the **sub-emitter** and returns whether it succeeded. (The 4.8 reference lists `AMOUNT_RATIO` as `uint`; the compiler treats it as a `float` between 0 and 1, which is what `GPUParticles3D.amount_ratio` is.)

### `sky`

**Render modes**: `use_half_res_pass`, `use_quarter_res_pass` (also render the sky at lower resolution, readable as `HALF_RES_COLOR`/`QUARTER_RES_COLOR`, for expensive clouds), `disable_fog` (fog does not cover the sky).

| Where | Built-ins |
|---|---|
| Global | `in vec3 POSITION` (camera position), `samplerCube RADIANCE` (the radiance cubemap, readable only when `!AT_CUBEMAP_PASS`), `in bool AT_HALF_RES_PASS`, `in bool AT_QUARTER_RES_PASS`, `in bool AT_CUBEMAP_PASS`, and for the first four `DirectionalLight3D`s (`X` = 0..3): `in bool LIGHTX_ENABLED`, `in float LIGHTX_ENERGY`, `in vec3 LIGHTX_DIRECTION`, `in vec3 LIGHTX_COLOR`, `in float LIGHTX_SIZE` |
| `sky()` | `in vec3 EYEDIR` (normalized view direction), `in vec2 SCREEN_UV`, `in vec2 SKY_COORDS` (equirectangular UV), `in vec4 HALF_RES_COLOR`, `in vec4 QUARTER_RES_COLOR`, `out vec3 COLOR`, `out float ALPHA` (only in the half/quarter passes), `out vec4 FOG` |

The sky shader runs in several **passes**: once to draw the visible background, and also into a **radiance cubemap** that Godot uses for reflections and ambient light (`AT_CUBEMAP_PASS` is true then). Expensive details that should not reflect (stars, small clouds) can be skipped in the cubemap pass.

### `fog`

| Function | Built-ins |
|---|---|
| `fog()` | `in vec3 WORLD_POSITION`, `in vec3 OBJECT_POSITION`, `in vec3 UVW` (0..1 across the volume), `in vec3 SIZE`, `in float SDF` (signed distance to the volume's shape, negative inside), `out vec3 ALBEDO`, `out float DENSITY`, `out vec3 EMISSION` |

A fog shader runs per **froxel** (a cell of the frustum-aligned 3D grid that volumetric fog uses), not per pixel. It needs volumetric fog enabled in the `Environment`; Forward+ only.

### `texture_blit`

`texture_blit` shaders draw into a `DrawableTexture2D`, a texture you paint into on the GPU with `blit_rect()`: decals that accumulate, painting games, fog of war, footprints on snow.

| Where | Built-ins |
|---|---|
| Render modes | `blend_disabled` (default), `blend_mix`, `blend_add`, `blend_sub`, `blend_mul` |
| `blit()` | `in vec4 FRAGCOORD`, `in vec2 UV`, `in vec4 MODULATE`, `out vec4 COLOR0`, `out vec4 COLOR1`, `out vec4 COLOR2`, `out vec4 COLOR3` (`COLOR1`-`COLOR3` go to the `extra_targets` of `blit_rect_multi()`). Source textures are uniforms with `hint_blit_source0` ... `hint_blit_source3`. |

```glsl
// file: shaders/blit/stamp.gdshader
shader_type texture_blit;
render_mode blend_mix;

// The texture passed to blit_rect() as `source`.
uniform sampler2D source_tex : hint_blit_source0;
uniform float softness = 0.2;

void blit() {
	// A round, soft brush stamp tinted by the modulate color.
	float d = length(UV - vec2(0.5)) * 2.0;
	float alpha = 1.0 - smoothstep(1.0 - softness, 1.0, d);
	COLOR0 = texture(source_tex, UV) * MODULATE * vec4(1.0, 1.0, 1.0, alpha);
}
```


```gdscript
# file: shaders/blit/paint.gd
extends SceneTree
## Paints into a DrawableTexture2D on the GPU with a texture_blit shader.

func _initialize() -> void:
	var canvas := DrawableTexture2D.new()
	canvas.setup(64, 64, DrawableTexture2D.DRAWABLE_FORMAT_RGBA8, Color.WHITE)

	var brush := ShaderMaterial.new()
	brush.shader = load("res://blit/stamp.gdshader")
	var img := Image.create(1, 1, false, Image.FORMAT_RGBA8)
	img.fill(Color.WHITE)
	var source := ImageTexture.create_from_image(img)

	# Two stamps: red on the left, blue on the right, overlapping in the middle.
	canvas.blit_rect(Rect2i(0, 16, 40, 32), source, Color(1, 0, 0, 1), 0, brush)
	canvas.blit_rect(Rect2i(24, 16, 40, 32), source, Color(0, 0, 1, 0.5), 0, brush)

	await RenderingServer.frame_post_draw
	var result := canvas.get_image()
	for p: Vector2i in [Vector2i(2, 2), Vector2i(12, 32), Vector2i(32, 32), Vector2i(52, 32)]:
		print("pixel %s: %s" % [p, result.get_pixelv(p)])
	quit()
```


```console
$ godot --no-header --path shaders --script res://blit/paint.gd
pixel (2, 2): (1.0, 1.0, 1.0, 1.0)
pixel (12, 32): (1.0, 0.0, 0.0, 1.0)
pixel (32, 32): (0.502, 0.0, 0.498, 1.0)
pixel (52, 32): (0.502, 0.502, 1.0, 1.0)
```

The corner stays white, the left stamp is pure red, the middle is red mixed 50% with the half-transparent blue stamp, and the right is blue mixed 50% with white. The built-in `BlitMaterial` does the same without code (blend modes `MIX`, `ADD`, `SUB`, `MUL`, `DISABLED`, and **new in 4.8** `BLEND_MODE_PREMULTIPLIED_ALPHA`).

---

## 9. Reading the screen, depth and normals

Some effects need to know what has already been drawn: refraction, heat haze, water that shows what is underneath, blur behind a UI panel, soft particles, foam where water meets the shore, outlines. The shader cannot read the framebuffer it is drawing into, so Godot gives it a **copy**, through three special sampler hints:

| Hint | Contains | Renderers |
|---|---|---|
| `hint_screen_texture` | The color of the screen **before** this object is drawn | All |
| `hint_depth_texture` | The depth buffer of the opaque pass (3D) | All three (3D only) |
| `hint_normal_roughness_texture` | View-space normals (`.xyz`, mapped to 0..1) and roughness (`.w`) of opaque surfaces | Forward+ only |

```glsl
uniform sampler2D screen_tex : hint_screen_texture, filter_linear_mipmap, repeat_disable;
uniform sampler2D depth_tex : hint_depth_texture, filter_nearest, repeat_disable;
uniform sampler2D nr_tex : hint_normal_roughness_texture, filter_nearest, repeat_disable;
```

Read them at `SCREEN_UV`, the fragment's position on screen in 0..1. (Godot 3 had built-in `SCREEN_TEXTURE` and `DEPTH_TEXTURE`; they were removed in 4.0 in favor of these hints.)

### When the copy is made

- **3D.** The screen texture is copied once, **after the opaque pass and the sky, before transparent objects**. A transparent object that reads it sees opaque objects and the sky, but not other transparent objects, not even ones drawn before it. The depth texture likewise holds only opaque surfaces. Reading them makes a material transparent automatically.
- **2D.** The first node in a frame that uses `hint_screen_texture` makes Godot copy the screen to a **back buffer**; later nodes reuse that copy and do not see each other. To copy again, put a `BackBufferCopy` node before the next node that reads the screen (it can copy the whole viewport or only a rectangle; reading outside the copied rectangle gives garbage).
- The screen texture has **mipmaps** when you use a `*_mipmap` filter hint, so `textureLod(screen_tex, SCREEN_UV, 3.0)` is a cheap blur.

### Reconstructing positions from depth

The depth texture stores non-linear values, and since Godot 4.3 it is **reversed-Z** (1.0 at the near plane, 0.0 at the far plane), so do not use the raw value as distance. Turn it into a view-space position with the inverse projection matrix:

```glsl
float depth = texture(depth_tex, SCREEN_UV).x;
#if CURRENT_RENDERER == RENDERER_COMPATIBILITY
vec3 ndc = vec3(SCREEN_UV, depth) * 2.0 - 1.0;   // OpenGL: z in -1..1
#else
vec3 ndc = vec3(SCREEN_UV * 2.0 - 1.0, depth);   // Vulkan/D3D12/Metal: z in 0..1
#endif
vec4 view = INV_PROJECTION_MATRIX * vec4(ndc, 1.0);
view.xyz /= view.w;
float linear_depth = -view.z;                       // distance in front of the camera, in meters
vec3 world = (INV_VIEW_MATRIX * vec4(view.xyz, 1.0)).xyz;   // world position of what is behind
```

Compare `linear_depth` with the depth of the current fragment (`-VERTEX.z` in a spatial `fragment()`) to know how far behind the current surface the scene is: that difference drives water foam, soft particles and intersection glows ([section 12](#12-3d-cookbook)).

### Normal and roughness

```glsl
vec4 nr = texture(nr_tex, SCREEN_UV);
vec3 view_normal = nr.xyz * 2.0 - 1.0;   // view space
float roughness = nr.w;
```

Forward+ fills this buffer during the depth prepass; edge-detection outlines ([section 15](#15-post-processing)) use it together with depth.

---

## 10. Shader errors and debugging

### Reading a compile error

Shaders are compiled when the renderer needs them, not when the file loads. When compilation fails, Godot prints the code around the error, the message, and where the shader was used from. A small script that compiles shaders on request is handy for checking files from the command line (and in CI):

```gdscript
# file: shaders/tools/check.gd
extends SceneTree
## Compiles each shader given after `--` and reports how many uniforms it has.
## Compile errors are printed by the renderer while this runs.
## Usage: godot --path shaders --script res://tools/check.gd -- res://a.gdshader ...

func _initialize() -> void:
	for path: String in OS.get_cmdline_user_args():
		var shader := load(path) as Shader
		# Asking for the uniform list makes the renderer compile the shader now.
		var count := shader.get_shader_uniform_list().size()
		print("checked %s (%d uniforms)" % [path.get_file(), count])
	quit()
```


A typical mistake, mixing `float` and `int`:

```glsl
// file: shaders/errors/types.gdshader
shader_type spatial;

uniform int steps = 4;

void fragment() {
	float band = floor(TIME / steps);
	ALBEDO = vec3(band);
}
```


```console
$ godot --no-header --path shaders --script res://tools/check.gd -- res://errors/types.gdshader
--res://errors/types.gdshader--
    5 |
    6 | void fragment() {
E   7->  float band = floor(TIME / steps);
    8 |  ALBEDO = vec3(band);
    9 | }
SHADER ERROR: Invalid arguments to operator '/': 'float, int'.
          at: (null) (res://errors/types.gdshader:7)
          GDScript backtrace (most recent call first):
              [0] _initialize (res://tools/check.gd:11)
ERROR: Shader compilation failed.
   at: set_code (servers/rendering/renderer_rd/forward_clustered/scene_shader_forward_clustered.cpp:185)
   GDScript backtrace (most recent call first):
       [0] _initialize (res://tools/check.gd:11)
checked types.gdshader (0 uniforms)
```

How to read it:

1. `--res://errors/types.gdshader--` names the file (`--Main Shader--` for a shader without a file).
2. The excerpt marks the failing line with `E` and an arrow, with two lines of context before and after.
3. `SHADER ERROR:` is the message; `at: (null) (res://errors/types.gdshader:7)` repeats the file and line (line 7, because the first line of every file in this guide is the `// file:` comment).
4. The `GDScript backtrace` shows which script line caused the compilation (here, asking for the uniform list).
5. `ERROR: Shader compilation failed.` comes from the renderer that tried to compile it (`forward_clustered` is the Forward+ renderer, `renderer_canvas_render_rd` the 2D renderer, `gles3` the Compatibility renderer). The material then renders as nothing (2D) or is skipped (3D).

The fix is `floor(TIME / float(steps))`. More errors you will meet:

```glsl
// file: shaders/errors/stage.gdshader
shader_type spatial;

void vertex() {
	ALBEDO = vec3(1.0, 0.0, 0.0);
}
```


```glsl
// file: shaders/errors/readonly.gdshader
shader_type canvas_item;

void fragment() {
	UV = UV * 2.0;
	COLOR = texture(TEXTURE, UV);
}
```


```glsl
// file: shaders/errors/semicolon.gdshader
shader_type canvas_item;

void fragment() {
	vec2 uv = UV * 2.0
	COLOR = texture(TEXTURE, uv);
}
```


```console
$ godot --no-header --path shaders --script res://tools/check.gd -- res://errors/stage.gdshader res://errors/readonly.gdshader res://errors/semicolon.gdshader
--res://errors/stage.gdshader--
    3 |
    4 | void vertex() {
E   5->  ALBEDO = vec3(1.0, 0.0, 0.0);
    6 | }
    7 |
SHADER ERROR: Unknown identifier in expression: 'ALBEDO'.
          at: (null) (res://errors/stage.gdshader:5)
          GDScript backtrace (most recent call first):
              [0] _initialize (res://tools/check.gd:11)
ERROR: Shader compilation failed.
   at: set_code (servers/rendering/renderer_rd/forward_clustered/scene_shader_forward_clustered.cpp:185)
   GDScript backtrace (most recent call first):
       [0] _initialize (res://tools/check.gd:11)
checked stage.gdshader (0 uniforms)
--res://errors/readonly.gdshader--
    3 |
    4 | void fragment() {
E   5->  UV = UV * 2.0;
    6 |  COLOR = texture(TEXTURE, UV);
    7 | }
SHADER ERROR: Constants cannot be modified.
          at: (null) (res://errors/readonly.gdshader:5)
          GDScript backtrace (most recent call first):
              [0] _initialize (res://tools/check.gd:11)
ERROR: Shader compilation failed.
   at: set_code (servers/rendering/renderer_rd/renderer_canvas_render_rd.cpp:1589)
   GDScript backtrace (most recent call first):
       [0] _initialize (res://tools/check.gd:11)
checked readonly.gdshader (0 uniforms)
--res://errors/semicolon.gdshader--
    4 | void fragment() {
    5 |  vec2 uv = UV * 2.0
E   6->  COLOR = texture(TEXTURE, uv);
    7 | }
    8 |
SHADER ERROR: Expected a ',' or ';'.
          at: (null) (res://errors/semicolon.gdshader:6)
          GDScript backtrace (most recent call first):
              [0] _initialize (res://tools/check.gd:11)
ERROR: Shader compilation failed.
   at: set_code (servers/rendering/renderer_rd/renderer_canvas_render_rd.cpp:1589)
   GDScript backtrace (most recent call first):
       [0] _initialize (res://tools/check.gd:11)
checked semicolon.gdshader (0 uniforms)
```

- *"Unknown identifier in expression: 'ALBEDO'"* in `vertex()`: built-ins exist only in their stage. `ALBEDO` is a `fragment()` output.
- *"Constants cannot be modified"* for `UV = ...` in a `canvas_item` `fragment()`: `UV` is `in` there. The message talks about constants because read-only built-ins are treated like constants.
- A missing semicolon is reported on the **next** line, as in most C-like languages.

### Preprocessor errors

Preprocessor errors are reported differently. A missing include file or an `#error` directive does not print its own message at run time: the preprocessor gives up, the raw text reaches the parser, and you see the tokenizer error on the first directive:

```glsl
// file: shaders/errors/include.gdshader
shader_type spatial;

#include "res://errors/missing.gdshaderinc"

void fragment() {
	ALBEDO = vec3(1.0);
}
```


```glsl
// file: shaders/errors/guard.gdshader
shader_type spatial;

#if CURRENT_RENDERER == RENDERER_COMPATIBILITY
#error "This shader needs the depth texture of Forward+ or Mobile."
#endif

void fragment() {
	ALBEDO = vec3(1.0);
}
```


```console
$ godot --no-header --path shaders --script res://tools/check.gd -- res://errors/include.gdshader
--res://errors/include.gdshader--
    2 | shader_type spatial;
    3 |
E   4-> #include "res://errors/missing.gdshaderinc"
    5 |
    6 | void fragment() {
SHADER ERROR: Tokenizer: Unknown character #35: '#'
          at: (null) (res://errors/include.gdshader:4)
          GDScript backtrace (most recent call first):
              [0] _initialize (res://tools/check.gd:11)
ERROR: Shader compilation failed.
   at: set_code (servers/rendering/renderer_rd/forward_clustered/scene_shader_forward_clustered.cpp:185)
   GDScript backtrace (most recent call first):
       [0] _initialize (res://tools/check.gd:11)
checked include.gdshader (0 uniforms)
$ godot --no-header --path shaders --script res://tools/check.gd -- res://errors/guard.gdshader
checked guard.gdshader (0 uniforms)
$ godot --no-header --path shaders --rendering-method gl_compatibility --script res://tools/check.gd -- res://errors/guard.gdshader
...
--res://errors/guard.gdshader--
    2 | shader_type spatial;
    3 |
E   4-> #if CURRENT_RENDERER == RENDERER_COMPATIBILITY
    5 | #error "This shader needs the depth texture of Forward+ or Mobile."
    6 | #endif
SHADER ERROR: Tokenizer: Unknown character #35: '#'
          at: (null) (res://errors/guard.gdshader:4)
          GDScript backtrace (most recent call first):
              [0] _initialize (res://tools/check.gd:11)
ERROR: Shader compilation failed.
   at: set_code (drivers/gles3/storage/material_storage.cpp:3134)
   GDScript backtrace (most recent call first):
       [0] _initialize (res://tools/check.gd:11)
checked guard.gdshader (0 uniforms)
```

`guard.gdshader` compiles on Forward+ and fails on Compatibility, as intended, but the `#error` text only appears in the editor. In the **shader editor**, preprocessor errors are shown with their real message (*"Shader include file does not exist"*, or the `#error` text) in the error panel below the code, and the failing line is highlighted. So: if a run-time log says *"Unknown character #35: '#'"*, open the shader in the editor to see the real cause.

### Warnings

The shader compiler also produces **warnings**: unused uniforms, varyings, functions, constants, structs and local variables, float comparisons with `==`, writing `POSITION` in a way that skips the projection (`magic_position_write`) and exceeding device limits. They are shown in the shader editor. Configure them in **Project Settings → Debug → Shader Language** (`debug/shader_language/warnings/*`), including `treat_warnings_as_errors`.

### Debugging techniques

There is no debugger that steps through a shader in Godot. What works:

- **Output the value as a color.** `COLOR = vec4(vec3(value), 1.0);` or `ALBEDO = ...` (with `render_mode unshaded` in 3D so lighting does not change it). Map ranges first: `fract()` to see repeating values, `value * 0.5 + 0.5` for -1..1 values like normals, `vec3(value > 0.5)` for a threshold. Remember that 3D output goes through tonemapping and the sRGB conversion, so numbers do not come out unchanged.
- **Read pixels back** in a test (`get_viewport().get_texture().get_image().get_pixel()`), as this guide does. The [shader calculator](#a-shader-calculator) is the extreme version.
- **Viewport debug draw modes**: the 3D viewport's **Perspective menu → Display** (`Unshaded`, `Wireframe`, `Overdraw`, `Lighting`, `Normal Buffer`, ...) or, in a running game, `get_viewport().debug_draw = Viewport.DEBUG_DRAW_OVERDRAW`. Overdraw shows how many times each pixel was shaded.
- **Look at the generated code**: in the editor, the **Inspect Native Shader Code** action (in the context menu of a material in the inspector) shows the full GLSL that Godot built around your code; `Material.inspect_native_shader_code()` opens the same window from a `@tool` script.
- **GPU capture tools**: RenderDoc (Vulkan and OpenGL), PIX (Direct3D 12), Xcode (Metal) capture a frame and show every draw call, texture and pipeline state. Run Godot with `--gpu-validation` and `--generate-spirv-debug-info` to get readable shaders in the capture. GPU profiling is in [guide 14](14-export-debugging-performance-and-testing.md).

---

## 11. 2D cookbook

Five classic 2D effects, all in one scene so that one command renders them side by side. The sprite is an SVG drawn for this guide (SVG is XML, so the file can carry a `<!-- file: -->` comment); Godot imports it as a texture.

```xml
<!-- file: shaders/art/hero.svg -->
<svg xmlns="http://www.w3.org/2000/svg" width="96" height="96" viewBox="0 0 96 96">
  <!-- A small creature with a transparent margin (outline shaders need room). -->
  <ellipse cx="34" cy="82" rx="10" ry="5" fill="#5a3020"/>
  <ellipse cx="62" cy="82" rx="10" ry="5" fill="#5a3020"/>
  <circle cx="48" cy="50" r="32" fill="#d94040"/>
  <ellipse cx="48" cy="62" rx="18" ry="14" fill="#f2c27a"/>
  <circle cx="37" cy="40" r="8" fill="#ffffff"/>
  <circle cx="59" cy="40" r="8" fill="#ffffff"/>
  <circle cx="39" cy="41" r="4" fill="#20202a"/>
  <circle cx="61" cy="41" r="4" fill="#20202a"/>
  <path d="M22 24 L30 8 L38 22 Z" fill="#d94040"/>
  <path d="M58 22 L66 8 L74 24 Z" fill="#d94040"/>
</svg>
```


The background is itself a tiny shader: diagonal stripes computed from `FRAGCOORD`, so the water distortion has something to bend.

```glsl
// file: shaders/cook2d/background.gdshader
shader_type canvas_item;

// Diagonal stripes, so that distortion effects have something to distort.
uniform vec4 color_a : source_color = vec4(0.85, 0.88, 0.95, 1.0);
uniform vec4 color_b : source_color = vec4(0.72, 0.78, 0.9, 1.0);
uniform float stripe_px = 24.0;

void fragment() {
	float s = step(0.5, fract((FRAGCOORD.x + FRAGCOORD.y) / stripe_px));
	COLOR = mix(color_a, color_b, s);
}
```


### Dissolve

A noise texture decides, per pixel, **when** the pixel disappears: pixels whose noise value is below a moving threshold are discarded, and the band just above the threshold is tinted to look like burning edges. Animate `progress` from 0 to 1 (with a `Tween`, see [section 16](#16-driving-shaders-from-gdscript)).

```glsl
// file: shaders/cook2d/dissolve.gdshader
shader_type canvas_item;

uniform sampler2D noise_tex : repeat_enable;
uniform float progress : hint_range(0.0, 1.0) = 0.0;
uniform float edge_width : hint_range(0.0, 0.3) = 0.08;
uniform vec4 edge_color : source_color = vec4(1.0, 0.55, 0.1, 1.0);

void fragment() {
	float n = texture(noise_tex, UV).r;
	// Threshold runs from -edge_width (nothing removed) to 1.0 (all removed),
	// so progress 0 shows no edge and progress 1 removes every pixel.
	float threshold = mix(-edge_width, 1.0, progress);
	if (n < threshold) {
		discard;
	}
	// 1.0 right at the cut, fading to 0.0 edge_width further in.
	float edge = 1.0 - smoothstep(threshold, threshold + edge_width, n);
	COLOR.rgb = mix(COLOR.rgb, edge_color.rgb, edge * step(0.001, progress));
}
```


`discard` removes the pixel entirely (alpha would also work in 2D). The `step(0.001, progress)` hides the edge color when nothing is dissolved yet. Swap the noise for a gradient texture and the sprite dissolves from one side instead; use a `GradientTexture1D` for `edge_color` to get fire that goes from yellow to red.

### Outline

The outline is drawn where the sprite is transparent but one of its neighbors, `width_px` pixels away, is not. Eight texture reads give a smooth enough ring:

```glsl
// file: shaders/cook2d/outline.gdshader
shader_type canvas_item;

uniform vec4 outline_color : source_color = vec4(1.0, 1.0, 1.0, 1.0);
uniform float width_px : hint_range(0.0, 8.0) = 3.0;

const vec2 DIRECTIONS[8] = {
	vec2(1.0, 0.0), vec2(-1.0, 0.0), vec2(0.0, 1.0), vec2(0.0, -1.0),
	vec2(0.707, 0.707), vec2(-0.707, 0.707), vec2(0.707, -0.707), vec2(-0.707, -0.707)
};

void fragment() {
	// The largest alpha among 8 neighbors at distance width_px: 1.0 near the shape.
	vec2 step_uv = TEXTURE_PIXEL_SIZE * width_px;
	float neighbor_alpha = 0.0;
	for (int i = 0; i < 8; i++) {
		neighbor_alpha = max(neighbor_alpha, texture(TEXTURE, UV + DIRECTIONS[i] * step_uv).a);
	}
	vec4 outline = vec4(outline_color.rgb, outline_color.a * neighbor_alpha);
	// COLOR already holds the texture times modulate: draw it over the outline.
	COLOR = mix(outline, COLOR, COLOR.a);
}
```


Two things to know. The outline can only be drawn **inside the sprite's rectangle**, so the texture needs a transparent margin as wide as the outline (the SVG has one); otherwise grow the quad in `vertex()` (`VERTEX += (UV * 2.0 - 1.0) * width_px;` and adjust `UV` to match). And `TEXTURE_PIXEL_SIZE` makes the width independent of the texture's resolution.

### Palette swap

Replacing colors lets one sprite serve as several characters or teams. This version matches up to four colors with a tolerance and keeps the difference to the matched color, so anti-aliased edges and shading survive. The colors come in as **uniform arrays**:

```glsl
// file: shaders/cook2d/palette_swap.gdshader
shader_type canvas_item;

// Up to 4 colors to replace. Colors closer than `tolerance` count as a match;
// the brightness difference is kept, so anti-aliased edges stay smooth.
uniform vec4 from_colors[4] : source_color;
uniform vec4 to_colors[4] : source_color;
uniform int count : hint_range(0, 4) = 0;
uniform float tolerance : hint_range(0.0, 1.0) = 0.25;

void fragment() {
	vec3 c = COLOR.rgb;
	for (int i = 0; i < count; i++) {
		float d = distance(c, from_colors[i].rgb);
		float match = 1.0 - smoothstep(tolerance * 0.5, tolerance, d);
		vec3 shifted = to_colors[i].rgb + (c - from_colors[i].rgb);
		c = mix(c, shifted, match);
	}
	COLOR.rgb = c;
}
```


A common alternative for pixel art is an **indexed palette**: draw the sprite in shades of gray where each gray level is a palette index, and look up the final color with `texelFetch(palette_tex, ivec2(int(COLOR.r * 255.0), palette_row), 0)` from a small palette texture with one row per variant. It is exact (no tolerance), and swapping the palette row switches the whole look.

### Water with the screen texture

A `ColorRect` covers the bottom of the swimmer. Its shader reads **what is already on screen** behind it with `hint_screen_texture`, shifts the read position with two sine waves, blurs it by reading a smaller mipmap, tints it and adds a bright surface line:

```glsl
// file: shaders/cook2d/water.gdshader
shader_type canvas_item;

// What is already on screen behind this ColorRect.
uniform sampler2D screen_tex : hint_screen_texture, filter_linear_mipmap, repeat_disable;
uniform vec4 water_color : source_color = vec4(0.1, 0.45, 0.75, 1.0);
uniform float tint : hint_range(0.0, 1.0) = 0.45;
uniform float distortion_px = 4.0;
uniform float blur_lod : hint_range(0.0, 4.0) = 1.0;

void fragment() {
	// Two waves in different directions; offsets are in pixels, converted to UV.
	vec2 wave = vec2(
		sin(UV.y * 60.0 + TIME * 3.0) + sin(UV.x * 23.0 - TIME * 1.7),
		cos(UV.x * 41.0 + TIME * 2.3));
	vec2 uv = SCREEN_UV + wave * distortion_px * SCREEN_PIXEL_SIZE;
	// textureLod with lod > 0 reads a smaller mipmap: a cheap blur.
	vec3 behind = textureLod(screen_tex, uv, blur_lod).rgb;
	vec3 color = mix(behind, water_color.rgb, tint);
	// A bright, wavy line at the top edge (UV.y = 0 is the top of the rect).
	float surface = 1.0 - smoothstep(0.0, 0.04, UV.y + wave.x * 0.004);
	COLOR = vec4(mix(color, vec3(0.9, 0.97, 1.0), surface), 1.0);
}
```


The offsets are written in pixels and converted with `SCREEN_PIXEL_SIZE`, so the effect looks the same at any resolution. Because the screen is copied once per frame before the first node that reads it, a second water rect drawn later would not see the first one; put a `BackBufferCopy` node in between if that matters ([section 9](#9-reading-the-screen-depth-and-normals)).

### Hit flash

The simplest and most used effect in action games. `flash` is an **instance uniform**, so the two sprites share one material but only one flashes:

```glsl
// file: shaders/cook2d/hit_flash.gdshader
shader_type canvas_item;

uniform vec4 flash_color : source_color = vec4(1.0);
// Per node, so enemies that share the material flash independently.
instance uniform float flash : hint_range(0.0, 1.0) = 0.0;

void fragment() {
	COLOR.rgb = mix(COLOR.rgb, flash_color.rgb, flash);
}
```


### The scene and the result

```ini
; file: shaders/cook2d/cook2d.tscn
[gd_scene format=3]

[ext_resource type="Texture2D" path="res://art/hero.svg" id="1_hero"]
[ext_resource type="Shader" path="res://cook2d/background.gdshader" id="2_bg"]
[ext_resource type="Shader" path="res://cook2d/dissolve.gdshader" id="3_dis"]
[ext_resource type="Shader" path="res://cook2d/outline.gdshader" id="4_out"]
[ext_resource type="Shader" path="res://cook2d/palette_swap.gdshader" id="5_pal"]
[ext_resource type="Shader" path="res://cook2d/water.gdshader" id="6_wat"]
[ext_resource type="Shader" path="res://cook2d/hit_flash.gdshader" id="7_hit"]

[sub_resource type="ShaderMaterial" id="Mat_bg"]
shader = ExtResource("2_bg")

[sub_resource type="FastNoiseLite" id="Noise_1"]
frequency = 0.04

[sub_resource type="NoiseTexture2D" id="NoiseTex_1"]
width = 96
height = 96
noise = SubResource("Noise_1")

[sub_resource type="ShaderMaterial" id="Mat_dissolve"]
shader = ExtResource("3_dis")
shader_parameter/noise_tex = SubResource("NoiseTex_1")
shader_parameter/progress = 0.45

[sub_resource type="ShaderMaterial" id="Mat_outline"]
shader = ExtResource("4_out")
shader_parameter/outline_color = Color(1, 0.95, 0.3, 1)

[sub_resource type="ShaderMaterial" id="Mat_palette"]
shader = ExtResource("5_pal")
shader_parameter/from_colors = PackedColorArray(0.851, 0.251, 0.251, 1, 0.949, 0.761, 0.478, 1)
shader_parameter/to_colors = PackedColorArray(0.2, 0.45, 0.85, 1, 0.75, 0.95, 0.6, 1)
shader_parameter/count = 2

[sub_resource type="ShaderMaterial" id="Mat_water"]
shader = ExtResource("6_wat")

[sub_resource type="ShaderMaterial" id="Mat_flash"]
shader = ExtResource("7_hit")

[node name="Cookbook2D" type="Node2D"]

[node name="Background" type="ColorRect" parent="."]
material = SubResource("Mat_bg")
offset_right = 960.0
offset_bottom = 300.0

[node name="Dissolve" type="Sprite2D" parent="."]
material = SubResource("Mat_dissolve")
position = Vector2(96, 125)
scale = Vector2(1.6, 1.6)
texture = ExtResource("1_hero")

[node name="Outline" type="Sprite2D" parent="."]
material = SubResource("Mat_outline")
position = Vector2(288, 125)
scale = Vector2(1.6, 1.6)
texture = ExtResource("1_hero")

[node name="PaletteOriginal" type="Sprite2D" parent="."]
position = Vector2(432, 125)
texture = ExtResource("1_hero")

[node name="PaletteSwapped" type="Sprite2D" parent="."]
material = SubResource("Mat_palette")
position = Vector2(528, 125)
texture = ExtResource("1_hero")

[node name="Swimmer" type="Sprite2D" parent="."]
position = Vector2(672, 120)
scale = Vector2(1.6, 1.6)
texture = ExtResource("1_hero")

[node name="Water" type="ColorRect" parent="."]
material = SubResource("Mat_water")
offset_left = 576.0
offset_top = 140.0
offset_right = 768.0
offset_bottom = 230.0

[node name="Calm" type="Sprite2D" parent="."]
material = SubResource("Mat_flash")
position = Vector2(816, 125)
texture = ExtResource("1_hero")

[node name="Hit" type="Sprite2D" parent="."]
material = SubResource("Mat_flash")
position = Vector2(912, 125)
texture = ExtResource("1_hero")
instance_shader_parameters/flash = 0.8

[node name="Labels" type="HBoxContainer" parent="."]
offset_top = 240.0
offset_right = 960.0
offset_bottom = 290.0
theme_override_constants/separation = 0

[node name="L1" type="Label" parent="Labels"]
custom_minimum_size = Vector2(192, 0)
layout_mode = 2
theme_override_colors/font_color = Color(0.1, 0.1, 0.18, 1)
text = "Dissolve"
horizontal_alignment = 1

[node name="L2" type="Label" parent="Labels"]
custom_minimum_size = Vector2(192, 0)
layout_mode = 2
theme_override_colors/font_color = Color(0.1, 0.1, 0.18, 1)
text = "Outline"
horizontal_alignment = 1

[node name="L3" type="Label" parent="Labels"]
custom_minimum_size = Vector2(192, 0)
layout_mode = 2
theme_override_colors/font_color = Color(0.1, 0.1, 0.18, 1)
text = "Palette swap"
horizontal_alignment = 1

[node name="L4" type="Label" parent="Labels"]
custom_minimum_size = Vector2(192, 0)
layout_mode = 2
theme_override_colors/font_color = Color(0.1, 0.1, 0.18, 1)
text = "Water (screen texture)"
horizontal_alignment = 1

[node name="L5" type="Label" parent="Labels"]
custom_minimum_size = Vector2(192, 0)
layout_mode = 2
theme_override_colors/font_color = Color(0.1, 0.1, 0.18, 1)
text = "Hit flash"
horizontal_alignment = 1
```


Assets such as the SVG must be imported before a scene that uses them can run outside the editor (the editor does it automatically when it opens the project). `--import` imports everything and quits:

```console
$ (godot --headless --no-header --path shaders --import; true) >/dev/null 2>&1
$ godot --no-header --path shaders --resolution 960x300 res://cook2d/cook2d.tscn -- --shot=shots/cook2d.png --frames=20
saved shots/cook2d.png 960x300 (OK)
```

> **Why `(godot ... --import; true)`?** Godot 4.8.0's headless editor sometimes crashes while it shuts down after `--import` has finished its work: it prints `ERROR: Parameter "singleton" is null.` (from `is_cmdline_mode`) and then the shell reports `Aborted (core dumped)`. The imported files and the class cache are complete by then. So the commands in this guide run the import in a subshell that ignores its exit status. In your own scripts and CI jobs, check the result (for example that `.godot/imported/` or `.godot/global_script_class_cache.cfg` exists) instead of the exit code; [guide 14](14-export-debugging-performance-and-testing.md) shows this in a CI pipeline.

![Five 2D effects on the same sprite: dissolve with orange burning edges, a yellow outline, a palette swap from red to blue, the sprite half under distorted blue water, and a white hit flash on one of two sprites](images/08-cookbook-2d.png)

`--frames=20` gives the `NoiseTexture2D` time to generate its image on a background thread; with fewer frames the dissolve sprite renders before the noise exists. (`--import` is only needed again when you add or change assets.)

---

## 12. 3D cookbook

Six 3D effects in one scene. Each one shows a different part of the spatial shader: a custom `light()` function, view-dependent effects with `NORMAL` and `VIEW`, world-space texturing, vertex animation, the depth texture, and transparency with blending.

### Toon shading with `light()`, plus an outline pass

Defining `light()` replaces Godot's diffuse and specular model for every light that touches the surface. Here the amount of light is rounded to a few bands, and the highlight is a hard-edged spot:

```glsl
// file: shaders/cook3d/toon.gdshader
shader_type spatial;
// Cel shading: replace Godot's lighting with hard bands in light().

uniform vec4 albedo : source_color = vec4(0.3, 0.6, 1.0, 1.0);
uniform vec4 shadow_tint : source_color = vec4(0.15, 0.15, 0.4, 1.0);
uniform int bands : hint_range(1, 6) = 3;
uniform float specular_size : hint_range(0.0, 1.0) = 0.15;

void fragment() {
	ALBEDO = albedo.rgb;
}

void light() {
	float n_dot_l = dot(NORMAL, LIGHT);
	// ATTENUATION holds distance falloff and shadows; quantize it together with n.l.
	float lit = clamp(n_dot_l, 0.0, 1.0) * ATTENUATION;
	float stepped = floor(lit * float(bands) + 0.5) / float(bands);
	vec3 shade = mix(shadow_tint.rgb, vec3(1.0), stepped);
	DIFFUSE_LIGHT += ALBEDO * shade * LIGHT_COLOR / PI;

	// A hard-edged highlight: Blinn-Phong half vector, thresholded.
	vec3 half_vec = normalize(LIGHT + VIEW);
	float spec = step(1.0 - specular_size * 0.1, dot(NORMAL, half_vec)) * step(0.5, lit);
	SPECULAR_LIGHT += spec * LIGHT_COLOR / PI;
}
```


The black outline is a second material on the same mesh, assigned as the toon material's `next_pass`. It grows the mesh along its normals and draws only the **back faces** (`cull_front`), so the mesh appears to have a dark rim. This "inverted hull" trick is cheap and works on any closed mesh; hard edges (cubes) need smoothed normals to avoid gaps.

```glsl
// file: shaders/cook3d/outline_hull.gdshader
shader_type spatial;
// "Inverted hull" outline: draw the mesh again, a bit bigger, showing only back faces.
// Used as the next_pass of another material.
render_mode unshaded, cull_front;

uniform vec4 outline_color : source_color = vec4(0.05, 0.05, 0.1, 1.0);
uniform float thickness = 0.03;

void vertex() {
	VERTEX += NORMAL * thickness;
}

void fragment() {
	ALBEDO = outline_color.rgb;
}
```


Godot also has the render modes `diffuse_toon` and `specular_toon`, a quick cel look without a `light()` function, and `StandardMaterial3D` has the same options in **Shading → Diffuse Mode / Specular Mode**.

### Rim light (fresnel)

Surfaces seen at a grazing angle reflect more light (the **Fresnel effect**). The term `1.0 - dot(NORMAL, VIEW)` is 0 where the surface faces the camera and 1 at the silhouette; raising it to a power controls how thin the rim is. Written to `EMISSION`, it glows regardless of lighting:

```glsl
// file: shaders/cook3d/rim.gdshader
shader_type spatial;
// Standard lighting plus an emissive rim (fresnel) term.

uniform vec4 albedo : source_color = vec4(0.25, 0.1, 0.3, 1.0);
uniform vec4 rim_color : source_color = vec4(1.0, 0.55, 0.2, 1.0);
uniform float rim_power : hint_range(0.5, 8.0) = 3.0;
uniform float rim_strength = 2.0;

void fragment() {
	ALBEDO = albedo.rgb;
	ROUGHNESS = 0.4;
	// NORMAL and VIEW are both in view space: dot = 1 facing the camera, 0 at the silhouette.
	float fresnel = pow(1.0 - clamp(dot(NORMAL, VIEW), 0.0, 1.0), rim_power);
	EMISSION = rim_color.rgb * fresnel * rim_strength;
}
```


The built-in `RIM` and `RIM_TINT` outputs give a lit, physically-motivated rim instead (it only shows where lights hit the surface).

### Triplanar mapping

Triplanar mapping textures a mesh without UVs: it samples the texture three times, projected along X, Y and Z in world space, and blends the three by how much the normal points along each axis. It is ideal for terrain, rocks and procedural meshes, and the texture stays put when the object is scaled. The cost is three texture reads instead of one. `StandardMaterial3D` has it built in (**UV1 → Triplanar**); writing it shows how varyings carry world-space data from `vertex()` to `fragment()`:

```xml
<!-- file: shaders/art/bricks.svg -->
<svg xmlns="http://www.w3.org/2000/svg" width="128" height="128" viewBox="0 0 128 128">
  <!-- A tileable brick pattern: mortar background, two rows of bricks. -->
  <rect width="128" height="128" fill="#d8d0c0"/>
  <g fill="#a0482e">
    <rect x="2" y="2" width="60" height="28"/>
    <rect x="66" y="2" width="60" height="28"/>
    <rect x="-30" y="34" width="60" height="28"/>
    <rect x="34" y="34" width="60" height="28"/>
    <rect x="98" y="34" width="60" height="28"/>
    <rect x="2" y="66" width="60" height="28"/>
    <rect x="66" y="66" width="60" height="28"/>
    <rect x="-30" y="98" width="60" height="28"/>
    <rect x="34" y="98" width="60" height="28"/>
    <rect x="98" y="98" width="60" height="28"/>
  </g>
</svg>
```


```glsl
// file: shaders/cook3d/triplanar.gdshader
shader_type spatial;
// Project a texture along the three world axes and blend by the normal:
// no UVs needed, no stretching, and the pattern stays fixed in the world.

uniform sampler2D albedo_tex : source_color, filter_linear_mipmap, repeat_enable;
uniform float scale = 0.6;      // texture repeats per meter
uniform float sharpness = 4.0;  // higher = narrower blend between projections

varying vec3 world_pos;
varying vec3 world_normal;

void vertex() {
	world_pos = (MODEL_MATRIX * vec4(VERTEX, 1.0)).xyz;
	world_normal = normalize((MODEL_MATRIX * vec4(NORMAL, 0.0)).xyz);
}

void fragment() {
	vec3 w = pow(abs(normalize(world_normal)), vec3(sharpness));
	w /= (w.x + w.y + w.z);
	vec3 x_proj = texture(albedo_tex, world_pos.zy * scale).rgb;
	vec3 y_proj = texture(albedo_tex, world_pos.xz * scale).rgb;
	vec3 z_proj = texture(albedo_tex, world_pos.xy * scale).rgb;
	ALBEDO = x_proj * w.x + y_proj * w.y + z_proj * w.z;
	ROUGHNESS = 0.9;
}
```


### Vertex animation: grass in the wind

Wind is a vertex shader effect: each vertex is pushed sideways by an amount that grows with its height (blade roots stay planted) and changes with time and position (blades do not move in sync). The strength is a **global uniform**, so one line of GDScript changes the wind for every plant in the game. The blades are a `MultiMeshInstance3D` (one draw call for 400 blades) filled by a small script:

```glsl
// file: shaders/cook3d/grass.gdshader
shader_type spatial;
// Grass blades that sway. The blade mesh has its root at y = 0 and its tip at y = height.
render_mode cull_disabled;

global uniform float wind_strength;   // Project Settings > Shader Globals
uniform vec2 wind_direction = vec2(1.0, 0.3);
uniform float blade_height = 0.6;
uniform vec4 root_color : source_color = vec4(0.1, 0.3, 0.05, 1.0);
uniform vec4 tip_color : source_color = vec4(0.55, 0.85, 0.25, 1.0);

varying float height_ratio;

void vertex() {
	height_ratio = clamp(VERTEX.y / blade_height, 0.0, 1.0);
	// NODE_POSITION_WORLD is the same for all blades of a MultiMesh, so use the
	// instance's own origin (MODEL_MATRIX[3]) to give each blade its own phase.
	vec3 origin = MODEL_MATRIX[3].xyz;
	float phase = dot(origin.xz, vec2(1.3, 0.7));
	float sway = sin(TIME * 2.0 + phase) * 0.5 + 0.5;
	// Bend more at the tip (quadratic), not at all at the root.
	vec2 offset = normalize(wind_direction) * wind_strength * sway * height_ratio * height_ratio;
	// The offset is in world space; convert it to model space for VERTEX.
	VERTEX += (inverse(MODEL_MATRIX) * vec4(offset.x, 0.0, offset.y, 0.0)).xyz;
}

void fragment() {
	ALBEDO = mix(root_color.rgb, tip_color.rgb, height_ratio);
	ROUGHNESS = 0.8;
	BACKLIGHT = vec3(0.3) * height_ratio; // light shining through thin blades
}
```


```gdscript
# file: shaders/cook3d/grass.gd
extends MultiMeshInstance3D
## Fills a MultiMesh with grass blades in a circle (seeded, so it is the same every run).

@export var blade_count: int = 400
@export var radius: float = 0.9

func _ready() -> void:
	var blade := QuadMesh.new()
	blade.size = Vector2(0.04, 0.6)
	blade.center_offset = Vector3(0.0, 0.3, 0.0) # root at y = 0
	var mm := MultiMesh.new()
	mm.transform_format = MultiMesh.TRANSFORM_3D
	mm.mesh = blade
	mm.instance_count = blade_count
	var rng := RandomNumberGenerator.new()
	rng.seed = 8
	for i in blade_count:
		var angle := rng.randf() * TAU
		var dist := sqrt(rng.randf()) * radius
		var basis := Basis(Vector3.UP, rng.randf() * TAU).scaled(Vector3.ONE * rng.randf_range(0.6, 1.2))
		mm.set_instance_transform(i, Transform3D(basis, Vector3(cos(angle) * dist, 0.0, sin(angle) * dist)))
	multimesh = mm
```


Notes on this shader:

- In a `MultiMesh`, `MODEL_MATRIX` includes each instance's own transform, so `MODEL_MATRIX[3].xyz` (the fourth column, the translation) is the blade's position, a good source of per-instance variation. `INSTANCE_CUSTOM` (set with `MultiMesh.set_instance_custom_data()`) is the other way to give each instance its own data.
- Moving vertices in the shader does **not** move the object's bounding box (AABB). If vertices move far, set `extra_cull_margin` or a `custom_aabb` on the node, or the object is culled while still partly visible.
- Shadows are drawn with the same `vertex()` function, so the shadows sway too.

### Water with depth-based foam

The water reads the **depth texture** to know how much water lies between its surface and whatever is below, and uses that thickness three times: for the color (shallow turquoise to deep blue), for how much of the ground shows through (with the screen texture, slightly distorted), and for foam where the water is thin (along the walls and around the rocks):

```glsl
// file: shaders/cook3d/water.gdshader
shader_type spatial;
// Water: gentle waves, depth-based color, and foam where the water meets objects.
render_mode cull_disabled, specular_schlick_ggx;

uniform sampler2D depth_tex : hint_depth_texture, filter_nearest, repeat_disable;
uniform sampler2D screen_tex : hint_screen_texture, filter_linear_mipmap, repeat_disable;
uniform sampler2D foam_noise : repeat_enable;
uniform vec4 shallow_color : source_color = vec4(0.25, 0.75, 0.8, 1.0);
uniform vec4 deep_color : source_color = vec4(0.02, 0.15, 0.35, 1.0);
uniform float depth_range = 0.6;   // meters of water until the deep color
uniform float foam_range = 0.12;   // meters of water that show foam
uniform vec2 scroll = vec2(0.03, 0.02);

void vertex() {
	float t = TIME * 1.5;
	VERTEX.y += (sin(VERTEX.x * 4.0 + t) + cos(VERTEX.z * 3.0 + t * 1.3)) * 0.015;
}

void fragment() {
	// Linear depth of the opaque scene behind this pixel (see section 9).
	float raw_depth = texture(depth_tex, SCREEN_UV).x;
	vec4 view = INV_PROJECTION_MATRIX * vec4(SCREEN_UV * 2.0 - 1.0, raw_depth, 1.0);
	float scene_depth = -view.z / view.w;
	// VERTEX is the water surface in view space: -VERTEX.z is its distance.
	float water_depth = scene_depth - (-VERTEX.z);

	float deep = clamp(water_depth / depth_range, 0.0, 1.0);
	vec3 water = mix(shallow_color.rgb, deep_color.rgb, deep);

	// Refraction: what is under the surface, slightly offset, tinted by depth.
	vec2 wobble = vec2(sin(TIME + UV.y * 30.0), cos(TIME + UV.x * 30.0)) * 0.004;
	vec3 under = textureLod(screen_tex, SCREEN_UV + wobble, 0.0).rgb;
	vec3 color = mix(under, water, 0.35 + 0.65 * deep);

	// Foam: thin band of shallow water, broken up by scrolling noise.
	float noise = texture(foam_noise, UV * 4.0 + TIME * scroll).r;
	float foam = 1.0 - smoothstep(0.0, foam_range, water_depth - noise * 0.08);

	ALBEDO = mix(color, vec3(0.95), foam);
	ROUGHNESS = mix(0.05, 0.8, foam);
	SPECULAR = 0.6;
}
```


The core is two distances along the same view ray: `scene_depth` (the opaque scene, reconstructed from the depth texture with `INV_PROJECTION_MATRIX` as in [section 9](#9-reading-the-screen-depth-and-normals)) and `-VERTEX.z` (the water surface, since `VERTEX` is in view space in `fragment()`). Their difference is the water thickness along the ray. The same trick gives **soft particles** (fade a particle out as it nears geometry), **intersection glows** for force fields, and decals that fade at edges.

### Hologram

An unshaded, additive, two-sided material. Additive blending (`blend_add`) adds the color to what is behind, so black is invisible and overlapping parts glow; it is also order-independent, so transparent sorting problems disappear. `depth_draw_never` keeps it from hiding things behind it:

```glsl
// file: shaders/cook3d/hologram.gdshader
shader_type spatial;
// Additive, unshaded, glowing at grazing angles, with moving scan lines.
render_mode unshaded, blend_add, cull_disabled, depth_draw_never;

uniform vec4 holo_color : source_color = vec4(0.2, 0.9, 1.0, 1.0);
uniform float line_density = 40.0;
uniform float fresnel_power = 2.0;

varying float world_y;

void vertex() {
	world_y = (MODEL_MATRIX * vec4(VERTEX, 1.0)).y;
}

void fragment() {
	// abs(): with cull_disabled we also see back faces, whose normals face away.
	float fresnel = pow(1.0 - abs(dot(NORMAL, VIEW)), fresnel_power);
	float lines = smoothstep(0.4, 0.5, fract(world_y * line_density - TIME * 2.0));
	float flicker = 0.85 + 0.15 * sin(TIME * 37.0);
	float intensity = (0.15 + fresnel + lines * 0.25) * flicker;
	ALBEDO = holo_color.rgb * intensity;
}
```


### The scene and the result

```ini
; file: shaders/cook3d/cook3d.tscn
[gd_scene format=3]

[ext_resource type="Shader" path="res://cook3d/toon.gdshader" id="1_toon"]
[ext_resource type="Shader" path="res://cook3d/outline_hull.gdshader" id="2_hull"]
[ext_resource type="Shader" path="res://cook3d/rim.gdshader" id="3_rim"]
[ext_resource type="Shader" path="res://cook3d/triplanar.gdshader" id="4_tri"]
[ext_resource type="Texture2D" path="res://art/bricks.svg" id="5_bricks"]
[ext_resource type="Shader" path="res://cook3d/grass.gdshader" id="6_grass"]
[ext_resource type="Script" path="res://cook3d/grass.gd" id="7_grass_script"]
[ext_resource type="Shader" path="res://cook3d/water.gdshader" id="8_water"]
[ext_resource type="Shader" path="res://cook3d/hologram.gdshader" id="9_holo"]

[sub_resource type="ProceduralSkyMaterial" id="SkyMat"]
sky_top_color = Color(0.35, 0.55, 0.85, 1)
sky_horizon_color = Color(0.75, 0.82, 0.9, 1)
ground_horizon_color = Color(0.75, 0.82, 0.9, 1)
ground_bottom_color = Color(0.75, 0.82, 0.9, 1)

[sub_resource type="Sky" id="Sky_1"]
sky_material = SubResource("SkyMat")

[sub_resource type="Environment" id="Env_1"]
background_mode = 2
sky = SubResource("Sky_1")
tonemap_mode = 2
glow_enabled = true

[sub_resource type="PlaneMesh" id="Ground"]
size = Vector2(14, 10)

[sub_resource type="StandardMaterial3D" id="GroundMat"]
albedo_color = Color(0.55, 0.52, 0.48, 1)

[sub_resource type="ShaderMaterial" id="HullMat"]
render_priority = 0
shader = ExtResource("2_hull")

[sub_resource type="ShaderMaterial" id="ToonMat"]
render_priority = 0
next_pass = SubResource("HullMat")
shader = ExtResource("1_toon")

[sub_resource type="TorusMesh" id="Torus"]
inner_radius = 0.35
outer_radius = 0.75
rings = 48
ring_segments = 24

[sub_resource type="SphereMesh" id="Sphere"]
radius = 0.7
height = 1.4

[sub_resource type="ShaderMaterial" id="RimMat"]
render_priority = 0
shader = ExtResource("3_rim")

[sub_resource type="ShaderMaterial" id="TriMat"]
render_priority = 0
shader = ExtResource("4_tri")
shader_parameter/albedo_tex = ExtResource("5_bricks")
shader_parameter/scale = 1.2

[sub_resource type="ShaderMaterial" id="GrassMat"]
render_priority = 0
shader = ExtResource("6_grass")

[sub_resource type="FastNoiseLite" id="FoamNoise"]
frequency = 0.03

[sub_resource type="NoiseTexture2D" id="FoamTex"]
seamless = true
noise = SubResource("FoamNoise")

[sub_resource type="ShaderMaterial" id="WaterMat"]
render_priority = 0
shader = ExtResource("8_water")
shader_parameter/foam_noise = SubResource("FoamTex")

[sub_resource type="PlaneMesh" id="WaterPlane"]
size = Vector2(2.2, 2.2)
subdivide_width = 32
subdivide_depth = 32

[sub_resource type="BoxMesh" id="Wall"]
size = Vector3(2.4, 0.5, 0.1)

[sub_resource type="StandardMaterial3D" id="RockMat"]
albedo_color = Color(0.35, 0.33, 0.3, 1)
roughness = 0.9

[sub_resource type="StandardMaterial3D" id="WallMat"]
albedo_color = Color(0.7, 0.66, 0.6, 1)

[sub_resource type="SphereMesh" id="Rock"]
radius = 0.3
height = 0.6

[sub_resource type="ShaderMaterial" id="HoloMat"]
render_priority = 0
shader = ExtResource("9_holo")

[sub_resource type="CapsuleMesh" id="Capsule"]
radius = 0.4
height = 1.6

[node name="Cookbook3D" type="Node3D"]

[node name="WorldEnvironment" type="WorldEnvironment" parent="."]
environment = SubResource("Env_1")

[node name="Sun" type="DirectionalLight3D" parent="."]
transform = Transform3D(0.866, -0.354, 0.354, 0, 0.707, 0.707, -0.5, -0.612, 0.612, 0, 5, 0)
shadow_enabled = true

[node name="Camera3D" type="Camera3D" parent="."]
transform = Transform3D(1, 0, 0, 0, 0.866, 0.5, 0, -0.5, 0.866, 0, 4.2, 6.2)
fov = 50.0

[node name="Ground" type="MeshInstance3D" parent="."]
mesh = SubResource("Ground")
surface_material_override/0 = SubResource("GroundMat")

[node name="Toon" type="MeshInstance3D" parent="."]
transform = Transform3D(1, 0, 0, 0, 0.5, -0.866, 0, 0.866, 0.5, -3, 1, -1.5)
mesh = SubResource("Torus")
surface_material_override/0 = SubResource("ToonMat")

[node name="Rim" type="MeshInstance3D" parent="."]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 0.9, -1.5)
mesh = SubResource("Sphere")
surface_material_override/0 = SubResource("RimMat")

[node name="Hologram" type="MeshInstance3D" parent="."]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 3, 1, -1.5)
mesh = SubResource("Capsule")
surface_material_override/0 = SubResource("HoloMat")

[node name="Triplanar" type="MeshInstance3D" parent="."]
transform = Transform3D(1.4, 0, 0, 0, 0.8, 0, 0, 0, 1, -3, 0.55, 1.5)
mesh = SubResource("Sphere")
surface_material_override/0 = SubResource("TriMat")

[node name="Grass" type="MultiMeshInstance3D" parent="."]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 0, 1.5)
material_override = SubResource("GrassMat")
script = ExtResource("7_grass_script")

[node name="Pool" type="Node3D" parent="."]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 3, 0, 1.5)

[node name="Water" type="MeshInstance3D" parent="Pool"]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 0.35, 0)
mesh = SubResource("WaterPlane")
surface_material_override/0 = SubResource("WaterMat")

[node name="WallN" type="MeshInstance3D" parent="Pool"]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 0.25, -1.15)
mesh = SubResource("Wall")
surface_material_override/0 = SubResource("WallMat")

[node name="WallS" type="MeshInstance3D" parent="Pool"]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 0.25, 1.15)
mesh = SubResource("Wall")
surface_material_override/0 = SubResource("WallMat")

[node name="WallE" type="MeshInstance3D" parent="Pool"]
transform = Transform3D(0, 0, 1, 0, 1, 0, -1, 0, 0, 1.15, 0.25, 0)
mesh = SubResource("Wall")
surface_material_override/0 = SubResource("WallMat")

[node name="WallW" type="MeshInstance3D" parent="Pool"]
transform = Transform3D(0, 0, 1, 0, 1, 0, -1, 0, 0, -1.15, 0.25, 0)
mesh = SubResource("Wall")
surface_material_override/0 = SubResource("WallMat")

[node name="Rock1" type="MeshInstance3D" parent="Pool"]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, -0.4, 0.2, 0.2)
mesh = SubResource("Rock")
surface_material_override/0 = SubResource("RockMat")

[node name="Rock2" type="MeshInstance3D" parent="Pool"]
transform = Transform3D(1.3, 0, 0, 0, 1.3, 0, 0, 0, 1.3, 0.45, 0.15, -0.35)
mesh = SubResource("Rock")
surface_material_override/0 = SubResource("RockMat")
```


```console
$ (godot --headless --no-header --path shaders --import; true) >/dev/null 2>&1
$ godot --no-header --path shaders --resolution 960x540 res://cook3d/cook3d.tscn -- --shot=shots/cook3d.png --frames=30
saved shots/cook3d.png 960x540 (OK)
```

![Six 3D effects: a blue toon-shaded torus with a black outline, a purple sphere with an orange rim glow, a cyan additive hologram capsule, a brick-textured rock with triplanar mapping, a patch of swaying grass, and a pool of water with foam around two rocks and along the walls](images/08-cookbook-3d.png)

Back row, left to right: toon with outline, rim light, hologram. Front row: triplanar, grass, water.

---

## 13. Sky shaders

A sky shader computes the color of the background for every view direction (`EYEDIR`), and the same shader fills the **radiance cubemap** that Godot uses for reflections and ambient light. Assign it through `WorldEnvironment → Environment → Background: Sky → Sky → Sky Material → New ShaderMaterial`.

```glsl
// file: shaders/skyfog/sunset_sky.gdshader
shader_type sky;
// A stylized sunset: vertical gradient, a sun disk that follows the first
// DirectionalLight3D, and drifting clouds from a noise texture.
render_mode use_half_res_pass;

uniform vec4 zenith_color : source_color = vec4(0.12, 0.2, 0.45, 1.0);
uniform vec4 horizon_color : source_color = vec4(1.0, 0.55, 0.3, 1.0);
uniform vec4 ground_color : source_color = vec4(0.15, 0.1, 0.12, 1.0);
uniform sampler2D cloud_noise : filter_linear_mipmap, repeat_enable;
uniform float cloud_coverage : hint_range(0.0, 1.0) = 0.5;
uniform float sun_size = 0.002;

vec3 clouds(vec3 dir, vec3 base) {
	// Project the view direction onto a flat "cloud plane" above the camera.
	vec2 plane_uv = dir.xz / max(dir.y, 0.05) * 0.25 + vec2(TIME * 0.005, 0.0);
	float n = texture(cloud_noise, plane_uv).r;
	float density = smoothstep(1.0 - cloud_coverage, 1.0, n) * smoothstep(0.0, 0.2, dir.y);
	vec3 lit = mix(horizon_color.rgb * 1.3, vec3(1.0, 0.85, 0.8), dir.y);
	return mix(base, lit, density);
}

void sky() {
	float up = EYEDIR.y;
	vec3 color;
	if (up >= 0.0) {
		color = mix(horizon_color.rgb, zenith_color.rgb, pow(up, 0.5));
	} else {
		color = mix(horizon_color.rgb * 0.5, ground_color.rgb, smoothstep(0.0, 0.1, -up));
	}
	if (LIGHT0_ENABLED) {
		// LIGHTX_DIRECTION points from the scene toward the light.
		float sun_dot = dot(EYEDIR, LIGHT0_DIRECTION);
		float disk = smoothstep(1.0 - sun_size, 1.0 - sun_size * 0.8, sun_dot);
		float glow = pow(max(sun_dot, 0.0), 200.0) * 0.5;
		color += LIGHT0_COLOR * LIGHT0_ENERGY * (disk * 4.0 + glow);
	}
	if (up > 0.0 && !AT_CUBEMAP_PASS) {
		// Clouds are skipped when Godot renders the reflection cubemap.
		color = clouds(EYEDIR, color);
	}
	COLOR = color;
}
```


Key ideas:

- **The sun follows the light.** `LIGHT0_DIRECTION` points toward the first `DirectionalLight3D`, so rotating the light (for a day-night cycle) moves the sun disk, and its color and energy come from the light too. Up to four directional lights are available as `LIGHT0`...`LIGHT3`.
- **Clouds on a plane.** Dividing `EYEDIR.xz` by `EYEDIR.y` projects the view ray onto a flat ceiling, so the noise looks like a cloud layer that gets denser toward the horizon. The `TIME` term makes it drift.
- **Passes.** The sky is drawn for the screen and for the radiance cubemap (`AT_CUBEMAP_PASS`). The cubemap is updated according to `Sky.process_mode`: `PROCESS_MODE_AUTOMATIC` re-renders it when the sky uses `TIME` or light parameters change, which costs GPU time; `PROCESS_MODE_REALTIME` updates every frame at a low resolution (`radiance_size` 256 at most); `PROCESS_MODE_QUALITY` and `PROCESS_MODE_INCREMENTAL` are for static or slowly changing skies. Skip detail that does not matter for reflections (clouds here) with `if (!AT_CUBEMAP_PASS)`.
- **Half and quarter resolution.** With `render_mode use_half_res_pass`, the shader also runs at half resolution (`AT_HALF_RES_PASS` is true there); expensive work such as volumetric clouds is done only in that pass and read in the full-resolution pass as `HALF_RES_COLOR`.
- **Fog.** Godot's fog is applied on top of the sky unless you use `render_mode disable_fog`, or you write `FOG` (a `vec4` blend color) yourself. **New in 4.8**, the non-volumetric fog also affects sky reflections, so reflective surfaces in foggy scenes no longer show a clear sky.

The built-in alternatives, all `Material`s for `Sky.sky_material`: `ProceduralSkyMaterial` (gradient and sun, used by new scenes), `PhysicalSkyMaterial` (Rayleigh and Mie scattering) and `PanoramaSkyMaterial` (an equirectangular HDR image).

---

## 14. Fog volumes and fog shaders

**Volumetric fog** (Forward+ only) fills the camera frustum with a 3D grid of cells called **froxels** (frustum voxels). Each frame, Godot computes the fog density, color and light in every froxel and ray-marches through them, so fog is lit by lights, casts and receives shadows, and glows. A `FogVolume` node adds fog in a box, ellipsoid, cone, cylinder or everywhere (`shape`), and its `material` decides what the fog looks like: a `FogMaterial` (density, albedo, emission, height falloff, an optional 3D density texture) or a `ShaderMaterial` with a `fog` shader.

The `Environment` must have **Volumetric Fog** enabled. In this scene the global density is 0, so only the volume makes fog:

```glsl
// file: shaders/skyfog/mist.gdshader
shader_type fog;
// Glowing, drifting mist inside a FogVolume. Runs per froxel of the volumetric fog grid.

uniform sampler3D noise : repeat_enable;
uniform vec4 mist_color : source_color = vec4(0.4, 1.0, 0.6, 1.0);
uniform float density = 1.0;
uniform float glow = 0.6;
uniform vec3 drift = vec3(0.05, 0.02, 0.0);

void fog() {
	float n = texture(noise, WORLD_POSITION * 0.15 + TIME * drift).r;
	// Fade out near the walls of the volume (SDF < 0 inside, 0 at the surface).
	float edge = clamp(-SDF * 2.0, 0.0, 1.0);
	// Thicker near the ground: UVW.y goes 0..1 from bottom to top.
	float height = 1.0 - UVW.y;
	DENSITY = density * smoothstep(0.35, 0.75, n) * edge * height;
	ALBEDO = mist_color.rgb;
	EMISSION = mist_color.rgb * glow * DENSITY;
}
```


`UVW` is the position inside the volume (0..1 on each axis), `SDF` the signed distance to its surface (negative inside), and `WORLD_POSITION` the froxel center in the world, which keeps the noise fixed in the world while the volume moves. The fog shader runs per froxel, not per pixel: the fog resolution is set by `Environment.volumetric_fog_length` and the project settings `rendering/environment/volumetric_fog/volume_size` and `volume_depth`, so fine detail is lost and the cost does not depend on the screen size.

```ini
; file: shaders/skyfog/skyfog.tscn
[gd_scene format=3]

[ext_resource type="Shader" path="res://skyfog/sunset_sky.gdshader" id="1_sky"]
[ext_resource type="Shader" path="res://skyfog/mist.gdshader" id="2_mist"]

[sub_resource type="FastNoiseLite" id="CloudNoise"]
noise_type = 3
frequency = 0.008
fractal_octaves = 5

[sub_resource type="NoiseTexture2D" id="CloudTex"]
width = 512
height = 512
seamless = true
noise = SubResource("CloudNoise")

[sub_resource type="ShaderMaterial" id="SkyMat"]
shader = ExtResource("1_sky")
shader_parameter/cloud_noise = SubResource("CloudTex")

[sub_resource type="Sky" id="Sky_1"]
sky_material = SubResource("SkyMat")

[sub_resource type="Environment" id="Env_1"]
background_mode = 2
sky = SubResource("Sky_1")
tonemap_mode = 2
volumetric_fog_enabled = true
volumetric_fog_density = 0.0

[sub_resource type="FastNoiseLite" id="MistNoise"]
frequency = 0.05

[sub_resource type="NoiseTexture3D" id="MistTex"]
width = 64
height = 64
depth = 64
seamless = true
noise = SubResource("MistNoise")

[sub_resource type="ShaderMaterial" id="MistMat"]
shader = ExtResource("2_mist")
shader_parameter/noise = SubResource("MistTex")

[sub_resource type="PlaneMesh" id="Ground"]
size = Vector2(60, 60)

[sub_resource type="StandardMaterial3D" id="GroundMat"]
albedo_color = Color(0.2, 0.17, 0.15, 1)

[sub_resource type="BoxMesh" id="Pillar"]
size = Vector3(0.8, 5, 0.8)

[node name="SkyAndFog" type="Node3D"]

[node name="WorldEnvironment" type="WorldEnvironment" parent="."]
environment = SubResource("Env_1")

[node name="Sun" type="DirectionalLight3D" parent="."]
transform = Transform3D(-0.906, 0.07, -0.417, 0, 0.986, 0.166, 0.423, 0.151, -0.894, 0, 5, 0)
light_color = Color(1, 0.75, 0.55, 1)
shadow_enabled = true

[node name="Camera3D" type="Camera3D" parent="."]
transform = Transform3D(1, 0, 0, 0, 0.985, 0.174, 0, -0.174, 0.985, 0, 1.8, 9)
fov = 60.0

[node name="Ground" type="MeshInstance3D" parent="."]
mesh = SubResource("Ground")
surface_material_override/0 = SubResource("GroundMat")

[node name="Pillar1" type="MeshInstance3D" parent="."]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, -3, 2.5, 0)
mesh = SubResource("Pillar")

[node name="Pillar2" type="MeshInstance3D" parent="."]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 2.5, -2)
mesh = SubResource("Pillar")

[node name="Pillar3" type="MeshInstance3D" parent="."]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 3, 2.5, 0)
mesh = SubResource("Pillar")

[node name="Mist" type="FogVolume" parent="."]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 1, 0)
size = Vector3(10, 2, 6)
material = SubResource("MistMat")
```


```console
$ godot --no-header --path shaders --resolution 960x540 res://skyfog/skyfog.tscn -- --shot=shots/skyfog.png --frames=40
saved shots/skyfog.png 960x540 (OK)
```

![A sunset sky shader with an orange gradient, a sun disk and streaky clouds; three pillars with long shadows stand in a glowing green mist made by a fog shader](images/08-sky-and-fog.png)

Volumetric fog is temporally reprojected (smoothed over several frames), which is why the capture waits 40 frames. Fast-moving fog shows trails; lower `Environment.volumetric_fog_temporal_reprojection_amount` if that bothers you.

---

## 15. Post-processing

**Post-processing** changes the whole rendered image: color grading, outlines, blur, pixelation, CRT effects. Godot offers four ways, from simplest to most powerful:

| Method | Reads | Good for | Limits |
|---|---|---|---|
| `Environment` properties | – | Tonemapping, glow, adjustments (brightness, contrast, saturation, color correction LUT), fog, SSAO/SSR/SSIL | Fixed set of effects ([guide 07](07-3d-and-rendering.md)) |
| A `ColorRect` in a `CanvasLayer` with a `canvas_item` shader | `hint_screen_texture` | 2D games, final screen effects (vignette, CRT, color filters) on top of everything, including 3D and UI below the layer | No depth or normals |
| A full-screen quad with a `spatial` shader | screen, depth, normal-roughness | 3D effects that need depth: outlines, depth fog, edge detection, scanner pulses | Does not see transparent objects; runs inside the 3D pass |
| A `CompositorEffect` with a compute shader | Any render buffer | Custom render passes at precise points of the pipeline | More code ([section 20](#20-compositor-effects)) |

### The full-screen quad

A `QuadMesh` of size 2×2 in a `MeshInstance3D`, with a vertex shader that ignores the camera and writes `POSITION` directly in clip space, covers the screen exactly. Since Godot 4.3, the depth buffer is reversed (near = 1.0), so `z = 1.0` puts the quad at the near plane. `extra_cull_margin` keeps Godot from culling the quad when the camera looks away from where the node is.

This shader draws ink lines where depth or the normal changes between neighboring pixels, on the right half of the screen so you can compare:

```glsl
// file: shaders/post/edges.gdshader
shader_type spatial;
// Full-screen post-processing on a 2x2 QuadMesh placed in front of the camera.
// Draws ink outlines where depth or normals change, on the right half of the screen.
render_mode unshaded, fog_disabled, depth_test_disabled, cull_disabled;

uniform sampler2D screen_tex : hint_screen_texture, filter_linear, repeat_disable;
uniform sampler2D depth_tex : hint_depth_texture, filter_nearest, repeat_disable;
uniform sampler2D nr_tex : hint_normal_roughness_texture, filter_nearest, repeat_disable;
uniform vec4 ink : source_color = vec4(0.05, 0.05, 0.1, 1.0);
uniform float depth_threshold = 0.05;  // relative depth change that counts as an edge
uniform float normal_threshold = 0.4;
uniform float split = 0.5;             // effect only right of this SCREEN_UV.x

void vertex() {
	// Ignore the camera: put the quad's corners on the corners of the screen.
	// z = 1.0 is the near plane with reversed-Z (Godot 4.3+).
	POSITION = vec4(VERTEX.xy, 1.0, 1.0);
}

// Built-ins such as INV_PROJECTION_MATRIX only exist inside processor functions,
// so helper functions receive them as parameters.
float linear_depth(vec2 uv, mat4 inv_projection) {
	float d = texture(depth_tex, uv).x;
	vec4 view = inv_projection * vec4(uv * 2.0 - 1.0, d, 1.0);
	return -view.z / view.w;
}

vec3 view_normal(vec2 uv) {
	return texture(nr_tex, uv).xyz * 2.0 - 1.0;
}

void fragment() {
	vec3 color = texture(screen_tex, SCREEN_UV).rgb;
	if (SCREEN_UV.x > split) {
		vec2 px = 1.0 / VIEWPORT_SIZE;
		float d = linear_depth(SCREEN_UV, INV_PROJECTION_MATRIX);
		vec3 n = view_normal(SCREEN_UV);
		float edge = 0.0;
		// Compare with the 4 direct neighbors.
		vec2 offsets[4] = vec2[](vec2(px.x, 0.0), vec2(-px.x, 0.0), vec2(0.0, px.y), vec2(0.0, -px.y));
		for (int i = 0; i < 4; i++) {
			vec2 uv = SCREEN_UV + offsets[i];
			float dd = abs(linear_depth(uv, INV_PROJECTION_MATRIX) - d) / d;
			float nd = 1.0 - dot(n, view_normal(uv));
			edge = max(edge, max(step(depth_threshold, dd), step(normal_threshold, nd)));
		}
		color = mix(color, ink.rgb, edge);
	}
	// A thin divider line.
	color = mix(color, vec3(1.0), 1.0 - step(0.0015, abs(SCREEN_UV.x - split)));
	ALBEDO = color;
}
```


Note that `linear_depth()` receives `INV_PROJECTION_MATRIX` as a parameter: built-ins are not visible in helper functions. Without that, compilation fails with *"Unknown identifier in expression: 'INV_PROJECTION_MATRIX'"* (a mistake made while writing this guide).

### A 2D layer on top

The `canvas_item` version reads the final image, including 3D, transparent objects and anything drawn on lower canvas layers:

```glsl
// file: shaders/post/vignette.gdshader
shader_type canvas_item;
// 2D post-processing: a ColorRect over the whole screen in a CanvasLayer.

uniform sampler2D screen_tex : hint_screen_texture, filter_linear, repeat_disable;
uniform float strength : hint_range(0.0, 1.0) = 0.6;
uniform float aberration_px = 2.0;

void fragment() {
	vec2 from_center = SCREEN_UV - vec2(0.5);
	// Chromatic aberration: red and blue sampled a little outward and inward.
	vec2 shift = from_center * aberration_px * SCREEN_PIXEL_SIZE * 2.0;
	vec3 c;
	c.r = texture(screen_tex, SCREEN_UV + shift).r;
	c.g = texture(screen_tex, SCREEN_UV).g;
	c.b = texture(screen_tex, SCREEN_UV - shift).b;
	float vignette = 1.0 - strength * smoothstep(0.3, 0.8, length(from_center));
	COLOR = vec4(c * vignette, 1.0);
}
```


### Putting both on the 3D cookbook scene

```ini
; file: shaders/post/post.tscn
[gd_scene format=3]

[ext_resource type="PackedScene" path="res://cook3d/cook3d.tscn" id="1_scene"]
[ext_resource type="Shader" path="res://post/edges.gdshader" id="2_edges"]
[ext_resource type="Shader" path="res://post/vignette.gdshader" id="3_vig"]

[sub_resource type="QuadMesh" id="FullScreenQuad"]
size = Vector2(2, 2)

[sub_resource type="ShaderMaterial" id="EdgesMat"]
render_priority = -128
shader = ExtResource("2_edges")

[sub_resource type="ShaderMaterial" id="VignetteMat"]
shader = ExtResource("3_vig")

[node name="Post" type="Node3D"]

[node name="Scene" parent="." instance=ExtResource("1_scene")]

[node name="EdgesQuad" type="MeshInstance3D" parent="."]
extra_cull_margin = 16384.0
mesh = SubResource("FullScreenQuad")
surface_material_override/0 = SubResource("EdgesMat")

[node name="PostLayer" type="CanvasLayer" parent="."]

[node name="Vignette" type="ColorRect" parent="PostLayer"]
material = SubResource("VignetteMat")
anchors_preset = 15
anchor_right = 1.0
anchor_bottom = 1.0
mouse_filter = 2
```


```console
$ godot --no-header --path shaders --resolution 960x540 res://post/post.tscn -- --shot=shots/post.png --frames=30
saved shots/post.png 960x540 (OK)
```

![The 3D cookbook scene with a vertical divider: the left half is unchanged, the right half has black ink outlines around every object; the whole image has a subtle vignette and slight color fringes toward the edges](images/08-post-processing.png)

**The ordering trap.** The full-screen quad is a transparent object (it reads the screen texture), and transparent objects are sorted back to front by the distance of their **node origin** to the camera. The screen texture is copied before the transparent pass, so anything transparent drawn *before* the quad is overwritten by the quad's copy. In the first version of this scene the hologram simply disappeared: its origin was farther from the camera than the quad's origin (the world origin), so it was drawn first. `render_priority = -128` on the quad's material makes it the **first** transparent object drawn; transparent objects are then drawn on top of the processed image, unprocessed (the hologram has no outline). If transparent objects must be processed too, use a `CanvasLayer` effect (no depth) or a `CompositorEffect` at `EFFECT_CALLBACK_TYPE_POST_TRANSPARENT`.

Other options for full-screen effects: render the 3D world into a `SubViewport` and draw it through a `SubViewportContainer` (or a `TextureRect` with a `ViewportTexture`) with a `canvas_item` shader, which also allows lower-resolution rendering for pixel-art 3D; or use the `BackBufferCopy` node for 2D effects that must read the screen in the middle of the canvas.

---

## 16. Driving shaders from GDScript

Shaders become gameplay effects when code changes their parameters. The four common ways, in one script (run with `--fixed-fps 10` so that each frame advances the time by exactly 0.1 s):

```gdscript
# file: shaders/driving/drive.gd
extends SceneTree
## Four ways to drive shader parameters from GDScript. Run with --fixed-fps 10.

var enemy_a: Sprite2D
var enemy_b: Sprite2D

func _initialize() -> void:
	var hero: Texture2D = load("res://art/hero.svg")
	var flash_material := ShaderMaterial.new()
	flash_material.shader = load("res://cook2d/hit_flash.gdshader")
	enemy_a = make_sprite(hero, flash_material, 100)
	enemy_b = make_sprite(hero, flash_material, 200)

	# 1. Instance uniform + Tween: flash one enemy, even though the material is shared.
	print("-- 1. tween an instance uniform")
	enemy_a.set_instance_shader_parameter("flash", 1.0)
	var tween := create_tween()
	tween.tween_method(func(v: float) -> void: enemy_a.set_instance_shader_parameter("flash", v),
			1.0, 0.0, 0.3)
	for i in 4:
		await process_frame
		print("frame %d: a.flash = %.2f, b.flash = %s" % [i, enemy_a.get_instance_shader_parameter("flash"),
				enemy_b.get_instance_shader_parameter("flash")])

	# 2. A material parameter on a duplicated material: only this node is affected.
	print("-- 2. duplicate the material")
	var dissolve := ShaderMaterial.new()
	dissolve.shader = load("res://cook2d/dissolve.gdshader")
	enemy_a.material = dissolve
	enemy_b.material = dissolve.duplicate()
	(enemy_b.material as ShaderMaterial).set_shader_parameter("progress", 0.7)
	print("a.progress = %s, b.progress = %s, same material: %s" % [
			dissolve.get_shader_parameter("progress"),
			(enemy_b.material as ShaderMaterial).get_shader_parameter("progress"),
			enemy_a.material == enemy_b.material])

	# 3. A texture made in code: a gradient as the dissolve noise.
	print("-- 3. textures from code")
	var gradient := GradientTexture2D.new()
	gradient.gradient = Gradient.new()
	gradient.fill_to = Vector2(1, 1)
	dissolve.set_shader_parameter("noise_tex", gradient)
	print("noise_tex is ", dissolve.get_shader_parameter("noise_tex").get_class())

	# 4. AnimationPlayer: a property track on "material:shader_parameter/progress".
	print("-- 4. AnimationPlayer track")
	var anim := Animation.new()
	anim.length = 1.0
	var track := anim.add_track(Animation.TYPE_VALUE)
	anim.track_set_path(track, "%s:material:shader_parameter/progress" % enemy_a.name)
	anim.track_insert_key(track, 0.0, 0.0)
	anim.track_insert_key(track, 1.0, 1.0)
	var library := AnimationLibrary.new()
	library.add_animation("dissolve", anim)
	var player := AnimationPlayer.new()
	root.add_child(player)
	player.add_animation_library("", library)
	player.play("dissolve")
	player.seek(0.25, true)
	print("progress at 0.25 s: ", dissolve.get_shader_parameter("progress"))
	quit()

func make_sprite(texture: Texture2D, material: Material, x: float) -> Sprite2D:
	var sprite := Sprite2D.new()
	sprite.name = "Enemy%d" % x
	sprite.texture = texture
	sprite.material = material
	sprite.position = Vector2(x, 100)
	root.add_child(sprite)
	return sprite
```


```console
$ godot --no-header --path shaders --fixed-fps 10 --script res://driving/drive.gd
-- 1. tween an instance uniform
frame 0: a.flash = 1.00, b.flash = <null>
frame 1: a.flash = 0.67, b.flash = 0.0
frame 2: a.flash = 0.33, b.flash = 0.0
frame 3: a.flash = 0.00, b.flash = 0.0
-- 2. duplicate the material
a.progress = 0.0, b.progress = 0.7, same material: false
-- 3. textures from code
noise_tex is GradientTexture2D
-- 4. AnimationPlayer track
progress at 0.25 s: 0.25
```

What the output shows:

1. **Tweening an instance uniform** is the right tool for per-object feedback (hit flash, selection glow, dissolve on death). Enemy B shares the material and is unaffected. Its value reads `<null>` until the node has been drawn once; after that the renderer reports the shader default 0.0.
2. **`duplicate()` gives a node its own material.** Changing it does not affect the original. The editor equivalent is **Make Unique** in the material's context menu, or `resource_local_to_scene = true`, which duplicates the material for every instance of the scene automatically. Each unique material is a separate set of GPU data (but not a separate shader compilation: materials that share a `Shader` share the compiled pipeline). After `duplicate()`, the *original* also reports its defaults (0.0 instead of `null`): duplicating reads every property, which stores the defaults.
3. **Textures** can be created in code (`GradientTexture1D/2D`, `NoiseTexture2D/3D`, `ImageTexture.create_from_image()`, a `ViewportTexture`) and assigned like any value.
4. **Animation tracks** can target a shader parameter with the property path `material:shader_parameter/progress` (or `surface_material_override/0:shader_parameter/...` for a mesh surface). In the editor: select the node, open the material in the inspector and click the key icon next to the parameter while the Animation panel is open. Animation in depth is in [guide 10](10-animation-and-audio.md).

Two more techniques:

- **Global uniforms for world state**: `RenderingServer.global_shader_parameter_set("wind_strength", 1.5)` once per frame (or when it changes) updates every shader that uses it.
- **Per-instance data in a `MultiMesh`**: `MultiMesh.use_colors` / `use_custom_data` with `set_instance_color()` and `set_instance_custom_data()`, read as `COLOR` and `INSTANCE_CUSTOM` in `vertex()`. Thousands of instances get individual values with one draw call. The same `INSTANCE_CUSTOM` holds particle data in particle draw passes.

---

## 17. Visual shaders

A **visual shader** is a node graph that Godot turns into shader code. It is a `VisualShader` resource (a subclass of `Shader`), so it goes into a `ShaderMaterial` exactly like a `.gdshader` and supports the same shader types. Artists who do not write code can build materials, and every node shows a live preview of its output. Under the hood it is just a code generator: everything a visual shader does can be written by hand, and `get_code()` shows you the code.

### The editor

Create one with **New ShaderMaterial → Shader → New VisualShader** (or **New Shader...** and choose *VisualShader* as the type). Double-click it to open the visual shader editor at the bottom:

- Each processor function has its own graph; switch with the drop-down at the top left (**Vertex**, **Fragment**, **Light**; **Start**, **Process**, **Collide**, **Start (custom)**, **Process (custom)** for particles; **Sky**; **Fog**; **Blit**).
- **Right-click** on the empty graph (or drag a connection into empty space) to open **Add Node**, which has a search box and these categories: **Color** (blend modes, color functions, constants), **Conditional** (compare, if, switch, step, smoothstep), **Input** (every built-in such as `TIME`, `UV`, `NORMAL`, plus all inputs of the current stage), **Scalar** (float, int and uint math, constants, parameters), **Textures** (texture sampling of all kinds, triplanar, screen and depth, curve textures), **Transform** (matrix math), **Utility** (fresnel, distance fade, proximity fade, random range, remap, rotation, varyings, SDF functions, world position from depth), **Vector** (vector math, compose and decompose), **Particle** (emitters, randomness, accelerators, in particle shaders), and **Special** (Expression, Global Expression, Comment and Frame, Reroute, custom nodes, and node groups).
- **Parameter** nodes (`FloatParameter`, `ColorParameter`, `Texture2DParameter`, ...) become uniforms; their names appear in the material's inspector.
- Drag between ports to connect; a different port type is converted automatically when possible (a `float` into a `vec3` is splatted, a `vec4` into a `vec3` drops `.w`).
- A button in the editor's top bar shows the **generated shader code**, updated as you edit.
- Visual shaders have **varyings** too: **Manage Varyings** in the top bar, then *VaryingSetter* and *VaryingGetter* nodes.

One difference from code shaders: a new spatial visual shader uses `diffuse_lambert` (the code default is `diffuse_burley`); you can see it in the `render_mode` line of the generated code below. Change it in the graph's settings (the Output node's inspector has **Modes** and **Flags**).

### Building a visual shader in code

The editor saves visual shaders as `.tres` files; tools can build them from GDScript. The building blocks are `VisualShader.add_node(type, node, position, id)` and `connect_nodes(type, from_node, from_port, to_node, to_port)`. Node id 0 is the **Output** node, which always exists; ids 0 and 1 are reserved, so your nodes start at 2. The ports of the Output node are numbered in the order the editor shows them (checked for spatial `fragment()`: 0 `Albedo`, 1 `Alpha`, 2 `Metallic`, 3 `Roughness`, 4 `Specular`, 5 `Emission`, 6 `AO`, 7 `AO Light Affect`, 8 `Normal`, 9 `Normal Map`, 10 `Normal Map Depth`, 11 `Rim`, ...).

```ini
; file: vshader/project.godot
config_version=5

[application]

config/name="G08 Visual Shaders"
```


```gdscript
# file: vshader/build_basic.gd
extends SceneTree
## Builds a small spatial VisualShader in code and prints the generated shader.

const F := VisualShader.TYPE_FRAGMENT

func _initialize() -> void:
	var vs := VisualShader.new()
	vs.set_mode(VisualShader.MODE_SPATIAL)

	# Node ids 0 and 1 are reserved (0 is the Output node, which always exists).
	var time := VisualShaderNodeInput.new()
	time.input_name = "time"
	vs.add_node(F, time, Vector2(-600, 0), 2)

	var speed := VisualShaderNodeFloatParameter.new()
	speed.parameter_name = "speed"
	speed.default_value_enabled = true
	speed.default_value = 2.0
	vs.add_node(F, speed, Vector2(-600, 150), 3)

	var mul := VisualShaderNodeFloatOp.new()
	mul.operator = VisualShaderNodeFloatOp.OP_MUL
	vs.add_node(F, mul, Vector2(-400, 50), 4)

	var sine := VisualShaderNodeFloatFunc.new()
	sine.function = VisualShaderNodeFloatFunc.FUNC_SIN
	vs.add_node(F, sine, Vector2(-250, 50), 5)

	var tint := VisualShaderNodeColorParameter.new()
	tint.parameter_name = "tint"
	vs.add_node(F, tint, Vector2(-250, 200), 6)

	var scale := VisualShaderNodeVectorOp.new()
	scale.operator = VisualShaderNodeVectorOp.OP_MUL
	vs.add_node(F, scale, Vector2(-100, 100), 7)

	# An Expression node holds shader code typed in the node itself.
	var rim := VisualShaderNodeExpression.new()
	rim.add_input_port(0, VisualShaderNode.PORT_TYPE_VECTOR_3D, "n")
	rim.add_input_port(1, VisualShaderNode.PORT_TYPE_VECTOR_3D, "v")
	rim.add_output_port(0, VisualShaderNode.PORT_TYPE_SCALAR, "rim")
	rim.set_expression("rim = pow(1.0 - clamp(dot(n, v), 0.0, 1.0), 3.0);")
	vs.add_node(F, rim, Vector2(-250, 350), 8)
	var normal := VisualShaderNodeInput.new()
	normal.input_name = "normal"
	vs.add_node(F, normal, Vector2(-450, 330), 9)
	var view := VisualShaderNodeInput.new()
	view.input_name = "view"
	vs.add_node(F, view, Vector2(-450, 400), 10)

	# connect_nodes(type, from_node, from_port, to_node, to_port)
	var links := [
		[2, 0, 4, 0], [3, 0, 4, 1],   # time * speed
		[4, 0, 5, 0],                 # sin(...)
		[5, 0, 7, 0], [6, 0, 7, 1],   # (float -> vec3) * tint
		[7, 0, 0, 0],                 # -> Albedo (output port 0)
		[9, 0, 8, 0], [10, 0, 8, 1],  # normal, view -> expression
		[8, 0, 0, 5],                 # rim -> Emission (output port 5)
	]
	for l: Array in links:
		var err := vs.connect_nodes(F, l[0], l[1], l[2], l[3])
		if err != OK:
			print("cannot connect %s: %s" % [l, error_string(err)])
	print(vs.get_code())
	ResourceSaver.save(vs, "res://basic_visual_shader.tres")
	quit()
```


```console
$ godot --headless --no-header --path vshader --script res://build_basic.gd
shader_type spatial;
render_mode blend_mix, depth_draw_opaque, depth_test_default, cull_back, diffuse_lambert, specular_schlick_ggx;

uniform float speed = 2.0;
uniform vec4 tint : source_color;



void fragment() {
// Input:2
	float n_out2p0 = TIME;


// FloatParameter:3
	float n_out3p0 = speed;


// FloatOp:4
	float n_out4p0 = n_out2p0 * n_out3p0;


// FloatFunc:5
	float n_out5p0 = sin(n_out4p0);


// ColorParameter:6
	vec4 n_out6p0 = tint;


// VectorOp:7
	vec3 n_out7p0 = vec3(n_out5p0) * vec3(n_out6p0.xyz);


// Input:9
	vec3 n_out9p0 = NORMAL;


// Input:10
	vec3 n_out10p0 = VIEW;


	float n_out8p0;
// Expression:8
	n_out8p0 = 0.0;
	{
		n_out8p0 = pow(1.0 - clamp(dot(n_out9p0, n_out10p0), 0.0, 1.0), 3.0);
	}


// Output:0
	ALBEDO = n_out7p0;
	EMISSION = vec3(n_out8p0);


}
```

Visual shaders generate code without a renderer, so this one runs headless. Each node becomes a block named after its type and id (`// FloatOp:4`), and outputs are local variables named `n_out<node>p<port>`.

The **Expression** node (category *Special*) holds a piece of shader code with named inputs and outputs, as `rim` above: use it when a graph of ten math nodes would express one line of code. A **Global Expression** node holds code that goes outside the functions (helper functions, constants), available to every Expression node.

### Custom nodes

A `VisualShaderNodeCustom` script adds a new node type to the Add Node dialog. It needs `@tool` (it runs in the editor) and a `class_name` (that is how the editor finds it); the category and name come from `_get_category()` and `_get_name()`. Custom nodes are how addons ship reusable shader functions to artists.

```gdscript
# file: vshader/posterize_node.gd
@tool
class_name VisualShaderNodePosterize
extends VisualShaderNodeCustom
## A custom visual shader node. With @tool and class_name it appears in the
## editor's Add Node dialog under the category returned by _get_category().

func _get_name() -> String:
	return "Posterize"

func _get_category() -> String:
	return "Color"

func _get_description() -> String:
	return "Reduces each color channel to a number of levels."

func _get_return_icon_type() -> PortType:
	return PORT_TYPE_VECTOR_3D

func _get_input_port_count() -> int:
	return 2

func _get_input_port_name(port: int) -> String:
	return ["color", "levels"][port]

func _get_input_port_type(port: int) -> PortType:
	return [PORT_TYPE_VECTOR_3D, PORT_TYPE_SCALAR][port]

func _get_input_port_default_value(port: int) -> Variant:
	return [Vector3.ONE, 4.0][port]

func _get_output_port_count() -> int:
	return 1

func _get_output_port_name(_port: int) -> String:
	return "color"

func _get_output_port_type(_port: int) -> PortType:
	return PORT_TYPE_VECTOR_3D

# Code that goes once into the shader (outside any function).
func _get_global_code(_mode: Shader.Mode) -> String:
	return "vec3 posterize(vec3 c, float levels) {\n\treturn floor(c * levels + 0.5) / levels;\n}\n"

# Code for each use of the node. input_vars holds the expressions connected to
# the inputs; write the results to output_vars.
func _get_code(input_vars: Array[String], output_vars: Array[String],
		_mode: Shader.Mode, _type: VisualShader.Type) -> String:
	return "%s = posterize(%s, %s);" % [output_vars[0], input_vars[0], input_vars[1]]
```


```gdscript
# file: vshader/use_custom.gd
extends SceneTree
## Uses the custom Posterize node in a canvas_item VisualShader.

const F := VisualShader.TYPE_FRAGMENT

func _initialize() -> void:
	var vs := VisualShader.new()
	vs.set_mode(VisualShader.MODE_CANVAS_ITEM)
	var color := VisualShaderNodeInput.new()
	color.input_name = "color"
	vs.add_node(F, color, Vector2(-400, 0), 2)
	var posterize := VisualShaderNodePosterize.new()
	# The editor fills unconnected inputs from _get_input_port_default_value()
	# when you add the node; a node created in code has no defaults yet, and an
	# unconnected input would generate an empty argument: "posterize(c, )".
	posterize.set_input_port_default_value(1, 4.0)
	vs.add_node(F, posterize, Vector2(-200, 0), 3)
	vs.connect_nodes(F, 2, 0, 3, 0) # color (vec4) -> color (vec3): converted automatically
	vs.connect_nodes(F, 3, 0, 0, 0) # -> Color output
	print(vs.get_code())
	quit()
```


`class_name` scripts are found through the project's global class cache (`.godot/global_script_class_cache.cfg`), which the editor or `--import` builds, so import the project once:

```console
$ (godot --headless --no-header --path vshader --import; true) >/dev/null 2>&1
$ godot --headless --no-header --path vshader --script res://use_custom.gd
shader_type canvas_item;
render_mode blend_mix;



// Posterize
vec3 posterize(vec3 c, float levels) {
	return floor(c * levels + 0.5) / levels;
}


void fragment() {
// Input:2
	vec4 n_out2p0 = COLOR;


	vec3 n_out3p0;
// Posterize:3
	float n_in3p1 = 4.00000;
	{
		n_out3p0 = posterize(vec3(n_out2p0.xyz), n_in3p1);
	}


// Output:0
	COLOR.rgb = n_out3p0;


}
```

`_get_global_code()` was emitted once, at the top (marked `// Posterize`), and `_get_code()` once per node, inside braces so its local variables do not clash. Other optional virtual methods: `_get_func_code()` (code at the start of the processor function), `_is_available(mode, type)` (hide the node where it makes no sense, for example in particle shaders), `_is_highend()` (Forward+ and Mobile only), and `_get_property_count()`/`_get_property_name()`/`_get_property_options()` for drop-down options shown on the node (read them in `_get_code()` with `get_option_index()`).

### New in 4.8: node groups

Large visual shaders become a tangle of wires, and before 4.8 the only way to reuse part of a graph was a custom node written in code. Godot 4.8 adds **node groups** (also called subgraphs): a part of a graph saved as its own resource, with named input and output ports, used as a single node in any number of visual shaders.

The classes:

| Class | Role |
|---|---|
| `VisualShaderGroup` (a `Resource`) | The group itself: its own node graph, `group_name`, and its input and output ports (`insert_input_port(id, type, name)`, `insert_output_port(...)`, `input_port_count`, `output_port_count`). Saved as a `.tres`. Has the same graph API as `VisualShader` (`add_node`, `connect_nodes`, `get_node_list`, ...) but without the shader type argument. |
| `VisualShaderNodeGroup` | A node in a visual shader that **uses** a group (`group` property). Its ports are the group's ports. |
| `VisualShaderNodeGroupInput` | Inside the group: outputs the group's input values. |
| `VisualShaderNodeGroupOutput` | Inside the group: receives the group's results. |

**In the editor**: select several nodes in a visual shader, right-click and choose **Make Node Group**. Godot moves the selected nodes into a new `VisualShaderGroup`, creates input and output ports for every connection that crossed the selection border, and leaves a single group node in their place. Double-click the group node to edit the group's graph (with its Group Input and Group Output nodes); the ports are edited in the group's inspector. Save the group as a `.tres` (from the inspector's resource menu) to reuse it in other shaders: drag the file into a graph or pick it in the group node's `group` property. Editing the group updates every shader that uses it, because each `VisualShaderGroup` emits `changed` and every node that uses it regenerates its shader.

**In code**, here is a "Rim" group (the fresnel term of [section 12](#12-3d-cookbook)) with three inputs and one output:

```gdscript
# file: vshader/build_group.gd
extends SceneTree
## New in 4.8: builds a VisualShaderGroup ("node group") in code and saves it.

func _initialize() -> void:
	var group := VisualShaderGroup.new()
	group.group_name = "Rim"
	# The group's interface: these become the ports of every node that uses it.
	group.insert_input_port(0, VisualShaderNode.PORT_TYPE_VECTOR_3D, "normal")
	group.insert_input_port(1, VisualShaderNode.PORT_TYPE_VECTOR_3D, "view")
	group.insert_input_port(2, VisualShaderNode.PORT_TYPE_SCALAR, "power")
	group.insert_output_port(0, VisualShaderNode.PORT_TYPE_SCALAR, "rim")

	# Inside the group, a Group Input node (id 0) exposes the input ports as
	# outputs, and a Group Output node (id 1) takes the results.
	# In 4.8.0, add_node() does not link these two nodes to their group (the
	# editor uses an internal method), and code generation then fails with
	# 'Parameter "group" is null'. Setting them as properties does link them,
	# exactly as loading a saved group does.
	group.set("nodes/0/node", VisualShaderNodeGroupInput.new())
	group.set("nodes/1/node", VisualShaderNodeGroupOutput.new())
	group.set_node_position(1, Vector2(600, 0))

	var dot := VisualShaderNodeDotProduct.new()
	group.add_node(dot, Vector2(200, 0), 2)
	var one_minus := VisualShaderNodeFloatFunc.new()
	one_minus.function = VisualShaderNodeFloatFunc.FUNC_ONEMINUS
	group.add_node(one_minus, Vector2(350, 0), 3)
	var power := VisualShaderNodeFloatOp.new()
	power.operator = VisualShaderNodeFloatOp.OP_POW
	group.add_node(power, Vector2(500, 0), 4)

	# connect_nodes(from_node, from_port, to_node, to_port): no shader type argument.
	for l: Array in [[0, 0, 2, 0], [0, 1, 2, 1], [2, 0, 3, 0], [3, 0, 4, 0], [0, 2, 4, 1], [4, 0, 1, 0]]:
		var err := group.connect_nodes(l[0], l[1], l[2], l[3])
		assert(err == OK)
	print("nodes: ", group.get_node_list())
	print("ports: in %d, out %d" % [group.input_port_count, group.output_port_count])
	print("saved: ", error_string(ResourceSaver.save(group, "res://rim_group.tres")))
	quit()
```


```console
$ godot --headless --no-header --path vshader --script res://build_group.gd
nodes: [0, 1, 2, 3, 4]
ports: in 3, out 1
saved: OK
$ cat vshader/rim_group.tres
[gd_resource type="VisualShaderGroup" format=3]

[sub_resource type="VisualShaderNodeGroupInput" id="VisualShaderNodeGroupInput_<any>"]

[sub_resource type="VisualShaderNodeGroupOutput" id="VisualShaderNodeGroupOutput_<any>"]

[sub_resource type="VisualShaderNodeDotProduct" id="VisualShaderNodeDotProduct_<any>"]

[sub_resource type="VisualShaderNodeFloatFunc" id="VisualShaderNodeFloatFunc_<any>"]
function = 31

[sub_resource type="VisualShaderNodeFloatOp" id="VisualShaderNodeFloatOp_<any>"]
operator = 5

[resource]
group_name = "Rim"
input_port_count = 3
output_port_count = 1
input_port_0/name = "normal"
input_port_0/type = 4
input_port_1/name = "view"
input_port_1/type = 4
input_port_2/name = "power"
output_port_0/name = "rim"
nodes/0/node = SubResource("VisualShaderNodeGroupInput_<any>")
nodes/0/position = Vector2(0, 0)
nodes/1/node = SubResource("VisualShaderNodeGroupOutput_<any>")
nodes/1/position = Vector2(600, 0)
nodes/2/node = SubResource("VisualShaderNodeDotProduct_<any>")
nodes/2/position = Vector2(200, 0)
nodes/3/node = SubResource("VisualShaderNodeFloatFunc_<any>")
nodes/3/position = Vector2(350, 0)
nodes/4/node = SubResource("VisualShaderNodeFloatOp_<any>")
nodes/4/position = Vector2(500, 0)
nodes/connections = PackedInt32Array(0, 0, 2, 0, 0, 1, 2, 1, 2, 0, 3, 0, 3, 0, 4, 0, 0, 2, 4, 1, 4, 0, 1, 0)
```

The saved file shows the format: the port interface (`input_port_N/name`, `input_port_N/type`, where type 4 is `PORT_TYPE_VECTOR_3D` and the missing type of port 2 means the default 0, `PORT_TYPE_SCALAR`), the nodes and a flat list of connections (`from_node, from_port, to_node, to_port` four numbers at a time). It is also a perfectly good file to write by hand.

Now two group nodes in one shader, using the same group with different `power` values:

```gdscript
# file: vshader/use_group.gd
extends SceneTree
## Uses the saved "Rim" group twice in a spatial VisualShader and prints the code.

const F := VisualShader.TYPE_FRAGMENT

func _initialize() -> void:
	var rim_group: VisualShaderGroup = load("res://rim_group.tres")
	var vs := VisualShader.new()
	vs.set_mode(VisualShader.MODE_SPATIAL)

	var normal := VisualShaderNodeInput.new()
	normal.input_name = "normal"
	vs.add_node(F, normal, Vector2(-500, 0), 2)
	var view := VisualShaderNodeInput.new()
	view.input_name = "view"
	vs.add_node(F, view, Vector2(-500, 100), 3)

	# Two nodes that reference the same group, with different "power" inputs.
	var wide := VisualShaderNodeGroup.new()
	wide.group = rim_group
	wide.set_input_port_default_value(2, 1.5)
	vs.add_node(F, wide, Vector2(-200, 0), 4)
	var thin := VisualShaderNodeGroup.new()
	thin.group = rim_group
	thin.set_input_port_default_value(2, 6.0)
	vs.add_node(F, thin, Vector2(-200, 200), 5)

	for target: int in [4, 5]:
		vs.connect_nodes(F, 2, 0, target, 0)
		vs.connect_nodes(F, 3, 0, target, 1)
	vs.connect_nodes(F, 4, 0, 0, 0) # wide rim -> Albedo (a float becomes vec3)
	vs.connect_nodes(F, 5, 0, 0, 5) # thin rim -> Emission
	print(vs.get_code())
	quit()
```


```console
$ godot --headless --no-header --path vshader --script res://use_group.gd
shader_type spatial;
render_mode blend_mix, depth_draw_opaque, depth_test_default, cull_back, diffuse_lambert, specular_schlick_ggx;



// Group: Rim
void group_Rim_338a35a7(in vec3 p_normal, in vec3 p_view, in float p_power, out float p_rim) {
// Group Input:0
	vec3 n_out0p0 = p_normal;
	vec3 n_out0p1 = p_view;
	float n_out0p2 = p_power;


// DotProduct:2
	float n_out2p0 = dot(n_out0p0, n_out0p1);


// FloatFunc:3
	float n_out3p0 = 1.0 - n_out2p0;


// FloatOp:4
	float n_out4p0 = pow(n_out3p0, n_out0p2);


// Group Output:1
	p_rim = n_out4p0;


}


void fragment() {
// Input:2
	vec3 n_out2p0 = NORMAL;


// Input:3
	vec3 n_out3p0 = VIEW;


	float n_out4p0;
// Rim:4
	float n_in4p2 = 1.50000;
/* Group: Rim */
	group_Rim_338a35a7(n_out2p0, n_out3p0, n_in4p2, n_out4p0);


	float n_out5p0;
// Rim:5
	float n_in5p2 = 6.00000;
/* Group: Rim */
	group_Rim_338a35a7(n_out2p0, n_out3p0, n_in5p2, n_out5p0);


// Output:0
	ALBEDO = vec3(n_out4p0);
	EMISSION = vec3(n_out5p0);


}
```

A group becomes **one function** (`group_Rim_<hash>`) with `in` parameters for its inputs and `out` parameters for its outputs, emitted once no matter how many nodes use it; each group node is one function call. The hash comes from the group's resource path, so it stays stable between runs (an unsaved group uses its instance id instead). Unconnected group inputs use the node's default values (`1.5` and `6.0` here).

When to use what:

| Need | Use |
|---|---|
| A few lines of math, used once | Expression node |
| A reusable piece of graph, editable by artists | Node group (4.8+) |
| A reusable function with options, written in code, shipped in an addon | Custom node (`VisualShaderNodeCustom`) |
| Shared code between text shaders | `.gdshaderinc` include |

---

## 18. Particles in depth

### How GPU particles work

A `GPUParticles3D` (or `GPUParticles2D`) node owns a buffer on the GPU with one record per particle: transform, velocity, color, custom data, flags. Every frame, a **particle shader** (the `process_material`) runs once per particle in a compute-like pass and updates that buffer; the CPU never touches individual particles. Then the node draws its **draw pass mesh** once per particle, with instancing: each instance reads its transform and color from the buffer (`INSTANCE_CUSTOM` holds the custom data in the draw material). That is why GPU particles scale to hundreds of thousands of particles, and also why you cannot read particle positions from GDScript.

The pieces:

| Piece | Property | What it decides |
|---|---|---|
| Emitter node | `GPUParticles3D` | How many (`amount`), how long they live (`lifetime`), timing (`one_shot`, `explosiveness`, `randomness`, `preprocess`, `speed_scale`, `fixed_fps`, `interpolate`), space (`local_coords`), sorting (`draw_order`), culling (`visibility_aabb`) |
| Process material | `process_material` | Behavior: emission shape, velocity, forces, curves over lifetime, color, collision, sub-emitters. A `ParticleProcessMaterial` or a `ShaderMaterial` with a `particles` shader. |
| Draw passes | `draw_pass_1` ... `draw_pass_4` | The mesh drawn per particle (a `QuadMesh` with a billboard material for sprites, any mesh for debris, a `RibbonTrailMesh`/`TubeTrailMesh` for trails) and its material |
| Draw material | the mesh's material, or `material_override` | How each particle looks. Must use the particle color (`vertex_color_use_as_albedo`) and usually a billboard mode. |

### The emitter node

- `amount` is the size of the particle buffer: the maximum number alive at once. Particles are emitted at a rate of `amount / lifetime` per second.
- `one_shot` emits `amount` particles once and stops; `explosiveness = 1.0` emits them all at the same instant (a burst) instead of spreading them over the lifetime. When a one-shot emitter's last particle dies, `emitting` becomes `false` and the `finished` signal is emitted. `restart()` starts it again.
- **`amount_ratio`** (0..1) emits only a fraction of `amount` **without reallocating** the buffer. Changing `amount` itself reallocates the buffer and restarts the system, which causes a visible pop; use `amount_ratio` for things like rain intensity, quality settings or an engine trail that grows with speed.
- **`preprocess`** simulates that many seconds when the node enters the tree, so fire and smoke are already "running" when the player sees them (no ramp-up).
- `fixed_fps` (default 30) runs the simulation at a fixed rate; `interpolate` smooths the drawing between simulation steps. `fract_delta` spreads emission inside a frame for smoother streams.
- `local_coords`: if `true`, particles move with the node (a jetpack flame on a moving character keeps its shape); if `false` (default), emitted particles stay in the world (smoke left behind a moving car).
- `draw_order`: `INDEX` (fast, no sorting), `LIFETIME`/`REVERSE_LIFETIME`, or `VIEW_DEPTH` (sorted back to front, needed for alpha-blended smoke). Additive particles do not need sorting.
- **`visibility_aabb`** is the box used for frustum culling. Godot cannot know where GPU particles are, so it uses this fixed box (default 8 m around the node). If particles fly outside it, the whole system disappears when the box leaves the screen. In the editor, select the node and use **GPUParticles3D → Generate Visibility AABB** in the toolbar.

### `ParticleProcessMaterial`

The built-in process material covers most effects without code. Its property groups, in inspector order:

| Group | Main properties |
|---|---|
| Time | `lifetime_randomness` |
| Spawn: position | `emission_shape`: `POINT`, `SPHERE`, `SPHERE_SURFACE`, `BOX`, `RING` (with axis, radius, inner radius, height, cone angle), `POINTS` and `DIRECTED_POINTS` (from textures, generated in the editor from a mesh with **GPUParticles3D → Create Emission Points From Node**); `emission_shape_offset`, `emission_shape_scale` |
| Spawn: angle and velocity | `angle_min/max`; `direction`, `spread` (cone, in degrees), `flatness`, `initial_velocity_min/max`, `inherit_velocity_ratio` (take some of the emitter's motion), `velocity_pivot` |
| Animated velocity | `angular_velocity`, `directional_velocity`, `orbit_velocity` (2D), `radial_velocity`, `velocity_limit_curve` |
| Accelerations | `gravity` (a vector, default `(0, -9.8, 0)`), `linear_accel`, `radial_accel`, `tangential_accel`, `damping` |
| Display | `scale_min/max` and `scale_curve`, `scale_over_velocity`, `color`, `color_ramp` (over lifetime), `color_initial_ramp` (random start color), `alpha_curve`, `emission_curve`, `hue_variation`, `anim_speed`/`anim_offset` (flipbook) |
| Turbulence | `turbulence_enabled`, noise strength, scale, speed, influence over life: a 3D noise field that makes smoke and magic swirl |
| Collision | `collision_mode` (`RIGID` bounces with `collision_bounce` and `collision_friction`; `HIDE_ON_CONTACT` kills the particle), `collision_use_scale` |
| Sub emitter | `sub_emitter_mode` (`CONSTANT`, `AT_END`, `AT_COLLISION`, `AT_START`), amounts, `sub_emitter_keep_velocity` |
| Particle flags | `particle_flag_align_y` (point along velocity), `particle_flag_rotate_y`, `particle_flag_disable_z` (2D), `particle_flag_damping_as_friction`, **new in 4.8** `particle_flag_preserve_color` |

Most numeric properties are min/max **ranges** (each particle picks a random value) with an optional **curve** (`CurveTexture`) that scales the value over the particle's life. Colors over life come from a `GradientTexture1D`. Colors can go above 1.0 for HDR: with glow enabled in the `Environment`, `Color(2.5, 1.4, 0.4)` blooms like hot sparks.

**New in 4.8: `particle_flag_preserve_color`.** Normally the process material computes each particle's color from scratch (`color` × ramps), so a color given at spawn time is lost. With this flag, the color a particle has when it is spawned (passed by `emit_particle()` with `EMIT_FLAG_COLOR`, or by a parent's `emit_subparticle()` with `FLAG_EMIT_COLOR`) is stored (in `USERDATA2`, as the generated code shows) and used as the base that `color`, `color_ramp` and the other color settings multiply. Example: one shared spark emitter used by many weapons, each emitting in its own color.

### Draw materials and flipbooks

The draw pass mesh needs a material that uses the particle data:

- `vertex_color_use_as_albedo = true`, so `color`/`color_ramp` reach the screen.
- `billboard_mode = BILLBOARD_ENABLED` (always face the camera), `BILLBOARD_FIXED_Y` (rotate around Y only: trees, fire) or `BILLBOARD_PARTICLES` (faces the camera and also applies the particle's rotation).
- `transparency` and `blend_mode`: `ADD` for fire, sparks and magic; `MIX` with `draw_order = VIEW_DEPTH` for smoke.
- **Flipbook animation** (a sprite sheet with several frames): set `particles_anim_h_frames` and `particles_anim_v_frames` to the grid size, `particles_anim_loop`, and drive the frame with `anim_speed`/`anim_offset` in the process material (`anim_speed = 1` plays the sheet once over the particle's lifetime). **New in 4.8: `particles_anim_enabled`** (`BaseMaterial3D.FEATURE_PARTICLES_ANIMATION`) switches flipbook animation on by itself. Before 4.8 the flipbook was only available with `billboard_mode = BILLBOARD_PARTICLES`; now it also works with `BILLBOARD_ENABLED`, `BILLBOARD_FIXED_Y` or no billboard at all (animated mesh particles). Old materials that use `BILLBOARD_PARTICLES` keep animating (compatibility code, hidden when the engine is built without deprecated features).
- `TubeTrailMesh` and `RibbonTrailMesh` draw passes need `trail_enabled` on the node and a material with `use_particle_trails = true` (or `render_mode particle_trails` in a shader).

In 2D, `GPUParticles2D` uses the same `ParticleProcessMaterial` (with `particle_flag_disable_z`), a `texture` instead of meshes, and a `CanvasItemMaterial` with `particles_animation = true` for flipbooks.

### Collision, attractors and sub-emitters

GPU particles cannot see physics bodies. They collide with special nodes that describe shapes in a way the particle shader can read:

| Node | Shape | Notes |
|---|---|---|
| `GPUParticlesCollisionBox3D`, `...Sphere3D` | Primitives | Cheap, exact; floors, walls, characters |
| `GPUParticlesCollisionSDF3D` | A baked 3D **signed distance field** of the meshes inside its box | Bake in the editor (**Bake SDF** in the toolbar); static level geometry |
| `GPUParticlesCollisionHeightField3D` | A height map rendered from above, updated in real time | Large outdoor areas, rain and snow on terrain, moving objects (`update_mode`) |

Attractors pull (positive `strength`) or push (negative) particles: `GPUParticlesAttractorSphere3D`, `...Box3D` and `...VectorField3D` (a 3D texture of directions, for wind tunnels and swirls); `attenuation` controls the falloff and `directionality` blends between "toward the center" and "along the attractor's -Z axis". `collision_base_size` on the emitter is the particle radius used for collisions. Collision and attractor nodes have a `cull_mask` to affect only some emitters. In 2D, `GPUParticles2D` collides with `LightOccluder2D`s through the 2D SDF and has no attractors.

A **sub-emitter** is a second particle node whose particles are spawned by the particles of the first: `sub_emitter` on the parent emitter is a `NodePath` to it, the sub-emitter's own `emitting` is `false`, and the parent's process material says when (`AT_END` for fireworks, `AT_COLLISION` for splashes and sparks on impact, `CONSTANT` for smoke behind each rocket).

All of these appear in one rendered scene at the end of [section 19](#19-trail3d-and-line-effects).

### Particle shaders

When `ParticleProcessMaterial` is not enough, write the process material as a `particles` shader. `start()` runs when a particle is spawned (or re-spawned), `process()` every simulation step. You own the state: position and size live in `TRANSFORM`, `VELOCITY` is applied automatically (unless `disable_velocity`), and `CUSTOM` holds whatever you want. By the convention of `ParticleProcessMaterial`, `CUSTOM.y` is the age ratio (0..1) and `CUSTOM.z` the flipbook frame ratio that `BaseMaterial3D`'s particle animation reads as `INSTANCE_CUSTOM.z`; follow it if you want built-in draw materials to keep working. This one ignores physics and places each particle on a helix, from its age and a random phase:

```glsl
// file: shaders/particles/spiral.gdshader
shader_type particles;
// A custom particle shader: particles climb a helix. No ParticleProcessMaterial.
render_mode disable_velocity;

uniform float radius = 0.8;
uniform float height = 2.5;
uniform float turns = 2.0;
uniform vec4 color_a : source_color = vec4(1.0, 0.3, 0.8, 1.0);
uniform vec4 color_b : source_color = vec4(0.3, 0.6, 1.0, 1.0);

// A cheap hash: a pseudo-random number from an integer seed.
float hash(uint n) {
	n = (n << 13u) ^ n;
	n = n * (n * n * 15731u + 789221u) + 1376312589u;
	return float(n & 0x7fffffffu) / float(0x7fffffff);
}

void start() {
	// CUSTOM.x: a random phase for this particle; CUSTOM.y: age ratio (0..1).
	CUSTOM.x = hash(NUMBER + RANDOM_SEED);
	CUSTOM.y = 0.0;
	COLOR = mix(color_a, color_b, CUSTOM.x);
}

void process() {
	CUSTOM.y += DELTA / LIFETIME;
	float t = CUSTOM.y;
	float angle = (t * turns + CUSTOM.x) * TAU;
	vec3 pos = vec3(cos(angle) * radius, t * height, sin(angle) * radius);
	float size = 0.07 * sin(t * PI); // grow then shrink
	// TRANSFORM is relative to the emitter (local_coords) or the world: here the
	// node uses local coordinates, so this is the position around the node.
	TRANSFORM = mat4(vec4(size, 0.0, 0.0, 0.0), vec4(0.0, size, 0.0, 0.0),
			vec4(0.0, 0.0, size, 0.0), vec4(pos, 1.0));
	if (t >= 1.0) {
		ACTIVE = false;
	}
}
```


Things to know about particle shaders:

- There is no built-in random function; hash `NUMBER`, `INDEX` and `RANDOM_SEED` as above (or use the `rand_from_seed()`-style helpers you can copy from a `ParticleProcessMaterial` converted to a shader: **right-click the material → Convert to ShaderMaterial**). The converted code is the best documentation of how the built-in material works.
- Setting `ACTIVE = false` kills the particle; the emitter respawns it later in `start()`.
- `emit_subparticle(TRANSFORM, VELOCITY, COLOR, CUSTOM, FLAG_EMIT_POSITION | FLAG_EMIT_VELOCITY)` spawns a particle in the sub-emitter from inside `process()`, for full control over sub-emission.
- `USERDATA1`...`USERDATA6` are extra per-particle `vec4`s available when the shader uses them, for state that does not fit in `CUSTOM`.

### The run-time API

```gdscript
# file: shaders/particles/api.gd
extends SceneTree
## The run-time API of GPUParticles3D. Run with --fixed-fps 30.

func _initialize() -> void:
	var process := ParticleProcessMaterial.new()
	process.direction = Vector3.UP
	process.spread = 20.0
	process.initial_velocity_min = 2.0
	process.initial_velocity_max = 2.0
	process.gravity = Vector3(0, -9.8, 0)

	var burst := GPUParticles3D.new()
	burst.process_material = process
	burst.draw_pass_1 = QuadMesh.new()
	burst.amount = 32
	burst.lifetime = 0.5
	burst.one_shot = true         # emit `amount` particles once, then stop
	burst.explosiveness = 1.0     # all at the same moment instead of spread over the lifetime
	burst.emitting = false
	root.add_child(burst)

	var frames := [0]
	burst.finished.connect(func() -> void: print("finished after %d frames" % frames[0]))
	burst.emitting = true         # start the one-shot burst
	print("emitting: ", burst.emitting)
	while burst.emitting:
		await process_frame
		frames[0] += 1
	print("emitting: ", burst.emitting)

	burst.restart()               # restart() re-arms a one-shot emitter and emits again
	print("after restart(): emitting = ", burst.emitting)
	# Particles are culled with this fixed box, not with their real positions.
	print("visibility_aabb: ", burst.visibility_aabb)

	# amount_ratio emits a fraction of `amount` without reallocating the buffers.
	burst.amount_ratio = 0.25
	print("amount %d, amount_ratio %.2f -> about %d particles" % [burst.amount, burst.amount_ratio,
			roundi(burst.amount * burst.amount_ratio)])

	# The CPU version of the same effect, for the Compatibility renderer or for
	# effects that need to be read back on the CPU.
	var cpu := CPUParticles3D.new()
	cpu.convert_from_particles(burst)
	print("CPUParticles3D: amount %d, lifetime %.1f, one_shot %s, velocity %.1f..%.1f, gravity %s" % [
			cpu.amount, cpu.lifetime, cpu.one_shot, cpu.initial_velocity_min,
			cpu.initial_velocity_max, cpu.gravity])
	cpu.free() # never added to the tree, so free it ourselves
	quit()
```


```console
$ godot --no-header --path shaders --fixed-fps 30 --script res://particles/api.gd
emitting: true
finished after 16 frames
emitting: false
after restart(): emitting = true
visibility_aabb: [P: (-4.0, -4.0, -4.0), S: (8.0, 8.0, 8.0)]
amount 32, amount_ratio 0.25 -> about 8 particles
CPUParticles3D: amount 32, lifetime 0.5, one_shot true, velocity 2.0..2.0, gravity (0.0, -9.8, 0.0)
```

The one-shot burst with a 0.5 s lifetime finished after 16 frames at 30 fps (15 frames of life plus the frame it was emitted in), then `emitting` turned `false`. Other methods: `emit_particle(xform, velocity, color, custom, flags)` emits one particle from code (for example on each footstep; the emitter must have room in its `amount`); `request_particles_process(time)` advances the simulation by a given time; `capture_aabb()` is what the editor's Generate Visibility AABB uses (in 4.8.0 it fails in a running game because the particle buffer is not readable outside the editor).

### `CPUParticles3D`

`CPUParticles2D/3D` simulate on the CPU with the same parameters set directly on the node (no process material, no shaders, no collision nodes, no sub-emitters, no trails, no turbulence). They exist for the Compatibility renderer on old devices (where GPU particles are limited) and for effects whose particles you want to read on the CPU. **Convert** a GPU system in the editor with **GPUParticles3D → Convert to CPUParticles3D** in the toolbar, or in code with `CPUParticles3D.convert_from_particles(gpu_particles)`, as above. The Compatibility renderer also runs `GPUParticles` (since Godot 4.2), with some features missing; `CPUParticles` remain the safest choice for very old or low-end devices.

---

## 19. Trail3D and line effects

**New in 4.8: `Trail3D`**, a node that leaves a ribbon behind it as it moves: sword swings, motion trails, tire marks, magic missiles, the light trail of a ship. Before 4.8 you needed particle trails (a particle system with one particle and `trail_enabled`) or your own `ImmediateMesh` code.

`Trail3D` inherits from `LineBase3D` (also new, a `GeometryInstance3D`), which holds the shared enums for line-shaped geometry. Every frame the node records its global position when it has moved at least `min_section_length` (default 0.2 m) and builds a ribbon mesh through the recorded points. Properties:

| Property | Default | Meaning |
|---|---|---|
| `emitting` | `true` | Record new points. Set to `false` to let the trail fade out; `clear()` removes it at once. |
| `limit_mode` | `LIMIT_MODE_LIFETIME` | Points disappear after `lifetime` seconds (default 0.2), or with `LIMIT_MODE_MAX_LENGTH` when the trail is longer than `max_length` meters. `get_current_length()` returns the length now. |
| `width`, `width_curve` | 0.3, none | Ribbon width, optionally scaled along the trail by a `Curve` (head at 0, tail at 1): taper the tail to a point. |
| `color`, `color_gradient` | white, none | Color, multiplied by a `Gradient` along the trail. Passed to the shader as `COLOR`. |
| `mesh_alignment` | `MESH_ALIGNMENT_BILLBOARD` | `BILLBOARD` turns the ribbon toward the camera (always visible, like a laser); `LOCAL` keeps it flat in the node's orientation (a sword blade's swept surface, tire marks). |
| `tiling_mode`, `tiling_multiplier` | `TILING_MODE_TILE`, 1.0 | How `UV.x` runs along the trail: `TILE` in meters (textures repeat with distance), `STRETCH` from 0 at the head to 1 at the tail (one texture over the whole trail). |
| `pin_uv` | `false` | In tile mode, fix the texture to the world so it does not slide along the trail as it grows ("world-space UV pinning"). |
| `material_mode`, `material` | `MATERIAL_MODE_MIX` | `MIX` and `ADD` use built-in unshaded shaders (alpha-blended or additive); `CUSTOM` uses your `ShaderMaterial`. |

### A custom Trail3D shader

Two things about custom trail materials are easy to get wrong (both found while writing this example):

1. **`material` is ignored unless `material_mode` is `MATERIAL_MODE_CUSTOM` first.** The setter returns early in the other modes, so in code set `material_mode = LineBase3D.MATERIAL_MODE_CUSTOM` **before** `material = ...`. (In a `.tscn` the order is right automatically, because `material_mode` is saved before `material`.)
2. **With `MESH_ALIGNMENT_BILLBOARD`, your vertex shader must do the billboarding.** The trail mesh has all three vertices of each cross-section on the center line, and passes the direction of the trail and the half width in `CUSTOM0`; Godot's built-in trail shaders spread the vertices sideways, facing the camera, in `vertex()`. A custom shader without that code draws a ribbon of zero width, which is invisible. Copy the vertex function below (it is Godot's own), or use `MESH_ALIGNMENT_LOCAL`, where the mesh already has its width. In the editor, switching `material_mode` to Default or Default Additive while `material` is empty fills it with a copy of the built-in shader, a good starting point to edit.

The mesh data a trail shader receives: `UV.x` along the trail (meters in tile mode, 0 at the head to 1 at the tail in stretch mode), `UV.y` across it (0 and 1 at the edges, 0.5 in the middle), `COLOR` (the color times the gradient, already converted to linear).

```glsl
// file: shaders/particles/trail_glow.gdshader
shader_type spatial;
// A custom Trail3D shader. With mesh_alignment = Billboard, Trail3D sends the
// trail's tangent and half width in CUSTOM0 and expects the vertex shader to
// turn the ribbon toward the camera (this is Godot's own billboard code).
render_mode unshaded, blend_add, depth_draw_never, cull_disabled;

uniform vec4 head_color : source_color = vec4(1.0, 0.9, 0.4, 1.0);
uniform vec4 tail_color : source_color = vec4(1.0, 0.1, 0.4, 1.0);

void vertex() {
	if (dot(CUSTOM0.xyz, CUSTOM0.xyz) > 0.0) {
		vec3 to_vertex = VERTEX - (inverse(MODELVIEW_MATRIX) * vec4(0.0, 0.0, 0.0, 1.0)).xyz;
		vec3 binormal = normalize(cross(to_vertex, CUSTOM0.xyz));
		VERTEX += CUSTOM0.w * binormal;
	}
}

void fragment() {
	// UV.x: 0 at the head (newest point), 1 at the tail with tiling_mode = Stretch.
	// UV.y: 0 and 1 at the two edges, 0.5 in the middle.
	float across = 1.0 - abs(UV.y - 0.5) * 2.0;     // 1 in the middle, 0 at the edges
	float fade = 1.0 - UV.x;
	vec3 color = mix(head_color.rgb, tail_color.rgb, UV.x);
	ALBEDO = color * pow(across, 1.5) * fade * 2.0;
}
```


```gdscript
# file: shaders/particles/orbit.gd
extends Node3D
## Moves this node around its parent's origin, so that a Trail3D child draws a ribbon.

@export var radius: float = 1.0
@export var speed: float = 3.0
var _t: float = 0.0

func _process(delta: float) -> void:
	_t += delta * speed
	position = Vector3(cos(_t) * radius, 1.2 + sin(_t * 2.0) * 0.4, sin(_t) * radius)
```


In the scene below, the `Trail3D` is a child of an `Orbiter` node that circles its parent.

### Particles and a trail in one scene

One scene shows the effects of sections 18 and 19: fire with turbulence and flipbook smoke, sparks with collision and ribbon trails, fireworks with a sub-emitter, a ring of particles pulled by an attractor, the helix particle shader, and the `Trail3D` with the custom shader above. First a flipbook image for the smoke (a 4×4 grid of puffs):

```xml
<!-- file: shaders/art/puff_sheet.svg -->
<svg xmlns="http://www.w3.org/2000/svg" width="256" height="256" viewBox="0 0 256 256">
  <!-- A 4x4 flipbook: a soft puff that grows and fades over 16 frames. -->
  <defs>
    <radialGradient id="puff">
      <stop offset="0" stop-color="#ffffff" stop-opacity="1"/>
      <stop offset="1" stop-color="#ffffff" stop-opacity="0"/>
    </radialGradient>
  </defs>
  <g fill="url(#puff)">
    <circle cx="32" cy="32" r="8" opacity="1.0"/>
    <circle cx="96" cy="32" r="10" opacity="1.0"/>
    <circle cx="160" cy="32" r="12" opacity="0.95"/>
    <circle cx="224" cy="32" r="14" opacity="0.9"/>
    <circle cx="32" cy="96" r="16" opacity="0.85"/>
    <circle cx="96" cy="96" r="18" opacity="0.8"/>
    <circle cx="160" cy="96" r="20" opacity="0.75"/>
    <circle cx="224" cy="96" r="22" opacity="0.7"/>
    <circle cx="32" cy="160" r="23" opacity="0.6"/>
    <circle cx="96" cy="160" r="24" opacity="0.5"/>
    <circle cx="160" cy="160" r="25" opacity="0.45"/>
    <circle cx="224" cy="160" r="26" opacity="0.4"/>
    <circle cx="32" cy="224" r="27" opacity="0.3"/>
    <circle cx="96" cy="224" r="28" opacity="0.2"/>
    <circle cx="160" cy="224" r="29" opacity="0.12"/>
    <circle cx="224" cy="224" r="30" opacity="0.05"/>
  </g>
</svg>
```


```ini
; file: shaders/particles/particles.tscn
[gd_scene format=3]

[ext_resource type="Texture2D" path="res://art/puff_sheet.svg" id="1_puff"]
[ext_resource type="Shader" path="res://particles/spiral.gdshader" id="2_spiral"]
[ext_resource type="Shader" path="res://particles/trail_glow.gdshader" id="3_trail"]
[ext_resource type="Script" path="res://particles/orbit.gd" id="4_orbit"]

[sub_resource type="Environment" id="Env"]
background_mode = 1
background_color = Color(0.03, 0.03, 0.07, 1)
ambient_light_source = 2
ambient_light_color = Color(0.3, 0.3, 0.4, 1)
tonemap_mode = 2
glow_enabled = true

[sub_resource type="PlaneMesh" id="Ground"]
size = Vector2(24, 8)

[sub_resource type="StandardMaterial3D" id="GroundMat"]
albedo_color = Color(0.15, 0.15, 0.18, 1)

[sub_resource type="Gradient" id="RadialGradient"]
colors = PackedColorArray(1, 1, 1, 1, 1, 1, 1, 0)

[sub_resource type="GradientTexture2D" id="SoftDot"]
gradient = SubResource("RadialGradient")
fill = 1
fill_from = Vector2(0.5, 0.5)
fill_to = Vector2(0.5, 0)

[sub_resource type="StandardMaterial3D" id="AdditiveMat"]
transparency = 1
blend_mode = 1
shading_mode = 0
vertex_color_use_as_albedo = true
albedo_texture = SubResource("SoftDot")
billboard_mode = 1

[sub_resource type="QuadMesh" id="FireQuad"]
material = SubResource("AdditiveMat")
size = Vector2(0.4, 0.4)

[sub_resource type="Gradient" id="FireColors"]
offsets = PackedFloat32Array(0, 0.3, 0.7, 1)
colors = PackedColorArray(0.6, 0.5, 0.25, 1, 0.6, 0.25, 0.05, 1, 0.4, 0.06, 0.02, 0.6, 0.1, 0.02, 0.02, 0)

[sub_resource type="GradientTexture1D" id="FireRamp"]
gradient = SubResource("FireColors")

[sub_resource type="Curve" id="ShrinkCurve"]
_data = [Vector2(0, 1), 0.0, 0.0, 0, 0, Vector2(1, 0.2), 0.0, 0.0, 0, 0]
point_count = 2

[sub_resource type="CurveTexture" id="Shrink"]
curve = SubResource("ShrinkCurve")

[sub_resource type="ParticleProcessMaterial" id="FireProcess"]
emission_shape = 1
emission_sphere_radius = 0.25
direction = Vector3(0, 1, 0)
spread = 15.0
initial_velocity_min = 0.6
initial_velocity_max = 1.2
gravity = Vector3(0, 1.5, 0)
scale_curve = SubResource("Shrink")
color_ramp = SubResource("FireRamp")
turbulence_enabled = true
turbulence_noise_strength = 0.6

[sub_resource type="StandardMaterial3D" id="SmokeMat"]
transparency = 1
shading_mode = 0
vertex_color_use_as_albedo = true
albedo_texture = ExtResource("1_puff")
billboard_mode = 1
particles_anim_enabled = true
particles_anim_h_frames = 4
particles_anim_v_frames = 4

[sub_resource type="QuadMesh" id="SmokeQuad"]
material = SubResource("SmokeMat")
size = Vector2(1.2, 1.2)

[sub_resource type="ParticleProcessMaterial" id="SmokeProcess"]
emission_shape = 1
emission_sphere_radius = 0.2
direction = Vector3(0, 1, 0)
spread = 10.0
initial_velocity_min = 0.5
initial_velocity_max = 0.8
gravity = Vector3(0.2, 0.3, 0)
color = Color(0.55, 0.55, 0.6, 0.8)
anim_speed_min = 1.0
anim_speed_max = 1.0

[sub_resource type="StandardMaterial3D" id="TrailMat"]
shading_mode = 0
vertex_color_use_as_albedo = true
use_particle_trails = true

[sub_resource type="RibbonTrailMesh" id="SparkRibbon"]
material = SubResource("TrailMat")
size = 0.07
sections = 4

[sub_resource type="ParticleProcessMaterial" id="SparkProcess"]
direction = Vector3(0, 1, 0)
spread = 25.0
initial_velocity_min = 3.0
initial_velocity_max = 4.0
color = Color(2.5, 1.4, 0.4, 1)
collision_mode = 1
collision_bounce = 0.45
collision_friction = 0.1

[sub_resource type="ParticleProcessMaterial" id="RocketProcess"]
direction = Vector3(0, 1, 0)
spread = 12.0
initial_velocity_min = 6.0
initial_velocity_max = 7.0
gravity = Vector3(0, -5, 0)
color = Color(2, 1.6, 1, 1)
sub_emitter_mode = 2
sub_emitter_amount_at_end = 80

[sub_resource type="Gradient" id="BurstColors"]
colors = PackedColorArray(0.6, 1.8, 2.5, 1, 1.5, 0.3, 1.2, 0)

[sub_resource type="GradientTexture1D" id="BurstRamp"]
gradient = SubResource("BurstColors")

[sub_resource type="ParticleProcessMaterial" id="BurstProcess"]
spread = 180.0
initial_velocity_min = 2.0
initial_velocity_max = 2.5
gravity = Vector3(0, -1.5, 0)
damping_min = 0.5
damping_max = 0.5
color_ramp = SubResource("BurstRamp")
scale_curve = SubResource("Shrink")

[sub_resource type="QuadMesh" id="SmallQuad"]
material = SubResource("AdditiveMat")
size = Vector2(0.15, 0.15)

[sub_resource type="Gradient" id="VortexColors"]
colors = PackedColorArray(0.3, 0.6, 2, 1, 1.5, 0.5, 2, 1)

[sub_resource type="GradientTexture1D" id="VortexRamp"]
gradient = SubResource("VortexColors")

[sub_resource type="ParticleProcessMaterial" id="VortexProcess"]
emission_shape = 6
emission_ring_axis = Vector3(0, 0, 1)
emission_ring_height = 0.2
emission_ring_radius = 1.2
emission_ring_inner_radius = 1.0
emission_ring_cone_angle = 90.0
gravity = Vector3(0, 0, 0)
tangential_accel_min = 1.5
tangential_accel_max = 1.5
damping_min = 0.3
damping_max = 0.3
color_ramp = SubResource("VortexRamp")

[sub_resource type="ShaderMaterial" id="SpiralProcess"]
shader = ExtResource("2_spiral")

[sub_resource type="StandardMaterial3D" id="BallMat"]
shading_mode = 0
vertex_color_use_as_albedo = true

[sub_resource type="SphereMesh" id="Ball"]
material = SubResource("BallMat")
radius = 1.0
height = 2.0
radial_segments = 12
rings = 6

[sub_resource type="ShaderMaterial" id="TrailGlow"]
render_priority = 0
shader = ExtResource("3_trail")

[sub_resource type="StandardMaterial3D" id="HeadMat"]
shading_mode = 0
albedo_color = Color(1, 0.95, 0.7, 1)

[sub_resource type="SphereMesh" id="Head"]
material = SubResource("HeadMat")
radius = 0.08
height = 0.16

[node name="ParticlesDemo" type="Node3D"]

[node name="WorldEnvironment" type="WorldEnvironment" parent="."]
environment = SubResource("Env")

[node name="Camera3D" type="Camera3D" parent="."]
transform = Transform3D(1, 0, 0, 0, 0.999, 0.05, 0, -0.05, 0.999, 0, 2.2, 14)
fov = 30.0

[node name="Ground" type="MeshInstance3D" parent="."]
mesh = SubResource("Ground")
surface_material_override/0 = SubResource("GroundMat")

[node name="Fire" type="GPUParticles3D" parent="."]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, -6.5, 0.2, 0)
amount = 60
lifetime = 1.2
preprocess = 1.0
process_material = SubResource("FireProcess")
draw_pass_1 = SubResource("FireQuad")

[node name="Smoke" type="GPUParticles3D" parent="Fire"]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 0, 1, 0)
sorting_offset = -1.0
amount = 16
lifetime = 3.0
preprocess = 3.0
draw_order = 3
process_material = SubResource("SmokeProcess")
draw_pass_1 = SubResource("SmokeQuad")

[node name="Sparks" type="GPUParticles3D" parent="."]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, -3.9, 0.3, 0)
amount = 120
lifetime = 1.5
preprocess = 1.5
collision_base_size = 0.05
trail_enabled = true
trail_lifetime = 0.15
process_material = SubResource("SparkProcess")
draw_pass_1 = SubResource("SparkRibbon")

[node name="Floor" type="GPUParticlesCollisionBox3D" parent="."]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, -3.9, -0.5, 0)
size = Vector3(6, 1, 6)

[node name="Rockets" type="GPUParticles3D" parent="."]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, -1.3, 0, 0)
amount = 3
lifetime = 1.0
preprocess = 0.5
sub_emitter = NodePath("../Burst")
process_material = SubResource("RocketProcess")
draw_pass_1 = SubResource("SmallQuad")

[node name="Burst" type="GPUParticles3D" parent="."]
emitting = false
amount = 400
lifetime = 1.2
process_material = SubResource("BurstProcess")
draw_pass_1 = SubResource("SmallQuad")

[node name="Vortex" type="GPUParticles3D" parent="."]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 1.3, 1.2, 0)
amount = 400
lifetime = 2.5
preprocess = 2.5
process_material = SubResource("VortexProcess")
draw_pass_1 = SubResource("SmallQuad")

[node name="Attractor" type="GPUParticlesAttractorSphere3D" parent="Vortex"]
strength = 3.0
radius = 2.0
attenuation = 0.5

[node name="Spiral" type="GPUParticles3D" parent="."]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 3.9, 0.1, 0)
amount = 150
lifetime = 3.0
preprocess = 3.0
local_coords = true
process_material = SubResource("SpiralProcess")
draw_pass_1 = SubResource("Ball")

[node name="TrailCenter" type="Node3D" parent="."]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 6.5, 0, 0)

[node name="Orbiter" type="Node3D" parent="TrailCenter"]
script = ExtResource("4_orbit")

[node name="Head" type="MeshInstance3D" parent="TrailCenter/Orbiter"]
mesh = SubResource("Head")

[node name="Trail3D" type="Trail3D" parent="TrailCenter/Orbiter"]
lifetime = 0.8
width = 0.35
tiling_mode = 0
material_mode = 2
material = SubResource("TrailGlow")

[node name="Label0" type="Label3D" parent="."]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, -6.5, 0.12, 1.5)
pixel_size = 0.004
modulate = Color(0.8, 0.85, 1, 1)
text = "Fire + flipbook smoke"
font_size = 48

[node name="Label1" type="Label3D" parent="."]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, -3.9, 0.12, 1.5)
pixel_size = 0.004
modulate = Color(0.8, 0.85, 1, 1)
text = "Sparks: collision + trails"
font_size = 48

[node name="Label2" type="Label3D" parent="."]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, -1.3, 0.12, 1.5)
pixel_size = 0.004
modulate = Color(0.8, 0.85, 1, 1)
text = "Fireworks: sub-emitter"
font_size = 48

[node name="Label3" type="Label3D" parent="."]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 1.3, 0.12, 1.5)
pixel_size = 0.004
modulate = Color(0.8, 0.85, 1, 1)
text = "Attractor"
font_size = 48

[node name="Label4" type="Label3D" parent="."]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 3.9, 0.12, 1.5)
pixel_size = 0.004
modulate = Color(0.8, 0.85, 1, 1)
text = "Particle shader"
font_size = 48

[node name="Label5" type="Label3D" parent="."]
transform = Transform3D(1, 0, 0, 0, 1, 0, 0, 0, 1, 6.5, 0.12, 1.5)
pixel_size = 0.004
modulate = Color(0.8, 0.85, 1, 1)
text = "Trail3D (new in 4.8)"
font_size = 48
```


```console
$ (godot --headless --no-header --path shaders --import; true) >/dev/null 2>&1
$ godot --no-header --path shaders --resolution 960x400 --fixed-fps 30 res://particles/particles.tscn -- --shot=shots/particles.png --frames=45
saved shots/particles.png 960x400 (OK)
```

![Six particle effects in a row on a dark background: fire with gray flipbook smoke, orange sparks bouncing on the floor with short trails, white firework bursts, a disc of pink particles pulled toward an attractor, colored dots climbing a helix from a particle shader, and a glowing yellow-to-red Trail3D ribbon](images/08-particles-and-trails.png)

Notes on the scene:

- The fire and the smoke are two emitters: smoke is a child of the fire, slower, longer-lived, sorted by depth (`draw_order = 3`, `VIEW_DEPTH`) and alpha-blended. The fire is additive and needs no sorting. The fire's color ramp is darker than you might expect: many additive particles overlap, and with glow enabled bright ramps turn the fire white.
- The sparks bounce on a `GPUParticlesCollisionBox3D` whose top face is the floor (the box is centered half a meter below the ground). Sparks that fly beyond the box fall through the floor; make collision boxes generous.
- The rockets use `sub_emitter_mode = 2` (`AT_END`) with 80 particles per burst. The `Burst` node's `amount` (400) limits the total alive at once across all bursts.
- `preprocess` makes every effect look "established" in the first frame; `--fixed-fps 30` makes the simulation step deterministic for the capture.

### Other line-shaped effects

| Need | Tool |
|---|---|
| Trails on many particles (sparks, comets) | Particle trails: `trail_enabled` + `RibbonTrailMesh`/`TubeTrailMesh` |
| A trail behind one moving object | `Trail3D` (4.8+) |
| A beam between two points (laser, lightning) | A stretched `QuadMesh`/`CylinderMesh` with a scrolling shader, oriented with `look_at()`; or `ImmediateMesh` for jagged lightning regenerated every frame |
| A 2D line or trail | `Line2D` (with `width_curve`, `gradient`, texture modes), adding points each frame for trails ([guide 05](05-2d.md)) |
| A path-following tube or rope | `Path3D` + `CSGPolygon3D` in path mode, or `MeshInstance3D` with a generated mesh |

---

## 20. Compositor effects

The `Compositor` (added in Godot 4.3) lets you insert your own GPU work into Godot's 3D rendering pipeline, at fixed points, with direct access to the render buffers (color, depth, normal-roughness, motion vectors). It is the tool for effects that the full-screen quad cannot do: effects that must include transparent objects, that need intermediate textures, multiple passes, or compute shaders. It works with the Forward+ and Mobile renderers (it needs `RenderingDevice`), not with Compatibility.

The pieces:

- A **`Compositor`** resource, assigned to `WorldEnvironment.compositor` (for every camera) or `Camera3D.compositor` (for one camera; it wins over the environment's). It holds an array of effects, `compositor_effects`, run in order.
- A **`CompositorEffect`** resource with a script. `effect_callback_type` chooses **when** it runs: `PRE_OPAQUE`, `POST_OPAQUE`, `POST_SKY`, `PRE_TRANSPARENT` or `POST_TRANSPARENT`. Flags request extra buffers: `needs_motion_vectors`, `needs_normal_roughness`, `needs_separate_specular`; `access_resolved_color` and `access_resolved_depth` ask for MSAA-resolved buffers (**changed in 4.8**: the depth buffer is resolved after the transparent pass only when an effect sets `access_resolved_depth`, which saves work for everyone else).
- **`_render_callback(callback_type, render_data)`** is called on the **rendering thread** for every viewport that renders with the compositor. `render_data.get_render_scene_buffers()` returns a `RenderSceneBuffersRD` with the textures (`get_color_layer(view)`, `get_depth_layer(view)`, `get_texture(context, name)`, `get_internal_size()`), and `render_data.get_render_scene_data()` the camera matrices.
- A **compute shader** written in GLSL (Vulkan dialect), not in the Godot shading language. A `.glsl` file starting with `#[compute]` is imported as an `RDShaderFile` (a file can hold several stages: `#[vertex]`, `#[fragment]`, `#[compute]`), and `get_spirv()` returns the compiled SPIR-V.

This effect applies ordered (Bayer) dithering with 3 levels per channel to the right half of the screen, after transparent objects:

```glsl
// file: shaders/compositor/dither.glsl
#[compute]
#version 450

// One invocation per pixel, in 8x8 work groups.
layout(local_size_x = 8, local_size_y = 8, local_size_z = 1) in;

// The color buffer of the 3D scene: read and written in place.
layout(rgba16f, set = 0, binding = 0) uniform image2D color_image;

// Small, fast parameters. The size must be a multiple of 16 bytes.
layout(push_constant, std430) uniform Params {
	vec2 raster_size;
	float levels;
	float split;
} params;

// 4x4 Bayer matrix: thresholds that make ordered dithering patterns.
const float BAYER[16] = float[](
	0.0, 8.0, 2.0, 10.0,
	12.0, 4.0, 14.0, 6.0,
	3.0, 11.0, 1.0, 9.0,
	15.0, 7.0, 13.0, 5.0);

void main() {
	ivec2 pixel = ivec2(gl_GlobalInvocationID.xy);
	ivec2 size = ivec2(params.raster_size);
	// The last work groups stick out past the edge of the image.
	if (pixel.x >= size.x || pixel.y >= size.y) {
		return;
	}
	if (float(pixel.x) < params.split * params.raster_size.x) {
		return;
	}
	vec4 color = imageLoad(color_image, pixel);
	// The buffer is linear HDR (before tonemapping); dither in a gamma-like space.
	vec3 c = pow(clamp(color.rgb, 0.0, 1.0), vec3(1.0 / 2.2));
	float threshold = (BAYER[(pixel.y % 4) * 4 + (pixel.x % 4)] + 0.5) / 16.0 - 0.5;
	c = floor(c * (params.levels - 1.0) + 0.5 + threshold) / (params.levels - 1.0);
	color.rgb = pow(clamp(c, 0.0, 1.0), vec3(2.2));
	imageStore(color_image, pixel, color);
}
```


```gdscript
# file: shaders/compositor/dither_effect.gd
@tool
extends CompositorEffect
## A CompositorEffect that runs a compute shader on the color buffer after the
## transparent pass. Works in the editor too (@tool), on Forward+ and Mobile.

@export_range(2, 8) var levels: int = 3
@export_range(0.0, 1.0) var split: float = 0.5

var rd: RenderingDevice
var shader: RID
var pipeline: RID

func _init() -> void:
	effect_callback_type = EFFECT_CALLBACK_TYPE_POST_TRANSPARENT
	rd = RenderingServer.get_rendering_device()
	# GPU resources must be created on the rendering thread.
	RenderingServer.call_on_render_thread(_create_pipeline)

func _notification(what: int) -> void:
	if what == NOTIFICATION_PREDELETE and shader.is_valid():
		rd.free_rid(shader) # also frees the pipeline that depends on it

func _create_pipeline() -> void:
	var shader_file: RDShaderFile = load("res://compositor/dither.glsl")
	var spirv: RDShaderSPIRV = shader_file.get_spirv()
	if not spirv.compile_error_compute.is_empty():
		push_error(spirv.compile_error_compute)
		return
	shader = rd.shader_create_from_spirv(spirv)
	pipeline = rd.compute_pipeline_create(shader)

# Called by the renderer for every viewport that uses this compositor.
func _render_callback(callback_type: int, render_data: RenderData) -> void:
	if callback_type != EFFECT_CALLBACK_TYPE_POST_TRANSPARENT or not pipeline.is_valid():
		return
	var buffers := render_data.get_render_scene_buffers() as RenderSceneBuffersRD
	var size: Vector2i = buffers.get_internal_size()
	if size.x == 0 or size.y == 0:
		return
	var groups := Vector3i((size.x - 1) / 8 + 1, (size.y - 1) / 8 + 1, 1)
	var push := PackedFloat32Array([size.x, size.y, levels, split]).to_byte_array()

	for view in buffers.get_view_count(): # 2 views in VR, 1 otherwise
		var image: RID = buffers.get_color_layer(view)
		var uniform := RDUniform.new()
		uniform.uniform_type = RenderingDevice.UNIFORM_TYPE_IMAGE
		uniform.binding = 0
		uniform.add_id(image)
		# UniformSetCacheRD reuses uniform sets and frees them when the image goes away.
		var uniform_set := UniformSetCacheRD.get_cache(shader, 0, [uniform])

		var list := rd.compute_list_begin()
		rd.compute_list_bind_compute_pipeline(list, pipeline)
		rd.compute_list_bind_uniform_set(list, uniform_set, 0)
		rd.compute_list_set_push_constant(list, push, push.size())
		rd.compute_list_dispatch(list, groups.x, groups.y, groups.z)
		rd.compute_list_end()
```


Applied to the 3D cookbook scene by overriding the camera of the instanced scene (the `[node ... parent="." index="2"]` entry changes a node inside the instance):

```ini
; file: shaders/compositor/compositor.tscn
[gd_scene format=3]

[ext_resource type="PackedScene" path="res://cook3d/cook3d.tscn" id="1_scene"]
[ext_resource type="Script" path="res://compositor/dither_effect.gd" id="2_fx"]

[sub_resource type="CompositorEffect" id="Dither"]
resource_local_to_scene = false
resource_name = "Dither"
script = ExtResource("2_fx")
levels = 3
split = 0.5

[sub_resource type="Compositor" id="Compositor_1"]
compositor_effects = Array[CompositorEffect]([SubResource("Dither")])

[node name="CompositorDemo" instance=ExtResource("1_scene")]

[node name="Camera3D" parent="." index="2"]
compositor = SubResource("Compositor_1")
```


```console
$ (godot --headless --no-header --path shaders --import; true) >/dev/null 2>&1
$ godot --no-header --path shaders --resolution 960x540 res://compositor/compositor.tscn -- --shot=shots/compositor.png --frames=30
saved shots/compositor.png 960x540 (OK)
```

![The 3D cookbook scene, unchanged on the left; on the right the image is reduced to 3 levels per color channel with a fine checkerboard-like dither pattern, including the transparent hologram](images/08-compositor-dither.png)

Unlike the full-screen quad of [section 15](#15-post-processing), the effect also processes the transparent hologram, because it runs after the transparent pass.

What to know about compositor effects:

- **Threads.** `_render_callback` runs on the rendering thread. Create GPU resources there or with `RenderingServer.call_on_render_thread()`, use `RenderingServer.get_rendering_device()` (the main device, shared with the renderer) and never call scene-tree code from the callback. Exported properties read in the callback are fine for simple values.
- **Freeing.** RIDs you create belong to the main `RenderingDevice` and must be freed with `rd.free_rid()`; freeing the shader frees the pipeline made from it. A first version of this effect called `RenderingServer.free_rid()` on the shader, which is the wrong server: Godot reported *"1 RID of type "Shader" was leaked"* at exit.
- **Uniform sets.** `UniformSetCacheRD.get_cache(shader, set, uniforms)` returns a cached uniform set and frees it automatically when the textures it uses are freed (for example when the window is resized). Creating a new set every frame with `uniform_set_create()` leaks.
- **Work groups.** The shader declares 8×8 invocations per group; the dispatch covers the screen with `ceil(size / 8)` groups, so the shader must ignore pixels outside the image.
- **Format.** The color buffer is linear HDR (`rgba16f`) before tonemapping; the compute shader works on scene-referred values. To work after tonemapping, there is no callback; use a `CanvasLayer` effect instead.
- **Own buffers.** `RenderSceneBuffersRD.create_texture(context, name, format, usage, ...)` creates textures that live with the viewport (resized and freed with it), for multi-pass effects such as blur (render into a temporary texture, then back).
- **Editor.** With `@tool`, the effect also runs in the editor viewport. The `.tres` of the compositor saves the script reference and the exported properties.

---

## 21. Compute shaders with RenderingDevice

`RenderingDevice` is Godot's low-level GPU API, a thin layer over Vulkan, Direct3D 12 and Metal. Besides compositor effects, you can use it for general computation (GPGPU): simulations, procedural generation, image processing, pathfinding fields, anything that runs the same code over a large array. Available with the Forward+ and Mobile renderers.

There are two kinds of device:

| | `RenderingServer.get_rendering_device()` | `RenderingServer.create_local_rendering_device()` |
|---|---|---|
| What | The device the renderer uses | A separate device with its own command queue |
| Use for | Work that feeds rendering (textures used by materials via `Texture2DRD`, compositor effects) | Standalone computation whose results you read on the CPU |
| Submit | Automatically, with the frame; do not call `submit()`/`sync()` | `submit()` then `sync()` (waits for the GPU) |
| Free | RIDs with `free_rid()` | RIDs with `free_rid()`, then the device itself with `free()` |

A complete standalone example. It computes the length of the Collatz sequence (halve even numbers, map odd `n` to `3n + 1`, count steps until 1) for 100 000 numbers in parallel, one GPU thread per number:

```gdscript
# file: shaders/compute/collatz.gd
extends SceneTree
## A standalone compute shader on a local RenderingDevice: for every n in 1..N,
## count the steps of the Collatz sequence until it reaches 1.

const SOURCE := """
#version 450
layout(local_size_x = 64, local_size_y = 1, local_size_z = 1) in;

layout(set = 0, binding = 0, std430) restrict buffer Steps {
	uint data[];
} steps;

layout(push_constant, std430) uniform Params {
	uint count;
	uint pad0, pad1, pad2; // push constants are padded to 16 bytes
} params;

void main() {
	uint i = gl_GlobalInvocationID.x;
	if (i >= params.count) {
		return;
	}
	uint n = i + 1u;
	uint s = 0u;
	while (n != 1u) {
		n = (n % 2u == 0u) ? n / 2u : 3u * n + 1u;
		s++;
	}
	steps.data[i] = s;
}
"""

const COUNT := 100_000

func _initialize() -> void:
	var rd := RenderingServer.create_local_rendering_device()
	if rd == null:
		print("No RenderingDevice: run with a Forward+ or Mobile renderer, not --headless.")
		quit(1)
		return

	# Compile GLSL to SPIR-V at run time (a .glsl file imported as RDShaderFile also works).
	var source := RDShaderSource.new()
	source.source_compute = SOURCE
	var spirv := rd.shader_compile_spirv_from_source(source)
	if not spirv.compile_error_compute.is_empty():
		print(spirv.compile_error_compute)
		quit(1)
		return
	var shader := rd.shader_create_from_spirv(spirv)
	var pipeline := rd.compute_pipeline_create(shader)

	# A storage buffer of COUNT uints, filled with zeros.
	var bytes := PackedByteArray()
	bytes.resize(COUNT * 4)
	var buffer := rd.storage_buffer_create(bytes.size(), bytes)
	var uniform := RDUniform.new()
	uniform.uniform_type = RenderingDevice.UNIFORM_TYPE_STORAGE_BUFFER
	uniform.binding = 0
	uniform.add_id(buffer)
	var uniform_set := rd.uniform_set_create([uniform], shader, 0)

	var push := PackedInt32Array([COUNT, 0, 0, 0]).to_byte_array()
	var list := rd.compute_list_begin()
	rd.compute_list_bind_compute_pipeline(list, pipeline)
	rd.compute_list_bind_uniform_set(list, uniform_set, 0)
	rd.compute_list_set_push_constant(list, push, push.size())
	rd.compute_list_dispatch(list, ceili(COUNT / 64.0), 1, 1)
	rd.compute_list_end()

	rd.submit() # start the GPU work...
	rd.sync()   # ...and wait for it (only on local devices)

	var steps := rd.buffer_get_data(buffer).to_int32_array()
	print("steps for n = 1..10: ", steps.slice(0, 10))
	print("steps for n = 27: ", steps[26])
	var best := 0
	for i in COUNT:
		if steps[i] > steps[best]:
			best = i
	print("longest below %d: n = %d with %d steps" % [COUNT + 1, best + 1, steps[best]])

	# Local devices and their resources must be freed explicitly.
	rd.free_rid(uniform_set)
	rd.free_rid(buffer)
	rd.free_rid(pipeline)
	rd.free_rid(shader)
	rd.free()
	quit()
```


```console
$ godot --no-header --path shaders --script res://compute/collatz.gd
steps for n = 1..10: [0, 1, 7, 2, 5, 8, 16, 3, 19, 6]
steps for n = 27: 111
longest below 100001: n = 77031 with 350 steps
$ godot --headless --no-header --path shaders --script res://compute/collatz.gd; echo "exit code: $?"
No RenderingDevice: run with a Forward+ or Mobile renderer, not --headless.
exit code: 1
```

The results are right (27 is famous for its 111 steps, and 77031 has the longest sequence below 100 000). The second run shows the limit: `--headless` (and the Compatibility renderer, `--rendering-method gl_compatibility`) has no `RenderingDevice`, and `create_local_rendering_device()` returns `null`. On a build server, run compute code under a virtual display with a Vulkan driver (this guide uses `Xvfb` with the NVIDIA driver; Mesa's `lavapipe`, a Vulkan driver that runs on the CPU, is an option on machines without a GPU, not tested for this guide).

Step by step, the pattern of every compute job:

1. **Shader**: GLSL source → `shader_compile_spirv_from_source()` (or an imported `.glsl` file's `get_spirv()`) → check `compile_error_compute` → `shader_create_from_spirv()` → `compute_pipeline_create()`.
2. **Data**: `storage_buffer_create(size, bytes)` for arrays (read-write, any size), `uniform_buffer_create()` for small read-only structs, `texture_create()` for images; bound through `RDUniform`s grouped in a uniform set (`uniform_set_create(uniforms, shader, set_index)`) that matches `layout(set = S, binding = B)` in the shader. Push constants (`compute_list_set_push_constant`) carry up to 128 bytes per dispatch, in multiples of 16 bytes.
3. **Commands**: `compute_list_begin()`, bind pipeline and uniform sets, set push constants, `compute_list_dispatch(x, y, z)` with the number of **work groups** (`ceil(items / local_size)`), `compute_list_end()`. Several dispatches can go into one list; add `compute_list_add_barrier()` between dispatches that depend on each other.
4. **Run and read back**: `submit()`, `sync()`, `buffer_get_data()` (or `texture_get_data()`). Reading back stalls until the GPU is done, so in a game keep the device busy: submit in one frame and sync in a later one, or keep results on the GPU (`Texture2DRD` wraps an RD texture so a material can sample it without any copy).
5. **Free** everything you created, then the local device. Forgetting `rd.free()` on a local device is not only a leak: in 4.8.0 a script that quit without it aborted with a crash at exit in this guide's tests.

GLSL in `RenderingDevice` is Vulkan GLSL (`#version 450`), with `layout` qualifiers, `buffer` blocks, `imageLoad`/`imageStore`, atomics and shared memory (`shared` variables and `barrier()` inside a work group). None of the Godot shading language conveniences apply: no built-ins such as `TIME`, no hints, no preprocessor includes of `.gdshaderinc` files (`.glsl` files support `#include` of other `.glsl` files instead).

---

## 22. Shader compilation, caches and performance

### Why shaders stutter, and what Godot does about it

Turning shader code into something the GPU runs happens in two steps. First Godot translates your shader to GLSL and compiles it to **SPIR-V** (or the format of the driver), once per shader **variant**. Then the driver builds a **pipeline** for each combination of shader variant and fixed state (vertex format of the mesh, blend mode, cull mode, MSAA, render pass, shadow or depth-only pass, ...). Pipeline creation can take tens of milliseconds. If it happens in the middle of a frame, the frame is late: the classic **shader compilation stutter** the first time an effect appears.

Godot attacks this on several fronts:

| Mechanism | Since | What it does |
|---|---|---|
| **Shader cache** | 4.0 | Compiled shader code (SPIR-V or driver binaries) is stored in `user://shader_cache/` (`rendering/shader_compiler/shader_cache/*` settings), so the second launch does not compile again. `--clear-shader-cache` deletes it. |
| **Pipeline cache** | 4.0 | The driver's compiled pipelines are saved to `user://vulkan/pipelines.<renderer>.<gpu>.cache` (`rendering/rendering_device/pipeline_cache/enable`). |
| **Ubershaders** | 4.4 | Every shader also gets a general version that reads the variable state (which features, which lights) from data instead of compiling it in. When a specialized pipeline is missing, Godot draws with the ubershader immediately and compiles the specialized, faster pipeline in the background ("specialization"). |
| **Pipeline precompilation** | 4.4 | Pipelines are compiled when meshes and materials are **loaded** (or assigned), not when they are first drawn, so a loading screen absorbs the cost. |
| **Shader baker** | 4.5 | At export, compiles the project's shaders for the target platform and driver and ships them in the export (export preset option **Shader Baker → Enabled**, `shader_baker/enabled`), so the first launch on a player's machine does not compile them. Most useful for Direct3D 12 and Metal, where compiling is slow. |

The `Performance` singleton counts pipeline compilations by **source**. A small tool scene loads the 3D cookbook and prints the counters after 10 frames:

```gdscript
# file: shaders/tools/pipelines.gd
extends Node
## Prints how many pipelines Godot compiled, and why, after the scene has drawn a few frames.

func _ready() -> void:
	for i in 10:
		await get_tree().process_frame
	var sources := {
		"canvas (2D)": Performance.PIPELINE_COMPILATIONS_CANVAS,
		"mesh (when a mesh was loaded)": Performance.PIPELINE_COMPILATIONS_MESH,
		"surface (when a material was set on a mesh)": Performance.PIPELINE_COMPILATIONS_SURFACE,
		"draw (needed while drawing: stutter!)": Performance.PIPELINE_COMPILATIONS_DRAW,
		"specialization (optimized versions, in the background)": Performance.PIPELINE_COMPILATIONS_SPECIALIZATION,
	}
	for label: String in sources:
		print("%-55s %d" % [label, Performance.get_monitor(sources[label])])
	get_tree().quit()
```


```ini
; file: shaders/tools/pipelines.tscn
[gd_scene format=3]

[ext_resource type="PackedScene" path="res://cook3d/cook3d.tscn" id="1_scene"]
[ext_resource type="Script" path="res://tools/pipelines.gd" id="2_script"]

[node name="Pipelines" type="Node"]
script = ExtResource("2_script")

[node name="Cookbook3D" parent="." instance=ExtResource("1_scene")]
```


```console
$ godot --no-header --path shaders res://tools/pipelines.tscn
canvas (2D)                                             0
mesh (when a mesh was loaded)                           0
surface (when a material was set on a mesh)             14
draw (needed while drawing: stutter!)                   0
specialization (optimized versions, in the background)  14
```

The pipelines were compiled when materials were set on meshes ("surface"), and their optimized versions in the background ("specialization"). **Draw** compilations are the ones that cause stutter: pipelines nobody asked for before the frame needed them. Watch that counter (also in the editor's **Debugger → Monitors** tab) while playing your game; if it grows when an effect appears for the first time, show that effect (or load its material) during loading. Common culprits are materials created or changed at run time, particles that spawn new materials, and render modes switched by code.

The caches live in the project's user data folder:

```console
$ ls "$HOME/.local/share/godot/app_userdata/G08 Shaders" | grep -E 'shader_cache|vulkan'
shader_cache
vulkan
```

### Performance guidelines

- **Measure first.** Use the editor's **Debugger → Visual Profiler** (CPU and GPU time per render step), the monitors, and `--gpu-profile` on the command line. A GPU capture (RenderDoc) shows the cost of each draw call. Profiling is in [guide 14](14-export-debugging-performance-and-testing.md).
- **Fragment cost × pixels.** Full-screen effects and large transparent surfaces run their fragment shader for millions of pixels. Halve the cost by rendering expensive effects at lower resolution (`use_half_res_pass` in skies, a smaller `SubViewport`, `scaling_3d_scale`).
- **Fewer texture reads.** Each `texture()` call has latency. Pack several grayscale maps into the channels of one texture (as ORM: occlusion, roughness, metallic), reuse samples, avoid dependent reads in loops.
- **Branches on uniforms are cheap, branches on per-pixel data cost both sides.** For features that are rarely on, prefer `#define`/`#ifdef` variants or separate materials over `if (uniform_flag)` only when profiling shows the branch matters; every variant is another shader to compile.
- **Fewer unique shaders.** Each different shader is another pipeline set to compile and another state change per frame. Share shaders, vary uniforms; use instance uniforms instead of duplicated materials.
- **Do not write `ALPHA` unless you need transparency.** It moves the material to the sorted, overdraw-heavy transparent pipeline and disables some optimizations. Use `ALPHA_SCISSOR_THRESHOLD` (alpha testing) for foliage cutouts, or `ALPHA_HASH_SCALE` for dithered transparency.
- **`discard` disables early depth testing** in some cases on some GPUs; prefer alpha scissor for cutouts in the opaque pass, and keep `discard` for real holes.
- **Precision on mobile**: `mediump` for colors can help on mobile GPUs. Test on the target device.
- **Vertex animation is cheaper than skeletal or CPU animation** for large numbers of simple objects (grass, flags, crowds of fish); combine it with `MultiMeshInstance3D`.
- **Compatibility renderer**: many features in this guide (normal-roughness texture, volumetric fog and fog shaders, compositor effects, compute shaders, some particle features) are missing. Use `#if CURRENT_RENDERER == RENDERER_COMPATIBILITY` to provide fallbacks in shared shaders. The renderers are compared in [guide 07](07-3d-and-rendering.md).

---

## 23. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Testing shaders with `--headless` | No compile errors, black or missing output, `await RenderingServer.frame_post_draw` hangs forever | Shaders need a real renderer: run with a window (or a virtual display such as `Xvfb`) |
| Mixing `int` and `float` | *"Invalid arguments to operator '/': 'float, int'"*, *"Invalid assignment of 'int' to 'float'"* | Write float literals with a decimal point (`2.0`) and convert with `float(i)` |
| Using a built-in in a helper function | *"Unknown identifier in expression: 'INV_PROJECTION_MATRIX'"* | Pass the built-in as a parameter; built-ins exist only inside processor functions (except `TIME`) |
| Using a built-in in the wrong stage | *"Unknown identifier in expression: 'ALBEDO'"* in `vertex()` | Check the stage tables in [section 8](#8-shader-types-processor-functions-and-render-modes); pass data with varyings |
| Writing to an `in` built-in | *"Constants cannot be modified"* (for example `UV = ...` in a `canvas_item` `fragment()`) | Copy it into a local variable |
| `default:` or the last `case` without `break` | *"Expected at least one 'return' statement in a non-void function"* or odd errors after the `switch` | End every case with `break` or `return`; keep loops out of `case` bodies |
| A failed `#include` or an `#error` | Only *"Unknown character #35: '#'"* at run time | Open the shader in the editor's shader editor to see the real preprocessor message |
| Relative `#include` in a shader made with `Shader.new()` | The same `#35` error | New in 4.8: call `set_include_path()` before setting `code`, or use `res://` paths |
| Literal `true` in a vector constructor (4.8.0) | `vec4(true, ...)` compiles but the component is 0.0 | Use `1.0` or `float(true)` until the bug is fixed |
| Changing a parameter of a shared material | Every object with that material changes (all enemies flash) | Instance uniforms, `duplicate()`, or `resource_local_to_scene` |
| Color uniform without `source_color` | Colors look washed out or too dark in 3D | Add `source_color` to color uniforms and color textures |
| Overwriting `COLOR` with `texture(TEXTURE, UV)` in 2D | The node's `modulate` stops working | Multiply: `COLOR *= ...`, or start from `COLOR`, which already holds texture × modulate |
| Writing `ALPHA` "just in case" | Sorting problems, objects disappearing behind transparent ones, slower rendering | Write `ALPHA` only for real transparency; use `ALPHA_SCISSOR_THRESHOLD` for cutouts |
| Expecting transparent objects in the screen texture | Glass, water or a full-screen quad hides other transparent objects | The 3D screen copy happens before the transparent pass; lower the post quad's `render_priority`, or use a `CanvasLayer` or `CompositorEffect` |
| Raw depth used as distance | Effects that only work up close, inverted gradients | Reconstruct linear depth with `INV_PROJECTION_MATRIX`; remember reversed-Z (4.3+) and the Compatibility NDC difference |
| `hint_normal_roughness_texture` on Mobile or Compatibility | Black or garbage normals | Forward+ only; use `#if CURRENT_RENDERER` fallbacks |
| Vertex shader moves vertices far | Objects pop out of view at screen edges | Set `extra_cull_margin` or `custom_aabb` |
| GPU particles disappear when their emitter goes off screen | Particles vanish while still on screen | Fix `visibility_aabb` (**Generate Visibility AABB**) |
| Changing `amount` at run time | The particle system restarts with a visible pop | Use `amount_ratio` |
| GPU particles fall through the floor | Particles ignore physics bodies | Add `GPUParticlesCollision*` nodes and set `collision_mode` |
| Trail3D custom material ignored | The trail keeps the default look | Set `material_mode = MATERIAL_MODE_CUSTOM` **before** assigning `material` |
| Trail3D custom shader invisible | Nothing is drawn with `MESH_ALIGNMENT_BILLBOARD` | Add the billboard `vertex()` code that uses `CUSTOM0` ([section 19](#19-trail3d-and-line-effects)), or use `MESH_ALIGNMENT_LOCAL` |
| Visual shader group built with `add_node()` for its Group Input/Output (4.8.0) | `ERROR: Parameter "group" is null` when the code is generated | Set them with `group.set("nodes/0/node", ...)` and `group.set("nodes/1/node", ...)`, or load the group from a `.tres` |
| Custom visual shader node created in code | Generated code has an empty argument: `posterize(c, )` | Call `set_input_port_default_value()` for unconnected inputs |
| `RenderingServer.free_rid()` on a `RenderingDevice` RID | *"RID of type ... was leaked"* at exit | Free RD resources with `rd.free_rid()` on the device that created them |
| Local `RenderingDevice` not freed | Leaks, or an abort at exit | Free its RIDs, then call `rd.free()` |
| `create_local_rendering_device()` returns `null` | `Nil` errors in compute code | Needs Forward+ or Mobile; not available with `--headless` or Compatibility |
| `global_shader_parameter_get()` in a game | *"This function should never be used outside the editor"*, `null` | Keep your own copy of global values |
| Stutter the first time an effect appears | Frame spikes, `PIPELINE_COMPILATIONS_DRAW` grows | Load materials during loading screens, avoid creating materials at run time, enable the shader baker for exports |
| `TIME`-based animation after hours of play | Animations get choppy | Keep `rendering/limits/time/time_rollover_secs` (default 3600) and use periodic functions of `TIME` |

---

## 24. Cheat sheet

```glsl
shader_type spatial;                       // canvas_item | spatial | particles | sky | fog | texture_blit
render_mode unshaded, cull_disabled, blend_add;

#include "res://shaders/common.gdshaderinc"
#define USE_FOAM

uniform vec4 tint : source_color = vec4(1.0);
uniform float amount : hint_range(0.0, 1.0, 0.01) = 0.5;
uniform int mode : hint_enum("Off", "On") = 0;
uniform sampler2D albedo_tex : source_color, filter_linear_mipmap, repeat_enable;
uniform sampler2D noise_tex : hint_default_black;
uniform sampler2D screen_tex : hint_screen_texture, filter_linear_mipmap;
uniform sampler2D depth_tex : hint_depth_texture, filter_nearest;
uniform sampler2D nr_tex : hint_normal_roughness_texture;   // Forward+ only
uniform vec4 palette[4] : source_color;
group_uniforms Advanced;                    // inspector group ... group_uniforms;
global uniform float wind_strength;         // Project Settings > Shader Globals
instance uniform vec4 flash_color : source_color = vec4(1.0);

const float SCALE = 2.0;
varying vec3 world_pos;                     // vertex() -> fragment()/light(); `flat` for no interpolation
struct Hit { bool found; float dist; };

float luminance(vec3 c) { return dot(c, vec3(0.2126, 0.7152, 0.0722)); }

void vertex() {
	world_pos = (MODEL_MATRIX * vec4(VERTEX, 1.0)).xyz;
	// POSITION = vec4(VERTEX.xy, 1.0, 1.0);  // full-screen quad (reversed-Z)
}
void fragment() {
	float d = texture(depth_tex, SCREEN_UV).x;
	vec4 v = INV_PROJECTION_MATRIX * vec4(SCREEN_UV * 2.0 - 1.0, d, 1.0);
	float scene_depth = -v.z / v.w;          // vs. this fragment: -VERTEX.z
	float fresnel = pow(1.0 - clamp(dot(NORMAL, VIEW), 0.0, 1.0), 3.0);
	ALBEDO = texture(albedo_tex, UV).rgb * tint.rgb;
	EMISSION = vec3(fresnel);
}
void light() {
	DIFFUSE_LIGHT += ALBEDO * LIGHT_COLOR * ATTENUATION * max(dot(NORMAL, LIGHT), 0.0) / PI;
}
```

```gdscript
# Materials and parameters
var mat := ShaderMaterial.new()
mat.shader = load("res://fx/dissolve.gdshader")
mat.set_shader_parameter("progress", 0.5)          # null removes the value (shader default)
mat.get_shader_parameter("progress")
$Enemy.set_instance_shader_parameter("flash", 1.0) # instance uniform, per node
RenderingServer.global_shader_parameter_set("wind_strength", 2.0)
RenderingServer.global_shader_parameter_add("fog_amount", RenderingServer.GLOBAL_VAR_TYPE_FLOAT, 0.25)
create_tween().tween_method(func(v: float) -> void: $Enemy.set_instance_shader_parameter("flash", v), 1.0, 0.0, 0.2)
shader.get_shader_uniform_list(true)               # uniforms (+ groups) as property dictionaries
shader.set_include_path("res://fx/x.gdshader")     # 4.8: relative includes for code-made shaders
# Animation track path: "material:shader_parameter/progress"

# Visual shaders
var vs := VisualShader.new(); vs.set_mode(VisualShader.MODE_SPATIAL)
vs.add_node(VisualShader.TYPE_FRAGMENT, node, Vector2.ZERO, 2)   # ids from 2; 0 = Output
vs.connect_nodes(VisualShader.TYPE_FRAGMENT, 2, 0, 0, 0)         # from node, port -> to node, port
vs.get_code()
var group := VisualShaderGroup.new()                             # 4.8 node groups
group.insert_input_port(0, VisualShaderNode.PORT_TYPE_SCALAR, "x")
var use := VisualShaderNodeGroup.new(); use.group = group

# Particles
$Particles.restart(); $Particles.emitting = true; $Particles.amount_ratio = 0.5
$Particles.emit_particle(xform, velocity, color, custom, GPUParticles3D.EMIT_FLAG_POSITION)
cpu_particles.convert_from_particles($Particles)
$Trail3D.material_mode = LineBase3D.MATERIAL_MODE_CUSTOM; $Trail3D.material = mat  # in this order

# Compute
var rd := RenderingServer.create_local_rendering_device()          # null when headless/Compatibility
var spirv := rd.shader_compile_spirv_from_source(source)           # or load("x.glsl").get_spirv()
var sh := rd.shader_create_from_spirv(spirv); var pipe := rd.compute_pipeline_create(sh)
# storage_buffer_create -> RDUniform -> uniform_set_create -> compute_list_begin/bind/dispatch/end
rd.submit(); rd.sync(); rd.buffer_get_data(buf); rd.free_rid(sh); rd.free()
```

| Built-in | Where | Meaning |
|---|---|---|
| `UV`, `COLOR`, `VERTEX`, `NORMAL` | vertex, fragment | Texture coordinates, color, position, normal (space depends on stage) |
| `TIME` | everywhere | Seconds since start (wraps at `time_rollover_secs`) |
| `SCREEN_UV`, `FRAGCOORD` | fragment, light | Position on screen (0..1 / pixels) |
| `TEXTURE`, `TEXTURE_PIXEL_SIZE` | `canvas_item` | The node's texture and 1 / its size |
| `ALBEDO`, `ALPHA`, `EMISSION`, `ROUGHNESS`, `METALLIC` | spatial fragment | PBR outputs |
| `MODEL_MATRIX`, `VIEW_MATRIX`, `PROJECTION_MATRIX`, `INV_*` | spatial | Space conversions |
| `LIGHT`, `LIGHT_COLOR`, `ATTENUATION`, `DIFFUSE_LIGHT` | spatial light | Custom lighting |
| `EYEDIR`, `LIGHT0_DIRECTION`, `AT_CUBEMAP_PASS` | sky | Sky direction, sun, pass |
| `UVW`, `SDF`, `DENSITY` | fog | Fog volume position, distance, output |
| `TRANSFORM`, `VELOCITY`, `CUSTOM`, `ACTIVE` | particles | Particle state |

Command lines used in this guide:

```text
godot --headless --path P --import                           # import assets (SVG, .glsl) without opening the editor
godot --path P res://scene.tscn -- --shot=out.png --frames=N  # this guide's Capture autoload
godot --path P --script res://tools/check.gd -- res://a.gdshader   # compile-check shaders
godot --path P --rendering-method gl_compatibility ...       # test the Compatibility renderer
godot --path P --fixed-fps 30 ...                            # deterministic frame time
godot --clear-shader-cache | --gpu-profile | --gpu-validation | --generate-spirv-debug-info
```

---

## 25. Official references

- Shaders overview and tutorials: https://docs.godotengine.org/en/stable/tutorials/shaders/index.html
- Shading language reference: https://docs.godotengine.org/en/stable/tutorials/shaders/shader_reference/shading_language.html
- Shader preprocessor: https://docs.godotengine.org/en/stable/tutorials/shaders/shader_reference/shader_preprocessor.html
- Shader types: `canvas_item` https://docs.godotengine.org/en/stable/tutorials/shaders/shader_reference/canvas_item_shader.html ; `spatial` https://docs.godotengine.org/en/stable/tutorials/shaders/shader_reference/spatial_shader.html ; `particles` https://docs.godotengine.org/en/stable/tutorials/shaders/shader_reference/particle_shader.html ; `sky` https://docs.godotengine.org/en/stable/tutorials/shaders/shader_reference/sky_shader.html ; `fog` https://docs.godotengine.org/en/stable/tutorials/shaders/shader_reference/fog_shader.html ; `texture_blit` https://docs.godotengine.org/en/stable/tutorials/shaders/shader_reference/texture_blit_shader.html
- Screen-reading shaders: https://docs.godotengine.org/en/stable/tutorials/shaders/screen-reading_shaders.html
- Advanced post-processing (full-screen quad, depth): https://docs.godotengine.org/en/stable/tutorials/shaders/advanced_postprocessing.html
- Visual shaders: https://docs.godotengine.org/en/stable/tutorials/shaders/visual_shaders.html ; custom nodes: https://docs.godotengine.org/en/stable/tutorials/plugins/editor/visual_shader_plugins.html
- Particle systems (3D): https://docs.godotengine.org/en/stable/tutorials/3d/particles/index.html ; 2D: https://docs.godotengine.org/en/stable/tutorials/2d/particle_systems_2d.html
- Volumetric fog and fog volumes: https://docs.godotengine.org/en/stable/tutorials/3d/volumetric_fog.html
- The Compositor: https://docs.godotengine.org/en/stable/tutorials/rendering/compositor.html
- Compute shaders: https://docs.godotengine.org/en/stable/tutorials/shaders/compute_shaders.html
- Reducing stutter from shader compilation (ubershaders, precompilation, shader baker): https://docs.godotengine.org/en/stable/tutorials/performance/pipeline_compilations.html
- Class reference: `Shader`, `ShaderMaterial`, `ShaderInclude`, `VisualShader`, `VisualShaderGroup`, `GPUParticles3D`, `ParticleProcessMaterial`, `Trail3D`, `CompositorEffect`, `RenderingDevice`: https://docs.godotengine.org/en/stable/classes/index.html
- Godot 4.8 release notes: https://godotengine.org/releases/4.8/ ; migration guide: https://docs.godotengine.org/en/latest/tutorials/migrating/upgrading_to_godot_4.8.html
- Godot Shaders, a community library of shaders (check the license of each): https://godotshaders.com/
