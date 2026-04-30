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

## Pull crafting into Sprint 1 instead of waiting
- **Question:** Should crafting wait until later in the term or get built in Sprint 1?
- **Options:** Defer crafting to Sprint 2, or move it into Sprint 1
- **Decision:** Move crafting into Sprint 1
- **Why:** The gather system already collects wood, stone, and food but gives the player no reason to use any of it. Adding crafting now means the game has a complete resource loop by the midpoint of the term. It also makes the Sprint 2 combat and health work easier because the food as healing mechanic connects directly to crafting.

## Define crafting recipes in JSON
- **Question:** Should crafting recipes be hardcoded in Python or stored in the data file?
- **Options:** Hardcode recipes in game_state.py, or define them in game.json
- **Decision:** Define recipes in game.json
- **Why:** Stays consistent with the rest of the data driven design. New recipes can be added without touching any Python code. Also makes recipes easy to test against the JSON schema.

## Allow torch as an alternative cave light source
- **Question:** Should the lantern be the only way to enter the cave, or should crafted items work too?
- **Options:** Lantern only, or accept any light source including a crafted torch
- **Decision:** Accept the torch as an alternative
- **Why:** Gives the player more than one path forward. A player who finds wood and food early can craft a torch and explore the cave before reaching the cabin. This makes the game feel less linear without adding complexity to the engine since the requirement check just looks for any item tagged as a light source.

## Add a raft crafting recipe as an alternative to the cabin loot
- **Question:** Should the raft only be found in the cabin, or should the player be able to craft one?
- **Options:** Cabin loot only, or also craftable from 4 wood and 1 stone
- **Decision:** Allow crafting as an alternative
- **Why:** Same reasoning as the torch. Gives the player a second path to water areas without needing to reach the cabin first. Makes the world feel more open.

## Defer combat to Sprint 2
- **Question:** Should combat be built in Sprint 1 alongside crafting and the win condition?
- **Options:** Build combat in Sprint 1, or wait until Sprint 2
- **Decision:** Defer to Sprint 2
- **Why:** Combat touches multiple parts of the codebase and trying to add it alongside the win condition fix and crafting work would spread the sprint too thin. Keeping it in Sprint 2 means it gets the attention it needs and can be built on top of the refactored game_state.py.

## Defer game_state.py refactor to Sprint 2
- **Question:** Should game_state.py be refactored now or later?
- **Options:** Refactor in Sprint 1 before adding features, or refactor at the start of Sprint 2
- **Decision:** Defer to Sprint 2
- **Why:** Refactoring now would slow down Sprint 1 feature work without adding anything visible to the player. The refactor is planned for the start of Sprint 2 before the combat system is added because combat will need clean separation between movement handling and action handling.

## Add eat, status, and save as typed commands
- **Question:** Should eating food, checking stats, and saving the game only work through the Pygame UI, or should they also be typed commands?
- **Options:** UI only (menus and hotkeys), or also support typed commands
- **Decision:** Support typed commands for all three
- **Why:** The game is built around typing commands. Making the player reach for a hotkey or menu to do something basic like eating food breaks the flow. Typed commands like eat, status, and save keep everything in one place and feel natural alongside the other commands.