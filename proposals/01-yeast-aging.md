# Proposal 1 — Censoring-aware reconstruction of replicative aging in budding yeast

**Status:** Candidate draft, not approved or implemented. Reviewed against publicly accessible sources on 2026-11-26. Authors must validate and edit before submission.

- **Proposed slug:** `yeast-aging-reconstruction`
- **Domain / field:** Life Sciences / Biology
- **Subfield:** Quantitative cell biology, cellular aging
- **Proposed authors:** [actual names, affiliations, relevant experience and contributions to be supplied by the authors]

## Public proposal (adapt to the current official proposal form)

### Research problem and scientific relevance

Replicative aging experiments in budding yeast follow individual mother cells over time. The number of completed budding cycles, the onset of sustained cell-cycle slowdown (senescence entry), and the handling of cells lost from observation determine the estimated distribution of replicative lifespan. A classifier's frame-level predictions can be noisy, while trap loss, obstruction and the end of acquisition may make the true death time unobservable. Treating these observations as deaths can bias lifespan inference.

The proposed task asks an agent to reconstruct biologically plausible mother-cell division histories from noisy state observations and available microscopy evidence, identify sustained cell-cycle slowdown where observable, and estimate a cohort replicative survival curve while respecting right-censoring. The goal is not lineage-tree reconstruction or training an image classifier, but reliable aging measurements under incomplete longitudinal observation.

### Data, provenance and novelty

The starting research artifact is DetecDiv (Aspert, Hentsch and Charvin, eLife 2022). Its public time-series deposit includes predicted cell states and manually assigned pre-/post-slowdown labels for 250 trajectories. Its separate image deposit contains manually categorized microscopy frames. We propose a new evaluation instance, with observation windows and expert-reviewed event/end-point annotations, rather than copying a published classifier evaluation. Any redistribution will be contingent on verification of the applicable license. Existing public labels and models are disclosed; they will not be represented as genuinely private ground truth. The design and contamination mitigation will be discussed with the maintainers before full implementation.

### Inputs and deliverables

Inputs will comprise anonymized per-cell longitudinal observations, frame timing and observation-window metadata, a small calibration set, and microscopy evidence where needed to resolve ambiguous states. Outputs will comprise completed division events, per-cell observed replicative age and event/censoring status, onset estimates or explicitly unobservable onset status, and a cohort survival curve indexed by completed divisions. Final event definitions, censoring rules, time tolerance and output schemas will be documented after feasibility testing. No specific algorithm is required.

### Verification and feasibility

An offline verifier will use independently audited event/end-point annotations and independently computed cohort survival estimates. It will measure one-to-one event agreement, observed age error, censoring correctness, onset localization and survival curve agreement. It will check consistency across outputs and reject empty, duplicate or nonfinite results. The intended solution combines biologically constrained temporal inference, evidence-based handling of ambiguous intervals, and censoring-aware survival estimation. We will validate it against independent expert labels, a simple transition-counting baseline and a public-method baseline before selecting tolerances. The reference solution and difficulty have not yet been tested. A CPU-only environment is planned.

### Why this is scientifically difficult

Budding morphology is not itself a completed division; short state fluctuations should not create extra daughters. A prolonged cell cycle is not necessarily a terminal slowdown, and disappearance is not evidence of death. Censoring occurs on the replicative-age axis, not simply the elapsed-time axis. Distinguishing these cases and propagating them into a valid cohort estimate is the domain challenge. Agent failure modes are hypotheses until actual trials are analyzed.

### Relationship to existing tasks

The released `cell-lineage-reconstruction` task evaluates division localization and lineage/generation outcomes in microscopy. This proposal instead studies mother-cell replicative aging, slowdown and survival under incomplete follow-up. The accepted task is an evaluation-design precedent only; its data, instruction, implementation and answers will not be copied. A live duplicate check is still required.

### References

- Aspert et al., DetecDiv, https://doi.org/10.7554/eLife.79519
- Annotated time series: https://zenodo.org/records/6075691
- Annotated microscopy: https://zenodo.org/records/6078462
- DetecDiv code and published models: https://github.com/gcharvin/DetecDiv and https://zenodo.org/records/7018296
- TB-Science precedent: https://github.com/harbor-framework/terminal-bench-science/blob/main/tasks/life-sciences/biology/cell-lineage-reconstruction/instruction.md
- Release: https://github.com/harbor-framework/terminal-bench-science/blob/main/release-notes-v0.1.0.md

---
