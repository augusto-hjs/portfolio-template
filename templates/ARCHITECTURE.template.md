# Architecture — {{PROJECT_NAME}}

## Overview

{{ONE_PARAGRAPH_OVERVIEW}}

## Diagram

```mermaid
flowchart LR
  subgraph Ingest
    A[{{TRIGGER}}]
  end
  subgraph Process
    B[{{VALIDATE_OR_PARSE}}]
    C[{{AI_STEP}}]
  end
  subgraph Store
    D[({{STORE}})]
  end
  subgraph Deliver
    E[{{DELIVERY}}]
  end
  A --> B --> C --> D --> E
  C -. on error .-> X[Error handler]
```

## Data flow

| Step | Node / Component | Input | Output | Notes |
|------|------------------|-------|--------|-------|
| 1 | {{NODE_1}} | {{IN_1}} | {{OUT_1}} | {{NOTE_1}} |
| 2 | {{NODE_2}} | {{IN_2}} | {{OUT_2}} | {{NOTE_2}} |
| 3 | {{NODE_3}} | {{IN_3}} | {{OUT_3}} | {{NOTE_3}} |

## Data model

<!-- If using Supabase/Postgres, document the tables and vector columns. -->
```sql
{{SCHEMA_SNIPPET}}
```

## Failure modes & handling

| Failure | Detection | Handling |
|---------|-----------|----------|
| {{FAIL_1}} | {{DETECT_1}} | {{HANDLE_1}} |
| {{FAIL_2}} | {{DETECT_2}} | {{HANDLE_2}} |

## Scaling & cost notes

{{SCALING_NOTES}}
