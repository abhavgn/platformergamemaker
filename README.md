# Platformer

This is my GameMaker project: a small space-themed platformer built around movement, exploration, and a lot of trial-and-error level design. I wanted to make something that felt like a retro sci-fi adventure, with planets, hazards, power-ups, and a playable progression from title screen to finish.

## Overview

The game follows a simple idea: move through the level, avoid danger, keep momentum, and reach the objective. The project includes:

- side-scrolling platform movement with jumping and basic physics
- sprinting with stamina management
- ladder climbing and environmental interaction
- enemies, hazards, and player death/respawn flow
- checkpoint progression
- power-ups for speed, shields, and jump strength
- multiple rooms for title, story, instructions, gameplay, win, and lose states

## Gameplay

You play as a small explorer moving through a space-themed level filled with obstacles and hazards. The goal is to survive the route, make use of platforms and power-ups, and finish the stage without getting trapped or stuck.

### Controls

- Left / Right Arrow: Move
- Up / Down Arrow: Climb and move through ladders
- Space: Jump
- Shift: Sprint when stamina allows
- M: Mute audio (if enabled in the project UI)

## Features

- custom player movement and collision handling
- stamina-based sprinting with recharge logic
- ladder climbing behavior and platform interaction
- conveyor-style platform support
- collectible power-ups that impact movement
- lives, respawn, and checkpoint-based progression
- win/lose screens and room flow
- a space-driven visual style with planets, stars, and sci-fi objects

## Project Structure

- `Platformer.yyp` — GameMaker project file
- `rooms/` — all room layouts and game flow screens
- `objects/` — player, enemies, pickups, level logic, and UI elements
- `sprites/` — character, hazard, planet, and environment art
- `sounds/` — audio assets used in the game
- `scripts/` — reusable logic and movement helpers
- `fonts/` — custom text styling
- `options/` — project configuration and platform settings

## Requirements

- GameMaker Studio 2 / GameMaker 2024.14 or a compatible version
- a machine capable of opening and running GameMaker projects

## How to Run

1. Open `Platformer.yyp` in GameMaker.
2. Make sure the project loads without missing assets.
3. Press Run / F5 to launch the game.

## Notes

This project is one of my own attempts at building a complete little game from scratch in GameMaker. I focused on making the movement feel decent, adding a visual theme, and getting the game loop working from start to finish. It is still a personal project, and it is best treated like a prototype/learning build that I can keep improving.

## License

This project is currently unlicensed. If you want to use or build on it, reach out first.
