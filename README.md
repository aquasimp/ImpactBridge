# ImpactBridge

Client-side disaster-relief and volunteer coordination prototype created for Google Solution Challenge 2026. It pairs community needs with volunteer skill records in the browser, parses pasted field reports, and renders interactive maps and dashboards without requiring a backend server.

## Quick start

Serve the repository root over HTTP:

```bash
python -m http.server 3000
```

Open `http://localhost:3000`. All sample needs, volunteers, and activity entries load locally from `localStorage`.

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

## Known limitations

- **Simulated data and offline AI fallback:** Contacts, needs, volunteers, and `#tracker` / `#analytics` / `#dashboard` metrics are seeded client-side in `localStorage`. When no Gemini API key is set in `js/gemini.js`, `buildLocalResponse()` returns template-based summaries; any key placed in browser JS is exposed to every visitor.
- **Hardcoded stats:** The map summary card in `js/map.js` hardcodes `12` for "States Covered".
- **XSS and frontend hardening:** Although `js/gemini.js` escapes chat output via `GeminiAI.escapeHtml`, other `innerHTML` render paths in `js/activity.js`, `js/needs.js`, `js/volunteer.js`, `js/map.js`, and `js/app.js` interpolate strings without escaping. CDN scripts in `index.html` also lack Subresource Integrity (`integrity`) attributes, and several views re-bind listeners on re-render.
- **Maintenance:** Four Dependabot branches are currently open against `main` (`actions/checkout`, `actions/setup-node`, `@playwright/test`, `serve`).

Licensed under the [MIT License](LICENSE).
