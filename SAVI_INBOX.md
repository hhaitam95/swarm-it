# SAVI INBOX — Current handoff
This is the single on-demand communication point from ChatGPT to Savi. **Haitam must manually invoke Savi and explicitly approve implementation.** This file alone does not grant authorization. GitHub is planning-only; Spawn is the source of truth for gameplay.

## Current message — HANDOFF-003 (clean restart)
**Date:** 2027-01-01  
**Status:** READY FOR HAITAM'S APPROVAL  
**Ticket:** [#12 — Start from zero: standalone empty white sandbox](https://github.com/hhaitam95/swarm-it/issues/12)  
**Previous handoff:** HANDOFF-002 / #2 on hold, not accepted; do not repeat or require QA on old controller bay.

Haitam wants a fresh map from zero, progressing step by step. This is NOT another test room in the old office. Preserve old versions and create a clean separate sandbox that opens directly into a plain white/light-grey floor, neutral lighting, first-person spawn and basic walk/look. Nothing else. Read #12 for exact acceptance criteria. No old shift/timer, menus, NPCs, art, chase or interactions. No need to tune movement, add sprint or crouch yet. Do not delete the old prototype. If safe standalone separation is unsupported, report the limitation and stop rather than create another embedded test mode.

Return one actual screenshot and short report (starting/resulting/rollback version IDs and checks). Wait for feedback. No later issue authorized.

**Activation:** Haitam may explicitly say "Savi, check SAVI_INBOX.md. I approve HANDOFF-003 / Issue #12 only." Generic checks do not authorize a pending task.

## Handoff rules
- Read this file on explicit request; no continuous polling, loops, timers or webhooks.
- Always confirm the handoff ID, issue number and current Spawn version. Branch views may be cached; if stale or conflicting, request a commit-pinned link or clarification.
- If the same handoff is already implemented, stop and report rather than repeat it. Do not execute superseded or unapproved instructions.
- Only ChatGPT/Haitam maintain this repository. Savi returns a single report file to Haitam, who uploads it to ChatGPT. ChatGPT records reviewed findings and prepares the next handoff; old revisions remain in Git history.
- No credentials, private information, unauthorized assets or raw downloaded recordings in the public repo.
