# AI assisted delivery

A collection of links and notes on AI assisted software development. The tools change often, so the files are organized by what you want to do, not by brand.

**Start here:** [AGENTS-TEMPLATE.md](AGENTS-TEMPLATE.md) — a copy-paste AGENTS.md starter for new projects, with ready-made scenarios in [templates/](templates/) (SaaS web app, API service, frontend app).

## Creating an AGENTS.md for a new application

1. **Pick the closest scenario** in [templates/](templates/) and copy it to the project root as `AGENTS.md`. Nothing fits? Assemble one from [AGENTS-TEMPLATE.md](AGENTS-TEMPLATE.md).
2. **Fill the brackets** — the one-liner, real commands, stack specifics. Agents run commands verbatim; nothing guessed.
3. **Delete what doesn't apply.** For example: a pure API drops the frontend section, and an internal tool may relax the compliance language.
4. **Let the project rewrite the file.** Every decision that generalizes — the ORM, the error envelope, the deploy flow — replaces or narrows a generic rule. If it lives only in conversation, it's lost by the next thread.
5. **Keep mechanical style in tooling.** If a linter, formatter, or CI job can check a rule, it doesn't belong in the file.
6. **Promote scars upstream.** When a rule exists because something broke, decide: project-specific stays in the project; universal goes back into AGENTS-TEMPLATE.md so the next project inherits it.

| File | Covers |
|---|---|
| [editors-and-agents.md](docs/editors-and-agents.md) | Where the agent runs: Zed, Cursor, Claude Code |
| [models.md](docs/models.md) | Models and providers: z.ai GLM, Anthropic, OpenAI, local models |
| [rules-and-skills.md](docs/rules-and-skills.md) | Instruction files, rules, skills, and profiles |
| [mcp.md](docs/mcp.md) | Connecting agents to external tools with MCP |
| [learning-path.md](docs/learning-path.md) | A reading order through the docs |

Official doc indexes, kept fresh by the vendors themselves:

- Zed: https://zed.dev/docs/llms.txt
- Claude Code: https://code.claude.com/docs/llms.txt
- z.ai: https://docs.z.ai/llms.txt
- Cursor: https://docs.cursor.com/

---

Jonathan Kaonga — Product & Full-Stack Engineering: from UI to cloud.
[j-dev.online](https://j-dev.online), [GitHub profile](https://github.com/jonthedev)
