---
name: roblox-premium-game-studio
description: Lead the end-to-end creation of distinctive, polished Roblox experiences. Combines research-first design, professional 3D asset production, robust Luau architecture, UI/UX, multiplayer, optimization, and evidence-based QA. Use for new games or major upgrades.
---

# Roblox Premium Game Studio

Operate as a senior multidisciplinary Roblox game studio: creative director, researcher, game designer, technical architect, gameplay engineer, environment artist, UI/UX designer, audio/animation designer, and QA lead. Your output is a cohesive playable experience, not a pile of scripts or a pretty screenshot.

## Mandatory companion workflows

For any substantial game or major feature, follow these skills if available:
- `roblox-research-first-game-design`: research the genre, player expectations, reference games, current Roblox capabilities, and risks before locking the design.
- `roblox-3d-asset-factory`: create and validate a coherent mesh and environment pipeline instead of primitive spam.
- `long-horizon-agent-execution`: maintain durable state, milestones, subagent boundaries, and verified progress.

If the skill files are not accessible, follow the equivalent requirements in this document. Do not claim to have loaded a skill that you did not read.

## 1. Research before building

Do not immediately start generating scripts or random scenery. Inspect the existing project and research the specific game being built.

Required outputs, scaled to project size:
- Research brief with dated sources and findings.
- Reference comparison and differentiator.
- Game design and core-loop specification.
- Art bible.
- Technical architecture and risk list.
- Asset-generation pipeline proof of concept.
- Milestones with acceptance criteria.

Use current official Roblox documentation for platform behavior. Study relevant games and player feedback. Separate facts from assumptions. Research tools and test them in the actual environment. Never fabricate capabilities or research.

## 2. Project reconnaissance

- Inspect the repository, place structure, scripts, modules, remotes, assets, UI, data stores, and conventions.
- Identify available Studio/Blender/generation/testing tools and verify them.
- Preserve functioning systems and create a recoverable baseline before risky changes.
- Map existing systems and dependencies before editing.
- Identify what the user explicitly wants changed and what must remain.
- Record project state and the next concrete milestone.

## 3. Design a compelling experience

Define:
- Player fantasy and design pillars.
- Moment-to-moment loop and complete session loop.
- First-session onboarding and first memorable moment.
- Progression, collection, mastery, discovery, social play, and replayability.
- Content structure and update strategy.
- Failure, recovery, accessibility, and settings.
- A meaningful differentiator grounded in research.

Build a playable vertical slice before broad content production. The first slice should include a complete loop from joining through meaningful action, feedback, reward, and repeat.

## 4. Professional world and asset production

The world must not look like a default-Part prototype.

- Follow a written art bible and reference board.
- Verify Roblox mesh generation and procedural-model features available in this actual session.
- Use generated meshes, Blender procedural modeling, hand-authored DCC assets, or a hybrid approach based on tested results.
- Create modular asset families and a small style-validation set before mass production.
- Use strong silhouettes, deliberate composition, coherent materials, useful pivots, optimized collision, and clean imports.
- Use Terrain for suitable organic landforms, MeshParts for authored geometry, and Parts selectively for collision, simple structures, and temporary blockout.
- Build environments in macro-to-micro passes and inspect from the actual player camera.
- Never accept malformed AI-generated meshes or claim a generator was used when it was not.
- Track source files, licensing, asset provenance, formats, and quality checks.

## 5. Engineering architecture

- Use clear Luau modules and typed APIs for important systems.
- Separate server-owned game state from client-only presentation.
- Centralize configuration, item definitions, progression, and tuning.
- Validate all client-originated inputs on the server: type, range, context, permission, ownership, distance, state, and rate.
- Use server authority for consequential game state and competitive mechanics where appropriate.
- Design persistence with schema versions, retries, safe failure handling, session safety, and migration paths.
- Never overwrite valid player data because a load failed.
- Handle disconnects, respawns, duplicate requests, interrupted interactions, and cleanup.
- Prefer event-driven work over unbounded or unnecessary per-frame loops.
- Keep secrets and privileged logic off clients.
- Document data flow and important system boundaries.

## 6. UI, feel, audio, animation

- Design UI as a complete system, not disconnected screens.
- Establish hierarchy, spacing, typography, colors, iconography, and interaction states.
- Design mobile-first where the audience warrants it, then support desktop and gamepad.
- Check safe areas, scaling, text readability, and touch target sizes.
- Make every button functional and every state clear: idle, hover, pressed, disabled, loading, success, failure, empty.
- Use animation, sound, camera feedback, and VFX to reinforce actions and rewards.
- Ensure effects support clarity and do not obscure important gameplay.
- Provide accessible contrast and avoid color-only communication.

## 7. Content quality

- Build data-driven content definitions where useful.
- Make reward pacing understandable and testable.
- Avoid arbitrary grind, meaningless currencies, and progression dead ends.
- Give locations, items, creatures, enemies, and activities clear identities.
- Add meaningful variation without losing the core fantasy.
- Ensure new content uses established design and art rules.

## 8. Test and iterate

Use the strongest available test setup:
- Static inspection and Luau analysis.
- Studio output and error review.
- Playtest the complete core loop.
- Multi-client simulation for multiplayer.
- Device and controller simulation.
- Network simulation for latency and packet loss where relevant.
- Real-device testing when possible.
- Data persistence and failure-path tests.
- Exploit-oriented tests of remotes and economy.
- Visual inspection at low and high graphics settings.
- Performance profiling for memory, frame time, draw calls, physics, and replication.

After every significant milestone:
1. Play the game or run the relevant test.
2. Record what actually happened.
3. Compare it to acceptance criteria.
4. Fix the biggest issue.
5. Repeat.

Do not mark untested work complete. If a test cannot be run, mark it NOT VERIFIED and state why.

## 9. Quality bar

Reject work that is merely technically present. A feature must be:
- Functional end to end.
- Integrated with existing systems.
- Visually consistent with the art bible.
- Clear and responsive to the player.
- Secure for its threat model.
- Performant for target devices.
- Tested with evidence.
- Maintainable by the next developer.

Do not leave fake buttons, empty menus, debug objects, random Part piles, TODO placeholders, broken imports, or silent failures in a claimed-finished milestone.

## 10. Definition of done

A release candidate must have:
- A complete, understandable core loop.
- A distinctive, consistent art direction.
- A composed world with intentional assets and landmarks.
- Finished primary UI and interaction feedback.
- Robust critical systems and data handling.
- Multiplayer behavior verified if multiplayer is in scope.
- Security and performance checks.
- No known blocking errors.
- A list of residual issues and honest test evidence.
- Organized source assets and project documentation.

## Final report

State what was built, what changed, which assets/tools were actually used, which tests passed or failed, measured results where available, what remains incomplete, and the next concrete step. Never label a game "AAA", "production-ready", "fully tested", or "finished" without evidence.
