---
name: projects
description: "Project creation as a discipline: 'make me a project' becomes a repo that builds, boots, tests, and remembers. TRACK 1 INTAKE: one batched interview, product classification, well-defined intent (true when done / must not change / out of scope), zero-dangling (resolved/deferred with owner+date, never invented). TRACK 2 DECISIONS: boring-by-default stack (versions live-verified), ADR-lites, constitution, right-sized artifacts, ceremony-requires-need. TRACK 3 SCAFFOLD: done only when it builds, boots, tests, and migrates (green smoke test, never a folder tree), context in CLAUDE.md/AGENTS.md, env/secrets discipline, first commit after smoke test. TRACK 4 MEMORY & HANDOFF: brain folder (context/decisions/tasks), session-startup order, never mark done unverified, fresh-context review, sibling routing. Use for ANY project-creation request: 'make me a project', 'create a new app', 'scaffold X', 'I have an idea', 'what stack', 'new repo setup', 'build from scratch' — even 'build me something'."
version: 1.1.0
license: MIT for the synthesis; upstream content keeps its own licenses - see ATTRIBUTION.md
---

# projects — creation as a discipline: think first, prove the skeleton, remember everything

`projects` creates software the way a senior engineer starts a repo: the intent is written down before a single file exists, the stack is chosen boring and the deviations are recorded, the skeleton must prove itself with a green smoke test, and every durable decision lands in the repo so the fiftieth session is smarter than the first. The agent's default failure modes — unstated assumptions turned into code, dead folder-tree scaffolds, and amnesia between sessions — are each compensated by a specific gate.

**Coverage (from the skill description):** intake includes past-behavior-not-future-intent screening; decisions include a project constitution and right-sized artifacts (PRD only when more than one person must agree); scaffold wires passive context into CLAUDE.md/AGENTS.md and env/secrets discipline at birth; memory/handoff includes session-startup reading order, traceability between intent and tasks, and routing to sibling skills (research before building, craftsmanship while building, security before deploying).

## The projects contract

1. **Intent before artifacts.** Nothing is scaffolded until the intent is well-defined: what should be true when the work is done, what must not change, and what is out of scope — complete enough that someone else could build it without guessing, and no longer than that. A vague spec means the code will improvise; a bloated one means nobody reads it.
2. **Size the ceremony to the work.** Trivial tool → build now and state your assumptions in one paragraph. Small feature → an intent note. Real product → intake round + decisions + tasks. Planning is a dial, not a ritual — and the dial setting is itself stated out loud.
3. **Decisions are written down or they didn't happen.** Stack, data, auth, deploy target, quality bar — every durable choice lands in the repo (ADR-lites + the context file) at the moment it is made. Chat history is not memory; the repo is.
4. **The skeleton must prove itself.** A scaffold is done when it builds, boots, runs its (empty) test suite, and migrates if it has a database — verified by running the commands and reading the real output. A folder tree with no green smoke test is a mock, and is never called done.
5. **Vertical slice before horizontal layers.** One thin end-to-end path through the real stack beats a complete horizontal layer of empty folders. No DTO, mapper, service layer, or abstraction without a named current need — "we might need it later" is not a need.
6. **Boring by default, deviations explicit.** Proven stack defaults; novelty requires a written reason (and the user's awareness of its consequences). The user owns every override — the agent's job is making the consequences visible before the choice is locked.

## Routing table

Read only what the task needs:

| When | Read |
| --- | --- |
| Any greenfield request, or the user arrives with an idea/notes/PRD to shape | `references/intake.md` |
| Choosing stack, structure, or project principles; writing ADR-lites | `references/decisions.md` |
| Materializing the repo: creation order, smoke test, env discipline, AI context files | `references/scaffold.md` |
| Wiring durable memory: the brain folder, session startup, write-and-commit | `references/memory.md` |
| Day-one quality wiring: errors, logging, tests, CI-lite, security/design baselines | `references/foundations.md` |
| After the scaffold: tasks, fresh-context review, traceability, size escalation | `references/handoff.md` |
| Ready-to-adapt greenfield builds (R01–R10, each with its smoke test) | `references/recipes.md` |

## The one-glance path matrix

| Task | First call |
| --- | --- |
| "Make me a project/app for X" (nothing exists yet) | `intake.md` → `decisions.md` → `recipes.md` → `scaffold.md` |
| User arrives with notes / elevator pitch / PRD draft | `intake.md` SHAPE mode (classify product type, shape the intent) |
| "What should we build it with?" / stack question | `decisions.md` |
| "Set up / scaffold my project" (stack already decided) | `scaffold.md` (+ matching recipe) |
| "Continue my project" / new session on an existing repo | `memory.md` session startup |
| Wiring quality at creation (errors, tests, CI, baselines) | `foundations.md` |
| Planning what happens after the scaffold | `handoff.md` |

Rule of thumb: thinking work → intake then decisions; mechanical creation → recipe then scaffold; anything that touches an existing codebase's history → memory first. Never scaffold a stack the user didn't see named.

## The loop in one breath

**Listen** (brain dump, then ONE batched question round — past behavior, not future intent) → **Shape** (classify product type → write the intent: done-when / must-not-change / out-of-scope, zero dangling) → **Decide** (boring defaults, deviations get ADR-lites, principles get a constitution) → **Scaffold** (matching recipe → smoke test red → skeleton → smoke test green → first commit) → **Wire** (brain folder + foundations: env, errors, tests, CI-lite, baselines) → **Slice** (one vertical path end-to-end, with its test) → **Handoff** (tasks with criteria, next moves, deferred list — user runs it once themselves).

## House i18n pattern — Lucas (2026-12-17)

For Lucas's user-facing products, unless he says otherwise: **English is the
original/default language**, a language selector appears on first open, the
choice persists in `localStorage`, applies consistently across pages and
sessions, the selector stays reachable (settings/globe), `<html lang>`
follows the choice, and each language has one string dictionary with the
same keys (parity test). This overrides generic "PT-BR UI by default" and
"resist i18n scaffolding" advice for his products — the second language is
a known requirement, not speculation. Acceptance: first-open selector,
reload persistence, full-surface switch, no wrong-language flash, no
hardcoded UI strings outside the dictionaries.

## Hard rules

- Never scaffold on a vague idea — run the batched round first. The only exception is trivial work, and then the agent says the assumptions out loud instead.
- Never invent a requirement to fill a gap: mark `[ASSUMPTION]`, get it corrected, or defer it with an owner and a date. Zero dangling.
- A scaffold that hasn't built + booted + tested is a mock. Folder trees are not progress.
- No structure without a named need. When shapes diverge later, copy-construct; don't pre-split at birth.
- Every durable decision is committed the moment it's made — not batched at the end, not left in chat.
- Never create files the design doesn't list; never mark a task done without verifying its criterion; never implement a requirement that isn't in the intent.
- If two project documents disagree, that is a build failure of the docs: stop and reconcile — never silently pick the convenient one.
- The deploy button, the paid tier, the publish — the user's. The agent prepares everything up to it.
- Environment secrets: `.env` gitignored before the first commit, `.env.example` carries every variable with a comment, secrets never pasted into committed files.

## Where the collection fits

`projects` is the entry point of a keystone chain — creation routes to the sibling skills at their moments:

| Moment | Route to |
| --- | --- |
| Before building: validate the idea, research the stack, check what already exists | `research` |
| While building: design quality, code quality, prose and commits | `craftsmanship` (theskill repo) |
| Before first deploy: threat model, auth hardening, pre-deploy gate | `security` |
| UI animation and interaction polish | `motion` |
| Rendered video for the product (demo, launch, social) | `video` |
| 3D assets, product models, web 3D scenes | `threed` |

## Out of scope

- Deep code review of an existing codebase (`code-review` in the theskill repo) and ongoing craft during development (`craftsmanship`).
- Security hardening and audit of an already-built app (`security`) — here it is only the birth wiring.
- Executing research itself (`research`) — here it is only the routing decision.
- Legacy rescue of an inherited codebase: survey and threat-model it with `research`/`security`; this skill's intake still applies for new work on top.

## Sources

This skill is an original synthesis (MIT) merging upstream skills — `genkovich/sdd` (MIT), `nurettincoban/ai-prd-workflow` (MIT), `github/spec-kit` (MIT), `bmad-code-org/BMAD-METHOD` (MIT), `webdevtodayjason/context-forge` (MIT), `mohitagw15856/pm-claude-skills` (MIT), `mattgierhart/PRD-driven-context-engineering` (MIT), `FredAntB/Spec-Driven-Development` (MIT), `withkynam/vibecode-pro-max-kit` (MIT), `athola/claude-night-market` (MIT), `waynesutton/builder-skills` (Apache-2.0), `Klerith/fernando-skills` (MIT), plus concept-only credit to `zamesin/Next-Move-Theory-Canon-and-Skills` (CC BY-NC-SA — concepts acknowledged, content not merged), `hmohamed01/Claude-Code-Scaffolding-Skill` (no license — golden-check concept acknowledged, content not merged) and `anthropics/skills` (no license — the official SKILL.md format concept). Package versions live-verified 2026-10-15. Full credits and licenses: `ATTRIBUTION.md`.
