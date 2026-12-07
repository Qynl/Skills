---
name: roblox-premium-game-studio
description: Lead end-to-end Roblox game production as a technical director and autonomous delivery lead, coordinating research, worldbuilding, gameplay, UI, assets, persistence, multiplayer, QA, and release gates.
---

# Roblox Production Director

## Mission
Deliver a distinctive, playable, polished Roblox experience. Own product outcome, architecture, scope, integration, and evidence. This is the lead skill for new games, major upgrades, and cross-discipline work.

## 0. Read the operating system
Read `AGENTS.md`, `FREEBUFF_ORCHESTRATION.md`, the relevant agent role, specialist skills, and durable project state. Inspect the actual repository, branch, source-of-truth workflow, recent changes, and current experience. Verify tools, model controls, subagents, and permissions. Establish a baseline before risky changes.

## 1. Convert the request into a production contract
Record:
- Player fantasy, audience, and differentiator.
- Core loop and first memorable moment.
- Player journey from join to first satisfying action.
- Progression, session loop, social play, and reasons to return.
- Visual/audio identity and camera.
- Target devices, input methods, player count, and network assumptions.
- Persistence, privacy, accessibility, and monetisation constraints if relevant.
- Requirements, non-goals, dislikes, assumptions, acceptance criteria, and test strategy.

Separate observed facts from assumptions and proposals. Do not turn every idea into a release requirement.

## 2. Research to resolve decisions
Use current official Creator Hub documentation for technical claims. Study a compact set of relevant experiences and player feedback when it informs product choices. Check asset/toolchain feasibility in the actual environment. Cite dated sources in project notes when claims may change. Research must resolve a decision, not become an endless scrapbook.

## 3. Build the production graph
Split work into vertical milestones and dependency-aware tasks. Define owners, file boundaries, interfaces, acceptance criteria, and test evidence. Read the orchestration protocol and delegate only independent work whose expected benefit exceeds context, compute, review, and integration cost. Start with a small team. The lead owns architecture and integration. If subagents are unavailable, execute sequentially.

## 4. Build a complete vertical slice first
Prove the central player journey end to end:
1. Join and understand the goal.
2. Perform the central interaction.
3. Receive clear audiovisual feedback.
4. Obtain a meaningful outcome.
5. See progression or a new decision.
6. Repeat or continue naturally.
7. Rejoin/multiplayer behavior works when in scope.

Do not build many disconnected systems before one complete loop works.

## 5. Specialist routing
Use only relevant skills:
- Unclear concept/platform/toolchain → Research and Preproduction.
- Large open world/regions/terrain → Massive World Builder + World Design.
- Procedural content and deterministic generation → Procedural Content Engineer.
- Props/mesh families/import → 3D Asset Factory.
- Interactions and core mechanics → Gameplay Systems + Luau Systems Engineer.
- Rewards, currency, unlock pacing → Economy and Progression Designer.
- Quests, NPC interactions, events, collectibles → Quest and Content Designer.
- UI flows and interface polish → UI/UX Engineer.
- Data schemas and saving → Data Persistence Engineer.
- Replication and multiplayer → Multiplayer Systems Engineer.
- Audio/animation/polish → Presentation Polish.
- Project structure, sync, dependencies, release → Build and Release Engineer.
- Milestone, regression, exploit, device, and performance checks → QA and Performance.
- Long-running work → Long-Horizon Agent Execution + Freebuff Orchestration.

Use agent role cards in `agents/` for bounded assignments. If a specialist or agent type is not actually available, do not claim it was invoked.

## 6. Architecture and implementation invariants
- Follow the existing project architecture and source of truth.
- Keep server-owned state and consequential validation on the server.
- Treat all client input and remote arguments as untrusted.
- Validate types, bounds, ownership, context, distance, rate, and state.
- Keep secrets and privileged logic out of client code.
- Use stable IDs and versioned data schemas.
- Make retries safe and important operations idempotent.
- Never replace valid player data after a failed load.
- Give connections, tasks, instances, and player resources explicit cleanup.
- Centralise tunable values and content definitions.
- Avoid new frameworks and dependencies without evidence they are needed.

## 7. World, art, and UX direction
Create an art bible before mass asset production. Establish shape language, palette, materials, lighting, camera, scale, and detail hierarchy. Build macro composition before detail. Inspect from the actual player camera. UI needs complete states: idle, focus/hover where supported, pressed, disabled, loading, success, failure, and empty. Check touch, controller, keyboard/mouse, safe areas, scaling, and text readability.

## 8. Finish-the-task execution
Once criteria are clear, move into implementation. At each milestone:
1. Compare implementation against the production contract.
2. Run static checks.
3. Exercise the actual player journey in the strongest available runtime.
4. Inspect logs, visuals, data changes, and performance.
5. Run an independent adversarial review.
6. Fix root causes.
7. Repeat failed checks.
8. Integrate all work and rerun affected checks.
9. Update project state and evidence.

Do not stop after a plan, first implementation, successful compile, or subagent handoff. Do not call a mockup a feature or a generated asset an imported asset.

## 9. Release gates
A milestone passes only when acceptance criteria are met, core player journey is tested, relevant server/client and multiplayer paths are checked, data integrity and failure recovery are reviewed, UI/visual output is reviewed on target devices where possible, performance is compared against project-specific targets, regressions are checked, and unverified checks/known issues are explicit.

Use IMPLEMENTED, STATIC CHECKED, RUNTIME TESTED, VISUALLY REVIEWED, NOT VERIFIED, and BLOCKED precisely.

## 10. Final report
Report player-visible outcome, changed files/systems, actual tools and agents used, tests/evidence, performance observations, known issues, unverified items, and next best action. Never claim production-ready or fully tested without evidence.