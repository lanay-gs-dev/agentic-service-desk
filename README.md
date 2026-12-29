# Agentic Service Desk

A bounded tool-using agent for synthetic enterprise access requests and data quality incidents. Demonstrates state, tool selection, policy lookup, asset lookup, review routing and execution receipts.

```bash
python3 agent.py
python3 -m unittest discover -s tests -v
# Optional real local model tool selection; requires Ollama + llama3.2
python3 agent.py --ai
```

Default execution uses an explicit deterministic planner. `--ai` lets a local model choose each next tool using the evolving state. Tool outputs feed the next decision. The runtime validates the tool allowlist, ticket scope, prerequisites and six-step maximum independently of the model. There is no shell, email, cloud or source-system write tool. Output is a draft requiring human review; unknown owners block routing.

```mermaid
flowchart TD
    A[Synthetic ticket] --> B[Planner and state]
    B --> C[Allowlist and scope gate]
    C --> D[Policy lookup]
    C --> E[Asset lookup]
    D --> B
    E --> B
    C --> F[Evidence prerequisite gate]
    F --> G[Draft review action]
    G --> H[Human review and receipts]
```

## Limits

This demo uses synthetic records and read-only tools. It drafts a recommendation for a reviewer. It cannot grant access or update live tickets. Live Ollama inference requires a local model.
