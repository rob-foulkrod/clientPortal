# Feature Draft: Asynchronous report generation, delivery and status tracking

| Field | Entry |
|---|---|
| Work item type | Feature |
| Proposed parent | [Epic 5622: Business request: flexible, self-service client reporting](https://dev.azure.com/classroomDemos/ClientPortal/_workitems/edit/5622) |
| Status | Draft for PO review; not approved to write |
| Source | [Client Reporting PRD, F3 / section 4.3](../../prd/client-reporting.md#43-f3--asynchronous-report-generation-delivery-and-status-tracking) |
| R1 boundary | Scheduled Membership Summary status and in-portal retrieval only (F3.2) |

## Description

As an authorized report viewer, I want to leave the portal task and return to see the status of a scheduled Membership Summary run and retrieve ready output so that I can complete reporting without waiting on the page.

## Scope

- Show scheduled run status as pending, ready or failed after portal navigation.
- Allow eligible users to retrieve ready output in the portal, subject to current entitlement and expiry.
- Reuse existing asynchronous generation and respect existing access rules and peak capacity limits.

## Exclusions

- General on-demand status tracking (F3.1); coordinate its scope with existing reliability work before implementation.
- A second reporting service, new notifications, performance guarantees or email delivery.
- A Support-only status view (F4.3).

## Proposed child story

- [04 - Return to scheduled report status and ready output](../stories/04-view-scheduled-report-status.md)

## Dependencies and decisions

- Depends on scheduled runs from F2, existing workers #5449, retrieval controls in F4 and file-expiry behavior.
- Coordinate status persistence with active #5584 and #5560; avoid duplicating general on-demand visibility.
- Confirm which viewers can see each run, status-history retention, presentation of missed/disabled occurrences and status-service failure behavior.
- Do not add a new notification or expand status to on-demand reports without a separate scope decision.

## Measures

Scheduled failure rate is measured under PRD M3 with F2: target <=5% of actual attempts over the post window; missed and disabled occurrences are reported separately. M4 on-demand time-to-ready is an evaluation guardrail and not an implementation commitment in this feature.

## Feature split rationale

No split proposed. F3.2 scheduled status and retrieval are one user journey and share the same scheduled-run lifecycle. F3.1 is intentionally excluded from R1 rather than split into another R1 feature.

## Readiness

Feature is a proposal, not sprint-ready scope. Resolve viewer/access and status-history questions, confirm dependencies and coordinate overlap with existing work before sizing. This draft does not create or modify any work item.

## Tag

`ai-drafted`
