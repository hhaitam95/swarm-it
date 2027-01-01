# SAVI INBOX — Current handoff
This is the single on-demand communication point from ChatGPT to Savi. **Haitam must manually invoke Savi and explicitly approve implementation.** This file alone does not grant authorization. GitHub is planning-only; Spawn is the source of truth for gameplay.

## ACTIVE — HANDOFF-013: Player workstation foundation (Issue #4 / E03-A)
Owner authorized preparation on 2027-01-01. Explicit invocation in Spawn required. Expected start and rollback **Build 205 (bbaf582676a3)**; verify actual current save before editing, stop if different. Retain 191 (f94439caf3a0) and 186 (f39677695283) separately; no restore or map redesign.

### Goal
Establish the simplest repeatable Level 1 loop: start seated at ordinary worker desk 05, pretend to type, stand and explore, return and sit again. Provide a reliable state for future boss inspection, but do not implement detection or any consequences. Use current desk/chair/monitor and controller; no asset pass.

### Scope
- Fresh Level 1 play starts seated at desk 05, facing the existing computer. Natural seated mouse look with comfortable eye height (measure and report), translation/crouch/sprint inactive while seated; do not change global movement tuning.
- Contextual E sits only at desk 05 from an accessible nearby position with clear reach; E stands from seat into a validated free position. Provide an unobtrusive readable hint. Choose safe seat/stand anchors, preserve the cubicle exit and avoid clipping, teleporting through walls or trapping against props. Block/refuse unsafe stand rather than force clipping. Other desks remain scenery.
- One minimal typing interaction: suggested hold T while seated, release to stop; if T conflicts, choose and report one unused keyboard input, show it in the hint. Simple on-screen changing text or typing indicator using existing monitor, with a couple of original fictional absurd prompt examples (e.g. "FIX EVERYTHING. CHANGE NOTHING.", "OPTIMIZE THE OPTIMIZER."). No literal free-text input, score, mandatory task timer, puzzle, progress gate or audio. Entering seat is not equivalent to working. Typing should start/stop immediately, feel responsive, and not prevent standing.
- Explicit local player state: AWAY, SEATED_IDLE, WORKING (working only while seated and typing input active); expose simple builder-visible state or test output. Clear typing on release, standing, focus loss, reset, leaving office, or transition. Avoid sticky input and duplicate interaction when E held. Existing official door/Log 03/cart/gate bindings remain contextual and unchanged. Preserve connected maps, reset/ending and builder shortcut; ensure any return/respawn at desk 05 is coherent (seated idle, no stale work). L outside seat stays as existing, if used while seated safely disengage or explicitly require standing first; R in Level 2 unchanged. No shared multiplayer changes.

### Acceptance and focused regression
- [ ] Fresh/reloaded office starts seated idle at 05; mouse look works, no unwanted movement or camera clipping. E stands into valid space; walk, sprint, crouch and stamina behave as before; reenter via E without clipping or camera jump beyond intended seating transition.
- [ ] Hold typing input changes monitor/feedback and state to WORKING; release returns to SEATED_IDLE; standing immediately clears work, away input never types, no stuck state after focus loss/repeated input. E cannot sit at a different desk, through partition or out of range; proximity/occlusion and blocked stand tested where applicable.
- [ ] Complete 5–10 continuous sit → type → stand → leave → return cycles; test leaving during typing, repeated E, movement while seated, focus loss/reload and reset. Record failed/untested cases, actual key, state transitions and owner instructions. No mandatory task completion.
- [ ] Compare baseline and post-change focused desktop regressions: from desk walk office aisles, access archive, prison Log 03 and server/security; test existing doors/range/obstructed closure where applicable. Walk physically through security into Intake, confirm movement/route, all three E carts can be used, Master gate close/reopen, final E doors and whiteout return to desk; reset and L shortcut retain semantics. No new layout, assets or tuning changes; existing issues document separately and do not silently fix unrelated features. A targeted test is not certification of every device or all collision combinations.
- [ ] Savi report starting/result/rollback IDs, PASS/FAIL/UNTESTED with evidence, manual test steps and known limitations; stop for Haitam's review. If regression introduced, fix only this ticket or seek approval to roll back to verified 205.
Out of scope: task completion/progress, productivity pressure, boss model/AI/patrol, perception, hiding/capture, workers/prisoner gameplay, objectives/inventory, actual chase, level/story locks, finale changes, audio, final UI, art, publishing, multiplayer, old prototype modes. Later phases need separate approval.
Read [#4](https://github.com/hhaitam95/swarm-it/issues/4), [PROJECT_STATUS.md](PROJECT_STATUS.md), [VR-018](docs/VISUAL_REFERENCES.md#vr-018--workstation-interaction-flow). HANDOFF-012 is complete for prototype progression; do not repeat it or activate later tasks.

## Handoff rules
- Read this file on explicit request; no continuous polling, loops, timers or webhooks.
- Always confirm the handoff ID, issue number and current Spawn version. Branch views may be cached; if stale or conflicting, request a commit-pinned link or clarification.
- If the same handoff is already implemented, stop and report rather than repeat it. Do not execute superseded or unapproved instructions.
- Only ChatGPT/Haitam maintain this repository. Savi returns a single report file to Haitam, who uploads it to ChatGPT. ChatGPT records reviewed findings and prepares the next handoff; old revisions remain in Git history.
- No credentials, private information, unauthorized assets or raw downloaded recordings in the public repo.

