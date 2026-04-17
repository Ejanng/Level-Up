# 06 - Update Player.gd - Combat & Crafting Input

**Difficulty:** ⭐⭐ Medium  
**Time:** 25 minutes  
**Assigned to:** Developer 1  

---

## 📝 Overview

Now we update `Player.gd` to add:
- **Attack system** (click to attack nearby enemies)
- **Crafting hotkeys** (press 1/2/3 to craft)
- **Potion usage** (press H to heal)

---

## 📁 File Path

Update: `src/systems/player/Player.gd`

---

## 🎯 Step-by-Step

### **Step 1:** Add crafting and attack input

Add this code to `Player.gd` at the end (before final closing brace):

```gdscript
func _input(event: InputEvent) -> void:
	if event is InputEventKey and event.pressed:
		if event.keycode == KEY_1:
			_craft_item("recipe_spear")
		elif event.keycode == KEY_2:
			_craft_item("recipe_basic_armor")
		elif event.keycode == KEY_3:
			_craft_item("recipe_health_potion")
		elif event.keycode == KEY_H:
			_heal_with_potion()

func _craft_item(recipe_id: String) -> void:
	var crafting_system = get_parent().get_node("CraftingSystem")
	if crafting_system and crafting_system.can_craft(recipe_id):
		crafting_system.craft_item(recipe_id)
		print("Crafted item from recipe: %s" % recipe_id)
	else:
		print("Cannot craft %s - missing requirements" % recipe_id)

func _heal_with_potion() -> void:
	if inventory and inventory.has_items("health_potion", 1):
		inventory.remove_item("health_potion", 1)
		heal(20)
		print("Used health potion - healed 20 HP")
	else:
		print("No health potions available")
```

### **Step 2:** Add attack system

Also add this before the `_input()` function:

```gdscript
func _perform_attack() -> void:
	can_attack = false
	is_attacking = true
	
	print("Player attacking!")
	
	# Simple attack: check for enemies in range
	var space_state = get_world_2d().direct_space_state
	var query = PhysicsShapeQueryParameters2D.new()
	var circle = CircleShape2D.new()
	circle.radius = 50.0
	query.shape = circle
	query.transform = global_transform
	
	var results = space_state.intersect_shape(query)
	var enemies_hit = 0
	for result in results:
		if result.collider.is_in_group("enemy"):
			result.collider.take_damage(attack_damage)
			enemies_hit += 1
	
	print("Attack hit %d enemies" % enemies_hit)
	
	# Attack cooldown
	await get_tree().create_timer(attack_cooldown).timeout
	can_attack = true
	is_attacking = false
```

### **Step 3:** Update _physics_process for attack input

Modify the attack line (around line 50). Change this:

```gdscript
	# Attack
	if Input.is_action_just_pressed("ui_accept") and can_attack:
		_perform_attack()
```

To this:

```gdscript
	# Attack (click or Space)
	if (Input.is_mouse_button_pressed(MOUSE_BUTTON_LEFT) or Input.is_key_pressed(KEY_SPACE)) and can_attack:
		_perform_attack()
```

### **Step 4:** Test it

Run the game and try:
- **1** → Craft spear (if you have 5 wood + 2 stone)
- **2** → Craft armor (if you have 10 fiber + 3 metal scrap)
- **3** → Craft potion (if you have 3 fiber)
- **H** → Use potion (if you have 1 health potion)
- **Click or Space** → Attack nearby enemies

---

## ✅ Success Criteria

- [ ] No errors in console  
- [ ] Pressing 1/2/3 shows craft attempt message
- [ ] Pressing H shows potion usage or "no potions" message
- [ ] With proper resources, crafting successfully adds items to inventory
- [ ] Clicking/Space shows "Player attacking!" and "Attack hit X enemies"
- [ ] When enemy in range and attacked, it shows "Enemy took X damage"

---

## 🔍 Attack Range

The attack checks a **50-unit radius** around the player. Adjust `circle.radius = 50.0` to make it bigger/smaller.

---

## 📊 Hot keys

| Key | Action |
|-----|--------|
| 1 | Craft Spear (5 wood + 2 stone) |
| 2 | Craft Armor (10 fiber + 3 metal scrap) |
| 3 | Craft Health Potion (3 fiber) |
| H | Use Health Potion (+20 HP) |
| Space/Click | Attack enemies |
| W/A/S/D | Move |
| ESC | Pause (needs Main.gd setup) |

---

## 🐛 Troubleshooting

**Q: Crafting says "missing requirements" even though I have items**  
A: Check item names match exactly: "wood", "stone", "fiber", etc.

**Q: Attack doesn't hit anything**  
A: Make sure enemies have `add_to_group("enemy")` in Enemy.gd `_ready()`.

**Q: PhysicsShapeQueryParameters2D error**  
A: This is Godot 4.x syntax. For Godot 3.x, use `ShapeQueryParameters`.

---

## 📚 Next Step

Move to → [`07_UIManager.md`](07_UIManager.md)

---

**Tip:** The attack is working now! Next we'll add visual feedback. 🎮
