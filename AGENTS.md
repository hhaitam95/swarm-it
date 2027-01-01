# AGENTS.md — SWARM IT! collaboration contract

## Sources of truth
- **Spawn.co** holds actual gameplay, implementation state, source/assets and version history. Neither GitHub documentation nor an AI's claim replaces an in-game check.
- **This repository** holds approved design, requirements, issue statuses, decisions, QA notes and reported Spawn build versions.
- If documentation conflicts with the tested game, **record the discrepancy** and ask Haitam to decide; do not silently rewrite design or game behavior.

## Roles and authority
- **Haitam:** creative director, product owner, hands-on playtester, final approval.
- **ChatGPT:** writes and maintains GitHub planning artifacts on explicit request; drafts tickets, reviews Sivi's *reported* implementation, suggests QA; cannot infer actual Spawn runtime behavior without evidence.
- **Sivi:** implements in Spawn, saves known-good versions, validates what it can, submits one implementation report. GitHub **public read-only and on-demand**; no token, private-repo access, GitHub writes, repository source sync or webhook monitoring.

## Read order before any implementation
1. Read `AGENTS.md` and `PROJECT_STATUS.md`.
2. Read the one explicitly approved GitHub issue, and relevant sections of `GAME_DESIGN.md` / `ROADMAP.md`.
3. If exact revision matters, use links pinned to a Git commit SHA (branch views can be cached).
4. Confirm scope and dependencies. Record **starting Spawn version** and current known-good checkpoint.
5. Change only the approved feature; preserve existing working gameplay.
6. Test applicable acceptance criteria and perform focused regression checks.
7. Save and report the resulting Spawn version, limitations and test results. Provide rollback reference.
8. **Stop for Haitam's playtest and approval.**

Do not implement every roadmap item, add unrelated content, claim unperformed tests, or declare an issue approved without Haitam's feedback.

## Ticket standards
Each issue has: objective, current behavior (if established), scoped tasks, out-of-scope items, dependencies, acceptance criteria, playtest procedure, failure/rollback notes. Proposed numerical parameters are **hypotheses**, not tested settings. Prefer configurable timings and debug visibility where supported.

## Report from Sivi (paste into a response to Haitam)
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

Haitam relays the report to ChatGPT for GitHub updates. **Do not attempt automatic polling or looped/timer prompting of Sivi**; it is against Spawn's terms.

## Project guardrails
- Short, single-player, first-person comedy-horror; stealth in office, brief climax chase in data center.
- Gameplay feel and fairness outrank visual spectacle. Greybox first.
- Controlled seeded/random variations; never generate unreachable objectives.
- No multiplayer, open world, procedural maze, complex combat or extensive branching story for v1.
- Real streamers and community references are proposed parody targets only. Do not copy, publish or commit audio, likeness, screenshots or logos without rights review; parody alone is not blanket permission.
- Public repository: **never** commit private data, secrets, access tokens or unlicensed recordings.

## Status transitions
Backlog → Ready (Haitam-approved) → In development → Ready for QA → Approved/Closed. If tests fail: Needs fixes → In development. If connector cannot create custom labels/milestones, use issue headings and ROADMAP tracking until created manually.