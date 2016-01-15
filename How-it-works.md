LayMan is not a standalone application. It is a publishing tool that is supposed to be a part of a larger system, consisting at least of some authentication mechanism (we use Liferay), database (PostGIS) and map server (GeoServer). Beside that, we use a map application to show the maps and Styler to style the published layers. Map and Styler are part of the Liferay portal, and they are connected through CAS to GeoServer to authenticate for secured layers. The full integration with a metadata catalogue (Micka) is foreseen as well. 

The role of LayMan in the Geoportal is shown on this diagram:

![LayMan in Geoportal](https://github.com/CCSS-CZ/layman/blob/master/diagrams/LayMan%20in%20CCSS%20Geoportal.png)

LayMan consists of two parts: Server (Python) and Client (JavaScript). The server part can run independently, it communicates with the world through the [LayMan REST API](https://github.com/CCSS-CZ/layman/wiki/LayMan-REST-API). LayMan Client is a web GUI that implements the API.

![Publication process](https://github.com/CCSS-CZ/layman/blob/master/diagrams/LayMan%20-%20Publication%20Process.png)

![Class diagram](https://github.com/CCSS-CZ/layman/blob/master/diagrams/LayMan%20Server%20-%20Class%20Diagram.png)