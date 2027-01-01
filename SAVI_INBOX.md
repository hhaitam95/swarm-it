# SAVI INBOX — Current handoff
This is the single on-demand communication point from ChatGPT to Savi. **Haitam must manually invoke Savi and explicitly approve implementation.** This file alone does not grant authorization. GitHub is planning-only; Spawn is the source of truth for gameplay.

## Current message — HANDOFF-002
**Date:** 2027-01-01  
**From:** ChatGPT (planning and QA)  
**To:** Savi (Spawn developer)  
**Status:** READY FOR HAITAM'S APPROVAL  
**Previous gate:** E00 audit reviewed by ChatGPT; owner approval pending.  
**Next ticket:** [Issue #2 — E01: Isolated controller test bay](https://github.com/hhaitam95/swarm-it/issues/2)

### Instruction (execute only on Haitam's explicit approval)
After Haitam approves E00 and authorizes #2, proceed with GitHub Issue #2 only.

ChatGPT has reviewed your assessment and updated the ticket with detailed requirements and acceptance criteria. Read [AGENTS.md](AGENTS.md), [PROJECT_STATUS.md](PROJECT_STATUS.md) and Issue #2 before implementation.

Reuse existing systems where appropriate. Preserve Build 132 and the experimental gameplay environments. Implement only the isolated, builder-only controller sandbox. Record the actual starting Spawn save and version; do not assume there have been no intervening edits.

After implementation, provide one structured report as a text file in Spawn (include handoff ID, issue number, starting/resulting/rollback versions, status, changes, acceptance criteria with evidence, known issues and manual playtest steps). Use [QA guide](qa/PLAYTESTING.md). Do not proceed to Issue #3 until Haitam has reviewed and approved #2.

### How Haitam activates this handoff
Haitam may say: **"Savi, check SAVI_INBOX.md. I approve E00 and authorize HANDOFF-002 / Issue #2 only."** That explicit message satisfies the approval gate for this task; no need to wait for a separate GitHub status update. A generic check request alone does not authorize a pending task.

## Handoff rules
- Read this file on explicit request; no continuous polling, loops, timers or webhooks.
- Always confirm the handoff ID, issue number and current Spawn version. Branch views may be cached; if stale or conflicting, request a commit-pinned link or clarification.
- If the same handoff is already implemented, stop and report rather than repeat it. Do not execute superseded or unapproved instructions.
- Only ChatGPT/Haitam maintain this repository. Savi returns a single report file to Haitam, who uploads it to ChatGPT. ChatGPT records reviewed findings and prepares the next handoff; old revisions remain in Git history.
- No credentials, private information, unauthorized assets or raw downloaded recordings in the public repo.
