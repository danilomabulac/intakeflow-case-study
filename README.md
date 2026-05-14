# IntakeFlow AI Case Study

IntakeFlow AI is a private demo project for AI-assisted client intake automation. It turns repeated inquiries from forms, email, manual entry, or webhook-style inputs into structured, reviewable work items.

This public repository is an engineering case study. It documents the product problem, workflow design, architecture, AI processing boundary, human review loop, API shape, and safety considerations without publishing private source code, real client data, environment values, webhook secrets, or production details.

## What This Case Study Shows

- How AI can reduce manual triage without removing human control
- How repeated client inquiries can become structured intake records
- How AI summary, category, priority, requested service, and next action can support review
- How a reviewer can approve, edit, or track an intake item through a task lifecycle
- How a simple Next.js app can expose both UI and API routes for an MVP
- How external automation such as n8n can sit behind a controlled integration boundary
- How to keep AI demos public-safe with synthetic data and no private prompts or secrets

## Tech Stack

| Area | Technology |
| --- | --- |
| App framework | Next.js App Router |
| Language | TypeScript |
| UI | React, Tailwind CSS, lucide-react |
| API | Next.js route handlers |
| AI processing | External AI/n8n-style webhook boundary |
| Data | Demo store / future PostgreSQL or Supabase |
| Deployment direction | Vercel for app, managed backend/database later |

## Repository Guide

| Path | Purpose |
| --- | --- |
| [docs/product-overview.md](docs/product-overview.md) | Business problem, MVP scope, and product value |
| [docs/workflow.md](docs/workflow.md) | Intake capture, AI processing, review, task lifecycle |
| [docs/architecture.md](docs/architecture.md) | Next.js demo architecture and future production shape |
| [docs/frontend-overview.md](docs/frontend-overview.md) | Review dashboard and user experience |
| [docs/api-overview.md](docs/api-overview.md) | Public-safe API capability overview |
| [docs/ai-processing.md](docs/ai-processing.md) | AI extraction boundary and human-review design |
| [docs/data-model.md](docs/data-model.md) | Intake, AI output, task, and history concepts |
| [docs/deployment.md](docs/deployment.md) | Deployment direction and environment safety |
| [docs/security-and-public-safety.md](docs/security-and-public-safety.md) | What can be published and what stays private |
| [docs/lessons-learned.md](docs/lessons-learned.md) | Engineering lessons and tradeoffs |
| [diagrams/README.md](diagrams/README.md) | Planned public-safe diagrams |
| [screenshots/README.md](screenshots/README.md) | Planned sanitized screenshots |
| [demo/demo-video-link.md](demo/demo-video-link.md) | Planned public demo outline |

## Product Context

Many small businesses receive inquiries through websites, email, chat, social messages, or manual referrals. Those messages often need to be read, summarized, categorized, prioritized, assigned, and followed up.

The problem is not only receiving the message. The real operational cost is triage: deciding what the request means, how urgent it is, what service is being asked for, and what action should happen next.

IntakeFlow AI explores a practical AI-assisted workflow where AI drafts the structure, but a human reviewer still makes the final decision.

## Public Boundary

This repo does not include private source code, real client inquiries, real email addresses, real webhook URLs, API keys, automation credentials, `.env` values, production URLs, or private deployment details.
