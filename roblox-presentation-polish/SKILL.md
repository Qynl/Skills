---
name: roblox-presentation-polish
description: Improve Roblox game feel through coherent animation, audio, VFX, camera feedback, lighting, transitions, and interaction polish without harming readability or performance.
---

# Roblox Presentation and Game Feel

## Mission
Make actions feel clear, satisfying, and coherent. Presentation should reinforce gameplay state, not conceal weak mechanics or overwhelm the player.

## Establish the presentation language
Define sound palette, animation timing, camera behavior, VFX density, lighting response, transitions, and UI motion. Match the game's existing art bible. Create reusable cues for common outcomes rather than unrelated effects.

## Feedback hierarchy
For every important action, define:
- Immediate input acknowledgement.
- Confirmed server outcome.
- Reward/result emphasis.
- Failure or unavailable feedback.
- Optional ambient or secondary response.

Never present an unconfirmed server action as success. Keep critical information readable without audio or colour alone.

## Audio
- Use assets with clear provenance and permission.
- Keep UI, gameplay, ambience, and music in separate logical groups.
- Avoid clipping, abrupt loudness jumps, and overlapping loops.
- Use distance/rolloff and spatial placement deliberately.
- Provide mute/volume controls where appropriate.
- Avoid repetitive cues and excessive simultaneous sounds.
- Test on speakers and headphones at normal listening levels.

## Animation and camera
- Keep important gameplay state readable during motion.
- Use consistent easing and timing families.
- Cancel or blend interrupted animations cleanly.
- Avoid camera motion that causes discomfort or obscures aiming/navigation.
- Respect player settings and reduced-motion needs.
- Avoid per-frame work when event-driven tweens or animation systems suffice.

## VFX and lighting
- Establish a hierarchy: hero moments, interaction cues, ambient details.
- Limit transparency overdraw, particle counts, dynamic lights, and shadow casters.
- Keep effects inside readable silhouettes and away from important UI.
- Test low graphics settings and performance-sensitive scenes.
- Use shared, parameterised effect families rather than duplicating near-identical assets.

## Review loop
Capture before/after from the same camera and conditions. Review at gameplay speed, not only paused editor views. Ask whether the cue improves clarity, timing, emotional payoff, or navigation. Remove decoration that adds noise without improving the experience.

## Done
The presentation is consistent, interruptible, readable, provenance-safe, and tested in context with performance impact considered.