# Project Overview and Goals

## Project Overview
The goal of this project is to build a working text adventure game using clean code structure and scalable architecture.

The player will:
- Wake up alone in a forest clearing with no memory of how they arrived
- Move tile by tile through connected rooms using typed commands or arrow keys
- Collect items like a machete, lantern, raft, and climbing gear
- Use those items to unlock blocked areas and progress through the world
- Gather wood, stone, and food and craft them into useful tools
- Reach the lighthouse on the mountain pass to trigger a signal for rescue

This project focuses on logic, structure, and system design rather than graphics.

## Who Benefits
- Students learning object oriented programming in Python
- Developers practicing command parsing and natural language input
- Developers practicing JSON based data loading and engine/data separation
- Anyone interested in classic text adventure game design
- Anyone studying clean architecture for small game projects

## Primary Goals
- Build a working two word parser with shortcuts and natural language support
- Load all room data, items, features, requirements, and crafting recipes from a single JSON file
- Separate engine logic from world data and UI code
- Use clean object oriented design with Room, Player, and GameState classes
- Implement tile based movement with room transitions and item gates
- Build a fog of war map that reveals as the player explores
- Implement save and load so game state persists between sessions
- Write automated tests covering parser, movement, rooms, loot, crafting, and save state
- Create a clear win condition at the lighthouse with a proper ending screen
- Build a crafting system with recipes defined in JSON
- Support alternative paths through the game using crafted items like the torch and raft

## Completed Goals
- Two word parser with shortcuts, two word targets, and natural language phrases
- Full JSON driven world with six rooms, features, loot, exits, and item gates
- Engine fully separated from Pygame UI
- Tile based movement with wall clamping, room transitions, and entry spawn
- Fog of war map screen with interactive input
- Save and load with snapshot and auto save
- Win condition with ending screen in Pygame
- Crafting system with five recipes in JSON
- Torch and raft alternatives for non linear progression
- Eat command for food as healing
- Status command for player state at a glance
- 271 automated tests passing

## Secondary Goals
- Build a combat system with enemy encounters and a health bar
- Connect food to health so eating restores HP during and between fights
- Add easy, normal, and hard difficulty modes
- Add ASCII art for combat screens and key moments
- Finalize river and ocean player movement
- Refactor game_state.py into smaller modules
- Add sound effects
- Expand the world with additional rooms and branching paths
- Add a branching ending based on choices made during the game