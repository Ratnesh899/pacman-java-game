# Pac-Man Java Game

A classic Pac-Man game built with Java Swing.

## How to Run

Compile and run using VS Code (Java Extension Pack) or manually:

```bash
javac -d bin src/App.java src/PacMan.java
java -cp bin App
```

## Controls

| Key | Action |
|---|---|
| Arrow Up | Move Up |
| Arrow Down | Move Down |
| Arrow Left | Move Left |
| Arrow Right | Move Right |
| Any Key (on Game Over) | Restart Game |

## Features

- Tile-based maze (21×19 grid) with walls, food dots, and ghosts
- 4 unique ghost sprites (blue, orange, pink, red) with random movement
- Score tracking (+10 per food dot) and lives system (3 lives)
- Collision detection with wall bouncing and ghost avoidance
- Game-over state with restart capability

## Project Structure

```
├── src/
│   ├── App.java          # Entry point (JFrame setup)
│   ├── PacMan.java       # Game logic, rendering, input handling
│   └── *.png             # Sprite images (wall, ghosts, pacman)
└── bin/                  # Compiled output
```

## Assets

All sprites are 32×32 PNG images: wall tiles, Pac-Man facing 4 directions, 4 colored ghost variants, and a scared ghost sprite.
