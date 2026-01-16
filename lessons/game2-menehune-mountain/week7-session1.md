# Week 7, Session 1: Collecting Kukui Nuts

## Session Overview

| Item | Details |
|------|---------|
| **Game** | Menehune Mountain |
| **Week** | 7 of 12 (Week 3 of Game 2) |
| **Session** | 13 of 24 |
| **Duration** | 1 hour 30 minutes |
| **Goal** | Add collectible items with a scoring system |

---

## Learning Objectives

By the end of this session, students will be able to:
1. Create collectible item sprites
2. Use variables to track score
3. Display score on screen
4. Program items to disappear when collected
5. Understand the concept of cloning sprites

---

## Reasoning

Collectibles add purpose and reward to platformers. They give players short-term goals (get that nut!) and long-term motivation (get ALL the nuts!). The scoring system introduces displaying variables on screen and reinforces variable concepts from earlier sessions.

---

## Materials Needed

- [ ] Chromebooks for each student
- [ ] Projector/screen for demonstrations
- [ ] Image of kukui nut (optional)

---

## Session Timeline

| Time | Activity | Duration |
|------|----------|----------|
| 0:00 | Warm-up & Level Check | 10 min |
| 0:10 | About Kukui Nuts | 5 min |
| 0:15 | Creating the Kukui Sprite | 15 min |
| 0:30 | Setting Up the Score | 15 min |
| 0:45 | Collection Mechanics | 25 min |
| 1:10 | Placing Collectibles | 15 min |
| 1:25 | Wrap-up | 5 min |

---

## Detailed Lesson Plan

### Part 1: Warm-up & Level Check (10 minutes)

**Goal:** Verify levels are working

**Steps:**

1. **Open and test levels** (5 min)
   - "Aloha! Open Menehune Mountain"
   - "Climb your mountain—can you reach the top?"
   - Help anyone with platform issues

2. **Today's addition** (5 min)
   - "Our mountain needs treasures to collect!"
   - "We'll add kukui nuts scattered around"
   - "You'll earn POINTS for each one!"

---

### Part 2: About Kukui Nuts (5 minutes)

**Goal:** Cultural connection

**Steps:**

1. **What is kukui?** (5 min)
   - "Kukui is the official state tree of Hawai'i"
   - "The nuts were super useful to Hawaiians:"
     - Oil for lighting (like candles)
     - Medicine
     - Dye for tattoos
     - Lei making
   - "Kukui means 'light' or 'lamp' in Hawaiian"
   - "Our menehune is collecting these valuable nuts!"

---

### Part 3: Creating the Kukui Sprite (15 minutes)

**Goal:** Design the collectible item

**Steps:**

1. **Create kukui sprite** (10 min)
   - Click **Paint** to create new sprite
   - Name it "Kukui"

   **Drawing a kukui nut:**
   - Draw a small oval (about 20x25 pixels)
   - Color: Brown with a darker brown center
   - Optional: Add a slight shine (small white dot)
   - Keep it small—it's a collectable, not the main character!

   **Alternative:** Search sprite library for "nut" or "acorn"

2. **Position the kukui** (5 min)
   - Drag it to a platform or floating position
   - Place it where the player would want to go
   - "We'll add more kukui later"

---

### Part 4: Setting Up the Score (15 minutes)

**Goal:** Create and display a score variable

**Steps:**

1. **Create score variable** (5 min)
   - Go to **Variables**
   - Click **Make a Variable**
   - Name: "Score"
   - Make sure "For all sprites" is selected
   - Check the checkbox to display it on stage

2. **Initialize score** (5 min)
   - On the **Menehune** sprite:
   - At the start (under "when green flag clicked"):
   ```
   set [Score] to [0]
   ```
   - "Every new game starts at zero points"

3. **Test the display** (5 min)
   - Click green flag
   - You should see "Score: 0" on the stage
   - Drag the score display to where you want it (top corner)
   - "Players can now see their score!"

---

### Part 5: Collection Mechanics (25 minutes)

**Goal:** Make kukui collectible

**Steps:**

1. **The logic** (5 min)
   - "When should the menehune collect a kukui?"
   - "When they TOUCH it!"
   - "What should happen?"
     1. Add points to score
     2. Make kukui disappear
     3. Maybe play a sound

2. **Program the kukui** (10 min)
   - On the **Kukui** sprite, add:
   ```
   when green flag clicked
   show
   forever
       if <touching [Menehune]?> then
           change [Score] by (10)
           play sound [pop] until done
           hide
       end
   end
   ```

   - Add a sound (go to Sounds tab → choose "Pop" or similar)

3. **Test it** (5 min)
   - Click green flag
   - Walk/jump into the kukui
   - Score should increase by 10!
   - Kukui should disappear!

4. **Problem: Kukui only works once** (5 min)
   - Click green flag again
   - Where's the kukui? Gone!
   - We need to reset it
   - Update code:
   ```
   when green flag clicked
   show
   go to x: (___) y: (___)  // its starting position
   forever
       if <touching [Menehune]?> then
           change [Score] by (10)
           play sound [pop] until done
           hide
       end
   end
   ```

---

### Part 6: Placing Collectibles (15 minutes)

**Goal:** Add multiple kukui throughout the level

**Steps:**

1. **Duplicate kukui sprites** (5 min)
   - Right-click Kukui → Duplicate
   - Create 4-5 kukui total
   - Name them: Kukui1, Kukui2, etc.

2. **Position each kukui** (5 min)
   - Place kukui on platforms, floating in air, hard-to-reach spots
   - **Strategic placement:**
     - Some easy to get (encourage player)
     - Some require tricky jumps (reward skill)
     - Some along the main path
     - Some hidden or bonus spots

3. **Update each kukui's position code** (5 min)
   - For each kukui, update the "go to x: y:" to match its position
   - Test: Click green flag, all kukui should appear in their spots
   - Collect them all—score should reach 50 (5 kukui × 10 points)

---

### Part 7: Wrap-up (5 minutes)

**Steps:**

1. **Save projects** (1 min)

2. **Quick test** (2 min)
   - "Can you collect all the kukui?"
   - "What's your high score?"

3. **Preview** (2 min)
   - "Next session: MULTIPLE LEVELS!"
   - "When you reach the top, you go to level 2!"
   - "Harder platforms, more kukui!"
   - "A hui hou!"

---

## The Code

**On Menehune (addition to existing code):**
```
when green flag clicked
set [Score] to [0]
// ... rest of existing code
```

**On each Kukui sprite:**
```
when green flag clicked
show
go to x: (100) y: (50)  // unique position for each
forever
    if <touching [Menehune]?> then
        change [Score] by (10)
        play sound [pop] until done
        hide
    end
end
```

---

## Key Concepts Introduced

| Concept | Explanation |
|---------|-------------|
| Collectibles | Items that give points/rewards when touched |
| Score Display | Showing variable values on screen |
| Hide/Show | Making sprites appear and disappear |
| Reset | Returning items to original state on restart |

---

## Assessment Checklist

- [ ] Score variable created
- [ ] Score displays on screen
- [ ] Score starts at 0
- [ ] At least 4 kukui sprites placed
- [ ] Kukui disappears when collected
- [ ] Score increases when collected
- [ ] Sound plays on collection
- [ ] All kukui reset on green flag
- [ ] Project is saved

---

## Troubleshooting Guide

| Problem | Solution |
|---------|----------|
| Score doesn't show | Check the checkbox next to the variable |
| Score doesn't increase | Check that Score variable is "for all sprites" |
| Kukui doesn't disappear | Make sure "hide" is inside the if-then |
| Kukui doesn't come back | Add "show" and "go to x: y:" at green flag |
| Can collect same kukui multiple times | "hide" should prevent this; check code order |

---

## Differentiation

**For students who finish early:**
- Add bonus items worth more points (golden kukui = 50 points)
- Create animated kukui (spinning or glowing)
- Add a "collect all" victory message

**For students who need more support:**
- Start with just 2-3 kukui
- Copy code exactly from demonstration
- Focus on placement after code works

---

## Cloning Preview (Advanced Note)

For students who ask "Do I really need 5 separate sprites?":
- "There's a more advanced technique called CLONING"
- "One sprite can make copies of itself"
- "We'll learn this in Game 3"
- "For now, separate sprites work great!"

---

## Next Session Preview

**Week 7, Session 2: Multiple Levels**
- Create additional backdrops for new levels
- Program level transitions
- Reset positions for each level
- Increase difficulty in later levels
