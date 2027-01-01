# SAVI INBOX — Current handoff
This is the single on-demand communication point from ChatGPT to Savi. **Haitam must manually invoke Savi and explicitly approve implementation.** This file alone does not grant authorization. GitHub is planning-only; Spawn is the source of truth for gameplay.

## ACTIVE — HANDOFF-012: Level 2 standalone chase-map sandbox (E05-A)
Owner requested building the full physical map before gameplay on 2027-01-01. Implementation is limited to this geometry pass; Haitam must explicitly invoke it in Spawn. Expected starting save **186 (f39677695283)**, Level 1 space 12; preserve 186 and corrected office checkpoint 174 (7a70a2c24492), plus earlier checkpoints. Verify actual starting save; if different, stop and reconcile before editing. Level 1 is a working candidate, not final acceptance.

### Goal and design
A short, largely linear, forward-moving data-center chase, contrasting with the exploratory office. The player runs with the office override USB; the furious fictional streamer-goblin pursues on all fours (scuttle), visibly scarier and faster than the office patrol. Future quick actions buy distance; final master-server override frees the AI employees. Do not implement these mechanics now. Build a readable route that feels like a chase even while exploring it without danger. Future chase roughly 60–120 seconds, provisional; measure actual sandbox travel, do not pad corridors to meet it.

### Geometry only — one coherent route
Read [VR-016 and its SVG](https://github.com/hhaitam95/swarm-it/blob/main/docs/VISUAL_REFERENCES.md#vr-016--level-2-chase-sandbox) (topological sketch, not a measured plan). Make a new isolated Spawn development space and a builder-only direct entry/test selector that cannot activate old modes or disturb Level 1. Keep office exit sealed; no actual transition yet. Use neutral lighting, pale floors/walls/ceiling as useful, simple boxy industrial assets, distinct solid collision and sparse non-interactive color markers. Existing movement inputs and speeds are unchanged; reuse controller safely with separate local state.

1. Entry / alarm corridor: straight initial stretch that can reveal the future pursuing goblin behind the player. Reserve clear acceleration space.
2. Server rack aisle: long readable aisle between primitive rack banks; first future trolley/crate knock-over opportunity. Keep marker and prop beside, not across, the only path.
3. Service bend: a couple of broad turns and a marked low shutter/duck opportunity; if current collision supports genuine crouch clearance, test it; otherwise leave a legal full-height route and mark shutter as a placeholder. No jumping requirement.
4. Maintenance section: staggered crates, cable-tray/industrial silhouettes and a readable dodge route; optionally one short choice that rejoins immediately, never a maze or dead end. Reserve future obstacle interaction points at running reach without stopping.
5. Heavy shutter / delay point: frame with unobstructed opening; future delaying obstacle, not a functioning door now.
6. Master server chamber: distinct larger landmark and rack-integrated or standalone override console/USB placeholder with room to approach, turn and continue. Future shutdown is a quick action, not a long minigame.
7. Final escape corridor: short readable run beyond the console toward a clearly marked, contained end. A future release/comedy beat (e.g. touch grass) may be explored later; no ending implemented.

Provide sensible corridor scale for first-person sprint, corner steering and a later larger scuttle collider (report physical and usable widths; start around 2.5–3.5 m clear main lanes, with wider turning/interaction areas; dimensions provisional). Avoid narrow office-style door jambs, blind dead ends, forced backtracking and collision gimmicks. Choose actual footprint based on tests. Do not add a large decorative empty room just for length. No exact real game layouts or proprietary assets.

### Deferred gameplay (design hypotheses, not acceptance criteria)
- Alarm precedes quadrupedal transformation; scuttle faster than player sprint in bursts (initial test hypothesis 6.2 m/s vs current sprint 5.4; not a tuning instruction). Telegraph and balance with recoverable stamina windows and optional quick barriers; never an inherently unwinnable straight pursuit. No endless sprint requirement.
- Run-and-interact E: knock over cart/crates, duck low shutter, pass a closing/delay barrier; no hold puzzles, searching or reading required. Optional fiction cues: endless job queue, agents fighting back with signals, “SWARM IT” turned against boss. Final USB revokes control; short escape, possible Level 2-only retry. Keep humor brief and fictional.
- Later connect Level 1 exit, implement chase/obstacles/USB/end and checkpoints in separately approved passes after Level 1 core mechanics.

### Definition of done and owner QA
- Confirm direct isolated entry/reload, identical starting pose, no legacy UI/combat/shift, no shared inventory/timer/boss; no unintended effect on office. If builder-only selector is necessary, keep it isolated and unobtrusive.
- Continuous walking and sprint/recovery route from start through all seven beats to the contained end, including any branch. Crouch check if implemented geometrically; otherwise explicitly report placeholder. No teleports in timed runs. Test corner slide, wall/floor seams, collision against rack/props, end containment, no external shortcuts or stuck points. Check room and turn clearances, report total route distance and measured walk/jog/sprint-with-recovery times separately from predicted chase duration. Confirm future enemy traversal space only geometrically, not AI pathing.
- Focused office regression before and after: fresh and separate live entry, six cubicle spawn, five doors (both sides, collision and obstruction), archive floor, prison/log access and retreat, server/security routes, sealed exit, movement/stamina, no legacy mode. Report any mismatch; stop/fix scoped regressions before progressing. Do not claim full 174 matrix repeated unless actually run.
- Provide actual start/result/rollback IDs, PASS/FAIL/UNTESTED evidence, measured dimensions, north-up overhead and eye-level screenshots at each beat, one continuous route recording if supported, exact manual entry/reset instructions. Owner walks/runs from beginning to master server and exit and judges route readability, scale, turns and obstacle placement. Stop for owner review; no automatic next task.

Out of scope: actual boss/animation/chase AI, alarm, timers, functional obstacle physics/shutters, pickups/USB/inventory, prompts/story scripting, sound/music, final textures, actual office transition, ending, multiplayer, publishing, changes to Level 1 map/gameplay. No secret or unauthorized asset.

Read [#7](https://github.com/hhaitam95/swarm-it/issues/7), [PROJECT_STATUS.md](PROJECT_STATUS.md), [VR-016](docs/VISUAL_REFERENCES.md#vr-016--level-2-chase-sandbox) and the [original SVG](docs/visual-references/level-2-chase-route.svg). Prior HANDOFF-011-R is superseded; do not repeat already implemented furnishing/floor work. #14 remains open.

## Handoff rules
- Read this file on explicit request; no continuous polling, loops, timers or webhooks.
- Always confirm the handoff ID, issue number and current Spawn version. Branch views may be cached; if stale or conflicting, request a commit-pinned link or clarification.
- If the same handoff is already implemented, stop and report rather than repeat it. Do not execute superseded or unapproved instructions.
- Only ChatGPT/Haitam maintain this repository. Savi returns a single report file to Haitam, who uploads it to ChatGPT. ChatGPT records reviewed findings and prepares the next handoff; old revisions remain in Git history.
- No credentials, private information, unauthorized assets or raw downloaded recordings in the public repo.

