# Handoff, Reflection, and Future Work

## Limits of the Current Build
- River player movement is not finalized. The player can enter river tiles with the raft but the controls and transitions between river rooms do not feel smooth yet
- Ocean player movement has the same issue. The open waters area is large and movement needs to feel different from walking on land
- game_state.py is too large and handles too many responsibilities. It needs to be split into smaller modules before combat is added
- There is no combat system yet. Enemy encounters are planned for Sprint 2
- There is no sound
- There is only one save slot
- No code review since this is a solo project

## What Was Completed in Sprint 1
- Win condition is fully working with a proper ending screen in Pygame
- Use command works for lantern, raft, and climbing gear
- Crafting system built with five recipes defined in JSON
- Hidden loot added behind examine interactions in multiple rooms
- All six rooms polished with clear descriptions and correct exits
- Eat command added to consume food and restore HP
- Status command added to show location, health, carry weight, and rooms explored
- Save command added to save from the text input
- Torch works as an alternative cave light source
- Raft can be crafted as an alternative to finding it in the cabin
- 271 tests passing

## What I Would Do With Two More Weeks
- Build the combat system with attack and flee options and health bars for both the player and the enemy
- Connect food to health so eating restores HP during and between fights
- Add easy, normal, and hard difficulty modes to the main menu
- Finalize river and ocean player movement
- Add ASCII art for combat screens and key moments
- Refactor game_state.py into smaller modules
- Add at least one NPC character
- Add basic sound effects for movement and item pickup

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
- `game_state.py` is planned for a refactor in Sprint 2, it currently handles movement, gathering, crafting, eating, status, and save/load all in one file
- Run `python -m pytest tests/ -v` before making any changes to confirm all 271 tests pass
- The test file `test_sprint1_features.py` covers eat, status, save, torch light, and raft crafting