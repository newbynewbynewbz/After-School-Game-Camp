# Week 2, Session 2: Collision Detection

## Session Overview

| Item | Details |
|------|---------|
| **Game** | Honu's Journey Home |
| **Week** | 2 of 4 |
| **Session** | 4 of 8 |
| **Duration** | 1 hour 30 minutes |
| **Goal** | Program honu to detect and react to obstacles |

---

## Learning Objectives

By the end of this session, students will be able to:
1. Explain what collision detection is
2. Use the "touching" sensing block
3. Create "if-then" conditional statements
4. Program reactions to collisions (go back to start, lose life, etc.)
5. Use the "forever" loop for continuous checking

---

## Reasoning

Collision detection is what transforms a moving sprite into a game. Without it, players could pass through obstacles without consequence. This session introduces **conditionals** (if-then logic), which is one of the most important programming concepts.

Students will experience the satisfying moment when their game first "works"—when honu actually has to avoid obstacles.

---

## Materials Needed

- [ ] Chromebooks for each student
- [ ] Projector/screen for demonstration
- [ ] Whiteboard for flowchart diagrams

---

## Session Timeline

| Time | Activity | Duration |
|------|----------|----------|
| 0:00 | Warm-up & Review | 10 min |
| 0:10 | What is Collision Detection? | 10 min |
| 0:20 | The Sensing Blocks | 15 min |
| 0:35 | Introduction to If-Then | 15 min |
| 0:50 | Building Collision Code | 25 min |
| 1:15 | Testing & Debugging | 10 min |
| 1:25 | Wrap-up | 5 min |

---

## Detailed Lesson Plan

### Part 1: Warm-up & Review (10 minutes)

**Goal:** Check projects and prepare for today

**Steps:**

1. **Login and open project** (4 min)
   - "Aloha! Open your Honu's Journey project"
   - Verify everyone has their ocean and obstacles

2. **Quick test** (3 min)
   - "Move honu around your ocean"
   - "What happens when honu touches an obstacle?"
   - Answer: Nothing! It goes right through

3. **Today's goal** (3 min)
   - "Today we fix that!"
   - "We're going to make honu react when it touches something"
   - "This is called COLLISION DETECTION"

---

### Part 2: What is Collision Detection? (10 minutes)

**Goal:** Understand the concept of collision detection

**Steps:**

1. **Real-life examples** (4 min)
   - "What happens if you walk into a wall?" (You stop, it hurts)
   - "What happens in a soccer game if the ball touches the goal?" (GOAL!)
   - "What happens if you touch a hot stove?" (Ouch! You pull away)
   - "These are all COLLISIONS—when two things touch"

2. **In video games** (3 min)
   - "Games need to know when things touch"
   - Examples:
     - Mario touches a mushroom → gets bigger
     - Mario touches an enemy → loses a life
     - Ball touches paddle → bounces back
   - "We need to tell our game: IF honu touches the net, THEN do something"

3. **Our plan** (3 min)
   - Draw on whiteboard:
   ```
   IF honu touches obstacle
   THEN → go back to start
   ```
   - "This is called 'if-then' logic"
   - "It's one of the most important ideas in programming!"

---

### Part 3: The Sensing Blocks (15 minutes)

**Goal:** Learn about the sensing block category

**Steps:**

1. **Find the sensing blocks** (3 min)
   - Click on **Sensing** (light blue category)
   - "These blocks let sprites SENSE things around them"
   - "Like how you can feel if something is touching you"

2. **The "touching" block** (5 min)
   - Find "touching [mouse-pointer]?" block
   - "This block is a QUESTION block—see the pointed ends?"
   - "It asks: Is this sprite touching something?"
   - Click the dropdown: can choose mouse-pointer, edge, or any sprite

   **Demonstrate:**
   - Select "touching [Net]?" (or your obstacle name)
   - "This asks: Is honu touching the net?"
   - Show the checkbox next to the block
   - Check it to see the answer on stage (true/false)
   - Move honu to touch the net—watch it change to "true"!

3. **Students explore sensing** (7 min)
   - "Click on your honu sprite"
   - "Find the sensing blocks"
   - "Check the box next to 'touching [Net]?'"
   - "Move honu around—watch when it says true or false"
   - Walk around and verify students see the true/false changing

---

### Part 4: Introduction to If-Then (15 minutes)

**Goal:** Understand conditional logic

**Steps:**

1. **Find the Control blocks** (2 min)
   - Click on **Control** (orange category)
   - "These blocks CONTROL how our program runs"

2. **The if-then block** (5 min)
   - Find the "if < > then" block (C-shaped)
   - "This block makes DECISIONS"
   - "IF something is true, THEN do what's inside"
   - Point out the hexagonal hole (for question blocks)

   **Demonstrate on whiteboard:**
   ```
   IF it's raining THEN bring umbrella
   IF homework is done THEN play games
   IF honu touches net THEN go back to start
   ```

3. **Combining sensing and control** (5 min)
   - Drag "if < > then" to code area
   - Drag "touching [Net]?" INTO the hexagonal hole
   - "Now we need to add what happens if it's true"
   - Inside the if-then, add "go to x: -200 y: 0"
   - "This sends honu back to the left side"

4. **The forever loop** (3 min)
   - "But this only checks ONCE"
   - "We need it to check ALL THE TIME"
   - Find "forever" block (loops around)
   - Wrap the forever block AROUND the if-then
   - Add "when green flag clicked" on top
   - "Now it checks constantly!"

---

### Part 5: Building Collision Code (25 minutes)

**Goal:** Students program collision detection for their game

**Steps:**

1. **Teacher demonstrates complete code** (5 min)
   - Build this on the honu sprite:

   ```
   when green flag clicked
   go to x: (-200) y: (0)
   forever
       if <touching [Net]?> then
           go to x: (-200) y: (0)
       end
   end
   ```

   - Explain each piece:
     - Green flag: starts the game
     - First "go to": puts honu at starting position
     - Forever: keeps checking
     - If touching Net: goes back to start

   - **Test it!** Click green flag, move honu into net
   - "See? Honu goes back to start!"

2. **Students build the code** (12 min)
   - "Now you build this for your game"
   - "Make sure you're clicked on your HONU sprite"
   - Walk around and help
   - Common issues:
     - Wrong sprite selected
     - Missing forever loop
     - Sensing block not in the hexagon hole
     - Wrong sprite name in "touching"

3. **Add more obstacles** (8 min)
   - "What about your other obstacles?"
   - Option 1: Multiple if-then blocks inside the forever loop
   ```
   forever
       if <touching [Net]?> then
           go to x: (-200) y: (0)
       end
       if <touching [Plastic]?> then
           go to x: (-200) y: (0)
       end
   end
   ```

   - Option 2: Use "or" block (advanced)
   ```
   if <<touching [Net]?> or <touching [Plastic]?>> then
   ```

   - "Add collision detection for ALL your obstacles"

---

### Part 6: Testing & Debugging (10 minutes)

**Goal:** Test the game and fix problems

**Steps:**

1. **Playtesting** (5 min)
   - "Click the green flag and test your game"
   - "Try to swim past the obstacles"
   - "Does honu go back to start when it touches them?"

2. **Debugging common issues** (5 min)
   - **Problem:** Honu doesn't reset
     - Check: Is forever loop running? Is green flag clicked?
     - Check: Is the sprite name spelled correctly in "touching"?

   - **Problem:** Honu resets immediately
     - Check: Is honu starting position on top of an obstacle?
     - Solution: Move obstacle or change starting position

   - **Problem:** Works for one obstacle, not others
     - Check: Did you add if-then blocks for each obstacle?

---

### Part 7: Wrap-up (5 minutes)

**Goal:** Celebrate progress and preview next session

**Steps:**

1. **Save projects** (1 min)
   - "Save your project!"

2. **Celebrate!** (2 min)
   - "You just programmed collision detection!"
   - "This is how REAL video games work"
   - "You're thinking like a game developer now"

3. **Preview** (2 min)
   - "Right now, we reset to start when we hit something"
   - "Next time, we add a WAY TO WIN!"
   - "We'll add the beach where honu is trying to go"
   - "A hui hou!"

---

## The Code So Far

**Movement code (from before):**
```
when [right arrow] key pressed
change x by (10)

when [left arrow] key pressed
change x by (-10)

when [up arrow] key pressed
change y by (10)

when [down arrow] key pressed
change y by (-10)
```

**NEW Collision code (on Honu sprite):**
```
when green flag clicked
go to x: (-200) y: (0)
forever
    if <touching [Net]?> then
        go to x: (-200) y: (0)
    end
    if <touching [Plastic]?> then
        go to x: (-200) y: (0)
    end
end
```

---

## Key Concepts Introduced

| Concept | Explanation |
|---------|-------------|
| Collision Detection | Knowing when two things touch |
| Sensing Blocks | Blocks that detect information about the game |
| If-Then Conditional | Code that only runs when a condition is true |
| Forever Loop | Code that repeats continuously |
| Starting Position | Where the player begins each attempt |

---

## Assessment Checklist

- [ ] Student can explain what collision detection means
- [ ] Forever loop is present and working
- [ ] If-then block contains sensing block correctly
- [ ] Honu resets when touching obstacles
- [ ] All obstacles have collision detection
- [ ] Project is saved

---

## Troubleshooting Guide

| Problem | Solution |
|---------|----------|
| "Touching" block shows wrong sprites | Make sure sprite is named correctly; check dropdown |
| Code runs but nothing happens | Verify forever loop is connected to green flag |
| Honu teleports constantly | Starting position overlaps with an obstacle |
| Only works once | Missing the forever loop |
| Hexagon hole won't accept block | Only question blocks (pointed ends) fit in hexagons |

---

## Differentiation

**For students who finish early:**
- Add a sound effect when collision happens
- Add a visual effect (flash red, spin, etc.)
- Make honu say "Ouch!" when hit

**For students who need more support:**
- Focus on just one obstacle first
- Provide visual screenshot of the code structure
- Pair with peer buddy

---

## Teacher Notes

- The forever loop concept is crucial—make sure students understand why it's needed
- Some students may have trouble with the nested blocks (if-then inside forever)
- The "touching" block dropdown only shows sprites that exist—good debugging check
- If students are overwhelmed, have them copy your code exactly first, then modify
- This is a major milestone! Celebrate that their games now have real gameplay

---

## Next Session Preview

**Week 3, Session 1: Reaching the Beach**
- Add the beach/goal area
- Program win condition
- Introduction to broadcasting messages
- Adding a "You Win!" screen
