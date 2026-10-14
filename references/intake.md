# Intake — the questions that prevent the rework

> *Merged and rewritten from: nurettincoban/ai-prd-workflow (product-type table, visible skips), bmad-code-org/BMAD-METHOD (well-defined intent, fast/coaching paths), genkovich/sdd (zero-dangling resolution), withkynam/vibecode-pro-max-kit (the spec a human can read), Klerith/fernando-skills (slow definition, fast writing). Concept-only credit: zamesin/Next-Move-Theory-Canon-and-Skills (past-expenditure screening — CC BY-NC-SA, content not merged). Full credits: ATTRIBUTION.md.*

The intake exists because coding assistants are excellent at implementation and terrible at deciding what to build: they turn unstated assumptions into code, confidently. Intake is where the assumptions get surfaced instead. The discipline is deliberately slow during definition and fast during writing — the reverse of how agents naturally work.

## 1 · Size the interview first (the dial, stated out loud)

Before asking anything, classify the request and SAY the classification:

| Work | Ceremony | Interview |
| --- | --- | --- |
| Trivial (one-screen tool, throwaway script, obvious fix) | none | none — build now, assumptions stated in one paragraph for a veto |
| Small (single feature, one clear screen or endpoint) | intent note | one batched round, max 4–6 questions |
| Real product (users, data, auth, money, or long life) | spec-lite + decisions + tasks | one batched round, 6–10 questions |

If the intent is already well-defined — the user handed you a PRD, a tight pitch, or a spec — do not re-interview. Say what's missing, if anything, and move. Interviewing someone who already answered is how agents burn goodwill.

## 2 · The one-batched-round rule

Open with the brain dump: "tell me everything and point me at any files you have" — then read what they pointed at, and only then ask. One batch, grouped, every question carrying a recommended default so the user can answer "default, default, mine: X, default":

1. **Purpose** — what should be true when this is done? Who is it for?
2. **Reality** — what exists already (accounts, repos, data, designs)? What have they actually used or paid for in this space?
3. **Scope** — the one thing it must do first; the things explicitly NOT in v1.
4. **Constraints** — budget, deadline, hosting preferences, languages (UI language ≠ dev language), devices.
5. **Content & data** — who provides text/images? What data is stored? Who owns it?
6. **Taste** — two or three references they like (sites, apps) — never "what style do you want?" in the abstract.

Never drip questions across turns. Never re-ask what an artifact already answered. Depth beyond this round comes from coaching mode on thin answers, not from a second interrogation.

**Past behavior, not future intent** (concept credited to the Next-Move canon): when validating that the product idea is real, ask "when did you last use / pay for / build something like this?" — not "would you use it?". Future-tense enthusiasm with no past commitment is the most expensive thing to build for. This is the user's project, so the screening is gentle — but a user who has never touched the domain should know that before the stack is chosen.

## 3 · Classify the product type (and make the skips visible)

Classify as one of: **web app · content site · mobile app · library/SDK · CLI · service/API · data pipeline · game · bot**. A product that combines types takes the checks of each. Then apply only the checks that fit:

| Type | Probe | Usually skip |
| --- | --- | --- |
| web app | auth and sessions, authorization per resource, data model and migrations, accessibility, responsive layout, page-load budget, SEO for public pages | binary size, offline sync |
| content site | content model, build vs runtime, SEO, analytics, RSS, i18n | auth (unless comments/members), state management |
| mobile app | offline behavior, OS permissions, store review rules, device support, push, update strategy | SEO, browser support |
| library/SDK | public API surface, semver and deprecation policy, peer-dependency ranges, bundle size, type quality | infrastructure, scalability, auth |
| CLI | command and flag design, exit codes, stdout vs stderr, piping, config precedence, cross-platform shells, install/upgrade | UI design, SEO, sessions |
| service/API | contracts and versioning, auth, rate limiting, idempotency, observability, data retention | UI, responsive design |
| data pipeline | schemas and evolution, quality checks, idempotent re-runs, late/duplicate data, PII, cost | UI, sessions |
| game | core loop, frame budget, target hardware, input, save/load, progression | SEO, CRUD logic |
| bot | permissions and scopes, rate limits, persistence between messages, moderation/abuse | UI design, SEO |

Record the type and every skipped check with a one-line reason in the intent doc. Skipping must be visible and auditable, never silent — a generated "no security concerns" for a project where the check doesn't apply manufactures false confidence.

## 4 · The well-defined intent (the artifact)

The interview's output is `intent.md` — one page, written for a **human reader**: the user must be able to read it and say "yes, build that" before any approach or code is chosen. No library names, no file paths, no schema decisions — those belong to decisions. It carries:

- **Done-when** — what should be true when the work is finished, in business-observable terms.
- **Must-not-change** — the invariants (existing behavior, brand, data, integrations that are off-limits to alter).
- **Out of scope** — the explicit v1 line, including the tempting adjacent features named and deferred.
- **Product type + visible skips** (§3).
- **Assumptions ledger** — every `[ASSUMPTION]` the agent made in fast-path mode, listed for a batch veto.
- **Open questions** — each with an owner and a date. Zero dangling: every point ends resolved or deferred-with-owner, none left silently open.

Two modes for getting here (both end at the same artifact): **fast path** — batch remaining gaps into one or two questions, draft the whole document with `[ASSUMPTION]` tags for the user to correct; **coaching path** — pull the thinking out section by section, pushing back where an answer is thin ("what happens when it fails?", "who deletes a record?", "why this and not the simpler thing?"). Pick per user: impatient builders get fast path; first-products get coaching.

## 5 · Anti-patterns

- **Drip interrogation** — questions across many turns; each extra round halves the user's goodwill.
- **Spec theater on trivial work** — a PRD for a one-screen tool is how process gets hated.
- **Writing the intent for the engineer** — stack names leaking into a document the user is supposed to approve.
- **Inventing answers** — a genuinely open point gets deferred with an owner, never guessed. A fabricated requirement is worse than a missing one.
- **Interviewing artifacts** — asking what the handed-over PRD already says. Read first, then ask only what's missing.
- **Future-intent validation** — building for "I would definitely use this" with no past behavior behind it.
