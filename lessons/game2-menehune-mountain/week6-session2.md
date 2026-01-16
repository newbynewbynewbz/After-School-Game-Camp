# Week 6, Session 2: Building Platforms

## Session Overview

| Item | Details |
|------|---------|
| **Game** | Menehune Mountain |
| **Week** | 6 of 12 (Week 2 of Game 2) |
| **Session** | 12 of 24 |
| **Duration** | 1 hour 30 minutes |
| **Goal** | Create platforms for the menehune to jump on |

---

## Learning Objectives

By the end of this session, students will be able to:
1. Create platform sprites
2. Use the same color for ground detection on platforms
3. Design a level layout with multiple platforms
4. Understand level design principles (progression, challenge)
5. Test and adjust platform placement

---

## Reasoning

Platforms are what make a platformer! This session transforms the flat ground into an interesting vertical environment. Students learn basic level design—how to place platforms to create fun, achievable challenges. Good level design is crucial to player enjoyment.

---

## Materials Needed

- [ ] Chromebooks for each student
- [ ] Projector/screen for demonstrations
- [ ] Graph paper for level sketching (optional)
- [ ] Images of Hawaiian volcanic landscapes (optional)

---

## Session Timeline

| Time | Activity | Duration |
|------|----------|----------|
| 0:00 | Warm-up & Jump Check | 10 min |
| 0:10 | Level Design Basics | 10 min |
| 0:20 | Creating Platform Sprites | 20 min |
| 0:40 | Making Platforms Work | 20 min |
| 1:00 | Building Your Level | 20 min |
| 1:20 | Wrap-up | 10 min |

---

## Detailed Lesson Plan

### Part 1: Warm-up & Jump Check (10 minutes)

**Goal:** Verify jumping works

**Steps:**

1. **Open and test** (5 min)
   - "Aloha! Open your Menehune Mountain project"
   - "Test: Can you walk, jump, and land?"
   - Help anyone with issues

2. **The next challenge** (5 min)
   - "Right now we just have flat ground"
   - "But this is MENEHUNE MOUNTAIN!"
   - "We need to climb UP"
   - "We need PLATFORMS!"

---

### Part 2: Level Design Basics (10 minutes)

**Goal:** Understand good level design

**Steps:**

1. **What makes a good platformer level?** (5 min)
   - "Think about your favorite platformer levels..."
   - Key principles:
     - **Teach the player:** Start easy, get harder
     - **Clear path:** Player should know where to go
     - **Fair challenge:** Hard but not impossible
     - **Interesting:** Variety in platform heights and gaps

2. **Sketch the mountain** (5 min)
   - On whiteboard, draw a simple level:
   ```
                    [TOP - Goal!]
                   /
              [Platform]
             /
        [Platform]
       /
   [Ground - Start]
   ```
   - "We start at the bottom"
   - "Jump up platforms to reach the top"
   - "That's our mountain to climb!"

---

### Part 3: Creating Platform Sprites (20 minutes)

**Goal:** Create reusable platform sprites

**Steps:**

1. **Create a platform sprite** (8 min)
   - Click **Paint** to create new sprite
   - Name it "Platform"

   **Drawing the platform:**
   - Use the **Rectangle** tool
   - Draw a wide, flat rectangle
   - **IMPORTANT:** Use the SAME color as your ground!
   - This way, our ground detection code works on platforms too

   **Hawaiian style:**
   - Make it look like volcanic rock (brown/gray)
   - Or a wooden plank
   - Or a large leaf

2. **Size appropriately** (4 min)
   - Platform should be wide enough to land on
   - About 80-120 width, 15-25 height
   - Adjust size property if needed

3. **Duplicate platforms** (5 min)
   - Right-click the Platform sprite → Duplicate
   - Make 3-4 platform copies
   - Name them: Platform2, Platform3, etc.
   - Or: Keep one platform and position carefully

4. **Position platforms** (3 min)
   - Drag platforms to different positions on the stage
   - Create a staircase-like pattern going up
   - Leave gaps that require jumping

---

### Part 4: Making Platforms Work (20 minutes)

**Goal:** Ensure menehune can stand on platforms

**Steps:**

1. **Why it should work** (3 min)
   - "Remember our ground detection?"
   - "It looks for a specific COLOR"
   - "If our platforms are the SAME color..."
   - "The menehune will stand on them too!"

2. **Test it** (5 min)
   - Click green flag
   - Try to jump onto a platform
   - Does the menehune land and stay?
   - If yes: Great! Color matching worked!
   - If no: We need to fix the color

3. **Troubleshoot color issues** (7 min)
   - If platforms don't work:
     - Select the Platform sprite
     - Go to Costumes tab
     - Use the **Eyedropper** to check the color
     - Compare to ground color
     - Make them match exactly!

   - Alternative: Use "touching sprite" instead of color
   ```
   if <<touching color [ground]?> or <touching [Platform]?>> then
   ```

4. **Test thoroughly** (5 min)
   - Jump on every platform
   - Make sure you can land on all of them
   - Walk off platforms—do you fall?
   - Jump from platform to platform

---

### Part 5: Building Your Level (20 minutes)

**Goal:** Design a complete level

**Steps:**

1. **Update the backdrop** (5 min)
   - Click Stage → Backdrops
   - Edit to look like a mountain scene:
     - Sky at the top (blue)
     - Mountain slopes (brown/gray)
     - Keep ground at bottom
   - Make it look like you're climbing a volcano!

2. **Level design time** (12 min)
   - "Design your mountain level!"

   **Guidelines:**
   - Place 4-6 platforms
   - Make them reachable (test each jump!)
   - Create a path upward
   - The highest platform = the goal (for now)

   **Tips:**
   - First platform: Easy to reach from ground
   - Gradually increase difficulty
   - Some platforms can be optional (bonuses)
   - Leave room for collectibles (next week!)

3. **Peer testing** (3 min)
   - "Have your neighbor test your level"
   - "Can they reach the top?"
   - "Is it too easy or too hard?"
   - Adjust based on feedback

---

### Part 6: Wrap-up (10 minutes)

**Steps:**

1. **Save projects** (2 min)

2. **Level showcase** (5 min)
   - "Who has a cool level to show?"
   - 2-3 quick demonstrations
   - Discuss what makes them fun

3. **Preview** (3 min)
   - "Now we can climb the mountain!"
   - "Next week: COLLECTIBLES!"
   - "We'll add kukui nuts to collect"
   - "And a SCORE to track them!"
   - "A hui hou!"

---

## The Code (Mostly Unchanged)

Platform detection should work automatically if colors match. If using sprite detection:

```
// Ground AND platform detection
if <<touching color [ground]?> or <touching [Platform]?> or <touching [Platform2]?>> then
    set [yVelocity] to [0]
    change y by (1)
    set [onGround] to [1]
else
    set [onGround] to [0]
end
```

---

## Level Design Tips for Students

**DO:**
- Make the first jump easy
- Test every jump yourself
- Give the player room to land
- Make the path clear (where do I go?)

**DON'T:**
- Make impossible jumps
- Put platforms too close together
- Make everything the same height
- Forget to test!

---

## Assessment Checklist

- [ ] At least 4 platforms created
- [ ] Platforms use ground-matching color
- [ ] Menehune can land on all platforms
- [ ] Level has clear upward progression
- [ ] Level is challenging but completable
- [ ] Backdrop suggests mountain setting
- [ ] Project is saved

---

## Troubleshooting Guide

| Problem | Solution |
|---------|----------|
| Can't stand on platforms | Check platform color matches ground color exactly |
| Fall through platforms | Color might be slightly off; use eyedropper to verify |
| Jump doesn't reach platform | Lower the platform or increase jump velocity |
| Platforms are too cluttered | Space them out more; less is often more |
| Player gets confused | Create a clearer visual path upward |

---

## Differentiation

**For students who finish early:**
- Add more platforms for alternate routes
- Create a "secret" platform path
- Add decorative elements (plants, rocks)
- Start thinking about hazards

**For students who need more support:**
- Use fewer platforms (3-4)
- Make jumps very achievable
- Provide a level layout template to follow
- Pair with a peer for testing

---

## Hawaiian Environment Ideas

Platforms could be styled as:
- Volcanic rock ledges (pōhaku)
- Giant fern fronds
- Lava tubes
- Wooden walkways
- Large leaves (kalo/taro leaves)

Backdrop elements:
- Volcanic cone in background
- Native plants ('ōhi'a lehua)
- Clouds or steam
- Ocean in the distance

---

## Next Session Preview

**Week 7, Session 1: Collecting Kukui Nuts**
- Add collectible items
- Create a scoring system
- Introduction to cloning
- Making items disappear when collected
