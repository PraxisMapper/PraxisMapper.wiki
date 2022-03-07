Easiest way:

Run PraxisMapper.exe (or just PraxisMapper on Linux) to fire up the app inside the Kestrel webserver. This is the highest performance option but you may have to jump through a couple extra configuration hoops to get a valid SSL certificate for the client, or write a client that doesn't need SSL to run.

Better way - Windows:

Use IIS. Works like any other web app. 

Linux:

apache/nginx setup steps TBD
