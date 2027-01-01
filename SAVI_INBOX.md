# SAVI INBOX — Current handoff
This is the single on-demand communication point from ChatGPT to Savi. **Haitam must manually invoke Savi and explicitly approve implementation.** This file alone does not grant authorization. GitHub is planning-only; Spawn is the source of truth for gameplay.

## Current message — HANDOFF-004 (empty office shell)
**Date:** 2027-01-01  
**Status:** IMPLEMENTED — AWAITING HAITAM'S MANUAL QA AND APPROVAL  
**Issue:** [#13 — E02-A Empty office shell: four perimeter walls](https://github.com/hhaitam95/swarm-it/issues/13)  
**Reported Spawn save:** 139 (`a8df21d7da5a`); rollback 138 (`2f3fc089ef57`).

### Instruction for Savi
No new implementation authorized. Savi's report recorded: 19 desktop checks passed, space 12 remains isolated. Do not repeat this handoff or start #3. Wait for Haitam's manual QA and explicit next instruction.

### Owner QA
Turn around, walk into walls and diagonally into corners, try B/P/E, reload and repeat. Verify the four-wall room remains empty, no old gameplay or office returns. Approve #13 or report a targeted bug. Room dimensions remain provisional.

## Handoff rules
- Read this file on explicit request; no continuous polling, loops, timers or webhooks.
- Always confirm the handoff ID, issue number and current Spawn version. Branch views may be cached; if stale or conflicting, request a commit-pinned link or clarification.
- If the same handoff is already implemented, stop and report rather than repeat it. Do not execute superseded or unapproved instructions.
- Only ChatGPT/Haitam maintain this repository. Savi returns a single report file to Haitam, who uploads it to ChatGPT. ChatGPT records reviewed findings and prepares the next handoff; old revisions remain in Git history.
- No credentials, private information, unauthorized assets or raw downloaded recordings in the public repo.
