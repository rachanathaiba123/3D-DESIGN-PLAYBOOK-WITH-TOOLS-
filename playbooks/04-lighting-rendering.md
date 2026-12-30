# 04 — Lighting & Rendering

## Lighting fundamentals

- **Three-point lighting**: key (main, ~45° off-axis), fill (soft, opposite, lower intensity), rim/back (separates subject from background).
- **HDRI lighting**: one image lights the whole scene with realistic reflections. Rotate for the best key direction; add area lights for control.
- **Color temperature**: warm key + cool fill (or vice versa) reads as depth. Keep white balance intentional.
- **Soft vs hard**: big light source close = soft shadows; small/distant = hard. Area light size is your main dial.

## Render engines

| Engine | Type | Use when |
|---|---|---|
| Cycles (Blender) | Path tracer | Final quality stills/animation, free |
| EEVEE (Blender) | Real-time raster | Fast previews, stylized looks |
| V-Ray / Corona | Path tracer | Archviz industry standard |
| Arnold | Path tracer | Film/VFX pipelines (Maya) |
| Redshift / Octane | GPU biased/unbiased | Fast commercial lookdev |
| KeyShot | Product rendering | CAD → marketing images with minimal setup |
| Marmoset Toolbag | Real-time | Asset presentation, baking, portfolio turns |

## Quality checklist before hitting render

- [ ] Real-world scale (light falloff depends on it)
- [ ] Exposure/color management: Filmic/AgX in Blender, ACES in studio pipelines
- [ ] Samples high enough to kill noise, or denoiser enabled
- [ ] Light paths/clamping tuned to kill fireflies
- [ ] Contact shadows / AO present so objects sit in the scene
- [ ] Camera: focal length intentional (35–50 mm neutral, 85 mm portrait, 24 mm drama), DOF subtle

## Composition tips

- Render passes (AO, depth, cryptomatte) give you compositing control without re-rendering.
- A slight camera tilt and off-center subject beats dead-center symmetry for products.
- Ground the object: shadow catcher plane for clean product shots on transparent background.

**Next:** [05 — Rigging & Animation](05-rigging-animation.md)
