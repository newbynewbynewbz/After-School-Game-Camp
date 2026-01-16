# Week 5, Session 2: Gravity!

## Session Overview

| Item | Details |
|------|---------|
| **Game** | Menehune Mountain |
| **Week** | 5 of 12 (Week 1 of Game 2) |
| **Session** | 10 of 24 |
| **Duration** | 1 hour 30 minutes |
| **Goal** | Program gravity so the character falls realistically |

---

## Learning Objectives

By the end of this session, students will be able to:
1. Explain what gravity does in a platformer
2. Create and use variables
3. Understand the concept of velocity
4. Program a sprite to fall with increasing speed
5. Create ground that stops the player

---

## Reasoning

Gravity is what makes platformers feel real. Without it, characters would float around like in space. This session introduces **variables**—a fundamental programming concept. Variables let us track changing values like speed, score, and position.

Understanding gravity and velocity opens the door to physics-based games.

---

## Materials Needed

- [ ] Chromebooks for each student
- [ ] Projector/screen for demonstrations
- [ ] Ball for gravity demonstration (optional)

---

## Session Timeline

| Time | Activity | Duration |
|------|----------|----------|
| 0:00 | Warm-up & Review | 10 min |
| 0:10 | Understanding Gravity | 10 min |
| 0:20 | Introduction to Variables | 20 min |
| 0:40 | Programming Gravity | 25 min |
| 1:05 | Creating the Ground | 15 min |
| 1:20 | Wrap-up | 10 min |

---

## Detailed Lesson Plan

### Part 1: Warm-up & Review (10 minutes)

**Goal:** Check projects and set up for gravity

**Steps:**

1. **Login and test** (5 min)
   - "Open your Menehune Mountain project"
   - "Test your movement—left and right arrows"
   - "Does your walking animation work?"

2. **Observe the problem** (3 min)
   - "Move your menehune around"
   - "What's missing? What's weird?"
   - Expected answer: "It floats! It doesn't fall!"

3. **Today's goal** (2 min)
   - "Today we add GRAVITY"
   - "Your menehune will fall down"
   - "Just like in real life!"

---

### Part 2: Understanding Gravity (10 minutes)

**Goal:** Understand how gravity works in games

**Steps:**

1. **Real gravity demonstration** (3 min)
   - Drop a ball or object
   - "What happens when I let go?"
   - "It falls DOWN"
   - "That's gravity—it pulls everything toward the ground"

2. **Gravity makes things FASTER** (4 min)
   - "Here's the tricky part..."
   - "When you fall, you start slow and get FASTER"
   - "Drop something from a high place vs a low place—which hits harder?"
   - "The higher one! Because it had more time to speed up"

3. **Gravity in games** (3 min)
   - "In platformers, gravity pulls your character down"
   - "If you're standing on something, you don't fall"
   - "If you walk off a platform, you fall!"
   - "If you jump, you go up, slow down, then fall back down"

---

### Part 3: Introduction to Variables (20 minutes)

**Goal:** Learn to create and use variables

**Steps:**

1. **What is a variable?** (5 min)
   - "A variable is like a box that holds information"
   - "We give it a name and put something inside"
   - Real-world examples:
     - Score = 100 (number in a box labeled "Score")
     - Name = "Koa" (text in a box labeled "Name")
     - Falling Speed = 5 (number in a box labeled "Falling Speed")
   - "Variables can CHANGE—that's why they're called variables!"

2. **Create a variable in Scratch** (7 min)
   - Click **Variables** (orange category)
   - Click **Make a Variable**
   - Name it: "yVelocity"
   - Click OK

   **Explain:**
   - "yVelocity means how fast we're moving up or down"
   - "Positive = going up"
   - "Negative = going down"
   - "We'll use this to make gravity work"

   **New blocks appeared:**
   - `(yVelocity)` - the variable's current value
   - `set [yVelocity] to [0]` - set the value
   - `change [yVelocity] by [1]` - add to the value

3. **Variable exercises** (8 min)
   - "Let's practice with a simple test"
   ```
   when green flag clicked
   set [yVelocity] to [0]
   forever
       change [yVelocity] by (-1)
       say (yVelocity)
   end
   ```
   - Run it: "See the number getting more and more negative?"
   - "That's gravity pulling down!"
   - "Now we need to use this to actually MOVE the sprite"

---

### Part 4: Programming Gravity (25 minutes)

**Goal:** Make the menehune fall with gravity

**Steps:**

1. **The gravity algorithm** (5 min)
   - On whiteboard:
   ```
   Every moment:
   1. Add gravity to velocity (makes us fall faster)
   2. Move by velocity (actually fall)
   ```
   - "Gravity keeps making velocity more negative"
   - "More negative = falling faster"

2. **Implement gravity** (10 min)
   - Remove or modify the test code
   - Add this to the menehune's forever loop:

   ```
   when green flag clicked
   set [yVelocity] to [0]
   go to x: (-200) y: (100)
   forever
       // Gravity
       change [yVelocity] by (-1)
       change y by (yVelocity)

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

3. **Test it!** (3 min)
   - Click green flag
   - "Watch! The menehune falls!"
   - "And it falls faster and faster!"
   - Problem: It falls forever, off the screen!

4. **Students add gravity** (7 min)
   - "Add gravity to your project"
   - "Make sure you create the yVelocity variable"
   - Walk around and help
   - Common issues:
     - Forgot to create variable
     - Using + instead of - for gravity
     - Code in wrong place

---

### Part 5: Creating the Ground (15 minutes)

**Goal:** Add ground that stops the player from falling forever

**Steps:**

1. **Create a ground backdrop** (5 min)
   - Click on Stage → Backdrops
   - Create or edit backdrop
   - Draw a brown/green strip at the bottom = ground
   - Color should be distinct (we'll detect it)
   - Name the color: Remember this is "ground brown"

2. **Detect the ground** (7 min)
   - Back on Menehune sprite
   - Add ground detection to the forever loop:

   ```
   // Gravity
   change [yVelocity] by (-1)
   change y by (yVelocity)

   // Ground detection
   if <touching color [ground brown]?> then
       set [yVelocity] to [0]
       change y by (1)
   end
   ```

   **Explain:**
   - "If we're touching the ground, stop falling"
   - "Set velocity to 0"
   - "Change y by 1 to pop up slightly (avoid getting stuck)"

3. **Test it!** (3 min)
   - Click green flag
   - Menehune should fall and land on the ground
   - "It stops! It's standing on the ground!"

---

### Part 6: Wrap-up (10 minutes)

**Steps:**

1. **Save projects** (2 min)
   - "Save your project!"

2. **Discussion** (5 min)
   - "What did we learn today?"
   - Key points:
     - Variables hold changing values
     - Gravity makes velocity more negative over time
     - We detect ground using color

3. **Preview** (3 min)
   - "Now our menehune falls and lands..."
   - "But it can't get back UP!"
   - "Next time: JUMPING!"
   - "A hui hou!"

---

## The Code So Far

**On Menehune sprite:**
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
| Variable | A named storage for changing values |
| Velocity | Speed in a direction (how fast and which way) |
| Gravity | Force that pulls down, increases falling speed |
| Ground Detection | Checking if sprite touches the ground color |

---

## Assessment Checklist

- [ ] yVelocity variable created
- [ ] Gravity makes sprite fall
- [ ] Sprite falls faster over time (acceleration)
- [ ] Ground/backdrop has ground color
- [ ] Sprite stops when touching ground
- [ ] Sprite doesn't get stuck in ground
- [ ] Project is saved

---

## Troubleshooting Guide

| Problem | Solution |
|---------|----------|
| Sprite doesn't fall | Check gravity code: `change yVelocity by (-1)` and `change y by (yVelocity)` |
| Falls too fast | Decrease gravity value (try -0.5) |
| Falls through ground | Make sure ground color matches exactly; use eyedropper |
| Gets stuck in ground | Add the `change y by (1)` in ground detection |
| Bounces on ground | Make sure you `set yVelocity to 0` when on ground |

---

## Differentiation

**For students who finish early:**
- Adjust gravity strength (try different values)
- Add a visual effect when landing
- Start designing platforms for next session

**For students who need more support:**
- Provide exact color code for ground
- Give code snippets to copy
- Focus on gravity first, ground detection second

---

## Teacher Notes

- Variables are a major concept—take time to explain
- The metaphor of "box with a label" helps students understand
- yVelocity being negative for falling can be confusing; relate to Y coordinates (down = lower numbers)
- If students are confused, draw the coordinate system on the board
- Ground detection must use the exact color—eyedropper is essential

---

## Next Session Preview

**Week 6, Session 1: Jump, Menehune, Jump!**
- Implement jumping mechanics
- Learn when jumping is allowed (on ground only)
- Introduction to jump velocity
