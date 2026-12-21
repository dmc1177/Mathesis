# PKT-01 · Packet feed collector: sample this PC's outbound connections into a local JSON feed

- Agent: Codex
- Branch: feature/pkt-01-collector
- Assigned: 2026-12-20 by Jarvis
- Board: docs/TASKS.md

## Brief

Build the data collector for the Mathesis packet layer in the Mathesis repo (fork of God's Eye View) at C:\gods-eye-view. Work on branch feature/pkt-01-collector; write ONLY under tools/packets/ (new) and its own tests.

Goal: a small Node script (node >= 24) tools/packets/collect.mjs that every few seconds samples this Windows PC's active outbound TCP connections and writes a rolling JSON feed that the globe layer (PKT-02, a different agent) will read. No admin rights may be assumed: use `netstat -ano` or `Get-NetTCPConnection` (both work as a standard user), never a packet sniffer, never pcap/pktmon.

For each flow record: remoteIp, remotePort, processName (map PID via tasklist or Get-Process), firstSeen (ISO), lastSeen (ISO), state. Ignore loopback and private/link-local/CGNAT ranges (10/8, 172.16/12, 192.168/16, 127/8, 169.254/16, 100.64/10, ::1, fc00::/7, fe80::/10). Never capture or store payloads or DNS names of requests; no packet content.

Geolocation: enrich each distinct public remote IP once via a free HTTPS API that accepts batch lookups (ip-api.com/batch, http://ip-api.com/batch is free non-commercial; use a provider that works over HTTPS if available, else document the choice), cache results in a small local cache file so each IP is looked up at most once; handle rate limits and offline failure gracefully (record null location, never crash).

Output: write atomically (temp file + rename) to a path given by --out, default C:\Users\ckrit\AppData\Local\Mathesis\packets.json. Shape (document it in tools/packets/README.md): { generatedAt, home: { lat, lon } | null, flows: [ { remoteIp, remotePort, city, region, country, lat, lon, org, firstSeen, lastSeen, processName } ] }. Keep a history: flows older than a configurable TTL (default 10 minutes, --ttl-seconds) drop out, so the viewer can fade them. Home coordinates: optional --home lat,lon flag or GEV_HOME env; default null.

Also: --once mode (one sample then exit) for tests, and a watcher/test script that runs --once against a sample netstat text fixture and prints the JSON so it can be verified offline. Run it for real at least once and paste a few real records in the report (redact nothing except anything you judge sensitive; IPs of public servers are fine). Report: files written, how to run it, sample output, anything that did not work.

## Completion check

tools/packets/collect.mjs exists and runs --once on this PC producing valid JSON at the given --out path with at least one geolocated public flow; cache file prevents repeat lookups; README documents the schema and the commands.

## Handoff

Read AGENTS.md and docs/TASKS.md first. Work in a clean worktree from origin/main on feature/pkt-01-collector, keeping to the scope above. When it is done: test it, commit, push the branch and open a draft PR against main with the task ID in the title. Report the SHA, PR URL, the test command and actual results, remaining risks and the next owner. Do not merge or force-push.
