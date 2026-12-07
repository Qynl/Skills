# Subagent Team Blueprints

Use these patterns with Freebuff's real subagent tools. The documented limits are up to six helpers in one spawn request and up to twenty concurrent code subagents in Projects access. Full code subagents are not available in every mode or plan. These are ceilings, not targets.

## Spawn strategy

1. Inspect available spawn/wait/message/inspect/cancel tools and actual limits.
2. Confirm which agents can edit, which tools they inherit, model routing, context visibility, and workspace isolation.
3. Freeze interfaces before parallel implementation.
4. Start with two or three complementary helpers. Expand only if independent work remains.
5. Keep the lead responsible for product decisions, architecture, integration, and final verification.
6. Respect root-only spawning or other runtime restrictions. Never ask a helper to spawn more helpers unless explicitly supported.
7. Do not leave active work uncollected. Wait for results, inspect artifacts, and integrate.

## Recommended teams

### New game / major overhaul
- Lead: Orchestrator / Production Director.
- Researcher: references, platform constraints, competitor patterns, technical unknowns.
- Architect: core loop, service boundaries, data model, dependency graph.
- World Artist: region composition, modular asset strategy, visual target.
- QA Reviewer: acceptance criteria, risk model, test plan.

The World Artist and Architect should not both own the same specification file. Give each separate output paths or make one read-only.

### Large feature with independent slices
- Lead: owns interface contracts and integration.
- Implementer A: server service and data model.
- Implementer B: UI slice against frozen service contract.
- Researcher: API/library investigation, read-only.
- QA Reviewer: independent test cases and diff review.

Never let two agents edit the same file. If the feature is tightly coupled, use one implementer and a reviewer instead.

### Large world / content production
- Lead: art direction, scale, and quality gate.
- Terrain specialist: terrain/heightmap pipeline.
- Asset specialist: modular kits and import manifests.
- Content specialist: deterministic placements and region definitions.
- QA: collision, traversal, seams, streaming, performance, and import checks.

First prove one representative region end-to-end. Do not parallelise mass production before its visual and technical quality bar is approved.

### Difficult bug
- Lead: reproduce and own the hypothesis.
- Researcher: inspect relevant APIs/history, read-only.
- QA: create independent reproduction and regression cases.
- Implementer: fix the smallest confirmed root cause.

Do not spawn a crowd for a local bug.

### Release hardening
- Lead: freeze release candidate and own go/no-go.
- QA: regression and failure-mode pass.
- Security reviewer: trust boundaries, secrets, remote validation, data integrity.
- Build/release engineer: reproducible build, versioning, rollback, artifact checks.

No agent may publish or change production state without explicit user approval.

## Required task packet

Use `templates/SUBAGENT_TASK_PACKET.md`. Add:
- Exact goal and one deliverable.
- Read-only or write permission.
- Exact allowed and forbidden paths.
- Interfaces and assumptions.
- Evidence required.
- Deadline/stop condition where supported.
- Return format: summary, files, tests, risks, unresolved questions.

## Coordination protocol

- **Before spawn:** lead publishes a short shared brief and interface contract.
- **During work:** agents report blockers early; do not let them independently redefine scope.
- **On return:** inspect actual diff and evidence, not just summary.
- **Integration:** merge in dependency order, run combined tests, update docs and state.
- **After integration:** reviewer checks the final combined result, not only individual branches.

## Concurrency budget

Use this decision rule:
- 0 helpers: tiny or tightly coupled work.
- 1 helper: independent research or review.
- 2–3 helpers: separate substantial workstreams.
- 4–6 helpers: only when each has a clean boundary and integration capacity exists.
- More than 6: only through multiple supported calls, within the actual concurrent limit, and only if root/runtime policy permits.

If helper agents are unavailable, switch to sequential execution and record the limitation. Never simulate parallelism in prose.
