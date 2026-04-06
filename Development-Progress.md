Here is the exact same format with the updates:

---

# Development Progress
## Milestone 1 - Project Setup
* Repository created and organized
* Folder structure created with src, engine, data, and tests directories
* JSON schema designed and implemented with rooms, items, features, and requirements
* One page design proposal completed
## Milestone 2 - Core Engine
* Two word parser implemented with shortcuts, two word targets, and natural language phrases
* Tile based movement with wall clamping and room transitions
* Blocked room logic with item gate messages
* Entry spawn position calculated from travel direction
* Inventory implemented as item counts on the Player class
* Item pickup from room loot
* Hidden loot revealed by examining features
* Conditional room descriptions based on carried items
* Gather system for wood, stone, and food
* Save and load via snapshot
* Full test suite passing across parser, player, rooms, movement, loot, and save state
## Milestone 3 - Alpha Release
* Pygame UI with scrolling text log and command input
* Full screen fog of war map screen (press M)
* Main menu with New Game, Continue, Reset Save, and How to Play
* Six room world with working item gates
* Win condition trigger at the lighthouse
* Status: Complete
## Current Focus (Sprint 1)
* Completing the win condition end game sequence and win screen
* Fixing the use command for the lantern, raft, and climbing gear
* Finalizing map and room designs across all six rooms
* Adding hidden loot behind examine interactions in multiple rooms
* Building the crafting system with a craft command and JSON-defined recipes
## Backlog (Sprint 2)
* Build combat system with attack and flee options and a health bar
* Connect food to health so players can eat food to restore health during combat
* Add difficulty levels with easy, normal, and hard modes on the main menu
* Add ASCII art for combat screens
* Refactor game_state.py into smaller modules for movement, combat, and commands
* Update wiki, user guide, and status report for the Final Archive
* Final test pass to cover all Sprint 2 systems
## Long Term Backlog
* Add sound effects
* Add branching endings
* Expand the world with additional rooms
* Improve error handling for unexpected input