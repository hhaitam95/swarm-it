# SAVI INBOX — Current handoff
This is the single on-demand communication point from ChatGPT to Savi. **Haitam must manually invoke Savi and explicitly approve implementation.** This file alone does not grant authorization. GitHub is planning-only; Spawn is the source of truth for gameplay.

## ACTIVE — HANDOFF-011: doors, glass and basic interactions
Owner approved 2027-01-01. Explicit Spawn invocation required. Start and rollback Build 151 (53570e502386), space 12; verify and preserve earlier checkpoints. Issue #14 stays open.
- Archive: solid ordinary office door; NE servers: solid industrial door; SE security: solid reinforced entrance door. All three unlocked for this test. NW prison entrance stays permanently open, cell fronts unchanged.
- Booth: transparent fixed window glass and sliding glass entry door, preserving screen/back-of-seat visibility. Final escape: closed static nonfunctional door at existing exit marker, no transition or exterior access.
- E toggles nearby reachable entrance doors, with reasonable distance and line of sight; choose and report test distance. Smooth motion, correct collision throughout movement, no clipping/pushing/trapping player; safely refuse or defer obstructed closing. Prevent repeated-input desync and through-wall activation. No locks, keys, audio, HUD beyond minimal interaction cue if necessary, NPCs, objectives or publishing.
- Preserve layout, furniture, spawn, controller, lighting and isolation. Dimensions are provisional for later gameplay; do not resize in this handoff without reporting and obtaining approval. Choose swing directions and sliding track to preserve routes; if blocked, propose local alternative. Keep existing openings and booth retreat.
- QA: fresh and separate live entry, B/P legacy isolation and E only intended interaction; test both sides, range/occlusion, repeated toggles, moving/closed/open collision, obstructed closing, jambs, all routes, booth sightlines and exit containment. Measure open usable widths, report failures and limitations. Record start/result/rollback, screenshots of closed/open doors, booth glass and overhead; stop for owner review. No additional furnishing or next handoff.
- Read [VR-013](https://github.com/hhaitam95/swarm-it/blob/main/docs/VISUAL_REFERENCES.md#vr-013--doors-and-glass) and [SVG](https://github.com/hhaitam95/swarm-it/blob/main/docs/visual-references/doors-glass.svg). Concept only, not measured plan. Future card lock, sound/detection and muffled booth audio deferred.

## Handoff rules
- Read this file on explicit request; no continuous polling, loops, timers or webhooks.
- Always confirm the handoff ID, issue number and current Spawn version. Branch views may be cached; if stale or conflicting, request a commit-pinned link or clarification.
- If the same handoff is already implemented, stop and report rather than repeat it. Do not execute superseded or unapproved instructions.
- Only ChatGPT/Haitam maintain this repository. Savi returns a single report file to Haitam, who uploads it to ChatGPT. ChatGPT records reviewed findings and prepares the next handoff; old revisions remain in Git history.
- No credentials, private information, unauthorized assets or raw downloaded recordings in the public repo.

