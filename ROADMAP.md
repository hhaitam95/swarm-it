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

## Current execution order — Build 186 (owner-directed map-first revision)
1. Office map, doors, archive floor correction and primitive furnishing studies already implemented (Build 186 candidate; #14 remains open).
2. **HANDOFF-012 / E05-A — isolated Level 2 chase route sandbox (#7)**: geometry only, after focused office regression. Owner plays both map prototypes before gameplay work.
3. Player workstation, sitting and pretending to work.
4. AI workers and prisoners.
5. Boss character and streaming behaviour.
6. Patrol, detection, hiding and capture (Level 1).
7. Main objectives and office escape progression.
8. E05-B: connect the maps, implement scuttle chase, quick obstacles, master server USB and ending in separately approved passes.
9. Balance, polish, external playtesting and release.
The E05-A map-only exception is now earlier in execution order; E05-B mechanics remain blocked on Level 1 gameplay gates. Later steps require separate approval. Aim around ten minutes for first successful complete run, not a timer. Level 2 chase 60–120 seconds is provisional, not a required walking time.

## Decision rules
1. Smallest useful ticket first; avoid building multiple epic phases simultaneously.
2. Work only on an approved issue; do not treat epics as instructions to implement everything.
3. Savi records pre/post Spawn save version and recovery path before/after each ticket.
4. If a ticket fails acceptance, resolve regressions before new work.
5. All new ideas go into GitHub backlog or IDEAS.md; prioritize only when their phase is reached.
6. Complexity escalation (Codex/source sync/multiplayer) requires a concrete need and Haitam approval.

## Initial milestone plan
Use issue title prefixes `[E00]`, `[E01]` etc. until GitHub milestones are created. If available, assign issues to native GitHub milestones corresponding to phases. GitHub is planning-only; Spawn is playable-game source of truth.