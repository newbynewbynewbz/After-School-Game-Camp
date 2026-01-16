# Week 9, Session 2: Shooting Bubbles

## Session Overview

| Item | Details |
|------|---------|
| **Game** | Reef Protector |
| **Week** | 9 of 12 (Week 1 of Game 3) |
| **Session** | 18 of 24 |
| **Duration** | 1 hour 30 minutes |
| **Goal** | Program the player to shoot bubble projectiles |

---

## Learning Objectives

By the end of this session, students will be able to:
1. Explain what cloning is in Scratch
2. Create a projectile sprite
3. Use "create clone" to make copies
4. Program clone behavior
5. Shoot projectiles with a key press

---

## Reasoning

Cloning is one of the most powerful concepts in Scratch. Instead of creating dozens of individual sprites, you create one "template" and make copies (clones) as needed. This is how games create bullets, enemies, coins, and particles. Understanding cloning opens up many game possibilities.

---

## Materials Needed

- [ ] Chromebooks for each student
- [ ] Projector/screen for demonstrations

---

## Session Timeline

| Time | Activity | Duration |
|------|----------|----------|
| 0:00 | Warm-up & Movement Check | 10 min |
| 0:10 | Introduction to Cloning | 15 min |
| 0:25 | Creating the Bubble Projectile | 15 min |
| 0:40 | Programming Clone Behavior | 25 min |
| 1:05 | Shooting Mechanics | 15 min |
| 1:20 | Wrap-up | 10 min |

---

## Detailed Lesson Plan

### Part 1: Warm-up & Movement Check (10 minutes)

**Goal:** Verify manta movement works

**Steps:**

1. **Open and test** (5 min)
   - "Aloha! Open Reef Protector"
   - "Test your manta—does it move smoothly?"
   - "Does it stay on screen?"

2. **Today's goal** (5 min)
   - "Today your manta learns to SHOOT!"
   - "Press spacebar → shoot a bubble"
   - "To do this, we'll learn about CLONING"

---

### Part 2: Introduction to Cloning (15 minutes)

**Goal:** Understand the cloning concept

**Steps:**

1. **The problem** (5 min)
   - "In our game, we need to shoot many bubbles"
   - "We could create Bubble1, Bubble2, Bubble3... but that's tedious!"
   - "What if we want 100 bubbles?"
   - "There's a better way: CLONING"

2. **What is a clone?** (5 min)
   - "A clone is a copy of a sprite"
   - "One 'original' sprite can make many clones"
   - "Each clone runs its own code independently"
   - Real-world analogy: Photocopy machine
   - "One original document, many copies"

3. **Cloning blocks** (5 min)
   - Go to **Control** (orange blocks)
   - Find these blocks:
     - `create clone of [myself]` — Makes a copy
     - `when I start as a clone` — Code for clones to run
     - `delete this clone` — Removes a clone
   - "The ORIGINAL sprite stays hidden"
   - "CLONES appear, do something, then disappear"

---

### Part 3: Creating the Bubble Projectile (15 minutes)

**Goal:** Create the bullet/projectile sprite

**Steps:**

1. **Create bubble sprite** (10 min)
   - Click **Paint** to create new sprite
   - Name it "Bubble"

   **Drawing the bubble:**
   - Use the **Circle** tool
   - Draw a small circle (about 15-20 pixels)
   - Fill with light blue
   - Add a tiny white spot for shine/reflection
   - Keep it small—it's a projectile!

   **Alternative:** Search library for "ball" and recolor

2. **Position and hide** (5 min)
   - The original bubble should be hidden
   - Only clones will be visible
   - Add initial code:
   ```
   when green flag clicked
   hide
   ```
   - Test: Click green flag, bubble should be invisible

---

### Part 4: Programming Clone Behavior (25 minutes)

**Goal:** Make clones move and disappear

**Steps:**

1. **What should a bubble clone do?** (3 min)
   - Appear where the manta is
   - Move upward
   - Disappear when off screen
   - Disappear when hitting an enemy (next session)

2. **Basic clone behavior** (12 min)
   - On Bubble sprite:
   ```
   when I start as a clone
   show
   go to [Manta]
   repeat until <(y position) > (180)>
       change y by (10)
   end
   delete this clone
   ```

   **Explain:**
   - `when I start as a clone` — Runs when a clone is created
   - `show` — Make the clone visible
   - `go to [Manta]` — Start at manta's position
   - `repeat until y > 180` — Move up until off screen
   - `change y by 10` — Move upward
   - `delete this clone` — Remove when off screen

3. **Test by manual cloning** (5 min)
   - Temporarily add to Bubble:
   ```
   when green flag clicked
   hide
   wait (1) second
   create clone of [myself]
   ```
   - Click green flag
   - After 1 second, a bubble should appear and fly up!
   - "It works! Now we need to shoot on command"

4. **Clean up test code** (5 min)
   - Remove the "wait... create clone" test code
   - Keep only:
   ```
   when green flag clicked
   hide
   ```
   - The manta will control when to create clones

---

### Part 5: Shooting Mechanics (15 minutes)

**Goal:** Shoot when pressing spacebar

**Steps:**

1. **Move shooting control to Manta** (7 min)
   - On **Manta** sprite, add to the forever loop:
   ```
   if <key [space] pressed?> then
       create clone of [Bubble]
       wait (0.2) seconds
   end
   ```

   **Explain:**
   - When space is pressed, create a Bubble clone
   - `wait 0.2` prevents shooting too fast (fire rate limit)

2. **Test shooting** (5 min)
   - Click green flag
   - Move manta around
   - Press space
   - Bubbles should shoot upward!
   - "You're shooting!"

3. **Adjust fire rate** (3 min)
   - "Want to shoot faster? Make wait smaller (0.1)"
   - "Want to shoot slower? Make wait bigger (0.5)"
   - Students experiment with fire rate

---

### Part 6: Wrap-up (10 minutes)

**Steps:**

1. **Save projects** (2 min)

2. **Clone celebration** (5 min)
   - "You learned CLONING today!"
   - "This is how real games make bullets, enemies, coins..."
   - "Show your neighbor your shooting!"

3. **Preview** (3 min)
   - "Now we can shoot... but what are we shooting AT?"
   - "Next session: ENEMIES!"
   - "Invasive species will attack the reef"
   - "Your bubbles will defeat them!"
   - "A hui hou!"

---

## The Code

**On Bubble sprite:**
```
when green flag clicked
hide

when I start as a clone
show
go to [Manta]
repeat until <(y position) > (180)>
    change y by (10)
end
delete this clone
```

**On Manta sprite (addition to forever loop):**
```
// Shooting
if <key [space] pressed?> then
    create clone of [Bubble]
    wait (0.2) seconds
end
```

---

## Key Concepts Introduced

| Concept | Explanation |
|---------|-------------|
| Clone | A copy of a sprite created during the game |
| Original Sprite | The "template" that stays hidden |
| Clone Behavior | Code that runs for each individual clone |
| Fire Rate | How quickly projectiles can be shot |
| Delete This Clone | Removing a clone when no longer needed |

---

## Assessment Checklist

- [ ] Bubble sprite created
- [ ] Original bubble is hidden
- [ ] Pressing space creates bubble clones
- [ ] Clones appear at manta's position
- [ ] Clones move upward
- [ ] Clones delete when off screen
- [ ] Fire rate prevents too-fast shooting
- [ ] Project is saved

---

## Troubleshooting Guide

| Problem | Solution |
|---------|----------|
| No bubbles appear | Check original has "hide", clone has "show" |
| Bubbles don't move | Check "change y by" is in the repeat loop |
| Bubbles appear in wrong place | Check "go to Manta" is in clone behavior |
| Too many bubbles | Increase wait time after creating clone |
| Bubbles never disappear | Check "delete this clone" at end of repeat |

---

## Differentiation

**For students who finish early:**
- Add a shooting sound
- Make bubble animated (wobbling)
- Add multiple bullets at once (spread shot)

**For students who need more support:**
- Copy code exactly from demonstration
- Focus on clone behavior before shooting control
- Pair with peer for debugging

---

## Cloning Best Practices

**Do:**
- Always hide the original sprite
- Always delete clones when done
- Use "when I start as a clone" for clone behavior
- Limit how fast clones are created

**Don't:**
- Create clones without deleting them (memory issues!)
- Use "when green flag clicked" for clone behavior
- Create clones too rapidly (can slow down game)

---

## Next Session Preview

**Week 10, Session 1: Invaders Approach!**
- Create enemy sprites (starfish, algae)
- Program enemy spawning with clones
- Enemy movement patterns
- Multiple enemy types
