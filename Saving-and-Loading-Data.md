Using PraxisMapper's built-in data storage is the simplest way to keep track of additional game data. 

Data can be stored on an Area, Place, or Player to keep data connected to those things. Global storage is also available for data that doesn't need tied to anything.

Each type has 2 sets of functions for saving/loading. The normal GetXData() returns a byte[], which will need converted to the appropriate type, and the SetXData() will take a byte[] to write, with an overload for strings to convert to byte[]. These work fine with string data and the built-in extension for .ToUTF8String() on load and .ToByteArrayUTF8() on save.

For more complex objects, I have added SetXDataJson(), which takes an object instead of a byte[] or string. It will serialize the object into a UTF8 JSON string, and then save that string to the database. There is a corresponding GetXData<T>, which reads the byte[] from the database, converts it to a UTF8 JSON string, and then deserializes that into the requested type T. 

The 3 specific data fields also have GetSecureXData/SetSecureXData and GetSecureXData<T>/SetSecureXDataJson methods, and the same rules as above apply with the addition of the password requirement. Global data does not have a Secure variant at this time.

Serialization is done with System.Text.Json, and requires a specific type. `dynamic` is not supported for these operations.

Simple example:
`string factionOwner = "Blue Team";`
`GenericData.SetAreaData("86GW8VC8MF", "faction", factionOwner); `
`string whoOwnsThis = GenericData.GetAreaData("86GW8VC8MF", "faction"); //"Blue Team"`

Complex Example
`public class Faction {public string name; public string HtmlColor;}`
`var owner = new Faction() {name = "Blue Team, HtmlColor = "#0000FF"};`
`GenericData.SetAreaDataJson("86GW8VC8MF", "faction", owner); `
`var whoOwnsThis = GenericData.GetAreaData<Faction>("86GW8VC8MF", "faction"); //same record we saved in.`

