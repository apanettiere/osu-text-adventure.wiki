# System Design

## Project Structure
```
src/
  pygame_main.py        # Pygame UI, map renderer, menu, save/load
  main.py               # text-only version for the terminal
  engine/
    game_state.py       # central game object, routes commands and holds state
    parser.py           # command parsing and alias resolution
    movement.py         # tile movement, room changes, gates, water, fog
    commands.py         # actions: look, take, craft, use, eat, status, hints
    combat.py           # turn-based combat state and rules
    save.py             # builds and restores a save
    models.py           # Room and Player classes
    loader.py           # JSON loader and room map builder
    constants.py        # map positions, difficulty settings, shared tables
data/
  game.json             # all room definitions, items, requirements, recipes, enemies
tests/
  manual_playthrough.py # scripted end-to-end playthrough
  test_parser.py        # command parsing and alias resolution
  test_player.py        # player model and inventory
  test_gather_schema.py # gather command and JSON schema
  test_movement.py      # movement, transitions, blocked rooms
  test_water_movement.py # raft travel, water steps, pass approaches
  test_rooms.py         # room dimensions, features, exits, gather
  test_items.py         # items, raft/water rules, loot, crafting
  test_crafting.py      # recipe costs and crafting rules
  test_combat.py        # attacks, damage, eating, fleeing, defeat
  test_difficulty.py    # health, enemy damage, gather scaling
  test_rendering.py     # map layer tile ownership, interior vs overworld
  test_save_state.py    # save and restore
  test_sprint1_features.py  # eat, status, save, torch light, raft craft
```

## Room Layout
```
                  [thick_forest] -- (cabin: lantern, raft, climbing gear)
                        |
[mountain_pass] -- [clearing] -- [cave_entrance] -- [cave_chamber]
   |                    |
[lighthouse]       [riverbank] -- (shed: shovel)
   |                /    |    \
[top: win]    [river_run][far_shore][river_lake]
                   |
              [open_waters] -- (dig X for signal flare)

Water rooms need the raft. The mountain pass can be reached by climbing
from the clearing with climbing gear, or by rafting north from river_run.
```

## System Flow
1. Load `data/game.json` and build Room objects via `loader.py`
2. Initialize Player object with empty inventory and starting position
3. Create GameState with the room map and player
4. Display intro text and starting room description
5. Accept player input from Pygame text box or keyboard
6. Parse input into verb and target via `parser.py`
7. Execute command in GameState
8. Update player position, inventory, health, or room loot as needed
9. Return output lines to the Pygame UI for display
10. Repeat until win condition or quit

## Core System Responsibilities

### Parser
- Splits input into a verb and a target
- Resolves single letter shortcuts: n, s, e, w, l, i, g, q
- Resolves two word targets like climbing gear and old map
- Resolves natural language phrases like pick up the raft and look at the stump
- Located in `src/engine/parser.py`

### GameState
- The central game object, built from three mixins for movement, commands, and save
- Tracks current room id and player tile coordinates
- Routes each command to the right handler and returns lines of text
- Sets the difficulty, which scales player health, enemy damage, and gather amounts
- Arms a combat encounter when the player enters a room that holds an enemy
- Triggers the win condition when the player lights the signal at the top of the lighthouse
- Located in `src/engine/game_state.py`

### Movement
- Handles tile based movement with wall clamping and room transitions
- Checks item requirements before allowing entry to blocked rooms
- Handles water travel by raft, with faster movement on water
- Lets the player reach the mountain pass by climbing or by rafting across the bay
- Tracks visited tiles for fog of war
- Located in `src/engine/movement.py`

### Commands
- Handles look, examine, take, drop, use, read, gather, and hint
- Handles crafting by checking recipes against player inventory
- Handles the eat command to consume food and restore HP
- Handles the status command to show difficulty, location, health, carry weight, and rooms explored
- Handles hidden loot revealed by examining features
- Located in `src/engine/commands.py`

### Combat
- Three rooms hold an enemy, defined with health, damage, and a symbol in the JSON
- The player can attack, eat food to heal, or flee, and a better weapon does more damage
- Eating in a fight has a short cooldown, and a defeated enemy does not come back
- If the player reaches zero health the run ends with a defeat screen
- Located in `src/engine/combat.py`

### Save
- Builds a snapshot of the player, rooms, and difficulty, and restores it on load
- A repair step puts key items back if an old save left them missing
- Located in `src/engine/save.py`

### Player
- Stores inventory as a dictionary of item counts
- Stores health value that can be restored by eating food
- Stores discovered and explored room sets
- Stores room positions as a coordinate dictionary
- Stores visited tiles for fog of war
- Located in `src/engine/models.py`

### Room
- Stores id, name, description, exits, features, loot, and requirements
- Tracks which loot is hidden and which feature reveals it
- Returns conditional descriptions based on what the player is carrying
- Located in `src/engine/models.py`

### Map System
- Assigns world coordinates to rooms as they are discovered
- Fog of war reveals tiles permanently as the player walks through them
- Full screen map opened and closed with M key
- Displays feature labels in rooms the player has visited
- Located in `src/pygame_main.py`

### Crafting System
- The player types craft followed by an item name
- Recipes are defined in `data/game.json` alongside room data
- The game checks whether the player has the required resources before producing the item
- If the player is overencumbered the crafted item drops in the current room
- Current recipes: knife (1 wood + 1 stone), spear (2 wood + 1 stone), axe (2 wood + 2 stone), torch (1 wood + 1 food), raft (4 wood + 1 stone)
- A crafted torch satisfies the cave light requirement as an alternative to the lantern
- A crafted raft works the same as the cabin loot raft for crossing water
- Located in `src/engine/commands.py`

## JSON Structure

### Room Example
```json
{
  "id": "clearing",
  "name": "Forest Clearing",
  "description": "You stand in a wide clearing.",
  "exits": {
    "north": "thick_forest",
    "south": "riverbank",
    "east": "cave_entrance",
    "west": "mountain_pass"
  },
  "requires": [],
  "loot": { "machete": 1, "note": 1 },
  "loot_hidden": {},
  "features": [
    {
      "id": "stump",
      "label": "S",
      "desc": "An old stump with a machete buried in the top.",
      "examine_clue": "Take the machete and the note.",
      "pos": [8, 8]
    }
  ],
  "gather": { "wood": 2, "stone": 1, "food": 1 },
  "width": 17,
  "height": 17
}
```

### Recipe Example
Recipes live under a "recipes" object, keyed by the item they make:
```json
"torch": {
  "requires": { "wood": 1, "food": 1 }
}
```