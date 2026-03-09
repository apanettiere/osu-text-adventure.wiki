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
  game.json             # All world data
tests/                  # All pytest test files
```

## Coding Standards

- Follow PEP8
- Use snake_case for all variable and function names
- Keep functions small and single purpose
- Never hardcode room names, descriptions, or item data inside engine logic
- Keep all world content in `data/game.json`

## Branching Strategy

- main branch stays stable at all times
- Create a feature branch for each new feature
- Commit regularly with clear commit messages