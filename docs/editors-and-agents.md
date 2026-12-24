# Editors and agents

Where the agentic work actually runs. One section per tool, so switching tools never loses the notes.

## Zed

Official docs: https://zed.dev/docs/ai/overview
Full index: https://zed.dev/docs/llms.txt

The AI docs cover three areas: agents (how agentic work runs), model access (how Zed connects to models), and features (the workflows you use).

| Topic | Doc | What it is |
|---|---|---|
| AI overview | https://zed.dev/docs/ai/overview.md | The map of everything below |
| Quick start | https://zed.dev/docs/ai/quick-start.md | Setup paths in order |
| Zed Agent | https://zed.dev/docs/ai/zed-agent.md | The native agent, with built-in tools, profiles, skills, instructions and MCP |
| External Agents | https://zed.dev/docs/ai/external-agents.md | Agents that run as their own process, like Claude, Codex, OpenCode, Copilot, Cursor and Pi |
| Terminal Threads | https://zed.dev/docs/ai/terminal-threads.md | Agent CLIs and TUIs running in a terminal thread |
| Parallel Agents | https://zed.dev/docs/ai/parallel-agents.md | Several threads at once, isolated with Git worktrees |
| Agent Panel | https://zed.dev/docs/ai/agent-panel.md | Prompting, adding context, reviewing changes |
| Profiles | https://zed.dev/docs/ai/agent-profiles.md | Which model and which tools are available per profile |
| Tools and permissions | https://zed.dev/docs/ai/tools.md | Built-in tools and what the agent may do without asking |
| Sandboxing | https://zed.dev/docs/ai/sandboxing.md | OS level restrictions on tool calls |
| Instructions | https://zed.dev/docs/ai/instructions.md | Always on instructions. Zed reads AGENTS.md automatically |
| Skills | https://zed.dev/docs/ai/skills.md | Reusable on demand files for specialized tasks |
| MCP | https://zed.dev/docs/ai/mcp.md | External tools and data through MCP servers |
| LLM Providers | https://zed.dev/docs/ai/llm-providers.md | Hosted models, API keys, subscriptions, gateways, local models |
| API access | https://zed.dev/docs/ai/use-api-access.md | OpenAI compatible endpoints. This is the route for z.ai |
| Local models | https://zed.dev/docs/ai/use-a-local-model.md | Ollama, llama.cpp, LM Studio |
| Inline Assistant | https://zed.dev/docs/ai/inline-assistant.md | Transform a selection in place |
| Edit Prediction | https://zed.dev/docs/ai/edit-prediction.md | Completions while you type |

### Zed profiles: the two-agent delivery loop

The profiles in settings.json implement the delivery model as configuration. Two profiles, two capabilities:

| Profile | Model | Tools | Role |
|---|---|---|---|
| Architect | GLM-5.3, thinking on | Read-only: read_file, grep, find_path, list_directory, diagnostics, fetch, skill | Plans features, reviews diffs, explains code. Cannot touch anything |
| Builder | GLM-5.3 Flash, thinking off | Write: edit_file, write_file, create_directory, move_path, copy_path, delete_path, plus terminal | Implements against AGENTS.md. Terminal runs with per-command confirmation |

The loop per feature:

```mermaid
graph LR
    P["Architect thread<br/>plan and review"] --> H["You decide<br/>and record"]
    H --> B["Builder thread<br/>implement"]
    B --> CI["CI gate<br/>lint, typecheck, tests, build"]
    CI -->|green| H2["You review<br/>and merge"]
    CI -.->|red| B
```

Why two profiles instead of one do-everything agent: capability matches intent. The read-only agent physically cannot drift, and the Builder's destructive reach is fenced by per-command prompts plus branch protection on main. Threads keep their own histories: a long-lived Architect thread accumulates real knowledge of the codebase. Start a fresh one when context degrades, and the AGENTS.md re-grounds it automatically.

**Thread naming:** the 🔨 Builder 🟢 thread implements; the 📐 Architect 🔵 thread plans and reviews. The emoji prefix tells you which lane a thread is in at a glance.

## Cursor

Docs: https://docs.cursor.com/

As of December 2026 these docs cover the Grok Build agent, including its Agents Window, Plan Mode, Rules, Skills and MCP support.

## Claude Code

Docs: https://code.claude.com/docs/en/overview
Full index: https://code.claude.com/docs/llms.txt

Claude Code runs in the terminal, VS Code, JetBrains, a desktop app and the web, and every surface reads the same repo files. Things worth reading there:

- CLAUDE.md instructions. If a repo already has AGENTS.md, Claude Code reads that instead, so one rules file works in both tools
- Skills, packaged workflows like a review or deploy command
- Hooks, shell commands that run before or after actions
- Auto memory, learnings saved across sessions
- MCP connectors
- Model setup, Anthropic subscription or third party providers
