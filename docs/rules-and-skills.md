# Rules and skills

How the agent behaves. Every tool has the same concepts under different names.

## The concept map

| Concept | Zed | Claude Code | Cursor |
|---|---|---|---|
| Always on rules file | AGENTS.md, loaded through Instructions | CLAUDE.md, and it reads AGENTS.md in its place | Rules |
| Packaged workflows | Skills | Skills | Skills |
| Model and tool permissions per mode | Profiles | Permission modes and settings | Permissions |
| Shell commands on events | n/a | Hooks | Hooks |

The portable play: write your rules once in AGENTS.md. Zed reads it natively and Claude Code falls back to it, so one file serves both tools. A fill-in starting point lives in [AGENTS-TEMPLATE.md](../AGENTS-TEMPLATE.md). Zed also layers a personal instructions file on top (`~/.config/zed/AGENTS.md`); the project file wins on conflict.

## Reference docs

- Zed instructions: https://zed.dev/docs/ai/instructions.md
- Zed skills: https://zed.dev/docs/ai/skills.md
- Zed profiles: https://zed.dev/docs/ai/agent-profiles.md
- Claude Code overview, covers CLAUDE.md, skills, hooks and memory: https://code.claude.com/docs/en/overview
- z.ai best practices for coding agents, on prompts, plans, skills and workflows: https://docs.z.ai/devpack/resources/best-practice.md
- Cursor rules, skills and MCP: https://docs.cursor.com/
