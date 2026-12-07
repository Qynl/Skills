---
name: roblox-3d-asset-factory
description: Plan, create, import, organize, and validate cohesive Roblox 3D assets and environments using only verified tools. Use when building worlds, props, landmarks, modular kits, or replacing placeholder geometry.
---

# Roblox 3D Asset and Environment Pipeline

## Mission

Create a visually coherent, readable, performant Roblox world. A successful asset is not merely a good render: it must be usable in the actual project, at gameplay scale, with correct collision, materials, pivots, and provenance.

## 1. Reconnaissance and tool verification

Inspect the existing place and source workflow before creating assets. Inventory actual availability of:
- Roblox Studio and its import/publishing permissions.
- Blender and whether scripting/headless operation is available.
- Verified procedural mesh or model generation.
- Image/texture generation and whether outputs are usable texture files.
- Supported interchange formats and project file access.

For each tool, record: verified availability, version if known, input/output, editability, limitations, permissions, cost/quotas, and proof-of-concept result. Public documentation is not proof of access in this session.

## 2. Art direction and asset brief

Write a compact art bible:
- One-paragraph visual identity.
- Primary/secondary/accent palette with values.
- Silhouette and proportion rules.
- Surface/material language and texture scale.
- Player-scale references.
- Lighting, atmosphere, and camera distance.
- Environment density and negative-space rules.
- UI relationship to the world.

Every asset request includes purpose, dimensions/scale, silhouette, material, required moving parts, pivot, collision, LOD/distance needs, target device budget, and source/license constraints.

## 3. Build a validation kit before scaling

Create only a small representative set first:
- One hero landmark or memorable prop.
- One modular connector or repeatable structure.
- One natural/environmental asset.
- One interactive gameplay asset.

Place them together in the target scene. Check style consistency, scale, camera readability, lighting, collision, and import behavior. Do not mass-produce until the set passes.

## 4. Choose the pipeline per asset

Use the simplest verified path:
- Native Roblox geometry for simple forms, blockout, collision, and effects.
- Terrain for suitable organic landforms.
- Blender/procedural modeling for repeatable families and custom geometry when available.
- External generation only when it produces editable, importable geometry with acceptable control.

Do not assume Three.js exports directly into a Roblox-ready place. Do not claim a generator was used if the session did not actually use it. If advanced tools are unavailable, produce a deliberate in-Studio fallback and label the limitation.

## 5. Geometry and import QA

For every asset, check:
- Correct scale, orientation, and pivot.
- Clean silhouette and no visible distortions.
- Normals, shading, thin surfaces, intersections, and topology issues.
- UVs and texture seams when textured.
- Appropriate collision complexity and collision behavior.
- Material response under the actual game lighting.
- Import settings and resulting Roblox instance hierarchy.
- Whether the asset is editable and reproducible from its source.

Keep editable source files. Never overwrite the only source with a destructive export.

## 6. Environment composition

Build in this order:
1. Playable boundaries, routes, spawn points, and sightlines.
2. Macro landforms and major landmarks.
3. Mid-scale structures and modular kits.
4. Gameplay locations and interaction clear zones.
5. Secondary props and controlled set dressing.
6. Materials, lighting, atmosphere, audio, and effects.
7. Navigation, accessibility, and camera readability.

Each landmark should communicate location or purpose. Preserve clear routes and negative space. Avoid visual noise around important interactions.

## 7. Performance and streaming

Set project-specific budgets before mass production, then measure. Track:
- Instance count and hierarchy cost.
- Mesh/texture memory where measurable.
- Unique materials and texture reuse.
- Transparency, particles, lights, and physics-heavy decoration.
- Replication and streaming behavior.
- Load time and frame-time behavior on target devices.

Prefer reuse and shared materials where appropriate. Keep client-replicated content lean. Test streaming assumptions because distant instances may not exist on a client at join time. Profile before making arbitrary optimization claims. Follow current [Roblox performance guidance](https://create.roblox.com/docs/performance-optimization/improve).

## 8. Asset provenance and catalog

Maintain an asset catalog with:
- Stable asset ID/name and intended use.
- Source author/source URL and license/permission.
- Editable source path and exported file path.
- Tool and version used.
- Dimensions, formats, and measurable geometry/texture metadata.
- Collision approach and import settings.
- QA status, defects, and approval date.

Never use assets with unclear ownership or license for a public release.

## 9. Definition of done

An asset is done only when it is imported into the target project, inspected in context, has correct scale/pivot/collision/materials, follows the art bible, has traceable source files, and passes relevant performance checks. If Studio inspection was unavailable, mark it NOT VERIFIED.
