---
name: eurekabutwwkd
description: >
  Use when asked for eurekabutwwkd, /skill:eurekabutwwkd, or a data-first approach to planning, building, or debugging an ML experiment, data pipeline, or reproducible engineering workflow. Inspect real artifacts before planning, prove one case, then generalize.
metadata:
  version: 1.0.0
  repository: https://github.com/VeigaPunk/eurekabutwwkd
  keywords: eurekabutwwkd, eureka, data-first, ml, planning, debugging
---
# eurekabutwwkd

## Core Principles (non-negotiable)

1. **Become one with the data first.** Before writing any plan step, inspect the actual inputs, outputs, and intermediate artifacts. Not the spec's description of them — the thing itself. Count. Eyeball. Find outliers. Most plan failures trace to skipping this step. No step of the plan lands before this one has been done.
2. **Build a skeleton you trust before adding capability.** The first milestone is an end-to-end pipeline whose every component is predictable to the last digit. Fix seeds. Disable augmentation. Pick the simplest model that could possibly work. The purpose is not to produce a good result — it is to establish infrastructure whose later failures can be localized.
3. **Overfit one case before generalizing.** Prove the pipeline can solve exactly one minimal instance. If it cannot, no amount of breadth will save it. Overfitting a single case is a capacity smoke test, not a training goal.
4. **Regularize in order of least disruption.** Add complexity one thing at a time. Each new layer can obscure bugs from the prior layer — which is why the order matters. Every regularizer is introduced after the previous one is trusted, never in a batch.
5. **Tune only after correctness is proven.** Hyperparameter search is a stage 5 activity, not a stage 1 activity. Random search beats grid search; one or two axes dominate and the rest are noise. Keep the tuning budget small and measure everything.
6. **Code is ephemeral; knowledge is permanent.** Protect the spec, the prompt, the data, the knowledge artifact. The code around those is disposable. Don't over-engineer the glue — vibe-code it, verify the center structurally.
7. **Follow established patterns.** Novel architecture is where almost all debugging time goes, and almost all of it is wasted. If a related problem has been solved nearby (existing module, reference implementation, a paper), start from that. Save invention for where leverage actually lives.
8. **Fits in one file, one screen.** Minimum implementable form. ~600 lines per module. Single-sitting readable. Small surface area = fewer bugs = easier iteration. If the plan forces a framework, reconsider — the framework is almost never the leverage point.
9. **Structural verification at every step.** Training fails silently. Every plan step has an explicit verification gate — a command you can run, a number you can compare, an output you can diff. No step is "done" until its gate passes.
10. **The anti-pattern you are planning against: fast and furious.** Grab an architecture, plug in data without examining it, start running, iterate until something works. The result is either mysterious success (cannot be reproduced) or mysterious failure (cannot be debugged). The plan is what remains after deciding mysterious success is no better than mysterious failure.
