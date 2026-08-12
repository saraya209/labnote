# AGENTS.md

Guidance for AI coding agents (Claude Code, Codex, Warp, etc.) working in this repository.

## What this repo is

**Labnote**, a **Claude Code / OpenCode skill** scoped to one situation: Claude building or editing a **Jupyter notebook** (`.ipynb`). It makes the notebook auditable. The problem it solves: when Claude writes a notebook it works the decisions out invisibly (which columns, features, model, hyperparameters) and writes only the final clean cells, which look as if it just knew the answers — the inspection, ablations, and sweeps that drove those choices are never shown as cells, so the user can't audit how Claude got there. The rule it enforces: **the notebook is the audit trail.** Exploratory cells and their outputs stay, every non-obvious decision is justified by an adjacent cell or markdown note, and unchecked claims are marked `UNVERIFIED`.

This is NOT about chat answers and NOT about ordinary code files — only the notebook artifact. Don't let edits generalize it back into "analytical claims everywhere"; that scope creep was deliberately removed.

Implemented entirely as Markdown. The runtime artifact is `SKILL.md`: the agent reads its YAML frontmatter (metadata + allowed tools) followed by the instruction body. There is no build step and no code to run.

## Key files

- `SKILL.md` — the skill itself. YAML frontmatter (`name`, `version`, `description`, `when_to_use`, `license`, `compatibility`, `allowed-tools`), then the problem statement, scope, the five rules, the `AUDIT` comment-block format, epistemic tags, and the "what labnote is not" guardrails. **This is the source of truth.**
- `README.md` — for humans: the problem, the five rules, what a trail looks like, scope, installation, usage, and version history.

## The maintenance contract

`SKILL.md` and `README.md` must stay in sync. When you change behavior or content:

- **Rules:** the skill defines **five numbered rules** (keep the exploratory cells + outputs; justify each decision with an adjacent cell; why-this-not-that in markdown; mark unchecked claims; naive before clever). If you add, remove, or renumber any, update the README rules table and every cross-reference in the same change. Keep numbering stable unless you are deliberately renumbering.
- **The invariant:** *the notebook is the audit trail* — exploratory cells and outputs stay, decisions are justified by adjacent cells, unchecked claims are `UNVERIFIED`. The evidence lives in notebook **cells**, not in links to external reports. Don't reintroduce the "inline for analysis / linked for production" split — that was an earlier over-generalization, deliberately removed.
- **Scope discipline:** labnote is ONLY for Jupyter notebooks Claude builds. Not chat answers, not ordinary code files. It imposes no fixed inspection ritual and no reproducibility infrastructure (seeds, lockfiles, env capture). Keep it that way — the value is a readable audit trail in the notebook without ceremony. Don't let it drift into a mandatory checklist or a general "cite your claims everywhere" rule.
- **The `UNVERIFIED` / `AUDIT` tokens are load-bearing.** They exist so a notebook's trail can be grep-checked by a future lint pass. Don't replace them with free-form prose.
- **Version:** `SKILL.md` frontmatter has a `version:` field and `README.md` has a "Version History" section. Bump both together.

## Invocation note

For a personal or project skill, the slash command comes from the **directory name** (`labnote/`), not the frontmatter `name:` field. To also expose `/showwork`, install a second entry (a symlink to this directory, or a thin command file) at the user/project location — that is an install-time step, outside this repo. Natural-language triggers ("show your work", "make this notebook auditable", "research mode") are handled by the `when_to_use` keywords for auto-invocation.

## Editing SKILL.md

- Preserve valid YAML frontmatter (formatting and indentation).
- The body below the frontmatter is the product. Edit it like a careful instruction document, not code.
