# Definition of Done — Quality Gate

Run this top to bottom before a project is considered "published." A project is either **100% done** or **not on the hub**. No half-finished repos in the portfolio.

## Structure
- [ ] File tree matches the standard scaffold (`README.md`, `workflows/`, `docs/`, `assets/`, `.env.example`, `LICENSE`, `.gitignore`)
- [ ] `.gitignore` present; `.env` and any secrets are ignored
- [ ] `LICENSE` (MIT) present with correct year and name

## README (the 10-second test)
- [ ] H1 + one-line pitch that states value, not tech
- [ ] Badge row (status + real stack only)
- [ ] **Hero GIF above the fold** (≤10s, ≤5 MB)
- [ ] Problem → Solution in ≤3 lines with a concrete ROI/outcome
- [ ] All 8 canonical sections present, in order
- [ ] Zero `{{PLACEHOLDER}}` tokens left
- [ ] Reads correctly in English

## Documentation
- [ ] `docs/ARCHITECTURE.md` has a Mermaid diagram that renders on GitHub
- [ ] Architecture diagram embedded in the README
- [ ] `docs/DECISIONS.md` has ≥2 ADR-lite entries (real trade-offs)
- [ ] `docs/RUNBOOK.md` lets a stranger run it end to end

## Engineering evidence (the bar)
- [ ] **Reliability:** explicit error path (Error Trigger / retry / idempotency) visible in workflow + documented
- [ ] **Observability:** structured logging or inspectable execution history described
- [ ] **Correctness:** an eval or test with a stated result/metric
- [ ] **Cost control:** batching/caching/model choice rationale noted

## n8n
- [ ] Workflow exported to `workflows/*.json`, re-importable
- [ ] Every block documented with sticky notes on the canvas
- [ ] `assets/canvas.png` captured (light theme, tight crop, legible)
- [ ] No secrets or real credential values in the exported JSON

## Demo
- [ ] `assets/hero.gif` present and linked in README
- [ ] 60–90s walkthrough recorded and linked
- [ ] Consistent title card (`◆ Meridian — <Project> · Augusto Henrique`)

## Privacy (hard rule)
- [ ] No reference to the agency, the partner, or the 18 agency workflows
- [ ] No real client data; the Meridian scenario is clearly fictional
- [ ] Portfolio infra (n8n Cloud, Supabase) isolated from agency infra

## Distribution
- [ ] Repo is public
- [ ] Linked from the GitHub profile README hub
- [ ] Linked from the landing page
- [ ] Added to LinkedIn "Featured"
