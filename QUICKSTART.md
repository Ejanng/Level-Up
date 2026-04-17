## Quick Start Guide - SURVIVAL WAVES

Get the game running in 5 minutes.

---

## Requirements

- **Godot 4.x+**  
- **GDScript** (built-in to Godot)
- **Git** (for version control)

---

## Setup

### 1. Open Project
```bash
cd new-game-project
# Open with Godot Engine (File → Open Project)
```

### 2. Enable Autoload (Global References)
- Project → Project Settings → Autoload tab
- Add scripts to make them globally accessible (optional, for now use node paths)

### 3. Run the Game
- **Play Button** (top-right) or `F5`
- Game should start with player at center, starting resources in inventory

---

## First Run Checklist

After opening the project:
- [ ] No red errors in debugger
- [ ] Player visible (green circle)
- [ ] Inventory shows starting items (check Inspector)
- [ ] Console prints "Game initialized - Starting demo..."

---

## Controls in Demo

```
WASD        → Move
Space/Click → Attack
ESC         → Pause
C           → Crafting Menu
I           → Inventory
S           → Save (DEBUG)
L           → Load (DEBUG)
```

---

## System Map

```
Main Scene (Main.gd)
├── GameManager     → Controls day/wave cycles
├── ResourceSystem  → Inventory & item pickups
├── CraftingSystem  → Recipes & crafting
├── WaveSystem      → Enemy spawning
├── Player          → Player controller
├── SaveSystem      → Save/load
└── UIManager       → HUD & menus
```

---

## First Feature to Implement

**Start here:** Player can pickup resources

1. **Add Spawn Areas** in `Main.gd`:
   - Create a few resource nodes at fixed positions
   - Each has random item inside

2. **Implement Pickup**:
   - Detect collision with player
   - Call `resource_system.add_item()`

3. **Update UI**:
   - Show inventory count on HUD

4. **Test**:
   - Walk over resource → inventory increases
   - Check inventory weight

---

## Debugging Tips

### Print Player State
```gdscript
# In Main.gd _process()
if get_tree().paused:
	print(player.get_player_state())
```

### Inspect a System
- Click on system node in Scene Inspector
- View properties in the right panel
- You can modify values live (for testing!)

### Check Signal Connections
- Right-click a node → "Edit Connections"
- See all signals & what's listening

---

## Performance Optimization (Later)

For now, focus on features. But keep in mind:
- Each enemy is a node with physics
- Many collision checks can be slow
- Profile with Profiler tab when you hit performance issues

---

## Common Commands

```bash
# Check game runs
godot --path . --headless

# Export build (after demo complete)
godot --path . --export-debug Linux ./export/linux_build
```

---

## File Structure Quick Reference

```
new-game-project/
├── src/systems/     ← Add game logic here
├── data/            ← Tweak balance values here
├── README.md        ← Project overview
├── ROADMAP.md       ← Development timeline
└── CONTRIBUTING.md  ← Code guidelines (this file)
```

---

## Next Steps

1. Open the project in Godot
2. Read `README.md` (project overview)
3. Check `ROADMAP.md` for your assigned feature
4. Run the game (F5)
5. Start coding!

---

**Questions?** Check the comments in the code or ask a teammate! 🎮
