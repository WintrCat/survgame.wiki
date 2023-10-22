# Survgame Packet Protocol

This page is the documentation for the Survgame Packet Protocol which allows clients to connect to a WebSocket server to play on multiplayer rooms. It includes the list of each type of packet that is used by Survgame to communicate events in a room to its connected players.

## General Format
Packets on survgame are sent in JSON format and are stringified before being sent to the WebSocket server. Once they reach the server, they are parsed back into an object again to be interpreted. Every serverbound (Client -> Server) packet must have at least the two parameters `type` and `room`:
```json
{
    "type": "PACKET_TYPE",
    "room": "public"
}
```
The `type` parameter is always in screaming snake case and is an ID that describes the type of packet being sent.
<br>
The `room` parameter is the room code of the room where the packet is being sent.
<br><br>
Clientbound (Server -> Client) packets do not have a `room` attached to them but still have a `type`.
<br><br>
Where necessary, descriptions of packets in this document will use `public` as an example room code.

## Serverbound Packets

### ChatMessagePacket
Sends a message to the room chat.
**Structure**
```json
{
    "type": "CHAT_MESSAGE",
    "room": "public",
    "message": "hello world!"
}
```