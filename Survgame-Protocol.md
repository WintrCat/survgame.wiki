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
Packets on survgame are sent in JSON format and are stringified before being sent to the socket server. Once they reach the server, they are parsed back into an object again to be interpreted. 
<br><br>
Every serverbound (Client -> Server) packet must have at least these two parameters:
```json
{
    "type": "PACKET_TYPE",
    "token": "45856e6a-9450-4489-b3c7-03dd21f4b934"
}
```
The `type` parameter is always in screaming snake case and is an ID that describes the type of packet being sent.
<br>
The `token` parameter is the session token of the client, used to authenticate the player.
<br><br>
Clientbound (Server -> Client) packets do not have a `token` attached to them but still have a `type`.
<br><br>
Where possible, examples of packets in this document will omit the `token` parameter for simplicity, but when you send them yourself you will need to ensure that you include it in order to authenticate yourself.

# Serverbound Packets

## JoinPacket
Adds the sender client to a room given its room code.
<br><br>
**Structure**
```json
{
    "type": "JOIN",
    "room": "public"
}
```
This example sends a request to join a room with the room code `public` (the Survgame Public room).

## PlayerFetchPacket
Requests the usernames of connected players in a room.
<br><br>
**Structure**
```json
{
    "type": "PLAYER_FETCH"
}
```
This packet does not broadcast its clientbound equivalent to the rest of the room, but rather the sender client only.

## ChatMessagePacket
Sends a message to the chat room.
<br><br>
**Structure**
```json
{
    "type": "CHAT_MESSAGE",
    "message": "hello world!"
}
```
This example sends the message `hello world!` to the chat of the room the client is currently in.

# Clientbound Packets

## JoinPacket
Informs a client that a new client has joined the room they were in.
<br><br>
**Structure**
```json
{
    "type": "JOIN",
    "username": "tophatcat"
}
```
This example informs a client that a new client with the username `tophatcat` has joined the room. The client will add a system message to the room chat when it receives this type of packet.

## QuitPacket
Informs a client that another client in its room has now left the room.
<br><br>
**Structure**
```json
{
    "type": "QUIT",
    "username": "tophatcat"
}
```
This example informs a client that another client in its room with the username `tophatcat` has now left the room. There is no serverbound version of this packet, as a client leaving a room is detected automatically by the server upon the closure of a WebSocket connection. The client will add a system message to the room chat when it receives this type of packet.

## PlayerFetchPacket
Informs the sender client of the players connected to its room.
<br><br>
**Structure**
```json
{
    "type": "PLAYER_FETCH",
    "players": ["tophatcat", "offsponge"]
}
```
This example informs the sender client that two players `tophatcat` and `offsponge` are connected to its room. Note that this list also includes the username of the sender client.

## ChatMessagePacket
Informs a client that a new chat message has been sent to the room chat.
<br><br>
**Structure**
```json
{
    "type": "CHAT_MESSAGE",
    "username": "tophatcat",
    "message": "hello world!"
}
```
This example informs a client that a player with the username `tophatcat` has sent the message `hello world!` to the room chat. Upon receiving this packet, the client will add the message as HTML to the room chat.
