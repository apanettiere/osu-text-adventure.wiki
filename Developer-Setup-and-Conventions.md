# Developer Setup and Conventions

## Required Programs
- Python 3.9 or later
- pygame (install with pip)
- Git
- VS Code recommended

## How to Clone and Install
```bash
git clone https://github.com/apanettiere/osu-text-adventure.git
cd osu-text-adventure
pip install pygame
```

## How to Run
```bash
cd src
python pygame_main.py
```

## How to Run Tests
```bash
python -m pytest tests/ -v
```

## Project Structure
```
src/
  pygame_main.py        # Pygame UI, map, menu, save/load
  engine/
    game_state.py       # Core logic and commands
    models.py           # Room and Player classes
    loader.py           # JSON loader
    parser.py           # Command parser
data/
  game.json             # All world data, items, and crafting recipes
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

## Coding Standards
- Follow PEP8
- Use snake_case for all variable and function names
- Keep functions small and single purpose
- Never hardcode room names, descriptions, or item data inside engine logic
- Keep all world content in `data/game.json`
- Keep all crafting recipes in `data/game.json` alongside room data
- Write tests for every new feature before marking it done

## Branching Strategy
- main branch stays stable at all times
- Create a feature branch for each new feature
- Commit regularly with clear commit messages