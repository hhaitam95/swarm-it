# Roadmap and milestone gates
All milestones are **planned internal labels**, not evidence that corresponding Spawn builds exist. Each phase is gated by **Haitam's hands-on approval**. Track specific work in GitHub Issues.

| Phase | Deliverable | Gate for acceptance |
|---|---|---|
| E00 / v0.0 | Inspect existing Spawn prototype; establish limitations, versioning and first ticket | Baseline documented; no unwanted game changes |
| E01 / v0.1 | Player/controller & primitive sandbox | Walk/look/sprint/crouch/interact and collisions tested |
| E02 / v0.2 | Office blockout, routes, cover, boss station, objectives | Compact office navigable; sightlines and distances reviewed |
| E03 / v0.3 | Workstation + boss patrol/vision + hide/capture loop | Loop playable, fair and promising **without artwork** |
| E04 / v0.4 | Office item chain, security, exit, limited randomization | Repeatable, completable Level 1; randomized scenarios valid |
| E05 / v0.5 | Server greybox, chase, obstacles and ending | Complete two-level run |
| E06 / v0.6 | Greybox vertical slice playtest, balance and gameplay lock | Complete game fun, stable and 10–15m target tested |
| E07 / v0.7 | Art/animation/audio | Visual/audio polish without regression; rights checked |
| E08 / v0.8 | Comedy, environmental narrative, optional Easter eggs | Jokes improve game; tension still works |
| E09 / v0.9–1.0 | Regression, external playtesting, optimization, publish | Release checklist complete and user-approved |

## Current execution order — Build 211
## Build 211 — accepted 2027-01-01
Haitam approved HANDOFF-013 and all five manual QA checks. Preserve Spawn saves 211 (b75ed7fb8ed6), 206 (1e1fa5a74b2c), 205 (bbaf582676a3), 191 (f94439caf3a0), 186 (f39677695283). 206 added E sit/stand and T typing with local AWAY/SEATED_IDLE/WORKING states. 207 added five animated coworkers and streamer scenery; 209–210 added monitoring and repair rooms with two sliders; 211 added symmetric six tanks. Owner checked focus recovery, characters, rooms, tanks and finale reset. Savi reported four workstation transitions and six staged room movement checks on 211; no fresh full regression or timing. Historical 206 synthetic mouse failure and untested focus loss remain recorded; owner manual QA passed on 211. No patrol, detection or chase. Performance and mobile untested. No restore or publishing. HANDOFF-014 discussion only.


**Map prototype milestone complete for progression:** Level 1 and Level 2 connected, owner accepted initial maps as working prototypes. Preserve 205 (bbaf582676a3), isolated 191 (f94439caf3a0), office 186 (f39677695283). #7/#14 remain open; full regression and actual gameplay not signed off. No further map dressing unless scoped gameplay need.

1. **COMPLETE — HANDOFF-013 / E03-A (#4), Build 211.**
2. Proposed 014: reuse existing streamer; seated streaming behavior and distraction cues. Discussion only.
3. Proposed 015: inspections and patrol.
4. Proposed 016: detection, suspicion and hiding.
5. Proposed 017: pursuit, capture and forced return.
6. Proposed 018: AI coworkers and prisoners (existing lab workers are scenery).
7. Proposed 019: Level 1 objective chain and escape progression.
8. Proposed 020: Level 2 scuttle pursuit; 021: obstacle balance, actual USB shutdown and ending.
9. Proposed 022: complete gameplay testing/balance; then polish, external playtesting and release.
Only 013 is prepared for invocation. Numbers and grouping thereafter are provisional, each requires separate approval. E05-A completed ahead of Level 1 core; existing connection, carts, gate and cinematic are prototype experiments, not actual progression. Aim around ten minutes for first successful complete run, chase 60–120 s provisional.


## Decision rules
1. Smallest useful ticket first; avoid building multiple epic phases simultaneously.
2. Work only on an approved issue; do not treat epics as instructions to implement everything.
3. Savi records pre/post Spawn save version and recovery path before/after each ticket.
4. If a ticket fails acceptance, resolve regressions before new work.
5. All new ideas go into GitHub backlog or IDEAS.md; prioritize only when their phase is reached.
6. Complexity escalation (Codex/source sync/multiplayer) requires a concrete need and Haitam approval.

## Initial milestone plan
Use issue title prefixes `[E00]`, `[E01]` etc. until GitHub milestones are created. If available, assign issues to native GitHub milestones corresponding to phases. GitHub is planning-only; Spawn is playable-game source of truth.