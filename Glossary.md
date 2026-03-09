# Glossary

| Term | Definition |
| --- | --- |
| Item gate | A blocked room entrance that requires the player to carry a specific item before entry is allowed |
| Fog of war | A map feature where unexplored tiles are hidden until the player physically walks through them |
| Tile based movement | Movement where the player steps one tile at a time across a room grid rather than teleporting instantly between rooms |
| Loot | Items placed in a room that the player can pick up |
| Hidden loot | Loot that is not visible until the player examines a specific feature in the room |
| Feature | A named point of interest in a room that the player can examine for clues or to reveal hidden items |
| Room transition | The moment the player steps through an exit wall and enters a connected room |
| Entry spawn | The tile position the player appears at when entering a room, determined by which direction they traveled from |
| Snapshot | A dictionary of all game state used to save and restore progress |
| Parser | The module that reads typed input and converts it into a verb and target for the engine to process |
| Verb | The action part of a command, for example go, take, examine, or read |
| Target | The subject of a command, for example north, machete, or cabin |