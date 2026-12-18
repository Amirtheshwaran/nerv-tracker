# nerv-tracker

Browser-based 3D tracker for active satellites and near-Earth objects built with Three.js, TypeScript, `satellite.js`, and Vite.

**Live demo:** [amirtheshwaran.github.io/nerv-tracker](https://amirtheshwaran.github.io/nerv-tracker/)

No backend is required; data fetching, SGP4 orbital propagation, and rendering run entirely in the browser.

## Data sources and offline behavior

| Source | Endpoint used | Caching / offline behavior |
| --- | --- | --- |
| Active satellites | CelesTrak GP JSON (`celestrak.org/NORAD/elements/gp.php?GROUP=active&FORMAT=json`), 8 s timeout | Cached 3 hours via Cache API (`nerv-data-v1`). Falls back to bundled offline snapshot `public/tle-active.json` (14,875 records, epoch `2026-03-26`) when live fetch fails. Propagated off-main-thread in `src/workers/sgp4.worker.ts` using SGP4. |
| Close-approach asteroids | NASA NeoWs API (`api.nasa.gov/neo/rest/v1/feed` and `/neo/{id}`), used as a CORS-friendly proxy for JPL/CNEOS data | Cached in `localStorage` (30 min feed, 7 days per-object orbits). **No bundled offline fallback:** offline or rate-limited (`429`) loads show an error and retry option. |
| Sun, Moon, planets | Computed locally from Keplerian orbital elements (`src/kepler.ts`) | Works fully offline. |

## API key rate limits

A cold uncached load sends 1 feed request plus up to 14 sequential `/neo/{id}` requests (up to 15 requests total). NASA's default `DEMO_KEY` allows roughly 30 requests/hour, so two cold loads can exhaust it.

Get a free key at [api.nasa.gov](https://api.nasa.gov) and open the app once with `?key=YOUR_KEY`. The key is stored in `localStorage` for subsequent visits.

## Development

```bash
npm install
npm run dev
```

Build and deploy (default branch is `master`; `deploy` publishes `dist/` to `gh-pages`):

```bash
npm run build
npm run deploy
```

Note: `npm run build` runs `tsc && vite build` with `base: './'` in `vite.config.ts`. No automated test suite is configured yet.

## Controls

Drag to orbit, scroll to zoom, click an object to track it, and press `Esc` to return to Earth. HUD buttons provide quick focus and time-warp controls.

## Limitations

- Bundled satellite fallback `public/tle-active.json` is dated `2026-03-26` (6.2 MB); SGP4 propagation accuracy degrades over time when running offline against an older snapshot.
- `src/hud.ts` renders some API-supplied names and error messages via `innerHTML` without HTML escaping.
- Google Fonts (`Share Tech Mono`, `Rajdhani`) are loaded externally in `index.html` and fall back to system monospace when offline.
- No `LICENSE` file is currently committed in this repository.
