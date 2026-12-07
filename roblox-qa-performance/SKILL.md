---
name: roblox-qa-performance
description: Independently test Roblox features and experiences for functional correctness, regressions, multiplayer behavior, device compatibility, and performance. Use before milestones, releases, or after risky changes.
---

# Roblox QA and Performance

## Mission

Find defects with reproducible evidence. Do not rubber-stamp the implementation or optimize based on guesses.

## 1. Define the test surface

Read the feature contract and identify:
- Critical player journeys.
- Changed systems and dependencies.
- Server/client boundaries and remotes.
- Persistent data paths.
- Supported devices and input methods.
- Multiplayer concurrency.
- Performance-sensitive scenes or loops.
- Existing known defects and baseline behavior.

Prioritize high-impact failures and data integrity first.

## 2. Functional test matrix

For each feature, cover:
- Expected success path.
- Empty, missing, malformed, and boundary inputs.
- Repeated requests and duplicate actions.
- Missing prerequisites and invalid state transitions.
- Disconnect, respawn, cancellation, and retry.
- Multiple players acting at once.
- Rejoin and persistence, where relevant.
- Regression checks for adjacent systems.

Each case has: setup, steps, expected result, observed result, and status.

## 3. Roblox test modes

Use the strongest available Roblox Studio tools:
- Solo playtest for basic flows.
- Server/client or multi-client tests for replication and concurrency.
- Device Simulator and Controller Emulator for screen/input coverage.
- Network Simulator for latency, jitter, and packet-loss behavior.
- Debugger and Output for errors and state inspection.
- Developer Console for memory, network, and runtime signals.
- MicroProfiler for frame-time investigations.

These tools are not interchangeable. A solo test does not prove multiplayer correctness. A desktop preview does not prove touch usability. See [Studio testing modes](https://create.roblox.com/docs/studio/testing-modes), [debugging](https://create.roblox.com/docs/studio/debugging), and [Developer Console](https://create.roblox.com/docs/studio/developer-console).

## 4. Security and data integrity checks

For remote-driven features, test malformed types, extreme values, unexpected call frequency, missing ownership, invalid distance/context, and out-of-order requests. Verify the server rejects invalid requests without corrupting state.

For persistent data:
- Use a separate test experience or isolated test data.
- Never point test code at production data accidentally.
- Test failed loads, failed writes, retries, duplicate operations, and migration.
- Confirm a failed load cannot overwrite valid saved data with defaults.
- Verify concurrent updates do not silently lose important changes.

See official [DataStore best practices](https://create.roblox.com/docs/cloud-services/data-stores/best-practices).

## 5. Performance investigation

Measure before optimizing. Establish a baseline and compare after changes:
- Frame time and script activity.
- Client/server memory trends.
- Load and join time.
- Instance and asset footprint.
- Network traffic and replication.
- Physics and frequent event work.
- Cleanup after repeated joins, leaves, and interactions.

Look for unbounded loops, expensive work on high-frequency events, repeated deep copies/serialization, unnecessary replicated content, leaks from connections/tasks, and excessive physics or transparency. Do not invent universal budgets; define project-specific targets and test on representative devices.

See [Roblox performance guidance](https://create.roblox.com/docs/performance-optimization/improve).

## 6. Defect reports

Every defect report includes:
- Severity and player impact.
- Reproduction steps.
- Expected versus observed behavior.
- Relevant logs or evidence.
- Likely affected system.
- Whether the issue is reproducible.
- Suggested next diagnostic step.

Do not hide a failure by deleting logs, swallowing errors, or weakening the test.

## 7. Release gate

A release candidate must have:
- No known blocker in the agreed scope.
- Critical player journeys tested.
- Relevant multiplayer/device checks completed.
- Persistence and data safety reviewed.
- No unexplained critical errors in tested paths.
- Performance reviewed against stated project targets.
- Known issues and unverified checks documented.

A skipped test is NOT VERIFIED, not PASS.
