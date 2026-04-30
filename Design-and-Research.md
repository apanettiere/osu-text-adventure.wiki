# Design and Research

## Game Theme
- Theme: Dark survival exploration
- Setting: A dangerous forest with blocked paths such as a rushing river and a sheer mountain cliff
- Main objective: Explore connected rooms and unlock deeper areas by finding the right items
- Win condition: Reach the lighthouse on the mountain pass and trigger a signal for rescue

## Research Summary
I reviewed examples of classic text adventure games to understand how rooms, movement, and commands are structured.

I also took inspiration from the game A Dark Room. That game starts very simple and slowly expands in complexity over time. I liked how it introduces mechanics gradually instead of overwhelming the player at the start.

From that I decided to:
- Start with a very small world and one clear goal
- Keep the interface simple with short typed commands
- Unlock new areas gradually as the player finds items
- Build systems that can expand without major rewrites

For the crafting system I looked at how other text games handle resource loops. The key takeaway was that gathering needs to feed into something the player actually uses. Without crafting, the gather command collects wood, stone, and food but none of it matters. Adding recipes that turn those resources into tools gives gathering a purpose and connects it to progression.

For the alternative paths (torch for the cave, craftable raft for water) I looked at how games like Zelda and Metroid handle item gating. Those games often give the player more than one way into an area so the world feels open even though it is structured. I applied the same idea on a smaller scale by letting crafted items satisfy the same requirements as found items.

I also researched how to implement a two word parser in Python and how to load structured world data from a JSON file.

- Sources: Class materials, Python documentation, and A Dark Room by Doublespeak Games

## Design Decisions

### Core Architecture
- The parser uses a two word system so commands stay predictable and easy to test
- All room data is stored in JSON so the world can be changed without touching code
- Game logic never hardcodes room descriptions, item names, or exit connections
- The engine is fully separated from the Pygame UI so each can change independently
- Movement reads exits directly from the JSON room definitions
- The world uses a coordinate based layout so a 2D map can be generated from room positions
- Inventory is stored inside the Player class as a dictionary of item counts

### Crafting System
- Crafting recipes are defined in JSON so new recipes can be added without changing Python code
- The craft command checks the player inventory against the recipe requirements before producing the item
- If the player is overencumbered the crafted item drops in the current room for later pickup
- Current recipes: knife (1 wood + 1 stone), spear (2 wood + 1 stone), axe (2 wood + 2 stone), torch (1 wood + 1 food), raft (4 wood + 1 stone)

### Alternative Paths
- A crafted torch satisfies the cave light requirement the same way the lantern does
- A crafted raft works the same as the cabin loot raft for crossing water
- Both alternatives let the player reach areas without following the single intended route
- The requirement system checks for any item tagged with the right property instead of checking for a specific item name

### Player Commands
- eat or consume uses gathered food to restore 5 HP
- status or stats shows current location, health, carry weight, and rooms explored
- save writes the current game state to disk from the command input (F5 also works)
- help text was updated to mention all new commands

### Win Condition
- The examine lighthouse command in the mountain pass triggers the full ending sequence
- A win screen is displayed in Pygame with a short ending message
- The player can quit or return to the main menu from the win screen
- This was the highest priority fix from the Alpha release

### Sprint 2 Planned Design
- Combat will use a simple attack and flee loop with health values for both the player and the enemy
- Food will restore health during and between fights, tying the gathering system to combat survival
- Difficulty levels will control enemy damage, starting health, and resource availability through a multiplier applied at game startup
- game_state.py will be split into smaller modules before combat is added so movement and action handling are cleanly separated