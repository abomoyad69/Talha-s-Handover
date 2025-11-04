# Tablet Application Guide

## Overview

**Technology:** Flutter (for native Android/iOS applications)

The Tablet application is the Field Workers' native app and serves as a complement to Field-Management. The workflow begins when a field worker is assigned a survey, blocks, and work areas through Field-Management.

### Key Features
- Worker login and data loading
- Offline work capability
- Survey data collection
- Movement tracking
- Synchronization with backend

---

## Architecture

### Backend
- Small, modular codebase with very focused modules
- Survey module is the largest component
- Easy to debug and extend with new features
- Works with offline spatial data from `GEO_DIST` table fetched as GeoJSON

### Data Storage

The application generates a **GeoPackage file** containing:
- Survey answers for each building/feature
- Geospatial data (polygons, points, landmarks, lines)
- All data needed for offline work including metadata and settings/configs

**Note:** See the [GeoPackage](concepts/geopackage.md) document for more details.

---

## Synchronization Process

### How Sync Works

1. **GeoPackage Generation**
   - Backend generates encrypted GeoPackage
   - Contains survey data and spatial information
   - Encrypted at backend, decrypted at application side

2. **Version Checking**
   - Each sync validates version compatibility
   - Versions stored in `app_versions` table
   - Version number displayed in application and Sync Log screen

3. **Data Upload**
   - Application syncs data (survey/building) by (survey/building)
   - Backend processes each (survey/building)'s data individually
   - Confirms successful sync once complete all

4. **Movement Tracking**
   - Tracks field worker position (X/Y coordinates or Lat/Long)
   - Records movement while worker operates in the field

### Sync Control Flags

Multiple flags control sync behavior, found in [System Parameters](../runtime/concepts/system-parameteres.md) table:
- Stop sync completely
- Stop sync partially
- Lock sync
- Enable metadata cache

**Note:** Get Survey Meta Data is the only part of the system that uses stored procedures.

---

## Dependencies

The tablet application heavily depends on:
- Settings provided by Field-Management
- Work areas assigned through Field-Management
- Remote feature capabilities
- GeoJSON from GEO_DIST table

---

## Debugging

### Application Debugging

Refer to the iOS and Android debugging guides for detailed instructions.

Location depends on operating system:
- **iOS:** [Check iOS debugging guide](../tablet-debugging/ios-debugging.md)
- **Android:** [Check Android debugging guide](../tablet-debugging/android-debugging.md)
- Available for both Windows and Mac


### Backend Debugging

- Small, focused modules make debugging straightforward
- Easy to add new features
- Arrays determine which parts of sync process execute:
  - Merge operations
  - Update operations
  - Insert operations

---

## Version Management

**Database Table:** `app_versions`

To update the application version:
1. Update version number in `app_versions` table
2. New version displays in application
3. Version also visible in Sync Log screen

---

## Services Architecture

### Tablet Services (Runtime Backend)

**Important:** These services are NOT in the tablet backend. They are found in the Runtime backend but work alongside the tablet application.

#### 1. Sandbox Service
- Stores images and media files uploaded by tablet application
- Contains physical files at the backend

#### 2. Runtime Service
- Sends HTML, CSS, and JavaScript to tablet application bundled in a zip file and gets sent  
- Renders content in WebView of native application using the metadata and settings/configs provided

---

## WebView Communication

### Event Registration

The application communicates with the runtime through WebView events.

#### Example: File Store Event

#### Search for "fileStore" at the Runtime code and you will find it

**Use Case:** Uploading a picture from runtime

1. User uploads picture from runtime side
2. Event triggered and sent to native application
3. Native app stores file on physical device
4. Native app returns absolute path to runtime
5. Path sent to backend
6. File stored in survey-assets-uploads folder you can find it in Configs.json
7. File retrievable through tablet services (mentioned above) (sandbox)

**Check Events:** Review any events documentation for complete list of available events.


## Data Flow Summary

```
Field-Management (Assignment)
    ↓
Tablet App (Login & Load Data)
    ↓
GeoPackage Generated (Encrypted)
    ↓
Field Worker Collects Data (Offline)
    ↓
Sync Process (Server by Server)
    ↓
Backend Processes & Validates
    ↓
Media Files Stored in Sandbox
    ↓
Data Available in Field-Management for Revision
```

---

## Raw Notes (Original Document)

```
Tablet application. And I eat it's the. Field Workers native app. It's a complement of field management. Once you get assigned a survey and block and work areas, you get to log in and load your data and start working. It has a back end and it's also written in Flutter for native applications Android or IOS. It's back and works with the offline version of special data at the Geo. list. It generates a dual package file contains all the severe answers for each building or for each server. And it also contains the geospatial data for these polygons and points, also landmarks or lines. We talked about Geopackage earlier and the other admin field management document. Debugging part is simple. It generates your packages. And it thinks it checks the versions in each sync. It also tracks. The movement X and Y or let's say last or long while the field worker is moving. It provides the metadata and the settings needed for the tablet to work. Cached with him. It's called by procedure. It's the only part of the system that's called by procedure. The sync process syncs all the data sent from the front end, or in this case the native application. It sinks them server by server. Once done, it says that the sync is correct. It depends heavily on the settings and work areas provided by the field management. Has the remote feature.

Debugging can be done. For the surveys at the application, depending on the operation operating system type, you can check the the debugging folder for IS or Android whether you are Windows or Mac.

The back end is really small. It has multiple modules, but the modules are very very small. The serial module is the greatest one. It's easy to debug, easy to add features to. There are raised inside to determine which which part of the thinking process you want to be merged or not, or updated or inserted or whatever. You can update divergent from the database. As for now the. The table called app underscore versions that table you can increase the version you want and that version you want will get displayed on the application and also at the same clock screen. A Geopackage is also created and encrypted from the back end and decrypted from the application side once it gets received. There are services. Are not in the at the back end of tablets. They are found at the runtime. They are for the tablet services. One of them is the sandbox which holds the images and media files uploaded by the method application. And they are found at that back end also along with the the physical files which are the runtime it sends the HTML, CSS and JavaScript needed to run the runtime at the web view of the network application. These services are found at the runtime by back end, not the type of tracking, but they work alongside each other.

Guess you wanted to talk with the application from the runtime site. You register events through the webview. You could check the any events. I will add some one of the events is called file store. This event is triggered when you let's say upload a picture from the runtime side at the server and it gets sent to the application, the native application. So it will get stored at the physical device and the native application sends back. An absolute path to it. You send that path to the back end, it's gets it gets stored at the survey assets and uploads and it gets retrieved at the website box we mentioned earlier above the tablet services at runtime back end.

There are a lot of system parameter flags. Let's work with each other. Stop the same, stop the same partially or lock the sink or even enable metadata cache. These parameters can be found at the table called system underscore, underscore parameters at the database. They are fetched and. Logic there are. Its logic gets executed at the runtime.
```