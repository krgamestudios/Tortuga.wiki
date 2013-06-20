### Overall Requirements

An unmodified client must be able to connect to any server, be it vanilla,
custom or modded.
A server must allow the client to operate correctly.
If any information causes issues, it must be resolved.
If the source of the issue is the vanilla software, than that is the
developer's responsibility to bring the software into line with the expected
features.
If however, the problem is caused by modified software or assets, than it is
the responsibility of the server operator to resolve the issue.

-------------------------
### Server Requirements

The server needs to handle the following content.

* server name
* server version (including host name & modification status)
* maximum player count
* logon/logoff protocol
* maintaining the client list (handling dropouts)
* persistent player data (in a database or custom format)

#### Game Resource Distribution

If the client lacks a resource, the server needs to transmit that resource to
the client upon connection.
Resources transmitted include but are not limited to:

* map data
* graphical assets
	* tilesets
	* sprites
* audio assets
	* sound effects
	* background music
* scripts
	* AI scripts
	* locational triggers

#### World Maps

The maps on a server are called rooms. For the data format, See
[map file format](wiki/map-file-format).
This is an example of the structure that a server's world can have. This isn't
a requirement, but it can offer the easiest solutions.

* a singular "overworld", connecting different locations
* dungeons, possibly instanced
* player owned locations, like pirate ships, depending on a server's theme
* any number of possible rooms running at the same time
* each room is it's own little world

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
* pirate ships/vehicles
* loot drops

-------------------------
### Server Architecture

#### Modules

* server metadata
	* server name
	* version
		* distribution (official vs custom/name of the owner)
		* major.minor.patch
		* available map packs, resources, etc.
	* player count
	* maximum player count
* global client list
* global player list
* global room list
* global combat list -?

#### Client Information

* client index
* player index
* channel/address
* last contact time (ping/keep alive)
* ping count (number of times this client has been pinged, disconnect if it's
too high)

#### Player Information

* player index
* client index
* handle
* avatar
* current location (room, coords)
* inventory list
* equipment list
* friends list

#### Room Information

* room index
* map data
* player list
* monster list
* combat list
* loot drop list

#### Combat Information

* combat index
* room index
* player list
* monster list

-------------------------
### Client Requirements

The client needs to handle the following content.

* user settings (name, avatar, etc.)
* logon/logoff protocol
* resource downloading/loading
* user input
* drawing to the screen
* playing the correct information
* client index
* player index
* room data
	* player list
	* monster list
	* etc.

-------------------------
### Client Architecture

#### Scenes

* SplashScreen
	* start of the program
	* load the boilerplate resources
	* display the kr-studios logo
* MainMenu
	* program hub
* OptionScreen
	* custom config saved on exit
* Lobby
	* find available servers
		* broadcast to the network
		* phone home -?
* InWorld
	* the player is in a room
	* walk around the map
	* communicate with others on the map
* InCombat
	* the player is in combat
	* return to the original room when finished

#### Modules

* map system
* players
