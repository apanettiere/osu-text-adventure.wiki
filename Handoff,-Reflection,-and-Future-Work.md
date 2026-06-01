# Handoff, Reflection, and Future Work

## Limits of the Current Build
- There are no combine recipes. The combine command and its parser support are there, but the data file defines none, so the command has nothing to make right now
- The Pygame UI is not unit tested. It is checked by hand
- There is no sound
- There is only one save slot
- No code review since this is a solo project

## What Was Completed in Sprint 1
- Win condition is fully working with a proper ending screen in Pygame
- Use command works for lantern, raft, and climbing gear
- Crafting system built with five recipes defined in JSON
- Hidden loot added behind examine interactions in multiple rooms
- All fourteen rooms polished with clear descriptions and correct exits
- Eat command added to consume food and restore HP
- Status command added to show location, health, carry weight, and rooms explored
- Save command added to save from the text input
- Torch works as an alternative cave light source
- Raft can be crafted as an alternative to finding it in the cabin
- 349 tests passing

## What Was Completed in Sprint 2
- Built the combat system with three enemy encounters using attack, eat, and flee options and a health bar
- Connected food to health so eating restores HP during and between fights
- Added easy, normal, and hard difficulty modes selectable at the start
- Finalized river and ocean player movement
- Added combat UI polish, a persistent HP bar, encounter hints, and a defeat screen
- Refactored game_state.py into smaller modules for movement, commands, combat, and save
- Fixed two bugs found in testing: the buried signal flare and the raft-only water route

## Future Work
- Add at least one NPC character
- Add basic sound effects for movement and item pickup
- Add combine recipes to use the existing combine command
- Add render tests for the Pygame UI using a dummy display

## Lessons Learned
- Separating the engine from the UI early made testing much easier and saved time later
- Storing all world data in JSON was the right call and made it fast to iterate on room design
- Writing tests alongside features rather than after caught several movement bugs early
- Tile based movement added complexity but made the map and feature system much more interesting
- Pulling crafting into Sprint 1 instead of waiting was a good decision because it gave the gather system a purpose and made the game feel more complete sooner
- Adding alternative paths like the torch and raft recipe made the game feel less linear without adding much code. The requirement system just checks for item tags instead of specific item names so it was easy to support
- Working solo means no code review but a strong test suite helps catch the kinds of bugs a second set of eyes would normally find

## Tips for Anyone Continuing This Project
- All world content lives in `data/game.json`, start there to understand the game structure
- Crafting recipes are also in `data/game.json` alongside room data
- The engine in `src/engine/` has no Pygame dependency and can be tested and run independently
- `game_state.py` is the main entry point for all commands, look at `process_command` first
- The engine was split into modules: `movement.py`, `commands.py`, `combat.py`, and `save.py` are mixed into `game_state.py`, so each system lives in its own file but shares one game state
- Run `python -m pytest tests/ -v` before making any changes to confirm all 349 tests pass
- The scripted playthrough in `tests/manual_playthrough.py` plays the whole game and is a good way to confirm nothing broke