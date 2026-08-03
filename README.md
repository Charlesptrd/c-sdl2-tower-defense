# SDL2 Tower Defense

*Working title in-game: "Dauphine VS Etudiants"*

A tower defense game written in C with SDL2, built as a university project. The engine handles manual memory management, linked-list based entity tracking, a turn state machine, 2D rendering, and a save/load system — no external game engine involved.

The player defends lanes against waves of enemies by placing towers at strategic positions. The game includes 5 levels of increasing difficulty, including an infinite mode with randomized enemy generation, a save/resume system, and a per-level leaderboard of best scores.

## Features

- 6 tower types with distinct costs and effects
- Per-level enemy wave generation, plus an infinite mode with randomized spawns
- Save / resume an in-progress game
- Top-10 leaderboard per level
- Sprite animations, visual effects (explosions, fire), menu and pause screens

## Requirements

The game requires SDL2 and SDL2_ttf.

**Ubuntu / Debian:**
```
sudo apt install libsdl2-2.0-0 libsdl2-ttf-2.0-0 libsdl2-dev libsdl2-ttf-dev
```

**macOS (Homebrew):**
```
brew install sdl2 sdl2_ttf pkg-config
```

## Build and run

```
make
```

This builds the project and launches `./main.exe`. To build without running:

```
make main.exe
```

To remove the compiled binary:

```
make clean
```

The build uses `pkg-config` to locate SDL2/SDL2_ttf, making it portable between Linux and macOS without hardcoded include paths.

## Project structure

```
main.c            entry point, main game loop
scr/              implementation (entities, towers, projectiles, graphics, save system)
headers/          corresponding declarations
assets/           sprites and images (BMP)
fonts/            fonts used in the UI
niveaux/          per-level configuration and leaderboard files
```

## Technical notes

Assets are stored as uncompressed BMP rather than PNG: this choice was made after running into issues with SDL2_image on the original development environment, since `SDL_LoadBMP` is available natively in SDL2 with no extra dependency.
