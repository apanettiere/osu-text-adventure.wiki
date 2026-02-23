# System Design

## File Structure

### src/

* main.py handles the game loop  
* parser.py handles command parsing  
* loader.py loads JSON data  
* models.py defines Room and Item classes  
* game_state.py tracks player state  

### data/

* game.json stores rooms and items  

## System Flow

1. Load JSON data  
2. Create room and item objects  
3. Start game loop  
4. Accept player input  
5. Parse command  
6. Update game state  
7. Repeat until win or quit  

* Architecture diagram: TBD  

## JSON Structure

### Room Example

{
  "id": "room_id",
  "name": "Room Name",
  "description": "Room description",
  "exits": { "north": "another_room" }
}

### Item Example

{
  "id": "item_id",
  "name": "Item Name",
  "description": "Item description",
  "location": "room_id"
}

* Full schema: TBD  