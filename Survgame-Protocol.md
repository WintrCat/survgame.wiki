Survgame allows players to connect to multiplayer rooms so that they can play the survival game together and use the accompanying chat room. This page describes the protocol used to establish connections to Survgame, add clients to a particular room, and broadcast events in the game to the clients therein.

# Connecting to Survgame
Survgame uses a singular WebSocket server that clients can connect to in order to join any open room on the platform. This socket server is exposed at the endpoint `/api/socket` and you are able to connect to this in the same way that you would with any other WebSocket server:
```js
let socket = new WebSocket("wss://surv.wintrcat.uk/api/socket");
```
At this point, the client is connected to Survgame but it is not in any room. Since the client hasn't joined any room yet, the server will reject all of its packets until it receives a `JoinPacket` signalling its connection to a room. This type of packet contains the room code of the room the client would like to join, the session token of the client and an ID describing what type of packet it is. The specific structure and format of different types of packets can be found later in this document.
<br><br>
Once the server receives the packet, it checks the validity of the provided session token and closes the connection if it is not associated with any account. Additionally, if it detects a packet other than a `JoinPacket` when the packet sender has not already sent one previously, the connection will be closed by the server. Finally, the server searches for active event listeners that are listening for packets of the received type, and invokes their functions. In the case of join packets, the server will create a `Player` object for the client and then attempt to add it to the requested room. If there are no open rooms with the given room code, the connection will be closed.
<br><br>
Now that the client has initialised a `Player` object and is in the room, it can start to send other types of packets in order to interact with the room.

# General Packet Format
Packet
