LayMan is not a standalone application. It is a publishing tool that is supposed to be a part of a larger system, consisting at least of some authentication mechanism (we use Liferay), database (PostGIS) and map server (GeoServer). Beside that, we use a map application to show the maps and Styler to style the published layers. Map and Styler are part of the Liferay portal, and they are connected through CAS to GeoServer to authenticate for secured layers. The full integration with a metadata catalogue (Micka) is foreseen as well. 

The role of LayMan in the Geoportal is shown on this diagram:

![LayMan in Geoportal](https://github.com/CCSS-CZ/layman/blob/master/diagrams/LayMan%20in%20CCSS%20Geoportal.png)  
_[image source](https://docs.google.com/drawings/d/1nP61fC1KFre7zcjfQ7wjqcPi8Eic1Eyg1f6t11izDbc/edit)_

LayMan consists of two parts: Server (Python) and Client (JavaScript). The server part can run independently, it communicates with the world through the [LayMan REST API](https://github.com/CCSS-CZ/layman/wiki/LayMan-REST-API). LayMan Client is a web GUI that implements the API.

The publication process is shown on the following diagram:
![Publication process](https://github.com/CCSS-CZ/layman/blob/master/diagrams/LayMan%20-%20Publication%20Process.png)  
_[image source](https://docs.google.com/drawings/d/1kjTwqS5NapvYhD0nemlJG5TjOgrIn7v5q5QjISqi1io/edit)_

LayMan Client sends (1) the request to the Server, accompanied with JSESSIONID that is then verified (2) with Liferay. A file to be published is uploaded (3) from the user's computer to server filesystem. Upon a clicking the 'Publish' button, the file is imported (4) into the database, metadata record is created (5) in the Catalogue and a layer is created (6) in GeoServer based on the table in PostGIS. That is true for vectors - raster files are not stored in the database, but they are copied into the GeoServer data directory instead. Any other client implementing LayMan REST API can be used to trigger (1) the whole process - on the diagram above it is a [HALE](http://www.dhpanel.eu/) data harmonisation tool. 

The Server class diagram is shown on the following picture:
![Class diagram](https://github.com/CCSS-CZ/layman/blob/master/diagrams/LayMan%20Server%20-%20Class%20Diagram.png)
_[image source](https://docs.google.com/drawings/d/1nWsmU6Q8Jo0zN1JT0M2PoICZ5U5suCifH0gtAfcdQOs/edit)_

So far for basic understanding. More details are shown on the following three pictures:

The details of access control during the publishing process:
![Access Control - write](https://github.com/CCSS-CZ/layman/blob/master/diagrams/LayMan-%20Access%20Control%20-%20Write.png)  
_[image source](https://docs.google.com/drawings/d/14WdlsmSiO_05m_IOgohh1_Oii8X-TuuthUEWK7BljAM/edit)_

Once the layer is published, we want to see it on the map. Access control upon a read request is shown below:
![Access Control - read](https://github.com/CCSS-CZ/layman/blob/master/diagrams/LayMan-%20Access%20Control%20-%20Read.png)  
_[image source](https://docs.google.com/drawings/d/1xHTB1AV_6QUW9bEszrXnJKiv183ISQieGjBknL_2DcY/edit)_

And finally an overall diagram with some more details of access control:
![Access Control](https://github.com/CCSS-CZ/layman/blob/master/diagrams/Access%20Control.png)  
_[image source](https://docs.google.com/drawings/d/1itHJwehO81YceYv9EoWKJhDjt-egu3I_t4zdCps_5SE/edit)_

Should you have more questions about how the LayMan works, please write to the authors.