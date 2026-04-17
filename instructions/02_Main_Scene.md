# 02 - Main Scene Setup & Player Node

**Difficulty:** ⭐ Easy  
**Time:** 20 minutes  
**Assigned to:** Developer 1  

---

## 📝 Overview

The **Main scene** is the entry point. We'll:
1. Create `Main.tscn` scene
2. Add all system nodes as children
3. Add a Player node with camera
4. Create placeholder visuals

---

## 📁 File Paths

Create:
- `src/scenes/Main.tscn` (scene file)
- `src/scenes/Main.gd` (scene controller script)
- `src/systems/player/Player.gd` (player character)

---

## 🎯 Step-by-Step

### **Step 1:** Create Main.tscn

1. Right-click `src/scenes/` folder
2. New Scene → `Node2D` type
3. Rename root node to `Main`
4. Attach script: `src/scenes/Main.gd` (we'll create it next)
5. Save as `Main.tscn` in `src/scenes/`

### **Step 2:** Add child nodes to Main scene

In the Scene tree (left panel), add these children to `Main`:

```
Main (Node2D)
├── GameManager (Node)
├── ResourceSystem (Node)
├── CraftingSystem (Node)
├── WaveSystem (Node)
├── SaveSystem (Node)
├── UIManager (CanvasLayer)
├── Player (CharacterBody2D)
└── Enemies (Node2D)
```

**Attach scripts to each:**
- GameManager → `src/systems/GameManager.gd`
- ResourceSystem → (we'll create later)
- CraftingSystem → (we'll create later)
- WaveSystem → (we'll create later)
- SaveSystem → (we'll create later)
- UIManager → (we'll create later)
- Player → `src/systems/player/Player.gd` (create next)

### **Step 3:** Configure Player node

Select `Player` node:
- Set position to `(400, 300)`
- Add child: `CollisionShape2D`
  - Shape: `CircleShape2D`, radius `25`
- Add child: `Sprite2D`
  - Texture: Drag `icon.svg` from file browser
- Add child: `Camera2D`
  - Enable "Current"

### **Step 4:** Add environment visuals

Add to `Main` node:
- New `Node2D` child named `Resources`

Add to `Resources` node:
- `Area2D` named `Resource1` at position `(200, 200)`
  - Add `CollisionShape2D` with `RectangleShape2D` (size 32x32)
  - Add `Sprite2D` with colored square (blue = wood)
  
- `Area2D` named `Resource2` at position `(600, 200)`
  - Same collision shape
  - Add `Sprite2D` with brown square (stone)

### **Step 5:** Your scene should look like this

```
Main (Node2D)
├── GameManager
├── ResourceSystem
├── CraftingSystem
├── WaveSystem
├── SaveSystem
├── UIManager (CanvasLayer)
└── Player (CharacterBody2D)
    ├── CollisionShape2D
    ├── Sprite2D (icon.svg texture)
    └── Camera2D (current = true)
├── Enemies
└── Resources (Node2D)
    ├── Resource1 (Area2D)
    │   ├── CollisionShape2D
    │   └── Sprite2D
    └── Resource2 (Area2D)
        ├── CollisionShape2D
        └── Sprite2D
```

---

## 🎯 Step 6: Create Player.gd

Create: `src/systems/player/Player.gd`

```gdscript
extends CharacterBody2D
## Player character controller
## Handles movement, health, inventory interaction

class_name Player

signal died
signal health_changed(new_health: int)

var health: int = 50
var max_health: int = 50
var move_speed: float = 200.0
var attack_damage: int = 10
var attack_cooldown: float = 0.5

var inventory: Node  # ResourceSystem
var is_attacking: bool = false
var can_attack: bool = true
var _last_input_vector: Vector2 = Vector2.ZERO

func _ready() -> void:
	inventory = get_parent().get_node("ResourceSystem")
	print("Player initialized at position: %s" % global_position)

func _physics_process(delta: float) -> void:
	if health <= 0:
		return
	
	# Movement - Direct key input
	var input_vector = Vector2.ZERO
	if Input.is_key_pressed(KEY_W) or Input.is_key_pressed(KEY_UP):
		input_vector.y -= 1
	if Input.is_key_pressed(KEY_S) or Input.is_key_pressed(KEY_DOWN):
		input_vector.y += 1
	if Input.is_key_pressed(KEY_A) or Input.is_key_pressed(KEY_LEFT):
		input_vector.x -= 1
	if Input.is_key_pressed(KEY_D) or Input.is_key_pressed(KEY_RIGHT):
		input_vector.x += 1
	
	input_vector = input_vector.normalized()
	velocity = input_vector * move_speed
	move_and_slide()
	
	# Debug print
	if input_vector != _last_input_vector:
		if input_vector == Vector2.ZERO:
			print("Player stopped at %s" % global_position)
		else:
			print("Player moving %s from %s" % [input_vector, global_position])
		_last_input_vector = input_vector

func take_damage(amount: int) -> void:
	health -= amount
	health = max(0, health)
	health_changed.emit(health)
	
	if health <= 0:
		died.emit()

func heal(amount: int) -> void:
	health += amount
	health = min(health, max_health)
	health_changed.emit(health)

func get_player_state() -> Dictionary:
	return {
		"health": health,
		"position": global_position,
		"inventory": inventory.get_inventory_state() if inventory else {}
	}
```

### **Step 7:** Create Main.gd

Create: `src/scenes/Main.gd`

```gdscript
extends Node2D
## Main scene controller - initializes all systems and handles core game flow

@onready var game_manager = $GameManager
@onready var resource_system = $ResourceSystem
@onready var crafting_system = $CraftingSystem
@onready var wave_system = $WaveSystem
@onready var player = $Player
@onready var ui_manager = $UIManager
@onready var save_system = $SaveSystem

func _ready() -> void:
	# Start the game
	print("=== SURVIVAL WAVES ===")
	print("Game initialized - Starting demo...")
	
	# Load or start new game
	if Input.is_key_pressed(KEY_L):
		save_system.load_game()
	else:
		_start_new_game()
	
	# Connect game events for debugging
	if game_manager:
		game_manager.day_changed.connect(_on_day_changed)
		game_manager.wave_started.connect(_on_wave_started)

func _start_new_game() -> void:
	# Give player starting resources
	var starting_resources = {
		"wood": 10,
		"stone": 5,
		"fiber": 3
	}
	
	for item_name in starting_resources:
		resource_system.add_item(item_name, starting_resources[item_name])
	
	print("Started new game with starter resources")

func _on_day_changed(day: int) -> void:
	print("--- Day %d started ---" % day)

func _on_wave_started(wave_number: int) -> void:
	print("[WAVE %d] ENEMIES INCOMING!" % wave_number)
```

---

## ✅ Success Criteria

- [ ] Main.tscn scene created with all nodes visible in Scene tree
- [ ] Player node positioned at (400, 300) with Godot icon visible
- [ ] No red errors in editor
- [ ] Camera2D is set to "Current" (player you can see from camera)
- [ ] Resource1 and Resource2 visible in scene
- [ ] Running game shows: `=== SURVIVAL WAVES ===` and `Game initialized...`

---

## 🐛 Troubleshooting

**Q: Player/Resources not showing in viewport**  
A: Make sure Camera2D's "Current" is enabled. Scene should auto-focus on player.

**Q: "Node not found" errors when running**  
A: Check node names match exactly in Main.gd (`@onready` node paths).

**Q: Script errors on Player.gd**  
A: Make sure `class_name Player` is at the top of the file.

---

## 📚 Next Step

Move to → [`03_ResourceSystem.md`](03_ResourceSystem.md)

---

**Tip:** When you run the game now, you should see "Game initialized" in console! 🎮
