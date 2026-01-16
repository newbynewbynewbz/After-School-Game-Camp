# Week 3, Session 1: Reaching the Beach

## Session Overview

| Item | Details |
|------|---------|
| **Game** | Honu's Journey Home |
| **Week** | 3 of 4 |
| **Session** | 5 of 8 |
| **Duration** | 1 hour 30 minutes |
| **Goal** | Create a win condition when honu reaches the beach |

---

## Learning Objectives

By the end of this session, students will be able to:
1. Create a goal/win area in their game
2. Use "touching color" sensing block
3. Understand game states (playing vs. won)
4. Use the "broadcast" block to send messages between scripts
5. Stop scripts when the game ends

---

## Reasoning

Every game needs a goal! Without a win condition, players have no reason to avoid obstacles—there's no point. Adding the beach gives players a clear objective and creates the satisfying feeling of accomplishment when they reach it.

This session also introduces **broadcasting**, which allows different parts of the program to communicate—a powerful tool for managing game states.

---

## Materials Needed

- [ ] Chromebooks for each student
- [ ] Projector/screen for demonstration
- [ ] Picture of Hawaiian beach (optional)

---

## Session Timeline

| Time | Activity | Duration |
|------|----------|----------|
| 0:00 | Warm-up & Testing | 10 min |
| 0:10 | Adding the Beach Goal | 20 min |
| 0:30 | Touching Color Detection | 20 min |
| 0:50 | Broadcasting "You Win!" | 25 min |
| 1:15 | Polish & Test | 10 min |
| 1:25 | Wrap-up | 5 min |

---

## Detailed Lesson Plan

### Part 1: Warm-up & Testing (10 minutes)

**Goal:** Verify collision detection works

**Steps:**

1. **Login and open project** (3 min)
   - "Aloha! Open your Honu's Journey project"

2. **Test the game** (5 min)
   - "Click the green flag and test"
   - "Does honu go back to start when touching obstacles?"
   - Help anyone whose collision isn't working

3. **Today's mission** (2 min)
   - "Right now, honu swims and avoids things, but..."
   - "There's no way to WIN!"
   - "Today we add the beach—honu's destination"
   - "When honu reaches the beach, you win!"

---

### Part 2: Adding the Beach Goal (20 minutes)

**Goal:** Create a visual beach area on the right side

**Steps:**

1. **Design discussion** (3 min)
   - "In our game, honu starts on the left and swims right"
   - "The beach should be on the right side"
   - "When honu reaches the beach, the game is won!"
   - Draw on whiteboard:
   ```
   [Start] ----obstacles---- [Beach/WIN]
   Left                       Right
   ```

2. **Edit the backdrop** (10 min)
   - Click on **Stage** (bottom right)
   - Click **Backdrops** tab (top left)
   - Select your ocean backdrop to edit

   **Add the beach:**
   - Select a sandy/tan color (like #EDC9AF)
   - Use the **Rectangle** tool
   - Draw a rectangle on the right side of the backdrop
   - This is the beach/shore!

   **Make it look nice:**
   - Add some brown/tan gradient
   - Maybe add a palm tree drawing
   - Keep the left side as ocean

3. **Students add beach to backdrop** (7 min)
   - "Now add a beach to YOUR backdrop"
   - "Put it on the right side"
   - "Use a tan/sandy color"
   - Walk around and help

---

### Part 3: Touching Color Detection (20 minutes)

**Goal:** Detect when honu reaches the beach using color

**Steps:**

1. **The problem** (3 min)
   - "We could add a 'beach' sprite and use 'touching beach'"
   - "But there's an easier way!"
   - "We can detect when honu touches a specific COLOR"
   - "What color is your beach?" (Sandy/tan)

2. **Find the touching color block** (5 min)
   - Click on **Honu** sprite
   - Go to **Sensing** blocks
   - Find "touching color [ ]?" block
   - "See the colored square? We can set it to any color"

   **Set the color:**
   - Click on the colored square in the block
   - A color picker appears
   - Click the **eyedropper** tool (color picker)
   - Click on the beach color in your backdrop
   - "Now it's set to your beach color!"

3. **Test the sensing** (5 min)
   - Check the checkbox next to "touching color [ ]?"
   - Move honu around with arrow keys
   - Watch it say "false" in ocean, "true" on beach
   - "It knows when honu is on the beach!"

4. **Students set up color sensing** (7 min)
   - "Set up touching color for YOUR beach"
   - "Use the eyedropper to pick your beach color"
   - "Test it by moving honu around"
   - Help students use the eyedropper correctly

---

### Part 4: Broadcasting "You Win!" (25 minutes)

**Goal:** Program what happens when honu wins

**Steps:**

1. **What should happen when you win?** (3 min)
   - Ask students: "What should happen when honu reaches the beach?"
   - Ideas: Show "You Win!", play a happy sound, stop the game

2. **Introduction to broadcasting** (7 min)
   - "We need different parts of our game to talk to each other"
   - "When honu wins, we want to TELL the whole game"
   - "We use a BROADCAST—like a radio announcement"

   **Find broadcast blocks:**
   - Go to **Events** (yellow)
   - Find "broadcast [message1]"
   - Find "when I receive [message1]"

   **Explain:**
   - "Broadcast SENDS a message"
   - "When I receive LISTENS for a message"
   - "Any sprite can send, any sprite can receive"

3. **Create the win condition** (10 min)
   - **On Honu sprite**, update the forever loop:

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
       if <touching color [beach color]?> then
           broadcast [You Win!]
           stop [all]
       end
   end
   ```

   - Click "message1" dropdown → "New message" → type "You Win!"
   - "stop all" makes everything freeze when you win

4. **Create a win message sprite** (5 min)
   - Add new sprite → **Paint**
   - Use the **Text** tool
   - Type "You Win!" in big letters
   - Make it colorful and exciting
   - Name the sprite "WinMessage"

   **Program it to appear:**
   - On WinMessage sprite, add:
   ```
   when green flag clicked
   hide

   when I receive [You Win!]
   show
   go to x: (0) y: (0)
   ```

---

### Part 5: Polish & Test (10 minutes)

**Goal:** Test and refine the game

**Steps:**

1. **Full game test** (5 min)
   - Click green flag
   - Try to reach the beach without hitting obstacles
   - Verify "You Win!" appears
   - If issues, help debug

2. **Common fixes** (5 min)
   - **Win message shows immediately:** Add "hide" when green flag clicked
   - **Can still move after winning:** "stop all" should prevent this
   - **Color detection not working:** Re-pick the color with eyedropper
   - **Message never appears:** Check broadcast name matches exactly

---

### Part 6: Wrap-up (5 minutes)

**Steps:**

1. **Save projects** (1 min)

2. **Celebrate!** (2 min)
   - "You have a complete game loop now!"
   - "Start → Play → Win or Lose → Repeat"
   - "This is how all games work!"

3. **Preview** (2 min)
   - "Next session: Sound effects and visual polish!"
   - "We'll make the game look and sound amazing"
   - "A hui hou!"

---

## The Code So Far

**On Honu sprite:**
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
    if <touching color [beach color]?> then
        broadcast [You Win!]
        stop [all]
    end
end
```

**On WinMessage sprite:**
```
when green flag clicked
hide

when I receive [You Win!]
show
go to x: (0) y: (0)
```

---

## Key Concepts Introduced

| Concept | Explanation |
|---------|-------------|
| Win Condition | What the player must do to beat the game |
| Touching Color | Detecting when a sprite touches a specific color |
| Broadcasting | Sending messages that any script can receive |
| Stop All | Ending all scripts in the project |
| Game State | Different modes: playing, won, lost |

---

## Assessment Checklist

- [ ] Beach area visible on backdrop (right side)
- [ ] Touching color block is set to beach color
- [ ] Honu broadcasts "You Win!" when reaching beach
- [ ] Win message appears when game is won
- [ ] Game stops when player wins
- [ ] Project is saved

---

## Troubleshooting Guide

| Problem | Solution |
|---------|----------|
| Eyedropper doesn't pick color | Click and hold, drag to the exact color |
| Win triggers immediately | Honu starting position might be on beach color; move it |
| Win message always visible | Add "hide" block under "when green flag clicked" |
| Broadcast not received | Check spelling of message name matches exactly |
| Game doesn't stop | Use "stop [all]" not "stop [this script]" |

---

## Differentiation

**For students who finish early:**
- Add a celebration animation (sprite spins, grows, etc.)
- Add multiple "levels" by making the beach smaller
- Create a "Press SPACE to play again" feature

**For students who need more support:**
- Provide exact color code for beach (#EDC9AF)
- Copy code structure step by step
- Focus on just the win condition, skip message sprite

---

## Next Session Preview

**Week 3, Session 2: Sound & Visual Effects**
- Add sound effects for collisions and winning
- Add animations and costume changes
- Visual polish to make the game feel professional
