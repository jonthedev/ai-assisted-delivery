# Lesson: Zed AI overview

- Source: https://zed.dev/docs/ai/overview.md
- Date: 2026-12-16
- Status: in progress

## Key ideas

- Three layers, three different jobs:
  1. **Provider** — Z.ai. Serves models behind an API. The API key is only authentication so Zed can send requests to Z.ai's servers.
  2. **Model** — e.g. GLM. The actual "brain": text in, text out. This is the part that reasons.
  3. **Agent** — Zed's AI harness. Gathers context from the codebase, sends prompts to the model, parses tool-use requests (read/edit files, run terminal commands, search), applies results, and loops until the task is done.
- The model alone cannot do work — it only generates text. The *agent-ness* (tools, file edits, iteration) lives in the harness.
- The same model can feel brilliant in one agent setup and mediocre in another: harness quality matters as much as brain quality.
- Providers are swappable: point Zed at Anthropic, OpenAI, or a local model and the agent behavior stays identical — only the brain changes. This is why the docs separate "model access" from "agents".

## Mental model

You/task → Zed agent harness (context + tools + loop) → GLM model (the brain), with the codebase/terminal on the side as the environment the harness operates on.

## Settings that worked

- Zed configured with the Z.ai provider API key.

## Questions / follow-ups

- Which Zed features are harness-side vs model-side? — answered: quick start won't say it; it's a routing page (names the features, never labels the divide). Rule: **the model only emits text — including tool-call requests — so anything that turns text into action, or constrains it, is harness.**
  - Harness: the agent loop itself, built-in tools (read/edit/search/terminal), Agent Profiles, Tool Permissions (the approve/deny prompts), Skills + Instructions (context injected into prompts), MCP, Agent Panel/threads UI, provider routing (Zed-hosted / API key / subscription / gateway / local), Edit Prediction, Inline Assistant, git commit generation.
  - Model: reasoning, code knowledge, tool-*choice* quality (which tool, what arguments, when to stop), instruction-following, tone.
  - Symmetry worth noting: ACP External Agents swap the *harness* the same way LLM providers swap the *brain* — both ends of the pipeline are replaceable.
