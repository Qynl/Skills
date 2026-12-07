# Terrain Generation Reference

## Preferred Roblox path

Roblox Terrain is a voxel representation suited to broad natural landforms. The Creator Hub documents Terrain Editor generation, heightmap/colormap import, and scripted terrain creation.

- Terrain overview: https://create.roblox.com/docs/parts/terrain
- Terrain Editor: https://create.roblox.com/docs/studio/terrain-editor

Important import facts:
- Terrain uses 4×4×4-stud voxel cells.
- Heightmap import maps one pixel to 4 studs.
- Documented maximum heightmap dimensions are 4096×4096 pixels.
- Heightmap luminance controls elevation.
- Optional colormap colours map to terrain materials.

Always verify current limits in official docs before producing a full map. Convert pixel dimensions to studs before generation. Choose a tile size that fits the importer and your streaming/production layout.

## Heightmap construction

Build a heightmap from multiple spatial scales:
1. Macro elevation: continents, islands, basins, ridgelines, broad valleys.
2. Meso terrain: foothills, drainage channels, terraces, local ridges.
3. Fine terrain: restrained erosion and surface breakup.

Use domain masks and shaped features. Do not use unconstrained noise as the whole design. It creates generic bumpy terrain and random coastlines.

Useful masks:
- Coastline and water.
- Slope.
- Elevation bands.
- Biome.
- River/drainage.
- Road/path corridor.
- Buildable flat areas.
- Landmark protection.
- Scatter exclusion.

Use deterministic world-space coordinates and a stable seed. Generate every tile from the same global function. Adjacent tile borders must sample identical values. Keep height range, scale, and coordinate origin consistent across all tiles.

## Colormap

Generate the colormap from the same masks and world coordinates as the heightmap. Use broad material regions with deliberate transitions. Do not encode tiny noisy material speckles that will become visual noise. Check the actual Roblox terrain material mapping after import; image colours may map to nearest supported material rather than arbitrary RGB material values.

## Tiled-world seam checks

For each adjacent tile pair:
- Compare border pixel values before import.
- Import both into a test place.
- Inspect from ground level and high viewpoints.
- Check height discontinuities, material discontinuities, water gaps, and collision.
- Reimport after changing global scale or vertical range.
- Keep a manifest of tile coordinates and generation seed.

## Terrain versus mesh decision

Use Terrain for large continuous landforms. Use meshes for authored cliffs, arches, overhangs, cave entrances, sculptural rock formations, and hero landmarks that need controlled silhouettes. A giant terrain mesh is usually a poor default because it complicates chunking, collision, and reuse.

## Reference links
- Roblox environmental terrain: https://create.roblox.com/docs/parts/terrain
- Terrain Editor: https://create.roblox.com/docs/studio/terrain-editor
- Heightmap importer service: https://create.roblox.com/docs/reference/engine/classes/HeightmapImporterService
