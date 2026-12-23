# MCP

The Model Context Protocol connects agents to external tools and data. The same server works across tools — but each agent has its own config dialect, so the JSON wrapper differs: OpenCode uses `mcp.servers`, Zed uses `context_servers`, Claude Code uses `mcpServers`.

## Setup docs per tool

- MCP standard: https://modelcontextprotocol.io/
- Zed: https://zed.dev/docs/ai/mcp.md
- Claude Code: https://code.claude.com/docs/en/overview
- Cursor: https://docs.cursor.com/

## z.ai official MCP servers

| Server | Doc |
|---|---|
| Web Search | https://docs.z.ai/devpack/mcp/search-mcp-server.md |
| Web Reader | https://docs.z.ai/devpack/mcp/reader-mcp-server.md |
| Vision | https://docs.z.ai/devpack/mcp/vision-mcp-server.md |
| Zread | https://docs.z.ai/devpack/mcp/zread-mcp-server.md |

### Verified setup (2026-12-23)

- **Web Search** — connected in OpenCode: `type: remote`, url `https://api.z.ai/api/mcp/web_search_prime/mcp`, header `Authorization: Bearer <Coding Plan key>` (key created under the plan page; a bare key without the `Bearer ` prefix fails auth). Server indicator green.
- **Context7** — connected keyless in OpenCode: `https://mcp.context7.com/mcp`. Live library docs on demand; also available as a one-click Zed extension.
- **Zed caveat:** z.ai's MCP endpoint replies to POSTs with SSE streams and negotiates protocol 2024-11-05 — Zed's client times out on it as of this date, on both the `/mcp` and `/sse` variants. Until that changes, web search lives in OpenCode; retest after a Zed update. z.ai's official client tabs don't list Zed — the generic "Other MCP Clients" config is the applicable one.
- **Lite quota:** ~100 shared MCP calls/month (Web Search + Web Reader + Zread); Vision draws from the 5-hour prompt pool. MCP calls cost 1.2× output multiplier.

Sources: https://docs.z.ai/devpack/mcp/search-mcp-server.md · https://docs.z.ai/devpack/overview.md · https://zed.dev/docs/ai/mcp.md — verified 2026-12-23.
