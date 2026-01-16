# Week 5, Session 1: Meet the Menehune

## Session Overview

| Item | Details |
|------|---------|
| **Game** | Menehune Mountain |
| **Week** | 5 of 12 (Week 1 of Game 2) |
| **Session** | 9 of 24 |
| **Duration** | 1 hour 30 minutes |
| **Goal** | Introduce platformer games and create the menehune character |

---

## Learning Objectives

By the end of this session, students will be able to:
1. Explain what a platformer game is
2. Identify key elements of platformer games
3. Create a menehune sprite with multiple costumes
4. Understand the concept of animation frames
5. Set up a new project for Game 2

---

## Reasoning

Platformers are one of the most popular game genres (Mario, Sonic, Donkey Kong). Students will recognize the genre and be excited to create their own. This session focuses on character creation and introduces the Hawaiian legend of the menehune, connecting culture to creativity.

Starting fresh with a new project reinforces skills from Game 1 while introducing new concepts.

---

## Materials Needed

- [ ] Chromebooks for each student
- [ ] Projector/screen for demonstrations
- [ ] Images of menehune (Hawaiian artwork)
- [ ] Examples of platformer games (screenshots or video)

---

## Session Timeline

| Time | Activity | Duration |
|------|----------|----------|
| 0:00 | Welcome Back & Game 1 Celebration | 10 min |
| 0:10 | Introduction to Platformers | 15 min |
| 0:25 | The Legend of the Menehune | 10 min |
| 0:35 | Creating Our Menehune Sprite | 30 min |
| 1:05 | Basic Left/Right Movement | 15 min |
| 1:20 | Wrap-up & Preview | 10 min |

---

## Detailed Lesson Plan

### Part 1: Welcome Back & Game 1 Celebration (10 minutes)

**Goal:** Transition from Game 1 and build excitement for Game 2

**Steps:**

1. **Welcome** (3 min)
   - "Aloha! Welcome back to Game Camp!"
   - "You already made ONE complete game—Honu's Journey!"
   - "Now we're going to make something even more challenging"

2. **Quick review** (5 min)
   - "What did you learn making Honu's Journey?"
   - Quick answers: movement, collision, win conditions, sounds
   - "All those skills will help with Game 2!"

3. **Introduce Game 2** (2 min)
   - "Our new game is called MENEHUNE MOUNTAIN"
   - "It's a PLATFORMER—like Mario or Donkey Kong"
   - "Let's learn about platformers!"

---

### Part 2: Introduction to Platformers (15 minutes)

**Goal:** Understand the platformer genre

**Steps:**

1. **What is a platformer?** (5 min)
   - "A platformer is a game where you jump between platforms"
   - "The main skills are running and jumping"
   - Examples: Super Mario, Donkey Kong, Sonic, Celeste
   - Show images or short clips if possible

2. **Key elements** (5 min)
   - **Platforms:** Surfaces you can stand on and jump between
   - **Gravity:** Player falls down if not on a platform
   - **Jumping:** Player can jump to reach higher platforms
   - **Obstacles:** Things to avoid (enemies, spikes, gaps)
   - **Collectibles:** Items to gather (coins, stars)

3. **Our platformer** (5 min)
   - "In Menehune Mountain, you climb a volcanic mountain"
   - "You jump between platforms made of rocks and plants"
   - "Collect kukui nuts along the way"
   - "Reach the top to win!"
   - Draw a simple sketch on whiteboard showing the concept

---

### Part 3: The Legend of the Menehune (10 minutes)

**Goal:** Connect to Hawaiian culture

**Steps:**

1. **Who are the menehune?** (5 min)
   - "Menehune are legendary small people in Hawaiian stories"
   - "They're about 2 feet tall—very small!"
   - "They're known for being AMAZING builders"
   - "Hawaiians say they built fishponds, temples, and roads overnight"
   - "They only work at night and hide from humans"

2. **Our menehune character** (3 min)
   - "Our menehune wants to climb the mountain"
   - "Maybe to gather kukui nuts"
   - "Kukui is the state tree of Hawai'i"
   - "Kukui nuts were used for light, medicine, and food"

3. **Character design discussion** (2 min)
   - "What should our menehune look like?"
   - Ideas: Small, strong, happy, wearing traditional clothing
   - "You can make YOUR menehune unique!"

---

### Part 4: Creating Our Menehune Sprite (30 minutes)

**Goal:** Create a menehune sprite with walking animation

**Steps:**

1. **Start a new project** (3 min)
   - Click **Create** to start fresh
   - Click the project title and rename it "Menehune Mountain"
   - Delete the cat sprite

2. **Design the menehune: Costume 1** (10 min)
   - Click **Paint** to create a new sprite
   - Name it "Menehune"

   **Drawing guide:**
   - Head: Circle (tan/brown skin tone)
   - Body: Oval/rectangle (traditional malo/clothing)
   - Arms: Simple lines or rectangles
   - Legs: Two short rectangles
   - Face: Eyes, smile
   - Optional: Headband, lei, hair

   **Keep it simple!**
   - Small characters are easier to animate
   - Use basic shapes
   - Size about 50-70 pixels tall

3. **Create walking animation: Costume 2** (10 min)
   - Right-click Costume 1 → **Duplicate**
   - Edit Costume 2:
     - Move one leg forward
     - Move the opposite arm forward
     - Slightly shift the body
   - This creates the "other step" of walking

4. **Test the costumes** (3 min)
   - Click between costumes in the costumes tab
   - "See how it looks like walking?"
   - Add more costumes for smoother animation if time permits

5. **Students create their menehune** (4 min)
   - "Create your own menehune with at least 2 costumes"
   - Walk around and help
   - Encourage creativity—every menehune can be unique!

---

### Part 5: Basic Left/Right Movement (15 minutes)

**Goal:** Program horizontal movement with animation

**Steps:**

1. **Review movement from Game 1** (2 min)
   - "In Honu's Journey, we used arrow keys"
   - "Platformers usually only move LEFT and RIGHT"
   - "We'll add UP later for jumping!"

2. **Program left/right movement** (8 min)
   ```
   when green flag clicked
   go to x: (-200) y: (-100)
   forever
       if <key [right arrow] pressed?> then
           change x by (5)
           point in direction (90)
           next costume
       end
       if <key [left arrow] pressed?> then
           change x by (-5)
           point in direction (-90)
           next costume
       end
       wait (0.1) seconds
   end
   ```

   **Explain:**
   - `point in direction 90` = face right
   - `point in direction -90` = face left
   - `next costume` = animate walking
   - `wait 0.1` = slow down animation

3. **Fix flipping issue** (3 min)
   - Problem: Menehune might flip upside down
   - Solution: Set rotation style
   - Select the sprite, look below the stage
   - Click rotation style: **left-right** (middle icon)

4. **Students add movement** (2 min)
   - "Add this code to your menehune"
   - Test with arrow keys
   - Watch the walking animation!

---

### Part 6: Wrap-up & Preview (10 minutes)

**Steps:**

1. **Save projects** (2 min)
   - "Save your project!"

2. **Show and tell** (5 min)
   - "Who wants to show their menehune?"
   - 2-3 quick shares
   - Celebrate creative designs!

3. **Preview next session** (3 min)
   - "Right now, our menehune walks on air!"
   - "Next time, we add GRAVITY"
   - "Your menehune will fall down..."
   - "...unless it's standing on something!"
   - "A hui hou!"

---

## The Code So Far

**On Menehune sprite:**
```
when green flag clicked
go to x: (-200) y: (-100)
forever
    if <key [right arrow] pressed?> then
        change x by (5)
        point in direction (90)
        next costume
    end
    if <key [left arrow] pressed?> then
        change x by (-5)
        point in direction (-90)
        next costume
    end
    wait (0.1) seconds
end
```

**Rotation style:** Left-right only

---

## Key Concepts Introduced

| Concept | Explanation |
|---------|-------------|
| Platformer | Game genre based on running and jumping between platforms |
| Animation Frames | Multiple costumes that create the illusion of movement |
| Rotation Style | How sprite faces different directions |
| Continuous Input | Using "key pressed?" in a forever loop (not "when key pressed") |

---

## Assessment Checklist

- [ ] New project created named "Menehune Mountain"
- [ ] Menehune sprite created (not using default cat)
- [ ] At least 2 costumes for walking animation
- [ ] Left arrow moves left
- [ ] Right arrow moves right
- [ ] Sprite faces the direction of movement
- [ ] Walking animation plays when moving
- [ ] Project is saved

---

## Troubleshooting Guide

| Problem | Solution |
|---------|----------|
| Sprite moves but doesn't animate | Add "next costume" in the movement code |
| Animation too fast | Add or increase "wait" time |
| Sprite flips upside down | Set rotation style to "left-right" |
| Movement too fast/slow | Adjust the "change x by" value |
| Costumes look the same | Make sure leg/arm positions are different |

---

## Differentiation

**For students who finish early:**
- Add more costume frames for smoother animation
- Add a standing/idle costume
- Create a jumping pose costume (for next session)

**For students who need more support:**
- Use a simpler sprite design (stick figure is fine!)
- Focus on movement first, animation second
- Pair with a peer who finished

---

## Hawaiian Vocabulary

| Hawaiian | English |
|----------|---------|
| Menehune | Legendary small people |
| Kukui | Candlenut tree (state tree) |
| Mauna | Mountain |
| Pōhaku | Rock/stone |

---

## Cultural Note for Teachers

The menehune are beloved figures in Hawaiian folklore. Share these details respectfully:
- Many Hawaiians believe menehune were real people
- Some say they were the original inhabitants before Polynesian settlers
- Fishponds attributed to menehune still exist today (like Alekoko Fishpond on Kauai)
- Treat the stories with respect as part of Hawaiian culture

---

## Next Session Preview

**Week 5, Session 2: Gravity!**
- Program realistic falling
- Learn about variables
- Create the ground
- Introduction to velocity
