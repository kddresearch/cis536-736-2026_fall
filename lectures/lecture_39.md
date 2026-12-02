# CIS 536/736: Computer Graphics

| Phase | Module | Lecture | Date | Assigned Reading |
| :--- | :--- | :--- | :--- | :--- |
| **[Phase 5](../phases/phase_05/):** Visualization, VFX & Capstone Synthesis | **[Module 12](../modules/module_12/):** Cross-Pillar Integration, GenAI Audit & Final Polish | **Lecture 39:** Lab 7: Final Polish Lab — Procedural Terrain, Fractals & End-to-End Capstone Freeze | Fri 04 Dec 2026 | [Blender 4.2 Manual: *Geometry Nodes — Noise Textures & Terrain*](https://docs.blender.org/manual/en/4.2/modeling/geometry_nodes/texture/noise.html) |

---

## Slide 1: Lab 7 — Procedural Terrain, Fractals & Capstone Freeze
### CIS 536/736 - Lecture 39
* **Procedural Fractal Terrain (`Pillar 1 × Track 1`):** Multi-octave Perlin/Simplex, Voronoi, and multifractal ridge displacement in Blender 4.2 LTS Geometry Nodes (Stage 1).
* **Assigned Reading:** [Blender 4.2 Manual: *Geometry Nodes — Noise Textures & Terrain*](https://docs.blender.org/manual/en/4.2/modeling/geometry_nodes/texture/noise.html)
* **Attribute Capture & Triplanar PBR (Stage 2):** Passing elevation, slope normal, and curvature attributes into Unity 6 Shader Graph with Poly Haven 4K EXR/PNG textures.
* **Rule-Driven Instancing & Budgets (Stages 3–4):** Mask-weighted `Distribute Points on Faces` / `Instance on Points` under explicit polygon, draw-call, and overdraw budgets.
* **OpenUSD Composition & Look-Dev (Stage 4):** `.usda`/`.usdc` variant export (`Z-up -> Y-up`) with Unity 6 HDRP/URP Light Probes, GI, and Volumetric Fog.
* **Pre-Dead Week Freeze (Stage 5):** Locked camera trajectories, headless `ProfilerRecorder` CSVs, and final repository tag for Week 16 defenses.

**Speaker Notes:**
Welcome to Lab 7—our final hands-on lab and pre-Dead Week freeze session. We will build a clean, end-to-end `Pillar 1 × Track 1` procedural terrain pipeline from Blender 4.2 Geometry Nodes through OpenUSD into Unity 6 HDRP/URP, and apply the exact same Stage 5 camera-lock and telemetry freeze workflow to your own team's capstone repository before Dead Week begins.

---

## Slide 2: Multi-Octave Noise & Multifractal Ridge Synthesis
### Stage 1: Asset Creation in Blender 4.2 LTS Geometry Nodes
* **Layered Noise Stack:** Combine multi-octave **Perlin/Simplex** (`Noise Texture` with `Detail`, `Roughness`, and `Lacunarity`) for macro elevation, **Voronoi** cellular patterns for craggy cliff facets, and **multifractal ridge displacement** (`1 - |noise|`) for sharp alpine crests.
* **Displacement Control:** Apply vertical displacement cleanly along mesh normals on a subdivided grid before computing final smooth normals.
* **Deterministic Reproducibility:** Expose `Seed`, `Scale`, and `Subdivision Density` as top-level Group Inputs so every terrain variant can be regenerated deterministically.

**Speaker Notes:**
Procedural terrain works best when low-frequency, mid-frequency, and high-frequency detail are separated deliberately. Start with broad Simplex/Perlin octaves for valley and mountain silhouettes, blend inverted Voronoi or multifractal ridge functions (`1 - |noise|`) to sharpen ridges, and expose a single top-level `Seed` and mesh density parameter so you can test controlled LOD and geometry-complexity sweeps.

---

## Slide 3: Parameterized Geometry Nodes Architecture
### Clean Input Contracts for Automated Variants
* **Explicit Parameter Interface:** Expose `Terrain_Seed`, `Grid_Resolution`, `Ridge_Gain`, `Slope_Threshold`, and `Instance_Density` at the modifier root.
* **Baseline vs. Capstone Toggle:** Pair a static-mesh terrain baseline against the parameterized Geometry Nodes network at matched world-space bounds (`metersPerUnit = 1.0`).
* **Non-Destructive Iteration:** Keep noise evaluation, displacement, attribute capture, and instancing in clearly framed node groups so teammates and reviewers can inspect the graph directly.

**Speaker Notes:**
Organize your Geometry Nodes network into named frames corresponding to Pipeline Stages: Base Grid & Noise, Ridge Shaping, Attribute Capture, and Scatter Masks. Exposing clean root inputs makes it trivial to export multiple OpenUSD VariantSets—for instance, low-, medium-, and high-density terrain variants—for your Stage 5 scaling benchmark.

---

## Slide 4: Surface Attribute Capture in Geometry Nodes
### Exporting Geometric Signals for Downstream Shading
* **Three Core Surface Masks:** Capture **Elevation** (normalized world/local Z height), **Slope Normal** (`dot(Normal, Up)`), and **Curvature** (local convexity/concavity) via `Store Named Attribute` on the Point/Vertex domain.
* **Zero UV Stretching Requirement:** Storing masks directly on geometry vertices eliminates manual splat-map painting and adapts automatically whenever `Seed` or `Ridge_Gain` changes.
* **Export Verification:** Inspect the Spreadsheet editor in Blender 4.2 to confirm finite `[0, 1]` ranges and exact attribute names before writing to OpenUSD (`primvars`).

**Speaker Notes:**
Before leaving Blender, open the Geometry Nodes Spreadsheet and verify your stored named attributes (`elevation`, `slope_mask`, `curvature`). Clamping and normalizing them to `[0, 1]` inside Geometry Nodes prevents out-of-range shader artifacts later and ensures that when OpenUSD writes them as vertex `primvars`, Unity 6 Shader Graph can read them cleanly without guesswork.

---

## Slide 5: Triplanar & Height-Blended PBR Surfacing
### Stage 2: Unity 6 Shader Graph + Poly Haven 4K Assets
* **Triplanar Projection:** Project rock and cliff textures along X, Y, and Z world axes blended by surface normal weights to eliminate UV stretching on steep vertical ridges.
* **Attribute-Driven Height Blending:** Drive snow/grass/rock transitions from the imported elevation, slope, and curvature attributes, sharpened with Poly Haven 4K height maps so crevices fill naturally.
* **Linear PBR Channel Hygiene:** Pair Poly Haven 4K **EXR/PNG** albedo (sRGB), normal (Normal Map), roughness/smoothness, and AO maps in linear lighting space.

**Speaker Notes:**
Standard planar UV projection smears terribly along steep procedural cliffs. Switching to triplanar sampling in Unity 6 Shader Graph—driven by your Geometry Nodes slope and elevation attributes plus Poly Haven 4K PBR textures—gives crisp rock detail on vertical faces while blending smoothly into snow or soil on gentler slopes. Double-check that roughness, height, and normal maps stay linear.

---

## Slide 6: Rule-Driven Environmental Instancing
### Stages 3–4: Mask-Weighted Point Distribution
* **Ecological Placement Rules:** Use `Distribute Points on Faces` (Poisson Disk mode with minimum distance) weighted by **slope** (no trees on sheer cliffs) and **altitude** (timberline cutoff) masks to prevent unnatural overlaps.
* **GPU-Friendly Instancing:** Attach rocks, foliage, and props via `Instance on Points` with seeded random scale and Z-axis rotation jitter while keeping instance prototypes lightweight.
* **Deterministic Scatter:** Bind scatter seeds explicitly so repeated exports produce identical instance counts for apples-to-apples performance profiling.

**Speaker Notes:**
Poisson Disk distribution with a minimum spacing constraint keeps foliage and boulders from clipping through one another while respecting your terrain's slope and altitude masks. Because every instance points back to a small set of shared mesh prototypes, Unity can batch them via GPU instancing instead of exploding memory and draw calls.

---

## Slide 7: Explicit Polygon, Draw-Call & Overdraw Budgets
### Controlling Real-Time Cost Against a Static-Mesh Baseline
* **Explicit Performance Budgets:** Define hard ceilings for active triangle count, draw calls / set-pass calls, and alpha-clip foliage overdraw before finalizing scatter density.
* **LOD Chains & Culling:** Configure multi-tier LOD groups (LOD0–LOD2 + culled distance) and frustum/occlusion culling on instanced vegetation and rocks.
* **Baseline Parity Test:** Benchmark your procedural + instanced terrain directly against a **static-mesh loading baseline** covering the same world footprint, reporting frame-time delta, draw calls, and VRAM.

**Speaker Notes:**
Procedural scatter makes it dangerously easy to spawn 200,000 grass blades and crater frame rate through transparent overdraw. Set explicit triangle, draw-call, and overdraw budgets up front, enforce LOD transitions aggressively, and measure the exact cost-vs.-visual-fidelity trade-off against a static-mesh loading baseline.

---

## Slide 8: OpenUSD Scene Composition & Unity 6 Look-Dev
### Stage 4: `.usda`/`.usdc` Export & Atmospheric Integration
* **OpenUSD Export Verification:** Export parameterized terrain meshes, `primvars`, and density VariantSets as `.usda`/`.usdc` with verified **Z-up → Y-up** transforms and relative asset paths.
* **Unity 6 HDRP / URP Assembly:** Compose the USD stage in Unity 6 alongside Light Probes, baked/real-time Global Illumination (GI), and physically grounded Volumetric Fog for aerial perspective.
* **Look-Dev Consistency:** Lock directional sun angle, skybox/HDRI exposure, and post-processing tone-mapping profiles identically across baseline and capstone scenes.

**Speaker Notes:**
Once your `.usda`/`.usdc` terrain and variant sets import cleanly with verified Z-up to Y-up orientation, assemble the final Stage 4 look-dev pass in Unity 6. Light Probes, GI, and Volumetric Fog give procedural landscapes real atmospheric depth—just make sure your lighting rig and exposure settings stay locked identically between your baseline and capstone passes so visual comparisons remain fair.

---

## Slide 9: Controlled Camera Trajectories & `ProfilerRecorder`
### Stage 5: Headless Renders & Reproducible Telemetry Archive
* **Locked Camera Trajectories:** Animate a deterministic spline/keyframed camera path covering macro vistas, steep triplanar cliffs, and dense instanced zones so every test run evaluates identical frames.
* **Automated `ProfilerRecorder` Capture:** Run Unity headless / batch profiling scripts using `ProfilerRecorder` to export per-frame CSVs (`Main Thread`, `GPU Frame Time`, `Draw Calls`, `Triangles`, `VRAM`).
* **Side-by-Side Visual Verification:** Capture matched-frame baseline vs. capstone renders programmatically for your 6–8 page IEEE/ACM report figures and defense slides.

**Speaker Notes:**
Manual flythroughs introduce human camera-speed variance that corrupts frame-time distributions. Lock a deterministic camera path, run your `ProfilerRecorder` script across both the baseline and capstone variants to dump clean CSV telemetry, and save matched-frame side-by-side renders directly into your results directory.

---

## Slide 10: Pre-Dead Week Capstone Freeze & Defense Launch
### Final Verification Ahead of Week 16 Presentations
* **Repository Freeze Checklist:** Tag the frozen release in your unified GitHub repo (`@banazir` access verified), containing pinned manifests, clean OpenUSD/interchange exports, headless scripts, final CSVs, `GenAI` provenance log, and IEEE/ACM report draft.
* **Reproducibility Smoke Test:** Confirm a clean checkout reproduces your baseline vs. capstone metrics and renders without manual fixes.
* **Defense Schedule Reminder:** **Early Extra Credit:** Thu 03 Dec – Sun 06 Dec 2026 | **Standard Dead Week:** Mon 07 Dec – Fri 11 Dec 2026 | **Finals Week:** No defenses without prior written OSSA/special-circumstance approval.

**Speaker Notes:**
By the end of today's lab, aim to freeze your scene geometry, lock your benchmark CSVs, and tag a clean pre-Dead Week milestone in GitHub. Leave Dead Week for polishing your 6–8 page IEEE/ACM manuscript, rehearsing your team demo, and sharpening each member's answers to the three Standard Reflection Questions. Good luck with defenses next week!
