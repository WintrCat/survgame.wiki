Survgame allows players to connect to multiplayer rooms so that they can play the survival game together and use the corresponding chat room. This page describes the protocol used to establish connections to Survgame, add clients to a particular room, and broadcast events in the game to the clients in its room.

# Connecting to Survgame
Survgame uses a singular WebSocket server that clients can connect to in order to join any open room on the platform. This socket server is exposed at the endpoint `/api/socket` and you are able to connect to this in the same way that you would with any other WebSocket server:
```js
let socket = new WebSocket("wss://surv.wintrcat.uk/api/socket");
```
At this point, your client is connected to Survgame, but you are not currently in any room. 
