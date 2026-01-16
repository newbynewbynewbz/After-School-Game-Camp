# Week 4, Session 1: Game Polish & Testing

## Session Overview

| Item | Details |
|------|---------|
| **Game** | Honu's Journey Home |
| **Week** | 4 of 4 |
| **Session** | 7 of 8 |
| **Duration** | 1 hour 30 minutes |
| **Goal** | Add start screen, instructions, and prepare for showcase |

---

## Learning Objectives

By the end of this session, students will be able to:
1. Create a title screen for their game
2. Add game instructions
3. Use backdrops to manage game states
4. Test and debug their complete game
5. Give and receive constructive feedback

---

## Reasoning

A polished game has a beginning, middle, and end. The title screen creates a professional first impression and lets players understand the game before playing. This session also emphasizes **testing and debugging**—skills essential to all software development.

Tomorrow is showcase day, so today we make sure everything works perfectly!

---

## Materials Needed

- [ ] Chromebooks for each student
- [ ] Projector/screen for demonstrations
- [ ] Game Testing Checklist (printed or on board)
- [ ] Peer feedback forms (optional)

---

## Session Timeline

| Time | Activity | Duration |
|------|----------|----------|
| 0:00 | Warm-up & Overview | 10 min |
| 0:10 | Creating the Title Screen | 25 min |
| 0:35 | Adding Instructions | 15 min |
| 0:50 | Game State Management | 15 min |
| 1:05 | Testing & Debugging | 15 min |
| 1:20 | Peer Playtesting | 10 min |

---

## Detailed Lesson Plan

### Part 1: Warm-up & Overview (10 minutes)

**Goal:** Set expectations for polish day

**Steps:**

1. **Open projects** (3 min)
   - "Aloha! Open your Honu's Journey game"
   - "This is almost our last day working on this game!"

2. **What makes a game feel complete?** (5 min)
   - "When you start a video game, what do you usually see first?"
   - Answers: Title screen, logo, "Press Start", menu
   - "Right now, our game just... starts. No introduction!"
   - "Today we add that professional touch"

3. **Today's plan** (2 min)
   - Create a title screen
   - Add instructions so players know what to do
   - Test EVERYTHING
   - Tomorrow: SHOWCASE!

---

### Part 2: Creating the Title Screen (25 minutes)

**Goal:** Add a title backdrop that appears before the game

**Steps:**

1. **Create a new backdrop** (10 min)
   - Click on **Stage**
   - Click **Backdrops** tab
   - Click **Paint** to create a new backdrop

   **Design the title screen:**
   - Fill with a nice color (ocean blue?)
   - Use **Text** tool to write:
     - Game title: "HONU'S JOURNEY HOME"
     - Subtitle: "Help the sea turtle reach the beach!"
     - Instructions: "Press SPACE to start"
   - Add decorations: waves, honu drawing, etc.

   - Name the backdrop "Title"
   - Make sure your ocean backdrop is named "Ocean" or "Game"

2. **Show students examples** (5 min)
   - Good title screens are:
     - Clear and readable
     - Show the game's name
     - Tell players how to start
     - Set the mood/theme

3. **Students create title screens** (10 min)
   - "Create YOUR title screen"
   - "Include: game name, short description, how to start"
   - Walk around and help with text tool
   - Encourage creativity but keep it readable

---

### Part 3: Adding Instructions (15 minutes)

**Goal:** Help players understand how to play

**Steps:**

1. **What do players need to know?** (3 min)
   - "If someone plays your game for the first time, what do they need to know?"
   - List:
     - How to move (arrow keys)
     - What to avoid (obstacles)
     - Where to go (beach on the right)
     - How to win

2. **Add instructions to title screen** (5 min)
   - Go back to Title backdrop
   - Add text with controls:
   ```
   HOW TO PLAY:
   Use ARROW KEYS to move
   Avoid the nets and plastic!
   Reach the beach to win!

   Press SPACE to start
   ```

3. **Create an Instructions sprite (optional)** (7 min)
   - Alternative: Create a sprite with instructions
   - Advantage: Can appear/disappear, animate, etc.

   ```
   when green flag clicked
   go to x: (0) y: (-100)
   show

   when I receive [Start Game]
   hide
   ```

---

### Part 4: Game State Management (15 minutes)

**Goal:** Make backdrops switch based on game state

**Steps:**

1. **Understanding game states** (3 min)
   - "Our game has different STATES"
   - STATE 1: Title Screen (waiting to start)
   - STATE 2: Playing (moving honu, avoiding obstacles)
   - STATE 3: Win (reached the beach)
   - "We use backdrops to show which state we're in"

2. **Program the title screen** (7 min)
   - On the **Stage** (click on Stage, then Code tab):

   ```
   when green flag clicked
   switch backdrop to [Title]

   when [space] key pressed
   if <(backdrop [name]) = [Title]> then
       broadcast [Start Game]
       switch backdrop to [Ocean]
   end
   ```

3. **Update Honu to wait for start** (5 min)
   - On Honu sprite, modify the beginning:

   ```
   when green flag clicked
   hide
   go to x: (-200) y: (0)

   when I receive [Start Game]
   show
   ```

   - Also update the win condition to switch backdrops:

   ```
   if <touching color [beach]?> then
       play sound [Win] until done
       broadcast [You Win!]
       stop [all]
   end
   ```

   - Update WinMessage to switch backdrop to Title (or a "Win" backdrop)

---

### Part 5: Testing & Debugging (15 minutes)

**Goal:** Systematically test the game

**Steps:**

1. **Testing checklist** (3 min)
   - Write on board or distribute:

   **TESTING CHECKLIST:**
   - [ ] Title screen appears when green flag clicked
   - [ ] Space starts the game
   - [ ] Honu appears after space is pressed
   - [ ] All four arrow keys work
   - [ ] Hitting obstacle resets to start
   - [ ] Sound plays when hitting obstacle
   - [ ] Reaching beach shows win message
   - [ ] Sound plays when winning
   - [ ] Can play again (green flag resets)

2. **Students test their games** (7 min)
   - "Go through the checklist"
   - "Test EVERY item"
   - "If something doesn't work, try to fix it"

3. **Common bugs and fixes** (5 min)
   - **Bug:** Game starts without pressing space
     - Fix: Make sure Honu is hidden at start
   - **Bug:** Can move during title screen
     - Fix: Movement should only work when showing game backdrop
   - **Bug:** Can't play again
     - Fix: Add "when green flag clicked" reset code
   - Help students who are stuck

---

### Part 6: Peer Playtesting (10 minutes)

**Goal:** Get feedback from classmates

**Steps:**

1. **Swap and play** (6 min)
   - "Find a partner"
   - "Trade Chromebooks"
   - "Play your partner's game for 3 minutes"
   - "Then switch and play the other game"

2. **Give feedback** (4 min)
   - "Tell your partner:"
     - One thing you LIKED about their game
     - One thing that was CONFUSING or didn't work
   - "Be kind and helpful!"

3. **Save and prepare for tomorrow** (1 min)
   - "Save your project!"
   - "Tomorrow is SHOWCASE DAY!"
   - "You'll present your game to everyone"
   - "A hui hou!"

---

## Code Summary

**On Stage:**
```
when green flag clicked
switch backdrop to [Title]

when [space] key pressed
if <(backdrop [name]) = [Title]> then
    broadcast [Start Game]
    switch backdrop to [Ocean]
end
```

**On Honu (updated):**
```
when green flag clicked
hide
go to x: (-200) y: (0)

when I receive [Start Game]
show
forever
    if <touching [Net]?> then
        (collision code)
    end
    if <touching color [beach]?> then
        (win code)
    end
end
```

---

## Assessment Checklist

- [ ] Title screen backdrop exists
- [ ] Title screen has game name
- [ ] Title screen has instructions
- [ ] Space bar starts the game
- [ ] Game only starts after space pressed
- [ ] All previous features still work
- [ ] Project is saved

---

## Testing Checklist for Students

Print or display this checklist:

```
HONU'S JOURNEY - FINAL TEST

□ GREEN FLAG shows title screen
□ SPACE BAR starts the game
□ Honu appears in starting position
□ RIGHT ARROW moves honu right
□ LEFT ARROW moves honu left
□ UP ARROW moves honu up
□ DOWN ARROW moves honu down
□ Touching OBSTACLE sends honu back
□ SOUND plays when hitting obstacle
□ Reaching BEACH shows win message
□ SOUND plays when winning
□ GREEN FLAG resets everything

All boxes checked? Your game is ready!
```

---

## Troubleshooting Guide

| Problem | Solution |
|---------|----------|
| Title screen doesn't show | Check "when green flag clicked" has "switch backdrop to Title" |
| Game starts immediately | Make sure Honu has "hide" at start and "show" on Start Game |
| Can move during title | Put movement in a "if backdrop = Ocean" or after Start Game broadcast |
| Space doesn't work | Check the space key event is on the Stage, check backdrop name matches |
| Can't replay | Make sure all sprites reset on green flag |

---

## Differentiation

**For students who finish early:**
- Add a "Game Over" backdrop for when losing
- Add a "Play Again" button after winning
- Add difficulty levels (more obstacles)

**For students who need more support:**
- Focus on title screen only
- Skip instructions sprite
- Use simple text instead of fancy design

---

## Showcase Preparation

**Remind students:**
- Tomorrow you'll present your game
- Be ready to:
  - Say the name of your game
  - Explain how to play
  - Let someone else try it
  - Share what you're proud of

---

## Next Session Preview

**Week 4, Session 2: Game Showcase Day!**
- Present games to the class
- Play each other's creations
- Celebrate completing Game 1!
- Preview of Game 2: Menehune Mountain
