This document talks about the stages we go through at Field-Management
--
Field-Management The System

Honorable Technologies: Leaflet

Field-Management is the system where you manage your field workers and their supervisors at the field, you can assign them blocks and points to work on at the map, track their movements to see how spread are they working on the field/map, check their syncing statuses app versions they are working on, and check their progress in work what they finished which areas did they cover. Also, control their GPS settings and GeoFencing edits. So, basically the whole cycle.
--


Field-Management and it's relation with the GIS Server. GIS-POV
Honorable Mentions: GIS-ETL, Geo Load, GIS Restful services

First operation in GIS happens when the GIS Engineer in our case (Anas Shamasneh) creates a new GIS version using the tool called GIS-ETL, after that the data get's loaded at the target database (Field-Management Database) as relational tables with a column of type SDO_GEOMETRY that hold the spatial data loaded. After this operation is done, we can go to the GIS Layers screen and check the version loaded from Anas's side, and load them using the Versions Settings by simply choosing the version and load it following the steps.

We can add custom base-maps depending on the project or client if they provided us with the link for their tiles, base-maps are the tiles for our map in a nutshell.

Sometimes we get provided with GIS rest services also depending on the project we can add for each layer 2 type of URLs, map service and feature service map service is the service for readonly usages and feature service is read/write usages for map-update (AI: reference map-update below) we will talk about that later.

After we load the version on the database it gets inserted into the GEO_DIST table and the spatial data is converted to GeoJSON format.

From that part we could use the loaded version on any survey we want and see the Geo Features on the map like (polygons, points, landmarks).

The loaded version serves for both the Field-Management and the Tablet-Hybrid application (AI: reference the tablet.field-management.md file).

We have a flag on the .env file called isGisServer that can switch between using the spatial data from GEO_DIST table or fetch data dynamically from the GIS rest services.

Discover GIS Restful services by looking around this url: https://server.arcgisonline.com/arcgis/rest/services/World_Imagery/MapServer
you can go back in the url and see what other services this ArcGis server provides.

Online Tiles Example Source: https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}
the {z}/{y}/{X} are important for the admin in that order and format


Whenever a new source for tiles is provided most probably it will be provided like this "https://server.arcgisonline.com/arcgis/rest/services/World_Imagery/MapServer"

you can then add the "/tile/{z}/{y}/{X}" at the end of the url, and if you want to validate your work you can put the full link at the browser to check what is returned click here for an example: https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}

you should see a picture or you could put values for the zyx variables like /tile/0/0/0 it would bring the base picture if the server has that zoom (most cases it does).

Field-Management and Map Update

A new type of survey is found at the Field-Management and Field-Management only, it can only be created from the all-surveys page with the button of "New Map Update Survey"

The map update application is a native app that is installed and talks with Field-Management backend APIs to work.

Important Note: Map Update only works with GIS Servers it does not work with the offline GEO_DIST spatial data unlike normal Field-Management and Tablet-Hybrid it works both ways

The flow starts from the Field-Management when assigning WorkAreas to Field Workers then once the Field worker logs in and choses the survey, the Field-Management backend fetches spatial data from GIS-Server, a GeoPackage(AI: reference any source for GeoPackage) is generated at the Field-Management backend that holds the edits And the spatial data.

A Geo package is a form of an Sqlite database. Which is. The database that the application uses and also syncs the data from. It's encrypted by a key and the decrypted at the application side by the same key. The starter that gets sent to the server in case there's an add or update or edit or any delete. 

When that has synced, the field management will be able to see the sinks at the sync lock screen and see the status of each sink of for each user. The progress screen you will be able to see the progress of each block. And fetch its data and preview it at runtime. And read only mode. 