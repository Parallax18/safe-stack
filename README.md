# Skills

A collection of skill files that exist to ensure that building software is safe, clean, maintainable, secure, and the builder maintains control and a mental map of the work. Listed as a resource on [getdrella.com](https://getdrella.com).

Each skill lives in its own folder under `skills/` and follows the open
[Agent Skills](https://agentskills.io) format: a `SKILL.md` file with YAML
frontmatter (`name`, `description`) and the instructions the agent follows.

## Skills

| Skill | What it does |
| --- | --- |
| [ai-project-auditor](skills/ai-project-auditor/SKILL.md) | Runs a rigorous, evidence-based audit of a software project and writes a structured report with a prioritized issue register and roadmap. |
| [code-shape](skills/code-shape/SKILL.md) | Keeps code clean as it is written: one identifier per concept, guard clauses, never swallowing errors, a slop pass before calling a change done. |
| [serious-change-process](skills/serious-change-process/SKILL.md) | The full process for money, auth, user data, database, feature or refactor work: design document, map of the current code, a deep grill that checks the owner's mental model, explicit approval, failing test first, decision log. |

## How to use

These skills are plain Markdown (`SKILL.md` files). They work with any AI coding agent that supports
the open Agent Skills format, including Claude Code, OpenCode and Codex. No scripts, no dependencies,
no lock-in — read and edit them.

**1. Pick a skill.** Each folder under `skills/` works on its own:

- `ai-project-auditor` — run a rigorous, evidence-based audit of a software project before you rely on it.
- `code-shape` — keep code clean as it is written: one identifier per concept, guard clauses, no swallowed errors, a slop pass before a change is called done.
- `serious-change-process` — for money, auth, user data, database, feature or refactor work: design document, map of the current code, a deep grill that checks you can trace the flow yourself, explicit approval, failing test first, decision log.

**2. Install it.** Copy or symlink the skill folder into your agent's skills directory:

- Claude Code: `~/.claude/skills/<skill-name>/`
- OpenCode: `~/.config/opencode/skills/<skill-name>/` (or `.opencode/skills/` inside a project)
- Codex: `~/.codex/skills/<skill-name>/`

**3. Use it.** Your agent reads each skill's description and loads it when the task matches — or call
it by name: *"Use `serious-change-process` before we touch the payments code."*

Works with Claude Code, OpenCode, Codex and any agent that reads `SKILL.md` files. Ideal for solo
builders and small teams using AI coding agents who want safer, cleaner, more maintainable software —
and to stay in control of what gets built.
