These are the basic networking protocols used by the client and server programs.

#### Packet Types

* none "problem"

* ping "are you there?"
* pong "I am here"
* broadcast request "what servers are available?"
* broadcast response "I am available"
* join request "can I play? here's my data"
* join confirm "yes, here's your data"
* disconnect "I/you need to go"

* synchronize "send me all of the data you've got"
* player new "create this player at this location"
* player delete "delete this player"
* player move "this is the player's new movement data"

#### Procedures

connecting to a server:

* client sends a broadcast
* server responds with data (name, version)
* client sends a join request
* server responds with data (player index, resource list)
* client switches to resource loading/game mode
* client sends sync request

in the game:

* either sends player new command
* either receives player new command; server relays this command
* either sends player delete command
* either receives player delete command; server relays this command
* either sends player move command
* either receives player move command; server relays this command