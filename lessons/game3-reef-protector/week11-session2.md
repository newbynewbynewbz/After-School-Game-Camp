# Week 11, Session 2: Power-ups!

## Session Overview

| Item | Details |
|------|---------|
| **Game** | Reef Protector |
| **Week** | 11 of 12 (Week 3 of Game 3) |
| **Session** | 22 of 24 |
| **Duration** | 1 hour 30 minutes |
| **Goal** | Add power-ups that help the player |

---

## Learning Objectives

By the end of this session, students will be able to:
1. Create power-up sprites
2. Program random power-up spawning
3. Implement temporary effects with timers
4. Create different power-up types
5. Manage power-up collection

---

## Reasoning

Power-ups add variety and excitement. They give players hope when things get tough and reward skillful play. This session teaches temporary effects (duration timers), which is a common game mechanic. Power-ups also tie into the reef theme—they're like getting help from nature.

---

## Materials Needed

- [ ] Chromebooks for each student
- [ ] Projector/screen for demonstrations

---

## Session Timeline

| Time | Activity | Duration |
|------|----------|----------|
| 0:00 | Warm-up & Health Check | 10 min |
| 0:10 | Power-up Design | 10 min |
| 0:20 | Creating Power-up Sprites | 15 min |
| 0:35 | Power-up Spawning | 15 min |
| 0:50 | Power-up Effects | 25 min |
| 1:15 | Testing & Balance | 10 min |
| 1:25 | Wrap-up | 5 min |

---

## Detailed Lesson Plan

### Part 1: Warm-up & Health Check (10 minutes)

**Goal:** Verify health system works

**Steps:**

1. **Open and test** (5 min)
   - "Aloha! Test your game"
   - "Let enemies through—does health decrease?"
   - "Does Game Over work?"

2. **Today's bonus** (5 min)
   - "Sometimes games feel impossible..."
   - "That's why games have POWER-UPS!"
   - "Special items that give you abilities"
   - "Today we add power-ups to help protect the reef!"

---

### Part 2: Power-up Design (10 minutes)

**Goal:** Plan power-up types

**Steps:**

1. **Brainstorm power-ups** (5 min)
   - What could help in our game?
   - **Rapid Fire:** Shoot faster temporarily
   - **Heal:** Restore reef health
   - **Shield:** Temporary invincibility for reef
   - **Cleaner Fish:** Auto-destroys one enemy

2. **Choose 2 power-ups** (5 min)
   - Keep it simple: we'll make 2 power-ups
   - **Power-up 1: Rapid Fire** (temporary faster shooting)
   - **Power-up 2: Health Restore** (heal the reef)
   - Both thematically fit ocean/reef

---

### Part 3: Creating Power-up Sprites (15 minutes)

**Goal:** Design power-up visuals

**Steps:**

1. **Create Rapid Fire power-up** (7 min)
   - Paint new sprite
   - Name it "RapidFire"
   - Draw a lightning bolt or multiple arrows
   - Color: Yellow/gold (energy!)
   - Size: Small-medium (30-40 pixels)

2. **Create Health power-up** (6 min)
   - Paint new sprite
   - Name it "HealthPack"
   - Draw a heart or plus sign
   - Color: Green or red
   - Size: Similar to RapidFire

3. **Hide both at start** (2 min)
   ```
   when green flag clicked
   hide
   ```

---

### Part 4: Power-up Spawning (15 minutes)

**Goal:** Make power-ups appear randomly

**Steps:**

1. **Spawning logic** (5 min)
   - "Power-ups should appear occasionally, not constantly"
   - "Maybe every 10-15 seconds"
   - "At random positions"
   - "They fall slowly and disappear if not collected"

2. **Program RapidFire spawning** (10 min)
   - On RapidFire sprite:
   ```
   when green flag clicked
   hide
   forever
       wait (pick random (10) to (15)) seconds
       create clone of [myself]
   end

   when I start as a clone
   show
   go to x: (pick random (-200) to (200)) y: (180)
   repeat until <<(y position) < (-170)> or <touching [Manta]?>>
       change y by (-2)
       wait (0.05) seconds
   end
   if <touching [Manta]?> then
       broadcast [Rapid Fire Activated]
   end
   delete this clone
   ```

3. **Copy logic to HealthPack** (brief)
   - Similar code, but different broadcast:
   ```
   if <touching [Manta]?> then
       broadcast [Health Restored]
   end
   ```

---

### Part 5: Power-up Effects (25 minutes)

**Goal:** Implement what power-ups do

**Steps:**

1. **Rapid Fire effect** (12 min)
   - Need to track if rapid fire is active
   - Create variable: "RapidFireActive" (0 or 1)

   **On Manta sprite:**
   ```
   when I receive [Rapid Fire Activated]
   set [RapidFireActive] to [1]
   play sound [powerup]
   wait (5) seconds
   set [RapidFireActive] to [0]
   ```

   **Update shooting code on Manta:**
   ```
   if <key [space] pressed?> then
       create clone of [Bubble]
       if <(RapidFireActive) = [1]> then
           wait (0.05) seconds   // Very fast!
       else
           wait (0.2) seconds    // Normal speed
       end
   end
   ```

2. **Health Restore effect** (8 min)
   - Much simpler!
   **On Manta sprite:**
   ```
   when I receive [Health Restored]
   change [ReefHealth] by (30)
   play sound [heal]
   // Cap health at 100
   if <(ReefHealth) > (100)> then
       set [ReefHealth] to (100)
   end
   ```

3. **Add power-up sounds** (5 min)
   - Add sound effects for collecting power-ups
   - Positive, rewarding sounds
   - "Chime", "Collect", "Magic Spell"

---

### Part 6: Testing & Balance (10 minutes)

**Goal:** Test and adjust power-ups

**Steps:**

1. **Play testing** (5 min)
   - "Play and try to collect power-ups"
   - "Does Rapid Fire feel powerful?"
   - "Does Health help when you need it?"

2. **Balance adjustments** (5 min)
   - **Rapid Fire too weak:** Longer duration (7 seconds)
   - **Rapid Fire too strong:** Shorter duration (3 seconds)
   - **Health too much:** Less healing (20 instead of 30)
   - **Power-ups too rare:** Shorter spawn time (8 seconds)

---

### Part 7: Wrap-up (5 minutes)

**Steps:**

1. **Save projects** (1 min)

2. **Power-up showcase** (2 min)
   - Quick demonstrations of power-ups in action

3. **Preview** (2 min)
   - "Next week is our FINAL WEEK!"
   - "We'll polish the game and then..."
   - "FINAL SHOWCASE—all THREE games!"
   - "You'll show off everything you've made!"
   - "A hui hou!"

---

## The Code

**On RapidFire sprite:**
```
when green flag clicked
hide
forever
    wait (pick random (10) to (15)) seconds
    create clone of [myself]
end

when I start as a clone
show
go to x: (pick random (-200) to (200)) y: (180)
repeat until <<(y position) < (-170)> or <touching [Manta]?>>
    change y by (-2)
    wait (0.05) seconds
end
if <touching [Manta]?> then
    broadcast [Rapid Fire Activated]
end
delete this clone
```

**On Manta sprite (additions):**
```
// Initialize
when green flag clicked
set [RapidFireActive] to [0]

// Rapid Fire handler
when I receive [Rapid Fire Activated]
set [RapidFireActive] to [1]
play sound [powerup]
wait (5) seconds
set [RapidFireActive] to [0]

// Health handler
when I receive [Health Restored]
change [ReefHealth] by (30)
if <(ReefHealth) > (100)> then
    set [ReefHealth] to (100)
end
play sound [heal]

// Updated shooting (in forever loop)
if <key [space] pressed?> then
    create clone of [Bubble]
    if <(RapidFireActive) = [1]> then
        wait (0.05) seconds
    else
        wait (0.2) seconds
    end
end
```

---

## Key Concepts Introduced

| Concept | Explanation |
|---------|-------------|
| Power-ups | Collectible items that grant temporary abilities |
| Timed Effects | Abilities that last for a set duration |
| State Variables | Tracking whether an effect is active |
| Health Caps | Preventing values from exceeding maximums |

---

## Assessment Checklist

- [ ] At least 2 power-up sprites created
- [ ] Power-ups spawn randomly
- [ ] Power-ups fall and can be collected
- [ ] Rapid Fire increases shooting speed
- [ ] Health power-up restores reef health
- [ ] Health doesn't exceed maximum
- [ ] Power-up sounds play
- [ ] Project is saved

---

## Troubleshooting Guide

| Problem | Solution |
|---------|----------|
| Power-ups never appear | Check forever loop with create clone |
| Effect doesn't activate | Check broadcast name matches exactly |
| Rapid Fire doesn't end | Make sure wait and set to 0 are in handler |
| Health exceeds 100 | Add the "if ReefHealth > 100" cap |

---

## Differentiation

**For students who finish early:**
- Add visual indicator when power-up is active
- Create additional power-up types
- Add power-up expiration warning (flashing)

**For students who need more support:**
- Implement just Health power-up (simpler)
- Skip the RapidFireActive variable, just use longer shoot wait
- Provide code to copy

---

## Next Session Preview

**Week 12, Session 1: Final Polish**
- Add title screen
- Add instructions
- Final testing and debugging
- Prepare for showcase!
