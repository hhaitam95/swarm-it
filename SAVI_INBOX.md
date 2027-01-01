# SAVI INBOX — Current handoff
This is the single on-demand communication point from ChatGPT to Savi. **Haitam must manually invoke Savi and explicitly approve implementation.** This file alone does not grant authorization. GitHub is planning-only; Spawn is the source of truth for gameplay.

## ACTIVE — HANDOFF-014 / Issue #5 — Complete Level 1 boss system
**Status: READY (owner-approved 2027-01-01); awaiting Haitam's explicit invocation in Spawn.** HANDOFF-013 is accepted on 211; do not repeat it.

**Required reading:** [Issue #5 — complete approved scope, internal checkpoints and regression matrix](https://github.com/hhaitam95/swarm-it/issues/5), [PROJECT_STATUS.md](PROJECT_STATUS.md), [AGENTS.md](AGENTS.md), relevant [GAME_DESIGN.md](GAME_DESIGN.md) and [ROADMAP.md](ROADMAP.md). Confirm the issue starts with HANDOFF-014; if cached or conflicting, stop and ask for clarification.

**Start / full rollback:** Build 211 (b75ed7fb8ed6). Verify actual current Spawn save before editing; preserve 211 plus 206 (1e1fa5a74b2c), 205 (bbaf582676a3), 191 (f94439caf3a0), 186 (f39677695283) and prior history.

Execute the complete package **in four internal stages**:
1. A — Streamer behavior, readable distraction and pre-inspection cues, basic original/cleared sound if feasible.
2. B — Stand, booth/door-safe patrol, inspections, navigation and return to seat.
3. C — Geometry-aware perception, suspicion, local desk work checks and hiding/last-known investigation.
4. D — Upright pursuit, fair reachable capture, forced desk return, safe recovery and Level 2 isolation.

Use #5 for exact requirements and acceptance thresholds. Save and test a known-good checkpoint after each stage. Continue within this package without separate owner approvals for A–D if gates pass; fix scoped failures or stop at last working stage if blocked. No automatic prompting or follow-on ticket. Keep both maps and existing controller/workstation, doors, Level 2 prototype interactions intact. No objectives, inventory, scuttle, Level 2 pursuit, final asset pass or publication.

Return **one consolidated HANDOFF-014 text report**: starting/resulting/rollback IDs, internal stage checkpoint IDs, actual tuning/state transitions, evidence and PASS/FAIL/UNTESTED matrix, continuous vs staged tests, limitations, manual QA and recommendation. Stop for Haitam's approval before HANDOFF-015. Weekend targets do not override acceptance or rights checks.

## Handoff rules
- Read this file on explicit request; no continuous polling, loops, timers or webhooks.
- Always confirm the handoff ID, issue number and current Spawn version. Branch views may be cached; if stale or conflicting, request a commit-pinned link or clarification.
- If the same handoff is already implemented, stop and report rather than repeat it. Do not execute superseded or unapproved instructions.
- Only ChatGPT/Haitam maintain this repository. Savi returns a single report file to Haitam, who uploads it to ChatGPT. ChatGPT records reviewed findings and prepares the next handoff; old revisions remain in Git history.
- No credentials, private information, unauthorized assets or raw downloaded recordings in the public repo.

