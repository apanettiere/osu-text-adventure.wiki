# Demo Script

## Full Playthrough Demo

**Step 1 - Start the game**
- Launch with `python pygame_main.py` from the src folder
- Select Start New Game from the menu
- Pick a difficulty: easy, normal, or hard

**Step 2 - Read the starting items**
- Type `take note` and press Enter
- Type `read note` to show the starting instructions
- Type `take machete`

**Step 3 - Gather resources and craft**
- Type `gather wood` a few times to collect wood
- Type `gather stone` to collect stone
- Type `craft list` to show the available recipes
- Type `craft knife` to craft a knife from 1 wood and 1 stone
- Type `craft spear` or `craft axe` for a stronger weapon before the fights ahead
- Type `i` to show the weapons in the inventory

**Step 4 - Check player status**
- Type `status` to show current location, health, carry weight, and rooms explored

**Step 5 - Enter the thick forest and fight the boar**
- Press the Up arrow or type `go north` several times until you enter the thick forest
- Point out that the machete gate is cleared automatically
- A feral boar attacks. Show the combat screen, attack with the weapon, and eat food if health gets low

**Step 6 - Find the hidden items in the cabin**
- Type `examine cabin`
- Point out that the lantern, raft, and climbing gear are now visible
- Type `take lantern`, `take raft`, `take climbing_gear`
- Type `i` to show the inventory

**Step 7 - Show the crafted torch alternative**
- Go south back to the clearing
- Type `gather wood` and `gather food` if not already collected
- Type `craft torch` to craft a torch from 1 wood and 1 food
- Point out that the torch can also be used as a light source in the cave just like the lantern

**Step 8 - Explore the cave**
- Go east from the clearing to the cave entrance
- Point out that the lantern or torch satisfies the light requirement
- Type `examine flat_stone` to reveal the old map
- Type `take old_map` and `read old_map`

**Step 9 - Show the eat command**
- Type `gather food` if needed
- Type `eat` to consume food and restore 5 HP
- Point out the health change in the output
- Type `status` to confirm the updated health

**Step 10 - Cross the river**
- Go west to the clearing, then south to the riverbank
- Go south again to cross using the raft
- Go north to return

**Step 11 - Show the raft crafting alternative**
- Point out that the player can also craft a raft from 4 wood and 1 stone using `craft raft` instead of finding it in the cabin
- This gives the player a second path to water areas

**Step 12 - Reach the lighthouse and win**
- Go west from the clearing to the mountain pass
- Point out that the climbing gear gate is cleared automatically
- Type `enter lighthouse`. A gaunt man attacks inside, so fight him off
- Type `enter spiral_stairs` to climb to the top
- Type `light lighthouse light` to send the SOS and trigger the win condition
- Point out the win screen with the rescue ending message

**Step 13 - Show the map**
- Start a new game or load a save to show the map
- Press M to open the full screen map
- Point out the fog of war and the @ marker showing current position
- Press M again to close

**Step 14 - Show save and load**
- Type `save` to save from the command input
- Point out that F5 also works
- Return to the main menu with ESC
- Select Continue Saved Game to show the state is restored

## Speaker Notes
- The demo should take about 3 to 5 minutes to walk through
- Focus on showing the main features in action: crafting, combat on three difficulties, eat and health, status, save, the torch and raft alternatives, water travel, and the completed win condition
- When showing crafting, mention that all recipes are defined in JSON so new ones can be added without touching code
- When showing the torch and raft alternatives, mention that these give the player multiple paths through the game instead of one fixed route
- When showing the win screen, mention that this was the highest priority fix from the Alpha release
- All 349 tests pass and cover every feature shown in this demo