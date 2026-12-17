# Foundations — day-one quality wiring

> *Original for this repo (MIT), routing discipline from the collection's house style; the "each foundation names its proof" pattern follows genkovich/sdd's gate discipline (MIT), and the birth-wiring-not-retrofit ordering follows the collection's security skill precedent. Full credits: ATTRIBUTION.md.*

Foundations are the wires inside the walls: error handling, logging, the test harness, CI, and the baselines for security and design. They are cheap at birth and expensive as retrofits — every one of them is wired during creation, before features, each with a proof that it works. None of this is quality theater: a foundation that cannot demonstrate itself (a failing test that passes, a log line that appears, a CI run that goes green) is a config file, not a foundation.

## 1 · The birth wiring checklist

| Foundation | Wired as | Its proof |
| --- | --- | --- |
| Error boundary | one error path, one custom error type at the edge | a forced error produces the structured response, not a stack dump |
| Logging | one logger, structured (level + context fields) | a request produces one log line you'd actually grep |
| Test harness | runner configured + the smoke test in it | `test` exits 0 on the skeleton, fails when a check breaks |
| Checks | typecheck + lint + format, default rules | all exit 0 on the skeleton |
| CI-lite | ONE workflow: install → checks → test → build | a green run on the first push, watched until green |
| Env discipline | `.env.example` + `git check-ignore .env` | the ignore check literally returns the file |
| Security baseline | the birth lines of `security` (see §4) | trust boundary noted in decisions; no secret in git history |

One CI job, not twelve. One logger, not a logging strategy. The point at v0 is that the gates EXIST and are green — sophistication arrives with the load that demands it.

## 2 · Errors and logs

- Errors surface in exactly one place per runtime (the app's error boundary, the API's error middleware) — never swallowed, never `console.log`-and-continue.
- Fail loud in dev, graceful in prod: the same error path, different verbosity.
- Logs are structured and greppable (`{level, msg, requestId, ...}`), one line per event worth reading later. Logging everything is the same as logging nothing, at higher cost.
- The user-facing error message is written once, in the UI language (house i18n: English original, dictionary per language — SKILL.md) — error text is product text.

## 3 · The test harness grows from the smoke test

The scaffold's smoke test (build + boot + test + migrate) is promoted into the suite as the health check — the test that fails loudest when something structural breaks. The first vertical slice ships with the first real test of behavior. No coverage targets at v0: the bar is "every foundation has a test proving it, every feature slice ships a test of its criterion" — the craft of testing itself belongs to `craftsmanship` (test-craft) once the project is alive.

## 4 · The baselines route to the siblings

Foundations don't duplicate the collection's crafts — they wire the moment of their arrival:

- **Security baseline (birth wiring from `security`)**: trust boundaries named in an ADR (which parts face the internet, which touch secrets); auth chosen explicitly or explicitly none; dependencies pinned with lockfiles; `.env` never in history. Full hardening (`WRITE-SECURE`, threat modeling, pre-deploy gate) happens with `security` when the code grows — but the birth lines are laid HERE, because retrofitting auth/secret discipline into a live app is surgery.
- **Design baseline (birth wiring from `craftsmanship`)**: tokens decided once (type scale, spacing, colors, font) in one place; the first slice is checked against them. The craft of the design itself (`craft-details`, anti-slop) is `craftsmanship`'s job from the first pixel.
- **Research routing**: before any integration or unfamiliar stack choice mid-build, `research` runs the verification — foundations just record where the answers landed (ADR).

## 5 · Definition of wired

Each foundation's proof is a command that was run and whose output was read — pasted into the work, not asserted. "Configured vitest" is a claim; "vitest run → 1 passed (smoke)" is a fact. The scaffold is only handed off (see `handoff.md`) when every row of §1 has its fact.

## 6 · Anti-patterns

- **Retrofit security** — "we'll add auth before launch": retrofitting is surgery; birth wiring is 20 minutes.
- **Logging everything** — debug-level firehose committed to prod defaults.
- **CI cathedral** — a 12-job matrix on a project with zero users; one job that gates is worth twelve that don't.
- **Quality theater** — configs, hooks, and plugins that nobody runs; every foundation must be able to demonstrate itself on demand.
- **Framework for the future** — an abstraction layer "for when we scale", with one caller and zero load.
- **Testing the mocks** — tests that assert the scaffold's own placeholders; the smoke test tests reality, and so does everything after it.
