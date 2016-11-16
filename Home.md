## Welcome to the Zork: Room Escape wiki!

Here you will find all you need to know to beat my Zork version.

## Theme

The game starts, and you are in the middle of a strange room. How can you get out of here? You need to use your logic skills and investigate as much as you can to find the way to escape from that psycopath game.

## Map

The map is a house with one bedroom, one bathroom, a kitchen, a livingroom and a storage room.
![zork map](http://i.imgur.com/IOYNVkq.png)

You will need to solve different puzzles to find the keys until you can open the main exit of the house.

## Gameplay
The game is case sensitive for now.

### Game
* `quit` - exit the game.
* `help|h` - print basic commands in game.

### Movement
* `north|east|west|south` - to visit the other house's areas.

### Interaction
* `investigate|look` - player looks at the whole room and list every visible item.
* `investigate|look [item_name]` - player investigates the item's content. The elements from the item's content will be accesible from the room after executing this command (they will become visible).
* `use|read [item_name]` - will show the advanced description for that item if it has. 
* `pockets` - this command open player's inventory.(Pockets are limited to 3 items)
* `take [item_name]` - player takes an item from the room.
* `drop [item_name]` - player drops an item to the room.
* `drop [item_name] [item_name_destination]` - player drops an item into another item. 
* `combine [list_of_items]` - player can combine some items from its inventory by passing them throught the list. A successful combination will delete those items and create the new combinated one.
* `open [north|east|west|south] door` - player can open unlocked doors with this command.
* `open [north|east|west|south] door with [item_name]` - player can open locked doors with this command if it has the key in its inventory.
* `open [vault_name]` - player can open unlocked vaults.
* `open [vault_name] [pin]` - player can open vaults with a PIN. The elements from vault's content will be accesible from the room after executing this command (they will become visible).
* `move [a|b|c] [a|b|c]` - this command will be necessary to beat the last puzzle. It will move water from first param (source) to the second one (destination).
* `show vats` - this command will show the current state of vats.

### Special [SPOILER ALERT]
* `turn on cookers` - if player has a specific item it will turn on the cookers.
* `lift the mattress` - will reveal a key if you are in an specific room.
* `boil ice_cube` - will melt the ice revealing a key.
