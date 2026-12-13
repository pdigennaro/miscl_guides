# User interfaces and localization

Godot's user interface toolkit is the same one the Godot editor is built with: every dock, inspector and dialog of the editor is a `Control` node. That makes it a complete, battle-tested toolkit, but also a large one. This guide explains how it works from the inside out: how a `Control` computes its rectangle (anchors, offsets, size flags), how containers place their children, how input travels through the controls, how focus moves with keyboard and gamepad, and how themes give everything its look (style boxes, fonts, colors and, new in 4.8, sounds). Then it walks through the widgets (buttons, labels with the new automatic font size, `RichTextLabel`, text editors, ranges, trees, tabs, popups, menus, windows), tooltips and drag and drop, multiple resolutions and DPI, localization (`tr()`, CSV and gettext, plurals, pseudolocalization, right-to-left text) and accessibility with screen readers. It ends with a translated settings menu built as a `.tscn` file, tested headlessly and rendered.

Other guides cover the neighbours: the scene tree, signals and node life cycle in [guide 02](02-nodes-scenes-and-scene-tree.md); `InputEvent`, the input map and actions in [guide 11](11-input-navigation-and-ai.md); stretch modes for whole games and pixel art in [guide 05](05-2d.md); `Tween` and `AnimationPlayer` (used to animate menus) and audio buses in [guide 10](10-animation-and-audio.md); saving settings with `ConfigFile` in [guide 04](04-resources-data-and-saving.md); editor plugins and `@tool` UI in [guide 13](13-csharp-gdextension-and-editor-plugins.md). The Burraco case study ([../godot-guide-burraco.md](../godot-guide-burraco.md)) shows a real game UI in practice.

> **Every example was run.** Every file whose first line is a `# file:` or `; file:` marker was written to disk, and every `console` block shows the real command and its real output, produced with Godot `4.8.stable.official.6b1d9928d` on x86-64 Linux. Most examples run with `--headless`: there is no window and no pixels, but the layout engine, the text server (fonts are really shaped and measured), themes, focus, input dispatch and translations all run for real, so printed rectangles and sizes are exactly what you get on screen. The screenshots were rendered with the same projects under a virtual X server. In outputs, `<any>` marks text that changes between runs, and a line `...` stands for lines left out. Things that need a human, a phone or a screen reader are labeled as not run.

## Table of Contents

1. [How Godot UI works](#1-how-godot-ui-works)
2. [The Control rectangle: anchors, offsets and presets](#2-the-control-rectangle-anchors-offsets-and-presets)
3. [Minimum size, maximum size, grow direction and layout direction](#3-minimum-size-maximum-size-grow-direction-and-layout-direction)
4. [Size flags: fill, expand, shrink, stretch ratio and maximize](#4-size-flags-fill-expand-shrink-stretch-ratio-and-maximize)
5. [The containers](#5-the-containers)
6. [Writing a custom container](#6-writing-a-custom-container)
7. [GUI input: mouse filter, `_gui_input` and event propagation](#7-gui-input-mouse-filter-_gui_input-and-event-propagation)
8. [Focus and keyboard/gamepad navigation](#8-focus-and-keyboardgamepad-navigation)
9. [Themes](#9-themes)
10. [StyleBoxes](#10-styleboxes)
11. [Fonts](#11-fonts)
12. [Sound theme items (new in 4.8)](#12-sound-theme-items-new-in-48)
13. [Buttons](#13-buttons)
14. [Label and automatic font size](#14-label-and-automatic-font-size)
15. [RichTextLabel and BBCode](#15-richtextlabel-and-bbcode)
16. [Text input: LineEdit, TextEdit and CodeEdit](#16-text-input-lineedit-textedit-and-codeedit)
17. [Ranges: SpinBox, sliders and progress bars](#17-ranges-spinbox-sliders-and-progress-bars)
18. [Lists and trees: ItemList and Tree](#18-lists-and-trees-itemlist-and-tree)
19. [Tabs: TabBar and TabContainer](#19-tabs-tabbar-and-tabcontainer)
20. [Popups, menus and dialogs](#20-popups-menus-and-dialogs)
21. [Windows, sub-windows and DisplayServer](#21-windows-sub-windows-and-displayserver)
22. [Other widgets: ColorPicker, GraphEdit, VideoStreamPlayer](#22-other-widgets-colorpicker-graphedit-videostreamplayer)
23. [Tooltips and drag and drop](#23-tooltips-and-drag-and-drop)
24. [Multiple resolutions, DPI and safe areas](#24-multiple-resolutions-dpi-and-safe-areas)
25. [Localization basics: `tr()`, TranslationServer and CSV](#25-localization-basics-tr-translationserver-and-csv)
26. [gettext: PO files, POT generation, plurals and context](#26-gettext-po-files-pot-generation-plurals-and-context)
27. [Translating nodes, locales, pseudolocalization and formatting](#27-translating-nodes-locales-pseudolocalization-and-formatting)
28. [Right-to-left text, bidi and the TextServer](#28-right-to-left-text-bidi-and-the-textserver)
29. [Accessibility and screen readers](#29-accessibility-and-screen-readers)
30. [A complete example: a translated settings menu](#30-a-complete-example-a-translated-settings-menu)
31. [Legacy you will still see](#31-legacy-you-will-still-see)
32. [Common pitfalls](#32-common-pitfalls)
33. [Cheat sheet](#33-cheat-sheet)
34. [Official references](#34-official-references)

---

## 1. How Godot UI works

A **`Control`** is a `CanvasItem` (it draws in 2D, like `Node2D`) with three extra jobs:

1. **Layout.** A control has a rectangle: a `position` and a `size` in its parent's coordinates. The rectangle is computed from *anchors* and *offsets* (when the parent is a plain control) or decided by the parent (when the parent is a **container**). `Node2D` has no size at all; that is the main difference.
2. **GUI input.** Mouse and touch events are delivered to the control under the pointer, via `_gui_input()`, then bubble up to its parents. Keyboard and gamepad events go to the control that has **focus**.
3. **Theming.** A control does not hard-code its colors, fonts and borders. It looks them up by name in a **`Theme`**, walking up the tree, so one theme resource restyles a whole interface.

The pieces fit together like this:

```text
Viewport (the window or a SubViewport)
 └─ CanvasLayer (optional; layer 1 draws above the game, follow_viewport = false keeps UI fixed)
     └─ Control (anchored to the full screen)            ← theme set here applies to all below
         └─ MarginContainer                               ← containers own their children's rects
             └─ VBoxContainer
                 ├─ Label            (text; ignores the mouse by default)
                 ├─ Button           (focusable, emits "pressed")
                 └─ HBoxContainer
                     ├─ Label
                     └─ HSlider      (a Range: value, min_value, max_value, step)
```

Key facts that surprise people:

- **Controls draw in tree order** (children after parents, later siblings over earlier ones), exactly like `Node2D`. `z_index` exists on every `CanvasItem` but is rarely used for UI; to bring a control to the front, move it in the tree (`move_to_front()`), or put it in a higher `CanvasLayer`.
- **A `Control` inside a `Node2D`** has no parent rectangle; anchors are then relative to... nothing, so only offsets matter (anchors behave as 0). Put HUDs in a `CanvasLayer` with a full-rect root control instead of making them children of the player or camera.
- **The editor writes the result of layout to the `.tscn`.** Anchors and offsets are saved; positions and sizes of children of containers are recomputed every time the container sorts, so editing them by hand has no effect (the inspector greys them out).
- **Layout is lazy.** Changing a property queues a re-sort; the result is computed before the next frame is drawn. If you read `size` right after `add_child()`, you may see stale values. Wait one frame (`await get_tree().process_frame`) or listen to the `resized` / `sort_children` signals. All the examples below wait one frame before printing rectangles.

A first example prints the rectangles that the layout engine computes. No window is needed: `--headless` runs the full layout.

```ini
; file: layout/project.godot
config_version=5

[application]
config/name="G09 Layout"

[display]

window/stretch/mode="canvas_items"
```

```gdscript
# file: layout/first.gd
extends SceneTree

func _init() -> void:
	var ui := Control.new()
	ui.set_anchors_preset(Control.PRESET_FULL_RECT)   # follow the window size
	root.add_child(ui)

	var box := VBoxContainer.new()
	box.position = Vector2(20, 20)
	ui.add_child(box)
	for text: String in ["Play", "Options", "Quit"]:
		var b := Button.new()
		b.text = text
		box.add_child(b)

	print("before the first frame: box size = ", box.size)
	await process_frame
	print("window size: ", root.size, "  visible (design) size: ", root.get_visible_rect().size)
	print("ui rect:  ", ui.get_rect())
	print("box rect: ", box.get_rect())
	for b: Button in box.get_children():
		print("  %-8s rect %s  min %s" % [b.text, b.get_rect(), b.get_combined_minimum_size()])
	quit()
```

```console
$ godot --headless --no-header --path layout --script first.gd
before the first frame: box size = (0.0, 0.0)
window size: (64, 64)  visible (design) size: (1152.0, 648.0)
ui rect:  [P: (0.0, 0.0), S: (1152.0, 648.0)]
box rect: [P: (20.0, 20.0), S: (70.0, 101.0)]
  Play     rect [P: (0.0, 0.0), S: (70.0, 31.0)]  min (41.0, 31.0)
  Options  rect [P: (0.0, 35.0), S: (70.0, 31.0)]  min (70.0, 31.0)
  Quit     rect [P: (0.0, 70.0), S: (70.0, 31.0)]  min (42.0, 31.0)
```

Two things to learn here. First, the headless display server pretends the window is 64×64 pixels. The project sets `display/window/stretch/mode="canvas_items"`, so the UI is laid out in the *design size* from the project settings (`display/window/size/viewport_width` × `viewport_height`, 1152×648 by default) and scaled to whatever the window is; the full-rect control therefore measures 1152×648, headless or not. Section 24 explains stretch modes. Second, before the first frame nothing has been sorted. After it, the `VBoxContainer` has made itself exactly as big as its children need (its *minimum size*), stacked the buttons with a 4-pixel `separation` (a theme constant) and stretched them all to the widest one. The button height comes from the default font size (16) plus the margins of the button's `StyleBox`. Every number here comes from the default theme; section 9 shows how to change them.

## 2. The Control rectangle: anchors, offsets and presets

When a control's parent is **not** a container, its rectangle is defined by four **anchors** and four **offsets**, one pair per edge:

- an **anchor** is a fraction of the parent's size (0.0 = parent's left or top edge, 1.0 = right or bottom edge);
- an **offset** is a distance in pixels from that anchor point.

```text
left   = parent_width  * anchor_left   + offset_left
top    = parent_height * anchor_top    + offset_top
right  = parent_width  * anchor_right  + offset_right
bottom = parent_height * anchor_bottom + offset_bottom
```

`position` and `size` are derived from these four edges (`position = (left, top)`, `size = (right - left, bottom - top)`). Setting `position` or `size` in code just rewrites the offsets and keeps the anchors.

With all anchors at 0 (the default), offsets are plain coordinates from the parent's top-left corner, which is why a freshly added control behaves like a `Node2D` with a size. With `anchor_left = 0` and `anchor_right = 1`, the left edge stays a fixed distance from the parent's left and the right edge a fixed distance from the parent's right: the control **stretches** when the parent is resized. With both anchors of an axis at 0.5, the control stays **centered**.

**Layout presets** are named combinations of anchors (and, optionally, offsets). They are what the editor's *Anchor preset* toolbar button (the green cross icon in the 2D toolbar when a control is selected, also in the inspector's *Layout* section) applies:

| Preset | anchors (L, T, R, B) | Use |
|---|---|---|
| `PRESET_TOP_LEFT` | 0, 0, 0, 0 | default; fixed position |
| `PRESET_TOP_RIGHT` | 1, 0, 1, 0 | corner widgets (minimap, close button) |
| `PRESET_BOTTOM_LEFT` / `PRESET_BOTTOM_RIGHT` | 0,1,0,1 / 1,1,1,1 | corner widgets |
| `PRESET_CENTER_LEFT`, `_CENTER_TOP`, `_CENTER_RIGHT`, `_CENTER_BOTTOM` | 0.5 on one axis | side-centered panels |
| `PRESET_CENTER` | 0.5, 0.5, 0.5, 0.5 | dialogs, pause menus |
| `PRESET_LEFT_WIDE`, `_TOP_WIDE`, `_RIGHT_WIDE`, `_BOTTOM_WIDE` | one full side | toolbars, side bars, status bars |
| `PRESET_VCENTER_WIDE`, `PRESET_HCENTER_WIDE` | full width (or height) through the middle | banners |
| `PRESET_FULL_RECT` | 0, 0, 1, 1 | the root control of every screen |

There are three methods, and the difference matters:

- `set_anchors_preset(preset, keep_offsets = false)` changes **only the anchors**. With `keep_offsets = false` the offsets are recomputed so the control **does not move right now**; it will only behave differently when the parent is resized.
- `set_offsets_preset(preset, resize_mode, margin)` changes **only the offsets**, placing the control as the preset would (with a `margin` in pixels).
- `set_anchors_and_offsets_preset(preset, resize_mode, margin)` does both. This is what the editor does, and usually what you want in code. `resize_mode` is a `LayoutPresetMode`: `PRESET_MODE_MINSIZE` (shrink to the minimum size), `PRESET_MODE_KEEP_WIDTH`, `PRESET_MODE_KEEP_HEIGHT` or `PRESET_MODE_KEEP_SIZE`.

The next example builds a 400×200 parent, places children with different presets, then resizes the parent to 600×300 and prints everything again. Watch which edges move.

```gdscript
# file: layout/anchors.gd
extends SceneTree

var parent: Control

func add(label: String, preset: int, mode: int = Control.PRESET_MODE_KEEP_SIZE) -> Control:
	var c := ColorRect.new()          # a Control that just draws a color
	c.name = label
	c.size = Vector2(80, 40)          # size before applying the preset
	parent.add_child(c)
	c.set_anchors_and_offsets_preset(preset, mode, 10)   # 10 px margin
	return c

func dump(title: String) -> void:
	await process_frame
	print(title, " (parent size ", parent.size, ")")
	for c: Control in parent.get_children():
		print("  %-10s anchors L%.1f T%.1f R%.1f B%.1f  offsets %4d %4d %4d %4d  -> rect %s" % [
			c.name, c.anchor_left, c.anchor_top, c.anchor_right, c.anchor_bottom,
			c.offset_left, c.offset_top, c.offset_right, c.offset_bottom, c.get_rect()])

func _init() -> void:
	parent = Control.new()
	parent.size = Vector2(400, 200)
	root.add_child(parent)

	add("TopLeft", Control.PRESET_TOP_LEFT)
	add("TopRight", Control.PRESET_TOP_RIGHT)
	add("Center", Control.PRESET_CENTER)
	add("BottomWide", Control.PRESET_BOTTOM_WIDE)
	add("FullRect", Control.PRESET_FULL_RECT, Control.PRESET_MODE_MINSIZE)

	await dump("400x200")
	parent.size = Vector2(600, 300)
	await dump("600x300")

	# The difference between the three preset methods.
	var c := ColorRect.new()
	c.position = Vector2(50, 50)
	c.size = Vector2(80, 40)
	parent.add_child(c)
	c.set_anchors_preset(Control.PRESET_BOTTOM_RIGHT)
	print("set_anchors_preset only:   rect ", c.get_rect(), " offsets ", Vector4(c.offset_left, c.offset_top, c.offset_right, c.offset_bottom))
	c.set_offsets_preset(Control.PRESET_BOTTOM_RIGHT, Control.PRESET_MODE_KEEP_SIZE, 10)
	print("then set_offsets_preset:   rect ", c.get_rect(), " offsets ", Vector4(c.offset_left, c.offset_top, c.offset_right, c.offset_bottom))
	quit()
```

```console
$ godot --headless --no-header --path layout --script anchors.gd
400x200 (parent size (400.0, 200.0))
  TopLeft    anchors L0.0 T0.0 R0.0 B0.0  offsets   10   10   90   50  -> rect [P: (10.0, 10.0), S: (80.0, 40.0)]
  TopRight   anchors L1.0 T0.0 R1.0 B0.0  offsets  -90   10  -10   50  -> rect [P: (310.0, 10.0), S: (80.0, 40.0)]
  Center     anchors L0.5 T0.5 R0.5 B0.5  offsets  -40  -20   40   20  -> rect [P: (160.0, 80.0), S: (80.0, 40.0)]
  BottomWide anchors L0.0 T1.0 R1.0 B1.0  offsets   10  -50  -10  -10  -> rect [P: (10.0, 150.0), S: (380.0, 40.0)]
  FullRect   anchors L0.0 T0.0 R1.0 B1.0  offsets   10   10  -10  -10  -> rect [P: (10.0, 10.0), S: (380.0, 180.0)]
600x300 (parent size (600.0, 300.0))
  TopLeft    anchors L0.0 T0.0 R0.0 B0.0  offsets   10   10   90   50  -> rect [P: (10.0, 10.0), S: (80.0, 40.0)]
  TopRight   anchors L1.0 T0.0 R1.0 B0.0  offsets  -90   10  -10   50  -> rect [P: (510.0, 10.0), S: (80.0, 40.0)]
  Center     anchors L0.5 T0.5 R0.5 B0.5  offsets  -40  -20   40   20  -> rect [P: (260.0, 130.0), S: (80.0, 40.0)]
  BottomWide anchors L0.0 T1.0 R1.0 B1.0  offsets   10  -50  -10  -10  -> rect [P: (10.0, 250.0), S: (580.0, 40.0)]
  FullRect   anchors L0.0 T0.0 R1.0 B1.0  offsets   10   10  -10  -10  -> rect [P: (10.0, 10.0), S: (580.0, 280.0)]
set_anchors_preset only:   rect [P: (50.0, 50.0), S: (80.0, 40.0)] offsets (-550.0, -250.0, -470.0, -210.0)
then set_offsets_preset:   rect [P: (510.0, 250.0), S: (80.0, 40.0)] offsets (-90.0, -50.0, -10.0, -10.0)
```

Read the output edge by edge. `TopRight` has both horizontal anchors at 1.0 and negative offsets (-90 and -10): "start 90 px left of the parent's right edge, end 10 px left of it". When the parent grows to 600, it moves right with the edge. `Center` keeps its offsets of ±40/±20 around the middle point. `BottomWide` stretches: its width grows from 380 to 580. `FullRect` keeps a 10-pixel margin on every side. The last two lines show that `set_anchors_preset()` alone changes the anchors but compensates in the offsets, so the control stays at (50, 50) until the parent is resized; `set_offsets_preset()` then moves it into the corner.

> **Anchors in containers.** Inside a container the anchors and offsets are ignored and overwritten: the container calls `fit_child_in_rect()` on each child. The editor hides the anchor presets and shows *Container Sizing* (size flags) instead. A full-rect root control or a `MarginContainer` is the usual bridge from "anchored" to "contained".

### Pivot, rotation, scale and the offset transform

`rotation`, `scale` and `pivot_offset` (or `pivot_offset_ratio`, where `(0.5, 0.5)` means "the center, whatever the size") transform how a control is **drawn and hit-tested**, but not its layout rectangle: containers ignore them, and a scaled button inside a `VBoxContainer` overlaps its siblings. Containers also overwrite `position` and `size` at every sort, so tweening `position` of a child of a container fights the container.

For animation inside containers, Godot has the **offset transform**: `offset_transform_enabled`, `offset_transform_position` (pixels) or `offset_transform_position_ratio` (fraction of the size), `offset_transform_rotation`, `offset_transform_scale`, around `offset_transform_pivot` / `offset_transform_pivot_ratio` (default: the center). It is applied on top of the rectangle the container computed. With `offset_transform_visual_only = true` (the default) it moves only the drawing, not the clickable area, which is what you want for "button pops when hovered" effects.

```gdscript
# file: layout/offset_transform.gd
extends SceneTree

func _init() -> void:
	var box := VBoxContainer.new()
	root.add_child(box)
	var a := Button.new(); a.text = "First"; box.add_child(a)
	var b := Button.new(); b.text = "Second"; box.add_child(b)
	await process_frame
	print("b rect before: ", b.get_rect())

	b.position = Vector2(100, 100)        # a container child: this is overwritten
	box.queue_sort()                      # ask the container to re-sort
	await process_frame
	print("after setting position + re-sort: ", b.get_rect())

	b.offset_transform_enabled = true
	b.offset_transform_position = Vector2(30, 0)
	b.offset_transform_scale = Vector2(1.2, 1.2)
	box.queue_sort()
	await process_frame
	print("with offset transform, layout rect: ", b.get_rect())
	print("visual only: global transform ", b.get_global_transform().origin.round(), " scale ", b.get_global_transform().get_scale())
	b.offset_transform_visual_only = false
	await process_frame
	print("not visual only: global transform ", b.get_global_transform().origin.round(), " scale ", b.get_global_transform().get_scale())
	quit()
```

```console
$ godot --headless --no-header --path layout --script offset_transform.gd
b rect before: [P: (0.0, 35.0), S: (64.0, 31.0)]
after setting position + re-sort: [P: (0.0, 35.0), S: (64.0, 31.0)]
with offset transform, layout rect: [P: (0.0, 35.0), S: (64.0, 31.0)]
visual only: global transform (0.0, 35.0) scale (1.0, 1.0)
not visual only: global transform (24.0, 32.0) scale (1.2, 1.2)
```

The layout rectangle never changes: the container wins over `position`. With `offset_transform_visual_only = true`, the offset transform is applied only to the rendering transform: the button is drawn 30 px to the right and 20% larger around its center, but `get_global_transform()` (and so mouse hit-testing) still sees the original place. With `visual_only = false` it becomes part of the control's real transform: the origin moves by the 30 px plus the scaling around the center (64×31 scaled by 1.2 shifts the top-left corner by about (-6, -3)). Tween `offset_transform_*` properties, not `position`, to animate controls that live in containers.

## 3. Minimum size, maximum size, grow direction and layout direction

### Minimum size

Every control has a **minimum size**: the smallest rectangle it needs to be usable. It is the larger of two things:

- `get_minimum_size()`: what the control itself needs (a `Button` needs its text plus its stylebox margins, a `Label` its text, a `Container` what its children need). You can provide it in your own controls by overriding `_get_minimum_size()`, and you must call `update_minimum_size()` when it changes.
- `custom_minimum_size`: a minimum you set (in the inspector under *Layout*).

`get_combined_minimum_size()` returns the combination. **A control is never smaller than its combined minimum size**: setting `size` smaller is silently clamped. This is the most common "why won't my control shrink?" answer.

### Maximum size

`custom_maximum_size` (default `(-1, -1)`, meaning "no maximum") caps how big a container may make the control. `get_combined_maximum_size()` returns the combined value. Two related flags:

- `propagate_maximum_size` (default `false` on controls, `true` on containers, `false` on `ScrollContainer`): whether the maximum sizes of the children limit the control's own maximum. A `VBoxContainer` of children that all have a maximum height has a maximum height too.
- The new `SIZE_MAXIMIZE` size flag (section 4) uses the maximum size as a *target*.

### Grow direction

When the minimum size becomes bigger than the rectangle given by anchors and offsets (for example the text of a centered label gets longer), the control must grow. `grow_horizontal` and `grow_vertical` decide **which way**:

- `GROW_DIRECTION_END` (default): grow to the right / down; the left/top edge stays put.
- `GROW_DIRECTION_BEGIN`: grow to the left / up. Use it for controls anchored to the right or bottom.
- `GROW_DIRECTION_BOTH`: grow equally on both sides. Use it for centered controls.

The presets set grow directions too (`PRESET_CENTER` sets both to `BOTH`; `PRESET_TOP_RIGHT` sets horizontal to `BEGIN`).

```gdscript
# file: layout/grow.gd
extends SceneTree

func make(grow: int, name: String) -> Label:
	var l := Label.new()
	l.name = name
	l.text = "OK"
	root.add_child(l)
	l.position = Vector2(300, 0)
	l.size = Vector2(0, 0)                  # clamped to the minimum size
	l.grow_horizontal = grow
	return l

func _init() -> void:
	var labels: Array[Label] = [
		make(Control.GROW_DIRECTION_END, "End"),
		make(Control.GROW_DIRECTION_BEGIN, "Begin"),
		make(Control.GROW_DIRECTION_BOTH, "Both"),
	]
	await process_frame
	for l in labels:
		print("%-6s '%s' x=%d..%d" % [l.name, l.text, l.position.x, l.position.x + l.size.x])
	for l in labels:
		l.text = "A much longer text"
	await process_frame
	for l in labels:
		print("%-6s '%s' x=%d..%d" % [l.name, l.text, l.position.x, l.position.x + l.size.x])

	var b := Button.new()
	b.text = "Tiny"
	root.add_child(b)
	b.size = Vector2(5, 5)
	await process_frame
	print("button asked for 5x5, got ", b.size, "; minimum is ", b.get_combined_minimum_size())
	b.custom_minimum_size = Vector2(120, 0)
	await process_frame
	print("with custom_minimum_size 120x0: ", b.size)
	quit()
```

```console
$ godot --headless --no-header --path layout --script grow.gd
End    'OK' x=300..323
Begin  'OK' x=300..323
Both   'OK' x=300..323
End    'A much longer text' x=300..447
Begin  'A much longer text' x=176..323
Both   'A much longer text' x=238..385
button asked for 5x5, got (41.0, 31.0); minimum is (41.0, 31.0)
with custom_minimum_size 120x0: (120.0, 31.0)
```

### Layout direction (right-to-left)

`layout_direction` mirrors layouts for right-to-left languages (Arabic, Hebrew, Persian). Values: `LAYOUT_DIRECTION_INHERITED` (default: same as the parent), `LAYOUT_DIRECTION_APPLICATION_LOCALE` (RTL if the current **translation locale** is RTL), `LAYOUT_DIRECTION_SYSTEM_LOCALE` (RTL if the OS locale is), `LAYOUT_DIRECTION_LTR`, `LAYOUT_DIRECTION_RTL`. The root of the tree defaults to the application locale, so a game translated to Arabic mirrors automatically. In RTL, horizontal anchors and offsets are mirrored, `HBoxContainer` places its first child on the right, and text alignment `HORIZONTAL_ALIGNMENT_LEFT` means "start" (right). `is_layout_rtl()` tells you the effective direction. Section 28 shows it in action together with bidirectional text.

### Clipping

`clip_contents = true` clips the drawing of the control's children (and itself) to its rectangle. `ScrollContainer`, `TextEdit` and `RichTextLabel` clip by default. Clipping is per `CanvasItem`; it does not stop children from receiving mouse events outside the visible area, which is why `ScrollContainer` also limits input itself.

## 4. Size flags: fill, expand, shrink, stretch ratio and maximize

Inside a container, a child's rectangle is chosen by the container. The child influences that choice with two **size flags** fields, `size_flags_horizontal` and `size_flags_vertical` (inspector: *Layout ▸ Container Sizing*). They are bit flags:

| Flag | Value | Meaning |
|---|---|---|
| `SIZE_SHRINK_BEGIN` | 0 | No fill: use the minimum size, placed at the start (left/top). |
| `SIZE_FILL` | 1 | Fill the whole space the container gives to this child (default). |
| `SIZE_EXPAND` | 2 | Ask for a share of the **extra space**. Combine with `FILL` to actually use it. |
| `SIZE_EXPAND_FILL` | 3 | `EXPAND` + `FILL`: the common "take all the room" setting. |
| `SIZE_SHRINK_CENTER` | 4 | No fill, minimum size, centered in the space it gets. |
| `SIZE_SHRINK_END` | 8 | No fill, minimum size, at the end (right/bottom). |
| `SIZE_MAXIMIZE` | 16 | **New in 4.8.** Use `custom_maximum_size` as the size to aim for (see below). |

Two ideas are mixed here and it is worth separating them:

- **Expand** is about the **main axis** of a box (horizontal for `HBoxContainer`): how the leftover space is shared. Children with `EXPAND` share it in proportion to `size_flags_stretch_ratio` (default 1.0). A child is never made smaller than its minimum size and never bigger than its maximum size; the share it cannot use is redistributed to the others.
- **Fill / shrink** is about what a child does **inside the space it got**: fill it, or keep its minimum size and sit at the beginning, center or end. On the cross axis of a box (vertical in an `HBoxContainer`), there is no sharing: the child gets the full height, and fill/shrink decides whether it uses it.

**`SIZE_MAXIMIZE` (new in 4.8)** reads the 4.8 source (`scene/gui/container.cpp`, `box_container.cpp`) as follows:

1. When the parent container computes **its own minimum size**, a child with `MAXIMIZE` counts with its `custom_maximum_size` instead of its minimum size. The container therefore asks *its* parent for enough room to show the child at its maximum size.
2. In a `BoxContainer`, a child with `EXPAND` + `MAXIMIZE` gets a much larger effective stretch ratio, so the extra space goes to it first, until it reaches its maximum size; only the rest is shared with other expanding siblings.

It does nothing without a `custom_maximum_size` on that axis. Typical use: a text field or panel that should be "as wide as possible, but at most 400 px", and should make the surrounding window or popup wide enough for that.

```gdscript
# file: layout/size_flags.gd
extends SceneTree

func child(n: String, flags: int, min_w: float = 0.0, max_w: float = -1.0, ratio: float = 1.0) -> Control:
	var c := Control.new()
	c.name = n
	c.size_flags_horizontal = flags
	c.size_flags_vertical = flags
	c.custom_minimum_size = Vector2(min_w, 20)
	c.custom_maximum_size = Vector2(max_w, -1)
	c.size_flags_stretch_ratio = ratio
	return c

func run(title: String, kids: Array[Control]) -> void:
	var box := HBoxContainer.new()
	box.add_theme_constant_override("separation", 0)   # keep the numbers simple
	root.add_child(box)
	box.size = Vector2(600, 60)
	for k in kids:
		box.add_child(k)
	await process_frame
	var s := "%-34s" % title
	for k: Control in box.get_children():
		s += " %s[x=%d w=%d h=%d]" % [k.name, k.position.x, k.size.x, k.size.y]
	print(s, "  box min w=", box.get_combined_minimum_size().x)
	box.free()

func _init() -> void:
	var F := Control.SIZE_FILL
	var E := Control.SIZE_EXPAND
	var EF := Control.SIZE_EXPAND_FILL
	var C := Control.SIZE_SHRINK_CENTER
	var M := Control.SIZE_MAXIMIZE
	await run("fill, fill (min 100 each)", [child("A", F, 100), child("B", F, 100)])
	await run("expand_fill, fill", [child("A", EF, 100), child("B", F, 100)])
	await run("expand_fill, expand_fill", [child("A", EF, 100), child("B", EF, 100)])
	await run("ratios 1 : 2", [child("A", EF, 0, -1, 1), child("B", EF, 0, -1, 2)])
	await run("expand only (no fill) + center", [child("A", E | C, 100), child("B", EF, 100)])
	await run("expand_fill max 150, expand_fill", [child("A", EF, 0, 150), child("B", EF)])
	await run("expand_fill max 500, expand_fill", [child("A", EF, 0, 500), child("B", EF)])
	await run("+MAXIMIZE max 500, expand_fill", [child("A", EF | M, 0, 500), child("B", EF)])
	await run("fill+MAXIMIZE max 250, fill", [child("A", F | M, 0, 250), child("B", F, 50)])
	quit()
```

```console
$ godot --headless --no-header --path layout --script size_flags.gd
fill, fill (min 100 each)          A[x=0 w=100 h=60] B[x=100 w=100 h=60]  box min w=200.0
expand_fill, fill                  A[x=0 w=500 h=60] B[x=500 w=100 h=60]  box min w=200.0
expand_fill, expand_fill           A[x=0 w=300 h=60] B[x=300 w=300 h=60]  box min w=200.0
ratios 1 : 2                       A[x=0 w=200 h=60] B[x=200 w=400 h=60]  box min w=0.0
expand only (no fill) + center     A[x=100 w=100 h=20] B[x=300 w=300 h=60]  box min w=200.0
expand_fill max 150, expand_fill   A[x=0 w=150 h=60] B[x=150 w=450 h=60]  box min w=0.0
expand_fill max 500, expand_fill   A[x=0 w=300 h=60] B[x=300 w=300 h=60]  box min w=0.0
+MAXIMIZE max 500, expand_fill     A[x=0 w=500 h=60] B[x=500 w=100 h=60]  box min w=500.0
fill+MAXIMIZE max 250, fill        A[x=0 w=0 h=60] B[x=0 w=50 h=60]  box min w=300.0
```

What to notice:

- Without `EXPAND`, children get exactly their minimum width, and the rest of the box is empty.
- `EXPAND` + `SHRINK_CENTER` (row 5): A receives half of the space (300 px) but keeps its minimum width and centers itself inside it, at x = 100.
- Rows 6 and 7: a maximum size caps the share; the unused part goes to B. With a 500 px maximum, the equal split (300 each) is already below the cap, so nothing changes.
- Row 8, **`MAXIMIZE`**: A now gets its full 500 px first and B gets the remaining 100.
- Row 9: without `EXPAND`, `MAXIMIZE` does not enlarge the child inside the box, but the box's own minimum width becomes 300 (250 + 50): the parent of the box must give it at least the room for A's maximum. That is effect 1 from the list above.

The `h` values show the cross axis: every child with `FILL` got the box's full 60 px height; the centered one kept its 20 px minimum height.

## 5. The containers

A **container** is a `Control` that positions and sizes its children. Every container works the same way inside:

1. When a child is added, removed, shown, hidden, or changes its minimum size or size flags, the container calls `queue_sort()`.
2. Before the next frame, it receives `NOTIFICATION_SORT_CHILDREN` (and emits `pre_sort_children` / `sort_children`). It computes a rectangle for every visible child and applies it with `fit_child_in_rect(child, rect)`, which respects the child's fill/shrink flags inside that rectangle.
3. Its own minimum size (`get_minimum_size()`) is computed from the children's minimum sizes, so containers nest: the minimum size of the outermost one is known before anything is placed.

Containers have `mouse_filter = MOUSE_FILTER_PASS` by default (they let clicks reach what is behind them, section 7), except `PanelContainer`, which stops them because it draws a panel.

| Container | What it does | Main settings |
|---|---|---|
| `HBoxContainer`, `VBoxContainer` (`BoxContainer` with `vertical`) | Children in a row or a column | `alignment` (begin/center/end, used when nobody expands), `reverse_sort` (**new in 4.8**), theme constant `separation`, `add_spacer()` |
| `GridContainer` | Children in a grid, left to right, top to bottom | `columns`; constants `h_separation`, `v_separation`. A column is as wide as its widest child; a column expands if any child in it expands |
| `HFlowContainer`, `VFlowContainer` (`FlowContainer`) | Like a box, but wraps to a new line when full (tag lists, inventories) | `alignment`, `last_wrap_alignment`, `reverse_fill`, `get_line_count()` |
| `MarginContainer` | Adds margins around its children | constants `margin_left`, `margin_top`, `margin_right`, `margin_bottom` |
| `CenterContainer` | Centers children at their minimum size | `use_top_left` (center on the container's top-left corner) |
| `AspectRatioContainer` | Keeps children at an aspect ratio | `ratio`, `stretch_mode` (`WIDTH_CONTROLS_HEIGHT`, `HEIGHT_CONTROLS_WIDTH`, `FIT`, `COVER`), `alignment_horizontal/vertical` |
| `PanelContainer` | Draws a `panel` StyleBox and places children inside its content margins | theme stylebox `panel` |
| `HSplitContainer`, `VSplitContainer` (`SplitContainer`) | Two or more children separated by draggable bars | `split_offsets` (one per bar), `collapsed`, `dragger_visibility`, `dragging_enabled`, `touch_dragger_enabled`; signals `dragged`, `drag_started`, `drag_ended` |
| `ScrollContainer` | Shows part of one big child, with scroll bars | `horizontal_scroll_mode`/`vertical_scroll_mode` (disabled, auto, always, never, reserve), `follow_focus`, `scroll_deadzone` (touch), `scroll_hint_mode` (fade hints at the edges), `ensure_control_visible()` |
| `TabContainer` | One child visible at a time, a tab bar on top (section 19) | `current_tab`, `tabs_position`, `tab_sizing` (**new in 4.8**) |
| `FoldableContainer` | A title bar that folds/unfolds its content (accordion; since 4.5) | `title`, `folded`, `foldable_group` (a `FoldableGroup` makes an accordion where only one is open), `add_title_bar_control()` |
| `SubViewportContainer` | Shows a `SubViewport` child as a control (3D preview in a menu, split screen) | `stretch` (resize the viewport to the container), `stretch_shrink` (render at lower resolution), `mouse_target` |
| `GraphElement`, `GraphNode`, `GraphFrame` | Containers used by `GraphEdit` node editors (section 22) | ports, slots |

Godot has no "absolute layout" container because a plain `Control` with anchors already is one.

The first example exercises the box, grid and flow containers and prints every child's rectangle. `reverse_sort` is new in 4.8: it lays the children out in reverse order (last child first) without changing the tree order, which is handy for "OK / Cancel" order that differs between platforms, or for chat logs that grow upwards.

```gdscript
# file: layout/containers_a.gd
extends SceneTree

func buttons(parent: Container, texts: Array[String]) -> void:
	for t in texts:
		var b := Button.new()
		b.text = t
		b.name = t
		parent.add_child(b)

func dump(title: String, c: Container) -> void:
	var s := "%-22s size %-12s |" % [title, str(c.size)]
	for k: Control in c.get_children():
		s += " %s@(%d,%d) %dx%d" % [k.name, k.position.x, k.position.y, k.size.x, k.size.y]
	print(s)

func _init() -> void:
	var w := Control.new()
	root.add_child(w)

	var box := HBoxContainer.new()
	box.size = Vector2(300, 31)
	buttons(box, ["A", "BB", "CCC"])
	w.add_child(box)
	await process_frame
	dump("hbox", box)
	box.alignment = BoxContainer.ALIGNMENT_END
	await process_frame
	dump("hbox align end", box)
	box.reverse_sort = true
	await process_frame
	dump("hbox reverse_sort", box)
	print("  tree order is still: ", box.get_children().map(func(n: Node) -> String: return n.name))
	box.free()

	var grid := GridContainer.new()
	grid.columns = 3
	buttons(grid, ["1", "22", "333", "4444", "5"])
	w.add_child(grid)
	await process_frame
	dump("grid columns=3", grid)
	grid.free()

	var flow := HFlowContainer.new()
	flow.size = Vector2(120, 0)
	buttons(flow, ["red", "green", "blue", "yellow", "cyan"])
	w.add_child(flow)
	await process_frame
	dump("hflow width 120", flow)
	print("  lines: ", flow.get_line_count())
	flow.alignment = FlowContainer.ALIGNMENT_CENTER
	flow.last_wrap_alignment = FlowContainer.LAST_WRAP_ALIGNMENT_BEGIN
	await process_frame
	dump("hflow centered", flow)
	quit()
```

```console
$ godot --headless --no-header --path layout --script containers_a.gd
hbox                   size (300.0, 31.0) | A@(0,0) 19x31 BB@(23,0) 30x31 CCC@(57,0) 39x31
hbox align end         size (300.0, 31.0) | A@(204,0) 19x31 BB@(227,0) 30x31 CCC@(261,0) 39x31
hbox reverse_sort      size (300.0, 31.0) | A@(281,0) 19x31 BB@(247,0) 30x31 CCC@(204,0) 39x31
  tree order is still: ["A", "BB", "CCC"]
grid columns=3         size (116.0, 66.0) | 1@(0,0) 45x31 22@(49,0) 27x31 333@(80,0) 36x31 4444@(0,35) 45x31 5@(49,35) 27x31
hflow width 120        size (120.0, 101.0) | red@(0,0) 35x31 green@(39,0) 53x31 blue@(0,35) 42x31 yellow@(46,35) 58x31 cyan@(0,70) 44x31
  lines: 3
hflow centered         size (120.0, 101.0) | red@(14,0) 35x31 green@(53,0) 53x31 blue@(8,35) 42x31 yellow@(54,35) 58x31 cyan@(8,70) 44x31
```

Notice that the flow container keeps its *width* (we set 120) and grows *down* to fit three lines: a flow container's minimum width is only its widest child, while its minimum height depends on the width it gets. `last_wrap_alignment = BEGIN` keeps the last, incomplete line aligned to the start, the way a grid of items looks.

The second example covers the containers that decorate or constrain a single area.

```gdscript
# file: layout/containers_b.gd
extends SceneTree

func rect_of(c: Control) -> String:
	return "@(%d,%d) %dx%d" % [c.position.x, c.position.y, c.size.x, c.size.y]

func child_rect(parent: Control, min_size: Vector2 = Vector2(50, 30)) -> Control:
	var c := Control.new()
	c.custom_minimum_size = min_size
	parent.add_child(c)
	return c

func area() -> Control:
	var a := Control.new()          # a 400x300 area to put each container in
	a.size = Vector2(400, 300)
	root.add_child(a)
	return a

func full(c: Control) -> Control:
	area().add_child(c)
	c.set_anchors_and_offsets_preset(Control.PRESET_FULL_RECT)
	return c

func _init() -> void:
	var margin := full(MarginContainer.new())
	for side: String in ["left", "top", "right", "bottom"]:
		margin.add_theme_constant_override("margin_" + side, 20)
	var m_child := child_rect(margin)
	var center := full(CenterContainer.new())
	var c_child := child_rect(center)
	var panel := full(PanelContainer.new())
	var p_child := child_rect(panel)
	var aspect := full(AspectRatioContainer.new())
	aspect.ratio = 16.0 / 9.0
	var a_child := child_rect(aspect)
	var split := full(HSplitContainer.new())
	var s1 := child_rect(split); var s2 := child_rect(split); var s3 := child_rect(split)
	var scroll := full(ScrollContainer.new())
	var big := child_rect(scroll, Vector2(1000, 200))
	await process_frame

	print("margin 20:     child ", rect_of(m_child))
	print("center:        child ", rect_of(c_child))
	print("panel:         child ", rect_of(p_child), "  (the default panel StyleBox has no content margins)")
	print("aspect 16:9:   child ", rect_of(a_child), "  (stretch_mode FIT)")
	aspect.stretch_mode = AspectRatioContainer.STRETCH_COVER
	await process_frame
	print("aspect COVER:  child ", rect_of(a_child))
	print("split x3:      ", rect_of(s1), " ", rect_of(s2), " ", rect_of(s3), "  offsets ", split.split_offsets)
	split.split_offsets = PackedInt32Array([100, 250])
	await process_frame
	print("split [100,250]: ", rect_of(s1), " ", rect_of(s2), " ", rect_of(s3))
	for s: Control in [s1, s2, s3]:
		s.size_flags_horizontal = Control.SIZE_EXPAND_FILL
	split.split_offsets = PackedInt32Array([0, 0])
	await process_frame
	print("split expand:  ", rect_of(s1), " ", rect_of(s2), " ", rect_of(s3))
	split.split_offsets = PackedInt32Array([-50, 30])
	await process_frame
	print("expand [-50,30]: ", rect_of(s1), " ", rect_of(s2), " ", rect_of(s3))
	print("scroll:        child ", rect_of(big), "  h bar visible: ", scroll.get_h_scroll_bar().visible,
		"  v bar visible: ", scroll.get_v_scroll_bar().visible)
	scroll.scroll_horizontal = 300
	await process_frame
	print("scrolled 300:  child ", rect_of(big), "  max h scroll: ", scroll.get_h_scroll_bar().max_value - scroll.get_h_scroll_bar().page)
	quit()
```

```console
$ godot --headless --no-header --path layout --script containers_b.gd
margin 20:     child @(20,20) 360x260
center:        child @(175,135) 50x30
panel:         child @(0,0) 400x300  (the default panel StyleBox has no content margins)
aspect 16:9:   child @(0,37) 400x225  (stretch_mode FIT)
aspect COVER:  child @(-66,0) 533x300
split x3:      @(0,0) 50x300 @(62,0) 50x300 @(124,0) 276x300  offsets [0, 0]
split [100,250]: @(0,0) 100x300 @(112,0) 138x300 @(262,0) 138x300
split expand:  @(0,0) 125x300 @(137,0) 125x300 @(274,0) 126x300
expand [-50,30]: @(0,0) 75x300 @(87,0) 205x300 @(304,0) 96x300
scroll:        child @(0,0) 1000x200  h bar visible: true  v bar visible: false
scrolled 300:  child @(-300,0) 1000x200  max h scroll: 600.0
```

Points worth remembering:

- `CenterContainer` gives its child exactly its minimum size; put a `MarginContainer` or set `custom_minimum_size` when you want a bigger centered dialog.
- `AspectRatioContainer` with `STRETCH_FIT` letterboxes (the 16:9 child fits in 400×300 as 400×225), `STRETCH_COVER` fills and overflows (533×300, centered, so it starts at x = -66); combine `COVER` with `clip_contents`.
- **Multi-split**: a `SplitContainer` with more than two children has one dragger between each pair (12 px wide in the default theme), and one entry per dragger in `split_offsets`. What an offset means depends on the size flags. If no child expands, everything starts packed at minimum size and the last child takes the rest; an offset is then the dragger's position from the start (`[100, 250]`). If the children have `SIZE_EXPAND`, the space is first shared equally and each offset moves its dragger relative to that default position (`[-50, 30]` moves the first dragger 50 px left and the second 30 px right). Offsets are clamped so that no child goes below its minimum size. `split_offset` (singular) is the first entry, kept for the classic two-child case.
- `ScrollContainer` scrolls by moving its child to negative coordinates (here x = -300), and clips it.

### SubViewportContainer and FoldableContainer in brief

`SubViewportContainer` + `SubViewport` is how you put a 3D scene (a character preview, a minimap rendered by a second camera) inside a menu. Set `stretch = true` so the viewport always has the container's size; `stretch_shrink = 2` renders at half resolution for a pixelated or cheaper preview. Input reaches the sub-viewport through the container (`mouse_target` makes the container itself not consume mouse events).

```gdscript
# file: layout/subviewport.gd
extends SceneTree

func _init() -> void:
	var svc := SubViewportContainer.new()
	svc.stretch = true
	svc.size = Vector2(320, 180)
	var vp := SubViewport.new()
	svc.add_child(vp)
	var cam := Camera3D.new()
	vp.add_child(cam)
	root.add_child(svc)

	var acc := VBoxContainer.new()
	acc.position = Vector2(0, 200)
	root.add_child(acc)
	var group := FoldableGroup.new()               # at most one section open
	for title: String in ["Video", "Audio", "Controls"]:
		var f := FoldableContainer.new()
		f.title = title
		f.foldable_group = group
		var content := Label.new()
		content.text = "%s settings here" % title
		f.add_child(content)
		acc.add_child(f)
	await process_frame
	print("sub-viewport size follows the container: ", vp.size)
	svc.size = Vector2(640, 360)
	await process_frame
	print("after resize: ", vp.size)
	svc.stretch_shrink = 2
	await process_frame
	print("stretch_shrink 2: ", vp.size)

	var sections: Array[Node] = acc.get_children()
	(sections[1] as FoldableContainer).expand()
	await process_frame
	for f: FoldableContainer in sections:
		print("%-8s folded=%s height=%d" % [f.title, f.folded, f.size.y])
	(sections[2] as FoldableContainer).expand()   # the group folds the others
	await process_frame
	print("after opening Controls: ", sections.map(func(n: Node) -> bool: return (n as FoldableContainer).folded))
	quit()
```

```console
$ godot --headless --no-header --path layout --script subviewport.gd
sub-viewport size follows the container: (320, 180)
after resize: (640, 360)
stretch_shrink 2: (320, 180)
Video    folded=true height=31
Audio    folded=false height=62
Controls folded=true height=31
after opening Controls: [true, true, false]
```

## 6. Writing a custom container

When no built-in container fits, write one. A custom container needs three things:

1. `extends Container`.
2. React to `NOTIFICATION_SORT_CHILDREN` by computing a rectangle for each child and calling `fit_child_in_rect(child, rect)`. Skip children that are hidden or `top_level`.
3. Override `_get_minimum_size()` so parents can make room for it. Call `update_minimum_size()` when something that affects it changes (the container already does so when children change).

Optionally, `_get_allowed_size_flags_horizontal()` / `_vertical()` tell the editor which size flags make sense for children (the inspector shows only those), and `@tool` makes the container lay out in the editor too.

The example arranges children on a circle (a radial menu). It also demonstrates the expand flag in a custom way: children with `SIZE_EXPAND` get pushed to a larger radius.

```gdscript
# file: layout/radial_container.gd
@tool
class_name RadialContainer
extends Container
## Places its children evenly on a circle, the first one at the top.

@export_range(0.0, 500.0, 1.0) var radius: float = 80.0:
	set(value):
		radius = value
		update_minimum_size()   # our minimum size depends on the radius
		queue_sort()

@export var start_angle_degrees: float = -90.0:
	set(value):
		start_angle_degrees = value
		queue_sort()


func _notification(what: int) -> void:
	if what == NOTIFICATION_SORT_CHILDREN:
		var kids := _visible_children()
		var center: Vector2 = size / 2.0
		for i: int in kids.size():
			var child: Control = kids[i]
			var angle: float = deg_to_rad(start_angle_degrees) + TAU * i / kids.size()
			var r: float = radius * (1.25 if child.size_flags_horizontal & SIZE_EXPAND else 1.0)
			var child_size: Vector2 = child.get_combined_minimum_size()
			var at: Vector2 = center + Vector2.from_angle(angle) * r - child_size / 2.0
			fit_child_in_rect(child, Rect2(at.round(), child_size))


func _get_minimum_size() -> Vector2:
	var biggest := Vector2.ZERO
	for child in _visible_children():
		biggest = biggest.max(child.get_combined_minimum_size())
	return Vector2.ONE * radius * 2.5 + biggest


func _get_allowed_size_flags_horizontal() -> PackedInt32Array:
	return PackedInt32Array([SIZE_FILL, SIZE_EXPAND])


func _get_allowed_size_flags_vertical() -> PackedInt32Array:
	return PackedInt32Array([])


func _visible_children() -> Array[Control]:
	var result: Array[Control] = []
	for node: Node in get_children():
		var c := node as Control
		if c and c.is_visible_in_tree() and not c.top_level:
			result.append(c)
	return result
```

```gdscript
# file: layout/radial_test.gd
extends SceneTree

func _init() -> void:
	var ring := RadialContainer.new()
	ring.radius = 100.0
	ring.sort_children.connect(func() -> void: print("  (sort_children emitted)"))
	root.add_child(ring)
	for t: String in ["N", "E", "S", "W"]:
		var b := Button.new()
		b.text = t
		ring.add_child(b)
	await process_frame
	print("ring min size ", ring.get_combined_minimum_size(), " size ", ring.size)
	for b: Button in ring.get_children():
		print("  %s at %s" % [b.text, b.position])

	(ring.get_child(1) as Button).size_flags_horizontal = Control.SIZE_EXPAND
	await process_frame
	print("E expanded -> at ", (ring.get_child(1) as Button).position)
	(ring.get_child(3) as Button).hide()
	await process_frame
	print("W hidden -> ", ring.get_children().filter(func(n: Node) -> bool: return (n as Control).visible).map(
		func(n: Node) -> String: return "%s%s" % [(n as Button).text, (n as Button).position]))
	quit()
```

```console
$ (godot --headless --no-header --path layout --import; true) >/dev/null 2>&1
$ godot --headless --no-header --path layout --script radial_test.gd
  (sort_children emitted)
  (sort_children emitted)
ring min size (274.0, 281.0) size (274.0, 281.0)
  N at (127.0, 25.0)
  E at (229.0, 125.0)
  S at (129.0, 225.0)
  W at (25.0, 125.0)
  (sort_children emitted)
E expanded -> at (254.0, 125.0)
  (sort_children emitted)
W hidden -> ["N(125.0, 25.0)", "E(235.0, 188.0)", "S(40.0, 175.0)"]
```

> **Why `(godot ... --import; true)`?** Godot 4.8.0's headless editor sometimes crashes while it shuts down after `--import` has finished its work: it prints `ERROR: Parameter "singleton" is null.` (from `is_cmdline_mode`) and then the shell reports `Aborted (core dumped)`. The imported files and the class cache are complete by then. So the commands in this guide run the import in a subshell that ignores its exit status. In your own scripts and CI jobs, check the result (for example that `.godot/imported/` or `.godot/global_script_class_cache.cfg` exists) instead of the exit code; [guide 14](14-export-debugging-performance-and-testing.md) shows this in a CI pipeline.

(`--import` once first, with its progress output thrown away: it scans the project so that the `class_name RadialContainer` is registered in the global class cache; a script run with `--script` on a project that was never opened would not know the name.)

Changing a size flag, hiding a child or adding one all trigger a new sort automatically: `Container` listens to its children's `size_flags_changed`, `minimum_size_changed` and `visibility_changed` signals. You never call the sort yourself, you only `queue_sort()` when *your own* settings change.

## 7. GUI input: mouse filter, `_gui_input` and event propagation

### The order of input callbacks

Every `InputEvent` that reaches a `Viewport` goes through these stages, and **stops as soon as one of them marks it as handled** (the full input system, including actions and the input map, is in [guide 11](11-input-navigation-and-ai.md)):

1. `Node._input(event)` on all nodes (reverse tree order: the last child first).
2. **GUI input**: `Control._gui_input(event)` on the control under the mouse (for mouse/touch events) or the focused control (for keys and joypad events), then bubbling up its parents (section below).
3. `Node._shortcut_input(event)` (keys, joypad buttons and shortcuts only).
4. `Node._unhandled_key_input(event)` (keys only).
5. `Node._unhandled_input(event)`: game input belongs here, so that clicking a button does not also fire your weapon.
6. Physics picking (`CollisionObject2D/3D._input_event`).

A control marks an event as handled with `accept_event()`. Built-in controls do so for the events they use (a `Button` accepts the click; a `LineEdit` accepts typed keys).

### Which control receives a mouse event

The viewport finds the **topmost** control under the mouse whose `mouse_filter` is not `IGNORE` (later in the tree = drawn later = on top; `CanvasLayer`s with a higher layer win). Then:

- `MOUSE_FILTER_STOP` (default for most controls, including `ColorRect`, `Panel`, `TextureButton`): it receives the event in `_gui_input()`, and the event **stops** there: it does not bubble to parents and is marked handled, whether or not the script calls `accept_event()`.
- `MOUSE_FILTER_PASS` (default for containers and `TextureRect`): it receives the event, and then the event **bubbles** to the parent control, then the parent's parent, until one accepts it or a `STOP` control is reached.
- `MOUSE_FILTER_IGNORE` (default for `Label` and `NinePatchRect`): it is invisible to the mouse; the search continues with the controls below it.

`mouse_behavior_recursive` (`MOUSE_BEHAVIOR_DISABLED`) switches a whole branch off for the mouse at once, like a disabled panel, without touching each child's filter. `focus_behavior_recursive` does the same for focus.

Mouse enter/exit notifications (`mouse_entered`, `mouse_exited` signals) follow the same filters: an `IGNORE` control never gets them. `_has_point(point)` can be overridden for non-rectangular hit areas (a round button).

The demo builds a small tree, injects synthetic mouse clicks with `Viewport.push_input()` (exactly the path a real click takes) and prints which callbacks run.

```gdscript
# file: layout/gui_input.gd
extends SceneTree

class Probe extends Control:
	var accept: bool = false
	func _gui_input(event: InputEvent) -> void:
		if event is InputEventMouseButton and event.pressed:
			print("    %s._gui_input at local %s%s" % [name, event.position, " -> accept_event()" if accept else ""])
			if accept:
				accept_event()

class Game extends Node:
	func _unhandled_input(event: InputEvent) -> void:
		if event is InputEventMouseButton and event.pressed:
			print("    Game._unhandled_input (the game sees this click)")

func probe(n: String, parent: Node, rect: Rect2, filter: int) -> Probe:
	var p := Probe.new()
	p.name = n
	p.position = rect.position
	p.size = rect.size
	p.mouse_filter = filter
	parent.add_child(p)
	return p

func click(at: Vector2, what: String) -> void:
	print("click at %s: %s" % [at, what])
	var move := InputEventMouseMotion.new()   # the pointer must enter the window first
	move.position = at
	move.global_position = at
	root.push_input(move, true)               # true: coordinates are in the viewport, see below
	await process_frame                       # let the viewport update what is hovered
	for pressed: bool in [true, false]:
		var e := InputEventMouseButton.new()
		e.button_index = MOUSE_BUTTON_LEFT
		e.position = at
		e.global_position = at
		e.pressed = pressed
		root.push_input(e, true)
	await process_frame

func _init() -> void:
	root.add_child(Game.new())
	var outer := probe("Outer", root, Rect2(0, 0, 400, 300), Control.MOUSE_FILTER_PASS)
	var inner := probe("Inner", outer, Rect2(50, 50, 200, 100), Control.MOUSE_FILTER_PASS)
	var overlay := probe("Overlay", root, Rect2(0, 0, 400, 300), Control.MOUSE_FILTER_IGNORE)
	var button := Button.new()
	button.text = "Fire"
	button.position = Vector2(300, 200)
	button.pressed.connect(func() -> void: print("    Button pressed"))
	outer.add_child(button)
	await process_frame

	await click(Vector2(100, 80), "PASS inside PASS, nobody accepts")
	inner.accept = true
	await click(Vector2(100, 80), "Inner accepts")
	inner.accept = false
	inner.mouse_filter = Control.MOUSE_FILTER_STOP
	await click(Vector2(100, 80), "Inner is STOP")
	await click(Vector2(320, 210), "a Button (STOP)")
	overlay.mouse_filter = Control.MOUSE_FILTER_STOP
	await click(Vector2(320, 210), "the invisible Overlay is now STOP and on top")
	overlay.mouse_filter = Control.MOUSE_FILTER_IGNORE
	outer.mouse_behavior_recursive = Control.MOUSE_BEHAVIOR_DISABLED
	await click(Vector2(320, 210), "Outer branch disabled for the mouse")
	quit()
```

```console
$ godot --headless --no-header --path layout --script gui_input.gd
click at (100.0, 80.0): PASS inside PASS, nobody accepts
    Inner._gui_input at local (50.0, 30.0)
    Outer._gui_input at local (100.0, 80.0)
    Game._unhandled_input (the game sees this click)
click at (100.0, 80.0): Inner accepts
    Inner._gui_input at local (50.0, 30.0) -> accept_event()
click at (100.0, 80.0): Inner is STOP
    Inner._gui_input at local (50.0, 30.0)
click at (320.0, 210.0): a Button (STOP)
    Button pressed
click at (320.0, 210.0): the invisible Overlay is now STOP and on top
    Overlay._gui_input at local (320.0, 210.0)
click at (320.0, 210.0): Outer branch disabled for the mouse
    Game._unhandled_input (the game sees this click)
```

Follow the chain: with `PASS` the click visits `Inner` (local coordinates 50, 30), bubbles to `Outer` (local 100, 80), and since nobody accepted it, reaches `_unhandled_input()`. `accept_event()` or a `STOP` filter ends the journey at `Inner`. The button consumes its click, so the game never sees it. When the whole `Outer` branch is disabled for the mouse, the click falls through to the game.

Two classic bugs are visible here. A full-screen `Control` or `ColorRect` that you added for a fade effect or a background has `STOP` by default, and silently eats every click (the "Overlay" case): set its filter to `IGNORE`. And game input read in `_input()` instead of `_unhandled_input()` fires even when the player clicks a button.

> **`push_input(event, true)`.** The second argument says the event coordinates are already in the viewport's own (design) coordinates. Without it, they are treated as *window* coordinates and transformed by the stretch scale; in this headless project the window is 64×64 and the design size 1152×648, so a click at (100, 80) would land far outside the UI. Also note the mouse motion sent before each click: the viewport only routes clicks after it knows the pointer is inside the window and has updated the hovered control. These two details matter whenever you write UI tests.

### Writing a control that handles input

`_gui_input()` receives events in **local** coordinates (`event.position` is relative to the control). Typical structure of a custom draggable knob:

```gdscript
# file: layout/knob.gd
class_name Knob
extends Control
## A rotary knob: drag vertically to change the value.

signal value_changed(value: float)

@export_range(0.0, 1.0) var value: float = 0.5
var _dragging: bool = false


func _init() -> void:
	focus_mode = FOCUS_ALL                     # keyboard can adjust it too
	custom_minimum_size = Vector2(48, 48)


func _gui_input(event: InputEvent) -> void:
	var mb := event as InputEventMouseButton
	if mb and mb.button_index == MOUSE_BUTTON_LEFT:
		_dragging = mb.pressed
		accept_event()
	elif event is InputEventMouseMotion and _dragging:
		_set_value(value - (event as InputEventMouseMotion).relative.y / 200.0)
		accept_event()
	elif event.is_action_pressed("ui_up", true):
		_set_value(value + 0.05)
		accept_event()
	elif event.is_action_pressed("ui_down", true):
		_set_value(value - 0.05)
		accept_event()


func _set_value(v: float) -> void:
	v = clampf(v, 0.0, 1.0)
	if not is_equal_approx(v, value):
		value = v
		value_changed.emit(value)
		queue_redraw()


func _draw() -> void:
	var c: Vector2 = size / 2.0
	draw_circle(c, size.x / 2.0, get_theme_color("font_color", "Label"))
	draw_line(c, c + Vector2.from_angle(lerpf(PI * 0.75, PI * 2.25, value)) * size.x * 0.45, Color.BLACK, 3.0)
	if has_focus():
		draw_style_box(get_theme_stylebox("focus", "Button"), Rect2(Vector2.ZERO, size))
```

```gdscript
# file: layout/knob_test.gd
extends SceneTree

func _init() -> void:
	var k := Knob.new()
	k.position = Vector2(10, 10)
	root.add_child(k)
	k.value_changed.connect(func(v: float) -> void: print("value_changed %.2f" % v))
	await process_frame
	var move := InputEventMouseMotion.new()
	move.position = Vector2(30, 30)
	root.push_input(move, true)
	await process_frame
	var press := InputEventMouseButton.new()
	press.button_index = MOUSE_BUTTON_LEFT
	press.pressed = true
	press.position = Vector2(30, 30)
	root.push_input(press, true)
	var drag := InputEventMouseMotion.new()
	drag.position = Vector2(30, 10)
	drag.relative = Vector2(0, -20)
	drag.button_mask = MOUSE_BUTTON_MASK_LEFT
	root.push_input(drag, true)        # while a button is held, motion goes to the same control
	await process_frame
	k.grab_focus()
	var up := InputEventAction.new()
	up.action = &"ui_up"
	up.pressed = true
	root.push_input(up)               # keys and actions go to the focused control
	await process_frame
	quit()
```

```console
$ (godot --headless --no-header --path layout --import; true) >/dev/null 2>&1
$ godot --headless --no-header --path layout --script knob_test.gd
value_changed 0.60
value_changed 0.65
```

While a mouse button is held, Godot keeps sending motion events to the control where the press started (a *mouse grab*), even if the pointer leaves it. That is why sliders keep working when you drag outside them.

## 8. Focus and keyboard/gamepad navigation

**Focus** decides which control receives keyboard and gamepad input. Only one control per viewport has it (`get_viewport().gui_get_focus_owner()`). The `focus_mode` property says how a control can get it:

| `focus_mode` | Gets focus by | Default for |
|---|---|---|
| `FOCUS_NONE` | never | `Control`, `Label`, `TextureRect`, containers |
| `FOCUS_CLICK` | clicking only (not by Tab/arrows) | `SubViewportContainer` |
| `FOCUS_ALL` | clicking and keyboard/gamepad navigation | buttons, `LineEdit`, `TextEdit`, `Slider`, `ItemList`, `Tree`, `TabBar` |
| `FOCUS_ACCESSIBILITY` | by navigation only while accessibility (a screen reader) is active | `RichTextLabel`, `LinkButton`, `MenuButton`, `MenuBar`, `ScrollBar`, `GraphNode` |

The focused control draws its `focus` StyleBox (the blue-ish outline). `grab_focus()` gives focus, `release_focus()` removes it, `has_focus()` checks it, and the `focus_entered` / `focus_exited` signals tell you. **Call `grab_focus()` on the first button when a menu opens**: without a focused control, gamepad players cannot use the menu at all. `grab_focus(hide_focus = true)` gives focus without showing the outline until the player actually navigates, which is nicer for mouse users.

### How navigation works

The built-in actions `ui_focus_next` (Tab), `ui_focus_prev` (Shift+Tab), `ui_left`, `ui_right`, `ui_up`, `ui_down` (arrow keys, D-pad and left stick) and `ui_accept` (Enter, Space, gamepad A/Cross) drive the UI. For each direction Godot looks for the next control:

1. If the focused control has `focus_neighbor_left/top/right/bottom` (a `NodePath`), that node wins. `focus_next` / `focus_previous` do the same for Tab / Shift+Tab.
2. Otherwise, for Tab, the next focusable control in **tree order**.
3. Otherwise, for directions, a **geometric search** among all visible `FOCUS_ALL` controls. `find_valid_focus_neighbor(SIDE_RIGHT)` returns what that search would pick, which is handy in tests.

**New in 4.8: the "Balloon" auto focus strategy.** The project setting `gui/common/auto_focus_strategy` selects the geometric search: `Legacy` (0, the default for projects that do not set it) or `Balloon` (1). New projects created by the 4.8 Project Manager get `Balloon` written into `project.godot`. Legacy scores candidates by the squared distance between the two rectangles, so a control that is a little to the right but far below can beat one that is straight to the right but further away. Balloon (an algorithm by Rune Skovbo Johansen and Adriaan de Jongh, according to the source) starts from the edge of the focused control in the direction of movement and favours candidates that are both close and in line with that direction, like a balloon inflating towards the target. In practice it picks what players expect in irregular layouts (map nodes, skill trees, inventories with gaps).

The demo uses the same layout with both strategies. The strategy is read from the project settings, so the example writes an **`override.cfg`** next to `project.godot`: Godot loads it after `project.godot` and its values win, which is a handy way to change settings without editing the project.

```ini
; file: focus/project.godot
config_version=5

[application]
config/name="G09 Focus"
```

```gdscript
# file: focus/strategy.gd
extends SceneTree

var ui := Control.new()      # one root control for the whole UI (see below)

func btn(n: String, rect: Rect2) -> Button:
	var b := Button.new()
	b.name = n
	b.text = n
	b.position = rect.position
	b.size = rect.size
	ui.add_child(b)
	return b

func _init() -> void:
	root.add_child(ui)
	var start := btn("Start", Rect2(0, 0, 100, 40))
	btn("FarRight", Rect2(300, 0, 100, 40))       # straight to the right, 200 px away
	btn("NearDiagonal", Rect2(110, 200, 100, 40)) # just right of Start, but far below
	btn("Below", Rect2(0, 100, 100, 40))
	await process_frame
	print("auto_focus_strategy = ", ["Legacy", "Balloon"][ProjectSettings.get_setting("gui/common/auto_focus_strategy")])
	print("  right of Start: ", start.find_valid_focus_neighbor(SIDE_RIGHT).name)
	print("  below Start:    ", start.find_valid_focus_neighbor(SIDE_BOTTOM).name)
	quit()
```

```console
$ cd focus
$ godot --headless --no-header --path . --script strategy.gd
auto_focus_strategy = Legacy
  right of Start: NearDiagonal
  below Start:    Below
$ printf '[gui]\ncommon/auto_focus_strategy=1\n' > override.cfg
$ godot --headless --no-header --path . --script strategy.gd
auto_focus_strategy = Balloon
  right of Start: FarRight
  below Start:    Below
$ rm override.cfg
```

With Legacy, pressing Right on "Start" jumps diagonally down to "NearDiagonal" (rectangle distance 160 px against 200 px); Balloon goes to "FarRight", the button that is actually to the right. Note the `ui` root control in the script. The geometric search only looks inside the **top-level control** that contains the focused control (the highest `Control` ancestor below the viewport). Buttons added directly to the root `Window` are each their own top-level control and cannot reach each other by arrow keys (`find_valid_focus_neighbor()` returns `null`). Always give a screen one root `Control`. If you upgrade an old project, try Balloon and replay your menus; if a specific jump is still wrong, set explicit `focus_neighbor_*` paths, which always win.

### Driving focus with real navigation events

The next example sets explicit neighbours, then sends the same `InputEventAction`s a keyboard or gamepad would produce, and prints where the focus goes. It also shows that a **disabled button can still receive focus** (so a screen reader or a gamepad player can still land on it and read why it is disabled; set `focus_mode = FOCUS_NONE` to skip it), and `focus_behavior_recursive` to switch off focus for a whole panel.

```gdscript
# file: focus/navigate.gd
extends SceneTree

var log_line: PackedStringArray = []

func press(action: StringName) -> void:
	var e := InputEventAction.new()
	e.action = action
	e.pressed = true
	root.push_input(e)
	var owner_now := root.gui_get_focus_owner()
	log_line.append("%s->%s" % [action.trim_prefix("ui_"), owner_now.name if owner_now else "none"])

func _init() -> void:
	var ui := Control.new()
	root.add_child(ui)
	var grid := GridContainer.new()
	grid.columns = 3
	ui.add_child(grid)
	for i: int in 6:
		var b := Button.new()
		b.name = "B%d" % i
		b.text = b.name
		grid.add_child(b)
	var side := VBoxContainer.new()
	side.position = Vector2(300, 0)
	ui.add_child(side)
	var extra := Button.new()
	extra.name = "Extra"
	extra.text = "Extra"
	side.add_child(extra)
	await process_frame

	var b0 := grid.get_child(0) as Button
	b0.grab_focus()
	for a: StringName in [&"ui_right", &"ui_right", &"ui_right", &"ui_down", &"ui_left", &"ui_focus_next", &"ui_focus_next"]:
		press(a)
	print("default:            ", " ".join(log_line))

	log_line.clear()
	(grid.get_child(1) as Button).disabled = true          # disabled, but still focusable
	(grid.get_child(4) as Button).focus_mode = Control.FOCUS_NONE   # really skipped
	(grid.get_child(2) as Button).focus_neighbor_right = grid.get_child(3).get_path()  # wrap to next row
	b0.grab_focus()
	for a: StringName in [&"ui_right", &"ui_right", &"ui_right", &"ui_right"]:
		press(a)
	print("modified:           ", " ".join(log_line))

	log_line.clear()
	side.focus_behavior_recursive = Control.FOCUS_BEHAVIOR_DISABLED   # the whole side panel
	(grid.get_child(5) as Button).grab_focus()
	press(&"ui_right")
	press(&"ui_focus_next")
	print("side disabled:      ", " ".join(log_line))
	quit()
```

```console
$ cd focus
$ godot --headless --no-header --path . --script navigate.gd
default:            right->B1 right->B2 right->Extra down->B5 left->B4 focus_next->B5 focus_next->Extra
modified:           right->B1 right->B2 right->B3 right->B1
side disabled:      right->B5 focus_next->B0
$ printf '[gui]\ncommon/auto_focus_strategy=1\n' > override.cfg
$ godot --headless --no-header --path . --script navigate.gd
default:            right->B1 right->B2 right->Extra down->B5 left->B4 focus_next->B5 focus_next->Extra
modified:           right->B1 right->B2 right->B3 right->B5
side disabled:      right->B5 focus_next->B0
$ rm override.cfg
```

Reading the results. In the default run, Right from B2 (end of the first row) finds `Extra` in the side panel, Down from `Extra` comes back into the grid, and Tab (`focus_next`) follows tree order (B4, B5, then the side panel). In the modified run, the disabled B1 still takes focus, the explicit `focus_neighbor_right` sends B2 to B3, and from B3 (B4 is `FOCUS_NONE`) the Legacy search jumps diagonally up to B1, while Balloon correctly goes to B5, the next button on the same row. With the side panel's focus disabled, Right from B5 has nowhere to go and focus stays, and Tab wraps around to B0.

Gamepads produce the same `ui_*` actions through the default input map (D-pad and left stick for directions, the bottom face button for `ui_accept`, the right face button for `ui_cancel`), so a UI that works with arrow keys works with a gamepad. Two more things are needed for a good gamepad UI: grab focus when each screen opens, and handle `ui_cancel` to go back. A `ScrollContainer` with `follow_focus = true` scrolls to keep the focused child visible.

## 9. Themes

### What a theme is

A **`Theme`** is a resource that holds named *theme items*, grouped by **theme type** (usually a class name such as `Button`). There are seven data types of items:

| Data type | `Theme` setter | Example items (for `Button`) |
|---|---|---|
| Color | `set_color(name, type, color)` | `font_color`, `font_hover_color`, `icon_normal_color` |
| Constant (int) | `set_constant(...)` | `h_separation`, `outline_size`, `icon_max_width` |
| Font | `set_font(...)` | `font` |
| Font size | `set_font_size(...)` | `font_size` |
| Icon (`Texture2D`) | `set_icon(...)` | `icon` (for `CheckBox`: `checked`, `unchecked`, …) |
| StyleBox | `set_stylebox(...)` | `normal`, `hover`, `pressed`, `disabled`, `focus` |
| Sound (`AudioStream`) | `set_sound(...)` | **new in 4.8**: `hover_sound`, `pressed_sound`, `focus_sound`, `pressed_disabled_sound` |

Each control class declares which items it reads (the class reference lists them under *Theme Properties*; the inspector shows them under *Theme Overrides*). A `Button` draws its `normal` stylebox, then its text with `font` at `font_size` in `font_color`, and so on. The theme also has a `default_font`, `default_font_size` and `default_base_scale` used when a type does not define a font.

### How a control finds a theme item

When a `Button` needs `font_color`, it searches in this order, and the first hit wins:

1. **Local overrides** on the control itself: `add_theme_color_override("font_color", ...)` (inspector: *Theme Overrides*). These are per-node and saved in the scene.
2. The control's **`theme`** property, then the `theme` of its parent, grandparent, … up the tree (also through `Window` nodes, which have a `theme` too). At each theme, it looks for the item under the control's **type variation** first (`theme_type_variation`, see below), then its base types, then the class name `Button`, then the parent classes (`BaseButton`, `Control`).
3. The **project theme**: the resource in the project setting `gui/theme/custom`.
4. The **default theme** (`ThemeDB.get_default_theme()`), built in code at startup. Its look can be tuned without a custom theme by `gui/theme/default_theme_scale` and by the editor-like settings under *GUI ▸ Theme*.
5. The **fallback** values on `ThemeDB` (`fallback_font`, `fallback_font_size`, `fallback_stylebox`, `fallback_icon`, `fallback_sound`, …).

This is why the usual practice is: **one theme resource on the root control of each screen (or in the project setting)**, a few **type variations** for special cases, and overrides only for true one-offs. Overrides do not scale: you cannot restyle 40 buttons with overrides later.

### Type variations

A **type variation** is a new theme type that *inherits* from an existing one: `DangerButton` based on `Button` defines only a red `normal` stylebox and a font color, and gets everything else from `Button`. A control opts in with `theme_type_variation = &"DangerButton"`. The default theme already ships some: `FlatButton` for `Button`, and `HeaderSmall`, `HeaderMedium`, `HeaderLarge`, `TooltipLabel` for `Label`. In code it is `theme.set_type_variation(&"DangerButton", &"Button")`.

### A theme built in code, saved as `.tres`, and the lookup order

The example builds a theme in code (this is also how you generate themes procedurally, for example from a palette), saves it, and then checks the lookup order by printing which value each button really uses. Saving it shows the `.tres` format of a theme: each item is one line `Type/data_type/name = value`.

```ini
; file: themes/project.godot
config_version=5

[application]
config/name="G09 Themes"

[display]

window/stretch/mode="canvas_items"
```

```gdscript
# file: themes/make_theme.gd
extends SceneTree
## Builds res://game_theme.tres from code.

func _init() -> void:
	var theme := Theme.new()
	theme.default_font_size = 18

	var normal := StyleBoxFlat.new()
	normal.bg_color = Color("#2b4c7e")
	normal.set_corner_radius_all(8)
	normal.set_content_margin_all(10)
	var hover := normal.duplicate() as StyleBoxFlat
	hover.bg_color = Color("#3a64a8")
	theme.set_stylebox(&"normal", &"Button", normal)
	theme.set_stylebox(&"hover", &"Button", hover)
	theme.set_color(&"font_color", &"Button", Color.WHITE)
	theme.set_constant(&"separation", &"VBoxContainer", 12)

	# A type variation: only what differs from Button.
	theme.set_type_variation(&"DangerButton", &"Button")
	var danger := normal.duplicate() as StyleBoxFlat
	danger.bg_color = Color("#a32a2a")
	theme.set_stylebox(&"normal", &"DangerButton", danger)
	theme.set_color(&"font_color", &"DangerButton", Color("#ffe0e0"))

	var err := ResourceSaver.save(theme, "res://game_theme.tres")
	print("saved: ", error_string(err))
	print("types: ", theme.get_type_list())
	quit()
```

```console
$ godot --headless --no-header --path themes --script make_theme.gd
saved: OK
types: ["Button", "DangerButton", "VBoxContainer"]
$ cat themes/game_theme.tres
[gd_resource type="Theme" format=3]

[sub_resource type="StyleBoxFlat" id="StyleBoxFlat_vp4oh"]
content_margin_left = 10.0
content_margin_top = 10.0
content_margin_right = 10.0
content_margin_bottom = 10.0
bg_color = Color(0.22745098, 0.39215687, 0.65882355, 1)
corner_radius_top_left = 8
corner_radius_top_right = 8
corner_radius_bottom_right = 8
corner_radius_bottom_left = 8

[sub_resource type="StyleBoxFlat" id="StyleBoxFlat_1fvms"]
content_margin_left = 10.0
content_margin_top = 10.0
content_margin_right = 10.0
content_margin_bottom = 10.0
bg_color = Color(0.16862746, 0.29803923, 0.49411765, 1)
corner_radius_top_left = 8
corner_radius_top_right = 8
corner_radius_bottom_right = 8
corner_radius_bottom_left = 8

[sub_resource type="StyleBoxFlat" id="StyleBoxFlat_p1w3f"]
content_margin_left = 10.0
content_margin_top = 10.0
content_margin_right = 10.0
content_margin_bottom = 10.0
bg_color = Color(0.6392157, 0.16470589, 0.16470589, 1)
corner_radius_top_left = 8
corner_radius_top_right = 8
corner_radius_bottom_right = 8
corner_radius_bottom_left = 8

[resource]
default_font_size = 18
Button/colors/font_color = Color(1, 1, 1, 1)
Button/styles/hover = SubResource("StyleBoxFlat_vp4oh")
Button/styles/normal = SubResource("StyleBoxFlat_1fvms")
DangerButton/base_type = &"Button"
DangerButton/colors/font_color = Color(1, 0.8784314, 0.8784314, 1)
DangerButton/styles/normal = SubResource("StyleBoxFlat_p1w3f")
VBoxContainer/constants/separation = 12
```

Sub-resources (the style boxes) come first, then the `[resource]` section with one line per item. `DangerButton/base_type = &"Button"` is how a type variation is stored. You can write and edit these files by hand.

Now the lookup order. One script, four buttons in different situations:

```gdscript
# file: themes/lookup.gd
extends SceneTree

func show(b: Button) -> void:
	print("%-12s font_color=%s  font_size=%d  normal.bg=%s" % [b.name,
		b.get_theme_color("font_color").to_html(false),
		b.get_theme_font_size("font_size"),
		(b.get_theme_stylebox("normal") as StyleBoxFlat).bg_color.to_html(false)])

func _init() -> void:
	var screen := Control.new()
	root.add_child(screen)
	var plain := Button.new(); plain.text = "Play"; plain.name = "Default"; screen.add_child(plain)

	var themed := Control.new()
	themed.theme = load("res://game_theme.tres")      # applies to everything below
	screen.add_child(themed)
	var b1 := Button.new(); b1.text = "Play"; b1.name = "Themed"; themed.add_child(b1)
	var b2 := Button.new(); b2.text = "Play"; b2.name = "Danger"; b2.theme_type_variation = &"DangerButton"; themed.add_child(b2)
	var b3 := Button.new(); b3.text = "Play"; b3.name = "Overridden"; themed.add_child(b3)
	b3.add_theme_color_override(&"font_color", Color.YELLOW)
	b3.add_theme_font_size_override(&"font_size", 30)
	await process_frame
	for b: Button in [plain, b1, b2, b3]:
		show(b)
	print("Overridden has override? ", b3.has_theme_color_override(&"font_color"),
		"  min size ", b1.get_combined_minimum_size(), " vs ", b3.get_combined_minimum_size())
	b3.remove_theme_color_override(&"font_color")
	print("after remove_theme_color_override: ", b3.get_theme_color("font_color").to_html(false))
	# Asking for another type's item: useful in custom controls.
	print("Label font_color from the default theme: ", plain.get_theme_color("font_color", "Label").to_html(false))
	quit()
```

```console
$ godot --headless --no-header --path themes --script lookup.gd
Default      font_color=dfdfdf  font_size=16  normal.bg=1a1a1a
Themed       font_color=ffffff  font_size=18  normal.bg=2b4c7e
Danger       font_color=ffe0e0  font_size=18  normal.bg=a32a2a
Overridden   font_color=ffff00  font_size=30  normal.bg=2b4c7e
Overridden has override? true  min size (57.0, 46.0) vs (80.0, 62.0)
after remove_theme_color_override: ffffff
Label font_color from the default theme: ffffff
```

The "Default" button gets its look from the default theme, whose button styles are `StyleBoxFlat`s too (a dark `#1a1a1a` background). The themed buttons get the colors of our theme, the `DangerButton` variation overrides only two items, and the local override wins over everything. A bigger font size also makes the minimum size bigger, so containers re-layout automatically when the theme changes.

### The project theme, the default theme and ThemeDB

To apply a theme to the whole game, set **Project Settings ▸ GUI ▸ Theme ▸ Custom** (`gui/theme/custom`) to your `.tres`. It then sits between the node themes and the default theme in the lookup. `gui/theme/custom_font` sets just the default font. `ThemeDB.get_project_theme()` returns the loaded project theme, `ThemeDB.get_default_theme()` the built-in one.

```ini
; file: themes/project.godot
config_version=5

[application]
config/name="G09 Themes"

[display]

window/stretch/mode="canvas_items"

[gui]

theme/custom="res://game_theme.tres"
```

```gdscript
# file: themes/project_theme.gd
extends SceneTree

func _init() -> void:
	var b := Button.new()
	root.add_child(b)
	await process_frame
	print("project theme: ", ThemeDB.get_project_theme().resource_path)
	print("a button with no theme anywhere above it: font_size=%d font_color=%s" % [
		b.get_theme_font_size("font_size"), b.get_theme_color("font_color").to_html(false)])
	print("default theme still has: font_size=%d" % ThemeDB.get_default_theme().default_font_size)
	print("fallbacks: font=%s size=%d" % [ThemeDB.fallback_font.get_font_name(), ThemeDB.fallback_font_size])
	quit()
```

```console
$ godot --headless --no-header --path themes --script project_theme.gd
project theme: res://game_theme.tres
a button with no theme anywhere above it: font_size=18 font_color=ffffff
default theme still has: font_size=16
fallbacks: font=Open Sans SemiBold size=16
```

### The theme editor (editor workflow)

In the editor, create a theme with **FileSystem dock ▸ right click ▸ Create New ▸ Resource… ▸ Theme** (save it as `.tres`), and double-click it: the **Theme** bottom panel opens with a live preview of many controls. Useful parts of that panel:

- **Manage Items…** adds whole types or single items; its *Import Items* tab copies items from the default theme or the editor theme, which is the fastest way to start (copy all `Button` items, then edit them).
- **+ (Add Type)** next to the type list adds a type. A type with a *Base Type* set in its *Type Variation* section is a type variation.
- Clicking a control in the preview selects its type. Each item has a pin to "override" it in this theme; unpinned items show the default.
- In the inspector of any control, *Theme Overrides* shows every item the control reads, and *Theme Type Variation* offers the variations of the theme in scope.

Everything the theme editor does maps to the `.tres` lines shown above, so generated themes, hand-edited themes and editor-made themes are interchangeable.

## 10. StyleBoxes

A **`StyleBox`** draws a rectangle background and defines **content margins**: the space between the edge and the content (text, children of a `PanelContainer`). Controls use different style boxes for their states (`normal`, `hover`, `pressed`, `disabled`, `focus` for buttons; `panel` for panels; `normal`/`focus`/`read_only` for `LineEdit`). The focus stylebox is drawn *on top* of the state stylebox.

| Class | Draws | Typical use |
|---|---|---|
| `StyleBoxFlat` | A filled rectangle with per-corner radius, borders (per side), shadow, skew, anti-aliasing | Almost everything: buttons, panels, tooltips |
| `StyleBoxTexture` | A 9-slice texture: corners stay fixed, edges and center stretch or tile (`texture_margin_*`, `axis_stretch_*`) | Pixel art frames, hand-drawn panels |
| `StyleBoxLine` | A single horizontal or vertical line (`thickness`, `grow_begin/end`) | Separators (`HSeparator` uses one) |
| `StyleBoxEmpty` | Nothing, only content margins | Removing a background while keeping spacing; transparent focus box |

Key `StyleBoxFlat` properties: `bg_color`, `draw_center`, `border_width_*` and `border_color`, `border_blend`, `corner_radius_*` (`set_corner_radius_all()`), `corner_detail` (segments per corner), `expand_margin_*` (draw outside the rectangle without changing the layout, e.g. for a glow), `shadow_color`, `shadow_size`, `shadow_offset`, `skew` (slanted buttons), `anti_aliasing`. `content_margin_*` is on every `StyleBox`; `-1` means "use the stylebox's natural margins" (for `StyleBoxFlat`, the border widths).

Content margins drive the minimum size, which the next example shows: the same button with three styleboxes.

```gdscript
# file: themes/styleboxes.gd
extends SceneTree

func _init() -> void:
	var box := VBoxContainer.new()
	root.add_child(box)
	var flat := StyleBoxFlat.new()
	flat.bg_color = Color("#335")
	flat.set_border_width_all(2)
	flat.border_color = Color("#99f")
	flat.set_corner_radius_all(12)
	flat.shadow_size = 6
	flat.shadow_offset = Vector2(2, 3)
	var padded := flat.duplicate() as StyleBoxFlat
	padded.set_content_margin_all(24)
	var line := StyleBoxLine.new()
	line.thickness = 3
	var empty := StyleBoxEmpty.new()
	for entry: Array in [["flat (margins = borders)", flat], ["flat + content margin 24", padded], ["line", line], ["empty", empty]]:
		var b := Button.new()
		b.text = "Go"
		b.add_theme_stylebox_override(&"normal", entry[1])
		box.add_child(b)
		await process_frame
		var sb: StyleBox = entry[1]
		print("%-26s margins L%d T%d R%d B%d -> button min size %s" % [entry[0],
			sb.get_margin(SIDE_LEFT), sb.get_margin(SIDE_TOP), sb.get_margin(SIDE_RIGHT), sb.get_margin(SIDE_BOTTOM),
			b.get_combined_minimum_size()])
	var b0 := box.get_child(0) as Button
	var fs := b0.get_theme_font_size(&"font_size")          # 18: the project theme is active now
	print("text size of 'Go' at %d px: %s" % [fs, b0.get_theme_font(&"font").get_string_size("Go", HORIZONTAL_ALIGNMENT_LEFT, -1, fs)])
	quit()
```

```console
$ godot --headless --no-header --path themes --script styleboxes.gd
flat (margins = borders)   margins L2 T2 R2 B2 -> button min size (29.0, 30.0)
flat + content margin 24   margins L24 T24 R24 B24 -> button min size (73.0, 74.0)
line                       margins L0 T1 R0 B1 -> button min size (25.0, 29.0)
empty                      margins L0 T0 R0 B0 -> button min size (25.0, 26.0)
text size of 'Go' at 18 px: (25.0, 26.0)
```

The button's minimum size is the text size plus the stylebox's margins; a `StyleBoxFlat` without explicit content margins uses its border widths. The minimum height uses the font's full line height (ascent + descent), not the size of "Go".

> **Shadows and expand margins do not take space.** A shadow or an `expand_margin` draws outside the control's rectangle. In a tight `VBoxContainer`, a large shadow overlaps the next control; add separation or content margins if that matters.

## 11. Fonts

Godot renders text with a **`TextServer`** (section 28) that shapes text with HarfBuzz and rasterizes glyphs with FreeType into a cache, per font size. The font resources:

| Class | What it is |
|---|---|
| `FontFile` | A font loaded from a file: `.ttf`, `.otf`, `.woff`, `.woff2` (dynamic, any size), `.fnt`/`.font` (BMFont bitmap), or an image font. Import options live in the Import dock (antialiasing, hinting, subpixel positioning, MSDF, pre-rendered sizes, fallbacks, OpenType feature overrides). |
| `SystemFont` | A font loaded **from the operating system** by name (`font_names = ["Noto Sans", "DejaVu Sans"]`, with `font_weight`, `font_italic`). Great for editors and tools; for games, ship your fonts, since the user's system may not have them. |
| `FontVariation` | A *view* of another font (`base_font`) with changes: variable font axes (`variation_opentype`, e.g. weight `wght`), synthetic bold (`variation_embolden`) and slant (`variation_transform`), OpenType features (`opentype_features`), extra spacing (`spacing_glyph`, `spacing_space`, `spacing_top`, `spacing_bottom`), `baseline_offset`. Use it instead of loading the same file twice. |

Every font has **`fallbacks`**: an array of fonts used for characters the main font does not have (CJK, Arabic, emoji). `FontFile` and `SystemFont` also have `allow_system_fallback` (default `true`): as a last resort, Godot asks the OS for a font that has the character. That is convenient on desktops but unpredictable across machines: for shipped games, add explicit fallbacks.

**MSDF** (`multichannel_signed_distance_field = true`) stores glyphs as distance fields instead of bitmaps: one glyph texture works at every size and under scaling or 3D perspective (great for `Label3D` and zooming UIs), at the cost of no hinting and weaker results for very small text and complex scripts with thin strokes. `gui/theme/default_font_multichannel_signed_distance_field` makes the default font MSDF. New in 4.8 is the compatibility setting `gui/fonts/compatibility/msdf_legacy_scaling` (keep the older MSDF size behaviour in upgraded projects).

**OpenType features** are switched with 4-letter tags in a `FontVariation`'s `opentype_features` (a `Dictionary` of tag → value) or with `[ot_features=...]` in `RichTextLabel`. `tnum` / `pnum` (tabular figures, all digits the same width, versus proportional figures: use tabular ones for timers and score counters so the text does not jitter), `zero` (slashed zero), `onum` (old-style figures), `liga` (ligatures), `smcp` (small caps). Not every font has every feature: `get_supported_feature_list()` tells you.

```gdscript
# file: themes/fonts.gd
extends SceneTree

func feature_names(f: Font) -> Array:
	var ts := TextServerManager.get_primary_interface()
	return f.get_supported_feature_list().keys().map(func(tag: int) -> String: return ts.tag_to_name(tag))

func _init() -> void:
	var default_font: Font = ThemeDB.fallback_font
	print("default font: %s, %d glyph features, e.g. %s" % [default_font.get_font_name(),
		default_font.get_supported_feature_list().size(), feature_names(default_font).slice(0, 6)])

	# Open Sans has tabular figures by default; "pnum" switches to proportional ones.
	var prop := FontVariation.new()
	prop.base_font = default_font
	prop.opentype_features = {"pnum": 1}
	for f: Font in [default_font, prop]:
		print("%-8s '1111' w=%d  '0000' w=%d" % ["pnum" if f == prop else "default",
			f.get_string_size("1111", HORIZONTAL_ALIGNMENT_LEFT, -1, 32).x,
			f.get_string_size("0000", HORIZONTAL_ALIGNMENT_LEFT, -1, 32).x])

	# Synthetic bold and extra letter spacing.
	var bold := FontVariation.new()
	bold.base_font = default_font
	bold.variation_embolden = 0.8
	bold.spacing_glyph = 2
	print("'Settings' plain w=%d, embolden+spacing w=%d" % [
		default_font.get_string_size("Settings", HORIZONTAL_ALIGNMENT_LEFT, -1, 16).x,
		bold.get_string_size("Settings", HORIZONTAL_ALIGNMENT_LEFT, -1, 16).x])

	# Fallbacks: the default font has no Arabic letters, DejaVu Sans does.
	var dejavu := SystemFont.new()
	dejavu.font_names = PackedStringArray(["DejaVu Sans"])
	var beh := "ب".unicode_at(0)
	print("has Arabic BEH: default=%s, %s=%s" % [default_font.has_char(beh), dejavu.get_font_name(), dejavu.has_char(beh)])
	var with_fallback := FontVariation.new()
	with_fallback.base_font = default_font
	with_fallback.fallbacks = [dejavu]
	print("font sizes are cached per size; line height at 16: %d, at 32: %d" % [
		default_font.get_height(16), default_font.get_height(32)])
	quit()
```

```console
$ godot --headless --no-header --path themes --script fonts.gd
default font: Open Sans SemiBold, 22 glyph features, e.g. ["access_all_alternates", "glyph_composition", "denominators", "fractions", "standard_ligatures", "lining_figures"]
default  '1111' w=73  '0000' w=73
pnum     '1111' w=61  '0000' w=76
'Settings' plain w=62, embolden+spacing w=78
has Arabic BEH: default=false, DejaVu Sans=true
font sizes are cached per size; line height at 16: 23, at 32: 45
```

The `SystemFont` line depends on the fonts installed on your machine (here DejaVu Sans, present on most Linux systems).

Applying fonts:

- For the whole project: *Project Settings ▸ GUI ▸ Theme ▸ Custom Font*, or a theme's `default_font`.
- For a type: `theme.set_font(&"font", &"Label", my_font)` and `theme.set_font_size(&"font_size", &"Label", 20)`.
- For one node: `add_theme_font_override(&"font", f)` and `add_theme_font_size_override(&"font_size", 24)`. `Label` also has a `label_settings` property (a `LabelSettings` resource with font, size, color, outline, shadow and paragraph spacing) that is convenient for game HUD text, because it is one shareable resource.
- `RichTextLabel` has separate items for `normal_font`, `bold_font`, `italics_font`, `bold_italics_font`, `mono_font`.

Import options worth knowing (select the `.ttf` in the FileSystem dock, then the Import dock): *Antialiasing* (None for pixel fonts), *Hinting*, *Subpixel Positioning* (Auto; "One Half" or "One Quarter" for smoother small text), *Multichannel Signed Distance Field*, *Generate Mipmaps* (for scaled-down text in 3D), *Fallbacks*, *OpenType Features*, and *Pre-render Configurations* to bake glyphs ahead of time for platforms where dynamic rendering is slow. For pixel fonts, also turn off *Allow System Fallback* and set the project's default texture filter to *Nearest* ([guide 05](05-2d.md)).

## 12. Sound theme items (new in 4.8)

Godot 4.8 adds a seventh theme data type, **sounds**. A control plays the sound for an interaction (hover, press, focus, value change…) by looking up an `AudioStream` in its theme, exactly like it looks up a color. That means UI sounds are now designed once in the theme instead of being wired with signals on every button.

What exists:

- `Theme.set_sound(name, theme_type, stream)`, `get_sound`, `has_sound`, `clear_sound`, `get_sound_list`, `get_sound_type_list`, `rename_sound`, and `Theme.DATA_TYPE_SOUND`.
- On every `Control` (and `Window`): `add_theme_sound_override(name, stream)`, `remove_theme_sound_override`, `has_theme_sound_override`, `get_theme_sound(name, theme_type = "")`, `has_theme_sound`, and **`play_theme_sound(stream)`**, which plays a stream "the UI way" (from your own controls, too).
- `ThemeDB.fallback_sound`, and the project setting **`audio/buses/gui_theme_bus`** (default `&"Master"`): the audio bus UI sounds play on. Point it to a "UI" bus to give the menu its own volume slider.
- The sound items of the built-in controls (read from the 4.8 property lists, the `theme_override_sounds/` group in the inspector):

| Control | Sound items |
|---|---|
| `BaseButton` (`Button`, `CheckBox`, `CheckButton`, `OptionButton`, `MenuButton`, `LinkButton`, `TextureButton`, `ColorPickerButton`) | `hover_sound`, `pressed_sound`, `focus_sound`, `pressed_disabled_sound` |
| `LineEdit` | `focus_sound`, `caret_moved_sound`, `caret_move_rejected_sound`, `text_changed_sound`, `text_change_rejected_sound`, `text_submitted_sound` |
| `TextEdit`, `CodeEdit` | `focus_sound`, `caret_moved_sound`, `caret_move_rejected_sound`, `text_changed_sound`, `text_change_rejected_sound` |
| `Slider`, `ScrollBar` | `drag_started_sound`, `drag_ended_sound`, `value_changed_sound`, `value_change_rejected_sound` (+ `focus_sound` for `Slider`) |
| `SpinBox` | `pressed_sound`, `pressed_disabled_sound`, `focus_sound` |
| `Tree` | `focus_sound`, `item_hovered_sound`, `item_selected_sound` |
| `ItemList` | `focus_sound`, `item_hovered_sound`, `item_selected_sound`, `item_selected_disabled_sound` |
| `TabBar`, `TabContainer` | `focus_sound`, `hover_sound`, `pressed_sound`, `pressed_disabled_sound`, `drag_started_sound`, `drag_ended_sound` |
| `PopupMenu` | `item_hovered_sound`, `item_activated_sound`, `item_activated_disabled_sound` |
| `FoldableContainer` | `focus_sound`, `folded_sound`, `expanded_sound` |

How it works inside (from the 4.8 source, `scene/main/scene_tree.cpp`): `play_theme_sound()` ignores `null` streams and streams whose length is 0, then adds a temporary `AudioStreamPlayer` named `_theme_sound` to the root, on the GUI theme bus, with `PROCESS_MODE_ALWAYS` (UI sounds work while the game is paused), which frees itself when the sound ends. Three practical consequences: a stream with **zero length disables** a sound for one control (put an empty `AudioStreamWAV` as an override); any `AudioStream` works, including an **`AudioStreamRandomizer`** that varies pitch and picks among several clicks; and `focus_sound` plays only when focus arrives through keyboard or gamepad navigation, not on mouse clicks or `grab_focus()`, so mouse users do not hear double sounds.

To *prove* which sound plays without speakers, the demo gives every stream a `resource_name` and watches the root node for the temporary players that `play_theme_sound()` creates. With `--headless`, Godot uses the Dummy audio driver, but players and streams run normally. The streams are 0.1-second silent `AudioStreamWAV`s generated in code.

```ini
; file: sounds/project.godot
config_version=5

[application]
config/name="G09 Sounds"

[display]

window/stretch/mode="canvas_items"

[audio]

buses/gui_theme_bus=&"UI"
```

```gdscript
# file: sounds/sound_theme.gd
extends SceneTree

func probe(label: String) -> AudioStreamWAV:
	var s := AudioStreamWAV.new()           # 0.1 s of silence, 8-bit mono
	s.mix_rate = 8000
	var bytes := PackedByteArray()
	bytes.resize(800)                       # (s.data.resize() would resize a copy)
	s.data = bytes
	s.resource_name = label
	return s

func act(what: String, event: InputEvent = null) -> void:
	if what:
		print(what)
	if event:
		root.push_input(event, true)
	await process_frame
	await process_frame

func _init() -> void:
	AudioServer.add_bus()                           # create the "UI" bus the project uses
	AudioServer.set_bus_name(AudioServer.bus_count - 1, "UI")

	var theme := Theme.new()
	theme.set_sound(&"hover_sound", &"Button", probe("hover"))
	theme.set_sound(&"pressed_sound", &"Button", probe("click"))
	theme.set_sound(&"focus_sound", &"Button", probe("focus"))
	theme.set_sound(&"pressed_disabled_sound", &"Button", probe("denied"))
	theme.set_sound(&"value_changed_sound", &"HSlider", probe("tick"))

	var ui := VBoxContainer.new()
	ui.theme = theme
	root.add_child(ui)
	var ok := Button.new(); ok.text = "OK"; ui.add_child(ok)
	var locked := Button.new(); locked.text = "Locked"; locked.disabled = true; ui.add_child(locked)
	var quiet := Button.new(); quiet.text = "Quiet"; ui.add_child(quiet)
	quiet.add_theme_sound_override(&"pressed_sound", AudioStreamWAV.new())   # empty: length 0 = silent
	var slider := HSlider.new(); slider.custom_minimum_size.x = 200; ui.add_child(slider)
	await process_frame

	var label := Label.new()
	print("resolved: OK pressed_sound = ", ok.get_theme_sound(&"pressed_sound").resource_name,
		", Label has hover_sound? ", label.has_theme_sound(&"hover_sound"))
	label.free()
	root.child_entered_tree.connect(func(n: Node) -> void:
		var player := n as AudioStreamPlayer
		if player:
			print("    ♪ %s (temporary %s on bus %s)" % [player.stream.resource_name, player.get_class(), player.bus]))

	var move := InputEventMouseMotion.new()
	move.position = ok.get_global_rect().get_center()
	await act("mouse enters OK:", move)
	var click := InputEventMouseButton.new()
	click.button_index = MOUSE_BUTTON_LEFT
	click.position = move.position
	click.pressed = true
	await act("mouse press + release on OK:", click)
	var release := click.duplicate() as InputEventMouseButton
	release.pressed = false
	await act("", release)

	locked.pressed.connect(func() -> void: print("    pressed signal"))
	move.position = locked.get_global_rect().get_center()
	await act("mouse enters the disabled Locked button (no hover sound for disabled buttons):", move)
	var click2 := click.duplicate() as InputEventMouseButton
	click2.position = move.position
	await act("mouse click (press + release) on the disabled Locked button:", click2)
	var release2 := click2.duplicate() as InputEventMouseButton
	release2.pressed = false
	await act("", release2)              # buttons act on release by default (action_mode)
	print("BaseButton.press() on the disabled Locked (new in 4.8; does nothing):")
	locked.press()
	locked.disabled = false
	print("press() on Locked after enabling it:")
	locked.press()
	await act("press() on Quiet (sound overridden with an empty stream):")
	quiet.pressed.connect(func() -> void: print("    Quiet pressed, silently"))
	quiet.press()
	await process_frame

	ok.grab_focus()
	await act("grab_focus() on OK: no focus sound expected")
	var down := InputEventAction.new()
	down.action = &"ui_down"
	down.pressed = true
	await act("ui_down (keyboard/gamepad navigation) to Locked:", down)

	slider.value = 30
	await act("slider value set from code: no sound expected")
	var right := InputEventAction.new()
	right.action = &"ui_right"
	right.pressed = true
	slider.grab_focus()
	await act("ui_right on the slider:", right)

	print("play_theme_sound() from code:")
	ok.play_theme_sound(probe("custom"))
	await create_timer(0.5).timeout     # let the temporary players finish and free themselves
	print("players left: ", root.get_children().filter(func(n: Node) -> bool: return n is AudioStreamPlayer).size())
	quit()
```

```console
$ godot --headless --no-header --path sounds --script sound_theme.gd
resolved: OK pressed_sound = click, Label has hover_sound? false
mouse enters OK:
    ♪ hover (temporary AudioStreamPlayer on bus UI)
mouse press + release on OK:
    ♪ click (temporary AudioStreamPlayer on bus UI)
mouse enters the disabled Locked button (no hover sound for disabled buttons):
mouse click (press + release) on the disabled Locked button:
    ♪ denied (temporary AudioStreamPlayer on bus UI)
BaseButton.press() on the disabled Locked (new in 4.8; does nothing):
press() on Locked after enabling it:
    ♪ click (temporary AudioStreamPlayer on bus UI)
    pressed signal
press() on Quiet (sound overridden with an empty stream):
    Quiet pressed, silently
grab_focus() on OK: no focus sound expected
ui_down (keyboard/gamepad navigation) to Locked:
    ♪ focus (temporary AudioStreamPlayer on bus UI)
slider value set from code: no sound expected
ui_right on the slider:
    ♪ tick (temporary AudioStreamPlayer on bus UI)
play_theme_sound() from code:
    ♪ custom (temporary AudioStreamPlayer on bus UI)
players left: 0
```

Everything the table promised is visible: hover and click from the mouse, no hover sound but the "denied" sound when the player clicks a disabled button (on release, because `action_mode` defaults to `ACTION_MODE_BUTTON_RELEASE`), silence with an empty stream override, no focus sound for `grab_focus()` but one for keyboard navigation, a tick when the player changes the slider (and none when code sets `value`), and the temporary players on the `UI` bus. (The project uses the `canvas_items` stretch mode for a practical reason: the headless window is only 64×64 pixels, and mouse events outside the window are dropped; stretching maps the whole UI into it.) New in 4.8 too, **`BaseButton.press()`** presses a button from code exactly as a click would (sound, `toggled` for toggle buttons, `pressed` signal, `ButtonGroup` logic), without changing the visual state or grabbing focus; `disabled` buttons ignore it. Before 4.8 people called `emit_signal("pressed")`, which skipped toggling and groups.

A real UI theme would use imported `.wav`/`.ogg` files: in the theme editor, sound items appear as their own tab (the speaker icon), and in a `.tres` they are lines like `Button/sounds/pressed_sound = ExtResource("2_click")`. For variety without many files, use an `AudioStreamRandomizer` with `random_pitch = 1.1` around one click sample ([guide 10](10-animation-and-audio.md) covers it).

## 13. Buttons

All buttons inherit **`BaseButton`**, which implements the pressing logic; subclasses only draw differently.

| Class | Use |
|---|---|
| `Button` | Text and/or `icon`; `flat`, `alignment`, `icon_alignment`, `expand_icon`, `text_overrun_behavior`, `autowrap_mode` |
| `CheckBox` | A toggle with a box; with a `ButtonGroup` it draws as a radio button |
| `CheckButton` | A toggle drawn as a switch |
| `OptionButton` | A drop-down list (it owns a `PopupMenu`): `add_item(text, id)`, `add_icon_item`, `add_separator`, `select(index)`, `get_selected_id()`, signal `item_selected(index)` |
| `MenuButton` | A button that opens a `PopupMenu` (`get_popup()`), used in menu bars and toolbars |
| `LinkButton` | Text that looks like a hyperlink; `uri` opens a URL with `OS.shell_open()` when pressed |
| `TextureButton` | Made only of textures: `texture_normal`, `_pressed`, `_hover`, `_disabled`, `_focused`, and `texture_click_mask` (a `BitMap` for non-rectangular hit areas) |
| `ColorPickerButton` | A button that opens a `ColorPicker` popup (section 22) |

`BaseButton` features shared by all of them:

- **Signals**: `pressed`, `button_down`, `button_up`, `toggled(toggled_on)`.
- **`toggle_mode`** makes it a switch; `button_pressed` is the state. `set_pressed_no_signal()` changes the state without emitting `toggled` (use it when loading settings into the UI, to avoid feedback loops).
- **`action_mode`**: `ACTION_MODE_BUTTON_RELEASE` (default: act when released inside, so the player can slide off to cancel) or `ACTION_MODE_BUTTON_PRESS` (act immediately: good for games and touch).
- **`button_mask`**: which mouse buttons press it (left by default).
- **`button_group`**: a `ButtonGroup` makes toggle buttons mutually exclusive (radio buttons). `allow_unpress` lets the user deselect all.
- **`shortcut`**: a `Shortcut` resource whose `events` (for example an `InputEventKey` or an `InputEventAction`) press the button from anywhere, with `shortcut_feedback` (flash the button) and `shortcut_in_tooltip`. `shortcut_context` limits the shortcut to when focus is inside a given node.
- **`press()`** (new in 4.8): press the button from code with all side effects.
- `keep_pressed_outside`, `disabled`, and the virtual methods `_pressed()` and `_toggled()` for subclasses.

```gdscript
# file: widgets/buttons.gd
extends SceneTree

func _init() -> void:
	var ui := VBoxContainer.new()
	root.add_child(ui)

	# Radio buttons.
	var group := ButtonGroup.new()
	for q: String in ["Low", "Medium", "High"]:
		var cb := CheckBox.new()
		cb.text = q
		cb.button_group = group
		ui.add_child(cb)
	group.pressed.connect(func(b: BaseButton) -> void: print("  group: %s selected" % (b as CheckBox).text))

	# A toggle switch and a shortcut.
	var vsync := CheckButton.new()
	vsync.text = "V-Sync"
	vsync.toggled.connect(func(on: bool) -> void: print("  vsync toggled -> %s" % on))
	ui.add_child(vsync)
	var save := Button.new()
	save.text = "Save"
	var key := InputEventKey.new()
	key.keycode = KEY_S
	key.ctrl_pressed = true
	save.shortcut = Shortcut.new()
	save.shortcut.events = [key]
	save.pressed.connect(func() -> void: print("  save pressed"))
	ui.add_child(save)

	# A drop-down.
	var opt := OptionButton.new()
	opt.add_item("Windowed", 10)
	opt.add_item("Borderless", 20)
	opt.add_separator()
	opt.add_item("Fullscreen", 30)
	opt.item_selected.connect(func(i: int) -> void: print("  option index %d id %d" % [i, opt.get_item_id(i)]))
	ui.add_child(opt)
	await process_frame

	print("press() on 'High':")
	(group.get_buttons()[2] as BaseButton).press()
	print("press() on 'Low':")
	(group.get_buttons()[0] as BaseButton).press()
	print("pressed button in group: ", (group.get_pressed_button() as CheckBox).text)
	print("vsync set_pressed_no_signal(true) (no signal):")
	vsync.set_pressed_no_signal(true)
	print("vsync press():")
	vsync.press()
	print("Ctrl+S from the keyboard:")
	var ev := key.duplicate() as InputEventKey
	ev.pressed = true
	root.push_input(ev)
	print("option: select(3) from code emits nothing, the user picking it does:")
	opt.select(3)
	print("  selected id = ", opt.get_selected_id(), ", item count ", opt.item_count, " (the separator counts)")
	quit()
```

```ini
; file: widgets/project.godot
config_version=5

[application]
config/name="G09 Widgets"

[display]

window/stretch/mode="canvas_items"
```

```console
$ godot --headless --no-header --path widgets --script buttons.gd
press() on 'High':
  group: High selected
press() on 'Low':
  group: Low selected
pressed button in group: Low
vsync set_pressed_no_signal(true) (no signal):
vsync press():
  vsync toggled -> false
Ctrl+S from the keyboard:
  save pressed
option: select(3) from code emits nothing, the user picking it does:
  selected id = 30, item count 4 (the separator counts)
```

`press()` on a toggle button toggles it: `set_pressed_no_signal(true)` had silently turned V-Sync on, so `press()` turned it off and emitted `toggled(false)`. Two more details are worth repeating. `ButtonGroup` buttons emit `toggled` for the button that was released too, and the group emits `pressed(button)`; listen to the group, not to each button. `OptionButton.select()` and `set_pressed_no_signal()` do not emit signals, which is exactly what you want when filling a settings screen from saved values.

## 14. Label and automatic font size

`Label` displays plain text (one font, one size, one color; for mixed styles use `RichTextLabel`). The properties you will use:

- `horizontal_alignment`, `vertical_alignment` (`HORIZONTAL_ALIGNMENT_FILL` justifies).
- `autowrap_mode`: `AUTOWRAP_OFF` (default: one line per `\n`, the label grows to fit), `AUTOWRAP_ARBITRARY` (break anywhere), `AUTOWRAP_WORD`, `AUTOWRAP_WORD_SMART` (words, but break long words if needed). **A wrapping label has no natural width**: give it a width (anchors, a container that expands it, or `custom_minimum_size.x`), otherwise it becomes one character wide and very tall.
- `text_overrun_behavior`: what to do when text does not fit and wrapping is off: `OVERRUN_NO_TRIMMING`, `OVERRUN_TRIM_CHAR`, `OVERRUN_TRIM_WORD`, `OVERRUN_TRIM_ELLIPSIS`, `OVERRUN_TRIM_WORD_ELLIPSIS` (and `..._FORCE` variants). Overrun makes the label's minimum width shrink, so it can be squeezed by containers.
- `clip_text`, `max_lines_visible`, `lines_skipped`, `uppercase`, `tab_stops`, `paragraph_separator`.
- `visible_characters` / `visible_ratio` with `visible_characters_behavior` (`VC_CHARS_BEFORE_SHAPING`, `VC_CHARS_AFTER_SHAPING`, `VC_GLYPHS_AUTO`, `VC_GLYPHS_LTR`, `VC_GLYPHS_RTL`): the typewriter effect. With `VC_CHARS_AFTER_SHAPING` (default) the text is laid out in full first, so words do not jump to the next line while they are being typed.
- `label_settings`: a shareable `LabelSettings` resource (font, size, color, outline, shadow, line spacing) that replaces the theme items when set.
- `text_direction`, `language` and `structured_text_bidi_override` for bidirectional text (section 28).

**New in 4.8: automatic font size.** `resize_font_to_fit = true` makes the label pick **the largest font size between `minimum_font_size` (default 10) and `maximum_font_size` (default 60) at which the text fits** in the label's current rectangle without being cut. `get_rendered_font_size()` returns the size actually used (or the theme font size when the feature is off). `minimum_font_size` also defines the label's minimum height, so containers still have a sensible minimum. It works with autowrap (more lines, smaller font) and `RichTextLabel` has the same three properties. Use it for titles and buttons whose text length changes with the language: German and Finnish texts are often 30-40% longer than English.

```gdscript
# file: widgets/label_autosize.gd
extends SceneTree

func _init() -> void:
	var l := Label.new()
	l.size = Vector2(200, 40)
	l.resize_font_to_fit = true
	root.add_child(l)
	for t: String in ["OK", "Settings", "Einstellungen speichern", "This text is far too long to ever fit in two hundred pixels"]:
		l.text = t
		await process_frame
		print("%-62s rendered size %2d" % ['"%s"' % t, l.get_rendered_font_size()])
	print("label min size with minimum_font_size 10: ", l.get_combined_minimum_size())

	l.autowrap_mode = TextServer.AUTOWRAP_WORD_SMART
	await process_frame
	print("same text, autowrap: size %d on %d lines" % [l.get_rendered_font_size(), l.get_line_count()])

	l.size = Vector2(400, 120)
	await process_frame
	print("label 400x120:       size %d on %d lines" % [l.get_rendered_font_size(), l.get_line_count()])
	l.maximum_font_size = 20
	await process_frame
	print("maximum_font_size 20: size %d" % l.get_rendered_font_size())

	l.resize_font_to_fit = false
	print("feature off: get_rendered_font_size() = theme size %d" % l.get_rendered_font_size())

	# The typewriter effect.
	l.text = "Hello, traveller."
	l.visible_characters = 0
	var shown: PackedStringArray = []
	for i: int in range(0, l.get_total_character_count() + 1, 6):
		l.visible_characters = i
		shown.append('"%s"' % l.text.substr(0, l.visible_characters))
	print("typing: ", ", ".join(shown))

	var trim := Label.new()
	trim.text = "A rather long button caption"
	trim.text_overrun_behavior = TextServer.OVERRUN_TRIM_ELLIPSIS
	trim.size = Vector2(120, 23)
	root.add_child(trim)
	await process_frame
	print("ellipsis label min width %d (without overrun: %d)" % [trim.get_combined_minimum_size().x,
		ThemeDB.fallback_font.get_string_size(trim.text, HORIZONTAL_ALIGNMENT_LEFT, -1, 16).x])
	quit()
```

```console
$ godot --headless --no-header --path widgets --script label_autosize.gd
"OK"                                                           rendered size 29
"Settings"                                                     rendered size 29
"Einstellungen speichern"                                      rendered size 17
"This text is far too long to ever fit in two hundred pixels"  rendered size 10
label min size with minimum_font_size 10: (1.0, 14.0)
same text, autowrap: size 13 on 2 lines
label 400x120:       size 28 on 2 lines
maximum_font_size 20: size 20
feature off: get_rendered_font_size() = theme size 16
typing: "", "Hello,", "Hello, trave"
ellipsis label min width 1 (without overrun: 220)
```

Before 4.8 people did this with a loop that decreased the font size override until `get_minimum_size()` fit, which caused a layout pass per step; the built-in version is cheaper and also works in the editor preview.

## 15. RichTextLabel and BBCode

`RichTextLabel` displays formatted text: mixed fonts, colors, sizes, images, tables, lists, links and animated effects. Set `bbcode_enabled = true` and write **BBCode** in `text`, or build the content with the push/pop API (`push_bold()`, `push_color()`, `add_text()`, `add_image()`, `pop()`), which is faster for large logs and avoids escaping problems.

Tags you will use (all close with `[/tag]`):

| Tag | Effect |
|---|---|
| `[b]`, `[i]`, `[u]`, `[s]`, `[code]` | bold, italics, underline, strikethrough, monospace font |
| `[color=#ff0]`, `[bgcolor=…]`, `[fgcolor=…]`, `[outline_size=2]`, `[outline_color=…]` | colors and outlines |
| `[font_size=24]`, `[font=res://f.tres]`, `[font name=… size=…]` | fonts |
| `[center]`, `[right]`, `[fill]`, `[indent]`, `[p align=… direction=rtl]` | paragraphs |
| `[url]…[/url]`, `[url=data]…[/url]` | a clickable *meta*: emits `meta_clicked(meta)`; also `meta_hover_started/ended` |
| `[hint=text]…[/hint]` | tooltip on a span |
| `[img]res://icon.svg[/img]`, `[img width=32 height=32 region=…]` | inline images |
| `[table=3]` + `[cell]…[/cell]` | tables (cells can have `expand`, `border`, `bg`, `padding`) |
| `[ul]`, `[ol type=1]` | bulleted and numbered lists |
| `[wave]`, `[shake]`, `[tornado]`, `[fade]`, `[rainbow]`, `[pulse]` | built-in animated effects |
| `[lb]`, `[rb]` | literal `[` and `]` |
| `[ot_features=tnum=1]`, `[lang=ar]`, `[dropcap]` | OpenType features, language, drop caps |
| `[your_tag param=1]` | a custom `RichTextEffect` |

Useful properties and methods: `fit_content` (grow to the content height; otherwise a `RichTextLabel` has no natural height and should be given one), `scroll_active`, `scroll_following` (stick to the bottom: chat and logs), `selection_enabled`, `context_menu_enabled`, `threaded` (lay out long texts in a background thread; the `finished` signal tells you when done), `get_parsed_text()` (the text without tags), `get_content_height()`, `get_total_character_count()`, `visible_characters` and `visible_ratio`, `append_text()` (add BBCode to the end without re-parsing everything), and the same `resize_font_to_fit` / `minimum_font_size` / `maximum_font_size` / `get_rendered_font_size()` as `Label` (**new in 4.8**; with BBCode, explicit `[font_size]` spans are scaled together with the base size).

**New in 4.8: `resource_access_flags`.** BBCode can load files (`[img]`, `[font]`). If BBCode comes from players (chat, user-created levels, mods), a tag could make the game read arbitrary files. `resource_access_flags` is a bit mask of where loading is allowed: `RESOURCE_ACCESS_RESOURCES` (1, `res://`), `RESOURCE_ACCESS_USERDATA` (2, `user://`), `RESOURCE_ACCESS_FILESYSTEM` (4, absolute paths), `RESOURCE_ACCESS_PIPE` (8, `pipe://`), `RESOURCE_ACCESS_NETWORK` (16, network shares). The default is 3 (`res://` and `user://`). For untrusted text, set it to 0 or to `RESOURCE_ACCESS_RESOURCES` only, and still escape the text yourself (replace `[` with `[lb]`) so players cannot inject tags at all.

### A custom effect

A **`RichTextEffect`** is a resource with a `bbcode` name and `_process_custom_fx(char_fx)`, called for every visible glyph every frame. `char_fx` (`CharFXTransform`) gives the glyph's `range`, `relative_index`, `elapsed_time`, `env` (the tag parameters) and lets you change `offset`, `color`, `visible`, `transform`, even `glyph_index`. Register effects in `custom_effects`.

```gdscript
# file: widgets/rich_text.gd
extends SceneTree

class GhostEffect extends RichTextEffect:
	## [ghost freq=2.0]text[/ghost]: letters fade in and out one after another.
	var bbcode := "ghost"
	func _process_custom_fx(fx: CharFXTransform) -> bool:
		var freq: float = fx.env.get("freq", 1.0)
		fx.color.a = 0.5 + 0.5 * sin(fx.elapsed_time * freq + fx.relative_index)
		return true   # true = the glyph was processed

func _init() -> void:
	var rtl := RichTextLabel.new()
	rtl.bbcode_enabled = true
	rtl.fit_content = true
	rtl.size = Vector2(400, 0)
	rtl.custom_effects = [GhostEffect.new()]
	rtl.text = "[b]Quest:[/b] talk to [color=#7cf][url=npc:42]the blacksmith[/url][/color].\n" \
		+ "[ghost freq=3]Something is watching.[/ghost]\n" \
		+ "[table=2][cell]Gold[/cell][cell][right]120[/right][/cell][cell]Gems[/cell][cell][right]3[/right][/cell][/table]\n" \
		+ "[ul]Find the key\nOpen the gate[/ul]"
	rtl.meta_clicked.connect(func(meta: Variant) -> void: print("meta_clicked: ", meta))
	root.add_child(rtl)
	await process_frame
	print("parsed text:\n", rtl.get_parsed_text())
	print("content height %d, characters %d" % [rtl.get_content_height(), rtl.get_total_character_count()])

	# The push/pop API builds the same kind of content without parsing BBCode.
	var log := RichTextLabel.new()
	log.scroll_following = true
	log.size = Vector2(400, 100)
	root.add_child(log)
	log.push_color(Color.ORANGE)
	log.push_bold()
	log.add_text("[System]")     # added as plain text: the brackets are not a tag
	log.pop()
	log.pop()
	log.add_text(" Player joined.\n")
	print("push/pop parsed: ", log.get_parsed_text().strip_edges())

	# Untrusted BBCode: escape it, and limit resource access.
	var chat_message := "hi [img]/etc/passwd[/img] [color=red]red[/color]"
	var safe := RichTextLabel.new()
	safe.bbcode_enabled = true
	safe.resource_access_flags = RichTextLabel.RESOURCE_ACCESS_RESOURCES
	safe.text = chat_message.replace("[", "[lb]")
	root.add_child(safe)
	print("escaped chat shows literally: ", safe.get_parsed_text())
	print("resource_access_flags default = ", rtl.resource_access_flags)
	quit()
```

```console
$ godot --headless --no-header --path widgets --script rich_text.gd
parsed text:
Quest: talk to the blacksmith.
Something is watching.
Gold120Gems3
	Find the key
Open the gate

content height 144, characters 94
push/pop parsed: [System] Player joined.
escaped chat shows literally: hi [img]/etc/passwd[/img] [color=red]red[/color]
resource_access_flags default = 3
```

Without escaping, the same chat message would try to load `/etc/passwd` as an image; with the default flags that is refused with `WARNING: Attempting to open resource "/etc/passwd" outside allowed location set.`, and with `RESOURCE_ACCESS_RESOURCES` only, `user://` would be refused too.

## 16. Text input: LineEdit, TextEdit and CodeEdit

**`LineEdit`** is a single-line field. Main properties: `text`, `placeholder_text`, `max_length`, `secret` (passwords) and `secret_character`, `editable`, `clear_button_enabled`, `select_all_on_focus`, `expand_to_text_length`, `virtual_keyboard_type` (on phones: `KEYBOARD_TYPE_NUMBER`, `KEYBOARD_TYPE_EMAIL_ADDRESS`, …), `keep_editing_on_text_submit`, `right_icon`. Signals: `text_changed(new_text)`, `text_submitted(text)` (Enter), `text_change_rejected` (over `max_length`), `editing_toggled`. Since 4.4, a `LineEdit` must be in *editing mode* to receive typed text: clicking it or pressing Enter on it starts editing (`edit()`, `unedit()`, `is_editing()`), so gamepad users can navigate through text fields without typing into them.

**`TextEdit`** is a multi-line editor: `text`, `wrap_mode`, `scroll_fit_content_height`, `placeholder_text`, carets (`get_caret_line()`, multiple carets), selection, undo/redo (`undo()`, `redo()`, `begin_complex_operation()`), search (`search()`), `syntax_highlighter`, minimap, gutters. **`CodeEdit`** extends it for code: line numbers, folding, auto indent, brace completion, breakpoints/bookmarks gutters, and **code completion**.

Syntax highlighting is a separate resource: `CodeHighlighter` (keywords, member variables, regions like strings and comments, numbers, function names, symbols, each with a color) or your own `SyntaxHighlighter` subclass that implements `_get_line_syntax_highlighting(line)`, returning a dictionary *column → {"color": Color}*.

Code completion works by request: the editor emits `code_completion_requested` (when the user types or presses Ctrl+Space), your code adds options with `add_code_completion_option(kind, display, insert_text, color, icon)` and calls `update_code_completion_options(force)`. `code_completion_prefixes` lists characters that trigger it automatically (like `.`).

```gdscript
# file: widgets/text_edit.gd
extends SceneTree

func _init() -> void:
	var name_field := LineEdit.new()
	name_field.max_length = 8
	name_field.placeholder_text = "Your name"
	name_field.text_changed.connect(func(t: String) -> void: print("  text_changed: ", t))
	name_field.text_change_rejected.connect(func(t: String) -> void: print("  rejected: '", t, "'"))
	name_field.text_submitted.connect(func(t: String) -> void: print("  submitted: ", t))
	root.add_child(name_field)
	await process_frame
	name_field.grab_focus()
	name_field.edit()
	for ch: String in "Ada Lovelace":
		var k := InputEventKey.new()
		k.unicode = ch.unicode_at(0)
		k.keycode = OS.find_keycode_from_string(ch) if ch != " " else KEY_SPACE
		k.pressed = true
		root.push_input(k)
	print("field text after typing 12 characters with max_length 8: '%s'" % name_field.text)
	var enter := InputEventKey.new()
	enter.keycode = KEY_ENTER
	enter.pressed = true
	root.push_input(enter)

	var code := CodeEdit.new()
	code.gutters_draw_line_numbers = true
	code.code_completion_enabled = true
	code.code_completion_prefixes = ["."]
	var hl := CodeHighlighter.new()
	hl.number_color = Color.ORANGE
	hl.symbol_color = Color.GRAY
	hl.function_color = Color.CYAN
	hl.add_keyword_color("func", Color.RED)
	hl.add_keyword_color("return", Color.RED)
	hl.add_color_region("#", "", Color.GREEN, true)   # comment until end of line
	code.syntax_highlighter = hl
	code.text = "func area(r):\n\treturn 3.14 * r * r  # circle"
	root.add_child(code)
	code.code_completion_requested.connect(func() -> void:
		for word: String in ["position", "power", "print"]:
			code.add_code_completion_option(CodeEdit.KIND_FUNCTION, word, word)
		code.update_code_completion_options(true))
	await process_frame

	var spans := hl.get_line_syntax_highlighting(1)
	var line: String = code.get_line(1)
	var cols: Array = spans.keys()
	for i: int in cols.size():
		var start: int = cols[i]
		var end: int = cols[i + 1] if i + 1 < cols.size() else line.length()
		print("  line 1 cols %2d-%2d %-12s %s" % [start, end, '"%s"' % line.substr(start, end - start).replace("\t", "\\t"), (spans[start]["color"] as Color).to_html(false)])

	code.set_caret_line(1)
	code.set_caret_column(code.get_line(1).length())
	code.insert_text_at_caret("\n\tp")
	code.request_code_completion(true)
	await process_frame
	print("completion options for 'p': ", code.get_code_completion_options().map(func(o: Dictionary) -> String: return o["display_text"]))
	code.set_code_completion_selected_index(2)
	code.confirm_code_completion()
	print("after confirming: last line = '%s'" % code.get_line(code.get_line_count() - 1).replace("\t", "\\t"))
	quit()
```

```console
$ godot --headless --no-header --path widgets --script text_edit.gd
  rejected: 'l'
  rejected: 'a'
  rejected: 'c'
  rejected: 'e'
field text after typing 12 characters with max_length 8: 'Ada Love'
  submitted: Ada Love
  text_changed: Ada Love
  line 1 cols  0- 1 "\t"         bebebe
  line 1 cols  1- 7 "return"     ff0000
  line 1 cols  7- 8 " "          bebebe
  line 1 cols  8-12 "3.14"       ffa500
  line 1 cols 12-15 " * "        bebebe
  line 1 cols 15-16 "r"          dfdfdf
  line 1 cols 16-19 " * "        bebebe
  line 1 cols 19-20 "r"          dfdfdf
  line 1 cols 20-22 "  "         bebebe
  line 1 cols 22-30 "# circle"   00ff00
completion options for 'p': ["position", "power", "print"]
after confirming: last line = '\tprint'
```

Three observations. Typing past `max_length` emits `text_change_rejected` with the rejected character. `text_changed` arrived only once, *after* `text_submitted`, with the final text: for typed text, `LineEdit` sets a "dirty" flag and emits `text_changed` with a deferred call, at most once per frame, so never count on one emission per keystroke. And the completion options were filtered: only the ones matching the typed prefix `p` are listed, sorted by the editor (matching quality, then kind), and confirming replaced the prefix with the full word.

## 17. Ranges: SpinBox, sliders and progress bars

**`Range`** is the base class of everything that shows a number between limits: `min_value`, `max_value`, `step` (0 = continuous), `page` (the size of the visible part, for scroll bars), `value`, `ratio` (0..1), `exp_edit` (exponential mapping: good for volume in dB or zoom), `rounded`, `allow_greater` / `allow_lesser` (let typed values exceed the limits), signals `value_changed` and `changed`. `share(other_range)` links two ranges to the same value (a slider and a spin box).

| Class | Notes |
|---|---|
| `HSlider`, `VSlider` | `tick_count`, `ticks_on_borders`, `ticks_position`, `editable`, `scrollable`; signals `drag_started`, `drag_ended(value_changed)` |
| `SpinBox` | Number field with up/down arrows: `format` and `plural_format` (**new in 4.8**), `custom_arrow_step`, `update_on_text_changed`, `select_all_on_focus`, `get_line_edit()` |
| `ProgressBar` | `show_percentage`, `fill_mode` (begin to end, end to begin, top to bottom, bottom to top), `indeterminate` (an animated "busy" bar) |
| `TextureProgressBar` | Textures `texture_under`, `texture_progress`, `texture_over`; `fill_mode` including **radial** modes (`FILL_CLOCKWISE`, `FILL_COUNTER_CLOCKWISE`, `FILL_BILINEAR_*`), `radial_initial_angle`, `radial_fill_degrees`, nine-patch stretching. Health bars, cooldown circles. |
| `HScrollBar`, `VScrollBar` | Usually created by `ScrollContainer`; `custom_step` |

**New in 4.8: `SpinBox.format`.** Instead of the deprecated `prefix` and `suffix`, `format` is a format string applied with the `%` operator: `"%d px"`, `"%.1f %%"`, `"x%d"`. If `format_auto_translate_mode` is not disabled (it is disabled by default), the format is translated, and **`plural_format`** gives the plural form, so "1 second" / "5 seconds" work in every language through `tr_n()` (section 26). An invalid format shows `<Invalid>` and a configuration warning.

```gdscript
# file: widgets/ranges.gd
extends SceneTree

func _init() -> void:
	var spin := SpinBox.new()
	spin.min_value = 0
	spin.max_value = 60
	spin.format = "%d second"
	spin.plural_format = "%d seconds"
	root.add_child(spin)
	for v: float in [1, 5]:
		spin.value = v
		await process_frame
		print("format_auto_translate_mode DISABLED, value %d -> '%s'" % [v, spin.get_line_edit().text])
	spin.format_auto_translate_mode = Node.AUTO_TRANSLATE_MODE_ALWAYS
	for v: float in [1, 5]:
		spin.value = v
		await process_frame
		print("format_auto_translate_mode ALWAYS,   value %d -> '%s'" % [v, spin.get_line_edit().text])
	var pct := SpinBox.new()
	pct.step = 0.5
	pct.format = "%.1f %%"
	pct.value = 12.5
	root.add_child(pct)
	await process_frame
	print("percent spin box: '%s'" % pct.get_line_edit().text)

	var slider := HSlider.new()
	slider.min_value = 0.0
	slider.max_value = 1.0
	slider.step = 0.0
	root.add_child(slider)
	slider.share(pct)          # the slider and the spin box now share one value
	pct.max_value = 100.0
	slider.value = 42.0
	print("shared value: slider %.1f, spin box %.1f" % [slider.value, pct.value])

	var vol := HSlider.new()
	vol.min_value = 0.001
	vol.max_value = 1.0
	vol.step = 0.0
	vol.exp_edit = true
	root.add_child(vol)
	for r: float in [0.25, 0.5, 0.75, 1.0]:
		vol.ratio = r
		print("exp_edit: slider at %d%% of its length -> value %.3f (%.1f dB)" % [r * 100, vol.value, linear_to_db(vol.value)])
	quit()
```

```console
$ godot --headless --no-header --path widgets --script ranges.gd
format_auto_translate_mode DISABLED, value 1 -> '1 second'
format_auto_translate_mode DISABLED, value 5 -> '5 second'
format_auto_translate_mode ALWAYS,   value 1 -> '1 second'
format_auto_translate_mode ALWAYS,   value 5 -> '5 seconds'
percent spin box: '12.5 %'
shared value: slider 42.0, spin box 42.0
exp_edit: slider at 25% of its length -> value 0.006 (-45.0 dB)
exp_edit: slider at 50% of its length -> value 0.032 (-30.0 dB)
exp_edit: slider at 75% of its length -> value 0.178 (-15.0 dB)
exp_edit: slider at 100% of its length -> value 1.000 (0.0 dB)
```

With `exp_edit`, the first half of the slider covers 0.001 to 0.03: that is what a volume slider wants, because loudness is perceived logarithmically. (A common alternative is a linear slider in decibels, from -40 dB to 0 dB, mapped with `db_to_linear()`.)

## 18. Lists and trees: ItemList and Tree

**`ItemList`** is a flat list or grid of items with text and/or icons: `add_item(text, icon, selectable)`, `select_mode` (single, multi, toggle), `max_columns` (0 = as many as fit: an icon grid), `icon_mode` (`ICON_MODE_TOP` for big icons above text), `fixed_icon_size`, `same_column_width`, `auto_height`, item metadata (`set_item_metadata()`), custom colors, `sort_items_by_text()`. Signals: `item_selected`, `item_activated` (double-click / Enter), `multi_selected`, `item_clicked`, `empty_clicked`.

**`Tree`** shows hierarchical data in one or more **columns**. It is the most capable (and most complex) control: the editor's scene dock, inspector-like tables and file browsers are all `Tree`s. Concepts:

- Items are `TreeItem` objects created with `tree.create_item(parent)`. The first one is the **root**; `hide_root = true` hides it so its children look like top-level rows.
- `columns`, `column_titles_visible`, `set_column_title()`, `set_column_expand()`, `set_column_custom_minimum_width()`, `set_column_expand_ratio()`.
- Each cell has a **cell mode** (`TreeItem.set_cell_mode(column, mode)`): `CELL_MODE_STRING` (text, editable with `set_editable()`), `CELL_MODE_CHECK` (a checkbox; `propagate_check()` updates parents and children), `CELL_MODE_RANGE` (a number, or a drop-down when `set_text()` holds comma-separated options), `CELL_MODE_ICON`, `CELL_MODE_CUSTOM`.
- `set_metadata()`, `set_tooltip_text()`, `add_button()` (small icon buttons in a cell: emits `button_clicked`), `set_collapsed()`, `set_custom_color()`.
- `select_mode`: `SELECT_SINGLE`, `SELECT_ROW`, `SELECT_MULTI`. Signals: `item_selected`, `cell_selected`, `item_edited`, `item_activated`, `item_collapsed`, `button_clicked`, `multi_selected`, `check_propagated_to_item`.
- Drag and drop between rows: `drop_mode_flags` and `get_drop_section_at_position()` together with the drag-and-drop methods of section 23.
- **New in 4.8: sticky items.** The theme constant `scroll_max_sticky_items` (default 0, off) lets up to that many ancestor rows stick to the top while you scroll through their children, like sticky headers in code editors, so you always see which folder or category the visible rows belong to. The editor uses it in its own docks (editor setting *Interface ▸ Editor ▸ Appearance ▸ Max Sticky Tree Items*). Set it with `tree.add_theme_constant_override(&"scroll_max_sticky_items", 3)` or in your theme. Its effect is purely visual while scrolling, so it is not demonstrated headlessly here.

```gdscript
# file: widgets/tree.gd
extends SceneTree

func depth(item: TreeItem) -> int:
	var d := 0
	while item.get_parent():
		item = item.get_parent()
		d += 1
	return d

func _init() -> void:
	var tree := Tree.new()
	tree.columns = 3
	tree.column_titles_visible = true
	tree.hide_root = true
	tree.size = Vector2(500, 300)
	for c: int in 3:
		tree.set_column_title(c, ["Name", "Enabled", "Volume"][c])
	tree.set_column_expand(1, false)
	tree.set_column_custom_minimum_width(1, 80)
	tree.add_theme_constant_override(&"scroll_max_sticky_items", 2)   # 4.8: sticky headers
	root.add_child(tree)

	var root_item := tree.create_item()
	for group_name: String in ["Music", "Effects"]:
		var group := tree.create_item(root_item)
		group.set_text(0, group_name)
		group.set_cell_mode(1, TreeItem.CELL_MODE_CHECK)
		group.set_editable(1, true)
		for i: int in 2:
			var item := tree.create_item(group)
			item.set_text(0, "%s %d" % [group_name.trim_suffix("s"), i + 1])
			item.set_cell_mode(1, TreeItem.CELL_MODE_CHECK)
			item.set_checked(1, true)
			item.set_editable(1, true)
			item.set_cell_mode(2, TreeItem.CELL_MODE_RANGE)
			item.set_range_config(2, 0, 100, 5)
			item.set_range(2, 80)
			item.set_editable(2, true)
			item.set_metadata(0, "bus_%s_%d" % [group_name.to_lower(), i])
	tree.item_edited.connect(func() -> void:
		var it := tree.get_edited()
		print("  item_edited: %s column %d" % [it.get_text(0), tree.get_edited_column()]))
	await process_frame

	# Walk the whole tree.
	var item := root_item.get_first_child()
	while item:
		var indent := "  ".repeat(depth(item) - 1)
		print("%s%-10s checked=%s volume=%s meta=%s" % [indent, item.get_text(0), item.is_checked(1),
			item.get_range(2) if item.get_cell_mode(2) == TreeItem.CELL_MODE_RANGE else "-", item.get_metadata(0)])
		item = item.get_next_in_tree()

	# Check propagation: unchecking a group unchecks its children.
	var music := root_item.get_first_child()
	music.set_checked(1, false)
	music.propagate_check(1)
	print("after unchecking Music: children checked = ",
		music.get_children().map(func(c: TreeItem) -> bool: return c.is_checked(1)))
	music.get_first_child().set_checked(1, true)
	music.get_first_child().propagate_check(1)     # from the child: updates the parents
	print("one child checked again -> Music indeterminate: ", music.is_indeterminate(1))
	quit()
```

```console
$ godot --headless --no-header --path widgets --script tree.gd
Music      checked=false volume=- meta=<null>
  Music 1    checked=true volume=80.0 meta=bus_music_0
  Music 2    checked=true volume=80.0 meta=bus_music_1
Effects    checked=false volume=- meta=<null>
  Effect 1   checked=true volume=80.0 meta=bus_effects_0
  Effect 2   checked=true volume=80.0 meta=bus_effects_1
after unchecking Music: children checked = [false, false]
one child checked again -> Music indeterminate: true
```

`get_next_in_tree()` walks in display order (depth first); `TreeItem` has no depth property, so the helper counts parents (the hidden root counts as one). Note also that `propagate_check()` on the child set the parent to *indeterminate* (a dash in the box) when only some children are checked.

## 19. Tabs: TabBar and TabContainer

**`TabBar`** is just the row of tabs: `add_tab(title, icon)`, `current_tab`, `tab_close_display_policy` (close buttons), `drag_to_rearrange_enabled`, `tabs_rearrange_group` (drag tabs between bars), `max_tab_width`, `clip_tabs`, `tab_alignment`, per-tab `set_tab_disabled()`, `set_tab_hidden()`, `set_tab_button_icon()`, `set_tab_metadata()`. Signals `tab_changed`, `tab_selected`, `tab_clicked`, `tab_close_pressed`, `active_tab_rearranged`.

**`TabContainer`** combines a `TabBar` with a container: **each child control is a tab page**, and the tab title is the child's `name` (or `set_tab_title()`). Only the current child is visible. `tabs_position` (top/bottom), `tabs_visible`, `all_tabs_in_front`, `use_hidden_tabs_for_min_size`, `deselect_enabled`, and `get_tab_bar()` for everything else. `set_popup(popup)` adds a menu button at the end of the bar.

**New in 4.8: `tab_sizing`** on both:

| Mode | Width of each tab |
|---|---|
| `TAB_SIZING_FIT_CONTENT` (0, default) | its own content (the old behaviour) |
| `TAB_SIZING_UNIFORM` (1) | all as wide as the widest tab |
| `TAB_SIZING_JUSTIFY` (2) | own content, then stretched so the tabs fill the bar |
| `TAB_SIZING_EXPAND` (3) | equal widths filling the bar (falls back to fit-content if there is no room) |

```gdscript
# file: widgets/tabs.gd
extends SceneTree

func _init() -> void:
	var tabs := TabContainer.new()
	tabs.size = Vector2(500, 200)
	root.add_child(tabs)
	for page_name: String in ["Video", "Audio", "Controls"]:
		var page := VBoxContainer.new()
		page.name = page_name
		tabs.add_child(page)
	tabs.tab_changed.connect(func(i: int) -> void: print("  tab_changed -> %d (%s)" % [i, tabs.get_tab_title(i)]))
	await process_frame
	var bar := tabs.get_tab_bar()
	var names: Array[String] = ["FIT_CONTENT", "UNIFORM", "JUSTIFY", "EXPAND"]
	for mode: int in 4:
		tabs.tab_sizing = mode
		await process_frame
		var widths: Array[int] = []
		for i: int in bar.tab_count:
			widths.append(int(bar.get_tab_rect(i).size.x))
		print("%-12s tab widths %s (bar %d px)" % [names[mode], widths, bar.size.x])

	tabs.current_tab = 2
	print("visible pages: ", tabs.get_children().filter(func(c: Node) -> bool: return (c as Control).visible).map(func(c: Node) -> String: return c.name))
	tabs.current_tab = 0
	tabs.set_tab_disabled(1, true)
	tabs.select_next_available()
	print("from Video, select_next_available() with Audio disabled -> ", tabs.current_tab)
	print("again (no next tab): returns %s, current stays %d" % [tabs.select_next_available(), tabs.current_tab])
	quit()
```

```console
$ godot --headless --no-header --path widgets --script tabs.gd
FIT_CONTENT  tab widths [64, 65, 86] (bar 492 px)
UNIFORM      tab widths [86, 86, 86] (bar 492 px)
JUSTIFY      tab widths [147, 149, 196] (bar 492 px)
EXPAND       tab widths [164, 164, 164] (bar 492 px)
  tab_changed -> 2 (Controls)
visible pages: ["Controls"]
  tab_changed -> 0 (Video)
  tab_changed -> 2 (Controls)
from Video, select_next_available() with Audio disabled -> 2
again (no next tab): returns false, current stays 2
```

`select_next_available()` skips disabled and hidden tabs, does not wrap around, and returns `false` when there is nothing to select. Keyboard users switch tabs with Ctrl+Tab / Ctrl+Shift+Tab (`ui_focus_next`/`prev` with Ctrl are mapped for `TabContainer`), and gamepad users when the tab bar has focus.

## 20. Popups, menus and dialogs

In Godot 4, **popups and dialogs are `Window` nodes**, not controls. They have their own viewport, their own input, their own theme lookup (a `Window` has a `theme` property too), and can be either **embedded** (drawn inside the parent window, the default for games) or **native** OS windows (section 21). They are hidden until you call one of the popup methods:

| Method | Shows the window |
|---|---|
| `popup(rect)` | at a rectangle (screen/parent coordinates) |
| `popup_centered(min_size)` | centered in the parent |
| `popup_centered_ratio(0.5)` | centered, sized to a fraction of the parent |
| `popup_centered_clamped(size, fallback_ratio)` | centered, clamped to the parent |
| `popup_on_parent(rect)` | at a rect relative to the parent window |
| `popup_exclusive*(from_node, …)` | same, but exclusive: input to the parent is blocked until it closes |

The classes:

- **`Popup`**: a borderless window that closes when the user clicks outside it (`popup_hide` signal).
- **`PopupPanel`**: a `Popup` that draws a `panel` stylebox and fits its child control (custom popups, tooltips).
- **`PopupMenu`**: a menu: `add_item(label, id, accel)`, `add_check_item`, `add_radio_check_item`, `add_icon_item`, `add_shortcut(shortcut)`, `add_separator(label)`, `add_submenu_node_item(label, submenu_popup)` (submenus are other `PopupMenu` nodes), `add_multistate_item`, per-item `set_item_disabled`, `set_item_checked`, `set_item_tooltip`, `set_item_metadata`, and **new in 4.8** `set_item_indeterminate()` / `is_item_indeterminate()` (a third "partially checked" state for check items). Signals `id_pressed(id)` (use ids, not indices, which shift when you add items), `index_pressed(index)`, `id_focused`. `hide_on_item_selection`, `hide_on_checkable_item_selection`.
- **`AcceptDialog`**: a message box with an OK button: `dialog_text`, `ok_button_text`, `dialog_autowrap`, `dialog_hide_on_ok`, `dialog_close_on_escape`, `add_button(text, right, action)` (emits `custom_action(action)`), `add_cancel_button()`, `register_text_enter(line_edit)` (Enter in that field confirms). Signals `confirmed`, `canceled`. Any control added as a child becomes the dialog's content.
- **`ConfirmationDialog`**: an `AcceptDialog` with a Cancel button (`get_cancel_button()`, `cancel_button_text`).
- **`FileDialog`**: a file browser: `file_mode` (open one, open many, open folder, open any, save), `access` (`ACCESS_RESOURCES` for `res://`, `ACCESS_USERDATA` for `user://`, `ACCESS_FILESYSTEM`), `filters` (`["*.png, *.jpg ; Images"]`), `use_native_dialog` (the OS dialog on Windows, macOS, Linux with the XDG portal, Android, Web), signals `file_selected`, `files_selected`, `dir_selected`. In 4.8 more parts of it can be switched off: `drive_selector_enabled`, `filters_enabled` and `navigation_buttons_enabled` were added next to the existing `favorites_enabled`, `recent_list_enabled`, `folder_creation_enabled`, `layout_toggle_enabled`, etc.
- **`MenuBar`**: a horizontal menu bar whose **children `PopupMenu`s become its menus** (the menu title is the node name or `set_menu_title()`). `prefer_global_menu = true` (default) moves it into the macOS global menu bar.
- `MenuButton` and `OptionButton` own a `PopupMenu` (`get_popup()`).

> **4.8 documentation note.** `AcceptDialog`, `ConfirmationDialog` and `FileDialog` no longer list a `title` member of their own in 4.8: it is the inherited `Window.title`, so code using `dialog.title = "…"` works unchanged.

```gdscript
# file: widgets/popups.gd
extends SceneTree

func key_action(action: StringName) -> void:
	var e := InputEventAction.new()
	e.action = action
	e.pressed = true
	root.push_input(e)      # the main window forwards it to the focused embedded popup

func _init() -> void:
	await process_frame      # let the SceneTree finish starting before showing windows
	var ui := Control.new()
	ui.set_anchors_preset(Control.PRESET_FULL_RECT)
	root.add_child(ui)

	var menu := PopupMenu.new()
	menu.add_item("New game", 1)
	menu.add_item("Continue", 2)
	menu.set_item_disabled(1, true)
	menu.add_separator()
	menu.add_check_item("Show FPS", 3)
	menu.add_check_item("Subtitles", 4)
	menu.set_item_indeterminate(4, true)          # 4.8: a third state for check items
	var sub := PopupMenu.new()
	sub.add_radio_check_item("Easy", 10)
	sub.add_radio_check_item("Hard", 11)
	menu.add_submenu_node_item("Difficulty", sub)
	menu.id_pressed.connect(func(id: int) -> void: print("  id_pressed ", id))
	ui.add_child(menu)
	menu.popup(Rect2i(40, 40, 0, 0))
	await process_frame
	print("menu visible=%s embedded=%s size=%s items=%d" % [menu.visible, menu.is_embedded(), menu.size, menu.item_count])
	print("Subtitles indeterminate: ", menu.is_item_indeterminate(4))

	# Keyboard: down skips the disabled item and the separator.
	for i: int in 2:
		key_action(&"ui_down")
		await process_frame
		print("ui_down -> focused item %d (%s)" % [menu.get_focused_item(), menu.get_item_text(menu.get_focused_item())])
	key_action(&"ui_accept")
	await process_frame
	print("after accept: menu visible=%s" % menu.visible)

	var dialog := ConfirmationDialog.new()
	dialog.title = "Quit"
	dialog.dialog_text = "Quit to the main menu? Unsaved progress will be lost."
	dialog.ok_button_text = "Quit"
	dialog.confirmed.connect(func() -> void: print("  confirmed"))
	dialog.canceled.connect(func() -> void: print("  canceled"))
	ui.add_child(dialog)
	dialog.popup_centered()
	await process_frame
	print("dialog '%s' at %s size %s, buttons: %s / %s" % [dialog.title, dialog.position, dialog.size,
		dialog.get_ok_button().text, dialog.get_cancel_button().text])
	dialog.get_cancel_button().press()            # 4.8 BaseButton.press()
	await process_frame
	print("dialog visible after cancel: ", dialog.visible)
	quit()
```

```console
$ godot --headless --no-header --path widgets --script popups.gd
menu visible=true embedded=true size=(122, 147) items=6
Subtitles indeterminate: true
ui_down -> focused item 0 (New game)
ui_down -> focused item 3 (Show FPS)
  id_pressed 3
after accept: menu visible=false
dialog 'Quit' at (359, 274) size (433, 80), buttons: Quit / Cancel
  canceled
dialog visible after cancel: false
```

Things to notice: the popup was **embedded** (headless has no real windows, and games embed subwindows by default anyway); key events sent to the main window reach the focused embedded popup; keyboard navigation skips disabled items and separators; choosing an item emits `id_pressed` with the *id* (3) and closes the menu (check items are not toggled automatically: call `menu.toggle_item_checked(menu.get_item_index(id))` in your handler); `popup_centered()` sized the dialog to its content and centered it in the 1152×648 design area.

### Writing dialogs as scenes

For anything beyond a message, make the dialog a scene: a `ConfirmationDialog` root with a `VBoxContainer` child holding your controls. The dialog places the child above its buttons and sizes itself to fit. Call `popup_centered()` to show it and connect `confirmed`. For a modal pause menu that is *not* a separate window, a full-rect `Control` with a semi-transparent `ColorRect` (mouse filter `STOP`, to block clicks to the game) inside a `CanvasLayer` is often simpler and easier to theme and animate.

## 21. Windows, sub-windows and DisplayServer

The scene tree's root is a **`Window`** (`get_tree().root`, or `get_window()` from any node). Every `Window` is a `Viewport`: it renders its children and dispatches input to them. You can add more `Window` nodes for tool palettes, a second monitor, or popups.

**Embedded or native.** If the project setting `display/window/subwindows/embed_subwindows` is `true` (the default), child windows are **embedded**: drawn inside the main window, with Godot-drawn title bars, never leaving it. This works everywhere, including the Web and phones. If it is `false` (or `get_viewport().gui_embed_subwindows = false`), each `Window` becomes a real OS window (where the platform supports multiple windows: `DisplayServer.has_feature(DisplayServer.FEATURE_SUBWINDOWS)`). The editor uses native windows; games usually embed. `Window.is_embedded()` tells you which you got.

Window properties you will use: `title`, `position`, `size`, `min_size`, `max_size`, `mode` (`MODE_WINDOWED`, `MODE_MINIMIZED`, `MODE_MAXIMIZED`, `MODE_FULLSCREEN`, `MODE_EXCLUSIVE_FULLSCREEN`), `borderless`, `always_on_top`, `transparent`, `unresizable`, `exclusive`, `transient` (stay on top of the parent), `content_scale_*` (section 24), `wrap_controls` (grow to fit the child controls), `current_screen`. Signals: `close_requested` (**hide or free the window yourself**: Godot does not close it for you), `size_changed`, `focus_entered`/`focus_exited`, `files_dropped(files)` (drag files from the OS onto the window), `window_input`. New in 4.8: `fullscreen_shortcut_enabled` (per-window switch for the built-in fullscreen toggle described below) and `set_ime_rect()`.

**New in 4.8: built-in fullscreen toggle.** The new input action `ui_toggle_fullscreen` (Alt+Enter, or Ctrl+Cmd+F on macOS) toggles fullscreen in every project. Turn it off with `display/window/size/enable_toggle_fullscreen_shortcut = false`, for example if Alt+Enter means something else in your game.

**`DisplayServer`** is the low-level singleton behind windows: screens (`get_screen_count()`, `screen_get_size()`, `screen_get_dpi()`, `screen_get_scale()`, `screen_get_refresh_rate()`, `screen_get_usable_rect()`), window functions by id (`window_set_mode()`, `window_get_size()`…), the mouse (`mouse_set_mode()`, cursor shapes), the clipboard (`clipboard_set()`), virtual keyboards (`virtual_keyboard_show()`), native dialogs (`dialog_show()`, `file_dialog_show()`), text-to-speech (`tts_speak()`), the system theme (`is_dark_mode()`, `get_accent_color()`), display cutouts and safe areas, and new in 4.8 **toast notifications** (`send_toast_notification()` on Windows, `hide_toast_notification()`). Prefer the `Window` API in game code; use `DisplayServer` for things `Window` does not expose.

This example needs a real display server, so it runs on an X11 display instead of `--headless` (in the harness, a virtual X server; on your desktop, your own screen). It opens a small window for a moment.

```gdscript
# file: widgets/windows.gd
extends SceneTree

func _init() -> void:
	await process_frame
	print("display server: ", DisplayServer.get_name())
	print("screens: %d, screen 0: %s at %d dpi, scale %.1f" % [DisplayServer.get_screen_count(),
		DisplayServer.screen_get_size(0), DisplayServer.screen_get_dpi(0), DisplayServer.screen_get_scale(0)])
	print("safe area (screen 0): ", DisplayServer.get_display_safe_area(0))
	print("multiple OS windows supported: ", DisplayServer.has_feature(DisplayServer.FEATURE_SUBWINDOWS))

	var palette := Window.new()
	palette.title = "Tools"
	palette.size = Vector2i(200, 120)
	palette.close_requested.connect(palette.queue_free)    # nobody closes it for us
	root.add_child(palette)
	palette.popup_centered()
	await process_frame
	print("embedded child window: is_embedded=%s, OS windows: %s" % [palette.is_embedded(), DisplayServer.get_window_list()])
	palette.queue_free()
	await process_frame

	root.gui_embed_subwindows = false                      # from now on: native windows
	var native := Window.new()
	native.title = "Second window"
	native.size = Vector2i(300, 150)
	root.add_child(native)
	native.show()
	await process_frame
	print("native child window: is_embedded=%s, OS windows: %s" % [native.is_embedded(), DisplayServer.get_window_list()])
	quit()
```

```console
$ godot --no-header --path widgets --script windows.gd
display server: X11
screens: 1, screen 0: (1280, 720) at 96 dpi, scale 1.0
safe area (screen 0): [P: (0, 0), S: (1280, 720)]
multiple OS windows supported: true
embedded child window: is_embedded=true, OS windows: [0]
native child window: is_embedded=false, OS windows: [0, 1]
```

With embedding on, the child window lives inside window 0; with it off, the OS has a second window (id 1). On the Xvfb screen used for this guide the safe area is the whole 1280×720 screen; on a phone it excludes the notch and rounded corners (section 24).

## 22. Other widgets: ColorPicker, GraphEdit, VideoStreamPlayer

- **`ColorPicker`** / **`ColorPickerButton`**: a full color editor (shapes `SHAPE_HSV_RECTANGLE`, `SHAPE_HSV_WHEEL`, `SHAPE_VHS_CIRCLE`, `SHAPE_OKHSL_CIRCLE`, `SHAPE_OK_HS_RECTANGLE`, `SHAPE_OK_HL_RECTANGLE`; modes RGB, HSV, linear, OKHSL), presets (`add_preset()`), recent colors, `edit_alpha`, `edit_intensity` (HDR). Signal `color_changed`. The editor's own color picker defaults to the HSV circle since 4.8; the node's defaults are unchanged.
- **`GraphEdit`** + **`GraphNode`** + **`GraphFrame`**: the node-graph editor used by visual shaders and animation trees. A `GraphNode` is a container whose children become rows, each row with optional input/output **slots** (`set_slot(index, enable_left, type_left, color_left, enable_right, type_right, color_right)`). `GraphEdit` handles panning, zoom, minimap, selection, and emits `connection_request(from_node, from_port, to_node, to_port)`; *you* decide whether to accept it with `connect_node()`. Use it for dialogue editors, skill trees or crafting graphs inside your game or tools.
- **`TextureRect`** (an image with `stretch_mode` and `expand_mode`), **`NinePatchRect`** (a 9-slice image as a control), **`ColorRect`**, **`Panel`**, **`ReferenceRect`** (a debug outline), **`HSeparator`/`VSeparator`**, **`VideoStreamPlayer`** (plays Ogg Theora video as a control), **`SubViewportContainer`** (section 5).

```gdscript
# file: widgets/graph.gd
extends SceneTree

func _init() -> void:
	var graph := GraphEdit.new()
	graph.size = Vector2(800, 400)
	root.add_child(graph)
	for n: String in ["Start", "Choice"]:
		var node := GraphNode.new()
		node.name = n
		node.title = n
		for row: String in ["in/out", "extra"]:
			var label := Label.new()
			label.text = row
			node.add_child(label)
		node.set_slot(0, true, 0, Color.WHITE, true, 0, Color.WHITE)    # row 0: one input, one output
		graph.add_child(node)
	(graph.get_node("Choice") as GraphNode).position_offset = Vector2(250, 0)

	graph.connection_request.connect(func(from: StringName, from_port: int, to: StringName, to_port: int) -> void:
		print("connection_request %s:%d -> %s:%d, accepting" % [from, from_port, to, to_port])
		graph.connect_node(from, from_port, to, to_port))
	await process_frame
	graph.connection_request.emit(&"Start", 0, &"Choice", 0)   # what dragging a wire does
	print("connections: ", graph.get_connection_list().map(
		func(c: Dictionary) -> String: return "%s:%d->%s:%d" % [c.from_node, c.from_port, c.to_node, c.to_port]))
	print("Start ports: in %d, out %d" % [(graph.get_node("Start") as GraphNode).get_input_port_count(),
		(graph.get_node("Start") as GraphNode).get_output_port_count()])
	quit()
```

```console
$ godot --headless --no-header --path widgets --script graph.gd
connection_request Start:0 -> Choice:0, accepting
connections: ["Start:0->Choice:0"]
Start ports: in 1, out 1
```

## 23. Tooltips and drag and drop

### Tooltips

Set `tooltip_text` on any control and a tooltip appears after the mouse rests on it for `gui/timers/tooltip_delay_sec` seconds (0.5 by default). The default tooltip is a `PopupPanel` (theme type `TooltipPanel`) with a `Label` (type variation `TooltipLabel`), so you can restyle it in your theme. Three levels of customization:

1. `tooltip_text` and `tooltip_auto_translate_mode` (tooltips are translated like other text).
2. Override **`_get_tooltip(at_position)`** to return different text for different parts of the control (a grid of items, a map).
3. Override **`_make_custom_tooltip(for_text)`** to return any `Control` as the tooltip content (an item card with an icon, stats and colors). Godot frees it when the tooltip hides. Return `null` to use the default.

`Tree`, `ItemList`, `TabBar` and `PopupMenu` have per-item tooltips. Tooltips need a mouse: on touch screens and gamepads, show the same information in a focus-driven panel.

### Drag and drop

Godot's GUI has drag and drop between controls built in. Three virtual methods do all the work:

- **`_get_drag_data(at_position) -> Variant`** on the source: called when the user starts dragging (presses and moves a few pixels). Return the data (anything: a `Dictionary`, a resource, a node reference) or `null` to refuse. Call `set_drag_preview(control)` to show something under the mouse.
- **`_can_drop_data(at_position, data) -> bool`** on every control the mouse passes over: return `true` if this control accepts that data (the cursor changes accordingly).
- **`_drop_data(at_position, data)`** on the target when the user releases over it.

`force_drag(data, preview)` starts a drag from code (for example from a long press), `get_viewport().gui_is_dragging()` and `gui_get_drag_data()` tell you about the current drag, and the notifications `NOTIFICATION_DRAG_BEGIN` / `NOTIFICATION_DRAG_END` (plus `gui_is_drag_successful()`) let every control react, for example to highlight valid targets. If a script is not attached to the source or the target, `set_drag_forwarding(drag_func, can_drop_func, drop_func)` lets another object handle these calls, which is how you implement drag and drop for a grid of plain `TextureRect`s from one parent script.

The example builds an inventory: slots that can hold an item name, drag from one slot to another (with a swap), and a slot that only accepts potions. It drives the mouse with real input events, then also shows a custom tooltip.

```gdscript
# file: widgets/inventory_slot.gd
class_name InventorySlot
extends PanelContainer
## One inventory slot. Holds an item name and supports drag and drop and a rich tooltip.

@export var item: String = "":
	set(value):
		item = value
		if is_node_ready():
			_label.text = item if item else "-"
@export var only_potions: bool = false

var _label := Label.new()


func _ready() -> void:
	custom_minimum_size = Vector2(80, 40)
	_label.text = item if item else "-"
	add_child(_label)
	tooltip_text = "slot"     # any non-empty text enables the tooltip machinery


func _get_drag_data(_at_position: Vector2) -> Variant:
	if item.is_empty():
		return null
	var preview := Label.new()
	preview.text = item
	set_drag_preview(preview)
	print("  drag started from %s with '%s'" % [name, item])
	return {"item": item, "from": self}


func _can_drop_data(_at_position: Vector2, data: Variant) -> bool:
	var ok: bool = data is Dictionary and data.has("item") and data["from"] != self \
		and (not only_potions or (data["item"] as String).ends_with("potion"))
	return ok


func _drop_data(_at_position: Vector2, data: Variant) -> void:
	var source: InventorySlot = data["from"]
	source.item = item                 # swap
	item = data["item"]
	print("  dropped '%s' on %s" % [item, name])


func _make_custom_tooltip(_for_text: String) -> Object:
	if item.is_empty():
		return null
	var card := VBoxContainer.new()
	var title := Label.new()
	title.text = item.capitalize()
	title.theme_type_variation = &"HeaderMedium"
	card.add_child(title)
	var desc := Label.new()
	desc.text = "Weight 1.0  ·  Value 25"
	card.add_child(desc)
	return card
```

```gdscript
# file: widgets/inventory_test.gd
extends SceneTree

var last_pos := Vector2.ZERO

func mouse(type: String, at: Vector2, pressed: bool = false) -> void:
	var e: InputEvent
	if type == "move":
		var m := InputEventMouseMotion.new()
		m.position = at
		m.relative = at - last_pos     # the drag threshold adds up relative motion
		last_pos = at
		m.button_mask = MOUSE_BUTTON_MASK_LEFT if pressed else 0
		e = m
	else:
		var b := InputEventMouseButton.new()
		b.button_index = MOUSE_BUTTON_LEFT
		b.position = at
		b.pressed = pressed
		e = b
	root.push_input(e, true)
	await process_frame

func drag(from: Control, to: Control) -> void:
	var a := from.get_global_rect().get_center()
	var b := to.get_global_rect().get_center()
	await mouse("move", a)
	await mouse("button", a, true)
	for i: int in range(1, 6):                     # move in steps, button held
		await mouse("move", a.lerp(b, i / 5.0), true)
	await mouse("button", b, false)

func contents(slots: Array[InventorySlot]) -> String:
	return " ".join(slots.map(func(s: InventorySlot) -> String: return "[%s]" % (s.item if s.item else "-")))

func _init() -> void:
	var ui := HBoxContainer.new()
	root.add_child(ui)
	var slots: Array[InventorySlot] = []
	for i: int in 3:
		var s := InventorySlot.new()
		s.name = "Slot%d" % i
		ui.add_child(s)
		slots.append(s)
	slots[0].item = "sword"
	slots[1].item = "red potion"
	slots[2].only_potions = true
	slots[2].name = "PotionBelt"
	await process_frame
	print("start:          ", contents(slots))
	print("drag sword -> PotionBelt:")
	await drag(slots[0], slots[2])
	print("  drag successful: ", root.gui_is_drag_successful())
	print("after:          ", contents(slots))
	print("drag red potion -> PotionBelt:")
	await drag(slots[1], slots[2])
	print("after:          ", contents(slots))
	print("drag sword -> Slot1:")
	await drag(slots[0], slots[1])
	print("after:          ", contents(slots))

	# Tooltip: rest the mouse over Slot1 for longer than tooltip_delay_sec.
	await mouse("move", slots[1].get_global_rect().get_center())
	await create_timer(0.8).timeout
	for popup: Node in root.find_children("*", "PopupPanel", true, false):
		var texts: Array = popup.find_children("*", "Label", true, false).map(func(l: Node) -> String: return (l as Label).text)
		print("tooltip popup under %s, visible=%s, labels %s" % [popup.get_parent().name, (popup as Window).visible, texts])
	quit()
```

```console
$ (godot --headless --no-header --path widgets --import; true) >/dev/null 2>&1
$ godot --headless --no-header --path widgets --script inventory_test.gd
start:          [sword] [red potion] [-]
drag sword -> PotionBelt:
  drag started from Slot0 with 'sword'
  drag successful: false
after:          [sword] [red potion] [-]
drag red potion -> PotionBelt:
  drag started from Slot1 with 'red potion'
  dropped 'red potion' on PotionBelt
after:          [sword] [-] [red potion]
drag sword -> Slot1:
  drag started from Slot0 with 'sword'
  dropped 'sword' on Slot1
after:          [-] [sword] [red potion]
tooltip popup under Slot1, visible=true, labels ["Sword", "Weight 1.0  ·  Value 25"]
```

The drag only starts after the mouse moved a few pixels with the button held (so clicks are not drags); the potion belt refused the sword because `_can_drop_data()` returned `false`, so nothing was dropped and `gui_is_drag_successful()` is `false`; the potion was accepted; the sword moved to the now empty Slot1 (on an occupied slot, `_drop_data()` would swap the two items). The last line is the custom tooltip: the `VBoxContainer` from `_make_custom_tooltip()` inside the tooltip popup.

## 24. Multiple resolutions, DPI and safe areas

A UI must work on screens of different sizes, aspect ratios and pixel densities. Godot's answer is to **design at one base size and let the engine scale**, with anchors and containers handling different aspect ratios. The project settings under *Display ▸ Window*:

- **`display/window/size/viewport_width` / `viewport_height`**: the *base size* you design for (1152×648 by default; 1920×1080 or 1280×720 are common choices).
- **`display/window/stretch/mode`**:
  - `disabled` (default): no scaling. The UI is laid out at the window's real pixel size; bigger windows show more space, and nothing gets bigger on high-DPI screens. Fine for tools.
  - `canvas_items`: the base size is scaled to the window, but 2D is **rendered at the window's full resolution**. Text and vector shapes stay crisp at any size. **The usual choice for UI-heavy and non-pixel-art games.**
  - `viewport`: the scene is rendered at the base size into a texture, then the texture is scaled. Pixel-perfect for pixel art, blurry or blocky for text. ([guide 05](05-2d.md) covers pixel art.)
- **`display/window/stretch/aspect`**: what happens when the window's aspect ratio differs from the base one: `ignore` (stretch, distorts), `keep` (black bars), `keep_width` / `keep_height` (bars on one axis only, more space on the other), `expand` (no bars: the visible area grows on one axis; anchors then place the UI). For UIs, `expand` plus anchors is the most flexible: on a 21:9 monitor, the HUD corners move to the real corners.
- **`display/window/stretch/scale`**: an extra factor (for a "UI scale" option) and `stretch/scale_mode` (`fractional` or `integer`, the latter for pixel art).

At runtime, the same knobs are `Window` properties: `content_scale_mode`, `content_scale_aspect`, `content_scale_size` and **`content_scale_factor`**. Changing `get_window().content_scale_factor` is the standard way to offer a "UI size" setting or to adapt to high-DPI screens: multiply by `DisplayServer.screen_get_scale()` (macOS, Wayland, Android, iOS report 2.0 on high-DPI screens) or derive it from `screen_get_dpi()`.

The example runs the same project in windows of different sizes and prints what the UI sees. It needs real windows, so it runs on X11 (the virtual screen is 1280×720).

```ini
; file: scaling/project.godot
config_version=5

[application]
config/name="G09 Scaling"

[display]

window/size/viewport_width=1280
window/size/viewport_height=720
window/stretch/mode="canvas_items"
window/stretch/aspect="expand"
```

```gdscript
# file: scaling/probe.gd
extends SceneTree

func _init() -> void:
	var hud := Control.new()
	hud.set_anchors_preset(Control.PRESET_FULL_RECT)
	root.add_child(hud)
	var corner := Button.new()
	corner.text = "Menu"
	hud.add_child(corner)
	corner.set_anchors_and_offsets_preset(Control.PRESET_TOP_RIGHT, Control.PRESET_MODE_MINSIZE, 16)
	await process_frame
	await process_frame
	var win := root
	print("window %s  mode=%s aspect=%s  factor %.2f" % [win.size, ["disabled", "canvas_items", "viewport"][win.content_scale_mode],
		["ignore", "keep", "keep_width", "keep_height", "expand"][win.content_scale_aspect], win.content_scale_factor])
	print("  UI coordinates: visible rect %s, HUD %s, Menu button at x=%d" % [root.get_visible_rect().size, hud.size, corner.position.x])
	win.content_scale_factor = 1.5                      # a "UI scale" setting
	await process_frame
	await process_frame
	print("  content_scale_factor 1.5: visible rect %s, Menu button at x=%d" % [root.get_visible_rect().size, corner.position.x])
	quit()
```

```console
$ godot --no-header --path scaling --resolution 1280x720 --script probe.gd
window (1280, 720)  mode=canvas_items aspect=expand  factor 1.00
  UI coordinates: visible rect (1280.0, 720.0), HUD (1280.0, 720.0), Menu button at x=1211
  content_scale_factor 1.5: visible rect (853.3333, 480.0), Menu button at x=784
$ godot --no-header --path scaling --resolution 960x720 --script probe.gd
window (960, 720)  mode=canvas_items aspect=expand  factor 1.00
  UI coordinates: visible rect (1280.0, 960.0), HUD (1280.0, 960.0), Menu button at x=1211
  content_scale_factor 1.5: visible rect (853.3333, 640.0), Menu button at x=784
$ godot --no-header --path scaling --resolution 640x360 --script probe.gd
window (640, 360)  mode=canvas_items aspect=expand  factor 1.00
  UI coordinates: visible rect (1280.0, 720.0), HUD (1280.0, 720.0), Menu button at x=1211
  content_scale_factor 1.5: visible rect (853.3333, 480.0), Menu button at x=784
```

Read it like this. At 1280×720 the window is the base size. At 960×720 (4:3), the scale is the one that makes the base size fit (960 / 1280 = 0.75), and `expand` gives the leftover space to the other axis: the UI coordinate space becomes 1280×960 instead of showing black bars, and the anchored "Menu" button stays in the top-right corner. At 640×360 everything is scaled by 0.5 but the UI still sees 1280×720, so your layout code never changes. `content_scale_factor = 1.5` makes everything 1.5 times bigger by shrinking the UI coordinate space (1280×720 becomes 853×480): that is a UI-scale option in one line.

### High DPI

On a 4K laptop screen at 200% scaling, a 1152×648 window is tiny unless the game scales. Options:

- Enable **`display/window/dpi/allow_hidpi`** (on by default) so the window is not upscaled blurrily by the OS, then set `content_scale_factor` from `DisplayServer.screen_get_scale()` (reliable on macOS, Wayland, Android and iOS) or from DPI (`screen_get_dpi() / 96.0`, useful on Windows and X11).
- With `canvas_items` stretch, a bigger window already means bigger UI, so many games need nothing else.
- Use vector icons (SVG imported at a higher scale, or `TextureRect` with `expand_mode`) and dynamic fonts; bitmap fonts and small icons are what look bad when scaled.

### Safe areas on phones

Phones have notches, camera holes and rounded corners. `DisplayServer.get_display_safe_area()` returns the rectangle (in screen pixels) where nothing is hidden, and `DisplayServer.get_display_cutouts()` the cutout rectangles. **New in 4.8: both take an optional `screen` parameter** (default: the screen of the main window), which matters on foldables and multi-screen devices, and `DisplayServer.orientation_changed` now passes a `DisplayServer.SensorOrientation` value. Apply the safe area to a `MarginContainer` that wraps your HUD:

```gdscript
# file: scaling/safe_area_margins.gd
class_name SafeAreaMargins
extends MarginContainer
## Keeps its children inside the phone's safe area (notch, rounded corners, home bar).

func _ready() -> void:
	get_viewport().size_changed.connect(_apply)
	_apply()


func _apply() -> void:
	var window := get_window()
	var safe: Rect2i = DisplayServer.get_display_safe_area(window.current_screen)
	var screen_size: Vector2i = DisplayServer.screen_get_size(window.current_screen)
	if safe.size == Vector2i.ZERO or screen_size == Vector2i.ZERO:
		return   # headless or unsupported
	# Convert from screen pixels to UI coordinates (the stretch transform).
	var to_ui: float = get_viewport_rect().size.x / float(window.size.x)
	var left: float = (safe.position.x - window.position.x) * to_ui
	var top: float = (safe.position.y - window.position.y) * to_ui
	var right: float = (window.position.x + window.size.x - safe.end.x) * to_ui
	var bottom: float = (window.position.y + window.size.y - safe.end.y) * to_ui
	add_theme_constant_override(&"margin_left", maxi(0, int(left)))
	add_theme_constant_override(&"margin_top", maxi(0, int(top)))
	add_theme_constant_override(&"margin_right", maxi(0, int(right)))
	add_theme_constant_override(&"margin_bottom", maxi(0, int(bottom)))
```

```gdscript
# file: scaling/safe_test.gd
extends SceneTree

func _init() -> void:
	var m := SafeAreaMargins.new()
	m.set_anchors_preset(Control.PRESET_FULL_RECT)
	root.add_child(m)
	await process_frame
	print("safe area: ", DisplayServer.get_display_safe_area(root.current_screen))
	print("margins: ", ["left", "top", "right", "bottom"].map(func(s: String) -> int: return m.get_theme_constant("margin_" + s)))
	quit()
```

```console
$ (godot --headless --no-header --path scaling --import; true) >/dev/null 2>&1
$ godot --no-header --path scaling --resolution 1280x720 --script safe_test.gd
safe area: [P: (0, 0), S: (1280, 720)]
margins: [0, 0, 0, 0]
```

On a desktop the safe area is the whole screen, so the margins are 0 (a fullscreen game on a phone with a notch would get a non-zero top or left margin). This was not tested on a phone here; the same code runs unchanged on Android and iOS, where the safe area is meaningful. Also mind `display/window/handheld/orientation` and test both orientations if you allow rotation.

## 25. Localization basics: `tr()`, TranslationServer and CSV

### How translation works in Godot

1. Your code and scenes contain **source strings**: either plain English ("Settings") or **keys** ("MENU_SETTINGS"). Both styles work; keys are stable when the English text changes, plain English is readable in code and is the norm with gettext.
2. **`Translation`** resources map source strings to translated strings for one locale. They come from **CSV** files (imported into one `.translation` file per language) or from **gettext** `.po` / `.mo` files (loaded directly).
3. The project setting **`internationalization/locale/translations`** (*Project Settings ▸ Localization ▸ Translations*) lists the translation files loaded at startup. `TranslationServer.add_translation()` adds more at runtime (DLC, mods).
4. **`TranslationServer.set_locale("it")`** selects the language. At startup the locale is the OS locale (`OS.get_locale()`), or `internationalization/locale/test` if set (handy for testing), or the `--language` command-line option.
5. Text is translated by **`tr(message, context)`** and **`tr_n(singular, plural, n, context)`** (methods of every `Object`), and automatically by controls (section 27).

When no translation matches, `tr()` returns the source string unchanged. Locale matching is fuzzy: with `it_CH` (Italian, Switzerland) selected and only an `it` translation available, `it` is used; `compare_locales()` scores how well two locales match. If the selected language has no translation for a string, the **fallback locale** (`internationalization/locale/fallback`, default `en`) is tried.

### CSV translations

A translation CSV has one row per string and one column per language. The first header cell is ignored (`keys` by convention); the other header cells are locale codes. Columns whose name starts with `?` are special: **`?context`** gives a context per row (verified in 4.8; plural forms are better done with gettext). Quote cells that contain commas. The importer (Import dock: *CSV Translation*) creates `strings.en.translation`, `strings.it.translation`, … next to the CSV, and adds them to the project's translation list when you import in the editor.

The CSV below is shown in a block whose first line is the file marker used by this guide; the console command strips that line, because a CSV cannot contain comments.

```text
# file: l10n/strings.csv.txt
keys,?context,en,it,de
MENU_PLAY,,Play,Gioca,Spielen
MENU_SETTINGS,,Settings,Impostazioni,Einstellungen
MENU_QUIT,,Quit,Esci,Beenden
GREETING,,"Hello, {name}!","Ciao, {name}!","Hallo, {name}!"
SCORE_LINE,,"{player} scored {points} points","{player} ha fatto {points} punti","{points} Punkte für {player}"
OPEN,door,Open,Apri,Öffnen
OPEN,file,Open,Apri file,Datei öffnen
ONLY_ENGLISH,,This string exists only in English,,
```

```ini
; file: l10n/project.godot
config_version=5

[application]
config/name="G09 Localization"

[display]

window/stretch/mode="canvas_items"

[internationalization]

locale/translations=PackedStringArray("res://strings.en.translation", "res://strings.it.translation", "res://strings.de.translation")
locale/fallback="en"
```

```console
$ tail -n +2 l10n/strings.csv.txt > l10n/strings.csv
$ (godot --headless --path l10n --import; true) >/dev/null 2>&1
$ ls l10n
project.godot
strings.csv
strings.csv.import
strings.csv.txt
strings.de.translation
strings.en.translation
strings.it.translation
```

```gdscript
# file: l10n/basics.gd
extends SceneTree

func _init() -> void:
	print("OS locale here: %s; loaded locales: %s" % [OS.get_locale(), TranslationServer.get_loaded_locales()])
	for locale: String in ["en", "it", "de", "it_CH", "fr"]:
		TranslationServer.set_locale(locale)
		print("%-5s -> locale %-5s %-12s | %-12s | %s | open: %s / %s" % [locale, TranslationServer.get_locale(),
			tr("MENU_SETTINGS"), tr("MENU_QUIT"),
			tr("GREETING").format({"name": "Ada"}),
			tr("OPEN", "door"), tr("OPEN", "file")])

	TranslationServer.set_locale("de")
	print("word order differs, so use named placeholders: ", tr("SCORE_LINE").format({"player": "Ada", "points": 120}))
	print("missing in German, fallback to English: ", tr("ONLY_ENGLISH"))
	print("unknown key comes back unchanged: ", tr("NO_SUCH_KEY"))
	print("language names: %s, %s; match score it vs it_CH = %d, it vs en = %d" % [
		TranslationServer.get_locale_name("de"), TranslationServer.get_locale_name("pt_BR"),
		TranslationServer.compare_locales("it", "it_CH"), TranslationServer.compare_locales("it", "en")])
	quit()
```

```console
$ godot --headless --no-header --path l10n --script basics.gd
OS locale here: en_US; loaded locales: ["en", "it", "de"]
en    -> locale en    Settings     | Quit         | Hello, Ada! | open: Open / Open
it    -> locale it    Impostazioni | Esci         | Ciao, Ada! | open: Apri / Apri file
de    -> locale de    Einstellungen | Beenden      | Hallo, Ada! | open: Öffnen / Datei öffnen
it_CH -> locale it_CH Impostazioni | Esci         | Ciao, Ada! | open: Apri / Apri file
fr    -> locale fr    Settings     | Quit         | Hello, Ada! | open: Open / Open
word order differs, so use named placeholders: 120 Punkte für Ada
missing in German, fallback to English: This string exists only in English
unknown key comes back unchanged: NO_SUCH_KEY
language names: German, Portuguese, Brazil; match score it vs it_CH = 5, it vs en = 0
```

Things to notice: `fr` has no translation, so the locale stays `fr` but every string falls back to English; `it_CH` uses the `it` translation; the CSV's empty German cell falls back to the English column; the two `OPEN` rows are told apart by their context. The first line depends on the machine (the OS locale of the computer that ran it).

**Never build sentences by concatenation** (`tr("SCORED") + str(n) + tr("POINTS")`): word order differs between languages, as the German `SCORE_LINE` shows. Use one string with **named placeholders** and `String.format()`, or positional `%s` placeholders when the order is fixed. Translators see the placeholders and can move them.

## 26. gettext: PO files, POT generation, plurals and context

**gettext** is the standard translation format of free software. Its advantages over CSV: one file per language (translators work in parallel), comments and source references for translators, real **plural forms** for every language, context, and many tools (Poedit, Weblate, Crowdin, Lokalize, `msgmerge`).

The files:

- **`.pot`** (template): every translatable string of the project, with empty translations. Generated from your project.
- **`.po`** (one per language): the template plus translations. `msgid` is the source string, `msgstr` the translation, `msgctxt` the context, `msgid_plural` + `msgstr[0..n]` the plural forms, and the header's `Plural-Forms` formula picks which form to use for a number.
- **`.mo`**: compiled `.po` (smaller, faster to load). Godot loads both.

### Generating the POT

In the editor: **Project ▸ Project Settings ▸ Localization ▸ POT Generation**: add the scenes and scripts to scan (with *Add…*), then press **Generate POT**. Godot extracts the text of controls (`text`, `tooltip_text`, `placeholder_text`, menu items, …) from scenes, and the arguments of `tr()`, `tr_n()`, `atr()`, `atr_n()` and `TranslationServer.translate*()` from GDScript (string literals only), together with contexts, plurals and translator comments: a comment `# TRANSLATORS: …` on the line before a `tr()` call is copied into the POT. *Add Built-in Strings to POT* also adds strings used by built-in nodes, such as the default texts of dialogs. Editor plugins can extract strings from other file types with `EditorTranslationParserPlugin`. POT generation is an editor feature without a command-line option, so the POT below was written in the same format by hand rather than generated.

### Plural forms

English has two forms (1 file, 2 files), Japanese one, Russian three, Arabic six. The `Plural-Forms` header contains a C-like expression that maps *n* to the form index; `TranslationServer.get_plural_rules(locale)` returns Godot's built-in rule for a locale, which is used when the `.po` file does not have the header.

```text
# file: l10n/po/messages.pot
# Translation template for the G09 localization demo.
msgid ""
msgstr ""
"Content-Type: text/plain; charset=UTF-8\n"

#. TRANSLATORS: shown in the main menu when mail arrives.
#: res://inbox.gd:12
msgid "You have %d new message."
msgid_plural "You have %d new messages."
msgstr[0] ""
msgstr[1] ""

#: res://inbox.gd:15
msgctxt "verb"
msgid "Close"
msgstr ""

#: res://inbox.gd:16
msgctxt "adjective"
msgid "Close"
msgstr ""
```

Translators (or `msginit`) create a `.po` per language from the template; when the template changes, `msgmerge` updates every `.po` and keeps the existing translations. Both are standard GNU gettext tools:

```console
$ cd l10n/po
$ msginit --no-translator --locale=ru --input=messages.pot --output-file=ru.po 2>&1 | tail -1
Created ru.po.
$ grep -E '^"(Language:|Plural-Forms:|n%10)' ru.po
"Language: ru\n"
"Plural-Forms: nplurals=3; plural=(n%10==1 && n%100!=11 ? 0 : n%10>=2 && "
"n%10<=4 && (n%100<10 || n%100>=20) ? 1 : 2);\n"
```

`msginit` filled in the Russian plural rule. Here are the finished Italian and Russian files (a translator would edit them in Poedit or a web platform):

```text
# file: l10n/po/it.po
msgid ""
msgstr ""
"Language: it\n"
"Content-Type: text/plain; charset=UTF-8\n"
"Plural-Forms: nplurals=2; plural=(n != 1);\n"

msgid "You have %d new message."
msgid_plural "You have %d new messages."
msgstr[0] "Hai %d nuovo messaggio."
msgstr[1] "Hai %d nuovi messaggi."

msgctxt "verb"
msgid "Close"
msgstr "Chiudi"

msgctxt "adjective"
msgid "Close"
msgstr "Vicino"
```

```text
# file: l10n/po/ru.po
msgid ""
msgstr ""
"Language: ru\n"
"Content-Type: text/plain; charset=UTF-8\n"
"Plural-Forms: nplurals=3; plural=(n%10==1 && n%100!=11 ? 0 : n%10>=2 && n%10<=4 && (n%100<10 || n%100>=20) ? 1 : 2);\n"

msgid "You have %d new message."
msgid_plural "You have %d new messages."
msgstr[0] "У вас %d новое сообщение."
msgstr[1] "У вас %d новых сообщения."
msgstr[2] "У вас %d новых сообщений."

msgctxt "verb"
msgid "Close"
msgstr "Закрыть"

msgctxt "adjective"
msgid "Close"
msgstr "Близкий"
```

```console
$ cd l10n/po
$ msgfmt --check-format --statistics -o /dev/null ru.po
3 translated messages.
$ msgfmt -o it.mo it.po && wc -c < it.mo
349
```

(`msgfmt --check-format` validates that every translation keeps the `%d` placeholders of its source; `--check` would also complain about the header fields that this minimal file leaves out. The `.mo` file is the compiled form; Godot can load it instead of the `.po`.)

```gdscript
# file: l10n/plurals.gd
extends SceneTree

func _init() -> void:
	for path: String in ["res://po/it.po", "res://po/ru.po", "res://po/it.mo"]:
		var t: Translation = load(path)
		print("%s: %s, locale %s, %d messages" % [path, t.get_class(), t.locale, t.get_message_count()])
		if path.ends_with(".po"):
			TranslationServer.add_translation(t)

	for locale: String in ["en", "it", "ru"]:
		TranslationServer.set_locale(locale)
		var lines: PackedStringArray = []
		for n: int in [1, 2, 5, 21, 22, 111]:
			lines.append(tr_n("You have %d new message.", "You have %d new messages.", n) % n)
		print("[%s] %s" % [locale, " | ".join(lines)])
		print("[%s] Close (verb) = %s, Close (adjective) = %s" % [locale, tr("Close", "verb"), tr("Close", "adjective")])
	print("built-in plural rule for Japanese: ", TranslationServer.get_plural_rules("ja"))
	quit()
```

```console
$ godot --headless --no-header --path l10n --script plurals.gd
res://po/it.po: Translation, locale it, 3 messages
res://po/ru.po: Translation, locale ru, 3 messages
res://po/it.mo: Translation, locale it, 3 messages
[en] You have 1 new message. | You have 2 new messages. | You have 5 new messages. | You have 21 new messages. | You have 22 new messages. | You have 111 new messages.
[en] Close (verb) = Close, Close (adjective) = Close
[it] Hai 1 nuovo messaggio. | Hai 2 nuovi messaggi. | Hai 5 nuovi messaggi. | Hai 21 nuovi messaggi. | Hai 22 nuovi messaggi. | Hai 111 nuovi messaggi.
[it] Close (verb) = Chiudi, Close (adjective) = Vicino
[ru] У вас 1 новое сообщение. | У вас 2 новых сообщения. | У вас 5 новых сообщений. | У вас 21 новое сообщение. | У вас 22 новых сообщения. | У вас 111 новых сообщений.
[ru] Close (verb) = Закрыть, Close (adjective) = Близкий
built-in plural rule for Japanese: nplurals=1; plural=0;
```

Russian picks form 0 ("сообщение") for 1 and 21, form 1 ("сообщения") for 2 and 22, and form 2 ("сообщений") for 5 and 111: numbers ending in 11 to 14 take the third form even though they end in 1 to 4, exactly as the formula's `n%100!=11` and `n%100<10 || n%100>=20` say. English uses the source strings themselves: with no translation, `tr_n()` returns the singular for 1 and the plural otherwise. Note that the `%d` stays in the translated string, and the number is inserted *after* translation with `%`.

`.po` and `.mo` files are loaded directly as `Translation` resources (no import step); add them to *Project Settings ▸ Localization ▸ Translations* like the CSV-generated files.

## 27. Translating nodes, locales, pseudolocalization and formatting

### Automatic translation of controls

Controls translate their own text: a `Label` whose `text` is `MENU_PLAY` shows "Gioca" in Italian, a `Button`'s text, `tooltip_text`, `placeholder_text`, `PopupMenu` and `OptionButton` items, `TabContainer` titles, `Window.title` are all translated. When the locale changes, every node receives **`NOTIFICATION_TRANSLATION_CHANGED`** and controls update themselves. This is controlled by **`Node.auto_translate_mode`**:

- `AUTO_TRANSLATE_MODE_INHERIT` (default): same as the parent. The root follows `internationalization/rendering/root_node_auto_translate` (default `true`).
- `AUTO_TRANSLATE_MODE_ALWAYS`: translate.
- `AUTO_TRANSLATE_MODE_DISABLED`: never translate. Use it for player names, chat, save-file names, numbers, anything that is data and not UI text: otherwise a player called "Play" becomes "Gioca".

Related: `Control.translation_context` sets the context used for the node's auto-translated texts, `tooltip_auto_translate_mode` handles tooltips separately, `SpinBox.format_auto_translate_mode` (section 17), `PopupMenu.set_item_auto_translate_mode()`. In your own scripts, **`atr()` / `atr_n()`** translate *respecting* the node's `auto_translate_mode` (and return the text unchanged when it is disabled), while `tr()` always translates. Note that text set from code is stored untranslated and translated at draw time, so `label.text` still returns the key.

```gdscript
# file: l10n/nodes.gd
extends SceneTree

class LocaleWatcher extends Node:
	func _notification(what: int) -> void:
		if what == NOTIFICATION_TRANSLATION_CHANGED:
			print("  (NOTIFICATION_TRANSLATION_CHANGED, locale now %s)" % TranslationServer.get_locale())

func show(ui: Control) -> void:
	await process_frame
	var parts: PackedStringArray = []
	for c: Node in ui.get_children():
		if c is Button:
			var b := c as Button
			parts.append("%s='%s'(w=%d)" % [b.name, b.atr(b.text), b.size.x])   # atr(): what the button shows
	print("  ", "  ".join(parts))

func _init() -> void:
	var ui := VBoxContainer.new()
	root.add_child(ui)
	root.add_child(LocaleWatcher.new())
	for key: String in ["MENU_PLAY", "MENU_SETTINGS"]:
		var b := Button.new()
		b.name = key.trim_prefix("MENU_").capitalize()
		b.text = key
		ui.add_child(b)
	var player := Button.new()
	player.name = "Player"
	player.text = "MENU_PLAY"            # a player who named themselves "MENU_PLAY"
	player.auto_translate_mode = Node.AUTO_TRANSLATE_MODE_DISABLED
	ui.add_child(player)

	TranslationServer.set_locale("en")
	await show(ui)
	TranslationServer.set_locale("de")
	await show(ui)
	print("  the property still holds the key: text = '%s'" % (ui.get_child(1) as Button).text)
	print("  atr() on the Player button: '%s', tr(): '%s'" % [player.atr("MENU_PLAY"), player.tr("MENU_PLAY")])
	quit()
```

```console
$ godot --headless --no-header --path l10n --script nodes.gd
  (NOTIFICATION_TRANSLATION_CHANGED, locale now en)
  Play='Play'(w=102)  Settings='Settings'(w=102)  Player='MENU_PLAY'(w=102)
  (NOTIFICATION_TRANSLATION_CHANGED, locale now de)
  Play='Spielen'(w=113)  Settings='Einstellungen'(w=113)  Player='MENU_PLAY'(w=113)
  the property still holds the key: text = 'MENU_SETTINGS'
  atr() on the Player button: 'MENU_PLAY', tr(): 'Spielen'
```

The buttons resized themselves (the German texts are longer), the player-named button kept its text, and the property `text` still holds the key. Because sizes change with the language, **test every screen in your longest language**, use containers rather than fixed sizes, and consider `resize_font_to_fit` for tight spots.

### Choosing and remembering the locale

On first start, `OS.get_locale()` (for example `it_IT`) or `OS.get_locale_language()` (`it`) tells you the system language; `TranslationServer.get_loaded_locales()` what you have. Offer a language menu that shows each language **in its own name** ("Deutsch", "Italiano", "Русский"; `TranslationServer.get_locale_name()` gives English names, so translate them or hard-code native names), save the choice ([guide 04](04-resources-data-and-saving.md)) and call `TranslationServer.set_locale()` at startup. For testing, set `internationalization/locale/test` or run with `--language it` (or `-l it`).

### Translating resources

Images with text, voice lines and fonts can change per language too: **Project Settings ▸ Localization ▸ Remaps** maps a resource to per-locale replacements (`internationalization/locale/translation_remaps`), so `load("res://ui/title.png")` returns `title_it.png` in Italian. Also give each language a suitable **font** (fallbacks for CJK, Arabic, Cyrillic; section 11), because a Latin-only font shows empty boxes ("tofu").

### Pseudolocalization

**Pseudolocalization** replaces every string with a fake "translation" that still reads as English but looks foreign: accents on every letter (`Ŝéţţîñĝš`), extra length (`expansion_ratio`), brackets around the text (to spot cut-off strings), doubled vowels, and fake right-to-left. It finds untranslatable hard-coded strings, text that does not fit, and missing font glyphs *before* you pay translators. Enable it with *Project Settings ▸ Internationalization ▸ Pseudolocalization* (`internationalization/pseudolocalization/use_pseudolocalization`, plus `replace_with_accents`, `double_vowels`, `fake_bidi`, `override`, `expansion_ratio`, `prefix`, `suffix`, `skip_placeholders`), or at runtime with `TranslationServer.pseudolocalization_enabled` and `TranslationServer.reload_pseudolocalization()`.

**In the editor**, the 2D editor's **Translation Preview** (added in 4.5, the *Preview Translation* menu in the 2D/3D viewport toolbar) shows your scenes in any loaded language without running the game; **new in 4.8**, the same menu offers a **pseudolocalization preview**, so the editor viewport shows pseudolocalized text while you lay out the UI.

```gdscript
# file: l10n/pseudo.gd
extends SceneTree

func _init() -> void:
	TranslationServer.set_locale("en")
	print("normal:        ", tr("MENU_SETTINGS"), " / ", tr("GREETING"))
	ProjectSettings.set_setting("internationalization/pseudolocalization/expansion_ratio", 0.3)
	TranslationServer.pseudolocalization_enabled = true     # reads the project settings
	TranslationServer.reload_pseudolocalization()
	print("pseudo:        ", tr("MENU_SETTINGS"), " / ", tr("GREETING"))
	ProjectSettings.set_setting("internationalization/pseudolocalization/fake_bidi", true)
	TranslationServer.reload_pseudolocalization()
	var fake: String = tr("MENU_SETTINGS")
	print("fake bidi:     %s (%d characters; U+%04X after the prefix, U+%04X before the suffix)" % [fake, fake.length(),
		fake.unicode_at(2), fake.unicode_at(fake.length() - 3)])
	print("pseudolocalize() one string: ", TranslationServer.pseudolocalize("Hello"))
	ProjectSettings.set_setting("internationalization/pseudolocalization/fake_bidi", false)
	TranslationServer.reload_pseudolocalization()
	print("placeholders:  ", TranslationServer.pseudolocalize("Score: %d, player %s, {name}"))
	quit()
```

```console
$ godot --headless --no-header --path l10n --script pseudo.gd
normal:        Settings / Hello, {name}!
pseudo:        [_Ŝéŧŧíήǵš_] / [__Ĥéłłô, {ήám̀é}!__]
fake bidi:     [_‮Ŝéŧŧíήǵš‬_] (14 characters; U+202E after the prefix, U+202C before the suffix)
pseudolocalize() one string: [‮Ĥéłłô‬]
placeholders:  [____Ŝćôŕé: %d, ṕłáýéŕ %s, {ήám̀é}____]
```

Every letter got an accent, the 30% expansion added underscores, the brackets mark where each string begins and ends (a missing `]` on screen means the text was cut). Look closely at the placeholders: `skip_placeholders` (on by default) protects printf-style placeholders (`%d`, `%s`), but `{name}` was accented into `{ήám̀é}`, which would break `format()`. Keep pseudolocalization for visual testing, or use `%s` placeholders if you want to play the game pseudolocalized. With fake bidi, the text is wrapped in `U+202E` (RIGHT-TO-LEFT OVERRIDE) and `U+202C` (POP DIRECTIONAL FORMATTING), so it is displayed right to left, which simulates an RTL language for layout testing. `pseudolocalize()` applies the current settings to any string.

### Numbers, dates and currencies

Godot's localization helpers for numbers are small:

- `TranslationServer.format_number(number_string, locale)` converts a number to the locale's **numeral system**: digits and decimal separator (Arabic-Indic digits for `ar`, Persian digits for `fa`, …). It does **not** add thousands separators. `parse_number()` converts back, and `get_percent_sign()` returns the locale's percent sign. Controls do this automatically when `localize_numeral_system` is `true` (the default on `Control`).
- For **thousands separators, currencies and dates**, there is no locale database in the API: format them yourself, usually with a translatable pattern. For example `tr("DATE_FORMAT")` = `"{day}/{month}/{year}"` in Italian and `"{month}/{day}/{year}"` in US English, month names as translatable strings (`tr("MONTH_3")`), and the thousands separator as a translatable string (`","` in English, `"."` in German and Italian, a narrow space in French).

```gdscript
# file: l10n/numbers.gd
extends SceneTree

func group_thousands(n: int, sep: String) -> String:
	var digits := str(absi(n))
	var out := ""
	while digits.length() > 3:
		out = sep + digits.right(3) + out
		digits = digits.left(digits.length() - 3)
	return ("-" if n < 0 else "") + digits + out

func _init() -> void:
	for locale: String in ["en", "de", "ar", "fa", "hi"]:
		print("%-3s format_number('1234567.25') = %-12s percent sign %s" % [locale,
			TranslationServer.format_number("1234567.25", locale), TranslationServer.get_percent_sign(locale)])
	print("parse_number('١٢٣٫٥', 'ar') = ", TranslationServer.parse_number("١٢٣٫٥", "ar"))
	print("own grouping: en %s, de %s" % [group_thousands(1234567, ","), group_thousands(1234567, ".")])
	var now := Time.get_datetime_dict_from_unix_time(1797379200)
	print("date pieces from Time: %d-%02d-%02d (format them with a translated pattern)" % [now.year, now.month, now.day])
	quit()
```

```console
$ godot --headless --no-header --path l10n --script numbers.gd
en  format_number('1234567.25') = 1234567.25   percent sign %
de  format_number('1234567.25') = 1234567.25   percent sign %
ar  format_number('1234567.25') = ١٢٣٤٥٦٧٫٢٥   percent sign ٪
fa  format_number('1234567.25') = ۱۲۳۴۵۶۷٫۲۵   percent sign ٪
hi  format_number('1234567.25') = 1234567.25   percent sign %
parse_number('١٢٣٫٥', 'ar') = 123.5
own grouping: en 1,234,567, de 1.234.567
date pieces from Time: 2026-12-16 (format them with a translated pattern)
```

## 28. Right-to-left text, bidi and the TextServer

### The TextServer

All text in Godot (controls, `Label3D`, `TextMesh`, `draw_string()`) goes through a **`TextServer`**, chosen at startup (`internationalization/rendering/text_driver`, or `--text-driver`). The official 4.8 builds ship two:

- **TextServerAdvanced** ("ICU / HarfBuzz / Graphite"): full shaping with HarfBuzz (ligatures, kerning, complex scripts like Arabic, Devanagari, Thai), bidirectional text with ICU, line breaking by dictionary for Thai/Khmer/Lao/Burmese, Graphite fonts, OpenType features, and system fonts. It needs **ICU data** for line breaking and bidi: in exported projects, enable `internationalization/locale/include_text_server_data` if you use languages that need it (the export embeds the `icudt_godot.dat` file).
- **TextServerDummy**: no text at all (servers, tests).

`TextServerFallback` (simple shaping, no bidi, smaller binaries) exists as a module for custom builds; it is not in the official 4.8 binaries, as the example below shows. `TextServerManager` lists the interfaces, and `TextServer` methods give low-level access: shaped text buffers, line breaking, glyph positions, `string_to_upper()` with locale rules (Turkish dotted İ), `parse_structured_text()`.

### Right-to-left languages

Arabic, Hebrew, Persian and Urdu are written right to left, and mixed text (Arabic with English names or numbers) is **bidirectional**. Godot handles it in two layers:

- **Text direction** (per control: `text_direction`): `TEXT_DIRECTION_AUTO` (default: from the first strong character of the text), `TEXT_DIRECTION_LTR`, `TEXT_DIRECTION_RTL`, `TEXT_DIRECTION_INHERITED` (follow the control's layout direction). The text server reorders the characters for display (the Unicode bidi algorithm) and shapes Arabic letters into their joined forms.
- **Layout direction** (section 3): mirrors the layout of controls and containers. With the default settings, the root follows the application locale, so `TranslationServer.set_locale("ar")` mirrors the whole UI: `HBoxContainer` children are placed from the right, `HORIZONTAL_ALIGNMENT_LEFT` means "start", progress bars and sliders fill from the right, and scroll bars move to the left. `internationalization/rendering/force_right_to_left_layout_direction` forces RTL layout for testing (also with pseudolocalization's fake bidi).
- **Structured text** (`structured_text_bidi_override`: `STRUCTURED_TEXT_URI`, `STRUCTURED_TEXT_FILE`, `STRUCTURED_TEXT_EMAIL`, `STRUCTURED_TEXT_LIST`, `STRUCTURED_TEXT_GDSCRIPT`, `STRUCTURED_TEXT_CUSTOM`): file paths, URLs and code must keep their left-to-right parts in order even inside RTL text; this setting splits them into pieces that are laid out separately.

```gdscript
# file: l10n/rtl.gd
extends SceneTree

func _init() -> void:
	for i: int in TextServerManager.get_interface_count():
		print("text server %d: %s" % [i, TextServerManager.get_interface(i).get_name()])
	var ts := TextServerManager.get_primary_interface()
	print("primary: %s, bidi layout: %s, shaping: %s" % [ts.get_name(),
		ts.has_feature(TextServer.FEATURE_BIDI_LAYOUT), ts.has_feature(TextServer.FEATURE_SHAPING)])

	var font: Font = SystemFont.new()          # DejaVu has Arabic and Hebrew glyphs
	(font as SystemFont).font_names = PackedStringArray(["DejaVu Sans"])
	for text: String in ["Hello", "مرحبا بالعالم", "שלום", "Score: 120 نقطة"]:
		var shaped := ts.create_shaped_text()
		ts.shaped_text_add_string(shaped, text, font.get_rids(), 16)
		ts.shaped_text_shape(shaped)          # shape first: direction is known only after shaping
		print("%-16s inferred direction %s, %d glyphs, width %d" % [text,
			["auto", "LTR", "RTL"][ts.shaped_text_get_inferred_direction(shaped)],
			ts.shaped_text_get_glyph_count(shaped), ts.shaped_text_get_width(shaped)])
		ts.free_rid(shaped)

	var ui := HBoxContainer.new()
	ui.size = Vector2(400, 31)
	root.add_child(ui)
	for t: String in ["First", "Second", "Third"]:
		var b := Button.new()
		b.text = t
		ui.add_child(b)
	for locale: String in ["en", "ar"]:
		TranslationServer.set_locale(locale)
		await process_frame
		await process_frame
		print("locale %s: is_layout_rtl=%s, button x positions %s" % [locale, ui.is_layout_rtl(),
			ui.get_children().map(func(b: Node) -> int: return int((b as Control).position.x))])

	var path := Label.new()
	path.text = "res://ui/menus/main.tscn"
	path.structured_text_bidi_override = TextServer.STRUCTURED_TEXT_FILE
	root.add_child(path)
	print("upper-case with locale rules: ", ts.string_to_upper("istanbul", "en"), " vs ", ts.string_to_upper("istanbul", "tr"))
	quit()
```

```console
$ godot --headless --no-header --path l10n --script rtl.gd
text server 0: Dummy
text server 1: ICU / HarfBuzz / Graphite (Built-in)
primary: ICU / HarfBuzz / Graphite (Built-in), bidi layout: true, shaping: true
Hello            inferred direction LTR, 5 glyphs, width 41
مرحبا بالعالم    inferred direction RTL, 13 glyphs, width 85
שלום             inferred direction RTL, 4 glyphs, width 36
Score: 120 نقطة  inferred direction LTR, 15 glyphs, width 126
locale en: is_layout_rtl=false, button x positions [0, 47, 115]
locale ar: is_layout_rtl=true, button x positions [357, 289, 236]
upper-case with locale rules: ISTANBUL vs İSTANBUL
```

The Arabic and Hebrew strings are detected as right-to-left (the Arabic letters are also replaced by their joined forms during shaping; with this font, each of the 13 characters still maps to one glyph), and the mixed "Score: 120 نقطة" is detected as left-to-right because its first strong character is Latin. With the Arabic locale, the same `HBoxContainer` placed "First" at the right edge. For a real Arabic or Hebrew translation, also provide a font with those scripts (as fallback), check that icons with a direction (arrows, "back") are mirrored (`get_theme_icon` has `_mirrored` variants for built-in controls), and test with real text, not only pseudolocalization.

The same row of controls rendered both ways, with `layout_direction` set on each panel (a real game would set the locale and let the root's `LAYOUT_DIRECTION_APPLICATION_LOCALE` do it):

```gdscript
# file: l10n/rtl_shot.gd
extends SceneTree
## Renders the same row of controls left-to-right and right-to-left.

func row(direction: int, title: String, text: String) -> PanelContainer:
	var panel := PanelContainer.new()
	panel.layout_direction = direction
	var box := VBoxContainer.new()
	panel.add_child(box)
	var heading := Label.new()
	heading.text = title
	heading.theme_type_variation = &"HeaderMedium"
	box.add_child(heading)
	var line := HBoxContainer.new()
	box.add_child(line)
	for t: String in ["1", "2", "3"]:
		var b := Button.new()
		b.text = t
		line.add_child(b)
	var bar := ProgressBar.new()
	bar.value = 30
	bar.custom_minimum_size.x = 200
	bar.size_flags_vertical = Control.SIZE_SHRINK_CENTER
	line.add_child(bar)
	var label := Label.new()
	label.text = text
	label.custom_minimum_size.x = 500
	box.add_child(label)
	return panel

func _init() -> void:
	root.content_scale_factor = 1.6        # bigger UI for the screenshot
	var ui := VBoxContainer.new()
	ui.set_anchors_and_offsets_preset(Control.PRESET_FULL_RECT, Control.PRESET_MODE_MINSIZE, 24)
	ui.add_theme_constant_override(&"separation", 24)
	root.add_child(ui)
	ui.add_child(row(Control.LAYOUT_DIRECTION_LTR, "Left to right", "Score: 120 points (English text)"))
	ui.add_child(row(Control.LAYOUT_DIRECTION_RTL, "من اليمين إلى اليسار", "النتيجة: 120 نقطة (Arabic text with a number)"))
	for i: int in 5:
		await process_frame
	await RenderingServer.frame_post_draw
	var image := root.get_texture().get_image()
	image.get_region(Rect2i(0, 0, image.get_width(), 264)).save_png(OS.get_cmdline_user_args()[0])   # crop the empty part
	print("saved")
	quit()
```

```console
$ godot --no-header --path l10n --resolution 1152x648 --script rtl_shot.gd -- rtl.png
saved
```

![The same controls laid out left-to-right and right-to-left: buttons, progress bar fill and text alignment are mirrored, and the Arabic sentence with an English part and a number is displayed in correct bidirectional order](images/09-rtl.png)

## 29. Accessibility and screen readers

Since **4.5**, Godot exposes its UI to **screen readers** through **AccessKit**, a cross-platform accessibility library: NVDA, JAWS and Narrator on Windows, VoiceOver on macOS, Orca on Linux. **New in 4.8: Android (TalkBack) and iOS (VoiceOver) are supported too.** The editor itself is accessible the same way.

How it works: when a screen reader is running, Godot builds an **accessibility tree** next to the scene tree. Every control describes itself: its *role* (button, check box, slider, text field, list…), its *name* (what is read), its value and state (checked, disabled, expanded), and its actions. Built-in controls do this automatically: a `Button` reports its text, a `CheckBox` its checked state, a `Slider` its value and range, a `Tree` its rows. The screen reader reads the focused control and lets the user explore the rest.

The relevant settings:

- Project setting `accessibility/general/accessibility_support`: `Auto` (0, default: enabled when a screen reader is detected), `Always Active` (1), `Disabled` (2). `accessibility/general/accessibility_driver` (`accesskit`) and `updates_per_second`.
- Command line: `--accessibility auto|always|disabled` and `--accessibility-driver accesskit|dummy`.
- `get_tree().is_accessibility_supported()` and `is_accessibility_enabled()`.

**What you should set** on your controls (inspector group *Accessibility*, or in code):

| Property | When |
|---|---|
| `accessibility_name` | A control without readable text: an icon-only `TextureButton` ("Settings"), a `TextureRect` that carries meaning, a custom control. Translated like other text. |
| `accessibility_description` | Extra information read after the name ("Changes the master volume"). |
| `accessibility_labeled_by_nodes` | Link a `Slider` or `LineEdit` to the `Label` next to it, so the reader says "Music volume, slider, 80" instead of just "slider, 80". |
| `accessibility_described_by_nodes`, `accessibility_controls_nodes`, `accessibility_flow_to_nodes` | Relations: help texts, a button that controls a panel, reading order across layout. |
| `accessibility_live` | `LIVE_POLITE` / `LIVE_ASSERTIVE` on a `Label` whose text changes (score, "Saved!", error messages): the reader announces changes without moving focus. |
| `focus_mode = FOCUS_ACCESSIBILITY` | Already the default for `RichTextLabel` and `LinkButton`; set it on the important `Label`s (their default is `FOCUS_NONE`): they can then be reached by navigation only while a screen reader is active, so sighted keyboard users do not tab through every label. |
| `Container.accessibility_region` | Mark a panel as a named region (landmark) to jump to. |

Custom controls that draw themselves override `_get_accessibility_container_name()` or work with `get_accessibility_element()` and the `AccessibilityServer` singleton (`update_set_role()`, `update_set_name()`, `update_set_value()`, …) inside the `NOTIFICATION_ACCESSIBILITY_UPDATE` notification, and call `queue_accessibility_update()` when their state changes.

Beyond screen readers, accessible games need: full keyboard and gamepad navigation (section 8), remappable controls ([guide 11](11-input-navigation-and-ai.md)), a UI scale option (`content_scale_factor`, section 24), sufficient contrast and no information by color alone, subtitles, and options to reduce motion and flashing. `DisplayServer.tts_speak()` gives you text-to-speech for things that are not controls (story text, notifications), and works without a screen reader.

The example shows the effect of `FOCUS_ACCESSIBILITY`: Tab skips such labels normally, but stops on them when accessibility is active. It runs on X11 with `--accessibility always` (with a real screen reader nothing else changes; the reader itself was not tested here).

```gdscript
# file: l10n/a11y.gd
extends SceneTree

func _init() -> void:
	await process_frame
	var ui := VBoxContainer.new()
	root.add_child(ui)
	var title := Label.new()
	title.name = "VolumeLabel"
	title.text = "Music volume"
	ui.add_child(title)
	title.focus_mode = Control.FOCUS_ACCESSIBILITY  # readable by screen reader navigation
	var slider := HSlider.new()
	slider.name = "Volume"
	slider.custom_minimum_size.x = 200
	ui.add_child(slider)
	slider.accessibility_labeled_by_nodes = [slider.get_path_to(title)]
	slider.accessibility_description = "Changes the volume of the music bus"
	var gear := TextureButton.new()
	gear.name = "Gear"
	gear.accessibility_name = "Settings"          # icon-only button: give it a name
	gear.custom_minimum_size = Vector2(32, 32)
	ui.add_child(gear)
	var status := Label.new()
	status.name = "Status"
	status.text = "Settings saved"
	status.accessibility_live = AccessibilityServer.LIVE_POLITE
	status.focus_mode = Control.FOCUS_ACCESSIBILITY
	ui.add_child(status)
	await process_frame

	print("accessibility supported=%s enabled=%s" % [is_accessibility_supported(), is_accessibility_enabled()])
	var modes: Array[String] = ["NONE", "CLICK", "ALL", "ACCESSIBILITY"]
	var plain_label := Label.new()
	var rich := RichTextLabel.new()
	print("default focus_mode: Label %s, RichTextLabel %s" % [modes[plain_label.focus_mode], modes[rich.focus_mode]])
	plain_label.free()
	rich.free()
	slider.grab_focus()
	var order: PackedStringArray = [slider.name]
	for i: int in 4:
		var tab := InputEventAction.new()
		tab.action = &"ui_focus_next"
		tab.pressed = true
		root.push_input(tab)
		order.append(root.gui_get_focus_owner().name)
	print("Tab order: ", " -> ".join(order))
	quit()
```

```console
$ godot --no-header --path l10n --script a11y.gd
accessibility supported=true enabled=false
default focus_mode: Label NONE, RichTextLabel ACCESSIBILITY
Tab order: Volume -> Gear -> Volume -> Gear -> Volume
$ godot --no-header --accessibility always --path l10n --script a11y.gd
accessibility supported=true enabled=true
default focus_mode: Label NONE, RichTextLabel ACCESSIBILITY
Tab order: Volume -> Gear -> Status -> VolumeLabel -> Volume
```

With accessibility active, `VolumeLabel` and `Status` join the Tab order, so a blind player can reach and hear every piece of text. The other properties (`accessibility_name` on the icon button, the label relation, the live region) do not change behaviour you can print; they change what the screen reader says.

## 30. A complete example: a translated settings menu

This section puts the guide together: a settings menu with *Video*, *Audio* and *Controls* tabs, written as a hand-made `.tscn` file with a theme resource, translated into English and Italian, with keyboard/gamepad navigation, settings saved to `user://settings.cfg`, and a test script that checks layout and behaviour headlessly. Then the same scene is rendered to screenshots.

Project layout:

```text
settings/
├── project.godot
├── theme.tres            # the look: panel, buttons, tabs, sliders
├── settings.csv          # translations (en, it), imported to settings.*.translation
├── settings_menu.tscn    # the scene
├── settings_menu.gd      # its script
├── test_menu.gd          # headless checks
└── screenshot.gd         # renders a PNG
```

```ini
; file: settings/project.godot
config_version=5

[application]

config/name="G09 Settings Menu"
run/main_scene="res://settings_menu.tscn"

[display]

window/size/viewport_width=1152
window/size/viewport_height=648
window/stretch/mode="canvas_items"
window/stretch/aspect="expand"

[gui]

common/auto_focus_strategy=1
theme/custom="res://theme.tres"

[internationalization]

locale/translations=PackedStringArray("res://settings.en.translation", "res://settings.it.translation")
locale/fallback="en"
```

The project uses the 4.8 Balloon focus strategy (as new 4.8 projects do) and sets the theme project-wide.

### The translations

Keys are used for every visible string. The `{value}` placeholder is filled by the script.

```text
# file: settings/settings.csv.txt
keys,en,it
SETTINGS_TITLE,Settings,Impostazioni
TAB_VIDEO,Video,Video
TAB_AUDIO,Audio,Audio
TAB_CONTROLS,Controls,Comandi
OPT_WINDOW_MODE,Window mode,Modalità finestra
WINDOW_WINDOWED,Windowed,In finestra
WINDOW_FULLSCREEN,Fullscreen,Schermo intero
OPT_VSYNC,Vertical sync,Sincronizzazione verticale
OPT_UI_SCALE,Interface size,Dimensione interfaccia
OPT_MASTER,Master volume,Volume generale
OPT_MUSIC,Music volume,Volume musica
OPT_SFX,Effects volume,Volume effetti
OPT_SENSITIVITY,Mouse sensitivity,Sensibilità del mouse
OPT_INVERT_Y,Invert vertical axis,Inverti asse verticale
OPT_LANGUAGE,Language,Lingua
BTN_RESET,Reset to defaults,Ripristina predefiniti
BTN_APPLY,Apply,Applica
STATUS_SAVED,Settings saved.,Impostazioni salvate.
TIP_UI_SCALE,Makes text and buttons bigger or smaller.,Ingrandisce o rimpicciolisce testi e pulsanti.
```

### The theme

A theme written by hand as `.tres`. Sub-resources first, then one line per theme item. `HeaderLarge` is a type variation that already exists in the default theme; here it only gets a bigger size.

```ini
; file: settings/theme.tres
[gd_resource type="Theme" format=3]

[sub_resource type="StyleBoxFlat" id="panel"]
content_margin_left = 24.0
content_margin_top = 20.0
content_margin_right = 24.0
content_margin_bottom = 20.0
bg_color = Color(0.11, 0.13, 0.18, 0.97)
border_width_left = 1
border_width_top = 1
border_width_right = 1
border_width_bottom = 1
border_color = Color(0.35, 0.45, 0.65, 1)
corner_radius_top_left = 14
corner_radius_top_right = 14
corner_radius_bottom_right = 14
corner_radius_bottom_left = 14
shadow_color = Color(0, 0, 0, 0.45)
shadow_size = 18
shadow_offset = Vector2(0, 6)

[sub_resource type="StyleBoxFlat" id="button_normal"]
content_margin_left = 16.0
content_margin_top = 8.0
content_margin_right = 16.0
content_margin_bottom = 8.0
bg_color = Color(0.2, 0.3, 0.48, 1)
corner_radius_top_left = 8
corner_radius_top_right = 8
corner_radius_bottom_right = 8
corner_radius_bottom_left = 8

[sub_resource type="StyleBoxFlat" id="button_hover"]
content_margin_left = 16.0
content_margin_top = 8.0
content_margin_right = 16.0
content_margin_bottom = 8.0
bg_color = Color(0.27, 0.4, 0.62, 1)
corner_radius_top_left = 8
corner_radius_top_right = 8
corner_radius_bottom_right = 8
corner_radius_bottom_left = 8

[sub_resource type="StyleBoxFlat" id="focus"]
draw_center = false
border_width_left = 2
border_width_top = 2
border_width_right = 2
border_width_bottom = 2
border_color = Color(1, 0.8, 0.3, 1)
corner_radius_top_left = 8
corner_radius_top_right = 8
corner_radius_bottom_right = 8
corner_radius_bottom_left = 8
expand_margin_left = 3.0
expand_margin_top = 3.0
expand_margin_right = 3.0
expand_margin_bottom = 3.0

[sub_resource type="StyleBoxFlat" id="tab_selected"]
content_margin_left = 16.0
content_margin_top = 8.0
content_margin_right = 16.0
content_margin_bottom = 8.0
bg_color = Color(0.2, 0.3, 0.48, 1)
corner_radius_top_left = 8
corner_radius_top_right = 8

[sub_resource type="StyleBoxFlat" id="tab_unselected"]
content_margin_left = 16.0
content_margin_top = 8.0
content_margin_right = 16.0
content_margin_bottom = 8.0
bg_color = Color(0.15, 0.17, 0.23, 1)
corner_radius_top_left = 8
corner_radius_top_right = 8

[sub_resource type="StyleBoxFlat" id="tab_panel"]
content_margin_left = 16.0
content_margin_top = 16.0
content_margin_right = 16.0
content_margin_bottom = 16.0
bg_color = Color(0.2, 0.3, 0.48, 0.35)
corner_radius_top_right = 8
corner_radius_bottom_right = 8
corner_radius_bottom_left = 8

[resource]
default_font_size = 18
Button/colors/font_color = Color(0.93, 0.95, 1, 1)
Button/styles/focus = SubResource("focus")
Button/styles/hover = SubResource("button_hover")
Button/styles/normal = SubResource("button_normal")
Button/styles/pressed = SubResource("button_hover")
HeaderLarge/base_type = &"Label"
HeaderLarge/font_sizes/font_size = 30
Label/colors/font_color = Color(0.85, 0.88, 0.95, 1)
PanelContainer/styles/panel = SubResource("panel")
TabContainer/styles/panel = SubResource("tab_panel")
TabContainer/styles/tab_focus = SubResource("focus")
TabContainer/styles/tab_selected = SubResource("tab_selected")
TabContainer/styles/tab_unselected = SubResource("tab_unselected")
```

### The scene

The scene is a full-rect root `Control` with a dimmed background, a `CenterContainer`, and a `PanelContainer` that holds everything else. Each tab is a `GridContainer` with two columns (label, widget); the `TabContainer` uses the tab node names as titles, and since those names are translation keys (`TAB_VIDEO`), the tab titles are translated automatically. The labels in the first column have `SIZE_EXPAND_FILL`, so the two columns share the width; widgets are made at least 260 px wide. Nodes the script needs have `unique_name_in_owner = true` (`%Name` in the script).

```ini
; file: settings/settings_menu.tscn
[gd_scene format=3]

[ext_resource type="Script" path="res://settings_menu.gd" id="1_script"]

[node name="SettingsMenu" type="Control"]
layout_mode = 3
anchors_preset = 15
anchor_right = 1.0
anchor_bottom = 1.0
grow_horizontal = 2
grow_vertical = 2
script = ExtResource("1_script")

[node name="Dim" type="ColorRect" parent="."]
layout_mode = 1
anchors_preset = 15
anchor_right = 1.0
anchor_bottom = 1.0
mouse_filter = 2
color = Color(0.05, 0.06, 0.09, 1)

[node name="Center" type="CenterContainer" parent="."]
layout_mode = 1
anchors_preset = 15
anchor_right = 1.0
anchor_bottom = 1.0

[node name="Panel" type="PanelContainer" parent="Center"]
unique_name_in_owner = true
custom_minimum_size = Vector2(720, 0)
layout_mode = 2

[node name="Layout" type="VBoxContainer" parent="Center/Panel"]
layout_mode = 2
theme_override_constants/separation = 14

[node name="Title" type="Label" parent="Center/Panel/Layout"]
layout_mode = 2
theme_type_variation = &"HeaderLarge"
text = "SETTINGS_TITLE"
horizontal_alignment = 1

[node name="Tabs" type="TabContainer" parent="Center/Panel/Layout"]
unique_name_in_owner = true
custom_minimum_size = Vector2(0, 250)
layout_mode = 2
current_tab = 0
tab_sizing = 3

[node name="TAB_VIDEO" type="GridContainer" parent="Center/Panel/Layout/Tabs"]
layout_mode = 2
theme_override_constants/h_separation = 24
theme_override_constants/v_separation = 14
columns = 2
metadata/_tab_index = 0

[node name="WindowModeLabel" type="Label" parent="Center/Panel/Layout/Tabs/TAB_VIDEO"]
layout_mode = 2
size_flags_horizontal = 3
text = "OPT_WINDOW_MODE"

[node name="WindowMode" type="OptionButton" parent="Center/Panel/Layout/Tabs/TAB_VIDEO"]
unique_name_in_owner = true
custom_minimum_size = Vector2(260, 0)
layout_mode = 2

[node name="VSyncLabel" type="Label" parent="Center/Panel/Layout/Tabs/TAB_VIDEO"]
layout_mode = 2
size_flags_horizontal = 3
text = "OPT_VSYNC"

[node name="VSync" type="CheckButton" parent="Center/Panel/Layout/Tabs/TAB_VIDEO"]
unique_name_in_owner = true
layout_mode = 2

[node name="UiScaleLabel" type="Label" parent="Center/Panel/Layout/Tabs/TAB_VIDEO"]
layout_mode = 2
size_flags_horizontal = 3
text = "OPT_UI_SCALE"

[node name="UiScaleRow" type="HBoxContainer" parent="Center/Panel/Layout/Tabs/TAB_VIDEO"]
layout_mode = 2

[node name="UiScale" type="HSlider" parent="Center/Panel/Layout/Tabs/TAB_VIDEO/UiScaleRow"]
unique_name_in_owner = true
custom_minimum_size = Vector2(200, 0)
layout_mode = 2
size_flags_horizontal = 3
size_flags_vertical = 4
tooltip_text = "TIP_UI_SCALE"
min_value = 0.75
max_value = 1.5
step = 0.25
value = 1.0

[node name="UiScaleValue" type="Label" parent="Center/Panel/Layout/Tabs/TAB_VIDEO/UiScaleRow"]
unique_name_in_owner = true
custom_minimum_size = Vector2(56, 0)
layout_mode = 2
auto_translate_mode = 2
text = "100%"
horizontal_alignment = 2

[node name="TAB_AUDIO" type="GridContainer" parent="Center/Panel/Layout/Tabs"]
visible = false
layout_mode = 2
theme_override_constants/h_separation = 24
theme_override_constants/v_separation = 14
columns = 2
metadata/_tab_index = 1

[node name="MasterLabel" type="Label" parent="Center/Panel/Layout/Tabs/TAB_AUDIO"]
layout_mode = 2
size_flags_horizontal = 3
text = "OPT_MASTER"

[node name="Master" type="HSlider" parent="Center/Panel/Layout/Tabs/TAB_AUDIO"]
unique_name_in_owner = true
custom_minimum_size = Vector2(260, 0)
layout_mode = 2
size_flags_vertical = 4
value = 80.0

[node name="MusicLabel" type="Label" parent="Center/Panel/Layout/Tabs/TAB_AUDIO"]
layout_mode = 2
size_flags_horizontal = 3
text = "OPT_MUSIC"

[node name="Music" type="HSlider" parent="Center/Panel/Layout/Tabs/TAB_AUDIO"]
unique_name_in_owner = true
custom_minimum_size = Vector2(260, 0)
layout_mode = 2
size_flags_vertical = 4
value = 60.0

[node name="SfxLabel" type="Label" parent="Center/Panel/Layout/Tabs/TAB_AUDIO"]
layout_mode = 2
size_flags_horizontal = 3
text = "OPT_SFX"

[node name="Sfx" type="HSlider" parent="Center/Panel/Layout/Tabs/TAB_AUDIO"]
unique_name_in_owner = true
custom_minimum_size = Vector2(260, 0)
layout_mode = 2
size_flags_vertical = 4
value = 70.0

[node name="TAB_CONTROLS" type="GridContainer" parent="Center/Panel/Layout/Tabs"]
visible = false
layout_mode = 2
theme_override_constants/h_separation = 24
theme_override_constants/v_separation = 14
columns = 2
metadata/_tab_index = 2

[node name="SensitivityLabel" type="Label" parent="Center/Panel/Layout/Tabs/TAB_CONTROLS"]
layout_mode = 2
size_flags_horizontal = 3
text = "OPT_SENSITIVITY"

[node name="Sensitivity" type="SpinBox" parent="Center/Panel/Layout/Tabs/TAB_CONTROLS"]
unique_name_in_owner = true
custom_minimum_size = Vector2(260, 0)
layout_mode = 2
min_value = 10.0
max_value = 200.0
step = 5.0
value = 100.0
format = "%d %%"

[node name="InvertYLabel" type="Label" parent="Center/Panel/Layout/Tabs/TAB_CONTROLS"]
layout_mode = 2
size_flags_horizontal = 3
text = "OPT_INVERT_Y"

[node name="InvertY" type="CheckBox" parent="Center/Panel/Layout/Tabs/TAB_CONTROLS"]
unique_name_in_owner = true
layout_mode = 2

[node name="LanguageLabel" type="Label" parent="Center/Panel/Layout/Tabs/TAB_CONTROLS"]
layout_mode = 2
size_flags_horizontal = 3
text = "OPT_LANGUAGE"

[node name="Language" type="OptionButton" parent="Center/Panel/Layout/Tabs/TAB_CONTROLS"]
unique_name_in_owner = true
custom_minimum_size = Vector2(260, 0)
layout_mode = 2

[node name="Status" type="Label" parent="Center/Panel/Layout"]
unique_name_in_owner = true
layout_mode = 2
horizontal_alignment = 1

[node name="Buttons" type="HBoxContainer" parent="Center/Panel/Layout"]
layout_mode = 2
theme_override_constants/separation = 12
alignment = 2

[node name="Reset" type="Button" parent="Center/Panel/Layout/Buttons"]
unique_name_in_owner = true
layout_mode = 2
text = "BTN_RESET"

[node name="Apply" type="Button" parent="Center/Panel/Layout/Buttons"]
unique_name_in_owner = true
layout_mode = 2
text = "BTN_APPLY"
```

A few format details: `layout_mode` records whether the node is positioned by anchors (1 = anchors, 3 = the root uses anchors too) or by its parent container (2); `anchors_preset = 15` is `PRESET_FULL_RECT` (the editor writes both the preset and the resulting anchors); `metadata/_tab_index` is how the editor remembers tab order; `auto_translate_mode = 2` (disabled) keeps the "100%" label from being looked up in the translation tables.

### The script

```gdscript
# file: settings/settings_menu.gd
class_name SettingsMenu
extends Control
## A settings screen: loads values into the widgets, applies and saves them.

signal settings_applied(settings: Dictionary)

const SAVE_PATH: String = "user://settings.cfg"
const LANGUAGES: Array[String] = ["en", "it"]
const LANGUAGE_NAMES: Array[String] = ["English", "Italiano"]   # each in its own language
const DEFAULTS: Dictionary[String, Variant] = {
	"window_mode": 0, "vsync": true, "ui_scale": 1.0,
	"master": 80.0, "music": 60.0, "sfx": 70.0,
	"sensitivity": 100.0, "invert_y": false, "language": "en",
}

var settings: Dictionary[String, Variant] = DEFAULTS.duplicate()

@onready var tabs: TabContainer = %Tabs
@onready var window_mode: OptionButton = %WindowMode
@onready var vsync: CheckButton = %VSync
@onready var ui_scale: HSlider = %UiScale
@onready var ui_scale_value: Label = %UiScaleValue
@onready var master: HSlider = %Master
@onready var music: HSlider = %Music
@onready var sfx: HSlider = %Sfx
@onready var sensitivity: SpinBox = %Sensitivity
@onready var invert_y: CheckBox = %InvertY
@onready var language: OptionButton = %Language
@onready var status: Label = %Status


func _ready() -> void:
	window_mode.add_item("WINDOW_WINDOWED", 0)        # item texts are translated automatically
	window_mode.add_item("WINDOW_FULLSCREEN", 1)
	for i: int in LANGUAGE_NAMES.size():
		language.add_item(LANGUAGE_NAMES[i], i)
		language.set_item_auto_translate_mode(i, Node.AUTO_TRANSLATE_MODE_DISABLED)

	_load()
	_show(settings)

	ui_scale.value_changed.connect(func(v: float) -> void: ui_scale_value.text = "%d%%" % roundi(v * 100))
	language.item_selected.connect(func(i: int) -> void: TranslationServer.set_locale(LANGUAGES[i]))
	%Apply.pressed.connect(apply)
	%Reset.pressed.connect(func() -> void: _show(DEFAULTS))
	window_mode.grab_focus.call_deferred()             # gamepad players need a focused control


## Puts values into the widgets without triggering their signals.
func _show(values: Dictionary[String, Variant]) -> void:
	window_mode.select(values["window_mode"])
	vsync.set_pressed_no_signal(values["vsync"])
	ui_scale.set_value_no_signal(values["ui_scale"])
	ui_scale_value.text = "%d%%" % roundi(values["ui_scale"] * 100)
	master.set_value_no_signal(values["master"])
	music.set_value_no_signal(values["music"])
	sfx.set_value_no_signal(values["sfx"])
	sensitivity.set_value_no_signal(values["sensitivity"])
	invert_y.set_pressed_no_signal(values["invert_y"])
	var lang_index: int = maxi(0, LANGUAGES.find(values["language"]))
	language.select(lang_index)
	TranslationServer.set_locale(LANGUAGES[lang_index])


func _read() -> Dictionary[String, Variant]:
	return {
		"window_mode": window_mode.get_selected_id(), "vsync": vsync.button_pressed,
		"ui_scale": ui_scale.value, "master": master.value, "music": music.value, "sfx": sfx.value,
		"sensitivity": sensitivity.value, "invert_y": invert_y.button_pressed,
		"language": LANGUAGES[language.selected],
	}


func apply() -> void:
	settings = _read()
	var cfg := ConfigFile.new()
	for key: String in settings:
		cfg.set_value("settings", key, settings[key])
	cfg.save(SAVE_PATH)
	AudioServer.set_bus_volume_db(0, linear_to_db(settings["master"] / 100.0))
	get_window().content_scale_factor = settings["ui_scale"]
	if DisplayServer.get_name() != "headless":
		DisplayServer.window_set_vsync_mode(DisplayServer.VSYNC_ENABLED if settings["vsync"] else DisplayServer.VSYNC_DISABLED)
	status.text = "STATUS_SAVED"
	settings_applied.emit(settings)


func _load() -> void:
	var cfg := ConfigFile.new()
	if cfg.load(SAVE_PATH) != OK:
		return
	for key: String in DEFAULTS:
		settings[key] = cfg.get_value("settings", key, DEFAULTS[key])


func _unhandled_input(event: InputEvent) -> void:
	# Shoulder buttons / Q and E style tab switching for gamepads.
	if event.is_action_pressed("ui_page_down"):
		tabs.select_next_available()
		accept_event()
	elif event.is_action_pressed("ui_page_up"):
		tabs.select_previous_available()
		accept_event()
```

`set_pressed_no_signal()`, `set_value_no_signal()` and `select()` fill the widgets without firing their signals, so loading values never triggers "changed" logic. The language is applied immediately (users want to see it), the rest only on *Apply*.

### Testing it headlessly

The test loads the scene like the game would, then checks the layout and drives the menu with the same input actions a keyboard or gamepad produces: navigate with `ui_down`, change a slider with `ui_right`, switch tabs, open the language drop-down and pick Italian with `ui_accept`, and apply. After each step it prints what changed. A real test suite would `assert()` these values ([guide 14](14-export-debugging-performance-and-testing.md) shows GUT and gdUnit4).

```gdscript
# file: settings/test_menu.gd
extends SceneTree

var menu: SettingsMenu

func press(action: StringName) -> void:
	for pressed: bool in [true, false]:      # buttons act on release
		var e := InputEventAction.new()
		e.action = action
		e.pressed = pressed
		root.push_input(e)
		await process_frame

func focused() -> String:
	var f := root.gui_get_focus_owner()
	return f.name if f else "none"

func check_fit(title: String) -> void:
	# Every label must be at least as wide as its text needs (nothing cut, nothing overflowing).
	var problems: PackedStringArray = []
	var widest := 0
	for l: Node in menu.find_children("*", "Label", true, false):
		var label := l as Label
		if not label.is_visible_in_tree():
			continue
		var needed: float = label.get_combined_minimum_size().x
		widest = maxi(widest, int(needed))
		if needed > label.size.x + 0.5:
			problems.append(label.name)
	var panel: Control = menu.get_node("%Panel")
	print("%s: panel %s, tabs %s, widest label %d px, labels that do not fit: %s" % [title,
		panel.size, (menu.tabs.get_tab_bar().get_tab_rect(0).size.x), widest, problems if problems else "none"])

func _init() -> void:
	DirAccess.remove_absolute(ProjectSettings.globalize_path(SettingsMenu.SAVE_PATH))   # start clean
	menu = (load("res://settings_menu.tscn") as PackedScene).instantiate()
	root.add_child(menu)
	menu.settings_applied.connect(func(s: Dictionary) -> void: print("  settings_applied: ", s))
	await process_frame
	await process_frame

	var visible_rect := root.get_visible_rect()
	var panel: Control = menu.get_node("%Panel")
	print("UI area %s; panel at %s size %s (centered: %s)" % [visible_rect.size, panel.position, panel.size,
		is_equal_approx(panel.get_global_rect().get_center().x, visible_rect.size.x / 2)])
	print("tab titles: ", range(menu.tabs.get_tab_count()).map(func(i: int) -> String: return menu.tabs.get_tab_bar().atr(menu.tabs.get_tab_title(i))))
	check_fit("English, Video tab")

	print("initial focus: ", focused())
	var path: PackedStringArray = [focused()]
	for a: StringName in [&"ui_down", &"ui_down", &"ui_down", &"ui_up"]:
		await press(a)
		path.append(focused())
	print("ui_down x3, ui_up: ", " -> ".join(path))
	await press(&"ui_right")
	await press(&"ui_right")
	print("ui_right x2 on the slider: ui_scale = %.2f, label '%s'" % [menu.ui_scale.value, menu.ui_scale_value.text])

	await press(&"ui_page_down")
	await press(&"ui_page_down")
	print("ui_page_down x2: tab %d (%s)" % [menu.tabs.current_tab, menu.tabs.atr(menu.tabs.get_tab_title(menu.tabs.current_tab))])
	menu.language.grab_focus()
	await press(&"ui_accept")                      # opens the drop-down
	var popup := menu.language.get_popup()
	print("language popup open: %s, items %s" % [popup.visible, range(popup.item_count).map(func(i: int) -> String: return popup.get_item_text(i))])
	await press(&"ui_down")
	await press(&"ui_accept")                      # picks Italiano
	print("locale now: %s, title '%s', tab titles %s" % [TranslationServer.get_locale(),
		menu.get_node("%Panel/Layout/Title").atr(menu.get_node("%Panel/Layout/Title").text),
		range(menu.tabs.get_tab_count()).map(func(i: int) -> String: return menu.tabs.get_tab_bar().atr(menu.tabs.get_tab_title(i)))])
	check_fit("Italian, Controls tab")
	menu.tabs.current_tab = 0
	await process_frame
	check_fit("Italian, Video tab")

	print("sensitivity spin box shows '%s'" % menu.sensitivity.get_line_edit().text)
	(menu.get_node("%Apply") as Button).grab_focus()
	await press(&"ui_accept")
	print("status label: '%s' (shown as '%s')" % [menu.status.text, menu.status.atr(menu.status.text)])
	print("content_scale_factor now %.2f" % root.content_scale_factor)
	var cfg := ConfigFile.new()
	cfg.load(SettingsMenu.SAVE_PATH)
	print("saved file keys: ", cfg.get_section_keys("settings"), " language=", cfg.get_value("settings", "language"))
	quit()
```

```console
$ tail -n +2 settings/settings.csv.txt > settings/settings.csv
$ (godot --headless --path settings --import; true) >/dev/null 2>&1
$ godot --headless --no-header --path settings --script test_menu.gd
UI area (1152.0, 1152.0); panel at (216.0, 355.0) size (720.0, 442.0) (centered: true)
tab titles: ["Video", "Audio", "Controls"]
English, Video tab: panel (720.0, 442.0), tabs 222.0, widest label 125 px, labels that do not fit: none
initial focus: WindowMode
ui_down x3, ui_up: WindowMode -> VSync -> UiScale -> Reset -> UiScale
ui_right x2 on the slider: ui_scale = 1.50, label '150%'
ui_page_down x2: tab 2 (Controls)
language popup open: true, items ["English", "Italiano"]
locale now: it, title 'Impostazioni', tab titles ["Video", "Audio", "Comandi"]
Italian, Controls tab: panel (720.0, 442.0), tabs 222.0, widest label 187 px, labels that do not fit: none
Italian, Video tab: panel (720.0, 442.0), tabs 222.0, widest label 224 px, labels that do not fit: none
sensitivity spin box shows '100 %'
  settings_applied: { "window_mode": 0, "vsync": true, "ui_scale": 1.5, "master": 80.0, "music": 60.0, "sfx": 70.0, "sensitivity": 100.0, "invert_y": false, "language": "it" }
status label: 'STATUS_SAVED' (shown as 'Impostazioni salvate.')
content_scale_factor now 1.50
saved file keys: ["window_mode", "vsync", "ui_scale", "master", "music", "sfx", "sensitivity", "invert_y", "language"] language=it
```

What the run proves:

- The panel is centered, and every label fits, in English and in Italian ("Sincronizzazione verticale" is the widest text, and the two-column grid gave it the room).
- (The "UI area" is 1152×1152 because the headless window is a 64×64 *square* and the project uses the `expand` aspect: the extra height is added to the design size. On a 16:9 window it is 1152×648, as in the screenshots below. A good reminder that `expand` really changes the UI area, and that centered layouts survive it.)
- The initial focus is on the first widget, so a gamepad works from the first frame; `ui_down`/`ui_up` move through the column of widgets (the Balloon strategy finds the controls below, not the labels, because labels are not focusable).
- `ui_right` moves the slider by one `step`; `ui_page_down` (bound to Page Down by default; bind the gamepad shoulder buttons to it in the input map) switches tabs through our `_unhandled_input()`.
- Choosing *Italiano* in the drop-down switched the locale, and all texts, tab titles included, updated without any code: the language menu itself keeps the native names because those items have auto-translation disabled.
- *Apply* saved the file, set the status label (shown translated), and applied the interface size.

The `user://settings.cfg` file it wrote lives in `~/.local/share/godot/app_userdata/G09 Settings Menu/` on Linux.

### Rendering it

The screenshot script renders the same scene in a real window and saves the image. It takes the locale and tab as user arguments (everything after `--` is available in `OS.get_cmdline_user_args()`).

```gdscript
# file: settings/screenshot.gd
extends SceneTree
## Usage: godot --path settings --script screenshot.gd -- <locale> <tab> <output.png>

func _init() -> void:
	var args := OS.get_cmdline_user_args()
	DirAccess.remove_absolute(ProjectSettings.globalize_path(SettingsMenu.SAVE_PATH))   # show the defaults
	var menu: SettingsMenu = (load("res://settings_menu.tscn") as PackedScene).instantiate()
	root.add_child(menu)
	await process_frame
	TranslationServer.set_locale(args[0])
	menu.language.select(SettingsMenu.LANGUAGES.find(args[0]))
	menu.tabs.current_tab = int(args[1])
	for i: int in 5:                                 # let layout, fonts and focus settle
		await process_frame
	await RenderingServer.frame_post_draw
	var image := root.get_texture().get_image()
	image.save_png(args[2])
	print("saved %s (%dx%d)" % [args[2], image.get_width(), image.get_height()])
	quit()
```

```console
$ godot --no-header --path settings --resolution 1152x648 --script screenshot.gd -- en 0 shot_en.png
saved shot_en.png (1152x648)
$ godot --no-header --path settings --resolution 1152x648 --script screenshot.gd -- it 2 shot_it.png
saved shot_it.png (1152x648)
```

![The settings menu in English, Video tab, with the focus outline on the window mode drop-down](images/09-settings-en.png)

![The same menu in Italian, Comandi (Controls) tab: the longer labels still fit](images/09-settings-it.png)

The first image shows the themed panel with its shadow, the three equal-width tabs (`TAB_SIZING_EXPAND`), the label/widget grid and the yellow focus box on the first drop-down. The second shows the Italian texts and the spin box with its `format`.

Look at the V-Sync switch and the "Invert" check box: they are drawn on a blue bar. That is the theme lookup order at work: `CheckButton` and `CheckBox` inherit from `Button`, and the lookup checks *every type of the class hierarchy in our project theme* before falling back to the default theme, so our `Button/styles/normal` beats the default theme's `CheckButton/styles/normal`. To keep the default look for them, add `CheckButton/styles/normal = SubResource(...)` with a `StyleBoxEmpty` (and the same for `hover`, `pressed`, and for `CheckBox`) to the theme. Whenever you style a base type, check its subclasses.

## 31. Legacy you will still see

| Old | Now | Since |
|---|---|---|
| `margin_left`, `margin_top`, … on `Control` (Godot 3) | `offset_left`, `offset_top`, … (anchors are unchanged) | 4.0 |
| `rect_position`, `rect_size`, `rect_min_size` (Godot 3) | `position`, `size`, `custom_minimum_size` | 4.0 |
| `SIZE_FILL | SIZE_EXPAND` written as `3` everywhere | `SIZE_EXPAND_FILL` | 4.0 |
| `add_color_override()`, `add_font_override()`, … (Godot 3) | `add_theme_color_override()`, `add_theme_font_override()`, … | 4.0 |
| `custom_fonts/font = …`, `custom_styles/normal = …` in Godot 3 `.tscn` files | `theme_override_fonts/font`, `theme_override_styles/normal` | 4.0 |
| `DynamicFont` + `DynamicFontData` (Godot 3) | `FontFile` (one resource, any size) and `FontVariation` | 4.0 |
| `Popup.popup_centered()` on a `Control`-based popup (Godot 3) | Popups are `Window`s; same method names | 4.0 |
| `WindowDialog` (Godot 3) | `Window` / `AcceptDialog` | 4.0 |
| `rect_clip_content` | `clip_contents` | 4.0 |
| `Label.percent_visible` | `visible_ratio` | 4.0 |
| `Control.auto_translate` (bool) | `Node.auto_translate_mode` (inherit / always / disabled) | 4.3 |
| `SpinBox.prefix` / `SpinBox.suffix` | `SpinBox.format` (+ `plural_format`); prefix and suffix are deprecated but still work when `format` is empty | 4.8 |
| `button.emit_signal("pressed")` to press a button from code | `BaseButton.press()` (also toggles, plays the sound, honours groups and `disabled`) | 4.8 |
| Font-size loops to fit text in a label | `Label.resize_font_to_fit` with `minimum_font_size` / `maximum_font_size` | 4.8 |
| UI sounds wired with `pressed.connect(play_click)` on every button | Sound theme items (`Button/sounds/pressed_sound`) and `play_theme_sound()` | 4.8 |
| Geometric focus search only (Legacy) | `gui/common/auto_focus_strategy = Balloon` (the default for new 4.8 projects) | 4.8 |
| `DisplayServer.get_display_safe_area()` without arguments | Same, with an optional `screen` argument | 4.8 |

Projects that were created before 4.8 keep `auto_focus_strategy = Legacy` (the setting is absent, so its default 0 applies); only projects created by the 4.8 Project Manager get Balloon. Similarly, upgraded projects keep the old MSDF scaling through `gui/fonts/compatibility/msdf_legacy_scaling`. See [guide 15](15-whats-new-in-4.8-and-migrating.md) for the full migration list.

## 32. Common pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Reading `size`/`position` right after adding a control | Zero or stale values | Wait for `await get_tree().process_frame`, or use the `resized` signal |
| Setting `position`/`size` of a child of a container | Nothing happens, values snap back | Containers own their children's rects: use size flags, `custom_minimum_size`, or the offset transform for animation |
| Expecting `size` to go below the minimum | Control refuses to shrink | Lower `custom_minimum_size`, enable text overrun/`clip_text`, or `resize_font_to_fit` |
| Only `SIZE_EXPAND` without `SIZE_FILL` | Child gets the space but stays small inside it | Use `SIZE_EXPAND_FILL` |
| `SIZE_MAXIMIZE` without `custom_maximum_size` | No effect | Set a maximum size on that axis |
| Full-screen `ColorRect`/`Control` overlay (fade, background) | Clicks stop working everywhere | `mouse_filter = MOUSE_FILTER_IGNORE` on decorations |
| Game input in `_input()` | Clicking a button also shoots | Use `_unhandled_input()` for gameplay |
| No focused control when a menu opens | Gamepad/keyboard does nothing | `grab_focus()` on the first widget (deferred in `_ready()`) |
| Controls added directly under the root `Window` | Arrow keys do not move between them | Give each screen one root `Control` (focus search stays inside a top-level control) |
| Arrow keys jump diagonally in irregular layouts | Focus goes to an unexpected control | Use the Balloon strategy (4.8) or set `focus_neighbor_*` |
| Disabled buttons in the focus path | Focus lands on a disabled button | Expected (accessibility); set `focus_mode = FOCUS_NONE` to skip it |
| Styling `Button` in a project or node theme | `CheckBox`, `CheckButton`, `OptionButton` change too | Add entries for the subclasses, or use a type variation instead of restyling the base type |
| Restyling with dozens of `add_theme_*_override()` calls | Inconsistent look, impossible to change later | Put styles in a `Theme`, use type variations for special cases |
| Wrapping `Label` with no width | One character per line, a very tall label | Give it a width (container expand, anchors, `custom_minimum_size.x`) |
| `RichTextLabel` with no height in a container | Invisible or zero height | `fit_content = true` or a minimum height |
| Untrusted BBCode (chat, mods) | Tag injection, files loaded from disk | Escape `[` as `[lb]`, and restrict `resource_access_flags` (4.8) |
| Sound theme item with an empty `AudioStreamWAV` | No sound | That is the documented way to disable one sound; set a real stream otherwise |
| `play_theme_sound()` expecting it to follow `AudioStreamPlayer` settings | Plays on the wrong bus | UI sounds use `audio/buses/gui_theme_bus` (4.8) |
| `SpinBox.plural_format` ignored | Always singular text | Set `format_auto_translate_mode` to something other than disabled |
| Concatenating translated fragments | Wrong word order in other languages | One string with named placeholders + `format()` |
| `{name}` placeholders with pseudolocalization | Placeholders accented, `format()` fails | Pseudolocalization skips only `%s`-style placeholders |
| Player names or data shown in auto-translated controls | A player named "Play" shows "Gioca" | `auto_translate_mode = AUTO_TRANSLATE_MODE_DISABLED` |
| `tr()` result cached in a variable at startup | Text does not change when the language changes | Set keys on controls (auto-translated), or refresh on `NOTIFICATION_TRANSLATION_CHANGED` |
| Font without the needed script (CJK, Arabic, Cyrillic) | Empty boxes ("tofu") | Add font fallbacks; do not rely on system fallback in shipped games |
| Expecting `format_number()` to add thousands separators | `1234567.5` unchanged | It converts digits only; group digits yourself |
| Headless UI tests with mouse events | Clicks ignored | Send a motion event first, use `push_input(event, true)`, mind the 64×64 headless window (use a stretch mode) |
| `ui_accept` pressed but never released in tests | Button does not fire | Buttons act on release by default: send both |
| Changing `display/window/stretch/*` at runtime via `ProjectSettings` | No effect | Change `get_window().content_scale_*` instead |

## 33. Cheat sheet

```gdscript
# Layout
c.set_anchors_and_offsets_preset(Control.PRESET_FULL_RECT)            # fill parent
c.set_anchors_and_offsets_preset(Control.PRESET_CENTER, Control.PRESET_MODE_KEEP_SIZE)
c.grow_horizontal = Control.GROW_DIRECTION_BOTH                        # grow around the center
c.custom_minimum_size = Vector2(200, 0)
c.custom_maximum_size = Vector2(400, -1)                               # -1 = no maximum
c.size_flags_horizontal = Control.SIZE_EXPAND_FILL                     # in containers
c.size_flags_stretch_ratio = 2.0
c.size_flags_horizontal = Control.SIZE_EXPAND_FILL | Control.SIZE_MAXIMIZE   # 4.8
box.reverse_sort = true                                                # 4.8, BoxContainer
c.offset_transform_enabled = true; c.offset_transform_scale = Vector2(1.1, 1.1)  # animate inside containers
await get_tree().process_frame                                         # before reading sizes

# Input and focus
c.mouse_filter = Control.MOUSE_FILTER_IGNORE   # STOP / PASS / IGNORE
func _gui_input(event: InputEvent) -> void: accept_event()
first_button.grab_focus.call_deferred()
c.focus_neighbor_right = other.get_path()
# project.godot: [gui] common/auto_focus_strategy=1   (Balloon, 4.8)

# Themes
theme.set_stylebox(&"normal", &"Button", sb)
theme.set_type_variation(&"DangerButton", &"Button"); btn.theme_type_variation = &"DangerButton"
btn.add_theme_color_override(&"font_color", Color.RED)
btn.add_theme_sound_override(&"pressed_sound", click)                  # 4.8
theme.set_sound(&"hover_sound", &"Button", hover)                      # 4.8
control.play_theme_sound(stream)                                       # 4.8, bus: audio/buses/gui_theme_bus
ThemeDB.get_default_theme(); ThemeDB.get_project_theme()

# Widgets (4.8 additions)
button.press()
label.resize_font_to_fit = true; label.minimum_font_size = 12; label.maximum_font_size = 48; label.get_rendered_font_size()
rich.resource_access_flags = RichTextLabel.RESOURCE_ACCESS_RESOURCES
spin.format = "%d px"; spin.plural_format = "%d pxs"; spin.format_auto_translate_mode = Node.AUTO_TRANSLATE_MODE_ALWAYS
tabs.tab_sizing = TabBar.TAB_SIZING_EXPAND
tree.add_theme_constant_override(&"scroll_max_sticky_items", 3)
menu.set_item_indeterminate(idx, true)

# Popups and windows
dialog.popup_centered(); dialog.confirmed.connect(_on_ok)
menu.id_pressed.connect(_on_menu_id)
window.close_requested.connect(window.hide)
get_window().content_scale_factor = 1.25                               # UI scale
DisplayServer.get_display_safe_area(get_window().current_screen)       # 4.8: screen param

# Drag and drop / tooltips
func _get_drag_data(at: Vector2) -> Variant: set_drag_preview(preview); return data
func _can_drop_data(at: Vector2, data: Variant) -> bool: return data is Dictionary
func _drop_data(at: Vector2, data: Variant) -> void: pass
func _make_custom_tooltip(for_text: String) -> Object: return card

# Localization
TranslationServer.set_locale("it"); TranslationServer.get_locale(); OS.get_locale()
tr("KEY"); tr("Open", "door"); tr_n("%d file", "%d files", n) % n
tr("GREETING").format({"name": player_name})
node.auto_translate_mode = Node.AUTO_TRANSLATE_MODE_DISABLED
TranslationServer.add_translation(load("res://po/it.po"))
TranslationServer.pseudolocalization_enabled = true; TranslationServer.reload_pseudolocalization()
TranslationServer.format_number("123.5", "ar")
# func _notification(what): if what == NOTIFICATION_TRANSLATION_CHANGED: refresh()

# Accessibility
icon_button.accessibility_name = "Settings"
slider.accessibility_labeled_by_nodes = [slider.get_path_to(label)]
status.accessibility_live = AccessibilityServer.LIVE_POLITE
label.focus_mode = Control.FOCUS_ACCESSIBILITY
```

```console
$ # skip-test (reference only)
$ godot --language it                      # start in Italian
$ godot --accessibility always             # force the accessibility tree on
$ godot --resolution 1280x720              # window size for testing layouts
$ msginit --locale=de --input=messages.pot --output-file=de.po   # new language from the POT
$ msgmerge --update de.po messages.pot     # update after regenerating the POT
```

## 34. Official references

- GUI tutorials index: https://docs.godotengine.org/en/stable/tutorials/ui/index.html
- Size and anchors: https://docs.godotengine.org/en/stable/tutorials/ui/size_and_anchors.html
- Using containers: https://docs.godotengine.org/en/stable/tutorials/ui/gui_containers.html
- Custom GUI controls: https://docs.godotengine.org/en/stable/tutorials/ui/custom_gui_controls.html
- Keyboard/controller navigation and focus: https://docs.godotengine.org/en/stable/tutorials/ui/gui_navigation.html
- GUI skinning and themes: https://docs.godotengine.org/en/stable/tutorials/ui/gui_skinning.html ; theme editor: https://docs.godotengine.org/en/stable/tutorials/ui/gui_using_theme_editor.html ; theme type variations: https://docs.godotengine.org/en/stable/tutorials/ui/gui_theme_type_variations.html
- Using fonts: https://docs.godotengine.org/en/stable/tutorials/ui/gui_using_fonts.html
- BBCode in RichTextLabel: https://docs.godotengine.org/en/stable/tutorials/ui/bbcode_in_richtextlabel.html
- Control node gallery: https://docs.godotengine.org/en/stable/tutorials/ui/control_node_gallery.html
- Multiple resolutions: https://docs.godotengine.org/en/stable/tutorials/rendering/multiple_resolutions.html
- Internationalizing games: https://docs.godotengine.org/en/stable/tutorials/i18n/internationalizing_games.html ; localization using gettext: https://docs.godotengine.org/en/stable/tutorials/i18n/localization_using_gettext.html ; using spreadsheets (CSV): https://docs.godotengine.org/en/stable/tutorials/i18n/localization_using_spreadsheets.html ; pseudolocalization: https://docs.godotengine.org/en/stable/tutorials/i18n/pseudolocalization.html ; locale codes: https://docs.godotengine.org/en/stable/tutorials/i18n/locales.html
- Accessibility: the manual has no dedicated page yet; see the class reference of `AccessibilityServer` and the `accessibility_*` properties of `Control` (https://docs.godotengine.org/en/stable/classes/class_accessibilityserver.html), and the AccessKit build notes in "Compiling for Windows/Linux" for custom builds
- Class reference: `Control`, `Container`, `Theme`, `ThemeDB`, `StyleBoxFlat`, `FontFile`, `FontVariation`, `BaseButton`, `Label`, `RichTextLabel`, `LineEdit`, `TextEdit`, `CodeEdit`, `SpinBox`, `Tree`, `TabContainer`, `PopupMenu`, `Window`, `DisplayServer`, `TranslationServer`, `TextServer`, `AccessibilityServer` at https://docs.godotengine.org/en/stable/classes/
- Godot 4.8 release notes: https://godotengine.org/releases/4.8/ ; upgrading to 4.8: https://docs.godotengine.org/en/latest/tutorials/migrating/upgrading_to_godot_4.8.html
- AccessKit: https://accesskit.dev ; GNU gettext manual: https://www.gnu.org/software/gettext/manual/
