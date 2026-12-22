# eurekabutwwkd

A data-first discipline for planning, building, and debugging ML experiments, data pipelines, and
reproducible engineering workflows. Inspect the real artifacts before you plan. Prove one case
before you generalize. Give every step a runnable check with an explicit pass condition.

The full instructions live in [SKILL.md](SKILL.md).

## Install

```sh
d="$HOME/.agents/skills/eurekabutwwkd"
if [ -d "$d/.git" ]; then git -C "$d" pull -q --ff-only; else git clone -q --depth 1 https://github.com/VeigaPunk/eurekabutwwkd.git "$d"; fi
```

Start a new OMP session to load the skill. No build step or dependencies.

Paste the lines again to update. Git refuses to overwrite a file you edited, or a directory that is
not this clone. `git -C "$d" status --short` lists local changes; to uninstall, delete the directory.

## Use

```
/skill:eurekabutwwkd Find why the sales report is short. Trace one missing order before changing the importer.
```

Or just ask by name: "use eurekabutwwkd for this".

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

## Principles

The ten core principles, verbatim, are in [SKILL.md](SKILL.md): become one with the data first,
build a skeleton you trust, overfit one case, regularize in order of least disruption, tune only
after correctness is proven, treat code as ephemeral and knowledge as permanent, follow
established patterns, fit in one file and one screen, verify structurally at every step, and
plan against "fast and furious".
