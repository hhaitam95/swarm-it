# SAVI INBOX — Current handoff
This is the single on-demand communication point from ChatGPT to Savi. **Haitam must manually invoke Savi and explicitly approve implementation.** This file alone does not grant authorization. GitHub is planning-only; Spawn is the source of truth for gameplay.

## Current message — HANDOFF-004 (empty office shell)
**Date:** 2027-01-01  
**Status:** READY — AWAITING HAITAM'S EXPLICIT IMPLEMENTATION INSTRUCTION  
**Issue:** [#13 — E02-A Empty office shell: four perimeter walls](https://github.com/hhaitam95/swarm-it/issues/13)  
**Accepted baseline:** Save 138 (`2f3fc089ef57`), isolated space 12. Save 137 failed live isolation; old prototype 132 and pre-restart save 136 retained.

### Instruction for Savi
Haitam approved moving on from #12. When he explicitly invokes HANDOFF-004, read Issue #13 and PROJECT_STATUS.md. Implement ONLY four plain perimeter walls on the existing blank 18 × 18 m floor, approximately 3 m tall. Keep the top open, preserve neutral appearance, existing movement and direct entry. No doors, ceiling, furnishings, gameplay, enemies or new UI. Preserve prior experiments. Test wall/corner collision and both live-page and fresh-reload isolation (including B/P/E). If the baseline differs materially or old geometry returns, stop and report or fix within this ticket. Record versions, tests, limitations and one actual in-game screenshot. Stop for owner QA; do not start #3 or any other ticket. Dimensions are provisional.

## Handoff rules
- Read this file on explicit request; no continuous polling, loops, timers or webhooks.
- Always confirm the handoff ID, issue number and current Spawn version. Branch views may be cached; if stale or conflicting, request a commit-pinned link or clarification.
- If the same handoff is already implemented, stop and report rather than repeat it. Do not execute superseded or unapproved instructions.
- Only ChatGPT/Haitam maintain this repository. Savi returns a single report file to Haitam, who uploads it to ChatGPT. ChatGPT records reviewed findings and prepares the next handoff; old revisions remain in Git history.
- No credentials, private information, unauthorized assets or raw downloaded recordings in the public repo.
