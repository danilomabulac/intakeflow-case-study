# Deployment

IntakeFlow AI is currently suitable for a simple demo deployment as a Next.js application.

This public case study describes deployment direction without exposing real environment values, webhook URLs, AI provider keys, automation credentials, production URLs, or private infrastructure details.

## Demo Deployment

The demo can be deployed as:

```text
Vercel or similar Next.js host
    |
    v
Next.js app and route handlers
    |
    v
External AI or automation webhook
```

## Configuration Categories

Environment-specific configuration may include:

- AI processing webhook URL
- webhook secret
- notification integration URL
- future database connection string
- app base URL

These values must remain outside the public repository.

## Production Direction

A production-ready version would likely add:

- persistent database
- authentication
- workspace or tenant ownership
- durable audit log
- background notification jobs
- retry handling for webhook failures
- monitoring and error reporting

## Operational Checks

Before a public demo:

- verify the form submission flow
- verify AI processing fallback behavior
- verify review/approval actions
- confirm all sample data is synthetic
- confirm no browser dev tools or logs expose secrets
- confirm screenshots do not show private URLs or webhook values
