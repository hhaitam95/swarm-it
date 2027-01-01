# SWARM IT! 🎮
**An unofficial, short, single-player comedy-horror stealth game.** Built in **Spawn.co** with **Savi**. The player is an overworked AI agent escaping a streamer-boss's office, surviving a server-room chase, and freeing fellow agents.

> **Project status:** E00 — pre-production. No game implementation is tracked in this repository. Spawn.co is the source of truth for builds and versioned saves.

## Start here
- [Savi inbox](SAVI_INBOX.md) — **current handoff and approval state**
- [Shared collaboration rules](AGENTS.md) — **read before any work**
- [Game design](GAME_DESIGN.md) — experience, mechanics, story, levels and constraints
- [Roadmap](ROADMAP.md) — milestone gates and scope
- [Current project status](PROJECT_STATUS.md) — active issue, known-good Spawn build and blockers
- [Visual reference board](docs/VISUAL_REFERENCES.md) — mood, blockout and art inspiration (not approved assets)
- [Creative ideas](IDEAS.md) — optional comedy and community references
- [QA and implementation report](qa/PLAYTESTING.md)
- [Design decisions](DECISIONS.md)
- [GitHub Issues](https://github.com/hhaitam95/swarm-it/issues) — actionable work and bugs

## Roles
| Role | Responsibility |
|---|---|
| Haitam | Creative direction, scope approval, manual playtesting and final acceptance |
| ChatGPT | Documentation, issue preparation, planning and QA review; writes to GitHub when invoked |
| Savi (Spawn.co) | Game implementation, Spawn version checkpoints and technical testing; **public GitHub read-only, on-demand** |

## One-ticket workflow
1. ChatGPT prepares the current handoff in [SAVI_INBOX.md](SAVI_INBOX.md) and links the scoped GitHub issue.
2. Haitam explicitly approves the ticket and tells Savi to check the inbox and act on that handoff. A generic check request alone does not approve a pending task.
3. Savi reads the inbox, approved issue and instructions, records starting Spawn version, implements the scoped change and tests it.
4. Savi gives Haitam one structured text-file report. Haitam uploads it to ChatGPT for review and GitHub updates.
5. Haitam playtests and approves or requests a targeted fix. **Do not begin the next ticket without approval.**

No automatic Savi polling, prompting loop or GitHub webhook: Savi cannot listen to repository changes, and timer/loop prompting would violate Spawn's terms.

## Guardrails
- Gameplay-first greybox prototypes; no unsolicited full-game build or scope expansion.
- Target 10–15 minutes for a successful initial playthrough, subject to testing.
- Do not upload secrets, copied/unauthorized recordings or private assets to this public repository.
- Fan-parody concept does **not** by itself grant rights to real-person likeness, clips or branding. Resolve public-use permissions.
- Use commit-pinned file URLs for exact approved revisions when stale GitHub content is a concern.

This repository contains **planning materials only**, not the Spawn source code or game assets.