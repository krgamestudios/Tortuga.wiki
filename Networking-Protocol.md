These are the basic networking protocols used by the client and server
programs.
This page details the _current_ working version, it omits planned features.

## Packet Types

The declaration of this  list can be found in libs/common/packet_type.hpp.

```
 0: none
 1: ping
 2: pong
 3: broadcast request
 4: broadcast response
 5: join request
 6: join response
 7: disconnect
 8: syncronize (unused)
 9: player new (unused)
10: player delete (unused)
11: player move (unused)
```

-------------------------
## Procedures

Connecting to and disconnecting from a server:

1. The client enters the Lobby scene and sends a BroadcastRequest
2. The server responds with a BroadcastResponse (including the server's name)
3. The client selects a server from the list of responses and sends a
JoinRequest to that server
4. The server either ignores the request, or adds the client to it's internal
client list and responds with a JoinResponse (including the new client's index)
5. When the client receives the response, it switches from the Lobby scene to
the InWorld scene.
6. Pressing the escape key on on the client (while in the InWorld scene) will
send a Disconnect message, and will switch the client to the MainMenu scene.
7. When the server receives the Disconnect, it will send another (at this stage
redundant) Disconnect to the client, and remove it from the list of clients.

