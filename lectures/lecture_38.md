# CIS 536/736: Computer Graphics

| Phase | Module | Lecture | Date | Assigned Reading |
| :--- | :--- | :--- | :--- | :--- |
| **[Phase 5](../phases/phase_05/):** Visualization, VFX & Capstone Synthesis | **[Module 12](../modules/module_12/):** Cross-Pillar Integration, GenAI Audit & Final Polish | **Lecture 38:** GenAI Provenance Audit, Empirical Benchmarking & Term Project Final-Prep Workshop | Wed 02 Dec 2026 | [Course GenAI Policy (Syllabus)](../syllabus/) & `generative_ai_kit_v2.md` |

---

## Slide 1: GenAI Provenance Audit & Final-Prep Workshop
### CIS 536/736 - Lecture 38
* **Synthesizer-Only GenAI Audit:** Verifying compliance with `generative_ai_kit_v2.md` and the Course Syllabus GenAI Policy.
* **Assigned Reading:** [Course GenAI Policy (Syllabus)](../syllabus/) & `generative_ai_kit_v2.md`
* **Phase 3 Empirical Benchmarking:** Enforcing controlled baseline parity, 95% confidence intervals, and Healy Ch. 5–6 visualization rigor.
* **Phase 5 Repo & Interchange Hygiene:** Auditing unified GitHub archives, pinned manifests, headless scripts, and binary-bloat prevention.
* **IEEE / ACM Technical Report Workshop:** Structuring the 6–8 page double-column manuscript against the 300-point Substance Rubric.
* **Phase 4 Oral Defense Readiness:** Confirming presentation windows (Early Extra Credit vs. Dead Week) and individual reflection prep.

**Speaker Notes:**
Today is a working audit and final-prep workshop. We are checking the four gates that determine whether your final capstone submission passes full academic scrutiny: your GenAI provenance log, your Phase 3 quantitative benchmarks, your Phase 5 GitHub repository and IEEE/ACM report, and your Phase 4 oral defense schedule.

---

## Slide 2: Synthesizer-Only GenAI Policy
### Permitted Non-Generative Inputs vs. Prohibited Shortcuts
* **Core Policy (`generative_ai_kit_v2.md`):** LLMs may act **strictly as synthesizers** operating over student-authored, non-generative inputs—never as ungrounded prompt-only generators.
* **Valid Student-Authored Inputs:** Written specifications, Shader Graph / Geometry Nodes / VFX Graph 17 node networks, verified asset permalinks, compiler/runtime error logs, and raw profiler CSVs.
* **Disallowed Usage:** Prompting an LLM to fabricate scene architecture, unverified citations, synthetic benchmark numbers, or code you cannot explain or trace to your own specs.

**Speaker Notes:**
The bright line in our syllabus and `generative_ai_kit_v2.md` is simple: generative AI can help you synthesize, refactor, format, or debug artifacts that *you* authored and measured. It cannot invent your experimental design, fabricate performance tables, or replace your own understanding of your shaders, node graphs, and pipeline invariants.

---

## Slide 3: Auditing the `GenAI` Provenance Log
### What Passes Inspection vs. What Triggers Revision
* **Required Provenance Trace:** Every AI-assisted artifact links the exact non-generative input (spec, node graph screenshot/export, error trace, or profiler CSV), the synthesis step performed, and the human verification check.
* **Red Flags Caught in Audit:** Missing input attachments, raw copy-pasted chat outputs with unverified claims, or code/prose that contradicts the committed Unity 6 / Blender 4.2 / Houdini files.
* **Workshop Check:** Open your team's provenance log right now and confirm every major code script, shader helper, and report figure traces cleanly to ground-truth lab inputs.

**Speaker Notes:**
Treat your GenAI provenance log like an engineering lab notebook. If a reviewer or instructor asks where a script, table, or paragraph came from, you should be able to point directly from the committed artifact back to the raw profiler CSV, node graph, or written specification you fed in—and explain in your own words how you verified the output.

---

## Slide 4: Phase 3 Quantitative Profiling & Baseline Parity
### Controlled Comparisons & Statistical Rigor
* **Controlled Baseline Requirement:** Every capstone method must be benchmarked against a well-defined, non-trivial baseline under identical camera paths, resolution, and hardware settings.
* **Required Metrics (By Pillar/Track):** Mean and median frame time with **95% confidence intervals**, draw calls, GPU VRAM, shader compilation overhead, pose-mismatch error, or AWS Deadline Cloud vs. local Cycles speedup.
* **Zero Unquantified Claims:** Statements like *"runs smoothly,"* *"looks more realistic,"* or *"scales much faster"* without paired numbers and variance bounds fail the Phase 3 benchmark gate.

**Speaker Notes:**
Qualitative impressions are not empirical results. Report both mean and median frame times alongside 95% confidence intervals across repeated runs or frame windows so spikes from GC pauses or shader compilation are visible rather than hidden. Make sure your baseline and capstone share identical camera trajectories, render resolutions, and lighting rigs.

---

## Slide 5: Visualization Standards (Healy Ch. 5–6)
### Clear, Honest Technical Charts for Your Report & Defense
* **Data-Ink Discipline:** Pair every claim with clean distributions, error bars / confidence bands, or small multiples rather than cluttered 3D bars or dual-axis gimmicks.
* **Consistent Scales & Annotations:** Keep axis ranges consistent across baseline vs. capstone comparisons, label exact units (`ms`, `MB`, `draw calls`, `speedup ×`), and highlight key trade-off knees directly on the plot.
* **Side-by-Side Visual Comparisons:** Match exposure, camera pose, and crop coordinates on all visual ablation panels so viewers compare algorithmic output rather than camera drift.

**Speaker Notes:**
Apply Healy Chapters 5 and 6 directly to every plot in your paper and slide deck. Show uncertainty explicitly, keep scales honest across panels, and ensure every figure caption states the exact hardware, software version, and sample count (`n` frames or `n` runs) behind the plotted numbers.

---

## Slide 6: Phase 5 Unified Repository & Manifest Hygiene
### Single Shared GitHub Archive Accessible to `@banazir`
* **Access & Ownership:** One unified team GitHub repository with confirmed read access for `@banazir` and clean commit history attributing individual team contributions.
* **Required Root Artifacts:** Complete `README.md` (setup, architecture diagram, asset tiers, reproduction steps) plus pinned environment manifests for **Unity 6**, **Blender 4.2 LTS**, and **Houdini** (exact build numbers and package lockfiles).
* **Reproducible Automation:** Include headless render and profiling scripts so benchmark CSVs and comparison frames can be regenerated without manual GUI clicking.

**Speaker Notes:**
Test your repository today by cloning it into a fresh directory. Can another teammate—or the instructor—read your `README.md`, inspect the pinned Unity 6 / Blender 4.2 / Houdini versions, and run your headless render or profiling script without hunting for undocumented local dependencies?

---

## Slide 7: Interchange Format Hygiene & Binary Discipline
### Clean Exports Without Monolithic Bloat
* **Approved Interchange Formats:** Commit structured, inspectable interchange artifacts (`OpenUSD` `.usda`/`.usdc`, `GLB`, `FBX`, `PLY`, `.pcache`, `.vf`, and linear `EXR` / `PNG` textures where scoped).
* **No Monolithic Binary Bloat:** Exclude bloated uncleaned `.blend` working dumps, Unity `Library/` / `Temp/` caches, and untracked multi-gigabyte raw captures via a strict `.gitignore` (using Git LFS or documented external archive links only when justified).
* **Audit Check:** Verify repo size, `.gitignore` rules, and broken symlinks before Friday's freeze.

**Speaker Notes:**
Nothing derails a final commit faster than trying to push a 2 GB working `.blend` file or Unity's `Library/` folder five minutes before a deadline. Keep your repository clean with proper `.gitignore` rules, lightweight interchange formats (`OpenUSD`, `GLB`, `FBX`, `PLY`, `.pcache`, `.vf`), and clear instructions for fetching any large Tier 1/Tier 2 external textures.

---

## Slide 8: Phase 5 IEEE / ACM Technical Report Workshop
### 6–8 Pages Double-Column Against the 300-Point Substance Rubric
* **Format & Length:** Unified double-column **IEEE** or **ACM** conference proceedings manuscript, **6–8 pages excluding references**.
* **Mandatory Section Spine:** *Abstract*, *Introduction*, *Background / Related Work*, *System Architecture & Pipeline*, *Experiments & Results*, and *Conclusion*.
* **300-Point Substance Rubric Alignment:** Emphasize explicit problem formulation, architectural diagrams grounded in actual code/OpenUSD graphs, controlled baseline tables/plots, failure modes, and honest limitations.

**Speaker Notes:**
Use the 6–8 page double-column budget strategically—do not pad pages with oversized generic screenshots or boilerplate definitions. Spend your space on a crisp system architecture diagram matching your actual pipeline stages, clear equations or node/shader mechanics for your pillar, and rigorously analyzed baseline-vs.-capstone benchmarks tied directly to the 300-point Substance Rubric.

---

## Slide 9: Phase 4 Oral Defense & Individual Reflections
### Presentation Windows & Mandatory Reflection Readiness
* **Early Extra Credit Window:** **Thu 03 Dec – Sun 06 Dec 2026** (for teams ready to lock and present early).
* **Standard Presentation Window:** **Dead Week, Mon 07 Dec – Fri 11 Dec 2026**.
* **Finals Week Hard Boundary:** **No presentations during Finals Week** without written **OSSA** or special-circumstance approval granted *prior to the end of Week 16*.
* **Individual Reflection Readiness:** Every team member must independently prepare answers to the **three Standard Reflection Questions**—live defense grades verify individual mastery, not just team slides.

**Speaker Notes:**
Double-check your defense slot today. Early Extra Credit runs Thursday December 3 through Sunday December 6; Standard defenses run throughout Dead Week, Monday December 7 through Friday December 11. Remember the hard cutoff: there are no Finals Week defenses unless written OSSA or special-circumstance approval is secured before Week 16 ends. Every teammate should practice answering the three Standard Reflection Questions in their own words.

---

## Slide 10: Final-Prep Workshop Checklist & Transition
### Closing Gaps Before Friday's Lab 7 Freeze
* **Today's Sign-Off Items:** (1) `GenAI` provenance log audited, (2) baseline vs. capstone metrics + 95% CIs verified, (3) `@banazir` repo access & `.gitignore` confirmed, (4) IEEE/ACM draft outline locked, and (5) defense slot booked.
* **Individual Responsibility:** Each member confirms their committed Git artifacts and prepares personal defense talking points.
* **Next Up (Fri 04 Dec — Lecture 39):** **Lab 7: Final Polish Lab**—building procedural fractal terrain (`Pillar 1 × Track 1`) end-to-end and executing your pre-Dead Week scene and repository freeze.

**Speaker Notes:**
Use the remainder of today's workshop time to close every open hygiene or benchmarking gap on this checklist while we can troubleshoot live. On Friday in Lecture 39, we will run Lab 7—walking through a complete procedural terrain and OpenUSD look-dev workflow and locking your final pre-Dead Week camera trajectories, `ProfilerRecorder` CSVs, and frozen GitHub tag.
