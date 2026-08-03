# Portfolio Template — AI Automation Engineering

> The single source of truth for how every project in my automation portfolio is built, documented, and presented. Clone this once per project so all repos look and read like one coherent system.

![Standard](https://img.shields.io/badge/portfolio-standard-4F46E5?style=flat-square)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)

Recruiters and hiring managers spend ~30 seconds on a profile. This template exists so that every project communicates its value in the first 10 seconds and proves engineering rigor consistently — same structure, same README shape, same visual identity, every time.

## Why a template

Three separate repos that *look* unrelated read as "hobby projects." Three repos stamped from one standard read as **a system built by an engineer who ships**. The template guarantees:

- **Consistency** — identical file tree, README section order, badges, and diagram style.
- **Speed** — no bikeshedding per project; clone, fill placeholders, done.
- **Signal** — every repo surfaces the same engineering evidence (reliability, observability, eval), which is what full-time reviewers actually screen for.

## What's inside

```
portfolio-template/
├── README.md                    # this file — how to use the standard
├── IDENTITY.md                  # visual identity: colors, badges, wordmark, framing
├── CHECKLIST.md                 # Definition of Done — quality gate before publishing
├── templates/
│   ├── README.template.md       # canonical 8-section project README
│   ├── ARCHITECTURE.template.md # Mermaid diagram + data flow
│   ├── DECISIONS.template.md    # ADR-lite (context → decision → consequence)
│   ├── RUNBOOK.template.md      # run/operate/troubleshoot
│   ├── env.example              # variables, zero real secrets
│   ├── gitignore                # rename to .gitignore when stamping
│   └── LICENSE                  # MIT
├── workflows/                   # exported n8n workflow JSON lives here per project
└── assets/                      # hero.gif, architecture.png, canvas screenshots
```

## How to stamp a new project

1. **Copy** the scaffold into a new repo folder:
   ```bash
   cp -r portfolio-template/ ../<project-name>/
   cd ../<project-name>/
   mv templates/gitignore .gitignore
   mv templates/README.template.md README.md
   mv templates/*.template.md docs/    # ARCHITECTURE/DECISIONS/RUNBOOK → docs/
   mv templates/env.example .env.example
   mv templates/LICENSE LICENSE
   rm -rf templates/
   ```
2. **Fill every `{{PLACEHOLDER}}`** in `README.md` and `docs/`.
3. **Build the workflow** in n8n, then export the JSON into `workflows/`.
4. **Record the demo** (see `IDENTITY.md` → Demo standard): one hero GIF (≤10s) + one 60–90s walkthrough.
5. **Run `CHECKLIST.md`** top to bottom. Do not publish until every box is checked.
6. **Add the project to the portfolio hub** (GitHub profile README + landing page).

## The engineering bar (non-negotiable in every project)

Every project must visibly demonstrate:

| Dimension        | What the repo must show                                              |
|------------------|---------------------------------------------------------------------|
| **Reliability**  | Error handling, retries, idempotency — an explicit error path       |
| **Observability**| Structured logging / execution history a reviewer can inspect       |
| **Correctness**  | An eval or test proving the AI/logic does what it claims            |
| **Cost control** | Batching, caching, or model choice rationale                        |
| **Docs**         | Architecture diagram + decisions a stranger can follow              |

## Conventions at a glance

- **README language:** English (target market). Optional PT-BR block at the end.
- **Diagrams:** Mermaid (renders on GitHub, no tooling required).
- **Secrets:** never committed. `.env.example` documents variables; real values stay local / in n8n credentials.
- **n8n canvas:** every block documented with sticky notes — the canvas must explain itself in a screenshot.
- **Commits:** conventional, present tense (`feat:`, `fix:`, `docs:`).

---

Maintained by **Augusto Henrique** — AI Automation Engineer · [github.com/augusto-hjs](https://github.com/augusto-hjs)
