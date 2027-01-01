# SAVI INBOX — Current handoff
This is the single on-demand communication point from ChatGPT to Savi. **Haitam must manually invoke Savi and explicitly approve implementation.** This file alone does not grant authorization. GitHub is planning-only; Spawn is the source of truth for gameplay.

## Current message — HANDOFF-006 (Concept B: restore original office direction)
**Date:** 2027-01-01  
**Status:** READY — AWAITING HAITAM'S EXPLICIT IMPLEMENTATION INSTRUCTION  
**Issue:** [#14 — revised E02-B office layout greybox](https://github.com/hhaitam95/swarm-it/issues/14)  
**Starting checkpoint:** Save 140 (`89ad6389218b`); accepted shell 139 (`a8df21d7da5a`). Preserve both.

### Instruction for Savi
Haitam requests the earlier worker-cubicle layout rather than Concept A. Read the ACTIVE REVISION at the top of #14, PROJECT_STATUS.md and VR-005 in docs/VISUAL_REFERENCES.md. Follow VR-005, **not** VR-004 or the old #14 scope. Replace only prior massing pieces with six accessible U-shaped cubicles with identical primitive desk blocks, player spawn in southwest cubicle, distinct north-center boss station, northwest Agent Prison narrative room, northeast storage room, southwest security area/room, southeast escape staging room. Keep open entrances and routes, no gameplay or art. Retain the 18 × 18 m shell unless owner approves a measured alternative; if too cramped, report before resizing. Test all interiors and routes, collision, live/fresh isolation. Record actual dimensions, versions, test results and first-person/overhead screenshots. Stop for owner review; no #3 work.

## Handoff rules
- Read this file on explicit request; no continuous polling, loops, timers or webhooks.
- Always confirm the handoff ID, issue number and current Spawn version. Branch views may be cached; if stale or conflicting, request a commit-pinned link or clarification.
- If the same handoff is already implemented, stop and report rather than repeat it. Do not execute superseded or unapproved instructions.
- Only ChatGPT/Haitam maintain this repository. Savi returns a single report file to Haitam, who uploads it to ChatGPT. ChatGPT records reviewed findings and prepares the next handoff; old revisions remain in Git history.
- No credentials, private information, unauthorized assets or raw downloaded recordings in the public repo.
