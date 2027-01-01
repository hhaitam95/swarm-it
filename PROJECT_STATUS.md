# Project Status
**Updated:** 2027-01-01  
**Planning stage:** E00 — prototype audit received; owner approval pending.  
**Playable-game stage:** Experimental Spawn 7 prototype, not an approved game design.  
**Baseline:** Build 132 (`7293871e777f`), unchanged during assessment. Latest platform save reported by Savi: 133 (`f6ee4ea77196`), architecture summary only. Baseline is known-good only for the reported smoke checks, not a fully validated game.  
**Current approved implementation ticket:** None.  
**Next gate:** Haitam reviews [Issue #1](https://github.com/hhaitam95/swarm-it/issues/1) and approves [Issue #2](https://github.com/hhaitam95/swarm-it/issues/2) (isolated controller bay) before implementation.

## E00 assessment (Savi's reported evidence, not independently playtested by ChatGPT)
- Desktop controller smoke checks passed: WASD, mouse look, Shift sprint and recovery, C/Ctrl crouch, hold E interaction, Q USB drop/recovery, desk collision, pursuit/capture, P pause, confirmed restart.
- B switches between lit office and whitebox **but keeps active gameplay and timer**; H hides HUD. Keep current approximately 20 × 20 m office as a comparison, not final layout.
- Existing normal shift is shared 1–4 player, five-minute purge timer, typing then USB backups West/East/South, uplink and exit. Capture drops USB but retains completed copies. Preserve as experiment; reusable interaction/progress/door systems. The approved direction remains single-player with access card → USB → security terminal.
- Existing boss has inspections, distractions, hunting, scuttle and grab/return; keep as reference for later fairness testing. Guided Escape has Memory/Voice/Body tasks and town chase, not the proposed server-room finale.
- Spawn supports JavaScript states, separate player input/stamina, obstacle maps, HUD, touch/gamepad bindings, animated models/screens, recorded audio, builder tests, captures and diagnostics. Seeded objectives and dedicated visibility/suspicion debug overlay not found.
- Versioned undo/restore creates a new history entry; check intervening edits. Restoring a build need not restore live player state. Destructive restore untested; project unpublished.
- No game changes, assets, publishing or source sync in E00. Preserve experimental assets for later review; no visual design approved.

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
[SAVI_INBOX.md](SAVI_INBOX.md) is the single outbound instruction file. HANDOFF-002 is ready for Haitam's explicit approval; no game implementation authorized by the file itself. Savi returns one text-file report; Haitam uploads it to ChatGPT.

## Next steps
1. Haitam reviews the audit and approves the next task explicitly.
2. Savi implements only the builder-only isolated controller bay in #2, preserving the existing experimental office and chase.
3. Haitam playtests isolation, controls, interaction, reset and return-to-office state, then approves or requests fixes.
4. Proceed to E02 office greybox only after E01 passes.
