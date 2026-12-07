# Mesh and Procedural Asset Pipeline

## Roblox-native mesh generation

Roblox Studio Assistant can generate textured meshes and procedural models when that environment and capability are available. Mesh generation supports prompt-based or reference-image-based requests, a bounding Part, and an optional maximum triangle count. Procedural models use parameterized generator modules and can regenerate when attributes or size change.

Official references:
- Assistant for Studio: https://create.roblox.com/docs/assistant/guide
- Procedural models: https://create.roblox.com/docs/parts/procedural-models
- Meshes: https://create.roblox.com/docs/parts/meshes

Do not assume these tools are available through a separate agent such as Freebuff. Verify the actual Studio connection first.

## Blender and Geometry Nodes

Use Blender for authored source geometry, modular kits, and controlled procedural distribution. Geometry Nodes can instance objects or collections onto points, faces, edges, or corners. This makes it useful for vegetation, rocks, repeated facade elements, and environmental clutter.

Official reference:
- Blender Geometry Nodes instances: https://docs.blender.org/manual/en/latest/modeling/geometry_nodes/instances.html
- Instance on Elements: https://docs.blender.org/manual/en/latest/modeling/geometry_nodes/instances/instance_on_elements.html

Preserve source collections and instance relationships during authoring. Export a small set of unique source assets, then place repeated copies in Roblox using shared mesh asset IDs. Do not export every scatter copy as a unique mesh.

## Import formats

Roblox Studio's importer supports FBX, OBJ, and glTF/GLB mesh workflows. The exact hierarchy differs by format. Validate one small asset before batch export/import.

- Importer: https://create.roblox.com/docs/studio/importer

Use:
- FBX when the project needs a hierarchy or established FBX workflow.
- GLB/glTF when the material/scene hierarchy behavior is appropriate.
- OBJ for simpler static geometry when its limitations are acceptable.

Do not select a format by habit. Verify material slots, transforms, object names, hierarchy, and textures in Studio.

## Mesh design rules

- Use real scale and consistent units.
- Apply/verify transforms and normals.
- Keep pivots intentional.
- Use clean UVs and texture reuse.
- Avoid baked lighting in reusable textures.
- Separate visual mesh from collision proxy.
- Use LODs for important large/distant objects where useful.
- Avoid high-poly detail that is invisible at gameplay camera distance.
- Preserve editable .blend source files and export reproducibly.

## Geometry Nodes scatter rules

- Use masks for slope, elevation, biome, road distance, and protected zones.
- Use deterministic seeds.
- Cluster assets naturally and leave negative space.
- Vary scale/rotation only within art-directed bounds.
- Avoid placing assets on routes, entrances, water, buildable pads, or landmark silhouettes.
- Maintain source asset IDs and a placement manifest.
