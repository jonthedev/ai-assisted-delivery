# AGENTS.md

<One-liner: what this app is, who it serves.>

## Commands

- Install: `pnpm install` · Dev: `pnpm dev` · Build: `pnpm build`
- Test: `pnpm test` (single: `pnpm test -- <pattern>`) · E2E: `pnpm e2e`
- Lint: `pnpm lint` · Typecheck: `pnpm typecheck`

## Principles

- Every change lands through human review.
- Never guess: verify against the actual code, docs, and dependency versions in this repo. State uncertainty explicitly instead of inventing an answer.
- Smallest change that solves the problem, optimized for reviewability: small, focused diffs. Drive-by refactors get reviewed separately, not smuggled in.
- Boring, proven patterns win. Whoever debugs a failure may not be whoever wrote the code.

## Architecture

- <Framework conventions: where routes, components, composables/hooks, stores, and shared logic live.>
- Components stay presentational where possible; logic lives in composables/hooks or services, tested independently of the UI.
- Shared state in the state container (<Pinia / Zustand / stores>); no module-level singletons, no props drilled past two levels without a store.
- Never touch without approval: <generated code, vendored folders, frozen legacy paths>.

## Security

- No secrets in client code or bundles — everything bundled is public. Sensitive calls go through a server route or API that holds the credentials.
- Environment variables exposed to the client are considered public; treat them accordingly.
- No new dependency without stating the need and reviewing the package's maintenance health and bundle impact. Lockfile always committed.
- Client-side validation is UX; the server-side check is the contract.

## Frontend standards

- Use the design system and component library before building custom UI; one-off styling is reviewed as tech debt.
- Design tokens over hard-coded values; layout shifts and unhandled async states are bugs.
- Accessibility is part of done: semantic HTML, keyboard paths, labeled controls, visible focus states.
- Loading, error, and empty states are designed for every async view — not just the happy path.

## Testing & verification

- <Component tests for logic-bearing components; e2e for the critical user paths.>
- Tests are deterministic and independent; failures are diagnosed, not retried into green.
- A change is verified by running the app locally and exercising the touched flows — screenshots or a short description in the summary.

## Git & delivery

**Branch strategy:** `main` is production (protected, PR-only). `dev` is the integration branch. Feature branches (`feat/<name>`, `fix/<name>`) merge into `dev` by pull request; `dev` merges into `main` when a release ships. Docs-only changes may PR directly into `main`.

**The agent never executes git:** it edits files, prepares the commit message, and hands the exact commands to the human. The human runs every git operation: add, commit, branch, merge, push.

- Never commit or push without explicit human approval. When automated checks pass, hand off for manual testing: how to run locally, what changed, what to verify, and any risks. Commit only after manual testing is confirmed; push only on explicit instruction.
- Conventional commits (`feat:`, `fix:`, `chore:`), imperative mood, one logical change per commit.
- Every behavior change updates `CHANGELOG.md` (Keep a Changelog format: https://keepachangelog.com/en/1.1.0/) — entries accumulate under `[Unreleased]` and move into a version heading when a release is tagged. Docs-only commits skip it.
- `main` is protected: no force-push, no direct commits — changes land through review.
- Deploys go through CI/CD only — never from an agent thread.

## Conduct

- Propose before creating: new pages, components, and dependencies get a short plan first.
- Follow existing structure and conventions rather than introducing new ones.
- Leave no stray files behind: scratch scripts, debug output, and dead code are cleaned up before handoff.
- State uncertainty explicitly; cite sources for claims drawn from external documentation.
- If a request conflicts with this file, flag the conflict and defer to this file unless overridden in the thread.
