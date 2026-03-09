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

I also researched how to implement a two word parser in Python and how to load structured world data from a JSON file.

- Sources: Class materials and Python documentation

## Design Decisions

- The parser uses a two word system so commands stay predictable and easy to test
- All room data is stored in JSON so the world can be changed without touching code
- Game logic never hardcodes room descriptions, item names, or exit connections
- The engine is fully separated from the Pygame UI so each can change independently
- Movement reads exits directly from the JSON room definitions
- The world uses a coordinate based layout so a 2D map can be generated from room positions
- Inventory is stored inside the Player class as a dictionary of item counts
- The architecture is designed to support puzzles, loot, crafting, and combat as later additions