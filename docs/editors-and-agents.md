# Editors & agents

Where the agentic work actually runs. One section per tool — the current one
stays filled in, the others wait in case I switch back.

Entry convention: ☐ not used yet · ✅ used, with tool + date.

---

## Zed — current

Official index: <https://zed.dev/docs/llms.txt> · AI section: <https://zed.dev/docs/ai/overview>

Zed's AI docs are organized around three areas: **Agents** (how agentic work
runs), **Model access** (how Zed connects to models), **Features** (which
workflow you use).

### Agent paths

| Path | Doc | Notes | My notes |
|---|---|---|---|
| ☐ Zed Agent | <https://zed.dev/docs/ai/zed-agent.md> | Native agent — built-in tools, profiles, skills, instructions, MCP | |
| ☐ External Agents (ACP) | <https://zed.dev/docs/ai/external-agents.md> | Agents as their own process (Claude, Codex, OpenCode, Copilot, Cursor, Pi) | |
| ☐ Terminal Threads | <https://zed.dev/docs/ai/terminal-threads.md> | Agent CLIs/TUIs in terminal-backed threads | |
| ☐ Parallel Agents | <https://zed.dev/docs/ai/parallel-agents.md> | Concurrent threads, Git worktree isolation | |

### Configuration

| Topic | Doc | My notes |
|---|---|---|
| ☐ Agent Panel | <https://zed.dev/docs/ai/agent-panel.md> | |
| ☐ Profiles | <https://zed.dev/docs/ai/agent-profiles.md> | |
| ☐ Tools + permissions | <https://zed.dev/docs/ai/tools.md> · <https://zed.dev/docs/ai/tool-permissions.md> | |
| ☐ Sandboxing | <https://zed.dev/docs/ai/sandboxing.md> | |
| ☐ Instructions | <https://zed.dev/docs/ai/instructions.md> | Reads `AGENTS.md` automatically |
| ☐ Skills | <https://zed.dev/docs/ai/skills.md> | |
| ☐ MCP | <https://zed.dev/docs/ai/mcp.md> | See also [mcp.md](mcp.md) |

### Model access + features

| Topic | Doc | My notes |
|---|---|---|
| ☐ LLM Providers | <https://zed.dev/docs/ai/llm-providers.md> | Hosted / API / subscription / gateway / local |
| ☐ API access (OpenAI-compatible endpoints) | <https://zed.dev/docs/ai/use-api-access.md> | The route for z.ai → see [models.md](models.md) |
| ☐ Local models (Ollama, llama.cpp, LM Studio) | <https://zed.dev/docs/ai/use-a-local-model.md> | |
| ☐ Inline Assistant | <https://zed.dev/docs/ai/inline-assistant.md> | |
| ☐ Edit Prediction | <https://zed.dev/docs/ai/edit-prediction.md> | |

---

## Cursor / Grok Build — backup

Docs: <https://docs.cursor.com/> — note: as of Dec 2026 this serves the Grok
Build agent docs (Agents Window, Plan Mode, Rules, Skills, MCP). Structure to
fill in if I switch back:

- ☐ Rules (project + user rules)
- ☐ Skills
- ☐ MCP
- ☐ Models & pricing

---

## Claude Code — backup

Docs: <https://code.claude.com/docs/en/overview> · index:
<https://code.claude.com/docs/llms.txt>

Runs in terminal, VS Code, JetBrains, desktop app, and web — same engine, same
repo files across surfaces. Structure to fill in if I switch:

- ☐ `CLAUDE.md` instructions (reads an existing `AGENTS.md` in its place — same file serves both tools)
- ☐ Skills (`/review-pr`-style packaged workflows)
- ☐ Hooks (shell commands before/after actions)
- ☐ Auto memory
- ☐ MCP
- ☐ Model setup (Anthropic subscription or third-party providers)
