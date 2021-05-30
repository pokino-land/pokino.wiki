# Game Streaming

The game streaming was implemented via WebSockets using the STOMP protocol. We chose this solution because it is a well regarded solution for real-time streaming in browser games according to the community.

Our game architecture consists of four channels, which are implemented as follows:
![connection setup for game streaming](https://raw.githubusercontent.com/pokino-land/pokino/main/wiki/GameStreamingConnections.png)

where {gameId} is always variable and dependent on the game in question. This way, we can stream multiple games over the same backend at the same time.

- topic/upstream/{gameId}: on this channel, the frontend of the player that is currently throwing the ball continuously sends the game state to the backend. The backend, in turn, sends this game state to the other frontend via topic/downstream.

- topic/downstream/{gameId}: The frontend of the player that is not currently throwing the ball is listening to this topic to receive the changes in game state, so that it can render accordingly. This way, it is possible that both players see the same things at all times.

- topic/switch/{gameId}: both players listen to this channel, to which the backend sends a message when the players should switch turns. This way, we ensure that turn-taking happens in a synchronous manner via the backend, and both players always know who's turn it is.

- topic/shutdown: On the shutdown topic, a message is sent whenever the game manager in the backend recognizes that a game has ended; this message contains the id of the game in question as well as the final standings of the players. In the frontend, this message also triggers the client to move away from the game screen and back to the main menu.

