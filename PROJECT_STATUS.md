# Project Status
**Updated:** 2027-01-01  
**Planning stage:** E01 — controller bay implemented; owner manual QA pending. E00 approved (per Savi's HANDOFF-002 report).  
**Playable-game stage:** Experimental Spawn 7 prototype, not an approved game design.  
**Baseline:** Experimental gameplay Build 132 (`7293871e777f`); pre-ticket rollback save 133 (`f6ee4ea77196`), architecture summary only. **Latest reported build:** Save 136 (`0ee7bec8573a`), controller bay added. Not fully validated or owner-approved.  
**Current ticket:** [Issue #2](https://github.com/hhaitam95/swarm-it/issues/2) — implemented, ready for manual QA. No additional implementation authorized.  
**Next gate:** Haitam validates Build 136 on desktop and approves #2 or requests fixes. No #3 implementation until #2 approved.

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
[SAVI_INBOX.md](SAVI_INBOX.md) is the single outbound instruction file. HANDOFF-002 is implemented and waiting for manual QA; do not re-execute or begin another ticket. Savi returns one text-file report; Haitam uploads it to ChatGPT.

## Next steps
1. Haitam manually tests Build 136 using the checklist in [Issue #2](https://github.com/hhaitam95/swarm-it/issues/2).
2. Report PASS/FAIL, reproduction details, and whether controls feel right. Approve #2 or request targeted fixes.
3. Prepare E02 office greybox only following explicit E01 approval. No new implementation now.
