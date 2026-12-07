---
name: roblox-massive-world-builder
description: Design and produce exceptionally large, visually rich, coherent Roblox open worlds using procedural terrain, generated meshes, modular asset kits, deterministic world dressing, region manifests, streaming-aware architecture, and measured visual/performance gates. Use when building a large map, open world, island, city, wilderness, or multiple connected regions.
---

# Roblox Massive World Builder

## Mission

Build worlds that feel enormous, authored, varied, beautiful, and worth exploring, without turning them into empty terrain, repetitive asset spam, or an unplayable pile of meshes.

This is a map-production skill, not a generic level-design checklist. It owns the full environment pipeline: reference analysis, world layout, procedural terrain, mesh generation, asset families, deterministic dressing, Roblox integration, visual review, streaming, profiling, and handoff.

**Primary quality target:** the finished world should look intentionally art-directed from the player's camera, feel spatially coherent at ground level, reveal new compositions while travelling, and remain performant on the project's minimum supported device.

## 0. Read the actual reference and project first

When the user supplies a reference repository, inspect its actual map-related source documents before planning. For AVENOR-style planning, start with:
- [AVENOR_Map_Performance.md](https://github.com/Qynl/AvenorPlanning/blob/main/AVENOR_Map_Performance.md)
- [AVENOR_Locations.md](https://github.com/Qynl/AvenorPlanning/blob/main/AVENOR_Locations.md)
- [AVENOR_Worlds.md](https://github.com/Qynl/AvenorPlanning/blob/main/AVENOR_Worlds.md)
- [AVENOR_Maps.md](https://github.com/Qynl/AvenorPlanning/blob/main/AVENOR_Maps.md)
- [AVENOR_MapLayouts.md](https://github.com/Qynl/AvenorPlanning/blob/main/AVENOR_MapLayouts.md)

Extract the transferable environment principles: distinct region identities, named subregions, a large but purposeful POI catalogue, natural and built geography, remote destinations, environmental discoveries, modular production, streaming, and profiling from the first greybox.

Treat those documents as a planning reference, not a rendered visual benchmark. They describe intended worlds and production rules; do not claim they prove that a finished map or particular visual style exists. Do not copy their wording or their setting. Ask the user for visual references if exact appearance is important.

Read the target game's repository instructions and existing world systems. Identify the current map source of truth, coordinate conventions, assets, terrain, region scripts, streaming configuration, and any existing generation pipeline. Preserve existing work.

## 1. Capability audit: choose a pipeline that can actually run

Before promising a generated world, inspect the current session and report which of these are genuinely available:

| Capability | What it enables | Evidence required |
|---|---|---|
| Roblox Studio project access | Import, place, inspect, and test assets in the real place | A working Studio/editor connection or project file workflow |
| Roblox Studio MCP / Assistant | Direct scene edits, generated meshes, procedural models, script edits | Connected tool and successful small test |
| Blender | Procedural geometry, Geometry Nodes, Python automation, UVs, exports | Executable Blender installation or a working connected tool |
| Python | Heightmap/colormap generation, manifests, placement data, image analysis | Python runtime and required libraries |
| Mesh/image generation | Hero assets, modular props, materials, reference concepts | Actual generation tool and usable exported files |
| Filesystem and import access | Batch export/import, project organization, manifests | Writable paths and confirmed import route |

Never assume Freebuff has Roblox Studio, Blender, a mesh generator, or a working MCP connection. A public API or documented feature is not proof of access in this session.

Run a tiny end-to-end proof before scaling:
1. Generate one small terrain tile or one representative mesh.
2. Export it in a supported format.
3. Import it into the target Roblox project.
4. Check orientation, scale, materials, collision, and appearance in Studio.
5. Record the exact tools and steps that worked.

If no 3D toolchain is available, still produce a high-quality world plan, deterministic manifests, terrain-generation source files, and Studio-ready scripts where appropriate. Mark the unexecuted parts clearly. Do not pretend a plan is an imported map.

## 2. World brief and visual target

Create a short world brief before generating anything:
- World fantasy and one-sentence identity.
- Region list and what makes each region visually distinct.
- Geography: coast, island, valley, mountain range, river basin, archipelago, urban basin, forest, or hybrid.
- Scale intention and measured travel-time goals.
- Player movement speed, camera height/FOV, traversal abilities, and target devices.
- Landmark hierarchy: global silhouette, regional landmarks, district landmarks, micro-discoveries.
- Architecture language and natural-material language.
- Palette, lighting, atmosphere, weather, and time-of-day range.
- Density rhythm: dense hubs, medium-density transitions, quiet wilderness, remote destinations.
- Required interiors, routes, vistas, and gameplay spaces.
- Explicit exclusions and things the user dislikes.

Use 3-5 visual references when possible. For each, identify concrete traits (shape, scale, composition, materials, lighting, vegetation, colour, density) rather than saying only "make it realistic" or "make it cool".

Create an art bible with:
- Primary, secondary, accent, and neutral colour roles.
- Shape/silhouette rules.
- Material families and roughness/texture language.
- Building proportions and modular grid.
- Foliage and rock families.
- Lighting and atmospheric rules.
- Prop density and negative-space rules.
- Player-scale references.

Do not choose a generic asset pack and let it determine the world's identity.

## 3. Design the world as a spatial system

### 3.1 Region hierarchy

Plan from large to small:

1. **World silhouette:** coastlines, mountain chains, major valleys, water bodies, skyline.
2. **Regions:** clearly differentiated geographic/ecological/architectural areas.
3. **Districts:** settlements, industrial areas, forests, cliffs, farms, ruins, lakeshores, etc.
4. **Major POIs:** memorable destinations with distinct silhouettes and a reason to visit.
5. **Secondary POIs:** smaller structures, overlooks, bridges, clearings, service buildings, docks, trailheads.
6. **Micro-discoveries:** small environmental stories, hidden spaces, unusual formations, scenic details, and optional discoveries.

Use a region graph, not a pile of unrelated points. Each district needs a spatial identity, boundaries, neighbours, routes, landmarks, and a reason to exist.

### 3.2 Density and travel rhythm

A huge map must not be uniformly full or uniformly empty. Plan intentional density bands:
- Dense destination cores.
- Active edges and transition corridors.
- Scenic connective routes.
- Quiet natural expanses.
- Remote destinations that reward travel.

Every long journey should have changing scenery, intermediate landmarks, optional stops, and readable orientation. Do not pad the map with featureless distance.

Use a POI catalogue with stable IDs, region/district ownership, category, silhouette, footprint, visual theme, discovery value, interior requirements, asset dependencies, and implementation status. A large catalogue is a content plan, not permission to build hundreds of bespoke structures immediately.

### 3.3 Top-down and 3D validation

Create a top-down region layout and a rough 3D blockout. Review both:
- Top-down: geography, routes, adjacency, spacing, boundaries, density.
- Ground-level: silhouettes, occlusion, scale, navigation, visual rhythm.
- Elevated viewpoints: skyline, landform composition, distant landmarks.
- Player camera: readability, framing, and actual traversal.

A map that looks excellent in a top-down diagram may be confusing at player height. A map that looks good in an editor fly-through may be empty from the actual gameplay camera.

## 4. Terrain generation: use the right representation

Do not model an entire continent as one giant mesh by default. Choose terrain representation by purpose:

| World element | Preferred approach |
|---|---|
| Broad hills, valleys, mountains, coast, seabed | Roblox Terrain, heightmaps, procedural terrain scripts |
| Cliffs, arches, caves, overhangs, distinctive rock silhouettes | Purpose-built modular meshes or sculpted mesh assets |
| Roads, paths, retaining walls, riverbanks | Spline/curve-based geometry or modular pieces, integrated with terrain |
| Large buildings and landmarks | Modular building kits plus selected hero meshes |
| Trees, rocks, shrubs, boulders | Reusable mesh families placed with deterministic scatter |
| Tiny set dressing | Reusable low-cost props, decals/material variation, selective detail |

### 4.1 Roblox Terrain heightmap pipeline

When Studio is available, prefer Roblox Terrain for broad organic landforms:
1. Generate a grayscale heightmap from a deterministic world seed.
2. Generate an optional colormap using the same coordinate system and biome masks.
3. Inspect the heightmap and colormap as ordinary images before import.
4. Import a small test region in Studio.
5. Check scale, vertical range, shoreline, slope, biome transitions, and material assignment.
6. Expand into adjacent tiles only after the test imports cleanly.
7. Sculpt and paint the imported terrain in Studio where authored corrections are needed.

Roblox's terrain is voxel-based, with 4×4×4-stud cells. The documented heightmap import uses one pixel per 4 studs and supports up to 4096×4096 pixels. Calculate the resulting world dimensions explicitly before generating images. Do not silently exceed the importer limit.

For tiled heightmaps:
- Use one global coordinate system and one deterministic seed.
- Generate tile borders from identical world-space samples so adjacent edges match exactly.
- Include shared border samples where the export format permits.
- Keep vertical scale and height range identical across tiles.
- Check seams after import from ground and elevated camera positions.
- Do not independently randomize each tile's terrain.

### 4.2 Terrain shape quality

Use layered, controlled signals rather than raw random noise:
- Macro forms define mountain ranges, basins, plateaus, islands, and broad valleys.
- Meso forms define ridges, gullies, foothills, drainage, and local landform character.
- Micro forms add restrained erosion, rock breakup, and surface variation.

Use masks for coast, water, slope, elevation, biome, roads, buildable zones, and protected landmarks. Shape landforms around plausible drainage and geography. Avoid the classic procedural-map look: evenly distributed bumps, noisy coastlines, identical hills, and random biome blobs.

Roads, rivers, beaches, and buildable areas must be planned with terrain, not pasted on afterwards. Ensure routes have suitable grades and that the terrain does not create accidental invisible walls or awkward collision.

## 5. Mesh generation and procedural asset production

Use generated meshes for distinctive authored forms, not as a substitute for world composition.

### 5.1 Roblox-native generation

If Roblox Studio Assistant or a compatible Studio MCP generation tool is actually connected:
- Use mesh generation for a limited number of hero assets and distinctive props.
- Use bounding Parts to constrain dimensions and placement.
- Set an explicit triangle target appropriate to the asset; do not blindly accept defaults.
- Request segmentation only where separate components are useful for editing or materials.
- Review multiple previews before accepting.
- Inspect the final MeshPart in Studio for silhouette, texture quality, scale, pivot, and collision.
- Use procedural models for repeatable parameter-driven assets when the generator is editable and safe.

Do not assume the tool is available in Freebuff. Roblox Studio's own Assistant supports mesh and procedural-model workflows, but those features require the appropriate Studio environment and access.

### 5.2 Blender procedural pipeline

If Blender is available, use it for:
- Terrain-adjacent cliffs, rock formations, arches, caves, and hero landmarks.
- Modular building families and architectural details.
- Reusable foliage and prop families.
- Geometry Nodes scatter for trees, rocks, grass clumps, debris, and repeated architectural elements.
- UVs, trim sheets, texture atlases, and controlled material variation.
- LOD variants and collision proxies where needed.

Use Geometry Nodes to instance a small, curated library of source assets over masks and curves. Preserve instancing during procedural layout where possible. Do not convert every repeated object into unique geometry without a clear reason. For Roblox placement, the preferred result is usually a small set of uploaded source MeshParts duplicated and transformed in Studio, not thousands of unique mesh uploads.

Create separate export collections for:
- Reusable source assets.
- Hero assets.
- LOD assets.
- Collision proxies.
- Terrain/cliff modules.
- Materials/textures.

Export only what the Roblox project needs. Use a supported interchange format such as FBX, glTF/GLB, or OBJ according to the asset's hierarchy/material requirements and the current Studio importer. Validate every format with a small sample first.

### 5.3 Generated asset prompt quality

Each generation prompt must specify:
- Exact object purpose and world region.
- Silhouette and proportions.
- Art direction and material palette.
- Target dimensions or bounding box.
- Required separate editable parts.
- Texture requirements.
- Pivot/origin expectation.
- Collision needs.
- Triangle/detail target.
- What must be excluded.

Generate asset families, not unrelated one-off props. For example, a settlement kit should share roof pitch, wall thickness, window proportions, trim language, material response, and scale. Variation should come from controlled parameters and combinations.

Reject generated assets with:
- Baked-in lighting or fake shadows in textures.
- Blobby or noisy silhouettes.
- Unusable topology or distorted proportions.
- Excessive tiny details that vanish at gameplay distance.
- Unclear pivots or awkward collision.
- Inconsistent scale or style.
- Unclear source/license.

## 6. Modular world kit and asset reuse

Build a reusable kit before mass placement:
- Terrain transition pieces and cliff modules.
- Road, path, curb, bridge, wall, fence, and retaining-wall families.
- Building wall, corner, roof, floor, window, door, trim, stair, and balcony modules.
- Tree, bush, rock, boulder, grass, and ground-cover families.
- Street furniture, lighting, signs, docks, and environmental props.
- Region-specific hero assets.

Use a modular grid and consistent pivot conventions. Each kit needs documented dimensions, snap points, allowed rotations, material slots, collision strategy, and intended region.

Reuse the same underlying uploaded mesh asset for repeated objects. Do not import a complete city or forest as one giant scene if it destroys mesh reuse. Import source assets once, then assemble copies in Studio. Organize by spatially local chunks and logical asset groups.

## 7. Deterministic world dressing

Procedural placement must be art-directed and reproducible.

For every generated placement, derive randomness from a stable combination of:
- World seed.
- Region ID.
- Chunk/tile coordinate.
- Asset family ID.
- Placement index or stable cell ID.

Do not use one global random stream whose output changes across the entire map when a single object is added.

Use spatial masks and constraints:
- Slope and elevation.
- Terrain material/biome.
- Distance to roads, paths, buildings, water, and POIs.
- Exclusion and protected zones.
- Density maps and sightline/landmark clearance.
- Minimum spacing and overlap checks.
- Region-specific asset allowlists.

Scatter should create natural clusters and gaps, not uniform wallpaper. Vary scale, rotation, tint, and species within art-directed ranges. Avoid random rotation on assets with strong directional meaning. Do not scatter props across walkable routes, building footprints, water surfaces, or important sightlines.

Keep the generated placement manifest separate from source assets. A regeneration should reproduce the same world unless the seed or explicit parameters change.

## 8. World composition and visual polish

### 8.1 Landmark hierarchy

Every region needs:
- One or more long-distance identity silhouettes.
- District-scale orientation landmarks.
- Local points of visual interest.
- Small discoveries for close exploration.

Use contrast, shape, elevation, and controlled colour to make landmarks legible. Avoid making every object equally tall, bright, saturated, or detailed.

### 8.2 Composition at player scale

Review from:
- Spawn/arrival view.
- Main route at normal movement speed.
- High viewpoint.
- District transition.
- Remote vista.
- Interior entrance and interior space.
- Shoreline/river/forest edge where relevant.

Check foreground, midground, and background layers. Use negative space to let major forms breathe. Create framed views and reveal landmarks gradually. Keep important routes readable without turning every destination into a giant marker.

### 8.3 Detail hierarchy

Spend detail where players can see and interact with it:
- High detail: hero landmarks, close-range props, entrances, focal architecture.
- Medium detail: street/building facades, nearby terrain, vegetation clusters.
- Low detail: distant silhouettes, background ridges, far skyline, non-interactive scenery.

Do not decorate every square metre equally. Strong composition and material consistency beat raw object count.

### 8.4 Lighting and atmosphere

Establish lighting before final set dressing. Use a controlled time-of-day and atmosphere baseline, then test alternate conditions. Check that:
- Materials retain readable value separation.
- Distant landmarks remain visible.
- Fog does not hide navigation-critical information.
- Shadows do not create noisy black patches.
- Water, glass, foliage, and transparent effects do not overwhelm the scene.
- The world still reads at low graphics quality.

## 9. Roblox world architecture and streaming

Treat a massive map as spatially partitioned content:
- Organize regions and chunks by stable IDs and bounds.
- Keep models spatially local; avoid one enormous container model for the entire world.
- Separate reusable source assets from placed world instances.
- Keep server-owned world state separate from client-only ambience.
- Store only data needed immediately in replicated containers.
- Avoid loading all regions and all decoration on every client.
- Ensure important nearby geometry and route connections arrive reliably.
- Test transitions at realistic traversal speeds, teleports, respawns, and region boundaries.

Use Workspace instance streaming for large worlds when compatible with the experience. Test actual stream-in/stream-out behavior, not just the Studio edit view. Consider model-level LOD/SLIM for suitable static models when supported, but verify compatibility and grouping. Keep models spatially compact and logically grouped. Do not make a whole district one atomic or persistent model.

Use distant visual stand-ins for skyline and landforms where useful, but make sure they are not mistaken for playable or collidable content. Any LOD strategy must be tested at actual camera distances and graphics settings.

## 10. Collision, physics, and navigation

Visual geometry and collision geometry have different jobs:
- Use simple collision for decorative assets.
- Use accurate collision only where player interaction requires it.
- Avoid collision on tiny decorative foliage and debris.
- Ensure terrain, roads, stairs, ramps, bridges, and doorways are traversable.
- Check avatar scale, jump height, movement speed, and camera clearance.
- Avoid accidental snag points, invisible walls, floating props, and gaps between terrain tiles.
- Keep static world geometry anchored.
- Avoid unnecessary physics assemblies and constraints.

Use Roblox MeshPart collision fidelity deliberately. More precise collision is not automatically better; validate the interaction need and performance cost.

## 11. Performance budgets: measure before scaling

Do not invent universal limits for part count, triangle count, map dimensions, player count, or FPS. Establish budgets from a representative benchmark on target devices.

Build a benchmark slice containing:
- A dense settlement block.
- A natural landscape with foliage and long sightlines.
- A complex landmark.
- An interior cluster.
- A transition route between chunks.
- A combined scene with the intended lighting and effects.

Measure:
- Client frame time and frame-rate stability.
- Client and server memory.
- Draw calls and rendered geometry where available.
- Unique mesh/texture IDs and asset reuse.
- Instance counts by chunk and category.
- Join time and time to playable state.
- Streaming delays, missing geometry, and visible pop-in.
- Physics cost and collision density.
- Network traffic and replication cost.
- Performance on minimum supported mobile and typical desktop.

Profile with Roblox MicroProfiler, Developer Console, performance stats, and Studio multi-client/device/network tests when available. Compare captures before and after each major art pass.

Common problems to actively prevent:
- Thousands of unique mesh IDs for visually identical assets.
- Importing a complete map as one monolithic asset.
- Excessive tiny Parts and deeply nested hierarchies.
- Too many unique materials and texture sets.
- High transparency overdraw.
- Too many shadow-casting lights and objects.
- Dense foliage collision.
- Unbounded particle or animation effects.
- Large persistent models that defeat streaming.
- Heavy replicated content in ReplicatedStorage.
- Terrain tiles with seams or streaming holes.

## 12. Production stages and stop/go gates

### Stage A — Reference and concept
Deliver: reference analysis, world brief, art bible, region list, top-down map, scale assumptions, tool audit, and risk list.

**Gate:** world identity is distinct; the layout has a clear spatial logic; the generation pipeline is feasible or its limitations are explicit.

### Stage B — Terrain and macro blockout
Build: one representative terrain tile, coastline/river system, major elevation forms, primary routes, and region boundaries.

**Gate:** no major terrain seams; traversal feels good; map scale and travel-time assumptions are measured; terrain imports correctly.

### Stage C — Visual proof district
Build one small but complete district with:
- A hero landmark.
- One reusable building/prop kit.
- One natural asset family.
- Roads/paths and transitions.
- Lighting and material pass.
- A few POIs and micro-discoveries.

**Gate:** district looks coherent from multiple player viewpoints, assets are reusable, and performance is acceptable on the minimum test device.

### Stage D — Procedural production
Scale terrain tiles, modular kits, asset families, and deterministic scatter. Generate by region/chunk, review each batch, and preserve stable IDs and manifests.

**Gate:** no uncontrolled duplication, no style drift, no placement errors, no broken boundaries, and measured budgets remain healthy.

### Stage E — Authored landmark and POI pass
Build unique landmarks and distinctive destinations. Give each a silhouette, purpose, approach, interior/interaction plan if needed, and clear region identity.

**Gate:** POIs feel genuinely different and are connected by meaningful travel, not repeated templates with different names.

### Stage F — Lighting, atmosphere, and polish
Refine materials, time-of-day, weather, vegetation, water, ambient effects, distant scenery, and camera composition.

**Gate:** screenshots from agreed viewpoints meet the art bible and maintain readability at low graphics settings.

### Stage G — Streaming, traversal, and performance
Test region transitions, fast movement, long routes, teleport/respawn, low-end devices, and busy areas.

**Gate:** no critical streaming holes or blockers; memory/frame time meet project targets; known limitations are recorded.

### Stage H — Final world review
Deliver an in-Studio review, map/region manifests, asset catalogue, test evidence, known issues, and exact next steps.

A stage cannot be marked complete because files were generated. It advances only after the gate is checked with evidence.

## 13. Required project artifacts

Create only the artifacts the project will maintain, but for a large world the normal set is:
- `WORLD_BRIEF.md`: identity, art direction, scale, devices, and constraints.
- `WORLD_LAYOUT.md`: region graph, routes, landmarks, and top-down plans.
- `REGION_CATALOG.md`: stable region/district/POI IDs and status.
- `ASSET_BIBLE.md`: asset families, scale, pivots, materials, and art rules.
- `GENERATION_CONFIG.json`: seeds, tile size, height range, biome masks, density parameters, and generator versions.
- `PLACEMENT_MANIFEST.json`: stable asset IDs and world transforms.
- `ASSET_CATALOG.csv`: source, license, dimensions, mesh IDs, collision, and QA status.
- `WORLD_PERFORMANCE.md`: device matrix, measurements, budgets, and regressions.
- `WORLD_CHANGELOG.md`: seed/config changes and regeneration history.

Keep source assets and generated output separate. Never overwrite the only editable source with a destructive export.

## 14. Definition of done

The map is done only when:
- Its geography and region identities are recognisable.
- The world has a deliberate density rhythm and no accidental empty padding.
- Main routes and transitions are traversable.
- Major landmarks and POIs have distinct silhouettes and authored purpose.
- Procedural content is deterministic and reproducible.
- Asset families are consistent and reused efficiently.
- Terrain and mesh seams are checked in Studio.
- Collision and player-scale navigation are checked.
- Streaming has been tested across real routes.
- Visual quality has been reviewed from actual player viewpoints.
- Performance has been measured on the minimum supported device.
- Asset provenance and licenses are documented.
- Unverified checks and remaining limitations are explicit.

## 15. Final report format

Report:
1. What world/region/chunk was actually built.
2. Tools and versions actually used.
3. Terrain generation method and seed/config.
4. Mesh/asset families generated and imported.
5. Files and Roblox instances changed.
6. Screenshots or visual review viewpoints.
7. Tests actually run and measured results.
8. Performance comparison against the baseline.
9. What remains NOT VERIFIED.
10. The next highest-value production step.

Never say "massive map completed" if only a heightmap, blockout, asset pack, or planning document was produced.
