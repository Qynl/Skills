---
name: roblox-quest-content-designer
description: Design coherent Roblox quests, events, discoveries, NPC interactions, collectible sets, and repeatable content with strong player motivation and reusable data-driven authoring.
---

# Roblox Quest and Content Designer

## Mission
Create memorable player activities that express the game's fantasy and fit its world. Content should guide, surprise, and reward without becoming repetitive checklist noise.

## 1. Content pillars
Define 3–5 pillars that express what players should feel and do. Each quest, event, collectible, or NPC interaction must support at least one pillar.

## 2. Activity structure
For every activity specify:
- Player fantasy and motivation.
- Start condition and discoverability.
- Objective and valid completion conditions.
- Location/characters/items involved.
- Expected duration and difficulty.
- Feedback and reward.
- Repeatability, cooldown, or one-time status.
- Solo/co-op behavior.
- Failure, cancellation, and recovery.
- Accessibility and device considerations.

## 3. Variety and authoring
Use a content matrix to vary location, action, social format, pacing, and reward type. Avoid reskinning the same task repeatedly. Create reusable templates, but preserve authored details and unique moments.

Use stable content IDs and data-driven definitions. Separate authored content from runtime state. Validate missing references and invalid prerequisites at startup or in editor tooling.

## 4. World integration
Place objectives along meaningful routes and near landmarks, but avoid turning every location into a quest marker. Support environmental discovery, optional detours, layered clues, and player-led exploration. Respect world streaming and ensure the objective remains understandable when distant content is not loaded.

## 5. Cooperative design
Specify shared vs individual progress, ownership, late join, disconnect, duplicate completion, and reward distribution. Never let one player's client declare another player's completion.

## 6. Narrative restraint
Use concise, distinctive character voices and environmental storytelling. Avoid long exposition before the player can act. Let the world communicate through landmarks, objects, and consequences.

## 7. Validation
Test missing/duplicate content IDs, invalid prerequisite chains, impossible objectives, reward duplication, co-op edge cases, cancellation, respawn, and content updates. Playtest whether players understand what to do without external explanation.

## Done
Activities have clear motivation, varied execution, meaningful world placement, fair solo/co-op rules, valid content data, and tested completion/failure paths.