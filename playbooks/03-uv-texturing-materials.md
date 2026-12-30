# 03 — UV, Texturing & Materials

## UV unwrapping

- **Seams**: place them where they're hidden (undersides, inner edges, material boundaries). Think "unwrap a cardboard box".
- **Texel density**: keep it consistent across assets (e.g., 512 px/m for props, 1024 px/m for hero assets).
- **Islands**: straighten where possible, avoid overlap unless intentionally mirroring, leave 4–8 px padding to prevent bleeding.
- Check with a **UV grid texture** — squares should stay square on the model.

## PBR material model (metallic/roughness)

| Map | What it controls | Notes |
|---|---|---|
| Base Color / Albedo | Diffuse color, no lighting info | Metals: color = reflectance; non-metals: 30–240 sRGB range |
| Metallic | Metal (1) vs dielectric (0) | Usually binary; avoid gray values |
| Roughness | Micro-surface scatter | 0 = mirror, 1 = matte; the most expressive map |
| Normal | Faked surface detail | Tangent-space, OpenGL (+Y) vs DirectX (−Y) — match your target |
| AO | Crevice shadowing | Multiply subtly; engines often compute their own |
| Height / Displacement | Actual or parallax relief | Use sparingly; expensive |
| Emissive | Self-illumination | Great for screens, neon, magic |

## Baking (high-poly → low-poly)

1. Low-poly with clean UVs + high-poly detail mesh, aligned in world space.
2. Bake **normal, AO, curvature, position, ID** maps (Blender, Substance 3D Painter, Marmoset Toolbag, xNormal).
3. Use a cage or adequate ray distance to avoid projection artifacts.
4. Inspect for seams and skewing; fix and rebake before texturing.

## Texturing workflow

1. Fill layers with base materials (metal, paint, rubber).
2. Use **masks driven by baked maps**: edge wear from curvature, dirt in cavities from AO.
3. Work big → medium → small: base variation, wear/damage, decals and story details.
4. Anchor points keep smart materials consistent when the mesh changes.
5. Export packed textures for engines (e.g., ORM = AO/Roughness/Metallic in R/G/B).

## Free texture/material resources

- ambientCG, Poly Haven — CC0 PBR textures and HDRIs
- Blender built-in procedural nodes — noise, voronoi, musgrave for infinite variation

**Next:** [04 — Lighting & Rendering](04-lighting-rendering.md)
