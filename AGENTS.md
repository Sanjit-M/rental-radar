# Rental Radar — Agent & Developer Guide

Automated rental listing aggregator, cross-group deduplicator, and weekday peak scooter commute scorer for Prestige Tech Park (PTP), Kadubeesanahalli, and surrounding Bangalore tech corridors.

## Stack

- **Edge API:** Hono on Vercel Edge Runtime (`api/index.ts`), backed by Effect service layers (`src/domain/services/`).
- **Local Server:** Node.js Hono server (`src/server/index.ts`, `src/server/app.ts`).
- **Database:** SQLite / LibSQL via `@libsql/client` (local `data/listings.db` or Turso Cloud).
- **Frontend:** React 18 + Vite 5 + Tailwind CSS (`src/client/`).
- **Scraper CLI:** Go CDP scraper (`cmd/radar-scraper/`, `internal/`), scheduled 3x daily in `.github/workflows/scraper.yml`.
- **Glossary:** Ubiquitous domain terminology lives in [`CONTEXT.md`](./CONTEXT.md).

## Fast Commands

| Command | Purpose |
|---|---|
| `pnpm verify` | Runs `scripts/verify-all.sh`: Go build/test, self-test parse, `tsc --noEmit`, `pnpm test`, React Doctor, and `pnpm build`. |
| `pnpm test` | Runs Vitest suite (`vitest run --fileParallelism=false`). |
| `pnpm build` | Runs `tsc && vite build`. |
| `pnpm dev` | Starts Vite dev server for the frontend. |
| `pnpm dev:all` | Starts full local dev stack (`scripts/dev.ts`). |
| `pnpm server` | Runs local Node.js Hono API server (`src/server/index.ts`). |
| `go test ./...` | Runs Go unit tests for `internal/`. |
| `go build -o bin/radar-scraper ./cmd/radar-scraper` | Builds the Go CDP scraper binary. |
| `pnpm scrape` | Runs `./bin/radar-scraper run`. |
| `pnpm scrape:sync` | Runs `./bin/radar-scraper sync` to sync with Turso. |

## Invariants & Pitfalls

- **Zero Synthetic Data Policy:** Never emit `seed_*`, mock, or placeholder listings into the database or ingestion pipeline.
- **Vercel Edge Compatibility:** `api/index.ts` exports `config = { runtime: 'edge' }`; do not import `node:fs`, `node:path`, or other Node-only modules into Edge code paths.
- **README Contract Test:** `tests/e2e_requirements.test.ts` (F5.1) requires `README.md` to contain **zero pictorial emojis** and the exact substrings `Rental Radar`, `pnpm install`, `pnpm test`, `pnpm build`, `Turso Cloud Database`, and `Deploy to Vercel`.
- **Playwright Auth Helpers:** `pnpm auth` / `pnpm auth:export` remain for interactive Facebook session bootstrapping; automated scraping runs through the Go `radar-scraper` CLI (see `docs/adr/0003-local-persistent-playwright-session.md`).
