# SAVI INBOX — Current handoff
This is the single on-demand communication point from ChatGPT to Savi. **Haitam must manually invoke Savi and explicitly approve implementation.** This file alone does not grant authorization. GitHub is planning-only; Spawn is the source of truth for gameplay.

## Current message — HANDOFF-004 (completed)
**Date:** 2027-01-01  
**Status:** ACCEPTED — NO NEW IMPLEMENTATION AUTHORIZED  
**Issue:** [#13 — E02-A Empty office shell: four perimeter walls](https://github.com/hhaitam95/swarm-it/issues/13)  
**Accepted Spawn save:** 139 (`a8df21d7da5a`); rollback 138 (`2f3fc089ef57`).

### Instruction for Savi
Haitam confirmed the shell works well. Do not re-execute #13, start #3 or place anything. A draft layout concept is available in docs/VISUAL_REFERENCES.md (VR-004) for discussion only. Wait for Haitam's explicit approval and a new handoff.

## Handoff rules
- Read this file on explicit request; no continuous polling, loops, timers or webhooks.
- Always confirm the handoff ID, issue number and current Spawn version. Branch views may be cached; if stale or conflicting, request a commit-pinned link or clarification.
- If the same handoff is already implemented, stop and report rather than repeat it. Do not execute superseded or unapproved instructions.
- Only ChatGPT/Haitam maintain this repository. Savi returns a single report file to Haitam, who uploads it to ChatGPT. ChatGPT records reviewed findings and prepares the next handoff; old revisions remain in Git history.
- No credentials, private information, unauthorized assets or raw downloaded recordings in the public repo.
