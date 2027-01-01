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

## Decision rules
1. Smallest useful ticket first; avoid building multiple epic phases simultaneously.
2. Work only on an approved issue; do not treat epics as instructions to implement everything.
3. Sivi records pre/post Spawn save version and recovery path before/after each ticket.
4. If a ticket fails acceptance, resolve regressions before new work.
5. All new ideas go into GitHub backlog or IDEAS.md; prioritize only when their phase is reached.
6. Complexity escalation (Codex/source sync/multiplayer) requires a concrete need and Haitam approval.

## Initial milestone plan
Use issue title prefixes `[E00]`, `[E01]` etc. until GitHub milestones are created. If available, assign issues to native GitHub milestones corresponding to phases. GitHub is planning-only; Spawn is playable-game source of truth.