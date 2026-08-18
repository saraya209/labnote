# Labnote

**Make the Jupyter notebooks Claude builds auditable.**

Labnote is a Claude Code / OpenCode skill for one situation: Claude is writing or editing a Jupyter notebook. It makes Claude show its work *in the notebook*, so you can read it top to bottom and audit how every choice was made.

Without it, Claude works the decisions out invisibly — which columns matter, which features to keep, which model, which hyperparameters — and writes only the final clean cells. They look as if it just knew the answers:

```python
df = pd.read_parquet(path, columns=["x", "y"])  # why x and y?
model = XGBRegressor(max_depth=6, n_estimators=400)  # why these? what else was tried?
features = ["age", "tenure", "log_balance"]  # why drop the other 20?
```

Perhaps Claude checked the schema, null rates, distributions, and alternatives; perhaps it did not. If none of that is in the notebook, the choices read as arbitrary confidence and you cannot audit them. Labnote requires the missing check to be run before Claude relies on it, or the resulting claim to be marked `UNVERIFIED`.

Labnote's rule: **the notebook is the audit trail.** Decision-relevant evidence stays, each consequential choice appears beside its rationale and application, and claims are tagged according to what the notebook actually establishes. Reusable computation may live in a Python module; notebook-specific choices may not disappear into it.

This is *traceability within the notebook*, not bit-for-bit reproducibility: it does not demand pinned versions, seeds, or environment capture. Where the evidence supports it a re-run becomes possible, but that is a bonus, not the goal.

## Core requirements

| Requirement | What it stops |
|-------------|---------------|
| **Keep decision-relevant evidence in the notebook** | Deleting an inspection, comparison, ablation, or sweep after using it. |
| **Make each consequential decision explicit beside its evidence** | Hidden defaults and choices with no recorded alternatives, rationale, or visible application. |
| **Tag claims at the claim level** | One `VERIFIED` label laundering a paragraph that mixes measurements, inferences, and unchecked explanations. |
| **Keep choices in the notebook; import reusable mechanism** | A task-specific module choosing the data and method while the notebook becomes a list of call sites. |

See [SKILL.md](SKILL.md) for the operational definition of a decision, epistemic tags, and the helper-module test.

## What a trail looks like

Prefer a live cell with its real output. A small deterministic check can be compressed after it runs into an `AUDIT` snapshot right above the code it justifies: the exact expression, its real output after `->`, and the interpretation after `=>`.

```python
# AUDIT: df["user_id"].isna().sum()  ->  0
#   => no missing-ID branch needed for this input
merged = df.merge(orders, on="user_id", how="left")
```

This is an explicit readability tradeoff: the snapshot is static and can become stale. Rerun and update it after relevant upstream changes; no grep or lint check can prove freshness. Comparisons, distributions, plots, sweeps, and central evidence stay as live cells with outputs.

Long code is not automatically hidden analysis. A repeated 30-line plotting routine or an involved transformation with subfunctions may be easier to test and review in `.py`. It is legitimate mechanism when notebook-specific choices are explicit arguments at the call site and the notebook shows the relevant result. A helper that loads fixed task data, silently chooses columns, filters, thresholds, or models, and returns the finished answer is offshored analysis regardless of its name.

## Scope

Building or editing a Jupyter notebook (`.ipynb`) for data analysis, feature engineering, model building, or evaluation. It is about the notebook artifact — **not** chat answers and **not** ordinary code files. It deliberately imposes no fixed inspection ritual, no reproducibility infrastructure, and no ceremony for cells that decide nothing.

## Installation

### Claude Code

Clone directly into Claude Code's skills directory:

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/saraya209/labnote.git ~/.claude/skills/labnote
```

Or copy the skill file manually if you already have this repo cloned:

```bash
mkdir -p ~/.claude/skills/labnote
cp SKILL.md ~/.claude/skills/labnote/
```

### Also trigger it with `/showwork`

For a personal skill the slash command is the **directory name**, and there is no alias field. To expose `/showwork` as well, add a second entry pointing at the same skill:

```bash
# symlink (one source of truth):
ln -s ~/.claude/skills/labnote ~/.claude/skills/showwork
```

Natural-language triggers ("show your work", "make this notebook auditable", "research mode") also auto-activate the skill through its `when_to_use` keywords, no slash required.

### OpenCode

Clone into OpenCode's skills directory:

```bash
mkdir -p ~/.config/opencode/skill
git clone https://github.com/saraya209/labnote.git ~/.config/opencode/skill/labnote
```

## Usage

Invoke it when Claude is about to build or edit a notebook you'll want to audit — EDA, feature engineering, model building, or evaluation:

```
/labnote
```

Or just ask: "make this notebook auditable," "show your work," "research mode." Claude then keeps the work visible in the cells as it builds.

## Version History

- **1.1.0** — Strengthened the audit-trail contract: decision-relevant evidence stays; consequential choices appear beside their evidence and application; tags apply to individual claims; reusable mechanism may live in `.py` while notebook-specific choices stay visible. Defines decisions operationally and makes the staleness tradeoff of compact `AUDIT` snapshots explicit.
- **1.0.0** — Initial release. Scoped Labnote to Jupyter notebooks, retained exploratory evidence, required adjacent rationale for analytical choices, and introduced `AUDIT` comments plus `VERIFIED`/`LIKELY`/`UNVERIFIED`/`FAILED` tags.

## License

MIT — see [LICENSE](LICENSE).
