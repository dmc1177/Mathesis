# Mathesis shared task board

Mathesis is a fork of God's Eye View (`bilawalsidhu/gods-eye-view`) at `dmc1177/Mathesis`. Scope as set by the owner: present-day only, no future layer, history as link-outs (parked).

Agents: Codex owns integration, tooling and review. DeepSeek owns the packet layer. Jarvis writes the briefs. Keep to the scope of the brief; do not touch files outside it; open a draft PR against `main` with the task ID in the title.

## Queue

| Task | Status | Owner and branch | Scope and next step |
|---|---|---|---|
| PKT-01 | Assigned | Codex · `feature/pkt-01-collector` | Collector: sample this PC's outbound TCP connections into a local JSON feed (`tools/packets/collect.mjs`). Brief: [docs/assignments/PKT-01.md](assignments/PKT-01.md). |
| PKT-02 | Assigned · [brief](assignments/PKT-02.md) | DeepSeek · feature/pkt-02-layer | src/layers/packets/source.js exists and is wired in; /api/packets serves the local feed or available:false gently; with a sample packets.json the dev server boots and the unit tests show arcs would draw; npm test passes; nothing outside the allowed paths changed. |

## Done

| Task | PR | Owner | Result |
|---|---|---|---|
