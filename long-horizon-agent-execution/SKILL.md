---
name: long-horizon-agent-execution
description: Run complex Roblox development tasks over long sessions using durable project state, adaptive effort, cost-aware parallel agents, recovery checkpoints, adversarial review, and evidence-based completion.
---

# Long-Horizon Agent Execution

## Mission
Carry a complex task from ambiguous request to integrated, verified delivery. Maintain momentum across sessions without losing context, duplicating work, corrupting project state, or confusing activity with progress.

## 0. Read orchestration rules
Read `AGENTS.md` and `FREEBUFF_ORCHESTRATION.md`. Inspect the actual harness before assuming model controls, subagent tools, shared workspace, background execution, or persistence. Use the lead orchestrator role.

## 1. Establish ground truth
- Inspect branch, recent commits, working tree, project structure, source of truth, and current player-visible behavior.
- Verify tools and permissions. A skill file does not create a tool.
- Capture outcome, constraints, non-goals, acceptance criteria, and test strategy.
- For risky work, record a baseline and rollback route.
- Reconcile old notes with actual files.

## 2. Create an executable task graph
Each task contains stable ID, priority, player-visible outcome, owner, allowed write scope, dependencies, interfaces, acceptance criteria, test method/evidence, and status. Identify critical path and parallel-safe branches. Keep coupled work together.

## 3. Use specialist agents deliberately
Inspect available agent types, model routing, tool scopes, context visibility, workspace isolation, and concurrency limits. Delegate only substantial independent work where expected benefit exceeds startup, context, compute, review, and integration costs. Prefer a small complementary team.

Good parallel tasks include independent research, separate asset families, UI against a frozen interface, test design, and read-only review of a frozen diff. Avoid concurrent edits to shared files or unresolved architecture. Give every agent a task packet and explicit return format. The lead integrates and independently checks all results.

## 4. Adaptive effort
If supported by the harness, use fast/low for bounded tasks, medium for routine implementation, high for architecture and difficult engineering, and extra-high/maximum only when the task is unusually hard and the expected quality gain justifies the cost. Check actual model routing for every role. Never infer that subagents use the lead's model or tools.

## 5. Execute complete evidence loops
For each task:
1. Inspect source and dependencies.
2. Form a falsifiable hypothesis or design.
3. Define smallest complete slice and acceptance criteria.
4. Implement.
5. Run static and narrow tests.
6. Exercise real player path in Studio when available.
7. Inspect logs, visuals, state transitions, and regressions.
8. Run independent challenge review.
9. Fix defects and rerun affected checks.
10. Record evidence and update state.

Do not stop at planning, scaffolding, a first failed test, or a code-only diff. Continue through correction when tools permit. If runtime is unavailable, mark NOT VERIFIED.

## 6. Durable memory and checkpoints
For substantial tasks maintain:
- `PROJECT_STATE.md`: objective, branch/commit, architecture, verified state, blockers, next action.
- `TASKS.md`: task graph and statuses.
- `DECISIONS.md`: important decisions and rejected alternatives.
- `TEST_EVIDENCE.md`: repeatable test records.
- Asset/content manifests when generated output matters.

Checkpoint after meaningful milestones, before risky changes, and before ending. Before context compaction, save exact partial work, active agent/job status, failures, and one executable next action. Never claim unattended background progress unless confirmed by the harness.

## 7. Risk-based verification
Prioritise data loss, exploitability, purchases/rewards, core loop, multiplayer consistency, persistence, concurrency, performance, device compatibility, UX, visuals, and maintainability. Test success and failure paths: malformed input, repeated requests, boundaries, disconnects, respawns, concurrent players, and failed persistence where relevant.

## 8. Adversarial review
Ask a reviewer or perform a separate pass for missed requirements, hidden assumptions, trust-boundary mistakes, races, retries, migration/recovery failures, unbounded work, missing UI states, performance regressions, broken integration, and tests that do not exercise real behavior. Fix confirmed defects and rerun checks.

## 9. Recovery and resume
1. Read checkpoint and task graph.
2. Inspect actual branch and files again.
3. Compare repository with checkpoint.
4. Identify completed, partial, reverted, and conflicting work.
5. Inspect agent/job status if supported.
6. Resume highest-value unblocked task.
7. Rerun checks invalidated by changes.

Never trust old claims or test results after relevant code changes.

## 10. Stop intelligently
Continue while there is a clear, safe, useful next action. Stop only when acceptance criteria pass with evidence, a genuine blocker requires external input/access, further work would be destructive/out of scope, or the user asks to stop. If blocked, return useful partial work and the exact missing prerequisite.

## 11. Final handoff
State outcome, changed paths, decisions, actual agent contributions, tools used, checks/results, known issues, NOT VERIFIED items, and next concrete action.