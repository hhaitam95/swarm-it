# SAVI INBOX — Current handoff
This is the single on-demand communication point from ChatGPT to Savi. **Haitam must manually invoke Savi and explicitly approve implementation.** This file alone does not grant authorization. GitHub is planning-only; Spawn is the source of truth for gameplay.

## Current message — HANDOFF-008 (reversible booth depth comparison)
**Date:** 2027-01-01
**Status:** READY — scope approved by Haitam; explicit owner activation in Spawn required.
**Issue:** [#14](https://github.com/hhaitam95/swarm-it/issues/14)
**Starting / rollback:** Build 142 (`baf8923e680e`), space 12.

Read the ACTIVE REVISION at the top of #14, PROJECT_STATUS.md and VR-007 in docs/VISUAL_REFERENCES.md. Implement only the approved local northward +1.50 m booth extension. Move rear wall and static setup north, keep frontage/window/entrance and cross aisle fixed. Add only local floor/return walls and matching union-shaped collision bounds; no extending the rest of the shell. Preserve 142 for reversible comparison, all other geometry and controller. Stop if safe local containment is unsupported. Compare matched views; measure clearances; test booth entry/retreat, new boundary corners, office circulation and live/fresh isolation. Submit report and screenshots, then stop for owner choice. No glass, signage, audio, NPC, gameplay, cubicle changes or #3. IDEAS.md is backlog, not authorization.

## Handoff rules
- Read this file on explicit request; no continuous polling, loops, timers or webhooks.
- Always confirm the handoff ID, issue number and current Spawn version. Branch views may be cached; if stale or conflicting, request a commit-pinned link or clarification.
- If the same handoff is already implemented, stop and report rather than repeat it. Do not execute superseded or unapproved instructions.
- Only ChatGPT/Haitam maintain this repository. Savi returns a single report file to Haitam, who uploads it to ChatGPT. ChatGPT records reviewed findings and prepares the next handoff; old revisions remain in Git history.
- No credentials, private information, unauthorized assets or raw downloaded recordings in the public repo.

