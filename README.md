# eurekabutwwkd

A data-first discipline for planning, building, and debugging ML experiments, data pipelines, and
reproducible engineering workflows. Inspect the real artifacts before you plan. Prove one case
before you generalize. Give every step a runnable check with an explicit pass condition.

The full instructions live in [SKILL.md](SKILL.md).

## Install

```sh
git clone --depth 1 https://github.com/VeigaPunk/eurekabutwwkd.git "$HOME/.agents/skills/eurekabutwwkd"
```

Start a new OMP session to load the skill. No build step or dependencies.

## Use

```
/skill:eurekabutwwkd Find why the sales report is short. Trace one missing order before changing the importer.
```

Or just ask by name: "use eurekabutwwkd for this". For a planning-only request it inspects the
evidence first, then specifies the checks without claiming they passed.

## Example: a sales report that exits successfully but drops an order

Suppose the source ledger contains two orders:

```csv
sku,date,revenue
A,2026-12-04,10.00
B,2026/12/04,15.00
```

The report shows **$10 instead of $25**. Before rewriting the importer, trace order B.
The parser expects `YYYY-MM-DD`, so it rejects the slash-separated date. The next
stage silently skips the rejected row.

First, verify that B alone produces a December 4 sale of $15. Then run both rows
through the same importer. The report must contain two orders totaling $25, with
zero rejected rows. A successful exit alone doesn't pass the check.

**Handoff format for every step:** change → check → expected → observed. Unrun checks are marked
unrun, not assumed.

## Principles

1. **Become one with the data first.** Inspect real inputs, intermediates, and outputs — counts,
   examples, outliers, one item traced through. Name the blocker if inputs are inaccessible.
2. **Skeleton before capability.** Run the simplest thing end to end, seeds fixed, augmentation
   off. Predictability is the first milestone, not quality.
3. **Overfit one case before generalizing.** One real SKU, week, file, or query, with the expected
   result defined independently. If it cannot fit that case, debug there.
4. **Regularize least-disruptive first.** One change at a time against the last trusted baseline.
   Never batch unproven regularizers.
5. **Tune only after correctness is proven.** Small budget, held-out metric, random search over
   grid, every trial recorded.
6. **Code is ephemeral; knowledge is permanent.** Keep the spec, prompt, data, and findings.
7. **Follow established patterns.** Start from a nearby module, reference implementation, or
   paper.
8. **Fit in one file, one screen.** ~600 lines per module, core idea visible at a glance.
9. **Verify structure at every step.** Each step needs a count, invariant, threshold, or expected
   diff. An exit code alone cannot detect silent errors.
10. **Reject "fast and furious."** Treat unexplained success like unexplained failure: reproduce
    it and identify the change that caused it.
