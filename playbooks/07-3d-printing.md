# 07 — 3D Printing

## Design rules (FDM, the common filament printers)

- **Manifold/watertight**: no holes, no zero-thickness walls, no self-intersections. Check in Blender (3D-Print Toolbox), Meshmixer, or the slicer's repair.
- **Wall thickness**: ≥ 2× nozzle diameter (≥ 0.8 mm for a 0.4 mm nozzle); 1.2–2 mm for sturdy parts.
- **Overhangs**: keep angles ≤ 45° from vertical or plan supports; chamfers print better than fillets on downward faces.
- **Tolerances**: 0.2–0.4 mm clearance for press fits, 0.4–0.6 mm for moving parts.
- **Orientation**: layer lines are the weak axis — orient so stress runs along layers, not across.
- **Hollow large parts** and add drain holes for resin printing.

## Pipeline

1. Model (CAD for functional parts, sculpt/mesh for figures).
2. Export **STL or 3MF** in millimeters (3MF preferred: units + metadata baked in).
3. Repair if needed: Meshmixer, Blender 3D-Print Toolbox, or PrusaSlicer's repair (Windows).
4. **Slice**: PrusaSlicer / Cura / OrcaSlicer / Bambu Studio.
   - Layer height 0.2 mm standard, 0.12 fine, 0.28 draft
   - Walls/perimeters 3, infill 15–25% gyroid for most parts
   - Supports: tree/organic where possible, paint-on for control
5. Preview every layer range for islands and thin regions.
6. Print a **small test** of critical tolerances before the full part.

## Resin (SLA/DLP) specifics

- Higher detail, brittle parts; hollow + drain holes; supports everywhere on overhangs.
- Wash (IPA) and UV-cure after printing; handle uncured resin with gloves.

## Troubleshooting quick table

| Symptom | Likely cause | Fix |
|---|---|---|
| First layer not sticking | Bed level/Z-offset, dirty bed | Re-level, clean with IPA, brim |
| Stringing | Retraction/temp | Lower temp 5°, increase retraction |
| Layer shifts | Belts/speed | Tighten belts, slow down |
| Warping corners | Cooling/shrinkage (ABS/ASA) | Enclosure, brim, glue stick |
| Weak part snaps at layers | Orientation | Reorient stress along layers, more walls |

**Back to:** [README](../README.md)
