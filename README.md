Hi, I'm an independent iOS developer based in Chengdu, China. I design, build, and ship my own products end to end — algorithms, UI, motion, and release.

## Circa （朝暮） — my current product

**Circa is an iOS health app that tells you what your watch data actually means.**
Your watch knows how you slept. Circa tells you what it means.

<p>
  <img src="assets/1-home.png" width="32%" alt="Circa Today: recovery score and NightCheck">
  <img src="assets/2-sleep.png" width="32%" alt="Circa Sleep: sleep score and what moves your sleep">
  <img src="assets/5-dusk.png" width="32%" alt="Circa Dusk: wind-down and the cost of drinking">
</p>

- **Recovery score** — computed from a robust personal HRV baseline (log-HRV, median + MAD, confirmed drinking/ill nights excluded, overnight RMSSD first). No score without last night's sleep data; the score explains what it looked at, never a black-box formula.
- **NightCheck V4** — on-device night-anomaly detection. It reads the shape of your night (heart rate and recovery HRV in post-onset windows) and attributes likely causes — alcohol, late night, illness, evening workout — with per-cause signatures learned from your own confirmations.
- **Sleep score v2** — four dimensions (enough 50%, continuity 25%, regularity 25%, stage guard), validated against my own 40 nights of data and public datasets.
- **100% on-device.** No account, no server, no health data ever leaves the phone.

Status: live on TestFlight (paid developer account); v1.0 is being finalized for App Store submission — App Review materials, including a Health Information Sources page with 28 verified references, were completed on Dec 5, 2026.

Stack: Swift, SwiftUI, HealthKit, on-device inference only.

**▶ Watch the 58-second intro film — [DAWN · DUSK](assets/dawn-dusk.mp4)**

## Also in production: a self-built operations platform

Designed, built, and maintained solo over ~3 months; in daily production use.

- **Fact-ledger architecture** — an append-only ledger of atomic facts feeds live-computed metrics, with event-driven incremental recomputation of only the partitions that changed. No batch pipeline, no stale snapshots.
- **A grounded AI assistant** — the assistant may only cite numbers from the ledger ("number binding"); every figure in an answer is verified against the ledger before it is shown, and every profit figure can be traced down to the individual source lines it was summed from. The model explains from the board's own published parts instead of reverse-engineering rules from raw data.
- **AI governance, enforced in the database** — the AI maintainer may draft business definitions, but it structurally cannot approve them: approval is bound to the owner's identity and a fixed content hash, AI-actor calls to the approval service are rejected, and approved revisions are immutable — the database itself refuses UPDATE/DELETE on them, even via direct SQL. An automated consistency checker fingerprints the calculation code (sha256) and flags any drift between approved definitions, frozen configurations, and the formulas actually running; when a definition doesn't resolve, the assistant returns a gap instead of guessing.
- **Definition governance** — metrics are defined once in a configuration centre (the control plane), separate from the display layer; changing a definition republishes exactly the affected partitions.
- **Identity & relationship history** — vehicles, projects, and customers keep append-only, validity-dated identity mappings (historical plates, GPS/telematics IDs, repair-system IDs), so three years of records stay interpretable after every rename and reassignment — corrections are new records, never edits.
- **Measured performance work** — a maintained read-performance runbook with benchmarked before/after numbers: the finance list went from 38 database operations to 2, fleet-list P95 from 782 ms to 440 ms, with regression tests that assert actual SQL query counts, not just response bodies.
- **Engineering discipline** — 199+ pull requests merged; the test suite cut from hours to 278 seconds; a parallel duplicate profit calculation (5,774 lines) deleted after a line-by-line reconciliation of 107 partitions; self-built Linux deployment pipeline (release lock, health check, automatic rollback, 5 kept versions) and a Windows → Linux migration finished with 23 PRs merged on cutover day and zero open.

Stack: React 19 + TypeScript, FastAPI, PostgreSQL 18.

## What I'm interested in

Building AI-native products as a solo developer: personal health intelligence, grounded AI assistants, and agent tooling.
