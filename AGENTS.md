# AGENTS.md

Guidance for AI coding agents (Claude Code, Codex, Warp, etc.) working in this repository.

## What this repo is

**Labnote**, a **Claude Code / OpenCode skill** scoped to one situation: Claude building or editing a **Jupyter notebook** (`.ipynb`). It makes the notebook auditable. The problem it solves: when Claude writes a notebook it can work the decisions out invisibly (which columns, features, model, hyperparameters) and write only the final clean cells, which look as if it just knew the answers. The rule it enforces: **the notebook is the audit trail.** Decision-relevant evidence stays in the notebook, consequential choices appear beside their rationale and application, claims are tagged according to their support, and reusable modules may compute without hiding notebook-specific choices.

This is NOT about chat answers and NOT about ordinary code files — only the notebook artifact. Don't let edits generalize it back into "analytical claims everywhere"; that scope creep was deliberately removed.

Implemented entirely as Markdown. The runtime artifact is `SKILL.md`: the agent reads its YAML frontmatter (metadata + allowed tools) followed by the instruction body. There is no build step and no code to run.

## Key files

- `SKILL.md` — the skill itself. YAML frontmatter (`name`, `version`, `description`, `when_to_use`, `license`, `compatibility`, `allowed-tools`), then the problem statement, scope, core requirements, the `AUDIT` snapshot format, and the "what labnote is not" guardrails. **This is the source of truth.**
- `README.md` — for humans: the problem, core requirements, what a trail looks like, scope, installation, usage, and version history.

## The maintenance contract

`SKILL.md` and `README.md` must stay in sync. When you change behavior or content:

- **Core requirements:** decision-relevant evidence stays in the notebook; consequential choices appear beside their evidence; tags apply at the claim level; reusable mechanism may be imported without hiding notebook-specific choices. Keep the README summary aligned when any requirement changes.
- **The invariant:** *the notebook is the audit trail* — evidence for consequential choices lives in notebook cells or a permitted compact `AUDIT` snapshot, the rationale and application are nearby, and unchecked claims are `UNVERIFIED`. Do not replace notebook evidence with links to external reports.
- **`AUDIT` tradeoff:** a snapshot is allowed only for a small deterministic check that was actually run. It is static and must be rerun after relevant upstream changes. Comparisons, distributions, plots, sweeps, and central evidence remain live cells with outputs.
- **Mechanism boundary:** long, repeated, or involved code may live in `.py`, including plotting functions and transformations organized into subfunctions. Judge behavior, signature, and call site rather than length or name. Notebook-specific analytical choices must be explicit arguments in cells; a task-specific pipeline that chooses them is prohibited.
- **Epistemic tags:** apply `VERIFIED`, `LIKELY`, `UNVERIFIED`, and `FAILED` at the claim level. `FAILED` preserves a tested candidate assumption only when its contradiction explains a later decision; a claim that was not checked or reproduced is `UNVERIFIED`. A displayed number does not verify a causal interpretation, and one tag must not cover a paragraph with mixed support.
- **Scope discipline:** labnote is ONLY for Jupyter notebooks Claude builds. Not chat answers, not ordinary code files. It imposes no fixed inspection ritual and no reproducibility infrastructure (seeds, lockfiles, env capture). Keep it that way — the value is a readable audit trail in the notebook without ceremony. Don't let it drift into a mandatory checklist or a general "cite your claims everywhere" rule.
- **The `UNVERIFIED` / `AUDIT` tokens are load-bearing.** They let a future lint pass locate unchecked claims and compact snapshots. Grep can find these tokens but cannot establish snapshot freshness. Don't replace them with free-form prose.
- **Version:** `SKILL.md` frontmatter has a `version:` field and `README.md` has a "Version History" section. Bump both together.

## Invocation note

For a personal or project skill, the slash command comes from the **directory name** (`labnote/`), not the frontmatter `name:` field. To also expose `/showwork`, install a second entry (a symlink to this directory, or a thin command file) at the user/project location — that is an install-time step, outside this repo. Natural-language triggers ("show your work", "make this notebook auditable", "research mode") are handled by the `when_to_use` keywords for auto-invocation.

## Editing SKILL.md

- Preserve valid YAML frontmatter (formatting and indentation).
- The body below the frontmatter is the product. Edit it like a careful instruction document, not code.
