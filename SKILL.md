---
name: labnote
version: 1.1.0
description: |
  Make the Jupyter notebooks Claude builds auditable. When Claude writes a .ipynb
  it works the decisions out invisibly — which columns, which features, which
  model, which hyperparameters — and writes only the final clean cells, which look
  as if it just knew the answers. The inspection, ablations, and sweeps that
  actually drove those choices are never shown as cells, so the user cannot audit
  how Claude got there. Labnote keeps decision evidence and notebook-specific
  choices visible in the notebook, permits reusable mechanism in Python modules,
  and marks unchecked claims UNVERIFIED. Use when building or editing a Jupyter
  notebook for data analysis, feature engineering, model building, or evaluation.
  Trigger on "labnote", "showwork", "show your work", "research mode", or "make
  this notebook auditable".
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
lost, not whether the choice still holds if the data changes. Perhaps the schema,
null rates, distributions, and alternatives were checked; perhaps they were not.
If the notebook does not show the evidence, the reader cannot tell. Run a missing
check before relying on it, or mark the resulting claim `UNVERIFIED`. Never
reconstruct evidence from memory.

In labnote mode, **the notebook is the audit trail.** The exploration is part of
the deliverable when a decision or claim depends on it, not scratch to delete
after the answer is known. Someone reading the notebook top to bottom can see the
evidence for each consequential choice, the reason for that choice, and the code
that applies it.

**Scope:** building or editing a Jupyter notebook (`.ipynb`) for data analysis,
feature engineering, model building, or evaluation. This is about the notebook
artifact — not chat answers, and not ordinary code files.

## Core requirements

### Keep decision-relevant evidence in the notebook

Once you consult an inspection, comparison, ablation, or sweep to make, reject,
or support a consequential choice or claim, it becomes part of the audit trail.
Retain both its code and output, even when it leads you not to take an option.
Deleting that evidence after the conclusion is known is exactly the failure this
skill exists to stop.

Use live cells for central results, comparisons among alternatives, distributions,
plots, and multi-row output. A small, deterministic check may be compressed into
an `AUDIT` snapshot after it has actually run. That snapshot is a deliberate
tradeoff: it reduces clutter but is static and easier to stale. The format and
limits appear below.

Do not add a check merely to satisfy an inspection ritual. If a check does not
inform a choice or claim, the skill does not require it.

### Make each consequential decision explicit beside its evidence

A decision is any choice among reasonable alternatives that could change the
result, interpretation, or delivered artifact. Runnability is not the test: the
choice still counts if another alternative would require related code changes, or
if omitting the chosen input would make the current notebook fail. This includes
choosing or accepting a default for data sources, rows, columns, features,
filters, missing-value handling, joins, deduplication, aggregation, splits,
metrics, models, hyperparameters, thresholds, spatial rules, and similar branches.

Keep these three parts together, in this order:

1. the evidence: live cell output whenever alternatives are compared; an `AUDIT`
  snapshot only for a small deterministic check that is not a comparison;
2. a short markdown rationale naming the alternatives and what the evidence
   decided;
3. the code that applies the choice, with important arguments visible.

Confidence from general knowledge is not evidence for this specific dataset.
Start with the simplest check that can distinguish the alternatives before using
an optimized or elaborate method. This is "naive before clever," not a demand
for a token baseline. If a vaguely named column (`score`, `value`, `metric`,
`max_x`) affects a decision, trace its origin first. Do not justify mechanical
lines that merely carry out an already recorded choice.

When a result changes between cells or versions, test and record a specific cause
(data, filter, features, hyperparameters, seed, package version) instead of
attributing the change by eye.

### Tag claims at the claim level

Use epistemic tags directly on claims and candidate assumptions in markdown or
comments:

- `VERIFIED` — the exact claim is directly established by a displayed cell output
  or a permitted `AUDIT` snapshot whose upstream data and logic have not changed
  since the recorded check.
- `LIKELY` — the evidence supports the interpretation but does not establish it.
- `UNVERIFIED` — the claim is plausible but has not been checked or reproduced in
  the notebook.
- `FAILED` — a candidate claim or assumption was tested and contradicted. Keep it
  only when that failed check explains a later decision; never present it as a
  conclusion.

Do not put one tag at the start of a paragraph containing a mixture of measured
facts, inferences, and unchecked explanations. Split and tag those claims
separately. Output that establishes a number does not by itself verify a causal
explanation for that number. Claims such as "no nulls," "the key is unique," or
"the join does not fan out" require a direct check. Attribute a user-provided
value to the user and mark it `UNVERIFIED` until a notebook check establishes it.

### Keep choices in the notebook; import reusable mechanism

Long, complex, or repeated code may belong in a `.py` module. A 30-line plotting
routine called five times, an involved transformation organized into subfunctions,
or an established library operation can be easier to test, maintain, and review
there. The boundary is not line count, whether the helper was created during this
task, or whether its name sounds generic. Inspect its behavior, signature, and
call site.

An imported helper is mechanism when:

- it performs a coherent operation that could serve more than this notebook;
- notebook-specific choices are explicit arguments at the call site rather than
  constants, hidden branches, or analytical defaults inside the helper;
- its subfunctions organize how the chosen operation is computed rather than
  choosing the task's inputs or method; and
- the notebook displays the output or intermediate state needed to assess the
  effect of the call.

The analysis has been offshored when a helper loads fixed task data, chooses
columns or filters, selects a split or metric, fixes thresholds or model settings,
and returns a notebook-ready answer while the notebook shows only a task-shaped
call such as `build_crosswalk()` or `prepare_training_data()`. Renaming that
function does not make it generic. Move the choices and their rationale into
cells; keep only the reusable computation in the module. Defaults intrinsic to a
general algorithm are fine. Defaults that silently make this notebook's
analytical choices are not.

Author the `.ipynb` in place; do not generate its cells from a build script. Do
not use a bespoke module's docstrings or notebook-only transport types to carry
decisions and rationale that belong in cells. A structured return type from a
genuine reusable tool is fine.

## AUDIT snapshots

For a small deterministic check whose full cell would add more clutter than
information, run the check and then record the exact expression, its real output
after `->`, and the interpretation after `=>` immediately above the code it
justifies:

```python
# AUDIT: df["user_id"].isna().sum()  ->  0
#   => no missing-ID branch needed for this input
merged = df.merge(orders, on="user_id", how="left")
```

One decision per snapshot. Copy the output from an actual execution; never invent
or reconstruct it. An `AUDIT` snapshot is static, not executable evidence. If
upstream data or logic affecting the check changes, rerun it and update the
snapshot or restore the live cell. No grep or lint check can establish snapshot
freshness. Do not compress broad inspection, distributions, multi-row results,
plots, model comparisons, ablations, sweeps, or evidence for a central
conclusion. Keep those as live cells with outputs.

## What labnote is not

- **Not for chat answers or ordinary code files.** It governs the notebook you
  build, where the evidence belongs in cells.
- **Not a demand for reproducibility infrastructure.** No required seeds,
  lockfiles, or environment capture. Traceability within the notebook is the bar;
  a re-run is a bonus where the evidence supports it.
- **Not a fixed inspection ritual.** There's no mandatory `shape → dtypes →
  describe → head → nulls` litany. Keep the cells a decision actually depends on;
  ceremonial cells on data you already understand clutter the trail, not help it.
- **Not a demand that every small check occupy a full cell.** `AUDIT` snapshots
  trade rerunnability for readability when the check is small and deterministic.
- **Not hostile to Python modules or real libraries.** Long, repeated, or involved
  mechanism may live in maintainable `.py` code. The notebook must still expose
  the analytical choices, rationale, and evidence rather than becoming a list of
  calls to a task-specific pipeline.
