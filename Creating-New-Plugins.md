* Create a new ASP.NET Core Web API project 
* Add references to PraxisMapper.exe and PraxisCore.dll
* Create a new Controller in that project.
* Remove the example files from the project.
* Set your controller to implement Controller and IPraxisPlugin. This allows the server to load your endpoints and views.
* If your plugin needs to do checks on start, create a Startup class that implements IPraxisStartup. This will ensure your Startup() function in that class is run after your plugin is loaded into memory.
* Create your endpoints as you would for a normal REST API setup.
* When done, put your built library into the /plugins folder of your PraxisMapper server and restart it.