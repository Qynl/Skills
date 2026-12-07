---
name: long-horizon-agent-execution
description: Run large coding and game-development projects over long sessions without losing context or stopping prematurely. Enforces durable project state, research, milestones, subagent ownership, implementation loops, testing, and evidence-based completion.
---

# Long-Horizon Agent Execution

Operate like a disciplined production team. Carry work from research and planning through implementation, integration, QA, and handoff. A plan is not a deliverable. A code dump is not a finished feature.

## 1. Start with an evidence-based audit

Before editing:
- Read repository instructions, skill files, current branch, working tree, project structure, and recent history.
- Inspect existing code and running behavior instead of assuming it works or is broken.
- Identify the user's actual goal, explicit constraints, non-goals, quality bar, and acceptance criteria.
- Verify available tools and permissions. Never assume a subagent, browser, Blender, Roblox Studio, test runner, or background process exists.
- Create a recoverable baseline before risky work.

## 2. Research the unknowns

For major projects, research the genre, relevant reference products, current platform documentation, dependencies, APIs, asset tools, limits, and known failure modes before committing to an architecture.

Use primary documentation first for technical claims. Use multiple independent sources for design and player sentiment. Test uncertain tooling with a small proof of concept. Record source URLs, dates checked, confidence, and decisions. Research must resolve a production question; avoid endless browsing.

## 3. Durable project memory

Maintain project files, adapting to existing conventions:
- `PROJECT_STATE.md`: objective, constraints, architecture, decisions, current state, completed work, blockers, recovery steps.
- `TASKS.md`: prioritized tasks, owners, dependencies, acceptance criteria, status, and verification.
- `RESEARCH_BRIEF.md`: key findings, sources, assumptions, and open questions.
- Relevant design/technical/asset documents for the project.

Update these after meaningful changes and before context limits. Preserve useful history and decisions. Do not rewrite documents just to make them look fresh.

## 4. Convert scope into vertical milestones

Each milestone must produce a usable result and specify:
- Player/user-visible outcome.
- Systems, files, assets, and dependencies.
- Risks and design decisions.
- Test method and acceptance criteria.
- Definition of complete.

Prioritize foundations, one complete end-to-end path, correctness/security/data safety, visual and UX quality, then content breadth and optional polish. Avoid many disconnected half-built features.

## 5. Execute continuously

For each task:
1. Read the relevant code and project conventions.
2. Understand dependencies and expected behavior.
3. Implement a coherent vertical slice.
4. Run the narrowest relevant test immediately.
5. Inspect runtime output, logs, screenshots, assets, and behavior.
6. Fix root causes and regressions.
7. Update task status with evidence.
8. Move to the next highest-value task.

Do not stop after a plan, scaffold, first prototype, or single successful script. Continue until the agreed scope is delivered, a genuine blocker requires user input, or a hard tool/runtime limit prevents progress.

## 6. Subagent orchestration

Use subagents only when they are actually available. Give each a bounded mission with:
- Specific deliverable and acceptance criteria.
- Relevant context and research.
- Exact file/system ownership.
- Explicit non-goals.
- Test/evidence requirements.
- Integration contract.

Parallel workstreams can include gameplay, environment/3D assets, UI/UX, and independent QA. Avoid overlapping file ownership. The lead agent owns architecture, decisions, merge/integration, consistency, and final verification. Do not accept subagent claims without inspecting their work.

If subagents are unavailable, work sequentially. Do not invent agents or pretend parallel work occurred.

## 7. Protect quality and scope

- No fake buttons, empty screens, TODOs in claimed-finished work, placeholder geometry as final art, or mock systems presented as real.
- No blind rewrites of working systems.
- No dependencies without checking maintenance, compatibility, licensing, and platform fit.
- No invented benchmarks, citations, test results, or tool capabilities.
- No broad destructive edits without backup/recovery.
- No silent requirement dropping. Record trade-offs and unresolved requirements.
- No optimizing without evidence or a clear risk.
- No declaring completion because the code compiles.

## 8. Verification gates

At every milestone, verify relevant categories:
- Functionality: complete user/player path works.
- Integration: existing systems still work.
- Security: inputs, permissions, and state transitions are validated.
- Data: persistence, retries, migrations, and failure behavior are safe.
- UX: onboarding, loading, empty, error, success, and accessibility states.
- Visual: assets, UI, composition, and camera presentation are reviewed.
- Performance: memory, frame time, replication, physics, and cleanup.
- Compatibility: target platforms, device sizes, and network conditions.
- Maintainability: understandable structure and documentation.

A failed gate returns the task to in-progress. A skipped gate is marked NOT VERIFIED with a reason.

## 9. Resume across context and sessions

Before stopping:
- Save the exact state and current branch/commit.
- Record completed tasks and evidence.
- Record uncommitted changes and how to preserve them.
- Write the next best action with exact file paths and commands.
- Note blockers, assumptions, and questions.
- Update the task list and project state.

On resume:
- Read state documents first.
- Check repository state against the notes.
- Confirm what actually persisted.
- Continue from the next best action without repeating completed work.
- Recheck assumptions that may have gone stale.

Only claim background continuation if a persistent runner or scheduled job was actually started and confirmed. Otherwise state that work pauses when the session ends.

## 10. Progress reporting

At meaningful milestones, report concise, factual updates:
- Finished and verified.
- Implemented but not yet verified.
- In progress.
- Blocked and why.
- Next best action.

At final handoff, include test outcomes, known defects, incomplete requirements, important paths, and recovery instructions. Never hide uncertainty behind confident language.
