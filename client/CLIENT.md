# BALTIMORE PUBLIC SAFETY DASHBOARD — FRONTEND CLIENT

The client is a React and TypeScript single-page application built with Vite. It provides dashboards for Baltimore 911 call activity and reported crime, using the Flask API for live data.

## APPLICATION STRUCTURE

- `src/App.tsx` defines the call dashboard at `/` and crime dashboard at `/CrimeStats`.
- `src/pages/` contains the call and crime page compositions and the shared app shell.
- `src/components/` contains reusable tables, charts, map views, and supporting panels.
- `src/hooks/useGet.ts` provides API requests, loading/error state, and retry handling.
- `src/Types/` defines the API response types used by the UI.
- `src/theme/` contains the shared Chakra UI theme.

## TECHNOLOGY

- React and TypeScript
- Vite for development and production builds
- React Router for page navigation
- Chakra UI for UI components and responsive layout
- ApexCharts for data visualization
- Leaflet and React Leaflet for maps
- Axios for API requests

## API CONFIGURATION

The client uses `/api` as its default API base path. Set `VITE_API_URL` at build time to use a different API base URL. During local development, Vite proxies `/api` requests to `http://0.0.0.0:8000`, as configured in `vite.config.ts`.

## DEVELOPMENT

From the `client/` directory:

```sh
npm install
npm run dev
```

The development server prints the local URL when it starts. The Flask API must also be running for dashboard data to load.

## AVAILABLE SCRIPTS

- `npm run dev` — start the Vite development server.
- `npm run build` — run the TypeScript project build and create the production bundle in `dist/`.
- `npm run lint` — run ESLint.
- `npm run preview` — preview the production build locally.
