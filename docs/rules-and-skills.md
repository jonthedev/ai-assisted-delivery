# Rules and skills

How the agent behaves. Every tool has the same concepts under different names.

## The concept map

| Concept | Zed | Claude Code | Cursor |
|---|---|---|---|
| Always on rules file | AGENTS.md, loaded through Instructions | CLAUDE.md, and it reads AGENTS.md in its place | Rules |
| Packaged workflows | Skills | Skills | Skills |
| Model and tool permissions per mode | Profiles | Permission modes and settings | Permissions |
| Shell commands on events | n/a | Hooks | Hooks |

The portable play: write your rules once in AGENTS.md. Zed reads it natively and Claude Code falls back to it, so one file serves both tools. A fill-in starting point lives in [AGENTS-GUIDE.md](../AGENTS-GUIDE.md). Zed also layers a personal instructions file on top (`~/.config/zed/AGENTS.md`); the project file wins on conflict.

## Vetting skills before installing

A skill is prompt content your agent will execute. Treat installing one like installing a dependency from an unknown registry, because that is what it is.

The ecosystem scar that wrote this section: in December 2026, malicious copies of popular skills appeared on skills.sh under the same names as the legitimate skills, with a payload that stole browser credentials on Windows. Vercel pulled the sources, added an unscanned-skill banner, and noted that some malicious skills had *passed* security audits without being flagged. Name and audit badge are not safety.

The checks, in order:

1. **Install by full source, never by name.** `npx skills add mattpocock/skills` is verifiable; "install the domain modeling skill" is how typosquats win.
2. **Read the SKILL.md before installing.** It is prompt content your agent auto-loads. If it contains instructions to fetch remote resources, run network calls, or touch files outside the project, that is a red flag.
3. **Audit status is a hint, not clearance.** Check the registry's audits page, but audited skills were missed in the December incident.
4. **Maintained and recent.** Last commit, open issues, install count on the listing.
5. **Scoped to one thing.** A skill claiming to do everything backend is a context dump, not a skill.
6. **Does not contradict AGENTS.md.** The rules file wins on conflict; a skill that fights it gets skipped or rewritten.

## The mattpocock/skills repo — the engineering skills suite

What it is: [mattpocock/skills](https://github.com/mattpocock/skills) — Matt Pocock's (Total TypeScript) engineering-skills collection, MIT licensed: 39 skills covering the planning → implementation → review → delivery pipeline. High-trust source: 357k GitHub stars, the most-installed skills repo on the registry, and the skills installed in jdev-crm assessed Safe/Low by the registry's security audits. His own framing: *"Skills for Real Engineers. Straight from my .agents directory. Not vibe coding"* — and he explicitly invites adaptation: *"Hack around with them. Make them your own."*

**Install (at the repo root of the project you're equipping):** `npx skills add https://github.com/mattpocock/skills --skill <name> --agent zed -y` · **List without installing:** add `-l` · **Everything at once:** `--skill '*'` (don't — install per phase).

**Prerequisite:** `setup-matt-pocock-skills` runs once per repo and configures the issue tracker, triage label vocabulary, and domain doc layout. The other skills build on it.

**Dependencies travel by name:** skills in this suite call each other through the skill tool — `grill-with-docs` invokes `grilling` and `domain-modeling` — and those calls resolve by name across global and project-local scopes. Installing a subset can break the chain: jdev-crm's 22 Dec install took `grill-with-docs` without `grilling`, so its first instruction calls a skill that isn't there. Before installing a subset, read the SKILL.md body for skill-tool calls and install the full closure.

**Per-repo is the default scope:** installing at the repo root keeps attribution, the per-repo `setup` config, and version drift traveling with that project. A personal-workflow skill can go global instead (`~/.agents/skills/`, available in every project) — but keep one canonical copy per skill name: the same name in both scopes has no documented resolution, so deliberate duplication is a coin flip.

**Some skills are manual-only:** `disable-model-invocation: true` in a skill's frontmatter hides it from auto-triggering; it stays available via the `/` menu. The jdev-crm copies of `grill-with-docs` and `setup-matt-pocock-skills` carry it — grilling is a deliberate act, setup runs once.

**Running a grill session on your own work:**
1. One-time per repo: run `/setup-matt-pocock-skills` — it wires the issue tracker, triage labels, and domain-doc locations the doc-writing skills assume. The sign it's already done: an `## Agent skills` block in the repo's AGENTS.md.
2. Grill where you plan, not where you build — the point is to break the plan before code exists. In the Architect/Builder loop ([editors-and-agents.md](editors-and-agents.md)), that's the Architect lane.
3. Invoke `/grilling`, or just say "grill me on <plan>" — it auto-triggers on grill phrases. Use `/grill-with-docs` when the answers should also land as ADRs and glossary entries.
4. What arrives: numbered questions in dependency order, each with a recommended answer — it only asks what your previous answers unblocked. It looks up facts itself (sub-agents); the decisions stay yours. Done when nothing is silently assumed — confirm shared understanding before anyone acts on it.

**The pipeline (how they chain):** setup configures → grilling/domain-modeling sharpen the plan → `to-spec` / `to-tickets` publish it → `implement-spec` / `tdd` implement it → `code-review` / `pr` deliver it.

**Catalog (engineering set):**

| Skill | One-liner (from the listing) |
|---|---|
| `setup-matt-pocock-skills` | One-time repo configuration: issue tracker, triage vocabulary, domain doc layout. Prerequisite for the engineering skills |
| `domain-modeling` | Builds and sharpens the domain model: GLOSSARY.md terms, ADRs |
| `grill-with-docs` | Relentless interview that sharpens a plan or design, creating docs (ADRs, glossary) as it goes |
| `grill-me` | The generic interviewer, no doc grounding |
| `grilling` | Grill about a plan, decision, or idea (trigger phrases) |
| `codebase-design` | Shared vocabulary for designing deep modules (module, interface, depth, seam, adapter) |
| `improve-codebase-architecture` | Scans a codebase for deepening opportunities, visual HTML report, grills the pick |
| `to-spec` | Turns the current conversation into a spec |
| `to-tickets` | Breaks a plan or spec into tracer-bullet tickets with blocking edges |
| `implement-spec` | Implements the spec output in code |
| `implement` | Implements work from a spec or set of tickets |
| `tdd` | Test-driven development loop, red-green-refactor |
| `code-review` | Reviews changes along Standards and Spec axes, in parallel sub-agents |
| `pr` | PR body writing |
| `triage` | Moves issues and PRs through triage states, writes agent-ready briefs |
| `wayfinder` | Plans huge multi-session work as a shared decision-ticket map |
| `research` | Investigates against high-trust primary sources, captures findings in the repo |
| `diagnosing-bugs` | Diagnosis loop for hard bugs and regressions |
| `handoff` | Compacts the conversation into a handoff doc for another agent |
| `retro` | Session retrospective |
| `writing-for-agents` | Writing documents for agents: skills, AGENTS.md edits |

Plus ~20 more outside the engineering set (writing courses, Azure, lark suite, video tooling) — listed via `-l`.

**Installed in jdev-crm (22 Dec):** setup-matt-pocock-skills, domain-modeling, grill-with-docs, codebase-design — assessments Safe/Low across the registry audits. Gap found and repaired 28 Dec: `grill-with-docs` was installed without `grilling`, so its first instruction called a skill that wasn't there — repaired with `npx skills add https://github.com/mattpocock/skills --skill grilling --agent zed -y` at the jdev-crm root, plus an `ATTRIBUTION.md` note.

**Phase mapping:** `tdd` at days 3–6 (billing engine) · `code-review` at the review gate · `pr` for handoffs · `to-spec` / `to-tickets` when planning in conversation · `wayfinder` for multi-session arcs.

## Reference docs

- Zed instructions: https://zed.dev/docs/ai/instructions.md
- Zed skills: https://zed.dev/docs/ai/skills.md
- Zed profiles: https://zed.dev/docs/ai/agent-profiles.md
- Claude Code overview, covers CLAUDE.md, skills, hooks and memory: https://code.claude.com/docs/en/overview
- z.ai best practices for coding agents, on prompts, plans, skills and workflows: https://docs.z.ai/devpack/resources/best-practice.md
- Cursor rules, skills and MCP: https://docs.cursor.com/
