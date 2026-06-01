# Home
 
## OSU Text Adventure Solo Project
This wiki explains the design, structure, and progress of my text based adventure game built in Python.

## Project Summary
The Dark Forest is a Python 3 text adventure game with a Pygame graphical interface.

- The player wakes up alone in a dark forest clearing with no memory of how they arrived.
- The player explores fourteen connected areas using typed commands or arrow keys.
- The player gathers materials, crafts tools, survives a few fights, and collects key items to unlock blocked areas.
- All room data, items, exits, features, requirements, recipes, and enemies are loaded from a single JSON file.
- The code uses object oriented design with separate Room, Player, and GameState classes, and the engine is split into focused modules.
- The project includes a full suite of 349 automated tests using pytest, plus a scripted playthrough that runs the whole game.
- The goal is to reach the top of the lighthouse and light the signal to call for rescue.
- Sprint 1 and Sprint 2 are both complete. The game is fully playable from start to finish with a win condition, combat, difficulty levels, a health system tied to food, crafting, water travel by raft, and save and load.

## Design and Research

### Game Theme
- Theme: Dark survival exploration
- Setting: A dangerous forest with blocked paths, water crossings, and hidden routes
- Main objective: Gather materials, collect key items, and reach the lighthouse on the far coast
- Win condition: Reach the top of the lighthouse and light the signal to trigger the SOS rescue ending and win screen

### Research Summary
I reviewed examples of classic text adventure games and focused on how they organize rooms, exits, and commands. I also researched tile based movement in Pygame, JSON driven world design, and command parsing in Python.

- Sources: Class materials and Python and Pygame documentation

### Design Decisions
- Use a two word parser so commands stay predictable and easy to test
- Store all room data in JSON so the world can be changed without touching code
- Use object oriented design so movement, inventory, map, and puzzle systems stay independent
- Split the engine into focused modules so each system lives in its own file but shares one game state
- Keep Pygame UI code separate from engine logic so they can be tested and changed independently
- Use item gating to make progression clear and give each room a purpose
- Support both typed commands and arrow keys so the game is accessible to different play styles
- Use hidden loot that is only revealed after the player examines the right feature
- Define crafting recipes in JSON so new recipes can be added without touching engine code
- Allow a crafted torch to work as an alternative light source for the cave so the player has more than one path forward
- Let the player craft a raft from 4 wood and 1 stone as an alternative to finding it in the cabin
- Define enemy stats and weapon damage in JSON so combat can be tuned without touching code
- Offer easy, normal, and hard difficulty so players can pick how tough the game is
- Add an eat command so gathered food has a use beyond crafting and can heal in a fight
- Add a status command so the player can check their health, carry weight, location, and rooms explored at a glance
- Support saving from the text input with a save command in addition to F5

## System Design

### Core Systems

#### Parser
- Splits user input into a verb and a target
- Handles single letter shortcuts: n, s, e, w, l, i, g, q
- Handles two word targets like climbing gear, old map, and signal flare
- Handles natural language phrases like pick up the raft and look at the stump
- Located in src/engine/parser.py

#### World and Rooms
- Rooms are loaded from data/game.json
- Each room includes id, name, description, exits, requirements, loot, features, dimensions, and enemy encounters
- Hidden loot is only revealed after the player examines the matching feature
- Conditional descriptions change based on what the player is currently carrying
- Located in src/engine/loader.py and src/engine/models.py

#### Player and Inventory
- Inventory is stored on the Player object as a dictionary of item counts
- Tracks resources (wood, stone, food) and key items (machete, lantern, raft, climbing gear, shovel)
- Carry weight is calculated from item weights defined in the JSON
- Player has a health value that can be restored by eating food and that carries across saves
- Located in src/engine/models.py

#### Movement
- Walkable rooms have a width and height defined in the JSON
- The player moves one tile per step using arrow keys or direction commands
- A room transition only happens when the player reaches the correct wall and an exit exists
- Blocked rooms are discovered but not entered until the required item is in inventory
- Entry spawn position is calculated from the direction traveled so the player always appears at the correct wall
- Located in src/engine/movement.py

#### Water Travel
- With the raft the player can cross the river, the lake, and the open sea
- Movement on water covers more tiles per step than walking on land
- The mountain pass can be reached either by climbing the cliff with climbing gear or by rafting across the bay
- Located in src/engine/movement.py

#### Combat
- Three areas hold an enemy: a boar in the thick forest, a wolf at the riverbank, and a gaunt man in the lighthouse
- The player can attack, eat food to heal, or flee, and a better weapon does more damage
- Eating during a fight has a short cooldown, so the player cannot heal every turn
- A defeated enemy does not come back, and if the player reaches zero health the run ends with a defeat screen
- Enemy stats and weapon damage are defined in data/game.json
- Located in src/engine/combat.py

#### Difficulty
- The player picks easy, normal, or hard at the start
- Easy gives more health, softer enemy hits, and double gathering
- Hard gives less health and harder hits
- Located in src/engine/constants.py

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
- Located in src/engine/commands.py

#### Eat Command
- The player can type eat or consume to use gathered food
- Eating food restores 5 HP
- If the player is already at full health the game shows a satisfied message instead
- Located in src/engine/commands.py

#### Status Command
- The player can type status, stats, or hp to see their current state
- Shows difficulty, current location, health, carry weight, and number of rooms explored
- Located in src/engine/commands.py

#### Save and Load
- The game auto saves as the player moves and takes actions
- The player can also save manually by pressing F5 or typing save in the command input
- Saved games can be resumed from the main menu with Continue Saved Game
- Reset Save clears progress and starts fresh
- A repair step on load puts key items back if an old save left them missing, so the player cannot get stuck
- Located in src/engine/save.py and src/pygame_main.py

## Developer Setup and Conventions

### Setup
- Python 3.10 or newer required
- Install the packages: pip install -r requirements.txt
- Run the game: cd src then python pygame_main.py
- Run tests: pytest from the project root

### Project Structure
```
src/
  pygame_main.py      # Pygame UI, map renderer, menu, game loop
  main.py             # text-only version for the terminal
  engine/
    game_state.py     # central game object, routes commands and holds state
    parser.py         # command parsing and alias resolution
    movement.py       # tile movement, room changes, gates, water, fog
    commands.py       # actions: look, take, craft, use, eat, status, hints
    combat.py         # turn-based combat state and rules
    save.py           # builds and restores a save
    models.py         # Room and Player classes
    loader.py         # JSON loading
    constants.py      # map positions, difficulty settings, shared tables
data/
  game.json           # all rooms, items, recipes, enemies, and story text
docs/
  game-design.md
  installation-guide.md
  quick-start-guide.md
  test-results-report.md
  final-handoff-report.md
tests/
  manual_playthrough.py   # scripted end-to-end playthrough
  test_parser.py
  test_player.py
  test_gather_schema.py
  test_movement.py
  test_water_movement.py
  test_rooms.py
  test_items.py
  test_crafting.py
  test_combat.py
  test_difficulty.py
  test_rendering.py
  test_save_state.py
  test_sprint1_features.py
```

### Testing
- 349 tests passing as of the final build
- Engine code coverage is 76%, measured with the coverage tool
- Tests cover the parser, player model, room schema, movement, water movement, transitions, blocked room logic, items, crafting, combat, difficulty, hidden loot, save/load, eat command, status command, and rendering
- A scripted playthrough in tests/manual_playthrough.py plays the full game on every difficulty and passes all 34 of its checks
- Run all tests with pytest from the project root

## Known Issues and Technical Debt
- There are no combine recipes. The combine command and its parser support are there, but the data file defines no combine recipes, so the command has nothing to make right now.
- The Pygame UI is not unit tested. It is checked by hand. A future team could add render tests that run with a dummy display.
- No code review since this is a solo project. The 349 automated tests and the scripted playthrough help catch issues, but there is no second set of eyes on the code.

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

## Sprint 2 Summary (Complete)
- Built the combat system with three enemy encounters using an attack, eat, and flee loop
- Connected food to the health system so eating restores HP during and between fights
- Added easy, normal, and hard difficulty levels selectable at the start
- Refactored game_state.py into smaller modules for movement, commands, combat, and save
- Finalized river and ocean movement so water travel by raft feels smooth
- Added combat UI polish, a persistent HP bar, encounter hints, and a defeat screen
- Fixed two bugs found in testing: the buried signal flare can now be picked up, and the raft-only water route to the lighthouse now works
- Grew the test suite to 349 passing and added a scripted playthrough
- Wrote the final archive documents in the docs folder

## Links
- Task Board: https://trello.com/b/2Fh8Msf1/osu-text-adventure
- Project Wiki: https://github.com/apanettiere/osu-text-adventure/wiki
- GitHub Repository: https://github.com/apanettiere/osu-text-adventure
