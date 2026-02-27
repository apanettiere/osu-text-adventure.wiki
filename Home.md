OSU Text Adventure Solo Project

This wiki explains the design, architecture, and development progress of The Dark Forest, a text based adventure game built in Python.

The project focuses on clean architecture, scalable world design, and structured expansion across multiple sprints.

Project Summary

The Dark Forest is a Python 3 text adventure game.

The player wakes up alone in a dark forest and must explore connected rooms, gather resources, and eventually reach a win condition.

The game uses:

A simple two word command parser

A JSON file as the single source of world data

Object oriented design for game systems

A coordinate based world layout

A scalable movement and map system

The goal is to build a small but complete vertical slice first, then expand safely without major refactoring.

Theme

Dark survival atmosphere

Minimalist design

Simple ASCII style visuals

Clean structured interface

Setting

The player begins in a forest clearing surrounded by dangerous terrain.

Example locations:

Forest Clearing

Rushing River

Mountain Pass

Each room has:

Coordinates

Exits

A description

Optional entry requirements

Some areas may be blocked until the player has specific items.

Story Summary

The player wakes up in a dark forest with no memory of how they arrived.

By exploring the environment and gathering resources, the player uncovers paths deeper into the forest.

The long term goal is to reach a significant location and trigger a win condition.

Architecture Overview

The project is organized into three main parts:

Engine

Data

UI

Engine

Handles:

GameState

Player state

Movement logic

Parser logic

Data

All rooms are stored in game.json

JSON is the single source of truth for world structure

Each room includes:

id

name

description

exits

x coordinate

y coordinate

optional locked or required item fields

UI

Handles:

Terminal or pygame rendering

Input handling

Text log display

Core Systems
Parser

Reads simple two word commands

Splits input into verb and noun

Routes commands to handler functions

Displays error message for invalid commands

Movement

Reads exits from JSON

Validates direction

Updates player x and y coordinates

Prevents invalid movement

Inventory

Stored inside Player class

Tracks gathered resources

Supports future crafting expansion

Map System

Uses coordinate based layout

Centers on player position

Shows connected rooms

Can support blocked rooms

Sprint 3 Focus

Sprint 3 establishes the core world architecture.

Goals:

Develop three connected rooms

Finalize JSON structure

Implement coordinate tracking

Refactor movement logic

Improve map rendering

Support blocked rooms

Keep all systems scalable

This sprint builds the structural foundation for future combat, puzzles, and loot systems.
