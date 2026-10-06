---
name: labnote
description: >-
  Use when writing or editing a Jupyter notebook that analyzes or simulates
  data, engineers features, builds or evaluates a model, produces figures, or
  supports a claim with data. Also use the moment you are about to move notebook
  code into a .py helper, or to delete an exploratory cell after learning its
  answer. Makes the notebook itself the audit trail. Triggers on "labnote",
  "showwork", "show your work", "research mode", "make this notebook auditable".
  Not for chat answers or code files unrelated to a notebook.
license: MIT
metadata:
  version: "3.0.0"
allowed-tools: Read Write Edit NotebookEdit
---

# Labnote

Everything in the notebook must be able to fail. A choice is code the reader can
see and change. A claim about the data is an `assert`, a displayed output, or a
sentence computed from the data. What the notebook cannot establish carries a tag
naming why. When you edit an existing notebook, these rules apply to the cells
you change and to the cells below that depend on them.

## Each decision, in three cells

A decision defines what is included, what is measured, what it is compared with,
how inputs are transformed, or how results are scored, so another reasonable
value would change a reported number or figure. A library default you kept is a
decision when it meets this test. A setting changes how precisely or how a result
is shown, not what it is (seed, repeats, fold count, sample size for an estimate,
plot limits); it is a named constant and nothing more.

Test the decisions the result rests on; each tested decision takes three cells.
A decision you did not test is a named constant with `Assumption:` beside it.

1. **Evidence.** The inspection, comparison, ablation, or sweep that decided it,
   with its output kept: a live cell when alternatives are compared or the output
   is a table, plot, or distribution; one `assert` line opening the dependent
   cell when it is one number, with the value displayed when it matters. A
   magnitude the rationale rests on is computed here.
2. **Rationale.** One short markdown note naming the alternatives and what the
   evidence decided.
3. **Application.** The code that applies the decision. Each value is written
   once, as a named constant above its first use; evidence and application both
   use the name.

Evidence you consulted stays, including a check that failed, when the failure
explains what you did next. Keep only the checks that informed a decision; there
is no fixed inspection litany.

## One thing per cell

The cell is the unit that runs, fails, and gets edited. A check, a load, a
transform, a table, a figure: each gets its own cell; a one-line check opens the
cell of the step that depends on it. Lines that always change together may share
one.

## Heavy steps run once

A step too costly to repeat on every run (in time, money, or access) lives apart
from the analysis, in its own notebook or in a cell that skips when its file
exists, and records when it ran and from which inputs. The record is what can
fail here: the cells that read the file display it with the input's contract (a
key and row count, a shape, a hash) and check against it. Running the step again
is not a check, and the record's age alone needs no tag. A file with no record is
read all the same, with `Assumption:` naming its source.

## Where code lives

A function written while building the notebook is defined in a cell above its
first use, whatever its length or call count. It moves to a `.py` module only
when it names nothing of this project (no column, band, label, entity,
threshold, path, or question), takes every value as an argument with no default,
and would run unchanged on a toy input from another project. Checks on the data
run and display in cells, not inside helpers. Data enters through a library call
in a cell, on a visible path, URL, or query. Read
[references/module-boundary.md](references/module-boundary.md) before writing
`def` in a `.py` file for a notebook, and before reading an input another
notebook or script produced.

## Claims

An `assert` states a precondition: what must hold before the cells below run (a
unique key or gap-free index, a support floor, a shape two inputs share, a count
that matches the producer's). A number a decision rests on is a precondition of
the cells that apply it. A finding, a result the notebook reports, is displayed
or computed into a sentence from the variables that hold the numbers.

Tag what the notebook does not establish, with the word that says why:

- `Assumption:` taken as given. A value you did not test, a number the user
  supplied, a fact you would otherwise state from memory.
- `Interpretation:` your reading of a result. Why a number came out as it did,
  what a pattern means, which of two explanations holds; a displayed number does
  not establish it.
- `Pending:` depends on data or a run not yet available.

Tag only what no `assert` can reach. A cell with no output, or edited after it
last ran, establishes nothing.

## Before you hand it back

The notebook has run top to bottom in place: every cell carries fresh output,
execution counts run in order, each computed sentence matches the output above
it, and each `def` you wrote or changed in a `.py` file meets the three
conditions. A heavy step's cell counts as run when it skips and shows its record.

## When you catch yourself thinking

| Thought | Do instead |
|---|---|
| "This helper is reusable, so it belongs in a module." | Reusable means a second notebook needs it unchanged. Until then it is a cell. |
| "Moving it out keeps the notebook clean." | Clean cells calling an opaque helper are the failure this skill exists to stop. |
| "I'll explain the choice in the docstring, or make the threshold a module constant." | The rationale cell explains; a cell names the constant beside its evidence. |
| "It's a quick look; the rationale is obvious." | Name the value and write `Assumption:` beside it. Obvious to you is invisible to the reader. |
| "Every constant needs evidence, so I'll justify the seed." | A setting is named and left alone. Evidence goes to decisions that move a reported number. |
| "I already understand this data; skip the check." | Add the `assert`, or tag the claim. |
| "The number is right; I'll type it into the markdown." | Compute the sentence from the variable, or tag it. |
| "I'll assert the finding so a rerun catches drift." | An assert on a finding stops the rerun that would show the drift. Display it. |
| "I'll rerun the expensive step to be sure the file is current." | Its code, its record, and the displayed contract establish it. Rerun it when the user asks, not to check. |
| "I changed the constant; the evidence above still applies." | That evidence decided the old value. Rerun it, or decide again. |
| "I edited one cell; the rest ran fine before." | While working, rerun from that cell down before citing anything below it. |
| "Now that I know the answer, I'll tidy the exploration." | Remove only cells that decided nothing. |
