# 05 - WaveSystem.gd - Enemy Waves

**Difficulty:** ⭐⭐ Medium  
**Time:** 30 minutes  
**Assigned to:** Developer 3  

---

## 📝 Overview

`WaveSystem` manages:
- **Enemy spawning** on a schedule
- **Difficulty scaling** per wave
- **Wave completion** detection
- **Victory/Defeat** conditions

---

## 📁 File Path

Create: `src/systems/wave/WaveSystem.gd`

---

## 🎯 Step-by-Step

### **Step 1:** Create the file

Right-click `src/systems/wave/` → New Script → `WaveSystem.gd`

### **Step 2:** Copy the code

```gdscript
extends Node
## Manages enemy wave spawning and difficulty scaling
## Spawns enemies based on current wave number

class_name WaveSystem

signal wave_completed(victory: bool)
signal enemy_spawned(enemy_id: int)
signal enemy_defeated(enemy_id: int)

var waves_config: Dictionary = {}
var current_wave_enemies: Array = []
var enemies_defeated: int = 0
var spawn_interval: float = 1.0  # Seconds between spawns

var enemy_scene: PackedScene

func _ready() -> void:
	_load_waves_config()
	enemy_scene = preload("res://src/systems/wave/Enemy.tscn")
	print("WaveSystem initialized")

func _load_waves_config() -> void:
	var file = FileAccess.open("res://data/waves.json", FileAccess.READ)
	if file:
		var json = JSON.new()
		json.parse(file.get_as_text())
		waves_config = json.data
		print("Loaded wave config")
	else:
		push_error("Could not load waves.json")

func spawn_wave(wave_number: int) -> void:
	# Get wave config (scale if wave exceeds defined waves)
	var wave_key = "wave_" + str(wave_number)
	if wave_key not in waves_config:
		wave_key = "wave_default"  # Use default/scale
	
	var wave_data = waves_config.get(wave_key, {})
	var enemy_count = wave_data.get("enemy_count", 3)
	var enemy_health = wave_data.get("base_health", 10)
	var enemy_damage = wave_data.get("base_damage", 5)
	
	current_wave_enemies.clear()
	enemies_defeated = 0
	
	print("Spawning wave %d: %d enemies (health=%d, damage=%d)" % [wave_number, enemy_count, enemy_health, enemy_damage])
	
	# Spawn enemies at intervals
	for i in range(enemy_count):
		await get_tree().create_timer(spawn_interval).timeout
		_spawn_single_enemy(enemy_health, enemy_damage, i)

func _spawn_single_enemy(health: int, damage: int, enemy_id: int) -> void:
	if not enemy_scene:
		push_error("Enemy.tscn not found!")
		return
	
	var enemy = enemy_scene.instantiate()
	enemy.health = health
	enemy.damage = damage
	enemy.id = enemy_id
	
	# Position at random spawn point off-screen
	enemy.position = Vector2(randf_range(100, 500), -50)
	
	get_parent().get_node("Enemies").add_child(enemy)
	current_wave_enemies.append(enemy)
	enemy_spawned.emit(enemy_id)
	
	print("Enemy %d spawned at %s" % [enemy_id, enemy.position])
	
	# Connect to defeated signal
	if enemy.has_signal("defeated"):
		enemy.defeated.connect(_on_enemy_defeated.bindv([enemy_id]))

func _on_enemy_defeated(enemy_id: int) -> void:
	enemies_defeated += 1
	enemy_defeated.emit(enemy_id)
	print("Enemy %d defeated (%d/%d)" % [enemy_id, enemies_defeated, current_wave_enemies.size()])
	
	# Check if all enemies defeated
	if enemies_defeated >= current_wave_enemies.size():
		wave_completed.emit(true)  # Victory
		print("WAVE COMPLETE - Victory!")

func get_wave_status() -> Dictionary:
	return {
		"total_enemies": current_wave_enemies.size(),
		"defeated": enemies_defeated,
		"remaining": current_wave_enemies.size() - enemies_defeated
	}
```

### **Step 3:** Assign to scene

In `Main.tscn`:
1. Select `WaveSystem` node
2. Assign script: `src/systems/wave/WaveSystem.gd`

### **Step 4:** Create Enemy.tscn

In `src/systems/wave/` folder:
1. Create new Scene → `CharacterBody2D` type
2. Rename root to `Enemy`
3. Add child: `CollisionShape2D` with `CircleShape2D` (radius 20)
4. Add child: `Sprite2D` for rendering
5. Save as `Enemy.tscn`

### **Step 5:** Create Enemy.gd

Create: `src/systems/wave/Enemy.gd`

```gdscript
extends CharacterBody2D
## Basic enemy unit for waves

class_name Enemy

signal defeated

var health: int = 10
var damage: int = 5
var id: int = 0
var move_speed: float = 100.0
var target: Node  # Player reference

func _ready() -> void:
	target = get_parent().get_parent().get_node("Player")
	add_to_group("enemy")
	print("Enemy %d initialized" % id)

func _physics_process(delta: float) -> void:
	if target and health > 0:
		# Move towards player
		var direction = (target.global_position - global_position).normalized()
		velocity = direction * move_speed
		move_and_slide()

func take_damage(amount: int) -> void:
	health -= amount
	print("Enemy %d took %d damage (health=%d)" % [id, amount, health])
	
	if health <= 0:
		defeated.emit()
		queue_free()
		print("Enemy %d defeated!" % id)

func deal_damage_to_target() -> void:
	if target and target.has_method("take_damage"):
		target.take_damage(damage)
```

### **Step 6:** Test it

Run the game. After 3 in-game days:
```
Spawning wave 1: 3 enemies (health=10, damage=5)
Enemy 0 spawned at (...)
Enemy 1 spawned at (...)
Enemy 2 spawned at (...)
```

---

## ✅ Success Criteria

- [ ] No errors on load
- [ ] "WaveSystem initialized" prints
- [ ] Wave spawns after ~3 minutes (3 game days)
- [ ] Enemy nodes appear and move toward player
- [ ] Enemies print damage messages when attacked

---

## 🔍 Wave Config (from waves.json)

```json
{
  "wave_1": {
    "enemy_count": 3,
    "base_health": 10,
    "base_damage": 5
  }
}
```

---

## 📊 Enemy Lifecycle

1. GameManager emits `wave_started`
2. WaveSystem spawns enemies with delay
3. Enemies move toward player
4. Player attacks → `take_damage()` reduces health
5. Health reaches 0 → emit `defeated`
6. All defeated → emit `wave_completed(true)`

---

## 🐛 Troubleshooting

**Q: "Enemy.tscn not found"**  
A: Ensure Enemy.tscn exists in `src/systems/wave/` and is a valid scene.

**Q: Enemies don't move toward player**  
A: Check that `target` reference is correctly finding Player node.

**Q: Wave never completes**  
A: Ensure each enemy is connected to `defeated` signal.

---

## 📚 Next Step

Move to → [`06_Player_Combat.md`](06_Player_Combat.md)

---

**Tip:** Next step will connect player attack to damage enemies! 🎮
