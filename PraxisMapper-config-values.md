Kestrel: Data configuration applied only when PraxisMapper.exe is run directly as a Kestrel web server, instead of from behind IIS or another web server.
defaults are to listen for HTTP on port 5000 and HTTPS on port 5001 on all network adapters, and requires you to provide and define the SSL cert for the HTTPS listener. Removing the entire Kestrel field will use similar settings, but will grab a development certificate if possible for HTTPS. For additional documentation on Kestrel config, see [The official MS docs](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/servers/kestrel/options?view=aspnetcore-6.0)


dbMode: Which database to use. Allowed values are "MariaDB", "SQLServer", and "PostgreSQL".  Defaults to "MariaDB". PostgreSQL is, at this time, likely to work if you manually configure the database but creating the DB automatically will not succeed or perform very well if it does.

dbConnectionString: The connection string for the selected database. Format varies with the database engine selected.

enableDataEndpoints: if false, the server rejects calls to Data or SecureData, requiring a custom plugin to read or write to the database.

enableMapTileEndpoints: if false, the server rejects calls to MapTile, requiring a custom plugin to create or store map tiles.

enableStyleDataEndpoints: if false, disables the StyleData endpoint, which will be fully finished in a future release.

enablePlugins: if true, PraxisMapper scans all DLLs in its folder for the IPraxisPlugin interface, and loads any found. Will exposed controllers and views in these DLLs to allow for server-side processing on calls.

enablePerformanceTracker: If true, writes a short performance info record to the DB with the URL hit, how long it took to generate a response, any notes requested by the endpoint to save. Defaults to false. NOTE: SecureData and Server endpoints that expect a password save a dummy value to the PerformanceInfo table, blocking identification of a user or their passwords, but the entry will allow you see the call was made and the time it took to run.

enableFileLogging: If true, writes anything that would have been written to a console window to a file instead. Defaults to false.

saveMapTiles: If true, saves all drawn map tiles to the database. Defaults to true. If false, client apps cannot use Maptile/Generation to know when to skip requesting a new tile, as all results will be -1.

mapTileScaleFactor: An integer scaling value for the gameplay map tiles generated, which are the size of an 8-character PlusCode. Defaults to 5. When 1, each pixel is an 11-character PlusCode, creating a 80x100 image for clients.

slippyTileSize: How large in pixels to draw SlippyMap tiles for Leaflet-style viewers, usually used on the admin pages for quickly seeing data. Defaults to 512. The default is twice the standard size for a Slippy tile, so you may need to set a view adjustment value to -1 to ensure things are displayed correctly.

AreaBuffer: How much space, in degrees, to add to each side of an Area in play. Used to ensure that elements (usually Points) are correctly drawn when the center of the Point is off the tile but the drawing command would be visible on a tile (since Points are effectively a pixel but the drawing is measure in degrees). Defaults to .000125, the size of a 10-character PlusCode.

ForceStyleDefaults: If true, load the default styles from PraxisCore.dll instead of pulling the entries from the database. Defaults to false. Mostly used as a testing value when new styles are being added to PraxisCore or when doing work without a database.

MapTilesEngine: Which drawing DLL to use on this server. Valid options are "ImageSharp" and "SkiaSharp". Defaults to "SkiaSharp". ImageSharp requires no native code and works out of the box on a Linux host, but does not anti-alias small details as well as SkiaSharp. SkiaSharp looks a little better and runs faster, but requires native dependencies to be compiled on a Linux host. 

DisableBoundsCheck: If true, allows all calls for Area/Place data to be processed. If false, rejects calls that aren't in the bounding box defined by the 4 S/W/N/E values in the serverSettings table. Defaults to false.


Security Settings:

adminPwd: An additional password required for some Admin controller endpoints in the future. Should be changed per instance. Please don't use the default.

enableAuthCheck: If true, requires users hit /Server/Login to get an authentication token, which requires being passed in as a header alongside their account name on each call. Defaults to false.

enableHeaderCheck:  If true, confirm that a Header or Query String value named PraxisAuthKey matches the serverAuthKey value below. Defaults to false.

serverAuthKey: A value the server checks for on client requests. Should be unique per server. Confirms that only authorized clients are attempting to hit your endpoints. Please don't use the default.

PasswordRounds: How many rounds (2^x) to spend hashing a secure password on the SecureData/Password endpoint. Defaults to 13. The ideal value should result in the PUT call taking about 250ms to run.


AllowedHosts: Not currently implemented

generateAreas: Not currently implemented.