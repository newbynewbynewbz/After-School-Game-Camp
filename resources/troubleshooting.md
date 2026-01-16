# Troubleshooting Guide

Common problems and solutions for Game Camp.

---

## Login & Account Issues

### Can't log in to Scratch

**Symptoms:** Login fails, "wrong password" error

**Solutions:**
1. Check CAPS LOCK is off
2. Verify username is spelled correctly
3. Try the password again slowly
4. Clear browser cache and try again
5. Use "Forgot your password?" if needed
6. Contact teacher for password reset

### Lost project / Can't find my work

**Symptoms:** Project not showing in "My Stuff"

**Solutions:**
1. Make sure you're logged in (check username top-right)
2. Click username → My Stuff
3. Scroll down—might not be at top
4. Check "Trash" in My Stuff
5. If saved to computer, File → Load from your computer

---

## Movement Problems

### Sprite doesn't move at all

**Check:**
- Is the code connected to a "when" block (like "when green flag clicked")?
- Did you click the green flag to start?
- Is there a forever loop around the movement code?
- Is the sprite hidden? (Use "show" block)

**Fix Example:**
```
// Wrong - code floating alone
if <key [right arrow] pressed?> then
    change x by (10)
end

// Right - connected and in a loop
when green flag clicked
forever
    if <key [right arrow] pressed?> then
        change x by (10)
    end
end
```

### Sprite moves in wrong direction

**Cause:** Using wrong variable (x vs y) or wrong sign (+ vs -)

**Quick Reference:**
- `change x by (positive)` = Move RIGHT
- `change x by (negative)` = Move LEFT
- `change y by (positive)` = Move UP
- `change y by (negative)` = Move DOWN

### Sprite moves too fast or too slow

**Fix:** Change the number in "change x/y by"
- Smaller number = slower (try 3-5)
- Larger number = faster (try 10-15)

### Sprite leaves the screen

**Fix:** Add boundary checking:
```
if <(x position) > (230)> then
    set x to (230)
end
if <(x position) < (-230)> then
    set x to (-230)
end
```

---

## Collision Detection Problems

### "Touching" doesn't work

**Check:**
- Correct sprite name in the "touching" block?
- Sprites are visible (not hidden)?
- Sprites actually overlap on stage?

**Test:** Check the checkbox next to "touching [sprite]?" to see true/false

### "Touching color" doesn't work

**Cause:** Color doesn't match exactly

**Fix:**
1. Click the color square in the block
2. Click the eyedropper tool
3. Click directly on the color you want to detect
4. Make sure you're clicking the EXACT color

### Collision triggers multiple times

**Fix:** Add a wait or flag to prevent repeating:
```
if <touching [Enemy]?> then
    // do something
    wait (0.5) seconds  // brief pause
end
```

---

## Gravity & Jumping Problems

### Sprite falls through the ground

**Check:**
- Ground color matches the "touching color" block?
- Ground detection code is in the forever loop?
- yVelocity is being set to 0 when touching ground?

**Fix:**
```
if <touching color [ground]?> then
    set [yVelocity] to [0]
    change y by (1)  // pop up slightly
end
```

### Can't jump / Jump doesn't work

**Check:**
- Are you checking "onGround" variable before allowing jump?
- Is onGround being set to 1 when touching ground?

**Fix:**
```
// Ground detection must set onGround to 1
if <touching color [ground]?> then
    set [yVelocity] to [0]
    set [onGround] to [1]
else
    set [onGround] to [0]
end

// Jump must check onGround
if <<key [up arrow] pressed?> and <(onGround) = [1]>> then
    set [yVelocity] to [12]
end
```

### Double jump / Flying

**Cause:** Can jump while in the air

**Fix:** Make sure onGround is set to 0 when NOT touching ground (see above)

### Sprite bounces on ground

**Cause:** Gravity keeps pulling down even when on ground

**Fix:** Set yVelocity to 0 when touching ground

---

## Cloning Problems

### Clones don't appear

**Check:**
- Original sprite is hidden at start?
- Clone behavior has "show" block?
- "create clone of [myself]" is being called?

**Fix:**
```
when green flag clicked
hide  // original stays hidden

when I start as a clone
show  // clones become visible
```

### Too many clones / Game slows down

**Cause:** Clones not being deleted, or creating too fast

**Fix:**
1. Add "delete this clone" when clone is done
2. Increase wait time between creating clones
3. Limit total number of clones

### Clones appear in wrong position

**Fix:** Add "go to" right after "when I start as a clone":
```
when I start as a clone
go to [Manta]  // or specific x/y coordinates
show
```

---

## Variable Problems

### Variable doesn't display on screen

**Fix:** Go to Variables category, check the checkbox next to the variable name

### Variable doesn't change

**Check:**
- Using "change [var] by" or "set [var] to"?
- Is the code actually running (is it inside a triggered block)?
- Right variable name selected in dropdown?

### Score doesn't reset

**Fix:** Add reset at the beginning:
```
when green flag clicked
set [Score] to [0]
```

---

## Sound Problems

### No sound plays

**Check:**
1. Chromebook volume (click volume icon)
2. Headphones connected properly?
3. Sound added to the sprite (Sounds tab)?
4. Correct sound name in block?

### Sound plays at wrong time

**Fix:** Move the "play sound" block to the correct location in your code

### Sound plays multiple times

**Fix:** Use "play sound until done" to wait, or add a flag to prevent repeats

---

## Backdrop & Costume Problems

### Wrong backdrop showing

**Check:**
- Backdrop name matches what's in the "switch backdrop to" block?
- The switch backdrop code is running?

### Can't switch backdrops with space bar

**Fix:** Add code to the STAGE (not a sprite):
```
// On Stage
when [space] key pressed
if <(backdrop [name]) = [Title]> then
    switch backdrop to [Game]
end
```

### Sprite faces wrong direction

**Fix:** Set rotation style:
- Click on sprite
- Below the stage, click rotation style icons
- Choose "left-right" for most games

---

## Game Flow Problems

### Game starts immediately (skips title screen)

**Fix:**
1. Set backdrop to Title at green flag
2. Hide game sprites at green flag
3. Only start game when space pressed and backdrop is Title

### Can't restart / Play again

**Fix:** Make sure green flag resets EVERYTHING:
- Variables (Score, Health, etc.)
- Sprite positions
- Backdrop
- Visibility (hide/show)

### Enemies spawn during title screen

**Fix:** Move enemy spawning to "when I receive [Start Game]" instead of "when green flag clicked"

---

## Browser & Technical Issues

### Scratch won't load

**Try:**
1. Refresh the page
2. Check internet connection
3. Clear browser cache
4. Try different browser
5. Restart Chromebook

### Project won't save

**Try:**
1. Check internet connection
2. File → Save now (manual save)
3. File → Save to your computer (backup)
4. Log out and log in again

### Scratch is running slowly

**Causes:**
- Too many clones
- Too many sprites
- Complex graphics
- Browser memory issues

**Fixes:**
1. Delete unnecessary sprites
2. Make sure clones are deleted when done
3. Close other browser tabs
4. Restart browser

---

## Quick Debugging Checklist

When something doesn't work:

1. ☐ Is the code connected to a "when" block?
2. ☐ Did you click the green flag?
3. ☐ Is there a forever loop (if needed)?
4. ☐ Are sprite/variable names spelled correctly?
5. ☐ Is the sprite visible?
6. ☐ Is the code on the RIGHT sprite?
7. ☐ Did you save your project recently?

---

## Getting Help

1. **Re-read the lesson plan** - Steps might be there
2. **Ask a neighbor** - They might have had the same problem
3. **Check this guide** - Common issues are here
4. **Ask the teacher** - That's what they're here for!

**Remember:** Everyone makes mistakes. Debugging is a skill. You're learning! 💪
