---
name: labnote
description: >-
  Use when the user requests Labnote for a research Jupyter notebook, including
  when moving analysis into a helper or deciding whether to delete exploratory cells.
  Keeps the notebook a working record a reader can inspect and extend.
license: MIT
metadata:
  version: "0.1.0"
allowed-tools: Read Write Edit NotebookEdit
---

# Labnote

A research notebook records the investigation as it happened, not just the route
that looks best once the answer is known. A reader can stop where the author
stopped, see what was known then, and try a different next step.

**Keep the inspections.** When a check helps establish what you're working
with, the notebook shows why you looked, the code that checks it, and its
actual output. If you checked a dataframe's shape and columns in the terminal
to see whether the expected fields arrived, put that check in a runnable cell
with its result. It belongs even if every field was present and nothing changed.
Record the analytical check, not the shell session.

**Show how choices were made.** A consequential choice appears beside the
evidence used and the code that applies it. If you compared two ways to handle
missing values, keep the relevant output for both, not just the one you used.
If you followed a protocol without a comparison, say so. Moving a calculation
into a helper still leaves the choice and its basis visible in the notebook.
Keep dead ends that show what you learned or what remains open.

**Leave room between steps.** An inspection has its own cell and visible output
before the cell that acts on it. A transformation shows its relevant result
before the next step. For example, show missing counts before filtering rows;
in the filtering cell, show how many rows remain. A reader can insert a cell
between them to examine the rows that would be lost.
