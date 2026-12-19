# Guard-of-Greece

A 2D platformer built with Java, libGDX, and Box2D as a university game project.

## Features

- Single-player and local 2-player modes
- Box2D physics with Tiled (`.tmx`) level maps
- Collectible coins, enemies, and bow/arrow power-ups
- Persistent highscore tracking (`assets/highscores.sav`)

## Structure

- `core/` - game loop, Box2D physics, entities, input/save handlers, and game states (`Menu`, `Play`, `Score`, `GameOver`)
- `desktop/` - LWJGL3 desktop launcher
- `assets/` - sprites, fonts, Tiled maps, and highscore data

## Controls

| Action | Player 1 | Player 2 |
| --- | --- | --- |
| Move Left / Right | `A` / `D` | `Left` / `Right` |
| Jump | `Space` | `Numpad 0` |
| Shoot Arrow (with power-up) | `Left Shift` | `Up` |

## Setup & Usage

Requires a JDK (Java 8+). The Gradle wrapper is included.

```bash
git clone https://github.com/Asujiro/Guard-of-Greece.git
cd Guard-of-Greece
./gradlew desktop:run
```

On Windows:

```powershell
.\gradlew.bat desktop:run
```

To build a runnable JAR:

```bash
./gradlew desktop:dist
```
