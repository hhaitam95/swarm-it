# SAVI INBOX — Current handoff
This is the single on-demand communication point from ChatGPT to Savi. **Haitam must manually invoke Savi and explicitly approve implementation.** This file alone does not grant authorization. GitHub is planning-only; Spawn is the source of truth for gameplay.

## Current message — HANDOFF-005 (Concept A in-game massing test)
**Date:** 2027-01-01  
**Status:** READY — AWAITING HAITAM'S EXPLICIT IMPLEMENTATION INSTRUCTION  
**Issue:** [#14 — E02-B Concept A: first-person office massing test](https://github.com/hhaitam95/swarm-it/issues/14)  
**Accepted baseline:** Save 139 (`a8df21d7da5a`), isolated space 12.

### Instruction for Savi
Haitam wants to see and walk the proposed layout before approving it. When he explicitly invokes HANDOFF-005, read #14, PROJECT_STATUS.md and VR-004 in docs/VISUAL_REFERENCES.md. Implement ONLY the provisional primitive massing test described in #14 (two workstation boxes, four plain cubicle-pod masses, three nonblocking floor markers). Preserve four walls and movement. No actual cubicles, doors, gameplay, boss, props or polish. Check route clearance, solid obstacle collision, fresh/live isolation, and report actual dimensions, start/result/rollback versions, limitations, one first-person screenshot and a top-down screenshot if supported. Stop for owner feedback; no #3 work.

## Handoff rules
- Read this file on explicit request; no continuous polling, loops, timers or webhooks.
- Always confirm the handoff ID, issue number and current Spawn version. Branch views may be cached; if stale or conflicting, request a commit-pinned link or clarification.
- If the same handoff is already implemented, stop and report rather than repeat it. Do not execute superseded or unapproved instructions.
- Only ChatGPT/Haitam maintain this repository. Savi returns a single report file to Haitam, who uploads it to ChatGPT. ChatGPT records reviewed findings and prepares the next handoff; old revisions remain in Git history.
- No credentials, private information, unauthorized assets or raw downloaded recordings in the public repo.
