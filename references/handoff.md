# Handoff — the loop after the scaffold

> *Merged and rewritten from: genkovich/sdd (handoff blocks, classify-size escalation), nurettincoban/ai-prd-workflow (workflow-status traceability, review in a fresh context), FredAntB/Spec-Driven-Development (task constraints). Full credits: ATTRIBUTION.md.*

The handoff is the artifact that makes the project survivable without this conversation: the state of the world written down, the next moves named, and the discipline that keeps later sessions honest. A creation is done when the repo is green, the memory is current, the tasks are current — and the user has run the thing themselves, once.

## 1 · The handoff block (what "done" reports)

End every creation or session with the same three-part block:

- **What I did** — the files created/changed, the checks run and their real output, the decisions recorded.
- **What's true now** — the green state (build/test/checks), what works end-to-end, what is intentionally deferred (the deferred list is a feature, not a confession).
- **Next moves** — at most 3, in dependency order, each one a task in `tasks.md` — never a 40-item backlog planned for the year. Plan the slice, not the future.

## 2 · Task discipline (tasks.md rules)

- Every task is a checkbox **with its acceptance criterion inline**: `- [ ] F-012 export CSV (criterion: 100-row export downloads and opens in Sheets)`.
- Never mark `[x]` without verifying the criterion — run the check, read the output. Done-by-recollection is not done.
- Never create files the design doesn't list or imply; never implement a requirement that isn't in `intent.md` (new ideas go through intake, not the keyboard).
- Tasks cite their intent item (`F-012`) and, when they touch a decision, its ADR — so traceability is structural, not aspirational.
- One task in progress at a time on the critical path; parallelism is a decision, not a default.

## 3 · Fresh-context review (before declaring a phase done)

Re-read `intent.md` against what was actually built — in a clean pass, as if you'd never seen the code: done-when items vs the running app, must-not-change invariants vs the diff, out-of-scope items vs anything that crept in. Two documents disagreeing is a build failure of the docs: stop and reconcile, never silently pick the convenient one. The highest-value findings are always the discrepancies between what the docs claim and what the code actually does.

## 4 · Traceability (workflow-status)

At any moment, the mapping must hold: every intent item → a task (or the deferred list), every task → a file or command, every ADR → the code that follows it. Gaps are named out loud ("F-007 has no task yet — deferred until auth"), never left to be discovered by archaeology. A one-command status check — `cat intent.md tasks.md` compared by eye — is the whole audit; if it needs a script, the files have grown wrong.

## 5 · Size escalation (scope changes are re-classified, not absorbed)

When "small" grows mid-build — a new module appears, auth shows up, a breaking change to the data model — stop and re-classify (the same dial from intake: trivial / small / real product). Amend `intent.md` and the affected ADRs, add tasks, then continue. Silent scope creep is how a two-day tool becomes a three-month system nobody decided to build. Re-classification is normal and cheap when it's explicit; it's fatal when it's silent.

## 6 · Definition of creation-complete

The whole loop (intake → decisions → scaffold → wire → slice) is done when:

1. The repo is green: build + tests + checks, and CI proved it once.
2. One vertical slice works end-to-end and has its test.
3. The brain is current: context, intent, decisions, tasks all reflect reality as of this commit.
4. **The user has run it themselves, once.** A project the owner has never booted is a demo, not a product.

## 7 · Anti-patterns

- **Done-by-file-existence** — "I created the component" with no running proof.
- **Scope creep via "while I'm here"** — the polite name for re-deciding the project alone.
- **The 40-task backlog at day one** — planning the year instead of the slice.
- **Tasks without criteria** — uncheckable, therefore never really done.
- **Handoff without state** — "done! ping me if anything breaks" as a substitute for the three-part block.
- **Deferred-in-secret** — cutting corners quietly and letting the user discover them in prod.
