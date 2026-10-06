# Heavy steps

Read this before writing a step too costly to repeat on every run (in time,
money, or access), and before reading the file such a step produced.

## Where it lives

The step runs apart from the analysis: in its own notebook, or in a cell that
skips when its file exists. Either way it writes a file and, beside it, a record
of when it ran and from which inputs: the source or query, the date range, the
parameters. The analysis reads the file.

## What establishes the file

The record is what can fail here. The cells that read the file display the
record and the file's contract, whichever fits the input: a key and row count,
an array shape, a hash or version. An `assert` checks the file against the
record where a mismatch would change what follows. Running the step again is not
a check, and the record's age alone needs no tag. A file with no record is read
all the same, with `Assumption:` naming its source.

## The gate

At hand-back the notebook runs top to bottom. A heavy step's cell counts as run
when it skips and shows its record. A heavy step in its own notebook is outside
the run; the reading cells carry its record into this one.

## Example

```python
# cell: the step, skipped once its output exists
if not RAW_PATH.exists():
    rows = fetch(SOURCE, start=START, end=END)        # the costly call
    rows.to_parquet(RAW_PATH)
    record = {"ran": date.today().isoformat(), "source": SOURCE,
              "start": START, "end": END, "rows": len(rows)}
    RECORD_PATH.write_text(json.dumps(record))
record = json.loads(RECORD_PATH.read_text())
display(record)

# cell: the reader
raw = pd.read_parquet(RAW_PATH)
assert len(raw) == record["rows"]
assert raw["id"].is_unique
```

The same shape holds for an array, a model, or a download: the record names the
inputs and the time, the reader shows it and checks the one contract that
matters for what follows.
