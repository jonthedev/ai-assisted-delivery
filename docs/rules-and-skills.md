# Rules & skills

How the agent behaves: instruction/rules files, skills, and profiles — the same
concepts exist in every tool under different names. This file maps them and
keeps a ledger of what I've actually written.

Entry convention: ☐ not used yet · ✅ used, with tool + date.

---

## The concept map

| Concept | Zed | Claude Code | Cursor / Grok Build |
|---|---|---|---|
| Always-on rules file | `AGENTS.md` via [Instructions](https://zed.dev/docs/ai/instructions.md) | [`CLAUDE.md`](https://code.claude.com/docs/en/overview), reads `AGENTS.md` in its place | [Rules](https://docs.cursor.com/) |
| On-demand packaged workflows | [Skills](https://zed.dev/docs/ai/skills.md) | Skills (`/review-pr`-style) | Skills |
| Tool/model permissions per mode | [Profiles](https://zed.dev/docs/ai/agent-profiles.md) | Permission modes + settings | Permissions |
| Shell commands on events | — | Hooks | Hooks |

The portable play: write rules once in `AGENTS.md` — Zed reads it natively and
Claude Code falls back to it. One file, two tools.

## Reference docs

- Zed instructions: <https://zed.dev/docs/ai/instructions.md>
- Zed skills: <https://zed.dev/docs/ai/skills.md>
- Zed profiles: <https://zed.dev/docs/ai/agent-profiles.md>
- Claude Code overview (CLAUDE.md, skills, hooks, memory): <https://code.claude.com/docs/en/overview>
- z.ai best practices for coding agents (prompts, plans, skills, workflows): <https://docs.z.ai/devpack/resources/best-practice.md>
- Cursor rules/skills/MCP: <https://docs.cursor.com/>

## Ledger — rules/skills I've actually written

Format per entry:

```
### <name> — <tool, date>
Where it lives:
What it does:
Why (the problem it prevents):
Snippet:
Result:
```

_(first entry goes below)_
