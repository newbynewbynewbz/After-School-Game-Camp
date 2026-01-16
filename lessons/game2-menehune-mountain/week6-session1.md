# Week 6, Session 1: Jump, Menehune, Jump!

## Session Overview

| Item | Details |
|------|---------|
| **Game** | Menehune Mountain |
| **Week** | 6 of 12 (Week 2 of Game 2) |
| **Session** | 11 of 24 |
| **Duration** | 1 hour 30 minutes |
| **Goal** | Implement jumping mechanics |

---

## Learning Objectives

By the end of this session, students will be able to:
1. Explain how jumping works in a physics engine
2. Program a jump that works with gravity
3. Prevent jumping while already in the air
4. Create a "grounded" variable to track if on ground
5. Adjust jump height and feel

---

## Reasoning

Jumping is the core mechanic of every platformer. A good jump "feels" right—responsive but not floaty. This session teaches students how jumping is just giving the player upward velocity, which gravity then counteracts. Understanding this physics simulation is key to game development.

---

## Materials Needed

- [ ] Chromebooks for each student
- [ ] Projector/screen for demonstrations

---

## Session Timeline

| Time | Activity | Duration |
|------|----------|----------|
| 0:00 | Warm-up & Gravity Check | 10 min |
| 0:10 | How Jumping Works | 15 min |
| 0:25 | Programming the Jump | 25 min |
| 0:50 | Preventing Double Jump | 20 min |
| 1:10 | Tuning the Jump Feel | 15 min |
| 1:25 | Wrap-up | 5 min |

---

## Detailed Lesson Plan

### Part 1: Warm-up & Gravity Check (10 minutes)

**Goal:** Verify gravity is working

**Steps:**

1. **Open projects** (4 min)
   - "Aloha! Open Menehune Mountain"
   - "Test your gravity—does your menehune fall and land?"

2. **Fix any issues** (4 min)
   - Help students whose gravity isn't working
   - Common issue: Wrong ground color in sensing block

3. **Today's goal** (2 min)
   - "Your menehune falls... but it can't go UP!"
   - "Today we add JUMPING!"

---

### Part 2: How Jumping Works (15 minutes)

**Goal:** Understand the physics of jumping

**Steps:**

1. **Real-world jump** (5 min)
   - "When you jump, what happens?"
   - "You push off the ground and go UP"
   - "Then you slow down..."
   - "Stop at the top..."
   - "And come back DOWN"
   - "Gravity is always pulling you down!"

2. **In game terms** (5 min)
   - "To jump, we give ourselves UPWARD velocity"
   - "Remember: positive Y = up, negative Y = down"
   - "Jump = set yVelocity to a positive number"
   - "Gravity keeps subtracting from velocity"
   - Draw on whiteboard:
   ```
   Jump: yVelocity = 15 (going up fast)
   Gravity: yVelocity = 14 (still up, slower)
   Gravity: yVelocity = 13
   ...
   Gravity: yVelocity = 0 (at the top!)
   Gravity: yVelocity = -1 (starting to fall)
   Gravity: yVelocity = -2 (falling faster)
   ...
   Land: yVelocity = 0 (stopped)
   ```

3. **The simple idea** (5 min)
   - "Jumping is just changing yVelocity to a positive number"
   - "Gravity does all the rest!"
   - "To jump higher: bigger starting number"
   - "To jump lower: smaller starting number"

---

### Part 3: Programming the Jump (25 minutes)

**Goal:** Add basic jumping to the game

**Steps:**

1. **Add the jump code** (10 min)
   - Inside the forever loop, add:
   ```
   if <key [up arrow] pressed?> then
       set [yVelocity] to (12)
   end
   ```

   - Full code now looks like:
   ```
   when green flag clicked
   set [yVelocity] to [0]
   go to x: (-200) y: (100)
   forever
       // Gravity
       change [yVelocity] by (-1)
       change y by (yVelocity)

       // Ground detection
       if <touching color [ground]?> then
           set [yVelocity] to [0]
           change y by (1)
       end

       // Jumping
       if <key [up arrow] pressed?> then
           set [yVelocity] to (12)
       end

       // Left/Right movement (keep existing code)
       ...
   end
   ```

2. **Test the jump!** (5 min)
   - Click green flag
   - Press up arrow
   - "The menehune jumps!"
   - Try jumping while moving left/right—it should work!

3. **Identify the problem** (5 min)
   - "Hold down the up arrow"
   - What happens? (Menehune flies forever!)
   - "We can jump while in the air!"
   - "That's not realistic. We need to fix it."

4. **Students add jumping** (5 min)
   - "Add jumping to your game"
   - "Test it and see the same problem"

---

### Part 4: Preventing Double Jump (20 minutes)

**Goal:** Only allow jumping when on the ground

**Steps:**

1. **The concept** (5 min)
   - "We need to know: Is the menehune on the ground?"
   - "Only if YES, can we jump"
   - "We'll use a variable to track this"
   - "Call it 'onGround'"
   - Values: 1 = on ground, 0 = in air

2. **Create the onGround variable** (3 min)
   - Go to Variables → Make a Variable
   - Name: "onGround"
   - This will be 1 (true) or 0 (false)

3. **Update ground detection** (7 min)
   - Modify the ground detection code:
   ```
   // Ground detection
   if <touching color [ground]?> then
       set [yVelocity] to [0]
       change y by (1)
       set [onGround] to [1]
   else
       set [onGround] to [0]
   end
   ```

   - "Now onGround is 1 when touching ground, 0 when in air"

4. **Update jump to check onGround** (5 min)
   - Modify jump code:
   ```
   // Jumping - only when on ground!
   if <<key [up arrow] pressed?> and <(onGround) = [1]>> then
       set [yVelocity] to (12)
   end
   ```

   - "Now we can only jump if up arrow is pressed AND we're on ground"

5. **Test it!** (3 min)
   - Click green flag
   - Press up—you jump once
   - Hold up—no more flying!
   - Land, then jump again—works!
   - "Now it works like a real platformer!"

---

### Part 5: Tuning the Jump Feel (15 minutes)

**Goal:** Adjust jump to feel good

**Steps:**

1. **Jump height** (5 min)
   - "Change the jump velocity number"
   - Try 8: Lower jump
   - Try 15: Higher jump
   - Try 20: Super high!
   - "Find what feels right for your game"

2. **Gravity strength** (5 min)
   - "Gravity affects how the jump feels too"
   - Stronger gravity (-1.5): Faster fall, snappier jump
   - Weaker gravity (-0.5): Floaty feel
   - "Experiment with both jump velocity and gravity"

3. **Students tune their jumps** (5 min)
   - "Spend 5 minutes making your jump feel good"
   - "Try different combinations"
   - "Ask a neighbor to test your jump!"

---

### Part 6: Wrap-up (5 minutes)

**Steps:**

1. **Save projects** (1 min)

2. **Quick share** (2 min)
   - "Whose jump feels really good? Let's see!"
   - 1-2 quick demonstrations

3. **Preview** (2 min)
   - "Now we can walk and jump..."
   - "But there's nowhere to jump TO!"
   - "Next session: PLATFORMS!"
   - "We'll build the mountain to climb!"
   - "A hui hou!"

---

## The Code So Far

```
when green flag clicked
set [yVelocity] to [0]
set [onGround] to [0]
go to x: (-200) y: (100)
forever
    // Gravity
    change [yVelocity] by (-1)
    change y by (yVelocity)

    // Ground detection
    if <touching color [ground]?> then
        set [yVelocity] to [0]
        change y by (1)
        set [onGround] to [1]
    else
        set [onGround] to [0]
    end

    // Jumping
    if <<key [up arrow] pressed?> and <(onGround) = [1]>> then
        set [yVelocity] to (12)
    end

    // Left/Right movement
    if <key [right arrow] pressed?> then
        change x by (5)
        point in direction (90)
        next costume
    end
    if <key [left arrow] pressed?> then
        change x by (-5)
        point in direction (-90)
        next costume
    end

    wait (0.05) seconds
end
```

---

## Key Concepts Introduced

| Concept | Explanation |
|---------|-------------|
| Jump Velocity | Initial upward speed when jumping |
| Grounded Check | Knowing if player can jump (on ground) |
| Boolean Logic | Using AND to combine conditions |
| Game Feel | Tuning numbers to make actions feel good |

---

## Assessment Checklist

- [ ] Jump works with up arrow
- [ ] Cannot jump while in the air
- [ ] onGround variable tracks ground state
- [ ] Jump and movement work together
- [ ] Student experimented with jump feel
- [ ] Project is saved

---

## Troubleshooting Guide

| Problem | Solution |
|---------|----------|
| Can still double jump | Check that onGround is set to 0 in the else block |
| Can't jump at all | Check onGround is being set to 1 when on ground |
| Jump too high/low | Adjust the yVelocity value (12 is default) |
| Floaty/heavy feel | Adjust gravity value (-1 is default) |
| AND block issues | Make sure both conditions are inside the AND operator |

---

## Next Session Preview

**Week 6, Session 2: Building Platforms**
- Create platform sprites
- Make platforms solid (can stand on them)
- Design the first level of the mountain
