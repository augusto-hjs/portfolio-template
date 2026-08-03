# {{PROJECT_NAME}}

> {{ONE_LINE_PITCH}}  <!-- State the value, not the tech. e.g. "AI support agent that resolves 60% of tickets before a human sees them." -->

![Status](https://img.shields.io/badge/status-{{STATUS}}-3ECF8E?style=flat-square)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-4F46E5?style=flat-square)

<!-- HERO: the wow in ≤10s, above the fold -->
![{{PROJECT_NAME}} demo](assets/hero.gif)

▶ **[Watch the 90-second walkthrough]({{WALKTHROUGH_URL}})**

## Problem → Solution

**Problem.** {{PROBLEM_2_LINES}}

**Solution.** {{SOLUTION_2_LINES}}

**Outcome.** {{OUTCOME_METRIC}}  <!-- e.g. "Deflects ~60% of tier-1 tickets; avg response 4s vs 6h." -->

> **About the scenario.** Built for **◆ Meridian**, a fictional B2B SaaS used to demonstrate production-grade automation in a realistic context. No real client data.

## Architecture

![Architecture](assets/architecture.png)

<!-- Keep the canonical Mermaid source in docs/ARCHITECTURE.md and embed a rendered copy here, or inline the Mermaid block below. -->

```mermaid
flowchart LR
  A[{{TRIGGER}}] --> B[{{PROCESS}}]
  B --> C[{{AI_STEP}}]
  C --> D[{{STORE_OR_DELIVER}}]
```

Full walkthrough: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## Engineering

What makes this production-grade, not a demo:

- **Reliability** — {{RELIABILITY_NOTE}} <!-- error path, retries, idempotency -->
- **Observability** — {{OBSERVABILITY_NOTE}} <!-- structured logs, execution history -->
- **Correctness** — {{EVAL_NOTE}} <!-- eval/test + the number it produced -->
- **Cost control** — {{COST_NOTE}} <!-- batching, caching, model choice -->

Design decisions and trade-offs: [`docs/DECISIONS.md`](docs/DECISIONS.md).

## How it works

1. {{STEP_1}}
2. {{STEP_2}}
3. {{STEP_3}}
4. {{STEP_4}}

## Run it yourself

**Prerequisites:** {{PREREQS}} <!-- n8n (Cloud or self-hosted), Supabase project, Anthropic API key -->

1. Copy `.env.example` to `.env` and fill in the values.
2. Import `workflows/{{WORKFLOW_FILE}}.json` into n8n.
3. Set the credentials referenced by the workflow.
4. {{RUN_STEP}}

Detailed operations: [`docs/RUNBOOK.md`](docs/RUNBOOK.md).

## Results

{{RESULTS_TABLE_OR_BULLETS}}
<!-- Concrete numbers: time saved, eval accuracy, throughput. This is what recruiters remember. -->

## Stack & credits

- **Orchestration:** n8n
- **LLM:** Anthropic Claude
- **Data / vectors:** Supabase (Postgres + pgvector)
- {{OTHER_STACK}}

---

Maintained by **Augusto Henrique** — AI Automation Engineer · [github.com/augusto-hjs](https://github.com/augusto-hjs)

<details>
<summary>🇧🇷 Resumo em português</summary>

{{PT_BR_SUMMARY}}
</details>
