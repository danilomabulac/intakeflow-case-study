# Frontend Overview

The IntakeFlow frontend is a review workspace for client inquiries.

The UI is designed to show the full workflow clearly: capture a message, generate a structured AI draft, review it, and move it through a task lifecycle.

## Main UI Areas

| Area | Purpose |
| --- | --- |
| Intake form | Capture new inquiry details |
| Queue/sidebar | Browse submitted or demo intake records |
| KPI cards | Show new, high-priority, and reviewed counts |
| AI output panel | Show summary, category, priority, requested service, and next action |
| Review actions | Save edits or approve AI output |
| History log | Show capture, AI processing, review, and approval events |

## UX Goals

- keep the workflow understandable within one screen
- make AI output visibly reviewable
- avoid hiding the original message
- let the reviewer change category, priority, and task status
- show why the item is urgent or important
- make the demo understandable to non-technical clients

## Human-In-Control Design

The UI should not imply that AI makes final business decisions. The reviewer can inspect and change the AI output before approving.

That distinction is important for trust and for client-facing automation demos.
