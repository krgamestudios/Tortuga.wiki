An unmodified client must be able to connect to any server, be it vanilla, custom or modded.

-------------------------
### Server Requirements

The server needs to handle the following content.

* server name
* server version
* maximum player count
* logon/logoff protocol
* maintaining the client list (dropouts)
* persistent player data

#### Game Resource Distribution

If the client lacks a resource, the server needs to transmit that resource to the client.

* map data
* tilesets
* sprites
* sound effects
* music

#### World Maps

The maps on a server are called rooms. For the data format, See [maps](wiki/maps).

* overworld, connecting different locations
* dungeons, possibly instanced
* player owned pirate ships, which in turn can travel around the sea
* any numer of possible rooms running at the same time
* collision detection in each room

#### Game Events

This is an ambiguous section, covering several situations.

* instanced dungeons
* player combat
* timed events
* locational events

#### Active Entities

All entities on the server have a unique, unsigned index.

* players
* monsters
* combat instances
* pirate ships
* loot drops

-------------------------
### Server Architecture

#### Modules

* server metadata
	* name
	* version
		* distribution (official vs custom/name of the owner)
		* major.minor.patch
		* available map packs, resources, etc.
	* player count
	* maximum player count
* global client list
* global player list
* global room list
* global combat list

#### Client Information

* client index
* channel
* address
* last contact time
* ping count (number of times this client has been pinged, disconnect if it's too high)
* player index

#### Player Information

* player index
* username
* avatar index
* current location
* inventory list
* equipment list
* friends list

#### Room Information

* room index
* map data
* player list
* monster list
* combat list

#### Combat Information

* combat index
* player list
* monster list
* origin room

-------------------------
### Client Requirements

The client needs to handle the following content.

* user settings
* logon/logoff protocol
* resource downloading/loading
* user input
* rendering the resources
* player index
* player list
* monster list

-------------------------
### Client Architecture

#### Scenes

* SplashScreen: start of the program
* MainMenu: program hub
* OptionScreen: configuration saved on exit
* Lobby: find available servers
	* ping the network
	* phone home
* InWorld: the player is on the map
* InCombat: the player is in combat

#### Modules

* Map Loader
* player
