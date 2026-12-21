# BDR-01 · Borders layer: country and province lines on the globe from bundled Natural Earth data

- Agent: Codex
- Branch: feature/bdr-01-borders
- Assigned: 2026-12-21 by Jarvis
- Board: docs/TASKS.md

## Brief

Owner request, 21 Dec 2026: "apply the layer to see the country and province lines". Mathesis (C:\gods-eye-view, fork of God's Eye View, origin dmc1177/Mathesis) currently has NO borders/boundaries layer: the layer list in src/data/layerState.js has aircraft, vessels, satellites, weather, earthquakes, drone airspace etc. but nothing that draws country or province outlines. The data is already in the repo, bundled and pinned, so this is a wire-up job, not a data acquisition job.

Goal: a new layer, off by default, called Borders (suggested id 'borders', token to be allocated in layerState.js without colliding), that draws:
- country borders from src/data/local_data/natural_earth/countries.json (admin-0);
- province/state borders from src/data/local_data/natural_earth/states_provinces.json (admin-1), visibly finer/dimmer than country lines.
Both packs are the repo's own encoded-ring format: decode with decodeRing from src/data/adminBoundaries.js (see that file's header comment and src/library/outlines.js for an existing reader of the countries pack). No network fetch, no API key, no new third-party data; do not use the disputed_areas or marine packs in this task.

Rendering: drape polyline rings on the globe with the repo's existing draw primitives/sets (follow src/layers/droneAirspace/index.js and src/layers/submarineCables/ for draped lines; the layer is a boundary LINE overlay, so no fills are needed). Keep it light: rings should decimate/cull by zoom or viewport so the whole world's admin-1 set (3.6 MB encoded) does not stall a frame; measure and report the cost. Lines must sit just above the basemap with no z-fighting and stay legible over both dark and bright imagery.

Wiring: register it the way the existing layers are registered, at every point a layer id appears: layerState.js (id, token, disposition), ui/layerNames.js (+ i18n entries as the pattern requires, at least en), ui/layerPanel.js group, app/constructCatalog.js, app/sourceComposition.js contract, voice/layerManifest.js, hudTelemetry.js and any share-link token list or completeness test that enumerates layer ids. Run npm test and make it pass, including any test that asserts every layer id has a name/token/contract.

Other owners' files: src/layers/packets/ belongs to DeepSeek (PKT-02) — do not touch it. Write your own code under src/layers/borders/ (new), plus the minimal wiring lines listed above.

Verification: unit tests for the pure logic (ring decoding into drawable lines, country vs province classification, culling/decimation, a country and a province known to straddle the antimeridian are not drawn as a stripe across the globe). Boot the dev server (npm run dev; it may take 4173 rather than 5173 if 5173 is busy) and confirm the layer appears in the panel, switches on, and draws country and province lines. Commit, push branch feature/bdr-01-borders, open a draft PR against main with BDR-01 in the title. Report: files touched, layer id and token, how the owner switches it on, frame cost, test command and actual results, anything that did not work.

## Completion check

src/layers/borders/ exists and is registered at every layer-registration point; the Borders layer appears in the layer panel and toggles on without a key or network; country and province lines both draw, country lines visibly stronger; admin-1 culling/decimation is in place and its frame cost reported; npm test passes; no files outside the allowed paths changed; a draft PR with BDR-01 in the title is open against main.

## Handoff

Read AGENTS.md and docs/TASKS.md first. Work in a clean worktree from origin/main on feature/bdr-01-borders, keeping to the scope above. When it is done: test it, commit, push the branch and open a draft PR against main with the task ID in the title. Report the SHA, PR URL, the test command and actual results, remaining risks and the next owner. Do not merge or force-push.
