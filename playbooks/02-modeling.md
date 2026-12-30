# 02 — Modeling

## Choose a modeling approach

| Approach | Best for | Typical tools |
|---|---|---|
| Box / poly modeling | Hard-surface props, game assets, architecture | Blender, Maya, 3ds Max |
| Sculpting | Characters, creatures, organic detail | ZBrush, Blender sculpt mode, Nomad Sculpt |
| Procedural / node-based | Parametric assets, motion graphics, environments | Houdini, Blender Geometry Nodes |
| CAD / parametric solids | Mechanical parts, 3D printing, product design | Fusion 360, FreeCAD, SolidWorks, Onshape |
| Photogrammetry / scanning | Real-world objects and spaces | Polycam, RealityCapture, Meshroom |
| AI / generative 3D | Fast concept meshes, blockouts | Meshy, Tripo, Luma Genie |

## Hard-surface workflow (poly modeling)

1. **Blockout**: rough primitives for silhouette and proportions. Check against reference from multiple angles.
2. **Primary forms**: refine big shapes; keep polycount low.
3. **Support loops + subdivision** (or bevel-weight workflow) for clean rounded edges.
4. **Secondary detail**: panel lines, bolts, vents — model or plan to bake/texture them.
5. **Cleanup**: merge doubles, check non-manifold edges, consistent normals.

## Sculpting workflow

1. Base mesh or dyntopo blockout → 2. Primary forms (move/clay brushes) → 3. Secondary forms (creases, muscle) → 4. Surface detail (pores, scratches) → 5. **Retopology** to an animation-friendly mesh → 6. Bake high-poly detail to normal map (see ch. 03).

## CAD workflow (for printing / manufacturing)

1. Sketch with constraints → 2. Extrude/revolve → 3. Fillets & chamfers last → 4. Parametric timeline stays editable → 5. Export STL/STEP (see ch. 07).

## Rules of thumb

- Reference images in at least two orthographic views before starting.
- Silhouette first, detail last.
- Keep a low-poly and high-poly version when baking is planned.
- Name objects and collections from day one (`SM_crate_01`, `high/`, `low/`).
- Non-destructive until forced: modifiers, booleans with cutters kept hidden, not applied.

**Next:** [03 — UV, Texturing & Materials](03-uv-texturing-materials.md)
