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
- **Git & delivery** — human approval before commit and push; conventional commits; protected `main`.
- **Conduct** — propose before creating; state uncertainty explicitly; defer to the file on conflict. For fast-moving libraries, point the agent at vendor docs — many publish `llms.txt` indexes (see the README list) — rather than trusting recall.

## Maintenance

- The scenarios are the canonical content; this guide explains them. Universal lessons get promoted back into the scenarios, and into this guide when they change the reasoning.
- If a project's file grows past ~100 lines, keep `AGENTS.md` at the root as principles + commands and add nested `AGENTS.md` files per service or package — agents read the nearest file, so the closest one wins.

Source: [agents.md](https://agents.md/)
