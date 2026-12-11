# Models

The model layer — providers, endpoints, pricing, and which model I use for
what. Tools in the editor change; this file tracks what's actually powering
them.

Entry convention: ☐ not used yet · ✅ used, with tool + date.

---

## z.ai (GLM) — current

Official index: <https://docs.z.ai/llms.txt>

### Models

| Model | Doc | From the docs | My notes |
|---|---|---|---|
| ☐ GLM-5.4 | <https://docs.z.ai/guides/llm/glm-5.4.md> | Flagship | |
| ☐ GLM-5.3 | <https://docs.z.ai/guides/llm/glm-5.3.md> | | |
| ☐ GLM-5.2 | <https://docs.z.ai/guides/llm/glm-5.2.md> | | |
| ☐ GLM-5.3-Flash / FlashX | <https://docs.z.ai/guides/vlm/glm-5.3-flash.md> | Multimodal / visual programming | |

### GLM Coding Plan

| Topic | Doc | My notes |
|---|---|---|
| ☐ Overview | <https://docs.z.ai/devpack/overview.md> | Monthly plan, 20+ compatible agent tools |
| ☐ Quick start | <https://docs.z.ai/devpack/quick-start.md> | |
| ☐ Switching models | <https://docs.z.ai/devpack/latest-model.md> | |
| ☐ API key management | <https://docs.z.ai/devpack/notice/api-key-management.md> | Since Oct 16, 2026: standard API keys and Coding Plan keys are **separate** — know which one you're holding |
| ☐ Best practices (prompts, plans, skills, workflows) | <https://docs.z.ai/devpack/resources/best-practice.md> | |

### API

| Topic | Doc | My notes |
|---|---|---|
| ☐ Quick start | <https://docs.z.ai/guides/overview/quick-start.md> | |
| ☐ Pricing | <https://docs.z.ai/guides/overview/pricing.md> | |
| ☐ HTTP API | <https://docs.z.ai/guides/develop/http/introduction.md> | Endpoint: `https://api.z.ai/api/paas/v4/chat/completions` |
| ☐ OpenAI SDK compatibility | <https://docs.z.ai/guides/develop/openai/python.md> | Swap `base_url` → z.ai, keep the OpenAI client |
| ☐ Function calling | <https://docs.z.ai/guides/capabilities/function-calling.md> | |
| ☐ Structured output | <https://docs.z.ai/guides/capabilities/struct-output.md> | |
| ☐ Context caching | <https://docs.z.ai/guides/capabilities/cache.md> | |
| ☐ Rate limits | <https://docs.z.ai/api-reference/rate-limit.md> | |

### Wiring into an editor

- Zed: "Use API Access" covers OpenAI-compatible endpoints — <https://zed.dev/docs/ai/use-api-access.md>
- Claude Code: supports third-party providers — <https://code.claude.com/docs/en/overview>

---

## Other providers — backup

| Provider | Docs | My notes |
|---|---|---|
| ☐ Anthropic (Claude) | <https://docs.anthropic.com/> | |
| ☐ OpenAI | <https://platform.openai.com/docs/> | |
| ☐ Local: Ollama | <https://ollama.com/> | |
| ☐ Local: Qwen | <https://qwen.readthedocs.io/> | |

---

## The model matrix

Which model for which task. Fill in as I settle preferences — this is the
output of the whole file.

| Task | Model | Provider | Why | Gate/result |
|---|---|---|---|---|
| _(first entry goes here)_ | | | | |
