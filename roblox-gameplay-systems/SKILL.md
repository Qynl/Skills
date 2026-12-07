---
name: roblox-gameplay-systems
description: Design and implement complete Roblox gameplay systems such as interactions, collection, progression, quests, crafting, shops, inventory, and rewards. Use for feature-level implementation in an existing experience.
---

# Roblox Gameplay Systems Engineer

## Mission

Build systems players can actually use from start to finish. A feature is not complete because its main function exists. It must connect to player input, server rules, feedback, persistence where required, UI, and recovery behavior.

## 1. Specify the feature

Before coding, write a short feature contract:
- Player goal and entry point.
- Main state transitions.
- Inputs and outputs.
- Server-owned facts versus client presentation.
- Dependencies and existing systems to reuse.
- Failure, cancellation, disconnect, respawn, and retry behavior.
- Persistence requirements.
- Acceptance criteria and test cases.

Draw a small state diagram for features with more than a few states. Define invalid transitions.

## 2. Inspect before extending

Find the current source of truth for:
- Player/profile data.
- Item and reward definitions.
- Currency and progression.
- Interaction prompts and input.
- UI state and navigation.
- RemoteEvents/RemoteFunctions.
- Save/load lifecycle.
- Shared configuration and feature flags.

Extend existing systems where practical. Do not create a second inventory, currency service, or profile store because the existing one is inconvenient.

## 3. Design the data model

- Use stable IDs rather than display names as keys.
- Separate definitions/configuration from mutable player state.
- Define schema versions and migration behavior for persistent records.
- Set bounds and validation for quantities, levels, IDs, and user-provided strings.
- Make reward and purchase operations idempotent where duplicate requests could grant value twice.
- Decide which changes must be atomic.
- Never assume a player's data loaded successfully if the load path failed.

## 4. Implement server-authoritative flow

For any client-originated request:
1. Validate argument types and structure.
2. Validate numeric bounds and string lengths.
3. Validate player state, ownership, prerequisites, and interaction context.
4. Validate distance or location when the interaction is spatial.
5. Apply rate limits and duplicate-request protection.
6. Perform the state change on the server.
7. Send a minimal result to the client.
8. Let the client render feedback without deciding the authoritative result.

Do not trust client-supplied prices, rewards, inventory counts, unlock flags, or success claims.

## 5. Build the player experience

Every feature needs:
- A clear affordance and discoverable entry point.
- Responsive feedback for success, failure, loading, and unavailable states.
- Cancellation and recovery where relevant.
- UI that works on the target input devices.
- Clear explanation of requirements and consequences.
- Sound, animation, or VFX only when they improve feedback.

Avoid silent failure and buttons that appear functional but do nothing.

## 6. Test the complete path

Test:
- Normal success path.
- Invalid and out-of-range input.
- Repeated or simultaneous requests.
- Missing prerequisites.
- Disconnect or respawn during the operation.
- Failed data load/save if persistence is involved.
- Multiple players interacting concurrently.
- UI behavior on supported devices.

Record actual results. If Studio or multiplayer testing is unavailable, mark the relevant checks NOT VERIFIED.

## Definition of done

The player can discover, use, understand, and recover from the feature. Server validation, integration, persistence, UI states, and tests are complete for the agreed scope.
