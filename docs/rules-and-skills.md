# Rules and skills

How the agent behaves. Every tool has the same concepts under different names.

## The concept map

| Concept | Zed | Claude Code | Cursor |
|---|---|---|---|
| Always on rules file | AGENTS.md, loaded through Instructions | CLAUDE.md, and it reads AGENTS.md in its place | Rules |
| Packaged workflows | Skills | Skills | Skills |
| Model and tool permissions per mode | Profiles | Permission modes and settings | Permissions |
| Shell commands on events | n/a | Hooks | Hooks |

The portable play: write your rules once in AGENTS.md. Zed reads it natively and Claude Code falls back to it, so one file serves both tools. A fill-in starting point lives in [AGENTS-GUIDE.md](../AGENTS-GUIDE.md). Zed also layers a personal instructions file on top (`~/.config/zed/AGENTS.md`); the project file wins on conflict.

## Vetting skills before installing

A skill is prompt content your agent will execute. Treat installing one like installing a dependency from an unknown registry, because that is what it is.

The ecosystem scar that wrote this section: in December 2026, malicious copies of popular skills appeared on skills.sh under the same names as the legitimate skills, with a payload that stole browser credentials on Windows. Vercel pulled the sources, added an unscanned-skill banner, and noted that some malicious skills had *passed* security audits without being flagged. Name and audit badge are not safety.

The checks, in order:

1. **Install by full source, never by name.** `npx skills add mattpocock/skills` is verifiable; "install the domain modeling skill" is how typosquats win.
2. **Read the SKILL.md before installing.** It is prompt content your agent auto-loads. If it contains instructions to fetch remote resources, run network calls, or touch files outside the project, that is a red flag.
3. **Audit status is a hint, not clearance.** Check the registry's audits page, but audited skills were missed in the December incident.
4. **Maintained and recent.** Last commit, open issues, install count on the listing.
5. **Scoped to one thing.** A skill claiming to do everything backend is a context dump, not a skill.
6. **Does not contradict AGENTS.md.** The rules file wins on conflict; a skill that fights it gets skipped or rewritten.

## Reference docs

- Zed instructions: https://zed.dev/docs/ai/instructions.md
- Zed skills: https://zed.dev/docs/ai/skills.md
- Zed profiles: https://zed.dev/docs/ai/agent-profiles.md
- Claude Code overview, covers CLAUDE.md, skills, hooks and memory: https://code.claude.com/docs/en/overview
- z.ai best practices for coding agents, on prompts, plans, skills and workflows: https://docs.z.ai/devpack/resources/best-practice.md
- Cursor rules, skills and MCP: https://docs.cursor.com/
