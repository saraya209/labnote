# Labnote

An AI agent may inspect data, try several methods, and rule out explanations
before writing a Jupyter notebook. If only the final analysis makes it into
the notebook, a reader cannot see what was checked or why one approach was
chosen over another.

Labnote is a skill for AI agents that build or edit research Jupyter notebooks.
It asks the agent to keep relevant inspections, show how choices were made,
and leave intermediate results visible. The notebook should be a record
someone can inspect and continue, not just a presentation of the answer.

## Use it

Once installed, include **Use labnote** in your prompt.

## Install

Choose **one** of these options.

1. **Ask your AI agent to install it (easiest).**

   Copy and paste this into your agent:

   > Install the Labnote skill from https://github.com/saraya209/labnote for the AI tool I am using. Ask me whether to install it for this project or for all my projects, then put it in the appropriate skills folder.

2. **Copy it into one project.**

   Download [SKILL.md](SKILL.md) the file into the folder below, relative to your project's main
   (root) folder. Create any missing folders.

   | Tool | Folder inside your project |
   |---|---|
   | Codex or OpenCode | `.agents/skills/labnote/` |
   | Claude Code | `.claude/skills/labnote/` |

3. **Copy it into your skills folder for all projects.**

   Download [SKILL.md](SKILL.md) the file into the folder
   below. Create any missing folders. `~` means your home folder, such as
   `C:\Users\YourName` on Windows.

   | Tool | Folder in your home directory |
   |---|---|
   | Codex or OpenCode | `~/.agents/skills/labnote/` |
   | Claude Code | `~/.claude/skills/labnote/` |

## See it in action

In the [side-by-side comparison](examples/delivery-review/README.md), two
agents analyze the same shipping records and reach the same answer. The
Labnote notebook fully meets three of the skill's four principles; the
baseline partly meets all four. The Labnote notebook:

- ✅ follows the investigation in the order it happened, instead of opening
  with the answer;
- ✅ says why each check was made;
- ✅ puts each choice beside its evidence;
- ✅ says when it uses a standard method without comparing alternatives;
- ✅ shows each inspection before the step that uses it.

The example also notes where its analysis falls short.

Both notebooks have saved outputs you can inspect without installing anything.

## License

MIT. See [LICENSE](LICENSE).
