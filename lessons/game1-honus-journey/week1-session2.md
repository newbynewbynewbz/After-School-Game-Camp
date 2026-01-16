# Week 1, Session 2: Making Honu Move

## Session Overview

| Item | Details |
|------|---------|
| **Game** | Honu's Journey Home |
| **Week** | 1 of 4 |
| **Session** | 2 of 8 |
| **Duration** | 1 hour 30 minutes |
| **Goal** | Create the honu sprite and program movement with arrow keys |

---

## Learning Objectives

By the end of this session, students will be able to:
1. Delete and add sprites
2. Use the paint editor to create or modify a sprite
3. Use "when key pressed" events
4. Program four-directional movement (up, down, left, right)
5. Use "forever" loops to create continuous checking

---

## Reasoning

Movement is the foundation of almost every game. By teaching arrow key movement first, students immediately feel like they're creating a "real" game. The honu character connects to Hawaiian culture and introduces students to the game's theme of a sea turtle's journey to the beach.

This session also introduces the critical concept of **events**—code that runs when something happens. This is fundamental to all interactive programs.

---

## Materials Needed

- [ ] Chromebooks for each student
- [ ] Projector/screen for demonstration
- [ ] Reference image of a honu (optional)
- [ ] Whiteboard for drawing movement diagram

---

## Session Timeline

| Time | Activity | Duration |
|------|----------|----------|
| 0:00 | Warm-up & Review | 10 min |
| 0:10 | Introduction to Honu | 10 min |
| 0:20 | Creating the Honu Sprite | 20 min |
| 0:40 | Programming Movement | 30 min |
| 1:10 | Free Practice & Customization | 15 min |
| 1:25 | Wrap-up | 5 min |

---

## Detailed Lesson Plan

### Part 1: Warm-up & Review (10 minutes)

**Goal:** Reconnect with Scratch and prepare for today's work

**Steps:**

1. **Students log in** (3 min)
   - "Aloha! Log into Scratch and open your project from last time"
   - Help students who forgot their login

2. **Quick review** (5 min)
   - "Who remembers what these parts are called?"
   - Point to: Stage, Sprite Area, Block Palette, Code Area
   - "What does the green flag do?" (Runs the program)

3. **Today's preview** (2 min)
   - "Today we start building our game!"
   - "We're going to create a honu—a sea turtle—and make it move with the arrow keys"

---

### Part 2: Introduction to Honu (10 minutes)

**Goal:** Connect to Hawaiian culture and introduce the game concept

**Steps:**

1. **What is a honu?** (4 min)
   - "Honu is the Hawaiian word for sea turtle"
   - "Honu are very special in Hawaiian culture"
   - "They represent good luck, long life, and peace"
   - "Green sea turtles swim in the ocean and come to beaches to rest and lay eggs"

2. **Our game concept** (3 min)
   - "In our game, we're helping a honu swim through the ocean"
   - "The honu needs to avoid dangers and reach the beach"
   - "You'll control the honu with your arrow keys"

3. **Show the end goal** (3 min)
   - If you have a completed example, show it briefly
   - Or describe: "By the end of Week 4, your honu will swim through an ocean, avoid nets and trash, and reach the beach to win!"

---

### Part 3: Creating the Honu Sprite (20 minutes)

**Goal:** Replace the cat with a honu sprite

**Steps:**

1. **Delete the cat** (2 min)
   - "First, let's say goodbye to Scratch Cat"
   - Right-click on the cat sprite (below the stage)
   - Click **Delete**
   - "Don't worry, the cat is fine! It's just not in THIS project"

2. **Add a new sprite** (3 min)
   - Point to the sprite buttons (bottom right, blue circle with cat face)
   - Explain the options:
     - **Choose a Sprite**: Pick from Scratch's library
     - **Paint**: Draw your own
     - **Surprise**: Random sprite
     - **Upload**: Add an image from your computer

3. **Option A: Use Scratch's turtle** (if available) (5 min)
   - Click **Choose a Sprite**
   - Search for "turtle"
   - If there's a turtle, select it
   - "This can be our honu!"

4. **Option B: Paint your own honu** (10 min)
   - Click **Paint** (paintbrush icon)
   - "Let's draw our own honu!"

   **Drawing steps:**
   - Select the **Circle** tool
   - Draw an oval for the body (green or brown)
   - Draw a smaller circle for the head
   - Use the **Line** or **Rectangle** tool for flippers
   - Add small circles for eyes

   **Tips:**
   - Use the **Fill** tool to color shapes
   - Use **Undo** (Ctrl+Z) if you make a mistake
   - Keep it simple—it doesn't need to be perfect!

5. **Name the sprite** (2 min)
   - Click on the sprite name (says "Sprite1")
   - Change it to "Honu"
   - "Always name your sprites! It helps you stay organized"

---

### Part 4: Programming Movement (30 minutes)

**Goal:** Make the honu move with arrow keys

**Steps:**

1. **Explain the plan** (3 min)
   - Draw on whiteboard:
   ```
        ↑ (up)
        |
   ← ───┼─── →
   (left) (right)
        |
        ↓ (down)
   ```
   - "We need four different commands—one for each arrow key"

2. **First movement: Right arrow** (7 min)
   - "Let's start with moving right"
   - Click on **Events** (yellow blocks)
   - Drag "when [space] key pressed" to code area
   - Click the dropdown and change "space" to "right arrow"
   - Click on **Motion** (blue blocks)
   - Drag "change x by 10" and connect it

   **Test it:**
   - Press the right arrow key
   - "The honu moves right!"

   **Explain:**
   - "X is the left-right direction"
   - "Positive numbers go right, negative go left"

3. **Add left movement** (5 min)
   - "Now let's make it go left"
   - Drag another "when key pressed" block
   - Change to "left arrow"
   - Add "change x by 10"
   - **Important:** Change 10 to **-10**
   - "Negative 10 makes it go left"

   **Test it:**
   - Press left and right arrows
   - "Now it goes both ways!"

4. **Add up and down** (7 min)
   - "Up and down use Y instead of X"
   - For UP:
     - "when up arrow key pressed"
     - "change y by 10" (positive = up)
   - For DOWN:
     - "when down arrow key pressed"
     - "change y by -10" (negative = down)

   **Test it:**
   - Press all four arrow keys
   - "Now you can move in all directions!"

5. **Students build their movement** (8 min)
   - "Now you try! Make your honu move with all four arrow keys"
   - Walk around and help
   - Common issues:
     - Forgetting the negative sign for left/down
     - Using X when they mean Y

---

### Part 5: Free Practice & Customization (15 minutes)

**Goal:** Reinforce learning and encourage creativity

**Steps:**

1. **Experiment with speed** (5 min)
   - "Try changing the numbers"
   - "What happens if you use 20 instead of 10?"
   - "What about 5?"
   - "What's your favorite speed?"

2. **Challenges** (10 min)
   - Challenge 1: Make the honu move faster (change 10 to a bigger number)
   - Challenge 2: Make diagonal movement (hint: use two change blocks)
   - Challenge 3: Add a rotation so honu faces the direction it's moving

   **For rotation (advanced):**
   - Add "point in direction 90" after right arrow (faces right)
   - Add "point in direction -90" after left arrow (faces left)
   - Add "point in direction 0" after up arrow (faces up)
   - Add "point in direction 180" after down arrow (faces down)

3. **Save project** (2 min)
   - "Don't forget to save! File → Save now"

---

### Part 6: Wrap-up (5 minutes)

**Goal:** Reinforce key concepts and preview next session

**Steps:**

1. **Quick share** (2 min)
   - "Show your neighbor your honu moving!"
   - "Did anyone figure out something cool?"

2. **Review** (2 min)
   - "What did we learn today?"
   - Key points:
     - X = left/right, Y = up/down
     - Negative numbers go left and down
     - "When key pressed" makes code run when you press that key

3. **Preview** (1 min)
   - "Next time, we'll add the ocean and things for honu to avoid!"
   - "A hui hou!"

---

## The Code So Far

After this session, students should have these four scripts:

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

---

## Assessment Checklist

- [ ] Student created or added a honu sprite
- [ ] Sprite is named "Honu"
- [ ] Right arrow moves honu right
- [ ] Left arrow moves honu left
- [ ] Up arrow moves honu up
- [ ] Down arrow moves honu down
- [ ] Project is saved

---

## Troubleshooting Guide

| Problem | Solution |
|---------|----------|
| Honu doesn't move | Check that blocks are connected; verify the key in the "when key pressed" block |
| Honu moves wrong direction | Check the sign (positive vs negative) and x vs y |
| Honu moves too fast/slow | Adjust the number in the "change by" blocks |
| Honu goes off screen | That's okay for now! We'll fix this in a later session |
| Drawing is hard | Encourage simple shapes; functionality matters more than art |

---

## Differentiation

**For students who finish early:**
- Add rotation so honu faces the direction of movement
- Make honu leave a trail using the Pen blocks
- Create multiple costumes for animation

**For students who need more support:**
- Provide step-by-step visual guide
- Pair with a peer buddy
- Start with just left/right movement

---

## Teacher Notes

- X/Y coordinates can be confusing. Use the whiteboard diagram frequently.
- Remind students: X is like a number line (left is negative, right is positive)
- Y is like an elevator (up is higher numbers, down is lower)
- It's okay if honu drawings are simple—function over form!
- If students use a library sprite, help them resize it if needed (shrink/grow buttons under the stage)

---

## Hawaiian Vocabulary Review

| Hawaiian | English |
|----------|---------|
| Honu | Sea turtle |
| Kai | Ocean/sea |
| Makai | Toward the ocean |
| Mauka | Toward the mountain |

---

## Next Session Preview

**Week 2, Session 1: Adding the Ocean World**
- Create an ocean backdrop
- Add obstacle sprites
- Introduction to game design
