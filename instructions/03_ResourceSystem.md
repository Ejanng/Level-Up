# 03 - ResourceSystem.gd - Inventory & Gathering

**Difficulty:** ⭐⭐ Medium  
**Time:** 25 minutes  
**Assigned to:** Developer 2  

---

## 📝 Overview

`ResourceSystem` manages:
- Player **inventory** (what items they carry)
- **Weight system** (can't carry infinite items)
- **Item pickup** when collision detected
- **Crafting resource consumption**

---

## 📁 File Path

Create: `src/systems/resources/ResourceSystem.gd`

---

## 🎯 Step-by-Step

### **Step 1:** Create the file

Right-click `src/systems/resources/` → New Script → `ResourceSystem.gd`

### **Step 2:** Copy the code

```gdscript
extends Node
## Manages player inventory and resource gathering
## Handles item pickup, inventory limits, and crafting resources

class_name ResourceSystem

signal inventory_changed
signal item_picked_up(item_name: String, quantity: int)

var inventory: Dictionary = {}  # item_name -> quantity
var max_inventory_slots: int = 50  # Total carrying capacity
var current_inventory_weight: int = 0

# Config loaded from data
var item_configs: Dictionary = {}

func _ready() -> void:
	_load_item_configs()
	print("ResourceSystem initialized")

func _load_item_configs() -> void:
	# Load items.json
	var file = FileAccess.open("res://data/items.json", FileAccess.READ)
	if file:
		var json = JSON.new()
		json.parse(file.get_as_text())
		item_configs = json.data
		print("Loaded %d item definitions" % item_configs.size())
	else:
		push_error("Could not load items.json")

func add_item(item_name: String, quantity: int = 1) -> bool:
	if item_name not in item_configs:
		push_error("Item not found: " + item_name)
		return false
	
	var item_data = item_configs[item_name]
	var weight_needed = item_data.get("weight", 1) * quantity
	
	# Check inventory space
	if current_inventory_weight + weight_needed > max_inventory_slots:
		print("Inventory full!")
		return false  # Inventory full
	
	if item_name in inventory:
		inventory[item_name] += quantity
	else:
		inventory[item_name] = quantity
	
	current_inventory_weight += weight_needed
	item_picked_up.emit(item_name, quantity)
	inventory_changed.emit()
	print("Added %d %s to inventory" % [quantity, item_name])
	return true

func remove_item(item_name: String, quantity: int = 1) -> bool:
	if item_name not in inventory or inventory[item_name] < quantity:
		return false
	
	var item_data = item_configs[item_name]
	var weight = item_data.get("weight", 1) * quantity
	
	inventory[item_name] -= quantity
	if inventory[item_name] == 0:
		inventory.erase(item_name)
	
	current_inventory_weight -= weight
	inventory_changed.emit()
	return true

func get_item_quantity(item_name: String) -> int:
	return inventory.get(item_name, 0)

func has_items(item_name: String, quantity: int = 1) -> bool:
	return get_item_quantity(item_name) >= quantity

func get_inventory() -> Dictionary:
	return inventory.duplicate()

func clear_inventory() -> void:
	inventory.clear()
	current_inventory_weight = 0
	inventory_changed.emit()

func get_inventory_state() -> Dictionary:
	return {
		"inventory": inventory.duplicate(),
		"weight": current_inventory_weight
	}
```

### **Step 3:** Assign to scene

In `Main.tscn`:
1. Select `ResourceSystem` node
2. In Inspector → Add Script
3. Assign `src/systems/resources/ResourceSystem.gd`

### **Step 4:** Test it

Run the game. Console should show:
```
ResourceSystem initialized
Loaded 7 item definitions
```

---

## ✅ Success Criteria

- [ ] No errors in console
- [ ] "ResourceSystem initialized" prints
- [ ] "Loaded 7 item definitions" (from items.json)
- [ ] Starting resources (10 wood, 5 stone, 3 fiber) were added in Main.gd

---

## 🔍 What Each Function Does

| Function | Purpose |
|----------|---------|
| `add_item()` | Adds item to inventory if space available |
| `remove_item()` | Removes item (for crafting) |
| `has_items()` | Checks if player has enough |
| `get_inventory()` | Returns copy of all items |
| `get_inventory_state()` | Saves inventory to dictionary |

---

## 📊 Data Structure

**Inventory Dictionary:**
```
{
  "wood": 10,
  "stone": 5,
  "fiber": 3
}
```

**Item Config (from items.json):**
```json
{
  "wood": {
    "name": "Wood",
    "weight": 1,
    "stackable": true
  }
}
```

---

## 🐛 Troubleshooting

**Q: "Could not load items.json"**  
A: Check that `data/items.json` exists and is valid JSON.

**Q: Items not stacking properly**  
A: Check that `add_item()` increments existing item instead of creating new entry.

---

## 📚 Next Step

Move to → [`04_CraftingSystem.md`](04_CraftingSystem.md)

---

**Tip:** This system is now ready for Developer 3 to build UI updates! 🎮
