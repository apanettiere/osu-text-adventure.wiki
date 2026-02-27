# Design and Research

## Game Theme

* Theme: Dark survival exploration
* Setting: A dangerous forest with blocked paths such as a rushing river and mountain pass
* Main objective: Explore connected rooms and unlock deeper areas of the forest
* Win condition: Reach a final location and trigger a signal for rescue

---

## Research Summary

I reviewed examples of classic text adventure games to understand how rooms, movement, and commands are structured.

I also took inspiration from the game *A Dark Room*. That game starts very simple and slowly expands in complexity over time. I liked how it introduces mechanics gradually instead of overwhelming the player.

From that inspiration, I decided to:

* Start with a very small world
* Keep the interface simple
* Unlock features gradually
* Build systems that can expand without major rewrites

I researched how to implement a simple two word parser in Python and how to load structured world data from a JSON file.

* Sources: Class materials and Python documentation

---

## Design Decisions

* The parser will start as a strict two word system
* All room data will be stored in JSON
* Game logic will not hardcode room descriptions
* The engine will be separated from game data
* Movement will read exits directly from JSON
* The world will use a coordinate based layout for map rendering
* Inventory will be stored inside the Player class
* The architecture must allow expansion for puzzles, loot, and combat later