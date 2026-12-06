Hi, I'm jjjj8, an independent iOS developer. I build my own products end to end — design, code, and release.

## Circa （朝暮）

Circa is the app I'm currently building. A watch can record how you slept; Circa works out what it means.

<p>
  <img src="assets/1-home.png" width="32%" alt="Circa Today: recovery score and NightCheck">
  <img src="assets/2-sleep.png" width="32%" alt="Circa Sleep: sleep score and what moves your sleep">
  <img src="assets/5-dusk.png" width="32%" alt="Circa Dusk: wind-down and the cost of drinking">
</p>

- **Recovery score** — compares last night's HRV and heart rate with your own baseline. Nights you confirm as drinking or illness are excluded from the baseline, so they don't distort it. No sleep data, no score. The score explains what it looked at, in plain words rather than a formula.
- **NightCheck V4** — detects unusual nights on-device from the pattern of heart rate and recovery HRV after sleep onset, and attributes a likely cause: alcohol, a late night, illness, or an evening workout. Its per-cause signatures are learned from your own confirmations.
- **Sleep score v2** — four dimensions: duration (50%), continuity (25%), regularity (25%), and a guard from sleep stages. It was tuned on 40 nights of my own data and checked against public datasets.
- **On-device only** — no account, no server; health data never leaves the phone.

Circa is on TestFlight, and version 1.0 is being finalized for App Store submission. The review materials are complete, including a Health Information Sources page with 28 references (added Dec 5, 2026).

Swift, SwiftUI, HealthKit; all inference runs on-device.

**Intro film (58 seconds): [DAWN · DUSK](assets/dawn-dusk.mp4)**

## Operations platform

I also designed and built a production operations platform, which I maintain on my own. It has been in daily use for months.

- **Fact-ledger architecture** — an append-only ledger of atomic facts; metrics are computed live from it, and a change triggers recomputation of only the affected partitions. No batch pipeline, no stale snapshots.
- **Grounded AI assistant** — the assistant can only cite numbers from the ledger. Every figure in an answer is verified against the ledger before it is shown, and each figure can be traced to the individual source lines it was summed from.
- **AI governance, enforced by the database** — the AI maintainer can draft business definitions but cannot approve them: approval is bound to the owner's identity and the hash of the approved content, AI-actor calls to the approval service are rejected, and approved revisions are immutable — the database refuses UPDATE and DELETE on them, including via direct SQL. A consistency checker fingerprints the calculation code (sha256) and reports drift between approved definitions, frozen configurations, and the running formulas. When a definition does not resolve, the assistant reports a gap instead of guessing.
- **Definition governance** — metric definitions live in a configuration centre, separate from the display layer; a definition change republishes exactly the affected partitions.
- **Identity and relationship history** — vehicles, projects, and customers keep append-only identity mappings with validity periods (historical plates, telematics and repair-system IDs). Older records remain interpretable after renames and reassignments; corrections are new entries, not edits.
- **Performance, measured** — a maintained runbook records before/after results: the finance list went from 38 database operations to 2; fleet-list P95 went from 782 ms to 440 ms. Regression tests assert actual SQL query counts, not only response content.
- **Delivery record** — 199+ pull requests merged; the test suite reduced from hours to 278 seconds; a duplicate profit calculation (5,774 lines) removed after a line-by-line reconciliation of 107 partitions; a self-built Linux deployment pipeline (release lock, health check, automatic rollback); a Windows-to-Linux migration completed with 23 pull requests merged on the cutover day and none left open.

React 19 + TypeScript, FastAPI, PostgreSQL 18.

## Interests

Personal health intelligence, AI assistants grounded in verified data, and tooling for solo developers.
