# Playtesting and implementation reports
## Development acceptance workflow
A ticket is **not done** merely because Sivi says implemented. Haitam manually checks requirements in the playable Spawn version. Report *untested* rather than guessing. Maintain the last known-good Spawn save for rollback. Failed validation returns to the same issue as Needs fixes.

### Minimum focused regression
- Player movement, camera, sprint, crouch, interaction and collision.
- Enemy pathing and return to desk; vision blocked by walls; fair suspicion, hiding and captures.
- Progress/inventory, reachable items, no randomization softlocks and exit gating.
- Level transition, chase obstacles, shutdown and end state (when implemented).
- Restart and saved checkpoint behavior, audio/visual cues and reasonable performance.

### Experiential checks
- Are instructions clear without narration?
- Is sneaking fun, suspenseful and fair? Are detection cues intelligible?
- Is work-play short rather than repetitive?
- Are objectives readable and logically motivated?
- Does capture feel funny but not frustrating?
- Is the chase exciting and beatable?
- Did jokes help rather than undercut tension?
- Record timed runs and catches. Target ~10–15 min successful first run, *not guaranteed*.

## Sivi implementation report template
```md
Issue: #...
Starting Spawn version:
Resulting Spawn version:
Last known-good / rollback version:
Status: Implemented / Partial / Blocked

Changes implemented:
Technical decisions and constraints:
Acceptance criteria: pass / fail / untested, with evidence:
Tests Sivi performed:
Known issues, limitations, possible regressions:
Manual playtest steps for Haitam:
Recommended next action:
```
Haitam forwards report to ChatGPT, which updates issue/project status after checking for inconsistencies.

## User playtest template
```md
Issue/build:
Build/checkpoint version:
Duration / times caught:
PASS/FAIL per acceptance criterion:
Fun/tension/fairness rating (optional 1–10):
Bugs / reproduction steps / screenshots if available:
What should change:
Approval: Yes / No
```

## Ticket format
```md
### Goal
### Existing behavior / dependencies
### Scope
### Out of scope
### Acceptance criteria
- [ ] ...
### Manual test steps
### Starting version and rollback expectations
### Sivi's implementation report (after build)
### Haitam's approval
```

## Release readiness
No major blockers, clear controls and objectives, repeated successful randomized playthroughs, no unescapable geometry, fair enemy/chase and verified restart, stable performance, external first-time player feedback, appropriate asset rights and platform review, user approval.