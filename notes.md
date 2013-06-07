## Notes

The server holds the ultimate version of the world. The server has to handle log ons, logoffs, and world simulation. To do this, the server needs some sort of database system. I'd like to use something that is quick and efficient, which means that I'd probably end up using SQLite or something similar.

Any vanilla game client should be able to connect to any vanilla game server, regardless of how much that server has been customized. If a server's code has been modified, I might need scripts or something.

Monster AI/other world effects should be controlled with customizable scripts.

Should the server program have a UI? Or at least allow some sort of input at the terminal?

## Server Outline

This is what a vanilla server needs to handle

* server name
* player cap
* maintaining the client list
* persistent player data

#### Game Resources

* resource distribution
* map data
* scripts
* tilesets
* sprites
* sound effects
* music

#### World Maps

* each game map is paged, giving free movement
* overworld (world backbone)
* dungeons (instanced?)
* player owned pirate ships
* other possible accessible locations
* collidable flags

#### Game Events

* Misc events
* Player combat is instanced, but players can drop in/out from the map

#### Active Entities

all entities have a unique, unsigned index

* players
* pirate ships
* monster intelligence
* loot drops
* combat instances

#### Player Information:

* username
* handle
* avatar index
* player index
* inventory
* equipment
* friends list
* banned


#### Item Information:
* item index
* name

#### Equipment
* ???

