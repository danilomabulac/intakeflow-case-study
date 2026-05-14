# Architecture

IntakeFlow AI is currently shaped as a compact Next.js demo application. The frontend workspace and API routes live in one app so the workflow can be demonstrated quickly.

## Current Demo Architecture

```text
Browser UI
    |
    v
Next.js App Router
    |
    | route handlers
    v
Intake API
    |
    | optional AI/n8n webhook
    v
AI processing boundary
    |
    v
Structured intake response
```

## Main Boundaries

| Boundary | Responsibility |
| --- | --- |
| Intake workspace UI | Submit inquiry, review AI output, approve or edit |
| Intake API routes | List intakes, create intake, fetch/update intake, approve intake |
| Intake model | Categories, priorities, sources, task statuses, history |
| AI processing boundary | External webhook-style AI automation |
| Demo store | Holds sample/demo intake data for the prototype |

## Why This Shape Fits The Demo

The goal is to demonstrate business value quickly:

- small surface area
- visible workflow
- easy demo path
- no unnecessary infrastructure before the concept is validated
- enough API structure to show backend thinking

## Future Production Shape

A production-ready version would likely add:

- PostgreSQL or Supabase persistence
- authenticated users
- organization or workspace ownership
- durable audit logs
- background jobs for notifications
- retry handling for AI/webhook failures
- role-based reviewer access
- integration-specific adapters

The demo intentionally keeps those concerns visible but not overbuilt.
