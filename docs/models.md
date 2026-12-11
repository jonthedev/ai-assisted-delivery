# Models

The model layer: providers, endpoints, pricing, and the plans that tie a model to your editor.

## z.ai (GLM)

Official docs: https://docs.z.ai/
Full index: https://docs.z.ai/llms.txt

| Topic | Doc |
|---|---|
| Models | https://docs.z.ai/guides/llm/glm-5.4.md (GLM-5.4 flagship), https://docs.z.ai/guides/llm/glm-5.3.md, https://docs.z.ai/guides/llm/glm-5.2.md, https://docs.z.ai/guides/vlm/glm-5.3-flash.md (GLM-5.3 Flash and FlashX, multimodal) |
| Migrating to GLM-5.4 | https://docs.z.ai/guides/overview/migrate-to-glm-new.md |
| GLM Coding Plan overview | https://docs.z.ai/devpack/overview.md |
| Coding Plan quick start | https://docs.z.ai/devpack/quick-start.md |
| Switching models on the plan | https://docs.z.ai/devpack/latest-model.md |
| API key management | https://docs.z.ai/devpack/notice/api-key-management.md |
| Pricing | https://docs.z.ai/guides/overview/pricing.md |
| Rate limits | https://docs.z.ai/api-reference/rate-limit.md |

The API is OpenAI compatible. Point an OpenAI client at the z.ai base URL and keep the rest of your code. See https://docs.z.ai/guides/develop/openai/python.md

Useful capability docs: function calling, structured output, context caching, thinking mode. All linked from the index.

Connecting it to an editor:

- Zed, through API access with an OpenAI compatible endpoint: https://zed.dev/docs/ai/use-api-access.md
- Claude Code supports third party providers: https://code.claude.com/docs/en/overview

One thing to know: since October 16, 2026, standard API keys and Coding Plan keys are managed separately. Check which key you are holding before debugging billing.

## Other providers

| Provider | Docs |
|---|---|
| Anthropic | https://docs.anthropic.com/ |
| OpenAI | https://platform.openai.com/docs/ |
| Ollama (local) | https://ollama.com/ |
| Qwen (local) | https://qwen.readthedocs.io/ |
