# SAVI INBOX — Current handoff
This is the single on-demand communication point from ChatGPT to Savi. **Haitam must manually invoke Savi and explicitly approve implementation.** This file alone does not grant authorization. GitHub is planning-only; Spawn is the source of truth for gameplay.

## HOLD — HANDOFF-015 accepted; HANDOFF-016 / Issue #7 draft only
Haitam approved all six manual QA checks and Build 223 (e1a3812b3a5f). Preserve 220–222, 219 and all earlier checkpoints in PROJECT_STATUS.md. Do not repeat 015 or begin 016 until explicit scope approval and updated inbox/invocation.
- [Closed #6](https://github.com/hhaitam95/swarm-it/issues/6) · [Draft #7](https://github.com/hhaitam95/swarm-it/issues/7).
- Proposed next package: real Level 2 scuttle chase, existing carts and Master gate, team USB shutdown, persistent win, Level 2-only retry plus fresh replay. Use existing route and controls; no office retuning, polishing or publishing.
- [VR-023 proposed beats](docs/VISUAL_REFERENCES.md#vr-023--proposed-level-2-chase-and-ending-beats), [VR-016 route SVG](docs/visual-references/level-2-chase-route.svg). Draft is for owner review; not execution authority.

## Handoff rules
- Read this file on explicit request; no continuous polling, loops, timers or webhooks.
- Always confirm the handoff ID, issue number and current Spawn version. Branch views may be cached; if stale or conflicting, request a commit-pinned link or clarification.
- If the same handoff is already implemented, stop and report rather than repeat it. Do not execute superseded or unapproved instructions.
- Only ChatGPT/Haitam maintain this repository. Savi returns a single report file to Haitam, who uploads it to ChatGPT. ChatGPT records reviewed findings and prepares the next handoff; old revisions remain in Git history.
- No credentials, private information, unauthorized assets or raw downloaded recordings in the public repo.

