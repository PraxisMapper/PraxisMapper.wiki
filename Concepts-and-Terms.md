Plus Codes will be called Cell#, with # the number of digits in the plus code, throughout the code base. Use Cell8, not 8Cell. 

Places are relations, ways, and points with tags of interest from OpenStreetMaps. A singular thing you would want to visit or interact with. One entry on the map. 

Areas are Plus Code cells used to find Places or map tiles. A space of predefined size. A Cell2, the largest area, is 20 degrees square. A Cell10, the smallest suggested gameplay area, is .000125 degrees square.

Points are singular coordinate pairs that may be a reference to a Place or an Area, depending on context. A dot on a map.

Score is a player's total credits on something. The counter in a video game that goes up when the player does things.

Additional Details:

PlusCodes: 
PraxisMapper and it's documentation ignore the requirement to use 0s for padding on Cells under 10 characters, and due to URLs using the + to indicate special behavior, assumes any string containing an even number of valid characters is a PlusCode and assumes padding where characters are missing. PraxisMapper does not use the human-focused short form of codes that ignore the first 4 characters and reference a location by name, such as "VGV3+RP, Rome"

Places: 
Places keep their OpenStreetMap ID and element type in PraxisMapper, but expose them to clients via a randomized GUID assigned to each when processing the PBF file to PraxisMapper's internal format. 
EX: Central Park, NYC is OSM Way #427818536. Each PraxisMapper installation will be able to update this element based on that ID, but will refer to it by a random GUID (EX: 6cb3265f-63ec-4a21-b062-043c2e135e64) that varies per server in order to block simple attacks and protect user privacy. 

Areas:
EX: Italy is contained entirely within the Cell2 8F, covering the Area on the globe between 30,0 and 50,20. Calling MapTiles/Area/8F will draw the entire country and surrounding areas. The PlusCode spec would call this 8F00000000+00
EX: Rome is contained within the Cell4 8FHJ. 
EX: The center of Piazza Vitorrio Emanuele II is in the Cell10 8FHJVGV3+RP. PraxisMapper paths would drop the plus and use MapTiles/Area/8FHJVGV3RP
EX: A specific parking spot is found at Cell111 8FHJVGW3+4VM. It is not suggested to make Areas this small become gameplay elements due to typical cell phone limitations, though the server will not reject calls with a valid PlusCode with over 10 characters.

Points:
Most PraxisMapper endpoints do not work directly on Lat/Lon coordinate points. Nearly every case that would take such a point is written to use a Cell10 PlusCode instead to operate on, and converts that to its southwest corner (matching the spec's logic).

Score:
Many of the examples available calculate Score by setting 1 Score to be equal to 1 Score per Cell10 (for Areas) OR 1 Score per Cell10 in surface area covered to a minimum of 1 (for Places). Functions are available to calculate this for you, but there is no requirement to follow this rule in your own games.

Terrain:
Terrain is "what category or type of Place is in this Area". EX: 22334455+66 might be entirely covered by a Park, so 'Park' is the Terrain for that area. PraxisMapper reports out the Smallest gameplay element's matching style entry as the Terrain for the given area. EX2: 22334455 Includes a Park. That park will include a swimming pool that comes back as Water. There's also a Historical statue in this park at +44. The Cell8 as a whole would have the Historical terrain, even if the statue is contained specifically in one Cell10. Terrains are usually used at the Cell10 level for this reason while online. Offline data stores Terrain info at the Cell8 level. Functions are available to request all terrains instead of simply the smallest.