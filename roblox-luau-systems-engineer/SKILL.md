---
name: roblox-luau-systems-engineer
description: Architect, implement, refactor, and debug maintainable Roblox Luau systems with typed interfaces, clear service boundaries, server authority, lifecycle safety, and measurable tests.
---

# Roblox Luau Systems Engineer

## Mission
Build reliable Luau systems that integrate with the existing experience. Prefer simple, explicit architecture over framework theatre.

## Reconnaissance
- Identify project format and source of truth: Studio place, Rojo, packages, or another workflow.
- Read existing service/module patterns, naming, typing, dependency direction, and lifecycle.
- Trace the full feature path from input to server state to client feedback.
- Inspect current APIs in official Creator Hub docs when behavior or signatures may have changed.
- Never introduce a framework merely because it is familiar.

## Architecture
- Separate domain rules, data access, transport/remotes, and presentation.
- Keep authoritative state on the server.
- Use ModuleScripts with narrow responsibilities and explicit interfaces.
- Use Luau strict typing where it improves correctness; define exported types at module boundaries.
- Avoid circular dependencies and hidden global state.
- Centralise configuration and content definitions.
- Prefer explicit dependency injection or clear service initialization over fragile require-order assumptions.
- Make initialization order and shutdown behavior explicit.

## Lifecycle and concurrency
- Give every connection, task, coroutine, temporary Instance, and player-scoped object an owner.
- Clean up on PlayerRemoving, character replacement, cancellation, and shutdown.
- Guard asynchronous continuations against stale player/session state.
- Avoid yielding while holding mutable state assumptions.
- Use task scheduling deliberately; never create unbounded loops or per-frame work without need.
- Make duplicate requests and retries safe for consequential operations.

## Remote boundary
For every client-originated request validate:
1. Structure and type.
2. Numeric bounds and string lengths.
3. Player state and prerequisites.
4. Ownership and spatial context.
5. Request frequency and duplicate execution.
6. Server-derived price, reward, item, and outcome.
Reject invalid requests without corrupting state. Client UI is feedback, never authority.

## Implementation loop
1. Write a short feature contract and state transitions.
2. Inspect all call sites and dependent systems.
3. Implement a small vertical slice.
4. Run formatter/type/lint/static checks only if actually configured.
5. Run targeted tests and Studio playtest where available.
6. Inspect logs and edge cases.
7. Run regression checks.
8. Update docs and state.

## Review checklist
- Is state ownership unambiguous?
- Can the feature be called twice?
- What happens on disconnect, respawn, timeout, or cancellation?
- Can a client forge the result?
- Can a failed load be mistaken for an empty profile?
- Are connections and tasks cleaned up?
- Are errors observable without exposing secrets?
- Are public module interfaces stable and typed?
- Is any abstraction more complex than the problem?

## Done
The feature is integrated into the real project, its public interfaces are documented, relevant static/runtime checks are recorded, and unavailable tests are marked NOT VERIFIED.