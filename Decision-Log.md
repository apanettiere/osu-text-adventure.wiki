# Decision Log

## Use JSON for all world data
- **Question:** Should room data live in Python code or a separate file?
- **Options:** Hardcode rooms in Python, or load from a JSON file
- **Decision:** Load everything from JSON
- **Why:** Keeps engine code clean, makes it easy to add rooms and items without touching logic, and makes the data testable on its own

## Use Pygame instead of terminal only
- **Question:** Should the UI be a plain terminal or a Pygame window?
- **Options:** Terminal with print and input, or Pygame window with text log and input box
- **Decision:** Pygame window
- **Why:** Allows a scrolling text log, a map screen, arrow key input, and a proper menu without hacking around terminal limitations

## Tile based movement instead of instant room travel
- **Question:** Should moving north take the player instantly to the next room, or should they walk tile by tile?
- **Options:** Instant travel on command, or step by step movement within each room
- **Decision:** Tile based movement
- **Why:** Makes the world feel larger, gives features a physical position to walk near, and makes the map more meaningful

## Hide loot until the player examines the right feature
- **Question:** Should items in a room always be visible, or should some be hidden?
- **Options:** All loot always visible, or hidden loot revealed only by examining a feature
- **Decision:** Hidden loot revealed by examine
- **Why:** Rewards exploration and makes the examine command feel useful instead of optional

## Separate engine from UI
- **Question:** Should game logic and rendering be mixed together or kept apart?
- **Options:** Single file with logic and rendering mixed, or engine in its own module with UI calling into it
- **Decision:** Separate engine in src/engine/ with Pygame UI calling into it
- **Why:** Makes the engine fully testable without Pygame, and makes it easier to change the UI without breaking game logic