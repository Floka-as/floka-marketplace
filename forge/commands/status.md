---
name: status
description: Show active contracts, their progress, and evaluation verdicts.
---

# Forge: Status

Show a quick overview of what's in flight.

## Process

1. **List contracts**: Read all files in `.forge/contracts/`. For each, extract the name, goal, and count checked vs total criteria checkboxes.
2. **List evaluations**: Read all files in `.forge/evaluations/`. For each, extract the verdict.
3. **Display**: Format as a concise table.

## Output Format

```
## Forge Status

### Active Contracts
| Contract | Goal | Progress | Evaluation |
|----------|------|----------|------------|
| data-browser-filters | Filter entities by date range | 3/5 criteria | ACCEPT |
| agent-tool-retry | Add retry logic to query_entity | 0/4 criteria | — |

### Recent Evaluations
- **data-browser-filters**: ACCEPT (2026-04-01)
- **agent-tool-retry**: NEEDS WORK — 2 criteria failed (2026-03-31)
```

If `.forge/contracts/` doesn't exist, suggest the user run `/forge:contract <task>` to create their first contract.
