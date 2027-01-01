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
| E06 / v0.6 | Greybox vertical slice playtest, balance and gameplay lock | Complete game fun, stable and revised short-run target tested |
| E07 / v0.7 | Art/animation/audio | Visual/audio polish without regression; rights checked |
| E08 / v0.8 | Comedy, environmental narrative, optional Easter eggs | Jokes improve game; tension still works |
| E09 / v0.9–1.0 | Regression, external playtesting, optimization, publish | Release checklist complete and user-approved |

## Current execution order — Build 223
## Build 223 — HANDOFF-015 accepted 2027-01-01
Haitam explicitly approved Build 223 and all six manual QA checks. Current accepted Spawn save **223 (e1a3812b3a5f)**; preserve full rollback 219 (1941efcb8253), A 220 (14c22c4f9291), B 221 (7ad45bf02b09), C 222 (a4aad9e447a2), D 223 final, all 014 stage saves, 211 (b75ed7fb8ed6), 206 (1e1fa5a74b2c), 205 (bbaf582676a3), 191 (f94439caf3a0), 186 (f39677695283). No restore/history rewrite or publishing. [#6](https://github.com/hhaitam95/swarm-it/issues/6) complete; [stage QA screenshots](https://www.spawn.co/cdn/value.f9d8443f809168da699dee12421f67f40d879c3cfc3dfa3faefc845a98f5383d.jpg).
- Local monotonic bank 0–5: desk replacement clue → SW first shelf card → NW card-locked hinged room, second barred bay prisoner gives chip → NE chip-locked hinged room, rack hold E 4s for team/override USB → SE guard counter hold E 2.5s → physical sliding exit threshold (z > 11.36) to Intake, alarm and office pursuit ends. E fresh press, 1.62m horizontal range, clear footprint/side/aim. Log 03 optional. No game geometry edits or new patrol. Card fixed deliberately; seeded variation deferred.
- Capture cancels incomplete hold but retains bank; seated reset and safe stream, fresh press required. New session/prototype whiteout/debug clears state; L/R preview cannot award win. Both restricted doors allow egress; boss guard prevents unauthorized opening. After crossing, returning on foot does not restart boss. Level 2 remains no enemy or real shutdown, existing whiteout resets to desk.
- Savi-reported controlled continuous fresh routes: 36.8s clean to z14; 63.5s with natural catch after card (seated ~31.3s), then legitimate finish; no teleports/state edits, optional log skipped. Staged seven catches across bank 0–4 with 18 checks, partial holds canceled, milestones retained. Staged locked door/gate, range/aim/occlusion, repeated input, 014 patrol, sight, typing, crouch/sprint, six bays passed. Focused physical Level 2 crossing with staged authorization and positioned interaction tests: both optional doors, three carts, gate down/up, prototype final reset passed; **not a continuous Level 2 regression**.
- Owner six checks passed; no owner blind timing reported. Savi did not certify OS focus/actual audio mix, touch/gamepad/multiplayer, every door corner/jam, sustained FPS or in-room boss path behind newly locked leaf. No seeded runs. Fast clean controlled route is a balance risk, not human clear time; defer office tuning and additional variation to 017, don't pad terminal holds. ChatGPT has not independently run Spawn.
- Next: HANDOFF-016 / #7 approved by Haitam on 2027-01-01. READY for explicit invocation in Spawn; 223 (e1a3812b3a5f) is accepted full rollback. No implementation reported.

## Build 219 — HANDOFF-014 accepted 2027-01-01
Haitam approved all five manual QA checks. Prior accepted Spawn save 219 (1941efcb8253); preserve 211 (b75ed7fb8ed6), 206 (1e1fa5a74b2c), 205 (bbaf582676a3), 191 (f94439caf3a0), 186 (f39677695283). Internal saves: 212 0434775609d8 notes only; A 213 f191708ea8ca; B 214 e29a6de0b812; C 215 ab97889878e3; D 216 1d0ab2130c0f, 217 68914d087ac8, 218 8fe9cfa221b1, 219 final. No restore. Streaming 24s, warning 2.6s, one patrol 2.55m/s, sight 8.3m/~99 degrees, confirmation ~0.85s with two samples, search 4.3s, idle grace 2.7s, chase 4.58m/s, capture <0.94m with clear reach, .83s return sequence and fresh safe stream. Savi reported 10 patrol cycles, staged LOS/cover tests, repeated captures and six successful evasions on 218; continuous 53.6s stealth and 75.4s connected route on 217. Tests span revisions, not exhaustive final-build regression. Owner passed five manual checks on 219; mobile, multiplayer, performance and exhaustive collision remain unverified. [Stage screenshots](https://www.spawn.co/cdn/value.bc84c88ed149ebe23c1d8c3c711da22d6931f7e97ce3ece6f56d6cb7eb94b871.jpg). No objectives or Level 2 pursuit. HANDOFF-015 (#6) subsequently implemented and accepted on 223; see current status. 219 remains preserved.


## Build 211 — accepted 2027-01-01
Haitam approved HANDOFF-013 and all five manual QA checks. Preserve Spawn saves 211 (b75ed7fb8ed6), 206 (1e1fa5a74b2c), 205 (bbaf582676a3), 191 (f94439caf3a0), 186 (f39677695283). 206 added E sit/stand and T typing with local AWAY/SEATED_IDLE/WORKING states. 207 added five animated coworkers and streamer scenery; 209–210 added monitoring and repair rooms with two sliders; 211 added symmetric six tanks. Owner checked focus recovery, characters, rooms, tanks and finale reset. Savi reported four workstation transitions and six staged room movement checks on 211; no fresh full regression or timing. Historical 206 synthetic mouse failure and untested focus loss remain recorded; owner manual QA passed on 211. No patrol, detection or chase. Performance and mobile untested. No restore or publishing. At 211, HANDOFF-014 was ready for invocation; completed on 219.


**Map prototype milestone complete for progression:** Level 1 and Level 2 connected, owner accepted initial maps as working prototypes. Preserve 205 (bbaf582676a3), isolated 191 (f94439caf3a0), office 186 (f39677695283). #7/#14 remain open; full regression and actual gameplay not signed off. No further map dressing unless scoped gameplay need.

1. **COMPLETE — HANDOFF-013 / E03-A (#4), Build 211.**

## Accelerated weekend roadmap — approved 2027-01-01
Target: a short complete playable release candidate by Sunday 3 January 2027 (Budapest time), not a guaranteed deadline. Larger self-contained packages replace the former micro-handoffs. Savi implements internal stages/checkpoints within one approved package, reports once and stops for owner QA. Future packages are planned, not implementation authorization; Haitam explicitly invokes each in order.

| Target | Package | Deliverable / gate | Status |
|---|---|---|---|
| Fri Jan 1 | **014 / E03-B–E03-E [#5](https://github.com/hhaitam95/swarm-it/issues/5)** | Complete Level 1 streamer/inspection/patrol, perception, hiding, pursuit/capture/recovery. Internal A–D checkpoints. | ACCEPTED — Build 219 |
| Fri Jan 1 | 015 / E04 [#6](https://github.com/hhaitam95/swarm-it/issues/6) | Full office objective chain: archive card → required prison chip → server team USB → security/physical exit, clear feedback, banked capture progress, limited validated variation. | ACCEPTED — Build 223; deterministic, variation deferred |
| Sat Jan 2 | 016 / E05 [#7](https://github.com/hhaitam95/swarm-it/issues/7) | Actual Level 2 quadrupedal chase, stamina/obstacles, master USB shutdown and ending, retry/recovery; complete two-level playable run. | READY — owner approved; awaiting explicit Spawn invocation |
| Sat Jan 2 | 017 / E06–E08 | Pacing, essential readable character/lighting/audio/UI, narrative/comedy; no excessive art scope; rights review. | Planned |
| Sun Jan 3 | 018 / E09 | End-to-end QA, external fresh-player feedback if possible, performance/bug fixes, release candidate. | Planned |

Prioritize fun and functional completeness over decoration; drop optional polish before correctness. Target ~6–8 min first successful run, ~10 min upper planning target including ~60–120s chase; measure real first-time and repeat runs. Earlier 10–15 minute target is historical, not a required timer. No publishing without explicit owner approval and rights/platform checklist. Keep prototype maps; only scoped measured gameplay corrections. Record known-good checkpoints per stage and preserve 223/220–222/219/211/206/205/191/186. If a core gate fails, fix before progressing or adjust the weekend target.

## Decision rules
1. One approved gameplay package at a time; internal stages and tested checkpoints replace micro-approval turns. Do not mix future packages.
2. Work only on an approved issue; do not treat epics as instructions to implement everything.
3. Savi records pre/post Spawn save version and recovery path before/after each ticket.
4. If a ticket fails acceptance, resolve regressions before new work.
5. All new ideas go into GitHub backlog or IDEAS.md; prioritize only when their phase is reached.
6. Complexity escalation (Codex/source sync/multiplayer) requires a concrete need and Haitam approval.

## Initial milestone plan
Use issue title prefixes `[E00]`, `[E01]` etc. until GitHub milestones are created. If available, assign issues to native GitHub milestones corresponding to phases. GitHub is planning-only; Spawn is playable-game source of truth.