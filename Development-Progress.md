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
* Win condition at the lighthouse
* Status: Complete

## Milestone 4 - Sprint 1
* Completed win condition with proper ending screen and win message in Pygame
* Fixed use command for lantern, raft, and climbing gear
* Polished all six rooms and room descriptions in JSON
* Added hidden loot behind examine interactions in multiple rooms
* Built crafting system with craft command and recipes defined in JSON
* Added five recipes: knife, spear, axe, torch, raft
* Added torch as alternative cave light source so the player has a second path to the cave
* Added raft crafting recipe (4 wood + 1 stone) as alternative to the cabin loot
* Added eat command to consume food and restore 5 HP
* Added status command to show location, health, carry weight, and rooms explored
* Added save command to save from the text input (F5 also works)
* Updated help text to mention all new commands
* Wrote 33 new tests for a total of 271 passing
* Status: Complete

## Current Focus (Sprint 2)
* Refactor game_state.py into smaller modules for movement, combat, commands, and loot
* Finalize river player movement so controls and transitions between river rooms feel smooth
* Finalize ocean player movement so the open waters area feels different from walking on land
* Build combat system with attack and flee options and a health bar
* Connect food to health so players can eat food to restore health during and between fights
* Add easy, normal, and hard difficulty modes to the main menu
* Add ASCII art for combat screens and key moments
* Write tests for all new Sprint 2 features
* Update wiki, user guide, and status report for Final Archive

## Long Term Backlog
* Add sound effects
* Add branching endings
* Expand the world with more rooms
* Improve error handling for unexpected input
* Add NPC characters