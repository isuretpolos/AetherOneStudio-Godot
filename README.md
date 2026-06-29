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
