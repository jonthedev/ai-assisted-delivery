# AGENTS.md template — web platforms & APIs

A principles-first starter for any web application or API project. For most projects, copy the matching scenario from `templates/` — [SaaS web app](templates/saas-web-app.md), [API service](templates/api-service.md), [frontend app](templates/frontend-app.md) — straight into the repo root as `AGENTS.md`; they are standalone-complete.

This file is the assembly guide: the base sections, why they exist, and how to fill them when no scenario fits. Copy it into the repo root as `AGENTS.md`, fill the brackets, delete what doesn't apply. The scenarios in `templates/` are the maintained copies — if this page and a scenario disagree, the scenario wins.

Two rules keep the file useful:

- If a machine can check a rule, it belongs in tooling (linter, formatter, CI) — not here. This file carries what tools cannot check: design principles, boundaries, and review standards.
- Treat it as living documentation. The best entries get written the first time something breaks in review.

Source: [agents.md](https://agents.md/)

---

```md
# AGENTS.md

<One-liner: what this platform does, who it serves, and its criticality (internal tool / production SaaS / regulated).>

## Commands

- Install: `pnpm install` · Dev: `pnpm dev`
- Test: `pnpm test` (single: `pnpm test -- <pattern>`)
- Lint: `pnpm lint` · Typecheck: `pnpm typecheck`
- <DB migrate, codegen, contract-generation commands>

## Principles

- Reliability over cleverness: boring, proven patterns win. Whoever debugs a failure may not be whoever wrote the code.
- Every change lands through human review. Optimize for reviewability: small, focused diffs — no drive-by rewrites.
- Never guess: verify against the actual code, docs, and dependency versions in this repo. State uncertainty explicitly instead of inventing an answer.
- Validate at every boundary. Never trust client input, webhooks, third-party responses, or env config — parse, don't assume.
- Smallest change that solves the problem. Drive-by refactors get reviewed separately, not smuggled in.
- Backward compatibility is a feature: breaking an API contract, schema, or job input format is a decision, never an accident.

## API design

- Consistent resource naming, status codes, and error shape across every endpoint — <link the error envelope spec>.
- Authn/authz checks run server-side on every handler. Client-side checks are UX, not security.
- List endpoints paginate, filter, and rate-limit by default.
- Deprecation is deliberate: consumers get a migration path and a timeline, not a surprise.

## Data & migrations

- Every schema change ships as a versioned, forward-only migration. Applied migrations are immutable history.
- Schema changes and dependent code deploy in a safe order: expand → migrate → contract.
- Destructive operations (drop, delete, truncate) require explicit human approval and never run against production data from an agent thread.

## Security non-negotiables

- Secrets live in the platform secret manager — never in the repo, logs, or client bundles.
- All external input validated at the boundary with a schema (<zod / valibot / pydantic>).
- No new dependency without stating the need and reviewing the package's maintenance health. Lockfile always committed.
- Changes touching auth, sessions, or payments are flagged in every summary and reviewed by a human, every time.

## Frontend

- Use design-system primitives before building custom UI; one-off styling is reviewed as tech debt.
- Accessibility is part of done: semantic HTML, keyboard paths, labeled controls.
- Client-side validation is UX; the server-side check is the contract.

## Testing & verification

- <What must have a test before merge: units for logic, integration for boundaries, e2e for critical paths.>
- Tests are deterministic and independent; failures are diagnosed, not retried into green.
- Definition of done: lint, typecheck, and tests pass locally, the change is verified running locally, and a human approves the commit.

## Operations

- Structured logging with request correlation; errors are observable, never swallowed.
- Deploys go through CI/CD only — no manual production changes from a terminal or an agent thread.
- Every new endpoint or state change answers: what does partial failure look like? Is retry safe? Is it idempotent?

## Git & delivery

- Never commit or push without explicit human approval. Stage, summarize, wait.
- Conventional commits (`feat:`, `fix:`, `chore:`), imperative mood, one logical change per commit.
- PRs state what changed, the risk, and what needs manual verification.
- `main` is protected: no force-push, no direct commits — changes land through review.

## Conduct

- Propose before creating: new services, tables, endpoints, and dependencies get a short plan first.
- State uncertainty explicitly; cite sources for claims drawn from external documentation.
- If a request conflicts with this file, flag the conflict and defer to this file unless overridden.
```

---

## Fill-in guide

- **Criticality line** — sets review depth for everything below; a regulated platform earns stricter sections than an internal tool.
- **Commands** — real commands only; agents run them verbatim. Add migration and codegen commands as they exist.
- **Brackets** — replace with the stack's specifics; delete sections that don't apply (for example, a pure API drops the frontend section).
- **Splitting later** — if the file grows past ~100 lines, keep `AGENTS.md` at the root as principles + commands and add nested `AGENTS.md` files per service or package; agents automatically read the nearest file, so the closest one wins.
