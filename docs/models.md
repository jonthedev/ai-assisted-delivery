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

The API is OpenAI compatible. Point an OpenAI client at `https://api.z.ai/api/paas/v4/` (standard keys) and keep the rest of your code — see https://docs.z.ai/guides/develop/openai/python.md. Coding Plan keys use the dedicated coding endpoint per the devpack quick start: https://docs.z.ai/devpack/quick-start.md

Useful capability docs: function calling, structured output, context caching, thinking mode. All linked from the index.

Connecting it to an editor:

- Zed, through API access with an OpenAI compatible endpoint: https://zed.dev/docs/ai/use-api-access.md
- Claude Code supports third party providers: https://code.claude.com/docs/en/overview

One thing to know: since October 16, 2026, standard API keys and Coding Plan keys are managed separately. Check which key you are holding before debugging billing.

### Coding Plan mechanics (verified 2026-12-22 against the devpack overview)

- Credit math: usage = (input × input multiplier + cached × cached multiplier + output × output multiplier) / 10,000.
- Current multipliers (input / cached / output): GLM-5.4 = 4.6 / 1.1 / 16 · GLM-5.3 = 6.9 / 1.7 / 24 · GLM-5.3-Flash = 1.15 / 0.28 / 4. Flash's rate was halved for the Nov 24 – Dec 24 promo and reverts to 2.3 / 0.56 / 8 afterward — re-verify at apply time.
- Practical: Flash burns ~4× fewer credits per token than 5.4 during the promo (~9× on the USD price list) — default daily driver; escalate to 5.4 for heavy multi-file reasoning.
- Plans (Lite / Pro / Max) carry a 5-hour credit bucket (2,000 / 12,000 / 28,000 — refreshed 5h after consumption) plus weekly credits (10,000 / 60,000 / 140,000 — reset every 7 days).
- Off-peak discount: 50% credit rate outside Mon–Fri 14:00–18:00 UTC+8 — i.e. before 07:00 and after 11:00 Amsterdam time, and all weekend.
- Limited-time (Nov 24 – Dec 24): GLM-5.3-Flash usage charged at 50% of the original quota rate.
- MCP calls: Web Search, Web Reader, and Zread cost calls × 1.2 output multiplier.
- Forced thinking: GLM-5.4 / 5.3 / 5.3-Flash error out if `thinking.type` is set to `disabled`; `reasoning_effort` only accepts `max` / `high` / `low` on these models. https://docs.z.ai/guides/capabilities/thinking.md

Sources: https://docs.z.ai/devpack/overview.md · https://docs.z.ai/guides/overview/pricing.md · https://docs.z.ai/guides/capabilities/thinking.md — verified 2026-12-22.

## The BYOK stack

Three keys, three roles: agent work on the flat-rate plan, escalation pay-as-you-go, autocomplete cheap or local.

| Role | Provider | Model | Why |
|---|---|---|---|
| Primary agent & chat (~85%) | z.ai Coding Plan | GLM-5.4 / GLM-5.3-Flash | Flat rate, already wired into Zed, zero local load |
| Escalation — hard debugging & architecture (~15%) | OpenRouter (pay-as-you-go) | Claude / GPT / Gemini | One key, many frontier models; only when z.ai hits a wall |
| Tab autocomplete (FIM) | Mistral Codestral or Ollama (local) | Codestral / `qwen2.5-coder:1.5b` | Codestral is EU-hosted (NL/EU GDPR) and a native Zed edit-prediction provider; Ollama is offline and free |

Notes:

- GDPR routing: OpenRouter is a US intermediary. Fine for own projects; for client-confidential work prefer EU-hosted models or direct provider agreements.
- Codestral is a first-class Zed edit-prediction provider (`"provider": "codestral"`, key from the Codestral console). Ollama works locally with FIM-trained coder models. Edit predictions can also be disabled per language or glob — useful to keep them off in a language being learned. https://zed.dev/docs/ai/edit-prediction.md
- Codestral/Ollama FIM also avoids needing Zed's paid plan for the default Zeta provider (see the doc's pricing section).
- Independent model benchmarks (quality, speed, price across providers): https://artificialanalysis.ai/ — a useful guide, but always verify with your own usage.

## Wiring it into Zed (reference — apply only when keys exist)

The escalation and offline models are additive: the working z.ai agent setup stays untouched, so no agent default override belongs here. Keys are entered through Zed's UI, never in this file.

```json
{
  "language_models": {
    "openrouter": {
      "api_url": "https://openrouter.ai/api/v1",
      "available_models": [
        {
          "name": "anthropic/claude-sonnet-4.6",
          "display_name": "OpenRouter: Claude Sonnet (Escalation)",
          "max_tokens": 200000
        },
        {
          "name": "openai/gpt-5.4",
          "display_name": "OpenRouter: GPT-5.4 (Architecture)",
          "max_tokens": 200000
        }
      ]
    },
    "ollama": {
      "api_url": "http://localhost:11434",
      "available_models": [
        {
          "name": "qwen2.5-coder:3b",
          "display_name": "Ollama Local (Offline / NDA)",
          "max_tokens": 32768
        }
      ]
    }
  },
  "edit_predictions": {
    "provider": "codestral"
  }
}
```

- OpenRouter's base must include `/api/v1`; bare domains fail.
- The Codestral key is entered via Settings Editor → Edit Predictions → Configure Providers.
- OpenRouter model names change — verify against https://openrouter.ai/models when applying.
- Verify provider key names (`openrouter`, `ollama`) against the Zed docs for your installed version before applying.

## Other providers

| Provider | Docs |
|---|---|
| Anthropic | https://docs.anthropic.com/ |
| OpenAI | https://platform.openai.com/docs/ |
| Ollama (local) | https://ollama.com/ |
| Qwen (local) | https://qwen.readthedocs.io/ |
| OpenRouter | https://openrouter.ai/docs |
| Mistral | https://docs.mistral.ai/ |
