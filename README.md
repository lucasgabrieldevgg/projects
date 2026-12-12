<p align="center"><img src="assets/logo.svg" width="72" alt="projects logo"></p>

# projects

> Project creation as a discipline — repos that build, boot, test, and remember.

**English** · [Português (BR)](README.pt-BR.md)

A big skill for **project creation** — turns "make me a project" into a repo that builds, boots, tests, and remembers. Born from merging the best project-creation/spec-driven skills found on GitHub into one discipline: the thinking before the code, the skeleton that proves itself, and the memory that outlives the session.

```
The project-creating agent is brilliant in one session and amnesiac in the
next. The craft is building the compensators: questions that prevent rework,
smoke tests that prove the skeleton, and files that remember.
```

## What's inside

| Piece | What it does |
| --- | --- |
| **Intake** (`references/intake.md`) | The interview that prevents rework: a single batched round, product-type classification with visible skips, a well-defined intent (done-when / must-not-change / out-of-scope), zero open questions, past — not future — as evidence |
| **Decisions** (`references/decisions.md`) | Boring-by-default stack (versions verified 2026-10-15), 10-line ADR-lites for every deviation, the project constitution, right-sized artifacts (a PRD only when more than one person needs to agree), anti-ceremony rule |
| **Scaffold** (`references/scaffold.md`) | The skeleton that proves itself: a green smoke test (build + boot + test + migrate) as the only definition of done, creation order S1–S9, passive context in CLAUDE.md/AGENTS.md, env/secrets discipline from birth |
| **Memory** (`references/memory.md`) | The brain folder (context / intent / decisions / tasks in plain markdown under version control): the golden rule ("if it's not in the files, it's not true"), per-session reading order, IDs for durable decisions |
| **Foundations** (`references/foundations.md`) | Day-1 quality: errors, logs, test harness, CI-lite, security and design baseline — each foundation with proof it works |
| **Handoff** (`references/handoff.md`) | The post-scaffold loop: tasks with criteria, review in a clean context, intent→task→file traceability, scope escalation, "creation complete" = the user ran it once |
| **Recipes** (`references/recipes.md`) | 10 ready-to-adapt greenfield builds (R01–R10): Next.js, Vite SPA, Astro, one-pager, Hono, FastAPI, CLI, Chrome extension, bot, SaaS starter — each ending in the same place: green smoke test + first commit |

## How to use

Install it as an agent skill (Claude Code, GLM, Cursor via export) and invoke it on any creation request: "start a project", "scaffold X", "I have an idea for...". The router (`SKILL.md`) points to the right reference for the moment of the work.

Install the sibling skills in the collection for full routing: `research` (validate before building), `craftsmanship` (quality during), `security` (before the first deploy), `motion` / `video` / `threed` (domain resources) — all at github.com/lucasgabrieldevgg.

## Structure

```
projects/
├── SKILL.md              # router: contract, path matrix, hard rules
├── references/           # intake · decisions · scaffold · memory · foundations · handoff · recipes
├── exports/projects.mdc  # Cursor rules export (condensed form)
├── evals/evals.json      # 12 evaluation cases
├── ATTRIBUTION.md        # full upstream credits and licenses
├── LICENSE               # MIT
├── README.md             # this file (English)
└── README.pt-BR.md       # Portuguese version
```

## Attribution

Original skill (MIT) merging licensed upstream content — `genkovich/sdd`, `nurettincoban/ai-prd-workflow`, `github/spec-kit`, `bmad-code-org/BMAD-METHOD`, `webdevtodayjason/context-forge`, `mohitagw15856/pm-claude-skills`, `mattgierhart/PRD-driven-context-engineering`, `FredAntB/Spec-Driven-Development`, `withkynam/vibecode-pro-max-kit`, `athola/claude-night-market`, `waynesutton/builder-skills` (Apache-2.0), `Klerith/fernando-skills` (MIT) — plus concept-only credit to 3 sources and ~15 surveyed. Each reference carries inline credit; the `.mdc` export closes with the source footer. Full list with licenses verified 1:1 from the clones: `ATTRIBUTION.md`.
