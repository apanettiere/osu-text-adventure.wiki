# Project Overview and Goals

## Project Overview

The goal of this project is to build a working text adventure game using clean code structure and scalable architecture.

The player will:

- Wake up alone in a forest clearing with no memory of how they arrived
- Move tile by tile through connected rooms using typed commands or arrow keys
- Collect items like a machete, lantern, raft, and climbing gear
- Use those items to unlock blocked areas and progress through the world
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
- Load all room data, items, features, and requirements from a single JSON file
- Separate engine logic from world data and UI code
- Use clean object oriented design with Room, Player, and GameState classes
- Implement tile based movement with room transitions and item gates
- Build a fog of war map that reveals as the player explores
- Implement save and load so game state persists between sessions
- Write automated tests covering parser, movement, rooms, loot, and save state
- Create a clear win condition at the lighthouse

## Secondary Goals

- Improve parser flexibility for more natural input variations
- Add crafting recipes using gathered resources
- Add sound effects
- Expand the world with additional rooms and branching paths
- Add a branching ending based on choices made during the game