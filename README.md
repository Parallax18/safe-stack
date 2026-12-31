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

## Using a skill

Copy (or symlink) a skill folder into your agent's skills directory, for example:

- Claude Code: `~/.claude/skills/<skill-name>/`
- OpenCode: `~/.config/opencode/skills/<skill-name>/` (or `.opencode/skills/` in a project)
- Codex: `~/.codex/skills/<skill-name>/`

Then ask the agent to use it, or let it load automatically from the description.
