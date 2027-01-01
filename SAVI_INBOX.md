# SAVI INBOX — Current handoff
This is the single on-demand communication point from ChatGPT to Savi. **Haitam must manually invoke Savi and explicitly approve implementation.** This file alone does not grant authorization. GitHub is planning-only; Spawn is the source of truth for gameplay.

## Current message — HANDOFF-005 (Concept A in-game massing test)
**Date:** 2027-01-01  
**Status:** IMPLEMENTED — AWAITING HAITAM'S MANUAL QA AND APPROVAL  
**Issue:** [#14 — E02-B Concept A: first-person office massing test](https://github.com/hhaitam95/swarm-it/issues/14)  
**Reported Spawn save:** 140 (`89ad6389218b`); rollback 139 (`a8df21d7da5a`).

### Instruction for Savi
No new implementation authorized. Savi's report recorded: 24 circulation/isolation checks passed, cross aisle widened from proposed positions. Do not repeat this handoff or start #3. Wait for Haitam's feedback.

### Owner QA
Walk center and each side from player toward boss block, cross between rows, reload. Assess actual scale and room width. Approve or request changes before adding details. Circulation is tested, stealth and balance are not.

## Handoff rules
- Read this file on explicit request; no continuous polling, loops, timers or webhooks.
- Always confirm the handoff ID, issue number and current Spawn version. Branch views may be cached; if stale or conflicting, request a commit-pinned link or clarification.
- If the same handoff is already implemented, stop and report rather than repeat it. Do not execute superseded or unapproved instructions.
- Only ChatGPT/Haitam maintain this repository. Savi returns a single report file to Haitam, who uploads it to ChatGPT. ChatGPT records reviewed findings and prepares the next handoff; old revisions remain in Git history.
- No credentials, private information, unauthorized assets or raw downloaded recordings in the public repo.
