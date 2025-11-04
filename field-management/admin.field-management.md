# Field-Management System Guide

## Overview

**Key Technologies:** Leaflet

Field-Management is a comprehensive system for managing field workers and their supervisors in the field. The system provides complete lifecycle management including:

- Assign blocks and points to workers on the map
- Track worker movements and field coverage
- Monitor syncing statuses and app versions
- Check work progress and area completion
- Control GPS settings and GeoFencing edits

---

## GIS Server Integration

**Related Systems:** GIS-ETL, Geo Load, GIS Restful Services

### Initial Setup Process

1. **GIS Version Creation**
   - GIS Engineer (Anas Shamasneh) creates a new GIS version using GIS-ETL tool
   - Data is loaded into the target database (Field-Management Database)
   - Data is stored as relational tables with an `SDO_GEOMETRY` column for spatial data

2. **Version Loading**
   - Navigate to GIS Layers screen
   - Check the loaded version from GIS team
   - Load versions using Version Settings by selecting and following the steps

### Custom Base Maps

Base maps are the tile layers for our map visualization. They can be customized based on:
- Project requirements
- Client-provided tile URLs

**Example Tile Source:**

[World Imagery Tile Service](https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x})

**Important:** The `{z}/{y}/{x}` parameters must be in this exact order and format.

### Validating Tile URLs

When provided with a tile service URL like:
```
https://server.arcgisonline.com/arcgis/rest/services/World_Imagery/MapServer
```

1. Append `/tile/{z}/{y}/{x}` to the end
2. Test in browser with actual values: `/tile/0/0/0`
3. You should see an image if the server supports that zoom level

**Explore Services:**
- [World Imagery MapServer](https://server.arcgisonline.com/arcgis/rest/services/World_Imagery/MapServer)

Navigate up the URL path to discover other available services on the ArcGIS server.

### GIS REST Services

Projects may provide GIS REST services with two types of URLs per layer:

- **Map Service:** Read-only usage for viewing spatial data
- **Feature Service:** Read/write usage for map updates

### Data Flow

1. Version loaded into database → inserted into `GEO_DIST` table
2. Spatial data converted to GeoJSON format
3. Loaded version available for any survey
4. Geo features displayed on map (polygons, points, landmarks)

### Dual Application Support

The loaded version serves both:
- Field-Management system
- Tablet-Hybrid application (see `tablet.field-management.md`)

### Configuration

**Environment Variable:** `isGisServer`

This flag switches between:
- Using spatial data from `GEO_DIST` table (offline)
- Fetching data dynamically from GIS REST services (online)

---

## Map Update Survey

### Overview

Map Update is a specialized survey type exclusive to Field-Management:
- Only available in Field-Management (not in Tablet-Hybrid)
- Created from All Surveys page using "New Map Update Survey" button
- Uses a native application that communicates with Field-Management backend APIs

### Important Limitation

**Map Update ONLY works with GIS Servers.** It does not support offline `GEO_DIST` spatial data, unlike normal Field-Management and Tablet-Hybrid surveys which work both ways.

### Workflow

1. **Assignment Phase**
   - Field-Management assigns WorkAreas to Field Workers

2. **Field Worker Login**
   - Field Worker logs in and selects the survey
   - Field-Management backend fetches spatial data from GIS Server

3. **GeoPackage Generation**
   - GeoPackage created at Field-Management backend
   - Contains both edits and spatial data
   - GeoPackage is a form of SQLite database
   - Encrypted with a key, decrypted at application side with same key

4. **Data Synchronization**
   - Application uses GeoPackage as database
   - Syncs data (add, update, edit, delete operations) back to server
   - Field-Management displays syncs at Sync Lock screen
   - Shows sync status for each user

5. **Progress Monitoring**
   - Progress screen displays completion status for each block
   - Fetch and preview data at runtime
   - View data in read-only mode

---

## Additional Resources

- **GeoPackage:** A platform-independent SQLite-based format for geospatial data
- **Leaflet:** Open-source JavaScript library for interactive maps
- **ArcGIS REST Services:** Web services for accessing GIS data and functionality

---

## Raw Notes (Original Document)

```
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

Discover GIS Restful services by visiting: [World Imagery MapServer](https://server.arcgisonline.com/arcgis/rest/services/World_Imagery/MapServer)
You can navigate up the URL to see other services the ArcGIS server provides.

Online Tiles Example Source: [World Imagery Tile Service](https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x})
The `{z}/{y}/{x}` parameters are important for the admin in that order and format

Whenever a new source for tiles is provided most probably it will be provided like this "https://server.arcgisonline.com/arcgis/rest/services/World_Imagery/MapServer"

You can append `/tile/{z}/{y}/{x}` to the base service URL. To validate, paste the full link in a browser; for example: [World Imagery tile (z/y/x)](https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}).

You should see an image. Try `/tile/0/0/0` — if the server supports that zoom level it will return a base tile.

Field-Management and Map Update

A new type of survey is found at the Field-Management and Field-Management only, it can only be created from the all-surveys page with the button of "New Map Update Survey"

The map update application is a native app that is installed and talks with Field-Management backend APIs to work.

Important Note: Map Update only works with GIS Servers it does not work with the offline GEO_DIST spatial data unlike normal Field-Management and Tablet-Hybrid it works both ways

The flow starts from the Field-Management when assigning WorkAreas to Field Workers then once the Field worker logs in and choses the survey, the Field-Management backend fetches spatial data from GIS-Server, a GeoPackage(AI: reference any source for GeoPackage) is generated at the Field-Management backend that holds the edits And the spatial data.

A Geo package is a form of an Sqlite database. Which is. The database that the application uses and also syncs the data from. It's encrypted by a key and the decrypted at the application side by the same key. The starter that gets sent to the server in case there's an add or update or edit or any delete. 

When that has synced, the field management will be able to see the sinks at the sync lock screen and see the status of each sink of for each user. The progress screen you will be able to see the progress of each block. And fetch its data and preview it at runtime. And read only mode.
```