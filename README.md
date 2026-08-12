# Labnote

**Make the Jupyter notebooks Claude builds auditable.**

Labnote is a Claude Code / OpenCode skill for one situation: Claude is writing or editing a Jupyter notebook. It makes Claude show its work *in the notebook*, so you can read it top to bottom and audit how every choice was made.

Without it, Claude works the decisions out invisibly — which columns matter, which features to keep, which model, which hyperparameters — and writes only the final clean cells. They look as if it just knew the answers:

```python
df = pd.read_parquet(path, columns=["x", "y"])          # why x and y?
model = XGBRegressor(max_depth=6, n_estimators=400)      # why these? what else was tried?
features = ["age", "tenure", "log_balance"]              # why drop the other 20?
```

Claude did check the schema, the null rates, the distributions; it did compare alternatives. But none of that is in the notebook, so the choices read as arbitrary confidence, and you can't audit them. The cells that would justify each choice were never written — or were written and deleted in a "cleanup."

Labnote's rule: **the notebook is the audit trail.** The exploration is part of the deliverable, not scratch to delete. Exploratory cells and their outputs stay, every non-obvious decision is justified by an adjacent cell or markdown note, and any claim not checked in a cell is marked `UNVERIFIED`.

This is *traceability within the notebook*, not bit-for-bit reproducibility: it does not demand pinned versions, seeds, or environment capture. Where the evidence supports it a re-run becomes possible, but that is a bonus, not the goal.

## The five rules

| # | Rule | What it stops |
|---|------|---------------|
| 1 | **Keep the exploratory cells and their outputs** | Deleting the inspection/ablation/sweep once a conclusion is drawn from it. |
| 2 | **Justify each non-obvious decision with an adjacent cell** | A decision cell (columns, model, hyperparameters, metric) standing alone with its evidence gone. |
| 3 | **Record why-this-not-that in a markdown cell** | Choices that read as arbitrary; run-to-run changes with no attributed cause. |
| 4 | **Mark unchecked claims** | Data facts ("no nulls", "unique key") stated as settled with no cell showing them. |
| 5 | **Naive before clever** | Jumping to the optimized cell using general-knowledge confidence instead of showing the inspection first. |

Conclusions in markdown cells carry an epistemic tag — `VERIFIED`, `LIKELY`, `UNVERIFIED`, `FAILED` — so hedging isn't ad-hoc. See [SKILL.md](SKILL.md) for the full instruction body.

## What a trail looks like

Prefer a live cell with its real output. Where you'd otherwise delete exploration, compress it into an `AUDIT` comment right above the code it justifies — the exact call, its real output after `->`, the interpretation after `=>`:

```python
# AUDIT: df["user_id"].is_unique  ->  True
#   => unique key; safe as merge key without fan-out
df = df.merge(orders, on="user_id", how="left")

# AUDIT: 5-fold CV over max_depth in {4,6,8}, n_estimators in {200,400,800}
#   depth=6/n=400 -> RMSE 0.83 ± 0.02 ; depth=8 overfits (train 0.4 / val 0.9)
#   => chose depth=6, n=400 as the best-generalizing config in the swept range
model = XGBRegressor(max_depth=6, n_estimators=400)
```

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

- **1.0.0** — Initial release. Scoped to Jupyter notebooks Claude builds. Five rules (keep exploratory cells + outputs; justify decisions with adjacent cells; why-this-not-that in markdown; mark unchecked claims; naive before clever), the `AUDIT` comment-block format, and `VERIFIED`/`LIKELY`/`UNVERIFIED`/`FAILED` epistemic tags.

## License

MIT — see [LICENSE](LICENSE).
