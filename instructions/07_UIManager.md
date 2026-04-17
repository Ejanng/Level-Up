# 07 - UIManager.gd - HUD & On-Screen Display

**Difficulty:** ⭐⭐ Medium  
**Time:** 30 minutes  
**Assigned to:** Developer 4  

---

## 📝 Overview

`UIManager` creates and updates:
- **HUD labels** (day, wave, health, inventory display)
- **Game over screen** when player dies
- **Crafting instructions** for keybinds
- **Real-time information** updates

---

## 📁 File Path

Create: `src/systems/ui/UIManager.gd`

---

## 🎯 Step-by-Step

### **Step 1:** Create the file

Right-click `src/systems/ui/` → New Script → `UIManager.gd`

### **Step 2:** Copy the code

```gdscript
extends CanvasLayer
## Manages all UI elements and HUD

class_name UIManager

var game_manager: GameManager
var player: Player
var resource_system: Node

# UI Elements
var day_label: Label
var wave_label: Label
var health_label: Label
var inventory_label: Label
var instructions_label: Label
var game_over_label: Label

func _ready() -> void:
	game_manager = get_parent().get_node("GameManager")
	player = get_parent().get_node("Player")
	resource_system = get_parent().get_node("ResourceSystem")

	# Connect signals
	if game_manager:
		game_manager.day_changed.connect(_on_day_changed)
		game_manager.wave_started.connect(_on_wave_started)

	if player:
		player.health_changed.connect(_on_health_changed)

	if resource_system:
		resource_system.inventory_changed.connect(_on_inventory_changed)

	# Create basic UI
	_create_ui()
	print("UIManager initialized")

func _create_ui() -> void:
	# Day counter
	day_label = Label.new()
	day_label.text = "Day: 1"
	day_label.position = Vector2(20, 20)
	day_label.add_theme_font_size_override("font_size", 24)
	add_child(day_label)

	# Wave counter
	wave_label = Label.new()
	wave_label.text = "Wave: 0"
	wave_label.position = Vector2(20, 50)
	wave_label.add_theme_font_size_override("font_size", 24)
	add_child(wave_label)

	# Health display
	health_label = Label.new()
	health_label.text = "Health: 50/50"
	health_label.position = Vector2(20, 80)
	health_label.add_theme_font_size_override("font_size", 24)
	add_child(health_label)

	# Inventory display
	inventory_label = Label.new()
	inventory_label.text = "Inventory: Wood:10, Stone:5, Fiber:3"
	inventory_label.position = Vector2(20, 110)
	inventory_label.add_theme_font_size_override("font_size", 18)
	add_child(inventory_label)

	# Instructions
	instructions_label = Label.new()
	instructions_label.text = "Crafting: 1=Spear(5W+2S), 2=Armor(10F+3MS), 3=Potion(3F) | H=Use Potion | Space=Attack | ESC=Pause"
	instructions_label.position = Vector2(20, 500)
	instructions_label.add_theme_font_size_override("font_size", 14)
	add_child(instructions_label)

	# Game over label (hidden initially)
	game_over_label = Label.new()
	game_over_label.text = "GAME OVER"
	game_over_label.position = Vector2(350, 250)
	game_over_label.add_theme_font_size_override("font_size", 48)
	game_over_label.visible = false
	add_child(game_over_label)

func _process(_delta: float) -> void:
	# Update HUD every frame
	_update_hud()

func _update_hud() -> void:
	if game_manager and day_label:
		day_label.text = "Day: %d" % game_manager.current_day
		wave_label.text = "Wave: %d" % game_manager.current_wave

	if player and health_label:
		health_label.text = "Health: %d/%d" % [player.health, player.max_health]

	if resource_system and inventory_label:
		var inv = resource_system.get_inventory()
		var inv_text = "Inventory: "
		var items = []
		for item_name in inv:
			items.append("%s:%d" % [item_name, inv[item_name]])
		if items.is_empty():
			inv_text += "[EMPTY]"
		else:
			inv_text += ", ".join(items)
		inventory_label.text = inv_text

func _on_day_changed(day: int) -> void:
	print("--- Day %d started ---" % day)

func _on_wave_started(wave_number: int) -> void:
	print("[WAVE %d] ENEMIES INCOMING!" % wave_number)

func _on_health_changed(new_health: int) -> void:
	print("Health changed: %d" % new_health)

func _on_inventory_changed() -> void:
	pass  # HUD updates automatically in _process()

func show_game_over_screen(day: int, wave: int) -> void:
	if game_over_label:
		game_over_label.text = "GAME OVER\nDay: %d, Wave: %d\nPress R to reload or close to exit" % [day, wave]
		game_over_label.visible = true
	print("GAME OVER - Day: %d, Wave: %d" % [day, wave])

func show_crafting_menu() -> void:
	print("Crafting menu placeholder")
	# TODO: Implement crafting UI

func show_inventory() -> void:
	print("Inventory menu placeholder")
	# TODO: Implement detailed inventory UI
```

### **Step 3:** Assign to scene

In `Main.tscn`:
1. Select `UIManager` node (CanvasLayer type)
2. Assign script: `src/systems/ui/UIManager.gd`

### **Step 4:** Test it

Run the game. You should see:
- **Top-left:** Day counter, Wave counter
- **Next line:** Health display
- **Below:** Current inventory list
- **Bottom:** Crafting instructions

---

## ✅ Success Criteria

- [ ] No errors in console
- [ ] "UIManager initialized" prints
- [ ] HUD displays at top-left
- [ ] Day counter increments every ~60 seconds
- [ ] Wave counter increments on wave spawn
- [ ] Health updates when player takes/heals damage
- [ ] Inventory list updates in real-time

---

## 🔍 Label Positioning

All positions are screen-space:
- `(20, 20)` = top-left
- `(20, 500)` = bottom (for instructions)
- `(350, 250)` = center (for game over)

Adjust X/Y for your desired layout.

---

## 📊 HUD Updates

| Element | Updates When |
|---------|--------------|
| Day | GameManager.day_changed signal |
| Wave | GameManager.wave_started signal |
| Health | Player.health_changed signal |
| Inventory | ResourceSystem.inventory_changed signal |

---

## 🐛 Troubleshooting

**Q: Labels all overlap**  
A: Adjust position values (Y coordinate especially) to spread them out.

**Q: Inventory shows empty**  
A: Check that starting resources were added in Main.gd `_start_new_game()`.

**Q: Text too small/large**  
A: Adjust `font_size` override: `add_theme_font_size_override("font_size", 24)`

---

## 📚 Next Step

Move to → [`08_SaveSystem.md`](08_SaveSystem.md)

---

**Tip:** You now have a professional HUD! Test by watching numbers change. 🎮
