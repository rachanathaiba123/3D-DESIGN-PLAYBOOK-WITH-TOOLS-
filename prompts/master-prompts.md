# Master Prompts

Reusable, ID-tagged prompts for every stage of the 3D pipeline. Fill in the `{{variables}}`, paste into your AI tool of choice (chat assistant, image generator, or text-to-3D tool), and reuse.

## How to recall

1. Find the ID below (or say "give me MP-06" to your assistant with this repo as context).
2. Copy the prompt block, replace every `{{variable}}`.
3. Delete optional lines that don't apply — shorter is usually better.

## Recall index

| ID | Name | Use when | Target tool |
|---|---|---|---|
| MP-01 | Concept & Reference Brief | Starting any new asset | Chat assistant |
| MP-02 | Text-to-3D Generation | Generating a base mesh from words | Meshy, Tripo, Luma Genie |
| MP-03 | Turnaround Sheet | Need orthographic reference before modeling | Image generator |
| MP-04 | Modeling Plan | Planning topology/approach before touching software | Chat assistant |
| MP-05 | Retopo & UV Plan | High-poly done, need a game/web-ready mesh | Chat assistant |
| MP-06 | PBR Material Authoring | Building a material from scratch | Chat assistant / Substance |
| MP-07 | Seamless Texture Tile | Generating tileable texture maps | Image generator |
| MP-08 | Lighting Setup | Lighting a scene or product shot | Chat assistant |
| MP-09 | Render Critique | Image looks "off" and you can't say why | Vision-capable assistant |
| MP-10 | Rig & Animation Brief | Preparing to rig or animate | Chat assistant |
| MP-11 | Print-Readiness Audit | Before slicing a model | Chat assistant |
| MP-12 | Web 3D Scene Code | Building a three.js/R3F viewer | Code assistant |
| MP-13 | Art-Direction Critique | Portfolio or shot review | Vision-capable assistant |
| MP-14 | Troubleshooting Dump | Something is broken and you're stuck | Chat assistant |

---

## MP-01 — Concept & Reference Brief

```
You are an art director for 3D production. I'm designing {{asset}} for {{purpose: game / film still / 3D print / web configurator}}.
Style: {{style, e.g. stylized hand-painted, photoreal, low-poly PS1, hard-surface sci-fi}}.
Constraints: {{poly budget, texture budget, print size, file size}}.
Give me:
1. A one-paragraph design brief (silhouette, proportions, key shapes).
2. A reference search list: 8–12 specific search terms and real-world objects to study.
3. Material breakdown: which surfaces are which materials, with wear logic (where dirt, edge wear, scratches accumulate and why).
4. Three design variations (safe / expected / bold) in one line each.
Ask me up to 3 clarifying questions first if anything is ambiguous.
```

## MP-02 — Text-to-3D Generation

```
{{object}, {{style}}, single isolated object, centered, neutral pose,
symmetrical where natural, clean silhouette, game-ready topology,
no base, no pedestal, no background elements, PBR materials,
{{material notes, e.g. worn leather straps, brushed steel blade}}.
```

Usage notes: keep under ~60 words for most text-to-3D tools; generate 2–4 variants; treat output as a **blockout** — retopologize before production (see ch. 02/06).

## MP-03 — Turnaround Sheet

```
Orthographic character/prop turnaround sheet of {{subject}}, {{style}},
front view, side view, back view, 3/4 view, aligned on one horizon line,
flat neutral lighting, plain light-gray background, no perspective distortion,
full object visible, consistent scale across views, concept-art reference sheet.
```

Usage notes: feed the result into Blender as reference planes (ch. 02). If views drift, generate one view at a time with the same seed/description.

## MP-04 — Modeling Plan

```
You are a senior 3D modeler. Asset: {{asset}}. Target: {{engine / renderer / printer}}.
Budget: {{tris or "unlimited"}}. Deadline skill level: {{beginner / intermediate / pro}}.
Reference description: {{describe or attach image}}.
Produce a step-by-step modeling plan:
1. Approach choice (box model / sculpt+retopo / procedural / CAD) with one-line justification.
2. Blockout order: which primitives in which order, with rough proportions.
3. Topology strategy: where loops go, where poles are acceptable, what to bevel vs bake.
4. Modifier/feature stack in order, and what stays non-destructive.
5. The 3 most likely mistakes on this specific asset and how to avoid them.
```

## MP-05 — Retopo & UV Plan

```
You are a pipeline TD. I have a {{high-poly sculpt / dense scan / CAD mesh}} of {{asset}},
~{{source polycount}} tris. Target: {{budget}} tris for {{game / web / animation}}.
Deformation: {{static / joints at X / facial}}.
Give me:
1. Retopology plan: loop flow around each deforming area, where to spend tris, where to cut.
2. UV seam placement list (hidden locations), island grouping by material.
3. Texel density target and texture size recommendation.
4. Bake plan: which maps (normal/AO/curvature/ID), cage settings, likely artifacts on this shape and their fixes.
5. Export settings checklist for {{target}}.
```

## MP-06 — PBR Material Authoring

```
You are a material artist. Create a layer-by-layer plan for {{material, e.g. painted industrial metal with rust}},
used on {{asset}} in {{engine/renderer}} ({{metal/rough or spec/gloss}} workflow).
For each layer give: purpose, base color (hex), metallic, roughness range,
mask source (curvature / AO / noise / hand-painted), and blend mode.
Order layers bottom-up. Include:
- Real-world reference logic: how this material actually ages and where.
- Value sanity check against PBR ranges (albedo 30–240 sRGB for dielectrics, binary metallic).
- 2–3 storytelling details that make it feel used, not procedural.
```

## MP-07 — Seamless Texture Tile

```
Seamless tileable texture of {{material}}, top-down orthographic view,
flat even lighting, no shadows, no highlights, no perspective,
{{scale hint, e.g. 1m x 1m area}}, photorealistic, 4K,
{{variant: albedo only / roughness map grayscale / normal map}}.
```

Usage notes: verify tiling by offsetting 50% in an image editor; generate albedo first, then derive roughness/normal in Material Maker or Substance (ch. 03).

## MP-08 — Lighting Setup

```
You are a lighting artist. Scene: {{subject and mood, e.g. hero sword on stone, dramatic and cold}}.
Renderer: {{Cycles / EEVEE / KeyShot / engine}}. Output: {{still / turntable / game scene}}.
Give me a concrete lighting recipe:
1. Key: type, size, distance, angle, intensity, color temp.
2. Fill and rim: same parameters, relative to key.
3. HDRI recommendation (type of environment, rotation logic) or pure-black studio alternative.
4. Camera: focal length, height, DOF suggestion.
5. Color management settings and exposure starting point.
6. Two alternate moods achievable by changing only 2 lights.
Use real units where the renderer supports them.
```

## MP-09 — Render Critique

```
You are a senior lookdev artist. Critique this render of {{subject}} (image attached).
Intended mood/style: {{intent}}. Renderer: {{engine}}.
Evaluate in this order, citing specific image regions:
1. Scale and proportion believability.
2. Material response: which surfaces read wrong (roughness? metallic? normal artifacts?) and the likely parameter fix.
3. Lighting: shadow softness consistency, contact grounding, fireflies/noise.
4. Composition and camera: focal length feel, framing, depth cues.
5. Color management: washed blacks, clipped highlights, saturation issues.
End with the 3 highest-impact fixes, ordered, each with the exact setting to change.
Be blunt; no praise sandwich.
```

## MP-10 — Rig & Animation Brief

```
You are a rigger/animator. Character/asset: {{description}}. Target: {{game engine / film / web}}.
Actions needed: {{list, e.g. idle, walk, attack, interact}}. Frame rate: {{24/30/60}}.
Give me:
1. Rig spec: bone hierarchy essentials, IK/FK where, constraints, control layout.
2. Weighting warnings for this anatomy/shape (shoulders, hips, twist joints).
3. Root motion decision per action (in-place vs traveling) with reasons.
4. Animation plan per action: key poses, timing (frame counts), anticipation/overshoot notes.
5. Export settings for {{target}} (bake anim, frame range, axis conversion).
```

## MP-11 — Print-Readiness Audit

```
You are a 3D printing engineer. Part: {{description, functional or decorative}}.
Process: {{FDM / resin}}. Material: {{PLA / PETG / ABS / standard resin}}.
Nozzle/layer: {{0.4mm / 0.2mm}}. Dimensions: {{X×Y×Z mm}}. Loads: {{describe stress}}.
Audit my design (description or image attached) for:
1. Manifold/watertight risks and where to check.
2. Wall thickness vs nozzle, minimum feature size.
3. Overhangs >45°: list them, propose chamfers/reorientation/support strategy.
4. Orientation recommendation: strength axis vs surface quality vs support volume trade-off.
5. Tolerance changes for fits: {{press fit / sliding / threaded}}.
6. Slicer settings: walls, infill %/pattern, supports, brim/raft decision.
Flag anything that will definitely fail before I waste filament.
```

## MP-12 — Web 3D Scene Code

```
You are a senior web-3D engineer. Build {{viewer / configurator / landing scene}} with
{{three.js vanilla / React Three Fiber / Babylon.js}}.
Asset: {{GLB path}}, {{compressed with Draco/KTX2?}}. Features: {{orbit, hotspots, variant switching, AR}}.
Requirements:
- ACESFilmic tone mapping, sRGB output, environment lighting (RoomEnvironment or {{HDRI}}).
- OrbitControls with damping, sensible min/max distance and polar limits.
- Loading state + progress, graceful WebGL-unsupported fallback.
- Performance: pixel ratio capped at 2, pause when off-screen/hidden, dispose on unmount.
- Mobile-tested assumptions: <{{draw call budget}} draw calls, <{{MB}} total.
Return complete runnable code, file structure, and the exact gltf-transform command to compress my asset.
```

## MP-13 — Art-Direction Critique

```
You are an art director reviewing {{portfolio piece / shot / asset}} for {{goal: job application / client / store}}.
Style target: {{style}}. Audience: {{who}}.
Review (image attached):
1. Silhouette read at thumbnail size — does it survive 128px?
2. Design language consistency: shape hierarchy, detail density distribution, resting areas.
3. Color and value structure: focal point control, contrast budget.
4. Story: what does this object say about its world/user? What's missing?
5. Presentation: framing, background, turntable vs beauty shot choice.
Score each 1–5 with one-line justification, then give the single change with the highest ROI.
```

## MP-14 — Troubleshooting Dump

```
You are a 3D pipeline debugger. Software: {{tool + version}}. OS: {{OS}}.
Symptom: {{what you see, exact error text if any}}.
When it happens: {{exact steps to reproduce}}.
Recent changes: {{what changed before it broke}}.
Mesh/scene facts: {{polycount, modifiers, scale, file format, import source}}.
Do this:
1. List the 3 most likely causes ranked by probability for THIS combination.
2. For each: a 30-second test that confirms or eliminates it.
3. The fix for the confirmed cause, with exact menu paths/settings.
4. If all fail: what diagnostic info to collect next (logs, screenshots, file stats).
Don't suggest reinstalling until everything else is eliminated.
```

---

## Adding your own

Follow the pattern: **ID + name + one fenced prompt block with `{{variables}}` + usage notes**. Register it in the recall index. See [CONTRIBUTING](../CONTRIBUTING.md).

**Back to:** [README](../README.md)
