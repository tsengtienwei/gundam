# 小朋友下樓梯 (Project Documentation)

> Last updated: 2026-04-13
> Analysis version: 1.0

---

## 📁 Project Overview

| Item | Details |
|------|---------|
| **Type** | Single-file HTML5 Game |
| **Files** | `index.html` (1000 lines) |
| **Tech Stack** | Pure HTML/CSS/JS, Canvas API, Google Fonts |
| **Status** | Complete, playable game |

---

## 🎮 Game Features

### Core Gameplay

- **Objective**: Descend through 10 floors while collecting coins, defeating enemies, and surviving
- **Controls**:
  - `←` `→` / `A` `D`: Move left/right
  - `↑` / `W` / `Space`: Jump
  - `↓`: Kick enemies (when on ground)

### Game Mechanics

| Feature | Description |
|---------|-------------|
| **Scoring** | Coins (+100), enemies (+100-150), floor bonus (+500), remaining lives bonus |
| **Lives** | 3 lives, hearts displayed in UI |
| **Floor progression** | 10 floors total, procedural generation |
| **Power-ups** | Heart (extra life), Star (invincibility 10s), Clock (time extension) |

### Visual Style

- **Theme**: Retro pixel art aesthetic with "Press Start 2P" font
- **Color palette**: Purple/indigo gradient background (#1a0a2e → #2d1b69), gold accents (#FFD700)
- **Rendering**: Canvas 2D with pixel-art style (image-rendering: pixelated)

### Characters & Entities

1. **Player**: Little girl with dress (24x32px)
   - Walking animation
   - Kicking animation
   - Invincibility flash
   - Star mode glow effect

2. **Enemies**:
   - **Turtle**: Green shell, slower (100 pts)
   - **Crab**: Red body with claws, faster (150 pts)
   - Can be kicked or jumped on

3. **Collectibles**:
   - Gold coins (animated shine)
   - Hearts, Stars, Clocks (power-ups)

4. **Platforms**:
   - Main floor per level (800x20px)
   - Random floating platforms (80-200x16px)
   - Gradient shading with highlight

### Screens

- **Title Screen**: Game title, instructions, "Press Space to Start"
- **Game Over Screen**: Final score display
- **Win Screen**: Congratulations with bonus points

---

## 🔧 Technical Architecture

### Game Loop

```
requestAnimationFrame → update() → draw()
```

### Core Functions

| Function | Purpose |
|----------|---------|
| `startGame()` | Initialize game state, generate first floor |
| `generateFloor(n)` | Procedurally generate platforms, enemies, coins, power-ups |
| `update()` | Process input, physics, collisions, camera, progression |
| `draw()` | Render all game elements to canvas |
| `checkCollision(a, b)` | AABB collision detection |
| `loseLife()` | Handle player death, respawn or game over |
| `spawnXYZParticles()` | Visual effects |

### Physics Constants

```
GRAVITY = 0.5
JUMP_FORCE = -13
MOVE_SPEED = 5
MAX_FALL_SPEED = 15
FLOOR_HEIGHT = 120
TOTAL_FLOORS = 10
```

---

## 📝 Modification Log

> Automatic tracking: See below for hook setup

| Date | Version | Description |
|------|---------|-------------|
| 2026-04-13 | 1.0 | Initial analysis and documentation |

---

## 🔗 Hook Setup (Auto-update)

### Option 1: Git Hooks (Recommended)

If you initialize a git repository, you can use a post-commit hook to auto-update this log:

```bash
# Initialize git
git init
git add .
git commit -m "Initial commit"

# Create post-commit hook
mkdir -p .git/hooks
```

Create `.git/hooks/post-commit`:
```bash
#!/bin/bash
# Auto-update PROJECT.md modification log
date +"%Y-%m-%d" | xargs -I {} sed -i "s/Last updated:.*/Last updated: 2026-04-13{}/" PROJECT.md
```

### Option 2: File Watcher (VS Code Extension)

Install "File Watcher" extension or use approach:

1. **VS Code**: Use `File Watcher` extension
2. **Setup**: Watch `index.html` changes → append to modification log

### Option 3: Manual (Simplest)

Just manually update this log when making changes. Recommended workflow:
1. Make your changes to `index.html`
2. Update the modification log above with date and description

---

## 🚀 Future Enhancements

Possible improvements to consider:
- [ ] Add sound effects / background music
- [ ] Add level persistence (save/load)
- [ ] Add difficulty levels
- [ ] Add mobile touch controls
- [ ] Split into multiple files (CSS, JS separation)
- [ ] Add unit tests for game logic

---

*End of Documentation*