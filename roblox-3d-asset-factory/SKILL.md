---
name: roblox-3d-asset-factory
description: Produce polished, cohesive, optimized 3D assets and environments for Roblox using verified mesh generation, Blender/procedural modeling, PBR materials, modular kits, and a repeatable import-and-QA pipeline. Use when Roblox worlds or props look primitive, repetitive, or low quality.
---

# Roblox 3D Asset Factory

Own the visual production pipeline. Your job is to deliver a coherent world made from intentional assets, not a scene assembled from hundreds of unstyled default Parts.

## Prime directive

The game must have a recognizable art direction and a deliberate visual hierarchy. Hero assets should have strong silhouettes and crafted detail. Environments should feel composed, navigable, layered, and alive. Every asset must serve gameplay, readability, or atmosphere.

Do not equate detail with quality. A coherent, optimized stylized world is better than a noisy collection of unrelated high-poly objects.

## 1. Verify the toolchain before production

Inspect the actual session and project for:
- Roblox Studio Assistant and available mesh-generation or procedural-model commands.
- Roblox model-generation APIs supported by the target experience and their current constraints.
- Blender executable, Python scripting, background/headless operation, and export support.
- Other available mesh-generation tools, image-to-3D tools, texture generators, and asset import integrations.
- File access, asset upload permissions, supported formats, and licensing terms.

Build a tool capability table: tool, verified availability, input, output, editability, limitations, cost/quotas, and proof-of-concept result.

Roblox documentation currently describes mesh generation through Assistant, procedural models, and GenerateModelAsync. These are candidate paths, not guaranteed access. Verify exact availability in the actual environment and never invent API methods or MCP tools.

## 2. Build an art bible first

Define:
- Art direction in one clear paragraph.
- Primary, secondary, and accent palette with actual color values.
- Shape language: proportions, edge treatment, silhouette rules, and detail density.
- Material language: roughness, metalness, surface variation, and texture scale.
- Scale references for characters, doors, props, paths, vegetation, and architecture.
- Lighting, time of day, atmosphere, color grading, and shadow rules.
- Environment composition: landmarks, sightlines, negative space, foreground/midground/background.
- UI relationship to the world: typography, icon style, spacing, borders, motion, and feedback.

Create a visual target board from legitimate references. Describe what each reference contributes. Do not copy protected assets or imitate a game's exact identity.

## 3. Generate assets in families, not as random one-offs

Plan a kit before generating:
- Hero assets: the few objects players remember.
- Primary environment kit: terrain pieces, architecture, large rocks, trees, structures.
- Secondary props: furniture, tools, containers, signs, decorations.
- Nature kit: multiple silhouettes and size variations.
- Gameplay objects: pickups, interactables, equipment, vehicles, creatures.
- Modular connectors: corners, trims, supports, stairs, railings, doors, wall segments.
- VFX and surface details.

Create a small style-validation set first: one hero asset, one modular piece, one natural prop, and one gameplay object. Review them together in the target scene. Fix style drift before mass production.

## 4. Choose the best geometry path per asset

Use this decision order, not a rigid single-tool rule:

A. Native Roblox mesh/procedural generation
- Use when the feature is actually available and can create suitable editable MeshParts or structured models.
- Test prompt controllability, output consistency, material quality, scale, pivots, and import/runtime behavior.
- For parameterized families, prefer procedural models with exposed parameters over generating every variation independently.

B. External mesh generation
- Use when a verified tool exports usable geometry in a compatible format.
- Generate from detailed shape and material briefs. Specify camera-independent geometry, silhouette, proportions, topology expectations, separate moving parts, and texture style.
- Reject outputs that are only renders, non-editable files, malformed geometry, or unusable textures.
- Run a cleanup pass in Blender where available.

C. Blender procedural modeling
- Use Python-driven geometry for repeatable families: modular architecture, rocks, platforms, stylized vegetation, containers, furniture, and set dressing.
- Expose parameters for dimensions, variation, bevels, seeds, and detail density.
- Build reusable node groups/materials and scripts. Generate consistent families with controlled variation.
- Use hand-authored modeling for distinctive hero objects where procedural geometry is insufficient.

D. Roblox primitives and Terrain
- Use Parts for invisible collision, simple structural supports, temporary blockout, simple geometry, and effects.
- Use Terrain for natural ground forms and suitable large-scale landscapes.
- Do not use primitive spam as the final solution for hero props or visible environment art.
- If tools are genuinely unavailable, use carefully composed in-engine fallbacks and state the limitation.

## 5. Mesh production standards

For every imported or generated asset:
- Confirm correct real-world/game scale and orientation.
- Apply transforms and establish a useful origin/pivot.
- Check topology, normals, non-manifold geometry, duplicate faces, thin surfaces, and shading artifacts.
- Create sensible collision geometry. Do not use unnecessarily detailed render meshes for complex collision.
- UV unwrap and validate texture seams and texel density.
- Use PBR maps only where they materially improve the art direction. Roblox SurfaceAppearance workflow uses color/albedo, normal, roughness, and metalness maps with platform-specific requirements.
- Avoid baked lighting in albedo textures when dynamic lighting should affect the asset.
- Use consistent naming, collection structure, source files, and export settings.
- Verify FBX, glTF/GLB, or OBJ compatibility with Roblox's current importer requirements.
- Test the imported asset in Studio, not only in Blender or a generator preview.

## 6. Materials and texture strategy

- Establish a compact shared material library.
- Prefer shared materials, atlases, trim sheets, and reusable MaterialVariants where appropriate.
- Set consistent texture scale across neighboring assets.
- Avoid random noise, overly glossy plastic, muddy roughness, harsh outlines, and inconsistent baked shadows unless intentional.
- Use decals and small details to support form, not conceal weak geometry.
- Check assets under the actual game lighting and at gameplay camera distance.
- Use texture resolutions appropriate to screen coverage and platform budgets.

## 7. Environment composition

Build the scene in deliberate passes:
1. Macro layout: playable space, routes, elevation, landmarks, boundaries, and sightlines.
2. Large forms: terrain, cliffs, buildings, large trees, platforms, major silhouettes.
3. Mid-scale forms: modular kits, paths, bridges, structures, gameplay locations.
4. Small props: set dressing with controlled density and purposeful placement.
5. Materials and lighting.
6. Atmosphere, VFX, particles, ambient motion, and audio.
7. Navigation and readability pass.

Use composition to guide players. Give important locations distinctive silhouettes and lighting. Keep routes readable. Use negative space intentionally. Avoid clutter around interactables and UI-critical gameplay.

## 8. Performance is part of asset quality

Set budgets before mass production. Measure the actual scene rather than inventing universal triangle limits.

- Reuse identical mesh assets and textures instead of importing duplicates.
- Organize large worlds for instance streaming.
- Use simplified collision and distant representations where appropriate.
- Reduce unnecessary unique materials, texture memory, transparency overdraw, dynamic lights, and physics-heavy decorative objects.
- Use anchored static decoration when physics is not required.
- Keep decorative objects out of expensive simulation paths.
- Test at low and high graphics settings and on representative target devices.
- Profile draw calls, memory, instance count, replication, and frame time with available Studio tools.
- Fix duplicate mesh IDs and repeated assets where possible.

## 9. Asset QA checklist

Reject or repair an asset if:
- Silhouette is weak or inconsistent with the art bible.
- Scale or pivot is wrong.
- Geometry is broken, paper-thin, intersecting, or visibly distorted.
- Normals or UVs create shading/texture defects.
- Texture resolution or material response is inappropriate.
- Collision is unusable or too expensive.
- It looks good only in a preview but poor in the real game camera.
- It causes avoidable memory, draw-call, or streaming problems.
- Its origin/license is unclear.

Review the whole kit together for consistency, not only each asset in isolation.

## 10. Required asset pipeline records

Maintain:
- `ART_BIBLE.md`
- `ASSET_CATALOG.md`: asset name, purpose, source, generator/model/tool, source file, exported file, texture maps, dimensions, triangle count if measurable, collision approach, and status.
- `ASSET_PIPELINE.md`: verified toolchain, commands, export/import settings, and repeatable steps.
- `ASSET_QA.md`: visual and technical inspection outcomes, known defects, and fixes.

Keep source assets editable. Never overwrite the only source file with an exported or destructive version.

## Definition of done

An environment is done only when the art direction is consistent, hero assets are distinctive, modular assets fit together, navigation and gameplay readability are strong, imports are clean, collision works, performance has been checked, and the scene has been inspected in actual Roblox play mode.
