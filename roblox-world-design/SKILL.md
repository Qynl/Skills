---
name: roblox-world-design
description: Plan and build readable, memorable Roblox environments with intentional navigation, landmarks, modular composition, atmosphere, and gameplay integration. Use for maps, hubs, open worlds, levels, and environment redesigns.
---

# Roblox World Design

## Mission

Create spaces that guide players, support the game loop, and have a recognizable visual identity. A world is not finished because it is large or densely decorated.

## 1. Understand the space's job

Record:
- What players do here.
- Expected player count and movement speed.
- Camera and movement constraints.
- Main routes, destinations, and boundaries.
- Spawn and re-entry points.
- Important interactions and sightlines.
- Target devices and performance constraints.
- How the area connects to progression and the wider world.

## 2. Plan macro layout before detail

Create a simple top-down layout or blockout. Mark:
- Spawn, exits, destinations, and loops.
- Main and secondary routes.
- Landmarks visible from key positions.
- Safe interaction areas and queue/meeting space.
- Vertical transitions and traversal constraints.
- Areas that should remain visually quiet.

Use a small number of memorable landmarks. Give each area a distinct spatial identity without making navigation confusing.

## 3. Establish visual language

Define:
- Palette and value hierarchy.
- Shape language and silhouette rules.
- Material families and texture scale.
- Lighting and atmospheric conditions.
- Focal points and background treatment.
- Prop density and negative space.
- Scale references relative to the avatar and camera.

Use references to learn principles, not reproduce another game's exact map or identity.

## 4. Build in passes

1. Greybox routes, boundaries, and scale.
2. Play the blockout and fix navigation.
3. Establish large terrain forms and landmarks.
4. Add modular structures and major props.
5. Add gameplay objects and interaction zones.
6. Apply materials and lighting.
7. Add small props, particles, ambient motion, and audio.
8. Review at actual gameplay camera distance.
9. Optimize and test streaming/device behavior.

Do not decorate an unproven layout.

## 5. Make the environment communicate

- Use composition, contrast, and landmarks to help players orient themselves.
- Keep important paths and interactables readable.
- Use environmental storytelling without hiding required information.
- Ensure visual effects do not obscure navigation or interaction.
- Provide alternative cues when color alone communicates a state.
- Avoid repetitive asset spam and random clutter.

## 6. Validate the actual experience

Inspect the map from player height and camera angles, not only from an editor fly-through. Test spawn orientation, route clarity, collision, jump/traversal assumptions, camera clipping, streaming, and multiple-player congestion. Review low and high graphics settings when possible.

## Definition of done

The area has a tested layout, recognizable landmarks, coherent visual language, readable routes, functional gameplay spaces, clean collision, and acceptable performance on the target devices. Unavailable tests are marked NOT VERIFIED.
