# SAVI INBOX — Current handoff
This is the single on-demand communication point from ChatGPT to Savi. **Haitam must manually invoke Savi and explicitly approve implementation.** This file alone does not grant authorization. GitHub is planning-only; Spawn is the source of truth for gameplay.

## HOLD — HANDOFF-016 accepted; HANDOFF-017 in creative direction discussion
Haitam accepted Build 228 (6f69c10177ef) and all five manual QA checks. Complete two-level gameplay prototype. Preserve 224–227, 223, 220–222, 219 and all earlier checkpoints in PROJECT_STATUS.md.
- [Closed #7](https://github.com/hhaitam95/swarm-it/issues/7) · [Build 228 evidence VR-024](docs/VISUAL_REFERENCES.md#vr-024--build-228-chase-and-ending-evidence).
- Do not repeat 016, begin polish or rebalance, change Spawn or publish. 017 creative direction, atmosphere and polish are in discussion; await explicit approved scope and invocation.
- 228 is full rollback for future polish. Earlier checkpoint IDs remain in history.

## Handoff rules
- Read this file on explicit request; no continuous polling, loops, timers or webhooks.
- Always confirm the handoff ID, issue number and current Spawn version. Branch views may be cached; if stale or conflicting, request a commit-pinned link or clarification.
- If the same handoff is already implemented, stop and report rather than repeat it. Do not execute superseded or unapproved instructions.
- Only ChatGPT/Haitam maintain this repository. Savi returns a single report file to Haitam, who uploads it to ChatGPT. ChatGPT records reviewed findings and prepares the next handoff; old revisions remain in Git history.
- No credentials, private information, unauthorized assets or raw downloaded recordings in the public repo.

