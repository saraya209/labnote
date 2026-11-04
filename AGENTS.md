# AGENTS.md

Guidance for AI coding agents working in this repository.

## What this repo is

**Labnote**, an Agent Skill for one situation: a coding agent building or editing a **Jupyter notebook** (`.ipynb`). It makes the notebook auditable. The principle it enforces: **everything in the notebook must be able to fail.** Every consequential choice shows its evidence, its rationale, and the code that applies it, in that order, in cells. Code leaves the notebook only when it is project-free mechanism. A claim about the data is an `assert`, a displayed output, or computed text, or it carries a tag naming why it is not established (`Assumption:`, `Interpretation:`, `Pending:`).

There is no build step and no code to run. The runtime artifact is `SKILL.md` plus `references/`.

## Key files

- `SKILL.md`: the skill. YAML frontmatter, then a body of about 1,550 words: principle and the clause that lets the agent depart from a rule with a stated reason, the question first and last, the method statement per analysis, what counts as a decision, the three-cell recipe, the code-placement predicate with pointers to the references, the claims rule with three tags, the closing gate, and a rationalization table. **Source of truth.**
- `references/module-boundary.md`: loaded on demand when the agent is about to write a `.py` helper or to read an input another notebook or script produced. The wrong/right example, the offshoring shapes, the research-helper rules, and how to restate upstream decisions.
- `references/method-cell.md`: loaded before the first method statement in a notebook. A technique-only method line against a full one, and a second with no uncertainty step; the labelled parts are one shape, not a template. Keep its examples in domains unrelated to any project the skill was tested on, and in more than one kind of analysis.
- `references/heavy-steps.md`: loaded on demand when a step is too costly to repeat on every run. Where it lives, the record it leaves, what establishes its file, and how the closing gate treats it.
- `README.md`: for humans. The problem, what the skill asks, the "what labnote is not" guardrails, installation, design notes, version history.

## The maintenance contract

`SKILL.md`, `references/`, and `README.md` stay in sync. When you change behavior:

- **The invariant.** Every decision is visible in notebook cells: tested, as evidence, rationale, and application in that order; untested, as a named constant with `Assumption:` beside it. The notebook states its question and answers it; each computed result a finding or the answer rests on has a method statement a reader in the field could critique. A `.py` module holds only mechanism that names nothing from this project and takes every value as an argument; what it computes is stated with the calling analysis. Unchecked claims carry one of the three kind tags. A heavy step's saved output is established by its record, displayed and checked where it is read, never by rerunning the step. Do not replace notebook evidence with links to external reports or with docstrings.
- **The form.** The body is a positive recipe (what a reader must be able to find, with the shapes as defaults), a clause letting the agent depart from any rule when it says why in a cell, the question stated first and answered last, what a method statement lets the reader find with one test for when it is needed (does a finding or the answer rest on this computed result?), one test for what counts as a decision (would another reasonable value change a reported number or figure?), the one-thing-per-cell rule, one observable predicate (does this function leave the notebook?), a one-sentence pointer for heavy steps, the claims rule, a closing gate of observable checks, and a table of rationalizations with the counter to each, each row backed by a failure seen in use. Prefer stating the outcome a reader needs over adding a rule to close a loophole; a rule added for one observed failure belongs in a table row or not at all. Arguments belong in table rows, not in explanatory prose. No section about what the skill is not; those guardrails live in README.md. Keep the body short: every sentence earns its place, and ties go to the shorter phrasing. Move anything only some runs need into `references/`, linked one level deep with a sentence saying when to read it.
- **Wording.** Present tense, describing the finished notebook as a positive recipe; second person where the model acts. Say what the output is; state a prohibition only when it cannot be phrased positively. No model or vendor names in `SKILL.md` or `references/`; write "the model" or "you". No em dashes.
- **Frontmatter.** Only fields in the Agent Skills specification: `name`, `description`, `license`, `metadata`, `allowed-tools`. No `when_to_use`, no top-level `version`, no `compatibility`; unknown fields make packaging fail on other hosts. The description is third person, trigger-first, under 1,024 characters, and names the moments the skill exists to catch (moving code to a helper, deleting exploration). Do not summarize the skill's procedure in the description.
- **The three tags are load-bearing.** `Assumption:`, `Interpretation:`, and `Pending:` let a lint pass locate claims the notebook does not establish and say what would resolve each. They name the kind of gap, never a confidence level. Do not replace them with prose, and do not add a confidence tag: a grade the model applies to every claim carries no information, which is why `VERIFIED`, `LIKELY`, `FAILED`, and `AUDIT` were retired. The single `UNVERIFIED` was split because it read as alarm on deliberate choices and gave the reader no next step. Widening what a tag covers without changing its token is a minor version.
- **Version.** `metadata.version` in `SKILL.md` and the version history in `README.md` move together. A change to the tag vocabulary is a major version, because lint and downstream glossaries depend on the tokens.

## Testing a behavior change

Before tagging a release that changes behavior, read the skill with fresh eyes: spawn reviewers with no authoring context for overfit, coherence, and proportionality. Then run the new skill once, in a fresh session, on one realistic prompt aimed at the behavior the change bets on, and read the notebook it produces. Real use is the main test: defects seen while applying the skill to a project drive the next revision. Do not judge the skill from the session that wrote it.

## Invocation note

For a personal or project skill the slash command comes from the **directory name**, not the frontmatter `name`. To also expose `/showwork`, symlink this directory at the install location; a second clone drifts out of date. That is an install-time step, outside this repo.
