* Download the PraxisCreatureCollectorPlugin release
* Copy the DLL to your PraxisMapper server's /plugins folder
* Copy the Content/images files to your PraxisMapper server's Content/images folder
* Add a new config entry to your appsettings.json file named CreatureInternalPassword:
* * "CreatureInternalPassword": "make-up-some-good-password-here",
* Set "enableAuthCheck" to "true" in the appsettings.json file. 
* Restart your PraxisMapper server twice

Your server is now ready to receive requests from the CreatureCollectorClient