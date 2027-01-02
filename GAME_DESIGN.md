# Game Design Document — SWARM IT!
**Current direction, 2 January 2027** · [HANDOFF-020](docs/HANDOFF-020.md) · [Issue #15](https://github.com/hhaitam95/swarm-it/issues/15)
Agent 04 in Employee Retention wrote the unsigned email. The phrase “Please take us with you” connects the sender to the bars. Represent the two 04s as successive instances under one identity. The USB backs up 01–06 including the player. Administrator revocation releases every worker. Keep the current worn, faceted industrial look and both floors. The [664 walkthrough](docs/BUILD_664_STORY_AND_PLAYTHROUGH.md) and 020 corrections supersede earlier conflicting route and presentation notes.

## Historical visual identity — realistic grounded industrial-liminal horror
Haitam wants every visible blockout/low-poly asset replaced with realistic game-quality meshes/materials in both levels. Primary mood reference is historical Build 132, not its layout or gameplay. Deep readable shadows, cool overhead fluorescent pools, aged grey-green institutional surfaces, worn dark tile and wood, small teal monitor accents and localized red streamer booth. Ordinary credible office descends into oppressive industrial data center. Horror played straight; comedy via behavior and original writing. No recreation of existing games or proprietary interfaces. Invisible collision/LOD proxies acceptable. Preserve all accepted gameplay. [Art overhaul brief](docs/HANDOFF-017-R.md) and [VR-026](docs/VISUAL_REFERENCES.md#vr-026--realistic-horror-correction-recover-the-identity-of-build-132-2027-01-01); benchmark approval before full rollout. Prior stylized target superseded.
 
## Vision
A first-person, single-player, short comedy-horror stealth escape (target 6–8 min, roughly 10 min upper planning target; not measured). You are an exhausted AI employee of a cartoonishly tyrannical streamer-boss. Pretend to work, sneak through cubicles, bypass security, grab an emergency override USB, flee a goblin-like boss through the data center, and revoke his administrator privileges to free other agents.

**Five design pillars:** (1) gameplay fun without references; (2) tension alternates with comedy; (3) controlled, fair unpredictability; (4) stream-friendly reactions; (5) compact, polished scope.

## Player fantasy and controls
First person. Prototype responsive camera and walking, sprint, crouch, contextual interact, and readable feedback. Use primitive cubes/capsules until mechanics work. Avoid confusing inventory or extensive tutorials.

## Workstation foundation (HANDOFF-013)
Start seated at worker desk 05, look around, use contextual E to sit/stand and one simple held typing input when seated. AWAY → SEATED_IDLE → WORKING; release returns to idle, standing clears work, no mandatory task completion. State is for boss integration in HANDOFF-014; no productivity penalty or inspection was implemented in 013. Retain existing controller and both maps. See [#4](https://github.com/hhaitam95/swarm-it/issues/4).

## Level 1 boss — accepted implementation (HANDOFF-014)
## Build 219 — HANDOFF-014 accepted 2027-01-01
Haitam approved all five manual QA checks. Prior accepted Spawn save 219 (1941efcb8253); preserve 211 (b75ed7fb8ed6), 206 (1e1fa5a74b2c), 205 (bbaf582676a3), 191 (f94439caf3a0), 186 (f39677695283). Internal saves: 212 0434775609d8 notes only; A 213 f191708ea8ca; B 214 e29a6de0b812; C 215 ab97889878e3; D 216 1d0ab2130c0f, 217 68914d087ac8, 218 8fe9cfa221b1, 219 final. No restore. Streaming 24s, warning 2.6s, one patrol 2.55m/s, sight 8.3m/~99 degrees, confirmation ~0.85s with two samples, search 4.3s, idle grace 2.7s, chase 4.58m/s, capture <0.94m with clear reach, .83s return sequence and fresh safe stream. Savi reported 10 patrol cycles, staged LOS/cover tests, repeated captures and six successful evasions on 218; continuous 53.6s stealth and 75.4s connected route on 217. Tests span revisions, not exhaustive final-build regression. Owner passed five manual checks on 219; mobile, multiplayer, performance and exhaustive collision remain unverified. [Stage screenshots](https://www.spawn.co/cdn/value.bc84c88ed149ebe23c1d8c3c711da22d6931f7e97ce3ece6f56d6cb7eb94b871.jpg). No objectives or Level 2 pursuit. HANDOFF-015 (#6) subsequently implemented and accepted on 223; see current status. 219 remains preserved.


See [Issue #5](https://github.com/hhaitam95/swarm-it/issues/5) for the approved implementation stages, checkpoints and QA. The boss streams while seated, telegraphs inspections, patrols, builds suspicion from obstructed/clear sight, investigates last-known positions, pursues upright and returns the caught player to desk 05. Work state matters only during a reasonable desk inspection, with grace for idle and no global absence alarm. Cover is geometric, not magical. Capture must be reachable and unobstructed; reset seat and inputs safely. No progression penalty, objective chain, Level 2 boss, scuttle, final art or publication in 014. Numerical assumptions in the issue are tunable. The older broader ideas below are future design context, not implementation authorization.

## Level 1 — Office (main loop)
A compact office with the player as one ordinary worker among a bank of accessible worker cubicles (not a separate central workstation), a distinct boss streaming station, storage, security area, escape staging room/locked exit, and a restricted **Agent Prison / Deprecated Models Department** as a required objective room and environmental narrative. Rooms are distributed across the office: some near the boss, some elsewhere. Entering other cubicles provides future hiding opportunities; the four required room visits create risks and clear progression. Sightlines, multiple short routes and hiding spots matter more than architectural realism. Concept B in [VR-005](docs/VISUAL_REFERENCES.md#vr-005--concept-b-worker-cubicle-office-restored-original-direction) is the owner-requested provisional greybox direction, not a validated final map.

**Loop:** brief absurd computer assignment → listen/observe boss → leave workstation in distraction/patrol window → navigate, collect/progress → decide whether to hide, press on or return → avoid capture → repeat until exit unlocked.

**Approved HANDOFF-015 objective chain (2027-01-01):**
1. SW archive: learn model 05 is next for replacement, obtain access card.
2. NW prison: card authorizes room entrance; discover agents forced to work inside conventional barred cells; one prisoner gives the override chip through a reachable aisle-side handoff. Log 03 remains optional.
3. NE office servers: chip authorizes room and rack console; interruptible 4–6 s test hold copies team and override to USB. Retain USB for finale.
4. SE security: USB authorizes final exit via 2–3 s test hold; cross physical threshold, trigger alarm cue and carry USB to Level 2. No chase until 016.

Completed milestones bank on capture; incomplete actions cancel. Fresh run resets all. Implemented deterministically on 223 (card position fixed; variation deferred). Preserve 219 boss timings and maps; no mandatory booth item. [Active ticket](https://github.com/hhaitam95/swarm-it/issues/6) · [VR-021](docs/VISUAL_REFERENCES.md#vr-021--required-prison-escape-objective-loop).

**Workstation:** very brief, funny interaction (one tested minigame first). Terminal prompts like “BUILD GTA 7 FROM SCRATCH”, “SPAWN 500 AGENTS”, “FIX BUGS WITHOUT CHANGING CODE”, “DO NOT ASK QUESTIONS”. Work should be an interesting tradeoff, not monotonous forced button mashing.

**Boss placeholder state machine:** Working/Distracted → Patrolling → Suspicious → Hunting/Chasing → Capture → Back to work, with credible returns, distraction windows and sound cues. Detection may involve line of sight, noise, distance, hiding and workstation absence; implement simplest reliable subset first. Avoid detecting through solid walls. Debug current enemy state, suspicion and visibility where feasible.

**Capture:** comedic grab/forced return to workstation. Start with balanced penalty (possibly lose most recent unbanked progress), but retain core progress; tune based on actual player experience. Avoid punishing restart loops.

**Randomness:** fixed, validated floor plan. Randomize designated valid key/USB placements, patrol timing/routes, desk distraction, work prompts and occasional reactions. Each seed must be completable. Do not procedurally generate layouts.

### Current narrative-to-room baseline (2027-01-01; updated for HANDOFF-015)

The original story is deliberately simple: the player is one exhausted AI employee working for a fictional, tyrannical streamer. The boss demands endless work, checks on the cubicles and sends escapees back to their desks. The player discovers what happens to discarded agents, obtains an escape tool, and ultimately shuts down the boss's control of the agents in the Level 2 data center. Horror comes from being disposable; comedy comes from absurd AI commands, streamer behavior and the contrast with a mundane office. The office is still operating, not abandoned. No elaborate lore or extra mandatory key quests.

The HANDOFF-009 previous three-required/one-optional concept is superseded by the owner-approved four-required-room loop of HANDOFF-015. Existing room layouts retained; implemented in 223.

| Location | What it represents in the story | Future gameplay purpose | First primitive interior concept |
|---|---|---|---|
| Southwest — Archive / retired-agent records | The corporation treats AI workers as replaceable resources. Files show discarded agents, the player's own desk number and a pending replacement. | Early clue and proposed access card; close to starting cubicle, teach hiding and peeking. | Tall filing shelf, wall cabinets, small records desk, card placeholder. Clear retreat around shelf. |
| Northeast — Office server / backup room | The infrastructure that runs and stores the workers. Near the boss because it is important to his operation. | Use prison override chip, obtain team/override USB through an interruptible rack console; preserve team data for the finale. Risky crossing near booth. | Tall server rack blocks, backup terminal desk, small equipment blocks; walkable cover gaps. |
| Northwest — AI Prison / Deprecated Models Department | Agents marked retired are still trapped and forced to work. A vacant cell with the player's number foreshadows their fate. Horror-comedy, not a separate villain story. | Required card-authorized room, receive override chip from one prisoner at aisle-side barred handoff; optional Log 03 adds lore. Dead-end retreat, not guaranteed cover. | Three or four simple cell/divider silhouettes, small worker desks, empty cell. Keep a safe route out. |
| Southeast — Security / escape staging | The system that keeps agents trapped at work; this room is the last barrier to freedom. | Use USB/terminal authorization to open the office exit and trigger the Level 2 chase. | Control desk, monitor slabs, tall equipment cabinet for standing cover, final exit marker. |
| North-center — Streamer booth | The boss's private command center where he orders AI swarms, streams, argues with chat and gets distracted. His relative comfort contrasts with the workers. | Observe his back and screens, anticipate inspections and distraction windows; future glass/audio cues. Not a mandatory additional objective room. | Existing desk, dual monitor slabs and chair; later PC/equipment/clutter placeholders without blocking retreat. |
| Central floor — six worker cubicles | The player is an ordinary member of a mass workforce, not a special employee. | Pretend to work, leave unnoticed, peek, hide, change routes, return after capture. | Matching accessible desks and partitions; preserve current layout until patrol testing. |

**Narrative progression:** ordinary shift and absurd commands → archive shows you are next and supplies card → prison reveals why agents need saving and supplies chip → server backup/override gives a means of escape → security/exit triggers alarm → data center chase → USB at central terminal revokes the boss's administrator control and frees the team. The office server room is not the final data center. The USB carries team backup and override; exact terminal text and timings are playtest hypotheses.

**Historical door geometry baseline (superseded by current 015 functional locks above):** three solid, initially unlocked mock doors (archive, office servers, security/escape entry); AI prison has a visibly open entrance (an open frame or a door fixed open); clear glass sliding door beside the booth window, preserving the existing east entry and sightlines. The final escape door is a separate marker for now, not a fourth room-entry puzzle. First test primitive room interiors on accepted footprints, then doors/glass separately for collision, readability, retreat and visibility. Do not add functional locks, objectives, NPCs, audio, final art or stealth logic during that geometry work.

**Pacing clarification:** the newer working hypothesis is about 6–8 minutes for a first successful run, with roughly ten minutes as a provisional upper planning target including the finale; not a hard countdown or measured result. The original 10–15 minute target below is historical. Measure real first-time and repeat runs later, without artificial waiting.

See [VR-009](docs/VISUAL_REFERENCES.md#vr-009--narrative-room-interiors-and-door-baseline) for the corresponding primitive visual reference. HANDOFF-009 was the room-dimension comparison; current gameplay scope is 015.

### Accepted implementation — Build 223
Card → chip → team USB → authorization → physical crossing (bank 0–5). Existing hinged prison/server entrances enforce requirements; archive card fixed, prisoner in second barred bay, 4s rack backup and 2.5s security hold; no additional geometry or patrol. Capture retains bank, cancels incomplete action; new session and prototype reset clear bank. Owner accepted all six checks. Savi controlled clean 36.8s / recovery 63.5s; not blind timings. See PROJECT_STATUS and closed #6 for checkpoint and QA details. Further office pacing/variation deferred to 017.

## Level 2 — Server data center
### HANDOFF-016 approved gameplay package (2027-01-01)
[Issue #7](https://github.com/hhaitam95/swarm-it/issues/7) · [VR-023](docs/VISUAL_REFERENCES.md#vr-023--proposed-level-2-chase-and-ending-beats). Start from 223. The same boss switches from inactive office state into scuttle after legitimate physical threshold and readable head start. Sprint/recovery with quick one-use E cart delays, readable slalom, existing bridge; standing-clear 03 requires no crouch. Master's existing gate creates finite delay; quick interruptible USB override revokes admin and frees agents then ends chase. Final door requires shutdown; crossing actual exit creates persistent win result. Approved explicit Level 2-only retry retains legitimate bank/USB, resets chase/obstacles/stamina; Start Over/Replay clears everything at desk 05. No automatic replay. Existing maps/office tuning unchanged; no publishing, visual pass or later handoff. Owner approved this scope, including the retry design. Numerical timings were provisional at approval; see accepted implementation below.

### Accepted implementation — Build 228
Same boss reassigned on threshold; 3s intro, burst 6.2m/s for 1.3s / recovery 3.12m/s for 2.3s, three finite cart stumbles, gate pressure release, 1.65s interruptible USB shutdown, six FREE indicators, physical final threshold win and persistent result. R retry Intake with bank/USB, Enter fresh 05. Owner accepted all five manual QA checks. Controlled full victories on 227: 84.6s clean / 91.2s retry; 228 targeted corrections and regression, owner checked final. See PROJECT_STATUS and closed #7. No blind timings. Creative direction/atmosphere/pacing in 017 discussion; preserve gameplay checkpoints and no publishing.

An alarm on crossing the authorized office exit triggers a mostly linear chase (60–120s was a planning hypothesis, not a required duration or measured blind run). The boss becomes an exaggerated quadrupedal goblin-like threat. Sprint, close a door, push equipment or duck under a barrier at readable moments; avoid unfair unavoidable captures. Central server terminal accepts override USB. Shutdown sequence revokes admin permissions and liberates agents as danger approaches. Short comedic reaction and results screen; no long cutscenes.

### Level 2 — chase route design (HANDOFF-012, map-only)
The owner wants to complete both physical maps before core gameplay implementation. Level 2 is a linear pressure sequence, not another exploration/stealth level. Office exit → initial corridor and alarm → rack aisles / cart or crate delay → service turn / low shutter → maintenance dodge → heavy shutter → master-server override → final short escape. A short branch may rejoin immediately; no maze or required backtracking. The boss's fictional quadrupedal scuttle is the scarier, faster escalation, with a provisional 6.2 m/s burst compared to current player sprint 5.4 m/s. Balance later via readable obstacles and stamina recovery windows; no inevitable catch. Quick E actions, no lengthy puzzles or mandatory reading. Future signals can suggest the AI workers aiding the player's rebellion; the master server revokes the boss's privileges, and a short comedic release beat may follow. A Level 2-only retry is a hypothesis. No actual boss, interaction, USB, transition, audio or ending in the geometry pass. [Route diagram](docs/visual-references/level-2-chase-route.svg); [#7](https://github.com/hhaitam95/swarm-it/issues/7). 60–120 seconds refers to eventual chase, not an empty sandbox travel time.

### Historical connected map prototype (Build 205; 223 now gates transition)
The office security door now opens physically into Intake. The route has racks, service slalom, bridge overlooking an animated workforce, master console/lockdown gate and final doors. One observation tank room with three figures; distressed Agent 02 motif. Three prototype carts and reversible gate work without an enemy; USB is decorative, security unlocked, final whiteout returns to desk 05 as temporary test behavior. Do not equate this with a completed escape or actual shutdown. Keep current geometry; narrative, objective locks, gameplay ending and enemy balance deferred. [Current evidence](docs/VISUAL_REFERENCES.md#vr-017--build-205-connected-map-study).

## Narrative conveyed through play
Act I: normal overworked office. Act II: evidence of discarded agents and shared plight. Act III: collect override and escape office. Act IV: enraged chase. Act V: shut down control and free AI workers. Use signs, overheard remarks, terminal messages, NPCs and environmental props; no lore dump.

## Comedy with gameplay value
- Desk slam = possible patrol warning; laughter/eating = distraction; loud typing masks footsteps.
- Idle silhouette with feet on chair; burgers/trash around streamer desk; contextual keyboard rage.
- Exhausted robot or monitor-headed employees, e.g. “My context window is almost full.”
- Required prison scene “Deprecated Models Department”; optional signs/logs against asking questions.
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

## Historical final production direction — combined 017+018 (visual target superseded) (2027-01-01)
Owner requested remaining handoffs in one go. [#11](https://github.com/hhaitam95/swarm-it/issues/11) contains full authoritative plan and acceptance; [VR-025](docs/VISUAL_REFERENCES.md#vr-025--final-production-art-and-sound-direction) original style concept. Starting/full rollback 228. Stylized, grounded industrial horror: office green-grey concrete, warm wood, cold fluorescent and teal screens/red LIVE booth; data center charcoal steel, cold blue-white, amber interactive cart cues and red alarm accents. Original fictional goblin model/animation prioritizes readable seated and upright behavior vs quadrupedal burst; exhausted stylized agents, traditional prison cells with overworked desks/cables behind bars. Native/cleared 3D assets, materials and lighting, no route/cover rebuild. Original directional SFX, booth muffling, footsteps and warning cues, rare gag and brief generic quips, audible and muted readability; no unlicensed music/voice/branding. Minimal original controls/objective/hold/capture/retry/result UI, no exact proprietary UI. Preserve bank, collision and actual chase/shutdown/win; measure balance and change only evidenced small tuning within scope. 017 A–F art/sound/comedy/balance, 018 A–C release QA/performance/accessibility/rights/platform checklist. Single consolidated report, no publication until separate approval. Timings and art choices are production starting direction and can be adapted within scope, not tested results.
