# window hover

```gdscript
var window := get_window()

func _ready() -> void:
	window.mouse_entered.connect(_on_window_mouse_entered.bind())
	window.mouse_exited.connect(_on_window_mouse_exited.bind())
```
