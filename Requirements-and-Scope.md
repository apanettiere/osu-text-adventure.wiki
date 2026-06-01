# Requirements and Scope

## Core Requirements
- Python 3.10 or later with Pygame for the UI
- Typed commands and arrow key movement both supported
- Two word parser with shortcuts and natural language phrase support
- All room data, items, features, requirements, and crafting recipes loaded from a single JSON file
- Clean separation between engine logic, world data, and Pygame UI
- Tile based movement with wall clamping and room transitions
- Fourteen connected areas with item gated blocked areas
- Hidden loot revealed only by examining the correct feature
- Save and load system that persists all game state between sessions
- Fog of war map that reveals as the player explores
- Automated tests covering parser, movement, rooms, loot, crafting, and save state
- Clear win condition at the lighthouse with a proper ending screen
- Crafting system with recipes defined in JSON
- Alternative paths using crafted items like the torch and raft
- Eat command to consume food and restore health
- Status command to show location, health, carry weight, and rooms explored
- Save command from the text input in addition to F5

## Completed for Alpha
- Two word parser with shortcuts, two word targets, and natural language phrases
- Tile based movement with room transitions, wall clamping, and entry spawn
- Fourteen area world with item gates
- Hidden loot and conditional descriptions
- Fog of war map screen
- Save and load via snapshot
- Main menu with New Game, Continue, Reset Save, and How to Play
- Automated tests passing

## Completed for Sprint 1
- Win condition with ending screen in Pygame
- Use command working for lantern, raft, and climbing gear
- Crafting system with five recipes: knife, spear, axe, torch, raft
- Torch as alternative cave light source
- Raft craftable as alternative to cabin loot
- Hidden loot added in multiple rooms beyond the clearing
- All fourteen rooms polished with clear descriptions and correct exits
- Eat, status, and save commands added
- Help text updated
- 349 tests passing

## Completed for Sprint 2
- Combat system with three enemy encounters using attack, eat, and flee options and a health bar
- Food connected to health so eating restores HP during and between fights
- Easy, normal, and hard difficulty modes selectable at the start
- Refactored game_state.py into smaller modules for movement, commands, combat, and save
- Finalized river and ocean player movement
- Combat UI polish, a persistent HP bar, encounter hints, and a defeat screen
- Tests for all new Sprint 2 features, for a total of 349 passing, plus a scripted playthrough
- Updated wiki, user guide, and status report for the Final Archive

## Out of Scope
- Sound effects
- Multiple save slots
- Branching endings
- Advanced graphics or animations
- Multiplayer support
- Web interface
- Procedurally generated rooms
- Voice acting or audio narration