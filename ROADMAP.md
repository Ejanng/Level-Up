## Development Roadmap - SURVIVAL WAVES Demo

**Project Status:** Foundation Phase  
**Time Remaining:** 5 months (April → September 2026)

---

### PHASE 1: Foundation (Weeks 1-2)
**Goal:** Core systems up and running

**Backend Tasks:**
- [ ] Player movement (WASD) with collision
- [ ] Resource system loads items.json
- [ ] Inventory can hold items (weight-based)
- [ ] Player always has starting resources

**Frontend Tasks:**
- [ ] Draw simple player (green circle)
- [ ] Draw resources in world (colored squares)
- [ ] Basic HUD: Health, Day, Inventory count
- [ ] Pickup detection (overlap area)

**Testing:**
- Player can move and pickup resources
- Inventory full state works
- Debug console shows items

---

### PHASE 2: Crafting & Combat (Weeks 3-4)
**Goal:** Vertical slice is playable

**Backend Tasks:**
- [ ] Crafting system loads recipes.json
- [ ] Can craft spear (5 wood + 2 stone → spear)
- [ ] Player attack deals damage to enemies
- [ ] Enemy health decreases, dies at 0

**Frontend Tasks:**
- [ ] Crafting menu UI (shows recipes + requirements)
- [ ] Enemy rendered (red circle)
- [ ] Attack animation/feedback
- [ ] HUD shows equipped weapon

**Testing:**
- Craft a spear successfully
- Attack kills an enemy
- Cannot craft with insufficient resources

---

### PHASE 3: Wave System (Weeks 5-6)
**Goal:** First playable wave

**Backend Tasks:**
- [ ] Day/Wave cycle working (every 3 days = wave)
- [ ] Wave system spawns enemies over time
- [ ] Compare total enemies defeated vs. total spawned
- [ ] Wave completion triggers

**Frontend Tasks:**
- [ ] "WAVE X INCOMING!" warning
- [ ] Enemies spawn and move toward player
- [ ] Wave UI: Enemy count, Wave status
- [ ] Game Over screen on player death

**Testing:**
- Survive a 3-enemy wave
- Get defeated = game over
- Day counter increments correctly

---

### PHASE 4: Persistence (Weeks 7-8)
**Goal:** Save/Load functional

**Backend Tasks:**
- [ ] SaveSystem saves game state to JSON
- [ ] SaveSystem loads and restores state
- [ ] Auto-save every 60 seconds

**Frontend Tasks:**
- [ ] "Game Saved" indicator
- [ ] Load game prompt on startup
- [ ] Save/Load keybinds (DEBUG)

**Testing:**
- Save game, close, reopen → state restored
- Inventory, day, wave persist
- Player position restored

---

### PHASE 5: Polish & Balance (Weeks 9-10)
**Goal:** Demo-ready

**Balancing Tasks:**
- [ ] Test wave difficulty progression
- [ ] Tune recipe costs (too easy/hard?)
- [ ] Player health vs. enemy damage (playable?)
- [ ] Resource spawn rates reasonable?

**Bug Fixes:**
- [ ] No clipping/falling through world
- [ ] No missing textures/errors
- [ ] Smooth movement/no stutters

**Documentation:**
- [ ] Update README with launch instructions
- [ ] Record gameplay video
- [ ] Create simple poster/thumbnail

**Testing:**
- 5-minute gameplay session without crashes
- Player can reach Wave 2+
- All systems respond correctly

---

### Parallel Work (Can start immediately)

**Art/Visuals:**
- [ ] Simple sprite sheets (player, enemies, items)
- [ ] UI mockups/layout
- [ ] Color palette

**Audio (if time):**
- [ ] Placeholder SFX (attack, item pickup)
- [ ] Background music loop

**Docs:**
- [ ] Game design walkthrough
- [ ] Control scheme poster
- [ ] Installation guide

---

### Success Criteria for Demo

✅ **Game plays for 5+ minutes without crashing**  
✅ **Core loop works:** Gather → Craft → Defend → Repeat  
✅ **Player can survive at least 1-2 waves**  
✅ **Save/Load functionality works**  
✅ **Feels like a complete game, not a prototype**  

---

### Risk Mitigation

**Risk:** Scope creep → miss deadline  
**Mitigation:** Ruthlessly cut non-essential features (base building, automation, etc.)

**Risk:** Performance issues at end  
**Mitigation:** Profile early, use Godot profiler, optimize collision detection

**Risk:** Team members get stuck  
**Mitigation:** Daily standup (15 min), pair programming for blockages

---

**Last Updated:** April 16, 2026
