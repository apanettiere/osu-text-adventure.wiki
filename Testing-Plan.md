# Testing Plan

## Testing Strategy

* Manual testing during development
* Unit tests for parser behavior
* Unit tests for movement logic
* Unit tests for inventory updates
* Test blocked room conditions
* Test win condition trigger
* Test invalid command handling

Since this is a solo project, testing is performed before merging any changes into the main branch.

All new features are manually tested first, then covered with basic unit tests when appropriate.


## What Is Tested

### Parser

* Valid two word commands
* Invalid commands
* Missing arguments
* Unsupported verbs

### Movement

* Valid directional movement
* Invalid directions
* Movement into blocked rooms
* Coordinate updates after movement

### Inventory

* Adding items to inventory
* Preventing duplicate pickups
* Displaying inventory contents correctly

### Map System

* Correct player position rendering
* Correct discovered room tracking
* Proper handling of blocked rooms

### Win Condition

* Trigger activates only when requirements are met
* Game loop exits correctly


## How to Run Tests

Run tests using:
