# Agent Playbook

This is the practical execution protocol for Freebuff and compatible coding agents. It describes behaviors, not hidden product capabilities. Use only tools and subagents actually available in the current environment.

**Read first:** [AGENTS.md](AGENTS.md) and [FREEBUFF_ORCHESTRATION.md](FREEBUFF_ORCHESTRATION.md).

## Operating loop

`Orient → Specify → Decompose → Assign → Build → Observe → Challenge → Repair → Integrate → Checkpoint`

Repeat until the acceptance criteria pass or a genuine blocker is reached.

## 1. Orient
- Inspect repository, branch, recent changes, source of truth, and current behavior.
- Read current project state and reconcile it with actual files.
- Inspect available tools, model/effort controls, subagents, workspace isolation, and background-job behavior.
- Establish a baseline for risky work.

## 2. Specify
Define player-visible outcome, requirements, non-goals, assumptions, files/systems likely to change, dependencies, acceptance criteria, tests, and rollback route if needed. A task is not ready when nobody can tell what passing looks like.

## 3. Decompose
Build a dependency graph. Identify critical path and parallel-safe branches. Keep coupled work together. Use a small complementary team, not a crowd. Delegate only when expected time/quality gain exceeds context, compute, review, and integration cost.

## 4. Assign
Use [the subagent task packet](templates/SUBAGENT_TASK_PACKET.md). Every agent gets only the context it needs, allowed paths, forbidden changes, interfaces, tests, stop conditions, and response format. Never assume agents can see the original user conversation.

The lead:
- Owns architecture and final decisions.
- Resolves interface conflicts.
- Reviews every returned diff.
- Integrates in dependency order.
- Runs final checks.

If no subagent tool exists, work sequentially and note parallel delegation was unavailable.

## 5. Build
Implement complete vertical slices. Keep diffs focused. Follow existing project conventions. Preserve unrelated work. Do not add a dependency without checking necessity, maintenance, compatibility, and license. Once acceptance criteria are clear, do not keep planning instead of building.

## 6. Observe
Verify in layers using what actually exists:
1. Static checks and configured lint/type/build checks.
2. Targeted unit/module tests.
3. Roblox Studio runtime tests.
4. Multi-client, device, and network tests.
5. Visual review from real player viewpoints.
6. Performance profiling on representative target devices.
7. Regression checks across adjacent systems.

Record exact steps and outcomes in `TEST_EVIDENCE.md`. A skipped test is NOT VERIFIED, never PASS.

## 7. Challenge and repair
Before a major milestone, review the diff as if trying to find a reason not to ship it. Check missed requirements, state ownership, exploit surfaces, data loss, retries, concurrency, cleanup, UX states, streaming, performance, and test gaps. Use a read-only reviewer agent when available. Fix confirmed defects and rerun affected checks.

## 8. Integrate
Inspect all agent changes. Resolve duplicate or conflicting work. Check public interfaces, schema compatibility, stale references, generated asset manifests, and documentation drift. Rerun tests invalidated by integration.

## 9. Maintain durable state
For substantial work use:
- `PROJECT_STATE.md`
- `TASKS.md`
- `DECISIONS.md`
- `TEST_EVIDENCE.md`

Update after milestones, before stopping, and after blockers. Before context compaction, record exact partial work and next action. Never claim background work continues unless a persistent process was confirmed.

## 10. Handoff
State what changed for the player, changed paths, decisions, actual tools/agents used, checks and outcomes, known risks, unverified items, and next concrete action. Do not claim completion because a plan or code diff exists.

## Mode selection
Use DISCOVERY when critical facts are unknown, BUILD when interfaces and criteria are clear, DEBUG when reproducing a defect, REVIEW for independent challenge, and RECOVERY after interruption. See [the full orchestration protocol](FREEBUFF_ORCHESTRATION.md).