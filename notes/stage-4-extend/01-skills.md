# Lesson: Skills — on-demand instruction packages

- Source: https://zed.dev/docs/ai/skills.md + https://www.skills.sh/
- Date: 2026-12-22
- Status: read

## Key ideas

- A skill = folder + `SKILL.md` (metadata: name + description, plus the instruction body). The agent sees a catalog of installed skills and loads one **on demand** when the task matches — or I invoke it directly with a slash command.
- This is the on-demand half of the sizing rule (stage 3, note 01): small + always-relevant → rules file; long + only-sometimes-relevant → skill. Skills cost no context until they're relevant.
- Scopes: `~/.agents/skills/` = global (every project) · `.agents/skills/` in the repo = project-local. Default install scope is **project-local, committed with the repo** — versioned, reviewed in diffs, carried with the project. Global scope is reserved for the rare everywhere-skill (discovery tools like `find-skills`).
- Creation routes: `/create-skill` (built-in walkthrough) · Skills Manager (`cmd-alt-l`) or AI > Skills settings · `agent: create skill from url` (imports a GitHub .md) · copy a folder into a skills directory.
- `disable-model-invocation`: the agent can't auto-load it — only I can, via slash. For heavy or sensitive skills.
- Sharing: Skills Manager copies a `zed://skill` link that embeds the whole skill.
- **skills.sh** (by Vercel): the open registry — install with `npx skills add <owner/repo>` or copy the folder. `find-skills` (vercel-labs, most-installed skill on the platform) is the meta-skill: install it once, then the agent can discover and install other skills on request. Works across Claude Code, Cursor, Codex, Copilot, etc.
- **Installing is independent of discovery:** every skill's page has its own `npx skills add` command — if you already know the skill, run it directly and skip find-skills entirely. The CLI collects anonymous telemetry by default (`DISABLE_TELEMETRY=1` to opt out).
- Supply-chain caution: a skill is instructions the agent will follow. Vet source and content before installing — the registry has a security-audits page, and my dependency-vetting instinct applies here too.
- **The test before adding any skill:** (1) is it a recurring *workflow*? (2) is it knowledge the agent lacks and can't recover from the codebase or vendor docs? Libraries famous enough to be in training data don't need skills — the codebase is the evidence, and `nuxt.config.ts` is the skill for its own modules. The legitimate exception: version currency for fast-moving tools (Nuxt 4, Tailwind v4) where idioms differ from training data. One project `AGENTS.md` declaring the stack beats one skill per library.

## Mental model

Instructions = constitution (always in context). Skills = reference manuals pulled off the shelf when the task matches. MCP = tools the agent can call. (Extends stage 3, note 01.)

## Settings that worked

- (none yet — but note: the Langfuse skill is already installed globally at `~/.agents/skills/langfuse/`, so I have one working example to inspect.)

## Questions / follow-ups

- Try the discovery flow: browse skills.sh (or install `find-skills` as a discovery tool), find one project-relevant skill, vet source and content, then install it **project-local** — the skills-side hands-on for Stage 4.
- Write skills when a real recurring need appears in a project — the procedure, not the prediction. Examples of *kinds*: endpoint workflows, review checklists, release runbooks. Each project earns its own.
- Check how skill loading shows in the agent panel — which skill got picked, and why.
