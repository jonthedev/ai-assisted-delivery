# Lesson: Wire the z.ai endpoint into Zed

- Source: https://zed.dev/docs/ai/use-api-access.md
- Date: 2026-12-21
- Status: done — setup in daily use

## Key ideas

- Three layers, three jobs: z.ai serves the model behind an API; the API key only authenticates Zed to that provider; Zed's agent harness gathers context and does the work. Swapping provider changes the brain, not the agent.
- The z.ai API is OpenAI compatible — an OpenAI-style client pointed at the z.ai base URL, no code changes (see docs/models.md).
- Since October 16, 2026, standard API keys and Coding Plan keys are managed separately. Debug billing against the key type you are actually holding.

## Mental model

Provider (z.ai) → key (authentication) → model (the brain) → Zed harness (the agent). The key unlocks the provider; the harness is unchanged.

## Settings that worked

- Provider configured in Zed settings as: <fill in>
- Base URL: <fill in — from the z.ai OpenAI compatibility docs>
- Key type: <standard or Coding Plan>
- Model IDs as they appear in the Zed model selector: <fill in>

## Questions / follow-ups

- Do Coding Plan rate limits differ per model? (rate-limit link in docs/models.md)
