# 09 - ResourcePickup.gd - Resource Nodes in World

**Difficulty:** ⭐ Easy  
**Time:** 15 minutes  
**Assigned to:** Developer 5  

---

## 📝 Overview

`ResourcePickup` script makes the resource squares in the world:
- **Detect player collision**
- **Add items to inventory**
- **Disappear when picked up**
- **Be replaceable for testing**

---

## 📁 File Path

Create: `src/scenes/ResourcePickup.gd`

---

## 🎯 Step-by-Step

### **Step 1:** Create the file

Right-click `src/scenes/` → New Script → `ResourcePickup.gd`

### **Step 2:** Copy the code

```gdscript
extends Area2D
## Simple resource pickup node
## When player touches it, adds resource to inventory

var resource_type: String = "wood"
var resource_amount: int = 1
var resource_system: Node

func _ready() -> void:
	resource_system = get_parent().get_parent().get_node("ResourceSystem")
	
	# Set resource type based on node name
	if "Resource1" in name:
		resource_type = "wood"
		print("%s is WOOD" % name)
	elif "Resource2" in name:
		resource_type = "stone"
		print("%s is STONE" % name)
	else:
		resource_type = "fiber"
		print("%s is FIBER" % name)
	
	# Connect collision signal
	area_entered.connect(_on_area_entered)
	body_entered.connect(_on_body_entered)

func _on_body_entered(body: Node2D) -> void:
	if body.name == "Player" and resource_system:
		if resource_system.add_item(resource_type, resource_amount):
			print("Picked up %d %s" % [resource_amount, resource_type])
			queue_free()  # Remove the resource after pickup
		else:
			print("Inventory full! Cannot pick up %s" % resource_type)

func _on_area_entered(area: Area2D) -> void:
	# Alternative detection for Area2D collisions
	if area.name == "Player" and resource_system:
		if resource_system.add_item(resource_type, resource_amount):
			print("Picked up %d %s" % [resource_amount, resource_type])
			queue_free()
		else:
			print("Inventory full!")
```

### **Step 3:** Attach to Resource nodes

In `Main.tscn`:

1. Select `Resource1` node
2. In top-right Inspector, under "Script" → Select the script
3. Choose `res://src/scenes/ResourcePickup.gd`
4. Repeat for `Resource2`

### **Step 4:** Configure collision

For each Resource node (Resource1, Resource2):

1. Select the node
2. Under Inspector → Physics
3. Make sure `Collision` properties include:
   - `area_entered` signal connects (should auto-connect)
   - `body_entered` signal connects
4. Verify `CollisionShape2D` is in the tree

### **Step 5:** Test it

Run game and:
- Move player (green Godot icon) over blue square
- Console shows: `Picked up 1 wood`
- Blue square disappears
- Inventory updates
- Move over brown square and same happens with stone

---

## ✅ Success Criteria

- [ ] No errors on load
- [ ] Resource nodes print their type ("Resource1 is WOOD", etc.)
- [ ] Walking over resources pickups them
- [ ] Inventory HUD shows new items
- [ ] Resources disappear after pickup
- [ ] Console shows pickup messages

---

## 🔍 Resource Types

Based on node name in scene:
- `Resource1` → wood
- `Resource2` → stone  
- Anything else → fiber

Add more resources by creating new `Area2D` children in Resources node!

---

## 🐛 Troubleshooting

**Q: Resources not disappearing when picked up**  
A: Make sure `queue_free()` is called. Check signal connection.

**Q: "Inventory full" always shows**  
A: Check max capacity in ResourceSystem.gd - default is 50, should be plenty.

**Q: Pickup not triggering**  
A: Verify `body_entered` or `area_entered` signal is connected. Player must have CharacterBody2D/CollisionShape2D.

---

## 🎯 Extending This

Want more resources?

1. In `Main.tscn`, right-click `Resources` node
2. New `Area2D` child, name it `Resource3`
3. Add `CollisionShape2D` and `Sprite2D` children
4. Attach ResourcePickup.gd script
5. The script will auto-detect the name and assign type

---

## 📚 Next Step

Move to → [`10_Testing_Guide.md`](10_Testing_Guide.md)

---

**Tip:** Your game now has working resource pickups! Time to test it all together. 🎮
