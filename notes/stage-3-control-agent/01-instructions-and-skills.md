# Lesson: Instructions and skills — controlling the agent's output

- Source: conversation + https://zed.dev/docs/ai/instructions.md (doc itself still to read properly)
- Date: 2026-12-17
- Status: in progress

## Key ideas

- Where agent instructions live in Zed — three layers:
  1. **Global** — `~/.config/zed/AGENTS.md`: personal defaults for every thread, every project. Example: prose rules (no em-dashes or `--`, no semicolons in prose, skip LLM-tell vocabulary like "delve" / "leverage").
  2. **Project** — `.zed/rules/*.md` or the repo's `AGENTS.md`: scoped to one repo. This is where a directory-style rules doc belongs (e.g. the Vue.js best-practices rule from cursor.directory-style sites).
  3. **Skills** — `SKILL.md` folders with name + description, loaded on demand when the agent judges them relevant. For long material that shouldn't eat context in every session.
- Sizing rule: small + always-relevant → project rules file; long + only-sometimes-relevant → skill.
- Placement test for where a rule goes:
  - True about **me** (style tics, tone, prose rules) → global `~/.config/zed/AGENTS.md`
  - True about **this repo** (stack, layout, conventions, and the **verify commands** — how to run tests/lint/build, so the agent can self-check) → root `AGENTS.md`
  - True about **this folder only** (a monorepo sub-project that diverges) → nested `AGENTS.md`
- Highest-value line in a project AGENTS.md: the verify commands — loud failures require the agent to know how to run them.
- Directory sites (cursor.directory, grok-build.directory): entries are just markdown prompts — tool-agnostic, paste-able into Zed rules files verbatim. No Zed-specific directory exists (AGENTS.md portability + smaller rule-sharing culture make one unnecessary).
- Division of labor:
  - Formatters/linters enforce mechanics **mechanically** — Prettier/Biome win over instructions for code style; don't duplicate formatter rules in instructions.
  - Instructions shape agent **judgment** for what can't be linted — including prose deliverables (CVs, website copy): no formatter exists for prose, so instructions are the only enforcement.
  - Mechanical fallback for prose: post-check the output (scan for banned characters) before shipping.
- Escalation ladder when a rule keeps getting violated: restate it in the thread prompt → move to project rules → post-check the output.
- Harness vs model tie-in: the harness *delivers* instructions into context; compliance is **model-side** and probabilistic. Better models follow style rules more consistently; weaker ones slip.
- Why "grok"? Heinlein's coined verb (to understand deeply) → hacker culture → Musk's xAI chatbot → agent tooling. Directory sites spawn per-tool in the cursor.directory mold.

## Mental model

- Global `AGENTS.md` = personal constitution. Root project `AGENTS.md` = house rules + how to verify work. Nested `AGENTS.md` = wing-specific rules (monorepos only). Skills = reference manuals pulled off the shelf when needed.

## Settings that worked

- (to be filled when wiring up `~/.config/zed/AGENTS.md`)

## Questions / follow-ups

- ~~Read instructions.md properly~~ done 2026-12-17 — layering confirmed. Remaining: wire up `~/.config/zed/AGENTS.md` and record its final contents under Settings that worked.
