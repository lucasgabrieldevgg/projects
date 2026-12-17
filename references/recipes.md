# Recipes — greenfield builds that end at a green smoke test

*Original implementations for this repo (MIT), merging technique ideas from upstream: genkovich/sdd (smoke-test anchor and S-task order, MIT), webdevtodayjason/context-forge (AI-context surface, MIT), github/spec-kit (specify→plan→tasks flow, MIT), waynesutton/builder-skills (passive-context numbers, Apache-2.0). Full credits: ATTRIBUTION.md. Every recipe ends at the same place: the smoke test green, the brain folder written, the first commit made.*

All versions live-verified 2026-10-15. Each recipe: when to use it, the creation steps, its smoke test, and the **resist-adding list** — the things that feel productive at v0 and aren't. Match the recipe to the intent, not to ambition: the boring recipe that ships beats the ambitious one that stalls.

## R01 — Next.js web app (the default)

**When**: any app with a server, data, or auth — the default of defaults.
**Create**: `pnpm dlx create-next-app@16.4.1 <name> --typescript --tailwind --app --eslint` (App Router, src dir). Postgres via committed `docker-compose.yml` + Prisma (or the ORM named in decisions) with `pnpm dlx prisma migrate dev` as the migration step.
**Smoke test**: `pnpm build` exits 0 · `pnpm dev` serves `/` with real content (not the template hero — replace it as the first slice) · `pnpm test` runs · `pnpm dlx prisma migrate dev` applies.
**Resist adding**: tRPC/GraphQL layers, a component library beyond what the first slice imports, i18n scaffolding for languages that don't exist yet (exception: Lucas's house i18n pattern — EN original + first-open selector + `localStorage` — is a known requirement, scaffold it), an admin area.

## R02 — Vite SPA (client-only tool)

**When**: the whole product is client-side — calculators, editors, viewers, internal tools with no server truth.
**Create**: `pnpm create vite@latest <name> --template react-ts` (Vite 8.3.4, TS 7.0.2). State management: none until the first slice genuinely needs it.
**Smoke test**: `pnpm build` exits 0 · `pnpm preview` serves the built bundle · `pnpm test` runs.
**Resist adding**: a router with one route, Redux for one form, a fake backend layer "for later", SSR dreams.

## R03 — Astro content site (blog / docs / landing)

**When**: content is the product — articles, docs, marketing pages, portfolios.
**Create**: `pnpm create astro@latest` (Astro 7.3.8). Content collections for the writing; islands only where a page is genuinely interactive.
**Smoke test**: `pnpm build` exits 0 · the built `dist/` serves the index + one real content page · `pnpm test` runs.
**Resist adding**: a CMS integration before the tenth article, auth for comments nobody wrote, a framework island on a static page.

## R04 — Static one-pager (the honest page)

**When**: one page, today — launch pages, event pages, link-in-bio, "something exists at this URL".
**Create**: one `index.html` + one CSS file + one JS file, hand-written, zero build step. Deploy as static files.
**Smoke test**: the file opens in a browser from `file://` AND from a static server; links and forms actually point somewhere.
**Resist adding**: a bundler for one script, a framework, analytics beyond one script tag, font CDNs beyond two families.

## R05 — Hono API service (Node)

**When**: a small typed HTTP service — webhooks, internal APIs, glue between systems.
**Create**: Hono 4.13.13 on Node + TypeScript; one `src/index.ts` with `/healthz` from the first minute; `@hono/zod-validator` on inputs when the first real route lands.
**Smoke test**: `node --run build` (or tsc) exits 0 · the server boots and `curl localhost:PORT/healthz` returns 200 · the test runner runs.
**Resist adding**: a microservice split, an ORM for two tables, an API gateway, OpenAPI docs generation before there are three routes.

## R06 — FastAPI service (Python)

**When**: the domain is Python-shaped — ML adjacency, data work, scientific tooling — or the team is.
**Create**: `uv init` (uv 0.13.1) + FastAPI 0.143.1, `pyproject.toml` pinned; `/healthz` route; `ruff` + `pytest` as checks.
**Smoke test**: `uv run fastapi dev` boots and `curl localhost:8000/healthz` answers · `uv run pytest` passes · `uv run ruff check` exits 0.
**Resist adding**: Celery before there is a queue, SQLAlchemy models before there is a second table, a plugin architecture, Docker-in-Docker dev setups.

## R07 — Node CLI tool

**When**: the product is a command — generators, scrapers, fixers, linters for humans.
**Create**: package with a `bin` entry, TypeScript compiled or type-stripped, `commander`-style parsing only when flags exist; stdin/stdout discipline from the first command (exit codes are API).
**Smoke test**: `node dist/cli.js --help` exits 0 and prints usage · a real invocation on a real input produces the expected output · `pnpm test` runs.
**Resist adding**: interactive TUI prompts where flags would do, a config file format, plugin loading, shell-completion generation scripts.

## R08 — Chrome extension (Manifest V3)

**When**: the product lives inside the browser on pages the user already visits.
**Create**: Manifest V3 + Vite with `@crxjs` or the minimal official template; content script, popup, and background service worker as three clearly separated worlds from day one.
**Smoke test**: `pnpm build` produces `dist/` · loads unpacked in a real Chrome (`chrome://extensions`) · the popup opens and the content script logs on a real page.
**Resist adding**: a full React tree inside the popup, cross-browser build matrixes before Chrome works, permissions beyond what v1 uses (permissions are a trust budget).

## R09 — Chat bot (Discord / WhatsApp / Telegram)

**When**: the product is a presence inside a chat the user already lives in.
**Create**: the platform's official SDK/API, one command or event handler, persistent state in the chosen store from the first session that needs it, a `healthz`-equivalent (the bot connects and answers a ping).
**Smoke test**: the bot connects to the real platform (test guild/chat), answers its ping command, and restarts cleanly.
**Resist adding**: a command framework for one command, NLP routing before keyword routing fails, AI replies before the deterministic ones work.

## R10 — SaaS starter (don't rebuild the commodity)

**When**: the product needs auth + billing + admin + teams from day one — the commodity 80% of every SaaS.
**Create**: START from a maintained open-source starter (e.g. wasp-lang/open-saas, MIT, 16.1k★ — verified) or the vendor's official template; the project's job is the differentiating 20%, not re-implementing login and Stripe webhooks. Audit what the starter commits (deps, env, defaults) before building on it.
**Smoke test**: the starter's own demo flow runs locally end-to-end (sign up → in → the paid feature gate) BEFORE any customization; then every customization keeps it green.
**Resist adding**: hand-rolled sessions, hand-rolled subscription logic, a second auth provider "for choice", admin analytics dashboards with no users to analyze.

---

**The universal ending** (every recipe): smoke test green → `.env.example` + ignore verified → `CLAUDE.md`/`AGENTS.md` written (commands/stack/conventions/constitution/docs-index) → brain folder (context, intent, decisions, tasks) → first commit whose message says what the project IS. A recipe that ends before this ending didn't end.
