# Lesson: Provider dialects — why the z.ai key works with an "OpenAI endpoint"

- Source: synthesis — questions raised while reading https://docs.z.ai/devpack/notice/api-key-management.md
- Date: 2026-12-17
- Status: read

## Key ideas

- "OpenAI-compatible" is a **wire dialect**, not a relationship with OpenAI. OpenAI's Chat Completions shape (messages array + model string + Bearer key) became the industry lingua franca, so most providers (Z.ai, DeepSeek, Groq, Mistral, local Ollama) expose endpoints speaking that exact grammar at their own URLs.
- The entire integration surface is a triple: **base URL + API key + model name**. Nothing else changes when you swap providers.
- The key is authorization; the shape is grammar. A z.ai key "works with the OpenAI endpoint" = same socket shape, different wall.
- Providers speak multiple dialects to match what popular tools already speak:
  - OpenAI shape: `/api/paas/v4` (standard) and `/api/coding/paas/v4` (coding plan) → Cursor, Zed, Cline, most editors
  - Anthropic Messages shape: `/api/anthropic` → exists so Claude Code, which speaks Anthropic's API, can run GLM — no partnership needed
- Docs are lopsided by demand, not symmetry: z.ai documents the tools its marketing targets (Cursor, Claude Code, Cline); Zed documents the providers its users bring (z.ai is in Zed's provider list). The "missing" guide for a pairing lives on one side or the other — the convention makes per-pairing guides optional.
- Procedure for any future pairing: what dialects the tool speaks ∩ what shapes the provider offers = your options.

## Mental model

- Zed's built-in "Z.ai provider" = a pre-baked dialect config (right base URL + shape already chosen) — which is why nothing had to be picked manually.
- Symmetry with the overview note: ACP external agents swap the **harness**; OpenAI-compatible providers swap the **brain**. Both ends of the pipeline are replaceable without touching the other.

## Settings that worked

- Zed → built-in Z.ai provider + `jdev-online` key (coding plan). Under the hood: OpenAI-compatible shape; billing follows the key type, not the endpoint.

## Questions / follow-ups

- Which endpoint does Zed's z.ai provider actually hit for plan keys (coding vs standard)? Likely the coding endpoint for plan keys — verify against https://zed.dev/docs/ai/llm-providers.md when finishing stage 2.
