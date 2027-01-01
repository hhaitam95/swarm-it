# Game Design Document — SWARM IT!
**Status:** Proposed design; mechanics and layouts have **not** been validated in Spawn. Revised only after playtesting/approval.

## Vision
A first-person, single-player, 10–15-minute comedy-horror stealth escape. You are an exhausted AI employee of a cartoonishly tyrannical streamer-boss. Pretend to work, sneak through cubicles, bypass security, grab an emergency override USB, flee a goblin-like boss through the data center, and revoke his administrator privileges to free other agents.

**Five design pillars:** (1) gameplay fun without references; (2) tension alternates with comedy; (3) controlled, fair unpredictability; (4) stream-friendly reactions; (5) compact, polished scope.

## Player fantasy and controls
First person. Prototype responsive camera and walking, sprint, crouch, contextual interact, and readable feedback. Use primitive cubes/capsules until mechanics work. Avoid confusing inventory or extensive tutorials.

## Level 1 — Office (main loop)
A compact office with the player as one ordinary worker among a bank of accessible worker cubicles (not a separate central workstation), a distinct boss streaming station, storage, security area, escape staging room/locked exit, and a restricted **Agent Prison / Deprecated Models Department** as optional environmental narrative. Rooms are distributed across the office: some near the boss, some elsewhere. Entering other cubicles provides future hiding opportunities; exploring one or two rooms enables objective collection, followed by security and escape. Sightlines, multiple short routes and hiding spots matter more than architectural realism. Concept B in [VR-005](docs/VISUAL_REFERENCES.md#vr-005--concept-b-worker-cubicle-office-restored-original-direction) is the owner-requested provisional greybox direction, not a validated final map.

**Loop:** brief absurd computer assignment → listen/observe boss → leave workstation in distraction/patrol window → navigate, collect/progress → decide whether to hide, press on or return → avoid capture → repeat until exit unlocked.

**Initial objective chain (adjust after playtesting):**
1. Acquire security access card, e.g. near boss's desk or another validated spawn.
2. Retrieve emergency override USB from restricted storage; retain for final server.
3. Disable/override office security terminal to unlock exit.
4. Exit triggers alarm and Level 2.

**Workstation:** very brief, funny interaction (one tested minigame first). Terminal prompts like “BUILD GTA 7 FROM SCRATCH”, “SPAWN 500 AGENTS”, “FIX BUGS WITHOUT CHANGING CODE”, “DO NOT ASK QUESTIONS”. Work should be an interesting tradeoff, not monotonous forced button mashing.

**Boss placeholder state machine:** Working/Distracted → Patrolling → Suspicious → Hunting/Chasing → Capture → Back to work, with credible returns, distraction windows and sound cues. Detection may involve line of sight, noise, distance, hiding and workstation absence; implement simplest reliable subset first. Avoid detecting through solid walls. Debug current enemy state, suspicion and visibility where feasible.

**Capture:** comedic grab/forced return to workstation. Start with balanced penalty (possibly lose most recent unbanked progress), but retain core progress; tune based on actual player experience. Avoid punishing restart loops.

**Randomness:** fixed, validated floor plan. Randomize designated valid key/USB placements, patrol timing/routes, desk distraction, work prompts and occasional reactions. Each seed must be completable. Do not procedurally generate layouts.

## Level 2 — Server data center
An alarm after opening office exit triggers a roughly 60–120-second mostly linear chase. The boss becomes an exaggerated quadrupedal goblin-like threat. Sprint, close a door, push equipment or duck under a barrier at readable moments; avoid unfair unavoidable captures. Central server terminal accepts override USB. Shutdown sequence revokes admin permissions and liberates agents as danger approaches. Short comedic reaction and results screen; no long cutscenes.

## Narrative conveyed through play
Act I: normal overworked office. Act II: evidence of discarded agents and shared plight. Act III: collect override and escape office. Act IV: enraged chase. Act V: shut down control and free AI workers. Use signs, overheard remarks, terminal messages, NPCs and environmental props; no lore dump.

## Comedy with gameplay value
- Desk slam = possible patrol warning; laughter/eating = distraction; loud typing masks footsteps.
- Idle silhouette with feet on chair; burgers/trash around streamer desk; contextual keyboard rage.
- Exhausted robot or monitor-headed employees, e.g. “My context window is almost full.”
- Optional room “Deprecated Models Department”, signs against asking questions.
- Community/Twitch references (e.g. Forsen, Asmongold, Hasan) should remain subtle, optional, non-defamatory and rights-reviewed. Do not require recognizing the references.
- Occasional funny sounds (including farting) should be rare enough not to flatten suspense.

## Target pacing — hypothesis, not measured
Introduction/tutorial 1m; office stealth 6m; final office escape 2m; server chase 2m; final shutdown 1m. Total ~12m successful run, leaving headroom for 10–15m goal. Revisit based on recorded sessions.

## Art/audio policy
Start with geometry primitives, placeholder boss and items. Final stylized exaggerated character, messy office, exhausted monitor-head staff, ominous server racks and comedy audio **after** gameplay validation. Rights and platform rules must be reviewed before using xQc likeness or downloaded clips in a public release. Track source and permissions; never add questionable assets to this public repository.

## Technical and playtest requirements
Prioritize configurable player/boss movement, enemy alert thresholds, distraction/patrol durations, work task length, stamina and penalties. Prefer optional debug overlay for enemy state, line of sight, suspicion, objective, seed and version. Keep checkpoint/rollback IDs. Test input, collisions, boss pathing, walls/vision, objectives, seed validity, capture recovery, escape transition, chase, ending and performance.

## Non-goals for v1
Multiplayer, free-roaming open world, full procedural level generation, elaborate combat, large cast or extensive branching endings.

**Release criterion:** The greybox game is independently fun before investing in decorative polish.