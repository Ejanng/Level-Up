## Contributing Guidelines - SURVIVAL WAVES

Everyone on the team should read this before starting work.

---

## Git Workflow

### Before Starting Work
1. Pull latest changes: `git pull origin main`
2. Create a feature branch: `git checkout -b feature/my-feature`

### Committing Code
```bash
# Commit frequently (multiple commits per feature is OK)
git commit -m "feat: implement resource gathering system"
git commit -m "fix: inventory weight calculation"
git commit -m "test: add resource system tests"
```

### Commit Message Format
```
[type]: [description]

Types: feat, fix, refactor, test, docs, style
Example: feat: implement wave escalation formula
```

### Pushing to Repository
```bash
git push origin feature/my-feature
# Then create Pull Request for review
```

---

## Code Style Guidelines

### Variable/Function Naming
```gdscript
# ✅ GOOD
var current_health: int = 50
var enemy_damage: float = 10.5
func calculate_total_weight() -> int:
    return 0

# ❌ BAD
var cHealth = 50
var dm = 10.5
func calc_wt():
    return 0
```

### Type Hints (REQUIRED)
```gdscript
# ✅ Use type hints
func take_damage(amount: int) -> void:
    pass

var items: Dictionary = {}
var count: int = 0

# ❌ No type hints
func take_damage(amount):
    pass
```

### Function/Class Organization
```gdscript
extends Node
class_name Player

# 1. Signals
signal health_changed(new_health: int)

# 2. Constants
const MAX_HEALTH = 100

# 3. Exported variables (for Godot editor)
@export var move_speed: float = 200.0

# 4. Private variables
var _current_health: int = 100
var _inventory: Dictionary = {}

# 5. _ready() and _process()
func _ready() -> void:
    pass

func _process(delta: float) -> void:
    pass

# 6. Public methods
func take_damage(amount: int) -> void:
    pass

# 7. Private methods (prefix with _)
func _on_health_changed() -> void:
    pass
```

### Comments
```gdscript
# Good: explain WHY, not WHAT
# Scale enemy health by wave number exponential growth
var scaled_health = base_health * pow(1.2, wave_number)

# Bad: obvious comment
# Set health to 100
var health = 100
```

---

## System Architecture

### Communication Pattern
**All systems talk through signals, not direct references.**

```gdscript
# ✅ GOOD - Loosely coupled
game_manager.wave_started.connect(_on_wave_started)

# ❌ BAD - Tightly coupled
wave_system.player_ref = self
```

### Accessing Global Systems
```gdscript
# From any script:
var game_manager = get_node("/root/Main/GameManager")
var resource_system = get_node("/root/Main/ResourceSystem")
var crafting_system = get_node("/root/Main/CraftingSystem")
```

### Modifying Data Configs
**All balancing values MUST be in `data/` JSON files.**

```gdscript
# ✅ GOOD - Data-driven
var file = FileAccess.open("res://data/waves.json", FileAccess.READ)

# ❌ BAD - Hardcoded
var enemy_health = 10 + (wave_number * 5)
```

---

## Testing & Debugging

### Print Debugging
```gdscript
print("Wave started: %d" % current_wave)
print("Enemy defeated: ", enemy.id)
print("Inventory: ", resource_system.inventory)
```

### Accessing Systems in Running Game
Open **Godot Debugger** (Debugger tab at bottom):
- **Profiler:** Check performance
- **Inspector:** Inspect node properties
- **Script Editor:** Set breakpoints, step through code

### Quick Test Checklist
Before committing:
- [ ] Does it compile without errors?
- [ ] Does the feature work in isolation?
- [ ] Check console for warnings/errors
- [ ] Test with different data values

---

## File Organization Rules

### Where to Put Code

**New Game Mechanic**
- Create in `src/systems/[system_name]/`
- Manager script: `[SystemName]Manager.gd`

**UI Component**
- Create in `src/systems/ui/`
- Component script: `[ComponentName].gd`

**Utility Function**
- Create in `src/utils/`
- File: `[function_category].gd`

**Scene File (.tscn)**
- Create in `src/scenes/`
- File: `[SceneName].tscn`

**Data/Config**
- Create in `data/`
- Format: `.json` files

---

## Common Pitfalls

### ❌ Creating Circular References
```gdscript
# A references B, B references A → Crash
class_name PlayerA
var system_b: SystemB

class_name SystemB
var player_a: PlayerA
```

**Fix:** Use signals instead!

### ❌ Modifying Dictionary During Iteration
```gdscript
# ❌ Crashes
for item in inventory:
    inventory.erase(item)

# ✅ Use duplicate
var items_to_remove = []
for item in inventory:
    if condition:
        items_to_remove.append(item)
for item in items_to_remove:
    inventory.erase(item)
```

### ❌ Not Handling Missing Files
```gdscript
# ❌ Crashes if file missing
var file = FileAccess.open("res://data/items.json", FileAccess.READ)
var data = JSON.parse_string(file.get_as_text())

# ✅ Proper error handling
var file = FileAccess.open("res://data/items.json", FileAccess.READ)
if !file:
    push_error("Could not find items.json")
    return
var data = JSON.parse(file.get_as_text())
```

---

## Pull Request Checklist

Before submitting a PR:
- [ ] Feature is complete and tested
- [ ] No console errors/warnings
- [ ] Follows code style guidelines
- [ ] Updated relevant JSON configs (if applicable)
- [ ] Updated README (if new system/feature)
- [ ] Descriptive PR title and description
- [ ] No merge conflicts

---

## Questions?

- **Stuck on a feature?** Post in team chat or pair-program
- **Not sure about code style?** Ask lead programmer
- **Found a bug?** Create an issue and assign it

---

**Happy coding! 🎮**
