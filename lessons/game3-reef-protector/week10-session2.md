# Week 10, Session 2: Defeating Enemies

## Session Overview

| Item | Details |
|------|---------|
| **Game** | Reef Protector |
| **Week** | 10 of 12 (Week 2 of Game 3) |
| **Session** | 20 of 24 |
| **Duration** | 1 hour 30 minutes |
| **Goal** | Program projectiles to destroy enemies and earn points |

---

## Learning Objectives

By the end of this session, students will be able to:
1. Detect collision between clones
2. Destroy enemies when hit by projectiles
3. Create and update a score system
4. Add visual and audio feedback for destroying enemies
5. Understand clone-to-clone interaction

---

## Reasoning

Combat feedback is essential to satisfying gameplay. When a player shoots an enemy, they need to KNOW it worked—through visual effects, sounds, and score changes. This session ties together all the combat mechanics and introduces clone-to-clone collision, a slightly advanced concept.

---

## Materials Needed

- [ ] Chromebooks for each student
- [ ] Projector/screen for demonstrations

---

## Session Timeline

| Time | Activity | Duration |
|------|----------|----------|
| 0:00 | Warm-up & System Check | 10 min |
| 0:10 | Clone-to-Clone Collision | 15 min |
| 0:25 | Programming Enemy Defeat | 25 min |
| 0:50 | Score System | 15 min |
| 1:05 | Effects and Polish | 15 min |
| 1:20 | Wrap-up | 10 min |

---

## Detailed Lesson Plan

### Part 1: Warm-up & System Check (10 minutes)

**Goal:** Verify shooting and enemies work

**Steps:**

1. **Open and test** (5 min)
   - "Aloha! Test your game"
   - "Can you move and shoot?"
   - "Do enemies spawn and move down?"

2. **Identify the missing piece** (5 min)
   - "Shoot at an enemy. What happens?"
   - Nothing! Bubbles pass through enemies
   - "Today we fix that!"
   - "Bubbles will destroy enemies and earn points!"

---

### Part 2: Clone-to-Clone Collision (15 minutes)

**Goal:** Understand how clones can detect each other

**Steps:**

1. **The challenge** (5 min)
   - "Both bubbles and enemies are CLONES"
   - "We need clones to detect each other"
   - "This is tricky because 'touching Bubble' checks ALL bubbles"
   - "But actually... that's what we want!"

2. **Touching detection with clones** (5 min)
   - "When an enemy clone checks 'touching Bubble'..."
   - "It returns TRUE if touching ANY bubble clone"
   - "That's perfect for our game!"
   - "Each enemy checks if any bullet is hitting it"

3. **Plan the logic** (5 min)
   - On whiteboard:
   ```
   ENEMY clone:
   If touching Bubble → I'm hit!
       → Add points
       → Play sound
       → Delete myself

   BUBBLE clone:
   If touching Starfish → I hit something!
       → Delete myself (bullet disappears)
   ```

---

### Part 3: Programming Enemy Defeat (25 minutes)

**Goal:** Make enemies destroyable

**Steps:**

1. **Update Bubble clone** (8 min)
   - Modify Bubble's clone behavior:
   ```
   when I start as a clone
   show
   go to [Manta]
   repeat until <<(y position) > (180)> or <touching [Starfish]?>>
       change y by (10)
   end
   delete this clone
   ```

   **Explain:**
   - Now the bubble also stops if it touches an enemy
   - It deletes itself (disappears after hitting)

2. **Update Starfish clone** (10 min)
   - Modify Starfish's clone behavior:
   ```
   when I start as a clone
   show
   go to x: (pick random (-200) to (200)) y: (180)
   repeat until <<(y position) < (-170)> or <touching [Bubble]?>>
       change y by (-3)
       wait (0.05) seconds
   end
   // Check WHY we stopped
   if <touching [Bubble]?> then
       // We got hit!
       change [Score] by (10)
       play sound [pop]
   end
   delete this clone
   ```

   **Explain:**
   - Enemy moves until reaching bottom OR getting hit
   - If hit by bubble, add points and play sound
   - Either way, delete the clone

3. **Test the combat!** (7 min)
   - Click green flag
   - Shoot at enemies
   - Do they disappear?
   - Do bubbles disappear on hit?
   - "You're defeating enemies!"

---

### Part 4: Score System (15 minutes)

**Goal:** Track and display score

**Steps:**

1. **Create Score variable** (3 min)
   - Variables → Make a Variable → "Score"
   - Check box to display on stage
   - Drag to top corner

2. **Initialize score** (5 min)
   - On **Manta** sprite:
   ```
   when green flag clicked
   set [Score] to [0]
   // ... rest of existing code
   ```

3. **Verify score increases** (5 min)
   - Test the game
   - Defeat an enemy
   - Score should go up by 10!
   - "You're earning points!"

4. **Point values** (2 min)
   - "Different enemies could be worth different points"
   - Starfish: 10 points
   - Algae (if you have it): 5 points
   - "Bigger/harder enemies = more points"

---

### Part 5: Effects and Polish (15 minutes)

**Goal:** Add satisfying feedback

**Steps:**

1. **Add defeat sound** (5 min)
   - On Starfish sprite
   - Go to Sounds tab → Choose a Sound
   - Pick something satisfying: "Pop", "Boing", "Bite"
   - Make sure sound plays in the "if touching Bubble" section

2. **Visual effect on defeat** (7 min)
   - Update enemy defeat:
   ```
   if <touching [Bubble]?> then
       change [Score] by (10)
       play sound [pop]
       // Quick visual effect
       repeat (3)
           change [ghost] effect by (30)
           change size by (-10)
       end
   end
   delete this clone
   ```
   - Enemy fades and shrinks when defeated!

3. **Test the effects** (3 min)
   - "Does defeating enemies feel satisfying now?"
   - Sound + visual + score = JUICY!

---

### Part 6: Wrap-up (10 minutes)

**Steps:**

1. **Save projects** (2 min)

2. **High score challenge** (5 min)
   - "Who can get the highest score in 30 seconds?"
   - Quick play session
   - Share high scores

3. **Preview** (3 min)
   - "We can defeat enemies and score points..."
   - "But what happens if enemies reach the reef?"
   - "Next session: REEF HEALTH!"
   - "We'll add consequences for missed enemies"
   - "And GAME OVER if the reef is destroyed!"
   - "A hui hou!"

---

## The Code

**On Bubble sprite (updated):**
```
when I start as a clone
show
go to [Manta]
repeat until <<(y position) > (180)> or <touching [Starfish]?>>
    change y by (10)
end
delete this clone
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
    repeat (3)
        change [ghost] effect by (30)
        change size by (-10)
    end
end
delete this clone
```

**On Manta sprite (addition):**
```
when green flag clicked
set [Score] to [0]
// ... rest of existing code
```

---

## Key Concepts Introduced

| Concept | Explanation |
|---------|-------------|
| Clone Collision | Detecting when clones touch each other |
| Combat Feedback | Visual and audio response to actions |
| Score Tracking | Recording points for achievements |
| Game Feel | Making actions feel satisfying |

---

## Assessment Checklist

- [ ] Bubbles detect touching enemies
- [ ] Bubbles disappear on hit
- [ ] Enemies disappear when hit
- [ ] Score increases when defeating enemies
- [ ] Sound plays on enemy defeat
- [ ] Visual effect on enemy defeat
- [ ] Project is saved

---

## Troubleshooting Guide

| Problem | Solution |
|---------|----------|
| Bubbles don't hit enemies | Check bubble's repeat until includes "or touching Starfish" |
| Enemies don't disappear | Check enemy's repeat until includes "or touching Bubble" |
| Score doesn't change | Check Score variable exists and is "for all sprites" |
| No sound | Check sound is added to sprite and plays in correct if block |
| Effects look wrong | Check ghost/size effects are before delete |

---

## Differentiation

**For students who finish early:**
- Add different point values for different enemies
- Create combo system (quick kills = bonus points)
- Add bullet hit effect (small splash)

**For students who need more support:**
- Skip visual effects, focus on collision
- Use exact code from demonstration
- Test each piece before combining

---

## Next Session Preview

**Week 11, Session 1: Reef Health System**
- Create health/damage system
- Enemies that reach reef cause damage
- Health bar display
- Game Over when health depleted
