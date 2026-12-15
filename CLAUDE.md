# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

"משחק הקיבוצים" — a Hebrew (RTL) browser game: the player is shown a kibbutz name and clicks its location on a map of Israel. Static site with no build step, no package manager, no tests. All UI text, comments and commit messages are in Hebrew.

## Running locally

`index.html` loads `kibbutzim.kml` via `fetch`, so it must be served over HTTP (not `file://`):

```
python3 -m http.server 8000   # then open http://localhost:8000
```

Kibbutz data is cached in `localStorage` under `kibbutzim_data_v3`. After editing `kibbutzim.kml`, clear that key in the browser (or bump the key version in `fetchKibbutzimData`) — otherwise the old data keeps loading, for users too.

## Architecture

Everything lives in `index.html`: inline `<style>`, HTML panels, and one inline `<script>`. Much of the JS is written as long single-line functions — edit with targeted replacements rather than reformatting. The file uses CRLF line endings; keep them.

External dependencies are loaded from CDNs and pinned to fixed versions:
- Leaflet 1.9.4 (JS + CSS, SRI).
- maplibre-gl 5.24.2 and maplibre-gl-leaflet 0.1.4 (SRI).
- Firebase 10.8.1 compat SDK (App, Firestore, Auth; project `kibbutzes`, SRI).
- Google Analytics (gtag) and Google AdSense (`ads.txt`). These are dynamic and cannot carry SRI.

When bumping a pinned version, recompute the hash: `curl -sL URL | openssl dgst -sha384 -binary | openssl base64 -A`, and update `integrity`.

Base map: OpenFreeMap Positron (free, no key, commercial use allowed). The credit "OpenFreeMap © OpenMapTiles Data from OpenStreetMap" is mandatory. The game has no satellite layer.

**Data source:** `kibbutzim.kml` (Google Earth export). Each `<Placemark>` gives `name` and `coordinates` (lng,lat). The name list also populates the `kibbutz-list` datalist used at onboarding.

**Auth/user flow:** Google sign-in via popup or guest mode. `setupAuthListener` decides between restoring a known user and showing the onboarding modal (new user, or `justLoggedIn` flag set by an explicit login). Onboarding requires picking a location that exactly matches a kibbutz name from the KML, or the special values `"מושבניק"` / `"כללי"`. Changing location deletes the user's existing leaderboard entry.

**Firestore collections:**
- `users/{uid}` — name, email, location.
- `leaderboard` — one doc per user (`uid`, `name`, `location`, `score`, `timePlayed`, `timestamp`); only updated when a new personal best is set. Local top-5 query (`where location == … orderBy score`) needs a composite index.
- `sponsors` — submissions from the sponsor modal.

Guests' high score is stored only in `localStorage` (`kibbutz_high_score_v3`). Leaderboard reads are cached in memory for `CACHE_TIME` (60s). Leaderboard rows are cached as data (`{name, score}`), not HTML.

**Game loop:** 10 rounds (`MAX_ROUNDS`), 15s timer each. Score per round = `floor(100 * exp(-dist_km / 30))`. Games finished faster than `MIN_GAME_TIME` (85s) are treated as cheating and not saved. Extras: "farmer" speech-bubble rounds with distance-based messages; ≤3 km hits trigger one of three full-screen animations (tractor / sheaf / dining hall), timed by `R_TO_L_DURATION`.

`manifest.json` makes it installable as a PWA (no service worker).

## Map

- `loadBaseMap()` loads the Positron style, removes every `symbol` layer (no labels on the base map), and `applyMapColors()` recolors it via `MAP_COLORS` (light green, light-blue water, neutral built-up areas, distinct roads).
- On load failure a message with a retry button is shown. Never fall back to CARTO or any other provider without confirmed commercial licensing. CARTO basemaps returned "API KEY REQUIRED" tiles and are not licensed for commercial use.
- `ResizeObserver` on `#map` calls `invalidateSize`, `resize()` on the MapLibre canvas, and re-applies `setGameView()` while `gameFramed` is true. This keeps the MapLibre canvas in sync; it is required because MapLibre does not follow Leaflet resizes.
- **Welcome view** (`setWelcomeView`): `setView([32.0, 34.9], 7.5)`. Approved; do not change.
- **Game view** (`setGameView`): zoom `GAME_ZOOM = 7.9`, longitude `GAME_LNG = 34.9`. The north edge of the Golan (`GOLAN_NORTH_LAT = 33.336`) is anchored `GAME_TOP_MARGIN_PX = -39` px from the top. A negative value means a small part of the north edge is cut, and more of the south is visible. Applied at game start and at the start of each round. Approved after manual checks; do not change without a new manual check.
- `clearRoundLayers()` removes the markers, the result line and the result label. It is the single reset point, called at game start, round start and when returning to the welcome screen.
- **Result label** (`showResultLabel` / `placeResultLabel`): an HTML element `.result-label` above the map, not a Leaflet tooltip. Leaflet recomputes tooltip position on every zoom and does not clamp it to the map. The label sits beside the true location, on the side facing the guess. It is clamped to the map with an 8 px margin, hidden during `movestart`, and repositioned on `moveend`, `zoomend` and `resize`.
- The result is framed with `map.fitBounds(..., {padding: [40, 40]})`.
- Distance (`distanceTo`), score and the marker positions are computed from raw coordinates and are not affected by the view settings.

## Security

- Player names from Firestore are rendered only with `textContent` through `renderLeaderboard`. Do not reintroduce `innerHTML` with user data. The remaining `innerHTML` uses take constants or numbers only.
- Firestore security rules are not in the repository. They were verified manually by the project owner in the Firebase Console. Claude did not verify them. Any change to rules or to the data shape must be checked there again.
- Firebase config and project data are not changed by Claude without explicit approval.

## Deferred to future development

- Monetization and Google AdSense approval.
- Privacy and user consent (GA `user_id`, ads consent banner).
- Image optimization and performance (`icon.png` ~327 KB, `farmericon.png` ~386 KB; defer `maplibre-gl.js`; cache the OpenFreeMap style).
- Anti-cheat improvements (score and timing are computed client-side).
- New features.

## Working procedure

After every substantial change:
1. Check whether CLAUDE.md needs updating; show the proposed update and get approval before writing it.
2. Report what changed, which tests were run, and what was not tested.
3. Show the proposed project-memory update and get approval before writing it.
4. Never commit, push, merge or deploy without explicit approval.
5. Never change user data or Firebase without explicit approval.
6. This procedure itself is part of CLAUDE.md and must be kept.
7. Group related tasks into one work round and report one summary at the end, instead of stopping after each small fix.
8. Visual changes (map, labels, credits, positions) are checked manually by the project owner. Do not run Selenium or automated browser tests unless asked. Basic code checks (syntax, logic) are allowed.
9. If a fix still fails after two verification attempts, stop and report the findings before continuing.
