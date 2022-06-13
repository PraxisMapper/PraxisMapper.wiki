PraxisMapper has a default style for drawing maptiles that closely mirrors the OpenStreetMap style, without text. This also includes elements tagged with 'IsGameElement', so that the same style can be used as a reasonable default for what places are suggested for in-game interactable areas.

The list of these areas and OSM tags:
* University - amenity:university or amenity:college
* Retail - shop:* or landuse:retail or landuse:commercial or building:retail or building:commercial
* Tourism - tourism:*
* Historical - historic:*
* Arts/Culture - amenity: (theatre OR concert hall OR arts centre OR planetarium)
* Named Building - building:* AND name:*
* Water - waterway:* OR landuse:basin OR leisure:swimming_pool OR place_sea OR natural: (water OR strait OR bay OR coastline)
* Wetland - natural:wetland
* Park - leisure:park OR leisure:playground
* Beach - leisure:beach_resort OR natural: (beach OR shoal)
* Nature Reserve - leisure:nature_reserve
* Cemetery - landuse:cemetery OR amenity:grave_yard
* Trail - highway:(path OR bridleway OR cycleway OR footway OR living_street) and NOT footway:(sidewalk OR crossing)

