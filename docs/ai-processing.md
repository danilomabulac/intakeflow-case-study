# AI Processing

IntakeFlow AI uses AI as a drafting assistant for intake triage.

The AI output is useful because it turns unstructured messages into reviewable fields. It should not be treated as final without human review.

## Extracted Fields

Representative AI output:

- summary
- category
- priority
- requested service
- next action

## Categories

Common categories:

- Project inquiry
- Sales lead
- Support request
- Follow-up
- Spam

## Priorities

Common priorities:

- Low
- Medium
- High

## Integration Boundary

The demo supports an external AI or automation webhook boundary.

```text
Intake API
    |
    v
AI or n8n processing webhook
    |
    v
Normalized response
    |
    v
Review workspace
```

This keeps the app flexible. The AI provider or automation layer can change without rewriting the review workflow.

## Safety Notes

Public demos should use synthetic messages only.

Do not publish:

- real client inquiries
- real names or emails
- real webhook URLs
- AI provider keys
- private prompts containing client data
- automation platform credentials
