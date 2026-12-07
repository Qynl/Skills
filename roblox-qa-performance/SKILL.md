---
name: roblox-qa-performance
description: Independently test Roblox experiences for functional correctness, exploit resistance, data integrity, multiplayer behavior, device compatibility, visual quality, and measured performance.
---

# Roblox QA and Performance

## Mission
Find defects with reproducible evidence. QA is independent of implementation and must challenge optimistic assumptions.

## 1. Build the risk model
Inspect the feature contract, code diff, critical player journeys, changed systems, remotes, persistence, concurrency, target devices, and known defects. Prioritise:
1. Data loss, exploitability, purchases/rewards, permissions.
2. Broken core loop and multiplayer desynchronisation.
3. Save/load, retries, disconnects, concurrency.
4. Streaming, memory, frame time, and join time.
5. UX, visual defects, audio, and polish.

## 2. Functional test matrix
Cover success, empty/missing/malformed/boundary input, duplicate requests, invalid state transitions, missing prerequisites, disconnect, respawn, cancellation, retry, simultaneous players, rejoin, and regression behavior.

Every test has setup, steps, expected result, observed result, environment, and status.

## 3. Security and trust-boundary review
For every remote or client-controlled input inspect type validation, bounds, ownership, distance/context, rate limits, replay/duplicate handling, server-derived values, and error behavior. Attempt malformed and out-of-order requests in an isolated test environment. Confirm invalid requests cannot corrupt state.

For purchases/rewards, check idempotency and server authority. Never test against live player data without explicit authorisation and an isolated safe plan.

## 4. Persistence checks
Use separate test experiences or isolated keys. Test failed loads/writes, throttling, retries, duplicate operations, concurrent sessions, shutdown, migration, and recovery. Confirm failed loads cannot overwrite valid data with defaults.

## 5. Roblox runtime and device coverage
Use available Studio tools:
- Solo playtest for basic flow.
- Server/client and multi-client for replication/concurrency.
- Device Simulator and Controller Emulator for screen/input.
- Network Simulator for latency/jitter/loss.
- Debugger, Output, and Developer Console for runtime state.
- MicroProfiler for frame-time investigations.

These checks are not interchangeable. Solo is not multiplayer proof; desktop is not touch proof. Record unavailable checks as NOT VERIFIED.

## 6. Performance investigation
Establish a representative baseline and compare after changes:
- Frame time and stability.
- Client/server memory.
- Join and time-to-playable.
- Instance, mesh, texture, and material footprint.
- Network traffic and replication.
- Physics, scripts, and high-frequency events.
- Streaming transitions and visible pop-in.
- Cleanup after repeated joins/leaves/interactions.

Profile before optimising. Do not invent universal budgets; define project-specific targets and test on representative devices.

## 7. Visual and UX review
Inspect real player viewpoints and supported aspect ratios. Check clipping, contrast, hierarchy, readability, interaction feedback, animation timing, camera comfort, VFX overdraw, and low-graphics behavior. Verify that every visible control works or is clearly disabled.

## 8. Independent review protocol
Review the diff without assuming the implementation is correct. List findings by severity, with file/line, reproduction, impact, and evidence. Separate confirmed defects from hypotheses. Do not rewrite the feature unless explicitly assigned.

## 9. Release gate
A release candidate needs critical journeys tested, relevant multiplayer/device checks, persistence safety review, no unexplained critical errors in tested paths, performance compared against stated targets, regressions checked, and known issues documented.

## Status vocabulary
- IMPLEMENTED
- STATIC CHECKED
- RUNTIME TESTED
- VISUALLY REVIEWED
- NOT VERIFIED
- BLOCKED

A skipped test is NOT VERIFIED, not PASS. A compile is not a runtime test. A solo test is not a multiplayer test.

## Final report
Provide severity-ranked findings, reproduction steps, evidence, tests run, unverified checks, release recommendation, and next diagnostic step.