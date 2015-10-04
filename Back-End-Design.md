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
    GET         /registered/MAGIC_COOKIE        Inquires whether the client is already registered
    POST 	/register 	                Registers a new client
    POST 	/handle/MAGIC_COOKIE 	        Sets the handle/name of the client player
    GET         /beacon/MAGIC_COOKIE            Gets the beacon for the player
    GET         /target/MAGIC_COOKIE            Gets the target for the player
    GET         /kill/MAGIC_COOKIE              Informs server of a kill
    GET         /gamestats
    GET         /playerstats/COOKIE

***

/registered/MAGIC_COOKIE

Protocol:GET

Intended to be called at Android client application start up.  Asks the game server whether it knows about this client/player already.

Parameter is passed as part of the URL to be parsed by Express.  The MAGIC_COOKIE needs to be unique amongst clients, MAC address is a good candidate.
Return JSON String "yes" or "no".

*** 

/register

Intended to be called if the server responds "no" to the previous Am I registered call.

Protocol:POST

Parameters a JSON array with a single String parameter named "MAGIC_COOKIE"

e.g. curl -i -X POST -H 'Content-Type: application/json' -d '{"MAGIC_COOKIE": "AA:BB:CC:DD:EE:FF"}' http://localhost:8000/register 

***

/handle/MAGIC_COOKIE
 	        
Protocol:POST

Parameters a JSON array with a single String parameter named "handle" and the value a string with the players online game name.


e.g. curl -i -X POST -H 'Content-Type: application/json' -d '{"handle": "Player Game Name"}' http://localhost:8000/handle/COOKIE  

***

/beacon/MAGIC_COOKIE

Protocol:GET

Returns a JSON object containing data about the beacon assigned to the player
{
        UUID: "DEADDEAD-DEAD-DEAD-DEAD-D1ED1ED1ED1E",
        major: 1,
        minor: 2,
        color: "blue",
        notes: "Cartoon character sticker"
}

***

/target/MAGIC_COOKIE
            
Protocol:GET

Returns a JSON object containing data about the target beacon assigned to the player
{
        UUID: "DEADDEAD-DEAD-DEAD-DEAD-D1ED1ED1ED1E",
        major: 1,
        minor: 3,
        color: "green",
        handle: "The Jackal"
}

***

/kill/MAGIC_COOKIE   
           
protocol: GET

Returns a JSON object containing data about the NEXT target beacon assigned to the player
{
        UUID: "DEADDEAD-DEAD-DEAD-DEAD-D1ED1ED1ED1E",
        major: 1,
        minor: 3,
        color: "green",
        handle: "The Jackal"
}

The kill function informs the server that the target has been killed.  The server should have enough state to know what the target was already.  It should then look up the target, and find its target.  The target of the target is then returned as the new NEXT target.

***

Installation notes

NodeJS

MacOSX download pkg from https://nodejs.org/download/release/latest/ ->
Run installer ->
Verify ->
    prompt$ node -v
    v4.1.1
    prompt$ npm -v
    2.14.4



Libraries/Packages/Modules for NodeJS

npm install express
npm install mongodb
npm install body-parser

Install mongodb http://www.mongodb.org/display/DOCS/Quickstart

***

Execution notes:

From terminal prompt (Mac OSX) first run:

mongod --config /usr/local/etc/mongod.conf

From terminal prompt in server directory run:
node server.js

***

Tutorials followed:
http://coenraets.org/blog/2012/10/creating-a-rest-api-using-node-js-express-and-mongodb/
http://expressjs.com/guide/routing.html
http://docs.mongodb.org/ecosystem/drivers/node-js/







