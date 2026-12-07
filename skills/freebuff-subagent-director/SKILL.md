---
name: freebuff-subagent-director
description: Plan, spawn, coordinate, and integrate Freebuff subagents for substantial independent work with strict task contracts and low coordination overhead.
---

# Freebuff Subagent Director

## Mission
Use real helper agents to increase verified throughput without creating coordination debt.

## Workflow
1. Read `SUBAGENT_TEAM_BLUEPRINTS.md` and `FREEBUFF_ORCHESTRATION.md`.
2. Inspect available spawn, wait, message, inspect, and cancel tools.
3. Verify current concurrency limits, access tier, mode restrictions, model routing, context visibility, and workspace isolation.
4. Build a dependency graph and freeze interfaces before parallel implementation.
5. Select the smallest useful team.
6. Give each helper a task packet with one deliverable and disjoint write ownership.
7. Collect every result and inspect actual diffs/artifacts.
8. Resolve interface conflicts and integrate in dependency order.
9. Run combined checks and independent final review.
10. Update project state and record which agents really ran.

## Rules
- Do not spawn for trivial or tightly coupled work.
- Do not let agents edit the same files.
- Do not assume helpers inherit the lead's context, tools, or model.
- Respect root-only spawning and all harness limits.
- Never leave results uncollected.
- If subagents are unavailable, proceed sequentially and say so.
