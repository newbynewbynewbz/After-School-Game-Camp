# Week 7, Session 2: Multiple Levels

## Session Overview

| Item | Details |
|------|---------|
| **Game** | Menehune Mountain |
| **Week** | 7 of 12 (Week 3 of Game 2) |
| **Session** | 14 of 24 |
| **Duration** | 1 hour 30 minutes |
| **Goal** | Create multiple levels with increasing difficulty |

---

## Learning Objectives

By the end of this session, students will be able to:
1. Create multiple backdrops for different levels
2. Use a Level variable to track progress
3. Program level transitions
4. Design progressively harder levels
5. Reset sprite positions for each level

---

## Reasoning

Multiple levels extend gameplay and provide progression. Players feel accomplished moving from level to level, and it allows for gradually increasing challenge. This session reinforces backdrop management and introduces game state tracking with variables.

---

## Materials Needed

- [ ] Chromebooks for each student
- [ ] Projector/screen for demonstrations

---

## Session Timeline

| Time | Activity | Duration |
|------|----------|----------|
| 0:00 | Warm-up & Collection Check | 10 min |
| 0:10 | Planning Multiple Levels | 10 min |
| 0:20 | Creating Level 2 Backdrop | 20 min |
| 0:40 | Level Variable & Transitions | 25 min |
| 1:05 | Designing Level 2 | 15 min |
| 1:20 | Wrap-up | 10 min |

---

## Detailed Lesson Plan

### Part 1: Warm-up & Collection Check (10 minutes)

**Goal:** Verify kukui collection works

**Steps:**

1. **Open and test** (5 min)
   - "Aloha! Test your collectibles"
   - "Can you get all the kukui?"
   - "Does your score work?"

2. **Today's expansion** (5 min)
   - "Right now, you climb the mountain once"
   - "Today we add a SECOND LEVEL!"
   - "Reach the top of level 1 → Go to level 2!"

---

### Part 2: Planning Multiple Levels (10 minutes)

**Goal:** Understand level progression design

**Steps:**

1. **Level design philosophy** (5 min)
   - "Level 1 teaches the player how to play"
   - "Level 2 is harder—smaller platforms, bigger gaps"
   - "Each level should feel different but fair"

2. **Our level plan** (5 min)
   - **Level 1:** Current level—intro difficulty
   - **Level 2:** Harder—higher platforms, more kukui
   - **Level 3 (optional):** Even harder!

   - Draw progression on board:
   ```
   Level 1: [_] [_] [_]  (Easy gaps)
   Level 2: [_]   [_]   [_]  (Bigger gaps)
   Level 3: [_]     [_]     [_]  (Hardest)
   ```

---

### Part 3: Creating Level 2 Backdrop (20 minutes)

**Goal:** Design the second level's background

**Steps:**

1. **Open backdrop editor** (3 min)
   - Click on Stage
   - Click Backdrops tab
   - You should see your Level 1 backdrop

2. **Duplicate Level 1** (2 min)
   - Right-click Level 1 backdrop → Duplicate
   - Name the copy "Level2"
   - "We'll modify this for level 2"

3. **Edit Level 2 backdrop** (12 min)
   - Select the Level2 backdrop
   - Modify it to look different:
     - Change background color slightly (higher altitude = different sky?)
     - Move the built-in platform positions (draw new ones)
     - Add different environment details
     - Remove Level 1 platform drawings

   **Hawaiian volcano progression ideas:**
   - Level 1: Lower slopes with vegetation
   - Level 2: Higher up, more rocky, less plants
   - Level 3: Near the summit, steam/clouds

4. **Name your backdrops** (3 min)
   - Rename original to "Level1"
   - Keep duplicate as "Level2"
   - "Good naming helps us program transitions!"

---

### Part 4: Level Variable & Transitions (25 minutes)

**Goal:** Program switching between levels

**Steps:**

1. **Create Level variable** (3 min)
   - Variables → Make a Variable
   - Name: "Level"
   - Check the box to display it (optional)

2. **Initialize level** (5 min)
   - On Menehune sprite, at green flag:
   ```
   when green flag clicked
   set [Level] to [1]
   set [Score] to [0]
   switch backdrop to [Level1]
   go to x: (-200) y: (-100)
   // ... rest of code
   ```

3. **Create a goal zone for Level 1** (8 min)
   - Option A: Use a color (like the beach in Game 1)
     - Add a special "goal" color at the top of Level 1
   - Option B: Create a Goal sprite
     - Small flag or star at the top
     - Detect touching the goal

   **Using a Goal sprite:**
   - Create new sprite → Paint a flag/star
   - Name it "Goal"
   - Position at the top of Level 1
   - Add code to Goal:
   ```
   when green flag clicked
   show
   forever
       if <touching [Menehune]?> then
           broadcast [Next Level]
       end
   end
   ```

4. **Handle level transition** (9 min)
   - On Menehune sprite, add:
   ```
   when I receive [Next Level]
   change [Level] by (1)
   if <(Level) = [2]> then
       switch backdrop to [Level2]
       go to x: (-200) y: (-100)
   end
   if <(Level) = [3]> then
       broadcast [You Win!]
   end
   ```

   - On Goal sprite, update position for each level:
   ```
   when I receive [Next Level]
   if <(Level) = [2]> then
       go to x: (___) y: (___)  // Level 2 goal position
   end
   ```

---

### Part 5: Designing Level 2 (15 minutes)

**Goal:** Create and test Level 2

**Steps:**

1. **Add Level 2 platforms** (8 min)
   - You may need to:
     - Create new platform sprites for Level 2
     - OR position existing platforms differently

   **Approach: Position platforms per level**
   - On Platform sprites:
   ```
   when green flag clicked
   go to x: (___) y: (___)  // Level 1 position

   when I receive [Next Level]
   if <(Level) = [2]> then
       go to x: (___) y: (___)  // Level 2 position
   end
   ```

2. **Add kukui to Level 2** (4 min)
   - Similarly, update kukui positions:
   ```
   when I receive [Next Level]
   if <(Level) = [2]> then
       show  // Reset visibility
       go to x: (___) y: (___)  // New position
   end
   ```

3. **Test the transition** (3 min)
   - Play through Level 1
   - Reach the goal
   - Verify Level 2 loads correctly
   - Check all sprites are in correct positions

---

### Part 6: Wrap-up (10 minutes)

**Steps:**

1. **Save projects** (2 min)

2. **Level 2 testing** (5 min)
   - "Can you beat Level 1 and start Level 2?"
   - "Is Level 2 harder than Level 1?"
   - Quick shares if time permits

3. **Preview** (3 min)
   - "Next session: HAZARDS!"
   - "We'll add dangerous things to avoid"
   - "Like lava flows and wild pigs!"
   - "Make the mountain more exciting!"
   - "A hui hou!"

---

## The Code

**On Menehune (additions):**
```
when green flag clicked
set [Level] to [1]
set [Score] to [0]
switch backdrop to [Level1]
// ... rest of existing code

when I receive [Next Level]
change [Level] by (1)
if <(Level) = [2]> then
    switch backdrop to [Level2]
    go to x: (-200) y: (-100)
end
if <(Level) > [2]> then
    broadcast [You Win!]
    stop [all]
end
```

**On Goal sprite:**
```
when green flag clicked
go to x: (200) y: (150)  // Level 1 goal
show
forever
    if <touching [Menehune]?> then
        broadcast [Next Level]
        wait (0.5) seconds
    end
end

when I receive [Next Level]
if <(Level) = [2]> then
    go to x: (___) y: (___)  // Level 2 goal
end
```

**On each Platform/Kukui (example):**
```
when I receive [Next Level]
if <(Level) = [2]> then
    go to x: (___) y: (___)  // New position
    show  // For kukui - make visible again
end
```

---

## Key Concepts Introduced

| Concept | Explanation |
|---------|-------------|
| Level Variable | Tracks which level the player is on |
| Backdrop Switching | Changing the background for different levels |
| Level Transitions | Moving from one level to the next |
| Position Updates | Moving sprites to new positions per level |

---

## Assessment Checklist

- [ ] Level 2 backdrop created
- [ ] Level variable tracks current level
- [ ] Goal triggers level transition
- [ ] Backdrop switches at level change
- [ ] Player resets to start position
- [ ] Platforms/kukui reposition for Level 2
- [ ] Level 2 is noticeably different from Level 1
- [ ] Project is saved

---

## Troubleshooting Guide

| Problem | Solution |
|---------|----------|
| Level doesn't change | Check Goal sprite's "touching" detection |
| Wrong backdrop shows | Verify backdrop names match exactly in code |
| Sprites in wrong positions | Check "when I receive Next Level" position code |
| Level changes multiple times | Add "wait" after broadcast to prevent repeat |
| Kukui missing in Level 2 | Make sure kukui show and reposition on level change |

---

## Differentiation

**For students who finish early:**
- Add a Level 3
- Create unique visual theme for each level
- Add level transition animation

**For students who need more support:**
- Focus on just 2 levels
- Use simpler position changes
- Help with coordinate values

---

## Next Session Preview

**Week 8, Session 1: Obstacles & Enemies**
- Add moving hazards (lava, enemies)
- Program enemy movement patterns
- Create a lives system
- Make the game more challenging!
