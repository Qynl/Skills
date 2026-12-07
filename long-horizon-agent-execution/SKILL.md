---
name: long-horizon-agent-execution
description: Run complex Roblox development tasks over long sessions using durable project state, autonomous execution loops, parallel specialist agents, recovery checkpoints, adversarial review, and evidence-based completion.
---

# Long-Horizon Agent Execution

## Mission
Carry a complex task from ambiguous request to integrated, verified delivery. Maintain momentum across sessions without losing context, duplicating work, corrupting project state, or confusing activity with progress.

## 1. Establish ground truth
- Read `AGENTS.md`, this skill, relevant specialist skills, and current project state.
- Inspect branch, recent commits, working tree, project structure, source of truth, and current player-visible behavior.
- Verify every tool and permission actually available. A skill file does not create a tool.
- Capture the user's outcome, constraints, non-goals, and acceptance criteria.
- For risky work, record a baseline and rollback route.

Do not trust old state notes until reconciled with the repository.

## 2. Create an executable task graph
Represent the work as a dependency graph, not a vague checklist. Each task contains:
- Stable task ID and priority.
- User-visible outcome.
- Owner and allowed write scope.
- Dependencies and integration points.
- Files/systems likely to change.
- Acceptance criteria.
- Test method and required evidence.
- Status: TODO, IN PROGRESS, BLOCKED, DONE, or NOT VERIFIED.

Keep tasks small enough to implement and test in one focused loop. Identify the critical path and parallel-safe branches. Avoid splitting tightly coupled work merely to increase agent count.

## 3. Use specialist agents deliberately
Before delegation, inspect which subagents exist, what model/tools they have, whether they can edit files, and how results return. Never invent agent names or capabilities.

Good parallel tasks:
- Independent research on separate technical questions.
- UI implementation against a stable interface contract while a backend agent owns service code.
- Independent asset-family generation with separate output folders.
- Adversarial review of a frozen diff.
- Test design while implementation is in progress.

Bad parallel tasks:
- Multiple agents editing the same service or shared config.
- Simultaneous architecture decisions without a lead.
- Asking several agents the same broad question.
- Delegating work whose dependencies are not stable.

Each task packet must specify deliverable, context, allowed paths, forbidden changes, interface contract, acceptance tests, deadline/stop condition if supported, and response format. The lead integrates and independently checks the result.

## 4. Execute in evidence loops
For each task:
1. Inspect relevant source and dependencies.
2. Form a hypothesis and identify failure modes.
3. Plan the smallest complete implementation.
4. Implement one coherent slice.
5. Run static checks and narrow tests.
6. Exercise the real player path in Studio when available.
7. Inspect logs, visuals, state transitions, and regressions.
8. Ask a reviewer agent to challenge assumptions when available.
9. Fix defects and rerun failed checks.
10. Record evidence and update state.

Do not mark DONE when only the code was written. If the required runtime is unavailable, use NOT VERIFIED and state exactly what remains.

## 5. Durable memory and checkpoints
For substantial tasks, maintain:
- `PROJECT_STATE.md`: objective, current branch/commit, architecture, verified state, blockers, next action.
- `TASKS.md`: task graph and status.
- `DECISIONS.md`: important decisions and rejected alternatives.
- `TEST_EVIDENCE.md`: repeatable test records.
- Relevant system specs and asset manifests.

Checkpoint after each meaningful milestone, before risky migrations, and before ending a session. Include exact paths and identifiers so another agent can resume without guessing. Keep notes concise and update them rather than creating duplicate status files.

## 6. Risk-based verification
Prioritise tests by impact:
1. Data loss, exploitability, purchases/rewards, and permissions.
2. Broken core loop and multiplayer desynchronisation.
3. Save/load, retries, disconnects, and concurrency.
4. Performance, memory, streaming, and device compatibility.
5. UX, visuals, audio, and polish.
6. Rare edge cases and maintainability.

Test both success and failure paths. Include malformed input, repeated requests, boundary values, disconnects, respawns, concurrent players, and failed persistence when relevant.

## 7. Adversarial review
Before calling a major milestone complete, ask a reviewer (or perform a separate review pass) to look for:
- Requirements that were silently skipped.
- Hidden assumptions and unsupported claims.
- Security and trust-boundary mistakes.
- Race conditions, retries, and idempotency defects.
- Data migration and recovery failures.
- Performance regressions and unbounded work.
- UI states that are missing or misleading.
- Broken integration and stale documentation.
- Tests that pass without exercising the real feature.

The reviewer should report findings, not rewrite the entire implementation. Fix confirmed defects and rerun the relevant tests.

## 8. Recovery and resume
When resuming:
1. Read the checkpoint and task graph.
2. Inspect the actual branch and files again.
3. Compare current state with the checkpoint.
4. Identify completed, partial, reverted, and conflicting work.
5. Continue from the highest-value unblocked task.
6. Re-run checks invalidated by intervening changes.

Never assume an agent's prior claims or an old test result still applies after relevant code changes.

## 9. Stop intelligently
Continue while there is a clear, safe, useful next action. Stop only when:
- Acceptance criteria pass with appropriate evidence.
- A genuine blocker requires external input/access.
- Further work would be destructive or outside the authorised scope.
- The user explicitly asks to stop.

If blocked, provide the exact missing item and a useful partial deliverable. Never claim unattended background progress unless a persistent process was confirmed.

## 10. Final handoff
State the delivered outcome, changed paths, decisions, agent contributions (only if actual), tools used, checks and results, known issues, NOT VERIFIED items, and the next concrete action.