Back end needs to be a server that runs continually and accepts requests.

One possibility is to implement this in NodeJS.


Information

What does the server know?

Assume, at first, it manages one single game.
It knows how many beacons it manages and their identities.
It knows how many players are playing and their identities.
It know which player is assigned which beacon.
It knows which player is assigned which target beacon/player


***


The full API for the bluetooth assassin server application consists of the following methods:

    Method 	URL 	                        Action
    GET     /registered/MAGIC_COOKIE        Inquires whether the client is already registered
    POST 	/register 	                Registers a new client
    POST 	/handle/MAGIC_COOKIE 	        Sets the handle/name of the client player
    GET     /beacon/MAGIC_COOKIE            Gets the beacon for the player
    GET     /target/MAGIC_COOKIE            Gets the target for the player
    GET     /kill/MAGIC_COOKIE              Informs server of a kill
    GET     /gamestats
    GET     /playerstats/COOKIE

***

/registered/MAGIC_COOKIE

Intended to be called at Android client application start up.  Asks the game server whether it knows about this client/player already.

Parameter is passed as part of the URL to be parsed by Express.  The MAGIC_COOKIE needs to be unique amongst clients, MAC address is a good candidate.
Return JSON String "yes" or "no".

*** 

/register

Intended to be called if the server responds "no" to the register call.
Protocol :POST
Parameters a JSON array with a single String parameter named "MAGIC_COOKIE"

e.g. curl -i -X POST -H 'Content-Type: application/json' -d '{"MAGIC_COOKIE": "AA:BB:CC:DD:EE:FF"}' http://localhost:8000/register 

***




***

Installation notes

MacOSX download pkg from https://nodejs.org/download/release/latest/ ->
Run installer ->
Verify ->
    prompt$ node -v
    v4.1.1
    prompt$ npm -v
    2.14.4










