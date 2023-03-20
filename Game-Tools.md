# Game Tools

## DistanceTracker

DistanceTracker keeps a running total of how far something has moved in real-world meters. Supports both minimum distances (to minimize GPS drift being counter) and speed limits (to block unwanted movements/teleports)

Call Add() to have the DistanceTracker calculate the distance, decide if it should be credited, and update the total distance traveled. Call SetLastPoint() when you need to reset the DistanceTracker, such as when a user logs in, or you resume tracking after stopping. This stores 1 location (the last one set through Add or SetLastPoint), and a timestamp if speedCapMetersPerSecond is > 0, so this must be saved securely.

Example Usage: Tracking how far a player walks. We will set minimumChange = 1 to block small GPS shifts, and speedCapMetersPerSecond = 11, to block non-exercise-ish movement. This should allow walking, running, and biking quite safely while ignoring driving. When the client is opened, it calls an endpoint that loads the DistanceTracker, calls SetLastPoint() with the player's new position, and saves it. Every time the player enters a new Cell11 space, the client will call an endpoint, and that endpoint will load the DistanceTracker for the player, call Add() on that cell's PlusCode, and save the DistanceTracker securely using GenericData.SetSecurePlayerData(). Acheivements could be granted for total distances walked by reading the totalDistance value after calling Add().


## GeometryTracker

GeometryTracker stores a Geometry (Polygon or Multipolygon) object that can be quickly and easily added to for tracking purposes. GeometryTracker is the slowest of the GameTools, given that it operates on a much more complex and larger data type than the others. The best use for GeometryTracker is holding a Geometry object to draw to an image elsewhere, usually as an overlay. Since GeometryTracker stores location data, if it's specific to a player it must be stored securely. 

explored: the core Geometry tracked. Not saved in this format to the database.
exploredAsText: the Well-Known Text (WKT) format version of the explored Geometry. This is saved to the database instead.

PopulateExplored() needs to be called after loading if you want to get the explored Geometry object. All the below functions call it automatically.
AddCell() takes a PlusCode and adds its area to the GeometryTracker. 
RemoveCell() takes a PlusCode and cuts that square out from the GeometryTracker.
AddGeometry() and RemoveGeometry() [Release 9] take a Geometry object, likely from a Place entry, and do the same.


Example Usage: A game tracks teams setting off markers to claim territory, and draws colors overtop the main map . A player walks to the Cell8 Area they want to set off a marker to claim territory. They hit a button on the client, which calls an endpoint that loads their team's GeometryTracker, calls AddCell() on that PlusCode8, and saves it. It then loads each other team's GeometryTracker, calls RemoveCell() on it for that Cell8 PlusCode, and saves those GeometryTrackers. This COULD be saved insecurely to GlobalData, as this data is team-based and not player-based, but this plugin chooses to save them securely with an internal, plugin-specific password to a fake internal player account instead. All clients will draw the newly marked area in that player's team color on an overlay area.

## NameGenerator

A flexible, expandable, random name generator. Supports being provided a seeded Random(), so that it can return the same results for the same PlusCode. When given a string, will replace any tokens in nameSets with a value from that nameSet (EX: "{animal}" could return "frog"). More lists of string can be added to nameSets, if you want to use your own tokens and lists of entries for name generation.

new NameGenerator() will return entirely new random results.
new NameGenerator(plusCode) will return the same results in the same order. Use this if you want to generate results on-demand for an area and have them come out the same each time.
GenerateName(string) replaces each entry of one of the tokens in nameSets with one of the values in that nameSet.

Default tokens are: {adjective}, {animal}, {color}, {femaleFirstName}, {maleFirstName}, {firstName}, {lastName}, {number}, {noun}, {place}, {plant}, {syllable}, {thing}. 
{noun} is the combined set of {animal}, {plant}, {thing}, and {place}.
{firstName} is the combined set of {femaleFirstName} and {maleFirstName}. 
{adjective} includes {color}.

Example Usage: We're going to generate names for PlusCodes. One of our options will be "The {place} of {adjective}", which will give us output like "The Bay of Tranquility" or "The Beach of Zestiness".

Example Usage 2: A game has a setting where 3 different factions are competing. We'll add a new entry like so in StartUp:
NameGenerator.nameSets.Add("{faction}", new List<string>() {"Federated", "Imperial"});
We can then pass in "The {faction} {plant} {place}" to get results like "The Imperial Milkweed Bay" or "The Federated Rose Valley".

## RecentActivityTracker

Keeps a record of Areas (PlusCodes) that have recently been visited. Useful for tracking daily reward grants for entering Areas, or to set cooldowns on when an Area can be flipped for teams.
minuteDelay: determines how long to track items, default is 22 hours to allow for daily rewards.
history: contains the actual list of entries and the time that entry will expire. 

IsRecent(plusCode) returns true if the plusCode has not been visited in the last (minuteDelay) minutes. 

Because history contains a large set of locations and calculatable times they were visited, this must saved securely when storing player data. RecentActivityTracker will clear the history out at least every 10 minutes.

Example Usage: A game grants coins for every Cell10 a players walks into once a day. Every time the player enters a new Cell10 space, the client will call an endpoint, and that endpoint will load the RecentActivityTracker for the player, call IsRecent() on that cell's PlusCode, add coins to the player's total if the result is true, then save the RecentActivityTracker with GenericData.SaveSecurePlayerData().


## RecentPath

Stores a list of point that have been recently visited, and can provide them as a Geometry(Linestring) object to be drawn. Duplicates functionality seen in fitness trackers and smart watches, with automatic expiration and replacement of data for privacy. Since this holds location data, it must be saved securely when used for a player. A game that wants to store a path, for any reason, may need to check manually before adding a point to see if it would reset the path, and ConvertToLine and save that (securely) if so.

points: a list of JsonPoints with X and Y coords.
lastUpdate: the timestamp the last point was added to this path.
speedLimitMetersPerSecond: If over 0, ignores points where travel would require going over this value.
pathExpirationMinutes: If this many minutes pass between adding points, the next point added clears out the RecentPath and starts over.

ConvertToLine: Returns a LineString made up of all the points tracked. This can be passed to GetPaintOps calls to draw the line over an image.

Example Usage: A game wants to display the route you've walked this session. Every time the player enters a new Cell11 space, the client will call an endpoint, and that endpoint will load a RecentPath object for the player, call AddPoint() on that cell's PlusCode11 string, and save the RecentPath securely using GenericData.SetSecurePlayerData(). Later, the user pushes a button on the client to see the image. The client calls an endpoint, which loads the ReecentPath object, calls ConvertToLine() on it, and creates an image of the base map tiles with the RecentPath drawn overtop of it, and sends that image to the client. 