# Feature Draft: Saved and scheduled reporting

| Field | Entry |
|---|---|
| Work item type | Feature |
| Parent | [Epic 5622: Business request: flexible, self-service client reporting](https://dev.azure.com/classroomDemos/ClientPortal/_workitems/edit/5622) |
| Status | Published as [Feature #5639](https://dev.azure.com/classroomDemos/ClientPortal/_workitems/edit/5639) on 2026-12-10; New, not sprint-ready |
| Source | [Client Reporting PRD, F2 / section 4.2](../../prd/client-reporting.md#42-f2--saved-and-scheduled-reporting) |
| R1 boundary | Membership Summary pilot only |

## Description

As a client administrator, I want to save and schedule recurring Membership Summary reports so that I can reuse common settings and avoid repeatedly requesting the same monthly report.

## Scope

- Save a named Membership Summary configuration and reuse its existing division and format selections.
- Enable a monthly run for an eligible saved configuration at 09:00 on the last calendar day in the client's confirmed configured time zone, including weekends, for the previous full calendar month.
- Give Reporting Operations a route to stop future runs at a verified administrator's request; changes require stopping and replacing the schedule.
- Enforce current access rules and the temporary limit of three concurrent report requests per client until that limit is reviewed.

## Exclusions

- Member Changes customization (F1), arbitrary fields, new data sets or new export formats.
- Self-service schedule editing, deletion or transfer.
- Email delivery, external recipients, notifications or an assumed latency guarantee.
- Pilot launch authorization or a release date.

## Proposed child stories

- [01 - Save and reuse Membership Summary settings](../stories/01-save-membership-summary-settings.md)
- [02 - Enable a monthly Membership Summary run](../stories/02-enable-monthly-membership-summary.md)
- [03 - Stop and replace a schedule through Operations](../stories/03-stop-membership-summary-schedule.md)

## Dependencies and decisions

- Reuse existing asynchronous workers; coordinate with #5560 reliability work and verify capacity before launch.
- Product Owner approved separate new stories from #5475 and #5220; see the publication checklist for IDs.
- Confirm saved-configuration naming, visibility and ownership; time-zone change behavior; missed/at-capacity occurrence handling; stop boundaries and operational escalation.
- Pilot enrollment and launch checks remain separate approvals. Up to 20 candidate organizations is a maximum candidate cohort, not a confirmed roster.

## Measures

Use the PRD measurement definitions: M1 manual Membership Summary requests target <=35/month; M2 adoption target >=60% of enrolled organizations in the final month; M3 scheduled failure rate target <=5% of actual attempts. These are evaluation targets, not service commitments. M4 is a pilot guardrail and does not expand this feature into general on-demand status.

## Feature split rationale

No split proposed. F2.1, F2.2 and F2.3 form the saved-configuration and recurring-schedule lifecycle, while separate stories keep configuration, schedule execution and the operational stop path independently reviewable. Do not separate stop/replacement into a new Feature absent a scope or ownership decision.

## Readiness

Feature is published as a New backlog item, not sprint-ready scope. Resolve blocking story questions, validate capacity and controls, and size child stories before scheduling. Publication does not authorize pilot launch.

## Tag

`ai-drafted`
