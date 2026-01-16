# Week 8, Session 2: Platformer Showcase!

## Session Overview

| Item | Details |
|------|---------|
| **Game** | Menehune Mountain |
| **Week** | 8 of 12 (Week 4 of Game 2) |
| **Session** | 16 of 24 |
| **Duration** | 1 hour 30 minutes |
| **Goal** | Polish, present, and celebrate Game 2 completion |

---

## Learning Objectives

By the end of this session, students will be able to:
1. Add final polish elements (title screen, instructions)
2. Present their game confidently
3. Give constructive feedback to peers
4. Reflect on their learning progress
5. Compare their Game 2 skills to Game 1

---

## Reasoning

Celebration and reflection are essential for learning. Students have spent 4 weeks building a significantly more complex game than their first. Recognizing this growth builds confidence and motivation for Game 3. Presenting their work reinforces learning and builds communication skills.

---

## Materials Needed

- [ ] Chromebooks for each student
- [ ] Projector/screen for presentations
- [ ] Certificates of completion (optional)
- [ ] Snacks for celebration (if allowed)
- [ ] Reflection worksheets (optional)

---

## Session Timeline

| Time | Activity | Duration |
|------|----------|----------|
| 0:00 | Final Polish Time | 20 min |
| 0:20 | Showcase Preparation | 10 min |
| 0:30 | Game Presentations | 35 min |
| 1:05 | Arcade Free Play | 10 min |
| 1:15 | Reflection & Celebration | 10 min |
| 1:25 | Preview Game 3 | 5 min |

---

## Detailed Lesson Plan

### Part 1: Final Polish Time (20 minutes)

**Goal:** Add finishing touches to games

**Steps:**

1. **Open projects** (2 min)
   - "Aloha! Last chance to polish your platformer!"
   - "Open Menehune Mountain"

2. **Polish checklist** (3 min)
   - Share the checklist on board:
   ```
   FINAL POLISH CHECKLIST:
   □ Title screen with game name
   □ Instructions (how to play)
   □ Press SPACE to start
   □ Lives display
   □ Score display
   □ Game Over message
   □ At least 2 levels
   □ All sounds working
   ```

3. **Work time** (15 min)
   - Students add any missing elements
   - Walk around and help with quick fixes
   - Focus on:
     - Title screen (if missing)
     - Instructions sprite
     - Final testing

   **Quick title screen code:**
   ```
   // On Stage
   when green flag clicked
   switch backdrop to [Title]

   when [space] key pressed
   if <(backdrop [name]) = [Title]> then
       switch backdrop to [Level1]
       broadcast [Start Game]
   end
   ```

---

### Part 2: Showcase Preparation (10 minutes)

**Goal:** Prepare students for presenting

**Steps:**

1. **Presentation format** (5 min)
   - "You'll have 2-3 minutes to present"
   - "Share these things:"
     1. Game name
     2. How to play (controls)
     3. What makes it special/unique
     4. Demonstrate by playing briefly
     5. One thing you're proud of
     6. One challenge you overcame

2. **Practice with partner** (5 min)
   - "Practice your presentation with your neighbor"
   - "Time each other—2 minutes max!"

---

### Part 3: Game Presentations (35 minutes)

**Goal:** Every student presents their game

**Steps:**

1. **Set expectations** (2 min)
   - "Be a respectful audience"
   - "Clap after each presentation"
   - "Think of something positive to say"

2. **Presentations** (30 min)
   - Each student presents (2-3 minutes)
   - Use projector if available, or gather around student's screen

   **Teacher facilitation:**
   - Keep time gently
   - Ask one follow-up question per presenter
   - Highlight unique features
   - Lead applause

3. **Group applause** (3 min)
   - "Everyone give yourselves a huge round of applause!"
   - "You made a PLATFORMER! That's serious game development!"

---

### Part 4: Arcade Free Play (10 minutes)

**Goal:** Play each other's games

**Steps:**

1. **Arcade style** (8 min)
   - Students can walk around and try different games
   - "Try at least 2 games you haven't played"
   - "Tell the creator what you liked!"

2. **Return to seats** (2 min)
   - "Back to your own Chromebook"
   - "Save your game one more time"

---

### Part 5: Reflection & Celebration (10 minutes)

**Goal:** Reflect on growth and celebrate

**Steps:**

1. **Compare to Game 1** (4 min)
   - "Think about Honu's Journey..."
   - "What did you learn between Game 1 and Game 2?"
   - Discussion points:
     - Gravity and physics
     - Variables (score, lives, level)
     - Multiple levels
     - More complex movement
     - Enemy AI patterns

2. **Skills recognition** (3 min)
   - "You now know how to make a platformer!"
   - "Real games like Mario use the same concepts"
   - "You learned: gravity, jumping, platforms, collectibles, lives, levels"
   - That's REAL game development!

3. **Certificates (if prepared)** (3 min)
   - Hand out completion certificates
   - Take photos (with permission)

---

### Part 6: Preview Game 3 (5 minutes)

**Goal:** Build excitement for the final game

**Steps:**

1. **Introduce Reef Protector** (3 min)
   - "Our final game is called REEF PROTECTOR"
   - "You'll be a manta ray defending a coral reef"
   - "It's a defender/shooter game!"
   - "You'll protect the reef from invasive species"

2. **What's new in Game 3?** (2 min)
   - "You'll learn:"
     - Shooting projectiles
     - Enemy waves and spawning
     - Power-ups
     - Health bars
     - Cloning (making copies of sprites)
   - "It's the most advanced game yet!"
   - "See you next week! A hui hou!"

---

## Certificate Template

```
╔═══════════════════════════════════════════════════════════╗
║                                                           ║
║               GAME CAMP ACHIEVEMENT                       ║
║                                                           ║
║      This certifies that                                  ║
║                                                           ║
║          ____________________________                     ║
║                                                           ║
║      has successfully completed                           ║
║                                                           ║
║           MENEHUNE MOUNTAIN                               ║
║                                                           ║
║      A complete platformer game built with Scratch        ║
║                                                           ║
║      Advanced skills demonstrated:                        ║
║      • Gravity and physics simulation                     ║
║      • Jump mechanics                                     ║
║      • Variable tracking (score, lives, level)            ║
║      • Multiple levels with progression                   ║
║      • Enemy AI and patrol patterns                       ║
║      • Lives and game over systems                        ║
║                                                           ║
║      Date: ___________    Instructor: ___________         ║
║                                                           ║
╚═══════════════════════════════════════════════════════════╝
```

---

## Reflection Questions (Optional Worksheet)

**My Platformer: Menehune Mountain**

1. How many levels does your game have? ____

2. What was harder: Game 1 (Honu) or Game 2 (Menehune)? Why?
   _________________________________

3. What new skill are you most proud of learning?
   _________________________________

4. What was the most frustrating bug you had to fix?
   _________________________________

5. If you had one more week, what would you add?
   _________________________________

6. Rate your game from 1-10: ____

---

## Game 2 Skills Summary

| Skill | Learned In |
|-------|-----------|
| Platformer genre understanding | Week 5, Session 1 |
| Character animation | Week 5, Session 1 |
| Gravity simulation | Week 5, Session 2 |
| Variables (yVelocity) | Week 5, Session 2 |
| Jump mechanics | Week 6, Session 1 |
| Ground detection | Week 6, Session 1 |
| Platform creation | Week 6, Session 2 |
| Level design principles | Week 6, Session 2 |
| Collectibles | Week 7, Session 1 |
| Score system | Week 7, Session 1 |
| Multiple levels/backdrops | Week 7, Session 2 |
| Level transitions | Week 7, Session 2 |
| Enemy movement patterns | Week 8, Session 1 |
| Lives system | Week 8, Session 1 |
| Game over condition | Week 8, Session 1 |

---

## Growth from Game 1 to Game 2

**Game 1: Honu's Journey (Maze)**
- Basic movement
- Simple collision
- One level
- Win/lose states

**Game 2: Menehune Mountain (Platformer)**
- Physics-based movement (gravity, jumping)
- Multiple variables (score, lives, level, velocity)
- Multiple levels
- Enemy AI
- Complex game states

**Complexity increase: Significant!**

---

## Teacher Notes

- Celebrate every student's achievement
- Some games will be more polished than others—that's okay
- Focus on growth and effort, not perfection
- Take photos for future program promotion (with permission)
- If time is tight, skip arcade and extend presentations
- Game 3 preview should build excitement—show a quick example if possible

---

## Assessment Summary for Game 2

**Completion Checklist:**

| Feature | Present? |
|---------|----------|
| Menehune with animation | □ |
| Gravity (falls down) | □ |
| Jump mechanics | □ |
| Platform collision | □ |
| Score system | □ |
| Collectibles (kukui) | □ |
| At least 2 levels | □ |
| Level transitions | □ |
| At least 1 hazard | □ |
| Lives system | □ |
| Title screen | □ |

---

## Congratulations!

Game 2 is complete!

Students have now made TWO different genre games:
1. **Maze Game** (Honu's Journey)
2. **Platformer** (Menehune Mountain)

Next up: **Defender/Shooter** (Reef Protector)

Only 4 weeks left! Let's finish strong!
