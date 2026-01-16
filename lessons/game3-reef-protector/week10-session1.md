# Week 10, Session 1: Invaders Approach!

## Session Overview

| Item | Details |
|------|---------|
| **Game** | Reef Protector |
| **Week** | 10 of 12 (Week 2 of Game 3) |
| **Session** | 19 of 24 |
| **Duration** | 1 hour 30 minutes |
| **Goal** | Create enemy sprites that spawn and move toward the reef |

---

## Learning Objectives

By the end of this session, students will be able to:
1. Create enemy sprites (invasive species)
2. Use cloning to spawn enemies
3. Program enemy movement patterns
4. Use random positions for enemy spawning
5. Create a spawn timer system

---

## Reasoning

Enemies are what make defender games challenging. Without enemies, there's nothing to defend against! This session applies cloning (learned with projectiles) to enemies. Students will learn random positioning, which makes the game unpredictable and replayable.

---

## Materials Needed

- [ ] Chromebooks for each student
- [ ] Projector/screen for demonstrations
- [ ] Images of crown-of-thorns starfish (optional)

---

## Session Timeline

| Time | Activity | Duration |
|------|----------|----------|
| 0:00 | Warm-up & Shooting Check | 10 min |
| 0:10 | Enemy Design Discussion | 10 min |
| 0:20 | Creating Enemy Sprites | 20 min |
| 0:40 | Enemy Spawning System | 25 min |
| 1:05 | Enemy Movement | 15 min |
| 1:20 | Wrap-up | 10 min |

---

## Detailed Lesson Plan

### Part 1: Warm-up & Shooting Check (10 minutes)

**Goal:** Verify shooting works

**Steps:**

1. **Open and test** (5 min)
   - "Aloha! Test your shooting"
   - "Move and shoot—do bubbles fly upward?"

2. **Today's addition** (5 min)
   - "Now we need something to SHOOT AT!"
   - "Today we add ENEMIES"
   - "They'll spawn at the top and move down toward the reef"

---

### Part 2: Enemy Design Discussion (10 minutes)

**Goal:** Plan the enemy types

**Steps:**

1. **Our enemies: Invasive species** (5 min)
   - **Crown-of-thorns starfish (COTS)**
     - Real invasive species in Pacific reefs
     - Eats coral—a single starfish can destroy lots of reef
     - Covered in venomous spines
   - **Invasive algae**
     - Smothers coral
     - Blocks sunlight

2. **Enemy behavior** (5 min)
   - Spawn at top of screen
   - Move downward toward reef
   - If they reach the reef → damage it
   - If hit by bubble → destroyed!

---

### Part 3: Creating Enemy Sprites (20 minutes)

**Goal:** Create enemy sprites

**Steps:**

1. **Create starfish enemy** (12 min)
   - Click **Paint** → new sprite
   - Name it "Starfish"

   **Drawing the starfish:**
   - Draw a 5-pointed star shape
   - Color: Purple/maroon (COTS are colorful)
   - Add small dots for "spines"
   - Size: Medium (about 40-50 pixels)
   - Make it look menacing!

2. **Create algae enemy (optional)** (6 min)
   - Paint new sprite
   - Name it "Algae"
   - Draw a blobby green shape
   - Multiple shades of green
   - Smaller than starfish

3. **Position enemies** (2 min)
   - Move enemy sprites to top of stage (we'll spawn them there)
   - Add initial code to hide:
   ```
   when green flag clicked
   hide
   ```

---

### Part 4: Enemy Spawning System (25 minutes)

**Goal:** Create continuous enemy spawning

**Steps:**

1. **Spawning concept** (5 min)
   - "Enemies should appear throughout the game"
   - "Not all at once—in waves"
   - "We'll use a timer to spawn enemies"
   - "And RANDOM positions so it's unpredictable"

2. **Find the random block** (3 min)
   - Go to **Operators** (green blocks)
   - Find `pick random (1) to (10)`
   - "This gives a random number between the two values"
   - "We'll use it for random X positions"

3. **Create spawn controller** (12 min)
   - On **Starfish** sprite:
   ```
   when green flag clicked
   hide
   forever
       wait (2) seconds
       create clone of [myself]
   end

   when I start as a clone
   show
   go to x: (pick random (-200) to (200)) y: (180)
   // Movement code will go here
   ```

   **Explain:**
   - Every 2 seconds, create a clone
   - Clone appears at random X position, Y = 180 (top)
   - `pick random -200 to 200` covers most of the stage width

4. **Test spawning** (5 min)
   - Click green flag
   - Starfish should appear at top every 2 seconds
   - Random positions each time!
   - "Enemies are spawning!"
   - Problem: They don't move yet...

---

### Part 5: Enemy Movement (15 minutes)

**Goal:** Make enemies move toward the reef

**Steps:**

1. **Program downward movement** (8 min)
   - Update Starfish clone behavior:
   ```
   when I start as a clone
   show
   go to x: (pick random (-200) to (200)) y: (180)
   repeat until <(y position) < (-170)>
       change y by (-3)
       wait (0.05) seconds
   end
   delete this clone
   ```

   **Explain:**
   - Move down (change y by -3)
   - Until y < -170 (reached bottom/reef area)
   - Then delete (for now—later this will damage reef)

2. **Add variation** (4 min)
   - Make enemies move at different speeds:
   ```
   set [mySpeed] to (pick random (2) to (5))
   repeat until <(y position) < (-170)>
       change y by ((0) - (mySpeed))
   ```
   - Or keep it simple with fixed speed

3. **Test the full system** (3 min)
   - Click green flag
   - Enemies spawn at top
   - Move down randomly
   - Disappear at bottom
   - "Enemies are attacking!"

---

### Part 6: Wrap-up (10 minutes)

**Steps:**

1. **Save projects** (2 min)

2. **Enemy showcase** (5 min)
   - "Show your enemies to your neighbor!"
   - "Do they spawn and move?"
   - Quick demonstrations

3. **Preview** (3 min)
   - "Now we have bubbles AND enemies..."
   - "But they don't interact yet!"
   - "Next session: COMBAT!"
   - "Bubbles will destroy enemies"
   - "You'll earn POINTS!"
   - "A hui hou!"

---

## The Code

**On Starfish sprite:**
```
when green flag clicked
hide
forever
    wait (2) seconds
    create clone of [myself]
end

when I start as a clone
show
go to x: (pick random (-200) to (200)) y: (180)
repeat until <(y position) < (-170)>
    change y by (-3)
    wait (0.05) seconds
end
delete this clone
```

---

## Key Concepts Introduced

| Concept | Explanation |
|---------|-------------|
| Enemy Spawning | Creating enemies at regular intervals |
| Random Position | Using pick random for unpredictable placement |
| Spawn Timer | Controlling enemy frequency with wait blocks |
| Enemy Movement | Moving clones toward the player/goal |

---

## Assessment Checklist

- [ ] Starfish enemy sprite created
- [ ] Original enemy is hidden
- [ ] Enemies spawn every few seconds
- [ ] Enemies appear at random X positions
- [ ] Enemies move downward
- [ ] Enemies delete when reaching bottom
- [ ] Project is saved

---

## Troubleshooting Guide

| Problem | Solution |
|---------|----------|
| No enemies appear | Check "create clone" is in forever loop |
| Enemies appear in same spot | Check using "pick random" for x position |
| Enemies don't move | Check "change y by" in clone behavior |
| Enemies stack up | Check "delete this clone" at end |
| Too many enemies | Increase wait time (3-4 seconds) |

---

## Differentiation

**For students who finish early:**
- Create second enemy type (Algae)
- Add variation to enemy movement (zigzag)
- Make enemies spawn faster over time

**For students who need more support:**
- Use just one enemy type
- Use fixed positions instead of random
- Focus on spawning before movement

---

## Next Session Preview

**Week 10, Session 2: Defeating Enemies**
- Collision between bubbles and enemies
- Destroying enemies
- Score system
- Enemy defeat effects
