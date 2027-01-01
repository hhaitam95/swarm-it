# SAVI INBOX — Current handoff
This is the single on-demand communication point from ChatGPT to Savi. **Haitam must manually invoke Savi and explicitly approve implementation.** This file alone does not grant authorization. GitHub is planning-only; Spawn is the source of truth for gameplay.

## Current message — HANDOFF-010 review
**Status:** IMPLEMENTED, NOT ACCEPTED — Haitam directly authorized 010 despite prior queued status. Savi reports Build 150 (69286ada6a93), space 12; 149 immediate rollback, preserve 146 pre-furnishing and earlier comparisons. No new implementation unless explicitly authorized; do not repeat original 010. See [Issue #14](https://github.com/hhaitam95/swarm-it/issues/14) and PROJECT_STATUS.md.
- Haitam likes other rooms as a start but wants normal jail cells rather than central bars and boxes; server terminal should differ from archive desk.
- [VR-012 proposed concepts](docs/VISUAL_REFERENCES.md#vr-012--jail-cell-and-rack-console-concepts-after-build-150) — conventional barred individual cells on common corridor, rack-integrated USB terminal instead of right-hand desk. Proposed 1.5 m local NW depth extension requires explicit approval; other dimensions and rooms unchanged. Discussion only. No Spawn edits authorized by this entry.
- HANDOFF-011 doors/glass remains deferred. VR-011 and VR-012 are references, not handoffs.

## Handoff rules
- Read this file on explicit request; no continuous polling, loops, timers or webhooks.
- Always confirm the handoff ID, issue number and current Spawn version. Branch views may be cached; if stale or conflicting, request a commit-pinned link or clarification.
- If the same handoff is already implemented, stop and report rather than repeat it. Do not execute superseded or unapproved instructions.
- Only ChatGPT/Haitam maintain this repository. Savi returns a single report file to Haitam, who uploads it to ChatGPT. ChatGPT records reviewed findings and prepares the next handoff; old revisions remain in Git history.
- No credentials, private information, unauthorized assets or raw downloaded recordings in the public repo.

