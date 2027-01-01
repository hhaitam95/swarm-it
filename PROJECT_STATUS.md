# Project Status
**Updated:** 2027-01-01  
**Planning stage:** E01-R — standalone empty sandbox implemented; owner manual QA pending. E00 audit remains historical.  
**Playable-game stage:** New standalone white sandbox in the same Spawn 7 project; old experiments inactive and preserved per Savi.  
**Baseline:** Experimental gameplay Build 132 (`7293871e777f`); pre-ticket rollback save 133 (`f6ee4ea77196`), architecture summary only. **Latest reported build:** Save 137 (`02affdfacaf4`), direct-entry standalone white sandbox. Rollback reference save 136 (`0ee7bec8573a`). Awaiting owner acceptance.  
**Current ticket:** [Issue #12](https://github.com/hhaitam95/swarm-it/issues/12) — implemented, ready for owner QA. #2 implemented in the old experiment but on hold, not owner-approved.  
**Next gate:** Haitam verifies direct entry, WASD/mouse, edge containment and fresh reload, then approves #12 or requests a fix. No office layout work authorized.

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
- Starting/rollback save 136 (0ee7bec8573a), resulting save 137 (02affdfacaf4), old Build 132 preserved. New direct-entry separate scene within same project, old declarations inactive. No publishing or other ticket changes.
- Neutral 18 m square floor, local first-person camera, WASD/mouse look, fixed 1.60 m eye height, edge containment at 8.75 m; no old game UI, furniture, walls, boss, shift or sound. These dimensions are provisional, not approved office scale.
- Savi reports 10 checks passed in two desktop sessions: direct entry, all WASD keys, mouse yaw/pitch, edge containment, identical fresh session spawn, no legacy P/E/B modes. Screenshot provided by Savi: [direct entry](https://www.spawn.co/cdn/value.3537e9ada9770c01ca17b3e03b6ced3ed3231783dfd3399a1ba4f0dcd2798eab.jpg). Haitam also supplied the screenshot in chat, showing a blank floor/view with Spawn rail.
- Owner hands-on QA pending. No destructive restore tested; inspect intervening changes before reverting save 137 to prior build 136; session state not guaranteed. Desktop only.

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
[SAVI_INBOX.md](SAVI_INBOX.md) is the single outbound instruction file. HANDOFF-003 replaces HANDOFF-002 for the new direction. Implemented, owner QA pending; do not re-execute or implement the next task. Savi returns one text-file report; Haitam uploads it to ChatGPT.

## New direction — clean restart
Preserve experimental saves and assets for reference, but do not build further on the old office/shift/chase or controller bay. New project/scene must launch directly into a blank white floor with basic first-person movement only. If safe separation is unsupported, report options without destructive changes. Add walls and layout one approved small step at a time; original GDD remains design intent, not an instruction to implement all mechanics.

## Next steps
1. Haitam opens Play in Build 137 and tests looking, walking to edge and reload to blank spawn. Approve #12 or request targeted fixes.
2. After approval, collaboratively define office dimensions and prepare one small wall/boundary task; no furniture, enemy or objectives yet.
