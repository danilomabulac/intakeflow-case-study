# Data Model

The IntakeFlow data model is centered on intake records, AI output, task status, and history.

This document is conceptual and public-safe. It does not include private database schema, real data, or production records.

## Core Concepts

| Concept | Purpose |
| --- | --- |
| Intake request | Original inquiry from a person or system |
| Source | Website form, email, webhook, or manual entry |
| AI output | Summary, category, priority, requested service, next action |
| Task state | Operational status of the intake item |
| Reviewer edits | Human changes to AI-generated fields |
| History | Timeline of capture, AI processing, edits, and approval |

## Representative Intake Shape

```text
Intake
  id
  name
  email
  company
  source
  message
  receivedAt
  ai summary
  category
  priority
  requested service
  next action
  task status
  owner
  history
```

## Future Persistence

A production version should persist records in PostgreSQL or Supabase.

Future database concerns:

- user or workspace ownership
- immutable audit events
- task assignment
- notification delivery logs
- webhook processing attempts
- AI output versioning
- soft delete or archival
