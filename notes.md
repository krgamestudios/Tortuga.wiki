## Notes

The server holds the ultimate version of the world. The server has to handle log ons, logoffs, and world simulation. To do this, the server needs some sort of database system. I'd like to use something that is quick and efficient, which means that I'd probably end up using SQLite or something similar.

Monster AI/other world effects should be controlled with customizable scripts/specific file formats.

Should the server program have a UI? Or at least allow some sort of input at the terminal?

#### Template Item Information:
* item type index
* name
* effect...

#### Template Item Information:
* item index
* item type
* quantity


#### Equipment
Equipment should be items, but should the item object be placed in the equipment slot when it's equiped? Or should the slot gain certain traits, and the item is removed from the game?

#### Scratchings

* active time vs wait time battle system
* the terrain you fight on affects the strength of spells and attacks

Server Room:
* constructor
* destructor
* roomIndex
* game map
* player list
* monster list
* combat entrance list

Multithreading the network packets:
* queue
* function to push to the queue
* function to retreive from the queue
* Get the client running first


I read in an article about magic being affected by the environment. What if in the ATB system, magic was affected by what type of terrain you were fighting on? Like, if you were in a volcano, fire magic was more powerful, but ice magic was weaker?

Unless you had an ice crystal to draw magic from, which makes up for the lack of ice magic sources, but the crystals only had limited amount of uses?