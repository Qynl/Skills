# Freebuff High-Performance Orchestration Protocol

This document is the operational control layer for Freebuff and compatible agent harnesses. It is designed for demanding, long-running Roblox production. It is model-agnostic: use only model controls, subagent tools, background execution, files, terminals, Studio, and integrations actually exposed by the current harness.

## Core objective

Maximise verified player-visible progress per unit of time, context, and compute. Do not maximise agent count, prompt length, plans, or file count.

The lead agent owns the result. Specialist agents are temporary execution capacity, not independent product owners.

## 1. Runtime capability discovery

At the start of a substantial task, inspect and record:

| Capability | What to establish |
|---|---|
| Main model | Actual model name and available reasoning/effort controls |
| Subagents | Spawn, message, wait, inspect, cancel, resume, limits |
| Agent model routing | Which model each role actually uses |
| Shared context | What each agent can and cannot see |
| Workspace | Shared checkout, isolated worktrees, branches, file permissions |
| Persistence | Durable files, memory, task state, session recovery |
| Execution | Terminal, code runner, Studio, Blender, browser, asset tools |
| Background work | Whether jobs continue after the current turn/session |
| Evidence | Logs, screenshots, test output, artifacts, commits |

Run a tiny non-destructive proof for any capability that is critical to the task. Documentation or a prompt mentioning a tool is not proof of access.

Write the capability inventory into `PROJECT_STATE.md`. Use UNKNOWN until tested. Never silently assume an agent has the lead's context or permissions.

## 2. Adaptive reasoning and model routing

If the harness exposes effort controls, calibrate them rather than choosing the maximum for every task.

- **Low / fast:** file discovery, simple lookup, formatting, bounded mechanical edits, straightforward asset cataloguing.
- **Medium:** normal feature implementation, code review, routine debugging, standard research.
- **High:** architecture, unfamiliar APIs, complex bugs, multiplayer state, persistence, large environment pipelines, integration.
- **Extra-high / maximum:** only for unusually difficult, high-impact problems where measured quality improves enough to justify latency and compute.

Use a strong lead for architecture, ambiguity resolution, integration, and final decisions. Smaller/faster agents can handle well-specified bounded work such as reference gathering, test-case enumeration, asset metadata, or isolated implementation. Verify actual model routing; never assume a role is running on a particular model.

A high-effort lead does not excuse weak tests. Effort is a resource setting, not evidence.

## 3. Delegation economics

Spawn a subagent only when all are true:
1. The work is substantial enough to benefit from independent execution.
2. It can proceed without repeatedly blocking on another task.
3. Its write scope or output is isolated.
4. The integration contract is clear.
5. The expected time/quality gain exceeds startup, context, review, and integration costs.

Prefer a small team of complementary agents over a crowd of overlapping generalists.

### Good delegation
- Research separate technical questions in parallel.
- Build a UI slice against a frozen interface contract while another agent owns the service.
- Generate separate region/asset families with separate output manifests.
- Have QA independently review a frozen diff.
- Design test cases while implementation proceeds.

### Bad delegation
- Multiple agents edit the same file or service.
- Several agents independently redesign the same architecture.
- Agents are spawned for trivial tasks.
- Every agent receives the entire project context unnecessarily.
- The lead delegates all thinking and then accepts results without review.
- Agents report "done" without changed paths and evidence.

### Concurrency policy
Start with 2–3 parallel agents for a substantial task. Increase only if the task graph proves there are more independent branches and the harness can integrate them safely. Keep one lead, one implementation owner per write boundary, and a separate reviewer for important milestones. Do not exceed harness limits.

## 4. Task packets are contracts

Every delegated task must include:
- Objective and player-visible outcome.
- Relevant context and source-of-truth paths.
- Exact allowed write paths.
- Forbidden paths and non-goals.
- Interface/schema contract.
- Dependencies and upstream decisions.
- Acceptance criteria.
- Tests and evidence required.
- Stop condition and escalation rule.
- Required return format.

Subagents do not automatically see the original conversation. Include the user requirements they need. Do not invent user approval or broaden permissions in a task packet.

Use `templates/SUBAGENT_TASK_PACKET.md`.

## 5. Execution modes

Choose one mode per task. Modes can change as the task evolves.

### DISCOVERY
Use when project state, requirements, APIs, or tool capabilities are unknown.
- Inspect before editing.
- Research only questions that change implementation decisions.
- Produce a compact findings/assumptions/risk brief.
- End discovery with a recommended first vertical slice.

### BUILD
Use when acceptance criteria and interfaces are sufficiently clear.
- Implement complete vertical slices.
- Run the narrowest useful check immediately.
- Keep the lead informed of blockers and interface changes.
- Do not stop at scaffolding or a plan.

### DEBUG
Use when a defect exists.
- Reproduce first.
- Record expected vs actual behavior.
- Trace the source of truth and call chain.
- Form a falsifiable hypothesis.
- Change the smallest root cause.
- Add a regression test and rerun it.

### REVIEW
Use when checking a milestone or agent contribution.
- Freeze the diff.
- Reviewer gets requirements, diff, and test evidence, not the implementer's self-assessment as truth.
- Return severity-ranked findings with reproduction and evidence.
- Lead decides and verifies fixes.

### RECOVERY
Use after interruption, context loss, agent failure, or partial edits.
- Re-inspect actual repository state.
- Compare it with checkpoint and task graph.
- Detect uncommitted/partial/conflicting work.
- Preserve good work, recover from evidence, and resume the critical path.

## 6. The high-performance work loop

For every task, repeat:

1. **Orient:** inspect relevant code, files, behavior, dependencies, and constraints.
2. **Define:** write acceptance criteria and a test plan.
3. **Decompose:** identify the critical path and parallel-safe branches.
4. **Assign:** give each owner a bounded contract.
5. **Execute:** implement the smallest complete slice.
6. **Observe:** run tests, inspect logs, inspect rendered output, profile when relevant.
7. **Challenge:** conduct an independent review for missed requirements and failure modes.
8. **Repair:** fix confirmed issues and rerun affected checks.
9. **Integrate:** reconcile interfaces and test the combined feature.
10. **Checkpoint:** persist exact state and the next action.

Do not repeat planning when a task is already clear. Do not ask the user to approve routine reversible steps. Ask only when a consequential choice cannot safely be inferred, or an action is destructive, costly, public, or irreversible.

## 7. Progress reporting

For long tasks, report meaningful milestones, not constant narration. Each update should state:
- Completed outcome.
- Evidence obtained.
- Current blocker or risk.
- Next concrete action.

Never say "working in the background" unless the harness confirms a persistent process is running. If a turn is ending, checkpoint before handoff.

## 8. Context and memory management

Keep durable project facts outside the conversation:
- Objective and constraints.
- Architecture and source of truth.
- Stable IDs and interfaces.
- Decisions and rejected alternatives.
- Current task statuses.
- Exact test evidence.
- Known defects and next action.

Do not dump the entire conversation into memory. Summarise decisions and facts that will change future work. Keep ephemeral reasoning out of durable project state.

Before context compaction or session end:
1. Save current state and commit/branch.
2. Mark each task accurately.
3. Record partially completed work and exact files.
4. Record failed tests and their output.
5. Write one executable next action.
6. State whether any background agents/jobs are truly still active.

On resume, verify notes against the repository before acting.

## 9. Integration discipline

In shared workspaces, coordinate writes explicitly. In isolated worktrees, require commit/patch identifiers and merge in dependency order. Never assume an agent's files are integrated merely because its task returned success.

After integration:
- Inspect the final diff.
- Check interface compatibility.
- Run tests invalidated by integration.
- Check duplicate files, stale references, and documentation drift.
- Verify generated assets have source/manifests.
- Confirm no unrelated changes were introduced.

## 10. Stop conditions

Continue when there is a safe, valuable next step. Stop only when:
- Acceptance criteria pass with appropriate evidence.
- A real blocker requires unavailable access or a user decision.
- Further action would be destructive, public, costly, or outside scope.
- The user asks to stop.

If blocked, return the useful partial work and the exact missing prerequisite. Do not disguise NOT VERIFIED as success.

## 11. Completion contract

A task is complete only when:
- The requested player-visible behavior exists in the actual project.
- Relevant acceptance criteria pass.
- The integrated result has been checked.
- Known issues and unverified areas are explicit.
- Project state and handoff are current.

Report the exact status using the repository evidence vocabulary.