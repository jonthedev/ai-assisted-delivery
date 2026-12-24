# AI assisted delivery

A collection of links and notes on AI assisted software development. The tools change often, so the files are organized by what you want to do, not by brand.

## Why this exists

`AGENTS.md` files and skills are **written-down ways of working** that your agent follows automatically. A good process makes work faster because decisions are made once, and keeps quality consistent because they apply the same way every time. When something breaks, the lesson becomes a rule that every future session follows — so the same mistake doesn't happen twice. The process sets the minimum standard; your judgment decides how far above it you go.

**Start here:** [AGENTS-GUIDE.md](AGENTS-GUIDE.md) — how to assemble an AGENTS.md for a new project, with ready-made scenarios in [templates/](templates/) (full-stack web app, API service, frontend app).

Or skip the browser and pull a scenario straight into a new project root:

```sh
curl -fsSL https://raw.githubusercontent.com/jonthedev/ai-assisted-delivery/main/templates/full-stack-web-app.md -o AGENTS.md    # Full-stack web app
curl -fsSL https://raw.githubusercontent.com/jonthedev/ai-assisted-delivery/main/templates/api-service.md -o AGENTS.md    # API service
curl -fsSL https://raw.githubusercontent.com/jonthedev/ai-assisted-delivery/main/templates/frontend-app.md -o AGENTS.md   # Frontend app
```

## Creating an AGENTS.md for a new application

1. **Pick the closest scenario** in [templates/](templates/) and copy it to the project root as `AGENTS.md`. Nothing fits? Assemble one using [AGENTS-GUIDE.md](AGENTS-GUIDE.md).
2. **Fill the brackets** — the one-liner, real commands, stack specifics. Agents run commands verbatim; nothing guessed.
3. **Delete what doesn't apply.** For example: a pure API drops the frontend section, and an internal tool may relax the compliance language.
4. **Record decisions in the file.** Anything settled in conversation that will matter later gets written into the project's AGENTS.md. 
For example: building a CRM and settling on an ORM? The generic placeholder becomes "use Drizzle for all DB access, migrations via `pnpm db:migrate`". 
Adding an API integration? The correct base URL goes in the file too. Conversation doesn't carry over between threads; the file does.
5. **Keep mechanical style in tooling, and keep the file lean.** If a linter, formatter, or CI job can check a rule, it doesn't belong in the file. Every line here is loaded into every agent session, so shorter is better.
6. **Turn mistakes into rules.** When a rule exists because something broke, decide: project-specific stays in the project; universal goes back into AGENTS-GUIDE.md and the templates so the next project inherits it.

## How work lands

Feature branches (`feat/<name>`, `fix/<name>`) PR into `dev`, the integration branch, and `dev` merges into `main` when a release ships. Docs-only changes PR straight into `main`. Full strategy: the Git & branching section in [AGENTS-GUIDE.md](AGENTS-GUIDE.md).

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

Feed these to your agent when working with that vendor's tooling — live docs beat training recall for anything fast-moving.

---

Jonathan Kaonga — Product & Full-Stack Engineering: from UI to cloud.
[j-dev.online](https://j-dev.online), [GitHub profile](https://github.com/jonthedev)
