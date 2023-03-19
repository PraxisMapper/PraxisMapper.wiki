# Game Tools

## DistanceTracker

DistanceTracker keeps a running total of how far something has moved in real-world meters. Supports both minimum distances (to minimize GPS drift being counter) and speed limits (to block unwanted movements/teleports)

Call Add() to have the DistanceTracker calculate the distance, decide if it should be credited, and update the total distance traveled. Call SetLastPoint() when you need to reset the DistanceTracker, such as when a user logs in, or you resume tracking after stopping. This stores 1 location (the last one set through Add or SetLastPoint), and a timestamp if speedCapMetersPerSecond is > 0, so this must be saved securely.

Example Usage: Tracking how far a player walks. We will set minimumChange = 1 to block small GPS shifts, and speedCapMetersPerSecond = 11, to block non-exercise-ish movement. This should allow walking, running, and biking quite safely while ignoring driving. When the client is opened, it calls an endpoint that loads the DistanceTracker, calls SetLastPoint() with the player's new position, and saves it. Every time the player enters a new Cell11 space, the client will call an endpoint, and that endpoint will load the DistanceTracker for the player, call Add() on that cell's PlusCode, and save the DistanceTracker. Acheivements could be granted for total distances walked by reading the totalDistance value after calling Add().


## GeometryTracker

## NameGenerator

A flexible, expandable, random name generator. Supports being provided a seeded Random(), so that it can return the same results for the same PlusCode. When given a string, will replace any tokens in nameSets with a value from that nameSet (EX: "{animal}" could return "frog"). More lists of string can be added to nameSets, if you want to use your own tokens and lists of entries for name generation.

new NameGenerator() will return entirely new random results.
new NameGenerator(plusCode) will return the same results in the same order. Use this if you want to generate results on-demand for an area and have them come out the same each time.
GenerateName(string) replaces each entry of one of the tokens in nameSets with one of the values in that nameSet.

Default tokens are: {adjective}, {animal}, {color}, {femaleFirstName}, {maleFirstName}, {firstName}, {lastName}, {number}, {noun}, {place}, {plant}, {syllable}, {thing}. 
{noun} is the combined set of {animal}, {plant}, {thing}, and {place}.
{firstName} is the combined set of {femaleFirstName} and {maleFirstName}. 
{adjective} includes {color}.

Example: We're going to generate names for PlusCodes. One of our options will be "The {place} of {adjective}", which will give us output like "The Bay of Tranquility" or "The Beach of Zestiness".

Example 2: A game has a setting where 3 different factions are competing. We'll add a new entry like so in StartUp:
NameGenerator.nameSets.Add("{faction}", new List<string>() {"Federated", "Imperial"});
We can then pass in "The {faction} {plant} {place}" to get results like "The Imperial Milkweed Bay" or "The Federated Rose Valley".

## RecentActivityTracker

Keeps a record of places that have recently been visited. Useful for tracking daily reward grants for entering Areas, or to set cooldowns on when an Area can be flipped for teams.
minuteDelay deteremines how long to track items, default is 22 hours to allow for daily rewards.
history contains the actual list of entries and the time that entry will expire. 

IsRecent(plusCode) returns true if the plusCode has not been visited in the last (minuteDelay) minutes. 

Because history contains a large set of locations and calculatable times they were visited, this must saved securely when storing player data.


## RecentPath
