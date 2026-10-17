# Platformer

Platformer is a space-themed GameMaker game about crossing a hazardous planetary route. Run, jump, climb, and use power-ups to reach the end while avoiding enemies and other dangers.

## Overview

The project includes a playable game flow with:

- title, story, and instructions screens
- a platforming level with enemies, hazards, ladders, and moving environments
- stamina-based sprinting and collectible power-ups
- lives, checkpoints, and respawning
- win and lose screens
- background music with an in-game mute button

## Gameplay

Guide the explorer through the level, using platforms and ladders to navigate around hazards. Collect power-ups, activate them when useful, and make it to the objective. Checkpoints update where you return after taking damage.

### Core mechanics

- Sprinting uses stamina, which recharges while you are not sprinting.
- A shield grants temporary protection, a jump boost increases jump strength, and a speed boost increases movement speed.
- Touching an enemy or falling out of the level costs a life.
- Checkpoints set the player's respawn position.
- Losing all lives sends the player to the lose screen.

## Controls

- Left / Right Arrow Keys: Move
- Up / Down Arrow Keys: Climb ladders
- Space: Jump
- Shift: Sprint while stamina allows
- X: Activate a collected jump power-up
- Z: Activate a collected shield power-up
- C: Activate a collected speed power-up
- Mouse Click: Use the on-screen mute button

## Features

- Space-themed environments with planets, stars, and sci-fi objects
- Custom platform movement, jumping, and ladder climbing
- Stamina-based sprinting
- Conveyor platforms and environmental hazards
- Collectible shield, jump, and speed power-ups
- Checkpoint-based respawning and a life system
- Title, story, instructions, win, and lose screens
- Background music with an on-screen mute control

## Project structure

- `Platformer.yyp` — GameMaker project file
- `objects/` — player, enemies, hazards, power-ups, and game logic
- `rooms/` — title, story, instructions, gameplay, win, and lose screens
- `sprites/` — characters, planets, hazards, platforms, and interface art
- `sounds/` — music and audio assets
- `scripts/` — reusable game logic
- `fonts/` — custom font resources
- `options/` — project configuration and platform settings

## How to run

1. Open `Platformer.yyp` in GameMaker (the project was saved with GameMaker 2024.14).
2. Wait for the project assets to load.
3. Press Run or F5 to launch the game.

## Notes

This is a personal GameMaker project focused on a complete platforming loop, movement mechanics, and a retro sci-fi setting. It is designed for desktop play.

## Credits

The project brings together its GameMaker object logic, room layouts, sprites, and audio to create the game's space-themed platforming experience.

## License

This project is currently unlicensed. If you want to use or build on it, reach out first.
