# Tools Catalog

Curated tools by pipeline stage. Prices are indicative (check vendor sites); "Free" means genuinely usable free tier or open source.

## All-in-one DCCs (model, texture, light, animate, render)

| Tool | Price | Platforms | Notes |
|---|---|---|---|
| **Blender** | Free (open source) | Win/mac/Linux | The default recommendation; covers the whole pipeline incl. sculpt, geometry nodes, video editing |
| **Maya** | Subscription (Indie tier available) | Win/mac/Linux | Industry standard for animation/rigging in film & games |
| **3ds Max** | Subscription (Indie tier) | Windows | Archviz and hard-surface stronghold |
| **Cinema 4D** | Subscription | Win/mac | Motion design standard, friendly learning curve |
| **Houdini** | Apprentice free (non-commercial), paid Indie/FX | Win/mac/Linux | Procedural everything: FX, environments, crowds |
| **Modo** | Subscription | Win/mac | Fast hard-surface modeling + rendering |

## Sculpting

| Tool | Price | Platforms | Notes |
|---|---|---|---|
| **ZBrush** | Subscription (ZBrushCore lighter tier) | Win/mac | Industry sculpting standard; ZRemesher retopo |
| **Blender sculpt mode** | Free | All | Dyntopo + multires; very capable |
| **Nomad Sculpt** | ~$15 one-time | iPad/Android | Best mobile sculpting; exports glTF/OBJ |

## CAD / parametric (functional parts, printing, product)

| Tool | Price | Platforms | Notes |
|---|---|---|---|
| **Fusion 360** | Free personal-use tier, paid commercial | Win/mac/browser | Sketch→solid timeline; CAM included |
| **FreeCAD** | Free (open source) | All | Parametric, improving fast (1.0+ topo-naming fix) |
| **Onshape** | Free public-document tier | Browser | Full cloud CAD, great collaboration |
| **SolidWorks** | Paid (maker tier via 3DEXPERIENCE) | Windows | Mechanical industry standard |
| **Plasticity** | ~$99–299 one-time | Win/mac/Linux | "CAD for artists", NURBS modeling made friendly |
| **Tinkercad** | Free | Browser | Simplest entry point, great for beginners/kids |

## Texturing & materials

| Tool | Price | Platforms | Notes |
|---|---|---|---|
| **Substance 3D Painter** | Subscription (Steam perpetual option) | Win/mac/Linux | Layer-based PBR painting on models; smart materials |
| **Substance 3D Designer** | Subscription | Win/mac/Linux | Node-based procedural material authoring |
| **Mari** | Subscription | Win/Linux | Film-grade texture painting, massive UDIM sets |
| **ArmorPaint** | ~€19 (or build free) | Win/mac/Linux | Open-source Substance Painter alternative |
| **Material Maker** | Free (open source) | All | Node-based procedural materials, Godot-based |
| **Poly Haven / ambientCG** | Free CC0 | Web | HDRIs, PBR textures, models |

## Rendering & presentation

| Tool | Price | Notes |
|---|---|---|
| **Cycles / EEVEE** | Free (in Blender) | Path tracing / real-time |
| **KeyShot** | Paid | Easiest CAD→product-shot renderer |
| **V-Ray / Corona** | Subscription | Archviz standards |
| **Redshift / Octane** | Subscription | GPU speed for lookdev/mograph |
| **Marmoset Toolbag** | Paid (perpetual options) | Real-time asset presentation + excellent baker |
| **D5 Render / Twinmotion** | Free tiers | Real-time archviz, fast scene dressing |

## Rigging & animation helpers

| Tool | Price | Notes |
|---|---|---|
| **Mixamo** | Free (Adobe account) | Auto-rig humanoids + mocap library, FBX export |
| **Rigify** | Free (in Blender) | Production meta-rigs |
| **Auto-Rig Pro** | ~$40 | Fast Blender rigging + engine export presets |
| **Cascadeur** | Free tier / paid | Physics-assisted keyframe animation |

## Scanning / photogrammetry / AI 3D

| Tool | Price | Notes |
|---|---|---|
| **Polycam** | Free tier | Phone LiDAR/photo scanning, GLB/USDZ export |
| **Luma AI** | Free tier | NeRF/Gaussian-splat capture + Genie text-to-3D |
| **RealityCapture** | Free for small revenue (Epic) | Fast, high-quality photogrammetry |
| **Meshroom** | Free (open source) | Node-based photogrammetry (CUDA) |
| **Meshy / Tripo** | Free tiers | Text/image-to-3D generation; treat output as blockout, retopo before production |

## Mesh repair / optimization / conversion

| Tool | Price | Notes |
|---|---|---|
| **MeshLab** | Free | Mesh inspection, decimation, repair |
| **Meshmixer** | Free (legacy, still works) | Sculpt-lite, hollowing, supports, repair |
| **Instant Meshes** | Free | Fast auto-retopology |
| **gltf-transform / gltfpack** | Free CLI | glTF optimization: weld, prune, Draco/meshopt, KTX2 |
| **Simplygon** | Paid (free tier) | Industrial LOD/remesh automation |

## 3D printing slicers

| Tool | Price | Notes |
|---|---|---|
| **PrusaSlicer** | Free | Excellent defaults, tree supports, repair on Windows |
| **OrcaSlicer** | Free | Prusa/Bambu-derived, popular for Klipper/Bambu machines |
| **UltiMaker Cura** | Free | Huge plugin ecosystem |
| **Bambu Studio** | Free | For Bambu Lab printers |
| **Lychee / Chitubox** | Free tiers | Resin printing support generation |

## Web & real-time

| Tool | Price | Notes |
|---|---|---|
| **three.js / React Three Fiber** | Free | Custom web 3D standard |
| **Babylon.js** | Free | Full web engine, WebGPU |
| **PlayCanvas** | Free tier | Browser-based editor + engine |
| **model-viewer** | Free | One-tag GLB/USDZ viewer with AR |
| **Spline** | Free tier | No-code interactive web 3D design |
| **Unity / Unreal / Godot** | Free tiers / free | Game engines; see ch. 08 |

## Which tool should I pick?

- **"I'm starting from zero with no budget"** → Blender + Poly Haven + Mixamo + PrusaSlicer. Everything else later.
- **"I want characters for games"** → Blender or ZBrush sculpt → retopo → Substance Painter → engine.
- **"I design functional parts to print"** → Fusion 360 (or FreeCAD) → 3MF → OrcaSlicer/PrusaSlicer.
- **"I do motion graphics"** → Cinema 4D (+Redshift) or Blender geometry nodes.
- **"I need FX / procedural worlds"** → Houdini.
- **"I want 3D on my website fast"** → Spline or model-viewer; custom → three.js/R3F.
- **"I sculpt on my iPad"** → Nomad Sculpt → Blender for cleanup.
- **"I capture real objects"** → Polycam / RealityCapture → MeshLab cleanup.

**Back to:** [README](../README.md)
