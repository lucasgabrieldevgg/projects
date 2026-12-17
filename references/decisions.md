# Decisions — boring by default, deviations explicit

> *Merged and rewritten from: github/spec-kit (constitution), bmad-code-org/BMAD-METHOD (right-sized artifacts, intent-first routing), athola/claude-night-market (ceremony-requires-need, bounded autonomy), genkovich/sdd (decide-adr pattern). Full credits: ATTRIBUTION.md.*

Decisions happen twice: once in the chat, once in the repo. Only the second one counts. This reference fixes what gets decided at creation, what the defaults are, and how deviations are recorded — so the stack is a written choice, not an accident.

## 1 · The creation decision set

At project birth, exactly six decisions are load-bearing. Everything else is deliberately deferred:

| Decision | Question it answers | Reversibility |
| --- | --- | --- |
| Stack | language + framework per product type | medium — costly late, cheap now |
| Data | what is stored, where, who owns it | low — migrations are surgery |
| Auth | none / provider / sessions (only if the product needs it) | low — retrofitting auth is surgery |
| Deploy target | where it lives and who pays for that | high |
| Quality bar | what gates a change (tests, review, CI) | high |
| Constitution | the 5–8 project principles | medium |

Decide the irreversible ones (data, auth) with care and the reversible ones (styling, state management, folder layout) with speed. The classic failure is the inverse: three debates on CSS approach while the data model was never discussed.

## 2 · The boring-by-default matrix

Defaults per product type — chosen for ecosystem maturity, hiring pool, and agent-friendliness (frameworks agents write well). Versions live-verified 2026-10-15:

| Product type | Default stack | Notes |
| --- | --- | --- |
| Web app | Next.js 16.4.1 (App Router) + TypeScript 7.0.2 + Tailwind + Postgres | the default of defaults; deploy target Vercel or self-host |
| Client-only tool / SPA | Vite 8.3.4 + TypeScript | when there is no server at all |
| Content site / blog / docs | Astro 7.3.8 | content-first, ships static |
| Service / API (JS) | Hono 4.13.13 on Node | small, typed, testable |
| Service / API (Python) | FastAPI 0.143.1 + uv 0.13.1 | typed endpoints, automatic docs |
| CLI | Node + TypeScript, one bin entry | distribute via npm |
| Package manager | pnpm 12.11.2 (or npm if team prefers) | lockfile committed either way |
| SaaS with auth+billing+admin | a maintained starter (e.g. wasp-lang/open-saas, MIT, 16k★) | never hand-roll auth+billing+admin at v0 |

Deviation from the default is always allowed and never silent: it takes an ADR-lite (§4) and the user hearing the trade in one sentence. Resume-driven development — choosing the stack to learn it rather than to ship it — is the user's right, and the ADR is where they own it.

## 3 · Right-sized artifacts (don't write the PRD nobody reads)

| Artifact | When | Size |
| --- | --- | --- |
| Intent note | small work | half a page (done-when + out-of-scope) |
| Spec-lite | real product | the `intent.md` from intake, 1–2 pages |
| PRD | only when **more than one person must agree** on what the product is, or **more than one epic must not diverge** | as long as it needs, and no longer |
| ADR-lite | every deviation | 10 lines |
| Constitution | every project | 5–8 bullets |

A PRD written for a solo build is process theater; a spec-less multi-person product is drift. The multi-epic case runs one spec per epic with the PRD as the source, not one giant plan.

## 4 · The ADR-lite (10 lines, in the repo, forever)

For every deviation and every load-bearing decision:

```markdown
## ADR-007 — Postgres over SQLite for v1
- Context: multi-user writes from day one, will deploy managed.
- Decision: Postgres (Neon) from the start.
- Consequences: + concurrent writes safe; − local dev needs the container
  (docker-compose committed); migration to another provider stays open.
- Decided: 2026-10-15, by <user> (owner), during intake.
```

The one-question test for whether a decision needs an ADR: *will a future session ask "why is it like this?"* If yes, write it down. If the answer is "because everyone does", the default matrix already covers it.

## 5 · The constitution (write once, amend rarely)

Five to eight project principles that gate every later change — the project's laws, kept in `context.md`:

- What gates a merge (tests green? typecheck? one human review?)
- What is always true (accessible contrast? house i18n EN-original? no tracking? offline-first?)
- What is never added (no service without a health check; no dependency without an importer; no auth shortcut "just for now")

The constitution is short because it is read at every session start (see `memory.md`) — a constitution nobody re-reads is decoration.

## 6 · Ceremony-requires-need (the anti-overengineering rule)

**No DTO, mapper, command object, service layer, microservice, or abstraction without a named, current need.** "We might need it later" is not a need — later is cheap, and this rule is what keeps it cheap.

- If objects look the same in every layer, use the same object. One concrete shape passing through is a legitimate starting state, not technical debt.
- When shapes diverge, copy-construct: the old object becomes the view shape, a constructor maps the fields that differ. Never pre-split.
- Name the need in the PR/commit: any new boundary states which need created it. A reviewer who cannot find the need deletes the ceremony.

This is a scaffolding rule, not a laziness rule: design for the future, build for now, and avoid structure you cannot back out of.

## 7 · Bounded autonomy (how to hand work to the build phase)

Decisions say **what must hold** (the destination and the boundaries), not how to code the route. The implementing session can see the situation; the decision author could not. So decisions are written as maps ("errors must surface in one place, logs structured, no silent catches") rather than turn-by-turn directions ("create src/errors/handler.ts with a BaseError class and…"). Instructions that double compliance also double damage where they don't fit — write the invariant, let the builder choose the road.

## 8 · Anti-patterns

- **Decision by default-silence** — choosing by not choosing (skipping the deploy conversation until the day before launch).
- **ADR theater** — a 2-page template for "we use Tailwind". The 10-line ADR exists so it's cheap enough to always happen.
- **Constitution inflation** — 40 principles means none.
- **Debating reversible choices** while the data model goes undiscussed.
- **Secret stack switches** — the agent picking a framework the user never saw named.
- **Premature structure** — entities/repositories/use-cases folders at v0 with one model and zero users.
