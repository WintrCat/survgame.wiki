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
*At the server, serverbound packets will be given a `username` parameter, as fetched from the token.*
<br><br>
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

### ChatMessagePacket
Sends a message to the room chat.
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

### ChatMessagePacket
Informs a client that a message has been sent to the room chat.
<br><br>
**Structure**
```json
{
    "type": "CHAT_MESSAGE",
    "username": "SkibidiBob23",
    "message": "hello world!"
}
```
This example informs a client that an account with the username `SkibidiBob23` has sent the message `hello world!` to the room chat. The client will update its chatbox with the new message.