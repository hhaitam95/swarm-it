# SAVI INBOX — Current handoff
This is the single on-demand communication point from ChatGPT to Savi. **Haitam must manually invoke Savi and explicitly approve implementation.** This file alone does not grant authorization. GitHub is planning-only; Spawn is the source of truth for gameplay.

## READY — HANDOFF-015 / Issue #6 (owner approved 2027-01-01)
**Explicit invocation still required in Spawn.** Build 219 (1941efcb8253) is accepted and full rollback. Preserve all earlier checkpoints in PROJECT_STATUS.md. Do not repeat 014.

- [Issue #6 — full approved A–D scope and acceptance criteria](https://github.com/hhaitam95/swarm-it/issues/6).
- [VR-021 — objective route and original diagram](docs/VISUAL_REFERENCES.md#vr-021--required-prison-escape-objective-loop); [diagram](docs/visual-references/level-1-objective-route.svg).
- Approved loop: desk clue → archive card → required prison (card gate, prisoner gives override chip) → servers (chip gate, interruptible USB backup) → security (USB authorization) → physical exit/Intake. Prison is **not optional**, only Log 03 is optional. No required booth visit.
- Verify actual starting save then use internal checkpoints A state/archive, B prison/server, C security/exit, D capture/variation/regression; bank completed items and unlocks on capture; clear all on fresh run. Keep 219 boss and existing maps, except minimal prison entrance door if needed. No new patrol, scuttle, Level 2 chase, master shutdown, art pass or publishing.
- Return one report including checkpoints, test evidence, known limitations and owner playtest, then stop. Do not begin 016 until separately approved.

## Handoff rules
- Read this file on explicit request; no continuous polling, loops, timers or webhooks.
- Always confirm the handoff ID, issue number and current Spawn version. Branch views may be cached; if stale or conflicting, request a commit-pinned link or clarification.
- If the same handoff is already implemented, stop and report rather than repeat it. Do not execute superseded or unapproved instructions.
- Only ChatGPT/Haitam maintain this repository. Savi returns a single report file to Haitam, who uploads it to ChatGPT. ChatGPT records reviewed findings and prepares the next handoff; old revisions remain in Git history.
- No credentials, private information, unauthorized assets or raw downloaded recordings in the public repo.

