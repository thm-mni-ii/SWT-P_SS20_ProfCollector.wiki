# Room-System
## Idea
We need a system that allows players to host and join into rooms for a certain game.  
In these rooms players wait until the minimum amount of players is reached and every players is ready, upon which the game is started.

## Solution
A *Room* class and *RoomPlayer* class is implemented, which represent the open rooms and the players in rooms.  
Upon any change to the current state of any room, the server updates all clients with the updated version of the rooms for this game.  
Changes that may occurr:
- **Hosting**  
  A player hosts a *Room*. He sends all necessary data to the server, which creates the room for him and adds him as a 
  *RoomPlayer*.  
   Upon receiving the updated list of the rooms, the player will see, that he is in a room and join this room.

- **Joining**  
  A players joins a *Room*. He sends all necessary data to the server, which adds him as a RoomPlayer.  
  Upon receiving the updated list of the rooms, the player will see, that he is in a room and join this room.

- **Ready Change**  
  A player sets himself as ready or not ready. He sends all necessary data to the server, which sets his state.  
  Upon receiving the updated list of the rooms, the player will see, that he is ready or not and update his GUI.

- **Leaving**  
  A player leaves a *Room*. He sends all necessary data to the server.
  - If the player, was the host of the room, the room is closed.
  - If the player was a client, he is removed from the room.  

  Upon receiving the updated list of the rooms, the player will see, that he is not in any room, but his RoomGUI is still 
  active, so he will switch back to the RoomOverview.