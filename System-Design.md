# System Design

## Project Structure
```
src/
  pygame_main.py        # Pygame UI, map renderer, menu, save/load
  engine/
    game_state.py       # Core logic, movement, gathering, crafting, commands
    models.py           # Room and Player classes
    loader.py           # JSON loader and room map builder
    parser.py           # Command parsing and alias resolution
data/
  game.json             # All room definitions, items, features, requirements, recipes
tests/
  test_parser.py        # Command parsing and alias resolution
  test_player.py        # Player model and inventory
  test_gather_schema.py # Gather command and JSON schema
  test_movement.py      # Intra-room movement, transitions, blocked rooms
  test_rooms.py         # Room dimensions, features, exits, gather
  test_items.py         # Items, raft/water rules, loot, crafting
  test_rendering.py     # Map layer tile ownership, interior vs overworld
  test_sprint1_features.py  # Eat, status, save, torch light, raft craft
```

## Room Layout
```
                  [thick_forest]
                        |
[mountain_pass] -- [clearing] -- [cave_entrance]
                        |
                   [riverbank]
                        |
                   [far_shore]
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
- Tracks current room id and player tile coordinates
- Handles tile based movement with wall clamping and room transitions
- Checks item requirements before allowing entry to blocked rooms
- Handles inventory updates for take, drop, and gather
- Handles hidden loot revealed by examining features
- Handles crafting by checking recipes against player inventory
- Handles the eat command to consume food and restore HP
- Handles the status command to show location, health, carry weight, and rooms explored
- Handles the save command from the text input
- Manages save and load via snapshot
- Triggers the win condition when the player examines the lighthouse
- Located in `src/engine/game_state.py`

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
- Located in `src/engine/game_state.py`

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
```json
{
  "name": "torch",
  "requires": { "wood": 1, "food": 1 },
  "produces": "torch",
  "tags": ["light_source"]
}
```