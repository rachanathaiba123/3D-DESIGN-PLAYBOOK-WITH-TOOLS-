# 01 — Fundamentals

## Core concepts

- **Mesh**: vertices (points), edges (lines), faces (polygons). Triangles are what GPUs actually render; quads are what humans prefer to model with.
- **Topology**: how edges flow across a surface. Clean topology = mostly quads, even density, edge loops following the form. Bad topology causes shading artifacts and deformation problems.
- **Normals**: per-vertex/per-face direction vectors that determine how light hits a surface. "Shade smooth" interpolates normals; flipped normals make faces invisible or black.
- **Coordinate systems**: Blender is Z-up, right-handed; Maya/Unity are Y-up; Unreal is Z-up, left-handed. Know your target before exporting.
- **Units and scale**: model at real-world scale (meters for games/web, millimeters for printing). Fix scale early — physics, lighting, and slicers all depend on it.

## The vocabulary you'll meet everywhere

| Term | Meaning |
|---|---|
| Extrude | Push a face/edge out into new geometry |
| Bevel | Round or chamfer an edge |
| Loop cut | Add an edge ring around a mesh |
| Subdivision | Smooth by splitting faces (Catmull-Clark) |
| Boolean | Union / difference / intersection of solids |
| Modifier / non-destructive stack | Operations applied procedurally, editable until applied |
| UV map | 2D flattening of the surface for texturing |
| PBR | Physically Based Rendering material model |
| Bake | Precompute detail (normals, AO, light) into textures |

## First-week exercises

1. **Navigation drill**: orbit, pan, zoom, frame selection until it's muscle memory.
2. **Primitive mash-up**: build a table, a mug, and a house from cubes/cylinders only.
3. **Modifier stack**: cube → bevel → subdivision; observe how order changes the result.
4. **Normals debugging**: intentionally flip normals, then fix them (recalculate outside).

## Common beginner mistakes

- Modeling with triangles everywhere → shading pinches. Prefer quads; triangulate only at export.
- Ignoring scale → giant/tiny imports in engines and slicers.
- Applying modifiers too early → losing editability. Keep stacks live until the end.
- One giant mesh → separate objects by material and by function.

**Next:** [02 — Modeling](02-modeling.md)
