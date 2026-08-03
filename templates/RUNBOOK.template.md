# Runbook — {{PROJECT_NAME}}

How to run, operate, and troubleshoot this project.

## Prerequisites

- n8n (Cloud or self-hosted) — v{{N8N_VERSION}}+
- Supabase project with pgvector enabled {{IF_APPLICABLE}}
- Anthropic API key
- {{OTHER_PREREQS}}

## Setup

1. **Environment.** Copy `.env.example` → `.env` and fill values:
   ```
   {{ENV_VARS}}
   ```
2. **Database.** Run the migration / SQL in `docs/ARCHITECTURE.md` (Data model).
3. **Import workflow.** In n8n: *Workflows → Import from File* → `workflows/{{WORKFLOW_FILE}}.json`.
4. **Credentials.** Create the n8n credentials the workflow references ({{CREDENTIAL_LIST}}).
5. **Activate / test.** {{ACTIVATION_STEP}}

## Running

- **Trigger:** {{HOW_TO_TRIGGER}}
- **Expected result:** {{EXPECTED_RESULT}}
- **Where to see output:** {{OUTPUT_LOCATION}}

## Observability

- **Execution history:** n8n → Executions (filter by this workflow).
- **Logs:** {{LOG_LOCATION}}
- **Key metrics to watch:** {{METRICS}}

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| {{SYMPTOM_1}} | {{CAUSE_1}} | {{FIX_1}} |
| {{SYMPTOM_2}} | {{CAUSE_2}} | {{FIX_2}} |

## Eval / tests

- **How to run the eval:** {{EVAL_COMMAND_OR_WORKFLOW}}
- **Last result:** {{LAST_EVAL_RESULT}}
