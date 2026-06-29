# AetherOneStudio-Godot
AetherOne Studio Radionics Device Simulator

## Choice of Technology
- Godot 4.7 (or higher in future)
- lua-gdextension (Perfecto-Cat), for scripting
- GDExtension serial port plugin, for accessing ESP32 and use it as TRNG / Output Broadcast

## User Interface
````
VSplitContainer  # outer (top area | bottom dock)
├── HSplitContainer  # top row
│   ├── HSplitContainer  # toolbox | canvas
│   │   ├── Panel  # TOOLBOX
│   │   │   └── VBoxContainer
│   │   │       ├── Button (text="Select", icon=...)
│   │   │       ├── Button (text="Rectangle Zone")
│   │   │       ├── Button (text="Circle Zone")
│   │   │       └── ...  # one per tool
│   │   │
│   │   └── PanelContainer  # CANVAS / schematic area
│   │       └── SchematicCanvas (extends Control)
│   │           # custom script, _draw() calls,
│   │           # or child Control nodes per
│   │           # well/switch/LED placed by code
│   │
│   └── Panel  # PROPERTIES (right)
│       └── VBoxContainer
│           ├── Label ("Broadcast Switch")
│           ├── Tree  # key/value rows:
│           │         #   ID, Type, Label, State...
│           └── VBoxContainer  # "Script Events" list
│               ├── HBoxContainer (Label "onTurnLeft" + Label "handler()")
│               └── ...
│
└── TabContainer  # bottom dock, tabbed
    ├── HSplitContainer  # tab: "Code editor"
    │   ├── ItemList  # file list: behaviors.ts,
    │   │             # wells.ts, diagnostic.ts...
    │   └── CodeEdit  # built-in syntax-highlighted
    │                 # code editor node
    │
    ├── ItemList  # tab: "Event log"
    │
    └── PanelContainer  # tab: "Simulation"
        └── VBoxContainer
            ├── (indicator dots — ColorRect/TextureRect)
            └── (resonance meter — custom Control,
                 _draw() arc + needle)
````

### Runtime Background Import

Users can import their own background images during runtime. These images are not stored as Godot project resources. They are copied into the user project folder and referenced from the saved device definition.

The recommended structure is:

```text
user://projects/MyPanel/
  project.json
  assets/
    backgrounds/
      wood_panel.png
```

The project file should store relative paths only:

```json
{
  "background": {
    "src": "assets/backgrounds/wood_panel.png",
    "mode": "cover",
    "opacity": 1.0,
    "locked": true
  }
}
```

This avoids saving fragile absolute paths such as:

```text
C:\Users\User\Desktop\wood_panel.png
```

It also avoids tying the project to Godot’s internal `res://` resources.

### Runtime Loading Example

```gdscript
class_name StudioProject
extends RefCounted

var root_path: String
var data: Dictionary = {}

func resolve_asset(path: String) -> String:
	return root_path.path_join(path)
```

In editor mode:

```gdscript
var project := StudioProject.new()
project.root_path = "user://projects/MyPanel/"
```

In portable simulation mode:

```gdscript
var project := StudioProject.new()
project.root_path = OS.get_executable_path().get_base_dir().path_join("MyPanel/")
```

Importing a background:

```gdscript
func import_background(source_path: String) -> void:
	var target_relative := "assets/backgrounds/" + source_path.get_file()
	var target_absolute := project.resolve_asset(target_relative)

	DirAccess.make_dir_recursive_absolute(
		ProjectSettings.globalize_path(project.resolve_asset("assets/backgrounds"))
	)

	var bytes := FileAccess.get_file_as_bytes(source_path)

	var file := FileAccess.open(target_absolute, FileAccess.WRITE)
	if file == null:
		push_error("Could not write background file: " + target_absolute)
		return

	file.store_buffer(bytes)
	file.close()

	project.data["background"] = {
		"src": target_relative,
		"mode": "cover",
		"opacity": 1.0,
		"locked": true
	}

	load_background(target_absolute)
```

Loading the background:

```gdscript
func load_background(path: String) -> void:
	var image := Image.load_from_file(path)
	if image == null:
		push_error("Could not load background: " + path)
		return

	var texture := ImageTexture.create_from_image(image)
	$BackgroundRect.texture = texture
```

### Portable Simulation

A device can later be exported as a portable simulation package:

```text
MyPanel/
  project.json
  assets/
    backgrounds/
      wood_panel.png
    symbols/
    witnesses/
```

Because assets are referenced with relative paths, the same device definition can run from the editor project folder or from a portable simulation folder.

The resolver changes, but the project data stays the same.

### Runtime Shape Editing

AetherOne Studio Godot supports drawing editable elements on top of the imported background. These elements are not burned into the background image. They are stored as separate runtime objects and can later be moved, resized, edited, hidden, locked, deleted, or interpreted by the simulation layer.

Supported base elements:

- circle / sphere
- rectangle
- polygon

The background remains an image layer. The editable elements are vector-like objects placed above it.

Recommended node structure:

StudioEditor
  BackgroundRect      # TextureRect
  ShapeCanvas         # Control, draws circles / rectangles / polygons
  SelectionOverlay    # optional Control for handles / outlines

Each element is stored in the project file as data:

{
  "elements": [
    {
      "id": "sphere_001",
      "type": "circle",
      "x": 320,
      "y": 220,
      "radius": 80,
      "fill": "#44ccff33",
      "stroke": "#44ccffff",
      "stroke_width": 2,
      "locked": false
    },
    {
      "id": "rect_001",
      "type": "rectangle",
      "x": 120,
      "y": 100,
      "width": 240,
      "height": 140,
      "fill": "#ffffff22",
      "stroke": "#ffffffff",
      "stroke_width": 2,
      "locked": false
    },
    {
      "id": "poly_001",
      "type": "polygon",
      "points": [
        { "x": 500, "y": 200 },
        { "x": 620, "y": 260 },
        { "x": 560, "y": 360 }
      ],
      "fill": "#ffcc0033",
      "stroke": "#ffcc00ff",
      "stroke_width": 2,
      "locked": false
    }
  ]
}

Example ShapeCanvas.gd:

extends Control

var elements: Array[Dictionary] = []
var selected_id: String = ""
var dragging := false
var drag_offset := Vector2.ZERO

func _draw() -> void:
	for element in elements:
		match element.get("type", ""):
			"circle":
				_draw_circle_element(element)
			"rectangle":
				_draw_rectangle_element(element)
			"polygon":
				_draw_polygon_element(element)

	if selected_id != "":
		_draw_selection(selected_id)

func _draw_circle_element(e: Dictionary) -> void:
	var pos := Vector2(e["x"], e["y"])
	var radius := float(e["radius"])
	var fill := Color(e.get("fill", "#ffffff33"))
	var stroke := Color(e.get("stroke", "#ffffffff"))
	var stroke_width := float(e.get("stroke_width", 2))

	draw_circle(pos, radius, fill)
	draw_arc(pos, radius, 0, TAU, 96, stroke, stroke_width)

func _draw_rectangle_element(e: Dictionary) -> void:
	var rect := Rect2(
		Vector2(e["x"], e["y"]),
		Vector2(e["width"], e["height"])
	)

	var fill := Color(e.get("fill", "#ffffff33"))
	var stroke := Color(e.get("stroke", "#ffffffff"))
	var stroke_width := float(e.get("stroke_width", 2))

	draw_rect(rect, fill, true)
	draw_rect(rect, stroke, false, stroke_width)

func _draw_polygon_element(e: Dictionary) -> void:
	var points := PackedVector2Array()

	for p in e["points"]:
		points.append(Vector2(p["x"], p["y"]))

	var fill := Color(e.get("fill", "#ffffff33"))
	var stroke := Color(e.get("stroke", "#ffffffff"))
	var stroke_width := float(e.get("stroke_width", 2))

	draw_colored_polygon(points, fill)

	for i in points.size():
		var a := points[i]
		var b := points[(i + 1) % points.size()]
		draw_line(a, b, stroke, stroke_width)

func _gui_input(event: InputEvent) -> void:
	if event is InputEventMouseButton:
		if event.button_index == MOUSE_BUTTON_LEFT:
			if event.pressed:
				selected_id = _find_element_at(event.position)
				if selected_id != "":
					dragging = true
					drag_offset = event.position - _get_element_position(selected_id)
			else:
				dragging = false

	if event is InputEventMouseMotion and dragging and selected_id != "":
		_move_element(selected_id, event.position - drag_offset)
		queue_redraw()

func _find_element_at(pos: Vector2) -> String:
	for i in range(elements.size() - 1, -1, -1):
		var e := elements[i]

		if e.get("locked", false):
			continue

		match e.get("type", ""):
			"circle":
				var center := Vector2(e["x"], e["y"])
				if center.distance_to(pos) <= float(e["radius"]):
					return e["id"]

			"rectangle":
				var rect := Rect2(
					Vector2(e["x"], e["y"]),
					Vector2(e["width"], e["height"])
				)
				if rect.has_point(pos):
					return e["id"]

			"polygon":
				var points := PackedVector2Array()
				for p in e["points"]:
					points.append(Vector2(p["x"], p["y"]))

				if Geometry2D.is_point_in_polygon(pos, points):
					return e["id"]

	return ""

func _get_element_position(id: String) -> Vector2:
	for e in elements:
		if e["id"] == id:
			match e["type"]:
				"circle":
					return Vector2(e["x"], e["y"])
				"rectangle":
					return Vector2(e["x"], e["y"])
				"polygon":
					return Vector2(e["points"][0]["x"], e["points"][0]["y"])

	return Vector2.ZERO

func _move_element(id: String, new_pos: Vector2) -> void:
	for e in elements:
		if e["id"] != id:
			continue

		match e["type"]:
			"circle":
				e["x"] = new_pos.x
				e["y"] = new_pos.y

			"rectangle":
				e["x"] = new_pos.x
				e["y"] = new_pos.y

			"polygon":
				var old_pos := Vector2(e["points"][0]["x"], e["points"][0]["y"])
				var delta := new_pos - old_pos

				for p in e["points"]:
					p["x"] += delta.x
					p["y"] += delta.y

		return

func _draw_selection(id: String) -> void:
	for e in elements:
		if e["id"] != id:
			continue

		match e["type"]:
			"circle":
				var pos := Vector2(e["x"], e["y"])
				var radius := float(e["radius"])
				draw_arc(pos, radius + 4, 0, TAU, 96, Color.WHITE, 1.5)

			"rectangle":
				var rect := Rect2(
					Vector2(e["x"], e["y"]),
					Vector2(e["width"], e["height"])
				).grow(4)

				draw_rect(rect, Color.WHITE, false, 1.5)

			"polygon":
				for p in e["points"]:
					draw_circle(Vector2(p["x"], p["y"]), 5, Color.WHITE)

		return

Resizing should be implemented with handles:

- rectangles: corner handles
- circles / spheres: radius handle
- polygons: draggable points

The editor state should be stored separately from the actual simulation objects:

{
  "editor": {
    "selected_element_id": "rect_001",
    "snap_to_grid": true,
    "grid_size": 16
  },
  "elements": []
}

Later, these shapes can become radionics components, not just visual decorations:

{
  "id": "sphere_001",
  "type": "circle",
  "role": "field_emitter",
  "label": "Witness Field",
  "x": 320,
  "y": 220,
  "radius": 80,
  "rate": "Vital Field",
  "broadcast_enabled": true,
  "simulation_active": true
}

This keeps the runtime editor simple at the beginning, while allowing the simulation mode to interpret selected shapes as active radionics elements later.

### Copying and Rotating Part of the Background Image

For interactive radionics components, AetherOne Studio Godot can copy a region from the imported background and turn it into an active runtime element.

Example use case:

The user imports a background image of a radionics panel. In editor mode, the user draws a circle over an existing knob. AetherOne Studio copies the circular region below that element. During simulation mode, that copied knob image is rendered as a separate sprite and can rotate independently.

The original background remains unchanged. The copied knob becomes an active visual/simulation element.

Recommended model:

{
  "elements": [
    {
      "id": "knob_001",
      "type": "circle",
      "role": "rotating_knob",
      "x": 420,
      "y": 260,
      "radius": 64,
      "source": "background",
      "captured_texture": "assets/generated/knob_001.png",
      "rotation_degrees": 0,
      "simulation_active": true
    }
  ]
}

Recommended node structure:

StudioSimulation
  BackgroundRect        # TextureRect, full imported background
  DynamicElementLayer   # Node2D, contains rotating copied parts
    knob_001            # Sprite2D, copied knob texture

Example Godot implementation:

extends Node2D

var background_image: Image
var background_texture_path: String = "user://projects/MyPanel/assets/backgrounds/panel.png"
var generated_asset_dir: String = "user://projects/MyPanel/assets/generated"

var elements: Array[Dictionary] = [
	{
		"id": "knob_001",
		"type": "circle",
		"role": "rotating_knob",
		"x": 420,
		"y": 260,
		"radius": 64,
		"captured_texture": "",
		"rotation_degrees": 0.0,
		"simulation_active": true
	}
]

@onready var dynamic_element_layer: Node2D = $DynamicElementLayer

func _ready() -> void:
	load_background_image(background_texture_path)
	capture_all_rotating_knobs()
	create_simulation_sprites()

func load_background_image(path: String) -> void:
	background_image = Image.load_from_file(path)

	if background_image == null:
		push_error("Could not load background image: " + path)
		return

func capture_all_rotating_knobs() -> void:
	for element in elements:
		if element.get("role", "") == "rotating_knob":
			capture_circle_from_background(element)

func capture_circle_from_background(element: Dictionary) -> void:
	if background_image == null:
		push_error("No background image loaded.")
		return

	DirAccess.make_dir_recursive_absolute(ProjectSettings.globalize_path(generated_asset_dir))

	var center := Vector2i(int(element["x"]), int(element["y"]))
	var radius := int(element["radius"])
	var diameter := radius * 2

	var source_rect := Rect2i(
		center.x - radius,
		center.y - radius,
		diameter,
		diameter
	)

	source_rect = source_rect.intersection(
		Rect2i(Vector2i.ZERO, background_image.get_size())
	)

	var cropped := background_image.get_region(source_rect)

	var circular := Image.create(
		cropped.get_width(),
		cropped.get_height(),
		false,
		Image.FORMAT_RGBA8
	)

	for y in cropped.get_height():
		for x in cropped.get_width():
			var local := Vector2(x, y)
			var local_center := Vector2(cropped.get_width(), cropped.get_height()) * 0.5
			var distance := local.distance_to(local_center)

			if distance <= radius:
				circular.set_pixel(x, y, cropped.get_pixel(x, y))
			else:
				circular.set_pixel(x, y, Color(0, 0, 0, 0))

	var target_path := generated_asset_dir.path_join(str(element["id"]) + ".png")
	var save_error := circular.save_png(target_path)

	if save_error != OK:
		push_error("Could not save captured knob texture: " + target_path)
		return

	element["captured_texture"] = target_path

func create_simulation_sprites() -> void:
	for element in elements:
		if element.get("role", "") != "rotating_knob":
			continue

		var texture_path := str(element.get("captured_texture", ""))

		if texture_path == "":
			continue

		var image := Image.load_from_file(texture_path)

		if image == null:
			push_error("Could not load captured texture: " + texture_path)
			continue

		var texture := ImageTexture.create_from_image(image)

		var sprite := Sprite2D.new()
		sprite.name = element["id"]
		sprite.texture = texture
		sprite.position = Vector2(element["x"], element["y"])
		sprite.centered = true
		sprite.rotation_degrees = float(element.get("rotation_degrees", 0.0))

		dynamic_element_layer.add_child(sprite)

func rotate_knob(id: String, degrees: float) -> void:
	for element in elements:
		if element["id"] != id:
			continue

		element["rotation_degrees"] = degrees

		var sprite := dynamic_element_layer.get_node_or_null(id) as Sprite2D

		if sprite != null:
			sprite.rotation_degrees = degrees

		return

func rotate_knob_by_rate(id: String, rate_value: float) -> void:
	var degrees := fmod(rate_value * 360.0, 360.0)
	rotate_knob(id, degrees)

func simulate_example() -> void:
	rotate_knob("knob_001", 45.0)

Important detail:

The copied part should be generated when the element is created or when the user explicitly chooses "Capture From Background". Do not crop from the background every frame.

Better editor workflow:

1. User imports a background.
2. User draws a circle over a knob.
3. User assigns role: rotating_knob.
4. User clicks "Capture From Background".
5. AetherOne Studio saves assets/generated/knob_001.png.
6. Simulation mode hides or covers the original knob if needed.
7. Simulation mode renders the copied knob as a Sprite2D.
8. Sprite2D rotates independently.

Optional: covering the original knob area

If the original knob remains visible below the rotating copy, it may look wrong. You have three choices:

1. Accept it if the copied knob fully covers the same area.
2. Draw an opaque background-colored circle under the rotating sprite.
3. Generate a cleaned background layer later.

For a first version, option 1 is enough if the copied sprite is exactly aligned with the original knob.

Optional element data with capture information:

{
  "id": "knob_001",
  "type": "circle",
  "role": "rotating_knob",
  "x": 420,
  "y": 260,
  "radius": 64,
  "capture": {
    "source": "background",
    "asset": "assets/generated/knob_001.png",
    "shape": "circle"
  },
  "simulation": {
    "active": true,
    "rotation_degrees": 0,
    "min_degrees": 0,
    "max_degrees": 360,
    "input": "rate_value"
  }
}

This creates a bridge between the visual editor and the radionics simulation model. A drawn circle is no longer only a helper shape. It can become an active simulation object.
