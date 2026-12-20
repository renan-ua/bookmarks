# Bookmarks app

## Stack
- TypeScript npm workspaces: `server` (Express 4 + better-sqlite3 + zod), `web` (React 18 + Vite 5).
- Vitest for unit/integration (co-located `*.test.ts(x)`), Playwright for E2E (`tests/e2e`).

## Layout
- /specs feature specs (PM-owned)
- /contracts openapi.yaml + shared types (architect-owned)
- /tasks task briefs, one file per task (format: tasks/TEMPLATE.md)
- /server backend code, /web frontend code, /tests cross-cutting tests
- .claude/agents role definitions (pm, architect, backend-dev, frontend-dev, test-designer, test-fixer, failure-reporter, reviewer)

## Commands
- npm run dev | npm run test:server | npm run test:web | npm test
- npm run test:e2e (first time on a machine: npm run e2e:install)

## Runtime facts
- Server: PORT (default 3001), DB_PATH (default data.db) — server/src/index.ts, server/src/db.ts
- Vite proxies /bookmarks and /health to :3001 — web/vite.config.ts
- No migrations: the schema is created/upgraded in openDb() and must keep old DB files working (E2E starts a pre-tags DB on :3002).
- E2E runs serially (workers: 1); reports go to reports/results/ (gitignored).

## Workflow
spec (pm) → contract + tasks (architect) → test plan (test-designer)
→ implementation (backend-dev / frontend-dev) → tests (test-designer build pass)
→ failures (test-fixer → failure-reporter) → review (reviewer)

## Rules
- Run the relevant tests before saying a task is done. Paste the result.
- Never change files in /contracts unless you are the architect.
- If a spec or contract is unclear, write the question to tasks/blocked.md and stop.
- Small commits with clear messages; never commit failing tests.
- Keep contracts/types.ts in sync with contracts/openapi.yaml (architect only).
- Schema changes must be backward compatible with existing DB files.
- Record new UI patterns in tasks/ui-decisions.md.
- Work on a branch, never directly on main.

## Consult on demand (don't preload)
- API details & validation limits → contracts/openapi.yaml, contracts/types.ts
- Feature acceptance criteria → specs/<feature>.md
- Current task scope → tasks/<NNN>-*.md
- UI/focus/styling precedents → tasks/ui-decisions.md
- E2E setup, ports, fixtures → tests/e2e/playwright.config.ts, tests/e2e/helpers.ts
- Project overview → README.md
