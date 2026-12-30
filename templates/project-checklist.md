# 3D Project Checklist

Copy this into your project notes and tick as you go.

## Brief & reference
- [ ] Deliverable defined (still / animation / game asset / print / web scene)
- [ ] Target platform + technical budget (tris, textures, file size) written down
- [ ] Reference board collected (silhouette, materials, mood)
- [ ] Scale and units decided (m / cm / mm; up-axis)

## Modeling
- [ ] Blockout approved against reference before detailing
- [ ] Clean topology (quads, even density, loops follow form)
- [ ] No non-manifold geometry, doubles, or flipped normals
- [ ] Objects named and organized; modifiers kept live until final

## UV & texturing
- [ ] Seams hidden, islands padded, texel density consistent
- [ ] UV grid check passed (no stretching)
- [ ] Bakes clean (no seams/skew), correct normal-map convention
- [ ] PBR values sane (metallic binary, albedo in range)

## Look & motion
- [ ] Lighting reads: key/fill/rim or HDRI + accents
- [ ] Color management consistent (AgX/Filmic/ACES)
- [ ] Rig tested at extreme poses (if animated)
- [ ] Frame rate + root-motion decision recorded

## Export & delivery
- [ ] Transforms applied, origin sensible
- [ ] Format matches target (GLB web / FBX engine / STL-3MF print / USDZ AR)
- [ ] Compression applied where relevant (Draco/meshopt/KTX2)
- [ ] **Reimported into a fresh scene/tool and verified**
- [ ] Source file (.blend/.ma/.hip/.f3d) archived with textures
- [ ] Final files named and versioned (`asset_v03.glb`)

## Post-mortem (2 minutes)
- What slowed me down? What gets templated next time?
