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

Labnote's rule: **everything in the notebook must be able to fail.** A choice is code the reader can see and change. A claim is an `assert`, a displayed output, or a sentence computed from the data. Anything else carries a tag naming why it is not established: `Assumption:`, `Interpretation:`, or `Pending:`.

## What the skill asks

- **Three cells per tested decision, in order.** The evidence that decided it (with its output kept), a short rationale naming the alternatives, and the code that applies it through a constant named once above its first use. A decision is a choice that would change a reported number or figure. A decision not tested is a named constant with `Assumption:` beside it; a setting (seed, repeats, plot limits) is a named constant and nothing more.
- **One thing per cell.** A check, a load, a transform, a table, a figure each get their own cell, so any one can be re-run or fixed alone.
- **Heavy steps run once.** A step too costly to repeat on every run lives apart from the analysis, in its own notebook or in a cell that skips when its file exists, and records when it ran and from which inputs. The cells that read the file display and check that record. Running the step again is not a check.
- **Code lives in cells by default.** A helper moves to a `.py` module only when it names nothing from this project, every value is an argument with no default, and it would run unchanged on a toy input from another project. Research helpers carry one-line docstrings and no data-validation guards.
- **Asserts state preconditions; findings are displayed.** An `assert` states what must hold before the cells below run. A finding is a displayed output or a sentence computed from the variables that hold the numbers. What the notebook does not establish carries one of three tags: `Assumption:` (taken as given), `Interpretation:` (a reading the data do not test), `Pending:` (waits on data or a run).
- **One rerun before handing back.** Top to bottom, in place, so outputs are fresh and execution counts run in order, with each computed sentence read against its output. When editing, the rules apply to the cells changed and to the cells below that depend on them.
- **Descriptive names.** Code, columns, files, labels, and text name each thing by what it is or how it was made; abbreviations only where the field already uses them.
- **A short table of the thoughts that move choices out of the notebook or leave it stale**, and what to do instead.

[SKILL.md](SKILL.md) is the skill. [references/module-boundary.md](references/module-boundary.md) is loaded when the agent is about to write a `.py` helper or to read an input another notebook or script produced; it shows the module boundary drawn wrong and right, lists what a research helper leaves out, and says how to restate upstream decisions. [references/heavy-steps.md](references/heavy-steps.md) is loaded when a step is too costly to repeat on every run; it says where the step lives, what record it leaves, what establishes its file, and how the closing gate treats it.

## What labnote is not

These are guardrails for maintainers. They are not in SKILL.md, because instructions about what not to do pull the behavior into the model's context.

- **Not for chat answers or unrelated code files.** It governs the notebook and the `.py` written for it.
- **Not reproducibility infrastructure.** No required seeds, lockfiles, or environment capture. Traceability within the notebook is the bar.
- **Not a fixed inspection ritual.** No mandatory shape, dtypes, describe, head, nulls litany. A check that informs no decision is clutter.
- **Not a ban on `.py` modules.** Project-free mechanism may live in a module and be imported. What may not leave the notebook is a choice about this data.
- **Not a ritual per constant.** Operational constants (seeds, repeats, sample sizes, plot limits) are named and left alone. Evidence goes to the choices that move a reported number.
- **Not a reason to re-run expensive steps.** A file on disk with its producing code visible is established. The rerun before handing back covers the cells that read it, not the step that made it.
- **Not generated.** The agent authors the `.ipynb` directly. Cells generated from a script put the choices in the script, where the reader is not looking.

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

### Optional: techbrief

If the techbrief skill is installed next to labnote, the notebook's sentences follow its sentence rules: name the thing and the number, say it once, no hedging without a test behind it. Labnote works without it.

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

The skill body is about 1,100 words and follows the shape that skill authors have measured to work: a positive recipe for what the output is (three cells per decision), an observable predicate for the one branching decision (does this function leave the notebook?), and a rationalization table read at the moment the model is about to slip. Explanatory prose was cut; the arguments it carried now sit in the table rows. Detail that only some runs need lives in `references/`, loaded on demand. The frontmatter uses only fields in the Agent Skills specification, so the skill packages for any host.

## Version history

- **3.3.0**: The description scopes the skill to research notebooks, whose results someone will rely on, and leaves out documentation, tutorial, and demo notebooks.
- **3.2.0**: When the `techbrief` skill is installed, sentences in markdown cells and computed text follow its sentence rules. Its document-shape rules do not apply, because answer-first layout and claim headings would put typed findings above their evidence; the claims rule still decides what backs each sentence.
- **3.1.0**: Names say what a thing is or how it was made, in code, columns, files, labels, and text; abbreviations only where the field already uses them, with a table row for the thought that letters are shorter. The heavy-step rule moved to `references/heavy-steps.md`, loaded only when such a step exists, leaving one sentence and a table row in the body. The decision bullets and the code-placement section were shortened; the body is about 1,100 words.
- **3.0.0**: `UNVERIFIED` split into three kind tags, `Assumption:`, `Interpretation:`, and `Pending:`, each naming what would resolve it; confidence grades stay retired. A decision is a choice that would change a reported number or figure; a tested decision gets the three cells, an untested one is a named constant with `Assumption:` beside it, and a setting (seed, repeats, plot limits) is a named constant and nothing more. Asserts state preconditions; findings are displayed or computed. Each value is named once above its first use. Heavy steps run apart from the analysis and record when they ran and from which inputs; the reading cells display and check that record. A closing gate: the notebook has run top to bottom in place. When editing, the rules apply to the cells changed and those below that depend on them. Table rows for quick looks, settings, editing an executed notebook, and rerunning a heavy step. The module-boundary reference covers inputs produced by another notebook.
- **2.0.0**: Rewritten in short form around one principle: everything in the notebook must be able to fail. Body cut from about 1,600 to about 700 words. Decisions are stated as a three-cell recipe; code placement as a three-condition predicate; the reasoning that used to be prose is a rationalization table. The four-tag vocabulary and `AUDIT` snapshots are replaced by a single rule: a claim is an `assert`, a displayed output, or computed text, or it is marked `UNVERIFIED`. The module-boundary example and the research-helper rules moved to `references/module-boundary.md`. Description rewritten third person and trigger-first, including the two moments the old skill missed: moving code to a `.py` helper and deleting exploration. Model-agnostic wording. Frontmatter limited to specification fields: `when_to_use` folded into `description`, `version` moved under `metadata`, `compatibility` dropped. Scope guardrails moved from SKILL.md to this README.
- **1.1.0**: Strengthened the audit-trail contract: decision-relevant evidence stays; consequential choices appear beside their evidence and application; tags apply to individual claims; reusable mechanism may live in `.py` while notebook-specific choices stay visible.
- **1.0.0**: Initial release. Scoped labnote to Jupyter notebooks, retained exploratory evidence, required adjacent rationale for analytical choices, and introduced `AUDIT` comments plus `VERIFIED`/`LIKELY`/`UNVERIFIED`/`FAILED` tags.

## License

MIT. See [LICENSE](LICENSE).
