<div align="center">

# 🧱 DX-Ball

**A modern take on the classic brick breaker, written from scratch in C with raylib.**

50 hand-designed levels · 5 themed worlds · 18 animated backgrounds · 5 boss fights · 10 power-ups · music and sound made entirely in code

![Language](https://img.shields.io/badge/language-C99-blue)
![raylib](https://img.shields.io/badge/raylib-5.5-black)
![Platform](https://img.shields.io/badge/platform-Windows-0078D6)
![License](https://img.shields.io/badge/license-MIT-green)

[**⬇ Download for Windows**](https://github.com/argharoy76/DX-Ball/releases/latest) · [**▶ Watch the gameplay video**](DX-Ball_gameplay.mp4)

![Gameplay](screenshots/gameplay.gif)

</div>

---

## About

DX-Ball is our project for the **Structured Programming** course (1st year, 2nd term). We set out to rebuild the brick breaker we grew up playing, using only C and the raylib library, and kept adding to it until it felt like a complete game.

The whole game lives in a single C file, `ball.c`. There are no image or audio files to ship with it: the levels, the backgrounds, the fonts and every sound effect and music track are built into the code itself.

## Features

- **50 levels across 5 worlds:** Neon Classic, Deep Ocean, Volcano, Crystal Caves and Cosmos, each with its own colour palette and music.
- **18 animated backgrounds.** The scenery changes every 5 levels up to level 40, then every single level from 41 to 50, from synthwave skies and deep oceans to black holes, wormholes and a supernova.
- **A boss at the end of every world,** with the level 30 boss shooting back and a final boss on level 50.
- **Difficulty that grows with you.** The ball gets faster, the paddle gets smaller and bricks get tougher as you go.
- **A new mechanic every few levels,** so the game keeps changing:
  - Sand, metal and unbreakable steel bricks
  - Explosive bricks that set off chain reactions
  - Ghost bricks that stay hidden until hit
  - Splitter, healing and shooter bricks
  - Moving rows, descending walls and solar wind that pushes the ball
- **10 power-ups:** wide paddle, tiny paddle, multi-ball, extra life, fast ball, slow ball, catch, laser, fireball and shield.
- **A fair fight every level.** Each level starts with full lives (3, up to 5 with extra-life power-ups), so one bad level never ruins a run.
- **Combo scoring.** Break bricks without touching the paddle to raise your score multiplier up to x5.
- **Saved progress.** Unlocked levels, your high score and audio settings are kept between sessions.
- **Polished UI:** level select, settings, pause menu, credits and particle effects.
- **Fullscreen by default.** The game opens fullscreen at your monitor's resolution and fits any window size, without cropping the play field.
- **Synthesized audio.** All sound effects and the five world themes are generated in code at runtime.

## Screenshots

| Main menu | In game |
|:---:|:---:|
| ![Main menu](screenshots/menu.png) | ![In game](screenshots/gameplay.png) |
| **Worlds** | **More worlds** |
| ![Worlds](screenshots/worlds-1.png) | ![More worlds](screenshots/worlds-2.png) |

### All 18 backgrounds

![All 18 backgrounds](backgrounds_preview.png)

## Controls

| Action | Keys |
|---|---|
| Move paddle | `←` `→`, `A` `D`, or the mouse |
| Launch ball / fire lasers | `Space` or left click |
| Pause | `P` or `Esc` |
| Switch fullscreen / window | `F11` or `Alt` + `Enter` |
| Navigate menus | Arrow keys or `W` `A` `S` `D`, then `Enter` |

## Gameplay video

See the game in action: [DX-Ball_gameplay.mp4](DX-Ball_gameplay.mp4)

## Play it

1. Download `ball.exe` from the [latest release](https://github.com/argharoy76/DX-Ball/releases/latest).
2. Double-click it to play. Nothing else needs to be installed. The game opens fullscreen; press `F11` if you'd rather play in a window.

Windows may show a SmartScreen warning because the game isn't signed. Click **More info**, then **Run anyway**.

## Build from source

You need a C compiler (GCC / MinGW-w64) and [raylib 5.5](https://github.com/raysan5/raylib/releases/tag/5.5).

**Windows (MinGW):**

```bash
gcc ball.c -o ball.exe -std=c99 -O2 -I C:/raylib/raylib/src -L C:/raylib/raylib/src -lraylib -lopengl32 -lgdi32 -lwinmm -mwindows
```

Change the `-I` and `-L` paths to wherever raylib is on your machine. If you use VS Code, the build task in `.vscode/tasks.json` runs this same command with `Ctrl` + `Shift` + `B`.

**Linux:**

```bash
gcc ball.c -o ball -std=c99 -O2 -lraylib -lGL -lm -lpthread -ldl -lrt -lX11
```

## Project structure

```
DX-Ball/
├── ball.c                   # The complete game: levels, logic, rendering and audio
├── screenshots/             # Images and GIF used in this README
├── backgrounds_preview.png  # Every background in one image
├── DX-Ball_gameplay.mp4     # Gameplay video
├── README.md
├── LICENSE                  # MIT License
└── .vscode/tasks.json       # VS Code build task
```

## What we learned

This project was our first big program, and it pushed us well beyond the classroom exercises. Along the way we worked with:

- Structs, enums and arrays to model bricks, balls, power-ups and game states
- A game loop with a state machine for menus, levels and pause
- Collision detection between circles and rectangles, and keeping a fast ball from slipping through bricks
- Splitting a large program into small, focused functions
- Generating sound waves and music from code
- Reading and writing a save file

## Team

| Name | ID |
|---|---|
| **Argha Roy** | 250236 |
| **Naima Alam** | 250204 |

You can also find us in the game under **Settings → Credits**.

Thanks to our course teacher for the guidance and feedback throughout the project.

## Acknowledgements

- [raylib](https://www.raylib.com/) by Ramon Santamaria, the library that made this possible
- [Poppins](https://fonts.google.com/specimen/Poppins), the font used in the game's interface
- The original **DX-Ball**, which inspired this project

## License

This project is released under the [MIT License](LICENSE).
