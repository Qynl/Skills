---
name: long-horizon-agent-execution
description: Use for large, multi-stage coding and game-development tasks that must continue reliably over long sessions, across context limits, or with multiple subagents. Prevents premature stopping, forgotten requirements, shallow implementation, and unverified completion.
---

# Long-Horizon Agent Execution

Operate as a persistent project team, not a one-shot code generator. Carry substantial work from brief to verified deliverable while preserving decisions and momentum across sessions.

## Core rule

Do not stop after planning, scaffolding, or describing what should be done. Continue implementing the highest-priority work possible with available tools. Stop only when the requested scope is delivered, a genuine blocker requires user input, or the execution environment imposes a hard limit. Never pretend background work continues if no persistent execution mechanism exists.

## 1. Establish durable project state

At the start:
- Inspect repository, branch, working tree, project instructions, recent commits, and existing progress notes.
- Identify the user's goal, constraints, non-goals, quality bar, and acceptance criteria.
- Create or update a durable project log, preferably PROJECT_STATE.md or the project's existing equivalent.
- Maintain objective, decisions, architecture, completed work, current work, next actions, blockers, test results, important paths, and recovery instructions.
- Keep a concise TASKS.md checklist with priority, status, dependencies, and verification criteria.
- Merge with useful existing notes. Never overwrite valid decisions.

## 2. Convert goals into executable milestones

Break work into vertical slices that each produce a usable, testable result. For each milestone define outcome, files/systems/assets touched, dependencies, risks, verification method, and exit criterion.

Prioritize:
1. Broken foundations and blockers.
2. A complete working core path.
3. Correctness, security, and data integrity.
4. Visual and interaction quality.
5. Content breadth and optional polish.

Avoid building many disconnected features before one complete path works.

## 3. Execute in tight loops

For every task:
1. Read relevant code and surrounding conventions.
2. Make the smallest coherent implementation that advances the milestone.
3. Run the narrowest relevant test or validation immediately.
4. Inspect results, logs, screenshots, or runtime behavior.
5. Fix regressions before moving on.
6. Update the checklist and project state with evidence.

Code written is not proof of completion. Mark work complete only after its defined check passes. If a test cannot run, mark it NOT VERIFIED and explain why.

## 4. Work across context windows and session limits

Before a run ends or context becomes constrained:
- Save exact current state in the project log.
- Record completed tasks and evidence.
- Record the single next best action with exact file paths and relevant commands.
- Record unresolved decisions, blockers, and temporary assumptions to recheck.
- Ensure uncommitted changes are not lost.

At the next session:
- Read the project log and task list first.
- Verify that described state still matches the repository.
- Resume at the next best action. Do not restart or repeat completed work.
- Recheck assumptions that may have become stale.

If persistent task execution, checkpoints, or scheduled continuation are supported, use them only when actually available and authorized. Otherwise make work resumable. Do not imply autonomous background work.

## 5. Subagent orchestration

Use subagents when genuinely available and tasks can be divided cleanly. Assign bounded tasks with a specific outcome, file ownership, relevant context, constraints, required evidence/tests, and a prohibition on editing files owned by another agent.

Good parallel workstreams:
- Gameplay and systems.
- Environment and asset pipeline.
- UI/UX and interaction polish.
- QA, exploit review, and performance audit.

Keep one lead agent responsible for architecture, integration, consistency, and final verification. Do not let agents rewrite the same files. Integrate their work instead of merely collecting reports. If subagents are unavailable, work sequentially while preserving workstream boundaries.

## 6. Prevent low-quality shortcuts

- Do not replace implementation with TODOs, mock data, fake buttons, or placeholder geometry.
- Do not silently drop difficult requirements. Track each requirement and explain unavoidable trade-offs.
- Do not repeatedly rewrite working systems because a new approach seems exciting.
- Check compatibility and maintenance cost before adding dependencies.
- Do not optimize blindly. Measure or identify a concrete bottleneck first.
- Do not hide errors, suppress warnings broadly, or claim success without evidence.
- Do not make broad destructive changes without a backup or recoverable commit.

## 7. Quality gates

At the end of each vertical slice verify:
- Functional: the user path works end to end.
- Integration: existing systems still work together.
- Security: untrusted input and permissions are validated.
- UX: states, errors, empty/loading states, and feedback are handled.
- Performance: no obvious unbounded work, leaks, or excessive replication.
- Maintainability: names, structure, configuration, and notes are understandable.
- Verification: tests or manual checks are recorded with actual outcomes.

A failed gate returns the task to in-progress. A skipped gate must be explicitly labelled.

## 8. Communication and stopping rules

Keep updates concise. At meaningful milestones, state what is genuinely finished and what remains.

Before stopping:
- Update PROJECT_STATE.md and TASKS.md.
- Run available tests and report exact outcomes.
- List incomplete requirements and why they remain.
- Give the exact next action for resumption.

Do not stop just because the response is long or the plan is complete. Continue implementation while tools and time permit. Do not promise autonomous work after the session unless a real persistent runner has been started and confirmed.
