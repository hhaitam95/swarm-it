# Project Status
**Updated:** 2027-01-01  
**Planning stage:** E02-B — HANDOFF-009 dimensions accepted; HANDOFF-010 queued, pending interior design review.
**Playable-game stage:** Build 146 (ad252b77b0d1), reconciled approved dimensional baseline per Savi; furnished interiors not approved.
**Baseline:** Experimental gameplay Build 132 (`7293871e777f`), retained. **Accepted new sandbox:** Save 139 (`a8df21d7da5a`), four-wall shell in standalone space 12. Previous accepted Save 138 (`2f3fc089ef57`) is shell rollback. Pre-ticket rollback 136 (`0ee7bec8573a`); Save 137 failed live isolation.  
**Current ticket:** #14 — HANDOFF-009 complete; preserve Build 146 and comparisons.
**Next gate:** Review function-driven room interiors, then explicitly activate HANDOFF-010. No automatic progression.

## E00 assessment (Savi's reported evidence, not independently playtested by ChatGPT)
- Desktop controller smoke checks passed: WASD, mouse look, Shift sprint and recovery, C/Ctrl crouch, hold E interaction, Q USB drop/recovery, desk collision, pursuit/capture, P pause, confirmed restart.
- B switches between lit office and whitebox **but keeps active gameplay and timer**; H hides HUD. Keep current approximately 20 × 20 m office as a comparison, not final layout.
- Existing normal shift is shared 1–4 player, five-minute purge timer, typing then USB backups West/East/South, uplink and exit. Capture drops USB but retains completed copies. Preserve as experiment; reusable interaction/progress/door systems. The approved direction remains single-player with access card → USB → security terminal.
- Existing boss has inspections, distractions, hunting, scuttle and grab/return; keep as reference for later fairness testing. Guided Escape has Memory/Voice/Body tasks and town chase, not the proposed server-room finale.
- Spawn supports JavaScript states, separate player input/stamina, obstacle maps, HUD, touch/gamepad bindings, animated models/screens, recorded audio, builder tests, captures and diagnostics. Seeded objectives and dedicated visibility/suspicion debug overlay not found.
- Versioned undo/restore creates a new history entry; check intervening edits. Restoring a build need not restore live player state. Destructive restore untested; project unpublished.
- No game changes, assets, publishing or source sync in E00. Preserve experimental assets for later review; no visual design approved.

## E01 implementation (HANDOFF-002; Savi's reported evidence)
- Approval of E00 and #2 only was reported by Savi. Starting save 133; resulting save 136. No changes to office, boss, objectives, inventory, timer, other modes or movement tuning; no publishing.
- Builder-only Controller Bay available in active paused normal shift: P → CONTROLLER BAY beside DESK + CHASE. P returns to paused office, R resets local bay. Wall/corner/passage and teal hold-E plate; test-only values 1.15 m passage, 1.85 m horizontal reach and 1 s hold, with a clear path; no precise crosshair required. These are not final game balance settings.
- Savi reports 27 passing checks across two isolated desktop sessions (17 + 10), covering isolation/preservation, responsive movement, stamina, crouch/collision, out-of-range or occluded interaction, cancellation/latching, reset and return/resume. Stress-test fixtures of two backups and 6 s hunt were staged, not a full playthrough.
- Not yet tested: Haitam's manual QA, touch/gamepad, simultaneous builders, externally resumed shared pause and full game regression. If shared pause is resumed elsewhere, Savi reports access ends. Current B whitebox remains non-isolated.
- Rollback: inspect intervening edits and revert only #2 or restore save 133 if safe; build rollback does not restore live player session. No rollback performed.

## E01-R implementation (HANDOFF-003; Savi's reported evidence)
- Starting/rollback save 136 (0ee7bec8573a), initial save 137 (02affdfacaf4), superseded after live isolation failure, old Build 132 preserved. New direct-entry separate scene within same project, old declarations inactive. No publishing or other ticket changes.
- Neutral 18 m square floor, local first-person camera, WASD/mouse look, fixed 1.60 m eye height, edge containment at 8.75 m; no old game UI, furniture, walls, boss, shift or sound. These dimensions are provisional, not approved office scale.
- Savi reports 10 checks passed in two desktop sessions: direct entry, all WASD keys, mouse yaw/pitch, edge containment, identical fresh session spawn, no legacy P/E/B modes. Screenshot provided by Savi: [direct entry](https://www.spawn.co/cdn/value.3537e9ada9770c01ca17b3e03b6ced3ed3231783dfd3399a1ba4f0dcd2798eab.jpg). Haitam also supplied the screenshot in chat, showing a blank floor/view with Spawn rail.
- Revised report: Save 137 FAILED on Haitam's live page; old whitebox office in space 7 overlapped new floor. Savi corrected Save 138 (2f3fc089ef57) using isolated space 12 and view following the floor's space. Savi reports live office disappeared and fresh entry, reported viewpoint, walking and B-key checks passed; no movement tuning. Earlier full movement/edge tests were on 137. [Corrected screenshot](https://www.spawn.co/cdn/value.3537e9ada9770c01ca17b3e03b6ced3ed3231783dfd3399a1ba4f0dcd2798eab.jpg). Haitam approved moving forward. No destructive restore tested; inspect intervening changes and use 136 (not 137) for pre-ticket rollback. Desktop only; no independent ChatGPT playtest.

## Implementation evidence — HANDOFF-004 (Savi report, 2027-01-01)
- **Accepted by Haitam ('Works well', 2027-01-01).** Start and rollback Save 138 (2f3fc089ef57); result Save 139 (a8df21d7da5a).
- Four plain walls, 3 m high and 0.2 m thick, open above. Inner faces at ±9 m on unchanged 18 × 18 m floor. Existing 0.25 m inset stops movement at ±8.75 m without controller tuning. Old experiments inactive and preserved, no other features or publishing.
- Savi reports 19 desktop checks passed (15 fresh isolated session, 4 live room): entry/spawn/eye height, geometry, look/WASD, all walls/corners (staged approaches), wall sliding and no escape. B/P/E did not revive legacy modes in either fresh session or live room as separate player. Existing creator page camera/floor/walls together in space 12.
- Limitation: Savi did not provide inputs to or reload Haitam's own tab; owner verifies live view, collision and reload. ChatGPT has not independently playtested. Dimensions remain provisional.
- [Actual entry screenshot](https://www.spawn.co/cdn/value.bde88e7f4a56f9d01e54e7942e4ec3ea4b020e724c7c94d4db2663d263f97155.jpg). Review intervening edits before reverting to 138; never restore failed 137. No rollback performed. No #3 work.

## Implementation evidence — HANDOFF-005 (Savi report, 2027-01-01)
**Implemented, provisional; awaiting owner QA.** Start/rollback 139 (a8df21d7da5a); result 140 (89ad6389218b). Same shell, space 12, spawn (0,2), 1.60 m eye height and walk speed. Coordinates in metres relative to center, north = −Z; dimensions width × depth × height.
- Player (0,6.5), boss (0,−6.5): solid boxes 2.4 × 1 × 0.9. No characters.
- Pods A/B at (±3.6,−2.35), C/D at (±3.6,2.35), west first in each pair: solid 3.2 × 2.6 × 1.5. Rows moved 0.25 m outward from proposal to improve cross clearance.
- Walkable markers: storage (−6.1,−6.6), security (6.1,−6.6), each 2.6 × 2 m; exit (8.55,−5.35), 0.9 × 1.8 m. All 4 mm high; no door or interactions.
- Clear route width / usable player-center width after 0.25 m clearance per side: central 4.00 / 3.50 m; sides 3.80 / 3.30 m; cross 2.10 / 1.60 m. Axis-aligned collision, independent sliding and square corner clearance.
- Savi reports 20 fresh desktop and 4 live room checks passed: direct entry, mouse look, counts, center and both sides south to north, cross aisle west to east, all six solids block approach, diagonal corner slide, three markers traversable, B/P/E no legacy modes. Live inputs were Savi's separate player; open creator page had all pieces in space 12. Not every corner angle tested, no stealth/scale validation. No new gameplay, art, UI, lighting or publishing; old experiments preserved.
- [First-person screenshot](https://www.spawn.co/cdn/value.ed3906665aa1ef9d92e6fc941e20446ccb951c91425c74829aa9247fbc1f0e49.jpg) · [North-up overhead screenshot (test camera only)](https://www.spawn.co/cdn/value.029c06ebf1677db2019b01530305a456114a9f2bd2748fd52d303154b8a0ab86.jpg).
- Owner QA: turn back toward player block from spawn, face boss block, walk center and both side routes, cross between pods and reload. Judge scale/width before detailing. ChatGPT has not independently playtested or verified screenshots. If necessary inspect intervening changes before reverting 140 to 139; no rollback performed. #3 not started.

## Owner design feedback (2027-01-01)
Haitam rejected Concept A's isolated player desk and solid cubicle masses in favor of the earlier office proposal shown in his screenshots. Player belongs in an ordinary cubicle; other cubicles are usable future hiding spaces. Boss has a separate station, with narrative/objective rooms near him and security/escape areas away from him. [VR-005](docs/VISUAL_REFERENCES.md#vr-005--concept-b-worker-cubicle-office-restored-original-direction) supersedes Concept A. #14 remains open for layout correction, with Save 140 as pre-revision checkpoint and 139 accepted shell. No new gameplay authorized.

## Known issues and open risks
- Fresh-start clarity: in one saved-state copy, Start Shift resumed round 12 at ~2:39; confirmed New Shift reset round 13 to 5:00 and removed USB. Not established for every fresh player. Track when working on shift reset; do not broaden controller bay ticket.
- Fairness: inspection can trigger pursuit on desk-radius departure and some sprint alerts bypass sight checks, per inspection. Test cues and line-of-sight in E03; wall-grab not established.
- Pacing: earlier experimental solo clears ~1:24, ~1:25 and guided ~1:39 do not establish final-game duration. Discuss whether approximately 10-minute maximum or 10–15-minute target before E06 balance; no target changed yet.
- Untested: full Build 132 clear, all walls/routes, touch/gamepad feel, persistence, sustained performance, novice clarity; reported resolution drop unexplained. Seed validity and server ending not implemented/testable.

## Collaboration capabilities (Savi's reported tests)
- Savi reads public GitHub on demand; no writes, private access, source sync or webhooks. Use commit-pinned links if cached.
- Haitam manually invokes Savi per approved ticket. No timer/loop prompting.
- ChatGPT maintains planning on GitHub based on relayed reports. Spawn remains the playable-game source of truth.

## Current handoff
HANDOFF-009 completed; no active implementation. HANDOFF-010 queued only, Build 146 baseline.

## New direction — clean restart
Preserve experimental saves and assets for reference, but do not build further on the old office/shift/chase or controller bay. New project/scene must launch directly into a blank white floor with basic first-person movement only. If safe separation is unsupported, report options without destructive changes. Add walls and layout one approved small step at a time; original GDD remains design intent, not an instruction to implement all mechanics.

## Next steps
1. HANDOFF-009 complete; approved mixed layout verified by Savi on Build 146.
2. Review interior layouts and activate HANDOFF-010 only after explicit approval.
3. Queued HANDOFF-010: primitive room furnishings ([Issue #14](https://github.com/hhaitam95/swarm-it/issues/14#queued--handoff-010-primitive-room-furnishings-and-first-person-feel), [VR-009](docs/VISUAL_REFERENCES.md#vr-009--narrative-room-interiors-and-door-baseline)). Activate only after #009 acceptance and explicit owner authorization; start/rollback Build 146 (verify at activation). Owner judges room identity, hiding geometry, scale, and retreat in first person.
4. Proposed HANDOFF-011: doors and booth glass, separate from furniture, pending owner acceptance and authorization.

## HANDOFF-006 evidence
Savi reports Build 141 (65769365e989), start 140, six accessible cubicles and four rooms; 18 m shell retained. Main usable aisle 3.90 m, side 2.70 m, cross 1.50 m, secondary openings 1.30 m. Desktop circulation and isolation passed per report; owner completed checklist and requested booth correction. Stealth untested; defer cubicle rotation. [Overhead](https://www.spawn.co/cdn/value.f20917f7821a87c5fb8bccfe80021506321f0f5cd40cae733ccaaa96485381c3.jpg). No independent ChatGPT playtest.

## HANDOFF-007 evidence — Savi's Build 142 report (2027-01-01)
- Start/rollback 141 (65769365e989), result 142 (baf8923e680e), isolated space 12. Replaced only three counter pieces with 14 primitive pieces; 50 masses in creator page. No gameplay or publishing. Overall layout not finally accepted.
- Existing bay 6 × 2.4 m, x ±3, z −9 to −6.60. Frontage x −3 to +1.20, thickness 0.12 m, height 2.35 m; window 3.06 × 1.31 m with 0.66 m sill and 1.97 m header underside. East entrance 1.80 m clear / 1.30 m usable. Behind seat 1.16 m clear / 0.66 m usable. Main/side/between-row usable widths 3.90/2.70/1.50 m, end paths 1.30 m. Desk (−0.51,−8.74) 2.86 × 0.52 × 0.76 m, seat (−0.51,−8.15), screens south-facing.
- Savi reports 31/31 isolated and 4/4 live desktop checks passed: fresh spawn, screen/seat views, booth entry/retreat, static collisions, room/cubicle circulation, legacy B/P/E isolation. Live inputs were separate test player. No verification of mobile, dynamic chair, actual text legibility, AI/stealth or fairness; no rolling-chair bug reproduced. ChatGPT has not independently playtested.
- Owner liked direction and asked for more room depth, not final approval. Approved 1.5 m local extension comparison only in HANDOFF-008. Defer mirrored-route variant until basic patrol/stealth tests; test future chair stand-up from worst player location before pursuit tuning.
- [QA report](https://www.spawn.co/cdn/value.9805e07844d171bb82588a99f31af192aa2d47bd6fc3c4ff3bd1a1ea62047dbf.txt) · [Aisle](https://www.spawn.co/cdn/value.d233531175e1ff86dd1c6d34e5836606f61ff3789fce12429b0f44a93f95b313.jpg) · [Window](https://www.spawn.co/cdn/value.c3f9f08286914cb9d5c3e73b3363a5eb6d7f19dda89cef5ae286ab8703afefab.jpg) · [Behind seat](https://www.spawn.co/cdn/value.733c93fd91d4242663998b4e2a54383d0cab73c465fd763c6172107274e9cbe5.jpg) · [Overhead](https://www.spawn.co/cdn/value.74b87c89b3b2c9596df48abb5c87c76ae935c83ada61a6d540e313f53c0327f0.jpg). Links supplied by Savi; not independently verified.

## ACTIVE REVISION — HANDOFF-009: four corner rooms and concealment geometry comparison
Owner approved moving forward 2027-01-01. Baseline/rollback Build 143 (0fee45172c53), Spawn 7 space 12, reported unchanged during Savi design discussion. Preserve 143 and 142. Full HANDOFF-008 QA report not yet received; verify baseline before editing. Booth 6 × 3.9 m per Savi, preserve unchanged.
- SW archive (future access card), NE office server room (future USB backup), NW AI prison (optional story, no required key), SE combined security/exit. Future objective route archive → servers → security/exit; finale later. Approximate ten-minute upper target for first successful run including finale, not a timer.
- A: current inside widths 5.88 m, south depths 1.88 m, north 2.28 m. Add one distinct primitive cover arrangement per room: archive filing shelf, server rack, prison divider, security station with standing-height solid cover. B: same props and relative placement, extend each room outward 1.50 m (south 3.38 m, north 3.78 m). Keep A and B as separately recoverable comparisons. No permanent selection until owner QA. Keep all openings 1.80 m clear, 1.30 m usable. Preserve six cubicles, booth, center/side/cross aisles, spawn, controller and lighting. No global rectangular bounds expansion; match local floor/walls/collision union, solid booth separation, no gaps or exterior routes. Stop if unsafe.
- Verify entrances both directions, floor seams, return corners, booth separation, aisle sightline, spawn, collisions and fresh/live B/P/E isolation. Check geometric standing-eye concealment from aisle and threshold, peek/retreat and both ends where loop intended. Report actual clearances, matched overhead and eye-level screenshots, start/A/B/rollback versions and limitations. No claim of enemy detection or actual hiding.
- Owner QA: unbriefed room recognition and hiding choices before explaining intended route (owner already knows assignments, so not truly blind); time same walking route A/B with and without optional prison, separate voluntary stops and awkward turns. Do not extrapolate full run duration. Choose smallest workable footprint per room after review. Stop for owner decision.
- No doors, glass, AI, crouch, tasks, interactions, inventory, prompts, audio, final art, publishing or #3. No new gameplay. 
Evidence: Savi's design discussion reports Build 143 and booth dimensions, not a new playtest or complete HANDOFF-008 QA. [Aisle](https://www.spawn.co/cdn/value.64a07445a103e6e76d484ae7e3d8eecf448cba1ba81939d948727576d2a6b69e.jpeg) · [142/143 overhead](https://www.spawn.co/cdn/value.fad430dc2712219af4a7039cf7b19027db8a2dd7b5bfc0127c67943586ad13a8.jpg). Not independently verified.

## HANDOFF-009 final — accepted dimensions (Savi report, 2027-01-01)
Haitam approved the mixed dimensions ("approve that mix"). Build **146 (ad252b77b0d1)**, Spawn 7 space 12, is the accepted dimensional baseline only; furnishing/layout feel and stealth are not approved. Immediate start/rollback 145 (fd1b5e7e2b09), all extended; compact 144 (88594bee2b29) and pre-comparison 143 (0fee45172c53) preserved. Undo only 146 from a safe start after checking intervening edits if needed. No restore performed. Full HANDOFF-008 standalone QA not separately received. No publishing.
| Room | Inside W × D (m) | Rear physical gap / usable player-centre travel (m) | Usable inner / outer end routes (m) |
|---|---|---|---|
| NW prison (A) | 5.88 × 2.28 | 1.02 / 0.52 | 1.07 / 1.13 |
| NE servers (B) | 5.88 × 3.78 | 1.59 / 1.09 | 1.22 / 1.94 |
| SW archive (B) | 5.88 × 3.38 | 1.45 / 0.95 | 0.98 / 1.70 |
| SE security/exit (B) | 5.88 × 3.38 | 1.43 / 0.93 | 1.11 / 0.89 |
Entry 1.80 m physical / 1.30 m usable; booth 6 × 3.90 m. Only NW wing shortened from 145, rear wall z=-9; divider and bars moved 0.75 m toward doorway; preserve booth return, other geometry and controller.
- Savi reports desktop PASS: isolated/fresh and separate live player, B/P/E isolation; 137 masses and 5 floor sections live, owner device showed save; continuous routes around both ends of all assemblies; collision/jambs/corners/floor seams, booth returns and seat, six cubicles and aisle circulation. NW/NE/south bounds stops at −8.75/−10.25/+10.25 m respectively. Both booth screens visible.
- Continuous walking route archive→servers→security and out 31.40 s (33 movement legs); with NW detour and different return aisle 42.97 s (41 legs). One run each; no stops/retries; not a human run-length prediction. Standing-eye samples at 1.60 m screened central rear positions, no opening in 27 sampled threshold positions per room; lateral peek and retreat possible. Partial views remain. Some checks staged; actual AI detection, crouch, chase, blind recognition and mobile untested. ChatGPT has not independently tested.
- [Original A/B evidence](https://www.spawn.co/cdn/value.7ab12cdb0003f5812c04f974568b429c441ea632163a4f384324e9b44ac9414d.txt) · [NW](https://www.spawn.co/cdn/value.dc092b5cf9ddae817028ca7781247ea758293617bdece74ed43f2281f7285d7b.jpeg) · [Peek](https://www.spawn.co/cdn/value.edf1a5c9333c09a283aff00b15143109cd0be8415cd9c2a4069b72b66d90fa3e.jpeg) · [Aisle](https://www.spawn.co/cdn/value.2e082c13d195a131de942da858189fb593dd2d7502725a01e9b4ed9722a3518e.jpeg) · [Plan](https://www.spawn.co/cdn/value.ab9d472bf7e4fee2b215b4440b033791ee76d0ad568f5fb6f65281e29c912681.jpeg) (Savi-supplied, not independently verified).
- Owner concern: rooms may feel tight; discuss function-driven layouts before furnishing. Protect NW rear strip and both ends; SE outer end 0.89 m, avoid more obstacles. HANDOFF-010 queued, not activated or implemented; no new dimension change authorized.
