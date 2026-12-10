# S03: Reporting Operations can stop future scheduled runs

[Shared context](client-reporting.md) | [Publish checklist](../client-reporting.md) | [PRD](../../prd/client-reporting.md)

**Action:** New User Story. **Parent:** F2. **Scope:** Pilot.

**Story:** As a Reporting Operations analyst, I want to stop future runs at an authorized administrator's request so that recurring reporting can cease or be replaced through the existing support route.

**Source:** PRD 4.2 F2.3; CR-03.

**Acceptance criteria**
1. Given a verified request from an authorized administrator through the existing support route, When Operations stops the schedule, Then no subsequent occurrence of that schedule starts.
2. Given an active schedule needs changed settings, When Operations carries out the requested change, Then the original schedule is stopped and the change is represented by a replacement rather than an in-place alteration.
3. Given a requester is not an authorized administrator for the client, When Operations receives a stop request, Then that request does not stop the schedule.
4. Given output created before a schedule was stopped, When an entitled viewer retrieves it before expiry, Then stopping the schedule alone does not remove access to that output.

**Dependencies/open questions:** S02, existing support verification route, S06/S08. Operational ownership and launch check Q5.

**Edges elsewhere:** In-flight cancellation is not authorized by "stop future runs"; no cancellation behavior specified. No self-service edit/delete/transfer.

**INVEST flags:** I: schedule and existing support dependencies. E/S: confirm workflow and sprint size.
