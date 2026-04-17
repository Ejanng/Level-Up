# 08 - SaveSystem.gd - Save & Load Game State

**Difficulty:** ⭐⭐⭐ Hard  
**Time:** 25 minutes  
**Assigned to:** Developer 4  

---

## 📝 Overview

`SaveSystem` provides:
- **Saving** game state to JSON file
- **Loading** previous saves
- **Auto-save** every 60 seconds
- **Game persistence** between sessions

---

## 📁 File Path

Create: `src/systems/save/SaveSystem.gd`

---

## 🎯 Step-by-Step

### **Step 1:** Create the file

Right-click `src/systems/save/` → New Script → `SaveSystem.gd`

### **Step 2:** Copy the code

```gdscript
extends Node
## Handles game save and load functionality
## Saves game state to JSON files

class_name SaveSystem

const SAVE_DIR = "user://survival_waves_saves/"
const SAVE_FILE = SAVE_DIR + "autosave.json"

var game_manager: GameManager
var player: Player
var resource_system: Node

func _ready() -> void:
	# Create save directory if needed
	if not DirAccess.dir_exists_absolute(SAVE_DIR):
		DirAccess.make_abs_absolute(SAVE_DIR)
	
	game_manager = get_parent().get_node("GameManager")
	player = get_parent().get_node("Player")
	resource_system = get_parent().get_node("ResourceSystem")
	
	print("SaveSystem initialized - Save path: %s" % SAVE_DIR)

func save_game() -> bool:
	var save_data = {
		"timestamp": Time.get_ticks_msec(),
		"version": "1.0",
		"game_state": game_manager.get_game_state(),
		"player_state": player.get_player_state(),
		"inventory": resource_system.get_inventory_state()
	}
	
	var json = JSON.new()
	var file = FileAccess.open(SAVE_FILE, FileAccess.WRITE)
	if file:
		file.store_string(json.stringify(save_data))
		print("Game saved to %s" % SAVE_FILE)
		return true
	else:
		push_error("Failed to save game!")
		return false

func load_game() -> bool:
	if not FileAccess.file_exists(SAVE_FILE):
		print("No save file found at %s" % SAVE_FILE)
		return false
	
	var file = FileAccess.open(SAVE_FILE, FileAccess.READ)
	if file:
		var json = JSON.new()
		json.parse(file.get_as_text())
		var save_data = json.data
		
		# Restore game state
		if save_data and "game_state" in save_data:
			_restore_game_state(save_data["game_state"])
			_restore_player_state(save_data["player_state"])
			_restore_inventory(save_data["inventory"])
			print("Game loaded successfully!")
			return true
	
	print("Failed to load game!")
	return false

func _restore_game_state(state: Dictionary) -> void:
	game_manager.current_day = state.get("current_day", 1)
	game_manager.current_wave = state.get("current_wave", 0)
	game_manager.game_time = state.get("game_time", 0.0)
	print("Restored game state: Day %d, Wave %d" % [game_manager.current_day, game_manager.current_wave])

func _restore_player_state(state: Dictionary) -> void:
	if "health" in state:
		player.health = state["health"]
	if "position" in state:
		player.global_position = state["position"]
	print("Restored player: Health %d at %s" % [player.health, player.global_position])

func _restore_inventory(inv_state: Dictionary) -> void:
	if "inventory" in inv_state:
		resource_system.inventory = inv_state["inventory"].duplicate()
		resource_system.current_inventory_weight = inv_state.get("weight", 0)
		print("Restored inventory with %d item types" % resource_system.inventory.size())

func delete_save() -> bool:
	if FileAccess.file_exists(SAVE_FILE):
		DirAccess.remove_absolute(SAVE_FILE)
		print("Save file deleted")
		return true
	return false
```

### **Step 3:** Assign to scene

In `Main.tscn`:
1. Select `SaveSystem` node
2. Assign script: `src/systems/save/SaveSystem.gd`

### **Step 4:** Add save keybinds to Main.gd

In `src/scenes/Main.gd`, add this to the `_input()` function:

```gdscript
func _input(event: InputEvent) -> void:
	if event.is_action_pressed("ui_cancel"):  # ESC key
		game_manager.pause_game() if !game_manager.is_paused else game_manager.resume_game()
	
	if event is InputEventKey and event.pressed:
		if event.physical_keycode == KEY_S:
			save_system.save_game()
		elif event.physical_keycode == KEY_L:
			save_system.load_game()
		elif event.physical_keycode == KEY_C:
			ui_manager.show_crafting_menu()
		elif event.physical_keycode == KEY_I:
			ui_manager.show_inventory()
```

Add to Main scene setup in `Main.gd` under `_ready()`:

```gdscript
	# Auto-save periodically
	var save_timer = Timer.new()
	save_timer.wait_time = 60.0  # Auto-save every 60 seconds
	save_timer.timeout.connect(save_system.save_game)
	add_child(save_timer)
	save_timer.start()
```

### **Step 5:** Test it

Run the game:
- Press **S** → Console shows `Game saved to...`
- Press **L** → Shows `No save file found` (first time)
- Play for 60 seconds → Auto-save triggers
- Restart game, press **L** → Should show `Game loaded successfully!`

---

## ✅ Success Criteria

- [ ] No errors in console
- [ ] "SaveSystem initialized" prints
- [ ] Pressing **S** saves game (check console)
- [ ] Pressing **L** loads game (or says no save)
- [ ] After 60 seconds, auto-save happens
- [ ] Restarting game and pressing **L** loads previous state
- [ ] Day, Wave, Health, and Inventory restored correctly

---

## 📊 Save File Format

Generated JSON at `user://survival_waves_saves/autosave.json`:

```json
{
  "timestamp": 1234567890,
  "version": "1.0",
  "game_state": {
    "current_day": 5,
    "current_wave": 1,
    "game_time": 240.5,
    "is_wave_active": false
  },
  "player_state": {
    "health": 45,
    "position": [400, 300],
    "inventory": {...}
  },
  "inventory": {...}
}
```

---

## 🔍 Save Location

- **Windows:** `%APPDATA%\Godot\app_userdata\survival_waves_saves\`
- **Mac:** `~/Library/Application Support/Godot/app_userdata/survival_waves_saves/`
- **Linux:** `~/.local/share/godot/app_userdata/survival_waves_saves/`

---

## 🐛 Troubleshooting

**Q: "Failed to save game!"**  
A: Check that save directory path is valid. Try opening `user://` in Godot file browser.

**Q: Load doesn't restore state**  
A: Ensure all systems (GameManager, Player, ResourceSystem) are initialized before loading.

**Q: Inventory not saving**  
A: Check that `get_inventory_state()` returns proper dictionary with "inventory" and "weight" keys.

---

## 📚 Next Step

Move to → [`09_Resource_Pickup.md`](09_Resource_Pickup.md)

---

**Tip:** Your game now persists! Players can now close and resume later. 🎮
