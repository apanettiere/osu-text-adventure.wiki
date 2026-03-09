# System Design

## Project Structure
```
src/
  pygame_main.py        # Pygame UI, map renderer, menu, save/load
  engine/
    game_state.py       # Core logic, movement, gathering, commands
    models.py           # Room and Player classes
    loader.py           # JSON loader and room map builder
    parser.py           # Command parsing and alias resolution
data/
  game.json             # All room definitions, items, features, requirements
tests/                  # All pytest test files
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
8. Update player position, inventory, or room loot as needed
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
- Manages save and load via snapshot
- Located in `src/engine/game_state.py`

### Player
- Stores inventory as a dictionary of item counts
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