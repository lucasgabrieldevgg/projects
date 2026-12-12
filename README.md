<p align="center"><img src="assets/logo.svg" width="72" alt="projects logo"></p>

# projects

> Project creation as a discipline — repos that build, boot, test, and remember.

**English** · [Português](README.pt-BR.md)

A big skill for **project creation** — turns "make me a project" into a repo that builds, boots, tests, and remembers. Born from merging the best project-creation/spec-driven skills found on GitHub into one discipline: the thinking before the code, the skeleton that proves itself, and the memory that outlives the session.

Uma big skill de **criação de projetos** — transforma "me cria um projeto" num repo que builda, sobe, testa e lembra. Nasceu do merge das melhores skills de project-creation/spec-driven encontradas no GitHub numa só disciplina: o pensamento antes do código, o esqueleto que se prova sozinho, e a memória que sobrevive à sessão.

```
O agente que cria projetos é brilhante numa sessão e amnésico na seguinte.
O ofício é construir o compensador: perguntas que previnem o retrabalho,
smoke tests que provam o esqueleto, e arquivos que lembram.

The project-creating agent is brilliant in one session and amnesiac in the
next. The craft is building the compensators: questions that prevent rework,
smoke tests that prove the skeleton, and files that remember.
```

## O que tem dentro / What's inside

| Peça / Piece | O que faz / What it does |
| --- | --- |
| **Intake** (`references/intake.md`) | A entrevista que previne retrabalho: uma única rodada em lote, classificação de tipo de produto com skips visíveis, a intent bem-definida (done-when / must-not-change / out-of-scope), zero pendências, passado e não futuro como evidência |
| **Decisions** (`references/decisions.md`) | Stack boring-by-default (versões verificadas 2026-10-15), ADR-lites de 10 linhas para cada desvio, a constituição do projeto, artefatos right-sized (PRD só quando mais de uma pessoa precisa concordar), regra anti-cerimônia |
| **Scaffold** (`references/scaffold.md`) | O esqueleto que se prova: smoke test verde (build + boot + test + migrate) como única definição de done, ordem de criação S1–S9, contexto passivo no CLAUDE.md/AGENTS.md, disciplina de env/secrets no nascimento |
| **Memory** (`references/memory.md`) | A pasta brain (context / intent / decisions / tasks em markdown puro sob versionamento): a regra de ouro ("se não está nos arquivos, não é verdade"), ordem de leitura por sessão, IDs para decisões duráveis |
| **Foundations** (`references/foundations.md`) | Qualidade no dia 1: erros, logs, harness de testes, CI-lite, baseline de segurança e design — cada fundação com a prova de que funciona |
| **Handoff** (`references/handoff.md`) | O loop pós-scaffold: tarefas com critérios, review em contexto limpo, rastreabilidade intent→tarefa→arquivo, escalonamento de escopo, criação-completa = usuário rodou uma vez |
| **Recipes** (`references/recipes.md`) | 10 builds greenfield prontos pra adaptar (R01–R10): Next.js, Vite SPA, Astro, one-pager, Hono, FastAPI, CLI, extensão Chrome, bot, SaaS starter — cada uma terminando no mesmo lugar: smoke test verde + primeiro commit |

## Como usar / How to use

Instale como skill de agente (Claude Code, GLM, Cursor via export) e invoque em qualquer pedido de criação: "me cria um projeto", "start a project", "scaffold X", "I have an idea for...". O router (`SKILL.md`) aponta a referência certa para o momento do trabalho.

Instale as skills irmãs da coleção para o roteamento completo: `research` (validar antes de construir), `craftsmanship` (qualidade durante), `security` (antes do primeiro deploy), `motion` / `video` / `threed` (recursos de domínio) — todas em github.com/lucasgabrieldevgg.

## Estrutura / Structure

```
projects/
├── SKILL.md              # router: contrato, matriz de caminhos, hard rules
├── references/           # intake · decisions · scaffold · memory · foundations · handoff · recipes
├── exports/projects.mdc  # export Cursor rules (forma condensada)
├── evals/evals.json      # 12 casos de avaliação
├── ATTRIBUTION.md        # créditos e licenças upstream completos
├── LICENSE               # MIT
└── README.md
```

## Atribuição / Attribution

Skill original (MIT) com merge de conteúdo upstream licenciado — `genkovich/sdd`, `nurettincoban/ai-prd-workflow`, `github/spec-kit`, `bmad-code-org/BMAD-METHOD`, `webdevtodayjason/context-forge`, `mohitagw15856/pm-claude-skills`, `mattgierhart/PRD-driven-context-engineering`, `FredAntB/Spec-Driven-Development`, `withkynam/vibecode-pro-max-kit`, `athola/claude-night-market`, `waynesutton/builder-skills` (Apache-2.0), `Klerith/fernando-skills` (MIT) — mais crédito concept-only a 3 fontes e ~15 surveyed. Cada referência carrega crédito inline; o export `.mdc` fecha com o rodapé de fontes. Lista completa com licenças verificadas 1:1 dos clones: `ATTRIBUTION.md`.
