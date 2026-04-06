# OSU Text Adventure Solo Project
This wiki explains the design, structure, and progress of my text based adventure game built in Python.
---
# Project Summary
The Dark Forest is a Python 3 text adventure game with a Pygame graphical interface.
- The player wakes up alone in a dark forest clearing with no memory of how they arrived.
- The player explores six connected rooms using typed commands or arrow keys.
- The player collects items and uses them to unlock blocked areas and progress toward the lighthouse.
- All room data, items, exits, features, and requirements are loaded from a single JSON file.
- The code uses object oriented design with separate Room, Player, and GameState classes.
- The project includes a full suite of automated tests using pytest.
The goal is to reach the lighthouse on the cliff by collecting the machete, lantern, and climbing gear. This term the project is being extended with a crafting system, combat, difficulty levels, and a complete win condition end screen.
---
# Design and Research
## Game Theme
- Theme: Dark survival exploration
- Setting: A dangerous forest with blocked paths and hidden routes
- Main objective: Collect required items and reach the lighthouse on the mountain pass
- Win condition: Reach the mountain pass with climbing gear and examine the lighthouse
## Research Summary
I reviewed examples of classic text adventure games and focused on how they organize rooms, exits, and commands.
I also researched tile based movement in Pygame, JSON driven world design, and command parsing in Python.
- Sources: Class materials and Python and Pygame documentation
## Design Decisions
- Use a two word parser so commands stay predictable and easy to test
- Store all room data in JSON so the world can be changed without touching code
- Use object oriented design so movement, inventory, map, and puzzle systems stay independent
- Keep Pygame UI code separate from engine logic so they can be tested and changed independently
- Use item gating to make progression clear and give each room a purpose
- Support both typed commands and arrow keys so the game is accessible to different play styles
- Use hidden loot that is only revealed after the player examines the right feature
- Define crafting recipes in JSON so new recipes can be added without touching engine code
---
# System Design
## Core Systems
### Parser
- Splits user input into a verb and a target
- Handles single letter shortcuts: n, s, e, w, l, i, g, q
- Handles two word targets like climbing gear and old map
- Handles natural language phrases like pick up the raft and look at the stump
- Located in `src/engine/parser.py`
### World and Rooms
- Rooms are loaded from `data/game.json`
- Each room includes id, name, description, exits, requirements, loot, features, and dimensions
- Hidden loot is only revealed after the player examines the matching feature
- Conditional descriptions change based on what the player is currently carrying
- Located in `src/engine/loader.py` and `src/engine/models.py`
### Player and Inventory
- Inventory is stored on the Player object as a dictionary of item counts
- Tracks resources (wood, stone, food) and key items (machete, lantern, raft, climbing gear)
- Carry weight is calculated from item weights defined in the JSON
- Located in `src/engine/models.py`
### Movement
- Walkable rooms have a width and height defined in the JSON
- The player moves one tile per step using arrow keys or direction commands
- A room transition only happens when the player reaches the correct wall and an exit exists
- Blocked rooms are discovered but not entered until the required item is in inventory
- Entry spawn position is calculated from the direction traveled so the player always appears at the correct wall
- Located in `src/engine/game_state.py`
### Map
- Tracks which rooms have been discovered and which tiles have been walked on
- Fog of war reveals tiles permanently as the player moves through them
- Press M to open or close the full screen map
- The map is interactive and accepts typed commands while open
- Located in `src/pygame_main.py`
### Crafting
- The player can type craft followed by an item name to craft items from gathered resources
- Recipes are defined in `data/game.json` so new recipes can be added without touching code
- The game checks whether the player has the required materials before producing the item
- Located in `src/engine/game_state.py`
---
# Developer Setup and Conventions
## Setup