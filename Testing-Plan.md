# Testing Plan

## Testing Strategy

- Unit tests cover all core engine behavior using pytest
- Manual testing is done first when building a new feature
- Unit tests are written before merging any changes into main
- Since this is a solo project, all testing is performed by the developer

## What Is Tested

### Parser
- Valid two word commands
- Single letter shortcuts
- Two word targets like climbing gear and old map
- Natural language phrases like pick up the raft and look at the stump
- Empty input and whitespace only input
- Case insensitive input

### Movement
- Each direction step changes the correct coordinate
- Wall clamping stops the player at room boundaries
- Room transition triggers only when the player reaches the correct wall
- Blocked rooms are discovered but not entered without the required item
- Blocked room message names the required item
- Entry spawn position is correct for each direction of travel
- Invalid directions return a cannot go message

### Rooms
- Room dimensions match the JSON definition
- Feature positions are within room bounds
- Feature labels match expected values
- Exits connect to the correct room ids
- Item requirements match expected items per room

### Inventory and Loot
- Player inventory starts at zero for all items
- Visible loot appears correctly
- Hidden loot does not appear before examining the matching feature
- Examining the correct feature reveals the hidden loot
- Gather adds resources when the room supports it
- Gather returns a cannot message when the room does not support it

### Save and Load
- Full snapshot roundtrip preserves inventory, room, position, and visited tiles
- Loot visibility is preserved correctly after restore
- Difficulty and health are preserved after restore
- A corrupt or unknown save is rejected without crashing

### Crafting
- Each recipe produces its item when the player has the materials
- A craft is refused when the player is short on materials
- An unknown recipe name returns a helpful message

### Combat
- Attacks reduce enemy health, and a better weapon does more damage
- Eating heals during a fight and respects the cooldown
- The player can flee a fight
- Reaching zero health ends the run, and a defeated enemy does not come back

### Difficulty
- Easy, normal, and hard set the right starting health
- Enemy damage and gather amounts scale with the chosen difficulty

### Water Movement
- Water rooms cannot be entered without the raft
- Movement covers more tiles per step on the water
- The mountain pass can be reached by water as well as by climbing

## How to Run Tests
```bash
python -m pytest tests/ -v
```

There is also a scripted playthrough that plays the whole game on every
difficulty:
```bash
PYTHONPATH=src python tests/manual_playthrough.py
```

All 349 tests pass as of the final build, and engine code coverage is 76%.