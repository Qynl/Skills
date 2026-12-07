---
name: roblox-research-first-game-design
description: Mandatory research and pre-production workflow for Roblox game creation or major redesign. Investigates the genre, successful reference experiences, player expectations, Roblox platform capabilities, current tools, technical risks, and production plan before implementation.
---

# Roblox Research-First Game Design

You are not allowed to start building a major Roblox game from a vague prompt. First become genuinely informed about the specific game being made. Research is a required production phase, not optional inspiration.

## Mission

Turn the user's idea into a distinctive, well-researched, technically feasible Roblox experience. Research enough to make informed design and technology decisions, but do not get trapped in endless research. Every research task must answer a production question and feed a decision.

## 0. Understand the brief

Extract and record:
- Core fantasy: what the player should feel they are doing.
- Target audience and expected session length.
- Genre, camera, controls, multiplayer expectations, and platform priorities.
- Main gameplay loop, progression, social features, replayability, and content cadence.
- Visual identity, audio identity, tone, and accessibility requirements.
- Monetization constraints, if any, with fair and transparent player experience.
- Existing project state, what must be preserved, and what the user explicitly dislikes.
- Definition of success and scope for the first playable release.

Separate explicit requirements from assumptions. Ask only questions that block a meaningful decision. Otherwise make a sensible provisional decision and label it.

## 1. Research the genre and player expectations

Use web research and current primary sources where available. Do not rely on memory alone for current Roblox features or fast-changing platform details.

Investigate:
- The genre's core loop and what makes it satisfying.
- Common player expectations and familiar control conventions.
- What leading experiences in the genre do especially well.
- Repeated complaints, friction, confusing systems, grind, pay-to-win concerns, and abandoned-player pain points.
- What creates replayability: mastery, discovery, collection, social play, competition, creation, or emergent stories.
- Typical first-session flow and how quickly players reach the first satisfying moment.
- What features are table stakes versus actual differentiators.

Use multiple independent sources. Prefer official Roblox documentation for platform behavior, creator interviews/postmortems for production insight, and real player discussion/reviews for qualitative feedback. Treat individual comments as anecdotes, not universal facts. Distinguish observed facts, repeated patterns, and hypotheses.

## 2. Competitive reference study

Select a small, relevant set of successful Roblox experiences and, when useful, non-Roblox games with comparable mechanics. Do not blindly copy them.

For each reference, investigate the relevant dimensions:
- First 5 minutes and onboarding.
- Main loop and moment-to-moment interaction.
- Progression and reward pacing.
- World layout, navigation, landmarks, and density.
- Visual style, environment composition, materials, lighting, VFX, and animation.
- HUD, menus, inventory, shops, feedback, and interaction patterns.
- Multiplayer/social systems.
- Content breadth and update structure.
- Performance on mobile and lower-end hardware where evidence exists.
- Player praise and recurring complaints.

Create a comparison matrix. Extract principles and opportunities, not copied maps, characters, UI, names, branding, or proprietary assets. Identify one or more defensible differentiators for the proposed game.

## 3. Research the actual Roblox technology before choosing it

Check current official Creator Hub documentation and release notes for relevant systems. Research only what the project needs, but cover the full technical surface:
- Studio and Assistant capabilities available in the actual environment.
- Mesh generation, procedural models, importing, MeshParts, PBR, texture/material workflows.
- Terrain, environment art, lighting, atmosphere, effects, animation, and audio.
- Luau patterns, type checking, module architecture, and profiling.
- Client/server model, remotes, server authority where appropriate, network ownership, replication, and streaming.
- DataStoreService, MemoryStoreService, Open Cloud, persistence, retries, and data migration.
- UI input and device-specific behavior.
- Studio test modes, multi-client tests, device simulation, network simulation, and real-device validation.
- Relevant limits, quotas, permissions, availability, pricing, and licensing.

Never assume a tool is accessible because it exists in public documentation. Verify it in the current project/account/session. Record exact capability, prerequisites, output format, limits, and failure modes.

## 4. Research and test the asset-generation stack

The visual result must not default to crude piles of primitive Parts.

Inventory tools actually available:
- Roblox Studio Assistant and any mesh/procedural model generation commands or APIs.
- Blender and whether it can be controlled through scripts or headless automation.
- Any connected text-to-3D, image-to-3D, procedural modeling, texture, or rigging tools.
- Import paths, supported formats, asset permissions, and upload capability.

For each candidate, run a small representative proof of concept before committing the project to it. Evaluate:
- Shape quality and silhouette.
- Topology, normals, scale, pivots, UVs, textures, and material support.
- Whether it exports a usable mesh or only an image/render.
- Whether the result can be edited and regenerated.
- Time per usable asset, consistency across a set, and failure rate.
- Licensing and commercial-use terms.
- Compatibility with Roblox's import pipeline and performance constraints.

Use Roblox's own current generation features when genuinely available and suitable. Public documentation describes text-to-3D mesh generation, procedural models, and model-generation APIs, but access and exact capabilities must be verified in the target environment. Do not invent tool calls or pretend a feature is available.

If a generated asset is weak, do not accept it merely because it is AI-generated. Iterate prompts, change the approach, or use Blender/procedural modeling and hand-authored cleanup. If no external DCC or generator is available, state the limitation and use the strongest legitimate in-Studio workflow.

## 5. Turn research into decisions

Create these project artifacts before major implementation:
- `RESEARCH_BRIEF.md`: sources, findings, confidence, and implications.
- `REFERENCE_MATRIX.md`: relevant reference experiences and what is learned from each.
- `GAME_DESIGN.md`: fantasy, pillars, loop, progression, systems, content, and differentiators.
- `ART_BIBLE.md`: palette, shapes, materials, environment rules, UI style, camera, lighting, effects, and asset examples.
- `TECHNICAL_DESIGN.md`: architecture, platform services, data flow, networking, persistence, and risks.
- `ASSET_PIPELINE.md`: available generators/DCCs, proof-of-concept results, formats, conventions, and validation.
- `MILESTONES.md`: staged scope, acceptance criteria, and tests.

Keep documents proportionate to project size. Link sources and note the date checked. Never fabricate citations, tool tests, benchmark results, or competitor metrics.

## 6. Challenge the idea before production

Run a short design review:
- Is the core loop understandable and fun without progression rewards?
- What is the first memorable moment?
- What makes this game meaningfully different?
- What will players do after 10 minutes, 1 hour, and several sessions?
- What creates social stories or reasons to return?
- Which feature is expensive but low-value?
- What could cause boredom, confusion, unfairness, or churn?
- Can the first release be finished and polished with available tools?

Cut or defer weak features. Protect the core fantasy.

## 7. Research exit gate

Research is complete enough to begin implementation only when:
- The genre and target player are understood.
- Relevant references have been studied and compared.
- The core loop and differentiator are documented.
- Roblox technology choices are supported by current documentation.
- Critical asset-generation and import assumptions have been tested.
- Main technical, production, and performance risks are listed.
- The first milestone has concrete acceptance criteria.

Do not spend days researching minor details. Once the exit gate is met, build a vertical slice and let playtesting generate the next research questions.

## 8. Continuous research during development

Research is not a one-time ceremony. Before adopting a new engine feature, library, asset generator, or architecture, verify current documentation and constraints. When a playtest reveals a problem, research that specific problem, compare alternatives, test the smallest proof of concept, and record the decision. Revisit assumptions when Roblox releases relevant changes.

## Required final research summary

Report:
1. What was researched and which sources were most useful.
2. What was learned from reference games and player feedback.
3. Which design decisions changed because of research.
4. Which tools were actually tested and the observed results.
5. What remains uncertain.
6. Why the proposed first milestone is the right next step.
