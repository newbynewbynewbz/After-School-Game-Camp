# Week 8, Session 1: Obstacles & Enemies

## Session Overview

| Item | Details |
|------|---------|
| **Game** | Menehune Mountain |
| **Week** | 8 of 12 (Week 4 of Game 2) |
| **Session** | 15 of 24 |
| **Duration** | 1 hour 30 minutes |
| **Goal** | Add moving obstacles and a lives system |

---

## Learning Objectives

By the end of this session, students will be able to:
1. Create enemy/hazard sprites
2. Program simple movement patterns (back and forth)
3. Create a Lives variable
4. Program damage when touching hazards
5. Implement game over when lives reach zero

---

## Reasoning

Obstacles and enemies create tension and challenge. Without them, platformers are just "jumping simulators." This session teaches pattern-based movement (gliding back and forth), which is a common game mechanic. The lives system adds stakes—mistakes matter!

---

## Materials Needed

- [ ] Chromebooks for each student
- [ ] Projector/screen for demonstrations

---

## Session Timeline

| Time | Activity | Duration |
|------|----------|----------|
| 0:00 | Warm-up & Level Test | 10 min |
| 0:10 | Designing Hazards | 10 min |
| 0:20 | Creating Hazard Sprites | 15 min |
| 0:35 | Programming Movement Patterns | 20 min |
| 0:55 | Lives System | 20 min |
| 1:15 | Polish & Test | 10 min |
| 1:25 | Wrap-up | 5 min |

---

## Detailed Lesson Plan

### Part 1: Warm-up & Level Test (10 minutes)

**Goal:** Verify level system works

**Steps:**

1. **Open and test** (5 min)
   - "Aloha! Test your levels"
   - "Can you go from Level 1 to Level 2?"
   - Help anyone with transition issues

2. **Today's challenge** (5 min)
   - "Our game is good but... it's a bit easy"
   - "Today we add DANGER!"
   - "Moving hazards that hurt the menehune!"
   - "And a LIVES system—run out of lives, game over!"

---

### Part 2: Designing Hazards (10 minutes)

**Goal:** Plan what hazards to add

**Steps:**

1. **Brainstorm Hawaiian hazards** (5 min)
   - "What dangers might exist on a Hawaiian volcano?"
   - Ideas:
     - **Lava flows** - Moving pools of lava
     - **Wild pigs (pua'a)** - They roam the mountains!
     - **Falling rocks** - Volcanic eruptions
     - **Steam vents** - Periodic bursts
   - Pick 1-2 hazards to implement

2. **Movement patterns** (5 min)
   - "Hazards will MOVE to make them harder to avoid"
   - **Horizontal patrol:** Left and right between points
   - **Vertical patrol:** Up and down
   - **Stationary but deadly:** Doesn't move, just hurts

---

### Part 3: Creating Hazard Sprites (15 minutes)

**Goal:** Design hazard sprites

**Steps:**

1. **Create a wild pig sprite** (8 min)
   - Paint new sprite → Name it "Pig"
   - Draw a simple pig:
     - Oval body (brown/gray)
     - Four short legs
     - Snout and ears
     - Small tusks (optional)
   - Keep it small-medium sized

2. **Create a lava sprite (optional)** (5 min)
   - Paint new sprite → Name it "Lava"
   - Draw an orange/red blob
   - Can be a pool or a drip

3. **Position hazards** (2 min)
   - Place hazards on platforms or paths
   - Put them where the player will encounter them

---

### Part 4: Programming Movement Patterns (20 minutes)

**Goal:** Make hazards move

**Steps:**

1. **Horizontal patrol (Pig)** (10 min)
   - On the Pig sprite:
   ```
   when green flag clicked
   go to x: (0) y: (-50)  // Starting position
   forever
       glide (2) secs to x: (100) y: (-50)
       glide (2) secs to x: (-100) y: (-50)
   end
   ```

   - "The pig walks back and forth!"
   - Adjust x values to fit your level

2. **Make pig face movement direction** (5 min)
   - Update code:
   ```
   when green flag clicked
   set rotation style [left-right]
   go to x: (0) y: (-50)
   forever
       point in direction (90)  // Face right
       glide (2) secs to x: (100) y: (-50)
       point in direction (-90)  // Face left
       glide (2) secs to x: (-100) y: (-50)
   end
   ```

3. **Vertical patrol (Lava drops)** (5 min)
   - On Lava sprite:
   ```
   when green flag clicked
   go to x: (50) y: (150)
   forever
       glide (1) secs to x: (50) y: (-100)
       go to x: (50) y: (150)  // Reset to top
   end
   ```
   - "Lava drips from above!"

---

### Part 5: Lives System (20 minutes)

**Goal:** Track lives and handle damage

**Steps:**

1. **Create Lives variable** (3 min)
   - Variables → Make a Variable → "Lives"
   - Display it on stage (check the box)

2. **Initialize lives** (3 min)
   - On Menehune sprite, at green flag:
   ```
   set [Lives] to [3]
   ```

3. **Detect hazard collision** (8 min)
   - Add to Menehune's forever loop:
   ```
   // Hazard detection
   if <touching [Pig]?> then
       change [Lives] by (-1)
       play sound [ouch] until done
       go to x: (-200) y: (-100)  // Reset position
       wait (0.5) seconds  // Brief invincibility
   end
   ```

   - Repeat for other hazards:
   ```
   if <touching [Lava]?> then
       change [Lives] by (-1)
       go to x: (-200) y: (-100)
       wait (0.5) seconds
   end
   ```

4. **Game Over check** (6 min)
   - Add to Menehune's forever loop:
   ```
   if <(Lives) < [1]> then
       broadcast [Game Over]
       stop [all]
   end
   ```

   - Create Game Over message:
     - New sprite → Paint "GAME OVER" text
     - Name it "GameOver"
     - Code:
     ```
     when green flag clicked
     hide

     when I receive [Game Over]
     show
     go to x: (0) y: (0)
     ```

---

### Part 6: Polish & Test (10 minutes)

**Goal:** Balance and test the game

**Steps:**

1. **Playtesting** (5 min)
   - "Test your game!"
   - "Is it too hard? Too easy?"
   - "Can you beat it with 3 lives?"

2. **Balancing** (5 min)
   - **Too hard:**
     - Slow down hazard movement (longer glide time)
     - Give more lives (5 instead of 3)
     - Make hazards smaller
   - **Too easy:**
     - Speed up hazards
     - Add more hazards
     - Reduce lives

---

### Part 7: Wrap-up (5 minutes)

**Steps:**

1. **Save projects** (1 min)

2. **Quick shares** (2 min)
   - "Who has a challenging hazard?"
   - Quick demonstrations

3. **Preview** (2 min)
   - "Tomorrow: SHOWCASE DAY for Game 2!"
   - "Finish polishing your game"
   - "Add title screens and final touches"
   - "A hui hou!"

---

## The Code

**On Pig sprite:**
```
when green flag clicked
set rotation style [left-right]
go to x: (0) y: (-50)
forever
    point in direction (90)
    glide (2) secs to x: (100) y: (-50)
    point in direction (-90)
    glide (2) secs to x: (-100) y: (-50)
end
```

**On Menehune (additions to forever loop):**
```
// Lives initialization (at green flag)
set [Lives] to [3]

// In forever loop - Hazard detection
if <touching [Pig]?> then
    change [Lives] by (-1)
    play sound [ouch]
    go to x: (-200) y: (-100)
    wait (0.5) seconds
end

// Game Over check
if <(Lives) < [1]> then
    broadcast [Game Over]
    stop [all]
end
```

---

## Key Concepts Introduced

| Concept | Explanation |
|---------|-------------|
| Patrol Movement | Moving back and forth between two points |
| Glide Block | Smooth movement over time |
| Lives System | Limited attempts before game over |
| Invincibility Frame | Brief protection after taking damage |

---

## Assessment Checklist

- [ ] At least 1 hazard sprite created
- [ ] Hazard moves in a pattern
- [ ] Lives variable displays on screen
- [ ] Lives decrease when touching hazard
- [ ] Player resets position after damage
- [ ] Game Over triggers when lives = 0
- [ ] Game Over message appears
- [ ] Project is saved

---

## Troubleshooting Guide

| Problem | Solution |
|---------|----------|
| Hazard doesn't move | Check forever loop is running; verify glide coordinates |
| Takes damage multiple times | Add wait after taking damage for invincibility |
| Game Over triggers immediately | Check Lives initialization is at start |
| Pig doesn't face correct direction | Use "set rotation style left-right" |
| Lives go negative | Check condition: "if Lives < 1" not "if Lives = 0" |

---

## Differentiation

**For students who finish early:**
- Add multiple hazards with different patterns
- Create hazards that only appear in Level 2
- Add visual damage feedback (flash red)

**For students who need more support:**
- Use just one hazard
- Skip the lives system temporarily
- Provide exact coordinate values

---

## Next Session Preview

**Week 8, Session 2: Platformer Showcase!**
- Final polish (title screen, instructions)
- Peer playtesting
- Presentations and celebration!
- Preview of Game 3: Reef Protector
