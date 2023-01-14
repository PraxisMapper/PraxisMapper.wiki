Plugins are C# DLLs that implement the IPraxisPlugin (and optionallly the IPraxisStartup) interface. PraxisMapper scans all DLLs in its folder on startup for any that implements IPraxisPlugin. When it finds one, it checks that assembly for IPraxisStartup, and runs the Startup() method if it's implemented. After that, it will import any Controllers and Views in the plugin.

You can make a plugin by creating a new ASP.NET Core Web API project, and having a controller implement IPraxisPlugin. IPraxisStarup should be implemented by a class with a Startup() method if you need the plugin to do some prep work or add data to the server's database.

Plugins MUST be built using the same version of dependent libraries as PraxisMapper or they will not load. You will need to reference the same version of EntityFrameworkCore, etc. as the version of PraxisMapper you are using.

Controllers / Views:

The plugins are expected to use the standard ASP.NET MVC controllers and views. These will need unique routes to endpoints that don't overlap the built-in endpoints or other plugin's endpoints. Plugins will be able to use routes not overlapped by other plugins (So, your plugin could make custom maptiles and route that endpoint to Maptile/MyPlugin/Area instead of MyPlugin/Maptiles/Area, or both).

Startup:

Some plugins will want to do some one-time operations, such as populating a list of creatures available to spawn on the map. The best way to handle these tasks is the Startup method on IPraxisStatup. This will ensure the method is called once at server start. This method will most likely populate some static variables elsewhere in your code, or create necessary custom entries in the database for reference if they're missing.

Development:

You can use all of the existing code in PraxisCore in your plugin. GenericData methods will let you load and save data to the Data and SecureData backend like the server endpoints (See Saving and Loading data for more info on the easiest way to handle this). Drawing map tiles on your own plugins is also possible, but it may be easier to make style sets and use the main MapTile endpoints for that if you aren't saving geometry per player.

Configuration:

If you want your game data to be entirely managed by the server (which you probably do if you're writing a plugin), you will want to set the enableDataEndpoints value in your server's appsettings.config file to `false`. That will disable the default endpoints on Data and SecureData, so clients could not directly edit values you want to check through your plugin.

Clients:

Clients will hit the plugin's endpoints like any of the built-in endpoints. The server's auth rules will be applied automatically.

Custom Drawing:

Remember, the drawing engine can either be pulled in with dependency injection in the constructor as an IMapTiles object, or can be referenced through MapTileSupport.MapTiles.

Troubleshooting:

Does your server start, but throws a 404 on any and all endpoints? You probably messed up a route by leaving out a { or }. An incomplete pair will stop the routing engine entirely, which stops any endpoint from being found.


