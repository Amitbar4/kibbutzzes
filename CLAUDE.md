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

Everything lives in `index.html`: inline `<style>`, HTML panels, and one inline `<script>`. Much of the JS is written as long single-line functions — edit with targeted replacements rather than reformatting.

External dependencies are loaded from CDNs: Leaflet 1.9.4 (map; Carto no-labels tiles, Esri satellite tiles for "special" rounds), Firebase 10.8.1 compat SDK (Auth + Firestore, project `kibbutzes`), Google Analytics (gtag), Google AdSense (`ads.txt`).

**Data source:** `kibbutzim.kml` (Google Earth export). Each `<Placemark>` gives `name` and `coordinates` (lng,lat). The name list also populates the `kibbutz-list` datalist used at onboarding.

**Auth/user flow:** Google sign-in via popup or guest mode. `setupAuthListener` decides between restoring a known user and showing the onboarding modal (new user, or `justLoggedIn` flag set by an explicit login). Onboarding requires picking a location that exactly matches a kibbutz name from the KML, or the special values `"מושבניק"` / `"כללי"`. Changing location deletes the user's existing leaderboard entry.

**Firestore collections:**
- `users/{uid}` — name, email, location.
- `leaderboard` — one doc per user (`uid`, `name`, `location`, `score`, `timePlayed`, `timestamp`); only updated when a new personal best is set. Local top-5 query (`where location == … orderBy score`) needs a composite index.
- `sponsors` — submissions from the sponsor modal.

Guests' high score is stored only in `localStorage` (`kibbutz_high_score_v3`). Leaderboard reads are cached in memory for `CACHE_TIME` (60s).

**Game loop:** 10 rounds (`MAX_ROUNDS`), 15s timer each. Score per round = `floor(100 * exp(-dist_km / 30))`. Games finished faster than `MIN_GAME_TIME` (85s) are treated as cheating and not saved. Extras: one random "special" round flies to the location on satellite imagery (a hit ≤3 km pushes it to the next round); "farmer" speech-bubble rounds with distance-based messages; ≤3 km hits trigger one of three full-screen animations (tractor / sheaf / dining hall), timed by `R_TO_L_DURATION`.

`manifest.json` makes it installable as a PWA (no service worker).
