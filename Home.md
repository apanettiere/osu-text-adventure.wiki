# OSU Text Adventure Solo Project

This wiki explains the design, structure, and progress of my text based adventure game built in Python.


# Project Summary

The Dark Forest is a Python 3 text adventure game.

* The player wakes up alone in a dark forest with no memory of how they arrived.
* The player explores connected rooms using typed commands.
* The player gathers basic resources and stores them in an inventory.
* The world starts small and expands as the player unlocks new areas.
* The game is designed to stay simple at first and grow over time.

All rooms and world data are loaded from a JSON file.

The code uses object oriented design to keep the engine clean and expandable.


# Design and Research

## Game Theme

* Theme: Dark survival exploration
* Setting: A dangerous forest with blocked paths and hidden routes
* Main objective: Explore the forest and unlock new areas by crafting or finding key items
* Win condition: Reach the end location and trigger a signal for help

## Research Summary

I reviewed examples of classic text adventure games and focused on how they organize rooms, exits, and commands.

I also researched how to implement a simple parser in Python and how to load structured room data from a JSON file.

* Sources: Class materials and general Python documentation

## Design Decisions

* Use a simple two word parser so commands stay predictable and easy to test
* Store all room data in JSON so the world can be expanded without changing code
* Use object oriented design so systems like movement, inventory, map, and puzzles can be added later
* Keep early gameplay focused on exploration and basic resource gathering
* Design blocked areas that require items later so progression is clear


# System Design

## Core Systems

### Parser

* Splits user input into action and target
* Routes commands like go, look, gather, and inventory

### World and Rooms

* Rooms are loaded from game.json
* Each room includes id, name, description, exits, and optional requirements

### Player and Inventory

* Inventory is stored on the Player object
* Tracks resources and items as simple counts

### Movement

* Uses room exits to determine valid movement
* Updates current room state when movement is valid

### Map

* Tracks discovered rooms
* Uses coordinates to display a simple 2D map overlay
* Supports blocked areas that will require items later


# Developer Setup and Conventions

## Setup

* Create and activate a virtual environment
* Install dependencies
* Run the game from the main entry point

## Conventions

* Keep engine logic separate from UI
* Keep JSON as the single source of truth for room data
* Add small unit tests for core features as they are implemented


# Testing Plan

Unit tests will cover:

* Parser behavior for valid and invalid commands
* Movement between rooms using JSON exits
* Inventory updates for gather and item pickup
* Blocked room checks when requirements are added


# Development Progress

## Completed

* Project repository created and organized
* One page design proposal completed
* Two word parser implemented
* JSON loading implemented
* Basic movement and room navigation implemented
* Basic inventory structure implemented
* Initial pygame UI foundation implemented
* Map overlay foundation started

## In Progress

* Improve the 2D map so it reflects direction and room connections clearly
* Add item markers on the map for important locations
* Expand inventory so items can be picked up from rooms
* Add one locked area example that requires an item
