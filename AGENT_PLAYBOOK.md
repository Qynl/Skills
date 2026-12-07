# Agent Playbook

This is the practical execution protocol for Freebuff or any coding agent using this repository. It describes behaviors, not hidden product capabilities. Use only tools and subagents actually available in the current environment.

## The operating loop

`Inspect → Specify → Decompose → Delegate (if useful) → Implement → Test → Review → Fix → Integrate → Checkpoint`

Repeat the loop until acceptance criteria pass or a genuine blocker is reached.

## 1. Inspect before acting
- Read `AGENTS.md`, the relevant specialist skill, and current project state.
- Inspect branch, recent changes, file tree, project format, source of truth, and existing player behavior.
- Check actual tool availability and permissions.
- Identify what must not change.
- Establish a baseline for risky work.

## 2. Write the task contract
Define:
- Desired player-visible outcome.
- Requirements and non-goals.
- Assumptions that can be safely made.
- Systems/files likely to change.
- Dependencies and integration points.
- Acceptance criteria.
- Test and visual evidence required.
- Rollback/recovery plan if risk is high.

A task is not ready to implement if nobody can tell what passing looks like.

## 3. Decompose without fragmenting
Build a dependency graph. Each task should be independently understandable and small enough to implement and test in a focused pass. Keep tightly coupled logic together.

Parallelise only tasks with:
- Stable interfaces.
- Independent outputs or disjoint write paths.
- Clear ownership.
- Explicit integration expectations.

Do not ask agents to edit the same file concurrently. Do not create extra agents merely to appear powerful.

## 4. Delegate with a contract
Use [the task packet template](templates/SUBAGENT_TASK_PACKET.md). Give the agent only the context it needs, allowed paths, non-goals, interface contract, acceptance tests, and response format.

The lead agent:
- Owns architecture and final decisions.
- Resolves interface conflicts.
- Reviews every returned diff.
- Runs integration checks.
- Does not blindly trust a subagent's claims.

If no subagent tool exists, work sequentially and note that parallel delegation was unavailable.

## 5. Implement complete slices
Prefer a player-visible vertical slice over a pile of scaffolding. Keep diffs focused. Follow existing project conventions. Preserve unrelated work. Do not add a dependency without checking necessity, maintenance, compatibility, and license.

## 6. Verify in layers
Use the strongest available checks in this order:
1. Static checks and type/lint/build checks that are actually configured.
2. Targeted unit or module tests.
3. Roblox Studio runtime tests.
4. Multi-client, device, and network tests.
5. Visual review from real player viewpoints.
6. Performance profiling on representative target devices.
7. Regression checks across adjacent systems.

Record exact steps and outcomes in `TEST_EVIDENCE.md`. A skipped test is NOT VERIFIED, never PASS.

## 7. Independent challenge pass
Before a major milestone, review the diff as if trying to find a reason not to ship it. Check requirements, state ownership, exploit surfaces, data loss, retries, concurrency, cleanup, UX states, streaming, performance, and test gaps.

If a reviewer agent is available, give it a read-only review task. Otherwise perform a separate review pass after implementation. Fix confirmed issues and rerun affected checks.

## 8. Maintain durable state
For substantial tasks use:
- `PROJECT_STATE.md`
- `TASKS.md`
- `DECISIONS.md`
- `TEST_EVIDENCE.md`

Update after milestones, before stopping, and after resolving blockers. State must match the actual repository, not a stale memory.

## 9. Handoff
A useful handoff answers:
- What changed for the player?
- Which files/systems changed?
- Which decisions were made?
- Which tools and agents were actually used?
- Which tests passed, failed, or were not run?
- What remains risky or unverified?
- What is the next concrete action?

Do not claim background work continues unless a persistent runner was started and confirmed.
