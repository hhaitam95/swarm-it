# AGENTS.md — SWARM IT! collaboration contract

## Sources of truth
- **Spawn.co** holds actual gameplay, implementation state, source/assets and version history. Neither GitHub documentation nor an AI's claim replaces an in-game check.
- **This repository** holds approved design, requirements, issue statuses, decisions, QA notes and reported Spawn build versions.
- If documentation conflicts with the tested game, **record the discrepancy** and ask Haitam to decide; do not silently rewrite design or game behavior.

## Roles and authority
- **Haitam:** creative director, product owner, hands-on playtester, final approval.
- **ChatGPT:** writes and maintains GitHub planning artifacts on explicit request; drafts tickets, reviews Savi's *reported* implementation, suggests QA; cannot infer actual Spawn runtime behavior without evidence.
- **Savi:** implements in Spawn, saves known-good versions, validates what it can, submits one implementation report. GitHub **public read-only and on-demand**; no token, private-repo access, GitHub writes, repository source sync or webhook monitoring.

## Read order before any implementation
1. Read `SAVI_INBOX.md`, `AGENTS.md` and `PROJECT_STATUS.md` on Haitam's manual request. The inbox is the current handoff, not automatic permission; confirm its ID and issue, and the owner's explicit approval. Do not repeat completed or superseded handoffs.
2. Read the one explicitly approved GitHub issue, and relevant sections of `GAME_DESIGN.md` / `ROADMAP.md`. If Haitam explicitly authorizes a pending inbox handoff in Spawn, that counts as approval for the named issue; a generic request to check does not. Stop if versions or instructions conflict.
3. If exact revision matters, use links pinned to a Git commit SHA (branch views can be cached).
4. Confirm scope and dependencies. Record **starting Spawn version** and current known-good checkpoint.
5. Change only the approved feature; preserve existing working gameplay.
6. Test applicable acceptance criteria and perform focused regression checks.
7. Save and report the resulting Spawn version, limitations and test results. Provide rollback reference.
8. **Stop for Haitam's playtest and approval.**

**Owner-authorized exception for the final package (2027-01-01):** HANDOFF-017+018 is one combined named scope under #11, with #8–10 supporting tracking only. Haitam requested all remaining handoffs at once. Once explicitly invoked, progress through internal 017 A–F and 018 A–C without separate owner approvals when internal tests pass. Save/test each stage; fix scoped regressions before advancing and stop for material scope conflicts/blockers. One consolidated final report, then owner acceptance. This exception does not authorize publishing, privacy changes, third-party rights assumptions or work outside #11.

Do not implement every roadmap item, add unrelated content, claim unperformed tests, or declare an issue approved without Haitam's feedback.

## Visual references
- ChatGPT maintains [docs/VISUAL_REFERENCES.md](docs/VISUAL_REFERENCES.md) with relevant visual examples shown in project discussions, verifiable source links, desired visual details and design phase. Exact images that cannot be retrieved must be clearly labeled as descriptive or substitute references.
- Savi reads only the reference entries relevant to the active approved task. References are inspiration, not implementation authorization or asset rights; do not copy existing game assets/levels or polish before approved gameplay gates.
- Do not upload unauthorized images or third-party assets to this public repository.

## Ticket standards
Each issue has: objective, current behavior (if established), scoped tasks, out-of-scope items, dependencies, acceptance criteria, playtest procedure, failure/rollback notes. Proposed numerical parameters are **hypotheses**, not tested settings. Prefer configurable timings and debug visibility where supported.

## Report from Savi (paste into a response to Haitam)
```md
Issue: #N
Starting Spawn version: ...
Resulting Spawn version: ...
Last known-good / rollback version: ...
Status: Implemented | Partial | Blocked
Changes: ...
Technical decisions: ...
Acceptance criteria (pass/fail/untested): ...
Tests performed and evidence: ...
Known limitations / regressions: ...
Manual playtest steps: ...
Recommendation / blocker: ...
```

Savi returns the report as a text file with the handoff ID. Haitam uploads the report to ChatGPT for GitHub updates and the next inbox handoff. **Do not attempt automatic polling or looped/timer prompting of Savi**; it is against Spawn's terms.

## Project guardrails
- Short, single-player, first-person comedy-horror; stealth in office, brief climax chase in data center.
- Gameplay feel and fairness outrank visual spectacle. Greybox first.
- Controlled seeded/random variations; never generate unreachable objectives.
- No multiplayer, open world, procedural maze, complex combat or extensive branching story for v1.
- Real streamers and community references are proposed parody targets only. Do not copy, publish or commit audio, likeness, screenshots or logos without rights review; parody alone is not blanket permission.
- Public repository: **never** commit private data, secrets, access tokens or unlicensed recordings.

## Status transitions
Backlog → Ready (Haitam-approved) → In development → Ready for QA → Approved/Closed. If tests fail: Needs fixes → In development. If connector cannot create custom labels/milestones, use issue headings and ROADMAP tracking until created manually.