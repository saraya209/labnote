# Labnote

**Make the Jupyter notebooks an AI coding agent builds auditable.**

Labnote is a Claude Code / OpenCode skill for one situation: an agent is writing or editing a Jupyter notebook. It makes the agent show its work *in the notebook*, so you can read it top to bottom and audit how every choice was made.

Without it, the agent works the decisions out invisibly (which columns matter, which features to keep, which model, which hyperparameters) and either writes only the final clean cells or moves the choices into a helper `.py` so the cells look clean. Either way the cells read as if it just knew the answers:

```python
df = pd.read_parquet(path, columns=["x", "y"])          # why x and y?
model = XGBRegressor(max_depth=6, n_estimators=400)      # why these? what else was tried?
features = ["age", "tenure", "log_balance"]              # why drop the other 20?
scored = add_spend_deviation(load_customers())           # which rows? which baseline? which threshold?
```

Perhaps the schema, null rates, distributions, and alternatives were checked; perhaps they were not. If none of that is in the notebook, the choices read as arbitrary confidence and you cannot audit them. The fourth line is the first three with the literals moved into a file you are not looking at.

Labnote's rule: **everything in the notebook must be able to fail.** A choice is code the reader can see and change. A claim is an `assert`, a displayed output, or a sentence computed from the data. Anything else is marked `UNVERIFIED`.

## What the skill asks

- **Three cells per decision, in order.** The evidence that decided it (with its output kept), a short rationale naming the alternatives, and the code that applies the choice with every chosen value visible. A one-number check is a one-line `assert` in the cell that depends on it.
- **One thing per cell.** A check, a load, a transform, a table, a figure each get their own cell, checks before the load that depends on them, so any one can be re-run or fixed alone.
- **Code lives in cells by default.** A helper moves to a `.py` module only when its body, signature, and docstring name nothing from this project, every analytical input is an argument with no default, and it would run unchanged on a toy input from another project. Analytical constants stay in cells. Research helpers carry one-line docstrings and no data-validation guards.
- **Claims that can fail.** A claim about the data is an `assert`, a displayed output, or a sentence generated from the variables that hold the numbers. Anything the notebook does not establish that way is marked `UNVERIFIED`. A cell with no output establishes nothing.
- **A short table of the thoughts that move choices out of the notebook**, and what to do instead.

[SKILL.md](SKILL.md) is the skill. [references/module-boundary.md](references/module-boundary.md) is loaded only when the agent is about to write a `.py` helper; it shows the module boundary drawn wrong and right and lists what a research helper leaves out.

## What labnote is not

These are guardrails for maintainers. They are not in SKILL.md, because instructions about what not to do pull the behavior into the model's context.

- **Not for chat answers or unrelated code files.** It governs the notebook and the `.py` written for it.
- **Not reproducibility infrastructure.** No required seeds, lockfiles, or environment capture. Traceability within the notebook is the bar.
- **Not a fixed inspection ritual.** No mandatory shape, dtypes, describe, head, nulls litany. A check that informs no decision is clutter.
- **Not a ban on `.py` modules.** Project-free mechanism may live in a module and be imported. What may not leave the notebook is a choice about this data.

## Installation

### Claude Code

Clone into Claude Code's skills directory:

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/saraya209/labnote.git ~/.claude/skills/labnote
```

### Also trigger it with `/showwork`

For a personal skill the slash command is the **directory name**. To expose `/showwork` as well, symlink the same clone; a second clone will drift out of date:

```bash
ln -s ~/.claude/skills/labnote ~/.claude/skills/showwork
```

Natural-language triggers ("show your work", "make this notebook auditable", "research mode") auto-activate the skill through its description.

### OpenCode

```bash
mkdir -p ~/.config/opencode/skill
git clone https://github.com/saraya209/labnote.git ~/.config/opencode/skill/labnote
```

## Usage

Invoke it when the agent is about to build or edit a notebook you will want to audit:

```
/labnote
```

Or ask in words: "make this notebook auditable," "show your work," "research mode."

## Design notes

The skill body is about 720 words and follows the shape that skill authors have measured to work: a positive recipe for what the output is (three cells per decision), an observable predicate for the one branching decision (does this function leave the notebook?), and a rationalization table read at the moment the model is about to slip. Explanatory prose was cut; the arguments it carried now sit in the table rows. Detail that only some runs need lives in `references/`, loaded on demand. The frontmatter uses only fields in the Agent Skills specification, so the skill packages for any host.

## Version history

- **2.0.0**: Rewritten in short form around one principle: everything in the notebook must be able to fail. Body cut from about 1,600 to about 700 words. Decisions are stated as a three-cell recipe; code placement as a three-condition predicate; the reasoning that used to be prose is a rationalization table. The four-tag vocabulary and `AUDIT` snapshots are replaced by a single rule: a claim is an `assert`, a displayed output, or computed text, or it is marked `UNVERIFIED`. The module-boundary example and the research-helper rules moved to `references/module-boundary.md`. Description rewritten third person and trigger-first, including the two moments the old skill missed: moving code to a `.py` helper and deleting exploration. Model-agnostic wording. Frontmatter limited to specification fields: `when_to_use` folded into `description`, `version` moved under `metadata`, `compatibility` dropped. Scope guardrails moved from SKILL.md to this README.
- **1.1.0**: Strengthened the audit-trail contract: decision-relevant evidence stays; consequential choices appear beside their evidence and application; tags apply to individual claims; reusable mechanism may live in `.py` while notebook-specific choices stay visible.
- **1.0.0**: Initial release. Scoped labnote to Jupyter notebooks, retained exploratory evidence, required adjacent rationale for analytical choices, and introduced `AUDIT` comments plus `VERIFIED`/`LIKELY`/`UNVERIFIED`/`FAILED` tags.

## License

MIT. See [LICENSE](LICENSE).
