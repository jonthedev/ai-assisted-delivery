# Lesson: z.ai quick start

- Source: https://docs.z.ai/guides/overview/quick-start.md
- Date: 2026-12-17
- Status: read

## Key ideas

- The platform offers several calling methods for model calls: **HTTP API**, **Python SDK**, **Java SDK**, and **OpenAI-compatible** (use the OpenAI SDK pointed at Z.ai). All of them are for when **your own code is the client**.
- When Zed is configured with a provider key + models, Zed makes the HTTP calls itself — the calling-method choice belongs to whoever writes the client code. You only hand over a key.
- Different editors/agents (Zed, Cursor, Claude Code) each own their own plumbing; switching harnesses never confronts you with this choice.

## Mental model

- **AI as author vs AI as component** — the distinction that matters:
  - *Author:* an agent writes code, decisions, designs for you. The generated app never calls the model at runtime — the AI's job ends when the code is written.
  - *Component:* your code calls the model at runtime. Now you choose the calling method, manage the key, and own the failure modes.
- Litmus test: delete the API key. If the thing still works, you were just coding. If it breaks, you've integrated the model.
- Component-side concerns, when that day comes: pick an OpenAI-compatible shape or gateway so the provider stays swappable; token spend per feature; latency budgets; rate limits and provider outages degrade features gracefully; PII discipline — prompts are payloads, redact or log IDs, never raw personal data; log every model call with structured logging (which feature, which model, duration, tokens, errors).
- The structured-logging habits from the observability track are exactly the foundation for operating AI-integrated systems.

## Settings that worked

- Zed configured with the z.ai provider API key + models set in Zed settings. Calling method: HTTP API, made by Zed on my behalf — Zed is the client.

## Questions / follow-ups

- (none — stage 1 closed)
