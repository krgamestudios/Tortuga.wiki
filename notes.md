## Notes

The server holds the ultimate version of the world. The server has to handle log ons, logoffs, and world simulation. To do this, the server needs some sort of database system. I'd like to use something that is quick and efficient, which means that I'd probably end up using SQLite or something similar.

Any vanilla game client should be able to connect to any vanilla game server, regardless of how much that server has been customized. If a server's code has been modified, I might need scripts or something.

Monster AI/other world effects should be controlled with customizable scripts.

Should the server program have a UI? Or at least allow some sort of input at the terminal?

## Server Outline

This is what a vanilla server needs to handle

...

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

