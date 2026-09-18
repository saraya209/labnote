# AGENTS.md

Guidance for AI coding agents working in this repository.

## What this repo is

**Labnote**, an Agent Skill for one situation: a coding agent building or editing a **Jupyter notebook** (`.ipynb`). It makes the notebook auditable. The principle it enforces: **everything in the notebook must be able to fail.** Every consequential choice shows its evidence, its rationale, and the code that applies it, in that order, in cells. Code leaves the notebook only when it is project-free mechanism. A claim about the data is an `assert`, a displayed output, or computed text, or it is marked `UNVERIFIED`.

There is no build step and no code to run. The runtime artifact is `SKILL.md` plus `references/`.

## Key files

- `SKILL.md`: the skill. YAML frontmatter, then a body of about 720 words: principle, the three-cell recipe for a decision, the code-placement predicate, the claims rule, and a rationalization table. **Source of truth.**
- `references/module-boundary.md`: loaded on demand when the agent is about to write a `.py` helper. The wrong/right example, the offshoring shapes, and the research-helper rules.
- `README.md`: for humans. The problem, what the skill asks, the "what labnote is not" guardrails, installation, design notes, version history.

## The maintenance contract

`SKILL.md`, `references/`, and `README.md` stay in sync. When you change behavior:

- **The invariant.** Evidence, rationale, and application for each consequential choice live in notebook cells, in order. A `.py` module holds only mechanism that names nothing from this project and takes every analytical input as an argument. Unchecked claims are `UNVERIFIED`. Do not replace notebook evidence with links to external reports or with docstrings.
- **The form.** The body is a positive recipe (what the output is), the one-thing-per-cell rule, one observable predicate (does this function leave the notebook?), the claims rule, and a table of rationalizations with the counter to each. Arguments belong in table rows, not in explanatory prose. No section about what the skill is not; those guardrails live in README.md. Keep the body under about 800 words; move anything only some runs need into `references/`, linked one level deep with a sentence saying when to read it.
- **Wording.** Imperative, second person, present tense. Say what to do; state a prohibition only when it cannot be phrased positively. No model or vendor names in `SKILL.md` or `references/`; write "the model" or "you". No em dashes.
- **Frontmatter.** Only fields in the Agent Skills specification: `name`, `description`, `license`, `metadata`, `allowed-tools`. No `when_to_use`, no top-level `version`, no `compatibility`; unknown fields make packaging fail on other hosts. The description is third person, trigger-first, under 1,024 characters, and names the moments the skill exists to catch (moving code to a helper, deleting exploration). Do not summarize the skill's procedure in the description.
- **The `UNVERIFIED` token is load-bearing.** It lets a lint pass locate claims the notebook does not establish. Do not replace it with prose, and do not add sibling tags: a label the model applies to every claim carries no information, which is why the earlier `VERIFIED`, `LIKELY`, `FAILED`, and `AUDIT` tokens were retired.
- **Version.** `metadata.version` in `SKILL.md` and the version history in `README.md` move together.

## Testing a behavior change

Before shipping a change to `SKILL.md` that is meant to change what the agent does, run at least three realistic notebook prompts in fresh sessions, each with the old skill, the new skill, and no skill, and compare where the code and the rationale landed. A prompt in a project that already has a shared helper module is the useful pressure case: the natural move is to add to it. Authoring context masks gaps, so do not judge the skill from the session that wrote it.

## Invocation note

For a personal or project skill the slash command comes from the **directory name**, not the frontmatter `name`. To also expose `/showwork`, symlink this directory at the install location; a second clone drifts out of date. That is an install-time step, outside this repo.
