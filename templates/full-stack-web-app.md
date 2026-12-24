# AGENTS.md

<One-liner: what the product does, who it serves, criticality (production SaaS / internal tool / regulated).>

## Commands

- Install: `pnpm install` · Dev: `pnpm dev`
- Test: `pnpm test` (single: `pnpm test -- <pattern>`)
- Lint: `pnpm lint` · Typecheck: `pnpm typecheck`
- DB migrate: `<command>` · Codegen: `<command>`

## Principles

- Reliability over cleverness: boring, proven patterns win. Whoever debugs a failure may not be whoever wrote the code.
- Every change lands through human review.
- Never guess: verify against the actual code, docs, and dependency versions in this repo. State uncertainty explicitly instead of inventing an answer.
- Validate at every boundary. Never trust client input, webhooks, third-party responses, or env config — parse, don't assume.
- Smallest change that solves the problem, optimized for reviewability: small, focused diffs. Drive-by refactors get reviewed separately, not smuggled in.
- Backward compatibility is a feature: breaking an API contract, schema, or job input format is a decision, never an accident.

## Architecture

- <Where routes, components, server code, and shared logic live for this framework.>
- Business logic stays out of route handlers and UI components — both stay thin and delegate.
- Reuse existing helpers, patterns, and primitives before writing new ones.
- Never touch without approval: <generated code, vendored folders, frozen legacy paths>.

## API design

- Consistent resource naming, status codes, and error shape across every endpoint. Error envelope spec: <path or URL, or N/A>.
- Authn/authz checks run server-side on every handler. Client-side checks are UX, not security.
- List endpoints paginate, filter, and rate-limit by default.
- Deprecation is deliberate: consumers get a migration path and a timeline, not a surprise.
- Webhooks: verify signatures, deduplicate by event ID, respond fast and process async — a webhook is attacker-controlled input at scale.

## Data & migrations

- Every schema change ships as a versioned, forward-only migration. Applied migrations are immutable history.
- Schema changes and dependent code deploy in a safe order: expand → migrate → contract.
- Destructive operations (drop, delete, truncate) require explicit human approval and never run against production data from an agent thread.
- The database runs in Docker with a named volume for persistence. A volume is not a backup: schedule database dumps (for example `pg_dump`) to storage outside Docker and verify a restore before it's needed.
- Never run volume-destroying commands (`docker compose down -v`, `docker volume rm`) without explicit approval — the database is reachable through the docker CLI and its exposed port even when file writes are sandboxed.

## Security non-negotiables

- Secrets live in the platform secret manager — never in the repo, logs, or client bundles.
- No new dependency without stating the need and reviewing the package's maintenance health. Lockfile always committed.
- Changes touching auth, sessions, or payments are flagged in every summary and reviewed by a human, every time.
- Multi-tenant scoping: every read and write on shared tables filters by tenant or ownership. One missing `where` clause is a data breach.

## Frontend

- Use design-system primitives before building custom UI; one-off styling is reviewed as tech debt.
- Accessibility is part of done: semantic HTML, keyboard paths, labeled controls.
- Client-side validation is UX; the server-side check is the contract.

## Testing & verification

- <What must have a test before merge: units for logic, integration for boundaries, e2e for critical paths.>
- Tests are deterministic and independent; failures are diagnosed, not retried into green.

## Operations

- Structured logging with request correlation; errors are observable, never swallowed.
- Deploys go through CI/CD only — no manual production changes from a terminal or an agent thread.
- Every new endpoint or state change answers: what does partial failure look like? Is retry safe? Is it idempotent?
- Background jobs are idempotent and retry-safe — a failed job re-runs without side effects, and job state is observable.

## Git & delivery

**Branch strategy:** `main` is production (protected, PR-only). `dev` is the integration branch. Feature branches (`feat/<name>`, `fix/<name>`) merge into `dev` by pull request; `dev` merges into `main` when a release ships. Docs-only changes may PR directly into `main`.

**The agent never executes git:** it edits files, prepares the commit message, and hands the exact commands to the human. The human runs every git operation: add, commit, branch, merge, push.

- Never commit or push without explicit human approval. When automated checks pass, hand off for manual testing: how to run locally, what changed, what to verify, and any risks. Commit only after manual testing is confirmed; push only on explicit instruction.
- Conventional commits (`feat:`, `fix:`, `chore:`), imperative mood, one logical change per commit.
- Every behavior change updates `CHANGELOG.md` (Keep a Changelog format: https://keepachangelog.com/en/1.1.0/) — entries accumulate under `[Unreleased]` and move into a version heading when a release is tagged. Docs-only commits skip it.
- `main` is protected: no force-push, no direct commits — changes land through review.

## Conduct

- Propose before creating: new services, tables, endpoints, and dependencies get a short plan first.
- Follow existing structure and conventions rather than introducing new ones.
- Leave no stray files behind: scratch scripts, debug output, and dead code are cleaned up before handoff.
- State uncertainty explicitly; cite sources for claims drawn from external documentation.
- If a request conflicts with this file, flag the conflict and defer to this file unless overridden in the thread.
