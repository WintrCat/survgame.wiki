This page is the documentation for the Survgame Packet Protocol which allows clients to connect to a WebSocket server to play on multiplayer rooms. It includes the list of each type of packet that is used by Survgame to communicate events in a room to its connected players.

## Connecting to a room
Before you send packets to the Survgame socket server you will need to establish a connection to it. The socket server runs on the endpoint `/api/socket` and you can pass its URL when instantiating a `WebSocket` object on the client-side. Once the connection has been opened (you can use the `open` event to ensure this) you can start sending packets to the server.
```js
const socket = new WebSocket("<ws or wss>://<survgame hostname>/api/socket");
socket.addEventListener("open", () => {
    socket.send(JSON.stringify({
        "type": "CHAT_MESSAGE",
        ...
    }));
});
```
Now that you are connected to the socket server, you need to send a `JoinPacket` in order to have your client join a particular room. Its required parameters are [here](https://github.com/WintrCat/survgame/wiki/Packet-Protocol#joinpacket).

## General Format
Packets on survgame are sent in JSON format and are stringified before being sent to the WebSocket server. Once they reach the server, they are parsed back into an object again to be interpreted. 
<br><br>
Every serverbound (Client -> Server) packet must have at least these three parameters:
```json
{
    "type": "PACKET_TYPE",
    "room": "public",
    "token": "45856e6a-9450-4489-b3c7-03dd21f4b934"
}
```
The `type` parameter is always in screaming snake case and is an ID that describes the type of packet being sent.
<br>
The `room` parameter is the room code of the room where the packet is being sent.
<br>
The `token` parameter is the session token of the client, used to authenticate the player.
<br><br>
Clientbound (Server -> Client) packets do not have a `room` or `token` attached to them but still have a `type`.
<br><br>
Where possible, examples of packets in this document will omit the `token` and `room` parameters for simplicity, but when you send them yourself you will need to ensure that you include them.

## Serverbound Packets

### JoinPacket
Adds a client to a given room. This packet must be sent before any other packets.
<br><br>
**Structure**
```json
{
    "type": "JOIN"
}
```
The username is fetched from the attached token at the server, so a `username` parameter is not required.

### ChatMessagePacket
Sends a message to the room chat. Note that at the server, `<` and `>` are automatically removed from the message to prevent XSS.
<br><br>
**Structure**
```json
{
    "type": "CHAT_MESSAGE",
    "message": "hello world!"
}
```
This example sends the message `hello world!` to the room chat. All connected players will be able to see this message.

## Clientbound Packets

### JoinPacket
Informs a client that another client has joined the room.
<br><br>
**Structure**
```json
{
    "type": "JOIN",
    "username": "WintrCat"
}
```
This example informs a client that an account with the username `WintrCat` has joined the room they are currently connected to.

### QuitPacket
Informs a client that another client in their room has disconnected. Note that there is no serverbound packet for this; a disconnection from the room is detected automatically by the server upon the closure of a WebSocket connection.
<br><br>
**Structure**
```json
{
    "type": "QUIT"
    "username": "WintrCat"
}
```
This example informs a client that an account with the username `WintrCat` has left the room they are currently connected to.

### ChatMessagePacket
Informs a client that a message has been sent to the room chat.
<br><br>
**Structure**
```json
{
    "type": "CHAT_MESSAGE",
    "username": "WintrCat",
    "message": "hello world!"
}
```
This example informs a client that an account with the username `WintrCat` has sent the message `hello world!` to the room chat. The client will update its chatbox with the new message.