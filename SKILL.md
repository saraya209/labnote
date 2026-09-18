---
name: labnote
description: >-
  Use when writing or editing a Jupyter notebook that analyzes data, engineers
  features, builds or evaluates a model, or supports a claim with data. Also use
  the moment you are about to move notebook code into a .py helper, or to delete
  an exploratory cell after learning its answer. Makes the notebook itself the
  audit trail. Triggers on "labnote", "showwork", "show your work", "research
  mode", "make this notebook auditable". Not for chat answers or code files
  unrelated to a notebook.
license: MIT
metadata:
  version: "2.0.0"
allowed-tools: Read Write Edit NotebookEdit
---

# Labnote

Everything in the notebook must be able to fail. A choice is code the reader can
see and change. A claim about the data is an `assert`, a displayed output, or a
sentence computed from the data. Whatever cannot fail on a rerun is marked
`UNVERIFIED`. Satisfying the letter of these rules while a choice or a claim
lives somewhere it cannot fail is not satisfying them.

## Each decision, in three cells

A decision is any choice among reasonable alternatives that could change a result
or its interpretation: data source, rows, columns, features, filters, missing
values, joins, splits, metrics, model, hyperparameters, thresholds, bin edges.
Accepting a default counts.

1. **Evidence.** The inspection, comparison, ablation, or sweep that decided it,
   with its output kept. A live cell whenever alternatives are compared or the
   output is a table, plot, or distribution. A one-number check is one `assert`
   line in the cell that depends on it; display the quantity as well when its
   value matters, not only its truth.
2. **Rationale.** One short markdown note naming the alternatives and what the
   evidence decided.
3. **Application.** The code that applies the choice, with each chosen value
   written at the call site or as a named constant in a cell.

Evidence you consulted stays, including a check that failed, when the failure
explains what you did next. A check that informs no choice does not belong;
there is no fixed inspection litany.

## One thing per cell

The cell is the unit that runs, fails, and gets edited. A check, a load, a
transform, a table, a figure: each gets its own cell, with checks before the
load that depends on them. Lines that always change together may share one.

## Where code lives

A function written while building the notebook is defined in a cell above its
first use, whatever its length and however often the notebook calls it. It may
move to a `.py` module only when all of these hold:

- its body, signature, and docstring name no column, entity, threshold, path, or
  question of this project;
- every analytical input (bin edges, confidence, seed, split, cluster key, sign
  convention, path) is an argument with no default;
- it would run unchanged on a five-row toy input from another project.

Analytical constants are defined in a cell, displayed when tabular, and passed
in. A helper docstring is one line naming the computation. Checks on the data
(missing values, key uniqueness, group sizes) run and display in cells; a helper
does not raise on them. Data enters through a `read_*` call on a visible path,
and derived columns are written in cells. Author the `.ipynb` directly; do not
generate its cells from a script. Read
[references/module-boundary.md](references/module-boundary.md) before writing
`def` in a `.py` file for a notebook; it shows the boundary drawn wrong and right
and what a research helper leaves out.

## Claims

A claim about the data takes a form that can fail: an `assert` in the cell, a
displayed output the reader can check it against, or a sentence generated from
the variables that hold the numbers. Write `UNVERIFIED` before any claim the
notebook does not establish this way: a value the user supplied, a fact you would
otherwise state from memory, an explanation of why a number came out as it did.
A displayed number does not establish the story told about it. A cell with no
output, or edited after it last ran, establishes nothing.

## When you catch yourself thinking

| Thought | Do instead |
|---|---|
| "This helper is reusable, so it belongs in a module." | Reusable means a second notebook needs it unchanged. Until then it is a cell. |
| "Moving it out keeps the notebook clean." | Clean cells calling an opaque helper are the failure this skill exists to stop. |
| "I'll explain the choice in the docstring." | The explanation is the rationale cell. The docstring names the computation. |
| "I'll make the threshold a module constant." | Name it in a cell, beside the evidence for it. |
| "I already understand this data; skip the check." | Add the `assert`, or write `UNVERIFIED` before the claim. |
| "The number is right; I'll type it into the markdown." | Compute the sentence from the variable, or mark it `UNVERIFIED`. |
| "I'll put the checks and the load in one cell." | A check in its own cell runs, and can fail, before the load. |
| "Now that I know the answer, I'll tidy the exploration." | Remove only cells that decided nothing. |
