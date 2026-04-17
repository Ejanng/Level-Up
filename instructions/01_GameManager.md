# 01 - GameManager.gd - Central Game Controller

**Difficulty:** ⭐ Easy  
**Time:** 15 minutes  
**Assigned to:** Developer 1  

---

## 📝 Overview

`GameManager` is the **heart of the game**. It:
- Tracks day/wave cycles
- Emits signals when day changes or wave starts
- Controls game pause/resume
- Saves/loads game state

Think of it as the **game conductor** - everything coordinates around it.

---

## 📁 File Path

Create: `src/systems/GameManager.gd`

---

## 🎯 Step-by-Step

### **Step 1:** Create the file
- Right-click on `src/systems/` folder
- New Script → `GameManager.gd`

### **Step 2:** Copy this code

```gdscript
extends Node
## Central manager for game state and progression
## Handles day/night cycles, wave coordination, and overall game flow

class_name GameManager

# Signals
signal day_changed(day: int)
signal wave_started(wave_number: int)
signal wave_ended(victory: bool)
signal game_paused
signal game_resumed

# Game state
var current_day: int = 1
var current_wave: int = 0
var is_wave_active: bool = false
var is_paused: bool = false
var game_time: float = 0.0  # Total elapsed time in seconds

# Config
var wave_interval: int = 3  # Wave occurs every X days
var day_duration: float = 60.0  # Seconds per full day (for demo purposes)

# References
var wave_system: Node
var resource_system: Node
var crafting_system: Node
var player: Node
var ui_manager: Node

func _ready() -> void:
	# Get system references
	wave_system = get_tree().root.get_node("Main/WaveSystem")
	resource_system = get_tree().root.get_node("Main/ResourceSystem")
	crafting_system = get_tree().root.get_node("Main/CraftingSystem")
	player = get_tree().root.get_node("Main/Player")
	ui_manager = get_tree().root.get_node("Main/UIManager")
	
	# Subscribe to events
	if player:
		player.died.connect(_on_player_died)

func _process(delta: float) -> void:
	if is_paused:
		return
	
	game_time += delta
	
	# Every X seconds = 1 day
	var new_day = int(game_time / day_duration) + 1
	if new_day != current_day:
		current_day = new_day
		_advance_day()

func _advance_day() -> void:
	day_changed.emit(current_day)
	
	# Check if wave should start
	if current_day % wave_interval == 0 and !is_wave_active:
		_start_wave()

func _start_wave() -> void:
	current_wave += 1
	is_wave_active = true
	wave_started.emit(current_wave)
	
	if wave_system:
		wave_system.spawn_wave(current_wave)

func _on_wave_completed(victory: bool) -> void:
	is_wave_active = false
	wave_ended.emit(victory)
	
	if !victory:
		_on_player_died()

func _on_player_died() -> void:
	pause_game()
	ui_manager.show_game_over_screen(current_day, current_wave)

func pause_game() -> void:
	is_paused = true
	get_tree().paused = true
	game_paused.emit()

func resume_game() -> void:
	is_paused = false
	get_tree().paused = false
	game_resumed.emit()

func get_game_state() -> Dictionary:
	return {
		"current_day": current_day,
		"current_wave": current_wave,
		"game_time": game_time,
		"is_wave_active": is_wave_active
	}
```

### **Step 3:** Save the file
- File → Save or `Ctrl+S`
- You should see no red errors

---

## ✅ Success Criteria

After completing this step:

- [ ] File `src/systems/GameManager.gd` exists
- [ ] No red errors in the editor
- [ ] Signals are defined: `day_changed`, `wave_started`, `wave_ended`, etc.
- [ ] Class has `_ready()`, `_process()`, and helper functions

---

## 🔍 What This Code Does

| Part | Purpose |
|------|---------|
| **Signals** | Broadcast events (day changed, wave started) |
| **game_time** | Tracks elapsed seconds since game start |
| **day_duration** | 60 seconds = 1 game day (for demo) |
| **wave_interval** | Wave spawns every 3 days |
| **_process()** | Ticks game clock, calls `_advance_day()` |
| **pause_game()** | Pauses game tree (freezes physics, timers) |

---

## 🐛 Troubleshooting

**Q: I see red errors in the editor**  
A: Check for typos in class definitions. Ensure `signal` keyword and syntax is exact.

**Q: What's "signals"?**  
A: Signals are Godot's **event system**. When something happens (day changes), emit a signal. Other systems listen and respond.

**Q: Why `get_tree().root.get_node("Main/...")`?**  
A: This finds system nodes that are children of `Main` scene. We'll connect them later in `Main.tscn`.

---

## 📚 Next Step

Move to → [`02_Main_Scene.md`](02_Main_Scene.md)

---

**Tip:** Don't run the game yet! We need other systems first. 🎮
