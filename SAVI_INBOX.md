# SAVI INBOX — Current handoff
This is the single on-demand communication point from ChatGPT to Savi. **Haitam must manually invoke Savi and explicitly approve implementation.** This file alone does not grant authorization. GitHub is planning-only; Spawn is the source of truth for gameplay.

## Current message — HANDOFF-009
**Status:** READY — owner scope approved; explicit activation required.
**Issue:** [#14](https://github.com/hhaitam95/swarm-it/issues/14)
Read active revision, PROJECT_STATUS.md and VR-008. ## ACTIVE REVISION — HANDOFF-009: four corner rooms and concealment geometry comparison
Owner approved moving forward 2027-01-01. Baseline/rollback Build 143 (0fee45172c53), Spawn 7 space 12, reported unchanged during Savi design discussion. Preserve 143 and 142. Full HANDOFF-008 QA report not yet received; verify baseline before editing. Booth 6 × 3.9 m per Savi, preserve unchanged.
- SW archive (future access card), NE office server room (future USB backup), NW AI prison (optional story, no required key), SE combined security/exit. Future objective route archive → servers → security/exit; finale later. Approximate ten-minute upper target for first successful run including finale, not a timer.
- A: current inside widths 5.88 m, south depths 1.88 m, north 2.28 m. Add one distinct primitive cover arrangement per room: archive filing shelf, server rack, prison divider, security station with standing-height solid cover. B: same props and relative placement, extend each room outward 1.50 m (south 3.38 m, north 3.78 m). Keep A and B as separately recoverable comparisons. No permanent selection until owner QA. Keep all openings 1.80 m clear, 1.30 m usable. Preserve six cubicles, booth, center/side/cross aisles, spawn, controller and lighting. No global rectangular bounds expansion; match local floor/walls/collision union, solid booth separation, no gaps or exterior routes. Stop if unsafe.
- Verify entrances both directions, floor seams, return corners, booth separation, aisle sightline, spawn, collisions and fresh/live B/P/E isolation. Check geometric standing-eye concealment from aisle and threshold, peek/retreat and both ends where loop intended. Report actual clearances, matched overhead and eye-level screenshots, start/A/B/rollback versions and limitations. No claim of enemy detection or actual hiding.
- Owner QA: unbriefed room recognition and hiding choices before explaining intended route (owner already knows assignments, so not truly blind); time same walking route A/B with and without optional prison, separate voluntary stops and awkward turns. Do not extrapolate full run duration. Choose smallest workable footprint per room after review. Stop for owner decision.
- No doors, glass, AI, crouch, tasks, interactions, inventory, prompts, audio, final art, publishing or #3. No new gameplay. 
Evidence: Savi's design discussion reports Build 143 and booth dimensions, not a new playtest or complete HANDOFF-008 QA. [Aisle](https://www.spawn.co/cdn/value.64a07445a103e6e76d484ae7e3d8eecf448cba1ba81939d948727576d2a6b69e.jpeg) · [142/143 overhead](https://www.spawn.co/cdn/value.fad430dc2712219af4a7039cf7b19027db8a2dd7b5bfc0127c67943586ad13a8.jpg). Not independently verified.

## Next handoff — HANDOFF-010 (queued, not active)
**Status:** PREPARED only — do not implement until HANDOFF-009 is completed and Haitam approves the chosen room dimensions, ChatGPT activates this handoff, and Haitam explicitly invokes it in Spawn. No automatic progression.
- [Issue #14 — queued furnishing specification](https://github.com/hhaitam95/swarm-it/issues/14#queued--handoff-010-primitive-room-furnishings-and-first-person-feel)
- [Narrative room baseline](GAME_DESIGN.md#current-narrative-to-room-baseline-2027-01-01-provisional) · [VR-009](docs/VISUAL_REFERENCES.md#vr-009--narrative-room-interiors-and-door-baseline)
- Goal: primitive furnishings for archive, office servers, AI prison, security/exit, and minimal gear in existing booth; preserve accepted dimensions, cubicles, openings, main routes, controls and isolation. Reuse comparison cover. No doors/glass or gameplay. Start/rollback save TBD after dimensions acceptance. Walk, test cover and collision, report actual screenshots, then stop for owner QA.
- HANDOFF-011 (doors/glass) remains a future proposal, not authorized.

## Handoff rules
- Read this file on explicit request; no continuous polling, loops, timers or webhooks.
- Always confirm the handoff ID, issue number and current Spawn version. Branch views may be cached; if stale or conflicting, request a commit-pinned link or clarification.
- If the same handoff is already implemented, stop and report rather than repeat it. Do not execute superseded or unapproved instructions.
- Only ChatGPT/Haitam maintain this repository. Savi returns a single report file to Haitam, who uploads it to ChatGPT. ChatGPT records reviewed findings and prepares the next handoff; old revisions remain in Git history.
- No credentials, private information, unauthorized assets or raw downloaded recordings in the public repo.

