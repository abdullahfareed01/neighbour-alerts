# Neighbour Alerts

A community-safety **frontend prototype** for exploring incident maps, reporting workflows, and administrative dashboards.

[Live demo](https://neighbouralerts.netlify.app/dashboard)

> **Development status:** The incident and authentication API functions currently return simulated responses. This is a demonstration, not a verified source of live crime information or an emergency service.

## What the interface includes

- Interactive incident map using Leaflet and React Leaflet.
- Location-aware mapping and routing through OSRM.
- Incident reporting and user-profile interfaces.
- Login, registration and protected routes using simulated authentication.
- Administrative dashboard with incident, user, map and analytics views.
- Light and dark themes and responsive layouts.

## Technology

React 18, Vite, React Router, Leaflet / React Leaflet, Tailwind CSS, Framer Motion and OSRM.

## Run locally

```bash
git clone https://github.com/abdullahfareed01/neighbour-alerts.git
cd neighbour-alerts
npm ci
npm run dev
```

Open the URL printed by the development server. A recent Node.js release compatible with Vite 7 is required.

```bash
npm run lint
npm run build
npm run preview
```

No backend credentials are required for the mocked incident/authentication flows. Map and routing functionality may require internet access.

## Project structure

| Path | Purpose |
| --- | --- |
| `src/pages/` | Public and resident views |
| `src/admin/` | Admin routes, views and context |
| `src/components/` | Map, incident, analytics and UI components |
| `src/context/` | Application state and providers |
| `src/services/api.js` | Simulated API and backend integration contract |
| `src/services/routingService.js` | Routing service |
| `src/data/` | Demonstration data |

## Screenshots

<img width="1920" height="921" alt="N_Alerts" src="https://github.com/user-attachments/assets/e33b3d04-9cf6-4d1b-b54c-bcd9f882b60e" />

<img width="1920" height="930" alt="N_Alerts1 0png" src="https://github.com/user-attachments/assets/b136161b-dbd3-4ad0-98d3-3e3e3faaed95" />

<img width="1920" height="922" alt="N_Alerts1 1" src="https://github.com/user-attachments/assets/170f965b-f107-4891-87b9-713785a3cd4b" />

## Next steps

- Connect a real backend with persistent incident reporting.
- Implement secure server-side authentication and role-based authorization.
- Add verified moderation, filtering, and improved map layers.
- Validate accessibility, mobile usability and end-to-end workflows.

## License and credits

MIT — see [LICENSE](LICENSE). Mapping uses [Leaflet](https://leafletjs.com/), [OpenStreetMap](https://www.openstreetmap.org/) and [OSRM](https://project-osrm.org/).

## Author

Abdullah Fareed · [GitHub](https://github.com/abdullahfareed01) · [LinkedIn](https://www.linkedin.com/in/abdullahfareedeng)
