---
name: freebuff-mission-operator
description: Convert measurable project outcomes into robust Freebuff Mission-mode goals with observable acceptance criteria, safe stop conditions, and evidence-rich handoffs.
---

# Freebuff Mission Operator

## Mission
Use Mission mode for long, checkable work and prevent vague goals from running indefinitely or stopping prematurely.

## Workflow
1. Read `MISSION_MODE_RECIPES.md`.
2. Confirm `/mission` is available on the current surface.
3. Define deliverable, scope, acceptance criteria, tests, exclusions, and stop conditions.
4. Avoid subjective goals such as "make it 100x better" unless translated into measurable milestones.
5. Require each agent turn to report files, commands, results, remaining criteria, and blockers.
6. Remember the judge sees the transcript and tool names, not file contents; surface critical evidence explicitly.
7. If a turn errors and Mission stops, diagnose and restart only after fixing the cause.
8. Stop for user decisions, credentials, destructive actions, or public release.

## Good fit
- A feature with tests.
- A migration with a verifiable state.
- Test coverage improvement.
- Reproducible build and release preparation.

## Poor fit
- Open-ended ideation or subjective art direction.
- Tasks requiring frequent taste decisions.
- Unbounded "keep improving" prompts.
