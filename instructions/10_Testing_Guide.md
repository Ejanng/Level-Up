# 10 - Testing Guide - Verify Everything Works

**Difficulty:** ⭐⭐ Medium  
**Time:** 20 minutes  
**Assigned to:** Developer 5  

---

## 📝 Overview

This guide walks through testing **all game systems together** to ensure:
- No crashes
- Gameplay loop works end-to-end
- Save/load functions properly
- UI responds correctly
- Performance is acceptable

This doubles as **quality assurance** for the demo.

---

## 🎯 Phase 1: Load & Visuals (3 min)

### Test 1: Scene loads without errors
1. Open Godot editor
2. Run `Main.tscn` (F5 or Play button)
3. **Check:** No red errors in console
4. **Check:** Game window appears with white background

**Expected Output:**
```
[GameManager] Loaded game config
[GameManager] Difficulty: Normal
[ResourceSystem] Initialized
```

### Test 2: All objects are visible
1. Look for:
   - Green square (player)
   - Blue square (Resource1)
   - Brown square (Resource2)
   - Red enemies spawning
   - Health/Wave info at top

**If missing elements:**
- Check Sprite2D nodes in Inspector → Texture assigned
- Check node positions (transform shouldn't be huge negative numbers)
- Check visibility (eye icon) is enabled

---

## 🎯 Phase 2: Player Movement (4 min)

### Test 3: WASD controls player

1. Hold **W** → Player moves up (green square)
2. Hold **A** → Player moves left
3. Hold **S** → Player moves down  
4. Hold **D** → Player moves right
5. Let go → Player stops

**Expected console:**
```
[Player] Received left_input
[Player] Moving left with velocity (-100, 0)
```

**If stuck:**
- Verify `Input.is_key_pressed(KEY_W)` etc in Player.gd
- Check _process() is being called
- Try restarting game

### Test 4: Player stays on screen

1. Move player toward edge
2. Player should **stop** at boundary
3. Never leaves visible area

**If player flies off:**
- Check `clamp()` function in Player.gd
- `screen_size` should match viewport

---

## 🎯 Phase 3: Resource Pickup (5 min)

### Test 5: Pick up resources

1. Move player (green) over blue square
2. Blue square **disappears**
3. Console: `Picked up 1 wood`
4. Check inventory in UI (top-left)
5. Wood count increases by 1

Repeat with brown square → stone picked up.

**If inventory doesn't update:**
- Check UIManager refresh logic in _process()
- Check ResourceSystem.add_item() returns true
- Verify HUD nodes exist and are connected

### Test 6: Inventory max capacity

1. Pick up until inventory shows "50/50"
2. Try to pick up more resources
3. Console: `Inventory full!`
4. Resource remains on ground

**If this doesn't work:**
- Check MAX_ITEMS = 50 in ResourceSystem.gd
- Verify add_item() checks capacity

---

## 🎯 Phase 4: Crafting (4 min)

### Test 7: Open crafting menu with C

1. Press **C**
2. Crafting menu appears with available recipes
3. Press **C** again → Menu closes

**If menu doesn't appear:**
- Check UIManager.show_crafting_menu()
- Verify crafting_menu node exists in Main.tscn
- Check Input.is_action_pressed("craft_input")

### Test 8: Craft an item

1. Have: 5+ wood (pick up resources first)
2. Open crafting menu (C)
3. See recipe: "Spear (5 wood)" or similar
4. Press **1** (or click)
5. Item appears in inventory
6. Materials deducted
7. Console: `[CraftingSystem] Crafted: Spear`

**If crafting fails:**
- Check recipes.json exists with valid data
- Verify ResourceSystem has enough items
- Check CraftingSystem.craft() logic

---

## 🎯 Phase 5: Combat & Waves (5 min)

### Test 9: Enemies spawn

1. Game starts
2. After ~3 seconds, red enemies appear
3. Wave UI shows: "Wave 1/10"
4. Console: `[WaveSystem] Spawning 3 enemies`

**If no enemies:**
- Check get_wave_config("wave_1") in WaveSystem.gd
- Verify waves.json has data
- Check enemy positions (not off-screen)

### Test 10: Enemies move toward player

1. Enemies spawn (red squares)
2. They move **toward** green player
3. Enemies get closer over 5 seconds

**If enemies don't move:**
- Check Enemy.gd target_position logic
- Verify WaveSystem passes player reference
- Check _process() is updating position

### Test 11: Collision damage

1. Let enemy touch player
2. Player health **decreases** (top-left HUD)
3. Console: `[Player] Took 10 damage`
4. After ~3 hits, "Game Over" appears
5. Game stops spawning enemies

**If health doesn't decrease:**
- Check collision shapes on Player and Enemy
- Verify body_entered signal in both scripts
- Check health calculation doesn't have negative health (clamp to 0)

---

## 🎯 Phase 6: Weapons & Attacks (3 min)

### Test 12: Shoot with spacebar

1. Have a spear in inventory
2. Press **SPACE**
3. Projectile appears
4. Moves in player facing direction
5. Projectile disappears after short time

**If no projectile:**
- Check shoot() function in Player.gd
- Verify Projectile.gd exists
- Check weapon_index logic

### Test 13: Enemies take damage

1. Shoot projectile at enemy
2. Enemy disappears (killed)
3. Console: `[Enemy] Took 15 damage`
4. Wave count decreases: "1/3 enemies"
5. When all dead → Next wave starts after 2 sec

**If projectile passes through:**
- Check collision shapes
- Verify projectile_hit signal
- Check damage application in Enemy.gd

---

## 🎯 Phase 7: Waves Progress (2 min)

### Test 14: Multiple waves

1. Defeat enemies in Wave 1
2. After delay, Wave 2 spawns (more enemies)
3. Wave number updates: "Wave 2/10"
4. Enemy count increases
5. Difficulty increases (faster/more damage)

**Check enemy count per wave matches waves.json**

---

## 🎯 Phase 8: Save & Load (2 min)

### Test 15: Save game

1. Play for 30 seconds
2. Pick up resources
3. Craft something
4. Hit **Tab** (save key)
5. Console: `[SaveSystem] Game saved to: user://survival_save.json`

### Test 16: Load game

1. Exit to main menu (not implemented yet - can skip)
2. Or restart Godot completely
3. Run scene again
4. Console: `[SaveSystem] Game loaded from: user://survival_save.json`
5. Inventory matches what was saved
6. Health matches what was saved
7. Wave matches what was saved

**If load doesn't work:**
- Check user://survival_save.json exists (Godot's user folder)
- Verify JSON format is valid
- Check SaveSystem.load_game() parse logic

---

## 🎯 Phase 9: UI Responsiveness (1 min)

### Test 17: HUD always visible

1. Play normally
2. Check top-left shows:
   - Health: XX/100
   - Wood: XX/50
   - Stone: XX/50
   - Wave: X/10
3. Numbers update in **real-time** as you pick up items
4. Check bottom-right shows current wave timer

**If UI doesn't update:**
- Check UIManager._process() refresh rate
- Verify get_tree().process_frame
- Check node references not null

### Test 18: Crafting menu centered

1. Press C
2. Menu appears in center of screen
3. Text is readable
4. Menu disappears when pressing C again
5. No errors in console

---

## 📊 Integration Checklist

Run through this **full checklist** as final verification:

- [ ] Game starts without errors
- [ ] Player visible and moves with WASD
- [ ] Resources show on ground and pickupable
- [ ] Inventory updates when picking up items
- [ ] Crafting menu opens/closes with C
- [ ] Can craft items with E if materials available
- [ ] Enemies spawn and move toward player
- [ ] Enemies take damage when shot
- [ ] Player takes damage when enemies collide
- [ ] Waves progress and difficulty increases
- [ ] Save/load works (inventory/health preserved)
- [ ] UI shows all information in real-time
- [ ] No crashes in 5-minute playtest

---

## 🎮 Playtest Scenario (5+ minutes)

Run this exact scenario for final demo:

1. **Minute 1:** Move around, explore
   - Collect ~10 wood
   - Collect ~10 stone
2. **Minute 2:** Craft spears (2-3 times)
   - Check inventory updates
3. **Minute 3:** Fight Wave 1 enemies
   - Kill 3-4 enemies
4. **Minute 4:** Fight Wave 2 (harder)
   - Take some damage but survive
5. **Minute 5:** Craft more items, save game
   - Hit Tab to save
   - Close game
   - Reopen and verify save loaded

**Success:** Game runs 5+ minutes without crashes, all systems working together.

---

## 🐛 Common Issues & Fixes

### Issue: Game runs but nothing visible
**Fix:** Check all Sprite2D nodes have textures assigned. If missing, use:
```gdscript
var img = Image.create(32, 32, false, Image.FORMAT_RGB8)
img.fill(Color.BLUE)  # or Color.RED, Color.GREEN
texture = ImageTexture.create_from_image(img)
```

### Issue: Player doesn't move
**Fix:** Ensure Input events are correct:
- Edit → Project Settings → Input Map
- Check W, A, S, D are mapped correctly

### Issue: No enemies spawn
**Fix:** Check:
1. waves.json exists in data/
2. WaveSystem reads from it
3. Enemy.tscn exists and spawned correctly

### Issue: Save file corrupts
**Fix:** Clear save file:
- Find: `~/.local/share/godot/app_userdata/Survival\ Waves/`
- Delete: `survival_save.json`
- Run game again

---

## 📈 Performance Notes

For a 5-minute demo with:
- 1 player
- 5-10 enemies on screen
- 100+ projectiles total
- UI updating every frame

**Expected FPS:** 60 (Godot default)  
**If dropping below 30 FPS:**
- Reduce enemy count in waves.json
- Reduce projectile lifetime
- Check for infinite loops in any system
- Use Godot profiler (Debug → Monitor)

---

## 🎯 Success Criteria

Your demo is **ready to present** when you can:

✅ Run game 5+ minutes without crashing  
✅ Complete full crafting + combat loop  
✅ Save and load game successfully  
✅ Kill at least 2 waves of enemies  
✅ All UI displays correctly  
✅ All sounds/visuals are consistent  

---

## 📚 You Did It! 🎉

You've built a complete survival game from instructions!

Next steps:
1. Share with team - celebrate!
2. Gather feedback from playtesters
3. Create issues in GitHub for balance tweaks
4. Iterate on art/sound/difficulty
5. Plan Phase 2 (advanced features)

---

**Questions?** Check the [TROUBLESHOOTING.md](../TROUBLESHOOTING.md) or [CONTRIBUTING.md](../CONTRIBUTING.md)

**Need to extend the game?** See [ROADMAP.md](../ROADMAP.md) for Phase 2 ideas.

Good luck, developers! 🎮✨
