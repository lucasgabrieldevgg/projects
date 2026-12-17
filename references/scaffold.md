# Scaffold — a skeleton that proves itself

> *Merged and rewritten from: genkovich/sdd (the green smoke-test anchor, hard gates), webdevtodayjason/context-forge (the AI-context surface wired at creation), waynesutton/builder-skills (passive context beats invocation — Vercel agent-eval numbers, Apache-2.0). Concept-only credit: hmohamed01/Claude-Code-Scaffolding-Skill (golden checks per stack — no license, content not merged). Full credits: ATTRIBUTION.md.*

A scaffold is not a folder tree; it is a **running system with empty features**. The discipline: write the smoke test first, materialize the skeleton, drive the smoke test green, commit. "The project doesn't build yet" is the red state; "builds, boots, tests, migrates" is the green state. There is no third state called "I created the files".

## 1 · Definition of done (the green smoke test)

A scaffold is done when ALL of these ran and their real output was read:

- **Builds** — the production build command exits 0.
- **Boots** — dev server (or the equivalent) starts and a real route answers.
- **Tests** — the test runner runs (even with one smoke test) and passes.
- **Migrates** — if there is a database, the migration tool runs against it.
- **Checks** — typecheck and lint exit 0 on the skeleton.

Scaffold tasks have no feature acceptance criteria, so the smoke test IS the anchor: red before the skeleton exists, green after. No per-folder TDD theatre for structural work — the smoke test is the whole proof.

## 2 · The creation order (S1–S9)

Run in order; each step's output is verified before the next:

1. **S1 — repo**: directory, `git init`, `.gitignore` FIRST (never after secrets exist), README stub with the one-paragraph what-and-why.
2. **S2 — smoke test (red)**: write the build+boot+test script before the project exists — it must fail now. This is the target.
3. **S3 — tooling**: package manager, framework via the official scaffold command (`create-next-app`, `npm create vite@latest`, `uv init`…), pinned versions, lockfile committed.
4. **S4 — smoke test (green)**: run it against the fresh skeleton. This is the moment the project becomes real.
5. **S5 — env discipline**: `.env` gitignored (verify!), `.env.example` with every variable + one comment each, nothing secret inside.
6. **S6 — checks**: typecheck + lint + format config — defaults, un-debated (see decisions.md §8).
7. **S7 — AI context**: `CLAUDE.md` / `AGENTS.md` written (§4 below).
8. **S8 — brain folder**: `context.md` + `decisions/` + `tasks.md` + `intent.md` (see memory.md).
9. **S9 — first commit** — only now, with a message that says what the project is, not "init".

A step that genuinely doesn't apply (no datastore → no migration) is **explicitly dropped with a stated reason** — never silently skipped.

## 3 · Golden checks (verify what you scaffolded)

Every recipe in `recipes.md` names its smoke test commands. Run them and read the actual output — paste the real lines into the work, not the expected ones. If the output was not read, the check did not happen. Where a stack has a generated default (Next.js's `/` route, Vite's placeholder, FastAPI's `/docs`), the check is that the default ANSWERS, then it gets replaced by the project's real index route as the first slice.

## 4 · Passive context beats invocation (wire CLAUDE.md/AGENTS.md at birth)

Agent-tooling research (Vercel agent evals, reported by builder-skills) measured configuration pass rates: baseline 53%, skills-with-default-behavior 53% (skills weren't invoked in 56% of cases where they existed!), skills+explicit-instructions 79%, **AGENTS.md with a docs index: 100%**. The lesson for a new repo: durable project knowledge must be **always present**, not invoked-on-demand.

So `CLAUDE.md`/`AGENTS.md` is written at scaffold time, 10–30 lines, never a novel:

```markdown
# <project> — <one line>
## Commands
- dev: `pnpm dev` · build: `pnpm build` · test: `pnpm test` · migrate: `pnpm db:migrate`
## Stack (decided, see decisions/)
Next.js 16 App Router + Postgres + Prisma · deploy: Vercel
## Conventions
- English-original UI with house i18n (selector on first open, `localStorage`, dictionary parity — see SKILL.md); English code and comments
- features in src/features/<name>/, shared only after 2nd importer
## Constitution
- tests gate merges · no dependency without an importer · errors surface, never swallowed
## Docs index
- intent.md (what we're building) · decisions/ (ADRs) · tasks.md (state)
```

The commands section matters most: every future session (this skill's memory startup included) reads it instead of rediscovering how to run the project.

## 5 · Env and secrets discipline at birth

- `.gitignore` covers `.env` **before** any secret exists — check with `git check-ignore .env`.
- `.env.example` is committed and carries every variable with a one-line comment (`DATABASE_URL= # local: docker-compose postgres`).
- Secrets are never pasted into files that get committed, never echoed in logs, never sent to third-party APIs uninvited.
- Local infra (database, cache) runs via committed `docker-compose.yml` — "works on my machine" is not a starter.

## 6 · Structure conventions

- Boring, predictable names (`src/`, `app/`, `features/`, `tests/`) — novelty in structure is a tax on every future session.
- Feature-first over layer-first: `src/features/<name>/` beats `src/controllers/` + `src/services/` + `src/repositories/` at v0.
- Shared code waits for its second importer (rule of two) — shared-on-first-use is how premature abstraction is born.
- The README answers "how do I run this" in its first 10 lines; everything else is below the fold.

## 7 · Anti-patterns

- **Folder-tree theater** — `src/` full of empty directories presented as progress.
- **Installing the universe** — dependencies with no importer in the code.
- **Config perfectionism** — debating lint rules longer than the app took to scaffold.
- **Commit before green** — "init" commits of a skeleton that never built.
- **`.env` committed "temporarily"** — there is no temporarily; rotate the secret anyway.
- **Scaffolding a stack the user never saw named** — the matrix in decisions.md is a proposal, not a decision, until the user confirms.
- **Skipping the smoke test because the scaffold command "surely works"** — generated defaults break too (ports, versions, Node mismatch); the check is cheap, the confidence is unearned.
