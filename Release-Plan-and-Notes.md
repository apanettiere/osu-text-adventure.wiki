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