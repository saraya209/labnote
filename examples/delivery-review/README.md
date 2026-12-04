# Did on-time delivery improve?

Two notebooks answer this question from the same data, one written with
Labnote and one without. Both reach the same answer: a 3.4-point rise, within
sampling noise. Labnote does not aim to change the answer. It aims to leave a
record a reader can inspect and continue, so the notebooks are scored on that.

**The Labnote notebook fully meets three of the skill's four principles; the
baseline partly meets all four.**

✅ meets it · ➖ partly

| [SKILL.md](../../SKILL.md) principle | [Without](delivery-baseline.ipynb) | [With Labnote](delivery-with-labnote.ipynb) |
|---|:---:|:---:|
| Record the investigation as it happened | ➖ | ✅ |
| Keep the inspections | ➖ | ✅ |
| Show how choices were made | ➖ | ✅ |
| Leave room between steps | ➖ | ➖ |

Under "Leave room between steps", the Labnote notebook shows each inspection
before the cell that acts on it. Neither notebook shows how many rows remain
after a filter. The notebooks alone can't show whether checks run in the
terminal were brought into the notebook.

Where they differ:

- **Order.** The baseline opens with its answer and definitions, then checks
  them. The Labnote notebook starts from the question and follows the
  investigation as it went: it notices 22 extra ledger rows, checks whether
  they are the 22 missing delivery dates, then states what that means.
- **Choices.** The baseline states how it handles months and cancellations in
  its first cell. The evidence, cancellations per month, appears only in its
  last section. The Labnote notebook shows those counts next to the choice.
- **Steps.** The baseline merges the files, recomputes the flag and asserts
  the result in a single cell. The Labnote notebook gives each of those steps
  its own output.

Both notebooks have weaknesses in the analysis itself, which the skill's
requirements don't cover:

- The Labnote notebook never checks that every February shipment had time to
  be delivered. The baseline does.
- The Labnote notebook cites tier shares and a sample size (about 2,400
  shipments per month) that no cell computes.
- The baseline claims that Standard accounts for most late deliveries
  without computing it, and it gives the monthly delivery counts as about
160–175 when they are 156 and 176.

Open either notebook to inspect the saved outputs; nothing needs to be
installed to read them.

## How the comparison was made

Both notebooks were written from the same prompt and the same data in
[data-for-labnote/](data-for-labnote/): a dispatch ledger
([dispatch.csv](data-for-labnote/dispatch.csv), 354 rows) and a file of shipment
flags ([shipments.csv](data-for-labnote/shipments.csv), 332 rows). One author
used Labnote; the other did not. A separate agent scored the notebooks
under neutral names. It took the criteria from SKILL.md before reading either
notebook. A single pair of runs illustrates what the skill does; it does not
measure how often it does it.

To re-execute either notebook, run it from this folder with `pandas` and a
`python3` Jupyter kernel:

```
jupyter nbconvert --to notebook --execute --inplace delivery-with-labnote.ipynb
```
