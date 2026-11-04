# Stating a method

Read this before the first method statement in a notebook. It shows how much a
statement says: enough that a reader in the field who did not run the analysis
could rebuild the calculation and critique it. The labelled parts below are one
shape that works; prose, a short list, or a table serves as well when the reader
can find the same things.

## Naming a technique is not stating a method

Both cells sit above the same analysis: two scan classifiers compared on a
labelled test set, with an interval on the difference.

**WRONG.** The cell names a technique and a result. The reader cannot tell what
was compared, which scans entered, what one resample was, or what the interval
can and cannot support.

```markdown
**Method.** We compare the two classifiers' accuracy using a clustered
bootstrap. The new classifier is better.
```

**RIGHT.** Each part says what the reader needs and no more. The labels help a
scan; the content is what counts.

```markdown
**Method.**

- **Quantity.** The difference in error rate, current classifier minus new
  classifier, in percentage points; positive means the new classifier makes
  fewer errors.
- **Unit and population.** One observation is one scan with its reference
  label. Scans enter when both classifiers scored them and the label came from
  the second-reader review; scans from the two sites used in training are held
  out of this set entirely. Scans neither classifier could score are left out
  and counted in the table above.
- **Procedure.** Each scan contributes the paired difference of the two
  classifiers' errors on it, so both are judged on the same scans. Scans are
  weighted equally, not by patient. The interval is a 95% percentile bootstrap
  that resamples patients with replacement, since scans from one patient share
  anatomy and scanner settings; `paired_bootstrap_ci` draws the resamples and
  takes the quantiles.
- **Limits.** Assumption: patients are independent of one another, which
  understates the interval if sites differ systematically. The interval covers
  error rate on this test population only; it does not establish performance
  on any one condition, which needs a per-condition analysis. Interpretation: it bears on the
  explanation "new classifier generalizes across sites" only for the sites in
  the test set.
```

What the right cell does:

- It names the **quantity and its direction**, so a reader knows what zero
  means and which side favors which classifier.
- It names the **observations that enter** and where the excluded ones are
  counted, so the population can be checked against the table above.
- It says how observations are **weighted**, because each choice answers a
  different question.
- It says **what varies** between repeats and what is treated as independent,
  which is what the spread of the result depends on.
- It says what the **imported helper** computes, in one clause.
- It tags the untested assumption and the reading, and says which explanation
  the result bears on, and how far.

## When nothing is resampled

A simpler calculation needs less. Here a county cropland map is derived from
satellite images, and a few sentences of prose carry the same content:

```markdown
Cropped area per county is the number of 10 m pixels whose July greenness index
exceeds the threshold chosen above, times the pixel area, in hectares. Pixels
under cloud in every July image are left out and counted per county in the table
above. The map is deterministic given the composite and the threshold, so no
uncertainty is assessed. Assumption: the July composite captures every crop, so
a field harvested before July is missed; the map is not checked against surveyed
field boundaries.
```

It says what the result is, which pixels enter, how it is computed, that no
variation is assessed and why, and what it cannot show, with no labels.
