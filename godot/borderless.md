# ウィンドウ枠なし

- Project -> Project Settings...
	- Display
		- Window
			- Borderless


```gdscript
extends Node3D

@onready var button: Button = $Button

func _ready() -> void:
	button.connect("pressed", _on_button_pressed.bind())

func _on_button_pressed() -> void:
	#var window := get_window() // 自ウィンドウならこれでもOK
	var window: Window = get_tree().root
	window.borderless = !window.borderless

```

