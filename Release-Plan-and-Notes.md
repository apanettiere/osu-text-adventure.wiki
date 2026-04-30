# Release Plan and Notes

## Alpha Release

**What is new:**
- Full six room world with working item gates
- Tile based movement with wall clamping, room transitions, and entry spawn logic
- Fog of war map screen opened and closed with M key
- Save and load via F5 or typing save
- Main menu with New Game, Continue, Reset Save, and How to Play
- Full test suite passing across parser, movement, rooms, loot, and save state
- Hidden loot revealed by examining features
- Conditional room descriptions based on carried items

**How to try it:**
```bash
git clone https://github.com/apanettiere/osu-text-adventure.git
cd osu-text-adventure
pip install pygame
cd src
python pygame_main.py
```

**Demo path:**
1. Take the note and machete in the clearing
2. Go north to the thick forest and examine the cabin to find the lantern, raft, and climbing gear
3. Take all three items
4. Go east to the cave and examine the flat stone for the old map
5. Go south to the riverbank and cross with the raft
6. Go west from the clearing and reach the mountain pass with the climbing gear
7. Examine the lighthouse

**Known issues:**
- Win condition sequence at the lighthouse is not yet fully complete
- Map feature labels can overlap in smaller rooms at some zoom levels
- The use command is not fully implemented for all items

## Sprint 1 Release

**What is new:**
- Win condition fully working with proper ending screen and message in Pygame
- Use command fixed for lantern, raft, and climbing gear
- Crafting system with five recipes defined in JSON: knife, spear, axe, torch, raft
- Torch works as an alternative light source for the cave entrance
- Raft can be crafted from 4 wood and 1 stone as an alternative to finding it in the cabin
- Hidden loot added behind examine interactions in multiple rooms beyond the clearing
- All six rooms polished with clear descriptions, correct exits, and working item gates
- Eat command consumes food and restores 5 HP
- Status command shows location, health, carry weight, and rooms explored
- Save command works from the text input in addition to F5
- Updated help text mentions all new commands
- 33 new tests added for a total of 271 passing

**How to try it:**
```bash
git clone https://github.com/apanettiere/osu-text-adventure.git
cd osu-text-adventure
pip install pygame
cd src
python pygame_main.py
```

**Demo path:**
1. Take the note and machete in the clearing
2. Gather wood and stone, then type craft knife to craft a knife
3. Type status to check health and carry weight
4. Go north to the thick forest and examine the cabin
5. Take the lantern, raft, and climbing gear
6. Go south, gather wood and food, then type craft torch
7. Go east to the cave entrance. The lantern or torch satisfies the light requirement
8. Examine the flat stone to reveal the old map
9. Go west then south to the riverbank. Go south again to cross the river with the raft
10. Go west from the clearing to the mountain pass. The climbing gear clears the gate
11. Examine the lighthouse to trigger the win condition and see the ending screen
12. Press M to view the map showing all explored areas

**Known issues:**
- River player movement is not finalized. Controls and transitions between river rooms do not feel smooth yet
- Ocean player movement has the same issue. The open waters area needs to feel different from walking on land
- Map feature labels can overlap in smaller rooms at some zoom levels
- game_state.py is too large and needs to be split into smaller modules

**What is next (Sprint 2):**
- Combat system with attack and flee options and health bars
- Food connected to health so eating restores HP during and between fights
- Easy, normal, and hard difficulty modes
- Refactor game_state.py into smaller modules
- Finalize river and ocean player movement
- ASCII art for combat screens and key moments