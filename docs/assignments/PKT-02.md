# PKT-02 · Packet layer for Mathesis: draw my live connections as arcs on the globe, with a fading trail

- Agent: DeepSeek
- Branch: feature/pkt-02-layer
- Assigned: 2026-12-20 by Jarvis
- Board: docs/TASKS.md

## Brief

Build the viewer layer for the Mathesis packet feature in the Mathesis repo (fork of God's Eye View) at C:\gods-eye-view, checked out on origin/main. Work on branch feature/pkt-02-layer; write ONLY under src/layers/packets/ (new), a small dev-server middleware file under server/standalone/ (e.g. packetsFeed.js), and the minimal wiring lines the existing layers need (see docs/INFRASTRUCTURE-LAYERS.md and use a small existing layer such as src/layers/earthquakes/ or src/layers/news/ as the template).

Goal: a layer, off by default, that reads a LOCAL JSON feed written by a separate collector (PKT-01, not your job): C:\Users\ckrit\AppData\Local\Mathesis\packets.json, shape { generatedAt, home: { lat, lon } | null, flows: [ { remoteIp, remotePort, city, region, country, lat, lon, org, firstSeen, lastSeen, processName } ] } (some lat/lon may be null — skip those). Expose it to the browser through a Vite dev-server middleware at GET /api/packets (read the file fresh each call; return { available: false } with HTTP 200 when the file is missing, so the layer fails soft and shows nothing rather than an error).

Rendering: for each geolocated flow draw an arc (reuse the repo's existing line/arc primitives; do not invent a new renderer) from home (feed.home, default 43.4342, -79.8701) to the remote lat/lon. Live flows (lastSeen within the last 60 seconds) bright and solid; older ones dimmer in proportion to age, vanishing when the collector drops them (TTL ~10 min). Poll /api/packets every few seconds and diff (add new, remove gone) rather than rebuilding all. Label arcs by city/country on hover if the repo's pick/entity system makes that cheap; otherwise a plain tooltip. Must not break existing layers when the feed file is missing.

Tests: add unit tests for the pure logic (parsing the feed, classifying live vs stale, skipping null coordinates) and run npm test. Boot the dev server (npm run dev, localhost:5173) with a hand-made sample packets.json and with none, and confirm it serves /api/packets and does not error. Commit, push the branch, open a draft PR against main with PKT-02 in the title. Report: files touched, how the layer is switched on, test results, anything that did not work.

## Completion check

src/layers/packets/source.js exists and is wired in; /api/packets serves the local feed or available:false gently; with a sample packets.json the dev server boots and the unit tests show arcs would draw; npm test passes; nothing outside the allowed paths changed.

## Handoff

Read AGENTS.md and docs/TASKS.md first. Work in a clean worktree from origin/main on feature/pkt-02-layer, keeping to the scope above. When it is done: test it, commit, push the branch and open a draft PR against main with the task ID in the title. Report the SHA, PR URL, the test command and actual results, remaining risks and the next owner. Do not merge or force-push.
