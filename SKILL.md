---
name: eurekabutwwkd
description: >
  Use when asked for eurekabutwwkd, /skill:eurekabutwwkd, or a data-first approach to planning, building, or debugging an ML experiment, data pipeline, or reproducible engineering workflow. Inspect real artifacts before planning, prove one case, then generalize.
---
# eurekabutwwkd

Apply principles 1–5 in order. Apply 6–10 throughout. For a planning-only request, inspect the evidence first, then specify the checks without claiming they passed.

## Core principles (non-negotiable)

1. **Become one with the data first.** Before writing any plan step, inspect actual inputs, intermediate artifacts, and outputs, not just their specification. Count records, examine representative examples and outliers, and trace one item through the available stages. Report discrepancies. If essential inputs are inaccessible, name the blocker rather than inventing a plan.
2. **Build a skeleton you trust before adding capability.** Run the simplest viable model or transformation end to end. Fix seeds, disable augmentation, and compare repeated runs at each boundary. Localize any divergence before adding features. The first milestone is predictability, not quality.
3. **Overfit one case before generalizing.** Choose one real SKU, week, file, or query. Define the expected result independently. Prove the pipeline can fit or solve that case without hard-coding the answer. If it cannot, debug there. This tests capacity, not generalization.
4. **Regularize in order of least disruption.** Expand coverage and introduce complexity one change at a time, least disruptive first. Compare each change with the last trusted baseline. Never batch unproven regularizers; isolate regressions before proceeding.
5. **Tune only after correctness is proven.** Set a small trial budget and a held-out metric. Prefer random search to a grid. Record configurations, seeds, costs, and results for every trial. Focus further work on the one or two axes that measurably matter.
6. **Code is ephemeral; knowledge is permanent.** Protect the spec, prompt, data, and learned findings. Keep glue disposable. Verify the core assumptions and transformations directly.
7. **Follow established patterns.** Start with a nearby module, reference implementation, or paper. Introduce a novel design only where the existing approach demonstrably falls short.
8. **Fit in one file, one screen.** Keep the core idea visible on one screen. Prefer one readable file and roughly 600 lines or fewer per module. Reconsider any framework the plan requires before adopting it.
9. **Verify structure at every step.** Give every step a runnable check and an explicit pass condition: a count, invariant, threshold, or expected diff. An exit code alone cannot detect silent errors. Never mark a step complete until its check passes.
10. **Reject “fast and furious.”** Do not grab an architecture, feed it unseen data, and iterate until something works. Treat unexplained success like unexplained failure. Reproduce the result and identify the change that caused it.

## Handoff

Lead with observations from the real artifacts. For each step give **change → check → expected result → observed result**. Mark unrun checks as such. On failure, identify the first failing boundary and the last trusted baseline instead of widening the experiment.
