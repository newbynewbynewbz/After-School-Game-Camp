# Week 9, Session 1: Protector of the Reef

## Session Overview

| Item | Details |
|------|---------|
| **Game** | Reef Protector |
| **Week** | 9 of 12 (Week 1 of Game 3) |
| **Session** | 17 of 24 |
| **Duration** | 1 hour 30 minutes |
| **Goal** | Introduce defender games and create the manta ray player |

---

## Learning Objectives

By the end of this session, students will be able to:
1. Explain what a defender/shooter game is
2. Create a manta ray player sprite
3. Program smooth continuous movement
4. Understand the game's environmental theme
5. Set up the coral reef backdrop

---

## Reasoning

The defender genre represents a new game style different from maze and platformer games. Students will create a game with shooting mechanics, enemy waves, and power-ups. This is the most complex game of the program and will culminate in a celebration of all three completed games.

The coral reef protection theme connects to Hawaiian environmental values and teaches about invasive species—a real conservation issue.

---

## Materials Needed

- [ ] Chromebooks for each student
- [ ] Projector/screen for demonstrations
- [ ] Images of Hawaiian coral reefs
- [ ] Images of manta rays

---

## Session Timeline

| Time | Activity | Duration |
|------|----------|----------|
| 0:00 | Welcome & Game 2 Celebration | 10 min |
| 0:10 | Introduction to Defender Games | 10 min |
| 0:20 | Coral Reef Conservation Theme | 10 min |
| 0:30 | Creating the Manta Ray | 25 min |
| 0:55 | Programming Smooth Movement | 25 min |
| 1:20 | Wrap-up | 10 min |

---

## Detailed Lesson Plan

### Part 1: Welcome & Game 2 Celebration (10 minutes)

**Goal:** Transition and build excitement

**Steps:**

1. **Welcome back** (3 min)
   - "Aloha! Welcome to the final unit of Game Camp!"
   - "You've now completed TWO games"
   - Quick recognition of Game 2 achievement

2. **What we've learned so far** (4 min)
   - Game 1: Movement, collision, win/lose (maze)
   - Game 2: Gravity, jumping, levels, enemies (platformer)
   - "Game 3 is completely different!"

3. **Introduce Game 3** (3 min)
   - "Our final game is REEF PROTECTOR"
   - "It's a defender game—you'll shoot to protect something"
   - "Like Space Invaders or Galaga, but underwater!"

---

### Part 2: Introduction to Defender Games (10 minutes)

**Goal:** Understand the defender/shooter genre

**Steps:**

1. **What is a defender game?** (5 min)
   - "In a defender game, you protect something from waves of enemies"
   - "You shoot projectiles to defeat enemies"
   - "Enemies keep coming—they get harder over time"
   - Examples: Space Invaders, Galaga, Plants vs Zombies

2. **Key elements** (5 min)
   - **Player:** Moves and shoots
   - **Projectiles:** What you shoot
   - **Enemies:** What you're fighting
   - **Health/Goal:** What you're protecting
   - **Power-ups:** Bonuses that help you
   - Draw on whiteboard:
   ```
   [You] --shoots--> [Enemies] --attack--> [Reef]
   ```

---

### Part 3: Coral Reef Conservation Theme (10 minutes)

**Goal:** Connect to Hawaiian environmental values

**Steps:**

1. **Why coral reefs matter** (5 min)
   - "Coral reefs are like underwater rainforests"
   - "They're home to thousands of fish species"
   - "Hawaiian reefs are some of the most beautiful in the world"
   - "But they're in danger from:"
     - Climate change
     - Pollution
     - INVASIVE SPECIES

2. **Our game's enemies** (5 min)
   - "In our game, we protect the reef from invasive species"
   - **Crown-of-thorns starfish:** Eats coral, invasive in many areas
   - **Invasive algae:** Smothers coral
   - **Plastic pollution:** Hurts all ocean life
   - "You're a MANTA RAY defending your home!"
   - "Manta rays are respected in Hawaiian culture—powerful and graceful"

---

### Part 4: Creating the Manta Ray (25 minutes)

**Goal:** Design the player character

**Steps:**

1. **Start a new project** (3 min)
   - Click **Create** to start fresh
   - Name project "Reef Protector"
   - Delete the cat sprite

2. **Create the manta ray** (15 min)
   - Click **Paint** to create new sprite
   - Name it "Manta"

   **Drawing the manta ray:**
   - Use the **Oval/Circle** tool
   - Draw a wide, flat oval (the body)
   - Add two large triangular "wings" on the sides
   - Add a pointed tail at the back
   - Add two small "horns" at the front (cephalic fins)
   - Color: Dark gray/blue top, white/light bottom
   - Add eyes

   **Keep it recognizable:**
   - Should look like a ray shape when viewed from above
   - About 60-80 pixels wide

3. **Create the reef backdrop** (7 min)
   - Click Stage → Backdrops → Paint
   - Draw an underwater scene:
     - Blue water background
     - Coral at the bottom (colorful shapes)
     - Maybe some fish in background
   - Name it "Reef"

---

### Part 5: Programming Smooth Movement (25 minutes)

**Goal:** Create responsive controls for the manta ray

**Steps:**

1. **Movement style discussion** (3 min)
   - "In defender games, you usually move in 2 directions"
   - "We'll allow movement in all directions for more fun"
   - "We want SMOOTH movement—hold key, keep moving"

2. **Basic movement code** (10 min)
   - On Manta sprite:
   ```
   when green flag clicked
   go to x: (0) y: (-120)
   forever
       if <key [right arrow] pressed?> then
           change x by (7)
       end
       if <key [left arrow] pressed?> then
           change x by (-7)
       end
       if <key [up arrow] pressed?> then
           change y by (7)
       end
       if <key [down arrow] pressed?> then
           change y by (-7)
       end
   end
   ```

3. **Add screen boundaries** (7 min)
   - Keep manta on screen:
   ```
   // Add inside forever loop, after movement
   if <(x position) > (230)> then
       set x to (230)
   end
   if <(x position) < (-230)> then
       set x to (-230)
   end
   if <(y position) > (170)> then
       set y to (170)
   end
   if <(y position) < (-170)> then
       set y to (-170)
   end
   ```

4. **Test and adjust** (5 min)
   - "Test your manta movement"
   - "Does it feel responsive?"
   - "Adjust the movement speed (7) if needed"
   - Students experiment with values

---

### Part 6: Wrap-up (10 minutes)

**Steps:**

1. **Save projects** (2 min)

2. **Share progress** (5 min)
   - "Show your manta ray to your neighbor!"
   - "How does your movement feel?"
   - 1-2 quick demonstrations

3. **Preview** (3 min)
   - "Next session: SHOOTING!"
   - "Your manta will shoot bubbles"
   - "We'll learn about CLONING sprites"
   - "It's how games create bullets, enemies, and more!"
   - "A hui hou!"

---

## The Code So Far

**On Manta sprite:**
```
when green flag clicked
go to x: (0) y: (-120)
forever
    // Movement
    if <key [right arrow] pressed?> then
        change x by (7)
    end
    if <key [left arrow] pressed?> then
        change x by (-7)
    end
    if <key [up arrow] pressed?> then
        change y by (7)
    end
    if <key [down arrow] pressed?> then
        change y by (-7)
    end

    // Screen boundaries
    if <(x position) > (230)> then
        set x to (230)
    end
    if <(x position) < (-230)> then
        set x to (-230)
    end
    if <(y position) > (170)> then
        set y to (170)
    end
    if <(y position) < (-170)> then
        set y to (-170)
    end
end
```

---

## Key Concepts Introduced

| Concept | Explanation |
|---------|-------------|
| Defender Genre | Protect something by shooting enemies |
| Smooth Movement | Continuous movement while key is held |
| Screen Boundaries | Keeping sprites on the visible stage |
| Environmental Theme | Coral reef conservation |

---

## Assessment Checklist

- [ ] New project created named "Reef Protector"
- [ ] Manta ray sprite created
- [ ] Reef backdrop created
- [ ] Four-directional movement works
- [ ] Movement feels smooth
- [ ] Manta stays on screen (boundaries)
- [ ] Project is saved

---

## Troubleshooting Guide

| Problem | Solution |
|---------|----------|
| Manta moves jerkily | Make sure using "key pressed?" in forever loop |
| Manta leaves screen | Check boundary conditions (< and >) |
| Movement too fast/slow | Adjust the change value (7) |
| Manta appears in wrong spot | Check "go to x: y:" starting position |

---

## Differentiation

**For students who finish early:**
- Add animation to the manta (flapping wings)
- Create a more detailed backdrop
- Add decorative sprites (fish, plants)

**For students who need more support:**
- Use simpler manta design
- Focus on just left/right movement first
- Provide coordinate values for boundaries

---

## Hawaiian Vocabulary

| Hawaiian | English |
|----------|---------|
| Hahalua | Manta ray |
| Ko'a | Coral |
| Kai | Ocean/sea |
| Mālama | To care for, protect |

---

## Conservation Connection

**Real Issues We're Addressing:**
- Crown-of-thorns starfish outbreaks damage reefs
- Invasive algae species compete with native coral
- Plastic pollution affects all marine life
- Climate change causes coral bleaching

"Your game teaches people about protecting our reefs!"

---

## Next Session Preview

**Week 9, Session 2: Shooting Bubbles**
- Introduction to cloning
- Creating projectile sprites
- Programming projectile movement
- Shooting with spacebar
