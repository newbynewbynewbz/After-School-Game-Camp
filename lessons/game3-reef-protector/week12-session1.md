# Week 12, Session 1: Final Polish

## Session Overview

| Item | Details |
|------|---------|
| **Game** | Reef Protector |
| **Week** | 12 of 12 (Week 4 of Game 3) |
| **Session** | 23 of 24 |
| **Duration** | 1 hour 30 minutes |
| **Goal** | Add title screen, instructions, and final polish |

---

## Learning Objectives

By the end of this session, students will be able to:
1. Create a polished title screen
2. Add clear game instructions
3. Test and debug their complete game
4. Identify and fix common issues
5. Prepare for the final showcase

---

## Reasoning

Polish is what separates a prototype from a finished game. A good title screen makes a strong first impression, and clear instructions ensure players understand how to play. This session focuses on the details that make games feel complete and professional.

Tomorrow is the FINAL SHOWCASE—the culmination of 12 weeks of learning!

---

## Materials Needed

- [ ] Chromebooks for each student
- [ ] Projector/screen for demonstrations
- [ ] Testing checklist (printed or displayed)

---

## Session Timeline

| Time | Activity | Duration |
|------|----------|----------|
| 0:00 | Warm-up & Feature Check | 10 min |
| 0:10 | Title Screen Creation | 25 min |
| 0:35 | Instructions & How to Play | 15 min |
| 0:50 | Final Testing & Debugging | 25 min |
| 1:15 | Showcase Preparation | 10 min |
| 1:25 | Wrap-up | 5 min |

---

## Detailed Lesson Plan

### Part 1: Warm-up & Feature Check (10 minutes)

**Goal:** Verify all game features work

**Steps:**

1. **Open and test** (5 min)
   - "Aloha! This is our second-to-last session!"
   - "Open Reef Protector and test everything"
   - Shooting, enemies, scoring, health, power-ups

2. **Feature checklist** (5 min)
   - Display on board:
   ```
   REEF PROTECTOR FEATURES:
   □ Manta moves with arrow keys
   □ Space shoots bubbles
   □ Enemies spawn and move down
   □ Bubbles destroy enemies
   □ Score increases on enemy defeat
   □ Health decreases when enemies reach reef
   □ Game Over when health = 0
   □ Power-ups spawn and work
   ```

---

### Part 2: Title Screen Creation (25 minutes)

**Goal:** Create an impressive title screen

**Steps:**

1. **Create title backdrop** (10 min)
   - Click Stage → Backdrops → Paint
   - Name it "Title"

   **Design the title screen:**
   - Background: Ocean blue with gradient
   - Title text: "REEF PROTECTOR" (large, bold)
   - Subtitle: "Defend the Coral Reef!"
   - Instructions preview: "Press SPACE to Start"
   - Decorations: Coral, fish, manta ray silhouette

2. **Program title screen** (10 min)
   - On Stage:
   ```
   when green flag clicked
   switch backdrop to [Title]

   when [space] key pressed
   if <(backdrop [name]) = [Title]> then
       switch backdrop to [Reef]
       broadcast [Start Game]
   end
   ```

3. **Hide game elements at start** (5 min)
   - Update Manta, Bubble, enemies, power-ups:
   ```
   when green flag clicked
   hide
   // ... existing setup code

   when I receive [Start Game]
   show
   // ... start game code
   ```

   - Reorganize code so game only starts on broadcast

---

### Part 3: Instructions & How to Play (15 minutes)

**Goal:** Add clear instructions

**Steps:**

1. **Create Instructions sprite** (10 min)
   - Paint new sprite
   - Name it "Instructions"
   - Use text tool to write:
   ```
   HOW TO PLAY:

   ARROW KEYS - Move
   SPACE - Shoot

   Destroy enemies before they
   reach the reef!

   Collect power-ups to help!
   ```
   - Make text clear and readable

2. **Program instructions** (5 min)
   ```
   when green flag clicked
   go to x: (0) y: (-50)
   show

   when I receive [Start Game]
   hide
   ```

---

### Part 4: Final Testing & Debugging (25 minutes)

**Goal:** Find and fix all bugs

**Steps:**

1. **Full playthrough testing** (10 min)
   - "Play through your entire game"
   - Start from title screen
   - Play until game over
   - Note any issues

2. **Common bugs to check** (10 min)

   **Bug checklist:**
   - [ ] Title screen shows first
   - [ ] Space starts the game (not immediately)
   - [ ] All sprites hidden during title
   - [ ] Enemies don't spawn until game starts
   - [ ] Score resets on new game
   - [ ] Health resets on new game
   - [ ] Game Over message shows
   - [ ] Can restart after game over

   **Common fixes:**
   - Enemies spawn during title: Add "wait until Start Game" or check backdrop
   - Score doesn't reset: Add "set Score to 0" on Start Game
   - Can't restart: Add code to reset on green flag

3. **Peer testing** (5 min)
   - "Trade with a neighbor"
   - "Test each other's games"
   - "Report any bugs you find"

---

### Part 5: Showcase Preparation (10 minutes)

**Goal:** Prepare for tomorrow's showcase

**Steps:**

1. **Presentation practice** (5 min)
   - "Tomorrow you present ALL THREE games!"
   - "For Reef Protector, be ready to share:"
     - Game name and theme
     - How to play
     - Your favorite feature
     - One challenge you overcame

2. **Final save** (2 min)
   - "Save your project!"
   - "Double-check it saved"

3. **Portfolio check** (3 min)
   - "Make sure you can access all three games:"
     - Honu's Journey Home
     - Menehune Mountain
     - Reef Protector
   - "All three should be in 'My Stuff'"

---

### Part 6: Wrap-up (5 minutes)

**Steps:**

1. **Excitement building** (3 min)
   - "Tomorrow is the FINAL SHOWCASE!"
   - "You've made THREE complete games!"
   - "You've learned real game development!"
   - "Be proud of what you've accomplished!"

2. **Preview tomorrow** (2 min)
   - "We'll present all three games"
   - "Play each other's games"
   - "Celebrate with certificates!"
   - "It's going to be amazing!"
   - "Get some rest and we'll see you tomorrow!"
   - "A hui hou!"

---

## Final Code Structure

**On Stage:**
```
when green flag clicked
switch backdrop to [Title]

when [space] key pressed
if <(backdrop [name]) = [Title]> then
    switch backdrop to [Reef]
    broadcast [Start Game]
end
```

**On Manta (reorganized):**
```
when green flag clicked
hide
go to x: (0) y: (-120)
set [Score] to [0]
set [ReefHealth] to [100]
set [RapidFireActive] to [0]

when I receive [Start Game]
show
forever
    // All game logic here
end
```

**On Enemy sprites:**
```
when green flag clicked
hide

when I receive [Start Game]
forever
    wait (2) seconds
    create clone of [myself]
end
```

---

## Testing Checklist

### Title Screen
- [ ] Shows when green flag clicked
- [ ] Game name visible
- [ ] Instructions visible
- [ ] Press SPACE starts game

### Gameplay
- [ ] Manta appears after space
- [ ] Movement works (all 4 directions)
- [ ] Shooting works
- [ ] Enemies spawn after game starts
- [ ] Enemies move toward reef
- [ ] Bubbles destroy enemies
- [ ] Score increases on enemy defeat
- [ ] Health decreases when enemy reaches reef
- [ ] Power-ups spawn and work

### Game Over
- [ ] Game Over triggers at health = 0
- [ ] Game Over message appears
- [ ] Game stops

### Reset
- [ ] Green flag returns to title
- [ ] Score resets to 0
- [ ] Health resets to 100

---

## Assessment Checklist

- [ ] Title screen backdrop created
- [ ] Game name on title screen
- [ ] Instructions visible
- [ ] Space bar starts game
- [ ] Game elements hidden until start
- [ ] Full playthrough works without errors
- [ ] All three games accessible
- [ ] Project is saved

---

## Troubleshooting Guide

| Problem | Solution |
|---------|----------|
| Game starts immediately | Check backdrop condition in space key handler |
| Sprites show during title | Add "hide" at green flag, "show" at Start Game |
| Enemies spawn during title | Move spawn loop to "when I receive Start Game" |
| Can't restart | Make sure green flag resets backdrop and variables |

---

## Tomorrow's Schedule Preview

**Week 12, Session 2: Final Showcase & Celebration**
- Present all three games
- Play each other's complete portfolios
- Certificates and celebration
- Reflection on 12 weeks of learning
- What's next in game development?
