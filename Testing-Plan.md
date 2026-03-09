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

## How to Run Tests
```bash
python -m pytest tests/ -v
```

All tests pass as of the Alpha release.