# Element

Build the user's requested ChemicalJS proxy website using pnpm and Node.js. Deliver a ZIP containing runnable source, a pinned pnpm lockfile, development and production commands, and setup documentation. Do not publish the site.

## Implementation

Use the current ChemicalJS package and its Svelte 5 Chemical and Frame components. Vite serves the development frontend together with Chemical's proxy middleware and Wisp websocket transport. Production uses Chemical's own Node.js server to serve the built frontend, Scramjet assets, and Wisp. Proxy browsing requires HTTPS or localhost for service workers and a host that supports WebSocket upgrades. Not every external site will work through a web proxy; do not imply VPN-level anonymity or universal compatibility.

Provide a URL/search launcher, back/forward/reload/home controls, helpful readiness/loading feedback, responsive desktop/mobile presentation, locally saved bookmarks and recent visits, and a small settings panel for search preference and clearing saved data. Persist only on this device, not on a managed database. Validate URL schemes, and document restricting access rather than running an unrestricted public proxy.

## Structure

- `src/App.svelte`: launcher, browser toolbar, settings and local application state.
- `src/components/`: reusable brand and UI components.
- `src/lib/`: URL normalization and safely parsed local data.
- `src/styles.css`: global typography and responsive visual design.
- `server/index.js`: production Node.js entry, Chemical routes, readiness and shutdown.
- `vite.config.js`: Svelte and Chemical development integrations.
- `public/`: favicon and route manifest.
- `tests/`: unit and production HTTP checks.
- `README.md`, `LICENSE`, `THIRD_PARTY_NOTICES.md`, `.env.example`: standalone delivery documentation and license notices.

## Design

Directions considered: Copper Terminal (0.07), Paper Laboratory (0.04), Violet Observatory (0.08). Choose Violet Observatory, a quiet nighttime workspace.

**Design movement:** contemporary observatory instrument panel, with editorial typographic scale rather than a generic dashboard. **Principles:** one focused browsing action, restrained surfaces, high contrast, precise functional labels. **Color philosophy:** nearly black aubergine surfaces with a pale lime action color keep the launcher calm and controls recognizable. **Layout:** slim left navigation rail framing an asymmetric main column; a large launcher above a compact bookmarks shelf. Mobile collapses the rail into a header. **Signature elements:** an outlined periodic-element mark, hairline borders, and numbered shortcut cards. **Interaction:** immediate focus feedback, real enabled/disabled navigation controls, persistent preferences and clear loading messages. **Animation:** 160–220ms opacity and translate transitions, slow optional status pulse, no decorative moving backgrounds; respect reduced motion. **Typography:** locally available system sans with a geometric feel for headings, system monospace for technical captions and metadata, no external font request needed. **Brand essence:** a focused Chemical-powered browsing workspace; calm, curious, precise. **Voice:** direct and modest. Examples: “A little more room to explore.” and “Enter a URL or search the web.” **Logo:** framed El element symbol with a small atomic-number caption. **Signature brand color:** pale lime #d5eb85.
