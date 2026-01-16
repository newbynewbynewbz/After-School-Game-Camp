# Week 3, Session 2: Sound & Visual Effects

## Session Overview

| Item | Details |
|------|---------|
| **Game** | Honu's Journey Home |
| **Week** | 3 of 4 |
| **Session** | 6 of 8 |
| **Duration** | 1 hour 30 minutes |
| **Goal** | Add sounds and visual effects to enhance the game |

---

## Learning Objectives

By the end of this session, students will be able to:
1. Add sounds from the Scratch library
2. Record custom sounds
3. Use "play sound" and "play sound until done" blocks
4. Create costume animations
5. Use "looks" blocks for visual effects (color, size, ghost)

---

## Reasoning

Sound and visual effects transform a functional game into an engaging experience. These elements provide **feedback** to players—they know when something good or bad happens. Professional games invest heavily in "juice" (the satisfying feedback effects), and this session teaches students why that matters.

This is also a highly creative session where students can express themselves!

---

## Materials Needed

- [ ] Chromebooks with working audio
- [ ] Headphones for each student (important!)
- [ ] Projector/screen with audio for demonstrations

---

## Session Timeline

| Time | Activity | Duration |
|------|----------|----------|
| 0:00 | Warm-up & Sound Check | 10 min |
| 0:10 | Introduction to Game Feel | 10 min |
| 0:20 | Adding Sounds | 25 min |
| 0:45 | Visual Effects | 25 min |
| 1:10 | Costume Animation | 15 min |
| 1:25 | Wrap-up | 5 min |

---

## Detailed Lesson Plan

### Part 1: Warm-up & Sound Check (10 minutes)

**Goal:** Verify games work and audio is functioning

**Steps:**

1. **Login and test** (4 min)
   - "Aloha! Open your game and test it"
   - "Can you reach the beach?"
   - "Do obstacles send you back?"

2. **Audio check** (4 min)
   - "Put on your headphones"
   - "We're going to work with sound today"
   - Test: Play any sound in Scratch to verify audio works
   - Help students with volume/headphone issues

3. **Today's goal** (2 min)
   - "Today we add SOUND and VISUAL EFFECTS"
   - "This makes your game feel professional!"

---

### Part 2: Introduction to Game Feel (10 minutes)

**Goal:** Understand why effects matter

**Steps:**

1. **Demonstration: Before and After** (5 min)
   - If possible, show a simple game with NO effects
   - Then show the same game WITH effects (sounds, animations)
   - "Which one FEELS better to play?"
   - The difference is "game feel" or "juice"

2. **Brainstorm sounds for our game** (5 min)
   - "What sounds should our game have?"
   - List on whiteboard:
     - **Hit obstacle:** Sad sound, buzz, boing
     - **Win (reach beach):** Happy sound, celebration, fanfare
     - **Swimming:** Optional water/bubble sounds
     - **Background music:** Optional ocean ambiance

---

### Part 3: Adding Sounds (25 minutes)

**Goal:** Add sound effects to game events

**Steps:**

1. **Find the Sound blocks** (3 min)
   - Click on **Sound** (pink/magenta blocks)
   - "These blocks control sound"
   - Key blocks:
     - "play sound [ ] until done"
     - "start sound [ ]"
     - "stop all sounds"

2. **Explore the Sound library** (5 min)
   - Click on **Sounds** tab (top left, next to Code and Costumes)
   - Click the speaker icon to **Choose a Sound**
   - Browse categories: Effects, Music, etc.
   - Click sounds to preview them
   - "Find a sound you like for hitting an obstacle"

3. **Add collision sound** (7 min)
   - Choose a sound (like "Boing", "Oops", or "Lose")
   - Click it to add to your sprite
   - Go back to **Code** tab
   - In your collision if-then, add sound:

   ```
   if <touching [Net]?> then
       play sound [Boing] until done
       go to x: (-200) y: (0)
   end
   ```

   - Test it! Hit an obstacle and hear the sound

4. **Add win sound** (5 min)
   - Go to Sounds tab, add a happy sound ("Win", "Tada", "Cheer")
   - In the win if-then:

   ```
   if <touching color [beach]?> then
       play sound [Win] until done
       broadcast [You Win!]
       stop [all]
   end
   ```

5. **Students add their sounds** (5 min)
   - "Add sounds to your collisions and win condition"
   - "Pick sounds that match the feeling you want"
   - Walk around and help with headphone issues

---

### Part 4: Visual Effects (25 minutes)

**Goal:** Add visual feedback for game events

**Steps:**

1. **The Looks blocks** (5 min)
   - Click on **Looks** (purple blocks)
   - Useful blocks:
     - "say [ ] for [ ] seconds" - speech bubble
     - "set size to [ ]%" - make bigger/smaller
     - "change [color] effect by [ ]" - visual filters
     - "set [ghost] effect to [ ]" - transparency
     - "clear graphic effects" - reset effects

2. **Add collision visual effect** (8 min)
   - When honu hits something, let's make it flash!
   - Update collision code:

   ```
   if <touching [Net]?> then
       play sound [Boing] until done
       say [Auē! (Ouch!)] for (1) seconds
       repeat (3)
           change [color] effect by (25)
           wait (0.1) seconds
       end
       clear graphic effects
       go to x: (-200) y: (0)
   end
   ```

   - "say" makes a speech bubble
   - "change color effect" in a loop creates a flashing effect

3. **Add win visual effect** (7 min)
   - Make winning feel EXCITING!
   - Update the WinMessage sprite:

   ```
   when I receive [You Win!]
   show
   go to x: (0) y: (0)
   set size to (50)%
   repeat (10)
       change size by (5)
   end
   ```

   - The message grows when it appears!

4. **Students add visual effects** (5 min)
   - "Add visual effects to your game"
   - Ideas:
     - Honu flashes when hit
     - Honu says "Auē!" (ouch in Hawaiian)
     - Win message grows or spins
     - Obstacles wobble when touched

---

### Part 5: Costume Animation (15 minutes)

**Goal:** Create simple animation using costumes

**Steps:**

1. **What are costumes?** (3 min)
   - "Each sprite can have multiple COSTUMES"
   - "Like changing clothes!"
   - "We switch between them to create animation"

2. **Create swimming animation** (7 min)
   - Click on Honu sprite
   - Click **Costumes** tab
   - You should see one costume
   - Right-click → **Duplicate** to make a copy
   - Edit the copy slightly:
     - Move the flippers to a different position
     - Rotate slightly
   - Now you have two costumes!

   **Animate:**
   ```
   when green flag clicked
   forever
       next costume
       wait (0.2) seconds
   end
   ```

   - Honu's flippers now move!

3. **Students add animation** (5 min)
   - "Create a second costume for your honu"
   - "Make the flippers or body slightly different"
   - "Add the animation code"
   - Help with costume editing

---

### Part 6: Wrap-up (5 minutes)

**Steps:**

1. **Sound off headphones, save** (2 min)
   - "Take off headphones and save your project"

2. **Quick demo** (2 min)
   - Have 2-3 students briefly show their effects
   - Celebrate creative choices!

3. **Preview** (1 min)
   - "Next session: Final polish!"
   - "We add a start screen and instructions"
   - "Then Game 1 is COMPLETE!"
   - "A hui hou!"

---

## Code Examples

**Collision with effects (on Honu):**
```
if <touching [Net]?> then
    play sound [Boing] until done
    say [Auē!] for (1) seconds
    repeat (3)
        change [color] effect by (25)
        wait (0.1) seconds
    end
    clear graphic effects
    go to x: (-200) y: (0)
end
```

**Win celebration (on WinMessage):**
```
when I receive [You Win!]
show
set size to (50)%
repeat (10)
    change size by (5)
end
```

**Swimming animation (on Honu):**
```
when green flag clicked
forever
    next costume
    wait (0.2) seconds
end
```

---

## Assessment Checklist

- [ ] Collision has sound effect
- [ ] Win has sound effect
- [ ] At least one visual effect (flash, say, size change)
- [ ] Honu has at least 2 costumes
- [ ] Animation plays during game
- [ ] Project is saved

---

## Troubleshooting Guide

| Problem | Solution |
|---------|----------|
| No sound | Check headphones, check Chromebook volume, check Scratch volume |
| Sound plays at wrong time | Check which if-then the sound is in |
| Color effect stays on | Add "clear graphic effects" after the effect |
| Animation too fast/slow | Change the "wait" time in the forever loop |
| Can't edit costume | Make sure you're on the Costumes tab, not Code |

---

## Differentiation

**For students who finish early:**
- Add background music (loops continuously)
- Create more costume frames for smoother animation
- Add particle effects (small bubbles that float up)

**For students who need more support:**
- Focus on just collision sound first
- Use pre-made sounds (don't record)
- Skip costume animation if time is short

---

## Hawaiian Vocabulary

| Hawaiian | English | Usage in Game |
|----------|---------|---------------|
| Auē! | Ouch!/Oh no! | When hitting obstacles |
| Hau'oli | Happy | When winning |
| Lanakila | Victory | Win message |

---

## Next Session Preview

**Week 4, Session 1: Game Polish & Testing**
- Create a title/start screen
- Add game instructions
- Final debugging and testing
- Prepare for Game Showcase!
