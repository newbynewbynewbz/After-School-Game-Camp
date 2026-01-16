# Scratch Quick Reference Guide

A handy reference for students and teachers in the Game Camp program.

---

## The Scratch Interface

```
┌─────────────────────────────────────────────────────────────┐
│  [File] [Edit] [Tutorials]              [Username]          │
├─────────────────────────────────────────────────────────────┤
│                                          ┌────────────────┐ │
│  ┌─────────────┐  ┌──────────────────┐  │                │ │
│  │             │  │                  │  │    STAGE       │ │
│  │   BLOCK     │  │      CODE        │  │   (preview)    │ │
│  │  PALETTE    │  │      AREA        │  │                │ │
│  │             │  │                  │  │                │ │
│  │  (colors)   │  │  (drag blocks    │  ├────────────────┤ │
│  │             │  │   here)          │  │ Sprite Area    │ │
│  │             │  │                  │  │ [+] add sprite │ │
│  └─────────────┘  └──────────────────┘  └────────────────┘ │
│  [Code] [Costumes] [Sounds]                                 │
└─────────────────────────────────────────────────────────────┘
```

---

## Block Categories

| Color | Category | What It Does |
|-------|----------|--------------|
| 🔵 Blue | Motion | Move and turn sprites |
| 🟣 Purple | Looks | Change appearance, say things |
| 🔊 Pink | Sound | Play sounds and music |
| 🟡 Yellow | Events | Trigger actions (when key pressed, etc.) |
| 🟠 Orange | Control | Loops, conditionals, cloning |
| 🔵 Light Blue | Sensing | Detect touches, keys, mouse |
| 🟢 Green | Operators | Math and logic |
| 🟠 Dark Orange | Variables | Store and track values |
| 🟤 Brown | My Blocks | Custom blocks you create |

---

## Essential Blocks

### Motion (Blue)
```
move (10) steps           - Move forward
turn ↻ (15) degrees       - Turn clockwise
turn ↺ (15) degrees       - Turn counter-clockwise
go to x: (0) y: (0)       - Jump to position
glide (1) secs to x: y:   - Smooth movement
change x by (10)          - Move horizontally
change y by (10)          - Move vertically
point in direction (90)   - Face a direction
set rotation style [...]   - How sprite rotates
```

### Looks (Purple)
```
say [Hello!] for (2) secs - Speech bubble
think [Hmm...] for (2) secs - Thought bubble
show                      - Make sprite visible
hide                      - Make sprite invisible
switch costume to [...]   - Change costume
next costume              - Go to next costume
switch backdrop to [...]  - Change background
change [color] effect by  - Visual effects
set size to (100)%        - Change size
```

### Sound (Pink)
```
play sound [...] until done - Play and wait
start sound [...]           - Play in background
stop all sounds             - Silence everything
```

### Events (Yellow)
```
when 🏴 clicked           - Start of program
when [space] key pressed  - Keyboard trigger
when this sprite clicked  - Click trigger
when backdrop switches to - Backdrop trigger
when I receive [message]  - Message trigger
broadcast [message]       - Send message
```

### Control (Orange)
```
wait (1) seconds          - Pause
repeat (10)               - Loop set times
forever                   - Loop forever
if <> then                - Conditional
if <> then / else         - Two-way conditional
wait until <>             - Pause until true
repeat until <>           - Loop until true
stop [all]                - End scripts
create clone of [myself]  - Make a copy
delete this clone         - Remove clone
when I start as a clone   - Clone behavior
```

### Sensing (Light Blue)
```
touching [...]?           - Is touching sprite?
touching color [...]?     - Is touching color?
key [...] pressed?        - Is key down?
mouse down?               - Is mouse clicked?
(x position)              - Current x coordinate
(y position)              - Current y coordinate
(timer)                   - Time since start
reset timer               - Reset to 0
```

### Operators (Green)
```
(...) + (...)             - Addition
(...) - (...)             - Subtraction
(...) * (...)             - Multiplication
(...) / (...)             - Division
pick random (1) to (10)   - Random number
<(...) > (...)>           - Greater than
<(...) < (...)>           - Less than
<(...) = (...)>           - Equal to
<<> and <>>               - Both true
<<> or <>>                - Either true
<not <>>                  - Opposite
```

### Variables (Dark Orange)
```
set [variable] to (0)     - Set value
change [variable] by (1)  - Add to value
show variable [...]       - Display on stage
hide variable [...]       - Hide from stage
```

---

## Common Code Patterns

### Four-Direction Movement
```
forever
    if <key [right arrow] pressed?> then
        change x by (10)
    end
    if <key [left arrow] pressed?> then
        change x by (-10)
    end
    if <key [up arrow] pressed?> then
        change y by (10)
    end
    if <key [down arrow] pressed?> then
        change y by (-10)
    end
end
```

### Simple Gravity
```
when green flag clicked
set [yVelocity] to [0]
forever
    change [yVelocity] by (-1)
    change y by (yVelocity)
    if <touching color [ground]?> then
        set [yVelocity] to [0]
    end
end
```

### Basic Jump
```
if <<key [up arrow] pressed?> and <touching color [ground]?>> then
    set [yVelocity] to [12]
end
```

### Clone Spawning
```
when green flag clicked
hide
forever
    wait (2) seconds
    create clone of [myself]
end

when I start as a clone
show
// clone behavior here
delete this clone
```

### Collision Detection
```
if <touching [Enemy]?> then
    // what happens on collision
end
```

---

## Keyboard Reference

| Key | Scratch Name |
|-----|--------------|
| Space | space |
| Arrow keys | up arrow, down arrow, left arrow, right arrow |
| Letters | a, b, c, ... z |
| Numbers | 0, 1, 2, ... 9 |

---

## Coordinate System

```
              y = 180 (top)
                   │
                   │
   x = -240 ───────┼─────── x = 240
   (left)          │        (right)
                   │
              y = -180 (bottom)

   Center: x = 0, y = 0
```

---

## Direction Values

```
        0°
        ↑
        │
 -90° ←─┼─→ 90°
  (or 270°)
        │
        ↓
       180°
```

---

## Saving Your Work

- **Auto-save:** Scratch saves automatically when online
- **Manual save:** File → Save now
- **Download:** File → Save to your computer (.sb3 file)
- **Find your projects:** Click username → My Stuff

---

## Tips for Success

1. **Save often** - Don't lose your work!
2. **Test frequently** - Run your code to catch bugs early
3. **Read error messages** - They help you fix problems
4. **Use comments** - Right-click → Add comment
5. **Name your sprites** - Helps keep organized
6. **Start simple** - Add complexity gradually

---

## Shortcuts

| Action | Shortcut |
|--------|----------|
| Run program | Click green flag |
| Stop program | Click red stop sign |
| Duplicate block | Alt + drag |
| Delete block | Drag to block palette |
| Undo | Ctrl + Z |
| Redo | Ctrl + Shift + Z |

---

**Need more help?**
- Scratch Tutorials: Click "Tutorials" in Scratch
- Scratch Wiki: en.scratch-wiki.info
- Ask your teacher!
