# SURVIVAL WAVES - Development Instructions

**Welcome to hands-on game development!** This folder contains step-by-step instructions for building the **SURVIVAL WAVES** game from scratch using Godot 4.x and GDScript.

---

## 📋 How to Use These Instructions

### **Workflow:**
1. Read instructions in **numerical order** (01, 02, 03, etc.)
2. Each instruction is **independent** - you can work in parallel with teammates
3. Follow the exact steps and code snippets provided
4. Test after each instruction to confirm it works
5. If stuck, check the **Success Criteria** section

### **Team Assignment Recommendation:**

```
👤 Developer 1: Instructions 01-02 (Core systems foundation)
👤 Developer 2: Instructions 03-04 (Crafting system)
👤 Developer 3: Instructions 05-06 (Wave & Combat)
👤 Developer 4: Instructions 07-08 (UI & Save/Load)
👤 Developer 5: Instructions 09+ (Testing, balancing, polish)
```

**Once basic systems are complete (01-08), work together on polish and testing!**

---

## 🗂️ Instruction Files

| File | Topic | Difficulty | Time |
|------|-------|------------|------|
| `01_GameManager.md` | Central game controller | ⭐ Easy | 15 min |
| `02_Main_Scene.md` | Set up main scene & player | ⭐ Easy | 20 min |
| `03_ResourceSystem.md` | Inventory & item pickup | ⭐⭐ Medium | 25 min |
| `04_CraftingSystem.md` | Crafting recipes & logic | ⭐⭐ Medium | 30 min |
| `05_WaveSystem.md` | Enemy spawning & waves | ⭐⭐ Medium | 30 min |
| `06_Player_Combat.md` | Player movement & attack | ⭐⭐ Medium | 25 min |
| `07_UIManager.md` | HUD & on-screen displays | ⭐⭐ Medium | 30 min |
| `08_SaveSystem.md` | Save/Load functionality | ⭐⭐⭐ Hard | 25 min |
| `09_Resource_Pickup.md` | Resource items in world | ⭐ Easy | 15 min |
| `10_Testing_Guide.md` | QA & bug hunting | ⭐⭐ Medium | 20 min |

**Total Development Time:** ~4-5 hours for core systems

---

## 🎯 Success Criteria (After All Instructions)

After completing these instructions, your game should:

✅ **Player can move** around with WASD (and see movement in console)  
✅ **Resources visible** in the world (blue wood, brown stone)  
✅ **Inventory works** - pick up resources, see count on HUD  
✅ **Crafting works** - press 1/2/3 to craft spear/armor/potion  
✅ **Waves spawn** - every 3 days, enemies appear  
✅ **Combat works** - click to attack enemies, they take damage  
✅ **Save/Load works** - press S to save, L to load  
✅ **Game playable for 5+ minutes** without crashes

---

## 📚 Key Concepts

### **Data-Driven Balance**
All game values are in `data/` JSON files. **Never hardcode numbers in scripts!**

```
data/
├── items.json      ← Item definitions
├── recipes.json    ← Crafting recipes
├── waves.json      ← Enemy waves
└── config.json     ← Game settings
```

### **Signal-Based Communication**
Systems use **Godot signals**, not direct references. This keeps code loosely coupled.

```gdscript
# Good - emit signal
day_changed.emit(current_day)

# Bad - direct call
player.take_damage(5)
```

### **File Organization**
Follow this structure strictly:

```
src/
├── systems/        ← Core game logic
│   ├── GameManager.gd
│   ├── resources/ResourceSystem.gd
│   ├── crafting/CraftingSystem.gd
│   ├── wave/WaveSystem.gd
│   ├── player/Player.gd
│   ├── save/SaveSystem.gd
│   └── ui/UIManager.gd
│
├── scenes/         ← Godot scene files (.tscn)
│   ├── Main.tscn
│   └── Main.gd
│
└── utils/          ← Helpers
    └── GlobalConstants.gd
```

---

## 🛠️ Tools You'll Need

- **Godot 4.x** (with GDScript)
- **Text Editor** (VS Code recommended, already integrated in Godot)
- **Console** to see debug prints

---

## ⚡ Quick Debugging Tips

### **See console output:**
1. Open Godot
2. Game running
3. Bottom panel → **Output** tab
4. Look for `print()` statements

### **Test game state:**
- Press **ESC** to pause
- Right-click nodes in Scene tree
- Inspect properties in Inspector panel

### **Reset game:**
- Press **L** to load last save
- Or close/reopen project to start fresh

---

## 🚀 Getting Started

**Ready?** Begin with → [`01_GameManager.md`](01_GameManager.md)

**Questions?** Each instruction has a **Troubleshooting** section!

---

**Good luck, team! Let's build SURVIVAL WAVES together! 🎮**

---

**Prepared by:** AI Assistant  
**Date:** April 17, 2026  
**Version:** 1.0 - Fresh Start
