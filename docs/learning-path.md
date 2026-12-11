# Learning path — order of attack

Tool-agnostic stages. The current tool is Zed + z.ai; the same stages apply
whenever I switch — only the links change.

Each stage ends with a note written into the cheatsheets. Reading without a
note doesn't count.

## Stage 1 — orient (current tools)

- [ ] Zed AI overview — <https://zed.dev/docs/ai/overview.md> (agents / model access / features map)
- [ ] Zed AI quick start — <https://zed.dev/docs/ai/quick-start.md>
- [ ] z.ai quick start — <https://docs.z.ai/guides/overview/quick-start.md>
- [ ] Write: chosen agent path + model route → [editors-and-agents.md](editors-and-agents.md)

## Stage 2 — the join (editor ↔ model)

- [ ] Zed API access / OpenAI-compatible endpoints — <https://zed.dev/docs/ai/use-api-access.md>
- [ ] GLM Coding Plan overview + quick start — <https://docs.z.ai/devpack/overview.md> · <https://docs.z.ai/devpack/quick-start.md>
- [ ] API key management (two separate key types since Oct 2026) — <https://docs.z.ai/devpack/notice/api-key-management.md>
- [ ] Do: wire the endpoint into Zed → write exact settings + gotchas into [models.md](models.md)

## Stage 3 — control the agent

- [ ] Instructions (AGENTS.md wiring) — <https://zed.dev/docs/ai/instructions.md>
- [ ] Profiles — <https://zed.dev/docs/ai/agent-profiles.md>
- [ ] Tool permissions + sandboxing — <https://zed.dev/docs/ai/tool-permissions.md> · <https://zed.dev/docs/ai/sandboxing.md>
- [ ] Do: one read-only profile, one write profile → ledger in [rules-and-skills.md](rules-and-skills.md)

## Stage 4 — extend

- [ ] Skills — <https://zed.dev/docs/ai/skills.md>
- [ ] MCP — <https://zed.dev/docs/ai/mcp.md> + z.ai servers table in [mcp.md](mcp.md)
- [ ] Do: one MCP server + one skill → ledger entries

## Stage 5 — go deeper

- [ ] Function calling + structured output — <https://docs.z.ai/guides/capabilities/function-calling.md> · <https://docs.z.ai/guides/capabilities/struct-output.md>
- [ ] Context caching — <https://docs.z.ai/guides/capabilities/cache.md>
- [ ] Parallel agents + worktrees — <https://zed.dev/docs/ai/parallel-agents.md>
- [ ] Pricing + rate limits — <https://docs.z.ai/guides/overview/pricing.md> · <https://docs.z.ai/api-reference/rate-limit.md>

## Switch-day checklist (when the tool changes)

1. Copy the stage-3 decisions (rules/profiles) to the new tool's format — start
   at the concept map in [rules-and-skills.md](rules-and-skills.md).
2. Re-wire the model: new endpoint config → [models.md](models.md).
3. Re-attach MCP servers → [mcp.md](mcp.md).
4. Stamp every surviving ✅ entry with the new tool + date.
