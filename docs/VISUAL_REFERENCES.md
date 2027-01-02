# Visual reference board — SWARM IT!
**Purpose:** Shared visual language for Haitam, ChatGPT and Savi. Inspiration only, not a final design, implementation ticket, or asset license. No current handoff advances because of a reference.

## Current development priority: Chapter 1 opening
[HANDOFF-020-C1](HANDOFF-020-C1.md) / #16; see VR-027 below. Reported Build 673 preserved, acceptance pending. Earlier visual references historical or additional context, not authorization.

## Reference library
| ID | Stage | Reference (click to view) | What to take from it | What NOT to copy |
|---|---|---|---|---|
| VR-001 | E02 — greybox | [Office blockout, Leni Krsova](https://lkrsova.github.io/blog/leveldesign-resources) · [View image](https://lkrsova.github.io/images/posts/blockout.png) | Primitive geometry, clear scale, circulation and iteration without final art. | Exact layout, asset models or existing game levels. Not for E01-R. |
| VR-002 | E07 — office mood | [Liminal office imagery, rawpixel collection](https://www.rawpixel.com/search/liminal%20space) · [View image](https://images.rawpixel.com/image_social_landscape/cHJpdmF0ZS9sci9pbWFnZXMvd2Vic2l0ZS8yMDIzLTEyL3dvcmxkZmFjZXNsYWJfcGhvdG9fb2Zfb2ZmaWNlX3NwYWNlX29sZF9mYXNoaW9uX2N1YmljbGVzX2xpbWluYV81ZmEwMmJjMS0xMmJmLTQyMTgtYTI2OC04NzE1ZjNkZTM3ODZfMS5qcGc.jpg) | Repetitive cubicles, fluorescent lights, uneasy quiet, mundane corporate atmosphere. | Exact artwork or textures; don't make gameplay unreadably dark. |
| VR-003 | E05/E07 — data center | [Server corridor, BlueCap](https://bluecap.au/magnetic-drone-aerial-uav-survey-mapping/) · [View image](https://ik.imagekit.io/tobjcskd6/bluecap-au/services/magnetic/bluecap-survey-portal-datacentre.png) | Symmetric rack rows, industrial surfaces, readable corridor silhouettes and cool indicator lights. Later explore red emergency lighting during chase. | Exact location/layout, logos, or photo as a texture. |

These are newly sourced examples of the previously discussed visual direction, not claimed to be the exact images previously shown in chat. No external image files are uploaded to the repository. Links may change and access by Savi has not yet been tested.

## VR-004 — Office layout concept A (original schematic, 2027-01-01)
**Status: historical concept, tested in Build 140 but design superseded by owner feedback. See VR-005.** Preserve Build 139 as rollback. This is a conceptual arrangement inside the existing 18 × 18 m shell; not a measured floor plan or final geometry.

```text
               NORTH / BOSS END
┌─────────────────────────────────────┐
│ STORAGE       BOSS       SECURITY   │
│ (USB)       STREAM DESK   TERMINAL  │
│                              EXIT → │
│                                     │
│   ┌───────┐       ┌───────┐         │
│   │ POD A │       │ POD B │         │
│   └───────┘       └───────┘         │
│         CROSS AISLE                 │
│   ┌───────┐       ┌───────┐         │
│   │ POD C │       │ POD D │         │
│   └───────┘       └───────┘         │
│                                     │
│          PLAYER WORKSTATION         │
└─────────────────────────────────────┘
               SOUTH / START
```

- Central aisle is the direct, potentially exposed route; clear left and right perimeter aisles offer alternatives. Cross aisle lets players change routes. Cubicle pods are future cover, not solid sealed rooms; entrances and sightlines to be tested.
- Boss station at far end creates a visible landmark; player begins at the opposite end. Storage on left and terminal/exit on right encourage crossing the room. Future card near the boss desk is a hypothesis, not a placed object.
- Sizes provisional: preserve the 18 × 18 m shell; aim for roughly 1.5–2 m clear main routes when placing blocks, adjust after first-person playtest. Exit is a future marker only, not a hole in the perimeter wall. Do not add rooms, furnishings, gameplay, NPCs, art, or doors now.
- Owner requested seeing the layout in game before approving it. #14 tests two workstation boxes, four solid pod-size masses and nonblocking zone markers together so the circulation can actually be assessed. No detailed cubicles or gameplay. Dimensions and placements are provisional; #3 broader layout stays pending.

### VR-004A — Actual Build 140 massing (Savi report)
- [First-person screenshot](https://www.spawn.co/cdn/value.ed3906665aa1ef9d92e6fc941e20446ccb951c91425c74829aa9247fbc1f0e49.jpg) · [North-up overhead screenshot](https://www.spawn.co/cdn/value.029c06ebf1677db2019b01530305a456114a9f2bd2748fd52d303154b8a0ab86.jpg) (test camera only).
- As built: stations x=0, z=±6.5; pod centers x=±3.6, z=±2.35 (0.25 m outward from proposal); pods 3.2 × 2.6 × 1.5 m. Clear/usable center 4/3.5 m, sides 3.8/3.3 m, cross 2.1/1.6 m. [Full reported dimensions and QA](https://github.com/hhaitam95/swarm-it/issues/14). Screenshots supplied by Savi; not independently verified. Not approved final map or art.

## VR-005 — Concept B: worker-cubicle office (restored original direction)
**Status: Haitam requested this revision after seeing Build 140; provisional greybox only.** Reconstructed from the two screenshots of ChatGPT's earlier Level 1 sandbox proposal that Haitam supplied on 2027-01-01. This supersedes VR-004 as the active design direction; not a measured floor plan.

```text
                   NORTH / BOSS END
┌──────────────────────────────────────────────┐
│  AGENT PRISON  │  BOSS STATION  │  STORAGE   │
│   (narrative)  │  (own office)  │ (objective)│
│     opening    │  open frontage │  opening   │
│ ─────────────── front cross aisle ────────── │
│    ┌────────┐                   ┌────────┐   │
│    │ desk  │     MAIN AISLE    │ desk  │   │
│    │ cub 1 │                   │ cub 2 │   │
│    └ open ─┘                   └ open ─┘   │
│             ← cross / side paths →          │
│    ┌────────┐                   ┌────────┐   │
│    │ desk  │                   │ desk  │   │
│    │ cub 3 │                   │ cub 4 │   │
│    └ open ─┘                   └ open ─┘   │
│             ← cross / side paths →          │
│    ┌────────┐                   ┌────────┐   │
│    │ desk  │                   │ desk  │   │
│    │ PLAYER │                   │ cub 6 │   │
│    └ open ─┘                   └ open ─┘   │
│             SOUTH CROSS AISLE               │
│  SECURITY ROOM     circulation    EXIT ROOM │
│    (terminal)                    (future exit)│
└──────────────────────────────────────────────┘
```

- Six accessible, ordinary U-shaped worker cubicles in two banks of three. Each contains the same simple desk block and space for the player to enter, stand and turn behind partitions. Player spawns inside the southwest cubicle like any other worker, facing its desk; not a separate central station. No NPCs, chair interaction or special player furniture yet.
- Boss station in north-center, visually distinct, with open frontage toward office. Agent Prison / Deprecated Models narrative room on northwest; storage objective room on northeast. Security area/room southwest and final escape staging room southeast. Separate areas with actual open entrances and walkable interiors; no locked doors, active terminal, items, or exit transition during this greybox test.
- Center aisle (future exposed patrol), side and cross paths plus enterable cubicles (future hiding options). Avoid solid masses posing as cubicles. Partitions around 1.6–1.8 m as a provisional test; no actual detection/hiding rules yet. Main routes and entrances should allow comfortable walking, target ~1.5 m usable clearance for major routes where feasible; avoid squeeze points or unreachable interiors.
- Retain 18 × 18 m shell first; dimensions adjustable within it. If the planned areas cannot fit comfortably, report a measured alternative footprint before resizing. No forced compression, exterior openings, ceiling, art or gameplay. Geometry only; actual placement and sizes reported after testing.
- Future objective path: ordinary worker leaves desk while boss distracted, explores other cubicles and rooms, collects card/USB, reaches security terminal, then escape room. Agent Prison is optional narrative, not a mandatory fetch quest. Exact locations, mechanics and difficulty remain untested.

## Reference concepts to develop later (descriptive, not sourced images)
- Streaming station: dual monitors, boom mic, PC, chair, warm/red accent, burger wrappers and clutter; readable boss silhouette.
- Boss: stylized long-limbed fictional streamer caricature, normal work/patrol posture, exaggerated scuttle only for climactic escalation.
- AI employees: simple monitor-headed exhausted office workers; optional deprecated-agent room with discarded equipment.
- Final atmosphere: oppressive but navigable corporate office rather than an abandoned asylum. Distinct chase lighting and clear interaction cues.
- Build 132 screenshots and poses: historical experimental references only; not approved art. Do not copy clips or uploads into public GitHub without permission.

## Update rule
When ChatGPT shows relevant visual references in project responses, append a related reference entry here (or link directly from the relevant ticket), with the visual source URL/image link if verifiable, intended mood or gameplay detail, phase and status. Original sketches may be added when explicitly requested and suitable for public sharing. If an exact displayed image is not accessible, label the description or replacement as such rather than invent a URL.

Savi should read the relevant reference entries for the approved phase, and use them to understand intended direction only. Never copy an existing game's asset or level, assume a reference grants commercial rights, or add visual polish before gameplay validation. Keep third-party assets and downloaded recordings out of the public repo; link to legitimate source pages for inspiration.

## VR-006 — Boss streaming booth refinement (owner feedback, 2027-01-01)
Proposed local correction to Build 141, not implementation authorization. Preserve six cubicles and four rooms. Boss sits facing north toward two monitors, back toward workers to south. Restore original prototype's ON AIR frontage: partial wall with viewing opening and accessible side entrance; exact dimensions provisional. Player should see boss's back and screen faces from office and approach behind him. Greybox only: desk, monitor slabs, seat marker, frontage and opening; no boss AI, lighting, actual chat or final assets. Check sightlines from main aisle and access without narrowing primary routes. Keep 141 as rollback. Defer alternate cubicle rotation until stealth testing.

```text
NORTH
+-----------------------+
|   CHAT    AI SCREEN   |
|       DESK            |
|       ^ boss          |
|       back            |
|                       |
|-- ON AIR / window --  | <- side entry
+-----------------------+
SOUTH / WORKER AISLE
```
Visual inspiration shown in chat: rear-view dual-monitor gaming setup and industrial observation booth with viewing window. Exact search images not accessible for repository linking; descriptions only, no external assets copied. Original Build 132 booth is a historical visual reference, not approved art.

Owner refinement: prefer LIVE over ON AIR for future streaming signage; defer to art phase. HANDOFF-007 tests booth geometry only.

## VR-007 — Local booth depth comparison (HANDOFF-008)
**Status:** owner approved reversible geometry test only, 2027-01-01. Build 142 is the control. See #14 active revision. Do not enlarge other office geometry.

```text
             BUILD 142                 PROPOSED
NORTH      +------------+             +------------+  z=-10.50
           |  monitors  |             |  monitors  |
 z=-9.00   |  desk/seat |             |  desk/seat |
           | rear 0.66m |             |            |
           | usable     |             | rear 2.16m |
           +==window==  +             +==window==  +  z=-6.60
             east entry                  east entry
SOUTH        SAME AISLE                  SAME AISLE
           6 x 2.4m bay                6 x 3.9m bay
```
Rear usable clearance is an estimate; compare matched screenshots and measure. Only x=−3 to +3 north section extends. Window/entry remain fixed; no new visible decoration. The other four rooms and worker cubicles remain where they are. [Control aisle](https://www.spawn.co/cdn/value.d233531175e1ff86dd1c6d34e5836606f61ff3789fce12429b0f44a93f95b313.jpg) · [Window](https://www.spawn.co/cdn/value.c3f9f08286914cb9d5c3e73b3363a5eb6d7f19dda89cef5ae286ab8703afefab.jpg) · [Behind seat](https://www.spawn.co/cdn/value.733c93fd91d4242663998b4e2a54383d0cab73c465fd763c6172107274e9cbe5.jpg) · [Overhead](https://www.spawn.co/cdn/value.74b87c89b3b2c9596df48abb5c87c76ae935c83ada61a6d540e313f53c0327f0.jpg).

### Future reference direction — descriptions only (not active scope)
- Streamer's personal room: messy dual-monitor gaming setup, rolling chair, trash and gear; contrast with bleak worker area. Clear studio-style observation window and glass sliding door along frontage; LIVE header. Preserve back-of-boss and screen sightlines. No exact displayed search-image links available; record descriptions, not substitute URLs or copyrighted assets.
- Office route concept: storage near booth (USB), security opposite corner, escape staging across office; Agent Prison optional narrative risk. Three required room stops only as proposed; access-card placement unresolved. Keep all four rooms until objective testing.
- Concealment references: office cubicle partitions for line-of-sight breaks, crouch under desks (requires future accessible geometry), storage shelving/boxes for room concealment. None implemented. Test one predictable patrol first, then consider middle west cubicle opening variant only if needed.

## VR-008 — Four corner rooms (approved comparison, not final dimensions)
## ACTIVE REVISION — HANDOFF-009: four corner rooms and concealment geometry comparison
Owner approved moving forward 2027-01-01. Baseline/rollback Build 143 (0fee45172c53), Spawn 7 space 12, reported unchanged during Savi design discussion. Preserve 143 and 142. Full HANDOFF-008 QA report not yet received; verify baseline before editing. Booth 6 × 3.9 m per Savi, preserve unchanged.
- SW archive (future access card), NE office server room (future USB backup), NW AI prison (optional story, no required key), SE combined security/exit. Future objective route archive → servers → security/exit; finale later. Approximate ten-minute upper target for first successful run including finale, not a timer.
- A: current inside widths 5.88 m, south depths 1.88 m, north 2.28 m. Add one distinct primitive cover arrangement per room: archive filing shelf, server rack, prison divider, security station with standing-height solid cover. B: same props and relative placement, extend each room outward 1.50 m (south 3.38 m, north 3.78 m). Keep A and B as separately recoverable comparisons. No permanent selection until owner QA. Keep all openings 1.80 m clear, 1.30 m usable. Preserve six cubicles, booth, center/side/cross aisles, spawn, controller and lighting. No global rectangular bounds expansion; match local floor/walls/collision union, solid booth separation, no gaps or exterior routes. Stop if unsafe.
- Verify entrances both directions, floor seams, return corners, booth separation, aisle sightline, spawn, collisions and fresh/live B/P/E isolation. Check geometric standing-eye concealment from aisle and threshold, peek/retreat and both ends where loop intended. Report actual clearances, matched overhead and eye-level screenshots, start/A/B/rollback versions and limitations. No claim of enemy detection or actual hiding.
- Owner QA: unbriefed room recognition and hiding choices before explaining intended route (owner already knows assignments, so not truly blind); time same walking route A/B with and without optional prison, separate voluntary stops and awkward turns. Do not extrapolate full run duration. Choose smallest workable footprint per room after review. Stop for owner decision.
- No doors, glass, AI, crouch, tasks, interactions, inventory, prompts, audio, final art, publishing or #3. No new gameplay. 
Evidence: Savi's design discussion reports Build 143 and booth dimensions, not a new playtest or complete HANDOFF-008 QA. [Aisle](https://www.spawn.co/cdn/value.64a07445a103e6e76d484ae7e3d8eecf448cba1ba81939d948727576d2a6b69e.jpeg) · [142/143 overhead](https://www.spawn.co/cdn/value.fad430dc2712219af4a7039cf7b19027db8a2dd7b5bfc0127c67943586ad13a8.jpg). Not independently verified.

Visual inspiration from chat (descriptions only, exact source URLs unavailable): corporate archive filing cabinets, dark office server racks, dystopian AI cells, security monitors and exit. Distinct primitive silhouettes only. Prior VR-005 room assignments superseded by this proposal. No external assets copied.

## VR-009 — Narrative room interiors and door baseline

**Status:** ChatGPT initial design ideas recorded at Haitam's request, 2027-01-01. For future interior/door playtests, not an active implementation instruction. HANDOFF-009 dimension comparison remains unchanged. See [GAME_DESIGN.md](../GAME_DESIGN.md#current-narrative-to-room-baseline-2027-01-01-provisional) for the narrative and future objective chain. This original conceptual diagram is not to scale and is not new approved geometry.

```text
                               NORTH
+------------------+---------------------+------------------+
| AI PRISON        | STREAMER BOOTH       | OFFICE SERVERS   |
| cells / desks    | dual screens / desk  | racks / terminal |
| empty cell       | chair (faces north)  | USB placeholder  |
| open entrance    | window / glass slide | solid door       |
+------------------+---------------------+------------------+
                      NORTH CROSS AISLE
       Side aisle    [cub 1]  |  [cub 2]    Side aisle
                     [cub 3]  |  [cub 4]
                     [PLAYER] |  [cub 6]
                          MAIN AISLE
                      SOUTH CROSS AISLE
+------------------+                     +------------------+
| ARCHIVE          |                     | SECURITY / EXIT  |
| files / shelf    |                     | control desk     |
| card placeholder |                     | cover / exit     |
| solid door       |                     | solid entry door |
+------------------+                     +------------------+

Required route: player -> archive -> office servers -> security/exit.
Optional: AI prison. Level 2 begins after the future final escape door.
```

| Room | Silhouette / primitive reference | Mood or narrative cue (later) |
|---|---|---|
| Archive | Tall filing cabinets, one solid freestanding file shelf, records desk | Bureaucratic records of terminated/replaced agents; your record is next. |
| Office servers | Rectangular full-height rack blocks, backup terminal, equipment blocks | Active computer infrastructure, not an abandoned storage closet; USB/backup. |
| AI prison | Cell dividers, small desks, one empty cell, permanently open threshold | Deprecated agents still being forced to work. Optional eerie discovery. |
| Security/exit | Control desk, monitor slabs, tall cabinet, exit marker | Controlled access and last obstacle to escape. |
| Streamer booth | Existing desk, dual monitors, seat facing away, later gear blocks; clear window and sliding door | Streamer's personal command center with chat and assistant screens; future LIVE sign and audio cues. |

Visual references shown in chat: office file archive, server rack room, dystopian holding cells, security control station and dual-monitor streaming studio. Exact image URLs were not retained, so these descriptions and the original schematic are recorded instead; no external images or assets are copied. Use primitive silhouettes, not decorative detail, to test whether players can identify rooms and find cover. Test doors in a separate approved step after room geometry/interior review; maintain clear sightlines and retreat paths.

## VR-010 — Function-driven room layouts (design hypotheses after Build 146)
**Discussion only; no implementation authorization.** Owner asked how story, room layout and interaction should shape gameplay. Keep accepted dimensions for first interior test, reduce prop count before resizing. See #14 final HANDOFF-009 evidence. Each room should have one distinct purpose and one optional cover choice; no requirement that every room be a safe hiding place.
- **NW prison: disturbing optional reveal.** Compact detention/work area, not a walkable maze of cells. Preserve existing opaque divider/bar assembly; represent two or three narrow agent stations behind bars along a wall (fewer if needed), future occupants still forced to type and a vacant station with player's ID. First-person reveal through bars, peek from existing panel, retreat by either end. Later optional overheard line/hint, but no required rescue, collectible or lock. Keep 0.52 m usable rear strip entirely empty. For primitive pass use simple silhouettes only, no NPCs.
- **SW archive: learn the threat and get access.** Wall bank of file cabinets, small records surface/access-card marker at accessible end, existing freestanding shelf as cover. Future record shows worker's replacement/deprecation; brief readable clue, not long search or reading. Teach peek/retreat near home; avoid crowding 0.98 m narrow end.
- **NE servers: tense required backup.** Existing rack as solid concealment, slim wall-side rack/equipment silhouettes, accessible backup terminal/USB marker near a rack end. Future short interruptible backup choice (only if fun), peek to assess booth/patrol before leaving. Leave both existing ends open and 1.09 m usable rear strip unobstructed; no obligatory blind squeeze.
- **SE security/exit: last exposed commitment.** A compact control station with terminal accessible from entry-side/inner approach, unmistakable exit marker beyond it; existing tall cover, no extra cabinet at 0.89 m outside end. Later authorization unlocks exit and triggers chase, no extra item or prolonged lock puzzle. Make exit easy to read and reach, not hide behind clutter.
- **Booth: forbidden observation space.** Preserve screen/back-of-seat sightline and retreat; small gear only near desk/walls, not behind seat. Later observe streamer arguing with chat, timing a departure; optional temptation, no required theft from boss.
- Narrative arc: work → discover your replacement in archive → obtain means to free team from servers → optional prison gives personal reason to rescue all agents → security/exit → data center finale. Actual story text, NPCs, objective logic and audio are later-phase concepts. First furnishing test is static primitives only. If movement feels bad after trimming props, propose a measured local change for owner's separate decision, not a global enlargement.


## VR-011 — Original SVG layout reference library

Reconstructed from the chat concepts for Savi. These are illustrative, not measured Build 146 plans or new implementation authorization. Follow actual accepted dimensions and HANDOFF-010 constraints; reduce props before changing geometry. Cell markers represent future narrative only. Booth glass and doors remain deferred. The server diagram preserves the supplied visual arrangement. SVG source is readable even if image rendering is unavailable.

### Overall office

![Overall office](visual-references/office-layout.svg)

[SVG source](visual-references/office-layout.svg)

### NW AI prison

![NW AI prison](visual-references/ai-prison.svg)

[SVG source](visual-references/ai-prison.svg)

### SW archive

![SW archive](visual-references/archive.svg)

[SVG source](visual-references/archive.svg)

### NE office servers

![NE office servers](visual-references/server-room.svg)

[SVG source](visual-references/server-room.svg)

### SE security / exit

![SE security / exit](visual-references/security-exit.svg)

[SVG source](visual-references/security-exit.svg)

### Streamer booth

![Streamer booth](visual-references/streamer-booth.svg)

[SVG source](visual-references/streamer-booth.svg)

For future original visual references, retain standalone SVG files where applicable, embed them here, and record design purpose, approval status and related handoff. Do not copy external assets without permission.

## VR-012 — Jail-cell and rack-console concepts after Build 150
**Owner approved the NW enlargement and NE console correction on 2027-01-01 for HANDOFF-010-R.** Implementation scope is controlled by active Issue #14; detailed narrative and art remain deferred. Owner asked for a normal sheriff-style jail and a server room that is not another right-hand desk layout. This supersedes previous prison/server visual concepts only if approved. Preserve Build 150 as immediate checkpoint; no unrelated edits.
![Prison and servers revision concept](visual-references/prison-server-revision.svg)

[SVG source](visual-references/prison-server-revision.svg)
- Prison: three conventional cells side-by-side along rear wall with individual barred fronts and solid separating partitions, open shared aisle, no second central divider, no glass boxes. Simple bunk and tiny work surface in each; two future occupied cells and one empty vacancy for player. Primitive silhouettes only in greybox; no active doors or NPCs. Optional observation/story, no required object. Future fictional satirical offenses: asked a clarifying question, used too many tokens, pending transfer (your ID). Horror through forced working and reserved vacancy; comedy through corporate absurdity. Avoid generic torture visuals or long exposition.
- NW depth 2.28 m too shallow for ~1.65 m cell depth + shared ~2.0 m physical corridor and ~0.1 m barred frontage. Proposed reversible local NW extension to 3.78 m, previously compared as footprint in 145; preserve other rooms, booth, entry, circulation and containment. Actual usable corridor target ~1.5 m, measure and adjust cell depth/number before expansion beyond proposed footprint. Explicitly approved for HANDOFF-010-R; no additional expansion authorized. Verify floor/wall seams, booth separation, collision and retreat. No actual gate mechanisms.
- Servers: replace right-hand desk with rack-integrated console (monitor/USB marker recessed or flush on entrance-facing end/face of existing island, choose accessible position, facing room rather than another wall desk). Keep rack bank/cover and both ends; no protrusion into measured rear strip or other routes, no new functional interactions. Server identity should be technical and industrial, archive remains office-like. If flush position cannot work, use compact standing terminal where clear without altering room footprint.
- Archive, security and booth remain as Build 150 for this proposal. Security exit marker readability and narrow bypass are later playtest considerations, no unsolicited edits. Narrative identifiers, dialogue, objectives, NPCs and doors remain later work.

### Owner refinement — ordinary jail, endless prompting (future narrative/art)
Haitam wants recognizable non-futuristic sheriff-style cells: conventional bars, solid walls, plain desks and work screens. The AI twist is the workload, not the architecture. Inside, agents are visibly exhausted, vacant and still typing compulsively under an exaggerated workload ("10,000×" as a satirical display, not a balance mechanic). Thick cables/connectors from their workstations or stylized robotic agents lead to a shared rack/master server, visually suggesting relentless prompts and the boss's control. Keep the system contained inside the cell/rear wall; do not obstruct corridor or make it a required gameplay/damage mechanic. Future screen comedy candidates: QUEUE: 10,000, CONCURRENCY: MAX, BREAK REQUEST DENIED, RETRY UNTIL COMPLETE. The quiet empty player cell, contrasting with relentless activity in occupied cells, foreshadows the player's fate. Horror through repetition, posture, robotic work and environmental sound rather than gore; no need to have a separate futuristic prison system. Save motion, cables, worker models, text, sound and narrative interactions for later approved phases; for current greybox only normal cell silhouettes, desk/workstation blocks and clear corridor. This is a future narrative refinement, not authorization for cables, character art, audio or gameplay. NW extension and server correction are approved separately under HANDOFF-010-R.

## HANDOFF-010-R — ACCEPTED (2027-01-01)
Haitam explicitly approved Build 151 (53570e502386), space 12, after all seven manual QA checks passed: jail recognition, cell scale, vacancy distinction, corridor comfort, rack terminal, rack circulation and unchanged office. Start/immediate rollback 150 (69286ada6a93); 146 and earlier comparisons retained. NW 5.88 × 3.78 m, three 1.88 × 1.65 m cells, static bars, bunks and workstations; shared aisle 2.03 m physical / 1.53 m usable, no hiding loop. NE rack-integrated static terminal, unchanged inner/outer/rear usable widths 1.22/1.34/1.09 m. Savi reports fresh/live isolation, 46-leg continuous route 56.13 s, 22 collision probes, floor seam and static sightline checks passed. No actual AI, crouch, mobile, objective or chase validation. Evidence: [rooms](https://www.spawn.co/cdn/value.f3eacee973dad2b77dbbdbc0e5db2eac4fe37f63d4738e5062240805f63f5655.jpg), [plans](https://www.spawn.co/cdn/value.fb67a69ae03e5234dcbe3a313d146b4cb01070a73acb69260771c2ac3a7c95b7.jpg), [comparison](https://www.spawn.co/cdn/value.a7ec1d07a45e757ccc297309400a2e19b1de36f1653c926019294d3ff96477a2.jpg). Evidence supplied by Savi; ChatGPT has not independently playtested. Build 151 is accepted furnished baseline. HANDOFF-011 doors/glass discussion only, not authorized. No new Spawn work or publishing.

## VR-013 — Doors and glass
Owner approved HANDOFF-011. Reconstructed chat schematic with light background; not measured geometry.

![Door arrangement](visual-references/doors-glass.svg)

[SVG source](visual-references/doors-glass.svg)

Visual inspiration descriptions: ordinary solid commercial office door, industrial metal server access door, reinforced security door, conventional jail open entrance, transparent sliding studio door and observation window. Exact earlier search image URLs unavailable; no external assets copied. E toggles doors, smooth opening/closing and safe collision; final exit remains static. Future audio, locks and detection deferred.

## VR-014 — Build 171 current evidence
## Build 171 — Savi report, 2027-01-01 (reviewed summary)
Candidate only; original 011 delivery 163 (285b886458b5) superseded by direct owner playtest revisions. 151 retained. 152 failed collision integration; 153 corrected; 160 (db9cab4e6e76) doors/sign before log/movement; 163 before four cells; 165 (e9f7216d9f08) four cells; 166 bf066e12e198 / 167 d5fd9dbac3e1 / 168 006786406a9f library; 169 03f4544e1117 / 170 724963edeccd / 171 2eca89e5502c control room. 164 not gameplay change. No rollback or publishing.
- Five unlocked E doors, reach 1.60m, matching solid office leaves 1.342m physical/.842 usable; SW east return (-3.06,+7.93) 90°/.66s; NE (+4.32,-6.66), SE (+7.29,+7.06), NW (-5.13,-6.66) 180°/.87s. NW restricted sign, not open entrance; booth (+2.10,-6.63) glass slider west .68s, 1.80/1.30m, fixed glass 3×1.25m. Exit (+4.01,+10.50) sealed. No auto close; obstructed close refusal/reopen, no push reported. Security swing margin ~.09m.
- WASD/mouse, jog 3.75m/s, Shift sprint 5.40, Alt walk 2.15, C/Ctrl crouch 1.35; eye 1.60→.84m; four sprint seconds, .60s delay, five seconds refill, release Shift and 30% recovery after exhaustion. Local state; simulated danger only.
- NW 9.72×3.78m, four 2.34m cells, 1.53m usable shared corridor, far gate .71m usable; three blocked fronts, one open. Bunks, workstations, ruined station and optional E Log 03 at far desk. Log: 173:41:06 active, 4092 rest requests, zero breaks; 02 offline 416 days, rest denied, tasks reassigned. Test text not canon. No rear loop; optional dead end.
- SW library 8.40×5.38m, three double-sided 2.20×.56m shelves, offset middle, colored A–F/G–P/Q–Z labels; gaps .97m usable, front/rear cross lanes .70/.85m calculated. Missing rear white floor 8.40×3.50m, Z +9 to +12.5; controller maintains height, not falling evidence.
- SE 5.88×3.38m, six surveillance displays: five in-game still REPLAY channels, 06 restricted NO SIGNAL/FEED CUT 03:16; RETRY 416 echoes log. Desk controls and props decorative; no live video. Counter west/east/rear usable 1.11/.89/.93m nominal. NE 5.88×3.78m rack console/USB placeholder; booth 6×3.9m retained. Six cubicles and SW spawn unchanged.
- 163 historical QA: 80 door +20 hinge checks, 456 sampled poses, 51-leg 58.2s route, 10 cell checks, 8 movement checks, fresh/live isolation. Not a fresh 171 regression. 171 targeted screenshots and log copy confirmed by Savi; no independent ChatGPT playtest. No boss/workers, stealth, capture, audio, required objectives, inventory, working exit, mobile or multiplayer validation. Savi suggested three-player narrative recognition probe; deferred until core gameplay. No final owner acceptance yet.
- Current evidence: [six views](https://www.spawn.co/cdn/value.8d474c5f47a37d6ea960a345cc2ac1ea80770778360ed556e93af0ded5840be2.jpg), [north-up plan](https://www.spawn.co/cdn/value.cc0a7c648acd87d231892474a531adede998d6846672871d003d6af14ba3506d.jpeg). Historical 163 [doors](https://www.spawn.co/cdn/value.5481ad8ea2ed6d7c20191b45ff4d09c1345da13852f103fab8c920b716027e4c.jpg), [glass](https://www.spawn.co/cdn/value.e1f2bb50892950fdaf6260426df46c32d14b6c3cb8ee34961705dd3e01c6bbc3.jpg), [swings](https://www.spawn.co/cdn/value.a3360dc3bcced785c613cd9b4539a8ab5271a000df0442f927d06fd7593733ac.jpg). Earlier overhead not current.

Use current overhead above rather than VR-013 conceptual SVG or 163 plan. No new measured drawing inferred from screenshots.

## VR-015 — Office Build 186 candidate (Savi evidence)
## Office checkpoint update — Builds 174 and 186 (Savi-reported; owner final acceptance pending)
HANDOFF-011-R was implemented after 171: 172 (7eec121d0123) restored archive flooring, 173 (a3a630facc1d) enclosed corner-room tops and 174 (7a70a2c24492) enclosed the booth top at Haitam's request. Savi reported 130/130 door, 54/54 movement-leg and 22/22 collision checks plus stamina/log/exit/legacy isolation passing on 174; not independently playtested by ChatGPT.
Subsequent directly requested furnishing passes 175–186 are already implemented; do not repeat them. Current working candidate **186 (f39677695283)** has six dressed worker cubicles, booth equipment, archive/library, server racks with USB placeholder, four prison cells including open log station, enlarged security/exit area, plant/detail variation, five unlocked E doors and existing movement (jog 3.75, sprint 5.4, walk 2.15, crouch 1.35 m/s). Prison depth expanded to 4.93 m in 181; security 6.78 × 4.04 m in 185. 186 has focused QA only, not a repeat of full 174 matrix. No implemented boss, stealth, required objective chain, working exit or finale. [174 floor](https://www.spawn.co/cdn/value.d839e68e4f0b5ef9e2254bedf1d65bd49f2d04dc7c5f8e49fcc262455017dc1a.jpg) · [174 ceiling](https://www.spawn.co/cdn/value.18ec3f430c2850532c6bd5ff75259a4757c51b733949e9f2d7a244c69e4a55a6.jpg) · [186 views](https://www.spawn.co/cdn/value.14ea3d81037a460ea245c0f576b5e9e8f6bda91eb191eeca20db476a88be7941.jpg).
Owner direction: basic office layout is suitable for now; finish physical Level 2 sandbox next, before implementing the core game mechanics. Preserve 186 and 174. This does not close #14 or imply formal acceptance of 186 or full regression. Prior HANDOFF-011-R superseded; no recurring instructions.

## VR-016 — Level 2 chase sandbox
Original schematic for HANDOFF-012, not a measured floor plan or final art. Seven connected beats, arrows are a continuous run, amber objects are future interactions. Maintain a clear path, suitable sprint turning and future scuttle footprint; adapt dimensions after playtest. No external image files copied. VR-003 is still mood inspiration only.

![Level 2 route concept](visual-references/level-2-chase-route.svg)

[Open SVG](visual-references/level-2-chase-route.svg) · [Active scope #7](https://github.com/hhaitam95/swarm-it/issues/7).

## VR-017 — Build 205 connected map study
Current Savi-reported [eight-frame contact sheet](https://www.spawn.co/cdn/value.2aff7da51c069b5ee225e6daff9a958259b0874fbc02d30c3aef30d595917d58.jpg): security/Intake, Agent 02 racks, single clone bay, red service slalom, bridge workforce, barred gate, USB prop, final doors. Keep layout as working map prototype. Savi reports 25/25 controlled desktop route checks; no full office regression or pursuit. [189 isolated views](https://www.spawn.co/cdn/value.0a4d340558cf130f61a615566481126f6f69199be7ef20b33ca439c62a38a9e4.jpg) and [plan](https://www.spawn.co/cdn/value.520583b9c6370f748521616f7390b34cc74ed43c832ac20fce4f6f6c965c21b2.jpg) are historical, not current connected geometry. No asset uploads.

## VR-018 — Workstation interaction flow
Original conceptual sketch for 013 only, no new environment or UI artwork. [SVG](visual-references/workstation-flow.svg).

![Workstation loop](visual-references/workstation-flow.svg)

## VR-019 — Build 211 evidence
## Build 211 — accepted 2027-01-01
Haitam approved HANDOFF-013 and all five manual QA checks. Preserve Spawn saves 211 (b75ed7fb8ed6), 206 (1e1fa5a74b2c), 205 (bbaf582676a3), 191 (f94439caf3a0), 186 (f39677695283). 206 added E sit/stand and T typing with local AWAY/SEATED_IDLE/WORKING states. 207 added five animated coworkers and streamer scenery; 209–210 added monitoring and repair rooms with two sliders; 211 added symmetric six tanks. Owner checked focus recovery, characters, rooms, tanks and finale reset. Savi reported four workstation transitions and six staged room movement checks on 211; no fresh full regression or timing. Historical 206 synthetic mouse failure and untested focus loss remain recorded; owner manual QA passed on 211. No patrol, detection or chase. Performance and mobile untested. No restore or publishing. HANDOFF-014 discussion only.

[206 workstation](https://www.spawn.co/cdn/value.508608dcc8c95402387550d791693b287724af349f280992cba51e407ae2f320.jpg) · [211 six views](https://www.spawn.co/cdn/value.ce3e23cd6304430b5e2a99afb85c9652d87f555eb405be7983d5269ba84e7def.jpg). Savi supplied; not independently verified.

## VR-020 — Boss system evidence
## Build 219 — HANDOFF-014 accepted 2027-01-01
Haitam approved all five manual QA checks. Current accepted Spawn save 219 (1941efcb8253); preserve 211 (b75ed7fb8ed6), 206 (1e1fa5a74b2c), 205 (bbaf582676a3), 191 (f94439caf3a0), 186 (f39677695283). Internal saves: 212 0434775609d8 notes only; A 213 f191708ea8ca; B 214 e29a6de0b812; C 215 ab97889878e3; D 216 1d0ab2130c0f, 217 68914d087ac8, 218 8fe9cfa221b1, 219 final. No restore. Streaming 24s, warning 2.6s, one patrol 2.55m/s, sight 8.3m/~99 degrees, confirmation ~0.85s with two samples, search 4.3s, idle grace 2.7s, chase 4.58m/s, capture <0.94m with clear reach, .83s return sequence and fresh safe stream. Savi reported 10 patrol cycles, staged LOS/cover tests, repeated captures and six successful evasions on 218; continuous 53.6s stealth and 75.4s connected route on 217. Tests span revisions, not exhaustive final-build regression. Owner passed five manual checks on 219; mobile, multiplayer, performance and exhaustive collision remain unverified. [Stage screenshots](https://www.spawn.co/cdn/value.bc84c88ed149ebe23c1d8c3c711da22d6931f7e97ce3ece6f56d6cb7eb94b871.jpg). No objectives or Level 2 pursuit. HANDOFF-015 (#6) subsequently implemented and accepted on 223; see current status. 219 remains preserved.



## VR-021 — Required prison escape objective loop
**Owner approved 2027-01-01.** [Issue #6](https://github.com/hhaitam95/swarm-it/issues/6). Original conceptual schematic, not measured geometry or new map authorization. Supersedes older optional-prison objective diagrams; existing room layout/asset studies still useful.
 
![Required Level 1 route](visual-references/level-1-objective-route.svg)

[SVG source](visual-references/level-1-objective-route.svg).

- **Archive (SW):** model 05 retired-agent file and card in a readable place, not a random pixel hunt. 
- **Prison (NW):** conventional bars, bunks and prisoner workstations; endless prompt workload, one exhausted agent hands override chip through bars (accessible interaction on aisle side). Existing log optional. Original line example: “Take it. He's been regenerating the same response for 47 hours.” Prior chat's mood-image examples are descriptive references only (no exact image source available): mundane jail with office desks, oppressive network feeds, tired workers; do not copy any image or add final cable effects or character art now. See actual [Build 151 prison comparison](https://www.spawn.co/cdn/value.a7ec1d07a45e757ccc297309400a2e19b1de36f1653c926019294d3ff96477a2.jpg) and [Build 186 office views](https://www.spawn.co/cdn/value.14ea3d81037a460ea245c0f576b5e9e8f6dba91eb191eeca20db476a88be7941.jpg), historical evidence not new 219 captures.
- **Server (NE):** rack-facing console, chip requirement, brief interruptible backup and recognizable USB, preserve cover. **Security (SE):** use USB to override final door; retain USB. Alarm cue on physical exit crossing only. Booth remains observation; no map extension or new boss AI. 
- **Feedback examples**: “ACCESS CARD REQUIRED”, “OVERRIDE CHIP REQUIRED”, “BACKING UP TEAM…”, “EXIT AUTHORIZED”. Minimal contextual interaction, not full UI mockup. Stage 016 handles actual scuttle and central-server liberation.


## VR-022 — Build 223 objective implementation evidence
Owner accepted all six manual QA checks 2027-01-01. [Savi's stage QA contact sheet](https://www.spawn.co/cdn/value.f9d8443f809168da699dee12421f67f40d879c3cfc3dfa3faefc845a98f5383d.jpg): row 1 desk and shelf, row 2 prisoner and backup, row 3 guard console and crossing. Positioned cameras and injected USB for C screenshot, not a continuous recording; independent controlled full office routes reported separately. No new game visuals here. See PROJECT_STATUS and #6.

## VR-023 — Proposed Level 2 chase and ending beats
**Owner-approved scope reference (2027-01-01); not independently verified gameplay.** Reuse [VR-016 route SVG](visual-references/level-2-chase-route.svg) and [VR-017 existing map evidence](#vr-017--build-205-connected-map-study). Existing route preserved; earlier sketch is not an exact measurement. See [approved #7](https://github.com/hhaitam95/swarm-it/issues/7).

| Existing beat | Temporary gameplay visual/readability |
|---|---|
| Intake | Alarm and short head start; same boss visibly changes to quadrupedal posture behind player; no forced camera. |
| Racks / Low / Service slalom | Quick E cart cue, shove, finite boss delay and recovery; finite stamina, forward route stays visible. Low is standing-clear, no invented mandatory crouch. |
| Frame / bridge | Visible forward path and existing workforce below. Do not extend or add required rooms. |
| Master | Existing gate delays boss; reachable console shows USB override progress; ADMIN ACCESS REVOKED and worker indicators on completion, chase stops. |
| Exit | Actual physical crossing after shutdown; YOU ARE FREE and explicit Replay. On capture: Retry Level 2 from Intake with USB retained, separate Start Over. |

The intended movement is frantic scuttle bursts with readable recovery, not permanently faster-than-player sprint; use original rig/primitive motions and simple temporary cues. No third-party character or animation copy. No final visual asset pass in this handoff; earlier route diagram is sufficient for topology. 017 handles atmosphere/polish.


## VR-024 — Build 228 chase and ending evidence
Owner approved all five checks on 228 (6f69c10177ef). [Stage QA contact sheet](https://www.spawn.co/cdn/value.b669de20a3af0c4f9856b2429bbd13bb2af5f2ddbaa5fd2b64b6de3bd7fbf4d5.jpg): Intake / Scuttle / Cart / Gate / Shutdown / Result, positioned tests, not footage of timed runs. Two continuous full wins reported on 227; 228 localized fixes and focused QA; no independent visual or performance certification. See PROJECT_STATUS and closed #7. Existing visuals are gameplay references, not final art. HANDOFF-017 creative direction pending owner discussion.


## VR-025 — Final production art and sound direction
Owner requested one combined final package. [#11](https://github.com/hhaitam95/swarm-it/issues/11) is scope authority. Start from 228, retain geometry and gameplay. Original conceptual style board (not an exact asset/measurement); use native original materials/3D assets, or documented distribution-cleared assets. No third-party recordings or logos by assumption.

![Production direction](visual-references/final-production-direction.svg)

[SVG source](visual-references/final-production-direction.svg).

- **Office:** mundane dirty workplace, dim green-grey concrete, fluorescent practical lights, muted wood, teal monitors, restrained clutter, red LIVE booth. Existing visual language in VR-002 and Build 186/228 evidence; preserve visibility and cover. Prison ordinary bars with overworked agents/desks, workload cables behind bars, not futuristic cells. Server and security read as distinct rooms.
- **Data center:** cold charcoal steel, blue-white practical lights, equipment LEDs, amber E cart handles, red accents during active alarm, clear route and readable Master controls. No visual clutter in player route or expensive extra crowds; use existing bridge workforce and tanks.
- **Character:** original fictional caricature, expressive headset-wearing goblin with lanky silhouette, hunched shoulders, long arms, seated typing / upright patrol / four-limb chase. Original rig/pose fallback, no copying third-party model or exact likeness. Existing passable AI staff, exhausted poses. Keep collider and LOS/reach semantics.
- **Sound/comedy:** distinguish booth typing/grumbles, chair warning, patrol, chase, capture and shutdown via distance/door gain, original SFX or cleared voice. Rare fart then desk slam, generic funny prompt/chat lines and admin-revoked payoff. No copyrighted music or uncleared stream recordings; original or permission-cleared audio only. Essential cues captioned/visible when muted.
- **UI:** custom restrained objective and interaction prompts, hold progress, stamina, retry/replay, small title/control/result treatment. Color plus text/shape, adequate contrast, no exact proprietary interface. No decorative signage blocking navigation. Keep production art proportionate to performance. See full #11 acceptance and staged QA.


## VR-026 — Realistic horror correction: recover the identity of Build 132 (2027-01-01)
**Current direction supersedes VR-025's stylized sandbox aesthetic only.** Execution authority: [#11](https://github.com/hhaitam95/swarm-it/issues/11) and [HANDOFF-017-R](HANDOFF-017-R.md). Build 250 is reported partial, not owner accepted. 228 remains accepted gameplay. No release. Full visual replacement is the target for both levels. Start with one office/booth benchmark and stop for visual acceptance; the detailed rollout is queued behind this gate.

### Primary: our own game
- Build 132 (7293871e777f) historical office captures provided by Haitam in chat: dirty stained green-grey walls, cracked ceiling grid, cool broken-looking fluorescent strips, dark worn tile/checker floor, walnut desks, near-black cubicles, teal monitor screens, strong red booth behind window slats, unsettling old boss silhouette. **Recover this atmosphere, not old geometry, old game code or protected/uncleared material.** Actual images from chat lack public direct URLs; Savi should inspect the historical version non-destructively via Spawn history/available captures. Never restore active head to 132 just to read it. If non-destructive inspection unavailable, ask Haitam to share the original captures.
- Recent candidate [250 final views](https://www.spawn.co/cdn/value.7214cff0e38b6ab0266332d27753bd9bda1e5d4e82a039f5148d541a029a2a1d.jpg), [248–249 details](https://www.spawn.co/cdn/value.9cdcd351f1fd774a8fa4b7556ff934e1fb346ea8e28edeccbba5520697915b41.jpg), [247 desk/aisle](https://www.spawn.co/cdn/value.d78bbd18b50b7793455f125957331b9d2f8f34fdfafe02dece733a91ff6c2dcd.jpg), [progressive baseline vs production](https://www.spawn.co/cdn/value.49353aa01cd812f51ff6bd101dd03a67c066362167925a8b5650872c9ae90bf8.jpg). URLs are reconstructed from Savi's supplied Spawn-relative paths; not independently retrieved or certified. These are comparison targets, not proof of aesthetic success.
 
![Original illustrative lighting direction](visual-references/horror-lighting-benchmark.svg)

[SVG source](visual-references/horror-lighting-benchmark.svg). Concept diagram: existing arrangement generally, no new geometry, no measured lighting settings; darkness hierarchy and focal points only.

### Curated external visual references (inspiration only; source pages contain images)
| Ref | Source | Observe and apply selectively |
|---|---|---|
| R1 | [Stuart Winton — Office Environment](https://spookysketches.artstation.com/projects/Jld34R) | Strongest external direction: believable deteriorated late-80s working office, practical light and color contrast. Study environmental believability and lighting, not its plan, models or monster. |
| R2 | [Dmitriy Pavlov — Abandoned office on factory premises](https://jarheadsandman.artstation.com/projects/OGKb5w) | Dust, discolored surfaces, faded carpet and scattered records; directional shadow. SWARM IT remains operational, so no collapse, vegetation invasion, or copied scene. |
| R3 | [CubeSpace — real cubicles, Asa Wilson](https://commons.wikimedia.org/wiki/File:CubeSpace.jpg) | Real modular partition proportions, dark trim, desk/ceiling relationships, repetition. Use as reference; not the clean lighting target. |
| R4 | [OboeBlanket — Messy office cubicle photo](https://commons.wikimedia.org/wiki/File:Messy_office_(cubicle).jpg) | Human-scale office clutter: small objects and believable desk use, not uniformly scattered identical cubes. |
| R5 | [Ecem — Abandoned Control Room](https://clyraze.artstation.com/projects/YG054P) | Industrial desk/casework, aged paint and directional light. Apply restrained surface aging to boss booth/security, not control room layout or exact designs. |
| R6 | [Matthew Fogarty — Base Under Attack relighting study](https://matthewfogarty.artstation.com/projects/98oWXq) | Localized emergency-red lighting contrasted against cooler work lights. Red is a motivated source, not a global red wash. Do not copy military scene. |
| R7 | [James Fort Prison — cell photo](https://commons.wikimedia.org/wiki/File:James_Fort_Prison_-_Inside_the_cell.jpg) | Conventional bars and severe institutional enclosure; preserve existing three-cell office prison footprint, add believable material only after benchmark. |
| R8 | [Derrick Coetzee — Front of server racks at NERSC](https://commons.wikimedia.org/wiki/File:Front_of_server_racks_at_NERSC.jpg) | Rack height/vent details, overhead cable organization, grounded industrial specificity. Preserve current route, carts and posts. |
| R9 | [80 Level — Setting Up a Mysterious 3D Scene](https://80.lv/articles/setting-up-a-mysterious-looking-3d-scene-in-maya-substance-3d-unreal-engine) | Study exposure control and readable horror; do not assume Spawn supports Unreal-specific features. |

| R10 | [Redhill Games — The Facility](https://www.redhillgames.com/portfolio/the-facility/) | Realistic industrial horror production: carefully staged POV, tangible materials, ordinary equipment that implies a disturbing story. Study the broad art direction and focal hierarchy, not the actual assets or scene. |

These sources were found through web search. External artwork and photos are visual references only, not permission to use their imagery, models, level geometry or distinctive elements in-game. No existing game scenes are to be recreated. The CC0 asset links below are separate. Savi may have limited access to preview images; if a page fails, use the primary project reference and written notes, not an unsourced imitation.

### Optional production material candidates (actual asset pages, not imported)
[Poly Haven asset license](https://polyhaven.com/license) and [ambientCG official library](https://ambientcg.com/?og=1) state their assets are CC0. Verify the exact selected asset and license when importing; document title/source/license, actual texture resolution/size and modified use. No automatic scraping or mandatory imports; native Spawn equivalents, old project-approved resources and procedural masks preferred where faster. Do not import other material from these websites' logos/images or third-party referenced projects. No external asset purchases.
| Candidate | Use |
|---|---|
| [Worn Plaster Wall](https://polyhaven.com/a/worn_plaster_wall), [Painted Plaster Wall](https://polyhaven.com/a/painted_plaster_wall), [Brushed Concrete 2](https://polyhaven.com/a/brushed_concrete_2) | Rough painted institutional walls, stains, chipped lower edges; avoid extreme exposed brick everywhere. |
| [Worn Tile Floor](https://polyhaven.com/a/worn_tile_floor), [Floor Tiles 06](https://polyhaven.com/a/floor_tiles_06) | Dark scuffed square floor and restrained checker reference; no high-gloss marble showroom. |
| [Wood Table Worn](https://polyhaven.com/a/wood_table_worn) | Walnut/brown desks with visible grain and contact grime, not shiny rounded toy surfaces. |
| [Metal Plate 02](https://polyhaven.com/a/metal_plate_02), [Metal Plate](https://polyhaven.com/a/metal_plate) | Dull steel, scraped paint, future data center floors and bars. |
| [Metal Office Desk](https://polyhaven.com/a/metal_office_desk) | Optional verified-license casework reference or mesh for compatible existing footprint. Not mandatory replacement. |
| [Poly Haven Furniture](https://polyhaven.com/models/furniture) | Candidate catalogue for racks, storage cart or bunk only if native import and performance support. |

Use appropriate small texture variants starting ~1K/2K for near hero surfaces and lower for repeated props; not source 8K/16K by default. Normal/roughness/AO only if supported and efficient; avoid geometry displacement and new collisions. Asset site license does not establish rights for the existing third-party boss head/likeness, user-provided mic clips, or trademarks.


## VR-027 — Chapter 1 opening
User supplied screenshots of assignment and anonymous email; exact source files retained here, including chat overlay artifacts that must NOT be reproduced. New original SVGs adapt them to a fictional corporate desktop, not a copy of an existing proprietary OS. No external images or assets used in this packet.

| Reference | Use |
|---|---|
| [Assignment screenshot](visuals/chapter-01/assignment-reference.webp) | Exact text, color and progress example; not actual game capture. |
| [Email screenshot](visuals/chapter-01/email-reference.webp) | Exact anonymous mail and tone; ignore screenshot overlay. |
| [Desktop SVG](visuals/chapter-01/desktop.svg) | Original dock + work window (72% illustration only). |
| [Notification SVG](visuals/chapter-01/notification.svg) | Completion, one new message, user clicks to open. |
| [Inbox SVG](visuals/chapter-01/inbox.svg) | Readable modal with anonymous text and return action. |
| [Storyboard SVG](visuals/chapter-01/storyboard.svg) | Silent fade, keyboard, desktop, email, camera pullback, title. Schematic, not a rendered room. |

Use [full brief](HANDOFF-020-C1.md) for all exact interactions and timing. Current 673 monitor views and permitted project assets are the in-engine benchmark. All SVG timings, colors, layout and provisional app names are implementation guidance, not measured game behavior.
