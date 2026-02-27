# System Design

## File Structure

### src/

* main.py handles the game loop and UI entry point
* pygame_main.py handles pygame rendering and input loop
* parser.py handles command parsing
* loader.py loads JSON data into objects
* models.py defines Player and Room classes
* game_state.py tracks world state and player position

### data/

* game.json stores rooms, exits, and future expansion fields


## System Flow

1. Load JSON data from game.json
2. Initialize Room objects
3. Initialize Player object
4. Create GameState
5. Start game loop
6. Accept player input
7. Parse command into action and target
8. Execute command in GameState
9. Update player position or inventory
10. Render updated output
11. Repeat until win or quit

* Architecture diagram: TBD


## Core System Responsibilities

### Parser

* Splits input into verb and noun
* Validates supported commands
* Routes commands to GameState

### GameState

* Tracks current room
* Tracks player coordinates
* Handles movement logic
* Handles inventory updates
* Validates blocked areas

### Player

* Stores inventory
* Stores discovered rooms
* Stores current position

### Map System

* Uses coordinate based layout
* Centers rendering on player
* Displays discovered rooms
* Supports blocked room display


## JSON Structure

### Room Example

```json
{
  "id": "clearing",
  "name": "Forest Clearing",
  "description": "You stand in a quiet forest clearing.",
  "x": 0,
  "y": 0,
  "exits": {
    "north": "river",
    "east": "mountain"
  },
  "requires": null
}