# Requirements and Scope

## Core Requirements

- Python 3.9 or later with Pygame for the UI
- Typed commands and arrow key movement both supported
- Two word parser with shortcuts and natural language phrase support
- All room data, items, features, and requirements loaded from a single JSON file
- Clean separation between engine logic, world data, and Pygame UI
- Tile based movement with wall clamping and room transitions
- Six connected rooms with item gated blocked areas
- Hidden loot revealed only by examining the correct feature
- Save and load system that persists all game state between sessions
- Fog of war map that reveals as the player explores
- Automated tests covering parser, movement, rooms, loot, and save state
- Clear win condition at the lighthouse on the mountain pass

## Out of Scope for Alpha

- Combat or enemy encounters
- Crafting recipes
- Sound effects
- Multiple save slots
- Branching endings
- Advanced graphics or animations
- Multiplayer support
- Web interface