# Workflow

IntakeFlow AI is centered on a human-in-the-loop workflow.

AI drafts the structure, but the reviewer stays responsible for approval and follow-up.

## Intake Capture

An intake item can come from:

- website form
- email
- webhook
- manual entry

Representative fields:

- name
- email
- company
- source
- message
- received time

## AI Processing

The AI processing step produces:

- summary
- category
- priority
- requested service
- next action

The result should be treated as a draft, not a final decision.

## Human Review

The reviewer can:

- inspect the original message
- review the AI summary
- edit extracted fields
- adjust category or priority
- approve the intake
- save review history
- move the task through statuses

## Task Lifecycle

Representative task statuses:

- New
- Reviewed
- In progress
- Waiting for client
- Closed

This gives the intake item a lightweight operational lifecycle without turning the MVP into a full CRM.

## Notification Or Integration

After intake processing, the system can notify a reviewer or downstream tool.

Possible integrations:

- email notification
- Telegram or Slack notification
- webhook to another system
- CRM task creation
- internal dashboard alert
