Controllers

# Admin:

The Admin controller will be the endpoint in a future release for the commands an admin can issue. Expected to be locked to localhost or commands with a special, separate password set in a config. Has one specific command in Release 8

/MaintMessage/{message} - Updates the maintenance message on a running server, locking it out to non-admins on anything but an empty string. Resets back to the value in appsettings.json on a server restart.

# AdminView:

The AdminView controller handles providing the webpages to the admin to view and manage the server. 

Index/ - See the AdminView main page and the options available. Provides 2 links to expire maptiles and reset styles to default values.


GetAreaInfo/{plusCode}/{filterSize}/ - Draw a specific PlusCode tile, report on time to draw it, and how many database entries were needed to draw it. filterSize is optional, and hides objects with a smaller drawSizeHint value than filterSize if provided.

GetMapTileInfo/{zoom}/{x}/{y} - Draw a specific map tile, using SlippyMap values, report on time to draw it, and how many database entries were needed to draw it.

GetPlaceInfo/{sourceElementId}/{sourceElementType} - Draw a specific place, using its OpenStreetMap element ID and type (1 = point, 2 = way, 3 = relation), and report on stats related to it. Drawn at game tile scale, up to a max of 2000x2000 pixels, and counts elements in the drawing area.

GetPlaceInfo/{privacyId} - As above, but uses the GUID assigned to it by the PraxisMapper instance in use.


# Data:

The Data controller handles the majority of the gameplay related requests. Primarily used for attaching key-value pairs to a place, area, or player. 
These are REST endpoints, so you can load data with a GET request and save data to the server with PUT when applicable. 
PraxisMapper strongly suggests not attaching a player and a location together on the server, and will attempt to enforce this philosophy through code. 
Interactions are acceptable, but you should avoid having enough data on the server to track a specific individual's movement. Do not connect a player and a location on the server.
All /Increment endpoints work with doubles for numeric values.

ACCEPTABLE INSECURE EXAMPLES: Set a Place's color to a player's team. Increment a 'total visits' counter for a place, Adding to a player's score for visiting a certain type of place. Removing a defeated monster from the map.

UNACCEPTABLE INSECURE EXAMPLES: Set a Place as a player's 'Home Base', save a PlusCode on game start as a player's starting location, displaying which PlusCode or Place a player last interacted with. Announcing which player defeated a monster to all players.
All of the unacceptable examples are fine for a game, ONLY IF that data is on the acting player's device and not the server OR you use the SecureData controller instead, with a password that only the player can use to confirm the status.

All GET endpoints return a blank string is a value is not present in the server's database.

elementId will always be a Guid for the items privacyId in the DB.

{expiresIn} is optional on the PUT endpoints, its a number of seconds for data to remain valid. If absent, data is permanent until replaced.


## GET:

Area/{plusCode}/{key} - Loads the value for a given key attached to a PlusCode. 

Area/All/{plusCode} - Loads all key/value pairs attached to a given PlusCode. Results are 1 entry per line, in "PlusCode|key|value" format

Center/{elementId} - Returns the center point of the requested element as a lat/lon pair, separated by a pipe character.

Distance/{elementId}/{lat}/{lon} - Return the distance in degrees from the given lat/lon pair to the requested element.

Global/{key} - Loads the value for a given key from the global set.

Place/{elementId}/{key} - Loads the value for a given key attached to a Place

Place/All/{elementId} - Loads all key/value pairs attached to a given Place. Results are 1 entry per line, in "PlaceId|key|value" format

Player/{accountId}/{key} - Loads the value for a given key attached to a player. 

Player/All/{accountId} - Loads all values for a given player. Results are 1 entry per line, in "accountId|key|value" format

Score/{elementId} - Calculates a default score for a Place, which is the # of Cell10s it is long (for a line) or covers in surface area. (for a closed shape).

ServerBounds/ - Loads the boundaries of the gameplay area for a server as pipe separated doubles in a string, format "south|west|north|east". The server will reject requests from outside this area. The value is set during database creation, and is a rectangle covering all OSM Elements in the database.

Terrain/{plusCode}/{styleSet} - For each Cell10 in the given PlusCode, gets the info on the smallest intersecting Place. 1 line per Cell10, format "Cell10|PlaceName|gameElementName|privacyID".  styleSet is optional, defaults to 'mapTiles'.

Terrain/All/{plusCode}/{styleSet} - For each Cell10 in the given PlusCode, gets the info on all intersecting Places. 1 line per Element per Cell10, format "Cell10|PlaceName|gameElementName|privacyID". styleSet is optional, defaults to 'mapTiles'.

## PUT:

Area/{plusCode}/{key}/{value}/{expiresIn} -  Saves a key/value pair to the server attached to a PlusCode. Cannot be a player's deviceId.

Area/Increment/{plusCode}/{key}/{changeAmount} - For a PlusCode's key/value pair, change the numerical value by changeAmount. Ensures that all simultaneous requests to Increment this value will be applied correctly.

Global/{key}/{value} - Saves a key/value pair to the server's global set without reference to anything else. Cannot be a combination of a player's deviceId and a PlusCode or a PlaceId.

Global/Increment/{key}/{changeAmount} - For a global key/value pair, change the numerical value by changeAmount. Ensures that all simultaneous requests to Increment this value will be applied correctly.

Place/{elementId}/{key}/{value}/{expiresIn} -Saves a key/value pair to the server attached to a Place. Cannot be a player's deviceId.

Place/Increment/{elementId}/{key}/{changeAmount} - For a Place's key/value pair, change the numerical value by changeAmount. Ensures that all simultaneous requests to Increment this value will be applied correctly.

Player/{accountId}/{key}/{value}/{expiresIn} - Saves a key/value pair to the server attached to a player's deviceId. Cannot be a PlusCode or a Place's ID.

Player/Increment/{accountId}/{key}/{changeAmount} - For a players key/value pair, change the numerical value by changeAmount. Ensures that all simultaneous requests to Increment this value will be applied correctly.


# MapTile:
The MapTile controller deals with all image-related requests. The server will by default save maptiles until their underlying data changes, and most acts of changing that data should expire the maptiles automatically. The MapTile endpoints handles drawing tiles for 'SlippyMap' viewers like Leaflet, but does not include such a viewer. The PraxisSlippyPlugin has a viewer that can read the endpoint automatically if you want one on your server.


Area/{code}/{styleSet} - Draws a PlusCode map tile, for the code requested in the styleset requested. These are the tile expected to be used by games as the main background.

Area/{code} - Draws a PlusCode map tile, for the code requested in the default styleset. These are the tile expected to be used by games as the main background.

AreaData/{code}/{styleSet}/{dataKey} - Draws a PlusCode map tile, for the code requested based on key-value pairs in the AreaData table, in the requested styleset. These are the tile expected to be used by games as overlays to indicate game state when PlusCode data is relevant. Will be a grid of squares, since PlusCodes are being drawn.

AreaPlaceData/{code}/{styleSet}/{dataKey} - Draws a PlusCode map tile, for the Places contained inside based on key-value pairs with the given dataKey, in the requested styleset. These are the tile expected to be used by games as overlays to indicate game state when Place data is relevant.

CheckTileExpiration/{PlusCode}/{styleSet} - Returns the short date format for when a requested gameplay Map Tile expires.

Expire/{elementId}/{styleSet} - Expires all map tiles drawn in the given style set that contain the given Place. Must be called by the client as necessary when interacting with an element, as the server does not know which key-value pairs are used to draw map tiles.

Generation/{zoom}/{x}/{y}/{styleSet} - Reports how many times the requested SlippyMap tile has been re-rendered. The client should call this and check its last seen value to know when it needs to request a new version of a maptile. Will be -1 if this tile has not yet been rendered or is being updated.

Generation/{plusCode}/{styleSet} - Reports how many times the requested game map tile has been re-rendered. The client should call this and check its last seen value to know when it needs to request a new version of a maptile. Will be -1 if this tile has not yet been rendered or is being updated.

Slippy/{styleSet}/{zoom}/{x}/{y}.png - Returns the SlippyMap tile for the given zoom/x/y coordinates, according to the styleSet drawing rules. The .png ending is required per SlippyMap convention. This is the endpoint to use if you want to draw map tiles for an interface like Google Maps or Leaflet.

SlippyAreaData/{styleSet}/{dataKey}/{zoom}/{x}/{y}.png - Returns the SlippyMap tile for the given zoom/x/y coordinates, for data stored in the AreaData key-value pair requested by dataKey, according to the styleSet drawing rules. This will be a grid of squares, since this draws PlusCodes. The .png ending is required per SlippyMap convention.

StyleTest/{styleSet} - Draws a circle for each style in the given styleset. Used to ensure the styles look as expected.


# SecureData:

This controller works similar to the Data controller, but values stored here are encryped with a password (provided to the function from the client). All /Increment endpoints work with doubles for numeric values. The password used is not the password the player uses to log in, but the internal password used here is encrypted by the user's login paswords. Encrypted data will not be readable to the server owner from the database.
If you must attach a player to a location somehow, use the SecureData endpoints to do that. It's still better that you avoid storing that data for security and privacy reasons, but this will slow down an attacker in the event of a database breach.
{expiresIn} is optional on the endpoints with it, is a number of seconds for data to remain valid. If null or absent, data is permanent until replaced.


## GET:

Area/{plusCode}/{key}/{password} - Load a key from the PlusCode given if the password is correct.

Place/{elementId}/{key}/{password} - Load a key from the element given if the password is correct.

Player/{accountId}/{key}/{password} - Load a key from the accountId given if the password is correct. 

## PUT:

Area/{plusCode}/{key}/{value}/{password}/{expiresIn} - Save a key value pair to the given PlusCode, with the supplied password to read it later. If expiresIn is set, data will not be relayed to clients after that many seconds have passed.

Area/Increment/{plusCode}/{key}/{password}/{changeAmount} - For a PlusCode's key/value pair, change the numerical value by changeAmount. Ensures that all simultaneous requests to Increment this value will be applied correctly.

Place/{elementId}/{key}/{value}/{password}/{expiresIn} - Save a key value pair to the given element, with the supplied password to read it later. If expiresIn is set, data will not be relayed to clients after that many seconds have passed.

Place/Increment/{elementId}/{key}/{password}/{changeAmount} - For a Place's key/value pair, change the numerical value by changeAmount. Ensures that all simultaneous requests to Increment this value will be applied correctly.

Player/{deviceId}/{key}/{value}/{password}/{expiresIn} - Save a key value pair to the given playerID, with the supplied password to read it later. If expiresIn is set, data will not be relayed to clients after that many seconds have passed.

Player/Increment/{deviceId}/{key}/{password}/{changeAmount} - For a players key/value pair, change the numerical value by changeAmount. Ensures that all simultaneous requests to Increment this value will be applied correctly.

# Server:

The Server controller handles calls that are central to its operation with a client.

Account/ - with the DELETE HTTP verb, removes all data attached to the account from the PlayerData table, and removes their AuthenticationData entry. PraxisAuthentication must be enabled for this, since it requires an account to delete.

ChangePassword/{accountId}/{passwordOld}/{passwordNew} - Updates the password hash in AuthenticationData for the account given to reflect the new password. 

CreateAccount/{accountId}/{password} - Adds an entry to the AuthenticationData table with the given values. Default settings will apply good security to this password, but can be increased if desired. Required for players to be able to login if "enableAuthCheck" is true in appsettings.json

Login/{accountId}/{password} - Confirms that an account with the supplied password exists, or rejects the credentials. Returns an authentication token good for 30 minutes. Required for a client to send the accountId and this auth token if "enableAuthCheck" is true in appsettings.json

Message/ - returns the MessageOfTheDay value stored in the ServerSettings table's first row.

RandomPoint/ - Return a random point within the server's boundaries.

RandomValues/{plusCode}/{count} - Has the server generate the same set of random values for the given PlusCode. 

ServerBounds/ - returns a string indicating the server's bounds, in "South|West|North|East" format. 

Test/ - returns "OK" if the server is operational. A maintenance message applied in appsettings.json will take precedence if set.

# Default Plugin Endpoints

# Chat
PraxisChat handles simple text chat for a game. Each region or channel is a List<string>, capped to 100 entries. Users can be chat-banned. All endpoints are on /Chat/

ChatBan/{username}/{minutes} - Blocks a user from posting chat messages for the given amount of minutes. If minutes is not provided or is 0, user is permanently banned from posting chat messages.

Region/{region} - On a GET, loads the current chat values for a given PlusCode of 2 to 8 characters. On PUT, adds a message from the body of the request as the last line of the chat if the user is not chat-banned and returns the current chat state. On DELETE, removes a message matching the body from the chat history.

Channel/{channel} - On a GET, loads the current chat values from the named channel. On PUT, adds a message from the body of the request as the last line of the chat if the user is not chat-banned and returns the current chat state. On DELETE, removes a message matching the body from the chat history.

# Municipality (Muni)
PraxisMunicipality returns info on the admin boundaries the player is present in. This has potential to confuse exurban/rural players, as many small municipalities don't have formal boundaries or don't have them available in OpenStreetMap data. All endpoints are on /Municipality/

/Muni/{plusCode} - Returns the name of the smallest admin-boundary element that covers the given PlusCode. In the US, this will likely be a City (level 8), a Township (level 7), or a County (level 6).

/MuniAll/{plusCode} - Returns the name of all admin-boundary element that covers the given PlusCode. Expected entries in the US will be a Country (2), State/Province(4), County(6), and may include some combination of smaller elements.

/Place/{plusCode} - Returns the name (or matching MapTiles style entry, if no name is available) of the smallest Place inside the given PlusCode. Intended for use on Cell10s for precision on points of interest.

# Offline
PraxisOffline crunches as much data as possible into a minimal, useful setup. Can be used by a dev making a game that doesn't talk to a server, or for an online game to minimize network traffic. Terrain Index is squeezed into the first key under "index" in the response, with each ID and type separated by , and those entries separated by |. (EX: "index" : { "water,1|retail,2|park,3" : {}}). This format allows for extreme compression of data for gameplay interactions by trading off accuracy and being able to draw map tiles. A 50,000 square mile server with 2GB of map data can be dropped to as little as 7MB of JSON with this plugin.

Format example: {"22": {"44": {"66": {"88" : "1|3"}}}} indicates that Cell8 22446688 has both water and park areas present in it, using the example index above. For all levels, missing entries indicate that no gameplay terrain elements are present in that cell.

/All - Returns a JSON dictionary of nested PlusCode character pairs for levels 2 - 8, and the gameplay terrain types present in those Cell8s, for the entire server area. Usable only by admins, intended to generate data for offline games. Not intended to be run on demand by players.

/Small/{cell6} - Returns a JSON dictionary of nested PlusCode character pairs for levels 2 - 8, and the gameplay terrain types present in those Cell8s, for the requested Cell6 area. 

# Slippy
PraxisSlippy pops open a typical 'SlippyMap' in your browser to scroll through the server's map area. Game plugins that make their own are recommended to map their view to /Slippy/{gameName}/, in case a server runs multiple games.

/ - Opens the Leaflet view of the gameplay area. 

# Version
PraxisVersion is the simplest possible plugin. It's an easy example of how you'd make a plugin to expose data when the actual Data endpoints are disabled.

/ - Returns the value of "clientVersion" in the GlobalDataEntries table. 