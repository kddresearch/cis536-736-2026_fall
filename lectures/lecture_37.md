# CIS 536/736: Computer Graphics

| Phase | Module | Lecture | Date | Assigned Reading |
| :--- | :--- | :--- | :--- | :--- |
| **[Phase 5](../phases/phase_05/):** Visualization, VFX & Capstone Synthesis | **[Module 12](../modules/module_12/):** Cross-Pillar Integration, GenAI Audit & Final Polish | **Lecture 37:** Cross-Pillar & Multi-DCC Integration Review (Houdini, Blender 4 & Unity 6 via OpenUSD) | Mon 30 Nov 2026 | [OpenUSD.org: *"Composition" Overview* (Synthesis Reading)](https://openusd.org/docs/USD-Glossary.html#USDGlossary-Composition) |

---

## Slide 1: Cross-Pillar & Multi-DCC Integration Review
### CIS 536/736 - Lecture 37
* **5×5×5 Taxonomy Synthesis:** Auditing every team's Methodological Pillar and Category Track across the 5-stage pipeline spine.
* **Assigned Reading:** [OpenUSD.org: *"Composition" Overview* (Synthesis Reading)](https://openusd.org/docs/USD-Glossary.html#USDGlossary-Composition)
* **OpenUSD Composition (LIVRPS):** Non-destructive scene assembly across Golden Path pipelines and cross-DCC coordinate systems.
* **Multi-DCC Unification:** Combining Houdini caches, Blender 4.2 Geometry Nodes/`UsdSkel`, and `gsplat`/COLMAP radiance fields in Unity 6 LTS.
* **Asset Tiers & Cloud Scaling:** Verifying Tier 1 vs. Tier 2 compliance and relative-path OpenUSD batch renders on AWS Deadline Cloud.
* **Unified Team Governance:** Auditing Phase 3–5 integration (max 3 members) and split-protocol Git branch isolation.

**Speaker Notes:**
Welcome to Module 12—our final instructional week before Dead Week defenses. Today is a full-stack integration audit. By now every team has built individual components in Houdini, Blender 4.2, or Unity 6; the difference between a fragile demo and a defensible capstone is whether those stages compose cleanly through OpenUSD without coordinate inversion, color-space corruption, or broken relative paths.

---

## Slide 2: 5×5×5 Taxonomy Synthesis Across Pillars & Stages
### Verifying Single-Pillar Focus Over the 5-Stage Spine
* **Five Methodological Pillars:** Procedural Generation; Illumination & Shading; Data-Driven Rigging & Animation; Generative Geometry & Reconstruction; Cloud Rendering & Infrastructure.
* **Five Category Tracks:** Terrain, VFX, Locomotion, InfoVis, and Materials.
* **The 5-Stage Spine:** `Stage 1: Asset -> Stage 2: Shading -> Stage 3: Kinetics -> Stage 4: Composition -> Stage 5: Render & Evaluation`.
* **Integration Check:** Each team claims one primary Pillar × Track intersection while keeping every upstream and downstream stage runnable end-to-end.

**Speaker Notes:**
Use the 5×5×5 grid as a sanity check before freezing code this week. Every capstone still traverses all five pipeline stages from Asset through Render & Evaluation, even though your methodological contribution is concentrated in a single pillar and track. If an unclaimed stage is broken or improvised at the last minute, it will contaminate your Stage 5 benchmarks.

---

## Slide 3: OpenUSD Composition Arcs (LIVRPS)
### Non-Destructive Layering & Precedence Order
* **LIVRPS Precedence (Strongest to Weakest):** **L**ocal opinions, **I**nherits, **V**ariantSets, **R**eferences, **P**ayloads, and **S**pecializes.
* **References & Payloads:** Assemble modular DCC exports (terrain, props, rigs, caches) into a master stage while deferring heavy geometry via Payloads for viewport responsiveness.
* **VariantSets & Local Opinions:** Switch cleanly between baseline and capstone configurations (e.g., static mesh vs. procedural terrain, low- vs. high-LOD) without duplicating scene files.

**Speaker Notes:**
OpenUSD's LIVRPS resolution order is what lets multi-person teams work simultaneously without overwriting each other's files. Put shared base assets behind References or Payloads, expose controlled A/B experiment switches as VariantSets, and reserve Local opinions in your root shot layer for final camera, lighting, and look-dev overrides.

---

## Slide 4: Golden Path Pipeline Assembly
### Procedural Asset Pipeline & Motion Matching Pipeline
* **Procedural Asset Pipeline:** Houdini or Blender 4.2 Geometry Nodes generates parameterized meshes and named attributes, exported via `.usda`/`.usdc` into Unity 6 shading and composition layers.
* **Motion Matching Pipeline:** Rigged characters (`UsdSkel`) and animation clips stream cleanly into Unity 6 locomotion controllers with measurable pose-mismatch telemetry.
* **Shared Stage Discipline:** Both Golden Paths enforce clear handoff schemas between Stage 1 (Asset), Stage 3 (Kinetics), and Stage 4 (Composition) so evaluation harnesses remain reproducible.

**Speaker Notes:**
Whether your team follows the Procedural Asset Golden Path or the Motion Matching Golden Path, avoid hand-editing imported prefabs inside Unity in ways that break on re-export. Keep authoritative geometry, rig hierarchies, and animation clips upstream in USD layers so re-importing an updated asset preserves your Unity materials, scripts, and benchmark cameras.

---

## Slide 5: Cross-DCC Coordinate Systems & Handedness
### Resolving Z-Up, Y-Up, and Left-Handed Transforms
* **Blender 4.2 & Default OpenUSD:** Right-handed, **Z-up** coordinate convention (`metersPerUnit = 1.0`).
* **Houdini:** Right-handed, **Y-up** coordinate convention (requiring explicit axis-basis alignment when exporting alongside Blender assets).
* **Unity 6 LTS Target:** Left-handed, **Y-up** space—improper conversions invert winding order, flip normals, or mirror skinned animations and vector fields.
* **Verification Gate:** Confirm `upAxis` and `metersPerUnit` metadata in every `.usda` header and validate orientation with an asymmetric test gizmo before Stage 4 assembly.

**Speaker Notes:**
Coordinate-system drift is one of the most common last-week bugs in multi-DCC pipelines. Blender and OpenUSD defaults are right-handed Z-up, Houdini is right-handed Y-up, and Unity 6 is left-handed Y-up. Never "fix" a rotated or mirrored asset with ad-hoc parent-object rotations inside Unity; verify `upAxis`, `metersPerUnit`, and basis conversions cleanly at export so normals, tangents, and `UsdSkel` joint transforms stay consistent.

---

## Slide 6: Multi-DCC VFX & Rigged Asset Unification
### Houdini Caches & Blender `UsdSkel` in Unity 6 LTS
* **Houdini VFX Exports:** Transfer simulation outputs via `.pcache` point caches, `.vf` 3D vector fields (for Unity VFX Graph 17), and linear floating-point `EXR` Vertex Animation Textures (VATs).
* **Blender 4.2 Procedural & Rigged Assets:** Export Geometry Nodes meshes with preserved named attributes and Mixamo/Control Rig skeletons using `UsdSkel` hierarchies.
* **Texture & Data Integrity:** Disable **sRGB (Color Texture)** and lossy compression on VAT `EXR`s, normal maps, and data masks so position/velocity floats are not quantized or gamma-warped.

**Speaker Notes:**
When bringing Houdini VATs, `.pcache` point clouds, or `.vf` vector fields into Unity 6, treat them as raw numerical data rather than color art. Turning on sRGB conversion or DXT/BC7 compression on an EXR VAT will visibly shatter vertex positions. Verify linear sampling, unclamped float formats, and bone-binding parity for every `UsdSkel` rig before recording final footage.

---

## Slide 7: Radiance-Field Unification (`gsplat` / COLMAP)
### Integrating Neural & Point-Based Reconstructions in Unity 6
* **Reconstruction Pipeline:** Align COLMAP camera poses and `gsplat` Gaussian splat outputs (`.ply`) cleanly against traditional mesh geometry in Unity 6 LTS.
* **Color-Space Parity:** Maintain consistent linear working space and tone-mapping across splat shaders and HDRP/URP PBR meshes to prevent washed-out or double-gamma artifacts.
* **Sorting & Occlusion Constraints:** Account for depth-sorting overhead, VRAM footprint, and alpha-blending interactions when composing splats alongside dynamic meshes or VFX.

**Speaker Notes:**
Teams on Pillar 4 combining `gsplat` or COLMAP reconstructions with standard Unity 6 assets need to pay special attention to linear color management and depth compositing. Check that your splat renderer matches the scene's tonemapper and exposure settings, and log both VRAM consumption and frame-time delta against your baseline scene.

---

## Slide 8: Asset Tier Verification (Tier 1 vs. Tier 2)
### Enforcing Quality & Hardware Gates Before Freeze
* **Tier 1 (Golden Path) Defaults:** All unclaimed pipeline stages must use verified Tier 1 assets so bottlenecks in non-focus stages do not invalidate your experiment.
* **Tier 2 Reconstruction Gates:** Teams using Tier 2 scanned or reconstructed assets must satisfy the **8 GB+ VRAM** hardware envelope and pass explicit **topology-repair gates** (manifold checks, decimation/LODs, clean UVs, and valid normals).
* **Audit Evidence:** Document exact asset tiers, source permalinks, and repair steps in your repository `README.md`.

**Speaker Notes:**
Do not burn three days hand-modeling an unclaimed stage when a verified Tier 1 Golden Path asset exists. Conversely, if your project depends on Tier 2 reconstructions, verify right now that your meshes are repaired, decimated to budget, and tested cleanly within the 8 GB+ VRAM envelope rather than only running on an oversized workstation GPU.

---

## Slide 9: Cloud Scaling & Batch Rendering (Stage 5)
### Relative-Path OpenUSD & AWS Deadline Cloud Parity
* **Strict Relative Pathing:** Scrub all absolute local paths (`C:\...`, `/Users/...`) from `.usda`/`.usdc` layers and texture references so stages resolve identically on remote workers.
* **AWS Deadline Cloud Execution:** Package OpenUSD stages and asset bundles for headless batch rendering on AWS Deadline Cloud.
* **Controlled Baseline Comparison:** Benchmark cloud batch throughput, queue overhead, and render cost directly against local Blender Cycles or Unity 6 headless baselines on identical camera frames.

**Speaker Notes:**
A scene that renders locally but fails on a remote farm almost always fails because of hardcoded absolute file paths or missing external textures. Run a local path-audit check on your `.usda` files before submitting to AWS Deadline Cloud, and record wall-clock time, per-frame render time, and farm overhead alongside your local Cycles or Unity baseline.

---

## Slide 10: Unified Team Governance & Next Steps
### Integration Sign-Off & Transition to Lecture 38
* **Unified Integration Standard:** Phase 3–5 teams (max 3 members) deliver one unified repository, one combined pipeline, and one coherent evaluation narrative.
* **Exit-Strategy / Split Protocol:** Any team invoking the split protocol must maintain strict **Git branch isolation** and **orthogonal CG stage ownership** with zero overlapping unmerged binaries.
* **Action Items for Wed 02 Dec (Lecture 38):** Bring your live `GenAI` provenance log, Phase 3 baseline CSVs, and unified GitHub repo link (`@banazir` access verified) for the Final-Prep Workshop.

**Speaker Notes:**
Before Wednesday's workshop, verify that all team members are committing cleanly into the single shared repository and that `@banazir` has access. If your team has invoked the split protocol, confirm branch isolation and clean stage boundaries today. On Wednesday in Lecture 38, we will audit GenAI provenance logs, quantitative benchmarks, repo hygiene, and your 6–8 page IEEE/ACM technical report structure.
