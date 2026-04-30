# Home
 
## OSU Text Adventure Solo Project
This wiki explains the design, structure, and progress of my text based adventure game built in Python.

## Project Summary
The Dark Forest is a Python 3 text adventure game with a Pygame graphical interface.

- The player wakes up alone in a dark forest clearing with no memory of how they arrived.
- The player explores six connected rooms using typed commands or arrow keys.
- The player collects items and uses them to unlock blocked areas and progress toward the lighthouse.
- All room data, items, exits, features, and requirements are loaded from a single JSON file.
- The code uses object oriented design with separate Room, Player, and GameState classes.
- The project includes a full suite of 271 automated tests using pytest.
- The goal is to reach the lighthouse on the cliff by collecting the machete, lantern, and climbing gear.
- Sprint 1 is complete. The game is fully playable from start to finish with a working win condition, crafting system, hidden loot, and new commands including eat, status, and save.
- Sprint 2 will add combat, difficulty levels, a health system tied to food, and a refactor of game_state.py.

## Design and Research

### Game Theme
- Theme: Dark survival exploration
- Setting: A dangerous forest with blocked paths and hidden routes
- Main objective: Collect required items and reach the lighthouse on the mountain pass
- Win condition: Reach the mountain pass with climbing gear and examine the lighthouse to trigger the ending sequence and win screen

### Research Summary
I reviewed examples of classic text adventure games and focused on how they organize rooms, exits, and commands. I also researched tile based movement in Pygame, JSON driven world design, and command parsing in Python.

- Sources: Class materials and Python and Pygame documentation

### Design Decisions
- Use a two word parser so commands stay predictable and easy to test
- Store all room data in JSON so the world can be changed without touching code
- Use object oriented design so movement, inventory, map, and puzzle systems stay independent
- Keep Pygame UI code separate from engine logic so they can be tested and changed independently
- Use item gating to make progression clear and give each room a purpose
- Support both typed commands and arrow keys so the game is accessible to different play styles
- Use hidden loot that is only revealed after the player examines the right feature
- Define crafting recipes in JSON so new recipes can be added without touching engine code
- Allow a crafted torch to work as an alternative light source for the cave so the player has more than one path forward
- Let the player craft a raft from 4 wood and 1 stone as an alternative to finding it in the cabin
- Add an eat command so gathered food has a use beyond crafting
- Add a status command so the player can check their health, carry weight, location, and rooms explored at a glance
- Support saving from the text input with a save command in addition to F5

## System Design

### Core Systems

#### Parser
- Splits user input into a verb and a target
- Handles single letter shortcuts: n, s, e, w, l, i, g, q
- Handles two word targets like climbing gear and old map
- Handles natural language phrases like pick up the raft and look at the stump
- Located in src/engine/parser.py

#### World and Rooms
- Rooms are loaded from data/game.json
- Each room includes id, name, description, exits, requirements, loot, features, and dimensions
- Hidden loot is only revealed after the player examines the matching feature
- Conditional descriptions change based on what the player is currently carrying
- Located in src/engine/loader.py and src/engine/models.py

#### Player and Inventory
- Inventory is stored on the Player object as a dictionary of item counts
- Tracks resources (wood, stone, food) and key items (machete, lantern, raft, climbing gear)
- Carry weight is calculated from item weights defined in the JSON
- Player has a health value that can be restored by eating food
- Located in src/engine/models.py

#### Movement
- Walkable rooms have a width and height defined in the JSON
- The player moves one tile per step using arrow keys or direction commands
- A room transition only happens when the player reaches the correct wall and an exit exists
- Blocked rooms are discovered but not entered until the required item is in inventory
- Entry spawn position is calculated from the direction traveled so the player always appears at the correct wall
- Located in src/engine/game_state.py

#### Map
- Tracks which rooms have been discovered and which tiles have been walked on
- Fog of war reveals tiles permanently as the player moves through them
- Press M to open or close the full screen map
- The map is interactive and accepts typed commands while open
- Located in src/pygame_main.py

#### Crafting
- The player can type craft followed by an item name to craft items from gathered resources
- Recipes are defined in data/game.json so new recipes can be added without touching code
- The game checks whether the player has the required materials before producing the item
- Current recipes: knife (1 wood + 1 stone), spear (2 wood + 1 stone), axe (2 wood + 2 stone), torch (1 wood + 1 food), raft (4 wood + 1 stone)
- A crafted torch satisfies the cave light requirement as an alternative to the lantern
- Located in src/engine/game_state.py

#### Eat Command
- The player can type eat or consume to use gathered food
- Eating food restores 5 HP
- If the player is already at full health the game shows a satisfied message instead
- Located in src/engine/game_state.py

#### Status Command
- The player can type status, stats, or hp to see their current state
- Shows current location, health, carry weight, and number of rooms explored
- Located in src/engine/game_state.py

#### Save and Load
- The game auto saves as the player moves and takes actions
- The player can also save manually by pressing F5 or typing save in the command input
- Saved games can be resumed from the main menu with Continue Saved Game
- Reset Save clears progress and starts fresh
- Located in src/engine/game_state.py and src/pygame_main.py

## Developer Setup and Conventions

### Setup
- Python 3.9 or newer required
- Install Pygame: pip install pygame
- Run the game: cd dark-forest/src then python pygame_main.py
- Run tests: pytest from the project root

### Project Structure
```
src/
  pygame_main.py      # Pygame UI, map renderer, menu, game loop
  engine/
    game_state.py     # Core logic, movement, gathering, commands, save/load
    models.py         # Room and Player classes
    loader.py         # JSON loading
    parser.py         # Command parsing and alias resolution
data/
  game.json           # All room definitions, features, items, recipes
tests/
  test_parser.py
  test_player.py
  test_gather_schema.py
  test_movement.py
  test_rooms.py
  test_items.py
  test_rendering.py
  test_sprint1_features.py
```

### Testing
- 271 tests passing as of Sprint 1 completion
- Tests cover the parser, player model, room schema, movement, transitions, blocked room logic, items, crafting, hidden loot, save/load, eat command, status command, and rendering
- Run all tests with pytest from the project root

## Known Issues and Technical Debt
- game_state.py is too large and handles too many responsibilities. Planned refactor at the start of Sprint 2 to split it into smaller modules for movement, combat, commands, and loot.
- River player movement is not finalized. The player can enter river tiles with the raft but the controls and transitions between river rooms do not feel smooth yet.
- Ocean player movement has the same issue. The open waters area is large and movement needs to feel different from walking on land.
- No code review since this is a solo project. The 271 automated tests help catch issues but there is no second set of eyes on the code.

## Sprint 1 Summary (Complete)
- Completed the win condition with a proper ending screen in Pygame
- Fixed the use command for lantern, raft, and climbing gear
- Built the crafting system with five recipes defined in JSON
- Added hidden items and loot reveals in multiple rooms
- Finalized map and room design in the JSON data file
- Added eat, status, and save commands
- Added torch as an alternative cave light source
- Added raft crafting recipe as an alternative to the cabin loot
- Wrote 33 new tests for a total of 271 passing

## Sprint 2 Plan (Upcoming)
- Build the combat system with enemy encounters using an attack and flee loop
- Connect food to the health system so eating restores HP during and between fights
- Add difficulty levels (easy, normal, hard) selectable from the main menu
- Refactor game_state.py into smaller modules
- Finalize river and ocean player movement
- Add ASCII art for combat screens and key moments
- Write tests for all new Sprint 2 features

## Links
- Task Board: https://trello.com/b/2Fh8Msf1/osu-text-adventure
- Project Wiki: https://github.com/apanettiere/osu-text-adventure/wiki
- GitHub Repository: https://github.com/apanettiere/osu-text-adventure