# GeoPackage in Field-Management System

## What is GeoPackage?

GeoPackage (`.gpkg`) is an **open, platform-independent SQLite-based file format** for storing geospatial data. Think of it as a single file that contains both:
- **Spatial data** (maps, polygons, points, lines)
- **Attribute data** (survey answers, metadata, descriptions)

It's essentially a portable database that can work completely offline.

---

## Why Do We Need It?

### The Problem
Field workers operate in areas with:
- No internet connectivity
- Limited or unreliable network access
- Need for real-time data collection

### The Solution
GeoPackage provides:
1. **Complete Offline Capability**
   - All map data and survey information in one file
   - No server connection required while working in the field

2. **Data Integrity**
   - Single file contains everything needed
   - Encrypted for security
   - Prevents data loss or corruption

3. **Bidirectional Sync**
   - Field worker downloads GeoPackage with assignments
   - Works offline collecting survey data
   - Syncs completed work back to server

---

## How We Use It in Our System

### Generation Process

**Location:** Tablet Backend (NestJS Service)

1. **Server Preparation**
   ```
   Field-Management assigns work areas
        ↓
   Backend fetches spatial data from GEO_DIST
        ↓
   GeoPackage generation begins
   ```

2. **Data Population**
   - Creates feature tables for each layer (e.g., Buildings, Roads, Landmarks)
   - Adds geometry columns (POINT, POLYGON, MULTILINESTRING)
   - Includes survey-specific fields:
     - `SURVEY_ANSWERS`: JSON containing all survey data
     - `STATUS`: Survey completion status
     - `SERIAL`: Unique identifier for the record
     - `Transferred`: Sync status flag
     - `LABEL`: Display label for the feature

3. **Spatial Data Structure**
   - Uses WGS84 coordinate system (EPSG:4326)
   - Creates R-Tree spatial indexes for fast queries
   - Stores geometry in standardized format

4. **Survey Integration**
   - Matches GIS features with existing survey answers
   - Pre-populates answered surveys
   - Marks completion status for each feature

5. **Encryption**
   - File encrypted with a secret key
   - Decrypted by tablet application upon receipt
   - Ensures data security during transfer

### Key Features in Our Implementation

**Shape Type Mapping:**
- Type 3 → POINT (e.g., landmarks, single locations)
- Type 2 → MULTILINESTRING (e.g., roads, paths)
- Type 1 → POLYGON (e.g., buildings, districts)

**Attribute Fields:**
```
CODE        - Unique identifier code
DESC_EN     - English description
DESC_AR     - Arabic description
REF_ID      - Reference ID for linking
```

**Survey-Specific Fields:**
```
SURVEY_ANSWERS  - Complete survey data (JSON)
STATUS          - 1=Not Started, 2=In Progress, 3=Completed, 4=Reviewed
SERIAL          - Record serial number
Transferred     - Sync flag (null=pending, 1=synced)
LABEL           - Display text for UI
```

### Workflow in Practice

```
1. Assignment Phase
   └─ Admin assigns blocks to field worker

2. Download Phase
   └─ Tablet app requests GeoPackage
   └─ Backend generates encrypted file
   └─ App downloads and decrypts locally

3. Offline Work Phase
   └─ Field worker sees map with assigned areas
   └─ Selects features (buildings/points)
   └─ Fills survey forms
   └─ Data saved locally in GeoPackage

4. Sync Phase
   └─ Worker returns to internet connection
   └─ App encrypts and uploads GeoPackage
   └─ Backend processes changes server by server
   └─ Updates reflected in Field-Management

5. Progress Tracking
   └─ Admin sees completion status
   └─ Can preview collected data
   └─ Monitors field worker progress
```

---

## Technical Advantages

### Performance Optimizations
- **R-Tree Indexing:** Fast spatial queries even with thousands of features
- **SQLite Backend:** Proven, lightweight, and fast
- **Single File:** No complex file management needed

### Reliability
- **ACID Compliance:** Atomic transactions prevent data corruption
- **Standard Format:** Compatible with GIS software (QGIS, ArcGIS, etc.)
- **Cross-Platform:** Works on Android and iOS identically

### Flexibility
- **Dynamic Schema:** Can add custom fields per survey
- **Multiple Layers:** Different geometry types in one file
- **Metadata Storage:** Additional tables for system parameters

---

## System Integration

**Related Components:**
- **GIS-ETL:** Provides source spatial data
- **GEO_DIST Table:** Contains master spatial data
- **Tablet Backend:** Generates and processes GeoPackages
- **Crypto Service:** Handles encryption/decryption
- **Field-Management:** Orchestrates assignments and monitors progress

**Storage Location:** Configured via `GPKG_STORAGE_PATH` environment variable

---

## Key Takeaways

1. **GeoPackage = Portable Offline Database**
   - Everything field workers need in one encrypted file

2. **Enables Offline-First Workflow**
   - Critical for field work in remote areas
   - No dependency on network connectivity

3. **Two-Way Data Flow**
   - Download: Get assignments and map data
   - Upload: Send completed surveys back

4. **Security & Integrity**
   - Encrypted during transfer
   - Transactional updates prevent corruption
   - Status tracking ensures data completeness


**Result:** Reliable data collection without network dependency