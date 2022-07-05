Given the philosophy guidelines in the project, and the nature of the games this server is meant to create, you might wonder when it would ever be acceptable to use the insecure and open Data endpoints, rather than the SecureData endpoints. Once you've gone through the effort of using SecureData, there often feels like there's not much that would be useful to sit simply in the unencrypted Data endpoints.

For any project that would involve a commercial scope, it's pretty hard to see where you wouldn't use SecureData behind a custom plugin with external access to all the other endpoints disabled. There's several scenarios that would justify using Data over SecureData, though. Nearly all of them involve a small scope that in itself minimizes the amount of exposed data to begin with, and assumes the game still adheres to good practices with the data being stored.

* You're testing the project out, to see how you could make a location-based game. There's little reason to jump through the extra hoops if you're just following along on an example, tutorial, or experimenting.
* * Example: rewriting Hypothesis in an engine of your choice to confirm your server and client work together.
* Your game doesn't actually expose any player-specific data. If you store nothing on an individual player, and just that an interaction with a place was triggered, there's not much need to keep that data hidden.
* * Example: A game tracks how often a location gets tagged, but not who does the tagging. All that matters is the place was tagged in the last 24 hours to keep resource generation going.
* The game has a very limited number of players, all of whom have high trust with each other, on a client and server not exposed to the public.
* * Example: A wedding proposal disguised as a cross-city scavenger hunt. 
* * Example: 4 friends run a private server to see who hikes more trails than the others.
* The game covers an area very small and busy, so that data changes frequently
* * Example: Teams playing Paint The Town in a small college residential quad.
* The game takes place over a short period of time as part of an event, and the server is destroyed/inaccessible afterwards.
* * Example: A bar crawl down one street during a festival, where the server stores interactions with locations.
* * Example: A LARP event uses the server to translate real-world locations into in-game locations names for a 4-hour long game.
* The server handles all interactions through a custom plugin, and uses Data on non-private/non-location data for performance reasons.
* * Example: Records on a location such as total visits, total interactions, other gameplay values, are kept in Data to skip encrypting/decrypting on frequently access data. (NOTE: tracking total unique visitors would require tracking players, and if necessary to track at all must not be stored unencrypted even with outside access to the Data endpoint disabled)
* The Server is a read-only data store for the client. If data is never written, there's no need for secure data.
* * Example: A scavenger hunt game that only tracks progress on the client.
* * Example: A historical tour app that provides information at the site you're standing near.
* * Example: PraxisMapper is used to supply map tiles to a client instead of Google Maps or MapBox, and isn't used for data storage at all.