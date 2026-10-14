# Attribution & Sources

`projects` is an original synthesis commissioned for this repo: the intake discipline, decision framework, scaffold gates, memory architecture, handoff rules, and all ten recipes were merged and rewritten from upstream skills; the wording, structure, contract, hard rules, and the collection-routing table are original to this repo. Package versions were live-verified against npm and PyPI (15 October 2026). The synthesis, structure, and merged rule set are MIT. Upstream material retains its original license.

## Upstream skills (merged)

| Skill | License | What was merged |
| --- | --- | --- |
| [genkovich/sdd](https://github.com/genkovich/sdd) | MIT | The scaffold smoke-test anchor (build+boot+test+migrate as the only done-state), hard-refuse gates, the S-task creation order, zero-dangling resolution, classify-size escalation, handoff blocks, write-and-commit discipline, decide-adr pattern |
| [nurettincoban/ai-prd-workflow](https://github.com/nurettincoban/ai-prd-workflow) | MIT | The product-type classification table with visible/auditable skips, "decisions outlive the chat session" artifact chain, fresh-context review, workflow-status traceability, the self-check discipline behind handoff |
| [github/spec-kit](https://github.com/github/spec-kit) | MIT | The constitution concept (project principles written once), the specify→plan→tasks→implement convergence shape, the clarify-before-planning gate |
| [bmad-code-org/BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD) | MIT | The well-defined-intent definition (done-when / must-not-change / out-of-scope), right-sized planning paths, "PRD only when more than one person must agree", fast-path [ASSUMPTION] vs coaching path, the brain-dump opening, "turn unstated assumptions into code" framing |
| [webdevtodayjason/context-forge](https://github.com/webdevtodayjason/context-forge) | MIT | The AI-context surface (CLAUDE.md/AGENTS.md + docs index) wired at creation, "wired correctly the first time" scaffold philosophy |
| [mohitagw15856/pm-claude-skills](https://github.com/mohitagw15856/pm-claude-skills) | MIT | The brain-folder memory architecture (context/knowledge/decisions/stakeholders folders of plain markdown that skills read before answering and write to after), the end-of-session "propose what to remember" loop |
| [mattgierhart/PRD-driven-context-engineering](https://github.com/mattgierhart/PRD-driven-context-engineering) | MIT | Memory-as-infrastructure, the golden rule ("if it isn't in the memory infrastructure, it isn't true"), unique IDs (ADR/BR numbering) as referenceable decision nodes |
| [FredAntB/Spec-Driven-Development](https://github.com/FredAntB/Spec-Driven-Development) | MIT | Session-startup reading order, the hard constraints (never implement what isn't in requirements; never mark [x] without verifying; never guess when ambiguous) |
| [withkynam/vibecode-pro-max-kit](https://github.com/withkynam/vibecode-pro-max-kit) | MIT | The spec-for-a-human-reader rule (the user must be able to read the intent and say "yes, build that" — no stack names), mode separation between intent and implementation |
| [athola/claude-night-market](https://github.com/athola/claude-night-market) | MIT | Ceremony-requires-need (no DTO/mapper/layer without a named need; copy-construct on divergence), bounded autonomy (map + destination, not turn-by-turn) |
| [waynesutton/builder-skills](https://github.com/waynesutton/builder-skills) | Apache-2.0 | The passive-context-vs-invocation finding (Vercel agent-eval numbers: AGENTS.md + docs index outperforming skills-default), the docs-index pattern in the AI context file |
| [Klerith/fernando-skills](https://github.com/Klerith/fernando-skills) | MIT | "A spec is the contract that drives execution — if the spec is vague, the code improvises"; slow-during-definition, fast-during-writing |

## Concept-only credit (not merged)

Under these licenses or their absence, upstream **content** was not copied; specific **concepts** are acknowledged where used:

| Skill | License | Concept acknowledged |
| --- | --- | --- |
| [zamesin/Next-Move-Theory-Canon-and-Skills](https://github.com/zamesin/Next-Move-Theory-Canon-and-Skills) | CC BY-NC-SA 4.0 | Past-expenditure screening ("when did you last pay for/use/build X?" — never future intent), the Fake Job concept (intake.md §2) |
| [hmohamed01/Claude-Code-Scaffolding-Skill](https://github.com/hmohamed01/Claude-Code-Scaffolding-Skill) | none (all rights reserved) | Golden checks: verified scaffold output per stack (scaffold.md §3) |
| [anthropics/skills](https://github.com/anthropics/skills) | none at root (all rights reserved) | The official SKILL.md skill format this repo follows |

## Surveyed (read, not merged)

The ecosystem survey (16 GitHub search queries, 202 unique repos, 2026-10-15; 20 candidates cloned and read in full) also covered:

- [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) (MIT) — spec-driven alternative; philosophy ("fluid not rigid, built for brownfield") noted, content not needed.
- [001TMF/harness-forge](https://github.com/001TMF/harness-forge) (MIT) — meta-harness for optimizing agent scaffolds; out of scope (agent-side, not user projects).
- [giuseppe-trisciuoglio/developer-kit](https://github.com/giuseppe-trisciuoglio/developer-kit) (MIT) — 150+ skill plugin marketplace; surveyed for structure.
- [caliber-ai-org/ai-setup](https://github.com/caliber-ai-org/ai-setup) (MIT) — CLI keeping AI configs in sync with the codebase; tool, not mergeable methodology.
- [wasp-lang/open-saas](https://github.com/wasp-lang/open-saas) (MIT, 16.1k★) — pointed to in R10 as the maintained SaaS starter (license verified from clone; no content copied).
- [aakashg/pm-claude-code-setup](https://github.com/aakashg/pm-claude-code-setup) (MIT), [marconae/speq-skill](https://github.com/marconae/speq-skill) (MIT), [luckybajaj22031996/pm-ba-claude-skills](https://github.com/luckybajaj22031996/pm-ba-claude-skills) (MIT), [smartwhale8/claude-playbook](https://github.com/smartwhale8/claude-playbook) (MIT) — PM/spec-flavored; overlapping, no delta beyond the merged set.
- Excluded by license: [giancarloerra/SocratiCode](https://github.com/giancarloerra/SocratiCode) (AGPL-3.0, 3.3k★ — copyleft), [Digidai/product-manager-skills](https://github.com/Digidai/product-manager-skills) (NOASSERTION), [kaochenlong/spectra-app](https://github.com/kaochenlong/spectra-app) (NOASSERTION), [SpillwaveSolutions/sdd-skill](https://github.com/SpillwaveSolutions/sdd-skill) (no license), [gdarko/laravel-vue-starter](https://github.com/gdarko/laravel-vue-starter) (no license), [ChristopherKahler/skillsmith](https://github.com/ChristopherKahler/skillsmith) (no license), [coleam00/second-brain-starter](https://github.com/coleam00/second-brain-starter) (no license).

## Verification notes

- Licenses were read 1:1 from the LICENSE file of each clone (not from API metadata) on 2026-10-15.
- Package versions live-verified 2026-10-15: create-next-app 16.4.1, next 16.4.1, vite 8.3.4, astro 7.3.8, typescript 7.0.2, pnpm 12.11.2, hono 4.13.13 (npm); fastapi 0.143.1, uv 0.13.1 (PyPI).
- The Vercel agent-eval numbers in `scaffold.md` §4 are as reported by waynesutton/builder-skills' documentation citing Vercel's blog ("AGENTS.md outperforms skills in our agent evals", January 2026).
