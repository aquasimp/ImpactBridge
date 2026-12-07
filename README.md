# ImpactBridge

A relief-coordination demo built around three records: a field report, a need and a volunteer assignment. A coordinator can turn a report into a prioritised request, find volunteers with relevant skills and track the assignment on a map.

## Try the demo

From the repository root, start a static server:

```bash
python -m http.server 3000
```

Open [ImpactBridge](http://localhost:3000). The bundled sample data lets you explore the dashboard without a cloud account. Try entering a report, reviewing its suggested category and opening the volunteer view.

## How the pieces fit

| Part | Responsibility |
| --- | --- |
| [Needs](js/needs.js) | Review and organise requests for assistance. |
| [Volunteers](js/volunteer.js) | Manage volunteer profiles, skills and assignments. |
| [Map](js/map.js) | Display the geographic distribution of needs. |
| [Report analysis](js/gemini.js) | Extract structured details from text, with a local fallback. |
| [Firebase configuration](js/firebase-config.js) | Configure the optional shared backend. |

The interface runs in the browser. Anything placed in its JavaScript is visible to visitors. The default demo is the appropriate way to share the project without distributing a private model API key.

## Browser tests

```bash
npm install
npx playwright install chromium
npm test
```

The [Playwright configuration](playwright.config.ts) starts a static server on port 8080 for the suite. [MIT license](LICENSE)
