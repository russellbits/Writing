Build a static SvelteKit website for an interactive personal landmark and trip map using Leaflet and per-trip `.geojson` files.

### Workflow & Approach
Use your Superpowers workflow: briefly confirm any open design details if needed, write a concise implementation plan before modifying files, implement cleanly in small verified steps, and verify the production static build before finishing.

### Tech Stack & Configuration
- **Framework:** SvelteKit (Svelte 5 runes syntax: `$props()`, `$state()`) using JavaScript (no TypeScript unless required by default scaffolding, keep it minimal).
- **Build Target:** `@sveltejs/adapter-static` configured to output a single self-contained static directory (`build/`) with `export const prerender = true` in `src/routes/+layout.js` and `fallback: undefined`.
- **Mapping:** `leaflet` installed via npm (`leaflet/dist/leaflet.css` + dynamic `await import('leaflet')` inside `onMount` so SSR/prerendering never fails on `window`).
- **Styling:** Clean, lightweight semantic HTML and CSS (no heavy CSS frameworks or bloat).

### Data & Directory Architecture
- `src/lib/trips/*.geojson` — Individual trip files. Each file is a valid GeoJSON `FeatureCollection` supporting both `Point` features (visited landmarks) and `LineString` features (traced hike/route paths), with optional top-level metadata (`name`, `color`) and feature `properties` (`title`, `date`, `notes`, `photo`).
- `static/images/` — Directory for landmark photographs referenced by relative paths (e.g., `/images/example.jpg`) so Vite copies them into `build/images/`.
- `src/routes/+page.js` — Use `import.meta.glob('$lib/trips/*.geojson', { eager: true })` at build time to load all trip files, derive slugs from filenames, apply sensible fallback names/colors, and pass the structured `trips` array to `+page.svelte`.

### Core Features & UI
1. **Interactive Leaflet Map:**
   - Base layer using OpenStreetMap tiles with proper attribution.
   - Render each trip's `LineString` routes and `Point` markers styled by that trip's assigned color.
   - Clicking a landmark opens a Leaflet popup displaying the landmark `title`, trip name, `date` (if present), `photo` thumbnail (if present), and `notes`.
   - Automatically fit map bounds (`fitBounds`) on initial load to encompass all loaded trips.
2. **Trip Control Sidebar / Panel:**
   - Responsive layout (sidebar on desktop, collapsible or stacked panel on mobile) listing all trips with color swatches.
   - Checkboxes to toggle individual trip layers on and off the map.
   - Clicking a trip title flies/zooms the map (`fitBounds`) to that specific trip's extent.
3. **Sample Data & Documentation:**
   - Include 2 realistic sample `.geojson` trip files in `src/lib/trips/` (one containing both a `LineString` route and `Point` landmarks, and another with `Point` landmarks) plus placeholder SVG/image assets in `static/images/` so the app renders immediately out of the box.
   - Add a brief `README.md` documenting the GeoJSON schema and how to add new trips and photos.
4. **GitHub Actions Deployment:**
   - Add `.github/workflows/deploy.yml` triggered on pushes to `trunk` that runs `npm ci`, `npm run build`, and deploys `build/` via `rsync` over SSH using repository secrets (`DEPLOY_KEY`, `SSH_HOST`, `SSH_USER`, `TARGET_DIR`).

### Verification Criteria
- Run `npm run build` and confirm it exits `0` and produces a complete static site in `build/` with zero prerender or SSR errors.
- Preview the built output (`npx vite preview`) and verify that the map loads, sample trips and popups render properly, layer toggling works, and zooming to an individual trip works.