# API Overview

IntakeFlow exposes simple API capabilities around intake records.

This document describes the API at a public-safe capability level. It does not publish private source code, real webhook URLs, secrets, or deployment details.

## Capability Map

| Area | Representative capabilities |
| --- | --- |
| Intake list | Fetch current intake queue |
| Intake create | Submit new inquiry data |
| Intake detail | Fetch one intake item |
| Intake update | Save review edits or task changes |
| Intake approve | Mark AI output as reviewed/approved |
| AI processing | Send intake data to an AI/webhook processing boundary |

## Create Intake Flow

```text
Client submits inquiry
    |
    v
API validates basic fields
    |
    v
AI/webhook processing is requested
    |
    v
Structured AI draft is normalized
    |
    v
Intake item is created with task and history
    |
    v
Reviewer sees item in workspace
```

## Error Handling Ideas

The API should distinguish:

- missing required fields
- AI processing unavailable
- malformed AI response
- intake not found
- approval/update conflicts
- unexpected server errors

For a demo, graceful fallback messaging matters more than complex infrastructure.
