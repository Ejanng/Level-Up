# SURVIVAL WAVES - Godot Game Dev Project

Game development roadmap and team guidelines for **SURVIVAL WAVES** - a survival-crafting base defense game built with Godot Engine.

---

## 📋 Project Overview

- **Genre:** Survival-Crafting / Tower Defense / Action RPG
- **Engine:** Godot 4.x
- **Language:** GDScript
- **Platform:** PC (Demo)
- **Demo Deadline:** September/October 2026
- **Team Size:** 5 members

### Core Gameplay Loop
```
GATHER → CRAFT → DEFEND → (repeat with escalating difficulty)
```

---

## 🏗️ Project Structure

```
new-game-project/
├── src/
│   ├── systems/              # All core game systems
│   │   ├── GameManager.gd    # Central game controller
│   │   ├── resources/        # Resource gathering & inventory
│   │   ├── crafting/         # Recipe & crafting system
│   │   ├── wave/             # Enemy spawning & AI
│   │   ├── player/           # Player controller & combat
│   │   ├── save/             # Save/load functionality
│   │   └── ui/               # UI & HUD management
│   ├── scenes/               # Godot scene files (.tscn)
│   │   └── Main.gd           # Main scene controller
│   └── utils/                # Utility functions & helpers
├── data/                     # Data-driven configs (JSON)
│   ├── items.json            # Item definitions
│   ├── recipes.json          # Crafting recipes
│   ├── waves.json            # Wave definitions
│   └── config.json           # Game settings
├── assets/                   # Placeholder art & audio
│   └── audio/
└── project.godot             # Godot project file
```

---

## 🎯 Priority Features for Demo v0.1

### ✅ MUST HAVE (MVP - Vertical Slice)
1. **Player Movement & Rendering**
   - WASD movement
   - Simple sprite/shape rendering
   - Collision detection

2. **Resource Gathering**
   - Pickup resources from world (auto-spawn for now)
   - Inventory system (weight-based)
   - Inventory UI

3. **Crafting System**
   - Craft recipes (spear, armor, potions)
   - Check requirements before crafting
   - Consume resources

4. **Wave System**
   - Day/Wave cycle (every 3 days = wave)
   - Spawn 3-5 enemies
   - Basic combat (click to attack)
   - Victory/Defeat conditions

5. **Save/Load**
   - Local save file (JSON)
   - Load game on startup
   - Auto-save every 60 seconds

6. **UI**
   - HUD: Day counter, Wave number, Health, Inventory
   - Game Over screen
   - Crafting menu

### 🟡 NICE TO HAVE (Extended Demo)
- Base building (simple structures)
- Multiple weapon types
- Enemy variety
- Sound effects
- Camera shake/screen effects

### ❌ POST-LAUNCH (After Demo)
- Multiplayer/Co-op
- More biomes
- Animation system
- Advanced AI
- Base automation

---

## 👥 Team Role Assignments

### Suggested Roles (Adjust as needed):

**Lead Programmer / Architecture**
- Oversee system integration
- Debug cross-system issues
- Code review

**Systems Programmer (Resources/Crafting)**
- Implement ResourceSystem.gd
- Implement CraftingSystem.gd
- Balance recipes

**Systems Programmer (Wave/Combat)**
- Implement WaveSystem.gd
- Implement Enemy AI
- Balance wave difficulty

**UI/UX Programmer**
- Implement UIManager.gd
- HUD displays
- Menus (crafting, inventory, game over)

**Asset/Gameplay Programmer**
- Godot scene setup (.tscn files)
- Player controller refinement
- Placeholder visuals
- Testing & balancing

---

## 🔧 Development Workflow

### Code Standards
- Use **snake_case** for variables/functions
- Use **PascalCase** for class names
- Add comments for complex logic
- Use type hints: `var health: int = 50`

### System Communication
- **Signals** for event-driven communication
- Systems should be **loosely coupled**
- Reference GameManager for state queries

### Data Balancing
- **All balance values in `data/` JSON files**
- NO hardcoded values in scripts
- Use `config.json` for difficulty multipliers

### Testing
- Test in isolation: pause game, run individual systems
- Check console output for errors
- Use debug print statements liberally

### Committing
- Commit frequently with descriptive messages
- One feature/fix per commit
- Test before committing

---

## 🎮 Controls (Current Demo)

```
WASD        → Move player (green circle)
Space/Click → Attack enemies (when they spawn)
ESC         → Pause game
S           → Save game
L           → Load game (hold on startup)
C           → Crafting menu (placeholder)
I           → Inventory (placeholder)

Crafting (when you have resources):
1           → Craft Wooden Spear (5 Wood + 2 Stone)
2           → Craft Basic Armor (10 Fiber + 3 Metal Scrap)
3           → Craft Health Potion (3 Fiber)
H           → Use Health Potion (+20 HP)
```

## 🎯 Current Demo Features

### ✅ **Working Now:**
- **Player Movement:** Green circle moves with WASD
- **Resource Gathering:** Walk over blue (wood) or brown (stone) squares to collect
- **Inventory System:** Shows current resources in top-left HUD
- **Crafting System:** Press 1/2/3 to craft items (if you have materials)
- **Health System:** Take damage from enemies, use potions to heal
- **Day/Wave Cycle:** Time passes, waves spawn every 3 days
- **Save/Load:** Local JSON saves (S to save, L to load)
- **Basic UI:** HUD shows day, wave, health, inventory

### 🎯 **Demo Goals (5+ minutes gameplay):**
1. Gather resources from the world
2. Craft a spear for combat
3. Survive at least 1-2 enemy waves
4. Use potions to stay alive
5. Save progress and continue later

---

## 🚀 Demo Progression Timeline

### Week 1-2: Foundation
- [ ] Player movement working
- [ ] Resource pickup system
- [ ] Basic inventory

### Week 3-4: Core Loop
- [ ] Crafting system functional
- [ ] Basic wave spawning
- [ ] Combat mechanics

### Week 5-6: Polish
- [ ] Save/Load working
- [ ] UI displays all info
- [ ] Game balance pass

### Week 7: Final Polish
- [ ] Bug fixes
- [ ] Performance optimization
- [ ] Demo trailer/docs

---

## 📊 Quick Reference

### Files to Edit for BALANCING

**Item Balance:** `data/items.json`
- Adjust weapon damage, armor values

**Recipe Balance:** `data/recipes.json`
- Adjust resource costs

**Wave Balance:** `data/waves.json`
- Enemy count, health, damage per wave

**Game Settings:** `data/config.json`
- Day duration, wave intervals, player stats

---

## ⚠️ Known Limitations & TODOs

- [ ] Placeholder physics (simple shapes)
- [ ] NO multiplayer yet
- [ ] NO base building yet
- [ ] NO exploration system yet
- [ ] NO advanced graphics/animations
- [ ] Combat is simple collision-based

These will be added in post-launch updates.

---

## 🔗 Quick Links

- **Godot Docs:** https://docs.godotengine.org/
- **GDScript Guide:** https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/index.html
- **Signals Tutorial:** https://docs.godotengine.org/en/stable/tutorials/step_by_step/signals.html

---

**Last Updated:** April 16, 2026
**Version:** 0.1 (Foundation)
