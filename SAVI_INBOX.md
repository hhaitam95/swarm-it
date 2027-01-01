# SAVI INBOX — Current handoff
This is the single on-demand communication point from ChatGPT to Savi. **Haitam must manually invoke Savi and explicitly approve implementation.** This file alone does not grant authorization. GitHub is planning-only; Spawn is the source of truth for gameplay.

## READY — COMBINED FINAL PRODUCTION HANDOFF-017 + HANDOFF-018 / Issue #11 (2027-01-01)
**Explicit invocation still required in Spawn.** Haitam requested all remaining handovers at once. Build 228 (6f69c10177ef) is accepted and full rollback. Preserve all prior checkpoints; no repeat of 016. Do not publish.
- [Issue #11 — sole combined execution authority, detailed scope, tests and report](https://github.com/hhaitam95/swarm-it/issues/11). #8–10 supporting tracking only; no separate invocation.
- [VR-025 — art/sound direction](docs/VISUAL_REFERENCES.md#vr-025--final-production-art-and-sound-direction), [original moodboard SVG](docs/visual-references/final-production-direction.svg).
- 017 A preflight; B office assets; C data center assets; D goblin/agents/animations; E sound/UI/comedy; F measured balance/game lock. 018 A full regression; B optimization/accessibility; C rights/platform readiness and final RC. Continue stages sequentially with tested checkpoint at each, no owner pauses between passing stages. Fix a scoped regression before advancing, stop if major issue needs approval.
- Original/cleared materials and generic original voice/SFX only. Preserve 228 gameplay and route/cover/controls; no unapproved assets or major design changes. One consolidated final production report and manual QA; do not publish or change visibility. Owner must explicitly approve release afterward.

## Handoff rules
- Read this file on explicit request; no continuous polling, loops, timers or webhooks.
- Always confirm the handoff ID, issue number and current Spawn version. Branch views may be cached; if stale or conflicting, request a commit-pinned link or clarification.
- If the same handoff is already implemented, stop and report rather than repeat it. Do not execute superseded or unapproved instructions.
- Only ChatGPT/Haitam maintain this repository. Savi returns a single report file to Haitam, who uploads it to ChatGPT. ChatGPT records reviewed findings and prepares the next handoff; old revisions remain in Git history.
- No credentials, private information, unauthorized assets or raw downloaded recordings in the public repo.

