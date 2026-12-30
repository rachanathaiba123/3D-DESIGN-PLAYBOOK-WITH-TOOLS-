# 08 — Web & Real-time 3D

## Choosing a runtime

| Runtime | Best for | Notes |
|---|---|---|
| **three.js** | Custom web 3D, product configurators | Huge ecosystem; React Three Fiber for React apps |
| **Babylon.js** | Full-featured web engine | Built-in physics, GUI, inspector, WebGPU support |
| **PlayCanvas** | Collaborative web game/3D editor | Browser editor + engine |
| **Unity** | Mobile/PC games, AR/VR | C#, WebGL export possible but heavy |
| **Unreal Engine** | High-fidelity realtime, virtual production | Blueprints/C++, Nanite/Lumen |
| **Godot** | Lightweight open-source games | Free, small builds |
| **Spline / Vectary** | No-code web 3D design | Designer-friendly, embeddable |
| **model-viewer** | Drop-in product/AR viewer | One HTML tag, GLB + USDZ for AR |

## Minimal three.js pipeline

1. Model in Blender → export **GLB** (apply transforms, +Y up for glTF convention).
2. Compress: `gltf-transform optimize in.glb out.glb --compress draco --texture-compress ktx2`.
3. Load with `GLTFLoader` (+ `DRACOLoader` / `KTX2Loader`), add an HDRI environment (`RoomEnvironment` is a free neutral start).
4. `ACESFilmicToneMapping`, `outputColorSpace = SRGBColorSpace` — match Blender's look.
5. OrbitControls for inspection; damping on.
6. Budget: < 5 MB total for a landing-page scene; lazy-load anything heavier.

## AR quick looks

- **iOS**: USDZ via Reality Converter or Blender USD export → AR Quick Look (`<a rel="ar">`).
- **Android**: Scene Viewer with GLB.
- `<model-viewer>` handles both with `ar` attribute — easiest path.

## Performance checklist (web)

- [ ] Draw calls < 100 for mobile scenes; merge/instance aggressively
- [ ] Textures ≤ 2K, KTX2 compressed
- [ ] Draco/meshopt geometry compression on
- [ ] `powerPreference: "high-performance"`, cap pixel ratio at 2
- [ ] Pause rendering when tab hidden / canvas off-screen
- [ ] Test on a mid-range phone, not just your desktop

**Back to:** [README](../README.md)
