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
