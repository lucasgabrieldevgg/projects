# Memory — decisions outlive the session

> *Merged and rewritten from: mohitagw15856/pm-claude-skills (the brain folder), mattgierhart/PRD-driven-context-engineering (memory as infrastructure, unique IDs, the golden rule), FredAntB/Spec-Driven-Development (session startup order, hard constraints), genkovich/sdd (write-and-commit immediately). Full credits: ATTRIBUTION.md.*

The agent is brilliant in one session and amnesiac by the next. The fix is not a database, not a service, not an account: it is a **folder of markdown notes the skills read before they answer and write to after** — versioned with the code, visible in every diff, and readable by both the human and the agent. This is memory as infrastructure: the fiftieth session should be smarter than the first.

## 1 · The golden rule

**If it isn't in the memory files, it isn't true.** Chat history is not memory; a decision that only exists in yesterday's conversation is a hallucination waiting to happen. The corollary cuts both ways: anything written in the brain files is authoritative for every future session — so what gets written must be true.

## 2 · The minimal brain (4 files, no more)

```
brain/
  context.md     ← the map: product, stack, commands, conventions, constitution
  intent.md      ← the destination: done-when, must-not-change, out-of-scope
  decisions/     ← the why: ADR-lites (ADR-001…), one file per decision
  tasks.md       ← the state: checkboxes with criteria, in dependency order
```

That's the whole infrastructure. It grows by splitting (decisions get numbered files), never by stacking new kinds of files — a brain past ~10 files stops being read, and unread memory is decoration.

## 3 · Session startup (the reading order)

Every session on the project, before doing anything:

1. Read `context.md` — the map, the commands, the constitution.
2. Read `intent.md` — what done means.
3. Read `tasks.md` — find the first incomplete checkbox.
4. Announce what you're resuming, then do it. Don't ask "what should we work on?" — the files say.

If the files don't exist, the project hasn't been created properly — offer to run the creation loop (intake → decisions → scaffold). If they're stale, that's a build failure of the docs: stop and reconcile before writing code against remembered wrongness.

## 4 · Write-and-commit immediately

Every durable decision lands in the brain **the moment it is made**, in its own commit (`ADR-009: sessions over JWT, decided in chat 2026-10-15`) — never batched at the end of a session, never left "to write up later". Batching is how decisions evaporate: the session ends, the chat scrolls away, the choice becomes folklore.

At session END, the mirror move: propose what to remember from this session (user approves, agent appends). Memory changes are visible, reviewable commits — never silent mutation.

## 5 · IDs make decisions referenceable

Durable decisions get unique IDs (`ADR-007`, `BR-004`, `F-012` for features): when a later session cites `ADR-007`, it is retrieving a specific recorded decision, not guessing at vibes. IDs are cheap (an incrementing number), and they make disagreement precise — tasks can cite the intent item they implement (`F-012`), ADRs can supersede each other (`ADR-011 supersedes ADR-007`). The linked web of IDs across four files is the whole knowledge graph, in plain markdown, under version control.

## 6 · The hard constraints (what memory makes enforceable)

With the files in place, session discipline becomes checkable:

- Never implement a requirement that isn't in `intent.md` — new ideas go through intake, not through the keyboard.
- Never alter the data model without updating the decision first (ADR → code, never code → maybe-ADR).
- Never create files the design doesn't list or imply.
- Never mark a task `[x]` without verifying its criterion — run the check, read the output.
- Never guess when a requirement is ambiguous: the files are there precisely so you can ask a precise question instead.

## 7 · Anti-patterns

- **Memory as diary** — narratives of what happened instead of facts that remain true; the brain stores decisions, not sessions.
- **The brain that grew past reading size** — 30 files nobody opens; split, prune, or merge back to the 4-file core.
- **Writing memory after the work** — it's written during, at the moment of decision, or the moment passes.
- **Trusting the model to remember** — even a perfect memory dies at the next session boundary; the files don't.
- **Silent mutation** — memory edits without commits, so nobody can see what the agent decided to "remember".
- **Chat-as-memory** — "as we discussed yesterday" as an argument. If it mattered, it's a file; if it's not a file, it didn't matter.
