PraxisCore adds several extension methods for convenience.

## Generic
byte[].ToUTF8String() - turns a byte[] into an UTF-8 encoded string. The recommended simple way of reading JSON objects from the database.

string.ToByteArrayUTF8() - turns a string into a byte array representing the UTF-8 encoding of that string. The recommended simple way to save JSON objects in the database.

string.ToInt() - inline form of Int32.Parse(string)

string.ToTryInt() - inline form of Int32.TryParse(string)

string.ToDouble() - inline form of Double.Parse(string)

string.ToLong() - inline form of Int64.Parse(string)

string.ToDate() - Shorter form of DateTime.TryParse(string)

`ReadOnlySpan<char>.SplitNext(separator)` - An optimized function to replace String.Split(char) where possible.

`List<T>.PickOneRandom()` - Picks a single random entry from the list. Higher performance vs the IEnumerable version.

`IEnumerable<T>.PickOneRandom()` - Picks a single random entry from the list. Fallback when not using a List.


## Geometry
GeoArea.ToPolygon() - Switches a PlusCode's GeoArea into an NTS Geometry polygon.

string.ToPolygon() - Switches a PlusCode in string form to an NTS Geometry polygon.

string.ToGeoArea() - Converts a PlusCode string directly to a GeoArea.


## Saving/Loading Data
`byte[].FromJsonBytesTo<T>()` -Takes a JSON string saved with .ToByteArrayUTF8(), returns it to a string, and then deserializes it to class T. Useful right after one of the GenericData.Get___Data functions().

`string.FromJsonTo<T>()` - Inline version of JsonSerializer.Deserialize<T>(string)

object.ToJson() - Inline version of JsonSerializer.Serialize(object)

object.ToJsonByteArray() - Inline version of JsonSerializer.Serialize(object).ToByteArrayUTF8().