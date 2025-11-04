# Tiles Fetcher with GIS API

A Node.js server that acts as a proxy for fetching map tiles from various sources, including authenticated GIS services.

## Features

- Proxy server for map tiles
- Support for dynamic tile URLs
- Atlas service integration with token authentication
- Automatic token refresh
- Support for multiple tile formats
- Custom tile endpoints

## Prerequisites

- Node.js installed
- npm package manager
- Access to tile services
- Authentication credentials for Atlas service (if using)

## Installation

1. Clone or download the module
2. Install dependencies:
```bash
npm install
```

## Configuration

Create a `.env` file with the following variables:
```env
PORT=3000
INTERVAL_IN_MINUTES=55
AUTH_API=your_auth_api_url
XYZ_URL=your_xyz_url
AUTH_API_KEY=your_api_key
AUTH_CLIENT_ID=your_client_id
AUTH_GRANT_TYPE=your_grant_type
```

## Endpoints

### 1. Dynamic Tiles
`GET /tiles-dynamic/:z/:y/:x?url=tile_url`
- Proxies tiles from any XYZ tile service
- Parameters:
  - z: zoom level
  - y: y coordinate
  - x: x coordinate
  - url: base URL of the tile service

### 2. Atlas Tiles
`GET /atlas/tiles-dynamic/:z/:y/:x`
- Fetches tiles from Atlas service with authentication
- Automatically handles token refresh

### 3. Specific Tiles Service
`GET /tiles/:url/:z/:y/:x`
- Predefined endpoint for specific tile service

## Token Management

- Automatically fetches and refreshes access token
- Configurable refresh interval (default: 55 minutes)
- Error handling for token retrieval

## Running the Server

```bash
node script.js
```

The server will start on the configured port (default: 3000).