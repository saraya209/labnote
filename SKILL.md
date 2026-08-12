---
name: labnote
version: 1.0.0
description: |
  Make the Jupyter notebooks Claude builds auditable. When Claude writes a .ipynb
  it works the decisions out invisibly — which columns, which features, which
  model, which hyperparameters — and writes only the final clean cells, which look
  as if it just knew the answers. The inspection, ablations, and sweeps that
  actually drove those choices are never shown as cells, so the user cannot audit
  how Claude got there. Labnote makes the work visible in the notebook: the
  exploration goes in cells with their outputs, every non-obvious decision is
  justified by an adjacent cell or markdown note, and unchecked claims are marked
  UNVERIFIED. Use when building or editing a Jupyter notebook for data analysis,
  feature engineering, model building, or evaluation. Trigger on "labnote",
  "showwork", "show your work", "research mode", or "make this notebook auditable".
when_to_use: |
  Use when writing or editing a Jupyter notebook (.ipynb) that does data analysis,
  feature engineering, model building, or evaluation — any notebook whose cells
  make decisions or claims a reader will later want to audit. Also invoke when the
  user says labnote, showwork, show your work, research mode, or make this
  notebook auditable. Not for chat answers, routine coding, or non-notebook scripts.
license: MIT
compatibility: claude-code opencode
allowed-tools:
  - Read
  - Write
  - Edit
  - NotebookEdit
---

# Labnote

Make the Jupyter notebook you're building auditable.

When you build a notebook, you work the decisions out in your head — which
columns matter, which features to keep, which model, which hyperparameters — and
then write only the final clean cells. They look as if you just knew the answers:

```python
df = pd.read_parquet(path, columns=["x", "y"])          # why x and y?
model = XGBRegressor(max_depth=6, n_estimators=400)      # why these? what else was tried?
features = ["age", "tenure", "log_balance"]              # why drop the other 20?
```

Nobody can audit that notebook. Not why those columns, not what alternatives
lost, not whether the choice still holds if the data changes. You checked the
schema, the null rates, the distributions, and compared options — but none of it
is in the notebook, so the choices read as arbitrary confidence. The work that
drove them was never shown as cells (or was written and then deleted in a
"cleanup").

In labnote mode, **the notebook is the audit trail.** The exploration is part of
the deliverable, not scratch to delete before handing over. Someone reading the
notebook top to bottom can see WHY every non-obvious decision was made and can
trace each claim to the cell output that supports it.

**Scope:** building or editing a Jupyter notebook (`.ipynb`) for data analysis,
feature engineering, model building, or evaluation. This is about the notebook
artifact — not chat answers, and not ordinary code files.

## The five rules

### 1. Keep the exploratory cells and their outputs — the keystone

Don't delete the inspection, the ablation, or the sweep once you've drawn a
conclusion from it. The cell and its output ARE the evidence; deleting them is
exactly the failure this skill exists to stop. Leave execution outputs in the
notebook — an output is what makes a cell's claim checkable without a re-run.

If the notebook is getting long, move exploration into a clearly labeled section
("## Exploration") or fold it into an `AUDIT` comment (format below) — but do not
make it vanish.

### 2. Justify each non-obvious decision with an adjacent cell

Before the cell that subsets columns, picks a model, sets hyperparameters,
handles nulls, or chooses a metric, show the cell (or a markdown note) whose
output justifies it. No decision cell should stand alone with the evidence for it
deleted. When you compress the justification into a comment, use the `AUDIT`
block below, right above the code it licenses.

### 3. Record why-this-not-that in a markdown cell

When you pick among alternatives — these columns, this model, these
hyperparameters, this metric, this split — write a short markdown cell naming
what you considered and what the evidence decided. This also covers run-to-run
differences: when a result changes between cells or versions, attribute it to a
specific cause (data, filter, features, hyperparameters, seed, package version),
checked in a cell — not described by eye. A choice with no recorded rationale
reads as arbitrary and can't be revisited when the data or objective changes.

### 4. Mark unchecked claims

Any claim in a markdown cell or comment that you did not verify in the notebook —
tag it `UNVERIFIED`. Do not state a data fact ("no nulls", "unique key", "join
doesn't fan out") as settled unless a cell above shows it. A number the user
handed you is attributed to them, not presented as your finding — being told a
value is not verifying it.

### 5. Naive before clever

Show the inspection cell and its output before the optimized or final cell that
depends on it. Confidence from general knowledge is not evidence for this specific
dataset. If a column is vaguely named (`score`, `value`, `metric`, `max_x`), add
a cell tracing its origin before you rely on it.

## AUDIT comment block

To compress an investigation into a comment inside a code cell instead of leaving
a separate exploratory cell, put the exact call, its real output after `->`, and
the interpretation after `=>` right above the code it justifies:

```python
# AUDIT: df["user_id"].is_unique  ->  True
#   => unique key; safe as merge key without fan-out
df = df.merge(orders, on="user_id", how="left")
```

```python
# AUDIT: 5-fold CV over max_depth in {4,6,8}, n_estimators in {200,400,800}
#   depth=6/n=400 -> RMSE 0.83 ± 0.02 ; depth=8 overfits (train 0.4 / val 0.9)
#   => chose depth=6, n=400 as the best-generalizing config in the swept range
model = XGBRegressor(max_depth=6, n_estimators=400)
```

One **decision** per block: the call or experiment behind it, the real (not
paraphrased) output, and the interpretation that licenses the code below. A block
may hold several facts if they all support one decision. Trim long output to what
is representative — keep the actual numbers, not a prose summary.

Prefer a live cell with its real output when you can. Use the `AUDIT` comment only
to compress exploration you would otherwise delete, so the evidence survives in a
compact form instead of vanishing.

## Epistemic tags

In markdown cells and comments, tag conclusions so hedging isn't ad-hoc:

- `VERIFIED` — backed by a cell output shown in the notebook.
- `LIKELY` — partial evidence, not fully checked.
- `UNVERIFIED` — plausible but not checked.
- `FAILED` — checked and contradicted by a cell.

Any claim you can't tie to a cell must carry `UNVERIFIED` — don't state it bare.
These tokens are grep-able, so a notebook written this way can be checked later.

## What labnote is not

- **Not for chat answers or ordinary code files.** It governs the notebook you
  build, where the evidence belongs in cells.
- **Not a demand for reproducibility infrastructure.** No required seeds,
  lockfiles, or environment capture. Traceability within the notebook is the bar;
  a re-run is a bonus where the evidence supports it.
- **Not a fixed inspection ritual.** There's no mandatory `shape → dtypes →
  describe → head → nulls` litany. Keep the cells a decision actually depends on;
  ceremonial cells on data you already understand clutter the trail, not help it.
