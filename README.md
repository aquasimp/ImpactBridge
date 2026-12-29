# ImpactBridge

Match sample relief requests to volunteers and see where needs are concentrated on a map. This Google Solution Challenge prototype stores records in your browser.

**Try it with sample data.** Open the needs board, add a request, then check its location on the map. The count uses distinct location names across recorded needs. Clearing site data resets the local demo.

[Matching logic](js/volunteer.js) · [Map](js/map.js) · [Browser tests](tests/impactbridge.spec.ts)

## Quick start

Serve the repository root over HTTP:

```bash
python -m http.server 3000 --bind 127.0.0.1
```

Open [the local dashboard](http://127.0.0.1:3000/#dashboard). All sample needs, volunteers, and activity entries load locally from `localStorage`.

To run the Playwright suite (`playwright.config.ts` starts a static server on port 8080):

```bash
npm install
npx playwright install chromium
npm test
```

## Architecture

- **Frontend stack:** Plain HTML/CSS/JavaScript, Leaflet (`leaflet.heat`), Chart.js, Three.js, and GSAP loaded from CDNs in `index.html`.
- **Core modules:** `js/needs.js` (need intake/prioritization), `js/volunteer.js` (profiles and matching), `js/map.js` (geospatial pins and heatmap), `js/activity.js` (event log), `js/gemini.js` (Gemini REST call with local canned fallback).
- **Additional views:** `js/analytics.js`, `js/dashboard.js`, and `js/tracker.js` provide simulated `#analytics`, `#dashboard`, and `#tracker` panels.
- **Optional sync:** `js/firebase-config.js` holds placeholder Firebase settings with `LIVE_MODE: false`.

## Demo boundaries

Use the seeded examples only. Needs, contacts, volunteer profiles and activity are local samples. The dashboard does not dispatch volunteers. A template generates summaries when Gemini is unavailable.

Some views render input as HTML, and client-side configuration is visible to visitors. Keep personal information and API keys out of the browser demo. Maps and external libraries require a network connection.

[GitHub Actions](.github/workflows/ci.yml) · [MIT license](LICENSE)
