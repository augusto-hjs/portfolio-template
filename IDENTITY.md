# Visual Identity & Presentation Standard

One look and feel across every repo, the portfolio hub, the landing page, and the CV. Consistency is the signal.

## 1. Author identity

- **Name:** Augusto Henrique
- **Title:** AI Automation Engineer
- **GitHub:** [augusto-hjs](https://github.com/augusto-hjs)
- **Footer (every project README):**
  `Maintained by **Augusto Henrique** — AI Automation Engineer · [github.com/augusto-hjs](https://github.com/augusto-hjs)`

## 2. The fictional company (narrative glue)

All portfolio projects solve problems for the **same fictional B2B SaaS company** so the portfolio reads as one connected case: *"I built the AI automation stack for this company."*

- **Company:** **Meridian** — a fictional B2B SaaS (project & analytics platform).
- **Mark:** `◆ Meridian`
- **One-liner used in READMEs:** *"Meridian is a fictional B2B SaaS used to demonstrate production-grade automation in a realistic context."*
- Every project README carries a short **"About the scenario"** note pointing to Meridian, so reviewers understand it's a deliberate, coherent narrative — not disconnected toys.

> Rename `Meridian` globally if a better name emerges — but change it *everywhere* at once.

## 3. Color

| Token            | Hex       | Use                                  |
|------------------|-----------|--------------------------------------|
| Accent (primary) | `#4F46E5` | Badges, headings accents, links      |
| Ink              | `#0F172A` | Text on light                        |
| Slate            | `#64748B` | Secondary text                       |
| Surface          | `#F8FAFC` | Backgrounds                          |
| Success          | `#3ECF8E` | "Live" / passing states              |

## 4. Badges (shields.io, `flat-square`)

Put these directly under the H1 of every project README. Use only the ones the project actually uses.

```
![Status](https://img.shields.io/badge/status-live%20demo-3ECF8E?style=flat-square)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![Postgres](https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-4F46E5?style=flat-square)
```

Status values: `live demo` · `recorded demo` · `wip`.

## 5. Diagrams

- **Tool:** Mermaid only (renders natively on GitHub).
- **Direction:** left-to-right (`flowchart LR`) for pipelines; top-down for decision logic.
- **Style:** label every node with its role; group with subgraphs (Ingest / Process / Store / Deliver).
- Keep one canonical architecture diagram in `docs/ARCHITECTURE.md`, embedded in the README.

## 6. Screenshots & canvas

- **n8n canvas:** zoom so all nodes + sticky notes are legible; light theme; crop tight.
- **Frame:** no OS chrome, no personal data. Filename: `assets/canvas.png`.
- **Consistency:** same zoom level and light theme across all three projects.

## 7. Demo standard (per project)

| Asset            | Spec                                                                 |
|------------------|----------------------------------------------------------------------|
| **Hero GIF**     | ≤10s, ≤5 MB, shows the "wow" (input → AI result). `assets/hero.gif`   |
| **Walkthrough**  | 60–90s screen recording: problem → run → result → code/canvas tour   |
| **Tool**         | ScreenToGif (Windows, free) for GIF; any recorder for the video      |
| **Intro/outro**  | Consistent title card: `◆ Meridian — <Project> · Augusto Henrique`   |

Hero GIF goes **above the fold** in the README (right after badges).

## 8. Voice

- Concise, outcome-first. Lead with what it does and the ROI, not the tech.
- Active voice, present tense. No emojis in body copy (badges only).
- Every claim is backed by something inspectable (a diagram, an eval number, an execution log).
