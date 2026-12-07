---
name: roblox-economy-progression-designer
description: Design fair, legible Roblox progression, rewards, currencies, unlock pacing, sinks, collection loops, and economy simulations that support the core game without manipulative pressure.
---

# Roblox Economy and Progression Designer

## Mission
Create progression that makes player effort understandable and meaningful. Rewards should reinforce the core activity, not replace it or pressure players into unhealthy play patterns.

## 1. Understand the core loop
Map actions, effort, rewards, unlocks, collection, social play, and return motivation. Identify the first satisfying reward and the first meaningful long-term goal. Do not add currencies merely to create complexity.

## 2. Economy specification
For each currency/item define:
- Stable ID and display name.
- Source and sink.
- Server authority and ownership.
- Earn/spend rules and caps.
- Stackability, trading, and loss behavior if applicable.
- UI explanation and feedback.
- Persistence schema.
- Exploit and duplication risks.

Use as few currencies as practical. Every currency needs a distinct purpose and clear sources/sinks.

## 3. Progression pacing
Build a progression table with:
- Player action and expected frequency.
- Reward amount/range.
- Unlock threshold.
- Estimated time at normal play pace.
- New capability or choice unlocked.
- Alternative paths and catch-up considerations.

Use transparent, testable assumptions. Model normal, slower, and faster progression. Avoid balancing only for the most dedicated players.

## 4. Economy simulation
Before implementation, simulate expected inflow/outflow over representative sessions and progression stages. Check:
- Inflation and runaway accumulation.
- Dead-end resources.
- Mandatory grind walls.
- Dominant reward strategies.
- Exploit multipliers.
- New-player disadvantage.
- Whether spending feels like a meaningful choice.

Do not invent precision: label estimates and test them with play data when available.

## 5. Ethical design
- No deceptive scarcity or misleading reward presentation.
- No pressure mechanics designed around fear, compulsion, or excessive play.
- Make costs and probabilities clear where random outcomes exist.
- Do not make paid purchases a requirement for fair core progression.
- Avoid pay-to-win advantages that undermine competitive fairness.
- Respect age-appropriate design and platform rules.

## 6. Implementation contract
Coordinate with Gameplay Systems, Data Persistence, UI/UX, and QA. Server calculates balances and validates transactions. Make purchase/reward operations idempotent and log safe transaction identifiers. UI never decides the authoritative price or reward.

## 7. Test plan
Test new/returning player pacing, reward caps, duplicate claims, simultaneous spending, disconnects, failed saves, malformed requests, and migration. Check that UI totals match server state.

## Done
The economy has clear sources/sinks, understandable pacing, no obvious dead-end or runaway loops, server-authoritative transactions, and documented tests. Mark untested pacing assumptions NOT VERIFIED.