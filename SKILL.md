---
name: labnote
description: >-
  Use when building or editing a research Jupyter notebook: one whose numbers,
  figures, or model choices answer a question someone will rely on. Also use
  the moment you are about to move such a notebook's code into a .py helper, or
  to delete an exploratory cell after learning its answer. Makes the notebook
  itself the audit trail. Triggers on "labnote", "showwork", "show your work",
  "research mode", "make this notebook auditable". Not for documentation,
  tutorial, or demo notebooks.
license: MIT
metadata:
  version: "3.4.0"
allowed-tools: Read Write Edit NotebookEdit
---

# Labnote

Everything in the notebook must be able to fail. A choice is code the reader can
see and change. A method is stated where the reader can fault it. A claim about
the data is an `assert`, a displayed output, or a sentence computed from the
data. What the notebook cannot establish carries a tag naming why.

The sections below say what a reader must be able to find; the shapes they
describe are defaults, not templates. You know the data and the question better
than these rules do. When a rule would make the notebook harder to audit, follow
the principle instead. A departure that changes what the reader can check gets
a sentence saying what you did and why, so it can be faulted like any other
choice; ordinary editorial judgment needs no note. When you edit an existing
notebook, the rules apply to the cells you change, the cells below that depend
on them, and any analysis you cite in a finding.

## The question, first and last

The opening cell states the question the notebook answers, and the closing cell
answers it from the notebook's own outputs, computed or tagged. When the notebook
weighs competing explanations, name each with what would support it or rule it
out, and answer each by name at the end. Opening explanations are candidates,
not claims, and take no tag. When you edit a notebook that has no opening
question, add one only when asked.

## Each analysis, its method

An analysis is any computed result a finding or the answer rests on. Before it,
a markdown cell states its method, so that a reader in the field who did not run
it could critique it. The reader can find:

- what the result is and how to read it (units, direction, which way is better);
- what one observation is, which observations enter, and what is left out;
- how the result is computed, and how variation in it is assessed and what that
  assumes, or that none is; for an imported helper, what it computes;
- what the method assumes, what it cannot show, and which explanations it bears
  on.

Say each thing once: a later analysis with the same procedure points to the
earlier statement and adds what differs. A display of the inputs needs no method
statement. Read [references/method-cell.md](references/method-cell.md) before the
first method statement in a notebook; it shows how much a statement says.

## Each decision, its evidence

A decision defines what is included, what is measured, what it is compared with,
how inputs are transformed, or how results are scored, so another reasonable
value would change a reported number or figure. A library default you kept is a
decision when it meets this test. A setting changes how precisely a result is
computed or how it is shown, not what it is (seed, repeats, plot limits); it is
a named constant and nothing more.

Test the decisions the result rests on. A tested decision shows, in order, the
evidence that decided it with its output kept, a short note naming the
alternatives and what the evidence decided, and the code that applies it through
a constant named once above its first use. Three cells is the usual shape; a
single number the decision rests on can be an `assert` opening the cell that
depends on it. A decision you did not test is a named constant with
`Assumption:` beside it.

Evidence you consulted stays, including a check that failed, when the failure
explains what you did next. Keep only the checks that informed a decision. Name
code, columns, files, labels, and text by what each is or how it was made (the
pooled fit, the rows kept after cleaning), so a reader who missed the planning
can follow; abbreviate only what the field already abbreviates.

## One thing per cell

Each step the reader may want to rerun or fix alone gets its own cell: usually
a check, a load, a transform, a table, or a figure. Lines that always change
together can share one.

## Where code lives

A function written while building the notebook is, by default, defined in a cell
above its first use, whatever its length or call count, because a choice inside
it is then visible where it applies. It moves to a `.py` module when it names
nothing of this project (no column, band, label, threshold, path, or question),
takes every value as an argument with no default, and would run unchanged on a
toy input from another project: then every choice it carries arrives at the
call. Data enters through a library call in a cell, on a visible path, URL, or
query. Read [references/module-boundary.md](references/module-boundary.md)
before writing `def` in a `.py` file for a notebook, and before reading an input
another notebook or script produced.

A step too costly to repeat on every run lives apart from the analysis and
records when it ran and from which inputs. Read
[references/heavy-steps.md](references/heavy-steps.md) before writing such a
step or reading the file it produced.

## Claims

An `assert` states a precondition: what must hold before the cells below run (a
unique key or gap-free index, a support floor, a shape two inputs share, a count
that matches the producer's). A number a decision rests on is a precondition of
the cells that apply it. A finding, a result the notebook reports, is displayed
or computed into a sentence from the variables that hold the numbers.

Tag what the notebook does not establish, with the word that says why:

- `Assumption:` taken as given. A value you did not test, a number the user
  supplied, a fact you would otherwise state from memory.
- `Interpretation:` your reading of an analysis the notebook contains. Why a
  number came out as it did, what a pattern means, which of two explanations
  holds; a displayed number does not establish it.
- `Pending:` depends on data, a run, or an analysis not yet done. A finding about
  how two quantities relate, with no analysis of that relation in the notebook,
  is `Pending:` naming the analysis; the two shown side by side do not establish
  it.

Tag only what no `assert` can reach. A cell with no output, or edited after it
last ran, establishes nothing.

When the `techbrief` skill is available, write every sentence to its sentence
rules, in markdown cells and computed text alike; this section still decides
what backs each claim.

## Before you hand it back

The notebook has run top to bottom in place: every cell carries fresh output,
execution counts run in order, each computed sentence matches the output above
it, and each `def` you wrote or changed in a `.py` file meets the three
conditions. A heavy step's cell counts as run when it skips and shows its record.
Read it as the reader would: the method of each analysis a finding rests on can
be found, the closing cell answers the opening question and each named
explanation, and each departure that changes what the reader can check says
why.

## When you catch yourself thinking

| Thought | Do instead |
|---|---|
| "This helper is reusable, so moving it out keeps the notebook clean." | Reusable means a second notebook needs it unchanged. Clean cells calling an opaque helper are the failure this skill exists to stop. |
| "I'll explain the choice in the docstring, or make the threshold a module constant." | The note beside the evidence explains; a cell names the constant. |
| "The code shows the method." | Code shows the steps, not what they estimate or assume. State the method. |
| "I'll leave the reading to the findings write-up." | The notebook answers its own question. A write-up may restate the answer, not hold it. |
| "I'll add a method note to every table to be safe." | Repeated notes bury the one that matters. State each method once and point to it. |
| "It's a quick look; the rationale is obvious." | Name the value and write `Assumption:` beside it. Obvious to you is invisible to the reader. |
| "I'll call them A and B; the full names are long." | Two or three words saying what each is. Letters mean nothing to the next reader. |
| "Every constant needs evidence, so I'll justify the seed." | A setting is named and left alone. Evidence goes to decisions that move a reported number. |
| "I already understand this data; skip the check." | Add the `assert`, or tag the claim. |
| "The number is right; I'll type it into the markdown." | Compute the sentence from the variable, or tag it. |
| "I'll assert the finding so a rerun catches drift." | An assert on a finding stops the rerun that would show the drift. Display it. |
| "I'll rerun the expensive step to be sure the file is current." | Its code and its record establish it. Rerun it when the user asks, not to check. |
| "I changed the constant; the evidence above still applies." | That evidence decided the old value. Rerun it, or decide again. |
| "I edited one cell; the rest ran fine before." | While working, rerun from that cell down before citing anything below it. |
| "Now that I know the answer, I'll tidy the exploration." | Remove only cells that decided nothing. |
