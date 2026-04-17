# 04 - CraftingSystem.gd - Item Crafting

**Difficulty:** ⭐⭐ Medium  
**Time:** 30 minutes  
**Assigned to:** Developer 2  

---

## 📝 Overview

`CraftingSystem` enables:
- **Recipe definitions** (what items craft into what)
- **Resource checking** (do we have enough to craft?)
- **Resource consumption** (remove items from inventory)
- **Item creation** (add crafted item to inventory)

---

## 📁 File Path

Create: `src/systems/crafting/CraftingSystem.gd`

---

## 🎯 Step-by-Step

### **Step 1:** Create the file

Right-click `src/systems/crafting/` → New Script → `CraftingSystem.gd`

### **Step 2:** Copy the code

```gdscript
extends Node
## Manages item crafting and recipes
## Handles recipe validation and resources consumption

class_name CraftingSystem

signal item_crafted(item_name: String)
signal craft_failed(reason: String)

var recipes: Dictionary = {}  # recipe_id -> recipe_data
var resource_system: Node  # ResourceSystem

func _ready() -> void:
	resource_system = get_parent().get_node("ResourceSystem")
	_load_recipes()
	print("CraftingSystem initialized")

func _load_recipes() -> void:
	# Load recipes.json
	var file = FileAccess.open("res://data/recipes.json", FileAccess.READ)
	if file:
		var json = JSON.new()
		json.parse(file.get_as_text())
		recipes = json.data
		print("Loaded %d recipes" % recipes.size())
	else:
		push_error("Could not load recipes.json")

func craft_item(recipe_id: String) -> bool:
	if recipe_id not in recipes:
		craft_failed.emit("Recipe not found: " + recipe_id)
		return false
	
	var recipe = recipes[recipe_id]
	var required_items = recipe.get("required_items", {})
	
	# Check if player has all required items
	for item_name in required_items:
		var needed_qty = required_items[item_name]
		if !resource_system.has_items(item_name, needed_qty):
			var msg = "Missing: %s (have %d, need %d)" % [item_name, resource_system.get_item_quantity(item_name), needed_qty]
			craft_failed.emit(msg)
			print(msg)
			return false
	
	# Consume resources
	for item_name in required_items:
		resource_system.remove_item(item_name, required_items[item_name])
	
	# Give craftable item
	var output_item = recipe.get("output_item", "")
	var output_quantity = recipe.get("output_quantity", 1)
	resource_system.add_item(output_item, output_quantity)
	
	item_crafted.emit(output_item)
	print("Successfully crafted: %s" % output_item)
	return true

func get_recipes() -> Dictionary:
	return recipes.duplicate()

func can_craft(recipe_id: String) -> bool:
	if recipe_id not in recipes:
		return false
	
	var recipe = recipes[recipe_id]
	var required_items = recipe.get("required_items", {})
	
	for item_name in required_items:
		if !resource_system.has_items(item_name, required_items[item_name]):
			return false
	
	return true

func get_recipe_requirements(recipe_id: String) -> Dictionary:
	if recipe_id not in recipes:
		return {}
	return recipes[recipe_id].get("required_items", {}).duplicate()

func get_recipe_name(recipe_id: String) -> String:
	if recipe_id not in recipes:
		return "Unknown"
	return recipes[recipe_id].get("name", recipe_id)
```

### **Step 3:** Assign to scene

In `Main.tscn`:
1. Select `CraftingSystem` node
2. Assign script: `src/systems/crafting/CraftingSystem.gd`

### **Step 4:** Test it

Run the game. Console should show:
```
CraftingSystem initialized
Loaded 3 recipes
```

---

## ✅ Success Criteria

- [ ] No errors in console
- [ ] "CraftingSystem initialized" prints
- [ ] "Loaded 3 recipes" (from recipes.json)
- [ ] You can check `data/recipes.json` to see recipes defined

---

## 🔍 Recipe Structure

Check `data/recipes.json` - format:
```json
{
  "recipe_spear": {
    "output_item": "spear",
    "output_quantity": 1,
    "required_items": {
      "wood": 5,
      "stone": 2
    }
  }
}
```

---

## 📊 Key Functions

| Function | Purpose |
|----------|---------|
| `craft_item()` | Attempts to craft, consumes resources |
| `can_craft()` | Checks if crafting is possible |
| `get_recipes()` | Returns all recipes dictionary |
| `get_recipe_requirements()` | Returns items needed for specific recipe |

---

## 🐛 Troubleshooting

**Q: "Could not load recipes.json"**  
A: Ensure `data/recipes.json` exists and is valid JSON format.

**Q: Crafting doesn't consume items**  
A: Check that ResourceSystem reference is correct in `_ready()`.

**Q: Can craft but nothing happens**  
A: Make sure `add_item()` is printing to console to confirm output.

---

## 📚 How It Integrates

1. Player presses **1** (on Player.gd)
2. Player calls `CraftingSystem.craft_item("recipe_spear")`
3. CraftingSystem calls `ResourceSystem.has_items()` to check
4. If OK, calls `ResourceSystem.remove_item()` for each required item
5. Then calls `ResourceSystem.add_item()` to give crafted item
6. Emits `item_crafted` signal for UI to react

---

## 📚 Next Step

Move to → [`05_WaveSystem.md`](05_WaveSystem.md)

---

**Tip:** Developer 1 will connect crafting keybinds to this system on Player.gd! 🎮
