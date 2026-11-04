# The module boundary

Read this before writing `def` in a `.py` file during a notebook task, before
importing a helper written for this analysis, or before reading an input that
another notebook or script produced.

## The boundary, drawn wrong and right

Both blocks compute the same thing: each customer's spend relative to a
tenure-band baseline, then a paired comparison of two models' errors.

**WRONG.** The module decides the bands and the support floor. The notebook calls
it with no arguments and would have to recompute the cohort table to show it.
The docstring holds a result, a rationale, and a pointer to cells that should
hold both. The guard checks the cohort table and discards it.

```python
# WRONG: analysis_lib.py
TENURE_EDGES = [0, 6, 12, 24, 60, np.inf]
MIN_COHORT_N = 100

def add_spend_deviation(df: pd.DataFrame, min_cohort_n: int = MIN_COHORT_N) -> pd.DataFrame:
    """Add each customer's spend deviation from the expected spend.

    Tenure is the dominant control; region is a secondary refinement.
    See "Choosing the baseline" in notebook 02.
    """
    ...
    if (cohort_n < min_cohort_n).any():
        raise ValueError("thin cohorts; widen the tenure bands")

# WRONG: notebook cell
customers = lib.add_spend_deviation(lib.load_customers())
```

**RIGHT.** Everything that is a choice sits in the cell: the edges, the floor, the
confidence level, the sign convention, and the function that hard-codes this
dataset's column names. The only import is a helper that names no column and
takes every value from the cell.

```python
# RIGHT: notebook cells, placed below the comparison that chose the bands.
# Each "# cell" marker is a separate notebook cell.

# cell: constants
from stats_helpers import clustered_mean_ci   # (values, clusters, confidence); no defaults

TENURE_EDGES = [0, 6, 12, 24, 60, np.inf]
MIN_COHORT_N = 100
CONFIDENCE = 0.95

# cell: support check, before anything depends on the bands
cohort_n = customers.groupby(pd.cut(customers["tenure_months"], TENURE_EDGES), observed=True).size()
display(cohort_n)                                 # support behind each band median
assert (cohort_n >= MIN_COHORT_N).all()

# cell: helper
def spend_deviation(df: pd.DataFrame, edges: list[float]) -> pd.Series:
    """Monthly spend minus its tenure-band median."""
    band = pd.cut(df["tenure_months"], edges)
    expected_spend = df["monthly_spend"].groupby(band, observed=True).transform("median")
    return df["monthly_spend"] - expected_spend

# cell: apply
customers["spend_deviation"] = spend_deviation(customers, TENURE_EDGES)
customers["paired_edge"] = customers["baseline_abs_error"] - customers["model_abs_error"]  # positive favors model

# cell: interval
interval = clustered_mean_ci(customers["paired_edge"], customers["customer_id"], CONFIDENCE)
```

`spend_deviation` hard-codes this dataset's columns, so it lives in the cell with
its edges as an argument. `clustered_mean_ci` names no column, so it may live in
a module; the cluster key and confidence still come from the cell. The support
floor is a cell constant, a displayed table, and a cell `assert`, not a `raise`
inside the helper on a module default.

The same line falls in any domain: a function that names this dataset's
channels, bands, labels, or file pattern stays in a cell.

## Offshoring has no minimum size

A `load_*()` wrapper that fixes a path and derives fields, a chain of small
helper calls, and one `prepare_*()` call hide the same choices.
Renaming a helper does not make it mechanism. A shared module that grows a
section per notebook has become the analysis document and the notebooks its
callers.

If the notebook's input (a table, an array, a fitted model) was built by another
notebook or by a script written for this analysis, the filters, transforms,
definitions, and keys behind it are decisions with no call site here. Restate the
ones this notebook depends on, check its contract (a key and row count, a shape,
a hash) against the producer with a displayed number or an `assert`, and keep
the producer's names, renaming only in labels. Where there is no producer to
check against, `Assumption:` names the source.

## What a research helper leaves out

For cell code and any `.py` written for a notebook, these defaults take
precedence over general code-style guidance on docstrings, guard clauses, and
tests, because each keeps a choice where the reader looks. Type hints and naming
rules still apply. Depart from one when you say why in a cell.

- The docstring is one line naming the computation in project-free terms, such as
  `"""Return mean absolute error after pairwise missing-value removal."""`. A
  result, sign convention, hypothesis, or pointer to a notebook section belongs
  in the notebook, where it is read and can be checked; in a docstring it is
  hidden. What the helper computes is stated with the analysis that calls it.
- A check on what this data should look like (dtype, range, required columns,
  thin groups, file existence) runs in a cell as an `assert` or a displayed
  result, so the reader sees what was checked and where it failed. A helper
  keeps a check on what its operation is undefined without, such as paired
  inputs of equal length or at least two clusters.
- A function defined in a cell stays there when it grows long; tests, if any,
  cover project-free mechanism with toy inputs.
