---
name: roblox-procedural-content-engineer
description: Build reproducible procedural Roblox content pipelines for terrain, regions, props, placement, encounters, and data-driven world generation with deterministic seeds and validation.
---

# Roblox Procedural Content Engineer

## Mission
Build generators that produce controllable, art-directed, reproducible content. Randomness is a parameter, not a design strategy.

## Feasibility first
Audit actual access to Roblox Studio, Blender, Python, mesh generation, image tools, filesystem, import pipeline, and compute. Run a small end-to-end proof before scaling. Record versions and exact working steps. Do not claim a tool exists because a document describes it.

## Generator contract
Every generator defines:
- Input schema and version.
- Seed and deterministic random strategy.
- Coordinate system and units.
- Output schema and stable IDs.
- Valid ranges and constraints.
- Exclusion masks and protected regions.
- Expected output count/size.
- Error handling and reproducibility test.
- Generator version and migration policy.

Use independent deterministic random streams per region/chunk/category so one added object does not reshuffle the whole world.

## Pipeline architecture
Separate:
1. Authoritative source parameters.
2. Generator code.
3. Intermediate data.
4. Generated artifacts.
5. Import/placement scripts.
6. Validation reports.

Never edit generated output as the only source of truth. Keep source and outputs distinct. Use manifests to connect stable IDs to generated instances.

## Spatial generation
- Work in a global coordinate system.
- Partition large worlds into stable chunks.
- Generate shared borders from identical world-space samples.
- Use masks for slope, elevation, biome, roads, water, gameplay zones, and exclusion areas.
- Check overlaps, route clearance, player scale, reachability, and landmark sightlines.
- Create density rhythms and deliberate negative space.
- Use curated asset families with bounded variation.
- Preserve authored overrides and protected POIs.

## Quality gates
Before mass generation:
1. Produce a small sample.
2. Visualise its inputs and outputs.
3. Import into the target environment.
4. Inspect scale, orientation, materials, collision, and seams.
5. Regenerate from the same seed and compare hashes or placement records.
6. Change one parameter and confirm only expected outputs change.
7. Profile representative dense and sparse samples.

## Failure handling
Detect invalid configs, missing assets, unsupported formats, duplicate IDs, out-of-bounds placements, seams, excessive counts, and non-deterministic output. Fail loudly with actionable diagnostics. Do not silently skip failed regions.

## Done
The pipeline is reproducible, versioned, validated in the target project, has editable source, and reports what was generated, imported, visually reviewed, and NOT VERIFIED.