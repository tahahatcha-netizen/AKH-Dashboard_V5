# Speckle Hospital BIM & CSV Room Dashboard

A static web application for viewing your Speckle Revit model (`https://app.speckle.systems/projects/cdc6ab8d3b/models/f678e2b160`) alongside sample room schedule data from CSV files. The site is deployed publicly with GitHub Pages; only publish data approved for public access.

## Repository Layout

- `index.html` — Self-contained web app with the fixed Speckle WebGL viewer, CSV room-number join engine, inspector, and dashboard.
- `akh-logo.png` — Header logo displayed by the dashboard.
- `src/bridge/` — Speckle bundle reader and Viewer loader used for current bundle-based model versions.
- `scripts/build-site.cjs` — Builds the browser bridge at `bridge/bundleLoader.js` and copies it with the static site to `dist/`.
- `data/AKH_Hyg_v1.csv` — Hospital room schedule loaded automatically by the dashboard.
- `data/Logbuch_testv1.csv` — Optional layout logbook with additional room planning fields.
- `data/sample_rooms.csv` — Sample hospital room schedule keyed by `room_number`.
- `.github/workflows/deploy-pages.yml` — Builds and deploys `dist/` to GitHub Pages on pushes to `main`.
- `.gitignore` — Ignores OS/IDE artifacts and local secret/env files.

## Working Locally & With Claude Code

1. Download and extract the project files into your local repository directory.
2. Run `npm ci`, then `npm start`. This builds the Speckle bundle loader and starts the local preview at `http://localhost:8080/`, where the app fetches `data/AKH_Hyg_v1.csv`. Opening `index.html` directly as a `file://` URL will not load the bundled CSV or bridge.
3. Use the sidebar's **Building Name** and **Etage** buttons to select a building or floor; matching model rooms are highlighted in the WebGL viewer when the model is loaded and room numbers match the CSV. Use the room dropdown for an individual room. Dashboard filters and KPI cards update to the current selection. Selected-area totals come from the Speckle room `Area` properties (displayed in m²), not from CSV area fields; ambiguous room-number matches are excluded, and the card reports how many rooms have area data.
4. Use **Load Layout Logbook** in the CSV tab to switch to the extra planning fields (including room type and flooring). This replaces the active CSV; it does not merge potentially ambiguous room keys from both sources. Layout Logbook area values do not override the Speckle model area totals.
5. The fixed Speckle WebGL model loads automatically. The Building, Etage, and Room selectors highlight matching model objects; clicking an object updates the dashboard, and hovering over a room shows its name and station. Matching uses room-number values in the model and the CSV `Raumnummer` column. The app uses WebGL instead of the hosted embed iframe because the iframe does not expose the selection and object data needed to synchronize the dashboard. The app links data in the browser; it does not write changes back to Speckle.

## GitHub Pages Deployment

- For initial setup, enable GitHub Pages in repository **Settings → Pages** and select **GitHub Actions** as the source. Pushes to `main` then trigger the workflow to run `npm ci`, build the static site, and deploy `dist/`.
- The build also writes `bridge/bundleLoader.js` at the repository root so branch-based Pages builds can load the viewer bridge.
- The GitHub Pages site and every file in `data/` are publicly accessible; this project includes sample data approved for public access. Do not replace it with confidential or personal data.
- The app has no built-in authentication. Speckle project permissions are separate from GitHub Pages access.
- For local testing, run `npm ci` and `npm start`; `server.js` serves the built site at `http://localhost:8080/`.

Use Claude Code in the repository folder to customize room columns, 3D room mappings, or Speckle viewer integration.

The bundle bridge follows Speckle's [Viewer bundle loading guide](https://docs.speckle.systems/developers/viewer/loading-bundles) and its [official example](https://github.com/specklesystems/speckle-docs-new/tree/main/examples/viewer-bundle-bridge). The vendored SGEO decoder's license/source details are retained in `src/bridge/vendored.ts`.
