# ParishHub — Claude Code Instructions

## Project Overview

ParishHub is "ModernGov for parishes" — a meeting management, transparency portal, and governance platform for England's 10,000+ parish and town councils. It brings ModernGov-calibre meeting lifecycle management (agendas → minutes → decisions → actions) to the parish tier at 1/100th of the price.

## Tech Stack

- **Frontend + Server**: SvelteKit 2.x (TypeScript)
- **ORM**: Drizzle ORM with PostgreSQL 16
- **Auth**: Lucia Auth 3.x with Redis session store
- **CSS**: Tailwind CSS 4.x + shadcn-svelte
- **AI**: OpenRouter (Claude) — NOT direct Anthropic API
- **Email**: Resend
- **Payments**: Stripe
- **File Storage**: Cloudflare R2
- **Testing**: Vitest (unit/integration) + Playwright (e2e)
- **Hosting**: Railway (PostgreSQL + Redis + web + cron-worker)
- **Package Manager**: pnpm

## Architecture

- **Multi-tenant**: Row-level tenancy with `council_id` on every table. Single database.
- **Subdomain routing**: `examplepc.parishhub.co.uk` → public portal (SSR). `app.parishhub.co.uk` → admin dashboard (authenticated).
- **Route groups**: `(admin)` for authenticated routes, `(portal)` for public portal, `(auth)` for login/register.

## Key Domain Concepts

- **3 clear days rule**: Agendas must be published 3 clear days before a meeting. "Clear days" excludes the day of posting AND the day of the meeting.
- **Quorum**: One-third of councillors or three, whichever is greater.
- **Decision references**: Format `YYYY/NNN` (e.g., `2027/001`), reset each calendar year.
- **DPI**: Disclosable Pecuniary Interests — councillors must declare these publicly.
- **AGAR**: Annual Governance and Accountability Return — annual audit document.
- **Transparency Code**: Smaller Authorities Transparency Code 2015 — mandatory publication requirements for parish councils with income >£25K.

## Testing

- Run unit/integration tests: `pnpm test`
- Run e2e tests: `pnpm test:e2e`
- Run type check: `pnpm typecheck`
- Coverage thresholds: 80% lines, 75% branches, 80% functions

## Commands

- `pnpm dev` — start dev server
- `pnpm build` — production build
- `pnpm test` — run Vitest tests
- `pnpm test:e2e` — run Playwright tests
- `pnpm lint` — ESLint
- `pnpm typecheck` — `svelte-check` + `tsc --noEmit`
- `pnpm db:push` — push schema to database
- `pnpm db:migrate` — run migrations
- `pnpm db:studio` — open Drizzle Studio

## File Naming Conventions

- Schema files: `src/lib/server/db/schema/*.ts`
- Service files: `src/lib/server/services/*.service.ts`
- Utility functions: `src/lib/server/utils/*.ts`
- Components: PascalCase `.svelte` files
- Tests mirror source: `tests/unit/`, `tests/integration/`, `tests/e2e/`
