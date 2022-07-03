## Adaptable-threaded server system

Project description:

This project contains 4 servers that communicate to fulfill the requests made by the user. The main server authenticates and directs the request to other servers. Each request creates a thread so that multiple request can be handled independently. For certain requests for storing some information the main server becomes single-threaded and goes back to multi-threaded mode once the request has been processed. Airport server holds information about airports that can be requested by either the main server or the Distance server. Meteo server holds meteorological information that can be requested for specific Airport.
<p align="center">
  <img src="https://raw.githubusercontent.com/TheRealHuzy/Adaptable-threaded-server-system/main/AdaptableThreaded%20Server%20System.png" />
</p>