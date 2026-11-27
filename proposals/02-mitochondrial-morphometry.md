# Proposal 2 — Recovering reliable mitochondrial morphometry from imperfect 3D segmentations

**Status:** Candidate draft, not approved or implemented. Reviewed against publicly accessible sources on 2026-11-26. Authors must validate and edit before submission.

- **Proposed slug:** `mitochondrial-morphometry-recovery`
- **Domain / field:** Life Sciences / Biology
- **Subfield:** Quantitative cell biology, organelle morphology
- **Proposed authors:** [actual names, affiliations, relevant experience and contributions to be supplied by the authors]

## Public proposal (adapt to the current official proposal form)

### Research problem and scientific relevance

Volume electron microscopy allows researchers to quantify mitochondrial abundance, size and shape in three-dimensional tissue regions. Automated instance segmentations can falsely split a continuous organelle, merge neighboring organelles or miss thin regions. Voxel anisotropy and truncation at the boundary of a sampled volume can further bias the derived measurements. These errors can distort the apparent distribution of organelle size and fragmentation even when foreground overlap is good.

We propose a task in which an agent audits and repairs an imperfect mitochondrial instance segmentation using the original EM image, calibration examples and physical imaging metadata, then produces physically calibrated, boundary-aware mitochondrial morphometry. The scientific objective is the recovery of reliable organelle measurements and distributions, not simply maximizing overlap or training a new segmentation network. We will not ask the agent to infer dynamic fission/fusion mechanisms or disease states from static images.

### Data, provenance and novelty

The candidate source is the published MitoEM 2.0 research dataset, an extension of a public segmentation benchmark. The final paper identifies a CC BY 4.0 data release and provides baseline code. We propose a distinct analysis instance centered on segmentation error auditing and downstream morphometry in selected annotated volumes, with new expert-reviewed evaluation regions if feasible. The original benchmark, public annotations, prior use and models will be disclosed. The exact subset, rights and contamination mitigation will be agreed before full implementation; public labels are not inherently private merely because they are excluded from the runtime.

### Inputs and deliverables

Inputs will include aligned 3D EM intensities, imperfect instance masks, the valid analysis region, physical voxel geometry, and a small annotated calibration subset. The agent will deliver corrected instance masks and per-organelle measurements, plus region-level summaries distinguishing complete objects from those intersecting the valid-region boundary. Measurements will include count, physical volume, surface-to-volume ratio and size distributions; additional shape measurements will be included only when their definitions and repeatability are established. No method or model is mandated.

### Verification and feasibility

The verifier will compare corrected masks against independent expert-reviewed annotations using label-permutation-invariant instance matching and foreground overlap, and assess region-specific biological measurements using an independently specified physical-geometry calculation. It will check object completeness and agreement between the delivered masks and reported measurements. Small CPU-manageable volumes, naive segmentation cleanup and image-guided repair will be compared to determine whether a valid solution is attainable. Tolerances will be calibrated from reference performance and annotation variability, rather than declared without experimental evidence.

### Why this is scientifically difficult

High foreground overlap alone cannot distinguish biologically misleading splits and merges. Thin connections, close organelle apposition and anisotropic voxel spacing require evidence-based decisions. Cropped objects must not be interpreted as complete organelles, and physical quantities must remain comparable across acquisition geometries. The challenge is to recover scientifically interpretable measurements despite these uncertainties. Actual agent difficulty remains to be measured.

### Relationship to existing tasks

The released `cilia-segmentation` task uses microscopy to quantify primary cilia, and is a precedent for outcome-based measurement evaluation. This proposal addresses a different organelle, but more importantly a different research objective: correction of 3D instance topology and physically calibrated, boundary-aware mitochondrial population statistics. We will not copy the cilia task or port the original MitoEM benchmark objective. We will ask maintainers explicitly whether the novel task is sufficiently distinct, given MitoEM's prior benchmark use.

### References

- Final MitoEM 2.0 paper: https://www.nature.com/articles/s41597-026-07731-0
- Final release identified by the paper: https://doi.org/10.5281/zenodo.20417683
- Baseline code: https://github.com/pliu-ai/MitoEM2.0
- Older preprint: https://doi.org/10.1101/2025.11.12.687478 (older data release must not be silently substituted)
- TB-Science precedent: https://github.com/harbor-framework/terminal-bench-science/discussions/270
- Release: https://github.com/harbor-framework/terminal-bench-science/blob/main/release-notes-v0.1.0.md

---
