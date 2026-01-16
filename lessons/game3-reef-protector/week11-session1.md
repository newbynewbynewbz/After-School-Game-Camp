# Week 11, Session 1: Reef Health System

## Session Overview

| Item | Details |
|------|---------|
| **Game** | Reef Protector |
| **Week** | 11 of 12 (Week 3 of Game 3) |
| **Session** | 21 of 24 |
| **Duration** | 1 hour 30 minutes |
| **Goal** | Create a health system for the reef with game over condition |

---

## Learning Objectives

By the end of this session, students will be able to:
1. Create a health/damage system
2. Program enemies to damage on contact
3. Display health visually (health bar or number)
4. Create game over condition
5. Add urgency to gameplay

---

## Reasoning

Stakes make games meaningful. Without consequences for missing enemies, there's no tension. The reef health system creates urgency—players MUST defeat enemies, not just can. This completes the core gameplay loop: shoot enemies to protect the reef.

---

## Materials Needed

- [ ] Chromebooks for each student
- [ ] Projector/screen for demonstrations

---

## Session Timeline

| Time | Activity | Duration |
|------|----------|----------|
| 0:00 | Warm-up & Combat Check | 10 min |
| 0:10 | Health System Design | 10 min |
| 0:20 | Creating Reef Health | 20 min |
| 0:40 | Enemies Deal Damage | 20 min |
| 1:00 | Game Over Condition | 15 min |
| 1:15 | Testing & Balance | 10 min |
| 1:25 | Wrap-up | 5 min |

---

## Detailed Lesson Plan

### Part 1: Warm-up & Combat Check (10 minutes)

**Goal:** Verify combat works

**Steps:**

1. **Open and test** (5 min)
   - "Aloha! Test your combat"
   - "Defeat enemies. Does score increase?"

2. **Identify what's missing** (5 min)
   - "What happens when an enemy reaches the bottom?"
   - Currently: They just disappear
   - "There's no punishment for missing!"
   - "Today we add CONSEQUENCES"

---

### Part 2: Health System Design (10 minutes)

**Goal:** Plan the reef health system

**Steps:**

1. **What we're protecting** (5 min)
   - "The reef at the bottom is what we're protecting"
   - "Every time an enemy reaches it, the reef gets DAMAGED"
   - "If the reef takes too much damage... GAME OVER"

2. **Health system design** (5 min)
   - Start with 100 health (or 10 for simplicity)
   - Each enemy that reaches bottom: -10 damage
   - Health reaches 0: Game Over
   - Display health on screen

---

### Part 3: Creating Reef Health (20 minutes)

**Goal:** Create and display health variable

**Steps:**

1. **Create ReefHealth variable** (3 min)
   - Variables → Make a Variable → "ReefHealth"
   - Check box to display
   - Position in corner

2. **Initialize health** (5 min)
   - On Manta sprite:
   ```
   when green flag clicked
   set [Score] to [0]
   set [ReefHealth] to [100]
   // ... rest of code
   ```

3. **Create visual health bar (optional but cool)** (12 min)
   - Create new sprite → Paint
   - Name it "HealthBar"
   - Draw a long rectangle (green/blue)
   - This will shrink as health decreases

   **Health bar code:**
   ```
   when green flag clicked
   go to x: (-100) y: (160)
   set size to (100)%
   forever
       set size to (ReefHealth)%
   end
   ```

   - Or keep it simple with just the number display

---

### Part 4: Enemies Deal Damage (20 minutes)

**Goal:** Make enemies damage the reef

**Steps:**

1. **Update enemy code** (10 min)
   - On Starfish sprite, update clone behavior:
   ```
   when I start as a clone
   show
   go to x: (pick random (-200) to (200)) y: (180)
   repeat until <<(y position) < (-170)> or <touching [Bubble]?>>
       change y by (-3)
       wait (0.05) seconds
   end

   if <touching [Bubble]?> then
       // Defeated - good!
       change [Score] by (10)
       play sound [pop]
       repeat (3)
           change [ghost] effect by (30)
           change size by (-10)
       end
   else
       // Reached reef - bad!
       change [ReefHealth] by (-10)
       play sound [buzz]
   end
   delete this clone
   ```

   **Explain:**
   - If we stopped because of bullet: score points
   - If we stopped because reached bottom: damage reef
   - Different sounds for each outcome

2. **Add damage sound** (3 min)
   - On Starfish sprite
   - Add a negative sound: "Buzz", "Oops", or "Wub"
   - Plays when enemy reaches reef

3. **Test damage** (7 min)
   - Click green flag
   - Let an enemy reach the bottom intentionally
   - Health should decrease by 10!
   - "Missing enemies hurts the reef!"

---

### Part 5: Game Over Condition (15 minutes)

**Goal:** End game when health depletes

**Steps:**

1. **Check for game over** (7 min)
   - We need to constantly check if health <= 0
   - On **Manta** sprite, add to forever loop:
   ```
   if <(ReefHealth) < (1)> then
       broadcast [Game Over]
       stop [all]
   end
   ```

2. **Create Game Over message** (5 min)
   - Create new sprite → Paint
   - Write "GAME OVER" in big red letters
   - Name it "GameOverMessage"
   - Code:
   ```
   when green flag clicked
   hide

   when I receive [Game Over]
   go to x: (0) y: (0)
   show
   ```

3. **Test game over** (3 min)
   - Play and let multiple enemies through
   - When health hits 0, game should end
   - "GAME OVER" should appear

---

### Part 6: Testing & Balance (10 minutes)

**Goal:** Balance the difficulty

**Steps:**

1. **Play testing** (5 min)
   - "Play your game for 2 minutes"
   - "Is it too hard? Too easy?"

2. **Balance adjustments** (5 min)
   - **Too hard:**
     - More starting health (150)
     - Less damage per enemy (-5)
     - Slower enemy spawn (3 seconds)
   - **Too easy:**
     - Less starting health (50)
     - More damage per enemy (-20)
     - Faster enemies

---

### Part 7: Wrap-up (5 minutes)

**Steps:**

1. **Save projects** (1 min)

2. **Challenge** (2 min)
   - "How long can you survive?"
   - Quick play session

3. **Preview** (2 min)
   - "Our game is almost complete!"
   - "Next session: POWER-UPS!"
   - "Special items that help you survive longer!"
   - "A hui hou!"

---

## The Code

**On Manta sprite (additions):**
```
when green flag clicked
set [Score] to [0]
set [ReefHealth] to [100]
// ... in forever loop:
if <(ReefHealth) < (1)> then
    broadcast [Game Over]
    stop [all]
end
```

**On Starfish sprite (updated):**
```
when I start as a clone
show
go to x: (pick random (-200) to (200)) y: (180)
repeat until <<(y position) < (-170)> or <touching [Bubble]?>>
    change y by (-3)
    wait (0.05) seconds
end
if <touching [Bubble]?> then
    change [Score] by (10)
    play sound [pop]
else
    change [ReefHealth] by (-10)
    play sound [buzz]
end
delete this clone
```

**On GameOverMessage sprite:**
```
when green flag clicked
hide

when I receive [Game Over]
show
go to x: (0) y: (0)
```

---

## Key Concepts Introduced

| Concept | Explanation |
|---------|-------------|
| Health System | Tracking damage to what you're protecting |
| Damage Mechanic | Consequences for failing to stop enemies |
| Game Over | End condition when health depletes |
| Game Balance | Adjusting numbers to make game fair and fun |

---

## Assessment Checklist

- [ ] ReefHealth variable created
- [ ] Health displays on screen
- [ ] Enemies reaching bottom decrease health
- [ ] Different sound for damage vs defeat
- [ ] Game Over triggers at health <= 0
- [ ] Game Over message appears
- [ ] All scripts stop on game over
- [ ] Project is saved

---

## Troubleshooting Guide

| Problem | Solution |
|---------|----------|
| Health doesn't decrease | Check else block in enemy clone code |
| Game Over too quick | Increase starting health or decrease damage |
| Game Over never happens | Check "if ReefHealth < 1" condition |
| Game continues after Game Over | Make sure "stop all" is after broadcast |

---

## Next Session Preview

**Week 11, Session 2: Power-ups!**
- Create power-up sprites
- Random power-up spawning
- Temporary effects (rapid fire, shield)
- Power-up collection mechanics
