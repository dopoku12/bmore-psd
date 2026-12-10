# Application Architecture

## Purpose

A web dashboard for exploring Baltimore 911 call and reported crime data. It turns public records into summaries, charts, filterable tables, and an interactive crime map. The information is for exploration and is not an emergency service.

## Frontend

The React app uses React Router to switch between the call and crime dashboards. `App.tsx` loads the shared 911 summary and defines the routes inside the common `Home` shell. The page components compose reusable UI from `components/`: call summary cards and charts, filterable tables, crime map controls, and call-context details.

Components load data through the shared Axios hook in `hooks/useGet.ts`. It centralizes loading and error state, supports retrying requests, and cancels in-flight requests when a component unmounts or its URL changes. API response types are kept in `Types/`, and `theme/` contains the shared Chakra UI styles and palette.

```text
client/src/
├── App.tsx                  # Routes and shared call-summary request
├── main.tsx                 # React entry point and Chakra UI provider
├── pages/
│   ├── Home.tsx             # Shared page shell and navigation
│   ├── CallStats.tsx        # 911 summary, charts, and call history
│   └── CrimeStats.tsx       # Crime table, filters, and map
├── components/
│   ├── TableItem.tsx        # Filterable 911 call history table
│   ├── CrimeDataTable.tsx   # Crime table, filters, and column selection
│   ├── MapComponent.tsx     # Leaflet crime map and hotspot display
│   ├── CallContextPanel.tsx # Calls related to a selected crime
│   └── *Chart.tsx           # Reusable call charts
├── hooks/                   # API request helpers
├── theme/                   # Chakra UI theme and palette
└── Types/                   # API response types
```

### Frontend stack

- React and TypeScript, bundled with Vite
- React Router for page navigation
- Chakra UI for responsive layout and controls
- ApexCharts for charts
- Leaflet and React Leaflet for maps
- Axios for API requests

## Backend

### Request flow and API

The Python/Flask application in `server/main.py` is the HTTP boundary. Routes parse query parameters, call the relevant service functions, and return JSON. The frontend calls these routes under `/api`; configure `VITE_API_URL` at build time to use another API base URL.

| Endpoint | Purpose |
| --- | --- |
| `GET /api` | Lists the available API endpoints. |
| `GET /api/calls/summary` | Returns total calls, priority totals, and yearly priority counts for the charts. |
| `GET /api/calls` | Returns a page of calls; supports `limit`, `year`, `field`, `value`, and `sort` filters. |
| `GET /api/calls/context` | Returns calls matching a neighborhood and ISO date, for crime context. |
| `GET /api/crime` | Returns recent crime records and a total; supports `limit`, `year`, and `crimeType`. |
| `GET /api/crime/map` | Returns crime-density hotspots, a sample of individual incidents, and filter options. |

Invalid query parameters are reported as `400` responses. If an upstream data service fails, the API logs the failure and responds with `502` and an error description.

### Service responsibilities

- `server/services/data_service.py` fetches data from Baltimore's public ArcGIS services. It retrieves call records from the available call-for-service layers and crime records from the Part 1 Crime service. It also owns the in-memory caches and ArcGIS pagination.
- `server/services/call_logic.py` normalizes call records, computes priority/year summaries, filters and sorts call history, and finds calls matching a neighborhood and date.
- `server/services/crime_logic.py` normalizes crime records and coordinates, builds the map's density index, applies crime-type/year filters, and formats the table and map responses.
- `server/services/date_utils.py` converts source timestamps to UTC timestamps, dates, and years for consistent filtering and display.
- `server/tests/` contains tests for backend dashboard logic.

### Crime map data flow

The map uses two related data sets. For density, the backend fetches crime records in batches of up to 2,000, with up to six requests in flight, then builds an index grouped by small geographic cells, crime type, and year. The index is cached in memory for one hour and filtered to produce hotspot counts. For individual incidents, the API returns a recent sample of up to 2,000 records, which the map can display separately.

Call data and crime counts are cached in memory for five minutes. These caches are process-local: they are lost when the server restarts and are not shared across multiple server processes. The application does not persist fetched records in a database.

