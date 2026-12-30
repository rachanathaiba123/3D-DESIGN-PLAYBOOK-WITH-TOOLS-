# 06 — Optimization & Export

## Optimization

- **Polycount budget** (rough real-time targets): mobile prop 0.5–5k tris; PC/console prop 5–50k; hero character 50–150k. Film/print don't care; real-time does.
- **Retopology**: rebuild dense sculpts as clean quad meshes (Blender, Quad Remesher, ZRemesher).
- **Decimation**: fast triangle reduction for static assets — check silhouette after.
- **LODs**: 3–4 levels (100% / 50% / 25% / 10% tris) with screen-size switching.
- **Texture budget**: 2K for hero assets, 1K props, 512 clutter; compress (KTX2/Basis for web, BC7 for engines).
- **Draw calls**: merge meshes sharing a material; use texture atlases; instance repeated geometry.
- **Instancing > duplication** for trees, bolts, crowds.

## File formats

| Format | Strengths | Use for |
|---|---|---|
| **glTF / GLB** | PBR-native, compact, "JPEG of 3D" | Web, engines, sharing — default choice |
| **FBX** | Animation, skeletons, broad DCC support | Maya/Max ↔ engine pipelines |
| **OBJ** | Dead simple geometry + MTL | Static interchange, legacy tools |
| **USD / USDZ** | Scene composition, layers, variants | Film pipelines, Apple AR Quick Look |
| **STL** | Triangle soup, no materials | 3D printing |
| **STEP** | Exact CAD solids (B-rep) | Manufacturing, editable CAD exchange |
| **3MF** | Modern printing container (units, color, metadata) | 3D printing, preferred over STL |
| **BLEND / .ma / .hip** | Native project files | Source of truth — always keep |

## Export checklist

- [ ] Transforms applied (rotation/scale = identity), origin sensible (base center for props)
- [ ] Units and up-axis match the target (see ch. 01)
- [ ] Triangulate on export for game/web targets (avoids ngon surprises)
- [ ] Normals/tangents exported; hard edges marked
- [ ] Materials use the target's PBR convention (metal/rough vs spec/gloss)
- [ ] Texture paths relative/packed; naming consistent
- [ ] Animation: bake constraints, correct frame range, root motion decision
- [ ] Reimport the exported file into a fresh scene and verify before shipping

## Web compression

- **Draco**: geometry compression (10–20× smaller); decode cost is small.
- **Meshopt**: alternative geometry compression, faster decode.
- **KTX2/Basis**: GPU-native texture compression for three.js/Babylon.
- Pipeline: `gltf-transform` CLI or `gltfpack` to weld, prune, compress in one step.

**Next:** [07 — 3D Printing](07-3d-printing.md) · [08 — Web & Real-time 3D](08-web-realtime-3d.md)
