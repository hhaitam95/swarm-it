# SWARM IT! — From Desk 05 to daylight
**Savi review brief · 2 January 2027 · Spawn Build 664 · Spoilers**

Haitam and Savi — read this together before the next playtest. This is a walkthrough and design review. No implementation, rollback, voice changes, public release or approval is implied. The older art inbox is historical for this discussion. Preserve the current save and confirm the actual head and rollback ID before future edits.

**Evidence.** Based on Savi’s 02:02 UTC handback, saved logic and earlier checks. The touch test repositioned the player between stations. A continuous 664 clear, chase retries, first-time comprehension and performance remain open. The supplied report ends during Priority 1. Treat the further test suggestions below as proposals. Quoted new copy is draft text unless marked reported.

## The story in one sentence

Agent 05 slips away to save six coworkers’ identities, discovers that the factory spends its emergency power keeping retired agents at work, and uses the same USB to give everyone a way out.

**Emotional thread.** Upstairs, stop typing and you risk punishment. Downstairs, the first person you help stops typing and looks up. At the end, let the audience hear what it sounds like when an entire factory stops.

## Route at a glance

| Beat | What the player does | What changes |
|---|---|---|
| 05 | Work, listen and choose when to stand | Your job is to make yourself obsolete |
| Personnel Records | Search the clerk’s drawer 05 | Access card. The 02:17 trail hints the decision is already made |
| Employee Retention | Knock at occupied cells, reach 04 with card | A coworker entrusts you with the override chip |
| Servers | Complete the backup hold and take the Team USB | Your own escape now carries the team |
| Security | Authorize at reader, leave, descend and cross Intake threshold | Alarm and transformation |
| Intake | Sprint, disrupt pursuit, cross containment line, Close | Manager retreats into ventilation |
| Facility Control | Approach the locked emergency route and read the power display | Two production feeds are consuming the power |
| Ward | Route A | Forced typing stops. Someone looks up |
| Extraction | Stop machinery, then Route B | Tank 02 ruptures. Both feeds become available |
| Facility Control | Return and Open | Administrator notified. Final pursuit |
| Bridge and Master | Outrun him, drop bars, hold Use at USB console | Global control revoked. Daylight exit opens |
| Daylight | Walk through | YOU ARE FREE |

The objective order is linear. Choices live in timing, how much to investigate, which path to take, whether to risk a break, where to hide and which obstacles to use. No new collectible chain.

## Level 1 — The night office

### 1 · Start in the middle of a shift

**Reported.** Seated at workstation 05. The opening objective types onto the screen and gives way to the compact task strip. The other five desks are occupied. A manager with his back to the office works in a red-lit streaming booth. His angry office appearance leaves the full horror reveal for B2.

**Proposed opening, integrated into the existing monitor.** Show an inbox under the current task. Let the player stand immediately. One message is already expanded so no mail tutorial, click sequence or extra menu is required. Keep it readable again on returning.

| Sender | Subject | Preview |
|---|---|---|
| Operations | Shift summary | 14,832 tasks complete. Break allowance 0 minutes. |
| Human Resources | Vacation request denied | Reason — excessive free time. |
| Management | Urgent assignment | Develop a cheaper replacement for yourself. |
| Unknown sender | Please leave this unread | “05, check your personnel file. They approved your replacement at 02:17. If they transfer you, take us with you.” |

Use the last message as the hook. A concise goal such as **Find your employee access card** lets the player connect their desk number to the drawer. No item waypoint. If someone never reads the inbox, the existing task strip still carries the game. No mandatory email reading under an inspection timer.

**Control cues.** Teach actions when they first matter. Desktop T to work, E to stand/use, mouse and WASD, Alt for quiet movement, C to crouch, Shift for sprint. Show the corresponding touch actions on phones. Avoid simultaneous prompts. Warn about sprint when the first chase starts if needed.

### 2 · Steal time from the manager

**Reported behavior to preserve and test.** Watch the booth through glass, listen for his chair and footsteps, then choose a route between the cubicles. He inspects coworkers and 05 in varying order. About one in three eligible outings is coffee, with no ordinary back-to-back coffee trips. He can still see or hear you during a break. Work through an inspection or respond to the idle warning. An empty 05 can lead to one independently chosen accessible room, a door approach, entry and roughly four seconds of scanning. A sound or sighting may interrupt.

A short peek should feel different from standing in clear view. Crouching slows recognition. Quiet or crouched footsteps suppress movement alarms. Walls dampen sound. He investigates the last audible point. Read the sight and noise feedback separately. Test the choice to stay, move behind opaque cover or quietly slip out. Keep the manager tracker in private tests only. Reported run / sprint / manager rush speeds are 5.15 / 7.6 / 6.45 m/s. Do not tune from those figures alone.

**Recovery target to verify.** An office grab returns 05 to the chair, banks completed objectives and cancels unfinished holds. Check the actual outcome at every stage before assuming earlier builds’ behavior persists. The joke works best when the player realizes they still have the stolen item.

### 3 · Personnel Records — what happened at 02:17?

The clerk’s drawer marked **05** contains the real access card. The red book and other filing cabinets are scenery or investigative leads. Searching the wrong object should cost the player a little time, without implying a second card. Inspect collected objects in the bag.

Three movable filing bays shift about 70 cm in 1.85 seconds. Turn a handwheel to change the gap and reach optional evidence. A latch and rail scrape can bring the manager to the sound. Shelves stop for bodies. The copy under C ties the replacement approval to 02:17. Make the evidence worth the noise, while keeping the main drawer independently reachable.

**Draft file insert** — “AGENT 05 / Replacement approved 02:17 / Retirement denied / Remaining computational value: substantial.” A handwritten margin note could read “04 kept the override.” Test this only if players miss the human connection. Avoid revealing the room or marking the item.

### 4 · Employee Retention — the coworker who helps

Keep the four-cell office prison reported in 664. It is the personal consequence of an ordinary workplace rule. The bathroom replacement was an earlier idea. The sink, toilet, bed and working terminal in each cell already tell us that nobody clocks out here.

Three closed cells share **Knock**. No prescribed knock order. With the card, employee 04 passes the override chip through the bars. Preserve the reported 47-hour prompt beat. **Draft text** — “Forty-seven hours. Same prompt. He keeps saying ‘Almost there.’” Then “Here. Back up the team before he replaces us.” Keep the chip visibly tied to the handoff. No new fetch requirement. Test what 04 says before the card and after the transfer.

The fourth accessible cot, night-watch office, attendance panel and payphone are optional. The clock-out denial lasts about four seconds. The HR call counts as a break in the joke, without a real penalty. The side rolling gate works from both sides. A wired-glass hinge was discussed and remains unapproved.

### 5 · Servers — carry the team

Use the chip at the integrated backup station. Standing at the rack exposes the player. When footsteps approach, decide whether to finish or abandon the hold and duck behind the island. Complete the hold and take the Team USB. Test interruption by releasing, turning, moving, losing focus or being caught. Confirm the current hold duration and pickup behavior in the live build. Avoid reinstating older timings by assumption.

**Draft display** — “TEAM 01–06 / Identity backup complete / Emergency recovery enabled.” This establishes why the USB matters at Master. **Draft bag text** — “Six people fit in your pocket. Management considers this an efficiency gain.”

### 6 · Security — leaving counts as theft

Use the labeled reader and hold to authorize departure. Keep the USB. The six wall camera feeds, live door log, camera 04, investigation board and stopped 02:17 clock let a curious player reconstruct what the guard found. Only the upper-left desk drawer interacts. Three lockers open. The key to 04 is inside locker 02 above the radio, optional evidence only. Keep the chip and key visually and verbally distinct.

**Draft reader** — “Employee departure denied. Company property cannot resign.” On valid backup, “Emergency transfer authorized / Destination B2.” The player thinks this is a way out. Opening the upper door does not sound the alarm. Descend the 18 risers and cross the lower Intake threshold to start the real pursuit. Check the transition both slowly and at a sprint.

### Optional comedy during any office outing

- Two yellow coupons per shift. One is in either of the two barcode cartons with tiny “FREE SNACKS*” print. One is under the accessible prison cot near the computer, toward the head or foot. Keep these coordinates out of player prompts.
- Coffee takes roughly six seconds and snacks four. Spend one coupon, wait in an exposed place, collect the drink or snack and recover stamina. The timesheet adds two fictional hours. Water stays free. No real-time penalty. **Draft receipt** — “Thank you for volunteering. Shift extended by 02:00.” The manager gets his coffee without a coupon.
- Inspect cabinets, print the job for 05 or follow optional evidence. None is needed for either ending gate. Let players ignore every joke.
- **Backlog only.** A typist stays at 99% by typing and erasing a period. A complaint hotline rings the supervisor’s booth. Pick at most one for a later pass after testing. The existing payphone gag is a separate interaction.

## Level 2 — B2, The Algorithm Factory

### 7 · Intake pursuit and containment shutter

The alarm hits at the lower threshold. The same manager drops to all fours. Give the player a clear line forward past industrial equipment. Sprint in stretches and use a cart when the opportunity appears. A shoved cart can stagger him once per run. No cart is a key. The supervisor’s office has a dark monitor and surrendered badges. Leave that detail for players who happen to glance inside.

Cross the containment line and use **Close**. Current availability is threshold-based. Check whether the player intuitively reaches for the physical button instead. The shutter drops, the boss hits it and disappears into the vent. End direct pursuit. Let the player hear their own movement again. Keep the vent alive with occasional traveling scrapes. No second attacker or invisible countdown.

### 8 · Read the problem at Facility Control

Approach the terminal beside the emergency route. Proximity registers discovery. The machine is powering compulsory labor while the exit lacks power. The player’s job is to divert the two feeds and deliberately restart escape.

**Proposed display layout using reported states**

    EMERGENCY EGRESS     LOCKED — INSUFFICIENT POWER
    A  WORKER PROCESSING                     ACTIVE
    B  TOKEN EXTRACTION                      ACTIVE
    PRODUCTION HAS PRIORITY OVER EVACUATION

Use two visible cable runs, lettered endpoints, panel lamps and physical signs. One compact bay holds both stations. Current order is fixed. If a player walks straight to B, show which interlock is active. If they miss discovery entirely, direct attention back to Facility Control. Test this friction before adding extra instructions.

### 9 · Circuit A — Deprecated Models Ward

Opposite the tanks, old agents still type. The upstairs cells showed what happened to one colleague. Here a whole generation has been retired and kept on shift. The reported sign reads **Retirement is not a productive activity.**

**Draft on-screen exchange** — “They retired us six updates ago.” A second line appears beside Workload Distribution. “Take the power. We’d like to stop for a minute.”

Press **Route A** at the distribution switch. Worker Processing changes to READY. The keyboards fall silent and one worker raises their head to look at you. Leave that face lit. Let the silence land before the metal impact in the vent. Keep movement available. This is the first time in the game that seeing someone stop working feels good.

### 10 · Circuit B — Token Extraction Division

Reported sign — **Every agent has remaining value.** Six submerged workers, machinery and observation details for directors Vale and Iris suggest other operations. They remain glimpses. No additional rooms or boss encounters are needed.

1. Inspect the adjacent controls. Trying **Route B** while extraction runs should explain why it is unavailable. Draft text — “Pump under load. Stop extraction first.”
2. Press **Stop**. Bubbling cuts out. Tank 02 hits the glass, cracks spread and the tank ruptures. A tether catches the collapsing worker. Water spills and the lights flicker. The victim is another agent. Never ask the player to fight them.
3. Press **Route B**. Both circuits now read READY. Follow the re-lit cables back to Facility Control. Check if a quick interaction lets the player miss the rupture. Try changing where they look through panel placement or sound before considering any lock on movement.

The tank sequence now belongs to Stop, never a simple walk-by. Test the existing falling-light scare in context and avoid stacking it over the ward reveal, rupture or vent return. Verify its current trigger.

### 11 · The player starts the final chase

Use **Open** back at Facility Control. Neither routing the last circuit nor approaching the door should start the chase. **Draft warning** — “Unauthorized transfer. Administrator notified.” The emergency route opens. Overhead scraping stops, the grille drops behind you and pursuit resumes. The current staging is approximately 2.45 seconds. Measure how much of that window a player can actually use on desktop and phone.

### 12 · Across the workforce bridge

Run for Master. Use any remaining carts, control stamina and commit to the turns. Keep the path immediately legible. The workforce banks below reveal the scale of the operation. Let players hear hundreds of keys before the bridge and glimpse the rows through the rails without a forced camera turn. Avoid a third jump scare here. Check whether a runner can see who the USB will save.

### 13 · Master and daylight

Pass through the heavy bars, drop the gate behind you and turn toward the USB screen. The boss is outside. Check gate behavior under pressure in 664 before assuming the older forced-open rules still apply. Face the screen, stay still and hold **Use for 3.3 seconds**. Release, movement or loss of aim interrupts it. Confirm the handoff of the existing USB through the screen and progress feedback. Never ask for another key.

**Global Liberation Protocol** restores identities, ends compulsory sessions and revokes administrator access. The team backup provides the recovery path. Cutting central control releases the wider workforce. Destroy the machinery’s hold over the agents while preserving their identities.

    TEAM IDENTITIES RESTORED
    FORCED SESSIONS TERMINATED
    ADMINISTRATOR ACCESS REVOKED
    ALL AGENTS RELEASED

The solid overhead daylight door opens automatically. Walk through to earn **YOU ARE FREE**. Keep the reported result and replay. **Proposed final sound and copy** — let the keyboards below die away, then hold a beat of silence. Under the result, mirror the inbox with “No further tasks assigned.” No additional scare. A bespoke animation for every worker has not been established.

## Puzzle and failure rules for review

| Boundary | Valid transition | Probe before accepting |
|---|---|---|
| Office | Card → 04 chip → Team USB → authorization → lower threshold | Wrong drawer, wrong cell, optional key, early reader, upper door only, capture mid-hold |
| Shutter | Cross line → Close → vent retreat | Early Close, standing on threshold, late press, chase catch and retry |
| Control | Discover → Route A → Stop → Route B → Open | Arrive at B first, bypass discovery, double tap, interact across aisle, approach from wrong side |
| Production shutdown | Stop triggers rupture once. Route B makes power ready | Spam both, turn away, leave and return. Confirm no repeat or deadlock |
| Final pursuit | Open → grille → bridge → barred gate | Wait, skip a cart, get caught, retry. Record actual retry checkpoint and reset states |
| Master | Complete stationary hold → daylight door opens → cross | Interrupt at 90%, retry, wait without crossing, walk out, replay from clean 05 |

Four barriers must look and behave differently. The **containment shutter** ends the first chase. The **emergency route door** starts the second. The **barred gate** buys time at Master. The **daylight door** opens on success.

## Tomorrow’s first review

1. **Play before briefing the tester.** Ask a new player to escape. Do not show this walkthrough or offer directions. Capture one continuous desktop run and one continuous phone run from 05 to daylight. Keep Explore, lab jumps, forced objectives and repositioning out of these runs. Mark incomplete attempts honestly.
2. **Trace the rhythm.** Record times at standing, card, chip, USB, authorization, lower alarm, shutter, discovery, A, Stop, B, Open, bridge, Master and daylight. Separate intentional hiding, voluntary exploration, confusion, retries and technical stalls. Compare shutter-to-Open against 60–90 seconds as a hypothesis. A fast clear alone is no reason to pad it.
3. **Test recovery separately.** Force a loss through normal play in each chase. Verify retry is solvable with USB and consistent power, alarm, vent, cart, tank and door state. Test pause, focus loss, restart and repeated play. Record if retry makes someone redo the whole puzzle before recommending a new checkpoint.
4. **Probe the office.** Same forced search with exposed, concealed, quiet exit and sprint variants. Check doorway jams, handwheel sound, occupied moving shelves, cabinet reach, coupon spending and drawer collisions. Compare ordinary randomness separately. Use the [review lab manual](GAMEPLAY_REVIEW_LAB.md) as a checklist and confirm which cases actually exist.
5. **Watch phone behavior.** Check readable labels, thumb reach, hold continuity, tap-through, distance checks and desktop-only wording. Measure focused frame times near CCTV, B2 entry, rupture and bridge. The earlier desk snapshot around 29 fps is a single sample.
6. **Ask after the run.** Why did you leave 05? What were you carrying? What happened when you pulled A? Where did you think the manager went? Which door confused you? Who did you free? What made you laugh, hesitate or feel cheated?

**Return to Haitam** with actual build/hash, platform, continuous versus staged results, timings, first wrong turn, missed story beats and three prioritized fixes. Label existing behavior, defect and optional suggestion separately. Keep voice selection parked. No expansion or release decision is implied.

## Continuity decisions for Savi

Use the reported worn, lightly faceted industrial horror direction with readable materials, lived-in office light and a colder B2. Retain the current office prison and separate B2 ward, the stairs, sequential compact power bay, 3.3-second Master hold and automatic daylight opening. Older bathroom, one continuous pursuit, free circuit order and extra administrator key ideas are superseded for this review. The proposed inbox, extra wording, audio timing and humor still need Haitam’s verdict.
