Front End

The player requires two components.  First they are required to carry an Estimote beacon that is uniquely identifiable in the game system.  Second, they need to use a mobile client that can detect the beacon of their target at range and notify them, display the range as they seek the victim and enable the kill "button" when they get within a certain short enough range.  Plus the client needs to be able to communicate and receive state with the game server.  The client app also will indicate when the player has been killed, for example by playing a sound.

Back End

A central server is required to manage the game state.  There are a lot of management functions that a finished server would have to handle, many of which will be outside the scope of a weekend hackathon.

To set up game play, the system needs to know the beacon identifying information.  It then needs some method of registering different clients/players into the game and assigning them a beacon, plus a target/victim beacon.

During the game, it needs to accept and keep track of kills, reassign targets, provide some sort of status updates the the players.  Plus it needs to time and score the game.

when the game completes it needs to indicate the scores etc.


