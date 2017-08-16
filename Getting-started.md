* Clone this repo on the server and client
* Run `npm install` in the created directory on both devices
* Both devices need to be in the same network
* Run `node bin/server.js` on the server, optional: add `-p PORT` to define a custom port (otherwise the next free port above 8000 will be used)
* Run `node bin/client.js -c CONFIGURATION.json` on the client

* Server and client should find each other over bonjour and establish a websocket connection