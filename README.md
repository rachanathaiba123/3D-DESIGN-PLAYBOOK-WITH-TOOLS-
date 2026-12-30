# 3D Design Playbook with Tools

A practical, end-to-end playbook for 3D design — from fundamentals and modeling to texturing, lighting, animation, optimization, 3D printing, and real-time/web 3D — with a curated catalog of the tools used at each stage and a library of recallable master prompts.

## Who this is for

- Beginners who want a structured path into 3D
- Game / real-time artists needing pipeline checklists
- Makers and designers moving into 3D printing or product visualization
- Web developers adding 3D to sites and apps

## Repository structure

```
.
├── README.md
├── CONTRIBUTING.md
├── playbooks/          # Step-by-step chapters, in pipeline order
│   ├── 01-fundamentals.md
│   ├── 02-modeling.md
│   ├── 03-uv-texturing-materials.md
│   ├── 04-lighting-rendering.md
│   ├── 05-rigging-animation.md
│   ├── 06-optimization-export.md
│   ├── 07-3d-printing.md
│   └── 08-web-realtime-3d.md
├── tools/              # Tool catalog and selection guide
│   └── tools-catalog.md
├── prompts/            # Recallable master prompts (MP-01 … MP-14)
│   └── master-prompts.md
├── templates/          # Reusable checklists
│   └── project-checklist.md
└── assets/             # Images, reference files, sample scenes
```

## The pipeline at a glance

| Stage | Chapter | Typical tools |
|---|---|---|
| Learn the basics | [01 Fundamentals](playbooks/01-fundamentals.md) | Blender, SketchUp |
| Build geometry | [02 Modeling](playbooks/02-modeling.md) | Blender, ZBrush, Houdini, Fusion 360 |
| Surface & color | [03 UV / Texturing / Materials](playbooks/03-uv-texturing-materials.md) | Substance 3D Painter, Blender |
| Light & render | [04 Lighting & Rendering](playbooks/04-lighting-rendering.md) | Cycles, EEVEE, KeyShot, V-Ray |
| Move it | [05 Rigging & Animation](playbooks/05-rigging-animation.md) | Blender, Maya, Mixamo |
| Ship it | [06 Optimization & Export](playbooks/06-optimization-export.md) | glTF, FBX, USD, Draco |
| Print it | [07 3D Printing](playbooks/07-3d-printing.md) | PrusaSlicer, Cura, Meshmixer |
| Put it on the web | [08 Web & Real-time 3D](playbooks/08-web-realtime-3d.md) | three.js, Babylon.js, Unity, Unreal |

## Master prompts (recall by ID)

[prompts/master-prompts.md](prompts/master-prompts.md) contains 14 fill-in-the-blank master prompts, one per pipeline need — concept briefs, text-to-3D, turnarounds, retopo/UV plans, PBR materials, lighting recipes, render critique, rig briefs, print audits, web-3D code, and troubleshooting.

Recall them by ID: `MP-01` concept brief · `MP-06` PBR material · `MP-09` render critique · `MP-11` print audit · `MP-14` troubleshooting — full index at the top of the file. Copy the block, replace the `{{variables}}`, paste into your AI tool.

## Quick start (zero-budget path)

1. Install **Blender** (free, open source) — it covers modeling, sculpting, UVs, materials, lighting, rendering, rigging, and animation.
2. Work through chapters 01 → 04 in order; do one small project per chapter (a mug, a stylized rock, a textured crate, a lit still life).
3. Use the [project checklist](templates/project-checklist.md) before exporting anything.
4. Pick a destination: 3D print (ch. 07), game engine or web (ch. 08), or rendered images (ch. 04).

## Tool selection

See the [Tools Catalog](tools/tools-catalog.md) for a categorized list with pricing, platforms, and a "which tool should I pick?" decision guide.

## Contributing

Contributions, corrections, and tool suggestions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).
