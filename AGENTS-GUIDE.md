# The AGENTS.md assembly guide

How to create an `AGENTS.md` for a new project, and why each section exists. The content lives in `templates/` — each file is complete on its own, ready to copy into the project root:

- [Full-stack web app](templates/full-stack-web-app.md) — UI, server, and database in one codebase
- [API service](templates/api-service.md) — backend only: no UI of its own
- [Frontend app](templates/frontend-app.md) — client-only: UI calling an external API, no server layer of its own (a Nuxt or Next app with server functions is the full-stack scenario, not this one)

The scenarios are the maintained copies: if this guide and a scenario disagree, the scenario wins.

Two rules keep the system useful:

- If a machine can check a rule, it belongs in tooling (linter, formatter, CI) — not here. These files carry what tools cannot check: design principles, boundaries, and review standards.
- Treat them as living documentation. The best entries get written the first time something breaks in review.

## The workflow

The step-by-step workflow lives in the [README](README.md#creating-an-agentsmd-for-a-new-application). In short: pick the closest scenario and copy it to the root as `AGENTS.md` → fill the brackets, guess nothing → delete what doesn't apply → record decisions in the file as they settle → keep mechanical style in tooling → turn what you learn into new rules.

Pair the setup with two agent profiles, so capability matches intent: a read-only Architect for planning and review, a write-enabled Builder for implementation. Name the threads with emoji prefixes (🔨 Builder 🟢, 📐 Architect 🔵) so the lane is visible at a glance. The Zed setup is documented in [docs/editors-and-agents.md](docs/editors-and-agents.md).

## What each section is for

- **One-liner with criticality** — sets review depth for everything below. A regulated platform earns stricter sections than an internal tool.
- **Commands** — real commands only; agents run them verbatim. Add migration and codegen commands as they exist.
- **Principles** — the review discipline everything else leans on: reliability over cleverness, every change lands through human review with small focused diffs, never guess (verify against the actual code and docs), validate at every boundary, smallest change that solves the problem, backward compatibility as a feature. Keep statements that stay true as the project grows.
- **Architecture** — where routes, logic, and data access live, so the agent doesn't invent its own structure — and which paths are off-limits (generated code, vendored folders, frozen legacy), so it doesn't edit them or waste time exploring.
- **API design** — consistent naming, status codes, and error shape; server-side authn/authz on every handler; pagination and rate limits by default; deliberate deprecation.
- **Data & migrations** — versioned forward-only migrations as immutable history; expand → migrate → contract deploys; destructive operations gated by human approval.
- **Security non-negotiables** — secrets in a secret manager; dependency vetting; auth, session, and payment changes flagged in every summary.
- **Frontend** — design-system primitives first; accessibility as part of done; client-side validation is UX, the server-side check is the contract.
- **Testing & verification** — what must have a test before merge; deterministic tests; verified locally, approved by a human.
- **Operations** — structured logging, CI/CD-only deploys, and every state change answering: what does partial failure look like? Is retry safe? Is it idempotent?
- **Git & delivery** — branch strategy (`main` production, `dev` integration, feature branches), human approval before commit and push, the agent never executes git, conventional commits, protected `main`, changelog updates per behavior change, and stack decisions recorded in an architecture decision record.
- **Conduct** — propose before creating; state uncertainty explicitly; defer to the file on conflict. For fast-moving libraries, point the agent at vendor docs — many publish `llms.txt` indexes (see the README list) — rather than trusting recall.

## Project docs: changelog and architecture decisions

Every project generated from these templates carries two documents beyond `AGENTS.md`:

- **`CHANGELOG.md`** — [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format. Behavior changes accumulate under `[Unreleased]` and move into a version heading when a release is tagged. Docs-only commits skip it. The changelog is the answer to "what changed and when", written down before anyone asks.
- **`docs/architecture-decisions.md`** — an architecture decision record (ADR). Each stack or structure decision gets an entry with four parts: context, the alternative it beat, the decision, and the consequence. A mermaid diagram shows how the pieces connect. Name the rejected alternative in every entry — that is what separates a decision record from a diary.

**Writing style for both:** plain sentences over clever phrasing, the rejected alternative named in every decision, a diagram wherever structure is described, and no abstract metaphors — if a sentence needs translating, it gets rewritten. Worked example: [jdev-crm/docs/architecture-decisions.md](https://github.com/jonthedev/jdev-crm/blob/main/docs/architecture-decisions.md).

## Git & branching strategy

Where work lands, and how it reaches production:

- `main` is production. Protected on GitHub: no force-push, no direct pushes. Changes arrive only through pull requests.
- `dev` is the integration branch. Feature branches (`feat/<name>`, `fix/<name>`) merge into `dev` by pull request; `dev` merges into `main` by pull request when a release ships.
- Docs-only changes carry no runtime risk and may PR directly into `main`, skipping `dev`.
- Merge methods: feature PRs squash into `dev` (one logical change per PR); release PRs (`dev` → `main`) create a merge commit to mark the boundary.

And the rule that makes the fence trustworthy:

**The agent never executes git.** It edits files, prepares the commit message, and hands the exact commands to the human, who runs every git operation: add, commit, branch, merge, push.

**Why the fence lives in tooling:** agents generate code fast, and fast generation makes fast mistakes. Prose rules set expectations; they do not stop actions. Branch protection does. That is also why rule 1 in this guide puts machine-checkable rules in tooling and leaves these files for judgment: the process defines the floor, tooling enforces it, and judgment defines the ceiling.

**Runbooks rot when branch rules tighten.** Required status checks apply per commit: a branch that requires a green CI run rejects every direct push whose exact commit has not passed it — even one whose content is already fully merged. A runbook written under permissive rules fails silently the first time it is exercised under strict ones, and the failure surfaces as the agent handing over commands that get rejected. Two habits keep them honest:

- Prefer PR-shaped steps in any workflow that would push to a protected branch. A sync PR (`main` → `dev` after a squash release, for example) runs the checks itself and enforces the wait — the merge button stays disabled until green, so nobody babysits CI by hand. GitHub still opens the PR when the content is already merged: the diff is computed against the stale merge-base, so it shows the release, and merging restores the ancestry.
- When branch rules change, re-read the documented workflows and re-verify every step that pushes directly. The breakage is invisible until the first real run.

## Maintenance

- The scenarios are the canonical content; this guide explains them. Universal lessons get promoted back into the scenarios, and into this guide when they change the reasoning.
- If a project's file grows past ~100 lines, keep `AGENTS.md` at the root as principles + commands and add nested `AGENTS.md` files per service or package — agents read the nearest file, so the closest one wins.

Source: [agents.md](https://agents.md/)
