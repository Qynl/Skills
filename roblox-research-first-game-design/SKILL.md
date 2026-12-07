---
name: roblox-research-first-game-design
description: Research and specify a Roblox experience before major implementation. Use for new games, major redesigns, or uncertain product and technology decisions.
---

# Roblox Game Research and Preproduction

## Goal

Turn a rough idea into a distinctive, feasible first release. Research must resolve a decision, not produce a giant scrapbook.

## 1. Capture the brief

Record:
- Player fantasy in one sentence.
- Target audience and typical session length.
- Genre, camera, controls, devices, and multiplayer expectations.
- Core interaction and intended emotional payoff.
- Progression, collection, mastery, discovery, social play, and replay loop.
- Art/audio direction and accessibility needs.
- Monetization constraints, if relevant.
- Existing project systems to preserve and explicit dislikes.
- First release scope and success criteria.

Label each item as user requirement, observed fact, assumption, or proposed decision. Ask only for information that blocks a decision.

## 2. Build a compact reference set

Choose 3-5 relevant experiences. For each, inspect only dimensions relevant to the brief:
- First-session onboarding and time to first satisfying action.
- Core interaction and feedback.
- Progression/reward cadence.
- World navigation and landmark language.
- UI hierarchy and device support.
- Social interaction and reasons to return.
- Player praise and repeated complaints.

Use official product pages, creator interviews, public updates, and player discussions. Treat comments as anecdotes unless a pattern repeats across independent sources. Do not copy names, maps, UI, characters, assets, branding, or distinctive proprietary expression.

Deliver a matrix with columns: reference, observed strength, observed friction, transferable principle, and what not to copy.

## 3. Research Roblox platform choices

Use current official Creator Hub documentation for only the systems the design needs:
- Client/server responsibilities and remotes.
- Luau architecture, typing, and debugging.
- DataStoreService versus MemoryStoreService.
- UI input and device adaptation.
- Terrain, meshes, materials, animation, audio, lighting, and streaming.
- Studio test modes, device/network simulation, and profiling.
- Publishing, permissions, asset ownership, and relevant platform limits.

Record the exact documentation URL and date checked. Never invent API names or claim a feature is available in the user's account/session without checking.

## 4. Prove risky assumptions cheaply

List assumptions that could invalidate the plan: asset generation, import pipeline, multiplayer synchronization, persistence, streaming, or tool access.

For each:
1. State the question.
2. Choose the smallest representative proof of concept.
3. Define pass/fail criteria before testing.
4. Run it with an actually available tool.
5. Record observed result, limitations, and decision.

A render is not proof of an importable mesh. A script that compiles is not proof that the player loop works. A Studio-only test is not proof of live persistence safety.

## 5. Make the design concrete

Produce proportionate versions of:
- `GAME_DESIGN.md`: fantasy, pillars, loop, player journey, progression, systems, content, and differentiator.
- `REFERENCE_MATRIX.md`: research findings and transferable principles.
- `ART_BIBLE.md`: palette, shapes, materials, camera, lighting, UI, and effects.
- `TECHNICAL_DESIGN.md`: services, client/server boundaries, data flow, dependencies, and risks.
- `MILESTONES.md`: vertical milestones, acceptance criteria, and tests.

Avoid creating documents that nobody will maintain. One concise design document is better than six empty templates.

## 6. Challenge the idea

Before implementation, answer:
- Is the core interaction fun before rewards and progression?
- What is the first memorable moment?
- What makes the experience distinct in one sentence?
- What will players do after 10 minutes and after several sessions?
- What gives friends a reason to play together?
- Which feature is expensive but does not strengthen the core loop?
- What could confuse, frustrate, or unfairly disadvantage players?
- Can the first milestone be completed with verified tools and realistic scope?

Cut or defer features that do not support the core fantasy.

## 7. Research exit gate

Begin the vertical slice when:
- The player fantasy and core loop are understandable.
- A small reference set has been compared.
- A defensible differentiator is stated.
- Critical platform choices have current official sources.
- Risky toolchain assumptions have been tested or clearly marked unresolved.
- The first milestone has acceptance criteria and a test plan.

## Required summary

State the key decisions, sources and dates, evidence versus assumptions, proof-of-concept results, unresolved risks, and why the chosen first milestone is the best next step.
