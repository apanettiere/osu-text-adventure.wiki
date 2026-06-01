# Developer Setup and Conventions

## Required Programs
- Python 3.10 or later
- pygame-ce (installed from requirements.txt)
- Git
- VS Code recommended

## How to Clone and Install
```bash
git clone https://github.com/apanettiere/osu-text-adventure.git
cd osu-text-adventure
pip install -r requirements.txt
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
  main.py               # text-only version for the terminal
  engine/
    game_state.py       # central game object, routes commands and holds state
    parser.py           # command parser and alias resolution
    movement.py         # tile movement, room changes, gates, water, fog
    commands.py         # actions: look, take, craft, use, eat, status, hints
    combat.py           # turn-based combat state and rules
    save.py             # builds and restores a save
    models.py           # Room and Player classes
    loader.py           # JSON loader
    constants.py        # map positions, difficulty settings, shared tables
data/
  game.json             # all world data, items, recipes, and enemies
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