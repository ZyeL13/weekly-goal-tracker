# Weekly Goal Tracker (Clockify add-on)

A Clockify sidebar add-on that shows your weekly tracked-hours goal at a glance:
progress bar, per-day breakdown, and billable vs non-billable split.

Pure static UI-only add-on — no backend, no data storage outside your browser.
It only reads time entries you can already see, using the user token Clockify
provides to the UI component (`auth_token` query parameter → `X-Addon-Token` header).

## Files
- `manifest.json` — Clockify manifest schema 1.5.1 (scopes: `TIME_ENTRY_READ`, `USER_READ`; plan: FREE)
- `index.html` — the entire UI (vanilla JS, no external dependencies, CSP-safe)
- `icon.png` — 512×512 listing/settings icon

## Behavior
- Week starts Monday (Sunday option stored in localStorage: `wgt:weekStart`)
- Weekly target defaults to 40h, editable via the pill (stored: `wgt:weeklyGoal`)
- Theme follows the user's Clockify theme (dark/light) via token claims
- Live-updates when time entries change (window events) and auto-requests a
  fresh token via the `refreshAddonToken` event on 401
- Progress bar turns green near the goal and violet past 100%

## Test on developer.clockify.me
1. Host this directory on any static HTTPS host (e.g. GitHub Pages).
2. In the manifest, set `baseUrl` to the hosted URL.
3. On developer.clockify.me → Add-ons → create/point the add-on version's
   testing manifest URL at `https://<host>/manifest.json`.
4. Install it on the test workspace from the add-on settings tab; open the
   "Weekly Goal" entry in the sidebar's Add-ons section.

## Install (production)
Install from the CAKE.com Marketplace once published; requires Clockify only.
