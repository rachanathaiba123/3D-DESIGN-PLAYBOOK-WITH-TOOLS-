# 05 — Rigging & Animation

## Rigging basics

- **Armature/bones**: a skeleton that deforms the mesh via vertex weights.
- **Skinning/weights**: each vertex follows one or more bones; smooth weight transitions at joints prevent candy-wrapper artifacts.
- **FK vs IK**: forward kinematics (rotate chain from shoulder down) for arcs and swings; inverse kinematics (place the hand/foot, chain solves) for contact with the world.
- **Constraints & drivers**: copy rotation, limit rotation, track-to — build controls, not raw bone manipulation.
- **Shape keys / blendshapes**: facial expressions and corrective deformations.

## Fast paths

- **Mixamo** (free): upload a humanoid mesh, get auto-rig + a library of motion-capture animations; export FBX.
- **Blender Rigify**: production-grade meta-rig for humanoids and quadrupeds.
- **Auto-Rig Pro** (paid Blender add-on): fast humanoid rigging with game-engine export presets.

## Animation principles (the classic 12, condensed)

1. Squash & stretch — weight and flexibility
2. Anticipation — wind-up before action
3. Staging — one clear idea per shot
4. Straight-ahead vs pose-to-pose — choose per shot
5. Follow-through & overlapping action — nothing stops all at once
6. Slow in / slow out — ease curves, avoid linear robot motion
7. Arcs — natural motion follows curves
8. Secondary action — supports the main action
9. Timing — frames = weight and mood
10. Exaggeration — push beyond reality for clarity
11. Solid drawing — respect form and volume (in 3D: avoid twinning, keep balance)
12. Appeal — readable silhouettes and design

## Practical checklist

- [ ] Rest pose is clean (T-pose/A-pose), transforms applied
- [ ] Weights tested at extreme joint angles before animating
- [ ] Frame rate agreed with target (24 film / 30 web / 60 game)
- [ ] Root motion decision made (in-place vs traveling) for game export
- [ ] Graph editor cleaned: no floating keys, intentional easing

**Next:** [06 — Optimization & Export](06-optimization-export.md)
